importance: 4

---

# A search result budget

Larkspur's `search_policy` tool returns every matching passage, in full. On broad queries that's dozens of passages.

Write `formatSearchResults(results, maxResults, maxCharsEach)` that turns search results into the string returned to the model:

- only the `maxResults` best results, by `score`;
- each passage cut to `maxCharsEach` characters, with a visible marker when it was cut;
- a note when results were left out, with a hint for the model;
- a helpful message when there are no results at all.

```ts
type SearchResult = { title: string; text: string; score: number };

const results: SearchResult[] = [
  { title: "Damaged items", score: 0.91, text: "Damaged or defective items get a free return label and a replacement or refund. Report damage within 30 days of delivery and include a photo if you can." },
  { title: "Return window", score: 0.84, text: "Items can be returned within 30 days of delivery." },
  { title: "Gift cards", score: 0.12, text: "Gift cards can't be returned or exchanged." },
  { title: "Final sale", score: 0.47, text: "Items marked final sale can't be returned." },
];

console.log(formatSearchResults(results, 2, 80));
console.log(formatSearchResults([], 2, 80));
```
