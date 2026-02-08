SOFTWARE_OPERATIONS.md
---
# Software Operations

This file defines operational expectations: reliability, safety, and runbooks. It does not add new product requirements.

## Environments
- Local development
- Preview (per-PR)
- Production

(Exact hosting/runtime details are [UNSPECIFIED — REQUIRES PRODUCT DECISION].)

## Observability baseline
- Structured logs required for:
  - OAuth connect/reconnect failures (CONTRACT-001)
  - URL ingestion failures (CAP-003 / CONTRACT-002)
  - Discovery run lifecycle (CAP-006)
  - Send pipeline outcomes (CAP-012)
  - Reply ingestion outcomes (CAP-014)
  - Auto-pause triggers (CAP-013 / CONTRACT-009)
- Logs MUST NOT include secrets/tokens (CAP-002) or raw provider credentials (CONTRACT-010).

## Safety monitoring
- Track and alert on:
  - Hard bounce spike events leading to auto-pause (CAP-013)
  - Verification override usage (SAFE-003) [UNSPECIFIED — REQUIRES PRODUCT DECISION] (how to measure)
  - Suppression enforcement failures (DOMAIN-016)

## Operational runbooks

### RB-1 OAuth connect failures
- Symptoms: user cannot connect inbox, provider errors.
- Check:
  - CSRF/state validation failures (CONTRACT-001)
  - Missing scopes
  - Token exchange error logs (redacted)
- Action:
  - Re-initiate OAuth flow
  - If persistent, rotate app credentials and confirm redirect URI config.

### RB-2 URL ingestion failures
- Symptoms: ingestion fails for valid URLs.
- Check:
  - SSRF blocks (private IP)
  - timeouts/content size limits (CAP-003)
  - upstream DNS/network
- Action:
  - If SSRF false positive, adjust allow/deny rules only with product/security sign-off.

### RB-3 Discovery run failures
- Symptoms: runs fail/partial.
- Check:
  - Source adapter parsing errors
  - Rate limits
  - Source configuration validity (CAPABILITY_MAP source enable)
- Action:
  - Mark run partial/failed explicitly; provide retry.
  - Patch adapter normalization; preserve provenance (DOMAIN-018).

### RB-4 Sending failures
- Symptoms: send jobs failing or not scheduling.
- Check:
  - Caps/windows/ramp constraints (SAFE-005 / CONTRACT-011)
  - Suppression blocks (DOMAIN-016)
  - Verification blocks (SAFE-003 / DOMAIN-017)
  - Inbox token validity (CAP-001)
- Action:
  - Fix root cause; do not bypass safety constraints without explicit decision.

### RB-5 Auto-pause triggers
- Symptoms: campaign paused automatically.
- Check:
  - Bounce events and threshold evaluation (CONTRACT-009)
- Action:
  - Investigate bounce source (bad list, verification issues).
  - Resume only after corrective action.

## Security operations
- Token/secret handling:
  - Never log secrets/tokens (CAP-002).
  - Rotate credentials on suspected leakage.
- Rate limiting:
  - Apply per-workspace limits on expensive operations (ingestion, discovery, AI generation).
  - Exact limits are [UNSPECIFIED — REQUIRES PRODUCT DECISION].

## Data retention
- Message content retention policy is [UNSPECIFIED — REQUIRES PRODUCT DECISION].
- Minimum requirement: store only what’s needed for operations and reply handling; avoid unnecessary metadata (consistent with COMP-002 boundary).
