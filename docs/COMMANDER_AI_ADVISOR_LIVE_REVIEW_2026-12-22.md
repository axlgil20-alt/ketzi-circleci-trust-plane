# Commander AI Advisor — live REDTEAM review (2026-12-22)

## Decision

Commander should use a dedicated, optional Gemini advisory adapter, with `gemini-3.5-flash-lite` as the only approved $0 candidate at this review date. The model has no tools, credentials, repository access, or authority. It may explain a sanitized failure category and suggest diagnostic areas; deterministic Commander policy remains the only source of eligibility and authorization.

The previous `gemini-2.5-flash` configuration must not be selected for new work. Google's current model documentation marks it deprecated and routes legacy API calls to `gemini-3.5-flash-lite`. Use the explicit current model ID instead of relying on silent routing.

## Live Supabase inventory — verified read-only

Project `wwdvdzasuhswjnsgkcpp` currently lists exactly three ACTIVE Edge Functions:

- `circleci-event-bridge` v7 — authenticated intake and durable event recording only; response explicitly sets `automation_triggered: false`.
- `ketzi-circleci-dispatch` v10 — existing generic dispatcher with its fixed two-task allowlist; not a recovery or AI endpoint.
- `financial-advisor` v5 — user-authenticated personal-finance advisor. It reads generic provider configuration from `KETZI_AI_API_KEY`, `KETZI_AI_MODEL`, and `KETZI_AI_CHAT_COMPLETIONS_URL`; this does not establish which model/provider secrets are currently configured. Do not reuse this endpoint for Commander.

There is no deployed `commander-ai-advisor` function. No AI credentials or secret values were read. No secrets were changed.

The current recovery ledger tables all contain zero rows: `ci_pipeline_events`, `ci_recovery_proposals`, `ci_recovery_approval_receipts`, `ci_recovery_verification_attestations`, and `private.ci_recovery_execution_tasks`. The live function catalog contains no Commander AI adapter, OIDC verifier, recovery proposal RPC, attestation writer RPC, atomic authorization RPC, or recovery claim RPC. The only matching recovery routines are guard/append-only trigger functions.

## $0 and privacy conditions

Google's current Gemini pricing page lists free input/output tokens for eligible Free-tier models, but the Free tier is limited to certain models and its content may be used to improve Google products. Google's terms warn that human reviewers may process unpaid-tier content and say not to submit sensitive, confidential, or personal information.

Therefore:
- Use only the generic, deterministic, allowlisted diagnostic envelope described in `COMMANDER_AI_ADVISORY_LAYER.md`.
- Never send raw CircleCI payloads/logs, stack traces, code/diffs, commit messages, repo names, SHAs, UUIDs, OIDC tokens, approvals, secrets, or user/customer data.
- No Google Search grounding, Maps grounding, tools, file uploads, or paid-only API features.
- Free-tier project eligibility and quota are not guaranteed. A 403/429/503, unavailable model, or ambiguous response disables the advisor for that event; Commander continues deterministically.
- No billing account, card, prepayment, paid fallback, or alternate paid provider.
- If the user does not accept the Free-tier data-use terms, keep Gemini disabled and retain deterministic analysis only.

## Required implementation order

1. Keep `COMMANDER_AI_ADVISOR_ENABLED=false`.
2. Implement the deterministic sanitizer, enum taxonomy, strict JSON schema, request-size limits, timeout, idempotency, and daily request ceiling.
3. Add a dedicated `commander-ai-advisor` Edge Function with a fixed Gemini hostname and fixed model ID; keep the API key in Supabase Edge Function Secrets only.
4. Validate the response as untrusted advisory data. No tools/function calling, task IDs, file paths, commands, URLs, approvals, or authorization fields.
5. Before any provider call, verify the actual Google project is eligible for Free-tier API access without billing. Only a synthetic non-sensitive invocation may be used for the initial controlled check.
6. Do not send real CI-derived information until the sanitizer/privacy boundary has been reviewed and the user explicitly accepts the unpaid-tier data terms.
7. Keep all Event Bridge recovery gates independent. Gemini output must never be an attestation, approval, or authorization input.

## No production changes

This review changed documentation only. It did not deploy an Edge Function, change Supabase schema/secrets, invoke Gemini, trigger CircleCI, modify the private KETZI repository, change Android, or modify any of the eight robots.

## Primary references

- Gemini pricing: https://aistudio.google.com/docs/pricing
- Gemini models and deprecations: https://aistudio.google.com/docs/models
- Gemini rate limits and project eligibility: https://aistudio.google.com/docs/rate-limits
- Gemini Additional Terms: https://ai.google.dev/gemini-api/terms
- Supabase Edge Function secrets: https://supabase.com/docs/guides/functions/secrets
- Supabase AI model inference: https://supabase.com/docs/guides/functions/ai-models
