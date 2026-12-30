# A first eval

You've changed the prompt of Larkspur's ticket classifier. You try it on three tickets you remember, the answers look right, and you ship it. A week later the returns team asks why damaged-item tickets have started landing in the billing queue.

That's "vibe checking": judging a model-powered feature by trying a few examples by hand. It fails for predictable reasons. You test the examples you thought of, not the ones customers send. You don't re-test the cases that worked last time. And model output varies ([Sampling](info:sampling)), so three good answers don't tell you much about the fourth.

An **eval** replaces the vibe check with a measurement. It has three parts:

1. A **dataset**: inputs, each with the output you expect.
2. A **runner** that sends every input through your feature.
3. A **grader** that scores each output against the expectation.

The result is a number you can compare: prompt A gets 16 of 20 right, prompt B gets 19. Every time you change the prompt, the model or the code, you run the eval again. In this article we build the smallest useful eval, for the ticket classifier, in about 60 lines.

## The dataset

The classifier sorts tickets into four queues: `shipping`, `returns`, `billing` and `other`. Here are 20 tickets, each labeled with the queue it should go to. `dataset.ts`:

```ts
export type Category = "shipping" | "returns" | "billing" | "other";
export type Example = { id: string; ticket: string; expected: Category };

export const examples: Example[] = [
  { id: "T-5512", ticket: "My oak side table (order A-10234) arrived with a cracked leg. Can I get a replacement?", expected: "returns" },
  { id: "T-5513", ticket: "I was charged twice for order A-10871. Please refund the extra charge.", expected: "billing" },
  { id: "T-5514", ticket: "It's been 9 days and my lamp still hasn't shipped. Where is it?", expected: "shipping" },
  { id: "T-5515", ticket: "Do you sell gift cards?", expected: "other" },
  { id: "T-5516", ticket: "The tracking number you sent me doesn't work on the carrier's site.", expected: "shipping" },
  { id: "T-5517", ticket: "I'd like to send back the linen cushions, they're the wrong shade of green.", expected: "returns" },
  { id: "T-5518", ticket: "Why does my invoice show sales tax? I'm in Oregon.", expected: "billing" },
  { id: "T-5519", ticket: "Can I change the delivery address on order A-11002? I'm moving next week.", expected: "shipping" },
  { id: "T-5520", ticket: "I returned a rug two weeks ago and still haven't seen the money on my card.", expected: "returns" },
  { id: "T-5521", ticket: "Your website keeps logging me out when I try to check out.", expected: "other" },
  { id: "T-5522", ticket: "The box was soaked and the bookshelf inside is warped. What now?", expected: "returns" },
  { id: "T-5523", ticket: "My promo code SPRING20 didn't apply and I paid full price.", expected: "billing" },
  { id: "T-5524", ticket: "Do you ship to Canada?", expected: "shipping" },
  { id: "T-5525", ticket: "I love the brass lamp! Do you have a matching wall sconce?", expected: "other" },
  { id: "T-5526", ticket: "Package marked delivered but nothing at my door.", expected: "shipping" },
  { id: "T-5527", ticket: "The dresser I ordered was final sale but it's missing a drawer.", expected: "returns" },
  { id: "T-5528", ticket: "Please update the credit card on file for my account.", expected: "billing" },
  { id: "T-5529", ticket: "Can I cancel order A-11040? I ordered the wrong size by mistake and it hasn't shipped.", expected: "returns" },
  { id: "T-5530", ticket: "I'm a journalist writing about home decor trends. Who can I talk to?", expected: "other" },
  { id: "T-5531", ticket: "Hello?? I wrote three times about my refund for the broken mirror. Nobody answers.", expected: "returns" },
];
```

Writing this file is most of the work, and the most valuable part. A few things to notice:

- **It covers every category**, not just the common one, and includes **hard cases**: T-5520 and T-5531 mention refunds but belong to returns; T-5527 is "final sale" but damaged; T-5529 is a cancellation.
- **Labeling forces decisions.** Is a refund for a returned rug `returns` or `billing`? Is a cancellation `returns` or `shipping`? There's no objectively right answer; there's the answer your support team wants, because it decides which team handles the ticket. Ask them, and write the rule down. The labels *are* your specification.
- **Real tickets are better than invented ones.** These were written for the tutorial. For a real system, start from tickets customers actually sent, with personal data removed ([Eval datasets](info:eval-datasets)).

Twenty examples is small. It's enough to catch big regressions and compare prompts roughly, and small enough to label in half an hour. It grows every time you find a failure in production.

## The feature under test

The classifier uses [structured outputs](info:schemas), so the answer is always one of the four categories. It takes the prompt as a parameter, so the eval can try different prompts. `classify.ts`:

```ts
import Anthropic from "@anthropic-ai/sdk";
import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";
import * as z from "zod";
import type { Category } from "./dataset.ts";

const client = new Anthropic();

const Result = z.object({
  category: z.enum(["shipping", "returns", "billing", "other"]),
});

export const promptV1 = `Classify this support ticket as shipping, returns, billing or other.`;

export const promptV2 = `You route support tickets for Larkspur Home, an online furniture store.
Pick exactly one category:
- shipping: where an order is, delivery problems, tracking, addresses, shipping destinations
- returns: sending items back, damaged or defective items, replacements, cancellations, and refunds for returned items
- billing: charges, invoices, taxes, promo codes, payment methods; money problems not tied to a return
- other: anything else, including questions about products and the website
If a ticket fits two categories, pick the one the customer needs resolved first.`;

export async function classify(prompt: string, ticket: string): Promise<Category> {
  const response = await client.messages.parse({
    model: "claude-opus-5-6",
    max_tokens: 1000,
    system: prompt,
    messages: [{ role: "user", content: `<ticket>\n${ticket}\n</ticket>` }],
    output_config: { format: zodOutputFormat(Result) },
  });
  if (response.stop_reason !== "end_turn" || !response.parsed_output) {
    throw new Error(`No usable output: ${response.stop_reason}`);
  }
  return response.parsed_output.category;
}
```

`promptV1` is the kind of prompt you write first. `promptV2` writes down the labeling decisions from the dataset: refunds for returns go to returns, cancellations go to returns, and so on. Our eval will tell us whether that helps.

## The runner and the grader

The grader for a classifier is the simplest one there is: **exact match**. The answer is right if it equals the label. `run-eval.ts`:

```ts
import type { Category, Example } from "./dataset.ts";

export type Classifier = (ticket: string) => Promise<Category>;
export type CaseResult = { id: string; expected: Category; actual: Category | "error"; pass: boolean };

export async function runEval(examples: Example[], classifier: Classifier): Promise<CaseResult[]> {
  const results: CaseResult[] = [];
  for (const example of examples) {
    let actual: Category | "error";
    try {
      actual = await classifier(example.ticket);
    } catch {
      actual = "error";   // an error is a failed case, not a crashed eval
    }
    results.push({ id: example.id, expected: example.expected, actual, pass: actual === example.expected });
  }
  return results;
}

export function report(name: string, results: CaseResult[]): void {
  const passed = results.filter((r) => r.pass).length;
  const pct = ((100 * passed) / results.length).toFixed(0);
  console.log(`${name}: ${passed}/${results.length} correct (${pct}%)`);
  for (const r of results.filter((r) => !r.pass)) {
    console.log(`  FAIL ${r.id}: expected ${r.expected}, got ${r.actual}`);
  }
}
```

`runEval` takes the classifier as a function. It doesn't know or care that a model is involved, which means you can check the harness itself without an API key. Here's a free baseline, a keyword classifier anyone could write in five minutes, in `baseline.ts`:

```ts
import { examples, type Category } from "./dataset.ts";
import { runEval, report } from "./run-eval.ts";

async function keywordClassifier(ticket: string): Promise<Category> {
  const t = ticket.toLowerCase();
  if (t.includes("refund") || t.includes("charge") || t.includes("card")) return "billing";
  if (t.includes("ship") || t.includes("deliver") || t.includes("tracking")) return "shipping";
  if (t.includes("return") || t.includes("send back") || t.includes("broken")) return "returns";
  return "other";
}

report("keyword baseline", await runEval(examples, keywordClassifier));
```

```
keyword baseline: 11/20 correct (55%)
  FAIL T-5512: expected returns, got other
  FAIL T-5515: expected other, got billing
  FAIL T-5518: expected billing, got other
  FAIL T-5520: expected returns, got billing
  FAIL T-5522: expected returns, got other
  FAIL T-5523: expected billing, got other
  FAIL T-5527: expected returns, got other
  FAIL T-5529: expected returns, got shipping
  FAIL T-5531: expected returns, got billing
```

A baseline is worth having. If your model-powered classifier can't clearly beat 55%, something is wrong; and "gift cards" landing in billing because it contains "card" is a nice reminder of why we use a model at all.

## Comparing two prompts

Now the real run. `eval.ts`:

```ts
import { examples } from "./dataset.ts";
import { classify, promptV1, promptV2 } from "./classify.ts";
import { runEval, report } from "./run-eval.ts";

const v1 = await runEval(examples, (ticket) => classify(promptV1, ticket));
report("prompt v1", v1);

const v2 = await runEval(examples, (ticket) => classify(promptV2, ticket));
report("prompt v2", v2);
```

```bash
node eval.ts
```

Your numbers will differ, but a run looks like this:

```
prompt v1: 16/20 correct (80%)
  FAIL T-5520: expected returns, got billing
  FAIL T-5527: expected returns, got other
  FAIL T-5529: expected returns, got shipping
  FAIL T-5531: expected returns, got billing
prompt v2: 19/20 correct (95%)
  FAIL T-5527: expected returns, got billing
```

## Reading the results

The score is the headline, but **the failures are where you learn something**:

- In this run, prompt v1's failures are all cases where the right answer depends on a rule the prompt never stated: refunds for returned items and cancellations belong to returns. That's not the model being "wrong"; it's the model not knowing your rules. v2 states them.
- When a case still fails, read it before you touch the prompt. Sometimes the model is right and **the label is wrong**. T-5527, a damaged final-sale item, is genuinely ambiguous: is it a return or a complaint? Fix the label, or write the rule into the prompt; don't just fiddle until the number goes up.

Some cautions that matter even for a first eval:

- **One case is 5 points.** With 20 examples, 18 vs 19 is noise. Look for big differences, and grow the dataset before trusting small ones.
- **Run it twice.** The same prompt can score differently on two runs because outputs vary. If a score moves between runs with no change, that's your noise level. [Regression testing](info:regression-testing) deals with this properly.
- **Don't overfit.** If you keep tweaking the prompt until every one of these 20 passes, you've tuned the prompt to these 20 tickets. Keep some examples aside that you don't look at while tuning ([Eval datasets](info:eval-datasets)).
- **Evals cost money.** This one makes 40 API calls per run, which is cheap. Evals for agents with many turns per case are not; plan for it.

## Make it a habit

The eval is only useful if you run it. Add a script to `package.json`:

```json
{
  "scripts": {
    "eval": "node eval.ts"
  }
}
```

and run `npm run eval` before any change to the prompt, the model or the classification code ships. Save the output with the change, so you can compare later. In Part 2 we'll put it in CI with a pass threshold, use other graders for outputs that can't be exact-matched (a drafted reply has no single right answer, see [Graders](info:graders)), and build datasets from real traffic.

```smart header="Exact match goes further than you'd think"
Many LLM features have an exact-match-able core even when their output is rich: a category, an order ID, a yes/no decision, a set of extracted fields, which tool an agent called first. Grade those parts with code. It's fast, free and never disagrees with itself. Save model-based grading for the parts that really need judgment.
```

## Summary

- Trying a few examples by hand doesn't tell you whether a change helped; an eval does.
- An eval is a dataset with expected outputs, a runner, and a grader.
- The dataset is the hard, valuable part: cover every category and the hard cases, and treat labeling decisions as your specification.
- For classifiers, grade with exact match, and count errors as failures rather than crashing.
- Run a baseline, compare prompts on the same dataset, and read every failure: the label may be wrong, or the prompt may be missing a rule.
- With 20 examples, only large differences mean anything; run twice to see the noise, and don't tune until every example passes.
- Make running the eval part of every prompt, model or code change.
