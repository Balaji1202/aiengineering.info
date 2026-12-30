importance: 4

---

# Review a schema

A teammate wrote this schema to analyze customer feedback emails. Each line marked with a number causes a problem with structured outputs. What goes wrong, and how would you fix it?

```ts
const Feedback = z.object({
  orderId: z.string(),                                  // 1
  rating: z.number().min(1).max(5),                     // 2
  issuesByProduct: z.record(z.string(), z.string()),    // 3
});
```

And this raw schema, sent with `messages.create()`:

```json
{
  "type": "object",
  "properties": {
    "orderId": { "type": "string", "nullable": true }
  },
  "required": ["orderId"]
}
```

Hint: there are two problems in the raw schema.
