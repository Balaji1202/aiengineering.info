```ts
// Cohen's kappa: agreement between two labelers, corrected for agreement by chance.
export function cohensKappa(a: string[], b: string[]): number {
  const n = a.length;
  const observed = a.filter((label, i) => label === b[i]).length / n;

  // If both labeled at random with their own label frequencies, how often would they agree?
  const labels = new Set([...a, ...b]);
  let expected = 0;
  for (const label of labels) {
    const pa = a.filter((x) => x === label).length / n;
    const pb = b.filter((x) => x === label).length / n;
    expected += pa * pb;
  }
  return (observed - expected) / (1 - expected);
}

const priya = ["damaged", "shipping", "returns", "product_question", "billing", "returns", "damaged", "returns",
  "shipping", "billing", "damaged", "product_question", "other", "damaged", "shipping", "billing",
  "damaged", "damaged", "returns", "shipping", "other", "other", "damaged", "billing"];
const marco = ["damaged", "shipping", "returns", "product_question", "billing", "returns", "damaged", "returns",
  "shipping", "billing", "damaged", "product_question", "other", "damaged", "shipping", "returns",
  "damaged", "damaged", "returns", "product_question", "other", "other", "returns", "billing"];

console.log(`kappa: ${cohensKappa(priya, marco).toFixed(2)}`);

// Two labelers who always say "damaged" agree 100% and learn nothing:
const lazy = Array(24).fill("damaged");
console.log(`kappa, both always "damaged": ${cohensKappa(lazy, lazy.map((x, i) => (i === 0 ? "other" : x))).toFixed(2)}`);
```

```bash
node kappa.ts
```

```
kappa: 0.85
kappa, both always "damaged": 0.00
```

Priya and Marco agree on 87.5% of cases; after removing what chance would give them, kappa is 0.85. The two "lazy" labelers agree on 23 of 24 cases (96%), but chance alone predicts almost exactly that, so kappa is 0.

There's no universal threshold, but as a rough guide, a kappa above about 0.8 is usually treated as strong agreement, and anything much lower means the labeling guide needs work before the labels can be trusted. Always look at the disagreements themselves too: one number can't tell you whether they're slips or a gap in the guide.
