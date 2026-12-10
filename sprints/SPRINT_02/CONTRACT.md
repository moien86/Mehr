# Sprint 02 — Binding Shared Contract (v1.1)

Issued by the Technical Director. Backend, mobile and docs MUST all conform to this file.
If Sprint 01 code differs, change the code to match and list each difference in your report.
Read-only for developers. Propose changes under "Contract change requests" in your report.

## 1. Conventions

- Base path: `/api/v1`. JSON only. Field names camelCase.
- IDs: UUID strings. Timestamps: ISO-8601 UTC strings.
- Auth header: `Authorization: Bearer <accessToken>`.
- Error body (all non-2xx):
  ```json
  { "statusCode": 409, "code": "ALREADY_IN_COUPLE", "message": "human readable", "details": {} }
  ```
  `details` optional. Clients branch on `code`, never on `message`.

### Error codes

`VALIDATION_FAILED`, `UNAUTHORIZED`, `FORBIDDEN`, `INVALID_CREDENTIALS`, `EMAIL_TAKEN`,
`TOKEN_INVALID`, `TOKEN_REUSED`, `RATE_LIMITED`, `INVITATION_NOT_FOUND`, `INVITATION_EXPIRED`,
`INVITATION_NOT_PENDING`, `CANNOT_ACCEPT_OWN_INVITATION`, `ALREADY_IN_COUPLE`,
`INVITER_ALREADY_IN_COUPLE`, `COUPLE_NOT_FOUND`, `INTERNAL_ERROR`.

## 2. Types

```ts
type Locale = 'fa' | 'en';

interface User { id: string; email: string; emailVerified: boolean; createdAt: string }

interface Profile {
  displayName: string;          // 1..40 chars
  avatarUrl: string | null;
  locale: Locale;
  timezone: string;             // IANA, e.g. "Asia/Tehran"
}

interface AuthTokens {
  accessToken: string; accessTokenExpiresAt: string;
  refreshToken: string; refreshTokenExpiresAt: string;
}

type InvitationStatus = 'PENDING' | 'ACCEPTED' | 'DECLINED' | 'REVOKED' | 'EXPIRED';
interface Invitation { id: string; status: InvitationStatus; createdAt: string; expiresAt: string }

interface PartnerSummary { userId: string; displayName: string; avatarUrl: string | null }
interface CoupleSummary { id: string; status: 'ACTIVE'; createdAt: string; partner: PartnerSummary }
```

Never expose to the partner: email, sessions, devices, private notes, or any personal-only field.

## 3. Endpoints

| Method | Path | Auth | Body | Success |
|---|---|---|---|---|
| GET | `/health` | no | — | 200 `{ status: "ok" }` |
| POST | `/auth/register` | no | `{ email, password, displayName, ageConfirmed: true, locale?, timezone? }` | 201 `{ user, profile, tokens }` |
| POST | `/auth/login` | no | `{ email, password }` | 200 `{ user, profile, tokens }` |
| POST | `/auth/refresh` | no | `{ refreshToken }` | 200 `{ tokens }` |
| POST | `/auth/logout` | yes | `{ refreshToken }` | 204 |
| POST | `/auth/email/verify/request` | yes | — | 204 |
| POST | `/auth/email/verify` | no | `{ token }` | 204 |
| POST | `/auth/password/forgot` | no | `{ email }` | 204 (always, even if unknown) |
| POST | `/auth/password/reset` | no | `{ token, newPassword }` | 204 (revokes all sessions) |
| GET | `/me` | yes | — | 200 `{ user, profile, couple: CoupleSummary \| null }` |
| PATCH | `/me/profile` | yes | `{ displayName?, avatarUrl?, locale?, timezone? }` | 200 `{ profile }` |
| POST | `/invitations` | yes | — | 201 `{ invitation, token, shareUrl }` |
| GET | `/invitations/outgoing` | yes | — | 200 `{ invitation: Invitation \| null }` |
| DELETE | `/invitations/:id` | yes | — | 204 |
| POST | `/invitations/preview` | yes | `{ token }` | 200 `{ inviter: { displayName }, status, expiresAt }` |
| POST | `/invitations/accept` | yes | `{ token }` | 201 `{ couple: CoupleSummary }` |
| POST | `/invitations/decline` | yes | `{ token }` | 204 |
| GET | `/couples/current` | yes | — | 200 `{ couple: CoupleSummary }` or 404 `COUPLE_NOT_FOUND` |
| POST | `/couples/current/leave` | yes | — | 204 |
| POST | `/devices` | yes | `{ platform: 'ios'\|'android', provider: 'expo'\|'fcm'\|'apns', pushToken }` | 201 `{ id }` (upsert by pushToken) |
| DELETE | `/devices/:id` | yes | — | 204 |

Notes:

- Invitation tokens travel in request **bodies**, never in API URLs or query strings (keeps them out of logs).
- `shareUrl` format: `https://mehr.app/invite/<token>` (host configurable via `INVITE_BASE_URL`). Mobile deep link: `mehr://invite/<token>` → route `invite/[token]`.
- `POST /invitations` when a PENDING invitation exists: revoke the old one, create a new one.
- Couple-scoped access is always derived from the caller's active membership. No endpoint accepts a client-supplied `coupleId`.

## 4. Realtime (Socket.IO)

- Path `/realtime`. Client sends `auth: { token: <accessToken> }` in the handshake.
- Server verifies JWT and that the session is active; on success auto-joins room `couple:<id>` if the user has an active couple.
- Server disconnects the socket when the access token expires, the session is revoked, or the couple ends. Client reconnects with a fresh token.
- Server → client events:
  - `couple.created` `{ couple: CoupleSummary }` — to the inviter when their invitation is accepted.
  - `couple.ended` `{ coupleId }` — to both members. No reason, no author shown.
  - `session.revoked` `{}`
- No client → server events in Sprint 02.

## 5. Technical Director decisions (Sprint 02 defaults)

| ID | Decision |
|---|---|
| D-01 | Access token TTL 15 min. Refresh token TTL 30 days, rotated on every use. Reuse of a rotated token revokes the whole session family and returns `TOKEN_REUSED`. |
| D-02 | Passwords: argon2id (keep bcrypt cost ≥ 12 if Sprint 01 already uses it). Min length 10. |
| D-03 | Invitation token: 32 random bytes, base64url. Store SHA-256 hash only. TTL 72 h. Single use. One PENDING invitation per inviter. |
| D-04 | Accept is one DB transaction with row locks; DB constraint guarantees one active couple per user (partial unique index on active membership). Concurrent accepts: exactly one wins, others get a defined error code. |
| D-05 | Leaving: either member may leave alone, no partner approval. Couple → `ENDED` with `endedAt`. Both lose access immediately; sockets leave the room; partner sees a neutral "shared space ended" state. Accounts stay intact. Shared data is retained but inaccessible; no deletion yet (retention policy = pending founder/legal decision). |
| D-06 | Age: 18+ self-attestation (`ageConfirmed: true` required). No birth date stored. Pending legal confirmation per market. |
| D-07 | Rate limits: auth endpoints 10/min per IP; 5 failed logins per account per 15 min; invitation preview/accept/decline 20/min per user. Storage pluggable (memory now, Redis later). |
| D-08 | Email: provider behind a `Mailer` interface. Dev/test = console/Mailpit SMTP. Verification and reset tokens: random, hashed, single-use, 24 h / 30 min TTL. Email verification is not required to use the app in Sprint 02. |
| D-09 | Never log passwords, tokens, invitation tokens, push tokens, or message content. |
| D-10 | Push notifications are opt-in. The app asks only after a user action that explains why. |
