importance: 3

---

# Where does the context go?

`describeRequest` from the article shows the size of each message. In a long conversation it's more useful to know the totals by *kind* of content: how much is user text, how much is tool results, how much is tool calls.

Write `sizeByBlockType(messages: Anthropic.MessageParam[])` that returns the total JSON size per role and block type (for example `user tool_result`, `assistant text`), largest first. A message whose `content` is a plain string counts as `text`.

Test it on this conversation:

```ts
const messages: Anthropic.MessageParam[] = [
  { role: "user", content: "My order A-10234 arrived with a cracked leg. Can I still return it?" },
  { role: "assistant", content: [
    { type: "text", text: "Let me check your order and our return policy." },
    { type: "tool_use", id: "toolu_1", name: "get_order", input: { order_id: "A-10234" } },
    { type: "tool_use", id: "toolu_2", name: "search_policy", input: { query: "return damaged item" } },
  ] },
  { role: "user", content: [
    { type: "tool_result", tool_use_id: "toolu_1", content: JSON.stringify({
      id: "A-10234", customerEmail: "maya.chen@example.com", customerName: "Maya Chen",
      items: [{ sku: "TBL-OAK-S", name: "Oak side table", qty: 1, price: 189 }],
      total: 189, status: "delivered", orderedAt: "2026-12-01", deliveredAt: "2026-12-15",
    }) },
    { type: "tool_result", tool_use_id: "toolu_2", content:
      "Returns: items can be returned within 30 days of delivery.\n" +
      "Damaged or defective items get a free return label and a replacement or refund.\n" +
      "Items marked final sale can't be returned." },
  ] },
];
```
