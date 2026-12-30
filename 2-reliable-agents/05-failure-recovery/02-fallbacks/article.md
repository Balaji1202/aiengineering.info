# Fallbacks

The SDK retries a failed call a couple of times, and most of the time that's enough. But sometimes the model you call is overloaded for minutes, or it declines a request, or the whole provider is down. A **fallback** is a plan for what your system does then: try another model, give a simpler answer, or hand the work to a person, instead of showing the customer an error.

This article covers three kinds of fallback: to another model when calls fail, to another model when a request is refused, and to a degraded mode when no model is available.

## Fallback models for failed calls

When a call to `claude-opus-5-6` keeps failing with `529 overloaded` after the SDK's own retries, a smaller model often still has capacity. A fallback chain tries the models in order:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const MODELS = ["claude-opus-5-6", "claude-sonnet-5-6"];   // primary first

type Params = Omit<Anthropic.MessageCreateParamsNonStreaming, "model">;

function isWorthFallingBack(err: unknown) {
  return (
    err instanceof Anthropic.OverloadedError ||        // 529
    err instanceof Anthropic.InternalServerError ||    // other 5xx
    err instanceof Anthropic.APIConnectionError        // network, incl. timeouts
  );
}

async function createWithFallback(params: Params) {
  let lastError: unknown;
  for (const model of MODELS) {
    try {
      const response = await client.messages.create({ ...params, model });
      console.log(`served by ${response.model}`);
      return response;
    } catch (err) {
      if (!isWorthFallingBack(err)) throw err;   // a 400 fails on every model
      console.log(`${model} failed (${(err as Error).constructor.name}), trying the next model`);
      lastError = err;
    }
  }
  throw lastError;
}
```

With the primary overloaded, a typical run logs:

```
claude-opus-5-6 failed (OverloadedError), trying the next model
served by claude-sonnet-5-6
```

Some points about this design:

- **Only fall back on errors another model could fix.** A 400 (bad request) or 401 (bad credentials) fails the same way on every model, so falling back only hides the bug. `OverloadedError` is a subclass of `InternalServerError`, and `APIConnectionTimeoutError` of `APIConnectionError`, so the checks above cover them.
- **A 429 needs thought.** Rate limits are set per model, so a different model may have room. But a 429 usually means your traffic is above your limits, and moving it to another model only moves the problem. Treat sustained 429s as a capacity issue ([Cost](info:cost) and [Deploying](info:deploying) cover budgets).
- **The SDK has already retried.** By the time `createWithFallback` sees an error, the SDK has made up to three attempts. Lower `maxRetries` on the primary if you'd rather fail over sooner.
- **Log which model served.** Quality can differ between models, and you'll want to see in [traces](info:tracing) how much traffic went to the fallback.

### The fallback model is a different model

A fallback model is not a spare copy of the primary. Before you put one in production, run your [eval suite](info:regression-testing) against it. A prompt tuned on Opus may need changes to work as well on Sonnet or Haiku, and some tasks may not work well enough at all; for those, a degraded mode (below) is better than a worse answer.

Two more costs appear when you switch models in the middle of a conversation:

- **The prompt cache is per model.** The first call on the fallback model pays full price for the whole prefix ([Prompt caching](info:prompt-caching)).
- **Thinking blocks don't always carry over.** A model can only use the earlier reasoning of models that can read its thinking blocks; the others continue without it. For example, Claude Sonnet 5.6 doesn't read Claude Opus 5.6's thinking blocks. Switching between conversations, not inside one, avoids both problems.

## Refusal fallbacks

A failed call throws an error. A refused call doesn't: the API returns HTTP 200 with `stop_reason: "refusal"`. Current Claude models run safety classifiers on requests, and these can decline a request in some sensitive areas, such as some cybersecurity or biology topics. They sometimes decline legitimate work by mistake. The refusal can come before any output (empty `content`) or partway through (partial `content`). [Errors, rate limits and retries](info:api-errors) showed the basic rule: check `stop_reason` before you read `content`.

```ts
const response = await client.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 4000,
  messages: [{ role: "user", content: "Draft a reply to ticket T-5512." }],
});

if (response.stop_reason === "refusal") {
  console.log(response.stop_details?.category, response.stop_details?.explanation);
}
```

`stop_details` says which policy category triggered the refusal, but it's informational and can be `null`. Branch on `stop_reason`, never on `stop_details`.

Don't simply resend the same request to the same model: it will most likely be refused again. Instead, the API can re-run a declined request on another model for you, inside the same call. This is a beta feature called **server-side fallbacks**, and it's opt-in:

```ts
const response = await client.beta.messages.create({
  model: "claude-opus-5-6",
  max_tokens: 4000,
  betas: ["server-side-fallback-2026-07-01"],
  fallbacks: "default",
  messages,
});

if (response.stop_reason === "refusal") {
  // Every model in the chain declined. Don't use any partial content.
  const details = response.stop_details;
  const category = details?.type === "refusal" ? details.category : null;
  console.log("Refused:", category ?? "no category");
} else {
  const fallbackRan = (response.usage.iterations ?? []).some(
    (entry) => entry.type === "fallback_message",
  );
  if (fallbackRan) {
    console.log(`Served by fallback model ${response.model}`);   // log it; count it
  }
}
```

What to know about it:

- `fallbacks: "default"` lets the API pick the fallback model by the refusal's category. You can also name models yourself, `fallbacks: [{ model: "..." }]`, but only from the list the requested model allows; the docs and the Models API list them.
- It triggers **only on policy refusals**. Rate limits, overloads and server errors come back as usual, so you still need the error-based chain above.
- A `stop_reason: "refusal"` on the final response means the whole chain refused.
- To see if a fallback model answered, look for a `fallback_message` entry in `usage.iterations`; `response.model` names the model that produced the message. A `fallback` content block also marks each point where one model handed over to the next.
- Availability differs: it's not on the Batches API, and not on every model or cloud platform (on some, the SDK offers a client-side middleware instead). Check the [refusals and fallback docs](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback) for the current list, and for how refused and fallback attempts are billed.

```warn header="A refusal is a signal, too"
If refusals are rare and land on genuinely odd requests, a fallback is the right fix. If your Larkspur support agent sees refusals on ordinary tickets, look at the tickets first: an injected instruction in a customer's email ([Prompt injection](info:prompt-injection)) can steer the model into territory that gets declined. Count refusals per category in your metrics.
```

## Degraded modes

Sometimes no model will do: the provider has an outage, or your monthly spend limit is reached. A **degraded mode** is a simpler way to keep the business running. Pick it per feature, by asking what the customer needs most when the smart path is gone:

| Feature | Degraded mode |
|---|---|
| Ticket triage | Rules-based routing, then a human checks |
| Draft reply for a support agent | No draft; the agent writes the reply |
| Customer chat | "We've received your message and will reply by email within a day." |
| Return-window question | A cached, approved answer |

Here's the triage pipeline from [Project 1](info:triage-build) with a keyword fallback. The model function is passed in, so you can run it with a stub that fails the way the API does during an outage:

```ts
type Ticket = { id: string; from: string; subject: string; body: string; receivedAt: string };
type Queue = "shipping" | "returns" | "billing" | "other";
type Triage = { queue: Queue; source: "model" | "rules" };

function classifyByRules(ticket: Ticket): Triage {
  const text = `${ticket.subject} ${ticket.body}`.toLowerCase();
  if (/refund|return|damaged|broken|cracked/.test(text)) return { queue: "returns", source: "rules" };
  if (/charged|invoice|payment/.test(text)) return { queue: "billing", source: "rules" };
  if (/tracking|delivery|shipped|arrive/.test(text)) return { queue: "shipping", source: "rules" };
  return { queue: "other", source: "rules" };
}

async function triage(ticket: Ticket, classifyWithModel: (t: Ticket) => Promise<Queue>): Promise<Triage> {
  try {
    return { queue: await classifyWithModel(ticket), source: "model" };
  } catch (err) {
    console.warn(`model unavailable, using rules: ${(err as Error).message}`);
    return classifyByRules(ticket);
  }
}

// A stub that fails the way the API does during an outage.
const modelDown = async (): Promise<Queue> => {
  throw new Error("529 overloaded on every model");
};

const ticket: Ticket = {
  id: "T-5512",
  from: "maya.chen@example.com",
  subject: "Cracked table leg",
  body: "My oak side table (order A-10234) arrived with a cracked leg.",
  receivedAt: "2026-12-01T09:30:00Z",
};

console.log(await triage(ticket, modelDown));
```

```
model unavailable, using rules: 529 overloaded on every model
{ queue: 'returns', source: 'rules' }
```

The rules are crude, and that's fine: they only need to be better than nothing for an hour. The `source` field matters more than the rules. It tells the human reviewer that this ticket wasn't classified the usual way, and it lets you measure how often the fallback runs. You can even score the rules with the same [eval set](info:first-eval) as the model, to know how much worse the degraded mode is.

### Cached answers

For questions that don't depend on who asks, such as "how long do I have to return something?", you can serve an answer that was generated earlier and approved by a person. Key the cache by the question's intent, not by the exact text, and store the policy version with each answer so a policy change invalidates it.

```warn header="Never cache personal answers across customers"
"Your refund of $89 for order A-10234 was issued" must never be served to another customer. Cache only generic answers, and keep anything that mentions an order, a name or an amount out of a shared cache.
```

## Summary

- Fall back to another model only on errors another model could fix: overloads, 5xx and connection errors, after the SDK's retries.
- A fallback model is a different model: evaluate it, log when it serves, and expect a cold prompt cache.
- A refusal is a 200 with `stop_reason: "refusal"`. Don't resend the same request to the same model; opt in to server-side `fallbacks` to re-run it on another model in the same call.
- Server-side fallbacks trigger only on policy refusals; a refusal on the final response means the whole chain declined.
- When no model is available, switch to a degraded mode chosen per feature: rules, a human, a holding message, or a cached generic answer. Mark results that came from the fallback path.
