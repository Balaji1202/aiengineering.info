```ts
import type { Category } from "./dataset.ts";
import type { CaseResult } from "./run-eval.ts";

const categories: (Category | "error")[] = ["shipping", "returns", "billing", "other", "error"];

export function confusion(results: CaseResult[]): void {
  const counts = new Map<string, number>();
  for (const r of results) {
    const key = `${r.expected}>${r.actual}`;
    counts.set(key, (counts.get(key) ?? 0) + 1);
  }
  const pad = (s: string) => s.padEnd(10);
  console.log(pad("expected") + categories.map(pad).join(""));
  for (const expected of categories.slice(0, 4)) {
    const row = categories.map((actual) => pad(String(counts.get(`${expected}>${actual}`) ?? 0)));
    console.log(pad(expected) + row.join(""));
  }
}
```

For the keyword baseline (rows are the expected category, columns the actual answer):

```
expected  shipping  returns   billing   other     error     
shipping  5         0         0         0         0         
returns   1         1         2         3         0         
billing   0         0         2         2         0         
other     0         0         1         3         0
```

The diagonal holds the correct answers; everything else is a mistake, and *where* it sits says what kind:

- **Shipping is solved** (5 of 5). Any work there is wasted.
- **Returns is the problem**: only 1 of 7 right. Two returns tickets went to billing (both mention refunds) and three to other (damage described without the word "return").
- Nothing is lost to errors.

The score said "55%". The matrix says "fix returns; leave shipping alone". It also tells you about *cost*: a returns ticket landing in billing means a billing agent reads it and forwards it, a slow but harmless mistake. If one kind of mistake is much worse than another for the business (say, an urgent safety complaint landing in `other`), the matrix is where you'll see it, and it may deserve its own check in the eval.
