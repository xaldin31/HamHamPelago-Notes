# 4/7 → 4/3 → 4/4 route — static trace (2026-11-05)

Read-only static trace. No emulator, no savestates, no repo edits.
Base ROM: `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`.
Scripts: `~/workspace/hamtaro/r4734_a.py` … `r4734_l.py`, `ts_a.py` (tile selector),
`s42_common.py` (hamtools `events.walk` + Capstone).
Tools: hamtools, Capstone (Thumb, literal-pool resolved).

Every finding below is labelled **traced** (with ROM addresses) or **provisional**
(needs a live test). Nothing here is AP logic.

## 0. Headline — the route, and one routing correction

The intended chain **4/1 → 4/7 → 4/3 → 4/4 → (VAR136≥2) → 4/1** exists, but
**the 4/3 → 4/4 leg does NOT go directly from the west entry.** In 4/3 the two
east exits share one corridor and the nearer one fires first:

- feet col **38** facing east → Tile-B col 41 (`0xf900`) → sel **4** → **RELOAD 2 → 4/2**
- feet col **43** facing east → Tile-B col 46 (`0xf880`) → sel **2** → **RELOAD 4 → 4/4**

Entering 4/3 from 4/7 (west), the player must cross col 38 to reach col 43, so
sel 4 fires first and the player lands in **4/2**. The correct route is therefore
**4/7 → 4/3 → 4/2 → 4/3 (east entry) → 4/4**. The 4/2 → 4/3 exit is traced and
verified in this session (§4): in 4/2, walk west onto the sel-2 AUTO strip
(col 2) while holding **Left** → RELOAD 3 → 4/3 east entry (feet col 42), from
which col 43 is one step east and sel 2 fires cleanly.

The VAR136 step itself is simple and direct (traced, §5): in 4/4, press X on a
**sel-12 ACTION tile** (frame at row 9 cols 6–8, rows 11–13 col 11, row 15
cols 4–9) → case 12 → 5-item menu → **item 5 (last)** → seven TEXTs →
**VAR136=2**. No other VAR136 step is needed for the VAR130 2→3 gate
(`0x08084638`: VAR130==2 and VAR136>=2 → VAR130=3).

## 1. The dispatch idiom — corrected and unified (traced)

The 4/7/4/3/4/4 idiom is the **same** dispatch as 4/1/4/2, only encoded
differently. The earlier description ("VAR96==0 → room SWITCH; else op 0x28
subtype SWITCH") is correct in shape but the meaning of VAR96 was wrong.

### 1A. op 0x41 does NOT read the tile selector — it reads the input subtype

Op 0x41 (handler `0x08003978`) copies N bytes from a RAM pointer operand into
byte vars. In **every** Sandy Bay main loop the operand is
`41 01 60 00 40 2c 00 03` = count 1, var 96, pointer `0x03002c40`. So:

> **VAR96 = byte at `[0x03002c40]` = the per-frame input subtype, not the tile
> selector.** (Verified at `0x0808f4fc` (4/7), `0x0808992c` (4/3), `0x0808aaaf`
> (4/4), `0x08084562` (4/1), `0x08086593` (4/2) — identical bytes.)

The produced selector (tile or NPC record) lives in `[0x03001fac]` (evsel),
written by the tile selector (`0x08007708`) and the NPC record scan
(`0x08007e28`), and read by op 0x1d SWITCH.

### 1B. Subtype `[0x03002c40]` — writer census (traced)

Input detection `0x080067d4`, disassembled in full (`r4734_l.py`):

| Subtype | Button | Condition |
|---|---|---|
| 0 | (none) | default; cleared every frame |
| 1 | **B** | only when control bit 1 (`[0x030021d0]` bit 1) is set |
| 2 | **Select or L** | — |
| 3 | **Start or R** | — |
| 4 | **never written** | — |

Writers of `[0x03002c40]` in native code (literal-pool census, 7 sites in
`0x08000000..0x08010000`, all checked):

- `0x080062d8` (op 0x21 first-phase reset): `= 0`. Also clears `[0x03001fac]`,
  status `[0x03001f98]`, `[0x03001f7c]`, hit entity `[0x03002164]`, action bits
  `[0x03000785]`.
- `0x0800631c` (Player_Update): `= 0` on the control-bit-2 path and on the
  `r5==0` path (`0x08006384`: `strb r5,[r0]` with r5==0).
- `0x080067d4` (input detection): `= 1` (B, `0x0800682e`), `= 2` (Select/L,
  `0x0800686a`, r3=2), `= 3` (Start/R, `0x0800688a`).
- The remaining literal site (`0x080066ec`, read at `0x08006668`) only
  **reads** the subtype (`cmp r0,#1`).

**Subtype 4 is never produced by any native code in the ROM.** The subtype-4
exit handler (see §1C) is unreachable via normal input. This confirms the
earlier kb note and the "9-item destination menu is dead code" finding.

### 1C. The dispatch, per frame (traced)

```
op 0x05 ; op 0x21  (wait for interaction; resets selector/subtype, runs
                    Player_Update -> tile selector 0x0800761c + NPC scan 0x08007e28)
op 0x41            ; VAR96 = [0x03002c40] (subtype)
op 0x30 VAR96==0 -> room SWITCH        ; subtype 0: normal path
op 0x28            ; [0x03001fac] = [0x03002c40]  (handler 0x080030a0)
op 0x1d SWITCH n=5 ; on the subtype:
    subtype 1 (B)       -> main loop (ignore)
    subtype 2 (Select/L)-> award-caller  (CALL 0x080d0fb0)
    subtype 3 (Start/R) -> learn handler (CALL 0x080d01c4)
    subtype 4           -> exit handler  (BLOB-SEL VAR96 -> SWITCH n=4
                                          -> LOAD 4 hub / LOAD 10 world map)
                                          -- UNREACHABLE (subtype 4 never occurs)
    subtype 5           -> main loop (ignore)
room SWITCH n=K    ; on [0x03001fac] (the produced selector), 1-based:
                   ; sel k -> targets[k-1]; sel 0 or >K falls through to the
                   ; command after the SWITCH (a 4-item word menu in 4/7, 4/3, 4/4)
```

Op 0x1d SWITCH handler (`0x080029fc`, disassembled): reads `[0x03001fac]`;
if 0, skips the table (advance = n*4+1) and falls through; else
`target = targets[(sel-1)]`, PC = target. Op 0x28 handler (`0x080030a0`):
`[0x03001fac] = byte at [ptr operand]`.

**Practical consequences for the live run:**
- Normal walking / X-pressing produces subtype 0, so the room SWITCH runs on
  the tile/NPC selector. **Do not press B, Select, L, Start, or R while
  triggering a tile**, or the selector is discarded and the subtype branch
  runs instead (B = ignore; Select/L = award-caller; Start/R = learn handler).
- 4/1/4/2 encode the same dispatch as three op 0x30 intercepts
  (VAR96==4 exit, ==2 award, ==3 learn) before the room SWITCH; 4/7/4/3/4/4
  encode it as op 0x28 + SWITCH n=5. Same semantics.
- There is **no world-map exit from 4/7, 4/3, or 4/4 via normal input** (the
  only world-map exit in Sandy Bay is 4/1's sel-4 tile → LOAD 10).

### 1D. Tile selector mechanics (traced, recap from `tile_selector_report.md`)

Native `0x0800761c`, disassembled in `ts_a.py`. Feet tile (Tile A) =
`(origin + (20,28) px) / 8`. Tile B = feet tile + facing lookahead
(`0x080077bc`; vectors `0x08467b98`, multipliers `0x08467ba8`):
**up = 3 tiles, down = 1 tile, left = 3 tiles, right = 3 tiles.**

- Tile A bit 10 (`0x0400`) set → **AUTO** sel = Tile A low 6 bits (walk-on).
- Else Tile B bit 11 (`0x0800`) set → **AUTO** sel = Tile B bits 6–9 (walk-on,
  facing the Tile-B tile).
- Else if **A (X) pressed** → **ACTION** sel = Tile A low 6 (if nonzero) else
  Tile B bits 6–9. Standing on a bare `0x0001`/`0x0006`/`0x000c` tile does
  nothing until X is pressed.
- Attr array base `0x0201e2d0`, stride 48 (`[0x02000138]`), 48 rows × 48 cols.
  **Attr values do not block movement** — collision uses a separate map
  (op 0x20 collision pointer). A `0xf000` attr tile is not by itself a wall;
  walkability must be confirmed live where it matters (§7).
- Coordinate frame: the pin (`teleport_pin.lua`) and the tile selector both use
  **feet cells**: feet = (FC*8+4, FR*8+4) px, origin = feet − (20,28) px.
  All tile coordinates in this report are **feet cells (col, row)**.
  PLACE op operands are entity-origin pixels; feet ≈ origin + (2.5, 3.5) tiles.

## 2. Room 4/7 (traced)

Entry `0x0808f4f0` (scene table `0x08466d00`, 16-byte descriptors).
Roomdata `0x080905d0`.

### 2A. Entry and main loop

```
0x0808f4f0: CALL 0x0808f912   ; VAR132=4 if FLAG290==1 && VAR40==15 && VAR132==3
            CALL 0x0808f5ad   ; setup (map, attr blob, NPC placement, reclist)
0x0808f4fa: op 0x05           ; main loop head
0x0808f4fb: op 0x21
0x0808f4fc: op 0x41 VAR96 = [0x03002c40]
0x0808f504: op 0x30 VAR96==0 -> 0x0808f529 (room SWITCH)
0x0808f50e: op 0x28 [0x03001fac] = [0x03002c40]
0x0808f513: op 0x1d SWITCH n=5 [0x0808f4fa, 0x0808f956, 0x0808f93c, 0x0808f55c, 0x0808f4fa]
0x0808f529: op 0x1d SWITCH n=11 (room SWITCH, see §2B)
0x0808f557: JUMP 0x0808f970    ; fall-through (sel 0 / >11) -> 4-item word menu
```

Subtype SWITCH n=5 (targets in order, subtype 1–5):
1 → `0x0808f4fa` main loop (B: ignore)
2 → `0x0808f956` award-caller: WAIT, WAIT, op 0x3b, CALL `0x080d0fb0`,
  CALL `0x0808f598`, JUMP loop
3 → `0x0808f93c` learn handler: WAIT, WAIT, op 0x3b, CALL `0x080d01c4`,
  CALL `0x0808f598`, JUMP loop
4 → `0x0808f55c` exit handler: CALL `0x080843ed`, BLOB-SEL VAR96,
  SWITCH n=4 → VAR96=1: LOAD 4 (hub); VAR96=2: CALL `0x0804e2fc`;
  VAR96=3: JUMP loop; VAR96=4: LOAD 10 (world map). **Unreachable** (§1B).
5 → `0x0808f4fa` main loop

### 2B. Room SWITCH n=11 at `0x0808f529` (traced)

Targets in order (sel 1–11):

| Sel | Target | Effect |
|---|---|---|
| 1 | `0x0808f9bc` | CALL `0x084aba08`, op 0x02, CALL `0x084a9fcc`, WAIT, op 0x3b, **RELOAD 3 → 4/3** |
| 2 | `0x0808f9d2` | same prologue, **RELOAD 1 → 4/1** |
| 3 | `0x0808f9e8` | same prologue, **RELOAD 6 → 4/6** |
| 4 | `0x0808f996` | 4-item word menu (`0x084aab26`), SWITCH n=4 |
| 5 | `0x0808fa59` | 4-item word menu |
| 6 | `0x0808fa9f` | 4-item word menu (item 3: FLAG287/FLAG289 path, places ents 24/25) |
| 7 | `0x0808fb5c` | 4-item word menu (item 2: FLAG323=1 path, VAR9=4) |
| 8 | `0x0808fba9` | **Dazzlie-lesson case**: VAR133/FLAG290/FLAG291/VAR135-gated menus (5/4/11/10-item, ids `0x0809056d`/`0x080905a6`); the Dazzlie learn block is at `0x0809023d` (FLAG87==0 → FLAG233=1, FLAG234=1, VAR118=17, learn handler). Not needed for transit. |
| 9 | `0x080901ab` | 4-item word menu |
| 10 | `0x080901db` | 4-item word menu |
| 11 | `0x0808f9fe` | 4-item word menu; item 4 → RELOAD 15 |

Fall-through (sel 0 / >11) → `0x0808f557` JUMP `0x0808f970` (4-item word menu).

### 2C. Attr map (traced) — blob `0x08332ef8` via op 0x07 at `0x0808f82b`

48 rows × 48 cols, stride 48. Map limits (op 0x20) 320×288 px. Walkable region
rows 9–38, cols 0–41 (the rest is `0xf000`).

| Value | Type | Tiles | Room case |
|---|---|---|---|
| `0x0401` | AUTO sel 1 | **rows 36–38, cols 0–41** (south edge strip) | 1 → RELOAD 3 → **4/3** |
| `0x0402` | AUTO sel 2 | **rows 9–35, cols 38–41** (east edge strip) | 2 → RELOAD 1 → **4/1** |
| `0x0403` | AUTO sel 3 | **rows 9–35, cols 0–1** (west edge strip; cols 46–47 same value but behind the east wall) | 3 → RELOAD 6 → 4/6 |
| `0x0004` | ACTION sel 4 | row 10 cols 27–36; row 11 cols 2–8, 17–25 | 4 → word menu |
| `0x0005` | ACTION sel 5 | row 23 cols 17–19; rows 26–28 cols 14, 22; row 30 cols 17–19 | 5 → word menu |
| `0x0008` | ACTION sel 8 | rows 21–24 cols 3, 13; row 26 cols 6–10 | 8 → Dazzlie case |
| `0x0009` | ACTION sel 9 | row 13 cols 11–14 | 9 → word menu |
| `0x000b` | ACTION sel 11 | rows 16–18 cols 25–31 | 11 → word menu (item 4 → RELOAD 15) |
| `0xf000` | (no selector) | rows 0–8, 39–47, cols 42–47, plus blocks rows 18–27 cols 6–10 and rows 24–27 cols 17–19 | — |

No Tile-B (bit 11) selectors in the 4/7 blob. Sels 6, 7, 10 come from NPC
records only (§2D).

### 2D. Records (traced) — reclist `0x080e2904` (op 0x20 at `0x0808f864`/`0x0808f87b`)

| Slot | Record | Ent | Sel | Shape | Beh | Off / Ext |
|---|---|---|---|---|---|---|
| 0 | `0x080e28a4` | 22 | 6 | rect (1) | 0 (X) | off (−16,40), ext (104,40) |
| 1 | `0x080e28b4` | 22 | 0 | rect (1) | 2 (collision) | off (8,16), ext (64,32) |
| 2 | `0x080e28c4` | 25 | 7 | circle (0) | 0 (X) | off (20,24), r 36 |
| 3 | `0x080e28d4` | 25 | 0 | rect (1) | 2 (collision) | off (16,8), ext (32,16) |
| 4 | `0x080e28e4` | 26 | 10 | circle (0) | 0 (X) | off (20,24), r 36 |
| 5 | `0x080e28f4` | 26 | 0 | rect (1) | 2 (collision) | off (16,4), ext (24,12) |

NPC positions (setup `0x0808f5ad`, first entry, FLAG234==0, VAR132<4):
ent 16 (6,19), ent 21 (6,15), ent 22 (24,11), ent 23 (25,12), ent 24 (26,9),
ent 26 (7,9), ent 27 (5,21) [if FLAG408==0], ent 28 (0,0).
(If FLAG287==1: ents 22/23 move to (24,8)/(25,9). If FLAG289==1: ent 24/25
to (17,17).) The sel-6/7/10 records are X-press word menus, not transit.

### 2E. Entry from 4/1 (traced)

VAR40==1 (4/1 sets VAR40=1) → CALL `0x080903da`: PLACE ent 10 (39,16)
(origin px (312,128), feet ≈ (41,19) — **inside the sel-2 east strip**),
PLACE ent 13 (Bijou) (40,16), WORDVAR[42]=32, WORDVAR[34]=312,
WORDVAR[37]=128, CALL `0x084abdb9`, CALL `0x084aa082`, op 0x13 ×9, op 0x02,
CALL `0x084abe51`. The walk-in moves Hamtaro **west** into the room before the
main loop starts. **Provisional:** exact walk-in end position (expect feet col
≈32, row 19); verify live that feet col ≤37 (clear of the sel-2 strip) before
walking south.

## 3. Room 4/3 (traced)

Entry `0x08089920`. Roomdata `0x084a6b84`.

### 3A. Entry and main loop

```
0x08089920: CALL 0x0808a658   ; VAR429 from VAR133/VAR135 (menu variant select)
            CALL 0x0808a69a   ; setup
0x0808992a: op 0x05           ; main loop head
0x0808992b: op 0x21
0x0808992c: op 0x41 VAR96 = [0x03002c40]
0x08089934: op 0x30 VAR96==0 -> 0x08089959 (room SWITCH)
0x0808993e: op 0x28 [0x03001fac] = [0x03002c40]
0x08089943: op 0x1d SWITCH n=5 [0x0808992a, 0x080899e7, 0x080899c4, 0x08089980, 0x0808992a]
0x08089959: op 0x1d SWITCH n=8 (room SWITCH, see §3B)
0x0808997b: JUMP 0x08089a0a    ; fall-through (sel 0 / >8) -> case 1 (4-item menu)
```

Subtype SWITCH n=5: 1 → loop; 2 → `0x080899e7` award-caller (CALL `0x080d0fb0`,
FLAG234=1, CALL setup, loop); 3 → `0x080899c4` learn handler (CALL `0x080d01c4`,
FLAG234=1, CALL setup, loop); 4 → `0x08089980` exit handler (LOAD 4 / LOAD 10,
**unreachable**); 5 → loop.

### 3B. Room SWITCH n=8 at `0x08089959` (traced)

| Sel | Target | Effect |
|---|---|---|
| 1 | `0x08089a0a` | 4-item word menu |
| 2 | `0x08089bf2` | CALL `0x084aba08`, CALL `0x084a9fcc`, **RELOAD 4 → 4/4** |
| 3 | `0x08089bfe` | same prologue, **RELOAD 7 → 4/7** |
| 4 | `0x08089be6` | same prologue, **RELOAD 2 → 4/2** |
| 5 | `0x08089a30` | VAR18=16, BLOB-SEL VAR429 → SWITCH n=3 → 6-item / 2-item / 6-item menus (NPC dialogue; VAR429 set at entry: VAR133==2→2, VAR133<4→1, VAR135<1→3, else 0) |
| 6 | `0x08089ae5` | VAR18=19, BLOB-SEL VAR429 → SWITCH n=3 → same menu family |
| 7 | `0x08089b9a` | 4-item word menu |
| 8 | `0x08089bc0` | 4-item word menu |

### 3C. Attr map (traced) — blob `0x083242c0` via op 0x07 at `0x0808a898`

48 rows × 48 cols. Map limits (op 0x20) 320×280 px.

| Value | Type | Tiles | Room case |
|---|---|---|---|
| `0xf900` | **Tile-B sel 4** (bit 11) | **col 41, rows 0–30** (east edge) | 4 → RELOAD 2 → **4/2**. Trigger: **feet col 38, facing east** (Tile B = feet+3) |
| `0xf880` | **Tile-B sel 2** (bit 11) | **col 46, rows 0–30** (far east) | 2 → RELOAD 4 → **4/4**. Trigger: **feet col 43, facing east** (Tile B = feet+3) |
| `0xf8c0` | Tile-B sel 3 (bit 11) | row 34, cols 0–47 (south edge) | 3 → RELOAD 7 → 4/7. Trigger: feet row 33, facing south (Tile B = feet+1) |
| `0xecc3` | Tile-B sel 3 (bit 11) | row 46, cols 0–47 | 3 (same; unreachable — feet row 45 is beyond the map) |
| `0xe403` | AUTO sel 3 | row 47, cols 0–47 | 3 (same; unreachable — feet row 47 is beyond the map) |
| `0x0005` | ACTION sel 5 | rows 17–22 frame: row 17 cols 8–14, rows 18–21 col 8, row 22 cols 8–14 | 5 → VAR429 menu |
| `0x0006` | ACTION sel 6 | rows 17–22 frame: row 17 cols 15–21, rows 18–21 col 21, row 22 cols 15–21 | 6 → VAR429 menu |
| `0x0007` | ACTION sel 7 | row 16, cols 24–31 | 7 → word menu |
| `0xf040` | Tile-B sel 1 (bit 11 clear) | row 13, cols 22–33 | ACTION sel 1 on X (case 1, word menu) |
| `0x3000` / `0xe000` | (terrain flags) | cols 40, 47 rows 0–30; row 35 | — |
| `0xf000` | (no selector) | block rows 6–12 cols 23–33; rows 18–19 cols 11–18; growing triangle rows 21–30 cols 0–34; rows 31–33, 36–45 all cols | — |

**No Tile-A AUTO exit tiles exist in 4/3.** Both east exits are Tile-B
triggers, and the south exit (sel 3) is a Tile-B trigger at the map's south
edge. There is no sel-1 tile producer in the blob (case 1 is reachable only
via the Tile-B ACTION `0xf040` on X, or the fall-through).

### 3D. Records (traced) — reclist `0x0808aa60` (op 0x20 at `0x0808a8c5`/`0x0808a8dc`)

Only one live record: slot 0 → `0x0808aa40`: **ent 21, sel 8**, rect,
beh 0 (X), off (8,8), ext (32,16). Slot 1 is the terminator (ent 255).
Ent 21 is placed at (32,17) if FLAG176==0. Sel 8 → case 8 (word menu).
No other NPC interaction exists in 4/3.

### 3E. Entries (traced)

- **From 4/7 (VAR40==7)** → CALL `0x0808a9ca`: WORDVAR[42]=40,
  WORDVAR[34]=65504 (−32 px), WORDVAR[37]=128 (row 16). Hamtaro enters from
  the **west edge, offscreen**, walks east in. **Provisional:** exact walk-in
  end position; verify live (expect feet col ≈4–8, row 16).
- **From 4/2 (VAR40==2)** → CALL `0x0808a998`: WORDVAR[42]=40,
  WORDVAR[34]=320, WORDVAR[37]=112. Hamtaro enters from the **east edge**,
  feet ≈ (42,17) before the walk-in, walks west in. **Provisional:** exact
  walk-in end position; verify live that feet col ≥39 (east of the sel-4
  trigger at col 38) — see §3F.
- **From 4/4 (VAR40==4)** → CALL `0x0808a9b1`: WORDVAR[42]=40,
  WORDVAR[34]=65496 (−40 px), WORDVAR[37]=112. West edge, walks east in.
- FLAG234==1 takes a different entry path (`0x0808a8f5`); not applicable at
  this stage (FLAG234==0).

### 3F. The routing constraint (traced — the key finding of this report)

The two east exits are 5 feet-columns apart and the nearer one fires first:

- Walking **east** from the west side, the first AUTO trigger encountered is
  **feet col 38 facing east** → Tile B col 41 (`0xf900`, bit 11) → sel 4 →
  **RELOAD 2 → 4/2**. This happens on the step-on frame; there is no button
  that suppresses an AUTO tile, and no row avoids it (col 41 is `0xf900` at
  every row 0–30).
- **Feet col 43 facing east** → Tile B col 46 (`0xf880`, bit 11) → sel 2 →
  **RELOAD 4 → 4/4**. This is reachable only from a starting position **east
  of col 38** — i.e. only from the 4/2 east entry (feet col 42), **not** from
  the 4/7 west entry.

So the west-entry path is forced through 4/2 (§4). The east-entry walk-in end
position is the one live-verification point for this leg: if it leaves Hamtaro
at feet col ≥39, one short walk east reaches col 43 and sel 2 fires; if it
leaves him at feet col ≤38, the design would be self-blocking, which is
unlikely — the walk-in is expected to be short (the entry starts at feet
col 42). **Flagged provisional until the live position is read.**

## 4. Room 4/2 detour — exit back to 4/3 (traced, verified in this session)

4/2 uses the 4/1-style dispatch (intercepts, not the subtype SWITCH):
main loop `0x0808658a`, NATIVE `0x08049835` (button recompute), op 0x21,
op 0x41 VAR96=[0x03002c40], VAR96==4 → exit handler `0x08086611`,
VAR96==2 → award `0x080867ce`, VAR96==3 → learn `0x080867b4`,
SWITCH n=13 at `0x080865b9`.

- **Sel-2 handler `0x0808683d`** (SWITCH targets[1]): NATIVE `0x080498f5`
  (button recompute), **FLAG11 (Left)==1 → `0x0808684f`** → CALL `0x084aba08`,
  op 0x02, CALL `0x084a9fcc`, **RELOAD 3 → 4/3**. Else JUMP `0x080865ef`
  (FLAG9/FLAG8/FLAG6 fall-through → main loop).
- Sel-1 handler `0x0808680e`: NATIVE `0x080498f5`, FLAG12 (Up)==1 →
  `0x08086820` → **RELOAD 1 → 4/1**.
- Sel-3 handler `0x08086861`: FLAG12 → RELOAD 1; FLAG11 → RELOAD 3.
- Attr blob `0x08321c38` (33 rows × 48 cols): `0x0401` AUTO sel 1 at **row 2,
  cols 3–38** (north edge); `0x0402` AUTO sel 2 at **rows 3–31, col 2** (west
  edge strip); `0x0403` AUTO sel 3 at row 2, col 2. ACTION sels 4–8, 13 are
  menu frames (not exits).

**Procedure (traced):** in 4/2, walk west onto **col 2** (any row 3–31) while
**holding Left** through the step-on → sel 2 + FLAG11 → RELOAD 3 → 4/3
(east entry). (Same "hold the direction through the step-on" pattern as
4/1's sel-5 + Left → 4/7.)

## 5. Room 4/4 (traced)

Entry `0x0808aa80`. Roomdata `0x0808c754`.

### 5A. Entry and main loop

```
0x0808aa80: CALL 0x0808ae10   ; entry routine: FLAG673=0; VAR135==1 or
                               ; (VAR135==0 && VAR133==4) -> FLAG675=1
            CALL 0x0808ab6c   ; setup
0x0808aa8a: op 0x30 VAR[135] == 3 -> 0x0808c247
0x0808aa94: op 0x30 VAR[136] == 4 -> 0x0808aaa3
0x0808aa9e: JUMP 0x0808aaad (main loop)
0x0808aaa3: op 0x30 VAR[133] == 4 -> 0x0808c3df   ; VAR136=5 site (see §5D)
0x0808aaad: op 0x05           ; main loop head
0x0808aaae: op 0x21
0x0808aaaf: op 0x41 VAR96 = [0x03002c40]
0x0808aab7: op 0x30 VAR96==0 -> 0x0808aadc (room SWITCH)
0x0808aac1: op 0x28 [0x03001fac] = [0x03002c40]
0x0808aac6: op 0x1d SWITCH n=5 [0x0808aaad, 0x0808ae57, 0x0808ae3d, 0x0808ab1b, 0x0808aaad]
0x0808aadc: op 0x1d SWITCH n=14 (room SWITCH, see §5B)
0x0808ab16: JUMP 0x0808ae71    ; fall-through (sel 0 / >14) -> case 13 (4-item menu)
```

Subtype SWITCH n=5: 1 → loop; 2 → `0x0808ae57` award-caller (CALL `0x080d0fb0`,
CALL `0x0808ab57`, loop); 3 → `0x0808ae3d` learn handler (CALL `0x080d01c4`,
CALL `0x0808ab57`, loop); 4 → `0x0808ab1b` exit handler (LOAD 4 / LOAD 10,
**unreachable**); 5 → loop.

### 5B. Room SWITCH n=14 at `0x0808aadc` (traced)

| Sel | Target | Effect |
|---|---|---|
| 1 | `0x0808aeed` | FLAG675=0, CALL `0x084aba08`, op 0x02, CALL `0x084a9fcc`, WAIT, op 0x3b, **RELOAD 3 → 4/3** |
| 2 | `0x0808af07` | same prologue, **RELOAD 6 → 4/6** |
| 3 | `0x0808af21` | same prologue, **RELOAD 5 → 4/5** |
| 4 | `0x0808aea1` | 4-item word menu |
| 5 | `0x0808af8b` | 4-item word menu |
| 6 | `0x0808afd1` | 4-item word menu |
| 7 | `0x0808b017` | 4-item word menu |
| 8 | `0x0808b0c5` | menu tail → **RELOAD 17 → 4/17** (via `0x0808b0c3`/`0x0808b3aa`) |
| 9 | `0x0808b346` | menu; paths to RELOAD 8 (`0x0808b238`) and RELOAD 17 |
| 10 | `0x0808b5df` | **FLAG673 cutscene** (not an exit): NATIVE `0x08049859`, movement ops, then gated TEXT `0x8488709` only if VAR133>=4 AND VAR132<2 AND VAR135<1 AND FLAG673==0 (then FLAG673=1, PLACE ent 9 (0,0)). At first entry VAR133=0, so it does the movement and returns to the main loop. |
| 11 | `0x0808b679` | 5-item menu (ids `0x0808c74e`) → item 1 (`0x0808b6a3`) = **VAR136=4 path** (§5D). No gate on the case itself. |
| 12 | `0x0808b7f9` | **VAR136 menu case** (§5D): VAR133/VAR136-gated menus; item 5 = **VAR136=2 path** |
| 13 | `0x0808ae71` | 4-item word menu |
| 14 | `0x0808bbe4` | (record case — ent 22 sel 14; handler at `0x0808bbe4`, menu/text; not traced in detail — not needed for transit) |

### 5C. Attr map (traced) — blob `0x08326ed8` via op 0x07 at `0x0808c0e5`

(Called from setup at `0x0808ad19` and from the case-11 item-1 tail at
`0x0808b762`.) 48 rows × 48 cols. Map limits (op 0x20) 320×288 px. Walkable
region rows 0–20, cols 0–41 (approx; rows 21+ are `0xf000`).

Base blob:

| Value | Type | Tiles | Room case |
|---|---|---|---|
| `0x0401` | AUTO sel 1 | **rows 0–20, cols 38–41** (east edge strip) | 1 → RELOAD 3 → **4/3** |
| `0x0403` | AUTO sel 3 | **rows 12–20, cols 0–1** (west edge; cols 46–47 same value, unreachable) | 3 → RELOAD 5 → 4/5 |
| `0x040a` | AUTO sel 10 | **row 17 cols 12–21; rows 18–20 cols 12, 21** (rectangular frame) | 10 → FLAG673 cutscene (§5B) |
| `0x0004` | ACTION sel 4 | row 14, col 2 (single tile) | 4 → word menu |
| `0x0005` | ACTION sel 5 | rows 12/19 cols 25–27; rows 15–17 cols 22, 30 (frame) | 5 → word menu |
| `0x0006` | ACTION sel 6 | rows 5/12 cols 30–32; rows 8–10 cols 27, 35 (frame) | 6 → word menu |
| `0x0009` | ACTION sel 9 | rows 29–30, cols 9–19 (south strip) | 9 → menu (RELOAD 8/17 paths) |
| `0x000c` | ACTION sel 12 | **row 9 cols 6–8; rows 11–13 col 11; row 15 cols 4–9** (frame) | 12 → **VAR136 menu** (§5D) |
| `0xc880` | Tile-B sel 2 (bit 11) | row 46, cols 2–39 | 2 → RELOAD 6 (trigger: feet row 45 facing south — beyond the walkable area; effectively unreachable) |
| `0x0100` | Tile-B sel 4 (bit 11 clear) | row 47, col 18 | ACTION sel 4 on X (unreachable) |
| `0x4000`/`0x8000`/`0xc000` | (terrain flags) | row 21–24 col 19/15; row 47 | — |
| `0xf000` | (no selector) | rows 0–11 cols 0–2/42–47; rows 21–24 cols 0–14/20–47; rows 25+ (see §7) | — |

Attr patches applied by the loader `0x0808c0e5` after the blob (op 0x35 blits;
geometry: u16s = (src-row-bytes, rows, dst-row-bytes); dst (row,col) =
(base + (dst−0x0201e2d0)/2) divmod 48):

| Condition | Patch | Effect |
|---|---|---|
| FLAG293==0 | src `0x08327144` → dst `0x0201ecae` (row 26, col 15), 1 row × 5 cols: `0x0407` ×5 | **AUTO sel 7** at row 26, cols 15–19 → case 7 (word menu) |
| VAR135==1 | src `0x0832718c` → dst `0x0201ecae` (same), 3 rows × 5 cols: row 0 = 0; row 1 cols 16–18 = `0x0008`; row 2 = `0xf000` | Overwrites the FLAG293 patch: removes sel 7, adds **ACTION sel 8** at row 27, cols 16–18 → case 8 (RELOAD 17) |
| VAR136==3 | src `0x08327150` → dst `0x0201e510` (row 12, col 0), 18 rows × 11 cols: mostly `0xf000` with `0x000b` at patch-col 7, rows 10–13+ | **ACTION sel 11** at (row 22+, col 7) → case 11 (VAR136=4 path). Only present once VAR136==3. |

So sels 7, 8, 11 have **no producer in the base blob** — they appear only via
these patches, under the stated conditions. At first entry (FLAG293==0,
VAR135==0, VAR136==0) only the sel-7 AUTO strip is patched in.

### 5D. VAR136 writers — handler and trigger for each (traced)

Whole-ROM census (5 sites, all in 4/4):

| Writer | Value | Handler / case | Player trigger |
|---|---|---|---|
| `0x0808b7d5` | =1 | Case-12 shared tail `0x0808b7cb`: `VAR136 >= 1 -> 0x0808b7d9; else VAR136=1` | Take case-12 menu **item 1** (`0x0808b8df`) or **item 3** (`0x0808b970`) while VAR136==0; the tail then sets VAR136=1. (Items 1/3 are TEXT/dialogue handlers.) |
| `0x0808ba65` | **=2** | Case-12 menu **item 5** (`0x0808b9c1`), when VAR136<2 | **The step that matters.** Sel 12 → 5-item menu → item 5 → a 7-TEXT sequence (`0x8488f60`, `0x8488fa8`, `0x8488fe9`, `0x8489009`, `0x8489070`, `0x8489079`, `0x84890bb`) → VAR136=2. If VAR136>=2 already, item 5 plays a single TEXT (`0x84890dd`) instead and sets nothing. |
| `0x0808b71d` | =4 | Case-11 menu **item 1** (`0x0808b6a3`) | Sel 11 → 5-item menu → item 1 → a 6-TEXT sequence (`0x8489291`, `0x84892fc`, `0x8489322`, `0x8489347`, `0x848937d`, `0x848941a`) → VAR136=4 **and VAR133=1**; hides ents 17/18; reloads the attr blob (CALL `0x0808c0e5`). **Requires VAR136==3 first** (the sel-11 patch, §5C) — a later step, not needed now. |
| `0x0808c3df` | =5 | 4/4 **entry**, reached from `0x0808aaa3` when VAR136==4 **and** VAR133==4 | Not a player trigger in the room: on re-entering 4/4 with VAR136==4 and VAR133==4, VAR136 is set to 5 (and FLAG673=1, WORDVAR[34]=40, [35]=128). Later step. |
| `0x0808bac6` | =6 | Case-12 menu item 5 variant (`0x0808ba81`), when VAR133==4 and VAR135<1 | Sel 12 → 5-item menu → item 5 → TEXT `0x848911b`, hide ent 18 → VAR136=6. Later step (needs VAR133==4, i.e. the Dazzlie chain done). |

**No VAR136=3 writer exists in 4/4.** VAR136=3 is set in **4/1**
(`0x080850f1` / `0x08085160`, the 5-item-menu item 5 — the sel-7/8 ACTION
tiles, which return at VAR130 3–4 or 5–9). So the full chain is:
VAR136 0 →(4/4 case-12 item 5)→ 2 →(4/1 re-entry)→ VAR130=3 →(4/1 5-item
menu item 5)→ VAR136=3 →(4/4 re-entry, sel-11 patch)→ case-11 item 1 →
VAR136=4 →(later, VAR133==4)→ re-enter 4/4 → VAR136=5. **Only the first
step (→2) is needed for the current milestone.**

Case-12 dispatch (`0x0808b7f9`, sel 12) — which menu appears:
- VAR133==2 → 1-item menu (`0x0808b841` → `0x0808bb18`, the VAR225/VAR226
  wait loop; not the VAR136 path).
- VAR133==4 → `0x0808b85b`: VAR135>=1 → 4-item menu; else 5-item menu
  (targets include `0x0808ba81` = VAR136=6 item 5).
- VAR136==4 → `0x0808b8b5`: 5-item menu (targets include `0x0808b936`).
- **Else (first entry: VAR133=0, VAR136=0) → 5-item menu** (ids `0x0808c74e`,
  preds `0x084aab54`), SWITCH n=5 → [`0x0808b8df` (item 1), `0x0808af45`
  (item 2, word lesson), `0x0808b970` (item 3), `0x0808af77` (item 4, word
  lesson), **`0x0808b9c1` (item 5 → VAR136=2)**].
- Menu item IDs at `0x0808c74e` are [513, 1027, 10, 38, 0] — **labels not
  decoded**; use the item **position** (5th/last) and confirm by the 7-TEXT
  sequence (§7).

### 5E. Records (traced) — reclist `0x080e289c` (op 0x20 at `0x0808ad26`/`0x0808ad3d`)

Only one live record: slot 0 → record at `0x080e288c`:
**ent 22, sel 14**, circle, beh 0 (X), off (20,148), radius 16. Slot 1 is the
terminator (ptr 0x0). Ent 22 is placed at (30,0) if FLAG177==1. Sel 14 → case 14
(`0x0808bbe4`). Not needed for transit.

NPC positions (setup `0x0808ab6c`, first entry): ent 23 (8,32), ent 24 (19,32),
ent 21 (11,0) [if FLAG675==0], ent 22 (30,0) [if FLAG177==1], ent 26 (0,0).
Ent 16 (15,27) [if VAR135==1, via the attr loader]; ent 19 (5,9) [if
VAR136≠3] or (0,15) [if VAR136==3].

### 5F. Entry from 4/3 (traced)

VAR40==3 → CALL `0x0808bec9`: PLACE ent 10 (39,16) (origin px (312,96);
WORDVAR[34]=312, WORDVAR[37]=96; feet ≈ (41,15) — **inside the sel-1 east
strip**), PLACE ent 13 (Bijou) (40,16), WORDVAR[42]=32, CALL `0x084abdb9`,
CALL `0x084aa082`, op 0x13 ×9, op 0x02, op 0x13 ×3, CALL `0x084abe51`. The
walk-in moves Hamtaro **west** into the room before the main loop starts.
**Provisional:** exact walk-in end position (expect feet col ≈32, row 15);
verify live that feet col ≤37 (clear of the sel-1 strip) before walking.

Other 4/4 entries (for reference): VAR40==5 → `0x0808be2f`; VAR40==6 →
`0x0808bd95`; VAR40==17 → `0x0808c068`; VAR40==8/16 → `0x0808bf63`;
VAR40==3 → `0x0808bec9` (above); default → `0x0808bc98`; FLAG234==1 →
`0x0808bd19`. Setup ends with VAR40=4 (`0x0808ae01`).

## 6. Live walkthrough

Starting state (given): 4/1, VAR130=2, saved slot 4
(`sandy-bay-var130-2-2026-11-05.State`). All tile coordinates are **feet
cells (col, row)**; use the pin to verify position after each entry/walk-in.
**Do not press B, Select, L, Start, or R while triggering a tile** (§1C) —
those buttons discard the selector. X = A button.

### Leg 0 — 4/1 (VAR130=2) → 4/7 (traced; recap of `tile_selector_report.md` §6B)

- Pin Hamtaro to **(12,3)** (one tile east of the sel-5 tile), pin OFF, then
  **Tab+Left hold** to walk west onto **(12,2)** while still holding Left.
- Sel 5 (Tile-A AUTO `0x0405`) → case 5 → FLAG11 (Left)==1 → **RELOAD 7 → 4/7**.
- Expected: scene 4/7, VAR40=7. If Left is not held at the step-on, case 5
  falls through to the FLAG6/FLAG8/FLAG9 checks and no exit fires; step off
  and retry.

### Leg 1 — 4/7 → 4/3 (traced)

- After the entry walk-in, **verify feet col ≤37** (clear of the sel-2 east
  strip, cols 38–41). If still on the strip, wait for the walk-in to finish
  / re-enter.
- Walk **south** along any clear column (e.g. col 32) to **feet row 36**.
  (ACTION tiles crossed on the way — sels 4/5/8/9/11 — do not fire on
  walk-on; the sel-2 strip is to the east, the sel-3 strip to the west.)
- Feet row 36 → sel 1 (Tile-A AUTO `0x0401`, rows 36–38) → case 1 →
  **RELOAD 3 → 4/3**. No button needed (AUTO).
- Expected: scene 4/3, VAR40=3, Hamtaro entering from the west edge.

### Leg 2 — 4/3 (west entry) → 4/2 (traced; forced by §3F)

- After the entry walk-in, walk **east** along row 16 (or any row 0–30) to
  **feet col 38**, facing east.
- Feet col 38 facing east → Tile B col 41 (`0xf900`, bit 11) → sel 4 →
  case 4 → **RELOAD 2 → 4/2**. No button needed (AUTO). Do not stop at col 38
  and turn — the trigger fires on the step-on.
- Expected: scene 4/2, VAR40=2. (VAR131 0→1 on entry — expected, harmless;
  do not advance the 4/2 story here.)

### Leg 3 — 4/2 → 4/3, east entry (traced, §4)

- In 4/2, walk **west** to the sel-2 AUTO strip at **col 2** (any row 3–31)
  while **holding Left** through the step-on.
- Sel 2 + FLAG11 (Left) → **RELOAD 3 → 4/3** (east entry).
- Expected: scene 4/3, VAR40=3, Hamtaro entering from the east edge
  (feet ≈ col 42, row 17 before the walk-in).

### Leg 4 — 4/3 (east entry) → 4/4 (traced, with one live check)

- After the entry walk-in, **verify feet col ≥39** (east of the sel-4 trigger
  at col 38). **Provisional — see §7.** If feet col ≤38, stop and report;
  do not walk east (it would re-trigger sel 4 → 4/2).
- Walk **east** to **feet col 43**, facing east (one to four tiles from the
  entry position).
- Feet col 43 facing east → Tile B col 46 (`0xf880`, bit 11) → sel 2 →
  case 2 → **RELOAD 4 → 4/4**. No button needed (AUTO).
- Expected: scene 4/4, VAR40=4, Hamtaro entering from the east edge.

### Leg 5 — 4/4: raise VAR136 to 2 (traced)

- After the entry walk-in, **verify feet col ≤37** (clear of the sel-1 east
  strip, cols 38–41).
- Walk **west** along **row 15** to the sel-12 ACTION frame at
  **feet col 4–9** (row 15, cols 4–9). Avoid row 17 (the sel-10 AUTO frame,
  cols 12–21 — harmless at VAR133=0 but it runs a movement cutscene) and do
  not overshoot west to col 1 (sel-3 AUTO strip → 4/5).
- **Press X** while standing on a sel-12 tile → sel 12 → case 12 → 5-item
  menu. (X must be pressed; standing there does nothing.)
- Pick **menu item 5 (the last/bottom item)**. Menu labels are undecoded
  (§5D); confirm by what follows.
- Advance the **seven TEXTs** (`0x8488f60`, `0x8488fa8`, `0x8488fe9`,
  `0x8489009`, `0x8489070`, `0x8489079`, `0x84890bb`) — one X press each, as
  with the 4/1 cutscenes.
- Expected: **VAR136=2** (verify with var136_diag). If only one TEXT
  (`0x84890dd`) plays, VAR136 was already ≥2 — also fine.
- (Alternative, not needed now: case-11 item 1 → VAR136=4, but sel 11 only
  exists once VAR136==3, which comes later from 4/1.)

### Leg 6 — 4/4 → 4/3 → 4/7 → 4/1, return (traced, with one live check)

- **4/4 → 4/3:** from the sel-12 frame (west, row 15), walk **east** along
  row 15 to **feet col 38** → sel 1 (Tile-A AUTO `0x0401`, cols 38–41) →
  case 1 → **RELOAD 3 → 4/3**. (Crossing the sel-5 ACTION frame at cols 22/30
  is safe — ACTION tiles need X. Stay on row 15 to avoid the sel-10 AUTO
  frame on row 17.)
- **4/3 → 4/7:** walk **south** to the map's south edge, **feet row 33**,
  facing south → Tile B row 34 (`0xf8c0`, bit 11) → sel 3 → case 3 →
  **RELOAD 7 → 4/7**. **Provisional — see §7:** the south edge's walkability
  is not confirmed statically (attr rows 31–33 are `0xf000`, but attr ≠
  collision). If the southward path is blocked, use the fallback below.
  - *Fallback (traced):* from 4/3 walk east to feet col 38 → sel 4 →
    **4/2**, then in 4/2 walk north to **feet row 2** (sel-1 AUTO strip,
    row 2, cols 3–38) while **holding Up** → sel 1 + FLAG12 → **RELOAD 1 →
    4/1**. This bypasses 4/7 entirely.
- **4/7 → 4/1:** walk **east** to **feet col 38** (any row 9–35) → sel 2
  (Tile-A AUTO `0x0402`, cols 38–41) → case 2 → **RELOAD 1 → 4/1**. No button
  needed (AUTO).
- Expected: scene 4/1, VAR40=1.

### Leg 7 — 4/1 re-entry: VAR130=3 → cutscene B → VAR130=4 (traced; recap)

- On 4/1 entry with VAR130==2 and VAR136>=2, the entry machine (`0x08084612`,
  op 0x32 at `0x08084638`) sets **VAR130=3**.
- Cutscene B (seven TEXTs) advances VAR130 3→4 (`0x080853c6`). At VAR130=4
  (no patch) the sel-7/8 ACTION tiles return, unlocking the FLAG169 step
  and the later VAR136=3 step (4/1 5-item menu item 5).

## 7. Open items / provisional flags

1. **4/3 east-entry walk-in end position (Leg 4).** Traced: entry starts at
   feet col 42, row 17; the walk-in (CALL `0x084abdb9` + op 0x13 steps) moves
   Hamtaro west an unpinned distance. The route needs feet col ≥39 after the
   walk-in. **Live check:** read the feet position after entering 4/3 from
   4/2; if ≤38, report back before walking east (do not re-trigger sel 4).
   The game design implies the walk-in is short (otherwise 4/4 would be
   unreachable from 4/3, and the RELOAD 4 exit exists), but the distance was
   not pinned statically — the shared walk-in routine `0x084abdb9` sets
   velocities via natives `0x0804a581`/`0x0804a711`/`0x0804a881`/`0x08049471`
   and the displacement plays out over frames.
2. **4/3 south edge walkability (Leg 6, 4/3 → 4/7).** Traced: sel 3 is a
   Tile-B trigger at row 34 (`0xf8c0`), reached from feet row 33 facing
   south. The attr rows 31–33 are `0xf000`, but attr values do not block
   movement (collision is a separate map), so walkability is unconfirmed
   statically. **Live check:** try walking south to feet row 33; if blocked,
   use the traced fallback (4/3 → 4/2 → 4/1, Leg 6 fallback).
3. **4/7 / 4/4 entry walk-in end positions (Legs 1, 5).** Traced: both entries
   start with feet inside the east AUTO strip (4/7: feet (41,19); 4/4: feet
   (41,15)) and walk west before the main loop starts. Expected end: feet
   col ≈32, clear of the strip. **Live check:** verify feet col ≤37 after
   each entry; if still on the strip, the walk-in did not complete.
4. **Case-12 menu item labels (Leg 5).** The 5-item menu ids
   (`0x0808c74e`: [513, 1027, 10, 38, 0]) were not decoded to text. Use the
   item **position** (5th/last) and confirm by the 7-TEXT sequence. If the
   wrong item is picked, no VAR136 change occurs and the menu can be
   re-triggered (sel 12 is repeatable).
5. **VAR136=3 source (later step, not this milestone).** VAR136=3 is set only
   in 4/1 (`0x080850f1`/`0x08085160`, 5-item-menu item 5), which needs the
   sel-7/8 ACTION tiles that return at VAR130 3–4/5–9. After Leg 7, the next
   step is: 4/1 5-item menu item 5 → VAR136=3 → re-enter 4/4 (sel-11 patch
   applies) → case-11 item 1 → VAR136=4. Not traced in detail here.
6. **4/4 case 10 (sel-10 AUTO frame).** Traced as a gated cutscene, not an
   exit. At VAR133=0 it runs a movement sequence and returns to the main
   loop; the exact movement was not decoded. Avoid row 17 cols 12–21 when
   walking in 4/4 (use row 15).
7. **4/4 case 14 (sel 14, ent 22 record).** Handler at `0x0808bbe4` not
   traced in detail. Not needed for transit (ent 22 is at (30,0), only placed
   if FLAG177==1).
8. **Subtype-4 exit handler.** Confirmed unreachable via normal input (§1B).
   There is no button combination that opens the world-map/hub exit from
   4/7, 4/3, or 4/4; use the room RELOADs (and 4/1's sel-4 tile for the
   world map).

## 8. Correction note (traced)

The s42 room-exit list ("4/7→1,3,6", "4/3→2,4,7") is correct as a list of
**which RELOADs exist** in each room's SWITCH, but it was over-merged through
shared tail code and says nothing about **which selector reaches each
RELOAD**. This report replaces it with the per-selector mapping:
- 4/7: sel 1 → 4/3, sel 2 → 4/1, sel 3 → 4/6 (all AUTO edge strips).
- 4/3: sel 2 → 4/4, sel 3 → 4/7, sel 4 → 4/2 (all Tile-B triggers; sel 2
  only from the east side).
- 4/4: sel 1 → 4/3, sel 2 → 4/6 (likely unreachable), sel 3 → 4/5,
  sel 8 → 4/17, sel 9 → 4/8/4/17 (menu paths).
- 4/2: sel 1 + Up → 4/1, sel 2 + Left → 4/3, sel 3 + Up → 4/1 / + Left → 4/3.
- The dispatch itself is one idiom, not two: VAR96 is the input subtype in
  all five rooms; the room SWITCH always reads `[0x03001fac]`.

## 9. Files

- Report: `~/workspace/hamtaro/sandy_4734_route_report.md` (this file).
- Scripts: `~/workspace/hamtaro/r4734_a.py` (scene table), `r4734_b.py` (4/7
  dump), `r4734_c.py` (op handlers), `r4734_d.py` (4/3 dump → `/tmp/r4734_43.txt`),
  `r4734_e.py`/`r4734_f.py` (4/7 blob + records), `r4734_g.py` (4/3 blob +
  records), `r4734_h.py` (4/4 dump → `/tmp/r4734_44.txt`), `r4734_j.py`
  (4/4 blob), `r4734_k.py` (walk-in routines / op 0x13), `r4734_l.py`
  (input detection + subtype census).
