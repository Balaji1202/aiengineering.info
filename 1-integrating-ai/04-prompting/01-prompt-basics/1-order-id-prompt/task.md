importance: 5

---

# A prompt for order IDs

The triage pipeline needs the order ID from each email, so it can look the order up. A colleague wrote this:

```ts
const prompt = `What is the order ID in this email? ${email}`;
```

Customers write order IDs in many ways: `A-10234`, `a10234`, `order #10234`. Some emails have no order ID at all, and some contain other numbers, such as phone numbers.

Write `extractOrderId(email)` with a better prompt, using the techniques from the article. It should return the ID in the form `A-12345`, or `null` when there's none.

```ts
console.log(await extractOrderId("Where is order #10234? It's been two weeks."));   // A-10234
console.log(await extractOrderId("Do you deliver to Alaska?"));                      // null
```
