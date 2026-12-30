```ts
import { runTask, type AgentDeps } from "./agent.ts";
import { loadTask, saveTask } from "./db.ts";
import type { TaskStatus } from "./types.ts";

// Run a task; if it throws (an outage, not a model decision), wait and try
// again from the checkpoint. After the last attempt, hand it to a person.
export async function runWithRetries(
  deps: AgentDeps, taskId: string, attempts = 3, baseDelayMs = 200,
): Promise<TaskStatus> {
  for (let attempt = 1; ; attempt++) {
    try {
      return await runTask(deps, taskId);
    } catch (err) {
      const message = err instanceof Error ? err.message : String(err);
      console.log(`attempt ${attempt} failed: ${message}`);
      if (attempt === attempts) {
        const task = loadTask(deps.db, taskId);
        task.status = "failed";
        task.result = `Gave up after ${attempts} attempts: ${message}`;
        saveTask(deps.db, task);
        return task.status;
      }
      await new Promise((r) => setTimeout(r, baseDelayMs * 2 ** (attempt - 1)));
    }
  }
}
```

A test script that turns the outage off after `outageMs`:

```ts
import { type AgentDeps } from "./agent.ts";
import { createTask, loadTask, openDb } from "./db.ts";
import { createServices, sampleOrders } from "./fakes.ts";
import { firstMessage } from "./prompt.ts";
import { runWithRetries } from "./retry.ts";
import { scripts, tickets } from "./scenarios.ts";
import { scriptedModel } from "./stub-model.ts";
import { createTracer } from "./trace.ts";

const lamp = tickets[0];

async function scenario(title: string, outageMs: number) {
  console.log(`== ${title} ==`);
  const db = openDb(":memory:");
  const services = createServices(sampleOrders);
  const deps: AgentDeps = {
    db, services, tracer: createTracer(db), callModel: scriptedModel(scripts), today: new Date("2026-12-20"),
  };
  services.inspect.failures.refundsDown = true;
  setTimeout(() => { services.inspect.failures.refundsDown = false; }, outageMs);

  createTask(db, lamp.id, lamp, firstMessage(lamp));
  console.log("status:", await runWithRetries(deps, lamp.id));
  console.log("result:", loadTask(db, lamp.id).result);
  console.log("labels:", services.inspect.labels.length, "refunds:", services.inspect.refunds.length, "\n");
}

await scenario("short outage", 300);
await scenario("long outage", 5_000);
process.exit(0);   // don't wait for the long outage's timer
```

```
== short outage ==
attempt 1 failed: payments: 503 service unavailable
attempt 2 failed: payments: 503 service unavailable
status: done
result: Damaged lamp on A-10234: free label LBL-701 and $89.00 refund RF-901 issued. Customer emailed.
labels: 1 refunds: 1 

== long outage ==
attempt 1 failed: payments: 503 service unavailable
attempt 2 failed: payments: 503 service unavailable
attempt 3 failed: payments: 503 service unavailable
status: failed
result: Gave up after 3 attempts: payments: 503 service unavailable
labels: 1 refunds: 0
```

Each retry resumed from the checkpoint whose last message holds the `issue_refund` call, so no model call was repeated and the label was replayed from the idempotency table (one label in both runs).

Two things to notice. First, the long outage leaves a label without a refund. That's acceptable here, because a person picks up `failed` tasks and the label is still valid; if it weren't, this is where a compensating action would go ([compensation](info:compensation)). Second, only errors that `runTool` rethrows reach this function. Tool errors the model can act on (`is_error: true`) never do, which is the point of separating the two kinds ([timeouts and partial failure](info:timeouts-partial-failure)).
