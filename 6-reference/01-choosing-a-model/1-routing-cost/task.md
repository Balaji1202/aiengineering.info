importance: 4

---

# Is routing worth it?

Larkspur gets 10,000 tickets a day. Two plans:

- **Plan A**: Opus classifies every ticket (about 600 input and 50 output tokens), then drafts a reply for every ticket (about 2,000 input and 400 output tokens).
- **Plan B**: Haiku classifies every ticket (same token counts). Only the 30% of tickets that need a written reply go to Opus for a draft.

Using the prices from the article, write `routing.ts` that prints the daily cost of each plan. Then: what would you need to check before switching to Plan B?
