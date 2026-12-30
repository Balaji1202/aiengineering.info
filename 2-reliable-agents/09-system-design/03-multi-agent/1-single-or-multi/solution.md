1. **One agent.** The steps depend on each other and share state (the order, the label, the refund). Splitting them would mean passing that state between agents, and gain nothing. This is the returns agent from the project.
2. **Lead with subagents.** The work is wide and the pieces are independent: each product's reviews can be read in a separate context, and only a short summary comes back to the lead. One loop would fill its context with raw reviews for 40 products.
3. **One agent, plus a check in code if you need one.** A second "reviewer" agent doubles the cost of every reply. Check what you can in code (does the reply mention the right order ID, a real policy, no other customer's data?). Add an [evaluator-optimizer](info:workflow-patterns) step only if your eval shows it improves replies.
4. **Possibly subagents, but a workflow is likely better.** Three independent lookups do suit parallel work. But the steps are known in advance (fetch three reports, compare), so a parallel workflow in code is cheaper and easier to test than three agents. See [Workflows vs agents](info:workflows-vs-agents).
5. **Not even an agent.** One call with the policy in the prompt answers it.

The rule of thumb: split only when the work is wide, the pieces are independent, and each piece needs enough reading that it would crowd one context.
