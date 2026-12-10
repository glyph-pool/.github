# Slice 3: versioned miner distribution

Status: implementation plan. EGM tier: feature under the architecture; no
changes to the mining protocol or scoring.

## Goals

- Versioned miner builds (`0.1.0`) with stable/beta/nightly channels.
- One-command install, checksum verification, no root requirement by default.
- In-binary update check and `glyph-miner update`, with explicit consent.
- Reproducible release workflow for Linux x64/arm64 and macOS arm64.
- TUI settings surface version, channel, update state; no fake progress.

## Channels

| Channel | Source | Rule |
| --- | --- | --- |
| `stable` | latest non-prerelease release | default |
| `beta` | latest prerelease | opt-in |
| `nightly` | latest nightly tag/release | opt-in |

Channel is config (`channel = "stable"`) and `--channel` for install/update.
The release manifest is the source of truth:

```json
{
  "version": "0.1.0",
  "channel": "stable",
  "publishedAt": "...",
  "assets": {
    "linux-x64": { "url": "...", "sha256": "..." },
    "linux-arm64": { "url": "...", "sha256": "..." },
    "darwin-arm64": { "url": "...", "sha256": "..." }
  }
}
```

Hosted manifest URL is configuration (`GLYPH_MINER_MANIFEST_URL`); GitHub
Releases are the initial transport, R2/releases.glyphq.org can replace it
without changing the client contract.

## Installer

`install.sh`:

- Detect OS/arch; reject unsupported platforms.
- `--channel`, `--version`, `--prefix`, `--dry-run`, `--help`.
- Download archive + checksum, verify SHA-256, atomically install
  `${PREFIX:-$HOME/.local/bin}/glyph-miner`, mode `0755`.
- Never `sudo` implicitly; print the PATH instruction if needed.
- Idempotent re-run; preserve config and credentials.
- `sh -n` and a dry-run smoke test; no network in tests.

## Self-update

- `glyph-miner update [--channel ...] [--check]`; download to a temp file,
  verify version/sha256, replace atomically, preserve mode, then print the new
  version. Refuse downgrade unless `--allow-downgrade`.
- Startup update check is off by default; config `auto_update = "notify" |
  "off"` (no silent install). TUI shows an explicit update banner and a settings
  action.
- Signature/checksum failure aborts without touching the installed binary.
- Tests: manifest parsing, channel selection, semver order, checksum mismatch,
  atomic replace in a temp dir, no network in unit tests.

## Release workflow

`.github/workflows/release.yml` on `v*` tags:

- Build `bun-linux-x64`, `bun-linux-arm64`, `bun-darwin-arm64` (native runners).
- Generate `SHA256SUMS` and `manifest.json`; upload release assets.
- Prerelease tags get the beta channel; nightly tags get nightly.
- Release from `main` tags only; no deploy from topic branches.

## TUI

Settings page shows: version, channel, install path, update state, check action.
Login/dashboard unaffected. No fake download percentages; indeterminate progress
only while a real transfer is running.

## Acceptance

- `bun run typecheck/lint/test`, `bash -n install.sh`, dry-run install, build.
- Update tests cover checksum/channel/atomicity.
- Release workflow YAML validates.
- Docs explain channel switching and rollback (reinstall pinned version).
