Add to the end of `recall.ts`:

```ts
function misses(retrieve: Retriever, k: number) {
  const result: { query: string; missing: string[]; got: string[] }[] = [];
  for (const { query, relevant } of labeled) {
    const got = retrieve(query, k);
    const missing = relevant.filter((id) => !got.includes(id));
    if (missing.length > 0) result.push({ query, missing, got });
  }
  return result;
}

for (const name of ["vector", "keyword"]) {
  console.log(name);
  for (const m of misses(retrievers[name], 1)) {
    console.log(`  "${m.query}" missing ${m.missing.join(", ")}; got [${m.got.join(", ")}]`);
  }
}
```

```
vector
  "Do gift cards expire?" missing gift-cards; got []
  "I paid with a gift card, how is my refund paid?" missing refunds; got [gift-cards]
keyword
  "My lamp arrived broken" missing damaged-items; got []
  "How long until I get my money back?" missing refunds; got []
  "Can I return a clearance item?" missing final-sale; got [returns-window]
  "I paid with a gift card, how is my refund paid?" missing refunds; got [gift-cards]
  "How many days do I have to send something back?" missing returns-window; got [shipping]
  "How do I clean an oak dresser?" missing wood-care; got []
```

- **Unknown term:** "Do gift cards expire?" for vector search. The toy model has no dimension for gift cards. With a real model, the same kind of miss happens with product codes and internal names.
- **Vocabulary gap:** almost all the keyword misses. "broken" vs "damaged", "money back" vs "refund", "clearance" vs "final sale", "clean" vs "wipe". The keyword miss on "send something back" is the same gap: the only overlapping word is "days", which also appears in the shipping policy.
- **Needs more than one document:** the gift-card refund question. With `k = 1` it can never be fully answered, by any retriever. That's a signal about `k`, not about the retriever.

Each kind has a different fix: hybrid search for unknown terms, embeddings or synonyms for vocabulary gaps, a larger `k` or query rewriting into several queries for multi-document questions. Reading the misses tells you which fix to try; the recall number then tells you whether it worked.
