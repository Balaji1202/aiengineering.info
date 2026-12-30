importance: 4

---

# Which steps are safe to retry?

A Larkspur worker handles a damaged-item ticket in four steps:

1. Ask the model to classify the ticket and extract the order ID.
2. Create a free return label with the shipping provider's API.
3. Send the customer an email with the label.
4. Ask the model to write a one-line note for the support dashboard.

The worker wraps the whole function in `withRetry` from the article, with 3 attempts. Step 4 fails with an `OverloadedError` after the SDK's own retries.

What happens to the customer? Which steps are safe to retry, and how would you change the design?
