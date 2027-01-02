---
title: ncurses (Terminal UI Library)
area: software/terminal
status: sourced
related: [kitty_graphics_protocol, immediate_mode_ui]
sources: ["NCURSES Programming HOWTO (The Linux Documentation Project)", "ncurses manual pages (invisible-island.net)", "X/Open Curses Reference"]
---

# ncurses (Terminal UI Library)

## Plain-language definition

ncurses (new curses) is a library for building text-based terminal interfaces.
It manages terminal capabilities, windows, cursor movement, colors, keyboard
input, and redrawing so an application can draw panes, borders, menus, and
forms instead of hand-writing raw escape sequences.

## What it is / why it exists

Terminals differ in escape sequences, color support, key codes, and resize
behavior. ncurses hides those differences behind a screen model:

- **windows** (`WINDOW*`) are rectangular drawing surfaces;
- APIs write text at `(row, column)` inside a window and refresh it;
- color pairs map foreground/background color IDs;
- input functions decode function keys, arrows, resize events, and characters;
- `initscr`/`endwin` manage terminal modes and restore state on exit.

It is widely used for terminal editors, monitors, installers, and games.
Separate add-ons (menu, form, panel libraries) provide higher-level widgets;
many applications just use windows and manual layout.

## How it works

### Initialization and teardown

`initscr()` enters curses mode and clears/initializes the screen; `cbreak()` or
`raw()`, `noecho()`, `keypad(stdscr, TRUE)` configure input; `curs_set(0)` hides
the cursor; `start_color()` enables color pairs. `endwin()` restores the
terminal before exit or temporary shell commands. An unexpected exit without
`endwin()` can leave the terminal in a broken display/input mode.

### Windows, coordinates, and drawing

Coordinates are `(y, x)` = `(row, column)` from the window's top-left.
`newwin(rows, cols, begin_y, begin_x)` creates a window; `box(win, 0, 0)` draws
a border; `mvwaddstr`/`mvwprintw` write clipped/truncated text;
`werase`/`wrefresh` clear and paint. `getmaxyx(win, y, x)` gets current
dimensions. Pane layouts are computed from terminal dimensions and redrawn on
resize (`KEY_RESIZE` or `SIGWINCH` handling).

### Colors and attributes

`init_pair(pair_id, fg, bg)` defines a foreground/background pair from color
indexes (0–255 with `init_extended_pair`/`use_default_colors` or classic
8/16 colors depending on terminal/API). `wattron(win, COLOR_PAIR(id))` applies
it; `A_BOLD`, `A_REVERSE`, `A_DIM` add attributes. Terminal palette entries
depend on the user's terminal configuration, so named index themes look
different across terminals.

### Input model

`getch()`/`wgetch()` read decoded keys. In keypad mode arrow/function keys
arrive as `KEY_*` constants; printable characters arrive as their char codes.
Applications usually implement a small state machine (normal mode, modal
pickers, prompts) and map keys to actions. Resize events report `KEY_RESIZE`;
calling `resizeterm`/`endwin`+refresh or recalculating windows keeps layout
valid.

### Combining with other terminal output

If an application writes raw escape sequences (for example terminal image
protocols) alongside ncurses, cursor position and screen state can diverge.
The safe pattern is: let ncurses position the cursor and refresh first, emit raw
output that does not move the cursor (or account for movement), and notify
ncurses/redraw afterward. Mix carefully; ncurses tracks its own screen model,
not arbitrary external output.

## Key details / values / failure signatures

- **Always call `endwin()`** on normal exit and error paths; clean up windows and
  restore terminal modes.
- **`getmaxyx` after resize:** pane dimensions can become too small; enforce a
  minimum and show a message rather than drawing negative sizes.
- **Colors:** not all terminals support color/256 colors; check
  `has_colors()`/`COLOR_PAIRS` and fall back to attributes.
- **Text clipping:** drawing long strings can wrap or overwrite borders; use
  width limits or helper functions.
- **Refresh cost:** batch drawing in a window then `wrefresh`; avoid refreshing
  after every character.
- **UTF-8 and cell width:** byte length is not terminal column width; clip text by
  display cells/columns and avoid splitting multibyte sequences or wide glyphs.
- **Icon fonts:** optional Nerd Font glyphs need a patched font configured in the
  terminal; provide plain-text/ASCII fallbacks when icons are disabled or render
  poorly.
- **Input decoding:** call `keypad(win, TRUE)` for arrow/function keys; handle
  `ERR`/`KEY_RESIZE`.
- **Signal/exit safety:** handle signals/quit paths so terminal restoration runs.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Terminal garbled after exit/crash | `endwin()` not called or terminal left raw |
| Arrow keys appear as escape sequences | `keypad` not enabled |
| Colors wrong/absent | Theme indexes vs terminal palette, no color init/fallback |
| Drawing overlaps borders or flickers | Missing clipping/erase/refresh batching |
| Crash/negative size on small terminal | Layout not clamped to minimum dimensions |
| Cursor/state corrupted after raw output | Mixing escape sequences without syncing ncurses cursor model |

## Related concepts

- [Kitty Graphics Protocol](kitty_graphics_protocol.md) — raw image escape
  sequences often combined with ncurses text interfaces.
- [Immediate-Mode GUI](../engineering/immediate_mode_ui.md) — alternative UI
  architecture where the screen is drawn from state each frame.

## Sources

- NCURSES Programming HOWTO (The Linux Documentation Project).
- ncurses manual pages (`invisible-island.net`).
- X/Open Curses Reference.

## Used in

### DeadPixel

- [DeadPixel 07 — Ncurses UI and Kitty Graphics](../../../laboratory/coding/lomo_labs/deadpixel/lessons/07_ncurses_ui_and_kitty_graphics.md)
  — four-pane ncurses layout, single/multi-parameter and folded rows, UTF-8
  column clipping, optional Nerd Font icons, modal/prompt key handling, resize
  handling, and cursor-safe interaction with Kitty output.
