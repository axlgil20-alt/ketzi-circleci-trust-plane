# Recovery Authorization Contract

Design contract only. This document does not enable autonomous recovery.

## Event eligibility

Verify HMAC-SHA256 over the exact raw request body before parsing. Store normalized metadata and digest; enforce unique event ID. A candidate must be a recognized failed/error/canceled/unauthorized job event from the expected CircleCI project, on checkout branch `main`, with an independently verified 40-character SHA and known role compatible with an approved catalog task. Workflow-level events alone are not enough to identify a repair task.

## Immutable proposal

Bind exactly one event to proposal UUID, event ID, idempotency key, CircleCI project/pipeline/workflow/job IDs, exact branch/SHA, approved task ID/domain, task-catalog SHA-256 fingerprint, exact allowlisted/protected paths, USD 0 cost ceiling, paid fallback false, evidence digest, creation and expiry. Never accept free-form commands, prompts, paths, task IDs, or SHAs as authorization instructions from webhook or pipeline parameters.

## Human approval

Use an approval job in the same workflow. The privileged downstream job independently queries CircleCI workflow/job API and verifies approval job type, success status, workflow/project binding, approver identity, and timestamp. Record workflow ID, approval job ID, approver ID, and time. Do not attach privileged contexts to the hold job; restrict the downstream job.

An expired approval is terminal for that task attempt. It must never transition itself back to `pending` or become claimable because the source SHA still matches. A fresh proposal and a new explicit human approval are required.

## OIDC V3

Use `CIRCLE_OIDC_TOKEN_V3`; verify JWT signature against CircleCI issuer/JWKS, not merely decode it. Validate exact issuer, audience, organization/project, expiry/issued-at, and claims:

- `oidc.circleci.com/checkout-source` = `github.com/ketzi-ai-studio/New-new-import.`
- `oidc.circleci.com/checkout-ref` = `refs/heads/main`
- `oidc.circleci.com/config-source` = `github.com/axlgil20-alt/ketzi-circleci-trust-plane`
- `oidc.circleci.com/config-ref` = `refs/heads/main`

V3 subject segments are colon-separated and must not be parsed as V2. Reject absent/unknown claims. Verify the actual project is GitHub App-based: GitHub OAuth pipelines require config and checkout in the same repository, while GitHub App supports separate config source. Prefer no private checkout in privileged jobs; retrieve metadata read-only and treat it as data.

## Atomic authorization

One DB transaction locks the proposal and rechecks event eligibility/unconsumed state, proposal expiry/unused state, exact source project/branch/SHA, catalog fingerprint, task approval/domain/role, exact paths/protected paths, USD 0/no paid fallback, valid OIDC identity and approval evidence, and absence of prior receipt/queue task. Then insert immutable approval receipt and enqueue exactly one task. Unique constraints enforce one-time use. Retries return the same outcome or fail closed.

## Dispatcher

Accept only proposal UUID; load authoritative fields from DB. Use closed task allowlist. Never accept caller-supplied commands, prompts, paths, task IDs, roles, or SHAs. Do not call generic factory enqueue directly from event triage.

## Failure behavior and implementation gap

Any missing/mismatched claim, unknown role/task, expired proposal, stale SHA, changed catalog, failed approval, duplicate, timeout, or uncertain result means blocked/manual review. No automatic retry, Builder assignment, or autonomous execution on ambiguous outcomes.

Current Event Bridge is intake-only and Commander review is triage-only. Proposal table, approval-verification path, atomic approval/enqueue RPC, and proposal-bound dispatcher are not implemented. Do not widen the existing closed dispatcher map with arbitrary repair tasks.

The existing `ketzi_factory_claim` routine has been hardened so expired `awaiting_approval` tasks become terminal `failed` records with an explicit expiry reason. That change does not create a new approval path or authorize any task.
