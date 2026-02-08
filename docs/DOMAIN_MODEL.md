DOMAIN_MODEL.md
---
## Entities

### Workspace
- Container for all data and configuration for an account.
- MVP: single workspace per user.

Key fields (conceptual):
- id
- name
- created_at

### User
- Authenticated operator.
- Belongs to exactly one Workspace in MVP.

Key fields:
- id
- workspace_id
- email
- created_at

### InboxConnection
- Connected email inbox used for sending and reply sync (Gmail/M365).
- Stores deliverability-related sending constraints.

Key fields:
- id
- workspace_id
- provider (gmail | m365)
- email_address
- status (connected | needs_reconnect) [UNSPECIFIED — REQUIRES PRODUCT DECISION]
- constraints (caps/windows/ramp)
- created_at, updated_at

### Campaign
- Outbound initiative bound to one InboxConnection and one active ICP version.
- Owns discovery runs, candidates, leads, sequences, and messaging/discovery rules.

Key fields:
- id
- workspace_id
- name
- status (see State machines)
- inbox_connection_id
- active_icp_id [UNSPECIFIED — REQUIRES PRODUCT DECISION] (whether “active” pointer exists)
- created_at, updated_at

### ProductProfile
- Structured representation of product facts from website + user edits/answers.
- Input to ICP generation.

Key fields:
- id
- workspace_id
- campaign_id
- source_url
- extracted_fields (structured)
- user_fields (structured)
- created_at, updated_at

### ICPProfile (versioned)
- Versioned ICP outputs tied to a Campaign.
- Includes score + missing fields checklist.

Key fields:
- id
- workspace_id
- campaign_id
- version
- icp_data (structured)
- quality_score (0–100)
- missing_fields (list)
- source (website | template | specialist) [UNSPECIFIED — REQUIRES PRODUCT DECISION] (exact enum)
- created_at

### ICPTemplate (Archetype Template)
- Template keyed by archetype (e.g., devtools, cybersecurity).
- Contains required questions and default ICP skeleton.

Key fields:
- id
- archetype_key
- template_data (structured)
- required_questions (structured)
- created_at, updated_at

### SourceAdapter / DiscoverySource
- “Source” type capable of producing Company candidates and possibly Contact candidates.
- MVP sources include HN Who’s Hiring, Wellfound, one directory pack, and imports.

Key fields:
- id
- workspace_id
- source_type (hn_hiring | wellfound | directory_pack | import_csv | import_salesnav | import_crm) [UNSPECIFIED — REQUIRES PRODUCT DECISION]
- enabled
- config
- created_at, updated_at

### SourceRun
- An execution of discovery using an ICP + a Source.
- Produces candidates with provenance/confidence.

Key fields:
- id
- workspace_id
- campaign_id
- source_id
- params (filters/limits)
- status (queued | running | completed | failed | partial)
- started_at, finished_at

### Candidate (reviewable)
- Unified review entity representing a potential target prior to approval.
- May be company-only initially, or include a person/contact depending on source.

Key fields:
- id
- workspace_id
- campaign_id
- source_run_id
- candidate_type (company | contact) [UNSPECIFIED — REQUIRES PRODUCT DECISION]
- company (domain, name, signals, provenance)
- person (name, title, linkedin_url?, provenance)
- email (optional)
- match_score
- match_explanation (bullets + breakdown)
- verification_status (verified | risky | invalid | unknown)
- status (see State machines)
- created_at

### Lead (approved for outreach)
- Approved contact record eligible for sequencing.
- Can be associated to a company.

Key fields:
- id
- workspace_id
- campaign_id
- company_ref
- person_ref
- email
- verification_status
- lead_status (see State machines)
- created_at, updated_at

### Suppression
- Do-not-contact entry; global in workspace scope.

Key fields:
- id
- workspace_id
- key (email or domain)
- reason (unsubscribed | hard_bounce | complaint | manual)
- created_at

### EmailVerification
- Result of email verification for an email address.

Key fields:
- id
- workspace_id
- email
- provider
- status (verified | risky | invalid | unknown)
- checked_at

### Sequence
- Email cadence tied to a Campaign.

Key fields:
- id
- workspace_id
- campaign_id
- status (draft | active) [UNSPECIFIED — REQUIRES PRODUCT DECISION]
- created_at, updated_at

### SequenceStep
- One step in a Sequence.

Key fields:
- id
- sequence_id
- step_index
- delay_spec
- template_id

### MessageTemplate
- Subject/body template with variables and rule-driven constraints.

Key fields:
- id
- workspace_id
- campaign_id
- type (email)
- subject
- body
- created_at, updated_at

### MessagingRules (free-text)
- Campaign-level rules for tone/structure/do-don’t.

Key fields:
- id
- campaign_id
- rules_text

### DiscoveryRules (free-text)
- Campaign-level rules for exclusions/must-haves/negative prompts.

Key fields:
- id
- campaign_id
- rules_text

### SendJob
- A queued unit of work to send one message to one Lead.

Key fields:
- id
- workspace_id
- campaign_id
- lead_id
- sequence_step_id
- scheduled_at
- status (queued | sending | sent | failed | canceled) [UNSPECIFIED — REQUIRES PRODUCT DECISION]
- provider_message_id
- created_at, updated_at

### Conversation / Message (Replies)
- Thread linking inbound/outbound messages to a Lead.

Key fields (conceptual):
- conversation_id, lead_id, campaign_id
- messages (direction, timestamp, body, provider ids)
- reply_state (needs_triage | replied | closed) [UNSPECIFIED — REQUIRES PRODUCT DECISION]

### AuditEvent
- Internal traceability record (UI later).

Key fields:
- id
- workspace_id
- actor_user_id
- action_type
- entity_type/entity_id
- metadata
- created_at

---

## Relationships

- Workspace 1—N Users
- Workspace 1—N InboxConnections
- Workspace 1—N Campaigns
- Campaign 1—N ProductProfiles
- Campaign 1—N ICPProfiles (versioned)
- ICPTemplate 1—N ICPProfiles (via “source=template” reference) [UNSPECIFIED — REQUIRES PRODUCT DECISION]
- Workspace 1—N DiscoverySources
- Campaign 1—N SourceRuns
- SourceRun 1—N Candidates
- Campaign 1—N Candidates
- Campaign 1—N Leads
- Workspace 1—N Suppressions
- Workspace 1—N EmailVerifications
- Campaign 1—1 Sequence [UNSPECIFIED — REQUIRES PRODUCT DECISION] (whether multiple sequences are allowed)
- Sequence 1—N SequenceSteps
- Campaign 1—N MessageTemplates
- Campaign 1—N SendJobs
- Lead 1—N SendJobs
- Lead 1—1 Conversation [UNSPECIFIED — REQUIRES PRODUCT DECISION] (thread model)

---

## State machines

### Campaign.status
States:
- Draft
- Active
- Paused
- Completed

Transitions:
- Draft → Active (requires: inbox connected, ICP exists, sequence exists, at least one Lead approved) [UNSPECIFIED — REQUIRES PRODUCT DECISION] (exact launch blockers)
- Active → Paused (operator action; or system auto-pause on risk signals)
- Paused → Active (operator action)
- Active → Completed (operator action or no more scheduled jobs/leads)
- Paused → Completed (operator action)

Notes:
- “Needs Attention” is not a state; it is a derived warning indicator. (Decision)

### ICPProfile quality gating (not a state, but a decision policy)
Given quality_score:
- ≥ 75: proceed
- 50–74: warn + allow Improve + allow Continue anyway
- < 50: insufficient → Scenario A/B + allow Continue anyway

### Candidate.status
States:
- New
- Approved
- Rejected
- Suppressed

Transitions:
- New → Approved (operator approves)
- New → Rejected (operator rejects)
- New → Suppressed (system applies suppression/dedupe/invalid email)
- Approved/Rejeted/Suppressed are terminal in MVP. [ASSUMPTION]

### Lead.lead_status
States (minimum required):
- Ready (approved, not yet contacted)
- InSequence (has scheduled jobs)
- Replied
- Suppressed
- Completed [UNSPECIFIED — REQUIRES PRODUCT DECISION] (whether separate from Replied)

Transitions:
- Ready → InSequence (campaign launch or job scheduling)
- InSequence → Replied (inbound reply detected)
- InSequence → Suppressed (hard bounce/complaint/unsubscribe/manual)
- InSequence → Completed (sequence finished without reply)
- Replied → Completed (operator closes)

### SendJob.status
States:
- Queued
- Sending
- Sent
- Failed
- Canceled

Transitions:
- Queued → Sending → Sent
- Queued/Sending → Failed
- Queued → Canceled (campaign paused/completed; lead suppressed; operator cancels)

### InboxConnection.status
States:
- Connected
- NeedsReconnect [UNSPECIFIED — REQUIRES PRODUCT DECISION]

Transitions:
- Connected → NeedsReconnect (token revoked/expired)
- NeedsReconnect → Connected (re-auth)

---

## Permissions

MVP assumes single-user per workspace. (Decision: single workspace per user; no RBAC.)

### Workspace scope
- Users may only access entities where `workspace_id == current_user.workspace_id`.

### Campaign operations
- Only workspace user can:
  - create/rename/archive campaigns [UNSPECIFIED — REQUIRES PRODUCT DECISION] (archive behavior)
  - run discovery
  - approve/reject candidates
  - edit product profile, ICP, rules, sequence/templates
  - launch/pause/resume/complete campaigns

### Sending
- Sending is permitted only if:
  - lead is not suppressed
  - email is verified unless override is set at campaign level
  - campaign is Active
  - inbox connection is Connected
  - caps/windows/ramp constraints allow it

### Audit events
- All mutating actions produce AuditEvent records. (Decision; UI later.)

---

## Invariants

### Global safety invariants
- No automated DM sending in MVP (assisted + logged only). (Decision)
- No open tracking by default. (Decision)
- Messages cannot be sent without user approval of campaign launch and candidate approval gate. (Decision)

### Data integrity invariants
- Every entity is workspace-scoped; cross-workspace access is forbidden.
- Suppressions are enforced globally per workspace:
  - If `email` or `domain` is suppressed, the system must not schedule or send to it.
- Candidate approval gate:
  - A Lead must originate from an Approved Candidate OR an explicit user import action. [ASSUMPTION]
- Verified-only default:
  - If lead.verification_status != verified, sending is blocked unless a campaign-level override exists with explicit user confirmation.

### Provenance invariants
- Candidates must carry provenance metadata for key attributes (source, source_url, timestamp). [ASSUMPTION]
- “Why this matches” explanations must be derived from stored signals, not invented. [ASSUMPTION]

### Operational invariants
- Auto-pause on hard bounce spike is enabled with configurable thresholds. (Decision; thresholds unspecified)
- Sending respects caps/windows/ramp at schedule time and send time. [ASSUMPTION]
