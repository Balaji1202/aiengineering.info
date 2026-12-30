# Cost and latency tracking

Two questions come up in every review of an AI feature: "what does it cost?" and "is it fast enough?". "About a cent per call" and "it feels quick" aren't answers. An agent that makes six model calls per task, retries some of them and escalates a third of its tasks to humans can cost ten times what a single call suggests.

In this article we turn the `usage` block of every response into dollars, add them up per task, measure how long users wait, and decide what deserves a dashboard and an alert. [Cost](info:cost) and [Latency](info:latency) later show how to bring the numbers down; here we make sure you have the numbers.

## From tokens to dollars

Every response carries a `usage` object (see [Your first request](info:first-request)). With [prompt caching](info:prompt-caching) there are four token counts, each billed at its own rate:

| Field | Billed at |
|---|---|
| `input_tokens` | the input price (it doesn't include cached tokens) |
| `cache_creation_input_tokens` | about 1.25× the input price (5-minute cache) |
| `cache_read_input_tokens` | a fraction of the input price |
| `output_tokens` | the output price, which includes thinking tokens |

Put the prices in one table, in one file:

```ts
import type Anthropic from "@anthropic-ai/sdk";

// USD per million tokens. Check https://platform.claude.com/docs/en/about-claude/pricing
// and update this table when prices change.
const PRICES: Record<string, { input: number; output: number; cacheWrite: number; cacheRead: number }> = {
  "claude-opus-5-6":   { input: 4.0,  output: 20.0, cacheWrite: 5.0,   cacheRead: 0.2 },
  "claude-sonnet-5-6": { input: 2.0,  output: 10.0, cacheWrite: 2.5,   cacheRead: 0.1 },
  "claude-haiku-5-5":  { input: 0.1,  output: 0.5,  cacheWrite: 0.125, cacheRead: 0.01 },
};

export function costOf(model: string, usage: Anthropic.Usage, batch = false): number {
  const price = PRICES[model];
  if (!price) throw new Error(`No price for model ${model}`);
  const dollars =
    (usage.input_tokens * price.input +
      (usage.cache_creation_input_tokens ?? 0) * price.cacheWrite +
      (usage.cache_read_input_tokens ?? 0) * price.cacheRead +
      usage.output_tokens * price.output) / 1_000_000;
  return batch ? dollars / 2 : dollars;
}
```

A typical returns-agent turn reads 8,000 cached tokens (system prompt and tools), 1,200 new tokens, and writes 350:

```ts
console.log(costOf("claude-opus-5-6", usage).toFixed(4));   // 0.0134
```

The `batch` flag halves the price for [Message Batches](info:long-running-tasks), which cost 50% of the standard rate.

```warn header="Prices change"
The numbers above are a snapshot from December 2026. Prices change, some models charge more for very long prompts (Haiku 5.5's rates above apply to prompts of 100K tokens or fewer), and features such as fast mode or web search add their own charges. Keep the table in one place, link the pricing page next to it, and treat the result as an estimate. Your Claude Console usage and cost reports are the source of truth for billing.
```

Throw an error for an unknown model rather than returning 0. A cost tracker that silently reports $0 for a new model is worse than none.

## Cost per task, not per call

Log the cost with each call, along with the task ID, as in [Logging](info:logging). Then the useful number is the sum per task:

```sql
SELECT task_id, SUM(cost_usd) AS cost, COUNT(*) AS calls
FROM model_calls
GROUP BY task_id
ORDER BY cost DESC
LIMIT 20;
```

The most expensive tasks are usually the interesting ones: an agent that looped, retried a failing tool ten times, or dragged a huge tool result through every turn.

The number to report to the business is **cost per completed task**: all the money spent, divided by the tasks that actually finished. Tasks that failed or were escalated to a human still cost money, and someone has to pay for them. If the agent spends $0.12 in total on four return requests and completes two, the cost per completed return is $0.06, not the $0.03 average per task. Task 1 below builds this calculation.

## Measuring latency

For a user, latency means two different things:

- **Time to first token (TTFT)**: how long until the response starts arriving. With streaming, this is how long the user stares at a spinner.
- **Total time**: how long until the response is complete, or, for an agent, until the whole task is done.

You can only see TTFT when you [stream](info:streaming). Record the time of the first content event:

```ts
import Anthropic from "@anthropic-ai/sdk";
import { costOf } from "./pricing.ts";
import { log } from "./log.ts";

const client = new Anthropic();

export async function timedCall(params: Anthropic.MessageStreamParams, taskId: string) {
  const started = performance.now();
  let firstTokenMs: number | undefined;

  const stream = client.messages.stream(params);
  for await (const event of stream) {
    if (firstTokenMs === undefined && event.type === "content_block_delta") {
      firstTokenMs = performance.now() - started;
    }
  }
  const message = await stream.finalMessage();
  const totalMs = performance.now() - started;

  log("info", "model_call", {
    task_id: taskId,
    model: message.model,
    request_id: stream.request_id,
    ttft_ms: Math.round(firstTokenMs ?? totalMs),
    total_ms: Math.round(totalMs),
    output_tokens: message.usage.output_tokens,
    cost_usd: Number(costOf(message.model, message.usage).toFixed(6)),
  });
  return message;
}
```

```smart header="Thinking moves the first visible word"
Current Opus and Sonnet models think before they answer. The first `content_block_delta` may belong to a thinking block, and the first word the user can read arrives later. If a person watches the output, also record the time of the first `text_delta`; [Thinking and effort](info:thinking-and-effort) explains how effort changes it.
```

## Percentiles, not averages

Averages hide the experience that matters. Ten TTFT measurements from a Larkspur chat:

```ts
const ttftMs = [820, 910, 760, 1340, 880, 790, 2950, 870, 905, 840];
```

The average is 1,107 ms, which describes none of these requests. Percentiles describe them better:

- **p50** (the median): half the requests are faster. The typical experience.
- **p95**: 95% are faster. The experience of the unlucky one in twenty.
- **p99**: the worst one in a hundred. Needs plenty of data to be meaningful.

A simple implementation (nearest rank):

```ts
export function percentile(values: number[], p: number): number {
  if (values.length === 0) throw new Error("No values");
  const sorted = [...values].sort((a, b) => a - b);
  const index = Math.ceil((p / 100) * sorted.length) - 1;
  return sorted[Math.max(0, index)];
}

console.log(percentile(ttftMs, 50), percentile(ttftMs, 95));   // 870 2950
```

Most users wait under a second; one in twenty waits three. That's the number to work on. With ten samples, p95 is simply the slowest one; in production you'll compute it over thousands. Your metrics backend computes percentiles for you, as long as you record each measurement rather than a pre-computed average.

## Metrics, dashboards and alerts

Logs work for questions you ask after the fact. For a live dashboard, record **metrics** too. OpenTelemetry has a metrics API next to the tracing one:

```ts
import { metrics } from "@opentelemetry/api";

const meter = metrics.getMeter("larkspur-support");
const ttftHistogram = meter.createHistogram("larkspur.model.time_to_first_token", { unit: "ms" });
const costCounter = meter.createCounter("larkspur.model.cost", { unit: "USD" });

ttftHistogram.record(firstTokenMs, { model: message.model });
costCounter.add(cost, { model: message.model });
```

A histogram keeps the distribution, so the backend can draw p50 and p95 over time. Like tracing, metrics need a meter provider and an exporter registered at startup; your observability platform's docs show the setup.

A first dashboard for an agent needs only a few charts:

- Cost per hour, by model
- Cost per completed task, by day
- TTFT p50 and p95, and task duration p50 and p95
- Tasks by outcome (completed, escalated, failed)
- Errors by type (429, 529, timeouts, tool failures)

Alerts should fire on things a person must act on:

- **Spend**: today's cost is well above the usual level. A looping agent can burn a month's budget in an afternoon. Also set spend limits in the Claude Console, so there's a hard stop even if your alert is missed.
- **Latency**: p95 above your target for 15 minutes, with enough samples to trust it.
- **Errors**: the error rate or the share of escalations jumps.

```warn header="Alert on sustained problems"
A single slow request isn't an incident. Alert on a percentile over a time window, and only when there are enough samples. Otherwise the alert fires on noise, people learn to ignore it, and they ignore it on the day it matters.
```

## Summary

- Turn `usage` into dollars with one price table; count cache writes, cache reads and output separately, and halve the price for batches.
- Sum cost per task, and report cost per **completed** task: failed and escalated tasks still cost money.
- Measure TTFT with streaming and total time per call and per task.
- Use percentiles (p50, p95), not averages, and record raw measurements so the backend can compute them.
- Dashboard cost, latency, outcomes and errors; alert on sustained problems, and set Console spend limits as a backstop.
