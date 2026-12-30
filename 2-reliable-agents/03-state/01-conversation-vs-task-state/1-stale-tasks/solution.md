```ts
import type { DatabaseSync } from "node:sqlite";
import { openTaskStore, createTask, updateTask, type ReturnTask } from "./task-store.ts";

export function findStaleTasks(db: DatabaseSync, status: ReturnTask["status"], olderThanMinutes: number): string[] {
  const cutoff = new Date(Date.now() - olderThanMinutes * 60_000).toISOString();
  const rows = db.prepare(`SELECT id FROM return_tasks
                           WHERE status = ? AND updated_at < ?
                           ORDER BY updated_at`).all(status, cutoff);
  return rows.map((row) => row.id as string);
}
```

ISO 8601 timestamps in UTC (what `toISOString()` produces) sort the same way as text and as time, so comparing them with `<` in SQL works.

To test it, create two waiting tasks and move one of them back in time:

```ts
const db = openTaskStore(":memory:");
createTask(db, "R-2207", "A-10234", "maya.chen@example.com");
createTask(db, "R-2208", "A-10871", "sam.ortiz@example.com");
updateTask(db, "R-2207", { status: "awaiting_approval", refundAmount: 189 });
updateTask(db, "R-2208", { status: "awaiting_approval", refundAmount: 240 });
// Pretend R-2207 has been waiting for three hours.
db.prepare("UPDATE return_tasks SET updated_at = ? WHERE id = ?")
  .run(new Date(Date.now() - 3 * 3600_000).toISOString(), "R-2207");

console.log(findStaleTasks(db, "awaiting_approval", 120));   // [ 'R-2207' ]
```

This is the kind of question that is one query against task state, and a script that reads every transcript without it. A job that runs this query every 15 minutes and pings the managers' channel is a simple [escalation](info:escalation) rule.
