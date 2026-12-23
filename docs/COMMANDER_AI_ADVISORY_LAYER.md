# Commander AI Advisory Layer

## Decision

Commander will use Gemini 3.5 Flash-Lite as a separate, non-authoritative diagnostic advisor. Gemini assists Commander; it does not operate or control robots.

Commander deterministic policy remains the sole authority for:
- interpreting branch, event status and approved task scope;
- deciding whether human review is required;
- authorizing any Builder capability;
- validating task ID, base SHA, literal writable paths, protected paths, cost ceiling and expiry;
- recording independent approvals and execution evidence.

Gemini cannot use tools, credentials, repository access, shell commands, task dispatch, approval controls or write permissions.

## Current implementation

- Supabase `commander-ai-advisor` is deployed at version 7 but hard-disabled by `ADVISOR_ENABLED=false`.
- Commander source adapter is present in `robots/commander_ci_event_review.py` in private repo `ketzi-ai-studio/New-new-import.`, main; latest hardening commit `bf71051a2ee77973bf4a1e9fed55035a8cbffbf7`.
- Adapter default is disabled. It requires explicit `COMMANDER_ADVISOR_ENABLED=true` plus a 32-character-or-longer `COMMANDER_ADVISOR_CALLER_SECRET`.
- It only considers failed/error events on main and is limited to three event advisories per manual review run.
- Webhook metadata alone cannot prove a root cause. The current sanitized input therefore uses `role-derived TEST_FAILURE or QUALITY_GATE_FAILURE (otherwise UNKNOWN) / none / partial / human_only`; no logs, code, repository name, branch, SHA, UUID, approval evidence, or secret reaches Gemini.
- The event ID is hashed by the Supabase endpoint before storage and is not sent to Google.
- The adapter accepts only four enumerated output fields, discards free-form model prose, rejects redirects, and never changes Commander decisions or event state.

## Free-tier and privacy gates

Google's Free tier may use submitted content to improve products, and eligibility can vary by project/account. Before any inference, confirm eligibility for the exact project/model without billing and obtain explicit acceptance of Google's applicable terms. No card, billing, paid fallback or prepayment is allowed.

No Gemini key or Commander caller secret has been provisioned or inspected. No Gemini request has been sent.

## Security controls

The advisor has private idempotency/quota tables with RLS and FORCE RLS, service_role-only SECURITY DEFINER RPCs with an empty search_path, a 50-unique-event daily ceiling, 45-second pending lease expiry, and lazy 30/35-day retention cleanup. Raw webhook content and identifiers are not stored in the advisory ledger.

## Non-negotiable rule

Gemini can advise Commander. Gemini cannot be Commander. Commander cannot self-approve. Builder cannot self-authorize. QA and Release Guardian remain independent gates. No LLM output can create a permission, task capability, or execution record.


Version 7 adds `QUALITY_GATE_FAILURE` as a bounded input enum. Commander derives it only for failed independent review roles; QA failures use `TEST_FAILURE`. Other failed roles remain `UNKNOWN` until job-log evidence can be acquired safely. The evidence is still partial and retryability human-only, so the model can only advise that human review is needed.
