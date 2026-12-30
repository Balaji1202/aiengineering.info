importance: 3

---

# Which models can I use?

Write `models.ts` that lists every model available to your account, with its ID, context window and maximum output, one per line:

```
claude-opus-5-6        context 1,000,000  max output 128,000
...
```

Use the Models API through the SDK, not a hard-coded list. Some fields can be `null`; print `?` for those.
