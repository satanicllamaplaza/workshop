---
title: ReaScript Lifecycle and Defer Loop
area: software/reaper
status: sourced
related: [command_bridge, immediate_mode_ui, audio_accessors]
sources: ["REAPER ReaScript documentation", "Geoffrey Francis, The REAPER User Guide"]
---

# ReaScript Lifecycle and Defer Loop

## Plain-language definition

A ReaScript is a Lua script run by REAPER. For a long-running tool, the script
runs one main chunk, sets up state/window, then repeatedly reschedules a loop
function with `reaper.defer()` until the user closes it.

## What it is / why it exists

REAPER can load scripts from its Action List. A script invocation runs as a Lua
chunk; short actions finish and return. A tool with a floating window, live
analysis, and command polling must stay alive across many REAPER UI cycles. Since
Lua scripts do not own a native event loop, `reaper.defer(fn)` asks REAPER to
call `fn` again on a later cycle.

Each Action List entry is a separate script execution context. Sharing state
between shortcuts and a main window requires a host-provided bridge (for example
ExtState), not shared Lua memory.

## How it works

### Startup

Typical long-running ReaScript structure:

1. Define constants and local state.
2. Load settings / initialize variables.
3. Optionally scan current selection or prepare data.
4. Open a `gfx` window with `gfx.init` (if UI).
5. Define `main_loop`.
6. Call `main_loop()` once to start; it reschedules itself.

Top-level code runs once; functions are closures over script-local variables
(see [Scope and Closures in Lua](../lua/scoping_and_closures.md)).

### Main loop

Each pass typically:

1. Check whether the window/user asked to close (`gfx.getchar() < 0`).
2. Refresh heartbeat/status so external senders know the script is alive.
3. Poll/update state (selection, commands, timers).
4. Handle input.
5. Draw/update UI.
6. Call `reaper.defer(main_loop)` to continue.

Forgetting the final `defer` call ends the script after one frame. Deferring
unconditionally after close must be avoided; the close branch returns without
deferring.

### Blocking versus incremental work

`defer` runs on REAPER's main Lua/UI thread. A long loop inside one pass blocks
window redraws and incoming events until it returns. Long work should therefore
be:

- bounded (size limits, chunking across frames), or
- given periodic heartbeats so external liveness checks don't expire.

There are no threads in the standard ReaScript Lua environment. Background-style
responsiveness comes from keeping per-frame work small and spreading work across
`defer` passes.

### Separate action scripts

Action List shortcuts that need to affect the main tool are loaded as separate
scripts. They start, do a small amount of work (check liveness, write a command),
and exit. The main loop polls for commands and executes them on its own state.
This is the command bridge pattern.

### Shutdown

On close, clean up:

- save persistent settings;
- clear running/heartbeat/command flags owned by the script;
- destroy any resources (audio accessors);
- call `gfx.quit()`;
- return without scheduling `defer`.

## Key details / values / failure signatures

- **One-shot vs long-running:** every Action List script starts as a fresh
  chunk; only the main loop persists via `defer`.
- **Separate memory:** two scripts cannot share Lua locals; use ExtState or
  another host mechanism.
- **`gfx.getchar()`:** returns character/key events and a negative value when the
  window closes; poll it in the main loop.
- **Blocking:** heavy per-frame work freezes the window and delays command
  processing.
- **Cleanup:** exit path must clear state so stale commands/flags do not linger.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Window flashes and disappears | Main loop did not call `reaper.defer(main_loop)` |
| Window unresponsive during long operation | Heavy synchronous loop inside one defer pass |
| Shortcut script cannot see main script state | Separate Lua contexts; needs host bridge |
| Old command executes next run | Shutdown/startup did not clear transient command state |
| Accessor/handle leak | Shutdown/error path did not release resources |

## Related concepts

- [Command Bridges, Heartbeats, and Deduplication](../engineering/command_bridge.md) —
  communication pattern between separate scripts and the main loop.
- [Immediate-Mode GUI](../engineering/immediate_mode_ui.md) — per-frame UI
  model that fits the `defer` loop.
- [REAPER Audio Accessors](audio_accessors.md) — host resource managed within the
  script lifecycle.

## Sources



- REAPER ReaScript documentation
- Geoffrey Francis, The REAPER User Guide

## Used in

### PaceMaker

- [PaceMaker 02 — REAPER Data Model and ReaScript Basics](../../../laboratory/coding/reaper/PaceMaker/lessons/02_reaper_data_model_and_rescript_basics.md)
  — top-level script execution and deferred main-loop structure.
- [PaceMaker 10 — Building the Floating UI with gfx](../../../laboratory/coding/reaper/PaceMaker/lessons/10_floating_ui_with_gfx.md)
  — main loop input/draw/defer lifecycle and shutdown cleanup.
- [PaceMaker 11 — Action List Bridge, Packaging, and Testing](../../../laboratory/coding/reaper/PaceMaker/lessons/11_action_list_bridge_and_testing.md)
  — separate Action List scripts and startup/exit ExtState cleanup.
