importance: 3

---

# Keep only recent checkpoints

Each checkpoint stores the whole conversation, so a 30-step task stores 30 growing copies of it. Write:

```ts
function pruneCheckpoints(db: DatabaseSync, taskId: string, keep: number): number
```

It deletes all but the newest `keep` checkpoints of a task and returns how many rows it deleted. `loadCheckpoint` must still return the latest step afterwards.
