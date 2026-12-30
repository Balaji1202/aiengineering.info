```ts
import { readFileSync } from "node:fs";

// Usage: node noise.ts results/baseline.jsonl results/baseline-rerun.jsonl
// Two runs of the same code: every difference between them is noise.
type Row = { id: string; status: string; scores?: Record<string, number> };

function passRates(file: string): Map<string, Map<string, number>> {
  const rows: Row[] = readFileSync(file, "utf8").trim().split("\n").map((l) => JSON.parse(l));
  const acc = new Map<string, Map<string, number[]>>();
  for (const r of rows.filter((r) => r.status === "ok")) {
    for (const [metric, s] of Object.entries(r.scores!)) {
      const byCase = acc.get(metric) ?? new Map<string, number[]>();
      byCase.set(r.id, [...(byCase.get(r.id) ?? []), s]);
      acc.set(metric, byCase);
    }
  }
  return new Map([...acc].map(([m, byCase]) =>
    [m, new Map([...byCase].map(([id, s]) => [id, s.reduce((a, b) => a + b, 0) / s.length]))]));
}

const a = passRates(process.argv[2]);
const b = passRates(process.argv[3]);

console.log("metric             run 1   run 2   difference   cases that moved");
for (const [metric, aByCase] of a) {
  const bByCase = b.get(metric)!;
  const ids = [...aByCase.keys()].filter((id) => bByCase.has(id));
  const mean = (m: Map<string, number>) => ids.reduce((s, id) => s + m.get(id)!, 0) / ids.length;
  const moved = ids.filter((id) => aByCase.get(id) !== bByCase.get(id));
  const diff = (mean(bByCase) - mean(aByCase)) * 100;
  console.log(
    `${metric.padEnd(18)} ${(mean(aByCase) * 100).toFixed(1).padStart(5)}%  ${(mean(bByCase) * 100).toFixed(1).padStart(5)}%  ` +
    `${(diff >= 0 ? "+" : "") + diff.toFixed(1)}`.padEnd(13) + `${moved.length}/${ids.length} ${moved.join(" ")}`,
  );
}
```

```bash
node noise.ts results/baseline.jsonl results/baseline-rerun.jsonl
```

```
metric             run 1   run 2   difference   cases that moved
category            93.1%   94.4%  +1.4         1/24 E16
urgency             94.4%   91.7%  -2.8         2/24 E12 E19
orderId            100.0%  100.0%  +0.0         0/24 
reply.grounded      94.4%   95.8%  +1.4         1/24 E09
```

With no code change at all, urgency moved by 2.8 points, and E19 failed one of three reps in the rerun. So the candidate's urgency drop (also 2.8 points) is exactly the size of the noise, and E19 is a case that already wobbles. The candidate's E19 result is still worth a look, because it failed all three reps rather than one, but the drop on its own isn't evidence of a regression.

This is also a check on the eval itself. If two same-code runs differed by 15 points, no gate built on that eval could make a sound decision, and the fix would be more reps, more cases, or a less noisy grader before anything else. Running the nightly eval on unchanged main gives you this measurement for free, every day.
