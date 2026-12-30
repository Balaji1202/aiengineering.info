```ts
import type { Invoice } from "./read-invoice.ts";

export type PurchaseOrder = {
  id: string;
  supplier: string;
  lines: { sku: string; quantity: number; unitPrice: number }[];
};

const cents = (n: number) => Math.round(n * 100);

export function matchPurchaseOrder(invoice: Invoice, po: PurchaseOrder): string[] {
  const problems: string[] = [];
  const norm = (s: string) => s.trim().toLowerCase();
  if (norm(invoice.supplier) !== norm(po.supplier)) {
    problems.push(`supplier "${invoice.supplier}" isn't "${po.supplier}" on ${po.id}`);
  }

  const ordered = new Map(po.lines.map((line) => [line.sku, line]));
  for (const line of invoice.lineItems) {
    if (line.sku === null) {
      problems.push(`line without SKU: ${line.description}, ${line.amount.toFixed(2)} (check by hand)`);
      continue;
    }
    const want = ordered.get(line.sku);
    if (!want) {
      problems.push(`${line.sku} isn't on ${po.id}`);
      continue;
    }
    if (line.quantity > want.quantity) {
      problems.push(`${line.sku}: billed ${line.quantity}, ordered ${want.quantity}`);
    }
    if (cents(line.unitPrice) !== cents(want.unitPrice)) {
      problems.push(`${line.sku}: billed ${line.unitPrice.toFixed(2)} each, ordered at ${want.unitPrice.toFixed(2)}`);
    }
  }
  return problems;
}
```

The SKU-less freight line is reported, not rejected: freight is normal, but nothing on the purchase order says how much it should be, so a person looks at it. A quantity *lower* than ordered isn't a problem on the invoice; it's a partial delivery, and the next invoice should bill the rest.

```ts
import { test } from "node:test";
import assert from "node:assert/strict";
import { matchPurchaseOrder, type PurchaseOrder } from "./match-po.ts";
import type { Invoice } from "./read-invoice.ts";

const po: PurchaseOrder = {
  id: "PO-7714",
  supplier: "Oakline Furniture Supply",
  lines: [
    { sku: "OK-TBL-S", quantity: 12, unitPrice: 96 },
    { sku: "OK-SHF-5", quantity: 4, unitPrice: 131 },
  ],
};

const invoice = (lineItems: Invoice["lineItems"]): Invoice => ({
  supplier: "Oakline Furniture Supply", invoiceNumber: "INV-20931", invoiceDate: "2026-12-18",
  currency: "USD", lineItems, subtotal: 0, tax: 0, total: 0,
});
const table = { sku: "OK-TBL-S", description: "Oak side table", quantity: 12, unitPrice: 96, amount: 1152 };

test("a matching invoice has no problems", () => {
  assert.deepEqual(matchPurchaseOrder(invoice([table]), po), []);
});

test("billing more than was ordered is a problem", () => {
  assert.deepEqual(matchPurchaseOrder(invoice([{ ...table, quantity: 14, amount: 1344 }]), po),
    ["OK-TBL-S: billed 14, ordered 12"]);
});

test("an unknown SKU is a problem", () => {
  const mirror = { sku: "OK-MIR-R", description: "Round mirror", quantity: 2, unitPrice: 70, amount: 140 };
  assert.deepEqual(matchPurchaseOrder(invoice([table, mirror]), po), ["OK-MIR-R isn't on PO-7714"]);
});
```

```
✔ a matching invoice has no problems
✔ billing more than was ordered is a problem
✔ an unknown SKU is a problem
ℹ tests 3
ℹ pass 3
```
