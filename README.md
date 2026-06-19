# Free AI code-review rules — Cursor, Windsurf & Cline

Eight free, battle-tested **code-review rules** for AI editors. Each one makes your
agent review code the way a senior engineer would: severity-ranked findings with a
fix on every line — no praise, no restating your code, no generic AI waffle.

Works in **Cursor**, **Windsurf**, and **Cline**. No API key, no account, no install
step beyond copying a file.

## The rules

| Rule | What it does |
|------|--------------|
| `component-review` | React components — composition, props, re-render correctness |
| `api-design-review` | REST/RPC API design, status codes, contracts |
| `secrets-scan` | Find committed secrets, keys, and credential leaks |
| `tf-audit` | Terraform / OpenTofu — security, cost, blast radius |
| `query-optimization` | Slow SQL — indexes, plans, N+1, rewrites |
| `test-suite-design` | Structure a test suite that catches real bugs |
| `prompt-audit` | Audit an LLM prompt for clarity, injection, and failure modes |
| `llm-judge-design` | Design a reliable LLM-as-judge eval |

## Install

**Cursor** — copy the rule(s) you want into your project's `.cursor/rules/` folder
(or clone this repo into your project root). Cursor loads them automatically and
applies one when its description matches what you're doing.

**Windsurf** — copy into `.windsurf/rules/`. Windsurf picks the right rule by its
description.

**Cline** — copy into `.clinerules/` (or append to your `.clinerules` file).

That's it — ask your agent to "review this component" / "audit this Terraform" and
the matching rule kicks in.

## Want all 84?

These 8 are a taste. The full set is **84 tested Claude Code skills across 14 packs** —
DevOps, AI & agent engineering, backend, frontend, security, data & SQL, AWS, testing —
many shipping a tested helper script, not just a prompt.

**→ Get the bundle ($99, all 84): https://bradicalsoftware.com**

## License

Free to use and modify in your own work. See [LICENSE](LICENSE).
Original work by Bradical Software. Not affiliated with Cursor, Windsurf, Cline, or Anthropic.
