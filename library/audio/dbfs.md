---
title: dBFS (Decibels Relative to Full Scale)
area: audio
status: sourced
related: [rms, windowing, gain_smoothing]
sources: ["Audio Engineering Society, AES17-2015: AES standard method for digital audio engineering — Measurement of digital audio equipment", "Steven W. Smith, The Scientist and Engineer's Guide to Digital Signal Processing", "ITU-R BS.1770-4: Algorithms to measure audio programme loudness and true-peak audio level"]
---

# dBFS (Decibels Relative to Full Scale)

## Plain-language definition

dBFS expresses a digital audio level in decibels relative to the loudest value
the digital system can represent (full scale). `0 dBFS` is full scale; quieter
signals have negative dBFS values.

## What it is / why it exists

Digital audio samples live on a fixed scale, typically `-1.0` to `+1.0` in
floating point or a fixed integer range. Comparing linear amplitudes like
`0.001` and `0.5` is unintuitive, and human loudness perception is roughly
logarithmic. A decibel scale compresses a huge range into practical numbers:
quiet room tone might be `-60 dBFS`, speech peaks near `-6 dBFS`, and full-scale
program material approaches `0 dBFS`.

dBFS is a relative digital scale, not an acoustic sound-pressure level. It says
how much headroom remains before digital clipping, not how loud the sound is in
the room. Sound-pressure level (dB SPL), voltage (dBu/dBV), and loudness
standards (LUFS) are different measurements.

## How it works

For an amplitude ratio relative to full scale `A_ref = 1.0`:

```text
level_dBFS = 20 * log10(amplitude / 1.0)
```

The factor 20 applies to amplitude quantities (sample values, RMS amplitude,
peak amplitude). Power quantities use `10 * log10(...)` because power is
proportional to amplitude squared.

Common reference points:

| Linear amplitude (RMS or peak) | dBFS |
| --- | --- |
| 1.0 | 0 dBFS |
| 0.5 | -6.02 dBFS |
| 0.25 | -12.04 dBFS |
| 0.1 | -20 dBFS |
| 0.001 | -60 dBFS |
| 0 (silence) | `-infinity` → clamp to a floor |

A full-scale sine wave has peak `1.0` (`0 dBFS` peak) but RMS `0.707`
(`-3.01 dBFS` RMS). Always state whether a dBFS reading is peak-based or
RMS-based. A threshold such as `-55 dBFS` is only meaningful once the measurement
type and window length are known.

### Digital headroom and clipping

Values at or above `0 dBFS` cannot be represented without clipping in a fixed
point system. Floating point audio can exceed full scale internally, but it must
be attenuated before output. In an RMS detector, a signal's RMS can be well
below 0 dBFS even when individual samples clip; peak and true-peak meters catch
that condition.

## Key details / values / failure signatures

- **Amplitude vs power:** use 20 log10 for amplitude, 10 log10 for power.
- **Silence:** `log10(0)` is undefined; clamp to a documented floor such as
  `-120` or `-150 dBFS`.
- **Peak vs RMS:** a peak dBFS meter reads instantaneous sample maxima; an RMS
  dBFS meter averages energy over a window. They differ, especially on
  percussive or speech material.
- **dBFS vs LUFS:** LUFS applies perceptual weighting and gating for loudness
  normalization; it is not interchangeable with RMS dBFS.
- **Reference level:** changing the digital full-scale convention (for example
  integer range vs normalized floating point) changes the reference; keep all
  calculations on normalized samples.
- **Clamping:** when converting very small amplitudes, choose a finite floor to
  avoid `-inf` or NaN propagating through comparisons and display code.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Threshold seems too sensitive | Using peak readings where RMS was intended, or vice versa |
| Level display shows `-inf` or NaN | No silence guard before `log10` |
| Measured level differs by ~3 dB | Comparing peak to RMS or using wrong formula |
| Audio clips while meter looks safe | Meter displays average RMS rather than peak |
| Readings change when window length changes | Normal for RMS; window semantics not fixed |

## Related concepts

- [RMS Audio Level](rms.md) — the average-energy measure that is often converted
  to dBFS.
- [Analysis Windows](windowing.md) — window length defines the averaging span
  behind an RMS dBFS reading.
- [Gain Smoothing](gain_smoothing.md) — gain changes are also expressed in dB in
  audio processing.

## Sources



- Audio Engineering Society, AES17-2015: AES standard method for digital audio engineering — Measurement of digital audio equipment
- Steven W. Smith, The Scientist and Engineer's Guide to Digital Signal Processing
- ITU-R BS.1770-4: Algorithms to measure audio programme loudness and true-peak audio level

## Used in

### PaceMaker

- [PaceMaker 03 — Reading Audio: Accessors and RMS Windows](../../laboratory/coding/reaper/PaceMaker/lessons/03_reading_audio_accessors_and_rms_windows.md)
  — converting window RMS amplitudes to dBFS with a -150 dB silence floor.
- [PaceMaker 04 — Quiet Region Detection and Edge Trim Math](../../laboratory/coding/reaper/PaceMaker/lessons/04_quiet_region_detection_and_edge_trim_math.md)
  — Maximum volume threshold expressed in dBFS.
- [PaceMaker 05 — Intelligent Boundary Refinement](../../laboratory/coding/reaper/PaceMaker/lessons/05_intelligent_boundary_refinement.md)
  — comparing candidate boundaries by local RMS dBFS.
