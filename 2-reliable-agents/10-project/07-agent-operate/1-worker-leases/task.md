importance: 4

---

# Two workers, one task

You want to run two worker processes against the same database, so a deploy or a crash of one doesn't stop returns. On startup both read every `running` task and call `runTask`. What goes wrong?

Add **leases**: before running a task, a worker must claim it for a limited time; while the lease is live, no other worker can claim it; a lease that expires (because its worker died) can be claimed again.

Write `src/lease.ts` with:

- `addLeaseColumns(db)`: adds `lease_owner` and `lease_until` to `tasks` if they're missing.
- `claim(db, taskId, owner, ms, now = Date.now())`: returns `true` if this worker now holds the lease.
- `release(db, taskId, owner)`.

Then show how `worker.ts` uses them. Test with two worker names and explicit `now` values, no real waiting.
