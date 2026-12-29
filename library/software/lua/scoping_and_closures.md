---
title: Scope and Closures in Lua
area: software/lua
status: sourced
related: [tables, error_handling, rescript_lifecycle]
sources: ["Roberto Ierusalimschy, Programming in Lua, 4th edition", "Lua 5.4 Reference Manual"]
---

# Scope and Closures in Lua

## Plain-language definition

Scope determines where a variable name is visible. Lua uses lexical (static)
scope: a local variable is visible in the block where it is declared and in
nested blocks/functions defined inside that block. A closure is a function that
captures and uses local variables from its enclosing scope even after that scope
has finished executing.

## What it is / why it exists

Lua encourages local variables and first-class functions. Functions can be
stored in variables/tables, passed as callbacks, and returned from other
functions. When a function references a local from an outer scope, Lua keeps
that variable alive as an **upvalue**. This enables callbacks that remember
state (event loops, timers, per-frame UI functions) without globals.

Without understanding scope, scripts leak globals, accidentally capture loop
variables, or create functions that share mutable state unexpectedly.

## How it works

### Locals and blocks

```lua
local function process()
    local total = 0            -- visible below in this function block
    for i = 1, 10 do
        local doubled = i * 2  -- visible only inside the loop body
        total = total + doubled
    end
    return total
end
```

An unqualified assignment to a new name creates a global unless a local with
that name is in scope. Always use `local` for script state and helpers. Locals
are also faster to access than globals.

### Forward declarations and mutual references

Lua evaluates top-to-bottom. If function A calls function B defined later, B
must be declared first:

```lua
local analyze, render
analyze = function() render() end
render  = function() end
```

`local analyze, render` reserves local slots that later function assignments
fill. This pattern appears in scripts with mutually recursive helpers and in
state machines whose helpers reference callbacks assigned later.

### Closures and upvalues

```lua
local function make_counter()
    local n = 0
    return function()
        n = n + 1
        return n
    end
end
```

The inner function captures `n`; each call sees and updates the same upvalue.
Closures are how a deferred frame callback keeps its state between calls when
state is not stored in a module-level variable.

### Loop-variable capture

In Lua versions where loop variables are reused by closures, creating functions
inside a loop can capture the same variable and all see the final value. A
common fix is to localize a copy inside the iteration:

```lua
for i = 1, n do
    local index = i
    callbacks[i] = function() return index end
end
```

### Module pattern

A file can define locals and return a table of public functions. Private helpers
remain locals, public API is exposed through the returned table. This keeps the
global environment clean and makes dependencies explicit.

## Key details / values / failure signatures

- **Accidental globals:** forgotten `local` creates global state shared across
  scripts in the same Lua state.
- **Upvalue lifetime:** captured locals live as long as the closure; large
  structures captured unintentionally stay in memory.
- **Shared mutable captures:** multiple closures capturing the same table share
  changes; copy if independent state is needed.
- **`local function name` vs `local name = function`:** `local function f`
  allows recursion because the local is in scope inside the body; the assignment
  form evaluates the function before assigning and does not.
- **Chunk scope:** the top-level script chunk is a vararg function; variables
  declared local at file scope are visible to all nested functions in that
  chunk.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Global variable leaks between scripts | Missing `local` declaration |
| Callback sees wrong loop value | Closure captures reused loop variable |
| Function not visible ("nil value") | Called before local declaration/assignment |
| Memory retained longer than expected | Closure holds reference to large upvalue |
| Two callbacks unexpectedly share state | Both capture same mutable table |

## Related concepts

- [Tables in Lua](tables.md) — tables are usually the mutable state captured by
  closures or exposed as module APIs.
- [Error Handling with pcall in Lua](error_handling.md) — pcall accepts function
  values, including closures and callbacks.
- [ReaScript Lifecycle and Defer Loop](../reaper/rescript_lifecycle.md) — a
  deferred main-loop closure is the central callback in a long-running script.

## Sources



- Roberto Ierusalimschy, Programming in Lua, 4th edition
- Lua 5.4 Reference Manual

## Used in

### PaceMaker

- [PaceMaker 02 — REAPER Data Model and ReaScript Basics](../../../laboratory/coding/reaper/PaceMaker/lessons/02_reaper_data_model_and_rescript_basics.md)
  — script-level local state, helper functions, and deferred main-loop callback.
- [PaceMaker 10 — Building the Floating UI with gfx](../../../laboratory/coding/reaper/PaceMaker/lessons/10_floating_ui_with_gfx.md)
  — nested draw/helper functions and state captured across frames.
