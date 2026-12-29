---
title: REAPER gfx Window and Immediate UI
area: software/reaper
status: sourced
related: [immediate_mode_ui, rescript_lifecycle]
sources: ["REAPER ReaScript documentation", "Geoffrey Francis, The REAPER User Guide"]
---

# REAPER gfx Window and Immediate UI

## Plain-language definition

`gfx` is REAPER's Lua graphics API for opening a script window and drawing
directly to it. A script calls `gfx.init`, draws shapes/text each pass, reads
mouse and keyboard input from `gfx` variables/functions, and updates the window
with `gfx.update`.

## What it is / why it exists

REAPER scripts need custom floating UIs without an external GUI toolkit. The
`gfx` API provides a minimal immediate-mode drawing surface:

- open/close a window;
- draw rectangles, lines, circles, and text;
- set colors/fonts;
- query window size, mouse position/buttons, and keyboard characters;
- update the displayed frame.

Because there are no persistent widgets, scripts define their own layout and
interaction logic. This is flexible for audio tools that need custom
visualizations (waveforms, meters, graphs) but means layout/hit-testing/input
handling are the script's responsibility.

## How it works

### Initialization and frame drawing

```lua
gfx.init(title, width, height, dock_state)
-- each frame:
gfx.set(...)          -- color
gfx.rect(x, y, w, h, fill)
gfx.line(x1, y1, x2, y2)
gfx.x, gfx.y = px, py
gfx.drawstr(text)
gfx.update()
```

Drawing happens in a back buffer; `gfx.update()` presents it. Typical scripts
draw only when needed or every frame via `reaper.defer`. Layout is computed
from `gfx.w`, `gfx.h` each frame to respond to resizing.

### Input

- **Mouse:** `gfx.mouse_x`, `gfx.mouse_y`, `gfx.mouse_cap`. Button bits are
  tested on the capture value (left button is the usual low bit). Compare with
  the previous frame's capture to detect a fresh press vs a held button. This is
  essential for sliders (drag while held) and buttons (act on press edge).
- **Keyboard:** `gfx.getchar()` returns characters (and key codes for special
  keys) or negative values when the window is closed. It is commonly called once
  per frame. Because it consumes/returns one event per call, text entry can
  handle digits/backspace/enter/escape directly.
- **Window size:** `gfx.w`, `gfx.h`; enforce minimum usable dimensions if layout
  math depends on them.

### Immediate-mode structure

There are no button objects to keep in sync. The script stores application
state (`threshold`, `active_slider`, `focus`) and draws/controls from it. A
layout function computes rectangles once per frame; the same rectangles are used
for drawing and hit-testing. Disabled controls are drawn differently and ignore
clicks.

### Close and cleanup

A negative `gfx.getchar()` means the window is closing. The script should save
settings, clear transient host state, clean up resources, call `gfx.quit()`, and
return without scheduling another `defer`.

## Key details / values / failure signatures

- **No retained widgets:** every control is your own drawing + hit-testing.
- **Mouse capture bits:** test against `previous_mouse_cap` for edge detection;
  otherwise a held button fires every frame.
- **Keyboard consumption:** call `gfx.getchar()` once per frame and route the
  character to the active text field.
- **Layout sharing:** compute layout once and pass it to both draw and input
  handlers to avoid mismatched hit targets.
- **Back buffer:** draw then `gfx.update()`; forgetting update leaves the window
  blank or stale.
- **Resizing:** clamp minimum size and recompute layout from `gfx.w/gfx.h` every
  frame.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Window stays blank | Drawing without `gfx.update()` or `gfx.init` failed |
| Button repeats every frame while held | Comparing current mouse state instead of press edge |
| Clicks hit wrong control | Layout used in draw differs from hit-test layout |
| Typed text ignored | `gfx.getchar()` not polled or focus state missing |
| Window redraw stutters | Heavy synchronous analysis inside draw loop |

## Related concepts

- [Immediate-Mode GUI](../engineering/immediate_mode_ui.md) — the general UI
  architecture that `gfx` uses.
- [ReaScript Lifecycle and Defer Loop](rescript_lifecycle.md) — how the frame
  loop is scheduled and shut down.

## Sources



- REAPER ReaScript documentation
- Geoffrey Francis, The REAPER User Guide

## Used in

### PaceMaker

- [PaceMaker 10 — Building the Floating UI with gfx](../../../laboratory/coding/reaper/PaceMaker/lessons/10_floating_ui_with_gfx.md)
  — window init, layout, drawing sliders/buttons/waveform, hit-testing, mouse
  edge detection, and keyboard text fields.
