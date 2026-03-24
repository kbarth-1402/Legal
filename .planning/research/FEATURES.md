# Features Research: CLM System
*Terakeet — 15-40 contracts/month, AI-powered, internal tool*
*Last updated: 2026-03-24*

---

## Table Stakes (Must Have)

Features users expect from any CLM system. Without these, the system feels broken or incomplete regardless of how good the AI layer is.

### Contract Drafting from Templates

At minimum: fill-in-the-blank template population where data slots (party names, dates, pricing, scope) are replaced with real values. Good looks like: structured templates with named variables, conditional sections (e.g., "if outcome-based, include this performance clause"), and a rendered preview before anything is sent. For Terakeet specifically, this means MSA and SOW templates stored in the system — not Google Docs — with Salesforce data populating fields automatically. The AI layer on top (drafting custom language, adjusting scope descriptions) is a differentiator, but structured template rendering is table stakes.

### Version Control

Every save is a version. Every version is named, timestamped, and attributed to a user or system action. Good looks like: a version history panel showing what changed between versions (diff view), the ability to restore any prior version, and clear labels for each stage (e.g., "Internal Draft v1", "Customer Redline v2", "Legal Revised v3"). For a 15-40/month volume, this does not need to be complex — linear version history per contract is sufficient. What it cannot do: silently overwrite.

### Approval Workflows

A contract needs at least one gatekeeper before it moves to the next stage. Good looks like: defined approval steps tied to contract status (e.g., "Legal must approve before sending to customer"), a clear UI showing who needs to act and what they're approving, email or Slack notification when action is needed, and the ability to approve with comments or reject with required feedback. For v1, Terakeet has Legal as the sole approver — but the workflow engine should support adding more roles later without a rebuild.

### Status Tracking

At any moment, anyone with access should be able to answer: where is this contract? Good looks like: a named status for every contract (Draft, Internal Review, Sent to Customer, Customer Redline Received, Legal Review, Approved, Sent for Signature, Executed, Archived), a dashboard view of all active contracts and their statuses, and the ability to filter/sort by status, owner, customer, and date. Status transitions should be logged automatically — not manually updated.

### Document Storage

The system is the system of record. Contracts are not stored in Google Drive or emailed around — they live here, retrievable by anyone with access. Good looks like: every version of every contract attached to a contract record, rendered as PDF for viewing and downloadable as Word when editing is needed, with clear provenance (who created it, when, from what template). Storage needs for 15-40 contracts/month are trivial — this is about structure and access, not capacity.

### Search and Retrieval

Can you find the Acme Corp MSA from 18 months ago in under 30 seconds? Good looks like: full-text search across contract content, plus metadata filters (customer, contract type, status, date range, EP/CSM owner, revenue tier). For Terakeet's volume, this is straightforward — but it must work on executed contracts pushed from Contracts HQ as well as active contracts in the CLM.

### Audit Trail

Every action on every contract is logged: who did what, when, and from which status. Good looks like: an immutable event log per contract showing creation, edits, status changes, approvals, rejections, sends, and signatures. This exists primarily for legal defensibility — if a dispute arises over what was agreed or when something was approved, the audit trail is the source of truth. It also catches workflow errors ("why did this skip Legal review?").

---

## Differentiators (Competitive Advantage)

These are the features that make this system meaningfully better than Ironclad or a shared Google Drive. The AI layer is the core differentiator — everything here should lean into it.

### AI Drafting from Salesforce Data

The EP/CSM posts a request in Slack or clicks "Draft Contract" in the UI. The system pulls the Salesforce opportunity — customer name, effective date, contract value, payment terms, focus area, scope — connects to the Pricing Tool for correct line items, and drafts a complete MSA and/or SOW in minutes. The AI doesn't just fill in blanks — it writes the scope section in natural language based on the opportunity details, generates accurate pricing schedules, and flags any missing fields before drafting. This eliminates the manual find-and-replace process entirely and reduces drafting time from hours to minutes. The key quality bar: the drafted document should require only light review, not a full rewrite.

### AI Redline Analysis and Risk Scoring

When a customer returns a redlined Word document, the system ingests it, diffs it against the last sent version, and produces: a plain-English summary of every change the customer made, a risk score for each change (low/medium/high), an overall contract risk rating, and AI-recommended language for each flagged clause. This is the highest-value AI feature for Legal — instead of reading a 30-page redlined document from scratch, Legal gets a structured briefing. Risk scoring should be calibrated to Terakeet's standard positions (e.g., mutual limitation of liability = low risk; uncapped liability for IP infringement = high risk; payment terms extending beyond 60 days = medium risk).

### Automated Slack-Initiated Workflow

EPs and CSMs already initiate contract requests in Slack. The AI agent monitors the contract channel, parses natural language requests ("Can you get an MSA drafted for Acme Corp? Opportunity is in Salesforce, they need it by end of month"), extracts intent and key parameters, creates the contract record, pulls Salesforce data, and kicks off drafting — without the EP/CSM ever logging into the CLM. Confirmations, status updates, and review requests come back through Slack. This removes 100% of the manual handoff from request to draft initiation. The quality bar: the agent should handle the 5-6 most common request patterns without human intervention, and gracefully ask for clarification on ambiguous requests rather than failing silently.

### Smart Approval Routing Based on Contract Attributes

Not all contracts carry the same risk profile. A $5K/month renewal SOW with standard terms is not the same as a $200K/year custom MSA with non-standard IP provisions. The system routes based on configurable rules: contract value thresholds (e.g., >$100K requires VP approval), risk score from AI redline analysis (e.g., high-risk redlines require General Counsel review), contract type (MSA vs. SOW vs. Amendment), and outcome focus (performance-based clauses trigger additional review). For v1, this is Legal-only — but the routing engine must be rule-based and configurable so tiers can be added without code changes.

### AI-Recommended Language Updates

When a customer redline flags a high-risk clause, the system doesn't just score it — it suggests Terakeet's preferred alternative language. This operates from a pre-loaded playbook: for each common clause type (limitation of liability, IP ownership, termination for convenience, indemnification, data privacy), the system knows Terakeet's standard position and one or two acceptable fallback positions. Legal can accept the suggestion, modify it, or write their own counter. This compresses the time Legal spends on routine redlines and builds consistency in Terakeet's negotiating positions over time.

### Progress Tracking and Reporting

At 15-40 contracts/month, the bottlenecks are visible but not always tracked: how long does Legal review take on average? What percentage of contracts come back with redlines? Which customers redline the most aggressively? A lightweight dashboard surfacing contract cycle time, stage-by-stage duration, redline frequency, and approval turnaround gives leadership visibility without requiring a BI tool. This also supports the EP/CSM layer — they can see at a glance where their specific contracts are without pinging Legal or the contracts team.

---

## Anti-Features (Don't Build)

Features that enterprise CLM systems include but are wrong for this use case. Each one of these will consume build time, add complexity, and deliver zero value at Terakeet's scale.

### Customer-Facing Portal

Ironclad and Docusign CLM offer customer portals where counterparties log in to negotiate. At 15-40 contracts/month, customers interact via email and DocuSign. Building a portal requires authentication, permissioning, customer UX, and support — all for a workflow that email handles fine. Out of scope by design.

### PDF Redline Intake

Some CLM systems accept PDFs with annotations or scanned documents. Terakeet has standardized on Word with tracked changes. Supporting PDF redlines doubles the parsing complexity for no additional value — customers who send PDFs should be asked to resubmit as Word. Hard cutoff.

### Multi-Department Approval Chains (v1)

Finance approval, VP approval, executive sign-off chains — the infrastructure is worth building into the routing engine as a capability, but activating it in v1 adds process complexity before the core workflow is proven. Legal-only approval for v1. The routing engine should support adding tiers later; just don't configure or expose them at launch.

### Clause Library Browser

Enterprise CLMs have browsable clause libraries where Legal can search and insert pre-approved language. At this volume with two contract types (MSA/SOW), this is over-engineering. The AI already knows the standard positions. A clause library becomes relevant if the contract type catalog grows significantly — not now.

### Contract Analytics / BI Dashboard

Detailed reporting on clause frequency, customer negotiation patterns, obligation tracking over time — these are features for a 500-contract/month enterprise legal team. At 15-40/month, a simple status dashboard and cycle-time summary is the right scope. Don't build a reporting layer that requires ongoing maintenance and adds no operational value at this volume.

### Obligation / Renewal Tracking

Post-execution tracking of obligations (e.g., "notify customer 60 days before renewal", "deliver quarterly reports") is a legitimate CLM feature. At this volume with Legal owning contracts post-execution, this is handled operationally. Contracts HQ already exists as the archive. Adding obligation tracking in v1 expands scope without a validated need.

### Native eSignature

DocuSign is already the company standard. Building a native signature capability would create parallel infrastructure, require legal validity validation, and generate no benefit. DocuSign integration (send for signature, receive executed document, archive) is the right call — not a replacement.

### Mobile App

Contracts are negotiated at desks. No one needs to approve a redlined MSA from their phone. Web-only for v1 is the right constraint.

---

## Feature Complexity Matrix

| Feature | Complexity | Dependencies | Priority |
|---|---|---|---|
| Contract drafting from templates | Medium | Template conversion, Salesforce API | P0 |
| Salesforce data pull for drafting | Medium | Salesforce API, field mapping | P0 |
| Status tracking + dashboard | Low | Contract data model | P0 |
| Document storage (versioned) | Low | Storage layer | P0 |
| Approval workflow (Legal-only) | Medium | Notifications, status engine | P0 |
| Audit trail | Low | Event logging | P0 |
| DocuSign integration | Medium | DocuSign API, contract status | P0 |
| Post-signature push to Contracts HQ | Low | Contracts HQ API, DocuSign webhook | P0 |
| Slack-initiated workflow | High | Slack API, AI agent, Salesforce pull | P1 |
| AI drafting (natural language scope) | High | Template engine, Claude API | P1 |
| Version control + diff view | Medium | Storage layer, diff rendering | P1 |
| Search and retrieval | Medium | Indexing, Contracts HQ data | P1 |
| Customer redline intake (Word diff) | High | Word/DOCX parsing, diff engine | P1 |
| AI redline analysis + risk scoring | High | Redline diff, Claude API, risk playbook | P1 |
| AI-recommended language updates | High | Risk scoring, playbook, Claude API | P1 |
| Smart approval routing (rule-based) | Medium | Approval workflow, contract attributes | P2 |
| Progress tracking + reporting | Low | Status data, cycle-time calc | P2 |
| Pricing Tool integration | Medium | Salesforce/Pricing Tool API | P1 |

*P0 = launch blocker, P1 = v1 feature, P2 = post-launch enhancement*

---

## Feature Dependencies

Build order matters. These are the hard dependencies — a feature cannot be built until its dependencies are stable.

```
Contract Data Model
    └── Status Tracking
    └── Audit Trail
    └── Document Storage
            └── Version Control
            └── Search and Retrieval

Template Engine
    └── Contract Drafting from Templates
            └── AI Drafting (natural language)
                    └── Salesforce Data Pull
                    └── Pricing Tool Integration

Approval Workflow
    └── Smart Approval Routing (rule-based)
    └── Notifications (Slack / email)

DocuSign Integration
    └── Post-signature push to Contracts HQ

Word/DOCX Parsing + Diff Engine
    └── Customer Redline Intake
            └── AI Redline Analysis + Risk Scoring
                    └── AI-Recommended Language Updates

Slack Integration + AI Agent
    └── Slack-Initiated Workflow
            └── Salesforce Data Pull (must exist first)
            └── Template Engine (must exist first)
```

### Critical Path for v1 Launch

1. Contract data model and status engine
2. Template engine with Salesforce field mapping
3. Document storage with versioning
4. Approval workflow (Legal-only)
5. DocuSign integration + Contracts HQ push
6. AI drafting layer (Claude API on top of template engine)
7. Slack-initiated workflow
8. Word diff engine + AI redline analysis

Items 1-5 are the foundational layer. Items 6-8 are the AI differentiators. The system is functional without 6-8, but not meaningfully better than what exists today.

---

## Key Judgment Calls for Terakeet

**Template conversion is the first real work.** The current Google Docs templates need to be decomposed into structured variables before any of the AI layer can work. This is a Legal stakeholder task, not an engineering task — someone needs to decide what every placeholder is and what its source of truth is (Salesforce field, manual input, or AI-generated).

**Risk scoring needs a calibrated playbook before launch.** AI risk scoring is only useful if it reflects Terakeet's actual legal positions. Before the redline analysis feature ships, Legal needs to document: what clauses they care about, what their standard position is, and what triggers high/medium/low risk. Without this, the AI scores against generic best practices, which may not match Terakeet's risk tolerance.

**The Slack agent needs fallback handling from day one.** If the agent can't parse a request or can't find the Salesforce opportunity, it must ask for clarification in the thread — not fail silently or create a blank contract record. Graceful degradation is a requirement, not a nice-to-have.

**Contracts HQ integration needs a clear data contract.** Post-signature push should be defined upfront: what fields does Contracts HQ expect, what document format, what triggers the push. Retrofitting this after the CLM is built will be painful.
