# Workflow patterns

Once you've decided a task should be a workflow ([Workflows vs agents](info:workflows-vs-agents)), you still have to decide its shape. Five shapes come up again and again. Each one solves a specific problem and has a specific cost, and most real systems combine two or three of them.

All examples use one small helper, so the patterns stay visible:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

// One model call, text in, text out. Every pattern below is built from this.
export async function ask(prompt: string, opts: { model?: string; system?: string } = {}): Promise<string> {
  const response = await client.messages.create({
    model: opts.model ?? "claude-opus-5-6",
    max_tokens: 4000,
    system: opts.system,
    messages: [{ role: "user", content: prompt }],
  });
  if (response.stop_reason !== "end_turn") throw new Error(`stopped: ${response.stop_reason}`);
  return response.content.filter((b) => b.type === "text").map((b) => b.text).join("").trim();
}
```

## Prompt chaining

**What:** split a task into fixed steps, each a model call that takes the previous step's output as input. Between steps, code can check the intermediate result (a "gate") and stop early.

**Why:** each call has one clear job, so each is easier to get right and to evaluate. You trade latency (calls run one after another) for accuracy and control.

Larkspur example: draft a reply, check it with code, then have a second call check it against the policy.

```ts
import { ask } from "./ask.ts";

declare const email: string;
declare const policyText: string;

// 1. Draft a reply.
const draft = await ask(`Draft a short reply to this customer email, using only this policy.

<policy>${policyText}</policy>
<email>${email}</email>`);

// Gate (code): the draft must not promise a refund date.
if (/\b(today|tomorrow|within \d+ (hours|days))\b/i.test(draft)) {
  throw new Error("Draft promises a timeline; send to a person");
}

// 2. Check the draft against the policy, with the draft as input.
const check = await ask(`Does this reply contradict the policy? Answer OK, or list each contradiction.

<policy>${policyText}</policy>
<reply>${draft}</reply>`);

console.log(check === "OK" ? draft : `Needs review:\n${check}`);
```

The gate is plain code: a regular expression is cheaper, faster and more reliable than asking a model whether the draft promises a timeline. Use a model step only for what code can't check.

**Use it when** the task splits cleanly into steps whose order never changes. The triage pipeline in [Project 1](info:triage-build) is a chain.

## Routing

**What:** classify the input first, then send it to a handler built for that kind of input: its own prompt, its own tools, sometimes its own model.

**Why:** one prompt that handles shipping, returns and billing does each of them worse than three focused ones, and improving one category risks breaking another. Routing separates the concerns. It also saves money: easy categories can go to a cheaper model, or to no model at all.

```ts
import { ask } from "./ask.ts";

type Category = "shipping" | "returns" | "billing" | "other";
const categories: Category[] = ["shipping", "returns", "billing", "other"];

async function classify(email: string): Promise<Category> {
  const answer = await ask(
    `Classify this email as one of: ${categories.join(", ")}. Reply with the category only.\n\n<email>${email}</email>`,
    { model: "claude-haiku-5-5" },   // a narrow, high-volume task: the cheap model is enough
  );
  return categories.find((c) => c === answer.toLowerCase()) ?? "other";
}

const handlers: Record<Category, (email: string) => Promise<string>> = {
  shipping: (email) => ask(email, { system: "You answer shipping questions for Larkspur Home. ..." }),
  returns: (email) => ask(email, { system: "You explain Larkspur's return policy. ..." }),
  billing: async () => "Routed to the billing team's queue.",   // no model needed
  other: async () => "Routed to the general queue.",
};

export async function handle(email: string): Promise<string> {
  return handlers[await classify(email)](email);
}
```

The classifier runs on `claude-haiku-5-5`: classification into four labels is narrow, runs on every email, and is easy to check with an eval, which is exactly the case for a small model ([Cost](info:cost)). Two of the handlers don't call a model at all. The fallback to `other` covers a reply outside the list.

**Use it when** inputs fall into distinct categories that are better handled separately, and you can classify them accurately. Measure the router on its own eval: a misrouted email gets a confident answer from the wrong handler.

## Parallelization

**What:** run several model calls at the same time and combine the results in code. Two variants:

- **Sectioning:** split a task into independent parts and run them concurrently.
- **Voting:** run the same task several times and combine the answers, for more confidence.

```ts
import { ask } from "./ask.ts";

declare const email: string;
declare const draft: string;

// Sectioning: independent checks on the same draft, run at the same time.
const [tone, facts, privacy] = await Promise.all([
  ask(`Is this reply polite and free of blame? Answer YES or NO and one reason.\n\n<reply>${draft}</reply>`),
  ask(`Does this reply state any amount or date not found in the email? Answer YES or NO.\n\n<email>${email}</email>\n<reply>${draft}</reply>`),
  ask(`Does this reply contain anyone's personal data other than the customer's? Answer YES or NO.\n\n<reply>${draft}</reply>`),
]);

// Voting: ask the same question several times and take the majority.
const votes = await Promise.all([1, 2, 3].map(() =>
  ask(`Does this email threaten legal action? Answer YES or NO.\n\n<email>${email}</email>`)));
const legalThreat = votes.filter((v) => v.startsWith("YES")).length >= 2;

console.log({ tone, facts, privacy, legalThreat });
```

The three checks don't depend on each other, so they run concurrently and the total time is the slowest check, not the sum ([Latency](info:latency)). Each check is also easier for the model than one prompt asking for all three, and each can be evaluated alone.

Voting multiplies cost by the number of votes. Use it for decisions where a mistake is expensive and the answer is a short label: flagging a legal threat for escalation is worth three cheap calls. For most tasks, a better prompt or a better model beats voting.

**Use it when** the subtasks are independent, or when a high-stakes yes/no decision justifies paying several times.

## Orchestrator-workers

**What:** one model call (the orchestrator) looks at the input and decides how to split the work; worker calls handle the pieces; the orchestrator, or code, combines the results.

**Why:** unlike sectioning, the pieces aren't known in advance. The orchestrator decides them from the data.

Larkspur example: summarize problems across thousands of product reviews. The orchestrator picks the themes to look for; one worker per product reads that product's reviews; a final call writes the report.

```ts
import { ask } from "./ask.ts";

declare const reviewsByProduct: Map<string, string[]>;   // SKU -> review texts

// Orchestrator: decide what to look for, based on the data.
const themes = await ask(`Here are product names and review counts. List up to five problem themes worth checking in every review, one per line.

${[...reviewsByProduct].map(([sku, r]) => `${sku}: ${r.length} reviews`).join("\n")}`);

// Workers: one call per product, in parallel, each with a small context.
const findings = await Promise.all([...reviewsByProduct].map(async ([sku, reviews]) => {
  const summary = await ask(
    `For product ${sku}, report which of these themes appear in the reviews, with counts.\n\nThemes:\n${themes}\n\n<reviews>\n${reviews.join("\n---\n")}\n</reviews>`,
    { model: "claude-sonnet-5-6" },
  );
  return `## ${sku}\n${summary}`;
}));

// Orchestrator again: combine.
const report = await ask(`Write a one-page summary of product problems for the merchandising team.\n\n${findings.join("\n\n")}`);
console.log(report);
```

The workers do the bulk reading, so they run on `claude-sonnet-5-6`, which costs half as much as Opus; the orchestrator keeps the strong model for the planning and the final summary. Test that split on your eval like any other model choice. Each worker sees only one product's reviews, so no call needs a huge context, and the workers run in parallel.

**Use it when** the work splits into many similar pieces that you can't list in advance. If the pieces are known, use sectioning; if each step depends on the last one's result, this pattern doesn't fit.

This is the pattern closest to an agent. The difference is that here code runs the plan; in [Multi-agent systems](info:multi-agent) a model does.

## Evaluator-optimizer

**What:** one call produces a draft; another evaluates it against clear criteria; if it fails, the first call revises with the feedback. Repeat up to a limit.

**Why:** some outputs get measurably better with a round of feedback, the way a person's draft improves after review. It works when the criteria are clear enough to check and the model can act on specific feedback.

```ts
import { ask } from "./ask.ts";

declare const email: string;

let draft = await ask(`Draft a reply to this customer email.\n\n<email>${email}</email>`);

for (let round = 1; round <= 2; round++) {
  const review = await ask(`Review this reply against the checklist. Answer PASS, or list what to fix.
- Answers every question in the email
- States the next step and who takes it
- Under 120 words, no jargon

<email>${email}</email>
<reply>${draft}</reply>`);
  if (review.startsWith("PASS")) break;
  draft = await ask(`Revise the reply to fix these points. Return only the new reply.

<points>${review}</points>
<reply>${draft}</reply>`);
}
console.log(draft);
```

The loop has a hard limit of two revisions. Without one, a strict evaluator and a stubborn writer can loop forever, at full price each round. Each round costs two calls, so this pattern is for outputs that matter: customer-facing emails, not internal labels.

**Use it when** you can write down what "good" means as a checklist, and your eval shows the revised outputs actually score higher. If the first draft passes nearly always, the evaluator is a cost with no benefit; if it never passes, the criteria or the writer's prompt need work, not more rounds.

```warn header="The evaluator needs its own eval"
An evaluator that says PASS to everything is worthless, and one that never says PASS burns money. Before trusting it, run it on drafts you've labeled good and bad yourself, and check that it agrees with you ([Graders](info:graders)).
```

## Combining patterns

Real workflows mix these shapes. The Larkspur support pipeline might **route** each email by category; for returns, **chain** extraction, order lookup and drafting; **parallelize** the tone, facts and privacy checks on the draft; and run an **evaluator-optimizer** round on drafts that fail. Each piece stays simple enough to test on its own.

When the combination gets complicated enough that the control flow itself needs judgment, that's the signal to consider an agent. Not before.

```smart header="Frameworks"
Many libraries offer these patterns as building blocks (chains, routers, graphs). They can save typing, but they also hide the prompts and calls, which makes debugging and cost tracking harder. Each pattern here is a few lines of plain TypeScript. Write them directly first; adopt a framework when you know exactly what it does for you.
```

## Summary

- **Prompt chaining:** fixed steps, each a model call, with code gates between them. Trades latency for accuracy.
- **Routing:** classify first, then send to a focused handler. Saves money and keeps prompts independent; the router needs its own eval.
- **Parallelization:** independent calls at the same time (sectioning), or the same call several times (voting) for high-stakes labels.
- **Orchestrator-workers:** a model decides how to split work it can't predict, workers handle the pieces, results are combined.
- **Evaluator-optimizer:** draft, check against a checklist, revise, with a hard round limit.
- Use code wherever code can do the job, and reach for an agent only when the control flow itself needs judgment.
