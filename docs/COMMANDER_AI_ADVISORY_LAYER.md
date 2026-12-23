# Commander AI Advisory Layer — Provider, Privacy, and Authority Contract

Status: architecture specification only. No model invocation, provider credential, deployment, or autonomous execution is enabled by this document.

## Decision

Commander will have an AI advisory component. The AI is a specialist analyst for CI evidence; it is not the Commander authority, robot orchestrator, approval engine, or repository operator.

Preferred zero-cost candidate: Google Gemini Developer API model `gemini-3.5-flash-lite`, Free tier, text-only, subject to the project's actual model eligibility and rate limits. Google currently lists this model as free of charge for input/output tokens on its Free tier and describes it as cost-efficient for high-volume agentic tasks and simple data processing. The same pricing page states Free-tier content may be used to improve Google products; the Additional Terms state human reviewers may process unpaid-tier inputs/outputs and explicitly warn not to submit sensitive, confidential, or personal information.

The existing `gemini-2.5-flash` model string must not be treated as the forward configuration: Google's current deprecation page says it is deprecated and API requests route to `gemini-3.5-flash-lite`. Configure the current explicit model ID rather than relying on silent legacy routing.

Free-tier eligibility, quota, availability, and continued pricing are provider-controlled and cannot be guaranteed by architecture. If the project is ineligible, quota is exhausted, the model is unavailable, or any response is ambiguous, the AI advisor is skipped. No paid tier, billing account, card, prepay, paid fallback, or alternate paid provider is allowed.

## Privacy boundary for a $0 Free-tier model

Because Google states that unpaid-tier content may be used to improve products and may be reviewed by humans, the free-tier Gemini advisor must not receive:
- Raw CircleCI webhook payloads, raw CI logs, stack traces, source code, diffs, commit messages, branch names, or private repository identifiers.
- Tokens, API keys, environment values, secrets, user identifiers, personal data, customer data, or financial data.
- Approval evidence, OIDC JWTs, workflow/job/run UUIDs, full commit SHAs, private project identifiers, or any credential-bearing URL.

Before an AI request, a deterministic sanitizer/classifier may produce only a minimal, generic diagnostic envelope such as:
- allowlisted failure category enum (e.g. `DEPENDENCY_RESOLUTION`, `BUILD_CONFIGURATION`, `TEST_FAILURE`, `CI_INFRASTRUCTURE`, `AUTHORIZATION_OR_QUOTA`, `UNKNOWN`);
- normalized provider HTTP status class, if present;
- whether required evidence is present/missing;
- coarse retryability label computed by policy;
- a short fixed, non-sensitive description selected from a server-side dictionary.

Do not include arbitrary log excerpts even after regex redaction. Redaction is not a sufficient guarantee that source, secrets, or proprietary information have been removed. If safe minimization cannot be proven, do not call the model.

## Strict separation of responsibilities

### Deterministic Commander policy engine
The policy engine—not the LLM—must:
- Authenticate and persist CircleCI evidence.
- Resolve exact project, workflow, job, branch, commit, freshness, status, and deduplication identity.
- Classify eligibility using a versioned server-side allowlist and task catalog.
- Enforce cost ceiling USD 0, paid fallback false, protected paths, task limits, and all approval/attestation gates.
- Create, reject, or quarantine proposals.
- Control whether Builder can receive a task capability.

### Gemini advisory component
Gemini may:
- Explain a generic, sanitized failure category in plain language.
- Suggest likely diagnostic areas from a fixed list.
- Recommend whether the deterministic policy should classify the event as retry candidate, human intervention, or unknown.
- Return a compact structured JSON analysis with confidence and rationale limited to sanitized inputs.

Gemini must not:
- Call tools, browse, execute code, write files, edit GitHub, invoke Supabase RPCs, dispatch CircleCI, or message robots.
- Choose or invent task IDs, repositories, branches, SHAs, file paths, commands, secrets, or approval identities.
- Approve a proposal, attest an OIDC token, authorize execution, change task status, or overrule deterministic policy.
- Turn a transient failure into a code-repair authorization.
- Receive a capability token or service credential.

### Output validation
Treat every model response as untrusted data. Require:
- Strict JSON schema with enumerated values only.
- Maximum input/output sizes, timeout, and one request per event/proposal key.
- No free-form tool/function call fields.
- Server-side validation and enum allowlists.
- Unknown/malformed output => `UNKNOWN` and human review; never fail open.
- Persist model ID, policy version, sanitized-input digest, output digest, timestamp, and usage metadata; do not persist raw prompt content or raw provider response unless separately approved.
- Model advice is a non-authoritative annotation. It is never evidence for approval or permission.

## Proposed request/response shape

Input to the model (illustrative shape, not an active endpoint):
```json
{
  "schema_version": "commander-ai-advisory-v1",
  "failure_category": "DEPENDENCY_RESOLUTION",
  "provider_status_class": "none",
  "evidence_completeness": "complete",
  "policy_retryability": "not_retryable",
  "safe_context": "A CI dependency installation step failed."
}
```

Expected response:
```json
{
  "classification": "human_review",
  "likely_area": "dependency_configuration",
  "rationale": "The available sanitized evidence points to dependency resolution, but does not identify a safe automatic repair.",
  "confidence": "medium",
  "suggested_next_step": "Review dependency source and lockfile policy."
}
```

The response schema must reject arbitrary task IDs, paths, shell commands, tool calls, URLs, and authorization fields.

## Provider integration design

- Implement a dedicated `commander-ai-advisor` adapter, separate from the existing financial-advisor provider configuration.
- Keep Gemini API key in Supabase Edge Function Secrets only; never in GitHub, browser/mobile code, database rows, webhook payloads, or logs.
- Use direct HTTPS to the Gemini Developer API with a fixed allowlisted hostname and fixed model ID `gemini-3.5-flash-lite`.
- No Google Search grounding, Maps grounding, file upload, context caching, batch, flex, priority, or paid-only features.
- Configure an explicit hard-stop cost policy: no billing linked, no paid key, no automatic provider switch, no retry storm. At provider error/quota exhaustion, persist a non-sensitive `AI_ADVISOR_UNAVAILABLE` annotation and continue deterministic Commander operation.
- Apply bounded requests, output tokens, timeout, per-event idempotency, and an independent daily request ceiling. The AI call is optional and never blocks intake or security review.
- Keep API keys and server credentials in Edge Function secrets. Supabase documents that secret keys bypass RLS and must never be exposed in client code or source control.

## Integration sequence

1. Add this advisory contract and version the input/output schema.
2. Implement a deterministic sanitizer and failure taxonomy first. No Gemini call yet.
3. Implement the dedicated adapter behind `COMMANDER_AI_ADVISOR_ENABLED=false` and `COMMANDER_AI_PROVIDER=gemini`; absence of configuration means disabled.
4. Add strict schema validation, per-event idempotency, request ceilings, privacy-safe telemetry, and fail-closed behavior.
5. Only after confirming the actual Google project has Free-tier eligibility and a no-billing configuration, enable a single controlled advisory invocation using synthetic, non-sensitive diagnostic data.
6. Review the privacy and output handling before any real CI-derived input. Until the user explicitly accepts the Free-tier data-use terms and the sanitization boundary is verified, keep AI disabled for real event data.
7. AI remains advisory even after enablement. The deterministic authorization/approval chain is unchanged.

## Existing KETZI state observed

- Supabase project currently lists three ACTIVE Edge Functions: `financial-advisor` v5, `circleci-event-bridge` v7, and `ketzi-circleci-dispatch` v10.
- `financial-advisor` currently reads generic provider configuration from `KETZI_AI_API_KEY`, `KETZI_AI_MODEL`, and `KETZI_AI_CHAT_COMPLETIONS_URL`; it is user-authenticated and has a server-side quota RPC. The deployed source inspection does not establish which provider/model values are configured in secrets.
- `circleci-event-bridge` is intake-only and returns `automation_triggered: false`.
- No dedicated Commander AI advisory function was found in the current Edge Function inventory.
- No AI credentials or secret values were read or changed as part of this architecture work.

## Non-negotiable authority rule

Gemini can advise Commander. Gemini cannot be Commander. Commander cannot self-approve. Builder cannot self-authorize. QA and Release Guardian remain independent gates. No LLM output can create a permission, task capability, or execution record.


## Live deployment update — 2026-12-22

A dedicated Supabase Edge Function `commander-ai-advisor` has now been deployed at version 4 with `verify_jwt=true`. It is deliberately hard-disabled in source via `const ADVISOR_ENABLED = false`; the handler exits before parsing a request or reading a Gemini key. No Gemini API call has been made, and no key or secret was read or changed.

The implementation accepts only a four-field enumerated diagnostic envelope and validates a strict enum-only response. It is not connected to Commander or Event Bridge yet. Before enablement, it still requires service-to-service identity authorization, durable per-event idempotency, a server-side request ceiling, verified project-level Free-tier eligibility, and explicit acceptance of Google's Free-tier data-use terms.

See [COMMANDER_AI_ADVISOR_DEPLOYMENT_RECORD_2026-12-22.md](COMMANDER_AI_ADVISOR_DEPLOYMENT_RECORD_2026-12-22.md) for the exact deployed version and remaining gates. The model candidate remains `gemini-3.5-flash-lite`: Google's current model/pricing docs list it as stable and show Free-tier input/output as free of charge, but Free-tier availability is project/account-dependent and Free-tier content may be used to improve Google's products. No billing/card/prepayment/paid fallback is permitted.
