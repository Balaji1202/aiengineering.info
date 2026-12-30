importance: 5

---

# Pick the fallback

For each situation in Larkspur's returns agent, say what the system should do: fall back to another model, use server-side refusal fallbacks, switch to a degraded mode, or not fall back at all (and why).

1. `client.messages.create` throws `Anthropic.OverloadedError` after the SDK's retries.
2. It throws `Anthropic.BadRequestError` with a message about an invalid tool schema.
3. The response has `stop_reason: "refusal"` on an ordinary request about a cracked table leg. The request was sent without `fallbacks`.
4. The request was sent with `fallbacks: "default"`, and the final response still has `stop_reason: "refusal"`.
5. Both `claude-opus-5-6` and `claude-sonnet-5-6` have been failing for 20 minutes.
6. It throws `Anthropic.AuthenticationError`.
