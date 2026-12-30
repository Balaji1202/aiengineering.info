**Problems:**

- `db_query` lets the model write any SQL: it can read every customer's data, and if the database user allows it, change or delete rows. The model shouldn't need to know your schema, and it's impossible to gate or audit meaningfully. Remove it.
- `order_hdr` and `order_lines` split one question across two calls and two cryptic names. Merge them into one `get_order` that returns what a support conversation needs.
- `policy` dumps 40 pages into the context on every call. Replace it with a search that returns a few relevant passages (see [RAG](info:rag)).
- `manage_order` hides very different actions, from harmless to expensive, behind a free-text `action`. A refund can't be approved, logged or permitted separately from a read. Split it, and leave out actions the assistant doesn't need (cancellation isn't in the requirements).
- None of the descriptions say what comes back or when to call the tool, properties have no descriptions or formats, nothing is `required`, and there's no `strict` mode.

**A better set:**

```ts
import type Anthropic from "@anthropic-ai/sdk";

export const tools: Anthropic.Tool[] = [
  {
    name: "get_order",
    description:
      "Look up a Larkspur Home order by its ID. Returns the status, items (with SKUs, prices and final-sale flags), " +
      "total, order date, delivery date and shipment tracking. Call it whenever the customer mentions an order ID, " +
      "and before you say anything about an order.",
    strict: true,
    input_schema: {
      type: "object",
      properties: {
        order_id: { type: "string", description: "The order ID, in the form A-12345" },
      },
      required: ["order_id"],
      additionalProperties: false,
    },
  },
  {
    name: "search_policy",
    description:
      "Search Larkspur Home's return, refund and shipping policy. Returns up to 5 matching policy passages. " +
      "Call it before you tell a customer what they can or can't do.",
    strict: true,
    input_schema: {
      type: "object",
      properties: {
        query: { type: "string", description: "What you need to know, e.g. 'return window for damaged items'" },
      },
      required: ["query"],
      additionalProperties: false,
    },
  },
  {
    name: "issue_refund",
    description:
      "Refund items from a delivered order to the customer's original payment method. " +
      "Only call this after checking the order and the policy, and after the customer has asked for a refund. " +
      "Refunds over $100 are held for a manager's approval; the result says whether the refund was issued or is pending.",
    strict: true,
    input_schema: {
      type: "object",
      properties: {
        order_id: { type: "string", description: "The order ID, in the form A-12345" },
        skus: {
          type: "array",
          items: { type: "string" },
          description: "SKUs of the items to refund, from the order's items list",
        },
        reason: { type: "string", enum: ["damaged", "defective", "wrong_item", "changed_mind", "other"] },
      },
      required: ["order_id", "skus", "reason"],
      additionalProperties: false,
    },
  },
];
```

Three tools instead of five, each answering a clear question. The approval rule is described so the model can set the customer's expectations ("your refund is pending review"), but it's enforced in the code that runs `issue_refund`, not by the model. [Approvals](info:approvals) shows that part.
