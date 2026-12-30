In `src/model.ts`, add a second constant:

```ts
import Anthropic from "@anthropic-ai/sdk";

export const client = new Anthropic();
export const MODEL = "claude-opus-5-6";
// High-volume, well-defined step: worth testing a cheaper model. Override with CLASSIFY_MODEL.
export const CLASSIFY_MODEL = process.env.CLASSIFY_MODEL ?? MODEL;
```

In `src/classify.ts`, import `CLASSIFY_MODEL` instead of `MODEL` and pass it as `model`. In `eval/run-eval.ts`, import it and use it in the file name:

```ts
import { CLASSIFY_MODEL } from "../src/model.ts";
// ...
const outFile = `${outDir}/${PROMPT_VERSION}-${mode}-${CLASSIFY_MODEL}.jsonl`;
```

Then run the eval twice:

```bash
node eval/run-eval.ts
CLASSIFY_MODEL=claude-haiku-5-5 node eval/run-eval.ts
```

How to decide:

1. **Compare per field, not just overall.** Look at category recall per label and at the urgent tickets (task 1). A cheaper model that matches on average but misses `high` tickets fails the go-live bar.
2. **Mind the noise.** With 24 cases, a difference of one or two cases is within the interval. If the two runs are close, run each two or three times, or add cases, before concluding ([Regression testing](info:regression-testing)).
3. **Compare measured cost, not list prices.** Record `usage` from each response and multiply by each model's prices. Models can count the same text as different numbers of tokens, so per-token prices alone don't tell you the cost per ticket.
4. **Check effort too.** `classify.ts` sets `effort: "low"` for whichever model runs, so the comparison is like for like. If Haiku falls just short, try it at `medium` before giving up: more effort on a cheaper model can still cost less than the larger model.

If Haiku holds the go-live bar within noise, switch: the classification step gets cheaper and faster, and drafting, where quality matters most, keeps the larger model. [Cost](info:cost) covers routing work between models in more depth.
