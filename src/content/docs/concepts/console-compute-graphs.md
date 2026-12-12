---
title: Matrix graphs on the console (D3D12.X)
description: "How a console title queues and runs its small graphs of half-precision matrix programs (the effect compute_graph_ops): the 104-byte records in two banks and how they are filled, admission into two scratch pools, the driver's sweeps and passes, how each operation picks its technique, root constants and group counts, the unsigned 16-bit views the programs read half floats through, one batch's pass structure, and the head program that reads a graph's output."
sources:
  - title: "AMD RDNA 2 Instruction Set Architecture, section 8.1.4 (D16 instructions)"
    url: https://docs.amd.com/api/khub/documents/Et~wpu9g~Ffl7d9q0QZ~Og/content#page=67
    note: a D16 formatted load or store converts by the resource's format, packing the low component first
---

Besides its draws and its per-job compute work, a console title runs small graphs of matrix operations on the GPU: a
graph is a list of operations (matrix products, clears, gathers, copies and scatters over 16-bit values) that the CPU
queues as a record, and a driver runs every queued graph together, operation pass by operation pass, with the
programs of the effect `compute_graph_ops`. :observed[targeted static decompilation and machine-code cross-check]
The graphs of one batch feed the deformation of characters' heads. :inferred

This page records what one title does. The evidence is targeted static decompilation of the title's executable
cross-checked against its machine code, the machine code of the effect's programs, the descriptor tables and commands
of one captured batch, and counts of the title's dispatches over 570 frames of one run, two frames of another and 20
frames of a third.
These checks do not establish behaviour across all titles or builds. How the title's compute dispatches are sized in
general is on [Compute dispatch sizes on the console](/concepts/console-compute-dispatch/).

## Queueing a graph

The routine that prepares a graph's input reserves an input range and an output range for it on first use, sized
from the graph's `+0x44` and `+0x4C` halved, so in 2-byte elements. :observed[targeted static decompilation and
machine-code cross-check] It then builds the input in steps: :observed[targeted static decompilation and
machine-code cross-check]

| Step | What it does | Confidence |
|---|---|---|
| Clear | Zeroes a buffer on the stack sized from the graph's `+0x44`, twice that when the graph's 16-bit type at `+0x50` is 7 | :observed[targeted static decompilation and machine-code cross-check] |
| Map | Walks 16-byte records each holding a 16-bit source and a 16-bit destination index; a source of `0xFFFF` puts zero at its destination | :observed[targeted static decompilation and machine-code cross-check] |
| Features | Optional callbacks of the owner add further values by index | :unknown |
| Upload | For type 7, rounds the element count up to a multiple of 8 and converts 32-bit floats to 16-bit ones eight at a time, rounding toward zero; otherwise copies the bytes as they are | :observed[targeted static decompilation and machine-code cross-check] |
| Bind | Places the input and output views at twice their reservation starts, as byte offsets | :observed[targeted static decompilation and machine-code cross-check] |
| Queue | Raises the current bank's record count atomically, then fills the record | :observed[targeted static decompilation and machine-code cross-check] |

Records lie in two banks of `0x1A000` bytes, the record of index `i` in bank `b` at `0x1A000 × b + 0x68 × i` from the
first, so a bank holds at most 1,024 records. :inferred A separate routine flips and resets the banks, clearing each
record's accepted flag as it retires it. :observed[targeted static decompilation and machine-code cross-check]

```layout
title: Graph work record
size: 0x68
fields:
  - {at: 0x00, size: 8, type: ptr, name: graph, level: observed, note: "the graph the record runs"}
  - {at: 0x08, size: 8, type: ptr, name: owner, level: observed, note: "a retained reference to the object the graph works for"}
  - {at: 0x10, size: 24, type: "descriptor", name: input, level: observed, note: "the input view; its byte offset at +0x20"}
  - {at: 0x28, size: 24, type: "descriptor", name: output, level: observed, note: "the output view; its byte offset at +0x38"}
  - {at: 0x40, size: 24, type: "u8[24]", name: unknown, level: unknown}
  - {at: 0x58, size: 4, type: u32, name: small_offset, level: observed, note: "offset in the 1 MiB scratch pool, set on admission"}
  - {at: 0x5C, size: 4, type: u32, name: large_quotient, level: observed, note: "which 24 MiB span the large charge fell in"}
  - {at: 0x60, size: 4, type: u32, name: large_offset, level: observed, note: "offset in the 24 MiB scratch pool, modulo 24 MiB"}
  - {at: 0x64, size: 1, type: u8, name: accepted, level: observed, note: "set on admission, cleared when the bank is retired"}
  - {at: 0x65, size: 3, type: "u8[3]", name: unknown, level: unknown}
```

## Admission and the two scratch pools

At start the title creates two scratch buffers for the graphs, of 24 MiB and 1 MiB, both viewed as 2-byte elements,
and each graph states how much of each it needs (its `+0x54` and `+0x58`). :observed[targeted static decompilation
and machine-code cross-check] The driver takes the bank not being filled and walks its records in order. A record is
admitted when its graph and both views are set, it is not yet accepted, the large cursor plus the graph's large
charge stays strictly below 24 MiB, and the small cursor plus its small charge is at most 1 MiB. The large cursor is
advanced before the small test, so a record that fails only that test still uses up large-pool space.
:observed[targeted static decompilation and machine-code cross-check] An admitted record gets the old cursors as its
offsets, its graph's interpreter state is set to its first operation, and it is marked accepted and appended to a list
on the stack. :observed[targeted static decompilation and machine-code cross-check]

When the accepted records have run, the driver sets both cursors back to zero and scans the bank again, skipping
records already accepted; it returns once a scan accepts nothing. :observed[targeted static decompilation and
machine-code cross-check] The same scratch offsets therefore serve different graphs in successive scans of one bank.
:inferred

## Sweeps and passes

The driver repeats sweeps while any accepted graph still has an operation. A sweep first requests both scratch
buffers, then calls the interpreter on every accepted record in order; bit 0 of the results, combined over the round,
asks for another round. After a sweep each graph moves to its next phase. :observed[targeted static decompilation
and machine-code cross-check]

A graph's operations are grouped by a tag byte; the operations of one group are offered together, and each runs for as
many passes as its kind needs. While the largest pass count of the group exceeds the graph's phase, the next sweep
starts the group again with the phase raised by one; then the group's start moves past it, or the graph follows a link
to its next node. :observed[targeted static decompilation and machine-code cross-check] An operation is dispatched
only in the phases below its own pass count, so in a later phase a graph can be visited without dispatching
anything. :observed[targeted static decompilation and machine-code cross-check]

| Graph field | Meaning | Confidence |
|---|---|---|
| `+0xA0` | the current node | :observed[targeted static decompilation and machine-code cross-check] |
| `+0xA8` | start of the current group of operations | :observed[targeted static decompilation and machine-code cross-check] |
| `+0xB0` | the operation cursor | :observed[targeted static decompilation and machine-code cross-check] |
| `+0xB8` | the largest pass count requested in the group; kept when the group is restarted | :observed[targeted static decompilation and machine-code cross-check] |
| `+0xC8` | how many nodes have been followed | :observed[targeted static decompilation and machine-code cross-check] |
| `+0xC9` | the current tag | :observed[targeted static decompilation and machine-code cross-check] |
| `+0xCA` | the phase | :observed[targeted static decompilation and machine-code cross-check] |
| `+0xCB` | flags: 1, plus 2 on the last node | :observed[targeted static decompilation and machine-code cross-check] |

## Operations

The interpreter switches on an operation byte, binds that operation's resources, sets its root constants, picks a
technique and dispatches. :observed[targeted static decompilation and machine-code cross-check] An operand is a packed
dword: its low three bits select one of eight descriptor slots and the base offset that goes with it, and the rest is a
byte displacement. The constant passed for it is `((packed >> 3) + base) >> 4` in 32-bit arithmetic, a position in
16-byte units, which the programs multiply by 8 to index 16-bit elements. :observed[targeted static decompilation and
machine-code cross-check; the programs' machine code] The large scratch pool's base takes slot 3.
:observed[targeted static decompilation and machine-code cross-check]

### Matrix product, operation `0x2E`

The record is `0x60` bytes, with `M`, `K` and `N` at `+0x10`, `+0x14` and `+0x18`, the destination at `+4` and the two
sources at `+8` and `+0xC`. It runs for `1 + ceil(K / 256)` passes. :observed[targeted static decompilation and
machine-code cross-check] Phase 0 clears the destination; each later phase sets eight root dwords (the three operand
positions, 0, `M`, `K`, `N` and the phase minus one) and dispatches one of the product techniques:
:observed[targeted static decompilation and machine-code cross-check]

| Phase and shape | Technique | Groups | Confidence |
|---|---|---|---|
| 0 | `ZeroTechnique` over `A = M × N` rounded up to a multiple of 8, given the destination and `A / 4` | `ceil(A / 4 / 64)` × 1 × 1 | :observed[targeted static decompilation and machine-code cross-check] |
| later, `M` = 1 | `VecMatMulTechnique`, or `VecMatMulAlignedTechnique` when `N` is a multiple of 4 | `ceil(N / 16)` × 1 × 1 | :observed[targeted static decompilation and machine-code cross-check] |
| later, `M` ≠ 1, `K` ≤ 32 | `SmallMatMulTechnique`, or its aligned variant when `K` and `N` are both multiples of 4 | `ceil(M / 32)` × `ceil(N / 32)` × 1 | :observed[targeted static decompilation and machine-code cross-check] |
| later, `M` ≠ 1, `K` > 32 | one looked up separately for aligned shapes, another for unaligned ones | `ceil(M / 64)` × `ceil(N / 64)` × 1 | :observed[targeted static decompilation and machine-code cross-check] |

`M` is the rows of the left operand, so one row makes the product a vector times a matrix, and the phase minus one
names which 256-wide slice of `K` a pass adds, the clear of phase 0 giving the sum its start. :inferred The clear's
program has each thread clear four 16-bit elements, 8 bytes. :observed[the program's machine code] The aligned
technique for `K` above 32 is `MatMulAlignedTechnique`. :inferred

### Copy and scatter, operation `0x3D`

The record is `0x50` bytes, with the destination `A` at `+4` and a source `B` at `+8`. It runs for one pass when the two
are the same dword and two when they differ. :observed[targeted static decompilation and machine-code cross-check]

- When they differ, phase 0 copies `B` into `A` with `SliceCopyAlignedTechnique`: `E` elements, `E` being `+0x18` when
  `+0x14` is below 2 and `+0x18 × +0x1C` otherwise, root dwords `A, B, 1, E, 1, E, 0, 0` and `ceil(E / 256)` groups.
  :observed[targeted static decompilation and machine-code cross-check]
- The scatter follows (at once when the two are the same) with `ScatterTechnique`, root dwords `A`, `+0x10`, `+0xC`
  and a tail. With `W` the dword at `+0x30`: when `+0x14` is 1, or `+0x44` is 0 and `+0x1C` is 1, the tail is
  `+0x18, W, 1` and the groups `ceil(W / 64) × 1 × 1`; otherwise the tail is `+0x1C, +0x34, +0x44` and the groups
  `ceil(+0x34 / 64) × W × 1`. :observed[targeted static decompilation and machine-code cross-check]

The scatter program, for `x` below root word 4, takes `t = y × word4 + x`, loads a value at element `8 × word1 + t`
and a 32-bit index `j` from two 16-bit halves at `8 × word2 + 2t`, and stores the value at `8 × word0 + y × word3 + j`
when word 5 is nonzero, or at `8 × word0 + j × word3 + x` when it is zero. :observed[the program's machine code]

### Gather, operation `0x3C`

The record is `0x64` bytes, with the destination at `+4` and the sources at `+8` and `+0xC`; it runs in one pass and
sets the three positions and four more root dwords. With `N` at `+0x2C` of 5 or more and `K` at `+0x18`:
:observed[targeted static decompilation and machine-code cross-check]

| Condition, first match | Tail dwords | Groups | Confidence |
|---|---|---|---|
| `+0x10` = 1, or `+0x58` = 0 and `K` = 1 | `1, +0x14, N, 1` | `ceil(N / 64)` × 1 | :observed[targeted static decompilation and machine-code cross-check] |
| `+0x58` ≠ 0 | `+0x14, K, N, +0x58` | `ceil(N / 64)` × 1 | :observed[targeted static decompilation and machine-code cross-check] |
| `K` < 5 | `+0x14, K, N, 0` | `ceil(N / 64)` × 1 | :observed[targeted static decompilation and machine-code cross-check] |
| `K` ≥ 5 | `+0x14, K, N, 0` | `ceil(K / 256)` × `N` | :observed[targeted static decompilation and machine-code cross-check] |

`GatherAlignedTechnique` is used when `K` is a multiple of 4 and `GatherTechnique` otherwise; a smaller `N` takes other
paths. :observed[targeted static decompilation and machine-code cross-check] In the aligned program, with the last
root word nonzero and `N` above 4, lane `x` below `N` reads an index pair at `8 × word2 + 2x`, rebuilds the 32-bit
index `j` from it as `(low & 0xFFFF) | (high << 16)`, reads the element at `8 × word1 + y × word4 + j` and stores it at
`8 × word0 + y × N + x`. :observed[the program's machine code]

### Technique names

The interpreter finds its techniques by hash, the lowercase Jenkins one-at-a-time hash of the name, as the hair
programs do: the executable holds the hashes below, and the names give them. :observed[hashes recomputed from the
names]

| Technique | Hash |
|---|---|
| `GatherTechnique` | `0xA5650E15` |
| `GatherAlignedTechnique` | `0x7DA13393` |
| `ScatterTechnique` | `0x657FEF94` |
| `SliceCopyAlignedTechnique` | `0xF3A8916A` |

## Half floats in unsigned views

The programs read and write their data through typed buffer views of unsigned 16-bit formats, with D16 formatted loads
and stores, and compute on the values with packed half-float arithmetic. In one captured batch every view of the
first three table entries has the same format within a call: :observed[the descriptor tables of one captured batch;
the programs' machine code]

| Program | Calls in the batch | Descriptor word 3 | Format, stride | Instructions of the program | Confidence |
|---|---|---|---|---|---|
| `SmallMatMul` | 77 | `0x0100BFAC` | 11 (`R16_UINT`), 2 bytes | 72 single-component D16 loads, 32 packed half multiplies, 32 packed half fused multiply-adds | :observed[one captured batch] |
| `VecMatMulAligned` | 161 | `0x01045FAC` | 69 (`R16G16B16A16_UINT`), 8 bytes | 6 four-component D16 loads, 4 packed half multiplies, 4 packed half fused multiply-adds | :observed[one captured batch] |

The format sits in bits 12 to 18 of the descriptor's word 3 and the stride in bits 16 to 29 of word 1.
:observed[one captured batch] A D16 load converts by the view's format, and an unsigned integer format converts
nothing: each component's 16 bits arrive as stored, the first in the low half of the register.
:sourced[AMD RDNA 2 Instruction Set Architecture] The matrices are therefore binary16 values carried bit for bit
through unsigned views, and the same views carry 16-bit indices. :inferred A reader that converts the loaded integer to
a float before packing it turns the half `0x3C00` (1.0) into 15360, and one that reinterprets the zero-extended integer
as a 32-bit float and rounds it to half gets `+0` for every one of the 65,536 inputs. :proven[all 65,536 inputs
evaluated]

In the batch all 382 clears view one GPU address with stride 8 and 3,145,728 entries, and every `SmallMatMul` table
views the same address twice, at table bytes 0 and 64, with stride 2 and 12,582,912 entries: 24 MiB each time, the
size of the large scratch pool. :observed[one captured batch] These views are the large pool. :inferred

## Counts

Over 570 frames of one run the six matrix programs are dispatched 200,180 times: :observed[570 frames of one run]

| Program | Dispatches |
|---|---|
| `VecMatMulAligned` | 75,746 |
| `SmallMatMul` | 47,212 |
| `SmallMatMulAligned` | 47,212 |
| `MatMulAligned` | 21,460 |
| `TransposeVecMatMulAligned` | 7,980 |
| `VecMatMul` | 570 |

The two small variants have the same count in every bucket of the run, and in the captured batch each is dispatched 77
times with the same grids in the same order. :observed[570 frames of one run; one captured batch] In another run, a
frame early in play holds 2,850 dispatches of the effect from 18 queued records, and a frame of steady play 1,241 from
8; 24 programs of the effect are dispatched over 20 frames of a third. :observed[two frames of one run, 20 of another]
Of the early frame's operations, 764 are `Zero`, 322 the aligned vector-matrix product and 182 the aligned gather.
:observed[one frame of one run]

Every range a `Zero` operation cleared already held zero before it ran: all 764 clears of the early frame and all 331 of
the steady one, compared byte for byte. :observed[two frames of one run] In the steady frame 330 of the 331 clears
belong to matrix products, and each product the size of its clear runs at least eight other dispatches after it.
:observed[one frame of one run] In the captured batch the clears' requested ranges, split into runs at every command
other than a root binding, form 40 runs of up to 93 clears with no overlap inside a run and 490 overlapping pairs
across runs, 1,916,448 bytes in all and none past byte 915,680. :observed[one captured batch] The `Zero`,
vector-matrix and gather programs, like the imposter transform's, never read the Z index of their group.
:observed[the programs' metadata]

## One batch's passes

The captured batch runs 49 sweeps over nine accepted graphs. Seven of them run the same sequence of operations, and the
other two run operations of their own in the same sweeps. :observed[one captured batch, its dispatches assigned to
graphs by the driver's rules] For each of the seven: :observed[one captured batch, its dispatches assigned to graphs by
the driver's rules]

| Sweep | Operations of each of the seven graphs | Dispatches in the sweep |
|---|---|---|
| 0 to 18 | vector products and the operations before them | |
| 19 | 2 gathers | 18 |
| 20 | 2 products | 22 |
| 21, 22 | 1 sum in each | 15 each |
| 23 | 11 gathers | 85 |
| 24 | 11 clears | 85 |
| 25 | 11 wide products | 93 |
| 26 | 11 additions | 93 |
| 27 | 11 activations | 93 |
| 28 | 11 clears | 93 |
| 29 | 11 narrow products | 93 |
| 30 | the copy of a copy-and-scatter | |
| 31 to 41 | 11 scatter updates, each reading one of the narrow products | |
| 42 | 4 gathers | |
| 43 onward | weighted products and a gather out of the graph | |

The seven graphs together make 581 of the dispatches of sweeps 19 to 29, the other two graphs 124.
:observed[one captured batch] In six of the seven, each of the four gathers of sweep 42 writes 4,673 × 3 halves, and
in the seventh 1,160 × 3. :observed[one captured batch]

Each of the seven runs eleven small two-layer networks side by side, a wide product, a bias addition, an activation and
a narrow product, on inputs gathered for each, and adds their results into three values per vertex of a mesh of 4,673
or 1,160 vertices. :inferred By the operation's name in the effect, the activation is SiLU. :inferred

## Where the output goes

A graph's output view and start are handed to subscribers when the input is prepared. A subscribing object of the
head work keeps them and later takes a copy of both; from that copy the start becomes dword `+0x3C` of a 64-byte
constant block, and a program of `ceil(count / 1024)` groups binds the view. :observed[targeted static decompilation and
machine-code cross-check] For each vertex the program reads a packed dword `m` and reads three consecutive 16-bit
values at `start + 3 × (m >> 16)`, unpacks them to floats and adds them into its result; the low 16 bits of `m` index
something else. :observed[the program's machine code] The graph's output is thus three half floats per vertex, added
to a head mesh's vertices. :inferred

The driver is reached from recording callback `0x24`. On one route it signals a cross-queue counter (key
`0x59994470`) on the main context, waits on it on the second, runs the graphs, then signals a second counter (key
`0x1EF94FC0`) that the skinning and hair callback `0x3A` waits on before it records its skinning releases.
:observed[targeted static decompilation and machine-code cross-check] Contexts of types 1 and 2 take a local path
with neither wait nor signal. :observed[targeted static decompilation and machine-code cross-check]

:::open[Which characters own the graphs?]
The seven graphs of the batch run the same operations over meshes of two sizes, and their output reaches a head
program, but which objects queue them, how often each runs, and what the feature callbacks put in their inputs have not
been established. Nor has the work of the two other graphs.
:::

:::open[Do the graph's clears ever matter?]
Every clear checked found its range already zero, but the dispatches between a clear and its product have not been
decoded, so whether any of them reads or writes the cleared range is not known.
:::
