---
title: REAPER Media Items and Takes
area: software/reaper
status: sourced
related: [transactional_edits, rescript_lifecycle]
sources: ["REAPER ReaScript documentation", "Geoffrey Francis, The REAPER User Guide"]
---

# REAPER Media Items and Takes

## Plain-language definition

In REAPER, a **media item** is a clip placed on a track with a project-timeline
position and length. Each item contains one or more **takes**, which refer to
media sources and carry source-relative properties such as offset and playback
rate.

## What it is / why it exists

REAPER separates the timeline arrangement from the underlying media:

- The item controls where and how long the clip appears in the project.
- Takes hold alternative sources for the same visible item (for example multiple
  recorded passes) and their source-relative mapping.

This separation is powerful: moving an item does not change its source offset;
trimming the start must adjust both item position and take source offset; and
switching the active take changes which audio plays without moving the item.

Scripts editing items need to understand both layers and validate pointer/object
existence because the user can modify the project while a script is running.

## How it works

### Key properties

| Property | Level | Meaning |
| --- | --- | --- |
| `D_POSITION` | item | Start time on the project timeline (seconds) |
| `D_LENGTH` | item | Length on the timeline (seconds) |
| `D_FADEINLEN`, `D_FADEOUTLEN` | item | Fade lengths in seconds |
| `D_STARTOFFS` | take | Offset into the take's source media |
| `D_PLAYRATE` | take | Playback speed ratio between timeline and source |
| `B_REVERSE` | take | Reversed playback flag |

Items are enumerated per track with `CountTrackMediaItems` /
`GetTrackMediaItem`, or selected globally with `CountSelectedMediaItems` /
`GetSelectedMediaItem`. The active take is retrieved with `GetActiveTake(item)`;
all takes are iterated with `CountTakes` / `GetTake`.

### Source mapping and edits

For a take playing at rate `r`, a timeline trim of `Δt` consumes source material
`Δt × r`. Therefore trimming the item start by `trim_start` requires:

```text
D_POSITION += trim_start
D_STARTOFFS += trim_start * D_PLAYRATE   (for every take)
D_LENGTH   -= trim_start + trim_end
```

Trimming only the end changes `D_LENGTH` without moving the item or changing
source start offsets (assuming no other changes). Unsupported configurations
(reversed takes, stretch markers, MIDI takes) have additional semantics and
should be refused or handled explicitly by scripts.

### Splitting, deleting, moving

- `SplitMediaItem(item, position)` splits an item at a project-timeline position
  and returns the new right-hand item; the original remains the left piece.
- `DeleteTrackMediaItem(track, item)` removes an item.
- `SetMediaItemInfo_Value(item, "D_POSITION", pos)` moves a retained piece.
- Selection snapshot/restore helps preserve the user's selection around
  multi-piece edits.

Splitting all boundaries before moving pieces lets all coordinates stay in the
original item's coordinate system until the final positioning pass.

### Pointer validity and undo

REAPER object references are host pointers; users can delete objects at any
time. `ValidatePtr2(0, ptr, "MediaItem*")` checks that a pointer still refers to
a valid item of the expected type. Re-validate before edits and after acquiring
multiple references.

Group multi-step changes inside `Undo_BeginBlock2(0)` / `Undo_EndBlock2(...)` so
the user sees one undo action. `PreventUIRefresh(1)` / `(-1)` reduces flicker
during the grouped change, and `UpdateArrange()` refreshes the arrangement after
edits.

## Key details / values / failure signatures

- **Timeline vs source time:** `D_POSITION`/`D_LENGTH` are project time;
  `D_STARTOFFS` is source time.
- **Playrate:** always scale start-trim offsets by `D_PLAYRATE`.
- **All takes:** trim start must update every take's offset, not only the active
  take.
- **Stretch markers/reverse:** check `GetTakeNumStretchMarkers` and `B_REVERSE`
  and refuse if your edit logic does not support them.
- **One undo point:** begin/end undo blocks around the whole logical edit; close
  the block even when an error occurs.
- **Pointer validation:** check before destructive calls; selection and active
  take can change between frames.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Audio shifts inside item after trim | `D_STARTOFFS` not adjusted with trim start |
| Trimmed audio is wrong amount for speed-changed take | Missing playrate multiplier |
| Inactive take misaligned after trim | Only active take's offset updated |
| Edit affects wrong/vanished item | Stale pointer or selection not re-validated |
| Undo history has several steps for one action | Multiple undo blocks or block not closed |

## Related concepts

- [Transactional Edits and Undo Rollback](../engineering/transactional_edits.md) —
  grouping item/take changes and rolling back on failure.
- [ReaScript Lifecycle and Defer Loop](rescript_lifecycle.md) — how a script
  keeps running and re-checks project state between frames.

## Sources



- REAPER ReaScript documentation
- Geoffrey Francis, The REAPER User Guide

## Used in

### PaceMaker

- [PaceMaker 02 — REAPER Data Model and ReaScript Basics](../../../laboratory/coding/reaper/PaceMaker/lessons/02_reaper_data_model_and_rescript_basics.md)
  — item/take properties, selection, pointer validation, and item-relative
  analysis offsets.
- [PaceMaker 07 — Trim Clip Edges Safely](../../../laboratory/coding/reaper/PaceMaker/lessons/07_trim_clip_edges_safely.md)
  — position, length, take start offsets, playrate, fades, and unsupported take
  checks.
- [PaceMaker 08 — Cut & Scoot: Splitting, Deleting, and Reflowing](../../../laboratory/coding/reaper/PaceMaker/lessons/08_cut_and_scoot.md)
  — split at boundaries, delete gap segments, reposition pieces, and restore
  selection.
