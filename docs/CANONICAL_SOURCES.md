CANONICAL_SOURCES.md
---
# Canonical Sources

This file defines the authoritative documents and their precedence for implementation decisions.

## Precedence order (highest to lowest)
1. REQUIREMENT_REGISTRY.md  
   - Stable IDs for traceability (INTENT-###, DOMAIN-###, CAP-###, CONTRACT-###, HX-###, UI-###, ROUTE-###, SAFE-###, COMP-###).
2. PRODUCT_INTENT.md  
   - Problem, value guarantees, safety guarantees, risk boundaries.
3. HUMAN_EXPERIENCE_PRINCIPLES.md  
   - Binding experience rules.
4. UI_PRESENTATION_RULES.md  
   - Binding shell/density/component/accessibility presentation constraints.
5. ROUTE_SURFACE_MAP.md  
   - Route-level surfaces, required states, navigation, primary actions.
6. DOMAIN_MODEL.md  
   - Entities, relationships, state machines, permissions, invariants.
7. INTERACTION_CONTRACTS.md  
   - Inputs/outputs/validation/state transitions/failure/security rules.
8. CAPABILITY_MAP.md  
   - Capability definitions and constraints.

## Rule for conflicts
- If two sources conflict, the higher-precedence source wins.
- If a conflict cannot be resolved without changing existing behavior, mark:
  [UNSPECIFIED — REQUIRES PRODUCT DECISION]
  and add the conflict to the PR description.

## Rule for gaps
- If implementation needs a detail not present in canonical sources:
  - Treat as [UNSPECIFIED — REQUIRES PRODUCT DECISION]
  - Choose the safest behavior that preserves SAFE-* constraints, but do not invent product requirements.
