# MEHR (مهر)

Privacy-first relationship and shared-experience app for couples. Not a dating app.

> Love does not mean losing privacy.

## Repository layout and ownership

| Path | Owner | Branch |
|---|---|---|
| `apps/api/` | Developer 1 — Backend (NestJS, Prisma, PostgreSQL) | `dev1-backend` |
| `apps/mobile/` | Developer 2 — Mobile (Expo, React Native) | `dev2-mobile` |
| `docs/`, `.github/workflows/`, `infra/` | Developer 3 — Architect, QA, DevOps | `dev3-architect` |
| `sprints/`, root files (`README.md`, `.gitignore`, `.nvmrc`, `.editorconfig`) | Technical Director | `main` |

Rules:

- A developer modifies **only** their own paths, on **only** their own branch.
- `sprints/` is read-only for developers. It holds sprint prompts and the binding shared contract.
- Nobody pushes to `main`. The Technical Director merges developer branches into `main`.
- Cross-module needs go into your sprint report under "Cross-module requests", never into another owner's files.

## Toolchain

- Node.js 22 LTS (`.nvmrc`), npm, committed `package-lock.json` per app.
- No root workspace for now: `apps/api` and `apps/mobile` are independent npm projects.

## Versioning

Sprint N delivers product version `v0.N.0`. "V10" means Sprint 10 (`v0.10.0`).

## Current sprint

Sprint 02 — see [`sprints/SPRINT_02/`](sprints/SPRINT_02/).
