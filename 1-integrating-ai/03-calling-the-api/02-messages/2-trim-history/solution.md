```ts
import type Anthropic from "@anthropic-ai/sdk";

function lastTurns(messages: Anthropic.MessageParam[], maxTurns: number): Anthropic.MessageParam[] {
  const kept = messages.slice(-maxTurns * 2);
  // The first message must be from the user.
  while (kept.length > 0 && kept[0].role !== "user") {
    kept.shift();
  }
  return kept;
}

const history: Anthropic.MessageParam[] = [
  { role: "user", content: "Hi" },
  { role: "assistant", content: "Hello! How can I help?" },
  { role: "user", content: "Where is order A-10234?" },
  { role: "assistant", content: "It shipped on Monday." },
  { role: "user", content: "When will it arrive?" },
];

console.log(lastTurns(history, 2).map((m) => m.role).join(", "));
console.log(lastTurns(history, 1).map((m) => m.role).join(", "));
```

Output:

```
user, assistant, user
user
```

Taking the last `maxTurns * 2` messages can leave an `assistant` message at the front, so we drop messages from the front until a `user` message leads.

The model loses everything that was trimmed. If the customer gave their order number in the first message, a trimmed request no longer contains it, and the model may ask again or, worse, guess. Trimming is fine for small talk and risky for facts the task depends on. Important facts belong in your own task state, sent on every request; see [Keeping context small](info:small-context) and [Conversation vs task state](info:conversation-vs-task-state).
