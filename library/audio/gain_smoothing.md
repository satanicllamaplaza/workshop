---
title: Gain Smoothing (Audio Parameter Ramping)
area: audio
status: sourced
related: [octave_divider, sgtl5000, fades]
sources: ["PJRC Teensy Audio Library documentation", "Will Pirkle, Designing Audio Effect Plugins in C++, 2nd ed.", "Udo Zölzer (ed.), DAFX: Digital Audio Effects, 2nd ed."]
---

# Gain Smoothing (Audio Parameter Ramping)

## Plain-language definition

Gain smoothing means moving an audio level gradually toward a new value instead
of jumping to it in one step. It prevents abrupt changes in the waveform that
would be heard as clicks, pops, or zipper noise.

## What it is / why it exists

Audio is a continuous waveform sampled many times per second. If you multiply
the signal by a gain and change that gain instantly from one sample to the next,
the output has a sudden discontinuity. A step like that contains energy across
many frequencies, so it sounds like a click or tick.

Changing a gain in small regular steps can also be audible. When a user turns a
knob or drags a slider, each step creates a tiny discontinuity; repeated many
times per second it sounds like "zipper noise." Smoothing replaces the staircase
with a continuous ramp, so changes sound natural and parameter updates do not
disturb the audio.

This matters anywhere a parameter affects the audio path:

- Volume and mute controls
- Dry/wet crossfades
- Threshold/curve support gain
- Filter cutoff or oscillator pitch
- Switching between audio sources

## How it works

### One-pole smoothing

The simplest and most common approach is a one-pole low-pass filter applied to
the control value:

```text
current += alpha * (target - current)
```

Each update, `current` moves a fraction `alpha` of the remaining distance to
`target`. The value approaches the target exponentially and never overshoots.
`alpha` is chosen from the update interval and the desired time constant:

```text
alpha = 1 - exp(-dt / tau)
```

where `dt` is the time between updates (for example, one audio block) and `tau`
is the time constant in seconds. A larger `tau` gives a slower, smoother change;
a smaller `tau` responds faster but can still click if it is too abrupt.

### Update rate matters

The same `alpha` does not give the same time constant at different update
rates. If a control loop runs once per audio block at 44.1 kHz with 128-sample
blocks, `dt` is about 2.9 ms. If it runs from a main loop at an unpredictable
rate, the smoothing speed will vary with UI load. For consistent behavior,
either update the smoother at a fixed block rate or compute `alpha` from the
actual elapsed time.

Some audio frameworks provide dedicated ramp or smoother objects that run at
audio rate. Others expect the application to compute a gain value once per
block. Either way, the gain must change continuously relative to the sample
stream.

### Smoothing a crossfade

A dry/wet crossfade has two gains that should move together. A simple form is:

```text
dryGain = maxGain * (1 - wet)
wetGain = maxGain * wet * supportGain
```

If `wet` changes instantly, both gains step and the output clicks. Smoothing
`wet` (or both resulting gains) turns the change into a short fade. If the wet
path also has a dynamic support gain from a threshold curve, smooth that
separately so the crossfade and the threshold response do not fight each other.

Initialize smoothers to their starting target before audio starts. Otherwise the
first update ramps from zero (or from an arbitrary stale value) and can produce
a startup pop or a fade-in.

## Key details / values / failure signatures

- Typical time constants for UI-driven gain changes are a few milliseconds to
  a few tens of milliseconds. Short enough to feel immediate, long enough to
  avoid clicks.
- A one-pole smoother is stable for `0 < alpha <= 1` and has no overshoot.
- Clamp target values to valid ranges and smooth before clipping or limiting.
- Smooth every parameter that multiplies the audio signal, including mute and
  source switching; don't smooth only the slider display value.
- Updating a gain once per main-loop iteration can work, but its timing depends
  on loop speed. Prefer a fixed-rate update or an audio-block callback.
- Very slow smoothing can feel laggy or cause audible pitch/level drift during
  quick playing; very fast smoothing can still produce clicks.
- Smoothing a parameter does not fix a discontinuity already present in the
  signal itself (for example, a waveform that jumps at note boundaries).

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Click or pop when changing volume/balance | Gain written directly without smoothing |
| Buzzy "zipper" sound while turning a knob | Small discrete gain steps at audio rate |
| Fade feels sluggish or unresponsive | Time constant too long for the control |
| Startup pop | Smoother initialized away from the first target value |
| Level changes depend on UI load | Smoothing tied to an irregular update rate |

## Related concepts

- [Octave divider](octave_divider.md) — generates a support voice whose output
  level is shaped by a smoothed gain.
- [SGTL5000](../electronics/components/sgtl5000.md) — codec with digital volume
  and routing controls; abrupt changes there can also click.
- [Audio Fades and Crossfades](fades.md) — a related amplitude-envelope
  technique used at edit boundaries to avoid clicks.

## Sources



- PJRC Teensy Audio Library documentation
- Will Pirkle, Designing Audio Effect Plugins in C++, 2nd ed.
- Udo Zölzer (ed.), DAFX: Digital Audio Effects, 2nd ed.

## Used in

### BridgeAble

- [BridgeAble 04 — Audio Path and Codec](../../laboratory/arduino/BridgeAble/lessons/04_audio_path_and_codec.md)
  — smoothed dry/wet mixer gains and why jumping gains causes clicks.
- [BridgeAble 05 — Feedback Voice and Support Curve](../../laboratory/arduino/BridgeAble/lessons/05_feedback_voice_and_curve.md)
  — smoothing the threshold/curve support gain before it reaches the mixer.
- [BridgeAble docs/architecture.md](../../laboratory/arduino/BridgeAble/docs/architecture.md)
  — the monitor crossfade and support-gain smoothing design.
