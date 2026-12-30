```ts
type Review = { pass: true } | { pass: false; feedback: string };

export async function refine(
  draft: () => Promise<string>,
  review: (text: string) => Promise<Review>,
  revise: (text: string, feedback: string) => Promise<string>,
  maxRevisions = 2,
): Promise<{ text: string; revisions: number; passed: boolean }> {
  let text = await draft();
  for (let revisions = 0; ; revisions++) {
    const verdict = await review(text);
    if (verdict.pass) return { text, revisions, passed: true };
    if (revisions === maxRevisions) return { text, revisions, passed: false };
    text = await revise(text, verdict.feedback);
  }
}

// Stubs: a reviewer that wants the label ID and the refund timing.
const review = async (text: string): Promise<Review> => {
  const missing = [!text.includes("LBL-") && "the label ID", !text.includes("business days") && "refund timing"]
    .filter(Boolean);
  return missing.length === 0 ? { pass: true } : { pass: false, feedback: `Add ${missing.join(" and ")}.` };
};
let calls = 0;
const revise = async (text: string, feedback: string) => {
  calls++;
  console.log(`  revise: ${feedback}`);
  return feedback.includes("label") ? `${text} Your label is LBL-701.` : `${text} Refunds take 5-10 business days.`;
};

console.log(await refine(async () => "Sorry about the lamp.", review, revise));
console.log(await refine(async () => "Sorry about the lamp.", async () => ({ pass: false, feedback: "Be warmer." }),
  async (t) => t, 2));
console.log("revise calls in first run:", calls);
```

```
  revise: Add the label ID and refund timing.
  revise: Add refund timing.
{
  text: 'Sorry about the lamp. Your label is LBL-701. Refunds take 5-10 business days.',
  revisions: 2,
  passed: true
}
{ text: 'Sorry about the lamp.', revisions: 2, passed: false }
revise calls in first run: 2
```

In the first run the reviewer asked for two fixes, one per round, and the second revision passed. In the second run the reviewer never passes: the loop stops after two revisions and returns `passed: false` instead of looping forever or pretending the text is fine.

Returning `passed` matters more than it looks. A caller that gets `passed: false` can route the draft to a person; a caller that only gets text would send it. In production, also log `revisions` per call: if most drafts need two rounds, fix the drafting prompt, which is cheaper than paying for reviews and revisions on every email.
