Replace `maxTokens` with `maxUsd` and keep the prices in one place:

```ts
export type Limits = { maxTurns: number; maxUsd: number; maxMs: number; maxRepeats: number };

// USD per million tokens for claude-opus-5-6. Prices change: check the pricing page.
const PRICE = { input: 4, output: 20 };

const defaults: Limits = { maxTurns: 15, maxUsd: 0.5, maxMs: 120_000, maxRepeats: 3 };
```

Track cost next to tokens:

```ts
let usd = 0;
// ...
if (usd > limits.maxUsd) return { status: "stopped", reason: `cost limit ($${usd.toFixed(4)})`, turns: turn - 1, tokens };
// ...
tokens += response.usage.input_tokens + response.usage.output_tokens;
usd += (response.usage.input_tokens * PRICE.input + response.usage.output_tokens * PRICE.output) / 1_000_000;
```

The test:

```ts
const reader = fakeClaude((_request, call) => ({
  stop_reason: "tool_use",
  content: [{ type: "tool_use", id: `t${call}`, name: "search_policy", input: { query: `w${call}` } }],
  usage: { input_tokens: 20_000 + call * 5_000, output_tokens: 300 },
}));
console.log(await runAgent(reader, "Summarize every policy"));
```

```
{
  status: 'stopped',
  reason: 'cost limit ($0.6300)',
  turns: 5,
  tokens: 151500
}
```

After four turns the run had cost $0.464, under the limit, so a fifth turn started; after it, the total was $0.63 and the check before turn six stopped the agent. A budget checked *before* each call can be overshot by one turn. If you must never exceed it, estimate the next turn's cost first: [count the tokens](info:tokens) of the request and stop if the estimate would cross the line.

This simple formula ignores [prompt caching](info:prompt-caching): with caching, `usage` also reports `cache_read_input_tokens` and `cache_creation_input_tokens`, priced differently. [Cost and latency tracking](info:cost-latency-tracking) does the full calculation.
