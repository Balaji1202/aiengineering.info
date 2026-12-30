# Compensation

A Larkspur return takes three side effects: create a return label with the carrier, refund the customer, and email them. Suppose the label is created and then the refund fails. The customer now has a label for a return that won't be refunded, and the carrier will charge Larkspur when the package ships.

A database would roll back. The carrier, the payment provider and the email server aren't one database, and nothing rolls them back for you. You have to undo the completed steps yourself, with new actions: void the label. These undo actions are called **compensating actions**, and organizing a task around them is the **saga pattern**.

## Why agents need this

In [Timeouts and partial failure](info:timeouts-partial-failure) we sorted failures and asked where the task goes next. Compensation is the answer when the task can't finish and the steps already done would leave things worse than doing nothing.

Agents make this more likely than ordinary code:

- They run many steps across many systems, with a model deciding the next step.
- They run for a long time, so a crash or deadline in the middle is common.
- The model may simply stop partway: it hits `max_tokens`, a turn limit, or a refusal.

## The saga pattern

A saga is a list of steps. Each step has an action, and if it can be undone, a compensating action:

```ts
type Step<C> = {
  name: string;
  run: (ctx: C) => Promise<void>;
  compensate?: (ctx: C) => Promise<void>;   // missing = can't be undone
};
```

The runner executes the steps in order. If one fails, it runs the compensations of the completed steps in **reverse order**, the same way you'd undo a stack of changes:

```ts
type SagaResult = { status: "completed" | "compensated" | "needs_human"; log: string[] };

async function runSaga<C>(steps: Step<C>[], ctx: C): Promise<SagaResult> {
  const log: string[] = [];
  const done: Step<C>[] = [];

  for (const step of steps) {
    try {
      await step.run(ctx);
      done.push(step);
      log.push(`ok      ${step.name}`);
    } catch (err) {
      log.push(`FAILED  ${step.name}: ${(err as Error).message}`);
      let clean = true;
      for (const prev of done.toReversed()) {     // undo in reverse order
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

Note the third status. If a compensation fails, or a completed step can't be undone, the saga can't clean up by itself, and a person has to look. That's not a rare corner case; it's a normal outcome you design for.

Now the return, with stub services. The payment provider is having a bad day:

```ts
type ReturnCtx = { orderId: string; amount: number; labelId?: string; refundId?: string };

const shipping = {
  async createLabel(orderId: string) { return `L-${orderId}`; },
  async voidLabel(labelId: string) { /* the carrier cancels the label */ },
};
const payments = {
  async refund(orderId: string, amount: number): Promise<string> {
    throw new Error("card network unavailable");
  },
};

const returnSteps: Step<ReturnCtx>[] = [
  {
    name: "create_return_label",
    run: async (ctx) => { ctx.labelId = await shipping.createLabel(ctx.orderId); },
    compensate: async (ctx) => { await shipping.voidLabel(ctx.labelId!); },
  },
  {
    name: "issue_refund",
    run: async (ctx) => { ctx.refundId = await payments.refund(ctx.orderId, ctx.amount); },
  },
  {
    name: "send_confirmation_email",
    run: async () => { /* last: an email can't be unsent */ },
  },
];

const result = await runSaga(returnSteps, { orderId: "A-10234", amount: 89 });
console.log(result.status);
console.log(result.log.join("\n"));
```

Run it with `node saga.ts`:

```
compensated
ok      create_return_label
FAILED  issue_refund: card network unavailable
undone  create_return_label
```

The label was voided, the email was never sent, and the customer wasn't told anything false. The task can be retried later or handed to a person.

## Order the steps by how hard they are to undo

Look at the order of `returnSteps`. It's deliberate:

1. **Easy to undo first.** A label can be voided, a stock reservation released, a draft deleted.
2. **Hard to undo in the middle.** Undoing a refund means charging the customer again, which is not something you do automatically. The refund has no `compensate`, so put it as late as possible: once it succeeds, the saga is committed to finishing.
3. **Impossible to undo last.** An email can't be unsent. Send it only when everything before it succeeded.

The hard-to-undo step is often called the **pivot**. Steps before it are undone on failure; steps after it are retried until they succeed, since going back is no longer an option. If `send_confirmation_email` fails after the refund succeeded, you don't void the label: you retry the email.

The `runSaga` above doesn't know about pivots yet: a failed email would void the label and report `needs_human`. The first task below fixes that.

```warn header="Compensation isn't rollback"
A compensating action doesn't erase history. The label existed for a minute; the carrier may log it, and a fee may apply. A refund reversed by a new charge shows up as two lines on the customer's statement. Design each compensation with the business: what does "undo" mean for this action, and who needs to know?
```

## Compensations must be safe to repeat

A compensation can fail, time out, or run twice after a crash, exactly like any other step. So it needs the same care:

- **Idempotent.** Voiding an already-voided label should succeed, not fail. Use the IDs you saved in the context, and [idempotency keys](info:idempotency) where the service supports them.
- **Retried.** A void that fails once due to a network error should be retried with backoff before the saga gives up and asks for a human.
- **Durable.** Save the saga's progress (which steps completed, with their IDs) after each step, as in [Checkpoints](info:checkpoints). If the process dies after creating the label, the record of `labelId` is the only way to void it later.
- **Only for known failures.** If a step's outcome is unknown, for example a refund that timed out, find out first. Compensating a refund that actually succeeded would be its own mess.

## Who runs the saga: the model or your code?

In an agent, the model chooses which tools to call. You could give it a `void_label` tool and trust it to clean up when `issue_refund` fails. Often it will. But "often" isn't good enough for money and shipping fees, and the model might also stop before cleaning up: a turn limit, a crash, a refusal.

A safer split: **the model decides whether to do something; your code makes sure it happens completely or not at all.**

- For an operation that must be all-or-nothing, expose one tool, such as `process_return(orderId)`, and implement it as a saga in code. The model never sees half a return.
- When the steps really need the model's judgment in between, keep separate tools, but have your harness record each side effect in the task state. If the task ends without finishing, by failure, deadline or the model giving up, your code runs the compensations, not the model.

Either way, the result the model gets should say what happened: `"Return not processed: the refund failed and the return label was cancelled. Nothing was charged."` That lets it tell the customer the truth.

```smart header="Workflow engines"
Durable-execution frameworks such as Temporal have sagas built in: they persist each step, retry compensations, and survive crashes. [Resuming after a crash](info:resume) discusses when such a framework is worth adopting. The ideas in this article are the same either way.
```

## Summary

- When a multi-step task fails partway, undo the completed steps with compensating actions: this is the saga pattern.
- Run compensations in reverse order. If one fails, or a step can't be undone, the task needs a human.
- Order steps by how hard they are to undo: easy first, the hard-to-undo pivot as late as possible, the impossible last.
- Compensations must be idempotent, retried, durable, and used only for failures you're sure of.
- Don't rely on the model to clean up. Put all-or-nothing operations in one tool, or have your harness compensate.
