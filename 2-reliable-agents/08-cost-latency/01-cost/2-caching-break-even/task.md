importance: 4

---

# When does caching pay?

A Larkspur classifier sends the same 3,000-token prefix (instructions and examples) with every request. With the 5-minute cache on Opus 5.6, the first request writes the prefix at $5 per million tokens, and each later request within the TTL reads it at $0.20. Without caching, every request pays $4 per million for the prefix.

Write a short script that prints the prefix cost with and without caching for 1, 2, 3, 10 and 100 requests. From how many requests does caching pay off? What does that tell you about a classifier that runs once an hour?
