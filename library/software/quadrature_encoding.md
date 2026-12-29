---
title: Quadrature Encoding
area: software
status: sourced
related: [rotary_encoder, interrupts, debouncing]
sources: ["Bourns PEC11R Series Incremental Encoder datasheet", "SparkFun Rotary Encoder — Illuminated (RGB), COM-15141 product documentation", "Jack Ganssle, A Guide to Debouncing"]
---

# Quadrature Encoding

## Plain-language definition

Quadrature encoding represents rotation or movement with two digital signals
that are offset by a quarter cycle (90°). The order in which the two signals
change tells the direction, and counting the valid changes tells how far
something moved.

## What it is / why it exists

A single pulse train can count steps but cannot tell whether the shaft moved
forward or backward. Two offset signals solve that: if A changes before B, one
direction; if B changes before A, the other. The two-bit state then follows a
Gray-code sequence where only one bit changes at each valid step.

Quadrature encoders are used on rotary knobs, motor shafts, and linear scales.
They are incremental, meaning they report relative motion, not an absolute
position. The microcontroller (or hardware peripheral) must track the position
by counting transitions.

## How it works

### The quadrature waveform

For two channels A and B, the valid state sequence around one electrical cycle
is:

```text
State:   00  →  01  →  11  →  10  →  00
          (then reverses back through the same states)
```

Only one bit changes between adjacent states. If the transitions go one way
through the sequence, the shaft is turning one direction; if they go the other
way, it is turning the opposite direction. A common decoder is a lookup table
indexed by `(previous_state << 2) | current_state`:

| Previous → current | Meaning |
| --- | --- |
| 00 → 01, 01 → 11, 11 → 10, 10 → 00 | One direction |
| 00 → 10, 10 → 11, 11 → 01, 01 → 00 | Opposite direction |
| Same state | No movement |
| Both bits change at once (e.g. 00 → 11) | Invalid — ignore; usually bounce or missed samples |

Whether the first column means clockwise or counter-clockwise depends on wiring
and the encoder's construction. Treat the table as relative and swap the
direction in software or wiring as needed.

### Counting steps and detents

A full electrical quadrature cycle has four transitions. A mechanical detent
may correspond to one transition, two transitions, or a whole cycle, depending
on the encoder. For a UI knob, map transitions to detent steps so that one
"click" of the knob equals one menu move. Counting every transition blindly
often gives several steps per detent.

### Polling versus interrupts

- **Polling:** read A and B on a regular schedule and run the state table. This
  is simple, but fast rotation can be missed if the main loop stalls.
- **Interrupts:** trigger on any edge of A or B and run the state table in the
  ISR. This keeps up with fast rotation, as long as the ISR is short and the
  signals are debounced/filtered.
- **Hardware decoder:** some microcontrollers include a dedicated quadrature
  decoder that counts in hardware, avoiding ISR load entirely.

Contacts bounce when they open or close, producing extra rapid transitions.
A short invalid transition or a jump of both bits may be bounce. Some decoders
simply ignore invalid state changes; others use timing or a state machine to
filter them. Decoding must not use blocking delays in the ISR, or fast rotation
will be lost.

### Quadrature beyond knobs

The same technique applies to motor encoders and linear scales. Motor control
often needs both position and velocity: velocity can be estimated from how
quickly transitions occur, while position comes from the accumulated signed
count.

## Key details / values / failure signatures

- Two channels, A and B, 90° out of phase, plus a common reference. Inputs
  normally need pull-ups.
- Gray code means only one input should change per valid transition; two-bit
  changes are invalid events to ignore or recover from.
- Decode on both channels' edges to capture every transition.
- Determine direction from the transition order, not from the level of one pin.
- Match the decoder's counts to the mechanical detents so one detent is one UI
  step.
- Avoid calling slow code, delays, or blocking debounce routines inside a
  quadrature ISR.
- If the encoder appears noisy, check for missing pull-ups, long unshielded
  wires, a shared noisy ground, and contact bounce.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Counts in the wrong direction | A/B swapped or direction not inverted in software |
| Direction jitters while turning steadily | Bounce or noisy signal creating invalid transitions |
| Several steps per detent | Counting every edge without detent mapping |
| Missed fast turns | Main-loop polling too slow or blocking ISR code |
| Random jumps at rest | Floating inputs, missing pull-ups, or electrical noise |
| Works on one pin, not the other | Only one channel wired or configured as interrupt |

## Related concepts

- [Rotary Encoder](../electronics/components/rotary_encoder.md) — the physical
  component that produces A/B quadrature signals.
- [Interrupts](interrupts.md) — edge-triggered handling for responsive
  decoding.
- [Debouncing](debouncing.md) — filtering contact bounce before counting.

## Sources



- Bourns PEC11R Series Incremental Encoder datasheet
- SparkFun Rotary Encoder — Illuminated (RGB), COM-15141 product documentation
- Jack Ganssle, A Guide to Debouncing

## Used in

### BridgeAble

- [BridgeAble 03 — Pins Deep Dive](../../laboratory/arduino/BridgeAble/lessons/03_pins_deep_dive.md)
  — A/B on interrupt pins with pull-ups and the encoder's common pin.
- [BridgeAble 06 — UI, Controls, and Serial Console](../../laboratory/arduino/BridgeAble/lessons/06_ui_controls_and_serial.md)
  — Gray-code decoding on both edges, one step per detent, and direction
  reversal handling.
