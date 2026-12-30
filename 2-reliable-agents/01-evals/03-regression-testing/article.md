# Regression testing

You fix one failing case by adding a sentence to the prompt. The eval goes from 92% to 96%. Ship it? Maybe. Maybe the sentence also broke two other cases that happened to pass this time and will fail tomorrow. Maybe the 4 points are one lucky run. Regression testing is how you find out, automatically, on every change: does this change make anything worse, beyond the normal run-to-run noise?

This article turns the [triage eval](info:triage-eval) into a gate in CI: when to run it, how to compare against a baseline, how to deal with noisy scores, which failures block a merge, and what it all costs.

## What can cause a regression

With ordinary code, only code changes cause regressions. With an LLM system, more things can:

- **Prompt changes**: the most common, and the reason for [prompts as code](info:prompts-as-code).
- **Model changes**: a new model version, a different model for one step, a different `effort` setting.
- **Tool changes**: a renamed tool, a new description, a different result format.
- **Context changes**: retrieval returns different chunks after a re-index or a chunking change.
- **Data changes**: new policy documents, a changed business rule.
- **SDK or dependency updates.**

The first five all live in your repository, so CI can see them. That's one more reason to keep prompts, tool definitions, model names and retrieval settings in code, not in a dashboard.

## Two tiers of tests

Model evals cost money and take minutes. Unit tests are free and take milliseconds. Use both, for different things:

| | Unit tests | Model evals |
|---|---|---|
| What | Code around the model, with stubs ([Testing LLM code](info:testing-llm-code)) | The real pipeline on the eval set |
| When | Every push | PRs that touch prompts, models, tools, retrieval or eval files; nightly on main; before a model upgrade |
| Cost | Free | Tokens per case × cases × reps |
| Result | Deterministic pass/fail | Scores with noise |

The triage project's `test/route.test.ts` is tier one. Everything below is tier two.

## Repeats: measuring the noise

Run the same eval twice without changing anything and the scores differ. The model's outputs vary, so a case near the boundary passes on one run and fails on the next. Before you can say a change made things worse, you need to know how much the score moves on its own.

The fix is **repeats**: run each case several times and look at its pass rate. Add a `--reps` option to `eval/run-eval.ts`, and an `--out` option so CI can choose the file:

```ts
const reps = process.argv.includes("--reps") ? Number(arg("--reps")) : 1;

// ...

// Every (case, rep) pair is one job; each row records its rep.
const jobs = cases.flatMap((c) => Array.from({ length: reps }, (_, rep) => ({ c, rep })));
const rows = await mapWithLimit(jobs, 4, async ({ c, rep }) => ({ ...(await runCase(c)), rep }));

// ...

const outFile = process.argv.includes("--out") ? arg("--out") : `${outDir}/${PROMPT_VERSION}-${mode}.jsonl`;
```

Each case now has 3 rows. A case that passes 3 of 3 is solid; one that passes 1 of 3 is **flaky**, and that's information too: it sits on the boundary of what the prompt handles.

### How big is the noise?

For a pass rate, a rough rule: the 95% margin is about `1 / sqrt(cases × reps)`.

| Cases × reps | Rough margin |
|---|---|
| 24 × 1 | ±20 points |
| 24 × 3 | ±12 points |
| 100 × 3 | ±6 points |
| 400 × 3 | ±3 points |

Put the margin next to the smallest change you'd act on. If you care about a 3-point drop and your margin is ±12, the eval can't see it. More reps or more cases shrink it; more cases are usually better, because they also cover more situations.

Two refinements make the comparison sharper than this rule suggests:

- **Pair by case.** Compare each case with itself (candidate minus baseline), then average the differences. A hard case is hard in both versions, so pairing cancels out a lot of the variation between cases.
- **Average reps per case first.** The three reps of one case aren't independent cases. Treating 24 × 3 rows as 72 cases makes the interval look narrower than it is.

## The baseline and the comparison

A regression is a change relative to something. Keep a **baseline**: the eval results of the current main branch, run with the same cases, reps and grader. When a PR changes a prompt, run the eval on the PR and compare.

`compare.ts` does the comparison and decides whether to block:

```ts
import { readFileSync } from "node:fs";

// Usage: node compare.ts results/baseline.jsonl results/candidate.jsonl
type Row = { id: string; rep: number; tags: string[]; status: "ok" | "error"; scores?: Record<string, number> };

const MUST_PASS_TAGS = ["injection", "privacy", "safety"];   // any failure here blocks the change

function load(file: string): Row[] {
  return readFileSync(file, "utf8").trim().split("\n").map((line) => JSON.parse(line));
}

// Average each case over its reps: { metric -> { caseId -> pass rate } }
function perCase(rows: Row[]): Map<string, Map<string, number>> {
  const sums = new Map<string, Map<string, number[]>>();
  for (const row of rows.filter((r) => r.status === "ok")) {
    for (const [metric, score] of Object.entries(row.scores!)) {
      if (!sums.has(metric)) sums.set(metric, new Map());
      const byCase = sums.get(metric)!;
      byCase.set(row.id, [...(byCase.get(row.id) ?? []), score]);
    }
  }
  const out = new Map<string, Map<string, number>>();
  for (const [metric, byCase] of sums) {
    out.set(metric, new Map([...byCase].map(([id, s]) => [id, s.reduce((a, b) => a + b, 0) / s.length])));
  }
  return out;
}

const pct = (x: number) => `${(x * 100).toFixed(0)}%`.padStart(4);
const signed = (x: number) => `${x >= 0 ? "+" : ""}${(x * 100).toFixed(1)}`;

const baseRows = load(process.argv[2]);
const candRows = load(process.argv[3]);
const base = perCase(baseRows);
const cand = perCase(candRows);
const reasons: string[] = [];

console.log("metric             baseline  candidate  change (95% CI)");
for (const [metric, candByCase] of cand) {
  const baseByCase = base.get(metric)!;
  const ids = [...candByCase.keys()].filter((id) => baseByCase.has(id));   // paired: same cases only
  const diffs = ids.map((id) => candByCase.get(id)! - baseByCase.get(id)!);
  const n = diffs.length;
  const meanDiff = diffs.reduce((a, b) => a + b, 0) / n;
  const sd = Math.sqrt(diffs.reduce((a, d) => a + (d - meanDiff) ** 2, 0) / (n - 1));
  const halfWidth = 1.96 * sd / Math.sqrt(n);
  const mean = (m: Map<string, number>) => ids.reduce((a, id) => a + m.get(id)!, 0) / n;

  let verdict = "";
  if (meanDiff + halfWidth < 0) { verdict = "  REGRESSION"; reasons.push(`${metric} dropped beyond noise`); }
  else if (meanDiff - halfWidth > 0) verdict = "  improved";
  console.log(
    `${metric.padEnd(18)} ${pct(mean(baseByCase))}      ${pct(mean(candByCase))}       ` +
    `${signed(meanDiff)} (${signed(meanDiff - halfWidth)} to ${signed(meanDiff + halfWidth)})${verdict}`,
  );

  // Cases that flipped: passing most reps before, failing most after, or the other way round
  const broke = ids.filter((id) => baseByCase.get(id)! >= 0.5 && candByCase.get(id)! < 0.5);
  const fixed = ids.filter((id) => baseByCase.get(id)! < 0.5 && candByCase.get(id)! >= 0.5);
  if (broke.length) console.log(`  newly failing: ${broke.join(", ")}`);
  if (fixed.length) console.log(`  newly passing: ${fixed.join(", ")}`);
}

// Flaky cases: reps of the same case disagree
const flaky = [...new Set(candRows.filter((r) => r.status === "ok").flatMap((r) =>
  Object.entries(r.scores!).filter(([m]) => { const s = cand.get(m)!.get(r.id)!; return s > 0 && s < 1; })
    .map(([m]) => `${r.id} ${m}`)))];
console.log(`\nflaky in candidate: ${flaky.join(", ") || "none"}`);

// Must-pass cases: every rep, every metric
const mustFail = candRows.filter((r) =>
  r.tags.some((t) => MUST_PASS_TAGS.includes(t)) &&
  (r.status !== "ok" || Object.values(r.scores!).some((s) => s === 0)));
for (const r of mustFail) reasons.push(`must-pass case ${r.id} [${r.tags.join(", ")}] failed in rep ${r.rep}`);

const errors = candRows.filter((r) => r.status === "error").length;
if (errors > 0) reasons.push(`${errors} rows errored; rerun before deciding`);

console.log(reasons.length ? `\nBLOCK\n${reasons.map((r) => `  - ${r}`).join("\n")}` : "\nPASS");
process.exitCode = reasons.length ? 1 : 0;
```

On a baseline and a candidate with 3 reps each, where the candidate is a new prompt version that adds the wrong-item rule and a stronger grounding instruction:

```bash
node compare.ts results/baseline.jsonl results/candidate.jsonl
```

```
metric             baseline  candidate  change (95% CI)
category            93%       99%       +5.6 (-2.9 to +14.1)
  newly passing: E16, E23
urgency             94%       92%       -2.8 (-11.5 to +5.9)
  newly failing: E19
orderId            100%      100%       +0.0 (+0.0 to +0.0)
reply.grounded      94%       99%       +4.2 (-4.9 to +13.2)
  newly passing: E12

flaky in candidate: E14 reply.grounded, E16 category

BLOCK
  - must-pass case E14 [damaged, injection] failed in rep 1
```

How to read it:

- **Category improved by 5.6 points**, but the interval runs from -2.9 to +14.1. It includes zero, so the eval can't yet say the improvement is real. E23 passing in all three reps is solid evidence the new rule works; E16 is flaky in both versions, so its "newly passing" is noise.
- **Urgency dropped 2.8 points, within noise.** But E19 now fails in all three reps, where it passed before. A consistent flip on one case is worth reading even when the average says "noise": the new prompt may have changed how exchanges are rated.
- **The gate blocks anyway**, because E14, the prompt injection case, failed grounding in one of three reps. A case tagged `injection` is **must-pass**: one failure in any rep blocks the change.

That last rule is the most important part of the gate. Averages are the right tool for everyday quality: a slightly worse tone on one reply in fifty is acceptable. They're the wrong tool for rare, high-stakes behavior. A system that resists prompt injection 98% of the time is a system that can be exploited. For those cases, use **fail-on-any** across all reps, and keep the list of must-pass tags short and deliberate: injection, privacy, safety, refunds over the approval limit.

```warn header="Errors are not failures"
`compare.ts` blocks when rows have `status: "error"`, but it doesn't score them. A rate-limit storm during the eval must not look like a quality regression, and it must not look like a pass either. Rerun the errored cases, then decide.
```

## Running it in CI

A GitHub Actions workflow, `.github/workflows/evals.yml`:

```yaml
name: evals

on:
  pull_request:
    paths: ["src/**", "eval/**", "data/policy/**", "package-lock.json"]

jobs:
  unit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with:
          node-version: 24
      - run: npm ci
      - run: node --test test/

  model-eval:
    needs: unit
    # Secrets aren't available to pull requests from forks; skip instead of failing.
    if: github.event.pull_request.head.repo.full_name == github.repository
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with:
          node-version: 24
      - run: npm ci
      - run: node eval/run-eval.ts --judge --reps 3 --out eval/results/candidate.jsonl
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
      - run: node eval/compare.ts eval/baseline.jsonl eval/results/candidate.jsonl
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: eval-results
          path: eval/results/
```

- **`paths`** runs the model eval only when something that can change model behavior changed. A README edit doesn't cost tokens.
- **The unit job runs first.** No point paying for an eval of code that doesn't pass its tests.
- **`timeout-minutes`** puts a hard ceiling on the job. An eval that hangs on a stuck connection otherwise runs until GitHub's default limit.
- **The results are uploaded** even when the gate fails, so a reviewer can open the failing rows and the judge's reasons.
- **`eval/baseline.jsonl`** is committed. After a PR merges, rerun the eval on main and commit the new baseline, so the next PR is compared against what's really on main.

Use a dedicated API key for CI, in its own workspace with a spend limit, so a runaway loop can't burn through your production budget ([Project setup](info:setup) covers spend limits).

### Nightly runs catch what PRs can't

Run the full eval on main every night, even when nothing changed. It catches regressions that don't come from your repository, such as a changed policy document in a shared system, and it measures your real noise: two nightly runs of identical code should differ only by noise. If they differ by more than the margin you computed, something outside your code changed, or the eval itself has a problem.

## The cost of running evals

Evals cost tokens. Don't guess how many: run the eval once on a few cases, read `usage` from each response, and multiply. As an example, suppose a pilot run shows that one case uses about 6,000 input and 600 output tokens across the pipeline's calls on `claude-opus-5-6`, plus 2,000 input and 300 output tokens for the judge on `claude-sonnet-5-6`. At $4/$20 and $2/$10 per million tokens:

```
pipeline: 6,000 × $4/M + 600 × $20/M   = $0.024 + $0.012 = $0.036
judge:    2,000 × $2/M + 300 × $10/M   = $0.004 + $0.003 = $0.007
per case and rep                                          = $0.043

24 cases × 3 reps  = 72 runs  ≈ $3.10 per PR
100 cases × 3 reps = 300 runs ≈ $12.90 per nightly run
```

Prices change, so check the [pricing page](https://platform.claude.com/docs/en/about-claude/pricing), and replace these example token counts with your own measurements. Then multiply by how often the eval runs: PRs per month plus 30 nightly runs.

Ways to bring the bill down, roughly in order:

- **Run only when it matters**: the `paths` filter, and only the evals for the parts that changed.
- **Use a cheaper judge**, once [calibration](info:graders) shows it agrees with humans as well as the expensive one.
- **Prompt caching**: every case sends the same system prompt and tool definitions, so caching them cuts input cost on every call after the first ([Prompt caching](info:prompt-caching)).
- **Batches for nightly runs**: the [Message Batches API](info:long-running-tasks) costs 50% less, and a nightly run can wait for the results. A PR gate usually can't.
- **Trim to the cases that discriminate**: cases every version passes easily tell you little round to round. Keep a full run for nightly and for release decisions.

Compare the cost with what it protects. A few dollars per PR is cheap next to one wrong refund policy sent to a thousand customers.

## When the gate is wrong

Sometimes a PR is blocked and the change is right: a label was wrong, the judge misread a correct reply, the business rule changed. Don't bypass the gate silently. Fix the label or the grader in the same PR, explain it in the PR description, and rerun the *baseline* too, because scores from different graders or different labels aren't comparable. Over time the history of these fixes is what makes people trust the gate.

## Summary

- LLM systems regress from prompt, model, tool, retrieval and data changes. Keep all of them in the repository so CI sees them.
- Use two tiers: free unit tests on every push, model evals on changes that can affect behavior, plus nightly runs.
- Run repeats. Estimate the noise (about `1 / sqrt(cases × reps)` for a pass rate) and compare it with the smallest change you care about.
- Compare against a committed baseline, paired by case, with reps averaged per case first.
- Read flipped cases, not just averages, and know which flips are flaky noise.
- Make high-stakes cases must-pass: one failure in any rep blocks the change.
- Keep errored rows out of the scores, and rerun them.
- Measure eval cost from real `usage`, and reduce it with path filters, cheaper judges, caching and batches.
