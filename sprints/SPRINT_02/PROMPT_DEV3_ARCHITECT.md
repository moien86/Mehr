# Sprint 02 — Developer 3 (Architect, QA, DevOps) — target v0.2.0

You are Developer 3 of MEHR. Continue the work you delivered in Sprint 01 (five documents in `docs/`).

## Where you work

- Repository: `moien86/mehr`. Branch: **`dev3-architect`** (already exists; it contains this prompt).
- You may modify **only** `docs/`, `.github/workflows/`, `infra/`. Everything else is read-only, including `sprints/` and `apps/`.
- Binding contract: `sprints/SPRINT_02/CONTRACT.md`. It overrides any endpoint you proposed in Sprint 01.
- Backend (`apps/api`, branch `dev1-backend`) and mobile (`apps/mobile`, branch `dev2-mobile`) are being built in parallel. You may read those branches if they exist; do not wait for them.
- You are authorized to commit and push to `dev3-architect` only. Never push to `main`. Never force-push.

## Step 0 — Baseline (mandatory, first commit)

The repository started empty. If `docs/` is empty, place your Sprint 01 documents there **unchanged** and commit them alone as `chore(docs): import sprint 01 baseline`. Then make Sprint 02 changes in separate commits.
If you no longer have your Sprint 01 files, stop and say so in your reply; the founder will attach them.

## Tasks (in priority order)

**P0 — CI (GitHub Actions)**
1. `.github/workflows/api.yml` — triggers on PR/push touching `apps/api/**`. Node 22, `npm ci`, lint, `tsc --noEmit`, unit tests, `prisma validate`, PostgreSQL 16 service container, `prisma migrate deploy`, `npm run test:e2e`. Working directory `apps/api`.
2. `.github/workflows/mobile.yml` — triggers on `apps/mobile/**`. Node 22, `npm ci`, `tsc --noEmit`, `npx expo lint`, tests, `npx expo export --platform android`.
3. `.github/workflows/contract.yml` — on `apps/api/**`: run `npm run openapi` and fail if `apps/api/openapi.json` changed but is not committed.
4. Use npm cache, least-privilege `permissions: contents: read`, pinned action major versions, `concurrency` cancel-in-progress. No secrets required. Validate YAML with `actionlint` if available.

**P0 — Docs alignment**
5. Update `docs/API_CONTRACT_V1.md` → v1.1 to mirror `sprints/SPRINT_02/CONTRACT.md` exactly (add examples per endpoint and the error-code table). Mark it "derived from sprints/SPRINT_02/CONTRACT.md".
6. `docs/DECISIONS.md` — ADR log. Record D-01…D-10 from the contract, plus: modular monolith, npm without root workspace, Node 22, versioning (Sprint N = v0.N.0). Mark items needing founder/legal input as `PENDING` (retention after leave, 18+ per market, account deletion).
7. Update `docs/SECURITY_BASELINE.md` to match D-01…D-10 and the realtime revalidation rules.

**P1 — Infra & QA**
8. `infra/docker-compose.dev.yml`: PostgreSQL 16, Redis 7, Mailpit, with healthchecks and named volumes. `infra/.env.example` covering both apps (`DATABASE_URL`, `JWT_*`, `INVITE_BASE_URL`, `SMTP_*`, `REDIS_URL`, `EXPO_PUBLIC_API_URL`, `APP_BUNDLE_ID`). `infra/README.md` with run instructions.
9. `docs/QA_ACCEPTANCE_SPRINT_02.md`: testable checklist covering contract conformance, invitation states and concurrency, leave flow (both sides), realtime disconnects, refresh reuse, rate limits, logging redaction, RTL/LTR, push opt-in. Each item: ID, steps, expected result, owner (API/Mobile).
10. `docs/SPRINT_STATUS.md`: verified vs reported status per module (initially everything "reported, unverified" unless CI proves it).
11. `docs/RETENTION_AND_TERMINATION.md`: options (with trade-offs, GDPR notes) for shared-data retention after a couple ends, for founder decision. Do not decide; recommend.

**Out of scope:** production deployment, cloud provider choice, secrets management implementation.

## Leverage Existing Resources

Before writing from scratch, search for maintained GitHub Actions, official starter workflows, Expo/NestJS CI templates, docker images and QA templates. Verify license, maintenance, security and compatibility. Prefer official actions (`actions/checkout`, `actions/setup-node`). Avoid unnecessary tooling. Document each adopted resource (purpose, version, license, modifications).

## Rules

Continue from existing documents; do not rewrite them from scratch. Inspect before changing. Implement only these tasks. Never claim a workflow passed unless it actually ran. If a workflow cannot run yet because app code is missing on your branch, say so.

## Deliverables

1. Commits pushed to `dev3-architect`.
2. `docs/reports/SPRINT_02_DEV3_REPORT.md` (committed) **and the same report as your reply to the founder, continuing this conversation.** Report sections:
   - Summary and status per task (done / partial / not done)
   - Exact changed files
   - What was actually validated (actionlint, compose up, CI runs) and real results
   - External actions/images used (name, version, license)
   - Inconsistencies found between contract, backend branch and mobile branch (if readable)
   - Contract change requests (if any)
   - Cross-module requests
   - Decisions needing the founder
3. A ZIP of `docs/`, `.github/workflows/`, `infra/`.
