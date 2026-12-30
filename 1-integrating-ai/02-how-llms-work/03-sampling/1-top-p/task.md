importance: 4

---

# Implement top-p

Write `topP(probs, p)` that takes a distribution over next tokens and returns a new distribution containing only the most likely tokens whose probabilities add up to at least `p`, rescaled so they sum to 1.

```ts
const probs = { " on": 0.44, " within": 0.27, " by": 0.16, " in": 0.09, " tomorrow": 0.04 };
```

With `p = 0.8`, which tokens survive, and with what probabilities?
