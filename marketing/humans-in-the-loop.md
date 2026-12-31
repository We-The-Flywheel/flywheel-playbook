# Humans in the loop: approvals, supervision and escalation

Operating standard for designing human oversight into agentic marketing and publishing workflows so routine speed never turns into silent public, legal or financial damage.

## Where human approval is mandatory

Agents should prepare drafts, gather evidence, run checks and stage diffs, while a named person owns every irreversible or externally visible commitment:

- Publishing or updating public web pages, legal notices, pricing terms, and named competitor comparisons.
- Sending outbound emails, social posts, replies or messages to customers, prospects or partners.
- Changing DNS records, access policies, billing configurations, or anything that spends money beyond pre-approved caps.
- Making claims about results, income, medical/legal advice, or third-party brands and likenesses.

## Designing effective human review gates

A human review gate only works when the reviewer can verify the evidence quickly instead of rubber-stamping long AI prose:

- Present the diff, the exact sources checked, the deterministic test/build results, and any unresolved gaps or caveats alongside the draft.
- Record who reviewed and approved each change and on what date. Review never changes authorship: AI-assisted drafts remain disclosed as AI-assisted and human-reviewed.
- Keep reviewer independence: the person who approves a high-stakes release or checks a compliance gate must be able to block it without friction.

## Escalation triggers and stop rules

Every recurring loop needs explicit stop rules that hand control back to a person immediately:

- Stop and escalate when primary sources conflict, a required verification check fails, credentials or permissions are missing, or observed metrics fall outside safety bounds.
- Never silently retry past a blocked policy check, invent missing data as zero, or substitute an unverified assumption to keep a pipeline green.
- Log every escalation and override with its rationale so the team can refine instructions and prevent repeated failures without weakening the gate.
