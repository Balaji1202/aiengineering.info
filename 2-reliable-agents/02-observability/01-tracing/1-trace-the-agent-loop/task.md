importance: 5

---

# Trace the agent loop

Here is a minimal agent loop. It takes the model call and the tool runner as parameters, so you can test it with a scripted fake model:

```ts
import type Anthropic from "@anthropic-ai/sdk";

type CallModel = (messages: Anthropic.MessageParam[]) => Promise<Anthropic.Message>;
type RunTool = (name: string, input: unknown) => Promise<string>;

export async function runAgent(taskId: string, request: string, callModel: CallModel, runTool: RunTool) {
  const messages: Anthropic.MessageParam[] = [{ role: "user", content: request }];

  for (let turn = 1; turn <= 10; turn++) {
    const response = await callModel(messages);
    messages.push({ role: "assistant", content: response.content });
    if (response.stop_reason !== "tool_use") return messages;

    const results: Anthropic.ToolResultBlockParam[] = [];
    for (const block of response.content) {
      if (block.type !== "tool_use") continue;
      const output = await runTool(block.name, block.input);
      results.push({ type: "tool_result", tool_use_id: block.id, content: output });
    }
    messages.push({ role: "user", content: results });
  }
  throw new Error(`${taskId}: no answer after 10 turns`);
}
```

Add tracing so that one call produces this tree:

```
agent_task            larkspur.task.id = "R-2207", larkspur.task.turns = 4
  agent_turn          larkspur.turn = 1
    (model call span from the SDK)
    execute_tool get_order
  agent_turn          larkspur.turn = 2
  ...
```

Use the `traceTool` helper from the article for tool spans. Every span must end, even when a tool throws.
