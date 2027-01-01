---
title: PlatformIO
area: software/build_systems
status: sourced
related: [build_process, cmake, interrupts]
sources: ["PlatformIO Documentation — platformio.ini project configuration", "PlatformIO Documentation — PlatformIO Core CLI", "PJRC Teensy 4.1 documentation"]
---

# PlatformIO

## Plain-language definition

PlatformIO is a development ecosystem for embedded systems. It manages project
configuration, board/platform toolchains, library dependencies, building,
uploading firmware, and serial monitoring, usually driven by a `platformio.ini`
file and the `pio` command-line tool.

## What it is / why it exists

Microcontroller projects depend on many moving parts: compiler toolchains for a
specific architecture, board definitions, framework versions (Arduino,
ESP-IDF, Zephyr, etc.), and external libraries. Wiring these up by hand differs
per platform and is easy to break when versions drift.

PlatformIO provides a project-level configuration and package manager that
centralizes:

- **Platform** (architecture/vendor SDK, e.g. Teensy, ESP32, STM32)
- **Board** (pin map, upload protocol, MCU settings)
- **Framework** (Arduino, CircuitPython-related tooling, vendor SDKs)
- **Environments** (named build/upload configurations, including debug/release
  variants)
- **Libraries** (the `lib_deps` dependency list, optionally version- or
  commit-pinned)

It is also usable in CI because `pio run` can build without a connected board.

## How it works

### Project configuration

A PlatformIO project usually has a `platformio.ini` file at its root:

```ini
[env:teensy41]
platform = teensy
board = teensy41
framework = arduino
monitor_speed = 115200
lib_deps =
    https://github.com/.../SomeLibrary.git#<commit>
    some_library@1.2.3
```

- `[env:name]` defines an environment; multiple environments allow different
  boards or build variants.
- `platform`, `board`, and `framework` select the target toolchain and SDK.
- `lib_deps` lists libraries. Pinning commits/tags makes builds reproducible and
  makes upgrades deliberate.
- Build flags, include paths, monitor speed, upload speed, and debug options can
  be set per environment or shared via `[env]` sections.

### Build, upload, and monitor

Common commands:

```sh
pio run                 # compile/link firmware for the active environment
pio run -t upload       # build and upload to a connected board
pio device monitor      # open serial monitor (baud from monitor_speed)
pio run -t clean        # remove build artifacts
```

PlatformIO stores build output and downloaded packages under `.pio/` (project
local) and a shared core directory in the user profile. Generated build output
should be ignored by version control; source, configuration, and pinned
dependency references belong in git.

### Libraries and reproducibility

Dependencies can be installed from the registry, Git URLs, or local paths.
Pinning exact versions or commits is important for reproducible firmware:
otherwise a fresh checkout can silently pull a newer library with changed
behavior or incompatible APIs. Updating a pin should be a deliberate,
testable change.

Some embedded frameworks generate code (for example UI builders exporting C
files) that is compiled by PlatformIO. Keep the generated code's source project
as the source of truth and avoid hand-editing generated files.

## Key details / values / failure signatures

- **`.pio/` is build/cache output:** ignore it in git; delete/clean when stale
  builds misbehave.
- **Pinned dependencies:** commit/tag pins make builds repeatable; floating
  versions drift.
- **Multiple environments:** useful for boards/variants, but each environment
  may compile separately and take disk/time.
- **Upload needs hardware and permissions:** a clean build does not mean upload
  succeeds; check board connection, bootloader mode, port permissions, and
  power.
- **CLI vs IDE:** VS Code/PlatformIO IDE uses the same project config; helper
  environments may not have PlatformIO installed, so document manual `pio`
  commands.
- **Generated UI/code:** do not edit generated files in place; regenerate from
  the design tool.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Build fails after pulling latest | Unpinned library changed API/behavior |
| "Board not found" / upload fails | Wrong board/port, cable, permissions, or bootloader mode |
| Works on one machine, not another | Toolchain/library versions not pinned or cache stale |
| Huge git diffs/build folder noise | `.pio/` not ignored |
| Serial output missing | Wrong baud rate, port, or monitor command |
| Generated files overwritten | Hand-edited generated output instead of source project |

## Related concepts

- [The Build Process](build_process.md) — compile/link/upload stages in the
  broader build pipeline.
- [CMake](cmake.md) — another build-system generator used for desktop/C++
  projects.
- [Interrupts](../interrupts.md) — common embedded firmware concept in
  PlatformIO-built projects.

## Sources

- PlatformIO Documentation — `platformio.ini` project configuration.
- PlatformIO Documentation — PlatformIO Core CLI.
- PJRC Teensy 4.1 documentation.

## Used in

### BridgeAble

- [BridgeAble 08 — Build, Flash, and Repository](../../../laboratory/arduino/BridgeAble/lessons/08_build_flash_and_repo.md)
  — PlatformIO project layout, pinned libraries, build/upload/monitor commands,
  and generated UI files.
- [BridgeAble build and flash notes](../../../laboratory/arduino/BridgeAble/docs/build_and_flash.md)
  — project-specific build and flash instructions.
