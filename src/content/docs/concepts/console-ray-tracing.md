---
title: Ray-tracing acceleration structures on the console (Xbox Series)
description: "How a console title builds the acceleration structures its ray-traced passes read: a builder library it ships beside its executable, batched build and rehydrate calls, and where the builder's buffers lie."
---

A ray-traced pass needs its scene in an acceleration structure: bottom-level structures (BLAS) over each mesh's
triangles and a top-level one (TLAS) over the instances. On PC the Direct3D 12 driver builds them. A console title can
instead build them with a library of its own, `XboxBvhBuilder.dll`, which runs the builds as compute programs on its
command lists. :inferred

This page records what one title does. The evidence is the title's install, its executable's import table, and one
trace of its builder calls over 150 seconds of play; every statement is observed, none proven.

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
descriptions that the builder uploads itself. :observed[one 150-second trace] 16-bit index buffers are given with
format 53, `DXGI_FORMAT_R16_TYPELESS`, not `R16_UINT`. :observed[one 150-second trace]

Where the buffers lie in the title's address space:

| Buffers | Where | Confidence |
|---|---|---|
| Results of builds, and the TLAS instance arrays | the committed GPU heaps (see [Graphics memory on the console](/concepts/console-graphics-memory/)) | :observed[one 150-second trace] |
| Rehydrate destinations and sources, all 556 | a 24 GiB range at `0x11FFFF0000` that the title maps for the GPU only | :observed[one 150-second trace] |
| Build scratch, all 509 (BLAS and TLAS) | around `0x1A50700000` | :observed[one 150-second trace] |
| Vertex buffers, 2,217 of 2,219; index buffers, 2,035 of 2,219 | the GPU-only range, or memory whose allocation was not identified | :observed[one 150-second trace] |

:::open[What holds the build scratch?]
The scratch addresses lie outside the GPU-only range. Whether they belong to one of the title's GPU heaps (one of
596 MB is committed with a coherent protection) or to a reserved graphics range has not been established.
:::

:::open[What is the compact form a rehydrate call restores?]
The rehydrate call takes full build descriptions beside an array of 64-bit values, which fits sources that hold the
tree but not the triangles. The stored form, and where the title keeps it, have not been decoded.
:::
