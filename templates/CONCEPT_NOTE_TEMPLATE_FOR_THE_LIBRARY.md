# Concept Note Template

Use this template for a library note: a deep, general reference note that
stands alone for someone who has never seen the topic.

Owner workflow, statuses, tag management, and checklists: see
[`LLAMAS.md`](../LLAMAS.md).

## Frontmatter

```yaml
---
title:
area:
status: draft
related: []
sources: []
---
```

- `title` — human-readable concept name.
- `area` — mirrors the folder path under `library/`, e.g. `electronics/protocols`.
- `status` — `draft`, `sourced`, or `verified`.
- `related` — snake_case slugs (filenames without `.md`) of other concept notes.
- `sources` — **external references only** (datasheets, specs, standards,
  official docs, books, articles). Never list project lessons, project docs,
  firmware, README files, or `laboratory/` paths; project usage goes in
  `Used in`. See the source rules below.

## Note template

```markdown
---
title:
area:
status: draft
related: []
sources: []
---

# Title

## Plain-language definition
What is it, in one or two sentences?

## What it is / why it exists
The problem it solves and where it is used.

## How it works
The mechanism, with enough detail to understand it from scratch.

## Key details / values / failure signatures
Numbers, limits, timing, common configurations, and how it fails.

## Related concepts
Links to related library notes.

## Sources
Where the details came from.

## Used in

### Newest Project
- [Project lesson link](../../../laboratory/<category path>/<Project>/lessons/...)

### Older Project
- [Project lesson link](../../../laboratory/<category path>/<Project>/lessons/...)
```

## Source rules and status

| Status | Source requirement |
| --- | --- |
| `draft` | Sources optional; may be empty while writing |
| `sourced` | At least 2 independent external sources, including at least 1 primary source (datasheet, specification, standard, official docs/reference, textbook) |
| `verified` | Owner has read and checked the note; 3+ independent sources recommended for complex concepts |

- Sources must be actually consulted, distinct documents, and properly named.
- Do not pad with vague entries such as "general practice," duplicate links to
  the same document, or unread citations.
- If a concept cannot support good external sources, keep it `draft` or move the
  project-specific detail into the project lesson.
- See [`LLAMAS.md`](../LLAMAS.md) for owner tag/source checklists.

## Writing guidelines

- Write thorough explanations once per concept, not once per project.
- Keep project-specific quirks in the project lesson and link to it.
- Link to project lessons under `laboratory/` where the concept was used.
- Group `Used in` references by project under a `### Project Name` heading.
- Order project groups **newest first**: when adding a new project to an
  existing note, put its section at the top, above older projects.
- Within each project group, sort lesson links by lesson number, then list any
  supporting project docs.
- Link locally with relative paths; never ask project repos to link back here.
- Name note files with lowercase `snake_case` (`word_word.md`). Never use
  spaces; do not use hyphens as word separators. Hyphens are allowed only in
  grammatically correct compounds or required tool/vendor identifiers.
