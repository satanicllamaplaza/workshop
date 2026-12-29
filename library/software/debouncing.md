---
title: Debouncing
area: software
status: sourced
related: [interrupts, rotary_encoder, quadrature_encoding, event_coalescing]
sources: ["Jack Ganssle, A Guide to Debouncing", "SparkFun Rotary Encoder — Illuminated (RGB), COM-15141 product documentation", "PJRC Teensy 4.1 documentation"]
---

# Debouncing

## Plain-language definition

Debouncing is filtering out the brief, rapid on/off transitions that happen when
mechanical contacts close or open. It makes one physical press or rotation step
register as one clean digital event.

## What it is / why it exists

Mechanical switches and encoder contacts do not make a single perfect electrical
transition. When metal contacts touch, they bounce against each other for a few
milliseconds before settling; when they separate, they can bounce open and
closed too. A fast microcontroller sees each bounce as a separate edge.

Without debouncing:

- A button press can register as several clicks.
- A rotary encoder step can count multiple times or jitter direction.
- A long press may restart because the press looks like repeated short presses.

Debouncing turns a noisy contact into a clean, stable signal. It can be done in
hardware, software, or both.

## How it works

### Hardware debouncing

The classic hardware method is a resistor-capacitor low-pass filter on the
switch input, often followed by a Schmitt-trigger input so slow transitions
become clean logic edges. A pull-up resistor holds the input high when the
switch is open; the capacitor smooths the rapid voltage changes when the
contacts bounce.

Hardware debouncing is fast and does not use processor time, but it adds
components and the time constant must suit the switch. Many boards rely on
internal pull-ups and software debouncing instead.

### Software debouncing

Software debouncing usually uses time or stable sampling:

- **Delay-and-ignore:** after detecting a change, ignore further transitions for
  a fixed window (for example, a few milliseconds).
- **Stable sampling:** sample the input periodically and accept a new state only
  after it has remained unchanged for N consecutive samples.
- **State machine:** track idle, pressed, and release states with separate
  timers. A press is accepted after the contact is stable for the debounce time;
  release is accepted after it stays released. This also supports click versus
  long-press detection.

A time-based implementation uses a millisecond or microsecond timer rather than
a blocking busy-wait, so the rest of the system continues running. Blocking
delays inside an ISR are especially harmful because they prevent other edges
from being counted.

Debounce the press and release independently. A switch that is debounced only on
press may still produce a false edge when it opens. For a clickable encoder,
debounce the push switch separately from the quadrature A/B channels, and give
the encoder channels a decoder that tolerates or filters bounce.

### Click and long-press

Once the switch is clean, higher-level logic measures how long it was held:

- Short press/click: pressed and released within a short threshold.
- Long press: held beyond a longer threshold.

Only act on the stable state transitions, not raw pin levels. If a user holds
the button for a long press, make sure the logic does not emit an extra click
when the button is finally released unless that behavior is intended.

## Key details / values / failure signatures

- Typical mechanical bounce lasts roughly 1–20 ms. A debounce window around
  5–20 ms is common for push buttons; the exact value depends on the switch.
- Use a consistent time base (for example, `millis()` or a timer) and compare
  elapsed time; avoid loops that simply count CPU cycles.
- For quadrature encoders, filtering must not be so heavy that fast rotation is
  missed, and it must tolerate one contact bouncing without inventing direction
  changes.
- Pull-ups are still required: debouncing cannot fix a floating input.
- Debounce both press and release; track state rather than only suppressing the
  first edge.
- Keep blocking delays out of main control loops and interrupts.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| One button press registers multiple times | Missing or too-short debounce window |
| Encoder counts extra steps or jitters | Contact bounce reaching the quadrature decoder |
| Release triggers another action | Release edge not debounced or long press emits click on release |
| Long press never triggers | Press state not held stable, or long-press timer reset by raw bounce |
| Fast dial rotation loses counts | Debounce/filter too slow or blocking in the ISR |
| Input never changes state | Missing pull-up, wrong polarity, or debounce state stuck |

## Related concepts

- [Interrupts](interrupts.md) — bounce on an interrupt input produces multiple
  ISR calls unless filtered.
- [Rotary Encoder](../electronics/components/rotary_encoder.md) — mechanical
  device with both quadrature contacts and a push switch to debounce.
- [Quadrature Encoding](quadrature_encoding.md) — decoding A/B signals while
  tolerating bounce.
- [Event Coalescing and Settle Delays](engineering/event_coalescing.md) — the
  related software pattern for collapsing bursts of events or state changes.

## Sources



- Jack Ganssle, A Guide to Debouncing
- SparkFun Rotary Encoder — Illuminated (RGB), COM-15141 product documentation
- PJRC Teensy 4.1 documentation

## Used in

### BridgeAble

- [BridgeAble 03 — Pins Deep Dive](../../laboratory/arduino/BridgeAble/lessons/03_pins_deep_dive.md)
  — encoder switch on a polled pin and pull-up requirements for mechanical
  contacts.
- [BridgeAble 06 — UI, Controls, and Serial Console](../../laboratory/arduino/BridgeAble/lessons/06_ui_controls_and_serial.md)
  — debounced encoder switch with separate short click and long press events.
