importance: 4

---

# Measure the noise directly

The `1 / sqrt(cases × reps)` rule is an estimate. You can also measure the noise: run the eval twice on the **same** code, and every difference between the two runs is noise.

Write `noise.ts` that takes two result files (rows with `id`, `status` and `scores`, several reps per case) and prints, for each metric:

- the mean pass rate of each run (averaging reps per case first),
- the difference between them,
- how many cases changed their pass rate, and which.

Run it on the baseline and a rerun of the baseline. Then use the result to judge the candidate's urgency change from the article: 94% → 92%, with E19 newly failing.
