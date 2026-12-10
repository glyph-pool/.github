# Security Policy

## Report a vulnerability

Use GitHub private vulnerability reporting:
**https://github.com/glyph-pool/.github/security/advisories/new**

Include affected repository, version or commit, reproduction steps, impact,
and any suggested fix. If the report involves funds, keys, or provider
credentials, state that in the first line so it is triaged as critical.

**Do not open a public issue, discussion, or PR for a vulnerability.** Do not
paste private keys, seed phrases, provider tokens, session cookies, database
credentials, or other secrets into any issue, PR, comment, or CI log — even in
a private report, redact sensitive values and describe how to reproduce them
instead. If a secret was exposed publicly, treat it as compromised and report it
immediately.

## What we cover

- `protocol`: envelope parsing, authentication, replay/idempotency, error-code
  handling, resource exhaustion.
- `scorer`: memory safety, parsing of untrusted ANN/task data, denial of
  service, score manipulation.
- `pool`: session and auth flaws, share acceptance bypass, replay, ledger and
  payout integrity, provider integration, SSRF/credential leakage.
- `miner`: key handling, rig-token storage, and the native FFI library trust boundary.
- `web`: XSS/CSRF, session handling, Turnstile bypass, cache poisoning of
  public stats.
- `infra`: exposed services, secret handling, backup access, tunnel and WAF
  configuration.

Out of scope: findings that require a compromised device or browser, social
engineering, missing headers with no demonstrated impact, and reports produced
only by automated scanners without a concrete exploit path.

## Response targets

| Stage | Target |
| --- | --- |
| Acknowledge report | 3 business days |
| Initial triage and severity | 7 days |
| Fix or mitigation for critical issues | 14 days |
| Coordinated public disclosure | within 90 days of triage, or by agreement |

We credit reporters in the advisory unless they ask to remain anonymous.

## Key and signer compromise

The payout signer, treasury multisig keys, and the ledger publishing key are
security-critical:

1. Immediately stop the affected signer and pause payouts and ledger
   publication. Do not attempt to "spend faster" or move funds through the
   compromised path.
2. Revoke and rotate the key. Rotate any credential that shared its host.
3. Move the remaining operating balance with the treasury multisig, not with
   the compromised signer.
4. Preserve logs and transaction history; publish an incident notice within
   72 hours per [GOVERNANCE.md](GOVERNANCE.md).
5. Reconcile every payout released after the earliest possible compromise and
   publish a signed addendum for affected epochs.

Treasury keys are held by separate individuals on separate devices; a
suspected compromise of one key holder is handled as a threshold event: the
remaining holders rotate the multisig configuration before further spending.

## Provider token compromise

Provider credentials can alter identities, submissions, and verdicts, so they
are treated as production secrets:

1. Revoke the token at the provider immediately, then rotate it in the secret
   store.
2. Confirm no unauthorized identity claims, releases, or solutions were
   submitted during the exposure window; use provider lookup endpoints and
   audit logs.
3. Invalidate pool sessions if the token was reachable from application code.
4. Reconcile balances and verdicts, pause credit if integrity is uncertain.
5. Publish an incident notice; never include the token or its fragments.

Only the pool service holds provider credentials. Web, scorer, and miner must
never receive them. Tokens are read from environment/mounted secrets, never
from repository files, images, or client bundles.

## Supported versions

The project is pre-release: no tagged release is supported yet. Until releases exist, report
against `main`. Once releases exist, this section lists supported branches and the security-fix
policy per component.
