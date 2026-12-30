importance: 5

---

# Cost per completed task

Your agent logs the `usage` of every model call, grouped by task:

```ts
type Usage = { input_tokens: number; output_tokens: number; cache_read_input_tokens: number; cache_creation_input_tokens: number };
type TaskLog = { taskId: string; status: "done" | "failed"; calls: Usage[] };
```

Write `costPerCompletedTask(tasks)` that returns the total spend, the cost per task, and the cost per completed task, using the Opus 5.6 prices from the article.

Test it on three tasks: two that finished in three and two calls, and one that failed after hitting a 12-turn limit. Which of the two averages would you put on a dashboard, and why?
