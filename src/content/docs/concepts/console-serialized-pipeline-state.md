---
title: Console serialized pipeline state (D3D12.X)
description: "What a console title hands the Direct3D 12.X device when it restores its pipeline cache at launch: the 96-byte compute and 352-byte graphics entries of pointer-and-size pairs, what the blobs they point to hold, the baked cache in the shader pack they come from, and its RDNA 2 code, including the registers a mesh program reads at entry and the samplers written into its code."
sources:
  - title: LLVM AMDGPU usage
    url: https://llvm.org/docs/AMDGPUUsage.html
    note: the COMPUTE_PGM_RSRC2 bit layout, with the LDS size in bits 23 to 15
  - title: "HLSL documentation: variable syntax"
    url: https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-variable-syntax
    note: the 32 KB limit on a compute shader's groupshared variables
  - title: "LLPC: NggPrimShader.cpp"
    url: https://github.com/GPUOpen-Drivers/llpc/blob/40cb8d95ad8d6f7f1652e3fd47d39667594cce08/lgc/lowering/NggPrimShader.cpp#L817-L857
    note: the NGG shader signature, eight system SGPRs before the user data
  - title: "Mesa: ac_nir_lower_intrinsics_to_args.c and radv_shader_args.c"
    url: https://gitlab.freedesktop.org/mesa/mesa/-/tree/main/src/amd
    note: the bits of the merged wave info SGPR and the VGPR inputs of a mesh shader on RDNA 2
  - title: "Linux amdgpu: gc_10_3_0_sh_mask.h"
    url: https://github.com/torvalds/linux/blob/master/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h
    note: the fields of SPI_SHADER_PGM_RSRC2_GS and of the graphics stages' user SGPR counts
  - title: "LLVM: GFX10 instruction syntax"
    url: https://llvm.org/docs/AMDGPU/AMDGPUAsmGFX10.html
    note: the operands of ds_swizzle_b32 (a destination and an address operand only) and of ds_bpermute_b32 (address and data)
  - title: Xbox-GDK-Samples
    url: https://github.com/microsoft/Xbox-GDK-Samples
    note: a compiled console pixel shader (imgui_impl_dx12_xs_ps.h) whose annotation lists the pixel stage's registers in order
---

On the Xbox Series consoles a title can build its pipeline state objects offline and ship the result. At launch it
hands each saved entry back to the device through the extended (D3D12.X) device interface's deserialize calls,
`DeserializeGraphicsPipelineStateX` at vtable slot 57 and `DeserializeComputePipelineStateX` at slot 67, asking for an
`ID3D12PipelineState` (the IID with first word `0x765A30F3` in every call). :observed[one title, its first 120 seconds]
The entries hold console-native compiled code and register state, not the Direct3D shader containers of a PC build
(see [Direct3D shader containers](/concepts/d3d-shader-containers/)): no entry and no blob an entry points to starts
with `DXBC`. :observed[one title, 28,139 entries]

This page records the layout of those entries as one title presents them. The evidence is one title and one launch:
every statement is observed, none proven. The byte-level counts come from the 91 compute and 186 graphics entries that
lie in the 4 KiB after the first 50 entries of each kind, unless a statement says it covers every call of the launch.

## When and how many

The title restores its whole cache at once: 2,689 compute and 25,450 graphics entries arrive within six seconds of the
first call, and no further call follows in the next two minutes of loading and play. The calls come from three of the
title's threads. :observed[one launch]
The compute count equals the number of compute programs the title ships as Direct3D shader containers, so the compute
cache covers the title's compute pipelines completely. :observed[one title]
The 2,689 compute entries hold 2,680 distinct code blobs. Over the 25,450 graphics entries there are 10,277 distinct
combinations of the first two code blobs, made of 9,992 distinct first code blobs and 1,341 distinct second ones.
:observed[every call of one launch]

Each call's `state` pointer addresses one entry of a contiguous array: the bytes after an entry are the following
entries, at a stride of 96 bytes for compute and 352 bytes for graphics. :observed[91 compute and 186 graphics entries]

When the device answers `E_NOTIMPL` to every deserialize call, the title goes on and creates the same pipelines
through the ordinary `CreateComputePipelineState` and `CreateGraphicsPipelineState` calls as it needs them.
:observed[one launch]

## The compute entry

```layout
title: Compute pipeline cache entry
size: 96
note: Little-endian. Each pointer-and-size pair addresses a readable blob of exactly that many bytes.
fields:
  - {at: 0, size: 8, type: u64, name: unknown_0, level: unknown, note: "0 in 83 of 91 entries when first read; a pointer-sized value is written into it later (51 of 89 entries read again) and never changes after that"}
  - {at: 8, size: 8, type: ptr, name: header, level: observed, note: "a 28-byte blob, shared between entries (43 distinct blobs for 91 entries)"}
  - {at: 16, size: 8, type: u64, name: header_size, level: observed, value: "28"}
  - {at: 24, size: 8, type: ptr, name: id, level: observed, note: "a 20-byte blob, one per entry"}
  - {at: 32, size: 8, type: u64, name: id_size, level: observed, value: "20"}
  - {at: 40, size: 8, type: ptr, name: code, level: observed, note: "console-native shader code, in a different memory region from the other blobs"}
  - {at: 48, size: 8, type: u64, name: code_size, level: observed, note: "256 to 239,464 over every entry of the launch, median 13,632; a multiple of 64 in the 91 entries read, but not in every entry (239,464 is not)"}
  - {at: 56, size: 8, type: ptr, name: metadata, level: observed, note: "begins with the dword 0x00000403"}
  - {at: 64, size: 8, type: u64, name: metadata_size, level: observed, note: "120 to 1,560; a multiple of 8 in every entry"}
  - {at: 72, size: 8, type: ptr, name: unknown_72, level: unknown, note: "a pointer, one per entry"}
  - {at: 80, size: 8, type: ptr, name: unknown_80, level: unknown, note: "a pointer, one per entry, never equal to the one at 72"}
  - {at: 88, size: 8, type: u64, name: unknown_88, level: unknown, note: "a hash-like value, one per entry"}
```

The 28-byte header blob reads as seven dwords: `0x4005CF00`, `0x6C090102`, `0`, a dword of three values
(`0x00080008`, `0x00100010` or `0x00010040`), `1`, a dword in `0x4029B5C1` to `0x4029B5C5`, and a count-like dword
(`2446`, `2442`, `231820` and others). :observed[43 distinct header blobs] What it configures is not established.
:unknown

The 20-byte id blob is a dword that is different in every entry, the dword `3`, and twelve zero bytes.
:observed[92 distinct id blobs]

Every code blob begins with a dword of the form `0xD580xxxx`, and its words match the scalar and vector encodings of
AMD's GCN and RDNA instruction sets (`0xBE88xxxx`, `0xBFA0xxxx`, `0xF4xxxxxx`). :inferred

### The console code in the shader pack

The title's shader pack, `shaders.rpf`, holds 2,689 compute programs as console code, as many as the compute cache
has entries. 712 of them have 64 KB or more of code, and 675 of those 712 are programs named `CS_RaytracingResolve`.
:observed[every compute program of the pack]

Decoded as RDNA 2, the programs read as follows:

| What | Where | Confidence |
|---|---|---|
| Image instructions mostly take their addresses in the non-sequential (NSA) form, a list of registers that need not follow one another, such as `image_sample_l v23, [v12, v13, v19]` | 41 of 41 `image_sample_l` in one program; 267 of 279 `image_load` in another (`CS_TemporalResolve2_Water`) | :observed[two programs] |
| The ray-traced shadow programs (`RTShadowTrace`) use `image_bvh_intersect_ray`, the ray and bounding-box test of the hardware; 64 programs of the pack walk acceleration structures, 40 with it and 24 with its form for 64-bit node addresses, `image_bvh64_intersect_ray` (see [Ray-tracing acceleration structures on the console](/concepts/console-ray-tracing/#how-the-titles-shaders-walk-the-structures)) | the programs of a sample of large compute programs; the compute programs of the pack for the count | :observed[a sample] |
| Some programs run as 64-lane waves (wave64), among them the `CS_ShadowRenderTiledCascades` programs | a sample of large compute programs | :observed[a sample] |

The NSA address form is not part of GCN, and the ray-intersection instruction arrived with RDNA 2, so the console code
is RDNA 2, the architecture of the Xbox Series GPU. :inferred

A program begins with two `v_nop` instructions in the 12-byte form (the VOP3 encoding followed by a 32-bit literal), at
bytes `0x00` and `0x0C`; the `0xD580xxxx` dword every code blob starts with is the first word of the first one. The
other bits of each and their literals differ from program to program (`v_nop ; lit 0x963C7A48`, then
`v_nop ; lit 0x904F2830`, in one vertex program). :observed[three vertex programs, decoded as RDNA 2] The two do
nothing when run, so the 24 bytes are a per-program marker such as a hash. :inferred

Many vertex programs then call a subroutine before anything else: in 338 programs the title created in one run, every
one listed a vertex program, the instruction at byte `0x18` is `s_swappc_b64 s[4:5], s[4:5]`, which jumps to the
address passed in `s[4:5]` and leaves the return address there.
:observed[the programs the title created in one run, 1,164 of them vertex programs] Other vertex programs have
`s_inst_prefetch` there instead. :observed[two vertex programs] The called code is a separate fetch shader that loads the vertex inputs, the way AMD
hardware runs a vertex shader's input fetch. :inferred

#### Where a container keeps the console code

The console code travels inside the title's Direct3D shader containers. The container's `DXIL` part holds the marker
`XBCH`, and a zlib stream that starts shortly after it inflates to a block of hardware-stage descriptors, the first at
byte `0x100`. Read that way, each of the 2,734 distinct compute shaders recorded from the title's pipeline creation
gives a descriptor for hardware stage 6, the compute stage. :observed[2,734 compute shaders]

```layout
title: Console hardware-stage descriptor (compute)
size: variable
note: Little-endian; in the inflated block after the XBCH marker. Only the fields below have been read.
fields:
  - {at: 0, size: 1, type: u8, name: hw_stage, level: observed, note: "6 for a compute program, 7 for a mesh program"}
  - {at: 1, size: 3, type: "u8[3]", name: unknown_1, level: unknown, note: "03 02 00 in every compute descriptor tallied (the first dword reads 0x00020306)"}
  - {at: 4, size: 4, type: u32, name: unknown_4, level: unknown, value: "0xC0", note: "0xC0 in every descriptor of the 2,734"}
  - {at: 20, size: 4, type: u32, name: unknown_20, level: unknown, value: "1", note: "1 in every compute descriptor tallied"}
  - {at: 40, size: 4, type: u32, name: unknown_40, level: unknown, value: "1", note: "1 in every compute descriptor tallied"}
  - {at: 56, size: 4, type: u32, name: compute_pgm_rsrc2, level: observed, note: "COMPUTE_PGM_RSRC2; bits 23 to 15 are the LDS size in 512-byte units"}
  - {at: 60, size: 12, type: "u32[3]", name: group_size, level: inferred, note: "32 × 1 × 1, 8 × 8 × 1, 8 × 4 × 1 and 4 × 16 × 1 among six descriptors read in full"}
  - {at: 80, size: "code size", type: "u32[]", name: code, level: observed, note: "the program, starting with its two 12-byte v_nop markers"}
```

In the six compute descriptors read in full, the program's code starts at byte `0x50`, with the two `v_nop` markers
above. :observed[six descriptors] The third instruction, at code byte `0x18` (descriptor byte `0x68`), is
`s_inst_prefetch 0x3` (`0xBFA00003`) in every one of the 2,732 compute descriptors whose leading words were tallied.
:observed[2,732 compute descriptors] Word 14 (byte `0x38`) is the program's `COMPUTE_PGM_RSRC2` register value, whose
bits 23 to 15 give the group-shared memory (LDS) a group allocates, in 512-byte units. :sourced[LLVM AMDGPU usage]
The field agrees with the code: the 497 compute shaders whose RDNA 2 code has LDS instructions are exactly those with a
nonzero size. :observed[2,734 compute shaders]

| LDS a group allocates | Compute shaders | Confidence |
|---|---|---|
| None | 2,237 | :observed[2,734 compute shaders] |
| 512 bytes to 16 KiB (512 bytes the most common, in 169) | 463 | :observed[2,734 compute shaders] |
| More than 16 KiB, up to 32 KiB | 34 | :observed[2,734 compute shaders] |

None allocates more than 32 KiB, the most Direct3D 12 allows a compute shader's group-shared variables.
:sourced[HLSL documentation]

The same 2,734 compute shaders split by wave size and thread-group size as follows:

| What | Compute shaders | Confidence |
|---|---|---|
| Run as 32-lane waves (wave32) | 1,573 | :observed[2,734 compute shaders] |
| Run as 64-lane waves (wave64) | 1,161 | :observed[2,734 compute shaders] |
| Thread groups of 32 to 1,024 threads, in 17 combinations of group size and wave size: 32, 64, 128, 256, 512 and 1,024 threads in both wave sizes; 96, 160 and 576 in wave32 only; 192 and 384 in wave64 only | 2,734 | :observed[2,734 compute shaders] |
| Indexing vector registers relative to `M0` (`v_movrels_b32`, `v_movreld_b32`): 3 wave32 shaders and 13 wave64 shaders with groups of 64 or 1,024 threads | at least 16 | :observed[2,734 compute shaders] |

Some 32-thread groups run as wave64, so half of each of their waves has no thread. :inferred

A wave64 program whose group is one wave can pass values through LDS between the two halves of the wave.
`CS_DensityShadowMapMips` runs groups of 8 × 8 × 1 threads as one 64-lane wave; its lanes write the mips they compute
into LDS, and the lanes of the lower half then read what the upper half wrote, lane n the value of lane n + 32.
:observed[its code, read as translated] With the whole group in one wave, nothing but the wave's own order of
instructions needs to separate those writes from the reads. :inferred With the program run as two 32-lane halves and no
barrier between the writes and the reads, `CS_Gather_Classified_9` and `_11`, which march through the
title's froxel volumes (see [Graphics memory on the console](/concepts/console-graphics-memory/)), took 6.3 and 5.5
times as long, 7.26 against 1.15 ms and 4.83 against 0.88 ms a frame. :observed[two runs of one area of the title]
The marches take longer because a wrong density shadow map gives them shorter steps. :inferred

The pack also holds 9,282 mesh shaders as console code, and they all have one shape:

| What | Where | Confidence |
|---|---|---|
| Thread groups of 128 threads, run as 64-lane waves (wave64), two waves a group | every mesh program of the pack | :proven[9,282 mesh programs] |
| At most 128 vertices and 128 primitives a group, as the program's pipeline-state record (PSV0) declares | every mesh program of the pack | :proven[9,282 mesh programs] |
| Group-shared memory (LDS) used by 5 of the 9,282; none of the 575 distinct mesh shaders the title's pipelines used in play | every instruction of every mesh program, decoded as RDNA 2; the pipelines of the title's recorded play | :proven[9,282 mesh programs] for the pack, :observed[the recorded play] for the 575 |
| 5 of the 6,339 distinct mesh shaders of the title's recorded graphics pipelines have LDS instructions, at constant offsets of 544 bytes at most | every instruction of those mesh shaders, decoded as RDNA 2 | :observed[6,339 mesh shaders] |

#### What a mesh program reads when it starts

A mesh program runs on the hardware's NGG geometry stage, and its console code takes its inputs in the registers of
that stage, not of a compute program. The facts below come from the 6,685 mesh shaders (6,325 distinct) of the
title's recorded graphics pipelines, decoded as RDNA 2 with every path through each program followed, so that a
register counts as an input only when some path reads it before writing it. Every one of them has a single program and
a single hardware-stage descriptor, for stage 7; none failed to decode. :observed[6,685 mesh shaders]

**Root arguments sit eight registers higher than in the other stages.** The root layout recorded with the console code
gives each root slot and the two descriptor-heap addresses a user-data dword. A pixel program reads dword *d* in
`s[d]`; a mesh program reads it in `s[d + 8]`. In one pipeline whose mesh and pixel shaders have the same root
dwords 8 to 16, the pixel shader reads its tables from `s8` to `s16` and the mesh shader the same tables from `s16` to
`s24`. :observed[one pipeline] Over all the mesh shaders, every scalar register from `s8` up that is read before it is
written is a dword of the shader's root layout plus eight, between `s16` and `s24`, and none is left unexplained.
:observed[6,685 mesh shaders] AMD's compiler lays out an NGG shader with eight system registers ahead of its user data,
which is where the eight come from. :sourced[LLPC: NggPrimShader.cpp]

| Root argument (mesh shaders) | User-data dwords | Confidence |
|---|---|---|
| Root slots | 8 to 13; no slot ends past dword 15 | :observed[6,685 mesh shaders] |
| Descriptor heap of views | 12 to 15 | :observed[6,685 mesh shaders] |
| Descriptor heap of samplers | 13 to 16; dword 16 in 5,766 shaders | :observed[6,685 mesh shaders] |

**Nothing of a graphics program spills to memory.** No mesh shader and no other graphics shader (16,372 in all, with the
8,523 pixel and 1,164 vertex shaders) loads root arguments from a spill table: dword 16 of a mesh shader is read straight
from `s24` (in 1,134 shaders), and vertex and pixel shaders read up to dword 19 directly. :observed[16,372 graphics shaders]
The graphics stages of RDNA 2 have 32 user registers. :sourced[Linux amdgpu: gc_10_3_0_sh_mask.h] Only compute programs
spill: in 52 of the 2,734, the dwords from 16 on are loaded from a table whose address is in `s[0:1]`, dword *d* at byte
offset `(d − 16) × 4`. :observed[2,734 compute shaders]

**Of the eight system registers, only `s3` is read**, by every mesh shader on every path, and only through
`s_bfe_u32 sN, s3, 0x40018`, which extracts bits 27 to 24. :observed[6,685 mesh shaders] On RDNA 2 `s3` of an NGG stage
holds the merged wave information, and bits 27 to 24 are the wave's index within its thread group (bits 31 to 28 the
number of waves). :sourced[Mesa: ac_nir_lower_intrinsics_to_args.c and radv_shader_args.c] A group's two 64-lane waves
thus tell themselves apart by this field; one mesh shader that was read in full computes its thread index as the wave
index times 64 plus the lane. :observed[one mesh shader]

**Of the vector registers, only `v5` is an input**, again in every mesh shader: it is read with
`v_readfirstlane_b32 sN, v5`, and the only use of the result is a shift right by 7. No mesh shader uses the low seven bits
of `v5`, shifts it by any other amount, or reads a second or third group coordinate. :observed[6,685 mesh shaders] On
RDNA 2 `v5` of a mesh shader carries the thread's vertex index. :sourced[Mesa: ac_nir_lower_intrinsics_to_args.c and radv_shader_args.c]
With groups of 128 threads that index is the group index shifted left by 7 plus the thread's index in the group, so the
shift by 7 recovers the group index, the meshlet a group draws. :inferred Running the title's mesh programs on
another GPU bears this out: with `v5` at 0 in every lane, each mesh draw repeats its first meshlet in all its groups and
the world's geometry is missing; with the group index shifted left by 7 in `v5`, the world's geometry is drawn.
:observed[runs of the title's mesh programs translated for another GPU]

**The compute register word is empty.** Word 14 of a mesh shader's descriptor (byte `0x38`), which holds
`COMPUTE_PGM_RSRC2` in a compute descriptor, is `0` or `0xDEADBEEF` in all 6,325 distinct mesh shaders.
:observed[6,325 mesh shaders] The NGG stage's own register, `SPI_SHADER_PGM_RSRC2_GS`, has no thread-group-id enable bits,
so a mesh program gets its group index through `v5` rather than through system registers that a compute program enables
in `COMPUTE_PGM_RSRC2`. :sourced[Linux amdgpu: gc_10_3_0_sh_mask.h]

:::open[Where would a mesh shader find a spill table?]
No graphics shader of the title has a root argument past what its user registers hold, so where the console code would
expect a spill-table address in the NGG stage is not shown by any shader.
:::

#### Geometry-shader programs

Not every graphics program of the title runs on the NGG stage. Among the 26,147 programs of its shader containers
(those of the shader pack and those it registered in recorded play, decoded as RDNA 2), 195 are export-stage (ES)
programs, and 195 are geometry-stage (GS) programs paired with a vertex-stage (VS) program; the GS code sends geometry
messages with `s_sendmsg`. :observed[26,147 programs] The code of each ES program holds an indirect jump to an address
outside its own code. :observed[195 ES programs] On AMD hardware without NGG, a geometry shader runs as a GS program
fed by an ES program that does the vertex work, with a VS copy program that passes the GS output on to the rasterizer.
:sourced[LLVM AMDGPU usage] These are thus the title's geometry shaders, built for that older path rather than for the
NGG stage. :inferred The jump out of the ES code is then a call into a separate fetch shader, as in the vertex programs
above. :inferred

The 390 programs come from 195 shader containers, all named `VS_VoxelizeGeneric_` with a suffix, each holding one ES
and one GS program. :observed[the containers of those 26,147 programs] The name suggests a pass that voxelizes geometry.
:inferred No graphics record of the [cache in the shader pack](#the-cache-in-the-shader-pack) resolves to one of these
containers, so none of the pipelines the title restores at launch uses a geometry shader. :observed[every graphics
record of the cache]

#### Cross-lane swizzles

Many of the title's programs move values between the lanes of a wave with `ds_swizzle_b32`: 92,172 of these
instructions in 5,930 of the 26,147 programs (5,779 pixel, 109 compute and 42 mesh programs). :observed[26,147 programs]
In RDNA 2's data-share encoding the instruction has no data operand: the value it moves is read from the register in
the ADDR field (byte 4), and DATA0 (byte 5) is not used. :sourced[LLVM: GFX10 instruction syntax] The bytes
`1e 00 d4 d8 0f 00 00 10`, for example, are `ds_swizzle_b32 v16, v15 offset:30`, with `v15` in ADDR and `0` in DATA0.
:observed[one compute program] Translated for another GPU with the source taken from ADDR, that program's swizzle scan
gives the right value in all 2,048 outputs checked; with the source taken from DATA0 it does not. :observed[one program, one input] In 89,377 of the 92,172, in 5,214 programs, ADDR and DATA0 name different registers,
so a reader that took the source from DATA0 would move the wrong value in nearly every one. :observed[26,147 programs]
`ds_bpermute_b32` differs: it takes the lane addresses from ADDR and the value from DATA0.
:sourced[LLVM: GFX10 instruction syntax]

#### A pixel program's depth registers

The inflated block of a pixel shader begins with the magic `FSSM` and carries the pixel stage's register values as six
dwords from byte `0x23C`: `SPI_SHADER_PGM_RSRC2_PS`, `SPI_SHADER_Z_FORMAT` (`0x240`), `SPI_PS_IN_CONTROL` (`0x244`),
`SPI_PS_INPUT_ADDR` (`0x248`), `DB_SHADER_CONTROL` (`0x24C`) and `CB_SHADER_MASK` (`0x250`).
:sourced[Xbox-GDK-Samples] gives this order in a register annotation of a compiled pixel shader; over the title's pixel
shaders it agrees with the code: 8,489 of 8,523 have the block, and `SPI_SHADER_Z_FORMAT` is nonzero in exactly the 901
of them whose code exports depth. :observed[8,523 pixel shaders] The other 34 have no `FSSM` block. :observed[8,523
pixel shaders]

`DB_SHADER_CONTROL` gives each program the order of its depth test against the shader (`Z_ORDER`, bits 4 and 5),
whether it exports depth (bit 0) and in which direction a conservative depth output may move (bits 13 and 14).
:sourced[Linux amdgpu: gc_10_3_0_sh_mask.h] Over the 8,489 blocks they combine as follows:

| Depth-test order | Conservative depth | Exports depth | Pixel shaders | Confidence |
|---|---|---|---|---|
| Early Z, then late Z | none | no | 6,911 | :observed[8,489 pixel shaders] |
| Early Z, then late Z | none | yes | 888 | :observed[8,489 pixel shaders] |
| Early Z, then Re-Z | none | no | 389 | :observed[8,489 pixel shaders] |
| Late Z | none | no | 288 | :observed[8,489 pixel shaders] |
| Re-Z | less (`SV_DepthLessEqual`) | yes | 10 | :observed[8,489 pixel shaders] |
| Early Z, then late Z | greater (`SV_DepthGreaterEqual`) | yes | 2 | :observed[8,489 pixel shaders] |
| Late Z | greater | yes | 1 | :observed[8,489 pixel shaders] |

Re-Z is thus chosen for exactly the programs that write a depth that may only move nearer, and for no other.
:observed[8,489 pixel shaders] The 10 have `DB_SHADER_CONTROL` `0x2061` (depth export, Re-Z, may discard, conservative
less). :observed[the 10 programs] The title tells the command list when such a program is bound (see
[method #75](/concepts/console-command-lists/#method-75)).

`SPI_PS_INPUT_ADDR` says which inputs the hardware loads into a pixel program's vector registers when it starts, in a
fixed order: bit 1 the perspective-correct interpolation weights at the pixel centre, bits 8 to 11 the position's x, y,
z and w, among others; a program's input registers are numbered by the bits that are set.
:sourced[Linux amdgpu: gc_10_3_0_sh_mask.h] The value differs from program to program. `0x302` (centre weights, x and
y) is the most common, but 56.5 % of the title's pixel shaders carry another value. :observed[the pixel shaders of the
title's shader pack] The character G-buffer programs of one pass, 15 of 15, use `0xB02` (adding w) or `0xF02` (adding
z and w), and a hair program reads the pixel's depth from the z input. :observed[one frame] A translation that assumes
`0x302` for every program shifts the inputs of the others: in one run it left most of the characters' hair undrawn,
and reading the value from the `FSSM` block at `0x248` restored it. :observed[one run]

The title draws window glass in two passes. `PS_AlphaPrepass` writes the glass's depth (`SV_Position.z`) into an
`R32_FLOAT` colour target, and `PS_AlphaTransmission` then shades the pane with an `EQUAL` depth test.
:observed[one frame] The prepass's code packs that output with `v_cvt_pkrtz_f16_f32` into a compressed (16-bit) export.
:observed[one program] Kept at 16 bits, the value lets 59 of the pane's pixels pass the transmission pass's test; with
the export's 32-bit sources written instead, all of them pass. :observed[one frame]

:::open[What does a compressed export to a 32-bit target store on the console?]
Rounding to 16 bits drops nearly the whole pane, which suggests the full value reaches the target on the console, but
how the hardware writes a `v_cvt_pkrtz_f16_f32` export into an `R32_FLOAT` target is not established.
:::

#### Samplers written into the code

An RDNA 2 sample or gather instruction takes its sampler as a four-dword descriptor (S#) in four consecutive scalar
registers. Word 0 holds the address mode of each axis (bits 2 to 0, 5 to 3 and 8 to 6: 0 wrap, 1 mirror, 2 clamp to
the last texel, 6 clamp to the border), the anisotropy (bits 11 to 9) and the depth-compare function (bits 14 to 12, 3
less-or-equal); word 2 the LOD bias, the filters and the mip filter (bits 27 and 26); word 3 a border-colour pointer
(bits 11 to 0) and the border-colour type (bits 31 and 30, 2 opaque white). :sourced[Linux amdgpu: gc_10_3_0_sh_mask.h]

In the title's code about half the sampled sites do not load the descriptor at all: the four words are written as
constants just before the instruction, with `s_mov_b32`, `s_movk_i32` or `s_brev_b32` of an immediate (the
immediate's bits reversed, so `s_brev_b32 s15, 1` gives `0x80000000`). :observed[19,106 programs] These are the
root signature's static samplers, which the console compiler bakes into the code rather than placing in a heap.
:inferred Every constant word 3 has its low 12 bits at 0; only the border-colour type is ever set.
:observed[19,106 programs]

| Over the 313,140 sample and gather sites of 19,106 programs | Sites | Confidence |
|---|---|---|
| Sampler written as four constants | 151,749 (48 %), in 7,190 programs: 85,773 in pixel, 57,607 in compute, 7,261 in mesh and 1,108 in vertex programs | :observed[19,106 programs] |
| Distinct constant samplers | 25 | :observed[19,106 programs] |
| Constant, with wrap or mirror on an axis | 28,242 | :observed[19,106 programs] |
| Constant, with point filtering | 22,310 | :observed[19,106 programs] |
| Constant, with a less-or-equal depth compare | 12,783, in 3,089 programs | :observed[19,106 programs] |
| Constant, clamping to the border on an axis | 12,123; 2,881 of them with an opaque white border | :observed[19,106 programs] |
| Constant, anisotropic | 701 | :observed[19,106 programs] |
| Constant, with a LOD bias | 54 | :observed[19,106 programs] |
| Neither four constants nor one load | 268 (245 in mesh, 23 in vertex programs) | :observed[19,106 programs] |

The 268 come from a scan that follows the code in a line rather than along its branches, so some of them may be a
register reused across paths. :inferred The shadow-mask program
`shadowmask:CS_GenerateShadowMasks_Checkerboard_NoHair` takes all 34 of its depth comparisons (of 95 sample sites)
through constant compare samplers. :observed[one program]

The samplers that are not written into the code sit in descriptor heaps, and the title creates them through the
extended device's `CreateSamplerX` (device method #61), which takes a 108-byte `D3D12XBOX_SAMPLER_DESC` rather than
the 52-byte `D3D12_SAMPLER_DESC` of PC. :observed[the calls of one run] One run makes 54 such calls; among them are
anisotropic samplers with wrap addressing, which serve the wall materials of the two areas that were looked at: read
as clamped point samplers with no mips, they streak those walls. :observed[the 54 calls of one run; two areas]

**Gathers at a level.** `image_gather4_l` and `image_gather4_l_o`, which gather four texels at an explicit mip level,
appear at 232 sites in 16 programs. :observed[19,106 programs] One of them, read in full, is the meshlet culler
`meshlet_culling:CS_BatchCullMeshlets_Prev`: its occlusion test picks the mip of the hierarchical depth buffer
(1024 × 512 `R32_FLOAT`, 10 mips) at which the meshlet's screen rectangle covers at most 4 × 4 texels, gathers those
16 depths at that level and takes their minimum. :observed[one program] With the title's reversed depth the minimum is
the farthest of the 16, the conservative value for an occlusion test. :inferred The other meshlet culler,
`meshlet_culling:CS_BatchCullMeshlets`, tests with the same gathers. :observed[both programs] A translation that
gathers at mip 0 whatever the level culls meshlets that are in view: in one run it left the walls of a large building
undrawn in play, and they came back when the gathers read the level asked for. :observed[one run]

:::open[What do the 268 unexplained sampler sites read?]
A scan along every path of those mesh and vertex programs would tell whether they are register reuse or a third way of
giving a sampler.
:::

## The graphics entry

```layout
title: Graphics pipeline cache entry
size: 352
note: Little-endian. The same pointer-and-size pairs as the compute entry, one pair per blob; a stage that is absent is a zero pair.
fields:
  - {at: 0, size: 8, type: u64, name: unknown_0, level: unknown, note: "a pointer-sized value, one of six over 186 entries; rewritten later in 31 of the 103 entries read again"}
  - {at: 8, size: 8, type: ptr, name: state, level: observed, note: "a blob of 380, 388, 396, 464, 472 or 480 bytes (388 in 116 of 186 entries) that begins with 0x4005D808 or 0x4005D800, then the dword 4; shared between entries (135 distinct blobs for 186 entries)"}
  - {at: 16, size: 8, type: u64, name: state_size, level: observed}
  - {at: 24, size: 8, type: ptr, name: pipeline_desc, level: observed, note: "a blob of 80, 120, 152, 156 or 188 bytes, one per entry: the render-target and depth formats, the topology type, the sample mask and count, and from byte 0x50 the vertex input layout (POSITION, COLOR, TEXCOORD); the 80-byte form has no input layout. See the pipeline description blob below"}
  - {at: 32, size: 8, type: u64, name: pipeline_desc_size, level: observed}
  - {at: 40, size: 8, type: ptr, name: stage1_code, level: observed, note: "zero in 16 of 186 entries; a code blob is shared between pipelines (122 distinct for 170 entries)"}
  - {at: 48, size: 8, type: u64, name: stage1_code_size, level: observed, note: "up to 35,072"}
  - {at: 56, size: 8, type: ptr, name: stage1_metadata, level: observed, note: "begins with the dword 0x00000002"}
  - {at: 64, size: 8, type: u64, name: stage1_metadata_size, level: observed, note: "up to 3,536; a multiple of 8"}
  - {at: 72, size: 8, type: ptr, name: stage2_code, level: observed, note: "present in 156 of 186 entries"}
  - {at: 80, size: 8, type: u64, name: stage2_code_size, level: observed}
  - {at: 88, size: 8, type: ptr, name: stage2_metadata, level: observed}
  - {at: 96, size: 8, type: u64, name: stage2_metadata_size, level: observed}
  - {at: 104, size: 8, type: ptr, name: stage3_code, level: observed, note: "present in 30 of 186 entries"}
  - {at: 112, size: 8, type: u64, name: stage3_code_size, level: observed}
  - {at: 120, size: 8, type: ptr, name: stage3_metadata, level: observed}
  - {at: 128, size: 8, type: u64, name: stage3_metadata_size, level: observed}
  - {at: 136, size: 96, type: "u64[12]", name: unused_pairs, level: unknown, note: "zero in every entry read"}
  - {at: 232, size: 8, type: ptr, name: stage7_code, level: observed, note: "zero in all but one entry, where it addresses a 52-byte blob in the code region"}
  - {at: 240, size: 8, type: u64, name: stage7_code_size, level: observed}
  - {at: 248, size: 16, type: "u64[2]", name: stage7_metadata_pair, level: unknown, note: "zero in every entry read"}
  - {at: 264, size: 8, type: u64, name: unknown_264, level: unknown, note: "0 in 155 of 186 entries; packed 16-bit values in the rest"}
  - {at: 272, size: 8, type: ptr, name: unknown_272, level: unknown, note: "a pointer, one per entry"}
  - {at: 280, size: 4, type: u32, name: entry_size, level: observed, value: "352"}
  - {at: 284, size: 4, type: u32, name: unknown_284, level: unknown, note: "0x04010000 in 159 of 186 entries; 0x04010700, 0x040200FF and others in the rest"}
  - {at: 288, size: 8, type: ptr, name: unknown_288, level: unknown, note: "a pointer, one per entry"}
  - {at: 296, size: 8, type: ptr, name: unknown_296, level: unknown, note: "a pointer, one per entry, never equal to the one at 288"}
  - {at: 304, size: 48, type: "u64[6]", name: unknown_304, level: unknown, note: "hash-like words; the ones at 312 and 320 are one per entry, the others take 90, 22, 6 and 16 distinct values over 186 entries"}
```

The code and metadata pairs are filled from the first; which stage a pair belongs to is not written beside it.
:observed[186 entries] Over every call of the launch, the first pair is present in 24,090 of the 25,450 entries, the
second in 13,388 and the third in 12,062. :observed[every call of one launch] The pair slots run from byte 40 to byte 264, room for seven code-and-metadata pairs, which
matches one slot per graphics shader stage including mesh and amplification shaders; the one entry with a seventh
pair supports that reading. :inferred

The graphics code blobs begin with the same `0xD580xxxx` dword as the compute ones. :observed[every code blob of 50 calls]

The baked cache in the shader pack (below) shows which stage each pair holds: the first is the pixel shader, the second
the vertex shader and the third the mesh shader. :observed[every graphics record of the cache] The counts of the
launch agree: the cache has 21 more records with a pixel shader and 21 more with a vertex shader than the launch
restored, and as many with a mesh shader. :observed[one launch]

## The cache in the shader pack

The entries come from a pipeline cache baked into the title's shader pack, `shaders.rpf` (392.6 MB). The pack holds
two shader dictionaries (magic `SGD5`) from byte `0x9000` to `0x10579000`, of 258.5 MB and 3.0 MB, with the title's
26,503 shaders as raw-deflate Direct3D shader containers and its effect, technique and pass tables. The cache follows,
from `0x10579000` to `0x1889F94B`. :observed[the whole pack] No other archive of the install that was scanned holds
either. :observed[three archives scanned as raw bytes]

The cache is 4,205 zlib streams laid end to end, each separated from the next by up to 16 zero bytes. Every stream
inflates to 65,536 bytes except the last (27,436), for 275,540,780 bytes in all. :proven[the whole cache] Those bytes
are a 128-byte header, a table of graphics records, the smaller tables of compute records and blob entries, and two
blob areas, and the sizes the header gives add up to the inflated length exactly. :proven[the whole cache]

```layout
title: Shader pack pipeline cache header
size: 128
note: Little-endian; at the start of the inflated cache.
fields:
  - {at: 0, size: 4, type: "char[4]", name: magic, value: "PS\\0\\x09", level: observed}
  - {at: 4, size: 32, type: "char[]", name: build_string, level: unknown, note: "\"0x65F41EDD\", NUL-padded"}
  - {at: 36, size: 36, type: "char[]", name: version_string, level: unknown, note: "\"930.048.020\", NUL-padded"}
  - {at: 72, size: 8, type: u64, name: unknown_72, level: unknown, note: "a hash-like value"}
  - {at: 80, size: 4, type: u32, name: graphics_count, level: observed, value: "25471"}
  - {at: 84, size: 4, type: u32, name: compute_count, level: observed, value: "2693"}
  - {at: 88, size: 4, type: u32, name: blob_count, level: observed, value: "54576", note: "state, pipeline description and metadata blobs"}
  - {at: 92, size: 4, type: u32, name: code_count, level: observed, value: "21522"}
  - {at: 96, size: 4, type: u32, name: blob_area_size, level: observed, value: "31120020"}
  - {at: 100, size: 4, type: u32, name: code_area_size, level: observed, value: "240894464"}
  - {at: 104, size: 24, type: "u32[6]", name: reserved, level: unknown, note: "zero"}
```

The two strings read like a build identifier and a driver or compiler version. :inferred

The graphics records start at byte `0x80`, 112 bytes each. A record names its blobs by index, not by pointer: the state,
pipeline description and metadata blobs share one index space and the code blobs have another.
:observed[every graphics record of the cache]

```layout
title: Shader pack graphics record
size: 112
note: Little-endian. A launch expands each record into a 352-byte graphics entry.
fields:
  - {at: 0, size: 8, type: u64, name: hash, level: unknown, note: "a hash-like value, nonzero in every record"}
  - {at: 8, size: 4, type: u32, name: state_index, level: observed, note: "the register-state blob (the entry's state)"}
  - {at: 12, size: 4, type: u32, name: pipeline_desc_index, level: observed, note: "the pipeline description blob (the entry's pipeline_desc)"}
  - {at: 16, size: 40, type: "u64[5]", name: hashes, level: unknown, note: "nonzero in every record"}
  - {at: 56, size: 56, type: "u32[7][2]", name: stages, level: observed, note: "seven pairs of code index and metadata index; 0xFFFFFFFF in both for an absent stage. Present in 24,111, 13,409, 12,062, 0, 0, 0 and 2 records"}
```

The 25,471 graphics records are 13,409 vertex-shader and 12,062 mesh-shader pipelines; 24,111 have a pixel shader and
1,360 have none (depth only). :observed[every graphics record of the cache] The 673,416 bytes between the graphics
table and the blob areas are exactly 24 bytes per compute record and 8 bytes per blob and per code blob.
:proven[the whole cache] That they are a compute table and two blob-entry tables, in that order, is read from the sizes
alone. :inferred The larger area, 240,894,464 bytes, holds the code. :inferred

The cache has four more compute records (2,693) than the launch restored (2,689), and 21 more graphics records (25,471)
than its 25,450. :observed[one launch] The missing ones match in number the records whose stage digests are not in the
dictionaries (see below), which fits a title that restores only the records whose shaders it finds there. :inferred

### The pipeline description blob

The blob an entry points to at byte 24 states the pipeline's output formats and input layout as Direct3D 12 values.
It is 80 bytes when there is no input layout, and 120 to 340 bytes with one. :observed[every graphics record of the cache]

```layout
title: Pipeline description blob
size: variable
note: Little-endian. Formats are DXGI_FORMAT values.
fields:
  - {at: 0, size: 4, type: u32, name: hash, level: unknown, note: "a hash-like value, one per blob"}
  - {at: 4, size: 4, type: u32, name: unknown_4, level: unknown, note: "0x1000 in the records read"}
  - {at: 8, size: 4, type: u32, name: unknown_8, level: unknown, note: "0 in the records read"}
  - {at: 12, size: 4, type: u32, name: has_input_layout, level: inferred, note: "1 when an input layout follows, 0 otherwise"}
  - {at: 16, size: 8, type: "u8[8]", name: rtv_formats, level: observed, note: "one format per render target, 0 for none"}
  - {at: 24, size: 4, type: u32, name: unknown_24, level: unknown, note: "0 in the records read"}
  - {at: 28, size: 4, type: u32, name: sample_mask, level: observed, note: "0xFFFFFFFF"}
  - {at: 32, size: 4, type: u32, name: unknown_32, level: unknown, note: "0 in the records read"}
  - {at: 36, size: 1, type: u8, name: dsv_format, level: observed, note: "0 for none, 20 (D32_FLOAT_S8X24_UINT), 55 (D16_UNORM) and others"}
  - {at: 37, size: 1, type: u8, name: render_target_count, level: observed}
  - {at: 38, size: 1, type: u8, name: topology_type, level: observed, note: "3 (triangles) for most; 19 in some"}
  - {at: 39, size: 1, type: u8, name: unknown_39, level: unknown, note: "0"}
  - {at: 40, size: 4, type: u32, name: sample_count, level: observed, note: "1"}
  - {at: 44, size: 36, type: "u32[9]", name: unknown_44, level: unknown, note: "mostly zero; the dword at 56 varies between blobs and the one at 60 is 12"}
  - {at: 80, size: "rest", type: "bytes", name: input_layout, level: observed, note: "the input elements, each with its semantic name as a string (POSITION, COLOR, TEXCOORD)"}
```

The blob of every graphics record parses this way to its end, and the formats, topology, sample settings and input
layout agree with the pipelines the title creates itself in 1,679 of the 1,695 recorded in one session of play.
:observed[every graphics record; the pipelines of one session of play] The byte positions were read off five records
matched to those pipelines. :observed[five records]

### The state blob

The state blob is the pipeline's fixed-function state as RDNA 2 register values. The low 16 bits of the dword at byte 40,
less `0xBC`, give where the register block starts: byte `0x60` in a vertex-shader pipeline, `0xB4` in a mesh-shader one.
From there the blend controls (`CB_BLENDn_CONTROL`), the target and shader write masks (`CB_TARGET_MASK` at `+0x6C`,
`CB_SHADER_MASK` at `+0x18`), the stencil control and masks (`DB_STENCIL_CONTROL` at `+0x5C`, `DB_STENCILREFMASK` and
its back-face twin at `+0x60` and `+0x64`) and the rasterizer mode (`PA_SU_SC_MODE_CNTL`) decode back to Direct3D 12
blend, rasterizer, depth-bias and depth-stencil state. :observed[every graphics record, checked against one session of play]
Decoded so, the cache's blend, rasterizer and depth-stencil state equals that of the title's own pipeline for 1,165 of
the 1,695 recorded in play (91% of the vertex-shader pipelines, 56% of the mesh-shader ones); every remaining
difference is a state the cache has no record for (below), not a decoding error. :observed[one session of play]
The title blends with its pixel programs' second output (dual-source blending, the `SRC1_COLOR` and `SRC1_ALPHA`
factors) in 43,008 draws of a 240-second run. :observed[one run]

### Shaders outside the dictionaries

The executable itself holds 10 uncompressed shader containers in its data: the engine's built-in clear shaders,
`VS_Clear` and nine `PS_Clear` variants. 15 of the cache's graphics records use them. :observed[the executable; every
graphics record of the cache] The stage digests of the six other records are found neither in the dictionaries nor in the executable.
:observed[every graphics record of the cache]

### Pipelines the cache does not hold

The title also creates pipelines the cache has no record for, through the ordinary creation calls:
:observed[one session of play]

| Pipelines | What the cache lacks | Confidence |
|---|---|---|
| Cascaded shadow maps | The cache holds the cascade pipelines only with the bias of a 1024-texel map, and few of them (746, 80, 19 and 6 for cascades 0 to 3); the title creates the others when it draws | :observed[every graphics record; one session of play] |
| Deferred G-buffer passes | A depth-stencil state with stencil write mask `0x4F`, which no record has | :observed[every graphics record; one session of play] |
| Two-sided and mirrored materials, vehicles | Other cull modes than the record's | :observed[one session of play] |
| Interface, post-processing and blit passes | Other render-target or depth formats | :observed[one session of play] |

The cascade depth bias depends on the shadow-map resolution. The executable holds a slope-scaled bias and a bias clamp
per cascade, and scales both by 1024 divided by the shadow-map resolution, so a 2048-texel map gets half of them:
:observed[the executable's code and tables; the pipelines of play at two resolutions]

| Cascade | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Slope-scaled bias | 1.8125 | 2.084375 | 2.265625 | 2.265625 |
| Bias clamp | 0.003 | 0.00225 | 0.003 | 0.00375 |

The pipelines of play carry exactly these values at a scale of 1 and of 0.5. :observed[one session of play] The cascade
pipelines draw with depth clipping off, the `LESS` comparison and a `D16_UNORM` depth target; the cache's records for
the same shaders are at a scale of 1 or are the local-light shadow form (depth clipping on, `LESS_EQUAL`, no bias).
:observed[one session of play] The cache was thus baked at one shadow-map resolution, 1024 texels. :inferred

The G-buffer depth-stencil state is built in the executable rather than read from data: depth test and write on with
`GREATER_EQUAL`, stencil on with read mask `0xFF`, write mask `0x4F`, and `REPLACE` on pass with `ALWAYS`.
:observed[the executable's code; one session of play] The title clears the depth of its prepass and G-buffer to 0
before drawing into it. :observed[captured frames of one run] With the `GREATER_EQUAL` test, 0 is the far plane:
the G-buffer passes use reversed depth. :inferred

The deferred lighting is drawn once per material, not once per light volume. In a frame of play it is about 192
indirect draws with a plain draw signature (16-byte arguments), all of one vertex program, each with root constants
`[material, variant, 0, 0]` in slot 2, the variant 1 or 2. :observed[the draws of one frame] Their argument records lie
16 bytes apart in groups of 30, one group every `0x1E0` bytes. :observed[the draws of one frame] Each draws a vertex
count of 720 (`0x2D0`), which the GPU work writes into every record once in a run, the only change to the records seen.
:observed[the writes to the records over one run] The vertex program walks screen tiles: it turns the vertex index into a tile and puts a quad over it at depth
`material / 65535` when bit `material mod 30` of that tile's texel in a tile-mask texture is set. :observed[the vertex
program's code] The draws test depth with `EQUAL` and write none, against a 2560 × 1440 depth-stencil target of the
console's format 118, whose depth plane is 16-bit unsigned normalized. :observed[the draws of one frame] That plane thus
holds a material number per pixel, so each draw shades only its material's pixels, and only in the tiles whose mask
marks the material. :inferred

:::open[Where do the lighting draws' instance counts come from?]
The vertex counts are written into the argument records once, but no write to their instance counts has been seen
over a whole run, where they stay 0; which pass fills them, and whether it is a GPU write or the command processor's, is not
established.
:::

## How an entry finds its shader

No 8-byte word of an entry and no FNV-1a 64 hash of a blob an entry points to equals the FNV-1a 64 hash of any of the
title's Direct3D shader containers. :observed[one title, every entry of one launch] Nor does the container digest
(bytes 4 to 20 of a container) of any of the 6,132 containers the title builds pipelines from appear in the first 50
entries of either kind or in the blobs of up to 1 KiB they point to. :observed[50 compute and 50 graphics entries]

Each stage's metadata blob carries the shader's `HASH` part digest instead: a record tagged `0x43` in the blob holds
the 16 bytes that follow the flags word in the `HASH` part of the shader's container (see
[Direct3D shader containers](/concepts/d3d-shader-containers/)). The tag sits on a 4-byte boundary and the record ends
in zero padding; a search for the byte `0x43` that ignores the alignment misfires when a digest ends in that byte.
:observed[every record of the cache] Looked up in the dictionaries, the digests resolve 25,450 of the 25,471 graphics
records and 2,689 of the 2,693 compute records to their shaders. :observed[every record of the cache] The 26,503
shaders of the dictionaries have 25,321 distinct `HASH` digests. :observed[the whole pack]

:::open[What do the compute header and the rest of the metadata blobs encode?]
The 28-byte compute header begins with a `0x4005xxxx` dword like the graphics state blob, which is register state, and
is shared between entries. The metadata blobs hold what look like fixed-size binding records after a small header,
among them the `0x43` record with the shader digest. The rest of neither has been decoded.
:::

:::open[What are the pointers and the tail words?]
The compute entry's pointers at 72 and 80 and the graphics entry's at 272, 288 and 296 are one per entry; the six
hash-like words at the end of a graphics entry take between 6 and 186 distinct values each. Their meaning is not
established.
:::
