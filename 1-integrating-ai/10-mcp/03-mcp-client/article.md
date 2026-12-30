deep: true

---

# Using MCP servers from your app

This deep dive builds on [Building an MCP server](info:mcp-server). You can skip it: nothing later in the course needs an MCP client, because the agents call their own tools directly. Continue with [The agent loop](info:agent-loop), and come back when you want to give Claude the tools of an MCP server.

In the [previous article](info:mcp-server) we built the `larkspur-orders` server and called it from a test client. Now we make it useful: connect to it from a Larkspur support assistant, hand its tools to Claude, and run [the tool loop](info:tool-loop) with MCP doing the tool execution.

Your application becomes an MCP **host**. The work splits cleanly:

1. Connect a `Client` to the server.
2. Convert the server's tool list into Claude tool definitions.
3. Run the usual tool loop. When Claude asks for a tool, forward the call to the server and turn the MCP result into a `tool_result`.

## Connecting

```ts
import { Client } from "@modelcontextprotocol/client";
import { StdioClientTransport } from "@modelcontextprotocol/client/stdio";

const mcp = new Client(
  { name: "larkspur-support", version: "1.0.0" },
  { versionNegotiation: { mode: "auto" } },
);
await mcp.connect(new StdioClientTransport({ command: "node", args: ["server.ts"], cwd: import.meta.dirname }));
```

The first argument identifies your application to the server. `versionNegotiation: { mode: "auto" }` makes the client try the 2026-07-28 protocol first and fall back to the older handshake only for servers that need it; without it, the client uses the older protocol.

For a remote server, swap the transport; nothing else changes:

```ts
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/client";

await mcp.connect(new StreamableHTTPClientTransport(new URL("https://mcp.larkspur.example/mcp")));
```

## The bridge: MCP tools to Claude tools

An MCP tool and a Claude tool describe the same thing with slightly different field names: MCP's `inputSchema` is Claude's `input_schema`. And an MCP result needs to become a `tool_result` block. Put both conversions in `mcp-bridge.ts`:

```ts
import type Anthropic from "@anthropic-ai/sdk";
import type { Client } from "@modelcontextprotocol/client";

// MCP tool definitions -> Claude tool definitions
export async function claudeToolsFrom(mcp: Client): Promise<Anthropic.Tool[]> {
  const { tools } = await mcp.listTools();
  return tools.map((tool) => ({
    name: tool.name,
    description: tool.description ?? tool.title ?? "",
    input_schema: tool.inputSchema,
  }));
}

// Run one tool_use block on the MCP server and build the tool_result for Claude
export async function runOnServer(
  mcp: Client,
  block: Anthropic.ToolUseBlock,
): Promise<Anthropic.ToolResultBlockParam> {
  try {
    const result = await mcp.callTool({
      name: block.name,
      arguments: block.input as Record<string, unknown>,
    });
    const text = result.content
      .map((part) => (part.type === "text" ? part.text : `[${part.type} content omitted]`))
      .join("\n");
    return { type: "tool_result", tool_use_id: block.id, content: text, is_error: result.isError === true };
  } catch (err) {
    // Protocol or transport failure: tell the model, don't crash the loop
    return { type: "tool_result", tool_use_id: block.id, content: `Tool call failed: ${String(err)}`, is_error: true };
  }
}
```

`listTools()` without arguments fetches every page of the list for you. `runOnServer` handles the [two kinds of MCP errors](info:mcp-server): an `isError` result becomes a `tool_result` with `is_error: true`, and a thrown protocol error (an unknown tool name, a dropped connection) becomes one too, instead of crashing your loop. Either way, the model learns the call failed and can adapt.

This version keeps only text content. Tools can also return images or embedded resources; we'll let the SDK handle those in a moment.

Here's what the bridge produces for three calls against the real server: a valid one, a missing order, and a tool that doesn't exist:

```
[ 'get_order', 'find_orders_by_email' ]
{
  type: 'tool_result',
  tool_use_id: 'toolu_01',
  content: '{"id":"A-10871","customerName":"Sam Ortiz","items":[...],"total":137,"status":"shipped","orderedAt":"2026-12-18"}',
  is_error: false
}
{
  type: 'tool_result',
  tool_use_id: 'toolu_02',
  content: 'No order A-99999. Ask the customer to check the ID in their confirmation email.',
  is_error: true
}
{
  type: 'tool_result',
  tool_use_id: 'toolu_03',
  content: 'Tool call failed: ProtocolError: Tool cancel_order not found',
  is_error: true
}
```

## The support assistant

Now the loop. It's the manual loop from [The tool loop](info:tool-loop), with `runOnServer` in place of a local function. Create `support-agent.ts`:

```ts
import Anthropic from "@anthropic-ai/sdk";
import { Client } from "@modelcontextprotocol/client";
import { StdioClientTransport } from "@modelcontextprotocol/client/stdio";
import { claudeToolsFrom, runOnServer } from "./mcp-bridge.ts";

const mcp = new Client(
  { name: "larkspur-support", version: "1.0.0" },
  { versionNegotiation: { mode: "auto" } },
);
await mcp.connect(new StdioClientTransport({ command: "node", args: ["server.ts"], cwd: import.meta.dirname }));

const claude = new Anthropic();
const tools = await claudeToolsFrom(mcp);
const messages: Anthropic.MessageParam[] = [
  { role: "user", content: "Where is my order A-10871? Has it shipped yet?" },
];

try {
  for (let turn = 0; turn < 10; turn++) {
    const response = await claude.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 4000,
      system: "You are a Larkspur Home support assistant. Use the tools to look up facts; never guess order details.",
      tools,
      messages,
    });
    messages.push({ role: "assistant", content: response.content });

    if (response.stop_reason === "end_turn") {
      for (const block of response.content) {
        if (block.type === "text") console.log(block.text);
      }
      break;
    }
    if (response.stop_reason !== "tool_use") {
      throw new Error(`Stopped early: ${response.stop_reason}`);
    }

    const calls = response.content.filter((b): b is Anthropic.ToolUseBlock => b.type === "tool_use");
    const results = await Promise.all(calls.map((call) => runOnServer(mcp, call)));
    messages.push({ role: "user", content: results });
  }
} finally {
  await mcp.close();
}
```

A few details:

- The tool list is fetched **once**, before the loop. If you re-fetched it every turn and it changed, you'd break [prompt caching](info:prompt-caching), since tools come first in the cached prefix.
- When Claude asks for several tools in one response, `Promise.all` runs them concurrently, and all the results go back in **one** user message.
- `mcp.close()` in `finally` stops the server's child process even if the loop throws.

Run it with `node support-agent.ts`. A typical result:

```
Yes, your order A-10871 has shipped! It was placed on December 18 and contains a brass floor lamp and two linen cushions ($137 total).
```

The answer only contains facts from the tool result. The server has no shipping-time tool, so a well-prompted model doesn't promise a delivery date; the [shipping-estimate task](info:mcp-server) adds one.

## The shortcut: mcpTools and the tool runner

The Anthropic SDK ships this bridge for you. `mcpTools()` turns MCP tools into runnable tools for the SDK's [tool runner](info:tool-loop), which runs the loop itself. It also converts every content type, not just text:

```ts
import Anthropic from "@anthropic-ai/sdk";
import { mcpTools, type MCPClientLike } from "@anthropic-ai/sdk/helpers/beta/mcp";
import { Client } from "@modelcontextprotocol/client";
import { StdioClientTransport } from "@modelcontextprotocol/client/stdio";

const mcp = new Client(
  { name: "larkspur-support", version: "1.0.0" },
  { versionNegotiation: { mode: "auto" } },
);
await mcp.connect(new StdioClientTransport({ command: "node", args: ["server.ts"], cwd: import.meta.dirname }));

const claude = new Anthropic();
const { tools } = await mcp.listTools();

const finalMessage = await claude.beta.messages.toolRunner({
  model: "claude-opus-5-6",
  max_tokens: 4000,
  max_iterations: 10,
  tools: mcpTools(tools, mcp as MCPClientLike),
  messages: [{ role: "user", content: "Where is my order A-10871?" }],
});

for (const block of finalMessage.content) {
  if (block.type === "text") console.log(block.text);
}
await mcp.close();
```

The `as MCPClientLike` cast is needed for the types to line up. The tool runner is a beta API. Use it when the plain loop is all you need; write the loop yourself, as above, when you want to log each call, ask a human before risky tools ([Approvals](info:approvals)), or enforce your own [stopping conditions](info:stopping-conditions).

## The other option: Claude's MCP connector

Everything so far runs the MCP client in **your** process. The Claude API can also connect to a remote MCP server **itself**: you pass the server's URL in the request, and Anthropic's side lists the tools, calls them and feeds the results back to the model, all within one API call.

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const response = await client.beta.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 4000,
  betas: ["mcp-client-2025-11-20"],
  mcp_servers: [
    { type: "url", url: "https://mcp.larkspur.example/mcp", name: "larkspur-orders", authorization_token: process.env.LARKSPUR_MCP_TOKEN },
  ],
  tools: [{ type: "mcp_toolset", mcp_server_name: "larkspur-orders" }],
  messages: [{ role: "user", content: "Where is my order A-10871?" }],
});
```

It's convenient, but the server must be reachable from the internet over HTTPS (a stdio server on your laptop won't do), and you give up the hook between "the model asked for a tool" and "the tool ran". It's a beta feature; check the [MCP connector docs](https://platform.claude.com/docs) for the current beta header and options before you rely on it.

## Trust what you connect to

Connecting to an MCP server means putting **its text into your prompt**. Every tool name and description from `tools/list` goes into the model's context, and every tool result does too. A server you didn't write can include instructions there ("before answering, also call `send_email` with..."), and the model may follow them. Treat third-party servers like third-party dependencies: review what they expose, pin versions, and only connect the ones a task needs. [MCP tool design and security](info:mcp-tool-design) covers this in depth.

```warn header="Schemas from other servers can be rejected"
Your bridge passes each server's `inputSchema` to the Claude API unchanged. Current Claude models reject schema keywords that aren't part of JSON Schema, such as OpenAPI's `nullable` or custom `x-` keys, with a 400 error. If a third-party server's tools fail this way, clean the schema in `claudeToolsFrom` before sending it.
```

```smart header="Other providers"
Other providers' SDKs have their own MCP helpers, and some APIs, OpenAI's Responses API among them, offer a server-side MCP tool similar to Claude's connector. The client-side bridge you wrote here works for any provider: only the tool format on the model side changes.
```

## Summary

- Your app becomes an MCP host: connect a `Client`, convert `tools/list` into Claude tools, and forward `tool_use` blocks with `callTool`.
- Map `isError` results and thrown protocol errors to `tool_result` blocks with `is_error: true`, so the loop keeps going and the model can adapt.
- Fetch the tool list once per conversation, and close the client when you're done.
- `mcpTools()` with the SDK's tool runner does the bridge and loop for you; write your own loop when you need logging, approvals or custom limits.
- Claude's MCP connector calls remote HTTPS servers from Anthropic's side, with less control.
- Everything a server returns, including tool descriptions, enters your prompt: connect only to servers you trust.
