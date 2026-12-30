importance: 4

---

# Pick the attributes

The returns agent handles a request from Maya Chen (`maya.chen@example.com`, customer key `cust_8812`) about order `A-10234`. A teammate proposes these attributes for the task span:

```ts
span.setAttributes({
  "larkspur.task.id": "R-2207",
  "larkspur.customer.email": "maya.chen@example.com",
  "larkspur.customer.message": "Hi, the oak side table arrived with a cracked leg...",
  "larkspur.order.id": "A-10234",
  "larkspur.refund.amount": 89,
  "larkspur.prompt.version": "returns-v7",
  "larkspur.started_at": new Date().toISOString(),
});
```

Which would you keep, which would you change, and which would you drop? What is one attribute you would add?
