```ts
import type Anthropic from "@anthropic-ai/sdk";
import type { DatabaseSync } from "node:sqlite";
import { runDurableAgent } from "./durable-agent.ts";

type CallModel = (messages: Anthropic.MessageParam[]) => Promise<Anthropic.Message>;

export function initTaskRuns(db: DatabaseSync): void {
  db.exec(`CREATE TABLE IF NOT EXISTS task_runs (
             task_id TEXT PRIMARY KEY,
             runs    INTEGER NOT NULL
           )`);
}

// Counts every start of a task, including resumes, and stops trying after maxRuns.
export async function runWithRunLimit(
  db: DatabaseSync,
  taskId: string,
  request: string,
  callModel: CallModel,
  maxRuns = 3,
): Promise<"done" | "gave_up"> {
  const row = db.prepare(`INSERT INTO task_runs (task_id, runs) VALUES (?, 1)
                          ON CONFLICT (task_id) DO UPDATE SET runs = runs + 1
                          RETURNING runs`).get(taskId);
  const runs = Number(row!.runs);
  if (runs > maxRuns) {
    console.log(`${taskId}: started ${runs - 1} times without finishing, escalating to a person`);
    return "gave_up";
  }
  await runDurableAgent(db, taskId, request, callModel);
  return "done";
}
```

The counter is incremented and read in one statement (`INSERT ... ON CONFLICT ... DO UPDATE ... RETURNING`). It's incremented *before* the agent runs, because a crashing run never gets to do anything afterward.

`demo.ts`:

```ts
import { DatabaseSync } from "node:sqlite";
import { initCheckpoints } from "./checkpoints.ts";
import { initIdempotency } from "./idempotency.ts";
import { initTaskRuns, runWithRunLimit } from "./attempt-limit.ts";
import { fakeModel } from "./fake-model.ts";

const db = new DatabaseSync("returns.db");
initCheckpoints(db);
initIdempotency(db);
initTaskRuns(db);

console.log(await runWithRunLimit(db, "R-2207", "Maya Chen wants to return order A-10234.", fakeModel));
```

```
run 1:
  ran get_order({"order_id":"A-10234"})
*** process crashed (after-tool-get_order)
run 2:
resuming R-2207 from checkpoint 1
*** process crashed (after-tool-get_order)
run 3:
resuming R-2207 from checkpoint 1
*** process crashed (after-tool-get_order)
run 4:
R-2207: started 3 times without finishing, escalating to a person
gave_up
```

(The `run N:` lines come from an `echo` in the shell loop.) Notice that runs 2 and 3 didn't call `get_order` again: `runOnce` returned its saved result. The crash happened after that, every time.

Escalation is the right ending here. A person can read the checkpoints to see where the task got stuck, fix the cause, and either reset the counter to let it resume or finish the task by hand. [Escalation](info:escalation) covers how to hand a task over with enough context.

A wrapper keeps `runDurableAgent` unchanged, which is useful: the same agent function works with or without the limit. A job queue's `attempts` column can do a similar job, but it counts jobs, not task starts, so a task re-enqueued as a new job would start counting from zero again.
