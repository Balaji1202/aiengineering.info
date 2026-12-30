```ts
import { cosine } from "./similarity.ts";
import { toyEmbed } from "./toy-embed.ts";
import { policies } from "./policies.ts";

type Chunk = { id: string; text: string; vector: number[]; region: "US" | "CA" };
type Options = { k?: number; minScore?: number; where?: (chunk: Chunk) => boolean };

function search(queryVector: number[], chunks: Chunk[], { k = 3, minScore = 0, where = () => true }: Options = {}) {
  return chunks
    .filter(where)                                         // filter first, then rank
    .map((chunk) => ({ chunk, score: cosine(queryVector, chunk.vector) }))
    .filter((hit) => hit.score >= minScore)
    .sort((a, b) => b.score - a.score)
    .slice(0, k);
}

const index: Chunk[] = [
  ...policies.map((p) => ({ id: p.id, text: p.text, vector: toyEmbed(p.text), region: "US" as const })),
  {
    id: "shipping-ca",
    text: "Orders to Canada ship in 5-10 business days. Duties are included at checkout.",
    vector: toyEmbed("Orders to Canada ship in 5-10 business days."),
    region: "CA",
  },
];

const q = toyEmbed("When will my order ship?");
console.log(search(q, index, { k: 2, where: (c) => c.region === "CA" }).map((h) => h.chunk.id));
console.log(search(q, index, { k: 3, minScore: 0.6 }).map((h) => h.chunk.id));
console.log(search(toyEmbed("Do you sell lamps?"), index, { minScore: 0.6 }));
```

```
[ 'shipping-ca' ]
[ 'shipping-ca', 'shipping' ]
[]
```

If you take the top k first and filter afterwards, the US policies can fill all k places, the filter removes them, and the Canadian customer gets nothing back even though a Canadian policy exists. Filtering first means every one of the k places goes to an allowed chunk.

This is the same problem that approximate indexes have with filters, described in the article: the index picks candidates before the `WHERE` clause runs.

A minimum score turns "the closest chunks" into "the closest chunks that are close enough". Without it, search always returns k results, even for a question that no document answers. The right threshold depends on the embedding model, so pick it by looking at scores for questions you know are answerable and questions you know aren't.
