```ts
import type { DatabaseSync } from "node:sqlite";

export function listUnfinishedTasks(db: DatabaseSync): string[] {
  const rows = db.prepare(`SELECT c.task_id FROM checkpoints c
                           JOIN (SELECT task_id, MAX(step) AS step FROM checkpoints GROUP BY task_id) latest
                             ON c.task_id = latest.task_id AND c.step = latest.step
                           WHERE json_extract(c.state, '$.status') = 'running'
                           ORDER BY c.saved_at`).all();
  return rows.map((row) => row.task_id as string);
}
```

The subquery finds each task's latest step; the join keeps only that row; `json_extract` filters on the status inside the JSON.

```ts
for (let step = 1; step <= 6; step++) {
  saveCheckpoint<AgentState>(db, "R-2207", step, { messages: [], status: step === 6 ? "done" : "running" });
}
saveCheckpoint<AgentState>(db, "R-2208", 1, { messages: [], status: "running" });
saveCheckpoint<AgentState>(db, "R-2208", 2, { messages: [], status: "running" });

console.log(listUnfinishedTasks(db));   // [ 'R-2208' ]
```

R-2207 has five `running` checkpoints, but its latest is `done`, so it's not listed.

A loop over this list that calls `runAgent` for each task is a simple recovery mechanism. It has a problem once you run more than one worker: two workers starting at the same time would both resume R-2208. [Long-running tasks](info:long-running-tasks) solves that with a job queue in which each job is claimed by exactly one worker at a time.
