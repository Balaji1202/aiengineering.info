Add a function to `agent.ts` and call it in the waiting branch, before saving the task:

```ts
import { runOnce } from "./idempotency.ts";

// Sent by code, not by the model: the wording is fixed and reviewed once.
async function acknowledge(deps: AgentDeps, task: Task): Promise<void> {
  await runOnce(deps.db, `${task.id}:ack`, (key) => deps.services.email.send(
    task.ticket.from,
    `Re: ${task.ticket.subject}`,
    "Hi,\n\nThanks for your message. Your refund needs a quick review by our team, " +
      "and we'll email you again as soon as it's done.\n\nLarkspur Home Support",
    key,
  ));
}
```

```ts
        if (waitingOn) {
          await acknowledge(deps, task);
          task.status = "waiting_for_approval";
          // ...unchanged
```

`runOnce` does the work again: the `:ack` key makes the email a once-per-task effect, exactly like the model's tools, and the key goes to the email service too. Running the chair ticket, resuming it once more while still pending, then approving:

```
waiting_for_approval
waiting_for_approval
done
sam.ortiz@example.com: Re: Returning the accent chair
sam.ortiz@example.com: Your Juniper chair return
```

Two emails, not three: the second `runTask` found the key and skipped the send.

Why code and not the model? The wording never changes, there's no judgment involved, and a model call would cost money and add a way to fail. When a step is fixed, make it code.

**What breaks:** the eval grader checks `outbox.length !== 1`. Tasks that wait for approval now send two emails. Change the check to "exactly one email from the model and, for cases with a `managerDecision`, one acknowledgment", for example by counting emails whose subject starts with `Re: `. Updating the grader in the same change as the behavior is normal; what matters is that the change is deliberate and reviewed, not a threshold quietly lowered.
