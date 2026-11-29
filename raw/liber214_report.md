# 2.14 Liber-T — NPCs, route, and the FLAG391 gate (static trace)

Static-only trace (read-only; no emulator, no savestates, no repo, nothing pushed).
ROM: base `HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3/AH3E).
Scripts: `lib_a.py` … `lib_q.py` in `~/workspace/hamtaro/`.
Prior reports read first: `sel2_2.13_to_2.14_report.md` (s213), `sel7_29_report.md`,
`flags384_writer_report.md` (f384), `flag2_var15_report.md` (f2v), `s210_exits_report.md` (e210).

Live state this answers: scene 2/14, first visit, VAR416=0, VAR125=0, VAR110=0,
entered from hub choice 6 (RELOAD 14). Hamtaro entered at feet ~(9,22) (overlay;
see §6 on the overlay offset question), climbed a rope north to the cliff top
(~(9,15)–(9,18)). A white/grey hamster NPC with a blue trident/pitchfork stands at
the cliff top near a bamboo bridge going east, with a pink hamster above it.
X-ing the white NPC gave `event_selector=1` + a 4-item menu + a flavor dialogue
("I'm… you somewhere else? I get it…"), NOT the sel-5 6-item menu.

---

## 0. Bottom line — read this first

**The s213 Liber-T procedure cannot be run as written on this first visit, because
the two NPCs it names (ent 16 at (14,14), ent 19 at (14,11)) are NOT placed by the
2.14 entry code on a first visit.** Their placement routine (`0x08067147`) runs only
when **FLAG391==1**, and FLAG391 is set only by the 2.20 Lovedove sequence
(`0x0806c24c`) — which is downstream of Liber-T. That is the headline correction
(§1). The white/pink NPCs the live run sees are therefore NOT ents 16/19 as placed
by setup; they are ents 10/13 (placed at (7,27)/(7,32)) and/or persistent entities
left over from earlier rooms (the entity array is not cleared on RELOAD).

**What to do live (in order):**
1. **Verify live state first** (§8): read FLAG391 (byte 48, mask `0x80` of
   `0x03002170`) and FLAG270 (byte 33, mask `0x04`), and dump the live entity
   positions (entity array `0x03002d88`, stride `0x68`, x at +0x18, y at +0x20,
   active byte +0x60). If ents 16/19 are at (14,14)/(14,11) and active, run the
   s213 procedure with the corrected approach rects in §2. If they are not there,
   do NOT hunt for them — report the actual placed entities and stop at that
   checkpoint (see §8).
2. **Do not trust the `evsel=1` reading from the white-NPC X** (§5). No tile or
   record in 2.14 produces sel-1 on a first visit, and the tile selector native
   does **not** overwrite `0x03001fac` when nothing matches — the value is stale
   (leftover from 2.9). The sel-1 and sel-8 handlers open the *same-looking*
   4-item menu, so the menu alone cannot tell them apart. The white NPC's X most
   likely hit the sel-8 ACTION block (§3) or a persistent NPC's script; it does
   not advance Liber-T.
3. **The sel-6/9/10 trigger IS pinned now** (§4): after the second sel-5 menu
   case-5 (VAR416=2), the VAR416==2 attr blob is installed by that same routine
   (`0x080666f2`), and sel-6/9/10 are **AUTO Tile-A triggers** — walk east onto
   col 14 (sel-9) or cols 15–22 (sel-6), rows 11–20, no X needed. Any one of them
   runs the shared tail → VAR56=1, VAR416=4.

---

## 1. First-entry entity placement — the FLAG391 gate (correction to s213)

### What setup actually places on first entry (FLAG391==0, FLAG234==0, VAR125==0)

Entry `0x08065c60` → setup A `0x08066dfa` (VAR416=0) → setup B `0x08066ea5` →
placement block `0x08066faa` → `0x08067068` → CALL `0x08067122`:

| Entity | Placed at | How | Notes |
|---|---|---|---|
| ent 30 | tile (7,0), z=224 | `0x08067130` | rope segment (tall object, col 7) |
| ent 31 | tile (7,0), z=168 | `0x08067122` | rope segment (tall object, col 7) |
| ent 10 | tile (7,27) | `0x0806700a` (via FLAG270==0 path `0x0806702b`) | NPC, anim `0x0867b8d4` |
| ent 13 | tile (7,32) | `0x08067018` (same path) | NPC, anim `0x086833bb` |

Setup B also assigns animation/script pointers (op `0x13`, handler `0x08001e2c`:
entity-array base `*0x03003060`, stride `0x2c`; byte1 → ent+0x00, pointer →
ent+0x18) to NPC-array entries 4, 5, 6, 7, 9, 10 (`0x0806708a` path):
ent 4 → `0x08679996`, ent 5 → `0x0868185e`, ent 6 → `0x08690768` (or
`0x086890ec` if VAR125>=2), ent 7 → `0x08697583`, ent 9 → `0x086b4c9f`,
ent 10 → `0x086b4cb6`. Those pointers are **animation data, not event scripts**
(they start `88 00 …`), so they do not place the NPCs and do not open menus.
Op `0x11` at `0x0806706d` sets ent 28's animation (`0x086b239f`); ent 28 is
not placed (no `0x0f` for it in 2.14).

### The FLAG391 gate on ents 16/19

`0x08067122` (the placement subroutine) ends:
`0x0806713e`: op `0x33`, FLAG[391]==1 → `0x08067147`; else return.
Only inside `0x08067147` are ents 16/19 placed:

- VAR416==0 (fall-through `0x08067172`): **ent 16 at (14,14)**, **ent 19 at (14,11)**.
- VAR416==1 → `0x080671ac`: ent 16 hidden (0,0), ent 19 at (14,11).
- VAR416==2 → `0x080671d0`: ent 16 hidden (0,0), ent 19 at (14,11).
- VAR416==3/4/5 → `0x080671fc`/`0x0806720b`/`0x0806721a`: ent 19 at (14,11).
- VAR125>=2 → `0x08067229`: VAR429 SWITCH → ent 16 at (17,13), (19,13),
  (21,13) or (13,10) (post-Liber-T layout, east across the bridge); ent 29 at
  (23,0). Ent 15 hidden (0,0).

Whole-ROM census: the **only** op-`0x46` writer of FLAG391 is `0x0806c24c`
(2.20 Lovedove, gated VAR123==3 and FLAG391==0; f384). No other script writer
exists. The only caller of `0x08067122` is setup B (`0x08067068`); there is no
other caller of `0x08067147`/`0x08067229`, and no other `0x0f` placement of
ent 16/19 in 2.14-rooted code. **On a first visit (FLAG391==0), ents 16/19 are
not placed by setup.** s213 §3/§4 listed the placements without this gate —
that is the correction.

**Consequence:** the Liber-T chain needs ent 16's sel-5 record and ent 19's
sel-4 record, and those records are inactive while their entities are unplaced
(the NPC scan skips records whose entity+0x60 == 0). In the live first-visit
state the chain cannot start by X-ing (14,14)/(14,11) — unless the entities
are present via **persistence** (below). This is not a dead end for the game —
it is a statement about *this* live state: verify what is actually placed (§8)
before assuming the s213 procedure applies.

**Entity persistence (why the live run sees NPCs at all).** The entity array
(`0x03002d88`, stride `0x68`) is **not** cleared on RELOAD; entities keep their
last-placed positions until a room's setup moves/hides them. The white/pink
NPCs at the cliff top are therefore either ents 10/13 (freshly placed, but at
(7,27)/(7,32) — south, not the cliff top, so this fits only if the overlay
coords are offset; see §6) or persistent entities carried over from the
slot-3 (hub) state. Their identity cannot be settled statically — it is a live
read (§8). What is settled statically: **no NPC placed by 2.14 setup on a first
visit yields sel-5 or sel-4**, and **no X-able NPC in the first-visit state
advances VAR416 or VAR56 through any traced handler** (§5).

### FLAG270 — the entry cutscene flag (post-Lovedove only)

FLAG270=1 is written only at `0x0806656b`, inside the cutscene routine
`0x08066508`. That routine runs on entry only when FLAG391==1 AND FLAG270==0
(`0x080670f1`/`0x080670f9`): it walks Hamtaro to (56,120)→(56,144), re-anims
ents 10/13, shows two texts (`0x084766b8`, `0x08476724`), hides ent 15, shows a
third text (`0x0847676f`), then sets FLAG270=1. On a first visit FLAG391==0,
so the cutscene does not run and FLAG270 stays 0. FLAG270==0 is also the
condition that places ents 10/13 at (7,27)/(7,32) (`0x0806702b`).

### Setup-A correction (s213 §4)

s213 claimed a VAR125==1 entry gives VAR416=4 "via the VAR125 SWITCH path".
Wrong: the VAR125 SWITCH targets (`0x08066e77`/`0x08066e80`/`0x08066e89`/
`0x08066e92`/`0x08066e9b`) write only **VAR429** (= VAR125−2 for VAR125≥2);
the `0x08066e23` VAR416=4 write is overwritten by the tail `0x08066e49`
VAR416=0 before the SWITCH. **Net VAR416 on entry is 0 for every VAR125**
(0, 1, or ≥2). Moot for the live run (VAR125=0 → VAR416=0 either way), but do
not rely on a VAR125==1 entry to skip the counter.

---

## 2. The 2.14 record tables — scan order and exact interaction rects

The `0x20` reclist field points to a **pointer list** (each entry is a pointer
to one 16-byte record), not to records directly. The `0x20` native
(`0x0800618c`) copies 32 pointers from that list into the RAM record table
(`0x030021e0`, 32 slots × 4 bytes). The NPC scan (`0x08007e28`) iterates slots
in order, skips records with behaviour bit 1 (collision) or an inactive entity
(entity+0x60 == 0), tests shape 1 = rectangle (`0x08007fa0`), and fires on an
X-press hit (behaviour bit 0 would make it automatic; all 2.14 records have
behaviour 0, so they are X-gated only). **First matching slot wins.**

Record layout (16 bytes): +0x00 ent u16, +0x02 sel u16, +0x04 shape u16,
+0x06 behaviour u16, +0x08/+0x0a offsets s16, +0x0c extent u16, +0x0e extra
extent s16. Rectangle test (pixel units, player **origin** = feet − (20,28)):
`min_x = ent_x + offX − 40`, `max_x = ent_x + extX`,
`min_y = ent_y + offY − 32`, `max_y = ent_y + extY + 8`;
hit iff `min_x <= origin_x < max_x` and `min_y <= origin_y < max_y`.

Record lists (pointer lists at `0x080674c0` / `0x080674d4` / `0x080674e0`;
record structs at `0x08067450`–`0x080674b0`, sentinel ent 255 at `0x080674b0`):

| Active list | When installed | Slots in scan order (X-records only) |
|---|---|---|
| `0x080674c0` → [0x08067460, 0x08067480, 0x08067450, 0x08067470, …] | first entry (VAR125<2, VAR416 0/1/3/4); re-installed by the shared tail `0x08066781` | **ent 16 sel-5** (slot 1), **ent 19 sel-4** (slot 3), ent 28 sel-7 (slot 9) |
| `0x080674d4` → [0x08067450, 0x08067470, …] | VAR416==4 path (`0x080673fb`); also the shared tail `0x080667cb` | **ent 19 sel-4** (slot 1), ent 28 sel-7 (slot 4) — ent 16's record is gone |
| `0x080674e0` → [0x08067490, 0x080674a0, …] | VAR125>=2 (`0x0806740e`/`0x08067421`) | ent 28 sel-7 only |

The three X-records (all shape 1 = rectangle, behaviour 0):

| Record | Entity tile | off | ext | Rect in feet tiles (cols, rows) — stand here, face north |
|---|---|---|---|---|
| **ent 16 sel-5** | (14,14) = px (112,112) | (0,16) | (32,24) | **cols 12–20, rows 16–21** |
| **ent 19 sel-4** | (14,11) = px (112,88) | (0,16) | (40,24) | **cols 12–21, rows 13–18** |
| ent 28 sel-7 | (not placed in 2.14) | (0,8) | (40,32) | — (inactive; entity never placed) |

**Scan order matters: ent 16 (sel-5) is checked BEFORE ent 19 (sel-4).**
The rects overlap at rows 16–18, cols 12–20 — there, sel-5 wins. Clean zones:
- **sel-5 only:** feet rows **19–21**, cols 12–20 (stand south of ent 16, face
  north). Cleanest: feet **(14,20)** or **(15,20)**, facing north.
- **sel-4 only:** feet rows **13–15**, cols 12–21 (stand south of ent 19, face
  north). Cleanest: feet **(14,13)**, facing north. (Feet (14,14) is ent 16's
  own tile — blocked by collision; do not stand there.)
- Overlap rows 16–18: sel-5 wins; use it for the counter step, not for Liber-T.

These rects apply **only if** the entities are actually placed at (14,14)/(14,11)
and active. On the live first visit they are not placed by setup (§1) — verify
live before using these coordinates.

---

## 3. The 2.14 attribute maps — all three variants decoded

Installed by op `0x35` to RAM `0x0201e2d0`, 48 cols × 40 rows (p1=96 bytes/row,
p2=40 rows). Decoded by `lib_i.py` (LZ77, same method as `sel7_h.py`).

### (a) DEFAULT — first entry (VAR125<2, VAR416 0/1/3/4) — blob `0x082ae5c0`

Installed by `0x080673ac` (record-init default path) and re-installed by the
shared-tail routine `0x08066781`. 2304 u16; values: `0x0000` open (2226),
`0xf000` solid (54), `0x0008` ACTION sel-8 (15), `0xf040` (5), `0xf8c0`
Tile-B sel-3 (3), `0xf0c0` (1).

```
     012345678901234567890123456789012345678901234567
  0  ................................................  (rows 0-8 all open)
  9  ...###########..................................
 10  ...#..........####..............................
 11  ...#..............#.............................
 12  ...#..............??????........................   ???? = 0xf040 (18-22)
 13  ...#...................#........................
 14  ....#..hhhhh...........#........................   h = ACTION sel-8
 15  ....#..hhhhh...........#........................
 16  ....#..hhhhh...........#........................
 17  ....#..................#........................
 18  ....#..................#........................
 19  .....#.............#####.........................
 20  .....#.............#.............................
 21  .....#...........###.............................
 22  ......#.......####..............................
 23  ......##333####.................................   3 = Tile-B sel-3
 24+ ................................................  (rows 24-47 all open)
```

Selector inventory (default map):
- **ACTION sel-8** (`0x0008`): rows 14–16, cols 7–11 (15 tiles). X on any of
  them → sel-8 handler `0x08065e91` → 4-item menu (same table as sel-1's menu;
  cases differ in items 2–4). **This is the block the live run's "cliff top"
  (feet ~(9,15)–(9,18)) sits on/against.** Standing on rows 14–16, cols 7–11
  and pressing X fires sel-8, not sel-1.
- **Tile-B sel-3** (`0xf8c0`): row 23, cols 8–10 (3 tiles). AUTO on facing:
  feet row 22 facing south (lookahead 1 tile) hits row 23 → sel-3; or feet
  row 26 facing north (lookahead 3 tiles) hits row 23 → sel-3. Handler
  `0x08065d54` is a **button test**: Up → `0x08065d96` shows a text
  (`0x08476bea`) and returns to dispatch — **not an exit**. A/Start/Select go
  to the menu/journal/status branches. Do not expect sel-3 to leave the room.
- **No sel-1, sel-4, sel-5, sel-6, sel-9, sel-10 tiles exist in this map.**
- `0xf040` (row 12, cols 18–22) and `0xf0c0` ((23,12)): solid-flagged tiles
  (high nibble `0xf` = solid, as in 2.13/2.9). This is the eastward strip the
  parent called the "bamboo bridge" — by attribute it reads as a **wall**, not a
  walkable deck. Do not assume it can be crossed; the NPCs (14,11)/(14,14) are
  west of it and do not require crossing it.

Walkable route, entry → NPCs (default map, assuming entry at (9,22) as the
overlay reports): north along col 9 (rows 22→14 are open; rows 16–14 are the
sel-8 ACTION block — walkable, X there fires sel-8, so do not X while crossing
it), then east along row 14 or row 16 to col 12–14. For the counter step, end at
feet **(14,20)** (go south again along col 14: rows 17–20, col 14 are open) and
face north. For Liber-T, end at feet **(14,13)** and face north. All of rows
13–21, cols 12–21 are open in the default map.

### (b) VAR416==2 — blob `0x082aea40` (installed by the 1→2 subroutine, §4)

Same walls as default, plus a large AUTO Tile-A block east of col 14:

- **Tile-A sel-6** (`0x0406`, 52 tiles): cols 15–22, rows 11–20 (block shape:
  rows 11–12 cols 15–17; row 13 cols 18–22; rows 14/16–18 cols 15–22;
  row 15 cols 15–17; rows 19–20 cols 15–17).
- **Tile-A sel-9** (`0x0409`, 10 tiles): **col 14, rows 11–20** (vertical strip).
- **Tile-A sel-10** (`0x040a`, 8 tiles): row 13 cols 15–17; row 15 cols 18–22.
- ACTION sel-8: same block (rows 14–16, cols 7–11).
- **Tile-B sel-1** (`0xf840`, 3 tiles): row 22, cols 8–10. (The only sel-1
  tile in any 2.14 map — and it exists **only** in this VAR416==2 map, which
  is not installed on first entry. It cannot explain the live `evsel=1`; §5.)

### (c) VAR125>=2 — blob `0x082ae7fc` (post-Liber-T)

Same as default, plus: `0xf040` strip extended along row 12 to col 30;
`0x7000` wall column at col 30, rows 13–18; **Tile-B sel-2** (`0xf880`, 8 tiles)
at **col 31, rows 12–19**. Facing east from feet col 28 (lookahead 3 tiles →
col 31) fires sel-2 → handler `0x08065e17` → **RELOAD 15 → 2.15**. That is the
post-Liber-T exit east across the bridge (relevant after Liber-T, not now).
ACTION sel-8 and Tile-B sel-3 are unchanged from default.

---

## 4. The sel-6/9/10 trigger — PINNED (was the one unpinned item in s213)

**The trigger is the AUTO Tile-A block in the VAR416==2 map (§3b). No X, no
NPC — just walk onto it.**

Sequence (once ent 16 is X-able — see §1/§8):
1. sel-5 menu case 5 with VAR416==0 → routine `0x0806648e` (VAR416≠1 branch) →
   CALL `0x08066577` (dialogue) → **VAR416=1** (`0x080664c8`).
2. sel-5 menu case 5 with VAR416==1 → `0x080664d1` → CALL `0x080665a8` (long
   routine: texts, movement, hides ent 27) → **VAR416=2** (`0x08066502`) →
   fall-through to `0x080666f2`: **op `0x35` installs the VAR416==2 blob
   (`0x082aea40`)** → return. **The map swap is confirmed in the same routine
   that sets VAR416=2** — no re-entry is needed.
3. Walk east from the counter area onto **col 14, rows 11–20** (sel-9) or
   **cols 15–22, rows 11–20** (sel-6). The nearest trigger from feet (14,20)
   is one step north to (14,19)/(14,18) (sel-9 strip) or one step east to
   (15,20) (sel-6 block). Any of sel-6/sel-9/sel-10 runs the shared tail.
   - sel-6 `0x08065fce` / sel-10 `0x08065fdd`: a bare op `0x3c` (probable
     once-guard branching to `0x08066032`) then the tail. On first trigger the
     fall-through runs the tail.
   - sel-9 `0x08065e23`: NATIVE `0x08020769`, CALLs, then CALL `0x08066702`
     (places ent 15 at (0,0) = hide, shows a text `0x08476b03`, re-anims ents
     10/13), then the tail.
   - Shared tail `0x08065fec`: **VAR56=1** (`0x08065ff9`), VAR12=0,
     WORDVAR55=32, VAR228=10, VAR232=3, VAR231=3, natives, CALL `0x08066781`.
4. `0x08066781`: re-installs the **default** blob (`0x082ae5c0`), VAR18=19,
   **VAR416=3** (`0x08066794`), **VAR125=1** (`0x08066798`), CALLs, then
   **VAR416=4** (`0x080667b3`), VAR230=0, record list → `0x080674d4` (ent 19
   sel-4 only; ent 16's record is gone), then a dialogue/text sequence and
   return. Net: **VAR416=4, VAR125=1, VAR56=1**, map back to default.
5. Then sel-4 (ent 19, feet (14,13) facing north — §2) with VAR416≥4 →
   6-item menu (table `0x08067506`, same table as the sel-5 menu) → **case 5
   (Pakapaka, `0x08066355`)** → VAR416=5 → Liber-T learned → fall-through
   `0x08066840`–`0x080669a6` → VAR125=2 → **RELOAD 20 → 2.20 (automatic)**.
   No separate walk-to-exit step.

Note the sel-5 handler gate (`0x08065ebb`): VAR416==2 → loop. After VAR416=2,
X-ing ent 16 does nothing — do not keep X-ing it; walk east instead.

---

## 5. Why X-ing the white NPC gave sel-1 — resolved (stale value + menu ambiguity)

**There is no static mechanism in the first-visit 2.14 state that produces
sel-1.** Inventory: the default map has no sel-1 tile (no `0x0401`, no Tile-B
bits 6–9 = 1, no ACTION `0x0001`); the first-entry record list has no sel-1
record (only ent 16 sel-5, ent 19 sel-4, ent 28 sel-7); ents 16/19 are not
placed, so their records are inactive anyway. The only sel-1 tile in any 2.14
map is the Tile-B strip (row 22, cols 8–10) in the **VAR416==2** map, which is
not installed on first entry.

The tile selector native (`0x0800761c`, disassembled) explains the log value:
it calls `0x08007708` (which writes the selector to `0x03001fac`) **only when
a tile matches** (Tile-A bit 10 → low 6 bits; Tile-B bit 11 → bits 6–9; on
A-press, Tile-A low 6 or Tile-B bits 6–9). **On no match it does not write
`0x03001fac` at all** — it only sets a flag bit. The logged `event_selector`
therefore **persists from the last produced selector** (leftover from 2.9/the
hub). The `evsel=1` at the white-NPC X is a stale value, not evidence of a
sel-1 trigger. (The record scan also writes via `0x08007708` on a hit, and
stores the hit entity at `0x03002164` — the log's `hit_entity` column; a
record hit would show its ent there.)

The 4-item menu the parent saw is also ambiguous: **sel-1 (`0x08065e6b`) and
sel-8 (`0x08065e91`) open the identical 4-item menu** (same `0x24` table
`0x084aab26`, same strings `0x084aab54`); only their SWITCH case targets differ
(sel-1: [`0x0806609a`, `0x0806614b`, `0x080661ec`, `0x080662be`];
sel-8: [`0x0806609a`, `0x0806619d`, `0x080661e2`, `0x080662d7`]). The most
likely live event: the parent was standing on/near the **sel-8 ACTION block**
(rows 14–16, cols 7–11 — the "cliff top") and X produced **sel-8**, opening
the 4-item menu, while the log's `evsel` still showed the stale 1. The flavor
dialogue ("I'm… you somewhere else? I get it…") is consistent with a
persistent NPC's proximity/scripted dialogue firing around the same time, not
with the menu itself.

**Do not use `evsel=1` as evidence that the white NPC is a sel-1 NPC, and do
not treat the white NPC as the Liber-T counter NPC.** Neither sel-1 nor sel-8
advances VAR416 or VAR56 (both are word menus; their Digdig case is the
generic Digdig, no reload). If the white NPC is X-able and gives only the
4-item menu + flavor text, it is not on the Liber-T path.

---

## 6. Entry position and the overlay offset question

Hub choice 6 is a bare RELOAD 14 (`0x08057166`: op `0x0d` 14) — it sets **no**
WORDVAR34/35 spawn coordinates, unlike the 2.13 sel-2 path (which sets
(56,64) px = tile (7,8)) and the sel-3 Digdig path ((144,144) px = (18,18)).
The spawn on a hub RELOAD is whatever WORDVAR34/35 held from the previous
room (world map → 2.0). The parent's overlay reported entry at feet ~(9,22)
and the cliff top at ~(9,15)–(9,18). The overlay derives feet from Tile-B
lookaheads and is known to be unreliable where the map stride differs; the
2.14 attr map is 48 wide (stride 48, same as 2.13), so the overlay *should*
be close here, but the reported entry (9,22) does not match any traced spawn
(7,8)/(18,18) and the cliff-top NPCs do not match any first-entry placement —
so **treat the live (9,22)/(9,15–18) coordinates as provisional until the
entity dump (§8) confirms them**. The static coordinates in this report (NPC
tiles, rects, trigger tiles) are in ROM attr-map tile space and do not depend
on the overlay.

For reference, the rope: ents 30/31 are placed at (7,0) with z=224/168 — tall
objects at col 7, i.e. the rope itself runs along col 7. The climb the parent
did (north along col ~9) is consistent with a rope at col 7–9.

---

## 7. Other 2.14 handlers (orientation)

- sel-1 `0x08065e6b`: 4-item menu (see §5). sel-8 `0x08065e91`: 4-item menu.
- sel-2 `0x08065e17`: CALLs → **RELOAD 15 → 2.15**. Reached only via the
  Tile-B sel-2 strip (col 31, VAR125>=2 map) — not available on first visit.
- sel-3 `0x08065d54`: button test; Up → text `0x08476bea`, no exit (§3a).
- sel-5 `0x08065eb7`: VAR18=16; VAR416==2 → loop; else 6-item menu (table
  `0x08067506`); case 5 = counter (`0x0806648e` → VAR416 0→1→2, §4). Other
  cases: 1 = Hamha, 2 = CALL `0x084b3095`, 3 = CALL `0x08066420`,
  4 = CALL `0x084ae6de`, 6 = CALL `0x0805ec0c`. Only case 5 advances the counter.
- sel-4 `0x08065ef3`: VAR18=19; VAR416<4 → blocked 4-item menu; VAR416≥4 →
  6-item menu (same table `0x08067506`); **case 5 = Pakapaka (`0x08066355`)** →
  VAR416=5 → Liber-T → auto RELOAD 20 → 2.20.
- sel-7 `0x08065f87`: VAR18=16; VAR125==2 → `0x08065f9e`; else a predicate
  then a 4-item menu. (Ent 28 sel-7 record; entity not placed — inactive.)
- 2.14→2.20 is automatic on Liber-T (fall-through `0x08066840`–`0x080669a6`,
  VAR125=2 → RELOAD 20). Then 2.20 Lovedove prologue (VAR40==14) → sel-2
  (FLAG13-gated) → RELOAD 11 → 2.11 → sel-2 → RELOAD 1 → 2.1 → Digdig return
  hole → world map → Clubhouse (per s213 §6 / f384 §8).

---

## 8. Live procedure — verify first, then branch

**Step 0 — verify (do this before any X-ing in 2.14).**
From the Lua console or a RAM read (do not close the Lua console):
- FLAG391 = byte 48 of `0x03002170`, mask `0x80`. FLAG270 = byte 33, mask `0x04`.
  (Expect both 0 on a first visit.)
- Dump the entity array `0x03002d88` (stride `0x68`; x px = u32 at +0x18 >> 16,
  y px = u32 at +0x20 >> 16; active = byte +0x60). List every entity with
  active ≠ 0 and its tile (x//8, y//8). In particular: are ents 16/19 present,
  and at which tiles? Are ents 10/13 at (7,27)/(7,32)?
- In the RAM log, find the white-NPC X event and read its `hit_entity`
  (column 14, address `0x03002164`): a record hit stores the ent index there;
  a tile hit leaves it unchanged. This settles §5 empirically.

**Branch A — ents 16/19 ARE placed at (14,14)/(14,11) and active** (e.g. via
persistence from the slot-3 state, or FLAG391 is unexpectedly 1):
1. Save a checkpoint in 2.14 now (note VAR416/VAR125/FLAG391/FLAG270).
2. Go to feet **(14,20)**, face north, X → sel-5 → 6-item menu → **5th item**
   → VAR416=1 (confirm in the overlay/log). If a 4-item menu opens instead,
   you are not in ent 16's rect — re-position (rows 19–21, cols 12–20).
3. X again → sel-5 → 6-item menu → **5th item** → VAR416=2 (confirm). The
   VAR416==2 blob is now installed (§4). Do **not** X ent 16 again (it loops
   at VAR416==2).
4. Walk north to **(14,19)** (or east to (15,20)) — sel-9 (or sel-6) fires
   automatically → shared tail → **VAR56=1, VAR416=4, VAR125=1** (confirm all
   three; the map is back to default). Save a checkpoint (VAR416=4).
5. Go to feet **(14,13)**, face north, X → sel-4 → 6-item menu → **5th item
   (Pakapaka)** → VAR416=5 → Liber-T learned → the game **auto-loads 2.20**.
   Save a checkpoint in 2.20 immediately.
6. Continue per s213 §6 / f384 §8 (Lovedove prologue, verify FLAG13, sel-2 →
   2.11 → 2.1 → Digdig hole → world map → Clubhouse → Boss → flag 67).

**Branch B — ents 16/19 are NOT placed / not at (14,14)/(14,11)** (the
statically expected first-visit state):
1. Do **not** spend live time X-ing (14,14)/(14,11) — nothing is there to hit.
2. Record the actual placed entities (tiles + active flags) from Step 0 and
   report them back; the Liber-T chain as traced cannot start from this state,
   and the next step is a decision, not more blind X-ing. Candidate
   explanations to check: (i) the white/pink NPCs are ents 10/13 at
   (7,27)/(7,32) and the overlay coords are offset — re-read their tiles from
   the entity dump, not the overlay; (ii) they are persistent entities — note
   their indices and tiles; (iii) FLAG391 is 1 (check Step 0) — if so, Branch A
   applies on re-entry (setup will place ents 16/19 next time 2.14 loads).
3. Known non-Liber-T triggers available in this state (for orientation only):
   sel-8 ACTION block (rows 14–16, cols 7–11) → 4-item menu; sel-3 Tile-B
   (row 23, cols 8–10) + Up → text `0x08476bea`, no exit. Neither advances
   the chain.

**Do not** treat the hub-route 2.14 entry as the vanilla route for AP logic:
the hub menu itself is reachable only via the test hook (FLAG2 has no writer;
f2v), and the 2.14 entry behaviour above is what the *room code* does on any
entry with FLAG391==0 — the FLAG391 gate is a property of the room, not of
the hub bypass.

---

## 9. Corrections to earlier reports

- **s213 §3/§4 (ent 16/19 placement):** the placements at (14,14)/(14,11)
  are real `0x0f` commands, but they sit inside `0x08067147`, which runs only
  when **FLAG391==1** (`0x0806713e`). s213 did not note the gate. On a first
  visit (FLAG391==0) the entities are not placed by setup. The record tables
  themselves are as s213 described (pointer lists; scan order ent 16 sel-5
  before ent 19 sel-4 — confirmed here by disassembling the `0x20` native
  and the NPC scan).
- **s213 §4 (VAR125==1 → VAR416=4):** wrong. The VAR125 SWITCH targets write
  only VAR429; the tail overwrites VAR416 to 0. Net VAR416 on entry is 0 for
  every VAR125.
- **s213 §5 (sel-6/9/10 "exact tile provisional"):** now pinned — AUTO Tile-A
  tiles in the VAR416==2 map (sel-9: col 14, rows 11–20; sel-6: cols 15–22,
  rows 11–20; sel-10: row 13 cols 15–17, row 15 cols 18–22), installed by the
  1→2 subroutine itself (`0x080666f2`). No re-entry needed.
- **s213 §3 (record geometry):** confirmed and refined — the rect test uses
  the player's **origin** (feet − (20,28)), and the scan order (ent 16 before
  ent 19) decides the overlap rows 16–18 in favour of sel-5. Clean approach
  zones are §2.
- **Parent summary ("X-ing the white NPC gave sel-1"):** no static mechanism
  produces sel-1 here; the logged value is stale (tile selector does not
  overwrite `0x03001fac` on no-match) and the sel-1/sel-8 menus are
  indistinguishable. The X most likely fired sel-8 (ACTION block). Do not
  encode a sel-1 NPC interaction in 2.14.

---

## 10. Open items (not settled by this trace)

- The identity (entity index + sprite) of the white trident NPC and the pink
  hamster at the cliff top. The op-`0x13` pointers for NPCs 4/5/6/7/9/10 are
  animation data, not event scripts, so they do not identify the NPCs'
  dialogue; the positions of those NPCs are set by the room load / persistence,
  not by traced `0x0f` commands. Live entity dump (§8 step 0) settles it.
- Whether the vanilla game ever reaches first-visit 2.14 with FLAG391==1
  (the only script writer is 2.20 Lovedove). If it does not, the first-visit
  Liber-T must start through a mechanism not in the entry path traced here
  (e.g. a persistent-entity interaction) — that would be a further trace, not
  an assumption.
- Walkability of the `0xf040` row-12 strip ("bamboo bridge") and the `0x7000`
  col-30 column in the VAR125>=2 map. Both read as solid-flagged; the sel-2
  exit (col 31) works by facing east from col 28 and does not require walking
  onto them, but the bridge deck itself is unproven as a path.
- The op `0x3c` once-guard on sel-6/sel-10 (`0x08065fce`/`0x08065fdd` →
  `0x08066032`): on first trigger the fall-through runs the tail; whether a
  second trigger is skipped is untested live and irrelevant to the chain.

---

## 11. Script inventory (all in `~/workspace/hamtaro/`)

- `lib_a.py` — 2.14 entry/setup A/setup B walks; record-init branching;
  all 2.14-rooted `0x0f` placements.
- `lib_b.py` — scene-2 descriptor table; setup-B continuation; VAR125
  SWITCH targets; record-init branch targets; callers of `0x080673a2`;
  all 2.14-rooted `0x35`/`0x07`.
- `lib_c.py` — setup-B after FLAG234; VAR125 SWITCH targets; shared-tail
  routine `0x08066781`; placement block `0x08067068`.
- `lib_d.py` — placement block main line; FLAG270==0 / FLAG234==1 targets;
  shared-tail CALL target `0x08066ecd`.
- `lib_e.py` — placement subroutine `0x08067122`; FLAG234==0 target
  `0x0806708a`; record-init caller `0x0806730d`.
- `lib_f.py` — FLAG391==1 target `0x08067147` (ent 16/19 placements);
  VAR125>=2 target `0x080670ba`; callers of `0x08067147`/`0x08067122`.
- `lib_g.py` / `lib_h.py` — hub 2.0 entry and the six menu choices (bare
  RELOADs; choice 6 → RELOAD 14, no spawn coords set).
- `lib_i.py` — LZ77 decode of the three 2.14 attr blobs (`0x082ae5c0`,
  `0x082aea40`, `0x082ae7fc`) with grids and selector inventories.
- `lib_j.py` — record-table hex dump + 16-byte record parse; pointer-table
  confirmation; dispatch-table handlers for ops `0x10`–`0x18`, `0x20`,
  `0x34`, `0x35`, `0x44`.
- `lib_k.py` — Capstone disassembly of the op-`0x13` handler (`0x08001e2c`)
  and the op-`0x20` handler (`0x08002b30`).
- `lib_l.py` — literal pools for the `0x13`/`0x20` handlers; disassembly of
  the `0x20` native `0x0800618c` (32-pointer record-table copy).
- `lib_m.py` — `0x20` native copy literals; NPC scan `0x08007e28`
  disassembly (4-byte pointer slots, scan order, beh/active checks).
- `lib_n.py` — callers of `0x08067122`/`0x08067147`/`0x08067229`; whole-ROM
  `0x0f` placements of ent 16/19; FLAG270/FLAG391 writer/reader census;
  sel-5 case-5 routine and the VAR416 0→1 / 1→2 subroutines (incl. the
  `0x35` VAR416==2 blob install at `0x080666f2`).
- `lib_o.py` — sel-5 VAR416==1 branch, return path, entry FLAG270==0 target
  `0x08066508` (FLAG270 cutscene), entry CALL `0x08066d68`, FLAG391+VAR125>=2
  routine `0x08067229`.
- `lib_p.py` — sel-1/sel-8/sel-3/sel-6/sel-9/sel-10 handlers + shared tail
  `0x08065fec` + sel-9 sub `0x08066702`; tile selector native `0x0800761c`
  disassembly (stale-`evsel` proof).
- `lib_q.py` — op-`0x13` NPC script pointers (animation data, not event code).
