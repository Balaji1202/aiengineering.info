importance: 5

---

# Redesign the tools

A contractor built a first version of Larkspur's returns MCP server. It has three tools:

```json
[
  {
    "name": "db",
    "description": "Run a SQL query against the orders database.",
    "inputSchema": { "type": "object", "properties": { "sql": { "type": "string" } }, "required": ["sql"] },
    "annotations": { "readOnlyHint": true }
  },
  {
    "name": "api",
    "description": "Call the internal REST API.",
    "inputSchema": {
      "type": "object",
      "properties": { "method": { "type": "string" }, "path": { "type": "string" }, "body": { "type": "object" } },
      "required": ["method", "path"]
    }
  },
  {
    "name": "refund",
    "description": "Refund.",
    "inputSchema": { "type": "object", "properties": { "id": { "type": "string" }, "amt": { "type": "number" } } }
  }
]
```

The returns agent needs to: look up an order, check whether it's still in the 30-day return window, create a return label, and issue a refund (refunds over $100 need a manager's approval).

List what's wrong with this design, then propose a better tool set: names, descriptions, inputs and annotations. You don't need to implement the handlers.
