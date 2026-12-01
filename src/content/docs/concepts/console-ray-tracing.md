---
title: Ray-tracing acceleration structures on the console (Xbox Series)
description: "How a console title builds the acceleration structures its ray-traced passes read: a builder library it ships beside its executable, batched build and rehydrate calls, where the builder's buffers lie, and how the title's compute programs walk the trees."
---

A ray-traced pass needs its scene in an acceleration structure: bottom-level structures (BLAS) over each mesh's
triangles and a top-level one (TLAS) over the instances. On PC the Direct3D 12 driver builds them. A console title can
instead build them with a library of its own, `XboxBvhBuilder.dll`, which runs the builds as compute programs on its
command lists. :inferred

This page records what one title does. The evidence is the title's install, its executable's import table, traces of
its builder calls (among them two over 150 and 300 seconds of play) and the RDNA 2 code of its shader pack and of the
builder library; every statement is observed, none proven.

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
:inferred

## What the builder is given

The builder takes the addresses of its results, sources and scratch as root views or inside a root-argument table of
its own, never through descriptor tables. The vertex and index buffer addresses of each geometry sit inside geometry
descriptions that the builder uploads itself. :observed[one 150-second trace] Most index buffers are given with
format 53, `DXGI_FORMAT_R16_TYPELESS`, rather than a typed index format: 1,320 of the 1,504 bottom-level geometries
logged in one trace, the other 184 with format 57, `R16_UINT`. :observed[one 300-second trace] A builder that accepts
only the typed formats of PC Direct3D 12 (`R16_UINT`, `R32_UINT`) thus refuses most of the title's geometry unless
format 53 is read as 16-bit indices. :inferred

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
have not been decoded. Why 18 of 327 structures in one trace break the rule above (a count of zero, or one above the
triangle count) has not been looked at.
:::

## How the title's shaders walk the structures

The title's compute programs walk the four-wide trees themselves, in loops that test the ray against one node after
another with `image_bvh64_intersect_ray` (the form with 64-bit node addresses, without 16-bit ray components).
:observed[the compute programs of the shader pack, decoded as RDNA 2] 64 compute programs of the shader pack do so,
with 716 traversal sites in all. :observed[the compute programs of the shader pack] The hardware tests one node per
instruction and leaves the order of the walk to the program, so the loop and its stack are the title's own code.
:inferred

The sites give the instruction the resource descriptor `0`, `0x80000000`, `0xFFFFFFFF`, `0x890003FF` (four dwords).
:observed[the shader pack's traversal sites] Its base address is 0, so the node address the program passes carries
the whole address of the structure. :inferred The shadow-trace programs form it from the top level's address as
`(address >> 8) << 5` plus the node's offset. :observed[the shadow-trace programs]

What the walks return differs:

| Walk | What it returns | Confidence |
|---|---|---|
| The visibility loops of the irradiance-cache shadow traces (`CS_IrradianceCache_ShadowTrace`, and the second loop of its `_WithFar` variant) | only whether anything was hit, as one register that is set to a non-zero value on a hit and compared with zero after the loop; instance mask `0x40`; no stores, atomics or barriers inside the loop | :observed[the two programs] |
| Every other traversal loop | hit data that later code reads, or a traversal stack shared across the lanes of a wave | :observed[the 64 programs] |

The two visibility loops need neither the closest hit nor its attributes, so an any-hit query (on PC, a `RayQuery`
with `ACCEPT_FIRST_HIT`) gives the same answer. :inferred

The closest-hit loops keep the committed hit in registers while they walk: the hit distance (the register passed as
the ray's maximum distance to `image_bvh64_intersect_ray`, so later nodes are tested against the nearest hit so far),
the address of the hit triangle's node, the address of its instance's node, a hit kind of `0xFE` or `0xFF`, the two
raw barycentrics and a flag that ends the loop. :observed[the traversal loops of the three programs below] The code
after each loop reads the hit's instance, geometry and primitive from the nodes those two addresses point at (see
[The nodes](#the-nodes)). :observed[the same programs] The hit kinds are the front-face and back-face kinds of
Direct3D 12 ray tracing. :inferred

| Program | Traversal loops | Confidence |
|---|---|---|
| `indirect_light_probes:CS_Primary_GatherVBuffer_WithFar` | 8; one of them, of 32 blocks, keeps the nearest translucent hit distance beside the nearest hit | :observed |
| `indirect_diffuse_lighting:CS_ScreenProbes_TraceRays_RayBinning_BVH_Mixed_ShaderBinning_WithFar` | 5 | :observed |
| `sr_tracing:CS_RaytraceVBuffer_RayBinning_ShaderBinning_Mixed_WithFar` | 7, with an image read inside the loop | :observed |

The image read inside the `sr_tracing` loops is an alpha test of the candidate triangle. :inferred Some loops fold a
constant ray flag that treats every triangle as non-opaque, so each candidate goes through the loop's own any-hit
code. :observed[the 32-block loops]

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
| Header | The dword at 52 is the byte offset of the first node; the dword at 56, the offset of an array of 32-bit parent pointers | :inferred |
| Header | The parent of the node at address n is the pointer at the structure's base + (dword at 56) + 4 × ((n >> 3) − (dword at 52) / 64) | :inferred |

The title's code tests a triangle as opaque when `(dword at 48 & 1) | ((flags >> 4) & 3)` equals 1, where `flags` is a
flags word of the walk whose bits 4 and 5 are folded to constants in some loops, and derives the committed status from the committed node address: 0 when it is zero, 2 when bit 2 is set, 1 otherwise.
:observed[the code after the traversal loops] Status 1 and 2 are the triangle and procedural hits of a Direct3D 12
`RayQuery`'s committed status. :inferred

The library also carries programs for partitioned top levels (names beginning `PT_`) and an instance-splitting pass
(`SplitInstances`). :observed[the library's compute programs]

:::open[Do the title's non-opaque triangles matter to its shadow rays?]
The visibility loops' code has not been read for an alpha test or for the opacity flags of the geometry. Whether the
console's walk treats every triangle as opaque for these rays, and whether it applies ray cull flags, is not
established.
:::
