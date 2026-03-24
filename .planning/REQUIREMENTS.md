# Requirements: Terakeet CLM

**Defined:** 2026-03-24
**Core Value:** Contracts move from Salesforce opportunity to signed document with minimal manual effort

## v1 Requirements

Requirements for initial release. Each maps to roadmap phases.

### Foundation

- [ ] **FOUN-01**: System stores contracts with immutable version history — every save creates a new version with timestamp, author, and version ID
- [ ] **FOUN-02**: Contract state transitions are event-sourced — every status change writes an immutable row (from_state, to_state, actor, timestamp, reason)
- [ ] **FOUN-03**: Role-based access control enforced from day one — Legal, Sales (EP/CSM), Admin roles with row-level filtering (EP/CSM sees only their contracts)
- [ ] **FOUN-04**: Immutable audit trail logs every action on every contract (creation, edits, status changes, approvals, rejections, sends, signatures, views, downloads)
- [ ] **FOUN-05**: All contract documents stored in Cloudflare R2 with structured key schema — never on Replit local filesystem
- [ ] **FOUN-06**: Contract status engine supports full lifecycle: Draft → Internal Review → Sent to Customer → Customer Redline → Legal Review → Approved → Sent for Signature → Executed → Archived
- [ ] **FOUN-07**: Database schema includes contracts, contract_versions, contract_transitions, contract_approvals, contract_comments, templates, async_jobs tables
- [ ] **FOUN-08**: Postgres-based async job queue for background processing (AI calls, integrations)

### Template Drafting

- [ ] **DRFT-01**: MSA and SOW templates stored in system as .docx with named placeholder variables ({{CUSTOMER_NAME}}, {{CONTRACT_START_DATE}}, {{MONTHLY_VALUE}}, etc.)
- [ ] **DRFT-02**: Template engine renders .docx from templates + JSON data using docxtemplater — conditional sections supported
- [ ] **DRFT-03**: Salesforce data auto-populates template fields — customer name, effective date, contract value, payment terms, focus area, scope pulled from Opportunity/Account
- [ ] **DRFT-04**: Rendered contract preview available before sending for review — PDF view for reading, Word download for editing
- [ ] **DRFT-05**: Data insertion manifest generated with every draft showing every inserted value and its Salesforce source field

### Review & Approval

- [ ] **REVW-01**: Legal approval workflow — Legal can approve (with optional comments) or reject (with required feedback) at Internal Review and Legal Review stages
- [ ] **REVW-02**: Slack notifications sent when action is required — approval requests, status changes, review completions
- [ ] **REVW-03**: Email notifications as fallback for approval requests
- [ ] **REVW-04**: Contract dashboard shows all active contracts with status, customer, EP/CSM owner, contract type, and date — filterable and sortable
- [ ] **REVW-05**: Approval actions reference the specific version_id being approved — document modification after approval invalidates the approval

### Redline & Negotiation

- [ ] **RDLN-01**: Customer Word redlines (.docx with tracked changes) can be uploaded and ingested into the system
- [ ] **RDLN-02**: System extracts tracked changes (<w:ins>/<w:del>) from uploaded Word documents and presents them in a structured format
- [ ] **RDLN-03**: Side-by-side diff view comparing customer redline against last sent version — changes highlighted
- [ ] **RDLN-04**: Version control through negotiation rounds — each redline upload creates a new version linked to the version it modified
- [ ] **RDLN-05**: Legal can accept, reject, or counter individual changes with comments

### Integrations

- [ ] **INTG-01**: Salesforce connector pulls Opportunity and Account data via jsforce with JWT Bearer auth — field names configurable, startup health check validates field accessibility
- [ ] **INTG-02**: DocuSign integration sends contract for signature via envelope, receives executed document via webhook + polling reconciliation fallback
- [ ] **INTG-03**: Post-signature push to Contracts HQ — executed contract document and metadata written to Contracts HQ (shared Postgres or internal HTTP)
- [ ] **INTG-04**: Slack bot with slash command → structured modal for contract request intake (contract type, customer/opportunity, requested dates)
- [ ] **INTG-05**: Slack status notifications posted to contract-specific threads (draft ready, approval needed, customer redline received, signature complete)
- [ ] **INTG-06**: Idempotent event handling on all webhooks and Slack events — duplicate events do not create duplicate contracts or actions

### Search & Retrieval

- [ ] **SRCH-01**: Full-text search across contract content and metadata
- [ ] **SRCH-02**: Filter contracts by customer, contract type, status, date range, EP/CSM owner, and revenue tier

### Reporting

- [ ] **RPTG-01**: Contract cycle time tracking — end-to-end duration from draft to execution
- [ ] **RPTG-02**: Stage duration metrics — time spent in each workflow stage
- [ ] **RPTG-03**: Redline frequency metrics — which customers redline, how often, volume of changes

## v2 Requirements

Deferred to future release. Tracked but not in current roadmap.

### AI Enhancements

- **AIEN-01**: AI-drafted scope sections in natural language based on Opportunity details (Claude writes scope, not just fills placeholders)
- **AIEN-02**: AI redline analysis with per-clause risk scoring (low/medium/high) calibrated to Terakeet playbook
- **AIEN-03**: AI-recommended alternative language for high-risk clauses from pre-loaded playbook
- **AIEN-04**: Executive summary of customer redline changes generated by AI

### Smart Routing

- **ROUT-01**: Configurable approval routing rules based on contract value thresholds, risk score, contract type, and outcome focus
- **ROUT-02**: Multi-tier approval chains (Finance, VP, General Counsel) activated by routing rules

### Pricing Integration

- **PRIC-01**: Pricing Tool integration via Salesforce for accurate line items and pricing schedules in drafted contracts

## Out of Scope

| Feature | Reason |
|---------|--------|
| Customer-facing portal | Customers interact via email/DocuSign — portal adds auth, UX, support overhead for no value at this volume |
| PDF redline intake | Standardized on Word tracked changes — PDF doubles parsing complexity |
| Mobile app | Contracts are negotiated at desks — web-only |
| Clause library browser | Two contract types (MSA/SOW) don't justify a browsable library — AI knows standard positions |
| Contract analytics / BI dashboard | Simple reporting sufficient at 15-40/month — full BI is overkill |
| Obligation / renewal tracking | Handled operationally by Legal + Contracts HQ |
| Native eSignature | DocuSign is company standard — don't build a replacement |
| Google Docs integration | This system replaces Google Docs entirely |
| Free-form Slack NLP parsing | Structured modal for v1 reliability — NLP can layer on later |

## Traceability

| Requirement | Phase | Status |
|-------------|-------|--------|
| FOUN-01 | Phase 1: Foundation | Pending |
| FOUN-02 | Phase 1: Foundation | Pending |
| FOUN-03 | Phase 1: Foundation | Pending |
| FOUN-04 | Phase 1: Foundation | Pending |
| FOUN-05 | Phase 1: Foundation | Pending |
| FOUN-06 | Phase 1: Foundation | Pending |
| FOUN-07 | Phase 1: Foundation | Pending |
| FOUN-08 | Phase 1: Foundation | Pending |
| DRFT-01 | Phase 2: Document Pipeline | Pending |
| DRFT-02 | Phase 2: Document Pipeline | Pending |
| DRFT-03 | Phase 2: Document Pipeline | Pending |
| DRFT-04 | Phase 2: Document Pipeline | Pending |
| DRFT-05 | Phase 2: Document Pipeline | Pending |
| REVW-01 | Phase 4: Approval Workflow + UI | Pending |
| REVW-02 | Phase 4: Approval Workflow + UI | Pending |
| REVW-03 | Phase 4: Approval Workflow + UI | Pending |
| REVW-04 | Phase 4: Approval Workflow + UI | Pending |
| REVW-05 | Phase 4: Approval Workflow + UI | Pending |
| RDLN-01 | Phase 2: Document Pipeline | Pending |
| RDLN-02 | Phase 2: Document Pipeline | Pending |
| RDLN-03 | Phase 2: Document Pipeline | Pending |
| RDLN-04 | Phase 2: Document Pipeline | Pending |
| RDLN-05 | Phase 2: Document Pipeline | Pending |
| INTG-01 | Phase 3: Integrations | Pending |
| INTG-02 | Phase 5: Execution + Archival | Pending |
| INTG-03 | Phase 5: Execution + Archival | Pending |
| INTG-04 | Phase 3: Integrations | Pending |
| INTG-05 | Phase 3: Integrations | Pending |
| INTG-06 | Phase 3: Integrations | Pending |
| SRCH-01 | Phase 6: Polish | Pending |
| SRCH-02 | Phase 6: Polish | Pending |
| RPTG-01 | Phase 6: Polish | Pending |
| RPTG-02 | Phase 6: Polish | Pending |
| RPTG-03 | Phase 6: Polish | Pending |

**Coverage:**
- v1 requirements: 34 total
- Mapped to phases: 34
- Unmapped: 0

---
*Requirements defined: 2026-03-24*
*Last updated: 2026-03-24 after initial definition*
