# Workshop

A local learning workspace connecting parts on hand, project ideas, working
projects, and reference notes.

```text
Inventory → Cookbook idea → Project → Lessons
                    ↕                     ↕
                Library ◄────────────────┘
```

See [workshop_start_reference_guide.md](workshop_start_reference_guide.md) for
the full design and [AGENTS.md](AGENTS.md) for working rules.

## Layout

| Path | Purpose |
| --- | --- |
| `inventory/` | Parts on hand, one table per category |
| `cookbook/` | Project ideas before they become projects |
| `library/` | Deep, general reference notes by topic |
| `laboratory/` | Project repositories grouped by category, e.g. `laboratory/arduinos/BridgeAble/` (gitignored; each is its own repo) |
| `templates/` | Lesson, concept note, and project idea templates |

Project lessons live inside each project at
`laboratory/<category>/<Project>/lessons/`.

## Linking rules

1. **One-way links:** workshop links to laboratory, never the reverse. Project
   repos stay self-contained and never link out to `workshop/`.
2. **Local relative paths only.** GitHub cross-repo rendering need not work.
3. **Project lesson `topics:` are plain kebab-case labels, not links.**

## Workflow

1. Add parts to `inventory/` as they are acquired.
2. Capture ideas in `cookbook/ideas/` using the idea template.
3. Pick an idea and create its project repo under
   `laboratory/<category>/<Project>/`.
4. During the build, keep the project's own docs current.
5. Start or update library notes for concepts used in the project.
6. When a milestone is done, refresh project lessons and link them from the
   library notes.

## Status values

- **Cookbook idea:** `seed`, `cooking`, `active`, `paused`, `done`
- **Library concept:** `draft`, `sourced`, `verified`
- **Project lesson:** `unread`, `read`, `verified`
