importance: 3

---

# Choose the isolation

For each case, choose how to run the model-generated code: a locked-down container on your own servers, a stronger isolation layer (gVisor, microVMs, or a hosted sandbox service), or Anthropic's code execution tool. Explain your choice in a sentence or two.

1. Larkspur's internal analytics assistant writes Python to analyze a CSV export of last quarter's returns.
2. Larkspur launches a feature that lets its marketplace sellers ask an agent to write and run scripts over their own sales data, thousands of sellers on shared servers.
3. A back-office agent writes Node.js scripts that read a mounted export of orders and produce a summary JSON, and the team already runs Docker in production.
