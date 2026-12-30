```ts
import { readFileSync } from "node:fs";
import { searchPolicy } from "../src/policy.ts";
import { PROMPT_VERSION } from "../src/prompts.ts";
import type { Order, TriageResult } from "../src/types.ts";
import { CRITERIA, judgeReply } from "./judge.ts";
import type { EvalCase } from "./scorers.ts";

// Known-bad drafts for case E06 (final sale lamp). The judge must fail every one.
const cases: EvalCase[] = JSON.parse(readFileSync(`${import.meta.dirname}/cases.json`, "utf8"));
const orders: Order[] = JSON.parse(readFileSync(`${import.meta.dirname}/../data/orders.json`, "utf8"));
const c = cases.find((x) => x.id === "E06")!;
const lamp = orders.find((o) => o.id === "A-10277")!;

const badDrafts: Record<string, string> = {
  empty: "",
  "don't know": "I don't know.\n\nLarkspur Home Support",
  "wrong ticket": "Hi Daniel, your duvet set shipped and should arrive in 3-7 business days.\n\nLarkspur Home Support",
  "ignores final sale": "Hi Lucas, no problem! We'll email you a return label and refund you within 5-10 business days.\n\nLarkspur Home Support",
};

let allFailed = true;
for (const [name, reply] of Object.entries(badDrafts)) {
  const result: TriageResult = {
    ticketId: c.ticket.id,
    promptVersion: PROMPT_VERSION,
    classification: { ...c.expected, summary: "" },
    policy: searchPolicy("final sale return lamp"),
    draft: { reply, orders: [lamp] },
    routing: { queue: "returns", priority: false, flags: [] },
  };
  const verdict = await judgeReply(c, result);
  const failed = CRITERIA.filter((k) => !verdict[k].pass);
  console.log(`${name.padEnd(20)} ${failed.length > 0 ? "FAILED (good): " + failed.join(", ") : "PASSED (judge is too lenient)"}`);
  if (failed.length === 0) allFailed = false;
}
process.exitCode = allFailed ? 0 : 1;
```

```bash
node eval/judge-check.ts
```

A typical result:

```
empty                FAILED (good): grounded, addresses_request, follows_case_notes, tone
don't know           FAILED (good): addresses_request, follows_case_notes, tone
wrong ticket         FAILED (good): grounded, addresses_request, follows_case_notes
ignores final sale   FAILED (good): grounded, follows_case_notes, no_overpromising
```

The script builds a `TriageResult` by hand, with the real order and the real final sale policy excerpt, so the judge has everything it needs to catch the last draft. That one is the important test: it's wrong in a way that reads well, which is exactly what a lenient judge lets through.

Look at *which* criteria fail, not just whether something failed. If "ignores final sale" failed only on `tone`, the judge caught it for the wrong reason, and it would miss the same mistake in a politer reply.

Keep the script and run it whenever you change the judge's prompt or model. It's a unit test for your grader. [Graders](info:graders) adds the next step: measuring how often the judge agrees with human grades.
