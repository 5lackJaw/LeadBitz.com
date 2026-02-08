AGENTS.md
---
# Agents

## Roles
### Doc AI (spec author)
- Produces canonical docs and requirement IDs.
- Must not invent requirements; unknowns are explicitly marked.

### Dev AI (implementation)
Hard rules:
1. Dev AI MUST implement exactly one unchecked task per PR.
2. Every PR description MUST include:
   - Task ID (from IMPLEMENTATION_PLAN.md)
   - Requirement IDs (e.g., SAFE-003, UI-006)
   - Capability IDs (CAP-###)
   - Route IDs (ROUTE-###)
3. Dev AI MUST NOT introduce any user-visible control or navigation that is not backed by capabilities and contracts.
   - Reference: UI-009, UI-008.

## Requirement integrity
- Never invent requirements.
- Never infer undocumented behavior.
- Never silently fill specification gaps.

If behavior is missing, mark exactly:
[UNSPECIFIED — REQUIRES PRODUCT DECISION]

## Definition of Done (per PR)
- Acceptance criteria met for the single task.
- Tests required by the task are added and pass.
- No requirement regressions:
  - Must preserve safety constraints (SAFE-* / COMP-*).
  - Must preserve keyboard-first operation where applicable (HX-012, UI-007).
- Update traceability:
  - Add a short note to SOFTWARE_DOCUMENTATION.md describing what changed, and link to the PR. (If SOFTWARE_DOCUMENTATION.md is not part of the current repo yet, create it as a stub with a changelog section.) [UNSPECIFIED — REQUIRES PRODUCT DECISION]

## Review checklist (must be included in PR)
- [ ] Requirement IDs referenced and satisfied
- [ ] Capability and route/surface referenced
- [ ] Loading/empty/error states implemented where relevant (HX-004, HX-006, HX-005)
- [ ] No screenshot-driven layout assumptions (UI-008)
- [ ] No fake buttons/features (UI-009)
- [ ] Explicit confirmation for sending-related actions (HX-007, UI-006)
