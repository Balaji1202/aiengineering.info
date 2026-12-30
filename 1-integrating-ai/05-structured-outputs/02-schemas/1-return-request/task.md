importance: 5

---

# Extract a return request

Larkspur wants to pre-fill its returns form from customer emails. Write `extract-return.ts` that uses structured outputs to turn this email into an object:

```ts
const email = `Hi, order A-10234: the oak side table arrived with a cracked leg, and the
two cushions are a different blue than the photos. I'd like my money back for both.
How long does a refund take? - Maya`;
```

The object needs:

- the order ID, if there is one;
- every item the customer wants to return, each with a reason: `damaged`, `defective`, `wrong_item`, `changed_mind` or `other`;
- the resolution they want: `refund`, `replacement` or `undecided`;
- any direct question they ask, so an agent can answer it.

Use a Zod schema and `client.messages.parse()`, and make sure your code never uses a cut-off or refused reply.
