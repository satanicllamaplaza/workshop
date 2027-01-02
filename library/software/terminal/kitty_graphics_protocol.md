---
title: Kitty Graphics Protocol
area: software/terminal
status: sourced
related: [ncurses, image_formats]
sources: ["Kitty documentation — Graphics protocol", "WezTerm documentation — Kitty Image Protocol", "Ghostty documentation — Kitty graphics protocol"]
---

# Kitty Graphics Protocol

## Plain-language definition

The Kitty graphics protocol is a terminal escape-sequence protocol for displaying
images in supporting terminals. An application encodes image data (commonly PNG
or raw RGBA), base64-encodes it, and sends it in chunks via `ESC_G ... ESC\`
sequences that specify format, action, placement size, and chunk continuation.

## What it is / why it exists

Terminals traditionally display text cells only. Kitty introduced an escape
protocol that lets command-line programs draw real images — previews, plots,
icons, diagrams — inside the terminal without switching to a graphical toolkit.
Other terminals (WezTerm, Ghostty, and others) implement compatible subsets, so
a TUI can show images while continuing to use ncurses/ANSI for text.

## How it works

### Escape sequence structure

A Kitty graphics command begins with `ESC _ G` (`\033_G`) and ends with `ESC \`
(`\033\\`). Control key/value pairs come before `;`, followed by payload
(base64 data). A common transmit-and-display command uses:

```text
ESC_G f=100,a=T,q=2,C=1,c=<cols>,r=<rows>; <base64-chunk> ESC\
```

- `f=100` — payload format is PNG (other formats: raw RGB/RGBA, zlib).
- `a=T` — action: transmit data and display it.
- `q=2` — suppress terminal responses (quiet).
- `C=1` — do not move the cursor after placement.
- `c`, `r` — display width/height in terminal cells (aspect can be adjusted).
- `m=1` — more chunks follow; `m=0` (or omitted) — final chunk.

Large images are split into chunks (for example 4096 base64 characters) because
terminal input/escape buffers are bounded. Only the first chunk carries the full
placement parameters; subsequent chunks with `m=1`/`m=0` continue the payload.

### Deletion and placement

Images can be deleted with a command such as `ESC_Ga=d,d=A ESC\` (delete all
placements with the specified ID/action). Applications often delete previous
placements before drawing a new image so repeated redraws don't stack stale
images. Placements can also carry IDs and z-index/placement options for more
advanced layouts.

### Interaction with terminal UI libraries

Raw Kitty escapes bypass ncurses's screen model. Cursor handling is critical:

- Position the cursor using the UI/text library and refresh first.
- Emit Kitty output with cursor movement disabled (`C=1`) so the text library's
  tracked cursor remains correct.
- Flush output and let the text library redraw text/borders afterward.
- Delete/replace images when the pane resizes so old placements don't linger.

Terminal graphics support and exact feature sets vary; unsupported terminals
will ignore the escapes or display nothing. Applications should degrade
gracefully to text-only UI.

## Key details / values / failure signatures

- **PNG is convenient:** terminals handle decoding/resizing; terminal cell
  geometry still determines displayed aspect unless you compute it.
- **Chunking:** base64 chunking with `m=1` on all but the last chunk; keep chunk
  size within safe terminal limits (4096 is a common choice).
- **Cursor flag:** `C=1` is essential when combining with cursor-tracking text
  libraries; otherwise images move the cursor and corrupt subsequent drawing.
- **Quiet mode:** `q=2` avoids response traffic; use `q=1`/responses only when
  you need acknowledgement/feature detection.
- **Cell aspect:** terminal cells are usually taller than wide; square images
  need roughly two columns per row unless the terminal scales by cell size.
- **Cleanup:** delete placements on exit/resize to avoid ghost images over text.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| No image appears | Terminal lacks protocol support or wrong format/action |
| Image appears then text is garbled | Cursor moved by image placement (`C=1` missing or not synced) |
| Only part of image displays | Chunking/continuation flags wrong or payload too large |
| Old image remains/overlaps | Previous placement not deleted before redraw |
| Image stretched/squashed | Cell/display dimensions/aspect not accounted for |
| Response garbage in terminal | `q` not set to suppress protocol responses |

## Related concepts

- [ncurses (Terminal UI Library)](ncurses.md) — text panes and key handling used
  alongside Kitty image output.
- [Image Formats and Compression](../../imaging/image_formats.md) — PNG/encoding
  choices for image payloads.

## Sources

- Kitty documentation — Graphics protocol.
- WezTerm documentation — Kitty Image Protocol.
- Ghostty documentation — Kitty graphics protocol.

## Used in

### DeadPixel

- [DeadPixel 07 — Ncurses UI and Kitty Graphics](../../../laboratory/coding/lomo_labs/deadpixel/lessons/07_ncurses_ui_and_kitty_graphics.md)
  — base64 PNG transport, chunked `ESC_G` commands, deletion/placement,
  embedded logo preview in the preview pane, and cursor-safe preview rendering
  with ncurses.
- [DeadPixel 03 — Non-Destructive Rendering Pipeline](../../../laboratory/coding/lomo_labs/deadpixel/lessons/03_non_destructive_rendering_pipeline.md)
  — preview render encoded as PNG bytes for Kitty transport.
