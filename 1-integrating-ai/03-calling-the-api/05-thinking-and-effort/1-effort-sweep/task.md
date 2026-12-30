importance: 4

---

# Pick an effort level for the classifier

Larkspur's ticket classifier (from [Your first request](info:first-request)) will run on every incoming email, thousands a day.

Write `sweep.ts` that runs these five tickets at effort `low` and `medium`, and prints for each level: how many answers were correct, the total output tokens, and the total time.

```ts
const tickets = [
  { email: "My sofa was supposed to arrive last Tuesday. Where is it?", expected: "shipping" },
  { email: "I was charged twice for order A-10871.", expected: "billing" },
  { email: "The lamp I got doesn't match my room. How do I send it back?", expected: "returns" },
  { email: "Do you sell gift cards?", expected: "other" },
  { email: "The mirror arrived shattered. I want my money back.", expected: "returns" },
];
```

Which level would you choose, and what would make you more confident in that choice?
