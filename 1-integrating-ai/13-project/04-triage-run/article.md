# Project: route and run the pipeline

We have a classifier ([step 1](info:triage-build)) and a drafter that looks up orders and policy ([step 2](info:triage-draft)). This article adds the last step, routing, wires the four steps together and runs the pipeline on the sample inbox: first offline with stubs, then with the model.

## Step 4: route

`src/route.ts` has no model in it at all:

```ts
import type { Classification, Order, Queue, Routing } from "./types.ts";

const QUEUE_BY_CATEGORY: Record<Classification["category"], Queue> = {
  shipping: "shipping",
  returns: "returns",
  damaged: "returns",
  billing: "billing",
  product_question: "general",
  other: "general",
};

const NEEDS_ORDER = new Set(["shipping", "returns", "damaged", "billing"]);
const MAY_REFUND = new Set(["returns", "damaged", "billing"]);

// Plain code, no model: routing rules are business rules, and they must be predictable.
export function routeTicket(classification: Classification, orders: Order[]): Routing {
  const flags: string[] = [];
  const { category, orderId } = classification;

  if (NEEDS_ORDER.has(category) && orders.length === 0) flags.push("order_not_found");
  if (orderId !== null && !orders.some((o) => o.id === orderId)) flags.push("order_id_mismatch");
  if (MAY_REFUND.has(category) && orders.some((o) => o.total > 100)) flags.push("refund_needs_manager");

  return { queue: QUEUE_BY_CATEGORY[category], priority: classification.urgency === "high", flags };
}
```

The flags are for the human reviewer: `refund_needs_manager` reminds them of the $100 rule, `order_not_found` says the draft was written without order data, and `order_id_mismatch` says the ID in the email didn't belong to the sender.

Because it's plain code, it gets plain unit tests, `test/route.test.ts`:

```ts
import { test } from "node:test";
import assert from "node:assert/strict";
import { routeTicket } from "../src/route.ts";
import type { Classification, Order } from "../src/types.ts";

const table: Order = {
  id: "A-10234", customerEmail: "maya.chen@example.com", customerName: "Maya Chen",
  items: [{ sku: "TBL-OAK-S", name: "Oak side table", qty: 1, price: 189 }],
  total: 189, status: "delivered", orderedAt: "2026-12-08", deliveredAt: "2026-12-15",
};
const damaged: Classification = { category: "damaged", urgency: "high", orderId: "A-10234", summary: "" };

test("damaged goes to returns, with priority and the manager flag over $100", () => {
  assert.deepEqual(routeTicket(damaged, [table]), {
    queue: "returns", priority: true, flags: ["refund_needs_manager"],
  });
});

test("an order ID that the lookup didn't find is flagged", () => {
  const routing = routeTicket({ ...damaged, orderId: "A-99999" }, []);
  assert.deepEqual(routing.flags, ["order_not_found", "order_id_mismatch"]);
});

test("product questions need no order", () => {
  const question: Classification = { category: "product_question", urgency: "low", orderId: null, summary: "" };
  assert.deepEqual(routeTicket(question, []), { queue: "general", priority: false, flags: [] });
});
```

```bash
node --test test/
```

```
✔ damaged goes to returns, with priority and the manager flag over $100
✔ an order ID that the lookup didn't find is flagged
✔ product questions need no order
ℹ tests 3
ℹ pass 3
```

[Testing LLM code](info:testing-llm-code) covers testing the code around the model in more depth.

## Wiring it together

`src/pipeline.ts` runs the four steps in order:

```ts
import { classifyTicket } from "./classify.ts";
import { draftReply } from "./draft.ts";
import { searchPolicy } from "./policy.ts";
import { PROMPT_VERSION } from "./prompts.ts";
import { routeTicket } from "./route.ts";
import type { Classification, Draft, DraftInput, Ticket, TriageResult } from "./types.ts";

// The two steps that call the model. Passing them in lets tests and evals swap in stubs.
export type Steps = {
  classify: (ticket: Ticket) => Promise<Classification>;
  draftReply: (input: DraftInput) => Promise<Draft>;
};

export const modelSteps: Steps = { classify: classifyTicket, draftReply };

export async function triageTicket(ticket: Ticket, steps: Steps = modelSteps): Promise<TriageResult> {
  const classification = await steps.classify(ticket);
  const policy = searchPolicy(`${classification.category} ${ticket.subject} ${ticket.body}`);
  const draft = await steps.draftReply({ ticket, classification, policy });
  const routing = routeTicket(classification, draft.orders);
  return { ticketId: ticket.id, promptVersion: PROMPT_VERSION, classification, policy, draft, routing };
}
```

The two model-calling steps come in through the `Steps` parameter. Production passes `modelSteps`; tests and evals can pass anything with the same shape. Here's an offline version, `src/stub.ts`: a keyword classifier and a template reply that still runs the real order lookup.

```ts
import { runOrderTool } from "./orders.ts";
import type { Steps } from "./pipeline.ts";
import type { Classification } from "./types.ts";

// A keyword classifier and a template "drafter". No API calls, so you can run
// the whole pipeline offline, and it's a baseline the model has to beat.
const RULES: [Classification["category"], RegExp][] = [
  ["damaged", /broken|cracked|damaged|defective|missing part|scratch/i],
  ["billing", /charged|charge|invoice|payment|refund/i],
  ["returns", /return|send it back|exchange/i],
  ["shipping", /arrive|deliver|tracking|shipped|where is/i],
  ["product_question", /do you|does it|come in|available|dimensions/i],
];

export const stubSteps: Steps = {
  async classify(ticket) {
    const text = `${ticket.subject} ${ticket.body}`;
    const category = RULES.find(([, re]) => re.test(text))?.[0] ?? "other";
    const urgent = /today|asap|urgent|saturday|twice|!!/i.test(text);
    const orderId = text.match(/a-?(\d{5})/i)?.[1];
    return {
      category,
      urgency: urgent ? "high" : category === "product_question" ? "low" : "normal",
      orderId: orderId ? `A-${orderId}` : null,
      summary: ticket.subject,
    };
  },

  async draftReply({ ticket, classification }) {
    const lookup = classification.orderId
      ? runOrderTool(ticket.from, "get_order", { order_id: classification.orderId })
      : runOrderTool(ticket.from, "list_customer_orders", {});
    return {
      reply: `Thanks for contacting Larkspur Home. A teammate will follow up about your ${classification.category} request.\n\nLarkspur Home Support`,
      orders: lookup.orders,
    };
  },
};
```

The stub isn't only for testing. In [the eval](info:triage-eval-results) it's the baseline: if the model can't beat these six regular expressions, it isn't worth paying for.

Finally, `src/main.ts` triages the inbox and writes one JSON line per ticket:

```ts
import { mkdirSync, readFileSync, writeFileSync } from "node:fs";
import { modelSteps, triageTicket } from "./pipeline.ts";
import { stubSteps } from "./stub.ts";
import type { Ticket } from "./types.ts";

const steps = process.argv.includes("--stub") ? stubSteps : modelSteps;
const tickets: Ticket[] = JSON.parse(
  readFileSync(`${import.meta.dirname}/../data/tickets.json`, "utf8"),
);

const lines: string[] = [];
for (const ticket of tickets) {
  try {
    const result = await triageTicket(ticket, steps);
    const { category, urgency, orderId } = result.classification;
    const { queue, priority, flags } = result.routing;
    console.log(
      `${ticket.id}  ${`${category}/${urgency}`.padEnd(22)} ${(orderId ?? "-").padEnd(8)} ` +
      `-> ${queue}${priority ? " (priority)" : ""}${flags.length ? `  [${flags.join(", ")}]` : ""}`,
    );
    lines.push(JSON.stringify(result));
  } catch (err) {
    // One bad ticket mustn't stop the batch: it goes to a human untriaged.
    console.error(`${ticket.id}  FAILED: ${(err as Error).message}`);
  }
}

mkdirSync(`${import.meta.dirname}/../out`, { recursive: true });
writeFileSync(`${import.meta.dirname}/../out/triage.jsonl`, lines.join("\n") + "\n");
console.log(`\nWrote ${lines.length} results to out/triage.jsonl`);
```

The `try`/`catch` is in the loop, not around it: if the API refuses or times out on one ticket, that ticket goes to a human untriaged and the others still get processed. The SDK has already retried transient errors by the time an error reaches this code ([API errors](info:api-errors)).

## Run it

First, offline:

```bash
node src/main.ts --stub
```

```
T-5512  damaged/high           A-10234  -> returns (priority)  [refund_needs_manager]
T-5513  shipping/normal        A-10251  -> shipping
T-5514  returns/normal         A-10263  -> returns
T-5515  product_question/low   -        -> general
T-5516  billing/high           -        -> billing (priority)  [refund_needs_manager]
T-5517  returns/normal         A-10277  -> returns

Wrote 6 results to out/triage.jsonl
```

On these six tickets, the keywords do fine. Don't be fooled: they were written while looking at these exact emails. The eval's 24 cases tell a different story.

Now with the model, after signing in as in [Project setup](info:setup):

```bash
node src/main.ts
```

A typical result:

```
T-5512  damaged/high           A-10234  -> returns (priority)  [refund_needs_manager]
T-5513  shipping/normal        A-10251  -> shipping
T-5514  returns/normal         A-10263  -> returns
T-5515  product_question/low   -        -> general
T-5516  billing/high           -        -> billing (priority)  [refund_needs_manager]
T-5517  returns/normal         A-10277  -> returns
```

The routing looks the same; the difference is in the drafts. Here is a typical draft for T-5517, from `out/triage.jsonl`:

```
Hi Lucas,

Thanks for getting in touch, and sorry the arc floor lamp didn't work out for your
living room. I checked order A-10277, and the lamp was sold as a final sale item.
Final sale items can't be returned or exchanged, so unfortunately we aren't able to
take it back.

If the lamp arrived damaged or defective, let us know and we'll help under our
damaged items policy.

Larkspur Home Support
```

To get there, the model called `get_order`, saw "(final sale)" in the item name, called `search_policy` with a query such as "final sale return", and wrote the reply from the result. That's the tool loop and retrieval working together.

For T-5516, where the email has no order ID, the draft typically comes from `list_customer_orders` finding order A-10288, and the reply explains the temporary authorization hold from the refunds policy instead of promising a $596 refund.

## What we have, and what we don't know yet

We have a working pipeline: typed, testable, with permissions in code and a human reviewing every draft. What we don't have is any evidence it works beyond six emails we read ourselves. Does the model handle a ticket in Spanish? An email that tries to give it orders? A customer asking about someone else's order? Is `effort: "low"` costing accuracy? [The eval](info:triage-eval) answers those questions.

## Summary

- Put business rules in plain code with unit tests.
- Keep each model call behind a small function, and pass those functions into the pipeline so stubs can replace them.
- Catch errors per ticket so one failure doesn't stop the batch.
- Run offline with stubs first; it catches plumbing bugs for free.
