# Vector search

In [Embeddings](info:embeddings) we compared one question with every policy by hand. That's already a search engine: embed the question, score every stored vector, return the best ones. This is called **vector search** (or semantic search).

In this article we build it in plain TypeScript, then move it into Postgres with the pgvector extension, and see what changes when you have millions of vectors instead of seven.

## Brute force first

The simplest vector search compares the query with every stored vector and sorts by score. Save it as `search.ts`:

```ts
import { cosine } from "./similarity.ts";

export type Chunk = { id: string; text: string; vector: number[] };
export type Hit = { chunk: Chunk; score: number };

export function search(queryVector: number[], chunks: Chunk[], k = 3): Hit[] {
  return chunks
    .map((chunk) => ({ chunk, score: cosine(queryVector, chunk.vector) }))
    .sort((a, b) => b.score - a.score)
    .slice(0, k);
}
```

`k` is how many results to return; "top-k" is the usual name. We call the stored items *chunks* because in practice you store pieces of documents, not whole documents. [Chunking](info:chunking) explains why.

Search works in two phases. **Indexing** embeds every document once and stores the vector next to its text. **Querying** embeds only the question. With the toy model from the previous article:

```ts
import { policies } from "./policies.ts";
import { toyEmbed } from "./toy-embed.ts";
import { search, type Chunk } from "./search.ts";

// Index once: embed every document and keep the vector next to the text.
const index: Chunk[] = policies.map((p) => ({ id: p.id, text: p.text, vector: toyEmbed(p.text) }));

// Query many times.
for (const question of [
  "How long until I get my money back?",
  "Can I return a clearance item?",
]) {
  console.log(question);
  for (const hit of search(toyEmbed(question), index, 2)) {
    console.log(`  ${hit.score.toFixed(3)}  ${hit.chunk.id}`);
  }
}
```

```
How long until I get my money back?
  0.833  refunds
  0.707  gift-cards
Can I return a clearance item?
  0.949  final-sale
  0.577  returns-window
```

"Clearance" found the final-sale policy, and "money back" found refunds. With the real `embed()` from `voyage.ts`, index with `embed(texts, "document")` and query with `embed([question], "query")`; the search code doesn't change.

### How far does brute force go?

Further than you'd think. A query against 10,000 chunks of 1,024 numbers each is about 10 million multiplications, which takes milliseconds in Node. For an internal help center, a product catalog, or a few thousand support macros, an array in memory (loaded from a file or a table at startup) is a perfectly good vector store.

Brute force is also **exact**: it always finds the true top-k. Keep that in mind, because the faster methods below are not.

You need something more when:

- the vectors don't fit comfortably in memory, or many processes need them,
- documents change all the time and you need writes, deletes and transactions,
- you need filtering by metadata such as customer, region or permission,
- you have millions of vectors and need answers in milliseconds.

## Postgres with pgvector

You probably already run a relational database. **pgvector** is a Postgres extension that adds a `vector` column type, distance operators and vector indexes. Your vectors live next to the rest of your data, with the same backups, transactions and access control.

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE policy_chunks (
  id        text PRIMARY KEY,
  doc_id    text NOT NULL,
  title     text NOT NULL,
  text      text NOT NULL,
  embedding vector(1024) NOT NULL   -- must match the model's dimension
);
```

pgvector has three distance operators you'll use:

| Operator | Meaning |
|---|---|
| `<=>` | cosine distance (1 − cosine similarity) |
| `<#>` | negative inner product |
| `<->` | Euclidean (L2) distance |

They are *distances*: smaller means more similar. So we `ORDER BY` the distance ascending, and compute `1 - distance` when we want a similarity score.

From Node, use the `pg` package (`npm install pg`). pgvector accepts a vector as a string like `[0.1,0.2,0.3]`, which is exactly what `JSON.stringify` produces. `pgvector.ts`:

```ts
import pg from "pg";
import { embed } from "./voyage.ts";
import { policies } from "./policies.ts";

const db = new pg.Pool({ connectionString: process.env.DATABASE_URL });

// pgvector expects a vector as a string like "[0.1,0.2,0.3]"
const toSql = (vector: number[]) => JSON.stringify(vector);

export async function indexPolicies() {
  const vectors = await embed(policies.map((p) => p.text), "document");
  for (let i = 0; i < policies.length; i++) {
    const p = policies[i];
    await db.query(
      `INSERT INTO policy_chunks (id, doc_id, title, text, embedding)
       VALUES ($1, $2, $3, $4, $5)
       ON CONFLICT (id) DO UPDATE SET text = EXCLUDED.text, embedding = EXCLUDED.embedding`,
      [p.id, p.id, p.title, p.text, toSql(vectors[i])],
    );
  }
}

export async function searchPolicies(question: string, k = 3) {
  const [queryVector] = await embed([question], "query");
  const { rows } = await db.query<{ id: string; text: string; score: number }>(
    `SELECT id, text, 1 - (embedding <=> $1::vector) AS score
     FROM policy_chunks
     ORDER BY embedding <=> $1::vector
     LIMIT $2`,
    [toSql(queryVector), k],
  );
  return rows;
}

await indexPolicies();
console.log(await searchPolicies("How long do refunds take?"));
await db.end();
```

Without an index, this query is still brute force, done by the database: Postgres scans every row. That's fine for thousands of rows. For more, add an index.

## Approximate search and HNSW

Finding the exact top-k among millions of vectors means comparing with all of them. Vector indexes give that up: they find *almost* the best matches, much faster. This is **approximate nearest neighbor** (ANN) search.

The most common index is **HNSW** (Hierarchical Navigable Small World). It builds a graph where each vector links to some of its neighbors, in several layers from coarse to fine. A query starts at the top layer, hops toward closer and closer vectors, and stops when no neighbor is closer. It looks at a small fraction of the vectors and usually finds the right ones.

```sql
CREATE INDEX ON policy_chunks USING hnsw (embedding vector_cosine_ops);
```

The operator class must match the operator in your query: `vector_cosine_ops` for `<=>`, `vector_ip_ops` for `<#>`, `vector_l2_ops` for `<->`. If they don't match, Postgres silently ignores the index and scans the table.

HNSW has trade-offs:

- **Recall vs speed.** At query time, `hnsw.ef_search` (default 40) sets how many candidates the search keeps. Higher values find more of the true neighbors and run slower: `SET hnsw.ef_search = 100;`.
- **Build cost.** Building the graph takes time and memory, much more than a B-tree index. Insert in bulk first, then create the index.
- **Approximate means sometimes wrong.** A relevant chunk can be missed even though brute force would find it. Measure it: run a set of queries both ways and compare, as we'll do with [recall@k](info:retrieval-reranking).

```smart header="Other vector stores"
Dedicated vector databases (Pinecone, Qdrant, Weaviate, Milvus and others), search engines (Elasticsearch, OpenSearch), MongoDB Atlas, and most cloud databases offer the same building blocks: store vectors with metadata, top-k search, HNSW or similar indexes, and filters. The ideas in this article carry over. Start with what you already operate unless you've measured that it isn't enough.
```

## Metadata filters

Real searches have conditions. A Canadian customer needs the Canadian shipping policy; an archived policy shouldn't appear at all; a support agent may only see their own team's documents. Store those facts as ordinary columns and filter with `WHERE`:

```ts
export async function searchInLocale(queryVector: number[], locale: string, k = 3) {
  const { rows } = await db.query<{ id: string; text: string; score: number }>(
    `SELECT id, text, 1 - (embedding <=> $1::vector) AS score
     FROM policy_chunks
     WHERE locale = $2 AND active
     ORDER BY embedding <=> $1::vector
     LIMIT $3`,
    [JSON.stringify(queryVector), locale, k],
  );
  return rows;
}
```

With brute force, filtering is simple and exact. With an approximate index, it's subtle: the index first finds nearby vectors, then the filter throws some away, and you can get back fewer than `k` rows, or none, even though matching rows exist. pgvector's *iterative index scans* keep searching until enough rows pass the filter; check the [pgvector README](https://github.com/pgvector/pgvector) for the settings in your version. For a very selective filter (one customer's documents), a regular B-tree index on the filter column, or a partial index per group, often works better than the vector index.

```warn header="Permissions belong in the query"
If users may only see some documents, filter in the database query, not after the search and not in the prompt. A chunk that's retrieved and sent to the model can end up in the answer. We come back to this in [Least privilege](info:least-privilege) and [Data leakage](info:data-leakage).
```

## Keep the index in sync

A vector index is a copy of your documents. When a policy changes, its vector must change too, or search returns stale text. In practice:

- store a hash of the text next to the vector and re-embed only when it changes,
- delete vectors when a document is deleted,
- store the embedding model name; when you switch models, re-embed everything into a new column or table, then switch queries over.

## Summary

- Vector search embeds the query and returns the top-k stored vectors by similarity. Index once, query many times.
- Brute force is exact and fast enough for thousands to tens of thousands of chunks; start there.
- pgvector adds a `vector` type to Postgres. `<=>` is cosine distance: order ascending, and use `1 - distance` as similarity.
- HNSW indexes make search approximate and fast; tune `hnsw.ef_search` for recall vs speed, and match the operator class to the operator.
- Filter by metadata in the query, and be aware that filters plus approximate indexes can return fewer results than you asked for.
- Keep vectors in sync with documents and with the embedding model.
