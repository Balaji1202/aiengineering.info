importance: 3

---

# Check the model at startup

Larkspur's triage service reads its model ID from the `TRIAGE_MODEL` environment variable (default `claude-opus-5-6`). A typo there, or a model that was retired, should stop the service at startup, not fail on the first customer ticket.

Write `checkModel(id)` that uses the Models API to:

- throw a clear error if the model doesn't exist or isn't available;
- throw if it's retired, and warn (with the retirement date) if it's deprecated;
- throw if it doesn't support structured outputs, which the service needs;
- otherwise print the model's display name and context window.
