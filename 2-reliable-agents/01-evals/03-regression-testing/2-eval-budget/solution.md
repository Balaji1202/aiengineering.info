Per case and rep: $0.036 + $0.007 = $0.043. One full run: 100 cases × 3 reps = 300 runs.

**1. Current cost**

```
one run:   300 × $0.043        = $12.90
PRs:       40 × $12.90         = $516
nightly:   30 × $12.90         = $387
total                          = $903 per month
```

**2. Nightly runs on Batches**

```
nightly:   30 × $12.90 × 0.5   = $193.50
total:     $516 + $193.50      = $709.50 per month
```

**3. A cheaper judge on PR runs**

```
per case and rep on PRs: $0.036 + $0.001 = $0.037
one PR run:  300 × $0.037      = $11.10
PRs:         40 × $11.10       = $444
total:       $444 + $193.50    = $637.50 per month
```

The judge was 16% of the per-case cost, so even a much cheaper judge saves at most that share of the PR budget (here 14%). The pipeline itself is the bigger number.

**4. Next steps**

- **Prompt caching** attacks the biggest number. Every case sends the same system prompts and tool definitions; if those are a large share of the input tokens, caching them cuts the pipeline cost on every call after the first.
- **Fewer cases per PR.** Run a fixed, smaller subset of cases that tend to discriminate between versions (often the flaky ones and the must-pass ones) on PRs, and the full set nightly and before releases.
- **Fewer reps** where the cases are stable: a case that passed 3 of 3 for the last month needs fewer repeats than a flaky one.

Measure after each change: the actual `usage` of the next runs, not the estimate, is the number to report.
