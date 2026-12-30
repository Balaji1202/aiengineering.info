# Checkpoints

The returns agent has looked up the order, checked the policy and created a return label. It's about to issue the refund when the server is redeployed. The process stops. The `messages` array, which held everything the agent knew, was in memory, so it's gone.

What now? Start over, and create a second return label? Mark the task failed, and leave Maya with a label but no refund? Neither is acceptable for a task that touches real money and real parcels.

A **checkpoint** is a saved copy of the agent's progress, written after each step, so a stopped task can continue where it left off. In this article we store checkpoints in `node:sqlite` and make the [agent loop](info:agent-loop) resume from them.

## What to save

To continue a task, the agent needs exactly what it would have had in memory:

- the **conversation**: the `messages` array, including every tool call and tool result;
- a **status**: still running, or done;
- a **step number**, so we know how far it got.

```ts
import type Anthropic from "@anthropic-ai/sdk";

export type AgentState = {
  messages: Anthropic.MessageParam[];
  status: "running" | "done";
};
```

The conversation is what matters most. Because the API is stateless, a model call made with a restored `messages` array is indistinguishable from one made before the crash. The model doesn't know it was interrupted.

Business facts such as "label LBL-88412 was created" belong in the [task record](info:conversation-vs-task-state), written by the tool code when they happen. The checkpoint holds what the *agent* needs to continue; the task record holds what the *business* needs to know.

## A checkpoint store

One table, one row per saved step. The state is stored as JSON:

```ts
import type { DatabaseSync } from "node:sqlite";

export type Checkpoint<S> = { taskId: string; step: number; state: S; savedAt: string };

export function initCheckpoints(db: DatabaseSync): void {
  db.exec(`
    CREATE TABLE IF NOT EXISTS checkpoints (
      task_id  TEXT    NOT NULL,
      step     INTEGER NOT NULL,
      state    TEXT    NOT NULL,   -- JSON
      saved_at TEXT    NOT NULL,
      PRIMARY KEY (task_id, step)
    )`);
}

export function saveCheckpoint<S>(db: DatabaseSync, taskId: string, step: number, state: S): void {
  db.prepare(`INSERT OR REPLACE INTO checkpoints (task_id, step, state, saved_at)
              VALUES (?, ?, ?, ?)`)
    .run(taskId, step, JSON.stringify(state), new Date().toISOString());
}

export function loadCheckpoint<S>(db: DatabaseSync, taskId: string): Checkpoint<S> | undefined {
  const row = db.prepare(`SELECT step, state, saved_at FROM checkpoints
                          WHERE task_id = ? ORDER BY step DESC LIMIT 1`).get(taskId);
  if (!row) return undefined;
  return {
    taskId,
    step: Number(row.step),
    state: JSON.parse(row.state as string) as S,
    savedAt: row.saved_at as string,
  };
}
```

That's the whole API: `initCheckpoints`, `saveCheckpoint` and `loadCheckpoint`. It's generic over the state type, so the same three functions work for any agent.

We keep every step rather than overwriting one row. Old checkpoints are a step-by-step history of the task, handy when you need to see what the agent knew at step 3. They also cost disk space; Task 1 below prunes them.

```smart header="Why INSERT OR REPLACE"
If a step is saved twice (for example, a retried step that gets the same number), the second save replaces the first instead of failing on the primary key. Saving a checkpoint should never be the thing that crashes the task.
```

## An agent loop that checkpoints

Here's the agent loop from [The agent loop](info:agent-loop), with three changes: it loads a checkpoint before starting, it saves one after each step, and it takes the model call as a parameter (`callModel`), so we can run it with a scripted fake model and no API key.

```ts
import type Anthropic from "@anthropic-ai/sdk";
import type { DatabaseSync } from "node:sqlite";
import { loadCheckpoint, saveCheckpoint } from "./checkpoints.ts";
import { runTool } from "./tools.ts";
import { crashPoint } from "./crash.ts";

export type AgentState = {
  messages: Anthropic.MessageParam[];
  status: "running" | "done";
};

type CallModel = (messages: Anthropic.MessageParam[]) => Promise<Anthropic.Message>;

const MAX_STEPS = 10;

export async function runAgent(
  db: DatabaseSync,
  taskId: string,
  request: string,
  callModel: CallModel,
): Promise<AgentState> {
  const checkpoint = loadCheckpoint<AgentState>(db, taskId);
  let step = checkpoint?.step ?? 0;
  const state: AgentState = checkpoint?.state ?? {
    messages: [{ role: "user", content: request }],
    status: "running",
  };
  if (checkpoint) console.log(`resuming ${taskId} from step ${step}`);

  while (state.status === "running") {
    if (step >= MAX_STEPS) throw new Error(`${taskId}: no result after ${MAX_STEPS} steps`);

    const response = await callModel(state.messages);
    state.messages.push({ role: "assistant", content: response.content });

    if (response.stop_reason === "tool_use") {
      const results: Anthropic.ToolResultBlockParam[] = [];
      for (const block of response.content) {
        if (block.type !== "tool_use") continue;
        const output = await runTool(block.name, block.input as Record<string, unknown>);
        results.push({ type: "tool_result", tool_use_id: block.id, content: output });
        crashPoint(`after-tool-${block.name}`);
      }
      state.messages.push({ role: "user", content: results });
    } else {
      state.status = "done";
    }

    step++;
    saveCheckpoint(db, taskId, step, state);
    console.log(`checkpoint ${taskId} step ${step}`);
    crashPoint(`after-step-${step}`);
  }
  return state;
}
```

The step counter comes from the checkpoint too, so `MAX_STEPS` limits the whole task, not each run. Without that, a task that crashes and resumes forever would never hit its [stopping condition](info:stopping-conditions).

Two helpers make the demo work. `tools.ts` contains stand-ins for Larkspur's systems that print a line when they run (`ran create_return_label(...)`). `crashPoint` kills the process at a named point when the `CRASH_AT` environment variable says so, so we can crash on purpose:

```ts
// Demo helper: CRASH_AT=after-step-2 node demo.ts kills the process at that point.
export function crashPoint(label: string): void {
  if (process.env.CRASH_AT === label) {
    console.log(`*** process crashed (${label})`);
    process.exit(1);
  }
}
```

The fake model returns a scripted sequence: call `get_order`, then `create_return_label`, then `issue_refund`, then a final text answer. [Testing LLM code](info:testing-llm-code) shows how to write fakes like this. In production you'd pass a function that calls `client.messages.create` with your tools.

## Crash and resume

`demo.ts` opens a database file (so it survives the process) and runs the agent:

```ts
import { DatabaseSync } from "node:sqlite";
import { initCheckpoints } from "./checkpoints.ts";
import { runAgent } from "./agent.ts";
import { fakeModel } from "./fake-model.ts";

const db = new DatabaseSync("returns.db");
initCheckpoints(db);

const state = await runAgent(db, "R-2207", "Maya Chen wants to return order A-10234.", fakeModel);
console.log(state.status, "after", state.messages.length, "messages");
```

Run it with a crash after step 2, then run it again:

```bash
CRASH_AT=after-step-2 node demo.ts
node demo.ts
```

```
  ran get_order({"order_id":"A-10234"})
checkpoint R-2207 step 1
  ran create_return_label({"order_id":"A-10234"})
checkpoint R-2207 step 2
*** process crashed (after-step-2)
```

```
resuming R-2207 from step 2
  ran issue_refund({"order_id":"A-10234","amount":89})
checkpoint R-2207 step 3
checkpoint R-2207 step 4
done after 8 messages
```

The second process loaded step 2, sent the restored conversation to the model, and carried on with the refund. The order lookup and the label weren't repeated. Run it a third time and it prints `resuming R-2207 from step 4` and `done after 8 messages`, with no tool calls and no model calls: the last checkpoint says the task is done, so there's nothing left to do.

## The gap between doing and saving

Now crash at a less convenient moment: right after the label is created, but before the step's checkpoint is saved.

```bash
rm returns.db
CRASH_AT=after-tool-create_return_label node demo.ts
node demo.ts
```

```
  ran get_order({"order_id":"A-10234"})
checkpoint R-2207 step 1
  ran create_return_label({"order_id":"A-10234"})
*** process crashed (after-tool-create_return_label)
```

```
resuming R-2207 from step 1
  ran create_return_label({"order_id":"A-10234"})
checkpoint R-2207 step 2
  ran issue_refund({"order_id":"A-10234","amount":89})
...
```

`create_return_label` ran twice. The label was created, but the checkpoint that would have recorded it was never written, so the resumed agent did that step again. With a shipping label, that's a wasted label. With `issue_refund`, it's a double refund.

No matter how often you checkpoint, there's always a moment between "the side effect happened" and "we saved that it happened". A crash there repeats the side effect. Checkpoints alone can't close that gap. The fix has two parts, and they're the next two articles: make side-effecting tools [idempotent](info:idempotency), so running them twice does no harm, and [resume](info:resume) carefully, so you know which steps are safe to re-run.

```warn header="Checkpoints don't make side effects safe"
A checkpoint tells you what the agent knew, not what the outside world did. Any tool that changes something (sends, pays, ships, deletes) can run twice after a crash, unless the tool itself prevents it.
```

## Summary

- A checkpoint saves the agent's progress (conversation, status, step) after each step, so a stopped task can continue.
- Because the API is stateless, restoring the `messages` array is enough for the model to carry on.
- Three functions are enough: `initCheckpoints`, `saveCheckpoint(db, taskId, step, state)` and `loadCheckpoint(db, taskId)`, backed by one SQLite table.
- Count steps across runs, so step limits apply to the whole task.
- A crash between a side effect and the next checkpoint repeats that side effect; idempotent tools close that gap.
