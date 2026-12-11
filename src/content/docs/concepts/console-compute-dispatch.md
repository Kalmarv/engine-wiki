---
title: Compute dispatch sizes on the console (D3D12.X)
description: "How large a compute dispatch a console title issues through Direct3D 12.X: one indirect dispatch a frame with more than 65,535 thread groups in X, past the PC limit, and the full-screen pass it belongs to; how many dispatches a frame holds and which programs make them; and the dispatches its ray-tracing builder counts in threads rather than thread groups."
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
scene at 2560 × 1440, runs of the title loading a saved game, counts of its calls in one area, and targeted static
decompilation of its skinning and hair routines cross-checked against machine code. These checks do not establish
behaviour across all titles or builds.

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

## How many dispatches a frame holds

In a steady stretch of play in one area, a frame holds about 4,665 compute dispatches beside 4,766 draws.
:observed[one area of one run] Most are small: the commonest size is a single thread group, `Dispatch(1, 1, 1)`, 377
of the dispatches of one command-list batch, and one program alone is dispatched 411 times a frame with that size.
:observed[one area of one run] The programs that animate characters account for much of the count, the hair-strand
ones dispatched with 1 to 64 thread groups at a time:

| Programs | Dispatches a frame | Confidence |
|---|---|---|
| Hair strands: `CS_InterpolateStrands`, `CS_SolvePerVertConstraint`, `CS_WavePerSplineConstraint`, `CS_CachePrevPosition` | about 794 | :observed |
| Character skinning: `CS_PedStandardSkinning_*`, `SkinningDefaultVelocity`, `CS_UpdatePosePosition` | about 805 | :observed |
| Small matrix products: `CS_SmallMatMulOperation`, `CS_VecMatMulAlignedOperation` | about 395 | :observed |

The rows are counted over the same stretch. :observed[one area of one run] The matrix programs, run beside the
skinning ones, are taken to evaluate learned deformers of the characters. :inferred

The skinning programs write into two buffers the title sets up once at start, from the effect `ped_skinning_cs`: one
of 6,553,600 four-byte elements (25 MiB) and one of 13,107,200 (50 MiB), each kept with its capacity and a cursor set
to 0. It also maps 19 vertex-format keys to 13 skinning passes there. :observed[the title's start-up code for skinning]
The output-slice allocator rounds each requested size up to 16 bytes and advances a separate cursor in each of these
two pools. :observed[targeted static decompilation and machine-code cross-check] Many meshes, each of its own vertex
format, writing into two shared buffers fits the hundreds of skinning dispatches a frame. :inferred
The hair programs come from the effects
`smh_sim_0` to `smh_sim_7`, `smh_gen_*` and `smh_modify`, and the programs that skin geometry for ray tracing from
`bvh_skinning` and `bvh_skinning_smh`. :observed[the title's start-up code for hair and ray tracing]

### Skinning job lists

In the checked producer and consumer routines, ped skinning uses 144-byte linked job records, with chains inserted
into three sets of 13 head pointers. :observed[targeted static decompilation and machine-code cross-check]
The checked callers select set 0, 1 or 2 according to work class; interpreting the sets as successive frames is not
substantiated by those callers. :observed[targeted static decompilation and machine-code cross-check]

The consumer walks all 13 buckets of the selected set. For each job it selects a technique and pass using the bytes
at `+0x8c` and `+0x8d`, binds a 96-byte payload at `+0x20` and additional per-job state, and dispatches
`ceil(count / 32) × 1 × 1`, using the count at `+0x84`.
:observed[targeted static decompilation and machine-code cross-check] The high bit of the flag at `+0x88` requests a
second sweep after resource-state operations, with a distinct shader selection and a group count at `+0x6c`.
:observed[targeted static decompilation and machine-code cross-check]

### Hair solver step budgets

In the checked hair work-registration routine, an unsigned atomic maximum over active records' bytes at `+0xe5`
updates a shared step byte. The solver clamps the shared step count to 120 and checks individual records' step
budgets. :observed[targeted static decompilation and machine-code cross-check]

:::open[What determines each hair record's step budget?]
The inputs that determine the per-record budget have not been verified. The skinning and hair scheduling checks
do not establish whether dispatches can safely be fused or whether fusion would improve performance.
:::

## Dispatches counted in threads

The ray-tracing builder library the title ships (see
[Ray-tracing acceleration structures on the console](/concepts/console-ray-tracing/)) runs two of its node-writing
programs through command-list method #80 rather than `Dispatch`, passing the value of the hardware's dispatch-initiator
register (`COMPUTE_DISPATCH_INITIATOR`) with them: `0x20` or `0x8020`. :observed[the builder's dispatches in runs of
one title] Bit 5 of that register is `USE_THREAD_DIMENSIONS`, so the counts these dispatches give are threads, not
thread groups: the hardware runs as many groups as it takes to cover the count, the last one only partly filled.
:inferred Bit 15, set in the second value, selects 32-lane waves on RDNA. :inferred

Taken as group counts instead, the counts run each node writer on far more threads than there are nodes. The writers
then write past the end of the block of instance nodes they fill, by up to 120 KiB, into the structures next to it, and
the title's programs that read instance nodes fault on a misaligned address some 110 to 121 seconds into loading the
save. :observed[runs of one title with the counts taken as groups] At the fault, the bytes at the faulting place are
those the GPU wrote there late, not those the CPU recorded, which places the damage on the GPU's own writes.
:observed[one run] With the counts taken as threads (the count divided by the group size, rounded up, as groups, and the
lanes past the count switched off) the fault no longer occurs and the save reaches the world. :observed[runs of one
title]

Anything that stands in for the console's command list must therefore read method #80's initiator and take the counts
as threads when bit 5 is set. :inferred
