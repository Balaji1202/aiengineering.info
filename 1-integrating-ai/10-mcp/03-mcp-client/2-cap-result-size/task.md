importance: 4

---

# Cap the result size

You connect the assistant to a third-party inventory server. One of its tools, `list_stock`, sometimes returns 200 KB of text. That fills the context window, costs money on every later turn, and buries the useful part.

Write `trimResult(text, maxChars = 4000)` and use it in `runOnServer`. When it cuts a result, it should tell the model that it did and how to get a smaller result. Test it on a 300-line order list with `maxChars` set to 200.
