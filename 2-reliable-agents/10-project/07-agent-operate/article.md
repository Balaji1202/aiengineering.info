# Ship the returns agent: run it in production

[Evals and CI](info:agent-ship) tell you whether a change broke the agent. This article covers running it: production tracing, a cost report, a worker process that survives restarts, a staged rollout, and the checklist you'll use to operate it.

## Tracing in production

The tracer from the build writes spans to SQLite. In production you want them in the same place as the rest of your system's traces. Because the agent only uses `span` and `set`, an OpenTelemetry version is a drop-in replacement:

```ts
// Same interface as createTracer in trace.ts, backed by OpenTelemetry.
import { SpanStatusCode, trace } from "@opentelemetry/api";
import type { Tracer } from "./trace.ts";

const otel = trace.getTracer("larkspur-returns");

export function createOtelTracer(): Tracer {
  return {
    span(name, attrs, fn) {
      return otel.startActiveSpan(name, { attributes: attrs }, async (span) => {
        try {
          return await fn();
        } catch (err) {
          span.recordException(err as Error);
          span.setStatus({ code: SpanStatusCode.ERROR });
          throw err;
        } finally {
          span.end();
        }
      });
    },
    set(attrs) {
      trace.getActiveSpan()?.setAttributes(attrs);
    },
  };
}
```

Install `@opentelemetry/api`, register a tracer provider and exporter at startup as shown in [Tracing](info:tracing), and pass `createOtelTracer()` instead of `createTracer(db)`.

The SDK can also emit its own spans for each API request, following the OpenTelemetry GenAI conventions. With a tracer provider and a context manager registered, those spans nest under your `model.call` span, so one trace shows the task, each model call, each HTTP request and each tool. By default the SDK records metadata (timings, token counts), not prompt and response content.

What to put on spans, and what to leave off:

- **Do record:** task and ticket IDs, prompt version, model, turn number, token counts, cost, stop reason, tool names, `replayed`, approval IDs and decisions, and errors.
- **Don't record:** the customer's email text, email bodies, or full tool results. They're personal data, and your tracing backend has its own access rules and retention. The conversation is already in the `tasks` table, where you control both ([data leakage](info:data-leakage), [logging](info:logging)).

## Cost per task

The `tasks` table already has everything needed for the number that matters, cost per completed task ([cost](info:cost)):

```ts
// Cost and outcome report over the tasks table: node src/report.ts [db path]
import { openDb } from "./db.ts";

const db = openDb(process.argv[2] ?? "returns.db");

const byStatus = db.prepare(`
  SELECT status, COUNT(*) AS tasks, ROUND(SUM(cost_usd), 4) AS cost, ROUND(AVG(turns), 1) AS avg_turns
  FROM tasks GROUP BY status ORDER BY status
`).all();
console.table(byStatus);

const { total, completed } = db.prepare(`
  SELECT SUM(cost_usd) AS total, SUM(status = 'done') AS completed FROM tasks
`).get() as { total: number; completed: number };
console.log(`cost per completed task: $${(total / completed).toFixed(4)}`);
```

```bash
node src/report.ts demo.db
```

```
┌─────────┬────────┬───────┬────────┬───────────┐
│ (index) │ status │ tasks │ cost   │ avg_turns │
├─────────┼────────┼───────┼────────┼───────────┤
│ 0       │ 'done' │ 4     │ 0.1492 │ 5         │
└─────────┴────────┴───────┴────────┴───────────┘
cost per completed task: $0.0373
```

These costs come from the stub's estimated token counts. With Claude, run the same report over a day of real traffic. Watch three numbers over time:

- **Cost per completed task.** Failed tasks still cost money, so they're in the numerator but not the denominator. If the failure rate rises, this number shows it.
- **Average turns.** A prompt or tool change that confuses the model shows up as extra turns before it shows up anywhere else.
- **Cache reads.** Every `model.call` span has `cache_read_tokens`. After the first call of a task it should be well above zero; if it's zero, something in the prefix (the system prompt or tools) is changing between calls ([prompt caching](info:prompt-caching)).

Set alerts on cost per completed task, the share of `failed` tasks, and the age of the oldest pending approval ([cost and latency tracking](info:cost-latency-tracking)).

## Running it

The demo is a script. Production needs a process that keeps running, picks up new tickets, and finishes what a previous process left half done:

```ts
// The production entry point: one long-running process (or several, see the
// tasks at the end of the article) that owns the agent.
import { runTask, type AgentDeps } from "./agent.ts";
import { createTask, openDb } from "./db.ts";
import { createServices, sampleOrders } from "./fakes.ts";
import { claudeModel } from "./model.ts";
import { firstMessage } from "./prompt.ts";
import { createTracer } from "./trace.ts";
import type { Ticket } from "./types.ts";

const db = openDb(process.env.DB_PATH ?? "returns.db");
const services = createServices(sampleOrders);   // swap for the real clients
const tracer = createTracer(db);
const callModel = claudeModel();

const deps = (): AgentDeps => ({ db, services, tracer, callModel, today: new Date() });

// Called by the inbox integration for each new return email.
export async function intake(ticket: Ticket): Promise<void> {
  createTask(db, ticket.id, ticket, firstMessage(ticket));
  await runTask(deps(), ticket.id);
}

// On startup, finish whatever the last process left half done.
const unfinished = db.prepare("SELECT id FROM tasks WHERE status = 'running'").all() as { id: string }[];
for (const { id } of unfinished) {
  try {
    console.log(id, await runTask(deps(), id));
  } catch (err) {
    console.error(id, "still failing:", err);   // stays 'running'; the next start retries it
  }
}
```

How your inbox integration calls `intake` depends on your stack: a webhook from the email provider, a queue consumer, or a poller. Whatever it is, it should return quickly and leave the work to the worker. If you already run the job queue from [Long-running tasks](info:long-running-tasks), make `intake` call `enqueueJob(db, "process_return", { taskId })` and have the worker `claimJob` and call `runTask`: the queue then gives you retries and leases for free.

Deployment notes, roughly in the order you'll hit them:

- **One worker per SQLite file.** SQLite is a file on one machine. That's fine for one worker handling thousands of returns a day. When you need more workers, move the tables to Postgres and add leases so two workers never run the same task (the first task below).
- **Real clients, real idempotency keys.** Replace the fakes with your order system, label service, payment provider and email sender. Send the same idempotency key you store in `once` to every provider that accepts one, to close the gap described in [the tools article](info:agent-tools).
- **Approval UI.** `pendingApprovals` and `decide` are the whole API. A page that lists pending approvals with the summary and a link to the task's trace, and two buttons, is enough to start. Record who decided; the `approvals` table already does.
- **Secrets.** The API key and provider credentials come from your secret manager, never from the repository ([deploying](info:deploying)).
- **Limits.** The per-task limits (12 turns, $0.50) are the inner fence. Set a workspace spend limit in the Claude Console as the outer one.
- **Retention.** `messages_json` holds customer emails and order details. Decide how long to keep finished tasks, and delete or redact them on a schedule ([governance](info:governance)).
- **Model changes.** The model ID lives in `model.ts`. Change it only in a pull request, so the model evals run against the new model before it ships.

### Rolling out

Don't switch from "people do returns" to "the agent does returns" in one step:

1. **Shadow mode.** The agent runs on real tickets with all write tools stubbed: it records what it *would* do, and people keep doing the work. Compare the two for a week. This is also your best source of new eval cases.
2. **Approve everything.** Set the approval limit to $0, so a manager sees every refund. Measure how often they disagree.
3. **Normal limit.** Raise it to $100 when disagreements are rare and understood.

At each step, the numbers above tell you whether to continue.

## Operations checklist

Before launch:

- Stub evals and model evals pass in CI; critical cases pass on every trial.
- Every side-effecting tool sends an idempotency key to its provider.
- The sender's address is verified before a task is created.
- A workspace spend limit is set; per-task limits are on.
- Traces reach your tracing backend, without email content.
- Alerts exist for cost per completed task, failure rate, and approval age.
- There's a runbook for "the agent did something wrong": how to find the task, read its trace, and undo the action.

Every day:

- Pending approvals are cleared.
- `failed` tasks are picked up by a person.

Every week:

- Read a sample of finished tasks: emails, summaries, traces.
- Turn interesting real tickets (with personal data removed) into eval cases.
- Review cost per completed task and turns per task against last week.

On every change to the prompt, tools, policy or model:

- Model evals pass at the threshold; compare cost and turns with `main`.
- Bump `PROMPT_VERSION` when the prompt changes.

## Summary

- Keep tracing behind a small interface, so moving from SQLite to OpenTelemetry is a one-line change. Record IDs, tokens, cost and decisions, not customer text.
- Track cost per completed task, turns per task, and cache reads; alert on cost, failure rate and approval age.
- Run the agent as a worker that resumes unfinished tasks on startup, roll it out in stages, and operate it with a checklist.
