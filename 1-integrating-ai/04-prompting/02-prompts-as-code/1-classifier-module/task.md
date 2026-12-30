importance: 5

---

# Move the classifier into a prompt module

The ticket classifier from [Your first request](info:first-request) has its prompt inline, and the list of categories appears twice: once in the prompt text and once in the code that checks the answer. Sooner or later someone will add a category to one and forget the other.

Create `prompts/classify.ts` that exports:

- `CLASSIFY_VERSION`, a version string;
- `CATEGORIES`, the list `shipping`, `returns`, `billing`, `other`, as the single source of truth;
- a `Category` type derived from it;
- `CLASSIFY_SYSTEM`, the system prompt, built from `CATEGORIES`;
- `classifyUser(email)`, which wraps the email in an escaped `<email>` tag;
- `parseCategory(text)`, which returns a `Category`, or `null` for anything else.

Then write `classify.test.ts` with `node:test` that checks: the prompt lists every category; the email is wrapped and escaped; `parseCategory` accepts `"billing"` and `" Returns\n"` but rejects `"Billing."` and `"refunds"`.
