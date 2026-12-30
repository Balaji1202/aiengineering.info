```ts
function sizeByBlockType(messages: Anthropic.MessageParam[]): Map<string, number> {
  const totals = new Map<string, number>();
  const add = (type: string, size: number) => totals.set(type, (totals.get(type) ?? 0) + size);

  for (const message of messages) {
    if (typeof message.content === "string") {
      add(`${message.role} text`, message.content.length);
      continue;
    }
    for (const block of message.content) {
      add(`${message.role} ${block.type}`, JSON.stringify(block).length);
    }
  }
  return new Map([...totals].sort((a, b) => b[1] - a[1]));
}

for (const [type, size] of sizeByBlockType(messages)) {
  console.log(`${type.padEnd(20)} ${size}`);
}
```

Output:

```
user tool_result     583
assistant tool_use   181
assistant text       71
user text            67
```

Even in this tiny two-tool conversation, tool results are the largest part, more than everything else combined. In real agents with database rows, documents and search results, the gap is far bigger.

A `Map` keeps insertion order, so sorting the entries once and building a new `Map` gives a largest-first result that's easy to print. Run this on logged conversations from your own app: it tells you which tool to slim down first.
