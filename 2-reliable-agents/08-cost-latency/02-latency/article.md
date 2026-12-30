# Latency

A support agent that drafts a reply in 4 seconds feels instant. One that takes 40 seconds gets its browser tab closed. For background work, such as a returns agent running from a queue, nobody watches each task, but slow tasks still pile up, hold leases, and delay the customer's email.

As with [cost](info:cost), latency work starts with measuring where the time goes, then applies changes that don't hurt quality before changes that do.

## What a wait is made of

Four measurements describe one model call:

- **Time to first token**: from sending the request until the response starts.
- **Time to first visible output**: until the first text (or tool call) arrives that a person or your code can use. Current Opus and Sonnet models think before they answer, so this can be several seconds later than the first token ([Thinking and effort](info:thinking-and-effort)).
- **Output speed**: tokens per second once the response is flowing, thinking included.
- **Time to finish**: until the response is complete.

For an agent, the wait that matters is the whole task. A rough model:

```text
task time ≈ calls × time to first token
          + output tokens ÷ output speed
          + everything outside the model (tools, network, queues, retries)
```

That gives five ways to make a task faster: fewer calls, a shorter time to first token, fewer output tokens, faster output, and less time outside the model. The formula tells you where to look; only measurement tells you what a change actually did.

## Measure first

Time a streamed call and record when the first text arrives and when the response ends:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();
const start = performance.now();
let firstText: number | undefined;

const stream = client.messages.stream({
  model: "claude-opus-5-6",
  max_tokens: 2000,
  messages: [{ role: "user", content: "Write a two-sentence reply to a customer whose lamp arrived cracked." }],
});
stream.on("text", () => { firstText ??= performance.now() - start; });

const message = await stream.finalMessage();
const totalMs = performance.now() - start;
const outputTokens = message.usage.output_tokens;

console.log({
  firstTextMs: Math.round(firstText ?? totalMs),
  totalMs: Math.round(totalMs),
  outputTokens,
  thinkingTokens: message.usage.output_tokens_details?.thinking_tokens ?? 0,
});
```

Run it a few times: single timings vary a lot with load and time of day. In an agent, record these per call as span attributes ([Tracing](info:tracing)) and roll them up per task.

Look at percentiles, not averages. A handful of slow tasks can hide behind a reasonable mean:

```ts
export function percentile(values: number[], p: number): number {
  const sorted = [...values].sort((a, b) => a - b);
  const index = Math.ceil((p / 100) * sorted.length) - 1;
  return sorted[Math.max(0, index)];
}

const taskSeconds = [4.1, 3.8, 5.2, 4.4, 3.9, 21.7, 4.0, 4.6, 5.0, 3.7, 4.2, 18.3, 4.8, 4.3, 3.6, 4.5, 4.9, 5.4, 4.1, 4.0];
console.log("p50:", percentile(taskSeconds, 50));
console.log("p95:", percentile(taskSeconds, 95));
console.log("mean:", (taskSeconds.reduce((a, b) => a + b, 0) / taskSeconds.length).toFixed(2));
```

```
p50: 4.3
p95: 18.3
mean: 5.92
```

The typical task takes 4.3 seconds; one in twenty takes over 18. The mean of 5.9 describes neither. The typical wait and the slow tail usually have different causes and different fixes, so find out *why* the slow tasks are slow before changing anything: more turns? a slow tool? a retry after a 429? [Cost and latency tracking](info:cost-latency-tracking) covers percentiles and dashboards in detail.

## Make the wait feel shorter: stream

If a person watches the answer appear, stream it ([Streaming](info:streaming)). Streaming doesn't make the task finish sooner, but the first words show up as soon as they're written instead of after the last one. For a chat reply that takes 6 seconds to finish, the difference between a blank screen for 6 seconds and text from the second or third second is the difference users notice.

While the model is thinking, there's no text to stream. Show a status ("Looking up your order...") driven by your own events, such as tool calls starting, so the screen isn't idle.

## Fewer calls

In an agent loop, each model call pays its own time to first token and its own thinking. Cutting a call often saves more than speeding one up.

**Prefetch what you already know.** If the returns agent always starts by looking up the order, and the order ID is in the email, do the lookup before the first model call and include the result:

```ts
import type Anthropic from "@anthropic-ai/sdk";

type Order = { id: string; status: string };
declare function getOrder(id: string): Promise<Order | undefined>;

// The first thing the agent always does is look up the order. If the ID is
// in the email, do it before the first model call and include the result.
export async function firstUserMessage(email: string): Promise<Anthropic.MessageParam> {
  const id = email.match(/\bA-\d{5}\b/)?.[0];
  const order = id ? await getOrder(id) : undefined;
  return {
    role: "user",
    content: `<customer_email>\n${email}\n</customer_email>\n\n` +
      (order ? `<order>\n${JSON.stringify(order)}\n</order>` : "No order ID found in the email."),
  };
}
```

That removes one full round trip per task. The first call now reads more input, and the lookup must still respect your permission rules ([Least privilege](info:least-privilege)).

**Move steps that need no judgment into code.** Formatting a date, computing a refund amount or looking up a record by key doesn't need a model. A [workflow](info:workflows-vs-agents) with one model call is usually much faster than an agent that makes five.

**Return more per tool call.** A tool that accepts several order IDs at once, or returns the fields the task needs in one result, saves turns. Balance it against bigger results staying in the context.

## Run independent tools concurrently

When the model asks for several tools in one turn ([The tool loop](info:tool-loop)), the time saved depends on your code. Run them one after another and you wait for the sum; run them together and you wait for the slowest.

```ts
// Three read-only lookups the model asked for in one turn.
const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));

const tools: Record<string, (input: { order_id: string }) => Promise<string>> = {
  get_order: async ({ order_id }) => { await sleep(300); return `order ${order_id}`; },
  get_shipment: async ({ order_id }) => { await sleep(400); return `shipment for ${order_id}`; },
  search_policy: async () => { await sleep(250); return "returns within 30 days"; },
};

const calls = [
  { id: "toolu_1", name: "get_order", input: { order_id: "A-10234" } },
  { id: "toolu_2", name: "get_shipment", input: { order_id: "A-10234" } },
  { id: "toolu_3", name: "search_policy", input: { order_id: "A-10234" } },
];

let start = performance.now();
for (const call of calls) await tools[call.name](call.input);
console.log(`one after another: ${Math.round(performance.now() - start)} ms`);

start = performance.now();
const results = await Promise.all(calls.map(async (call) => ({
  type: "tool_result" as const,
  tool_use_id: call.id,
  content: await tools[call.name](call.input),
})));
console.log(`concurrently:      ${Math.round(performance.now() - start)} ms`);
console.log(results.map((r) => r.tool_use_id).join(", "));
```

A typical result:

```
one after another: 955 ms
concurrently:      402 ms
toolu_1, toolu_2, toolu_3
```

`Promise.all` keeps the results in the order of the calls, and all of them go back to the model in one user message, as the API requires.

```warn header="Only for independent, read-only tools"
Running `create_return_label` and `issue_refund` at the same time is a bug: the refund tool checks that a label exists. Run side-effecting tools, and tools whose order matters, one at a time. The first task below separates the two.
```

## Fewer tokens, faster tokens

- **Prompt caching** shortens the time to first token, because the cached prefix doesn't have to be processed again ([Prompt caching](info:prompt-caching)). The gain grows with the size of the cached prefix: noticeable for a long system prompt and many tools, possibly too small to measure for a short one.
- **Shorter output.** Every output token, thinking included, takes time to generate. An output schema, an example of the expected length, and no commentary between tool calls all cut output tokens.
- **Lower effort.** `output_config: { effort: "low" }` means less thinking and often fewer tool calls, so each call finishes sooner ([Cost](info:cost)). It's a trade: check it on your eval.
- **A smaller model.** Haiku 5.5 is built for high-volume, latency-sensitive work such as classification and routing. A faster model isn't automatically a faster *task*: if it needs more turns or fails more often, the task takes longer. Measure the whole task.

## The slow tail

The p95 is often driven by things outside the model:

- **Retries.** The SDK retries 429 and 5xx errors with backoff ([API errors](info:api-errors)). One retry adds seconds. Watch your rate-limit headroom, and log retries so you can see them.
- **Slow tools.** Put a timeout on every tool call and treat a timeout as a tool error the model can work around ([Timeouts and partial failure](info:timeouts-partial-failure)).
- **Long tasks.** A turn limit bounds the worst case ([Stopping conditions](info:stopping-conditions)).
- **Cold caches.** The first request after a quiet period pays full price and full latency. If that first request is user-facing and slow, look at the cache options in [Prompt caching](info:prompt-caching).

Compare changes in the same run, on the same tasks, interleaved, rather than against last week's numbers: service speed varies by hour, and a change smaller than that variation is noise.

```smart header="Other providers"
The same model applies everywhere: time to first token, output speed, and the number of calls. Providers differ in what they offer to move each one, such as priority tiers, faster model variants or caching behavior, and in how they report timing. Measure the same four numbers on each, from your own client, before comparing them.
```

## Summary

- Measure time to first token, time to first visible output, output speed and time to finish, per call and per task. Report p50 and p95, not the mean.
- Stream anything a person watches; it shortens the wait they feel, not the task.
- Fewer calls usually beats faster calls: prefetch what you know, move judgment-free steps to code, return more per tool call.
- Run independent read-only tools concurrently and return all results in one message. Keep side-effecting tools sequential.
- Caching, shorter output, lower effort and smaller models each help; the last two trade quality, so check them on an eval.
- Find out why the slow tail is slow before you fix it: retries, slow tools, long tasks and cold caches are common causes.
