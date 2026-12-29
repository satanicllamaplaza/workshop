---
title: I2C (Inter-Integrated Circuit)
area: electronics/protocols
status: sourced
related: [sgtl5000, spi, i2s]
sources: ["NXP UM10204 I2C-bus specification and user manual", "NXP SGTL5000 datasheet", "PJRC Teensy 4.1 documentation"]
---

# I2C (Inter-Integrated Circuit)

## Plain-language definition

I2C is a two-wire serial bus for connecting a controller to multiple low-speed
devices. One wire carries data and the other carries a clock, and devices are
selected by an address sent over the bus rather than by separate chip-select
wires.

## What it is / why it exists

Microcontrollers often need to configure several small chips: sensors, real-time
clocks, port expanders, and audio codecs. Giving each one a dedicated SPI chip
select uses many pins. I2C needs only two wires total, regardless of how many
devices share the bus.

The tradeoff is speed and complexity. I2C runs slower than SPI, uses open-drain
signaling with pull-up resistors, and requires an addressing and acknowledgement
protocol. It is well suited to register reads and writes, not to high-rate
streaming data such as display pixels or audio samples.

## How it works

### Signals

| Signal | Purpose |
| --- | --- |
| SDA | Bidirectional serial data |
| SCL | Serial clock, driven by the controller (or a device stretching it) |

Both lines are open-drain: a device can pull a line low, but cannot drive it
high. External pull-up resistors bring each line back high when nobody is
pulling it down. This allows multiple devices to share the same two wires
without fighting over the bus.

### Transaction

A typical transaction looks like this:

1. **START** — SDA goes low while SCL is high, claiming the bus.
2. **Address** — the controller sends a 7-bit (or 10-bit) address plus a
   read/write bit.
3. **ACK** — the addressed device pulls SDA low for one clock to acknowledge.
4. **Data** — bytes are transferred MSB first, each followed by an ACK or NACK.
5. **STOP** — SDA goes high while SCL is high, releasing the bus.

A repeated START can be used between a write and a read so the controller keeps
control of the bus without releasing it in between.

Because all devices share one data line, two controllers could try to talk at
once. I2C includes arbitration so a controller that loses arbitration backs off.
A device may also hold SCL low to slow the controller down; this is called clock
stretching.

### Addresses and speed

The first byte after START contains the device address. Seven-bit addresses are
the most common; the datasheet lists both the 7-bit address and the shifted
8-bit write/read forms. Many chips let you change the low address bits with
external pins so several identical devices can coexist on one bus.

Common speed grades are:

- Standard mode: 100 kHz
- Fast mode: 400 kHz
- Fast mode plus: 1 MHz

Higher-speed modes exist but are less common in hobby projects.

## Key details / values / failure signatures

- I2C needs pull-up resistors on SDA and SCL. Many breakout boards include them;
  if several boards each add pull-ups, the combined resistance may become too
  low for the bus.
- Pull-ups must go to the logic voltage the devices expect. Do not pull a 3.3 V
  bus up to 5 V.
- I2C is half duplex and much slower than SPI. It is used for control registers,
  not for continuous audio streams.
- Many audio codecs use a completely separate bus for audio: I2C carries the
  configuration writes, while I2S carries samples.
- A 7-bit address such as `0x0A` is often written as `0x14` (write) and `0x15`
  (read) in 8-bit form. Mixing conventions is a common source of confusion.
- A device that does not ACK may be unpowered, wired to the wrong pins, using a
  different address, or holding a shared line low.
- If both lines sit low, check for a missing pull-up, a short, or a device stuck
  mid-transaction.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Nothing ACKs | Wrong address, missing pull-ups, swapped SDA/SCL, no common ground |
| Bus randomly freezes | Clock stretching, noise, or one device holding a line |
| Works at 100 kHz but not 400 kHz | Excessive capacitance, weak pull-ups, long wires |
| Device responds but settings do nothing | Wrong register map or writing to the wrong bus/address |

## Related concepts

- [SGTL5000](../components/sgtl5000.md) — audio codec configured over I2C and
  streamed over I2S.
- [SPI](spi.md) — higher-speed bus with chip selects instead of addressing.
- [I2S](i2s.md) — digital audio bus that carries samples, not registers.
- [Common ground](../power/common_ground.md) — all devices on the bus need a
  shared voltage reference.

## Sources



- NXP UM10204 I2C-bus specification and user manual
- NXP SGTL5000 datasheet
- PJRC Teensy 4.1 documentation

## Used in

### BridgeAble

- [BridgeAble 03 — Pins Deep Dive](../../../laboratory/arduino/BridgeAble/lessons/03_pins_deep_dive.md)
  — the Audio Shield's I2C codec-control pins and their separation from the I2S
  audio pins.
- [BridgeAble 04 — Audio Path and Codec](../../../laboratory/arduino/BridgeAble/lessons/04_audio_path_and_codec.md)
  — enabling the SGTL5000, selecting line-in, and setting headphone volume over
  the codec control interface.
