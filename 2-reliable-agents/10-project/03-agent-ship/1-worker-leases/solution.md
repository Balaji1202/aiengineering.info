Without leases, both workers run the same task at the same time. Idempotency keeps the label and refund from happening twice, but both workers call the model (double cost), both append to the conversation, and the last `saveTask` wins, silently dropping the other's steps. Idempotency protects side effects; it doesn't make two writers safe.

```ts
import type { DatabaseSync } from "node:sqlite";

export function addLeaseColumns(db: DatabaseSync): void {
  const columns = (db.prepare("PRAGMA table_info(tasks)").all() as { name: string }[]).map((c) => c.name);
  if (!columns.includes("lease_owner")) db.exec("ALTER TABLE tasks ADD COLUMN lease_owner TEXT");
  if (!columns.includes("lease_until")) db.exec("ALTER TABLE tasks ADD COLUMN lease_until INTEGER");
}

// Take the task if nobody holds a live lease on it. One UPDATE, so two
// workers can't both win.
export function claim(db: DatabaseSync, taskId: string, owner: string, ms: number, now = Date.now()): boolean {
  const result = db.prepare(`
    UPDATE tasks SET lease_owner = ?, lease_until = ?
    WHERE id = ? AND status = 'running'
      AND (lease_until IS NULL OR lease_until < ? OR lease_owner = ?)
  `).run(owner, now + ms, taskId, now, owner);
  return result.changes === 1;
}

export function release(db: DatabaseSync, taskId: string, owner: string): void {
  db.prepare("UPDATE tasks SET lease_owner = NULL, lease_until = NULL WHERE id = ? AND lease_owner = ?")
    .run(taskId, owner);
}
```

The check and the write are one `UPDATE`, so there's no gap between "is it free?" and "it's mine" for another worker to slip into. `changes` tells you whether you won.

A test with explicit times:

```ts
import { createTask, openDb } from "./db.ts";
import { addLeaseColumns, claim, release } from "./lease.ts";
import { firstMessage } from "./prompt.ts";
import { tickets } from "./scenarios.ts";

const db = openDb(":memory:");
addLeaseColumns(db);
const t = tickets[0];
createTask(db, t.id, t, firstMessage(t));

const now = Date.now();
console.log("worker-a claims:", claim(db, t.id, "worker-a", 60_000, now));
console.log("worker-b claims:", claim(db, t.id, "worker-b", 60_000, now + 1_000));
console.log("worker-b after a's lease expires:", claim(db, t.id, "worker-b", 60_000, now + 61_000));
release(db, t.id, "worker-b");
console.log("worker-a after b releases:", claim(db, t.id, "worker-a", 60_000, now + 62_000));
```

```
worker-a claims: true
worker-b claims: false
worker-b after a's lease expires: true
worker-a after b releases: true
```

In the worker, claim before running and always release:

```ts
const WORKER_ID = `${process.pid}@${os.hostname()}`;   // import os from "node:os"

for (const { id } of unfinished) {
  if (!claim(db, id, WORKER_ID, 10 * 60_000)) continue;   // someone else has it
  try {
    console.log(id, await runTask(deps(), id));
  } finally {
    release(db, id, WORKER_ID);
  }
}
```

`decide` in `approvals.ts` calls `runTask` too, so it needs the same claim. And `claim` only accepts `running` tasks: set the status back to `running` before claiming a task that was `waiting_for_approval`.

If you run returns through the job queue from [Long-running tasks](info:long-running-tasks), `claimJob` already leases each job, and you get this behavior without a second mechanism. Leasing the task row is for workers that scan `tasks` directly, as `worker.ts` does.

Two caveats. The lease must outlast the longest task run, or be renewed (call `claim` again with the same owner between steps, which the `lease_owner = ?` clause allows). And SQLite only coordinates processes on one machine. Workers on several machines need a shared database: in Postgres, the usual pattern is `SELECT ... FOR UPDATE SKIP LOCKED` to pick the next free task, or the same lease columns.
