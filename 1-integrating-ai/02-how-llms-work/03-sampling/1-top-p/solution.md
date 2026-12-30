```ts
function topP(probs: Record<string, number>, p: number): Record<string, number> {
  const sorted = Object.entries(probs).sort(([, a], [, b]) => b - a);

  const kept: [string, number][] = [];
  let cumulative = 0;
  for (const [token, prob] of sorted) {
    kept.push([token, prob]);
    cumulative += prob;
    if (cumulative >= p) {
      break;
    }
  }

  return Object.fromEntries(kept.map(([token, prob]) => [token, prob / cumulative]));
}

const probs = { " on": 0.44, " within": 0.27, " by": 0.16, " in": 0.09, " tomorrow": 0.04 };

for (const [token, prob] of Object.entries(topP(probs, 0.8))) {
  console.log(`${JSON.stringify(token)} ${(prob * 100).toFixed(1)}%`);
}
```

```
" on" 50.6%
" within" 31.0%
" by" 18.4%
```

The top two tokens add up to 0.71, which is less than 0.8, so `" by"` is included too (0.87). `" in"` and `" tomorrow"` are cut off and can never be picked. Dividing by the cumulative total rescales the survivors so they sum to 1 again.

Notice that top-p adapts to the shape of the distribution. When the model is confident (one token at 95%), top-p keeps a single token. When it's unsure, it keeps many. Top-k always keeps the same number, however confident the model is.
