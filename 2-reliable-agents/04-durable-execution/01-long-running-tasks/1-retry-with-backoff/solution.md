```ts
import { DatabaseSync } from "node:sqlite";
import { initJobs, enqueueJob, completeJob, type Job } from "./jobs.ts";

// Add the column once (a migration in a real project).
export function addRunAfter(db: DatabaseSync): void {
  db.exec("ALTER TABLE jobs ADD COLUMN run_after INTEGER NOT NULL DEFAULT 0");
}

export function claimReadyJob(db: DatabaseSync, leaseMs: number, now = Date.now()) {
  const row = db.prepare(`
    UPDATE jobs SET status = 'running', attempts = attempts + 1, locked_until = ?
    WHERE id = (
      SELECT id FROM jobs
      WHERE (status = 'queued' AND run_after <= ?)
         OR (status = 'running' AND locked_until < ?)
      ORDER BY run_after, created_at LIMIT 1
    )
    RETURNING id, type, payload, attempts`).get(now + leaseMs, now, now);
  return row ? ({ ...row, payload: JSON.parse(row.payload as string) } as Job) : undefined;
}

export function failJobWithBackoff(
  db: DatabaseSync, id: string, error: string, maxAttempts: number, baseMs = 30_000, now = Date.now(),
): void {
  const row = db.prepare("SELECT attempts FROM jobs WHERE id = ?").get(id);
  const attempts = Number(row?.attempts ?? 0);
  if (attempts >= maxAttempts) {
    db.prepare("UPDATE jobs SET status = 'failed', error = ?, locked_until = NULL WHERE id = ?").run(error, id);
    return;
  }
  const delay = baseMs * 2 ** (attempts - 1);           // 30 s, 60 s, 120 s, ...
  const jitter = Math.random() * delay * 0.2;           // spread retries out
  db.prepare(`UPDATE jobs SET status = 'queued', error = ?, locked_until = NULL, run_after = ?
              WHERE id = ?`).run(error, Math.round(now + delay + jitter), id);
}
```

The delay doubles with each attempt: 30 s, 60 s, 120 s. The jitter adds up to 20% at random, so a hundred jobs that failed in the same second (for example during a short outage) don't all come back in the same second too.

The test uses a fixed `now` instead of waiting:

```ts
const ticketOf = (job: Job) => (job.payload as { ticketId: string }).ticketId;

const db = new DatabaseSync(":memory:");
initJobs(db);
addRunAfter(db);
const a = enqueueJob(db, "summarize_ticket", { ticketId: "T-5513" });
enqueueJob(db, "summarize_ticket", { ticketId: "T-5514" });

const t0 = Date.now();
const first = claimReadyJob(db, 60_000, t0)!;
console.log("claimed", ticketOf(first), "attempt", first.attempts);
failJobWithBackoff(db, a, "529 overloaded", 3, 30_000, t0);

const next = claimReadyJob(db, 60_000, t0)!;               // T-5513 is waiting; T-5514 goes first
console.log("claimed", ticketOf(next), "attempt", next.attempts);
completeJob(db, next.id, {});

console.log("right away:", claimReadyJob(db, 60_000, t0));
const later = claimReadyJob(db, 60_000, t0 + 40_000)!;   // 40 s later: past 30 s + up to 6 s jitter
console.log("40 s later: claimed", ticketOf(later), "attempt", later.attempts);
```

```
claimed T-5513 attempt 1
claimed T-5514 attempt 1
right away: undefined
40 s later: claimed T-5513 attempt 2
```

While T-5513 waits out its delay, the worker moves on to T-5514 instead of blocking on the failing job. Crashed jobs (`running` with an expired lease) are still reclaimed at once, as before; only explicit failures wait.

If the API told you how long to wait (a `retry-after` header on a 429), prefer that value over your own formula. See [Errors, rate limits and retries](info:api-errors).
