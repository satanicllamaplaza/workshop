---
title: Value Semantics, Copies, and Moves in C++
area: software/cpp
status: sourced
related: [std_variant, undo_redo_snapshots]
sources: ["Bjarne Stroustrup, The C++ Programming Language, 4th edition", "Scott Meyers, Effective Modern C++", "cppreference.com — Value categories"]
---

# Value Semantics, Copies, and Moves in C++

## Plain-language definition

Value semantics means an object owns its state and behaves like a value:
copying it produces an independent equal value, and assigning one object to
another does not create hidden shared state. In C++, move semantics allow
transferring ownership of resources from a temporary/source object without an
expensive deep copy.

## What it is / why it exists

Reference semantics (pointers/shared handles) make copies cheap but introduce
aliasing: changing one "copy" changes another, and lifetimes/ownership become
easy to get wrong. Value semantics make data predictable:

- snapshots are independent automatically;
- functions can take/return values without surprising aliasing;
- containers such as `std::vector` own their elements cleanly.

Copying large values can be expensive, so C++11 added **move constructors** and
**move assignment**: they steal internal buffers/pointers from an rvalue and
leave the source valid but unspecified. Standard containers and smart pointers
use moves when growing/returning/passing temporaries.

## How it works

### Copy vs move

A type with value semantics typically owns resources through RAII members
(`std::vector`, `std::string`, `std::unique_ptr`, or raw buffers with custom
copy/move/destructor). Copying duplicates the resource; moving transfers it.

```cpp
std::vector<int> a = {1, 2, 3};
std::vector<int> b = a;              // copy: independent allocation
std::vector<int> c = std::move(a);   // move: c takes a's buffer; a still valid
```

- **lvalue:** named object with identity; usually copied/assigned from.
- **rvalue:** temporary/moved-from expression; can bind to `T&&` and be moved.
- **`std::move`** is a cast to rvalue reference; it does not itself move anything.
- **Copy elision / RVO:** returning/prvalue construction often constructs directly
  in the destination without copy/move.
- **Rule of zero/five:** prefer members that manage resources (rule of zero); if
  you write one of destructor/copy/move operations, write/handle the related
  ones deliberately.

### Value snapshots in data models

Copying small value-owned data is the basis of simple undo/redo and caching:
`Snapshot{stack, transform}` creates independent copies. Pushing current state
onto a history stack copies it; restoring a popped snapshot can `std::move` it
back into the live fields, avoiding a second copy while preserving independence
because the snapshot is removed from the stack.

### Move pitfalls

- Moved-from objects are valid but unspecified: don't rely on their previous
  contents; reassign or destroy them.
- `std::move` on a `const` object or a type without a move constructor falls
  back to copying.
- Returning `std::move(local)` can inhibit copy elision; usually return local by
  value.
- Self-move assignment should be handled safely by types you write.
- References/pointers into a container are invalidated when the container is
  modified/moved; don't retain raw pointers to elements.

## Key details / values / failure signatures

- **Independence:** value snapshots must not share mutable buffers/pointers;
  deep copy or immutable shared data (`shared_ptr` to const) if sharing.
- **Cost:** copying a vector of small structs is cheap relative to image buffers;
  avoid putting huge owned buffers inside frequently copied records.
- **Move in history:** `Snapshot s = std::move(undo_.back()); undo_.pop_back();`
  is a common efficient restore pattern.
- **Defaulted operations:** `= default` copy/move works when all members support
  it; `std::variant`/`std::vector` of value types are value-semantic.
- **Const correctness:** `const` references avoid copies for read-only access.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Editing a copy changes the original | Shared pointer/reference member (shallow copy) |
| Use-after-move bug | Reading moved-from object contents |
| Copy unexpectedly expensive | Large owned buffer in frequently copied struct |
| Move not happening | Type lacks noexcept move or object is const/lvalue |
| Dangling pointer after vector push/erase | Pointer/reference into invalidated container |
| Return value slower than expected | Explicit `std::move` on local prevents RVO |

## Related concepts

- [std::variant and Sum Types](std_variant.md) — value-based variant data copied
  into snapshots/recipes.
- [Undo/Redo with Snapshots](../engineering/undo_redo_snapshots.md) —
  snapshot stacks that rely on independent copies and moves.

## Sources

- Bjarne Stroustrup, *The C++ Programming Language*, 4th edition.
- Scott Meyers, *Effective Modern C++*.
- cppreference.com — Value categories.

## Used in

### DeadPixel

- [DeadPixel 05 — Editor State, Undo/Redo, and Controls](../../../laboratory/coding/lomo_labs/deadpixel/lessons/05_editor_state_undo_and_controls.md)
  — value-owned filter/transform snapshots, copying current state into history,
  moving popped snapshots back, and excluding transient state.
