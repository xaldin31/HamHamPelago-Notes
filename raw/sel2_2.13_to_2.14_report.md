# 2.13 → 2.14 exit trigger and 2.14 entry — static trace

Static-only trace (read-only; no emulator, no savestates, no repo, nothing pushed).
ROM: base `HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3/AH3E).
Scripts: `s213_a.py` … `s213_r.py` in `~/workspace/hamtaro/`.
Prior reports read first: `ex29_2.9_exits_report.md`, `sel9_fire_report.md`,
`sel1_prologue_var67_report.md`; 2.12/2.13 traces `trace212b.py`, `map212.py`.
Conventions reused: 0x1d SWITCH is **1-based** (SEL=k → k-th target, SEL=0 → fall-through);
tile selector native `0x0800761c`; Tile A = feet tile bit 10 → low 6 bits;
Tile B = feet + facing lookahead (up/left/right 3 tiles, down 1) bit 11 → bits 6–9;
record scan `0x08007e28` runs after the tile path and overwrites the selector on an X-press hit.

Live state this answers: scene 2/13, VAR40=13, VAR416=2, VAR110=3, F234=0,
feet ~(28,22), brother following. Checkpoint slot 8 `sunny2-13-arrival-2026-11-05.State`.

---

## 0. Bottom line (live prescription)

There are **two** working ways from 2.13 to 2.14. One does **not** work and must not be tried
as the 2.14 route.

### PRIMARY — sel-2 Up-trigger (record-proof, no X, no Digdig, no brother interception)

- Walk from (28,22) west along the south/central floor, then north through the west
  corridor (cols 3–12, open rows 10–14) to **feet (8, 9 or 10, 12), facing north**.
- **Hold Up (+ Tab)**. The Tile-B north lookahead (3 tiles) hits the `0xf880` tiles at
  row 9, cols 8–10 → sel-2 → handler button test sees Up → **RELOAD 14** → 2.14.
- No VAR110 / VAR416 / flag gating on this path. It is AUTO (walk + held button), so no
  record can override it (records only fire on X/A).
- Arrival in 2.14: WORDVAR34=56, WORDVAR35=64 px → **tile (7,8)**.
- The shop boy stands at tile (7,9) (pixel 56,72) and his proximity zone is rows ~5–16,
  cols ~7–25. The trigger (8–10,12) is **inside** his zone, so he will very likely open
  his dialogue on the way in. Advance it with Tab + sustained X holds (as for the 2.9
  guidance), then re-position to (8–10,12) facing north and hold Up. Do not let the
  dialogue make you turn away: the Up-trigger needs you **facing north** with feet on
  row 12, cols 8–10.

Route from (28,22) to (8–10,12): west along row 20–22 to col ~10, north via cols 8–12
(rows 13–14 are open at cols 3–13; rows 11–12 are open at cols 3–12). Do **not** go north
at cols 16–23 — rows 13–14 there are solid; the only north passage to rows 11–12 is the
west corridor (cols 3–12). Do not walk west onto cols 0–2 (Tile-A sel-1 → 2.12) and do
not walk north into row 9 itself (the trigger is *facing* row 9 from row 12, not standing
on it — row 9 is wall).

### BACKUP — Digdig word → sel-3 menu → case 4 (Digdig) → RELOAD 14

- Open the Ham-Chat word menu and **use the Digdig word** (word 4) while in 2.13.
  This dispatches to the **sel-3 handler** (`0x08064c5a`), which opens the 4-item menu
  (Hamha / Hif-hif / Tack-Q / Digdig). Select the **4th item (Digdig)** → case 4
  (`0x08064c80`) sets WORDVAR34=144, WORDVAR35=144 and **RELOAD 14** → 2.14.
- Arrival in 2.14: WORDVAR34=144, WORDVAR35=144 px → **tile (18,18)**.
- **Caveat (provisional):** in 2.12 the brother intercepted Digdig (his "take me home"
  dialogue replaced the destination menu). The brother is still following (VAR110=3).
  He may intercept Digdig in 2.13 the same way. If the brother's dialogue appears
  instead of the 4-item menu, abandon this path and use the sel-2 Up-trigger.
  The word→sel-3 link itself is established by handler structure (see §3); the exact
  word-dispatch native was not traced.

### DOES NOT WORK — X on the ACTION tile at (28,22)

**Correction to the earlier working hypothesis.** Standing on the `0x0004` tile at (28,22)
and pressing X produces **sel-4, not sel-3** (Tile-A low 6 bits = 4; the pos_overlay
selector rule: mode bit 3 set + tileA & 0x3f != 0 → selector = tileA & 0x3f = 4).
The sel-4 handler (`0x08064c96`) opens the same 4-item menu, but its case 4 is the
**generic Digdig** (`0x08064ae1`: CALL `0x084ae8c1`, CALL `0x08057399`, loop) — **no reload**.
So X at (28,22) → menu → Digdig → nothing (the brother's Digdig behaviour / a plain dig),
and you stay in 2.13. Do not use it as the 2.14 route. The only menu whose Digdig case
reloads to 2.14 is the **sel-3** handler's menu (case 4 = `0x08064c80` → RELOAD 14),
and sel-3 is reached only via the Digdig **word**, not via any tile in 2.13
(there is no `0x0003` tile in the 2.13 map and no sel-3 record in 2.13).

---

## 1. The 2.13 attribute map (LZ77 blob `0x082aa8d4`, stride 48, 42 rows)

Decoded by `s213_a.py`: 4050 bytes = 2025 u16; trailing 9 u16s beyond 48×42 are `0xf000`.
Loaded on 2.13 entry by op-0x07 at `0x08064877` (blob `0x082aa8d4` → RAM `0x0201e2d0`).
FLAG234==1 diverts to `0x08064856`; live F234=0, so the load runs — this blob is authoritative
(the overlay TILE/SEL readings in 2.13 were inconsistent; the ROM blob wins).

Distinct values: `0xf000` (1587, solid), `0x0000` (355, open), `0x0401` (45),
`0xf880` (15), `0x0004` (15), `0x0008` (7), `0xf140` (1, at (28,0), meaning unknown).

Grid (48 wide; `#`=solid, `.`=open, digits=selector, `d`=ACTION sel-4, `h`=ACTION sel-8,
`?`=(28,0)):

```
     012345678901234567890123456789012345678901234567
  0  ################222222222222?###################
  1  ################################################
  2  ################################################
  3  ################################################
  4  ################################################
  5  ################################################
  6  ################################################
  7  ################################################
  8  ################################################
  9  ########222#####################################
 10  111..........################################...
 11  111ddddd.....###........#####################...
 12  111..........###........#####################...
 13  111...........###############################...
 14  111...........###############################...
 15  111........................##################...
 16  111.....................d..##################...
 17  111..............hhhhhhhd..##################...
 18  111.......................d..################...
 19  111.......................d..################...
 20  111.......................d.d..##############...
 21  111.........................d..##############...
 22  111.........................d..##############...
 23  111.........................d..##############...
 24  111.........................d..##############...
 25+ ################################################ (rows 25–41 all solid)
```

### Selector tile inventory (bit-level)

| Value | Kind | Sel | Tiles (feet coords, col,row) |
|---|---|---|---|
| `0x0401` | Tile A auto (bit 10, low6=1) | **1 → 2.12** | cols 0–2, rows 10–24 (45 tiles, west edge). Walking west onto col 2 fires it. Live-confirmed. |
| `0xf880` | Tile B auto (bit 11, bits 6–9 = 2) | **2 → 2.14** | **row 9, cols 8–10 (3 tiles)** — the accessible trigger; row 0, cols 16–27 (12 tiles) — **provisionally unreachable** (rows 0–9 are wall in this map; feet row 3 facing north is not a reachable stance). |
| `0x0004` | ACTION (no auto bits, low6=4) | **4** (X → menu, no reload) | (3–7,11), (24,16), (24,17), (26,18), (26,19), (26,20), (28,20), (28,21), **(28,22)**, (28,23), (28,24). 15 tiles. |
| `0x0008` | ACTION (no auto bits, low6=8) | **8** (cart → 2.16, oiled only) | row 17, cols 17–23 (7 tiles, the mine cart). |
| `0xf140` | — | — | (28,0) only. Bit 11 set, bits 6–9 = 1, low6 = 0. Meaning unknown; not a usable trigger. |

Walkable area: rows 10–24, cols 3–30ish. East strip cols 45–47 rows 10–24 is open
(`0x0000`) but walled off by solid cols 27–44 (provisionally unreachable).
North passage to rows 11–12 exists **only** via the west corridor (cols 3–12);
rows 13–14 at cols 16–23 are solid, so the central pocket (cols 16–23, rows 11–12)
is reached only from the west.

**Sel-2 trigger geometry (exact).** Tile B uses the facing lookahead: up/left/right = 3
tiles, down = 1 tile (`0x08467b98`/`0x08467ba8`). Facing north from feet row 12,
the lookahead tile is row 9. So: **feet (8, 9 or 10, 12), facing north, Up held** →
facing tile (8–10, 9) = `0xf880` → sel-2. Feet on row 11 facing north looks at row 8
(wall, `0xf000`, no bit 11) and does **not** fire. Feet on row 13 facing north looks at
row 10 (open `0x0000`) and does not fire. Row 12 is the only firing row.

---

## 2. The 2.13 dispatch (SWITCH n=8 at `0x08064689`, 1-based)

Targets: sel-1 → `0x08064af0`, sel-2 → `0x08064bc7`, sel-3 → `0x08064c5a`,
sel-4 → `0x08064c96`, sel-5 → `0x08064ceb` (shop), sel-6 → `0x080654c3`,
sel-7 → `0x0806554e`, sel-8 → `0x08065678` (cart).

2.13-rooted RELOAD/LOAD: LOAD 2 (`0x080646d4`, hub), LOAD 10 (`0x080646ea`, world map),
RELOAD 12 (`0x08064b76`, sel-1 → 2.12), RELOAD 14 (`0x08064c58` in the sel-2 Up path;
`0x08064c94` in the sel-3 menu case 4), RELOAD 16 (`0x08065927`, cart → 2.16).

### sel-2 handler `0x08064bc7` — BUTTON TEST (same shape as 2.12 sel-1/sel-2, v67)

- Native `0x1c 0x08049859` (button read → wordvar0), then 0x23/0x22 pairs using the
  shared term table (`0x0805749c`=A 0x01, `0x080574ac`=Start 0x08, `0x080574b4`=Select 0x04,
  `0x080574bc`=Up 0x40, `0x080574cc`=Left 0x20; predicate item `0x080574e4`, wordvar67 >= 1):
  - **Up (0x40)** → `0x08064c0e`: VAR97=10, VAR98=8, WORDVAR34=56, WORDVAR35=64,
    native `0x08049e11`, op 0x10, CALL `0x0805727e`, wait `0x18`, WORDVAR36=56,
    WORDVAR37=72, CALL `0x084aca30`, op 0x10, yield, `0x3c`, CALL `0x084a9fcc`,
    **RELOAD 14 at `0x08064c58`**. No VAR110 / VAR416 / flag gating on this path.
    Arrival coords (56,64) px → **tile (7,8)** in 2.14.
  - A (0x01) → `0x08064a8e`: CALL `0x084a9eee`, 0x24 menu (4 items, table `0x084aab26`,
    strings `0x084aab54`), SWITCH n=4 [`0x08064ab4`, `0x08064ac3`, `0x08064ad2`,
    `0x08064ae1`]. Case 4 (`0x08064ae1`) = **generic Digdig** (CALL `0x084ae8c1`,
    CALL `0x08057399`, loop) — NOT a reload.
  - Start (0x08) → `0x08064a46` (journal); Select (0x04) → `0x08064a6a` (Status);
    none → wait loop (no reload).
- **Prescription:** feet (8–10,12), facing north, **hold Up** (sustained keydown, not taps;
  use Tab fast-forward as for the 2.12 sel-1 exit — the emulator's ~3–6% frame rate
  otherwise misses the narrow window). Do NOT press X.

### sel-1 handler `0x08064af0` — BUTTON TEST (Left → 2.12)

- Left (0x20, stream `0x080574cc`) → `0x08064b37` → **RELOAD 12** (2.12).
  A/Start/Select branches mirror sel-2's. Live-confirmed (west walk-out, row 17).

### sel-3 handler `0x08064c5a` — the Digdig-word handler → 2.14

- CALL `0x084a9eee`, 0x24 menu (same 4-item table/strings as above),
  SWITCH n=4 [`0x08064ab4`, `0x08064ac3`, `0x08064ad2`, **`0x08064c80`**].
- Cases 1–3 are Hamha / Hif-hif / Tack-Q word actions (CALLs `0x084ad5f5` /
  `0x084ad6a0` / `0x084ad8bc` + CALL `0x0805738b`/`0x08057399`, then loop).
- **Case 4 (Digdig, `0x08064c80`):** WORDVAR34=144, WORDVAR35=144,
  CALL `0x084ae77c`, CALL `0x08057210`, **RELOAD 14 at `0x08064c94`**.
  Arrival coords (144,144) px → **tile (18,18)** in 2.14.
- How sel-3 is produced: there is **no** sel-3 tile and **no** sel-3 record in 2.13.
  Sel-3 is the Digdig **word**'s room handler — it is reached by using Digdig from the
  Ham-Chat word menu (same mechanism as the 2.8/2.1 Digdig return holes). The exact
  word-dispatch native was not traced in this session; the handler identity and its
  RELOAD 14 outcome are confirmed, the word→sel-3 link is by handler structure
  (labelled provisional only in mechanism, not in outcome).

### sel-4 handler `0x08064c96` — X on the `0x0004` ACTION tiles (NOT a 2.14 route)

- CALL `0x084a9eee`, 0x24 menu (same 4-item table), SWITCH n=4 [`0x08064ab4`,
  `0x08064ac3`, **`0x08064cbc`**, `0x08064ae1`].
- Case 3 (`0x08064cbc`) differs from sel-2/sel-3's case 3: 0x39, native `0x08049649`,
  VAR[1]>=112 → `0x08064cd9`, else CALL `0x084ad9e2` — a Tack-Q variant, no reload.
- Case 4 (`0x08064ae1`) = generic Digdig, no reload (same as the sel-2 A-target).
- So X on any `0x0004` tile (including (28,22)) opens this menu, and **no case reloads
  to 2.14**. This is the correction in §0.

### sel-5 (shop, `0x08064ceb`) and sel-8 (cart, `0x08065678`)

- Shop = sel-5 only (already traced; flags 687/684/685/708/699; bananas need flag 160).
- Cart (sel-8): Putput with Oilcan (flag 159) → flag 249=1; Gogo with 249==1 → **2.16**
  (RELOAD 16 at `0x08065927`); else "It's rusted and won't move." Oilcan flag 159 is
  **not** obtainable in 2.13/2.14 (only flag-159 write is `0x0805fafb`, root 2.9, sel-14
  shop) — the cart is not a route forward here.

### 2.13 entry (`0x08064650`)

- CALL `0x08064a20` (setup A: FLAG684=0, FLAG685=0, FLAG699=0 — clears shop state;
  FLAG127==1 → `0x08064a41`), CALL `0x08064723` (setup B: FLAG3=0, CALL `0x084a9f14`,
  entity placements, 0x14 map installs, FLAG234==1 → `0x08064856` else op-0x07 attr load
  at `0x08064877`), then 05 yield, 0x21 player loop, 0x41 VAR96 copy, VAR96==0 → dispatch
  (`0x08064689`), else SWITCH n=5.
- **The 2.13 entry does NOT set VAR40 or VAR416** (no 0x2d writes to either in setup A/B).
  VAR40=13, VAR416=2 persist from the 2.12 arrival (VAR40 is a native-maintained
  last-subscene register).

---

## 3. Record analysis — why no record overrides the 2.13 triggers

Disassembled the record machinery (`s213_k.py`, `s213_l.py`):

- Record layout (kb, confirmed): +0x00 ent u16, +0x02 sel u16, +0x04 shape
  (0=circle, nonzero=rectangle), +0x06 behaviour bits (bit 1 = physical collision,
  bit 0 = automatic trigger), +0x08/+0x0a offsets s16 (relative to the entity),
  +0x0c extent/radius u16, +0x0e extra extent s16.
- NPC scan `0x08007e28` (disassembled): iterates the 32 slots at `0x030021e0`; skips a
  record if its entity index exceeds the scene count, if behaviour bit 1 (physical
  collision) is set, or if the entity is inactive (entity+0x60 == 0). Shape 0 → circle
  test `0x08007ed4`; nonzero → rectangle test `0x08007fa0`. A hit fires **only** if
  A is pressed (action bit 0x08) OR behaviour bit 0 (automatic) is set. Our records
  have behaviour 0, so they are **X-gated only**; the AUTO tile path (walking + Up)
  can never be overridden by a record. First matching slot wins.
- Rectangle test `0x08007fa0` (disassembled, pixel units, player **origin** not feet):
  `rect_min_x = ent_px_x + offsetX − 40`, `rect_max_x = ent_px_x + extentX`,
  `rect_min_y = ent_px_y + offsetY − 32`, `rect_max_y = ent_px_y + extentY + 8`;
  hit iff `min_x <= player_origin_x < max_x` and `min_y <= player_origin_y < max_y`.
  Player origin = feet − (20,28) (pos_overlay.lua, confirmed).
- 0x0f PLACE-ENT (handler `0x080021c0`, disassembled): operand +0x01 = entity,
  +0x02/+0x03 = two bytes, +0x04/+0x06/+0x08 = three u16s → entity +0x18 (x px),
  +0x1c (z), +0x20 (y px) as 16.16 fixed point (u16<<16 + 0x8000); +0x0a..+0x0d =
  animation pointer/index. Entity struct stride `0x68`; x at +0x18, y at +0x20
  (pos_overlay.lua, poke-confirmed). So a 0x0f's position is (x, y) = (u16 at +0x04,
  u16 at +0x08).

Record pointer tables (shared 2.13/2.14; `s213_k.py`):

| Table | Effective list (stops at the ent-255 sentinel) |
|---|---|
| `0x080674c0` | [ent 16 sel 5 beh 2 (collision, ignored), ent 16 sel 5 beh 0 rect off (0,16) ext (32,24), ent 19 sel 4 beh 2 (ignored), ent 19 sel 4 beh 0 rect off (0,16) ext (40,24)] |
| `0x080674d4` | [ent 19 sel 4 beh 2, ent 19 sel 4 beh 0 rect off (0,16) ext (40,24)] |
| `0x080674e0` | [ent 28 sel 7 beh 2, ent 28 sel 7 beh 0 rect off (0,8) ext (40,32)] |

The 2.14 0x20s reference these tables directly (`0x080673d9`→`0x080674c0`,
`0x080673fb`/`0x080667cb`→`0x080674d4`, `0x0806740e`/`0x08067430`→`0x080674e0`);
which one is active depends on VAR416/VAR125 (reads at `0x080673c5` VAR416==2,
`0x080673cf` VAR416==4, `0x080673a2`/`0x080673bb` VAR125>=2). The 2.13 0x20s
(`0x08064941` ents 10,13,0,12; `0x08064980` ents 10,13,0,0; `0x08064997` ents 10,0,0,0)
carry reclist field 0 (pointer-register indirection).

Entity placements (0x0f) relevant here:

- **ent 16 (shop boy), 2.13:** `0x080648a5` `0f 10 01 72 38 00 00 00 48 00 …` →
  **(x=56, y=72) px = tile (7,9)**. (Two alternates at `0x080648bd`/`0x080648d5`,
  same coords, different animation.)
- **ent 19 and ent 28 are NOT placed in 2.13** (no 2.13-rooted 0x0f for either;
  whole-ROM scan in `s213_l.py`). Their records are therefore **inactive in 2.13**
  (entity+0x60 == 0 → skipped by the scan). Only the shop boy's record can fire in 2.13.
- ent 19 **is** placed in 2.14: `0x08067180` etc. → (112,88) px = **tile (14,11)**.
  ent 16 in 2.14: `0x08067172` → (112,112) px = **tile (14,14)**. ent 28 is not
  placed in 2.14 either.

Shop boy's interaction rect in 2.13 (record `0x08067480`, ent 16, off (0,16), ext (32,24),
entity (56,72)): px x [16,88), y [56,104) = tiles x [2,11), y [7,13).
Player origin at feet (28,22) is px ~(207,151) — far outside. So **X at (28,22) is not
overridden by any record**; it cleanly produces the tile selector sel-4 (see §2).
The boy's rect also does **not** cover the sel-2 trigger (8–10,12) — but the trigger is
AUTO (no X), so the rect is irrelevant there anyway. The boy's *proximity* dialogue
(a separate NPC behaviour, not the record) is what the player will meet on the way in.

---

## 4. The 2.14 entry (`0x08065c60`)

- CALL `0x08066dfa` (setup A), CALL `0x08066ea5` (setup B), 05 yield, 0x21 player loop,
  0x41 VAR96 copy, VAR96==0 → dispatch SWITCH n=10 at `0x08065c99`, else SWITCH n=5.
- Dispatch (1-based): sel-1 → `0x08065e6b`, sel-2 → `0x08065e17`, sel-3 → `0x08065d54`,
  sel-4 → `0x08065ef3` (Liber-T), sel-5 → `0x08065eb7`, sel-6 → `0x08065fce`,
  sel-7 → `0x08065f87`, sel-8 → `0x08065e91`, sel-9 → `0x08065e23`, sel-10 → `0x08065fdd`.
- 2.14-rooted LOAD/RELOAD: LOAD 2 (`0x08065cf0`, hub), LOAD 10 (`0x08065d0a`, world map),
  RELOAD 13 (`0x08065e15`, →2.13, reached when VAR416>=2), RELOAD 15 (`0x08065e21`,
  sel-2 → 2.15), RELOAD 20 (`0x080669a6`, →2.20 — see §6).
- **No 0x07 attr-map load is rooted in 2.14.** The 2.14 attribute map blob was therefore
  **not pinned statically** in this session (the RELOAD loads it via the scene-descriptor
  path, not a walked 0x07). The 2.14 selector tiles are given below from the dispatch
  + record analysis, not from a decoded 2.14 blob — treat exact 2.14 *tile* coordinates
  as provisional; the *handler* mapping (which sel does what) is traced.
- 2.14 0x20 record inits use the shared tables (§3) with coll `0x0201e2d0`.

### VAR40 / VAR416 on arrival from 2.13

- **VAR40:** the 2.14 entry does not write it. It persists as the native last-subscene
  register (13 on arrival from 2.13; it becomes 14 when leaving 2.14 — which is what
  the 2.20 Lovedove prologue reads).
- **VAR416 (the Liber-T local counter):** set on entry by **setup A** (`0x08066dfa`),
  from **VAR125** (byte var 125, `0x02003a0d`):
  - FLAG234==1 → skip setup A (live F234=0, so setup A runs). FLAG724=0.
  - VAR125 >= 2 → `0x08066e2c` (FLAG472==0 or FLAG165==1 → `0x08066e45`; else FLAG723=1),
    then tail `0x08066e49` sets **VAR416=0** and dispatches on VAR125 (SWITCH n=8 at
    `0x08066e50`) to set VAR429 = VAR125−1 (targets `0x08066e77`/`0x08066e80`/
    `0x08066e89`/`0x08066e92`/`0x08066e9b` set VAR429 = 0/1/2/3/4).
  - VAR125 == 1 → `0x08066e23` sets VAR416=4, then the same tail (which re-sets VAR416=0
    and dispatches on VAR125 — the net VAR416 on a VAR125==1 entry is **4 via the
    VAR125 SWITCH path**, not 0; the two writes interact and the SWITCH-target behaviour
    is what the live overlay will show).
  - VAR125 == 0 → VAR416=0.
  - **Live expectation:** VAR125 is most likely **0** (first 2.14 visit; VAR125 is only
    written in 2.14-rooted code — `0x08066798`=1, `0x080669a2`=2, `0x08066a08`=3,
    `0x08066af6`=8 — plus `0x08066c88`=7 rooted in 2.8, which the player may or may not
    have triggered). So **VAR416 should arrive as 0** and the player must do all 4 steps
    (§5). **Verify live:** read VAR125 (`0x02003a0d`) and VAR416 (`0x02003b30`) on arrival;
    if VAR416 is already 4, skip to the Liber-T step.

### Spawn points in 2.14

- Via sel-2 Up-trigger: WORDVAR34=56, WORDVAR35=64 px → **tile (7,8)**.
- Via sel-3 Digdig: WORDVAR34=144, WORDVAR35=144 px → **tile (18,18)**.
- NPCs in 2.14 (0x0f): ent 19 at **tile (14,11)** (sel-4, Liber-T), ent 16 at
  **tile (14,14)** (sel-5, the counter-step NPC). Both are east/south-east of the (7,8)
  spawn and north-west of the (18,18) spawn.

---

## 5. Liber-T — the 2.14 sel-4 handler and the VAR416 counter

### sel-4 handler `0x08065ef3` (Liber-T)

- VAR[18]=19.
- **VAR416 < 4** (`0x08065ef7`, 0x32) → `0x08065f2f`: CALL `0x084a9eee`, 0x24 menu
  **4 items** (same table/strings as the 2.13 menu), SWITCH n=4 [`0x08065f55`,
  `0x08065f5f`, `0x08065f69`, `0x08065f78`] — the **blocked** menu (no Pakapaka, no Liber-T).
- **VAR416 >= 4** → CALL `0x084a9eee`, 0x24 menu **6 items** (table/strings `0x08067506`),
  SWITCH n=6 [`0x080660cd`, `0x0806619d`, `0x08066200`, `0x080662be`, **`0x08066355`**,
  `0x080663f0`].
- **Case 5 = Pakapaka (`0x08066355`):** WORDVAR34=112, WORDVAR35=112, WORDVAR36=56,
  WORDVAR37=88, WORDVAR38=136, WORDVAR39=120, VAR225=1, VAR226=4, 0x26 natives,
  wait loop on VAR225/VAR226, CALL `0x084b0014`, WORDVAR42=40, 0x10, 0x02,
  NATIVE `0x080187e5`, CALL `0x084ac149`, then JMP `0x08066832` → **VAR416=5**.
  This is the Pakapaka (word 69) → Liber-T step via the word-learn mechanism
  (confirmed: case 5 is the Pakapaka lesson; Liber-T follows from learning it).
  After VAR416=5 the flow falls through into the 2.14→2.20 chain (§6).

### How VAR416 increments 0 → 1 → 2 → 3 → 4 (the 4 steps)

VAR416 writes in 2.14-rooted code: `0x080664c8`=1, `0x08066502`=2, `0x08066794`=3,
`0x080667b3`=4, `0x08066832`=5, plus setup-A `0x08066e1a`=0, `0x08066e23`=4,
`0x08066e49`=0. VAR416 reads: `0x08065e07` (>=2 → RELOAD 13), `0x08065ebb` (==2 → loop),
`0x08065ef7` (<4 → blocked), `0x0806648e` (==1), `0x080673c5` (==2), `0x080673cf` (==4).

- **Steps 1–2 — sel-5 menu case 5** (`0x0806634b`, reached by X-ing the sel-5 NPC,
  ent 16 at tile (14,14) in 2.14; sel-5 handler `0x08065eb7` opens the 6-item menu):
  case 5 CALLs `0x0806648e`:
  - If VAR416 != 1: WORDVAR34=40, WORDVAR35=112, WORDVAR36=80, WORDVAR37=112,
    VAR225=3, VAR226=4, CALLs, CALL `0x08066577`, then **VAR416=1** (`0x080664c8`).
  - If VAR416 == 1 → `0x080664d1`: WORDVAR34=72, WORDVAR35=112, WORDVAR36=112,
    WORDVAR37=112, VAR225=3, VAR226=4, CALLs, CALL `0x080665a8`, then **VAR416=2**
    (`0x08066502`).
  - So: **use the sel-5 6-item menu's 5th item twice** → VAR416 0→1→2.
  - The sel-5 menu's other cases: 1 = Hamha (`0x080660a4`), 2 = CALL `0x084b3095`
    (`0x08066155`), 3 = CALL `0x08066420` (`0x080661f6`), 4 = CALL `0x084ae6de`
    (`0x080662c8`), 6 = CALL `0x0805ec0c` (`0x080663f0`). Only case 5 advances the counter.
  - Note the sel-5 handler itself gates on VAR416==2 (`0x08065ebb` → loop back to the
    dispatch) — the second use (VAR416==1→2) is the last one that goes through the
    `0x0806648e` path cleanly; watch the overlay to confirm each increment lands.
- **Steps 3–4 — the shared tail `0x08065fec`** (reached from the sel-6 handler
  `0x08065fce`, the sel-9 handler `0x08065e23`, and the sel-10 handler `0x08065fdd`):
  CALL `0x08057240`, CALL `0x0805727e`, then **VAR[56]=1** (`0x08065ff9`),
  VAR[12]=0, WORDVAR[55]=32, VAR[228]=10, VAR[232]=3, VAR[231]=3, natives,
  then CALL `0x08066781`, then back to the dispatch loop.
  - `0x08066781` sets VAR[18]=19, **VAR416=3** (`0x08066794`), **VAR125=1**
    (`0x08066798`), does a 0x35/0x0b/0x20 sequence (record-list init to `0x080674d4`),
    then **VAR416=4** (`0x080667b3`), VAR230=0, and returns.
  - So triggering **any one of sel-6, sel-9 or sel-10** advances VAR416 2→3→4 in one
    go **and** sets VAR56=1 (arming the Clubhouse love-note cutscene — this is the
    "2.14 sets var 56 = 1" from the earlier trace) and VAR125=1.
  - Which tile/NPC produces sel-6/9/10 in 2.14 was **not pinned** in this session
    (the 2.14 attr blob was not decoded; see §4). The sel-9 handler calls `0x08066702`
    (places ent 15, dialogue), sel-6/sel-10 are a bare 0x3c native then the tail.
    **Live procedure:** after VAR416=2, interact (X) with the NPCs/tiles in 2.14
    other than the sel-4/sel-5 NPCs and watch VAR416 in the overlay; when it jumps
    to 4 (and VAR56 becomes 1), that trigger is found. This is the one step whose
    exact tile is provisional.
- **Step 5 — Liber-T:** X the sel-4 NPC (ent 19, tile (14,11)) → sel-4 handler →
  VAR416>=4 → 6-item menu → **case 5 (Pakapaka)** → VAR416=5 → Liber-T learned →
  automatic chain to 2.20 (§6).

### Other 2.14 dispatch handlers (for orientation)

- sel-1 (`0x08065e6b`): 4-item menu (cases Hamha/Hif-hif/Tack-Q/Digdig-generic).
- sel-2 (`0x08065e17`): CALL `0x084aba08`, CALL `0x084a9fcc`, **RELOAD 15** (→2.15).
- sel-3 (`0x08065d54`): button test (Up stream `0x080574c4` → `0x08065d96`;
  A → `0x08065e45`; Start → `0x08065d0c`; Select → `0x08065d30`).
- sel-5 (`0x08065eb7`): VAR[18]=16; VAR416==2 → loop; else 6-item menu (the counter menu).
- sel-7 (`0x08065f87`): VAR[18]=16; VAR125==2 → `0x08065f9e`; else a 0x22 predicate;
  then 4-item menu.
- sel-8 (`0x08065e91`): 4-item menu.
- sel-9 (`0x08065e23`): native `0x08020769`, CALL `0x08057240`, CALL `0x0805727e`,
  CALL `0x08066702`, then JMP to the shared tail `0x08065fec`.

---

## 6. The route 2.14 → 2.20 → 2.11 → 2.1 → world map

### 2.14 → 2.20 — automatic on Liber-T completion

- The Pakapaka case (sel-4 menu case 5, `0x08066355`) JMPs to `0x08066832` (VAR416=5)
  and **falls through** the routine at `0x08066840`–`0x080669a6` (places ent 18/20,
  dialogue, FLAG233 set/cleared, VAR118=65, movement WORDVARs). No CALL/JMP targets
  that block directly; it is entered by fall-through from the Pakapaka case.
- The block ends: **VAR[125]=2** (`0x080669a2`), **RELOAD 20** (`0x080669a6`) → 2.20.
- So **there is no separate "walk to the 2.20 exit" step**: completing Liber-T
  (selecting Pakapaka) loads 2.20 directly. (This matches the earlier trace that
  "2.14 → 2.20 is a direct load for Lovedove".)

### 2.20 — Lovedove prologue (VAR40==14), then exit to 2.11

- Entry `0x0806b170` (scene descriptor: scene 2 table `0x08466a00`, subscene 20 desc
  `0x08466b40`, entry `0x0806b170`). CALLs setup, 05 yield, 0x21 loop, 0x41 VAR96.
  VAR96==4 → `0x0806b22f`; ==2 → `0x0806b484`; ==3 → `0x0806b471`.
  Dispatch SWITCH n=25 at `0x0806b1a7`.
- **Lovedove prologue:** VAR40==14 read at `0x0806b2bd` → `0x0806b2cc`: VAR[123]=4
  (then VAR123==5 → `0x0806b2df`, else `0x0806b2e3`). On arrival from 2.14, VAR40=14
  (native last-subscene register = the subscene just left), so the prologue fires and
  Lovedove is delivered in 2.20. **No Liber-T prerequisite on the Lovedove prologue
  itself** — the gate is VAR40==14, i.e. "arrived from 2.14" (and VAR40 is a shared
  register, so never encode "VAR40==14 ⇒ visited 2.14" as a general rule).
- **2.20 → 2.11:** dispatch sel-2 (`0x0806b578`): native `0x080498f5`, then
  **FLAG[13]==1** → `0x0806b58a` → 0x3b, CALL `0x084aba08`, 0x02, CALL `0x084a9fcc`,
  **RELOAD 11** (`0x0806b59a`) → 2.11. If FLAG13==0, sel-2 loops back (`0x0806b20d`)
  and does nothing.
  - **FLAG13 gate (live check):** there is **no 0x46 script write to FLAG13 anywhere
    in the walked ROM** — it is set by native code, most likely by the Lovedove
    lesson/prologue sequence. After Lovedove is learned in 2.20, **verify FLAG13 live**
    (flag 13 = byte 1, mask `0x20` of `0x03002170`) before relying on the sel-2 exit.
    If FLAG13 is 0 after Lovedove, the sel-2 exit will not fire — report that rather
    than forcing it. (For reference, sel-1 in 2.20 → RELOAD 2 → 2.2; sel-3 → a 4-item
    menu.)
  - The exact 2.20 tile that produces sel-2 was not decoded in this session (no 2.20
    attr blob walk); the handler and its FLAG13 gate are traced. The parent has walked
    2.20 before (Hamlift sunflower), so the room's exits are live-known; use the overlay
    SEL to find the sel-2 tile.

### 2.11 → 2.1

- Entry `0x080625f0`. Dispatch SWITCH n=8 at `0x0806263e` (1-based).
  2.11-rooted LOAD/RELOAD: LOAD 2 (`0x08062699`, hub), LOAD 10 (`0x080626aa`, world map),
  RELOAD 1 (`0x08062728`, →2.1), RELOAD 17 (`0x08062743`, →2.17), RELOAD 20 (`0x0806275e`, →2.20).
- By handler adjacency (each RELOAD is the last command of the preceding sel handler):
  **sel-2 → RELOAD 1 (→2.1)**, sel-3 → RELOAD 17 (→2.17), sel-4 → RELOAD 20 (→2.20).
  The sel-2 handler (`0x0806270f`) is CALL `0x084aa569` + SWITCH n=2; the sel-3 handler
  (`0x0806272a`) is CALL `0x084aa5df` + SWITCH n=2. The parent has walked 2.11→2.1
  before (north exit / log crossing); use the overlay SEL to confirm the sel-2 tile
  live. No VAR/flag gate was found on the 2.11 sel-2 → RELOAD 1 path.

### 2.1 → world map (the Digdig return hole)

- Entry `0x080574f8`. Dispatch SWITCH n=6 at `0x08057531` (VAR96==0 path).
  2.1-rooted LOAD/RELOAD: LOAD 2 (`0x08057585`, hub), LOAD 10 (`0x080575a2`, world map),
  LOAD 10 (`0x08057955`, in the sel-1 handler — the return hole), RELOAD 11 (`0x08057a15`, →2.11).
- **Sel-1 handler** (`0x080578b4`): CALL `0x084a9eee`, 0x24 menu (4 items),
  SWITCH n=4 [`0x0805788c` (Hamha), `0x080578da` (Hif-hif), `0x080578e9` (Tack-Q),
  `0x080578f3` (Digdig)].
- **Case 4 = Digdig (`0x080578f3`):** FLAG[16]==0 → `0x0805792b`; **FLAG[235]==1** →
  `0x0805792b`; else CALL `0x084b4567` + VAR126 check + a text (blocked).
  At `0x0805792b`: 0x23s, CALL `0x084ae77c`, 0x0b, CALL `0x084aa220` (shared routine),
  native `0x08020769`, VAR[37]=4, **LOAD 10** (`0x08057955`) → **world map**.
- **Gate: FLAG16==0 OR FLAG235==1. Live FLAG235==1** (Oxnard reunited), so the return
  hole works. This is the known 2.1 return patch (feet row 33; mound anchor (11,33)).
- From the world map: Sunny → 2.0 hub-menu bypass (choice 4 → RELOAD 10 → 2.10) →
  Arnie reunion (see the q210 trace; the hub menu needs VAR15==0 + FLAG2==1).

### Full chain (traced)

```
2.13 --sel-2 Up (8-10,12) N / Digdig word->sel-3 menu case4--> 2.14 (spawn (7,8) / (18,18))
2.14 --sel-5 menu case5 x2 (VAR416 0->1->2)--> --sel-6/9/10 tail (VAR416 2->3->4, VAR56=1, VAR125=1)-->
     --sel-4 menu case5 Pakapaka (VAR416=5, Liber-T)--> RELOAD 20 (auto)--> 2.20
2.20 --Lovedove prologue (VAR40==14)--> --sel-2 (FLAG13==1) RELOAD 11--> 2.11
2.11 --sel-2 RELOAD 1--> 2.1
2.1  --sel-1 Digdig case4 (FLAG235==1) LOAD 10--> world map
world map --> Sunny --> 2.0 hub menu choice 4 --> 2.10 --> Arnie reunion
```

No step in this chain is gated on Liber-T except the sel-4 menu itself (VAR416>=4 for
the 6-item Pakapaka menu). In particular, the 2.20 Lovedove prologue is gated only on
VAR40==14 (arrival from 2.14), not on Liber-T, and the 2.11/2.1 exits carry no
VAR/flag gate beyond the 2.1 return hole's FLAG16/FLAG235 (satisfied live).

---

## 7. Best live sequence from the current state (feet ~(28,22), 2.13)

1. **Do not X at (28,22)** (sel-4 menu, no reload — §0/§2).
2. Walk west along row 20–22 to col ~10, then north through cols 8–12 to **row 12**.
   Expect the shop boy's dialogue on the way in (his zone is rows 5–16, cols 7–25);
   advance it with Tab + sustained X holds, then re-position.
3. At **feet (8, 9 or 10, 12), facing north, hold Up + Tab** → sel-2 → RELOAD 14 → 2.14.
   Save a checkpoint on arrival in 2.14 (note VAR125/VAR416 from the overlay).
   If the Up-trigger will not fire, fall back to the Digdig word (sel-3 → menu → 4th item);
   if the brother intercepts Digdig, return to the Up-trigger.
4. In 2.14, find the sel-5 NPC (ent 16, tile (14,14)): X near him → 6-item menu →
   **5th item** → VAR416=1. Repeat → VAR416=2. (Confirm each increment in the overlay;
   the overlay VAR416 address `0x02003b30` is verified.)
5. Trigger sel-6/9/10 (interact with the other NPCs/tiles in 2.14) until VAR416=4 and
   VAR56=1. (Exact tile provisional — §5.)
6. X the sel-4 NPC (ent 19, tile (14,11)) → 6-item menu → **5th item (Pakapaka)** →
   Liber-T (VAR416=5) → the game **auto-loads 2.20**. Save a checkpoint in 2.20.
7. In 2.20, let the Lovedove prologue run (VAR40==14). Verify FLAG13 (byte 1 mask 0x20)
   is set, then use the sel-2 exit → RELOAD 11 → 2.11. Save a checkpoint.
8. In 2.11, use the sel-2 exit → RELOAD 1 → 2.1.
9. In 2.1, go to the return patch (feet row 33), use Digdig → menu → 4th item (Digdig)
   → LOAD 10 → **world map**. Save a checkpoint on the world map.
10. World map → Sunny → 2.0 hub-menu bypass choice 4 → 2.10 → Arnie reunion
    (var110==3; X Arnie's tile, sel-4 → Hamigos, selector 2, flag 240, var110=0,
    reload 2.9). Save a named checkpoint at the reunion.

---

## 8. Provisional / unproven items (do not treat as traced fact)

- **2.14 attribute map blob:** not decoded (no 0x07 rooted in 2.14). The exact 2.14
  tiles producing sel-5/sel-6/sel-9/sel-10 and the 2.20 sel-2 tile are therefore
  provisional; the handler→outcome mapping for those selectors is traced, and the
  record-entity positions (ent 16 at (14,14), ent 19 at (14,11) in 2.14) are traced
  from 0x0f placements.
- **Digdig word → sel-3 link:** the sel-3 handler and its RELOAD 14 are confirmed;
  the word-dispatch native that produces selector 3 from the Digdig word was not
  traced. Consistent with the 2.8/2.1 Digdig return holes.
- **Brother intercepting Digdig in 2.13:** observed in 2.12 (Digdig → brother's dialogue
  instead of the destination menu). Whether he intercepts in 2.13 is untested.
- **FLAG13 (2.20→2.11 gate):** no script writer exists in the walked ROM; assumed
  native-set by the Lovedove sequence. Must be verified live in 2.20.
- **VAR125 on 2.14 entry:** expected 0 (first visit) → VAR416=0, but VAR125=7 is
  written by a 2.8-rooted routine (`0x08066c88`) the player may have triggered, and
  the setup-A VAR125==1 → VAR416=4 path interacts with the VAR125 SWITCH tail.
  Read VAR125/VAR416 live on arrival rather than assuming.
- **2.14 row-0 sel-2 tiles (cols 16–27) and the `0xf140` tile at (28,0):** unreachable /
  unknown meaning; not a route.
- **Menu item names:** the 0x24 menu string tables (`0x084aab54`, `0x08067506`) are in
  the undecoded `00 1a` format; item identities are inferred from the case CALL
  targets (word-use natives `0x084ad5f5`/`0x084ad6a0`/`0x084ad8bc`/`0x084ae8c1` and
  the Pakapaka case), not from decoded strings.
- **0x1a/0x1b text pointers** are at operand offset +2 (a flag byte precedes the u32),
  not +1 — earlier `txt()` calls in `s213_i.py`/`s213_n.py` that used +1 misread them.
  No conclusion in this report depends on a decoded text string.

---

## 9. Corrections to earlier working hypotheses

- **X at (28,22) → 2.14 is WRONG.** It yields sel-4 → generic Digdig menu, no reload.
  The 2.14 Digdig route needs the sel-3 handler, reached only via the Digdig word.
- **The 0x0004 tiles are sel-4, not sel-3.** (Low 6 bits = 4.) The task brief's
  "sel 3 Digdig → 2.14 (exact live tiles unpinned)" conflated the dispatch sel-3
  handler with the ACTION tiles; they are different selectors reached by different means.
- **The sel-3 and sel-4 handlers share the same 4-item menu table but differ in case 4**
  (sel-3 case 4 → RELOAD 14; sel-4 case 4 → generic Digdig) and in case 3
  (sel-3 case 3 = Tack-Q `0x084ad8bc`; sel-4 case 3 = a VAR1-gated variant at `0x08064cbc`).
  The menu alone does not identify the handler — the selector that opened it does.
- **2.14→2.20 is not a separate walk-to-exit step.** It fires automatically as the
  fall-through tail of the Pakapaka/Liber-T case (VAR125=2 → RELOAD 20).
- **2.11→2.1 is sel-2 (RELOAD 1), not sel-3.** (Sel-3 → 2.17, sel-4 → 2.20.)
  In 2.20, **sel-2 → 2.11** (RELOAD 11, FLAG13-gated) and sel-1 → 2.2 — the RELOADs sit
  at the end of the *preceding* sel handler, so handler adjacency (not the SWITCH
  target address alone) identifies the exit.
- **Record geometry is pixel-based and relative to the entity, tested against the
  player's origin** (rect test `0x08007fa0`: min = ent + offset − (40,32),
  max = ent + extent + (0,8)). The earlier "rect in tile coords" reading of the 2.9
  records happened to match live because ent 27's placement made the numbers coincide;
  the pixel/origin form is the correct general rule (disassembled).
- **0x0f position is (x, y) = (u16 at +0x04, u16 at +0x08)**, with a z/height u16 at
  +0x06 stored at entity+0x1c. (Entity x at +0x18, y at +0x20 — pos_overlay.lua.)

## 10. Script inventory (all in `~/workspace/hamtaro/`)

- `s213_a.py` — 2.13 attr blob decode + grid + selector inventory.
- `s213_b.py` — 2.13 dispatch, sel-2/sel-3 handlers, entry, 0x20 list (draft).
- `s213_c.py` / `s213_d.py` — (superseded drafts; see the report for final numbers).
- `s213_e.py` — 2.13-rooted 0x20 commands (full 18 bytes; reclist field = 0, register indirection).
- `s213_f.py` — 2.13 post-attr-load routine + flag-234 branch + CALLers into the 0x20 area.
- `s213_g.py` — record-struct scan (2.13 neighbourhood) + pointer-table references.
- `s213_h.py` — 2.14 entry/dispatch/sel-4 (Liber-T) walk.
- `s213_i.py` — 2.14 setup A/B, sel-4 blocked path, menu case 5 (Pakapaka), VAR416 writes.
- `s213_j.py` — 2.14 0x20s (real reclist pointers), VAR125 reads/writes, setup-A branches,
  all 2.14 sel handlers.
- `s213_k.py` — record pointer tables `0x080674c0`/`0x080674d4`/`0x080674e0` (correct layout),
  VAR125 SWITCH targets, CALLers into the VAR416 region.
- `s213_l.py` — 2.13 sel-4/sel-3 handlers, menu case 3/4, 0x0f ent 19/28 whole-ROM scan.
- `s213_m.py` — sel-4 case 3, generic Digdig case 4, menu-string attempt, 2.14→2.20 caller search.
- `s213_n.py` — 2.14→2.20 block raw bytes, menu-case area, VAR416-increment routines.
- `s213_o.py` — VAR416==1 branch, menu cases 1–6 (sel-1/sel-5), 2.20/2.11/2.1 entries + LOAD/RELOAD lists,
  scene-2 descriptor table.
- `s213_p.py` — 0x08066781 caller context, 2.20 entry/dispatch/VAR40==14, 2.11 entry, 2.1 entry.
- `s213_q.py` — VAR56=1 routine callers, 2.20 sel-2/sel-3, 2.20 prologue, 2.11 sel-3,
  2.1 sel-1, 2.14 long routine toward 2.20.
- `s213_r.py` — shared tail `0x08065fec` (VAR56=1), 2.20 sel-2 FLAG13 branch, 2.11 sel-2,
  2.1 sel-1 cases, FLAG13 read/write census, 2.14→2.20 caller search.
- Disassembly (Capstone) of: 0x0f handler `0x080021c0`, 0x0f position setter `0x0800af00`,
  NPC scan `0x08007e28`, circle test `0x08007ed4` (partial), rectangle test `0x08007fa0`
  — done inline in exec calls, not saved as separate scripts.
