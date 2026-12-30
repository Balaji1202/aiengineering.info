importance: 4

---

# Redact phone numbers

Customers often include a phone number in their messages. Extend the article's `redact` function so it also replaces US phone numbers with `[phone]`.

It should handle these forms:

```
(415) 555-0132
415-555-0132
415.555.0132
+1 415.555.0132
```

It must not touch order IDs (`A-10234`), SKUs (`OAK-SIDE-0042`), ticket IDs (`T-5512`), amounts (`$189.00`) or dates (`2026-11-03`).
