1. `timeout` is per attempt, and `maxRetries: 2` allows three attempts. Each attempt waits 60 seconds, and the SDK sleeps a little between attempts (exponential backoff starting at about half a second). So the call takes a bit over **3 minutes** before it throws `Anthropic.APIConnectionTimeoutError`. If the API answers with a 429 that carries a `retry-after` header, the waits between attempts can be longer still.

2. Give the request a total deadline with an `AbortSignal`, and keep the per-attempt timeout short enough that a retry still fits:

```ts
const client = new Anthropic({ timeout: 8_000, maxRetries: 1 });

async function suggestReply(conversation: Anthropic.MessageParam[]) {
  try {
    return await client.messages.create(
      { model: "claude-opus-5-6", max_tokens: 500, messages: conversation },
      { signal: AbortSignal.timeout(20_000) },   // hard limit for everything
    );
  } catch (err) {
    if (err instanceof Anthropic.APIUserAbortError || err instanceof Anthropic.APIConnectionTimeoutError) {
      return null;   // no suggestion this time; the agent keeps typing
    }
    throw err;
  }
}
```

The signal is the real guarantee: whatever the retry settings, the call stops at 20 seconds. The shorter `timeout` and `maxRetries` make better use of those 20 seconds: one slow attempt can't eat the whole budget.

For a latency-sensitive feature like this, a faster, cheaper model is also worth testing; see [Latency](info:latency).
