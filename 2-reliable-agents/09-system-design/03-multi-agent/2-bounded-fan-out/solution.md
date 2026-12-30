```ts
type SubResult = { answer: string; inputTokens: number; outputTokens: number };
type Runner = (brief: string) => Promise<SubResult>;

// Run subagents with at most `concurrency` at a time, and stop starting new
// ones once the token budget is spent. Running ones are allowed to finish.
export async function fanOut(briefs: string[], run: Runner, concurrency: number, tokenBudget: number) {
  const reports: (string | null)[] = briefs.map(() => null);
  let used = 0, next = 0;

  async function worker() {
    while (next < briefs.length && used < tokenBudget) {
      const i = next++;
      const r = await run(briefs[i]);
      used += r.inputTokens + r.outputTokens;
      reports[i] = r.answer;
    }
  }
  await Promise.all(Array.from({ length: Math.min(concurrency, briefs.length) }, worker));
  const skipped = reports.filter((r) => r === null).length;
  return { reports, used, skipped };
}

// Stub subagent: takes 100 ms and 6,000 tokens per brief.
let running = 0, peak = 0;
const stub: Runner = async (brief) => {
  peak = Math.max(peak, ++running);
  await new Promise((r) => setTimeout(r, 100));
  running--;
  return { answer: `report on ${brief}`, inputTokens: 5_000, outputTokens: 1_000 };
};

const products = Array.from({ length: 10 }, (_, i) => `OUT-${101 + i}`);
const result = await fanOut(products, stub, 3, 40_000);
console.log(result.reports);
console.log(`tokens used: ${result.used}, skipped: ${result.skipped}, peak concurrency: ${peak}`);
```

Run it with `node fanout.ts`:

```
[
  'report on OUT-101',
  'report on OUT-102',
  'report on OUT-103',
  'report on OUT-104',
  'report on OUT-105',
  'report on OUT-106',
  'report on OUT-107',
  'report on OUT-108',
  'report on OUT-109',
  null
]
tokens used: 54000, skipped: 1, peak concurrency: 3
```

The pool is three `worker` functions that each take the next brief until none are left. Because JavaScript runs one piece of code at a time, `next++` can't hand the same brief to two workers.

The budget is checked before a subagent *starts*, not while it runs. After six reports, 36,000 tokens are used, which is under the budget, so three more start. They all finish, and the total lands at 54,000. In the worst case a bounded fan-out can overshoot by `concurrency` times the cost of one subagent. To keep the overshoot small, give each subagent its own limits too (a `maxTurns` and a `max_tokens`, as `runSubagent` in the article has), or lower the concurrency as the budget runs out.

In a real lead agent, the skipped briefs shouldn't disappear silently. Return them in the tool result ("budget reached, 1 product not checked: OUT-110"), so the lead's final answer can say what it didn't cover.
