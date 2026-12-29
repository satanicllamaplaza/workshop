---
title: Audio Fades and Crossfades
area: audio
status: sourced
related: [gain_smoothing, rms, transactional_edits]
sources: ["Udo Zölzer (ed.), DAFX: Digital Audio Effects, 2nd ed.", "Will Pirkle, Designing Audio Effect Plugins in C++, 2nd ed.", "Geoffrey Francis, The REAPER User Guide"]
---

# Audio Fades and Crossfades

## Plain-language definition

A fade is a gradual change in audio level over time: a fade-in rises from
silence, a fade-out falls to silence. A crossfade overlaps a fade-out of one
signal with a fade-in of another. Fades smooth transitions so cuts and edits do
not click or pop.

## What it is / why it exists

If audio is cut off at a nonzero sample value, the waveform jumps instantaneously
to zero (or to a different value). That discontinuity contains broadband energy
and is heard as a click. Repeating cuts at every edit boundary can add many
audible ticks. Fading the level to zero over a few milliseconds makes the
transition continuous enough to be inaudible.

Fades are used for:

- trimming or cutting audio at new boundaries;
- hiding edit seams between clips;
- preventing clicks when starting/stopping playback;
- crossfading between takes or scenes;
- shaping envelopes in music production.

## How it works

### Fade shape

A fade multiplies the signal by a gain curve `g(t)` that goes from 0 to 1
(fade-in) or from 1 to 0 (fade-out). Common shapes:

- **Linear:** constant slope in amplitude. Simple, but can sound slightly abrupt
  for long fades.
- **Equal-power:** uses a square-root or sine/cosine curve so two uncorrelated
  signals summed at the midpoint maintain constant power. Common for crossfades
  between different sources.
- **Exponential/logarithmic:** natural-sounding for volume in decibels, because
  human loudness perception is logarithmic.

A short edit fade of a few milliseconds to a few tens of milliseconds is usually
enough to suppress clicks. Long artistic fades use the same math but with much
longer durations and often shaped curves.

### Fades at edit boundaries

When an edit removes a middle gap and joins the surrounding audio, apply:

- a fade-out on the piece that ends before the cut;
- a fade-in on the piece that starts after the cut.

These fades apply only to the **newly created** boundaries, not to the original
clip's untouched start/end. In an item-based editor this means setting the
item's fade-in/fade-out length fields only on the affected segments.

Fade lengths are normally stored in seconds, while user controls are often in
milliseconds. Convert carefully. A fade cannot be longer than the audio available
to fade; a common safety rule is to clamp each fade to at most half of the
item/piece length so two fades on a short piece cannot overlap.

### Crossfades

A crossfade combines two signals over an overlap region:

```text
signal A: decreasing gain 1 → 0
signal B: increasing gain 0 → 1
output:   A * gainA + B * gainB
```

For uncorrelated audio, equal-power curves keep total perceived loudness roughly
constant around the midpoint. For correlated signals (such as two takes of the
same source), a linear crossfade avoids a loudness bump caused by summing
correlated content.

## Key details / values / failure signatures

- **Purpose:** avoid discontinuities at transitions, not to change overall
  loudness.
- **Typical edit fade lengths:** a few milliseconds to a few tens of
  milliseconds; longer fades become audible artistic choices.
- **Clamp rule:** fade duration should not exceed half the item/piece length;
  otherwise fades overlap or leave no unfaded audio.
- **Units:** item fade properties in REAPER and many editors are in seconds;
  UI settings are often in milliseconds.
- **Apply to the right side:** fading an untouched edge alters existing audio;
  fade only the new cut boundary.
- **No fade for zero-length pieces:** if a segment is shorter than the requested
  fade, clamping is mandatory.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Click at an edit point | Missing or too-short fade on a newly cut boundary |
| Fade sounds cut off or abrupt | Fade longer than the piece; clamped or overlapping |
| Overall level dips at join | Linear crossfade of uncorrelated audio instead of equal-power |
| Original audio dynamics changed | Fade applied to an untouched item boundary |
| Level jumps at join | Crossfade curves don't sum to constant power/amplitude |

## Related concepts

- [Gain Smoothing](gain_smoothing.md) — ramping a gain parameter over time to
  avoid clicks; fades are an audio-rate envelope version.
- [RMS Audio Level](rms.md) — level measurement used to decide where quiet
  regions begin/end before fading cut edges.
- [Transactional Edits](../software/engineering/transactional_edits.md) — fades
  applied together with position/length changes inside one edit transaction.

## Sources



- Udo Zölzer (ed.), DAFX: Digital Audio Effects, 2nd ed.
- Will Pirkle, Designing Audio Effect Plugins in C++, 2nd ed.
- Geoffrey Francis, The REAPER User Guide

## Used in

### PaceMaker

- [PaceMaker 07 — Trim Clip Edges Safely](../../laboratory/coding/reaper/PaceMaker/lessons/07_trim_clip_edges_safely.md)
  — applying fades only on trimmed clip ends and clamping them to half the item length.
- [PaceMaker 08 — Cut & Scoot: Splitting, Deleting, and Reflowing](../../laboratory/coding/reaper/PaceMaker/lessons/08_cut_and_scoot.md)
  — fading the retained pieces on both sides of each deleted quiet gap.
