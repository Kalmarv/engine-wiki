---
title: Render resolution on the console
description: "How a console title chooses the size it renders at: two scaler objects picked by a test of the device, the fixed two-thirds factor that turns a 3840 × 2160 output into 2560 × 1440, the clamp the scaler applies, and the settings ratio and the second route that feed it the output size."
---

A console title often renders its frame smaller than the output and scales the result up to it. The title described
here works out the size it renders at from the output size by a fixed factor, each time sizes are negotiated: no frame
time, budget or other measurement of the running game enters that choice. :observed[the title's code] A 3840 × 2160
output gives a 2560 × 1440 render size. :proven[the scaler's code evaluated at 3840 × 2160]

The evidence is the code of the title's executable, read function by function, and the selector, the reset and the
two scaling functions lifted from it and evaluated on given inputs (3840 × 2160, and sizes that hit each end of the
clamp), with the results of the calls they make supplied: all 13 such checks give the results below. Addresses are
RVAs of the executable. :observed[the title's code]

## Two scalers

The title has two scaler objects, one a mode, and a selector function at `0x7E93F0` returns which mode applies. It
returns 7 when a cached test holds, whether a function at `0x55DEB88` returned 6, and bit 6 of a global at `0x7B9846C`
is set; otherwise it returns 6. :proven[the selector evaluated with the device value and the bits left free] The
function at `0x55DEB88` reports what kind of device the title runs on. :inferred A second function at `0x7E93B0` returns
the object of the mode. :observed[the title's code]

| Mode | Object | Method table | Confidence |
|---|---|---|---|
| 6 | `0x7B99040` | `0x6300BF0` | :observed[the title's code] |
| 7 | `0x7B98E08` | `0x6300B50` | :observed[the title's code] |

Each object has three methods the sizing code calls: a reset at `+0x48`, the first size at `+0x50` and a second size at
`+0x58`. :observed[the title's code]

| Mode | Reset (`+0x48`) | First size (`+0x50`) | Second size (`+0x58`) | Confidence |
|---|---|---|---|---|
| 6 | stores 2/3 (`0x3F2AAAAB`) at `+0x90`, and at `+0x94` the larger of `+0x90` and a value from `0x1FB4300`, which is 1 when the selector's test holds and 2/3 when it does not | each dimension becomes `trunc(dimension × clamp(+0x90, 0.2, 1))`, for finite positive sizes | the same with the factor at `+0x94` | :proven[the functions evaluated at 3840 × 2160 and at the clamp's ends] |
| 7 | returns at once | scales by 2/3 or by 1, chosen by a test of the device | copies the size unchanged | :proven[both branches evaluated] |

The two factors of mode 6 are thus the dwords at `0x7B990D0` and `0x7B990D4` of its object, and the reset writes them
again each time, so a value stored there before a negotiation does not last. :observed[the title's code] With the
selector's test failing, mode 6 gives 2/3 for both sizes, 2560 × 1440 for 3840 × 2160. :proven[the functions
evaluated at 3840 × 2160] In mode 7 the dword at `+0x90` is a flag of the device, not a factor. :observed[the title's
code]

## Where the output size comes from

The scaler is reached by two routes. :observed[the title's code]

1. **From the settings.** A dword of the graphics settings at `0x144` is copied to a global at `0x85642B4` (by
   `0x5EB77A0`, called from `0x224358F`). A function at `0x3E3FBF0` turns it into a ratio from tables of numerators and
   denominators at `0x655BC78` and `0x655BCB4`, for values 1 to 15, and 1/1 for any other. `0x7B4E10` applies the ratio
   to the width and height at `0x204` and `0x208` of the settings, and then, when the object at `0x98CC0E0` exists,
   calls the scaler entry stored at `0x7B98490` (`0x7E92F0`, put there by `0x5EBE670`) with the **original** width and
   height. :observed[the title's code]
2. **Directly.** `0x1DE4030`, called from `0x26192A0` and, through `0x5BEB350`, from `0x43A4911`, takes a width and
   height from `+0x114` and `+0x118` of its argument into globals at `0x8FDC560` and `0x91AC9FC`, stores a whole-ratio
   result at `0x99FECF8` and `0x99FECFC`, and calls `0x7E92F0` at `0x1DE4105`. :observed[the title's code]

`0x7E92F0` passes the size and two output pointers to the mode's `+0x50` method, and calls `+0x58` for the second
pair. :observed[the title's code] Elsewhere the title reads the first pair (at `0x327BD52`, `0x3562B22` and
`0x3598552`). :observed[the title's code]

The settings ratio and the scaler are thus applied one after the other to different inputs: a ratio of 1/1 leaves the
scaler's two-thirds in place, and the scaler, not the ratio, is what makes the render size smaller than the output.
:inferred The settings beside these (the target frame rate at `0x210`, see
[frame pacing on the console](/concepts/console-frame-pacing/#where-the-target-rate-comes-from)) belong to the same
block. :inferred

## In a run

On a system for which `0x55DEB88` returns 7, the selector's test fails and the title uses mode 6. :observed[the title's
code, with the value the system returned] Three runs of the title, each with a 3840 × 2160 output, made textures and
views of 2560 × 1440 beside ones of 3840 × 2160, the same set in each run when sorted by kind, size, format, mips,
samples and flags. :observed[three runs] Captures of one scene show compute passes and a depth-stencil target of the
same 2560 × 1440 (see [compute dispatch on the console](/concepts/console-compute-dispatch/) and
[serialized pipeline state on the console](/concepts/console-serialized-pipeline-state/)). :observed[captures of one
scene]

:::open[Is there a dynamic part?]
The selector fixes the size of the render targets. Whether some other code changes the viewport the title draws into
inside them from frame to frame, which kind of device returns 6, and what values the settings ratio's tables hold have
not been established.
:::
