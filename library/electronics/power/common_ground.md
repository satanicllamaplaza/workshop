---
title: Common Ground in Mixed-Signal Systems
area: electronics/power
status: sourced
related: [sgtl5000, i2s, i2c]
sources: ["Analog Devices, MT-031: Grounding Data Converters and Solving the Mystery of AGND and DGND", "Henry W. Ott, Electromagnetic Compatibility Engineering", "NXP SGTL5000 datasheet"]
---

# Common Ground in Mixed-Signal Systems

## Plain-language definition

Every signal voltage is measured relative to a reference point called ground.
When two circuits exchange a signal, their ground references must be connected
so both sides agree on what "zero volts" means.

## What it is / why it exists

A wire does not carry a voltage by itself; it carries a voltage difference
between two points. If a microcontroller sends a 1.65 V logic signal to a device
whose ground sits at a different potential, the device sees something other than
1.65 V. The same applies to audio: a line-in or headphone signal is only
meaningful relative to a shared ground.

Ground is also the return path for current. Current leaves a supply, travels
through a circuit, and returns to the supply through ground conductors. Those
conductors have resistance and inductance, so fast or large return currents can
create small voltage differences between two points that are nominally both
"ground." In a mixed-signal system those differences can appear directly in an
analog audio path as hum, clicks, whine, or instability.

## How it works

### Return paths

Every signal current needs a loop back to its source. At low frequency the
return tends to follow the path of least resistance; at high frequency it
follows the path of least inductance, which is usually directly under or beside
the signal conductor. A ground wire that wanders far from its signal wire makes
a large loop that both radiates and picks up noise.

For a display's SPI clock or a backlight's switched current, the return current
can be large and fast. If that current shares a narrow ground trace with the
audio codec's analog reference, the resulting voltage drops show up as clicks
synchronous with screen activity.

### Separate supplies still need a shared reference

An isolated bench supply has no electrical connection to USB power through the
mains. That isolation is useful for safety and for breaking ground loops, but it
means the two supplies do not automatically share ground. If a display is powered
from a bench supply while its SPI lines connect to a Teensy powered over USB,
the display's ground and the Teensy's ground must be tied together. Otherwise
the SPI signals have no valid return path and the interface can behave
erratically or not work at all.

### Grounding strategies

- **Star ground:** connect each subsystem's ground return to a single common
  point so noisy currents do not flow through a shared segment that also serves
  a sensitive circuit.
- **Ground plane:** a continuous copper plane gives fast return currents a
  short, low-inductance path.
- **Separate noisy and quiet returns:** route display and backlight currents
  back to the supply entry point rather than through the codec's analog ground.
- **Differential signaling:** a differential receiver measures the difference
  between two wires and rejects common-mode noise. Single-ended signals such as
  consumer line-level audio do not get this benefit, so their ground reference
  matters.

Ground loops happen when two devices have more than one ground path between
them, forming a loop that can pick up magnetic fields and produce mains hum.
Ground lifting (disconnecting the safety ground) is not a safe fix. Break the
loop with isolation, layout, or single-point grounding instead.

## Key details / values / failure signatures

- All interconnected logic devices need a common ground, including
  separately-powered peripherals and bench supplies.
- A "ground" wire is not ideal: it has resistance and inductance, especially at
  high frequencies and with fast current pulses.
- Shared ground impedance turns return current into voltage noise; this is why
  high-current loads like displays and backlights can contaminate audio.
- Keep high-speed signal wires (SPI, clocks) short and close to a ground return;
  keep them away from sensitive analog input and headphone wiring.
- Decoupling capacitors supply local current pulses and reduce supply noise, but
  they do not replace a proper ground return path.
- Power sequencing is a separate concern: a peripheral that powers up after the
  microcontroller boots may miss one-time initialization commands.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Hum or buzz at mains harmonics | Ground loop or noisy return sharing analog ground |
| Clicks synchronized with display updates | Display/backlight current coupling through ground or supply |
| Whine that changes with load | Supply ripple or switching noise on a shared rail |
| Interface works intermittently or not at all | Missing common ground between separately powered devices |
| Device boots to a blank/white state | Peripheral powered or reset at the wrong time, or no shared ground |

## Related concepts

- [SGTL5000](../components/sgtl5000.md) — the mixed-signal codec whose analog
  audio path is most sensitive to ground noise.
- [I2S](../protocols/i2s.md) — digital audio link; its clocks and data still
  need a solid ground return.
- [I2C](../protocols/i2c.md) — open-drain control bus that uses a common ground
  reference for its pull-ups and logic levels.

## Sources



- Analog Devices, MT-031: Grounding Data Converters and Solving the Mystery of AGND and DGND
- Henry W. Ott, Electromagnetic Compatibility Engineering
- NXP SGTL5000 datasheet

## Used in

### BridgeAble

- [BridgeAble 02 — Hardware and Power](../../../laboratory/arduino/BridgeAble/lessons/02_hardware_and_power.md)
  — why a separately powered display still needs a common ground and why power
  sequencing matters.
- [BridgeAble 03 — Pins Deep Dive](../../../laboratory/arduino/BridgeAble/lessons/03_pins_deep_dive.md)
  — board-level pin and ground wiring for the Audio Shield, display, and
  encoder.
- [BridgeAble 07 — Noise Debugging Lessons](../../../laboratory/arduino/BridgeAble/lessons/07_noise_debugging_lessons.md)
  — investigating screen-update clicks and the white-screen bench-supply test.
