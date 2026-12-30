importance: 4

---

# "Can I talk to a real person?"

Customers who ask for a person must get one, even if the model misses it. Write two pieces of code:

1. `asksForHuman(message: string): boolean`, a rule your code checks on every customer message. It should pass these cases:

```ts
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
```

2. A guard in the tool executor, `runTool(taskId, name, input)`: once `escalate_to_human` has been called for a task, every later tool call for that task returns an error result instead of running.
