importance: 5

---

# Redesign a tool set

A first version of Larkspur's support assistant has these tools, written quickly by wrapping existing endpoints:

```ts
const tools: Anthropic.Tool[] = [
  { name: "db_query", description: "Run SQL against the orders database.",
    input_schema: { type: "object", properties: { sql: { type: "string" } }, required: ["sql"] } },
  { name: "order_hdr", description: "Order header.",
    input_schema: { type: "object", properties: { id: { type: "string" } } } },
  { name: "order_lines", description: "Order lines.",
    input_schema: { type: "object", properties: { id: { type: "string" } } } },
  { name: "policy", description: "Returns the full policy handbook (about 40 pages).",
    input_schema: { type: "object", properties: {} } },
  { name: "manage_order", description: "Manage an order.",
    input_schema: { type: "object", properties: {
      id: { type: "string" }, action: { type: "string" }, amount: { type: "number" } } } },
];
```

The assistant needs to answer questions about orders and policy, and issue refunds (which over $100 need a manager's approval).

List the problems with this set, then write a better one.
