# Logging

[Tracing](info:tracing) shows the shape of one task. Logs answer a different kind of question: "how many refunds did the agent issue yesterday?", "which tasks hit `max_tokens`?", "what happened to ticket T-5512 at 14:02?". They're cheaper than traces, every platform collects them, and they're usually the first thing you open during an incident.

LLM applications need a few rules that ordinary services can ignore: the payloads are large, they're full of customer text, and the same input can produce different outputs. In this article we build a small structured logger for the Larkspur agent and decide what goes into it.

## Structured logs

Compare two log lines for the same event:

```
Called Claude for ticket T-5512, took 2140ms, 61 in / 48 out
```

```json
{"time":"2026-12-29T18:06:46.145Z","level":"info","event":"model_call","ticket_id":"T-5512","model":"claude-opus-5-6","request_id":"req_011CZ...","stop_reason":"end_turn","input_tokens":61,"output_tokens":48,"duration_ms":2140}
```

The first is easy to read and hard to query. To find every call that took over 10 seconds, you'd need a regular expression and some luck. The second is **structured**: one JSON object per line, with named fields. Every log platform (CloudWatch, Datadog, Loki, Elasticsearch) can filter, count and chart it directly: `event = "model_call" AND duration_ms > 10000`.

A logger doesn't need to be big. This one writes JSON lines and attaches the current trace ID:

```ts
import { trace } from "@opentelemetry/api";

type Level = "debug" | "info" | "warn" | "error";
type Fields = Record<string, unknown>;

export function log(level: Level, event: string, fields: Fields = {}): void {
  const spanContext = trace.getActiveSpan()?.spanContext();
  const line = {
    time: new Date().toISOString(),
    level,
    event,
    ...fields,
    ...(spanContext && { trace_id: spanContext.traceId, span_id: spanContext.spanId }),
  };
  const out = level === "error" || level === "warn" ? process.stderr : process.stdout;
  out.write(JSON.stringify(line) + "\n");
}
```

The `trace_id` field connects the two tools: find a suspicious log line, copy its trace ID, and open the full trace. Most backends make that a single click.

`event` is a fixed name such as `model_call` or `refund_issued`, never a sentence. Fixed names are what you'll group and count by.

```smart header="Use a library in production"
Libraries such as `pino` do the same thing faster, with log levels you can change at runtime and redaction of chosen fields. The ideas in this article apply unchanged; the function above just keeps the moving parts visible.
```

## Log every model call

Wrap the client once so every call logs the same fields:

```ts
import Anthropic from "@anthropic-ai/sdk";
import { log } from "./log.ts";

const client = new Anthropic();

export async function createMessage(
  params: Anthropic.MessageCreateParamsNonStreaming,
  context: { taskId: string; step: string },
): Promise<Anthropic.Message> {
  const started = performance.now();
  try {
    const message = await client.messages.create(params);
    log("info", "model_call", {
      task_id: context.taskId,
      step: context.step,
      model: message.model,
      request_id: message._request_id,
      stop_reason: message.stop_reason,
      input_tokens: message.usage.input_tokens,
      output_tokens: message.usage.output_tokens,
      cache_read_tokens: message.usage.cache_read_input_tokens ?? 0,
      duration_ms: Math.round(performance.now() - started),
    });
    return message;
  } catch (err) {
    log("error", "model_call_failed", {
      task_id: context.taskId,
      step: context.step,
      model: params.model,
      status: err instanceof Anthropic.APIError ? err.status : undefined,
      request_id: err instanceof Anthropic.APIError ? err.requestID : undefined,
      error: (err as Error).message,
      duration_ms: Math.round(performance.now() - started),
    });
    throw err;
  }
}
```

A few fields deserve a word:

- **`request_id`** is the ID the API assigns to each request (`message._request_id` on success, `err.requestID` on an `APIError`). If you ever need to ask Anthropic support about a specific failure, this is what they'll ask for. See [Errors, rate limits and retries](info:api-errors).
- **`stop_reason`** lets you count truncated (`max_tokens`) and refused (`refusal`) responses, which otherwise look like normal ones.
- **Token counts** feed [cost tracking](info:cost-latency-tracking).
- **`task_id` and `step`** let you put a whole task back together from its log lines.

Log your own business events the same way: `log("info", "refund_issued", { task_id, order_id, amount })`. When someone asks "did the agent refund order A-10234?", that line is the answer.

## What not to log

Larkspur's prompts contain customer emails, names, addresses and sometimes card numbers that customers paste into messages. Logs are copied to many places, kept for months, and read by many people. Treat them as the least protected place in your system.

The default rule: **log metadata, not content.** IDs, counts, durations, status codes, stop reasons and tool names are safe and useful. Prompts, model responses and tool results are not, unless you've decided where they go and who can read them.

```warn header="Never log the full request object"
`log("debug", "request", { params })` looks harmless during development. It also writes the system prompt, every customer message and every tool result to your logs, and it's easy to forget it's there when the log level changes in production.
```

When you do need some text, for example the first line of an error a tool returned, pass it through a redaction function first:

```ts
const EMAIL = /[\w.+-]+@[\w-]+(\.[\w-]+)+/g;
const CARD = /\b\d(?:[ -]?\d){12,18}\b/g;

export function redact(text: string): string {
  return text.replace(EMAIL, "[email]").replace(CARD, "[card]");
}
```

```ts
console.log(redact("Refund to maya.chen@example.com, card 4111 1111 1111 1111 please"));
```

```
Refund to [email], card [card] please
```

Pattern-based redaction catches the obvious cases and misses others (a street address, a name). It's a safety net, not a guarantee. [Data leakage](info:data-leakage) covers the wider problem.

If your team needs full transcripts to debug agent behavior, and it often does, store them deliberately: in a database table with access control and a retention period, linked by task ID. Don't let them leak into logs by accident.

## Sampling

A busy agent makes thousands of model calls an hour. Logging every detail of every call gets expensive, and most of those lines will never be read. **Sampling** keeps a fraction.

Two rules make sampling work for agents:

1. **Always keep errors, warnings and business events.** Sampling is for routine success lines.
2. **Sample by task, not by line.** If you keep 10% of lines at random, you'll get scattered pieces of every task and no complete one. Decide once per task ID, so a sampled task is complete:

```ts
import { createHash } from "node:crypto";

// Keep every log line of 10% of tasks, chosen by task ID, so a sampled task is complete.
export function isSampled(taskId: string, rate = 0.1): boolean {
  const firstByte = createHash("sha256").update(taskId).digest()[0];
  return firstByte < rate * 256;
}
```

The hash gives the same answer for the same task ID in every process, so a task that moves between workers is still either fully kept or fully dropped. Over 10,000 task IDs this keeps 1,029, close to the 10% we asked for.

The decision combines both rules:

```ts
const ALWAYS_KEEP = new Set(["refund_issued", "label_created", "task_escalated"]);

function shouldLog(level: Level, event: string, taskId: string): boolean {
  return level === "error" || level === "warn" || ALWAYS_KEEP.has(event) || isSampled(taskId);
}
```

Tracing backends offer the same idea as **head sampling** (decide when the trace starts) and **tail sampling** (decide after it ends, so you can keep every slow or failed trace). Tail sampling is usually what you want for agents, because the interesting tasks are the rare ones.

## Summary

- Write one JSON object per line with a fixed `event` name, so logs can be queried.
- Attach the trace ID to every line to jump from a log to the full trace.
- For each model call, log the model, request ID, stop reason, token counts and duration.
- Log metadata, not content. Redact any text you must log, and store full transcripts deliberately, not in logs.
- Sample routine lines per task, and always keep errors and business events.
