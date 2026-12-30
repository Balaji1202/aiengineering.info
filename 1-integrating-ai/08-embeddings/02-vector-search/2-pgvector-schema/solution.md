```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE help_chunks (
  id           text PRIMARY KEY,
  brand        text NOT NULL,
  doc_id       text NOT NULL,
  text         text NOT NULL,
  content_hash text NOT NULL,          -- re-embed only when the text changes
  model        text NOT NULL,          -- e.g. 'voyage-4'
  embedding    vector(1024) NOT NULL,
  updated_at   timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX ON help_chunks USING hnsw (embedding vector_cosine_ops);
CREATE INDEX ON help_chunks (brand);

SELECT id, text, 1 - (embedding <=> $1::vector) AS score
FROM help_chunks
WHERE brand = $2 AND model = 'voyage-4'
ORDER BY embedding <=> $1::vector
LIMIT 5;
```

`content_hash` lets the indexer skip text that hasn't changed. `model` records which model made each vector, so during a model switch you can hold old and new vectors side by side and never compare across them.

With only a few thousand chunks per brand, the database may well choose the `brand` index and compute distances for that brand's rows exactly, which is both fast and precise. Check with `EXPLAIN ANALYZE` which index your query actually uses.

If the HNSW index used `vector_l2_ops`, it would only help queries ordered by `<->`. Our query orders by `<=>`, so Postgres can't use that index and falls back to computing the distance for every matching row. The results are still correct, just slower. (For unit-length vectors such as Voyage's, L2 and cosine give the same ranking, so you could also switch the query to `<->`. Either way, the operator and the operator class must match.)
