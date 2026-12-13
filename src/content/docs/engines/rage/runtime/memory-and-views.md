---
title: Memory budgets and texture views
description: How startup budgets, page mappings and descriptor slots relate in the Xbox Series build of GTA VI.
games: [gta-vi]
---

The engine can replace the backing of a streamed texture and rewrite its view at the same
descriptor address. The streaming completion path and the transient resource planner show
different lifetimes for storage, slots and their contents. :observed

## Startup budgets

In the [Xbox Series sample](/games/gta-vi/), the startup selector at RVA `0x1e1ced0` reads two
possible records at `0x6186250`, each with a 64-bit byte total and nine 64-bit sizes. The sizes
sum to the total in each record. :observed

| Selection | Total MiB | Slots 0 through 8 in MiB | Confidence |
|---|---:|---|---|
| ConsoleMode 0x60 | 8,572 | 1162, 0, 1277, 0, 194, 258, 568, 4722, 391 | :observed |
| Same mode with `+disableSharedPools` | 8,572 | 1162, 0, 1277, 0, 79, 593, 568, 4502, 391 | :observed |
| Second record | 13,312 | 1172, 0, 2199, 0, 563, 596, 1147, 7218, 417 | :observed |

Only the first record reaches the option check. The scalar and vector additions at
`0x1e1cf33` and `0x1e1cf46` transfer 115 MiB from slot 4 and 220 MiB from slot 7 to slot 5.
:observed The allocator loop at `0x1e1cf60` builds heaps for 0, 2, 4 and 5. Slot 3 shares
slot 1's allocator pointer. Slots 6 through 8 keep separate default objects whose allocation
method returns zero. :observed

The same profile switch selects two equal virtual address reservations of 16 GiB each or
24 GiB each. The page request at `0x1e6c22d` instead uses 3,977 or 6,236 MiB respectively.
The texture address helper at `0x4ecc8f0` preserves the offset into the first range when
translating into the second. :observed How each page allocation is charged against the
budget entries remains open. :unknown

## Transient textures

The startup configuration at `0x5eb1d58` specifies one group with an initial 768 resource
nodes and three other lists of 1,536 nodes each. A separate request at `0x5eb27a7`
supplies 4,752 or 11,360 pages of 64 KiB, respectively 297 or 710 MiB. :observed

The sweep at `0x1a0dbdc` counts starts before removing ends at the same event. The mapper at
`0x2473e20` follows this order, allowing two distinct virtual addresses to use the same
physical page only when the planned intervals are disjoint on the successful allocation path.
:observed The texture branch at `0x131a288` passes the mapped range with no source data.
Ordinary placement with an existing address skips the fill and ownership-bit set. During
teardown, a clear ownership bit and a valid group tag let the resource release its object
without individually freeing that address. :observed

## Descriptor storage

The configuration writes at `0x43a4879` through `0x43a489c`, traced through the copy to
`0xa9437b8`, specify two descriptor windows of 327,680 and 32,768 slots followed by
216 recording pages of 128 KiB each and two more ranges of 47 and 100 MiB. :observed
Numbering those windows from zero in address order, the five map calls at
`0x1e86738` through `0x1e867d1` consume one page list in order 3, 4, 0, 1, 2. :observed

The registered heap spans the first three windows. The cursor limit at `0x5eb2540` excludes
the 27 MiB recording suffix. The first allocation at `0x555e361` creates one free list
from the sum of two configured counts, 131,072 and 196,608. :observed

The low half of the 64-bit head is the free index. A pop at `0x55ac28a` replaces it with
the first word of the slot. A return at `0x4fb05b8` overwrites that word with the old
index and increments the upper half on successful exchange. :observed
The transient texture writers at `0x501f551` and `0x164751c` acquire slots. The streaming
refresh at `0x555eb70` instead reads the destination from offset `0x18` of the current view,
including when copying a template for a zero-size texture. :observed The head counter
therefore cannot distinguish all versions of a live descriptor. :inferred The last GPU
use of each version remains unresolved. :unknown
