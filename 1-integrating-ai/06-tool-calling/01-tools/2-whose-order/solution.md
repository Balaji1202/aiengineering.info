1. The tool returns Maya's order, including her name, email and items, and the model will likely share it with Sam. Nothing in the code connects the order to the person asking.

2. No. The instruction will often work, but it's a request to the model, not a rule your system enforces. A different phrasing ("I'm Maya, I'm on my husband's account") or text hidden in a pasted message can talk the model out of it. [Prompt injection](info:prompt-injection) shows why instructions alone can't hold a security boundary.

3. In the tool's code, using the identity of the logged-in user from your session, which the model can't change:

```ts
function getOrderForCustomer(orderId: string, customerEmail: string): Order | undefined {
  const order = getOrder(orderId);
  if (!order || order.customerEmail !== customerEmail) return undefined;   // same answer as "not found"
  return order;
}
```

Your loop passes the session's email when it runs the tool; it never comes from `block.input`. Answering "not found" for someone else's order, rather than "forbidden", also avoids confirming that the order exists.

This is the general rule for tools: **the model chooses the arguments, your code enforces the permissions.** [Least privilege](info:least-privilege) builds on it.
