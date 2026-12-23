# Independent approval verifier and atomic recovery authorization

Status: architecture contract; no recovery execution authority is enabled.

## Why the approval flow needs two CircleCI jobs

A CircleCI approval/hold job is a workflow gate, not a token-issuing runtime. The job that continues after approval is a separate executable job and its OIDC token identifies that executable job, not the human approval action. Therefore the trust chain must contain both identities:

1. A dedicated approval job in the same workflow. CircleCI API v2 must report `type=approval`, `status=success`, and an `approved_by` UUID in the server-side allowlist.
2. A downstream `verify-recovery-approval` executable job that runs only after that approval job. Its OIDC V3 token must identify its own exact job ID and the same workflow/run/project/config/checkout identities.
3. The verifier independently queries CircleCI API v2 for the workflow's jobs. It matches the exact configured approval job name and exact OIDC `job-id` to the API job record. The API response—not request JSON—supplies `approved_by`.

A hold job alone is not a security boundary: users with sufficient CircleCI permissions may approve it. The allowlist check is mandatory.

## OIDC V3 validation contract

The verifier must not trust decoded JWT claims. It must:

- Require `alg=RS256`, a nonempty `kid`, and a bounded token size.
- Derive the issuer from the configured CircleCI organization UUID, not from the untrusted token. Fetch `https://oidc.circleci.com/org/<ORG_UUID>/.well-known/openid-configuration`; require exact issuer equality and a JWKS URI on `https://oidc.circleci.com` under that issuer path.
- Fetch the JWKS, select the exact `kid`, verify the RS256 signature using WebCrypto, and reject unknown keys/algorithms. Cache only a bounded JWKS response with a short TTL; refetch once on unknown `kid`.
- Validate `iss`, `aud` (exact organization UUID), `iat`, `exp`, optional `nbf`, and a small clock-skew allowance. Reject expired, future-issued, malformed, or overlong-lived tokens.
- Require these CircleCI V3 claims to match server-side configuration and the stored proposal/event:
  - `oidc.circleci.com/org-id` = configured organization UUID.
  - `oidc.circleci.com/project-id` = configured CircleCI project UUID.
  - `oidc.circleci.com/workflow-id` = proposal workflow UUID.
  - `oidc.circleci.com/run-id` = proposal pipeline run UUID. Do not compare V3 `pipeline-id` to the run ID: V3 `pipeline-id` is the pipeline definition UUID.
  - `oidc.circleci.com/job-id` = exact downstream verifier job ID returned by the CircleCI workflow-jobs API.
  - `oidc.circleci.com/pipeline-id` = configured pipeline definition UUID.
  - `oidc.circleci.com/checkout-source` and `checkout-ref` = exact private KETZI repository and `refs/heads/main`.
  - `oidc.circleci.com/config-source` and `config-ref` = exact public Trust Plane repository and `refs/heads/main`.
  - `oidc.circleci.com/ssh-rerun` = boolean false.
- Require a nonempty `jti` if CircleCI includes it; otherwise the verifier creates a cryptographically random nonce and persists only its SHA-256 digest. Token digest, claims digest, and nonce digest are audit evidence, not bearer credentials.

The exact expected repository values are:
- checkout: `github.com/ketzi-ai-studio/New-new-import.`
- config: `github.com/axlgil20-alt/ketzi-circleci-trust-plane`

The exact CircleCI organization UUID, project UUID, pipeline-definition UUID, approver UUID allowlist, project slug and job names must be populated from authenticated CircleCI settings/API. Never guess these values.

## CircleCI API approval check

Use `GET https://circleci.com/api/v2/workflow/{workflow-id}/job` with a server-side CircleCI API token. Handle pagination and bounded response size. Require exactly one job with the configured approval-job name, `type=approval`, `status=success`, nonempty `approved_by`, and the expected project slug. The returned approver UUID must be in a server-side allowlist. Also require exactly one executable verifier job whose `id` equals the OIDC `job-id` claim and whose name equals the configured verifier-job name.

Do not accept `approved_by`, `approval_job_id`, `job_id`, `oidc_verified`, or `approved=true` from the HTTP request as evidence. The caller supplies only proposal/event references and the OIDC token. API-derived job IDs and approver identity are authoritative.

The approval API response is hashed and stored. Do not store full job logs or raw tokens.

## Attestation ledger additions

Migration `ci_recovery_attestation_bind_oidc_v3_job_identity` adds explicit, immutable V3 identity fields to `ci_recovery_verification_attestations`:

- verifier `oidc_job_id`, `oidc_run_id`, `oidc_pipeline_definition_id`
- `oidc_org_id`, `oidc_project_id`
- exact checkout/config source and refs
- `oidc_ssh_rerun`, constrained to false
- unique verifier `oidc_job_id`

These fields let the database audit the full binding without re-decoding a token. Existing table rows were empty when the migration was applied. RLS and the append-only trigger remain in force; no direct runtime grants are added by this migration.

## Atomic authorization transaction

A future single RPC must be the only path from verified attestation to queue insertion. The verifier must not call `ketzi_factory_enqueue` directly.

The RPC must:
1. Be callable only by the service role and reject any caller-supplied task parameters beyond proposal/attestation identifiers.
2. Lock proposal, source event, and attestation rows `FOR UPDATE`.
3. Require proposal state pending/approved as designed, not expired or consumed; exact event/workflow/run/job/project/branch/SHA binding; event status failed/error; and no event conflict quarantine.
4. Re-fetch or compare a pinned closed-catalog fingerprint and exact task ID, role, domain, and path allowlist. Current task catalog inspection found no Event Bridge recovery task, so proposal creation/authorization for this subsystem remains blocked until an operator reviews a narrow catalog entry.
5. Require `max_cost_usd=0`, `paid_fallback_allowed=false`, fixed retry limits, and explicit policy version.
6. Require a fresh, unused, unexpired attestation (maximum five minutes), exact allowlisted approver, OIDC V3 signature/claim hashes and all explicit OIDC identity columns.
7. Insert one immutable approval receipt and exactly one queue row in the same database transaction; mark proposal and attestation consumed in that same transaction.
8. Enforce idempotency: a retry with the same proposal/attestation returns the already committed receipt/task; a conflicting request fails closed.
9. Return only receipt/task identifiers and state. The dispatcher loads immutable task parameters from the database; it never accepts arbitrary shell, prompt, path, role, task ID, or SHA.

Do not grant generic worker pollers visibility into proposed recovery work. Either use a separate recovery queue or a dispatcher-only authorization join that exposes a task only after the atomic receipt exists.

## Required secrets and configuration (never commit these)

Set production Edge Function secrets in Supabase Dashboard > Edge Functions > Secrets:

- `CIRCLECI_API_TOKEN`
- `CIRCLECI_ORG_ID`
- `CIRCLECI_PROJECT_ID`
- `CIRCLECI_PIPELINE_DEFINITION_ID`
- `CIRCLECI_EXPECTED_PROJECT_SLUG`
- `CIRCLECI_APPROVER_USER_IDS` (comma-separated UUID allowlist; no names/emails)
- `CIRCLECI_APPROVAL_JOB_NAME`
- `CIRCLECI_VERIFIER_JOB_NAME`
- `CIRCLECI_EXPECTED_CHECKOUT_SOURCE`
- `CIRCLECI_EXPECTED_CONFIG_SOURCE`

The webhook HMAC secret remains separate and is used only by Event Bridge intake. Never paste any secret into ChatGPT or GitHub. Supabase production secrets take effect without redeploying functions.

## Activation gates

Keep the verifier in observe-only / disabled mode until all gates are satisfied:

- CircleCI project slug verified from authenticated Project Settings/API.
- Organization, project, pipeline-definition UUIDs recorded from CircleCI.
- Exact approver UUID allowlist reviewed by the repository owner.
- Public Trust Plane `main` has an administrator-created ruleset blocking deletion and force-push; the config source is not trusted until this is in force.
- The CircleCI workflow config is on Trust Plane `main`, checks out the exact private KETZI `main`, and places the verifier job downstream of the approval job.
- Secret presence is checked without returning secret values.
- An actual CircleCI run proves the exact V3 claims and API approval record; this is a single controlled integration validation, not a repetitive test suite.
- Atomic RPC and proposal-bound dispatcher are reviewed and deployed.
- A human operator explicitly enables the narrow recovery policy. Global autonomous execution remains off until separately approved.

## Current status and explicit non-goals

- Event Bridge v7 and conflict quarantine are deployed; intake is still not confirmed by a real CircleCI webhook.
- Attestation table is empty and protected.
- OIDC signature verification, CircleCI approval API verifier, proposal creation, atomic authorization RPC, and proposal-bound dispatcher are not yet deployed.
- The closed task catalog has no Event Bridge recovery task.
- No robot definition/registry, Android app, or KETZI production business logic is changed.
- No paid model, runner, account, card, or fallback is permitted; target spend is USD 0.00.
