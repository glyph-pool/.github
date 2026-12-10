# Conventions

Cross-repository conventions for Glyph Pool. When a repository needs a local
choice, prefer the existing pattern in that repository and document it in its
README.

## Commit format

```
action(scope): natural language
```

- Actions: `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`,
  `revert`, `style`, `test`.
- Scope: lowercase area, matching the repository or subsystem: `pool`, `web`,
  `protocol`, `scorer`, `miner`, `infra`, `ci`, `docs`.
- Subject: lowercase, imperative, no trailing period.
- **No body and no footer.** No trailers, no `BREAKING CHANGE`, no
  `Signed-off-by`.
- Same rule for squash-merge titles. Enforced by commitlint and lefthook in
  Bun repositories; native repositories run the same check in CI.

Examples:

```
feat(pool): expose epoch phase over the miner session
fix(scorer): reject ANN with truncated parent field
docs(protocol): clarify share idempotency key lifetime
ci(infra): publish images to ghcr on tags
```

## Environment variables

- `SCREAMING_SNAKE_CASE`. No service-name prefixes for shared infrastructure:
  `DATABASE_URL`, `REDIS_URL`, `PROVIDER_BASE_URL`, `GLYPH_API_URL`.
- One spelling everywhere: examples, Compose, READMEs, and tests.
- Public browser-visible variables in `web` use the Next.js `NEXT_PUBLIC_` prefix
  and are never secrets.
- Provider configuration is only `PROVIDER_BASE_URL` (placeholder:
  `https://provider.example`). There are no per-capability provider URLs and no
  provider-specific variable names.
- Secrets are supplied by the environment or mounted files, never committed,
  never baked into images, never exposed to `web`, `scorer`, or `miner`.
- Booleans are `true`/`false`; durations carry units in the name
  (`..._TIMEOUT_MS`, `..._INTERVAL_S`); counts are explicit (`..._MAX_RETRIES`).

Canonical example:

```dotenv
PROVIDER_BASE_URL=https://provider.example
GLYPH_API_URL=https://api.glyphq.org
DATABASE_URL=postgres://glyph:glyph@postgres:5432/glyph
REDIS_URL=redis://redis:6379
PORT=4000
```

## Ports

| Service | Port | Notes |
| --- | --- | --- |
| pool | 4000 | HTTP API and WSS session endpoint. Not publicly exposed; behind Caddy. |
| web | 3000 | Next.js standalone container locally; Cloudflare Worker in production. |
| scorer | 4100 | HTTP scoring service on the private Compose network. |
| PostgreSQL | 5432 | Private network only. |
| Redis | 6379 | Private network only. |
| Caddy | 80, 443 | Reached only by the Cloudflare Tunnel. |

Public hosts: `pool.glyphq.org` (web), `api.pool.glyphq.org` (pool),
`api.glyphq.org` (read-only Glyph API). Do not add public ports on the host.

## Repository map

| Repository | Language/tooling | Primary artifacts |
| --- | --- | --- |
| `protocol` | Markdown, JSON Schema, JSON fixtures | Spec, schemas, conformance vectors |
| `scorer` | C++20, CMake | Shared library, CLI, HTTP service; no sidecar |
| `pool` | Bun 1.4, TypeScript, better-auth | API, WSS, ledger, payouts |
| `miner` | Bun/TypeScript, native FFI library | Reference miner, TUI |
| `web` | Next.js 16, React 19, Tailwind 4 | Dashboard, stats, docs |
| `infra` | Docker Compose, Caddy, Cloudflare | Topology and operations config |
| `.github` | Markdown, YAML | Profile, policy, reusable CI |

## Org `.github` repository layout

This repository is itself named `.github`, so GitHub's org-wide community
health files live at its root: `profile/README.md`, `CONTRIBUTING.md`,
`SECURITY.md`, `SUPPORT.md`, `CODE_OF_CONDUCT.md`, `FUNDING.yml`,
`ISSUE_TEMPLATE/`, and `PULL_REQUEST_TEMPLATE.md`. Reusable workflows live under
`.github/workflows/`, alongside the thin `ci.yml` that lints them with the
reusable workflow linter. There is no product code in this repository.

Reusable workflow entry points:

| Workflow | Caller path | Inputs |
| --- | --- | --- |
| Bun CI | `glyph-pool/.github/.github/workflows/ci-bun.yml@main` | `working-directory` (required), `run-lint`, `run-typecheck`, `run-build`, `run-test` |
| Native CI | `glyph-pool/.github/.github/workflows/ci-native.yml@main` | `working-directory` (required), `build-type`, `run-tests` |
| Docker publish | `glyph-pool/.github/.github/workflows/docker-publish.yml@main` | `image` (required), `context`, `dockerfile` (repository-relative), `platforms` |
| npm publish | `glyph-pool/.github/.github/workflows/npm-publish.yml@main` | `working-directory` (required), `run-build`, `access` |
| Workflow lint | `glyph-pool/.github/.github/workflows/workflow-lint.yml@main` | none |
| Scorecard | `glyph-pool/.github/.github/workflows/scorecard.yml@main` | `repository` (optional, defaults to the caller) |

Callers pin `@main` while the organization is pre-release and move to a tag or SHA once releases
exist. Callers grant only `contents: read` unless they
publish packages. npm publishing uses the organization-level `NPM_TOKEN`
secret, `id-token: write` for provenance, and runs from `main` only after the
package version is bumped in a reviewed PR; the reusable workflow rejects any
other ref and any package that still sets `private: true`. Never echo the token
or pass it as a build arg.

Repository CI calls Workflow lint so reusable workflow changes keep
`actionlint` green across the organization:

```sh
docker run --rm --user "$(id -u):$(id -g)" \
  -v "$PWD:/repo" --workdir /repo rhysd/actionlint:1.7.12 -color
```

## Protocol artifacts

- No `package.json` in `protocol` and no protocol dependency in any
  repository's manifest.
- ANN travels as bytes on the wire, never as hex.
- Task artifacts are content-addressed (hash in the reference) and fetched out
  of band over HTTPS/R2; never inline artifacts in job messages.
- Every message has a stable numeric type; every error has a stable numeric
  code.
- Spec changes land with JSON Schema and conformance fixtures in the same PR.

## Files and generated output

- Commit `bun.lock`; ignore `node_modules`, build directories, coverage, and
  local `.env` files.
- Dockerfiles are multi-stage, non-root where the runtime allows, with
  healthchecks and no secrets.
- Compose files reference siblings as `${POOL_CONTEXT:-../pool}`,
  `${WEB_CONTEXT:-../web}`, `${SCORER_CONTEXT:-../scorer}`,
  `${MINER_CONTEXT:-../miner}`, and `${INFRA_CONTEXT:-../infra}`.
