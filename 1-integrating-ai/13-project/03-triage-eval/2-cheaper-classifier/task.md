importance: 4

---

# Try a cheaper classifier

Classification runs on every ticket and is a short, well-defined task: exactly the kind of work small, fast models are built for. `claude-haiku-5-5` costs a fraction of `claude-opus-5-6` per token (check the [pricing page](https://platform.claude.com/docs/en/about-claude/pricing) for current numbers).

Make the classification model configurable with a `CLASSIFY_MODEL` environment variable, keep `claude-opus-5-6` for drafting, and include the classification model in the results file name. Then describe how you'd decide whether to switch.
