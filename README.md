# KETZI CircleCI Trust Plane

Public, isolated control plane for a zero-cost, fail-closed authorization boundary between CircleCI and the private KETZI source repository.

## Security invariants

- Webhook events are evidence, never commands or authorization.
- Privileged jobs must not execute scripts, build hooks, or commands from the private checkout.
- Validate CircleCI OIDC V3 issuer, audience, organization/project, checkout source/ref, and config source/ref.
- Bind each repair proposal and human approval to one event, one approved task, one exact source SHA, and one task-catalog fingerprint.
- Revalidate allowlisted paths, protected paths, expiry, and zero-cost policy atomically before enqueue.
- Unknown, stale, duplicate, malformed, or ambiguous outcomes fail closed.
- Autonomous recovery remains disabled until every trust gate is implemented and verified.

## Status

The public repository exists on `main`. The separate KETZI Supabase Event Bridge and event ledger exist. Empty, locked recovery-proposal and approval-receipt tables are now deployed in Supabase; no runtime role can access them and no authorization/enqueue RPC exists. This repository contains architecture and security documentation only. A CircleCI config-source binding, active GitHub ruleset, OIDC verifier, webhook subscription, proposal-creation/approval-verification path, atomic authorization RPC, and repair dispatcher are **not yet verified as configured**.

## Zero-cost

No paid services/models, cards, billing activation, overages, auto-refill, self-hosted runners, or GitHub Actions runners. Keep privileged workflows explicitly gated and within the available CircleCI free allowance.

## Documents

- [Threat model](docs/THREAT_MODEL.md)
- [Recovery authorization contract](docs/RECOVERY_AUTHORIZATION_CONTRACT.md)
- [Immutable proposal and atomic authorization design](docs/RECOVERY_PROPOSAL_ATOMIC_AUTHORIZATION.md) (schema deployed; execution gates not implemented)
- [Operator checklist](docs/OPERATOR_SETUP.md)
- [Separate CircleCI config-source migration plan](docs/CIRCLECI_CONFIG_SOURCE_PLAN.md)
- [Security policy](SECURITY.md)

Do not place private KETZI source, production data, secrets, or the eight robot definitions in this repository. This repository does not enable autonomous execution.
