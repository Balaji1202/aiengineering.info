importance: 4

---

# Find unfinished tasks at startup

When a worker starts, it should resume every task that was interrupted. Write:

```ts
function listUnfinishedTasks(db: DatabaseSync): string[]
```

It returns the IDs of tasks whose **latest** checkpoint has `status: "running"`, oldest first. A task with an older `running` checkpoint and a newer `done` one is finished and must not be listed.

Hint: SQLite's `json_extract(state, '$.status')` reads a field from the JSON column.
