importance: 4

---

# Does the SDK retry for you?

The SDK retries a 429 automatically ([Errors, rate limits and retries](info:api-errors)). Write tests that show it, using `fakeClient` with `maxRetries: 2`:

1. The first reply is a 429 `rate_limit_error`, the second a normal `shipping` answer. `classifyTicket` should return `"shipping"`, and exactly two requests should have been sent.
2. Three 429 replies in a row. `classifyTicket` should reject with an error whose `status` is `429`, after three requests.

Keep the tests fast: they shouldn't wait for the SDK's default backoff.
