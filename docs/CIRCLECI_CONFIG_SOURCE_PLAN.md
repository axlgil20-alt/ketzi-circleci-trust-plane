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

1. Protect this repository's `main` using an active GitHub repository ruleset. Verify the ruleset through the repository rulesets API/UI. A ruleset is not currently present.
2. In CircleCI project/pipeline settings, create a pipeline whose Config Source is this repository and whose Checkout Source is the private KETZI repository. Set the config file path to `.circleci/config.yml` in this repository.
3. Keep the pipeline manually triggered. Do not create an all-push recovery trigger.
4. Begin with a harmless OIDC-only probe. It must not receive Supabase credentials, CircleCI API tokens, or any privileged context.
5. Inspect verified OIDC V3 claims and record only non-secret values: issuer, audience, organization/project identity, checkout-source/ref, config-source/ref, and token time bounds. Never log the raw token.
6. Only after exact claim values are confirmed should a verifier policy or restricted context be authored.
7. Migrate only the minimum Event Bridge review/deploy workflows first. Do not copy the entire factory configuration into the trust plane.
8. For privileged jobs, do not execute scripts, package hooks, Makefiles, or other executable files from the private checkout. Prefer no checkout in the privileged job. If metadata is needed, retrieve it read-only and treat it as data.
9. Keep the deploy workflow manual and approval-gated. The approval job receives no privileged context; restrictions belong on the downstream job.
10. Keep autonomous recovery disabled. The trust-plane migration is not itself approval to enqueue or dispatch Builder tasks.

## OIDC V3 validation requirements

Use `CIRCLE_OIDC_TOKEN_V3` and verify its JWT signature using CircleCI's issuer/JWKS. Do not merely decode the token. Validate the exact expected issuer and audience, expiry and issued-at, organization and project, and the four V3 source/ref claims:

- `oidc.circleci.com/checkout-source`
- `oidc.circleci.com/checkout-ref`
- `oidc.circleci.com/config-source`
- `oidc.circleci.com/config-ref`

Reject missing, unknown, wildcard, unexpected, or mismatched values. Do not parse the V3 `sub` using V2's slash-separated assumptions; V3 uses colon-separated segments, with embedded colons percent-escaped.

## Current status

- Public trust-plane repository exists and contains security architecture documents.
- No active GitHub ruleset is configured for this repository (`rulesets=[]` on the latest inspection).
- The private KETZI CircleCI configuration still contains Event Bridge review and deploy jobs.
- Separate config-source pipeline has not been configured or verified.
- No OIDC V3 probe from the separate config source has been run.
- No privileged context has been attached to this trust-plane pipeline.
- No CircleCI webhook delivery has been verified.
- No recovery proposal schema/RPC or proposal-bound dispatcher is implemented.

## Rollback

If config-source setup or OIDC verification fails, do not attach secrets and do not enable dispatch. Leave the existing private project in its current safe/manual state. Restore the prior CircleCI config-source setting only through the CircleCI UI/API after recording the prior value. Never weaken repository protections as a workaround.
