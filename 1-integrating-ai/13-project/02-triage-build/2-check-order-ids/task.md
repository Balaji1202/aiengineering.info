importance: 3

---

# Double-check order IDs

The classifier extracts the order ID, and `classify.ts` drops any ID that doesn't look like `A-12345`. But a model can still miss an ID that's in the text, or return a well-formed ID that isn't there.

Write `src/order-id-check.ts` exporting `checkOrderId(ticket, classification)`. It compares the model's `orderId` with the IDs a regular expression finds in the subject and body (accepting `A-10356`, `a-10356` and `a10356`), and returns a flag string for the reviewer, or `null` when they agree:

- the model said `null` but the text contains an ID,
- the model's ID isn't in the text,
- the text contains more than one ID.

Write unit tests with `node:test`.
