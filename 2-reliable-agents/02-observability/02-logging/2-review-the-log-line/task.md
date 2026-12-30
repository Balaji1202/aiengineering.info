importance: 3

---

# Review the log line

A teammate added this line to the returns agent:

```ts
console.log(`Refund done for ${order.customerEmail}: ${JSON.stringify(response)}`);
```

`response` is the full `Anthropic.Message` returned by the model call that decided on the refund. List the problems and rewrite the line using the article's `log` function.
