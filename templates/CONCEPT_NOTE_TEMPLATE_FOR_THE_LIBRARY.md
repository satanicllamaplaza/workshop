# Concept Note Template

Use this template for a library note: a deep, general reference note that
stands alone for someone who has never seen the topic.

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
- `related` — slugs of other concept notes.
- `sources` — datasheets, specs, articles, or other references used.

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
- [Project lesson link](../../../laboratory/<category>/<Project>/lessons/...)
```

## Writing guidelines

- Write thorough explanations once per concept, not once per project.
- Keep project-specific quirks in the project lesson and link to it.
- Link to project lessons under `laboratory/` where the concept was used.
- Link locally with relative paths; never ask project repos to link back here.
