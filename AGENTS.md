# AGENTS.md

Tap to Fix is a Claude Code plugin plus a small service. Reviewers tap a spot on a live page and describe the fix; Claude Code works each comment and reports status back. The service is a Hono app for Cloudflare Workers (D1 and R2) in `service/`; the plugin skills and the `ttf` CLI sit at the repo root.

## Setup

- Use Node 22.13 or newer (`service/.nvmrc`).
- Run `cd service && npm ci`.
- Run `npx playwright install chromium firefox` once for the browser tests.
- Run `npm run dev:node` in `service/` for a local server at http://localhost:8787, with an `OWNER_TOKEN` in `service/.dev.vars`. No Cloudflare account is needed.

## Commands

Run these from `service/`:

- Run the unit and route tests with `npm test`.
- Run the typecheck with `npm run typecheck`.
- Run the browser tests with `npm run e2e`.
- Build the browser client with `npm run build:client`.

## Layout

- `service/src/` holds the Worker and the Node dev server.
- `service/client/` holds the browser client; `service/public/` holds static pages.
- `service/migrations/` holds the numbered D1 migrations.
- `service/test/` holds the Vitest tests; `service/e2e/` holds the Playwright tests.
- `skills/` holds the plugin skills (`fix`, `list`, `setup`); `bin/ttf.mjs` is the CLI.
- `.claude-plugin/plugin.json` holds the plugin version.
- `docs/` holds the project site.

## Conventions

- Write American English in code, comments, docs, tests and UI text.
- Write a test first for each behavior change, and add a regression test with each bug fix.
- Add a new numbered file in `service/migrations/` for every schema change.
- Carry reviewer tokens in the URL fragment or an `Authorization` header.
- Keep reviewer screens at 17 px type or larger, with monochrome line icons.
- Bump `version` in `.claude-plugin/plugin.json` when skills or the `ttf` CLI change.
- See `CONTRIBUTING.md` for the full contributor guide.

## Pull requests

- Branch from the latest `main` and keep one concern per PR.
- Run `npm test`, `npm run typecheck` and `npm run e2e` before opening a PR.
- Add a line under Unreleased in `CHANGELOG.md` for user-visible changes.
- CI runs the same checks on every PR.
- Leave changes to `AGENTS.md`, `CLAUDE.md` and `.claude/` for the code owner to review.
