---
title: std::variant and Sum Types in C++
area: software/cpp
status: sourced
related: [value_semantics]
sources: ["cppreference.com — std::variant", "ISO/IEC 14882:2017 Programming languages — C++", "Bjarne Stroustrup, The C++ Programming Language, 4th edition"]
---

# std::variant and Sum Types in C++

## Plain-language definition

`std::variant<T1, T2, ...>` is a C++17 type-safe union: an object holds exactly
one value from a fixed list of alternative types. Together with `std::visit`, it
models a **sum type** — data that is one of several known variants, each with
its own payload.

## What it is / why it exists

Many concepts are "one of these kinds, each with different data": a filter is a
blur with a radius or a gain with a percentage; a token is a number or an
identifier; an event is a click or keypress. Alternatives to `variant`:

- **Class inheritance + virtual functions:** open set of types, heap allocation
  and indirection, behavior tied to objects.
- **Tagged union/struct:** manual `enum` plus fields, easy to get out of sync.
- **`std::variant`:** closed set of value types, no virtual dispatch required,
  stored inline, type-safe access.

`variant` is ideal when variants are passive data, copied/serialized/snapshotted
frequently, and behavior is applied externally (for example a renderer or
serializer visiting the data).

## How it works

### Construction and access

```cpp
#include <variant>
#include <string>

struct RedGain { int percent = 100; };
struct Border { int width = 5; };

using Filter = std::variant<RedGain, Border>;

Filter f = RedGain{120};          // holds RedGain
f = Border{4};                    // now holds Border
```

- `std::get<T>(v)` accesses by type (throws `bad_variant_access` if wrong).
- `std::get<Index>(v)` accesses by zero-based alternative index.
- `std::holds_alternative<T>(v)` tests the active alternative.
- `v.index()` returns the active alternative index.
- Default construction requires the first alternative to be default
  constructible (or use `std::monostate` as first alternative).
- A `variant` is invalid/valueless only after an exception during assignment;
  avoid throwing move/copy in alternatives.

### Visitation and `if constexpr`

```cpp
std::visit([](const auto& item) {
    using T = std::decay_t<decltype(item)>;
    if constexpr (std::is_same_v<T, RedGain>) {
        // use item.percent
    } else if constexpr (std::is_same_v<T, Border>) {
        // use item.width
    }
}, f);
```

`std::visit` calls the visitor with the currently held alternative. A generic
lambda with `if constexpr` gives compile-time dispatch with no virtual table.
`std::visit` also supports visitors returning different types (the return type
must be common/convertible or use `std::visit<R>`), and overloaded visitor sets.

Alternative: write overloaded functions with `std::visit(overloaded{...}, v)`.
Keep dispatch exhaustive; if a new alternative is added, ideally the compiler
warns/errors on unhandled branches (a final `else` masks missing cases).

Alternatives can carry richer data than one scalar: a struct with a `std::string`
and several integer fields is still a normal variant alternative. When
alternatives have different field counts/types, expose a parameter-oriented
metadata layer (`count`, `name`, `min/max`, text getters/setters) built on
`std::visit` so UI, serialization, and rendering can work generically without
knowing every alternative layout.

### Variant as metadata-driven data

When variants need names, ranges, or serialization, expose metadata helper
functions (`name`, `min`, `max`, `default`, `value`) implemented with
`std::visit`/`if constexpr`. This lets UI, config parsing, and rendering share
one source of truth without each re-implementing type switches.

## Key details / values / failure signatures

- **Closed set:** alternatives are fixed at compile time; adding one requires
  updating dispatch/serialization/metadata code.
- **Inline storage:** `sizeof(variant)` is at least the largest alternative plus
  alignment/tag; large alternatives make every variant large.
- **Copy/move:** `variant` is copyable/movable if all alternatives are; copy
  cost is the active alternative's cost.
- **Validity:** `valueless_by_exception()` is rare but possible; check if
  alternatives can throw during assignment.
- **`std::visit` exhaustiveness:** a catch-all `else` can silently handle new
  alternatives as the wrong type; prefer overload sets or static assertions.
- **Alternative ordering:** index-based `get<Index>` is fragile if alternatives
  are reordered; prefer type-based access unless order is documented.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| `bad_variant_access` | Accessed with wrong type/index |
| New filter behaves like border/else branch | Missing branch in `if constexpr` dispatch |
| Compile error in `std::visit` return | Visitor returns different types without common type |
| Variant unexpectedly default-constructs wrong type | First alternative is used by default |
| Large copies hurt performance | Large structs stored inline in variant; consider indirection |

## Related concepts

- [Value Semantics, Copies, and Moves](value_semantics.md) — why value-owned
  variant data is easy to copy into snapshots.

## Sources

- cppreference.com — `std::variant`.
- ISO/IEC 14882:2017 (C++17 standard).
- Bjarne Stroustrup, *The C++ Programming Language*, 4th edition.

## Used in

### DeadPixel

- [DeadPixel 02 — Filter Stack Data Model](../../../laboratory/coding/lomo_labs/deadpixel/lessons/02_filter_stack_data_model.md)
  — single- and multi-parameter filters (including a string-bearing Text struct)
  stored as variant alternatives, dispatched with `std::visit`/`if constexpr`,
  and read through per-parameter metadata helpers.
