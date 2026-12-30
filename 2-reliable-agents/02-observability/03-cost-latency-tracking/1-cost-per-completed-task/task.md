importance: 5

---

# Cost per completed task

Your logs give you one record per model call and one per finished task:

```ts
type CallLog = { task_id: string; cost_usd: number };
type TaskLog = { task_id: string; outcome: "completed" | "failed" | "escalated" };

const calls: CallLog[] = [
  { task_id: "R-1", cost_usd: 0.012 }, { task_id: "R-1", cost_usd: 0.015 },
  { task_id: "R-2", cost_usd: 0.011 },
  { task_id: "R-3", cost_usd: 0.014 }, { task_id: "R-3", cost_usd: 0.019 }, { task_id: "R-3", cost_usd: 0.021 },
  { task_id: "R-4", cost_usd: 0.013 }, { task_id: "R-4", cost_usd: 0.016 },
];
const tasks: TaskLog[] = [
  { task_id: "R-1", outcome: "completed" },
  { task_id: "R-2", outcome: "completed" },
  { task_id: "R-3", outcome: "failed" },
  { task_id: "R-4", outcome: "escalated" },
];
```

Write two functions:

1. `costPerCompletedTask(calls, tasks)`: total spend divided by the number of completed tasks.
2. `costByOutcome(calls, tasks)`: total spend for each outcome, so you can see how much goes into tasks that don't complete.

What does the result tell you about where to look first?
