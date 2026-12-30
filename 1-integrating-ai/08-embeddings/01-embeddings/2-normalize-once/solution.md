```ts
import { cosine, dot } from "./similarity.ts";

function normalize(v: number[]): number[] {
  const length = Math.sqrt(dot(v, v));
  return v.map((x) => x / length);
}

const a = [3, 4];
const b = [4, 3];
console.log(cosine(a, b));                          // 0.96
console.log(dot(normalize(a), normalize(b)));       // 0.96
console.log(cosine(a, [30, 40]));                   // 1
```

`[3, 4]` has length 5, so it normalizes to `[0.6, 0.8]`; `[4, 3]` becomes `[0.8, 0.6]`. Their dot product is `0.48 + 0.48 = 0.96`, the same as the cosine.

`[30, 40]` is `[3, 4]` scaled by 10. It points in exactly the same direction, so the cosine is 1. Cosine similarity only cares about direction, not length.

So normalize stored vectors once, when you index them, then compare with a plain dot product. Vector databases do the same thing internally, and many embedding APIs (Voyage's included) already return unit-length vectors.
