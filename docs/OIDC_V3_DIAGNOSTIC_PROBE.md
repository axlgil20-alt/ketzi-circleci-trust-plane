# OIDC V3 Diagnostic Probe

## Purpose

Collect the exact non-secret CircleCI OIDC V3 claim values produced by the intended split-source pipeline before writing an authorization policy. This is an observation step only.

## Pipeline configuration

The repository contains `.circleci/config.yml`. It defines a single job and a workflow gated by the `run_mode` parameter:

- Default: `disabled`
- Explicit diagnostic run: `probe`
- Expected checkout branch: `main`
- Config source: this repository, `main`
- Checkout source: private `ketzi-ai-studio/New-new-import.`, `main`

The job intentionally has no `checkout` step, no CircleCI context, no secret, no Supabase access, and no command/script from the private repository. It prints only a fixed allowlist of non-secret JWT payload claims. It never prints the token.

## Critical security boundary

The diagnostic job decodes the JWT payload but **does not verify the JWT signature**. Therefore:

- Its output is untrusted diagnostic data.
- It cannot authenticate CircleCI, authorize a deployment, unlock a context, approve a repair, or enqueue a task.
- Do not use these decoded values as a security decision.
- A later verifier must independently validate the token signature against CircleCI's issuer/JWKS, exact issuer and audience, expiry/issued-at, organization/project identity, and all four V3 source/ref claims.

The probe's `OIDC_V3_SIGNATURE_VERIFIED=false` line is deliberate.

## Operator sequence

1. Protect the public trust-plane `main` branch with an active ruleset. Do not enable privileged workflows before this is done.
2. In CircleCI, confirm the integration is **GitHub App**, not GitHub OAuth.
3. Create a pipeline with Config Source `axlgil20-alt/ketzi-circleci-trust-plane` on `main`, config path `.circleci/config.yml`, and Checkout Source `ketzi-ai-studio/New-new-import.` on `main`.
4. Do not add contexts or environment secrets to this pipeline.
5. Trigger only `run_mode=probe` on `main`.
6. Save the non-secret claim output and compare it to the exact expected repository/ref values in `CIRCLECI_CONFIG_SOURCE_PLAN.md`.
7. Stop after collecting the output. Do not add a deploy context or recovery workflow from this diagnostic result.

## Expected source values (must be observed, not assumed)

- `oidc.circleci.com/checkout-source`: `github.com/ketzi-ai-studio/New-new-import.`
- `oidc.circleci.com/checkout-ref`: `refs/heads/main`
- `oidc.circleci.com/config-source`: `github.com/axlgil20-alt/ketzi-circleci-trust-plane`
- `oidc.circleci.com/config-ref`: `refs/heads/main`

The private repository's trailing period is significant and must be preserved.
