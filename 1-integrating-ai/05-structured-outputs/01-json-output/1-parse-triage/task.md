importance: 5

---

# Parse a triage reply

Write a function `parseTriage(text: string)` that turns a model reply into a checked `Triage` object, using the type from the article:

```ts
type Triage = {
  category: "shipping" | "returns" | "billing" | "other";
  urgency: "low" | "normal" | "high";
  orderId: string | null;
};
```

It should never throw. Instead it returns `{ ok: true, triage }` or `{ ok: false, error }`, where `error` says what was wrong, so you can log it.

Test it on these replies. Only the first two should succeed:

```ts
const replies = [
  '{"category": "returns", "urgency": "high", "orderId": "A-10871"}',
  'Here you go:\n```json\n{"category": "billing", "urgency": "normal", "orderId": null}\n```',
  '{"category": "Returns", "urgency": "high", "orderId": "A-10871"}',
  '{"category": "returns", "urgency": "urgent", "orderId": "A-10871"}',
  '{"category": "shipping", "urgency": "low", "orderId": 10871}',
  '{"category": "returns", "urg',
  "I can't tell what this ticket is about.",
];
```
