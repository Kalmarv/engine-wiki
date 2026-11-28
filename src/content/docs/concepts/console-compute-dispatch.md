---
title: Compute dispatch sizes on the console (D3D12.X)
description: "How large a compute dispatch a console title issues through Direct3D 12.X: one indirect dispatch a frame with more than 65,535 thread groups in X, past the PC limit, and the full-screen pass it belongs to."
sources:
  - title: "Direct3D 12 documentation: ID3D12GraphicsCommandList::Dispatch"
    url: https://learn.microsoft.com/en-us/windows/win32/api/d3d12/nf-d3d12-id3d12graphicscommandlist-dispatch
    note: the limit of 65,535 thread groups per dimension (D3D12_CS_DISPATCH_MAX_THREAD_GROUPS_PER_DIMENSION)
---

A compute dispatch names how many thread groups to run in X, Y and Z. On PC, Direct3D 12 allows at most 65,535 groups
in each dimension, for direct and indirect dispatches alike. :sourced[Direct3D 12 documentation] A console title
written for the extended (D3D12.X) device does not keep to that limit: it issues indirect compute dispatches whose X
count is well past it, with Y and Z left at 1. The console runtime therefore accepts X counts above 65,535. :inferred

This page records what one title does. The evidence is captures of the title's Direct3D 12.X calls in one in-game
scene at 2560 × 1440; every statement is observed on that scene, none proven.

## The dispatch past the limit

One indirect compute dispatch a frame has an X count above 65,535. Over the 103 consecutive frames whose indirect
arguments one capture retains, there is exactly one such dispatch in each frame, its X between 69,880 and 103,752, and
its Y and Z always 1. :observed[103 frames of one capture] The count is read from an argument buffer that the frame's
GPU work fills, so it changes from frame to frame. :observed[103 frames of one capture]

In the captured frame it is the first of two indirect dispatches that run one after the other, of two different
programs that both have thread groups of 8 × 4 = 32 threads. :observed[one frame] Their counts, 99,944 × 1 × 1 and
15,256 × 1 × 1, add up to 115,200 groups, and 115,200 × 32 = 3,686,400 = 2560 × 1440: together they run one thread
per pixel of the screen, 86.8% of the pixels in the first dispatch and 13.2% in the second. :observed[one frame]
The two programs thus split one full-screen pass between them, each working through a one-dimensional list of
pixels, with the list sizes chosen on the GPU each frame. :inferred The surfaces they write feed the frame's
lighting. :inferred

:::open[What decides which pixels go to which program?]
The split between the two dispatches moves from frame to frame (the first one's count runs from 69,880 to 103,752),
which fits a per-pixel classification done earlier in the frame. Which test sorts the pixels, and whether the two
counts always add up to the whole screen, has not been checked beyond the one frame.
:::
