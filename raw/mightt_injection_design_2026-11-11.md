# Might-T injection design — ent 25 + ent 26 in Wild Woods 6/18

**Date:** 2026-11-11 · **Status:** design complete, Lua script written, NOT yet run live
**Script:** `test_harness/inject_mightt_618_2026-11-11.lua`
**Purpose:** make the Might-T staging triggerable in 6/18 by placing ent 25 (Bog) and ent 26
(monkey) and installing their interaction records, so SEL-6 → var198=2 and SEL-7 item 3
(Tack-Q) → var19=3 + var198=3 can fire. Static-only design; every claim below is labelled
**traced** (with addresses) or **assumed/inferred**.

## §0 Summary

- 6/18's entry (0x080c413c) places only ents 19/21/8 and its RECORDS op (0x080c43ac) has
  `recl_src = 0x00000000`, so all 32 interaction-record slots at 0x030021e0 are zeroed on entry.
  The staging handlers exist (SEL-6 @0x080c4708, SEL-7 @0x080c4980) but nothing can trigger them.
- The injection is a one-shot Lua script, loaded once from the BizHawk Lua Console while in
  6/18 free roam. It (a) writes ent 25 and ent 26 into entity slots 25 and 26, replicating the
  PLACE handler's writes verbatim, and (b) writes four ROM record pointers (from 6/17's reclist
  0x080c40d0) into the first four free record slots. It dumps a verification read-back to
  `/tmp/inject_mightt.txt`.
- **Key correction to the task's premise:** 0x030021e0 holds 32 **u32 pointers** to ROM record
  structs, NOT inline record copies. The Lua writes pointers, not record bytes. (The record
  bytes themselves are still given in §4 for the record and for a future ROM fix.)
- **Key correction to the session summary:** the "entity-array dump at 0x02024438 returns
  garbage" is explained (§1): 0x02024438 is in the dialogue TextState region, not the entity
  array. The array is heap-allocated per scene load; its base must be read at runtime from
  `*gEntityArray` at 0x03002d88 (clubhouse example: 0x0202280c). The old dump read the wrong
  address; the array layout itself is sound.
- **Slot mapping is by ent id:** entity slot index == ent id (PLACE handler: slot = ent*0x68).
  Slots 25/26 are free in 6/18 by the entry census (only ents 19/21/8 placed), so no free-slot
  search is needed for entities. Record slots DO need a free-slot scan (first four zero slots).
- **Persistence:** per-visit one-shot. 6/18 entry zeroes the record slots and frees/re-mallocs
  the entity array, so the injection must be re-applied after every 6/18 entry and the staging
  completed in the same visit. A savestate saved AFTER the injection preserves it (RAM snapshot);
  a fresh boot from the .gba does not (§7).

## §1 Entity array layout (traced)

### 1.1 Array base, stride, slot selection

| Item | Value | Source |
|---|---|---|
| Array base pointer | `*gEntityArray` @ **0x03002d88** (u32, heap address, varies per scene load) | Scene loader 0x080009f8; player formula (known good) |
| Struct size / stride | **0x68** bytes | Loader `malloc(count * 0x68)` @0x08000ab0–0x08000ab8; player formula |
| Slot address | `*gEntityArray + index * 0x68` | Loader + PLACE handler |
| Slot selection | **slot index == ent id** | PLACE handler 0x080021c0: `ent * 0x68` (see §2) |
| Player index | u8 @ **0x03002bfc** (10 in the clubhouse dump) | Player formula (known good) |
| Entity count | u8 @ **0x03002db0** = scene descriptor **+0x08** | Loader @0x08000aec–0x08000aee: `strb [desc+#8] -> [0x03002da0+0x10]` |

**Entity-count byte — resolved (was open in the task):** the loader stores the scene descriptor's
+0x08 byte at 0x03002db0. Scene-6 descriptors (table 0x084670a0, stride 0x10):

| Room | Descriptor bytes | +0x08 (count) |
|---|---|---|
| 6/16 | `60 23 0c 08 00 00 00 00 20 1f 20 10 0a 0d 10 13` | 0x20 = 32 |
| 6/17 | `00 2c 0c 08 60 71 4a 08 2a 29 20 10 0a 0d 10 13` | 0x2a = 42 |
| **6/18** | `3c 41 0c 08 18 5b 0c 08 20 1f 20 10 0a 0d 10 13` | **0x20 = 32** |
| 6/19 | `30 5c 0c 08 fc 71 4a 08 22 21 20 10 0a 0d 10 13` | 0x22 = 34 |

In 6/18 the count is 32, so ents 25/26 (<= 32) **pass** the interaction scan's count check
(`bls` — unsigned <=). The loader also allocates the array as `malloc(count * 0x68)` and frees
the old array on every scene load (frees @0x080009f8–0x08000a04) — hence the per-visit
persistence limit (§7). No u32 literal 0x03002db0 exists anywhere in the ROM; it is only ever
addressed as 0x03002da0+0x10.

### 1.2 Why the old 0x02024438 dump was garbage (traced)

0x02024438 is in the **dialogue TextState region** (a clubhouse dialogue instance lived at
0x0202447c). It is not the entity array. The entity array base is scene-specific and
heap-allocated (clubhouse example 0x0202280c), so any fixed-address dump of it is wrong by
construction. The correct base must be read at runtime from `*gEntityArray` (0x03002d88).
The earlier "0x030021e0 reclist dump returns garbage" is the same class of error: 0x030021e0
holds **pointers**, and a dump that treats them as inline record bytes (or that reads them as
u16s) yields nonsense. Read them as u32 pointers and dereference into ROM.

### 1.3 Entity struct fields (traced from PLACE handler + helpers)

| Offset | Size | Meaning | Traced source |
|---|---|---|---|
| +0x00 | u32 | spriteDescriptor (0 after init) | 0x0800ae4c |
| +0x04 | u32 | animationScript pointer | 0x0800af54 (sets to animPtr) |
| +0x08..+0x17 | u32 ×4 | zeroed by animation set | 0x0800af54 |
| +0x18 | s32 | x, 16.16 fixed point | 0x0800af00: `(x_px<<16)+0x8000` |
| +0x1c | s32 | z, 16.16 fixed point (0 for ground NPCs → 0x8000) | 0x0800af00 |
| +0x20 | s32 | y, 16.16 fixed point | 0x0800af00: `(y_px<<16)+0x8000` |
| +0x24/+0x28/+0x2c | s32 | vx / vz / vy (velocities; 0 at spawn) | not written by PLACE; zeroed by the Lua for determinism (EXTRA, §6) |
| +0x30/+0x34/+0x38 | s32 | accel (x/z/y) | modding kb; not written by PLACE |
| +0x3c/+0x3e | u16 | scale-ish accumulate (init 0x100 each) | 0x0800ae4c |
| +0x40..+0x48 | u16 | accumulator fields (see below) | not written by PLACE; zeroed by the Lua (EXTRA, §6) |
| +0x4a | u16 | 0 | 0x0800ae4c |
| +0x4c | u16 | animationOffset (0) | 0x0800ae4c + 0x0800af54 |
| +0x4e | u16 | 0xf0 | 0x0800ae4c |
| +0x50 | u16 | 0xa0 | 0x0800ae4c |
| +0x52/+0x54 | u16 | 0 | 0x0800ae4c |
| +0x56..+0x5d | u16 ×4 | zeroed by animation set | 0x0800af54 |
| +0x60 | u8 | **direction / active byte** — 0 = inactive; 1 = up, 2 = down, 3 = left, 4 = right. The interaction scan skips the record if this is 0. | 0x0800b018 (writes PLACE byte2); scan 0x08007e28 |
| +0x61 | u8 | flag bits: bit 7 set, bits 2–3 cleared by PLACE; bit 6 cleared by animation set | 0x0800b054, 0x0800af54 |
| +0x62 | u8 | 0x72 for a normal visible NPC; 0x00 for the hidden PLACE (ent 8) | 0x0800b02c (writes PLACE byte3) |
| +0x63 | u8 | animationCounter? (0 after animation set) | 0x0800af54 |

Notes:
- **+0x60 packs direction in the low nibble** (1–4) — the hide PLACE's 0xb0 has direction 0
  and high-nibble flags 0xb. A normal visible NPC gets 0x01 (facing up/north), which is what
  the Lua writes. The scan's check is `+0x60 != 0`, so 0x01 passes.
- **+0x62 = 0x72 semantics unprobed** (assumption A2-adjacent): every normal PLACE in the
  traced rooms uses byte3 = 0x72; the hidden PLACE uses 0x00. The Lua replicates 0x72 verbatim.
- The +0x40..+0x48 accumulator fields are **not** written by PLACE (the engine leaves whatever
  the heap held). The Lua zeroes them anyway (labelled EXTRA in the script) so a stale heap
  slot cannot make an NPC drift or scale oddly; this is a deliberate deviation from the engine,
  toward the "fresh spawn" state.
- **+0x61 = 0x80 (assumption A2):** 0x0800b054 computes `(old & 0xf3) | 0x80` (bit 7 set, bits 2–3
  clear); 0x0800af54 then conditionally clears bit 6 (after calling 0x08001458(0x17)). On a
  fresh/zeroed slot the net effect is 0x80. The Lua writes 0x80 directly.

## §2 PLACE op decode (traced)

PLACE is script op **0x0f**, 14 bytes, handler **0x080021c0**:

```
[0]    0x0f            op
[1]    ent u8          array index (== ent id; slot = ent * 0x68)
[2]    byte -> Entity+0x60   (normal 0x01; hide 0xb0)
[3]    byte -> Entity+0x62   (normal 0x72; hide 0x00)
[4..5]  x u16 pixels
[6..7]  z u16 pixels
[8..9]  y u16 pixels
[10..13] animPtr u32    (if value < 0x10, resolved through pointer registers 0x03002ba0[index])
```

Handler sequence (traced by disassembly):
1. `0x0800ae4c(ent)` — init: +0x00=0, +0x04=0, +0x4a=0, +0x4c=0, +0x4e=0xf0, +0x50=0xa0,
   +0x52=0, +0x54=0, +0x3c=0x100, +0x3e=0x100.
2. `0x0800b018(ent, byte2)` — writes +0x60 = byte2.
3. `0x0800b02c(ent, byte3)` — writes +0x62 = byte3.
4. `0x0800b054(ent, 2)` — +0x61 = (+0x61 & 0xf3) | 0x80.
5. Copies x/z/y u16s to scratch 0x030005e8.
6. `0x0800af00(ent, x, z, y)` — writes position as `(val<<16)+0x8000` into +0x18/+0x1c/+0x20.
7. Copies animPtr; `0x0800af54(ent, ptr)` — sets +0x04=ptr, +0x4c=0, +0x63=0, zeroes
   +0x08..+0x17 and +0x56..+0x5d, and conditionally clears +0x61 bit 6.

The Lua replicates this sequence verbatim (plus the two labelled EXTRA zeroings in §1.3).

**animPtr candidates (assumption A1):** ent 25 (Bog) → **0x086b1f5b**, ent 26 (monkey) →
**0x086b200c**, taken from 6/14's setup PLACEs (same ptrs in the Heyhoo-cutscene PLACE).
The two blobs are nearly identical animation data differing in the sprite reference
(`…3d 96…` vs `…3d b0…` at offsets 1–2 and 22–23), consistent with two distinct NPC sprites.
**Caveat:** animPtrs are per-placement elsewhere (ent 19 differs between 6/17 → 0x086a8e37
and 6/18 → 0x0868c43e), so the 6/14 ptrs are the best available, NOT proven, for 6/18.
Verify live by screenshot that Bog and the monkey render as distinct correct sprites.
If the sprites look wrong/swapped, the ptrs need re-derivation (e.g. from 6/15's PLACEs).

**6/18 entry PLACE census (from the wedding-chain trace):** only ents 19/21/8 are placed.
Slots 25/26 are therefore free, and slot index == ent id means no free-slot search is needed
for entities.

## §3 Interaction-record slot layout and the scan (traced)

### 3.1 Slot layout

- **0x030021e0 holds 32 u32 POINTERS** to ROM record structs (0x030021e0 + slot*4, slots 0–31).
- **Record struct, 16 bytes:**

| Offset | Size | Meaning |
|---|---|---|
| +0x00 | u16 | ent id |
| +0x02 | u16 | SEL |
| +0x04 | u16 | shape (0 = circle, nonzero = rect) |
| +0x06 | u16 | behaviour: bit 1 = physical collision, bit 0 = automatic trigger |
| +0x08 | s16 | offset x |
| +0x0a | s16 | offset y |
| +0x0c | u16 | extent (circle: radius; rect: x extent) |
| +0x0e | s16 | extent 2 (rect: y extent) |

- **RECORDS op 0x20** (handler 0x08002b30, 18 bytes) → initializer **0x0800618c**: copies 32
  words from the reclist source into 0x030021e0; **NULL source → zeroes all 32 slots**
  (confirmed at 0x08006258: loop zeroes 0x030021e0..+0x7c). 6/18's RECORDS op @0x080c43ac
  has `recl_src = 0x00000000` (verified: bytes `20 0a 0d 00 00 01 40 01 20 01 d0 e2 01 02
  00 00 00 00`). 6/17's RECORDS @0x080c3dfa has recl_src = 0x080c40d0; 6/14's @0x080c02f6
  has 0x080e3124.
- **Op 0x4d** (handler 0x08003cbc, 6 bytes: u8 slot, u32 ptr) sets a single pointer slot.
  **No op 0x4d exists in 6/18's code** (scan 0x080c413c..0x080c7000; only false positive at
  0x080c5c00 in 6/19's region) — injected pointers will stick until the next room entry.
- A record with **beh = 2** is collision-only (the NPC scan skips it); **beh = 0** is the
  action record (A-press required, since the automatic bit 0 is clear). Each NPC therefore
  needs both records installed, matching the engine's own reclists.

### 3.2 The interaction scan 0x08007e28 (traced by disassembly)

Signature: r0 = input mask (u8), r1 = player index (u8). Iterates slots 0..31, **stops at the
first NULL pointer**. Per record, in order:
1. Skip if **ent > byte@0x03002db0** (entity-count check; 32 in 6/18 — ents 25/26 pass).
2. Skip if **beh & 2** (collision-only records ignored by the NPC scan).
3. Skip if **entity +0x60 == 0** (inactive).
4. shape == 0 → circle test; else rect test (below). On a shape hit: if input mask bit 0x08
   (A pressed) → hit; else require beh & 1 (automatic trigger).
5. Hit → **0x08007708** writes SEL to **0x03001fac**, sets the interaction status bit, writes
   the hit ent index to **0x03002164** (u8).

**Circle test:** npc centre = (npc_x_px + off_x, npc_y_px + off_y); player centre =
(player_x_px + 16, player_y_px + 24); hit iff dist² < radius².
**Rect test:** x0 = npc_x + off_x − 40, x1 = npc_x + ext, y0 = npc_y + off_y − 32,
y1 = npc_y + ext2 + 8; hit iff x0 <= player_x < x1 AND y0 <= player_y < y1, using the
player's **TOP-LEFT** (x, y) + velocity (no centre offset). The 6/17 records are rects
(shape = 1), so the rect test applies here.

### 3.3 Scan order: map scan first, NPC scan second (traced)

Dispatcher **0x0800689c** calls **0x0800761c (map/tile scan) first**, then **0x08007e28 (NPC
scan)**, unconditionally, with the same arguments. Both write SEL through the same hit helper
(0x08007708). Consequence (inference A4, to verify live): when both scans hit in the same
frame, the NPC scan's SEL is written last and wins. This matters because a tile interaction
already fires at (32,21) pre-injection (§9); after injection the ent-26 record should override
it. Verify by reading SEL (0x03001fac) after the X-press: expect 7 at feet (32,21), 6 at
feet (30,21).

## §4 The 6/17 reclist 0x080c40d0 — exact record bytes (re-decoded from raw ROM)

Pointer list (13 u32, terminator last): 0x080c4010, 0x080c4000, 0x080c4020, 0x080c4030,
0x080c4040, 0x080c4050, 0x080c4060, 0x080c4070, 0x080c4080, 0x080c4090, 0x080c40a0, 0x080c40b0,
0x080c40c0 (terminator, ent=255 SEL=255).

| Record | Address | Bytes (16) | Decoded |
|---|---|---|---|
| ent 25 beh-2 (SEL 6) | 0x080c4060 | `19 00 06 00 01 00 02 00 10 00 08 00 18 00 10 00` | ent 25, SEL 6, rect, beh 2, off (16,8), ext 24, ext2 16 |
| ent 25 beh-0 (SEL 6) | 0x080c4070 | `19 00 06 00 01 00 00 00 0c 00 04 00 1c 00 14 00` | ent 25, SEL 6, rect, beh 0, off (12,4), ext 28, ext2 20 |
| ent 26 beh-2 (SEL 7) | 0x080c4080 | `1a 00 07 00 01 00 02 00 10 00 08 00 18 00 10 00` | ent 26, SEL 7, rect, beh 2, off (16,8), ext 24, ext2 16 |
| ent 26 beh-0 (SEL 7) | 0x080c4090 | `1a 00 07 00 01 00 00 00 0c 00 04 00 1c 00 14 00` | ent 26, SEL 7, rect, beh 0, off (12,4), ext 28, ext2 20 |

The injection writes **pointers** to these four ROM records into the record slots (it does not
copy the bytes — the engine itself installs pointers the same way). Slot order in the Lua:
`[0x080c4080, 0x080c4090, 0x080c4060, 0x080c4070]` (ent 26 beh-2, ent 26 beh-0, ent 25 beh-2,
ent 25 beh-0), so ent 26's action record is scanned before ent 25's and wins where their
rects overlap. (For contrast: 6/14's reclist 0x080e3124 differs — its beh-2 records carry SEL=0
and its action records are CIRCLES, off (16,32), r=40, ent 25 SEL 10 / ent 26 SEL 11.
The 6/17 rect records are used because 6/18's handlers are the 6/17-style SEL-6/SEL-7 pair
and the rect geometry matches the chosen positions — see §5.)

## §5 Positions

- **ent 26 (monkey) at (32,20)** — known empty terrain live; this is also the 6/14 placement.
- **ent 25 (Bog) at (30,20)** — two tiles west of the monkey, same row. **Assumption A3:**
  (30,20) is open floor (same row as verified-empty (32,20)); verify by screenshot after
  injection. Fallbacks: (31,20) or (33,20) — the positions are constants at the top of the Lua.
- The records do **not** encode absolute positions: they encode offsets/extents relative to
  the entity's own x/y, so any placement works with the 6/17 records as long as the player
  can stand inside the resulting rect.
- Tile → pixel conversion (from the pin script): feet (c,r) → entity (c*8−16, r*8−24) px;
  NPC at (c,r) → x = c*8 px, y = r*8 px. Player TOP-LEFT = entity (x, y).

Rect math (beh-0 records: off (12,4), ext 28, ext2 20):
- ent 26 at (32,20): npc (256,160); rect x [256+12−40, 256+28) = **[228,284)**, y [160+4−32,
  160+20+8) = **[132,188)**.
- ent 25 at (30,20): npc (240,160); rect x [240+12−40, 240+28) = **[212,268)**, y [132,188).
- Player pinned to feet (32,21) → entity (240,144) → inside BOTH rects → slot order decides
  → ent 26 first → **SEL 7**.
- Player pinned to feet (30,21) → entity (224,144) → inside ent 25's rect only (224 < 228)
  → **SEL 6**. Feet (29,21) → entity (216,144) → ent 25 only (backup approach tile).
- Facing: pin leaves dir = 1 (north) after pin-off, which faces the NPCs one row up. The
  rect test does not depend on facing, but facing north is the natural approach.

## §6 The Lua script

`test_harness/inject_mightt_618_2026-11-11.lua` — single-run, no `emu.frameadvance` loop,
no event callbacks, no holders. Steps:
1. Opens `/tmp/inject_mightt.txt` for the verification dump.
2. Reads scene (0x03002c48), subscene (0x03001f58), pc (0x03002c50). **Refuses to write unless
   scene == 6 and subscene == 18** (6/18 free roam); logs the actual values and aborts otherwise.
3. Reads `*gEntityArray` (0x03002d88); aborts if 0. Reads the count byte (0x03002db0); warns
   if < 27.
4. Logs the pre-write state of entity slots 25/26 (+0x60, +0x62, +0x18, +0x20, +0x04) — this
   catches a surprise occupant (per the entry census both slots are free).
5. Scans the 32 record slots: reports how many are zero and whether the four target pointers
   are already installed. If all four are already installed, record writes are skipped
   (idempotent re-run). Otherwise it requires ≥ 4 zero slots and uses the first four; if fewer
   than four are free it aborts **before writing anything**.
6. Writes entity slots 25/26 replicating the PLACE handler (§2): init block, dir/flag bytes
   (+0x60=0x01, +0x61=0x80, +0x62=0x72), position `((col*8)<<16)+0x8000` / `0x8000` /
   `((row*8)<<16)+0x8000`, animation block (animPtr, +0x4c=0, +0x63=0, zeroed regions) — plus
   the two labelled EXTRA zeroings (velocities +0x24/+0x28/+0x2c and accumulator fields
   +0x40/+0x44/+0x46/+0x48).
7. Writes the four record pointers into the chosen slots in the §4 order.
8. Re-reads every written value and logs OK/MISMATCH per field, plus context reads
   (player feet cell, pc, mode, SEL, var198, var19, FLAG109, learned_count) and a final
   RESULT line.

## §7 Persistence caveat (stated explicitly)

- **Room exit / re-entry: does NOT survive.** 6/18 entry (a) zeroes all 32 record slots via
  the NULL RECORDS op, and (b) the scene loader frees the old entity array and mallocs a
  fresh one, then re-runs the entry PLACEs (only ents 19/21/8). The injected entities and
  records are therefore wiped on every 6/18 re-entry. **The injection is a per-visit one-shot:
  re-apply it after each 6/18 entry, and complete the staging (SEL-6 then SEL-7) in the same
  visit.** Note the staging *results* are persistent byte-var state (var198=2, then var19=3 +
  var198=3), so if the player must leave 6/18 mid-chain, only the NPC presence needs
  re-injection on return — the var198 progress survives.
- **Save / load: a savestate saved AFTER the injection preserves it** (a savestate is a RAM
  snapshot: entity array, record slots, and byte vars are all captured). **A fresh boot from
  the .gba does not** (the ROM re-runs 6/18 entry from scratch).
- **Staging alone does not teach Might-T.** After SEL-7 item 3, the chain still needs the
  6/7 var425 detour → 6/11 fragment (var198=4, FLAG197 Medicine Fruit) → 6/18 entry lesson
  (var198==4 → cutscene → FLAG109=1). The 6/18 entry lesson needs no NPCs (it fires on entry
  with var198==4), so the injection's job ends once var198=3 is reached.

## §8 Verification recipe for the live agent

Prerequisites: game in **6/18 free roam** (pc at the 6/18 main loop 0x080c4150 region), speed
100%, `emulator_active` present, QS4 = wild-619-hampact checkpoint as the fallback state.
Current live var198 = 0, var19 = 0 (re-read before starting; if var198 is already 2 or 3,
skip the corresponding step).

1. **Load the script once** from the Lua Console (Script → Open Script → full path
   `~/workspace/hamtaro/test_harness/inject_mightt_618_2026-11-11.lua` → Return).
   It runs immediately and exits; remove it from the console afterwards.
2. **Read `/tmp/inject_mightt.txt`.** Check:
   - `scene=6 subscene=18` and no ABORT line.
   - Entity count byte = 32.
   - Pre-write slot states: both slots' +0x60 was 0 (free). **If either was already nonzero,
     STOP and report — a live NPC occupies the slot.**
   - `RESULT: all verification reads match.` If any MISMATCH, stop and report.
   - Note which record slots were used (expect 0–3).
3. **Screenshot.** Confirm two NPCs render on open floor at (32,20) and (30,20) and look like
   the monkey and Bog respectively (assumption A1). If (30,20) is inside a wall/tree sprite,
   edit the Lua constants to a fallback position, re-run under a NEW filename, and re-verify.
4. **SEL-6 first (Bog).** Pin (30,21) [backup (29,21)], verify feet by pos_logger, **pin OFF**,
   then X-press (2s hold, as for other SEL interactions). Read a fresh one-shot dump:
   expect **mode = 2 (menu open), pc = 0x080c4718** (SEL-6 MENU+1), **SEL (0x03001fac) = 6**.
   (If pc = 0x080c44d3 instead, see §9.) Pick **item 1 (Hamha)** — cursor row 0, no Down taps,
   single select (2s X hold). Then read var198: expect **var198 = 2**. Close any leftover menu
   with B if needed.
5. **SEL-7 (monkey).** Pin (32,21), verify feet, **pin OFF**, X-press. Expect **mode = 2,
   pc = 0x080c499a** (SEL-7 MENU+1), **SEL = 7**. Pick **item 3 (Tack-Q): Down ×2** (0.3s
   keydown holds; verify cursor_row = 2 by RAM read before selecting), then select.
   Expect the staging cutscene, then **var19 = 3 and var198 = 3** (read after the pc returns
   to the 6/18 main loop; do not judge by a mid-cutscene read).
6. **Save a milestone state** (Shift+F4 sequence on slot 4; verify the QS4 md5 changed) once
   var198=3 is confirmed. Suggested name: `wild-618-mightt-staged-2026-11-11.State`.
7. Then proceed with the rest of the chain (6/7 var425 detour → 6/11 fragment → 6/18 entry
   lesson → FLAG109=1, learned_count 85→86), per the wedding-chain trace §12.

Gotchas: pin OFF before every X-press (pin-on blocks A-press dispatch); single taps in menus
(no batched taps, no 2s holds for navigation — 2s holds are only for opening/selecting);
confirm which handler opened by MENU pc / SEL read before picking (the two menus are both
4-item [Hamha, Hif-hif, Tack-Q, Digdig] — item 1 vs item 3 is the only difference); never
press B during a cutscene; the staging alone does not teach Might-T (§7).

## §9 The (32,21) mystery menu — what it is, and why the injection should override it

Pre-injection, pin (32,21)+X opened a 4-item menu with pc **0x080c44d3** (MENU op @0x080c44d2,
items [1,2,3,4], SWITCH n=4 targets [0x080c4621, 0x080c4630, 0x080c463f, 0x080c468a]).
That MENU is a near-twin of the SEL-9 menu (@0x080c44f8, same items, SWITCH targets differ only
in item 3: 0x080c463f vs 0x080c464e), reached via a JMP at 0x080c41ad → 0x080c44cd (CALL
0x084a9eee; MENU; SWITCH) just after the room's SWITCH table. It is **not** the SEL-11 menu
(SEL-11 handler is at 0x080c5310) and it is **not** an inherited 6/14 record: the 6/18 entry
RECORDS op has a NULL source, and the initializer's NULL path zeroes all 32 slots (traced
§3.1), so no record survives entry. The most likely source is a **tile interaction** — the map
scan (0x0800761c) finding a SEL on the faced tile (32,20) or nearby. Its exact SEL was not
pinned down statically (the live map's front-SEL list shows only row 46, so the tile is
probably an OP35-patched or otherwise unlisted SEL tile).
Why the injection should win: the dispatcher (§3.3) runs the map scan first and the NPC scan
second, both writing SEL through the same hit helper — so when the ent-26 rect hits at
(32,21), the NPC scan's SEL=7 is written last. **Verify live:** read SEL (0x03001fac) after
the X-press. If it reads 7, the override worked. If it still reads the mystery value, the map
scan won (or the rect missed) — close with B, report the SEL value, and diagnose before
re-trying (e.g. approach from a different tile, or check the rect math against the actual
player top-left).

## §10 Assumptions and items NOT verified statically

| # | Claim | Status | How the live agent verifies it |
|---|---|---|---|
| A1 | animPtrs 0x086b1f5b (Bog) / 0x086b200c (monkey) from 6/14 | Assumed | Screenshot after injection: two distinct correct sprites at (30,20)/(32,20) |
| A2 | +0x61 = 0x80 (net PLACE effect) | Assumed (from bit math) | NPC renders and faces normally; scan accepts the record (SEL fires) |
| A3 | (30,20) is open floor | Assumed | Screenshot; pin (30,21) and confirm feet cell |
| A4 | NPC scan wins over the map scan on overlap (last-write) | Inferred from dispatcher order | SEL read after X-press: expect 7 at (32,21), 6 at (30,21) |
| — | +0x62 = 0x72 semantics | Unprobed | Replicated verbatim from every normal PLACE; no live check needed unless the NPC misbehaves |
| — | The (32,21) mystery menu's SEL | Not pinned down | SEL read in §8 step 4/5 if pc = 0x080c44d3 appears |
| — | Velocities/accumulators zeroed (Lua EXTRA) | Deliberate deviation | NPC must not drift from its tile between frames (pos_logger check) |
| — | 0x0800af54's call 0x08001458(0x17) and its conditional bit-6 clear | Not decoded | Covered by A2; no live check needed unless the NPC misbehaves |

## §11 What this design does NOT do (release deep-dive remainder)

- This is a **testing injection**, not a release fix. The user-required deep dive before release
  still needs: (a) live verification of this injection end-to-end (this report's §8), including
  the full chain to FLAG109=1; (b) an explanation of *why* the trigger is absent (the
  wedding-chain trace's verdict: 6/18 installs no reclist and places no ent 25/26, while the
  SEL-6/SEL-7 handlers and the 6/17 reclist records exist — the shipped ROM has the content
  but not the wiring); (c) a ROM-fix alternative for release (e.g. give 6/18 a non-NULL
  recl_src pointing at a new reclist holding the §4 records, plus PLACE ops for ents 25/26
  in the 6/18 entry — the exact bytes for that fix are derivable from §2/§4 but are NOT
  designed here); (d) a decision on whether the shipped randomizer should carry such a ROM
  fix, an AP-side workaround, or neither.
- The Hamtast patch (Rom.py, 0x669d2) is unrelated to this injection and must stay removed —
  Hamtast has a natural route (lever re-trace 2026-11-11).
- FLAG413 still has no setter in the shipped ROM; the injection bypasses it by driving var198
  directly through the SEL-6/SEL-7 handlers, which is the same mechanism the intended design
  would have used.
