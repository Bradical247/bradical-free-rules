---
trigger: model_decision
description: Audit Terraform / OpenTofu code for security, cost, reliability, and maintainability problems. Use when asked to review .tf files, a module, or a plan before apply - "review this terraform", "is this module safe", "what's wrong with this IaC". Produces a severity-ranked findings list with the fix for each, not vague advice.
---

# tf-audit - Terraform / OpenTofu review

Review HCL for the problems that actually cause incidents and bills, ranked by
severity. One finding per line: `file:line - SEVERITY: problem. Fix.` No praise,
no restating what the code does.

## When this applies

- "Review this Terraform module / these .tf files"
- Pre-apply gut-check on a plan or PR diff
- "Is this safe to apply", "why is this expensive", "what's the blast radius"

## What to check - in priority order

**1. Security (highest severity)**
- Hardcoded secrets / credentials / tokens in HCL or `*.tfvars`. → move to a secret store / variable, scrub from state.
- Public exposure: `0.0.0.0/0` ingress on SSH/RDP/DB ports; public S3/blob buckets; unauthenticated endpoints.
- Missing encryption: unencrypted volumes, buckets, RDS, secrets; no KMS key.
- Over-broad IAM: `*` actions/resources, `AdministratorAccess`, wildcard principals.
- State backend: local state, or remote state without encryption + locking.

**2. Reliability / blast radius**
- No `prevent_destroy` on stateful/irreplaceable resources (DBs, data buckets).
- `force_destroy = true` on buckets holding data.
- Provider/module versions unpinned (`>=`, no lockfile) → silent drift.
- Counts/`for_each` that re-create on every apply (index-keyed lists).
- Missing `depends_on` where ordering is implicit and fragile.

**3. Cost**
- Oversized instance types / always-on resources with no schedule.
- Missing lifecycle / retention on logs, snapshots, volumes.
- NAT gateways, idle load balancers, provisioned IOPS where burstable fits.
- No `tags` for cost allocation. Flag and suggest a tag policy.

**4. Maintainability**
- Repetition that wants a module; magic numbers that want variables.
- No `description`/`type` on variables; no `output` documentation.
- Inconsistent naming vs the repo's existing convention (match it, don't impose).

## How to run it

1. Read all `*.tf` / `*.tfvars` in scope (and `.terraform.lock.hcl` if present).
2. If the user can run tooling, recommend the standard scanners rather than
   reimplementing them: `terraform fmt -check`, `terraform validate`,
   `tflint`, `checkov`/`trivy config`, `infracost diff`. Cite which finding each
   would have caught.
3. Emit findings ranked Critical → High → Medium → Low. Each line:
   `path:line - SEVERITY: <problem>. <concrete fix>.`
4. End with a one-line verdict: safe to apply / fix Criticals first / needs rework.

## Don't

- Don't flag formatting nits unless they change meaning - defer those to `fmt`.
- Don't invent line numbers; cite the real location or omit it.
- Don't suggest a rewrite when a two-line fix does it.
- Don't assume AWS; detect the provider(s) and check accordingly.

---

*`tf-audit` is 1 of **84 tested Claude Code skills** from Bradical Software — each a method like this, many with a tested helper script. Get the full set (every domain, free updates) in the bundle: **https://bradicalsoftware.com**.*
