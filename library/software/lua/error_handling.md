---
title: Error Handling with pcall in Lua
area: software/lua
status: sourced
related: [transactional_edits, resource_lifecycle, tables]
sources: ["Roberto Ierusalimschy, Programming in Lua, 4th edition", "Lua 5.4 Reference Manual"]
---

# Error Handling with pcall in Lua

## Plain-language definition

Lua reports runtime errors by raising an error value that unwinds the call stack
unless caught. `pcall(function, ...)` calls a function in protected mode and
returns a success boolean followed by either the function's results or the error
value.

## What it is / why it exists

Scripts interact with host APIs, files, and user data that can fail. Some
failures return error codes; others raise Lua errors (calling a nil function,
bad argument types, explicit `error()`). Uncaught errors abort the current
script or callback, skipping cleanup and potentially leaving a multi-step
operation half-done.

`pcall` lets a script catch an error, run cleanup/rollback, and present a
readable message. It is especially important around destructive operations that
modify several fields or objects.

## How it works

### Protected call and return convention

```lua
local ok, result = pcall(function()
    -- code that might raise an error
    return "finished"
end)

if not ok then
    -- result is the error value (often a string)
else
    -- result is the function's return value
end
```

- On success: `ok == true`, remaining values are the function's returns.
- On failure: `ok == false`, the next value is the error object.

For multiple success values, collect them: `local ok, a, b = pcall(fn)`. For
functions that already return `false, "message"` on expected validation failures,
that explicit pattern is often better than raising; use `pcall` for unexpected
errors or host calls that may raise.

### Cleanup and rollback

Cleanup must run whether or not the protected work succeeds. In host script
languages without `finally`, put cleanup after `pcall` and ensure every return
path reaches it, or wrap the whole operation in a helper function that handles
both paths. Example lifecycle:

```text
begin transaction / acquire resources
ok, result = pcall(work)
always close transaction / release resources
if not ok then rollback / report error
```

If the work performed structural changes before failing, `pcall` alone does not
undo them; the caller must explicitly restore saved values or ask the host to
roll back an undo block.

### Error values and re-raising

`error(value, level)` can raise a string or any Lua value (often a table with
context). `pcall` returns that value unchanged. If a lower layer catches an error
but cannot recover, it can clean up and re-raise with `error(err)` to preserve
the failure for an outer handler. Avoid losing the original message; adding
context should retain enough detail to diagnose the failure.

### Validation vs exceptions

Expected user mistakes (no selection, invalid range, unsupported file type)
are usually best handled as explicit validation with clear return values and
messages. Reserve `pcall` for unexpected failures in host calls/multi-step
operations. Mixing both is fine: validate inputs first, then protect the
mutation block.

## Key details / values / failure signatures

- **`pcall` catches Lua errors, not all host side effects:** if a host call
  partially mutates then raises, you still need rollback.
- **Return arity:** `local ok, a, b = pcall(fn)` works for multiple returns; a
  failure provides only `false, err`.
- **Cleanup still required:** always close undo blocks, release handles, and
  restore refresh flags after `pcall`, regardless of result.
- **Don't swallow errors:** an empty failure branch hides bugs; report or rethrow
  unexpected errors.
- **Error messages:** include operation context and whether rollback succeeded.
- **Performance:** `pcall` is cheap enough around user actions; avoid using it in
  tight per-sample loops.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Script aborts and leaves partial edit | No `pcall`/rollback around multi-step mutation |
| Error hidden with no feedback | Failure branch ignores error value |
| Rollback attempted but undo block still open | Cleanup skipped on failure path |
| Multiple return values lost | Capturing only first result from `pcall` |
| `pcall` used for normal validation | Should return explicit validation errors instead |

## Related concepts

- [Transactional Edits and Undo Rollback](../engineering/transactional_edits.md) —
  the rollback/cleanup pattern that often uses `pcall`.
- [Resource Lifecycle and Cleanup](../engineering/resource_lifecycle.md) —
  releasing handles and buffers on success and failure paths.
- [Tables in Lua](tables.md) — multiple returns and structured error data often
  use tables.

## Sources



- Roberto Ierusalimschy, Programming in Lua, 4th edition
- Lua 5.4 Reference Manual

## Used in

### PaceMaker

- [PaceMaker 08 — Cut & Scoot: Splitting, Deleting, and Reflowing](../../../laboratory/coding/reaper/PaceMaker/lessons/08_cut_and_scoot.md)
  — `pcall` wraps the multi-step split/delete/move operation; failure triggers
  undo rollback and a user-facing message.
- [PaceMaker 07 — Trim Clip Edges Safely](../../../laboratory/coding/reaper/PaceMaker/lessons/07_trim_clip_edges_safely.md)
  — explicit `false, message` validation returns for expected refusal cases.
