# Slice 4: provider-backed mining path

Status: implementation plan. EGM tier: core feature under the architecture.

## Verified provider state (2026-12-09, epoch 243)

Read-only probe with the partner credential:

- Tenant `glyphpool`, float 3,000,000; 180 assigned identities, all `live` and
  `shouldMineFor`, 1 already qualified.
- Context: mode `live`, phase `mining`, threshold 4350, advance 3504,
  freshness 15,000 ticks, latest anchor tick 93,225,924.
- Task data at that anchor: `targets` string length 8,766 (8,760 first frame +
  shiftLimit 6), `dataHash` `38d8…ef86`, valid.
- Root ANN: 34,816 bytes, `annHex` 69,632 chars.
- Nonce rules: algo 1, mode 2, L 1–10, K 0–255. The provider's K bound is
  authoritative; the old 1000/8928 assumptions must not leak into live jobs.

No solution was submitted and no identity was claimed during the probe.

## Provider client

`src/provider`:

- Bearer client with timeout, retry/backoff, `Retry-After`, ETag/304, SSE
  `Last-Event-ID`, typed errors and schema validation.
- Read: status, tenant, computors/mine, assignments, context, anchor,
  task-data, roots/parents ANN, tree, prediction, balances, id batches,
  metrics/rigs.
- Write: solution submit/lookup only. Claim/release are explicit operator
  actions, never automatic during a poll.
- Tests use recorded fixtures and a local mock server; one live read-only smoke
  test is allowed with the partner token, no submits.

## Task/job manager

For each eligible assignment (`shouldMineFor && live`):

1. Take the freshest anchor and verify epoch/context.
2. Fetch task data at that anchor; cache by `(epoch, anchorTick, dataHash)`.
3. Fetch root ANN for the identity (later: parent nodes/tree for depth).
4. Build a root job: `parentTick=0`, `parentIndex=4294967295`, parent ANN,
   threshold/freshness, conservative pool difficulty, task descriptor.
5. Publish the task artifact at a content-addressed pool URL (or R2) and give
   the miner `artifactUrl` + hashes; never inline the mutable task artifact.
6. On share: validate job/nonce, re-score via the C++ FFI library, submit to
   `/v1/ant/solutions` with the exact epoch/identity/parent/anchor, then record
   the provider verdict.

Job IDs are durable; `(jobId, nonce)` and provider dedup IDs are unique. A stale
epoch (409) cancels jobs, re-reads context, and re-issues; never retries the
same epoch.

## Scorer integration (no sidecar)

- C++ shared library with a stable C ABI, loaded by Bun `ffi` in both the TUI
  miner and the Bun pool.
- Miner runs scoring in a Bun worker so the TUI stays responsive.
- Pool re-scores every submitted share with the same library/version pinned per
  epoch; a checksum/version mismatch is an operational failure.
- Inputs use provider `targets` length and `shiftLimit`, not fixed 8,928.
- The library is shipped with the miner binary and on the VPS; no subprocess,
  no stdio sidecar.

## GPP/1 gateway

- WSS `/gpp/v1`, MessagePack envelopes; hello/welcome/epoch/job/share/verdict/
  credit.
- Auth bearer from better-auth; no cookie on the wire.
- Parent ANN as raw bytes; task artifact by URL/hash.
- Share deadline and freshness from provider context; cancel on epoch/anchor
  rotation.
- Reconnect/resume with acknowledged verdicts; idempotent share IDs.

## Miner mining loop

- Login/session; fetch job; fetch task artifact; verify hash/length.
- Run FFI scorer in a worker; submit candidates; display live attempts/scores
  only from real events.
- Local pre-check is advisory; the pool's re-score/provider verdict decide.
- Stop on phase change, deadline, stale epoch, or logout; no fabricated
  workers/hashrate/earnings.

## Persistence

Postgres tables for provider snapshots, jobs, shares, verdicts, task artifacts,
and provider dedup mapping. Store the provider event cursor, id-batch cursor,
and epoch/job lifecycle. Never persist a partner token in the database.

## Failure rules

- Provider context/SSE down: stop new jobs, keep existing valid jobs until
  freshness expires.
- Scorer FFI unavailable/version mismatch: fail closed; no shares submitted.
- 409 stale epoch: cancel, resync, re-issue; do not resubmit.
- Unknown submit outcome: lookup by dedup ID; never create a new ID.
- Balance below deposit requirement: do not issue jobs for that identity.

## Acceptance

- Read-only provider smoke passes with the real tenant.
- A root job reaches a real miner, is scored locally, re-scored in the pool,
  submitted to the provider, and a verdict is recorded (test identity/epoch).
- No direct node access, no sidecar, no fake score/credit.
- Tests cover stale epoch, duplicate submit, scorer mismatch, and reconnect.
