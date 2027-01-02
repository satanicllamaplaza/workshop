# Library

Deep, general reference notes on concepts, protocols, components, and
techniques. Each note should stand alone for someone who has never seen the
topic. Use [`templates/CONCEPT_NOTE_TEMPLATE_FOR_THE_LIBRARY.md`](../templates/CONCEPT_NOTE_TEMPLATE_FOR_THE_LIBRARY.md).

This index is maintained manually for now; no generated index files. Owner
workflow, statuses, tag management, and checklists: [`LLAMAS.md`](../LLAMAS.md).

Source rules: `sources` are external references only (no project lessons/doc/
code; project usage belongs in `Used in`). `draft` sources are optional;
`sourced` needs at least 2 independent external sources including 1 primary
source; `verified` means the owner checked the note. See
[`LLAMAS.md`](../LLAMAS.md) for the full standard.

## Electronics

### Protocols

- [I2S (Inter-IC Sound)](electronics/protocols/i2s.md) — synchronous digital
  audio bus: clocks, channel framing, and common format mistakes.
- [SPI (Serial Peripheral Interface)](electronics/protocols/spi.md) —
  clocked four-wire bus with chip selects, used for displays and memory.
- [I2C (Inter-Integrated Circuit)](electronics/protocols/i2c.md) — two-wire
  addressed control bus used to configure devices such as audio codecs.

### Components

- [SGTL5000 Audio Codec](electronics/components/sgtl5000.md) — stereo
  analog-to-digital/digital-to-analog codec with I2S audio and I2C control.
- [Rotary Encoder](electronics/components/rotary_encoder.md) — incremental
  knob with quadrature outputs and a push switch.

### Power

- [Common Ground in Mixed-Signal Systems](electronics/power/common_ground.md) —
  why circuits need a shared voltage reference and how return currents create
  audio noise.
- [Decoupling (Bypass and Bulk Capacitors)](electronics/power/decoupling.md) —
  local supply filtering for fast current pulses and mixed-signal noise.

## Audio

- [Gain Smoothing (Audio Parameter Ramping)](audio/gain_smoothing.md) — why
  abrupt gain changes click and how to ramp parameters cleanly.
- [Octave Divider (Sub-Octave Generation)](audio/octave_divider.md) — producing
  a half-frequency support voice from a monophonic input.
- [Root Mean Square (RMS) Audio Level](audio/rms.md) — average-energy level
  measurement over a span of samples.
- [dBFS (Decibels Relative to Full Scale)](audio/dbfs.md) — decibel scale for
  digital audio levels, peak vs RMS, and silence floors.
- [Analysis Windows in Audio Processing](audio/windowing.md) — fixed blocks and
  sliding windows for audio measurement.
- [Audio Fades and Crossfades](audio/fades.md) — smoothing cut boundaries and
  transitions to avoid clicks.
- [Audio Region Detection](audio/region_detection.md) — thresholding windowed
  measurements and grouping quiet spans.
- [Boundary Refinement](audio/boundary_refinement.md) — searching near a nominal
  boundary for a quieter cut point.

## Imaging

- [Non-Destructive Editing](imaging/non_destructive_editing.md) — immutable
  source, derived renders, ordered operations, and metadata snapshots.
- [Color Spaces and LUTs in Image Processing](imaging/color_spaces.md) — RGB vs
  BGR, HSV, luminance blends, gamma, and lookup tables.
- [Image Formats and Compression](imaging/image_formats.md) — lossless vs lossy
  formats, quality settings, alpha, and format tradeoffs.
- [Image Geometry and Affine Transforms](imaging/image_geometry.md) — crop,
  rotation, flips, straightening, interpolation, and normalized coordinates.
- [Convolution, Blur, and Sharpening](imaging/convolution_and_blur.md) — kernels,
  Gaussian/box/motion blur, border modes, and unsharp masking.
- [Text Rendering in Images and Vector Fonts](imaging/text_rendering.md) — stroke
  fonts, OpenCV Hershey text, placement/color, escaping, and layering.

## Software

### Embedded and UI

- [LVGL (Light and Versatile Graphics Library)](software/lvgl.md) — embedded
  widget toolkit, display flushing, and UI redraw tradeoffs.
- [EEZ Studio](software/eez_studio.md) — visual UI designer that exports LVGL
  code and keeps the design as source of truth.
- [Interrupts](software/interrupts.md) — event-driven execution, ISR rules, and
  sharing state with the main loop.
- [Debouncing](software/debouncing.md) — filtering mechanical contact bounce on
  switches and encoder contacts.
- [Quadrature Encoding](software/quadrature_encoding.md) — decoding A/B phase
  signals into direction and step counts.

### Engineering

- [Transactional Edits and Undo Rollback](software/engineering/transactional_edits.md) —
  grouping multi-step edits so they succeed or roll back together.
- [State Invalidation and Stale-Data Guards](software/engineering/state_invalidation.md) —
  cache signatures, invalidation, and pre-action validation.
- [Event Coalescing and Settle Delays](software/engineering/event_coalescing.md) —
  collapsing rapid events into one action on the latest state.
- [Settings Persistence and Validation](software/engineering/settings_persistence.md) —
  defaults, clamping, compatible keys, and save/load behavior.
- [Immediate-Mode GUI](software/engineering/immediate_mode_ui.md) — redrawing an
  interface from state each frame instead of retaining widgets.
- [Command Bridges, Heartbeats, and Deduplication](software/engineering/command_bridge.md) —
  sending commands between processes/scripts with liveness and unique messages.
- [Resource Lifecycle and Cleanup](software/engineering/resource_lifecycle.md) —
  acquire/use/release discipline on success and failure paths.
- [Testing Destructive Operations](software/engineering/testing_destructive_operations.md) —
  copies, invariants, undo/rollback, and edge-case checklists.
- [Undo/Redo with Snapshots](software/engineering/undo_redo_snapshots.md) —
  snapshot history, redo invalidation, adjust coalescing, and transform sessions.
- [Human-Readable Config and Recipe Formats](software/engineering/config_file_formats.md) —
  version headers, all-or-nothing parsing, validation, and round-tripping.

### Build Systems

- [The Build Process (Compile, Link, and Package)](software/build_systems/build_process.md) —
  source-to-artifact pipeline, build configurations, linking, and packaging.
- [CMake](software/build_systems/cmake.md) — build-system generator: targets,
  dependencies, configure/build/install, and CPack.
- [PlatformIO](software/build_systems/platformio.md) — embedded project
  configuration, toolchains, pinned libraries, and build/upload/monitor flow.

### Version Control

- [Git](software/version_control/git.md) — commits, branches, remotes, tags,
  and ignore rules.
- [GitHub Actions](software/version_control/github_actions.md) — event-triggered
  workflows, runners, matrices, artifacts, and permissions.
- [GitHub Releases](software/version_control/github_releases.md) — release
  tags, notes, downloadable assets, checksums, and publication flow.

### C++

- [std::variant and Sum Types in C++](software/cpp/std_variant.md) — type-safe
  unions, visitation, `if constexpr` dispatch, and metadata helpers.
- [Value Semantics, Copies, and Moves in C++](software/cpp/value_semantics.md) —
  independent value snapshots, copy vs move, and moved-from pitfalls.

### Terminal

- [ncurses (Terminal UI Library)](software/terminal/ncurses.md) — windows,
  coordinate layout, color pairs, modal input, and resize handling.
- [Kitty Graphics Protocol](software/terminal/kitty_graphics_protocol.md) —
  escape-sequence image transport, chunking, placement, and cursor safety.

### Lua

- [Tables in Lua](software/lua/tables.md) — arrays, records, maps, references,
  and iteration pitfalls.
- [Scope and Closures in Lua](software/lua/scoping_and_closures.md) — locals,
  upvalues, callbacks, and module patterns.
- [Error Handling with pcall in Lua](software/lua/error_handling.md) — protected
  calls, cleanup, rollback, and validation vs exceptions.

### REAPER

- [REAPER Media Items and Takes](software/reaper/media_items_and_takes.md) —
  timeline vs source model, take offsets, splitting, moving, and undo blocks.
- [ReaScript Lifecycle and Defer Loop](software/reaper/rescript_lifecycle.md) —
  script startup, deferred main loop, blocking constraints, and shutdown.
- [REAPER Audio Accessors](software/reaper/audio_accessors.md) — reading take
  samples by time range, requested format, failure handling, and cleanup.
- [REAPER gfx Window and Immediate UI](software/reaper/gfx_ui.md) — drawing,
  mouse/keyboard input, layout, and frame updates.
- [REAPER Action List and ExtState](software/reaper/action_list_and_extstate.md) —
  shortcut scripts, host key/value storage, heartbeats, and command polling.

## Adding a note

1. Copy `templates/CONCEPT_NOTE_TEMPLATE_FOR_THE_LIBRARY.md` into the matching area folder, naming it lowercase `snake_case` (`word_word.md`; no spaces, no hyphen separators).
2. Set `area:` in the frontmatter to mirror the folder path.
3. Add a link to the note under its area above.
4. Link to project lessons under `laboratory/` where the concept was used.
5. Add external sources only; update `status` per the source/owner rules in
   [`LLAMAS.md`](../LLAMAS.md).
