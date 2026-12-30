importance: 4

---

# Find the leaks

Review this design for a Larkspur feature that answers "where is my order?" questions. List each way personal data could leak, and a fix for each.

- The system prompt includes the full customer record (name, email, phone, address, last 20 orders) "so the model has context".
- Every request and response is logged in full to the team's shared logging service, kept for a year.
- Answers are cached by question text for 10 minutes to save cost: "Where is my order?" is a very common question.
- The agent has a `lookup_tracking(trackingUrl)` tool that fetches any URL.
- Customers can upload a photo of their receipt, which is stored with the conversation forever.
