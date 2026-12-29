---
title: Resource Lifecycle and Cleanup
area: software/engineering
status: sourced
related: [audio_accessors, error_handling, transactional_edits, state_invalidation]
sources: ["C++ Core Guidelines — Resource management", "Python documentation — Context Managers (with statement)", "Linux man-pages — close(2)"]
---

# Resource Lifecycle and Cleanup

## Plain-language definition

A resource lifecycle is the set of stages an acquired resource goes through:
create/acquire it, use it, and release/destroy it on every path, including when
errors occur. Examples include file handles, audio readers, buffers, database
connections, and lock objects.

## What it is / why it exists

Some things in a program are not automatically managed as ordinary values. They
hold operating system or host resources, keep memory pinned, or lock state. If
they are not released:

- handles/memory leak over repeated operations;
- stale readers may continue accessing data;
- locks remain held and block other work;
- cleanup code may run twice or on a freed object.

Explicit lifecycle management makes ownership clear: whoever creates or acquires
the resource is responsible for releasing it reliably.

## How it works

### Acquire, use, release

A robust pattern:

1. **Acquire** the resource and check for failure.
2. **Use** it inside a bounded scope where possible.
3. **Release** it in a cleanup path that always runs — on success, early return,
   and failure.

Languages with deterministic destructors or `defer`/`finally` make this easier.
In Lua, you often write an explicit cleanup function and call it on every exit
path, or wrap work in `pcall` and invoke cleanup afterward.

### Initialization and failure

If creating a resource fails, do not treat it as usable. Return an error or a
fallback that does not pretend the resource exists. If a multi-step setup fails
partway, release whatever was already acquired.

### Reacquisition

A long-lived resource (for example an audio accessor) should be cleaned up before
creating a replacement. Otherwise each refresh leaves the old resource alive.
Temporary per-operation resources (refinement readers) should be released as
soon as the operation finishes rather than lingering for the session.

### Ownership and invalidation

If a cache or state snapshot owns a resource, invalidating the state should
release the resource. Use validity checks (handles/pointers) before access when
the host can invalidate objects externally. Avoid sharing ownership ambiguously;
prefer one clear owner responsible for release.

### Double release and stale use

Cleanup functions should be safe if called when nothing is held (set handle to
nil after release). After release, never use the old handle; reset references so
accidental use fails safely instead of hitting freed memory.

## Key details / values / failure signatures

- **Release on all paths:** success, validation failure after acquire, read
  failure, exception, user cancellation.
- **Idempotent cleanup:** check handle before release; set to nil afterward.
- **Bounded lifetimes:** acquire close to use and release immediately; avoid
  letting temporary resources live until script exit.
- **Error propagation:** cleanup should not mask the original error; report both
  if cleanup itself fails.
- **Host handles:** APIs like REAPER accessors require explicit destroy calls;
  garbage collection is not enough.
- **Buffers:** reusable buffers should be cleared before each use; ownership stays
  with the single caller.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Memory/handle growth during long sessions | Resource acquired repeatedly without release |
| Crashes or garbled audio after refresh | Using freed/stale accessor or pointer |
| Script hangs after error | Lock/handle not released on failure path |
| Cleanup crashes | Releasing same handle twice or invalid pointer |
| Stale data after invalidation | Resource not released when cache cleared |

## Related concepts

- [REAPER Audio Accessors](../reaper/audio_accessors.md) — concrete host resource
  that must be destroyed and recreated between scans.
- [Error Handling with pcall](../lua/error_handling.md) — catching failures so
  cleanup and rollback can run.
- [Transactional Edits and Undo Rollback](transactional_edits.md) — restoring
  state after a failed multi-step operation.
- [State Invalidation and Stale-Data Guards](state_invalidation.md) — releasing
  resources owned by invalidated caches.

## Sources



- C++ Core Guidelines — Resource management
- Python documentation — Context Managers (with statement)
- Linux man-pages — close(2)

## Used in

### PaceMaker

- [PaceMaker 03 — Reading Audio: Accessors and RMS Windows](../../../laboratory/coding/reaper/PaceMaker/lessons/03_reading_audio_accessors_and_rms_windows.md)
  — creating, clearing, and destroying the scan accessor on success and read
  failure paths.
- [PaceMaker 05 — Intelligent Boundary Refinement](../../../laboratory/coding/reaper/PaceMaker/lessons/05_intelligent_boundary_refinement.md)
  — temporary refinement accessor destroyed after boundary searches.
