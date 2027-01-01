# AGENTS.md — workshop

## Root boundary (hard rule)

This repository root (`workshop/`) is the entire world you may touch.

- Never read, write, list, or execute anything outside `workshop/`.
- No absolute paths outside root, no `..` traversal, no `~`, no `/tmp`, no `/etc`.
- Shell cwd is always `workshop/`. Do not `cd` out of it.
- If a task seems to need a file outside `workshop/`, stop and ask the owner.

## What this repo is

A local learning workspace. Layout and conventions are documented in
`workshop_start_reference_guide.md` — read it first, then follow it exactly.
The owner-facing workflow, statuses, tag management, and checklists are in
`LLAMAS.md`; consult it when coordinating work or explaining what the owner
needs to update.

Summary:
- `inventory/` — parts on hand, one table per category
- `cookbook/` — project ideas (`ideas/<idea_slug>.md`), status: seed/cooking/active/paused/done
- `library/` — deep general reference notes, nested by topic
- `laboratory/` — project repos live here, **gitignored**
- `templates/` — LESSON_PLAN_TEMPLATE.md, CONCEPT_NOTE_TEMPLATE_FOR_THE_LIBRARY.md, PROJECT_IDEA_TEMPLATE.md, AI_DISCLAIMER.md

## Linking rules (must not be violated)

1. Workshop links to laboratory, never the reverse. Project repos stay
   self-contained and must not use local relative links or lesson dependencies
   pointing into `workshop/`.
   - **Public release exception:** a project README may include one public
     HTTPS link to the workshop repo for AI/learning disclosure (for example
     via `AI_DISCLAIMER.md`). It is informational only; the project must not
     depend on workshop content.
2. Use local relative paths only — GitHub cross-repo rendering need not work.
3. Project lesson frontmatter `topics:` are plain snake_case labels, not links.

## Frontmatter conventions

Lesson:  `project, lesson, title, topics[], status(unread|read|verified), updated`
Concept: `title, area, status(draft|sourced|verified), related[], sources[]`
Idea:    `title, status, created, parts[], library[], project`
`area` must mirror the folder path. Slug-like fields (`topics`, `related`,
`library`, `parts`) use `snake_case`.

## File and directory naming

- Use lowercase `snake_case` (`word_word`) for all file and directory names.
- Never use spaces in file or directory names.
- Do not use hyphens as word separators; use `_` instead (not kebab-case).
- Hyphens are allowed only when grammatically part of a compound term (for
  example `octave-down`) or required by a tool/vendor identifier (part numbers,
  tool extensions such as `.eez-project`). Never use them as generic separators.
- Established uppercase names (`README.md`, `*_TEMPLATE.md`) follow the same
  underscore rule.
- This applies to all new workshop files and directories, including library
  notes and project lesson files.

## Source policy

- Library `sources` are **external references only**: datasheets, specs,
  standards, official docs, books, articles. Never list project lessons, project
  docs, firmware source, README files, or `laboratory/` paths in `sources`.
- Project usage belongs in `Used in`: grouped by project under `### Project`,
  newest project first, lessons sorted by lesson number, then supporting docs.
- Source minimums: `draft` sources optional; `sourced` requires at least 2
  independent external sources including at least 1 primary source (datasheet,
  spec, standard, official docs, book); `verified` means the owner checked the
  note, with 3+ independent sources recommended for complex notes.
- Sources must be actually consulted, distinct, and properly identified. Do not
  pad with vague entries such as "general practice" or duplicate links.
- The owner's steps for tagging and verifying notes are in `LLAMAS.md`.

## Working style

- Do not create `laboratory/<category path>/<Project>/` repos unless asked; they are separate
  git repos and gitignored here.
- Do not run `git push`, `git commit --amend`, or rewrite history without asking.
- `AI_DISCLAIMER.md` is owner-maintained and **not editable by agents**. This
  applies to `templates/AI_DISCLAIMER.md` and copies inside project repos. Agents
  may read it and link to it, but must never edit or rewrite it.
- Do not add generated index files; library notes are linked manually for now.
- Prefer creating the skeleton first, then content — ask before seeding content.
