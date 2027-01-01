---
title: Image Formats and Compression
area: imaging
status: sourced
related: [color_spaces, non_destructive_editing]
sources: ["OpenCV documentation — Image file reading and writing (imgcodecs)", "W3C PNG (Portable Network Graphics) Specification, 3rd edition", "ISO/IEC 10918-1: JPEG standard", "Google WebP documentation — Compression techniques"]
---

# Image Formats and Compression

## Plain-language definition

An image file format defines how pixels and metadata are stored on disk. Some
formats are **lossless** (PNG, BMP, TIFF) and preserve exact pixel values; some
are **lossy** (JPEG, WebP lossy) and discard information to save space, with a
quality setting controlling the tradeoff.

## What it is / why it exists

Raw pixel buffers are large: a 4000×3000 RGB image is ~36 MB uncompressed. Image
formats add:

- **compression** — lossless predictions/filters or frequency-domain lossy
  compression;
- **container metadata** — dimensions, color model, orientation/EXIF, ICC,
  alpha, DPI;
- **compatibility** — browser/editor/device support.

Choosing a format is a tradeoff among file size, visual fidelity, transparency,
bit depth, metadata, and support in target software.

## How it works

### Lossless formats

- **PNG:** lossless compression for 8/16-bit RGB/gray/palette with alpha;
  excellent for screenshots, UI, line art, and images with sharp edges. Good
  compression on flat colors; large photographic files.
- **TIFF:** flexible container, often lossless/uncompressed or with lossless
  compression; common in print/scanning/professional pipelines; large files.
- **BMP:** simple uncompressed bitmap; predictable but huge; mainly legacy.

### Lossy formats

- **JPEG:** discrete cosine transform + quantization; excellent for natural
  photos, no alpha, 8-bit; quality 1–100 trades file size against artifacts
  (blocking, ringing, smearing) especially at low values. Repeated re-encoding
  degrades quality.
- **WebP:** supports lossy and lossless modes and alpha; often smaller than JPEG
  for web delivery; lossy quality parameter trades size vs artifacts.

### Decoding, encoding, and settings

Libraries such as OpenCV's `imgcodecs` expose `imread`/`imwrite` and format
options. For JPEG/WebP, quality parameters affect encoding; lossless formats
ignore quality. Encoding happens on save; the in-memory image remains 8-bit BGR
pixels (possibly with alpha channels depending on load flags).

Decoding can lose information from the file's original color space or bit depth
if loaded into an 8-bit BGR buffer. Always check whether the chosen pipeline
needs alpha, high bit depth, or color profiles.

## Key details / values / failure signatures

- **Lossy = irreversible:** save a lossy file once from the edited master;
  repeated JPEG saves reduce quality.
- **Quality is format-specific:** JPEG/WebP quality 1–100 is not comparable
  across codecs; higher is larger and usually cleaner.
- **Alpha support:** PNG/WebP/TIFF support alpha; JPEG and BMP do not.
- **Bit depth:** 8-bit is typical; PNG/TIFF can store 16-bit; library loading
  flags determine whether extra bits are preserved or converted.
- **Color order/metadata:** OpenCV loads BGR by default; some APIs use RGB.
  Color profiles and EXIF orientation may be ignored unless explicitly handled.
- **File extensions are hints:** format is determined by encoder settings;
  validate extension matches intended format and check write success.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Blocks/ringing around edges | Low JPEG/WebP quality or repeated lossy saves |
| File much larger than expected | Lossless PNG for a photo or uncompressed BMP/TIFF |
| Transparency lost | Saving to JPEG/BMP or loading without alpha |
| Colors shifted after open | RGB/BGR mismatch or ignored color profile |
| Save fails silently | Unsupported extension, permissions, or invalid output path |
| Image orientation wrong | EXIF orientation not applied on load |

## Related concepts

- [Color Spaces and LUTs](color_spaces.md) — channel layout and color
  representation underlying image formats.
- [Non-Destructive Editing](non_destructive_editing.md) — keeping the original
  file untouched while exporting new outputs in chosen formats.

## Sources

- OpenCV documentation — Image file reading and writing (`imgcodecs`).
- W3C PNG Specification, 3rd edition.
- ISO/IEC 10918-1: JPEG standard.
- Google WebP documentation — Compression techniques.

## Used in

### DeadPixel

- [DeadPixel 03 — Non-Destructive Rendering Pipeline](../../laboratory/coding/lomo_labs/deadpixel/lessons/03_non_destructive_rendering_pipeline.md)
  — PNG preview encoding and full-resolution save with per-format quality
  handling.
- [DeadPixel 08 — Command Mode, Saving, and CLI](../../laboratory/coding/lomo_labs/deadpixel/lessons/08_command_mode_saving_and_cli.md)
  — PNG/JPEG/WebP/BMP/TIFF selection, quality prompts, extension validation,
  and overwrite safety.
