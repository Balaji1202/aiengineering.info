**1. `orderId: z.string()`** has no way to say "there is no order ID". On feedback emails that don't mention one, the model has to produce a string anyway, so it makes one up. Use `z.string().nullable()` and describe when to use `null`.

**2. `z.number().min(1).max(5)`**: the API doesn't enforce number ranges. The SDK moves the range into the description as a hint and checks it when parsing, so a `0` or a `7` comes back as a `parse()` error rather than a valid result. That's safe, but you can do better: the set of allowed values is small, so make it an enum, which the API *does* enforce. In Zod 4, `z.literal([1, 2, 3, 4, 5])` becomes `"enum": [1, 2, 3, 4, 5]`.

**3. `z.record(...)`** is sent as an object with no properties and `additionalProperties: false`. The only valid value is `{}`, so every reply has an empty `issuesByProduct`, with no error. Use an array instead:

```ts
issues: z.array(z.object({
  product: z.string(),
  problem: z.string(),
})),
```

The fixed schema:

```ts
const Feedback = z.object({
  orderId: z.string().nullable().describe("Order ID like A-10234, or null if there is none"),
  rating: z.literal([1, 2, 3, 4, 5]).describe("How satisfied the customer sounds, 1 (angry) to 5 (delighted)"),
  issues: z.array(z.object({
    product: z.string(),
    problem: z.string(),
  })),
});
```

**The raw schema** has two problems:

- `"nullable": true` is OpenAPI, not JSON Schema. Current Claude models reject unknown keywords with a 400. Write `"type": ["string", "null"]`.
- It's missing `"additionalProperties": false`, which structured outputs require on every object. Zod adds it for you; raw schemas are sent exactly as written.
