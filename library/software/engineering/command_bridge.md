---
title: Command Bridges, Heartbeats, and Deduplication
area: software/engineering
status: sourced
related: [action_list_and_extstate, rescript_lifecycle, event_coalescing, settings_persistence]
sources: ["Martin Kleppmann, Designing Data-Intensive Applications", "Pieter Hintjens, ZeroMQ — The Guide", "REAPER ReaScript documentation"]
---

# Command Bridges, Heartbeats, and Deduplication

## Plain-language definition

A command bridge lets separate components or scripts send commands to a running
application through shared state, a queue, or messages. Heartbeats prove the
receiver is alive; deduplication ensures one command is executed once even when
the channel repeats its last value.

## What it is / why it exists

Sometimes a host application launches each script or handler as a separate
execution context with no shared memory. Yet users want shortcuts or external
tools to invoke actions in a long-running main process. A bridge decouples the
sender from the receiver:

- the sender writes a small command message;
- the receiver polls or subscribes and executes it;
- neither side duplicates the business logic.

Common bridge channels include files, sockets, message queues, command-line
arguments to a helper, or host-provided key/value storage. The design challenges
are similar regardless of transport: liveness, exactly-once-ish execution, error
reporting, and cleanup.

## How it works

### Command channel

The simplest shared-state bridge uses a single command slot:

1. Sender checks that the receiver is alive.
2. Sender writes a descriptor such as `COMMAND|timestamp`.
3. Receiver polls the slot each loop iteration.
4. Receiver parses the command, runs the handler, and ignores the same message
   string on later iterations.

The timestamp or sequence number is important because shared storage is
level-based: writing the same string twice looks like no change. Appending a
unique value (high-resolution timestamp, counter, UUID) makes repeated presses
distinct messages.

### Heartbeat / liveness

A shared slot can hold stale data from a crashed process. A heartbeat is a
timestamp refreshed periodically by the receiver. Senders treat the receiver as
alive only if:

- an explicit `running` flag is set, and
- the heartbeat is recent enough (e.g. within a few seconds).

Pick a timeout larger than the receiver's worst-case gap between heartbeat
updates. Long-running blocking work should update the heartbeat periodically, or
senders will falsely think the receiver died and refuse commands. Conversely, a
crashed receiver's heartbeat naturally expires.

### Deduplication and idempotency

If the receiver polls a slot, it must know whether it already handled the
current message. Store the last handled message and compare. If messages can be
lost or repeated, command handlers should be idempotent where possible: running
the same command twice should not silently corrupt state (or should be blocked
by validation/undo checks).

A real queue preserves every message in order and removes consumed items; a
single-slot shared-state channel collapses bursts to the latest command. Choose
based on whether intermediate commands matter.

### Lifecycle cleanup

At startup, clear stale command slots from a crashed session. At shutdown, clear
the running flag, heartbeat, and pending commands. If the receiver crashes
without cleanup, the heartbeat expiry protects senders, and the next startup
clears old commands.

### Error paths

If a command arrives while the receiver is busy or the target state is invalid,
the handler should report a status message rather than executing blindly. Unlike
direct function calls, the sender often cannot see the result; user feedback
must come from the receiver's UI/status area.

## Key details / values / failure signatures

- **Unique message IDs:** timestamp with sufficient resolution or a counter.
- **Heartbeat timeout:** longer than normal update cadence, accounting for
  blocking operations.
- **Session-only storage:** commands/heartbeats should not persist across
  restarts or the receiver may replay old commands.
- **Shared section/namespace:** all sides must agree; keep names stable for
  compatibility.
- **One source of truth:** bridge handlers should call the same validated
  handlers as UI buttons.
- **Backpressure/coalescing:** single-slot bridges overwrite earlier commands;
  use a queue if every command must run.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Shortcut does nothing though script is open | Heartbeat stale or command string not distinct |
| Same command executes repeatedly | Receiver does not track last message |
| Old command runs after restart | Command stored persistently or not cleared at startup |
| Sender always says receiver not running | Heartbeat timeout too short or not updated during long work |
| Commands run with stale context | Handler skipped validation before acting |

## Related concepts

- [REAPER Action List and ExtState](../reaper/action_list_and_extstate.md) —
  host-specific implementation of this bridge pattern.
- [ReaScript Lifecycle and Defer Loop](../reaper/rescript_lifecycle.md) — why
  separate scripts need a long-running main process to poll commands.
- [Event Coalescing and Settle Delays](event_coalescing.md) — handling bursts of
  commands/events.
- [Settings Persistence and Validation](settings_persistence.md) — keeping
  persistent settings separate from transient bridge keys.

## Sources



- Martin Kleppmann, Designing Data-Intensive Applications
- Pieter Hintjens, ZeroMQ — The Guide
- REAPER ReaScript documentation

## Used in

### PaceMaker

- [PaceMaker 11 — Action List Bridge, Packaging, and Testing](../../../laboratory/coding/reaper/PaceMaker/lessons/11_action_list_bridge_and_testing.md)
  — five shortcut scripts writing timestamped ExtState commands, heartbeat
  freshness checks, and main-loop dispatch.
