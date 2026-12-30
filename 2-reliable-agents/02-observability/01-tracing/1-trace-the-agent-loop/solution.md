A small `inSpan` helper removes the repeated try/finally. `startActiveSpan` accepts the attributes as an option, so they're set when the span starts:

```ts
import type Anthropic from "@anthropic-ai/sdk";
import { trace, type Attributes, type Span } from "@opentelemetry/api";
import { traceTool } from "./traced-tool.ts";

const tracer = trace.getTracer("larkspur-support");

type CallModel = (messages: Anthropic.MessageParam[]) => Promise<Anthropic.Message>;
type RunTool = (name: string, input: unknown) => Promise<string>;

function inSpan<T>(name: string, attributes: Attributes, fn: (span: Span) => Promise<T>): Promise<T> {
  return tracer.startActiveSpan(name, { attributes }, async (span) => {
    try {
      return await fn(span);
    } finally {
      span.end();
    }
  });
}

export function runAgent(taskId: string, request: string, callModel: CallModel, runTool: RunTool) {
  return inSpan("agent_task", { "larkspur.task.id": taskId }, async (taskSpan) => {
    const messages: Anthropic.MessageParam[] = [{ role: "user", content: request }];

    for (let turn = 1; turn <= 10; turn++) {
      const done = await inSpan("agent_turn", { "larkspur.turn": turn }, async () => {
        const response = await callModel(messages);
        messages.push({ role: "assistant", content: response.content });
        if (response.stop_reason !== "tool_use") return true;

        const results: Anthropic.ToolResultBlockParam[] = [];
        for (const block of response.content) {
          if (block.type !== "tool_use") continue;
          const output = await traceTool(block.name, block.id, block.input, () =>
            runTool(block.name, block.input),
          );
          results.push({ type: "tool_result", tool_use_id: block.id, content: output });
        }
        messages.push({ role: "user", content: results });
        return false;
      });

      if (done) {
        taskSpan.setAttribute("larkspur.task.turns", turn);
        return messages;
      }
    }
    throw new Error(`${taskId}: no answer after 10 turns`);
  });
}
```

Each `inSpan` callback runs with its span active, so spans started inside it, including the SDK's `anthropic.messages.create` span and the `execute_tool` spans, become its children. The `finally` in `inSpan` ends the span whether the callback returns or throws, and the error still reaches the caller.

To check the tree without an API key, register a `TracerProvider` with an `InMemorySpanExporter` (from `@opentelemetry/sdk-trace`), run the loop with a scripted fake `callModel`, and read `exporter.getFinishedSpans()`: each span's `parentSpanContext.spanId` points at its parent. Spans finish children first, so the task span is the last one exported. [Testing LLM code](info:testing-llm-code) shows how to write scripted fakes.
