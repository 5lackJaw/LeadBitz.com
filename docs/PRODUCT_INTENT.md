PRODUCT_INTENT.md
---
## Problem
B2B teams and agencies waste time and harm deliverability because outbound is typically:
- Poorly targeted (weak ICPs derived from thin product info).
- Over-focused on sending volume instead of selection quality.
- Built on unreliable, high-risk lead sourcing practices.
- Operationally fragmented (many tools, unclear campaign state, weak reply workflow).

This product exists to turn a landing page into a controlled outbound system that builds a large candidate pool for ranking, then helps users contact fewer, better-fit leads safely.

## Users
- Small B2B teams doing outbound for their own product.
- Agencies/operators running outbound campaigns for clients (single-workspace per user in MVP).

## Value guarantees
- **ICP quality gating:** The system scores ICP completeness and routes users through improvement paths when the website is insufficient.
- **Quality over volume:** The system is designed to produce a large candidate pool for ranking, then recommend a small shortlist (huge pool → send less).
- **Operator control:** Users can edit product info, ICP, discovery rules, and messaging rules; messages are reviewable and user-approved before sending.
- **Explainability:** For recommended prospects, the system provides a minimal “why this matches” explanation (score breakdown + key reasons).

## Safety guarantees
- **No ToS-prohibited automation/scraping as a core workflow.**
- **Human-in-the-loop:** AI drafts and recommends; user approves before any send.
- **Verified-only by default:** Email sending defaults to verified emails only; override requires explicit user action.
- **Mandatory approval gate:** Candidates must be approved into Leads before outreach.
- **Deliverability-first constraints:** Sending caps, ramp schedules, send windows/quiet hours, and suppressions (unsubscribes/bounces/complaints/manual).
- **Tracking posture:** No open tracking by default.

## Non-goals
- “Scrape and DM everywhere” as a core product behavior.
- High-volume blasting as a product goal.
- Fully autonomous sending or replying without user review.
- Automated DMs on LinkedIn/Reddit/etc. in MVP (non-email channels are assisted/logged only).
- Multi-workspace + RBAC in MVP.
- Open tracking enabled by default.

## Success metrics
- ICP quality outcomes:
  - % of ICPs scoring ≥ 75 after user completes gating flow.
  - % of users who complete “Improve ICP” flow when prompted.
- Outreach quality outcomes:
  - Reply rate on sends (primary).
  - Hard bounce rate and complaint rate (safety leading indicators).
  - % of sends that are verified vs override.
- Funnel health:
  - Time from URL input → shortlist generated.
  - % of campaigns that reach “Active” state (vs stuck in Draft).
- Operational outcomes:
  - Median time-to-first-reply from campaign launch.
  - Time spent reviewing candidates per approved lead.

## Risk boundaries
- Lead sourcing:
  - Any source integration that requires prohibited automation or account circumvention is out of scope unless changed by [UNSPECIFIED — REQUIRES PRODUCT DECISION].
- Identity/contact data:
  - Personal OSINT scraping is out of scope unless changed by [UNSPECIFIED — REQUIRES PRODUCT DECISION].
- Non-email channels:
  - Automated DMs are out of scope for MVP unless changed by [UNSPECIFIED — REQUIRES PRODUCT DECISION].
- Deliverability enforcement:
  - Default verified-only, caps, ramp, and suppression enforcement cannot be disabled at workspace level unless changed by [UNSPECIFIED — REQUIRES PRODUCT DECISION].
- Compliance posture:
  - The product provides safety UX and attestations but does not provide legal advice; expanding into compliance advisory is [UNSPECIFIED — REQUIRES PRODUCT DECISION].
