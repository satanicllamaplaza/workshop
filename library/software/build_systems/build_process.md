---
title: The Build Process (Compile, Link, and Package)
area: software/build_systems
status: sourced
related: [cmake, platformio, github_actions]
sources: ["GCC online documentation — Invoking GCC", "GNU Make Manual (GNU Project)", "John R. Levine, Linkers and Loaders", "Kitware, CMake documentation"]
---

# The Build Process (Compile, Link, and Package)

## Plain-language definition

A build turns source files and resources into something runnable or installable.
For compiled languages it usually means preprocessing, compiling source files to
object files, linking those objects with libraries into an executable or
library, and optionally packaging/installing the result.

## What it is / why it exists

Computers execute machine code, not source code. A compiler translates each
source file; a linker combines object files, resolves symbols, and connects
library code into a final binary. Larger projects add resource embedding, code
generation, tests, multiple configurations, and install/package steps.

A **build system** automates this sequence: it tracks inputs, dependencies, and
flags, runs compiler/linker commands in the right order, and skips work whose
inputs have not changed. Without one, builds become long shell scripts that are
hard to reproduce and easy to break.

## How it works

### The basic pipeline

```text
source files + headers + generated files
        │
        ▼
 preprocess / compile ──► object files (.o / .obj)
        │
        ▼
 link with libraries ──► executable or library
        │
        ▼
 tests / install / package ──► artifact (binary, tarball, .deb, ...)
```

- **Preprocessing/compilation:** each translation unit is checked and turned
  into object code. Compiler flags control language standard, warnings,
  optimization level, include paths, and defines.
- **Linking:** combines objects and resolves symbols. Libraries may be linked
  statically (code copied into the artifact) or dynamically (runtime dependency
  on shared libraries).
- **Post-build work:** tests, stripping, resource embedding, packaging, and
  install rules.

### Build systems and configurations

Tools such as Make, Ninja, CMake, Meson, and PlatformIO describe targets,
dependencies, and commands. CMake generates files for a lower-level build tool;
Make/Ninja execute compile/link steps. Build systems commonly support:

- **Out-of-source builds:** build artifacts live in a separate directory (for
  example `build/`) so the source tree stays clean.
- **Multiple configurations:** Debug with symbols and low optimization; Release
  with optimization and fewer debug checks.
- **Dependency discovery:** finding installed libraries and headers or fetching
  pinned versions.
- **Incremental builds:** only rebuild changed inputs and their dependents.

### Generated files and reproducibility

Builds may generate headers/sources from data (embedded images, protocol tables,
UI code). Generation belongs in the build graph, with declared inputs and
outputs so changes trigger regeneration. Reproducibility depends on pinned
toolchains/dependencies, explicit flags, and avoiding hidden machine-specific
state.

## Key details / values / failure signatures

- **Debug vs Release:** optimization changes performance; debug symbols help
  debugging. A bug that appears only in Release may be undefined behavior,
  optimization-sensitive code, or a missing flag.
- **Include paths and libraries:** correct headers plus missing link libraries
  produce compile vs link errors respectively.
- **Static vs shared linking:** static binaries are more self-contained but
  larger; dynamic binaries need matching runtime libraries on the target
  machine. Version/ABI mismatches can make a binary fail to start.
- **Clean source tree:** ignoring `build/`, generated files, and IDE caches
  keeps diffs meaningful. Some generated code is committed intentionally as
  build output; decide and document.
- **Warnings:** `-Wall -Wextra` (and similar) catch bugs early, but a clean build
  does not guarantee correct behavior; tests and hardware checks still matter.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| "No such file or header" | Missing include path or dependency |
| "Undefined reference" at link | Missing object/library or declaration/definition mismatch |
| Binary fails to start on another machine | Missing or ABI-mismatched shared libraries |
| Rebuild does not pick up changes | Missing dependency declared in build graph |
| Works in Debug, fails in Release | Undefined behavior or optimization-sensitive bug |
| Long clean builds every time | Dependencies or outputs not tracked incrementally |

## Related concepts

- [CMake](cmake.md) — a build-system generator that describes targets and
  dependencies in `CMakeLists.txt`.
- [PlatformIO](platformio.md) — an embedded build/upload ecosystem built around
  `platformio.ini` and toolchains for microcontrollers.
- [GitHub Actions](../version_control/github_actions.md) — CI service that runs
  builds and tests automatically.

## Sources

- GCC online documentation — Invoking GCC.
- GNU Make Manual.
- John R. Levine, *Linkers and Loaders*.
- Kitware, CMake documentation.

## Used in

### DeadPixel

- [DeadPixel 10 — Build, Packaging, and Release](../../../laboratory/coding/lomo_labs/deadpixel/lessons/10_build_packaging_and_release.md)
  — CMake configure/build, install, CPack packaging, and CI/release artifact
  production.
- [DeadPixel README](../../../laboratory/coding/lomo_labs/deadpixel/README.md)
  — local build, install, and package commands.

### BridgeAble

- [BridgeAble 08 — Build, Flash, and Repository](../../../laboratory/arduino/BridgeAble/lessons/08_build_flash_and_repo.md)
  — building and flashing firmware with a pinned embedded toolchain.
