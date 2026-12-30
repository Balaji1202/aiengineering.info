```ts
import type Anthropic from "@anthropic-ai/sdk";
import type { Client } from "@modelcontextprotocol/client";

export type Route = { client: Client; toolName: string };

// Collect tools from several servers, prefixing each name with the server's label
export async function claudeToolsFromAll(
  servers: Record<string, Client>,
): Promise<{ tools: Anthropic.Tool[]; routes: Map<string, Route> }> {
  const tools: Anthropic.Tool[] = [];
  const routes = new Map<string, Route>();
  for (const [label, client] of Object.entries(servers)) {
    const { tools: serverTools } = await client.listTools();
    for (const tool of serverTools) {
      const name = `${label}__${tool.name}`;
      if (name.length > 64) throw new Error(`Tool name too long: ${name}`);
      tools.push({ name, description: tool.description ?? tool.title ?? "", input_schema: tool.inputSchema });
      routes.set(name, { client, toolName: tool.name });
    }
  }
  return { tools, routes };
}

export async function runRouted(
  routes: Map<string, Route>,
  block: Anthropic.ToolUseBlock,
): Promise<Anthropic.ToolResultBlockParam> {
  const route = routes.get(block.name);
  if (!route) {
    return { type: "tool_result", tool_use_id: block.id, content: `Unknown tool ${block.name}`, is_error: true };
  }
  try {
    const result = await route.client.callTool({ name: route.toolName, arguments: block.input as Record<string, unknown> });
    const text = result.content
      .map((part) => (part.type === "text" ? part.text : `[${part.type} content omitted]`))
      .join("\n");
    return { type: "tool_result", tool_use_id: block.id, content: text, is_error: result.isError === true };
  } catch (err) {
    return { type: "tool_result", tool_use_id: block.id, content: `Tool call failed: ${String(err)}`, is_error: true };
  }
}
```

Connected to two copies of `larkspur-orders` labeled `orders` and `archive`, the tool list is:

```
[
  'orders__get_order',
  'orders__find_orders_by_email',
  'archive__get_order',
  'archive__find_orders_by_email'
]
```

and calling the unprefixed `get_order` returns `{ content: 'Unknown tool get_order', is_error: true }` instead of throwing.

The routing table is the important part: it's an **allowlist**. The model can only reach tools you listed, on the server you listed them for. Prefixes also help the model: `support__search` and `orders__search` are no longer ambiguous. Keep labels short; they cost tokens in every request and count toward the 64-character limit.
