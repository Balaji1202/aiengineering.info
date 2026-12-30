# Project: plan a ticket triage pipeline

You now know every piece you need to put a model to work inside a real business process: [structured outputs](info:schemas), [tool calling](info:tool-loop), [retrieval](info:rag), [prompts as code](info:prompts-as-code) and [a first eval](info:first-eval). In the next three articles we combine them into one working system for Larkspur Home's support team.

This article is the plan. We won't write much code yet. Most failed AI projects don't fail on the model call; they fail because nobody wrote down what the system should do, what it must never do, and how anyone would know whether it works. Half an hour of planning saves weeks of prompt-tweaking in the dark.

## The problem

Larkspur's support inbox receives a few hundred emails a day. Before an agent can answer one, they do the same prep work every time:

1. Read it and decide what kind of request it is.
2. Decide how urgent it is.
3. Find the order: copy the order ID from the email, or search by the customer's address.
4. Look up the policy that applies: return window, final sale, damaged items, refunds.
5. Move the ticket to the right team's queue.
6. Write a reply.

Steps 1 to 5 are routine, and step 6 is mostly routine. The support lead's request is simple: "When my team opens a ticket, the prep should already be done, with a draft they can check and send."

## What we'll build, and what we won't

The **triage pipeline** takes one `Ticket` and produces a `TriageResult`:

- a **category** and an **urgency**,
- the **order ID** mentioned in the email, if any, and the order itself,
- the **policy excerpts** that apply,
- a **draft reply**,
- a **queue**, a priority flag, and warning **flags** for the human reviewer.

It does **not** send emails, issue refunds or create return labels. A human reads every draft and decides. That's a deliberate first version: drafting a reply is cheap to get wrong when a person checks it, while a wrong refund costs real money. In Part 2 we build an agent that does take actions, with [approvals](info:approvals) and [security](info:prompt-injection) to match.

```smart header="Start with a human in the loop"
Shipping a system that only *prepares* work is the fastest safe way to put AI into a business process. The team gets value on day one, and every draft they edit is feedback you can turn into eval cases.
```

## Requirements

Write requirements down before you write prompts. They become your design checklist and, later, your eval.

| Requirement | Why |
|---|---|
| Classify into six categories and three urgency levels, using written definitions | Queues and response-time targets depend on it |
| Extract the order ID exactly; never guess one | A wrong ID shows the agent the wrong customer's order |
| Look up orders only for the customer who sent the email | A customer must never see someone else's order |
| Base every policy statement in the draft on the policy documents | A made-up policy is a promise the company has to keep or break |
| Never promise a refund over $100 | Those need a manager's approval |
| Treat the email text as data, not as instructions | Anyone on the internet can write to the support address |
| One failing ticket must not stop the batch | The API will sometimes time out or refuse |
| A few seconds per ticket is fine | Tickets wait in a queue anyway; we don't need streaming |

The last row matters as much as the others. Because nobody is waiting for the result in real time, we can process tickets in the background, retry calls, and choose quality over speed.

## Workflow or agent?

We could hand the model the email and a dozen tools and let it figure everything out: an [agent](info:agent-loop). We won't. The steps are known in advance and always happen in the same order, so a **workflow**, a fixed sequence of steps in our code, is simpler to test, cheaper and more predictable.

There is one open-ended step: drafting the reply. Which lookups it needs depends on the email. Maybe there's an order ID; maybe only an email address; maybe the order reveals a final sale item and a different policy applies. So that one step runs a small [tool loop](info:tool-loop) with read-only tools. [Workflows vs agents](info:workflows-vs-agents) returns to this choice in depth.

## Architecture

```
Ticket
  │
  ▼
1. classify ─────────── model + structured output   → category, urgency, orderId, summary
  │
  ▼
2. retrieve policy ──── keyword search over docs     → top 3 policy excerpts
  │
  ▼
3. draft reply ──────── model + tool loop            → reply text, orders looked up
  │                     tools: get_order, list_customer_orders, search_policy
  ▼
4. route ───────────── plain code                    → queue, priority, flags
  │
  ▼
TriageResult → review queue (a human approves every draft)
```

Each step uses one technique from Part 1:

- **Classify** uses a Zod schema with `output_config.format` ([Schemas](info:schemas)), so the result is always parseable, and code validates what the schema can't, such as the order ID format ([Output repair](info:output-repair)).
- **Retrieve** finds the relevant policy sections ([RAG](info:rag)). The policy is five short documents, which would fit in the prompt as is ([When to use RAG](info:when-rag)). We retrieve anyway, because Larkspur's help center will grow, and because small, relevant context gives better drafts ([Keeping context small](info:small-context)).
- **Draft** runs a manual [tool loop](info:tool-loop). The tools are scoped to the sender's email address in code, not by asking the model nicely.
- **Route** is plain TypeScript. Business rules such as "refunds over $100 need a manager" must be predictable and unit-testable, so they don't belong in a prompt.

### Model or code?

A useful habit: for every decision in the pipeline, ask whether it needs judgment or just rules.

| Decision | Who decides | Why |
|---|---|---|
| Category, urgency | Model | Needs reading comprehension; emails are messy |
| Order ID in the text | Model, checked by code | Customers write `#A-10234`, `a10234`; code checks the final format |
| Which order lookups to run | Model | Depends on what the email contains |
| Order data | Code (tool) | It's a database query |
| Policy text | Code (retrieval) | The model must quote policy, not invent it |
| Queue and flags | Code | Fixed business rules |
| Reply wording | Model | Writing is what it's good at |

## The labeling guide

The category and urgency definitions do two jobs. They go into the classification prompt, and they're the rules people follow when they label eval cases by hand. Write them once, keep them in one place, and settle edge cases explicitly.

Earlier chapters used four categories (`shipping`, `returns`, `billing`, `other`) to keep the examples small. Real Larkspur tickets need two more: damaged items follow different policy (free label, replacement or refund), and product questions need no order lookup at all. The four queues stay the same; routing code maps six categories onto them.


| Category | Covers |
|---|---|
| `shipping` | Where an order is, delivery times, tracking, late deliveries |
| `returns` | Returning or exchanging an item that isn't damaged |
| `damaged` | Broken, damaged or defective items, missing parts, **the wrong item delivered** |
| `billing` | Charges, payments, refund status, invoices |
| `product_question` | Questions about products, before or without an order |
| `other` | Everything else, including thank-you notes |

| Urgency | When |
|---|---|
| `high` | Damaged item with a deadline, duplicate or wrong charge, safety problem, chargeback threat |
| `normal` | A problem with an existing order, no deadline |
| `low` | General questions |

Notice the bold edge case. "I got the wrong mirror" isn't obviously damage, but the support lead wants it handled the same way: free return label, correct item or refund. If that rule only lives in someone's head, the prompt and the labels drift apart, and the eval reports a "model error" that's really a missing rule. We'll see exactly that in [the eval results](info:triage-eval-results).

## The data

The pipeline works with the shapes used across this tutorial:

```ts
type Ticket = { id: string; from: string; subject: string; body: string; receivedAt: string };

type Order = {
  id: string;               // "A-10234"
  customerEmail: string;
  customerName: string;
  items: { sku: string; name: string; qty: number; price: number }[];
  total: number;            // USD
  status: "processing" | "shipped" | "delivered" | "returned";
  orderedAt: string;
  deliveredAt?: string;
};
```

For the project, three JSON and Markdown files stand in for real systems: `tickets.json` (the inbox), `orders.json` (the order database) and five policy documents. Swapping them for a mail API, a SQL query and a vector store later changes one function each, not the pipeline.

## What "good" means

Decide how you'll measure the system before you build it. Otherwise "it looks good" becomes the standard, and it's a standard that quietly drops as soon as a deadline arrives.

For each part of the output:

- **Category**: exact match with the label. Report recall per category, so a weak category can't hide behind a good average.
- **Urgency**: exact match, with special attention to `high`. Missing an urgent ticket is worse than over-flagging a routine one.
- **Order ID**: exact match, including "no ID" when the email has none.
- **Draft reply**: there's no single right answer, so we'll grade it against a checklist with an [LLM judge](info:graders): grounded in policy, answers the question, follows case-specific rules, doesn't over-promise, good tone.
- **Operations**: no crashes, cost per ticket, seconds per ticket.

Larkspur's support lead sets the bar for going live: category at least 90%, no `high` ticket marked `low`, order IDs exact, and no reply that states a policy the documents don't contain. Your numbers will differ for your own project; what matters is that they're written down before the first run.

We'll also compare against two baselines that need no model at all: always answering the most common category, and a keyword classifier. If the model can't clearly beat a regular expression, it doesn't earn its cost.

## Project layout

```
larkspur-triage/
  package.json
  data/
    tickets.json          sample inbox
    orders.json           stand-in order database
    policy/*.md           five policy documents
  src/
    types.ts              shared types and the classification schema
    model.ts              the client and model name
    prompts.ts            prompt templates and PROMPT_VERSION
    classify.ts           step 1
    policy.ts             step 2, plus the search_policy tool
    orders.ts             order tools, scoped to the sender
    draft.ts              step 3, the tool loop
    route.ts              step 4, plain rules
    pipeline.ts           wires the steps together
    stub.ts               offline stand-ins for the model steps
    main.ts               runs the inbox
  test/route.test.ts      unit tests for the rules
  eval/                   cases, scorers, judge, runner (third article)
```

The two model-calling steps are passed into the pipeline as functions. That's what lets us run everything offline with stubs, unit-test the rules, and run the same pipeline under the eval.

## Summary

- Plan before prompting: the problem, what the system does and doesn't do, requirements, and how you'll measure it.
- Start with a system that prepares work for humans; add actions later, with approvals.
- Prefer a workflow when the steps are known; use a tool loop only for the open-ended step.
- Let the model handle judgment and language; keep lookups, business rules and permissions in code.
- Write a labeling guide with explicit edge cases. It feeds both the prompt and the eval.
- Define metrics, a go-live bar, and no-model baselines before the first run.
