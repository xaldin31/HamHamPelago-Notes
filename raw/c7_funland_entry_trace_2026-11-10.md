# Couple-7 Fun Land entry trace — static-only (2026-11-10)

Static only. No emulator, live state, repo, or ROM touched. Method: hamtools
script walker (`g11_lib.py`: `linear`, `dfs`, `decode`) + LZ77 attr-blob dumps
+ Capstone Thumb disassembly of the sampler/NATIVE routines. Probe scripts
`c7t_a.py` … `c7t_z.py` (plus `c7t_z2.py`–`c7t_z7.py`) in `~/workspace/hamtaro/`;
their outputs were captured under `/tmp/c7t_out/` (ephemeral — wiped on VM
reset; this report is the durable record). Base ROM:
`~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3).

Conventions: scene/subscene written `4/12`, `3/17`; `VARnn` = byte var nn
(`0x02003990 + nn`); `wordVARn` = u16 word var n (`0x0201d0b0 + 2*n`);
`FLAGnn` = script flag nn (byte `0x03002170 + (nn>>3)`, bit `nn&7`); op `0x0d`
= RELOAD subscene, `0x0e` = LOAD scene, `0x46` = SET/CLR flag, `0x1e` = CALL,
`0x1d` = SWITCH (1-based: `table[SEL−1]`), `0x24` = MENU, `0x41` = OP41
(selector → VAR96), `0x28` = input dispatch (reads `[0x03002c40]` directly).
`VAR79` = award selector (`0x02003a09`); `VAR96` = `0x020039f0`.

Live starting state (verified 2026-11-10, NOT re-checked here): Hamtaro in
Sandy Bay 4/12 free roam, checkpoint `sandy-412-couple5-2026-11-10.State`
(md5 `198ccfa4`); FLAG312=1 (couple 5 reunited), var52=6, var79=5, var429=3;
couple 7 pending (FLAG388=false); Fun Land quest vars all 0 (var144=0,
var147=0, var149=0, var154=0, var167=0, var169=0); FLAG386=true;
FLAG187 (Trash) = false; area flags 64/65/66/67 all 1 (Fun Land unlocked on
the world map); loves=2.

## Verdicts up front

1. **4/12 → 4/9 exit: FOUND, ungated.** SEL=2 handler `0x080942b0` →
   RELOAD 9 (`@0x080942eb`), no branches at all. Tiles: front-encoded
   `0xf880` row 23, cols 11–15, in both 4/12 attr blobs (`0x083446e4`
   var52≠5, `0x0834491c` var52==5 — identical for SEL=2). Live: pin
   `(13,24)` (one row SOUTH of the tile row; the pin faces UP) + X-press
   2 s. Fallback: pin `(13,23)` + X-press, or pin `(13,22)` facing south
   + X. See §1 for the feet-vs-front reasoning.
2. **NO natural direct LOAD 10 (world map) or LOAD 4 (hub) trigger exists
   in 4/12.** The only script paths are through the 9-item exit menu
   (`CALL 0x080843ed`), reached only when `[0x03002c40]==4` — and no code
   in the ROM ever writes 4 there (proven in
   `exit_menu_trigger_2026-11-07.md`: B→1, Select/L→2, Start/R→3,
   A/D-pad→0). The exit menu is dead code in vanilla. Do NOT spend live
   time pressing Start/Select/R trying to open it. The route to the world
   map is the room graph (§3–§4).
3. **4/9 → 4/1 route: 4/9 → 4/8 → 4/1, both legs traced.** 4/9 SEL=3
   (`0x08091517`) → RELOAD 8 (the `var429==2` divert does NOT apply: on
   re-entering 4/9 with var52=6 the entry chain derives **var429=4**,
   `@0x08091c27` — live var429 will change 3→4 on arrival). 4/8 → 4/1 is
   the SEL=6 NPC's menu `[1,2,3,4,48]`, item 5 Heyhoo → cutscene → RELOAD
   4 (`@0x08090bd5`). The SEL=6 NPC's tile is NOT in the 4/8 blob — live
   entity dump needed in 4/8 (§3).
4. **4/1 world-map exit: the (2,35) sel-4 tile hypothesis is REFUTED as a
   world-map exit.** Tile (2,35)=`0x0404` (feet SEL=4) is real, but its
   handler `0x080848b5` dispatches on the held direction: Down → RELOAD 2
   (4/2), Left → RELOAD 7 (4/7). The VAR96==4 exit handler `0x080845e0`
   is real (9-item menu; item 9 → LOAD 10) but unreachable naturally
   (see verdict 2). **The natural 4/1 → world-map route is the Digdig
   menu: SEL=1 word menu (A-press), item 4 Digdig → `0x080850bf` → LOAD
   scene 10 (`@0x080850db`), unconditional.** A generic A-press menu's
   item 4 also reaches the shared Digdig-hole routine (`CALL 0x084ae8c1`)
   as a fallback (§4).
5. **World map → Fun Land: cursor 3 + A-press → LOAD scene 3; VAR15
   decides the landing room.** Dispatch `0x080cffa5` (SEL=VAR108): cursor
   3 → `0x080cfff7` (SETWORDVAR var34=120, var35=89, CALL `0x080d004c`,
   LOAD scene 3). No VAR15 write in the dispatch — VAR15 carries over.
   The 3/0 router `0x0806f29c` then: VAR15≥1 → router dispatch
   (`0x0806f303`: VAR15=k → RELOAD k; fall-through → RELOAD 2);
   VAR15==0 AND FLAG2==0 → RELOAD 2 (3/2). FLAG2 has no writer in ROM,
   so the 6-item destination menu never appears. **Natural landing is
   3/2** (the right one: Scrub-E lesson + Trash live there). The var15
   holder trick works too: hold VAR15=17 → 3/17 direct; VAR15=14 → 3/14
   direct (stage-1 room); VAR15=10/12 → 3/10 / 3/12. **Verify VAR15
   before the A-press** — a stale nonzero value misroutes (§5).
6. **VAR144 stage 1: entering ANY of 3/10, 3/12, 3/14 with var144==0 sets
   var144=1** (entry cutscene; the three are redundant alternatives).
   Each room's entry first sets its companion var 0→1, then the stage-1
   subroutine sets the companion var to 2, var169=1, and var144=1 (§6).
7. **Scrub-E lesson (3/2): SEL=11 case `0x08070fb6`, 7-item menu
   `[1,2,3,4,10,11,0]`, item 6 Scrub-E.** Gates: **FLAG710==1** (armed by
   the SEL=9 NPC's menu item 3 Tack-Q, only while Scrub-E unlearned AND
   FLAG710==0 AND Trash not owned) and VAR225/VAR226==1 (set by SEL=10
   menu item 1 Hamha, and by the item-6 path itself). FLAG81 (Scrub-E
   learned) has no script SETFLAG in scene 3 — it is set by the shared
   learn routine. The SEL=9/10/11 NPC tiles are NOT in the 3/2 attr blob;
   identify them live by their menus (§7).
8. **VAR144 chain in 3/17: 1→2 (sel-7 item 5 Yep-P), 2→3 (sel-7 item 1
   Hamha → Yep/No menu item 1 Yep), 3→4 (RE-ENTRY cutscene, needs
   var143≥2), 4→5 (sel-8 item 5 Chukchuk).** Award: sel-10 item 6
   Scrub-E at var144==5 → FLAG388=1, VAR79=11 (§8).
9. **Two corrections to prior docs (both matter for live planning):**
   - **Stage 5 requires Trash OWNED (FLAG187==1), not clear.**
     `funland_static_2026-11-05.md` §1.1 states it backwards, and the
     2026-11-10 pre-flight note ("FLAG187-clear is satisfied") inherits
     the error. The sel-8 item-5 path is `BRFLAG flag187 sense=0 →
     0x08081499` (refusal TEXT when clear); the fall-through (flag set)
     does `SETVAR var144=5; FLAG187=0` — the robot TAKES the Trash.
     Current FLAG187=false means **stage 5 is BLOCKED until Trash is
     picked up in 3/2** (`0x080712f5` sets FLAG187=1).
   - **wordVAR0 is NOT a learned-words score and NOT at `0x02003990`.**
     wordVAR0 is the u16 at `0x0201d0b0`. NATIVE `0x08049649` copies the
     selected NPC entity's pixel X (struct +0x1a) into wordVAR0 and pixel
     Y (+0x22) into wordVAR1. So `wordVAR0>=176` = robot NPC's pixel X ≥
     176 (tile col ≥ 22) — a POSITION check. The live pre-flight read
     (u16 @`0x02003990` = 513) is the wrong address and means nothing.
     Moreover the `>=176` branch only selects a cutscene variant: both
     branches converge to `SETVAR var144=2`, so it does NOT gate the
     1→2 advance at all (§8).

## 1. 4/12 → 4/9 exit

### 1.1 Main loop and dispatch

4/12 entry `0x08094170`: CALL `0x08095562`, CALL `0x080955e0`, OP05,
PLAYERLOOP, then the main loop at `0x0809417a`:

```
0x0809417a  OP05
0x0809417b  PLAYERLOOP
0x0809417c  OP41 selector->VAR96
0x08094184  BR var96==0 -> 0x080941a9        (tile SWITCH)
0x0809418e  op 0x28                          (input dispatch, reads [0x03002c40])
0x08094193  SWITCH n=5 targets=['0x0809417a', '0x08094239', '0x0809420e',
                                 '0x080941c8', '0x0809417a']
0x080941a9  SWITCH n=6 targets=['0x0809428a', '0x080942b0', '0x080942ed',
                                 '0x0809438c', '0x0809441c', '0x080944e']
            (SEL=1..6 handlers)
```

Tile SWITCH: SEL=1 → `0x0809428a` (4-item menu), **SEL=2 → `0x080942b0`**,
SEL=3 → `0x080942ed` (the couple-5 handler: SETVAR var18=19, `BR
var429==2` → divert, `BRFLAG flag312` → skip, MENU 6 `[1,2,3,4,44,0]`),
SEL=4 → `0x0809438c`, SEL=5 → `0x0809441c`, SEL=6 → `0x0809444e`.
(SEL=4 is the live-probed word menu, not an exit. SEL=1's menu item-4
targets include `0x08094859` → CALL `0x084ae8c1`, the Digdig stub — see §4.)

### 1.2 SEL=2 handler — RELOAD 9, ungated

```
0x080942b0  op 0x10
0x080942b6  SETWORDVAR var36=88
0x080942bb  SETWORDVAR var37=152
0x080942c0  CALL 0x084aca30
0x080942c5  CALL 0x084ad16f
0x080942ca  op 0x10
0x080942d0  op 0x2
0x080942d3  CALL 0x084a9fcc
0x080942d8  NATIVE 0x08020769
0x080942e6  CALL 0x08095472
0x080942eb  RELOAD 9
```

No BR, BRFLAG, or MENU anywhere in the handler: **no gate**. The
SETWORDVARs (88,152) are Hamtaro's spawn position in 4/9 (pixel (88,152)
= tile (11,19)). DFS from the 4/12 entry confirms RELOAD 9
(`@0x080942eb`) is the room's only RELOAD exit; the other terminals are
LOAD scene 10 / LOAD scene 4 (both inside the dead exit-menu dispatch,
§2) and the word menus.

### 1.3 Tiles — attr blobs

Both 4/12 attr blobs carry the same SEL=2 cells (LZ77-decoded, 48×48):

- `0x083446e4` (var52≠5 branch) and `0x0834491c` (var52==5 branch):
  SEL=2 = **row 23, cols 11–15**, value `0xf880`, and nothing else.
  (The two blobs are identical for SEL; the var52 branch changes other
  tiles, not this exit. Current var52=6 uses the var52≠5 branch.)

Encoding (validated against the live-proven 4/9/4/11 recipes): value
`0xf880` has bit `0x800` set and bit `0x400` clear, so these are
**FRONT tiles**: SEL = `(v & 0x3c0) >> 6` = 2. The sampler (OP41) yields
SEL=2 when Hamtaro FACES one of these cells. (Contrast the feet encoding
`0x040x`, bit `0x400` set, SEL = `v & 0x3f`, used by the 4/1 blob §4 and
the 4/11 SEL=1 tile.) The blob-load sites are op `0x07` at `0x08095941`
(blob `0x083446e4`) and `0x08095961` (blob `0x0834491c`), chosen by the
entry CALLs `0x08095562`/`0x080955e0`.

### 1.4 Live instruction

The pin script faces Hamtaro UP (north), so the faced tile is one row
above the pinned cell:

1. Pin `(13,24)` — one row SOUTH of the tile row — pin ON, then X-press
   2 s. Faced tile is (13,23), a SEL=2 cell → handler `0x080942b0` →
   RELOAD 9 → 4/9 at tile (11,19).
2. If nothing fires: pin `(13,23)` + X-press 2 s (feet-tile hypothesis —
   unproven for front-encoded tiles, but cheap to try; the 4/9 SEL=2
   recipe "pin ON the tile + X" worked there because the tile in front
   was also a SEL tile, so it does not discriminate).
3. If still nothing: pin `(13,22)` + hold K (south) 2 s (step onto the
   row-23 tile from the north) or pin `(13,22)` + X-press (faced tile is
   (13,23) only if facing is south — the pin forces facing UP, so prefer
   step 1; use the walker/`set_dir` only if step 1 fails).

Note the earlier grid probe of 4/9 SEL=4 missed row 8 the same way — the
4/12 row-23 tiles sit BELOW the room's midline, where nobody had looked.
Do NOT re-probe SEL=4 as an exit (word menu, probed live 2026-11-10).

## 2. No direct LOAD 10 / LOAD 4 from 4/12

The input SWITCH at `0x08094193` (see §1.1) has one exit-menu target:

```
VAR96=4 -> 0x080941c8:  CALL 0x080843ed        (9-item exit menu)
                        SEL=VAR96
                        SWITCH n=4 targets=['0x080941e7', '0x080941f3',
                                             '0x080941fd', '0x08094202']
  0x080941e7: CALL 0x0808446c; CALL 0x08095472; LOAD scene 4   (hub)
  0x080941f3: CALL 0x0804e2fc; JMP loop                        (Boutique Ham)
  0x080941fd: JMP loop                                        (cancel)
  0x08094202: CALL 0x0808446c; CALL 0x08095472; LOAD scene 10  (world map)
```

The exit-menu routine `0x080843ed` opens MENU count=9, items
`[150,151,152,153,154,155,95,96,103]` (six room names, Boutique, cancel,
world map), SWITCH n=9 → `0x08084427…0x08084467`:

| menu item | sets | then (via SEL=VAR96) |
|---|---|---|
| 1 | var15=1, var96=1 | LOAD scene 4 → hub router → RELOAD 1 (4/1) |
| 2 | var15=5, var96=1 | LOAD scene 4 → RELOAD 5 (4/5) |
| 3 | var15=6, var96=1 | LOAD scene 4 → RELOAD 6 (4/6) |
| 4 | var15=15, var96=1 | LOAD scene 4 → RELOAD 15 (4/15) |
| 5 | var15=8, var96=1 | LOAD scene 4 → RELOAD 8 (4/8) |
| 6 | var15=1, var96=1 | LOAD scene 4 → RELOAD 1 (4/1) |
| 7 | var96=2 | CALL `0x0804e2fc` (Boutique Ham) |
| 8 | var96=3 | cancel (JMP loop) |
| 9 | var96=4 | LOAD scene 10 (world map) |

(The hub router `0x0808436a`: `SEL=VAR15; SETVAR var15=0; SWITCH n=19` —
VAR15=k → RELOAD k, k=1..19.)

**Why it cannot fire naturally.** This is the settled result of
`exit_menu_trigger_2026-11-07.md` (adopted here, not re-litigated): the
dispatch selector is the per-frame input-subtype cell `[0x03002c40]`,
written ONLY by the native input handler (`0x080067d4`) and the per-frame
clear (`0x080062d8`/`0x0800631c`). Whole-ROM literal census: the cell is
ever written only 0 (clear), 1 (B newly pressed, `0x0800682c`), 2
(Select/L newly pressed, `0x08006868`), 3 (Start/R newly pressed,
`0x08006886`). **No code writes 4, and no button combination produces
4.** Family-B rooms (4/12, 4/9, 3/17, 3/1) read the cell directly via op
`0x28`; Family-A rooms (4/1, 4/8) read VAR96 immediately after OP41
copies the cell into it — either way the tested value is the cell, and a
Lua-forced VAR96=4 is overwritten before the branch is evaluated
(re-tested 2026-11-07, `exit_menu.lua`: did not open the menu). The one
accidental sighting was a Lua-write timing artifact. The menu is
reachable only by writing the script pc directly to a CALL site — a
test-only injection, not a route.

**Consequence for the live plan:** the ONLY way out of Sandy Bay to the
world map is the room graph: 4/12 → 4/9 → 4/8 → 4/1 → Digdig menu (§4).
Do not attempt the exit menu live.

## 3. 4/9 → 4/1 route

### 3.1 4/9 → 4/8: SEL=3, ungated at current state

4/9 main loop `0x080913db`: OP41 → `BR var96==0 → 0x08091409` (tile
SWITCH n=9) else op `0x28` + SWITCH n=5 → `[loop, 0x080914a8 (learn),
0x08091486 (award), 0x08091434 (exit menu — dead, §2), loop]`. The exit
dispatch `0x08091434` has the same shape as §2 (CALL `0x080843ed`,
SEL=VAR96, SWITCH n=4; DFS terminals include LOAD scene 4
`@0x08091465` and LOAD scene 10 `@0x08091484`).

SEL=3 handler `0x08091517`:

```
0x08091517  BR var429==2 -> 0x08091a27        (TEXT divert)
0x08091521  OP05
0x08091522  op 0x10
0x08091528  SETWORDVAR var36=88
0x0809152d  SETWORDVAR var37=176
0x08091532  CALL 0x084aca30
0x08091537  CALL 0x084ad16f
0x0809153c  op 0x10
0x08091542  op 0x2
0x08091545  CALL 0x084a9fcc
0x0809154a  SETVAR var173=0
0x0809154e  RELOAD 8
```

Tiles: 4/9 blob `0x08339f90` SEL=3 = row 29, cols 11–15 (`0xf8c0`,
front-encoded). Live: pin `(13,30)` (south of the tile row, facing
north) + X-press 2 s. (The var52-quest recipe "pin (35,8) + L hold" was
a drift artefact of the same exit; the (13,30)+X form follows the §1
front-tile rule.)

**var429 on arrival:** the 4/9 entry chain (`0x080913d0`: CALL
`0x08091bd9`, CALL `0x08091c65`) derives var429 from var52:
var52==4 → 2 (`@0x08091c15`); var52≥5 → 3 (`@0x08091c1e`); **var52==6
→ 4 (`@0x08091c27`)**. The live value will therefore change 3→4 on
entering 4/9 from 4/12. The SEL=3 divert needs var429==2, so it does
NOT apply; SEL=2 (→4/10) has the same `BR var429==2` divert and is
likewise undiverted. No action needed — just expect var429=4 in the
post-arrival read.

### 3.2 4/8 → 4/1: SEL=6 menu, item 5 Heyhoo

4/8 main loop `0x0809060f`: OP41 → `BR var96==4 → 0x0809067e` (exit
dispatch, dead §2) → `BR var96==2 → 0x08090885` → `BR var96==3 →
0x0809086b` → SWITCH n=7 (SEL=1..7). 4/8 blob `0x08336e5c` (48×32) has
only SEL=1 feet tiles `0x0401` at (12–14,10): SEL=1 + Up (flag12) →
`0x080908df` → RELOAD 9 (4/9) — the live-proven recipe (pin (13,12),
hold Up). The other SELs are NPC-front selectors, not blob tiles.

SEL=6 case `0x080909cf`: MENU count=5 items `[1,2,3,4,48]` (Hamha,
Hif-hif, Tack-Q, Digdig, Heyhoo), SWITCH n=5 → `[0x08090bd7,
0x08090c5a, 0x08090c8c, 0x08090cce, 0x08090d7d]`. Item 5 (Heyhoo) →
`0x08090d7d`: NATIVE `0x08049649`, entity placement, CALLs, JMP
`0x08090ab0` → the cutscene block `0x08090a22`–`0x08090b80` (entity
placement, `BR wordvar0>=136` variants) → JMP `0x08090b7b` → `0x08090b82`
… OP05, `BR var96==0` spin → **RELOAD 4 (`@0x08090bd5`)** → 4/1.
(The same RELOAD-4 block is also reached from menu-item tails at
`0x08090c3c` and `0x08090d78`; the SEL=6 item-5 path is the traced one.)

**Live instruction (open):** the SEL=6 NPC's position is not in the blob.
In 4/8, dump entities (same `dump_412_ents`-style script) and X-press
each NPC; the SEL=6 NPC is the one whose menu reads `[1,2,3,4,48]`
(5 items, item 5 = Heyhoo). Pick item 5 (Down ×4 from cursor 0, 2 s
X-hold to select), then advance the boat cutscene TEXT with A-presses
until RELOAD 4 fires. Save in 4/1 on arrival (new checkpoint; do NOT
overwrite the 4/12 couple-5 checkpoint).

### 3.3 4/8 → 4/9 (for reference)

SEL=1 tiles (12–14,10), handler `0x080908c5`: NATIVE `0x080498f5`,
`BRFLAG flag12` (Up held) → `0x080908df` → RELOAD 9. Live-proven:
pin (13,12) + hold I (Up) 2 s.

## 4. 4/1 world-map exit

### 4.1 The (2,35) sel-4 tile — real tile, wrong destination

4/1 blob `0x0831efb0` (48×36, loaded by op `0x07` `@0x080863ff`):
SEL=2 row 35, cols 3–38 (`0x0402`, feet); SEL=3 col 2, rows 13–34
(`0x0403`, feet); **SEL=4 (2,35) (`0x0404`, feet)**; SEL=5 (2,12)
(`0x0405`, feet). Raw value at (2,35) confirmed `0x0404`.

4/1 main loop `0x08084559`: OP41 → `BR var96==4 → 0x080845e0` (exit
handler, dead §2) → `BR var96==2 → 0x080847f8` (CALL `0x080d0fb0`,
award path) → `BR var96==3 → 0x080847e1` (CALL `0x080d01c4`, learn
path) → SWITCH n=13 (tile dispatch). SEL=4 handler `0x080848b5`:

```
0x080848b5  NATIVE 0x080498f5          (recompute flags from held keys)
0x080848ba  BRFLAG flag13 sense=1 -> 0x0808487f     (Down held)
0x080848c2  BRFLAG flag11 sense=1 -> 0x080848a3     (Left held)
0x080848ca  JMP 0x080845be              (fall through to flag menu)
0x0808487f  op 0x3b; CALL 0x084aba08; op 0x2; CALL 0x084a9fcc; RELOAD 2
0x080848a3  op 0x3b; CALL 0x084aba08; op 0x2; CALL 0x084a9fcc; RELOAD 7
```

So standing on (2,35): **hold Down → RELOAD 2 (4/2); hold Left →
RELOAD 7 (4/7)**. The same two targets serve SEL=2 (row 35, Down →
RELOAD 2) and SEL=3 (col 2, Left → RELOAD 7). There is NO world-map
branch anywhere in the SEL=4 handler. **Hypothesis refuted.** (The
(2,35) tile is still useful: it is the 4/1→4/2 and 4/1→4/7 exit.)

### 4.2 The VAR96==4 exit handler — real but unreachable

`0x080845e0`: CALL `0x080843ed` (9-item menu, §2) → SEL=VAR96 →
SWITCH n=4: `[0x080845ff (LOAD scene 4), 0x08084601 (CALL 0x0804e2fc,
loop), 0x0808460b (loop/cancel), 0x08084610 (LOAD scene 10)]`. Menu
item 9 → var96=4 → LOAD scene 10 (world map); items 1–6 → var96=1
(+ a var15 preset) → LOAD scene 4 → hub router. Correctly decoded,
unreachable naturally (§2). The same handler shape exists in 4/8
(`0x0809067e`), 4/9 (`0x08091434`), 4/12 (`0x080941c8`), 3/17
(`0x0808080f`), 3/1 (`0x0806f569`) — all dead for the same reason.

### 4.3 The natural route: Digdig menu → LOAD scene 10

SEL=1 handler `0x08084835` (tile/NPC unpinned — not in the 4/1 blob;
it is an NPC-front selector):

```
0x08084835  NATIVE 0x080498f5
0x0808483a  BRFLAG flag6 sense=1 -> 0x08084847      (A pressed)
0x08084842  JMP 0x08084559
0x08084847  CALL 0x084a9eee
0x0808484c  MENU count=4 items=[1, 2, 3, 4]
0x08084856  SWITCH n=4 targets=['0x08084c81', '0x08084e42',
                                 '0x08084e67', '0x080850bf']
```

Item 4 (Digdig) → `0x080850bf`:

```
0x080850bf  SETWORDVAR var34=216
0x080850c4  SETWORDVAR var35=104
0x080850c9  CALL 0x0804ae77c
0x080850ce  op 0x0b
0x080850d2  op 0x0b
0x080850d6  CALL 0x0804aa220
0x080850db  LOAD scene 10              (world map)
0x080850dd  CALL 0x0808524e
0x080850e2  CALL 0x084aec84
0x080850e7  BR var136>=3 -> 0x080850f5
0x080850f1  SETVAR var136=3
0x080850f5  BR var130==10 -> 0x08085109
... (var130/var133 post-load handling)
```

No branch between `0x080850bf` and the LOAD: **picking Digdig in the
SEL=1 menu loads the world map unconditionally.** This is the same
"Digdig hole" mechanism as Sunny 2/8 (item 4 Digdig → LOAD 10).

Fallback: the generic A-press menu. When no tile SEL matches, the loop
falls through to `0x080845be` (NATIVE `0x0804988d`, `BRFLAG flag9 →
0x080847e1`, `flag8 → 0x080847f8`, **`flag6` (A) → `0x0808480f`**), which
opens a 4-item menu whose item 4 → `0x080850b5` → CALL `0x084ae8c1`
(the shared Digdig-hole stub: NATIVE `0x08049ed1`, SEL=VAR96, SWITCH n=2
→ TEXT `0x0846c6b0`, OP41, `BR var96==2 → 0x084ae95e` …). The stub's
success branch was not fully decoded — use it only if the SEL=1 menu
route fails, and report what the TEXT says.

**Live instruction:** in 4/1, dump entities; find the NPC whose menu is
`[1,2,3,4]` and whose item-4 target is `0x080850bf` (distinguish from
the generic menu by RAM read of the menu table, or simply by trying:
item 4 → world map). Pick item 4 (Down ×3, 2 s X-hold). If no SEL=1 NPC
is found, press A on any non-SEL tile → generic menu → item 4 Digdig →
watch for the hole routine / TEXT.

4/1 entry note: Hamtaro spawns at (29,15) (world-map check-in). The
4/1 entry CALLs (`0x08084612`, `0x0808465d`, `0x0808529c`, `0x08085349`,
`0x080853da`) are var130/var40-gated setup blocks, not cutscenes that
block the exit.

## 5. World map → Fun Land entry

### 5.1 Dispatch — cursor 3 + A-press

World-map (scene 10) entry `0x080cfe24`: CALL `0x0805b98d` (`BR
var111==3` …), CALL `0x080cfe5a` (FLAG393=0, var96=0), CALL `0x080cfe63`,
then the map loop (`0x080cfe33`: OP05, NATIVE `0x080498f5`, ops `0x23` /
`0x22` — cursor movement/selection natives). The dispatch `0x080cffa5`
(no CALL referrers found by op — it is reached through the map loop's
native menu ops):

```
0x080cffa5  SEL=VAR108                     (world-map cursor)
0x080cffa8  SWITCH n=7 targets=['0x080cffd5', '0x080cffe6', '0x080cfff7',
                                 '0x080d0008', '0x080d0019', '0x080d002a',
                                 '0x080d003b']
  cursor=1 -> 0x080cffd5: SETWORDVAR var34=142, var35=50,  CALL 0x080d004c, LOAD scene 1
  cursor=2 -> 0x080cffe6: SETWORDVAR var34=172, var35=16,  CALL 0x080d004c, LOAD scene 2
  cursor=3 -> 0x080cfff7: SETWORDVAR var34=120, var35=89,  CALL 0x080d004c, LOAD scene 3
  cursor=4 -> 0x080d0008: SETWORDVAR var34=46,  var35=105, CALL 0x080d004c, LOAD scene 4
  cursor=5 -> 0x080d0019: SETWORDVAR var34=180, var35=101, CALL 0x080d004c, LOAD scene 5
  cursor=6 -> 0x080d002a: SETWORDVAR var34=78,  var35=40,  CALL 0x080d004c, LOAD scene 6
  cursor=7 -> 0x080d003b: SETWORDVAR var34=34,  var35=28,  CALL 0x080d004c, LOAD scene 7
```

`CALL 0x080d004c`: op `0x0b`, `BRFLAG flag2 sense=1 → 0x080d0062`, CALL
`0x084aa220` — a flag2-gated transition effect, no VAR15 write.
**No VAR15 write anywhere in the dispatch**: VAR15 carries over from
the previous room into scene 3.

Cursor VAR108 (byte var 108, `0x020039fc`): written by native code in
the map loop, not by script (whole-ROM census: only 5 SETVAR var108
sites, none in scene 10). Cursor map (verified live for Sandy): 1
Clubhouse, 2 Sunny, 3 Fun Land, 4 Sandy, 5 Boo, 6 Wild, 7 Spat. From
the 4/1 world-map arrival the cursor will be wherever it was left
(Sandy = 4 on the last check-in); move it to 3 with one Up press
(verify VAR108 by RAM read), then A-press (2 s hold — menu selection
needs the long hold, per the Sesam-E finding).

### 5.2 The 3/0 router — VAR15 decides the landing room

Scene 3 entry = the 3/0 router `0x0806f29c`:

```
0x0806f29c  CALL 0x0806f39e        (SETVAR var40=0; if var37!=0 SETVAR var37=4)
0x0806f2a1  CALL 0x080cbf80        (BR var127>=1 -> RET; else FLAG272=0, FLAG409=0)
0x0806f2a6  BR var15>=1 -> 0x0806f303
0x0806f2b0  BRFLAG flag2 sense=0 -> 0x0806f303
0x0806f2b8  CALL 0x084a9f14
... (6-item destination menu [144..149])
0x0806f2db  MENU count=6 items=[144, 145, 146, 147, 148, 149]
0x0806f2e5  SWITCH n=6 targets=['0x0806f36a', '0x0806f368', '0x0806f376',
                                 '0x0806f370', '0x0806f380', '0x0806f37a']
0x0806f301  LOAD scene 0          (unreachable fall-through)
0x0806f303  SEL=VAR15
0x0806f306  SETVAR var15=0
0x0806f30a  SWITCH n=22 targets=[RELOAD 1, RELOAD 2, ..., RELOAD 22]
            (VAR15=21 also SETVAR var458=3)
            fall-through (VAR15==0 or >22) -> RELOAD 2  (@0x0806f364)
```

So:

| VAR15 on LOAD 3 | FLAG2 | result |
|---|---|---|
| 0 | 0 | **RELOAD 2 → 3/2** (fall-through) |
| 0 | 1 | 6-item menu → item 1 RELOAD 3, 2 RELOAD 2, 3 RELOAD 9, 4 RELOAD 6, 5 RELOAD 14, 6 RELOAD 11 |
| k (1..22) | any | RELOAD k (VAR15 cleared to 0 by the router) |

FLAG2 has NO writer anywhere in the shipped ROM (settled 2026-11-08
re-scope; do not hunt it), so in this lineage FLAG2==0 and the menu
never appears. **The natural landing is therefore 3/2 whenever VAR15==0
on world-map entry.**

**VAR15 warning (live check required):** VAR15 persists across rooms
(it is only cleared by the 3/0 router itself, the 4/0 hub router, and
the world-map var15 holders). A stale nonzero VAR15 — e.g. left over
from a Sunny var15=11/7/18 router entry in another lineage — would land
Hamtaro in the wrong Fun Land room (VAR15=11 → 3/11, etc.). Before the
world-map A-press, READ var15 (`0x0200399f`); if it is not 0, either
clear it with a one-shot (VAR15=0 is the vanilla state after any hub
visit) or use the holder deliberately (below).

**Holder shortcuts (proven mechanism, same as Sunny var15=11/7/18):**
hold VAR15=k with a `keep_var15_<k>.lua` holder through the world-map
A-press; the 3/0 router reads it and RELOADs to room k; **stop the
holder as soon as the subscene changes** (a holder outliving the router
dispatch broke the 7/2 transition in 2026-11-09 — same hazard here).
Useful values: VAR15=17 → 3/17 direct (skip the whole Fun Land
approach); VAR15=14 → 3/14 direct (stage-1 room); VAR15=10 → 3/10;
VAR15=12 → 3/12; VAR15=1 → 3/1. The natural route (VAR15=0 → 3/2) is
preferred for the first entry, because 3/2 holds the Scrub-E lesson and
the Trash pickup that the later stages require.

## 6. VAR144 stage-1 triggers (3/10, 3/12, 3/14)

There are exactly three SETVAR var144=1 sites in the ROM
(`0x08079107`, `0x0807bcdf`, `0x0807e173`), one per room, each the tail
of an ENTRY subroutine. All three are guarded the same way: the room
entry first sets its companion var 0→1, then CALLs the stage-1
subroutine, which runs its body only if the companion var == 1, then
sets the companion var to 2, var169=1, and var144=1 (only if var144<1
— `BR var144>=1 → RET`).

### 6.1 3/10 — entry `0x08078c10`

```
CALL 0x08078cbd:  BR var154==0 -> 0x08078ccc: SETVAR var154=1
CALL 0x0807902f:  BR var154==1 -> 0x0807903a (body); else RET
  body 0x0807903a: CALL 0x080797d8, ... FLAG683 handling ...
  0x080790f5  SETVAR var154=2
  0x080790f9  SETVAR var169=1
  0x080790fd  BR var144>=1 -> 0x0807910b (RET)
  0x08079107  SETVAR var144=1
  0x0807910b  RET
```

3/10 blob `0x082f3fec` (48×36): SEL=1 feet (18,16) `0x0401`; SEL=2 feet
row 35 cols 8–30 `0x0402`; SEL=3 feet col 37 rows 10–30 (except 12)
`0x0403`; SEL=5 feet (37,12) `0x0405`. Tile SWITCH n=5:
SEL=1 → `0x08078e99`, SEL=2 → `0x08078f37` (both NATIVE +
`BRFLAG flag13` (Down) → exit targets — destinations not decoded here),
SEL=3 → `0x08078f7d` (menu), SEL=4 → `0x08078fa3`, SEL=5 →
`0x08079009` (menu). Record list `0x080e2750`: ent 27 sel 0 (off
(12,8)), ent 27 sel 5 (off (16,24)).

### 6.2 3/12 — entry `0x0807b590`

```
CALL 0x0807b671:  (var167 0->1 @0x0807b680, gated var167==0)
CALL 0x0807bc09:  BR var167==1 -> 0x0807bc14 (body); else RET
  body 0x0807bc14: CALL 0x08057240, CALL 0x0805727e, entity placement ...
  0x0807bcbe  SETVAR var167=2
  0x0807bcd1  SETVAR var169=1
  0x0807bcd5  BR var144>=1 -> 0x0807bce3 (RET)
  0x0807bcdf  SETVAR var144=1
```

Note: the 3/12 entry also contains the couple-8 award check (CALL
`0x0807bce4`: `BR var167==5 → award`, VAR79=8) — not applicable at
var167<5. 3/12 blob `0x082f5ea0` (48×29): SEL=1 feet row 22 cols 12–16
`0x0401`; SEL=2 feet row 22 cols 18–22 `0x0402`. Record list
`0x080e2820`: ent 37 sel 0, ent 37 sel 13.

### 6.3 3/14 — entry `0x0807dc80`

```
CALL 0x0807dd42:  BR var147==0 -> 0x0807dd51: SETVAR var147=1
CALL 0x0807e0db:  BR var147==1 -> 0x0807e0e6 (body); else RET
  body 0x0807e0e6: CALL 0x08057240, CALL 0x0805727e, entity placement ...
  0x0807e161  SETVAR var147=2
  0x0807e165  SETVAR var169=1
  0x0807e169  BR var144>=1 -> 0x0807e177 (RET)
  0x0807e173  SETVAR var144=1
```

3/14 blob `0x082fd824` (= `0x082fdaf8`, identical): SEL=1 feet col 2
rows 14–30 `0x0401`; SEL=2 feet col 36 rows 14–30 `0x0402`; SEL=3 feet
(2,13) `0x0403`; SEL=4 feet (36,13) `0x0404`. No record list
(`recl_src=0`).

### 6.4 Verdict

**Entering any ONE of 3/10, 3/12, 3/14 with var144==0 sets var144=1.**
The three are fully redundant alternatives; only one visit is needed,
and the visit also advances the room's companion var (var154/167/147)
to 2 and sets var169=1. (Companion-var writers, whole ROM: var154 =
1 `@0x08078ccc`, 2 `@0x080790f5`, 3 `@0x080817ff` (award path); var147
= 1 `@0x0807dd51`, 2 `@0x0807e161`, 3 `@0x0807e6f2`/`@0x080817f7`,
4 `@0x08082ffc`/`@0x080832ba`, 5 `@0x0807f9b8`, 6 `@0x0807f9af`, 7
`@0x0807e7b4`.) Fastest live route to stage 1: the VAR15 holder
(§5.2) straight to 3/14 (or 3/10/3/12); otherwise walk the Fun Land
room graph from 3/2 (3/2 → 3/3 / 3/7 / 3/1; the 3/3→3/10 and
3/7→3/12/3/14 edges were not decoded in this trace — live SEL dump in
3/3 and 3/7, or a follow-up static pass, is needed for the walking
route).

## 7. Scrub-E lesson site (3/2) + Trash + var143/var167

### 7.1 Room layout

3/2 main loop `0x080706cc`: OP41 → `BR var96==4 → 0x08070735` (exit
dispatch, dead §2) → `BR var96==2 → 0x080709d2` → `BR var96==3 →
0x080709bf` → SWITCH n=13 (SEL=1..13). 3/2 attr blob `0x082d6cd8`
(48×48, loaded by op `0x07` `@0x0807048b` → `0x0201e2d0`): SEL=2
front col 46 rows 0–35 (`0xf880`); SEL=3 front row 46 cols 0–39
(`0xf8c0`); SEL=4 front col 41 rows 29–32 (`0xf900`). Handlers:
SEL=2 → RELOAD 3 (`@0x08070ad4`); SEL=3 → RELOAD 7 (`@0x08070ae3`);
SEL=4 → RELOAD 1 (`@0x08070af2`); SEL=1 → LOAD scene 10
(`@0x08070ac5` — world-map exit; its tile is NOT in this blob, see
§7.4). A second blob `0x082db2a0` (loaded by `0x08071727`, called from
the SEL=12 lesson tail) carries SEL=1 feet row 37 cols 16–24 plus
SEL=2 row 46 / SEL=3 col 46 / SEL=4 col 41 — it is probably a
post-lesson (or neighbouring-room) layout, not the entry layout; do not
treat its row-37 SEL=1 as established for 3/2 entry.

### 7.2 The lesson: SEL=11, menu item 6 (Scrub-E)

SEL=11 case `0x08070fb6`:

```
CALL 0x084a9eee
MENU count=7 items=[1, 2, 3, 4, 10, 11, 0]     (Hamha, Hif-hif, Tack-Q,
                                                 Digdig, Lookie, Scrub-E)
SWITCH n=7 targets=['0x08070d37', '0x08070fe8', '0x08071000', '0x0807104f',
                    '0x0807107a', '0x0807109b', '0x08070b44']
```

Item 6 (Scrub-E, word 11) → `0x0807109b`:

```
0x0807109b  SETVAR var225=1
0x0807109f  SETVAR var226=1
0x080710a3  op 0x26
0x080710a9  op 0x26
0x080710af  OP05
0x080710b0  BR var225==1 -> 0x080710af      (spin until the async clears)
0x080710ba  BR var226==1 -> 0x080710af
0x080710c4  op 0x3d
0x080710c5  CALL 0x0804aed7f                 (lesson routine)
0x080710ca  CALL 0x0804ac612
...
0x080710ec  BRFLAG flag710 sense=1 -> 0x0807110e    (armed path)
0x080710f4  CALL 0x0807147b; TEXT ptr 0x0847a3a2       (refusal, flag710==0)
0x0807110e  (armed path) CALL 0x0807124d; CALL 0x0807145f;
            TEXT ptr 0x08479fe9; FLAG710=0 (@0x08071288, inside 0x0807124d);
            CALL 0x08071368 -> FLAG81-gated lesson-grant tail
```

The lesson-grant tail `0x08071368`: `BRFLAG flag81 sense=1 →
0x080713b5` (already learned); else FLAG233=1, FLAG234=1, NATIVE
`0x0804cef5`, CALL `0x0804aadf7` … (the shared learn routine sets
FLAG81 = word 11 + 70; **no op `0x46` SETFLAG for FLAG81 exists
anywhere in scene 3** — the flag is set by the routine, not by script).

**Gates for the lesson:**

- **FLAG710==1 (the arm).** Set ONLY by the SEL=9 NPC's menu item 3
  (see §7.3). Cleared (FLAG710=0) by the lesson tail itself
  (`@0x08071288`) and by the Trash-pickup path (`@0x08071229`) and the
  SEL=10 item-2 path (`@0x08071288` region). Other FLAG710=1 sites
  (`0x0805e46f`, `0x080a4020`, `0x080a4063`) are in Sunny/Boo code, not
  Fun Land.
- **VAR225==1 and VAR226==1.** Set by the SEL=10 menu item 1 (Hamha) →
  `0x08070d37` (`SETVAR var225=1 @0x08070d85`, `SETVAR var226=1
  @0x08070d89`), and also by the item-6 path itself (`0x0807109b`) —
  so in practice the binding gate is FLAG710, with var225/var226 as
  supporting state. (Note: stage 4/5 in 3/17 later set var225=var226=2.)
- FLAG81==0 (not yet learned) — otherwise the tail takes the
  already-learned branch.

### 7.3 Arming FLAG710 — SEL=9 NPC, menu item 3 (Tack-Q)

SEL=9 case `0x08070b4e`: MENU count=5 items `[1,2,3,4,10]`, SWITCH n=5
→ `[0x08070af4, 0x08070b78, 0x08070b90, 0x08070bd7, 0x08070c97]`.
Item 3 (Tack-Q) → `0x08070b90`:

```
0x08070b90  SETVAR var1=21
0x08070b94  SETVAR var18=21
0x08070b98  CALL 0x084ad42f
0x08070b9d  BRFLAG flag81 sense=0 -> 0x08070bca
0x08070ba5  BRFLAG flag710 sense=1 -> 0x08070bca
0x08070bad  BRFLAG flag187 sense=1 -> 0x08070bca
0x08070bb5  FLAG710=1
0x08070bb9  op 0x0f ...
0x08070bca  CALL 0x084ad469 ... (other dialogue)
```

So FLAG710 is armed **only while Scrub-E is unlearned AND FLAG710==0
AND Trash is not owned (FLAG187==0)** — talk to the SEL=9 NPC and pick
item 3 before picking up the Trash, or the arm is skipped. (If
FLAG187==1 already, the arm branch is skipped — get the arm first, then
the Trash, then the lesson. If the arm was missed, FLAG710 can still be
set only by re-running this branch with FLAG187==0, i.e. after the
Trash is consumed in 3/17 stage 5 — so do it in the right order.)

SEL=10 case `0x08070cd7`: `BRFLAG flag81==0 → 0x08070ce7` (4-item menu)
else `BRFLAG flag679==1 → 0x08070d0d` (5-item menu `[1,2,3,4,48]`,
item 5 = Heyhoo). Item 1 (Hamha) → `0x08070d37` (sets var225=var226=1
after TEXTs and a Yep/No menu `[7,8]` at `0x08070e48`). Item 5
(Heyhoo, flag679 only) → `0x08070ef2`: TEXTs, NATIVE `0x08049649`,
`BR wordvar0>=192 → 0x08070f5c` (variant), then **SETVAR var143=2
`@0x08070f99`, SETVAR var167=3 `@0x08070f9d`**, CALL `0x08071727`.
**var143=2 is required for the stage-4 entry cutscene (§8.4)** and
var167=3 feeds the couple-8 chain — do the Heyhoo pick in 3/2 before
the 3/17 stage-4 re-entry. SEL=12 case `0x08071152` sets var143=1
(first half of the var143 progression).

### 7.4 Trash pickup — FLAG187=1, in 3/2

Subroutine `0x080712f5` (called from the SEL=9 tail `@0x08070c54`
and the SEL=10 item-2 path `@0x0807122d`):

```
0x080712f5  BRFLAG flag187 sense=1 -> 0x08071322
0x080712fd  FLAG187=1
0x08071301  FLAG473=1
0x08071305  CALL 0x084ab6d9
0x0807130a  CALL 0x084b1c43
0x0807130f  TEXT ptr 0x0847a3ee            (Trash obtained)
0x08071322  (already owned) TEXT ptr 0x0847a414
```

So the Trash is obtained in 3/2 (talk to the SEL=9/SEL=10 NPCs; the
exact menu item is the one that CALLs `0x080712f5` — SEL=10 item 2
(Hif-hif) via `0x08071219` → CALL `0x080712f5`, gated on flag187 in
`0x08071221`: `BRFLAG flag187==1 → 0x0807122d` else `FLAG710=0` then
CALL `0x080712f5`). FLAG187=1 is the stage-5 gate (§8.5) and is
CONSUMED there (FLAG187=0).

### 7.5 Live instruction for 3/2 (open pins)

The SEL=9/10/11 NPC tiles are NOT in the 3/2 attr blob (only the
exits SEL=2/3/4 are). The record list `0x080e26ec` has only ent 23
(sel 13, off (20,16); sel 0, off (8,8)) — the lesson NPCs are placed by
script (entity placement CALLs with wordvars 38/39 = coords). **Live:
dump entities on 3/2 entry** (same `dump_412_ents`-style script) and
X-press each NPC, identifying them by menu:

- SEL=9 NPC: menu `[1,2,3,4,10]` (5 items) → item 3 Tack-Q → FLAG710=1
  (verify by RAM read; requires flag81==0, flag710==0, flag187==0).
- SEL=10 NPC: menu `[1,2,3,4]` (or `[1,2,3,4,48]` if flag679) →
  item 1 Hamha → var225=var226=1; item 5 Heyhoo (if offered) →
  var143=2, var167=3; item 2 Hif-hif → Trash (FLAG187=1) via
  `0x080712f5`.
- SEL=11 NPC: menu `[1,2,3,4,10,11,0]` (7 items) → item 6 Scrub-E →
  lesson (requires FLAG710==1). Advance the tail until the text box is
  gone and FLAG81 reads true.

Order matters: **arm FLAG710 (SEL=9 item 3) BEFORE picking up the Trash
(FLAG187=1)**, then the lesson (SEL=11 item 6), then Heyhoo
(var143=2). Save after the lesson (new checkpoint).

## 8. VAR144 chain in 3/17 + award

3/17 entry `0x08080770`: CALL `0x08080a59`, CALL `0x080808a4`,
`BR var144==1 → 0x08080798` (`BRFLAG flag460==1 → loop`, else CALL
`0x08081ed6` — a once-only stage-1 arrival cutscene), `BR var143<2 →
0x080807a5` (main loop — skips the stage-4 branch), `BR var144==3 →
0x08081d10` (stage-4 cutscene, §8.4). Main loop `0x080807a6`: OP41 →
`BR var96==0 → 0x080807d4` (tile SWITCH n=13) else op `0x28` + SWITCH
n=5 → `[loop, 0x08080ac0 (learn), 0x08080a90 (award), 0x0808080f
(exit dispatch, dead §2), loop]`.

3/17 blob `0x0830ce84` (48×48, loaded by op `0x07` `@0x080805f7`):
SEL=2 front row 37 cols 16–31 (`0xf880`); SEL=3 front row 46 cols 0–39
(`0xf8c0`). Handlers SEL=2 → `0x08080b16` and SEL=3 → `0x08080b3c`
are 4-item word menus (NPC talks), NOT exits. The room exit is SEL=1
→ `0x08080bae` → RELOAD 1 (3/1), no menu — its tile/NPC is NOT in the
blob (script-placed NPC; live entity dump needed, §8.6). SEL=4/5 →
4-item menus; SEL=6 → 5-item menu `[1,2,3,4,10]`; SEL=9 → 4-item menu
(var144==5 → alternate at `0x08081534`); SEL=11 → 4-item menu;
SEL=12 → 5-item menu `[1,2,3,4,69]`; SEL=13 → 4-item menu.

### 8.1 Stage 2 — var144 1→2 (sel-7, item 5 Yep-P)

Sel-7 case `0x08080cde` dispatches on the CURRENT var144:

```
BR var144==2 -> 0x08080d30     BR var144==3 -> 0x08080d5a
BR var144==4 -> 0x08080d84     BR var144==5 -> 0x08080dae
else (0, 1, 6): MENU count=5 items=[1, 2, 3, 4, 69]   (69 = Yep-P)
  SWITCH n=5 targets=['0x08080dd8', '0x08080f09', '0x08080f13',
                      '0x08080fdd', '0x08080fe7']
```

At var144==1, item 5 (Yep-P) → `0x08080fe7`:

```
0x08080fe7  op 0x10
0x08080fed  NATIVE 0x08049649            (robot position -> wordVAR0/1)
0x08080ff3  BR wordvar0>=176 -> 0x08081007
0x08080ffd  CALL 0x084b0044               (variant A)
0x08081002  JMP 0x0808100c
0x08081007  CALL 0x0804affd8              (variant B)
0x0808100c  CALL 0x0804ac612
0x08081011  SETVAR var144=2
0x08081015  ... cutscene: TEXT 0x084832f0/15/3f/62/6b, CALL 0x080821f9
```

**The `wordVAR0>=176` branch does NOT gate the advance** — both
branches converge at `0x0808100c` → `SETVAR var144=2`. It only selects
which CALL (variant dialogue) runs first. (This corrects
`funland_static_2026-11-05.md`'s "gated on wordVAR0 ≥ 176".) For the
wordVAR0 identity, see §8.7.

### 8.2 Stage 3 — var144 2→3 (sel-7, item 1 Hamha → Yep/No → Yep)

At var144==2, the sel-7 menu is the same 5-item menu, but item 1
(Hamha) → `0x08080e02`:

```
0x08080e02  CALL 0x084ad5f5; CALL 0x0804ac612; CALL 0x0804b4c29
            TEXT 0x0848364f; TEXT 0x0848369a
0x08080e28  OP45
0x08080e2e  MENU count=2 items=[7, 8]     (Yep-P / No-P)
0x08080e38  SWITCH n=2 targets=['0x08080e42', '0x08080e6b']
  item 1 (Yep) -> 0x08080e42: CALL 0x0804aeb8e; CALL 0x0804ac612
                              SETVAR var144=3 @0x08080e4c
                              TEXT 0x08483732; CALL 0x080821f9; JMP loop
  item 2 (No-P) -> 0x08080e6b: CALL 0x0804aec09; TEXT 0x084836f8
                               JMP 0x08080e28   (re-show Yep/No menu)
```

Note: at var144==2, the menu's item 5 (Yep-P) → `0x080810f0` is a
DIFFERENT path (NATIVE + `>=176` variant → TEXT `0x0848379b`, JMP loop)
that does NOT change var144 — it is the "already done" dialogue. The
2→3 step is item 1, not item 5. (Similarly at var144==3, item 5 →
`0x08081127` is a no-change TEXT `0x084837e4`; at var144==4, item 5 →
`0x08081164` is a no-change TEXT `0x08483a3b` with a SETVAR var96
dance. Do not confuse the per-stage item-5 targets.)

### 8.3 Stage 4 — var144 3→4 (re-entry cutscene, needs var143≥2)

Re-enter 3/17 with var144==3. Entry: `BR var143<2 → loop` (cutscene
SKIPPED if var143<2 — var144 stays 3); if var143≥2, `BR var144==3 →
0x08081d10`:

```
0x08081d10  SETVAR var144=4
0x08081d14  SETWORDVAR var34=48, var35=56, var36=8, var37=56
0x08081d28  SETVAR var225=2
0x08081d2c  SETVAR var226=2
0x08081d30  CALL 0x084acb3c; CALL 0x0804b4b9d; TEXT 0x08483832 ...
            (entity placement + TEXTs 0x0848383d/44/77/8b/9b)
```

var143=2 comes from the 3/2 Heyhoo pick (§7.3, `@0x08070f99`). **Do
the 3/2 Heyhoo step BEFORE the stage-4 re-entry**, or the re-entry does
nothing and var144 stays 3 (harmless — just go do Heyhoo and re-enter
again). How to leave 3/17 for the re-entry: SEL=1 → RELOAD 1 (3/1),
then 3/1 SEL=4 → RELOAD 17 (3/17) — see §8.6. (The var15 holder can
also force the re-entry: leave to the world map, hold VAR15=17,
re-enter. The in-Fun-Land round trip via 3/1 is shorter.)

### 8.4 Stage 5 — var144 4→5 (sel-8, item 5 Chukchuk; Trash REQUIRED)

Sel-8 case `0x080811ad` (the Robot/Chukchuk NPC):

```
BR var144==5 -> 0x080811e5      (alternate menu, already at stage 5)
else: MENU count=6 items=[1, 2, 3, 4, 28, 0]    (28 = Chukchuk)
  SWITCH n=6 targets=['0x08081213', '0x08080bf3', '0x080812f5',
                      '0x08081376', '0x080813c4', '0x08080c39']
  item 5 (Chukchuk) -> 0x080813c4:
    0x080813c4  BRFLAG flag187 sense=0 -> 0x08081499
    0x080813cc  SETVAR var144=5
    0x080813d0  FLAG187=0                       (Trash consumed)
    0x080813d4  SETWORDVAR var34=128, var35=128, var36=88, var37=128
    0x080813e8  SETVAR var225=2
    0x080813ec  SETVAR var226=2
    0x080813f0  CALL 0x084acb3c; CALL 0x0804b1b7c; TEXT 0x0846c788 ...
    0x08081499  (flag187==0) CALL 0x0804af41a; CALL 0x0804b4567;
                TEXT 0x08483a67   (refusal — no advance)
```

**Gate: FLAG187==1 (Trash owned).** `BRFLAG sense=0` branches when the
flag is CLEAR, so the refusal at `0x08081499` is the clear case and the
fall-through (flag SET) is the success path. This is the opposite of
`funland_static_2026-11-05.md` §1.1 ("only if FLAG187 is clear") —
that reading is inverted and is corrected here. The robot takes the
Trash (FLAG187=0) as part of the exchange. Current FLAG187=false, so
**stage 5 is blocked until the Trash is picked up in 3/2 (§7.4).**

Skip observation (static only, unverified live): the sel-8 item-5
setter has NO var144 precondition other than the var144==5 alternate
menu — statically it could fire at var144==1 and jump straight to 5.
Do NOT rely on this live: stages 2–4 move the robot NPC (entity
placement + wordVAR0 position checks), and skipping them may strand the
NPC or break the award cutscene. Do the chain in order.

### 8.5 Award — var144==5, sel-10 item 6 (Scrub-E)

Sel-10 case `0x080815f3`: MENU count=6 items `[1,2,3,4,10,11]`
(Hamha, Hif-hif, Tack-Q, Digdig, Lookie, Scrub-E), SWITCH n=6 →
`[0x08081621, 0x0808164c, 0x08081669, 0x080816d1, 0x080816fc,
0x08081780]`. Item 6 (Scrub-E) → `0x08081780`:

```
0x08081780  BR var144==6 -> 0x080817a8     (already-advanced fast path)
0x0808178a  op 0x26; op 0x26; OP05
0x08081797  BRFLAG flag712 sense=0 -> 0x08081796   (spin until set)
0x0808179f  BRFLAG flag713 sense=0 -> 0x08081796
0x080817a7  op 0x3d
0x080817a8  CALL 0x0804aed7f                 (lesson routine — Scrub-E)
0x080817ad  CALL 0x0804ac7a6
...
0x080817cf  BR var144==5 -> 0x080817f3
0x080817d9  CALL 0x08081f7d; TEXT 0x08483ba6  (refusal, var144!=5)
0x080817f3  SETVAR var144=6
0x080817f7  SETVAR var147=3
0x080817fb  SETVAR var149=2
0x080817ff  SETVAR var154=3
0x08081803  SETVAR var167=4
0x08081807  SETVAR var169=2
0x0808180b  FLAG388=1
0x0808180f  ... cutscene (entity placement, wordvars 38/39 = coords)
            NATIVE 0x0804bfb9; CALL 0x084aabe4 (award prelude)
            FLAG234=1; FLAG258=1
0x08081a57  CALL (Tiptop lesson, inside the award path)
0x08081a96  VAR79=11
            CALL 0x080d0fb0 (award routine)
```

FLAG388 (byte `0x030021A0`, mask `0x10`) is the couple-7 resolution
flag (sole writer `@0x0808180b`; `couple_flags_census_2026-11-08.md` —
this supersedes `funland_static_2026-11-05.md`'s "Boo area flag"
reading, which confused FLAG388 with the area-flag promotion ladder).
The AP client already watches FLAG388 (resolution_flags=[388] for AP 7,
commit `49dc2fd5`); on the award the client should report the couple-7
check. Post-award, var144=6 (sel-7 menu then takes the var144==6
fall-through; the stage-4 entry cutscene will not re-fire).

**Chukchuk/Hamteam warning:** entering 3/17 sets var144=6 at the
award, and the Love Shot chain (Chukchuk in 3/1, Hamteam in 3/12) needs
VAR209==1 + the Clubhouse Boss sequence — both blocked in this lineage
(VAR209=0 + Boss dialogue soft-lock, settled 2026-11-09). There is no
additional cost to doing couple 7 now on that account, but note the
ordering constraint for any future lineage: do NOT enter 3/17 before
Chukchuk (3/17 sets var144=6 with the award).

### 8.6 Leaving / re-entering 3/17

- Exit to 3/1: SEL=1 → `0x08080bae` → RELOAD 1 (no menu, no gate
  except an `op 0x0b` skipped at var144==0 or ≥6). Tile/NPC unpinned
  (not in blob `0x0830ce84`): live entity dump in 3/17; the exit is the
  NPC/tile whose handler is `0x08080bae` (no menu opens — straight
  transition with CALL `0x0804aba08`).
- 3/1 → 3/17: 3/1 tile SWITCH n=9: SEL=2 → RELOAD 2 (3/2,
  `@0x0806f7a8`), SEL=3 → RELOAD 16 (3/16, `@0x0806f7b7`), **SEL=4 →
  RELOAD 17 (3/17, `@0x0806f7c6`)**. The 3/1 SEL=4 tile is unpinned
  (3/1 blob candidates `0x082d0d84` / `0x082d2c20` carry only SEL=2 front
  tiles, row 37 / row 2 respectively — the SEL=3/4 exits are
  NPC-front selectors): live entity dump in 3/1.
- Alternative re-entry: 3/2 SEL=1 → LOAD 10 (world map; tile unpinned)
  → cursor 3 + A → hold VAR15=17 → 3/17 direct. Longer; use only if
  the 3/1 round trip fails.

### 8.7 wordVAR0 identity (correction)

NATIVE `0x08049649` (Thumb, `0x08049648`–`0x0804966a`), literal pools
resolved (`0x0300117c`, `0x0201d0b0`, `0x03002d88`):

```
ldr r2, [pc, #0x20]      ; r2 = 0x0300117c (a "busy" cell, set to 1)
movs r1, #1 ; str r1, [r2]
ldrb r2, [r0]             ; entity index from the caller's r0
ldr r3, [pc, #0x1c]      ; r3 = 0x0201d0b0 (word-var array base)
ldr r0, [pc, #0x20]      ; r0 = 0x03002d88 (sprite array pointer)
ldr r1, [r0]              ; entity array base
movs r0, #0x68 ; muls r0, r2, r0 ; adds r0, r0, r1   ; entity = base + idx*0x68
ldrsh r1, [r0, #0x1a] ; strh r1, [r3]       ; wordVAR0 = entity.x (s16, +0x1a)
ldrsh r0, [r0, #0x22] ; strh r0, [r3, #2]   ; wordVAR1 = entity.y (s16, +0x22)
```

So **wordVAR0 = the selected NPC entity's pixel X** (struct +0x1a is
the high half of the 16.16 fixed-point X at +0x18) and wordVAR1 = pixel
Y. The `>=176` / `>=192` comparisons in 3/17 and 3/2 are therefore
position checks on the NPC being talked to (pixel X ≥ 176 ⇔ tile col
≥ 22; ≥ 192 ⇔ col ≥ 24) — NOT a learned-words score. The pre-flight
note's "wordvar0_u16=513 (≥176 … IF 0x02003990 is wordVAR0)" reads the
byte-var base (`0x02003990`), which is a different array (byte VAR0 =
0x02003990, VAR1 = 0x02003991, …); 513 there is VAR0 | VAR1<<8 and says
nothing about this gate. Live: read wordVAR0 at `0x0201d0b0` (u16) if
the gate ever needs checking — but since the `>=176` branch only
selects a cutscene variant (§8.1), it should never block progress.

## 9. Concrete live instruction sequence (4/12 → couple-7 award)

Preconditions (verify by one-shot RAM read before starting): FLAG312=1,
var52=6, var144=0, FLAG187=false, FLAG81 (Scrub-E) false, VAR15 read
(`0x0200399f`) — expect 0; if nonzero, clear it with a one-shot or use
the holder deliberately. Save a fresh checkpoint in 4/12 first
(`sandy-412-couple5` is the recovery checkpoint — do not overwrite it;
use a new named backup after each milestone below).

1. **4/12 → 4/9.** Pin `(13,24)` + X-press 2 s (SEL=2 → RELOAD 9).
   Expect 4/9 arrival at tile (11,19); var429 reads 4 (derived at
   var52==6 — normal, §3.1).
2. **4/9 → 4/8.** Pin `(13,30)` + X-press 2 s (SEL=3 → RELOAD 8).
3. **4/8 → 4/1.** Entity dump in 4/8; find the NPC with menu
   `[1,2,3,4,48]`; item 5 Heyhoo (Down ×4, 2 s X-hold) → boat cutscene
   → RELOAD 4 → 4/1. Save checkpoint in 4/1.
4. **4/1 → world map.** Entity dump in 4/1; find the SEL=1 NPC (menu
   `[1,2,3,4]`); item 4 Digdig (Down ×3, 2 s X-hold) → LOAD 10.
   Fallback: A-press on a non-SEL tile → generic menu → item 4 Digdig
   → hole routine `0x084ae8c1` (report its TEXT if it does not load
   the map). Do NOT use the 9-item exit menu (§2 — dead).
5. **World map → Fun Land 3/2.** Cursor to 3 (VAR108 read; from Sandy
   cursor 4, one Up press), A-press 2 s → LOAD 3 → 3/0 router with
   VAR15=0, FLAG2=0 → RELOAD 2 → 3/2. (Shortcut, NOT recommended first:
   hold VAR15=17 through the A-press → 3/17 direct — skips the
   Scrub-E/Trash prerequisites; only useful after §9 steps 6–8 are
   done and a return to 3/17 is needed.)
6. **3/2 — arm, lesson, Trash, Heyhoo (in this order).** Entity dump;
   identify NPCs by menu:
   a. SEL=9 NPC (`[1,2,3,4,10]`): item 3 Tack-Q → FLAG710=1 (verify;
      requires flag187==0 — do this BEFORE the Trash pickup).
   b. SEL=10 NPC (`[1,2,3,4]` or `[1,2,3,4,48]`): item 1 Hamha →
      var225=var226=1; item 2 Hif-hif → Trash (FLAG187=1, FLAG473=1);
      item 5 Heyhoo (if offered) → var143=2, var167=3.
   c. SEL=11 NPC (`[1,2,3,4,10,11,0]`): item 6 Scrub-E (Down ×5, 2 s
      X-hold) → lesson; advance the tail until the text box is gone
      and FLAG81 reads true. Save checkpoint (Scrub-E learned).
   d. Verify: FLAG710==0 again after the lesson (consumed),
      FLAG187==1 (Trash held), var143==2, var144 still 0.
7. **3/2 → stage-1 room.** Either walk (3/2 SEL=4 → 3/1, then
   3/1 SEL=4 → 3/17 is NOT stage 1 — instead use the holder) or use
   the VAR15 holder: leave to the world map (3/2 SEL=1 → LOAD 10,
   tile unpinned — entity dump) or walk 3/2 → 3/1 → 3/2 … simplest
   reliable path: world map with VAR15=14 held → 3/14 direct → entry
   cutscene sets var144=1 (verify var147==2, var169==1). Stop the
   holder once subscene 14 is observed. Save checkpoint (var144=1).
8. **3/14 → 3/17 (first entry, var144==1).** Walk out via the 3/14
   exits (blob §6.3; SEL=1 col 2 / SEL=2 col 36 — destinations not
   decoded, live SEL dump) to 3/1 or the world map, then VAR15=17
   holder → 3/17. (Alternative: 3/14 → … → 3/1 → SEL=4 → 3/17; use
   whichever leg the live SEL dump supports.)
9. **3/17 — stage 2.** Sel-7 NPC (menu `[1,2,3,4,69]`): item 5 Yep-P
   (Down ×4, 2 s X-hold) → cutscene → **var144=2** (verify; the
   wordVAR0≥176 variant does not matter).
10. **3/17 — stage 3.** Sel-7 NPC again: item 1 Hamha → TEXTs → Yep/No
    menu `[7,8]` → item 1 Yep → **var144=3** (verify). (Item 2 No-P
    just re-shows the menu. Do NOT pick item 5 here — it is the
    no-change dialogue at var144==2.)
11. **3/17 — stage 4 (re-entry).** Leave via SEL=1 → RELOAD 1 (3/1);
    return via 3/1 SEL=4 → RELOAD 17. On re-entry with var143==2 the
    cutscene fires → **var144=4** (verify; var225=var226=2). If var144
    stays 3, var143<2 — go back to 3/2 and do the Heyhoo pick (§7.3),
    then re-enter again.
12. **3/17 — stage 5.** Sel-8 NPC (Robot; menu `[1,2,3,4,28,0]`):
    item 5 Chukchuk (Down ×4, 2 s X-hold) → requires FLAG187==1 →
    **var144=5**, FLAG187=0 (Trash consumed), var225=var226=2
    (verify). If the refusal TEXT (`0x08483a67`) plays instead, the
    Trash was not held — return to 3/2 §7.4.
13. **3/17 — award.** Sel-10 NPC (menu `[1,2,3,4,10,11]`): item 6
    Scrub-E (Down ×5, 2 s X-hold) → flag712/713 wait → **FLAG388=1,
    VAR79=11** (verify; the AP client should report the couple-7
    check). Advance the tail (Tiptop lesson is inside the award path)
    until free roam. **Save checkpoint immediately**
    (e.g. `funland-317-couple7-2026-11-10.State`, QS4, md5-verify) and
    update `current_state.txt`.
14. **After the award:** var144=6, var147=3, var149=2, var154=3,
    var167=4, var169=2. Couple 7 is done; the remaining Fun Land work
    is couple 8 (Sandy/Maxwell, 3/12 entry award at var167==5 — var167
    is now 4, one step away via 3/9 `@0x08078214`) and the
    Chukchuk/Hamteam lessons (blocked in this lineage, §8.5).

## 10. Open items / live-verification list

- [ ] 4/12 SEL=2 pin: confirm pin `(13,24)`+X fires (vs `(13,23)`+X)
  — front-vs-feet disambiguation for `0xf880` tiles.
- [ ] 4/8 SEL=6 NPC position (menu `[1,2,3,4,48]`) — entity dump.
- [ ] 4/1 SEL=1 NPC position (menu `[1,2,3,4]`, item 4 → LOAD 10) —
  entity dump; confirm the Digdig item-4 route loads the world map.
- [ ] 3/2 SEL=9/10/11 NPC positions (menus `[1,2,3,4,10]`,
  `[1,2,3,4(,48)]`, `[1,2,3,4,10,11,0]`) — entity dump.
- [ ] 3/2 SEL=1 (→ LOAD 10) tile — not in the entry blob; check the
  post-lesson blob `0x082db2a0` row-37 hypothesis live.
- [ ] 3/17 SEL=1 exit (→ 3/1) NPC/tile — entity dump.
- [ ] 3/1 SEL=4 tile (→ 3/17) — entity dump (blob candidates
  `0x082d0d84`/`0x082d2c20` carry only SEL=2).
- [ ] Fun Land walking graph 3/3, 3/7, 3/16 edges (destinations of
  3/10 SEL=1/2 Down-exits, 3/12/3/14 exits) — live SEL dump or a
  follow-up static pass, only needed if the VAR15-holder shortcut is
  not used.
- [ ] VAR15 live value on world-map entry (expect 0; §5.2).
- [ ] Confirm the stage-5 skip (sel-8 item 5 at var144<5) is NOT used
  (static possibility only — do the chain in order).
- [ ] The exact SEL-from-position sampling anchor (PLAYERLOOP →
  `0x0800631c` / OP41 `0x08003978`) is still only partially decoded —
  the live recipes above rest on the proven pin+X pattern from Sandy,
  not on a complete sampler model.

## 11. Corrections to prior documents (recorded here so they are not re-inherited)

1. `funland_static_2026-11-05.md` §1.1: "stage 5, only if FLAG187
   (Trash) is clear" is INVERTED. The gate is FLAG187==1 (owned); the
   success path consumes it (FLAG187=0). Evidence: `BRFLAG flag187
   sense=0 → 0x08081499` (refusal) at `0x080813c4`; fall-through sets
   var144=5 and clears the flag.
2. `funland_static_2026-11-05.md` §1.1: "gated on wordVAR0 ≥ 176" for
   stage 2 is wrong as a gate. The branch selects a cutscene variant;
   both branches converge to `SETVAR var144=2 @0x08081011`.
3. `funland_static_2026-11-05.md` §1.1: "FLAG388 … is the pending Boo
   Manor area flag … not couple-specific" is superseded by
   `couple_flags_census_2026-11-08.md`: FLAG388 is couple 7's
   resolution flag (sole writer `@0x0808180b`, in the award path).
4. 2026-11-10 pre-flight note: "wordvar0_u16=513 (≥176 … IF
   `0x02003990` is wordVAR0)" — `0x02003990` is the byte-var base, not
   wordVAR0 (`0x0201d0b0`); the value 513 is VAR0|VAR1<<8 and is
   meaningless for this gate. Also "FLAG187-clear is satisfied" inherits
   correction 1 — with FLAG187=false, stage 5 is BLOCKED, not
   satisfied.
5. The task brief's "4/1 world-map exit: verify the (2,35) sel-4 tile
   hypothesis" — verified and REFUTED as a world-map exit (§4.1). The
   (2,35) tile is the 4/1→4/2 / 4/1→4/7 exit.
6. The task brief's "4/12 direct LOAD 10 / LOAD 4 triggers, if they
   exist" — they exist in script (exit-menu dispatch) but are
   unreachable in vanilla (§2). The settled 2026-11-07 proof stands.

## 12. Probe inventory

- `c7t_a.py` — 4/12 main loop, SWITCH n=5/n=6, SEL=2 handler, both
  4/12 blobs. `c7t_b.py` — 4/1 main loop, exit handler `0x080845e0`,
  exit-menu routine, VAR96 writers. `c7t_c.py` — OP41 handler, input
  handler, 4/1 blob (2,35)=`0x0404`, LOAD-10 branch, 4/1 SEL=4 case.
  `c7t_d.py` — 4/1 tile SWITCH n=13 all targets, LOAD-10 context,
  entry CALLs. `c7t_e.py` — SEL=4 Down/Left targets (RELOAD 2/7),
  LOAD-10 block commands. `c7t_f.py` — literal pools, sampler prologue,
  4/1 blob histogram, exit-menu targets, 4/8 main loop, 4/0 hub.
  `c7t_g.py` — sampler pools, NATIVE `0x080498f4`, 4/8 RELOAD-4 context,
  4/0 hub menu/router, 4/9 SEL=3 + blob. `c7t_h.py` — 4/9 SEL=3 handler
  + SWITCH n=9, 3/17 + 3/1 main loops. `c7t_i.py` — world-map dispatch,
  10/3 entry, 10/0 router, 3/0 router, VAR15 sites, 4/9 var429 derive.
  `c7t_j.py` — 4/9 var429 derive, divert DFS, SEL=1 menu items, 3/0
  SWITCH n=22. `c7t_k.py` — world-map dispatch 7 targets, 10/3 CALLs,
  VAR108 writers. `c7t_l.py` — VAR144 stage-1 writers + contexts +
  record lists. `c7t_m.py` — stage-1 entry chains + callers + reclists.
  `c7t_n.py` — stage-1 sub bodies, 3/17 stage-2/3/5 contexts, wordVAR0
  census. `c7t_o.py` — VAR154/VAR147 censuses, stage-1 sub bodies,
  3/17 region commands. `c7t_p.py` — stage-2/3 referrers, sel-7 case,
  stage-5 region, Scrub-E site, VAR225/226 writers, FLAG710 + FLAG81
  censuses. `c7t_q.py` — var144 branches, 3/2 SWITCH n=13 + SEL=9/10/11
  cases, CALL `0x080d004c`/`0x080cbf80`, 4/8 RELOAD-4 region, 3/2
  RELOAD/LOAD sites. `c7t_r.py` — 3/2 sel-11 case, SETVAR var144
  census, FLAG710=1 contexts, NATIVE `0x08049649` (failed at the end:
  `rom` name error after the census — the census itself completed).
  `c7t_s.py` — 3/17 sel-12/13 cases, var144=4 site, NATIVE
  `0x08049649` disassembly. `c7t_t.py` — referrers of var144=4/6
  sites, 3/2 blob sites + RELOAD/LOAD sites. `c7t_u.py` — 3/2 blob
  operands, 4/8 main loop, 4/8 blob (mislabeled: `0x08339f90` is the
  4/9 blob, not 4/8's). `c7t_v.py` — 3/2 blob candidates, 4/8
  `0x08090a22` block. `c7t_w.py` — 4/8 menu targets, 3/2 reclist
  pointer. `c7t_x.py` — 3/2 reclist `0x080e26ec` decode. `c7t_y.py` —
  4/9 exit dispatch, 4/1 var96==2/3 targets, Digdig stub, LOAD-10
  callers, var429 derive at var52==6, 3/17 stage-2 chain, NATIVE
  `0x08049649` pools, 4/8 SEL handlers, 3/2 SEL=1..5 handlers.
  `c7t_z.py` — 4/8 SEL=1 Up-target + RELOAD-4 block, 3/17 entry
  branches, Digdig stub SWITCH, var144==2/3/4 item-5 targets,
  var144=3 Yep/No context. `c7t_z2.py`–`c7t_z7.py` — micro-probes:
  2→3 menu path, sel-10 award path, 3/2 SEL=9/12 cases, 4/8 blob
  `0x08336e5c`, 3/17 blob `0x0830ce84`, 3/10/3/12/3/14 blobs, 3/17
  SEL=1..6/9/11 handlers, 3/1 exits, low-bit blob scan, 3/1 blob
  candidates. (Probe outputs: `/tmp/c7t_out/c7t_*.txt` — ephemeral.)
- Adopted prior work (not re-derived): `exit_menu_trigger_2026-11-07.md`
  (VAR96==4 dead — §2), `couple_flags_census_2026-11-08.md` (FLAG388),
  `word_lesson_audit_2026-11-08.md` (learn flag = word_id + 70; FLAG81
  = Scrub-E), `s49sel4_retrace_2026-11-10.md` + `var52_quest_trace_2026-11-10.md`
  (4/9 entry/var429), `funland_static_2026-11-05.md` (award-path
  skeleton — with corrections §11).
