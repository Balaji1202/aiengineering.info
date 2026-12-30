# The tool loop

In [Tools](info:tools) the model asked for `get_order`, and we ran it. But the customer still has no answer: the model is waiting for the result. In this article we send results back, let the model call more tools if it needs them, and stop when it has answered. That cycle is the **tool loop**, and it's the engine inside every agent you'll build in this course.

We'll write the loop by hand first, because you need to understand every step to debug it. Then we'll replace it with the SDK's tool runner.

## One round trip

After the model asks for a tool, you send a new request that contains:

1. everything you sent before,
2. the model's response, unchanged, as an `assistant` message,
3. a `user` message with a `tool_result` block for each `tool_use` block.

```ts
messages.push({ role: "assistant", content: response.content });
messages.push({
  role: "user",
  content: [
    { type: "tool_result", tool_use_id: "toolu_01A...", content: '{"id":"A-10234","status":"delivered",...}' },
  ],
});
```

`tool_use_id` must match the `id` of the `tool_use` block it answers. That's how the model knows which result belongs to which call. `content` is usually a string: JSON or plain text, whatever the model can read most easily.

The API is stateless (see [Messages and roles](info:messages)): the model doesn't remember that it asked for a tool. It sees its own `tool_use` block in the history, followed by your result, and continues from there. Now it can answer, or ask for another tool.

## The loop

Keep doing that until the model stops asking. Let's give the assistant a second tool so it has a reason to call more than one. Add a small policy search to `larkspur.ts`:

```ts
const policy = [
  "Returns: items can be returned within 30 days of delivery.",
  "Damaged or defective items get a free return label and a replacement or refund.",
  "Items marked final sale can't be returned.",
  "Refunds go to the original payment method within 5-10 business days.",
  "Shipping within the US takes 3-7 business days.",
];

export function searchPolicy(query: string): string[] {
  const words = query.toLowerCase().split(/\W+/).filter((w) => w.length > 3);
  return policy.filter((p) => words.some((w) => p.toLowerCase().includes(w)));
}
```

(Real policy search is the subject of [RAG](info:rag); a keyword match is enough here.)

Now the assistant, `support-agent.ts`:

```ts
import Anthropic from "@anthropic-ai/sdk";
import { z } from "zod";
import { getOrder, searchPolicy } from "./larkspur.ts";

const client = new Anthropic();

const tools: Anthropic.Tool[] = [
  {
    name: "get_order",
    description:
      "Look up a Larkspur Home order by its ID. Returns the status, items, total and delivery date. " +
      "Call it whenever the customer mentions an order ID.",
    input_schema: {
      type: "object",
      properties: {
        order_id: { type: "string", description: "The order ID, in the form A-12345" },
      },
      required: ["order_id"],
    },
  },
  {
    name: "search_policy",
    description:
      "Search Larkspur Home's return, refund and shipping policy. Returns the matching policy lines. " +
      "Call it before you tell a customer what they can or can't do.",
    input_schema: {
      type: "object",
      properties: {
        query: { type: "string", description: "A few keywords, e.g. 'return damaged item'" },
      },
      required: ["query"],
    },
  },
];

async function runTool(name: string, input: unknown): Promise<string> {
  switch (name) {
    case "get_order": {
      const { order_id } = z.object({ order_id: z.string() }).parse(input);
      const order = getOrder(order_id);
      if (!order) throw new Error(`No order with ID ${order_id}. Order IDs look like A-12345.`);
      return JSON.stringify(order);
    }
    case "search_policy": {
      const { query } = z.object({ query: z.string() }).parse(input);
      const lines = searchPolicy(query);
      return lines.length > 0 ? lines.join("\n") : "No matching policy found.";
    }
    default:
      throw new Error(`Unknown tool: ${name}`);
  }
}

async function ask(question: string, maxTurns = 10): Promise<string> {
  const messages: Anthropic.MessageParam[] = [{ role: "user", content: question }];

  for (let turn = 1; turn <= maxTurns; turn++) {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 4000,
      system: "You are a support assistant for Larkspur Home. Check the order and the policy before you answer.",
      tools,
      messages,
    });

    // 1. Keep the model's turn in the history, exactly as it came back
    messages.push({ role: "assistant", content: response.content });

    // 2. Done? Return the text.
    if (response.stop_reason === "end_turn") {
      return response.content
        .filter((block) => block.type === "text")
        .map((block) => block.text)
        .join("");
    }
    if (response.stop_reason !== "tool_use") {
      throw new Error(`Stopped early: ${response.stop_reason}`);
    }

    // 3. Run every tool the model asked for
    const results: Anthropic.ToolResultBlockParam[] = [];
    for (const block of response.content) {
      if (block.type !== "tool_use") continue;
      console.log(`-> ${block.name}(${JSON.stringify(block.input)})`);
      try {
        const output = await runTool(block.name, block.input);
        results.push({ type: "tool_result", tool_use_id: block.id, content: output });
      } catch (error) {
        results.push({
          type: "tool_result",
          tool_use_id: block.id,
          content: error instanceof Error ? error.message : String(error),
          is_error: true,
        });
      }
    }

    // 4. Send all results back in one user message, then loop
    messages.push({ role: "user", content: results });
  }

  throw new Error(`No answer after ${maxTurns} turns`);
}

console.log(await ask("My order A-10234 arrived with a cracked leg. Can I still return it?"));
```

A typical run:

```
-> get_order({"order_id":"A-10234"})
-> search_policy({"query":"return damaged item"})
Yes. Your oak side table (order A-10234) was delivered on December 15, so you're within the
30-day return window, and because it arrived damaged, the return is free: we'll send you a
prepaid label. You can choose a replacement or a refund; refunds reach your original payment
method within 5-10 business days.
```

Two tool calls, one answer, and every fact in the answer came from a tool result rather than the model's imagination.

## What happened, message by message

It's worth tracing the `messages` array once, because almost every tool bug is a malformed history:

| # | Role | Content |
|---|---|---|
| 0 | user | "My order A-10234 arrived with a cracked leg..." |
| 1 | assistant | thinking, `tool_use` get_order, `tool_use` search_policy |
| 2 | user | `tool_result` for get_order, `tool_result` for search_policy |
| 3 | assistant | thinking, text: "Yes. Your oak side table..." |

Note row 1: the model asked for **both tools in one response**. It didn't need the order to know it should check the policy, so it requested them together. This is called parallel tool use, and it saves a full round trip. Your code must answer every `tool_use` block, and all the results go into **one** user message (row 2), not one message each.

## When a tool fails

Suppose the customer mistypes the order ID as `A-1023`. `getOrder` returns nothing, `runTool` throws, and the loop sends:

```json
{ "type": "tool_result", "tool_use_id": "toolu_01B...", "content": "No order with ID A-1023. Order IDs look like A-12345.", "is_error": true }
```

`is_error: true` tells the model the call failed. It reads the message and adapts: typically it asks the customer to double-check the order number. That's why the error says what's wrong *and* what a valid ID looks like. A bare `"Error"` or a stack trace gives the model nothing to work with.

Catching the error inside the loop matters. If a tool exception escaped, the whole conversation would crash because one lookup failed. A failed tool is normal information for the model, not a reason to stop.

## Rules the API enforces

Three rules keep the history valid:

- Every `tool_use` block must be answered by a `tool_result` with the same id, in the **next** user message. A missing result is a 400 error.
- In that user message, the `tool_result` blocks come **first**. If you want to add text, put it after them.
- The assistant message goes back **unchanged**: all of `response.content`, including `thinking` blocks. Don't rebuild it from just the text and tool calls. The model's reasoning before a tool call is part of what it continues from, and an edited history can be rejected (more on this in [Keeping context small](info:small-context)).

```warn header="Only run tools when stop_reason is tool_use"
A response can contain a `tool_use` block and still stop for another reason. With `max_tokens`, the tool's input may be cut off mid-argument, and with `refusal` the model declined to continue. Running a tool from such a response could act on half-written arguments. The loop above checks `stop_reason` before it runs anything.
```

The `maxTurns` limit protects you from a model that keeps calling tools without converging, which would otherwise loop until your budget runs out. Ten is generous for a support question. [Stopping conditions](info:stopping-conditions) looks at better ways to decide when an agent should stop.

## The shortcut: the SDK tool runner

The loop is always the same: call, check `stop_reason`, run tools, append, repeat. The SDK packages it as the **tool runner** (a beta feature in the TypeScript SDK). You define each tool with a Zod schema *and* the function that runs it, using `betaZodTool`:

```ts
import Anthropic from "@anthropic-ai/sdk";
import { betaZodTool } from "@anthropic-ai/sdk/helpers/beta/zod";
import { z } from "zod";
import { getOrder, searchPolicy } from "./larkspur.ts";

const client = new Anthropic();

const getOrderTool = betaZodTool({
  name: "get_order",
  description:
    "Look up a Larkspur Home order by its ID. Returns the status, items, total and delivery date. " +
    "Call it whenever the customer mentions an order ID.",
  inputSchema: z.object({
    order_id: z.string().describe("The order ID, in the form A-12345"),
  }),
  run: async ({ order_id }) => {
    const order = getOrder(order_id);
    if (!order) throw new Error(`No order with ID ${order_id}. Order IDs look like A-12345.`);
    return JSON.stringify(order);
  },
});

const searchPolicyTool = betaZodTool({
  name: "search_policy",
  description:
    "Search Larkspur Home's return, refund and shipping policy. Returns the matching policy lines. " +
    "Call it before you tell a customer what they can or can't do.",
  inputSchema: z.object({
    query: z.string().describe("A few keywords, e.g. 'return damaged item'"),
  }),
  run: async ({ query }) => {
    const lines = searchPolicy(query);
    return lines.length > 0 ? lines.join("\n") : "No matching policy found.";
  },
});

const finalMessage = await client.beta.messages.toolRunner({
  model: "claude-opus-5-6",
  max_tokens: 4000,
  max_iterations: 10,
  system: "You are a support assistant for Larkspur Home. Check the order and the policy before you answer.",
  tools: [getOrderTool, searchPolicyTool],
  messages: [{ role: "user", content: "My order A-10234 arrived with a cracked leg. Can I still return it?" }],
});

if (finalMessage.stop_reason !== "end_turn") {
  throw new Error(`Stopped early: ${finalMessage.stop_reason}`);
}
for (const block of finalMessage.content) {
  if (block.type === "text") console.log(block.text);
}
```

Everything you wrote by hand is still happening:

- The Zod schema becomes the `input_schema`, and the runner validates the model's input against it before calling `run`. No duplicate schema, no `z.object(...).parse(input)` in a switch.
- When `run` throws, the runner sends the error message back as an `is_error` result.
- The loop ends when the model stops calling tools, or after `max_iterations`.

The runner can also be iterated, `for await (const message of runner)`, which yields each assistant message as it arrives so you can log progress.

### Which one to use

Use the **tool runner** for most tool-using code: it's shorter and gets the details right. Use the **manual loop** when you need to step in between the model's request and the tool's execution, for example to ask a person to approve a refund before it runs ([Approvals](info:approvals)), to add custom logging and tracing around each call, or to decide per call whether a tool may run at all. Both produce the same requests; you now know exactly what those requests contain.

```smart header="Other providers"
The loop is the same everywhere: send tools, get call requests, run them, return results tagged with the call's ID, repeat until the model answers. OpenAI and Gemini also return several calls at once. Their SDKs and agent frameworks offer runners similar to this one.
```

## Summary

- After a `tool_use` response, append the assistant message unchanged, run the tools, and send one user message with a `tool_result` per call, matched by `tool_use_id`.
- Repeat until `stop_reason` is `end_turn`; only run tools when it's `tool_use`.
- The model can request several tools at once. Answer them all, in one message, results first.
- A failed tool is an `is_error: true` result with a helpful message, not an exception that ends the conversation.
- Always cap the number of turns.
- The SDK's tool runner (`client.beta.messages.toolRunner` with `betaZodTool`) does the loop for you; write the loop yourself when you need control between the request and the execution.
