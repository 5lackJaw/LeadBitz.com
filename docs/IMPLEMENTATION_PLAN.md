IMPLEMENTATION_PLAN.md
---
# Implementation Plan

Rules:
- One task per PR.
- Every task references: (a) Requirement ID(s), (b) Capability ID(s), (c) Route ID(s)/surface(s).

Scope anchor:
- Product intent + safety constraints are binding (SAFE-* / COMP-*).
- UX behavior is anchored by HX-* and UI-* requirements.
- Routes are defined by ROUTE-* and ROUTE_SURFACE_MAP.md.

## Phase 0 — Baseline project scaffolding (non-product)
- [ ] PR0.1 Repo bootstrap + lint/test scaffolding  
  - **Req:** UI-009 (no fake features), HX-004 (in-progress state baseline patterns)  
  - **Cap:** N/A  
  - **Route/Surface:** Global shell (ROUTE-001)  
  - **Acceptance:** CI runs on push; unit test runner configured; typecheck + lint pass.  
  - **Tests:** unit (tooling smoke)

- [ ] PR0.2 Workspace scoping middleware + tenant guardrails  
  - **Req:** DOMAIN-001, DOMAIN-012  
  - **Cap:** N/A  
  - **Route/Surface:** All routes (ROUTE-001)  
  - **Acceptance:** All handlers require workspace scope; cross-tenant access blocked.  
  - **Tests:** integration (auth + workspace scoping)

## Phase 1 — Inbox + deliverability constraints
- [ ] PR1.1 Inbox route shell + empty/loading/error states  
  - **Req:** HX-004, HX-006, UI-001, UI-007, ROUTE-001  
  - **Cap:** CAP-001  
  - **Route/Surface:** Inbox (ROUTE-001)  
  - **Acceptance:** Loading/empty/error states implemented; keyboard usable; focus visible.  
  - **Tests:** e2e (route loads), unit (state rendering)

- [ ] PR1.2 OAuth completion endpoint (provider-agnostic wrapper)  
  - **Req:** CONTRACT-001, CAP-002, SAFE-002  
  - **Cap:** CAP-001, CAP-002  
  - **Route/Surface:** Inbox (ROUTE-001)  
  - **Acceptance:** Validates state; stores tokens securely; creates InboxConnection.  
  - **Tests:** integration (OAuth callback validation)

- [ ] PR1.3 Deliverability constraints persistence + validation  
  - **Req:** SAFE-005, CONTRACT-011  
  - **Cap:** (Configure constraints) via INTERACTION_CONTRACTS 3  
  - **Route/Surface:** Inbox (ROUTE-001)  
  - **Acceptance:** Rejects invalid ranges/windows; saves constraints; audit mutation recorded (DOMAIN-007).  
  - **Tests:** unit (validation), integration (persist + fetch)

## Phase 2 — Campaigns core + shell context
- [ ] PR2.1 Campaigns index list with required states + primary CTA  
  - **Req:** ROUTE-002, HX-004, HX-006, UI-003  
  - **Cap:** N/A  
  - **Route/Surface:** Campaigns Index (ROUTE-002)  
  - **Acceptance:** Create/open/resume CTAs; empty state guides to create.  
  - **Tests:** e2e (create + list), unit (empty/loading)

- [ ] PR2.2 Campaign overview “next step” module + status context  
  - **Req:** ROUTE-003, HX-010, UI-002, DOMAIN-008  
  - **Cap:** N/A  
  - **Route/Surface:** Campaign Overview (ROUTE-003)  
  - **Acceptance:** Shows campaign status + single best next action derived from state.  
  - **Tests:** unit (state-to-next-step mapping), e2e (overview loads)

## Phase 3 — Product & ICP pipeline (wizard)
- [ ] PR3.1 Product & ICP wizard route scaffold + resumable step container  
  - **Req:** ROUTE-004, HX-011, HX-001, UI-001  
  - **Cap:** CAP-003  
  - **Route/Surface:** Product & ICP Wizard (ROUTE-004)  
  - **Acceptance:** Steps persist progress; user can resume after navigation/reload.  
  - **Tests:** e2e (resume), unit (step guard)

- [ ] PR3.2 URL ingestion backend with SSRF protections  
  - **Req:** CAP-003, CONTRACT-002  
  - **Cap:** (Landing page ingestion) CAPABILITY_MAP 4  
  - **Route/Surface:** Product & ICP Wizard (ROUTE-004)  
  - **Acceptance:** Blocks internal IPs; enforces timeouts/size limits; stores ProductProfile.  
  - **Tests:** integration (SSRF cases), unit (url validation)

- [ ] PR3.3 ICP generation endpoint + schema validation  
  - **Req:** CONTRACT-003, INTENT-004  
  - **Cap:** (ICP generation) CAPABILITY_MAP 5  
  - **Route/Surface:** Product & ICP Wizard (ROUTE-004)  
  - **Acceptance:** Creates versioned ICPProfile (DOMAIN-003) and validates schema.  
  - **Tests:** integration (schema validation), unit (version increment)

- [ ] PR3.4 ICP scoring + gating classification + “continue anyway” persistence  
  - **Req:** DOMAIN-009, CONTRACT-004, HX-003  
  - **Cap:** CAP-004  
  - **Route/Surface:** Product & ICP Wizard (ROUTE-004)  
  - **Acceptance:** Stores quality_score + missing_fields; presents <=3 primary actions + continue anyway.  
  - **Tests:** unit (thresholds), e2e (gate states)

- [ ] PR3.5 Archetype classification storage + template availability flag  
  - **Req:** INTENT-004, HX-001  
  - **Cap:** (Archetype classification) CAPABILITY_MAP 7  
  - **Route/Surface:** Product & ICP Wizard (ROUTE-004)  
  - **Acceptance:** Persists archetype_key/confidence/evidence; drives allowed next actions.  
  - **Tests:** integration (persist + fetch)

- [ ] PR3.6 Apply template flow (if template exists)  
  - **Req:** INTENT-004, DOMAIN-003  
  - **Cap:** (Apply ICP template) CAPABILITY_MAP 8  
  - **Route/Surface:** Product & ICP Wizard (ROUTE-004)  
  - **Acceptance:** Creates new ICPProfile version from template; rescoring runs.  
  - **Tests:** integration (template apply), unit (schema)

- [ ] PR3.7 Specialist interview wizard persistence + strict output enforcement  
  - **Req:** CAP-005, HX-011  
  - **Cap:** (ICP Specialist) CAPABILITY_MAP 9  
  - **Route/Surface:** Product & ICP Wizard (ROUTE-004)  
  - **Acceptance:** Captures answers; generates strict-schema ICP; versioned output.  
  - **Tests:** e2e (resume interview), integration (schema)

## Phase 4 — Sources + discovery runs
- [ ] PR4.1 Sources registry route + enable/disable + directory pack selection stub  
  - **Req:** ROUTE-005, SAFE-001  
  - **Cap:** (Enable sources) CAPABILITY_MAP 10  
  - **Route/Surface:** Sources Registry (ROUTE-005)  
  - **Acceptance:** Enables/disables sources; pack selection stored; no ToS-prohibited options presented.  
  - **Tests:** unit (config validation), e2e (toggle)

- [ ] PR4.2 Discovery runs route + history states + primary run action  
  - **Req:** ROUTE-006, HX-004, HX-006  
  - **Cap:** CAP-006  
  - **Route/Surface:** Discovery Runs (ROUTE-006)  
  - **Acceptance:** Run history renders queued/running/completed/failed/partial; empty explains next step.  
  - **Tests:** e2e (run lifecycle), unit (status mapping)

- [ ] PR4.3 Source adapter interface + normalized candidate persistence (provenance required)  
  - **Req:** DOMAIN-018, CAP-006, COMP-001  
  - **Cap:** CAP-006  
  - **Route/Surface:** Discovery Runs → Candidates list  
  - **Acceptance:** Every candidate has source + source_url + timestamp; compliant acquisition posture documented in code.  
  - **Tests:** integration (adapter outputs), unit (normalization)

- [ ] PR4.4 Candidate scoring + grounded explanation enforcement  
  - **Req:** CONTRACT-005, DOMAIN-019, INTENT-007  
  - **Cap:** CAP-007  
  - **Route/Surface:** Candidates (ROUTE-007)  
  - **Acceptance:** Explanation references stored signals only; rejects/flags non-grounded fields.  
  - **Tests:** unit (explanation guard), integration (persist + fetch)

## Phase 5 — Candidates → Leads gate + verification + suppressions
- [ ] PR5.1 Candidates route list + filters + bulk selection constraints  
  - **Req:** UI-004, UI-005, HX-012  
  - **Cap:** CAP-006  
  - **Route/Surface:** Candidates (ROUTE-007)  
  - **Acceptance:** List includes identifier/status/summary/action; bulk requires explicit selection; keyboard usable.  
  - **Tests:** e2e (bulk select), unit (render)

- [ ] PR5.2 Email verification integration + status propagation  
  - **Req:** SAFE-003, CAP-008  
  - **Cap:** CAP-008  
  - **Route/Surface:** Candidates; Leads  
  - **Acceptance:** Verification results stored; candidate/lead verification_status updated.  
  - **Tests:** integration (provider client), unit (mapping)

- [ ] PR5.3 Approve candidates → leads (mandatory gate) with policy enforcement  
  - **Req:** SAFE-004, CONTRACT-006, DOMAIN-015, DOMAIN-017  
  - **Cap:** CAP-009  
  - **Route/Surface:** Candidates (ROUTE-007)  
  - **Acceptance:** Cannot approve to sendable lead without verified email unless explicit override exists; suppression enforced.  
  - **Tests:** integration (policy blocks), unit (state transitions)

- [ ] PR5.4 Suppressions route + add suppression + enforcement checks  
  - **Req:** DOMAIN-016, SAFE-005  
  - **Cap:** (Suppression management) via Contract 15  
  - **Route/Surface:** Suppressions route  
  - **Acceptance:** Adds suppression; prevents scheduling/sending; instructional empty state.  
  - **Tests:** integration (enforcement), e2e (add + verify)

## Phase 6 — Sequence + drafts (draft-only)
- [ ] PR6.1 Sequence builder route scaffold + save/load states  
  - **Req:** ROUTE-008, HX-004, HX-006  
  - **Cap:** (Sequence create/modify) via Contract 16  
  - **Route/Surface:** Sequence Builder (ROUTE-008)  
  - **Acceptance:** Create/update sequence and templates; errors actionable.  
  - **Tests:** e2e (create sequence), unit (validation)

- [ ] PR6.2 Draft generation (AI-assisted) with non-fabrication constraint  
  - **Req:** CAP-010, COMP-002  
  - **Cap:** CAP-010  
  - **Route/Surface:** Sequence Builder (draft preview surface)  
  - **Acceptance:** Drafts only; no send actions; rejects drafts that introduce non-grounded facts.  
  - **Tests:** unit (grounding guard), integration (generation)

## Phase 7 — Launch, scheduling, sending, auto-pause
- [ ] PR7.1 Launch flow with explicit confirmation surface  
  - **Req:** HX-007, UI-006, ROUTE-009, CONTRACT-007  
  - **Cap:** CAP-011  
  - **Route/Surface:** Sending Operations / Activity (ROUTE-009)  
  - **Acceptance:** Launch blocked until prerequisites met; explicit confirmation includes consequences and reversibility.  
  - **Tests:** e2e (blocked + launch), unit (prereq checks)

- [ ] PR7.2 Scheduling engine respects caps/windows/ramp and suppression  
  - **Req:** SAFE-005, DOMAIN-016  
  - **Cap:** CAP-011 (scheduling)  
  - **Route/Surface:** Sending Activity (queue summary)  
  - **Acceptance:** Never schedules beyond caps/windows; does not schedule suppressed leads.  
  - **Tests:** unit (scheduler), integration (end-to-end schedule)

- [ ] PR7.3 Provider dispatch with idempotency and send-time validation  
  - **Req:** CONTRACT-008, CAP-012  
  - **Cap:** CAP-012  
  - **Route/Surface:** Sending Activity (outcomes)  
  - **Acceptance:** No double-send; validates lead not suppressed/verified policy; records outbound message.  
  - **Tests:** integration (provider client), unit (idempotency)

- [ ] PR7.4 Auto-pause on hard bounce spike  
  - **Req:** CONTRACT-009, CAP-013  
  - **Cap:** CAP-013  
  - **Route/Surface:** Campaign Overview; Sending Activity  
  - **Acceptance:** Active→Paused on threshold; surfaces reason; audit recorded.  
  - **Tests:** unit (threshold), integration (state transition)

## Phase 8 — Replies
- [ ] PR8.1 Replies inbox route scaffold + instructional empty state  
  - **Req:** ROUTE-010, HX-006  
  - **Cap:** CAP-014  
  - **Route/Surface:** Replies Inbox (ROUTE-010)  
  - **Acceptance:** Empty explains prerequisites (connected inbox + sent messages).  
  - **Tests:** e2e (route loads), unit (empty)

- [ ] PR8.2 Reply ingestion pipeline + threading + lead status update  
  - **Req:** CAP-014  
  - **Cap:** CAP-014  
  - **Route/Surface:** Replies Inbox; Campaign Overview  
  - **Acceptance:** Stores inbound; updates lead status; handles dedupe.  
  - **Tests:** integration (provider events), unit (thread mapping)

## Phase 9 — Policy audits + hardening
- [ ] PR9.1 Global compliance constraints enforcement checks  
  - **Req:** SAFE-001, COMP-001, COMP-002, COMP-003, UI-009  
  - **Cap:** Multiple  
  - **Route/Surface:** Global/Non-surface  
  - **Acceptance:** Automated checks prevent prohibited options; DM automation absent; tracking absent by default.  
  - **Tests:** integration (policy assertions), e2e (smoke)

---
