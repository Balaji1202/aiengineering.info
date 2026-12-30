deep: true

---

# Repairing bad output

This deep dive builds on [JSON output](info:json-output) and [Schemas](info:schemas). You can skip it: the baseline path only needs what Schemas already covers (check `stop_reason`, and discard and retry a `schema_enforcement_failed` response). Continue with [Images and PDFs as input](info:images-and-pdfs), and come back here when bad output becomes a real problem in your system.

[Structured outputs](info:schemas) guarantee the *shape* of a finished reply. They say nothing about whether the values are right. A triage result can be perfectly valid JSON and still name an order the customer never mentioned.

This article is about the gap between "valid" and "correct": what can still go wrong, how to catch it in code, and how to give the model one more chance by showing it its own mistake. It ends with the part people skip: deciding when to stop trying.

## What can still go wrong

With a schema in place, these failures remain:

1. **Constraints the API doesn't enforce.** Lengths, ranges and regex patterns are checked by the SDK after the reply comes back, not during generation. A 250-character `summary` in a field limited to 200 is a valid API response and a failed parse.
2. **Valid but wrong values.** The ticket says `A-10871`; the model writes `A-10817`. Both match the pattern. Only a comparison with the input catches it.
3. **Valid but implausible combinations.** `category: "billing"` with `orderId: null` on a ticket that says "I was charged twice for order A-10871". Each field is fine on its own.
4. **No usable reply at all.** `refusal`, `max_tokens` or `schema_enforcement_failed`, as listed in [Schemas and structured outputs](info:schemas#check-the-stop-reason-first).

The first three you can detect with code. The fourth you can only route around.

## Validation in two layers

Put every rule you can check in code into one function. Here is the triage schema from the last article with two constraints added, and one business rule that compares the output to the input:

```ts
import { z } from "zod";

export const Triage = z.object({
  category: z.enum(["shipping", "returns", "billing", "other"]),
  urgency: z.enum(["low", "normal", "high"]),
  orderId: z.string().regex(/^A-\d{5}$/).nullable().describe("Order ID copied from the ticket, or null"),
  summary: z.string().max(200).describe("One sentence for the support agent"),
});
export type Triage = z.infer<typeof Triage>;

export type Checked = { ok: true; triage: Triage } | { ok: false; problems: string[] };

export function checkTriage(text: string, ticket: string): Checked {
  let json: unknown;
  try {
    json = JSON.parse(text);
  } catch {
    return { ok: false, problems: ["The reply is not valid JSON."] };
  }

  // 1. Shape and constraints the API doesn't enforce
  const parsed = Triage.safeParse(json);
  if (!parsed.success) {
    return {
      ok: false,
      problems: parsed.error.issues.map((issue) => `${issue.path.join(".")}: ${issue.message}`),
    };
  }

  // 2. Business rules: compare against the input
  const triage = parsed.data;
  const problems: string[] = [];
  if (triage.orderId !== null && !ticket.includes(triage.orderId)) {
    problems.push(`orderId: "${triage.orderId}" does not appear in the ticket. Copy the ID exactly, or use null.`);
  }
  return problems.length > 0 ? { ok: false, problems } : { ok: true, triage };
}
```

Two things make this function useful later:

- It returns **all** the problems, as sentences. They're written for a reader who has to fix the output, which is exactly who will read them next.
- It's a plain function with no API calls, so you can test it with hand-written replies:

```ts
const ticket = "Hi, order A-10871 came with the wrong lamp. I need the right one by Friday. - Sam";

console.log(checkTriage(
  '{"category":"returns","urgency":"high","orderId":"A-10817","summary":"Wrong lamp delivered."}',
  ticket,
));
console.log(checkTriage(
  `{"category":"returns","urgency":"high","orderId":"10871","summary":"${"Wrong lamp. ".repeat(20)}"}`,
  ticket,
));
```

```
{
  ok: false,
  problems: [
    'orderId: "A-10817" does not appear in the ticket. Copy the ID exactly, or use null.'
  ]
}
{
  ok: false,
  problems: [
    'orderId: Invalid string: must match pattern /^A-\\d{5}$/',
    'summary: Too big: expected string to have <=200 characters'
  ]
}
```

The "does it appear in the input" check is cheap and catches a whole family of errors: invented IDs, mistyped emails, amounts that aren't in the invoice. Whenever a field should be *copied* from the input rather than *inferred*, check that it was.

## The repair loop

When the check fails, the cheapest fix is often to tell the model what's wrong. The API is stateless (see [Messages and roles](info:messages)), so "telling it" means sending the conversation again with two more messages: the model's own reply, and a user message listing the problems.

```ts
import Anthropic from "@anthropic-ai/sdk";
import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";
import { Triage, checkTriage } from "./check.ts";

const client = new Anthropic();
const format = zodOutputFormat(Triage);

type Result =
  | { ok: true; triage: Triage; attempts: number }
  | { ok: false; reason: string; attempts: number };

export async function triageWithRepair(ticket: string, maxAttempts = 3): Promise<Result> {
  const messages: Anthropic.MessageParam[] = [
    { role: "user", content: `Classify this support ticket.\n\n<ticket>\n${ticket}\n</ticket>` },
  ];

  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 2000,
      messages,
      output_config: { format },
    });

    if (response.stop_reason === "schema_enforcement_failed") {
      continue;   // discard; the same request again often succeeds
    }
    if (response.stop_reason !== "end_turn") {
      // refusal or max_tokens: arguing with the model won't fix these
      return { ok: false, reason: `stop_reason: ${response.stop_reason}`, attempts: attempt };
    }

    const text = response.content.findLast((block) => block.type === "text")?.text ?? "";
    const checked = checkTriage(text, ticket);
    if (checked.ok) {
      return { ok: true, triage: checked.triage, attempts: attempt };
    }

    console.warn(`Attempt ${attempt} rejected:`, checked.problems);
    messages.push(
      { role: "assistant", content: response.content },
      {
        role: "user",
        content: `Your answer has these problems:\n- ${checked.problems.join("\n- ")}\n\nReturn the corrected JSON.`,
      },
    );
  }

  return { ok: false, reason: "no valid answer after repair attempts", attempts: maxAttempts };
}
```

A typical run where the first answer had a mistyped order ID:

```
Attempt 1 rejected: [ 'orderId: "A-10817" does not appear in the ticket. Copy the ID exactly, or use null.' ]
{ ok: true, triage: { category: 'returns', urgency: 'high', orderId: 'A-10871', ... }, attempts: 2 }
```

Why send the history instead of just asking again? Because a fresh request has the same odds of making the same mistake. With its previous answer and a specific complaint in view, the model fixes that one field and keeps the rest. A precise problem message ("`A-10817` does not appear in the ticket") works much better than a vague one ("that's wrong, try again").

Notice that each stop reason gets different treatment:

| Situation | Action | Why |
|---|---|---|
| `schema_enforcement_failed` | Same request again | Nothing to show the model; the output is discarded |
| `max_tokens` | Stop, raise the limit | A repair message makes the conversation longer, not shorter |
| `refusal` | Stop | Pushing back on a refusal is not a repair; handle it as in [Fallbacks](info:fallbacks) |
| Check failed | Repair message | The model can fix a specific, explained mistake |

```warn header="Don't retry what the SDK already retried"
Network errors, 429 rate limits and 5xx errors are retried by the SDK before your code sees them (see [Errors, rate limits and retries](info:api-errors)). A repair loop is for bad *content*. Mixing the two leads to nested retries: 3 repair attempts × 3 SDK attempts is 9 requests for one ticket.
```

## When to give up

A repair loop needs a hard limit, and a plan for when it's reached. Two or three attempts is typical: if the model can't fix a clear, specific problem in two tries, the third rarely helps, and each attempt costs a full request.

What "give up" means depends on the cost of being wrong:

- **Send it to a person.** For triage, put the ticket in a "needs review" queue with the problems attached. The customer waits a little longer; nobody gets a wrong answer. [Escalation](info:escalation) covers this properly.
- **Use a safe default.** If the urgency is unknown, `normal` might be fine. A refund amount has no safe default.
- **Fail the job.** In a batch, record the failure and move on; reprocess later.

Whatever you choose, keep the failure visible. Return a result like `{ ok: false, reason }` instead of throwing deep inside a pipeline, and log `attempts` for every call. The **repair rate**, the share of calls that needed a second attempt, is one of the most useful numbers you can track. If it jumps after a prompt change or a model upgrade, something got worse, even if every call eventually succeeded.

## What code can't check

Some wrong answers pass every check. A ticket about a late delivery classified as `returns` is valid, plausible, and wrong. No regex catches that.

There are two tools for this kind of error, and both come later in the course:

- **Evals** measure how often the answers are right across many examples whose correct answer you know. You'll build one in [Your first eval](info:first-eval).
- **A second model call** can review the first, for example a cheaper model asked "does this category fit this ticket?". That's the idea behind [graders](info:graders). It costs another request per item, so use it where mistakes are expensive.

## Summary

- Structured outputs fix the shape. Values, constraints the API can't enforce, and business rules are still your job.
- Put every rule into one plain function that returns readable problems, and test it without the API.
- When a field should be copied from the input, check that it appears there.
- Repair by sending the model its reply plus a specific list of problems, and keep the attempt count low.
- Don't repair refusals or truncation; don't re-retry what the SDK already retried.
- Decide in advance what "give up" means, keep failures visible, and track the repair rate.
