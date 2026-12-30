```ts
// Pulls a dollar amount out of text like "$1,250.50", "189.00", "USD 189" or "189 dollars".
export function parseAmount(text: string): number | null {
  const match = text.replace(/,/g, "").match(/-?\d+(?:\.\d+)?/);
  return match ? Number(match[0]) : null;
}

// Pass when both sides hold the same amount, to the cent.
export function gradeAmount(expected: string, got: string): number {
  const a = parseAmount(expected);
  const b = parseAmount(got);
  if (a === null || b === null) return 0;
  return Math.abs(a - b) < 0.005 ? 1 : 0;
}

const checks: [string, string][] = [
  ["189", "$189"],
  ["189", "189.00"],
  ["189", "USD 189"],
  ["1250.5", "$1,250.50"],
  ["189", "$198"],
  ["189", "a refund of 189 dollars"],
  ["189", "no refund"],
];
for (const [want, got] of checks) console.log(`${JSON.stringify(got).padEnd(26)} ${gradeAmount(want, got)}`);
```

```bash
node money-grader.ts
```

```
"$189"                     1
"189.00"                   1
"USD 189"                  1
"$1,250.50"                1
"$198"                     0
"a refund of 189 dollars"  1
"no refund"                0
```

Comparing numbers with a small tolerance (`< 0.005`) instead of `===` avoids floating-point surprises such as `0.1 + 0.2 !== 0.3`.

Where it breaks: `parseAmount` takes the *first* number in the text. "Refund for A-10234: $189" parses as 10234, and "Your $596 order qualifies for a $189 refund" parses as 596. Both are correct answers, and both fail.

That's the limit of grading free text with code. The better fix is upstream: have the agent report the amount in a structured field (`{ "refundAmount": 189 }`) so the grader compares numbers directly. When a grader needs cleverer and cleverer parsing, the output format is usually the thing to change.
