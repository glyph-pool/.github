# Governance

Glyph Pool is community-run infrastructure. This document defines how economic
and protocol decisions are made, how miners can verify them, and who can move
funds. It describes process, not implementation.

## Scope

Governance covers:

- the pool fee schedule and payout scheme;
- the published epoch ledger and balance reconciliation;
- treasury custody and spending;
- protocol changes that affect miners or the pool;
- incident response and public disclosure.

It does not cover the mining provider's internal operations. The provider's
verdicts and balances are authoritative inputs that the pool reconciles
against; disputes with the provider are handled as incidents.

## Decision process

1. **Proposal.** A written proposal opens as a `protocol-change` or `feature`
   issue (or a PR for editorial changes) stating the motivation, the exact
   behavior change, affected repositories, migration impact, and rollback plan.
2. **Review window.** Material changes stay open for public comment for at
   least 7 days before a decision. Protocol and fee changes stay open for at
   least 14 days.
3. **Decision.** Maintainers decide by rough consensus in the issue. A
   maintainer with a conflict of interest recuses. If consensus fails, the
   decision is recorded with the dissenting positions.
4. **Record.** The outcome, date, and rationale are recorded in the issue and,
   for fee or protocol changes, in the changelog of the affected repository.
5. **Effective date.** Changes never take effect retroactively. A fee or payout
   change applies from a stated epoch boundary; a protocol change applies from
   a stated protocol version and is announced before the pool enforces it.

Emergency changes (active exploitation, fund risk) may skip the review window,
but must be documented within 72 hours and reviewed afterwards.

## Payout scheme

**PPLNS is the default scheme.** Rewards are distributed over a trailing window
of accepted shares, weighted by score, so miners are paid for work that
contributes to found blocks rather than for share volume alone. The exact
window length and scoring parameters are published configuration, not hidden
constants.

Any proposal to change the payout scheme must include a simulation or analysis
of its effect on small miners, variance, and pool sustainability, and follows
the decision process above. Scheme changes never apply to shares already
accrued.

## Fees

- A pool fee funds infrastructure, audits, bounties, and miner incentives (see
  [FUNDING.md](FUNDING.md)). The current rate and its effective epoch are
  published at `https://pool.glyphq.org/funding` and in the dashboard.
- Fee changes follow the full decision process, take effect only at an epoch
  boundary announced in advance, and are never applied retroactively.
- Fees are accounted separately from miner balances in the ledger so that a fee
  change cannot rewrite accrued credit.

## Epoch ledger publishing

For every epoch the pool publishes a ledger containing, at minimum:

- epoch identifier and time range;
- accepted shares and their scores (or a verifiable digest plus the
  per-miner totals);
- provider verdict references used for credit;
- pool fee applied;
- per-miner credited amounts and the payout transaction references.

Ledgers are published as content-addressed files (hash in the filename or an
accompanying manifest) with a detached signature from the pool's publishing
key. A ledger is immutable once published; corrections are published as a new
signed addendum that references the original. Miners can reconcile the delta
between consecutive ledger manifests against their own share history.

The pool's internal ledger is not authoritative over provider balances:
payouts are released only after reconciliation, and any discrepancy is
published as an incident.

## Treasury and custody

- Treasury funds are held in a multisig account. No single key can move funds;
  signing keys are held by separate individuals on separate devices, and the
  threshold and key holders are published.
- The payout signer is isolated from the treasury multisig: it holds only the
  operating balance needed for scheduled payouts, has a per-epoch and per-day
  cap enforced outside the web/pool request path, and is rotatable without
  touching treasury keys.
- Spending above the published cap requires treasury multisig approval. Every
  treasury transaction is published with its purpose and a link to the
  corresponding decision.
- Signer and treasury keys never live in repository secrets, container images,
  or CI. Compromise procedures are in [SECURITY.md](SECURITY.md).

## Incident response and disclosure

1. **Contain.** Revoke affected credentials, pause submissions or payouts if
   funds or verdicts are at risk, and preserve logs.
2. **Assess.** Determine affected epochs, miners, balances, and whether
   provider state diverged.
3. **Notify.** Publish an incident notice within 72 hours of confirmation,
   including scope, current status, and miner impact. Security reports follow
   the private process in [SECURITY.md](SECURITY.md) until disclosure is
   coordinated.
4. **Remediate.** Fix the root cause, reconcile ledgers, and publish a
   correction addendum if any balance was wrong.
5. **Review.** Publish a post-incident review with timeline, root cause, and
   preventive actions. No blame narratives; facts and follow-ups.

## Protocol changes

The wire protocol in `protocol` is a public contract.

- **Additive, capability-negotiated changes** (new optional message or field)
  require a spec PR, fixtures, and a version bump where the spec defines one.
- **Breaking changes** require a new protocol version, a documented migration
  window during which the pool accepts both versions, and an announcement
  before the old version is rejected.
- The pool must never require a client capability that the negotiated version
  does not advertise.
- Conformance fixtures are updated in the same PR as the spec; a protocol
  change without fixtures is incomplete.
- Miners and pool implementations merge only after the spec change is merged.

## Maintainers

Maintainer membership, review expectations, and removal are described in
[CONTRIBUTING.md](CONTRIBUTING.md). Economic decisions require at least two
maintainer approvals; protocol changes require at least two approvals including
one `protocol` maintainer.
