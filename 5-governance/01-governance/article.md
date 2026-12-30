# Governance

Sooner or later, someone will ask questions about your AI feature that have nothing to do with accuracy or latency. A customer asks why their refund was refused. A privacy officer asks where support emails go and how long they're kept. An auditor asks who approved a $900 refund and on what basis. A regulator asks whether customers are told they're talking to an AI.

**Governance** is being able to answer those questions with evidence, not guesses. For an engineer, it mostly comes down to four things you build into the system: knowing what data goes where, recording what happened, following the policies of the providers you use, and documenting what each AI feature does and doesn't do.

This article is an engineer's view. It isn't legal advice: laws differ by country and change, and your company's legal and privacy teams decide how they apply. Your job is to build a system that makes their answers possible.

## Data handling

Start with an inventory. For each AI feature, write down what data flows where. For Larkspur's triage pipeline:

| Data | Sent to | Stored in | Kept for |
|---|---|---|---|
| Ticket text (name, email, address, complaint) | Model provider, in the prompt | Ticket database | Per support policy |
| Order record (items, totals) | Model provider, as a tool result | Orders database | Per finance rules |
| Prompts and responses | Model provider; your trace store | Traces, logs | 30 days |
| Policy documents | Model provider; embeddings provider | Vector store | Until replaced |
| Example tickets | Eval dataset | Git repository | Indefinitely (!) |

That table usually surfaces surprises. The last row is a common one: real customer tickets copied into an eval set, living forever in git. [Eval datasets](info:eval-datasets) covers how to build evals without that.

From the inventory, apply a few rules:

- **Send only what the task needs.** The triage step needs the complaint, not the customer's phone number or full address. Strip or mask fields before they reach a prompt or a log. [Data leakage](info:data-leakage) shows redaction in code.
- **Know the provider's retention.** Every API provider has a policy for how long it keeps your inputs and outputs, and for what purposes. Read it, and record the answer in your inventory. On the Claude API, data retention depends on your organization's arrangements and on the model: some models require the standard retention period, and organizations with a zero-data-retention arrangement can't use those models without approval. The [API and data retention docs](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention) are the reference, and the details change, so check them rather than relying on memory.
- **Set your own retention.** Traces, logs and cached responses contain the same personal data as the original ticket. Give them an expiry and enforce it with a scheduled job, not a good intention.
- **Make deletion reach everywhere.** When a customer asks to be deleted, the request must reach the ticket database *and* every copy: traces, logs, vector stores, [memory](info:memory) stores, and eval sets. That's only possible if the inventory is accurate.
- **Know where data is processed.** Some customers and regulations care which region data is processed and stored in. If yours do, check what your provider offers, including through cloud platforms, before you commit to an architecture.

## Audit logs

Application logs help you debug. An **audit log** answers "who did what, when, and why" long afterwards, for decisions that matter: refunds, account changes, anything a customer or auditor might dispute. For AI features, "who" can be a model, so the log needs a few extra fields:

- **Subject:** what the event is about (`ticket:T-5512`, `order:A-10234`).
- **Actor:** an agent, a user, or the system. Distinguish clearly between what the model *proposed* and what a human *approved*.
- **Action** and its key inputs and outputs.
- **Model ID and prompt version.** "Which prompt made this decision?" is unanswerable later unless you record it now ([Prompts as code](info:prompts-as-code)).
- **A reference to the full trace** (a request ID or trace ID), rather than a copy of the whole prompt, which keeps personal data out of a log that's kept for years.

Here's a small append-only audit log in `node:sqlite`. Each row stores the hash of the previous row, so deleting or editing a row in the middle breaks the chain and can be detected:

```ts
import { DatabaseSync } from "node:sqlite";
import { createHash } from "node:crypto";

type AuditEvent = {
  subject: string;         // what the event is about, e.g. "ticket:T-5512"
  actor: string;           // "agent:returns", "user:manager-17", "system"
  action: string;          // "model.call", "tool.issue_refund", "approval.granted"
  model?: string;
  promptVersion?: string;
  details: Record<string, unknown>;
};

const db = new DatabaseSync(":memory:");   // a file path in production
db.exec(`
  CREATE TABLE IF NOT EXISTS audit_log (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    at TEXT NOT NULL,
    subject TEXT NOT NULL,
    actor TEXT NOT NULL,
    action TEXT NOT NULL,
    model TEXT,
    prompt_version TEXT,
    details TEXT NOT NULL,
    prev_hash TEXT NOT NULL,
    hash TEXT NOT NULL
  )
`);

function record(event: AuditEvent): void {
  const last = db.prepare("SELECT hash FROM audit_log ORDER BY id DESC LIMIT 1").get() as { hash: string } | undefined;
  const prevHash = last?.hash ?? "genesis";
  const at = new Date().toISOString();
  const details = JSON.stringify(event.details);
  const hash = createHash("sha256")
    .update([prevHash, at, event.subject, event.actor, event.action, event.model ?? "", event.promptVersion ?? "", details].join("|"))
    .digest("hex");

  db.prepare(`
    INSERT INTO audit_log (at, subject, actor, action, model, prompt_version, details, prev_hash, hash)
    VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
  `).run(at, event.subject, event.actor, event.action, event.model ?? null, event.promptVersion ?? null, details, prevHash, hash);
}
```

Recording the life of a refund:

```ts
record({
  subject: "ticket:T-5512", actor: "agent:triage", action: "model.call",
  model: "claude-opus-5-6", promptVersion: "triage-v7",
  details: { requestId: "req_011CX...", category: "returns", urgency: "high" },
});
record({
  subject: "ticket:T-5512", actor: "agent:returns", action: "tool.issue_refund.requested",
  details: { orderId: "A-10234", amountUsd: 189, needsApproval: true },
});
record({
  subject: "ticket:T-5512", actor: "user:manager-17", action: "approval.granted",
  details: { orderId: "A-10234", amountUsd: 189 },
});

const rows = db.prepare("SELECT at, actor, action, details FROM audit_log WHERE subject = ? ORDER BY id")
  .all("ticket:T-5512") as { at: string; actor: string; action: string; details: string }[];

for (const row of rows) {
  console.log(`${row.actor.padEnd(16)} ${row.action.padEnd(28)} ${row.details}`);
}
```

```
agent:triage     model.call                   {"requestId":"req_011CX...","category":"returns","urgency":"high"}
agent:returns    tool.issue_refund.requested  {"orderId":"A-10234","amountUsd":189,"needsApproval":true}
user:manager-17  approval.granted             {"orderId":"A-10234","amountUsd":189}
```

Three lines that answer the auditor's question: the model classified the ticket with prompt `triage-v7`, the agent asked for a $189 refund, and manager 17 approved it. [Approvals](info:approvals) builds the approval step itself.

```warn header="Write audit events from code, not from the model"
The audit log must record what actually happened. Write events in the code that executes a tool or records an approval, never from text the model generates ("I have issued the refund"). The model can be wrong, or be manipulated by a [prompt injection](info:prompt-injection); your tool handler can't be talked into logging something that didn't happen.
```

In production, also restrict who can write to the audit table (ideally, only the application's own service account, with no updates or deletes), and don't let the agent's tools reach it at all. Hash chaining detects tampering; database permissions prevent it.

## Provider policies

When you build on a model provider, you accept its terms and policies, and your users' requests run under them. Three kinds matter to engineers:

- **Usage policies.** What the provider doesn't allow its models to be used for. If your product lets end users send arbitrary text to a model, you're responsible for how they use it. Requests the model declines come back with `stop_reason: "refusal"` ([Errors, rate limits and retries](info:api-errors)); handle them gracefully, and look at patterns in them.
- **Data terms.** Retention, as above, and whether inputs may be used for anything beyond serving your request. Read the commercial terms; don't assume they match a consumer chat product's.
- **Model lifecycle.** Models are deprecated and retired on published schedules. A retired model ID returns errors. Keep model IDs in configuration, watch the deprecations page, and keep an eval set ready so a migration is a measured change, not an emergency ([Manuals and specifications](info:manuals)).

If you serve many customers through one organization, look at the provider's options for telling their traffic apart. The Claude API, for example, lets you attach a user profile ID to each request, so usage can be attributed to the customer it was made for; see the [user profiles docs](https://platform.claude.com/docs/en/manage-claude/user-profiles).

## Documenting AI features

Every AI feature should have a short record that anyone in the company can read. It forces decisions to be made explicitly, and it's the first thing a reviewer, a new teammate or an auditor will ask for. Keep it next to the code, in version control:

```yaml
feature: Support ticket triage
owner: support-platform team
purpose: >
  Classify incoming support emails, extract the order ID, and draft a reply
  for a human agent to review. Does not send anything to customers by itself.
models:
  classify: claude-haiku-5-5
  draft: claude-opus-5-6
prompts: prompts/triage-v7.ts, prompts/draft-reply-v3.ts
data:
  inputs: ticket subject and body, order record (via tool), return policy (via retrieval)
  personal_data: customer name and email; phone numbers and addresses are redacted before the prompt
  retention: traces 30 days; audit log 7 years
human_oversight: every drafted reply is reviewed by a support agent before sending
evaluation:
  dataset: evals/triage (240 labeled tickets, synthetic and anonymized)
  latest: category accuracy 96%, order ID extraction 99% (2026-11-20)
known_limitations:
  - Tickets in languages other than English and Spanish are routed to "other"
  - Tickets that mention several orders are only linked to the first one
user_disclosure: replies are signed by the human agent; the help center states that AI assists the support team
review: every 6 months, and whenever the model or prompt changes
```

The **known limitations** and **human oversight** lines are the most valuable. Writing "every drafted reply is reviewed" is a commitment the rest of the system must honor: if someone later adds auto-send, the record makes the change visible.

**Tell people when AI is involved.** Customers should know when they're interacting with an AI system or reading AI-generated content, and some laws require it. How you disclose it is a product decision; that you disclose it shouldn't be.

## Regulation awareness

You don't need to be a lawyer, but you should know which rules might apply, so you can raise them early, when design changes are cheap:

- **Data protection laws** such as the EU's GDPR apply whenever you process personal data, AI or not: lawful basis, minimization, retention limits, data subject rights such as access and deletion, and rules on transfers between countries. GDPR also has specific rules for decisions with legal or similarly significant effects that are based solely on automated processing.
- **AI-specific laws.** The EU AI Act takes a risk-based approach: some uses are banned, "high-risk" uses (for example in hiring, credit, education or access to essential services) carry heavy obligations, and many other systems have transparency obligations, such as telling people they're interacting with an AI. Its obligations phase in over several years. Other jurisdictions have their own laws and proposals, including some US states.
- **Sector rules.** Finance, healthcare, insurance and employment have their own regulations, which apply to AI-assisted decisions just as they do to any other.

For a feature like Larkspur's support triage, with a human reviewing each reply, the obligations are mostly about data protection and transparency. An agent that decides who gets credit, or screens job applicants, is a very different conversation. The engineering habits in this article (inventory, audit log, documentation, human oversight) make either conversation much easier.

```smart
A useful test before shipping an AI feature: could you explain to an affected customer, in plain words, what the system did with their data and why it made the decision it made? If the honest answer is "we don't know", that's an engineering gap to close, whatever the law says.
```

## Summary

- Governance means being able to answer "what data went where, who decided what, and why" with evidence.
- Keep a data inventory per feature; send only what's needed, know the provider's retention, set your own, and make deletion reach every copy.
- Write an append-only audit log from code (not from model output), with actor, action, model ID, prompt version and a trace reference.
- Follow provider usage policies, read the data terms, and plan for model retirements.
- Document each AI feature: purpose, models, data, oversight, eval results and known limitations; tell users when AI is involved.
- Know which regulations might apply and involve legal and privacy teams early. This article isn't legal advice.
