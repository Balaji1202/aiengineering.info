1. **Single call.** One input, one output, no decisions. Low value per email, low cost of error (the original stays attached).

2. **Workflow** (a single call per review, run as a batch). The steps are fixed: classify each review, collect the flagged ones. Nobody is waiting, so it can run through the Batches API at half price ([Cost](info:cost)). The cost of error is asymmetric: a missed safety issue is serious, so tune the prompt toward flagging and have a person review the flags.

3. **Workflow.** Extract the order ID (or ask for it), look up the order and the shipment, and write the answer. The path is always the same. An agent would add turns and latency to a question code can route. If the assistant later grows to handle many kinds of questions, routing to several workflows ([Workflow patterns](info:workflow-patterns)) comes before an agent.

4. **Agent, with read-only tools.** The question is open-ended: the agent has to query return rates, notice a pattern, drill into return reasons, perhaps compare with last quarter. You can't draw that decision tree in advance. The value is high (it replaces hours of analyst work), and the cost of error is low and visible, because a person reads the report and can check its numbers. Give it read-only database access, a turn and cost budget, and ask it to show the queries behind every claim.

5. **Workflow,** and not an agent, despite the side effect. The rule is simple ("cancel if not shipped") and must hold every time. One model call extracts the order ID and confirms that the customer is asking to cancel; code checks ownership and shipping status and cancels. Giving a model a `cancel_order` tool and freedom to decide adds risk without adding anything the task needs.

The pattern: open-ended investigation with cheap, visible errors is where agents shine. Fixed rules with expensive errors belong in code, whoever reads the email.
