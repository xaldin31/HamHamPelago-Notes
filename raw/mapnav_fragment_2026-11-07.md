# Fragment map screen D-pad reader — static trace

Date: 2026-11-07. Base ROM: `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`
(MD5 `42cca53c94c0bb8e5146631945bf0cd9`). Method: read-only static analysis with
`hamtools` (`g11_lib.py`) + capstone. No emulator, no BizHawk, no savestate, no ROM writes.
Probes: `mapfrag_a.py`–`mapfrag_u.py` in `~/workspace/hamtaro/`
(`a`–`h` pre-existing; `i`–`u` this pass).
Companion report: `mapnav_native_2026-11-07.md` (the MENU kind-1 engine, 0x0800881c).

Labels used throughout: **[CONFIRMED]** = read directly from disassembly / script
decode / data bytes. **[INFERENCE]** = best reading of confirmed facts, not itself
directly observed. **[OPEN]** = could not be determined statically; a live procedure
is given instead.

## 0. Short answer

The fragment screen is **not** driven by the MENU kind-1 engine (0x0800881c).
It is driven by the **record/struct system**: the fragment creates one struct entry
(op 0x13) whose data is a program of record opcodes, run every frame by the struct
updater → interpreter → data parser → RAM jump table. The D-pad does not touch a
grid cursor at all. It sets the **player entity's direction byte**, and the record
handler **0xa3 sub-op 0xfd → 0x0800e42c** translates that direction into a move of
the map cursor struct `[[0x02000398]]` (x at +3, y at +4). The diag's
row/col/sel (`0x030007a1` / `0x030007a0` / `0x03001fac`) are **stale MENU state** on
this screen — the record system never writes them, which is why Down/Up show no
change in the diag even though the cursor may be moving in Y.

Consequences:

- **Right selects 2/1 [INFERENCE, §5]:** the cursor is positional (x/y), not a
  grid. Right moves the cursor +X by one step; from the start position that lands
  on (or selects) the item-1 (2/1) sunflower, and the fragment's wait
  (`var96==0`) then closes the map and the dispatch LOADs scene 2. The exact
  overlap→LOAD link is not fully pinned down (§5, §9).
- **Down/Up "do nothing" [CONFIRMED in the diag's terms, §6]:** row/col/sel are
  not written by this screen, so the diag cannot see a move. The cursor may still
  move in Y; the selection is by X/Y overlap, and the items are laid out so a Y
  step from the start does not land on a new item.
- **No static D-pad sequence to sel=3 (2/8) can be given with certainty [OPEN, §7].**
  The record layout (§4) makes the leading hypothesis "Down (or Left) then Right",
  but the item coordinates in the 0xa1/0xa4/0xa5 record fields are not fully decoded
  and the per-frame re-trigger of the cursor move is not confirmed. §7 gives the
  exact live procedure (what to read after each tap) that determines it in a few taps.
- **Inconsistent world-map A-press [CONFIRMED mechanism, §8]:** the A-press
  routine 0x080d004c branches on **FLAG2** — FLAG2==1 skips the map screen
  (direct LOAD), FLAG2==0 shows it. FLAG2 is native-set (no script writer), so its
  value at the moment of the press is timing/state dependent. The "straight to 2/1
  stuck at pc 0x084aa355" case is the *other* fragment, 0x084aa2d9, spinning in its
  `var96==0` wait loop because var96 is stuck at 1.

## 1. The fragment screen's architecture [CONFIRMED]

### 1.1 Fragment 0x084aa220 (the map screen)

Script decode (`mapfrag_k.py`, `mapfrag_l.py`):

```
0x084aa220: op 0xa  (bytes 0a 42 01 00; 4-byte op, u16 operand 0x0142)   [undecoded op]
0x084aa224: NATIVE 0x0801165d  (extra byte @0x084aa229 = 0x02)
0x084aa22a: op 0x0  (1 byte)  x3
0x084aa22d: BRFLAG flag19 sense=1 -> 0x084aa25e
0x084aa235: NATIVE 0x0801165d  (extra byte @0x084aa23a = 0x00)
0x084aa23b: op 0x0  x3
0x084aa23e: BRFLAG flag19 sense=1 -> 0x084aa252
0x084aa246: op 0x13  (bytes 13 00 01 38 16 67 08)
0x084aa24d: JMP 0x084aa2af
0x084aa252: op 0x13  (bytes 13 00 01 c4 16 67 08) ; -> 0x084aa2af
0x084aa25e: op 0x13  (bytes 13 00 01 50 16 67 08) ; -> 0x084aa2af
0x084aa2af: OP05
0x084aa2b0: BR var96==0 -> 0x084aa2af   ; wait loop
0x084aa2ba: RET?
```

- op 0x13 (7 bytes: `13 <entry=00> <value=01> <u32 data ptr>`) creates struct entry 0,
  value 1, with the given map-data pointer. This is the only thing the fragment does
  besides the FLAG19 variant selection and the wait.
- The fragment then parks in `0x084aa2af: OP05; BR var96==0 -> self` until var96
  becomes 0 (a selection / confirm), then RETs to the caller (0x080d004c), which
  RETs to the world-map dispatch, which LOADs the chosen scene.

### 1.2 The three map-data variants [CONFIRMED]

Native 0x0801165c (Thumb bit stripped from the 0x0801165d call target), disassembled
in `mapfrag_m.py` / `mapfrag_n.py`:

```
r4 = r0            ; r0 = pointer to the NATIVE op's extra byte
bl 0x0800a4a0      ; returns constant 0x03002c80 (world-state struct)
r0 = byte [0x03002c80 + 0x35] = byte [0x03002cb5]
r0 = r0 & 0x1f     ; low 5 bits
r4 = byte [r4]     ; the extra byte (0x02 first call, 0x00 second call)
r0 = r0 >> r4      ; arithmetic shift right by the extra byte
r0 &= 1
if r0 != 0: set_flag(19, 1) else set_flag(19, 0)   ; via 0x08001478(flag, value)
```

So the fragment selects among three map-data blobs by bits of the world-state
bitfield byte `[0x03002cb5]`:

| call | arg | FLAG19 = | if 1, data used |
|------|-----|----------|-----------------|
| 1st  | 0x02 | bit 2 of `[0x03002cb5] & 0x1f` | `0x08671650` (via 0x084aa25e) |
| 2nd  | 0x00 | bit 0 of `[0x03002cb5] & 0x1f` | `0x086716c4` (via 0x084aa252) |
| fall-through | — | — | `0x08671638` (default) |

`[0x03002cb5]` is offset 0x35 of the struct at 0x03002c80 (the helper 0x0800a4a0
just returns that constant). What bits 0 and 2 of it mean (which unlock/progress
state) is **[OPEN]** — no writer was traced in this pass. The default blob
0x08671638 is the one in play for the live observations (FLAG19 bit0 = bit2 = 0).

A fourth blob, 0x0867167a, is used by the *other* fragment, 0x084aa2d9 (§8.2).

### 1.3 The record pipeline [CONFIRMED]

Per-frame driver 0x08000984 → struct updater 0x0800d2f0 → interpreter 0x0800d350 →
data parser 0x0800d3fa → RAM jump table → handler (via `bx r2` trampoline 0x080e57f4).

Data parser 0x0800d3fa (`mapfrag_o.py`):

```
0x0800d3fa: ldrb r0, [r4]              ; r0 = data byte (opcode)
0x0800d3fc: r2 = r0
0x0800d3fe: r2 -= 0x80                 ; index = opcode - 0x80
0x0800d400: r4 += 1                    ; data ptr past opcode
0x0800d402: r1 = [0x020002d4]          ; table base (literal @0x0800d41c)
0x0800d404: r0 = r2 << 2
0x0800d406: r0 += r1
0x0800d408: r2 = [r0]                  ; r2 = table[index] = handler
0x0800d40a: r0 = r5                    ; r0 = struct entry
0x0800d40c: r1 = r4                    ; r1 = data ptr (after opcode)
0x0800d40e: bl 0x080e57f4              ; bx r2 — call handler(entry, data)
```

The ROM table at 0x086ca4ec holds 128 entries (`mapfrag_n.py` dumps all of them);
index 12 (opcode 0x8c) is 0x0800da99, index 35 (0xa3) is 0x0800e389, index 39 (0xa7)
is 0x0800de01, etc. **Caveat [CONFIRMED, odd]:** entries 48/49 (0x05000000, 0x0)
and 111–127 (0x0866d0b8…, 0x0823a374…) of that ROM table are data pointers, not
Thumb code, so the ROM table at 0x086ca4ec is *not* a verbatim copy source for the
RAM table at 0x020002d4 (no literal reference to 0x086ca4ec exists in the ROM).
The RAM table is built at runtime by an unidentified builder; the ROM table is
nevertheless the correct handler *index* (opcode − 0x80) for the entries used by
the map data, and every handler cited below was verified by direct disassembly
at its address, not merely by the table.

The input poller 0x08009614 fills the input state words at 0x03000820
(`mapfrag` prior work, confirmed here by the helper call sites):

```
[0x03000820] word0 = HELD buttons
[0x03000822] word1 = newly pressed (edge)
[0x03000824] word2 = newly pressed (same value as word1)
[0x03000826] word3 = released
[0x03000828] word4 = D-pad direction pair (tables 0x08469ca4 / 0x08469cb4)
```

Button bits: A 0x01, B 0x02, Select 0x04, Start 0x08, Right 0x10, Left 0x20,
Up 0x40, Down 0x80, R 0x100, L 0x200. The helper 0x08009754(mask, idx) returns
`word[idx] & mask`. Callers seen: helper(3,1) = A/B edge; helper(0xf0,2) = D-pad
edge; helper(2,0) = B held; helper(0xf0,1) = D-pad edge (world-map cursor, §8.3).

## 2. The D-pad reader — handler 0xa3 sub-op 0xfd, 0x0800e42c [CONFIRMED]

The map data is a stream of record opcodes. The relevant handlers
(`mapfrag_o.py`, `mapfrag_p.py`, `mapfrag_q.py`, `mapfrag_u.py`):

| opcode | handler | effect |
|--------|---------|--------|
| 0x8c | 0x0800da99 | copy `data[1]>>1` u16s from the stream to a destination u32 (`data[2..5]`); returns 1 |
| 0x9a | 0x0800db85 | 3 operand bytes; calls 0x0800e9c0, 0x0800a448(0xf), 0x0800a844; returns 1 |
| 0xa7 | 0x0800de01 | 1 operand byte → `[0x03002dfc]`; dispatch on (value−1) via jump table @0x0800de3c; sets `[0x02000398]` = 0x0800aa20(0x102 / 7 / 9 / 6); returns 1 |
| 0xa3 | 0x0800e389 | cursor ops — see below; always consumes 3 bytes total; returns 1 |
| 0xa4 | 0x0800e559 | 4 operand bytes → `[[0x02000398]]` +5, +6, +7, +8; returns 1 |
| 0xa5 | 0x0800e589 | 3 operand bytes → `[[0x02000398]]` +9, +0xa, +0xb; clears +0xd, +0xe; returns 1 |
| 0xa1 | 0x0800dfb1 | 7 operand bytes; effect not disassembled [OPEN] |
| 0xa2 | 0x0800e079 | finalize; dispatch on `[0x03002dfc]` via jump table @0x0800e0a0; clears struct fields; returns (see §2.2) |

Handler 0xa3 (0x0800e389) reads the next data byte as a sub-opcode:

```
r5 = entry (r0); r4 = data ptr (r1)
r2 = byte [r4]                       ; sub-opcode
if r2 == 0xff: bl 0x0800e3d4 ; r4 += 2   ; sub-handler 0xff
elif r2 == 0xfe: bl 0x0800e51c ; r4 += 2 ; sub-handler 0xfe (snap)
elif r2 == 0xfd: bl 0x0800e42c ; r4 += 2 ; sub-handler 0xfd (directional move)
else:                            ; direct x/y set
  r1 = [0x02000398]; r0 = [r1]
  strb r2, [r0, #3]              ; [[0x02000398]]+3 = byte1
  r4 += 1
  r0 = byte [r4]; strb r0, [[0x02000398], #4]   ; +4 = byte2
  r4 += 1
str r4, [r5, #0x18]              ; entry+0x18 = updated data ptr
return 1
```

### 2.1 Sub-handler 0xfd — the directional cursor move (0x0800e42c) [CONFIRMED]

Full disassembly in `mapfrag_q.py`. In pseudocode:

```
0x0800e42c:
  r6 = 0x0800a4a0()                       ; = 0x03002c80 (world-state struct)
  if get_flag(347) != 0:                  ; 0x08001458(0x15b)
      r3 = 13; r4 = u16 [0x0201d106]      ; step for entity 13
      ent_off = 0xb5 << 3 = 0x5a8
  else:
      r3 = 10; r4 = u16 [0x0201d104]      ; step for entity 10
      ent_off = 0x8e << 3 = 0x470
  ent_base = [0x03002d88]                 ; entity array base
  r5 = byte [ent_base + ent_off]          ; DIRECTION byte of entity 10 or 13
                                            ; (= entity record + 96; records are 104 bytes)
  ent = ent_base + r3 * 0x68              ; &entity[10 or 13]
  r7 = (s16)ent[0x1a] + u16[0x03002cea] + 0x14   ; X (entity X + base + 20)
  r6 = (s16)ent[0x22] + u16[0x03002cec] + 0x14   ; Y (entity Y + base + 20)
  if helper(2, 0) != 0:                   ; B HELD (word0 bit 1)
      r4 = r4 * 2                         ; double the step
  switch (r5):                            ; direction byte
      case 1: r6 = (u16)(r6 + r4)         ; Y += step   (down)
      case 2: r6 = (u16)(r6 - r4)         ; Y -= step   (up)
      case 3: r7 = (u16)(r7 - r4)         ; X -= step   (left)
      case 4: r7 = (u16)(r7 + r4)         ; X += step   (right)
      default: no move
  r1 = [0x02000398]
  strb r7, [r1, #3]                       ; [[0x02000398]]+3 = X (low byte)
  strb r6, [r1, #4]                       ; [[0x02000398]]+4 = Y (low byte)
  return
```

This is the function that converts a D-pad press into a cursor move on the
fragment screen. Note what it does **not** do: it never reads the D-pad, the input
state words, row, col, or sel. It reads the **direction byte of entity 10 (player)
or entity 13** (selected by FLAG347), and moves the cursor struct's x/y by one
step in that direction. B held doubles the step.

The D-pad → entity-direction link is the normal player-movement path: the D-pad
sets entity 10's direction byte (entity record + 96, 0x60) through the per-frame
entity movement. The exact function that writes entity+96 from the D-pad was not
pinned in this pass **[OPEN]** — the per-frame driver chain is 0x08000984 →
0x0800645c (entity movement) / 0x08000dbc (unidentified, large) / UI state machine
0x08004548 (A/B edge only, confirmed no D-pad read). The input poller's D-pad
direction pair at [0x03000828] is the value the movement code consumes.

Sub-handler 0xfe (0x0800e51c) is the companion "snap": it computes the same
X/Y from the entity position + offsets and writes them to
`[[0x02000398]]` +3/+4 **without** a direction step. Sub-handler 0xff (0x0800e3d4)
is the same family (flag347 entity select, entity offsets 0x1a/0x22,
`[0x03002cea]`/`[0x03002cec]`, +0x14) — its tail was not fully disassembled
**[OPEN]**, but it is a positional set, not a directional move.

### 2.2 The cursor struct [CONFIRMED]

`[0x02000398]` holds a pointer (set by the 0xa7 handler via 0x0800aa20 — a
struct/entity lookup that takes an ID and returns a pointer; the map data uses
ID 0x102). The struct's bytes are written by the record handlers:

| offset | written by | meaning [INFERENCE where noted] |
|--------|-----------|---------------------------------|
| +3 | 0xa3 (direct / 0xfe / 0xfd) | cursor X (low byte) |
| +4 | 0xa3 (direct / 0xfe / 0xfd) | cursor Y (low byte) |
| +5..+8 | 0xa4 (4 bytes) | record field, per item (§4) |
| +9..+0xb | 0xa5 (3 bytes) | record field, per item (§4) |
| +0xc..+0xe | 0xa2 (clears) | record field |
| +0x18 | data parser | saved data pointer (entry field) |
| +0x1c | 0x8c handler | u16 from data[0] |

`[0x03002dfc]` is the "current item/type" byte set by the 0xa7 operand (0x05 in
all records of this map data). The 0xa2 handler dispatches on
`[0x03002dfc] − 1` via the jump table at 0x0800e0a0 (8 branches to 0x0800e224 /
0x0800e228 / 0x0800e254 / 0x0800e258 / 0x0800e284 / 0x0800e238 / 0x0800e264 /
0x0800e2e0), so with value 5 it always takes the 0x0800e284 branch in this data.

### 2.3 What the MENU engine is doing here: nothing [CONFIRMED]

A scan of the record-handler region 0x0800d000–0x08011000 for `bl 0x08009754`
(input helper) and for `ldr` literals resolving to 0x03000820 (input state) or
0x03001fac (sel) found **no call sites** (`mapfrag_p.py`; the scan is linear
disassembly, so a desync could hide one, but the handlers that matter — 0xa3,
0xfd, 0xfe, 0xff, 0xa7, 0xa2 — were each disassembled directly and none reads
the helper, the input state, row, col, or sel). The MENU kind-1 engine
0x0800881c is the reader for op 0x24 MENU screens, a sibling path. The fragment
screen never executes op 0x24, and **nothing in the record pipeline writes
row (0x030007a1), col (0x030007a0), or sel (0x03001fac)**. Those three bytes are
leftover MENU state from the world-map side. The diag reads them; on this screen
they are not the cursor.

## 3. The map data — record layout [CONFIRMED by parse]

Default blob 0x08671638 (`mapfrag_t.py` dump; parse verified byte-for-byte in §3.1).
Opcode lengths used: 0x8c = 9 total, 0x9a = 4, 0xa7 = 2, 0xa3 = 3, 0xa4 = 5,
0xa5 = 4, 0xa1 = 8, 0xa2 = 2.

```
off  0: 8c 00 02 00 00 00 05 00 00 | a7 05 | a3 fe fe | a4 f0 00 01 00 | a5 f1 00 00 | a1 00 3a 00 00 00 00 01 | a2 80
off 33: 8c 00 02 00 00 00 05 00 00 | a7 05 | a3 ff ff | a4 f0 00 01 00 | a5 f1 00 00 | a1 00 3a 00 00 00 00 01 | a2 80
off 66: 8c 00 02 00 00 00 05 00 00 | 9a 02 00 00 | a7 05 | a3 fe fe | a4 01 00 f0 00 | a5 0f 00 00 | a1 00 3a 00 00 00 3a 00 | a2 80
off 103: 8c 00 02 00 00 00 05 00 00 | 9a 02 00 00 | a7 05 | a3 ff ff | a4 01 00 f0 00 | a5 0f 00 00 | a1 00 3a 00 00 00 3a 00 | a2 80
off 140: 8c 00 02 00 00 00 05 00 00 | a7 05 | a3 fe fe | a4 f0 00 01 00 | a5 f1 00 00 | a1 ... (continues past +160)
```

Each record is one map item (sunflower). The five records visible in the first
160 bytes fall into two kinds:

| record | 0x9a | 0xa3 sub | 0xa4 (+5..+8) | 0xa5 (+9..+0xb) | 0xa1 (7 bytes) |
|--------|------|----------|--------------|-----------------|----------------|
| 1 | — | fe fe | f0 00 01 00 | f1 00 00 | 00 3a 00 00 00 00 01 |
| 2 | — | ff ff | f0 00 01 00 | f1 00 00 | 00 3a 00 00 00 00 01 |
| 3 | 02 00 00 | fe fe | 01 00 f0 00 | 0f 00 00 | 00 3a 00 00 00 3a 00 |
| 4 | 02 00 00 | ff ff | 01 00 f0 00 | 0f 00 00 | 00 3a 00 00 00 3a 00 |
| 5 | — | fe fe | f0 00 01 00 | f1 00 00 | … |

- The 0x8c prefix is identical in every record (`8c 00 02 00 00 00 05 00 00`:
  copy 1 u16 (value 0x0000) to 0x05000000, the palette).
- The 0xa4 field is two u16s: kind A = (0x00f0, 0x0001) = (240, 1); kind B =
  (0x0001, 0x00f0) = (1, 240). **[INFERENCE]** these are a position/size pair
  (240 = GBA screen width; the two kinds are transposes of each other, i.e. two
  orientations/rows of the map). Their exact meaning (pixel vs tile vs
  bounding-box) is **[OPEN]**.
- The 0xa5 field differs only in its first byte: 0xf1 (kind A) vs 0x0f (kind B).
- The 0xa1 field differs only in its last two bytes: `…00 01` (kind A) vs
  `…3a 00` (kind B). 0x3a = 58.
- Records alternate 0xa3 sub-op fe / ff (snap vs the 0xff positional set).

The 0x084aa2d9 fragment's blob, 0x0867167a, starts with a kind-B record
(`8c … 9a 02 00 00 a7 05 a3 fe fe a4 01 00 f0 00 a5 0f 00 00 a1 00 3a 00 00 00 3a 00
a2 80 …`) — i.e. the same record stream entered at a different record. That is
consistent with 0x084aa2d9 being a "resume / re-show the map from the current
item" variant rather than a fresh open.

**Which record is which destination [OPEN]:** the record→destination mapping
(sel 1 = 2/1, sel 2 = 2/4, sel 3 = 2/8, …) is *not* in the record bytes; it is
determined by the order the records are laid out and by the 0xa1/0xa4/0xa5
fields, whose semantics are not fully decoded. The live start state is sel=2
(record 2, kind A, sub-op ff). The 2/8 sunflower (sel=3) is therefore most
plausibly record 3 (kind B) — the next record in the stream — but that is an
**[INFERENCE]**, not a traced fact.

## 4. Why Right selects item 1 (2/1) [INFERENCE, with confirmed parts]

Confirmed parts:

- Right is D-pad bit 0x10. The D-pad edge is helper(0xf0,1/2). On the fragment
  screen the D-pad is consumed by the entity-movement path, which sets entity
  10's direction byte to 4 (Right).
- The 0xfd handler (0x0800e42c) then moves the cursor struct X by +step
  (direction 4 → `X += step`; step = u16 [0x0201d104], doubled if B held).
  So Right is a **+X positional move of the cursor struct**, not a col+1 grid
  step and not a "next item" cycle.
- The fragment waits for var96==0 (0x084aa2af loop). OP41 (0x08003978) copies
  INPUT CELL [0x03002c40] → VAR96 (0x020039F0). A confirm that drives var96 to 0
  closes the map and the dispatch LOADs the scene.

Best reading **[INFERENCE]**: the cursor starts on record 2's position (sel=2,
2/4). A single Right step (+X) moves it onto record 1's (2/1) position — item 1
lies immediately in the +X direction from the start position (the kind-A items
are laid out along X; records 1 and 2 share the kind-A fields `a4 f0 00 01 00 /
a5 f1 00 00 / a1 …00 01`). Landing on an item's position selects it (positional
overlap = selection on this screen; there is no separate grid index to advance),
the fragment's wait sees var96==0, RETs, and the dispatch LOADs scene 2 → 2/1
(sel reads 0 afterwards because the MENU sel was never the selection state).

Why this is *not* the MENU model: the MENU engine would move col 0→1 and derive
sel from the (empty) cell, giving sel=0 with no LOAD. Here a LOAD happens, so the
selection is positional (cursor x/y overlap), not grid-derived. Why it is *not*
a "Right = confirm" reading: the 0xfd handler is a move, and the A/B reader
(0x08004548, helper(3,1)) does not see Right (bit 0x10) at all — Right cannot be
a confirm through that path.

What would falsify / confirm it: after a single Right tap, read the cursor struct
x/y (`[[0x02000398]]` +3/+4) *before* the map closes, and the entity-10 direction
byte. If X increased by one step and the map then closed on item 1, the
positional reading is confirmed. If X did not change, the move is not going
through 0xfd and the per-frame trigger (§9, open item 1) is elsewhere.

## 5. Why Down/Up do not move the cursor (in the diag) [CONFIRMED + INFERENCE]

**[CONFIRMED]:** the diag's ROW (0x030007a1) and COL (0x030007a0) are never written
by the fragment screen (§2.3). Down/Up therefore *cannot* change them, whatever
the cursor does. The "no move" observation is, in the diag's terms, a measurement
of stale MENU state, not of the map cursor.

**[INFERENCE]:** the cursor itself is positional (x/y in `[[0x02000398]]`).
Down/Up set the entity direction to 1/2 and the 0xfd handler moves Y by ±step.
From the start position, a Y step does not land on a new item's position — the
kind-A items (records 1, 2, 5) share the same Y-side fields and the kind-B items
(records 3, 4) are the transposed set (`a4 01 00 f0 00`), so reaching a kind-B
item from a kind-A start is not a single Y step in this layout, or the Y step
is too small to cross into an item's overlap box. Hence no selection, no map
close, and (since the diag reads row/col, not x/y) no visible change at all.

This also explains the earlier live observation that "Left/Right moved sel to 0
and no D-pad direction recovered it": Left/Right *did* move the positional
cursor, and the stale MENU sel (derived from a grid that does not exist on this
screen) is meaningless — once the cursor leaves the start item, there is no grid
position to return to, and the MENU sel cannot be driven back.

## 6. Correct D-pad sequence to sel=3 (2/8) [OPEN — live procedure given]

No static sequence can be given with certainty, because (a) the record→destination
mapping is inferred, not traced (§3); (b) the 0xa1/0xa4/0xa5 position fields are
not fully decoded; and (c) the per-frame re-trigger that lets the 0xfd move run
repeatedly is not confirmed (§9, open item 1).

Leading hypothesis **[INFERENCE]**: sel=3 is record 3 (kind B). Records 1/2 are
kind A and records 3/4 are kind B (transposed fields). If kind A and kind B are
the two rows (or the two columns) of the map, then reaching record 3 from record 2
requires changing kind — most plausibly **one Down (or one Left) tap to change
row/column, then Right tap(s) along the new row** — rather than a single Right.
But a single Right from the start demonstrably lands on record 1, so "Right" is
a +X step along kind A, and the kind change is the unknown axis. Do **not** grind
Down×2 then A (the MENU-model sequence) — Down is not a grid step here, and A at
a stale sel=0 is the known 2/1-stuck path (§8.2).

Live procedure to determine it (diag8 active, one tap at a time, emulator running
— check the diag mtime is fresh before trusting any read):

1. At the map screen start, read and record: `[[0x02000398]]` (the pointer),
   cursor x = byte at `[[0x02000398]]+3`, cursor y = byte at
   `[[0x02000398]]+4`, `[0x03002dfc]`, entity-10 direction byte (entity array
   base `[0x03002d88]` + 10*0x68 + 96), VAR96, and sel/row/col (for the record,
   not as the cursor).
2. Single-tap **Down**. Read x/y again. If y changed by one step, the 0xfd move
   is live and Down is a −Y/+Y step; note the step size (compare with
   u16 [0x0201d104]). If y did not change, the 0xfd move is not re-triggering per
   frame (see §9, open item 1) — stop and report.
3. Single-tap **Up** (to return), then single-tap **Left**, then **Right**,
   reading x/y after each. This maps the four directions to ±X/±Y and their step.
4. The direction that changes the *kind* fields is the one that moves the cursor
   from a kind-A position toward a kind-B position. Once x/y matches record 3's
   neighbourhood, the map should select 2/8 (sel=3) — confirm by the scene that
   loads (2/8) rather than by the diag's sel, which is stale.
5. If a tap closes the map and loads the wrong scene, reload QS1
   (`sunny21-entry-2026-11-07.State`, md5 `74df799a0f154c395e8ee04759290971`) and
   try the next axis. Never press A at a stale sel=0.

## 7. The inconsistent world-map A-press [CONFIRMED mechanism]

### 7.1 The world-map loop and dispatch [CONFIRMED]

World-map main loop, 0x080cfe33 (`mapfrag_j.py`, `mapfrag_k.py`):

```
0x080cfe33: OP05
0x080cfe34: NATIVE 0x080498f5        ; world-map per-frame native
0x080cfe39: op 0x23 (u32 0x0805749c)  ; 5-byte op, operand in button table (§7.3)
0x080cfe3e: op 0x22 (u32 0x080574e4, -> 0x080cffa1)   ; 9-byte conditional branch
0x080cfe47: op 0x23 (u32 0x080574dc)
0x080cfe4c: op 0x22 (u32 0x080574e4, -> 0x080cffcb)
0x080cfe55: JMP 0x080cfe33
0x080cffa1: op 0xa (bytes 0a 30 01 00; u16 0x0130)
0x080cffa5: SEL=VAR108
0x080cffa8: SWITCH n=7 targets=[0x080cffd5, 0x080cffe6, 0x080cfff7,
                                 0x080d0008, 0x080d0019, 0x080d002a, 0x080d003b]
0x080cffc6: JMP 0x080cfe33
0x080cffcb: CALL 0x080d0093           ; NATIVE 0x08032a75 + NATIVE 0x08032515 + RET?
```

Each SWITCH target sets the destination spawn coordinates (var34/var35), CALLs
0x080d004c, then LOADs its scene:

| VAR108 | target | var34 | var35 | then |
|--------|--------|-------|-------|------|
| 0 | 0x080cffd5 | 142 | 50 | CALL 0x080d004c; LOAD scene 1 (Clubhouse) |
| 1 | 0x080cffe6 | 172 | 16 | CALL 0x080d004c; LOAD scene 2 (Sunny Peak) |
| 2 | 0x080cfff7 | 120 | 89 | CALL 0x080d004c; LOAD scene 3 (Fun Land) |
| 3 | 0x080d0008 | 46 | 105 | CALL 0x080d004c; LOAD scene 4 (Sandy Bay) |
| 4 | 0x080d0019 | 180 | 101 | CALL 0x080d004c; LOAD scene 5 (Boo Manor) |
| 5 | 0x080d002a | 78 | 40 | CALL 0x080d004c; LOAD scene 6 (Wild Woods) |
| 6 | 0x080d003b | 34 | 28 | CALL 0x080d004c; LOAD scene 7 (Spat Tower) |

(Cursor 2 = Sunny Peak, so the A-press in question takes the 0x080cffe6 target:
var34=172, var35=16, CALL 0x080d004c, LOAD scene 2.)

### 7.2 Routine 0x080d004c — the FLAG2 branch [CONFIRMED]

```
0x080d004c: op 0xb  (bytes 0b cb 00 01; 4-byte op, undecoded)
0x080d0050: BRFLAG flag2 sense=1 -> 0x080d0062
0x080d0058: CALL 0x084aa220           ; show the destination map screen
0x080d005d: JMP 0x080d0064
0x080d0062: op 0x40 (bytes 40 10; 2-byte op, operand 0x10, undecoded)
0x080d0064: RET?
```

**This is the whole inconsistency.** Whether the map screen appears is decided
solely by FLAG2 at the moment the A-press reaches 0x080d004c:

- FLAG2 == 0 → CALL 0x084aa220 → the destination map screen appears.
- FLAG2 == 1 → skip the CALL → op 0x40 (0x10) → RET → the caller LOADs the scene
  directly, with no map screen.

FLAG2 has **no script writer**: a search of all script commands for op 0x46
(FLAG set) with flag 2 found zero writers, and the BRFLAG readers of flag 2 are
spread across scenes (0x0804ee56, 0x0805709c, 0x0806f2b0, 0x08084313, 0x08099ddf,
0x080b1dc3, 0x080c6c7f, 0x080cbe56, 0x080d02b0, 0x080d0050 — mostly sense=0).
FLAG2 is therefore set/cleared by **native code**. Which native sets it is
**[OPEN]** (the `bl 0x08001478` site scan in this pass was inconclusive because
linear disassembly desyncs on data regions; the setter was not identified). The
plausible setters are the world-map per-frame native 0x080498f5 and the
0x080d0093 natives 0x08032a75 / 0x08032515 (see §7.4), i.e. FLAG2 reflects
world-map state/timing at the moment of the press — which is why the same A-press
sometimes shows the map and sometimes does not. It is a state race, not a
different button.

### 7.3 The two wait loops and the 0x084aa355 deadlock [CONFIRMED]

There are two near-identical wait fragments:

```
0x084aa2af: OP05 ; BR var96==0 -> 0x084aa2af ; RET?     ; used by 0x084aa220
0x084aa354: OP05 ; BR var96==0 -> 0x084aa354 ; RET?     ; used by 0x084aa2d9
```

Fragment 0x084aa2d9 (the "wait" variant) is:

```
0x084aa2d9: op 0x3f (bytes 3f 80; 2-byte op, operand 0x80, undecoded)
0x084aa2db: op 0x13 (bytes 13 00 01 7a 16 67 08)  ; struct entry, data 0x0867167a
0x084aa2e2: JMP 0x084aa354
```

It is CALLed from many sites (15+ script CALLs, `mapfrag_j.py`), including room
entry paths. The live stuck pc **0x084aa355 is the BR instruction inside the
0x084aa354 wait loop** (0x084aa354 OP05, 0x084aa355 BR var96==0 → 0x084aa354).
So "straight to 2/1 stuck at pc 0x084aa355" means: the game LOADed scene 2 (2/1)
— either via the FLAG2==1 skip, or after the map screen returned — and the 2/1
entry path CALLed 0x084aa2d9, whose wait loop spins forever because **var96 is 1
and nothing clears it**. VAR96 is the INPUT CELL copy (OP41, 0x08003978); it is 1
on a fresh load and is cleared to 0 by an A-press (per prior live work). If the
A-press that triggered the dispatch was already consumed (edge cleared) before
the 2/1 entry's wait starts, var96 stays 1 and the wait never exits. That is the
var96 deadlock, and it is a property of entering 2/1 through 0x084aa2d9 with
var96==1 — not of the map screen itself.

Note on pc 0x080574f8 (reported after the Right-press LOAD): that address lies
inside the button-mask data table at 0x08057480–0x08057500 (§7.4), not in code.
It is therefore **not a code address** and should not be treated as one; it is
most plausibly a transient value sampled by the diag (e.g. the script VM's
table/operand pointer while executing op 0x22/0x23), not the ARM pc.
**[INFERENCE]** — do not use 0x080574f8 as a code location.

### 7.4 The button table and op 0x22 / 0x23 [CONFIRMED data, semantics OPEN]

The op 0x22/0x23 operands point into a data table at 0x080574a0, whose 8-byte
records are `00 de <mask> 00 43 94 00 84` with mask values 0x01, 0x02, 0x08,
0x04, 0x40, 0x80, 0x20, 0x10, 0xf0 — exactly the GBA button bits
(A, B, Start, Select, Up, Down, Left, Right, D-pad). Op 0x22 is a conditional
branch (BRANCH_TARGET entry {0x22: 5} in hamtools; second u32 is the target) and
op 0x23 is its 5-byte sibling. Their exact semantics (which input word they test
— edge vs held — and what the `43 94` / `43 8e` / `43 90` bytes mean) are
**[OPEN]**; the operands are pointers into this button table, not code
addresses (disassembling 0x0805749c / 0x080574e4 / 0x080574dc as Thumb or ARM
yields nonsense, `mapfrag_r.py` / `mapfrag_s.py`). The two op 0x22 checks per
loop iteration, with different jump targets (0x080cffa1 = op 0xa then dispatch;
0x080cffcb = CALL 0x080d0093 then dispatch), are the two ways the world-map loop
exits to the dispatch — most plausibly two different buttons/conditions
**[INFERENCE]**.

### 7.5 The 0x080d0093 natives [CONFIRMED]

- **0x08032a74** (called as 0x08032a75, Thumb bit): the world-map cursor D-pad
  handler. It reads the D-pad **edge** via helper(0xf0,1), counts the set area
  flags 64–70 (r6 = number of unlocked areas, via get_flag(0x08001458) for
  flags 64+r4, r4 = 0..6), then indexes a transition table by VAR108 and the
  D-pad direction to produce the new VAR108. This is the cursor-7 mechanism
  (transition table A5) from the Spat Tower entry work — it is the *world-map*
  cursor, not the destination-map cursor.
- **0x08032514** (called as 0x08032515): reads `[0x030010fd]`; if nonzero, reads
  VAR108 (`[0x02003990+0x6c]`), calls 0x08032548 (a flag check on
  `0xfc000000 + VAR108`), reads `[0x030010fc]`, calls 0x08032548 again, then
  clears `[0x030010fd] = 0`. A world-map area-unlock/refresh helper, not a
  D-pad reader.

Neither of these is the destination-map D-pad reader (that is §2).

## 8. Answers to the five questions, restated

1. **D-pad reader:** the record handler 0xa3 sub-op 0xfd → **0x0800e42c**, via the
   entity-10/13 direction byte. It moves `[[0x02000398]]` +3/+4 (cursor x/y) by
   one step (u16 [0x0201d104]/[0x0201d106], doubled if B held) in the entity's
   direction. The MENU engine 0x0800881c and the UI state machine 0x08004548 are
   **not** the reader. Per-frame driver chain and input poller/helper are §1.3.
   The D-pad → entity-direction writer is **[OPEN]** (§9.1).
2. **Right → 2/1:** Right is a +X positional step of the cursor struct (§2.1),
   not a grid col+1 and not a confirm. From the start it lands on the item-1
   (2/1) sunflower's position and the map closes on it (§4, **[INFERENCE]**).
3. **Down/Up no-move:** row/col/sel are stale MENU state, never written on this
   screen (§2.3) — the diag cannot show a move. The cursor itself moves in Y by
   ±step, but a Y step from the start does not land on a new item (§5,
   **[INFERENCE]**).
4. **Sequence to sel=3 (2/8):** cannot be determined statically with certainty.
   Leading hypothesis is a kind change (Down or Left) then Right along the new
   row; the exact live procedure is §6. Do not use the MENU-model "Down×2 then A".
5. **Inconsistent A-press:** FLAG2 branch in 0x080d004c (§7.2) decides map vs
   direct LOAD; FLAG2 is native-set and timing/state dependent. The "straight to
   2/1 stuck" case is the 0x084aa2d9 wait loop at 0x084aa354 spinning on var96==1
   (§7.3).

## 9. Open items (with live procedures)

1. **Per-frame re-trigger of the 0xfd move.** All record handlers return 1
   (continue), so the data program is consumed in order; it is not confirmed
   statically whether the program loops (re-running 0xa3/0xfd every frame) or
   whether the cursor, once set up, is moved by the entity-movement code
   directly. *Live:* on the map screen, single-tap Right and read cursor x
   (`[[0x02000398]]`+3) and the entity-10 direction byte before and after. If x
   changes by the step, the move is live per frame; if x never changes, the 0xfd
   op ran only at setup and the live cursor is the entity sprite itself.
2. **Record→destination mapping and 0xa1/0xa4/0xa5 field semantics.** *Live:*
   §6 procedure; record cursor x/y at each item and the scene each loads.
3. **FLAG2 setter.** *Live:* read FLAG2 (byte 0x03002170, bit 0x04) immediately
   before the world-map A-press on successive attempts, and correlate with
   map-shown vs direct-LOAD. Statically, the setter is a native `bl 0x08001478`
   with r0=2; a targeted search of the world-map natives (0x080498f5,
   0x08032a74, 0x08032514) for that call is the remaining static step.
4. **D-pad → entity-direction writer.** The function that writes entity+96 from
   the D-pad (per-frame entity movement, 0x0800645c region). *Live:* watch the
   entity-10 direction byte while tapping D-pad on the map screen.
5. **Op semantics not decoded:** op 0x0 (1 byte, ×3 in the fragment — probably a
   frame wait); op 0xa (u16 operand 0x0142 / 0x0130); op 0xb (`0b cb 00 01`);
   op 0x40 (operand 0x10, FLAG2==1 path); op 0x3f (operand 0x80, 0x084aa2d9);
   op 0x22/0x23 (button-table conditional branch / sibling); 0xa1 handler
   (0x0800dfb1, 7 operands); 0xff sub-handler tail (0x0800e3d4). None of these
   blocks the five questions, but 0x22/0x23 and op 0x40 are the two most
   relevant to the A-press path.
6. **Bits 0 and 2 of `[0x03002cb5]`** (which progress/unlock state selects the
   0x08671650 / 0x086716c4 map variants). *Live:* read the byte on maps where a
   different variant appears.

## 10. Key addresses (quick reference)

| address | what |
|---------|------|
| 0x084aa220 | map-screen fragment (op 0x13 struct entry + wait) |
| 0x084aa2af | fragment wait loop (BR var96==0 → self; RET 0x084aa2ba) |
| 0x084aa2d9 | wait-variant fragment (data 0x0867167a) |
| 0x084aa354 | its wait loop; 0x084aa355 = the stuck BR (var96==1 deadlock) |
| 0x08671638 / 0x08671650 / 0x086716c4 / 0x0867167a | map-data blobs (default / FLAG19 bit2 / FLAG19 bit0 / 0x084aa2d9) |
| 0x086ca4ec | 128-entry ROM handler table (index = opcode − 0x80; see §1.3 caveat) |
| 0x020002d4 | RAM jump table base (data parser) |
| 0x0800d3fa | data parser (index = byte − 0x80; `bl 0x080e57f4` = `bx r2`) |
| 0x0800d2f0 / 0x0800d350 | struct updater / interpreter |
| 0x0800da99 | handler 0x8c (copy u16s) |
| 0x0800de01 | handler 0xa7 (select struct, `[0x03002dfc]`) |
| 0x0800e389 | handler 0xa3 (cursor ops) |
| 0x0800e42c | sub-handler 0xfd — directional cursor move (the D-pad reader) |
| 0x0800e51c | sub-handler 0xfe — snap cursor to entity |
| 0x0800e3d4 | sub-handler 0xff — positional set |
| 0x0800e559 / 0x0800e589 / 0x0800dfb1 / 0x0800e079 / 0x0800db85 | handlers 0xa4 / 0xa5 / 0xa1 / 0xa2 / 0x9a |
| 0x02000398 | current cursor-struct pointer (x +3, y +4) |
| 0x03002cb5 | world-state bitfield byte (bits 0/2 → map variant) |
| 0x03002dfc | current item/type byte (0x05 in this data) |
| 0x03002d88 | entity array base (records 104 bytes; direction +96; X s16 +0x1a; Y s16 +0x22) |
| 0x03002cea / 0x03002cec | cursor X/Y base offsets |
| 0x0201d104 / 0x0201d106 | cursor step (entity 10 / entity 13) |
| 0x03000820 | input state words (held / edge / edge / released / D-pad pair) |
| 0x08009754 | input helper (mask, idx) |
| 0x08009614 | input poller |
| 0x0801165c | FLAG19 setter native (bit(arg) of `[0x03002cb5] & 0x1f`) |
| 0x08001478 / 0x08001458 | flag set / flag get |
| 0x0800a4a0 | returns 0x03002c80 |
| 0x0800aa20 | struct/entity lookup by ID |
| 0x080cfe33 | world-map main loop |
| 0x080cffa5 | world-map dispatch (SEL=VAR108, SWITCH n=7) |
| 0x080cffcb | CALL 0x080d0093 (natives 0x08032a75 + 0x08032515) |
| 0x080d004c | A-press routine (FLAG2 branch; CALL 0x084aa220 @0x080d0058) |
| 0x080d0062 | FLAG2==1 path (op 0x40 0x10; RET 0x080d0064) |
| 0x08032a74 | world-map cursor D-pad handler (helper(0xf0,1); area flags 64–70; transition table → VAR108) |
| 0x080574a0 | button-mask table (`00 de <mask> 00 43 94 00 84`; masks 0x01/0x02/0x08/0x04/0x40/0x80/0x20/0x10/0xf0) |
| 0x030007a1 / 0x030007a0 / 0x03001fac | row / col / sel — stale MENU state on the fragment screen |
| 0x020039F0 | VAR96 (INPUT CELL copy, OP41) |
| 0x03002c40 | INPUT CELL |
| 0x020039FC | VAR108 (world-map cursor) |
