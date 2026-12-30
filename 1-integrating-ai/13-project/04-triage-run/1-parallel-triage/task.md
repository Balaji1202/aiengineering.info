importance: 4

---

# Triage in parallel

`main.ts` triages tickets one at a time. With a few hundred tickets and two or more model calls per ticket, that's slow.

Write `src/main-parallel.ts` that triages the inbox with at most 3 tickets in flight at once, so you stay under your rate limits. Requirements:

- Print the results in the same order as `tickets.json`, whatever order they finish in.
- A ticket that fails doesn't stop the others.
- Don't add a dependency: write the concurrency limit yourself.
- Print how long the whole run took.

Test it with `--stub`.
