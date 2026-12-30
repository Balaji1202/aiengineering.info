importance: 3

---

# What changes on every request?

This template builds the system prompt for Larkspur's assistant:

```ts
export function supportSystem(agentName: string, policy: string): string {
  return `You are helping ${agentName}, a Larkspur Home support agent.
Current time: ${new Date().toISOString()}
Request ID: ${crypto.randomUUID()}

<policy>
${policy}
</policy>

Draft replies to customer emails using only the policy above.`;
}
```

Which parts make the system prompt different from one request to the next? Why does that matter, and how would you restructure the template?
