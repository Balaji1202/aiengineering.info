A small pool of "workers" share one index. Each worker takes the next ticket, processes it, and repeats until there are none left.

```ts
import { readFileSync } from "node:fs";
import { modelSteps, triageTicket } from "./pipeline.ts";
import { stubSteps } from "./stub.ts";
import type { Ticket, TriageResult } from "./types.ts";

const steps = process.argv.includes("--stub") ? stubSteps : modelSteps;
const tickets: Ticket[] = JSON.parse(
  readFileSync(`${import.meta.dirname}/../data/tickets.json`, "utf8"),
);

// Runs fn over items with at most `limit` calls in flight. Results keep the input order.
async function mapWithLimit<T, R>(items: T[], limit: number, fn: (item: T) => Promise<R>): Promise<R[]> {
  const results: R[] = new Array(items.length);
  let next = 0;
  async function worker() {
    while (next < items.length) {
      const i = next++;   // safe: JavaScript runs this line without interruption
      results[i] = await fn(items[i]);
    }
  }
  await Promise.all(Array.from({ length: Math.min(limit, items.length) }, worker));
  return results;
}

const started = Date.now();
const results = await mapWithLimit(tickets, 3, async (ticket): Promise<TriageResult | Error> => {
  try {
    return await triageTicket(ticket, steps);
  } catch (err) {
    return err as Error;
  }
});

results.forEach((result, i) => {
  if (result instanceof Error) {
    console.error(`${tickets[i].id}  FAILED: ${result.message}`);
  } else {
    console.log(`${result.ticketId}  ${result.classification.category} -> ${result.routing.queue}`);
  }
});
console.log(`${tickets.length} tickets in ${Date.now() - started} ms`);
```

```bash
node src/main-parallel.ts --stub
```

```
T-5512  damaged -> returns
T-5513  shipping -> shipping
T-5514  returns -> returns
T-5515  product_question -> general
T-5516  billing -> billing
T-5517  returns -> returns
6 tickets in 1 ms
```

Writing to `results[i]` rather than pushing keeps the input order. Catching errors inside the callback (and returning the error as a value) means `Promise.all` never rejects, so one failure doesn't throw away the finished tickets.

`Promise.all(tickets.map(...))` with no limit would also work for six tickets. With three hundred, it starts six hundred requests at once, most of which come back as `429` rate-limit errors. The SDK retries them, but you'd spend the whole run waiting on retries.
