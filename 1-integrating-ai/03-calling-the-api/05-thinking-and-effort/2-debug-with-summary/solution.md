1. Rerun the same request with `thinking: { type: "adaptive", display: "summarized" }` and read the `thinking` block. The summary often shows which facts the model used and which it ignored. Rerun it a few times: the model's output varies, and one run may not show the problem.

2. The reasoning checks only the 30-day window and never mentions "final sale". The most likely cause is that the model didn't **have** that rule or that fact: the policy text in the prompt doesn't mention final-sale items, or the order data sent to the model doesn't say the armchair is final sale. Check the context first. The fix is to put the missing rule and the missing field in the prompt, then rerun.

   If both were in the prompt and the model still ignored them, make the instruction clearer (for example, list the checks to make in order) and add this case to your eval set so it can't quietly come back.

3. No. More effort helps the model reason better with what it has. It can't invent a policy rule that isn't in the context. It would also make every request slower and more expensive. Fix the context, then use evals to decide whether effort needs to change at all.

As a habit: use the thinking summary as a debugging clue, not as proof. The real fix is almost always in the prompt or the data, and the real check is an eval.
