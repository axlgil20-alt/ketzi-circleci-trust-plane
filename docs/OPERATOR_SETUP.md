# Operator Setup Checklist

Do not mark steps complete from a saved screen alone; retain evidence and verify independently.

## GitHub

- [ ] Confirm public visibility and default branch `main`.
- [ ] Create active ruleset targeting `main`; require PR review where feasible.
- [ ] Block force pushes and deletion; minimize bypass actors.
- [ ] Verify active ruleset in repository settings/API.
- [ ] Keep private source, secrets, payloads, and production data out.

## CircleCI

- [ ] Confirm the KETZI project is GitHub App-based, not GitHub OAuth.
- [ ] Set this repo/main as config source and exact private KETZI repo/main as checkout source.
- [ ] Keep privileged workflows manual; no all-push recovery trigger.
- [ ] Run non-privileged OIDC V3 probe; print only allowlisted non-secret claim values, never raw token.
- [ ] Verify exact org/project, audience, checkout-source/ref, config-source/ref.
- [ ] Only after verification create a narrowly scoped context for privileged downstream job.
- [ ] Keep credentials away from approval/hold and untrusted jobs.

## Supabase

- [ ] Provision HMAC secret server-side; verify raw-body signature before JSON parse.
- [ ] Use dedicated least-privilege backend credential; retire legacy fallback only after confirming replacement.
- [ ] Keep intake and triage unable to enqueue.
- [ ] Review proposal schema and atomic RPC before deploy.
- [ ] Prefer SECURITY INVOKER; if SECURITY DEFINER is required, use a non-exposed schema, fixed search_path, qualified objects, explicit EXECUTE revocations.
- [ ] Review Supabase security advisors after schema changes.

## Go-live gate

No dispatch until all applicable items are verified, evidence recorded, and user explicitly authorizes activation. Autonomous execution stays disabled by default.