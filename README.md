# Workshop

A local learning workspace connecting parts on hand, project ideas, working
projects, and reference notes.

```text
Inventory → Cookbook idea → Project → Lessons
                    ↕                     ↕
                Library ◄────────────────┘
```

See [workshop_start_reference_guide.md](workshop_start_reference_guide.md) for
the full design, [AGENTS.md](AGENTS.md) for assistant working rules, and
[LLAMAS.md](LLAMAS.md) for the owner's workflow, tag management, and checklists.

## Layout

| Path | Purpose |
| --- | --- |
| `inventory/` | Parts on hand, one table per category |
| `cookbook/` | Project ideas before they become projects |
| `library/` | Deep, general reference notes by topic |
| `laboratory/` | Project repositories under nested category paths, e.g. `laboratory/arduino/BridgeAble/` and `laboratory/coding/reaper/PaceMaker/` (gitignored; each is its own repo) |
| `templates/` | Lesson, concept note, and project idea templates |

Project lessons live inside each project at
`laboratory/<category path>/<Project>/lessons/`. Category paths may be nested
(for example `coding/reaper/PaceMaker`).

## Linking rules

1. **One-way links:** workshop links to laboratory, never the reverse. Project
   repos stay self-contained and must not use local relative links or lesson
   dependencies pointing into `workshop/`. Exception: a release README may
   include one public HTTPS link to the workshop for AI/learning disclosure.
2. **Local relative paths only.** GitHub cross-repo rendering need not work.
3. **Project lesson `topics:` are plain snake_case labels, not links.**

## Naming

- Use lowercase `snake_case` (`word_word`) for file and directory names.
- Never use spaces in file or directory names.
- Do not use hyphens as word separators; use `_` instead (not kebab-case).
- Hyphens are allowed only when grammatically part of a compound term (e.g.
  `octave-down`) or required by a tool/vendor identifier (e.g. part numbers or
  tool extensions such as `.eez-project`).
- Frontmatter slug lists (`topics`, `related`, `library`, `parts`) use
  `snake_case`.
- Established uppercase names (`README.md`, `*_TEMPLATE.md`) keep underscore
  style.

## Sources

- Library `sources` are **external references only** — datasheets, specs,
  standards, official docs, books, articles. No project lessons, project docs,
  firmware, or `laboratory/` paths.
- Project usage belongs in `Used in` (newest project first, lessons sorted by
  number, then supporting docs).
- Minimums: `draft` sources optional; `sourced` needs at least 2 independent
  external sources including at least 1 primary source; `verified` means the
  owner checked the note (3+ independent sources recommended for complex notes).
- Owner verification steps and checklists are in [LLAMAS.md](LLAMAS.md).

## Workflow

1. Add parts to `inventory/` as they are acquired.
2. Capture ideas in `cookbook/ideas/` using the idea template.
3. Pick an idea and create its project repo under
   `laboratory/<category path>/<Project>/`.
4. During the build, keep the project's own docs current.
5. Start or update library notes for concepts used in the project.
6. When a milestone is done, refresh project lessons and link them from the
   library notes.

## Status values

- **Cookbook idea:** `seed`, `cooking`, `active`, `paused`, `done`
- **Library concept:** `draft`, `sourced`, `verified`
- **Project lesson:** `unread`, `read`, `verified`
