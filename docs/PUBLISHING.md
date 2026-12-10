# Publishing

Status: pre-release. No package is published yet; `@glyphpool/miner` remains private until the first
release.

## npm scope

All public npm packages use the `@glyphpool` scope. The web app is **not** an
npm package: it is a Next.js application deployed as a Cloudflare Worker with OpenNext and
stays `private: true` under the internal name `@glyphpool/web`.

Publish candidates:

- `@glyphpool/miner` — terminal miner CLI (currently private; publish after the
  first usable release)
- future reusable client libraries under `@glyphpool/*`

Service packages such as `@glyphpool/pool` are deployed as Workers/images, not
published. `protocol` is never an npm package.

`protocol` is never an npm package. It is a specification with JSON Schema and
conformance fixtures; implementations must not depend on a published protocol
package.

## Credentials

`NPM_TOKEN` is an organization-level GitHub secret with access to all
repositories. It is a publish token with 2FA bypass and must never be copied
into a developer shell, `.npmrc`, build arg, workflow log, or repository file.

Publishing uses the reusable workflow:

```yaml
uses: glyph-pool/.github/.github/workflows/npm-publish.yml@main
with:
  working-directory: .
  run-build: true
  access: public
```

The workflow sets `NODE_AUTH_TOKEN` only for the publish step, requests
`id-token: write`, and publishes with provenance. A package must remove
`"private": true` and bump its version in a reviewed PR before a publish job can
succeed. The reusable workflow refuses to run outside `refs/heads/main`, rejects
`private: true`, and only accepts `access: public` or `access: restricted`, so a
tag push or topic branch can never publish.

## Release rules

- Publish only from `main`, after local and `dev` verification.
- One version bump per package per release; no moving tags.
- Use semver and a matching git tag once the repository has a release process.
- Never publish a pre-release or a package containing local paths, credentials, or environment
  files.
- If the token is exposed, rotate it in npm and update the GitHub secret; do not
  rewrite history to hide it.

## Docker images

Container images use GHCR, not npm:

```text
ghcr.io/glyph-pool/<service>:<sha>
```

`pool/.github/workflows/image.yml` calls the Docker publish workflow on `main`
and on `v*` tags only. Branch pushes produce only the immutable SHA tag; no
`latest` tag is ever produced, and deploys pin a digest. Dockerfile-affecting
pull requests and manual runs on other refs build the image without pushing, so
a broken Dockerfile fails before merge.

The npm scope and the GitHub organization are intentionally different names;
`@glyphpool` is the npm namespace, `glyph-pool` is the GitHub organization.
