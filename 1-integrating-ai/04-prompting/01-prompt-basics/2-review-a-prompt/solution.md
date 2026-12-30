Problems:

1. **Hype instead of a task.** "The BEST customer service AI in the world" says nothing about what to do. Who is the reader? Is the answer sent directly, or reviewed by a person?
2. **Shouting.** Capitals and exclamation marks don't make rules stronger; on current models they can make behavior rigid.
3. **Only negative instructions.** "Don't write long answers" and "don't make up policies" say what to avoid, not what to do.
4. **Missing context.** "Our return policy is on the website": the model can't see the website. Without the policy, "don't make up policies" can't be followed.
5. **A dangerous instruction.** "Customers are always right, so help them as much as possible" pushes the model to agree to refunds the policy doesn't allow.
6. **Data mixed with instructions.** The email is pasted into the middle of the prompt without delimiters, *before* part of the instructions.
7. **No way out.** Nothing says what to do when the policy doesn't cover the question.

A rewrite:

```text
You write first-draft replies to refund requests for Larkspur Home, an online furniture
store. A support agent reviews each draft before it's sent.

Write replies that:
- answer the customer's question in the first sentence;
- follow <policy> exactly; when the policy doesn't allow what the customer asks,
  say so kindly and explain what is possible instead;
- if <policy> doesn't cover the question, say a team member will follow up;
- are under 120 words, in a warm, plain tone.

<policy>
Returns are accepted within 30 days of delivery.
Damaged or defective items get a free return label and a replacement or refund.
Items marked "final sale" can't be returned.
Refunds go to the original payment method in 5-10 business days.
Refunds over $100 need a manager's approval.
</policy>
```

The email then goes in the user message, wrapped in `<email>` tags.

Whether the rewrite is actually better is a question for testing on real emails, not for opinion; see [Prompts as code](info:prompts-as-code).
