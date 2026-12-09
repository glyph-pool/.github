<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/glyph-pool/.github/main/assets/glyph-on-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/glyph-pool/.github/main/assets/glyph-on-light.png">
    <img src="https://raw.githubusercontent.com/glyph-pool/.github/main/assets/glyph-on-dark.png" alt="Glyph Pool pickaxe mark" width="112" height="112">
  </picture>
</p>

<h1 align="center">Glyph Pool</h1>

<p align="center">
  Community mining pool for Qubic L1.<br>
  <a href="https://pool.glyphq.org">pool.glyphq.org</a> ·
  <a href="https://api.pool.glyphq.org">api.pool.glyphq.org</a> ·
  <a href="https://api.glyphq.org">Glyph API</a>
</p>

## Mission

Glyph Pool is a community-run mining pool for Qubic L1 that pays for verifiable
work: miners connect over an open, versioned binary protocol, the pool accepts
only shares it can re-score locally, and every credit is reconciled against the
mining provider's authoritative verdict before it reaches a ledger. We publish
the protocol, the scoring engine, the ledgers, and the operational configuration
so that miners can independently audit what they earn and how the pool is run.

## Repositories

| Repository | Purpose |
| --- | --- |
| [`protocol`](https://github.com/glyph-pool/protocol) | Canonical wire specification, JSON Schema, and conformance fixtures for the miner ↔ pool protocol. Spec-only; no package. |
| [`scorer`](https://github.com/glyph-pool/scorer) | Native C++20 scoring engine (library, CLI, HTTP service, stdio sidecar) used by the pool and the TUI miner. |
| [`pool`](https://github.com/glyph-pool/pool) | Pool service: sessions, jobs, share intake, re-scoring, provider lifecycle integration, ledger and payouts, auth. |
| [`miner`](https://github.com/glyph-pool/miner) | Miner implementations, including the terminal UI miner with a bundled scorer sidecar. |
| [`web`](https://github.com/glyph-pool/web) | SvelteKit dashboard, documentation, and public statistics for `pool.glyphq.org`. |
| [`infra`](https://github.com/glyph-pool/infra) | Docker Compose topology, Caddy configuration, Cloudflare Tunnel setup, backup and observability configuration. |
| [`.github`](https://github.com/glyph-pool/.github) | Organization profile, architecture, governance, security, funding, and reusable CI workflows. |

## Status

**Scaffold.** The organization is being set up: specifications, schemas, build
manifests, Docker images, and CI are landing before any service is deployed.
There is no production pool yet, no published payouts, and no claimed hashrate.
This profile will be updated when the pool opens.

## Community and security

- Contributing: [CONTRIBUTING.md](https://github.com/glyph-pool/.github/blob/main/CONTRIBUTING.md)
- Security disclosure: [SECURITY.md](https://github.com/glyph-pool/.github/blob/main/SECURITY.md)
- Support: [SUPPORT.md](https://github.com/glyph-pool/.github/blob/main/SUPPORT.md)
- Code of conduct: [CODE_OF_CONDUCT.md](https://github.com/glyph-pool/.github/blob/main/CODE_OF_CONDUCT.md)
- Governance and fee policy: [GOVERNANCE.md](https://github.com/glyph-pool/.github/blob/main/GOVERNANCE.md)
- Funding and transparency: [FUNDING.md](https://github.com/glyph-pool/.github/blob/main/FUNDING.md)
