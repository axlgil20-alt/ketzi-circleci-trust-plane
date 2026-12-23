# Dedicated CircleCI Event Bridge Recovery Task Contract

Status: architecture specification only — not deployed, not enabled, and not an authorization to execute.

## Security invariants

- Target KETZI repository remains `ketzi-ai-studio/New-new-import.`, branch `main`.
- The eight existing robots, `robots/registry.json`, Android production code, Supabase production business data, and the generic factory queue/dispatcher remain untouched.
- Budget ceiling is exactly USD 0.00. Paid fallback, cards, auto-refill, and paid model/provider usage are prohibited.
- Recovery execution remains disabled until every gate in this document is implemented and independently reviewed.
- No secret, token, raw webhook payload, or user credential is stored in GitHub documentation or task catalog fields.

## Live baseline observed

- `circleci-event-bridge` is ACTIVE at version 7. It validates CircleCI's raw-body HMAC-SHA256 v1 signature, exact project identity, event type, and event shape; it stores normalized events with event-ID idempotency and quarantines same-ID/different-digest collisions.
- The bridge explicitly returns `automation_triggered: false`. It does not invoke Commander, enqueue a task, or dispatch work.
- Required runtime configuration includes `CIRCLECI_WEBHOOK_SIGNING_SECRET`, `CIRCLECI_EXPECTED_PROJECT_SLUG`, `SUPABASE_URL`, and a server-side Supabase credential. Secret presence/validity and an actual CircleCI delivery are not established by this source inspection.
- `ci_pipeline_events`, `ci_recovery_proposals`, `ci_recovery_approval_receipts`, `ci_recovery_verification_attestations`, `ci_webhook_delivery_conflicts`, and `private.ci_recovery_execution_tasks` exist. All six have RLS and FORCE RLS enabled.
- The isolated execution ledger is protected by constraints for zero cost, no paid fallback, short execution expiry, bounded attempts, unique proposal/attestation/idempotency bindings, and legal state transitions. Direct table grants observed are only for `postgres`.
- The private repository task catalog has eight existing entries and no dedicated Event Bridge recovery task. Existing tasks must not be repurposed.
- No dedicated OIDC verifier, proposal-creation RPC, attestation-writer RPC, atomic authorization RPC, recovery claim RPC, or recovery worker was found in the inspected inventory.
- The existing `ketzi_factory_await_approval` function updates only `public.ketzi_factory_tasks`; it is not a recovery approval primitive and must not be reused.
- The existing generic dispatcher remains separately allowlisted to its two existing task IDs. Recovery must never be routed through `ketzi_factory_tasks`, `ketzi_factory_enqueue`, or `ketzi-circleci-dispatch`.

## Recovery task catalog contract

A future catalog addition must be a new, separately reviewed entry in `robots/tasks/catalog.json`. It is not defined or registered by this document. It must not change any existing robot definition.

The new entry must follow the repository's existing task schema and include:

- One immutable `task_id`, `task_domain`, objective, status, priority, and role binding to Builder.
- A literal, minimal `allowed_paths` list reviewed against the exact failing CircleCI job and its repository. No glob, directory-wide wildcard, generated path, or caller-supplied path is permitted.
- A literal `protected_paths` list covering at minimum `robots/**`, `robots/registry.json`, Android production code, financial precision/money logic, Supabase production migrations/functions/data, secrets/configuration, and all files outside the allowlist.
- Explicit acceptance criteria, maximum context/patch/output bounds, and a strict changed-file ceiling.
- `max_cost_usd: 0`; any paid fallback flag must be `false`.
- An explicit status and a human-reviewed activation decision. Blocked, paused, completed, or unrecognized tasks are ineligible.
- A catalog SHA-256 and independently computed path-allowlist SHA-256 pinned into every proposal and execution record.

Do not create a generic "fix anything" task. A task must correspond to one known job/defect class and one handler. If the defect requires a different path set or task domain, it requires a separately reviewed catalog entry.

## Eligibility and failure classification

Commander may create a proposal only from a persisted `job-completed` event when all of these are true:

1. HMAC-authenticated intake was persisted; event ID is unique and not quarantined.
2. Exact CircleCI project UUID and configured project slug match.
3. Event has a known exact job name from a versioned server-side allowlist. The stored `robot_role` is advisory only.
4. Job status is an allowed terminal failure state; success, canceled, unauthorized, stale, superseded, unknown, and contradictory events are ineligible.
5. Branch is exactly `main`; commit SHA is a complete 40-character SHA; event age is within a bounded review-time freshness policy.
6. The exact job maps to one active, reviewed catalog task and one implemented handler.
7. The catalog fingerprint, literal path allowlist fingerprint, task ID, role, project, workflow, job, event, and commit are bound into an immutable proposal.
8. Cost is exactly zero and paid fallback is disabled.

Failure policy:

| Failure class | Action |
| --- | --- |
| Transient CircleCI infrastructure failure | Bounded retry of the same immutable commit/configuration; no Builder patch |
| Deterministic code/build/test defect | Task-specific proposal; Builder only after independent approval |
| Credentials, authorization, billing, quota, or policy failure | Stop for human intervention; never rotate secrets or broaden permissions automatically |
| Canceled, unauthorized, stale, superseded, or successful run | Ignore; no retry and no proposal |
| Unknown, conflicting, or incomplete evidence | Quarantine or block; no proposal |

Retry and repair are separate capabilities. A retry cannot alter source, task parameters, configuration, or approval requirements. An ambiguous CircleCI trigger timeout must be reconciled by querying CircleCI before another non-idempotent POST.

## Independent approval and OIDC V3 verification

Use a two-job workflow design:

1. A CircleCI `approval` hold pauses the workflow for a human decision. The hold is not an executable job and cannot run verifier steps.
2. A separate downstream executable verifier job obtains its own CircleCI OIDC V3 token and calls the verifier service.

The verifier must validate the JWT signature against CircleCI's issuer metadata/JWKS and enforce exact issuer, audience, issued-at/expiry, key ID, organization UUID, project UUID, workflow UUID, run UUID, job UUID, pipeline-definition UUID, checkout source/ref, config source/ref, and `ssh-rerun=false`. V3's `pipeline-id` is the pipeline definition ID; `run-id` is the individual run UUID. Never substitute one for the other.

Using a server-side CircleCI API credential, the verifier must fetch the workflow's jobs and locate the exact approval job. It must require `type=approval`, `status=success`, exact workflow and approval-job IDs, and `approved_by` in a server-side human approver UUID allowlist. Repository push access alone is not sufficient authorization.

The verifier writes a short-lived, one-use attestation only through a narrow server-only RPC. The attestation binds the verified token/job/run/project/workflow identities, approval evidence digest, proposal, nonce digest, policy version, and expiry. Raw OIDC tokens are never stored.

## Atomic authorization and isolated execution

One database transaction must lock and re-check the event, proposal, attestation, catalog fingerprint, and approval receipt; enforce all identity/ref/SHA/status/expiry bindings; enforce zero cost and no paid fallback; append one immutable approval receipt; consume the proposal and attestation; and insert exactly one execution row into `private.ci_recovery_execution_tasks`.

The transaction must derive task ID, role, task domain, paths, and payload from server-side catalog data. It must reject caller-supplied task IDs, paths, shell commands, repository refs, and policy overrides.

A separate recovery worker with a distinct credential may claim only through a dedicated narrow claim RPC. It receives a fixed base SHA, immutable task payload, literal allowed-path list, bounded lease, short execution expiry, and bounded attempts. It cannot approve, publish, merge, or alter its own authorization. QA and Release Guardian remain independent required gates.

Use a durable outbox/idempotency record between authorization and external delivery. A database commit is the authorization truth; an HTTP request is only a delivery attempt. Reconcile ambiguous delivery by idempotency key before retrying. Do not share generic dispatcher credentials or queue state.

## Required implementation order

1. Review and register the dedicated catalog task with exact job mapping, handler, paths, limits, and acceptance criteria.
2. Implement a read-only Commander event reviewer and proposal-creation RPC. No dispatch.
3. Implement CircleCI OIDC V3 JWT verification and approval-job/approver validation.
4. Implement the one-use attestation writer RPC.
5. Implement the atomic authorization transaction and immutable receipt.
6. Implement isolated claim/worker/outbox with a distinct credential, still disabled by default.
7. Add QA and Release Guardian evidence gates and an operator-controlled enablement procedure.
8. Only after a separate explicit enablement decision, verify one controlled end-to-end delivery and one controlled approval path. Do not run repetitive test loops.

## Stage status

- Stage 1 — factory audit: complete as an architectural/source/database audit.
- Stage 2 — event ledger: complete; `ci_pipeline_events` exists with RLS/FORCE RLS.
- Stage 3 — webhook intake: implementation deployed (v7); end-to-end delivery and secret configuration remain unverified.
- Stage 4 — Commander review/authorization: incomplete; current integration is intake-only and the recovery task catalog entry is absent.
- Stage 5 — automatic deployment and controlled end-to-end verification: incomplete; no recovery verifier/worker deployment is present.

This document changes architecture documentation only. It does not enable recovery, alter Supabase, deploy code, modify the private KETZI repository, or change any robot.
