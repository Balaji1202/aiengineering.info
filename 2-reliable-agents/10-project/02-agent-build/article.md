# Build the returns agent

In [Plan the returns agent](info:agent-plan) we decided what the agent does, what each tool may do, the states a task moves through, and how every failure is handled. Now we write it.

The core of the project is about 1,000 lines of TypeScript in 15 files, and every file is shown in full. Two of them come unchanged from earlier chapters. It runs with `node` and no build step. It needs no API key either: a scripted stand-in for Claude lets you run four complete return requests, including a crash in the middle of one and a manager approving and rejecting refunds. At the end you'll switch to the real model with one flag.

The build takes four articles:

1. This one sets up the project and builds the state: types, checkpoints, idempotent side effects and the database.
2. [The tools](info:agent-tools) adds the outside world, the refund policy as code, and the five tools with their checks.
3. [The prompt, the loop and approvals](info:agent-core) adds the prompt, the model call, tracing, the resumable agent loop and the approval gate.
4. [Run it](info:agent-demo) replaces Claude with a scripted model and runs four return requests end to end.

Read it in order. Each file is small and uses only ideas from earlier chapters; the text points back to them.

## Setup

You need Node.js 24 or later. It ships `node:sqlite`, so the database needs no extra package.

```bash
mkdir larkspur-returns && cd larkspur-returns
mkdir src evals
npm install @anthropic-ai/sdk
```

Then replace `package.json` with:

```json
{
  "name": "larkspur-returns",
  "private": true,
  "type": "module",
  "engines": { "node": ">=24" },
  "scripts": {
    "demo": "node src/demo.ts",
    "start": "node src/main.ts",
    "eval": "node evals/run.ts"
  },
  "dependencies": {
    "@anthropic-ai/sdk": "^1.25.0"
  }
}
```

```smart header="SQLite in Node"
`node:sqlite` gives you a synchronous SQLite database in a file, with no server to run. It's perfect for one worker process. Some Node versions print an `ExperimentalWarning` the first time you use it; it's harmless. [Run it in production](info:agent-operate) discusses when to move to Postgres.
```

## Types

The shapes from the rest of the course, plus a `finalSale` flag on items and the task status from the plan.

```ts
export type OrderItem = {
  sku: string;
  name: string;
  qty: number;
  price: number;          // USD, per unit
  finalSale?: boolean;
};

export type Order = {
  id: string;
  customerEmail: string;
  customerName: string;
  items: OrderItem[];
  total: number;
  status: "processing" | "shipped" | "delivered" | "returned";
  orderedAt: string;
  deliveredAt?: string;
};

export type Ticket = { id: string; from: string; subject: string; body: string; receivedAt: string };

export type TaskStatus = "running" | "waiting_for_approval" | "done" | "failed";

export type ReturnReason = "damaged" | "defective" | "changed_mind";
```

## Checkpoints and idempotency

Two files come straight from Part 2. The checkpoint store from [Checkpoints](info:checkpoints) saves the conversation, one row per step:

```ts
// From Checkpoints (info:checkpoints), unchanged.
import type { DatabaseSync } from "node:sqlite";

export type Checkpoint<S> = { taskId: string; step: number; state: S; savedAt: string };

export function initCheckpoints(db: DatabaseSync): void {
  db.exec(`
    CREATE TABLE IF NOT EXISTS checkpoints (
      task_id  TEXT    NOT NULL,
      step     INTEGER NOT NULL,
      state    TEXT    NOT NULL,   -- JSON
      saved_at TEXT    NOT NULL,
      PRIMARY KEY (task_id, step)
    )`);
}

export function saveCheckpoint<S>(db: DatabaseSync, taskId: string, step: number, state: S): void {
  db.prepare(`INSERT OR REPLACE INTO checkpoints (task_id, step, state, saved_at)
              VALUES (?, ?, ?, ?)`)
    .run(taskId, step, JSON.stringify(state), new Date().toISOString());
}

export function loadCheckpoint<S>(db: DatabaseSync, taskId: string): Checkpoint<S> | undefined {
  const row = db.prepare(`SELECT step, state, saved_at FROM checkpoints
                          WHERE task_id = ? ORDER BY step DESC LIMIT 1`).get(taskId);
  if (!row) return undefined;
  return {
    taskId,
    step: Number(row.step),
    state: JSON.parse(row.state as string) as S,
    savedAt: row.saved_at as string,
  };
}
```

And `runOnce` from [Idempotency](info:idempotency) runs a side effect at most once per key, passing the key on so the downstream system can deduplicate too:

```ts
// From Idempotency (info:idempotency), unchanged.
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

## The database

`openDb` creates the tables from those two files, plus three of our own. `tasks` is the task record: the ticket, the status and the counters ([conversation vs task state](info:conversation-vs-task-state)). `approvals` is the queue a manager works from. `spans` is where tracing writes.

```ts
import { DatabaseSync } from "node:sqlite";
import type Anthropic from "@anthropic-ai/sdk";
import { initCheckpoints, loadCheckpoint, saveCheckpoint } from "./checkpoints.ts";
import { initIdempotency } from "./idempotency.ts";
import type { TaskStatus, Ticket } from "./types.ts";

export function openDb(path: string): DatabaseSync {
  const db = new DatabaseSync(path);
  db.exec("PRAGMA journal_mode = WAL");
  initCheckpoints(db);     // the conversation, one row per step
  initIdempotency(db);     // the result of every side effect
  db.exec(`
    CREATE TABLE IF NOT EXISTS tasks (
      id            TEXT PRIMARY KEY,
      ticket_json   TEXT NOT NULL,
      status        TEXT NOT NULL,
      turns         INTEGER NOT NULL DEFAULT 0,
      input_tokens  INTEGER NOT NULL DEFAULT 0,
      output_tokens INTEGER NOT NULL DEFAULT 0,
      cost_usd      REAL NOT NULL DEFAULT 0,
      result        TEXT,
      updated_at    TEXT NOT NULL
    );
    CREATE TABLE IF NOT EXISTS approvals (
      id         TEXT PRIMARY KEY,
      task_id    TEXT NOT NULL,
      order_id   TEXT NOT NULL,
      amount     REAL NOT NULL,
      summary    TEXT NOT NULL,
      status     TEXT NOT NULL,          -- pending | approved | rejected
      decided_by TEXT,
      note       TEXT,
      created_at TEXT NOT NULL,
      decided_at TEXT
    );
    CREATE TABLE IF NOT EXISTS spans (
      id          TEXT PRIMARY KEY,
      task_id     TEXT NOT NULL,
      parent_id   TEXT,
      name        TEXT NOT NULL,
      attrs_json  TEXT NOT NULL,
      started_at  REAL NOT NULL,
      duration_ms REAL NOT NULL,
      error       TEXT
    );
  `);
  return db;
}

// ---- tasks: the task record (status, counters) plus the conversation checkpoint ----

export type Task = {
  id: string;
  ticket: Ticket;
  status: TaskStatus;
  messages: Anthropic.MessageParam[];
  turns: number;
  inputTokens: number;
  outputTokens: number;
  costUsd: number;
  result: string | null;
};

type TaskRow = {
  id: string; ticket_json: string; status: string; turns: number;
  input_tokens: number; output_tokens: number; cost_usd: number; result: string | null;
};
type AgentState = { messages: Anthropic.MessageParam[] };

export function createTask(db: DatabaseSync, id: string, ticket: Ticket, firstMessage: string): Task {
  const task: Task = {
    id, ticket, status: "running",
    messages: [{ role: "user", content: firstMessage }],
    turns: 0, inputTokens: 0, outputTokens: 0, costUsd: 0, result: null,
  };
  db.prepare("INSERT INTO tasks (id, ticket_json, status, updated_at) VALUES (?, ?, ?, ?)")
    .run(id, JSON.stringify(ticket), task.status, new Date().toISOString());
  saveCheckpoint<AgentState>(db, id, task.messages.length, { messages: task.messages });
  return task;
}

export function loadTask(db: DatabaseSync, id: string): Task {
  const row = db.prepare("SELECT * FROM tasks WHERE id = ?").get(id) as TaskRow | undefined;
  const checkpoint = loadCheckpoint<AgentState>(db, id);
  if (!row || !checkpoint) throw new Error(`No task ${id}`);
  return {
    id: row.id,
    ticket: JSON.parse(row.ticket_json),
    status: row.status as TaskStatus,
    messages: checkpoint.state.messages,
    turns: row.turns,
    inputTokens: row.input_tokens,
    outputTokens: row.output_tokens,
    costUsd: row.cost_usd,
    result: row.result,
  };
}

// The checkpoint: the conversation and the task record, in one transaction.
// The step number is the message count, so each step gets its own row.
export function saveTask(db: DatabaseSync, task: Task): void {
  db.exec("BEGIN");
  try {
    saveCheckpoint<AgentState>(db, task.id, task.messages.length, { messages: task.messages });
    db.prepare(`
      UPDATE tasks SET status = ?, turns = ?, input_tokens = ?, output_tokens = ?,
        cost_usd = ?, result = ?, updated_at = ?
      WHERE id = ?
    `).run(
      task.status, task.turns, task.inputTokens, task.outputTokens,
      task.costUsd, task.result, new Date().toISOString(), task.id,
    );
    db.exec("COMMIT");
  } catch (err) {
    db.exec("ROLLBACK");
    throw err;
  }
}

// ---- side effects already done (written by runOnce) ----

export function doneResult(db: DatabaseSync, key: string): string | undefined {
  const row = db.prepare("SELECT result FROM idempotency_keys WHERE key = ? AND status = 'done'").get(key) as
    { result: string } | undefined;
  return row?.result;
}

export function doneResults(db: DatabaseSync, keyPrefix: string): string[] {
  const rows = db.prepare(
    "SELECT result FROM idempotency_keys WHERE key LIKE ? AND status = 'done' ORDER BY created_at",
  ).all(`${keyPrefix}%`) as { result: string }[];
  return rows.map((r) => r.result);
}

// ---- approvals: refunds over the limit wait here for a manager ----

export type Approval = {
  id: string; task_id: string; order_id: string; amount: number; summary: string;
  status: "pending" | "approved" | "rejected"; decided_by: string | null; note: string | null;
};

export function findApproval(db: DatabaseSync, id: string): Approval | undefined {
  return db.prepare("SELECT * FROM approvals WHERE id = ?").get(id) as Approval | undefined;
}

export function requestApproval(
  db: DatabaseSync, a: { id: string; taskId: string; orderId: string; amount: number; summary: string },
): void {
  db.prepare(`
    INSERT INTO approvals (id, task_id, order_id, amount, summary, status, created_at)
    VALUES (?, ?, ?, ?, ?, 'pending', ?)
  `).run(a.id, a.taskId, a.orderId, a.amount, a.summary, new Date().toISOString());
}

export function decideApproval(
  db: DatabaseSync, id: string, status: "approved" | "rejected", by: string, note = "",
): Approval {
  const result = db.prepare(
    "UPDATE approvals SET status = ?, decided_by = ?, note = ?, decided_at = ? WHERE id = ? AND status = 'pending'",
  ).run(status, by, note, new Date().toISOString(), id);
  if (result.changes !== 1) throw new Error(`Approval ${id} is not pending`);
  return findApproval(db, id)!;
}

export function pendingApprovals(db: DatabaseSync): Approval[] {
  return db.prepare("SELECT * FROM approvals WHERE status = 'pending' ORDER BY created_at")
    .all() as Approval[];
}
```

A few details matter:

- **`saveTask` is the checkpoint.** It saves the conversation with `saveCheckpoint` and updates the task row inside one transaction, so either the whole step is saved or none of it is. The step number is the message count, which keeps a row per step: a history you can read when debugging.
- **The conversation is stored as JSON.** We never query inside it, so a JSON column is fine. The counters we do query (`turns`, `cost_usd`) get real columns.
- **`doneResult` reads what `runOnce` recorded.** The tools use it to check that a label exists before refunding, and compensation uses `doneResults` to find what to undo.
- **`decideApproval` only updates a pending row.** If two managers click at once, the second gets an error instead of deciding twice: `WHERE status = 'pending'` plus a check of `changes`.
- **WAL mode** lets the approval UI read while the worker writes.

## What's next

We have the shape of a task, the checkpoints that let it resume, a way to run a side effect exactly once, and a database to keep it all in. Nothing talks to the outside world yet. [The tools](info:agent-tools) adds Larkspur's systems and the tools the model uses to act on them.

## Summary

- Keep task state in the database, not in memory, so a task can resume from any checkpoint.
- Checkpoint after every step, and record a side effect as started before it runs and done after.
- Key idempotent side effects by business identity (task, action, order, items), not by tool call ID.
- A synchronous embedded database (`node:sqlite`) is enough for one worker; the same schema moves to Postgres later.
