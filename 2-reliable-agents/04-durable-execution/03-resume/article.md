# Resume

We now have the pieces: [checkpoints](info:checkpoints) save the agent's progress, a [job queue](info:long-running-tasks) hands an interrupted task to another worker, and [idempotency keys](info:idempotency) make repeated side effects harmless. In this article we put them together into an agent that can crash at any point and resume without repeating what it already did, and we work out which steps are safe to re-run.

## Where a crash can happen

One turn of the agent loop has two halves: ask the model, then run the tools it asked for. A crash can land in four places:

```
  ask model ──(1)── save? ──(2)── run tool A ──(3)── run tool B ──(4)── save
```

1. **During the model call.** Nothing happened in the outside world. Calling the model again is safe, costing only tokens.
2. **After the model answered, before any tool ran.** Also safe to redo, but if we call the model again, it may ask for different tools, with different `tool_use` IDs. A model call isn't deterministic.
3. **Between tools.** Tool A ran; tool B didn't. Re-running A must not repeat its side effect.
4. **After the tools, before saving.** Every tool ran. Re-running any of them must be harmless.

The agent in [Checkpoints](info:checkpoints) saved once per turn, after the tools. A crash at (3) or (4) re-ran the whole turn, including a fresh model call, and `create_return_label` ran twice.

Two changes fix this:

- **Save the model's answer before acting on it.** Then the tool calls, and their IDs, are fixed. A resumed agent runs the tools the model asked for, instead of asking again.
- **Run every tool through `runOnce`, keyed by its saved `tool_use` ID.** A tool that already ran returns its recorded result instead of running again.

## A durable agent

The state is the same as before. The loop changes: if the last saved message is the model's request for tools, it runs those tools without calling the model.

```ts
import type Anthropic from "@anthropic-ai/sdk";
import type { DatabaseSync } from "node:sqlite";
import { loadCheckpoint, saveCheckpoint } from "./checkpoints.ts";
import { runOnce } from "./idempotency.ts";
import { runTool } from "./tools.ts";
import { crashPoint } from "./crash.ts";
import type { AgentState } from "./agent.ts";

type CallModel = (messages: Anthropic.MessageParam[]) => Promise<Anthropic.Message>;

const MAX_STEPS = 20;   // checkpoints, about two per turn

// The tool calls in the last assistant message, if their results aren't recorded yet.
function pendingToolUses(state: AgentState): Anthropic.ToolUseBlockParam[] {
  const last = state.messages.at(-1);
  if (last?.role !== "assistant" || typeof last.content === "string") return [];
  return last.content.filter((b): b is Anthropic.ToolUseBlockParam => b.type === "tool_use");
}

export async function runDurableAgent(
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
  if (checkpoint) console.log(`resuming ${taskId} from checkpoint ${step}`);

  while (state.status === "running") {
    if (step >= MAX_STEPS) throw new Error(`${taskId}: no result after ${MAX_STEPS} steps`);

    let toolUses = pendingToolUses(state);
    if (toolUses.length === 0) {
      // 1. Ask the model, and save its answer before acting on it.
      const response = await callModel(state.messages);
      state.messages.push({ role: "assistant", content: response.content });
      if (response.stop_reason !== "tool_use") state.status = "done";
      saveCheckpoint(db, taskId, ++step, state);
      crashPoint(`after-model-${step}`);
      toolUses = pendingToolUses(state);
    }

    // 2. Run the tools. Each call's key comes from the saved tool_use ID,
    //    so a call that already ran returns its recorded result.
    if (toolUses.length > 0) {
      const results: Anthropic.ToolResultBlockParam[] = [];
      for (const block of toolUses) {
        const output = await runOnce(db, `${taskId}:${block.id}`, () =>
          runTool(block.name, block.input as Record<string, unknown>),
        );
        results.push({ type: "tool_result", tool_use_id: block.id, content: output });
        crashPoint(`after-tool-${block.name}`);
      }
      state.messages.push({ role: "user", content: results });
      saveCheckpoint(db, taskId, ++step, state);
    }
  }
  return state;
}
```

The `tool_use` ID makes a good idempotency key only because we saved it first. If we called the model again after a crash, it would invent new IDs, and the keys would never match. Saving the model's answer before acting on it is what makes the IDs stable.

`demo.ts` is the same as in the checkpoints article, but also calls `initIdempotency(db)` and runs `runDurableAgent`. The fake model invents a new random `tool_use` ID on every call, as the real one does.

## Crash anywhere

First, the crash that caused a duplicate label before: right after `create_return_label` ran.

```bash
CRASH_AT=after-tool-create_return_label node demo.ts
node demo.ts
```

```
  ran get_order({"order_id":"A-10234"})
  ran create_return_label({"order_id":"A-10234"})
*** process crashed (after-tool-create_return_label)
```

```
resuming R-2207 from checkpoint 3
  ran issue_refund({"order_id":"A-10234","amount":89})
done after 8 messages
```

Checkpoint 3 is the model's request for `create_return_label`, whose result was never saved in a checkpoint. The resumed agent saw that pending tool call and ran it through `runOnce`, which found the key and returned the recorded label without calling the shipping service. Then it carried on with the refund. `create_return_label` appears once.

Now a crash right after the model asked for the label, before the tool ran:

```bash
rm returns.db
CRASH_AT=after-model-3 node demo.ts
node demo.ts
```

```
  ran get_order({"order_id":"A-10234"})
*** process crashed (after-model-3)
```

```
resuming R-2207 from checkpoint 3
  ran create_return_label({"order_id":"A-10234"})
  ran issue_refund({"order_id":"A-10234","amount":89})
done after 8 messages
```

The label hadn't been created, so this time the resumed agent created it. In both runs the model was asked for the label exactly once, and the label was created exactly once.

## Which steps to re-run

Not every step needs the same care. Sort them by what a repeat costs:

| Step | Repeat on resume? | Why |
|---|---|---|
| Model call whose answer wasn't saved | Yes | Costs tokens, changes nothing outside. |
| Model call whose answer was saved | No, use the saved answer | Re-asking may give different tool calls and break idempotency keys. |
| Read-only tool (`get_order`, `search_policy`) | Either | Harmless, but the saved result keeps the conversation consistent. |
| Side-effecting tool (`create_return_label`, `issue_refund`, `send_email`) | Only through an idempotency key | A blind repeat duplicates the effect. |
| Waiting for a human approval | No, re-check the approval record | The decision lives in your database; see [Approvals](info:approvals). |

There's one more layer worth adding for side effects. `runOnce` keyed by the `tool_use` ID protects against crashes. It doesn't protect against the model deciding, in a later turn, to call `issue_refund` again with a new ID. For that, the tool itself should use a **business key**, such as `R-2207:refund`, when it calls the payment provider. The two keys guard against different repeats: the first against your process, the second against the model.

```warn header="Resume isn't retry"
Resuming continues a task from where it stopped. If the task stopped because something is wrong (a tool that always throws, a model that loops), resuming just hits the same wall again, forever. Count how many times a task has been started, and hand it to a person after a few tries. Task 2 builds this.
```

## Putting it on a queue

In production, the worker from [Long-running tasks](info:long-running-tasks) runs the durable agent. Because the agent resumes from its checkpoint, it doesn't matter whether a job is a fresh task or one whose previous worker died:

```ts
const callModel = (messages: Anthropic.MessageParam[]) =>
  client.messages.create({ model: "claude-opus-5-6", max_tokens: 4000, tools: TOOLS, messages });

while (true) {
  const job = claimJob(db, 5 * 60_000);
  if (!job) {
    await sleep(1000);
    continue;
  }
  const { taskId, request } = job.payload as { taskId: string; request: string };
  try {
    const state = await runDurableAgent(db, taskId, request, callModel);
    completeJob(db, job.id, { status: state.status });
  } catch (err) {
    failJob(db, job.id, (err as Error).message, 3);
  }
}
```

A worker dies; the lease expires; another worker claims the job and calls `runDurableAgent` with the same task ID; the agent loads its checkpoint and carries on. No job-specific recovery code is needed.

## Durable execution frameworks

What we've built by hand is a small version of **durable execution**: code that survives crashes by recording each step's result and replaying from the record. Dedicated frameworks do this in general form. **Temporal** is the best known; others include Restate, Inngest, DBOS and cloud services such as AWS Step Functions. You write a workflow as ordinary code, mark the side-effecting calls as "activities" or "steps", and the framework records each result, retries failures, resumes after crashes, and can wait days for a signal such as a human approval.

They're worth considering once you have many long-running, multi-step agents, and they bring their own servers, concepts and constraints (workflow code must be deterministic, for example). The principles are the ones from this chapter, so learning them by hand first makes any framework easier to adopt, and easier to debug when it surprises you.

## Summary

- A crash can land before, between or after tool calls; plan for each.
- Save the model's answer before acting on it, so a resumed agent runs the same tool calls instead of asking again.
- Run each tool through `runOnce` keyed by its saved `tool_use` ID; add business keys such as `R-2207:refund` inside tools that move money or send messages.
- Re-run model calls and reads freely; repeat side effects only through idempotency keys; re-check human decisions from your database.
- Limit how many times a task can be resumed, then escalate to a person.
- Frameworks such as Temporal provide durable execution in general form; they rest on the same ideas.
