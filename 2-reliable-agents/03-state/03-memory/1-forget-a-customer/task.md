importance: 4

---

# Forget a customer, and forget old facts

Add two functions to the article's memory store:

1. `forgetCustomer(db, customerEmail)` deletes every fact about a customer and returns how many were deleted. Larkspur calls it when a customer asks for their data to be deleted.
2. `recallRecentFacts(db, customerEmail, maxAgeDays, limit = 10)` works like `recallFacts`, but ignores facts older than `maxAgeDays`.

Test both: a fact from 400 days ago should not be recalled with `maxAgeDays = 365`, and after `forgetCustomer`, `recallFacts` should return an empty list.
