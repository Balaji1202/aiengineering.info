importance: 5

---

# Split long sections

`chunkMarkdown` turns each `##` section into one chunk. That breaks down when one section is very long, like a 3,000-word warranty section.

Write `chunkMarkdownMax(docId, markdown, maxChars)`:

- sections that fit in `maxChars` stay as one chunk, unchanged,
- longer sections are split at paragraph boundaries (blank lines) into pieces of at most `maxChars`,
- every piece keeps the context header (`Returns and refunds > Refunds`),
- pieces get ids with a number: `returns-policy#refunds-1`, `returns-policy#refunds-2`.

Run it on `docs/returns-policy.md` with `maxChars = 200` and print each id with its length. What should happen to a single paragraph that is longer than `maxChars` on its own?
