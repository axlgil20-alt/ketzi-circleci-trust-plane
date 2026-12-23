# Threat Model

## Assets

CircleCI identity and credentials; Supabase backend credentials and webhook signing secret; private KETZI source, main branch, task catalog, robot registry, Android and production backend; event, proposal, approval, and queue integrity.

## Trust zones

1. Private KETZI source: mutable code; events and commits are not authorization.
2. Public trust-plane repo: separate CircleCI config source; its `main` must be protected before it is trusted.
3. CircleCI: signed OIDC job identity and human approval records.
4. Supabase Event Bridge: verifies webhook signature and stores normalized evidence.
5. Commander: triages events and may prepare proposals; cannot dispatch without the separate gate.
6. Builder: receives only a catalog-approved, narrowly scoped task after atomic authorization.

## Threats and controls

| Threat | Control |
|---|---|
| Private repo change alters privileged pipeline | Separate config source; never execute private checkout scripts in privileged job |
| Wrong source/config repo or branch | Exact OIDC V3 checkout-source/ref and config-source/ref checks |
| Forged/replayed webhook | Raw-body HMAC, unique event ID, idempotent insert |
| Prompt/command/path injection | Webhook is data only; no arbitrary commands, prompts, paths, or task IDs |
| Reused approval | Bind approval to proposal, event, workflow, task, catalog fingerprint, idempotency key |
| Catalog changed after approval | Recompute fingerprint inside final authorization transaction |
| Stale revision | Independently validate exact 40-character commit SHA |
| Concurrent dispatch | Row lock, unique constraints, one atomic transaction |
| Secret leakage | No privileged context in untrusted jobs; privileged job executes reviewed trust-plane config only |

## Critical limitation

A CircleCI context restricted by project/branch does not make configuration immutable. Until an active GitHub ruleset protects this repository's `main`, it is not a trusted root. Do not attach Supabase write credentials, CircleCI API tokens, or recovery secrets before this gate is verified.

## Fail closed

Unknown role/task, missing or mismatched claims, wrong repo/ref, failed approval, expired proposal, catalog mismatch, stale SHA, unsupported task, duplicate, timeout, or ambiguous result must block and require human review.