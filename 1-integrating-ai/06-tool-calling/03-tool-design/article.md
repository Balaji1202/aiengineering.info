# Designing good tools

You now know the mechanics of tools: a definition goes in, `tool_use` comes out, results go back. Whether an assistant built on them *works* depends mostly on something else: how the tools are designed. A model with three clear tools beats one with fifteen confusing ones, and a tool that returns a helpful error gets the conversation back on track where a bare `404` derails it.

This article collects the design rules. None of them are about syntax; all of them show up in your error rates.

## Names and descriptions are prompts

The model decides which tool to call, and with what arguments, from the `name`, the `description` and the schema. That text is part of the prompt, and it deserves the same care.

Compare two definitions of the same tool:

```ts
// Before
{ name: "order", description: "Gets order.", input_schema: { type: "object", properties: { id: { type: "string" } } } }
```

```ts
// After
{
  name: "get_order",
  description:
    "Look up a Larkspur Home order by its ID. Returns the status, items (with SKUs and prices), " +
    "total, order date and delivery date. Call it whenever the customer mentions an order ID, " +
    "and before you say anything about an order's status or contents.",
  input_schema: {
    type: "object",
    properties: {
      order_id: { type: "string", description: "The order ID, in the form A-12345" },
    },
    required: ["order_id"],
  },
}
```

The second one answers the questions the model has:

- **What does it do?** Looks up an order. The verb-noun name `get_order` already says it's a read.
- **What comes back?** Status, items with SKUs, dates. Now the model knows it can answer "when was it delivered?" without another tool.
- **When should I call it?** Whenever there's an order ID, and before claiming anything about an order. Saying *when* to call a tool, not just what it does, measurably raises how often the model calls it when it should.
- **What format is the input?** `A-12345`, in the property's own description.

A useful test: hand the tool definitions to a new colleague with no other context. Could they tell which tool to use for each customer question, and what to pass? If not, neither can the model.

## Few tools, shaped around tasks

It's tempting to wrap your REST API one endpoint per tool: `get_order_header`, `get_order_lines`, `get_shipment`, `get_shipment_events`, `get_customer`. Each is simple; together they're a maze. The model has to learn your internal data model, make four calls to answer "where's my lamp?", and every extra call is another chance to pick wrong and another round trip of latency.

Design tools around what the *task* needs instead. For a support assistant, one `get_order` that returns the order with its items and shipping status covers most questions in one call. Ask of every tool: "which customer question does this answer?"

Fewer tools also means fewer tokens: every definition is sent on every request. If you find yourself with dozens of tools, that's usually a sign the assistant is doing too many jobs; [Multi-agent designs](info:multi-agent) and [MCP tool design](info:mcp-tool-design) discuss what to do then.

## Return what the model needs, and nothing more

Tool results go into the context and stay there for the rest of the conversation. A tool that returns your full database row, with internal IDs, audit timestamps, the warehouse bin location and the customer's billing address, makes every later request bigger and gives the model more to misread or leak.

Map the record to what the model actually needs:

```ts
// What the model sees from get_order: only what it needs to help the customer
export function orderForModel(order: Order) {
  return {
    id: order.id,
    status: order.status,
    orderedAt: order.orderedAt,
    deliveredAt: order.deliveredAt ?? null,
    items: order.items.map(({ sku, name, qty, price }) => ({ sku, name, qty, price })),
    total: order.total,
  };
}
```

For tools that can return a lot, such as a search or an order history, cap the size: return the top 5 results, or the first page with a note saying how to get more. [Keeping context small](info:small-context) has helpers for this.

## Return errors the model can act on

When a tool fails, the error message is all the model has to decide what to do next. Write it for that reader:

```ts
export function orderNotFound(orderId: string): string {
  if (!/^A-\d{5}$/.test(orderId)) {
    return `"${orderId}" is not a valid order ID. Order IDs are "A-" followed by 5 digits, e.g. A-10234. ` +
      "Ask the customer to check their confirmation email.";
  }
  return `No order ${orderId} found for this customer. Ask them to confirm the ID or the email address they ordered with.`;
}
```

```
"10234" is not a valid order ID. Order IDs are "A-" followed by 5 digits, e.g. A-10234. Ask the customer to check their confirmation email.
No order A-99999 found for this customer. Ask them to confirm the ID or the email address they ordered with.
```

Each message says what went wrong, what valid input looks like, and what a sensible next step is. Compare `"Error: 404"`, after which the model can only guess, or retry the same call. Send these with `is_error: true`, as in [The tool loop](info:tool-loop#when-a-tool-fails).

Keep internal details out: no stack traces, SQL or hostnames. They don't help the model, they cost tokens, and they might end up in a reply to a customer.

## Make inputs hard to get wrong

The schema is your chance to rule out bad arguments before your code ever sees them:

- Use **`enum`** for any parameter with a fixed set of values: a return reason, a shipping speed.
- Give **every property a description** with the expected format.
- Mark only truly required parameters as `required`.
- Use the IDs the model has already seen in earlier results (SKUs from `get_order`), not names it has to guess.

Then add **`strict: true`**. With it, the API holds the model's tool input to your schema, the same way [structured outputs](info:schemas) hold a reply. Strict tools need `additionalProperties: false` on every object:

```ts
export const createReturnLabel: Anthropic.Tool = {
  name: "create_return_label",
  description:
    "Create a prepaid return shipping label for items in a delivered order, and email it to the customer. " +
    "Only call this after you've checked the order with get_order and the return policy with search_policy. " +
    "Calling it again for the same order and items returns the existing label instead of creating a new one.",
  strict: true,
  input_schema: {
    type: "object",
    properties: {
      order_id: { type: "string", description: "The order ID, in the form A-12345" },
      skus: {
        type: "array",
        items: { type: "string" },
        description: "SKUs of the items being returned, from the order's items list",
      },
      reason: {
        type: "string",
        enum: ["damaged", "defective", "wrong_item", "changed_mind", "other"],
      },
    },
    required: ["order_id", "skus", "reason"],
    additionalProperties: false,
  },
};
```

The same limits apply as for structured outputs: no length or range constraints, no OpenAPI-only keywords. And as before, a schema-valid input isn't a *permitted* one: your code still checks that the SKUs belong to the order and that this customer owns it.

## Tools that change things

`get_order` only reads. `create_return_label` *does* something: it creates a label, costs money and sends an email. Tools with side effects need extra thought:

- **Make them idempotent.** The same call made twice should have the effect of one. Models sometimes repeat a call, and your own retries will too. Here, calling `create_return_label` again returns the existing label; the description even says so, so the model doesn't worry about duplicates. [Idempotency](info:idempotency) shows how to build this with idempotency keys.
- **Separate reads from writes.** Don't add an `action` parameter to one `manage_order` tool that can read, cancel and refund. Separate tools can be granted, logged and approved separately.
- **Gate the dangerous ones.** Larkspur's refunds over $100 need a manager's approval. That rule lives in code around the tool, not in its description. See [Approvals](info:approvals).

## Steering which tool gets called

By default the model decides whether to call a tool (`tool_choice: { type: "auto" }`). Other options exist:

| `tool_choice` | Meaning |
|---|---|
| `{ type: "auto" }` | The model decides (default). |
| `{ type: "none" }` | No tool calls this turn. |
| `{ type: "any" }` | Must call some tool. |
| `{ type: "tool", name: "..." }` | Must call this tool. |

```warn header="Forced tool choice is rejected by current models"
`{ type: "any" }` and `{ type: "tool" }` return a 400 error on Claude Opus 5.6 and Claude Sonnet 5.6. Use `auto`, and steer with the prompt: "Use the get_order tool to look up the order before you answer." Since `auto` doesn't guarantee a call, check `stop_reason` and handle the case where no tool was called. If you were forcing a tool only to get JSON out, use [structured outputs](info:schemas) instead.
```

Any `tool_choice` can also include `disable_parallel_tool_use: true`, which limits the model to at most one tool call per response, useful when calls must happen in order.

You can also show the model examples of good calls with an `input_examples` array on the tool definition, for example to show which optional fields to fill in and how. Each example must be valid against the schema, and each adds tokens to every request.

## Test your tools like prompts

A change to a tool description is a prompt change, and it can change behavior. Collect real questions, run them through the assistant, and check which tools were called with what arguments. That's an eval for tool use, and [Your first eval](info:first-eval) shows how to build one.

```smart header="Other providers"
These rules aren't specific to Claude. OpenAI and Gemini also read the tool's name, description and parameter descriptions to choose calls, and both offer a strict schema mode. One difference: some providers still support forcing a specific tool. Code that relies on forcing won't port to current Claude models, so prefer prompts plus a check.
```

## Summary

- Tool names, descriptions and schemas are prompts. Say what the tool does, what it returns, and when to call it.
- Prefer a few tools shaped around tasks to many thin wrappers around endpoints.
- Return only the fields the model needs, and cap large results.
- Write errors the model can act on: what went wrong, what's valid, what to do next. Send them with `is_error: true`.
- Use enums, descriptions and `strict: true` to rule out bad inputs; still check permissions and business rules in code.
- Make side-effecting tools idempotent, keep reads and writes separate, and gate risky actions in code.
- Forced `tool_choice` returns a 400 on current Opus and Sonnet models: use `auto` plus instructions, and check that a call was made.
