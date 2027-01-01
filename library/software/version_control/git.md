---
title: Git
area: software/version_control
status: sourced
related: [github_actions, github_releases, build_process]
sources: ["Scott Chacon and Ben Straub, Pro Git, 2nd edition", "Git Reference Manual (git-scm.com/docs)", "Git documentation — gitignore"]
---

# Git

## Plain-language definition

Git is a distributed version control system that records snapshots of a project
over time. Commits form a history; branches are movable pointers to commits;
remotes are copies of the repository hosted elsewhere that you fetch from and
push to.

## What it is / why it exists

Projects need history: what changed, when, why, and how to return to a known
state. Git stores complete snapshots efficiently (content-addressed objects and
compression), lets every clone contain the full history, and supports branching
and merging without locking a central server.

For a learning project, Git also enables safe experiments: commit a working
state, try a change on a branch, compare, revert, and keep a believable record
of how the project evolved.

## How it works

### Working tree, index, and repository

- **Working tree:** files currently on disk.
- **Index / staging area:** the next snapshot being prepared.
- **Repository (`.git/`):** commits, trees, blobs, refs, and configuration.

`git add` stages changes; `git commit` records the staged tree as a new commit
with an author, message, and parent commit(s). `git status` shows differences
between working tree, index, and `HEAD`.

### Branches, merges, and remotes

A branch is a lightweight movable reference to a commit. `main` is the default
integration branch in most workflows. Feature branches isolate work; merging
moves changes into the target branch. A **fast-forward** merge just moves the
target pointer forward when the target is an ancestor of the branch; other
merges create a merge commit or rebase commits onto the target.

A remote such as `origin` stores a URL and remote-tracking refs. `git fetch`
updates remote refs without modifying the working tree; `git pull` fetches and
integrates; `git push` sends local commits to the remote.

### Tags and releases

Tags label specific commits. Lightweight tags are just refs; annotated tags
carry a message, tagger, and date. Release tags are conventionally immutable
names like `v1.2.3` pointing at a commit that was built and published. Tags are
not branches: a tag should not move once published.

### Ignoring files

`.gitignore` lists paths Git should not track (build output, caches, local
configuration, logs). Patterns are relative to the ignore file's directory and
support negation. Ignored files still exist on disk; tools such as editors or
ripgrep may also honor ignore rules. Use `git status --ignored` to inspect what
is being ignored.

### History and safe collaboration

- Make small, coherent commits with clear messages.
- Keep generated/build files ignored and secrets out of history.
- Do not rewrite shared history (`commit --amend`, rebase, force-push) without
  coordination; it breaks clones.
- Use branches/tags for release experiments; verify `git status` before
  switching contexts.

## Key details / values / failure signatures

- **Commit = snapshot + metadata:** commit IDs are content hashes; changing a
  commit changes all descendants' IDs.
- **Detached HEAD:** checking out a tag/commit directly leaves HEAD pointing at
  a commit, not a branch; create a branch before committing new work.
- **Merge conflicts:** occur when both sides changed overlapping lines; resolve,
  stage, and complete the commit/merge.
- **Untracked vs ignored:** untracked files are not yet added; ignored files
  match an ignore rule and don't appear in normal status.
- **Line endings / binary files:** configure `.gitattributes` when needed;
  don't commit large build binaries—attach them to releases instead.
- **Tags vs branches:** tagged releases should be immutable; branches are
  mutable lines of development.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Push rejected | Remote has commits you have not fetched/merged |
| Committed unwanted build files | Missing `.gitignore` or file added before ignore |
| "detached HEAD" warning | Checked out a tag/commit instead of a branch |
| Lost local changes after checkout | Uncommitted work overwritten by branch switch |
| Merge conflict markers in files | Conflicting edits on both branches |
| Rewriting history broke teammates | Amended/rebased/force-pushed shared commits |

## Related concepts

- [GitHub Actions](github_actions.md) — CI workflows triggered by Git events.
- [GitHub Releases](github_releases.md) — release pages built around Git tags
  and attached artifacts.
- [The Build Process](../build_systems/build_process.md) — build outputs that
  should generally stay out of version control.

## Sources

- Scott Chacon and Ben Straub, *Pro Git*, 2nd edition.
- Git Reference Manual (`git-scm.com/docs`).
- Git documentation — `gitignore`.

## Used in

### DeadPixel

- [DeadPixel 10 — Build, Packaging, and Release](../../../laboratory/coding/lomo_labs/deadpixel/lessons/10_build_packaging_and_release.md)
  — version tags, tag-driven releases, and keeping binaries out of Git.

### BridgeAble

- [BridgeAble 08 — Build, Flash, and Repository](../../../laboratory/arduino/BridgeAble/lessons/08_build_flash_and_repo.md)
  — branches for stable/archive work, committing before hardware experiments,
  and keeping build/IDE files ignored.
