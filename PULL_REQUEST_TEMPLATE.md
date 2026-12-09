# Pull request

## What changed

<!-- One paragraph. State the behavior change, not the file list. -->

## Why

<!-- Link the issue: Closes #123. For protocol changes, link the spec PR. -->

## Scope

- [ ] `protocol`
- [ ] `scorer`
- [ ] `pool`
- [ ] `miner`
- [ ] `web`
- [ ] `infra`
- [ ] `.github`

## Checks

- [ ] `bun install --frozen-lockfile` and `bunx biome check .` (Bun repos)
- [ ] `bun test` (Bun repos)
- [ ] `bun run build` (`web`)
- [ ] `cmake --build build && ctest --test-dir build` (`scorer`)
- [ ] `docker compose -f infra/compose.yaml config` (topology changes)
- [ ] No secrets, keys, tokens, or real `.env` files committed
- [ ] No `node_modules`, build output, or generated fixtures committed

## Compatibility

<!-- Breaking changes, migrations, env/port changes, or "none". -->

## Commit format

Squash-merge subject must match `action(scope): natural language` with no body
and no footer. See [CONTRIBUTING.md](CONTRIBUTING.md).
