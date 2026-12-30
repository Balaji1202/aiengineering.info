importance: 4

---

# Redact tickets before they enter the eval set

Write `makeRedactor()`, which returns a function that replaces personal data in ticket text:

- email addresses become `customer1@example.com`, `customer2@example.com`, and so on. The same address (in any letter case) must always get the same placeholder, so cases about one customer still line up with their orders;
- card numbers (13 to 16 digits, possibly with spaces or dashes) become `<card-number>`;
- US phone numbers become `<phone>`;
- simple street addresses like "42 Elm Street" become `<street-address>`.

Order IDs like `A-10234` must survive: the eval needs them.

Test it on:

```ts
const tickets = [
  "From maya.chen@gmail.com: my table arrived broken. Call me at (415) 555-0134.",
  "Ship the replacement to 42 Elm Street instead. Card was 4111 1111 1111 1111.",
  "Following up from MAYA.CHEN@gmail.com about A-10234.",
];
```
