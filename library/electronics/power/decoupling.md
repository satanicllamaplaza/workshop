---
title: Decoupling (Bypass and Bulk Capacitors)
area: electronics/power
status: sourced
related: [common_ground, sgtl5000, spi]
sources: ["Analog Devices, MT-101: Decoupling Techniques", "Henry W. Ott, Electromagnetic Compatibility Engineering", "NXP SGTL5000 datasheet"]
---

# Decoupling (Bypass and Bulk Capacitors)

## Plain-language definition

Decoupling means placing capacitors close to a chip's power pins so that sudden
current demands are supplied locally instead of traveling across the whole
board. It keeps the supply voltage steady and stops high-frequency noise from
spreading between parts of a circuit.

## What it is / why it exists

A digital chip does not draw current smoothly. Every time internal logic
switches, it draws a short pulse of current. The power wiring between the
regulator and the chip has resistance and inductance, so it cannot deliver an
instantaneous current pulse without the voltage at the chip dipping. Fast
edges also inject high-frequency noise onto the supply rail.

Decoupling solves both problems:

- A nearby capacitor acts as a tiny local charge reservoir for fast current
  spikes.
- At high frequencies the capacitor looks like a low-impedance path to ground,
  shunting noise away from the supply.

This matters especially in mixed-signal designs. A display, LED backlight, or
fast digital bus can put current pulses onto a supply and ground shared with an
analog audio codec. Without local decoupling and a clean return path, those
pulses can appear as clicks, whine, or hiss in the audio output.

## How it works

### Capacitor impedance and placement

A real capacitor has equivalent series resistance (ESR) and inductance (ESL).
Its impedance falls with frequency up to a self-resonant point, then rises
again as inductance dominates. Placement matters as much as capacitance: the
loop from the capacitor, through the supply pin, and back to ground must be
short, or the trace inductance defeats the capacitor at high frequencies.

Practical rules:

- Put decoupling capacitors **as close as possible** to the IC's VCC and GND
  pins, with short, direct connections.
- Place them between the supply pin and the ground return, not off on a distant
  branch of the board.
- Keep the ground return path short and direct; a shared high-current ground
  segment adds noise even with good capacitors.

### Bulk versus bypass

The two roles are often combined:

| Role | Typical value | Job |
| --- | --- | --- |
| Bulk capacitor | 10 µF to hundreds of µF | Stores charge for low-frequency load changes and current surges |
| Bypass / decoupling capacitor | 0.01 µF to 0.1 µF ceramic | Shunts high-frequency switching noise near an IC pin |

A common pattern is one 0.1 µF ceramic capacitor per IC power pin, plus a bulk
capacitor at the board's power entry or near a high-current load such as a
display or motor driver. Electrolytic and tantalum parts provide bulk
capacitance; ceramic parts are preferred for high-frequency bypass because of
their low ESR and ESL.

For a noisy module like a display, extra local decoupling across its VCC/GND
near the module can help, and a separate filtered feed or regulator can keep its
current pulses off the sensitive analog supply. That only works if the ground
return is handled properly as well.

### Decoupling is not a substitute for layout or grounding

Capacitors cannot fix a missing ground, a long high-impedance return, or a
ground loop. They reduce local supply disturbances; they do not isolate two
circuits that share a noisy ground path. Decoupling and grounding are
complementary.

## Key details / values / failure signatures

- Higher capacitance is not automatically better at high frequency. A small
  ceramic close to the pin often does more than a large capacitor far away.
- Capacitor voltage rating should exceed the rail voltage with margin. Check
  polarity on electrolytic and tantalum parts.
- Typical audio/embedded practice: 0.1 µF ceramic at each supply pin and a bulk
  capacitor at the rail entry; use the datasheet and module documentation as the
  source of truth.
- Do not power a backlight or high-current load directly from a logic rail; it
  needs its own current limiting and, ideally, a filtered feed.
- Keep switching wires short and away from analog audio inputs and headphone
  wiring; they can couple noise capacitively as well as through power/ground.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Clicks synchronized with display or LED updates | Current pulses coupling through shared supply/ground; missing local decoupling |
| Supply dips, resets, or glitches under load | Insufficient bulk capacitance or high-impedance supply path |
| Hiss or whine in audio | Noise on a shared rail reaching the codec |
| Noise returns when a module is plugged in | Shared return path or long supply leads |
| One board works, another is noisy | Layout, capacitor placement, or return-path difference |

## Related concepts

- [Common ground](common_ground.md) — return currents and ground impedance;
  decoupling only works with a proper ground path.
- [SGTL5000](../components/sgtl5000.md) — mixed-signal codec sensitive to
  supply and ground noise.
- [SPI](../protocols/spi.md) — fast digital bus whose current pulses can couple
  into nearby analog circuits.

## Sources



- Analog Devices, MT-101: Decoupling Techniques
- Henry W. Ott, Electromagnetic Compatibility Engineering
- NXP SGTL5000 datasheet

## Used in

### BridgeAble

- [BridgeAble 02 — Hardware and Power](../../../laboratory/arduino/BridgeAble/lessons/02_hardware_and_power.md)
  — supply rails, shared ground, and why digital loads can inject audio noise.
- [BridgeAble 07 — Noise Debugging Lessons](../../../laboratory/arduino/BridgeAble/lessons/07_noise_debugging_lessons.md)
  — screen-update clicks and the investigation into display power/ground
  coupling.
- [BridgeAble docs/pinout.md](../../../laboratory/arduino/BridgeAble/docs/pinout.md)
  — practical decoupling and filtering suggestions for the display supply.
