| Design choice | How it leaks | Fix |
|---|---|---|
| Full customer record in the system prompt | Sends far more personal data to the provider than needed; any of it can come back out in a reply, including under prompt injection. | Give the model a `get_order_status(orderId)` tool that returns only status, carrier and dates for the session's customer. |
| Full request/response logs, shared, one year | A second copy of customers' data in a widely accessible place, kept long after it's useful. | Log metadata (IDs, tokens, latency, tool names). If content is needed for debugging, redact it and keep it in a restricted store for days, not a year. |
| Cache keyed by question text | "Where is my order?" from Sam gets Maya's answer, with her order number and delivery date. | Don't share cached answers that depend on the customer. Cache only generic answers, or include the customer ID in the key. |
| `lookup_tracking(trackingUrl)` fetches any URL | A model steered by injected text can put data in a URL's query string and send it anywhere. | Take `carrier` (enum) and `trackingNumber`, and build the URL in code. |
| Receipt photos kept forever | Receipts can show card digits, addresses and purchase history; "forever" turns a short-lived need into a long-term liability. | Extract the fields you need, then delete the image after a short period. Set a retention policy for all stored conversation data. |

A sixth point that applies to all of them: check your model provider's data retention terms for the model you use, and make sure they fit what you've promised customers.
