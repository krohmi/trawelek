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

## Why this stack

Trawelek is a small greenfield web app with a 7-week MVP, login for saved reports, and a browser-first user experience on desktop and phone. The recommended JavaScript/TypeScript starter for this product shape is 10x Astro Starter: it keeps the app on an opinionated, typed, convention-based path with account-backed persistence and a deployment default that matches the selected Cloudflare Pages target. The standard path was accepted, so team size defaults to solo, CI runs on GitHub Actions, and the deployment flow auto-deploys after a successful merge to main.
