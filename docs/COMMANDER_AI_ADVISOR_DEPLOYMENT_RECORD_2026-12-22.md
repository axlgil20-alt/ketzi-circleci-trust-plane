# Commander AI Advisor — deployment record and enablement gates

Date: 2026-12-22
Status: deployed, deliberately hard-disabled; advisory architecture only.

## What was deployed

Supabase project `wwdvdzasuhswjnsgkcpp` now has a dedicated Edge Function:

- Name: `commander-ai-advisor`
- Version: `4`
- Status: `ACTIVE` (deployed status; not enabled for inference)
- JWT verification: `true`
- Model candidate compiled into source: `gemini-3.5-flash-lite`
- Explicit source kill switch: `const ADVISOR_ENABLED = false`

The handler returns `503 advisor_disabled` before parsing the request or reading any Gemini API key. Therefore this deployment cannot invoke Gemini while the hard-coded kill switch remains false, regardless of any environment secret that may exist.

No Gemini key was read, created, changed, or transmitted. No request was sent to Google. No CircleCI event or real CI payload was sent to the advisor.

## Scope of this implementation

The isolated handler contains:
- POST-only interface and bounded request/response bodies.
- An allowlisted four-field diagnostic envelope: failure category, provider status class, evidence completeness, and deterministic policy retryability.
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
7. A policy rule that Gemini failure, timeout, malformed output, quota exhaustion, 403, 429, or 5xx results in deterministic fallback and never affects CI intake or authorization.

No real CircleCI payload, logs, code, diffs, source identifiers, branch names, commit SHAs, workflow/job/run IDs, OIDC tokens, approval data, secrets, or personal/financial data may be sent to Gemini Free tier. Google says Free-tier content may be used to improve products; human reviewers may process it. The Free-tier availability is also project/account dependent and may be denied even when model metadata is visible.

## Provider selection

`gemini-3.5-flash-lite` is a currently documented stable model. Google's current pricing page lists Free-tier input and output tokens for this model, and states that Free-tier content is used to improve products. This does not guarantee that this particular Google project is eligible. If project eligibility is denied, stop; do not attach billing, add a card, buy prepay, or switch to a paid model.

## Verified deployment result

Supabase returned:
- function slug: `commander-ai-advisor`
- deployed version: `4`
- status: `ACTIVE`
- `verify_jwt=true`
- deployment source digest: `a5f44f56e7079ed1c574f02c90ffa6b650ade400edad849791989bb3e101ad0b`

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
