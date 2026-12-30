importance: 4

---

# The worst-case wait

Larkspur's chat widget calls the model to suggest a reply while the support agent types. The code uses this client:

```ts
const client = new Anthropic({ timeout: 60_000, maxRetries: 2 });
```

The product manager says a suggestion that arrives after 20 seconds is useless.

1. If the API never answers, roughly how long does one `client.messages.create` call take before it throws, and which error does it throw?
2. Change the code so that no suggestion request takes longer than 20 seconds in total, retries included.
