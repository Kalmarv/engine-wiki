---
title: Ray-tracing acceleration structures on the console (Xbox Series)
description: "How a console title builds the acceleration structures its ray-traced passes read: a builder library it ships beside its executable, batched build and rehydrate calls, where the builder's buffers lie, how the title fills its instance arrays, the top levels and instance masks in play, how the title's compute programs walk the trees, the masks and candidate test of the probe walks, and how the screen-probe traces are fed from bins of rays."
---

A ray-traced pass needs its scene in an acceleration structure: bottom-level structures (BLAS) over each mesh's
triangles and a top-level one (TLAS) over the instances. On PC the Direct3D 12 driver builds them. A console title can
instead build them with a library of its own, `XboxBvhBuilder.dll`, which runs the builds as compute programs on its
command lists. :inferred

This page records what one title does. The evidence is the title's install, its executable's import table, traces of
its builder calls (among them two over 150 and 300 seconds of play), the RDNA 2 code of its shader pack and of the
builder library, the DXIL and CPU code of that library, and the executable's own code around the builder; every statement is observed, none proven.

## The builder library

The title ships `XboxBvhBuilder.dll` (884,224 bytes) beside its executable. :observed[the install] The executable
imports six functions from it, members of a C++ class `XboxBvhBuilder`, whose decorated names give their arguments:
:observed[the executable's import table]

| Function | Arguments | Confidence |
|---|---|---|
| Constructor | an `ID3D12Device11` and a `bool` | :observed |
| Destructor | none | :observed |
| `BuildRaytracingAccelerationStructureBatched2X` | an `ID3D12GraphicsCommandList6`, a count and an array of `D3D12XBOX_BUILD_RAYTRACING_ACCELERATION_STRUCTURE_BATCHED_DESC2` | :observed |
| `RehydrateRaytracingAccelerationStructureBatched2X` | an `ID3D12GraphicsCommandList8`, a count, an array of `D3D12_BUILD_RAYTRACING_ACCELERATION_STRUCTURE_DESC` and an array of 64-bit values; returns a 32-bit result | :observed |
| `GetRaytracingAccelerationStructurePrebuildInfo` | the build inputs, a `D3D12XBOX_XDXR_STREAM_DESC`, and the prebuild info it fills | :observed |
| `CopyRaytracingAccelerationStructure` | an `ID3D12GraphicsCommandList4`, two addresses and a copy mode | :observed |

The library also exports an unbatched `BuildRaytracingAccelerationStructure`, which the title does not import.
:observed[the library's exports] The title thus builds only in batches, and besides building it rehydrates: it
restores structures stored in a compact form, which needs the full build descriptions of their geometry. :inferred

The library carries its compute programs as Direct3D shader containers, among them construction, refit (`RefitBVH4`)
and leaf-rehydration programs, and the title registers them with the device at run time like its own.
:observed[the library; one launch] The structures are four-wide (BVH4), the node form that RDNA 2's
`image_bvh_intersect_ray` reads (see [Console serialized pipeline state](/concepts/console-serialized-pipeline-state/)).
:inferred Two of its node-writing programs are dispatched with counts of threads rather than thread groups, through
command-list method #80 (see [Dispatches counted in threads](/concepts/console-compute-dispatch/#dispatches-counted-in-threads)).
:observed[runs of the title]

Updates go through the library's refit programs. `RefitBVH4` rewrites only the bounding boxes held in a structure's
internal (box) nodes, leaving its triangle nodes as they are, and `CopyForBVHUpdate` copies nothing when its source
and destination root views hold one address and its root constant 1 is 0, the form in which the title's update batches
dispatch it. :observed[the two programs' code, and the addresses of one traced frame] In a steady stretch of play in
one area, the title dispatches `RefitBVH4` and `ReloadTriangles` about 63 times a frame each, and the library's update
programs about 200 times a frame in all. :observed[one area of one run]

## What the builder is given

The builder takes the addresses of its results, sources and scratch as root views or inside a root-argument table of
its own, never through descriptor tables. The vertex and index buffer addresses of each geometry sit inside geometry
descriptions that the builder uploads itself. :observed[one 150-second trace] Its construction program reads each geometry's
description as a 32-byte record: the vertex buffer address at 0, the index buffer address at 8 and the address of the
geometry's 3 × 4 transform at 16, which it loads only when that address is not zero.
:observed[the RDNA 2 code of one construction program of the library] Most index buffers are given with
format 53, `DXGI_FORMAT_R16_TYPELESS`, rather than a typed index format: 1,320 of the 1,504 bottom-level geometries
logged in one trace, the other 184 with format 57, `R16_UINT`. :observed[one 300-second trace] Format 53 does not
hold a plain list of 16-bit indices: the library reads it as a packed, clustered index format of its own (see
[Packed index buffers](#packed-index-buffers)). :observed[the code of the library's `ReloadTriangles` program]

Each top-level build gives its instances as one contiguous array of instance descriptions
(`D3D12_ELEMENTS_LAYOUT_ARRAY`), never as an array of pointers to them: over 53 seconds in the world, 113 batched build
calls built 1,472 structures and 83 rehydrate calls restored 1,250, 2,637 bottom levels and 85 top levels in all, and
all 85 top levels, 74,120 instances between them, used the array layout. :observed[53 seconds of one run] Over a
longer run of 330 seconds the title built 17,975 bottom levels and 1,159 top levels (1,108,673 instances between them),
rehydrated 3,339 structures and made 1,193 calls to `CopyRaytracingAccelerationStructure`; none of the geometries it
built was of the procedural (bounding-box) type, all were triangles. :observed[one 330-second run]
The large top levels are built over many instances of fewer bottom levels: 3,255 instances of 790 distinct bottom
levels in one, 1,388 of 101 in another, with instance transforms that scale by up to 512. :observed[the top levels
built in one run] One of the instanced bottom levels holds 12 triangles and is placed, scaled, as slabs 512 units
square and 1 unit deep side by side. :observed[one top level of one run] Twelve triangles are the six faces of a box.
:inferred
Most bottom-level builds update a structure rather than build it anew: in another 330-second run, 87,015 of 93,895
bottom-level builds asked for an update (`PERFORM_UPDATE`), made through 7,684 batched build calls, beside 311
rehydrate calls restoring 3,780 structures and 1,678 copies. :observed[one 330-second run] The builds named 509,553
opaque and 10,290 non-opaque triangle geometries, the rehydrated structures 7,437 and 1,750. :observed[one 330-second run] The 7,014 top-level
builds held 6,724,377 instances between them; 1,415 asked for fast tracing and none for fast building.
:observed[one 330-second run] In a third run of 330 seconds, 2,017 frames in the world, the title made about 61 bottom-level
updates a frame, refitting about 291,000 triangles a frame. :observed[one 330-second run] Refitting in place suits geometry that moves without changing its triangles, such as
skinned meshes, which is what these updates are taken to be. :inferred

The title's own code around the builder groups at most 16 structures into one batched build or rehydrate call. For a
bottom-level batch it gives each structure the build's scratch or the update's scratch, as its geometry record asks,
rounded up to 256 bytes, and it starts a new call early when the next structure's scratch would not fit in the scratch
range it was given. An update names the structure as both its source and its destination and sets `PERFORM_UPDATE`
(`0x20`) in the build flags, so the structure is refitted in place. :observed[the title's code that calls the builder]
The counts above fit the cap: 93,895 bottom-level builds in 7,684 calls is about 12 a call, and 1,472 structures in 113
calls about 13. :observed[one 330-second run, and 53 seconds of another] The same code keeps a graphics-queue and an
async-compute version of each call (build, compaction copy and rehydrate), which differ only in the command-list
context they record into. :observed[the title's code that calls the builder]

Where the buffers lie in the title's address space:

| Buffers | Where | Confidence |
|---|---|---|
| Results of builds, and the TLAS instance arrays | the committed GPU heaps (see [Graphics memory on the console](/concepts/console-graphics-memory/)) | :observed[one 150-second trace] |
| Rehydrate destinations and sources, all 556 | a 24 GiB range at `0x11FFFF0000` that the title maps for the GPU only | :observed[one 150-second trace] |
| Build scratch, all 509 (BLAS and TLAS) | outside the GPU-only range | :observed[one 150-second trace] |
| Build scratch, all 303 | a range of about 2.7 GiB that the title reserves as graphics memory, not one of its committed heaps | :observed[one 300-second trace] |
| Vertex buffers, 2,217 of 2,219; index buffers, 2,035 of 2,219 | the GPU-only range, or memory whose allocation was not identified | :observed[one 150-second trace] |
| 733 vertex buffers, among them those of 182 of the 184 geometries given with `R16_UINT` indices | the same reserved range as the build scratch | :observed[one 300-second trace] |

The CPU never touches the pages of that reserved range that hold the scratch and these vertex buffers.
:observed[one 300-second trace] Their contents are written by the GPU alone, the scratch by the builder and the vertex
buffers by the title's own compute programs, such as skinning. :inferred

### Packed index buffers

The library's `ReloadTriangles` program, which rewrites the triangles of a structure from its geometry's buffers,
takes a branch of its own for index format 53. :observed[the program's DXIL] In that branch it tests bit 15 of the
geometry's vertex stride, loads 12 bytes from the start of the index buffer, and finds each triangle's three vertices
through 7-bit fields of a packed word, at bits 0, 7 and 14, each selecting a 16-bit entry of a table of vertex
indices. :observed[the program's DXIL] Read together, the buffer is a 12-byte header (a cluster count and a
primitive count), 16-byte cluster descriptions, one 32-bit word per triangle holding its cluster from bit 21 and its
three cluster-local vertices, and per cluster a table that maps local vertices to the geometry's 16-bit vertex
indices. :inferred

| Field | Meaning | Confidence |
|---|---|---|
| Vertex stride, bit 15 | set: the triangle's winding is reversed (its first and third vertices swap); the stride is the low 15 bits | :inferred |
| Vertex stride, as given | some geometries of the title give strides with bit 15 set, such as `0x8008` (32,776) | :observed[runs of the title] |
| Vertex format 16, `R32G32_FLOAT` | in one branch the program reads 16 bytes at 32 and at 16 bytes before the vertex buffer, which fits a dequantising origin and scale for positions packed as 24, 24 and 16 bits | :inferred |

On the CPU side, the library turns a geometry's vertex format into a code of its own through a switch of 13 DXGI
formats: 6, 10, 11, 13, 16, 24, 28, 31, 34, 35, 37, 49 and 51. :observed[the library's code] These are the 13 vertex
formats Direct3D 12 ray tracing accepts at tier 1.1, from `R32G32B32_FLOAT` down to `R8G8_SNORM`. :inferred

:::open[Is the packed index layout complete?]
The 7-bit fields, the 16-bit vertex table and the 12-byte header are read from the reload program's code; what the
16 bytes of a cluster description hold, and whether the construction program reads format 53 the same way, have not
been checked against decoded geometry.
:::

### Instance arrays

The title fills each top level's instance array itself, on the CPU, from source records of 96 bytes that a manager of
its scene keeps, one per instance. :observed[the title's code that fills the instance arrays]

```layout
title: Instance source record
size: 96
fields:
  - {at: 0, size: 64, type: "float4[4]", name: vectors, level: observed, note: "three axes and a position; the instance's 3 × 4 transform is their first three components, transposed"}
  - {at: 64, size: 4, type: u32, name: instance ID and mask, level: observed, note: "bits 0–23 the instance ID, 24–31 the instance mask; copied to the instance unchanged"}
  - {at: 72, size: 8, type: u64, name: "contribution, membership and flags", level: observed, note: "bits 0–23 the contribution to the hit-group index, 24–58 the top levels the instance belongs to, 59–63 five flags"}
  - {at: 80, size: 8, type: u64, name: bottom level, level: observed, note: "the address of the instance's bottom-level structure"}
```

The title writes each 64-byte instance description from the record: :observed[the title's code that fills the
instance arrays]

| Instance bytes | Taken from | Confidence |
|---|---|---|
| 0–47, the transform | the record's three axes and position, transposed: row `r`, column `c` is component `r` of vector `c` | :observed |
| 48, ID and mask | the record's dword at 64 | :observed |
| 52, contribution and flags | the low 24 bits of the record's qword at 72, and a flags byte made from its five flags: flag 0 gives `4`, else flag 1 gives `8`; flag 2 gives `1`, else flag 3 gives `2`; flag 4 gives `0xC0` | :observed |
| 56, bottom level | the record's address at 80 | :observed |

The flag values are Direct3D 12's instance flags: `4` `FORCE_OPAQUE`, `8` `FORCE_NON_OPAQUE`, `1`
`TRIANGLE_CULL_DISABLE` and `2` `TRIANGLE_FRONT_COUNTERCLOCKWISE`, so an instance is never both forced opaque and
forced non-opaque. :inferred The function that makes the flags byte, lifted from the executable and run on all 256
values of its input byte, gives this mapping on every one and keeps the input's upper bits. :proven[the function run
on all 256 inputs] `0xC0` is no flag of the PC headers; its meaning on the console is not established. :unknown

Before writing the record, the title may turn the three axes by a 3 × 3 basis from a table of its own (48-byte
entries), named by a 16-bit index in the instance's job, and leaves the position as it is. :observed[the title's code]
It composes the instance ID and the hit-group contribution from the object's ID, a parameter word of the object and a
mode bit of the manager, and keeps 24 bits of each. :observed[the title's code] The mask is the caller's, or, when a
byte of the manager is set, bit 7 of the caller's mask with bits 0–6 taken from a count `n` read from the object's
parameter word: the lowest `n` of them when a bit of that word is set, all seven when it is not.
:observed[the title's code] What the mask bits stand for has not been read; the shaders [below](#how-the-titles-shaders-walk-the-structures) test `0x40` in the
irradiance-cache shadow traces and `0xFF` in the back-face loops.

A manager feeds up to 35 top levels at once. Walking its records in order, the title puts an instance into top level
`i` only when bit `i` of the record's membership is set, and each top level has a limit: an instance past it loses its
bit and is left out. :observed[the title's code] Each top level keeps two or three instance arrays and writes a frame's
instances into one of them, chosen by a frame counter modulo their number. :observed[the title's code] The title asks
for a build of every top level it admits each frame without comparing its instances with the previous frame's.
:observed[the title's code]

### Top levels and masks in play

One run of the title kept five top levels live, built 10,244 times with 9,792,249 instances in all, and none of the
builds was an update. :observed[one run] Of the 746,209 geometries in its bottom-level builds, 732,968 (98.2%) were
opaque; the rehydrated structures held 7,422 opaque geometries and 1,715 non-opaque ones. :observed[the same run]

In another run of 330 seconds, each build's instances were read as the build was recorded, and an instance counted as
active when its bottom-level address was not 0. Every instance was active, and two top levels hold almost all of them:
:observed[one 330-second run, every build]

| Top level | Builds | Instances a build | Masks, by share of the instances | Confidence |
|---|---|---|---|---|
| A | 2,001 | 3,297 | `0x60` 33.9%, `0x10` 20.7%, `0x20` 17.1%, `0x40` 16.9%, `0x80` 4.8%, `0x04` 4.2%, `0x08` 2.2%, `0x01` 0.3% | :observed |
| B | 2,001 | 1,460 | `0x10` 46.0%, `0x20` 21.0%, `0x40` 21.0%, `0x60` 11.1%, `0x80` 0.6%, `0x04` 0.2% | :observed |
| C | 1,933 | 1 | `0x10` 97.5%, `0x60` 1.6%, `0x80` 0.8%, `0x40` 0.1% | :observed |
| D | 2,001 | 2 | `0x40` | :observed |
| E | 2,001 | 1 | `0x40` | :observed |

Every mask but `0x60` sets a single bit. :observed[the same run] About one build of each top level a frame
fits the rule above. :inferred

## Rehydrated structures

Each structure a rehydrate call restores has a stored header that carries a primitive count. :observed[two traces of
the rehydrate calls] That count is often lower than the number of triangles in the build descriptions passed with it:
in one trace, 436 of 442 rehydrated structures differ (360 triangles against a header count of 322, 1,330 against
1,273); in another, 309 of 327 have a header count above zero and at most the triangle count, and the other 18 do not.
:observed[two traces] The offline build that made the stored structures drops degenerate triangles, so the header
counts the primitives kept while the descriptions still list every triangle of the mesh. :inferred

:::open[What is the compact form a rehydrate call restores?]
The rehydrate call takes full build descriptions beside an array of 64-bit values, which fits sources that hold the
tree but not the triangles. Beyond the primitive count of its header, the stored form, and where the title keeps it,
have not been decoded, nor what the negative dword at 56 of a rehydrated structure counts. Why 18 of 327 structures in one trace break the rule above (a count of zero, or one above the
triangle count) has not been looked at.
:::

## How the title's shaders walk the structures

The title's compute programs walk the four-wide trees themselves, in loops that test the ray against one node after
another with the hardware's node test. 64 compute programs of the shader pack do so, with 716 traversal sites in all,
and they use both forms of the instruction: :observed[the compute programs of the shader pack, decoded as RDNA 2]

| Form | Programs | Sites | Confidence |
|---|---|---|---|
| `image_bvh64_intersect_ray`: 64-bit node addresses, without 16-bit ray components | 24 | 78 | :observed |
| `image_bvh_intersect_ray`: 32-bit node addresses | 40 | 638 | :observed |

The screen-probe traces (`CS_ScreenProbes_TraceRays_*`) use the 64-bit form; the distant-shadow programs
`RTDistantShadowTrace32_Tiled` and `RTDistantShadowTraceTemporalUpsample4X32_Tiled` use the 32-bit form, as the `32` of
their names suggests. :observed[the forms decoded in those programs] The hardware tests one node per instruction and
leaves the order of the walk to the program, so the loop and its stack are the title's own code. :inferred

Read loop by loop, the 64 programs hold 397 traversal loops. :observed[the 64 programs, decoded as RDNA 2]

In one area of the world only 13 of the 64 are dispatched, among them the two distant-shadow programs and one
screen-probe trace. :observed[one 330-second run in one area]

Almost every site gives the instruction the resource descriptor `0`, `0x80000000`, `0xFFFFFFFF`, `0x890003FF` (four
dwords): 706 of the 712 sites of one survey of the pack. :observed[the shader pack's traversal sites] Its base address
is 0, so the node address the program passes carries the whole address of the structure. :inferred The shadow-trace
programs form it from the top level's address as `(address >> 8) << 5` plus the node's offset. :observed[the
shadow-trace programs]

:::open[What do the 32-bit walks reach?]
With a base address of 0, a 32-bit node address cannot carry every address the 64-bit form can. Which sites are the six
with another descriptor, how the 32-bit walks form their node addresses, and whether they walk the builder's structures
or trees of the title's own have not been read.
:::

What the walks return differs:

| Walk | What it returns | Confidence |
|---|---|---|
| The visibility loops of the irradiance-cache shadow traces (`CS_IrradianceCache_ShadowTrace`, and the second loop of its `_WithFar` variant) | only whether anything was hit, as one register that is set to a non-zero value on a hit and compared with zero after the loop; instance mask `0x40`; no stores, atomics or barriers inside the loop | :observed[the two programs] |
| Every other traversal loop | hit data that later code reads, or a traversal stack shared across the lanes of a wave | :observed[the 64 programs] |

The two visibility loops need neither the closest hit nor its attributes, so an any-hit query (on PC, a `RayQuery`
with `ACCEPT_FIRST_HIT`) gives the same answer. :inferred

### The masks and flags of the probe walks

Three of the dispatched programs walk two top levels bound side by side, a near one and a far one, and a third
structure bound after them. Their walks test these instance masks and ray flags: :observed[the 17 walks of the three
programs, each followed back to the structure it is given]

| Program | Near | Far | Third | Confidence |
|---|---|---|---|---|
| `CS_ScreenProbes_TraceRays_*` | 1 walk: `0xDA`, `0x210` | 2 walks: `0xDA`, `0x210` | 2 walks: `0xFF`, `0x200` | :observed |
| `CS_IrradianceCache_GatherVBuffer_WithFar` | 3 walks: `0x58`, `0x200` | 4 walks: `0x58`, `0x200` | 1 walk: `0xFF`, `0x200` | :observed |
| a third program | 1 walk: `0x48`, `0x200`; 1 walk: `0x58`, `0x210` | 2 walks: `0x48`, `0x200` | — | :observed |

By the flags of Direct3D 12 ray tracing, `0x200` skips procedural primitives and `0x10` culls back faces; no walk forces
opacity. :inferred The `0xFF` walks of the third structure are the [back-face loops](#back-face-loops). :inferred A mask
that shares no bit with `0xDA` (`0x20`, `0x04`, `0x01` and their combinations) is reached by none of the near or far
walks, and only by the `0xFF` walks of the third structure. :observed[the walks' masks] In the run above that is
21.6% of top level A's instances and 21.2% of B's. :observed[one 330-second run] The `0x58` walks pass over 26.5% of A's
instances and 21.9% of B's, the `0x48` walks over 47.0% and 67.8%, the `0x10` instances making the difference.
:observed[one 330-second run] The hardware drops an instance whose mask fails the test at the instance leaf, before
it enters that instance's bottom level, so what an excluded instance costs a walk is the top level's own nodes.
:inferred

### The candidate test

A non-opaque triangle the probe walks meet goes through their candidate step, which reads a material word: the first
dword of a 116-byte record in a table of the title's, at the index of the instance's hit-group contribution plus the
hit's geometry index. :observed[the three programs' code] The first of these conditions that holds decides the
candidate: :observed[the programs' candidate steps, run over both faces and all 1,024 combinations of bits 8–17,
124,928 cases]

| Word | Result | Confidence |
|---|---|---|
| bit 12 set | rejected; the near walk can record the nearest distance and set a flag | :observed |
| bit 11 set | rejected; the near walk can record the nearest instance ID's low 10 bits plus 1 | :observed |
| any of bits 14–17 set (`0x3C000`) | rejected; in the screen-probe near walk bit 17 sets a tag that stays set for the rest of the walk | :observed |
| bit 9 set | rejected; the nearest instance ID's low 10 bits are kept where a walk records them | :observed |
| none of these | accepted in the screen-probe walks; the irradiance-cache walks accept a front face, and a back face only when bit 8 is set | :observed |

The walks of the third structure do not read the word: a non-opaque front face lowers the nearest-front-face distance
and is rejected, and a back face is accepted. :observed[the same cases] A word with none of `0x3DA00` set is thus
accepted by every main walk of the screen-probe trace, and, with bit 8 also set, by the irradiance-cache walks too.
:inferred Because the tag of bit 17 stays set, the order in which the walk meets the triangles can change what it
returns. :inferred

The closest-hit loops keep the committed hit in registers while they walk: the hit distance (the register passed as
the ray's maximum distance to `image_bvh64_intersect_ray`, so later nodes are tested against the nearest hit so far),
the address of the hit triangle's node, the address of its instance's node, a hit kind of `0xFE` or `0xFF`, the two
raw barycentrics and a flag that ends the loop. :observed[the traversal loops of the three programs below] The code
after each loop reads the hit's instance, geometry and primitive from the nodes those two addresses point at (see
[The nodes](#the-nodes)). :observed[the same programs] The hit kinds are the front-face and back-face kinds of
Direct3D 12 ray tracing. :inferred

In two of the probe programs, `CS_ScreenProbes_TraceRays_RayBinning_BVH_Mixed_ShaderBinning_WithFar` and
`CS_IrradianceCache_GatherVBuffer_WithFar`, the any-hit and post-hit code makes 8 to 13 loads from the nodes for each
hit, and those loads serve five values only: the instance's 24-bit ID (`InstanceID`), its contribution to the
hit-group index, its index in the instance array, the hit's geometry index and its primitive index.
:observed[the RDNA 2 code of the two programs] These are the five values a Direct3D 12 or Vulkan ray query returns
for a committed hit. :inferred

| Program | Traversal loops | Confidence |
|---|---|---|
| `indirect_light_probes:CS_Primary_GatherVBuffer_WithFar` | 8; one of them, of 32 blocks, is a back-face loop (below) | :observed |
| `indirect_diffuse_lighting:CS_ScreenProbes_TraceRays_RayBinning_BVH_Mixed_ShaderBinning_WithFar` | 5; one of them, of 32 blocks, is a back-face loop | :observed |
| `sr_tracing:CS_RaytraceVBuffer_RayBinning_ShaderBinning_Mixed_WithFar` | 7, with an image read inside the loop | :observed |

The image read inside the `sr_tracing` loops is an alpha test of the candidate triangle. :inferred

### Back-face loops

The 32-block loops of the probe programs (`CS_Primary_GatherVBuffer*`, `CS_IrradianceCache_GatherVBuffer*` and
`CS_ScreenProbes_TraceRays_*`) fold their ray flags to a constant: `v_and_or_b32 f, x, 3, 8` of an `x` that a
`v_mul_i32_i24 x, 0, y` sets to 0. :observed[the 32-block loops of the shader pack] Their opacity test thus reads
`(dword at 48 & 1) | 2`, which is never 1, so every triangle is non-opaque and goes through the loop's own any-hit
step, and no face is culled. :observed[the same loops] On PC the same flags are `FORCE_NON_OPAQUE` with no cull flag.
:inferred 10 programs of the shader pack hold such a loop: 4 probe gathers and 6 screen-probe traces.
:observed[a check of every traversal loop of the shader pack]

| Step | What the loop does | Confidence |
|---|---|---|
| Entry | the ray's maximum distance is 10000.0 (`0x461C4000`), a second "nearest front face" distance starts equal to it, the committed node address is 0 | :observed |
| Instance test | an instance passes when any of bits 24–31 of its mask word is set (`v_cmp_lt_u32 0xFFFFFF, w`): instance mask `0xFF` | :observed |
| Hit kind | `0xFE` when the reciprocal of the intersection's denominator is above 0, else `0xFF`, then flipped by the instance's counter-clockwise flag | :observed |
| Hit of kind `0xFE` | lowers only the nearest-front-face distance (`v_min_f32`); the walk goes on with the same maximum distance | :observed |
| Hit of kind `0xFF` | is committed: the maximum distance takes its distance and a register its node address | :observed |
| Iteration cap | a counter of the walk's steps; at the cap the loop ends and a flag is set to -1 (0 otherwise) | :observed |
| After the loop | only the maximum distance, the nearest-front-face distance, the cap flag and the committed node address are read, the address only as `!= 0` and `& 4` (the committed status) | :observed |

The table holds for the 32-block loops of the 10 programs. :observed[those loops] Over the 397 loops of the 64
programs, 17 keep such a second distance, lowered to the candidate's distance by a minimum, and make their any-hit
step's choices with selects rather than branches, so that step has no branch of its own.
:observed[the 397 loops, decoded] With no instance, primitive or
barycentrics of the hit read, the walk answers only how far the nearest back face is and how near a front face came.
:inferred Taking `0xFE` as the front
face, as Direct3D 12 does, such a walk tells whether a probe's ray leaves through a back face, that is whether the probe
sits inside geometry. :inferred Since the maximum distance shrinks only on back faces, a front face beyond the final
back face lowers the front distance when the walk reaches it before that back face, so that value depends on the order
of the walk when no front face lies nearer. :inferred

### How the screen-probe traces are fed

The screen-probe trace (`CS_ScreenProbes_TraceRays_RayBinning_BVH_Mixed_ShaderBinning_WithFar`, of the effect
`indirect_diffuse_lighting`) runs indirectly, on rays the frame sorts into bins first. In one captured frame the
dispatches before it are: :observed[one frame of one capture]

| Step | Groups | Confidence |
|---|---|---|
| Clear the bins | not read | :observed |
| Activate rays | 3,600 × 1 × 1 | :observed |
| Evaluate requests | 57,600 × 1 × 1 | :observed |
| Bin offsets (`CS_GenerateRayBinOffsets`) | 1 × 1 × 1 | :observed |
| Clear the counts | 2 × 1 × 1 | :observed |
| Ray coordinates | 57,600 × 1 × 1 | :observed |

The offsets program reads four bin counts and, for each, makes `(count + 31) >> 5` records of one dword: record `j`
holds the bin's base plus `32j` in its low 27 bits, and its top five bits are zero except in the last record, which
holds `count << 27` there, the count modulo 32. It adds to the indirect arguments with four atomic additions, one a bin.
:observed[the programs' code] The coordinate program stores each ray's linear index `i` as
`(i >> 7) | ((i & 127) << 16)`. :observed[the programs' code]

The trace has thread groups of 32. Each group reads one record `W`; a lane runs when `(W >> 27) − 1`, unsigned, is at
least its lane index, so a top field of 0 (a full group, by the wrap of `0 − 1`) runs all 32 lanes and `k` runs the
first `k`. A running lane reads its coordinate at `(W & 0x7FFFFFF)` plus its lane index and unpacks it as
`low16 × 128 + high16`, the ray's linear index again. :observed[the program's code] One trace group thus serves 32
rays of one bin, the last group of a bin only as many as are left. :inferred

## The nodes

The builder's compute programs (read as RDNA 2 from the library) and the code the title's programs run after a walk
read the same fields; together they give part of the node layout. Positions are byte offsets; what each field means is
reasoned from how it is used.

```layout
title: Instance node
size: 128
note: The instance-loading program of the builder writes instance k's node at k × 128 bytes.
fields:
  - {at: 52, size: 4, type: u32, name: contribution and flags, level: inferred, note: "the low 24 bits are read as the instance's contribution to the hit-group index, as in D3D12_RAYTRACING_INSTANCE_DESC"}
  - {at: 60, size: 4, type: u32, name: bottom-level address >> 8, level: inferred, note: "read to reach the instance's bottom level"}
  - {at: 112, size: 4, type: u32, name: description index, level: inferred, note: "the instance's index in the build's instance array, written by the instance-loading program"}
```

The node size and the description index are read from the instance-loading program; the other two fields from the
title's code after its walks. :observed[the builder's instance-loading program; the code after the title's traversal
loops] Offset 52 sits where the Direct3D 12 instance description keeps the same value, so the node likely begins with a
copy of that description. :inferred

| Node | Field | Confidence |
|---|---|---|
| Triangle | The dword at 48: bits 8 and up are the geometry index; bit 0 takes part in the opacity test | :inferred |
| Triangle | The primitive index, at 52 plus four times the node type taken from the low bits of the node's address | :inferred |
| Triangle | The triangle nodes of a structure lie one after another, in the order a rearranging pass of the builder leaves them | :inferred |
| Header | While a structure is built, its first dword is `0x80040006`, the dword at 48 the primitive count and the dword at 52 the offset at which the construction program reads its work list; the dwords at 56 and 60 hold `0x40` and `0x7F7F7F` | :observed[the headers of the builds traced in several runs] |
| Header | The build header is written by an initialisation program of the builder, run as a single thread group, from 40-byte records the CPU writes, each beginning with the address of the structure to set up; root constant 0 of its third root parameter is the record count. One run made about 46 such dispatches, for about 400 headers | :observed[several runs] |
| Header | The dword at 52 is the byte offset of the first node; the dword at 56, the offset of an array of 32-bit parent pointers | :inferred |
| Header | In the finished structures the builder makes, bottom and top levels alike, the dword at 56 is 64 and the dword at 52 is larger, down to 128: the parent pointers lie between the header and the nodes | :observed[the structures built in runs of the title] |
| Header | In rehydrated structures the dword at 56 is negative as a signed number, and the triangle nodes lie one after another from the offset in the dword at 52 | :observed[the structures rehydrated in runs of the title] |
| Header | The parent of the node at address n is the pointer at the structure's base + (dword at 56) + 4 × ((n >> 3) − (dword at 52) / 64) | :inferred |

Walked by this layout, ten structures of one run (four built and four rehydrated bottom levels, and two top levels of
1,340 and 2,994 instances) gave no pointer outside its structure and no vertex that differs from the geometry they
were built from. :observed[ten structures of one run]

The title's code tests a triangle as opaque when `(dword at 48 & 1) | ((flags >> 4) & 3)` equals 1, where `flags` is a
flags word of the walk whose bits 4 and 5 are folded to constants in some loops, and derives the committed status from the committed node address: 0 when it is zero, 2 when bit 2 is set, 1 otherwise.
:observed[the code after the traversal loops] Status 1 and 2 are the triangle and procedural hits of a Direct3D 12
`RayQuery`'s committed status. :inferred

The library also carries programs for partitioned top levels (names beginning `PT_`) and an instance-splitting pass
(`SplitInstances`). :observed[the library's compute programs]

:::open[Is the build header the finished structure's header?]
During a build the dwords at 52 and 56 hold a work-list offset and `0x40`; in a finished structure the dword at 56 is
still 64 and the dword at 52 is the offset of the first node. Whether the builder rewrites the dword at 52 when it
finishes, or the work list and the nodes start at the same place, has not been checked.
:::

:::open[Is kind 0xFE the front face of the console's walk?]
The back-face loops take `0xFE` when the reciprocal of the denominator is positive, flipped by the instance's
counter-clockwise flag. That this is the front face in the sense of Direct3D 12 (clockwise triangles facing the ray)
is reasoned from the kind's value, not checked against a known mesh. The `sr_tracing` program
`CS_RaytraceVBuffer_*` has a 32-block loop of the same shape, in which a ray-direction register is also read after the
loop on a path that the lane masks appear never to take; whether it leaves more than the probe loops has not been
settled.
:::

:::open[Do the title's non-opaque triangles matter to its shadow rays?]
The visibility loops' code has not been read for an alpha test or for the opacity flags of the geometry. Whether the
console's walk treats every triangle as opaque for these rays, and whether it applies ray cull flags, is not
established.
:::
