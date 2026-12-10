# Sprint 02 — Developer 2 (Mobile) — target v0.2.0

You are Developer 2 of MEHR. Continue the work you delivered in Sprint 01 (`mehr-mobile-sprint01.zip`).

## Where you work

- Repository: `moien86/mehr`. Branch: **`dev2-mobile`** (already exists; it contains this prompt).
- You may modify **only** `apps/mobile/`. Everything else is read-only, including `sprints/`.
- Binding contract: `sprints/SPRINT_02/CONTRACT.md`. Read it fully before coding. The backend is being aligned to the same contract in parallel; do not wait for it.
- You are authorized to commit and push to `dev2-mobile` only. Never push to `main`. Never force-push.

## Step 0 — Baseline (mandatory, first commit)

The repository started empty. If `apps/mobile/` is empty, place your Sprint 01 app there **unchanged** and commit it alone as `chore(mobile): import sprint 01 baseline`. Then make Sprint 02 changes in separate commits.
If you no longer have your Sprint 01 files, stop and say so in your reply; the founder will attach the ZIP.

## Tasks (in priority order)

**P0 — Make it real**
1. Install dependencies with `npx expo install` where applicable; commit `package-lock.json`. Use a currently supported Expo SDK (keep Sprint 01's if still supported). Node 22.
2. `tsc --noEmit` clean, `npx expo lint` clean, `npx expo-doctor` clean (or explain each remaining warning).
3. Prove the JS bundle builds: `npx expo export --platform android` and `--platform ios`.
4. Jest via `jest-expo` + React Native Testing Library. Tests for: API client (error-code mapping, refresh-on-401 with single in-flight refresh, logout on `TOKEN_REUSED`), auth store, invite accept flow, leave flow.

**P0 — Contract alignment**
5. Align API types and client to CONTRACT.md §1–3 exactly (paths, bodies, `{ statusCode, code, message }` errors). Branch UI on `code` only. Update the mock adapter to the same contract so mock and real modes behave identically.
6. Add script `npm run gen:api` using `openapi-typescript` reading `../api/openapi.json` (file may not exist yet on your branch — script only, keep hand-written types for now).
7. Invitation: token sent in request bodies (`/invitations/preview`, `/accept`, `/decline`). Deep links `mehr://invite/<token>` and `https://mehr.app/invite/<token>` → `invite/[token]`. If not logged in, keep the token in memory through login/register, then resume.

**P0 — Relationship termination & realtime**
8. Settings screen in the app shell with "Leave shared space": clear explanation, confirmation step, calls `POST /couples/current/leave`, then routes to `disconnected`. Neutral copy; no blame language.
9. Socket.IO client per CONTRACT §4: connect with access token, reconnect with refreshed token, disconnect on logout. On `couple.ended` or `COUPLE_NOT_FOUND` → clear couple cache and route to `disconnected`. On `couple.created` → refresh `/me` and go to home.

**P1**
10. Email verification and password reset screens (forgot → reset with token via deep link `mehr://reset-password/<token>`). Verification banner is informational only (D-08).
11. Push opt-in (D-10) with `expo-notifications`: ask only after an explanatory screen/tap; register via `POST /devices`; unregister on logout.
12. i18n `fa` and `en` complete for all Sprint 01–02 screens; RTL via `I18nManager` with correct reload handling; check layouts in both directions.
13. Brand: theme tokens use brand colors (Burgundy #6F293D, Rose #C98291, Blush #EBCFD1, Ivory #F8F3EC, Charcoal #34302F). Generate placeholder icon/splash from these. Move bundle IDs to `app.config.ts` read from env (`APP_BUNDLE_ID`, default `app.mehr.dev`).

**Out of scope:** chat, media, stories, Mehr Us/Care/Date real features (keep placeholders), Expo Go-only assumptions.

## Leverage Existing Resources

Before implementing from scratch, search for maintained GitHub repositories, official Expo SDK modules, libraries and UI kits compatible with Expo Router, TanStack Query and Zustand (e.g. `socket.io-client`, `expo-secure-store`, `expo-notifications`, `expo-localization`, `openapi-typescript`, `jest-expo`). Verify license, maintenance, security, compatibility and commercial-use permission. Avoid unnecessary dependencies and unrelated refactoring. Document each adopted resource (purpose, version, license, modifications). If nothing fits, implement natively and explain why.

## Rules

Continue from the existing code; do not rebuild from scratch. Inspect before changing. Implement only these tasks. Preserve working functionality. Never claim a build or test passed unless you ran it. If something cannot run in your environment, say exactly what and why.

## Deliverables

1. Commits pushed to `dev2-mobile`.
2. `apps/mobile/SPRINT_02_REPORT.md` (committed) **and the same report as your reply to the founder, continuing this conversation.** Report sections:
   - Summary and status per task (done / partial / not done)
   - Exact changed files
   - Commands actually executed and their real results (typecheck, lint, expo-doctor, export, tests)
   - Dependencies added/updated (name, version, license)
   - Contract differences found in Sprint 01 code and how you resolved them
   - Contract change requests (if any)
   - Cross-module requests (for backend or docs/infra)
   - Known risks and open decisions
3. A ZIP of `apps/mobile/` (without `node_modules`, `.expo`, native build folders).
