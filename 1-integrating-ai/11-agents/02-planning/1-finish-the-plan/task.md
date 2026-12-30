importance: 4

---

# Don't stop with an unfinished plan

Sometimes the agent answers (`end_turn`) while its plan still has `pending` or `in_progress` steps. Maybe the steps weren't needed, or maybe it forgot them.

Change `runPlanningAgent` so that when the model ends its turn with unfinished steps, the harness sends **one** reminder listing them and lets the agent continue. If the agent ends its turn again, accept the answer.

Why only one reminder?
