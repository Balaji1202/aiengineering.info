importance: 4

---

# A preflight check

New teammates keep getting stuck on setup. Write `preflight.ts`, a script they can run first, that:

1. Prints the Node version and exits with an error message if it's older than 24.
2. Checks that the SDK can find credentials *and* that the API accepts them, **without generating any text**.
3. Prints a specific, helpful message for each kind of failure: no credentials found, credentials rejected, and network problems.

It should never print the key itself.

Hint: `client.models.retrieve(id)` fetches information about a model, and the SDK's error classes are listed in [Errors, rate limits and retries](info:api-errors). The base class of all SDK errors is `Anthropic.AnthropicError`.
