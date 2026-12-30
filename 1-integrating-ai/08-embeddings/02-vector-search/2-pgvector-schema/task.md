importance: 3

---

# A table for every help center

Larkspur's support tool will serve several brands. Each chunk belongs to one `brand`, and each brand has a few thousand chunks. Embeddings come from `voyage-4` with the default 1,024 dimensions.

Write the SQL to:

1. create the table, including what you need to detect changed text and to survive a later switch of embedding model,
2. index it for cosine search,
3. find the 5 chunks closest to a query vector for one brand.

Then answer: what happens to the query if you created the index with `vector_l2_ops`?
