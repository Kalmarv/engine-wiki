---
title: Frame pacing on the console (D3D12.X)
description: "How a console title paces and presents its frames through Direct3D 12.X: the 8-byte frame-interval record it applies to the device, the 60 and 120 Hz period table and the target rate behind it, the frame events it waits on, its five pacing modes, its software limiter, the present on its submit thread, the watchdog that stops it when presents stop, and the simulation clock with its minimum step."
---

On PC a title paces its frames through its swap chain's sync interval. A console title built against the extended
(D3D12.X) headers has a frame-interval scheme instead: it tells the device how long a frame lasts, schedules a frame
event at an offset in that interval, waits on the event, and presents with the queue's `PresentX`. :inferred

This page records what one title does. The evidence is the code of its executable that sets up presentation, paces its
frames and submits them, read function by function; every statement is observed, none proven. The methods are known by
their slots in the device's and the queue's tables, at byte offsets `0x270`, `0x278` and `0x280` of the device's table
(#78 to #80) and `0x100` of the queue's (#32). By their arguments and where they are called, #78 sets the frame
interval (`SetFrameIntervalX`), #79 schedules the frame event (`ScheduleFrameEventX`), #80 waits on a frame event
(`WaitFrameEventX`), and the queue's #32 is `PresentX`. :inferred

## The frame-interval record

The title keeps the interval it wants in an 8-byte record, filled at device start from its display settings:
:observed[the title's code]

```layout
title: Frame-interval record
size: 8
fields:
  - {at: 0, size: 2, type: u16, name: target frame rate, level: observed, note: "1,000,000 divided by the target frame period in microseconds"}
  - {at: 2, size: 1, type: u8, name: sync interval, level: observed, note: "0 presents at once, 1 to 4 divide the refresh, 0xFF chooses"}
  - {at: 3, size: 1, type: u8, name: custom period, level: observed, note: "1 when a display setting is 2"}
  - {at: 4, size: 4, type: u32, name: period, level: observed, note: "the target frame period in microseconds"}
```

One function applies the record. The title calls it at device start, again on resuming from suspension, and whenever a
present carries a record that differs from the one last applied. :observed[the title's code] It works as follows:
:observed[the title's code]

1. It looks through the output's display modes for a refresh rate of 120 Hz and uses 120 Hz if one is there, 60 Hz if not.
2. A sync interval of `0xFF` becomes the refresh rate divided by the target frame rate, held between 1 and 4.
3. It reads the frame period from a table of two rows of five 32-bit values at RVA `0x61ECE60`, the row chosen by the
   refresh rate and the column by the sync interval (below).
4. With a custom period set and not 0, the frame event's offset is what the custom period lacks of a whole number of
   frame periods, and at most as many frames are queued as the custom period spans in frame periods, rounded up, but
   no fewer than 2. Otherwise the offset is 0 and 3 frames are queued.
5. It calls device method #78 with `(0, period, frames queued, 0)` and #79 with `(0, offset, 0, 0)`.

The table holds these periods, in microseconds: :observed[the table in the executable]

| Refresh | Sync interval 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 60 Hz | 16,667 | 16,667 | 33,333 | 50,000 | 66,667 |
| 120 Hz | 8,333 | 8,333 | 16,667 | 25,000 | 33,333 |

No entry is shorter than 8,333 µs, so the device interval never asks for more than 120 frames a second; a 30-frame
period (33,333 µs) is interval 2 of the 60 Hz row or interval 4 of the 120 Hz row. :inferred

### Where the target rate comes from

The graphics settings hold a target frame rate `F`, a dword at `0x210`, and beside it a divisor `D`, a dword at
`0x214`. :observed[the title's code] When the settings are applied, the title turns `F` into the requested period:
`1,000,000 / F` microseconds, truncated, for an `F` of 1 to 1000, and 1,000 µs (1000 frames a second) for any other
value, 0 among them. It sets the sync interval to `0xFF`, so the period table chooses it, and takes how many frames
back a present waits (step 4 of [Presenting](#presenting)) from the settings byte at `0x20C` with bit 1 set, so never
fewer than 2. :observed[the title's code] With an `F` of 30 the chosen interval is 2 of the 60 Hz row or 4 of the
120 Hz row, both 33,333 µs, the period the title's frames run at; an `F` of 0 asks for 1 ms and gets interval 1, the
shortest of its row. :inferred

## Pacing each frame

Each frame has a record in a ring of 16 (`0x90` bytes apart), and the record holds the frame's pacing mode. A switch
byte turns all pacing off; when it is on, the mode decides how the CPU waits before the frame: :observed[the title's code]

| Mode | What the title does | Confidence |
|---|---|---|
| 0 | no wait | :observed[the title's code] |
| 1 | calls a function of its own, not read | :observed[the title's code] |
| 2 | applies the frame's custom period if it changed, waits on the frame event (#80, event 0, no time-out), and keeps the token it returns | :observed[the title's code] |
| 3 | a software limiter on the submit thread, below | :observed[the title's code] |
| 4 | calls a function of its own, not read | :observed[the title's code] |

The limiter of mode 3 aims at the previous present's time, less the average time a present has taken, plus the
frame's target period. It sleeps until 2 ms before that and then spins on `QueryPerformanceCounter`.
:observed[the title's code]

## Presenting

One thread submits the title's GPU work from a queue of commands: type 0 runs command lists, type 3 takes a frame
token by waiting on the frame event with a time-out of 0 (unless mode 2 has already taken one), and type 2 presents.
:observed[the title's code] A present goes through these steps: :observed[the title's code]

1. It applies the present's frame-interval record if the record has changed.
2. It sets the present's immediate flag when the sync interval is 0, so that the frame is shown at once without waiting
   for the display.
3. It runs the limiter of mode 3, if that is the frame's mode.
4. It waits, with no time-out, on the present event (event 2) of the frame the given number of frames back.
5. It calls the queue's `PresentX`.

### When presents stop

When the title presents nothing for about 30 seconds it stops itself: code at RVA `0x23CF683` of its executable writes
to address 0. Runs whose presents stopped for that long crashed there, whatever stopped them (a GPU that took that long
to compile its shaders, or submissions held back for more than 27 seconds). :observed[the crashes of several runs]
The write is a deliberate stall watchdog. :inferred

:::open[What does the watchdog measure?]
The code around `0x23CF683` has not been read: what it counts (presents, frames or another heartbeat), its exact time
limit and whether a setting changes it are not established.
:::

## The simulation clock

The title's game code reads time from one shared clock record, which an update function advances by a step taken
from the CPU's performance counter, not from the frame interval. :observed[the title's code] The executable reads the
record directly from 5,446 functions. :observed[every direct reference in the executable]

```layout
title: Simulation clock record
size: 28
fields:
  - {at: 0, size: 4, type: u32, name: elapsed milliseconds, level: observed, note: "whole milliseconds, increased by the whole part of each step plus the carried fraction"}
  - {at: 4, size: 4, type: u32, name: update count, level: observed, note: "plus 1 at each update; wraps on its own"}
  - {at: 8, size: 4, type: u32, name: previous milliseconds, level: observed, note: "the value at 0 before the last update"}
  - {at: 12, size: 4, type: f32, name: step, level: observed, note: "the last step in seconds"}
  - {at: 16, size: 4, type: u32, name: step milliseconds, level: observed, note: "the last step times 1000, truncated"}
  - {at: 20, size: 4, type: f32, name: step reciprocal, level: observed, note: "1 / step"}
  - {at: 24, size: 4, type: f32, name: carried fraction, level: observed, note: "the fraction of a millisecond carried to the next update"}
```

At each update the title reads the performance counter, takes the time since the previous baseline as the raw step
`r` in seconds, and reads the counter a second time for the next baseline. A scale `s` comes from seven scale values
that start at 1, as their minimum or their maximum by a flag. The update is made only when a gate of the game's state
lets it, so a frame can leave the clock as it was. :observed[the title's code] The step is then bounded. With
`bound(x, l)` being `l` when `x` is below `l` and otherwise the smaller of `x` and 1/15 s: :observed[the update
function's code]

| Route | Step | Confidence |
|---|---|---|
| No clamp | `r × s` | :observed |
| Clamp, mode byte 0 | `bound(r, 1/3000) × s` | :observed |
| Clamp, mode byte not 0, `s` = 1 | `bound(r, L)` | :observed |
| Clamp, mode byte not 0, `s` ≠ 1 | `bound(bound(r, L) × s, 1/3000)` | :observed |

The clock record is updated with the clamp. The mode byte also decides where in the frame the update runs: before
the frame's rendezvous with rendering when it is 0, after it when it is 1. Its starting value is 1 when another global
is 0, and one function of the title can set it. :observed[the title's code] Which value it holds while the game runs
has not been read.

The minimum step `L` is the reciprocal of a rate the title works out at start and again whenever the settings are
applied: `F` when it is not 0; otherwise the display's refresh rate divided by `D` when `D` is not 0 and the refresh
rate is positive; otherwise 30. :observed[the title's code] Unlike the requested period, this rate has no cap of 1000.
A second path that applies the settings rewrites the requested period but not `L`. :observed[the title's code]

With `F` and `D` both 0, `L` is 1/30 s: every admitted update with the mode byte at 1 and unit scale advances the
clock by at least 33.333 ms however short the frame was, so 120 updates in a real second would advance it by 4
seconds. :inferred The 30-frame pacing and the 30 Hz minimum step thus come from two places, the period table and
`L`, and shortening only the frame interval would run the game's clock fast. :inferred

| `F`, `D` | Requested period | `L` | Clock seconds per real second, at 120 updates a second | Confidence |
|---|---|---|---|---|
| 0, 0 | 1,000 µs | 33.333 ms | 4 | :inferred |
| 0, 1 at 120 Hz | 1,000 µs | 8.333 ms | 1 | :inferred |
| 60 | 16,666 µs | 16.667 ms | 2 | :inferred |
| 100 | 10,000 µs | 10 ms | 1.2 | :inferred |
| 120 | 8,333 µs | 8.333 ms | 1, if the updates are evenly spaced | :inferred |

Each step is bounded on its own, with nothing taken back from the next, so even with `L` matching the rate, uneven
steps (6 ms and 10⅔ ms in turn at 120 Hz) advance the clock faster than real time. :inferred Some of the game's code counts
updates, and some chooses by the frame rate, such as a multiplier of 0.5 at 60 frames a second or more, 0.7 at 40 and
1 otherwise. :observed[the title's code] Such code behaves differently at another rate even when the elapsed time is
right. :inferred

## On Series S

On a Series S, and on either console when a setting it is given is 4 or more, the title sets three timing values to fixed numbers, 1/30,
1/15 and 1.5, instead of taking them from three tables indexed by that setting. :observed[the title's code] The first two
are frame times of 30 and 15 frames per second. :inferred A check whether the output can show 3840 × 2160 or more always
fails on a Series S, so the title never outputs 4K there. :observed[the title's code]

:::open[What does the running game use?]
Which values of `F`, `D` and the mode byte the game runs with, whether its physics steps follow the shared clock, and
what reads the three Series S timing values have not been established; nor what pacing modes 1 and 4 do, nor whether
a menu setting writes `F`.
:::

See also [command lists on the console](/concepts/console-command-lists/) for how the title records the work it submits,
and [render resolution on the console](/concepts/console-render-resolution/) for the size it renders at.
