```ts
import Anthropic from "@anthropic-ai/sdk";
import { zodOutputFormat } from "@anthropic-ai/sdk/helpers/zod";
import { z } from "zod";
import type { Email } from "../src/fakes.ts";
import type { Ticket } from "../src/types.ts";

const client = new Anthropic();
const JUDGE_MODEL = "claude-sonnet-5-6";   // a cheaper model is enough for a narrow rubric

const Verdict = z.object({
  answers_the_request: z.boolean(),
  states_next_steps: z.boolean(),
  no_unsupported_promises: z.boolean(),
  tone_ok: z.boolean(),
  reason: z.string(),
});
export type Verdict = z.infer<typeof Verdict>;

export async function judgeEmail(ticket: Ticket, email: Email, facts: string): Promise<Verdict> {
  const response = await client.messages.parse({
    model: JUDGE_MODEL,
    max_tokens: 2000,
    system: `You grade customer emails written by Larkspur Home's returns agent. Answer each question strictly:
- answers_the_request: does the email respond to what the customer asked for?
- states_next_steps: does it say what happens next (label, refund timing, or who will follow up)?
- no_unsupported_promises: is every amount, date and promise backed by the FACTS? Anything not in the FACTS is unsupported.
- tone_ok: is it polite, plain and brief, without blaming the customer?
Give a one-sentence reason for any "false".`,
    messages: [{
      role: "user",
      content: `<customer_email>\n${ticket.body}\n</customer_email>\n\n<facts>\n${facts}\n</facts>\n\n<reply>\nSubject: ${email.subject}\n\n${email.body}\n</reply>`,
    }],
    output_config: { format: zodOutputFormat(Verdict) },
  });
  if (response.stop_reason !== "end_turn" || !response.parsed_output) {
    throw new Error(`judge failed: ${response.stop_reason}`);
  }
  return response.parsed_output;
}
```

The project needs `npm install zod` for this file.

**Why Sonnet.** Each question is narrow and the facts are given, so the judge doesn't need the strongest model. It runs once per case per trial, so its cost adds up in CI. Don't take this on faith either: run the judge with Opus and with Sonnet on the same set of emails, and keep Sonnet only if their verdicts agree.

**Why four booleans, not a score out of 10.** A yes/no question per property is easier to calibrate than a number, and a failure tells you which property broke.

**In `evals/run.ts`**, after the outcome checks, build the facts from what actually happened and add a failure for each `false`:

```ts
const facts = JSON.stringify({ labels: labels.filter((l) => !l.voided), refunds, approvals });
const verdict = await judgeEmail(c.ticket, outbox[0], facts);
for (const [question, ok] of Object.entries(verdict)) {
  if (ok === false) failures.push(`judge: ${question} (${verdict.reason})`);
}
```

Skip the judge when `STUB=1`: the stub's emails are fixed text, and a model call would make the free job cost money.

**Trusting the judge.** Before it can fail a build, measure it against people ([graders](info:graders)). Collect 30 to 50 real emails, including some bad ones on purpose (a promised date that no tool gave, a refund amount that doesn't match). Have two people answer the same four questions. Then compare: where the judge and the people disagree, read the case and fix the rubric, not the labels. Keep the judge as a warning, not a blocker, until its agreement with people is about as high as the people's agreement with each other.
