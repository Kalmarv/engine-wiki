---
title: Graphics memory on the console (Xbox Series)
description: "How a console title gets the memory its GPU reads: heaps committed with console page protections, among them one write-combined heap of 2,199 MiB sized from a budget table in its executable, the nine memory slots that table sizes, a pool of 64 KiB physical pages for its textures, how many textures it keeps, and its 512-slice 3D textures."
sources:
  - title: "Windows documentation: memory protection constants"
    url: https://learn.microsoft.com/en-us/windows/win32/memory/memory-protection-constants
    note: PAGE_READWRITE (0x04) and PAGE_WRITECOMBINE (0x400)
  - title: "Windows documentation: VirtualAlloc"
    url: https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtualalloc
    note: MEM_COMMIT (0x1000), MEM_RESERVE (0x2000), MEM_PHYSICAL (0x400000) and MEM_LARGE_PAGES (0x20000000)
  - title: XCL
    url: https://github.com/xcl-dev/xcl
    note: an Xbox Series compatibility layer; the arguments of the queue method CopyPageMappingsBatchX
  - title: XCL (kernelx.rs)
    url: https://github.com/xcl-dev/xcl/blob/86e86fcb33f94fa5d0c809d9b50af7b84bf49cce/crates/xcl/src/hle/kernelx.rs
    note: an Xbox Series compatibility layer; the console's PAGE_GRAPHICS_* protection bits and its 64 KiB page flag
  - title: "XCL #3653"
    url: https://github.com/xcl-dev/xcl/pull/3653
    note: a review of this change reports the 16 GiB reservation a title makes when run as a Series S
---

On the Xbox Series consoles the CPU and the GPU share one memory, so a title does not upload its buffers and textures
to the GPU; it places them in memory the GPU can read. :inferred It gets that memory in two ways. It commits heaps with
`VirtualAlloc`, with a page protection that adds console-only GPU-access bits to the Windows ones. It also allocates
physical pages of 64 KiB with `AllocateTitlePhysicalPages` and maps them with `MapTitlePhysicalPages` into address
ranges it has reserved. :sourced[XCL]

| Bits | Meaning | Confidence |
|---|---|---|
| Protection `0x04`, `0x400` | `PAGE_READWRITE`, `PAGE_WRITECOMBINE` | :sourced[Windows documentation] |
| Protection `0x1000` to `0x40000` | the console's GPU-access protections, from `PAGE_GRAPHICS_READONLY` (`0x1000`) to `PAGE_GRAPHICS_NOCACHE` (`0x40000`), among them read-write (`0x2000`) and coherent (`0x20000`) | :sourced[XCL] |
| Protection `0x800` | `PAGE_GRAPHICS_NOACCESS`: no GPU access | :sourced[XCL] |
| Allocation type `0x1000`, `0x2000` | `MEM_COMMIT`, `MEM_RESERVE` | :sourced[Windows documentation] |
| Allocation type `0x20000000`, `0x400000` | `MEM_LARGE_PAGES`, `MEM_PHYSICAL` | :sourced[Windows documentation] |
| Allocation type `0x20400000` | both together, which the console reads as its 64 KiB pages | :sourced[XCL] |

This page records what one title does. The evidence is its memory calls over the first two minutes or so of a few
launches, traced at the calls, and the code of its executable that sets up its memory, read function by function:
every measured statement and every reading of a function is observed, none proven. Only the budget tables, read from
its executable in full, are proven.

## The GPU heaps

The title commits about 4.6 GB of heaps with a GPU-accessible protection. :observed[one launch] Two of them are
write-combined, and they are all the write-combined memory it commits:

| Size | Allocation type | Protection | Confidence |
|---|---|---|---|
| `0x89700000` (2,199 MiB) | `0x20003000` | `0x2404` | :observed[two launches] |
| `0x10000` (64 KiB) | `0x20401000` | `0x42404` | :observed[two launches] |

Together they come to 2,305,884,160 bytes, the whole of the write-combined memory the title commits in a launch.
:observed[two launches] Both protections add GPU read-write (`0x2000`) to a write-combined read-write page; the small
one also carries `0x40000`, `PAGE_GRAPHICS_NOCACHE`. :sourced[XCL] Write-combined memory suits data the CPU writes
in order and never reads back, which fits a large heap of GPU data that the CPU fills. :inferred

The title's CPU does read part of the large heap back while it starts. With the heap's first 1,024 MiB placed in
memory the CPU can only read uncached, the time from launch to the first presented frame grows by about 46.5 s;
with only the part from 1,172 MiB up placed there, it stays at 3.2 to 3.5 s. :observed[a few launches, run on PC]
The reads thus fall in the lower part of the heap, and the upper part is not read back measurably at start.
:inferred

The other GPU heaps are not write-combined: heaps of 596, 33 and 19 MB, for instance, carry protection `0x22004` (GPU coherent
and read-write) or `0x2004`. :observed[one launch]

## The memory budget tables

The title's executable holds two tables of ten 64-bit byte counts, side by side in its read-only data at RVAs
`0x6186250` and `0x61862A0` (80 bytes each). In both, the first count is exactly the sum of the other nine, and every
count is a whole number of MiB. :proven[both tables read in full]

| Entry | At | First table | Second table | Confidence |
|---|---|---|---|---|
| 0 | `+0x00` | 8,572 MiB (`0x217C00000`) | 13,312 MiB (`0x340000000`) | :proven[read from the executable] |
| 1 | `+0x08` | 1,162 MiB | 1,172 MiB | :proven[read from the executable] |
| 2 | `+0x10` | 0 | 0 | :proven[read from the executable] |
| 3 | `+0x18` | 1,277 MiB | 2,199 MiB (`0x89700000`) | :proven[read from the executable] |
| 4 | `+0x20` | 0 | 0 | :proven[read from the executable] |
| 5 | `+0x28` | 194 MiB | 563 MiB | :proven[read from the executable] |
| 6 | `+0x30` | 258 MiB | 596 MiB | :proven[read from the executable] |
| 7 | `+0x38` | 568 MiB | 1,147 MiB | :proven[read from the executable] |
| 8 | `+0x40` | 4,722 MiB | 7,218 MiB | :proven[read from the executable] |
| 9 | `+0x48` | 391 MiB | 417 MiB | :proven[read from the executable] |

The second table is the one the launches on this page use: its entry 3 is the size of the 2,199 MiB write-combined
heap to the byte, and its entry 6 matches the 596 MB heap. Its total, 13,312 MiB, is 13 GiB. The first table, smaller in
every non-zero entry, is the Series S budget. :inferred The title's start-up code picks it when the console reports
itself as a Series S, and the other one otherwise. :observed[the title's memory start-up code]

The title reads the table when it sizes its memory. With the second table changed in memory before the title ran,
entry 3 lowered to 1,536 MiB and entry 8 to 5,120 MiB with the total to match, the title stopped at a breakpoint
instruction in its own code (exception `0x80000003` at RVA `0x2219650`); with only entry 8 lowered, to the first table's
4,722 MiB, and the total to match, it ran 300 s into the world without stopping. :observed[one run each, run on PC]
Entry 3 thus sizes the write-combined heap, and a smaller heap leaves the title short of memory there, while a budget
of 4,722 MiB in entry 8 does not stop it over that span. :inferred

### The nine memory slots

At start the title copies entries 1 to 9 of the chosen table, without the total, into the sizes of nine memory slots,
numbered 0 to 8, so entry *n* sizes slot *n* − 1. It then commits a heap for each of slots 0, 2, 4 and 5, every one
with `MEM_RESERVE | MEM_COMMIT` and the 2 MiB page flag (`0x20003000`), and keeps a table of nine allocators, one per
slot, through which the rest of its code allocates. :observed[the title's memory start-up code]

| Slot (entry) | Second table | What the start-up code does with it | Confidence |
|---|---|---|---|
| 0 (1) | 1,172 MiB | commits a heap with protection `0x22004` (cached, GPU read-write, coherent); it is the title's default heap, behind its `operator new`, and holds GPU buffers the CPU reads back | :observed[the title's code] |
| 1 (2), 3 (4) | 0 | nothing; slot 3's allocator is slot 1's | :observed[the title's code] |
| 2 (3) | 2,199 MiB | commits the write-combined heap, protection `0x2404`; GPU buffers and textures the CPU does not read back | :observed[the title's code] |
| 4 (5) | 563 MiB | commits a heap with protection `0x22004`, with the same allocator as slot 5 | :observed[the title's code] |
| 5 (6) | 596 MiB | commits a heap with protection `0x22004`; the title's fixed-size pools of game objects, from 1,005 call sites in 995 functions | :observed[the title's code] |
| 6 (7) | 1,147 MiB | nothing at start | :observed[the title's code] |
| 7 (8) | 7,218 MiB | nothing at start; a later function allocates it as 64 KiB physical pages, maps them with protection `0x2004` and registers them with the device as a page pool | :observed[the title's code] |
| 8 (9) | 417 MiB | nothing at start | :observed[the title's code] |

The protections and the 2,199 and 596 MiB sizes match the heaps traced at launch above. :observed[two launches] Slot 7
is thus the [physical-page pool](#textures-and-the-physical-page-pool) the textures stream into, and slots 6 and 8 are
budget kept for memory the title gets some other way. :inferred

Which slot a GPU buffer or texture goes to is decided by one allocator function from two bits of the byte at `+0x10` of
the resource object: a value of 0 or 1 in its low two bits places the resource in slot 2, 2 or 3 in slot 0. The two
bits above them are the CPU's access, bit 3 for writing and bit 4 for reading. :observed[the title's allocator and the
functions that free its resources] The title's readback buffers (named `CpuReadBackShaderResourceBuffer`, kept one or
three deep) are made with the value 2 and so lie in slot 0, which the CPU reads cached. :observed[the title's code]
When slot 2 has no room, the allocator does not fall back to slot 0: it calls an out-of-memory handler at RVA
`0x2219620` and returns nothing, and the callers then stop at a breakpoint instruction. :observed[the title's code] The
stop at `0x2219650` with entry 3 lowered, above, is this path. :inferred

On a Series S the title has a further switch, `+disableSharedPools`. Without it, it backs its game-object pools from a
shared pool of 220 MiB of CPU-only memory; with it, it moves 115 MiB from slot 4 and 220 MiB from slot 7 into slot 5
(79, 593 and 4,502 MiB). :observed[the title's memory start-up code] Its executable holds no other memory switches than
this, `+enableSharedPools` (which has no effect on a Series X) and `+randomDebugMemoryFilling`.
:observed[a scan of the executable's strings]

:::open[What do slots 4, 6 and 8 fund?]
Slot 4 is committed with the same flags and allocator as slot 5 but has one direct caller, a function that queries every
slot; the code that reaches it through a slot number held in a variable has not been read. Slots 6 and 8 are not
committed at start, and what draws on their budget has not been established, nor why the first table's total
(8,572 MiB) is above the 8,192 MiB of title memory a Series S launch has.
:::

## Textures and the physical-page pool

The title's textures stream into a pool of 99,776 physical pages of 64 KiB, 6,236 MiB in all, which it maps into the
address space of its textures as their data arrives. :observed[one launch]
It does the mapping on the command queue, with the extended queue method `CopyPageMappingsBatchX` (queue slot 31),
whose arguments are a count of batches, the batches, the pool's base address and its page count. :sourced[XCL]
In runs from launch into a saved game in the world, the title made 431 to 598 such calls. :observed[several runs]
In one of them, of about 150 seconds, it made 502, all from one call site, and every call named the pool at
`0x26_0000_0000` with its 99,776 pages. :observed[one run]
The title maps one physical page at more than one address, without unmapping the earlier one: one page was mapped at
three addresses in its reserved graphics range within 60 ms, and the ray-tracing builder's scratch lay at one of the
earlier addresses. :observed[one run] In a run of 194 seconds, 62,160 64 KiB pages of the title's address space showed a
physical page that was also mapped at another address. :observed[one run] All the mappings of a page thus stay in use
on the console, each showing the same bytes. :inferred

It creates texture objects at addresses in its memory and rarely releases them: 82,812 textures were placed in the
first 92 seconds of a launch, and 76,293 of them were still alive at the end of that time. :observed[one launch]
At that moment the views its shaders read textures through cover 18.5 billion texels, while the full mip chains of
its live textures hold 43.4 billion. :observed[one moment of one launch] The views thus start below levels that are
not loaded, and a texture's unloaded levels need no memory behind them. :inferred
The view descriptions say so directly: over a run of about 300 seconds, of the 182,516 texture shader-resource views the
title created, 74,555 (40.8 %) name a most detailed mip above 0, every one gives an explicit mip count, and none sets a
minimum LOD clamp. :observed[one run] The title thus limits what a shader may read by the view's first mip, not by a
clamp. :inferred

Depth textures of different shapes are placed at one address: a 768 × 768 texture of 6 slices, then a 2048 × 2048
one, at the same place. :observed[one launch] In another run three shapes share one address, all placed with format 53,
`R16_TYPELESS`: 2048 × 2048 with one slice, 1024 × 1024 with three and 768 × 768 with six, with smaller tiers placed
the same way, and the title keeps shader-resource, unordered-access and depth-stencil views of all of them alive at
once. :observed[one run] They are shadow maps sharing memory, the six-slice one for a point light. :inferred A reader
that keeps one image per address cannot hold them: a three-slice image there has no slices 3 to 5 for the six-slice
view to draw into. :inferred

Some of its 3D textures are deeper than 256 slices. The compute programs `CS_Gather_Classified_9` and
`CS_Gather_Classified_11` read two of 60 × 34 × 512 texels with one mip, one `R16_UNORM` and one `R16_SFLOAT`.
:observed[the descriptors those programs read, in runs of one title] The programs march through them in a loop whose
step comes from a value fetched from a 3D texture and which ends after at most 10,000 steps.
:observed[the code of `CS_Gather_Classified_11`] The 60 × 34 grid is one texel per tile of the screen and the 512
slices run along the view depth, which makes them froxel volumes, read to skip empty space. :inferred
With the textures cut to 256 slices, fetches past the last slice return 0, the march takes its shortest step there and
runs to its cap: two other programs of the family, `CS_Gather_Classified_10` and `_1`, took 10 and 28 times as long
as with the full depth, and lowering the cap to 256 steps shortened `CS_Gather_Classified_11` 41-fold.
:observed[runs of one title with the depth cut to 256] Anything that stands in for the console's textures must
therefore keep a 3D texture's full depth. :inferred

## On Series S

A title launched as a Series S, with 8,192 MiB of title memory, reserves a 16 GiB range with
`VirtualAlloc(NULL, 0x400000000, 0x20402000, 0x04)`: `MEM_RESERVE` with the 64 KiB page flags (`0x20400000`) and a
plain `PAGE_READWRITE` protection, with no GPU-access bits and nothing committed. :sourced[XCL #3653]
The title's start-up code makes this reservation on either console, 16 GiB on a Series S and 24 GiB on a Series X, as
a pair: one range for the CPU (`XMemVirtualAlloc` with flags `0x21` and protection `0x04`) and one of the same size for
the GPU (flags `0x3`, protection `0x801`, no access for either). :observed[the title's memory start-up code] The ranges
are address space only; they are the kind of reserved range the title later maps its physical pages into. :inferred

:::open[What do the other bits of the heap protections and allocation types mean?]
The meanings above come from an outside project's reading of the console's flags, not from a console document. Why
the 64 KiB heap is committed with `MEM_PHYSICAL` and no `MEM_RESERVE`, and what the large heap holds, has not been
established.
:::
