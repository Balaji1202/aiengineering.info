1. **Whole corpus in the prompt.** Twelve pages is on the order of thousands of tokens. Send it all with prompt caching; there's nothing to miss, and questions that touch several sections just work. Revisit if the policy grows a lot.
2. **Tool/SQL.** Refund status is a fact in a database, and it changes by the minute. A `get_order` or `get_refund` tool returns the exact current value; similarity search over rows could return the wrong order.
3. **RAG.** A large text corpus where each question needs a few similar cases. Hybrid search helps here, because tickets mention product names and SKUs. Filter by permission and strip or redact personal data from tickets before indexing ([Data leakage](info:data-leakage)).
4. **Workflow over every document.** "Top five reasons" depends on all of this week's returns, not the five most similar ones. Classify each return reason (a cheap model, possibly in a batch), store the labels, and count them with code.
5. **No extra knowledge.** Everything needed is in the draft. Adding retrieval only adds latency and noise. (If the email must quote policy, pass the relevant policy section explicitly.)
6. **RAG.** Far too much text for one prompt, and each question ("how do I attach the legs of the Alder bed?") needs one section of one manual. Chunk by manual and section, keep the product name in every chunk's context header and in metadata, and filter by product when the user names one.

The questions to ask, in order: is it a structured fact (tool)? does it need everything (workflow)? does it all fit (prompt)? Only then RAG.
