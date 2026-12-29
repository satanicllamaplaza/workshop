---
title: REAPER Audio Accessors
area: software/reaper
status: sourced
related: [resource_lifecycle, rms, windowing]
sources: ["REAPER ReaScript documentation", "REAPER SDK documentation — AudioAccessor API"]
---

# REAPER Audio Accessors

## Plain-language definition

A REAPER audio accessor is a script object that reads audio samples from a take
over a time range. The script requests a sample rate, channel count, start time,
and number of frames, and REAPER fills an array with samples.

## What it is / why it exists

ReaScripts do not directly access take audio buffers. An accessor provides
controlled read-only access to a take's processed audio, allowing analysis tools
to read just the windows they need without loading an entire file into Lua
memory. It is the foundation for waveform display, silence detection, pitch
analysis, and other audio tools.

Accessors have explicit creation and destruction, their own time coordinate
system, and failure modes that scripts must handle.

## How it works

### Create and query time bounds

- `reaper.CreateTakeAudioAccessor(take)` creates an accessor for a take.
- `reaper.GetAudioAccessorStartTime(accessor)` and `GetAudioAccessorEndTime`
  return the accessor's source-time bounds.
- `reaper.DestroyAudioAccessor(accessor)` releases it.

Accessor/source time is not the item's project-timeline position. To read a
sample range corresponding to an item-relative offset, add the item offset to
the accessor's start time (plus any take source offset already reflected in the
accessor bounds).

### Read samples

```lua
buffer = reaper.new_array(numframes * numchannels)
result = reaper.GetAudioAccessorSamples(
    accessor, samplerate, numchannels,
    start_time, numframes, buffer)
```

- `samplerate` / `numchannels` request the format REAPER should produce.
- `start_time` is in accessor time.
- `numframes` is frames per channel; buffer size is
  `numframes × numchannels`.
- On success the return value is `1` (check the API docs for the exact contract
  of your REAPER version); on failure treat the read as failed and do not use
  the buffer contents.
- Clear reusable buffers before each read so stale values are not mistaken for
  samples.

### Resource management

Accessors are host resources and must be destroyed on every exit path: normal
completion, validation failure after creation, read failure, script close. Use
a cleanup function that checks the reference, calls destroy, and nils it. Avoid
retaining an accessor across refreshes without destroying the old one first.

### Use in analysis and refinement

A common pattern:

1. Create one accessor for the whole-item coarse scan at a fixed rate/channels.
2. Loop fixed windows, reading and measuring RMS/peak; check each read result.
3. Destroy the scan accessor.
4. For boundary refinement, create a short-lived accessor (or reuse one
   carefully), read only small bands around candidate boundaries, score them,
   then destroy the refinement accessor.

Keep reads localized when possible: reading a small band around each boundary is
cheaper than rereading the full clip at high resolution.

## Key details / values / failure signatures

- **Time bases:** accessor time ≠ item timeline time. Verify with the accessor
  start/end and item position.
- **Failure check:** always check the read result before computing RMS. A failed
  read should abort analysis rather than be treated as silence.
- **Buffer shape:** `numframes` is per channel; total entries are
  `numframes × numchannels`.
- **Clear buffers:** reuse only after clearing; failed/partial reads otherwise
  leave prior data.
- **Destroy:** call `DestroyAudioAccessor` on all paths; nil the reference after.
- **Cost:** sample loops in Lua are bounded by the number of samples read; keep
  windows and refinement bands reasonable and refresh heartbeat during long
  scans.

Common failure signatures:

| Symptom | Likely cause |
| --- | --- |
| Analysis offset by item position | Used timeline position instead of accessor start time |
| False quiet regions | Failed read treated as zero samples |
| Corrupted final window | Reused buffer not cleared or partial read mishandled |
| Memory/handle leak | Accessor not destroyed on refresh/failure/exit |
| Slow scan/freeze | Reading too many samples synchronously without bounds |

## Related concepts

- [Resource Lifecycle and Cleanup](../engineering/resource_lifecycle.md) —
  acquire/use/release discipline for host resources.
- [RMS Audio Level](../../audio/rms.md) — measurement computed over accessor
  sample windows.
- [Analysis Windows in Audio Processing](../../audio/windowing.md) — choosing
  frame counts and window durations.

## Sources



- REAPER ReaScript documentation
- REAPER SDK documentation — AudioAccessor API

## Used in

### PaceMaker

- [PaceMaker 03 — Reading Audio: Accessors and RMS Windows](../../../laboratory/coding/reaper/PaceMaker/lessons/03_reading_audio_accessors_and_rms_windows.md)
  — creation, accessor time conversion, fixed 48 kHz stereo reads, failure
  handling, and cleanup.
- [PaceMaker 05 — Intelligent Boundary Refinement](../../../laboratory/coding/reaper/PaceMaker/lessons/05_intelligent_boundary_refinement.md)
  — temporary accessor reading local bands for candidate RMS scoring.
