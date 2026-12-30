# Idempotency

The last two articles ended on the same problem. In [Checkpoints](info:checkpoints), a crash between running a tool and saving the checkpoint made `create_return_label` run twice. In [Long-running tasks](info:long-running-tasks), a worker that died mid-job left the whole job to run again on another worker. Retries, crashes and queues all lead to the same place: **some operations will run more than once.**

You can't prevent that. You can make it harmless. An operation is **idempotent** if running it twice has the same effect as running it once. In this article we make Larkspur's side-effecting tools idempotent with **idempotency keys**.

## Which operations need it

Many operations are idempotent by nature:

- **Reads.** `get_order("A-10234")` can run a hundred times; nothing changes.
- **Setting a value.** "Set the task status to `label_sent`" leaves the same result however often it runs.
- **Deleting by ID.** Deleting something that's already gone changes nothing (as long as the second call doesn't fail loudly).

Others are not:

- **Creating things.** Each `create_return_label` call creates a new label.
- **Moving money.** Each `issue_refund` call refunds again.
- **Sending messages.** Each `send_email` call sends another email.
- **Incrementing.** "Add 500 loyalty points" adds 500 more each time.

Agents make this more urgent than in ordinary code. Besides crashes and retries, the model itself can repeat an action: it may call `send_email` again because it isn't sure the first call worked. Your tool shouldn't rely on the model to remember. [Tool design](info:tool-design) recommended idempotent tools for this reason; here's how to build them.

## Idempotency keys

An **idempotency key** is a name for one intended operation. Before doing the work, check whether an operation with this key has already been done. If it has, return the saved result instead of doing it again.

The key must identify the **intent**, not the attempt:

| Operation | Good key | Bad key |
|---|---|---|
| Refund for return R-2207 | `R-2207:refund` | `refund-${Date.now()}` |
| "Label created" email for R-2207 | `R-2207:email:label_sent` | `${randomUUID()}` |
| A tool call in a resumed agent | `R-2207:${toolUse.id}`, if the tool call itself was saved | `R-2207:create_return_label`, if the task may legitimately create two labels |

A key built from a timestamp or a random ID is different on every attempt, so it never matches anything and protects nothing. A key built from the task and the action stays the same across retries, workers and restarts, which is exactly what makes it work.

## A dedup table

We need a table that remembers keys and their results:

```ts
import type { DatabaseSync } from "node:sqlite";

export function initIdempotency(db: DatabaseSync): void {
  db.exec(`
    CREATE TABLE IF NOT EXISTS idempotency_keys (
      key          TEXT PRIMARY KEY,
      status       TEXT NOT NULL,   -- 'started' or 'done'
      result       TEXT,            -- JSON, once done
      created_at   TEXT NOT NULL,
      completed_at TEXT
    )`);
}
```

And one function that wraps any action:

```ts
// Runs action at most once per key, as far as this database can tell.
// The action gets the key so it can pass it on to systems that accept one.
export async function runOnce<T>(
  db: DatabaseSync,
  key: string,
  action: (key: string) => Promise<T>,
): Promise<T> {
  const row = db.prepare("SELECT status, result FROM idempotency_keys WHERE key = ?").get(key);
  if (row?.status === "done") {
    return JSON.parse(row.result as string) as T;
  }
  if (!row) {
    db.prepare("INSERT INTO idempotency_keys (key, status, created_at) VALUES (?, 'started', ?)")
      .run(key, new Date().toISOString());
  }
  // 'started' without 'done' means an earlier attempt may or may not have finished:
  // we run again with the same key and rely on the downstream system to dedupe.
  const result = await action(key);
  db.prepare("UPDATE idempotency_keys SET status = 'done', result = ?, completed_at = ? WHERE key = ?")
    .run(JSON.stringify(result), new Date().toISOString(), key);
  return result;
}
```

Use it around the email that tells Maya her label is ready. Here the same job is delivered twice, as happens when a worker's lease expires:

```ts
for (const attempt of [1, 2]) {
  const result = await runOnce(db, "R-2207:email:label_sent", () =>
    sendEmail("maya.chen@example.com", "Your return label for order A-10234"),
  );
  console.log(`attempt ${attempt}:`, result);
}
```

```
  sending "Your return label for order A-10234" to maya.chen@example.com
attempt 1: { messageId: 'em_7731' }
attempt 2: { messageId: 'em_7731' }
```

The email went out once. The second attempt got the saved result, the same message ID, as if it had sent the email itself. That matters: the caller (often the agent) sees a normal, successful result, so it doesn't try again or report a failure.

## The gap that remains

Look at `runOnce` closely. The action runs, *then* the result is saved. If the process crashes between those two lines, the key stays `started`, and the next attempt runs the action again. We've made the window much smaller, but not zero.

There's no way to close it from your side alone, because "do the external action" and "write to my database" are two separate systems. Nothing makes them succeed or fail together. The way out is to push the key into the **external system**, so that system does the dedup itself.

Payment providers support exactly this. Stripe, Adyen and most others accept an idempotency key with each request (often as an `Idempotency-Key` HTTP header): a second request with the same key returns the original result instead of charging or refunding again. That's why `runOnce` passes the key to the action.

Here's a fake payment provider that behaves like a real one, and a refund whose response is lost on the first attempt:

```ts
// A fake payment provider that, like real ones, dedupes requests by idempotency key.
const refundsByKey = new Map<string, { refundId: string; amount: number }>();
let nextId = 5531;

export async function createRefund(orderId: string, amount: number, idempotencyKey: string) {
  const existing = refundsByKey.get(idempotencyKey);
  if (existing) return existing;               // same key: same refund, no new money moves
  const refund = { refundId: `RF-${nextId++}`, amount };
  refundsByKey.set(idempotencyKey, refund);
  console.log(`  provider: refunded $${amount} for ${orderId} as ${refund.refundId}`);
  return refund;
}
```

```ts
const key = "R-2207:refund";
let loseResponse = true;   // first attempt: the refund goes through, but we never hear back

for (const attempt of [1, 2]) {
  try {
    const refund = await runOnce(db, key, async (k) => {
      const result = await createRefund("A-10234", 89, k);
      if (loseResponse) {
        loseResponse = false;
        throw new Error("socket hang up");
      }
      return result;
    });
    console.log(`attempt ${attempt}: ok`, refund);
  } catch (err) {
    console.log(`attempt ${attempt}: failed (${(err as Error).message})`);
  }
}
```

```
  provider: refunded $89 for A-10234 as RF-5531
attempt 1: failed (socket hang up)
attempt 2: ok { refundId: 'RF-5531', amount: 89 }
```

From our side, the first attempt failed: we never learned whether the refund went through. The key stayed `started`, so the second attempt called the provider again, with the same key. The provider recognized it and returned the existing refund `RF-5531`. Maya got $89, once.

This is the most common pattern in practice. When the system you call accepts idempotency keys, **always send one**, and build it from the operation's intent. When it doesn't (many email services, older internal APIs), you have two options: accept that a crash in a small window can cause a duplicate, or check before acting ("is there already a label for return R-2207?"). For an email, a rare duplicate is usually acceptable. For money, it isn't, so pick payment APIs that support idempotency keys.

```warn header="Retries can reach the wrong state"
Don't treat "the request timed out" as "the request failed". A timeout means you don't know. Retrying with the same idempotency key is safe; retrying with a new key, or switching to a different action ("the refund failed, so issue a store credit"), can pay the customer twice.
```

## Idempotency at the edges

Keys help at the front door too. If a client retries `POST /returns` because it timed out, you don't want two return tasks for the same request. Accept an idempotency key from the client, or derive one (for example, the ticket ID that started the return), and make task creation return the existing task when the key has been seen:

```sql
INSERT INTO return_tasks (id, ...) VALUES (?, ...)
ON CONFLICT (id) DO NOTHING;
```

The same thinking applies to everything in this chain: an HTTP request may arrive twice, a job may run twice, a tool may be called twice, and each layer should be able to absorb a repeat.

## Summary

- Retries, crashes, at-least-once queues and the model itself can all repeat an operation. Make side effects idempotent instead of hoping they won't repeat.
- An idempotency key names one intended operation. Build it from the task and the action, never from a timestamp or random ID.
- `runOnce(db, key, action)` stores each key's result and returns it on repeats.
- A crash between the action and saving its result can still repeat the action; pass the key to downstream systems that dedupe, such as payment APIs.
- A timeout means "unknown", not "failed": retry with the same key, never with a new one.
