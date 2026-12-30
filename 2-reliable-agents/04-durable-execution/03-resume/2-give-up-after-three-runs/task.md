importance: 4

---

# Give up after three runs

A task that crashes the same way every time is resumed forever: each worker picks it up, hits the same problem, and dies. Write a wrapper around `runDurableAgent`:

```ts
function runWithRunLimit(db, taskId, request, callModel, maxRuns = 3): Promise<"done" | "gave_up">
```

It counts every start of a task in a `task_runs` table. If the task has already been started `maxRuns` times, it doesn't run the agent and returns `"gave_up"` (in a real system, it would mark the task `escalated` and notify a person).

Test it by crashing the same way four times in a row:

```bash
for i in 1 2 3 4; do CRASH_AT=after-tool-get_order node demo.ts; done
```
