importance: 3

---

# Which plan is better?

Two runs of the planning agent got the same task: *"Sam Ortiz (order A-10871) wants to return the brass lamp and says he was charged twice."* Here are their first plans:

**Plan A**
```
[>] Look up order A-10871
[ ] Check the return policy for the lamp
[ ] Check the payment records for a duplicate charge
[ ] Reply to Sam about both issues
```

**Plan B**
```
[>] Read the task
[ ] Think about what Sam wants
[ ] Call get_order
[ ] Parse the order JSON
[ ] Find the lamp in the items
[ ] Call search_policy with "return"
[ ] Call search_policy with "refund"
[ ] Write the answer
```

Which one is better, and why? Is there anything Plan A is missing, given the agent's tools?
