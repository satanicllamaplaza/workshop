---
title: Audio Region Detection
area: audio
status: sourced
related: [rms, dbfs, windowing, boundary_refinement]
sources: ["Audacity Manual — Silence Finder and Label Sounds", "FFmpeg Filters Documentation — silencedetect", "Steven W. Smith, The Scientist and Engineer's Guide to Digital Signal Processing"]
---

# Audio Region Detection

## Plain-language definition

Audio region detection means finding spans of audio that share a property — for
example, quiet passages or active speech — by measuring the signal in short
windows and grouping consecutive windows that match a condition.

## What it is / why it exists

Audio editors, noise gates, subtitle aligners, and speech-tightening tools often
need to know "where are the quiet parts?" or "where does a note start and stop?"
before acting. Doing that from raw samples is noisy and expensive; doing it from
window-level measurements reduces the problem to thresholding a list of numbers
and grouping the results into intervals.

In dialogue editing, quiet-region detection identifies pauses and room tone at
clip edges or between phrases so they can be trimmed or compressed while
preserving speech, breaths, and natural rhythm.

## How it works

### 1. Measure fixed windows

Compute a scalar per window (commonly RMS dBFS; peak or other features are also
possible). Each window has an offset, duration, and measurement value.

### 2. Threshold the measurements

Compare each window against a threshold:

```text
quiet if measurement <= threshold
loud  otherwise
```

The threshold should match the measurement type: RMS dBFS threshold for RMS
dBFS windows, peak threshold for peak windows.

### 3. Group consecutive windows into runs

Walk the measurements:

- when a quiet window starts a run, remember its start offset;
- extend the run's end for each consecutive quiet window;
- when a loud window appears (or the clip ends), finish the run.

A minimum duration filter drops runs too short to be meaningful (for example,
250 ms) so brief pauses or individual quiet cycles are not treated as gaps.

### 4. Classify by position

Decide whether a run is internal or touches the clip boundary:

- **Edge region:** starts at or ends at the absolute clip boundary. Use it for
  trimming the clip start/end.
- **Internal region:** fully inside the clip. Use it for cutting or compressing
  internal gaps.

Keeping these separate avoids ambiguous behavior when a margin is zero and lets
edge trimming ignore a minimum length intended for internal cuts.

### 5. Shrink with a safety margin

Audio boundaries are not perfectly sharp. A quiet run may contain a breath tail
or reverb, and the first loud window may overlap a quiet one. Move each region
boundary inward by a margin (duration-based) to leave some safety room. If the
region is too short after shrinking, discard it.

### 6. Refine boundaries (optional)

Window-level boundaries have limited resolution. A local search can examine
short windows around each boundary and move the cut to a quieter point inside a
search band. This is a refinement stage on top of the run detector, not part of
the basic grouping algorithm.

## Key details / values / failure signatures

- **Threshold units:** match threshold to measured value (dBFS RMS, linear RMS,
  peak). Mixing them causes obvious over/under-detection.
- **Minimum duration:** prevents tiny gaps from becoming cuts; apply it to the
  raw run before or after margins depending on intended semantics.
- **Edge tolerance:** use a small epsilon for floating-point times when testing
  whether a region touches the clip boundary.
- **Margin vs minimum duration:** they are independent controls. Margins trim
  inward for safety; minimum duration filters candidates by length.
- **Separate edge/internal lists:** avoids accidentally deleting audio at a clip's
  absolute start/end during internal-gap edits.
- **Partial/rough boundaries:** boundary refinement can improve cuts but should
  fall back to the nominal boundary if its read fails.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Gaps missed | Threshold too low, minimum duration too long, or windows too short |
| Speech mistakenly cut | Threshold too high or margin too small |
| Tiny gaps appearing everywhere | Minimum duration too short or noise near threshold |
| Edge silence not detected | Edge regions excluded from internal list or threshold wrong |
| Regions vanish when margins change | Safe region collapsed (margin larger than half the run) |

## Related concepts

- [RMS Audio Level](rms.md) — typical per-window measurement for quiet detection.
- [dBFS](dbfs.md) — decibel scale used for thresholds and levels.
- [Analysis Windows](windowing.md) — window length and alignment determine
  region resolution.
- [Boundary Refinement](boundary_refinement.md) — refining nominal boundaries
  using short local windows.

## Sources



- Audacity Manual — Silence Finder and Label Sounds
- FFmpeg Filters Documentation — silencedetect
- Steven W. Smith, The Scientist and Engineer's Guide to Digital Signal Processing

## Used in

### PaceMaker

- [PaceMaker 04 — Quiet Region Detection and Edge Trim Math](../../laboratory/coding/reaper/PaceMaker/lessons/04_quiet_region_detection_and_edge_trim_math.md)
  — thresholds, minimum-length filter, edge vs internal classification, and
  transition margins.
- [PaceMaker 03 — Reading Audio: Accessors and RMS Windows](../../laboratory/coding/reaper/PaceMaker/lessons/03_reading_audio_accessors_and_rms_windows.md)
  — the window measurements that feed region detection.
