UI_PRESENTATION_RULES.md
---
# UI Presentation Rules (Binding)

These rules constrain how the product intent and human experience principles are presented visually and structurally. They do not define domain logic.

## 1) Shell zoning
1. The application MUST present a stable, persistent shell with exactly these zones:
   - **Primary navigation zone**: persistent access to major sections.
   - **Primary work zone**: the main content area where tasks are performed.
   - **Context zone**: a bounded area for the current campaign context, status, and next step (may be a side panel, header band, or inline module).
2. The shell MUST preserve campaign context:
   - When the user is operating within a campaign, the shell MUST continuously indicate the active campaign and its operational state (Draft/Active/Paused/Completed) without requiring navigation to discover it.
3. The shell MUST support resumable flows:
   - If the user leaves a multi-step process, the shell MUST provide a stable way to resume from where they left off.
4. The shell MUST avoid “tool sprawl”:
   - The shell MUST NOT expose multiple parallel navigation systems that lead to the same destinations.

## 2) Density rules
1. Default density MUST be “operator readable”:
   - The system MUST prioritize scanability for lists (Candidates, Leads, Runs, Replies) and MUST avoid oversized whitespace that reduces information throughput.
2. The system MUST provide exactly one density mode in MVP. If density toggles are desired, they are [UNSPECIFIED — REQUIRES PRODUCT DECISION].
3. Tabular/list views MUST be optimized for decision-making:
   - Primary attributes MUST be visible without expansion (e.g., name/domain, score, status).
   - Secondary attributes MUST be available via progressive disclosure (expand row, details drawer, or secondary panel).
4. Long-form reading/editing (e.g., ICP, templates, draft messages) MUST use constrained line length and clear sectioning; it MUST NOT be presented as dense tables.

## 3) Component constraints
### 3.1 Lists (Candidates, Leads, Runs, Replies)
1. List items MUST provide:
   - Primary identifier (e.g., company domain or person name)
   - Current status
   - One-line summary of why it matters (e.g., score or key signal) derived from stored signals only
   - A clear primary action (e.g., approve/reject, open, reply)
2. Lists MUST support:
   - Sorting by at least one meaningful field (e.g., score, recency) unless [UNSPECIFIED — REQUIRES PRODUCT DECISION].
   - Filtering by at least one meaningful field (e.g., status) unless [UNSPECIFIED — REQUIRES PRODUCT DECISION].
3. Bulk actions MUST be visually and interactionally constrained:
   - Bulk actions MUST require explicit selection and MUST NOT be triggered by accidental scrolling/hover patterns.

### 3.2 Forms (Wizard steps, settings, rules)
1. Forms MUST be segmented into clear groups with headings.
2. Required inputs MUST be explicitly indicated and MUST be validated at submit at minimum.
3. Advanced settings MUST be hidden behind an explicit “Advanced” affordance unless already required by the current state.

### 3.3 Confirmation patterns
1. High-risk actions (send, launch, override verified-only, disconnect inbox, mass suppression) MUST use a confirmation surface that includes:
   - What will happen
   - What data/state will change
   - Whether it is reversible (and how)
2. Confirmation surfaces MUST require an explicit affirmative action and MUST NOT be dismissible by accidental clicks. Exact pattern is [UNSPECIFIED — REQUIRES PRODUCT DECISION].

### 3.4 Explainability surfaces (“Why this matches”)
1. Explanations MUST be presented as concise bullets and a compact breakdown.
2. Explanations MUST never claim facts that are not supported by stored provenance/signals.

### 3.5 Status surfaces (runs, sending, health)
1. Long-running operations MUST have a persistent status indicator that:
   - shows current state (in progress / completed / failed / partial)
   - indicates what is being processed (source, campaign, step)
2. Status indicators MUST not depend on color alone; they MUST include text labels.

## 4) Accessibility invariants (presentation-level)
1. All interactive elements MUST have visible focus indicators.
2. The UI MUST provide sufficient contrast between text and background. Exact contrast targets are [UNSPECIFIED — REQUIRES PRODUCT DECISION].
3. All controls MUST have accessible names that match visible labels.
4. Icon-only controls MUST have visible labels or accessible text equivalents.
5. Error messaging presentation MUST:
   - appear adjacent to the relevant input
   - include a short, specific description of the issue and the remedy
   - not rely on color alone
6. Motion/animation MUST be non-essential:
   - If animations exist, they MUST respect reduced-motion preferences.

## 5) Token usage rules
1. Colors, typography, spacing scale, and component tokens MUST be sourced from a single canonical token system. If no token system exists, it is [UNSPECIFIED — REQUIRES PRODUCT DECISION].
2. The UI MUST NOT introduce ad-hoc, one-off values for spacing, border radii, shadows, or colors outside the token system unless [UNSPECIFIED — REQUIRES PRODUCT DECISION].
3. Semantic tokens MUST exist for:
   - success, warning, danger, info
   - primary action vs secondary action
   - background/surface/elevated layers
   If semantic tokens are not defined, they are [UNSPECIFIED — REQUIRES PRODUCT DECISION].

## 6) Do / Don’t rules (no screenshot-driven layout)
### Do
1. DO derive layout from the product’s workflows and states:
   - target definition (product + ICP)
   - discovery runs and candidate review
   - lead approval and outreach preparation
   - sending operations and replies
2. DO keep campaign context continuously visible during campaign work.
3. DO keep “next step” discoverable after every major operation.

### Don’t
1. DON’T copy layout, navigation items, or screen structures from screenshots or reference wireframes that are not explicitly represented in the specs.
2. DON’T introduce redundant navigation rails (e.g., dual sidebars) that duplicate destinations.
3. DON’T surface features that do not exist in domain capabilities (no fake buttons, no placeholder features presented as real).
4. DON’T hide critical safety states (verified-only, suppression, pause conditions) behind deep settings.
