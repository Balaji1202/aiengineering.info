```ts
const segmenter = new Intl.Segmenter("en", { granularity: "sentence" });

export function chunkBySentences(text: string, maxChars: number): string[] {
  const sentences = [...segmenter.segment(text)].map((s) => s.segment.trim()).filter(Boolean);
  const chunks: string[] = [];
  let current: string[] = [];

  for (const sentence of sentences) {
    if (current.length > 0 && [...current, sentence].join(" ").length > maxChars) {
      chunks.push(current.join(" "));
      current = [current[current.length - 1]];   // overlap: repeat the last sentence
    }
    current.push(sentence);
  }
  if (current.length > 0) chunks.push(current.join(" "));
  return chunks;
}

const text = "Refunds go to your original payment method. Once we receive your return, the refund reaches your account in 5-10 business days. Refunds over $100 are reviewed by a manager before they're issued. Items paid for with a gift card are refunded as store credit.";

for (const chunk of chunkBySentences(text, 160)) {
  console.log("-", chunk);
}
```

```
- Refunds go to your original payment method. Once we receive your return, the refund reaches your account in 5-10 business days.
- Once we receive your return, the refund reaches your account in 5-10 business days. Refunds over $100 are reviewed by a manager before they're issued.
- Refunds over $100 are reviewed by a manager before they're issued. Items paid for with a gift card are refunded as store credit.
```

Every sentence appears in full, and each chunk shares one sentence with its neighbor, so a question that spans two adjacent sentences still finds a chunk containing both.

The price is duplication: here, two of the four sentences are stored twice. More overlap means more vectors to store and more repeated text when several neighboring chunks are retrieved for the same question.

`Intl.Segmenter` is built into Node and splits text into sentences following Unicode rules. It's tempting to use a regex like `/[^.!?]+[.!?]+/g` instead, but it splits "4.5 dollars" and "e.g." in the wrong places.
