---
bootstrapped_at: 2026-06-11T12:15:49Z
starter_id: 10x-astro-starter
starter_name: "10x Astro Starter (Astro + Supabase + Cloudflare)"
project_name: trawelek
language_family: js
package_manager: npm
cwd_strategy: git-clone
bootstrapper_confidence: first-class
phase_3_status: ok
audit_command: "npm audit --json"
---

## Hand-off

```yaml
---
starter_id: 10x-astro-starter
package_manager: npm
project_name: trawelek
hints:
  language_family: js
  team_size: solo
  deployment_target: cloudflare-pages
  ci_provider: github-actions
  ci_default_flow: auto-deploy-on-merge
  bootstrapper_confidence: first-class
  path_taken: standard
  quality_override: false
  self_check_answers: null
  has_auth: true
  has_payments: false
  has_realtime: false
  has_ai: false
  has_background_jobs: false
---
```

Trawelek is a small greenfield web app with a 7-week MVP, login for saved reports, and a browser-first user experience on desktop and phone. The recommended JavaScript/TypeScript starter for this product shape is 10x Astro Starter: it keeps the app on an opinionated, typed, convention-based path with account-backed persistence and a deployment default that matches the selected Cloudflare Pages target. The standard path was accepted, so team size defaults to solo, CI runs on GitHub Actions, and the deployment flow auto-deploys after a successful merge to main.

## Pre-scaffold verification

| Signal | Value | Severity | Notes |
| --- | --- | --- | --- |
| npm package | not run | n/a | The starter command uses `git clone`, so there was no npm create package to check before scaffolding. |
| GitHub repo | not run | unknown | `gh` was not installed, so `gh api repos/przeprogramowani/10x-astro-starter --jq '.pushed_at'` could not run. |

## Scaffold log

**Resolved invocation**: `git clone https://github.com/przeprogramowani/10x-astro-starter .bootstrap-scaffold && cd .bootstrap-scaffold && npm install`
**Strategy**: git-clone
**Exit code**: 0
**Files moved**: 31536
**Conflicts (.scaffold siblings)**: none
**.gitignore handling**: moved silently
**.bootstrap-scaffold cleanup**: deleted

The starter repository's `.git/` directory was deleted before files were moved into the project root.

## Post-scaffold audit

**Tool**: `npm audit --json`
**Summary**: 0 CRITICAL, 1 HIGH, 9 MODERATE, 0 LOW
**Direct vs transitive**: 0/0/2/0 direct of total 0/1/9/0

#### CRITICAL findings

None.

#### HIGH findings

- `devalue` - transitive. Range: `5.6.3 - 5.8.0`. Via: `Svelte devalue: DoS via sparse array deserialization`. Fix available.

#### MODERATE findings

- `@astrojs/check` - direct. Range: `>=0.9.3`. Via: `@astrojs/language-server`. Fix available as `@astrojs/check@0.9.2` with a semver-major downgrade flag from npm audit.
- `@astrojs/language-server` - transitive. Range: `>=2.14.0`. Via: `volar-service-yaml`. Fix available through `@astrojs/check`.
- `@cloudflare/vite-plugin` - transitive. Range: `<=0.0.0-fff677e35 || 0.0.7 - 1.37.2`. Via: `miniflare`, `wrangler`, `ws`. Fix available.
- `miniflare` - transitive. Range: `<=0.0.0-fff677e35 || 3.20250204.0 - 4.20260518.0`. Via: `ws`. Fix available.
- `volar-service-yaml` - transitive. Range: `<=0.0.70`. Via: `yaml-language-server`. Fix available through `@astrojs/check`.
- `wrangler` - direct. Range: `<=0.0.0-kickoff-demo || 3.108.0 - 4.93.0`. Via: `miniflare`. Fix available.
- `ws` - transitive. Range: `8.0.0 - 8.20.0`. Via: `ws: Uninitialized memory disclosure`. Fix available.
- `yaml` - transitive. Range: `2.0.0 - 2.8.2`. Via: `yaml is vulnerable to Stack Overflow via deeply nested YAML collections`. Fix available through `@astrojs/check`.
- `yaml-language-server` - transitive. Range: `1.11.1-08d5f7b.0 - 1.21.1-f1f5a94.0 || 1.22.1-0ae5603.0 - 1.22.1-fc5f874.0`. Via: `yaml`. Fix available through `@astrojs/check`.

#### LOW / INFO findings

None.

## Hints recorded but not acted on

| Hint | Value |
| --- | --- |
| bootstrapper_confidence | first-class |
| quality_override | false |
| path_taken | standard |
| self_check_answers | null |
| team_size | solo |
| deployment_target | cloudflare-pages |
| ci_provider | github-actions |
| ci_default_flow | auto-deploy-on-merge |
| has_auth | true |
| has_payments | false |
| has_realtime | false |
| has_ai | false |
| has_background_jobs | false |

## Next steps

Next: a future skill will set up agent context (CLAUDE.md, AGENTS.md). For now, your project is scaffolded and verified - happy hacking.

Useful manual steps in the meantime:
- `git init` if you have not already, to start your own repo history.
- Review any `.scaffold` siblings the conflict policy created and decide which version of each file to keep.
- Address audit findings per your project's risk tolerance. The full breakdown is in this log.
