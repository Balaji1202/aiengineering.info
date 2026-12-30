importance: 4

---

# Trim the history

Write `trimHistory(messages, budget)` that keeps the **newest** messages of a conversation whose combined size fits within `budget` tokens, and drops older ones.

- For this exercise, estimate a message's size as its text length divided by 4, rounded up.
- The API requires the first message to have the `user` role. Make sure the result starts with one.

Test it on this conversation with a budget of 50:

```ts
const history: Anthropic.MessageParam[] = [
  { role: "user", content: "Hi, my order A-10234 arrived with a cracked table leg." },
  { role: "assistant", content: "I'm sorry to hear that! I can arrange a replacement. Could you send a photo of the damage?" },
  { role: "user", content: "Sure, attached. Also, can it arrive before Saturday?" },
  { role: "assistant", content: "Thanks for the photo. Replacements usually ship within 2 days; delivery takes 3-7 business days." },
  { role: "user", content: "OK, please go ahead." },
];
```

Then look at what was dropped. What problem does that create?
