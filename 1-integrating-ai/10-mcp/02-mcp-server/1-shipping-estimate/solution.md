Add this inside `createServer()`, next to the other tools:

```ts
server.registerTool(
  "get_shipping_estimate",
  {
    title: "Get shipping estimate",
    description:
      "Estimate delivery time in business days for a destination. " +
      "Use it when a customer asks how long delivery takes. Larkspur ships within the US only.",
    inputSchema: z.object({
      country: z.string().length(2).describe("Two-letter country code, e.g. US"),
    }),
    outputSchema: z.object({
      minBusinessDays: z.number(),
      maxBusinessDays: z.number(),
    }),
    annotations: { readOnlyHint: true },
  },
  async ({ country }) => {
    if (country.toUpperCase() !== "US") {
      return {
        isError: true,
        content: [{ type: "text", text: `Larkspur doesn't ship to ${country}. Tell the customer we ship within the US only.` }],
      };
    }
    return { structuredContent: { minBusinessDays: 3, maxBusinessDays: 7 } };
  },
);
```

Printing `structuredContent` for `US`, and `isError` plus `content` for the other two, gives (reformatted to one line each):

```
{ minBusinessDays: 3, maxBusinessDays: 7 }
true [ { type: 'text', text: "Larkspur doesn't ship to CA. Tell the customer we ship within the US only." } ]
true [ { type: 'text', text: 'Input validation error: Invalid arguments for tool get_shipping_estimate: country: Too big: expected string to have exactly 2 characters' } ]
```

Three things to notice:

- `CA` is a valid input, but the business rule fails, so the handler returns `isError: true` with an instruction for the model. It's not a crash.
- `Canada` never reaches the handler: the input schema rejects it, and the SDK writes the error message. The model can retry with `CA`.
- The numbers come from the tool, not from the model's memory. If shipping times change, you change one line here, and every application that uses the server gets the new answer.

The description says "within the US only". That gives the model the information up front, so it may answer an international question without calling the tool at all.
