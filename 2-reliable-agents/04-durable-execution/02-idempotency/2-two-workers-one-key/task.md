importance: 4

---

# Two workers, one key

The article's `runOnce` handles repeats that happen one after another. Run two at the same time and it fails:

```ts
await Promise.all([
  runOnce(db, "R-2207:label", createLabel),
  runOnce(db, "R-2207:label", createLabel),
]);
```

```
  creating label
  creating label
```

Both calls read the table before either has saved a result, so both run the action. This can happen when a lease expires while the first worker is still working.

Change `runOnce` so that only one caller at a time can hold a key:

- Claim the key in a single SQL statement. Add a `locked_until` column, like the job queue's lease.
- If the key is `done`, return the saved result.
- If another caller holds an unexpired lease on it, throw an `InProgressError`.
- If the lease has expired (the holder crashed), the next caller may take over.
