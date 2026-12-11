---
title: Frame pacing on the console (D3D12.X)
description: "How a console title paces and presents its frames through Direct3D 12.X: the 8-byte frame-interval record it applies to the device, the 60 and 120 Hz choice, the frame events it waits on, its five pacing modes, its software limiter, and the present on its submit thread."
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
   refresh rate and the column by the sync interval.
4. With a custom period set and not 0, the frame event's offset is what the custom period lacks of a whole number of
   frame periods, and at most as many frames are queued as the custom period spans in frame periods, rounded up, but
   no fewer than 2. Otherwise the offset is 0 and 3 frames are queued.
5. It calls device method #78 with `(0, period, frames queued, 0)` and #79 with `(0, offset, 0, 0)`.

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

## On Series S

On a Series S, and on either console when a setting it is given is 4 or more, the title sets three timing values to fixed numbers, 1/30,
1/15 and 1.5, instead of taking them from three tables indexed by that setting. :observed[the title's code] The first two
are frame times of 30 and 15 frames per second. :inferred A check whether the output can show 3840 × 2160 or more always
fails on a Series S, so the title never outputs 4K there. :observed[the title's code]

:::open[What sets the simulation's step?]
What reads the three timing values, and which of the title's settings fill the frame-interval record, has not been
read; nor has what the frame-period table holds, or what pacing modes 1 and 4 do.
:::

See also [command lists on the console](/concepts/console-command-lists/) for how the title records the work it submits.
