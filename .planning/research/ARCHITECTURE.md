# Architecture Research: CLM System

*Based on: Terakeet CLM project requirements, Replit platform constraints, standard CLM patterns from Ironclad/Conga/Icertis, and the specific integration surface (Salesforce, DocuSign, Slack, Contracts HQ).*

---

## System Components

### 1. Slack Bot / Intake Service

**Responsibility:** Entry point for all contract requests. Listens on designated Slack channel(s) for natural-language messages from EPs and CSMs. Parses intent, extracts deal identifiers (Opportunity ID, account name, deal type), validates the request has enough data to proceed, and triggers the contract engine.

**Key behaviors:**
- Listen for messages matching contract-request patterns (via Slack Events API or Socket Mode)
- Use Claude to parse free-form natural language into structured intake data: `{ opportunity_id, contract_type, requester, special_instructions }`
- Post threaded status updates back to the channel as the contract progresses
- Handle ambiguous requests by asking clarifying questions in-thread before proceeding
- Support commands: request new contract, check status, trigger re-draft, mark ready for signature

**Replit constraint:** Slack's Events API requires a publicly reachable HTTPS endpoint. Replit Deployments provide this via autoscale or reserved VM. Do not use Slack Socket Mode in production — it requires a persistent connection that Replit's sleep/wake cycle can break.

---

### 2. Contract Engine

**Responsibility:** The core orchestrator. Owns contract state, drives lifecycle transitions, coordinates all other services. This is the brain of the system.

**Key behaviors:**
- Manages the contract state machine (see Approval Workflow Engine section)
- Instantiates new contracts from templates + SF data
- Maintains version history — every draft, redline, or revision creates a new immutable version record
- Routes contracts to the correct approver(s) based on configurable rules (revenue threshold, contract type, risk score)
- Emits events consumed by other services (e.g., "contract reached PENDING_SIGNATURE" triggers DocuSign service)
- Exposes an internal REST API consumed by the Web UI and other services

**Data owned:** Contract records, Version records, Approval records, event log

---

### 3. AI Service

**Responsibility:** Claude integration layer. All calls to the Anthropic API are routed through this service. It is stateless — context is assembled and passed in by the caller.

**Key behaviors:**
- **Drafting:** Given a template + Salesforce deal data, produce a fully populated contract draft. Outputs structured markdown or DOCX-compatible format.
- **Redline review:** Given a customer-modified Word doc (parsed to text diff), analyze each deviation from standard language. Output: risk score per clause, severity flag (low/medium/high/blocker), plain-English explanation, and recommended counter-language.
- **Executive summary:** Given a contract version, produce a 3-5 bullet summary suitable for a Legal reviewer or executive approver.
- **Risk scoring:** Aggregate clause-level risk into a contract-level score (0–100). Feed this into approval routing rules.
- **Prompt management:** Prompts are stored as versioned templates in the database, not hardcoded. This lets Legal tune AI behavior without a code deploy.

**Replit constraint:** Anthropic API calls are synchronous and can take 15–45 seconds for long documents. Use async job processing (a simple queue table in the DB polled by a background worker) rather than holding HTTP connections open. Replit's autoscale deployments can handle concurrent requests but connection timeouts will bite long-running synchronous calls.

---

### 4. Document Service

**Responsibility:** All Word document I/O. Handles template rendering (fill placeholders with SF data), DOCX generation, tracked-change parsing, and diff/redline comparison between versions.

**Key behaviors:**
- **Template rendering:** Parse DOCX templates with `{{placeholder}}` syntax. Inject Salesforce fields. Output a populated DOCX.
- **Tracked change parsing:** Accept customer-submitted DOCX with tracked changes. Extract: original text, proposed text, change type (insert/delete/replace), location (section/clause). Convert to structured diff format consumed by AI Service.
- **Redline generation:** Given two document versions, generate a DOCX with Word-compatible tracked changes showing what changed between versions.
- **DOCX → text extraction:** For AI processing, strip formatting and extract clean text with section markers.
- **Storage handoff:** After generating a document, store the binary in the Storage layer and return a reference URI.

**Libraries:** `python-docx` (Python) or `docx` + `mammoth` (Node.js) for DOCX manipulation. `diff-match-patch` or similar for text-level diffing. Avoid LibreOffice headless unless absolutely necessary — it's heavy and unreliable on Replit.

**Replit constraint:** File processing is CPU-bound. Keep document operations synchronous but bounded (documents are <1MB). Do not store binary files in memory across requests — stream to/from storage immediately.

---

### 5. Integration Layer

**Responsibility:** Thin connector modules for each external system. Each connector owns its own auth, retry logic, and data mapping. The Contract Engine calls connectors; connectors do not call each other.

**Salesforce Connector:**
- Auth: OAuth 2.0 client credentials flow (server-to-server). Store `client_id`, `client_secret`, `instance_url` in Replit Secrets.
- Pull: Opportunity fields (account name, close date, ARR, contract type, focus area), Account fields (billing address, legal entity name), linked Pricing Tool output
- Write: Update Opportunity stage, attach contract document to Opportunity, log contract milestones as Activity records
- Query via SOQL REST API. Cache Opportunity data per-contract — don't re-query SF on every operation.

**DocuSign Connector:**
- Auth: JWT Grant (service account). Store RSA private key in Replit Secrets.
- Send envelope: POST document(s) + signer list + routing order to Envelopes API
- Webhook: DocuSign Connect (webhook) posts envelope status events (sent, delivered, completed, declined) to a registered endpoint in this app. Store a webhook secret and verify on receipt.
- On completion: Pull signed PDF from DocuSign, pass to Contracts HQ connector

**Contracts HQ Connector:**
- This is an internal Replit app. Integration options in order of preference:
  1. Direct database write if both apps share a Replit PostgreSQL instance (cleanest, no API needed)
  2. Internal HTTP API if Contracts HQ exposes one (use Replit's private networking between Repls)
  3. Shared object storage (both apps read/write the same Replit Object Storage bucket)
- Push: signed PDF, metadata (account, ARR, effective date, contract type, executed date, Salesforce Opportunity ID)

**Pricing Tool Connector:**
- Pricing data is surfaced via Salesforce (per PROJECT.md). Pull pricing fields from the linked SF Opportunity or related object — no direct Pricing Tool API needed unless SF doesn't expose the final pricing output.
- If a direct API is required: treat as a standard REST connector with SF credentials or a dedicated service account.

**Slack Connector:**
- Used by Intake Service (inbound events) and Contract Engine (outbound status messages)
- Auth: Bot token stored in Replit Secrets
- Outbound: `chat.postMessage` with `thread_ts` to keep updates threaded to the original request

---

### 6. Approval Workflow Engine

**Responsibility:** Manages the contract state machine. Defines valid state transitions, enforces who can trigger them, and records every transition with timestamp and actor.

**State machine:**

```
DRAFT
  └─ [AI draft complete] → INTERNAL_REVIEW
       └─ [Legal requests changes] → DRAFT (new version)
       └─ [Legal approves] → APPROVED_INTERNAL
            └─ [Send to customer] → WITH_CUSTOMER
                 └─ [Customer returns redlines] → CUSTOMER_REDLINE
                      └─ [Legal reviews, rejects] → NEGOTIATION
                           └─ [Legal approves counter] → APPROVED_INTERNAL (new version)
                      └─ [Legal accepts all] → APPROVED_FINAL
                 └─ [Customer accepts as-is] → APPROVED_FINAL
            └─ [APPROVED_FINAL] → PENDING_SIGNATURE
                 └─ [DocuSign sent] → AWAITING_SIGNATURE
                      └─ [All parties signed] → EXECUTED
                      └─ [Declined/voided] → VOIDED
  └─ [Cancelled] → CANCELLED (from any state)
```

**Transition rules (v1 — Legal-only approval):**
| Transition | Permitted Actor |
|---|---|
| DRAFT → INTERNAL_REVIEW | System (auto, on AI draft complete) |
| INTERNAL_REVIEW → DRAFT | Legal |
| INTERNAL_REVIEW → APPROVED_INTERNAL | Legal |
| APPROVED_INTERNAL → WITH_CUSTOMER | Legal or EP |
| WITH_CUSTOMER → CUSTOMER_REDLINE | System (on document receipt) |
| CUSTOMER_REDLINE → NEGOTIATION | Legal |
| CUSTOMER_REDLINE → APPROVED_FINAL | Legal |
| NEGOTIATION → APPROVED_INTERNAL | Legal |
| APPROVED_FINAL → PENDING_SIGNATURE | Legal |
| PENDING_SIGNATURE → AWAITING_SIGNATURE | System (on DocuSign send) |
| AWAITING_SIGNATURE → EXECUTED | System (on DocuSign webhook) |
| Any → CANCELLED | Legal or Admin |

**Implementation:** A `transitions` table logs every state change. The engine validates the requested transition against allowed transitions before applying it. No state is ever overwritten — the current state is always the latest entry in the transitions log (event sourcing lite).

---

### 7. Web UI

**Responsibility:** Internal dashboard for Legal and Admins to manage contracts, review AI drafts, process redlines, trigger approvals, and monitor pipeline.

**Key views:**
- **Contract list:** All active contracts with status, requester, account, ARR, days in current state, overdue flags
- **Contract detail:** Current version, full version history, AI risk summary, approval thread, comments, action buttons (approve, request changes, send to customer, send to DocuSign)
- **Redline review:** Side-by-side view of current Terakeet draft vs. customer redlines, with AI risk annotations per clause, accept/reject controls, counter-language suggestions
- **Template manager:** CRUD for contract templates and prompt templates (Legal-editable without code deploy)
- **Settings:** Approval routing rules, integration status/health

**Tech stack recommendation:** Single-page app using React or plain HTML + HTMX (lighter, works well with Replit). Backend serves a REST API from the Contract Engine. No separate frontend service needed — serve static assets from the same Replit app.

**Replit constraint:** Replit's built-in web serving works well for this scale (15–40 contracts/month). Use Replit's managed PostgreSQL for session storage. No Redis needed at this volume.

---

### 8. Storage

**Responsibility:** Persistent storage for documents (binary) and structured data (metadata, state, relationships).

**Document storage — Replit Object Storage:**
- Store all DOCX and PDF binary files
- Key schema: `contracts/{contract_id}/versions/{version_id}/{filename}.docx`
- Immutable — never overwrite a stored version; always write a new key
- Signed URLs for temporary download links served to the UI

**Structured data — Replit PostgreSQL (or Neon):**
- Relational store for all entities (see Data Model section)
- Single database instance shared across the application
- Connection pooling via `pg` (Node) or `psycopg2` / `asyncpg` (Python)

**Replit constraint:** Replit's managed Postgres has a storage limit per plan. At 15–40 contracts/month with small documents, this is not a concern for v1. Object Storage handles all binary files — do not store DOCX/PDF blobs in Postgres.

---

## Data Flow

```
1. OPPORTUNITY CREATED IN SALESFORCE
   └─ EP/CSM posts in Slack: "Need MSA for Acme Corp, Opp ID 00680000"

2. SLACK INTAKE
   └─ Slack Bot receives message via Events API webhook
   └─ AI Service parses message → { opportunity_id: "006800...", contract_type: "MSA", requester: "ep@terakeet.com" }
   └─ Contract Engine creates Contract record (state: DRAFT)
   └─ Slack Bot replies in thread: "Got it — pulling Salesforce data now"

3. SALESFORCE DATA PULL
   └─ Salesforce Connector fetches Opportunity + Account fields
   └─ Includes pricing from linked Pricing Tool data in SF
   └─ Data cached on Contract record

4. AI DRAFTING
   └─ AI Service receives: template + SF deal data + prompt template
   └─ Claude generates populated draft (async job, ~20–40s)
   └─ Document Service renders DOCX from AI output
   └─ Version 1 stored in Object Storage
   └─ Contract state → INTERNAL_REVIEW
   └─ Slack notification: "Draft ready for review: [link]"

5. INTERNAL REVIEW / APPROVAL CYCLE
   └─ Legal opens Web UI, reviews contract detail + AI summary
   └─ Legal comments, requests changes → state → DRAFT (new version)
   └─ Or: Legal approves → state → APPROVED_INTERNAL
   └─ Each revision creates a new Version record; prior versions immutable

6. CUSTOMER REDLINE INTAKE
   └─ EP emails customer the contract DOCX (or attaches from UI)
   └─ Customer returns redlined DOCX (tracked changes)
   └─ EP uploads to Web UI → state → CUSTOMER_REDLINE
   └─ New Version record created for customer redline

7. AI RISK ANALYSIS
   └─ Document Service parses customer DOCX tracked changes
   └─ AI Service analyzes each deviation: risk score, severity, recommended counter-language
   └─ Risk summary stored on Version record
   └─ Web UI displays clause-by-clause redline review with AI annotations
   └─ Slack notification to Legal: "Customer redlines received — AI risk score: 72/100 (Medium)"

8. NEGOTIATION / FINAL APPROVAL
   └─ Legal accepts/rejects/counters each clause in Web UI
   └─ If countered: Document Service generates new DOCX with Terakeet's counter-redlines
   └─ New Version, state cycles back through APPROVED_INTERNAL → WITH_CUSTOMER as needed
   └─ When Legal approves final version: state → APPROVED_FINAL

9. DOCUSIGN
   └─ Legal triggers send-for-signature in Web UI
   └─ Document Service generates clean final DOCX (no tracked changes)
   └─ DocuSign Connector creates envelope, sends to signers
   └─ State → AWAITING_SIGNATURE
   └─ DocuSign webhook fires on each signer action
   └─ On full execution: state → EXECUTED, signed PDF stored in Object Storage

10. CONTRACTS HQ ARCHIVAL
    └─ On EXECUTED: Contracts HQ Connector pushes signed PDF + metadata
    └─ Contract record updated with executed_at, docusign_envelope_id
    └─ Slack notification: "Contract executed and archived — Acme Corp MSA"
```

---

## Component Boundaries

```
┌─────────────────────────────────────────────────────────────────┐
│                        REPLIT APPLICATION                        │
│                                                                   │
│  ┌──────────────┐    ┌────────────────────────────────────────┐  │
│  │  Slack Bot   │───▶│           Contract Engine              │  │
│  │ (webhook     │    │  - State machine                       │  │
│  │  receiver)   │    │  - Version control                     │  │
│  └──────────────┘    │  - Routing rules                       │  │
│                       │  - Event emission                      │  │
│  ┌──────────────┐    │  - Internal REST API                   │  │
│  │   Web UI     │───▶│                                        │  │
│  │ (React/HTMX) │    └────────┬───────────────────────────────┘  │
│  └──────────────┘             │                                   │
│                               │ calls                             │
│              ┌────────────────┼────────────────┐                 │
│              ▼                ▼                ▼                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │  AI Service  │  │  Document    │  │  Integration │           │
│  │  (Claude)    │  │  Service     │  │  Layer       │           │
│  │              │  │  (DOCX I/O)  │  │              │           │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘           │
│         │                 │                  │                    │
│         │                 ▼                  │                    │
│         │        ┌──────────────┐            │                    │
│         │        │   Storage    │            │                    │
│         │        │  - Postgres  │◀───────────┘                   │
│         │        │  - Obj Store │                                 │
│         └───────▶│              │                                 │
│                  └──────────────┘                                 │
└─────────────────────────────────────────────────────────────────┘
          │                                    │
          ▼ Anthropic API              ▼ External APIs
   (claude-3-5-sonnet)        Salesforce / DocuSign / Slack /
                               Contracts HQ (internal Replit)
```

**API contracts between components:**

| Caller | Callee | Interface |
|---|---|---|
| Slack Bot | Contract Engine | Internal function call or HTTP POST `/contracts` |
| Web UI | Contract Engine | REST API: `GET/POST /contracts`, `POST /contracts/:id/transitions`, `GET /contracts/:id/versions` |
| Contract Engine | AI Service | Internal async job: `{ job_type, contract_id, version_id, payload }` |
| Contract Engine | Document Service | Internal function: `render_template(template_id, data)`, `parse_redlines(docx_bytes)` |
| Contract Engine | Integration Layer | Internal function calls per connector: `sf.get_opportunity(id)`, `docusign.send_envelope(...)`, etc. |
| Document Service | Storage | Read/write Object Storage via Replit SDK |
| AI Service | Storage | Write AI outputs (summaries, risk reports) to Postgres via Contract Engine |
| Integration Layer | Storage | Read/write contract metadata to Postgres |

All internal communication is in-process function calls within the same Replit app — no internal HTTP between components except for the Web UI (which calls the Contract Engine REST API from the browser). This keeps latency low and avoids distributed systems complexity at this scale.

---

## Suggested Build Order

Build in dependency order: nothing should require a component that doesn't exist yet.

**Phase 1 — Data foundation (no external dependencies)**
1. Database schema + migrations
2. Storage layer (Postgres client, Object Storage client)
3. Contract Engine core: data access layer, state machine (no external calls yet — test with mock data)

**Phase 2 — Document pipeline (core value, testable in isolation)**
4. Document Service: template rendering (DOCX from placeholder templates)
5. Document Service: tracked-change parsing (accept customer DOCX, extract diff)
6. AI Service: drafting prompt + Claude integration (test with hardcoded SF data)
7. AI Service: redline review + risk scoring

**Phase 3 — Integrations (external systems)**
8. Salesforce Connector: read Opportunity/Account data
9. Slack Connector: send messages (outbound only first, easier to test)
10. Slack Bot: inbound webhook, message parsing, intake flow

**Phase 4 — Approval workflow + UI**
11. Approval Workflow Engine: full state machine with transition validation
12. Web UI: contract list + detail views
13. Web UI: redline review interface

**Phase 5 — Execution + archival**
14. DocuSign Connector: send envelope + webhook receiver
15. Contracts HQ Connector: push executed contract

**Phase 6 — Polish**
16. Approval routing rules (configurable by revenue/risk/type)
17. Prompt template management in UI
18. Notifications and status reporting

---

## Data Model

### contracts
```sql
id                  UUID PRIMARY KEY
salesforce_opp_id   VARCHAR NOT NULL
account_name        VARCHAR NOT NULL
contract_type       VARCHAR NOT NULL  -- 'MSA', 'SOW', 'Amendment'
status              VARCHAR NOT NULL  -- current state machine state
requester_email     VARCHAR NOT NULL
requester_slack_id  VARCHAR
slack_channel_id    VARCHAR
slack_thread_ts     VARCHAR          -- for threaded replies
arr_value           DECIMAL(12,2)
focus_area          VARCHAR
sf_data_snapshot    JSONB            -- snapshot of SF fields at intake time
risk_score          INTEGER          -- 0-100, from latest AI analysis
created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
```

### contract_versions
```sql
id                  UUID PRIMARY KEY
contract_id         UUID REFERENCES contracts(id)
version_number      INTEGER NOT NULL  -- monotonically increasing per contract
version_type        VARCHAR NOT NULL  -- 'AI_DRAFT', 'INTERNAL_REVISION', 'CUSTOMER_REDLINE', 'COUNTER', 'FINAL'
docx_storage_key    VARCHAR          -- Object Storage key for the DOCX
pdf_storage_key     VARCHAR          -- set on final/executed versions
created_by          VARCHAR NOT NULL  -- 'system', 'legal@terakeet.com', etc.
created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
notes               TEXT
ai_summary          TEXT             -- AI-generated plain-English summary
risk_report         JSONB            -- structured risk analysis: [{ clause, risk_level, description, counter_language }]
risk_score          INTEGER
UNIQUE(contract_id, version_number)
```

### contract_transitions
```sql
id                  UUID PRIMARY KEY
contract_id         UUID REFERENCES contracts(id)
from_state          VARCHAR NOT NULL
to_state            VARCHAR NOT NULL
triggered_by        VARCHAR NOT NULL  -- actor: 'system', user email
trigger_reason      TEXT             -- optional note
transitioned_at     TIMESTAMPTZ NOT NULL DEFAULT now()
```

### contract_comments
```sql
id                  UUID PRIMARY KEY
contract_id         UUID REFERENCES contracts(id)
version_id          UUID REFERENCES contract_versions(id)
author              VARCHAR NOT NULL
body                TEXT NOT NULL
comment_type        VARCHAR NOT NULL  -- 'review_note', 'approval_comment', 'system_note'
created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
```

### contract_approvals
```sql
id                  UUID PRIMARY KEY
contract_id         UUID REFERENCES contracts(id)
version_id          UUID REFERENCES contract_versions(id)
approver_email      VARCHAR NOT NULL
approval_type       VARCHAR NOT NULL  -- 'legal_review', 'final_approval'
decision            VARCHAR          -- 'approved', 'changes_requested', NULL (pending)
decided_at          TIMESTAMPTZ
notes               TEXT
requested_at        TIMESTAMPTZ NOT NULL DEFAULT now()
```

### templates
```sql
id                  UUID PRIMARY KEY
name                VARCHAR NOT NULL
contract_type       VARCHAR NOT NULL  -- 'MSA', 'SOW', 'Amendment'
docx_storage_key    VARCHAR NOT NULL  -- the master template DOCX
placeholder_schema  JSONB NOT NULL    -- { field_name: { source: 'salesforce'|'manual', sf_field: 'Amount' } }
is_active           BOOLEAN NOT NULL DEFAULT true
version             INTEGER NOT NULL DEFAULT 1
created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
```

### prompt_templates
```sql
id                  UUID PRIMARY KEY
name                VARCHAR NOT NULL  -- 'draft_msa', 'review_redlines', 'executive_summary'
prompt_type         VARCHAR NOT NULL  -- 'drafting', 'redline_review', 'risk_scoring', 'summary'
system_prompt       TEXT NOT NULL
user_prompt_template TEXT NOT NULL   -- Jinja2 or Handlebars syntax with {{ variables }}
model               VARCHAR NOT NULL DEFAULT 'claude-3-5-sonnet-20241022'
is_active           BOOLEAN NOT NULL DEFAULT true
version             INTEGER NOT NULL DEFAULT 1
updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
```

### async_jobs
```sql
id                  UUID PRIMARY KEY
job_type            VARCHAR NOT NULL  -- 'ai_draft', 'ai_redline_review', 'docusign_send'
contract_id         UUID REFERENCES contracts(id)
version_id          UUID REFERENCES contract_versions(id)
status              VARCHAR NOT NULL DEFAULT 'pending'  -- 'pending', 'running', 'complete', 'failed'
payload             JSONB
result              JSONB
error               TEXT
created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
started_at          TIMESTAMPTZ
completed_at        TIMESTAMPTZ
attempts            INTEGER NOT NULL DEFAULT 0
```

*The `async_jobs` table serves as a lightweight job queue — a background worker polls for `pending` jobs and processes them. No Redis or external queue needed at 15–40 contracts/month.*

---

## Replit Platform Notes

**Hosting model:** Deploy as a single Replit app using Autoscale Deployment (handles the public HTTPS endpoint requirement for Slack and DocuSign webhooks). One codebase, one deployment.

**Environment variables:** All secrets (Salesforce credentials, Anthropic API key, DocuSign JWT key, Slack bot token, DocuSign webhook secret) stored in Replit Secrets — never in code or version control.

**Sleep/wake:** Replit's free-tier Repls sleep on inactivity. Use a paid Deployment (Autoscale or Reserved VM) so webhook receivers never miss events. A sleeping Repl will drop incoming Slack Events API callbacks.

**Database:** Replit managed PostgreSQL is the right choice here. Alternatively, Neon (serverless Postgres) works well and has a generous free tier. Do not use Replit's legacy key-value store (db) for anything structural.

**Background jobs:** A simple polling worker (runs in the same process as a background thread/interval) checks `async_jobs` for pending work every 5–10 seconds. No need for Celery, BullMQ, or any external queue at this volume.

**File size:** Word documents for contracts are typically 50–500KB. Replit Object Storage handles this fine. Budget ~50MB total storage for 1 year of contracts at this volume.

**Colocating with Contracts HQ:** If Contracts HQ is a separate Replit app, they can share a Postgres database (same connection string). This is the cleanest integration path — CLM writes the executed contract record directly to Contracts HQ's tables on execution. Coordinate the schema with the Contracts HQ app owner.

**Language choice:** Python or Node.js both work on Replit. Python is preferable here because `python-docx` is the most mature library for DOCX manipulation, and LangChain/Anthropic's Python SDK has the richest ecosystem for AI workflows. Node is a viable alternative if the team is more JS-native.

---

*Last updated: 2026-03-24*
