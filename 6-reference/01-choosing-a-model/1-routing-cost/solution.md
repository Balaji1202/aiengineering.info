```ts
const PRICES = {
  "claude-opus-5-6": { input: 4, output: 20 },
  "claude-haiku-5-5": { input: 0.1, output: 0.5 },
} as const;

type Model = keyof typeof PRICES;

function cost(model: Model, inputTokens: number, outputTokens: number): number {
  const price = PRICES[model];
  return (inputTokens * price.input + outputTokens * price.output) / 1_000_000;
}

const TICKETS = 10_000;

// Plan A: Opus classifies and drafts a reply for every ticket.
const planA = TICKETS * (cost("claude-opus-5-6", 600, 50) + cost("claude-opus-5-6", 2_000, 400));

// Plan B: Haiku classifies every ticket; Opus drafts replies for the 30% that need one.
const planB = TICKETS * cost("claude-haiku-5-5", 600, 50) + TICKETS * 0.3 * cost("claude-opus-5-6", 2_000, 400);

console.log(`Plan A: $${planA.toFixed(2)} per day`);
console.log(`Plan B: $${planB.toFixed(2)} per day`);
```

```
Plan A: $194.00 per day
Plan B: $48.85 per day
```

Most of the saving doesn't come from the cheaper classifier, which saves about $33 a day. It comes from *not drafting replies that aren't needed*: drafting is the expensive step, and Plan B does it for 30% of tickets instead of all of them.

Before switching, check:

- **Classifier quality on Haiku.** Run your classification eval on both models. A wrong route is expensive in a different way: a ticket that needed a reply and didn't get one.
- **The 30% figure.** Measure it from real traffic instead of assuming it.
- **The real token counts.** Take them from `usage` in your logs, thinking tokens included.
- **Latency.** Two calls in sequence can be slower than one for the tickets that need both.

This is the routing pattern from [Workflow patterns](info:workflow-patterns), and the kind of decision [Cost](info:cost) is about.
