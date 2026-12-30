importance: 3

---

# A two-stage retriever

Write `retrieve(query, k)` that:

1. takes the top 10 candidates from `hybridSearch`,
2. reranks them with `rerank()` from the article,
3. returns the top `k` policies, each with its rerank score.

It should return an empty array, without calling the reranker, when hybrid search finds nothing.

How would you find out whether the reranker is worth its extra latency?
