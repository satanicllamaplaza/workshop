---
title: Immediate-Mode GUI
area: software/engineering
status: sourced
related: [lvgl, eez_studio, gfx_ui, ncurses]
sources: ["Casey Muratori, Immediate-Mode Graphical User Interfaces (2005)", "Dear ImGui documentation (ocornut/imgui)", "LVGL 8.4 documentation"]
---

# Immediate-Mode GUI

## Plain-language definition

An immediate-mode GUI redraws the entire interface from current application
state on every frame. Instead of creating persistent button/slider objects,
code draws controls where they belong now and checks whether the mouse or
keyboard is interacting with them in that same pass.

## What it is / why it exists

Traditional **retained-mode** toolkits keep a tree of widget objects with
callbacks, styles, and lifetimes. That is convenient for large forms and
accessibility/theming, but managing widget state separately from application
state can lead to synchronization bugs: updating a slider value from code may
need a setter that triggers or suppresses callbacks.

Immediate-mode UIs invert the model: application variables are the single source
of truth; the UI is a function of state. Each frame:

1. Read input events (mouse position, buttons, keys).
2. Update application state if a control was interacted with.
3. Draw every visible control from current state.
4. Present the frame and schedule another.

This is common in game tools, debug overlays, audio software, and scripted host
UIs. It works well for small, custom interfaces with dynamic availability and
custom drawing (waveforms, graphs, meters).

## How it works

### State lives in application variables

A slider's value is a normal variable (`threshold_db`, `volume`). It is not a
property hidden inside a widget object. Clicking/dragging the slider modifies the
variable; drawing reads it. Display and behavior cannot diverge because both use
the same variable.

Temporary interaction state — which slider is being dragged, whether the mouse
was down last frame, which text field has focus, the text-entry buffer — lives
in small variables owned by the UI loop, not in widget objects.

### Layout and hit-testing

A layout function computes rectangles from window size and style constants.
Drawing uses those rectangles; input handling tests pointer coordinates against
the same rectangles. Sharing layout between draw and interaction is essential so
clickable areas match visual controls.

Mouse press detection usually compares current button state with previous frame
state: a click is a transition from up to down, not merely "button is down".
Holding and dragging update a continuous control until release.

### Dynamic enablement

Because controls are drawn from current state each frame, disabling a button is
just a condition: draw it in a disabled style and ignore clicks when invalid.
The same condition can gate keyboard commands, keeping UI and commands
consistent.

### Text input

Immediate-mode script UIs often have no native text field widget. A minimal text
field needs:

- focus state (which field is active);
- an edit buffer initialized from the current value;
- character input events (digits, Backspace, Enter, Escape);
- rules for commit when focus changes or the user clicks elsewhere;
- validation and clamping on commit.

### Frame loop and redraw rate

The host calls the UI function repeatedly (on a timer, after input, or every
frame). The UI must be cheap enough to redraw at that rate. Expensive work
(analysis, file reads) should happen on state changes or be scheduled outside
the draw path; otherwise the interface stutters.

### Custom drawing

Drawing primitives (rectangles, lines, text) allow custom visualizations such as
waveforms, graphs, and overlays directly from data. This is a major advantage
over stock widgets when the domain visualization is custom.

## Key details / values / failure signatures

- **Retained vs immediate:** retained mode stores widget objects and callbacks;
  immediate mode stores application state and redraws. Some toolkits mix both
  (retained widgets with immediate-style custom draw).
- **Shared layout:** compute control rectangles once per frame and reuse them for
  draw and hit-test to avoid mismatched click targets.
- **Edge detection:** compare mouse button state to previous frame so a held
  button does not trigger a click every frame.
- **Focus commits:** text fields need clear commit/cancel behavior when focus
  leaves; prevent edits from being lost or applied twice.
- **Don't do heavy work in draw:** analysis or I/O inside drawing blocks the loop.
- **Scaling/DPI:** coordinate systems may need scaling; check host units.
- **Accessibility:** immediate-mode custom controls usually lack built-in
  accessibility; for complex apps a retained toolkit may be better.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Button fires every frame while held | Click detected from current button state only |
| Click area does not match drawn button | Layout and hit-testing computed separately |
| Slider value snaps back | Two state copies or UI redraw using stale local value |
| Typed input lost | Focus loss does not commit buffer |
| UI stutters during analysis | Expensive work performed inside draw loop |

## Related concepts

- [LVGL](../lvgl.md) — retained widget toolkit for embedded displays; contrast
  with immediate-mode drawing.
- [EEZ Studio](../eez_studio.md) — visual designer that generates retained LVGL
  UI code, another contrast in UI architecture.
- [REAPER gfx UI](../reaper/gfx_ui.md) — host-specific immediate-mode API and
  loop used by PaceMaker.
- [ncurses](../terminal/ncurses.md) — terminal UI library that manages windows,
  color pairs, and screen state rather than a pixel/widget framework.

## Sources



- Casey Muratori, Immediate-Mode Graphical User Interfaces (2005)
- Dear ImGui documentation (ocornut/imgui)
- LVGL 8.4 documentation

## Used in

### PaceMaker

- [PaceMaker 10 — Building the Floating UI with gfx](../../../laboratory/coding/reaper/PaceMaker/lessons/10_floating_ui_with_gfx.md)
  — per-frame layout, drawing, hit-testing, sliders, buttons, and text fields.
- [PaceMaker 06 — Selection Tracking, Stale-State Guards, and Action Availability](../../../laboratory/coding/reaper/PaceMaker/lessons/06_selection_tracking_and_action_availability.md)
  — deriving button enablement from current state every frame.
