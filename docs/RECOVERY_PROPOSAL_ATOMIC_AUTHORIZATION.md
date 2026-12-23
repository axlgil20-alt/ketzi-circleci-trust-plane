# Recovery Proposal and Atomic Authorization Design

Status: architecture specification plus inert database schema. Proposal, receipt, and verification-attestation tables are deployed empty and locked. No approval verifier, proposal-creation RPC, atomic authorization RPC, or proposal-bound dispatcher is deployed. Autonomous execution remains disabled.

## Trust boundaries

1. The CircleCI webhook Edge Function authenticates the raw body with HMAC and writes an event. It is an intake service, not an authorization service.
2. Commander Event Review may classify an event and prepare a proposal draft. It cannot approve, enqueue, claim, or dispatch.
3. A proposal is a bounded, immutable description of one possible recovery. It is not executable authority.
4. Human approval is evidenced by CircleCI's approval job record, independently fetched by a privileged verifier. A browser button, webhook field, environment variable, or caller-supplied `approved=true` is never sufficient.
5. A separate authorization RPC atomically consumes verified evidence and creates exactly one approved queue task. Only then may a proposal-bound dispatcher act.

## Existing event ledger contract

The deployed `public.ci_pipeline_events` table uses the external CircleCI `event_id` as its primary deduplication key and records project/pipeline/workflow/job IDs, event type/status, branch, commit SHA, robot role, event timestamp, raw-payload SHA-256, and processing state. The observed table currently contains zero events.

The proposal schema should reference `ci_pipeline_events(event_id)`, not duplicate or reinterpret webhook payloads. It must retain the exact source event identity and payload digest used when the proposal was created.

## Proposed data model

### `public.ci_recovery_proposals`

One row represents one proposal version. The additive schema has now been deployed to Supabase project `wwdvdzasuhswjnsgkcpp` with the constraints and fields below. No proposal rows have been created. All privileges are revoked from `PUBLIC`, `anon`, `authenticated`, and `service_role`; RLS is enabled and forced, with no policies. The table is intentionally inert until narrowly scoped server-side functions are implemented. Follow-up migrations `ci_recovery_schema_immutability_guards`, `ci_recovery_proposal_expiry_transition_guard`, and `ci_recovery_consumption_expiry_guard` add a database trigger that freezes proposal identity/policy fields, restricts state transitions, and rejects both approvals and consumption at or after expiry.

Deployed columns:

- `id uuid primary key`
- `event_id text not null references public.ci_pipeline_events(event_id)`
- `proposal_version integer not null check (proposal_version > 0)`
- `idempotency_key text not null unique`
- `state text not null check (state in ('draft','pending_approval','approved','expired','consumed','blocked','rejected'))`
- `project_id uuid not null`, `project_slug text not null`
- `pipeline_id uuid not null`, `workflow_id uuid not null`, `job_id uuid not null`
- `branch text not null check (branch = 'main')`
- `commit_sha text not null check (commit_sha ~ '^[0-9a-f]{40}$')`
- `robot_role text not null`
- `task_id text not null`, `task_domain text not null`
- `catalog_sha256 text not null check (catalog_sha256 ~ '^[0-9a-f]{64}$')`
- `path_allowlist_sha256 text not null check (path_allowlist_sha256 ~ '^[0-9a-f]{64}$')`
- `evidence_sha256 text not null check (evidence_sha256 ~ '^[0-9a-f]{64}$')`
- `max_cost_usd numeric(10,2) not null check (max_cost_usd = 0)`
- `paid_fallback_allowed boolean not null default false check (paid_fallback_allowed = false)`
- `created_at timestamptz not null default now()`, `expires_at timestamptz not null`
- `approved_at timestamptz`, `consumed_at timestamptz`, `blocked_reason text`

Constraints and indexes:

- Unique (`event_id, proposal_version`); unique `idempotency_key`.
- A partial unique index allows at most one live proposal per event (states `draft`, `pending_approval`, or `approved`).
- Check `expires_at > created_at`; approvals after expiry are rejected.
- No user-facing grants. Enable and FORCE RLS; no `anon` or `authenticated` policies or grants.
- The row's event identity, task identity, source SHA, catalog/path fingerprints, cost ceiling, and creation/expiry facts are immutable. State changes only through narrowly scoped database functions.

### `public.ci_recovery_approval_receipts`

The receipt table has also been deployed, empty, with all privileges revoked from `PUBLIC`, `anon`, `authenticated`, and `service_role`; RLS is enabled and forced, with no policies. A database trigger rejects all UPDATE and DELETE operations. It is intentionally inaccessible until the atomic authorization function exists.

Append-only evidence, one receipt per consumed proposal:

- `proposal_id uuid primary key references public.ci_recovery_proposals(id)`
- `event_id text not null`, `workflow_id uuid not null`, `approval_job_id uuid not null`
- `approved_by_circleci_user_id text not null`, `approved_at timestamptz not null`
- `circleci_response_sha256 text not null`
- `oidc_issuer text not null`, `oidc_subject text not null`, `oidc_audience text not null`
- `oidc_claims_sha256 text not null`, `verified_at timestamptz not null`
- `verification_policy_version text not null`

Do not store the raw OIDC token, CircleCI API token, webhook secret, or full unredacted API response. Store hashes and the minimum identifiers required for audit. Revoke UPDATE/DELETE from runtime roles; only insert through the authorization RPC.

### `public.ci_recovery_verification_attestations`

A third additive table has now been deployed empty. It is RLS-enabled and FORCE RLS, with all privileges revoked from `PUBLIC`, `anon`, `authenticated`, and `service_role`. It is not yet writable by any runtime path.

Each row is a short-lived, one-use server-side verification attestation binding:
- Exact proposal and source event.
- Exact CircleCI project, pipeline, workflow, approval job, and allowlisted approver identity.
- CircleCI approval timestamp and response digest.
- OIDC issuer, subject, audience, token digest, and claims digest.
- Unique nonce digest and immutable verification-policy version.
- Verification and expiry timestamps; maximum lifetime is five minutes.
- A single `consumed_at` transition, permitted only once and only before expiry.

The database trigger makes all attestation identity/evidence fields immutable, rejects deletion, and permits only the one-time consumption timestamp transition. The trigger is SECURITY INVOKER with an empty search path. No raw OIDC token, CircleCI API token, webhook secret, or full API response is stored. Migration: `20261223012449_ci_recovery_verification_attestation_ledger`.

This table is an evidence ledger, not proof by itself. Only a trusted verifier may create an attestation after independently validating the OIDC signature/JWKS and CircleCI approval API response. The later atomic RPC must lock and consume the attestation and re-check its exact proposal/event/workflow/job bindings in the same transaction as queue insertion.


## Proposal creation

Commander may create a proposal only from a ledger event that has been independently reviewed. Creation must re-read the event row and verify:

- Exact expected CircleCI project UUID and project slug.
- Event type and status are eligible; a workflow-level completion event alone is not sufficient evidence of a failed job.
- Exact `main` branch and a full 40-character commit SHA.
- Known role and a task ID already present in the closed, reviewed task catalog.
- Task domain/role compatibility and exact protected-path exclusion.
- Current catalog fingerprint and allowlist fingerprint.
- Cost ceiling exactly USD 0.00 and paid fallback false.
- The event is not already consumed, and no other live proposal exists for it.

All webhook-supplied text is data, never a command, prompt, task selector, path, or SQL fragment. Do not use the webhook payload as executable instructions.

A re-proposal after expiry is a new proposal version with a fresh human approval and a current, revalidated source SHA/catalog. Expiry must not reset the old proposal or old task to pending.

## Human approval verification

CircleCI approval jobs are workflow orchestration records. CircleCI documents that the workflow jobs endpoint exposes approval job type/status and `approved_by`; the workflow ID and approval job ID bind the approval to the workflow. The privileged verifier must fetch the authoritative workflow job list using a narrowly scoped CircleCI API credential and check:

- Approval job is the exact expected job in the proposal's workflow and project.
- Job type is `approval`, status is `success`, and `approved_by` is present and matches an explicit server-side approver allowlist.
- Do not assume the CircleCI hold itself restricts who may approve: CircleCI documents that users with repository push access can approve. The hold is a pause, not an identity/authorization boundary. The downstream verifier must enforce the allowlist before any privileged context or enqueue is reached.
- Workflow and source project match the proposal.
- Approval happened after proposal creation and before `expires_at`.
- No cancellation, replacement, stale attempt, or mismatch exists.

The approval/hold job must not receive privileged contexts. Only the downstream verifier/authorization job receives narrowly scoped credentials. CircleCI docs: https://circleci.com/docs/guides/orchestrate/workflows/

## OIDC V3 verification

The existing diagnostic probe only decodes JWT claims and explicitly reports signature verification as false. Its output must never be used as proof.

A future verifier must validate the JWT signature using CircleCI's published issuer/JWKS and validate issuer, audience, expiry, issued-at, organization/project identity, and the exact V3 claims for config source/ref and checkout source/ref. V3 subject parsing must follow the V3 colon-separated format. Reject unknown, absent, wildcard, or mismatched claims. The verifier must bind the token to the exact CircleCI project/workflow/job context and a narrowly scoped policy version.

Do not pass caller-supplied booleans such as `oidc_verified` or `approval_verified` into the database as proof. The database must receive a short-lived, server-created verification record or signed assertion that cannot be forged by an untrusted job. Its issuer, audience, expiry, and one-time nonce must be checked by the trusted verifier before it can be consumed.

## Atomic authorization RPC

The only future RPC allowed to authorize queue insertion must run one database transaction and lock the proposal row (`FOR UPDATE`). It must:

1. Authenticate the caller as the dedicated service role and validate the server-created verification assertion.
2. Re-read and lock the event and proposal; verify the event remains eligible and unconsumed.
3. Verify proposal state is `pending_approval`, current time is before expiry, and no prior receipt or task exists.
4. Recheck exact project, workflow, job, `main`, SHA, role, task ID/domain, catalog fingerprint, path allowlist fingerprint, USD 0.00 ceiling, and paid fallback false.
5. Verify the human approval receipt and OIDC identity bind to this exact proposal/workflow/job and policy version.
6. Insert the immutable approval receipt.
7. Enqueue exactly one task using only DB-loaded, catalog-approved values.
8. Mark the proposal `consumed` and the event as linked/consumed in the same transaction.
9. Return the existing receipt/task identity for an idempotent retry; never create a second task.

Any failed check, timeout with uncertain commit outcome, duplicate, or missing evidence must fail closed. Do not perform external CircleCI API calls inside the database transaction; the verifier fetches and validates evidence first, then the RPC atomically consumes the short-lived verified assertion and rechecks all database facts.

## Dispatcher restrictions

The dispatcher accepts only a proposal UUID or a queue-task UUID created by the authorization RPC. It loads all authoritative task fields from the database. It does not accept arbitrary commands, shell strings, prompts, paths, task IDs, role, commit SHA, cost, or repository refs from the caller. Existing closed task allowlist remains unchanged; do not add generic repair tasks or modify the eight robot definitions.

## Rollout sequence

1. Review this specification and exact event-ledger schema.
2. Implement proposal/receipt tables with RLS/FORCE RLS, constraints, indexes, and restricted grants.
3. Implement proposal creation as non-executable, audited, and idempotent.
4. Implement independent CircleCI approval and OIDC V3 verification; do not attach secrets to the hold job.
5. Implement the atomic authorization RPC and proposal-bound dispatcher.
6. Add only architectural/security review at each boundary; avoid repetitive probe loops.
7. Keep webhook subscription, contexts, and dispatch disabled until the operator has protected Trust Plane `main`, verified the split-source CircleCI pipeline, provisioned the webhook secret, and explicitly approved activation.

## Current implementation status

- Event ledger and HMAC-verifying intake Edge Function: deployed. Edge Function v5 now enforces the exact CircleCI project slug and checks the stored payload digest when a duplicate event ID is received; a reused event ID with different signed content is rejected with HTTP 409. Webhook subscription/signing secret are not yet verified as configured.
- Commander event review: read/triage only; no enqueue.
- Approval expiry fail-closed and fixed empty search_path on inspected factory SECURITY DEFINER functions: deployed.
- Proposal, receipt, and verification-attestation tables: deployed empty and locked; no runtime role has table privileges. Proposal identity/policy fields are trigger-immutable; receipts are append-only; attestations permit only one-time consumption before a five-minute expiry. Attestation table verified with forced RLS, zero rows, zero runtime grants, SECURITY INVOKER guard, and empty search_path.
- CircleCI approval verifier and OIDC signature/JWKS verifier: not implemented; the current OIDC probe only decodes claims.
- Atomic authorization/enqueue RPC: not implemented; no function can consume a proposal or enqueue from this schema.
- Proposal-bound dispatcher: not implemented.
- Autonomous execution: disabled.

No part of this document changes production state or authorizes recovery.
