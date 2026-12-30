```ts
type Report = { overBudgetAt: number | null; growthPerTurn: number; turnsLeft: number };

// Where did the session cross the budget, how fast is it growing now,
// and how many more turns fit before it does (or would)?
export function contextReport(sizes: number[], budget: number, window = 5): Report {
  const index = sizes.findIndex((size) => size > budget);
  const recent = sizes.slice(-(window + 1));
  const growthPerTurn = recent.length > 1
    ? Math.round((recent[recent.length - 1] - recent[0]) / (recent.length - 1))
    : 0;
  const last = sizes[sizes.length - 1] ?? 0;
  const turnsLeft = growthPerTurn > 0 ? Math.max(0, Math.floor((budget - last) / growthPerTurn)) : Infinity;
  return { overBudgetAt: index === -1 ? null : index + 1, growthPerTurn, turnsLeft };
}

console.log(contextReport(sizes, 50_000));
console.log(contextReport(sizes, 150_000));
```

```
{ overBudgetAt: 12, growthPerTurn: 4370, turnsLeft: 0 }
{ overBudgetAt: null, growthPerTurn: 4370, turnsLeft: 19 }
```

Growth over the *last* few turns is what matters: the first turn includes the system prompt and tools, so averaging from turn 1 hides the real rate. Run a report like this over many sessions, not one: the distribution of `turnsLeft` tells you where to set the `trigger` for context editing or compaction, and whether most sessions would ever reach it.
