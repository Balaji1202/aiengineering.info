importance: 5

---

# A shipping-estimate tool

Customers often ask "how long will delivery take?". Add a `get_shipping_estimate` tool to `larkspur-orders`:

- Input: a two-letter country code, such as `US`.
- Output: `minBusinessDays` and `maxBusinessDays`, as structured content with an output schema.
- Larkspur ships within the US only, in 3–7 business days. For any other country, return a tool error that tells the model what to say to the customer.

Check it with `client.ts`: call it with `US`, `CA` and `Canada`, and print the results.
