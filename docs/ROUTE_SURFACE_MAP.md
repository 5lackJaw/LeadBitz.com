ROUTE_SURFACE_MAP.md
---
# Route Surface Map

This map binds routes to: (a) what is surfaced, (b) which capabilities are exposed, (c) which interaction contracts are invoked, and (d) required UI states and navigation. It must obey HUMAN_EXPERIENCE_PRINCIPLES and UI_PRESENTATION_RULES.

> Note: Exact route paths are not previously fixed in canonical docs in this session; where a path is not explicitly established, it is marked as [UNSPECIFIED — REQUIRES PRODUCT DECISION]. Route names below are therefore canonical; final URL structure is a product decision.

---

## Global navigation (persistent shell)
**Global links (must exist):**
- Campaigns
- Inbox
- Sources
- Candidates
- Leads
- Sequences
- Replies
- Suppressions
- Settings / Account [UNSPECIFIED — REQUIRES PRODUCT DECISION] (whether separate)

**Contextual links (when Campaign context is active):**
- Campaign Overview
- Product & ICP
- Discovery Runs
- Candidates (filtered to campaign)
- Leads (filtered to campaign)
- Sequence
- Sending Activity [UNSPECIFIED — REQUIRES PRODUCT DECISION] (if separate from campaign overview)
- Replies (filtered to campaign)

---

## Route: Campaigns Index
**Path:** [UNSPECIFIED — REQUIRES PRODUCT DECISION] (e.g., `/app/campaigns`)
**Surfaces**
- Campaign list (name, status, last activity summary [UNSPECIFIED], warnings indicator)
- “Next step” per campaign (resume link if wizard incomplete; otherwise primary next action)

**Capabilities exposed**
- Create campaign
- View campaign
- Change campaign status (pause/resume/complete) [UNSPECIFIED — REQUIRES PRODUCT DECISION] (whether allowed here)

**Contracts used**
- (Workspace initialization assumed already complete)
- Campaign creation: (not defined as its own contract; uses standard create mutation) [UNSPECIFIED — REQUIRES PRODUCT DECISION]
- Campaign status transitions: Contract 19 Launch campaign / pause/resume in Campaign model (pause/resume contract not explicitly defined) [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Required states**
- Loading: fetch campaigns
- Empty: no campaigns → primary action “Create campaign”
- Error: fetch fails → retry
- Permission: workspace scope enforced

**Navigation links**
- Global: all global links
- Contextual: none until a campaign is opened

**Primary actions (must obey HEP rules)**
- Create campaign (single clear CTA)
- Open campaign
- Resume (if incomplete flow exists)

---

## Route: Campaign Overview
**Path:** [UNSPECIFIED — REQUIRES PRODUCT DECISION] (e.g., `/app/campaigns/:id`)
**Surfaces**
- Campaign context header (name, status, blocking prerequisites summary)
- Next-step module (single best next action)
- Minimal operational snapshot:
  - ICP status (quality gate outcome)
  - Discovery status (last run)
  - Candidate/Lead counts (approved vs pending)
  - Sending state summary [UNSPECIFIED — REQUIRES PRODUCT DECISION]
  - Reply summary

**Capabilities exposed**
- Resume ICP flow
- Start discovery run
- Review candidates
- Approve leads
- Prepare sequence
- Launch/pause/resume campaign
- View replies (campaign-filtered)

**Contracts used**
- Contract 4 (Landing page ingestion) indirectly via ICP flow
- Contract 5/6/7/8/9 (ICP pipeline)
- Contract 11 (Run discovery)
- Contract 14 (Approve candidates → Leads)
- Contract 16/17 (Sequence + templates, Draft generation)
- Contract 18/19/20/21/22 (Launch, schedule, send, replies, auto-pause) as relevant

**Required states**
- Loading: fetch campaign + summary modules
- Empty:
  - No ICP yet → next step = “Create ICP”
  - No candidates yet → next step = “Run discovery”
  - No leads yet → next step = “Approve leads”
- Error: module-level errors must be isolated; global retry available
- Permission: workspace scope enforced
- Warning state: derived “needs attention” warnings (not a campaign status)

**Navigation links**
- Global: all global links
- Contextual: Product & ICP, Discovery Runs, Candidates, Leads, Sequence, Replies

**Primary actions**
- One primary action at a time, chosen by state:
  - Create/Improve ICP
  - Run discovery
  - Review candidates
  - Prepare sequence
  - Launch campaign

---

## Route: Product & ICP Wizard (Campaign-scoped)
**Path:** [UNSPECIFIED — REQUIRES PRODUCT DECISION] (e.g., `/app/campaigns/:id/icp`)
**Surfaces**
- Step-based flow with resume support (no UI specifics required beyond resumable multi-step)
- ProductProfile editor (website + user inputs)
- ICP output (read-only preview) + quality score + missing fields
- Decision point surfaces for Scenario A/B (template vs specialist vs continue anyway)

**Capabilities exposed**
- Landing page ingestion → ProductProfile (create/update)
- ICP generation (new version)
- ICP quality scoring + gating
- Archetype classification
- Apply template (if available)
- Specialist interview wizard
- Continue anyway (save website ICP despite low score)
- Export ICP (export-only) [UNSPECIFIED — REQUIRES PRODUCT DECISION] whether exposed here vs separate export route

**Contracts used**
- Contract 4 (Landing page ingestion)
- Contract 5 (ICP generation)
- Contract 6 (ICP scoring)
- Contract 7 (Archetype classification)
- Contract 8 (Apply template)
- Contract 9 (Specialist interview)
- Contract 24 (Export ICP/templates) if exposed here

**Required states**
- Loading: fetch existing ProductProfile/ICP versions
- Empty:
  - No ProductProfile yet → requires URL input
  - No ICP yet → requires “Generate ICP”
- Error:
  - URL fetch error (actionable)
  - AI generation error (retry; preserve prior versions)
- Permission: workspace scope
- Resume: must restore last completed step and unsaved inputs [UNSPECIFIED — REQUIRES PRODUCT DECISION] (exact persistence granularity)

**Navigation links**
- Global: all global links
- Contextual: Back to Campaign Overview; Candidates/Leads/Sequence
- Must preserve campaign context

**Primary actions**
- One primary action per step:
  - Ingest URL
  - Generate ICP
  - Improve ICP (recommended when gated)
  - Apply template / Start specialist interview
  - Continue anyway

---

## Route: Sources Registry
**Path:** [UNSPECIFIED — REQUIRES PRODUCT DECISION] (e.g., `/app/sources`)
**Surfaces**
- Source list with enable/disable status
- Source configuration surfaces (per source)
- Directory pack selection (one vertical pack for MVP plus future packs) [UNSPECIFIED — REQUIRES PRODUCT DECISION] (how packs are represented)

**Capabilities exposed**
- Register/enable/disable sources
- Configure sources (as applicable)
- Import entry points (CSV, Sales Nav export, CRM export) as sources

**Contracts used**
- Contract 10 (Register/enable discovery sources)

**Required states**
- Loading: fetch sources
- Empty: none (sources exist as defaults) [UNSPECIFIED — REQUIRES PRODUCT DECISION]
- Error: config persistence error
- Permission: workspace scope

**Navigation links**
- Global: all global links
- Contextual: none

**Primary actions**
- Enable/disable a source
- Configure a source
- Start an import (if implemented as source config/action)

---

## Route: Discovery Runs (Campaign-scoped)
**Path:** [UNSPECIFIED — REQUIRES PRODUCT DECISION] (e.g., `/app/campaigns/:id/discovery`)
**Surfaces**
- Run history (status, source, started/finished, result counts)
- Run creation surface (choose enabled source + params)
- Run detail summary (what was processed; outcomes)

**Capabilities exposed**
- Run discovery
- View run outputs (link to Candidates filtered by run)
- Cancel run [UNSPECIFIED — REQUIRES PRODUCT DECISION] (whether supported)

**Contracts used**
- Contract 11 (Run discovery)
- Contract 12 (Candidate scoring) if scoring is asynchronous and run-triggered [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Required states**
- Loading: fetch runs
- Empty: no runs → primary action “Run discovery”
- Error: run failed/partial must be visible with retry path
- Permission: workspace scope

**Navigation links**
- Global: all global links
- Contextual: Campaign Overview, Candidates (campaign-filtered)

**Primary actions**
- Run discovery (single best recommended source if multiple)
- View candidates from a run

---

## Route: Candidates (Global)
**Path:** [UNSPECIFIED — REQUIRES PRODUCT DECISION] (e.g., `/app/candidates`)
**Surfaces**
- Candidate list with provenance, match score, explanation summary, verification status, candidate status
- Filters:
  - by campaign
  - by source
  - by status
  - by score threshold [UNSPECIFIED — REQUIRES PRODUCT DECISION] (exact filter set)

**Capabilities exposed**
- Review candidates
- Trigger verification (batch) [UNSPECIFIED — REQUIRES PRODUCT DECISION] (auto vs manual)
- Approve → Leads (mandatory gate)
- Reject
- Suppress (create suppression)

**Contracts used**
- Contract 12 (Candidate scoring + explanation) if on-demand [UNSPECIFIED]
- Contract 13 (Email verification) if exposed
- Contract 14 (Approve candidates → Leads)
- Contract 15 (Manage suppressions)

**Required states**
- Loading: fetch candidates
- Empty: no candidates → next step link to run discovery
- Error: list fetch failure; verification failure
- Permission: workspace scope

**Navigation links**
- Global: all global links
- Contextual: if filtered to campaign, link back to Campaign Overview

**Primary actions**
- Approve selected candidates (bulk action must require explicit selection)
- Reject selected candidates
- Suppress selected

---

## Route: Candidates (Campaign-scoped)
**Path:** [UNSPECIFIED — REQUIRES PRODUCT DECISION] (e.g., `/app/campaigns/:id/candidates`)
**Surfaces**
- Same as Candidates Global, pre-filtered to campaign
- Run filter shortcuts (by last run)

**Capabilities exposed**
- Same as Candidates Global

**Contracts used**
- Same as Candidates Global

**Required states**
- Same as Candidates Global

**Navigation links**
- Global + contextual campaign links

**Primary actions**
- Approve (recommended next step post-discovery)

---

## Route: Leads (Global)
**Path:** [UNSPECIFIED — REQUIRES PRODUCT DECISION] (e.g., `/app/leads`)
**Surfaces**
- Lead list with eligibility indicators (verified/suppressed/in-sequence/replied)
- Campaign filter
- Export leads [UNSPECIFIED — REQUIRES PRODUCT DECISION] (if supported)

**Capabilities exposed**
- View leads
- Suppress lead
- Manage sequencing eligibility [UNSPECIFIED — REQUIRES PRODUCT DECISION] (manual pause per lead)

**Contracts used**
- Contract 15 (Manage suppressions)
- Contract 16/19/20 (Sequence + scheduling relationships) depending on exposed controls [UNSPECIFIED]

**Required states**
- Loading
- Empty: no leads → next step link to Candidates approval
- Error
- Permission

**Navigation links**
- Global links

**Primary actions**
- Suppress
- Navigate to Sequence preparation / Campaign launch (contextual)

---

## Route: Sequence Builder (Campaign-scoped)
**Path:** [UNSPECIFIED — REQUIRES PRODUCT DECISION] (e.g., `/app/campaigns/:id/sequence`)
**Surfaces**
- Sequence definition (steps, delays, templates)
- Messaging rules (free-text)
- Draft preview generation surface (per lead or sample lead) [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Capabilities exposed**
- Create/modify sequence + templates
- Generate message drafts (AI-assisted, draft-only)
- Validate readiness for launch (prerequisites summary)

**Contracts used**
- Contract 16 (Create/modify sequence + templates)
- Contract 17 (Generate message drafts)

**Required states**
- Loading: fetch sequence/templates
- Empty: no sequence → primary action “Create sequence”
- Error: validation errors; persistence errors; AI draft errors
- Permission: workspace scope

**Navigation links**
- Global + contextual campaign links

**Primary actions**
- Save sequence changes
- Generate draft (must never imply sending)
- Go to Launch (only when prerequisites met)

---

## Route: Sending Operations / Activity (Campaign-scoped)
**Path:** [UNSPECIFIED — REQUIRES PRODUCT DECISION] (e.g., `/app/campaigns/:id/sending`)
**Surfaces**
- Scheduled sends (queue summary)
- Recent sends outcomes (sent/failed)
- Constraints snapshot (caps/windows/ramp)
- Auto-pause reason summary when paused (bounce spike)

**Capabilities exposed**
- Launch campaign
- Pause campaign
- Resume campaign
- Cancel scheduled jobs [UNSPECIFIED — REQUIRES PRODUCT DECISION] (granularity)

**Contracts used**
- Contract 18 (Launch campaign)
- Contract 19 (Schedule send jobs)
- Contract 20 (Send email dispatch) (read-only outcomes here)
- Contract 22 (Auto-pause on bounce spike) (read-only reason)
- Pause/resume contract not explicitly defined [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Required states**
- Loading: fetch queue/outcomes
- Empty:
  - Draft campaign → show prerequisites and next step
  - Active but no jobs → indicate why (caps, no eligible leads)
- Error: provider errors surfaced as actionable
- Permission: workspace scope

**Navigation links**
- Global + contextual campaign links

**Primary actions**
- Launch (only when ready; must require explicit confirmation)
- Pause / Resume (single primary based on current state)

---

## Route: Replies Inbox (Global)
**Path:** [UNSPECIFIED — REQUIRES PRODUCT DECISION] (e.g., `/app/replies`)
**Surfaces**
- Thread list (campaign, lead, status)
- Triage state (needs triage vs handled)
- Reply drafting (draft-only)

**Capabilities exposed**
- Reply ingestion visibility
- Mark thread status (triaged/closed) [UNSPECIFIED — REQUIRES PRODUCT DECISION]
- Draft reply (AI-assisted draft-only) [UNSPECIFIED — REQUIRES PRODUCT DECISION] (capability exists conceptually but contract not defined)
- Stop-on-reply enforcement visibility [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Contracts used**
- Contract 21 (Reply ingestion + threading)
- AI reply drafting contract not defined [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Required states**
- Loading: fetch threads
- Empty: none yet → explain how replies appear (requires connected inbox + sent messages)
- Error: sync failure, thread matching issues
- Permission: workspace scope

**Navigation links**
- Global links
- Contextual: if filtered to campaign, link to Campaign Overview

**Primary actions**
- Open thread
- Mark triage state
- Draft reply (must not auto-send unless separate explicit send action exists [UNSPECIFIED])

---

## Route: Suppressions (Global)
**Path:** [UNSPECIFIED — REQUIRES PRODUCT DECISION] (e.g., `/app/suppressions`)
**Surfaces**
- Suppression list (email/domain, reason, timestamp)
- Add suppression
- Remove suppression [UNSPECIFIED — REQUIRES PRODUCT DECISION] (whether allowed and when)

**Capabilities exposed**
- Create suppression
- View enforcement scope
- Remove suppression (if allowed)

**Contracts used**
- Contract 15 (Manage suppressions)

**Required states**
- Loading
- Empty: no suppressions → explain purpose + link to safety rules
- Error
- Permission

**Navigation links**
- Global links

**Primary actions**
- Add suppression (single CTA)

---

## Route: Inbox (Global)
**Path:** [UNSPECIFIED — REQUIRES PRODUCT DECISION] (e.g., `/app/inbox`)
**Surfaces**
- Connected inbox list (Gmail/M365)
- Connection status indicators (connected / needs reconnect [UNSPECIFIED])
- Constraint configuration surface

**Capabilities exposed**
- Connect inbox
- Reconnect inbox
- Configure constraints
- Disconnect inbox [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Contracts used**
- Contract 2 (Inbox connection OAuth complete)
- Contract 3 (Configure constraints)
- Disconnect contract not defined [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Required states**
- Loading
- Empty: no inbox connected → primary action “Connect inbox”
- Error: OAuth failures; token refresh failures; config persistence failures
- Permission

**Navigation links**
- Global links

**Primary actions**
- Connect inbox (single CTA)
- Reconnect (if needed)

---

## Route: Settings / Account
**Path:** [UNSPECIFIED — REQUIRES PRODUCT DECISION] (e.g., `/app/settings`)
**Surfaces**
- Minimal account/workspace settings
- Export area for ICP/templates [UNSPECIFIED — REQUIRES PRODUCT DECISION] (location)
- Compliance attestations summary [UNSPECIFIED — REQUIRES PRODUCT DECISION] (where stored)
- Audit visibility is internal-only (no UI required)

**Capabilities exposed**
- Export ICP/templates (export-only)
- Manage account/workspace settings [UNSPECIFIED]

**Contracts used**
- Contract 24 (Export ICP/templates)

**Required states**
- Loading
- Empty: n/a
- Error: export failure
- Permission

**Navigation links**
- Global links

**Primary actions**
- Export (explicit, non-destructive)

---

## Route: Imports (if separated from Sources)
**Path:** [UNSPECIFIED — REQUIRES PRODUCT DECISION]
**Surfaces**
- Import types: CSV, Sales Nav export, CRM export
- Import history with outcomes

**Capabilities exposed**
- Import as a discovery source producing candidates/leads [UNSPECIFIED — REQUIRES PRODUCT DECISION] (whether imports create candidates first or leads directly)

**Contracts used**
- Contract 10 (Register/enable sources) (import sources)
- Contract 11 (Run discovery) or separate import ingestion contract [UNSPECIFIED — REQUIRES PRODUCT DECISION]

**Required states**
- Loading
- Empty: no imports → explain formats
- Error: parse errors; validation errors
- Permission

**Navigation links**
- Global links
- Contextual: optionally link back to campaign

**Primary actions**
- Start import (single best option; others behind secondary actions)

---
