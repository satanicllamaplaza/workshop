---
title: Octave Divider (Sub-Octave Generation)
area: audio
status: sourced
related: [gain_smoothing, sgtl5000]
sources: ["Udo Zölzer (ed.), DAFX: Digital Audio Effects, 2nd ed.", "Miller Puckette, The Theory and Technique of Electronic Music", "Julius O. Smith III, Spectral Audio Signal Processing"]
---

# Octave Divider (Sub-Octave Generation)

## Plain-language definition

An octave divider takes an audio signal and produces a new signal one octave
lower. One octave down means half the frequency: a 440 Hz note becomes 220 Hz.

## What it is / why it exists

An octave is a 2:1 frequency ratio. Doubling a frequency moves up one octave;
halving it moves down one octave. Musically, the octave-down copy is the same
note name in a lower register, so it can support a player who hears the upper
register poorly while still following the music.

Octave dividers appear in guitar and bass effects, synth sub-oscillators, and
assistive listening devices. The idea is simple, but how you generate the lower
frequency determines whether the result sounds like the original instrument or
like a synthetic support tone.

## How it works

### Approach 1: Logic divide-by-two

A flip-flop or digital counter toggles its output on each input cycle, so the
output frequency is exactly half the input frequency. This is cheap and
phase-locked, but it needs a clean, consistent edge to trigger. On a complex
instrument waveform, harmonics and noise can cause false or missed triggers.
The output is also typically a square or pulse wave rather than a copy of the
original timbre.

### Approach 2: Zero-crossing period measurement

This is the approach used by BridgeAble's support voice:

1. **Condition the input** — remove DC offset with a DC blocker and gently
   low-pass the signal so high harmonics and noise do not create false
   crossings.
2. **Detect a cycle** — look for a rising zero crossing, using hysteresis (a
   swing below zero followed by a swing above zero) to avoid retriggering on
   noise near the threshold.
3. **Measure the period** — count samples between successive rising crossings.
   The period `T` in samples represents one input cycle.
4. **Generate half frequency** — advance a phase accumulator by `0.5 / T` per
   sample. When the phase wraps, one output cycle is complete, so the output is
   `f_in / 2`. A triangle wave is often used because it is cheap to generate
   from a phase value and has fewer harsh harmonics than a square wave.
5. **Track the envelope** — follow the input level with an envelope follower
   and fade the output to silence when the input is quiet, so the divider does
   not amplify noise between notes.

The generated tone is phase-locked to the input's period and follows its
frequency, but it is a new waveform, not a pitch-shifted copy of the original.
For a support voice that is acceptable; for a natural-sounding octave effect it
is a limitation.

### Approach 3: Pitch shifting

Delay-line, granular, or phase-vocoder pitch shifters can lower the pitch while
trying to preserve timbre. They are much more complex and introduce latency or
artifacts. A simple modulated delay line produces comb filtering and sideband
artifacts and often sounds like the wrong interval, especially on harmonically
rich instruments.

## Key details / values / failure signatures

- One octave down is exactly **half** the frequency: `f_out = f_in / 2`.
- Zero-crossing period measurement works best on **monophonic** input. Chords
  and polyphonic material produce mixed crossings and an unstable or wrong
  period.
- Low notes have long periods, so tracking and gating respond more slowly.
- High harmonics can cross zero multiple times per cycle; low-pass filtering
  and hysteresis reduce false triggers.
- Very quiet input or background noise near the gate threshold can make the
  voice flutter or cut in and out.
- The generated waveform's amplitude should follow the input envelope and be
  faded smoothly; switching a note on or off abruptly causes clicks.
- Output is synthesized rather than timbre-preserving. That is a deliberate
  tradeoff for a simple, clean monophonic support voice.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Wrong interval or warbling pitch | Extra/missed zero crossings, noisy input |
| Unstable note on chords | Polyphonic input confusing the period detector |
| Voice keeps humming in silence | Gate threshold too low or missing envelope gating |
| Fluttery on/off near quiet notes | Envelope gate threshold and noise close together |
| Clicks when notes start/stop | Output gain switching without smoothing |

## Related concepts

- [Gain smoothing](gain_smoothing.md) — smooths the support voice level and
  crossfade so note transitions do not click.
- [SGTL5000](../electronics/components/sgtl5000.md) — codec carrying the input
  and output audio for the divider.

## Sources



- Udo Zölzer (ed.), DAFX: Digital Audio Effects, 2nd ed.
- Miller Puckette, The Theory and Technique of Electronic Music
- Julius O. Smith III, Spectral Audio Signal Processing

## Used in

### BridgeAble

- [BridgeAble 04 — Audio Path and Codec](../../laboratory/arduino/BridgeAble/lessons/04_audio_path_and_codec.md)
  — the octave voice as the wet branch of the monitor mixer.
- [BridgeAble 05 — Feedback Voice and Support Curve](../../laboratory/arduino/BridgeAble/lessons/05_feedback_voice_and_curve.md)
  — DC blocking, hysteresis, period measurement, triangle generation, and
  envelope gating in the support voice.
- [BridgeAble docs/architecture.md](../../laboratory/arduino/BridgeAble/docs/architecture.md)
  — why a zero-crossing divider replaced the earlier delay-line pitch shifter.
