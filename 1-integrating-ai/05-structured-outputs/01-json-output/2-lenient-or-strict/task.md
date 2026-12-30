importance: 3

---

# Lenient or strict?

Your `parseTriage` rejects about 2% of replies. A teammate suggests making it more forgiving before validating:

1. Trim whitespace and lowercase `category` and `urgency`, so `"Returns "` becomes `"returns"`.
2. Map `"urgent"`, `"critical"` and `"asap"` to `"high"`.
3. Accept `order_id` as another name for `orderId`.
4. If `category` is still not one of the four values, use `"other"`.

Which of these would you accept, and which would you push back on? Why?
