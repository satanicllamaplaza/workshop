---
title: Settings Persistence and Validation
area: software/engineering
status: sourced
related: [command_bridge, transactional_edits, config_file_formats]
sources: ["The Twelve-Factor App — III. Config", "REAPER ReaScript documentation", "Microsoft Learn — Options pattern in .NET"]
---

# Settings Persistence and Validation

## Plain-language definition

Settings persistence saves user preferences so they survive restarts. Validation
turns stored values into safe, in-range values before the application uses them,
falling back to defaults when data is missing or invalid.

## What it is / why it exists

Users expect a tool to remember thresholds, presets, layout choices, and other
configuration between sessions. Loading and saving values is simple, but data
can be missing, from an older version, hand-edited, corrupted, or out of range.
If code trusts stored values blindly, invalid settings can break analysis,
cause out-of-range UI math, or crash the program.

A persistence layer should provide:

- **Defaults:** defined values used when a key is absent.
- **Parsing:** converting stored strings/objects into expected types.
- **Validation/clamping:** ensuring numeric values fit allowed ranges.
- **Stable keys:** names that remain compatible across releases.
- **Versioning/migration:** a way to change schema without losing old settings.

## How it works

### Save and load

1. Define each setting with a name, type, default, and valid range.
2. At startup, read each key; if missing or unparsable, use the default.
3. Clamp or reject out-of-range values.
4. Materialize defaults by saving after load so the store reflects actual state.
5. On change, update in-memory state and save.

A small helper for numbers often checks `tonumber`, applies default if nil, then
clamps. Booleans need an explicit encoding (`"1"`/`"0"`) and tolerance for old or
unknown strings.

### Decoupling settings from storage

Business logic should work with typed in-memory variables; only the persistence
layer should know about text keys. That makes it easy to switch storage backends
(settings file, registry, host key/value store) and avoids repeating clamps
throughout the UI.

### Compatibility

Persistent storage outlives code versions. Keep key names and namespaces stable
when possible so users' existing settings continue to work. If the schema must
change:

- introduce a version key or migrate old keys;
- handle missing new keys with defaults;
- keep old keys readable or migrate once at load;
- do not reuse an old key for a different meaning.

If the host offers persistent and session-scoped storage, keep user settings
persistent and transient runtime state (locks, heartbeats, temporary commands)
non-persistent so stale runtime values never reappear after a crash/restart.

## Key details / values / failure signatures

- **Clamp all external input:** even values written by your own UI may be edited
  externally or be from older versions.
- **Explicit defaults:** define them in code, not implicitly via zero values.
- **Round integer settings:** floats stored/loaded as strings can accumulate
  rounding error; round where the UI expects integer milliseconds.
- **Save on meaningful change:** not on every mouse-move frame; save on commit,
  release, toggle, and close.
- **Atomic writes for files:** when using files, write to a temp file and rename
  to avoid truncated configs on crash. Host key/value stores often handle this
  for you.
- **Validate on load, not only on UI:** programmatic starts and tests may never
  touch the UI.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Setting resets to default after restart | Key name changed or save not called/persisted |
| Value goes out of range after loading old config | Missing clamp or migration |
| App crashes on corrupted settings | Blind parsing/using nil |
| Saving every frame causes disk churn | Save triggered on slider drag instead of release |
| Old command replays after restart | Transient runtime state stored persistently |

## Related concepts

- [Command Bridges and Heartbeats](command_bridge.md) — another host-storage use
  where transient keys should be separate from persistent settings.
- [Transactional Edits and Undo Rollback](transactional_edits.md) — user actions
  that combine state change and persistence should stay consistent.
- [Human-Readable Config and Recipe Formats](config_file_formats.md) — versioned
  text formats and all-or-nothing validation for user-editable files.

## Sources



- The Twelve-Factor App — III. Config
- REAPER ReaScript documentation
- Microsoft Learn — Options pattern in .NET

## Used in

### PaceMaker

- [PaceMaker 09 — Clip Spacing Presets and Persistent Settings](../../../laboratory/coding/reaper/PaceMaker/lessons/09_clip_spacing_and_persistent_settings.md)
  — ExtState keys, defaults, clamping on load, preset text-field commit, and
  saving on release/commit/close.
