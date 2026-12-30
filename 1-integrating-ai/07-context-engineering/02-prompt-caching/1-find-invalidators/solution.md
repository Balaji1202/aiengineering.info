There are four invalidators, in render order:

1. **The tool list varies per user.** Tools render first, so customers with and without refund rights have different prefixes from the very first byte. Tools also come from `Object.values(allTools)`, whose order depends on how `allTools` was built.
2. **The system prompt starts with a timestamp** accurate to the millisecond. No two requests ever share a system prompt, even within one conversation.
3. **The user's name is in the system prompt**, so even without the timestamp, there would be one prefix per customer.
4. **The model depends on the tier.** Caches belong to a model, so "plus" and "standard" customers can never share entries. That may be a deliberate product decision, but it's a cost to know about.

A rewrite with one shared prefix:

```ts
const SYSTEM = `You are a support assistant for Larkspur Home. Answer using the handbook below.

<handbook>
${handbook}
</handbook>`;

const TOOLS = Object.values(allTools).sort((a, b) => a.name.localeCompare(b.name));
const MODEL = "claude-opus-5-6";

export async function answer(session: Session, history: Anthropic.MessageParam[]) {
  return client.messages.create({
    model: MODEL,
    max_tokens: 4000,
    system: SYSTEM,
    tools: TOOLS,
    messages: history,   // the first user message carries the date and the customer's name
    cache_control: { type: "ephemeral" },
  });
}

export function runTool(session: Session, name: string): string {
  if (name === "issue_refund" && !session.canRefund) {
    return "This customer's account can't receive refunds through chat. Offer to escalate to a person.";
  }
  return "...";
}
```

- Tools, system prompt and model are module-level constants: identical bytes for every request. Sorting tools by name makes the order deterministic.
- The date (to the day, which is all a return-window check needs) and the customer's name move into the first user message, after the shared prefix.
- The refund permission moves from "the tool isn't there" to "the tool refuses". `runTool` checks the session, not anything the model says, and returns its message as an `is_error` result. This is also more robust: the rule is enforced by code, whatever the model tries. See [Least privilege](info:least-privilege).
- The tier-based model choice is gone. If cheaper models for some customers matter, route whole conversations to a model at the start rather than per request, and accept that the two groups have separate caches.

To confirm the fix, send two requests from two different customers and check that the second one's `cache_read_input_tokens` covers the tools, system prompt and handbook.
