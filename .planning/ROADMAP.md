# Roadmap: Terakeet CLM

## Overview

The Terakeet CLM is built in six phases, moving from immutable infrastructure to a complete contract lifecycle. Phase 1 lays the data model, storage, access control, and state machine that everything else depends on — no external integrations yet. Phase 2 adds the document pipeline: template rendering, Word tracked-change parsing, and AI-assisted drafting. Phase 3 wires in all external systems: Salesforce, Slack, DocuSign, and Contracts HQ. Phase 4 delivers the approval engine and the full web UI, making the system usable end-to-end for the first time. Phase 5 closes the loop with DocuSign execution and post-signature archival to Contracts HQ. Phase 6 polishes the system with routing automation, admin tooling, search, and reporting — turning a working system into a production-grade one.

## Phases

- [ ] **Phase 1: Foundation** - Database schema, storage layer, RBAC, audit trail, and contract state machine
- [ ] **Phase 2: Document Pipeline** - Template rendering, Word redline parsing, and AI drafting with Claude
- [ ] **Phase 3: Integrations** - Salesforce connector, Slack bot (inbound + outbound), DocuSign, and Contracts HQ push
- [ ] **Phase 4: Approval Workflow + UI** - Approval engine, contract dashboard, version history, and redline review interface
- [ ] **Phase 5: Execution + Archival** - DocuSign envelope send, webhook handling, and post-signature push to Contracts HQ
- [ ] **Phase 6: Polish** - Search, reporting, approval routing, and admin tooling

## Phase Details

---

### Phase 1: Foundation
**Goal**: A working data model and contract engine — schema, file storage, RBAC, immutable audit trail, and state machine — before any document or integration work touches it.

**Depends on**: Nothing (first phase)

**Requirements**: FOUN-01, FOUN-02, FOUN-03, FOUN-04, FOUN-05, FOUN-06, FOUN-07, FOUN-08

**Success Criteria** (what must be TRUE):
  1. A contract can be created, have its status advanced through every lifecycle state, and every transition is queryable from the `contract_transitions` table with actor, timestamp, from/to state, and reason.
  2. An EP/CSM user querying contracts sees only their own records; a Legal user sees all — enforced at the query layer, not the UI.
  3. Every mutation (create, update, status change) writes a corresponding row to the audit log — verified by replaying a create + approve sequence and confirming 4+ distinct audit rows.
  4. All uploaded files are written to Cloudflare R2 with the correct key schema — no file ever touches Replit's local filesystem.

**Plans**: TBD

Plans:
- [ ] 01-01: Database schema + Drizzle migrations (all 8 tables)
- [ ] 01-02: Cloudflare R2 storage client + file key schema
- [ ] 01-03: RBAC middleware + row-level access filtering (Legal / Sales / Admin roles)
- [ ] 01-04: Audit logger wired to all data mutations + contract state machine with transition validation

---

### Phase 2: Document Pipeline
**Goal**: Templates render to Word documents from Salesforce-shaped JSON, customer Word redlines are parseable, and Claude fills template slots with a data insertion manifest.

**Depends on**: Phase 1 (contracts, versions, and storage layer must exist)

**Requirements**: DRFT-01, DRFT-02, DRFT-03, DRFT-04, DRFT-05, RDLN-01, RDLN-02, RDLN-03, RDLN-04, RDLN-05

**Success Criteria** (what must be TRUE):
  1. Given a mock Salesforce opportunity JSON, a rendered MSA and SOW `.docx` are produced with all placeholders replaced and a data insertion manifest is attached to the contract version record.
  2. A customer-supplied `.docx` with tracked changes is uploaded, and the extracted `<w:ins>` / `<w:del>` changes are returned in a structured format — validated against at least one real customer redline sample.
  3. Side-by-side diff between the uploaded redline and the last-sent version renders with added/removed text correctly highlighted.
  4. Each redline upload creates a new version linked to the version it modified — version chain is queryable and unbroken.

**Plans**: TBD

Plans:
- [ ] 02-01: docxtemplater template engine — MSA + SOW template rendering from JSON, conditional sections, PDF preview generation
- [ ] 02-02: Word tracked-change parser — mammoth.js `<w:ins>`/`<w:del>` extraction, validated against real customer samples; Python sidecar decision point if validation fails
- [ ] 02-03: AI drafting service — Claude slot-fill integration, data insertion manifest, diff vs. canonical template
- [ ] 02-04: Redline diff view — side-by-side comparison with diff-match-patch, version chain linkage

---

### Phase 3: Integrations
**Goal**: All four external systems are connected — Salesforce pulls deal data, Slack handles inbound requests and outbound notifications, DocuSign sends envelopes, and Contracts HQ receives executed records.

**Depends on**: Phase 1 (jobs table, audit trail, idempotency infrastructure)

**Requirements**: INTG-01, INTG-02, INTG-03, INTG-04, INTG-05, INTG-06

**Success Criteria** (what must be TRUE):
  1. A `/contract` slash command in Slack opens a structured modal; completing the modal creates a contract record in the database with all Salesforce fields populated from the linked Opportunity — without any manual data entry.
  2. Sending a duplicate Slack event (same `event_id`) or duplicate DocuSign webhook does not create a duplicate contract or action — idempotency verified by replaying events.
  3. Slack status notifications post to the correct contract thread when status changes — verified across at least 3 transition types (draft ready, approval needed, signature complete).
  4. Startup health check validates all configured Salesforce field names are accessible — a missing field name logs a clear error and blocks the affected contract action.

**Plans**: TBD

Plans:
- [ ] 03-01: Salesforce connector — jsforce JWT Bearer auth, Opportunity/Account pull, field config file, startup health check
- [ ] 03-02: Slack bot — slash command → structured modal intake, Events API webhook receiver, idempotency on `event_id`
- [ ] 03-03: Slack outbound notifications — contract-threaded status updates, action-required messages
- [ ] 03-04: DocuSign connector skeleton + Contracts HQ push connector (envelope send scaffolding; full execution flow completed in Phase 5)

---

### Phase 4: Approval Workflow + UI
**Goal**: Legal can approve or reject contracts in a web UI; EPs/CSMs have a full dashboard; redline review interface surfaces AI annotations; the system is usable end-to-end for the first time.

**Depends on**: Phase 2 (documents must exist), Phase 3 (Slack notifications must fire on approval events)

**Requirements**: REVW-01, REVW-02, REVW-03, REVW-04, REVW-05

**Success Criteria** (what must be TRUE):
  1. Legal can approve or reject a contract from the web UI; rejection requires a reason; approval records the specific `version_id` being approved; modifying the document after approval marks the approval as invalidated.
  2. An EP/CSM logging into the dashboard sees only their contracts, with accurate status, sorted and filterable by customer, type, and date — and sees no contracts they don't own.
  3. When Legal approval is required, a Slack notification fires with a link to the contract; an email fallback also sends.
  4. The redline review interface shows accepted/rejected/countered state per change — Legal can act on individual changes with comments and the actions persist to the contract version.

**Plans**: TBD

Plans:
- [ ] 04-01: Approval workflow engine — transition validation, timeout escalation, void/recall from post-send states, version-pinned approvals
- [ ] 04-02: Web UI contract list + detail views — dashboard with filter/sort, version history panel, status timeline
- [ ] 04-03: Approval action panel — Legal approve/reject UI, comment threading, version invalidation logic
- [ ] 04-04: Redline review interface — side-by-side diff with AI risk annotations, per-change accept/reject/counter controls

---

### Phase 5: Execution + Archival
**Goal**: Approved contracts go to DocuSign for signature; executed documents come back via webhook; post-signature push writes the final record to Contracts HQ.

**Depends on**: Phase 3 (DocuSign connector scaffolding), Phase 4 (approval workflow must reach Approved state)

**Requirements**: INTG-02, INTG-03

**Success Criteria** (what must be TRUE):
  1. An approved contract can be sent for signature via DocuSign from the UI; the envelope status is visible in the contract detail view.
  2. When DocuSign delivers the executed document via webhook, the contract transitions to Executed state and the signed document is stored in R2 — verified with a test envelope.
  3. If the DocuSign webhook does not arrive, the polling reconciliation job (every 30 minutes) detects the completed envelope and closes the contract — verified by blocking the webhook and confirming polling recovery.
  4. After execution, the contract record and document are pushed to Contracts HQ — confirmed by querying Contracts HQ and finding the record.

**Plans**: TBD

Plans:
- [ ] 05-01: DocuSign envelope send + webhook receiver with signature completion handling
- [ ] 05-02: DocuSign polling reconciliation job (30-minute fallback for missed webhooks)
- [ ] 05-03: Contracts HQ push — executed contract + metadata write (shared Postgres or internal HTTP based on data contract decision)

---

### Phase 6: Polish
**Goal**: Search, reporting, and admin tooling bring the system to production-grade; approval routing rules automate escalation; Legal can manage prompt templates without a code deploy.

**Depends on**: Phase 5 (full lifecycle data needed for reporting)

**Requirements**: SRCH-01, SRCH-02, RPTG-01, RPTG-02, RPTG-03

**Success Criteria** (what must be TRUE):
  1. Full-text search returns relevant contracts by content keyword; metadata filters (customer, type, status, date range, EP/CSM, revenue tier) correctly narrow results.
  2. Cycle time and stage duration reports show accurate durations derived from `contract_transitions` timestamps — verified against a known contract with a documented timeline.
  3. Redline frequency metrics correctly count customers who redline, redline frequency, and change volume — verified against at least 3 contracts with redlines.

**Plans**: TBD

Plans:
- [ ] 06-01: Full-text search across contract content + metadata filters
- [ ] 06-02: Reporting dashboard — cycle time, stage duration, redline frequency metrics
- [ ] 06-03: Prompt template management UI (Legal-editable, no code deploy required)
- [ ] 06-04: Keep-alive ping + uptime monitoring; final security audit (RBAC, Anthropic DPA review)

---

## Progress

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| Phase 1: Foundation | 0 of 4 | Not Started | — |
| Phase 2: Document Pipeline | 0 of 4 | Not Started | — |
| Phase 3: Integrations | 0 of 4 | Not Started | — |
| Phase 4: Approval Workflow + UI | 0 of 4 | Not Started | — |
| Phase 5: Execution + Archival | 0 of 3 | Not Started | — |
| Phase 6: Polish | 0 of 4 | Not Started | — |
