---
title: Rotary Encoder
area: electronics/components
status: sourced
related: [quadrature_encoding, debouncing, interrupts]
sources: ["SparkFun Rotary Encoder — Illuminated (RGB), COM-15141 product documentation", "Bourns PEC11R Series Incremental Encoder datasheet", "Jack Ganssle, A Guide to Debouncing"]
---

# Rotary Encoder

## Plain-language definition

A rotary encoder is a knob that converts rotation into digital signals. Unlike
a potentiometer, it has no end stop or absolute position: it reports relative
movement as pulses on two out-of-phase outputs, and many encoders also include a
push switch.

## What it is / why it exists

A potentiometer gives an absolute analog voltage, which is useful for a single
parameter set with a knob position. A menu-driven device needs to move a
selection up and down, adjust the current value, and keep rotating endlessly.
An incremental rotary encoder fits that job: each detent is a relative step,
and a click or long press can act as a select/back button.

Encoders are common as front-panel controls in audio gear, test instruments,
and embedded devices because they are durable, work with digital pins, and need
only a few wires. Illuminated versions add an RGB LED for feedback, at the cost
of extra pins and wiring complexity.

## How it works

### Quadrature outputs A and B

Inside a mechanical encoder are contacts that open and close as the shaft turns.
Two contacts, usually labelled A and B, are arranged so their switching patterns
are 90° out of phase. That offset is called **quadrature encoding**: by watching
which signal changes first, the decoder determines direction, and by counting
valid transitions it tracks how far the knob turned.

The contacts are switches to a common terminal (C). A typical wiring connects C
to ground and each output to a microcontroller input with a pull-up resistor.
The input then rests high and is pulled low when the contact closes. Internal
microcontroller pull-ups are often sufficient, so no external resistors are
needed for short, low-noise wiring.

Some encoders have mechanical **detents** — the notches you feel as clicks. A
single detent can correspond to one or several electrical quadrature
transitions; firmware must be matched to the encoder so one detent produces one
UI step. The direction of rotation relative to A/B is arbitrary and can be
reversed by swapping A and B or flipping a direction setting in software.

### Push switch

A clickable encoder adds a separate momentary switch, usually active-low to
ground. The switch needs a pull-up just like the quadrature contacts. Its
mechanical contact bounce must be handled so a single press is not seen as
several presses; long-press detection is usually built on top of the same
debounced press/release state.

An illuminated encoder has LED pins in addition to the switch. Read the
datasheet carefully: the LED common may be shared with the switch common, so
using the LED can change how the switch must be wired (for example, common to
3.3 V with an active-high input instead of common to ground).

### Decoding

The A/B signals feed a rotary-encoder decoder, either in firmware or dedicated
hardware. Firmware options include:

- Polling both pins in the main loop and comparing the new state to the
  previous state.
- Triggering an interrupt on both pins' edges and updating a Gray-code state
  table.
- Using a hardware quadrature decoder peripheral if the microcontroller has one.

Both A and B must be decoded; reading only one signal cannot tell direction.
See [Quadrature Encoding](../../software/quadrature_encoding.md) for the state
sequence and decoding details.

## Key details / values / failure signatures

- Connect common C to ground; enable pull-ups on A and B. The idle state of both
  outputs should be high.
- Decode both A and B on every valid transition. Bounce produces extra edges,
  so quadrature signals usually need hardware or software filtering.
- One UI step per detent requires knowing the encoder's detents-per-rotation and
  transitions-per-detent; do not assume every edge is one step.
- If rotation goes the wrong way, swap A and B or invert the software direction.
- The switch and encoder contacts are independent; debounce the switch
  separately from the rotary channels.
- Avoid blocking debounce delays inside an interrupt; use timestamps or a state
  machine so fast rotation is not missed.
- An illuminated encoder's LED pins are not logic outputs. They need current
  limiting and must respect whether the LED common is tied to ground or a rail.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Direction reversed | A/B swapped or software direction inverted |
| Multiple counts per detent | Decoder counts every edge without matching detent mapping, or contact bounce |
| Missed steps when turning fast | Slow polling, blocking debounce, or excessive filtering |
| No movement at all | Missing pull-ups, common not grounded, or wrong pins |
| Switch triggers repeatedly | Switch not debounced or floating input |
| LED wiring breaks switch input | Shared switch/LED common pin wired for the wrong polarity |

## Related concepts

- [Quadrature Encoding](../../software/quadrature_encoding.md) — how A/B
  phase signals encode direction and step count.
- [Debouncing](../../software/debouncing.md) — filtering mechanical contact
  bounce on rotation and clicks.
- [Interrupts](../../software/interrupts.md) — edge-triggered input handling
  for responsive encoder decoding.

## Sources



- SparkFun Rotary Encoder — Illuminated (RGB), COM-15141 product documentation
- Bourns PEC11R Series Incremental Encoder datasheet
- Jack Ganssle, A Guide to Debouncing

## Used in

### BridgeAble

- [BridgeAble 03 — Pins Deep Dive](../../../laboratory/arduino/BridgeAble/lessons/03_pins_deep_dive.md)
  — encoder A/B on interrupt pins 2/3, switch on pin 4, and pull-up choices.
- [BridgeAble 06 — UI, Controls, and Serial Console](../../../laboratory/arduino/BridgeAble/lessons/06_ui_controls_and_serial.md)
  — one step per detent, debounced switch, and click versus long press.
- [BridgeAble docs/pinout.md](../../../laboratory/arduino/BridgeAble/docs/pinout.md)
  — COM-15141 pin mapping and shared LED/switch common warning.
