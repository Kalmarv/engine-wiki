---
title: Ray-tracing acceleration structures on the console (Xbox Series)
description: "How a console title builds the acceleration structures its ray-traced passes read: a builder library it ships beside its executable, batched build and rehydrate calls, where the builder's buffers lie, and how the title's compute programs walk the trees."
---

A ray-traced pass needs its scene in an acceleration structure: bottom-level structures (BLAS) over each mesh's
triangles and a top-level one (TLAS) over the instances. On PC the Direct3D 12 driver builds them. A console title can
instead build them with a library of its own, `XboxBvhBuilder.dll`, which runs the builds as compute programs on its
command lists. :inferred

This page records what one title does. The evidence is the title's install, its executable's import table, two
traces of its builder calls (over 150 and 300 seconds of play) and the RDNA 2 code of its shader pack; every statement
is observed, none proven.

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

:::open[What is the compact form a rehydrate call restores?]
The rehydrate call takes full build descriptions beside an array of 64-bit values, which fits sources that hold the
tree but not the triangles. The stored form, and where the title keeps it, have not been decoded.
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

:::open[Do the title's non-opaque triangles matter to its shadow rays?]
The visibility loops' code has not been read for an alpha test or for the opacity flags of the geometry. Whether the
console's walk treats every triangle as opaque for these rays, and whether it applies ray cull flags, is not
established.
:::
