# Operator Setup Checklist

Do not mark steps complete from a saved screen alone; retain evidence and verify independently. The diagnostic OIDC probe is not an authorization verifier.

## GitHub

- [ ] Confirm public visibility and default branch `main`.
- [ ] Create an active branch ruleset targeting `main`.
- [ ] Block force pushes and deletion; minimize bypass actors. Require PR review only if it does not make the single-maintainer workflow impossible.
- [ ] Verify the active ruleset in repository settings/API. Last inspected rulesets response was empty.
- [ ] Keep private source, secrets, webhook payloads, and production data out.

## CircleCI

- [ ] Confirm the pipeline integration is GitHub App. GitHub OAuth cannot use the required split config/checkout source arrangement.
- [ ] Set this repository on `main` as Config Source, path `.circleci/config.yml`.
- [ ] Set exact private KETZI repository `ketzi-ai-studio/New-new-import.` on `main` as Checkout Source. Preserve the trailing period.
- [ ] Do not add an automatic trigger. Keep the OIDC diagnostic manually triggered with `run_mode=probe`; its default remains `disabled`.
- [ ] The diagnostic job has no checkout, contexts, secrets, or private-repository scripts. It decodes an allowlisted JWT payload only to display non-secret observations; it does not verify the JWT signature.
- [ ] Treat all diagnostic output as untrusted. Never use it to authorize a deployment, unlock a context, approve a repair, or enqueue a task.
- [ ] A later verifier must validate the JWT signature using CircleCI issuer/JWKS, exact issuer/audience, expiry/issued-at, org/project, and all four V3 source/ref claims.
- [ ] Only after independent verification create a narrowly scoped context for the privileged downstream job.
- [ ] Keep credentials away from approval/hold and untrusted jobs. Do not run scripts, package hooks, or Makefiles from the private checkout in privileged jobs.

## Supabase

- [ ] Provision `CIRCLECI_WEBHOOK_SIGNING_SECRET` server-side and configure the CircleCI webhook only after verifying the endpoint and signing secret.
- [ ] Keep raw-body HMAC verification before JSON parsing and deduplicate on CircleCI event ID.
- [ ] Use the dedicated `SUPABASE_SECRET_KEYS` credential. Retire the legacy `SUPABASE_SERVICE_ROLE_KEY` fallback only after confirming the new secret key is present and working; do not remove it speculatively.
- [ ] Keep intake and Commander triage unable to enqueue.
- [ ] Keep `ci_pipeline_events`, `ketzi_factory_tasks`, and other internal tables inaccessible to `anon` and `authenticated`; RLS enabled with no public policies is intentional for the current service-only design.
- [ ] Keep factory SECURITY DEFINER functions restricted to `postgres` and `service_role`; fixed empty search_path is now applied to all eight inspected factory functions.
- [ ] Expired `awaiting_approval` tasks are terminal `failed` tasks and require a fresh proposal and human approval.
- [x] Deploy empty, locked `ci_recovery_proposals` and `ci_recovery_approval_receipts` schema (RLS enabled/forced; no policies; no grants to runtime/API roles). This creates no execution path.
- [ ] Implement proposal creation, verified approval evidence, and one-transaction authorization/enqueue RPC before any repair dispatch.
- [ ] Review security advisors. Current remaining findings include the expected no-policy RLS notices and `pg_net` in `public`; investigate extension dependencies before attempting to move it.

## Go-live gate

No dispatch until every applicable item is independently verified, evidence is recorded, and the user explicitly authorizes activation. Autonomous execution stays disabled by default. A webhook event is evidence, never authorization.