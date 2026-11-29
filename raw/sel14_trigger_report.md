# 2.9 sel-14 (Oilcan shop) trigger — static trace

**Date:** 2026-11-05 ~03:55 EST. **Scope:** static only (read-only; emulator,
savestates, RAM log, repo untouched).
**Scripts:** `~/workspace/hamtaro/s14_a.py` … `s14_o.py`. **Builds on:**
`pocket_to_2_10_report.md` (p210), `var96_writer_report.md` (v96),
`digdig_intercept_report.md` (dig), `sel2_2.13_to_2.14_report.md` (s213),
`shopboy_native_report.md` (sboyn), `sel9_fire_report.md` (sf),
`empty_box_2.9_report.md` (eb).

---

## 0. Headline — the sel-14 trigger IS pinned, but it is gated on FLAG127

**The Oilcan shop trigger is a 3-tile Tile-A patch at map row 10, cols 22–24
in 2.9, installed only when FLAG127==1 on entry with var416=2.** The patch
(blob `0x08299788`, installed by op `0x35` at `0x08061415`) also installs
sel-15 perimeter tiles and is accompanied by the shopkeeper NPC (ent 16,
origin px (168,32), feet tile ~(23,7)) and by FLAG724=1, which is the
marker that the patch is installed. **FLAG127 has zero script writes in the
whole ROM (verified by census in this trace) and is 0 live, so the shop does
not exist in the current live game.** No base attribute-map variant contains
a sel-14 tile, and no record-table variant contains a sel-14 record — the
patch is the only sel-14 trigger in the ROM. The route therefore depends
entirely on the parallel FLAG127 native-writer trace: if FLAG127 cannot be
set, the Oilcan cannot be bought in 2.9, and the cart route (candidate 2 in
v96 §8) is closed.

The two preconditions for the conditional route are now precisely known:
**(a)** FLAG127==1 at 2.9 entry (var416=2) — native writer unknown, pending;
**(b)** the sel-9 1-byte fix (open decision (a), NOT applied).

---

## 1. The 0x14 map table — decoded, and it is NOT the attribute map

### 1.1 Correction to the task premise

The task asked to decode the `0x14` map-ID→blob table (`0x084b9924` / loader
`0x08001c38`, two-level table `0x084b996c`) to find which attribute-map blob
2.9 loads per var416. **Op `0x14` does not install the attribute/selector
map.** The tile selector reads the attribute map at RAM `0x0201e2d0`, which
is installed by **op `0x35`** (handler `0x08003690`, disassembled §1.3).
Op `0x14` installs background/graphics layers (tilesets) through the
two-level table. The per-var416 attribute maps are the `0x35` blobs in the
`0x08061305` branches (§2), not the `0x14` map IDs. The `0x14` IDs are
recorded here for completeness (§1.4) because they are part of the same
setup code, but they do not select the trigger tiles.

### 1.2 The 0x14 handler and loader (disassembled, `s14_e.py`, `s14_n.py`)

Op `0x14` (9 bytes: opcode + 8 operands; handler `0x08001f54`) copies its 8
operand bytes to scratch `0x030005e8` and calls `0x0800a4a0`. The map loader
`0x08001c38` (called from the `0x14` machinery) resolves a **layer object**
by a two-level lookup, then configures it with the map ID:

```
operands (8 bytes, after opcode): [layer u16][u16][u16][mapID u16]
  r5 = layer (u16 operand[0]); r6 = operand[2] low byte; r7 = operand[2] u16;
  sb = operand[4] u16; r8 = mapID (u16 operand[6])
  idx1 = u16 at [0x084b996c + layer*8 + 4]     ; low u16 of table-1 entry's dims word
  obj  = u32 at [0x084b9924 + idx1*12]          ; table-2 12-byte entry's first word
  0x080e5108(obj, mapID)                        ; load the map blob for mapID into obj
  0x080e5130(obj, r7, sb)                       ; layer params
  0x080e5198(obj, r7, layer)                    ; layer index
  0x080e520c(obj, r7, r6)                       ; flags byte
```

- **Table 1** at `0x084b996c`: 8-byte entries `[ROM ptr u32][dims u32]`,
  indexed by **layer** (not map ID). Entries: layer 0 → (`0x084ba43c`, 0),
  layer 1 → (`0x08634a7c`, `0x00040004`), layer 2 → (`0x08634b94`,
  `0x00030003`), layer 3 → (`0x08634c70`, `0x00040004`), layer 4 →
  (`0x08634ca8`, `0x00040004`), layer 5 → (`0x08634ce0`, `0x00040004`), …
  (The `0x08634xxx` blobs are NOT LZ77 — `p210_k.py` already failed to
  decompress `0x08634b94` (first byte `0x01`); they are small tileset/palette
  data, not attribute maps.)
- **Table 2** at `0x084b9924`: 12-byte entries `[RAM ptr A][RAM ptr B][flags]`,
  indexed by table-1's dims low u16. Entries: 0 → (`0x03004e50`,
  `0x03001188`, 8), 1 → (`0x03005020`, `0x03001408`, 8), 2 → (`0x03005060`,
  `0x03001688`, 5), 3 → (`0x030050f0`, `0x03001818`, 2), 4 → (`0x030050a0`,
  `0x030018b8`, `0x00010002`), 5 → (`0x03004e10`, `0x03001958`, 2), …
  (Note: table 2's entry 6 starts at `0x084b996c`, i.e. the two tables
  overlap in memory — table 1 is entries 6+ of table 2 reinterpreted at
  stride 8. The loader uses them exactly as written above.)
- The **map ID** is passed to `0x080e5108` as the second argument; the
  map-ID→blob resolution happens inside that native (not decoded here) —
  the tables map **layer → layer object**, not map ID → blob.

### 1.3 Op 0x35 semantics — confirmed by handler disassembly (`s14_k.py`)

Op `0x35` (15 bytes: opcode + 14 operands; handler `0x08003690`):

```
operands: [src ptr u32][dst ptr u32][p1 u16][p2 u16][p3 u16]
  1. LZ77-decompress src into a temp buffer (via 0x080e5614).
  2. Copy loop, p2 times: copy p1/2 u16s from the temp buffer to dst,
     then dst += p3, src += p1.
```

So **p1 = bytes per row (source row width = copied row width), p2 = number
of rows, p3 = destination stride in bytes**. For the big attribute maps:
p1=96, p2=40, p3=96 → **the installed attribute map is 48 cols × 40 rows**
(96 bytes/row), and the decompressed blob's last 8 rows (768 bytes of the
4608-byte stream) are **not** copied. Earlier decodes that assumed 48 rows
were harmless (all selectors found were in rows 0–23), but 40 is the
installed height. For the sel-14 patch: p1=18, p2=9, p3=96 → a **9×9-tile
patch** copied row-by-row into the attribute map.

### 1.4 The 0x14 map IDs installed by 2.9 per var416 (`s14_a.py`, `s14_d.py`)

The map-select (`0x080611a1`) installs layer 2 = map `0x16` and layer 3 =
map `0x17` unconditionally. The `0x08061305` branches then install layers
0/1 per var416:

| var416 | layer 0 map | layer 1 map | 0x35 attribute blob (§2) |
|---|---|---|---|
| 1 | `0x18` | `0x1c` | `0x08298e78` |
| 2 | `0x1a` | `0x1f` | `0x082989c4` (+ FLAG127 patch) |
| 7 | `0x19` | `0x1d` | `0x082990c4` / `0x08299304` / `0x08299548` |
| other (3 live) | `0x1a` | `0x1e` | `0x08298764` |

(There is no third `0x14` map for var416=7 — the var416=7 map is selected
by FLAG688/VAR110 through the `0x35` paths, not by a third `0x14` ID.)

---

## 2. The attribute-map variants — full selector census (deliverable 2)

### 2.1 How the variant is chosen (`s14_a.py`, `s14_b.py`, `s14_d.py`)

The 2.9 map-select (`0x080611a1`) installs `0x14` maps `0x16`/`0x17`, then:
- FLAG234==1 → skip (post-reunion only).
- VAR40==10 → var416=7 branch (`0x08061214`).
- VAR40==12 → var416=2 branch (`0x08061262`).
- else → var416=1 (`0x080611ed`).

Each branch CALLs `0x08060faf` (VAR110 dispatch → op `0x20` interaction
init) and then a setup routine: var416=1 → `0x0806034d`; var416=2 and
var416=7 → `0x08060441`. (Correction to the parent summary: **var416=2
also calls `0x08060441`, not `0x0806034d`** — only var416=1 uses
`0x0806034d`. The two routines differ only in the operand to native
`0x080172e9` (03 vs 02) and in WORDVAR[34]/[35] (200/63 vs 96/24).)
Both routines CALL `0x08061305`, the shared map setup, which branches on
VAR416:

```
0x08061305: VAR416==2 -> 0x0806135b ; ==1 -> 0x0806143e ; ==7 -> 0x08061475
            else (incl. 3) -> fall-through 0x08061324
```

Each branch installs two `0x14` maps (§1.4) and one `0x35` attribute blob,
then sets FLAG724 and checks FLAG234. **Only the var416=2 branch has a
FLAG127 sub-branch** (see §2.3).

### 2.2 Full selector census of every installed map (`s14_f.py`, `s14_l.py`)

Decoded at stride 48, rows 0–39 only (the installed height, §1.3). Tile A
(`0x0400`, feet tile) vs Tile B (`0x0800`, feet + facing lookahead) per the
established selector rules.

| Variant (blob) | Selectors present (rows < 40) |
|---|---|
| var416=1 (`0x08298e78`) | B3 (rows 0–19, cols 44–46), **B7 (rows 0–19, cols 31–33)** |
| var416=2 (`0x082989c4`) | B3 (rows 0–19, col 46), B4 (rows 0–19, col 31), B5 (row 21, cols 3–28), **B9 (row 3, cols 12–16)** |
| var416=other/3 (`0x08298764`) | B3 (rows 0–19, cols 44–46), B4 (rows 0–19, cols 31–33), B5 (row 21, cols 3–10 + rows 21–23, cols 11–17), **B6 (row 3, cols 11–17)** |
| var416=7 default, VAR110≠1, FLAG688=0 (`0x082990c4`) | B5 only (rows 21–23, cols 0–29) — **no sel-8, no sel-9** |
| var416=7 FLAG688=1 (`0x08299304`) | B5 (row 21, cols 0–29), **B8 (row 3, cols 12–16)** |
| var416=7 VAR110==1 (`0x08299548`) | B5 (row 21, cols 0–29), **A12 (row 7, cols 12–16)** |
| unreferenced (`0x08298c1c`) | B3, B4, B5, **B9 (row 3, cols 11–17)** |

**No base variant contains a sel-14 tile (or sel-10/11/13/15).** In
particular the var416=2 map (the live state's map) has only sel-3/4/5/9.

### 2.3 The sel-14 patch — the only sel-14 trigger in the ROM

Inside the **var416=2 branch only** (`0x0806135b`, `s14_d.py`/`s14_g.py`/
`s14_h.py`):

```
0x0806135b: 0x14 layer 0 map 0x1a ; 0x14 layer 1 map 0x1f
0x0806136d: op 0x0f place ent 29
0x0806137b: op 0x35 blob 0x082989c4 -> 0x0201e2d0 (base map)
0x0806138a: FLAG[250]==1 -> 0x080613a0
0x08061392: op 0x0f place ent 27
0x080613a0: FLAG[127]==1 -> 0x080613be
0x080613a8: FLAG[724]=0 ; FLAG[234]==1 check ; sound ; return        (FLAG127==0 path)
0x080613be: FLAG[127]==0 -> 0x0806143d                                 (re-check; ==0 skips)
0x080613c6: op 0x35 blob 0x082aa4a0 -> VRAM 0x06012800 (shop graphics)
0x080613d5: FLAG[707]==1 -> 0x080613f0
0x080613dd: op 0x0f place ent 16, anim 0x086acc70                      (shopkeeper)
0x080613eb: JUMP 0x0806140c
0x080613f0: op 0x0f place ent 16, anim 0x086ad054 ; op 0x0f place ent 17 (FLAG707 path)
0x0806140c: op 0x06 (load 0x0822c5c8)
0x08061415: op 0x35 blob 0x08299788 -> 0x0201e4d6, params (18, 9, 96)  (SEL-14 PATCH)
0x08061424: FLAG[724]=1
0x08061428: FLAG[234]==1 check ; sound ; JUMP 0x0806143d
```

- **Patch geometry** (`s14_l.py`): dst `0x0201e4d6` − base `0x0201e2d0` =
  518 bytes = 5 rows × 96 + 38 bytes → patch top-left at **map row 5,
  col 19**, covering **rows 5–13, cols 19–27** (9×9 tiles). Patch contents
  (row-major, 9 cols/row):

```
  patch row 0 (map 5):  f040 f040 f000 f000 f000 f000 f000 f000 f000
  patch row 1 (map 6):  000a 000a f000 f000 f000 f000 f000 f000 f000
  patch row 2 (map 7):  000a 000a f040 f040 f040 f040 f040 f040 f040
  patch row 3 (map 8):  000a 000a 0000 0000 0000 0000 0000 0000 0000
  patch row 4 (map 9):  0000 ×9
  patch row 5 (map 10): 040f 040f 0000 040e 040e 040e 0000 040f 040f
  patch row 6 (map 11): 040f 040f 0000 0000 0000 0000 0000 040f 040f
  patch row 7 (map 12): 040f ×9
  patch row 8 (map 13): 040f ×9
```

  (`0x040e` = Tile A sel-14; `0x040f` = Tile A sel-15; `f040`/`f000`/
  `000a`/`0000` carry no selector — `0xf040`/`0xf000` have neither Tile-A
  nor Tile-B bit set under the established precedence.)
- **sel-14 tiles (Tile A): map row 10, cols 22, 23, 24.** Tile A fires on
  the **feet tile**, so standing with feet at (row 10, col 22/23/24)
  produces sel-14 → dispatch → shop handler `0x0805f93a`.
- **sel-15 tiles (Tile A)** surround it: row 10 cols 19,20,26,27; row 11
  cols 19,20,26,27; rows 12–13 cols 19–27. sel-15 → handler `0x08060199`
  (FLAG685/707 branches, FLAG684=0, native `0x08049859`, then JUMP
  `0x0805f73a`) — the shop-perimeter handler (exact text/behaviour not
  fully decoded; it is the "around the shop" handler, not the shop itself).
- **The patch does not clobber any base-map selector**: the base map's
  selectors in rows 5–13, cols 19–27 are none (sel-3 is at col 46, sel-4
  at col 31, sel-5 at row 21, sel-9 at row 3). The patch rows 0–3
  reproduce the base map's `f040`/`000a` tiles there.
- **Approach path is open floor**: base-map rows 9–11, cols 10–28 are all
  `0x0000` (walkable floor, as in the 2.9 corridor). The player can walk
  east from the corridor (col ~14) along row 10 to cols 22–24. (Walkability
  of `0x0000` is established by the corridor; the trigger tiles
  themselves are stand-on floor by construction — the 2.12 sel-5 Tile-A
  precedent.)
- **Shopkeeper placement** (`s14` op-`0x0f` decode, calibrated against the
  2.13 boy at origin (56,72)): ent 16, origin px **(168, 32)** → tile
  (21, 4); feet ≈ (188, 60) → tile (23, 7). So the shopkeeper stands just
  north of the trigger counter (row 7 vs row 10), consistent with a shop
  counter layout. (op `0x0f` position fields: x = u16 at +4, y = u16 at +8
  of the 14-byte command; anim pointer at +10. The FLAG707 variant uses
  anim `0x086ad054` and also places ent 17.)
- **FLAG724 is the patch marker**: the ONLY `FLAG[724]=1` write in 2.9 is
  at `0x08061424`, immediately after the patch install. Every other 2.9
  path sets FLAG724=0. So a live read of FLAG724==1 in 2.9 proves the
  patch is installed. (FLAG724 does NOT gate the sel-8 exit — both
  FLAG724 branches of the sel-8 handler reach RELOAD 10 at `0x08060659`;
  it only selects which sound plays, `0x0b d4` vs `0x0b cf`. This confirms
  the q210 correction.)

### 2.4 The sel-8 finding — correction to p210 §1.4

p210 said the sel-8 gate is "the record's presence in the var416=7 map
variant". **It is a tile, and it is gated on FLAG688, not just var416=7.**
In the var416=7 branch (`0x08061475`):

```
VAR[40]>=10 or FLAG[688]==1 -> 0x080614a7 (skip ent-29 placement)
VAR[110]==1 -> 0x080614f2 : 0x35 blob 0x08299548 (A12 tiles, row 7, cols 12-16)
FLAG[688]==1 -> 0x080614cd : 0x35 blob 0x08299304 (B8 tiles, row 3, cols 12-16)
else -> 0x080614b9        : 0x35 blob 0x082990c4 (B5 only — NO sel-8, NO sel-9)
```

So the sel-8 → 2.10 exit requires **var416=7 AND FLAG688==1 AND
VAR110≠1**. The sel-8 tiles are Tile B `0xfa00` at row 3, cols 12–16 —
the SAME physical trigger spot as sel-9 in the var416=2 map (feet row 6,
cols 12–16, facing north, 3-tile lookahead), with a different selector
value. FLAG688 IS script-written in 2.9: `=1` at `0x08060832`, `=0` at
`0x08061028` (both 2.9-rooted; the surrounding routines were not fully
walked — which event sets/clears it in 2.9 is an open item, but it is a
script flag, unlike FLAG127). Note the var416=7 default map has NO exit
tiles at all (sel-5 only): entering 2.9 from 2.10 with FLAG688==0 and
VAR110≠1 leaves 2.9 with no tile exit — the sel-7 brother exit (VAR110==0)
is then the only way out. (This does not change the pocket verdict: the
player cannot reach var416=7 without first having been in 2.10.)

### 2.5 The unreferenced blob 0x08298c1c

Blob `0x08298c1c` (7 sel-9 tiles, row 3 cols 11–17) is referenced by **no**
walked command and by **no** literal pointer anywhere in the ROM (whole-ROM
u32 search: zero hits). Its sel-3/sel-4 tile values differ from the
var416=2 map (`0x8c0`/`0xf8c0` vs `0xb8c0`; `0xf900` vs `0x7900` — high
attribute bits differ), suggesting an earlier/alternate version of the
2.9 map or the map of a different room sharing the tileset. It is **not**
installed in 2.9 by any traced code. Labelled provisional: a computed-pointer
install cannot be absolutely excluded, but there is no evidence for one,
and the `0x35` installs all use explicit pointers.

### 2.6 The sel-14 handler (already traced, confirmed)

Dispatch sel-14 → `0x0805f93a` (`s14_m.py` re-walk confirms p210): FLAG684/
707/685 branches, FLAG708=0, FLAG684=0, FLAG686=1, FLAG159==1 →
`0x0805fcdb` (already owns Oilcan), else shop dialogue ("Hey, there! You
two lookin' for some deals?"), item offer (flag `0x9f` = 159, price 5),
2-item buy menu → 3-item menu; buying sets **FLAG[159]=1 at `0x0805fafb`**,
the only flag-159 write in the ROM. **No VAR110 check** — the shop works
with the brother following, if the trigger exists.

---

## 3. The record-table variants — there are none (deliverable 3)

The 2.9 record table is a **single static table** at ROM `0x08061544`:

```
[27,2,1,2,16,8,24,16]   (ent 27, sel 2, rect, beh 2)
[27,2,1,0,12,4,28,20]   (ent 27, sel 2, rect, beh 0)
terminator 0xffff at 0x08061564
```

It is installed by op `0x20` at `0x08060fc0` (inside routine `0x08060faf`,
which runs `SEL=VAR[110]; SWITCH n=3` then the op `0x20` init). `0x08060faf`
is called on **every** var416 path (map-select and both setup routines
`0x0806034d`/`0x08060441`), so there is exactly one record table for 2.9,
with no var416-dependent variant. **No sel-14 record exists in any variant.**
The sel-14 trigger is a tile, not a record. (The op `0x20` operand
`0x08061580` is a pointer table `[0x08061544, 0x08061554, 0x08061564, …]`
referencing the record entries.)

---

## 4. The live sequence to trigger sel-14 (deliverable 4)

### 4.1 The gate chain

1. **var416=2** — the natural value when entering 2.9 from 2.12
   (VAR40==12 → map-select var416=2 branch). From the current live state
   (2.13, feet (9,15), VAR110=3): 2.13 sel-1 west walk-out → 2.12, then
   2.12 sel-1 (Left held, rows 15–19, cols 1–3) → 2.9. No manipulation
   needed for var416; it is set by the entry path itself.
2. **FLAG127==1 at 2.9 entry** — the blocking gate. The FLAG127 check
   (`0x080613a0`) runs inside the var416=2 branch during entry setup. If
   FLAG127==0 (live value), the patch, the shopkeeper, and FLAG724=1 are
   all skipped, and 2.9 has no Oilcan shop at all.
3. **Feet (row 10, cols 22–24)** — walk east from the corridor (col ~14)
   along row 10 (open `0x0000` floor) to cols 22–24. **Press X (A button)
   if the shop does not open on entry** — the 2.12 sel-5 Tile-A precedent
   used an X press; whether Tile A fires on entry or on X is not
   statically certain (the room loop dispatches the produced selector when
   VAR96==0, and X does not change VAR96, so entry alone may suffice —
   but X is the safe prescription from the sel-5 precedent).
4. **Buy the Oilcan** — 5 seeds (player has 15), FLAG159=1. Then leave
   via sel-9 (see §5, needs the fix).

### 4.2 FLAG127 — the verdict on the gate

Whole-ROM census in this trace (`s14_n.py`): **zero op `0x46` writes to
FLAG127**. This confirms p210 §4.3 by independent census. FLAG127 is read
in 2.9 (map-select patch path `0x080613a0`/`0x080613be`; guidance skip
`0x08060c50`), 2.10 (`0x08061926`, `0x080623c5`), and 2.13 (boy-skip
`0x08064880` and the subtype handlers) — but never written by script. It
is a native-set flag with an unknown writer, 0 live. **The sel-14 trigger
is therefore unreachable in the current live game by any traced script
action.** The FLAG127 native-writer trace (parallel, spawned 2026-11-05
~03:25 EST) is the dependency: if it finds a settable trigger, the shop
opens; if FLAG127 proves unsettable in play, the Oilcan cannot be bought
in 2.9 at all, and candidate 2 (v96 §8.2) is closed with it.

### 4.3 Live diagnostics (cheap, if ever needed)

- On 2.9 entry (var416=2), read **FLAG724** (byte 90, mask `0x10` of
  `0x03002170`): `1` = patch installed (FLAG127 was 1); `0` = no shop.
- Read **FLAG127** (byte 15, mask `0x80` of `0x03002170`): expected 0.
- If FLAG724==1, verify the shopkeeper ent 16 at origin px (168,32) and
  walk to (row 10, col 23) and press X.

---

## 5. Conditional route prescription (deliverable 5)

**Preconditions (both required, neither met today):** (a) FLAG127==1 at 2.9
entry — pending the FLAG127 trace; (b) the sel-9 1-byte fix applied
(ROM `0x080606a4`, CALL target `0x0806d884` → `0x0806d88d`, file offset
`0x606a5` byte `0x84` → `0x8d`; open decision (a), NOT applied, needs user
decision). **Do not attempt any step past 2.9 entry without both.**

Assuming both preconditions:

1. **2.13 → 2.12**: sel-1 west walk-out from the south-west corner
   (row 17, col 4 → west edge). Current feet (9,15); walk south-west first.
   [Traced, live-verified before.]
2. **2.12 → 2.9**: sel-1, Left held + Tab, rows 15–19, cols 1–3 → RELOAD 9.
   VAR40 becomes 12 → var416=2. [Traced; the working exit per sf control
   case. VAR110=3 does not block it.]
3. **2.9 entry**: FLAG127==1 (assumed) → shopkeeper placed at (168,32) px,
   sel-14 patch installed, FLAG724=1. **Verify FLAG724==1 on the overlay
   before proceeding; if 0, stop — the shop does not exist in this entry.**
4. **Walk to feet (row 10, col 23)** along row 10 from the corridor
   (col ~14 → east). Press X if the shop does not open on entry.
   [Trigger pinned §2.3; X-vs-entry is provisional, §4.1 step 3.]
5. **Buy the Oilcan** (5 seeds; 15 held) → FLAG159=1. [Handler traced,
   no VAR110 check.]
6. **2.9 → 2.12 via sel-9 (FIXED)**: feet row 6, cols 12–16, facing north
   → handler → RELOAD 12. [Deadlock in vanilla ROM — **do not attempt
   without the fix**. With the fix it should behave like the working
   2.12 sel-1 exit (same subroutine, VAR96=1 entry). Fix efficacy is
   provisional until live-verified.]
7. **2.12 → 2.13**: sel-2 east (Right + Tab, rows 10–24, cols 40–42).
   [Live-verified.]
8. **2.13 cart (sel-8) → 2.16**: ride the cart (Oilcan now owned).
   [Cart handler traced (s213/dig); the Oilcan requirement is the only
   gate. VAR110 persistence through the cart is provisional — see below.]
9. **2.16 → 2.8**: RELOAD 8 (default; FLAG334==0). [Traced, p210 §3.1.]
10. **2.8 → world map**: sel-7 Digdig case 4 → direct LOAD 10 (no gate,
    no brother call, no VAR110 check). [Traced, p210 §2.4.]
11. **World map → Sunny Peak → 2.0 hub menu choice 4** → RELOAD 10 →
    2.10. [Hub menu traced (q210); **choice 4 being offered live is
    provisional** — menu-predicate table `0x084aab54` undecoded. Verify the
    on-screen labels before selecting.]
12. **2.10 sel-4 reunion**: X Arnie's tile with VAR110==3 → reunion text
    → Hamigos lesson (word 57, flags 233/234) → award selector 2 →
    **flag 240=1** → VAR110=0 → reload 2.9. Save a named checkpoint at
    the reunion. [Traced.]

**Provisional / live-verification points for the whole route:**
- FLAG127==1 (precondition (a) — the route's key dependency).
- The sel-9 fix (precondition (b) — user decision + live verification).
- **VAR110 persistence** through the cart ride, 2.16, 2.8, the world map,
  and the hub: VAR110 has only four script writes in the ROM
  (`0x08057400`=2, `0x080621a4`=0 reunion, `0x08063aa1`=1, `0x080640c6`=3),
  and none is in the cart/2.16/2.8/world-map/hub path, so it *should*
  persist — but **verify VAR110==3 on the overlay at each transition**
  (especially on 2.10 arrival, before X-ing Arnie). If it resets, reload
  the pocket anchor (slot 9) and rethink.
- Hub menu choice 4 offered live (step 11).
- Tile-A X-vs-entry for sel-14 (step 4).
- The sel-9 fix behaving like the 2.12 sel-1 exit (step 6).

**If FLAG127 proves unsettable:** the Oilcan cannot be bought in 2.9, the
cart route is closed, and the only remaining pocket-escape candidate is
the FLAG127 writer itself (i.e. the same dependency) — there is no other
traced Oilcan source (the only flag-159 write in the ROM is the 2.9
sel-14 shop) and no other 2.9 exit with VAR110==3 (sel-7 needs VAR110==0,
sel-8 needs var416=7 + FLAG688, circular; sel-9 is the deadlock).

---

## 6. Corrections to prior reports (fold into notes)

1. **p210 §1.4 / parent summary — "sel-8 gate is the record's presence".**
   Wrong in mechanism: sel-8 is a **Tile-B tile** (`0xfa00`, row 3, cols
   12–16) in blob `0x08299304`, installed only in the var416=7 branch when
   **FLAG688==1** (and VAR110≠1). The var416=7 *default* map has no sel-8
   (and no sel-9). The circularity verdict stands (var416=7 still requires
   VAR40==10), but the gate is FLAG688 + VAR110, not the record's
   presence. There is no sel-8 record anywhere.
2. **Parent summary — "var416=1/2 branch calls 0x0806034d".** Only
   var416=1 calls `0x0806034d`; **var416=2 calls `0x08060441`** (same as
   var416=7). The difference is the native `0x080172e9` operand (03 vs 02)
   and WORDVAR[34]/[35].
3. **p210 §3.3 / sf — "2.9 attribute maps 0x082989c4 / 0x08298c1c".**
   `0x082989c4` is the var416=2 map (correct). `0x08298c1c` is
   **unreferenced by any code** (no walked command, no ROM literal) and is
   most likely a stale/alternate map, not a 2.9 variant. The real 2.9
   variants are six `0x35` blobs (§2.2) plus the FLAG127 patch.
4. **Installed attribute-map height is 40 rows, not 48.** Op `0x35`
   copies p2=40 rows; the blobs' last 8 rows are never installed. No
   selector found was in rows 40–47, so no prior conclusion changes.
5. **Op `0x14` does not install the attribute map** (§1.1). Any note
   saying "2.9 loads its map via 0x14" should read "via op `0x35`; `0x14`
   installs graphics layers".
6. **FLAG724 does not gate sel-8** (confirms q210). Both FLAG724 branches
   of the sel-8 handler reach RELOAD 10; FLAG724 only selects the sound.
   FLAG724's actual meaning in 2.9 is "the FLAG127 sel-14 patch is
   installed" (its only `=1` write is at `0x08061424`).

## 7. Open items / provisional labels

- FLAG127 native writer — the route's key dependency (parallel trace).
- Which 2.9 event sets FLAG688=1 (`0x08060832`) / clears it (`0x08061028`)
  — script flag, routines not fully walked; matters for the sel-8 exit.
- Tile-A X-vs-entry for sel-14 (step 4) — live check when attempted.
- Blob `0x08298c1c` provenance — unreferenced; most likely stale.
- The map-ID→blob resolution inside native `0x080e5108` — not decoded;
  only the layer→object tables are decoded (§1.2).
- VAR110 persistence through cart/world-map/hub — provisional (§5).
- Hub menu choice 4 offered live — provisional (§5 step 11).
- Sel-9 fix efficacy live — provisional (§5 step 6).

## 8. Scripts

| Script | What it does |
|---|---|
| `s14_a.py` | All `0x14`/`0x07` commands rooted in 2.9; walk of map-select `0x080611a1` |
| `s14_b.py` | var416=7/2 branches; routines `0x0806034d`/`0x08060441`; `0x082989c4` literal census |
| `s14_c.py` | All op `0x35` commands rooted in 2.9; walk of shared setup `0x08061305` |
| `s14_d.py` | The three `0x08061305` branches (var416=2/1/7) verbatim |
| `s14_e.py` | Disassembly of op `0x14` handler `0x08001f54` and loader `0x08001c38` |
| `s14_f.py` | LZ77 decode + selector census of all 8 candidate attribute blobs |
| `s14_g.py` | FLAG127 target `0x080613be`; callers of the patch region |
| `s14_h.py` | FLAG707 target `0x080613f0`; join `0x0806140c` (patch install) |
| `s14_i.py` | Rest of var416=7 branch; FLAG688/127/724 read/write censuses |
| `s14_j.py` | sel-8 handler `0x08060605` verbatim |
| `s14_k.py` | Op `0x35` handler `0x08003690` disassembly; sel-8 FLAG724 paths |
| `s14_l.py` | Patch grid (9×9) + absolute map coords; 40-row census of all variants |
| `s14_m.py` | Routines `0x08060faf`/`0x080602cb`; sel-14 handler `0x0805f93a` |
| `s14_n.py` | Loader `0x08001c38` tail; FLAG127 write census (0); 2.9 dispatch targets |
| `s14_o.py` | FLAG127 guidance-skip `0x08060c50`; sel-15 handler `0x08060199` |
