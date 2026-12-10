<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/glyph-on-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/glyph-on-light.png">
  <img src="assets/glyph-on-dark.png" alt="Glyph Pool" width="72" height="72" align="right">
</picture>

# Architecture

Status: normative. The production target is the origin VPS Bun/Hono pool with an HTTP scorer; the
Cloudflare Worker + Durable Object path remains the migration target. No production deployment
exists yet, and the two paths are labelled wherever they differ.

## 1. Scope

**Goals**

- Let small miners join a community pool without operating a Qubic node.
- Give miners one persistent, typed session with predictable work and payouts.
- Re-score every share locally before submission; never submit an unscored share.
- Keep mining lifecycle, verdicts, and balances provider-authoritative.
- Publish an auditable ledger and isolate the payout signer from the request path.
- Run web and API on Cloudflare, run compute-heavy origin services on the VPS.

**Non-goals**

- Running a Qubic node or speaking the Qubic peer protocol.
- A shared protocol npm package or a public RPC proxy.
- On-chain governance or a pool token.
- Custody of miner funds beyond accrued, settlement-confirmed balances.
- Multi-region active-active is out of scope for the pre-release; that is a later capacity project.

## 2. Invariants

1. **No direct Qubic node access.** No component runs a node, opens a Qubic peer
   socket, or needs a node credential. The provider is the only mining-chain
   path. Glyph API is read-only network data and an optional payout broadcaster.
2. **Provider authority.** The provider is authoritative for identity stage,
   assignments, anchor/task state, solution verdicts, and balances. The pool may
   reject locally before submitting; it may never create credit without a
   provider verdict, and credit fixes only after an on-chain commit or an
   explicit epoch-close reconciliation.
3. **Local re-score is a gate, not a second truth.** Every share is re-scored
   before submission. A local reject stops the share. A local accept is forwarded;
   the provider verdict plus the on-chain commit decides credit. Disagreements
   are recorded and alerted.
4. **The wire contract is a specification, not a package.** `protocol` contains
   the spec, JSON Schema, and fixtures. No implementation imports an npm package
   from it.
5. **ANN is inline and integrity-checked.** A job carries the canonical
   34,816-byte parent ANN as bytes with its provider identity (tick, index,
   score) and schema-declared length. It is never hex, never truncated, and
   never repacked. Task hashes live in `job.task`; task artifacts (targets,
   releases) are content-addressed and fetched over HTTPS from the pool artifact
   store (R2 is the target backend), not inlined per job.
6. **Idempotent money paths.** Shares, provider submissions, and payouts have
   durable idempotency keys. The ledger is append-only double-entry.
7. **Secrets are isolated.** Provider tokens, better-auth secrets, Turnstile
   secrets, R2 keys, and payout keys live in separate scopes. The payout key is
   never reachable from the web or pool request path.
8. **Production deploys only from `main`.** Work happens on `dev` and locally;
   `main` is the release branch. See [CONTRIBUTING.md](CONTRIBUTING.md).

## 3. Components

| Component | Repo | Runtime | Responsibility |
| --- | --- | --- | --- |
| Web | `web` | Cloudflare Worker (Next.js via OpenNext); Bun locally | Public pages, dashboard, auth forms, session-aware loads |
| Pool API / WS | `pool` | Origin VPS Bun/Hono (current); Cloudflare Worker + DO target | Auth, GPP/1 gateway, share intake, ledger, admin |
| Mining sessions | `pool` | Durable Object `MiningSession` (target) | One authenticated WebSocket per miner; resume, credit, backpressure |
| Provider feed | `pool` | Durable Object `ProviderFeed` (target) | One provider SSE/assignment feed per tenant; fan-out, cursor, resync |
| Payout signer | external (target: `pool` signer entrypoint) | Outside this service; target is an isolated origin process with its own key | Not implemented here; an external signer may transfer, and the pool records the operator-supplied reference |
| Scorer | `scorer` | C++20 engine: internal HTTP service on origin VPS, shared library for miner FFI | Deterministic bpp9000 re-score; ABI v2 parent outputs; AVX2/AVX-512/scalar dispatch; no sidecar |
| Database | external Postgres / `infra` locally | PostgreSQL 17 (direct; Hyperdrive target) | Users, identities, jobs, shares, ledger, payouts, audit |
| Edge state | Cloudflare | DO storage, KV, Cache API (target); Redis today for auth rate limits | Sessions, rate limits, cursors, leases |
| Object storage | Cloudflare R2 (target) | — | Task artifacts, releases, backups; current runtime serves artifacts from PostgreSQL |
| Mining provider | external | HTTPS + SSE | Sole Qubic mining lifecycle: identities, assignments, verdicts, balances |
| Glyph API | external | HTTPS read-only + optional broadcast | Network/identity reads; signed payout broadcast when enabled |

Hard boundary: **the pool never talks to a Qubic node.** It has no node URL, no
node client, and no node credentials. See
[pool/docs/PROVIDER.md](https://github.com/glyph-pool/pool/blob/main/docs/PROVIDER.md)
and [pool/docs/GLYPH.md](https://github.com/glyph-pool/pool/blob/main/docs/GLYPH.md).

## 4. Runtime flow (current runtime)

```mermaid
sequenceDiagram
    autonumber
    participant M as Miner TUI
    participant E as Cloudflare edge
    participant P as Pool API (Bun/Hono :4000)
    participant G as GPP gateway (in-process)
    participant F as Provider
    participant S as Scorer (HTTP :4100)
    participant DB as PostgreSQL
    participant GA as Glyph API

    M->>E: WSS /gpp/v1
    E->>P: Tunnel → Caddy → :4000
    P->>G: upgrade /gpp/v1
    G->>DB: authenticateRigToken(token) → rigId + userId
    G-->>M: welcome, epoch, job
    G->>F: assignments / context / anchor polling
    F-->>G: identity, phase, anchor, task, ANN
    G->>S: POST /v1/score
    S-->>G: score/shift and parent rating
    G->>DB: persist job/share/verdict
    M->>G: share (shareId, uint64 hint, full 32-byte solution)
    G->>S: re-score full solution
    alt local reject
      G-->>M: final local reject; no credit
    else local accept
      G->>F: solution submit (payload-derived key, full nonce)
      F-->>G: verdict
      G->>DB: hold accepted_uncommitted; credit on onchain
      G-->>M: verdict
    end
    P->>GA: status/identity reads (read-only)
```

The GPP gateway, resume state, submission worker, ledger and payout routes run
inside the single pool process. The Durable Object `MiningSession`/`ProviderFeed`
split is the target migration, not the current deployment.

Jobs and epoch phases are pushed through the session. The current provider job source polls
context, assignments and anchor (5 s refresh, 30 s stale grace); the provider client also implements
an SSE parser, but the runtime does not wire an SSE feed yet. Miner hashrate and
credit/backpressure travel on the same session.

## 5. Wire protocol

`protocol` defines GPP/1:

- WSS `/gpp/v1`, one MessagePack envelope per binary frame.
- Handshake, rig-token auth, version/capability negotiation before jobs.
- Epoch/phase/job push; parent ANN as raw bytes with provider identity and
  schema-declared length; task hashes in `job.task`.
- Share submission with a client `shareId`, a uint64 search-index hint, and the
  full 32-byte solution (the Qubic nonce); dedup is `(jobId, sha256(solution))`.
  Verdict, difficulty, hashrate, credit/backpressure messages follow.
- Resume with replayed recent verdicts and the current `epoch`/`job`/`difficulty`;
  typed errors and close codes.

Task artifacts are fetched out of band over HTTPS (served from the pool's
content-addressed store; R2 is the target backend), verified against the
content hash in the job. Jobs never inline a task artifact. Changing GPP/1 is a
protocol change under [GOVERNANCE.md](GOVERNANCE.md).

## 6. Provider boundary

The provider is a stateful external system with a finite capability surface.
The pool uses every capability it needs, within the provider's quota and retry
policy. It does not re-derive provider state locally.

| Capability | Pool use |
| --- | --- |
| Status / tenant | Gate job issue and submissions; surface degraded mode |
| Identity claim / stage / release | Bind an identity; only `hosted`+`live` ids mine |
| ID batches | Durable pre-allocated submission IDs |
| Assignments | 5 s snapshot refresh with a 30 s stale grace; per-tenant snapshot |
| Context / phase / events / anchor | Authoritative epoch and anchor state |
| Task data / roots / parents / tree | Build jobs; verify hashes and lengths |
| Prediction | Epoch-close work targeting and settlement checks |
| Solution submit / lookup / detail | Submit with dedup ID; resolve ambiguous outcomes |
| Balance | Spectrum/deposit balance only; never treated as earnings or revenue |
| Metrics / attestations | Operations, audit, and verdict evidence |
| Rig alerts / errors / whoami | Per-rig health; never block mining on telemetry |

### Degraded-mode matrix

| Failure | Behavior |
| --- | --- |
| Provider context/SSE unavailable | Keep the last valid job until its freshness window closes; stop issuing new work; show `provider_degraded`; retry with backoff |
| SSE gap (missing/overlap event ID, 400/410) | Cancel in-flight jobs, full context + assignment resync, re-score queued shares, notify sessions |
| Assignment poll stale >2 intervals | Stop issuing new jobs; keep existing valid jobs until deadline |
| Solution submit timeout / unknown | Persist intent first; lookup by dedup ID on a 5 s → 30 s → 5 min → 15 min schedule; terminal after 1 h, then audit and surface to the miner |
| Balance mismatch | Block payout for the identity; alert; reconcile before retry |
| Provider 429/503 | Honour `Retry-After`; circuit breaker opens after 5 failures in 30 s; one half-open probe |

Provider calls never happen inside a database transaction. Retries are bounded
in the request path and continue in the background queue with jitter. Provider
response schemas are validated; an unknown shape is an error, not an empty
result. API versions and capability changes are recorded in the provider client
and release notes.

## 7. Scoring and credit

1. The miner submits `(jobId, shareId, uint64 nonce hint, 32-byte solution)`.
2. The pool validates session/job state, the idempotency key, and the
   `(jobId, sha256(solution))` work identity.
3. The scorer re-scores. Scorer unavailable or timed out: **fail closed**; no
   credit, no provider submit, retryable error to the miner.
4. Local reject: persist `scorer_rejected`, no provider call.
5. Local accept: submit to the provider with a deterministic key derived from
   the immutable payload (the provider returns its own dedup reference).
6. Provider `accepted`: hold provisional until an on-chain commit (or an
   explicit epoch-close reconciliation) is observed; then write the score
   credit. `pending`: hold. `rejected`: record reason and surface it.
7. If local and provider disagree, record both, alert, and follow the provider
   for credit. A mismatch never silently changes a past ledger entry.

Every job records the bpp9000 algorithm version. Pinning one scorer build per epoch and enforcing
a dual-run window before an upgrade are targets; the current runtime does not verify that the
deployed scorer matches the job's recorded version. Scorer vectors are shared with `protocol`
fixtures where applicable.

## 8. Identity lifecycle

- **Claim**: `POST /computors/claim` is idempotent per miner. The returned
  identity is `issued`; it is not eligible to mine yet.
- **Stage**: `GET /computors/mine` is polled. Only `hosted` with `live=true` can
  receive jobs. The pool stores the provider stage before marking a miner active.
- **Lease**: a claim is bound to a miner session with a bounded lease. The
  session heartbeat renews it. Lease expiry does **not** release the provider
  identity; it marks the miner idle and allows a re-claim on reconnect.
- **Release**: `POST /computors/release` is an explicit drain/revoke action, not
  a reaction to a dropped WebSocket. Transient disconnect, half-open TCP, or a
  pool restart never releases a claim. Release is retried and only local state
  becomes `released` after provider confirmation.
- **Recovery**: on startup, `GET /computors/mine` reconciles local claims.
  Provider state wins. Stale local leases expire; no identity is released
  automatically. A qualified identity in the current epoch is never released.
- **Reconnect**: the same miner may re-claim its identity. A claim is not tied to
  a TCP socket or a single pool instance.

## 9. Payouts

The pool owns the ledger, not the key. Revenue is never inferred from a provider
balance; it enters only through an imported external settlement statement.

1. Epoch close writes provider-confirmed score credits (on-chain commit or
   explicit epoch-close reconciliation for each accepted share).
2. An operator imports the external settlement statement; the ledger recognizes
   the receivable and distributes it to miner payables, the fee, and treasury.
3. A payout request reserves the amount; an admin approves it. Marking it `paid`
   requires a real external transfer reference. There is no automatic provider
   transfer call: the Qubic provider API exposes no earnings/transfer endpoint.
4. The isolated `payout-signer` (target: VPS, separate credentials) may perform
   the transfer and report a transaction hash, but it is outside this service
   and outside the pool request path. Retries reuse the same payout ID; a
   partial batch leaves the remaining intents pending.
5. Per-payout and per-day limits, a hold period, and a manual approval gate apply
   before signing.
6. Reconciliation compares the external settlement statement, provider verdict
   totals, ledger liability, and on-chain payout outcomes before the next run.
   A mismatch blocks further payouts. Provider balance snapshots are never
   treated as revenue.

No key material, seed, or signer token is stored in the pool, repository, CI
logs, or R2. If no external transfer is performed, payouts stay approved; the
pool never invents a transaction or a `paid` state.

## 10. Auth and trust

- **Web**: better-auth username + password, synthetic email
  `<username>@id.glyph-pool.invalid`, optional admin role, Turnstile on browser
  sign-up. Browser auth calls same-origin `/api/*`; the web Worker proxies to
  `API_ORIGIN`, so browser DNS/CORS never depends on the API hostname. Cookies
  are `HttpOnly`, `Secure`, `SameSite=Lax`, host-only for the web origin by default; an operator
  may deliberately set `.pool.glyphq.org` to share sessions with the API host.
- **TUI**: no login. A user creates a rig in the dashboard and enters the
  one-time `gpr_...` rig token into the miner. The pool validates it against
  the rig table at the GPP/1 handshake; revoked or unknown tokens are
  `AUTH_INVALID`. Rig tokens do not expire on their own, and there is no
  in-session credential refresh. Rotating the rig in the dashboard and
  reconnecting replaces the credential; revoking it takes effect on the next
  handshake.
- **Token storage**: the miner stores the token in a `0600` credential file
  (the reference miner uses `~/.config/glyph-pool/credentials`) or an
  equivalent operator-managed secret store; `GLYPH_RIG_ID` and one-shot
  `--rig` bootstrap it for automation. Tokens are never written to logs,
  config files, shell history, or process arguments.
- **CSRF/origin**: browser mutations require the session cookie and an allowed
  `Origin`; WSS upgrades validate `Origin` for browsers and the rig token for
  all miners. Admin actions are HTTP-only and role-checked; the WSS surface has
  no admin commands.

## 11. Persistence

PostgreSQL is the durable store (direct connection today; Hyperdrive is a target
for the Worker path):

- better-auth users/sessions/accounts; miners; rigs; identity leases.
- jobs, shares, scorer results, provider verdicts, task artifacts.
- double-entry ledger entries, balances, payout requests and outcomes.
- provider ID batch cursors, SSE event cursors, audit events.

Idempotency is enforced by unique keys: `(miner_id, client_share_id)`,
`(job_id, solution_hash)`, `(provider_submissions.solution_hash)`,
`(provider_submissions.idempotency_key)`, and `payout_id`. The provider
idempotency key is derived from the immutable submit payload; the provider
returns a separate dedup reference for receipt lookup. Pre-allocated provider
IDs are a durable resource: the batch cursor is persisted before an ID is handed
out; a restart resumes the cursor, never reuses IDs.

The current runtime keeps session/resume state in process memory and task
artifacts in Postgres. Durable Object storage for per-session state and the
tenant feed cursor, and R2 for content-addressed artifacts/releases/backups, are
targets. Redis backs auth rate limits today; the target edge path uses DO
storage, KV, and the Cache API.

## 12. Cloudflare-first deployment

| Layer | Production | Local |
| --- | --- | --- |
| Web | Cloudflare Worker (`pool.glyphq.org`) | Next.js dev / Docker :3000 |
| Pool HTTP/WS | Origin VPS Bun/Hono behind Tunnel (`api.pool.glyphq.org`); Worker + DO target | Bun/Hono :4000 |
| Database | PostgreSQL 17 (direct; Hyperdrive target) | Compose PostgreSQL |
| Artifacts | PostgreSQL content-addressed store via `GET /v1/tasks/:sha256` (R2 target) | same |
| Scorer | VPS :4100 when deployed, HTTP service | Compose `scorer` :4100 |
| Payout signer | external (target: VPS isolated process) | not run; fake broadcaster forbidden |
| Edge state | DO storage/KV/Cache | Redis |

Cloudflare supplies TLS, WAF, rate limits, Turnstile, R2, Queue, and Hyperdrive.
The production target is the Bun/Hono pool on the origin VPS behind `cloudflared`; the Worker +
Durable Object path is the migration target. The VPS has no inbound public ports. When deploying,
deploy web and the API from `main`; run migrations from `main`; deploy origin services over SSH
with a deploy key. Never deploy from a topic branch.

Local Docker Compose is a parity environment, not the production topology.
`web` and `pool` must still build/run under Bun for local integration tests.

## 13. Capacity and scaling

Initial targets to validate, not guarantees:

- 1,000 concurrent miner sessions per tenant, sharded across Durable Objects.
- 100 share validations/s per tenant at p99 < 250 ms excluding provider latency.
- Provider QPS stays under the partner quota; one `ProviderFeed` per tenant, not
  one per Worker instance.
- PostgreSQL growth budget covers one year of shares, ledger, and audit; measure
  per epoch before launch.
- R2 task-artifact egress and signed-URL concurrency are measured, not assumed.

Scale by sharding `MiningSession` and `ProviderFeed`, then by adding scorer
capacity on the origin. Do not scale by multiplying provider polls per instance.
WSS fan-out uses DO RPC/broadcast; no Worker-global state.

## 14. Configuration

Public hosts: `pool.glyphq.org` (web) and `api.pool.glyphq.org` (API/WSS).
Cookies are host-only for the web origin by default (`COOKIE_DOMAIN` empty); production accepts
exactly `.pool.glyphq.org` only when sessions are deliberately shared with the API host. Local
defaults: web `:3000`, pool `:4000`, scorer `:4100`, Postgres `5432`, Redis `6379`.

Environment and secret inventories live in
[pool/.env.example](https://github.com/glyph-pool/pool/blob/main/.env.example)
and [infra/.env.example](https://github.com/glyph-pool/infra/blob/main/.env.example).
The pool fails closed at startup when:

- `DATABASE_URL` is missing, malformed or unreachable;
- `BETTER_AUTH_SECRET` is missing, shorter than 32 characters, or a placeholder;
- in production, `BETTER_AUTH_URL`/`WEB_ORIGIN` are not HTTPS on the same origin, or
  `PUBLIC_API_BASE_URL` is missing/non-HTTPS/on the provider host;
- in production, `REDIS_URL` is missing, `COOKIE_DOMAIN` is not empty or exactly
  `.pool.glyphq.org`, or the Turnstile pair is partial/missing without `TURNSTILE_OPT_OUT=true`;
- a configured `METRICS_TOKEN`, R2 credential, Turnstile secret, provider token or payout-signer
  token is a shipped placeholder.

Missing `PROVIDER_BASE_URL`/`PROVIDER_API_TOKEN` or `SCORER_URL` does **not** stop the HTTP API:
the mining runtime stays explicitly degraded and issues no jobs. There is no `ENVIRONMENT`
Worker variable or debug bypass in the current pool.

The complete secret inventory is: `BETTER_AUTH_SECRET`, `PROVIDER_API_TOKEN`,
`TURNSTILE_SECRET_KEY`, `METRICS_TOKEN`, `PAYOUT_SIGNER_TOKEN`, R2 API
credentials, PostgreSQL credentials, and (if the payout signer is deployed) the
payout signer key. `SCORER_URL` is a non-secret endpoint; the current internal
scorer has no shared secret. Each secret has one owner and one rotation path;
none is committed.

## 15. Alternatives considered

| Decision | Chosen | Rejected alternative | Why |
| --- | --- | --- | --- |
| Chain access | Provider API only | Self-hosted node/RPC | No node operations, credentials, or sync; provider owns deposits/hosting |
| Protocol distribution | Spec + schemas + fixtures | Shared npm package | Independent implementations and no supply-chain coupling; conformance vectors catch drift |
| Web/API host | Web Worker + VPS API now; Worker/DO target | All services on one VPS | Edge TLS/WAF/Turnstile/R2 for web; VPS handles the API until DO migration |
| Mining state | Durable Objects + Postgres | Worker globals + Redis only | Per-session isolation and crash recovery; DO storage for live state |
| Payouts | Isolated signer + outbox | Signer in pool request path | Key isolation and approval limits; a compromised API cannot sign |
| Protocol style | Persistent typed session | Stateless HTTP share posts | Resume, credit/backpressure, epoch push, one auth handshake |

Keeping a node would remove provider dependence but adds sync, storage,
credentials, and a second source of truth; it is out of scope until the VPS
decoupling project. A shared package would reduce duplication but couple every
release and weaken the ability to run independent miners.

## 16. Risks and mitigations

| Risk | Mitigation |
| --- | --- |
| Provider outage or quota | Degraded matrix, circuit breaker, bounded retries, no invented work |
| Provider contract drift | Versioned adapter, schema validation, release notes, contract tests |
| Scorer divergence | Pin build per epoch, dual-run window, conformance vectors, alert on local/provider mismatch |
| Payout key compromise | Separate VPS process, KMS/HSM-backed key, approval + limits, no network path from pool |
| Ledger bug | Double-entry invariants, idempotency keys, reconciliation, restore drills |
| Cloudflare limits | DO sharding, message size limits, backpressure, capacity tests |
| Postgres outage | Hyperdrive retry, fail-closed shares, read-only status page, restore runbook |
| Turnstile outage | Fail closed for browser sign-up; sign-in and existing sessions continue under rate limits |
| Secrets leak | Scoped secrets, redaction, rotation, no secrets in logs/build args |
| Regulatory/security | No token, no yield promises, published fee/ledger, counsel before launch |

## 17. Failure matrix

| Component down | Mining | Credit | Payout | User-visible |
| --- | --- | --- | --- | --- |
| Provider | Pause new jobs at freshness limit | Hold verdicts; reconcile later | Block | `provider_degraded` |
| Scorer | Fail closed for new shares | No new credit | Unaffected | retryable error |
| Postgres | Stop accepting writes | No new credit | Block | maintenance/error |
| Durable Object (target) | Affected sessions reconnect | Existing ledger intact | Unaffected | reconnect |
| R2 (target) | Jobs with uncached artifacts pause | Existing credit intact | Unaffected | artifact retry |
| Tunnel/VPS | No scoring/payout signing | No new credit/signing | Hold | origin unavailable |
| Cloudflare edge | Full outage | Ledger intact | Hold | site/API down |
