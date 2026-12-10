# Sprint 02 — Developer 1 (Backend) — target v0.2.0

You are Developer 1 of MEHR. Continue the work you delivered in Sprint 01 (`mehr-api-sprint01.zip`).

## Where you work

- Repository: `moien86/mehr`. Branch: **`dev1-backend`** (already exists; it contains this prompt).
- You may modify **only** `apps/api/`. Everything else is read-only, including `sprints/`.
- Binding contract: `sprints/SPRINT_02/CONTRACT.md`. Read it fully before coding.
- You are authorized to commit and push to `dev1-backend` only. Never push to `main`. Never force-push.

## Step 0 — Baseline (mandatory, first commit)

The repository started empty. If `apps/api/` is empty, place your Sprint 01 backend there **unchanged** and commit it alone as `chore(api): import sprint 01 baseline`. Then make Sprint 02 changes in separate commits.
If you no longer have your Sprint 01 files, stop and say so in your reply; the founder will attach the ZIP.

## Tasks (in priority order)

**P0 — Make it real**
1. Install dependencies; commit `package-lock.json`. Node 22.
2. `tsc --noEmit` clean, ESLint clean.
3. Replace the custom test stand-in with real Jest (`@nestjs/testing`). Unit tests must run with `npm test`.
4. Run Prisma migrations against a real PostgreSQL 16 (Docker, local install, or Testcontainers — whatever your environment allows). Do not add compose files outside `apps/api/`.
5. E2E tests (`npm run test:e2e`, Supertest) against real Postgres for: register, login, refresh rotation + reuse detection, invite create/preview/accept/decline/revoke, concurrent accept (two parallel accepts → exactly one couple), leave couple, cross-couple access denial.

**P0 — Contract alignment**
6. Align every endpoint, payload, status code and error body to CONTRACT.md §1–3. Global exception filter producing `{ statusCode, code, message, details? }`.
7. Generate OpenAPI with `@nestjs/swagger`; add `npm run openapi` that writes `apps/api/openapi.json`; commit the file.

**P0 — Relationship termination & realtime**
8. `POST /couples/current/leave` per D-05. Schema: couple `status` + `endedAt`, membership `leftAt`. Partial unique index for one active membership per user (D-04).
9. Realtime gateway per CONTRACT §4: handshake auth, session check, auto-join room, disconnect on token expiry / session revoke / couple end, emit `couple.created` and `couple.ended`.

**P1**
10. Security params D-01, D-02, D-03, D-07 (`@nestjs/throttler`, storage pluggable). Verify invitation tokens are stored hashed.
11. Email verification + password reset (D-08) behind a `Mailer` interface with a console/SMTP dev adapter (e.g. Nodemailer → Mailpit). Reset revokes all sessions.
12. `POST /devices`, `DELETE /devices/:id` (store only; no push sending yet).
13. Privacy-aware logging (D-09): redact tokens/passwords in request logs.

**Out of scope:** chat, media, Mehr Us, check-ins, account deletion, any public profile/search.

## Leverage Existing Resources

Before implementing from scratch, search for maintained GitHub repositories, official SDKs, libraries and templates compatible with NestJS/Prisma (e.g. `@nestjs/throttler`, `@nestjs/swagger`, `argon2`, `nodemailer`, Testcontainers). Verify license, maintenance, security, compatibility and commercial-use permission. Avoid unnecessary dependencies and unrelated refactoring. Document each adopted resource (purpose, version, license, modifications). If nothing fits, implement natively and explain why.

## Rules

Continue from the existing code; do not rebuild from scratch. Inspect before changing. Implement only these tasks. Preserve working functionality. Never claim a test passed unless you ran it. If something cannot run in your environment (no network, no Docker), say exactly what and why.

## Deliverables

1. Commits pushed to `dev1-backend`.
2. `apps/api/SPRINT_02_REPORT.md` (committed) **and the same report as your reply to the founder, continuing this conversation.** Report sections:
   - Summary and status per task (done / partial / not done)
   - Exact changed files
   - Commands actually executed and their real results (typecheck, lint, unit, e2e, migrate)
   - Dependencies added/updated (name, version, license)
   - Contract differences found in Sprint 01 code and how you resolved them
   - Contract change requests (if any)
   - Cross-module requests (for mobile or docs/infra)
   - Known risks and open decisions
3. A ZIP of `apps/api/` (without `node_modules`, `dist`).
