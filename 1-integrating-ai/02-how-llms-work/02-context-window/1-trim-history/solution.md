```ts
import type Anthropic from "@anthropic-ai/sdk";

// Rough estimate for a quick budget check: about 4 characters per token.
function estimateTokens(message: Anthropic.MessageParam): number {
  const text = typeof message.content === "string" ? message.content : JSON.stringify(message.content);
  return Math.ceil(text.length / 4);
}

function trimHistory(messages: Anthropic.MessageParam[], budget: number): Anthropic.MessageParam[] {
  const kept: Anthropic.MessageParam[] = [];
  let used = 0;

  // Walk backwards from the newest message, keeping whatever fits.
  for (let i = messages.length - 1; i >= 0; i--) {
    const cost = estimateTokens(messages[i]);
    if (used + cost > budget) {
      break;
    }
    kept.unshift(messages[i]);
    used += cost;
  }

  // The conversation must start with a user message.
  while (kept.length > 0 && kept[0].role !== "user") {
    kept.shift();
  }
  return kept;
}

const trimmed = trimHistory(history, 50);
console.log(trimmed.map((m) => m.content));
```

```
[
  'Sure, attached. Also, can it arrive before Saturday?',
  'Thanks for the photo. Replacements usually ship within 2 days; delivery takes 3-7 business days.',
  'OK, please go ahead.'
]
```

The trimmed conversation is valid, but look at what's gone: the order number and the fact that the table leg is cracked. "OK, please go ahead" is now ambiguous. Go ahead with what, for which order?

That's the general weakness of dropping old turns: important facts are often stated once, early. Two common fixes, covered in [Keeping context small](info:small-context):

- Replace dropped turns with a short **summary** ("Customer Maya, order A-10234, cracked table leg, replacement agreed").
- Keep the facts that matter in your own **task state** (order ID, issue, agreed action) and put them in the system prompt on every call, instead of hoping they survive in the history.

The character-based estimate is fine for a quick budget check; when exact numbers matter, use `client.messages.countTokens` ([Tokens](info:tokens)).
