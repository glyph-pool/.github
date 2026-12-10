# Support

## Where to ask

| Need | Where |
| --- | --- |
| Bug in a specific repository | Open a bug report using that repository's issue templates |
| Feature or protocol proposal | Open a feature or protocol-change issue in the owning repository |
| Setup, configuration, or usage question | Open a discussion in the owning repository, or an issue if discussions are disabled |
| Documentation gap | Open a docs issue in the repository that owns the page |
| Security vulnerability | **Private report only:** https://github.com/glyph-pool/.github/security/advisories/new (see [SECURITY.md](SECURITY.md)) |
| Conduct concern | Private report per [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) |

Use the issue chooser on the organization page. The repository map and
boundaries are in [ARCHITECTURE.md](ARCHITECTURE.md) and
[CONTRIBUTING.md](CONTRIBUTING.md); choosing the right repository gets a faster
answer.

## Before opening an issue

1. Read the README and `docs/` of the affected repository.
2. Search existing issues and discussions.
3. Reproduce on the latest `main` if you can.
4. Collect: component, commit/version, operating system and architecture, Bun
   or compiler version, exact command, expected vs. actual behavior, and
   relevant logs with secrets redacted.

Never paste private keys, seed phrases, auth tokens, provider credentials,
cookies, or database URLs into an issue. Redact and describe instead.

## What support is not

- No wallet recovery, key management, or custody support: the pool never holds
  miner keys.
- No individual investment, profitability, or tax advice.
- No provider account support: the pool cannot change provider-side identity,
  verdict, or balance state on your behalf beyond the documented API.
- No guarantees of response time. This is a volunteer community project;
  security reports follow the targets in [SECURITY.md](SECURITY.md).

## Status

The project is pre-release. Repositories implement their documented slices, but there is no
production pool, no deployed service to debug and no payout history. Questions about operating the
pool should wait for the first release notes.
