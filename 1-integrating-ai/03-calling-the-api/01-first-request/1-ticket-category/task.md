importance: 5

---

# Pick a category

Larkspur's support emails go into one of four queues: `shipping`, `returns`, `billing` or `other`.

Write `categorize.ts` that sends this email to the model and prints only the category name:

```ts
const email = "I was charged twice for order A-10871. Please refund the extra charge.";
```

Your program should print `billing`. Make sure it prints nothing misleading if the model's answer was cut off.
