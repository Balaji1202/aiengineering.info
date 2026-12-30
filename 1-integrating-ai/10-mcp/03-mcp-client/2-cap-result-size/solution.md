```ts
export function trimResult(text: string, maxChars = 4000): string {
  if (text.length <= maxChars) return text;
  const dropped = text.length - maxChars;
  return `${text.slice(0, maxChars)}\n[Result truncated: ${dropped} more characters not shown. Ask for something more specific.]`;
}
```

In `runOnServer`, wrap the joined text before building the result:

```ts
return { type: "tool_result", tool_use_id: block.id, content: trimResult(text), is_error: result.isError === true };
```

On a 300-line order list with `maxChars` 200:

```
A-10000 ordered 2026-11-01, delivered, $50
A-10001 ordered 2026-11-02, delivered, $51
A-10002 ordered 2026-11-03, delivered, $52
A-10003 ordered 2026-11-04, delivered, $53
A-10004 ordered 2026-11-05, 
[Result truncated: 12949 more characters not shown. Ask for something more specific.]
```

The note matters as much as the cut. Without it, the model may treat the first 4,000 characters as the complete answer ("the customer has 90 orders") and draw wrong conclusions. With it, the model knows it saw part of the data and can call the tool again with a narrower query.

Cutting at a character count can split a line or a JSON object, as above. For JSON results, a better approach is to cut whole items from the array and report how many were left out. [Keeping context small](info:small-context) covers more strategies. The best fix, when you own the server, is a tool that never returns that much: pagination and filters, see [MCP tool design and security](info:mcp-tool-design).
