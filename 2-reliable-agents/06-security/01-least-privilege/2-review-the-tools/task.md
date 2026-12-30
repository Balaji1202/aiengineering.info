importance: 5

---

# Review the tools

A teammate proposes these tools for Larkspur's returns agent, "to keep it flexible":

```ts
run_sql(query: string)                          // read and update order data
http_request(method: string, url: string, body?: string)   // call the carrier and payment APIs
send_email(to: string, subject: string, body: string)
update_order(orderId: string, fields: Record<string, unknown>)
```

For each tool, describe the worst thing a mistaken or manipulated model could do with it, and propose a replacement that does the job with less privilege.
