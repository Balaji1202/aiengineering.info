The question to ask each time is **who decides to use it**: the model (tool), the application (resource), or the user (prompt).

1. **Tool.** The model decides when it needs an order's status, and passes an argument (the ID).
2. **Resource.** The application loads it into context itself, on every conversation; the model doesn't choose it.
3. **Prompt.** The user picks it from a menu; it's a reusable template with an argument (the ticket).
4. **Tool.** It's an action with side effects, chosen by the model during a task. Because it changes something, it should be marked as not read-only and guarded, see [MCP tool design and security](info:mcp-tool-design).
5. **Tool.** The model decides what to search for. A catalog is far too big to load as one resource.
6. **Resource.** It's a document the application attaches when it decides to (during a storm). It could also be a tool (`get_carrier_delays`) if you'd rather let the model decide when to check.

Number 6 shows that the boundary isn't always sharp. When in doubt, a tool is the most widely supported choice: every MCP host supports tools, while support for resources and prompts varies between hosts.
