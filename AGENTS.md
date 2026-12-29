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

Summary:
- `inventory/` — parts on hand, one table per category
- `cookbook/` — project ideas (`ideas/<slug>.md`), status: seed/cooking/active/paused/done
- `library/` — deep general reference notes, nested by topic
- `laboratory/` — project repos live here, **gitignored**
- `templates/` — LESSON_PLAN_TEMPLATE.md, CONCEPT_NOTE_TEMPLATE_FOR_THE_LIBRARY.md, PROJECT_IDEA_TEMPLATE.md

## Linking rules (must not be violated)

1. Workshop links to laboratory, never the reverse. Project repos stay
   self-contained and must never link out to `workshop/`.
2. Use local relative paths only — GitHub cross-repo rendering need not work.
3. Project lesson frontmatter `topics:` are plain kebab-case labels, not links.

## Frontmatter conventions

Lesson:  `project, lesson, title, topics[], status(unread|read|verified), updated`
Concept: `title, area, status(draft|sourced|verified), related[], sources[]`
Idea:    `title, status, created, parts[], library[], project`
`area` must mirror the folder path.

## Working style

- Do not create `laboratory/<category>/<Project>/` repos unless asked; they are separate
  git repos and gitignored here.
- Do not run `git push`, `git commit --amend`, or rewrite history without asking.
- Do not add generated index files; library notes are linked manually for now.
- Prefer creating the skeleton first, then content — ask before seeding content.
