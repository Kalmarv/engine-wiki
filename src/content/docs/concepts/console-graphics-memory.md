---
title: Graphics memory on the console (Xbox Series)
description: "How a console title gets the memory its GPU reads: heaps committed with console page protections, among them one write-combined heap of 2,199 MiB sized from a budget table in its executable, the nine memory slots that table sizes, a pool of 64 KiB physical pages for its textures and the commands that map its pages, a pool its transient render targets share, its 32-bit graphics window, how it creates resources, how many textures it keeps, and its 512-slice 3D textures."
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

## How the page pool maps its pages

The pool's code reads the same pages at three ranges of address space. At start it allocates the pool's physical
pages, maps all of them in order at a range of their own (reserved with `0x20402000`, `MEM_RESERVE` and the 64 KiB page
flags, protection `0x2004`), and registers that range and its page count with the device through device method #74.
It never unmaps them there. That range is the pool base that every `CopyPageMappingsBatchX` call names.
:observed[the title's code] An outside project names method #74 `RegisterPagePoolX`. :sourced[XCL]
The other two ranges are a CPU view and a GPU view of the same size. A page the pool gives out is mapped into one or
both of them at the same offset. Wherever the title creates a placed resource or a buffer's view at an address in the
CPU view, it moves the address into the GPU view by the difference of the two bases. :observed[the title's code] The
two views are the pair of 24 GiB reservations described [below](#on-series-s). :inferred A page given to both views
thus stands at three addresses at once, as the pages traced above do. :inferred

Code that needs pages mapped or unmapped does not call the kernel itself. It appends 32-bit commands to a batch, and
one function (RVA `0xF2C470`) carries out a whole batch under the pool's lock. :observed[the title's code]

| Bits of a command | Field | Confidence |
|---|---|---|
| 29 to 31 | the operation, 0 to 5; higher values are skipped | :observed[the title's code] |
| 8 to 28 | the first page, as an index of 64 KiB pages into the views | :observed[the title's code] |
| 0 to 7 | the page count less one, so 1 to 256 pages | :observed[the title's code] |

| Operation | Pool pages | CPU view | GPU view | Confidence |
|---|---|---|---|---|
| 0 | taken from the free list | mapped | mapped | :observed[the title's code] |
| 1 | taken from the free list | mapped | — | :observed[the title's code] |
| 2 | taken from the free list | — | mapped | :observed[the title's code] |
| 3 | returned to the free list | unmapped | unmapped | :observed[the title's code] |
| 4 | returned to the free list | unmapped | — | :observed[the title's code] |
| 5 | returned to the free list | — | unmapped | :observed[the title's code] |

Every operation that unmaps also gives the pages back, so no operation drops a page's CPU mapping and keeps the page.
:observed[two separate readings of the function] The free list is a singly linked list of 21-bit pool indices packed
three to a 64-bit word, ended by `0x1FFFFF`; the pages' physical frame numbers are packed the same way. Each page of
the views also has a 64-bit state word, whose bit 63 says the page is mapped in the GPU view and bit 62 in the CPU
view. :observed[the title's code]
Once it has released the lock, the function makes the CPU-view changes in one `XMemMapPhysicalPagesScatter` call,
sorted by address with repeats dropped. It makes the GPU-view changes in one `CopyPageMappingsBatchX` call: one batch
per command, with one range per page when it maps and a single empty range of the command's length when it unmaps.
:observed[the title's code]

### What a streamed resource asks for

A streamed resource comes to the pool as a resource map, which lists its chunks, virtual ones first:
:observed[the title's code]

```layout
title: Resource map
size: "0x18 + 24 per chunk"
note: Read by the functions that map and unmap a streamed resource in the page pool.
fields:
  - {at: 0, size: 1, type: u8, name: virtual chunk count, level: observed}
  - {at: 1, size: 1, type: u8, name: physical chunk count, level: observed}
  - {at: 2, size: 2, type: u16, name: tail count, level: inferred, note: "when not 0, unmapping trims the tail of the virtual chunks in 4 KiB units"}
  - {at: 8, size: 8, type: u64, name: virtual base, level: observed, note: "set to the first chunk's address once it is mapped"}
  - {at: 24, size: "24 per chunk", type: "chunk[]", name: chunks, level: observed, note: "per chunk: its address at +0, its size at +8"}
```

The virtual chunks are the part of a resource the CPU works with and the physical chunks the part the GPU reads, as in
the engine's resources on PC. :inferred

- Before it maps anything, the code adds up what the resource will take: chunks under 64 KiB rounded to 4 KiB with their
  total rounded to 64 KiB, the others each rounded to 64 KiB. If that and the bytes already mapped come to more than a
  budget, it raises an out-of-memory flag and maps nothing. The budget is 6,236 MiB on a Series X and 3,977 MiB on a
  Series S. :observed[the title's code] 6,236 MiB is the pool of 99,776 pages traced above, so the budget is the pool's
  size. :inferred
- A chunk of `0xF002` bytes or more gets a run of pages from a buddy allocator, its page count rounded up to a power of
  two. It is mapped with operation 1 if it is virtual and operation 0 if it is physical, so every physical chunk is
  mapped for the CPU as well. :observed[the title's code]
- A chunk of up to `0xF001` bytes (61,441) gets 4 KiB units in a 64 KiB page it shares with other small chunks. A new
  shared page is mapped with operation 0, a chunk placed in a page that is already mapped needs no command, and the page
  is unmapped with operation 3 once its last unit is freed. :observed[the title's code]
- When a large chunk is unmapped, the operation comes from its page's two state bits: 3 if the page is mapped in both
  views, 4 if only in the CPU's, 5 if only in the GPU's. :observed[the title's code]

When the title has DirectStorage decompress data into an address in the GPU view whose page is mapped there, it gives
the request that page's physical frame numbers and the offset into the first page, and sets request option `0x200000`.
Uncompressed reads, and destinations outside the GPU view, name a CPU address instead. :observed[the title's code] The
option tells DirectStorage to write to physical pages, so the data reaches the GPU's pages with no CPU mapping. :inferred

:::open[Does anything map pool pages for the GPU only?]
Operations 2 and 5 exist, and unmapping handles pages mapped only in the GPU view. But the mapping of a resource map
never uses operation 2, and one method takes its operation from its caller, whose callers have not been read.
:::

## Transient render targets

Render targets and buffers that live for only part of a frame share a second pool of physical pages: 11,360 pages of
64 KiB (710 MiB) on a Series X and 4,752 (297 MiB) on a Series S, allocated at start.
:observed[two separate readings of the title's code] The title lays them out in this pool when it builds the set:
:observed[the title's code]

- It takes each resource's size and alignment and rounds every size to the largest alignment, at least 64 KiB. It then
  sweeps the passes from the first to the last to find the most pages alive at once, which must fit in the pool.
- It reserves one range of address space as large as all the resources together (`0x20402000`, protection `0x2404`)
  and gives each resource its own part of it, so no two transient resources share an address.
- Pass by pass, each resource that starts there takes its pages one at a time from a map of the pool with one byte per
  page, searched next-fit from a cursor that moves on. Each page is mapped at the resource's address with a call for
  that one page, and the resource is then created there with `CreatePlacedResourceX1`. Each resource that ends at a
  pass gives its pages back, so that later passes' resources take them at their own addresses.
- For every pair of resources that share a page, each is recorded in a list kept with the other.

Resources that share memory in this pool therefore never share an address, and one resource's pages lie scattered over
the pool rather than in a run. :inferred The lists of resources that share pages serve the barriers between them.
:inferred

## The 32-bit graphics window

At device start the title reserves one placeholder range in the 32-bit graphics address space and splits it into five.
It replaces each part with 64 KiB pages, maps them from one allocation of physical pages, and creates one buffer
resource over regions 2 to 4 that allows unordered access and indirect arguments (resource flags `0x20004`).
:observed[the title's code]

| Region | Size | Protection | What it holds | Confidence |
|---|---|---|---|---|
| 0 | the persistent descriptors | `0x1004`: cached, GPU read-only | the shader-visible CBV, SRV and UAV descriptor heap, whose free descriptors hold its free list in place | :observed[the title's code] |
| 1 | the dynamic descriptors | `0x1404`: write-combined, GPU read-only | the rest of the same heap | :observed[the title's code] |
| 2 | 32 chunks of 256 KiB (8 MiB) by default | `0x8404`: write-combined, with GPU bit `0x8000` | a ring the title writes into directly: uploads of buffers and textures under 256 KiB, and the argument buffers of its indirect draws and dispatches of every kind | :observed[the title's code] |
| 3 | from a setting | `0x2404`: write-combined, GPU read-write | not established | :observed[the title's code] |
| 4 | from a setting | `0x2004`: cached, GPU read-write | not established | :observed[the title's code] |

## How resources are created

One function creates the title's textures and buffers, and it takes one of six paths. :observed[the title's code]

| Path | When | How | Confidence |
|---|---|---|---|
| Wrap | the caller supplies a resource | the resource is kept as it is | :observed[the title's code] |
| Upload and readback | a staging resource the CPU writes or reads | a committed buffer in an upload or readback heap; textures of 256 KiB and more are uploaded through one | :observed[the title's code] |
| Streamed texture | a flag in the texture's description | placed at its address with the 64 KiB swizzle layout `0x10A`, in the shader-resource layout | :observed[the title's code] |
| Shader-only texture | read by shaders only, untracked and not CPU-accessible | memory only, with no resource object; one is created later only if asked for | :observed[the title's code] |
| Displayable | a front buffer | a committed resource in a default heap with `ALLOW_DISPLAY` | :observed[the title's code] |
| Placed | anything else | placed at the caller's address or in a heap of the slots above; depth targets with a flag get their own heap of 2 MiB pages | :observed[the title's code] |

When the title locks a buffer it often skips `Map`. A buffer that has an address and no resource object is written
through a pointer, its lock records no resource, and unlocking it does nothing. Where it does call `Unmap`, none of the
15 callers read gives a written range. :observed[the title's code] Some code keeps writing through the pointer after
unlocking: the video player registers locked frame buffers and fills them later. Cached memory the CPU has written is
flushed line by line with `clwb` by a helper with 21 callers. :observed[the title's code] A stand-in that copies data to
the GPU at `Unmap` therefore misses most of what the title writes. :inferred

## On Series S

A title launched as a Series S, with 8,192 MiB of title memory, reserves a 16 GiB range with
`VirtualAlloc(NULL, 0x400000000, 0x20402000, 0x04)`: `MEM_RESERVE` with the 64 KiB page flags (`0x20400000`) and a
plain `PAGE_READWRITE` protection, with no GPU-access bits and nothing committed. :sourced[XCL #3653]
The title's start-up code makes this reservation on either console, 16 GiB on a Series S and 24 GiB on a Series X, as
a pair: one range for the CPU (`XMemVirtualAlloc` with flags `0x21` and protection `0x04`) and one of the same size for
the GPU (flags `0x3`, protection `0x801`, no access for either). :observed[the title's memory start-up code] The ranges
are address space only; they are the kind of reserved range the title later maps its physical pages into. :inferred

The title asks the console its device type once (`XSystemGetDeviceType`), keeps whether it is 6, and treats that as a
Series S; 60 functions of its code read the answer. :observed[the title's code] Those that size memory give these
figures:

| What | Series X | Series S | Confidence |
|---|---|---|---|
| The CPU and GPU views of the page pool, each | 24 GiB | 16 GiB | :observed[the title's code] |
| The page pool's mapping budget | 6,236 MiB | 3,977 MiB | :observed[the title's code] |
| The transient render-target pool | 710 MiB | 297 MiB | :observed[the title's code] |
| The shared pool for game objects | none | 220 MiB | :observed[the title's code] |

Other pools that the same answer sizes shrink by a third to a half, among them one of 500 MiB that becomes 250 MiB.
:observed[the title's code] The shared pool is itself a pool of 64 KiB physical pages, with no address range mapped at
start. A page is mapped, one page per call, when its reference count goes from 0 to 1, and pages whose count falls
back to 0 are unmapped in batches of up to 512. :observed[the title's code]

:::open[What do the other bits of the heap protections and allocation types mean?]
The meanings above come from an outside project's reading of the console's flags, not from a console document. Why
the 64 KiB heap is committed with `MEM_PHYSICAL` and no `MEM_RESERVE`, and what the large heap holds, has not been
established.
:::
