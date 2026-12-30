importance: 4

---

# Find stuck tasks

Returns over $100 wait in `awaiting_approval` until a manager approves them. The support lead wants a list of tasks that have been waiting for more than two hours, oldest first.

Using the task store from the article, write:

```ts
function findStaleTasks(db: DatabaseSync, status: ReturnTask["status"], olderThanMinutes: number): string[]
```

It returns the IDs of tasks in the given status whose `updated_at` is older than the given number of minutes.
