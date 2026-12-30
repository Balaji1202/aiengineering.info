# Tokens

A language model doesn't read characters or words. It reads **tokens**: chunks of text, usually a word, part of a word, or a piece of punctuation. Tokens are the unit of everything you'll measure: the price of a request, the size limit of a request, the length of an answer, and much of its latency.

You don't need to know how tokenizers work inside. You need to know roughly what a token is, how to count them, and why the count matters for your design.

## What a token looks like

Before the model sees your text, a **tokenizer** splits it into pieces from a fixed vocabulary and turns each piece into a number. Common words are usually one token. Rare words, names, and order IDs get split into several.

An illustration (the exact split depends on the model's tokenizer, so treat this as a picture, not a fact):

```
"The oak side table arrived cracked."
→ ["The", " oak", " side", " table", " arrived", " cracked", "."]

"Order A-10234"
→ ["Order", " A", "-", "102", "34"]
```

Notice the spaces belong to tokens, and the order ID costs more tokens than its length suggests. Numbers, IDs, code and unusual spellings are "expensive" text.

The model also *produces* text one token at a time. When it writes "Your replacement is on its way", it's choosing one token, then the next, then the next. [Sampling](info:sampling) looks at how each choice is made.

```smart header="A rough rule of thumb"
For ordinary English prose, a token is often around three-quarters of a word, or about four characters. That's good for a back-of-the-envelope estimate ("a 2,000-word policy is a few thousand tokens"), but don't use it for anything that matters. Count instead.
```

## Counting tokens

The SDK can count tokens for you, using the same tokenizer as the model. `client.messages.countTokens` takes the same `model`, `messages` (and `system` and `tools`, if you have them) as a real request, and returns the input token count without running the model:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const email = `Hi, I ordered the oak side table (order A-10234) two weeks ago.
It arrived today with a cracked leg. Can I get a replacement? - Maya`;

const count = await client.messages.countTokens({
  model: "claude-opus-5-6",
  messages: [{ role: "user", content: `Summarize this support email in one sentence:\n\n${email}` }],
});

console.log(count.input_tokens);
```

It prints a single number, a few dozen for this email. Token counts are **model-specific**: different model families use different tokenizers, so always count with the model you'll actually call.

After a real request, you don't need to count: the response's `usage` field tells you exactly what you were billed for ([Your first request](info:first-request)). Use `countTokens` *before* a request, when you need to decide something: will this document fit, should I trim the history, which model can afford this?

The token counting endpoint is free to use, subject to its own rate limits; check the [token counting docs](https://platform.claude.com/docs/en/build-with-claude/token-counting) for current terms. Treat its number as a close estimate: the `usage` on the real response is what you're billed.

```warn header="Don't count Claude tokens with another provider's tokenizer"
Libraries like `tiktoken` implement OpenAI's tokenizers. They give wrong numbers for Claude models, usually too low, and much too low for code and non-English text. Use `countTokens`, or the `usage` field of real responses.
```

## Why tokens matter

### Price

You pay per token, with separate prices for input (what the model reads) and output (what it writes). Output tokens cost several times more than input tokens. With prices quoted per million tokens, a cost function is a few lines:

```ts
type Usage = { input_tokens: number; output_tokens: number };
type Price = { inputPerMillion: number; outputPerMillion: number };

// USD per 1M tokens. Prices change: check the pricing page.
const PRICES: Record<string, Price> = {
  "claude-opus-5-6": { inputPerMillion: 4, outputPerMillion: 20 },
  "claude-haiku-5-5": { inputPerMillion: 0.1, outputPerMillion: 0.5 },
};

function costUsd(model: string, usage: Usage): number {
  const price = PRICES[model];
  if (!price) {
    throw new Error(`No price for ${model}`);
  }
  return (usage.input_tokens * price.inputPerMillion + usage.output_tokens * price.outputPerMillion) / 1_000_000;
}

const usage = { input_tokens: 1200, output_tokens: 300 };
console.log(costUsd("claude-opus-5-6", usage).toFixed(4));            // 0.0108
console.log((costUsd("claude-opus-5-6", usage) * 20_000).toFixed(2)); // 216.00
```

About a cent per ticket sounds like nothing, until you multiply by 20,000 tickets a month. The numbers above are the list prices at the time of writing; they change, and some features (caching, batches) change the effective price. Keep prices in configuration and check the [pricing page](https://platform.claude.com/docs/en/about-claude/pricing).

The bigger lesson: in an LLM system, **cost scales with tokens, not with requests**. A prompt that pastes the full return policy into every call, or an agent that re-sends a long history on every turn, costs more than its request count suggests. [Prompt caching](info:prompt-caching) and [Keeping context small](info:small-context) are about exactly this.

### Limits

Every model has a maximum number of tokens it can handle in one request, its [context window](info:context-window), and a maximum it can write in one response. `max_tokens` in your request is counted in tokens too. When you set `max_tokens: 1000`, you're saying "at most 1,000 tokens of output", not characters or words.

### Latency

The model writes output one token at a time, so a long answer takes longer than a short one. Reading input is much faster per token than writing output, but a very large input still adds time before the first token appears. If a feature feels slow, asking for a shorter answer is often the cheapest fix ([Latency](info:latency)).

## Not all text costs the same

The tokenizer's vocabulary is learned mostly from English text and code, so English prose packs efficiently. Many other languages, especially those not written in the Latin alphabet, need noticeably more tokens for the same meaning. JSON with lots of punctuation and IDs is also token-hungry.

If Larkspur sells in Japan, its Japanese tickets will cost more per message than its English ones. Don't guess by how much: measure with your own data.

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const texts = {
  english: "My sofa arrived with a torn cushion. I would like a replacement, please.",
  german: "Mein Sofa kam mit einem gerissenen Kissen an. Ich hätte gern einen Ersatz, bitte.",
  japanese: "ソファのクッションが破れた状態で届きました。交換をお願いします。",
  json: JSON.stringify({ orderId: "A-10234", items: [{ sku: "SOFA-GRY-3", qty: 1, price: 899 }] }),
};

for (const [name, text] of Object.entries(texts)) {
  const { input_tokens } = await client.messages.countTokens({
    model: "claude-opus-5-6",
    messages: [{ role: "user", content: text }],
  });
  console.log(`${name.padEnd(9)} ${String(text.length).padStart(4)} chars  ${input_tokens} tokens`);
}
```

Run it and compare tokens per character across the rows. Then do the same with a sample of your real tickets in each language before you estimate a budget.

```smart header="Other providers"
Every provider bills by tokens, but each model family has its own tokenizer, so the same text gives different counts at OpenAI, Google and Anthropic, and sometimes between model generations from the same provider. A price per million tokens is only comparable across providers once you've counted your own text with each one.
```

## Summary

- Models read and write **tokens**: words, parts of words and punctuation. IDs, numbers, code and non-English text usually take more tokens per character.
- Count tokens with `client.messages.countTokens` using the model you'll call; read actual usage from `response.usage`.
- Never use another provider's tokenizer to count Claude tokens.
- Tokens drive **price** (input and output priced separately, output higher), **limits** (context window, `max_tokens`) and **latency** (output is written one token at a time).
- Keep prices in configuration and measure with your own data; don't hard-code assumptions.
