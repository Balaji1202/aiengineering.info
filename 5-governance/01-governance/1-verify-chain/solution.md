First, move the hash computation from `record` into a helper, so that writing and verifying use exactly the same formula:

```ts
function hashOf(prevHash: string, at: string, subject: string, actor: string, action: string, model: string, promptVersion: string, details: string): string {
  return createHash("sha256").update([prevHash, at, subject, actor, action, model, promptVersion, details].join("|")).digest("hex");
}
```

In `record`, compute `const hash = hashOf(prevHash, at, event.subject, event.actor, event.action, event.model ?? "", event.promptVersion ?? "", details);`. Then:

```ts
type AuditRow = {
  id: number; at: string; subject: string; actor: string; action: string;
  model: string | null; prompt_version: string | null; details: string; prev_hash: string; hash: string;
};

function verifyChain(): { ok: true } | { ok: false; brokenAt: number } {
  const rows = db.prepare("SELECT * FROM audit_log ORDER BY id").all() as AuditRow[];
  let expectedPrev = "genesis";

  for (const row of rows) {
    const recomputed = hashOf(row.prev_hash, row.at, row.subject, row.actor, row.action, row.model ?? "", row.prompt_version ?? "", row.details);
    if (row.prev_hash !== expectedPrev || row.hash !== recomputed) {
      return { ok: false, brokenAt: row.id };
    }
    expectedPrev = row.hash;
  }
  return { ok: true };
}

record({ subject: "ticket:T-5512", actor: "agent:returns", action: "tool.issue_refund.requested", details: { orderId: "A-10234", amountUsd: 189 } });
record({ subject: "ticket:T-5512", actor: "user:manager-17", action: "approval.granted", details: { orderId: "A-10234", amountUsd: 189 } });
record({ subject: "ticket:T-5512", actor: "agent:returns", action: "tool.issue_refund.done", details: { orderId: "A-10234", amountUsd: 189 } });

console.log(verifyChain());   // { ok: true }

db.prepare("UPDATE audit_log SET details = ? WHERE id = 2").run(JSON.stringify({ orderId: "A-10234", amountUsd: 1890 }));
console.log(verifyChain());   // { ok: false, brokenAt: 2 }

db.prepare("DELETE FROM audit_log WHERE id = 2").run();
console.log(verifyChain());   // { ok: false, brokenAt: 3 }
```

Each row is checked two ways:

- **Its own hash.** Recomputing it from the stored fields catches an edited row: the `UPDATE` changed `details`, so row 2's stored hash no longer matches.
- **Its link to the previous row.** `prev_hash` must equal the hash of the row before it. After the `DELETE`, row 3 points to a hash that's no longer its predecessor's, so the break shows up at row 3.

The limits are worth knowing. Someone with full write access could rewrite the *whole* chain from the edited row onward, recomputing every hash. To guard against that, periodically copy the latest hash somewhere the application can't write (another system, a write-once storage bucket, a signed daily report). And remember that detection isn't prevention: database permissions that forbid `UPDATE` and `DELETE` on the table are the first line of defense.
