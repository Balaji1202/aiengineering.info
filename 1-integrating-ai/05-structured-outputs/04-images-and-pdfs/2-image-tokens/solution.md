Check whether the image fits; if not, search for the largest width that fits, deriving the height from the aspect ratio.

```ts
const MAX_EDGE = 2576;
const MAX_TOKENS = 4784;

const tokensFor = (w: number, h: number) => Math.ceil(w / 28) * Math.ceil(h / 28);
const fits = (w: number, h: number) =>
  Math.ceil(w / 28) * 28 <= MAX_EDGE && Math.ceil(h / 28) * 28 <= MAX_EDGE && tokensFor(w, h) <= MAX_TOKENS;

export function imageTokens(width: number, height: number): { width: number; height: number; tokens: number } {
  if (fits(width, height)) return { width, height, tokens: tokensFor(width, height) };
  // Binary search on the long edge: lo always fits, hi never does.
  const portrait = height > width;
  const long = portrait ? height : width;
  const short = portrait ? width : height;
  let lo = 1;
  let hi = long;
  while (lo + 1 < hi) {
    const mid = Math.floor((lo + hi) / 2);
    const other = Math.max(Math.round((mid * short) / long), 1);
    if (fits(mid, other)) lo = mid;
    else hi = mid;
  }
  const other = Math.max(Math.round((lo * short) / long), 1);
  const [w, h] = portrait ? [other, lo] : [lo, other];
  return { width: w, height: h, tokens: tokensFor(w, h) };
}

for (const [w, h] of [[1280, 720], [1920, 1080], [4032, 3024]]) {
  const r = imageTokens(w, h);
  console.log(`${w}x${h} -> ${r.width}x${r.height}, ${r.tokens} tokens`);
}
```

```
1280x720 -> 1280x720, 1196 tokens
1920x1080 -> 1920x1080, 2691 tokens
4032x3024 -> 2212x1659, 4740 tokens
```

The phone photo is scaled down to fit the token limit, not the edge limit, so it costs about as much as two large screenshots. If the photo only has to show that a table leg is cracked, scaling it to 1280 pixels wide yourself (around 1,200 tokens) cuts the cost by three quarters; check on a few real photos that the model still sees the damage. `countTokens` gives the exact number when you need it; JavaScript's `Math.round` rounds halves up where the API rounds them to even, so a result can differ by a pixel.
