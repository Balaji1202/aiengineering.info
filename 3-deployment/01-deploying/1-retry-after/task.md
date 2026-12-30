importance: 4

---

# Tell the client when to come back

When a tenant is over budget, Larkspur's API should answer `429 Too Many Requests` with a `Retry-After` header (in seconds), like the Claude API does.

Change `TenantBudget.tryReserve` from the article so that it returns either `{ ok: true }` or `{ ok: false, retryAfterMs }`, where `retryAfterMs` is the time until the current window resets. Make the result a discriminated union, so callers can only read `retryAfterMs` after checking `ok`.

Also handle one edge case: a single request whose estimate is larger than the whole budget will never fit, so waiting won't help. Throw an error for it instead.

Test with a 10,000-token budget per 60-second window, passing explicit `now` values so the output doesn't depend on the clock.
