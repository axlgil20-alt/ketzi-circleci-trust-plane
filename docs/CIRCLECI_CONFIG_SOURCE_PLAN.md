# CircleCI Separate Configuration Source Plan

## Purpose
Move privileged CircleCI workflow configuration out of the mutable private KETZI checkout and into this public trust-plane repository. The private repository remains the checkout source for application/factory code. The public repository becomes the config source only after its main branch is protected and the GitHub App integration is confirmed.

## Critical distinction

CircleCI supports separate config and checkout sources for GitHub App pipelines. GitHub OAuth pipelines use the same repository for both. Do not attempt this migration until the CircleCI project integration is confirmed as GitHub App.

Expected sources:

- Config source: `github.com/axlgil20-alt/ketzi-circleci-trust-plane`
- Config ref: `refs/heads/main`
- Checkout source: `github.com/ketzi-ai-studio/New-new-import.`
- Checkout ref: `refs/heads/main`

The private repository name includes a literal trailing period. Preserve it exactly.

## Configuration migration approach

1. Protect this repository's `main` using an active GitHub repository ruleset. Verify the ruleset through the repository rulesets API/UI. A ruleset was absent on the last inspection.
2. In CircleCI project/pipeline settings, create a pipeline whose Config Source is this repository and whose Checkout Source is the private KETZI repository. Set the config file path to `.circleci/config.yml` in this repository.
3. Keep the pipeline manually triggered. The current trust-plane config defaults `run_mode` to `disabled`; its only workflow runs when `run_mode=probe`. It has no automatic deploy/recovery workflow.
4. Begin with the harmless OIDC-only diagnostic probe documented in [OIDC V3 Diagnostic Probe](OIDC_V3_DIAGNOSTIC_PROBE.md). It has no checkout step, no context, no secrets, and executes no private-repository code.
5. The diagnostic prints only a fixed allowlist of non-secret JWT payload claims. It explicitly does **not** verify the JWT signature. Treat its output as untrusted observations, never as authorization.
6. Only after exact claim values are observed should a separate verifier be designed. That verifier must validate the JWT signature using CircleCI's issuer/JWKS, exact issuer and audience, expiry and issued-at, organization/project identity, and the four V3 source/ref claims.
7. Do not attach Supabase or CircleCI secrets to the diagnostic pipeline. A future privileged pipeline must be separately designed and protected by verified OIDC claims.
8. For privileged jobs, do not execute scripts, package hooks, Makefiles, or other executable files from the private checkout. Prefer no checkout in the privileged job. If metadata is needed, retrieve it read-only and treat it as data.
9. Keep any future deploy workflow manual and approval-gated. The approval job receives no privileged context; restrictions belong on the downstream job.
10. Keep autonomous recovery disabled. The trust-plane migration is not itself approval to enqueue or dispatch Builder tasks.

## OIDC V3 validation requirements

Use `CIRCLE_OIDC_TOKEN_V3`. A decoded JWT payload is not proof of authenticity. Verify the JWT signature against CircleCI's issuer/JWKS and validate the exact expected issuer and audience, expiry and issued-at, organization and project, and the four V3 source/ref claims:

- `oidc.circleci.com/checkout-source`
- `oidc.circleci.com/checkout-ref`
- `oidc.circleci.com/config-source`
- `oidc.circleci.com/config-ref`

Reject missing, unknown, wildcard, unexpected, or mismatched values. Do not parse the V3 `sub` using V2's slash-separated assumptions; V3 uses colon-separated segments, with embedded colons percent-escaped.

## Current status (last inspected)

- Public trust-plane repository exists on `main`.
- Added `.circleci/config.yml` with a single manually parameter-gated, no-secret OIDC V3 diagnostic job.
- Added [OIDC V3 Diagnostic Probe](OIDC_V3_DIAGNOSTIC_PROBE.md), including its explicit limitation: decoded claims are unverified and cannot authorize anything.
- No active GitHub ruleset was present on the last inspection.
- CircleCI separate config-source pipeline has not been configured or verified.
- No OIDC V3 probe has been run.
- No privileged context has been attached to the trust-plane pipeline.
- No CircleCI webhook delivery has been verified.
- The Supabase Event Bridge exists, but its signing secret and webhook subscription are not verified as configured.
- No recovery proposal schema/RPC or proposal-bound dispatcher is implemented.

## Rollback

If config-source setup or OIDC verification fails, do not attach secrets and do not enable dispatch. Leave the existing private project in its current safe/manual state. Restore the prior CircleCI config-source setting only through the CircleCI UI/API after recording the prior value. Never weaken repository protections as a workaround.
