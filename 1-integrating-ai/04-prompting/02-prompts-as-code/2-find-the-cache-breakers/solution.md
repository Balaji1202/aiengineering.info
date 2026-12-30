Three parts vary:

- `new Date().toISOString()` changes on every request, down to the millisecond.
- `crypto.randomUUID()` is different every time.
- `agentName` changes from agent to agent.

Why it matters:

- **Caching.** [Prompt caching](info:prompt-caching) reuses work only when the start of the prompt is byte-for-byte identical. With a timestamp in the first lines, the long policy that follows can never be reused, so you pay full price for it on every request.
- **Traceability.** The log can't tell you "which system prompt was used" when every system prompt is unique.
- **Testing.** A template with hidden time and randomness can't be checked with a simple string comparison.

A better structure keeps the system prompt fixed and moves the variable parts into the user message, after the stable content:

```ts
export const SUPPORT_SYSTEM_VERSION = "support-system-v2";

export function supportSystem(policy: string): string {
  return `You draft replies to Larkspur Home customer emails for a support agent to review.
Use only the facts in <policy>.

<policy>
${policy}
</policy>`;
}

export function supportUser(input: { agentName: string; today: string; email: string }): string {
  return `Agent: ${input.agentName}
Today: ${input.today}

<email>
${input.email}
</email>`;
}
```

The request ID doesn't belong in the prompt at all; the model has no use for it. Log it instead. And a date, not a timestamp, is usually all the model needs to reason about "within 30 days".
