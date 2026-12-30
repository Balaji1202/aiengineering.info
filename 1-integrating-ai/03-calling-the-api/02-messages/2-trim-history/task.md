importance: 3

---

# Keep the last few turns

A long chat gets expensive. One simple fix is to send only the most recent turns.

Write a function `lastTurns(messages, maxTurns)` that returns at most the last `maxTurns` user/assistant pairs from a history, and always returns a list that starts with a `user` message (the API rejects anything else).

```ts
const history: Anthropic.MessageParam[] = [
  { role: "user", content: "Hi" },
  { role: "assistant", content: "Hello! How can I help?" },
  { role: "user", content: "Where is order A-10234?" },
  { role: "assistant", content: "It shipped on Monday." },
  { role: "user", content: "When will it arrive?" },
];

console.log(lastTurns(history, 2).map((m) => m.role).join(", "));   // user, assistant, user
console.log(lastTurns(history, 1).map((m) => m.role).join(", "));   // user
```

What does the model lose when you trim like this?
