```ts
type Usage = { input_tokens: number; output_tokens: number };
type Price = { inputPerMillion: number; outputPerMillion: number };

// USD per 1M tokens. Prices change: check the pricing page.
const PRICES: Record<string, Price> = {
  "claude-opus-5-6": { inputPerMillion: 4, outputPerMillion: 20 },
  "claude-sonnet-5-6": { inputPerMillion: 2, outputPerMillion: 10 },
  "claude-haiku-5-5": { inputPerMillion: 0.1, outputPerMillion: 0.5 },
};

function costUsd(model: string, usage: Usage): number {
  const price = PRICES[model];
  if (!price) {
    throw new Error(`No price for ${model}`);
  }
  return (usage.input_tokens * price.inputPerMillion + usage.output_tokens * price.outputPerMillion) / 1_000_000;
}

function monthlyCost(model: string, perTicket: Usage, ticketsPerDay: number): number {
  return costUsd(model, perTicket) * ticketsPerDay * 30;
}

const perTicket = { input_tokens: 2500, output_tokens: 400 };

for (const model of Object.keys(PRICES)) {
  console.log(`${model.padEnd(18)} $${monthlyCost(model, perTicket, 600).toFixed(2)}`);
}
```

```
claude-opus-5-6    $324.00
claude-sonnet-5-6  $162.00
claude-haiku-5-5   $8.10
```

Notice that on Opus the 400 output tokens cost almost as much as the 2,500 input tokens ($0.008 vs $0.010 per ticket), because output is priced five times higher. Asking for a shorter answer is a real cost lever.

What the numbers tell you: the cost range is wide, so the model choice matters for this feature's budget.

What they *don't* tell you: whether the cheaper models classify Larkspur's tickets well enough. A misrouted refund request costs more than a few cents. The right way to decide is to measure each model's accuracy on a set of real tickets ([A first eval](info:first-eval)) and then pick the cheapest one that meets the bar. [Limits and choosing a model](info:model-limits) comes back to this.
