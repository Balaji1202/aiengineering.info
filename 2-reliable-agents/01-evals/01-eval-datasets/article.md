# Eval datasets

An eval is only as good as its cases. A grader can be perfect and a runner flawless, and the score still means nothing if the cases don't look like the work the system really does. In [Project 1](info:triage-eval) we hand-built 24 tickets. That got us started; this article is about building a dataset you can trust to make decisions: where cases come from, how to label them, what to cover, how to split them, and how to handle the personal data they contain.

## Where cases come from

In order of preference:

1. **Production inputs.** Real tickets, real chat messages, real documents. Nothing else has the right mix of typos, half-sentences, forwarded threads and pasted screenshots. Pull a sample from a few weeks of traffic, not one day, so seasonal and weekly patterns show up.
2. **Things that went wrong.** Bug reports, drafts the support team rewrote completely, escalations. These are the most valuable cases you'll ever get: each one is a failure that already happened.
3. **Hand-written cases.** Ask the people who do the work: "what are the five emails that always cause trouble?" Experts remember the hard cases, though they skew toward the memorable rather than the frequent.
4. **Synthetic cases.** Let a model write variations. Useful for filling gaps (only one Spanish ticket? generate five more), but never cold: give the model a handful of real examples and say what makes a case hard. Synthetic data generated from the prompt alone comes out clean, polite and too easy. Read every one before it goes in.

Keep a record of where each case came from. A score on production cases and a score on synthetic cases answer different questions.

```warn header="Don't let a model write the expected answers"
If you label cases by running the model and saving its output as "expected", the eval rewards agreeing with that model, not being right. It's worst when you later compare that model with another: the original wins by construction. Expected answers come from people, or from people checking a model's suggestions one by one.
```

## What a case looks like

A case holds everything needed to run it, everything needed to grade it, and metadata for you. Extending the Project 1 format:

```json
{
  "id": "E23",
  "ticket": {
    "id": "T-9023", "from": "hannah.lee@example.com", "subject": "Wrong mirror",
    "body": "I received a square mirror instead of the round one I ordered (A-10329).",
    "receivedAt": "2026-12-29T10:00:00Z"
  },
  "expected": { "category": "damaged", "urgency": "normal", "orderId": "A-10329" },
  "replyNotes": "Wrong item: offer a free return label and the correct item or a refund.",
  "tags": ["damaged", "wrong-item"],
  "source": "bug-report",
  "labeledBy": ["priya", "marco"],
  "addedAt": "2026-12-29",
  "guideVersion": "3"
}
```

- **`tags`** start with the main grouping (here, the category) and then name what the case tests. They let you read results by group: "all `injection` cases pass, two of five `deadline` cases fail".
- **`source`** is one of `production`, `bug-report`, `hand-written`, `synthetic`.
- **`guideVersion`** ties the label to the labeling guide it followed. When the guide changes, you know which labels to re-check.

Store the set as a JSON or JSONL file in the same repository as the prompts, so a prompt change and the cases that test it are reviewed together.

## Labeling

Labels are the "right answers" your scores are measured against. If the labels are inconsistent, the best possible score is below 100% for reasons that have nothing to do with the model.

### Write a labeling guide

You did this in [the triage plan](info:triage-plan): definitions for every label, plus explicit rules for the edge cases. The test of a guide is whether two people following it produce the same labels.

### Label twice, compare

Have two people label the same cases independently, then compare. For the 24 triage tickets:

```ts
// Two people labeled the same 24 tickets with the labeling guide, without seeing each other's labels.
const ids = Array.from({ length: 24 }, (_, i) => `E${String(i + 1).padStart(2, "0")}`);
const priya = ["damaged", "shipping", "returns", "product_question", "billing", "returns", "damaged", "returns",
  "shipping", "billing", "damaged", "product_question", "other", "damaged", "shipping", "billing",
  "damaged", "damaged", "returns", "shipping", "other", "other", "damaged", "billing"];
const marco = ["damaged", "shipping", "returns", "product_question", "billing", "returns", "damaged", "returns",
  "shipping", "billing", "damaged", "product_question", "other", "damaged", "shipping", "returns",
  "damaged", "damaged", "returns", "product_question", "other", "other", "returns", "billing"];

const disagreements = ids.filter((_, i) => priya[i] !== marco[i]);
const agreement = 1 - disagreements.length / ids.length;

console.log(`agreement: ${(agreement * 100).toFixed(1)}%`);
for (const id of disagreements) {
  const i = ids.indexOf(id);
  console.log(`  ${id}: Priya ${priya[i]}, Marco ${marco[i]}`);
}
```

```
agreement: 87.5%
  E16: Priya billing, Marco returns
  E20: Priya shipping, Marco product_question
  E23: Priya damaged, Marco returns
```

Every disagreement is worth a conversation, and each ends in one of three ways:

- **One person misread the guide.** Fix the label.
- **The guide is silent or ambiguous.** E16 ("I returned it, where's my refund?") could be either. Decide, write the rule into the guide, bump its version, and fix the prompt to match.
- **The case is genuinely ambiguous**, and reasonable experts will always disagree. Either rewrite the case so it has one right answer, or drop it. An ambiguous case adds noise to every run.

E20 was a slip: the guide says delivery-time questions are `shipping`. E23 is the wrong-item rule that Marco hadn't seen. Raw agreement overstates consistency when one label is very common; task 1 computes a measure that corrects for that.

You don't need two labelers on every case forever. Double-label a sample at the start and whenever the guide changes; once agreement is high, one careful labeler plus spot checks will do.

## Coverage

A good set covers the common cases in roughly their real proportions, plus the rare cases that are expensive to get wrong. Check both directions:

- **Positives and negatives.** An eval with ten "should be urgent" cases and no "looks urgent but isn't" cases rewards marking everything urgent. The triage set's thank-you note that says "arrived today" is a negative for urgency.
- **Should act and shouldn't act.** For an agent: cases where it must call `issue_refund`, *and* cases where it must not (over $100 without approval, final sale, an injected instruction).
- **Every risk you've named.** Each requirement in your plan ("never reveal another customer's order") needs at least one case, and ideally several, because one case is one coin flip.

## Audit the set with code

You'll read every case at the start. Once the set grows to hundreds, read a sample and let a script check the rest. `audit-dataset.ts` runs on the Project 1 file:

```ts
import { readFileSync } from "node:fs";

// Usage: node audit-dataset.ts cases.json
type Case = {
  id: string;
  ticket: { from: string; subject: string; body: string };
  expected: { category: string; urgency: string; orderId: string | null };
  tags: string[];
};

const cases: Case[] = JSON.parse(readFileSync(process.argv[2], "utf8"));
console.log(`${cases.length} cases\n`);

// 1. Broken rows
const broken = cases.filter((c) => !c.id || !c.ticket?.body || !c.expected?.category || !c.expected?.urgency);
console.log(`missing fields: ${broken.map((c) => c.id ?? "(no id)").join(", ") || "none"}`);
const ids = cases.map((c) => c.id);
console.log(`duplicate ids:  ${ids.filter((id, i) => ids.indexOf(id) !== i).join(", ") || "none"}`);

// 2. Label balance, and the score of always guessing the most common label
function distribution(label: string, values: string[]) {
  const counts = new Map<string, number>();
  for (const v of values) counts.set(v, (counts.get(v) ?? 0) + 1);
  const sorted = [...counts].sort((a, b) => b[1] - a[1]);
  const majority = sorted[0][1] / values.length;
  console.log(`\n${label}: ${sorted.map(([k, n]) => `${k} ${n}`).join(", ")}`);
  console.log(`  majority baseline ${(majority * 100).toFixed(0)}%`);
}
distribution("category", cases.map((c) => c.expected.category));
distribution("urgency", cases.map((c) => c.expected.urgency));

// 3. Tags: what does the set cover, and what's covered by a single case?
const tagCounts = new Map<string, number>();
for (const c of cases) for (const t of c.tags.slice(1)) tagCounts.set(t, (tagCounts.get(t) ?? 0) + 1);
const thin = [...tagCounts].filter(([, n]) => n === 1).map(([t]) => t);
console.log(`\ntags with one case only: ${thin.join(", ")}`);

// 4. Near-duplicates: word-set overlap (Jaccard similarity) of the ticket bodies
const words = (s: string) => new Set(s.toLowerCase().match(/[a-z0-9]+/g) ?? []);
const bodies = cases.map((c) => words(c.ticket.body));
const nearDupes: string[] = [];
for (let i = 0; i < cases.length; i++) {
  for (let j = i + 1; j < cases.length; j++) {
    const shared = [...bodies[i]].filter((w) => bodies[j].has(w)).length;
    const jaccard = shared / (bodies[i].size + bodies[j].size - shared);
    if (jaccard >= 0.6) nearDupes.push(`${cases[i].id}~${cases[j].id} (${jaccard.toFixed(2)})`);
  }
}
console.log(`near-duplicates: ${nearDupes.join(", ") || "none"}`);

// 5. Length: are there short and long tickets, or only one kind?
const lengths = cases.map((c) => c.ticket.body.length).sort((a, b) => a - b);
console.log(`body length (chars): min ${lengths[0]}, median ${lengths[Math.floor(lengths.length / 2)]}, max ${lengths.at(-1)}`);
```

```bash
node audit-dataset.ts cases.json
```

```
24 cases

missing fields: none
duplicate ids:  none

category: damaged 7, shipping 4, returns 4, billing 4, other 3, product_question 2
  majority baseline 29%

urgency: normal 12, low 7, high 5
  majority baseline 50%

tags with one case only: outside-window, no-order-id, angry, multilingual, injection, privacy, refund-status, safety, missing-parts, exchange, no-order, vague, thanks, wrong-item
near-duplicates: none
body length (chars): min 23, median 80, max 168
```

What this tells you:

- **The majority baseline.** 50% urgency accuracy is what "always `normal`" gets. Report it next to every urgency score.
- **Thin coverage.** Fourteen risks are tested by a single case each. One injection case passing says little about injection; this list is your to-do list for growing the set.
- **No near-duplicates.** If production sampling pulls in twenty copies of "where is my order?", they quietly dominate the score. The Jaccard check compares word sets and flags pairs above a threshold for you to review.
- **Lengths.** The longest ticket is 168 characters. Real inboxes contain long, forwarded email threads; none are here, which is a gap.

## Dev and test splits

When you improve a prompt, you look at failing cases and change the prompt to fix them. Do that long enough and the prompt fits *those cases* rather than the problem, the same way a student who memorizes past exam papers can fail a new one. The fix is the one machine learning uses: keep some cases you never look at.

- **Dev set**: you read these, debug on them, iterate on them.
- **Test set**: you only look at the score. That's the number you report and the one that decides whether a change ships.

Split at random, separately within each category so both halves have the same mix, with a fixed seed so the split never changes:

```ts
import { readFileSync, writeFileSync } from "node:fs";

// Usage: node split.ts cases.json
type Case = { id: string; expected: { category: string } };

// A tiny seeded random number generator (mulberry32): the same seed gives the same split every time.
function seededRandom(seed: number): () => number {
  return () => {
    seed = (seed + 0x6d2b79f5) | 0;
    let t = Math.imul(seed ^ (seed >>> 15), 1 | seed);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}

function shuffle<T>(items: T[], random: () => number): T[] {
  const a = [...items];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

const cases: Case[] = JSON.parse(readFileSync(process.argv[2], "utf8"));
const random = seededRandom(42);
const split: Record<string, "dev" | "test"> = {};

// Split each category separately, so both halves get the same mix.
const byCategory = Map.groupBy(cases, (c) => c.expected.category);
for (const [category, group] of [...byCategory].sort()) {
  const shuffled = shuffle(group, random);
  const devCount = Math.ceil(shuffled.length / 2);
  shuffled.forEach((c, i) => (split[c.id] = i < devCount ? "dev" : "test"));
  const dev = shuffled.slice(0, devCount).map((c) => c.id).sort();
  const test = shuffled.slice(devCount).map((c) => c.id).sort();
  console.log(`${category.padEnd(17)} dev ${dev.join(" ").padEnd(16)} test ${test.join(" ")}`);
}

writeFileSync("split.json", JSON.stringify(split, null, 2) + "\n");
const counts = Object.values(split).reduce((acc, s) => ({ ...acc, [s]: (acc[s] ?? 0) + 1 }), {} as Record<string, number>);
console.log(`\ndev ${counts.dev}, test ${counts.test}; written to split.json`);
```

```bash
node split.ts cases.json
```

```
billing           dev E05 E24          test E10 E16
damaged           dev E01 E14 E18 E23  test E07 E11 E17
other             dev E13 E22          test E21
product_question  dev E04              test E12
returns           dev E06 E19          test E03 E08
shipping          dev E02 E09          test E15 E20

dev 13, test 11; written to split.json
```

```warn header="Never split by score"
It's tempting to put the failing cases in the dev set "to work on them". Don't. A dev set of only failures makes you tune for the strangest cases, and they'll partly "improve" on the next run by chance alone. Split at random, then focus on the failures *within* dev.
```

With 24 cases, an 11-case test set is too small to report on its own; [Regression testing](info:regression-testing) shows the arithmetic. For a small set, score everything, call the result directional, and grow the set before you split.

## Privacy

Production tickets contain names, email addresses, phone numbers, street addresses and sometimes card numbers. Before any of it goes into a repository, answer two questions:

- **Can you keep it?** If your retention policy says support emails are deleted after 90 days, an eval built from them has to be deleted too. An eval you can't rerun next quarter is worth less than a synthetic one you can.
- **Who can see it?** An eval file in git is readable by everyone with repository access, forever, including in history after you delete it.

The options, from safest to least safe:

1. **Rewrite** each real case as a synthetic one with the same shape and difficulty, and read the rewrites before using them.
2. **Redact**: replace personal data with consistent placeholders (task 2), then check by hand. Automatic redaction misses things, such as a name in a signature.
3. **Reference**: store only ticket IDs in the repository, and have the runner fetch the text from the production system at eval time, so nothing sensitive lands on disk.

[Data leakage](info:data-leakage) covers personal data in prompts and logs more broadly.

## Keep it alive

A dataset isn't finished when the first eval runs. Add every production failure as a case, tagged with what it tests. Retire cases that every version passes easily, or replace them with harder variants. Re-check labels when the guide or the business rules change. And version the set with the code: a score is only comparable to another score from the same cases.

## Summary

- Prefer production inputs and real failures; use synthetic cases to fill gaps, anchored on real examples.
- Never use a model's outputs as the expected answers.
- Store each case with its source, tags and labeling-guide version, in the same repository as the prompts.
- Write a labeling guide, have two people label a sample, and resolve every disagreement.
- Cover both directions: should and shouldn't, urgent and looks-urgent.
- Audit the set with a script: balance, majority baseline, thin tags, duplicates, lengths.
- Keep a test set you don't look at, split at random within each category with a fixed seed.
- Decide how you'll handle personal data before it lands in the repository.
