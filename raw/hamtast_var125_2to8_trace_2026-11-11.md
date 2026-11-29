# Hamtast var125=2→8 Trace — 2026-11-11

**Task:** Static-only trace of the REMAINING Hamtast route (var125 2→8) plus the
navigation to get there. Starting state (per task): game in Sunny Peak 2.2
(scene 2 sub 2), Hamtaro ~(5,13), var125=2, var416=5, FLAG137=0, FLAG167=1
(one board, injected), FLAG472=0. var125 0→1 and 1→2 were verified live
(Hamigos×2 → Spat cutscene → Patch A → SEL-6 (20,16) → CALL 0x08066781;
SEL-4 ent 19 → Pakapaka → fragment 0x08066355 → JMP 0x08066832 → var125=2 →
RELOAD 20; the 2.20→2.2 bridge walk worked).

**Method:** hamtools `g11_lib.linear` / `dfs` + raw-byte scans + `g10_common.lz77`
decompression of OP35/op07 attr blobs. Scene-table lookup via the kb
(`0x080009f8`: table ptr = u32(0x08466944 + scene*4); descriptor = table +
sub*0x10; +0x00 = event entry). No emulator, ROM, repo, or live state touched.

**Confidence labels:** [verified] = confirmed by two independent methods or raw
bytes; [high] = single strong decode with consistent cross-checks; [medium] =
plausible inference, one supporting datum; [low] = guess / untested; [open] =
unresolved, needs a live probe.

## Headline results

1. **2.2→2.14 [verified]:** feet **SEL-5** (flag235==1 variant — the probe
   lineage, Oxnard reunited) → cutscene → var15=13 → **LOAD scene 10 (world
   map)** → one-shot var15=14 + var108=2 + X → 2.14. SEL-5 tiles: col 30 rows
   10–20, and row 25 cols 10–22 (walk-on feet SELs, installed by two OP35
   patches in the flag235==1 branch).
2. **SEL-7 trigger [verified]:** reclist **0x080674e0** contains ONLY ent 28
   (Panda) with SEL-7. On re-entry at var125>=2 the dispatcher installs it, so
   Panda is the sole talkable NPC. Talk from **(16,18) facing north + X**.
   The record-struct layout is VERIFIED (see §b — the prior trace's garbage
   came from reading the pointer list as records).
3. **var125=3 [verified]:** SEL-7 menu item 1 (Hamha, default — no Down) →
   lesson sub → SETVAR var125=3 @0x08066a08.
4. **Board-only verdict [verified — CORRECTS the lever retrace]:** the clear
   sub sets FLAG472=1 + FLAG723=1 **ONLY if the strap (FLAG165) was set**
   (BRFLAG flag165 guard). With ONLY FLAG167=1, the give consumes the board
   and sets NOTHING. **Board-only is a DEAD END for var125=7.** FLAG472 has
   exactly TWO writers in the ROM: the 2.3 strap chain (0x0805a2c9) and the
   clear sub (0x08066c46, gated on FLAG165). The probe lineage MUST get the
   strap (FLAG165=1) before the var125==3 give step.
5. **Minecart [verified, one open trigger]:** the ONLY RELOAD 8 (→2.8) from the
   Sunny Peak rooms is **2/7 feet SEL-1 + hold Up → RELOAD 8 @0x0805def7**.
   2/7 is reached from the world map via var15=7 + X (proven live). The 2.8
   gate (FLAG472==1 AND FLAG165==0 → var125=7 @0x08066c88) runs on every 2.8
   entry. **Open:** there is NO feet SEL-1 tile in 2/7's base attr blob, so
   the minecart boarding trigger is an NPC/entity interaction (or an
   inherited tile), not a base-blob walk-on tile.
6. **Lesson [verified]:** at var125==7, SEL-7 menu item 1 (Hamha) → lesson sub
   var125==7 branch 0x08066a74 → CALL 0x080d01c4 with var118=67 → **FLAG137=1**
   → **var125=8 @0x08066af6**.

---

## (a) 2.2 → 2.14 navigation recipe

### 2.2 structure [verified]

Scene-table lookup: scene-2 table @0x08466a00; 2/2 entry **0x08058134**
(cross-check: the same table gives 2/14 entry 0x08065c60, the known value).

```
0x08058134: CALL 0x08058629 ; FLAG703=0
0x08058139: CALL 0x08058218 ; map setup (OP06/OP35 visual, op 0x07 attr, RECORDS)
0x0805813e: BRFLAG flag235 -> 0x0805815a
0x08058146: BR var126==4 -> 0x08058155
0x08058150: JMP 0x0805815a
0x0805815a: OP05 ; MAIN LOOP
0x0805815b: PLAYERLOOP
0x0805815c: OP41 -> VAR96
0x08058164: BR var96==0 -> 0x08058189   (feet dispatch)
0x0805816e: op 0x28 (selector = byte at 0x03002c40)
0x08058173: SWITCH n=5 (face dispatch)
0x08058189: SWITCH n=7 (feet dispatch)
```

**Feet SWITCH n=7 @0x08058189** (table[SEL−1]):

| SEL | Handler | Effect |
|-----|---------|--------|
| 1 | 0x080586a6 | Direction-held (NATIVE 0x08049859 + op 0x23/0x22) → **RELOAD 20** (back to 2.20) |
| 2 | 0x080586ff | Direction-held → **RELOAD 3** (to 2.3, the strap/Gogo room) |
| 3 | 0x08058758 | 4-item menu (NPC talk, no exit) |
| 4 | 0x08058848 | 4-item menu; item 1 → long cutscene → SETVAR var15=13 → LOAD scene 10 |
| 5 | 0x080589ca | Long cutscene → **SETVAR var15=13 @0x08058d4c → LOAD scene 10 @0x08058d50 (world map)** |
| 6 | 0x08058d52 | Placement/cutscene fragment, no exit (JMP loop) |
| 7 | 0x08058dfe | 5-item menu [1,2,3,4,13], no exit |

**Face SWITCH n=5 @0x08058173** (indexed by the byte at 0x03002c40):
targets [0x0805815a, 0x08058645, 0x08058632, 0x080581ac, 0x0805815a].
Sel 4 → 0x080581ac → SEL=VAR96 → SWITCH n=4 → target[3] → **LOAD scene 10
(world map)**. (Sel 2 → word-learn-ish CALL 0x080d0fb0; sel 3 → CALL 0x080d01c4
word-learn; sel 1/5 → main loop.)

### 2.2 tile SELs [verified by LZ77 decompression]

Base attr blob via CALL 0x080599c1 (op 0x07: src 0x08276ffc, dst 0x0201e2d0;
flag235==1/flag236==1 variant via CALL 0x080599cb, src 0x08277204). Both blobs
decompress to 4050 bytes and have the IDENTICAL SEL census (48-col geometry):

- **Feet SEL-1: row 35, cols 11–21** (11 cells) → RELOAD 20 (back to 2.20).
- **Feet SEL-6: row 14, cols 3–12** (10 cells) → placement, no exit.
- **Face SEL-1: row 37, cols 11–21** (11 cells) → face dispatch sel 1 → no-op.
- **No feet SEL-3, no row 46 in the base blob** (it covers only 42 rows at 48
  cols). The task's "SEL-3 row 46" is NOT in the base blob — it lives in the
  map rows 42–47, which the blob does not cover (inherited from the previous
  room's map in RAM, or a live-dump artifact). **Moot for navigation: SEL-3
  is a 4-item NPC menu, not an exit.**

**Flag235==1 extra patches** (the probe lineage has FLAG235=1, Oxnard
reunited — CALL 0x080599d5 in the flag235==1 branch, after CALL 0x080599cb):

- OP35 @0x080599d5: src 0x0827740c, dst map+1020, p1=8, p2=12, p3=96.
  Decompressed 44 u16: **feet SEL-5 (0x0405) at col 30, rows 10–20** (11
  cells; cols 31–32 = 0x0000, col 33 = 0xf000 wall).
- OP35 @0x080599e4: src 0x08277424, dst map+2420, p1=26, p2=2, p3=96.
  Decompressed 26 u16: **feet SEL-5 at row 25, cols 10–22** (13 cells);
  row 26 = 0xf000 wall.

So in the probe lineage, 2.2 has a feet **SEL-5** L-shaped strip (col 30 rows
10–20 + row 25 cols 10–22). SEL-5 → cutscene → world map. (In the
flag235==0/flag236==0 variant these patches are absent, so SEL-5 does not
exist there — another reason the flag235==1 lineage matters.)

### Live recipe 2.2 → 2.14 [verified handlers; tile trigger = walk-on]

1. In 2.2 (var125=2, var416=5), walk/step onto a **feet SEL-5 cell**:
   **(30, 15)** (mid-strip, col 30 rows 10–20) or **(16, 25)** (row 25 cols
   10–22). Use a pin/setpos, then pin OFF. The feet SWITCH should dispatch
   SEL-5 → handler 0x080589ca → cutscene (advance TEXTs with 2s X holds).
2. The cutscene ends with **SETVAR var15=13 → LOAD scene 10** (world map).
   (Note: var15=13 would route to 2.13 if the player pressed X on the world
   map as-is — do NOT press X yet.)
3. On the world map, one-shot **var15=14** (NEW filename) + set cursor
   var108=2 (Sunny Peak) if not already there, then **2s X-hold** → 2.14.
   (Established technique: keep_var15_14 + set_var108_2 + X.)
4. Verify: 2.14 main loop pc 0x08065C6C, var125=2.

**Alternatives (do not use):** SEL-1 row 35 → RELOAD 20 (back to 2.20, wrong
way). SEL-2 → RELOAD 3 (2.3, the strap room — useful only if fetching the
strap naturally, see §d). SEL-3/4/7 are menus; SEL-6 is placement. The face
sel-4 → world-map path exists in code but has no face SEL-4 tile in the base
blob, so it is not the reliable route.

---

## (b) SEL-7 (Panda) trigger in 2.14 at var125>=2 + reclist decode

### Record struct — VERIFIED (corrects the prior trace's failed dump)

A reclist is a **u32 pointer list**; each pointer targets a **16-byte record
struct**: ent u16, SEL u16, shape u16, beh u16, off_x s16, off_y s16, ext u16,
ext2 s16. The prior trace read the pointer list AS records, producing
garbage. Dereferencing the pointers decodes cleanly.

**Validation against the known-good default reclist 0x080674c0** (installed on
a fresh 2.14 entry at var125<2, var416∉{2,4}):

| Slot | ent | SEL | beh | off | Comment |
|------|-----|-----|-----|-----|---------|
| 0 | 16 | 5 | 2 | (8,8) | ent 16 = the (16,17) NPC, SEL-5 ✓ |
| 1 | 16 | 5 | 0 | (0,16) | ent 16, second behavior |
| 2–3 | 19 | 4 | 2/0 | (8,8)/(0,16) | ent 19 = (16,14), SEL-4 ✓ |
| 8–9 | 28 | 7 | 2/0 | (8,8)/(0,8) | ent 28 = Panda (16,17), SEL-7 ✓ |

The ent/SEL values match the live-known entities (ent 16 and ent 28 both at
(16,17); ent 19 at (16,14)) and the SEL→handler table (SEL-5→ent 16,
SEL-4→ent 19, SEL-7→ent 28). **Layout verified.**

### The three 2.14 reclists [verified]

**Dispatcher 0x080673a2** (callers: CALL @0x080670cf, CALL @0x080730d):
```
0x080673a2: BR var125>=2 -> 0x08067421
0x080673ac: OP35 (Patch B)
0x080673bb: BR var125>=2 -> 0x0806740e
0x080673c5: BR var416==2 -> 0x080673ec
0x080673cf: BR var416==4 -> 0x080673fb
0x080673d9: RECORDS recl_src=0x080674c0   (default)
0x080673eb: RET
0x08067421: OP35 ; RECORDS recl_src=0x080674e0 ; RET     (var125>=2)
0x0806740e: RECORDS recl_src=0x080674e0 ; RET             (var125>=2)
0x080673ec: OP35 (Patch A) ; RECORDS recl_src=0x080674d4 ; RET  (var416==2)
0x080673fb: RECORDS recl_src=0x080674d4 ; RET             (var416==4)
```

- **0x080674e0 (var125>=2):** slot 0: ent 28 SEL-7 beh 2 off (8,8); slot 1:
  ent 28 SEL-7 beh 0 off (0,8); slot 2: ent 255 (empty). **ONLY Panda.**
- **0x080674d4 (var416==2 or ==4):** ent 19 SEL-4 (beh 2/0) + ent 28 SEL-7
  (beh 2/0). **No ent 16** — confirms "reclist 0x080674d4 drops ent 16",
  and it ADDS Panda (SEL-7) to the records.
- **0x080674c0 (default):** ent 16 SEL-5 + ent 19 SEL-4 + ent 28 SEL-7.

### Why talking from (16,18) gave the generic menu after var125=1 [medium]

On a fresh entry at var125=0, all three NPCs are in the records, but ent 16
and ent 28 are STACKED at (16,17) — the NPC scan finds ent 16 first, so
talking from (16,18) dispatches SEL-5 (ent 16's chat), shadowing Panda.
After var125=1, the cutscene fragment installs RECORDS 0x080674d4 (no ent
16, Panda present) — but the live observation is that talking from (16,18)
then opens the GENERIC menu (pc 0x08065E4B), not SEL-7. The consistent
explanation is that a mid-visit RECORDS install does **not** re-place
entities: the entity array is built at room entry from the records, so ent
16's entity persists and ent 28's entity is not (re-)placed until the room
is reloaded. **Re-entry is required** for the new records to take effect.

### Live recipe — SEL-7 at var125>=2 [verified reclist; trigger = NPC talk]

1. Re-enter 2.14 at var125>=2 (via §a, or any entry). On entry the
   dispatcher installs **RECORDS 0x080674e0** → the entity array contains
   ONLY Panda (ent 28) at (16,17), with SEL-7. No ent 16 to shadow it.
2. Setpos Hamtaro to **(16,18), facing north (dir=1)**. (Do NOT use (16,15)
   — inside the NPC collision rect. (16,18) is the cell directly south of
   Panda at (16,17).)
3. Press/hold **X (2s)** → SEL-7 handler 0x08065f87 → menu pc 0x08065FA3+1
   (MENU @0x08065F9F). Verify pc/mode bit3=1 before navigating. If the
   generic menu (pc 0x08065E4B) opens instead, Panda is not dispatching —
   close with B and report (do not force it).
4. SEL-7 has **no feet tile in any map variant** [verified — Patch A, Patch B,
   and the var125>=2 patch (src 0x082ae7fc) have zero feet SEL tiles; the
   base map has none either]. Talking is the only mechanism.

---

## (c) var125=3 step [verified]

**SEL-7 handler 0x08065f87** (raw bytes `2d 12 00 10 | 30 00 7d 00 02 00
9e 5f 06 08 | 22 20 75 06 08 c4 5f 06 08 | 1e ee 9e 4a 08 | 24 04 ...`):
```
0x08065f87: SETVAR var18=16
0x08065f8b: BR var125==2 -> 0x08065f9e      (op 0x30; skips the predicate)
0x08065f95: op 0x22 (predicate, target 0x08065fc4)
0x08065f9e: CALL 0x084a9eee
0x08065f9f: MENU count=4 items=[1,2,3,4] items@0x084aab26 pred@0x084aab54 (all TRUE)
0x08065fa9: SWITCH n=4 targets=[0x080660f6, 0x080661a7, 0x08066229, 0x080662fc]
```

At var125==2 the BR jumps straight to the menu — the op 0x22 predicate is
skipped, so the menu opens regardless of boards/strap.

**Menu pick:** item 1 = **Hamha** (word 1). It is the default/highlighted row
(cursor_row=0), so **press X (2s hold) with NO Down presses**. Item 2 →
0x080661a7 (dialogue), item 3 → 0x08066229 (dialogue), item 4 → 0x080662fc
(dialogue) — none touches var125.

**Item-1 handler 0x080660f6:**
```
0x080660f6: CALL 0x084ad5f5
0x080660fb: BR var125>=7 -> 0x08066108
0x08066108: NATIVE 0x080187e5 ; CALL 0x084ac149
0x08066113: CALL lesson sub 0x080669a8      (sole caller, re-verified)
0x08066118: BR var125>=7 -> 0x08066140 ; else op 0x10/op 0x0f/op 0x3e ; JMP main loop
0x08066140: op 0x10 ; JMP main loop
```

**Lesson sub 0x080669a8, var125==2 path** (JNE var125==2 @0x080669d8 passes
→ fall through): TEXTs 0x08476c25/0x08476d40/0x08476e50 (the "not ready"
dialogue — "not ready" because the bridge is not yet repaired) → **SETVAR
var125=3 @0x08066a08** → RET → main loop.

**Verification:** after pc returns to the main loop (0x08065C6C), fresh read
should show **var125=3**. (At var125==2 the lesson sub does NOT teach
anything — it only advances var125 2→3.)

---

## (d) Predicate + clear sub at var125==3 — BOARD-ONLY VERDICT

### The clear sub, byte-exact [verified — CORRECTS the lever retrace]

Raw bytes of 0x08066c07 (`33 00 a6 00 18 6c 06 08 46 a6 00 00 23 14 75 06 08
33 00 a7 00 29 6c 06 08 46 a7 00 00 23 14 75 06 08 33 00 a8 00 3a 6c 06 08 46
a8 00 00 23 14 75 06 08 33 00 a5 00 4e 6c 06 08 46 a5 00 00 46 d8 01 01 46 d3
02 01 1e 17 c9 4a 08 1f`):

```
0x08066c07: BRFLAG flag166 sense=0 -> 0x08066c18   (flag166==0 → skip)
0x08066c0f: FLAG166=0
0x08066c13: op 0x23
0x08066c18: BRFLAG flag167 sense=0 -> 0x08066c29   (flag167==0 → skip)
0x08066c20: FLAG167=0
0x08066c24: op 0x23
0x08066c29: BRFLAG flag168 sense=0 -> 0x08066c3a   (flag168==0 → skip)
0x08066c31: FLAG168=0
0x08066c35: op 0x23
0x08066c3a: BRFLAG flag165 sense=0 -> 0x08066c4e   (flag165==0 → SKIP TO 0x08066c4e)
0x08066c42: FLAG165=0
0x08066c46: FLAG472=1
0x08066c4a: FLAG723=1
0x08066c4e: CALL 0x084ac917
0x08066c53: RET
```

**The three board flags (166/167/168) are zeroed unconditionally** (each
guarded only by its own "if set, clear"). But **FLAG165=0, FLAG472=1, and
FLAG723=1 are all inside the BRFLAG flag165 guard** at 0x08066c3a: if the
strap (FLAG165) is NOT set, execution jumps to 0x08066c4e and skips all
three writes.

**The lever retrace's §2 table was WRONG/misleading here:** it listed
"FLAG166=0 @0x08066c0f, FLAG167=0 @0x08066c20, FLAG168=0 @0x08066c31,
FLAG165=0 @0x08066c42, FLAG472=1 @0x08066c46, FLAG723=1 @0x08066c4a" as a
flat sequence, without noting that the last three are gated on FLAG165. The
var125=2 trace's warning was CORRECT.

### FLAG472 census [verified — whole-ROM raw scan for `46 d8 01`]

Exactly **TWO** FLAG472=1 writers in the ROM, no others:

| Address | Context |
|---------|---------|
| 0x0805a2c9 | 2.3 Gogo/strap chain — sets FLAG165=1 AND FLAG472=1 together |
| 0x08066c46 | Clear sub (gated on FLAG165, see above) |

There is **no FLAG472=0 writer anywhere** — FLAG472 is never cleared once
set. (FLAG472=1 @0x0805a2c9 is the "strap acquisition" site the summary
attributes to 0x0805a2c5; the FLAG write itself is at 0x0805a2c9.)

### Verdict for board-only (FLAG167=1, FLAG165=0) [verified]

**The give sub consumes the board and sets NOTHING.** Triggering SEL-7 at
var125==3 with only FLAG167=1 runs the give sub (predicate ACCEPTS, since
FLAG167 is in the OR) → clear sub zeroes FLAG167 → FLAG472 stays 0,
FLAG723 stays 0 → the 2.8 gate (FLAG472==1 AND FLAG165==0) can never fire
→ **var125=7 is unreachable → the Hamtast lesson is unreachable in this
lineage as-is.**

**The probe lineage MUST obtain the strap (FLAG165=1) before the var125==3
give step.** Two ways:
- **(A) Natural:** the 2.3 Gogo chain (2.2 SEL-2 → RELOAD 3 → 2.3) sets
  FLAG165=1 AND FLAG472=1 @0x0805a2c9. Then the give (clear sub) zeroes
  FLAG165 (FLAG472 stays 1 — it is never cleared), and the 2.8 gate fires.
  (This is the intended route: strap + boards → give → minecart.)
- **(B) One-shot injection (established technique):** set FLAG165=1 (and
  ideally FLAG166=1, FLAG168=1 for the full board set) before triggering
  SEL-7 at var125==3. The clear sub then zeroes all four and sets FLAG472=1
  + FLAG723=1. **Do NOT trigger SEL-7 at var125==3 until FLAG165=1 is
  confirmed by a fresh read — otherwise the single board (FLAG167) is
  consumed for nothing and the lineage loses its only board.**
- **(C) Shortcut (verification-only, skips the give):** one-shot FLAG472=1
  directly, then minecart to 2.8. This verifies the 2.8 gate + lesson but
  does NOT verify the give/clear-sub mechanic. Prefer (A)/(B) for a faithful
  verification.

**Second FLAG723 path (does not help board-only) [verified]:** the 2.14 entry
helper 0x08066dfa, var125>=2 path @0x08066e2c:
```
0x08066e2c: BRFLAG flag472 sense=0 -> 0x08066e45  (FLAG472==0 → skip)
0x08066e34: BRFLAG flag165 sense=1 -> 0x08066e45  (FLAG165==1 → skip)
0x08066e3c: FLAG723=1
```
On re-entry at var125>=2, FLAG723=1 is set iff FLAG472==1 AND FLAG165==0.
Still requires FLAG472==1, so it cannot rescue a board-only lineage.

### Give sub 0x08066b19 (for completeness) [verified]

```
0x08066b19: CALL 0x084ac917 ; op 0x3b ; CALL 0x084b3fe5
0x08066b26: BRFLAG flag165 sense=1 -> 0x08066b68   (strap path)
0x08066b2e: BR var125==5 -> 0x08066b50
0x08066b38: TEXT 0x084770e8 ; op 0x19 ; CALL 0x08066c9f
0x08066b46: CALL clear sub 0x08066c07 ; JMP 0x08066ba1
```
Four clear-sub call sites in the fragment (0x08066b46, 0x08066b5e, 0x08066b7f,
0x08066b9c per the lever retrace). The item @0x08067522 predicate (FLAG166
OR FLAG167 OR FLAG168) selects the "Now I can make some repairs" strap
dialogue (TEXT 0x084772a0) over the plain "Thank you kindly" (0x08477274).

### SEL-7 handler predicate (recap) [verified]

Op 0x22 @0x08065f95, item @0x08067520: **FLAG165 OR FLAG166 OR FLAG167 OR
FLAG168** (ARM-decoded in the lever retrace). At var125==3 with any board or
the strap → ACCEPT → CALL give sub 0x08066b19 → JMP main loop (no menu).
At var125==3 with NOTHING → REJECT → menu opens (and item 1 → lesson sub →
"not ready", no var125 change). At var125==7 (after the minecart, all four
flags zeroed) → REJECT → menu opens with var125==7 (§f).

---

## (e) Minecart to 2.8 → var125=7

### The minecart is in 2/7 [verified]

Command-aligned RELOAD 8 (op 0x0d 0x08) census in the scene-2 script region
(0x08057000–0x0806e000): exactly **4** sites — 0x0805715a, 0x0805def7,
0x08060566, 0x08067d28. Reachability by room entry (DFS):

| RELOAD 8 site | Reached from | Handler |
|---------------|--------------|---------|
| 0x0805def7 | **2/7** (entry 0x0805db90) | Feet SEL-1 + hold Up → minecart → RELOAD 8 |
| 0x08067d28 | **2/16** (entry 0x08067a1c) | Cutscene tail: SETVAR var40=16 → RELOAD 8 |
| 0x08060566 | (not reached from 2/8's entry DFS; in 2/8's handler region) | 2/8-internal, not an entry route |
| 0x0805715a | (2/0's region) | Not a Sunny Peak travel route |

**2.14 and 2.15 have NO RELOAD 8 anywhere in their reachable code** (DFS
from both entries). The minecart to 2.8 is NOT from 2.14/2.15 directly.

### 2/7 structure [verified]

Entry 0x0805db90 (scene table), main loop 0x0805db9f (OP05, PLAYERLOOP, OP41
→ VAR96; BR var96==4 → face dispatch 0x0805dc0b; BR var96==2 → 0x0805de74;
BR var96==3 → 0x0805de5a; else feet SWITCH n=8 @0x0805dbc7).

**Feet SWITCH n=8 @0x0805dbc7** — all three mapped handlers are
direction-gated (NATIVE 0x080498f5 + BRFLAG direction + BRFLAG flag6/A → menu
0x0805de8e):

| SEL | Handler | Direction | Destination |
|-----|---------|-----------|-------------|
| 1 | 0x0805deb4 | **Up (flag12)** → 0x0805dece | **RELOAD 8 (2.8) — the minecart DOWN** |
| 2 | 0x0805def9 | Down (flag13) → 0x0805df13 | RELOAD 6 (2.6) |
| 3 | 0x0805df4c | Left (flag11) → 0x0805df66 | RELOAD 4 (2.4) |

**SEL-1 handler, full path to 2.8:**
```
0x0805deb4: NATIVE 0x080498f5
0x0805deb9: BRFLAG flag12 sense=1 -> 0x0805dece   (Up held)
0x0805dec1: BRFLAG flag6 sense=1 -> 0x0805de8e    (A → menu)
0x0805dec9: JMP main loop
0x0805dece: op 0x3b ; CALL 0x084aba08
0x0805ded6: SETWORDVAR var34=96 ; SETWORDVAR var35=48
0x0805dee0: op 0xb ; op 0xb ; op 0x3b ; CALL 0x084aa220
0x0805def0: NATIVE 0x0804a869
0x0805def7: RELOAD 8
```
(var34=96, var35=48 is the arrival position in 2.8: pixel (96,48) = cell
(12,6).)

### Reaching 2/7 [verified]

From the world map: **var15=7 + X** (var15 router; var15=7→2/7 proven live
per prior work; var108=2 Sunny Peak cursor). So the full route is:
2.14 → world map (§a or one-shot load_wm) → var15=7 + X → 2/7.

### Minecart boarding trigger — OPEN [medium]

2/7's base attr blob (op 0x07 @0x0805eb31: src 0x08291808, dst 0x0201e2d0;
48×26, 1248 u16) census:
- **Feet SEL-3: col 2, rows 9–20 and 22** (13 cells) → Left → RELOAD 4.
- **Feet SEL-2: (23,24)** (1 cell) → Down → RELOAD 6.
- **NO feet SEL-1 tile.** No OP35 attr patch in 2/7's flow (raw scan
  0x0805d800–0x0805f000 for dst 0x0201e2d0: none). No face SEL-1 tile
  (face census: only SEL-0). 2/7's RECORDS ops have recl_src=0x0 (room
  initializer, no record list installed here).

So the minecart (SEL-1) trigger is **not a base-blob walk-on feet tile**. It
is most likely an **NPC/entity interaction** (the minecart as an interactable
object — face it + A, which can set SEL=1 via the NPC scan; the handler's
flag6/A → menu branch is consistent with an interactable) or an
inherited/OP35 tile not found statically. **Live probe:** in 2/7, find the
minecart visually, then try (a) stand adjacent facing it + X (2s hold), and
(b) stand on/against it + hold **Up (I)** 2s. The handler requires flag12
(Up) held to take the RELOAD 8 branch, so holding Up is part of the trigger
in any case. Report which method fires (pc → 0x0805dece → RELOAD 8).

### 2/16 — alternate RELOAD 8 [verified, likely not the minecart]

Entry 0x08067a1c is a **cutscene-only room** (no main loop): a chain of CALLs
then `JMP 0x08067d24 → SETVAR var40=16 → RELOAD 8 @0x08067d28`. It is a
scripted transition that ends in 2.8 (var40=16 marks the transit state). It
is probably entered from a story cutscene, not by walking — do not use it as
the minecart route unless the 2/7 trigger fails entirely.

### The 2.8 entry gate → var125=7 [verified, re-decoded]

2.8 entry 0x0805ec20 (scene table); setup 0x0805f6d9 (CALL 0x0805f302, CALL
gate 0x08066c54, RET) is reachable from 2.8's entry (DFS follow_calls=True
confirms 0x0805f6d9, 0x0805f302, 0x08066c54 all reached). The gate has
exactly ONE caller (CALL @0x0805f6de).

```
0x08066c54: NATIVE 0x08020769 (JNE)
0x08066c62: BRFLAG flag472 sense=0 -> 0x08066c9e   (FLAG472==0 → exit, no var125 change)
0x08066c6a: BRFLAG flag165 sense=1 -> 0x08066c9e   (FLAG165==1 → exit)
0x08066c72: CALL 0x084b1c32
0x08066c77: TEXT 0x08477219 ("You hear Panda's voice calling from far away…")
0x08066c7d: NATIVE 0x08018835
0x08066c82: TEXT 0x08477447 ("[Heyhoo]… The bridge repairs… are complete…")
0x08066c88: SETVAR var125=7
0x08066c8c: op 0x19 ; op 0x10 ; op 0x10 ; op 0x2
0x08066c9e: RET
```

**Gate fires iff FLAG472==1 AND FLAG165==0.** Advance the two TEXTs with 2s
X holds; after the gate returns, verify var125=7 by fresh read (pc in the
2.8 main loop 0x0805ec2a).

### Return 2.8 → 2.14 [verified exits]

2.8's exits (DFS from entry 0x0805ec20): feet SEL-5 → RELOAD 9 (2.9), feet
SEL-6 → RELOAD 7 (2.7), face dispatch → **LOAD scene 10 (world map)**
(@0x0805ecd2, @0x0805f24b), LOAD scene 2 (@0x0805ecb8). **Recommended
return: 2.8 → world map (LOAD scene 10) → one-shot var15=14 + var108=2 + X
→ 2.14.** (2.8→2.7 via SEL-6 is possible, but 2.7 has no direct route to
2.14 — its exits are Up→2.8, Down→2.6, Left→2.4 — so the world-map return
is the clean one. 2.8's SEL-14 is the rust-remover shop, not an exit.)

---

## (f) Lesson at var125==7 → FLAG137=1, var125=8 [verified]

### Reaching the menu at var125==7

After the minecart trip, re-enter 2.14 at var125==7 (world map → var15=14 +
X; the dispatcher installs RECORDS 0x080674e0, Panda only). Talk to Panda
from (16,18) facing north + X → SEL-7 handler 0x08065f87:
- BR var125==2 NOT taken (var125==7).
- Op 0x22 predicate (FLAG165 OR FLAG166 OR FLAG167 OR FLAG168): all four
  flags are 0 after the clear sub → **REJECTS** → fall through to the menu
  @0x08065f9f (same 4-item menu [1,2,3,4], all predicates TRUE).
- **The menu opens with var125==7.** This is the step the original "menu
  needs var125==2" reading missed (the op 0x22 is a predicate-gated jump,
  not an unconditional branch).

### Menu pick

Item 1 = **Hamha** (word 1), the default row — **press X (2s hold) with NO
Down presses**. (Same pick as §c, but now var125==7 so the lesson branch
runs instead of the "not ready" path.)

### Lesson branch 0x08066a74 — full decode [verified]

```
0x08066a74: TEXT 0x08477348 ("Hey! Check it out! I'm all finished with the bridge repairs!")
0x08066a7a: TEXT 0x084773b4
0x08066a80: TEXT 0x084773c4
0x08066a86: op 0x19
0x08066a89: BRFLAG flag137 sense=1 -> 0x08066ae2   (FLAG137==1 → skip the learn)
0x08066a91: CALL 0x084aadf7
0x08066a96: NATIVE 0x0804cef5
0x08066a9b: FLAG233=1
0x08066a9f: SETVAR var118=67
0x08066aa3: op 0xb
0x08066aa7: CALL 0x080d01c4        (word-learn routine; flag = var118+70 = 137)
0x08066aac: FLAG234=1
0x08066ab0: CALL 0x08066ecd
0x08066ab5: FLAG233=0
0x08066ab9: CALL 0x084aae46
0x08066abe: OP06 ; OP06
0x08066ad0: CALL 0x084b1c32
0x08066ad5: SETVAR var9=67
0x08066ad9: TEXT 0x0846c67d
0x08066adf: op 0x19
0x08066ae2: CALL 0x084b3fe5
0x08066ae7: TEXT 0x084773eb
0x08066aed: op 0x19 ; op 0x10
0x08066af6: SETVAR var125=8
0x08066afa: RET
```

**FLAG137=1 is set by CALL 0x080d01c4** (the shared word-learn routine) with
var118=67 (learn flag = word_id + 70 = 67 + 70 = 137, per the word-lesson
audit). The BRFLAG flag137 skip means the learn runs only if FLAG137==0 —
which is exactly the probe lineage's state (FLAG137 cleared). Then
**SETVAR var125=8 @0x08066af6** and RET. Post-lesson, the item-1 handler
takes BR var125>=7 → 0x08066140 (op 0x10, JMP main loop).

### Verification reads [verified routine]

After pc returns to the 2.14 main loop (0x08065C6C), fresh reads (NEW
filenames) should show:
- **FLAG137=1** (Hamtast learned — the live proof; also learned_count +1 if
  the lineage's count was tracked from 85).
- **var125=8**.
- FLAG165/166/167/168 all 0, FLAG472=1, FLAG723=1 (from the give + re-entry).
- var416: whatever the entry helper left (var416 is reset per entry; not a
  lesson marker).

**Do NOT save (Shift+F4) during the probe.** Restore QS4
(wild-619-mightt-learned, md5 b9056990) by F4-load when done, and verify
FLAG109=1, learned_count=86.

---

## (g) Open questions [labelled]

1. **Minecart (SEL-1) boarding trigger in 2/7 [open, medium].** The SEL-1
   handler (Up → RELOAD 8) is verified, but there is NO feet SEL-1 tile in
   2/7's base attr blob (48×26; only feet SEL-3 col 2 and feet SEL-2
   (23,24)), no OP35 attr patch, and no face SEL-1 tile. The trigger is
   most likely the minecart entity (face + A, which can set SEL=1 via the
   NPC scan) or an inherited tile. Live probe: find the minecart visually
   in 2/7; try facing + X, then standing on/against it + holding Up (I).
   The handler requires flag12 (Up) held, so Up is part of the trigger
   either way.
2. **2.2 feet SEL-3 tile, "row 46" [open, low — moot].** Not in the base
   attr blob (only 42 rows at 48 cols). It must live in the inherited map
   rows 42–47 or be a live-dump artifact. Moot for navigation: SEL-3 is a
   4-item NPC menu, not an exit.
3. **2.2 face sel-4 tile (world-map exit) [open, low].** The face-dispatch
   path to LOAD scene 10 exists in code, but there is no face SEL-4 tile in
   the base blob (only face SEL-1, row 37). The feet SEL-5 route (§a) is
   the reliable 2.2→world-map path; the face path may be NPC-triggered.
4. **Mid-visit RECORDS effect [open, medium].** The var125=1 fragment
   installs RECORDS 0x080674d4 (Panda, no ent 16) mid-visit, yet talking
   from (16,18) afterwards opened the generic menu, not SEL-7. The
   reclist decode (§b) is consistent with "records take effect on re-entry
   only" (entity array built at entry), but the engine behavior is inferred
   from one live observation, not proven statically. The §b recipe uses
   re-entry, which is safe either way.
5. **op 0x3c exact condition [open, low — carried over].** The op 0x3c waits
   (e.g. in the 0x08066832 chain and the SEL-6/SEL-10 handlers) are "wait
   for animation/condition" loops whose exact condition (entity-16 state /
   anim) is undecoded. It does not affect any var125 outcome here.
6. **2/16's role [open, low].** A cutscene-only room ending in SETVAR
   var40=16 → RELOAD 8. Probably a scripted transition (not the minecart).
   If the 2/7 minecart trigger cannot be found live, check which room
   RELOADs 16 and whether 2/16 is the minecart ride itself.
7. **var416 value after the 2.20→2.2→2.14 hops [open, low].** The entry
   helper resets var416 per 2.14 entry (var416=0 at var125==0; var416=4 path
   at var125==1; var125>=2 takes the 0x08066e2c FLAG723 path). var416 does
   not gate SEL-7, so it does not affect §§c/f — but a fresh var416 read
   on each 2.14 entry is good hygiene for the probe log.

## Appendix — var125 state machine (2.14), completed [verified]

| var125 | Trigger | Handler / fragment | Result |
|--------|---------|--------------------|--------|
| 0 | Feet SEL-6/9/10 (Patch A) | Shared fragment 0x08065fec → CALL 0x08066781 | var125=1; Patch B; var416=3→4; thank-you TEXT 0x08476b58 |
| 1 | SEL-4 (ent 19) menu item 5 Pakapaka | 0x08066355 → JMP 0x08066832 → chain → 0x08066980 | **var125=2; var416=5; RELOAD 20** |
| 2 | SEL-7 (Panda) menu item 1 Hamha | Lesson sub 0x080669a8 (JNE var125==2 passes) | **var125=3** |
| 3 | SEL-7, predicate ACCEPTS (has boards/strap) | Give sub 0x08066b19 → clear sub 0x08066c07 | Flags 165–168 zeroed; **FLAG472=1 + FLAG723=1 iff strap (FLAG165) was set** |
| 3 | SEL-7, predicate REJECTS | Menu → item 1 → lesson sub | "Not ready" dialogue; var125 unchanged |
| 3→7 | Minecart: 2/7 SEL-1 + Up → RELOAD 8 → 2.8 entry gate 0x08066c54 | FLAG472==1 AND FLAG165==0 | **var125=7 @0x08066c88** |
| 7 | SEL-7 menu item 1 Hamha (predicate REJECTS) | Lesson sub var125==7 branch 0x08066a74 | **FLAG137=1 (Hamtast learned); var125=8** |
| 5, 6 | No writer (dead code) | Tested @0x08066b2e (var125==5 branch in give sub) | — |

**Full live route (probe lineage, once the strap is obtained):**
2.2 → feet SEL-5 (30,15) or (16,25) → world map → var15=14 + X → 2.14 →
SEL-7 (16,18) North + X → Hamha (no Down) → var125=3 → SEL-7 again →
give (clear sub; FLAG472=1, FLAG723=1) → world map → var15=7 + X → 2/7 →
minecart (SEL-1 + hold Up) → 2.8 → var125=7 (gate TEXTs) → world map →
var15=14 + X → 2.14 → SEL-7 (16,18) North + X → Hamha (no Down) →
**FLAG137=1, var125=8.**

**Scripts used (this trace):** `~/workspace/hamtaro/v28_a.py` … `v28_2c.py`
(24 probe scripts; `g11_lib.linear`/`dfs` + raw-byte scans +
`g10_common.lz77`). No emulator, ROM, or repo touched.
