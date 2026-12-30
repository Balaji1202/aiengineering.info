There's no single right answer, but here's a reasonable starting point:

1. **Haiku.** A simple, high-volume classification. At 20,000 a day the price difference is large, and latency matters for routing. Confirm on an eval that accuracy holds.
2. **Opus.** Multi-step tool use, policy reasoning and money-related actions. Mistakes are expensive, and volume is lower. This is where capability pays for itself.
3. **Haiku**, possibly Sonnet. Picking the best of 10 short passages is a focused task. Try the cheapest first.
4. **Opus** or Sonnet. Low volume, high stakes for the customer relationship, and tone matters. Compare drafts from both.

What would change the choice: **your eval results**. If Haiku misroutes 8% of refund emails on your test set and Sonnet misroutes 1%, Sonnet is cheaper once you count the cost of the errors. If Sonnet's angry-customer replies score as well as Opus's with your reviewers, use Sonnet.

The tier you start with is a guess. The tier you ship is a measurement.
