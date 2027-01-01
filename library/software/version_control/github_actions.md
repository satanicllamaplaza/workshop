---
title: GitHub Actions
area: software/version_control
status: sourced
related: [git, github_releases, build_process, cmake]
sources: ["GitHub Docs — GitHub Actions documentation", "GitHub Docs — Workflow syntax for GitHub Actions", "GitHub Docs — Events that trigger workflows"]
---

# GitHub Actions

## Plain-language definition

GitHub Actions is GitHub's automation service. A YAML workflow file describes
jobs that run on GitHub-hosted or self-hosted runners when selected repository
events occur (push, pull request, tag, schedule, manual dispatch, and more).

## What it is / why it exists

Automated checks catch build breakage and test failures before merge/release.
GitHub Actions can:

- configure, build, and test code on clean runners for every push/PR;
- run linters, packaging, and smoke tests;
- build release artifacts when a tag is pushed;
- publish results/releases or upload artifacts;
- matrix-test multiple OS versions, compilers, or runtime versions.

It is integrated with GitHub repositories and event data (branch/tag names,
commit SHA, PR metadata), which makes common CI and release tasks concise.

## How it works

### Workflow structure

Workflows live in `.github/workflows/*.yml`:

```yaml
name: Build

on:
  push:
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install dependencies
        run: sudo apt-get install -y cmake g++
      - name: Configure
        run: cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
      - name: Build
        run: cmake --build build --parallel
```

- `on` selects triggering events (branch/tag filters, paths, schedules, etc.).
- `jobs` are independent units; each runs on a fresh runner (Linux, macOS,
  Windows, or self-hosted).
- `steps` run sequentially and can use an existing **action** (`uses:`) or a
  shell command (`run:`).
- `needs` creates job dependencies; `strategy.matrix` expands one job across
  parameter combinations.
- `uses: actions/checkout@v4` checks out the repository into the runner
  workspace.

### Runners are disposable

Each job starts on a clean virtual machine (usually fresh image, no persisted
state). Anything needed must be checked out, installed, or restored from cache
in the workflow. This makes CI reliable and reproducible but means local
environment assumptions fail visibly.

### Artifacts and matrix jobs

`actions/upload-artifact` stores files produced by a job; another job (such as
a publish job) downloads them with `actions/download-artifact`. Matrix jobs can
each upload an artifact, then a dependent job merges/downloads all of them
(`merge-multiple: true`).

### Permissions and credentials

Workflows receive a scoped `GITHUB_TOKEN`. Explicit permissions (for example
`permissions: contents: write` to create a release) should be as narrow as
possible. Secrets should come from GitHub Secrets, never committed files.
Third-party actions are code execution in your workflow; pin/trust them
carefully.

## Key details / values / failure signatures

- **`on` filters:** a tag workflow with `tags: ['v*']` runs when tags matching
  the pattern are pushed, not when arbitrary commits are pushed.
- **Version checks:** compare a built binary's `--version` output with the tag
  name inside the workflow to catch mismatches before publishing.
- **Fresh environment:** install system packages and dependencies every job;
  don't assume tools from another job unless explicitly downloaded.
- **Artifacts vs releases:** artifacts are workflow run files for passing data
  between jobs; GitHub Releases are user-facing published downloads.
- **Matrix:** each entry runs independently; `fail-fast: false` lets all variants
  report results even if one fails.
- **YAML/action versions:** use maintained action versions (e.g.
  `actions/checkout@v4`) and quote/escape shell blocks carefully.
- **Debugging:** check the event trigger, runner image, dependency install
  logs, and path/working directory before blaming code.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Workflow never runs | `on` event/filter mismatch (branch/path/tag) |
| Works locally, fails in CI | Missing dependency, different OS/compiler, untracked file |
| Artifact missing | Wrong path or `if-no-files-found` error |
| Release job gets 403 | Missing `permissions: contents: write` or token scope |
| Matrix one variant fails and rest cancel | Default `fail-fast` behavior |
| Version check fails | Tag does not match compiled project version |

## Related concepts

- [Git](git.md) — commits, branches, tags, and remotes that trigger workflows.
- [GitHub Releases](github_releases.md) — release objects and assets produced
  by tag workflows.
- [The Build Process](../build_systems/build_process.md) — commands CI runs.
- [CMake](../build_systems/cmake.md) — configure/build steps in many C++ CI
  workflows.

## Sources

- GitHub Docs — GitHub Actions documentation.
- GitHub Docs — Workflow syntax for GitHub Actions.
- GitHub Docs — Events that trigger workflows.

## Used in

### DeadPixel

- [DeadPixel 10 — Build, Packaging, and Release](../../../laboratory/coding/lomo_labs/deadpixel/lessons/10_build_packaging_and_release.md)
  — push/PR build/smoke-test workflow and tag-triggered release workflow with
  matrix `.deb` packaging, checksums, and GitHub release publication.
