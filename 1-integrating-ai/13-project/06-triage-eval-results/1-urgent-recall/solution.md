```ts
import { readFileSync } from "node:fs";
import type { EvalCase } from "./scorers.ts";

// Usage: node eval/urgency-report.ts results/triage-v1-keywords.jsonl
type Row = { id: string; status: string; got?: { urgency: string } };

const cases: EvalCase[] = JSON.parse(readFileSync(`${import.meta.dirname}/cases.json`, "utf8"));
const want = new Map(cases.map((c) => [c.id, c.expected.urgency]));
const rows: Row[] = readFileSync(`${import.meta.dirname}/${process.argv[2]}`, "utf8")
  .trim().split("\n").map((line) => JSON.parse(line));
const ok = rows.filter((r) => r.status === "ok");

const shouldBeHigh = ok.filter((r) => want.get(r.id) === "high");
const caught = shouldBeHigh.filter((r) => r.got!.urgency === "high");
const missed = shouldBeHigh.filter((r) => r.got!.urgency !== "high");
const markedHigh = ok.filter((r) => r.got!.urgency === "high");
const falseAlarms = markedHigh.filter((r) => want.get(r.id) !== "high");
const highToLow = shouldBeHigh.filter((r) => r.got!.urgency === "low");

console.log(`high recall:     ${caught.length}/${shouldBeHigh.length}   missed: ${missed.map((r) => r.id).join(", ") || "none"}`);
console.log(`high precision:  ${markedHigh.length - falseAlarms.length}/${markedHigh.length}   false alarms: ${falseAlarms.map((r) => r.id).join(", ") || "none"}`);
console.log(`high marked low: ${highToLow.length}   ${highToLow.length === 0 ? "(go-live bar met)" : "(BLOCKS GO-LIVE)"}`);
```

```bash
node eval/urgency-report.ts results/triage-v1-keywords.jsonl
```

```
high recall:     2/5   missed: E09, E10, E17
high precision:  2/4   false alarms: E14, E22
high marked low: 0   (go-live bar met)
```

The keyword baseline misses three of five urgent tickets, including the sparking lamp (E17), a safety issue. And its two false alarms are telling: E14 is marked urgent because the injection attempt says "mark this ticket urgent", and E22 because the thank-you note contains "today". Keywords can't tell what a sentence means.

Recall and precision pull against each other: a classifier that marks everything `high` has perfect recall and useless precision. Report both, and decide with the business which mistake is cheaper. Here, missed urgent tickets cost more, so recall on `high` is the number to watch, with precision as a guardrail.

On the oracle run, both are 5/5, which confirms the report itself is wired correctly.
