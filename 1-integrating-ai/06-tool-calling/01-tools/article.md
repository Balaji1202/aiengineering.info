# Tools

A model only knows what's in its training data and what you put in the request. Ask it "Has my order A-10234 shipped?" and it can't know: the answer is in Larkspur's database, and the model has never seen it. A well-behaved model says so; a careless prompt gets a confident guess.

**Tools** fix this. A tool is a function in *your* code that the model can ask you to call. The model decides when it needs one and with what arguments; your code runs it and sends back the result. This is how LLM applications read databases, call APIs, search documents and, later, take actions like issuing refunds.

## The model never runs anything

This is the most important idea in the whole topic, so it comes first.

When you give the model a tool, you send a **description** of the function: its name, what it does and what arguments it takes. You don't send code, and the model can't reach your database. When the model wants the tool, its reply says so, as data:

```json
{ "type": "tool_use", "id": "toolu_01A...", "name": "get_order", "input": { "order_id": "A-10234" } }
```

That's a request, not an action. Your code decides whether to run it, runs it, and decides what to send back. Every tool call passes through your code, which means every tool call is a place where you can validate, log, rate-limit or refuse. Later articles rely on that, for [security](info:least-privilege) and for [human approval](info:approvals).

## Defining a tool

Let's give the model access to Larkspur's orders. For the examples, a small module stands in for the database. Save it as `larkspur.ts`:

```ts
// A stand-in for Larkspur Home's database.
export type Order = {
  id: string;
  customerEmail: string;
  customerName: string;
  items: { sku: string; name: string; qty: number; price: number }[];
  total: number;
  status: "processing" | "shipped" | "delivered" | "returned";
  orderedAt: string;
  deliveredAt?: string;
};

const orders: Order[] = [
  {
    id: "A-10234",
    customerEmail: "maya.chen@example.com",
    customerName: "Maya Chen",
    items: [{ sku: "TBL-OAK-S", name: "Oak side table", qty: 1, price: 189 }],
    total: 189,
    status: "delivered",
    orderedAt: "2026-12-01",
    deliveredAt: "2026-12-15",
  },
  {
    id: "A-10871",
    customerEmail: "sam.ortiz@example.com",
    customerName: "Sam Ortiz",
    items: [{ sku: "LMP-BRS-T", name: "Brass table lamp", qty: 2, price: 64 }],
    total: 128,
    status: "shipped",
    orderedAt: "2026-12-20",
  },
];

export function getOrder(id: string): Order | undefined {
  return orders.find((order) => order.id === id);
}
```

A tool definition has three parts:

```ts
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
];
```

- **`name`** is how the model refers to the tool. Letters, digits, `_` and `-`; snake_case is the convention.
- **`description`** tells the model what the tool does and *when to use it*. The model reads it like part of the prompt, because it is part of the prompt.
- **`input_schema`** is a JSON Schema for the arguments, the same format you used for [structured outputs](info:schemas).

## Asking a question with a tool available

Pass the definitions in `tools`:

```ts
import Anthropic from "@anthropic-ai/sdk";
import { z } from "zod";
import { getOrder } from "./larkspur.ts";

const client = new Anthropic();

const tools: Anthropic.Tool[] = [ /* get_order, as above */ ];

const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 2000,
  tools,
  messages: [{ role: "user", content: "Has my order A-10234 shipped yet?" }],
});

console.log(response.stop_reason);   // tool_use
```

The response is different from what you've seen so far. Trimmed to the important parts, a typical one looks like this:

```json
{
  "stop_reason": "tool_use",
  "content": [
    { "type": "thinking", "thinking": "", "signature": "..." },
    { "type": "text", "text": "Let me look up that order." },
    { "type": "tool_use", "id": "toolu_01A...", "name": "get_order", "input": { "order_id": "A-10234" } }
  ]
}
```

- `stop_reason` is **`tool_use`**: the model stopped because it's waiting for a tool result. It hasn't answered the question yet.
- The `tool_use` block has a unique `id`, the tool `name`, and the `input`, an object that follows your schema.
- There may be text before it, and there may be several `tool_use` blocks in one response. We'll handle both in [The tool loop](info:tool-loop).

## Running the tool

Find the `tool_use` blocks and call your function:

```ts
const GetOrderInput = z.object({ order_id: z.string() });

for (const block of response.content) {
  if (block.type === "tool_use" && block.name === "get_order") {
    const input = GetOrderInput.parse(block.input);   // block.input is unknown: validate it
    const order = getOrder(input.order_id);
    console.log(order?.status);   // delivered
  }
}
```

`block.input` is typed `unknown`, and that's honest. The arguments were written by the model, and your code should treat them like any other input from outside: validate before use. Here a Zod schema does it in one line. In [Designing good tools](info:tool-design) you'll see `strict: true`, which makes the API hold the arguments to your schema, but validating in your code stays good practice: it's the last check before your function runs.

```warn header="Tool inputs are untrusted"
The model chooses the arguments, and the model reads text written by customers. If `get_order` takes any order ID it's given, then any customer who can talk to your assistant can ask about any order. Check permissions in the tool, using who the *user* is, not what the model passed. [Least privilege](info:least-privilege) covers this in depth.
```

## When the model doesn't call a tool

Tools are offered, not forced. With the same `tools` and the message "Hi, what are your opening hours?", a typical response is plain text with `stop_reason: "end_turn"`. The model decided `get_order` wasn't relevant.

That's the default behavior (`tool_choice: { type: "auto" }`) and usually what you want: one assistant with several tools, used as needed. Your code must handle both outcomes, which is one more reason to branch on `stop_reason` rather than assume.

## Tools cost tokens

Tool definitions are sent with every request, before the system prompt, and count as input tokens. Ten tools with long descriptions can add thousands of tokens to every call, even when none of them is used. Keep the set focused on the task; [Designing good tools](info:tool-design) has more on this, and [Prompt caching](info:prompt-caching) shows how to avoid paying full price for the same definitions on every request.

```smart header="Other providers"
OpenAI calls this "function calling" and Gemini uses "function declarations". The idea is identical (a name, a description and a JSON Schema in; a structured call request out; your code runs the function), but the field names differ. In OpenAI's Responses API the model returns a `function_call` item and you reply with a `function_call_output` that references its `call_id`.
```

## Summary

- A tool is a function in your code that the model can ask you to call. The model never runs code or reaches your systems itself.
- A definition has a `name`, a `description` (read by the model as part of the prompt) and an `input_schema` (JSON Schema).
- When the model wants a tool, the response has `stop_reason: "tool_use"` and one or more `tool_use` blocks with an `id`, `name` and `input`.
- `input` is model-written data: validate it before use, and check permissions based on the real user.
- With the default `tool_choice`, the model may answer without calling any tool. Handle both cases.
- The model still needs the result. Sending it back is the subject of the next article.
