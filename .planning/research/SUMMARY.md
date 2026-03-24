# Research Summary: Terakeet CLM

*Synthesized 2026-03-24 from STACK.md, FEATURES.md, ARCHITECTURE.md, PITFALLS.md*
*Volume: 15-40 contracts/month. Replit-hosted. Internal users only.*

---

## Stack Consensus

**Agreed across all research:**
- PostgreSQL via Neon — Replit-native, full SQL, serverless branches for testing
- Drizzle ORM — no binary overhead (Prisma is a problem on Replit), TypeScript-first
- React + Vite + shadcn/ui — standard 2025 internal tool stack
- Anthropic Claude SDK — claude-opus for drafting/redline review, claude-haiku for Slack intent parsing
- Cloudflare R2 — S3-compatible, zero egress fees, never store files on Replit's local filesystem
- Clerk — internal-only auth, @terakeet.com domain restriction, 10-20 users
- diff-match-patch — text-level diffing, works in Node and browser
- docxtemplater — template fill-in from JSON/Salesforce data
- jsforce v2 — Node Salesforce client, JWT Bearer server-to-server auth
- docusign-esign Node SDK — envelope management, JWT Grant auth

**The Node vs. Python tension:**

STACK.md recommends Node throughout. ARCHITECTURE.md recommends Python specifically for `python-docx` tracked-change parsing, noting it's the most mature DOCX manipulation library, and flags Node's mammoth.js as a viable but thinner alternative.

The case for Node:
- Replit's native runtime, faster cold start, lower memory overhead
- All integration libraries (jsforce, @slack/bolt, docusign-esign, @anthropic-ai/sdk) have first-class Node support
- Single runtime if Contracts HQ is also Node — potential monorepo, shared libraries
- mammoth.js does expose tracked changes via revision extraction (`<w:ins>` / `<w:del>`)

The case for Python (document service only):
- `python-docx` is the most complete OOXML library — mammoth.js has known gaps with complex tracked-change stacks
- PITFALLS.md specifically calls out mammoth's tracked-change handling as a critical failure vector
- Anthropic's Python SDK has the richer AI workflow ecosystem

**Recommendation:** Go Node as the primary runtime. Add a lightweight Python microservice (or serverless function) for the Document Service's tracked-change extraction only if mammoth.js validation against real customer redline samples fails. Do not split the stack speculatively — validate first. mammoth.js is the right first bet; `python-docx` is the fallback if it can't reliably extract `<w:ins>` / `<w:del>` from real customer docs.

**Slack: Socket Mode vs. Events API:**

STACK.md recommends Socket Mode (persistent WebSocket, no public URL needed, handles Replit sleep/wake). ARCHITECTURE.md explicitly says do NOT use Socket Mode in production — it requires a persistent connection that Replit's sleep/wake cycle breaks, and recommends Events API via Autoscale Deployment for a stable public HTTPS endpoint.

**Resolution:** Architecture wins here. Use a paid Replit Autoscale Deployment (required anyway to prevent cold-start webhook drops), which provides a stable HTTPS endpoint. Use Slack Events API, not Socket Mode. See Conflicts section.

**Full stack one-liner:**
Node 20 + Express + React/Vite/shadcn + Neon/Drizzle + docxtemplater/mammoth/diff-match-patch + Anthropic SDK + jsforce + Bolt/Events API + R2 + Clerk + Postgres-based job queue

---

## Table Stakes Features

Features without which the system is broken regardless of AI capability. All are P0 launch blockers.

1. **Contract drafting from templates** — MSA and SOW templates with named variable slots; Salesforce fields auto-populate; conditional sections supported; rendered preview before send
2. **Version control** — every save is an immutable version; named, timestamped, attributed; diff view between versions; no silent overwrites; prior versions always restorable
3. **Approval workflows** — defined steps tied to contract status; Legal as sole v1 approver; clear UI for who needs to act; Slack/email notification on action required; approve with comments or reject with required feedback; extensible for future tiers without rebuild
4. **Status tracking** — named status at every stage (Draft → Internal Review → Sent to Customer → Customer Redline → Legal Review → Approved → Sent for Signature → Executed → Archived); dashboard with filter/sort; status transitions logged automatically, not manually updated
5. **Document storage** — system is the system of record; all versions attached to the contract record; PDF for viewing, Word for editing; clear provenance on every file
6. **Search and retrieval** — full-text search across contract content; metadata filters (customer, type, status, date range, EP/CSM owner, revenue tier); must work on executed contracts from Contracts HQ
7. **Audit trail** — immutable event log per contract; every action logged (creation, edits, status changes, approvals, rejections, sends, signatures); required for legal defensibility

---

## Key Architecture Decisions

**Single-process on Replit**
All components (Slack bot, contract engine, AI service, document service, integration layer) run as in-process modules within one Replit app. No internal HTTP between components except the Web UI calling the Contract Engine REST API from the browser. Keeps latency low, avoids distributed systems overhead at 15-40 contracts/month.

**Postgres-based job queue**
An `async_jobs` table in Postgres replaces BullMQ/Redis for background work. A polling worker in the same process checks for pending jobs every 5-10 seconds. At this volume, no external queue infrastructure is needed. This eliminates the Upstash Redis dependency and the operational complexity of BullMQ. STACK.md recommends BullMQ; ARCHITECTURE.md makes the simpler call — Postgres queue wins for v1.

**Event-sourced state machine**
Contract state is never overwritten. Every transition writes a new row to `contract_transitions` with from_state, to_state, actor, timestamp, and optional reason. Current state is always derived from the latest transition log entry. This gives a free, immutable audit trail for state history and makes ghost-approval bugs impossible — an approval references a specific version_id, and modifying the document after approval automatically invalidates the approval.

**Shared Postgres with Contracts HQ (if feasible)**
The cleanest integration path for post-execution push: CLM and Contracts HQ share a Neon Postgres instance. CLM writes the executed contract record directly to Contracts HQ's tables on execution — no API needed. Requires agreeing on schema upfront (see Pre-Build Blockers). If not feasible (separate ownership, schema conflicts), fall back to Replit private networking HTTP API between the two apps. The two apps must be separate Replit deployments regardless — never couple their deployment lifecycles.

---

## Critical Risks (Ranked by Severity)

**Critical — must be addressed in Phase 1**

1. **Document Version Control** — Version confusion is the most common CLM failure mode. A single contract generates 5-8 versions across its lifecycle. Without immutable version IDs, approval chains can't be reconstructed post-signature. Mitigation: assign version IDs at creation (never editable), lock a version the moment any approval is recorded against it, require customer redlines to explicitly link to the version they modified before creating a new draft.

2. **Word Document Processing** — `<w:ins>` / `<w:del>` tracked-change extraction is legitimately hard. Most libraries either ignore tracked changes or accept-all silently, causing AI to analyze the wrong document. Multi-round negotiation stacks are especially fragile. Mitigation: validate tracked-change extraction against real customer redline samples before any demo; store original binary always; validate on ingest that tracked changes are present when expected; never parse on write, only on read.

3. **AI Drafting Quality** — Legal document AI failures are silent and high-cost. Key failure modes: placeholder leakage (AI invents values when SF fields are null), template drift (AI paraphrases approved clause text), hallucinated terms, cross-reference breaks. Mitigation: AI fills defined slots only, never rewrites clause text; validate every inserted value against its Salesforce source before showing any human; produce a data insertion manifest with every draft; diff every AI draft against the canonical template and flag any deviation.

4. **Workflow State Management** — Ghost approvals, stuck contracts, race conditions on simultaneous approvals, state loss on redeploy. Mitigation: persist every transition to DB (never in-memory state); approval actions must reference the specific version_id they approve; implement timeout escalation at every "waiting" state; idempotency keys on all webhook and Slack event handlers; void/recall action available from every post-send state.

**High — must be addressed by Phase 2-3**

5. **Integration Reliability** — Slack delivers events at-least-once (duplicate contract creation risk); DocuSign webhooks aren't guaranteed (need polling fallback for contracts stuck in "sent"); Salesforce field API name drift causes silent null pulls; OAuth token expiry mid-workflow. Mitigation: acknowledge every Slack event within 1 second then process async; idempotency on all event handlers; DocuSign reconciliation job polls envelope status every 30 minutes; SF field names in a config file with startup health check validation.

6. **Replit Platform Constraints** — Ephemeral filesystem is catastrophic for a legal document system. Cold starts drop Slack events and DocuSign webhooks. Long AI calls time out under month-end volume. CLM and Contracts HQ share deployment blast radius if colocated. Mitigation: never store files on local disk — all documents go directly to R2; use paid Autoscale Deployment (required for stable webhook URLs); background job queue for all AI calls; CLM as a separate Replit app from Contracts HQ.

7. **Security and Compliance** — EP/CSM access to contracts they don't own; full contract text (PII, deal financials) sent to Anthropic API without DPA review; no immutable audit log = defensibility problem in disputes; sensitive deal terms in shared Slack channels. Mitigation: row-level access control from day one (EP/CSM sees only their contracts); review Anthropic DPA before launch; every view/download/approval writes an immutable audit row; use direct messages or per-contract threads rather than shared channels for sensitive data.

8. **User Adoption** — If the AI misinterprets a Slack request once, users stop using Slack intake. If Legal edits >20% of AI draft text, they stop reading AI output. If the EP experience requires a web login, adoption stalls. Mitigation: structured Slack modal (slash command → form with dropdowns) instead of free-form NLP for intake; measure time-to-first-edit on AI drafts; keep EP/CSM experience entirely Slack-native; limit notifications to action-required transitions only; run a 2-week pilot with one EP + Legal before full rollout.

---

## Conflicts & Tensions

**1. Node vs. Python (Document Service)**

STACK.md: Node throughout, mammoth.js for tracked-change extraction.
ARCHITECTURE.md: Python preferred, `python-docx` is more mature for OOXML manipulation.

Resolution: Start Node + mammoth.js. Validate against real customer redline samples before committing. If mammoth fails on real-world edge cases (multi-round tracked changes, comment-only docs, older Word versions), extract the Document Service as a Python sidecar. Do not pre-split the stack.

**2. Slack Socket Mode vs. Events API**

STACK.md: Socket Mode — no public URL needed, handles Replit sleep/wake cleanly.
ARCHITECTURE.md: Do not use Socket Mode in production — persistent connection breaks on Replit sleep/wake. Use Events API with Autoscale Deployment.

Resolution: ARCHITECTURE.md is correct on the production constraint. Socket Mode is fine for local development. Production requires Autoscale Deployment and Events API. The STACK.md recommendation was written without accounting for the webhook reliability requirement.

**3. BullMQ/Upstash Redis vs. Postgres-based job queue**

STACK.md: BullMQ + Upstash Redis for async AI job processing.
ARCHITECTURE.md: Postgres `async_jobs` table + polling worker — no Redis needed at this volume.

Resolution: Postgres queue for v1. At 15-40 contracts/month with async jobs running in the background, a polling worker is operationally simpler and eliminates a paid external dependency. Migrate to BullMQ only if job volume or concurrency requirements grow materially.

**4. Slack free-form parsing vs. structured modal**

FEATURES.md: AI agent monitors the contract channel, parses natural language requests.
PITFALLS.md: Free-form NLP parsing is fragile and the #1 user adoption kill — one misparse and users stop using it. Recommends structured Slack modal (slash command → form) for v1.

Resolution: Structured modal for intake in v1. Natural language parsing can be layered on top after the core workflow is proven and trusted. The modal also removes ambiguity from the AI drafting context — structured inputs produce better drafts.

---

## Build Order Recommendation

Synthesized from ARCHITECTURE.md's phase plan and FEATURES.md's dependency graph, with PITFALLS.md severity constraints applied.

**Phase 1 — Foundation (no external dependencies)**
1. Database schema + migrations (contracts, contract_versions, contract_transitions, contract_comments, contract_approvals, templates, prompt_templates, async_jobs)
2. Storage layer — Neon Postgres client + Cloudflare R2 client; establish file key schema
3. Access control schema — user roles (legal, sales, admin) and row-level filtering middleware; do not defer
4. Audit logging — immutable event log wired to every data mutation; do not defer
5. Contract Engine core — state machine with explicit transition table, transition validation, event log writes; test with mock data

**Phase 2 — Document pipeline (core value, testable in isolation)**
6. Document Service: template rendering (docxtemplater — DOCX from placeholder templates + Salesforce JSON)
7. Document Service: tracked-change parsing — validate mammoth.js against real customer redline samples before proceeding; if it fails, decision point on Python sidecar
8. AI Service: drafting prompt + Claude integration — slot-fill mode only, data insertion manifest output, diff vs. canonical template
9. AI Service: redline review + risk scoring — structured clause-level output, requires risk playbook from Legal

**Phase 3 — Integrations**
10. Salesforce Connector — JWT Bearer auth, field config file with startup health check, Opportunity/Account pull, SF data cache per contract
11. Slack Connector outbound — status notifications, threaded replies
12. Slack Bot inbound — slash command → structured modal intake; Events API webhook receiver; idempotency on event_id

**Phase 4 — Approval workflow + UI**
13. Approval Workflow Engine — full state machine with transition validation, timeout escalation, void/recall from post-send states
14. Web UI: contract list + detail views, version history, approval action panel
15. Web UI: redline review interface — side-by-side diff with AI risk annotations, accept/reject/counter controls

**Phase 5 — Execution + archival**
16. DocuSign Connector — envelope send + webhook receiver + polling reconciliation job
17. Contracts HQ Connector — push executed contract + metadata; direct DB write if shared Postgres, otherwise internal HTTP

**Phase 6 — Polish**
18. Smart approval routing rules — configurable by revenue threshold / risk score / contract type
19. Prompt template management in UI (Legal-editable without code deploy)
20. Progress tracking dashboard — cycle time, stage duration, redline frequency
21. Keep-alive ping + uptime monitoring for business hours

---

## Three Things That Must Happen Before Building

These are pre-build blockers from FEATURES.md. Engineering cannot start on the AI layer or template engine until all three are resolved. Each requires Legal stakeholder time, not engineering time.

**1. Template conversion**
The current Google Docs MSA and SOW templates must be converted to `.docx` format with named placeholder variables (`{{CUSTOMER_NAME}}`, `{{CONTRACT_START_DATE}}`, `{{MONTHLY_VALUE}}`, etc.). For each placeholder, Legal must define: what it is, what its source of truth is (Salesforce field name, manual input, or AI-generated), and whether it gates on a conditional section. This is a Legal stakeholder task. Without it, the template engine has nothing to render and the AI has no structure to fill.

**2. Risk scoring playbook**
AI redline risk scoring is only useful if calibrated to Terakeet's actual legal positions. Before the redline analysis feature ships, Legal must document: every clause type they care about, Terakeet's standard position on each, one or two acceptable fallback positions, and what triggers high/medium/low risk. Examples: mutual limitation of liability = low; uncapped liability for IP infringement = high; payment terms beyond 60 days = medium. Without this playbook, the AI scores against generic best practices, which may directly contradict Terakeet's risk tolerance.

**3. Contracts HQ data contract**
The post-signature push to Contracts HQ must be defined before the CLM is built, not retrofitted after. Required: what fields Contracts HQ expects on a contract record, what document format (PDF, DOCX, both), what event triggers the push, and whether the integration is a shared Postgres write or an internal HTTP API call. The Contracts HQ app owner must agree to the schema before Phase 1 schema design is finalized.
