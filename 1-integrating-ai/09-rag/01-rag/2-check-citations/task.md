importance: 4

---

# Check the citations

The model was told to cite document ids in square brackets. Write `checkCitations(answer, retrievedIds)` that returns:

```ts
{ ok: boolean; cited: string[]; unknown: string[] }
```

- `cited`: the distinct ids cited in the answer,
- `unknown`: cited ids that weren't among the retrieved documents,
- `ok`: true if there's at least one citation and none are unknown.

Test it with `retrievedIds = ["damaged-items", "returns-window"]` and these answers:

```text
No. Damaged items get a free return label [damaged-items].
No. Damaged items get a free return label [damaged-items], and refunds take 5-10 days [refunds].
Yes, you can send it back.
```

What should your app do when `ok` is false?
