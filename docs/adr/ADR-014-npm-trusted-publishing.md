---
adr: 014
title: npm-trusted-publishing
status: accepted
date: 2026-12-06
supersedes: null
superseded-by: null
---

# ADR-014: Publish to npm from GitHub Actions with trusted publishing

## Context

Until v0.4.1 every release was published by hand from a laptop with `npm publish --access public`,
followed by a GitHub Release created by hand. That works, but it has three costs:

- the published tarball is built on whatever machine runs the command, not from the tagged commit in a clean
  environment;
- publishing needs a logged-in npm session or a long-lived npm token, which can leak;
- the npm package carries no provenance, so users cannot check which commit and workflow produced it.

npm supports **trusted publishing**: a GitHub Actions workflow authenticates with OIDC, npm checks it against a
trusted publisher configured on the package, and no token is stored anywhere. Provenance attestations are generated
automatically for public packages published from public repositories
([npm docs](https://docs.npmjs.com/trusted-publishers)).

## Decision

**Publish the CLI from `.github/workflows/publish.yml` with trusted publishing, triggered by publishing a GitHub
Release.**

- Trigger: `release: published`, plus `workflow_dispatch` with a tag input to retry a failed publish.
- Only `v*` tags publish. `claude-plugin-v*` releases belong to the Claude Code plugin (ADR-013) and are skipped.
- The job checks out the tag, fails if the tag is not `v<package.json version>`, runs `npm ci`, the typecheck and the
  tests, then `npm publish` (`prepublishOnly` builds).
- `permissions: id-token: write` and `contents: read`; Node 24 on a GitHub-hosted runner, which meets npm's minimums
  (npm CLI 11.5.1+, Node 22.14.0+). Self-hosted runners are not supported by npm for trusted publishing.
- On npmjs.com the package has a trusted publisher for `Juliocbm/beacon-docs`, workflow `publish.yml`, with
  **npm publish** among its allowed actions.

## Consequences

- Releasing is: version with changesets, tag, push, create the GitHub Release. The release triggers the publish.
- Every published version has provenance on npm, linked to the commit and the workflow run.
- No npm token lives in the repo or on a laptop. Once the first automated publish works, token-based publishing can be
  disallowed in the package settings (npm recommends it).
- A new trusted publisher configuration must complete its first publish within 2 days or it expires, so it is
  created right before the first automated release.
- `package.json` `repository.url` must keep matching the GitHub repository exactly, or npm rejects the publish.

## Alternatives considered

- **Keep publishing by hand.** No setup, but no provenance and the tarball depends on the local machine.
- **An `NPM_TOKEN` secret in GitHub Actions.** Automated, but a long-lived secret that has to be rotated and can
  leak. Trusted publishing removes it.
- **Changesets' release action (publish on merge of a "Version Packages" PR).** Fully automated, but it changes the
  release flow from "create a release" to "merge a bot PR". The release trigger keeps the human step explicit and
  matches how releases are already made.
