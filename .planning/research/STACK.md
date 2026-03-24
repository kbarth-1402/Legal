# Stack Research: CLM System

> Research compiled 2026-03-24 for Terakeet CLM greenfield build on Replit.
> Scope: AI-assisted contract drafting, redline review, approval routing, DocuSign execution, Contracts HQ push.
> Volume: 15-40 contracts/month. Internal users only. Replit-hosted.

---

## Recommended Stack

| Component | Recommendation | Version | Rationale |
|---|---|---|---|
| Backend framework | Node.js + Express | Express 4.x / Node 20 LTS | Replit's native runtime, minimal cold start, huge ecosystem, matches Contracts HQ likely stack |
| Frontend | React + Vite | React 18, Vite 5 | Fast HMR on Replit, component ecosystem for document UIs, widely understood |
| UI components | shadcn/ui + Tailwind CSS | shadcn/ui latest, Tailwind 3 | No install bloat, copy-paste components, excellent for data-dense workflows |
| Database | PostgreSQL via Neon | Neon serverless Postgres | Replit-native integration, serverless scales to zero (fits 15-40 contracts/month), full SQL for complex workflow queries |
| ORM | Drizzle ORM | 0.30.x | Lightweight, TypeScript-first, excellent with Neon, no heavy runtime overhead |
| Document processing | mammoth.js | 1.7.x | Word .docx to HTML/text, handles tracked changes extraction in Node |
| Tracked changes diff | docx-diff / custom diff | — | No perfect off-the-shelf; use diff-match-patch on extracted text from mammoth |
| Word doc generation | docxtemplater | 3.x | Template-based .docx generation from JSON data, handles MSA/SOW fill-in |
| AI integration | Anthropic SDK (@anthropic-ai/sdk) | 0.24.x | Official Node SDK, streaming support, tool use for structured outputs |
| Salesforce API | jsforce | 2.x | Battle-tested Node Salesforce client, OAuth2, SOQL, object CRUD |
| Slack integration | Bolt for JavaScript (@slack/bolt) | 3.x | Official Slack SDK, Socket Mode for Replit (no public URL needed) |
| DocuSign API | docusign-esign (Node) | 5.x | Official Node SDK, embedded signing flow, envelope management |
| Authentication | Clerk | latest | Fastest auth for internal apps, SSO/email, no infra to manage, Replit-compatible |
| File storage | Cloudflare R2 | — | S3-compatible, zero egress fees, 10GB free tier, versioning for contract docs |
| File storage client | @aws-sdk/client-s3 | 3.x | Works with R2 via S3-compatible API |
| Task queue | BullMQ + Redis (Upstash) | BullMQ 5.x | Async processing for AI drafting jobs, Upstash Redis has free tier, serverless |
| Email notifications | Resend | latest | Simple API, reliable delivery, easy templating for approval notifications |

---

## Component Details

### Backend Framework: Node.js + Express

**Why Express over FastAPI/Python:**
- Replit's fastest cold start is with Node. Python spins up slower and has heavier memory overhead — relevant on shared Replit infrastructure.
- If Contracts HQ is already Node (most Replit apps are), you share runtime, can share libraries, and potentially monorepo.
- The entire integration surface (jsforce, @slack/bolt, docusign-esign, @anthropic-ai/sdk) has first-class Node support. Python equivalents are thinner or less maintained.
- Express 4.x is stable, production-proven, and has zero surprises. No need for the complexity of Fastify or Hapi at this volume.

**Structure recommendation:** Single Express app with route modules per domain: `/contracts`, `/salesforce`, `/slack`, `/docusign`, `/ai`. Keep it flat — no need for microservices at 15-40 contracts/month.

**Node version:** 20 LTS. Replit supports it natively. Required for top-level await and the stable fetch API.

---

### Frontend: React + Vite + shadcn/ui

**Why React:**
- Document management UIs (side-by-side redline view, version history, approval state badges) map cleanly to React's component model.
- Vite 5 is the correct build tool for Replit — fast HMR, no webpack memory issues, builds in seconds.
- shadcn/ui is the right choice here: components are copied into your project (no runtime dependency), built on Radix UI primitives for accessibility, and Tailwind-styled. A data table for contract list, a drawer for approval actions, a diff viewer — all available out of the box.

**Key UI patterns needed:**
- Contract list with status columns (Draft / In Review / Negotiation / Executed)
- Split-pane document viewer for redline review
- Approval action panel (approve / request changes / escalate)
- Version history sidebar

**What to use for the diff view:** `react-diff-viewer-continued` (fork of react-diff-viewer, actively maintained). Renders word-level diffs for redline summaries Claude generates.

---

### Database: PostgreSQL via Neon

**Why Neon over SQLite, Supabase, or PlanetScale:**
- Neon is the default Replit database integration as of 2024 — provisioning is one click, connection strings inject as env vars automatically.
- Full PostgreSQL means proper JSON columns for contract metadata, array types for approval chains, and row-level locking for concurrent version writes.
- Serverless branch model is useful: spin up a branch for testing without touching production data.
- Supabase is heavier (comes with auth, realtime, storage you won't use). PlanetScale is MySQL-based and lacks Postgres features needed for workflow state.

**Key tables:**
```
contracts           — id, salesforce_opp_id, status, current_version_id, created_at
contract_versions   — id, contract_id, version_number, file_url, diff_from_prev, created_by, created_at
approvals           — id, contract_id, approver_id, status, comments, decided_at
ai_analyses         — id, contract_version_id, type (risk_score|redline_summary|draft), result_json, tokens_used, created_at
slack_events        — id, slack_ts, channel, user_id, parsed_intent, contract_id, created_at
```

**ORM: Drizzle over Prisma:**
- Prisma's query engine binary is a problem on Replit — it's large, requires native compilation, and causes deployment friction.
- Drizzle is TypeScript-native, zero binary overhead, and generates SQL you can inspect and reason about. Schema is code. Migration story is clean.

---

### Document Processing

This is the trickiest part of the stack. There is no single perfect library — you compose three tools:

**1. docxtemplater v3.x — Template fill-in**
- Takes a `.docx` template with `{placeholder}` tags and a JSON data object, outputs a populated `.docx`.
- Use this to generate initial MSA/SOW drafts from Salesforce data: `{customer_name}`, `{contract_value}`, `{start_date}`, etc.
- Requires converting existing Google Doc templates to `.docx` with placeholders. One-time migration effort.
- License: free for basic use; `PizZip` is the required companion for parsing zip-based docx format.

**2. mammoth.js v1.7.x — Word doc ingestion**
- Converts `.docx` to clean HTML or plain text.
- Handles tracked changes via its revision extraction — inserts and deletes from customer redlines are accessible as structured data.
- Use this when customer returns a redlined Word doc: extract the changes, pass structured text to Claude for risk analysis.
- Note: mammoth does not preserve all complex formatting. That's fine — you need text content for AI analysis, not a pixel-perfect render.

**3. diff-match-patch — Text diff engine**
- Google's diff library. Used to compute deltas between contract versions at the text level.
- Feed it two versions of extracted contract text to generate a diff for display in the UI or for Claude context.
- Works in both Node and browser.

**Workflow for customer redline intake:**
```
Customer .docx (tracked changes)
  → mammoth extracts accepted text + change annotations
  → diff-match-patch generates delta vs. last internal version
  → structured diff sent to Claude for risk scoring + summary
  → results stored in ai_analyses table
  → diff displayed in UI via react-diff-viewer-continued
```

---

### AI Integration: Anthropic Claude API

**SDK:** `@anthropic-ai/sdk` v0.24.x (official Node SDK).

**Model selection:**
- `claude-opus-4-5` (or latest Opus) — for full contract drafting and comprehensive redline risk analysis. Higher cost, higher quality. Use when generating MSA/SOW drafts or doing full redline review.
- `claude-haiku-3-5` — for quick classification, intent parsing from Slack messages, extracting structured data from short inputs. 10x cheaper, fast enough for interactive use.

**Key use patterns:**

1. **Contract drafting:** Provide the template structure + Salesforce deal data as context. Use system prompt to establish the legal drafting role and Terakeet's playbook. Return structured JSON with sections so the app can assemble the document, not just freeform text.

2. **Redline risk scoring:** Pass the diff (old language vs. new proposed language) clause by clause. Use tool use / structured output to return: `{ clause, risk_level: "high|medium|low", explanation, recommended_language }` for each changed section.

3. **Executive summary:** Separate prompt asking Claude to summarize the key business impact of changes in plain English for the EP/CSM who initiated the contract.

4. **Slack intent parsing:** Short Haiku call to parse natural language requests ("new MSA for Acme, 6 months, $50k/month, SEO focus") into structured `{ contract_type, account_name, value, duration, focus_area }`.

**Cost estimate at current volume:**
- 15-40 contracts/month at ~20K tokens per full draft/review = 800K tokens/month max Opus usage.
- At $15/MTok (Opus 3.5 input), that's roughly $12-25/month in AI costs at peak volume. Negligible.

**Streaming:** Use streaming responses for the draft generation endpoint so the UI can show progress rather than a blank spinner for 10-15 seconds.

---

### Salesforce Integration: jsforce v2.x

**Why jsforce:**
- The standard Node.js Salesforce client. Supports OAuth2 flows, SOQL queries, and all standard/custom object CRUD.
- v2 is the actively maintained branch with ES module support.

**Key operations needed:**
- Query Opportunity by ID or name to pull deal data for contract drafting
- Read Account fields (legal entity name, billing address)
- Read custom pricing fields or related Pricing Tool records
- Update Opportunity stage when contract is executed (optional but useful)

**Auth approach:** Use a connected app with OAuth2 JWT Bearer flow for server-to-server. No user login required — the CLM system authenticates as a service user. Store credentials as Replit Secrets.

**SOQL pattern for contract initiation:**
```sql
SELECT Id, Name, Account.Name, Account.BillingAddress,
       Amount, CloseDate, StageName, Focus_Area__c
FROM Opportunity
WHERE Id = :opportunityId
```

---

### Slack Integration: Bolt for JavaScript v3.x

**Why Bolt and why Socket Mode:**
- Bolt is the official Slack SDK for Node. Socket Mode is the critical choice for Replit — it uses a persistent WebSocket connection instead of requiring Replit to expose a public HTTP endpoint for event subscriptions.
- On Replit, your app URL can be unstable (sleeps, restarts). Socket Mode handles this cleanly — the bot connects out to Slack, not the other way.

**Bot capabilities needed:**
- Listen to a specific `#contracts` channel for contract request messages
- Parse natural language via Claude Haiku, confirm intent back to the requester
- Post status updates as contracts move through workflow stages (Draft ready / Needs review / Executed)
- Interactive messages with approve/reject buttons for Legal approvals (Slack as lightweight approval UI, bypassing the web app for quick decisions)

**Socket Mode setup:**
```javascript
const app = new App({
  token: process.env.SLACK_BOT_TOKEN,
  appToken: process.env.SLACK_APP_TOKEN,
  socketMode: true,
});
```

---

### DocuSign Integration: docusign-esign Node SDK v5.x

**Key flow:**
1. Contract is approved internally → generate final `.docx` → convert to PDF for signing
2. Create DocuSign envelope with the PDF + signer info from Salesforce
3. Send envelope — DocuSign emails customer a signing link
4. Webhook callback when signed → download signed PDF → push to Contracts HQ + update contract status

**Auth:** Use JWT Grant (server-to-server), same pattern as Salesforce. No user-facing OAuth dance needed.

**docx to PDF:** Use LibreOffice in headless mode (available on Replit) or the `libreoffice-convert` npm package for the conversion step. This is the most reliable free option. Alternative: use DocuSign's built-in PDF conversion by uploading the `.docx` directly — DocuSign handles the conversion on their end. Prefer this to avoid LibreOffice dependency complexity on Replit.

---

### Authentication: Clerk

**Why Clerk over Auth0, NextAuth, or rolling your own:**
- Internal-only app, ~10-20 users max. Clerk's free tier handles this easily.
- Replit deployment works out of the box — Clerk is environment-agnostic.
- Social login (Google SSO with @terakeet.com domain restriction) is 2 lines of config.
- Clerk's middleware pattern is clean in Express: single `clerkMiddleware()` call protects all routes.
- Auth0 has a heavier SDK and requires more configuration for the same outcome. NextAuth is Next.js-specific.

**Implementation:** Restrict sign-up to `@terakeet.com` email domain in Clerk dashboard. Roles: `legal` (full access, approver), `sales` (initiate contracts, read-only after submission), `admin`.

---

### File Storage: Cloudflare R2

**Why R2 over S3, Supabase Storage, or Replit's built-in storage:**
- Zero egress fees. Contract documents will be downloaded repeatedly during review cycles. S3 charges per GB of egress; R2 does not.
- S3-compatible API means standard `@aws-sdk/client-s3` works with just a different endpoint URL.
- Generous free tier: 10GB storage, 1M Class A operations/month. At 15-40 contracts with 3-5 versions each, you're storing maybe 500MB/month. Free for a long time.
- Replit's built-in storage is not suitable for production file storage — it's ephemeral and not versioned.

**File naming convention:** `/{contract_id}/v{version_number}/{filename}.docx` — simple, queryable, supports version history.

**Signed URLs:** Generate time-limited signed URLs for document downloads rather than making files public. `getSignedUrl` from `@aws-sdk/s3-request-presigner`.

---

### Task Queue: BullMQ + Upstash Redis

**Why a queue:**
- AI drafting (Opus-level) takes 10-30 seconds. You don't want an HTTP request hanging for that long.
- Redline analysis on a long contract could take longer. Queue it, notify via Slack/email when done.
- DocuSign webhook processing, Slack event processing — all benefit from async handling.

**Why BullMQ over alternatives:**
- BullMQ v5 is the mature Node queue library. Built on Redis. Handles retries, concurrency limits, job priorities.
- Upstash Redis has a free tier (10K commands/day) and a serverless/HTTP mode that works well with Replit's architecture.
- Simpler alternatives like `p-queue` are in-memory only — won't survive Replit restarts.

**Queue types:**
- `ai-draft-queue` — contract generation jobs
- `ai-analysis-queue` — redline risk scoring jobs
- `notification-queue` — Slack messages, email sends

---

### Email Notifications: Resend

**Why Resend:**
- Resend's Node SDK is 3 lines to send a transactional email with a React email template.
- Free tier (3,000 emails/month) is more than enough.
- Use for: approval request emails to Legal, execution confirmation to EP/CSM, contract summary delivery.
- Alternative (SendGrid) is heavier to configure and has a worse developer experience.

---

## What NOT to Use

| Avoid | Why |
|---|---|
| **Next.js** | Overkill for an internal tool; Replit deployment is more complex; SSR adds friction for a primarily API-driven app |
| **Prisma ORM** | Native binary engine causes Replit deployment failures; large package size; prefer Drizzle |
| **Supabase** | Bundles auth, realtime, storage you don't need; heavier than Neon for pure Postgres; free tier limits are lower |
| **Python/FastAPI** | Slower Replit cold start; integration libraries (jsforce, Bolt) are Node-first; no advantage here |
| **pdf-lib or pdfkit for redlines** | Customer input is Word docs — work in .docx space until DocuSign signing, then let DocuSign handle PDF |
| **LangChain** | Adds abstraction overhead with no benefit for direct Claude API calls; creates a lock-in dependency; Claude SDK is sufficient |
| **Socket.io for real-time** | WebSocket complexity isn't worth it; Slack handles async notifications; polling or SSE is enough for status updates |
| **MongoDB** | Workflow state (approvals, versions, status transitions) needs relational integrity; JSONB in Postgres gives you document flexibility where needed |
| **Vercel / Railway hosting** | You're building on Replit specifically to colocate with Contracts HQ — don't split the infrastructure |
| **AWS S3 (directly)** | Egress costs will accumulate; R2 is API-compatible with zero egress fees |
| **Auth0** | More configuration overhead than Clerk for an internal-only, low-user-count app |
| **Puppeteer/headless Chrome for PDF** | Heavy dependency, memory-intensive on Replit; upload .docx directly to DocuSign instead |

---

## Confidence Levels

| Component | Confidence | Notes |
|---|---|---|
| Node.js + Express | High | Replit-native, proven, no surprises |
| React + Vite + shadcn/ui | High | Standard 2025 internal tool stack |
| Neon (PostgreSQL) | High | Replit's own recommended Postgres integration |
| Drizzle ORM | High | Best-fit for Neon + TypeScript; no binary overhead |
| docxtemplater | High | Purpose-built for exactly this use case |
| mammoth.js | High | Best option for .docx to text in Node; tracked change support is real |
| diff-match-patch | High | Google's library; stable for years |
| @anthropic-ai/sdk | High | Official SDK, well-maintained |
| jsforce v2 | High | Standard for Node/Salesforce; v2 is stable |
| @slack/bolt + Socket Mode | High | Socket Mode is the right call for Replit specifically |
| Cloudflare R2 | High | S3-compatible, zero egress, generous free tier |
| Clerk | High | Internal-only, low complexity, Replit-compatible |
| BullMQ + Upstash Redis | Medium | Upstash's Replit compatibility is good but adds a paid dependency at scale; validate free tier fits |
| docusign-esign Node SDK | Medium | SDK is mature but DocuSign's API is complex; budget time for envelope/webhook setup |
| Resend | High | Simple, reliable, generous free tier |
| react-diff-viewer-continued | Medium | Active fork but smaller community; acceptable for internal use |

---

## Stack Summary (One-Line Decision)

**Node 20 + Express + React/Vite/shadcn + Neon/Drizzle + docxtemplater/mammoth/diff-match-patch + Claude SDK + jsforce + Bolt/Socket Mode + R2 + Clerk + BullMQ/Upstash**

This is a cohesive 2025 stack with minimal operational overhead, strong Replit compatibility, and no exotic dependencies. Every component has a clear job and a clear reason it beats the alternatives for this specific context.
