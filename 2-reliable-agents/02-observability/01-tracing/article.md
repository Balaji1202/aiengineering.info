# Tracing

A customer writes in: "Your assistant told me my refund was approved, but nothing happened." You open the logs and find a single line: the request took 41 seconds and cost 9 cents. What did the agent do in those 41 seconds? Which tools did it call, in what order, with what results? Which model call was slow?

A plain log line can't answer that. An agent's work is a tree of steps: one task contains several model calls and tool calls, and some tool calls make their own requests. **Tracing** records that tree. In this article we add OpenTelemetry tracing to a Larkspur agent so every task can be replayed step by step.

## Traces and spans

A **span** is one timed operation: "call the model", "run `get_order`", "handle ticket T-5512". It has a name, a start and end time, a status (OK or error), and **attributes**: key-value pairs such as the ticket ID or the number of tokens used.

Spans nest. A span started while another is active becomes its child. All spans that descend from one root form a **trace**, identified by a trace ID. For one return request, a trace might look like this:

```
agent_task R-2207                           38.9 s
  agent_turn 1                               6.1 s
    anthropic.messages.create                5.9 s   in 2,140  out 96
    execute_tool get_order                   0.1 s
  agent_turn 2                              27.4 s
    anthropic.messages.create                4.8 s   in 2,390  out 120
    execute_tool create_return_label        22.5 s   status ERROR
  ...
```

Now the 41 seconds have an explanation: the label service was slow and then failed. That is the question tracing answers: **where did the time, the money and the failure come from?**

[OpenTelemetry](https://opentelemetry.io/) (OTel) is the open standard for this. Your code creates spans through the OTel API, an **exporter** sends them to a backend (Jaeger, Grafana, Honeycomb, Datadog, Langfuse and many others), and the backend draws the tree. Because it's a standard, you can switch backends without touching your code.

## Set up a tracer provider

Install the OpenTelemetry packages:

```bash
npm install @opentelemetry/api @opentelemetry/sdk-trace @opentelemetry/context-async-hooks @opentelemetry/core @opentelemetry/resources
```

Create `tracing.ts`. It registers a **tracer provider**, the object that creates spans and hands them to an exporter. For now the exporter prints each span to the console:

```ts
import { context, propagation, trace } from "@opentelemetry/api";
import { AsyncLocalStorageContextManager } from "@opentelemetry/context-async-hooks";
import {
  CompositePropagator,
  W3CBaggagePropagator,
  W3CTraceContextPropagator,
} from "@opentelemetry/core";
import { resourceFromAttributes } from "@opentelemetry/resources";
import {
  ConsoleSpanExporter,
  SimpleSpanProcessor,
  TracerProvider,
} from "@opentelemetry/sdk-trace";

export const provider = new TracerProvider({
  resource: resourceFromAttributes({ "service.name": "larkspur-support" }),
  spanProcessors: [new SimpleSpanProcessor({ exporter: new ConsoleSpanExporter() })],
});

trace.setGlobalTracerProvider(provider);
// Lets spans started inside an async function find their parent.
context.setGlobalContextManager(new AsyncLocalStorageContextManager());
// Sends the trace ID to the API in the traceparent header.
propagation.setGlobalPropagator(
  new CompositePropagator({
    propagators: [new W3CTraceContextPropagator(), new W3CBaggagePropagator()],
  }),
);
```

Three registrations, three jobs:

- The **tracer provider** creates spans. `service.name` tells the backend which application they came from.
- The **context manager** tracks which span is active across `await`. Without it, a span started inside an async function can't find its parent and starts a new trace.
- The **propagator** writes the trace ID into outgoing HTTP headers (`traceparent`), so other services can attach their spans to the same trace.

```warn header="Register before the first call"
Import `tracing.ts` before any code that makes a traced call. Calls made before the provider is registered produce no spans, and nothing tells you so.
```

```smart
If your service already uses OpenTelemetry (for example `@opentelemetry/sdk-node`'s `NodeSDK`, or a vendor's agent), reuse that setup. Don't register a second tracer provider.
```

## The SDK traces model calls for you

The Anthropic TypeScript SDK emits a span for every request when a tracer provider is registered. You don't change the calls. Start a span of your own around the work, and the SDK's span becomes its child:

```ts
import { provider } from "./tracing.ts";   // first import: registers tracing
import Anthropic from "@anthropic-ai/sdk";
import { trace } from "@opentelemetry/api";

const client = new Anthropic();
const tracer = trace.getTracer("larkspur-support");

const ticket = { id: "T-5512", body: "Where is my refund for order A-10234?" };

await tracer.startActiveSpan("handle_ticket", async (span) => {
  span.setAttribute("larkspur.ticket.id", ticket.id);
  try {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 1000,
      messages: [{ role: "user", content: `Draft a short reply to: ${ticket.body}` }],
    });
    span.setAttribute("larkspur.stop_reason", response.stop_reason ?? "none");
  } finally {
    span.end();
  }
});

await provider.shutdown();   // export the last spans before the process exits
```

`startActiveSpan` starts a span, makes it the active one while the callback runs, and passes it in. Always end it in `finally`: a span that never ends is never exported.

The console shows two spans with the same `traceId`. Trimmed to the interesting fields, the SDK's span looks like this:

```
name: 'anthropic.messages.create',
kind: 2,                                   // CLIENT
parentSpanContext: { spanId: 'c77e62e1a1b79b49', ... },   // our handle_ticket span
attributes: {
  'gen_ai.provider.name': 'anthropic',
  'gen_ai.operation.name': 'chat',
  'gen_ai.request.model': 'claude-opus-5-6',
  'gen_ai.request.max_tokens': 1000,
  'http.response.status_code': 200,
  'anthropic.request.id': 'req_011CZ...',
  'gen_ai.response.id': 'msg_01Fq...',
  'anthropic.message.stop_reason': 'end_turn',
  'gen_ai.usage.input_tokens': 61,
  'gen_ai.usage.output_tokens': 48
}
```

The model, token usage, stop reason and request ID are already there. The attribute names follow OpenTelemetry's **GenAI semantic conventions** (`gen_ai.*`), so backends that understand those conventions show model calls without extra setup.

By default the SDK records **metadata only**: no prompts and no responses. To include them, set a content mode on the client:

```ts
const client = new Anthropic({
  openTelemetry: { traces: { contentMode: "content" } },
});
```

```warn header="Prompts in traces are customer data"
With `contentMode: "content"`, every customer email, order and address the agent sees ends up in your tracing backend, under that backend's access rules and retention. Turn it on only where that's acceptable, and see [Data leakage](info:data-leakage) first.
```

## Spans for your tools

The SDK only knows about requests it sends. When your code runs a tool in [the tool loop](info:tool-loop), you create that span yourself. A small helper keeps it consistent:

```ts
import { SpanStatusCode, trace } from "@opentelemetry/api";

const tracer = trace.getTracer("larkspur-support");

export async function traceTool<T>(
  name: string,
  callId: string,
  input: unknown,
  run: () => Promise<T>,
): Promise<T> {
  return tracer.startActiveSpan(`execute_tool ${name}`, async (span) => {
    span.setAttributes({
      "gen_ai.operation.name": "execute_tool",
      "gen_ai.tool.name": name,
      "gen_ai.tool.call.id": callId,
      "larkspur.tool.input_bytes": JSON.stringify(input).length,
    });
    try {
      return await run();
    } catch (err) {
      span.recordException(err as Error);
      span.setStatus({ code: SpanStatusCode.ERROR, message: (err as Error).message });
      throw err;
    } finally {
      span.end();
    }
  });
}
```

In the loop, wrap each tool call:

```ts
const output = await traceTool(block.name, block.id, block.input, () =>
  runTool(block.name, block.input),
);
```

The span name and the `gen_ai.tool.*` attributes follow the same conventions as the SDK's spans. The `gen_ai.tool.call.id` links the span to the `tool_use` block in the conversation, which helps when you read a trace next to a transcript.

If `get_order` queries Postgres with an instrumented driver, the database span nests under `execute_tool get_order` automatically, thanks to the context manager.

## What to record

Attributes are what you'll filter and group by later. Good ones for an agent:

| On | Record | Why |
|---|---|---|
| The task span | task ID, ticket ID, customer ID (an opaque key), outcome, number of turns | Find one task; compare outcomes |
| Model spans | model, tokens, stop reason, request ID (the SDK adds these) | Cost, truncation, support tickets with the provider |
| Tool spans | tool name, call ID, input and output size, error status | Slow and failing tools |
| Your own | prompt version, experiment flag | Compare versions in production |

Leave out raw emails, names, addresses, payment details and API keys. Use opaque IDs instead (`cust_8812`, not `maya.chen@example.com`). The ID lets you look the customer up in your own database when you need to; the trace backend never has to hold the personal data.

## Send spans to a backend

The console exporter is for development. In production, export over OTLP (the OpenTelemetry protocol) and batch the spans, so exporting doesn't slow down every request:

```ts
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";
import { BatchSpanProcessor, TracerProvider } from "@opentelemetry/sdk-trace";
import { resourceFromAttributes } from "@opentelemetry/resources";

export const provider = new TracerProvider({
  resource: resourceFromAttributes({ "service.name": "larkspur-support" }),
  spanProcessors: [new BatchSpanProcessor({ exporter: new OTLPTraceExporter() })],
});
```

The exporter reads its endpoint and headers from the standard `OTEL_EXPORTER_OTLP_ENDPOINT` and `OTEL_EXPORTER_OTLP_HEADERS` environment variables. To try it locally, run Jaeger in Docker and open its UI to see the tree.

```smart header="API-side tracing"
The SDK's spans show what your process saw. The Claude API can also send its own server-side spans (each model request inside a call, server tools) to an OTLP endpoint that an organization admin sets up in the Claude Console. Because the SDK sends `traceparent`, those spans nest under the SDK's span in the same trace. See the OpenTelemetry pages in the [Claude docs](https://platform.claude.com/docs).
```

```smart header="Other providers"
OpenAI, Gemini and most agent frameworks can also produce OpenTelemetry spans with `gen_ai.*` attributes, either built in or through instrumentation libraries such as OpenLLMetry or OpenInference. Spans from different providers then land in the same backend and look alike.
```

## Summary

- A trace is the tree of spans for one task; a span is one timed step with attributes and a status.
- Register a tracer provider, an async context manager and a W3C propagator before the first call.
- The Anthropic SDK emits an `anthropic.messages.create` span for each request, with model, tokens, stop reason and request ID. Prompts are left out unless you turn content mode on.
- Wrap your own work in spans: a root span per task, and a span per tool call that records errors.
- Record IDs and sizes, not personal data. Export over OTLP with a batch processor in production.
