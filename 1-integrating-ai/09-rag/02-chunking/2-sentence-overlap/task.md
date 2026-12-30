importance: 3

---

# Overlap by sentences

Character overlap repeats a random slice of text, often half a word. Overlap by whole sentences is cleaner.

Write `chunkBySentences(text, maxChars)` that groups whole sentences into chunks of at most `maxChars` (a single sentence longer than that becomes its own chunk), and starts each new chunk with the last sentence of the previous one.

Try it on:

```ts
const text = "Refunds go to your original payment method. Once we receive your return, the refund reaches your account in 5-10 business days. Refunds over $100 are reviewed by a manager before they're issued. Items paid for with a gift card are refunded as store credit.";
```

with `maxChars = 160`.
