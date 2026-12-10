# Miner v2: Rust + OpenTUI

Status: implementation design approved by the operator's refactor request on 2026-12-10.
Scope: replace the Bun/TypeScript miner with a Rust binary, no JavaScript runtime.

## Why

The compiled Bun miner cannot resolve `scorer/worker.ts` inside a single-file
executable on Windows (`b:\~bun\scorer\worker.ts`). The worker boundary was only
there to move CPU scoring off the UI thread. Rust threads provide that isolation
without a worker entrypoint, a virtual filesystem, or a runtime bundle.

OpenTUI has a native Rust crate and the same native renderer as the TypeScript
package. It supports static linking on Linux and Windows, so the TUI does not
add a runtime file to the miner. This is a direct port, not a wrapper around the
TypeScript miner.

## Runtime shape

```text
glyph-miner (Rust)
  config + credentials + update
  GPP/1 client (tokio WebSocket)
  mining supervisor (threads + channels)
  scorer FFI (libloading, one process)
  OpenTUI app (UI thread)
```

Only the UI thread touches widgets. The GPP/1 client and scoring loop run in a
dedicated Tokio runtime. They publish immutable snapshots over a bounded channel;
the UI drains the latest snapshot on a timer. Scoring runs on a dedicated
thread and owns the scorer library handle.

## Crates

| Crate | Owns | Depends on |
| --- | --- | --- |
| `gpp-core` | MessagePack, envelopes, typed payloads, IDs, errors, artifact decode, fixtures | serde, rmpv, ulid, uuid |
| `gpp-client` | WebSocket session, handshake, resume, ping, share outbox | gpp-core, tokio-tungstenite |
| `glyph-scorer` | C ABI loader, device/backend selection, rating, nonce derivation | libloading, gpp-core |
| `mining` | Job lifecycle, scorer thread, artifact fetch, share submission, snapshots | gpp-client, glyph-scorer |
| `config` | CLI/env/TOML precedence, credential file, paths, update config | serde, toml, directories |
| `update` | Release manifest, channel selection, checksum, install/rollback | reqwest, sha2, semver |
| `ui` | OpenTUI shell, theme, icons, cards, sparklines, gauges, ANN canvas, pages | opentui, mining |
| `glyph-miner` | Binary entrypoint, command routing, runtime/UI wiring | all |

## Parity gates

The Rust binary is not released until it passes:

1. Every GPP/1 fixture decodes and canonically re-encodes byte-for-byte.
2. A real session against `wss://api.pool.glyphq.org/gpp/v1` reaches `ready`,
   receives epoch/job/difficulty, and submits a scored share.
3. The scorer library resolves from beside the binary on Linux and Windows;
   an unavailable library is a typed state, not a crash.
4. Config precedence, credential permissions, and update rollback match the
   documented TypeScript behavior.
5. The TUI renders all routes with icons, live metrics, sparklines, progress,
   and an ANN view, at 80x24 and 160x50.
6. Linux and Windows release artifacts build, install, report `--version`, and
   launch. No ARM or macOS artifacts.

## UI

Pages: Dashboard, Mining, Workers, Payouts, Settings. A sidebar with icon and
label navigation; header with breadcrumb, connection, epoch, and clock; footer
with key hints and errors.

Live widgets:

- stat cards with icon masks and sparkline history;
- `Gauge`/`Bar` progress for epoch, deadline, share queue, and score;
- ANN canvas using a block-character projection plus compact metadata;
- share verdict table with status colors;
- update banner and modal help.

Icons use Unicode geometric glyphs that render in default terminal fonts. No
Nerd Font requirement. Color comes from one theme; no colorful gradients.

## Platform and packaging

- Linux x86_64: `opentui` static native archive, glibc baseline.
- Windows x86_64: `opentui` static MSVC archive, `+crt-static`.
- `scorer` library is still downloaded beside the binary:
  `libglyph_scorer.so` / `libglyph_scorer.dll`.
- Installers remain `install.sh` and `install.ps1`; assets are `glyph-miner-*`.
- OpenTUI native archives are fetched by `scripts/fetch-opentui.sh` in CI and
  are not committed.

## Migration

The TypeScript source stays until Rust passes the parity gates, then it is
deleted in one cutover commit. Release tags stay on v0.1.x until the Rust
binary is accepted; the first Rust release is v0.2.0.

## Non-goals

- Replacing the pool, scorer, or protocol repositories in this slice.
- GPU scoring. The FFI already supports the backend bit; the UI reports it.
- macOS or ARM builds.
