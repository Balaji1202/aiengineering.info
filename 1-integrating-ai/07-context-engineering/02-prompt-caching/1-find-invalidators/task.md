importance: 5

---

# Find the invalidators

Larkspur's support assistant uses automatic caching, yet `cache_read_input_tokens` is almost always `0`. Here's how each request is built:

```ts
type Session = { userName: string; tier: "standard" | "plus"; canRefund: boolean };

export async function answer(session: Session, history: Anthropic.MessageParam[]) {
  const tools = Object.values(allTools).filter((tool) => session.canRefund || tool.name !== "issue_refund");
  return client.messages.create({
    model: session.tier === "plus" ? "claude-opus-5-6" : "claude-sonnet-5-6",
    max_tokens: 4000,
    system: `Today is ${new Date().toISOString()}. You are helping ${session.userName}.\n\n${handbook}`,
    tools,
    messages: history,
    cache_control: { type: "ephemeral" },
  });
}
```

Find every reason the prefix differs between requests, and rewrite `answer` so that all customers share one cached prefix. Keep the behavior: customers without refund rights must not get refunds.
