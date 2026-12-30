importance: 5

---

# Choose the key

Suggest an idempotency key for each operation, or say why it doesn't need one:

1. Issuing the refund for return task `R-2207`.
2. Looking up order `A-10234`.
3. Sending Maya the "your refund is on its way" email for `R-2207`.
4. Sending Maya a reminder every 3 days until she ships the item back.
5. Creating a return task when Larkspur's ticket system calls `POST /returns` for ticket `T-5512`.
6. A teammate's proposal for the refund: `` `refund-${orderId}-${Date.now()}` ``.
