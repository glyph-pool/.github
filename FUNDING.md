# Funding

Glyph Pool is funded to keep a community mining pool independent, auditable,
and sustainable. This document states what funding is for, how it is allocated,
and how spending is disclosed.

## Principles

1. **Miners first.** Pool economics exist to pay miners for verified work. The
   fee schedule is published, changes only at announced epoch boundaries, and
   is never applied retroactively.
2. **No token, no promises of yield.** The pool does not issue a token and does
   not sell investment products. Funding is operating income and grants, not a
   security offering.
3. **Separation of duties.** Funds move only through the treasury multisig or
   the isolated payout signer (see [GOVERNANCE.md](GOVERNANCE.md)). No single
   person can withdraw.
4. **Traceable.** Every inflow and outflow is published with its purpose and
   the decision that authorized it. Amounts are reported as observed, never
   estimated or rounded up.
5. **Refusable.** Funding that would require hidden control over fee policy,
   ledger contents, or protocol direction is declined.

## Allocation buckets

Funds are allocated across four buckets. The split is reviewed each quarter;
current percentages and balances are published on the funding page.

| Bucket | Purpose |
| --- | --- |
| **Infrastructure** | Provider access, servers, PostgreSQL/Redis hosting, R2 storage, bandwidth, domains, TLS, monitoring, backups, and the operational buffer for payouts. |
| **Audits** | Independent review of the scorer, protocol implementation, auth flows, payout path, and infrastructure configuration. Audit reports are published with the remediation status of each finding. |
| **Bounties** | Security and correctness bounties for the scorer, pool, protocol, miner, and web, plus documentation and tooling bounties. Payouts follow the severity rubric published with the bounty program. |
| **Miner incentives** | Programs that improve decentralization and reliability: early-miner incentives, small-miner fee relief, testnet participation, and reference-miner development. Any incentive program is announced with its budget, duration, and eligibility before it starts. |

## Transparency

- `https://pool.glyphq.org/funding` is the canonical page for the current fee
  rate, allocation split, treasury balance, and the list of inflows and
  outflows.
- Each outflow links to a decision record or incident/audit report.
- Audited financial summaries are published after each audit cycle.
- Operational security may delay publishing the destination of a sensitive
  infrastructure payment, but the amount, category, and authorization are
  always published. Delays are noted on the funding page.

## How to fund

Funding channels are listed only on `https://pool.glyphq.org/funding`. This
repository intentionally contains no wallet addresses, payment handles, or
bank details: they change, they are phishing targets, and stale copies are
dangerous. If a channel is not listed there, it is not official.

## Spending authority

- Recurring infrastructure within the published monthly budget: operations
  maintainers, logged and published.
- Audits, bounties, and incentive programs: approved through the governance
  decision process with at least two maintainer approvals.
- Anything above the published discretionary cap, or any new counterparty:
  treasury multisig approval.

## Sustainability

The pool aims to cover its operating costs from the pool fee and keep a reserve
equal to at least three months of infrastructure and audit costs. If the
reserve falls below that level, the funding page states it and the next
quarter's allocation prioritizes the reserve over incentives. If the pool
cannot meet its obligations, it publishes a wind-down plan that returns miner
balances before ceasing operations.
