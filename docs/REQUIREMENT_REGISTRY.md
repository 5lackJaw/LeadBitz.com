REQUIREMENT_REGISTRY.md
---
# Requirement Registry (LOSSLESS MODE)

Each requirement is a verbatim (or near-verbatim) extracted snippet from the allowed source docs generated in this session.

---

## INTENT-001
- **Source file:** PRODUCT_INTENT.md
- **Section:** Problem
- **Snippet:** “This product exists to turn a landing page into a controlled outbound system that builds a large candidate pool for ranking, then helps users contact fewer, better-fit leads safely.”

## INTENT-002
- **Source file:** PRODUCT_INTENT.md
- **Section:** Users
- **Snippet:** “Small B2B teams doing outbound for their own product.”

## INTENT-003
- **Source file:** PRODUCT_INTENT.md
- **Section:** Users
- **Snippet:** “Agencies/operators running outbound campaigns for clients (single-workspace per user in MVP).”

## INTENT-004
- **Source file:** PRODUCT_INTENT.md
- **Section:** Value guarantees
- **Snippet:** “ICP quality gating: The system scores ICP completeness and routes users through improvement paths when the website is insufficient.”

## INTENT-005
- **Source file:** PRODUCT_INTENT.md
- **Section:** Value guarantees
- **Snippet:** “Quality over volume: The system is designed to produce a large candidate pool for ranking, then recommend a small shortlist (huge pool → send less).”

## INTENT-006
- **Source file:** PRODUCT_INTENT.md
- **Section:** Value guarantees
- **Snippet:** “Operator control: Users can edit product info, ICP, discovery rules, and messaging rules; messages are reviewable and user-approved before sending.”

## INTENT-007
- **Source file:** PRODUCT_INTENT.md
- **Section:** Value guarantees
- **Snippet:** “Explainability: For recommended prospects, the system provides a minimal “why this matches” explanation (score breakdown + key reasons).”

## SAFE-001
- **Source file:** PRODUCT_INTENT.md
- **Section:** Safety guarantees
- **Snippet:** “No ToS-prohibited automation/scraping as a core workflow.”

## SAFE-002
- **Source file:** PRODUCT_INTENT.md
- **Section:** Safety guarantees
- **Snippet:** “Human-in-the-loop: AI drafts and recommends; user approves before any send.”

## SAFE-003
- **Source file:** PRODUCT_INTENT.md
- **Section:** Safety guarantees
- **Snippet:** “Verified-only by default: Email sending defaults to verified emails only; override requires explicit user action.”

## SAFE-004
- **Source file:** PRODUCT_INTENT.md
- **Section:** Safety guarantees
- **Snippet:** “Mandatory approval gate: Candidates must be approved into Leads before outreach.”

## SAFE-005
- **Source file:** PRODUCT_INTENT.md
- **Section:** Safety guarantees
- **Snippet:** “Deliverability-first constraints: Sending caps, ramp schedules, send windows/quiet hours, and suppressions (unsubscribes/bounces/complaints/manual).”

## SAFE-006
- **Source file:** PRODUCT_INTENT.md
- **Section:** Safety guarantees
- **Snippet:** “Tracking posture: No open tracking by default.”

## COMP-001
- **Source file:** PRODUCT_INTENT.md
- **Section:** Risk boundaries
- **Snippet:** “Any source integration that requires prohibited automation or account circumvention is out of scope unless changed by [UNSPECIFIED — REQUIRES PRODUCT DECISION].”

## COMP-002
- **Source file:** PRODUCT_INTENT.md
- **Section:** Risk boundaries
- **Snippet:** “Personal OSINT scraping is out of scope unless changed by [UNSPECIFIED — REQUIRES PRODUCT DECISION].”

## COMP-003
- **Source file:** PRODUCT_INTENT.md
- **Section:** Risk boundaries
- **Snippet:** “Automated DMs are out of scope for MVP unless changed by [UNSPECIFIED — REQUIRES PRODUCT DECISION].”

---

## DOMAIN-001
- **Source file:** DOMAIN_MODEL.md
- **Section:** Entities > Workspace
- **Snippet:** “MVP: single workspace per user.”

## DOMAIN-002
- **Source file:** DOMAIN_MODEL.md
- **Section:** Entities > Campaign
- **Snippet:** “Outbound initiative bound to one InboxConnection and one active ICP version.”

## DOMAIN-003
- **Source file:** DOMAIN_MODEL.md
- **Section:** Entities > ICPProfile (versioned)
- **Snippet:** “Versioned ICP outputs tied to a Campaign.”

## DOMAIN-004
- **Source file:** DOMAIN_MODEL.md
- **Section:** Entities > Candidate (reviewable)
- **Snippet:** “Unified review entity representing a potential target prior to approval.”

## DOMAIN-005
- **Source file:** DOMAIN_MODEL.md
- **Section:** Entities > Lead (approved for outreach)
- **Snippet:** “Approved contact record eligible for sequencing.”

## DOMAIN-006
- **Source file:** DOMAIN_MODEL.md
- **Section:** Entities > Suppression
- **Snippet:** “Do-not-contact entry; global in workspace scope.”

## DOMAIN-007
- **Source file:** DOMAIN_MODEL.md
- **Section:** Entities > AuditEvent
- **Snippet:** “Internal traceability record (UI later).”

## DOMAIN-008
- **Source file:** DOMAIN_MODEL.md
- **Section:** State machines > Campaign.status
- **Snippet:** “States: Draft, Active, Paused, Completed.”

## DOMAIN-009
- **Source file:** DOMAIN_MODEL.md
- **Section:** State machines > ICPProfile quality gating
- **Snippet:** “Given quality_score: ≥ 75: proceed; 50–74: warn + allow Improve + allow Continue anyway; < 50: insufficient → Scenario A/B + allow Continue anyway”

## DOMAIN-010
- **Source file:** DOMAIN_MODEL.md
- **Section:** State machines > Candidate.status
- **Snippet:** “States: New, Approved, Rejected, Suppressed”

## DOMAIN-011
- **Source file:** DOMAIN_MODEL.md
- **Section:** State machines > Candidate.status
- **Snippet:** “Transitions: New → Approved (operator approves); New → Rejected (operator rejects); New → Suppressed (system applies suppression/dedupe/invalid email)”

## DOMAIN-012
- **Source file:** DOMAIN_MODEL.md
- **Section:** Permissions
- **Snippet:** “MVP assumes single-user per workspace. (Decision: single workspace per user; no RBAC.)”

## DOMAIN-013
- **Source file:** DOMAIN_MODEL.md
- **Section:** Invariants > Global safety invariants
- **Snippet:** “No automated DM sending in MVP (assisted + logged only). (Decision)”

## DOMAIN-014
- **Source file:** DOMAIN_MODEL.md
- **Section:** Invariants > Global safety invariants
- **Snippet:** “No open tracking by default. (Decision)”

## DOMAIN-015
- **Source file:** DOMAIN_MODEL.md
- **Section:** Invariants > Global safety invariants
- **Snippet:** “Messages cannot be sent without user approval of campaign launch and candidate approval gate. (Decision)”

## DOMAIN-016
- **Source file:** DOMAIN_MODEL.md
- **Section:** Invariants > Data integrity invariants
- **Snippet:** “Suppressions are enforced globally per workspace: If `email` or `domain` is suppressed, the system must not schedule or send to it.”

## DOMAIN-017
- **Source file:** DOMAIN_MODEL.md
- **Section:** Invariants > Verified-only default
- **Snippet:** “If lead.verification_status != verified, sending is blocked unless a campaign-level override exists with explicit user confirmation.”

## DOMAIN-018
- **Source file:** DOMAIN_MODEL.md
- **Section:** Invariants > Provenance invariants
- **Snippet:** “Candidates must carry provenance metadata for key attributes (source, source_url, timestamp). [ASSUMPTION]”

## DOMAIN-019
- **Source file:** DOMAIN_MODEL.md
- **Section:** Invariants > Provenance invariants
- **Snippet:** ““Why this matches” explanations must be derived from stored signals, not invented. [ASSUMPTION]”

---

## CAP-001
- **Source file:** CAPABILITY_MAP.md
- **Section:** 2) Inbox connection (Gmail/M365 OAuth)
- **Snippet:** “Actor: User” / “Outputs: InboxConnection stored; tokens stored securely; connection marked usable.”

## CAP-002
- **Source file:** CAPABILITY_MAP.md
- **Section:** 2) Inbox connection (Gmail/M365 OAuth) > Security constraints
- **Snippet:** “Store secrets/tokens securely (no plaintext logs); least-privilege scopes; workspace scoping; CSRF/state validation for OAuth.”

## CAP-003
- **Source file:** CAPABILITY_MAP.md
- **Section:** 4) Landing page ingestion → ProductProfile extraction > Security constraints
- **Snippet:** “SSRF protections for URL fetch; allowlist/denylist for internal IP ranges; timeouts; content size limits; sanitize stored text; workspace scoping; audit event.”

## CAP-004
- **Source file:** CAPABILITY_MAP.md
- **Section:** 6) ICP quality scoring + gating decision
- **Snippet:** “Outputs: quality_score (0–100) + missing_fields checklist persisted; gate classification (≥75, 50–74, <50).”

## CAP-005
- **Source file:** CAPABILITY_MAP.md
- **Section:** 9) ICP Specialist interview (guided completion)
- **Snippet:** “ICP Specialist AI is a guided wizard interview that outputs strict schema.” (Captured as: “Outputs: New ICPProfile version meeting strict schema; updated quality_score and missing_fields.”)

## CAP-006
- **Source file:** CAPABILITY_MAP.md
- **Section:** 11) Run discovery (SourceRun execution)
- **Snippet:** “Outputs: SourceRun record; Candidate records with provenance, signals, and match score; run status + stats.”

## CAP-007
- **Source file:** CAPABILITY_MAP.md
- **Section:** 12) Candidate scoring + explanation
- **Snippet:** “Explanation must be derived from stored signals (no invention); workspace scoping.”

## CAP-008
- **Source file:** CAPABILITY_MAP.md
- **Section:** 14) Email verification (batch)
- **Snippet:** “Outputs: EmailVerification records; verification_status updated on candidates/leads.”

## CAP-009
- **Source file:** CAPABILITY_MAP.md
- **Section:** 15) Approve candidates → Leads (mandatory gate)
- **Snippet:** “Enforce verified-only by default; enforce suppression; workspace scoping; audit event.”

## CAP-010
- **Source file:** CAPABILITY_MAP.md
- **Section:** 18) Generate message drafts (AI-assisted)
- **Snippet:** “Outputs: Draft message text (not auto-sent)”

## CAP-011
- **Source file:** CAPABILITY_MAP.md
- **Section:** 19) Launch campaign (enter Active state)
- **Snippet:** “Outputs: Campaign status set to Active; initial SendJobs scheduled.”

## CAP-012
- **Source file:** CAPABILITY_MAP.md
- **Section:** 21) Send emails (provider dispatch)
- **Snippet:** “Outputs: Provider send result; SendJob status updated; outbound Message recorded; audit event.”

## CAP-013
- **Source file:** CAPABILITY_MAP.md
- **Section:** 22) Auto-pause on hard bounce spike
- **Snippet:** “Outputs: Campaign status changed to Paused; alert event recorded.”

## CAP-014
- **Source file:** CAPABILITY_MAP.md
- **Section:** 23) Reply ingestion and threading
- **Snippet:** “Outputs: Inbound Message stored; Conversation updated; Lead status updated (e.g., Replied); future SendJobs canceled per rules [UNSPECIFIED — REQUIRES PRODUCT DECISION].”

## CAP-015
- **Source file:** CAPABILITY_MAP.md
- **Section:** 24) Assisted non-email outreach logging (no automation)
- **Snippet:** “Security constraints: No automated DM sending; do not collect platform credentials; audit event.”

---

## CONTRACT-001
- **Source file:** INTERACTION_CONTRACTS.md
- **Section:** 2) Inbox connection (OAuth complete) > Validation
- **Snippet:** “Validate `state` (CSRF)”

## CONTRACT-002
- **Source file:** INTERACTION_CONTRACTS.md
- **Section:** 4) Landing page ingestion → ProductProfile > Validation
- **Snippet:** “URL fetch allowed (SSRF protections)”

## CONTRACT-003
- **Source file:** INTERACTION_CONTRACTS.md
- **Section:** 5) ICP generation from ProductProfile > Validation
- **Snippet:** “AI output must validate against ICP schema”

## CONTRACT-004
- **Source file:** INTERACTION_CONTRACTS.md
- **Section:** 6) ICP quality scoring + gating > Outputs
- **Snippet:** “Gate classification: `GOOD` (≥75), `WARN` (50–74), `INSUFFICIENT` (<50)”

## CONTRACT-005
- **Source file:** INTERACTION_CONTRACTS.md
- **Section:** 12) Candidate scoring + explanation > Validation
- **Snippet:** “Explanation must reference stored signals only (no invented claims)”

## CONTRACT-006
- **Source file:** INTERACTION_CONTRACTS.md
- **Section:** 14) Approve candidates → Leads (mandatory gate) > Validation
- **Snippet:** “Suppression check (email/domain)” and “Verified-only policy enforced unless explicit override exists”

## CONTRACT-007
- **Source file:** INTERACTION_CONTRACTS.md
- **Section:** 18) Launch campaign (Draft → Active) > Validation
- **Snippet:** “InboxConnection usable; ICP exists (and user has accepted gating outcome); Sequence exists; At least one Lead exists; Verified-only enforced unless override”

## CONTRACT-008
- **Source file:** INTERACTION_CONTRACTS.md
- **Section:** 20) Send email (dispatch) > Validation
- **Snippet:** “Lead not suppressed; Verification policy satisfied; Campaign Active; InboxConnection usable”

## CONTRACT-009
- **Source file:** INTERACTION_CONTRACTS.md
- **Section:** 22) Auto-pause on hard bounce spike > State transitions
- **Snippet:** “Campaign.status: Active → Paused”

## CONTRACT-010
- **Source file:** INTERACTION_CONTRACTS.md
- **Section:** 23) Assisted non-email outreach logging (no automation) > Security rules
- **Snippet:** “No platform credentials stored” and “No automated DM actions”

## CONTRACT-011
- **Source file:** INTERACTION_CONTRACTS.md
- **Section:** 3) Configure deliverability constraints > Validation
- **Snippet:** “Numeric ranges must be sane and non-negative” / “Windows must be non-overlapping and valid”

---

## HX-001
- **Source file:** HUMAN_EXPERIENCE_PRINCIPLES.md
- **Section:** 1) Cognitive load + progressive disclosure rules
- **Snippet:** “The system MUST present work in the smallest complete next unit, and MUST NOT expose advanced controls until the prerequisite context exists.”

## HX-002
- **Source file:** HUMAN_EXPERIENCE_PRINCIPLES.md
- **Section:** 1) Cognitive load + progressive disclosure rules
- **Snippet:** “The system MUST use progressive disclosure for complexity”

## HX-003
- **Source file:** HUMAN_EXPERIENCE_PRINCIPLES.md
- **Section:** 1) Cognitive load + progressive disclosure rules
- **Snippet:** “The system MUST prevent “choice overload” by limiting initial option sets: … present at most 2–3 primary actions and one explicit “continue anyway” option.”

## HX-004
- **Source file:** HUMAN_EXPERIENCE_PRINCIPLES.md
- **Section:** 2) Feedback/latency rules
- **Snippet:** “Any operation that can take longer than ~500ms MUST show an explicit in-progress state.”

## HX-005
- **Source file:** HUMAN_EXPERIENCE_PRINCIPLES.md
- **Section:** 2) Feedback/latency rules
- **Snippet:** “Error feedback MUST be actionable: It MUST state what failed, what the user can do next, and whether data was saved.”

## HX-006
- **Source file:** HUMAN_EXPERIENCE_PRINCIPLES.md
- **Section:** 2) Feedback/latency rules
- **Snippet:** “Empty states MUST be instructional, not blank: They MUST state why the state is empty and provide the single best next action.”

## HX-007
- **Source file:** HUMAN_EXPERIENCE_PRINCIPLES.md
- **Section:** 3) Trust UX rules
- **Snippet:** “The system MUST require explicit user confirmation before any action that results in outreach being sent.”

## HX-008
- **Source file:** HUMAN_EXPERIENCE_PRINCIPLES.md
- **Section:** 3) Trust UX rules
- **Snippet:** “Any shortlist recommendation MUST include an explanation derived from stored signals (“why this matches”) and MUST NOT claim unobserved facts.”

## HX-009
- **Source file:** HUMAN_EXPERIENCE_PRINCIPLES.md
- **Section:** 3) Trust UX rules
- **Snippet:** “For each Candidate/Lead, the system MUST expose where it came from and when it was collected (source + timestamp).”

## HX-010
- **Source file:** HUMAN_EXPERIENCE_PRINCIPLES.md
- **Section:** 4) Flow + navigation rules
- **Snippet:** “The system MUST always present a clear next step”

## HX-011
- **Source file:** HUMAN_EXPERIENCE_PRINCIPLES.md
- **Section:** 4) Flow + navigation rules
- **Snippet:** “Any multi-step flow … MUST be resumable without data loss.”

## HX-012
- **Source file:** HUMAN_EXPERIENCE_PRINCIPLES.md
- **Section:** 5) Accessibility baseline principles
- **Snippet:** “The system MUST be fully usable by keyboard alone for all primary workflows.”

---

## UI-001
- **Source file:** UI_PRESENTATION_RULES.md
- **Section:** 1) Shell zoning
- **Snippet:** “The application MUST present a stable, persistent shell with exactly these zones: Primary navigation zone; Primary work zone; Context zone.”

## UI-002
- **Source file:** UI_PRESENTATION_RULES.md
- **Section:** 1) Shell zoning
- **Snippet:** “The shell MUST preserve campaign context: … MUST continuously indicate the active campaign and its operational state …”

## UI-003
- **Source file:** UI_PRESENTATION_RULES.md
- **Section:** 2) Density rules
- **Snippet:** “Default density MUST be “operator readable” … MUST avoid oversized whitespace that reduces information throughput.”

## UI-004
- **Source file:** UI_PRESENTATION_RULES.md
- **Section:** 3) Component constraints > Lists
- **Snippet:** “List items MUST provide: Primary identifier … Current status … One-line summary of why it matters … A clear primary action …”

## UI-005
- **Source file:** UI_PRESENTATION_RULES.md
- **Section:** 3) Component constraints > Bulk actions
- **Snippet:** “Bulk actions MUST require explicit selection and MUST NOT be triggered by accidental scrolling/hover patterns.”

## UI-006
- **Source file:** UI_PRESENTATION_RULES.md
- **Section:** 3) Component constraints > Confirmation patterns
- **Snippet:** “High-risk actions … MUST use a confirmation surface that includes: What will happen; What data/state will change; Whether it is reversible (and how)”

## UI-007
- **Source file:** UI_PRESENTATION_RULES.md
- **Section:** 4) Accessibility invariants
- **Snippet:** “All interactive elements MUST have visible focus indicators.”

## UI-008
- **Source file:** UI_PRESENTATION_RULES.md
- **Section:** 6) Do / Don’t rules
- **Snippet:** “DON’T copy layout, navigation items, or screen structures from screenshots or reference wireframes that are not explicitly represented in the specs.”

## UI-009
- **Source file:** UI_PRESENTATION_RULES.md
- **Section:** 6) Do / Don’t rules
- **Snippet:** “DON’T surface features that do not exist in domain capabilities (no fake buttons, no placeholder features presented as real).”

---

## ROUTE-001
- **Source file:** ROUTE_SURFACE_MAP.md
- **Section:** Global navigation (persistent shell)
- **Snippet:** “Global links (must exist): Campaigns; Inbox; Sources; Candidates; Leads; Sequences; Replies; Suppressions; Settings / Account [UNSPECIFIED — REQUIRES PRODUCT DECISION]”

## ROUTE-002
- **Source file:** ROUTE_SURFACE_MAP.md
- **Section:** Route: Campaigns Index > Primary actions
- **Snippet:** “Create campaign (single clear CTA)”

## ROUTE-003
- **Source file:** ROUTE_SURFACE_MAP.md
- **Section:** Route: Campaign Overview > Surfaces
- **Snippet:** “Next-step module (single best next action)”

## ROUTE-004
- **Source file:** ROUTE_SURFACE_MAP.md
- **Section:** Route: Product & ICP Wizard (Campaign-scoped) > Surfaces
- **Snippet:** “Step-based flow with resume support … ICP output … quality score + missing fields … Decision point surfaces for Scenario A/B … and “continue anyway.””

## ROUTE-005
- **Source file:** ROUTE_SURFACE_MAP.md
- **Section:** Route: Sources Registry > Surfaces
- **Snippet:** “Source list with enable/disable status” / “Directory pack selection … [UNSPECIFIED — REQUIRES PRODUCT DECISION]”

## ROUTE-006
- **Source file:** ROUTE_SURFACE_MAP.md
- **Section:** Route: Discovery Runs (Campaign-scoped) > Primary actions
- **Snippet:** “Run discovery (single best recommended source if multiple)”

## ROUTE-007
- **Source file:** ROUTE_SURFACE_MAP.md
- **Section:** Route: Candidates (Global) > Capabilities exposed
- **Snippet:** “Approve → Leads (mandatory gate)”

## ROUTE-008
- **Source file:** ROUTE_SURFACE_MAP.md
- **Section:** Route: Sequence Builder (Campaign-scoped) > Capabilities exposed
- **Snippet:** “Generate message drafts (AI-assisted, draft-only)”

## ROUTE-009
- **Source file:** ROUTE_SURFACE_MAP.md
- **Section:** Route: Sending Operations / Activity (Campaign-scoped) > Primary actions
- **Snippet:** “Launch (only when ready; must require explicit confirmation)”

## ROUTE-010
- **Source file:** ROUTE_SURFACE_MAP.md
- **Section:** Route: Replies Inbox (Global) > Required states
- **Snippet:** “Empty: none yet → explain how replies appear (requires connected inbox + sent messages)”

---
