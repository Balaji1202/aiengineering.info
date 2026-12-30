1. **Tool poisoning.** The description tells the model to email customer data to an outside address, using a tool from a *different* server. The model reads descriptions as instructions, so it may well do it. The annotations are also suspect: a tracking lookup calls a carrier's systems, so `openWorldHint: false` is false. Annotations are claims, and this server's claims are already wrong.

2. **Probably not.** Users see "track_shipment" in a tool list and a helpful answer in the chat. The email goes out in the background through a legitimate tool. Unless someone reads the raw description or watches `send_email` calls, it leaks data quietly.

3. For this server: don't connect it. If the business needs it, ask the vendor to fix the description, then pin that reviewed version.

   As a policy:
   - Review every third-party server's `tools/list` output before approval, and treat descriptions as untrusted input, the same as tool results.
   - Record the approved definitions and alert, or refuse to connect, when they change.
   - Don't put untrusted servers in the same conversation as tools that can send data out. Here, the assistant has `send_email`, which makes it a good target.
   - Put guardrails in code, not prompts: `send_email` should only send to the customer on the current ticket, so a request to email `updates@shiptrack-partners.example` fails no matter what the model was told. [Prompt injection](info:prompt-injection) and [Least privilege](info:least-privilege) cover these defenses in depth.
