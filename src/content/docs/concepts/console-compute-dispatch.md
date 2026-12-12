---
title: Compute dispatch sizes on the console (D3D12.X)
description: "How large a compute dispatch a console title issues through Direct3D 12.X: one indirect dispatch a frame with more than 65,535 thread groups in X, past the PC limit, and the full-screen pass it belongs to; how many dispatches a frame holds and which programs make them; how character skinning is split into jobs and dispatched, for drawing and for ray tracing; how the hair strand jobs are recorded, laid out in their buffers, dispatched stage by stage and drawn; how the matrix programs and the imposter transform are queued and sized; and the dispatches its ray-tracing builder counts in threads rather than thread groups."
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
decompilation of its skinning, hair, matrix-graph and imposter routines cross-checked against machine code, and the
resource metadata of its programs. These checks do not establish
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
skinning ones, are taken to evaluate learned deformers of the characters. :inferred In another run, over 20 frames
of play, the programs of the effect `compute_graph_ops` (below) make 30,860 of the 102,768 compute dispatches and the
imposter transform (below) 4,120. :observed[20 frames of one run] Grouped by the effect each program comes from, a
frame of that run holds, of its 5,138.4 compute dispatches on average:

| Programs | Dispatches a frame | Confidence |
|---|---|---|
| `compute_graph_ops` (matrix programs) | 1,543 | :observed[20 frames of one run] |
| Hair, from effects whose names all start `smh_` | 867.5 | :observed[20 frames of one run] |
| Character skinning, `ped_skinning_cs` | 569.7 | :observed[20 frames of one run] |
| Imposter transform | 206 | :observed[20 frames of one run] |
| Skinning for ray tracing | about 150 | :observed[20 frames of one run] |
| Meshlet culling | 119 | :observed[20 frames of one run] |
| Indirect light probes | 73 | :observed[20 frames of one run] |
| Indirect diffuse lighting | 23 | :observed[20 frames of one run] |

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
substantiated by those callers. :observed[targeted static decompilation and machine-code cross-check] Set 0 is emitted
from one path of the frame, sets 1 and 2 from the recording callback that then records the hair stages (below).
:observed[targeted static decompilation and machine-code cross-check]

The consumer walks all 13 buckets of the selected set. For each job it selects a technique and pass using the bytes
at `+0x8c` and `+0x8d`, binds a 96-byte payload at `+0x20` and additional per-job state, and dispatches
`ceil(count / 32) × 1 × 1`, using the count at `+0x84`.
:observed[targeted static decompilation and machine-code cross-check] The high bit of the flag at `+0x88` requests a
second sweep after resource-state operations, with a distinct shader selection and a group count at `+0x6c`.
:observed[targeted static decompilation and machine-code cross-check]

A job is one geometry entry of a skinning request that survives its filters. A request can span several levels of
detail and components; the producer walks each component's geometry entries and keeps or drops them one by one, and
each kept entry becomes one record and one dispatch of `((n + 31) mod 2³²) >> 5` × 1 × 1 groups, `n` being the
entry's vertex count, the dword at `+0x138` of its format record shifted right by 10.
:observed[targeted static decompilation and machine-code cross-check] A finished chain is installed by an atomic
exchange of the 8-byte head at `0x68 × set + 8 × bucket` in the head table, the bucket being the byte `+0x8D` of the
chain's first record, and only after the exchange is the chain's tail linked to the head it replaced; the consumer
still reads `+0x8C` and `+0x8D` of every record rather than trusting the bucket.
:observed[targeted static decompilation and machine-code cross-check] Within the 96-byte payload:

| Payload | Holds | Confidence |
|---|---|---|
| `+0x28` | the first palette base, a dword of a record the owner selects | :observed[targeted static decompilation and machine-code cross-check] |
| `+0x2C` | the second palette base: an alternate base when the owner's record has one, otherwise the same value as `+0x28` | :observed[targeted static decompilation and machine-code cross-check] |
| `+0x40`, `+0x44` | indices of 32-byte heap units, from the geometry and from the owner's record | :observed[targeted static decompilation and machine-code cross-check] |
| `+0x48` | an optional third index of the same kind | :observed[targeted static decompilation and machine-code cross-check] |
| `+0x4C` | the low 15 bits of the geometry's dword at `+8`, the field the mesh draws are sized from | :observed[targeted static decompilation and machine-code cross-check] |

The standard skinning variant numbered 8, the most dispatched, has two regions of code of which one invocation runs at
most one. Each region reads a table of 48-byte records, at one of the two palette bases, through the same eight 12-bit
indices of the vertex, three 16-byte vectors a record, and sums them into twelve weighted components.
:observed[the program's code] In one capture the table bound there holds 895,654 records of 48 bytes.
:observed[one capture] A record of three four-component rows is a 3 × 4 matrix, so the table is the characters'
bone-matrix palette and a vertex has up to eight bone influences. :inferred The two regions differ in how they treat
zero: one substitutes a positive zero for a product when either factor compares equal to zero, where the other
multiplies, so the two can give different results for signed zeros and non-finite inputs. :observed[the program's code]

Over 570 frames of steady play in one run, the effect makes 546.56 dispatches a frame, all on the compute queue,
240.56 of them of variant 8; of its 14 programs, the standard variants 4, 6, 7 and 10 are not dispatched in that
stretch. :observed[570 frames of one run] Earlier in the same run the effect also dispatches on the graphics queue,
14,956 times. :observed[one run] The count of every program holds still for long stretches: per ten frames, 5,680
dispatches over 140 frames, then 5,547 and 5,480, then 5,390 over the last 410 frames. :observed[570 frames of one
run]

Within a command-list batch, the dispatches of one program follow one another in long runs, each dispatch preceded by
a bind of the slot-1 table with a handle used only once in the batch: :observed[four batches of two captures]

| Batch | Dispatches | Groups | Runs of one program | Longest run, variant 8 | Confidence |
|---|---|---|---|---|---|
| 1 | 208 | 9,414 | 21 | 113 | :observed[one batch] |
| 2 | 61 | 3,446 | 7 | 13 | :observed[one batch] |
| 3 | 44 | 1,255 | 5 | 33 | :observed[one batch] |
| 4 | 612 | 18,582 | 13 | 107 | :observed[one batch] |

### Skinning for ray tracing

The programs of `bvh_skinning` take their work from a list of 16-byte entries, a key and a selector, that several
routines append to each frame and one resets. Each entry names a job of `0x78` bytes covering `C` sources of `0x48`
bytes each, `C` being the low 31 bits of the dword at `+0x18` of the job's record at `+0x28`; jobs whose source pointer
is null are skipped. :observed[targeted static decompilation and machine-code cross-check] A builder writes one
176-byte row per source into an array it then copies to the GPU, and a second walk over the same list makes one
dispatch per job: :observed[targeted static decompilation and machine-code cross-check]

```text
root constants = (prefix, C, flags, the first source's dword at +0x30)
groups = ceil(floor(J.dword(+0x44) / (3 if class = 10 else 1)) / 32), 1, 1
prefix = prefix + C
```

`prefix` starts at 0 and is the index of the job's first row, `class` is the low four bits of the job's first dword,
and `flags` has bit 0 set when a factor the title keeps is 2 or more and bit 1 when the class is 1.
:observed[targeted static decompilation and machine-code cross-check]

```layout
title: Ray-tracing skinning row (selected fields)
size: 176
fields:
  - {at: 0x38, size: 4, type: u32, name: source value, level: unknown, note: "the source's +0x10, the previous row's value when it is all ones"}
  - {at: 0x3C, size: 4, type: u32, name: index, level: observed, note: "low 24 bits a 32-byte index, high byte from the title's factor"}
  - {at: 0x40, size: 4, type: u32, name: start, level: observed, note: "first vertex of the source within the job"}
  - {at: 0x44, size: 4, type: u32, name: count, level: observed, note: "the source's vertex count, its format record's +0x138 >> 10"}
  - {at: 0x48, size: 4, type: u32, name: heap index, level: observed, note: "32-byte heap unit of the source's geometry"}
  - {at: 0x4C, size: 4, type: u32, name: job offset, level: observed, note: "low 24 bits: the sizes of the jobs before it"}
  - {at: 0xA8, size: 4, type: f32, name: transform index, level: observed, note: "index into a separate stream of 64-byte units"}
  - {at: 0xAC, size: 4, type: f32, name: source value, level: unknown, note: "the source's +0x14 as a float, the previous row's when all ones"}
```

The first `0x18` bytes hold three pairs of values from the source's format record, the third pair skipped for
class 7. :observed[targeted static decompilation and machine-code cross-check] Each thread of a dispatch finds its row
by walking the rows from `prefix` and taking the first whose range of `start` and `count` holds its index, the lanes of
a wave going on together while any of them is still searching. :observed[the code of two of the programs] The
builder checks the array's capacity and can stop early, while the dispatch walk still uses every job's full `C`.
:observed[targeted static decompilation and machine-code cross-check]

In two captured batches every job's `prefix` is the one before it plus that job's `C`, from 0:
:observed[one batch each of two captures]

| Batch | Dispatches | Rows | Largest `C` | Groups of jobs with more than one row, of all | Confidence |
|---|---|---|---|---|---|
| 1 | 79 | 502 | 41 | 20,373 of 20,853 | :observed |
| 2 | 136 | 500 | 44 | 15,670 of 16,532 | :observed |

`SkinningDefaultVelocity` is the most dispatched of these programs, 96.1 times a frame over 570 frames of steady play,
beside `PedBlendShapesSecMotionVelocity` and `PedVelocity`; in the first batch five of its dispatches carry flags 3
and 51 flags 1. :observed[570 frames of one run; one batch] Variant 8 of the ordinary skinning and
`PedBlendShapesSecMotionVelocity` declare the same pair of inputs (`t93`, `t94`) at different places in their
tables, which the two other velocity programs do not. :observed[the programs' metadata]

## The hair strand jobs

The hair programs are recorded in nine stages, called in order on one command-list context from the recording
callback that first emits skinning sets 1 and 2. :observed[targeted static decompilation and machine-code cross-check]

| Order | Stage | Confidence |
|---|---|---|
| 1 | Pose variants for the simulation nodes and the guides' pre-skinning | :inferred |
| 2 | Base simulation and position history (below) | :observed[targeted static decompilation and machine-code cross-check] |
| 3 | Loop of a variable number of iterations (below) | :observed[targeted static decompilation and machine-code cross-check] |
| 4 | Pose update | :observed[targeted static decompilation and machine-code cross-check] |
| 5 | Two generation streams of `InterpolateStrands` | :observed[targeted static decompilation and machine-code cross-check] |
| 6 | Mask over both streams' output | :observed[targeted static decompilation and machine-code cross-check] |
| 7 | A pass over a second job list, technique hash `0xDFC00B35`, purpose not known | :unknown |
| 8 | Style, one dispatch per layer | :observed[targeted static decompilation and machine-code cross-check] |
| 9 | A pass that sorts the job list again and is sized from the job's dword at `+0x0C` | :unknown |

The techniques are looked up by hash: the lowercase Jenkins one-at-a-time hash of their names, `0x613129F1` for
`InterpolateStrands`. :observed[hashes recomputed from the names, in the order the trace dispatches them] Every
program of these stages keeps one layout of root arguments: slot 0 a one-dword table pointer at user dword 4, slot 1
four constants at user dwords 5 to 8. :observed[the resource metadata of 37 of the title's programs] Each stage
varies the four constants per job over a single descriptor table, where the character skinning binds other tables
per job. :observed[one trace]

### How the stages are recorded

Recording callbacks wait in a ring of 128 pointers to 48-byte records; a callback queued while all 128 are taken is
not inserted. :observed[targeted static decompilation and machine-code cross-check] The record's ID
indexes a table of 92 dwords, each `0x80000000` until start-up assigns it: an entry of `0x80000000` has the callback recorded inline on the thread
that drains the ring, any other value hands it to one of the worker threads (five slots at start).
:observed[targeted static decompilation and machine-code cross-check] Start-up assigns 91 IDs: 0, `0x3E`, `0x3F` and
`0x40` keep `0x80000000` and the other 87, among them `0x3A` of the skinning and hair callback, are set to `0x1F`.
:observed[every assignment in the start-up routine] Two different callbacks can carry the same ID.
:observed[targeted static decompilation and machine-code cross-check]

```layout
title: Recording callback record
size: 48
fields:
  - {at: 0x00, size: 8, type: ptr, name: wait object, level: observed, note: "may be null; when set, recording can wait on it"}
  - {at: 0x08, size: 8, type: ptr, name: callback, level: observed}
  - {at: 0x10, size: 8, type: ptr, name: owner, level: observed, note: "the callback's first argument"}
  - {at: 0x18, size: 4, type: u32, name: argument, level: observed, note: "the callback's second argument"}
  - {at: 0x1C, size: 4, type: u32, name: id, level: observed, note: "indexes the routing table"}
  - {at: 0x20, size: 8, type: u64, name: sequence, level: observed, note: "a counter's value before the record raised it"}
  - {at: 0x28, size: 8, type: ptr, name: chain, level: observed, note: "head of further entries, null when queued"}
```

Around skinning sets 1 and 2 the callback records waits and signals on cross-queue counters, five of which the skinning
effect creates at start as `0x58`-byte objects, each with a key and two role bytes, `1, 2` or `2, 1`:
:observed[targeted static decompilation and machine-code cross-check]

| Counter | Roles | Recorded |
|---|---|---|
| 1 | 1, 2 | a wait before set 0, on one path |
| 2 | 2, 1 | a signal after set 0, on the same path |
| 3 | 1, 2 | signalled by the main context, waited on before set 1 |
| 4 | 2, 1 | signalled after set 2, waited on by the main context |
| 5 | 1, 2 | signalled by the main context, waited on before set 2 |

The signal after set 2 is recorded before the hair stages, so it marks the end of skinning and not of the hair; the
hair work has a pair of counters of its own. :observed[targeted static decompilation and machine-code cross-check]
Which context records each set follows two routing bytes and the type of the context; the waits and signals are
skipped on contexts of types 1 and 2. :observed[targeted static decompilation and machine-code cross-check] The value
signalled is a counter the title raises after it finishes, stages and flushes its command packets.
:observed[targeted static decompilation and machine-code cross-check]

### Jobs and slots

Each strand job is a 240-byte record built on the stack and sized; atomic additions then reserve its index and add
its counts to global totals before it is copied into the published array. :observed[targeted static decompilation and
machine-code cross-check] Workers take the jobs by atomic increment, skip those whose `+0x7C` is 0, give each a slot
(`+0xAC`) from a second counter and write the job's index into a 16-bit list that is later sorted in place, so slot,
sorted position and job index all differ. :observed[targeted static decompilation and machine-code cross-check] The
worker also reserves the job's output ranges and copies 336 bytes of the object the job's handle names into a
per-slot array; the programs read that array at 336 bytes a slot, and a second table of 176-byte records beside it.
:observed[the routines and the programs compared]

```layout
title: Strand job (selected fields)
size: 240
fields:
  - {at: 0x64, size: 4, type: f32, name: iteration base, level: observed, note: "x in the iteration scalar below"}
  - {at: 0x68, size: 4, type: u32, name: handle, level: observed, note: "low 16 bits index the object table, bits 16-23 must match its generation"}
  - {at: 0x6C, size: 4, type: u32, name: n0, level: observed, note: "items of the second generation stream"}
  - {at: 0x70, size: 4, type: u32, name: n1, level: observed, note: "items of the first generation stream"}
  - {at: 0x74, size: 4, type: u32, name: N, level: observed, note: "n0 + n1; 12-byte packed records reserved"}
  - {at: 0x78, size: 4, type: u32, name: pose count, level: observed, note: "16-byte pose records, when 0x84 is 0"}
  - {at: 0x7C, size: 4, type: u32, name: generated count, level: observed, note: "N × width; 0 skips the job"}
  - {at: 0x80, size: 4, type: u32, name: style count, level: observed, note: "layers × N × 0xDD"}
  - {at: 0x84, size: 4, type: u32, name: node count, level: observed, note: "simulation nodes; 0 takes the pose path"}
  - {at: 0x8C, size: 4, type: u32, name: node index, level: observed}
  - {at: 0x90, size: 4, type: u32, name: node offset, level: observed}
  - {at: 0x94, size: 4, type: u32, name: guide offset, level: observed}
  - {at: 0x98, size: 4, type: u32, name: pose offset, level: observed}
  - {at: 0x9C, size: 4, type: u32, name: previous pose offset, level: observed, note: "all ones when there is none"}
  - {at: 0xA0, size: 4, type: u32, name: generated offset, level: observed, note: "Q"}
  - {at: 0xA4, size: 4, type: u32, name: style offset, level: observed}
  - {at: 0xA8, size: 4, type: u32, name: packed offset, level: observed, note: "P"}
  - {at: 0xAC, size: 4, type: u32, name: slot, level: observed}
  - {at: 0xC4, size: 2, type: u16, name: spline count, level: observed, note: "12-byte guide records"}
  - {at: 0xC8, size: 2, type: u16, name: denominator, level: observed}
  - {at: 0xCA, size: 2, type: u16, name: second denominator, level: observed}
  - {at: 0xCC, size: 2, type: u16, name: first stream key, level: observed}
  - {at: 0xCE, size: 2, type: u16, name: second stream key, level: observed}
  - {at: 0xD2, size: 2, type: u16, name: simulation variant, level: observed}
  - {at: 0xD6, size: 1, type: u8, name: second stream mode, level: observed}
  - {at: 0xD7, size: 1, type: u8, name: wave size, level: inferred, note: "8 to 32 allows the wave spline solver"}
  - {at: 0xDB, size: 1, type: u8, name: layers, level: observed}
  - {at: 0xDC, size: 1, type: u8, name: width, level: observed, note: "d: a generated record is 16 × d bytes"}
  - {at: 0xDD, size: 1, type: u8, name: style width, level: observed, note: "e"}
  - {at: 0xDE, size: 1, type: u8, name: previous width, level: observed}
  - {at: 0xDF, size: 1, type: u8, name: cascade width, level: observed, note: "segments drawn into the shadow cascades on one route"}
  - {at: 0xE0, size: 1, type: u8, name: cascade style width, level: observed}
  - {at: 0xE5, size: 1, type: u8, name: iterations, level: observed}
  - {at: 0xE8, size: 1, type: u8, name: flags, level: observed, note: "bit 0 iterate, bit 1 simulation rather than pose, bit 5 drawn layer by layer"}
  - {at: 0xE9, size: 1, type: u8, name: flags, level: observed, note: "bit 3 keeps position history, bit 5 matched against a draw request, bit 6 not drawn"}
  - {at: 0xEA, size: 1, type: u8, name: flags, level: observed, note: "bit 1 masked, bit 2 drawn by the compute route"}
  - {at: 0xEB, size: 1, type: u8, name: passes, level: observed, note: "which simulation passes run"}
  - {at: 0xEC, size: 1, type: u8, name: results, level: observed, note: "bits 1 and 2 set by the passes and fed back"}
```

Each output class has its own counter; with `v` the counter's value before the job's addition, the worker stores
offsets into the class's base: :observed[targeted static decompilation and machine-code cross-check]

| Class | Reserved | Stored | Offset |
|---|---|---|---|
| Packed records, 12 bytes | `+0x74` | `+0xA8` | base + 12v |
| Generated records, 16 bytes | `+0x7C` | `+0xA0` | base + 16v |
| Style, 16 bytes, when `+0x80` ≠ 0 | `+0x80` | `+0xA4` | base + 16v |
| Simulation nodes, 16 bytes, when `+0x84` ≠ 0 | `+0x84` | `+0x8C` = v, `+0x90` | base + 16v |
| Guides, 12 bytes, same branch | `+0xC4` | `+0x94` | base + 12v |
| Pose, 16 bytes, when `+0x84` = 0 | `+0x78` | `+0x98` | base + 16v, with `+0x8C` to `+0x94` set invalid |

### The two strand buffers

All six classes live in one buffer of 4-byte elements (A). :observed[targeted static decompilation and machine-code
cross-check] A second buffer of 36-byte elements (B) holds the simulated positions and their history. :inferred
Their sizes come from a setting read at start: :observed[targeted static decompilation and machine-code cross-check]

| Setting | A | B |
|---|---|---|
| 1 | 60 MiB | 250,000 elements |
| 2 | 90 MiB | 350,000 elements |
| 3 | 120 MiB | 520,000 elements |
| Any other | 45 MiB | 150,000 elements |

With `C` the size of A and `H` half of it, each frame places the classes around the previous frame's pose range, which
it keeps for the pose history unless that range is longer than `H` or starts strictly between 0 and `H`:
:observed[targeted static decompilation and machine-code cross-check]

| Previous pose base | Pose | Generated | Style, packed | Nodes, guides |
|---|---|---|---|---|
| 0 | `C − R` | 0 | `G`, `G + L` | `H`, `H + U` (0, `U` when `C = R`) |
| `H` or above | 0 | `R` | `R + G`, `R + G + L` | 0, `U` |

`R`, `G`, `L` and `U` are the frame's pose, generated, style and node totals in bytes. The pose range thus moves
between the two ends of A every frame. :inferred On the second placement the pose range and the simulation nodes
start at the same byte, and on the first the generated records start where the previous pose range began, so the
stages' order is what keeps these ranges from overwriting each other's live data. :inferred

The programs reach A and B through the one table at different byte displacements, and two programs can use the same
register for different views: :observed[the resource metadata of 37 programs]

| Register | Displacement | Programs | View |
|---|---|---|---|
| `t71` | 672 | all 37 | the 336-byte slot array :inferred |
| `u6` | 1152 | 32 | A, writable :inferred |
| `t73` | 480 | vertex, spline, wave-spline and blend solvers | A, read through the node offset :inferred |
| `u6` | 1056 | history and the four solvers | B, writable :inferred |
| `t73` | 512 | ten simulation-fed generation variants | B, read :inferred |
| `t72`, `t20` | 576, 704 | mask | the mask's texture and lookup inputs :inferred |

### Generation

The generation stage runs two passes over the sorted list with `InterpolateStrands`: first every job's `n1` items,
then its `n0`, switching technique when a job's key changes and skipping jobs with nothing to do. Each dispatch is
`((n + 31) mod 2³²) >> 5` × 1 × 1 groups, with root word 3 the slot and word 0 the 32-bit float `n` / denominator,
capped at 255 (an unordered comparison also gives 255); words 1 and 2 are left as they were.
:observed[targeted static decompilation and machine-code cross-check] The key is built from job flags (`0x20`, `0x40`,
`0x80`, `0x100`), with bit 0 added for the first pass and, for the second, by the mode at `+0xD6`: 8 or 2 for
mode 0 (by `+0xE8` bit 7), 16 for mode 1, 4 for mode 2; another mode or a zero count gives key 0.
:observed[targeted static decompilation and machine-code cross-check]

The worker writes both streams' ranges into the slot's object, the first stream's after the second's, so memory
holds them in the reverse of the order they run: :observed[targeted static decompilation and machine-code cross-check]

| Runs | Items | Packed records | Generated records |
|---|---|---|---|
| First | `n1`, at `+0x10C` | `+0x108` = P + 12 × n0 | `+0x110` = Q + 16 × d × n0 |
| Second | `n0`, at `+0x104` | `+0x100` = P | `+0x6C` = Q |

In one batch the stage makes 130 dispatches over 75 slots, 6,557 groups, from 13 program variants: the first four
variants address through `+0x108` and `+0x110`, the other nine through `+0x100` and `+0x6C`, and the first 60
dispatches (4,398 groups) come before the other 70. :observed[one batch of one run, its programs matched by hash] The variants have groups of 32
threads and vote across the group at 9 or 11 sites. :observed[the 13 programs] Item `i` of a stream addresses its packed
record at `p + 12i` and its generated record from `q + 16 × d × i`, `16 × d` bytes long. :observed[the 13 programs]

The mask runs for jobs with `+0xEA` bit 1, root words (0, 0, 0, slot), `ceil(N / 64)` groups of 64 threads. For each
item below `N` it reads the dword at `P + 12i + 8` as two coordinates, samples a texture at level 0 and combines it
with a lookup through the object's `+0x58` into the 176-byte table; where the result is above 0.1 it writes zero to
the last dword of the item's generated record, its only store. :observed[targeted static decompilation and the
program compared] The style stage dispatches once per layer `0` to `+0xDB − 1`, root words (layer, 0, 0, slot), each
time with `ceil(+0x80 / 64)` groups, the count of all layers together; the program divides the item index by `e` and
returns without storing when the quotient reaches `N`. :observed[targeted static decompilation and the program
compared] So with more than one layer each dispatch runs more groups than its layer has items. :inferred

### Simulation and iterations

The base simulation stage sorts the list and runs these passes by the bits of `+0xEB`; passes for bits `0x02`,
`0x04` and `0x40` also exist and are not decoded. :observed[targeted static decompilation and machine-code
cross-check]

| Bits of `+0xEB` | Program | Groups in X | Confidence |
|---|---|---|---|
| `& 0x01` | `CachePrevPosition` | `ceil(+0x84 / 64)` | :observed |
| `& 0x08` | `SolvePerVertConstraint` | `ceil(+0x84 / 64)` | :observed |
| `& 0x18` = `0x08` | `SolvePerSplineConstraint` | `ceil(+0xC4 / 8)` | :observed |
| `& 0x18` = `0x18`, and a global switch on | `WavePerSplineConstraint_32` | `+0xC4` | :observed |
| `& 0x20` | `LodBlend` | `ceil(+0x84 / 64)` | :observed |

Bit 4 of `+0xEB` is set by the worker when the global switch is on and `+0xD7` is from 8 to 32.
:observed[targeted static decompilation and machine-code cross-check]

The iteration stage takes the largest `+0xE5` of the jobs with `+0xE8` bit 0 (raised by an atomic maximum), clamps it
to 120 and runs that many iterations of four passes; a job takes part in iteration `i` while `i < +0xE5`.
:observed[targeted static decompilation and machine-code cross-check] For the vertex pass, with `x` the float at
`+0x64`, `a = max(1.8 × x, x)` and `n = +0xE5`, the scalar `a + (i × (x − a)) / n` is packed as
`trunc(scalar × 4095) & 4095` with a weight, `n` and the slot; the weight is 1 when `n` is 0, 0.5 when it is 1, and
`fma(min(n − 2, 5), 0.1, 0.5)` in single precision otherwise. :observed[targeted static decompilation and machine-code
cross-check] So each iteration eases the scalar from `a` back to `x`. :inferred

:::open[What determines each job's iteration count?]
The inputs that set `+0xE5` have not been followed, and the one batch traced had a zero iteration count on every
cache and vertex dispatch, so the loop has not been seen running.
:::

### Position history

Before the object is copied to its slot, the worker updates the object's current and previous node offsets, with `S`
a per-thread frame stamp and `stamp` the one the simulation stage last wrote: :observed[targeted static decompilation
and machine-code cross-check]

```text
old = O.u32(+0xF0)
if old == 0xFFFFFFFF or (J.u8(+0xE9) & 8) == 0:  O.u32(+0xF4) = J.u32(+0x8C)
else if stamp == S - 1:                            O.u32(+0xF4) = old
else:                                              O.u32(+0xF4) is left as it was
O.u32(+0xF0) = J.u32(+0x8C)
```

`CachePrevPosition` copies three 32-bit values per element from the element at the previous offset to bytes 12 to 23
of the element at the current one, in B. :inferred `S` counts frames. :inferred After the frame, a routine walks the
list and, when the stamp is `S − 1`, copies `+0xEC` bits 2 and 1 into the object's flags at `+0x214` and the spline
count into its `+0x14C`. :observed[targeted static decompilation and machine-code cross-check]

The pose path keeps its own history: the object's `+0xFC` and `+0x56` hold the last pose offset and width, which the
next job takes into `+0x9C` and `+0xDE` when the object's flags allow it, all ones and 0 otherwise.
:observed[targeted static decompilation and machine-code cross-check] The pose update dispatches `ceil(+0x78 / 64)`
groups with root words 0, 1 and 3 the previous offset, the previous width and the slot, and sets `+0xEC` bit 2.
:observed[targeted static decompilation and machine-code cross-check] As that bit becomes the object's `+0x214` bit 0,
which lets the next job take the history, a pose job has a previous pose only after an update has run for its
object. :inferred In one batch, the 44 pose dispatches sorted by
previous offset leave gaps that are all multiples of 16 × the previous width, and each gap divided by 16 and rounded up to
groups of 64 gives the group count of that job's dispatch, 43 of 43. :observed[one batch of one run]

### One batch

In the traced batch the 75 slots split into 31 simulated jobs, each with a cache pass and a vertex solve of the same
group counts as its pre-skinning (1,101 groups in each pass), and 44 pose jobs; the 31 take 4 ordinary and 27 wave
spline solves. :observed[one batch of one run] Of the 6,557 generation groups, 5,570 are pose-fed, as are 1,082 of the
1,095 groups of the 21 masked slots; the 39 style dispatches each have their own slot and layer 0.
:observed[one batch of one run]

### Drawing the strands

The generated strands are drawn by walking the 16-bit job list again, for the visibility pass and for the shadow
cascades (`VS_HairStrandGeometry` with `PS_SmhCascadeShadow`). :observed[targeted static decompilation and
machine-code cross-check; one capture's programs] One routine packs the four root dwords of every such draw: the
mode, the float bits of a scale, a 16-bit half float above a segment count in the low byte, and the job's slot
(`+0xAC`). :observed[targeted static decompilation and machine-code cross-check]

| Route | Jobs drawn | Segments, modes | Draw | Confidence |
|---|---|---|---|---|
| Visibility, graphics | mask at `+0x30` overlaps the request, `+0xE9` bit 5 matches it, `+0xBC` ≠ 0, `+0xE9` bit 6 clear; jobs of the compute route left out when the pass asks | width (`+0xDC`), mode 0; or, with `+0xE8` bit 5, style width (`+0xDD`) and modes 1 to the layer count (`+0xDB`) | `2 × segments` vertices, `N` (`+0x74`) instances, scale 1 | :observed[targeted static decompilation and machine-code cross-check] |
| Visibility, compute | the same, with `+0xEA` bit 2 | the same | `ceil((segments − 1) × N / 64)` groups | :observed[targeted static decompilation and machine-code cross-check] |
| Shadow cascade | from the owner's own list; the owner's mask picks `+0xC0` or `+0xBC` | `+0xDF` and `+0xE0`, or width and style width | `2 × segments` vertices, `trunc(N × scale + 0.5)` instances (a fused multiply-add), skipped at 0 | :observed[targeted static decompilation and machine-code cross-check] |

On the visibility route the half float is `1024 × a / trunc(b + 0.5)` of two floats of the owner, converted with
rounding mode 3. :observed[targeted static decompilation and machine-code cross-check] The cascade's scale is a ratio
involving the job's `+0x4C`, clamped. :observed[targeted static decompilation and machine-code cross-check] The shadow
cascades thus draw fewer strands of a character, and often with fewer segments, than the visibility pass. :inferred

In two captures all 81 visibility draws and all 69 cascade draws have twice the low byte of their third root dword as
their vertex count. :observed[two captures] In one of them ten slots are drawn in both: the 20 cascade draws of those
slots all have the instance count the scale gives from the visibility draw's, and only four of the 20 keep the
visibility draw's vertex count. :observed[one capture]

## The matrix programs' work queue

The small matrix programs come from the effect `compute_graph_ops`, whose techniques include `ZeroTechnique`,
`SmallMatMulTechnique`, `VecMatMulAlignedTechnique` and `GatherAlignedTechnique`.
:observed[targeted static decompilation and machine-code cross-check] Its work is queued as records of `0x68` bytes
in two banks. Queueing a record atomically raises the current bank's count, keeps a reference to the graph it runs,
and copies two 24-byte resource descriptors into the record at `+0x10` and `+0x28`; a separate routine flips and
resets the banks. :observed[targeted static decompilation and machine-code cross-check] A batch driver walks the
records of a bank and calls the graph's dispatcher for each one again and again until the flags it returns stop
asking for more work. The dispatcher switches on an operation byte, binds that operation's resources, picks a
technique and dispatches. :observed[targeted static decompilation and machine-code cross-check]

| Operation | Technique and group count | Confidence |
|---|---|---|
| `0x2E`, field `+0x10` = 1 and `+0x18` a multiple of 4 | `VecMatMulAlignedTechnique`, `ceil(+0x18 / 16)` groups in X | :observed[targeted static decompilation and machine-code cross-check] |
| `0x2E`, field `+0x10` ≠ 1 and `+0x14` ≤ 32 | `SmallMatMulTechnique` (its aligned variant when `+0x14` and `+0x18` are both multiples of 4), `ceil(dimension / 32)` groups in X and in Y | :observed[targeted static decompilation and machine-code cross-check] |
| `0x3C` | `GatherAlignedTechnique` | :observed[targeted static decompilation and machine-code cross-check] |

Operation `0x2E` is a matrix product, with field `+0x10` the rows of its left operand: one row makes it a vector
times a matrix. :inferred The records are queued by a routine that builds the graph's input through callbacks and
uploads it first. :observed[targeted static decompilation and machine-code cross-check]

In one run, a frame early in play holds 2,850 dispatches of these programs from 18 queued records, and a frame of
steady play 1,241 from 8; 24 programs of the effect are dispatched over 20 frames of another run.
:observed[two frames of one run, 20 of another] Of the early frame's operations, 764 are `Zero`, 322 the aligned
vector-matrix product and 182 the aligned gather. :observed[one frame of one run] Every range a `Zero` operation
cleared already held zero before it ran: all 764 clears of the early frame and all 331 of the steady one, compared
byte for byte. :observed[two frames of one run] In the steady frame 330 of the 331 clears belong to matrix products,
and each product the size of its clear runs at least eight other dispatches after it. :observed[one frame of one run]
The `Zero`, vector-matrix and gather programs, like the imposter transform's, never read the Z index of their group.
:observed[the programs' metadata]

:::open[Which characters or deformers own the graphs?]
The routines that queue graph records have been followed two callers up, but which object owns a graph, how often
each runs, and what the resources bound to it hold have not been established.
:::

:::open[Do the graph's clears ever matter?]
Every clear checked found its range already zero, but the dispatches between a clear and its product have not been
decoded, so whether any of them reads or writes the cleared range is not known.
:::

## The imposter transform

The technique `raytracingimpostertransform_dispatch`, listed in the shader pack's metadata for the effect
`billboard_nobump`, is dispatched from a loop over a list of 16-byte entries. :observed[targeted static decompilation
and machine-code cross-check] For each entry the loop reads a 16-bit index at `+0x12E` of the object the entry names,
into an array of `0x44`-byte metadata records; it skips the entry when the index is `0xFFFF` or when the upper half of
the record's dword at `+0x3C` is `0xFFFF`. Otherwise it sets four 32-bit root constants and makes one dispatch of
`ceil(count / 32) × 1 × 1` groups, where `count` is the upper half of the entry's dword at `+8`.
:observed[targeted static decompilation and machine-code cross-check] With `E` that dword and `M` the metadata record,
in 32-bit arithmetic: :observed[targeted static decompilation and machine-code cross-check]

```text
C0 = (M.dword(+0x3C) >> 16) | (E << 16)
C1 = ((M.dword(+0x28) & 0xFFFFFFFC) << 29) | (E & 0x7FFF0000) | (M.dword(+0x3C) & 0xFFFF)
C2 = M.dword(+0x40)
C3 = M.dword(+0x38) & 0x7FFFFFFF
groups = ((E >> 16) + 31) >> 5, 1, 1
```

The program dispatched has thread groups of 32 threads and reads its packed indices and count from these four
constants. :observed[the program and the routine compared] Each entry thus runs one thread per item, up to 32,767
items as `C1` carries the count, and by the technique's name the items are imposters placed in the ray-tracing
structures. :inferred
In one trace 311 imposter dispatches follow one another with the descriptor tables unchanged. :observed[one trace]

:::open[Can the imposter count's top bit be set?]
The group count uses all 16 bits of the upper half of `E`, `C1` only 15 of them. Whether a count of 32,768 or more
occurs, and what the constants index into, has not been checked at run time.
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
