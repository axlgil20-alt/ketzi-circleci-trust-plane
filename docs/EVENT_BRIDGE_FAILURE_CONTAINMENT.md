# CircleCI Event Bridge — failure containment and recovery architecture

Status: design only. The intake Edge Function is deployed, but recovery remains disabled. This document does not grant execution authority.

## Design objective

Convert CircleCI delivery events into trustworthy, auditable incident records, then into narrowly scoped human-approved repair proposals. A webhook is evidence of an event, never permission to execute a task.

## Five-stage delivery plan

### Stage 1 — Factory and trust-boundary audit
- Inventory the existing eight robot roles, actual registered handlers, closed task catalog, queue RPCs, dispatcher, leases, and approval states.
- Distinguish template readiness, handler registration, real execution evidence, and blocked/not-implemented capabilities.
- Freeze the existing robot registry and Android/Supabase application behavior.
- Capture exact project, repository, branch, config source, and checkout source identities.

### Stage 2 — Event ledger
- Store the external CircleCI event ID as the idempotency key.
- Store project/pipeline/workflow/job identifiers, status, source branch/SHA, timestamp, role mapping, and SHA-256 of the exact raw body.
- Preserve unknown or incomplete fields as unknown; never infer a branch or commit.
- Deduplicate identical deliveries. If the same event ID arrives with a different payload digest, persist an append-only conflict-quarantine record; never overwrite the original event.
- Preserve source facts; keep processing state separate from source facts.

### Stage 3 — Authenticated webhook intake
- Verify HMAC-SHA256 over the exact raw request body before parsing JSON.
- Accept only the newest supported signature version; reject downgrade and malformed signature headers.
- Enforce exact project UUID and project slug, bounded body size, strict content type, known event types, and UUID/SHA formats.
- Return 2xx for identical duplicates and for conflicts only after the conflicting digest is durably quarantined. Return retryable 5xx only when durable storage is unavailable. CircleCI retries non-2xx deliveries, so a permanent identity collision must not create an endless retry loop.
- Do not execute code, parse commands, invoke a model, enqueue a task, or trust payload-supplied role names.
- Subscribe to both job-completed and workflow-completed, but only job-level failed/error events can become repair candidates. Workflow-level completion is context, not a substitute for failed-job evidence.

### Stage 4 — Commander review and repair proposal
- Commander reads authenticated event records and independently retrieves CircleCI job details/log references where available.
- Classify failures into deterministic, environment/quota, transient/flaky, policy/security, or insufficient-evidence classes.
- Treat retry as distinct from repair. A retry is allowed only for a known transient class, with a bounded retry count and no source change.
- Commander may create an immutable proposal draft only if a task already exists in the reviewed closed catalog and its role/domain/paths match.
- A proposal contains one task ID, one base SHA, exact catalog and path-allowlist fingerprints, evidence digest, zero-dollar ceiling, no paid fallback, and a short expiry.
- If no existing catalog task is appropriate, stop and request an operator-reviewed catalog change. Never invent a task ID or widen paths. Current `robots/tasks/catalog.json` inspection found no Event Bridge/webhook/recovery repair task; therefore Commander must not create or dispatch a recovery proposal for this subsystem yet.

### Stage 5 — Independent authorization and dispatch
- The operator approves a dedicated CircleCI approval job.
- A trusted verifier independently calls CircleCI API v2 and verifies the exact workflow/job record, type=approval, status=success, and approved_by against a server-side allowlist.
- The verifier validates the OIDC V3 signature against the organization issuer/JWKS and exact issuer, audience, time bounds, org/project, job-id, workflow-id, run-id, checkout source/ref, and config source/ref. V3 pipeline-id is the pipeline definition ID; it is not the pipeline run ID.
- The verifier writes a one-use, maximum-five-minute attestation. No caller-provided approved=true or oidc_verified=true is trusted.
- One Postgres transaction locks proposal, event, and attestation; rechecks all bindings and expiry; inserts the immutable approval receipt; inserts exactly one queue task; and consumes the proposal/attestation. Idempotent retry returns the existing result.
- Dispatcher accepts only the resulting proposal/task UUID and loads task parameters from the database. It never accepts arbitrary shell, prompt, path, role, task ID, or SHA from the caller.

## Additional containment controls

### Event delivery and ordering
- CircleCI retries non-2xx deliveries and can duplicate events. Event processing must be idempotent and tolerate out-of-order workflow/job events.
- A reused event ID with a different raw-body digest is a security incident, not a retryable storage error. Persist both digests and the minimal project/event identity in `ci_webhook_delivery_conflicts`, acknowledge only after the quarantine insert succeeds, and never replace the original ledger row.
- Do not persist raw webhook bodies in the conflict ledger; hashes and minimal identifiers are sufficient for collision evidence.
- Keep source facts immutable. Derive current incident state from job/workflow identities and timestamps rather than arrival order.
- Reconciliation may query CircleCI API for missed deliveries, but may only add evidence; it cannot approve or dispatch.

### Retry and circuit breaker
- Use a bounded retry budget per event and per task.
- Never retry authentication failures, policy denials, invalid signatures, project/ref mismatches, stale SHA, or catalog fingerprint mismatches.
- After repeated transient provider/storage errors, open a circuit breaker and alert; do not create a repair proposal while evidence services are unavailable.

### Queue isolation
- Recovery proposals must not be visible to the generic worker poller until the atomic authorization transaction has committed.
- The final transaction must insert a task whose task ID is already in the reviewed catalog and whose task parameters are derived from immutable DB rows.
- If the existing queue cannot express proposal provenance or enforce worker/task binding, add a narrow mapping/authorization record or dispatcher-specific claim path rather than weakening the existing queue.
- Do not use generic ketzi_factory_enqueue as an authorization primitive. It creates a pending task; it does not prove human approval or OIDC identity.

### Failure handling
- Invalid webhook signature: reject, no ledger write.
- Duplicate same ID and same digest: acknowledge, no second row.
- Duplicate same ID and different digest: persist a conflict-quarantine row, acknowledge with 2xx after durable persistence, alert, and do not process the conflicting payload.
- Unknown job or role: quarantine for manual review.
- Missing branch/SHA or stale commit: block proposal.
- CircleCI API unavailable, approver not allowlisted, invalid OIDC signature/claims, expired attestation, or changed catalog: fail closed.
- Database commit outcome uncertain: reconcile by idempotency key and return existing committed identity; never blindly enqueue again.

## Explicit non-goals
- No autonomous recovery in this rollout.
- No changes to the eight robot definitions or registry.
- No changes to Android or KETZI production business logic.
- No paid model, paid runner, card, billing, or paid fallback.
- No execution from webhook payload text.
- No generic repair task or widened path allowlist.

## Current implementation facts
- ci_pipeline_events ledger is deployed.
- circleci-event-bridge Edge Function v6 is active. It authenticates raw-body HMAC, checks exact project UUID and the currently configured project slug, deduplicates by event ID, compares payload digests, and durably quarantines a digest collision before acknowledging it with 2xx. `ci_webhook_delivery_conflicts` is append-only, forced-RLS, service-role INSERT-only, and currently empty.
- Project slug identity remains a deployment gate: CircleCI documents different slug forms for GitHub OAuth (`github/` or `gh/`) and GitHub App (`circleci/<org-id>/<project-id>`). Edge Function v7 requires the exact `CIRCLECI_EXPECTED_PROJECT_SLUG` environment setting and fails closed if it is absent. Populate it only from Project Settings or an authenticated CircleCI project/pipeline response before webhook subscription. Do not broaden the allowlist to accept multiple guessed slugs.
- Commander currently performs read/triage only and never enqueues recovery.
- Proposal, approval-receipt, and one-use attestation schemas are deployed empty and locked.
- OIDC diagnostic job only decodes claims and explicitly does not verify signatures.
- CircleCI API approval verifier, OIDC signature/JWKS verifier, proposal creation RPC, atomic authorization/enqueue RPC, and proposal-bound dispatcher are not implemented.
- No webhook delivery is confirmed; no event, proposal, receipt, or attestation is present.
- Autonomous execution remains disabled; target cost is USD 0.00.


## Delivery contract refinement — December 2026

The deployed conflict-quarantine ledger was added in migration `ci_webhook_delivery_conflict_quarantine`. It stores the event ID, original and incoming SHA-256 digests, project identity, event type, and receipt time; it never stores the raw webhook body. The service role can INSERT but cannot SELECT through table grants; anonymous/authenticated roles have no access. RLS is enabled and forced. Updates and deletes are rejected by an append-only trigger.

Edge Function v7 is active with `verify_jwt=false` because the function authenticates CircleCI using its own raw-body HMAC verification. The project slug is no longer hardcoded: the function requires `CIRCLECI_EXPECTED_PROJECT_SLUG` and returns 503 until the operator sets the exact authoritative slug. A same-ID/same-digest retry returns 202 as an ignored duplicate. A same-ID/different-digest delivery is durably quarantined and then returns 202; if quarantine persistence fails, the function returns 503 so CircleCI can retry. No Commander action or queue operation is invoked by either path.


## Closed-catalog compatibility check

The current private-repository task catalog was inspected on `main`. Its eight task IDs do not include a CircleCI Event Bridge, webhook, or recovery-repair task. The existing `FACTORY_DISPATCH_PROVENANCE` task is already marked completed and is not a substitute for an Event Bridge repair scope. Do not reuse it, change task status, or create a proposal against it. Stage 4 proposal creation remains blocked until an operator reviews and explicitly adds a narrow, zero-cost task with exact role/domain/path bounds and evidence requirements.
