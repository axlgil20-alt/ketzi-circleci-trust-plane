# CircleCI Event Bridge — optimized architecture and rollout contract

Status: design baseline. Recovery execution remains disabled. This document does not authorize a task, enqueue, deployment, or robot change.

## Executive design decision

Treat CircleCI Event Bridge as a **trust and evidence plane**, not as an autonomous repair trigger. Its only authority is to authenticate, normalize, deduplicate, and durably record CircleCI events. Commander may interpret the evidence and draft a bounded proposal. A separate verifier establishes human approval and CircleCI workload identity. A single database transaction consumes that evidence and authorizes one pre-catalogued task. A proposal-bound dispatcher may then execute that exact task.

The design deliberately separates four powers:

1. **Ingress:** receive and record events; never approve or dispatch.
2. **Review:** classify evidence and draft a proposal; never approve or enqueue.
3. **Verification/authorization:** independently verify identity and approval, then atomically authorize one task.
4. **Execution:** load immutable task parameters from the database and run only that task.

No component may combine all four powers.

## Improvements over a simple five-step webhook

### 1. Separate event truth from repair policy

A webhook says that CircleCI reported an event. It does not prove that a job is eligible for repair, that the event is current, that the commit is safe, or that a person authorized a repair.

Keep the event ledger append-only in meaning. Processing metadata may advance through a constrained state machine, but the original event identity, project, pipeline/workflow/job IDs, branch, commit SHA, event timestamp, and payload digest must never be rewritten. Store only allowlisted, bounded fields; never persist arbitrary raw payload text as an instruction or command.

### 2. Use an inbox + quarantine model

The deployed `ci_pipeline_events` table is the durable inbox and deduplication ledger. The deployed `ci_webhook_delivery_conflicts` table is a separate quarantine for an event ID reused with a different payload digest.

Ingress rules:

- Verify CircleCI's HMAC over the exact raw request body before parsing JSON.
- Enforce body-size and timestamp bounds; reject malformed signatures and unexpected project identity.
- Same event ID + same digest: acknowledge as an idempotent duplicate; do not create a second event or side effect.
- Same event ID + different digest: persist a minimal conflict record (digests and identifiers only), acknowledge only after durable quarantine, and never forward it to Commander.
- If durable storage is unavailable, return a retryable 5xx. Do not claim receipt when the ledger write failed.
- Return quickly after the durable write. Do not call CircleCI APIs, enqueue jobs, or wait for Commander in the webhook request.

CircleCI documents that deliveries may be duplicated and that receivers should deduplicate by the event ID. Its webhook delivery view also exposes retry attempts and outcomes. The event ID is therefore an idempotency key, not an authorization token.

### 3. Classify before proposing

Commander should apply a deterministic eligibility policy before any repair proposal can exist:

- Allow only explicitly supported event types and terminal failure states.
- Prefer job-completed failure evidence over workflow-completed summaries; a workflow summary alone must not identify a repair target.
- Require exact project UUID, confirmed project slug, `main` ref, full commit SHA, known job name, and a registered robot role.
- Ignore unknown job names and unknown event versions safely; mark them unsupported rather than guessing a robot.
- Treat cancelled, unauthorized, superseded, stale, duplicate, or inconsistent events as non-repairable.
- A webhook payload field is data only. It cannot select a task ID, role, path, prompt, SQL, shell command, or endpoint.

Recommended event processing states:

`received → normalized → reviewed → proposal_draft | ignored | quarantined`

Only the review path may create a proposal draft. The intake function cannot move an event into an approved or executable state.

### 4. Make proposals immutable, short-lived, and task-specific

A proposal must bind one event to one exact catalog task, one source commit, one role/domain, one literal allowed-path set, and fingerprints of the catalog and path policy. Keep the existing hard constraints:

- `max_cost_usd = 0.00`
- `paid_fallback_allowed = false`
- `branch = main`
- immutable proposal identity and policy fields
- short expiry; no approval or consumption after expiry
- at most one live proposal for an event
- a new proposal version requires fresh evidence and fresh human approval

The proposal is a request for authorization, not an executable queue record. Do not create a generic “repair anything” task. The current KETZI catalog has no dedicated Event Bridge recovery task; existing Commander-management and Smart Kart tasks are not interchangeable with it. Do not reuse them or alter the eight robot definitions to make this flow appear ready.

### 5. Verify two independent CircleCI facts

Use two distinct jobs in one workflow:

- An approval/hold job records the human approval event.
- A downstream executable verifier job presents its own CircleCI OIDC V3 token.

The verifier independently calls CircleCI's workflow-jobs API and checks the exact approval job's type, successful status, and `approved_by` UUID against a server-side allowlist. It also matches the exact downstream verifier job ID to the OIDC `job-id`.

The OIDC V3 verifier must validate the JWT signature through CircleCI's configured issuer discovery and JWKS, not merely decode the token. It must enforce exact issuer, audience, time bounds, organization/project/workflow/run/job identity, pipeline-definition identity, checkout source/ref, config source/ref, and `ssh-rerun=false`.

Important V3 distinction: `pipeline-id` identifies the pipeline definition; `run-id` identifies the individual run. Never compare those as if they were the same identifier.

The expected source identities are:

- Checkout: `github.com/ketzi-ai-studio/New-new-import.`
- Config: `github.com/axlgil20-alt/ketzi-circleci-trust-plane`
- Both refs: `refs/heads/main`

The private KETZI repository is on a Free organization plan. GitHub's current plan matrix does not provide protected-branch/ruleset enforcement for private organization repositories on Free; public repositories can use these protections on Free. Therefore, do not claim the private `main` branch is protected. Compensate by requiring the verifier to query CircleCI's authoritative pipeline/workflow metadata and compare the actual VCS revision to the proposal's exact 40-character commit SHA. The GitHub integration could not read the private repository's protection endpoint, so its active protection state remains unconfirmed.

The Trust Plane repository is public and can use GitHub Free branch protection/rulesets, but the live rulesets endpoint currently returns an empty list (`[]`). **Trust Plane `main` is not yet confirmed protected.** Configure and inspect its branch protection/ruleset manually before trusting its config source for recovery. If exact revision binding or Trust Plane protection cannot be established, fail closed.

### 6. Put the security decision in one atomic database transaction

The independent verifier writes a short-lived, one-use attestation. The attestation is evidence, not a queue permission.

The only future authorization RPC must:

1. Run only for the dedicated server-side service identity; no user/client execution grant.
2. Lock the proposal, event, and attestation rows.
3. Re-check proposal state/expiry, event eligibility, exact project/workflow/job/commit, catalog and path fingerprints, task allowlist, and zero-cost policy.
4. Verify that the attestation binds the same proposal, event, CircleCI run, approval job, approver, verifier job, OIDC claims, and policy version.
5. Insert one append-only approval receipt.
6. Insert exactly one queue task using database-loaded catalog values, not caller-supplied task data.
7. Consume the proposal and attestation in the same transaction.
8. Return the existing task/receipt on an idempotent retry; never create a second task.

Do not perform external HTTP calls inside this transaction. The verifier obtains external evidence first; the RPC then re-checks local facts and consumes the short-lived attestation atomically.

### 7. Isolate recovery from the existing generic dispatcher

The existing `ketzi-circleci-dispatch` is a separate pipeline-dispatch route with its own task map and credentials. Do not send recovery proposals through it and do not add proposal semantics to its generic request body.

A future recovery dispatcher must accept only a proposal/task UUID created by the atomic authorization RPC. It loads all task fields from the database and rejects arbitrary task IDs, paths, commands, prompts, refs, costs, or robot roles. It must not call the generic `ketzi_factory_enqueue` as a substitute for authorization.

### 8. Separate deployment automation from event-driven execution

Use two different CircleCI workflows:

- **Deployment workflow:** manually/explicitly initiated from Trust Plane `main`, deploys only reviewed Edge Function/migration artifacts, and has no robot-repair authority.
- **Event processing/recovery workflow:** receives no deploy credentials. It can only run the verifier and, after atomic authorization, the exact approved task.

Default all parameters to disabled. A push to GitHub must not silently start repair execution. Do not place privileged secrets in the approval/hold job. Scope CircleCI API credentials to read workflow/job metadata wherever the platform permits.

## Rollout: five stages with hard exit criteria

### Stage 1 — Factory audit
- Inventory existing webhooks, dispatchers, queue functions, task catalog, protected paths, and robot handlers.
- Record which components can read, write, approve, enqueue, claim, dispatch, or deploy.
- Identify any alternate path that could bypass the new authorization RPC.
- Exit only when the trust-boundary map and protected-surface list are documented.

### Stage 2 — Durable event and evidence ledgers
- Keep `ci_pipeline_events` as the inbox/dedup ledger.
- Keep payload-digest conflicts in `ci_webhook_delivery_conflicts`.
- Keep proposals, receipts, and OIDC attestations inert with RLS + FORCE RLS and no client grants.
- Exit only when append-only/immutability rules and the exact service-role grants are documented.

### Stage 3 — Authenticated Event Bridge
- Keep `circleci-event-bridge` at its current safe intake-only behavior.
- Configure the exact project slug and HMAC secret outside source control.
- Add the CircleCI webhook only after the slug and secret are confirmed.
- Exit only when real deliveries are durably recorded and duplicate/conflict semantics are evidenced. No dispatch is allowed at this stage.

### Stage 4 — Commander review and independent authorization
- Implement a read-only event reviewer and a proposal-draft path.
- Implement the independent OIDC V3 + CircleCI approval verifier.
- Implement the attestation writer, atomic authorization RPC, and proposal-bound dispatcher.
- Add a narrowly scoped catalog task only after its handler, paths, acceptance criteria, QA gate, and Release Guardian gate are reviewed.
- Exit only when every authority boundary is independently reviewable. Autonomous execution remains off until explicit operator activation.

### Stage 5 — Controlled deployment and activation
- Deploy only from the reviewed Trust Plane source and a controlled CircleCI workflow.
- Provision secrets in Supabase Edge Function Secrets; never commit or paste them into chat.
- Protect Trust Plane `main`; verify exact source/config refs and actual source commit binding.
- Start with intake-only operation. Enable proposal creation separately. Enable human-approved authorization separately. Autonomous repair remains a later, explicit opt-in and is not part of this rollout.
- Exit only when deployment provenance, webhook delivery evidence, approval evidence, authorization receipt, and task execution evidence all exist. Do not infer success from a green pipeline alone.

## Kill switches and operating policy

Keep these controls independent:

- `EVENT_INGESTION_ENABLED`: whether new webhook deliveries are accepted.
- `PROPOSAL_CREATION_ENABLED`: whether Commander may draft proposals.
- `RECOVERY_AUTHORIZATION_ENABLED`: whether the atomic RPC may authorize.
- `RECOVERY_DISPATCH_ENABLED`: whether the proposal-bound dispatcher may run.
- `AUTONOMOUS_EXECUTION_ENABLED`: must remain false unless separately approved.

Every missing secret, unknown identity, unsupported event, stale proposal, absent catalog task, ambiguous CircleCI API result, database timeout, or cost uncertainty must stop at the nearest boundary. Never auto-retry an ambiguous dispatch POST; reconcile it first to avoid duplicate CircleCI runs. Use bounded retries for idempotent ingress only, and quarantine poison/conflicting deliveries.

## Current verified state and blockers

- Supabase migrations include the event ledger, proposal/receipt schema, immutable verification-attestation ledger, OIDC V3 job-identity binding, and webhook conflict quarantine.
- `circleci-event-bridge` is deployed as ACTIVE version 7 with `verify_jwt=false`; it authenticates its own webhook signature. Its project-slug environment variable is required.
- The five ledger tables exist and have RLS + FORCE RLS. The event ledger has service-role INSERT/SELECT/UPDATE grants; proposal, receipt, and attestation tables have no service-role table grants; conflict quarantine has service-role INSERT only. Client roles have no grants.
- Proposal, receipt, attestation, event, and conflict-quarantine tables currently contain zero rows.
- No verifier, proposal-creation RPC, atomic authorization RPC, or proposal-bound dispatcher is deployed.
- No dedicated Event Bridge recovery task exists in the current robot catalog.
- No CircleCI webhook delivery has been proven in this rollout, and the required project-slug/HMAC/CircleCI API secrets and approver allowlist are not confirmed as configured.
- Autonomous recovery remains disabled. No robot registry, eight robot definitions, Android app, or production application behavior is changed by this design.

## $0.00 constraint

Use only the already-existing Supabase Free project, CircleCI Free allocation, GitHub Free capabilities, and open-source/runtime primitives already available. No paid LLM, paid CI overage, new project, paid GitHub upgrade, payment method, auto-refill, or paid fallback. If free quotas or platform limits prevent a required control, stop and report the blocker rather than silently upgrading or weakening security.

## Primary references

- CircleCI outbound webhook delivery, retries, and event-ID deduplication: https://circleci.com/docs/guides/integration/outbound-webhooks/
- CircleCI workflow approval jobs: https://circleci.com/docs/guides/orchestrate/workflows/
- CircleCI OIDC V3 format: https://circleci.com/changelog/oidc-v3-token-format-with-config-and-ref-claims/
- GitHub ruleset availability: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets
- GitHub protected branch availability: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
- Supabase Edge Function secrets: https://supabase.com/docs/guides/functions/secrets


## REDTEAM implementation addendum — existing queue side-effect boundary

A direct inspection of the live Postgres function and trigger definitions found a critical integration constraint:

- `ketzi_factory_enqueue` is a SECURITY DEFINER function that accepts a task ID and commit SHA from the server caller and inserts into the shared `ketzi_factory_tasks` table.
- An AFTER INSERT/UPDATE trigger on that table calls `ketzi_factory_dispatch_probe_webhook()` for exactly two existing task IDs: `FACTORY_CONNECTIVITY_PROBE` and `SMART_KART_TRIAL_APK_DISPATCH`.
- For those two IDs, the trigger sends an HTTP request to the existing `ketzi-circleci-dispatch` Edge Function using the Vault secret. A trigger failure raises an exception and can abort the queue write.
- The generic `ketzi_factory_claim` function accepts a task ID parameter and claims matching pending tasks for a service-role caller.

This means a recovery design must not reuse either existing task ID, must not invoke the existing generic dispatch function as an authorization shortcut, and must not place unapproved recovery work into the shared queue where a generic poller could claim it.

### Required improvement: isolated recovery execution lane

Before implementing the authorization RPC, create a dedicated `private.ci_recovery_execution_tasks` table (or another non-exposed schema) that is not watched by the generic queue trigger and is not visible to existing generic pollers. It must have:

- One unique row per proposal and one unique idempotency key.
- A foreign key to the proposal and its immutable approval receipt.
- The exact catalog task ID, commit SHA, catalog fingerprint, path-policy fingerprint, role, and immutable task payload fingerprint.
- States limited to `authorized`, `claimed`, `completed`, `failed`, and `expired`.
- A short lease, bounded attempts, and a maximum execution deadline.
- RLS + FORCE RLS where supported, no grants to `PUBLIC`, `anon`, or `authenticated`, and no direct table grants to general worker roles.
- A dedicated claim RPC that verifies service identity and the linked proposal is consumed, the receipt exists, the attestation was consumed exactly once, and the task is still within its execution window.

The authorization transaction must insert the receipt, consume the attestation, consume the proposal, and create the isolated execution record atomically. It must never call `ketzi_factory_enqueue`.

A dedicated recovery worker should claim only through the dedicated RPC and should receive only immutable, catalog-derived task inputs. Its service credential must not be reused by the generic KETZI worker fleet. If credential separation cannot be achieved, leave recovery dispatch disabled.

### Why no queue migration was applied yet

There is no reviewed Event Bridge recovery task in the current robot catalog, and no recovery handler or isolated worker exists. Creating an empty queue or authorization RPC now would give the appearance of readiness without a valid executable target. Therefore, the isolated-lane design is recorded first; no queue rows, robot definitions, generic dispatchers, or production tasks were modified.

### Current direct database findings

- `ci_pipeline_events`, proposals, approval receipts, OIDC attestations, and conflict quarantine all currently have zero rows.
- Proposal constraints enforce branch `main`, cost exactly zero, paid fallback false, known robot roles, SHA-256 fingerprints, expiry, and state transitions.
- Attestation and receipt triggers enforce append-only/one-use behavior.
- The attestation table has no direct service-role table grants; the future verifier must write through a narrowly scoped server-only RPC rather than adding broad table grants.
- The existing shared queue has an external HTTP side-effect trigger for the two task IDs named above. Recovery must remain outside that queue.

This is an architectural hard stop, not a test failure. It prevents the new recovery mechanism from accidentally activating the existing Smart Kart/Commander dispatch path.


### Supabase security-advisor note

The current Supabase security checks return one warning: `extension_in_public` for `pg_net` installed in the `public` schema. The existing shared-queue dispatch trigger calls `net.http_post`, so do not move or reinstall the extension as an isolated cleanup without first reviewing dependent objects and the supported extension migration path. This warning is recorded as a separate hardening item; it does not justify changing the existing dispatch trigger or broadening permissions. The new recovery lane must not depend on this shared trigger.


## Implementation progress — isolated execution lane created

Applied Supabase migration `20261223013833_ci_recovery_isolated_execution_lane`.

It creates `private.ci_recovery_execution_tasks`, a non-exposed execution ledger with foreign keys to the recovery proposal, OIDC attestation, and CircleCI event. It binds the exact task ID, role, commit, catalog/path/task-payload digests, zero-cost policy, bounded attempts, and a maximum 30-minute execution window. Raw commands and prompts are not stored.

The table has RLS + FORCE RLS, no grants to `PUBLIC`, `anon`, `authenticated`, or `service_role`; only the database owner has direct table privileges. Its guard trigger prevents deletion, identity changes, invalid state transitions, stale-lease completion, and invalid reclaim attempts. Structural metadata confirms the table exists, the guard trigger is installed, and it has zero rows.

This is a dormant, isolated ledger only. No attestation writer, authorization RPC, claim RPC, worker, or catalog task is deployed. No task can be executed through this table yet. The existing generic queue and its dispatch trigger were not modified.


## Latest REDTEAM runtime review

A source-level and live-schema audit was added in `docs/REDTEAM_EVENT_BRIDGE_RUNTIME_AUDIT.md`. It confirms that Event Bridge v7 only authenticates and records events; the existing generic dispatcher v10 remains limited to its two existing task IDs; and the private recovery execution ledger is isolated and dormant. The audit also records that ingress may store events with unknown roles or missing branch/SHA, so Commander must re-evaluate all eligibility from trusted database policy before drafting a proposal. The generic queue and dispatcher must not be reused for recovery.

The next implementation gate is not "connect webhook to Commander." It is: define and review one dedicated recovery task/handler, then build the narrow proposal and verifier RPCs around that exact task. Until that catalog entry and handler exist, no authorization or dispatch path should be enabled.


## Commander AI advisory layer

The AI advisor is a separate, non-authoritative analysis component. Its provider, privacy restrictions, strict input minimization, response schema, and zero-cost fail-closed behavior are specified in `docs/COMMANDER_AI_ADVISORY_LAYER.md`.

The proposed Free-tier model is `gemini-3.5-flash-lite`, subject to project eligibility and quota. Do not send raw CircleCI payloads/logs, source code, diffs, private identifiers, credentials, approval evidence, or personal data to an unpaid model. Only a deterministic sanitizer may pass generic failure categories and fixed non-sensitive descriptions. Because unpaid Gemini content may be used to improve Google's products and may be reviewed by humans, any inability to prove safe minimization means no model call.

Gemini output is untrusted advisory text/structured data only. It has no tools or credentials and cannot create tasks, authorize repairs, approve proposals, dispatch pipelines, or overrule deterministic Commander policy. If the free model is unavailable or ineligible, Commander continues without AI; no paid fallback is permitted.
