```ts
import { DatabaseSync } from "node:sqlite";
import { setTimeout as sleep } from "node:timers/promises";

export class InProgressError extends Error {}

export function initIdempotency(db: DatabaseSync): void {
  db.exec(`
    CREATE TABLE IF NOT EXISTS idempotency_keys (
      key          TEXT PRIMARY KEY,
      status       TEXT NOT NULL,   -- 'started' or 'done'
      result       TEXT,
      locked_until INTEGER,         -- epoch ms
      created_at   TEXT NOT NULL,
      completed_at TEXT
    )`);
}

export async function runOnce<T>(
  db: DatabaseSync,
  key: string,
  action: (key: string) => Promise<T>,
  leaseMs = 60_000,
): Promise<T> {
  const now = Date.now();
  // Take the key if it's new, or if an earlier attempt's lease has run out.
  const claim = db.prepare(`
    INSERT INTO idempotency_keys (key, status, locked_until, created_at)
    VALUES (?, 'started', ?, ?)
    ON CONFLICT (key) DO UPDATE SET locked_until = excluded.locked_until
    WHERE status = 'started' AND locked_until < ?`)
    .run(key, now + leaseMs, new Date(now).toISOString(), now);

  if (Number(claim.changes) === 0) {
    const row = db.prepare("SELECT status, result FROM idempotency_keys WHERE key = ?").get(key);
    if (row?.status === "done") return JSON.parse(row.result as string) as T;
    throw new InProgressError(`${key} is being processed by another worker`);
  }

  const result = await action(key);
  db.prepare(`UPDATE idempotency_keys SET status = 'done', result = ?, locked_until = NULL, completed_at = ?
              WHERE key = ?`)
    .run(JSON.stringify(result), new Date().toISOString(), key);
  return result;
```

The `INSERT ... ON CONFLICT ... DO UPDATE ... WHERE` statement is the claim. It inserts a new key, or takes over an existing one only if it's still `started` and its lease has expired. If neither applies, it changes nothing, and `changes` is 0. Because it's a single statement, SQLite runs it atomically: two callers can't both get `changes === 1`.

```ts
}

const db = new DatabaseSync(":memory:");
initIdempotency(db);

async function createLabel() {
  console.log("  creating label");
  await sleep(100);
  return { labelId: "LBL-88412" };
}

const outcomes = await Promise.allSettled([
  runOnce(db, "R-2207:label", createLabel),
  runOnce(db, "R-2207:label", createLabel),
]);
for (const o of outcomes) console.log(o.status === "fulfilled" ? o.value : (o.reason as Error).message);
console.log(await runOnce(db, "R-2207:label", createLabel));
```

```
  creating label
{ labelId: 'LBL-88412' }
R-2207:label is being processed by another worker
{ labelId: 'LBL-88412' }
```

The label is created once. The second concurrent caller gets an `InProgressError`, and a later caller gets the saved result.

What should a caller do with `InProgressError`? Usually, wait and try again: by then the key is `done` and the saved result comes back. In a job queue, `failJob` with a backoff does exactly that.

This version is close to what production systems do. The remaining gap, a crash after the action but before the `UPDATE`, is the one from the article, and it's closed the same way: pass the key to downstream systems that dedupe.
