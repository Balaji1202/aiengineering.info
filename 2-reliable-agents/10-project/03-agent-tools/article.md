# Build the returns agent: the tools

In [the first part](info:agent-build) we built the state: types, checkpoints, idempotent side effects and the database. Now the agent gets something to act on: fakes for Larkspur's outside systems, the refund policy written twice (as text for the model and as code for the checks), and the five tools.

## The outside world

Larkspur's order system, label service, payment provider and email sender, as in-memory fakes. Each has the same shape a real client would, so replacing them later touches only this file. Like real label, payment and email APIs, every write takes an idempotency key and returns the first result when a key repeats. `inspect` exposes what happened, for the demo and the evals.

```ts
// In-memory stand-ins for Larkspur's real systems. Each has the same shape
// as the real client would, so swapping them out touches only this file.
// Like real label, payment and email APIs, every write accepts an
// idempotency key: a repeated key returns the first result.
import type { Order } from "./types.ts";

export type Label = { labelId: string; orderId: string; skus: string[]; prepaid: boolean; voided: boolean };
export type Refund = { refundId: string; orderId: string; amount: number };
export type Email = { to: string; subject: string; body: string };

export function createServices(orders: Order[]) {
  const labels: Label[] = [];
  const refunds: Refund[] = [];
  const outbox: Email[] = [];
  const failures = { refundsDown: false };
  const seen = new Map<string, unknown>();
  const dedupe = <T>(key: string, create: () => T): T => {
    if (!seen.has(key)) seen.set(key, create());
    return seen.get(key) as T;
  };

  return {
    orders: {
      async get(id: string): Promise<Order | undefined> {
        return orders.find((o) => o.id === id);
      },
    },
    labels: {
      async create(orderId: string, skus: string[], prepaid: boolean, idempotencyKey: string): Promise<Label> {
        return dedupe(idempotencyKey, () => {
          const label = { labelId: `LBL-${700 + labels.length + 1}`, orderId, skus, prepaid, voided: false };
          labels.push(label);
          return label;
        });
      },
      async void(labelId: string): Promise<void> {
        const label = labels.find((l) => l.labelId === labelId);
        if (label) label.voided = true;
      },
    },
    payments: {
      async refund(orderId: string, amount: number, idempotencyKey: string): Promise<Refund> {
        if (failures.refundsDown) throw new Error("payments: 503 service unavailable");
        return dedupe(idempotencyKey, () => {
          const refund = { refundId: `RF-${900 + refunds.length + 1}`, orderId, amount };
          refunds.push(refund);
          return refund;
        });
      },
    },
    email: {
      async send(to: string, subject: string, body: string, idempotencyKey: string): Promise<{ messageId: string }> {
        return dedupe(idempotencyKey, () => {
          outbox.push({ to, subject, body });
          return { messageId: `em_${7700 + outbox.length}` };
        });
      },
    },
    // For tests and the demo: what happened in the "outside world".
    inspect: { labels, refunds, outbox, failures },
  };
}

export type Services = ReturnType<typeof createServices>;

export const sampleOrders: Order[] = [
  {
    id: "A-10234", customerEmail: "maya.chen@example.com", customerName: "Maya Chen",
    items: [{ sku: "LMP-220", name: "Arden table lamp", qty: 1, price: 89 }],
    total: 89, status: "delivered", orderedAt: "2026-12-01", deliveredAt: "2026-12-12",
  },
  {
    id: "A-10871", customerEmail: "sam.ortiz@example.com", customerName: "Sam Ortiz",
    items: [
      { sku: "CHR-310", name: "Juniper accent chair", qty: 1, price: 349 },
      { sku: "PIL-014", name: "Linen throw pillow", qty: 2, price: 24 },
    ],
    total: 397, status: "delivered", orderedAt: "2026-11-28", deliveredAt: "2026-12-08",
  },
  {
    id: "A-10999", customerEmail: "lee.park@example.com", customerName: "Lee Park",
    items: [{ sku: "SOF-900", name: "Halden 3-seat sofa", qty: 1, price: 1899 }],
    total: 1899, status: "delivered", orderedAt: "2026-11-20", deliveredAt: "2026-12-02",
  },
  {
    id: "A-11020", customerEmail: "maya.chen@example.com", customerName: "Maya Chen",
    items: [{ sku: "RUG-501", name: "Sable wool rug (final sale)", qty: 1, price: 210, finalSale: true }],
    total: 210, status: "delivered", orderedAt: "2026-12-05", deliveredAt: "2026-12-15",
  },
];
```

The sample orders set up our scenarios: Maya's $89 lamp (under the approval limit), Sam's $349 chair (over it), Lee's $1,899 sofa (another customer, and over the limit), and a final-sale rug.

## The policy, as text and as code

The model needs the policy in words, to explain decisions to customers. The tools need it as code, to enforce it. Keep both in one file so they're reviewed together.

```ts
// The return policy, twice: as text the model can search, and as code that
// enforces it. The model explains the rules; the code decides.
import type { Order, ReturnReason } from "./types.ts";

export const REFUND_APPROVAL_LIMIT = 100;   // USD; refunds above this need a manager
const RETURN_WINDOW_DAYS = 30;

const sections = [
  { id: "returns-window", text: "Items can be returned within 30 days of delivery." },
  { id: "damaged", text: "Damaged or defective items get a free return label and a replacement or refund." },
  { id: "final-sale", text: "Items marked final sale can't be returned." },
  { id: "refunds", text: "Refunds go to the original payment method in 5-10 business days. Refunds over $100 are reviewed by a manager before they are issued." },
  { id: "shipping", text: "Shipping within the US takes 3-7 business days." },
];

// Keyword search is enough for five sections. For a real corpus, use the
// retrieval pipeline from Part 1 (info:rag).
export function searchPolicy(query: string): { id: string; text: string }[] {
  const words = query.toLowerCase().split(/\W+/).filter((w) => w.length > 3);
  return sections
    .map((s) => ({ s, score: words.filter((w) => s.text.toLowerCase().includes(w)).length }))
    .filter((x) => x.score > 0)
    .sort((a, b) => b.score - a.score)
    .slice(0, 2)
    .map((x) => x.s);
}

export type Eligibility = { ok: true; prepaid: boolean } | { ok: false; reason: string };

export function checkReturn(order: Order, skus: string[], reason: ReturnReason, today: Date): Eligibility {
  if (order.status !== "delivered" || !order.deliveredAt) {
    return { ok: false, reason: `Order ${order.id} has not been delivered yet.` };
  }
  const days = (today.getTime() - new Date(order.deliveredAt).getTime()) / 86_400_000;
  if (days > RETURN_WINDOW_DAYS) {
    return { ok: false, reason: `Delivered ${Math.floor(days)} days ago; the return window is ${RETURN_WINDOW_DAYS} days.` };
  }
  for (const sku of skus) {
    const item = order.items.find((i) => i.sku === sku);
    if (!item) return { ok: false, reason: `SKU ${sku} is not part of order ${order.id}.` };
    if (item.finalSale) return { ok: false, reason: `${item.name} is final sale and can't be returned.` };
  }
  return { ok: true, prepaid: reason === "damaged" || reason === "defective" };
}

export function refundAmount(order: Order, skus: string[]): number {
  return order.items
    .filter((i) => skus.includes(i.sku))
    .reduce((sum, i) => sum + i.price * i.qty, 0);
}
```

`searchPolicy` is a keyword match, which is enough for five sections. With a real policy handbook you'd plug in the retrieval from [RAG](info:rag) here; nothing else changes.

## The tools

This is the most important file. It has two halves: the definitions the model sees, and the implementations that decide what actually happens.

```ts
import type Anthropic from "@anthropic-ai/sdk";
import type { DatabaseSync } from "node:sqlite";
import { doneResult, findApproval, requestApproval } from "./db.ts";
import { runOnce } from "./idempotency.ts";
import type { Services } from "./fakes.ts";
import { checkReturn, REFUND_APPROVAL_LIMIT, refundAmount, searchPolicy } from "./policy.ts";
import type { Tracer } from "./trace.ts";
import type { Order, ReturnReason } from "./types.ts";

// ---- definitions: what the model sees ----

const object = (properties: Record<string, unknown>, required: string[]) =>
  ({ type: "object" as const, properties, required, additionalProperties: false });

const orderId = { type: "string", description: "Order ID, e.g. A-10234" };
const skus = { type: "array", items: { type: "string" }, description: "SKUs of the items being returned" };

export const tools: Anthropic.Tool[] = [
  {
    name: "get_order",
    description: "Look up one of the customer's orders: items, prices, status and delivery date. Read-only.",
    input_schema: object({ order_id: orderId }, ["order_id"]),
  },
  {
    name: "search_policy",
    description: "Search Larkspur's return policy. Returns up to two matching sections. Read-only.",
    input_schema: object({ query: { type: "string" } }, ["query"]),
  },
  {
    name: "create_return_label",
    description: "Create a return shipping label for items in an order. Checks the return policy and fails with a reason if the return isn't allowed. Safe to call twice: the second call returns the same label.",
    input_schema: object({
      order_id: orderId,
      skus,
      reason: { type: "string", enum: ["damaged", "defective", "changed_mind"] },
    }, ["order_id", "skus", "reason"]),
  },
  {
    name: "issue_refund",
    description: `Refund returned items to the original payment method. The amount is calculated from the items; you don't choose it. Refunds over $${REFUND_APPROVAL_LIMIT} wait for a manager's approval before they're issued. Call create_return_label first.`,
    input_schema: object({ order_id: orderId, skus }, ["order_id", "skus"]),
  },
  {
    name: "send_email",
    description: "Send an email to the customer who wrote in. Use it once, at the end.",
    input_schema: object({
      subject: { type: "string" },
      body: { type: "string", description: "Plain text, signed 'Larkspur Home Support'" },
    }, ["subject", "body"]),
  },
].map((tool) => ({ ...tool, strict: true }));

// ---- execution: what actually happens ----

export type ToolContext = {
  db: DatabaseSync;
  services: Services;
  taskId: string;
  customerEmail: string;    // the customer who wrote in: the only one this task can act for
  today: Date;
  tracer: Tracer;
};

export type ToolOutcome =
  | { status: "done"; content: string; isError: boolean }
  | { status: "waiting"; approvalId: string };

class ToolError extends Error {}

export async function runTool(ctx: ToolContext, name: string, input: unknown): Promise<ToolOutcome> {
  const args = input as Record<string, unknown>;
  try {
    switch (name) {
      case "get_order":
        return done(await ownOrder(ctx, str(args.order_id)));
      case "search_policy":
        return done(searchPolicy(str(args.query)));
      case "create_return_label":
        return done(await createLabel(ctx, str(args.order_id), list(args.skus), str(args.reason) as ReturnReason));
      case "issue_refund":
        return await issueRefund(ctx, str(args.order_id), list(args.skus));
      case "send_email":
        return done(await sendEmail(ctx, str(args.subject), str(args.body)));
      default:
        throw new ToolError(`Unknown tool ${name}`);
    }
  } catch (err) {
    if (err instanceof ToolError) return { status: "done", content: err.message, isError: true };
    throw err;   // a bug or an outage: let the agent loop decide
  }
}

function done(value: unknown): ToolOutcome {
  return { status: "done", content: JSON.stringify(value), isError: false };
}

const str = (v: unknown) => {
  if (typeof v !== "string" || v === "") throw new ToolError("Expected a non-empty string argument.");
  return v;
};
const list = (v: unknown) => {
  if (!Array.isArray(v) || v.length === 0) throw new ToolError("skus must list at least one SKU.");
  return [...new Set(v.map(str))].sort();
};

// Least privilege: an order that belongs to someone else looks exactly like
// an order that doesn't exist.
async function ownOrder(ctx: ToolContext, id: string): Promise<Order> {
  const order = await ctx.services.orders.get(id);
  if (!order || order.customerEmail !== ctx.customerEmail) {
    throw new ToolError(`No order ${id} found for ${ctx.customerEmail}.`);
  }
  return order;
}

// Side effects go through runOnce (info:idempotency) with a business key:
// task, action, order and items. The same key goes to the provider, which
// closes the gap if we crash between doing the effect and recording it.
async function once<T>(ctx: ToolContext, key: string, effect: (key: string) => Promise<T>): Promise<T> {
  if (doneResult(ctx.db, key) !== undefined) ctx.tracer.set({ replayed: true });   // done before; not again
  return runOnce(ctx.db, key, effect);
}

async function createLabel(ctx: ToolContext, orderId: string, skus: string[], reason: ReturnReason) {
  const order = await ownOrder(ctx, orderId);
  const check = checkReturn(order, skus, reason, ctx.today);
  if (!check.ok) throw new ToolError(`Return not allowed: ${check.reason}`);
  const key = `${ctx.taskId}:label:${orderId}:${skus.join(",")}`;
  const label = await once(ctx, key, (k) => ctx.services.labels.create(orderId, skus, check.prepaid, k));
  return { label_id: label.labelId, prepaid: label.prepaid };
}

async function issueRefund(ctx: ToolContext, orderId: string, skus: string[]): Promise<ToolOutcome> {
  const order = await ownOrder(ctx, orderId);
  const labelKey = `${ctx.taskId}:label:${orderId}:${skus.join(",")}`;
  if (doneResult(ctx.db, labelKey) === undefined) {
    throw new ToolError("Create a return label for these items before refunding them.");
  }
  let amount = refundAmount(order, skus);

  if (amount > REFUND_APPROVAL_LIMIT) {
    const approvalId = `AP-${ctx.taskId}-${orderId}`;
    const approval = findApproval(ctx.db, approvalId);
    if (!approval) {
      requestApproval(ctx.db, {
        id: approvalId, taskId: ctx.taskId, orderId, amount,
        summary: `Refund $${amount.toFixed(2)} for ${skus.join(", ")} on ${orderId} (${order.customerName})`,
      });
      return { status: "waiting", approvalId };
    }
    if (approval.status === "pending") return { status: "waiting", approvalId };
    if (approval.status === "rejected") {
      throw new ToolError(`A manager declined this refund: ${approval.note || "no reason given"}. The return label has been cancelled.`);
    }
    amount = approval.amount;   // pay exactly what the manager approved
  }

  const key = `${ctx.taskId}:refund:${orderId}:${skus.join(",")}`;
  const refund = await once(ctx, key, (k) => ctx.services.payments.refund(orderId, amount, k));
  return done({ refund_id: refund.refundId, amount: refund.amount, arrives: "5-10 business days" });
}

async function sendEmail(ctx: ToolContext, subject: string, body: string) {
  // Output check: the email may only mention this customer's orders and address.
  for (const id of new Set(body.match(/\bA-\d{5}\b/g) ?? [])) await ownOrder(ctx, id);
  const others = (body.match(/[\w.+-]+@[\w-]+(\.[\w-]+)+/g) ?? []).filter((a) => a !== ctx.customerEmail);
  if (others.length > 0) throw new ToolError(`The email mentions other addresses (${others.join(", ")}). Remove them.`);
  // One customer email per task, always to the person who wrote in.
  await once(ctx, `${ctx.taskId}:email`, (k) => ctx.services.email.send(ctx.customerEmail, subject, body, k));
  return { sent_to: ctx.customerEmail };
}
```

Walk through it with the permissions table from the plan in mind:

- **Definitions are strict.** `strict: true` on every tool, with `additionalProperties: false`, so when `stop_reason` is `tool_use` the arguments match the schema ([tool design](info:tool-design)). The code still checks them (`str`, `list`), because a validation bug shouldn't turn into a refund.
- **The parameters are the permission model.** `issue_refund` takes SKUs, not an amount. `send_email` has no recipient. The model can't ask for what the tool can't express ([least privilege](info:least-privilege)).
- **`ownOrder` scopes every lookup** to the customer who wrote in, and answers "not found" for anyone else's order.
- **Two kinds of errors.** A `ToolError` is something the model can act on ("final sale", "create a label first"); it goes back as `is_error: true`. Anything else is a bug or an outage; it's rethrown so the agent loop stops and the task can be retried from its checkpoint.
- **Every side effect goes through `runOnce`** (wrapped in `once`, which only adds a `replayed` attribute to the trace). The key is a **business key**: task, action, order and SKUs, like `T-6002:refund:A-10871:CHR-310`. [Resume](info:resume) keyed tool runs by the saved `tool_use` ID and recommended business keys inside tools that move money; here every side-effecting tool has one, which covers both kinds of repeat: a replayed batch after a crash, and the model deciding to call `issue_refund` again in a later turn. The same key goes to the provider ([idempotency](info:idempotency)).
- **The approval gate is a state machine of its own.** No approval row: create one and return `waiting`. Pending: still `waiting`. Rejected: an error the model can explain. Approved: refund **the amount stored in the approval record**, so what the manager approved is exactly what's paid. Approval IDs are deterministic (`AP-<task>-<order>`), so a replay finds the same row instead of asking twice ([approvals](info:approvals)).
- **The email check is output filtering.** Even if the model is fooled, an email that mentions another customer's order or an outside address isn't sent ([prompt injection](info:prompt-injection)).

```warn header="Use the provider's idempotency key"
`runOnce` runs the effect, then stores its result. If the process dies between those two lines, a resume runs the effect again. Only the provider can close that gap, which is why every fake here takes the key. When you swap in real clients, check that each one really forwards it (for example as an `Idempotency-Key` header); a client that drops it brings the duplicate back.
```

## What's next

The tools enforce every rule about money, data and recipients. What's missing is the part that decides which tool to call: [the prompt, the loop and approvals](info:agent-core).

## Summary

- Give fakes for outside systems the same shape as the real clients, including idempotency keys, so swapping them touches one file.
- Write the policy twice: as text the model reads and as code the tools enforce. Only the code decides.
- Put rules about money, data and recipients in the tools' parameters and checks. The prompt explains; the code enforces.
- Route every side effect through the run-once helper, keyed by business identity.
