# Repository Guidelines

Trawelek is an Astro 6 SSR web app with React islands, TypeScript, Tailwind 4, Supabase auth, and Cloudflare Workers deployment. Use @context/foundation/prd.md for product scope and @context/foundation/tech-stack.md for the selected starter hand-off.

## Hard Rules & Daily Commands

Run `npm run lint` and `npm run build` before handing off code. Use Node 22.14.0 from @.nvmrc and install with `npm install` / `npm ci`; do not switch package managers without updating @package-lock.json and the stack hand-off. Never write into @context/archive/; archived changes are immutable. Keep secrets out of git: local Node env uses `.env`, Cloudflare local dev uses `.dev.vars`, and both must provide `SUPABASE_URL` and `SUPABASE_KEY`.

Common commands are in @package.json: `npm run dev` starts Astro, `npm run preview` previews a production build, `npm run lint:fix` applies ESLint fixes, and `npm run format` runs Prettier.

## Project Structure

Place pages and API routes under @src/pages/. Auth API handlers live in @src/pages/api/auth/ and protected UI starts from @src/pages/dashboard.astro. Shared layouts go in @src/layouts/, reusable UI in @src/components/, shadcn/ui components in @src/components/ui/, and service helpers in @src/lib/. Supabase project config lives under @supabase/; route protection is centralized in @src/middleware.ts.

## Coding Conventions

Prefer Astro components for static page structure and React components only for interactive UI. Import project modules through the `@/*` alias from @tsconfig.json. Use `cn()` from @src/lib/utils.ts for conditional Tailwind classes instead of manual string concatenation. API routes export uppercase HTTP methods and should keep input validation close to the handler. Add protected paths by editing the route list in @src/middleware.ts.

## Quality Gates

ESLint is type-aware and configured in @eslint.config.js; `no-console` warns, unused variables error unless prefixed with `_`, and React compiler rules are enforced. Pre-commit runs @.husky/pre-commit, which delegates to lint-staged from @package.json. CI in @.github/workflows/ci.yml runs `npm ci`, `npx astro sync`, `npm run lint`, and `npm run build` on pushes and PRs to `master`; repository secrets must include Supabase values.

## Commits

This directory is not a git repo yet, so no commit convention is established. After `git init`, use short imperative subjects until the project adopts a stricter convention.
