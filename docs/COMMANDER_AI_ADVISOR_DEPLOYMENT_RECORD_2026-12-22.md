# Commander AI Advisor — deployment and integration record

Date: 2026-12-22
Status: deployed, connected to Commander source as an optional adapter, but inference remains hard-disabled.

## Selected AI and authority boundary

- Model: `gemini-3.5-flash-lite`.
- Role: non-authoritative diagnostic advisor to Commander.
- Commander policy remains authoritative.
- Gemini cannot access tools, select task IDs or paths, authorize Builder, approve proposals, enqueue tasks, dispatch robots, publish changes, or alter Event Bridge state.
- The adapter discards model-authored prose and accepts only four validated enums. Commander recomputes policy independently.

## Supabase Edge Function

- Project: `wwdvdzasuhswjnsgkcpp`
- Function: `commander-ai-advisor`
- Deployed version: `7`
- Status: `ACTIVE` (deployment status only)
- Platform JWT verification: `false`; the handler enforces a dedicated Commander-only shared secret before parsing requests.
- Source kill switch: `const ADVISOR_ENABLED = false`.
- Source digest: `452253fb06eee66a79a10a8a2a1c3f93430f2a9343297620854448eb745d1728`.

The handler requires `COMMANDER_ADVISOR_CALLER_SECRET` (minimum 32 characters) in the `x-commander-internal-token` header. The secret has not been provisioned, read, or changed. Missing secret returns 503; invalid secret returns 401. Even with correct authentication, the hard-coded kill switch returns 503 before parsing the request or reading the Gemini API key.

No Gemini API key was read, created, changed, or transmitted. No request was sent to Google.

## Durable idempotency, quota and retention

The following database objects exist:

- `private.commander_ai_advisory_requests`
- `private.commander_ai_advisory_daily_usage`
- `public.commander_ai_advisory_begin`
- `public.commander_ai_advisory_complete`
- `public.commander_ai_advisory_unavailable`

Security metadata inspected after migration:

- Both private tables have RLS and FORCE RLS enabled, no policies, and no direct table grants to anon, authenticated, or service_role.
- The three public RPCs are SECURITY DEFINER with an empty `search_path`.
- RPC EXECUTE is granted to service_role only; anon/authenticated are denied.
- The function's service_role client can invoke the RPCs without direct table access.

Behavior:

- Idempotency binds an event-key SHA-256 digest to the digest of the four enum fields, policy version, and model ID.
- Same event and same input returns cached enum output; same event with changed input/policy/model is rejected as a digest conflict.
- Concurrent duplicate reservations do not start a second inference.
- A pending reservation older than 45 seconds becomes unavailable when encountered again; no automatic retry is launched.
- Daily usage is serialized by a transaction advisory lock and capped at 50 accepted unique event keys per UTC day.
- Request digests expire after 30 days; daily counters expire after 35 days. Lazy cleanup runs during the next authorized `commander_ai_advisory_begin` call; no scheduler or paid service is required.
- Only hashes, enum metadata and enum results are stored. No raw event ID, payload, prompt, provider response, CI log, code, repository name, branch, SHA, UUID, approval evidence, OIDC token or secret is stored in the advisory tables.

Latest migration: `20261223020759_commander_ai_advisor_bounded_retention_cleanup`.

## Commander source integration

The private KETZI repository `ketzi-ai-studio/New-new-import.`, branch `main`, now contains an optional adapter in `robots/commander_ci_event_review.py`.

- Latest adapter hardening commit: `bf71051a2ee77973bf4a1e9fed55035a8cbffbf7`.
- The existing manual `factory-ci-event-review` job invokes Commander triage and already references the restricted CircleCI context `ketzi-event-bridge-review`.
- The adapter makes no request unless `COMMANDER_ADVISOR_ENABLED=true` and `COMMANDER_ADVISOR_CALLER_SECRET` is present with at least 32 characters.
- It considers only failed/error events on `main`, with a maximum of three advisor events per review run.
- Because webhook metadata contains no root-cause logs, the current safe envelope uses `TEST_FAILURE` for failed QA-role jobs, `QUALITY_GATE_FAILURE` for failed independent review roles, and `UNKNOWN` for other roles; provider status remains `none`, evidence `partial`, and retryability `human_only`. The event key is sent only to the private Supabase endpoint, which hashes it before persistence; Gemini receives only the four enum values.
- The adapter rejects redirects, caps response size/time, validates the exact output enums, discards model-authored prose, and treats endpoint/provider failures as unavailable.
- AI output is recorded only in the Commander report. It does not change event state, triage decisions, Builder authorization, or dispatch.

The CircleCI context exists in the job configuration, but no new secret values were provisioned or read. To prepare a later controlled activation, an owner would need to add the caller secret to the restricted context and set the opt-in flag there. Do not do so until all provider/privacy gates are satisfied.

## Provider and privacy gates

Google's current model documentation lists Gemini 3.5 Flash-Lite as generally available. Free-tier eligibility is account/project dependent; free-tier content may be used to improve Google products. No billing or card is permitted.

Before any inference:
1. Confirm this exact Google AI Studio project is eligible for the free tier without billing.
2. Obtain explicit acceptance of Google's applicable Free-tier data-use terms.
3. Provision a dedicated Gemini key only in Supabase Edge Function secrets; do not reuse KETZI's financial-advisor credential.
4. Provision the Commander caller secret securely in Supabase and the restricted CircleCI context.
5. Review and deliberately change the server-side hard kill switch in a separate deployment.
6. Start with synthetic, non-sensitive enum-only input; do not send real CI logs, source code or repository identifiers.

If Free-tier access is unavailable, stop. Do not attach a card, enable billing, buy credits, or fall back to a paid model.

## Five-stage Event Bridge status

1. Factory audit: completed; existing Commander event-review path and policy boundaries inspected.
2. Event ledger: `public.ci_pipeline_events` exists with RLS/FORCE RLS and no anon/authenticated access.
3. Webhook intake: `circleci-event-bridge` is deployed at v7, validates CircleCI HMAC-SHA256 v1, stores one event per event ID, and quarantines ID/digest conflicts. It never dispatches.
4. Commander connection: manual deterministic triage exists; optional Gemini adapter is now connected in source but remains disabled. No real event delivery was confirmed; the event ledger was empty at the last inspected status query.
5. Deployment: CircleCI configuration contains a manual `deploy-event-bridge` workflow with an approval hold and restricted `ketzi-supabase-deploy` context. `run_mode` defaults to `disabled`; no deployment workflow was triggered. This is approval-gated manual deployment, not automatic deployment on every push.

## CircleCI deploy workflow correction

A review of the private KETZI `.circleci/config.yml` found that the Event Bridge deploy job previously uploaded the HMAC signing secret but omitted the required `CIRCLECI_EXPECTED_PROJECT_SLUG` setting. The job now pins and validates:

- `SUPABASE_PROJECT_REF=wwdvdzasuhswjnsgkcpp`
- `CIRCLECI_EXPECTED_PROJECT_SLUG=github/ketzi-ai-studio/New-new-import.`

Both values are written to the Supabase Edge Function secret store by the deployment job before it deploys only `circleci-event-bridge`. The existing `ketzi-supabase-deploy` context supplies the Supabase access token and HMAC secret. The workflow remains manual-only, branch-filtered to `main`, approval-gated, and disabled on ordinary pushes. No pipeline was triggered.

KETZI repo config commit: `780b79ccfa0375982f57ec5cf6d130a8311db6e9`.
Event Bridge documentation commit: `66206210de30af86a6f983169cfd04cdf4439276`.

## Event Bridge v8 — atomic persistence

A timing review against CircleCI's documented webhook response window found that the v7 duplicate/conflict path could make up to three sequential REST calls. Version 8 now sends one PostgREST RPC request to `public.ci_event_bridge_record` with a 4.5-second client deadline.

The RPC performs event insertion, duplicate digest comparison, and conflict quarantine in one Postgres transaction. It validates the exact project UUID and slug plus event type/status/shape, identifiers, role, timestamp and digest. Same ID+digest returns `duplicate`; same ID with a different digest records only the old/new payload hashes and event metadata in quarantine. It never stores the raw webhook body and never dispatches automation.

Verified live security metadata: SECURITY DEFINER, empty `search_path`, EXECUTE for service_role only; anon/authenticated cannot execute. The live v8 Edge Function source was compared with `supabase/functions/circleci-event-bridge/index.ts` on KETZI `main` and the contents match.

- Function: `circleci-event-bridge` v8
- Source digest: `b30e1e9653bebc40155d014eb36093275e069b6d8be15f4305510fb3519e5989`
- Database migrations: `20261223021041_ci_event_bridge_atomic_record_rpc`, `20261223021050_ci_event_bridge_atomic_record_validation_hardening`
- KETZI code sync commit: `391f90fd3a1554791cbaaba37763483133bfb2ec`
- Migration source commits: `ac1b5f5fa5b33a29890c39874b643351abe7a393`, `c3c8b8b903991346576dcb3d09d09565f09adb17`
- Documentation commit: `72bb37fbf803e72d747d6a8e2ec033bfedab6459`

The CircleCI deployment workflow has not been run, and no live webhook was sent. The database event ledger remains empty at the latest inspection.

## Safety non-changes

- No changes to the eight robot definitions or `robots/registry.json`.
- No Android, Smart Kart, GLAM, Comunidad, Finanzas, Room, APK, or production application changes.
- No changes to generic dispatcher v10 or its two-task allowlist.
- No recovery task was enqueued; no Builder assignment was authorized.
- Autonomous execution remains disabled.
- No CircleCI workflow was triggered, no Gemini request was made, and no billing/card/paid service was activated.

## References

- CircleCI outbound webhooks: https://circleci.com/docs/guides/integration/outbound-webhooks/
- Supabase Edge Function authentication: https://supabase.com/docs/guides/functions/auth
- Supabase Edge Function secrets: https://supabase.com/docs/guides/functions/secrets
- Gemini 3.5 Flash-Lite: https://docs.cloud.google.com/gemini/platform/models/guides/gemini-3-5-flash-lite
- Gemini API pricing: https://ai.google.dev/gemini-api/docs/pricing


## Advisor v7 update

Version 7 adds the enum `QUALITY_GATE_FAILURE`. Commander deterministically derives `TEST_FAILURE` only from a failed QA-role job and `QUALITY_GATE_FAILURE` from failed independent review roles (REDTEAM, ANALYZE, DEBUG, Release Guardian). Builder, Commander and Scout failures remain `UNKNOWN` because webhook completion metadata does not prove their root cause. Evidence completeness remains `partial` and retryability remains `human_only`; therefore model output cannot suggest an autonomous retry or repair. The function remains hard-disabled.
