importance: 4

---

# Two servers, one assistant

The support assistant will soon connect to two MCP servers: `larkspur-orders` and the support-operations team's `larkspur-support` server. Both teams are free to name their tools as they like, and both might one day ship a tool called `search`.

Write `multi-bridge.ts` with two functions:

- `claudeToolsFromAll(servers)` takes an object of connected clients keyed by a short label, such as `{ orders: ordersClient, support: supportClient }`. It returns the Claude tool list, with each name prefixed by its label (`orders__get_order`), plus a routing table.
- `runRouted(routes, block)` sends a `tool_use` block to the right server, using the tool's original name.

Claude tool names may be at most 64 characters. An unknown tool name should produce an error result, not an exception.
