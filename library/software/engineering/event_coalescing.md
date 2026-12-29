---
title: Event Coalescing and Settle Delays
area: software/engineering
status: sourced
related: [state_invalidation, debouncing, immediate_mode_ui]
sources: ["David Corbacho, Debouncing and Throttling Explained Through Examples, CSS-Tricks", "Jack Ganssle, A Guide to Debouncing", "RxJS documentation — debounceTime"]
---

# Event Coalescing and Settle Delays

## Plain-language definition

Event coalescing combines a burst of rapid events into one action based on the
final state. A settle delay waits briefly after the last change before acting,
so intermediate states do not trigger expensive work.

## What it is / why it exists

Users and hardware generate events faster than an application should react. A
user drags through ten items in a list, resizes a window every frame, or types
five characters; a sensor reports hundreds of samples per second. Reacting to
every event can cause flicker, wasted computation, race conditions, or a laggy
interface.

Coalescing says: "If events keep arriving, wait; when they stop, act once using
the latest state." It is closely related to **debouncing** (ignoring repeated
contacts/events) and **throttling** (rate-limiting work while continuing to
process latest state), but emphasizes collapsing a burst into a single final
result.

Do not confuse this with mechanical switch debouncing, which filters electrical
contact bounce; both use time windows, but one is about event/state streams and
the other about noisy physical contacts.

## How it works

### Latest-wins settle timer

A common implementation stores:

- the latest observed value/signature;
- the time that value last changed;
- a threshold delay.

On each event/frame:

1. Compute the current signature/state.
2. If it equals the pending signature, do nothing.
3. If it differs, replace the pending signature and reset the timestamp.
4. Once the pending signature has remained stable for the delay, process it once
   and record it as handled.

If the state changes again before the delay expires, the timer resets and only
the newest state will eventually be processed. This naturally coalesces rapid
changes into the final resting state.

### Manual override

A user-triggered "refresh" or "apply" action often needs to bypass the settle
delay and process the current state immediately. Keep the delayed path for
automatic work and expose an explicit immediate path.

### Throttle vs debounce vs coalesce

| Strategy | Behavior | Typical use |
| --- | --- | --- |
| Throttle | Act at most once per interval, using current state | Live meters, scroll updates |
| Debounce | Wait for a quiet period, then act once | Search-as-you-type, resize events |
| Coalesce | Collapse burst to final state and process once | Selection changes, derived analysis |

In practice debounce and latest-wins coalescing overlap; the important parts are
using the latest state and bounding how often expensive work runs.

### Avoid blocking and re-entrancy problems

The delayed action should not block the event loop for long; if it does, UI
updates stall. While an action is in progress, new events may arrive. Use a
signature check after completion or queue events so stale results cannot
overwrite newer state. A stale result should be discarded, not applied.

## Key details / values / failure signatures

- **Delay choice:** long enough to skip intermediate rapid events, short enough
  to feel responsive. UI selection delays are often 100–300 ms.
- **Use monotonic time:** timers should use a monotonic clock, not wall-clock
  time that can jump.
- **Latest state wins:** always process current state when the delay expires,
  not the state captured at the first event.
- **Explicit flush:** provide a bypass path for manual commands.
- **Stale completion guard:** if the work runs asynchronously, verify source
  signature after completion before applying results.
- **Pause/resume:** if the app loses focus or is suspended, decide whether
  pending work should settle immediately on resume or remain delayed.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| UI flickers while selecting rapidly | Work triggered on every intermediate event |
| Final selection not processed | Timer never reset/flushed or latest state not stored |
| Expensive work runs during a burst | Throttle used where coalescing needed |
| Old result overwrites new result | No stale signature check after async work |
| Delayed action triggers randomly after clock change | Wall-clock time used instead of monotonic |

## Related concepts

- [State Invalidation and Stale-Data Guards](state_invalidation.md) — checking
  signatures so old results are not applied to new state.
- [Debouncing](../debouncing.md) — related filtering idea for mechanical
  contact bounce.
- [Immediate-Mode GUI](immediate_mode_ui.md) — frame-based UIs where event
  handling and redraw are naturally separated.

## Sources



- David Corbacho, Debouncing and Throttling Explained Through Examples, CSS-Tricks
- Jack Ganssle, A Guide to Debouncing
- RxJS documentation — debounceTime

## Used in

### PaceMaker

- [PaceMaker 06 — Selection Tracking, Stale-State Guards, and Action Availability](../../../laboratory/coding/reaper/PaceMaker/lessons/06_selection_tracking_and_action_availability.md)
  — 200 ms selection settle delay before automatic re-analysis, with a manual
  Rescan bypass.
