---
title: Command lists on the console (D3D12.X)
description: "How a console title records into a Direct3D 12.X command list without calling it: inlined writers that put packets at a write pointer kept in the command-list object, the fields of that object they read and write, the 32 bytes an inlined SetPipelineState stores before it checks for room, the less common methods it calls through the table, and how it issues its mesh draws."
sources:
  - title: "Direct3D 12 documentation: ID3D12GraphicsCommandList"
    url: https://learn.microsoft.com/en-us/windows/win32/api/d3d12/nn-d3d12-id3d12graphicscommandlist
    note: the methods of a graphics command list, in the order of their declaration
  - title: XCL
    url: https://github.com/xcl-dev/xcl
    note: an Xbox Series compatibility layer; the names it gives the extended methods by slot, and the arguments of CopyPageMappingsBatchX
  - title: PAL
    url: https://github.com/GPUOpen-Drivers/pal
    note: "AMD's platform abstraction library; its GFX9+ graphics pipeline sets DB_RENDER_OVERRIDE.FORCE_SHADER_Z_ORDER when the pixel shader's Z_ORDER is Re-Z"
---

On PC a Direct3D 12 command list is an interface: every call goes through its table of methods into the driver.
:sourced[Direct3D 12 documentation] A console title built against the extended (D3D12.X) headers records many of its
calls without that: the call is compiled into the title, and it writes the command's packet straight into the command
list's buffer, using pointers the command-list object keeps at fixed offsets.
:observed[disassembly of one title's executable] Only when the buffer has no room does the inlined code call the
method through the table. :observed[disassembly of one title's executable]

Anything that stands in for the console's command list therefore has to look like it in memory, not only in its
method table: the title reads and writes those offsets itself. :inferred

## The inlined writers

An inlined writer loads the write pointer at `+0x18`, compares it with the end pointer at `+0x30`, and, if the
pointer is below the end, writes its packet there and stores the advanced pointer back at `+0x18`. If not, it calls
the method through the table at `+0x00`. :observed[disassembly of one title's executable] One of them writes an
8-byte packet: a dword taken from a table in the object, chosen by the call's first argument, then the low 32 bits of
its second argument. :observed[disassembly of one title's executable] The second argument is computed as a GPU
address, so this is a root-argument call. :inferred

A scan of the title's whole code section for this pattern finds 40 inlined writers. Between them they touch the
following fields of the command-list object past the pointers; no writer reaches past `+0x564`.
:observed[the 40 writers a scan of the executable finds]

| Offset | Size | Use by the inlined writers | Confidence |
|---|---|---|---|
| `+0x00` | 8 | the method table, called when there is no room | :observed |
| `+0x18` | 8 | write pointer: read, compared, advanced | :observed |
| `+0x30` | 8 | end pointer the write pointer is compared with | :observed |
| `+0x38` | 4 | read 13 times; written once, with `0xFFFFFFFF` | :unknown |
| `+0x3C`, `+0x3E` | 2, 1 | written once each, by the writer that sets `+0x38` (`0` and `1`) | :unknown |
| `+0x40`, `+0x48`, `+0x50` | 8 each | read or addressed, 13 or 14 times each, never written | :unknown |
| `+0x140` | 1 | set to 1 (14 stores); the root-argument writer sets it when its table entry is below `0x40000000` | :unknown |
| `+0x144` | 1,024 | a table of 256 dwords, indexed by the call's first argument; the entry is the packet's first dword | :observed |
| `+0x544` | 32 | written by the inlined `SetPipelineState` (below) | :observed |
| `+0x548` | 1 | flags, read twice; for a table entry of `0x40000000` or more, the root-argument writer adds `0x400` to it when either of the low two bits is set and the entry's second byte is below `0xE1` | :observed |

## The inlined SetPipelineState

The inlined `SetPipelineState` compares the pipeline state with the one the title last set and does nothing if it is
the same. Otherwise it copies 32 bytes from the pipeline state object, its bytes `0x10` to `0x30`, into the
command-list object at `+0x544` to `+0x564`, with two 16-byte stores, and only then compares the write pointer with
the end. With no room it calls method 25 of the table. :observed[disassembly of one title's executable] Method 25 is
where `SetPipelineState` is declared in Direct3D 12's graphics command list. :inferred

The 32-byte store is unconditional: it happens whether the packet is then written inline or the method is called.
:observed[disassembly of one title's executable] A command-list object smaller than `0x564` bytes has the title write
past its end on every pipeline change. Run on a stand-in whose command-list objects were smaller than that, the store
landed on the next object in memory and zeroed its method table, and the title then crashed calling method 139
(`+0x458`) through it. :observed[two crash dumps of one title]

## Methods called through the table

Over one run of about 150 seconds, from launch through loading into a saved game in the world (1,500 frames
presented), calls to the less common extended methods of the title's command lists and allocators were counted where
they reach the method tables, with their call sites and arguments. :observed[one run] The names are those an outside
compatibility layer gives these slots. :sourced[XCL]

| Interface and slot | Calls | Call sites | What the arguments show | Confidence |
|---|---|---|---|---|
| Allocator #8, `Reset` | 1,813 | one | — | :observed[one run] |
| Allocator #9 | 2,011 | two | a function and a context; the function allocates memory of a given size and alignment from the title's own heap | :observed[one run and the disassembly] |
| Command list #26, `ResourceBarrier` | 35 | several | every barrier of UAV type; 29 follow a dispatch, 6 a copy | :observed[one run] |
| Command list #75 | 1,786 | one | a flag, 0 in 1,780 calls and 1 in 6 | :observed[one run] |
| Command list #101 | 34 | two | `(2, 1)` 17 times and `(2, 0)` 17 times | :observed[one run] |
| Command list #126, `RSSetShadingRate` | 1,781 | one | always the 1×1 rate with both combiners passing it through, so every draw shades at full rate | :observed[one run] |
| Command list #131, `FlushGpuCacheRangeX` | 4 | one | always `(0xC280, 0x20000, 0, 0xFFFFFFFFFF00)` | :observed[one run] |
| Command list #142 | 1,942 | one | a 64-bit value: all ones in 1,809 calls; in the others each 16-bit quarter is `0x0000` or `0xFFFF` | :observed[one run] |
| Command list #146, `Barrier` | 22,241 buffer, 25,947 texture, 2,369 global groups | — | the global barriers come from the ray-tracing builder library (see [ray tracing on the console](/concepts/console-ray-tracing/)) | :observed[one run] |

The allocator #9 callback is how the console runtime takes command memory from the title rather than allocating its
own. :inferred

### Method #75

The title calls #75 right after `SetPipelineState` and `SetGraphicsRootSignature`, with bit 6 of a byte at `+0x55` of
the current program's record as its argument. It keeps the value it last sent in its rendering context, and two places
set that to `0xFF`, a value the flag never takes. :observed[disassembly of one title's executable] This is the only
call site of #75 in the title. :observed[disassembly of one title's executable]

The flag is 1 exactly when the bound pixel program was compiled to test depth in the Re-Z order (`Z_ORDER` 2 in its
`DB_SHADER_CONTROL`; see [a pixel program's depth registers](/concepts/console-serialized-pipeline-state/#a-pixel-programs-depth-registers)).
:observed[two runs' traces and the registers of 8,489 pixel shaders] Replayed over the traced frames of two runs, that
rule predicts a change of the flag to 1 only where the runs made one; the other rules tried (any depth
export, Re-Z or early Z then Re-Z, conservative depth in either direction) each predict calls with 1 that were not
made. :observed[two runs] In this title the Re-Z programs are also exactly those with a conservative depth output that
may only move nearer, so the traces cannot tell those two rules apart. :observed[8,489 pixel shaders]

What the runtime does with the flag is not known: its code was not read. :unknown AMD's PC driver sets the
`FORCE_SHADER_Z_ORDER` bit of `DB_RENDER_OVERRIDE` for every pipeline whose pixel shader is Re-Z, a register outside
the pixel stage's own. :sourced[PAL] #75 is then the console's way of making the same setting per draw: 1 forces the
shader's depth-test order, 0 releases it. :inferred

### Method #101

The two calls of #101 are in the function that clears a pass's targets: `(2, 1)` before a loop that clears the render
targets and the depth target, and `(2, 0)` after it. The pair is made only when the pass clears three or more targets
(the render targets plus one for depth). :observed[disassembly of one title's executable] It thus brackets a run of
clears, as a hint for the clears between the calls. :inferred What the hint changes is not known. :unknown

### Method #142

The value the title passes to #142 lives in its rendering context beside the blend factor, is reset to all ones in
many places, and is set together with the blend factor. :observed[disassembly of one title's executable] Its four
16-bit quarters match the RDNA register that masks samples per pixel of a 2 × 2 quad (`PA_SC_AA_MASK`), so #142 sets a
sample mask for each pixel of the quad, all samples on by default. :inferred

## Mesh draws

The title issues each mesh draw as its own `ExecuteIndirect` of one record, with no count buffer. Over the 675 steady
frames of one run in the world it made 3,707 of them a frame. :observed[one run, counted where the commands are
recorded] Their argument records are not laid out one after another: of the 2,165 mesh draws a frame that follow
another mesh draw with only root-argument commands between them, every one uses the same pipeline as the draw before
it, and none has its arguments directly after that draw's. :observed[the same run] Between the other consecutive mesh
draws stands a `SetPipelineState` in 96% of cases and fixed-function state in 3%; no barrier, heap change or memory
operation separates two of them. :observed[the same run] A frame's mesh draws therefore cannot be merged into fewer
indirect calls without gathering their arguments into one place first. :inferred

:::open[What the fields from +0x38 to +0x50 and the 32 pipeline bytes hold]
The scan shows where the inlined writers read and write, not what the values mean. Which part of a pipeline state the
32 bytes at `+0x544` carry, and what the flags at `+0x548` and the byte at `+0x140` select, has not been worked out.
:::

See also [resource barriers on the console](/concepts/console-resource-barriers/) for the barrier calls of the same
extended command list.
