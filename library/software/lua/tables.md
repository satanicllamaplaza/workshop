---
title: Tables in Lua
area: software/lua
status: sourced
related: [scoping_and_closures, error_handling]
sources: ["Roberto Ierusalimschy, Programming in Lua, 4th edition", "Lua 5.4 Reference Manual"]
---

# Tables in Lua

## Plain-language definition

Tables are Lua's only built-in compound data structure. The same table type
serves as an array, a dictionary/map, a record/struct, and even an object or
module.

## What it is / why it exists

Lua has no separate array, list, dictionary, class, or struct syntax. A table is
an associative array mapping keys (except `nil`) to values. Integer keys make it
behave like an array; string keys make it behave like a record or dictionary.
This simplicity keeps the language small while supporting most data modeling
needs.

In scripting projects, tables hold configuration records, measurement arrays,
state snapshots, coordinate segments, and module namespaces.

## How it works

### Arrays are 1-based

```lua
local measurements = {}
measurements[1] = { offset = 0, rms_db = -60 }
measurements[2] = { offset = 0.01, rms_db = -42 }
```

Lua arrays conventionally start at index 1. `#measurements` returns the length of
a sequence (when there are no holes). `ipairs(t)` iterates `1, 2, ...` until the
first `nil`; `pairs(t)` iterates all keys in unspecified order.

### Records and dictionaries

```lua
local region = {
    start_offset = 1.25,
    end_offset = 1.70,
    length = 0.45,
}

local settings = {
    threshold_db = -55,
    intelligent_boundaries = true,
}
```

Read/write with `t.key` or `t["key"]`. Keys can be strings, numbers, booleans,
tables, or functions. Setting a key to `nil` deletes it.

### Nested structures and references

Tables hold references. Assigning a table to another variable or storing it in
another table shares the same underlying table; modifying one modifies all
references. Copying requires an explicit shallow/deep copy. This is useful for
shared state but dangerous when snapshots are needed — a "snapshot" that shares
nested records is not isolated from later changes.

### Tables as modules/namespaces

A common Lua pattern is a local table filled with functions and fields, returned
at the end of a file. It avoids polluting globals and provides a namespace. In
single-file scripts, local tables group state and functions logically.

## Key details / values / failure signatures

- **`#t` and holes:** length operator is only well-defined for sequences without
  `nil` holes. Use explicit counters or non-nil sentinels when removing items.
- **Iteration order:** `pairs` order is unspecified; do not depend on it for
  ordered output. Sort keys or use an array when order matters.
- **Reference semantics:** passing a table passes a reference; changes inside a
  function affect the caller's table unless copied.
- **Mixed keys:** a table can mix array and string keys, but `#` and `ipairs`
  only see the contiguous integer part.
- **Performance:** repeated `table.insert`/`remove` are fine for moderate lists;
  for large frequent edits, preallocate or use index pointers.
- **Nil values:** storing `nil` removes the key; cannot represent an explicit
  "missing" marker in an array without breaking sequence iteration.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Loop skips items | `nil` hole in an array iterated with `ipairs` |
| Output order changes between runs | Relying on `pairs` order |
| Snapshot changes when original is edited | Shared nested table reference |
| `#list` unexpectedly wrong | Non-contiguous integer keys or removed elements |
| Copy is incomplete | Shallow copy leaves nested tables shared |

## Related concepts

- [Scope and Closures in Lua](scoping_and_closures.md) — how local variables and
  functions capture table references.
- [Error Handling with pcall in Lua](error_handling.md) — returning success and
  error data (often as multiple returns or tables).

## Sources



- Roberto Ierusalimschy, Programming in Lua, 4th edition
- Lua 5.4 Reference Manual

## Used in

### PaceMaker

- [PaceMaker 02 — REAPER Data Model and ReaScript Basics](../../../laboratory/coding/reaper/PaceMaker/lessons/02_reaper_data_model_and_rescript_basics.md)
  — measurement and region arrays stored as tables of records.
- [PaceMaker 08 — Cut & Scoot: Splitting, Deleting, and Reflowing](../../../laboratory/coding/reaper/PaceMaker/lessons/08_cut_and_scoot.md)
  — arrays of boundary points and segment records driving the edit.
