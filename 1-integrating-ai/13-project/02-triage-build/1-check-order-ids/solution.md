```ts
import type { Classification, Ticket } from "./types.ts";

// Every string in the email that could be an order ID, normalized to A-12345.
export function orderIdsInText(ticket: Ticket): string[] {
  const text = `${ticket.subject} ${ticket.body}`;
  const ids = [...text.matchAll(/\bA-?(\d{5})\b/gi)].map((m) => `A-${m[1]}`);
  return [...new Set(ids)];
}

// Compares the model's answer with what the regular expression finds.
// Returns a flag for the reviewer, or null when they agree.
export function checkOrderId(ticket: Ticket, classification: Classification): string | null {
  const found = orderIdsInText(ticket);
  const { orderId } = classification;
  if (orderId === null && found.length > 0) return `order_id_missed: text mentions ${found.join(", ")}`;
  if (orderId !== null && !found.includes(orderId)) return `order_id_not_in_text: ${orderId}`;
  if (found.length > 1) return `several_order_ids: ${found.join(", ")}`;
  return null;
}
```

```ts
import { test } from "node:test";
import assert from "node:assert/strict";
import { checkOrderId } from "../src/order-id-check.ts";
import type { Classification, Ticket } from "../src/types.ts";

const ticket = (body: string): Ticket => ({
  id: "T-1", from: "omar.haddad@example.com", subject: "Help", body, receivedAt: "2026-12-29T10:00:00Z",
});
const said = (orderId: string | null): Classification => ({
  category: "returns", urgency: "normal", orderId, summary: "",
});

test("agreement gives no flag, even for a lowercase ID without a dash", () => {
  assert.equal(checkOrderId(ticket("return order a10356 please"), said("A-10356")), null);
});

test("an ID the model missed is flagged", () => {
  assert.equal(checkOrderId(ticket("order A-10356"), said(null)), "order_id_missed: text mentions A-10356");
});

test("an ID that isn't in the text is flagged", () => {
  assert.equal(checkOrderId(ticket("my bookshelf"), said("A-10356")), "order_id_not_in_text: A-10356");
});

test("two IDs are flagged for a human to pick", () => {
  assert.equal(
    checkOrderId(ticket("A-10356 and A-10234"), said("A-10356")),
    "several_order_ids: A-10356, A-10234",
  );
});
```

```bash
node --test test/
```

```
✔ agreement gives no flag, even for a lowercase ID without a dash
✔ an ID the model missed is flagged
✔ an ID that isn't in the text is flagged
✔ two IDs are flagged for a human to pick
```

To use it, call `checkOrderId` in `triageTicket` after classification and push the flag into `routing.flags`.

Why not skip the model and use only the regular expression? For this ID format, the regular expression is hard to beat, and the eval in the next article shows that. The model earns its place on the harder cases: deciding which of two IDs the email is about, or ignoring an ID quoted from someone else's order. Code and model checking each other catch more than either alone, and a disagreement is exactly the kind of thing a human reviewer should see.
