```ts
import { setTimeout as sleep } from "node:timers/promises";

type Step<C> = {
  name: string;
  run: (ctx: C) => Promise<void>;
  compensate?: (ctx: C) => Promise<void>;
  pivot?: boolean;   // once this succeeds, the saga only moves forward
};

type SagaResult = { status: "completed" | "compensated" | "needs_human"; log: string[] };

async function retry(fn: () => Promise<void>, attempts: number) {
  for (let i = 1; ; i++) {
    try {
      return await fn();
    } catch (err) {
      if (i >= attempts) throw err;
      await sleep(100 * 2 ** i);   // short for the demo; seconds in production
    }
  }
}

async function runSaga<C>(steps: Step<C>[], ctx: C): Promise<SagaResult> {
  const log: string[] = [];
  const done: Step<C>[] = [];
  let committed = false;   // true once the pivot has succeeded

  for (const step of steps) {
    try {
      if (committed) {
        await retry(() => step.run(ctx), 3);   // forward only: try harder
      } else {
        await step.run(ctx);
      }
      done.push(step);
      log.push(`ok      ${step.name}`);
      if (step.pivot) committed = true;
    } catch (err) {
      log.push(`FAILED  ${step.name}: ${(err as Error).message}`);
      if (committed) {
        log.push("past the pivot: not undoing anything");
        return { status: "needs_human", log };
      }
      let clean = true;
      for (const prev of done.toReversed()) {
        if (!prev.compensate) {
          log.push(`cannot undo ${prev.name}`);
          clean = false;
          continue;
        }
        try {
          await prev.compensate(ctx);
          log.push(`undone  ${prev.name}`);
        } catch (undoErr) {
          log.push(`UNDO FAILED ${prev.name}: ${(undoErr as Error).message}`);
          clean = false;
        }
      }
      return { status: clean ? "compensated" : "needs_human", log };
    }
  }
  return { status: "completed", log };
}

```

A test with an email service that fails twice:

```ts
// --- test: the email service fails twice, then works ---
type ReturnCtx = { orderId: string; labelId?: string };
let emailAttempts = 0;

const steps: Step<ReturnCtx>[] = [
  {
    name: "create_return_label",
    run: async (ctx) => { ctx.labelId = `L-${ctx.orderId}`; },
    compensate: async () => {},
  },
  { name: "issue_refund", run: async () => {}, pivot: true },
  {
    name: "send_confirmation_email",
    run: async () => {
      emailAttempts++;
      if (emailAttempts < 3) throw new Error("SMTP timeout");
    },
  },
];

const result = await runSaga(steps, { orderId: "A-10234" });
console.log(result.status, `(email attempts: ${emailAttempts})`);
console.log(result.log.join("\n"));
```

```
completed (email attempts: 3)
ok      create_return_label
ok      issue_refund
ok      send_confirmation_email
```

The `committed` flag is the whole idea: before the pivot, failure means "go back"; after it, failure means "try again, then ask a person".

Retrying the email has its own risk: an SMTP timeout doesn't prove the email wasn't sent, so a customer could get two copies. For an email that's a small cost. For a step where a duplicate matters, give the call an [idempotency key](info:idempotency).
