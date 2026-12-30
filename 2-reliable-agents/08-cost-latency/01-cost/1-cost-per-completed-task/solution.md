```ts
type Usage = { input_tokens: number; output_tokens: number; cache_read_input_tokens: number; cache_creation_input_tokens: number };
type TaskLog = { taskId: string; status: "done" | "failed"; calls: Usage[] };

const PRICE = { input: 4, output: 20, cacheWrite: 5, cacheRead: 0.2 };   // $/MTok, claude-opus-5-6

const callCost = (u: Usage) => (
  u.input_tokens * PRICE.input + u.output_tokens * PRICE.output +
  u.cache_creation_input_tokens * PRICE.cacheWrite + u.cache_read_input_tokens * PRICE.cacheRead
) / 1_000_000;

export function costPerCompletedTask(tasks: TaskLog[]) {
  const total = tasks.reduce((sum, t) => sum + t.calls.reduce((s, u) => s + callCost(u), 0), 0);
  const done = tasks.filter((t) => t.status === "done").length;
  return { total, done, perCompleted: done === 0 ? Infinity : total / done, perTask: total / tasks.length };
}

const call = (input: number, output: number, read = 0, write = 0): Usage =>
  ({ input_tokens: input, output_tokens: output, cache_read_input_tokens: read, cache_creation_input_tokens: write });

const log: TaskLog[] = [
  { taskId: "T-6001", status: "done", calls: [call(300, 400, 0, 3000), call(500, 350, 3000), call(600, 500, 3000)] },
  { taskId: "T-6002", status: "done", calls: [call(300, 450, 0, 3000), call(700, 300, 3000)] },
  { taskId: "T-6003", status: "failed", calls: Array.from({ length: 12 }, () => call(800, 600, 3000)) },
];

const r = costPerCompletedTask(log);
console.log(`total $${r.total.toFixed(4)}, per task $${r.perTask.toFixed(4)}, per completed task $${r.perCompleted.toFixed(4)}`);
```

```
total $0.2710, per task $0.0903, per completed task $0.1355
```

Put **cost per completed task** on the dashboard. The failed task cost more than the two successful ones together, and that money bought nothing. Cost per task hides it: if failures double, the per-task average barely moves while the cost of each useful result climbs. Cost per completed task moves with both the price of each call and the failure rate, which is what you want an alert to see.
