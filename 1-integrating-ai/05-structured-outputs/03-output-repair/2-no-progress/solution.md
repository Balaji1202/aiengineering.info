```ts
export async function triageWithRepair(ticket: string, maxAttempts = 3): Promise<Result> {
  const messages: Anthropic.MessageParam[] = [
    { role: "user", content: `Classify this support ticket.\n\n<ticket>\n${ticket}\n</ticket>` },
  ];
  let previousProblems = "";

  for (let attempt = 1; attempt <= maxAttempts; attempt++) {
    const response = await client.messages.create({
      model: "claude-opus-5-6",
      max_tokens: 2000,
      messages,
      output_config: { format },
    });

    if (response.stop_reason === "schema_enforcement_failed") continue;
    if (response.stop_reason !== "end_turn") {
      return { ok: false, reason: `stop_reason: ${response.stop_reason}`, attempts: attempt };
    }

    const text = response.content.findLast((block) => block.type === "text")?.text ?? "";
    const checked = checkTriage(text, ticket);
    if (checked.ok) {
      return { ok: true, triage: checked.triage, attempts: attempt };
    }

    const problems = [...checked.problems].sort().join("\n");
    if (problems === previousProblems) {
      return { ok: false, reason: `no progress: ${checked.problems.join("; ")}`, attempts: attempt };
    }
    previousProblems = problems;

    messages.push(
      { role: "assistant", content: response.content },
      {
        role: "user",
        content: `Your answer has these problems:\n- ${checked.problems.join("\n- ")}\n\nReturn the corrected JSON.`,
      },
    );
  }

  return { ok: false, reason: "no valid answer after repair attempts", attempts: maxAttempts };
}
```

The loop keeps the previous attempt's problems as one string. Sorting before joining makes the comparison independent of the order in which the checks reported them.

"Same problems twice" is a simple, cheap signal of no progress. It's not perfect: the model could alternate between two wrong answers. But it catches the common case where the input itself is the problem. When you see `no progress` reasons in your logs, look at those tickets: they often show a rule in `checkTriage` that's too strict, or a case your schema doesn't cover.
