---
title: Release process — beacon-docs
updated: 2026-12-06
---

# Release process — beacon-docs

## When to use

After merging one or more feature branches or bug fixes to `main` and verifying that:
- All tests pass: `npm test` exits 0 with 147 (or more) passing.
- The build is clean: `npm run build` produces `dist/cli.js` without errors.
- `beacon lint` exits 0 on the repo's own docs.
- The changes are documented in a `.changeset/*.md` file (created via `npx changeset`).

Do not release from a branch. Always release from `main`.

Publishing to npm is automated: creating the GitHub Release runs `.github/workflows/publish.yml`, which publishes
with npm trusted publishing (no token) and adds provenance. See
[ADR-014](../adr/ADR-014-npm-trusted-publishing.md).

## One-time setup

On [npmjs.com](https://www.npmjs.com/package/beacon-docs), open the package's **Settings → Trusted publishing**
and add a GitHub Actions trusted publisher:

- Organization or user: `Juliocbm`
- Repository: `beacon-docs`
- Workflow filename: `publish.yml`
- Environment: leave empty
- Allowed actions: include **npm publish**

npm does not verify the configuration when you save it, and a new configuration must complete its first publish
within 2 days or it expires. Create it right before the first automated release. After that release works,
npm recommends **Settings → Publishing access → Require two-factor authentication and disallow tokens**.

## Steps

### 1. Consume the changeset and bump the version

```bash
npx changeset version
```

This reads all pending `.changeset/*.md` files, bumps the version in `package.json` following
SemVer (patch / minor / major based on changeset type), and updates `CHANGELOG.md`.

### 2. Review the changelog

Open `CHANGELOG.md` and confirm the entry accurately describes what changed. Edit for clarity
if needed — the changelog is user-facing.

### 3. Run a final test + build

```bash
npm test && npm run build
```

Both must succeed before proceeding.

### 4. Commit the version bump

```bash
git add package.json CHANGELOG.md
git commit -m "chore: release vX.Y.Z"
```

Do not include the `.changeset/` files in this commit — `changeset version` deletes them
automatically.

### 5. Tag the release

```bash
git tag vX.Y.Z
```

Replace `X.Y.Z` with the version number from `package.json`. The tag must be exactly
`v` + that version: the publish workflow fails otherwise.

### 6. Push to remote

```bash
git push origin main --tags
```

Push both the commit and the tag. The `--tags` flag is required to push the release tag.

### 7. Create the GitHub Release

```bash
gh release create vX.Y.Z --title "vX.Y.Z" --notes-file <file with the CHANGELOG entry>
```

Or, on GitHub, **Releases → Draft a new release**, select the tag `vX.Y.Z` and use the CHANGELOG entry as the
description. Attach no binaries (npm-only distribution).

Publishing the release starts the **Publish to npm** workflow. It checks out the tag, checks that it matches
`package.json`, runs `npm ci`, the typecheck and the tests, and runs `npm publish`. `prepublishOnly` builds
`dist/`, and the `files` field limits the tarball to `dist/`, `README.md` and `LICENSE`.

### 8. Check the publish

Follow the run in **Actions → Publish to npm**. When it is green, the version appears on
[npm](https://www.npmjs.com/package/beacon-docs) with a provenance badge.

Releases tagged `claude-plugin-v*` belong to the Claude Code plugin and do not publish to npm.

## Troubleshooting

**The publish workflow fails with 401, 403 or `ENEEDAUTH`:**
Check the trusted publisher on npmjs.com: user `Juliocbm`, repository `beacon-docs` and workflow
`publish.yml` are case-sensitive and must be exact, **npm publish** must be among its allowed actions, and
`repository.url` in `package.json` must still point to `github.com/Juliocbm/beacon-docs`. A configuration that
did not publish within 2 days of being created has expired: delete it and create it again.

**The publish failed and must be retried:**
Fix the cause on `main`, then run **Actions → Publish to npm → Run workflow** with the tag (`vX.Y.Z`). If the fix
changes the published code, release a new patch version instead.

**Version conflict — version already exists on npm:**
You cannot publish the same version twice. If the version was published in error, deprecate it
(`npm deprecate beacon-docs@X.Y.Z "reason"`), bump to a patch version, and republish.

**The tag already exists locally:**
If a previous release attempt created the tag before failing, delete it locally
(`git tag -d vX.Y.Z`) and re-create it after resolving the issue.

**`changeset version` finds no changesets:**
Either all changesets were already consumed, or the feature was not accompanied by a changeset.
To add a changeset retroactively: `npx changeset add`, choose the change type, write the
summary, and commit the new `.changeset/*.md` file before running `changeset version` again.
