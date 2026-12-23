# Commander AI Advisor — deployment record and enablement gates

Date: 2026-12-22
Status: deployed, deliberately hard-disabled; advisory architecture only.

## What was deployed

Supabase project `wwdvdzasuhswjnsgkcpp` now has a dedicated Edge Function:

- Name: `commander-ai-advisor`
- Version: `6`
- Status: `ACTIVE` (deployed status; not enabled for inference)
- JWT verification: `false` (custom Commander-only shared-secret authentication is enforced in-handler)
- Model candidate compiled into source: `gemini-3.5-flash-lite`
- Explicit source kill switch: `const ADVISOR_ENABLED = false`

The handler first requires a dedicated `COMMANDER_ADVISOR_CALLER_SECRET` (minimum 32 characters) in `x-commander-internal-token`, then returns `503 advisor_disabled` while the source kill switch remains false. The endpoint cannot invoke Gemini while that hard-coded switch remains false. The secret has not been provisioned or inspected.

No Gemini key was read, created, changed, or transmitted. No request was sent to Google. No CircleCI event or real CI payload was sent to the advisor.

## Scope of this implementation

The isolated handler contains:
- POST-only interface and bounded request/response bodies.
- An allowlisted five-field Commander request envelope: a bounded event key (hashed immediately and never sent to Google), plus four diagnostic enums: failure category, provider status class, evidence completeness, and deterministic policy retryability. Only the four enums reach Google.
- Rejection of extra properties and arbitrary free-form text.
- Fixed Gemini hostname and fixed model identifier.
- Strict structured response schema with enumerated fields only.
- Output validation and deterministic post-filtering.
- A retry advisory is only representable for a complete, policy-approved CI infrastructure retry candidate; model output cannot authorize a retry or repair.
- Fixed server-authored explanations; no model-authored shell commands, paths, task IDs, URLs, tool calls, approvals, or capabilities.

## Important incomplete controls — do not enable yet

This is not yet connected to Commander or Event Bridge. Before the kill switch can be removed, implementation must add:

1. Server-side per-event idempotency and a durable request ceiling / daily quota.
2. Service-to-service authorization restricted to the Commander runtime identity. JWT verification alone is not a sufficient authorization policy for enabling an internal advisor endpoint.
3. A deterministic sanitizer at the Commander boundary, with proof that only the four enumerated fields can cross the boundary.
4. Explicit user acceptance of Google Free-tier data-use terms before any real CI-derived data is sent.
5. Confirmation in the actual Google AI Studio project that the Free tier is available for this exact project and model, without billing.
6. An operational kill switch that can be disabled without redeploying, but cannot be enabled by a client request or an LLM.
7. A policy rule that Gemini failure, timeout, malformed output, quota exhaustion, 403, 429, or 5xx results in deterministic fallback and never affects CI intake or authorization. The endpoint now marks provider failures as unavailable per event and does not retry them.

No real CircleCI payload, logs, code, diffs, source identifiers, branch names, commit SHAs, workflow/job/run IDs, OIDC tokens, approval data, secrets, or personal/financial data may be sent to Gemini Free tier. Google says Free-tier content may be used to improve products; human reviewers may process it. The Free-tier availability is also project/account dependent and may be denied even when model metadata is visible.

## Provider selection

`gemini-3.5-flash-lite` is a currently documented stable model. Google's current pricing page lists Free-tier input and output tokens for this model, and states that Free-tier content is used to improve products. This does not guarantee that this particular Google project is eligible. If project eligibility is denied, stop; do not attach billing, add a card, buy prepay, or switch to a paid model.

## Verified deployment result

Supabase returned:
- function slug: `commander-ai-advisor`
- deployed version: `6`
- status: `ACTIVE`
- `verify_jwt=false` (custom Commander-only token required in-handler)
- deployment source digest: `baa2d95d0988a3b8c8c0b798372da69e6f936e83fa6df38a1cbc98dc06987810`

The deployment result verifies publication of version 4, not runtime inference. No tests or synthetic inference calls were run, consistent with the architecture-first instruction.

## Non-changes

No changes to the eight robots, private KETZI repository, Android app, Event Bridge v7, generic dispatcher v10, database schema, CircleCI settings, or production task catalog. No autonomous execution enabled. No billing or paid service activated.

## References

- Gemini model list: https://aistudio.google.com/docs/models
- Gemini pricing: https://aistudio.google.com/docs/pricing
- Gemini API terms: https://ai.google.dev/gemini-api/terms
- Gemini Free-tier eligibility discussion and Google response: https://discuss.ai.google.dev/t/ai-studio-shows-free-tier-but-gemini-api-generation-returns-http-403/211152
- Supabase Edge Function secrets: https://supabase.com/docs/guides/functions/secrets
- Supabase Edge Function authentication: https://supabase.com/docs/guides/functions/auth


## Version 6 — service identity, durable idempotency, and daily ceiling

Version 5 is deployed but remains hard-disabled for inference.

- A custom internal credential is required in `x-commander-internal-token`. The expected value is read only from `COMMANDER_ADVISOR_CALLER_SECRET`; values shorter than 32 characters are treated as unconfigured. The credential is not provisioned, retrieved, or exposed in this work.
- Platform JWT verification is disabled because this is a server-to-server endpoint; the function performs its own mandatory authentication before parsing any request. Missing auth configuration returns 503; invalid credentials return 401.
- The request envelope contains an event key plus four strict enums. The event key is SHA-256 hashed immediately and is never sent to Gemini. Only the four enums reach Google.
- New private tables: `private.commander_ai_advisory_requests` and `private.commander_ai_advisory_daily_usage`. Both have RLS and FORCE RLS enabled, no direct grants (including service_role), and no policies.
- Three public-schema RPCs are executable only by `service_role`: `commander_ai_advisory_begin`, `commander_ai_advisory_complete`, and `commander_ai_advisory_unavailable`. They are SECURITY DEFINER with an empty search_path. Anonymous, authenticated, and PUBLIC execution is revoked.
- Idempotency binds an event-key digest to a digest of the four enums plus policy version and model ID. Replays return cached enum results; changed input/policy/model for the same event is a conflict; concurrent pending work is not duplicated.
- Daily usage is serialized by a transaction advisory lock and capped at 50 accepted unique event keys per UTC day. Failed provider attempts are marked unavailable and do not trigger automatic retries.
- No raw event key, request body, prompt, provider response, CI log, code, repository identifier, SHA, UUID, approval evidence, token, or secret is stored in these advisory tables.
- The request ceiling is currently a hard-coded database limit of 50/day. A pending reservation older than 45 seconds is marked unavailable on the next duplicate request; this prevents a crashed invocation from remaining permanently pending. Retention cleanup for expired rows is not yet scheduled; rows carry a 30-day expiry marker.

The deployment is not connected to Commander/Event Bridge. `ADVISOR_ENABLED=false` remains a source-level kill switch. No Gemini API request has been made. The Gemini key and Commander caller secret have not been read, created, or changed.

## Remaining gates

1. Provision a high-entropy Commander caller secret through Supabase's secret manager and securely deliver it to the Commander runtime; never put it in GitHub or chat.
2. Add the deterministic sanitizer and invoke this endpoint from Commander, while keeping the endpoint hard-disabled.
3. Confirm Google AI Studio Free-tier eligibility for this exact project/model without billing, and obtain explicit user acceptance of Google's Free-tier data-use terms before any inference.
4. Decide and implement bounded retention cleanup for expired advisory records.
5. Only then consider a controlled synthetic non-sensitive inference; do not enable real CI-derived inputs until privacy review is complete.


Version 6 follow-up: the idempotency input digest now includes the policy version and model identifier as well as the four sanitized enums. This prevents a cached response from being reused across a policy/model change. The pending reservation is also fail-closed after 45 seconds when the same event is seen again. The original private-schema RPC prototypes were removed; only the three service_role-only public RPC entry points remain.
