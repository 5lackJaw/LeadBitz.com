HUMAN_EXPERIENCE_PRINCIPLES.md
---
# Human Experience Principles (Binding Rules)

## 1) Cognitive load + progressive disclosure rules
1. The system MUST present work in the smallest complete next unit, and MUST NOT expose advanced controls until the prerequisite context exists.
2. The system MUST use progressive disclosure for complexity:
   - Initial surfaces MUST focus on: (a) defining target (product + ICP), (b) discovering candidates, (c) approving leads, (d) preparing outreach, (e) operating replies.
   - Advanced configuration (custom rules, source packs, enrichment controls) MUST be hidden behind an explicit “advanced” affordance unless already required by the user’s current task.
3. The system MUST prevent “choice overload” by limiting initial option sets:
   - When multiple paths exist (e.g., ICP improvement), the system MUST present at most 2–3 primary actions and one explicit “continue anyway” option.
4. The system MUST minimize required user input:
   - The system MUST prefill from known data and MUST only ask for information required to progress.
5. The system MUST make “quality gating” comprehensible:
   - When quality is insufficient, the system MUST present a short, prioritized list of missing fields and MUST provide a single recommended path to resolve them.
6. The system MUST avoid ambiguous terminology:
   - Key terms (ICP, Candidate, Lead, Sequence, Suppression) MUST be used consistently and MUST not be renamed across screens.

## 2) Feedback/latency rules (loading, success, error, empty states)
1. Any operation that can take longer than ~500ms MUST show an explicit in-progress state. The in-progress state MUST persist until completion or failure.
2. For long-running operations (e.g., discovery runs, ingestion, AI generation), the system MUST:
   - show current status (queued/running/completed/failed/partial) if available,
   - show what is being processed (e.g., which source or which step),
   - and MUST allow safe cancellation when cancellation is supported. If cancellation is not supported, it MUST be labeled as such. [UNSPECIFIED — REQUIRES PRODUCT DECISION]
3. Success feedback MUST be specific:
   - It MUST identify what changed (e.g., “ICP version created,” “Candidates added,” “Leads approved”).
4. Error feedback MUST be actionable:
   - It MUST state what failed, what the user can do next, and whether data was saved.
5. Empty states MUST be instructional, not blank:
   - They MUST state why the state is empty and provide the single best next action.
6. The system MUST avoid silent failure:
   - Failures MUST always surface to the user with a durable, dismissible message and a way to retry where possible.

## 3) Trust UX rules (confirmations, reversibility, transparency)
1. The system MUST require explicit user confirmation before any action that results in outreach being sent.
2. The system MUST be transparent about why a recommendation exists:
   - Any shortlist recommendation MUST include an explanation derived from stored signals (“why this matches”) and MUST NOT claim unobserved facts.
3. The system MUST be transparent about data provenance:
   - For each Candidate/Lead, the system MUST expose where it came from and when it was collected (source + timestamp).
4. The system MUST enforce reversibility for common mistakes:
   - Approvals/rejections MUST be reversible until outreach has been scheduled or sent. If not reversible, the system MUST warn before the action and explain why. [UNSPECIFIED — REQUIRES PRODUCT DECISION]
5. The system MUST use confirmations for destructive and high-risk actions:
   - Disconnecting an inbox, overriding verified-only sending, and mass-suppressing contacts MUST require explicit confirmation and MUST summarize the consequence.
6. The system MUST preserve user agency when quality is insufficient:
   - “Continue anyway” MUST always be available for ICP gating, but MUST clearly state the risk of reduced targeting quality.

## 4) Flow + navigation rules (minimize context switching, show next step)
1. The system MUST always present a clear next step:
   - After completing any major task (ingestion, ICP creation, discovery run completion, approvals), the system MUST present the single best next action and any blocking prerequisites.
2. The system MUST minimize context switching:
   - Work required to complete a flow MUST be co-located; if navigation is required, the system MUST preserve state and return the user to the point they left.
3. The system MUST support “resume” behavior:
   - Any multi-step flow (ICP creation/improvement, discovery setup, sequence preparation) MUST be resumable without data loss.
4. The system MUST keep campaign context stable:
   - When working within a campaign, the system MUST keep the current campaign as the primary context and MUST not require re-selection across steps.
5. The system MUST reflect operational status continuously:
   - When outreach is active or paused, the system MUST surface the current operational state and any blocking warnings without requiring the user to hunt for them.
6. The system MUST avoid dead ends:
   - Every state MUST provide an onward path: create ICP, improve ICP, run discovery, approve leads, prepare outreach, operate replies.

## 5) Accessibility baseline principles (keyboard-first, focus, error messaging)
1. The system MUST be fully usable by keyboard alone for all primary workflows.
2. Focus management MUST be explicit:
   - After navigation, dialogs, or dynamic content updates, focus MUST move to the most relevant interactive element or heading.
3. Error messages MUST be programmatically associated with the inputs they relate to and MUST be readable by assistive technologies.
4. Validation MUST be timely and clear:
   - Inline validation MUST occur on submit at minimum; when possible, it MUST occur on blur without being noisy.
5. Interactive elements MUST expose accessible names and roles and MUST not rely on color alone to convey meaning.
6. Any time-based or auto-updating content (e.g., run status) MUST be accessible:
   - Updates MUST be announced in a non-disruptive way and MUST not steal focus.
