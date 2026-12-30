```ts
export function costPerCompletedTask(calls: CallLog[], tasks: TaskLog[]): number {
  const totalCost = calls.reduce((sum, call) => sum + call.cost_usd, 0);
  const completed = tasks.filter((t) => t.outcome === "completed").length;
  if (completed === 0) return Infinity;
  return totalCost / completed;
}

export function costByOutcome(calls: CallLog[], tasks: TaskLog[]): Record<string, number> {
  const outcomeOf = new Map(tasks.map((t) => [t.task_id, t.outcome]));
  const result: Record<string, number> = {};
  for (const call of calls) {
    const outcome = outcomeOf.get(call.task_id) ?? "unknown";
    result[outcome] = (result[outcome] ?? 0) + call.cost_usd;
  }
  return result;
}

console.log(costPerCompletedTask(calls, tasks).toFixed(4));
const byOutcome = costByOutcome(calls, tasks);
for (const [outcome, cost] of Object.entries(byOutcome)) console.log(outcome, cost.toFixed(3));
```

```
0.0605
completed 0.038
failed 0.054
escalated 0.029
```

The average cost per task is $0.030, but a completed return costs $0.0605: twice as much. And the failed task alone cost more than both completed ones together, because it made three calls before giving up.

That points to the first thing to investigate: why R-3 failed, and whether it could fail earlier (a [stopping condition](info:stopping-conditions)) instead of spending three calls first. Calls that can't be matched to a task land under `unknown`; if that bucket grows, some code path isn't logging a task ID.

`completed === 0` returns `Infinity` instead of dividing by zero: "we spent money and completed nothing" should look alarming on a dashboard, not like $0.
