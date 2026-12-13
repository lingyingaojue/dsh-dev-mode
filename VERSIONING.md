# Versioning Policy

This repository uses two version tracks: **internal builds** for development and
**public releases** for users. The default is internal. A public release is
created only when the user explicitly asks for one.

The policy exists so that development can move quickly without confusing the
public changelog or the latest stable release.

## Version formats

| Track | Format | Example | Sorted by |
| --- | --- | --- | --- |
| Internal | `X.Y.Z-internal.N` | `3.0.0-internal.1`, `3.0.0-internal.2` | SemVer prerelease ordering; `N` increases |
| Public | `X.Y.Z` | `3.0.0` | SemVer ordering |

`X.Y.Z` is the next public version that the internal build is working toward.
A public version sorts after every internal build of the same base:
`3.0.0-internal.1 < 3.0.0-internal.2 < 3.0.0`.

When the user has not said whether a change is internal or public, use the
internal track. Do not create a public release or add a public CHANGELOG entry
unless the user explicitly asks to release.

## Internal builds

1. Set `package.json` → `version` to the next public base plus an internal
   number. Use npm rather than editing by hand:

   ```powershell
   npm version 3.0.0-internal.1 --no-git-tag-version
   # Later internal upload:
   npm version prerelease --preid internal --no-git-tag-version
   ```

2. Commit and upload the change. Do not add an entry to `CHANGELOG.md`, and do
   not put the internal version number in commit messages, pull-request titles,
   or release notes.
3. Create and push an annotated internal tag:

   ```powershell
   git tag -a v3.0.0-internal.1 -m "dsh-dev-mode internal build for DSH 0.3.0-rc.1"
   git push origin v3.0.0-internal.1
   ```

4. Do **not** create a GitHub Release for an internal tag. The latest public
   release remains the latest public release.
5. Reinstall the bundle and verify the version in the plugin manager. New
   sessions compose the new preset.

Internal builds may be installed by maintainers and early testers. They are
not advertised as stable releases.

## Public releases

A public release happens only when the user explicitly says to release a
version. Then:

1. Set the public version with npm:

   ```powershell
   npm version 3.0.0 --no-git-tag-version
   ```

2. Add a `## 3.0.0` entry to both language sections of `CHANGELOG.md`. Summarize
   the user-visible changes since the previous public release. The entry must
   **never** contain an internal version number, internal tag, or an internal
   build count.
3. Update the README/docs version status to the public version.
4. Commit, open the PR, and let CI pass.
5. Create the annotated public tag and the GitHub Release:

   ```powershell
   git tag -a v3.0.0 -m "dsh-dev-mode 3.0.0"
   git push origin v3.0.0
   gh release create v3.0.0 --notes-file <release-notes-file>
   ```

6. Reinstall the released version and verify both presets.

## CHANGELOG rules

- `CHANGELOG.md` contains **public releases only**.
- Every top-level version heading must be a stable `X.Y.Z`.
- Internal versions such as `3.0.0-internal.1` must not appear in headings or
  in cross-version summaries.
- A public entry may describe multiple internal builds as one cumulative
  change; it must not enumerate their internal numbers.
- Historical public entries are not rewritten when the version policy changes.

CI enforces the stable-heading rule. For a stable `package.json` version, the
first CHANGELOG heading must match it; for an internal version, no CHANGELOG
entry is required.

## Current status

| Item | Value |
| --- | --- |
| Development track | DSH 0.3.0-rc.1 adaptation |
| Current internal build | `3.0.0-internal.1` |
| Next public base | `3.0.0` |
| Latest public release | `v2.0.1` (DSH 0.2.2-rc.3) |
| Public release in this change | No |

`main` is the DSH 0.3 development track. Users who need the DSH 0.2.x public
release should install the v2.0.1 release, not the development build.

The README's status line names the development track and the next public
version. The exact internal build number lives in `package.json`, the internal
git tag, the plugin manager, and this policy's examples.
