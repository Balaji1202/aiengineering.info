importance: 3

---

# Batch or not?

For each Larkspur job, decide whether to use the Message Batches API, normal calls, or batches for some steps and normal calls for others. Where it helps, estimate the saving with `claude-opus-5-6` at $4 per million input tokens and $20 per million output tokens.

1. Re-running the 24-case triage eval after every prompt change, about ten times a day while a developer tunes the prompt.
2. The nightly eval over 600 cases, which posts its report to the team channel by 8 a.m.
3. Summarizing each of the day's 3,000 tickets (about 700 input and 120 output tokens each), then writing one report of the day's top themes from the summaries.
4. The returns agent processing the 200 return requests that piled up during an outage.
