---
title: Testing Destructive Operations
area: software/engineering
status: sourced
related: [transactional_edits, state_invalidation, settings_persistence]
sources: ["Kent Beck, Test-Driven Development: By Example", "ISTQB Certified Tester Foundation Level Syllabus", "Microsoft Learn — Unit testing best practices"]
---

# Testing Destructive Operations

## Plain-language definition

Destructive operations are actions that modify or delete user data. Testing them
means verifying not only that they produce the intended result, but also that
they fail safely, undo cleanly, and never leave partial or corrupted state.

## What it is / why it exists

Ordinary feature tests check "does the happy path work?" For destructive tools,
the cost of a bug is high: a bad cut can destroy audio, a bad edit can corrupt a
project, and a failed undo can leave data unrecoverable. Testing must cover:

- expected output on normal inputs;
- boundary and edge-case inputs;
- refusal of invalid/unsupported inputs;
- one-step undo and redo;
- rollback after failures midway through an edit;
- validation that stale state cannot trigger edits on the wrong target.

A destructive tool is trustworthy only if its failure behavior is designed and
tested, not just its success path.

## How it works

### Use copies first

Test on duplicated items, copies of projects, or generated fixtures. The undo
system is a safety net, not a test environment. Keep source media untouched
while exploring edge cases.

### Invariants

Define properties that must hold before and after any operation:

- unaffected items retain their position, selection, and properties;
- surviving pieces cover the intended source ranges with correct offsets;
- one user action creates one undo point;
- undo restores the exact previous state;
- failed operations leave either no change or a fully rolled-back state;
- analysis is cleared or refreshed when its target changes.

Test invariants across operations and edge cases, not just one expected output.

### Failure injection and rollback tests

For operations spanning several steps, force or simulate failures (unsupported
input, invalid handle, setter returning false, read error) and confirm the
rollback path restores old values and reports clearly. In script environments
without easy dependency injection, you can test by using inputs that trigger
known rejection paths (MIDI takes, reversed takes, stretch markers, items over a
length limit) and by reviewing each failure branch.

### Edge-case checklist

- empty selection, multiple selection, invalid/MIDI/unsupported input;
- minimum/maximum size and length limits;
- values just above and below thresholds;
- zero-length or very short pieces after editing;
- overlapping/colliding items;
- repeated operations, rapid selection changes;
- save/restart behavior for persisted settings;
- undo/redo after each operation, including after an edit's automatic rescan.

### Manual acceptance checklist

For host-integrated tools, maintain a short checklist covering installation,
shortcuts, UI state, and safety messages. It complements automated tests (which
may not exist for script-host APIs) and makes regressions quick to catch.

## Key details / values / failure signatures

- **One undo point test:** perform edit, undo once, confirm all effects gone.
- **Rollback test:** trigger failure mid-operation, confirm restored state and
  clear message.
- **Stale-state test:** change selection/target between analysis and action;
  confirm refusal or refresh, not wrong edit.
- **Bounds tests:** exactly at max length/threshold; unsupported formats;
  completely quiet/loud input.
- **Persistence tests:** edit setting, save, restart, verify loaded value and
  clamp behavior on bad stored data.
- **Non-destructive analysis tests:** verify previews/analysis never mutate
  media.

Common failure signatures in untested tools:

| Symptom | Likely cause |
| --- | --- |
| Edit works once, then corrupts project | Mutation not idempotent or stale state reused |
| Undo takes several presses | Multiple undo blocks per action |
| Crash leaves project half-edited | No rollback/failure handling |
| Short clips cause invalid fades/bounds | Edge cases never tested |
| Settings lost or invalid after restart | No persistence/validation test |
| Shortcut edits wrong clip | No stale-target validation test |

## Related concepts

- [Transactional Edits and Undo Rollback](transactional_edits.md) — the
  implementation pattern these tests verify.
- [State Invalidation and Stale-Data Guards](state_invalidation.md) — guarding
  against edits on changed targets.
- [Settings Persistence and Validation](settings_persistence.md) — restart and
  clamp behavior to include in test checklists.

## Sources



- Kent Beck, Test-Driven Development: By Example
- ISTQB Certified Tester Foundation Level Syllabus
- Microsoft Learn — Unit testing best practices

## Used in

### PaceMaker

- [PaceMaker 11 — Action List Bridge, Packaging, and Testing](../../../laboratory/coding/reaper/PaceMaker/lessons/11_action_list_bridge_and_testing.md)
  — duplicate-item testing, 60-second limit, shortcut checks, undo/rollback, and
  regression checklist.
- [PaceMaker 07 — Trim Clip Edges Safely](../../../laboratory/coding/reaper/PaceMaker/lessons/07_trim_clip_edges_safely.md)
  — rejection cases and rollback behavior to verify.
- [PaceMaker 08 — Cut & Scoot: Splitting, Deleting, and Reflowing](../../../laboratory/coding/reaper/PaceMaker/lessons/08_cut_and_scoot.md)
  — one-undo-point and partial-edit rollback tests.
