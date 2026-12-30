importance: 5

---

# Port it from Java

Here is some Java from Larkspur's old support system:

```java
enum Urgency { LOW, NORMAL, HIGH }

record Ticket(String id, String from, String subject, String body, String receivedAt) {}

record TriagedTicket(Ticket ticket, Urgency urgency, Optional<String> orderId) {
  boolean needsCallback() {
    return urgency == Urgency.HIGH && orderId.isPresent();
  }
}
```

Write the TypeScript equivalent in the style of this course: no `enum`, no classes for data. `needsCallback` becomes a plain function. Check that it returns `true` for a high-urgency ticket with an order ID and `false` when the order ID is missing.
