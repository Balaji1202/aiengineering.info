# Errors, rate limits and retries

A model API is a remote service, and remote services fail. Your key gets revoked, you send too many requests in a minute, the network drops, the service is overloaded during a traffic spike. On top of that, a request can succeed at the HTTP level and still not give you a usable answer.

In this article we sort failures into kinds, see which ones the SDK already handles for you, and decide what your code should do about the rest.

## Two kinds of failure

Keep these apart from the start:

1. **The request failed.** The API returned an error status (4xx or 5xx), or there was no response at all. The SDK throws an exception.
2. **The request succeeded, but the answer isn't usable.** The status is 200 and you get a `Message`, but `stop_reason` says it was cut off (`max_tokens`) or refused (`refusal`). Nothing is thrown.

The second kind is easy to miss because no exception reminds you. [Your first request](info:first-request) showed why you check `stop_reason`; this article covers both kinds.

## Status codes

When a request fails, the API returns an HTTP status and a JSON body:

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "max_tokens: Field required"
  },
  "request_id": "req_011CSHoEeqs5C35K2UUqR7Fy"
}
```

The status tells you who has to act:

| Status | `error.type` | Usual cause | Retry? |
|---|---|---|---|
| 400 | `invalid_request_error` | Something in your request is wrong: a missing field, a bad parameter, a prompt longer than the context window. | No. Fix the request. |
| 401 | `authentication_error` | Missing, wrong or revoked API key. | No. |
| 402 | `billing_error` | A billing or payment problem. | No. |
| 403 | `permission_error` | Your key isn't allowed to do this. | No. |
| 404 | `not_found_error` | Unknown endpoint, or a model ID that's misspelled or not available to you. | No. |
| 413 | `request_too_large` | The request body is too big, often because of large images. | No. Send less. |
| 429 | `rate_limit_error` | Too many requests or tokens per minute, or a spend limit reached. | Yes, after waiting. |
| 500 | `api_error` | Something went wrong on the service side. | Yes. |
| 529 | `overloaded_error` | The service is temporarily overloaded. | Yes, after waiting. |

The rule of thumb is the same as for any HTTP API. A **4xx** means *your request* is the problem and sending it again gives the same result. The exception is 429, which means "not now". A **5xx** means the *service* had a problem, and the same request may work a moment later.

```warn header="Don't parse error messages"
The `message` text is for people. It can change at any time. In code, branch on the status, the error class or `error.type`, never on the wording of the message.
```

## Error classes in the SDK

The SDK turns each status into its own exception class, all under `Anthropic`. They form a hierarchy:

- `Anthropic.APIError`: the base class for everything below.
  - `Anthropic.BadRequestError` (400), `AuthenticationError` (401), `PermissionDeniedError` (403), `NotFoundError` (404), `ContentTooLargeError` (413), `RateLimitError` (429), and more.
  - `Anthropic.InternalServerError` (any status 500 or above), with subclasses such as `OverloadedError` (529) and `GatewayTimeoutError` (504).
  - `Anthropic.APIConnectionError`: no response at all (network failure, DNS, connection reset). Its subclass `APIConnectionTimeoutError` means the request timed out.

Because subclasses are also instances of their parents, check from the **most specific class to the most general**; otherwise the general check matches first and the specific one never runs:

```ts
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

async function summarize(email: string): Promise<string | null> {
  try {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 1000,
      messages: [{ role: "user", content: `Summarize this support email in one sentence:\n\n${email}` }],
    });

    if (response.stop_reason !== "end_turn") {
      console.warn(`Unusable answer (stop_reason=${response.stop_reason}), request ${response._request_id}`);
      return null;
    }
    return response.content
      .filter((block) => block.type === "text")
      .map((block) => block.text)
      .join("");
  } catch (err) {
    if (err instanceof Anthropic.BadRequestError) {
      // 400: our request is wrong. Retrying won't help; fix the code.
      console.error(`Bad request (${err.requestID}): ${err.message}`);
      throw err;
    } else if (err instanceof Anthropic.AuthenticationError) {
      // 401: missing or revoked key. Page someone.
      console.error("Authentication failed: check ANTHROPIC_API_KEY");
      throw err;
    } else if (err instanceof Anthropic.RateLimitError) {
      // 429: still rate limited after the SDK's retries. Try again later.
      console.error(`Rate limited; retry after ${err.headers.get("retry-after")} s`);
      return null;
    } else if (err instanceof Anthropic.InternalServerError) {
      // 5xx, including 529 overloaded: still failing after the SDK's retries.
      console.error(`Service error ${err.status} (${err.requestID})`);
      return null;
    } else if (err instanceof Anthropic.APIConnectionError) {
      // No response at all: network down, DNS, timeout.
      console.error(`Connection failed: ${err.message}`);
      return null;
    } else if (err instanceof Anthropic.APIError) {
      // Any other API error.
      console.error(`API error ${err.status} (${err.requestID}): ${err.message}`);
      throw err;
    }
    throw err;   // not an API error at all: a bug in our code
  }
}
```

In TypeScript, `catch (err)` gives you `unknown`, so `instanceof` is also what narrows the type: inside each branch you can use `err.status`, `err.headers` and `err.requestID`.

Notice the design choice: errors that mean "our code or configuration is broken" are rethrown, so they fail loudly. Errors that mean "try again later" return `null`, so the caller can queue the ticket for another attempt. What's right for your app depends on the caller, but every error type should be a decision, not an accident.

```smart header="Error codes"
Some errors carry a more precise code, `err.errorCode`. For example, a 429 whose code is `enforced_spend_limit_reached` means you hit your organization's spend limit, not a per-minute rate limit, so waiting a few seconds won't help. Not every error has a code; fall back to the class or the status.
```

## The SDK already retries

Before you write a retry loop, know that the SDK has one built in. By default it retries a failed request **2 times**, with exponential backoff, for:

- connection errors,
- 408 (request timeout), 409 (conflict), 429 (rate limited),
- any 5xx, including 529 (overloaded).

When the response carries a `retry-after` header, the SDK waits as long as it says. So an exception that reaches your code means the SDK already tried and gave up, or the error wasn't worth retrying.

You can change the number of retries and the timeout for the whole client, or for a single request as a second argument:

```ts
import Anthropic from "@anthropic-ai/sdk";

// For the whole client:
const client = new Anthropic({
  maxRetries: 4,         // default 2
  timeout: 60 * 1000,    // milliseconds; default 10 minutes
});

// Or for one request, as the second argument:
const response = await client.messages.create(
  {
    model: "claude-opus-5-6",
    max_tokens: 200,
    messages: [{ role: "user", content: "Classify: 'Where is my order?'" }],
  },
  { maxRetries: 0, timeout: 20 * 1000 },
);
```

```warn header="Timeouts are in milliseconds"
`timeout: 60` is 60 milliseconds, not 60 seconds. Every request would time out. Write `60 * 1000` so the unit is obvious.
```

The 10-minute default timeout is long on purpose: a request with a big `max_tokens` can legitimately take minutes. For a short classification behind a web request, a much shorter timeout makes sense. Remember that each retry gets its own timeout, so the worst case is roughly `timeout × (maxRetries + 1)` plus the waits between attempts. [Timeouts and partial failure](info:timeouts-partial-failure) goes deeper.

```warn header="Don't wrap the SDK in another retry loop"
A loop of 3 attempts around a client that retries 2 times makes up to 9 requests per call. Under a rate limit, that makes things worse. To retry more, raise `maxRetries`.
```

## Rate limits

Your organization has limits on requests per minute and on input and output tokens per minute, per model. They rise as your usage tier grows; the Console shows your current limits.

Each response includes headers that tell you where you stand, such as `anthropic-ratelimit-requests-remaining` and `anthropic-ratelimit-tokens-remaining`. Most apps never read them; the SDK's retries handle occasional 429s. If you see many 429s, retrying harder won't help. Instead:

- send fewer tokens (shorter prompts, [prompt caching](info:prompt-caching));
- spread the work out with a queue that limits concurrency;
- move bulk work that doesn't need an immediate answer to batch processing (see [Long-running tasks](info:long-running-tasks));
- ask for higher limits.

## Request IDs

Every response has a request ID. Log it. When you report a problem to the provider, or when you dig through your own logs to find out why one customer got a strange answer, it's the key that ties everything together.

```ts
console.log(response._request_id);   // req_011CSHoEeqs5C35K2UUqR7Fy
```

On errors it's `err.requestID`. [Logging](info:logging) builds this into a habit.

## When the answer isn't usable

Back to the second kind of failure: a 200 response with a bad `stop_reason`.

- **`max_tokens`**: the answer was cut off. Raise `max_tokens` or ask for less. Don't use the partial output as if it were complete.
- **`refusal`**: the model declined, for safety reasons. The response includes `stop_details` with a `category` and sometimes an `explanation`. Don't show partial content; fall back to a safe default, such as routing the ticket to a human.

```ts
if (response.stop_reason === "refusal") {
  console.warn(`Refused: category=${response.stop_details?.category}`);
  // Don't show partial content; fall back to a human or a safe default.
}
```

Refusals are rare for ordinary business tasks, but they happen, and code that assumes there's always a text block will crash on one. [Fallbacks](info:fallbacks) covers what to fall back to.

## When to write your own retry

The SDK retries one HTTP request. Sometimes you need to retry a larger **step**: call the model, parse its answer, validate it. If the answer is well-formed HTTP but bad data, for example invalid JSON, no SDK retry will notice. Here's a small helper with exponential backoff and jitter (random spread, so many clients don't retry at the same instant):

```ts
type RetryOptions = { attempts: number; baseDelayMs: number; maxDelayMs: number };

function backoffDelay(attempt: number, { baseDelayMs, maxDelayMs }: RetryOptions): number {
  const exponential = Math.min(maxDelayMs, baseDelayMs * 2 ** attempt);
  return Math.random() * exponential;   // "full jitter"
}

export async function withRetry<T>(
  step: () => Promise<T>,
  isRetryable: (err: unknown) => boolean,
  options: RetryOptions = { attempts: 3, baseDelayMs: 500, maxDelayMs: 8000 },
): Promise<T> {
  for (let attempt = 0; ; attempt++) {
    try {
      return await step();
    } catch (err) {
      if (attempt + 1 >= options.attempts || !isRetryable(err)) throw err;
      const delay = backoffDelay(attempt, options);
      console.log(`attempt ${attempt + 1} failed (${(err as Error).message}); retrying in ${Math.round(delay)} ms`);
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
}
```

Try it with a step that fails twice, then succeeds:

```ts
let calls = 0;
async function flakyStep(): Promise<string> {
  calls++;
  if (calls < 3) throw new Error("answer was not valid JSON");
  return "{\"category\":\"returns\"}";
}

const result = await withRetry(flakyStep, () => true);
console.log(`result: ${result} after ${calls} calls`);
```

```
attempt 1 failed (answer was not valid JSON); retrying in 167 ms
attempt 2 failed (answer was not valid JSON); retrying in 386 ms
result: {"category":"returns"} after 3 calls
```

The delays are random, so yours will differ. [Output repair](info:output-repair) shows a smarter retry for bad output: send the validation error back to the model.

Before you retry any step, ask one question: **does it have side effects?** Retrying a model call is safe; the worst case is paying twice. Retrying a step that *also* sent an email or issued a refund can do it twice. The model call failed after the refund went through, you retry, and the customer gets two refunds. Steps with side effects need to be **idempotent**: running them twice must have the same effect as running them once. [Idempotency](info:idempotency) shows how.

```smart header="Other providers"
Every major provider uses the same HTTP conventions: 429 for rate limits, 5xx for service errors, a `retry-after` header, and SDKs with built-in retries. Class names and the overload status differ (529 is specific to Anthropic; others usually send 503). The decisions in this article carry over unchanged.
```

## Summary

- Two kinds of failure: the request throws (error status, no connection), or it returns 200 with an unusable `stop_reason` (`max_tokens`, `refusal`).
- 4xx means fix your request (except 429: wait). 5xx and 529 mean the service had a problem; try again later.
- The SDK throws one class per status. Check from most specific to `Anthropic.APIError`; branch on classes or `error.type`, never on messages.
- The SDK already retries connection errors, 408, 409, 429 and 5xx twice, honoring `retry-after`. Tune `maxRetries` and `timeout` (milliseconds) instead of adding a loop.
- Log request IDs: `response._request_id` and `err.requestID`.
- Write your own retry only around larger steps, such as call-and-validate, and never retry side effects that aren't idempotent.
