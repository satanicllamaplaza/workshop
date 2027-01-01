---
title: Color Spaces and LUTs in Image Processing
area: imaging
status: sourced
related: [image_formats, non_destructive_editing]
sources: ["OpenCV documentation — Changing Colorspaces", "Charles Poynton, Digital Video and HD: Algorithms and Interfaces, 2nd ed.", "International Telecommunication Union, ITU-R BT.601"]
---

# Color Spaces and LUTs in Image Processing

## Plain-language definition

A color space is a way of representing color as numbers. Common examples are
RGB/RGBA for display, BGR in some libraries, HSV for hue/saturation/brightness
operations, and luminance-based grayscale. A lookup table (LUT) is a fast way
to map every input channel value to a new value.

## What it is / why it exists

Different operations are easier in different representations:

- **RGB** maps directly to display primaries and is natural for channel gains,
  tints, and color matrices.
- **HSV** separates hue from saturation/value, making hue rotation and
  saturation scaling intuitive.
- **Grayscale/luminance** reduces color to perceived lightness for monochrome
  effects, thresholding, and luminance blends.
- **LUTs** replace repeated per-pixel formulas (gamma, curves, tone maps) with a
  256-entry array for 8-bit channels, making them fast and consistent.

Confusing channel order or color space is one of the most common image-editing
bugs (for example, red and blue swaps).

## How it works

### Channel order and ranges

An 8-bit color image has three channels with values 0–255. Libraries differ in
memory order: many camera/display APIs use RGB, while OpenCV uses **BGR**
(channel 0 = blue, 1 = green, 2 = red). Operations must address the intended
channel. Normalized floating-point images use 0.0–1.0 per channel and require
clamping before conversion back to 8-bit.

### RGB ⇄ HSV and luminance

HSV conversion separates color into:

- **Hue (H):** angle/position around the color wheel (OpenCV 8-bit uses 0–179
  for 0–360°).
- **Saturation (S):** color intensity.
- **Value (V):** brightness.

Scaling S or rotating H while preserving V gives saturation and hue operations.
Grayscale conversion computes a weighted sum of channels approximating human
brightness perception; Rec.601 luma is commonly
`Y = 0.299 R + 0.587 G + 0.114 B`. Rec.709 is used for HD content. Blending a
color image toward luminance gives partial grayscale/sepia/duotone effects.

### Lookup tables

For an 8-bit single-channel operation, build a 256-entry table:

```text
lut[i] = clamp(f(i / 255.0) * 255)
```

Then apply it to every channel/pixel. Gamma correction is a classic example:
`out = (in/255)^(1/gamma) * 255`. LUTs are fast and deterministic; the curve can
be applied per channel or to luminance.

### Tone and color operations

- **Channel gain:** multiply one channel (red/green/blue) by a factor.
- **Brightness/contrast:** output = input × contrast + offset around mid-gray.
- **Exposure:** multiply by a power-of-two gain (`2^stops`).
- **Temperature/tint:** warm/cool and green/magenta shifts, often implemented as
  per-channel tweaks or color matrices.
- **Hue/saturation:** convert to HSV, adjust, convert back.
- **Blending modes:** grayscale/sepia/duotone/split-tone blend a target color
  mapping with the original using a strength percentage.

## Key details / values / failure signatures

- **BGR vs RGB:** OpenCV loading/display uses BGR; verify channel indexes before
  adjusting red/blue.
- **8-bit vs float:** `cv::Mat` operations may saturate to 0–255; intermediate
  math in float/double avoids repeated quantization.
- **HSV hue wrap:** hue is circular; rotate modulo the hue range before
  converting back.
- **LUT domain:** a 256-entry LUT is valid for 8-bit channels; use direct math or
  larger/float tables for higher bit depth.
- **Luminance coefficients:** Rec.601 vs Rec.709 changes grayscale contrast;
  document which one an effect uses.
- **Clamping:** gain/offset operations can exceed range; saturating casts clamp
  without wrap.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Blue and red controls swapped | RGB/BGR channel order mismatch |
| Colors band or posterize | Repeated 8-bit quantization or wrong scaling |
| Hue rotation jumps or wraps oddly | Hue range/wrap handled incorrectly |
| Grayscale looks too dark/bright | Rec.601 vs Rec.709 coefficients or wrong weights |
| Gamma produces harsh shadows | Applying formula without proper normalization |

## Related concepts

- [Image Formats and Compression](image_formats.md) — how channel data is
  stored and encoded in files.
- [Non-Destructive Editing](non_destructive_editing.md) — storing color
  operations as parameters applied during render.

## Sources

- OpenCV documentation — Changing Colorspaces.
- Charles Poynton, *Digital Video and HD: Algorithms and Interfaces*, 2nd ed.
- ITU-R BT.601: Studio encoding parameters of digital television.

## Used in

### DeadPixel

- [DeadPixel 02 — Filter Stack Data Model](../../laboratory/coding/lomo_labs/deadpixel/lessons/02_filter_stack_data_model.md)
  — per-filter parameter structs for RGB gains, saturation, hue, gamma, and
  luminance-based effects.
- [DeadPixel 03 — Non-Destructive Rendering Pipeline](../../laboratory/coding/lomo_labs/deadpixel/lessons/03_non_destructive_rendering_pipeline.md)
  — BGR channel mapping, HSV operations, luminance blends, and byte LUTs for
  gamma.
