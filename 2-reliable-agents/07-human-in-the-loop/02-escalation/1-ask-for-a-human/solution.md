```ts
function asksForHuman(message: string): boolean {
  const text = message.toLowerCase();
  return /\b(real|actual|live) (person|human|agent)\b/.test(text) ||
    /\b(talk|speak|chat) (to|with) (a |an |someone|somebody|a human|a person|an agent|a manager|customer service)/.test(text) ||
    /\b(human|manager|supervisor),? please\b/.test(text) ||
    /\bnot (a|another) (bot|robot)\b/.test(text);
}

const tests: [string, boolean][] = [
  ["Can I talk to a real person?", true],
  ["I want to speak with a manager about this.", true],
  ["Human please.", true],
  ["Stop. I want a live agent.", true],
  ["Please let me chat with someone who can actually help", true],
  ["I'm tired of talking to a bot, not another bot please", true],
  ["My table arrived cracked, order A-10234.", false],
  ["The person who delivered it was very kind.", false],
  ["Can you tell me how to talk to the carrier about pickup?", false],
];

for (const [msg, expected] of tests) {
  console.log(`${asksForHuman(msg) === expected ? "pass" : "FAIL"}  ${msg}`);
}

// --- the executor guard ---
const escalated = new Set<string>();

function runTool(taskId: string, name: string, input: unknown) {
  if (escalated.has(taskId)) {
    return { is_error: true, content: "This case was handed to a human. Do not take any more actions on it." };
  }
  if (name === "escalate_to_human") {
    escalated.add(taskId);
    return { content: "Escalated. Tell the customer a team member will reply within one business day." };
  }
  return { content: `ran ${name} with ${JSON.stringify(input)}` };
}

console.log(runTool("task-9", "escalate_to_human", { reason: "customer_request" }));
console.log(runTool("task-9", "issue_refund", { orderId: "A-10234", amount: 89 }));
```

```
pass  Can I talk to a real person?
pass  I want to speak with a manager about this.
pass  Human please.
pass  Stop. I want a live agent.
pass  Please let me chat with someone who can actually help
pass  I'm tired of talking to a bot, not another bot please
pass  My table arrived cracked, order A-10234.
pass  The person who delivered it was very kind.
pass  Can you tell me how to talk to the carrier about pickup?
{
  content: 'Escalated. Tell the customer a team member will reply within one business day.'
}
{
  is_error: true,
  content: 'This case was handed to a human. Do not take any more actions on it.'
}
```

About the rule: a regex can't understand every phrasing, and that's acceptable because it's a safety net, not the only check. The model has the `escalate_to_human` tool with `customer_request` as a reason, and catches the phrasings the rule misses ("is there anyone there who isn't automated?"). The rule guarantees the common ones work every time. Lean towards false positives: escalating a customer who didn't ask costs a little time; ignoring one who did costs their trust. Add every miss you find in production to the test list.

About the guard: in production, the `escalated` set is the task's `status` column in your database, so the guard still holds after a restart or on another worker. The error message tells the model what's going on, so it says something sensible to the customer instead of retrying.
