---
title: Interrupts
area: software
status: sourced
related: [debouncing, quadrature_encoding, rotary_encoder]
sources: ["PJRC Teensy 4.1 documentation", "ARM, Cortex-M7 Processor Technical Reference Manual", "Joseph Yiu, The Definitive Guide to ARM Cortex-M3 and Cortex-M4 Processors, 3rd ed."]
---

# Interrupts

## Plain-language definition

An interrupt is a hardware or software event that makes the processor pause its
current code, run a short handler function, and then resume where it left off.
Interrupts let a microcontroller react immediately to a pin change or timer
without constantly checking it in the main loop.

## What it is / why it exists

If the main loop polls an input, it can only notice a change when it next comes
around. A fast pulse might be missed, and a slow or blocking loop adds delay. An
interrupt is triggered by the hardware as soon as the event occurs, so the
processor responds within a bounded latency.

Interrupts are used for:

- Edge-triggered inputs such as rotary encoder channels and pulse sensors.
- Timers and periodic control loops.
- Data-ready signals from converters or sensors.
- Communication peripherals (UART, SPI, I2C) that need service between bytes.

The benefit is responsiveness and efficiency: the processor does not spend time
polling an event that rarely happens. The cost is concurrency. The interrupt
handler can run at any time between main-loop instructions, so it must not
break data the main loop is using or take so long that the rest of the system
stalls.

## How it works

### Triggering and execution

A peripheral detects an event (for example, a rising edge on a GPIO pin), sets a
status flag, and requests an interrupt from the processor. If interrupts are
enabled and the handler is allowed to run, the processor saves its current
context, jumps to the interrupt service routine (ISR), executes it, clears the
event flag as required, and returns to the interrupted instruction.

Key properties:

- **Trigger type:** edge (rising, falling, or both) versus level-sensitive. A
  stuck level can re-enter the ISR continuously if the source is not cleared.
- **Priority:** some interrupts can preempt others. High-priority ISRs should be
  very short.
- **Latency:** the time from event to handler execution; it depends on current
  interrupt masking and higher-priority activity.
- **Masking:** short critical sections can disable interrupts, but keep them
  minimal or events may be missed.

On microcontroller boards such as the Teensy, pin-change interrupts are usually
attached per pin with a mode (`RISING`, `FALLING`, `CHANGE`) and a handler
function. Timer and peripheral interrupts are configured similarly.

### ISR rules

An ISR is not ordinary code. It shares state with the main program and can run
between any two instructions. Good practice:

- Keep it **short**: set a flag, update a counter, or push a byte into a
  ring buffer, then return.
- Do not call blocking functions, busy-wait delays, or heavy printing.
- Do not allocate memory dynamically.
- Any variable shared with the main loop and changed in an ISR should be
  `volatile` so the compiler reloads it instead of caching it.
- Protect multi-byte shared data with a critical section or use an atomic
  snapshot so the main loop never reads a half-updated value.
- Clear the interrupt flag or acknowledge the peripheral as required.
- Configure inputs and pull-ups before enabling the interrupt; an unconnected
  pin can generate noise edges.

For a mechanical switch or encoder, contact bounce means one physical action can
produce several edges and therefore several interrupts. The handler must filter
bounce (using timestamps or a state machine) or the counts will be wrong. Fast
rotation of both encoder channels is a good example of why the ISR should avoid
slow debounce loops: the loop would block the other edges it is supposed to
count.

### Interrupts versus polling

Polling is simpler and predictable: the loop runs at a known rate and shared
data has no concurrency hazard. Interrupts are better when an event is brief,
when response latency matters, or when polling would waste processor time. Many
designs use both: an ISR captures edges into a queue, and the main loop or a
periodic task performs the slower logic.

## Key details / values / failure signatures

- ISR execution time contributes to overall interrupt latency; keep handlers
  tiny and defer work to the main loop.
- A `volatile` flag is the simplest ISR-to-main communication, but a flag can
  miss events if they occur faster than the loop handles them. Use a counter or
  ring buffer for streams.
- Do not disable interrupts for long periods; timers, serial, and other
  peripherals may lose data.
- A pin-change interrupt on an unbounced switch or floating input can fire many
  times per physical press.
- Some pins or peripherals share interrupt vectors; check the microcontroller's
  pin capability table before assigning an interrupt.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Main loop stalls or serial output drops | ISR too long, blocking delay, or too many interrupts |
| Counts are wrong or jump | Bounce/noise triggers extra edges, or shared variable is not protected |
| Interrupt never fires | Wrong pin capability, edge mode, or interrupt not enabled |
| Fires continuously | Level-triggered source not cleared, or floating input toggling |
| Occasional corrupted value | Main loop reads multi-byte state while ISR is updating it |
| Fast rotation loses steps | Slow ISR or blocking debounce blocking the other channel's edges |

## Related concepts

- [Debouncing](debouncing.md) — filtering contact bounce on interrupt-driven
  inputs.
- [Quadrature Encoding](quadrature_encoding.md) — decoding A/B signals, often
  on both-edge pin interrupts.
- [Rotary Encoder](../electronics/components/rotary_encoder.md) — a common
  mechanical input that benefits from interrupt handling.

## Sources



- PJRC Teensy 4.1 documentation
- ARM, Cortex-M7 Processor Technical Reference Manual
- Joseph Yiu, The Definitive Guide to ARM Cortex-M3 and Cortex-M4 Processors, 3rd ed.

## Used in

### BridgeAble

- [BridgeAble 03 — Pins Deep Dive](../../laboratory/arduino/BridgeAble/lessons/03_pins_deep_dive.md)
  — choosing interrupt-capable pins 2/3 for rotation and polling pin 4 for the
  switch.
- [BridgeAble 06 — UI, Controls, and Serial Console](../../laboratory/arduino/BridgeAble/lessons/06_ui_controls_and_serial.md)
  — both encoder channels interrupt-driven with a Gray-code transition table
  and debounced switch handling.
