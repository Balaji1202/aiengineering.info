# Limits and choosing a model

Language models are remarkably capable, and they fail in ways that are different from the software you're used to. A database either has the row or it doesn't. A model, asked about a row it has never seen, may describe it confidently anyway.

None of these limits is a reason not to use LLMs. Each one is a design constraint, with a known engineering answer. This article lists the ones you'll meet first, then covers the other big decision you make on every request: which model to call.

## Hallucination

A model generates the most plausible continuation of its context. Most of the time, plausible and true coincide. When the model lacks the facts, plausible wins anyway: it produces a fluent, specific, wrong answer. This is called **hallucination**.

Ask about an order without giving the model any order data:

```ts
const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 1000,
  messages: [{ role: "user", content: "A customer asks: when will order A-10234 arrive? Write a short reply." }],
});
```

A good model will often say it doesn't have the order details. But depending on the wording, you may also get a polite reply promising delivery "within 3–5 business days", a number that sounds right and has nothing to do with this order. In a support email, that's a broken promise to a real customer.

The answers, all covered later in the course:

- **Give it the facts.** Put the order record in the context, or let the model look it up with a [tool](info:tools). Put the policy in the context, or retrieve the relevant part with [RAG](info:rag).
- **Give it a way out.** Tell it explicitly what to do when the information isn't there: "If the order details aren't provided, say you'll check and get back to the customer" ([Prompt basics](info:prompt-basics)).
- **Check the output.** Validate structure with [schemas](info:schemas), check facts in code where you can, and measure how often answers are grounded with [evals](info:first-eval).

## Knowledge cutoff

A model learns from data collected up to a date, its **training cutoff**. It knows nothing that happened after, and it has never seen your private data: not Larkspur's catalog, not its return policy, not yesterday's orders.

It also doesn't know what day it is. "Is this order still within 30 days?" can't be answered unless you tell it today's date. If a task depends on the date, put the date in the context.

The model's cutoff is listed on its documentation page. For your business data, the cutoff doesn't matter: the model never had it, so you'll always provide it at request time.

## No memory

As [The context window](info:context-window) showed, the API is stateless. The model doesn't learn from your requests, doesn't remember the customer from last week, and doesn't get better at your task by being used. When a product "remembers" you, it's because some code stored facts and put them back into the context. Part 2 builds this in [Memory](info:memory).

## Arithmetic, counting and exact operations

A model reads tokens, not characters or numbers. Counting the letters in a word, adding up a long list of prices, comparing dates or computing "days since delivery" are all things it can get wrong, especially as the inputs grow. Current models are much better at this than early ones, and with [thinking](info:thinking-and-effort) they often get it right, but "often" isn't good enough for a refund decision.

The rule: **if code can compute it exactly, compute it in code**, and give the model the result.

Here's Larkspur's 30-day return rule as a function:

```ts
type Order = {
  id: string;
  customerEmail: string;
  customerName: string;
  items: { sku: string; name: string; qty: number; price: number }[];
  total: number;
  status: "processing" | "shipped" | "delivered" | "returned";
  orderedAt: string;
  deliveredAt?: string;
};

const RETURN_WINDOW_DAYS = 30;
const DAY_MS = 24 * 60 * 60 * 1000;

function returnWindow(order: Order, today: Date): { eligible: boolean; daysLeft: number } {
  if (order.status !== "delivered" || !order.deliveredAt) {
    return { eligible: false, daysLeft: 0 };
  }
  const daysSince = Math.floor((today.getTime() - new Date(order.deliveredAt).getTime()) / DAY_MS);
  const daysLeft = RETURN_WINDOW_DAYS - daysSince;
  return { eligible: daysLeft >= 0, daysLeft: Math.max(daysLeft, 0) };
}

const order: Order = {
  id: "A-10234",
  customerEmail: "maya.chen@example.com",
  customerName: "Maya Chen",
  items: [{ sku: "TBL-OAK-S", name: "Oak side table", qty: 1, price: 189 }],
  total: 189,
  status: "delivered",
  orderedAt: "2026-10-28T14:03:00Z",
  deliveredAt: "2026-11-04T16:20:00Z",
};

const returnInfo = returnWindow(order, new Date("2026-11-27T09:00:00Z"));
console.log(returnInfo);   // { eligible: true, daysLeft: 8 }

const facts = `Order ${order.id}, delivered ${order.deliveredAt?.slice(0, 10)}.
Return window: ${returnInfo.eligible ? `open, ${returnInfo.daysLeft} days left` : "closed"}.`;
console.log(facts);
```

```
{ eligible: true, daysLeft: 8 }
Order A-10234, delivered 2026-11-04.
Return window: open, 8 days left.
```

The `facts` string goes into the prompt. Now the model's job is what it's good at, writing a friendly, accurate reply from facts it was given, and the eligibility decision is made by code you can unit-test.

## Other limits worth knowing

- **Sensitivity to wording.** Small changes in a prompt can change behavior. That's why prompts are versioned and evaluated like code ([Prompts as code](info:prompts-as-code)).
- **Refusals.** A model may decline a request it judges unsafe. The API signals this with `stop_reason: "refusal"`; your code must handle it ([Errors, rate limits and retries](info:api-errors)).
- **Instructions aren't security.** A model can be talked out of its instructions by text in its input. Never rely on a prompt to enforce a permission ([Prompt injection](info:prompt-injection)).
- **Cost and latency.** Every call costs money and takes from under a second to minutes. Design for both from the start.

## Choosing a model

Providers offer a range of models that trade capability against speed and price. Anthropic's current lineup has three main tiers:

| Model | ID | Best for | Price per 1M tokens (input / output) |
|---|---|---|---|
| Claude Opus 5.6 | `claude-opus-5-6` | Hard reasoning, agents, complex writing; the default in this course | $4 / $20 |
| Claude Sonnet 5.6 | `claude-sonnet-5-6` | A balance of quality and cost for high-volume work | $2 / $10 |
| Claude Haiku 5.5 | `claude-haiku-5-5` | Fast, cheap, high-volume tasks: classification, routing, extraction | $0.10 / $0.50 |

Prices are list prices at the time of writing (Haiku's applies to prompts up to 100K tokens) and they change; check the [pricing page](https://platform.claude.com/docs/en/about-claude/pricing). Anthropic also offers a more expensive tier above Opus for the most demanding work. Model names and lineups change over time, so the [models overview](https://platform.claude.com/docs/en/about-claude/models/overview) is the place to look.

### Start capable, then measure down

A reliable way to choose:

1. **Build with a capable model.** Get the feature working with the strongest reasonable model, so you learn what's possible without fighting the model's limits.
2. **Write an eval.** Collect real examples with known correct answers ([A first eval](info:first-eval)).
3. **Try cheaper models on the eval.** If `claude-haiku-5-5` classifies Larkspur's tickets as accurately as Opus on your test set, use Haiku for that step: same quality at a fraction of the cost and latency.
4. **Re-evaluate when models change.** New versions arrive regularly; your eval tells you in minutes whether an upgrade helps.

Public benchmarks and leaderboards tell you how a model does on someone else's task. Your eval tells you how it does on yours. Only the second should decide.

Different steps of one system can use different models. A triage pipeline might use Haiku to classify thousands of tickets and Opus to draft the few replies that need care. [Cost](info:cost) and [Choosing a model](info:choosing-a-model) go deeper.

### Look up limits from the API

Context window sizes, maximum output and supported features differ between models. Instead of hard-coding them, ask the Models API:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const model = await client.models.retrieve("claude-opus-5-6");
console.log(model.display_name, model.max_input_tokens, model.max_tokens);
```

A typical result:

```
Claude Opus 5.6 1000000 128000
```

```smart
Keep the model ID in one place: a constant or a config value, not repeated in every call. When you switch models after an eval, or a model is retired, it's a one-line change.
```

## Summary

- Models **hallucinate** when they lack facts. Provide the facts (context, tools, retrieval), give the model a way to say "I don't know", and check outputs.
- They have a **training cutoff**, have never seen your private data, and don't know today's date unless you tell them.
- They have **no memory** between requests; memory is something your code builds.
- They're unreliable at **exact operations** like arithmetic, counting and date math. Compute in code; let the model write.
- **Choose a model** by building with a capable one, measuring on your own eval, and moving to cheaper tiers where quality holds. Look up limits from the Models API, and keep the model ID in one place.
