```ts
import { policies } from "./policies.ts";
import { hybridSearch } from "./hybrid.ts";
import { rerank } from "./rerank.ts";

export async function retrieve(query: string, k = 3) {
  // Stage 1: cheap and wide. Take more candidates than you need.
  const candidates = hybridSearch(query, 10).map((hit) => policies.find((p) => p.id === hit.id)!);
  if (candidates.length === 0) return [];

  // Stage 2: expensive and precise, on the candidates only.
  const ranked = await rerank(query, candidates.map((p) => p.text), k);
  return ranked.map((r) => ({
    ...candidates.find((p) => p.text === r.text)!,
    score: r.score,
  }));
}

console.log(await retrieve("Can I return a clearance item?"));
```

The reranker can only reorder what stage 1 found, so stage 1 must be generous: a document that isn't in the top 10 candidates can never come back. In a real corpus, 20–100 candidates is common.

To decide whether it's worth it, extend `recall.ts` with a `reranked` retriever and compare recall@3 with and without reranking on your labeled set. Measure latency too (p50 and p95, see [Cost and latency tracking](info:cost-latency-tracking)). Keep the reranker if the recall gain matters for answer quality and the added latency fits your budget; for a chat reply, an extra fraction of a second is often fine, for autocomplete it isn't.
