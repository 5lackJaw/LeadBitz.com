CAPABILITY_MAP.md
---
# Capability Map

## 1) Workspace initialization
**Actor:** User
**Preconditions:** User authenticated.
**Inputs:** Account identity (email) from auth provider.
**Outputs:** Workspace created and linked to user; baseline settings initialized.
**Failure modes:** Workspace creation fails (DB error); duplicate workspace creation.
**Security constraints:** Workspace scoped to user; prevent cross-tenant access; idempotent creation.

---

## 2) Inbox connection (Gmail/M365 OAuth)
**Actor:** User
**Preconditions:** User authenticated; workspace exists.
**Inputs:** OAuth authorization code/response; selected provider (gmail|m365).
**Outputs:** InboxConnection stored; tokens stored securely; connection marked usable.
**Failure modes:** OAuth denied; token exchange fails; insufficient scopes; token refresh fails later.
**Security constraints:** Store secrets/tokens securely (no plaintext logs); least-privilege scopes; workspace scoping; CSRF/state validation for OAuth.

---

## 3) Configure deliverability constraints (caps/windows/ramp)
**Actor:** User
**Preconditions:** InboxConnection exists.
**Inputs:** Constraint settings (daily cap, per-hour cap, ramp schedule, send windows/quiet hours).
**Outputs:** Updated constraints persisted to InboxConnection (or workspace defaults).
**Failure modes:** Invalid ranges; conflicting windows; persistence failure.
**Security constraints:** Workspace scoping; validate inputs to safe ranges; audit mutation event.

---

## 4) Landing page ingestion → ProductProfile extraction
**Actor:** User
**Preconditions:** User authenticated; campaign exists or is being created.
**Inputs:** URL; optional user-provided product facts.
**Outputs:** ProductProfile created/updated with extracted structured fields + user fields; extraction provenance (source_url, timestamps).
**Failure modes:** URL unreachable; non-HTML/unsupported content; extraction yields insufficient data; rate-limited; parsing error.
**Security constraints:** SSRF protections for URL fetch; allowlist/denylist for internal IP ranges; timeouts; content size limits; sanitize stored text; workspace scoping; audit event.

---

## 5) ICP generation from ProductProfile
**Actor:** User
**Preconditions:** ProductProfile exists.
**Inputs:** ProductProfile fields; optional campaign-level discovery/messaging rules text.
**Outputs:** New ICPProfile version created with structured ICP data.
**Failure modes:** AI generation fails/timeouts; invalid schema output; insufficient input content; persistence failure.
**Security constraints:** No secrets in prompts; redact sensitive values if present; validate schema; workspace scoping; audit event.

---

## 6) ICP quality scoring + gating decision
**Actor:** System
**Preconditions:** ICPProfile created/updated.
**Inputs:** ICPProfile structured data.
**Outputs:** quality_score (0–100) + missing_fields checklist persisted; gate classification (≥75, 50–74, <50).
**Failure modes:** Scoring logic error; missing required ICP fields causes scoring failure.
**Security constraints:** Deterministic scoring based on stored data; no invented fields; workspace scoping.

---

## 7) Archetype classification (product category)
**Actor:** System
**Preconditions:** ProductProfile exists.
**Inputs:** ProductProfile fields (from URL + user edits).
**Outputs:** Archetype classification result (archetype_key or none) + confidence + evidence (stored).
**Failure modes:** Classifier fails; low confidence; ambiguous category.
**Security constraints:** Do not infer sensitive attributes; store only necessary evidence; workspace scoping; audit event if it changes downstream path.

---

## 8) Apply ICP template (archetype-based)
**Actor:** User
**Preconditions:** Archetype classified with sufficient confidence; matching template exists; ProductProfile present.
**Inputs:** Template selection; ProductProfile fields; template required questions (if any answered).
**Outputs:** New ICPProfile version created (source=template) with updated quality_score.
**Failure modes:** No template exists; template schema mismatch; required inputs missing; persistence failure.
**Security constraints:** Template application must be deterministic; schema validation; workspace scoping; audit event.

---

## 9) ICP Specialist interview (guided completion)
**Actor:** User (System asks structured questions)
**Preconditions:** ICP quality insufficient OR user chooses improve path; ProductProfile/ICPProfile exists.
**Inputs:** User answers to structured questions; prior ICPProfile + missing_fields.
**Outputs:** New ICPProfile version meeting strict schema; updated quality_score and missing_fields.
**Failure modes:** User abandons; invalid answers; AI output invalid schema; persistence failure.
**Security constraints:** No collection of unnecessary personal data; validate schema; store only required fields; workspace scoping; audit event.

---

## 10) Register/enable discovery sources (SourceAdapter instances)
**Actor:** User
**Preconditions:** Workspace exists.
**Inputs:** Enable/disable source; source configuration if applicable; directory pack selection.
**Outputs:** DiscoverySource records created/updated; enabled status persisted.
**Failure modes:** Invalid config; source unavailable; persistence failure.
**Security constraints:** Workspace scoping; config validation; audit event; avoid storing secrets unless required and store securely.

---

## 11) Run discovery (SourceRun execution)
**Actor:** User initiates; System executes
**Preconditions:** Campaign exists; ICPProfile exists; at least one DiscoverySource enabled.
**Inputs:** Source selection; filters/limits; active ICP reference; discovery rules (free-text) if used by logic.
**Outputs:** SourceRun record; Candidate records with provenance, signals, and match score; run status + stats.
**Failure modes:** Source fetch fails; rate-limited; content structure changes; partial results; dedupe errors; persistence failure.
**Security constraints:** Comply with source usage constraints; rate limit; avoid ToS-prohibited automation by default; store provenance; workspace scoping; audit event.

---

## 12) Candidate scoring + explanation
**Actor:** System
**Preconditions:** Candidate records exist; ICPProfile exists.
**Inputs:** Candidate attributes + signals; ICPProfile; scoring rules.
**Outputs:** match_score; match_explanation (3 bullets + breakdown) persisted.
**Failure modes:** Missing candidate fields; scoring rule error; explanation generator produces claims not supported by stored signals.
**Security constraints:** Explanation must be derived from stored signals (no invention); workspace scoping.

---

## 13) Candidate filtering and selection (selection set)
**Actor:** User
**Preconditions:** Candidates exist for campaign.
**Inputs:** Filter criteria (score thresholds, signals, verification status, source).
**Outputs:** Selection set (implicit via IDs chosen for approval/reject).
**Failure modes:** No candidates match; inconsistent filters; stale candidate state.
**Security constraints:** Workspace scoping; prevent IDOR; audit event for bulk actions as needed.

---

## 14) Email verification (batch)
**Actor:** System (triggered by discovery or approval)
**Preconditions:** Candidate/Lead has email candidate; verifier integration configured.
**Inputs:** Email list; provider key/config.
**Outputs:** EmailVerification records; verification_status updated on candidates/leads.
**Failure modes:** Provider outage; rate-limits; ambiguous results; cost/credit exhaustion.
**Security constraints:** Do not log email lists with sensitive context; workspace scoping; store provider responses minimally; audit event if it changes sendability.

---

## 15) Approve candidates → Leads (mandatory gate)
**Actor:** User
**Preconditions:** Candidates exist; candidate status = New; suppression rules available; verification policy in place.
**Inputs:** Candidate IDs; optional “allow unverified” override at campaign level if defined.
**Outputs:** Lead records created/updated; candidate status set to Approved; suppressed/rejected outcomes recorded.
**Failure modes:** Candidate already processed; suppressed by policy; invalid email; verification missing; persistence failure.
**Security constraints:** Enforce verified-only by default; enforce suppression; workspace scoping; audit event.

---

## 16) Manage suppressions (global DNC)
**Actor:** User (and System on bounces/complaints/unsubscribes)
**Preconditions:** Workspace exists.
**Inputs:** Email/domain; reason; source event if system-generated.
**Outputs:** Suppression record created; affected candidates/leads marked non-sendable.
**Failure modes:** Duplicate entries; invalid key; persistence failure.
**Security constraints:** Workspace scoping; ensure suppressions are enforced at schedule time and send time; audit event.

---

## 17) Create/modify sequence and templates
**Actor:** User
**Preconditions:** Campaign exists; ICP exists.
**Inputs:** Step definitions; delays; template subject/body; messaging rules.
**Outputs:** Sequence + steps persisted; templates persisted; readiness state for launch.
**Failure modes:** Invalid step order; missing required placeholders (unsubscribe/footer) [UNSPECIFIED — REQUIRES PRODUCT DECISION]; persistence failure.
**Security constraints:** Workspace scoping; sanitize template content; audit event.

---

## 18) Generate message drafts (AI-assisted)
**Actor:** User
**Preconditions:** Campaign exists; ICP exists; Lead exists; messaging rules exist (optional).
**Inputs:** Lead/company allowed fields; ICP; messaging rules; company-level snippet.
**Outputs:** Draft message text (not auto-sent) and optionally suggested variables.
**Failure modes:** AI generation fails; draft violates constraints; draft is low quality.
**Security constraints:** No sending occurs; avoid personal OSINT; do not fabricate facts; workspace scoping; audit event optional [UNSPECIFIED — REQUIRES PRODUCT DECISION].

---

## 19) Launch campaign (enter Active state)
**Actor:** User
**Preconditions:** Campaign in Draft; InboxConnection usable; Sequence exists; Leads exist; deliverability constraints configured; verified-only policy satisfied or explicitly overridden.
**Inputs:** Launch command; optional explicit override acknowledgements.
**Outputs:** Campaign status set to Active; initial SendJobs scheduled.
**Failure modes:** Missing prerequisites; inbox disconnected; no leads; policy blocks; persistence failure.
**Security constraints:** Enforce prerequisites; enforce suppression and verification; audit event.

---

## 20) Schedule send jobs (respect caps/windows/ramp)
**Actor:** System
**Preconditions:** Campaign Active; Leads eligible; Sequence defined; constraints exist.
**Inputs:** Current time; constraints; lead states; sequence steps.
**Outputs:** SendJobs created with scheduled_at; jobs queued.
**Failure modes:** Miscomputed schedules; over-scheduling; duplicate jobs; persistence failure.
**Security constraints:** Enforce caps/windows/ramp; idempotency for scheduling; workspace scoping.

---

## 21) Send emails (provider dispatch)
**Actor:** System
**Preconditions:** SendJob queued and due; inbox connection valid; lead not suppressed; verification policy satisfied.
**Inputs:** SendJob; rendered template; provider tokens.
**Outputs:** Provider send result; SendJob status updated; outbound Message recorded; audit event.
**Failure modes:** Provider API errors; token expired; rate-limited; content rejected; network failure.
**Security constraints:** Token secrecy; provider request signing/validation where applicable; idempotency to prevent double-send; workspace scoping.

---

## 22) Auto-pause on hard bounce spike
**Actor:** System
**Preconditions:** Bounce events tracked; thresholds configured (defaults exist).
**Inputs:** Bounce events; time window; threshold settings.
**Outputs:** Campaign status changed to Paused; alert event recorded.
**Failure modes:** Missing/incorrect bounce classification; thresholds misconfigured; false positives/negatives.
**Security constraints:** Conservative defaults; operator override allowed; audit event.

---

## 23) Reply ingestion and threading
**Actor:** System
**Preconditions:** InboxConnection connected; reply sync enabled.
**Inputs:** Provider message events/polls; message identifiers; lead mapping keys.
**Outputs:** Inbound Message stored; Conversation updated; Lead status updated (e.g., Replied); future SendJobs canceled per rules [UNSPECIFIED — REQUIRES PRODUCT DECISION].
**Failure modes:** Thread matching fails; duplicates; provider sync errors.
**Security constraints:** Workspace scoping; avoid storing unnecessary message metadata; audit event.

---

## 24) Assisted non-email outreach logging (no automation)
**Actor:** User
**Preconditions:** Candidate/Lead exists; non-email channel chosen.
**Inputs:** Draft message; target URL/deep link; user confirmation “sent externally.”
**Outputs:** Logged activity event; lead status updated as “contacted via assisted channel” [UNSPECIFIED — REQUIRES PRODUCT DECISION].
**Failure modes:** User misreports; inconsistent state across channels.
**Security constraints:** No automated DM sending; do not collect platform credentials; audit event.

---

## 25) Export ICP/templates (export-only)
**Actor:** User
**Preconditions:** ICPProfile or templates exist; user authorized in workspace.
**Inputs:** Export request; entity selection.
**Outputs:** JSON export artifact.
**Failure modes:** Serialization error; large exports; access denied.
**Security constraints:** Workspace scoping; access control; warnings about sensitive playbooks [UNSPECIFIED — REQUIRES PRODUCT DECISION].

---

## 26) Audit event recording (internal)
**Actor:** System
**Preconditions:** Mutating action occurs.
**Inputs:** Action type; actor; entity references; metadata.
**Outputs:** AuditEvent persisted.
**Failure modes:** Audit write fails; metadata too large.
**Security constraints:** No secrets in metadata; workspace scoping; best-effort vs required write [UNSPECIFIED — REQUIRES PRODUCT DECISION].
