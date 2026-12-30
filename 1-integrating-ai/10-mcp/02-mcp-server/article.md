# Building an MCP server

In this article we build `larkspur-orders`, the MCP server every Larkspur AI feature will use to look up orders. It offers two tools and one resource, runs over stdio, and is about 80 lines of TypeScript. Then we test it two ways: with a raw JSON-RPC line, and with a real MCP client.

## Setup

In your project from [Project setup](info:setup), install the server SDK and Zod:

```bash
npm install @modelcontextprotocol/server zod
```

`@modelcontextprotocol/server` is version 2 of the official TypeScript SDK, which implements spec 2026-07-28. Make sure you don't install the older `@modelcontextprotocol/sdk` package by mistake; most tutorials online still use it.

For the data, we use an in-memory array instead of a database, so the example runs anywhere. Create `orders.ts`:

```ts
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

export const orders: Order[] = [
  {
    id: "A-10234",
    customerEmail: "maya.chen@example.com",
    customerName: "Maya Chen",
    items: [{ sku: "TBL-OAK-S", name: "Oak side table", qty: 1, price: 149 }],
    total: 149,
    status: "delivered",
    orderedAt: "2026-12-02",
    deliveredAt: "2026-12-09",
  },
  {
    id: "A-10871",
    customerEmail: "sam.ortiz@example.com",
    customerName: "Sam Ortiz",
    items: [
      { sku: "LMP-BRS-01", name: "Brass floor lamp", qty: 1, price: 89 },
      { sku: "CSH-LIN-02", name: "Linen cushion", qty: 2, price: 24 },
    ],
    total: 137,
    status: "shipped",
    orderedAt: "2026-12-18",
  },
];
```

In a real server, this file would be your data-access layer: a SQL query, or a call to the orders service's REST API.

## The server

Create `server.ts`:

```ts
import { McpServer } from "@modelcontextprotocol/server";
import { serveStdio } from "@modelcontextprotocol/server/stdio";
import * as z from "zod";
import { orders } from "./orders.ts";

const OrderSchema = z.object({
  id: z.string(),
  customerName: z.string(),
  status: z.enum(["processing", "shipped", "delivered", "returned"]),
  items: z.array(z.object({ sku: z.string(), name: z.string(), qty: z.number(), price: z.number() })),
  total: z.number(),
  orderedAt: z.string(),
  deliveredAt: z.string().optional(),
});

const RETURN_POLICY = `# Larkspur Home return policy
- Returns are accepted within 30 days of delivery.
- Damaged or defective items get a free return label and a replacement or refund.
- Items marked "final sale" can't be returned.
- Refunds go to the original payment method in 5-10 business days.`;

export function createServer(): McpServer {
  const server = new McpServer({ name: "larkspur-orders", version: "1.0.0" });

  server.registerTool(
    "get_order",
    {
      title: "Get order",
      description:
        "Look up one Larkspur Home order by its ID (format A-12345). " +
        "Returns status, items, total and dates. Use it before answering any question about a specific order.",
      inputSchema: z.object({
        orderId: z.string().regex(/^A-\d{5}$/).describe("Order ID, e.g. A-10234"),
      }),
      outputSchema: OrderSchema,
      annotations: { readOnlyHint: true },
    },
    async ({ orderId }) => {
      const order = orders.find((o) => o.id === orderId);
      if (!order) {
        return {
          isError: true,
          content: [{ type: "text", text: `No order ${orderId}. Ask the customer to check the ID in their confirmation email.` }],
        };
      }
      const { customerEmail, ...visible } = order;   // don't hand out more than needed
      return { structuredContent: visible };
    },
  );

  server.registerTool(
    "find_orders_by_email",
    {
      title: "Find orders by email",
      description: "List a customer's orders, newest first, when they don't know the order ID. Returns at most 5 orders.",
      inputSchema: z.object({
        email: z.email().describe("The customer's email address"),
      }),
      annotations: { readOnlyHint: true },
    },
    async ({ email }) => {
      const found = orders
        .filter((o) => o.customerEmail === email.toLowerCase())
        .sort((a, b) => b.orderedAt.localeCompare(a.orderedAt))
        .slice(0, 5)
        .map((o) => `${o.id} ordered ${o.orderedAt}, ${o.status}, $${o.total}`);
      const text = found.length > 0 ? found.join("\n") : `No orders for ${email}.`;
      return { content: [{ type: "text", text }] };
    },
  );

  server.registerResource(
    "return-policy",
    "larkspur://policies/returns",
    { title: "Return policy", description: "Larkspur Home's customer return policy", mimeType: "text/markdown" },
    async (uri) => ({ contents: [{ uri: uri.href, text: RETURN_POLICY }] }),
  );

  return server;
}

if (import.meta.main) {
  serveStdio(createServer);
  console.error("larkspur-orders MCP server running on stdio");   // stderr, never stdout
}
```

Let's go through it.

### Registering a tool

`server.registerTool(name, config, handler)` takes three things:

- The **name** the model will use, `get_order`. Use `snake_case` verbs; [Tool design](info:tool-design) explains why names matter.
- A **config**: a human-readable `title`, the `description` the model reads to decide when to call the tool, an `inputSchema`, and optional `outputSchema` and `annotations`.
- An async **handler** that receives the validated arguments.

The `inputSchema` is a Zod schema. The SDK converts it to the JSON Schema that clients see in `tools/list`, and it validates every call against it before your handler runs. If a model sends `{ "orderId": "10234" }`, the handler never sees it; the SDK answers with an error result that explains the problem:

```
Input validation error: Invalid arguments for tool get_order: orderId: Invalid string: must match pattern /^A-\d{5}$/
```

That message goes back to the model, which can fix the ID and try again. Your handler can trust its input types.

### Structured results

A tool result has a `content` array of blocks (text, images, resource links) that the host passes to the model.

When a tool declares an `outputSchema`, it promises machine-readable output as well. The handler returns `structuredContent`, and the SDK checks it against the schema. If you don't supply `content`, the SDK also adds the JSON as a text block, so clients that ignore `structuredContent` still get the data. `get_order` uses this; `find_orders_by_email` has no output schema and returns plain text, which is easier for a model to read when the result is a short list.

Notice what `get_order` leaves out: the customer's email address. The model doesn't need it to answer "where is my order?", and every field you return ends up in a prompt, in logs and possibly in a reply. Return what the task needs.

### Errors: isError vs protocol errors

MCP has two kinds of errors, and the difference matters:

- **Tool execution errors** are results with `isError: true` and a message. "No order A-99999" is one. The model reads it and can react: ask the customer for the right ID, try `find_orders_by_email`, or apologize. Write these messages for the model: say what went wrong and what to do next.
- **Protocol errors** are JSON-RPC errors: an unknown tool name, malformed JSON. They mean the client did something wrong, not the tool. The client receives them as exceptions.

Rule of thumb: if a model could recover by trying something different, return `isError: true`. Don't throw.

### Resources

`registerResource` exposes read-only data at a URI. Here it's the return policy as Markdown. A host can list resources and read `larkspur://policies/returns` to put the policy into context. For a large policy library, you'd offer a `search_policy` tool instead and let the model fetch what it needs; that's [RAG](info:rag).

### Serving over stdio

`serveStdio(createServer)` connects the server to the process's stdin and stdout. It takes a **factory** function rather than a server instance, so the SDK can create a fresh server when it needs one, for example to serve a client that still speaks an older protocol revision.

The `import.meta.main` check is true only when this file is run directly (`node server.ts`), not when another file imports `createServer`. That lets tests reuse the same server.

## Testing with a raw request

Because requests are stateless, you can test the server by piping one JSON-RPC line into it, with no handshake first:

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"find_orders_by_email","arguments":{"email":"maya.chen@example.com"},"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}' | node server.ts
```

Output (the first line is the server's stderr):

```
larkspur-orders MCP server running on stdio
{"result":{"content":[{"type":"text","text":"A-10234 ordered 2026-12-02, delivered, $149"}],"resultType":"complete","_meta":{"io.modelcontextprotocol/serverInfo":{"name":"larkspur-orders","version":"1.0.0"}}},"jsonrpc":"2.0","id":1}
```

When stdin closes, the server exits. This trick is handy in shell scripts and CI smoke tests.

## Testing with a client

For anything more, use the client SDK, as a host would:

```bash
npm install @modelcontextprotocol/client
```

Create `client.ts` next to the server:

```ts
import { Client } from "@modelcontextprotocol/client";
import { StdioClientTransport } from "@modelcontextprotocol/client/stdio";

const client = new Client(
  { name: "larkspur-test", version: "1.0.0" },
  { versionNegotiation: { mode: "auto" } },
);
await client.connect(new StdioClientTransport({ command: "node", args: ["server.ts"], cwd: import.meta.dirname }));
console.log(`Connected: ${client.getNegotiatedProtocolVersion()}`);

const { tools } = await client.listTools();
for (const tool of tools) {
  console.log(`${tool.name}: ${tool.description}`);
}

const result = await client.callTool({ name: "get_order", arguments: { orderId: "A-10234" } });
console.log(result.structuredContent);

const missing = await client.callTool({ name: "get_order", arguments: { orderId: "A-99999" } });
console.log(missing.isError, missing.content);

const policy = await client.readResource({ uri: "larkspur://policies/returns" });
console.log(policy.contents[0]);

await client.close();
```

`StdioClientTransport` starts `node server.ts` as a child process. Run the client:

```bash
node client.ts
```

```
Connected: 2026-07-28
larkspur-orders MCP server running on stdio
get_order: Look up one Larkspur Home order by its ID (format A-12345). Returns status, items, total and dates. Use it before answering any question about a specific order.
find_orders_by_email: List a customer's orders, newest first, when they don't know the order ID. Returns at most 5 orders.
{
  id: 'A-10234',
  customerName: 'Maya Chen',
  items: [ { sku: 'TBL-OAK-S', name: 'Oak side table', qty: 1, price: 149 } ],
  total: 149,
  status: 'delivered',
  orderedAt: '2026-12-02',
  deliveredAt: '2026-12-09'
}
true [
  {
    type: 'text',
    text: 'No order A-99999. Ask the customer to check the ID in their confirmation email.'
  }
]
{
  uri: 'larkspur://policies/returns',
  text: '# Larkspur Home return policy\n' + ...
}
```

The server's startup line appears among the client's output because the child process's stderr is passed through to your terminal by default.

```warn header="Opt into the current protocol on the client"
The `versionNegotiation` option matters. Without it, the v2 client defaults to the older 2025 handshake for compatibility, and `getNegotiatedProtocolVersion()` reports `2025-11-25`. `mode: "auto"` asks the server with `server/discover` first and falls back to the old handshake only for servers that don't understand it. [Using MCP servers from your app](info:mcp-client), an optional deep dive, uses this client to give the tools to Claude.
```

```smart header="Use it from Claude Code"
Any MCP host can launch this server. For example, in Claude Code: `claude mcp add larkspur-orders -- node /absolute/path/to/server.ts`. Then ask "what's the status of order A-10871?" and watch it call `get_order`.
```

## Summary

- `McpServer` plus `registerTool(name, { title, description, inputSchema, outputSchema, annotations }, handler)` defines a tool; the SDK turns Zod schemas into JSON Schema and validates every call.
- With an `outputSchema`, return `structuredContent`; the SDK validates it and adds a JSON text block for clients that need one.
- Return `isError: true` with an actionable message for failures the model can recover from; protocol errors are for broken requests.
- Return only the fields the task needs; everything you return ends up in prompts and logs.
- `serveStdio(factory)` serves over stdio; log to stderr only.
- Test with a single piped JSON-RPC line, or with `Client` and `StdioClientTransport`; set `versionNegotiation: { mode: "auto" }` on the client.
