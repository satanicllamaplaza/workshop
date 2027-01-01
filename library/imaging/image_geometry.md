---
title: Image Geometry and Affine Transforms
area: imaging
status: sourced
related: [non_destructive_editing, image_formats]
sources: ["OpenCV documentation — Geometric Image Transformations", "Richard Hartley and Andrew Zisserman, Multiple View Geometry in Computer Vision, 2nd ed.", "Rafael C. Gonzalez and Richard E. Woods, Digital Image Processing, 4th ed."]
---

# Image Geometry and Affine Transforms

## Plain-language definition

Image geometry operations move or remap pixels without changing their color:
cropping selects a sub-rectangle, rotating/flipping reorients the grid, and
affine transforms such as straightening map coordinates through a 2×3 matrix
(rotation, scale, translation, shear). Geometry usually changes image dimensions
or aspect ratio.

## What it is / why it exists

Photo editors need to crop, rotate, flip, and straighten images. These operations
differ from per-pixel color filters:

- they change width/height and pixel coordinates;
- they resample pixels (interpolation) when non-90° rotation/scaling occurs;
- they must decide what happens to exposed borders (black, replicate, crop);
- order matters (rotating then cropping differs from cropping then rotating).

Storing geometry as a compact transform struct keeps it undoable, previewable,
and independent from filter parameters.

## How it works

### Coordinate transforms

An affine transform maps output coordinates back to source coordinates:

```text
[x']   [a b tx] [x]
[y'] = [c d ty] [y]
[1 ]   [0 0 1 ] [1]
```

OpenCV represents this as a 2×3 matrix (`cv::Mat` 2×3 or `cv::Matx23d`).
`cv::getRotationMatrix2D(center, angle, scale)` builds a rotation/scale matrix
around a center; `cv::warpAffine` samples the source into an output image using
the inverse mapping and an interpolation mode (`INTER_NEAREST`, `INTER_LINEAR`,
`INTER_CUBIC`) and border mode (`BORDER_CONSTANT`, `BORDER_REPLICATE`, etc.).

### Discrete rotations and flips

90°/180°/270° rotations and horizontal/vertical flips are pixel permutations; no
interpolation is required. Libraries provide specialized calls (`cv::rotate`,
`cv::flip`) that are exact and fast. Normalize angles modulo 360 before
dispatching.

### Straightening and canvas expansion

Straightening rotates by an arbitrary angle around the image center. Rotating a
rectangle creates empty corners if the output canvas keeps the original size.
Two common choices:

- **Expand canvas:** compute the rotated bounding-box size and translate the
  center so the whole rotated image fits; corners are filled (or replicated).
- **Keep canvas:** crop/cover the result or allow border fill, losing corners.

Expansion plus later crop is a common photo-editor workflow.

### Normalized crop coordinates

Storing crop as normalized `x, y, w, h` (0..1) instead of pixels makes it
independent of preview scaling and output resolution. On render, multiply by
the transformed image dimensions, round, and clamp to valid bounds with at
least 1×1 size.

### Order of operations

A fixed pipeline (for example straighten → rotate → flip → crop) is easier to
reason about than arbitrary interleavings. If geometry is combined with a
filter stack, applying geometry before pixel filters keeps filter kernels/vignettes
relative to the final framing.

## Key details / values / failure signatures

- **Interpolation:** nearest is fast/blocky; linear is a good default; cubic is
  sharper but can ring. Downscaling benefits from area resampling.
- **Border handling:** replicate avoids hard black edges during straighten;
  constant/transparent may be wanted for export.
- **Angle direction:** screen coordinates often have y pointing down, so
  positive mathematical rotation vs clockwise image rotation can be inverted;
  verify sign conventions.
- **Normalized crop:** clamp after transform changes; image dimensions may
  differ after rotation/straighten.
- **Aspect presets:** constrain width/height ratio in the coordinate space of
  the final orientation; update crop rectangle when orientation changes.
- **No irreversible overwrite:** geometry should be stored in edit state and
  applied at render time.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Corners cut off after rotate/straighten | Canvas not expanded for rotated bounds |
| Black wedges around straightened image | Border mode/translation not adjusted |
| Crop lands wrong after resize/rotate | Pixel-based crop not normalized or stale dimensions |
| Image appears mirrored/rotated wrong way | Flip axis or rotation sign convention |
| Aliased/blocky rotation | Nearest-neighbor interpolation or downscale without area filter |
| Crop rectangle extends outside image | Missing clamping to post-transform bounds |

## Related concepts

- [Non-Destructive Editing](non_destructive_editing.md) — storing transforms as
  editable state and applying them at render time.
- [Image Formats and Compression](image_formats.md) — final output dimensions and
  format after geometry is applied.

## Sources

- OpenCV documentation — Geometric Image Transformations.
- Richard Hartley and Andrew Zisserman, *Multiple View Geometry in Computer
  Vision*, 2nd ed.
- Rafael C. Gonzalez and Richard E. Woods, *Digital Image Processing*, 4th ed.

## Used in

### DeadPixel

- [DeadPixel 04 — Geometry and Crop Mode](../../laboratory/coding/lomo_labs/deadpixel/lessons/04_geometry_and_crop_mode.md)
  — normalized crop rectangle, straighten canvas expansion, 90° rotations,
  flips, fixed transform order, and aspect-constrained crop UI.
