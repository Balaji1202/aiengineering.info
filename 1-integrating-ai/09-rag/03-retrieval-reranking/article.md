# Retrieval and reranking

In a RAG system, the model can only be as good as what you retrieve. If the right chunk isn't in the prompt, no prompt engineering will fix the answer. This article covers the techniques that make retrieval better, and, just as important, how to measure whether they do.

We'll combine vector search with keyword search, merge the two with reciprocal rank fusion, measure recall on labeled questions, then add reranking and query rewriting.

## Where vector search fails

Run vector search (with the toy embedder from [Embeddings](info:embeddings)) on a question about gift cards:

```
Do gift cards expire?
  vector:  returns-window 0.00, damaged-items 0.00
```

Every score is zero: the toy model has no dimension for gift cards, so it has no idea what the question is about. A real embedding model does far better than this, but the failure is real in a milder form. Product names, SKUs, order numbers, error codes and rare terms carry little "meaning", and their embeddings are close to many unrelated texts. Search for `LH-2291 walnut console` and vector search may return any walnut furniture.

Good old keyword search handles exactly these cases. It also has the opposite weakness: it can't connect "broken" with "damaged". So we use both.

## Keyword search with BM25

**BM25** is the standard scoring function of keyword search engines such as Elasticsearch and OpenSearch. (Postgres's built-in full-text ranking uses a different formula, but extensions add BM25.) For each query word found in a document, it adds a score that:

- grows with how often the word appears in the document, but with diminishing returns (`k1` controls how fast it saturates),
- is higher for rare words (the **IDF**, inverse document frequency): "gift" in 1 of 7 documents says much more than "days" in 4 of 7,
- is lower in long documents (`b` controls this length normalization), so a long page doesn't win just by containing more words.

In production you'd use your database's or search engine's implementation. Writing a small one shows there's no magic. `bm25.ts`:

```ts
const STOPWORDS = new Set(["a", "an", "the", "is", "are", "be", "i", "me", "my", "can", "do", "does", "how", "what", "when", "will", "get", "have", "to", "of", "in", "on", "at", "it", "for", "and", "or", "with", "you", "your"]);

// A crude stemmer: "returned" and "returns" both become "return".
const stem = (word: string) => (word.length > 4 ? word.replace(/(ed|s)$/, "") : word);

export function tokenize(text: string): string[] {
  const words = text.toLowerCase().match(/[a-z0-9]+(?:-[a-z0-9]+)*/g) ?? [];
  return words.filter((w) => !STOPWORDS.has(w)).map(stem);
}

type Doc = { id: string; text: string };

export function bm25Index(docs: Doc[], k1 = 1.2, b = 0.75) {
  const tokenized = docs.map((d) => tokenize(d.text));
  const avgLength = tokenized.reduce((sum, t) => sum + t.length, 0) / docs.length;

  // In how many documents does each term appear?
  const docFreq = new Map<string, number>();
  for (const terms of tokenized) {
    for (const term of new Set(terms)) docFreq.set(term, (docFreq.get(term) ?? 0) + 1);
  }

  return function search(query: string, k = 3) {
    const queryTerms = tokenize(query);
    const scored = docs.map((doc, i) => {
      const terms = tokenized[i];
      let score = 0;
      for (const term of queryTerms) {
        const n = docFreq.get(term) ?? 0;
        if (n === 0) continue;
        const idf = Math.log(1 + (docs.length - n + 0.5) / (n + 0.5));   // rare terms count more
        const tf = terms.filter((t) => t === term).length;
        score += idf * (tf * (k1 + 1)) / (tf + k1 * (1 - b + b * terms.length / avgLength));
      }
      return { id: doc.id, score };
    });
    return scored.filter((s) => s.score > 0).sort((a, b) => b.score - a.score).slice(0, k);
  };
}
```

Stopwords ("how", "do", "the") are dropped because they match everything. The stemmer is deliberately crude; real engines use proper stemmers per language. Without stemming, "return" wouldn't match "returned", which is a classic keyword-search miss.

## Hybrid search with reciprocal rank fusion

Now we have two ranked lists per query. How do we merge them? We can't add the scores: cosine similarity is between -1 and 1, and BM25 scores are unbounded. They aren't comparable.

**Reciprocal rank fusion** (RRF) ignores the scores and uses only positions. Each list gives a document `1 / (k + rank)`, and the contributions are summed. With the customary `k = 60`, first place is worth 1/61, second place 1/62, and so on. A document that ranks well in *both* lists beats one that's first in only one. `rrf.ts`:

```ts
// Reciprocal rank fusion: merge ranked lists of ids using only their positions.
export function rrf(rankings: string[][], k = 60): { id: string; score: number }[] {
  const scores = new Map<string, number>();
  for (const ranking of rankings) {
    ranking.forEach((id, rank) => {
      scores.set(id, (scores.get(id) ?? 0) + 1 / (k + rank + 1));   // rank is 0-based
    });
  }
  return [...scores].map(([id, score]) => ({ id, score })).sort((a, b) => b.score - a.score);
}
```

Combine the two searches in `hybrid.ts`:

```ts
import { policies } from "./policies.ts";
import { toyEmbed } from "./toy-embed.ts";
import { search, type Chunk } from "./search.ts";
import { bm25Index } from "./bm25.ts";
import { rrf } from "./rrf.ts";

export const index: Chunk[] = policies.map((p) => ({ id: p.id, text: p.text, vector: toyEmbed(p.text) }));
export const keywordSearch = bm25Index(policies);

export function hybridSearch(query: string, k = 3) {
  const byVector = search(toyEmbed(query), index, 10).filter((h) => h.score > 0).map((h) => h.chunk.id);
  const byKeyword = keywordSearch(query, 10).map((h) => h.id);
  return rrf([byVector, byKeyword]).slice(0, k);
}
```

Each search contributes its top 10 candidates, and fusion picks the final k. Compare all three on two questions:

```ts
import { toyEmbed } from "./toy-embed.ts";
import { search } from "./search.ts";
import { index, keywordSearch, hybridSearch } from "./hybrid.ts";

for (const query of ["Do gift cards expire?", "My lamp arrived broken"]) {
  console.log(query);
  console.log("  vector: ", search(toyEmbed(query), index, 2).map((h) => `${h.chunk.id} ${h.score.toFixed(2)}`).join(", "));
  console.log("  keyword:", keywordSearch(query, 2).map((h) => `${h.id} ${h.score.toFixed(2)}`).join(", "));
  console.log("  hybrid: ", hybridSearch(query, 2).map((h) => `${h.id} ${h.score.toFixed(4)}`).join(", "));
}
```

```
Do gift cards expire?
  vector:  returns-window 0.00, damaged-items 0.00
  keyword: gift-cards 6.58
  hybrid:  gift-cards 0.0164
My lamp arrived broken
  vector:  damaged-items 0.88, shipping 0.59
  keyword: 
  hybrid:  damaged-items 0.0164, shipping 0.0161
```

Keyword search rescues the gift-card question, vector search rescues the broken lamp, and hybrid gets both right.

In Postgres you can do the same in one place: pgvector for the vector list, Postgres full-text search (`tsvector`, `ts_rank`) or a BM25 extension for the keyword list, and RRF in SQL or in your code.

## Measure with recall@k

Two examples are anecdotes. To know whether a change helps, you need a **labeled set**: real questions, each with the chunks a good answer needs. Then compute **recall@k**: of the relevant chunks, what fraction appears in the top k? It's the right metric for RAG retrieval, because the model can only use what's in the prompt; the exact order inside the top k matters less.

`recall.ts`:

```ts
import { toyEmbed } from "./toy-embed.ts";
import { search } from "./search.ts";
import { index, keywordSearch, hybridSearch } from "./hybrid.ts";

// Each question, with the documents a good answer needs.
const labeled = [
  { query: "My lamp arrived broken", relevant: ["damaged-items"] },
  { query: "Do gift cards expire?", relevant: ["gift-cards"] },
  { query: "How long until I get my money back?", relevant: ["refunds"] },
  { query: "Can I return a clearance item?", relevant: ["final-sale"] },
  { query: "When will my order ship?", relevant: ["shipping"] },
  { query: "I paid with a gift card, how is my refund paid?", relevant: ["gift-cards", "refunds"] },
  { query: "How many days do I have to send something back?", relevant: ["returns-window"] },
  { query: "How do I clean an oak dresser?", relevant: ["wood-care"] },
];

type Retriever = (query: string, k: number) => string[];

function recallAtK(retrieve: Retriever, k: number): number {
  let total = 0;
  for (const { query, relevant } of labeled) {
    const found = retrieve(query, k);
    total += relevant.filter((id) => found.includes(id)).length / relevant.length;
  }
  return total / labeled.length;
}

const retrievers: Record<string, Retriever> = {
  vector: (q, k) => search(toyEmbed(q), index, k).filter((h) => h.score > 0).map((h) => h.chunk.id),
  keyword: (q, k) => keywordSearch(q, k).map((h) => h.id),
  hybrid: (q, k) => hybridSearch(q, k).map((h) => h.id),
};

for (const [name, retrieve] of Object.entries(retrievers)) {
  console.log(name.padEnd(8), `recall@1 ${recallAtK(retrieve, 1).toFixed(2)}`, `recall@3 ${recallAtK(retrieve, 3).toFixed(2)}`);
}
```

```
vector   recall@1 0.81 recall@3 0.88
keyword  recall@1 0.31 recall@3 0.63
hybrid   recall@1 0.94 recall@3 1.00
```

On this set, hybrid finds every relevant document in its top 3. Don't read too much into these exact numbers: the set is tiny and the embedder is a toy. What carries over is the method. Build a labeled set from real customer questions (start with 30–50; [Eval datasets](info:eval-datasets) covers how), run every retrieval change against it, and keep the change only if recall improves. While you were building the labeled set, you also built the first part of a RAG eval.

```warn header="Hybrid isn't automatically better"
While building this example, an early version of `bm25.ts` had no stemming and fewer stopwords. Hybrid search then scored *worse* than vector search alone on recall@1, because keyword matches on "return" and "how" pushed the right document down. Small details decide whether a technique helps. Measure; don't assume.
```

## Reranking

Embedding search is fast because documents are embedded *once*, independently of any question. That's also its limit: the document's vector never "sees" the question.

A **reranker** (also called a cross-encoder) takes the question and one document *together* and scores how well the document answers the question. It's much more accurate, and much slower, since it runs once per question-document pair. So retrieval becomes two stages:

1. **Retrieve** wide and cheap: hybrid search for the top 20–100 candidates.
2. **Rerank** narrow and precise: score only those candidates, keep the top 3–5 for the prompt.

Voyage AI offers rerankers through the same API as its embeddings. `rerank.ts`:

```ts
type RerankResponse = {
  data: { index: number; relevance_score: number }[];
  usage: { total_tokens: number };
};

export async function rerank(query: string, documents: string[], topK: number) {
  const response = await fetch("https://ai.mongodb.com/v1/rerank", {
    method: "POST",
    headers: {
      "content-type": "application/json",
      authorization: `Bearer ${process.env.VOYAGE_API_KEY}`,
    },
    body: JSON.stringify({ query, documents, model: "rerank-3", top_k: topK }),
  });
  if (!response.ok) {
    throw new Error(`Voyage API error ${response.status}: ${await response.text()}`);
  }
  const body = (await response.json()) as RerankResponse;
  // Results come sorted by relevance; index points back into `documents`.
  return body.data.map((r) => ({ text: documents[r.index], score: r.relevance_score }));
}
```

The response lists results sorted by `relevance_score`, each with the `index` of the document in your input. Check the current model names and limits in Anthropic's [embeddings guide](https://platform.claude.com/docs/en/build-with-claude/embeddings) and the [rerank API reference](https://www.mongodb.com/docs/api/doc/atlas-embedding-and-reranking-api/operation/operation-rerankdocuments).

You can also use an LLM as a reranker: send the question and the numbered candidates to a small, cheap model and ask for the ids of the relevant ones as [structured output](info:schemas). It's flexible (you can describe what "relevant" means for your domain) but slower and more expensive per query than a dedicated reranker.

Rerankers add a network call and latency to every question. Add one when your recall@20 is good but recall@3 isn't: the right chunk is found but ranked too low.

## Query rewriting

Customers don't write search queries. They write: "hi!! so I got the walnut thing last week, paid with the card my sister gave me for my birthday, and one of the legs is wobbly, what are my options". The important words are buried.

**Query rewriting** asks a model to turn the message into a better search query before retrieval. It's a small, well-defined task, so a fast, cheap model is a good fit:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

// A small, fast model is enough to rewrite a query.
export async function rewriteQuery(customerMessage: string): Promise<string> {
  const response = await client.messages.create({
    model: "claude-haiku-5-5",
    max_tokens: 200,
    messages: [{
      role: "user",
      content: `Rewrite this customer message as a short search query for our store policy documents.
Keep the key facts (product condition, payment method, timing). Reply with the query only.

<message>
${customerMessage}
</message>`,
    }],
  });
  const text = response.content
    .filter((block) => block.type === "text")
    .map((block) => block.text)
    .join("")
    .trim();
  return text || customerMessage;   // fall back to the original
}
```

A typical result for the message above:

```
damaged defective furniture return options gift card refund
```

Variations: generate several queries and search for each (useful for two-part questions like this one, which needs both the damaged-items and the gift-card policy), or ask the model to write a hypothetical answer and search with *that*, since an answer looks more like a document than a question does. Each one adds a model call to every question, so measure that it improves recall before keeping it.

## Summary

- Retrieval quality limits answer quality. If the right chunk isn't retrieved, the model can't use it.
- Vector search handles paraphrases; keyword search (BM25) handles exact terms, names and codes. Hybrid search uses both.
- Reciprocal rank fusion merges ranked lists using positions only, so incomparable scores don't matter.
- Measure retrieval with recall@k on a labeled set of real questions, and keep a change only if it helps.
- Rerankers score question and document together: retrieve wide and cheap, then rerank a few dozen candidates precisely.
- Query rewriting turns messy messages into good search queries; it costs a model call per question, so measure it.
