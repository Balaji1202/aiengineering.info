```ts
type Urgency = "low" | "normal" | "high";

type Ticket = {
  id: string;
  from: string;
  subject: string;
  body: string;
  receivedAt: string;
};

type TriagedTicket = Ticket & { urgency: Urgency; orderId?: string };

function needsCallback(ticket: TriagedTicket): boolean {
  return ticket.urgency === "high" && ticket.orderId !== undefined;
}

const ticket: TriagedTicket = {
  id: "T-5512",
  from: "maya.chen@example.com",
  subject: "Cracked table leg",
  body: "My oak side table (A-10234) arrived broken.",
  receivedAt: "2026-11-04T18:02:00Z",
  urgency: "high",
  orderId: "A-10234",
};

console.log(needsCallback(ticket));                              // true
console.log(needsCallback({ ...ticket, orderId: undefined }));   // false
```

What changed, and why:

- The `enum` became a **union of string literals**. The values are plain strings, so a triaged ticket serializes to JSON (and comes back from a model) without any mapping.
- `Optional<String>` became an **optional field**, `orderId?: string`.
- Instead of nesting a `Ticket` inside, `Ticket & { ... }` is an **intersection type**: a ticket with two extra fields. Either design works; the flat one is easier to read when it's JSON. Nesting (`{ ticket: Ticket; urgency: Urgency; ... }`) would be a fine choice too.
- The method became a **function** that takes the data. Plain data plus functions is the usual TypeScript style for values that travel as JSON.
- `{ ...ticket, orderId: undefined }` is the spread operator: a copy of the object with one field replaced, like a record's "wither" method.
