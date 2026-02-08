COVERAGE_MATRIX.md
---
# Coverage Matrix

Columns: Requirement ID | Capability | Contract | Route/Surface | Notes

## Matrix

| Requirement ID | Capability | Contract | Route/Surface | Notes |
|---|---|---|---|---|
| INTENT-001 | Multi-source discovery + ranking + safe outreach (overall) | Multiple (see below) | Campaign Overview; Product & ICP Wizard; Discovery Runs; Candidates; Sequence; Sending; Replies | Product-level intent spans multiple routes and contracts. |
| INTENT-002 | Operator workflow across campaigns | N/A | Campaigns Index; Campaign Overview | User segment coverage; not a discrete capability. |
| INTENT-003 | Operator workflow across campaigns | N/A | Campaigns Index; Campaign Overview | Agency use; workspace model handled as DOMAIN/PERM. |
| INTENT-004 | ICP gating and improvement | ICP generation + scoring + template/specialist | Contract 5,6,7,8,9 | Product & ICP Wizard | |
| INTENT-005 | Candidate pool → shortlist | Discovery + scoring + approval | Contract 11,12,14 | Discovery Runs; Candidates | |
| INTENT-006 | Operator control over inputs/rules + approval before sending | Rules editing + approve gate + launch | Contract 16,14,18 | Product & ICP Wizard; Candidates; Sequence; Sending | |
| INTENT-007 | Explainability | Candidate scoring + explanation | Contract 12 | Candidates (Global/Campaign) | “Why this matches” surfaced in candidate list/details. |

| SAFE-001 | Compliance posture for sources | Run discovery | Contract 11 | Sources Registry; Discovery Runs | Source enable + run must obey “no prohibited automation.” |
| SAFE-002 | Human-in-the-loop sending | Launch campaign + send | Contract 18,20 | Sequence; Sending | “Draft-only” and explicit launch confirmation. |
| SAFE-003 | Verified-only default | Verification + approval + launch/send validation | Contract 13,14,18,20 | Candidates; Leads; Sending | Policy blocks unless explicit override exists. |
| SAFE-004 | Mandatory approval gate | Approve candidates → leads | Contract 14 | Candidates (Global/Campaign) | |
| SAFE-005 | Deliverability constraints | Configure constraints + scheduling/sending + suppression | Contract 3,19,20,15 | Inbox; Sending; Suppressions | Caps/windows/ramp + suppression enforcement. |
| SAFE-006 | No open tracking by default | Tracking posture | N/A | Global/Non-surface | Constraint; affects absence of tracking surfaces; implied in Sequence/Sending analytics omissions. |

| COMP-001 | No prohibited automation/circumvention | Discovery run constraints | Contract 11 | Sources Registry; Discovery Runs | Compliance boundary; enforced in adapters and policies. |
| COMP-002 | No personal OSINT scraping | Draft generation constraints | Contract 17 | Sequence (draft generation); Product & ICP Wizard (if uses snippets) | Must constrain personalization inputs. |
| COMP-003 | No automated DMs in MVP | Assisted non-email logging only | Contract 23 | Global/Non-surface (or future “Assisted outreach” area) | Route not explicitly defined; treated as non-surface requirement unless added later. |

| DOMAIN-001 | Single workspace per user | Workspace model | N/A | Global/Non-surface | Structural invariant; not a route surface requirement. |
| DOMAIN-002 | Campaign bound to one inbox + one active ICP | Campaign model | N/A | Campaign Overview; Inbox; Product & ICP Wizard | Implied by campaign context and setup prerequisites. |
| DOMAIN-003 | Versioned ICP outputs tied to campaign | ICP versions | Contract 5 | Product & ICP Wizard | |
| DOMAIN-004 | Candidate is pre-approval review entity | Candidate review | Contract 11/12 | Candidates | |
| DOMAIN-005 | Lead is approved contact eligible for sequencing | Lead management | Contract 14 | Leads; Sequence; Sending | |
| DOMAIN-006 | Suppression is global DNC | Suppression management | Contract 15 | Suppressions; Candidates; Leads; Sending | Enforcement occurs outside the suppression screen too. |
| DOMAIN-007 | AuditEvent internal traceability (UI later) | Audit recording | Contract 25 | Global/Non-surface | Explicitly internal-only. |
| DOMAIN-008 | Campaign states Draft/Active/Paused/Completed | Campaign status | Contract 18 (Draft→Active); Contract 22 (Active→Paused) | Campaign Overview; Campaigns Index; Sending | Status shown in shell/context zone. |
| DOMAIN-009 | ICP gating thresholds and “continue anyway” | ICP gating | Contract 6; plus flows in 8/9 | Product & ICP Wizard | |
| DOMAIN-010 | Candidate states New/Approved/Rejected/Suppressed | Candidate lifecycle | Contract 14,15 | Candidates | |
| DOMAIN-011 | Candidate transitions per actions/system | Candidate lifecycle | Contract 14,15 | Candidates | Approve/reject/suppress actions. |
| DOMAIN-012 | Single-user, no RBAC | Permission model | N/A | Global/Non-surface | Enforcement is global. |
| DOMAIN-013 | No automated DM sending in MVP | Assisted-only | Contract 23 | Global/Non-surface | Same as COMP-003. |
| DOMAIN-014 | No open tracking by default | Tracking posture | N/A | Global/Non-surface | Same as SAFE-006. |
| DOMAIN-015 | No send without launch approval + approval gate | Launch + approval | Contract 14,18 | Candidates; Sending | |
| DOMAIN-016 | Suppressions enforced globally | Scheduling/sending checks | Contract 15,19,20 | Suppressions; Sending; Candidates/Leads | Enforcement at schedule and send time. |
| DOMAIN-017 | Verified-only blocks sending unless override | Launch/send checks | Contract 14,18,20 | Candidates; Sending | |
| DOMAIN-018 | Candidates carry provenance metadata | Discovery outputs | Contract 11 | Candidates; Discovery Runs | Provenance surfaced in candidate surfaces. |
| DOMAIN-019 | Explanations derived from stored signals | Explainability constraint | Contract 12 | Candidates | |

| CAP-001 | Inbox connection | Inbox connect | Contract 2 | Inbox | |
| CAP-002 | OAuth security requirements | Inbox connect | Contract 2 | Inbox | CSRF/state + least privilege + secure tokens. |
| CAP-003 | SSRF protections for URL ingestion | Landing page ingestion | Contract 4 | Product & ICP Wizard | |
| CAP-004 | ICP scoring outputs | ICP scoring | Contract 6 | Product & ICP Wizard | |
| CAP-005 | Specialist interview strict schema | ICP Specialist | Contract 9 | Product & ICP Wizard | |
| CAP-006 | Discovery outputs: candidates + provenance + stats | Run discovery | Contract 11 | Discovery Runs; Candidates | |
| CAP-007 | Explanation from stored signals | Candidate scoring | Contract 12 | Candidates | |
| CAP-008 | Email verification outputs | Verification | Contract 13 | Candidates; Leads | Exposure of “trigger verification” is [UNSPECIFIED] but status must appear. |
| CAP-009 | Approve candidates enforces verified + suppression | Approve gate | Contract 14 | Candidates | |
| CAP-010 | Draft message not auto-sent | Draft generation | Contract 17 | Sequence Builder | |
| CAP-011 | Launch campaign schedules jobs | Launch | Contract 18 | Campaign Overview; Sending | |
| CAP-012 | Send dispatch records outbound message | Send dispatch | Contract 20 | Sending (read-only outcomes) | Sending action itself is system-initiated post-launch. |
| CAP-013 | Auto-pause on bounce spike | Auto-pause | Contract 22 | Sending; Campaign Overview | |
| CAP-014 | Replies update lead + cancel future jobs (unspecified) | Reply ingestion | Contract 21 | Replies | Cancellation rule is [UNSPECIFIED]. |
| CAP-015 | Assisted non-email logging; no credentials | Assisted outreach logging | Contract 23 | Global/Non-surface | No explicit route defined; treated as non-surface. |

| CONTRACT-001 | OAuth state validation | Inbox connect | Contract 2 | Inbox | |
| CONTRACT-002 | URL fetch SSRF protections | Landing page ingestion | Contract 4 | Product & ICP Wizard | |
| CONTRACT-003 | ICP schema validation | ICP generation | Contract 5 | Product & ICP Wizard | |
| CONTRACT-004 | Gate classification GOOD/WARN/INSUFFICIENT | ICP scoring | Contract 6 | Product & ICP Wizard | |
| CONTRACT-005 | Explanation must reference stored signals only | Candidate scoring | Contract 12 | Candidates | |
| CONTRACT-006 | Approval requires suppression + verified policy | Approve gate | Contract 14 | Candidates | |
| CONTRACT-007 | Launch prerequisites validation | Launch | Contract 18 | Campaign Overview; Sending | |
| CONTRACT-008 | Send validation: not suppressed, verified, active, inbox usable | Send dispatch | Contract 20 | Sending | Enforcement at send time. |
| CONTRACT-009 | Auto-pause state transition Active→Paused | Auto-pause | Contract 22 | Sending; Campaign Overview | |
| CONTRACT-010 | No platform creds stored; no automated DM | Assisted outreach logging | Contract 23 | Global/Non-surface | |
| CONTRACT-011 | Constraint validation (ranges/windows) | Configure constraints | Contract 3 | Inbox | |

| HX-001 | Smallest complete next unit; hide advanced controls | Progressive disclosure | N/A | All routes | Applies to surfaces and primary actions globally. |
| HX-002 | Progressive disclosure for complexity | Progressive disclosure | N/A | All routes | |
| HX-003 | Limit option sets (2–3 primary + “continue anyway”) | Choice overload control | N/A | Product & ICP Wizard; other decision points | |
| HX-004 | >500ms shows in-progress state | Feedback/latency | N/A | All routes; especially long operations | |
| HX-005 | Actionable errors with next steps and save status | Errors | N/A | All routes | |
| HX-006 | Empty states instructional with best next action | Empty states | N/A | All routes | |
| HX-007 | Explicit confirmation before sending | Trust UX | N/A | Sending / Launch flow | Reinforced by UI-006 + ROUTE-009. |
| HX-008 | Recommendations include explanation; no unobserved facts | Trust UX | N/A | Candidates | Works with CONTRACT-005 + DOMAIN-019. |
| HX-009 | Expose provenance (source + timestamp) | Trust UX | N/A | Candidates; Discovery Runs | |
| HX-010 | Always show clear next step | Flow | N/A | Campaign Overview; all routes | |
| HX-011 | Multi-step flows resumable without data loss | Flow | N/A | Product & ICP Wizard | |
| HX-012 | Keyboard usable for primary workflows | Accessibility baseline | N/A | All routes | Presentation-level invariants cover focus etc. |

| UI-001 | Shell zones: nav/work/context | Shell zoning | N/A | All routes | |
| UI-002 | Preserve campaign context and operational state | Shell zoning | N/A | Campaign-scoped routes; Campaign Overview | |
| UI-003 | Operator-readable density | Density | N/A | List-heavy routes (Candidates/Leads/Runs/Replies) | |
| UI-004 | List items must include identifier/status/summary/action | List constraints | N/A | Candidates; Leads; Runs; Replies | |
| UI-005 | Bulk actions require explicit selection | Bulk constraints | N/A | Candidates; Leads | |
| UI-006 | High-risk confirmations must include consequence/reversibility | Confirmation pattern | N/A | Sending; Inbox disconnect; Suppressions | |
| UI-007 | Visible focus indicators | Accessibility invariant | N/A | All routes | |
| UI-008 | Don’t copy screenshot-driven layout | Design constraint | N/A | Global/Non-surface | Applies to entire UI implementation. |
| UI-009 | Don’t surface non-existent features | Design constraint | N/A | All routes | |

| ROUTE-001 | Global links must exist | Shell navigation | N/A | Global shell | |
| ROUTE-002 | Campaigns index primary CTA | Campaign creation | N/A | Campaigns Index | |
| ROUTE-003 | Campaign overview next-step module | Guided flow | N/A | Campaign Overview | |
| ROUTE-004 | Product & ICP wizard includes scoring/missing/Scenario A/B/continue | ICP pipeline | Contract 4,5,6,7,8,9 | Product & ICP Wizard | |
| ROUTE-005 | Sources registry list + directory pack selection | Sources management | Contract 10 | Sources Registry | |
| ROUTE-006 | Discovery runs primary action selects best recommended source | Run discovery | Contract 11 | Discovery Runs | |
| ROUTE-007 | Candidates approve → leads mandatory gate | Approve | Contract 14 | Candidates | |
| ROUTE-008 | Sequence builder drafts are draft-only | Draft gen | Contract 17 | Sequence Builder | |
| ROUTE-009 | Launch requires explicit confirmation | Launch | Contract 18 | Sending Operations / Activity | |
| ROUTE-010 | Replies empty state explains prerequisites | Replies visibility | Contract 21 | Replies Inbox | |

---

## UNMAPPED_REQUIREMENTS
None.

---
