# REDTEAM runtime audit — CircleCI Event Bridge and recovery isolation

Audit type: source/schema architecture review. No runtime code, migrations, robot definitions, Android files, or production data were changed by this review.

## Executive result

The current design has a sound separation direction, but the live components reveal an important boundary that must remain explicit:

- `circleci-event-bridge` v7 is an authenticated **event inbox**. It is not a Commander dispatcher.
- `ketzi-circleci-dispatch` v10 is an existing **generic factory-task dispatcher** with a fixed two-task allowlist. It is not the recovery dispatcher.
- `ketzi_factory_tasks` is the existing generic queue and has a database trigger that calls the generic dispatcher for those two task IDs.
- `private.ci_recovery_execution_tasks` is the newly created isolated recovery execution ledger. It is not connected to a worker or dispatcher yet.
- No OIDC verifier, proposal creation RPC, attestation writer RPC, atomic authorization RPC, recovery claim RPC, or recovery worker was found in the inspected live database/function inventory.

**Decision:** preserve these boundaries. Do not connect the Event Bridge directly to the generic task queue or add recovery task IDs to the generic dispatcher.

## 1. Event Bridge v7 — verified behavior

The deployed source currently:

- Requires POST + JSON and reads the raw body with a 64 KiB limit.
- Verifies the exact raw request bytes with CircleCI HMAC-SHA256 `v1`, rejects unsupported/newer signature versions instead of downgrading, and uses constant-time digest comparison.
- Requires the configured HMAC secret and exact CircleCI project UUID.
- Requires `CIRCLECI_EXPECTED_PROJECT_SLUG`; if missing, it returns 503 rather than accepting a guessed slug.
- Checks that the `circleci-event-type` header matches the JSON `type`.
- Accepts `workflow-completed` and `job-completed`; a signed Ping and other signed but unsupported event types receive 204 and are not persisted.
- Maps known job names to a robot-role hint; unknown jobs are stored with role `unknown`.
- Stores workflow-level events with no job ID and role `unknown`.
- Stores status values from `success`, `failed`, `error`, `canceled`, and `unauthorized`. It does not decide whether an event is repairable.
- Extracts branch and commit metadata when present, but permits null values at ingress. It does not enforce `main` or a full commit SHA at ingress.
- Deduplicates by CircleCI event ID and payload digest. Same ID/same digest is ignored; same ID/different digest is stored in the separate conflict quarantine.
- Returns 202 only after durable event storage or durable conflict quarantine; storage failures return 503.
- Explicitly returns `automation_triggered: false`. It does not call Commander, enqueue tasks, or start CircleCI work.

### Policy consequence

Treat `robot_role` as a hint only. Commander must re-derive eligibility from a versioned server-side job allowlist and immutable event fields. Proposal creation must require an eligible job-completed event, a known exact job name, an allowed terminal failure status, exact project identity, branch `main`, a full commit SHA, and a non-stale event. Workflow-completed events are useful for workflow context but must not independently select a robot repair target.

Unknown event types and Ping are intentionally acknowledged without storage. If audit policy later requires retaining those, introduce a bounded unsupported-event ledger; do not make unsupported events executable.

Do not impose a very short webhook timestamp freshness limit at ingress: CircleCI retries deliveries, and its delivery history is retained for 14 days. Deduplication must remain event-ID based. Apply staleness policy at review/proposal time, while preserving the original event timestamp.

## 2. Existing generic queue and dispatcher — verified boundary

The deployed `ketzi-circleci-dispatch` is ACTIVE version 10. Its hardcoded task map contains exactly:

- `FACTORY_CONNECTIVITY_PROBE`
- `SMART_KART_TRIAL_APK_DISPATCH`

It authenticates the internal webhook secret, validates the task/base-SHA/idempotency tuple, performs a read-only CircleCI pipeline preflight, claims through `ketzi_factory_claim`, and submits the configured CircleCI run. Ambiguous trigger timeouts are marked for manual reconciliation rather than automatically retried. It is intentionally not a proposal-aware recovery dispatcher.

The database trigger `ketzi_factory_tasks_dispatch_probe` runs after insert or status update for pending rows only when task ID is one of those two values. Its trigger function reads the webhook secret from Vault and posts to `ketzi-circleci-dispatch` using `pg_net`.

The inspected queue functions `ketzi_factory_enqueue`, `ketzi_factory_claim`, `ketzi_factory_complete`, and `ketzi_factory_fail` are SECURITY DEFINER with empty search_path. Their routine EXECUTE grants are limited to `service_role` and `postgres`; the function bodies enforce service-role identity. The enqueue function validates task ID syntax and idempotency but does not itself enforce the robot task catalog allowlist. The generic dispatcher and trigger provide a second, narrower two-task allowlist.

### Policy consequence

Do not call `ketzi_factory_enqueue` from recovery authorization. Do not add a recovery task to `DISPATCH_TASKS` or the generic trigger. Do not assume the generic queue's service-role gate is equivalent to proposal authorization. Keep the generic path unchanged.

## 3. Isolated recovery execution ledger — verified structure

The table `private.ci_recovery_execution_tasks` exists with RLS + FORCE RLS, 25 constraints, and one guard trigger. Direct table grants observed are only for `postgres`; no direct grants were observed for `PUBLIC`, `anon`, `authenticated`, or `service_role`.

The table binds:

- proposal, attestation, and event IDs;
- exact task ID, domain, robot role, and commit SHA;
- catalog, path-allowlist, and task-payload SHA-256 fingerprints;
- idempotency key and zero-cost/no-paid-fallback policy;
- bounded attempts, availability, execution expiry, lease, worker identity, terminal result digest, and error code.

This is a dormant ledger. The inspected function inventory contains only its guard trigger function; no recovery authorization/claim RPC or worker exists. Do not grant direct service-role table access just to make a prototype work. Future access must be through narrow RPCs with exact state and identity checks.

## 4. Task catalog gate — verified blocker

The private repository's current `robots/tasks/catalog.json` includes eight task entries, but none is an Event Bridge recovery task. Some are explicitly blocked, and some are app/factory work with their own path and approval limits. None may be repurposed as a webhook-repair task.

In particular:

- `COMMANDER_FACTORY_MANAGER_OPERATIONAL` is a factory-management task, not an Event Bridge runtime repair handler.
- `SMART_KART_PHOTO_BARCODE_LOOKUP` is an Android product task, not a recovery handler.
- `FACTORY_DISPATCH_PROVENANCE` is completed and read-only; it cannot be repurposed.
- The paused Smart Kart APK task remains blocked and must not be dispatched through recovery.

Therefore no recovery proposal may be authorized until a dedicated task ID, exact allowed paths, protected paths, handler, acceptance criteria, QA evidence, and Release Guardian evidence are reviewed and registered. The task's cost ceiling must be exactly zero and paid fallback false.

## 5. Recommended final architecture

### A. Ingress lane

`CircleCI webhook → circleci-event-bridge → ci_pipeline_events / conflict quarantine`

No Commander call, queue insert, or task execution occurs in this lane.

### B. Review lane

`read-only event reviewer → eligibility classification → proposal draft`

The reviewer consumes only normalized database evidence, not arbitrary webhook strings as commands. Proposal creation is a narrow RPC. It binds one event to one exact catalog task, commit SHA, catalog fingerprint, path-policy fingerprint, role, and short expiry.

### C. Verification lane

Use an approval/hold job and a separate downstream verifier job:

1. The approval job records human approval.
2. The verifier job presents CircleCI OIDC V3.
3. The verifier validates the token signature using the configured CircleCI issuer discovery/JWKS, exact issuer/audience/time bounds, organization/project/workflow/job/run/pipeline-definition IDs, checkout source/ref, config source/ref, and `ssh-rerun=false`.
4. The verifier queries the workflow's jobs and validates the approval job's exact ID, type `approval`, status `success`, and `approved_by` UUID against a server-side allowlist.
5. A short-lived one-use attestation is written only through a narrow server-only RPC.

The approval job itself is a workflow hold, not a running job. Its downstream verifier must be a separate executable job. Anyone with repository push access may be able to approve the hold, so the allowlist is mandatory.

### D. Atomic authorization lane

A single transaction must lock the proposal, event, attestation, and catalog fingerprint; verify all bindings and expiry; enforce cost 0 / no paid fallback; create one append-only receipt; consume proposal and attestation; and insert exactly one row into `private.ci_recovery_execution_tasks`.

It must not write to `ketzi_factory_tasks`, call `ketzi_factory_enqueue`, or accept task IDs/paths/commands from the caller. The execution record is created from database-verified catalog data only.

### E. Isolated execution lane

A separate recovery worker with a distinct service credential claims only through a dedicated claim RPC. It receives one immutable task payload, a literal allowed-path set, a fixed base SHA, and bounded lease/attempt values. It cannot publish or approve its own work. QA and Release Guardian remain independent required gates.

The worker must not share credentials with the generic dispatcher. If a separate worker identity and narrow grants cannot be provided, leave recovery dispatch disabled.

### F. Outbox and ambiguity handling

Use a durable outbox/idempotency record to bridge the authorization transaction to the external worker. A database commit is the authorization truth; an HTTP request is only a delivery attempt. If delivery times out, reconcile by idempotency key before retrying. Never blindly repeat a non-idempotent CircleCI POST.

## 6. Kill switches

Keep independent controls for:

- event ingestion;
- proposal creation;
- OIDC verification;
- authorization;
- recovery dispatch;
- autonomous execution.

Default all to disabled except the already-deployed authenticated intake, subject to required secrets. A failure or unknown state stops at the nearest boundary. No fallback to paid services, generic queue, arbitrary worker, or unreviewed task is permitted.

## 7. Verified current status

- Event Bridge: ACTIVE v7; HMAC and durable dedup/quarantine behavior are present in source. Actual CircleCI webhook delivery remains unproven.
- Generic dispatcher: ACTIVE v10; fixed two-task allowlist; unchanged by this audit.
- Generic queue: separate trigger and service-role-only queue functions; unchanged by this audit.
- Isolated recovery ledger: exists in private schema with RLS + FORCE RLS and owner-only direct grants; dormant.
- OIDC verifier, proposal creation RPC, attestation writer RPC, atomic authorization RPC, dedicated claim RPC, and recovery worker: not found in the inspected live function inventory.
- Recovery catalog task: absent.
- Autonomous recovery: disabled.
- No eight-robot definitions, Android source, generic queue, or production app behavior were changed.

## References

- CircleCI outbound webhooks: https://circleci.com/docs/guides/integration/outbound-webhooks/
- CircleCI OIDC V3 claims: https://circleci.com/docs/guides/server/permissions-authentication/openid-connect-tokens/
- CircleCI workflow approval and approver identity: https://circleci.com/docs/guides/orchestrate/workflows/
- Supabase API keys and secret-key privileges: https://supabase.com/docs/guides/getting-started/api-keys
- Supabase Edge Function secrets: https://supabase.com/docs/guides/functions/secrets
- Supabase database function security and EXECUTE grants: https://supabase.com/docs/guides/database/functions
- GitHub ruleset availability: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets


## 8. Failure taxonomy — improve "repair" into the right action

A failed CircleCI run must not automatically mean "send Builder." Commander should classify the failure into one of five bounded outcomes:

| Failure class | Correct response | Builder? |
|---|---|---|
| Transient CI infrastructure (runner unavailable, temporary service/network outage) | One bounded retry of the same immutable commit, only after confirming the failure is transient and the prior run is terminal | No |
| Deterministic build or code/test defect | Draft a task-specific proposal bound to the failing job, exact commit, catalog task, and allowed paths | Yes, after independent approval |
| Credentials, authorization, billing/quota, or policy failure | Stop and request human intervention; never rotate secrets, change permissions, or bypass policy automatically | No |
| Cancelled, superseded, stale, or unauthorized run | Mark non-repairable; do not retry or create a proposal | No |
| Unknown, contradictory, or insufficient evidence | Quarantine for diagnosis; do not guess a role or task | No |

### Retry is not repair

A retry re-executes the same immutable source and configuration. It must have a separate retry policy from Builder code changes, with a strict attempt budget and a new CircleCI run ID linked to the original event. A retry must not modify source, change task parameters, or bypass an approval gate. Because CircleCI POST operations can be non-idempotent, a timed-out trigger request must be reconciled by querying CircleCI before another POST is sent.

### Builder assignment is a capability grant

A Builder proposal should be created only when all of the following are true:

- A terminal failed job event is linked to an exact project, workflow, job, full commit SHA, and `main` ref.
- The job name maps to one implemented handler and one exact catalog task.
- The catalog task is currently approved, not blocked/completed, and has `max_cost_usd = 0` with paid fallback disabled.
- The task's literal allowed paths do not intersect protected paths.
- The proposed patch size, file count, context, and output limits are bounded.
- The proposal expires quickly and cannot be edited after approval.
- The independent human/OIDC verifier binds approval to this exact proposal and source revision.

Commander may recommend a repair, but it must not invent a task, broaden allowed paths, unblock a catalog item, or approve its own proposal. Builder receives only the narrow task capability represented by the consumed authorization receipt and isolated execution record.
