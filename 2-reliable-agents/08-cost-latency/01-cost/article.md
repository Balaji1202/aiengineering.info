# Cost

A model call costs a fraction of a cent. An agent makes many calls per task, resends its whole conversation on every call, and runs thousands of tasks a day. That's how a feature that cost $3 in testing becomes a line item someone asks about.

This article is about bringing that number down without making the system worse. The order matters: first the changes that cost you nothing in quality, then the ones that trade quality for money, and those only with an eval to tell you what you gave up.

## Measure cost per completed task

The number to optimize is **cost per completed task**, not cost per token or per call:

```text
cost per completed task = (all model spend, including failed and retried tasks) / (tasks that succeeded)
```

This framing catches things per-token prices hide. A cheaper model that fails one task in five still bills for the failures, then for the retries, then for the person who fixes the result. A more expensive model that finishes in four turns instead of nine can be cheaper per task.

Every response carries a `usage` object ([Your first request](info:first-request)). Its four token counts are billed at four different prices:

```ts
import type Anthropic from "@anthropic-ai/sdk";

// USD per million tokens for claude-opus-5-6. Check the pricing page: these change.
const PRICE = { input: 4, output: 20, cacheWrite: 5, cacheRead: 0.2 };

export function costOf(usage: Pick<Anthropic.Usage,
  "input_tokens" | "output_tokens" | "cache_creation_input_tokens" | "cache_read_input_tokens">): number {
  return (
    usage.input_tokens * PRICE.input +
    usage.output_tokens * PRICE.output +
    (usage.cache_creation_input_tokens ?? 0) * PRICE.cacheWrite +
    (usage.cache_read_input_tokens ?? 0) * PRICE.cacheRead
  ) / 1_000_000;
}

console.log(costOf({
  input_tokens: 1_850, output_tokens: 420,
  cache_creation_input_tokens: 0, cache_read_input_tokens: 3_200,
}).toFixed(5));   // 0.01644
```

`output_tokens` includes thinking tokens, even when the thinking text isn't returned to you. On current Opus and Sonnet models thinking is always on, so output is often the largest line ([Thinking and effort](info:thinking-and-effort)).

Add these per call, sum them per task, and store the total with the task, as [Cost and latency tracking](info:cost-latency-tracking) shows. The prices above are for `claude-opus-5-6` at the time of writing: $4 input and $20 output per million tokens, $0.20 for cache reads, and $5 for 5-minute cache writes. Keep prices in one table in your code, and check them against the [pricing page](https://platform.claude.com/docs/en/about-claude/pricing) whenever you change models.

## Why agent loops get expensive

The API is stateless, so every turn of a tool loop resends the system prompt, the tool definitions and the whole conversation so far ([The context window](info:context-window)). A 20-turn task sends its first message 20 times, so cost grows faster than the number of turns.

Here's a model of a task: a 3,000-token prefix (system prompt and tools), 1,200 new tokens of history per turn, and 300 output tokens per turn.

```ts
// What a tool loop costs as it gets longer, with and without prompt caching.
const PRICE = { input: 4, output: 20, cacheWrite: 5, cacheRead: 0.2 };   // $/MTok, claude-opus-5-6
const PREFIX = 3_000;      // system prompt + tool definitions
const PER_TURN = 1_200;    // each turn adds a tool call and its result to the history
const OUTPUT = 300;        // tokens the model writes per turn

function taskCost(turns: number, cached: boolean): number {
  let dollars = 0;
  for (let turn = 1; turn <= turns; turn++) {
    const seenBefore = turn === 1 ? 0 : PREFIX + PER_TURN * (turn - 1);   // already sent last turn
    const fresh = turn === 1 ? PREFIX + PER_TURN : PER_TURN;               // new this turn
    dollars += cached
      ? seenBefore * PRICE.cacheRead + fresh * PRICE.cacheWrite
      : (seenBefore + fresh) * PRICE.input;
    dollars += OUTPUT * PRICE.output;
  }
  return dollars / 1_000_000;
}

for (const turns of [1, 5, 10, 20]) {
  const plain = taskCost(turns, false);
  const cached = taskCost(turns, true);
  console.log(`${String(turns).padStart(2)} turns: $${plain.toFixed(4)} uncached, $${cached.toFixed(4)} cached`);
}
```

```
 1 turns: $0.0228 uncached, $0.0270 cached
 5 turns: $0.1620 uncached, $0.0798 cached
10 turns: $0.4440 uncached, $0.1512 cached
20 turns: $1.3680 uncached, $0.3120 cached
```

Two lessons. Doubling the turns from 10 to 20 triples the uncached cost. And caching makes a single call slightly *more* expensive (writes cost 1.25× the input price) but a long loop several times cheaper. This is a model, not a measurement; your real numbers come from your own `usage` logs.

## Free wins first

These lower cost without changing what the model can do. Apply them before anything else.

### Prompt caching

Caching reprices the part of the prompt the API has already seen: for Opus 5.6, $0.20 instead of $4 per million tokens. It's the largest single lever for agents. [Prompt caching](info:prompt-caching) covers the mechanics; for cost, remember:

- Keep the prefix byte-for-byte stable: tools, then system, then the conversation, appended to and never edited. A timestamp in the system prompt silently turns every read into a write.
- Don't switch models, effort levels or tool sets in the middle of a task. Each one starts the cache over.
- Verify from `usage`, not by reading code. After the first call of a task, `cache_read_input_tokens` should be most of the input.
- When a loop waits for a person between turns (an approval, a customer reply), the default 5-minute cache expires. The 1-hour cache costs 2× the input price to write instead of 1.25×, so it pays only when the gaps are longer than five minutes and shorter than an hour.

### Send less

- **Reference material on demand.** A 20-page policy manual in every request is expensive even when cached. Put it behind a search tool so the model reads only the sections it needs ([When to use RAG](info:when-rag)). Check with your eval: the model now has to go and look, and sometimes it won't.
- **Narrow tools, small results.** `get_order(id)` returning one order beats `list_orders()` returning 200 ([Tool design](info:tool-design)). Every tool result stays in the conversation for the rest of the task.
- **No tool recaps in the system prompt.** Tool definitions are already sent; describing them again in prose costs tokens on every call.

### Shorter output

- **Specify the output shape**, ideally with an example. "Reply with the category name only" or a structured output schema stops the model from narrating ([Schemas](info:schemas)).
- **`max_tokens` is a safety limit, not a cost control.** The model doesn't see it. Setting it low cuts answers off mid-sentence with `stop_reason: "max_tokens"`, and you pay for the broken answer and the retry.

### Batch what nobody is waiting for

The Message Batches API runs requests asynchronously at **50% of the normal price**, and the discount stacks with caching. Most batches finish within an hour and all within 24 hours. Results come back in any order, keyed by your `custom_id`.

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const tickets = [
  { id: "T-5512", body: "My lamp arrived cracked. Order A-10234." },
  { id: "T-5513", body: "Where is my sofa? It's been two weeks." },
];

const batch = await client.messages.batches.create({
  requests: tickets.map((t) => ({
    custom_id: t.id,
    params: {
      model: "claude-opus-5-6",
      max_tokens: 1000,
      messages: [{ role: "user" as const, content: `Summarize this support email in one sentence:\n\n${t.body}` }],
    },
  })),
});
console.log(batch.id, batch.processing_status);
```

Good candidates: nightly summaries, backfills over old tickets, and eval runs. A batch request is a single call, so a tool loop can't run inside it. [Batch processing](info:batch-processing) builds a full batch job: polling, collecting results, and retrying failures.

## Then the trade-offs

From here on, every lever saves money by giving the model less room to think or a smaller model to think with. Use them only with an eval ([Your first eval](info:first-eval)), change one thing at a time, and compare both cost per completed task and pass rate against the previous version.

### Effort

`output_config.effort` (`low`, `medium`, `high`, `xhigh`, `max`; the default is `medium`) controls how much the model thinks and how many tool calls it makes:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 16000,
  output_config: { effort: "low" },
  messages: [{ role: "user", content: "Classify this email as shipping, returns, billing or other: ..." }],
});
console.log(response.usage.output_tokens, response.usage.output_tokens_details?.thinking_tokens);
```

`output_tokens_details.thinking_tokens` tells you how much of the output was thinking. Run your eval at two or three effort levels and compare pass rate and cost per task. On some workloads the results barely change between `low` and `medium`; on hard multi-step work they do. Only your eval can tell which one you have. Sweep effort before you consider a smaller model.

### Model choice and routing

The three current models differ a lot in price: Opus 5.6 at $4/$20, Sonnet 5.6 at $2/$10, and Haiku 5.5 at $0.10/$0.50 per million input/output tokens (for prompts up to 100K tokens). For narrow, high-volume work with checkable output, such as classification, extraction and routing, Haiku is often good enough at a small fraction of the cost ([Limits and choosing a model](info:model-limits)).

A common shape is a **router**: a cheap model decides how hard a request is, and only the hard ones go to the strong model.

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const CHEAP = "claude-haiku-5-5";     // high volume, narrow task
const STRONG = "claude-opus-5-6";     // judgment and multi-step work

async function isSimple(email: string): Promise<boolean> {
  const response = await client.messages.create({
    model: CHEAP,
    max_tokens: 1000,
    output_config: { effort: "low" },
    messages: [{
      role: "user",
      content: `Is this support email a simple order-status question that needs no judgment? Answer yes or no.\n\n<email>\n${email}\n</email>`,
    }],
  });
  const text = response.content.filter((b) => b.type === "text").map((b) => b.text).join("");
  return response.stop_reason === "end_turn" && text.trim().toLowerCase().startsWith("yes");
}

export async function pickModel(email: string): Promise<string> {
  return (await isSimple(email)) ? CHEAP : STRONG;
}
```

The router has its own cost and its own mistakes, and a misrouted hard case can cost more than the router saved. Pick the model per task, not mid-conversation: switching models inside a task starts the cache over. [Workflow patterns](info:workflow-patterns) shows routing in more detail.

```warn header="Price the hard cases, not the average"
On easy requests every model looks the same and the cheapest looks best. The bill is decided by the hard ones: the tasks a cheap model fails, retries, or finishes in three times as many turns. When you compare models, look at cost per completed task on the hardest tenth of your eval set, not only the mean.
```

### Budgets

Put a hard limit on every task: a maximum number of turns and a maximum spend, checked before each model call ([Stopping conditions](info:stopping-conditions)). It doesn't make the typical task cheaper; it stops a confused agent from spending $40 on one email. Set a workspace spend limit in the Claude Console as the outer fence.

```smart header="Other providers"
OpenAI and Gemini also discount cached input and batch jobs, with their own rules: OpenAI, for example, caches long prompt prefixes automatically. Their reasoning models bill thinking as output tokens, as Claude does. The method here (measure cost per completed task, take the free wins, then trade only with an eval) carries over unchanged.
```

## Summary

- Optimize **cost per completed task**, counting failures and retries, not cost per token.
- Compute cost from all four `usage` counts at their own prices, and keep prices in one table.
- Agent loops resend everything each turn, so cost grows faster than the number of turns. Prompt caching is the largest lever.
- Free wins first: caching, sending less, shorter output, and batches (50% off) for work nobody waits for.
- Trade-offs second, each against an eval: lower effort, then a smaller model or a router.
- Cap every task with turn and spend limits, and set a workspace spend limit as the outer fence.
