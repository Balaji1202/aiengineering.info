# Choosing a model

Every request names a model, and that one string decides much of the quality, speed and cost of your feature. This reference collects what the course says about choosing one, and adds a repeatable process for choosing again when new models come out, which they will.

[Limits and choosing a model](info:model-limits) introduced the idea. Here we go further.

## The tiers

Providers offer families of models at different points on a quality/speed/price curve. For Claude, the main lines are:

| Line | Model ID in this course | Good for | Price per 1M tokens (input / output) |
|---|---|---|---|
| Opus | `claude-opus-5-6` | The default for most work: agents, careful writing, analysis, anything where mistakes are costly. | $4 / $20 |
| Sonnet | `claude-sonnet-5-6` | Strong quality at half the price of Opus. A good choice for high-volume tasks that still need judgment. | $2 / $10 |
| Haiku | `claude-haiku-5-5` | Fast and very cheap: classification, routing, extraction, simple LLM-as-judge checks, sub-tasks inside an agent. | $0.10 / $0.50 (prompts up to 100K tokens) |

All three have a 1M-token context window and can write up to 128K tokens per response. Above Opus there's also a more capable and more expensive tier (Fable) for the hardest reasoning and long agentic tasks. Start with Opus, and move up only when your evals at higher effort still fall short.

```warn header="Prices and models change"
The prices above are the list prices when this was written. They change, and so does the line-up. Check the [pricing page](https://platform.claude.com/docs/en/about-claude/pricing) and the [models overview](https://platform.claude.com/docs/en/about-claude/models/overview) before you plan a budget.
```

## Ask the Models API, not your memory

Context window sizes, maximum output, and which features a model supports are available from the API itself. Your code can check them at runtime instead of hard-coding them:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const model = await client.models.retrieve("claude-opus-5-6");

console.log(model.display_name);       // Claude Opus 5.6
console.log(model.lifecycle);          // active
console.log(model.max_input_tokens);   // 1000000
console.log(model.max_tokens);         // 128000
console.log(model.capabilities?.structured_outputs.supported);   // true
console.log(model.capabilities?.effort.xhigh?.supported);        // true
```

To see every model your organization can use:

```ts
for await (const model of client.models.list()) {
  if (model.lifecycle !== "active") continue;
  console.log(`${model.id.padEnd(20)} ${model.max_input_tokens} in / ${model.max_tokens} out`);
}
```

The SDK fetches further pages as you iterate. `lifecycle` is `active`, `deprecated` or `retired`; a deprecated model still works but has a retirement date, so plan to move off it.

## Four questions

When you choose a model for a feature, answer these in order.

**1. What does a mistake cost?** A wrong category on a ticket that a human will see anyway is cheap. A wrong refund decision isn't. The higher the cost of an error, the more a stronger model (and higher [effort](info:thinking-and-effort)) is worth.

**2. How many requests?** Cost scales with volume. A feature called 100 times a day can use the best model without anyone noticing the bill; one called a million times a day can't.

**3. Who's waiting?** A customer watching a chat window needs a fast first token. A nightly job doesn't care, and can use [batch processing](info:long-running-tasks) at half price.

**4. What does the task need?** Long documents need a large context window; PDFs and photos need vision; an agent needs reliable tool use. Check with the Models API.

## Do the arithmetic

Before you choose, estimate the cost per day. Here's Larkspur's ticket classifier at 10,000 tickets a day, about 600 input tokens and 50 output tokens each:

```ts
// USD per million tokens. Prices change: check the pricing page before you rely on them.
const PRICES = {
  "claude-opus-5-6": { input: 4, output: 20 },
  "claude-sonnet-5-6": { input: 2, output: 10 },
  "claude-haiku-5-5": { input: 0.1, output: 0.5 },
} as const;

type Model = keyof typeof PRICES;

function dailyCost(model: Model, requestsPerDay: number, inputTokens: number, outputTokens: number): number {
  const price = PRICES[model];
  const perRequest = (inputTokens * price.input + outputTokens * price.output) / 1_000_000;
  return perRequest * requestsPerDay;
}

// 10,000 tickets a day, ~600 input tokens and ~50 output tokens each.
for (const model of Object.keys(PRICES) as Model[]) {
  console.log(`${model.padEnd(18)} $${dailyCost(model, 10_000, 600, 50).toFixed(2)} per day`);
}
```

```
claude-opus-5-6    $34.00 per day
claude-sonnet-5-6  $17.00 per day
claude-haiku-5-5   $0.85 per day
```

Use real token counts from your logs (`usage` on each response) rather than guesses, and remember that thinking tokens are output tokens. [Cost](info:cost) goes much further, including caching and batching.

## Measure on your task

Price tables and benchmarks tell you about *average* tasks. Yours isn't average. The only reliable way to choose is to run your own examples:

1. Build an eval set from real inputs ([A first eval](info:first-eval), [Eval datasets](info:eval-datasets)).
2. Run it on two or three candidate models, at the effort levels you'd use.
3. Compare quality, latency (p50 and p95) and cost per task.
4. Pick the cheapest model that meets your quality bar, not the best model you can afford.

Often the result is a mix: a cheap, fast model for the high-volume first step (classification, routing) and a stronger model for the steps where judgment matters (drafting the reply, deciding on a refund). [Workflow patterns](info:workflow-patterns) calls this **routing**.

```smart header="Cheaper isn't always cheaper"
In agents, a stronger model often finishes a task in fewer turns and fewer tool calls. Its price per token is higher, but its price per *completed task* can be lower. Measure cost per task, not cost per request.
```

## Re-evaluate on a schedule

New models arrive several times a year, and old ones are deprecated and retired. Treat the model ID like a dependency version:

- **Keep it in one place.** A constant or a config value, logged with every request, as [Prompts as code](info:prompts-as-code) recommends.
- **Use the alias.** IDs like `claude-opus-5-6` are stable names for a model version. Don't build IDs from strings or guess them; a typo is a 404.
- **Upgrade through your evals.** When a new model is released, run your eval set on it. Prompts tuned for one model sometimes need adjusting for the next, and some API parameters change between generations; the provider's migration guide lists them.
- **Watch the lifecycle.** A deprecated model has a retirement date. Code that's still calling it on that date stops working.

```smart header="Other providers"
Every provider has the same structure: a flagship model, a mid-tier and a small, cheap one, with a models endpoint and a deprecation schedule. Your evals are what make switching providers a measured decision rather than a leap of faith. Keep model calls behind one function in your code, and a switch touches one file.
```

## Summary

- Opus (`claude-opus-5-6`) is the default; Sonnet (`claude-sonnet-5-6`) costs half as much; Haiku (`claude-haiku-5-5`) is fast and very cheap for high-volume simple tasks.
- Get context windows, output limits and capabilities from the Models API at runtime, not from memory.
- Choose by the cost of a mistake, the volume, who is waiting, and what the task needs. Do the cost arithmetic with real token counts.
- Measure candidates on your own eval set and pick the cheapest model that meets your quality bar. Mixing models per step is common.
- Treat the model ID as a dependency: one place, logged, and upgraded through your evals.
