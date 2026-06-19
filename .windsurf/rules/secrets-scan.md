---
trigger: model_decision
description: Find hardcoded secrets, keys, and tokens in code, config, env files, logs, and git history - and say what to do about a leak (rotate, not just delete). Use when asked to scan for secrets, check before open-sourcing or pushing, review a diff for credentials, or after a suspected leak - "did I commit a secret", "scan this repo for keys", "is anything sensitive in here". Returns located findings with severity and a rotation-first remediation, not a regex dump.
---

# secrets-scan - hardcoded secrets, keys, and tokens

Find credentials that are sitting where they shouldn't, and treat every committed
secret as already compromised. One finding per line:
`location - SEVERITY: what leaked. Fix.` Never echo the full secret value - cite
the path, the type, and enough prefix to identify it.

## When this applies

- "Scan this repo / diff / branch for secrets before I push or open-source it"
- "Did I commit a `.env` / a private key / an API token?"
- Post-incident: "we think a key leaked - what's exposed and what do we rotate?"
- Reviewing logs, error output, or crash dumps for credential spillage

## What to check - by blast radius, worst first

**1. Live, high-privilege credentials (Critical)**
- Cloud root/admin keys: `AKIA…`/`ASIA…` + secret, GCP service-account JSON
  (`"private_key": "-----BEGIN`), Azure client secrets, `*.pem`/`id_rsa` private keys.
- Provider tokens with broad scope: GitHub PAT (`ghp_`, `github_pat_`), GitLab
  (`glpat-`), Slack (`xoxb-`/`xoxp-`), Stripe **live** (`sk_live_`), Twilio,
  SendGrid (`SG.`), npm (`npm_`), PyPI (`pypi-`), HuggingFace (`hf_`).
- Database / message-broker URIs with inline passwords:
  `postgres://user:pass@host`, `mongodb+srv://…`, `amqp://`, `redis://:pass@`.
- Anything in this tier that is in git history or a public/about-to-be-public repo
  is **compromised** - see Remediation, rotation is mandatory.

**2. Secrets in the wrong place (High)**
- `.env`, `.env.*`, `*.tfvars`, `secrets.yml`, `credentials.json`, kubeconfig,
  `.npmrc`/`.pypirc` **tracked by git**. Check `git ls-files`, not just the working
  tree - a `.gitignore` added *after* the commit does not untrack the file.
- Secrets passed as Dockerfile `ENV`/`ARG` (baked into image layers, survive
  `docker history`) or as plaintext k8s `env:` instead of a `Secret`/CSI mount.
- Secrets in CI config (`.github/workflows`, `.gitlab-ci.yml`) as literals instead
  of repo/org secrets; secrets echoed into build logs (`set -x` + `export TOKEN=`).
- Secrets logged at runtime: `log.info(f"auth header: {token}")`, request/response
  dumps, exception messages that include the connection string.

**3. Weak or placeholder material (Medium)**
- Default/example creds left active (`admin:admin`, `changeme`, `password123`),
  test keys (`sk_test_`) shipped to prod paths.
- High-entropy strings assigned to obviously-secret names (`api_key =`,
  `SECRET =`, `token:`) that the heuristics flag - confirm before calling them live.

**4. False-positive discipline (don't cry wolf)**
- Example/placeholder values (`AKIAIOSFODNN7EXAMPLE`, `xxxx`, `<your-key-here>`),
  public keys, test fixtures, and documented sample tokens are **not** findings -
  note them as cleared, don't pad the list.

## How to run it

1. Scan tracked files **and history**, not just the checkout. If tooling is
   available, recommend the real scanners over hand-rolled regex and say which
   finding each catches: `gitleaks detect`/`gitleaks git`, `trufflehog git
   file://.` (verifies live keys), `git log -p -S<pattern>`, `detect-secrets scan`.
2. For "before open-sourcing": scan the **full history** (`gitleaks detect
   --log-opts="--all"`), because squashing the working tree leaves the secret in
   old commits and every fork/clone.
3. Emit findings Critical → Low: `path:line (or commit) - SEVERITY: <type> leaked. <fix>`.
4. End with the remediation order below for any Critical/High.

## Remediation - rotate first, scrub second

A committed secret is **already cloned, cached, and indexed**. Order matters:

1. **Rotate / revoke the credential at the provider** - this is the only step that
   actually stops the bleeding. Deleting the line or rewriting history does *not*
   un-leak a key someone already pulled.
2. **Then** purge it from history (`git filter-repo --invert-paths`/BFG) and
   force-push, and invalidate caches (CI artifact stores, Docker layers).
3. Move the secret to a manager (Vault, cloud secrets manager, SOPS/age, k8s
   Secret/CSI) and reference it; add the path to `.gitignore` *and* `git rm
   --cached` it.
4. Add a pre-commit guard (`gitleaks` pre-commit hook) so it can't recur.

## Don't

- Don't tell the user to "just delete the secret" - a deleted-but-leaked key is
  still valid; rotation is non-negotiable for anything that touched git or a log.
- Don't paste the secret back in your output, a PR comment, or a commit message.
- Don't trust `.gitignore` to mean "not committed" - verify with `git ls-files`
  and a history scan.
- Don't flag every high-entropy string; placeholders and public keys aren't leaks.
- Don't assume the working tree is the whole story - forks, CI logs, and image
  layers each keep their own copy.

---

*`secrets-scan` is 1 of **84 tested Claude Code skills** from Bradical Software — each a method like this, many with a tested helper script. Get the full set (every domain, free updates) in the bundle: **https://bradicalsoftware.com**.*
