---
title: EEZ Studio
area: software
status: sourced
related: [lvgl]
sources: ["EEZ Studio documentation", "LVGL 8.4 documentation"]
---

# EEZ Studio

## Plain-language definition

EEZ Studio is a visual design tool for embedded user interfaces. You lay out
screens, widgets, variables, and actions in a project file, and the tool
generates C code that runs with a graphics library such as
[LVGL](lvgl.md).

## What it is / why it exists

Hand-coding a multi-screen embedded GUI in C is repetitive and error-prone:
creating widgets, positioning them, styling them, wiring events, and keeping
the visual layout in sync with the code. A visual designer lets you see the
screens while editing and separates the UI design from the runtime logic.

It also creates a clear source-of-truth boundary. The project file records the
intended design; generated code is output. If the design needs to change, edit
the project and regenerate instead of patching generated files. Runtime
behavior that is awkward to express in the designer (dynamic ranges, navigation
glue, hardware input) lives in a hand-written bridge module.

## How it works

### Design, generate, compile

A typical workflow:

1. Create screens and widgets in EEZ Studio.
2. Define variables and actions for values and navigation.
3. Save the EEZ project file in the repository.
4. Export/generate C and header files into the firmware source tree.
5. Compile the generated files with the graphics library and application code.

Generated files usually contain screen construction functions, widget object
references, and action/variable hook stubs. They are build output: regenerating
overwrites manual edits.

### Variables, actions, and runtime bridge

The designer can bind widgets to variables and call actions when events occur.
On the firmware side, an application bridge supplies the runtime behavior:

- Sets valid ranges and initial values for widgets.
- Hides or adjusts widgets that the design cannot express at runtime.
- Implements action hooks (navigation, reset, selection) and variable
  getters/setters.
- Connects physical input (encoder, buttons) and diagnostic interfaces to the
  same actions.

Keeping this logic outside generated files lets the UI be redesigned and
regenerated without losing the bridge. It also lets the bridge override
designer artifacts such as leftover labels or stale slider ranges.

### Versioning and builds

The designer project should be committed alongside the firmware. Generated code
is usually committed too, so a build does not require running the designer.
Pin the graphics-library version and the designer's generated-code format
together; regenerating with a different version can change APIs or widget
behavior.

## Key details / values / failure signatures

- Keep one source of truth per concern: UI layout in the EEZ project, runtime
  glue in the hand-written bridge.
- Never hand-edit generated UI files; changes are lost on the next export.
- Check that widget ranges and defaults in the design match what the firmware
  expects, or override them in the bridge.
- Regenerate and commit the generated files when the design changes so the
  built firmware matches the project file.
- Generated code adds flash/RAM use; enable only the widgets and screens needed.
- Screen transitions and animations cause bursts of display redraws; consider
  their effect on display bandwidth and electrical noise.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| UI change disappears after rebuild | Generated code overwritten by a fresh export, or wrong source edited |
| Widget behaves differently from design | Runtime bridge overrides its range/visibility, or design and code are out of sync |
| Build breaks after regeneration | Graphics-library version changed or generated API differs |
| Action does nothing | Bridge hook not implemented or widget not bound to the action |
| UI uses too much RAM/flash | Too many widgets, fonts, or screens enabled |

## Related concepts

- [LVGL](lvgl.md) — the graphics library the generated UI runs on.
- [SPI](../electronics/protocols/spi.md) — the display connection that carries
  the rendered UI pixels.

## Sources



- EEZ Studio documentation
- LVGL 8.4 documentation

## Used in

### BridgeAble

- [BridgeAble 06 — UI, Controls, and Serial Console](../../laboratory/arduino/BridgeAble/lessons/06_ui_controls_and_serial.md)
  — EEZ background, generated UI treated as read-only, and runtime widget
  fixes.
- [BridgeAble 08 — Build, Flash, and Repository](../../laboratory/arduino/BridgeAble/lessons/08_build_flash_and_repo.md)
  — editing the EEZ project and exporting into the firmware tree.
- [BridgeAble docs/architecture.md](../../laboratory/arduino/BridgeAble/docs/architecture.md)
  — the UI bridge's role beside the generated screens.
