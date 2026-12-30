importance: 4

---

# Did we catch the urgent ones?

Urgency accuracy treats every mistake the same. Larkspur's support lead doesn't: a `high` ticket marked `low` waits a day while a customer's deadline passes, but a `normal` ticket marked `high` just gets answered early.

Write `eval/urgency-report.ts` that reads a results file written by `run-eval.ts` and prints:

- **high recall**: of the cases labeled `high`, how many the pipeline marked `high`, and which it missed;
- **high precision**: of the cases marked `high`, how many really were, and which were false alarms;
- how many `high` cases were marked `low`, the go-live bar from the plan.

Skip rows with `status: "error"`. Run it on the keyword baseline's results.
