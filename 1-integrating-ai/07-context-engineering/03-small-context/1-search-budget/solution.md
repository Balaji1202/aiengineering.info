```ts
function formatSearchResults(results: SearchResult[], maxResults: number, maxCharsEach: number): string {
  if (results.length === 0) return "No matching passages found. Try different keywords.";

  const top = [...results].sort((a, b) => b.score - a.score).slice(0, maxResults);
  const parts = top.map((result, i) => {
    const text = result.text.length > maxCharsEach
      ? `${result.text.slice(0, maxCharsEach).trimEnd()} [...]`
      : result.text;
    return `<result index="${i + 1}" title="${result.title}">\n${text}\n</result>`;
  });

  const hidden = results.length - top.length;
  if (hidden > 0) {
    parts.push(`[${hidden} lower-ranked results not shown. Search with more specific keywords to narrow them down.]`);
  }
  return parts.join("\n");
}
```

Output:

```
<result index="1" title="Damaged items">
Damaged or defective items get a free return label and a replacement or refund. [...]
</result>
<result index="2" title="Return window">
Items can be returned within 30 days of delivery.
</result>
[2 lower-ranked results not shown. Search with more specific keywords to narrow them down.]
```

and for no results:

```
No matching passages found. Try different keywords.
```

Every limit is visible to the model: `[...]` marks a cut passage, and the closing note says results were left out and what to do about it. The `<result>` tags make each passage easy to tell apart and to cite.

Sorting a copy (`[...results]`) leaves the caller's array untouched. Cutting at a character count can split a sentence; cutting at the last sentence end before the limit reads better, and is a nice extension.

The right numbers depend on the task. Start small, say 3 results of 500 characters, and raise them only when your evals show answers missing information.
