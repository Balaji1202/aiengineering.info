importance: 3

---

# Does it fit?

Larkspur keeps its policies as markdown files in a `docs/` folder. Write `fits.ts` that:

1. reads every `.md` file in `docs/` (next to the script),
2. wraps each in `<document name="...">` tags and joins them,
3. counts the tokens with the API,
4. prints the count and a recommendation: put everything in the prompt if it's within a budget of 50,000 tokens, otherwise use retrieval.

Why count tokens with the API instead of estimating from the character count?
