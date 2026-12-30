importance: 4

---

# Rejections and expiry

Extend the approval code from the article:

1. `decide` takes a fourth argument, `note`. A rejection without a note is refused with an error. The note is stored on the approval and included in the event the agent gets, so it can explain the decision to the customer.
2. Add `expirePending(now: Date, maxAgeHours: number)`. It marks every approval that has been pending longer than `maxAgeHours` as `expired`, sets its task back to `running`, and returns an event for each one, telling the agent that no refund was issued and the task should be escalated.

Test both: reject the $249 refund with a reason, then create a $640 refund request on another order and expire it 30 hours later with a 24-hour limit.
