---
title: SPI (Serial Peripheral Interface)
area: electronics/protocols
status: sourced
related: [i2s, i2c, sgtl5000]
sources: ["Motorola SPI Block Guide V03.06", "PJRC Teensy 4.1 documentation"]
---

# SPI (Serial Peripheral Interface)

## Plain-language definition

SPI is a fast synchronous serial bus for connecting a controller to peripherals.
It uses a clock, a data line in each direction, and one chip-select wire per
device.

## What it is / why it exists

Displays, flash memory, SD cards, and some sensors need to move more data than a
low-pin-count bus like I2C can comfortably carry. SPI provides high throughput
with simple push-pull signaling and minimal protocol overhead.

The cost is pins: every additional peripheral normally needs its own chip-select
line. SPI also has no built-in addressing, acknowledgement, or error checking,
so the controller must select devices explicitly and trust the timing.

## How it works

### Signals

| Signal | Common names | Direction | Purpose |
| --- | --- | --- | --- |
| Serial clock | SCK, SCLK | Controller → peripheral | Times every bit |
| Controller out, peripheral in | MOSI, SDI, COPI | Controller → peripheral | Data to the device |
| Controller in, peripheral out | MISO, SDO, CIPO | Peripheral → controller | Data from the device |
| Chip select | CS, SS, CE | Controller → peripheral | Selects one device |

A transaction begins when the controller drives a device's CS line active,
usually low. The controller then generates clock pulses while data is shifted
out and in simultaneously. When CS returns inactive, the peripheral ignores the
bus again.

### Clock mode

SPI has two configuration bits that both ends must agree on:

- **CPOL** — the clock's idle level (0 = low, 1 = high).
- **CPHA** — whether data is sampled on the first or second clock edge.

Together they define four modes:

| Mode | CPOL | CPHA | Idle clock | Sample edge |
| --- | --- | --- | --- | --- |
| 0 | 0 | 0 | Low | Rising |
| 1 | 0 | 1 | Low | Falling |
| 2 | 1 | 0 | High | Falling |
| 3 | 1 | 1 | High | Rising |

Mode 0 and Mode 3 are common for displays and flash chips. Using the wrong mode
often produces all zeros, all ones, or shifted data rather than an obvious
protocol error.

### Multiple devices

Devices share SCK, MOSI, and MISO, but each device has its own CS pin. Only one
device may drive MISO at a time. Deselected devices must leave MISO in a
high-impedance state, which is why many chips have pull-ups on their CS lines to
keep them deselected during reset or while the controller is booting.

Some parts can be daisy-chained instead of giving each one a separate CS: the
data output of one feeds the next, and a single CS shifts a longer chain.

## Key details / values / failure signatures

- SPI is push-pull and typically much faster than I2C. Display controllers such
  as the ILI9341 commonly run at tens of megahertz; the usable speed depends on
  wiring length, capacitance, and the peripheral's ratings.
- It is full duplex: a bit is exchanged in each direction on every clock. For
  writes, the returned data is often ignored.
- There is no device addressing and no ACK. A command is just bytes clocked out
  while the intended CS is active.
- MISO is shared, so two devices driving it at once cause bus contention. Check
  that CS lines are idle-high before and during boot.
- Long or unshielded SPI wires can couple fast edges into nearby analog audio
  paths. Short wires, a nearby ground return, and good decoupling reduce this.
- A white or blank display with a correct SPI mode often points to wiring,
  reset, power sequencing, or initialization commands rather than the clock
  itself.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Nothing responds on any device | Wrong pins, missing ground, or wrong clock mode |
| Two devices interfere | Missing/incorrect CS, shared bus contention |
| Display white or random | No reset, wrong power sequence, bad wiring, or init failure |
| Data shifted or corrupted | Wrong CPOL/CPHA, wrong bit order, clock too fast |
| Clicks in audio during transfers | Power/ground or radiated coupling from fast SPI edges |

## Related concepts

- [I2S](i2s.md) — synchronous serial audio bus; also uses clocks, but carries
  framed audio rather than addressed register data.
- [I2C](i2c.md) — slower two-wire bus with addressing and acknowledgements.
- [SGTL5000](../components/sgtl5000.md) — audio codec whose control interface is
  I2C and whose audio interface is I2S, not SPI.

## Sources



- Motorola SPI Block Guide V03.06
- PJRC Teensy 4.1 documentation

## Used in

### BridgeAble

- [BridgeAble 03 — Pins Deep Dive](../../../laboratory/arduino/BridgeAble/lessons/03_pins_deep_dive.md)
  — display on SPI1, Audio Shield SD/flash on SPI0, and why pin 13 mattered.
- [BridgeAble 07 — Noise Debugging Lessons](../../../laboratory/arduino/BridgeAble/lessons/07_noise_debugging_lessons.md)
  — screen-update clicks while separating firmware, power, ground, and SPI
  coupling.
- [BridgeAble docs/pinout.md](../../../laboratory/arduino/BridgeAble/docs/pinout.md)
  — display wiring, chip selects, and SPI1 pin choices.
