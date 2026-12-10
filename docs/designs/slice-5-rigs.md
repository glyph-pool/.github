# Slice 5: rig identity and miner connection

Status: product decision and implementation contract. Supersedes miner login/bearer auth.

## Model

A **rig** is a user-owned mining endpoint, not a user login. The dashboard user
creates a rig, names it, and receives an opaque **Rig ID** exactly once. The
miner stores only that Rig ID and connects with it. There is no username,
password, session, or account screen in the miner.

- Token format: `gpr_<32 random bytes base64url>`.
- The pool stores SHA-256(token), a short prefix for display, owner, name,
  timestamps, and revocation state. Plaintext is never stored or logged.
- A Rig ID is a bearer credential. Treat it like an API key: show it once,
  allow rotation and immediate revocation.
- Browser rig management is authenticated by the normal better-auth session.
- GPP/1 authenticates the rig token during `hello`; the welcome identifies the
  rig and its owner. No job traffic before authentication.
- Revocation closes live sessions for that rig after a short drain.

## User journey

1. Sign in to the dashboard.
2. Rigs -> Create rig -> name it.
3. Copy the Rig ID (one-time reveal) or download a connect command.
4. On the mining machine: `glyph-miner --rig gpr_...` or paste when prompted.
5. The miner saves it with `0600`, connects, and starts mining. No login.
6. The dashboard shows online/offline, version, last share, accepted/rejected,
   and real credit for that rig.

## HTTP

All browser endpoints use the session cookie and same-origin `/api` proxy.

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/v1/rigs` | Create; returns plaintext token once |
| `GET` | `/v1/rigs` | List; never returns plaintext |
| `PATCH` | `/v1/rigs/:id` | Rename |
| `DELETE` | `/v1/rigs/:id` | Revoke |
| `POST` | `/v1/rigs/:id/rotate` | Replace token; old token invalid immediately |

## Miner

- Remove login, registration, session storage, refresh, and account screens.
- `--rig <id>`, `GLYPH_RIG_ID`, or first-run prompt; persist `0600`.
- Settings shows rig fingerprint/connection, replace token, disconnect; never
  the full token after entry unless the user deliberately reveals it.
- Missing/invalid/revoked token is a clear connect error, not a mining state.
- All mining credit is attributed to the rig owner.

## Security

- Tokens are high entropy, hashed at rest, compared in constant time.
- Rate-limit rig creation/rotation and GPP handshakes.
- Never expose rig tokens to the web after creation; logs redact them.
- Do not put rig tokens in URLs or query strings.
- Revocation and rotation are audited.
- Admin never needs a miner credential; ops sees rig metadata, not plaintext.
