# Contributing

Thanks for helping build Glyph Pool. This repository holds organization-wide
policy and reusable workflows; product code lives in the sibling repositories.
Read [ARCHITECTURE.md](ARCHITECTURE.md) and the repository you are changing
before opening a PR.

## Repository boundaries

| Repository | Owns | Does not own |
| --- | --- | --- |
| `protocol` | Wire spec, schemas, conformance fixtures | Any implementation, npm package, or shared runtime dependency |
| `scorer` | C++20 scoring engine, CLI, HTTP/stdio interfaces | Pool sessions, payouts, provider calls |
| `pool` | Sessions, share intake, re-scoring orchestration, provider lifecycle, ledger, auth | Miner client code, protocol spec, web UI |
| `miner` | Miner clients and TUI | Scoring logic beyond linking/spawning the scorer |
| `web` | Dashboard, docs, public stats, auth forms | Pool business logic or direct database access |
| `infra` | Compose, Caddy, tunnel, backups, observability | Application code |
| `.github` | Profile, policy, reusable CI | Product implementation |

Cross-repository changes (for example a protocol field consumed by `pool` and
`miner`) are coordinated: merge the `protocol` change first, then implementations.
Do not copy protocol constants into implementations; generate or load them from
the canonical spec/fixtures.

## Commit format

All commits and squash-merge titles use:

```
action(scope): natural language
```

- `action` is one of: `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`,
  `refactor`, `revert`, `style`, `test`.
- `scope` is lowercase and names the affected area, e.g. `pool`, `web`,
  `protocol`, `scorer`, `miner`, `infra`, `ci`, `docs`.
- The subject is lowercase natural language, imperative, and has no trailing
  period: `fix(pool): reject shares with unknown job reference`.
- **No body. No footer.** No `Signed-off-by`, no `BREAKING CHANGE:`, no
  co-author trailers. Describe context in the PR, not the commit message.

Enforced with commitlint (`@commitlint/config-conventional` plus a custom rule
that forbids bodies/footers) and lefthook `commit-msg` hooks in every Bun
repository. Native repositories use the same rule in CI. Configure, don't
bypass: `git commit --no-verify` is reserved for genuine emergencies and must be
explained in the PR.

## Branches and pull requests

- `dev` is the default integration branch. Branch from `dev`:
  `<action>/<scope>-<short-slug>`, e.g. `fix/pool-idempotency`.
- `main` is the production branch. Deployments run only from `main`, and only
  after the change is verified locally and on `dev`. Do not deploy from a topic
  branch.
- Keep PRs focused. One logical change per PR; split refactors from behavior
  changes.
- `main` is protected: no direct pushes, no force-pushes, no deletion. PRs need
  a green required CI run and at least one maintainer approval. Economic or
  protocol changes need the approvals described in [GOVERNANCE.md](GOVERNANCE.md).
- Use the PR template. Link the issue, state the behavior change, and list the
  checks you ran.
- Squash merge using a compliant PR title. Delete the branch after merge.
- Do not commit generated build output, `node_modules`, local env files, keys,
  tokens, or database dumps.

## Local development

Bun 1.4.x and Docker are the supported toolchain. Do not use npm and do not
install Node.

```sh
# Bun repositories
bun install
bunx biome check .
bun test
bun run build        # web

# Native scoring engine
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build

# Local stack (PostgreSQL, Redis, services)
docker compose -f ../infra/compose.yaml up --build
```

Compose files live in `infra` and reference sibling build contexts through
`${POOL_CONTEXT:-../pool}`, `${WEB_CONTEXT:-../web}`, and
`${SCORER_CONTEXT:-../scorer}`. Copy `.env.example`; never commit `.env` or real
credentials. `PROVIDER_BASE_URL` must point at the provider you are authorized
to use; the default `https://provider.example` is a placeholder and will not
work.

## Protocol changes

The wire protocol is a public contract and has no npm package.

1. Open a `protocol-change` issue describing motivation, exact message/field
   changes, compatibility impact, and migration plan.
2. Change `protocol` first: spec text, JSON Schema, and conformance fixtures in
   the same PR.
3. Version the change as the spec requires. Additive changes must be
   capability-negotiated; breaking changes need a new version and a migration
   window where the pool accepts both.
4. Update implementations (`pool`, `miner`) in separate PRs after the spec
   merges. The pool must not require an unadvertised capability.
5. Announce breaking changes before enforcement, per
   [GOVERNANCE.md](GOVERNANCE.md).

Never inline task artifacts in jobs; reference them by content hash and
out-of-band URL. ANN travels as bytes on the wire, never hex.

## Security and conduct

- Report vulnerabilities privately per [SECURITY.md](SECURITY.md). Never open a
  public issue with exploit details, credentials, or miner keys.
- All participation is covered by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
- Questions go to [SUPPORT.md](SUPPORT.md), not to individual maintainers.
