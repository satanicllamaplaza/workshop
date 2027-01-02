---
title: Text Rendering in Images and Vector Fonts
area: imaging
status: sourced
related: [color_spaces, non_destructive_editing]
sources: ["OpenCV documentation — Drawing Functions (putText and Hershey fonts)", "Donald E. Knuth, The METAFONTbook", "Adobe Systems, PostScript Language Reference, 3rd edition"]
---

# Text Rendering in Images and Vector Fonts

## Plain-language definition

Text rendering draws glyphs (characters) onto an image or screen at a chosen
position, size, and color. A **vector or stroke font** defines each glyph as
lines/curves scaled to any size; a **bitmap font** stores fixed pixel shapes per
size. OpenCV's built-in Hershey fonts are stroke fonts drawn with `cv::putText`.

## What it is / why it exists

Images often need labels, captions, watermarks, or UI text. Text rendering needs
more than a string:

- font selection and glyph shapes;
- size/scale and position/anchoring;
- color, anti-aliasing, and transparency;
- clipping to bounds and handling unsupported characters.

Stroke fonts are compact (glyph strokes generated from constants/geometry, no
font file bundled) and scale cleanly; bitmap fonts are exact at their designed
size but pixelated when scaled. Image editors typically expose text as an
overlay operation with size/position/color parameters so it remains
non-destructive and re-renderable.

## How it works

### Glyph shapes and fonts

- **Bitmap fonts:** fixed grid of pixels per glyph; fast, pixel-exact, poor at
  arbitrary scaling and multiple weights.
- **Outline/stroke fonts:** glyphs described by curves/line segments; scalable,
  antialiased, may need a shaping/layout library for complex scripts and kerning.
- **Hershey fonts (OpenCV):** built-in stroke font families exposed as
  `cv::HersheyFonts` constants (simple, plain, duplex, complex, triplex, script,
  etc.), with an italic flag; `cv::putText` draws them directly into a `cv::Mat`.

### Placement, scale, and color

`cv::putText(img, text, org, fontFace, fontScale, color, thickness, lineType,
bottomLeftOrigin)` places the text with an anchor point (default baseline at
bottom-left) and scales glyphs by `fontScale`. To position by percentage of an
image, multiply image width/height by fractional coordinates and choose an
anchor alignment so text stays inside the frame. Size may be relative to image
height so preview/export scale consistently.

Color is an OpenCV `Scalar` in BGR order (optionally with alpha when drawing or
compositing separately). Color-picker parameters such as hue/saturation/shade
(HSL) can be converted to BGR before drawing. Anti-aliasing (`LINE_AA`) improves
edges at small sizes.

### Layering and filters

Text drawn directly onto the working image becomes part of that image for later
operations. In an ordered filter stack:

- Filters applied **before** text affect the underlying image/text backdrop;
  text color/placement are chosen over that result.
- Filters applied **after** text also affect the text (blur, color shifts,
  glitch, border, etc.).

That ordering is a design choice and should be visible in UI/recipes. Keeping
text parameters in edit state (not baked pixels) preserves non-destructive
editing.

### Character coverage and escaping

Simple stroke fonts typically cover printable ASCII/Latin-1, not arbitrary
Unicode, complex shaping, or emoji. Validate or reject unsupported input rather
than silently drawing missing glyphs. Serialize text safely in config/recipe
files using quoting/escaping for spaces, quotes, and backslashes.

## Key details / values / failure signatures

- **Coordinates:** OpenCV origin/baseline semantics; y increases downward. Check
  where the anchor places the glyph box when positioning by edge/center.
- **Scale:** `fontScale` multiplies the font's base size; relative image sizing
  should account for preview vs full-resolution dimensions.
- **Color channel order:** OpenCV colors are BGR, not RGB.
- **Clipping:** text can draw outside the image; clamp/measure text size
  (`cv::getTextSize`) if centering or keeping inside bounds.
- **Thickness/antialiasing:** too small/thin text becomes illegible after
  downsampling; antialiasing helps unless a pixel-art look is desired.
- **Unsupported characters:** validate printable ASCII/known glyph coverage;
  ensure non-empty text if empty labels make no sense.
- **Quoting/escaping:** spaces and special characters in text must survive file
  formats; define `\"`/`\\` rules for line-based formats.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Text off-center or clipped | Wrong anchor/baseline math or missing size measurement |
| Color wrong | RGB/BGR channel swap or HSL conversion bug |
| Text overlaps image edge on rotate/border | Placement computed before dimension-changing filters |
| Preview vs export size mismatch | Font size defined in pixels instead of relative units |
| Missing/mangled characters | Unicode not supported by stroke font or input validator |
| Recipe fails to load text | Unquoted spaces/quotes or missing escape handling |

## Related concepts

- [Color Spaces and LUTs](color_spaces.md) — BGR/RGB color handling and HSL/HSV
  conversion for text color.
- [Non-Destructive Editing](non_destructive_editing.md) — storing text
  parameters in edit state and re-rendering instead of baking pixels.

## Sources

- OpenCV documentation — Drawing Functions (`putText`, Hershey fonts).
- Donald E. Knuth, *The METAFONTbook*.
- Adobe Systems, *PostScript Language Reference*, 3rd edition.

## Used in

### DeadPixel

- [DeadPixel 03 — Non-Destructive Rendering Pipeline](../../laboratory/coding/lomo_labs/deadpixel/lessons/03_non_destructive_rendering_pipeline.md)
  — `apply_text()` uses OpenCV Hershey fonts and HSL-derived BGR color in the
  ordered filter stack.
- [DeadPixel 07 — Ncurses UI and Kitty Graphics](../../laboratory/coding/lomo_labs/deadpixel/lessons/07_ncurses_ui_and_kitty_graphics.md)
  — text-entry prompt and global font/icon UI interactions.
- [DeadPixel 09 — Themes, Icons, and Persistent Settings](../../laboratory/coding/lomo_labs/deadpixel/lessons/09_themes_and_persistent_settings.md)
  — global font style persisted in the settings file.
- [DeadPixel 11 — Text Rendering and Built-in Hershey Fonts](../../laboratory/coding/lomo_labs/deadpixel/lessons/11_text_rendering_and_fonts.md)
  — Text filter data model, Hershey family mapping, placement/color parameters,
  prompt editing, and recipe quoting.
