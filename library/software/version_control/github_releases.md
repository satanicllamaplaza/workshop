---
title: GitHub Releases
area: software/version_control
status: sourced
related: [git, github_actions, build_process]
sources: ["GitHub Docs — About releases", "GitHub Docs — Managing releases in a repository", "GitHub CLI manual — gh release"]
---

# GitHub Releases

## Plain-language definition

A GitHub Release is a published version entry for a repository. It is tied to a
Git tag (or created with one) and can include release notes and downloadable
assets such as binaries, installers, packages, and checksums.

## What it is / why it exists

Code repositories are not ideal places to commit large compiled binaries:
they bloat git history and mix source with artifacts. Releases give users a
clear place to download a specific built version, while developers keep
binaries out of the source tree and attach them to the release instead.

Releases also provide human-readable notes, version history, and permalink pages
that downstream tools/packages can reference. They are the bridge between a Git
tag (source commit identity) and distributable artifacts.

## How it works

### Tags, releases, and assets

- A **Git tag** names a commit (for example `v1.0.1`).
- A **GitHub Release** references a tag and adds title, notes, draft/prerelease
  state, and attached assets. If the tag doesn't exist yet, GitHub can create it
  when the release is published.
- **Assets** are files uploaded to the release (tarballs, `.deb`, `.zip`,
  `SHA256SUMS`, etc.) with download URLs.

Typical release command with GitHub CLI:

```sh
gh release create v1.0.1 \
  dist/app-linux-x86_64-v1.0.1.tar.gz \
  dist/SHA256SUMS \
  --title "App v1.0.1" \
  --generate-notes
```

`--generate-notes` builds release notes from commits/pull requests since the
previous release; teams may instead maintain a hand-written changelog.

### Building artifacts on tag push

Common flow: push a version tag → CI workflow (for example GitHub Actions) builds
and tests the project → packages artifacts → creates the release. The workflow
can compute checksums, upload assets, and use a scoped token with
`contents: write`.

Key practices:

- **Keep source and artifacts separate:** commit source/build scripts/workflows;
  attach compiled binaries to releases.
- **Tag must identify built source:** the release tag should point at the commit
  whose code produced the artifacts. Verify version strings against the tag.
- **Checksums:** include `SHA256SUMS` or equivalent so users can check downloads.
- **Release notes:** explain what changed and any known limitations (for
  example "Linux x86_64 only; requires system OpenCV").
- **Draft/prerelease:** use drafts or prereleases for testing; publish stable
  releases only when ready.
- **Permissions:** creating releases from automation needs appropriate token
  permissions; keep them narrow.

### Tag and branch hygiene

A published release tag should be immutable. If a fix is needed, cut a new
version tag/release instead of moving an old tag. Release branches may be kept
when maintaining older versions, but the release itself remains anchored to a
tag.

## Key details / values / failure signatures

- **Release assets vs workflow artifacts:** Actions artifacts are temporary
  files inside a workflow run; release assets are user-facing downloads attached
  to a release.
- **Tag mismatch:** if the tag says `v1.0.1` but the binary reports `1.0.0`,
  version checks in the release workflow should fail before publishing.
- **Platform limitations:** a binary built with system shared libraries is only
  portable to compatible systems; state target OS/architecture in asset names
  and release notes, and point others to source builds.
- **Checksums:** generate after packaging from the final artifact files.
- **Automation token:** `GITHUB_TOKEN` permissions (`contents: write`) allow
  creating/modifying releases; secrets never belong in repository files.
- **License and notices:** include license/disclosure files in release tarballs
  and binary packages where required.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Release job gets 403/404 | Missing `contents: write` permission or wrong repo/tag |
| Asset upload empty/missing | Wrong path or artifact not downloaded into publish job |
| Version mismatch at runtime | Tag/CMake project version/compile macro out of sync |
| Users cannot run binary | Built against incompatible shared libraries/distro |
| Checksums don't match | Generated before final packaging or stale files uploaded |
| Old release tag changed | History rewritten; published tags should stay immutable |

## Related concepts

- [Git](git.md) — tags name commits; branches are mutable lines of development.
- [GitHub Actions](github_actions.md) — automates builds and release creation
  on tag pushes.
- [The Build Process](../build_systems/build_process.md) — producing the
  artifacts attached to releases.

## Sources

- GitHub Docs — About releases.
- GitHub Docs — Managing releases in a repository.
- GitHub CLI manual — `gh release`.

## Used in

### DeadPixel

- [DeadPixel 10 — Build, Packaging, and Release](../../../laboratory/coding/lomo_labs/deadpixel/lessons/10_build_packaging_and_release.md)
  — tag-triggered release workflow, Linux tarball and Ubuntu `.deb` assets,
  `SHA256SUMS`, and `gh release create` publication.
