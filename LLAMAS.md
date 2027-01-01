# LLAMAS.md — Workshop Owner's Guide

This is your counterpart to [`AGENTS.md`](AGENTS.md). `AGENTS.md` tells the
assistant how to work in this repo; this file tells **you** what to keep up to
date so the assistant can do its part well.

If a status, tag, or checklist is stale, the assistant will treat it as
outdated. When you finish a step below, update the matching status/checklist or
tell the assistant what changed.

## The two guides

| File | Who it is for | What it covers |
| --- | --- | --- |
| [`AGENTS.md`](AGENTS.md) | Assistant | Boundaries, linking rules, naming, frontmatter rules, working style |
| `LLAMAS.md` | You (the owner) | Statuses, tag management, source standards, owner checklists |

The full architecture is in
[`workshop_start_reference_guide.md`](workshop_start_reference_guide.md).

## Status cheat sheet

### Cookbook ideas

| Status | Meaning | Your action |
| --- | --- | --- |
| `seed` | Idea captured, not explored yet | Fill template enough to remember it |
| `cooking` | Exploring/refining the idea | Keep parts/library lists updated |
| `active` | Project repo exists and is being built | Fill `project:` with path under `laboratory/` |
| `paused` | Set aside for now | Leave notes on why/status |
| `done` | Milestone or project complete | Refresh lessons and library `Used in` links |

### Project lessons

| Status | Meaning | Your action |
| --- | --- | --- |
| `unread` | Lesson written but you have not read it | Read when ready |
| `read` | You read it | Change status in the lesson frontmatter |
| `verified` | You checked the lesson/claims against the project | Change status and tick the checklist in `lessons/README.md` |

### Library concept notes

| Status | Meaning | Your action |
| --- | --- | --- |
| `draft` | Still being written; sources may be empty | Review/refine; add sources when ready |
| `sourced` | Has at least 2 independent external sources, including 1 primary source | Check sources are real/distinct |
| `verified` | You read the note and checked its details against the sources | Set status to `verified` |

### Tags and slugs

- Use lowercase `snake_case` (`word_word`) for every tag/slug and every file or
  directory name.
- Never use spaces. Do not use hyphens as word separators; hyphens are allowed
  only in grammatical compounds (e.g. `octave-down`) or required tool/vendor
  identifiers (part numbers, `.eez-project`).
- Established uppercase names (`README.md`, `*_TEMPLATE.md`) keep underscore
  style.
- Frontmatter lists use snake_case tokens:
  - Lesson `topics`: plain labels, not links.
  - Concept `related`: library note slugs (filename without `.md`).
  - Idea `parts`: inventory item slugs; `library`: library note slugs.
- `area` must exactly mirror the note's folder path under `library/`.

### Managing tags

| Tag/field | Where | How to manage |
| --- | --- | --- |
| `topics` | Lesson frontmatter | Plain searchable labels; reuse existing library note slugs where a concept matches. Ask the assistant if a rename should propagate. |
| `related` | Concept frontmatter | List existing library note slugs that connect conceptually. Ask the assistant to add the reciprocal link on the other note. |
| `area` | Concept frontmatter | Mirrors the folder path. Do not hand-edit after moving a note; ask the assistant to update the path. |
| `parts` | Idea frontmatter | Inventory item slugs used by the idea. |
| `library` | Idea frontmatter | Library note slugs to learn/use. |
| `project` | Idea frontmatter | Path under `laboratory/` including category path, e.g. `laboratory/coding/reaper/PaceMaker`. |
| `sources` | Concept frontmatter | External references only. Never list project lessons, project docs, firmware, or `laboratory/` paths. |
| `project` / `lesson` | Lesson frontmatter | Lowercase project identifier and two-digit lesson number matching filename. |

When a tag rename affects several notes, don't hand-edit all the links. Ask the
assistant to rename the slug, update `related` fields, and fix links using the
snake_case convention.

## Source standard

`sources` answer: **what external references support this general explanation?**
`Used in` answers: **which of our projects actually used it?**

- **External only in `sources`:** datasheets, specifications, standards,
  official documentation, books, articles, app notes. No project lessons, project
  docs, firmware source, README files, or `laboratory/` paths.
- **Project usage goes in `Used in`:** group by project under a `### Project`
  heading, newest project first. Within a project sort lesson links by lesson
  number, then supporting project docs.
- **Minimums:**

  | Status | Source requirement |
  | --- | --- |
  | `draft` | Sources optional; may be empty |
  | `sourced` | At least 2 independent external sources, including at least 1 primary source |
  | `verified` | You read/checked the note; 3+ independent sources recommended for complex notes |

- **Primary sources:** datasheet, specification, standard, official API/library
  reference, textbook, or official vendor documentation.
- **Secondary sources:** application notes, tutorials, explanatory articles,
  encyclopedic references.
- Sources must be actually consulted, distinct documents, and properly named.
  Do not pad with vague entries like "general practice," duplicate links to the
  same document, or unread citations.

Notes with `sources: []` are still waiting for external references and remain
`draft`. Project/ecosystem references never belong in `sources`; they live under
`Used in`. Add external sources in a deliberate pass, then update status.

## Your checklists

### When you add a part

- [ ] Add or update a row in the matching `inventory/` category table.
- [ ] Fill `item` (snake_case slug), `qty`, `status`, `location`, and useful
      `notes`.
- [ ] Link a library note in `library` if one explains the part.
- [ ] Split into a new category only when the existing tables get crowded.

### When you capture an idea

- [ ] Copy `templates/PROJECT_IDEA_TEMPLATE.md` to
      `cookbook/ideas/<idea_slug>.md` using snake_case.
- [ ] Fill title, status (`seed`), date, parts, and library topics.
- [ ] Link the idea under its status heading in `cookbook/README.md`.
- [ ] When it starts, set `status: active` and fill `project:` with the path
      under `laboratory/`.

### When you start or move a project

- [ ] Put the project repo under `laboratory/<category path>/<Project>/` (it is
      its own git repo and gitignored here).
- [ ] Keep the project self-contained; do not use local relative links or lesson
      dependencies pointing into `workshop/`. A public HTTPS link from a release
      README for AI/learning disclosure is the one allowed exception.
- [ ] Update the idea status/project path.
- [ ] Keep the project's own README/docs current.
- [ ] Tell the assistant which topics to emphasize before asking for lessons.

### When preparing a project for public release

- [ ] Copy `templates/AI_DISCLAIMER.md` into the project root as
      `AI_DISCLAIMER.md` (owner-maintained; agents may read and link to it but
      must not edit it).
- [ ] Add a short disclosure line at the very top of the project README linking
      to `AI_DISCLAIMER.md`, for example:
      `> **AI disclosure:** Built as part of my personal learning program with heavy AI assistance. [Read the full disclosure](AI_DISCLAIMER.md).`
- [ ] Check that the AI disclosure matches the tools and level of assistance
      actually used.
- [ ] Confirm the workshop link is public and resolves; if the workshop is
      private, make it public or omit the link.
- [ ] Remove secrets, private paths, local-only references, and placeholder text.
- [ ] Confirm the README explains what the project does, how to use it, and
      known limitations.
- [ ] Add a `LICENSE` file if publishing as open source.

### When you read or verify a lesson

- [ ] Read the lesson.
- [ ] Change lesson `status` from `unread` → `read` → `verified`.
- [ ] Update `updated` if the lesson was meaningfully revised.
- [ ] Tick the matching checkbox in the project's `lessons/README.md`.
- [ ] Tell the assistant if the lesson no longer matches the project or if a
      concept should become a library note.

### When you verify a library note

- [ ] Read it and check claims against its sources.
- [ ] Confirm `sources` contains only real external references (no project
      docs/lessons).
- [ ] Confirm the source count/status rule: `sourced` needs at least 2
      independent external sources including 1 primary source.
- [ ] Confirm `Used in` includes recent projects with the newest first.
- [ ] Set status (`draft` → `sourced` → `verified`) and ask the assistant for
      missing sources, cross-links, or renames.

### When a project milestone finishes or pauses

- [ ] Update the idea status (`paused` or `done`).
- [ ] Refresh project lessons/docs.
- [ ] Ask the assistant to refresh library `Used in` links so this newest
      project sits at the top of each relevant note.
- [ ] Update inventory status for parts now used/reserved/stored.

### Before asking for library generation

- [ ] Project is inside `laboratory/` so the assistant can read it.
- [ ] Project lessons are current (or ready to be generated).
- [ ] Tell the assistant which concepts to emphasize and which existing library
      notes to connect.
- [ ] Confirm whether you want content seeded now; the assistant asks before
      seeding content.

### Session wrap-up

- [ ] Inventory rows updated for parts acquired/used?
- [ ] New ideas added in cookbook?
- [ ] Active/completed ideas have correct status and project path?
- [ ] Lesson statuses and checklist ticks updated?
- [ ] Library note statuses/tags/sources reflect what you verified?
- [ ] Any renames/moves handled in snake_case, with the assistant updating
      links?
- [ ] Confirm with the assistant before commits/pushes; never push or amend
      without asking.

## What the assistant relies on from you

The assistant uses these signals to know what is current:

1. **Project location** — a project must be under `laboratory/` before it can
   be documented.
2. **Statuses** — `seed/cooking/active/paused/done`, `unread/read/verified`,
   `draft/sourced/verified` tell it what stage the work is in.
3. **Tags** — `topics`, `related`, `parts`, `library`, and `area` connect notes,
   ideas, and projects.
4. **Owner decisions** — when you confirm a plan, approve content seeding, or
   mark something verified.
5. **Naming** — lowercase snake_case files/directories and frontmatter slugs.
