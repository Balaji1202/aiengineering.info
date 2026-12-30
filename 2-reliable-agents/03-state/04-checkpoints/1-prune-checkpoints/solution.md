```ts
import type { DatabaseSync } from "node:sqlite";

export function pruneCheckpoints(db: DatabaseSync, taskId: string, keep: number): number {
  const result = db.prepare(`DELETE FROM checkpoints
                             WHERE task_id = ? AND step <= (
                               SELECT MAX(step) - ? FROM checkpoints WHERE task_id = ?
                             )`).run(taskId, keep, taskId);
  return Number(result.changes);
}
```

With six checkpoints and `keep = 3`, `MAX(step) - 3` is 3, so steps 1 to 3 are deleted and 4 to 6 remain:

```ts
const db = new DatabaseSync(":memory:");
initCheckpoints(db);
for (let step = 1; step <= 6; step++) {
  saveCheckpoint<AgentState>(db, "R-2207", step, { messages: [], status: step === 6 ? "done" : "running" });
}

console.log(pruneCheckpoints(db, "R-2207", 3));       // 3
console.log(db.prepare("SELECT step FROM checkpoints WHERE task_id = 'R-2207'").all().map((r) => r.step));
// [ 4, 5, 6 ]
console.log(loadCheckpoint<AgentState>(db, "R-2207")?.step);   // 6
```

When to call it: right after `saveCheckpoint`, or from a nightly job. Keeping a few older checkpoints rather than one is useful when the newest one turns out to be bad (for example, the model went off track two steps ago and you want to restart from before that).

Once a task is done and its outcome is in the task record, you may not need its checkpoints at all, apart from a copy of the final conversation for debugging and audits.
