# Pitfalls Research: CLM System

*Context: Replit-hosted CLM with AI drafting, Salesforce/Slack/DocuSign integrations, 15-40 contracts/month volume. AI is draft-only; all approvals require human sign-off. Customers send Word docs with tracked changes.*

---

## Critical Pitfalls

---

### 1. Document Version Control

**What goes wrong:**
The most common CLM failure mode is version confusion — someone sends a v3 for signature while v5 is under negotiation, or two reviewers mark up different base versions and the changes conflict. This gets compounded by the handoff between internal drafting, customer redlines, and re-drafts. Without strict version identity, it becomes impossible to answer "what changed between what we sent and what came back" — which is exactly what Legal needs during negotiation.

At 15-40 contracts/month this feels manageable, but the problem compounds: a single contract can generate 5-8 versions across its lifecycle. Without a clear version graph (not just sequential numbering), the system can't reconstruct who approved what, and post-signature audits become manual archaeology.

**Warning signs:**
- Users referring to contracts by date rather than version number ("the one from Tuesday")
- Multiple files in storage with similar names and no clear canonical version
- AI drafts being passed directly to customers without version stamps
- Approval recorded on a version that was later modified

**Prevention strategy:**
- Assign immutable version IDs at creation (not editable filenames). Format: `{ContractID}-v{major}.{minor}` where minor increments on any edit, major on any new send-to-customer.
- Lock a version the moment any approval is recorded against it — no silent edits after approval
- Store every version, not just the current one. Storage is cheap; litigation discovery is not.
- Surface the version hash/ID in every Slack notification so users can verify they're looking at the right document
- When a customer redline comes in, require the system to explicitly link it to the version it was based on before creating the new draft

**Build phase:** Phase 1 (data model). Version control is foundational — retrofitting it later requires migrating contract state and risks corrupting the approval chain.

**Severity: Critical**

---

### 2. Word Document Processing

**What goes wrong:**
Parsing `.docx` files with tracked changes is legitimately hard. The OOXML format stores tracked changes as revision markup interleaved with the document body — what looks like clean text in Word is XML with `<w:ins>` and `<w:del>` tags mixed in. Most parsing libraries (python-docx, mammoth) either ignore tracked changes entirely or expose raw XML that requires non-trivial processing to interpret.

Common failure modes:
- AI receives "accepted" version of a redlined doc (all customer changes already accepted) and misses what was actually changed
- Tracked changes from multiple rounds of negotiation stack up and become ambiguous — the parser can't tell which deletions are active proposals vs. already-rejected changes from round 1
- Comment annotations (legal notes from customer counsel) are stripped silently
- Table formatting breaks on round-trip: customer sends `.docx`, system parses, re-generates, and the output looks wrong
- Password-protected or macro-enabled `.docx` files cause silent parse failures

**Warning signs:**
- AI redline summaries that match the "clean" document rather than the negotiated version
- Missing clauses in AI output that were present in the customer redline
- Legal team manually re-reading the Word file because they don't trust the system's diff

**Prevention strategy:**
- Use `python-docx` with explicit tracked-changes extraction — do not rely on "accept all" before parsing. Extract `<w:ins>` (insertions) and `<w:del>` (deletions) as structured data, not just text.
- Validate on ingest: confirm tracked changes are present when expected. If a customer sends a "clean" doc when a redline was expected, flag it rather than proceeding silently.
- Store the original binary `.docx` always — never replace it with a parsed representation. Parse on read, not on write.
- For the AI diff summary, produce a structured change list (section → original text → proposed text → classification) rather than asking the AI to summarize free-form from the raw doc.
- Test with real customer redline samples before any demo. Edge cases: comments-only docs, track changes hidden in Word's UI, docs from older Word versions, docs edited on Mac vs. Windows.

**Build phase:** Phase 1-2. Must be validated before the AI drafting loop is complete — the AI's input quality depends entirely on this.

**Severity: Critical**

---

### 3. AI Drafting Quality

**What goes wrong:**
Legal document AI failures are different from general AI failures because the cost of an error is high and not immediately visible. The AI will produce fluent, confident output that looks correct but contains:

- **Placeholder leakage:** AI fills in plausible-sounding but wrong values when Salesforce data is missing (e.g., inserts "$X,XXX" or invents a start date)
- **Template drift:** AI paraphrases standard language rather than using exact approved clause text, introducing unreviewed language into binding documents
- **Cross-reference errors:** Section numbers, exhibit references, and defined term usage break silently when AI inserts or reorders content
- **Data field mismatches:** Salesforce field mapping is wrong (e.g., contract value pulled from `Amount` instead of `Monthly_Value__c`), and the AI inserts the wrong number confidently
- **Hallucinated terms:** AI invents favorable terms (payment schedules, liability caps, IP ownership) that weren't in the template and weren't requested — especially when given vague natural language input
- **Inconsistent defined terms:** "Services" used in one section, "Deliverables" in another, because the AI reworded clauses slightly

**Warning signs:**
- Draft output that "sounds right" but uses different clause wording than the master template
- Any dollar amount or date in the draft that doesn't trace directly to a Salesforce field
- Legal team editing every AI draft heavily rather than just reviewing
- Drafts that pass Legal review once but fail on the second contract because context was slightly different

**Prevention strategy:**
- Use templated slots, not free-form generation. The AI should fill defined placeholders (`{{CUSTOMER_NAME}}`, `{{CONTRACT_START_DATE}}`, `{{MONTHLY_VALUE}}`), not rewrite clause text. Reserve AI generation for variable/negotiated sections only.
- Validate every inserted value against its Salesforce source field before the draft is shown to any human. If a field is null, block draft generation with an explicit error — never let AI guess.
- Produce a data insertion manifest with every draft: a table showing field → source → value inserted. Legal can verify at a glance without reading the whole document.
- Diff every AI draft against the canonical template before presenting it. Flag any clause that changed beyond variable substitution.
- Set system prompt constraints: AI is given the template text verbatim and instructed to fill slots only. Any additions must be in a separate "suggested additions" section, marked as AI-proposed, not inserted inline.

**Build phase:** Phase 1-2. Get the template slot system right before any AI-generated text goes near Legal review.

**Severity: Critical**

---

### 4. Workflow State Management

**What goes wrong:**
Contract workflows have multiple actors (EP/CSM, Legal, customer), asynchronous timing, and real-world interruptions (someone's out sick, customer goes dark for two weeks). State machines that look clean in design fail in production because:

- **Ghost approvals:** A contract is approved, then the underlying document is modified, but the approval state isn't invalidated — system shows "approved" on a document nobody reviewed
- **Stuck contracts:** A contract enters a state with no valid exit (e.g., "awaiting customer response" with no timeout, no escalation path, no way to cancel)
- **Race conditions:** Two people approve the same contract simultaneously via Slack; system records one but processes the second as a re-trigger, causing duplicate DocuSign sends
- **State loss on redeploy:** Replit deployments or app restarts can orphan in-memory state if workflow state isn't fully persisted to the database
- **Missing cancel/recall path:** Once a contract is sent to DocuSign, there's no workflow-supported way to void and re-draft — so edge cases (wrong version sent, deal terms changed) become manual panics
- **No audit trail for state transitions:** System can't answer "who moved this to Legal Review and when" because transitions weren't logged

**Warning signs:**
- Contracts with approval status that doesn't match the current document version
- Slack reminders that fire for contracts already signed
- Users asking "what state is this contract in" because the UI isn't clear
- Legal receiving the same contract for review twice

**Prevention strategy:**
- Persist every state transition to the database with timestamp, actor, and from/to state. Never rely on in-memory state.
- Any approval action must reference the specific document version it approves. Modifying the document after approval must automatically reset approval status and require re-approval.
- Implement timeouts with escalation paths at every "waiting" state. "Awaiting customer redline" should escalate to the EP after 14 days — configurable, but required.
- Implement a void/recall action from every post-send state. This must include DocuSign void API call and version increment.
- Use idempotency keys on all approval webhook/Slack event handlers to prevent duplicate processing.
- Model the state machine explicitly in code (not implicit in conditional logic) so every valid transition is enumerable and testable.

**Build phase:** Phase 1 (data model + state machine design). Must be explicit before any UI is built against it.

**Severity: Critical**

---

### 5. Integration Reliability

**What goes wrong:**

**Salesforce:**
- API rate limits: Salesforce REST API is 100k calls/day on most orgs, but a poorly written integration (polling instead of event-driven, N+1 queries per contract) can hit limits fast — especially if Snowflake reporting queries are also running against the org
- Field API name drift: Salesforce admins rename or delete custom fields without notifying downstream systems. `Monthly_Value__c` becomes `MRR__c` and the CLM silently pulls null
- OAuth token expiry mid-workflow: token expires between when a draft is started and when it's saved; draft is lost, user sees a generic error
- Pricing Tool connectivity: if Pricing Tool is a separate Salesforce object or connected app, its schema may diverge from the main Opportunity data

**Slack:**
- Event deduplication: Slack delivers events at-least-once. A Slack message triggering a contract draft can fire 2-3 times if the handler doesn't acknowledge fast enough (3-second timeout) or the app is restarting. Result: duplicate contracts created.
- Slash command vs. message parsing: parsing natural language contract requests from free-form Slack messages is fragile. "Hey can we get an MSA for Acme, starting Q2, 8500/month" will work until someone writes "acme needs an msa asap" and the parser breaks silently
- App unfurl and retry behavior: Slack will retry failed event deliveries. If the Replit app is cold-starting, the retry window (3-30 min) may create a backlog that fires all at once on startup

**DocuSign:**
- Webhook reliability: DocuSign sends envelope status webhooks but doesn't guarantee delivery. If Replit is down when a signing event fires, the CLM never learns the contract was signed. Requires a polling fallback or retry queue.
- Envelope void race: voiding an envelope that was already completed by the time the void request arrives returns an error, but a naive handler treats it as a failed void and blocks the workflow
- Template vs. generated document: DocuSign templates (pre-configured signing tabs) and dynamically uploaded documents behave differently. Signing tab placement on dynamic documents requires coordinate-based or anchor-tag positioning, which breaks if the document reflows

**Warning signs:**
- Integration errors surfacing as user-facing "something went wrong" messages with no actionable detail
- Contracts stuck in "sending to DocuSign" indefinitely
- Duplicate contracts appearing in the system after a Replit restart
- Salesforce field pulling as null after it was working correctly

**Prevention strategy:**
- Salesforce: use field labels + API names in a config file, not hardcoded strings. Add a startup health check that validates all expected fields exist. Use exponential backoff with jitter on API calls.
- Slack: acknowledge every event within 1 second (HTTP 200), then process asynchronously. Implement idempotency using Slack's `event_id`. Use structured intake (a form/modal triggered by a slash command) rather than free-form message parsing for v1.
- DocuSign: implement a reconciliation job that runs every 30 minutes to poll envelope status for any contract in a "sent" state older than 5 minutes. Store webhook events in a queue, process idempotently.
- All integrations: log every outbound API call and inbound webhook with full payload. Instrument integration health separately from app health — a Salesforce auth failure should not crash the whole app.

**Build phase:** Phase 2-3. Design integration interfaces in Phase 2, harden reliability in Phase 3 before any production use.

**Severity: High**

---

### 6. Replit Platform Constraints

**What goes wrong:**
- **Ephemeral filesystem:** Replit's filesystem is not persistent by default across deployments in all configurations. Any contract file stored on disk (uploaded `.docx`, generated draft) can be lost on redeploy. This is catastrophic for a legal document system.
- **Cold starts:** Replit apps go to sleep after inactivity. A cold start takes 5-15 seconds. Slack events and DocuSign webhooks that arrive during a cold start will either time out or be lost before the app can handle them.
- **Compute limits:** AI drafting calls (especially for long contracts with redline analysis) can run 15-30 seconds. Replit's compute tier limits may cause timeouts on long-running requests, especially if multiple contracts are being processed simultaneously during month-end volume spikes.
- **Environment variable management:** Secrets (Salesforce OAuth, DocuSign API key, Slack signing secret) live in Replit's secrets manager. Rotating a key mid-workflow without coordinated app restart causes silent auth failures.
- **Colocation with Contracts HQ:** Building alongside an existing app creates blast radius risk — a bad deploy of the CLM can take down Contracts HQ, the existing production app Legal actually uses.

**Warning signs:**
- Uploaded customer redline files disappearing between sessions
- Slack event handler responding too slowly (Slack reports "app not responding")
- Timeouts on AI drafting calls at month-end when volume is 30-40 contracts
- Legal losing access to Contracts HQ after a CLM deploy

**Prevention strategy:**
- Never store contract files on the local filesystem. Use an external object store (S3, Supabase Storage, or similar) for all document storage. Every uploaded file goes directly to external storage; local disk is only for temp processing within a single request.
- Use a background job queue (not in-process async) for all long-running operations: AI drafting, redline analysis, DocuSign sends. Return a job ID immediately, notify via Slack when complete.
- Keep CLM as a separate Replit app from Contracts HQ — shared database if needed, but separate deployments. Never couple deployment lifecycles.
- Implement a keep-alive ping endpoint and use an uptime monitoring service to prevent cold starts during business hours (7:30 AM - 4:30 PM window).
- Document which Replit secrets map to which integration, and test secret rotation procedure before go-live.

**Build phase:** Phase 1. Storage and deployment architecture must be decided before any file handling code is written.

**Severity: High**

---

### 7. Security and Compliance

**What goes wrong:**
- **Overly permissive access:** Without row-level access control, any user who can access the CLM can read any contract — including deals for customers they don't own, M&A-related agreements, or executive compensation contracts that happen to flow through Legal
- **AI model data exposure:** Sending full contract text to an external AI API (OpenAI, Anthropic, etc.) without reviewing the data processing agreement creates potential compliance exposure. Contract text may contain PII, pricing, or trade secrets.
- **Audit trail gaps:** Legal and finance audits need to answer "who saw this contract, who approved it, when." A system without immutable audit logs creates defensibility problems during disputes or acquisitions.
- **Slack channel sprawl:** If contract notifications go to a shared Slack channel, sensitive deal terms (customer names, deal sizes, special pricing) become visible to everyone with channel access — often broader than intended
- **No data retention policy:** Contract data accumulates indefinitely. Without a retention policy, there's no clear answer to "what do we delete and when" — which becomes a problem during legal holds and GDPR/CCPA requests

**Warning signs:**
- EPs able to pull up contracts for deals they don't own
- Contract text being sent to AI API without any scrubbing or data classification
- No record of who approved a contract in the event of a post-signature dispute
- Sensitive deal terms visible in a Slack channel where sales ops and BDRs are present

**Prevention strategy:**
- Implement user-role access control from day one: EP/CSM can only see their own contracts; Legal can see all; Admin can configure. Use middleware that filters all contract queries by owner before returning results.
- Classify what data goes to AI APIs. At minimum, do not send customer PII or deal-specific financials in the system prompt. Use placeholders in the AI call and substitute real data after response is received where possible. Review Anthropic/OpenAI DPA compliance status.
- Every state transition, document view, download, and approval action must write an immutable audit log row: `{user_id, action, contract_id, version_id, timestamp}`. This is non-negotiable.
- Use direct messages or private Slack channels (or per-contract Slack threads with explicit invitees) rather than broadcasting contract details to shared channels.
- Define data retention policy before launch: active contracts retained indefinitely; terminated/expired contracts archived after X years per your legal team's guidance.

**Build phase:** Phase 1 (access control schema), Phase 2 (audit logging implementation). Do not defer these to "polish" — retrofitting access control after data is in the system is error-prone.

**Severity: High**

---

### 8. User Adoption

**What goes wrong:**
Internal legal tools die from one of three causes: the tool is slower than the old process, it doesn't match how people actually work, or it breaks just often enough that people stop trusting it and go back to Google Docs.

Specific risks for this system:
- **Slack intake parsing failure:** If the AI misinterprets a natural language request even once ("it thought Acme was a new account but it's a renewal"), users will stop using Slack intake and call Legal directly instead
- **Legal team friction:** If Legal finds the AI draft requires more editing than starting from scratch, they'll ignore the AI output entirely. The tool is only valuable if Legal's first review is faster, not slower.
- **EP/CSM learning curve:** EPs are used to "post in Slack, someone handles it." If the new flow requires them to log into a web app, fill out a form, upload files, and track status themselves, adoption will stall.
- **Trust in AI summaries:** If the redline risk scoring is wrong or over-cautious once, Legal will stop reading AI summaries and just read the full document — eliminating the tool's value
- **Notification fatigue:** Too many Slack updates ("Contract created," "Draft generated," "Sent for review," "Reminder: awaiting review") will cause users to start ignoring all CLM notifications, including critical ones

**Warning signs:**
- EPs continuing to tag Legal directly in Slack rather than using the intake flow
- Legal opening the original Word file instead of the system's diff view
- Low login rate from the EP/CSM user group after the first two weeks
- Users asking "is the system broken?" more than once per week

**Prevention strategy:**
- For Slack intake: use a structured modal form (slash command → Slack modal with dropdowns for contract type, Salesforce opportunity link, key terms) rather than free-form natural language parsing. More reliable, less clever, actually used.
- For Legal: measure time-to-first-edit on AI drafts. If Legal is editing more than 20% of the draft text, the AI output isn't good enough — fix the template/prompt before expanding use.
- Keep the EP/CSM experience Slack-native: they submit, get a Slack confirmation, get a Slack notification when they need to act. They should rarely need to open the web app unless they're uploading a customer redline.
- Limit Slack notifications to state transitions that require action from the recipient. "FYI" notifications should be off by default and opt-in.
- Run a 2-week pilot with one EP + Legal before full rollout. Collect friction points before they're socialized as "the system is broken."

**Build phase:** Phase 2 (intake UX design), Phase 3 (pilot). Adoption design decisions locked in Phase 2, not as afterthoughts in Phase 4.

**Severity: High**

---

## Summary Matrix

| Pitfall | Severity | Must Address By Phase |
|---|---|---|
| Document Version Control | Critical | Phase 1 |
| Word Document Processing | Critical | Phase 1-2 |
| AI Drafting Quality | Critical | Phase 1-2 |
| Workflow State Management | Critical | Phase 1 |
| Integration Reliability | High | Phase 2-3 |
| Replit Platform Constraints | High | Phase 1 |
| Security and Compliance | High | Phase 1-2 |
| User Adoption | High | Phase 2-3 |

---

*Last updated: 2026-03-24*
