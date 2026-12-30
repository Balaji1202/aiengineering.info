# Long-running tasks

A single model call takes a few seconds. An agent that handles a return makes five or ten of them, calls a few tools, and may wait hours for a manager's approval. Larkspur also wants a nightly job that summarizes every support ticket from the day, several thousand of them.

None of that fits in an HTTP request. In this article we move long work out of the request and into a **queue** processed by **workers**, give every job a status the caller can check, and use **Message Batches** for large offline jobs that nobody is waiting for.

## Why request/response breaks

The obvious design handles the return inside the HTTP handler:

```ts
app.post("/returns", async (req, res) => {
  const result = await runReturnsAgent(req.body);   // 40 seconds, sometimes 3 minutes
  res.json(result);
});
```

It fails in several ways at once:

- **Timeouts.** Load balancers, API gateways and serverless platforms cut requests off after a fixed time, often 30 to 60 seconds. The agent keeps running with nobody to send the answer to, or is killed halfway.
- **Lost work.** A deploy, a crash or a scaled-down container stops the agent mid-task. Nothing records that it was running.
- **Retries make it worse.** The client times out and retries the request. Now two agents are processing the same return.
- **No waiting.** A refund that needs approval may wait for hours. You can't hold an HTTP request open that long.

The fix is a pattern older than LLMs: accept the work quickly, do it in the background, and let the caller check on it.

```
POST /returns            -> 202 Accepted { "taskId": "R-2207" }
GET  /returns/R-2207     -> { "status": "running" }
GET  /returns/R-2207     -> { "status": "refunded", "refundId": "RF-5531" }
```

The handler only validates the input, creates a [task record](info:conversation-vs-task-state), puts a job on a queue, and returns `202 Accepted`. A separate **worker** process picks up the job and runs the agent. The caller polls the status endpoint, or gets notified by a webhook, email or WebSocket when the task finishes.

## A job queue in node:sqlite

Production systems use a queue such as Amazon SQS, RabbitMQ, Redis-based libraries like BullMQ, or a table in Postgres. To see how a queue works, we'll build a small one on `node:sqlite`. The ideas carry over directly.

```ts
import { randomUUID } from "node:crypto";
import type { DatabaseSync } from "node:sqlite";

export type Job = {
  id: string;
  type: string;
  payload: unknown;
  status: "queued" | "running" | "done" | "failed";
  attempts: number;
};

export function initJobs(db: DatabaseSync): void {
  db.exec(`
    CREATE TABLE IF NOT EXISTS jobs (
      id           TEXT PRIMARY KEY,
      type         TEXT NOT NULL,
      payload      TEXT NOT NULL,             -- JSON
      status       TEXT NOT NULL,             -- queued | running | done | failed
      attempts     INTEGER NOT NULL DEFAULT 0,
      locked_until INTEGER,                   -- epoch ms; a lease, not a lock forever
      result       TEXT,
      error        TEXT,
      created_at   TEXT NOT NULL
    )`);
}

export function enqueueJob(db: DatabaseSync, type: string, payload: unknown): string {
  const id = `job_${randomUUID().slice(0, 8)}`;
  db.prepare(`INSERT INTO jobs (id, type, payload, status, created_at)
              VALUES (?, ?, ?, 'queued', ?)`)
    .run(id, type, JSON.stringify(payload), new Date().toISOString());
  return id;
}
```

The interesting part is how a worker takes a job:

```ts
// Takes the oldest job that is queued, or running with an expired lease (its worker died).
// One UPDATE statement, so two workers can't claim the same job.
export function claimJob(db: DatabaseSync, leaseMs: number): Job | undefined {
  const now = Date.now();
  const row = db.prepare(`
    UPDATE jobs SET status = 'running', attempts = attempts + 1, locked_until = ?
    WHERE id = (
      SELECT id FROM jobs
      WHERE status = 'queued' OR (status = 'running' AND locked_until < ?)
      ORDER BY created_at LIMIT 1
    )
    RETURNING id, type, payload, status, attempts`).get(now + leaseMs, now);
  if (!row) return undefined;
  return { ...row, payload: JSON.parse(row.payload as string) } as Job;
}
```

Two ideas are packed in here:

1. **Claiming is atomic.** Selecting a job and marking it `running` happen in one statement, so two workers can never take the same queued job. (In Postgres, the usual form is `SELECT ... FOR UPDATE SKIP LOCKED`.)
2. **A claim is a lease, not a lock.** The worker gets the job until `locked_until`. If it crashes, it never completes the job, the lease runs out, and another worker claims it. Without a lease, a job whose worker died would stay `running` forever.

Finishing a job records the result or the error. A failed job goes back to the queue until it has used up its attempts:

```ts
export function completeJob(db: DatabaseSync, id: string, result: unknown): void {
  db.prepare("UPDATE jobs SET status = 'done', result = ?, locked_until = NULL WHERE id = ?")
    .run(JSON.stringify(result), id);
}

export function failJob(db: DatabaseSync, id: string, error: string, maxAttempts: number): void {
  db.prepare(`UPDATE jobs
              SET status = CASE WHEN attempts >= ? THEN 'failed' ELSE 'queued' END,
                  error = ?, locked_until = NULL
              WHERE id = ?`)
    .run(maxAttempts, error, id);
}
```

A `getJob(db, id)` that selects the status, attempts, result and error is what the `GET /returns/:id` endpoint returns.

## The worker loop

A worker claims a job, runs it, and records the outcome. Here it summarizes three tickets; the first call for T-5513 fails with a simulated overload:

```ts
const ids = ["T-5512", "T-5513", "T-5514"].map((ticketId) =>
  enqueueJob(db, "summarize_ticket", { ticketId }),
);

// A real worker loops forever and sleeps when the queue is empty; this one stops.
let job;
while ((job = claimJob(db, 60_000))) {
  const payload = job.payload as { ticketId: string };
  try {
    const result = await summarizeTicket(payload);
    completeJob(db, job.id, result);
    console.log(`done   ${payload.ticketId} (attempt ${job.attempts})`);
  } catch (err) {
    failJob(db, job.id, (err as Error).message, 3);
    console.log(`failed ${payload.ticketId} (attempt ${job.attempts}): ${(err as Error).message}`);
  }
}

console.log(getJob(db, ids[1]));
```

```
done   T-5512 (attempt 1)
failed T-5513 (attempt 1): 529 overloaded
done   T-5513 (attempt 2)
done   T-5514 (attempt 1)
{
  id: 'job_de2e45b7',
  status: 'done',
  attempts: 2,
  result: '{"ticketId":"T-5513","summary":"..."}',
  error: '529 overloaded'
}
```

The failed job went back to the queue and succeeded on its second attempt. The SDK already [retries 429 and 5xx errors](info:api-errors) a couple of times inside one call; the queue adds a second, slower layer of retries for failures that outlast those. Retrying immediately, as here, isn't ideal when a service is overloaded; Task 1 adds a delay.

## Leases and the price of safety

Watch the lease at work. Worker A claims a job and dies without finishing:

```ts
enqueueJob(db, "process_return", { taskId: "R-2207" });

const first = claimJob(db, 100);       // worker A takes it with a 100 ms lease...
console.log("A claimed", first?.id, "attempt", first?.attempts);
// ...and dies before calling completeJob.

console.log("B claims right away:", claimJob(db, 100));   // undefined: the lease still holds
await sleep(150);
const second = claimJob(db, 100);
console.log("B claimed", second?.id, "attempt", second?.attempts);
```

```
A claimed job_19a06711 attempt 1
B claims right away: undefined
B claimed job_19a06711 attempt 2
```

Nothing is lost: worker B picks the job up once the lease expires. But look at it from worker B's side. It can't know how far A got. Maybe A died before doing anything. Maybe it had already created the return label. Worker B runs the job again from the start.

This is called **at-least-once delivery**, and it's what nearly every real queue gives you: a job is never lost, but it may run more than once. Exactly-once delivery isn't something a queue can promise when workers can crash at any moment. The job's code has to make repeats harmless, which is what [Idempotency](info:idempotency) and [Resume](info:resume) are about.

```warn header="Pick the lease longer than the job"
If a job runs longer than its lease, a second worker claims it while the first is still working, and both run it. Set the lease comfortably above the longest normal run, or have the worker extend its lease while it works (a "heartbeat").
```

## Message Batches for offline work

The nightly summaries are different: thousands of independent requests, and nobody is waiting for any of them. For that, the Claude API has the **Message Batches API**. You submit many requests at once; they're processed asynchronously, most batches finish within an hour (at most 24 hours), and they cost **50% of the standard price**.

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const tickets = [
  { id: "T-5512", body: "My oak side table arrived with a cracked leg..." },
  { id: "T-5513", body: "Can I change the delivery address for order A-10871?" },
];

const batch = await client.messages.batches.create({
  requests: tickets.map((ticket) => ({
    custom_id: ticket.id,
    params: {
      model: "claude-opus-5-6",
      max_tokens: 1000,
      messages: [{ role: "user", content: `Summarize this support ticket in one sentence:\n\n${ticket.body}` }],
    },
  })),
});
console.log(batch.id, batch.processing_status);   // msgbatch_01..., in_progress
```

Each request carries a `custom_id` and the same `params` you'd pass to `messages.create`. Save `batch.id` (in your jobs table, for example); a later run fetches the results:

```ts
import Anthropic from "@anthropic-ai/sdk";
import { setTimeout as sleep } from "node:timers/promises";

const client = new Anthropic();
const batchId = process.argv[2];

let batch = await client.messages.batches.retrieve(batchId);
while (batch.processing_status !== "ended") {
  console.log(`still running: ${batch.request_counts.processing} left`);
  await sleep(60_000);
  batch = await client.messages.batches.retrieve(batchId);
}

for await (const item of await client.messages.batches.results(batchId)) {
  switch (item.result.type) {
    case "succeeded": {
      const text = item.result.message.content
        .filter((b) => b.type === "text")
        .map((b) => b.text)
        .join("");
      console.log(item.custom_id, text);
      break;
    }
    case "errored":
      console.log(item.custom_id, "error:", item.result.error.error.type);
      break;
    case "canceled":
    case "expired":
      console.log(item.custom_id, item.result.type, "- resubmit it");
      break;
  }
}
```

```warn header="Results come back in any order"
Don't match results to inputs by position. Use `custom_id`, which is why it should be your own stable ID (here the ticket ID).
```

A batch suits work with no one waiting: nightly reports, backfills, re-running an [eval set](info:regression-testing), classifying a month of tickets. It doesn't suit an agent loop, where each step depends on the previous answer, or anything a customer is waiting for. Results stay available for 29 days. [Batch processing](info:batch-processing) turns this into a production job that survives crashes and retries failures.

```smart header="Other providers"
OpenAI and Gemini offer batch APIs on the same terms: a file or list of requests, results within about a day, at roughly half price. The request format differs, the idea doesn't.
```

## Summary

- Long tasks don't belong in an HTTP request: accept the work, return `202` with a task ID, and run it in a worker.
- A job queue needs atomic claiming and leases, so a job is taken by one worker at a time and survives worker crashes.
- Real queues deliver at least once: after a crash, a job can run again from the start, so its side effects must be safe to repeat.
- Retry failed jobs a limited number of times, then mark them failed for a person to look at.
- Use Message Batches for large offline workloads: asynchronous, usually done within an hour, at half the price; match results by `custom_id`.
