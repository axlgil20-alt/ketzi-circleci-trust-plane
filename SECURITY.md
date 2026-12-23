# Security Policy

This public repository is for trust-plane documentation and reviewed CircleCI configuration only. Never commit private KETZI source, production data, customer payloads, passwords, webhook signing secrets, access tokens, or OIDC tokens.

## Mandatory controls

1. Protect `main` with an active GitHub ruleset before using this repository as privileged CircleCI config source.
2. Validate exact CircleCI OIDC V3 issuer, audience, organization/project, private checkout source/ref, and this config source/ref.
3. Never execute scripts or build hooks from the private checkout in a privileged job.
4. Verify webhook HMAC over the exact raw body before parsing; treat payload as evidence only.
5. Bind human approval to one immutable proposal and independently verify it through CircleCI API.
6. Revalidate task catalog fingerprint, task/domain, exact paths, protected paths, source SHA, expiry, and zero-cost policy in one database transaction.
7. Enforce unique constraints and idempotency to prevent duplicate dispatch.
8. Fail closed on any missing claim, mismatch, timeout, replay, or ambiguous result.
9. Never expose secrets in logs, artifacts, commits, issues, or chat.

Report vulnerabilities privately; do not publish secrets or exploit details in public issues. Store credentials only in narrowly scoped secret stores/contexts and rotate suspected exposures.