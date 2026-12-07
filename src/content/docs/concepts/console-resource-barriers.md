---
title: Resource barriers on the console (D3D12.X)
description: "How a console title moves its textures between uses through Direct3D 12.X: enhanced barriers, which name layouts, at command-list slot 146, and almost no legacy state transitions."
sources:
  - title: "Direct3D 12 enhanced barriers specification"
    url: https://microsoft.github.io/DirectX-Specs/d3d/D3D12EnhancedBarriers.html
    note: barrier groups, layouts, sync and access bits, and how they differ from resource states
  - title: XCL (barrier_groups.rs)
    url: https://github.com/xcl-dev/xcl/blob/fdd1ac2dcf67465655e7fc260d2e9347a638ac8c/crates/xcl/src/hle/d3d12x/barrier_groups.rs
    note: an Xbox Series compatibility layer; the command-list slot of Barrier and the call counts of one retail frame
---

A GPU texture must be moved between uses before it is used a different way: from being drawn into as a render target
to being sampled, or from depth testing to being read by a shader. The driver uses the move to decompress or flush
the texture. Direct3D 12 has two ways to say it. Legacy `ResourceBarrier` transitions name resource states. Enhanced
barriers (`Barrier`, which takes groups of texture, buffer and global barriers) name a layout for each texture, plus
the synchronisation and access bits for the work on either side. :sourced[Direct3D 12 enhanced barriers specification]

## Which call a console title uses

On the extended (D3D12.X) command list, `Barrier(groups)` is at vtable slot 146. :sourced[XCL]
(How a title writes into that command list without calling it is on [command lists on the console](/concepts/console-command-lists/).)
A title that uses layouts makes all its texture transitions through that call: one frame of a retail title held
thousands of `Barrier` calls and 15 legacy `ResourceBarrier` calls, all 15 from its upscaler. :sourced[XCL]
Counted over one run of about 150 seconds from launch into the world, the title's `Barrier` calls held 25,947
texture barrier groups, 22,241 buffer groups and 2,369 global ones, the global ones from its ray-tracing builder
library, against 35 legacy `ResourceBarrier` calls, every one a UAV barrier rather than a state transition.
:observed[one run] The commonest buffer barriers move a buffer between being read by shaders (sync `ALL_SHADING`,
access `SHADER_RESOURCE`) and being a copy destination (sync `COPY`, access `COPY_DEST`): at least 6,684 one way and 5,721 back.
:observed[one run]
The textures it moves this way include depth buffers that it moves into the unordered-access layout, so that shaders
can write them. :sourced[XCL]

Between shader writes to unordered-access resources, the title uses the extended command list's own UAV barrier
call, and it uses it often. In one run counted from launch, it made 20,617 of these calls in its first 82 seconds,
up to the first stretch in the world. :observed[one run] It makes them on the loading screens as well. There it
presents 60 frames a second with three draws a frame and no dispatches, and it makes five UAV barrier calls a frame.
:observed[one run, 6 to 12 s after launch]

A layout says how a texture is held; the access bits only say which uses the title makes of it there. A barrier to
the undefined layout means the title no longer needs what the texture holds. :sourced[Direct3D 12 enhanced barriers specification]

:::open[How many barriers a frame holds, and which layouts they use]
The counts above come from one frame of one title, as an outside project reports them. How many `Barrier` calls a
whole capture holds, and which layouts they name, has not been counted.
:::
