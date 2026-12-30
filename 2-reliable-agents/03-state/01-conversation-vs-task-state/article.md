# Conversation state vs task state

The first agents most people build keep everything in one place: the `messages` array. The customer's request is in there, the order the agent looked up is in there, and the fact that a return label was created is somewhere in a `tool_result` block in the middle.

That works in a demo. Then a manager asks, "which returns are waiting for approval?", and the only way to answer is to read every conversation. In this article we separate the two kinds of state an agent has, and move the one your business cares about into your own database.

## Two kinds of state

**Conversation state** is what the model needs to see to continue: the `messages` array of user turns, assistant turns, tool calls and tool results. As you know from [Messages and roles](info:messages), the API is stateless, so your code stores this list and resends it on every call.

**Task state** is what your business needs to know: which order this is about, what has been done, what's still pending, and what the outcome was. For a Larkspur return:

```ts
export type ReturnTask = {
  id: string;                 // "R-2207"
  orderId: string;
  customerEmail: string;
  status: "received" | "awaiting_approval" | "label_sent" | "refunded" | "rejected" | "escalated";
  refundAmount: number | null;
  labelId: string | null;
  updatedAt: string;
};
```

The two overlap, but they're not the same thing, and they have different readers:

| | Conversation state | Task state |
|---|---|---|
| Read by | the model | your code, dashboards, people |
| Shape | free text and content blocks | typed fields |
| Size | grows every turn | small and fixed |
| Lifetime | until the task ends, or you trim it | as long as the business needs the record |
| Source of truth for | what was said | what was done |

## Why the transcript is a bad database

You could recover "was a label created?" from the transcript by searching for a `create_return_label` tool call followed by a successful `tool_result`. Here's why you shouldn't:

- **You can't query it.** "All returns waiting for approval for more than two hours" is one line of SQL against a table and a full scan of JSON blobs otherwise.
- **The model's words aren't facts.** The final message may say "I've issued your refund", but the model can be wrong about what it did. The tool's return value, recorded by your code, is the fact.
- **It changes shape.** To keep context small, you'll [trim and summarize](info:small-context) old turns. If the label ID lived only in a `tool_result` you summarized away, it's gone.
- **Other systems need it.** The warehouse needs the label ID. The finance team needs the refund amount. They shouldn't parse transcripts.

The rule: **your code writes task state, at the moment something happens.** When the `create_return_label` tool succeeds, the same code that called the shipping service updates the task record. The model decides what to do; your code records what happened.

## A task table in node:sqlite

Node ships with SQLite in the `node:sqlite` module, so we can store task state without installing anything. The same table works in Postgres with small changes. Put the `ReturnTask` type and these functions in `task-store.ts`:

```ts
import { DatabaseSync } from "node:sqlite";

export function openTaskStore(path: string): DatabaseSync {
  const db = new DatabaseSync(path);
  db.exec(`
    CREATE TABLE IF NOT EXISTS return_tasks (
      id             TEXT PRIMARY KEY,
      order_id       TEXT NOT NULL,
      customer_email TEXT NOT NULL,
      status         TEXT NOT NULL,
      refund_amount  REAL,
      label_id       TEXT,
      updated_at     TEXT NOT NULL
    )`);
  return db;
}

export function createTask(db: DatabaseSync, id: string, orderId: string, customerEmail: string): void {
  db.prepare(`INSERT INTO return_tasks (id, order_id, customer_email, status, updated_at)
              VALUES (?, ?, ?, 'received', ?)`)
    .run(id, orderId, customerEmail, new Date().toISOString());
}

export function getTask(db: DatabaseSync, id: string): ReturnTask | undefined {
  const row = db.prepare(`SELECT id, order_id AS orderId, customer_email AS customerEmail, status,
                                 refund_amount AS refundAmount, label_id AS labelId, updated_at AS updatedAt
                          FROM return_tasks WHERE id = ?`).get(id);
  return row ? ({ ...row } as ReturnTask) : undefined;
}

export function updateTask(
  db: DatabaseSync,
  id: string,
  changes: Partial<Pick<ReturnTask, "status" | "refundAmount" | "labelId">>,
): void {
  const task = getTask(db, id);
  if (!task) throw new Error(`No task ${id}`);
  const next = { ...task, ...changes };
  db.prepare(`UPDATE return_tasks SET status = ?, refund_amount = ?, label_id = ?, updated_at = ?
              WHERE id = ?`)
    .run(next.status, next.refundAmount, next.labelId, new Date().toISOString(), id);
}
```

`DatabaseSync` is synchronous: `prepare(sql)` returns a statement, and `run`, `get` and `all` execute it with `?` placeholders. Never build SQL by pasting values into the string; the placeholders handle quoting and prevent SQL injection, which matters doubly when some of those values come from a model.

Use it from the tool code:

```ts
import { openTaskStore, createTask, getTask, updateTask } from "./task-store.ts";

const db = openTaskStore(":memory:");
createTask(db, "R-2207", "A-10234", "maya.chen@example.com");

// The agent called create_return_label; your code records the result.
updateTask(db, "R-2207", { status: "label_sent", labelId: "LBL-88412" });

console.log(getTask(db, "R-2207"));
```

```
{
  id: 'R-2207',
  orderId: 'A-10234',
  customerEmail: 'maya.chen@example.com',
  status: 'label_sent',
  refundAmount: null,
  labelId: 'LBL-88412',
  updatedAt: '2026-12-29T18:07:43.725Z'
}
```

`":memory:"` keeps the database in memory for the demo; pass a file name such as `"returns.db"` to keep it on disk.

```smart header="Why status is a closed list"
`status` takes one of six values, and the TypeScript type enforces it. That makes the task a small **state machine**: `received` can move to `awaiting_approval` or `label_sent`, `refunded` is final. You can check transitions in `updateTask`, and a dashboard can count tasks per status. A free-text status written by the model would make both impossible.
```

## Where the conversation goes

The conversation still has to be stored somewhere: the agent needs it to continue, and you need it to debug. Keep it next to the task, linked by task ID, for example in a `task_messages` table or as one JSON column. In [Checkpoints](info:checkpoints) we'll store it together with the agent's progress, so a crashed task can resume.

The task record can also feed the conversation. When an agent resumes a task the next day, you don't need to replay a 40-turn transcript; you can start a fresh conversation with a short summary built from the task record:

```ts
const task = getTask(db, "R-2207")!;
const context = `<task>
Return ${task.id} for order ${task.orderId}. Status: ${task.status}.
Label: ${task.labelId ?? "not created"}. Refund: ${task.refundAmount ?? "not issued"}.
</task>`;
```

That's a few dozen tokens instead of tens of thousands, and it comes from facts your code recorded, not from the model's memory of them.

## Summary

- An agent has two kinds of state: the conversation (for the model) and the task (for your business).
- Don't use the transcript as a database: it's hard to query, gets trimmed, and records what the model said rather than what happened.
- Your code updates task state when a tool succeeds; the model never writes it directly.
- `node:sqlite` gives you a real database with no dependencies: `new DatabaseSync(path)`, `prepare`, and `run`/`get`/`all` with `?` placeholders.
- Keep task status a closed set of values, and build compact context from the task record when a task resumes.
