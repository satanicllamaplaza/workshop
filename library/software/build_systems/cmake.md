---
title: CMake
area: software/build_systems
status: sourced
related: [build_process, platformio, github_actions]
sources: ["Kitware, CMake documentation", "Craig Scott, Professional CMake: A Practical Guide", "Kitware, CMake Tutorial"]
---

# CMake

## Plain-language definition

CMake is a build-system generator: you describe a project's targets,
dependencies, and build rules in `CMakeLists.txt`, and CMake generates the files
for a lower-level tool (Make, Ninja, Visual Studio, Xcode) that compiles and
links the code.

## What it is / why it exists

C++ projects need to work across different compilers, linkers, and operating
systems. Writing Makefiles or IDE project files by hand means duplicating
compiler flags and dependency logic for each platform. CMake provides:

- one project description (`CMakeLists.txt`) that is mostly platform-neutral;
- **configure** step (turn descriptions into native build files) and **build**
  step (run those files);
- built-in dependency discovery (`find_package`, `find_library`, `pkg-config`
  modules);
- install and packaging support (CPack), testing integration (CTest), and
  `CMakePresets.json` for reusable configure/build presets.

## How it works

### Project and targets

A minimal project:

```cmake
cmake_minimum_required(VERSION 3.16)
project(myapp VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(OpenCV REQUIRED COMPONENTS core imgcodecs imgproc)

add_executable(myapp src/main.cpp src/other.cpp)
target_include_directories(myapp PRIVATE src)
target_link_libraries(myapp PRIVATE ${OpenCV_LIBS})
target_compile_definitions(myapp PRIVATE APP_VERSION="${PROJECT_VERSION}")
```

Modern CMake centers on **targets** (`add_executable`, `add_library`) and
properties attached to them (`target_include_directories`,
`target_link_libraries`, `target_compile_options`, `target_compile_definitions`).
Consumers inherit the right usage requirements instead of relying on global
flags.

### Configure and build

Typical out-of-source build:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

- `cmake -S . -B build` creates `build/` and generates native build files.
- `cmake --build build` invokes the chosen generator (Make/Ninja/etc.).
- Re-running configure is needed when cache settings, build files, or declared
  configure dependencies change.

A **generator expression** (for example `$<CONFIG>`) or target properties can
handle per-configuration flags without hard-coded compiler paths.

### Finding dependencies

`find_package(OpenCV REQUIRED COMPONENTS core imgcodecs imgproc)` locates a
package/config module and sets variables/targets such as `OpenCV_INCLUDE_DIRS`
and `OpenCV_LIBS` (modern packages export namespaced targets like
`OpenCV::core`). `find_package(Curses)` discovers ncurses; `set(CURSES_NEED_WIDE
TRUE)` requests the wide-character build.

### Configure-time generation

CMake can run commands while configuring—not while compiling—using `file(...)`,
`execute_process`, and `configure_file`. A common pattern is embedding an asset
or generating a header from a data file. Register the input as a configure
dependency so edits trigger reconfiguration:

```cmake
set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS
             "${CMAKE_CURRENT_SOURCE_DIR}/assets/foo.png")
```

### Install and package

`install(TARGETS ... RUNTIME DESTINATION bin)` and `install(FILES ... DESTINATION
share/doc/...)` define what `cmake --install build --prefix ...` copies.
**CPack** generates packages from install rules; for example `DEB` packages can
use `CPACK_PACKAGE_*` metadata and `CPACK_DEBIAN_PACKAGE_SHLIBDEPS ON` to compute
shared-library dependencies.

## Key details / values / failure signatures

- **Out-of-source build:** use a separate `build/` directory and keep it in
  `.gitignore`; never edit generated files there by hand.
- **Target-based usage:** prefer `target_*` commands over global
  `include_directories`/`link_libraries`; dependencies propagate correctly and
  keep builds composable.
- **Configure vs build:** changes to `CMakeLists.txt` usually trigger configure
  automatically; generated files need proper dependencies or reconfiguration.
- **Version linkage:** set `project(... VERSION x.y.z)`, pass
  `${PROJECT_VERSION}` into the binary via a compile definition, and match git
  release tags to it.
- **Packaging metadata:** `CPACK_DEBIAN_PACKAGE_SHLIBDEPS` computes library
  dependencies, but ABI still depends on the build machine/distribution.
- **Cache:** `CMakeCache.txt` stores configure choices; stale caches can cause
  confusing failures, so a fresh build directory is a useful diagnostic.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Could not find package | Dependency not installed or `CMAKE_PREFIX_PATH` wrong |
| Compile works, link fails | Target not linked to library or wrong target name |
| Changes to generated input ignored | Missing configure/build dependency or stale build dir |
| Binary version differs from tag | `PROJECT_VERSION` not updated or macro not wired |
| Install misses docs/binary | Missing `install()` rules |
| Package built on one distro fails elsewhere | Shared-library ABI/version mismatch |

## Related concepts

- [The Build Process](build_process.md) — compile, link, install, and package
  stages that CMake orchestrates.
- [PlatformIO](platformio.md) — another embedded-oriented build system with its
  own project configuration.
- [GitHub Actions](../version_control/github_actions.md) — runs CMake configure
  and build steps in CI.

## Sources

- Kitware, *CMake documentation*.
- Craig Scott, *Professional CMake: A Practical Guide*.
- Kitware, *CMake Tutorial*.

## Used in

### DeadPixel

- [DeadPixel 10 — Build, Packaging, and Release](../../../laboratory/coding/lomo_labs/deadpixel/lessons/10_build_packaging_and_release.md)
  — C++17 target, dependency discovery, logo embedding at configure time,
  install rules, CPack `.deb`, and CI/release workflows.
- [DeadPixel README](../../../laboratory/coding/lomo_labs/deadpixel/README.md)
  — build, install, and local packaging commands.
