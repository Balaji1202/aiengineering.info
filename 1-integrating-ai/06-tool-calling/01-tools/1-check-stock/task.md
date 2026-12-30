importance: 5

---

# A stock tool

Larkspur's warehouse system can tell you stock levels. Here's a stand-in:

```ts
const stock: Record<string, { available: number; restockDate: string | null }> = {
  "LMP-BRS-T": { available: 0, restockDate: "2027-01-12" },
  "TBL-OAK-S": { available: 14, restockDate: null },
};

function checkStock(sku: string) {
  return stock[sku] ?? null;
}
```

Define a `check_stock` tool for it, send the question "Is the brass table lamp (LMP-BRS-T) in stock?", and when the model asks for the tool, validate the input and print what `checkStock` returns. If the model doesn't ask for a tool, print the stop reason instead.
