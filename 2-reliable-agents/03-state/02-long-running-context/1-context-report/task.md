importance: 4

---

# A context report

Your agent logs the full prompt size of every turn (`promptTokens(response.usage)`). For one claim review session, the log gives:

```ts
const sizes = [5_912, 9_840, 13_115, 17_602, 21_480, 26_031, 29_877, 34_260, 38_447, 42_918,
               47_305, 51_660, 55_812, 60_391, 64_770];
```

Write `contextReport(sizes, budget)` that returns:

- `overBudgetAt`: the first turn (counting from 1) whose prompt passed the budget, or `null`;
- `growthPerTurn`: the average growth over the last 5 turns, rounded;
- `turnsLeft`: how many more turns fit under the budget at that rate (0 if it's already over).

Print the report for budgets of 50,000 and 150,000 tokens. No API calls needed.
