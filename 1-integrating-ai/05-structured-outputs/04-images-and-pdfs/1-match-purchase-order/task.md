importance: 4

---

# Match the invoice to the purchase order

`checkInvoice` catches invoices that don't add up. It can't catch a supplier who bills for 12 side tables when Larkspur ordered 10, or at last year's price.

Write `matchPurchaseOrder(invoice, po)` that compares an extracted `Invoice` with Larkspur's purchase order:

```ts
type PurchaseOrder = {
  id: string;
  supplier: string;
  lines: { sku: string; quantity: number; unitPrice: number }[];
};
```

Return a list of problems, empty when everything matches:

- the supplier name differs (ignore case and surrounding spaces),
- an invoice line has a SKU that isn't on the purchase order,
- a line bills more units than were ordered, or a different unit price,
- lines without a SKU (freight, for example) are allowed, but list them so a person sees them.

Test it with `node:test`: a matching invoice, an over-billed quantity, and an unknown SKU.
