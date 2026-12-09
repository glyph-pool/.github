<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/glyph-on-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/glyph-on-light.png">
  <img src="assets/glyph-on-dark.png" alt="Glyph Pool pickaxe mark" width="72" height="72" align="right">
</picture>

# Architecture

Glyph Pool is a community mining pool for Qubic L1. This document describes the
system boundaries, the runtime flow, the trust model, and the deployment
topology. It is normative for all repositories in the organization.

## Invariants

1. **No direct Qubic node access anywhere.** No component runs a Qubic node,
   speaks the Qubic peer protocol, or connects to Qubic RPC. The pool obtains
   every piece of mining lifecycle state from a partner **mining provider**
   over its HTTP API. The provider is the sole authority for lifecycle state,
   solution verdicts, and balances.
2. **The provider base URL is configuration.** Only `PROVIDER_BASE_URL` selects
   the provider. It defaults to the placeholder `https://provider.example` in
   examples and has no hard-coded production value in source.
3. **Read-only network data comes from Glyph API.** Ticks, status, and identity
   reads use `GLYPH_API_URL` (`https://api.glyphq.org`). Glyph API is never used
   for mining submission.
4. **The pool re-scores every accepted share.** A share that cannot be
   re-scored by the native scorer is rejected. The provider verdict is
   authoritative for credit; the local score is the pool's independent check.
5. **The wire protocol is the contract.** Miners and the pool depend only on
   the specification in `protocol`, not on a shared npm package.
6. **Task artifacts are content-addressed.** Jobs reference artifacts by hash
   and URL (HTTPS/R2); artifacts are never inlined per job.

## Components

| Component | Stack | Default port | Responsibility |
| --- | --- | --- | --- |
| `protocol` | Markdown, JSON Schema, fixtures | — | Canonical MessagePack-over-WSS envelope spec, error codes, conformance fixtures. No code, no package. |
| `scorer` | C++20, CMake | 4100 (HTTP) | Native scoring engine. Library + CLI + HTTP service for the pool + stdio sidecar for the TUI miner. |
| `pool` | Bun 1.4, TypeScript, better-auth | 4000 | Miner sessions and jobs, share intake, local re-scoring, provider lifecycle calls, ledger and payouts, admin API. |
| `miner` | Bun/TypeScript, C++ sidecar | — | Reference miner and terminal UI miner; embeds or spawns the scorer sidecar. |
| `web` | SvelteKit 2, Svelte 5, Tailwind 4, Bun | 3000 | Dashboard, public statistics, docs, auth forms. Cookie sessions. |
| `infra` | Docker Compose, Caddy, Cloudflare | 80/443 | Topology, ingress, tunnel, backups, observability configuration. |

Services communicate over a private Compose network. Only Caddy is exposed to
the tunnel; PostgreSQL and Redis are never published.

## Runtime flow

```mermaid
sequenceDiagram
    autonumber
    participant M as Miner (WSS client)
    participant P as Pool (4000)
    participant S as Scorer (4100)
    participant PR as Mining provider
    participant G as Glyph API
    participant DB as PostgreSQL / Redis

    M->>P: WSS handshake (version, capabilities, auth)
    P->>PR: identity claim / tenant status
    PR-->>P: identity, tenant, phase, assignments
    P->>G: ticks / status (read-only)
    G-->>P: network data
    P->>PR: root/parent ANN, task data, anchor
    PR-->>P: job material (hashes + artifact URLs)
    P->>M: epoch phase + job push (ANN as bytes)
    M->>M: fetch task artifact, verify hash
    M->>P: share submit (idempotency key, nonce)
    P->>S: re-score share
    S-->>P: local score / reject
    P->>PR: solution submit (dedup ID)
    PR-->>P: verdict
    P->>DB: ledger entry, balance, hashrate
    P->>M: verdict + difficulty update
```

Jobs are pushed on epoch phase changes; assignments are polled every 30
seconds as a consistency floor. Miner hashrate reports and credit/backpressure
flow over the same session. Reconnect uses resume with the last acknowledged
job, and provider SSE reconnects use `Last-Event-ID`.

## Provider boundary

The pool treats the provider as a stateful external system with a finite,
documented capability surface. It must use these capabilities at maximum rather
than re-deriving state locally.

| Capability | Pool usage |
| --- | --- |
| Identity claim / release / mine | Bind a miner identity to the tenant for the mining lifecycle; release on session teardown. |
| Tenant / status | Gate job push and submissions on tenant eligibility; surface status in the dashboard. |
| Assignments | Poll every 30 s; reconcile with pushed phase/job state. |
| Ant context / phase / events (SSE) | Authoritative phase transitions; reconnect with `Last-Event-ID`; dedupe by event ID. |
| Context fetch | Conditional `GET` with `ETag`; treat `304` as unchanged. |
| Anchor | Anchor task material for the current epoch. |
| Task data | Resolve artifact URLs and hashes; never inline artifacts in jobs. |
| Root / parent ANN | Job material; serialized as bytes on the wire. |
| Tree / prediction | Difficulty and work targeting for the current epoch. |
| Solution submit / lookup / verdict | Submit with an idempotency key; look up ambiguous outcomes; credit only on verdict. |
| Balances | Reconcile ledger against provider balances; never invent balances. |
| ID batches | Pre-allocate submission identifiers to keep submits deduplicated. |
| Metrics / attestations | Operational telemetry and provider attestation records. |
| Rig alerts / errors | Surface per-rig health; never silently swallow provider errors. |

Failure rules:

- All provider calls use bounded timeouts, retries with backoff for idempotent
  operations, and structured error mapping.
- SSE reconnects resume from the last event ID; a gap forces a full context
  resync before jobs resume.
- Submissions are deduplicated by client idempotency key and provider ID; a
  submit with unknown outcome is looked up, not blindly retried.
- Provider credentials are supplied only through environment/secret mounts and
  never logged.

## Protocol

The miner ↔ pool protocol is an open, Qatum-like but stricter design:

- WSS transport, exactly one MessagePack envelope per binary WebSocket frame.
- Persistent session: handshake, authentication, version and capability
  negotiation before any job traffic.
- Epoch phase and job push, with ANN transmitted as raw bytes (not hex).
- Share submission carries a client-generated idempotency key.
- Verdicts, difficulty updates, and hashrate reports are typed messages.
- Credit/backpressure messages let the pool throttle a miner without dropping
  the session.
- Reconnect/resume with acknowledged job state.
- Typed error codes with stable numeric identifiers.
- Task artifacts are fetched out of band over HTTPS/R2 and verified against the
  hash in the job.

The specification, JSON Schema, and conformance fixtures live in `protocol`.
Changing the wire format is a protocol change and follows
[GOVERNANCE.md](GOVERNANCE.md).

## Scoring and credit

1. The miner submits a share with an idempotency key.
2. The pool validates session state and the job reference.
3. The pool re-scores the share with the native scorer over HTTP (4100).
4. Invalid or unscorable shares are rejected and never forwarded.
5. Valid shares are submitted to the provider with a deduplicated ID.
6. The provider verdict determines credit; the ledger records score, verdict,
   and identifiers.
7. Balances are reconciled against provider balances before payout.

The TUI miner runs the same scorer as a stdio sidecar for local pre-checks; the
pool's re-score is independent and authoritative for acceptance.

## Auth and trust model

- **Web:** better-auth 1.7.x in `pool`. Username + password; sessions are
  HTTP-only cookies on `pool.glyphq.org` scoped to the pool API. Plugins:
  `username()`, `bearer()`, `admin()`, and captcha/Turnstile on auth forms.
- **Username-only signup:** users choose a username and password. A synthetic
  email `<username>@id.glyph-pool.invalid` satisfies storage requirements; it is
  never used for delivery and is reserved by the `.invalid` TLD. The signup UI
  states this explicitly.
- **TUI:** authenticates with the same credentials, receives the
  `set-auth-token` response header, and stores the token with `Bun.secrets`.
  Subsequent requests use the bearer plugin.
- **Authorization tiers:** anonymous (public stats), miner (session), admin
  (explicit admin role, never self-assigned). Admin actions are audited.
- **Payout isolation:** the payout signer is a separate service/process with a
  dedicated key, not reachable from the web or pool request path. See
  [GOVERNANCE.md](GOVERNANCE.md).
- **Secrets:** environment or mounted secret files only; no secrets baked into
  images. Provider tokens, database credentials, and signer material are
  distinct and independently rotatable.

## Cloudflare

- **Tunnel** carries all ingress; no inbound ports are opened on the host.
- **WAF and rate limits** protect auth, submission, and public APIs; the
  WebSocket upgrade path has its own limits.
- **Turnstile** guards signup and sign-in forms.
- **R2** stores release artifacts, backups, and content-addressed task
  artifacts.
- **Cache rules** serve public statistics from the edge with short TTLs;
  authenticated responses are never cached.
- **Workers/Pages** is optional for the web frontend only. The pool, scorer,
  PostgreSQL, and Redis stay on Docker: they need long-lived WebSockets and
  native compute and must never be deployed to Workers.

## Deploy topology

```mermaid
flowchart LR
    U[Miners / browsers] --> CF[Cloudflare edge<br/>WAF · Turnstile · cache]
    CF --> T[Cloudflare Tunnel]
    T --> C[Caddy]
    C --> W[web :3000]
    C --> A[api.pool :4000]
    A --> S[scorer :4100]
    A --> PG[(PostgreSQL 17)]
    A --> R[(Redis)]
    A --> PR[Mining provider]
    A --> G[Glyph API]
    A -. artifacts .-> R2[(R2)]
    W --> A
```

Docker images are multi-stage and run non-root where the runtime allows, with
healthchecks and no secrets baked. Compose files live in `infra` and reference
sibling build contexts via `${POOL_CONTEXT:-../pool}`, `${WEB_CONTEXT:-../web}`,
and `${SCORER_CONTEXT:-../scorer}`.

## Ports and environment

| Variable | Consumer | Default |
| --- | --- | --- |
| `PORT` | pool, web | 4000, 3000 |
| `SCORER_PORT` | scorer HTTP | 4100 |
| `PROVIDER_BASE_URL` | pool | `https://provider.example` (placeholder) |
| `GLYPH_API_URL` | pool, web | `https://api.glyphq.org` |
| `DATABASE_URL` | pool | — |
| `REDIS_URL` | pool | — |

See [docs/CONVENTIONS.md](docs/CONVENTIONS.md) for naming rules.
