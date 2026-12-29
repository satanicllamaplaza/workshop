# Project Idea Template

Use this template for a cookbook idea: one file per idea at
`cookbook/ideas/<idea_slug>.md` using lowercase `snake_case` for the filename
(no spaces; underscores, not hyphen separators).

Owner workflow, statuses, tag management, and checklists: see
[`LLAMAS.md`](../LLAMAS.md).

## Frontmatter

```yaml
---
title:
status: seed
created: YYYY-MM-DD
parts: []
library: []
project:
---
```

- `title` — human-readable project name.
- `status` — `seed`, `cooking`, `active`, `paused`, or `done`.
- `created` — date the idea was captured.
- `parts` — snake_case inventory item slugs needed for the project.
- `library` — snake_case library concept slugs to learn or use.
- `project` — path under `laboratory/` once the idea becomes a project.

## Idea template

```markdown
---
title:
status: seed
created: YYYY-MM-DD
parts: []
library: []
project:
---

# Project Title

## What it is
What the project would do and why it is interesting.

## Parts needed
Parts required, linking to relevant inventory entries where possible.

## Library topics
Concepts to learn or use, linking to library notes.

## Rough steps
High-level build plan; no need for detail yet.

## Next action
The next concrete thing to do to move this idea forward.
```
