importance: 4

---

# Don't embed the same text twice

Larkspur re-indexes its policy pages every night. Most pages don't change, but the indexer embeds all of them again, and every call costs money and rate limit.

Write `withCache(embed, model)`. It takes an `embed` function with the same signature as the one in `voyage.ts` and returns a new function that:

- sends only texts it hasn't embedded before (with the same model and `input_type`) to the real `embed`,
- sends each new text once, even if it appears twice in one call,
- returns vectors in the same order as the input.

Test it with a fake `embed` that counts how many texts it receives:

```ts
let sent = 0;
const fakeEmbed: EmbedFn = async (texts) => {
  sent += texts.length;
  return texts.map((t) => [t.length, 1]);
};

const embed = withCache(fakeEmbed, "voyage-4");
await embed(["Refunds take 5-10 business days.", "Orders ship in 3-7 business days."], "document");
await embed(["Refunds take 5-10 business days.", "Final sale items can't be returned."], "document");
await embed(["Refunds take 5-10 business days."], "query");
console.log(sent);   // 4
```

Why is the answer 4 and not 3?
