```ts
import type { DatabaseSync } from "node:sqlite";
import { openMemory, rememberFact, recallFacts, type Fact } from "./memory-store.ts";

export function forgetCustomer(db: DatabaseSync, customerEmail: string): number {
  const result = db.prepare("DELETE FROM customer_facts WHERE customer_email = ?").run(customerEmail);
  return Number(result.changes);
}

export function recallRecentFacts(db: DatabaseSync, customerEmail: string, maxAgeDays: number, limit = 10): Fact[] {
  const cutoff = new Date(Date.now() - maxAgeDays * 86_400_000).toISOString();
  const rows = db.prepare(`SELECT id, fact, source, created_at AS createdAt
                           FROM customer_facts
                           WHERE customer_email = ? AND created_at >= ?
                           ORDER BY created_at DESC, id DESC LIMIT ?`).all(customerEmail, cutoff, limit);
  return rows.map((row) => ({ ...row }) as Fact);
}
```

`run()` returns the number of affected rows in `changes`. It can be a `number` or a `bigint`, so `Number(...)` makes the return type simple.

The test backdates one fact by editing its `created_at`:

```ts
const db = openMemory(":memory:");
rememberFact(db, "maya.chen@example.com", "Prefers replacements over refunds", "ticket T-5512");
rememberFact(db, "maya.chen@example.com", "Lives in a rented apartment", "ticket T-4100");
db.prepare("UPDATE customer_facts SET created_at = ? WHERE source = ?")
  .run(new Date(Date.now() - 400 * 86_400_000).toISOString(), "ticket T-4100");

console.log(recallRecentFacts(db, "maya.chen@example.com", 365).map((f) => f.fact));
console.log(forgetCustomer(db, "maya.chen@example.com"));
console.log(recallFacts(db, "maya.chen@example.com"));
```

```
[ 'Prefers replacements over refunds' ]
2
[]
```

In a real system, deleting memory is only part of honoring a deletion request: the same customer's data may also be in task records, transcripts, logs and traces. That's a strong argument for the habits from [Logging](info:logging) and [Tracing](info:tracing): opaque IDs in logs and traces leave far fewer places to clean up. [Data leakage](info:data-leakage) covers retention in more depth.
