importance: 3

---

# Agreement beyond chance

Raw agreement can look good for a bad reason. If 90% of tickets are `damaged` and both labelers mostly write `damaged` without reading, they agree about 80% of the time by luck.

**Cohen's kappa** corrects for that:

```text
kappa = (observed agreement - agreement expected by chance) / (1 - agreement expected by chance)
```

Agreement expected by chance is the sum, over every label, of (share of A's labels that are this label) × (share of B's labels that are this label). Kappa is 1 for perfect agreement and 0 for no better than chance.

Write `cohensKappa(a: string[], b: string[]): number` and run it on Priya's and Marco's labels from the article. Then show that two labelers who label (almost) everything `damaged` get a kappa near 0 despite agreeing on nearly every case.
