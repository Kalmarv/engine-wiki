---
title: Command lists on the console (D3D12.X)
description: "How a console title records into a Direct3D 12.X command list without calling it: inlined writers that put packets at a write pointer kept in the command-list object, the fields of that object they read and write, and the 32 bytes an inlined SetPipelineState stores before it checks for room."
sources:
  - title: "Direct3D 12 documentation: ID3D12GraphicsCommandList"
    url: https://learn.microsoft.com/en-us/windows/win32/api/d3d12/nn-d3d12-id3d12graphicscommandlist
    note: the methods of a graphics command list, in the order of their declaration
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

:::open[What the fields from +0x38 to +0x50 and the 32 pipeline bytes hold]
The scan shows where the inlined writers read and write, not what the values mean. Which part of a pipeline state the
32 bytes at `+0x544` carry, and what the flags at `+0x548` and the byte at `+0x140` select, has not been worked out.
:::

See also [resource barriers on the console](/concepts/console-resource-barriers/) for the barrier calls of the same
extended command list.
