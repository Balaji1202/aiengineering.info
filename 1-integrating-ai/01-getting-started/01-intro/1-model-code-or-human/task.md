importance: 3

---

# Model, code, or human?

A Larkspur customer writes: "My oak side table from order A-10234 arrived with a cracked leg. I'd like my money back." Handling it involves these steps:

1. Work out what the customer wants (a refund, because of damage).
2. Find the order ID in the email.
3. Load the order from the database.
4. Check that the order was delivered less than 30 days ago.
5. Decide whether the refund needs approval (it's over $100).
6. Approve the $189 refund.
7. Write a friendly reply to the customer.
8. Send the refund to the payment provider.

For each step, who should do it: the **model**, ordinary **code**, or a **human**? Give a short reason for each. There's no need to write any code yet.
