importance: 3

---

# When the router answers off-list

The router in the article maps any unexpected reply to `other`. That's safe, but a reply like `Shipping.` (capitalized, with a period) is a perfectly clear answer, and `Returns / billing` deserves a second chance.

Write `route(email, classify)` that:

- accepts answers that match a category after trimming, lowercasing and dropping a trailing period or exclamation mark,
- otherwise asks once more, telling the classifier what was wrong with its answer,
- falls back to `other` and logs a warning if the second answer is still unusable,
- returns the category and the number of attempts.

Inject `classify` so you can test with scripted answers.
