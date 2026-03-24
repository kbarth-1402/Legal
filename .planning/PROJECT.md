# Terakeet Contract Lifecycle Management (CLM)

## What This Is

An AI-powered contract lifecycle management system built on Replit that replaces Google Docs-based contract drafting and manual workflows. It automates the full contract process — from Salesforce opportunity conversion through drafting, internal review, customer negotiation, DocuSign execution, and final archival in Contracts HQ — with an AI agent acting as a Contract Admin/Paralegal throughout.

## Core Value

Contracts move from Salesforce opportunity to signed document with minimal manual effort — AI drafts, routes, tracks, and summarizes while humans focus on review, strategy, and final approval.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] AI agent drafts MSA/SOW from standard templates using Salesforce data
- [ ] Slack-initiated workflow (EP/CSM posts in channel, AI agent parses and acts)
- [ ] Automated data pull from Salesforce (dates, monthly value, customer, focus area)
- [ ] Connection to Pricing Tool via Salesforce for correct pricing
- [ ] Internal review, redline, and approval workflow (Ironclad-style)
- [ ] Version control across all drafting and negotiation stages
- [ ] Customer redline intake (Word docs with tracked changes)
- [ ] AI-powered redline review with risk scoring and executive summaries
- [ ] AI-recommended language updates to limit Terakeet risk
- [ ] Configurable approval routing based on revenue, outcome focus, risk level
- [ ] Progress tracking and reporting throughout drafting/review/negotiation
- [ ] DocuSign integration for final signature
- [ ] Post-signature push to Contracts HQ (Replit internal app)
- [ ] Workflow automation with minimal manual input

### Out of Scope

- Customer-facing portal — contracts handled internally, customers interact via email/DocuSign
- PDF redline intake — customers send Word docs with tracked changes only
- Multi-department approval chains — Legal is sole approver (may revisit for tiered approval later)
- Mobile app — web-only for v1
- Google Docs integration — this system replaces Google Docs workflow entirely

## Context

**Current state:** Contracts are drafted manually in Google Docs using standard templates with find/replace for customer data. EPs/CSMs request contract actions via Slack. Finalized contracts live in Contracts HQ (internal Replit app). Data lives in Salesforce (also accessible via Snowflake).

**Systems landscape:**
- **Salesforce** — Leads, Accounts, Opportunities (source of truth for deal data)
- **Snowflake** — Mirror of Salesforce data, available for reporting/analytics
- **Google Drive** — Current contract drafting (being replaced)
- **Contracts HQ (Replit)** — Internal app for finalized contract storage
- **Slack** — Contract request initiation channel
- **Pricing Tool** — Connected to Salesforce, determines correct pricing
- **DocuSign** — Signature platform (to be integrated)

**Volume:** 15-40 contracts/month, moderate volume with mix of standard and custom deals.

**AI agent role:** Draft only — AI drafts documents and suggests language, humans approve everything. AI does not autonomously approve or finalize any contract action.

**Template format:** Google Docs with manual placeholder replacement. Will need to be converted to structured templates for the new system.

## Constraints

- **Platform**: Replit — build alongside existing Contracts HQ app
- **AI Authority**: Draft-only — all approvals require human sign-off
- **Approval Chain**: Legal-only for v1 (single approval role)
- **Redline Format**: Word documents with tracked changes (customer input format)
- **Data Source**: Salesforce is source of truth for all deal data
- **Integration**: Must connect to existing Pricing Tool, DocuSign, Contracts HQ, Slack

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Build on Replit | Colocate with existing Contracts HQ app | — Pending |
| Replace Google Docs entirely | Current process is manual, error-prone | — Pending |
| AI as draft-only assistant | Risk management — humans must approve all contract actions | — Pending |
| Legal-only approval chain | Simplify v1, avoid complex multi-department routing | — Pending |
| Word redlines only | Standardize customer input format, enable diff/tracking | — Pending |
| Slack channel message intake | EPs already initiate in Slack, AI parses natural language requests | — Pending |

---
*Last updated: 2026-03-24 after initialization*
