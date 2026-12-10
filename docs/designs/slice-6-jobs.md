# Slice 6: provider job manager

Status: implementation contract for the missing runtime path. Depends on the
provider client, the GPP gateway, the rig service, and the C ABI scorer.

## Inputs

The provider is the only Qubic path. Verified current shapes (epoch 243):

- `/v1/ant/context` -> `epoch`, `phase`, `anchorTick`/`tick`, `threshold`,
  `advanceThreshold`, `freshnessWindowTicks`, `freeAnnSlots`, nonce rules.
- `/v1/pool/assignments` -> live identities the tenant may mine for, with
  `shouldMineFor`, `live`, `qualified`, `publicKey`.
- `/v1/ant/anchor` -> current anchor digest/tick.
- `/v1/ant/task-data?anchorTick=...` -> `targets` (`8760 + shiftLimit` trits),
  `shiftLimit`, `baseHour`, `valid`.
- `/v1/ant/roots/{identity}/ann` -> 34,816-byte root ANN, root record score/shift.
- `/v1/ant/solutions` -> submit `{epoch,identity,parentTick,parentIndex,
  anchorTick,claimedScore,nonce}`; the provider re-scores and returns a verdict.

Root parent is `parentTick=0`, `parentIndex=4294967295`. Nonce rules are
authoritative per context; current `K` is 0..255.

## Loop

1. Poll context/assignments and anchor; keep the last valid snapshot.
2. Choose one eligible assignment per connected rig. Never hand the same
   provider identity to two rigs at once. If assignments < rigs, queue.
3. Fetch task data at the anchor tick and the identity root ANN.
4. Build a job: task descriptor/hash, artifact URL, root ANN, parent coords,
   epoch, threshold, shiftLimit, nonce rules, job ID, expiry.
5. Push the job over GPP; receive a share.
6. Re-score the share locally (FFI). Reject non-canonical nonces, stale epochs,
   wrong task/ANN hashes, and scores above threshold. Do not credit yet.
7. Submit the accepted solution to the provider exactly once, with idempotency.
8. Credit the rig owner only after the provider verdict is accepted; store the
   provider verdict and ledger entry atomically.
9. On epoch/phase/anchor change, expire jobs, close or re-job sessions, and
   never reuse a stale epoch (provider 409).
10. On provider 5xx/429, back off and keep sessions alive without inventing
    jobs; expose an explicit degraded state.

## Safety

- The provider charges a refundable deposit per submitted solution; local
  re-score must equal the provider's score before submit.
- Duplicate shares by `(jobId, nonce)` and provider idempotency; one submission
  per accepted nonce.
- Task/ANN artifacts are content-addressed and verified by hash/length.
- No node, no sidecar, no fake score or credit.
- Pause new jobs when readiness/provider/scorer is unhealthy.
