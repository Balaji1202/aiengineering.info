importance: 5

---

# Filters and a minimum score

Larkspur starts shipping to Canada, and adds a Canadian shipping policy. Each chunk now has a `region`:

```ts
type Chunk = { id: string; text: string; vector: number[]; region: "US" | "CA" };
```

Change `search` so it takes an options object:

```ts
search(queryVector, chunks, { k: 2, minScore: 0.6, where: (c) => c.region === "CA" });
```

- `where` keeps only chunks that pass the test (default: keep all),
- `minScore` drops hits scoring below it (default: 0),
- `k` defaults to 3.

If nothing passes, return an empty array. Test it with the toy embedder, the policies, and this extra chunk:

```ts
{
  id: "shipping-ca",
  text: "Orders to Canada ship in 5-10 business days. Duties are included at checkout.",
  vector: toyEmbed("Orders to Canada ship in 5-10 business days."),
  region: "CA",
}
```

Why should you filter *before* taking the top k, not after?
