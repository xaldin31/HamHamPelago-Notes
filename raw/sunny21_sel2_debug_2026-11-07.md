# Sunny Peak 2/1 → 2/11 (SEL=2, FACE-2) — debug — 2026-11-07

**Task:** resolve the live blocker where pinning Hamtaro to (col 40, row 27)
facing north and holding UP gives sel=0 (no 2/1 → 2/11 exit), and pinning
directly onto (col 40, row 26) also gives sel=0. Read-only static analysis
with hamtools (`g11_lib.py`) and the base ROM at
`~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`. No emulator,
BizHawk, savestate, or ROM touched.

**Current state (parent, 2026-11-07 ~17:48 EST):** Sunny Peak 2/1 free roam
(scene 2, sub 1, pc `0x08057504`). VAR107=1, FLAG117=0. The pin works (it
moved Hamtaro visibly to (10,30); diag confirms pin values). The SEL-1
Digdig → world-map attempt also failed live (menu closed, stayed in 2/1).

---

## Verdict — the Tile B lookahead is asymmetric: north/left/right are 3 cells, down is 1 cell

The route report (`sunny21_to_27_route_2026-11-07.md`) assumed the facing
tile is **one cell** in the facing direction. That is only true for **south**.
The tile-selector native decodes to:

| Facing | Tile B (facing tile) = feet cell + |
|---|---|
| North (up) | **(0, −3)** — three cells north |
| South (down) | **(0, +1)** — one cell south |
| West (left) | **(−3, 0)** — three cells west |
| East (right) | **(+3, 0)** — three cells east |

So the route report's Leg 1 pin was wrong, and so was its alternate:

- Report pin (row 27, col 40) facing north reads Tile B **(40, 24)** — row 24
  is all `0xf000` wall → sel=0. **This is exactly the live failure.**
- Report alt pin (row 28, col 3) facing north reads Tile B **(3, 25)** — row
  25 is all `0xf000` → sel=0. Also wrong.
- Pinning directly onto (40, 26) reads Tile B **(40, 23)** → sel=0. Also
  explains the second live failure.

**Correct stand cell: pin file `3 30` (col 3, row 30), facing north.**
Tile B = (3, 30−3) = **(3, 27) = FACE-2 (`0xf880`) → sel=2**. Row 30, col 3
is a plain walkable tile (`0x0000`), so no wall-teleport is needed. Keep the
pin ON while holding UP (see §3 for why). Alternative, if (3,30) is ever
blocked: pin file `40 29` (col 40, row 29 — a `0xf000` wall tile the pin can
still place Hamtaro on) facing north → Tile B = (40, 26) = FACE-2 → sel=2.

**The 2/1 attr map itself is correct** — the FACE-2 census in the route
report stands (§1). Only the facing-lookahead assumption was wrong. All
other legs of the route (2/11→2/17→2/18→2/19→2/6→2/7 and the return legs)
use AUTO/ACT tiles, which are read from the **feet** tile (Tile A) and are
unaffected by this — see §6.

---

## 1. The 2/1 attr map is confirmed — FACE-2 is where the report says it is

- The 2/1 attr map is installed by **op 0x07 (LZ77 decompress) at
  `0x0805778e`**: `[07][src 0x08271790][dst 0x0201e2d0]`. It is reached on
  every 2/1 entry (flow from `0x08057737` converges there; `BRFLAG flag729`
  also jumps straight to it). Probe `s2x_a.py` §2, `s2x_g.py` §1.
- Blob `0x08271790` decompresses to 4050 bytes = 2025 u16s = 45×45.
  **FACE-2 (`0xf880`) exact locations (col,row):**
  `(34,26) (35,26) (36,26) (37,26) (38,26) (39,26) (40,26) (41,26) (42,26)
  (43,26) (44,26) (0,27) (1,27) (2,27) (3,27) (4,27) (5,27) (6,27) (7,27)`
  — 19 tiles. Probe `s2x_a.py` §3.
- Values at the live-test coords: `(40,26)=0xf880` FACE-2; `(40,27)=0x0000`
  (walkable); `(3,27)=0xf880` FACE-2; `(3,28)=0x0000`; `(40,25)=0xf000`;
  `(40,29)=0xf000`; `(3,30)=0x0000` (walkable). Probe `s2x_a.py` §4,
  `s2x_g.py` §3.
- Full 2/1 selector census (base blob, stride 45): ACT-1 at rows 33–35 cols
  8–16 (the SEL-1 menu tiles — consistent with the live SEL-1 menu opening
  at pin (12,34)); ACT-3 row 36 cols 36–41; ACT-4 at (18,31) (21,32)
  (24,33); ACT-5 rows 34–35 cols 17–26; ACT-6 row 36 cols 13–15; FACE-2 as
  above. **No AUTO tiles exist in 2/1 at all.** Probe `s2x_a.py` §5.
- Grid rows 24–31: rows 24–25 are all `0xf000`; row 26 is `0xf000` except
  cols 34–44 (FACE-2); row 27 is FACE-2 at cols 0–7, `0xf000` at cols 8–35,
  walkable at cols 36–44; row 29 is walkable at cols 0–14 and 42–44,
  `0xf000` at cols 15–41; row 30 is walkable at cols 0–17, `0xf000` at cols
  18–44; row 31 is walkable at cols 1–17 (col 0 is `0xf000`, col 18 is
  ACT-4). Probe `s2x_a.py` §6–7, `s2x_g.py` §3.
- No OP35 installs the 2/1 map (the OP35s in the 2/1 setup are all VRAM
  graphics installs, dst `0x60xxxxxx`); the install is the op 0x07 above.
  The route report's "OP35 in the 2/1 setup at 0x08057564" is not an OP35
  (nothing at that address is an OP35) — the install is op 0x07 at
  `0x0805778e`. Minor attribution correction; the blob itself is right.

## 2. The tile selector, decoded — Tile B lookahead (the crux)

Native `0x0800761c` (called from OP41 via the main loop), disassembled with
capstone Thumb. Probes `s2x_b.py` §3, `s2x_c.py`, `s2x_d.py`.

**Call signature:** `native(arg0, arg1)` where `arg0 & 8` = A-pressed flag and
`arg1` = entity index for the position source. It reads:
- Position from entity(arg1): pixel X = `(ent.x + ent.vx) >> 16`, pixel Y =
  `(ent.y + ent.vy) >> 16` (entity **origin**, top-left of the sprite).
- Direction from the **player** entity (index byte at `0x03002bfc`):
  helper `0x0800772c` returns `(ent[0x60] − 1) & 3`, so direction index
  **0=up, 1=down, 2=left, 3=right** (direction byte 1/2/3/4). The pin script
  writes direction byte 1 (= up) and the player index `0x03002bfc` is the
  same entity the pin moves — so pin position + pin facing are exactly what
  the selector reads. Pool words confirm the addresses:
  entity-table-ptr → `0x03002d88`, player-idx-ptr → `0x03002bfc`,
  sel-store → `0x03001fac`, sel-flag → `0x03001f98`.
- It then calls helper `0x08007738` (Tile A) and helper `0x080077bc`
  (Tile B) with `(attrbase, pixelX, pixelY, direction)`, and applies:
  - `if tileA & 0x0400: sel = tileA & 0x3f` (AUTO — feet tile wins).
  - `elif tileB & 0x0800: sel = (tileB & 0x03c0) >> 6` (FACE — facing tile).
  - `elif A pressed: sel = tileA & 0x3f if ≠ 0 else (tileB & 0x03c0) >> 6`
    (ACTION).

**Tile A helper (`0x08007738`):** pixel offsets table1 @`0x08467bb0` =
`(20, 28)` for **all four directions** → Tile A cell = feet cell
(`(origin + (20,28)) >> 3`). So Tile A is direction-independent: it is the
tile Hamtaro stands on. (The non-`0xff` path uses a second table
@`0x08467b30`, irrelevant here — the caller passes `0xff`.)

**Tile B helper (`0x080077bc`):** starts from the same feet pixel
(table1 @`0x08467bb0` = `(20, 28)` all directions), converts to a cell,
then adds a direction-dependent **cell step**:
- step table2 @`0x08467b98` (s16 pairs per direction):
  `[(0,−1), (0,1), (−1,0), (1,0)]` for (up, down, left, right).
- multiplier table3 @`0x08467ba8` (s16 per direction): `[3, 1, 3, 3]` for
  (up, down, left, right).
- **Tile B = feet cell + table2[dir] × table3[dir]:**
  up `(0,−3)`, down `(0,+1)`, left `(−3,0)`, right `(+3,0)`.
  (Negative results wrap by adding the room dims from RAM `0x02000138`.)
- This is the source of the prior "down +1 row, up/left/right +3" note —
  now confirmed as **cells**, with the exact tables cited.

**Computed cells for the live pins** (pin file `COL ROW`; origin pixel =
`(fc*8+4−20, fr*8+4−28)`; probe `s2x_d.py` §4):

| Pin (col,row) | Facing | Tile A (feet) | Tile B (facing) | Live sel |
|---|---|---|---|---|
| (40,27) | north | (40,27) = `0x0000` | **(40,24)** = `0xf000` | 0 ✓ |
| (40,26) | north | (40,26) = FACE-2 | **(40,23)** | 0 ✓ |
| (3,28) | north | (3,28) = `0x0000` | **(3,25)** = `0xf000` | 0 (predicted) |
| **(3,30)** | **north** | **(3,30) = `0x0000`** | **(3,27) = FACE-2** | **2 (predicted)** |
| (40,29) | north | (40,29) = `0xf000` | (40,26) = FACE-2 | 2 (predicted) |

**Validation against independent live observations** (the formula predicts
all three):
- 7/1 SEL=1 (2026-11-07): pin (16,35), face south → Tile B = (16,36) =
  SEL-1 AUTO-B strip (row 36, cols 11–20) → sel=1 fired. ✓
- 6/16 → 6/12 (2026-11-07): pin (9,15), face south → Tile B = (9,16) =
  sel-2 strip (row 16, cols 7–11) → RELOAD 12. ✓
- 2/8 SEL-6 (route report §7): stand (36,9) face south → Tile B = (9,37)
  = FACE-6 row 37 → RELOAD 7. ✓ (South is +1, so the report's 2/8
  instruction was already correct.)

## 3. The correct Leg 1 procedure (2/1 → 2/11)

1. **Pin file `3 30`** (col 3, row 30). Facing is set north by the pin
   (direction byte 1). Before sending input, press Pause once and confirm
   `/tmp/spat71_diag2.txt` is fresh (mtime current) — the emulator pauses
   constantly and a stale diag means inputs/pins silently do nothing.
2. **Verify sel=2 in the diag** before pressing anything. If sel≠2, stop:
   the only known confounder is an NPC record overriding the tile selector
   (2/1 has RECORDS ops at `0x0805779f`/`0x080577b6` with `recl_src=0`,
   resolved via RAM table `0x03002ba0[0]` — not statically resolved here;
   the visible NPC Bijou is at her nest near row 40, ~10 rows from (3,30),
   so interference is unlikely but the live sel read is the arbiter).
3. **Hold UP (Tab+I) with the pin STILL ON.** The SEL=2 handler's first
   op23 tests Up (`0x080574bc`, mask `0x40` — §4) and jumps to the exit arm
   `0x08057999`. **Do not turn the pin off first:** with the pin off,
   holding UP would walk Hamtaro north from (3,30) to (3,29), where Tile B
   = (3,26) = `0xf000` → sel=0 and the exit dies. The pin holds him on the
   stand cell while Up satisfies the handler gate. (Contrast 7/1 SEL=1,
   where stepping south was harmless because the strip itself is an AUTO
   tile — here the strip is a FACE tile, so the stand cell must be held.)
4. Keep holding UP (and the pin) until the pc leaves `0x08057504` for the
   exit arm (`0x08057999`, cutscene: `SETVAR var96=88, var97=24, var98=152,
   var99=56, var100=120, var101=0/1`) and the scene RELOADs to 2/11
   (**RELOAD 11 at `0x08057a15`**, confirmed — §4). Hold F to speed the
   cutscene. Once the scene is 2/11 (sub=11), turn the pin OFF.
5. If the cutscene ever stalls, turn the pin off and hold F + tap X; the
   RELOAD is script-driven and does not depend on Hamtaro's position once
   the arm has started.

**Do not use the camera/screenshot to confirm the pin position** — the
camera does not follow a pin teleport, so Hamtaro may be off-screen even
when the pin is correctly applied. The diag `sel=` value is the authority:
sel=2 means the stand cell + facing are right.

## 4. 2/1 exits — SEL=2 → 2/11 is the only one

- 2/1 main loop: `OP05; PLAYERLOOP; OP41; BR var96==0 → SEL SWITCH n=6`
  at `0x08057531`, targets `[0x080578b4 (SEL=1), 0x08057957 (SEL=2),
  0x08057a17 (SEL=3), 0x08057b18 (SEL=4), 0x08057b48 (SEL=5),
  0x08057d18 (SEL=6)]`. Probe `s2x_a.py` §1, `s2x_e.py` §3.
- SEL=1/3/4/5/6 are all **word menus** (SEL=1 and 4/5/6 are 4-item
  `[1,2,3,4]`; SEL=3 is 6-item `[1,2,3,4,9,63]`). SEL=5 first checks
  `BRFLAG flag729 → 0x08057866` (shared menu code). None contains a
  RELOAD/LOAD. **Only SEL=2 exits.**
- SEL=2 handler `0x08057957`: `NATIVE 0x08049859` (input refresh) then four
  op23/op22 pairs. The op23 operands (probe `s2x_f.py` §1):
  - `0x0805795c`: table `0x080574bc` → op22 → **`0x08057999` (exit arm)**.
  - `0x0805796a`: table `0x080574ac` → op22 → `0x08057840` (Start arm).
  - `0x08057978`: table `0x080574b4` → op22 → `0x08057853` (Select arm).
  - `0x08057986`: table `0x0805749c` → op22 → `0x08057866` (A arm).
  The op23 data table at `0x0805749c` is 8-byte groups; the mask byte is at
  **offset +6** (correction to the route report's "offset 4"): `0x0805749c`
  = `0x01` (A), `0x080574a4` = `0x02` (B), `0x080574ac` = `0x08` (Start),
  `0x080574b4` = `0x04` (Select), **`0x080574bc` = `0x40` (Up)**,
  `0x080574c4` = `0x80` (Down), `0x080574cc` = `0x20` (Left),
  `0x080574d4` = `0x10` (Right), `0x080574dc` = `0xf0` (any D-pad).
  Probe `s2x_f.py` §1/§3. **Up is tested first**, so holding Up takes the
  exit arm.
- Exit arm `0x08057999`: cutscene setup (`var96=88, var97=24, var98=152,
  var99=56, var100=120, var101=0/1` — the `BRFLAG flag16` at `0x080579c2`
  only selects the var101 variant, it is not a gate), `CALL 0x084a9fcc`,
  then **RELOAD 11 at `0x08057a15`** (both flag16 branches converge there).
  Probe `s2x_f.py` §2, `s2x_g.py` §2.

## 5. SEL-1 item-4 → world map: CLOSED in this save (not a fallback)

The parent tried it live: Digdig selected (sel=4), menu stayed open, F-hold
cleared it back to 2/1 free roam, no world map. The code explains why.

- SEL-1 handler `0x080578b4` → 4-item menu `[1,2,3,4]` → SWITCH n=4
  targets `[0x0805788c, 0x080578da, 0x080578e9, 0x080578f3]`; item 4 →
  `0x080578f3`. Probe `s2x_e.py` §3–4.
- Handler `0x080578f3`:
  ```
  BRFLAG flag16 sense=0 -> 0x0805792b   ; flag16==0 → world-map arm
  BRFLAG flag235 sense=1 -> 0x0805792b  ; flag235==1 → world-map arm
  CALL 0x084b4567
  BR var126==2 -> 0x0805791d
  TEXT 0x08471974                        ; "blocked" message
  JMP 0x08057923                          ; back to main loop
  ```
- The world-map arm at `0x0805792b`: op23, op23, `CALL 0x084ae77c`, op
  `0x0b`, `CALL 0x084aa220`, NATIVE JNE `0x08020769` (var36 != 1 →
  `0x08057955`), `SETVAR var37=4`, **LOAD scene 10 at `0x08057955`**.
  **The JNE does not block the path** — both branches reach LOAD 10 (the
  var36==1 path just sets var37=4 first). So the gate is purely
  **flag16==0 OR flag235==1**.
- In this save both fail: the live test took the else branch, so
  **flag16=1 AND flag235=0** here.
  - **flag235** (byte `0x0300218d`, mask `0x08`): sole writer ROM-wide is
    **FLAG235=1 at `0x080592fd`** — the Oxnard reunion. Oxnard was not
    reunited in this save lineage (this lineage came through Wild Woods;
    the FLAG235=1 live read was from the separate sandy-41 lineage), so
    flag235=0. Opening this path requires the Oxnard reunion in Sunny 2/5
    — a separate quest, not a shortcut from 2/1.
  - **flag16** (byte `0x03002172`, mask `0x01`): nine `FLAG16=1` writers
    ROM-wide (`0x08061f71, 0x080621a0, 0x08063aa9, 0x080684d7, 0x080a29eb,
    0x080b1db1, 0x080c6c6d, 0x080cbe44, 0x080df2e0`) and exactly one
    `FLAG16=0` writer at `0x080a8325` (a Boo Manor room-entry fragment:
    `FLAG16=0; FLAG347=1; RECORDS recl_src=0x080e2cf4; SETVAR var156=2;
    CALL 0x080a84f8`). flag16 is a transient room-entry flag, not a
    persistent "can leave" toggle — it is 1 here because play set it, and
    the only clear is on entering one specific Boo room. Not a practical
    way to open this path.
- The blocked TEXT at `0x08471974` decodes (ASCII-ish) as: *"…know. We need
  to go back to the Clubhouse, but we need to find Pepper first… before we
  return to the Clubhouse."* Pepper is Oxnard's partner (couple 1) — the
  message is the Oxnard-reunion gate, confirming the flag235 reading.
  Probe `s2x_f.py` §5, `s2x_e.py` §5.
- **Conclusion: there is no world-map return from 2/1 in this save.**
  The 9-item menu item 9 is the other theoretical return, but its VAR96==4
  trigger is unpinned (route report §5.1) and the SEL-1 route is the only
  pinned one — and it is closed. **The walking route is the only way out
  of 2/1.** Do not spend live time on the destination menu from 2/1.

## 6. Corrections to the route report (`sunny21_to_27_route_2026-11-07.md`)

1. **Leg 1 pin is wrong.** (row 27, col 40) facing north reads Tile B
   (40,24), not (40,26). Correct pin: **(col 3, row 30)** → Tile B (3,27)
   = FACE-2. The error was assuming a +1-cell facing lookahead for north;
   the true lookahead is +3 cells for north/left/right, +1 for south.
2. **Leg 1 alt pin is wrong.** (row 28, col 3) facing north reads Tile B
   (3,25), not (3,27). Correct alternative: (col 40, row 29) → Tile B
   (40,26) = FACE-2 (wall tile; pin-only).
3. **op23 mask byte offset.** The mask is at offset **+6** of each 8-byte
   table entry, not +4. The mask *values* in the route report are correct
   (`0x40`=Up at `0x080574bc`, etc.).
4. **"FACE tiles are wall tiles, hold the direction" needs a caveat.** It
   holds for **south-facing** (+1 cell: stand adjacent, hold toward the
   wall). For north/left/right-facing, the stand cell is **3 cells back**
   from the FACE strip, not 1. (2/8 SEL-6, facing south, was already
   correct.)
5. **2/1 attr install attribution.** The map is installed by op 0x07 at
   `0x0805778e` (src `0x08271790` → dst `0x0201e2d0`), not by an OP35 at
   `0x08057564` (no OP35 exists there). The blob and the census are
   unaffected.
6. **Legs 2–6 and the return legs are unaffected.** They use AUTO tiles
   (Tile A = feet cell) and ACT tiles (Tile A on A-press); the D-pad
   direction in those legs is the *handler* gate (input flags 11/12/13),
   not a facing-lookahead requirement. The 2/7 SEL-5 pin (13,14) and the
   2/18 SEL-10 tile are likewise Tile A and stand as written.

## 7. Live-execution fix — Leg 1 only (rest of the route is unchanged)

```
2/1 → 2/11 (SEL=2, FACE-2, hold UP):
  1. Pause-check: press Pause once, confirm /tmp/spat71_diag2.txt mtime is
     current (a stale diag = paused emulator = dead inputs).
  2. Pin file `3 30`  (col 3, row 30). Wait for diag to show pin=3,30.
  3. Confirm diag sel=2. (If sel≠2, stop — possible NPC-record override;
     do not force it, report the sel value.)
  4. Hold UP (Tab+I) with the pin STILL ON. Do not turn the pin off first
     (Hamtaro would walk north to (3,29) and sel would drop to 0).
  5. Watch pc: 0x08057504 → 0x08057999 (exit-arm cutscene). Hold F to speed
     it. Scene becomes 2, sub 11 (RELOAD 11 at 0x08057a15).
  6. Once in 2/11, pin OFF. Continue the route from Leg 2 as written in
     sunny21_to_27_route_2026-11-07.md §8 (pins are Tile A, unaffected).
Alt (if (3,30) is ever blocked): pin file `40 29`, same steps; Tile B =
  (40,26) = FACE-2.
Do NOT use: pin (40,27) [Tile B (40,24)], pin (3,28) [Tile B (3,25)],
  pin (40,26) [Tile B (40,23)] — all read sel=0. Do NOT use the SEL-1
  Digdig → world-map path from 2/1 (closed: flag16=1, flag235=0); the
  walking route is the only exit.
```

---

## Sources

- Probes (in `~/workspace/hamtaro/`): `s2x_a.py` (2/1 entry decode, OP35
  scan, base-blob FACE-2 census, grid rows 24–36), `s2x_b.py` (entry CALL
  targets, all OP35 with RAM dst, native `0x0800761c` disassembly),
  `s2x_c.py` (native + helpers `0x0800772c`/`0x08007738`/`0x080077bc`
  disassembly), `s2x_d.py` (literal pools as data, direction tables,
  computed Tile A/B cells, scene-2 descriptor table), `s2x_e.py`
  (`0x084a9f14` routine, blob references, SEL SWITCH handlers, SEL-1
  item-4 handler, flag16/flag235 writers/readers, var36 sites),
  `s2x_f.py` (SEL=2 op23/op22 operands, exit arm, op23 table masks, op
  0x07 operands, TEXT `0x08471974`), `s2x_g.py` (op07 reachability, RELOAD
  11 tail, stand-cell values, rows 29–31, 2/1 RECORDS ops).
- Key addresses: tile selector native `0x0800761c`; direction helper
  `0x0800772c`; Tile A helper `0x08007738`; Tile B helper `0x080077bc`;
  tables: pixel offsets `0x08467bb0` = (20,28) all dirs; cell steps
  `0x08467b98` = [(0,−1),(0,1),(−1,0),(1,0)]; multipliers `0x08467ba8` =
  [3,1,3,3]; room dims RAM `0x02000138`; sel-store `0x03001fac`;
  2/1 entry `0x080574f8`; 2/1 setup `0x080575b9`; attr install op 0x07
  `0x0805778e` (src `0x08271790` → dst `0x0201e2d0`); SEL SWITCH
  `0x08057531`; SEL=2 handler `0x08057957`; exit arm `0x08057999`; RELOAD 11
  `0x08057a15`; op23 table `0x0805749c` (mask byte at +6); SEL-1 menu
  `0x080578b9`; item-4 handler `0x080578f3`; LOAD scene 10 `0x08057955`;
  blocked TEXT `0x08471974`; FLAG235=1 `0x080592fd`; FLAG16=0 `0x080a8325`.
- Prior report corrected: `~/workspace/hamtaro/sunny21_to_27_route_2026-11-07.md`
  (§1 Leg 1 pin + alt pin; §4 op23 mask offset; §5.2 world-map path status
  — now confirmed closed in this save, not merely conditional).
- Open items (labelled): 2/1 NPC record table not statically resolved
  (`recl_src=0`, RAM table `0x03002ba0[0]`) — live sel=2 check after
  pinning is the arbiter; op 0x07 operand fields after dst (`51, 16`) not
  fully decoded (src/dst confirmed; does not affect the fix).
