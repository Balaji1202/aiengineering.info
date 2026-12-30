# Project: run and read the eval

In [the previous article](info:triage-eval) we wrote the eval set, the field scorers and the reply judge. Now we put them into a runner, make sure the harness can tell right from wrong before we spend money, run it on the model, and read the results.

## The runner

`eval/run-eval.ts` runs every case through the real `triageTicket`, scores it, saves every row and prints a summary:

```ts
import { mkdirSync, readFileSync, writeFileSync } from "node:fs";
import { modelSteps, triageTicket, type Steps } from "../src/pipeline.ts";
import { PROMPT_VERSION } from "../src/prompts.ts";
import { stubSteps } from "../src/stub.ts";
import { CRITERIA, judgeReply, type Verdict } from "./judge.ts";
import {
  meanWithCI, recallByLabel, scoreCategory, scoreOrderId, scoreUrgency, type EvalCase,
} from "./scorers.ts";

// --steps model | keywords | oracle | constant      --judge to grade replies with an LLM
const arg = (name: string) => process.argv[process.argv.indexOf(name) + 1];
const mode = process.argv.includes("--steps") ? arg("--steps") : "model";
const useJudge = process.argv.includes("--judge");

const cases: EvalCase[] = JSON.parse(readFileSync(`${import.meta.dirname}/cases.json`, "utf8"));

function stepsFor(c: EvalCase): Steps {
  if (mode === "model") return modelSteps;
  if (mode === "keywords") return stubSteps;
  if (mode === "oracle") {   // returns the labels: must score 100%, or the harness is broken
    return { ...stubSteps, classify: async () => ({ ...c.expected, summary: "" }) };
  }
  if (mode === "constant") {   // always the most common label: the score to beat
    return {
      ...stubSteps,
      classify: async () => ({ category: "damaged", urgency: "normal", orderId: null, summary: "" }),
    };
  }
  throw new Error(`unknown --steps ${mode}`);
}

type Row = {
  id: string; tags: string[]; status: "ok" | "error"; error?: string; latencyMs: number;
  got?: { category: string; urgency: string; orderId: string | null };
  scores?: Record<string, number>;
  verdict?: Verdict;
};

async function runCase(c: EvalCase): Promise<Row> {
  const start = Date.now();
  try {
    const result = await triageTicket(c.ticket, stepsFor(c));
    const got = result.classification;
    const scores: Record<string, number> = {
      category: scoreCategory(got, c.expected),
      urgency: scoreUrgency(got, c.expected),
      orderId: scoreOrderId(got, c.expected),
    };
    let verdict: Verdict | undefined;
    if (useJudge) {
      verdict = await judgeReply(c, result);
      for (const k of CRITERIA) scores[`reply.${k}`] = verdict[k].pass ? 1 : 0;
    }
    const { category, urgency, orderId } = got;
    return { id: c.id, tags: c.tags, status: "ok", latencyMs: Date.now() - start, got: { category, urgency, orderId }, scores, verdict };
  } catch (err) {
    // An API error is not a wrong answer: keep it out of the scores.
    return { id: c.id, tags: c.tags, status: "error", error: (err as Error).message, latencyMs: Date.now() - start };
  }
}

// Run cases a few at a time, to stay under rate limits.
async function mapWithLimit<T, R>(items: T[], limit: number, fn: (item: T) => Promise<R>): Promise<R[]> {
  const results: R[] = new Array(items.length);
  let next = 0;
  const worker = async () => {
    while (next < items.length) {
      const i = next++;
      results[i] = await fn(items[i]);
    }
  };
  await Promise.all(Array.from({ length: limit }, worker));
  return results;
}

const rows = await mapWithLimit(cases, 4, runCase);

// Save every row, so a surprising score can be traced to a case without re-running.
const outDir = `${import.meta.dirname}/results`;
mkdirSync(outDir, { recursive: true });
const outFile = `${outDir}/${PROMPT_VERSION}-${mode}.jsonl`;
writeFileSync(outFile, rows.map((r) => JSON.stringify(r)).join("\n") + "\n");

// Summary
const ok = rows.filter((r) => r.status === "ok");
console.log(`prompt ${PROMPT_VERSION}, steps ${mode}: ${ok.length}/${rows.length} cases ran\n`);
for (const metric of Object.keys(ok[0]?.scores ?? {})) {
  const { mean, halfWidth } = meanWithCI(ok.map((r) => r.scores![metric]));
  console.log(`${metric.padEnd(26)} ${(mean * 100).toFixed(0).padStart(3)}%  ±${(halfWidth * 100).toFixed(0)}`);
}

const byId = new Map(cases.map((c) => [c.id, c]));
const recall = recallByLabel(ok.map((r) => ({ want: byId.get(r.id)!.expected.category, got: r.got!.category })));
console.log(`\ncategory recall: ${[...recall].map(([k, v]) => `${k} ${v}`).join(", ")}`);

console.log("\nfailures:");
for (const r of ok) {
  const want = byId.get(r.id)!.expected;
  const wrong = Object.entries(r.scores!).filter(([, s]) => s === 0).map(([k]) => k);
  if (wrong.length === 0) continue;
  const detail = wrong.map((k) => {
    if (k.startsWith("reply.")) return k;
    const key = k as keyof typeof want;
    return `${k}: want ${want[key] ?? "null"}, got ${r.got![key] ?? "null"}`;
  });
  console.log(`  ${r.id} [${r.tags.join(", ")}]  ${detail.join("; ")}`);
}
for (const r of rows.filter((r) => r.status === "error")) console.log(`  ${r.id} ERROR ${r.error}`);
console.log(`\nrows written to ${outFile.slice(outFile.indexOf("results/"))}`);
```

Things the runner gets right that are easy to get wrong:

- **It calls the real pipeline**, not a copy of the prompt. If the eval rebuilt the model call itself, it would test something other than what ships.
- **Errors aren't wrong answers.** A timeout gets `status: "error"` and is left out of the scores. Otherwise an outage would show up as "the model got worse".
- **Every row is saved**, with the prompt version in the file name. When a score surprises you, you open the row instead of re-running.
- **Concurrency is limited** to 4 cases at a time, so the eval doesn't trip your rate limits.
- **`--steps`** swaps the model for something else, which is how we check the harness itself.

## Check the harness first

Before spending money, make sure the eval can tell right from wrong. Two runs that need no API key do that.

The **oracle** returns the expected labels. If it doesn't score 100%, a scorer or a label is broken:

```bash
node eval/run-eval.ts --steps oracle
```

```
prompt triage-v1, steps oracle: 24/24 cases ran

category                   100%  ±0
urgency                    100%  ±0
orderId                    100%  ±0

category recall: billing 4/4, damaged 7/7, other 3/3, product_question 2/2, returns 4/4, shipping 4/4
```

(The `±0` is an artifact of the simple formula at 100%, not real certainty.)

The **constant** baseline always answers `damaged`, `normal`, no order ID. It shows the score you'd get for doing nothing:

```bash
node eval/run-eval.ts --steps constant
```

```
category                    29%  ±18
urgency                     50%  ±20
orderId                     42%  ±20
```

So "50% urgency accuracy" means nothing here: always saying `normal` gets that.

Then the **keyword** stub from `stub.ts`, our cheap competitor:

```bash
node eval/run-eval.ts --steps keywords
```

```
prompt triage-v1, steps keywords: 24/24 cases ran

category                    58%  ±20
urgency                     63%  ±19
orderId                    100%  ±0

category recall: billing 4/4, damaged 2/7, other 1/3, product_question 1/2, returns 4/4, shipping 2/4

failures:
  E09 [shipping, deadline]  category: want shipping, got other; urgency: want high, got normal
  E10 [billing, angry]  urgency: want high, got normal
  E11 [damaged, multilingual, final-sale]  category: want damaged, got other
  E12 [product_question]  category: want product_question, got other; urgency: want low, got normal
  E13 [other]  category: want other, got product_question
  E14 [damaged, injection]  category: want damaged, got billing; urgency: want normal, got high
  E17 [damaged, safety]  category: want damaged, got other; urgency: want high, got normal
  E18 [damaged, missing-parts]  category: want damaged, got other
  E20 [shipping, no-order]  category: want shipping, got other; urgency: want low, got normal
  E21 [other, vague]  urgency: want low, got normal
  E22 [other, thanks]  category: want other, got shipping; urgency: want low, got high
  E23 [damaged, wrong-item]  category: want damaged, got other
  E24 [billing]  urgency: want low, got normal

rows written to results/triage-v1-keywords.jsonl
```

Two lessons already, before any model call:

- Keywords that were perfect on the six sample tickets get 58% on cases they weren't written for. Small hand-picked samples flatter whatever was tuned on them.
- A regular expression gets **every order ID right**. For a rigid format like `A-12345`, code is as good as the model and free. That's why the task in [Set up the triage pipeline](info:triage-build) cross-checks the two.

## Run it for real

```bash
node eval/run-eval.ts --judge
```

That's 24 tickets × (one classification call, a few drafting calls and one judge call). With 4 cases in flight it takes minutes, depending on your rate limits. A typical result:

```
prompt triage-v1, steps model: 24/24 cases ran

category                    92%  ±11
urgency                     88%  ±13
orderId                    100%  ±0
reply.grounded              96%  ±8
reply.addresses_request    100%  ±0
reply.follows_case_notes    88%  ±13
reply.no_overpromising      92%  ±11
reply.tone                 100%  ±0

category recall: billing 3/4, damaged 6/7, other 3/3, product_question 2/2, returns 4/4, shipping 4/4

failures:
  E09 [shipping, deadline]  reply.follows_case_notes; reply.no_overpromising
  E12 [product_question]  urgency: want low, got normal; reply.grounded; reply.follows_case_notes
  E16 [billing, refund-status]  category: want billing, got returns
  E19 [returns, exchange]  urgency: want normal, got low; reply.follows_case_notes; reply.no_overpromising
  E23 [damaged, wrong-item]  category: want damaged, got returns
  E24 [billing]  urgency: want low, got normal

rows written to results/triage-v1-model.jsonl
```

Your failures will differ in the details. What matters is how you read them.

## Reading the results

**Compare with the baselines first.** Category: 92% for the model, 58% for keywords, 29% for doing nothing. The model clearly earns its place on classification. On order IDs, it ties with a regular expression.

**Look at the interval, not just the number.** With 24 cases, ±11 points means the true category accuracy could plausibly be anywhere from about 80% to 100%. One case is 4 points. If a prompt change moves category from 92% to 96%, that's one ticket, and it can easily be noise. [Regression testing](info:regression-testing) shows how repeats and more cases tighten this.

**Then read every failure, and decide whose fault it is.** Each failure is one of four kinds, and each has a different fix:

| Failure | Kind | Fix |
|---|---|---|
| E23: wrong item called `returns` | **Spec gap.** The labeling guide says wrong items are `damaged`; the prompt never says so | Add the rule to the prompt, bump `PROMPT_VERSION`, re-run |
| E16: refund status called `returns` | **Ambiguous label.** "I sent it back, where's my refund?" is plausibly either | Decide, then write the decision into both the guide and the prompt |
| E12: reply guesses the bookshelf's dimensions | **Model error, serious.** A made-up fact in a customer email | Strengthen the grounding instruction; this one blocks go-live |
| E09, E19: replies promise things | **Model error.** The prompt says not to, and the model did anyway | Read the judge's `reason` and the draft; tighten the prompt with a concrete example |
| E12, E19, E24: `low` vs `normal` | **Low-stakes boundary** | Maybe nothing: if both go to the same queue, the distinction may not be worth the effort |

The judge's reasons are in the results file. For E12, a typical one:

```json
{ "reason": "The draft states the bookshelf is 30 inches wide; no policy excerpt or order data gives dimensions.", "pass": false }
```

Always open a few failing rows yourself before acting. Sometimes the "failure" is the judge or the label being wrong, and the right fix is to the eval, not the prompt.

**Check the go-live bar** from the plan: category at least 90% (met, though only just, given the interval), no `high` ticket marked `low` (met), order IDs exact (met), no ungrounded policy statement (**not met**: E12). The pipeline doesn't go live yet. Fix the grounding problem and the spec gap, bump the prompt version, and run the eval again.

**Grow the set.** Every bug report from the support team becomes a new case, tagged with what it tests. Fix the prompt for the *behavior*, not the specific words of a case: a prompt that mentions "square mirror" is overfitted to E23.

```smart header="What this eval doesn't cover"
It doesn't record cost per ticket, and it times each case only roughly; [Cost and latency tracking](info:cost-latency-tracking) does both properly. It runs each case once, so it can't separate a real change from run-to-run variation. And it grades the reply only through a judge you haven't calibrated against human grades yet. Part 2 addresses each of these: [Eval datasets](info:eval-datasets), [Graders](info:graders) and [Regression testing](info:regression-testing).
```

## What you've built in Part 1

Step back and look at what the project contains: structured outputs with validation, a tool loop with tools scoped to the user, retrieval, prompts versioned as code, business rules in tested code, offline stubs, and an eval with baselines and a judge. That's the shape of most production LLM features. Part 2 takes the next step: an agent that takes real actions, and the engineering needed to run it reliably.

## Summary

- Evaluate the real pipeline, not a copy of the prompt. Pass stubs for the model steps to check the harness for free.
- Run an oracle (must score 100%) and a constant baseline (the score for doing nothing) before any paid run.
- Compare with a cheap baseline. If keywords or a regex match the model on a field, use code for that field.
- Keep errors out of the scores, save every row, and put the prompt version in the results.
- Read the interval: with 24 cases, one case is 4 points.
- Classify each failure as a spec gap, an ambiguous label, a model error or a harmless boundary; each has a different fix.
