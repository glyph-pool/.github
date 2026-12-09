<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/glyph-on-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/glyph-on-light.png">
  <img src="assets/glyph-on-dark.png" alt="Glyph Pool" width="72" height="72" align="right">
</picture>

# Architecture

Status: scaffold. This document is normative for all repositories in the
organization. It defines boundaries, authorities, failure behavior, and the
production topology. Implementation detail belongs in each repository's docs.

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
- Custody of miner funds beyond accrued, provider-confirmed balances.
- Multi-region active-active in the scaffold; that is a later capacity project.

## 2. Invariants

1. **No direct Qubic node access.** No component runs a node, opens a Qubic peer
   socket, or needs a node credential. The provider is the only mining-chain
   path. Glyph API is read-only network data and an optional payout broadcaster.
2. **Provider authority.** The provider is authoritative for identity stage,
   assignments, anchor/task state, solution verdicts, and balances. The pool may
   reject locally before submitting; it may never create credit without a
   provider verdict.
3. **Local re-score is a gate, not a second truth.** Every share is re-scored
   before submission. A local reject stops the share. A local accept is forwarded;
   the provider verdict decides credit. Disagreements are recorded and alerted.
4. **The wire contract is a specification, not a package.** `protocol` contains
   the spec, JSON Schema, and fixtures. No implementation imports an npm package
   from it.
5. **ANN is inline and integrity-checked.** A job carries the canonical
   34,816-byte parent ANN as bytes with its provider identity (tick, index,
   score) and schema-declared length. It is never hex, never truncated, and
   never repacked. Task hashes live in `job.task`; task artifacts (targets,
   releases) are content-addressed and fetched from R2/HTTPS, not inlined per job.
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
| Web | `web` | Cloudflare Worker (SvelteKit); Bun locally | Public pages, dashboard, auth forms, session-aware loads |
| Pool API / WS | `pool` | Origin VPS Bun/Hono (current); Cloudflare Worker + DO target | Auth, GPP/1 gateway, share intake, ledger, admin |
| Mining sessions | `pool` | Durable Object `MiningSession` (target) | One authenticated WebSocket per miner; resume, credit, backpressure |
| Provider feed | `pool` | Durable Object `ProviderFeed` (target) | One provider SSE/assignment feed per tenant; fan-out, cursor, resync |
| Payout signer | `pool` signer entrypoint | Origin VPS, isolated process | Consumes approved outbox intents, signs, broadcasts, reports results |
| Scorer | `scorer` | C++20 HTTP service on origin VPS, private Tunnel | Deterministic bpp9000 re-score; library/CLI/HTTP/sidecar |
| Database | external Postgres / `infra` locally | PostgreSQL 17 via Hyperdrive | Users, identities, jobs, shares, ledger, payouts, audit |
| Edge state | Cloudflare | DO storage, KV, Cache API | Sessions, rate limits, cursors, leases; Redis locally |
| Object storage | Cloudflare R2 | — | Task artifacts, releases, backups |
| Mining provider | external | HTTPS + SSE | Sole Qubic mining lifecycle: identities, assignments, verdicts, balances |
| Glyph API | external | HTTPS read-only + optional broadcast | Network/identity reads; signed payout broadcast when enabled |

Hard boundary: **the pool never talks to a Qubic node.** It has no node URL, no
node client, and no node credentials. See
[pool/docs/PROVIDER.md](https://github.com/glyph-pool/pool/blob/main/docs/PROVIDER.md)
and [pool/docs/GLYPH.md](https://github.com/glyph-pool/pool/blob/main/docs/GLYPH.md).

## 4. Runtime flow

```mermaid
sequenceDiagram
    autonumber
    participant M as Miner TUI
    participant E as Cloudflare edge
    participant W as Web Worker
    participant P as Pool Worker
    participant D as Durable Object
    participant F as Provider
    participant S as Scorer (VPS)
    participant DB as PostgreSQL
    participant G as Glyph API

    M->>E: WSS /gpp/v1
    E->>P: upgrade
    P->>D: MiningSession (token, caps)
    D-->>M: welcome, epoch, job
    P->>F: assignments / context / SSE
    F-->>P: identity, phase, anchor, task, ANN
    P->>S: POST /v1/score
    S-->>P: score/shift or reject
    P->>DB: persist job/share/verdict
    M->>D: share.submit (idempotency key)
    D->>S: re-score
    alt local reject
      D-->>M: retryable/local reject; no credit
    else local accept
      D->>F: solution submit (dedup ID)
      F-->>D: verdict
      D->>DB: score credit / verdict / audit
      D-->>M: verdict
    end
    P->>G: status/identity reads (read-only)
```

Jobs and epoch phases are pushed through the session. Provider SSE reconnects
use `Last-Event-ID`; assignments are also polled every 30 s as a consistency
floor. Miner hashrate and credit/backpressure travel on the same session.

## 5. Wire protocol

`protocol` defines GPP/1:

- WSS `/gpp/v1`, one MessagePack envelope per binary frame.
- Handshake, bearer auth, version/capability negotiation before jobs.
- Epoch/phase/job push; parent ANN as raw bytes with provider identity and
  schema-declared length; task hashes in `job.task`.
- Share submission with client idempotency key; verdict, difficulty, hashrate,
  credit/backpressure messages.
- Resume with acknowledged job state; typed errors and close codes.

Task artifacts are fetched out of band from R2/HTTPS, verified against the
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
| Assignments | 30 s poll + SSE expedite; per-tenant snapshot |
| Context / phase / events / anchor | Authoritative epoch and anchor state |
| Task data / roots / parents / tree | Build jobs; verify hashes and lengths |
| Prediction | Epoch-close work targeting and settlement checks |
| Solution submit / lookup / detail | Submit with dedup ID; resolve ambiguous outcomes |
| Balance | Reconcile before payout approval |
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

1. The miner submits `(jobId, shareId, nonce, solution)`.
2. The pool validates session/job state and the idempotency key.
3. The scorer re-scores. Scorer unavailable or timed out: **fail closed**; no
   credit, no provider submit, retryable error to the miner.
4. Local reject: persist `scorer_rejected`, no provider call.
5. Local accept: submit to the provider with a durable dedup ID.
6. Provider `accepted`: write the score credit. `pending`: hold. `rejected`:
   record reason and surface it.
7. If local and provider disagree, record both, alert, and follow the provider
   for credit. A mismatch never silently changes a past ledger entry.

The scorer build is pinned per epoch and identified in every share record.
Deploying a new scorer mid-epoch requires a new epoch or an explicit dual-run
window; otherwise re-scoring the same input could change. Scorer vectors are
shared with `protocol` fixtures where applicable.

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

The pool owns the ledger, not the key.

1. Epoch close writes provider-confirmed score credits.
2. A payout run creates `payout_intent` rows in an outbox with a deterministic
   `payoutId`, amount, destination, epoch, and approval state.
3. The isolated `payout-signer` process (VPS, separate credentials) consumes
   approved intents. It signs and broadcasts through Glyph API
   `POST /v1/transactions` (broadcast enabled by the operator) or an approved
   manual treasury path.
4. The signer reports `broadcast`, `confirmed`, `failed`, and the transaction
   hash back to the ledger. Retries reuse the same `payoutId`; a partial batch
   leaves the remaining intents pending.
5. Per-payout and per-day limits, a hold period, and a manual approval gate apply
   before signing. The web/pool request path cannot call the signer.
6. Reconciliation compares provider balance, ledger liability, and on-chain
   payout outcomes before the next run. A mismatch blocks further payouts.

No key material, seed, or signer token is stored in the pool Worker, web Worker,
repository, CI logs, or R2. If the broadcaster is unavailable, payouts are held;
the pool never invents a transaction.

## 10. Auth and trust

- **Web**: better-auth username + password, synthetic email
  `<username>@id.glyph-pool.invalid`, optional admin role, Turnstile on browser
  sign-up. Browser auth calls same-origin `/api/*`; the web Worker proxies to
  `API_ORIGIN`, so browser DNS/CORS never depends on the API hostname. Cookies
  are `HttpOnly`, `Secure`, `SameSite=Lax`, scoped to `.pool.glyphq.org`.
- **TUI**: username/password is the primary flow, including production. Sign-in
  is protected by edge rate limits and better-auth's limiter rather than
  Turnstile, because a terminal cannot render the browser challenge. The token
  is a bearer credential with a short TTL and explicit revocation. A live WSS
  session is closed when its token expires or is revoked; reconnect requires a
  new token.
- **Token storage**: `Bun.secrets` when an OS keyring exists. Headless hosts may
  use `GLYPH_POOL_TOKEN` from a protected environment or a `0600` credentials
  file. Tokens are never written to logs, config files, shell history, or
  process arguments.
- **CSRF/origin**: browser mutations require the session cookie and an allowed
  `Origin`; WSS upgrades validate `Origin` for browsers and the bearer for all
  clients. Admin actions are HTTP-only and role-checked; the WSS surface has no
  admin commands.

## 11. Persistence

PostgreSQL via Hyperdrive is the durable store:

- better-auth users/sessions/accounts; miners; identity claims and leases.
- epochs, jobs, shares, scorer results, provider verdicts.
- double-entry ledger entries, balances, payout intents and outcomes.
- provider ID batch cursors, SSE event cursors, audit events.

Idempotency is enforced by unique keys: `(miner_id, client_share_id)`,
`(provider_dedup_id)`, `(job_id, nonce)`, and `payout_id`. Pre-allocated provider
IDs are a durable resource: the batch cursor is persisted before an ID is handed
out; a restart resumes the cursor, never reuses IDs.

Durable Object storage holds per-session resume state and the tenant feed cursor.
R2 holds content-addressed task artifacts, releases, and encrypted backups.
Redis is local/staging only for rate limits and cache; production uses DO
storage, KV, and the Cache API.

## 12. Cloudflare-first deployment

| Layer | Production | Local |
| --- | --- | --- |
| Web | Cloudflare Worker (`pool.glyphq.org`) | SvelteKit dev / Docker :3000 |
| Pool HTTP/WS | Origin VPS Bun/Hono behind Tunnel (`api.pool.glyphq.org`); Worker + DO target | Bun/Hono :4000 |
| Database | PostgreSQL via Hyperdrive | Compose PostgreSQL |
| Artifacts | R2 | local filesystem/R2 emulator if configured |
| Scorer | VPS :4100 behind private Tunnel | Compose `scorer` :4100 |
| Payout signer | VPS isolated process | not run; fake broadcaster forbidden |
| Edge state | DO storage/KV/Cache | Redis |

Cloudflare supplies TLS, WAF, rate limits, Turnstile, R2, Queue, and Hyperdrive.
The current production API is the Bun/Hono pool on the origin VPS behind
`cloudflared`; the Worker + Durable Object path is the target migration. The VPS
has no inbound public ports. Deploy web and the API from `main`; run migrations
from `main`; deploy origin services over SSH with a deploy key. Never deploy
from a topic branch.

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
Cookies use `.pool.glyphq.org`. Local defaults: web `:3000`, pool `:4000`,
scorer `:4100`, Postgres `5432`, Redis `6379`.

Environment and secret inventories live in
[pool/.env.example](https://github.com/glyph-pool/pool/blob/main/.env.example)
and [infra/.env.example](https://github.com/glyph-pool/infra/blob/main/.env.example).
Every consumer must fail closed at startup when:

- `PROVIDER_BASE_URL` is the placeholder or not HTTPS;
- a required auth/provider/Turnstile secret is missing or empty;
- the database URL is missing or not reachable;
- the scorer URL is missing in an environment that accepts shares;
- a production Worker is configured with `ENVIRONMENT=production` but a local
  URL or a debug bypass.

The complete secret inventory is: `BETTER_AUTH_SECRET`, `PROVIDER_API_TOKEN`,
`TURNSTILE_SECRET_KEY`, `SCORER_SHARED_SECRET`, R2 API token, PostgreSQL
credentials, and the payout signer key. Each has one owner and one rotation
path; none is committed.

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
| Durable Object | Affected sessions reconnect | Existing ledger intact | Unaffected | reconnect |
| R2 | Jobs with uncached artifacts pause | Existing credit intact | Unaffected | artifact retry |
| Tunnel/VPS | No scoring/payout signing | No new credit/signing | Hold | origin unavailable |
| Cloudflare edge | Full outage | Ledger intact | Hold | site/API down |
