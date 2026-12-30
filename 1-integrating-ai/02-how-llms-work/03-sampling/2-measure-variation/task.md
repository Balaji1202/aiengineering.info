importance: 3

---

# Measure the variation

You can't make a current Claude model deterministic with a setting, but you can measure how consistent it is on a given input.

Write a script that classifies this email 10 times with the prompt from the task in [Your first request](info:first-request) (categories `shipping`, `returns`, `billing`, `other`), and prints how many times each answer came back:

```ts
const email = "The lamp I bought arrived fine, but the shade is a different color than the photo. What can I do?";
```

If the answers are split, what would you change first?
