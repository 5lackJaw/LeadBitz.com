INTERACTION_CONTRACTS.md
---
# Interaction Contracts

## 1) Workspace initialization
**Inputs**
- Authenticated identity: `user_email`, `auth_provider_user_id`

**Outputs**
- `workspace_id`
- `user_id` linked to `workspace_id`

**Validation**
- Identity must be verified by auth provider.
- Idempotent: if user already has workspace, reuse.

**State transitions**
- None (creates initial records).

**Failure modes**
- DB write failure
- Duplicate workspace creation due to race

**Security rules**
- Prevent cross-tenant linking
- Never accept client-supplied `workspace_id` for initialization

---

## 2) Inbox connection (OAuth complete)
**Inputs**
- `provider`: `gmail | m365`
- OAuth callback params: `code`, `state`
- Optional: `redirect_uri`

**Outputs**
- `inbox_connection_id`
- `email_address`
- Connection status: `connected` (or `needs_reconnect` if immediate verification fails) [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Validation**
- Validate `state` (CSRF)
- Token exchange success
- Required scopes present (provider-specific)

**State transitions**
- `InboxConnection`: (none) → `connected`
- Optionally: `connected` ↔ `needs_reconnect` [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Failure modes**
- User denied consent
- Token exchange fails
- Missing scopes
- Provider outage / rate limit

**Security rules**
- Store tokens securely; never log tokens
- Least-privilege scopes
- Workspace scoping for all connection records

---

## 3) Configure deliverability constraints
**Inputs**
- `inbox_connection_id`
- Constraints:
  - `daily_cap`
  - `hourly_cap`
  - `send_windows` (time ranges + timezone reference)
  - `ramp_schedule` (definition) [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Outputs**
- Updated constraints persisted

**Validation**
- Numeric ranges must be sane and non-negative
- Windows must be non-overlapping and valid
- Ramp schedule must be internally consistent

**State transitions**
- None (mutates settings only)

**Failure modes**
- Invalid ranges/windows
- DB update failure

**Security rules**
- Workspace scoping
- Server-side validation; do not trust client
- Audit mutation recorded

---

## 4) Landing page ingestion → ProductProfile
**Inputs**
- `campaign_id`
- `source_url`
- Optional user-provided product fields

**Outputs**
- `product_profile_id`
- Extracted structured fields
- Provenance: `source_url`, timestamps, extraction metadata [UNSPECIFIED — REQUIRES PRODUCT DECISION] (what metadata is stored)

**Validation**
- URL format valid
- URL fetch allowed (SSRF protections)
- Content size/time limits enforced

**State transitions**
- Create or update `ProductProfile`

**Failure modes**
- Fetch fails (timeout, DNS, 4xx/5xx)
- Unsupported content type
- Extraction/parsing error

**Security rules**
- SSRF protections (block internal/private IPs)
- Rate limiting per workspace
- Sanitize stored text
- Workspace scoping and audit event

---

## 5) ICP generation from ProductProfile
**Inputs**
- `campaign_id`
- `product_profile_id`
- Optional: `discovery_rules_text`, `messaging_rules_text`
- Optional: `prior_icp_id` (for iterative improvement) [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Outputs**
- New `icp_profile_id` (version incremented)
- `icp_data` (strict schema)
- `quality_score` and `missing_fields` produced by scoring step

**Validation**
- `product_profile_id` belongs to campaign/workspace
- AI output must validate against ICP schema

**State transitions**
- `ICPProfile`: append new version
- `Campaign`: may update “active_icp_id” pointer [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Failure modes**
- AI call fails/timeouts
- Invalid schema output
- Persistence failure

**Security rules**
- No secrets in prompts
- Store minimal model metadata
- Workspace scoping and audit event

---

## 6) ICP quality scoring + gating
**Inputs**
- `icp_profile_id`
- `icp_data`

**Outputs**
- `quality_score` (0–100)
- `missing_fields` list
- Gate classification:
  - `GOOD` (≥75)
  - `WARN` (50–74)
  - `INSUFFICIENT` (<50)

**Validation**
- Scoring operates only on present fields; no inferred fields allowed

**State transitions**
- `ICPProfile` updated with score + missing fields

**Failure modes**
- Scoring logic error
- Missing required base fields causes scoring to fail

**Security rules**
- Deterministic scoring rules; explainability derived from stored fields only

---

## 7) Archetype classification
**Inputs**
- `product_profile_id`
- `product_profile` fields

**Outputs**
- `archetype_key` or null
- `confidence`
- Evidence bullets derived from product fields

**Validation**
- Confidence threshold for treating as “recognized archetype” [UNSPECIFIED — REQUIRES PRODUCT DECISION]
- Evidence must be traceable to stored product fields

**State transitions**
- Store classification result tied to campaign/product profile

**Failure modes**
- AI/classifier error
- Ambiguous classification / low confidence

**Security rules**
- Do not infer sensitive personal attributes
- Store minimal evidence; workspace scoping

---

## 8) Apply ICP template (Scenario A path)
**Inputs**
- `campaign_id`
- `archetype_key`
- `template_id`
- `product_profile_id`
- Answers to template required questions (if any)

**Outputs**
- New `icp_profile_id` (source=template)

**Validation**
- Template exists for archetype
- Required questions answered or defaulted [UNSPECIFIED — REQUIRES PRODUCT DECISION]
- Output conforms to ICP schema

**State transitions**
- Append new ICP version; update campaign active ICP pointer [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Failure modes**
- Template missing
- Schema mismatch
- Missing required inputs
- Persistence failure

**Security rules**
- Workspace scoping; audit event
- No template edits without authorization (template may be global vs workspace-scoped) [UNSPECIFIED — REQUIRES PRODUCT DECISION]

---

## 9) ICP Specialist interview (Scenario A/B fallback)
**Inputs**
- `campaign_id`
- `base_icp_id` (website ICP)
- `missing_fields`
- User answers to wizard questions

**Outputs**
- New `icp_profile_id` (source=specialist)
- Updated score + missing fields

**Validation**
- Answers validated for type/range where possible
- Output must conform to ICP schema

**State transitions**
- Append new ICP version; optionally update campaign active ICP pointer [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Failure modes**
- User abandons flow
- AI output invalid schema
- Persistence failure

**Security rules**
- Minimize data collection; no unnecessary personal data
- Workspace scoping; audit event

---

## 10) Register/enable discovery sources
**Inputs**
- `source_type` (hn_hiring | wellfound | directory_pack | import_csv | import_salesnav | import_crm) [UNSPECIFIED — REQUIRES PRODUCT DECISION]
- `enabled` boolean
- `config` (per source)

**Outputs**
- `source_id` created/updated

**Validation**
- Config schema per source
- Only allowed source types enabled

**State transitions**
- DiscoverySource enabled/disabled

**Failure modes**
- Invalid config
- Persistence failure

**Security rules**
- Workspace scoping
- If storing secrets, store securely and never log [ASSUMPTION]
- Audit event for changes

---

## 11) Run discovery (SourceRun)
**Inputs**
- `campaign_id`
- `source_id`
- Parameters: filters/limits/date ranges
- Active `icp_profile_id`
- Optional `discovery_rules_text`

**Outputs**
- `source_run_id`
- `Candidate[]` created (normalized with provenance, signals)
- Run `status`: queued|running|completed|failed|partial

**Validation**
- Source enabled
- ICP exists
- Params within allowed bounds

**State transitions**
- `SourceRun.status`: queued → running → completed|failed|partial

**Failure modes**
- Source fetch error / rate limit
- Parse error due to source structure changes
- Partial results
- Persistence failures

**Security rules**
- Enforce compliance posture per source (no prohibited automation)
- Rate limiting and timeouts
- Workspace scoping; audit event

---

## 12) Candidate scoring + explanation
**Inputs**
- `candidate_id`
- `icp_profile_id`
- Candidate signals/provenance

**Outputs**
- `match_score`
- Explanation (3 bullets + breakdown)

**Validation**
- Explanation must reference stored signals only (no invented claims)
- Score derived from deterministic rules [ASSUMPTION]

**State transitions**
- Candidate updated with score + explanation

**Failure modes**
- Missing data for scoring
- Explanation generator produces non-grounded claims

**Security rules**
- Workspace scoping
- No use of external personal data beyond allowed inputs

---

## 13) Email verification
**Inputs**
- `email[]`
- Verification provider credentials/config

**Outputs**
- EmailVerification records
- Candidate/Lead `verification_status` updated

**Validation**
- Email format valid
- Provider response mapped to supported statuses

**State transitions**
- `verification_status`: unknown → verified|risky|invalid

**Failure modes**
- Provider outage / rate limit
- Ambiguous response
- Credit exhaustion

**Security rules**
- Do not log email lists with sensitive context
- Store minimal provider response
- Workspace scoping; audit where status changes sendability

---

## 14) Approve candidates → Leads (mandatory gate)
**Inputs**
- `candidate_id[]`
- Optional `campaign_allow_unverified_override` flag [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Outputs**
- Lead records created/updated
- Candidate.status: New → Approved (or Suppressed/Rejected)

**Validation**
- Candidate belongs to campaign/workspace
- Not already terminal
- Suppression check (email/domain)
- Verified-only policy enforced unless explicit override exists

**State transitions**
- Candidate.status: New → Approved|Rejected|Suppressed
- Lead.lead_status: Ready (on creation) [ASSUMPTION]

**Failure modes**
- Candidate already processed
- Candidate suppressed by policy
- No verified email and override not allowed
- Persistence failure

**Security rules**
- Workspace scoping; prevent IDOR
- Audit event for approvals and overrides

---

## 15) Manage suppressions (global)
**Inputs**
- `key`: email or domain
- `reason`: unsubscribed|hard_bounce|complaint|manual
- Optional metadata (timestamp, source)

**Outputs**
- Suppression record created
- Any affected Leads/Candidates become non-sendable

**Validation**
- Key format valid
- Idempotent upsert

**State transitions**
- Candidate.status: New/Approved → Suppressed [UNSPECIFIED — REQUIRES PRODUCT DECISION] (whether retroactive changes occur)
- Lead.lead_status: Ready/InSequence → Suppressed

**Failure modes**
- Invalid key
- Persistence error

**Security rules**
- Workspace scoping
- Enforce suppression at schedule time and send time

---

## 16) Create/modify sequence + templates
**Inputs**
- `campaign_id`
- Steps: delay specs, template references, ordering
- Templates: subject/body, variables

**Outputs**
- Sequence created/updated
- SequenceStep records persisted
- Templates persisted

**Validation**
- Steps ordered and valid delays
- Template required placeholders enforced [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**State transitions**
- Sequence.status: draft → active [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Failure modes**
- Invalid delays/order
- Missing templates
- Persistence failure

**Security rules**
- Workspace scoping
- Sanitize content; audit changes

---

## 17) Generate message drafts (AI-assisted)
**Inputs**
- `campaign_id`, `lead_id`
- ICP data
- Allowed personalization inputs (provided fields + company-level snippets)
- Messaging rules text

**Outputs**
- Draft message content (subject/body)
- Optional: suggested variables

**Validation**
- Must not fabricate facts about lead/company beyond stored inputs
- Must comply with messaging rules and required placeholders [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**State transitions**
- None (draft artifact only) [ASSUMPTION]

**Failure modes**
- AI failure/timeouts
- Draft violates constraints
- Low-quality output

**Security rules**
- No auto-send
- No use of disallowed personal OSINT
- Workspace scoping

---

## 18) Launch campaign (Draft → Active)
**Inputs**
- `campaign_id`
- Explicit launch command
- Acknowledgements for any policy overrides (e.g., unverified sending) [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Outputs**
- Campaign.status set to Active
- Initial SendJobs scheduled

**Validation**
- InboxConnection usable
- ICP exists (and user has accepted gating outcome)
- Sequence exists
- At least one Lead exists
- Verified-only enforced unless override

**State transitions**
- Campaign.status: Draft → Active

**Failure modes**
- Missing prerequisites
- Inbox disconnected
- Policy blocks (unverified leads)
- Persistence failure

**Security rules**
- Server-side enforcement of prerequisites
- Audit launch event
- Workspace scoping

---

## 19) Schedule send jobs
**Inputs**
- Campaign Active
- Eligible Leads
- Sequence steps
- Constraints (caps/windows/ramp)
- Current time

**Outputs**
- SendJobs created with `scheduled_at`

**Validation**
- Do not exceed caps
- Respect send windows and ramp schedule
- Idempotent scheduling per lead/step

**State transitions**
- SendJob.status: (new) → queued

**Failure modes**
- Duplicate scheduling
- Constraint calculation errors
- Persistence failure

**Security rules**
- Workspace scoping
- Idempotency keys to prevent duplicates

---

## 20) Send email (dispatch)
**Inputs**
- SendJob due
- Rendered content
- Provider tokens

**Outputs**
- Provider send result + message id
- SendJob.status updated
- Outbound message recorded

**Validation**
- Lead not suppressed
- Verification policy satisfied
- Campaign Active
- InboxConnection usable

**State transitions**
- SendJob: queued → sending → sent|failed
- Lead.lead_status may move Ready → InSequence [ASSUMPTION]

**Failure modes**
- Provider API failure/rate limit
- Token expired
- Content rejected
- Network errors

**Security rules**
- Secrets not logged
- Provider calls verified/validated
- Idempotency to prevent double-send

---

## 21) Reply ingestion + threading
**Inputs**
- Provider poll/webhook events
- Message identifiers
- InboxConnection reference

**Outputs**
- Inbound messages stored
- Conversation/thread updated
- Lead status updated (e.g., Replied)
- Future SendJobs canceled per policy [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Validation**
- Match inbound to lead via provider ids/thread keys
- Deduplicate inbound messages

**State transitions**
- Lead.lead_status: InSequence → Replied
- SendJob.status: queued → canceled (for remaining steps) [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Failure modes**
- Thread matching fails
- Duplicate events
- Provider sync failure

**Security rules**
- Workspace scoping
- Store minimal necessary message content/metadata [UNSPECIFIED — REQUIRES PRODUCT DECISION]

---

## 22) Auto-pause on hard bounce spike
**Inputs**
- Bounce events (hard bounces)
- Threshold config (count + window)
- Campaign reference

**Outputs**
- Campaign.status set to Paused
- Audit event created

**Validation**
- Bounce classification reliable [UNSPECIFIED — REQUIRES PRODUCT DECISION] (classification method)
- Threshold config valid

**State transitions**
- Campaign.status: Active → Paused

**Failure modes**
- False positives/negatives
- Missing bounce event capture
- Misconfigured thresholds

**Security rules**
- Conservative defaults
- Operator can resume after review
- Audit event

---

## 23) Assisted non-email outreach logging (no automation)
**Inputs**
- `lead_id` or `candidate_id`
- `channel` (e.g., linkedin|reddit|other)
- Draft text (optional)
- External target URL
- User confirmation “completed externally”

**Outputs**
- Logged activity record
- Lead status updated [UNSPECIFIED — REQUIRES PRODUCT DECISION] (exact state)

**Validation**
- Channel allowed
- Target URL format valid

**State transitions**
- Lead status may change to reflect contacted/replied/etc. [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Failure modes**
- Misreporting by user
- Inconsistent downstream analytics

**Security rules**
- No platform credentials stored
- No automated DM actions
- Workspace scoping; audit event

---

## 24) Export ICP/templates (export-only)
**Inputs**
- Entity IDs (ICP profiles/templates)
- Export format (JSON)

**Outputs**
- JSON artifact

**Validation**
- Entities belong to workspace
- Schema version included [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**State transitions**
- None

**Failure modes**
- Serialization error
- Large payload/timeouts

**Security rules**
- Access control
- Warn about sensitive playbooks [UNSPECIFIED — REQUIRES PRODUCT DECISION]

---

## 25) Audit event recording (internal)
**Inputs**
- Actor + action type
- Entity references
- Metadata

**Outputs**
- AuditEvent persisted

**Validation**
- Metadata size limits
- No secrets included

**State transitions**
- None

**Failure modes**
- Write failure
- Metadata too large

**Security rules**
- Workspace scoping
- Redact sensitive values
- Required vs best-effort audit writes [UNSPECIFIED — REQUIRES PRODUCT DECISION]
