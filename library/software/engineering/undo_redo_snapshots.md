---
title: Undo/Redo with Snapshots
area: software/engineering
status: sourced
related: [transactional_edits, value_semantics, state_invalidation]
sources: ["Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides, Design Patterns: Elements of Reusable Object-Oriented Software", "Apple Human Interface Guidelines — Undo and Redo", "Alan Cooper, Robert Reimann, David Cronin, and Christopher Noessel, About Face: The Essentials of Interaction Design, 4th ed."]
---

# Undo/Redo with Snapshots

## Plain-language definition

Snapshot-based undo stores copies of the editable document state at checkpoints.
Undo swaps the current state with the previous snapshot and moves the current
state onto a redo stack; redo reverses that exchange. The snapshot is usually
small metadata rather than heavy data like pixels.

## What it is / why it exists

Users expect `u` and `Ctrl-R` to reverse and replay actions without thinking
about implementation. There are two classic implementations:

- **Command pattern:** each action stores an inverse operation (`do`/`undo`).
- **Memento/snapshot pattern:** save full document state at checkpoints and
  restore it.

Snapshots are simpler and less error-prone for state that is small and easy to
copy (filter stacks, parameter structs, transforms). They avoid writing and
testing an inverse for every operation. For large data (image buffers, huge
documents), snapshots may be too expensive or need sharing/copy-on-write.

## How it works

### History stacks

Maintain two stacks of snapshots:

```text
undo_ : [past states]     newest at back
redo_ : [future states]   newest at back
```

- **Checkpoint:** push a copy of current state onto `undo_`; clear `redo_`.
- **Undo:** if `undo_` non-empty, push current state onto `redo_`, pop the top
  `undo_` snapshot, and restore it.
- **Redo:** if `redo_` non-empty, push current state onto `undo_`, pop the top
  `redo_` snapshot, and restore it.

Any new edit after undo clears redo (`checkpoint()` clears the future branch),
matching standard editor behavior.

### Coalescing continuous actions

Rapid adjustments (holding an arrow key, dragging a slider) should become one
undo step rather than dozens. A simple heuristic stores an "adjust run" flag
and the target item index:

- first adjustment to an item: checkpoint, then mark the run active;
- further adjustments to the same item: modify without checkpointing;
- selection change, structural action, or undo/redo: end the run.

This works without timers/key-up events, though it can merge separate
adjustments if the user does not move selection between them.

### Explicit transactions/sessions

Modal edits (crop, drag, text edit) should be one step and cancel cleanly. A
session API:

1. **Begin:** checkpoint current state and save a backup.
2. **Update:** modify live state without additional checkpoints.
3. **Commit:** keep the checkpoint if something changed.
4. **Cancel:** restore backup and pop the speculative checkpoint if unchanged or
   canceled.

This separates interactive preview updates from history granularity.

### What belongs in a snapshot

Snapshot only the **editable document state** that must be undoable. Keep
transient state out:

- selection/cursor, clipboard/yank register, hover/preview bypass, active
  tool/mode.

If transient state were in history, undo would unexpectedly move the cursor or
clear a clipboard. Selection may need clamping after restoring a differently
sized state, but not full restoration.

## Key details / values / failure signatures

- **Copy vs share:** snapshots must be independent; shared mutable references
  make undo states alias each other.
- **Value/move semantics:** copying current state into a stack and moving a
  popped snapshot back avoids unnecessary copies (see C++ value semantics).
- **Clear redo on new edit:** otherwise redo could branch history incorrectly.
- **Snapshot scope:** excluding heavy pixel/audio buffers avoids memory blowup;
  re-render from the immutable source instead.
- **UI-only fields embedded in entries:** a presentation flag stored inside a
  snapshotted item (for example fold state) will be copied by snapshots even if
  toggling it does not checkpoint. Accept this coupling intentionally, or keep
  such state in a separate map keyed by item.
- **Multi-parameter selection:** when an item has several editable fields, track
  the selected parameter separately from the item index; parameter moves should
  break adjustment coalescing and clamp against each item's field count.
- **Coalescing edge cases:** leaving an adjust run active across unrelated
  actions can merge unrelated edits; end it in every structural operation and
  on folding/selection changes.
- **Selection clamping:** after restore, clamp item index and parameter index to
  restored sizes; don't assume old selection/parameter indices are valid.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Several undos needed for one slider drag | No coalescing/transaction around continuous edits |
| Undo changes cursor/clipboard unexpectedly | Transient state included in snapshots |
| Redo unavailable after a new edit | Expected: new checkpoint cleared redo; if unexpected, checkpoint missing |
| Unrelated edits collapse into one undo | Adjust run not ended on selection/structural action |
| Cancel leaves an empty undo step | Speculative checkpoint not removed on cancel/no-op |
| Memory grows fast per undo | Large buffers copied into snapshots instead of metadata |

## Related concepts

- [Transactional Edits and Undo Rollback](transactional_edits.md) — grouping
  multi-step host edits and rolling back on failure.
- [Value Semantics in C++](../cpp/value_semantics.md) — value-owned snapshots,
  copies, and moves.
- [State Invalidation and Stale-Data Guards](state_invalidation.md) — clamping
  and validating restored state after history changes.

## Sources

- Erich Gamma et al., *Design Patterns: Elements of Reusable Object-Oriented
  Software* (Memento, Command).
- Apple Human Interface Guidelines — Undo and Redo.
- Alan Cooper et al., *About Face: The Essentials of Interaction Design*, 4th
  ed.

## Used in

### DeadPixel

- [DeadPixel 05 — Editor State, Undo/Redo, and Controls](../../../laboratory/coding/lomo_labs/deadpixel/lessons/05_editor_state_undo_and_controls.md)
  — filter-stack/transform snapshots, multi-parameter selection, fold-state
  coupling, redo clearing, adjustment-run coalescing, text-edit checkpoints, crop
  transform sessions, and transient-state exclusions.
