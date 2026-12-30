importance: 5

---

# Look at the misses

A single recall number tells you *how much* retrieval fails, not *why*. Add a function `misses(retrieve, k)` to `recall.ts` that returns, for every labeled question where a relevant document wasn't found in the top k, the question, the missing ids, and the ids that were returned instead.

Print the misses at `k = 1` for the vector and keyword retrievers. For each miss, decide which kind of failure it is:

- a vocabulary gap (the question and the document use different words),
- an unknown term (the retriever has no idea what a word means),
- a question that needs more than one document.
