importance: 3

---

# Normalize once, compare fast

`cosine` computes both vector lengths on every call. When you compare one query with 100,000 stored vectors, that's 100,000 wasted length calculations for the stored side.

1. Write `normalize(v)`, which returns a vector pointing the same way with length 1.
2. Show that for `a = [3, 4]` and `b = [4, 3]`, `dot(normalize(a), normalize(b))` equals `cosine(a, b)`.
3. What does `cosine([3, 4], [30, 40])` return, and why?
