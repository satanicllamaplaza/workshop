---
title: Convolution, Blur, and Sharpening
area: imaging
status: sourced
related: [color_spaces, non_destructive_editing]
sources: ["OpenCV documentation — Image Filtering", "Rafael C. Gonzalez and Richard E. Woods, Digital Image Processing, 4th ed.", "Steven W. Smith, The Scientist and Engineer's Guide to Digital Signal Processing"]
---

# Convolution, Blur, and Sharpening

## Plain-language definition

Convolution applies a small matrix (kernel) to each pixel and its neighbors to
produce a new pixel. Averaging kernels blur by smoothing differences; kernels
with a positive center and negative surroundings (or subtracting a blurred copy)
sharpen by emphasizing local contrast.

## What it is / why it exists

Blur softens noise/detail or creates depth and motion effects. Sharpening
enhances edges that compression or resampling softened. Both are spatial
filters: each output pixel depends on a neighborhood, which distinguishes them
from per-pixel operations like brightness or channel gain.

## How it works

### Convolution and correlation

For a kernel `K` centered at `(x, y)`:

```text
out(x, y) = Σ_i Σ_j K(i, j) × in(x - i, y - j)
```

Convolution flips the kernel; libraries often implement correlation (no flip),
which is identical for symmetric kernels like Gaussian/box blur. Border pixels
need padding: constant fill, replicate, reflect, or wrap. Kernel size/radius is
usually odd so it has a center.

### Blur families

- **Box blur:** equal-weight rectangle kernel; fast, simple, boxy
  characteristics; can be implemented with integral images.
- **Gaussian blur:** weighted bell-shaped kernel approximating a Gaussian;
  smooth, isotropic; OpenCV computes sigma and kernel internally when size is 0.
  Sigma controls spread; radius grows with sigma.
- **Motion blur:** directional 1-D kernel along one axis; simulates movement.
- **Radial/zoom blur:** samples along rays from/to a center; averages scaled
  copies for zoom effects.

Blur radius often scales with image size; for preview vs export consistency,
decide whether the effect is defined in pixels or relative to image dimensions.

### Sharpening

- **Unsharp mask:** `sharp = original + amount × (original − blurred)`; boosts
  local contrast using a blur as the low-frequency reference.
- **Laplacian/edge kernels:** emphasize second derivatives; noisier on flat
  areas.
- **Amount/radius/threshold:** increasing amount or radius can create halos
  and amplify noise; threshold avoids sharpening near-flat noise.

## Key details / values / failure signatures

- **Kernel normalization:** blur kernels should sum to 1 to preserve brightness;
  offset kernels sum to 0 for edge detection.
- **Border mode:** constant-zero padding darkens edges; replicate extends edge
  pixels.
- **Sigma vs kernel size:** Gaussian kernel size should cover roughly
  6σ; too small truncates the bell curve.
- **Separability:** Gaussian and box kernels are separable (horizontal then
  vertical) for speed.
- **Float vs 8-bit:** convolution can produce values outside 0–255; use saturating
  conversion/clamping.
- **Performance:** large kernels on large images are expensive; use downscaled
  previews for interaction and full resolution for export.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Image gets darker at edges after blur | Zero padding without replicate/border handling |
| Blur looks blocky or too sharp | Wrong interpolation/kernel or too-small radius |
| Sharpening halos/white fringes | Too large amount/radius or no threshold |
| Preview vs export blur differs | Radius defined in pixels but applied at different sizes |
| Color noise amplified | Sharpening applied without noise suppression/threshold |
| Slow preview while dragging slider | Recomputing large kernels at full resolution |

## Related concepts

- [Color Spaces and LUTs](color_spaces.md) — per-pixel operations that compose
  with spatial filters in an ordered stack.
- [Non-Destructive Editing](non_destructive_editing.md) — storing blur/sharpen
  parameters in the edit state and rendering on demand.

## Sources

- OpenCV documentation — Image Filtering.
- Rafael C. Gonzalez and Richard E. Woods, *Digital Image Processing*, 4th ed.
- Steven W. Smith, *The Scientist and Engineer's Guide to Digital Signal
  Processing*.

## Used in

### DeadPixel

- [DeadPixel 02 — Filter Stack Data Model](../../laboratory/coding/lomo_labs/deadpixel/lessons/02_filter_stack_data_model.md)
  — blur, box blur, motion blur, radial blur, and sharpen as variant filter
  parameter structs in an ordered stack.
- [DeadPixel 03 — Non-Destructive Rendering Pipeline](../../laboratory/coding/lomo_labs/deadpixel/lessons/03_non_destructive_rendering_pipeline.md)
  — kernel/neighborhood filters applied in stack order to a working image.
