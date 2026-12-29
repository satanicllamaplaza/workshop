---
title: State Invalidation and Stale-Data Guards
area: software/engineering
status: sourced
related: [event_coalescing, transactional_edits, resource_lifecycle]
sources: ["RFC 9111: HTTP Caching (IETF)", "Martin Fowler, Patterns of Enterprise Application Architecture — Identity Map", "Martin Kleppmann, Designing Data-Intensive Applications"]
---

# State Invalidation and Stale-Data Guards

## Plain-language definition

Cached or derived data becomes stale when the thing it was computed from
changes. A stale-data guard checks whether cached data still matches the current
state before using it, and a state invalidation strategy decides how and when
that cache is refreshed or discarded.

## What it is / why it exists

Expensive work — parsing a file, analysing audio, computing a preview — is
usually cached so the UI can stay responsive. But the world changes:

- the user selects a different object;
- an object is edited in place, changing its size or contents;
- a background operation completes or fails;
- an external program modifies shared state.

If the program keeps using the old result, it may display wrong information or,
worse, apply an edit based on data that no longer describes the target. In
editing tools this can corrupt data. Explicit invalidation and validation prevent
that class of bug.

## How it works

### Identity and version signatures

A cache entry should be keyed by enough information to identify the exact source
state. Examples:

- object identity (pointer, ID, path);
- a content version or modification counter;
- mutable properties that affect validity (for example length);
- a hash or timestamp of the source data.

A **signature** is a compact value built from those fields. Comparing the
current signature with the cached signature tells you whether cached data is
still valid. For example, an item pointer plus active sub-object pointer plus
length catches selection, source, and resize changes.

For more complex data, a **generation counter** incremented on every mutation is
cheaper than hashing. For external data, a modification time or content hash is
common.

### Derived state and invalidation

When a mutation changes source state, invalidate all derived caches that depend
on it:

- clear cached analysis;
- mark previews dirty;
- drop references to old objects;
- reset in-flight calculations.

It is often easier to recompute from current state than to patch every cached
value. Patch only what is cheap and unambiguous.

### Guards before actions

Cached data may be valid when displayed but stale by the time the user invokes
an action. A defense-in-depth pattern:

1. Show UI based on the current cache.
2. Re-check the cache's signature immediately before executing an action.
3. If stale, refresh or refuse with a clear message.
4. For destructive actions, re-check the target's identity and key properties
   right before mutating.

This is not paranoia; in an event-driven application the user can change
selection or state between the click and the handler running, especially if
callbacks or deferred frames are involved.

### Resource cleanup on invalidation

If cached state owns resources (open readers, file handles, subscriptions),
invalidating it should release those resources. Otherwise repeated refresh
cycles leak handles or keep stale resources alive. Combine with explicit cleanup
routines for error paths.

## Key details / values / failure signatures

- **Key completeness:** include every property that can invalidate the derived
  data. Missing a mutable field (like a length that changes in place while
  identity stays the same) produces silent staleness.
- **Cheap identity:** use stable handles/IDs where possible; raw pointers can be
  reused after deletion, so pointer equality alone may not prove validity.
- **Invalidate vs update:** invalidation drops cache; update recomputes. Prefer
  invalidation when dependency tracking is complex.
- **Stale timers:** a scheduled refresh for an old signature must not overwrite a
  result for a newer selection.
- **Concurrency:** in multi-threaded systems, version checks and cache reads need
  synchronization; in single-threaded event loops, re-entrancy and deferred
  callbacks still create races.
- **Guard messages:** tell the user the target changed and they need to retry,
  rather than silently using old data.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Actions edit wrong region after selection changes | Cached analysis not keyed to selection identity |
| Preview wrong after in-place resize | Signature omits mutable property/length |
| Refresh flicker or stale refresh overwrites new state | Pending timer not tied to current signature |
| Resources slowly leak | Invalidation does not release owned handles |
| Action works on stale data under load | Guard only checked when UI was drawn, not before executing |

## Related concepts

- [Event Coalescing](event_coalescing.md) — waiting for rapid changes to settle
  before recomputing derived state.
- [Transactional Edits and Undo Rollback](transactional_edits.md) — re-validating
  state before mutating and rolling back on failure.
- [Resource Lifecycle](resource_lifecycle.md) — releasing resources owned by
  cached state when it is invalidated.

## Sources



- RFC 9111: HTTP Caching (IETF)
- Martin Fowler, Patterns of Enterprise Application Architecture — Identity Map
- Martin Kleppmann, Designing Data-Intensive Applications

## Used in

### PaceMaker

- [PaceMaker 06 — Selection Tracking, Stale-State Guards, and Action Availability](../../../laboratory/coding/reaper/PaceMaker/lessons/06_selection_tracking_and_action_availability.md)
  — selection signatures, stale analysis checks, and pre-edit validation.
