---
title: REAPER Action List and ExtState
area: software/reaper
status: sourced
related: [command_bridge, settings_persistence, rescript_lifecycle]
sources: ["REAPER ReaScript documentation", "Geoffrey Francis, The REAPER User Guide"]
---

# REAPER Action List and ExtState

## Plain-language definition

REAPER's Action List holds commands and scripts that can be assigned keyboard
shortcuts. ExtState is a host key/value store scripts can use to share small
values between script runs and separate scripts; keys can be persistent across
REAPER sessions or session-only.

## What it is / why it exists

Each ReaScript is its own execution context. Two loaded scripts do not share Lua
globals, and a short shortcut script cannot directly call a function inside a
long-running UI script. ExtState provides a simple cross-script communication
and storage mechanism accessible with:

- `reaper.GetExtState(section, key)`
- `reaper.SetExtState(section, key, value, persistent)` — `persistent = true`
  survives REAPER restart; `false` is session-only.
- `reaper.DeleteExtState(section, key, persist)` optionally removes values.

Typical uses:

- **Persistent settings:** user preferences loaded at startup and saved on change.
- **Transient command bridge:** a shortcut script writes a command; the main
  script polls and clears/handles it.
- **Liveness heartbeat:** main script updates a recent timestamp; senders check
  freshness before trusting the main script is running.

## How it works

### Persistent settings storage

Settings keys are read at startup, converted from strings, validated/clamped,
and written back with `persistent = true` on meaningful changes/close. The
section/key names form a schema; keeping them stable preserves settings across
versions. Missing or invalid values fall back to defaults; transient runtime
state should use `persistent = false` so stale values never come back after a
crash/restart.

### Action List shortcut scripts

An Action List script can be as small as:

1. Read `running` and `heartbeat` from the shared section.
2. Check `reaper.time_precise() - heartbeat <= timeout` (and running flag).
   If not, show a message and return.
3. Append a unique timestamp/sequence to a command name.
4. Write it with `SetExtState(section, "command", message, false)`.

The timestamp makes repeated presses distinct; the receiver stores the last
message string so it processes each distinct message once.

### Main-script polling and dispatch

The long-running script polls the command key in its `defer` loop:

- ignore empty or already-handled messages;
- parse command name before separator;
- dispatch to the same validated handlers used by UI buttons;
- update heartbeat every frame and periodically during long work;
- clear stale command at startup and clear running/heartbeat/command on exit.

### Naming and lifecycle

Use one section name shared by all cooperating scripts (changing it breaks
existing shortcuts/settings unless migrated). Keep persistent settings keys
separate from transient command/heartbeat keys. Clear transient keys at startup
and shutdown. A receiver that crashes leaves stale heartbeat/command; heartbeat
timeout protects senders, startup clearing protects the next run.

## Key details / values / failure signatures

- **ExtState values are strings:** convert numbers with `tonumber` and clamp;
  booleans need explicit encoding (`"1"`/`"0"`).
- **Persistence flag:** settings persistent; commands/heartbeats typically not.
- **Heartbeat timeout:** choose longer than normal update interval; long
  blocking operations must refresh heartbeat periodically.
- **Unique command ID:** timestamp with enough precision or incrementing counter
  so same command repeated is a new message.
- **One source of truth:** shortcut handlers call main-script action handlers;
  no duplicated edit logic in shortcut files.
- **Action List loading:** each `.lua` shortcut file must be loaded as its own
  action and assigned a shortcut; main UI script must be running.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Shortcut warning "main script not running" | Heartbeat missing/stale or running flag unset |
| Same shortcut ignored on second press | Message string identical; no timestamp/sequence |
| Settings not remembered | Wrong persistence flag or section/key changed |
| Old command runs on launch | Transient command stored persistently or not cleared |
| Shortcut file edited but behavior unchanged | Editing wrong script or main script not restarted |

## Related concepts

- [Command Bridges, Heartbeats, and Deduplication](../engineering/command_bridge.md) —
  general pattern behind the Action List shortcut bridge.
- [Settings Persistence and Validation](../engineering/settings_persistence.md) —
  defaults, clamping, and schema compatibility for ExtState settings.
- [ReaScript Lifecycle and Defer Loop](rescript_lifecycle.md) — main-loop
  polling and separate script contexts.

## Sources



- REAPER ReaScript documentation
- Geoffrey Francis, The REAPER User Guide

## Used in

### PaceMaker

- [PaceMaker 09 — Clip Spacing Presets and Persistent Settings](../../../laboratory/coding/reaper/PaceMaker/lessons/09_clip_spacing_and_persistent_settings.md)
  — persistent ExtState settings keys, load/clamp/save behavior.
- [PaceMaker 11 — Action List Bridge, Packaging, and Testing](../../../laboratory/coding/reaper/PaceMaker/lessons/11_action_list_bridge_and_testing.md)
  — five shortcut scripts, heartbeat freshness, timestamped commands, polling
  and cleanup.
