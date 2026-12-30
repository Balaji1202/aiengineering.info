```ts
type CitationCheck = { ok: boolean; cited: string[]; unknown: string[] };

export function checkCitations(answer: string, retrievedIds: string[]): CitationCheck {
  const cited = [...new Set([...answer.matchAll(/\[([a-z0-9-]+)\]/g)].map((m) => m[1]))];
  const unknown = cited.filter((id) => !retrievedIds.includes(id));
  return { ok: cited.length > 0 && unknown.length === 0, cited, unknown };
}

const retrieved = ["damaged-items", "returns-window"];

console.log(checkCitations(
  "No. Damaged items get a free return label [damaged-items].", retrieved));
console.log(checkCitations(
  "No. Damaged items get a free return label [damaged-items], and refunds take 5-10 days [refunds].", retrieved));
console.log(checkCitations("Yes, you can send it back.", retrieved));
```

```
{ ok: true, cited: [ 'damaged-items' ], unknown: [] }
{
  ok: false,
  cited: [ 'damaged-items', 'refunds' ],
  unknown: [ 'refunds' ]
}
{ ok: false, cited: [], unknown: [] }
```

The second answer is the interesting one. "Refunds take 5-10 days" happens to be true, but it didn't come from the retrieved text: the model filled the gap from somewhere else and made up a citation for it. The third answer has no source at all.

When the check fails, don't send the answer automatically. Depending on the stakes: retry once, send the answer to a human for review, or reply with the fallback message. Either way, count the failures; a rising rate after a prompt or model change is exactly what [evals](info:first-eval) should catch.

The check is cheap, but it only proves the cited ids exist, not that the text supports the claim. Checking support needs a grader, often another model call ([Graders](info:graders)).
