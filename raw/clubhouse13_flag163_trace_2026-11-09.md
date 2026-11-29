# Clubhouse 1/1 → 1/3 route and SEL-4/SEL-5 flag163 trigger — static trace

Date: 2026-11-09. Base ROM MD5 42cca53c94c0bb8e5146631945bf0cd9.
Task: find the route from Clubhouse 1/1 to Clubhouse 1/3 and pin the SEL-4/SEL-5
tiles for the flag163 setter. Static only — no emulator, ROM, or repo touched.
Probes: `club13_a.py`–`club13_l.py` in `~/workspace/hamtaro/`.

Conventions: file offset = GBA address − 0x08000000. Flag byte =
0x03002170 + (flag>>3), mask = 1<<(flag&7). Byte vars base 0x02003990
(VARn = 0x02003990 + n). Tile coordinates are given as (col, row); the pin
file takes `COL ROW`. "SEL" is the interaction selector at 0x03001fac.

## 0. Headline findings

1. **The only route to 1/3 is direct from 1/1 via the SEL-4 handler → RELOAD 3.**
   There is NO 1/1 → 1/2 → 1/3 route: 1/2 has no exit to 1/3 (§3). The
   Clubhouse is a hub: 1/1 has direct spokes to 1/2, 1/3, 1/4, 1/5, 1/6.
2. **BLOCKER — SEL-4 has no trigger source in 1/1 (high confidence).** The
   SEL-4 handler exists (0x0804f1c1 → RELOAD 3 at 0x0804f2a2) but there is
   no 0x0404 tile in the 1/1 attr map, no SEL-4 record in the 1/1 record
   table, and no RECINSTALL anywhere in the ROM that installs one (§2.3).
   The operator **cannot walk or A-press their way from 1/1 to 1/3**; a
   forced entry is needed (§6.1). This is the live blocker for the whole
   flag163 chain, not the SEL-4/5 interaction itself.
3. **The SEL-4/SEL-5 interaction in 1/3 is fully pinned (high).** Ent 16
   sits at tile (7,10); SEL-4 is the rects south of it (best spot (9,12),
   face north), SEL-5 is the rect north-east of it (best spot (9,9), face
   south). A-press (2 s hold) with the gates met opens the forced 1-item
   Lookie menu (§4).
4. **The flag163 setter path is confirmed end-to-end (high).** SEL-4 →
   0x08053b26, SEL-5 → 0x08053b30, common block → TEXT (3 wait-lines) →
   "You got Lookie!" TEXT → SETFLAG flag163=1 at 0x08053b6b and SETFLAG
   flag332=0 at 0x08053b6f (§5). SEL-6/SEL-7 also have [10] Lookie menus
   but their arms do NOT reach the setter (Seamore hint TEXT instead).

## 1. Clubhouse room map (scene 1)

Scene entries (`events.scene_roots`): 1.0: 0x0804ee48, **1.1: 0x0804ef60**,
1.2: 0x08052900, **1.3: 0x08053520**, 1.4: 0x080541e0, 1.5: 0x08055330,
1.6: 0x08055bfc.

### 1.1 exits (main-loop SWITCH n=15 at 0x0804efbf; 1-based SEL → target)

| SEL | Handler | Destination | Gates / notes |
|-----|---------|-------------|---------------|
| 1 | 0x0804f0d1 | 4-item word menu [1,2,3,4] | use-word menu, no exit |
| 2 | 0x0804f0f8 | **RELOAD 2 → 1/2** (at 0x0804f149) | flag10==1 else flag6 menu / loop |
| 3 | 0x0804f14b | **LOAD 10 (world map)** (at 0x0804f1bf) | flag13==1 else flag6 menu / loop |
| 4 | 0x0804f1c1 | **RELOAD 3 → 1/3** (at 0x0804f2a2) | flag11==1 AND var56==0 AND (flag16==1 OR flag132==0); **trigger missing (§2.3)** |
| 5 | 0x0804f2a4 | **RELOAD 5 → 1/5** (at 0x0804f348) | flag11==1, flag16/flag686 conditions |
| 6 | 0x0804f34a | **RELOAD 6 → 1/6** (at 0x0804f3ac) | flag12==1 |
| 7 | 0x0804f3ae | **RELOAD 4 → 1/4** (at 0x0804f40b) | flag12==1 |
| 8 | 0x0804f40d | menu [1,2,3,4] + 1-item [72] | no exit |
| 9–15 | 0x0804f464… | menus / cutscenes | no RELOAD 3 |

1.1 attr map (blob 0x082461a0, 1776 u16, 37 rows × 48, stride 48, dest
0x0201e2d0): SEL tiles are **0x0402 (SEL 2) at (row 17, col 27)**,
**0x0406 (SEL 6) rows 13, cols 10–12**, **0x0407 (SEL 7) rows 13,
cols 19–21**. There is **no 0x0404 tile** (re-verified by full re-scan of
all 0x04xx values: only 0x0402, 0x0406, 0x0407).

1.1 record table @0x080e21a0 (installed by OP20 at 0x0805105a; 8 records +
ent=255/sel=255 sentinel @0x080e2190):

| # | Record | ent | sel | shape | off | ext | ext2 |
|---|--------|-----|-----|-------|-----|-----|------|
| 0 | 0x080e2110 | 16 | 0 | rect | (10,4) | 32 | 16 |
| 1 | 0x080e2130 | 32 | 0 | rect | (12,4) | 32 | 16 |
| 2 | 0x080e2120 | 19 | 0 | rect | (12,8) | 16 | 16 |
| 3 | 0x080e2140 | 33 | 0 | rect | (6,4) | 34 | 16 |
| 4 | 0x080e2150 | 16 | 9 | circle | (16,16) | 40 | 0 |
| 5 | 0x080e2170 | 32 | 13 | circle | (16,16) | 40 | 0 |
| 6 | 0x080e2160 | 19 | 10 | rect | (12,−8) | 28 | 16 |
| 7 | 0x080e2180 | 33 | 12 | circle | (16,16) | 40 | 0 |

(sel=0 / beh=0x2 records are collision-only, not interaction triggers.
Ent 19 sel 10 = Zuzuzu; ent 32 sel 13 = Gofor/Tran-Q/Passchat/Lalalala;
ent 16 sel 9, ent 33 sel 12 are other NPCs. **No SEL-4 record.**)
RECINSTALLs in the 1.1 setup add only: slot 5 ← ent 19 sel 8 (circle,
0x080e21c4), slot 6 ← ent 32 sel 10 (circle, 0x080e21e4), slot 1 ← ent 32
sel 0 (rect beh 2, 0x080e21d4). Still no SEL-4.

### Other subscenes' exits (main loops)

- **1.2** (entry 0x08052900; main-loop SWITCH n=4 at 0x0805293c): SEL 1 →
  0x08052a09 (menu [1,2,3,4]); SEL 2 → 0x08052a30 (**RELOAD 1 → 1/1** at
  0x08052a89, flag10-gated); SEL 3 → 0x08052a8b (Boss chain: var209 /
  flag202 / flag441, Chukchuk menu [1,2,3,4,28,0], Hamteam menu
  [1,2,3,4,28,0,15,0] — no exit); SEL 4 → 0x08052b74 (JMP main loop,
  nothing). **No RELOAD 3. 1/2 cannot reach 1/3.**
- **1.3** (entry 0x08053520; main-loop SWITCH n=8 at 0x08053560): SEL 1 →
  0x0805361c (menu [1,2,3,4]); SEL 2 → 0x08053643 (**RELOAD 1 → 1/1** at
  0x080536a0, flag10-gated); SEL 3 → 0x080536a2 (var40=0 room reset +
  re-run setup); SEL 4 → 0x0805371c (flag163 setter path, §5); SEL 5 →
  0x08053778 (flag163 setter path, §5); SEL 6 → 0x080537d4 ([10] menu →
  Seamore hint, §5.3); SEL 7 → 0x08053838 ([10] menu → Seamore hint,
  §5.3); SEL 8 → 0x080538bb (SETFLAG flag647=1, SETVAR var41=3, re-run
  setup — room reset).
- **1.4 / 1.5 / 1.6**: each main loop contains only **RELOAD 1 → 1/1**
  (1.4 at 0x0805436a; 1.5 at 0x080554ca; 1.6 at 0x08055cd6). No RELOAD 3.
  (Medium-high: walker coverage of these loops; corroborated by the raw
  scan below.)

Raw scan for RELOAD-3 bytes (`0d 03`) across scene-1 code
(0x0804e000–0x08057000) finds only two real RELOAD 3 instructions: the
1.1 SEL-4 arm at **0x0804f2a2** and a native jump-table entry at
0x0804eebe (six consecutive RELOADs 1–6 at 0x0804eeba–0x0804eec4, a
computed-jump table whose selector is not statically identified — not a
script-accessible route; the other `0d 03` hits are bytes inside other
instructions/data). **The 1.1 SEL-4 arm is the sole script-level RELOAD 3
in scene 1.**

## 2. The 1/1 → 1/3 route: SEL-4 arm (0x0804f1c1 → RELOAD 3)

### 2.1 Handler decode (high)

```
0x0804f1c1: NATIVE 0x08049858
0x0804f1c6: BRFLAG flag11 sense=1 -> 0x0804f1dc     ; flag11==1: exit path
0x0804f1ce: BRFLAG flag6  sense=1 -> 0x0804f0aa     ; else flag6==1: 4-item menu
0x0804f1d6: op_05; JMP 0x0804ef8e                     ; else: main loop
0x0804f1dc: op_44; SET-ANIM ent=10 ptr=0x08679a45
0x0804f1ea: BRFLAG flag16 sense=0 -> 0x0804f1f9     ; flag16==0: skip NATIVE
0x0804f1f2: NATIVE 0x0804ab64
0x0804f1f9: BR var56==0 -> 0x0804f235                ; var56==0: exit
0x0804f203: CALL 0x084b1c16; TEXT 0x0846df92; TEXTWIN ; var56!=0: "The door's locked."
0x0804f211: SET-ANIM ent=10; BRFLAG flag16...; op_05; BR-anim loop; JMP main loop
0x0804f235: BRFLAG flag16 sense=0 -> 0x0804f250     ; flag16==1: exit
0x0804f23d: op_44; SET-ANIM ent=13; JMP 0x0804f285
0x0804f250: BRFLAG flag132 sense=0 -> 0x0804f285    ; flag132==0: exit
0x0804f258: op_0a; SETVAR var18=10; CALL 0x084b1bf8  ; flag16==0 AND flag132==1:
0x0804f265: TEXT 0x0846da4d; TEXTWIN; op_11; op_05; BR-anim loop; JMP main loop
0x0804f285: op_02; SETWORDVAR var42=16; SET-ANIM ent=10 ptr=0x0867a251
0x0804f293: SETWORDVAR var34=0
0x0804f298: SETWORDVAR var35=216
0x0804f29d: CALL 0x084aa220
0x0804f2a2: RELOAD subscene 3                        ; -> 1/3
```

Exit-path gates (all must hold): **flag11==1 AND var56==0 AND
(flag16==1 OR flag132==0)**.

Blocked TEXTs (for live diagnosis if the arm fires but does not exit):
- var56!=0 → TEXT 0x0846df92: `The door's locked.` (single line, A to dismiss)
- flag16==0 AND flag132==1 → TEXT 0x0846da4d: `It's locked and won't
  open.[page]It says, "We're not ready / yet. Try back later.♡"[page]That's
  what it says…` (3 pages, A per page)

### 2.2 Live pre-flight for the exit arm

| Check | Address / value | This lineage (2026-11-09) |
|-------|-----------------|---------------------------|
| var56==0 | byte var 56, 0x020039C8 | verify live (scratch var; expected 0) |
| flag16==1 | byte 0x03002180, mask 0x02 | true in this lineage (read live 2026-11-09) |
| flag132 (Offdoff) | byte 0x03002180, mask 0x10 | **true** (Offdoff already learned) → so flag16==1 is required |
| flag11 | byte 0x03002171, mask 0x08 | **live input flag — see §2.4** |
| var133<4 | byte var 133, 0x02003A15 | 0 in this lineage (needed for the 1/3 SEL-4/5 gates, §5) |
| flag332==1 | byte 0x03002199, mask 0x10 | **true** (verified live 2026-11-09) |
| flag399==1 | byte 0x030021A1, mask 0x80 | **true** (injected 2026-11-09) |

### 2.3 The missing trigger (high confidence — the blocker)

SEL is recomputed every frame by TileToSelector (attr map) +
InteractionScan (NPC records). In 1/1 there is no source that can make
SEL=4:

- **No tile:** 1.1 attr map 0x04xx values are only 0x0402, 0x0406, 0x0407
  (§1). No 0x0404.
- **No record:** 1.1 record table (§1) has SELs 0, 0, 0, 0, 9, 13, 10, 12.
  No SEL-4.
- **No installer:** ROM-wide raw scan for RECINSTALL (op 0x4d) finds only
  10 in the whole ROM. The four in scene 1 install ent 19 sel 8, ent 32
  sel 10, ent 32 sel 0 (1.1 setup) and ent 19 sel 6 (1.3 setup
  0x08054058). None installs a SEL-4 record. (The other six are in scene 7
  / Spat Tower: ent 19 sel 9, ent 37 sel 11.)
- **No runtime attr patch:** the four OP35s in the 1.1 setup
  (src 0x08246028/0x08246060/0x08246098/0x0824611c → dst
  0x020123a2/0x020123ae/0x02012522/0x02012590) decompress to 50-byte blobs
  of 0xe0xx/0xd0xx tile indices — no 0x0404 attr values, and their
  destinations are not the attr map (0x0201e2d0).

**Consequence:** the 1.1 SEL-4 → RELOAD 3 handler is dead code as far as
normal navigation is concerned. The operator cannot reach 1/3 by walking
or A-pressing in 1/1. Do not spend live time hunting for a SEL-4 tile or
NPC in 1/1 — none exists.

### 2.4 flag11 is a live input flag, not a story flag (high)

Raw scan for `SETFLAG flag11=1` bytes (`46 0b 00 01`) finds **zero** hits
in the ROM (only a `SETFLAG flag11=0` at 0x082a8215, in data). Like
flag10/flag12/flag13, flag11 is a live direction-button flag, not a
persistent gate. So the SEL-4 arm's flag11 gate means "hold the
corresponding direction/button while triggering SEL-4" — the same
step-on + hold-direction pattern as the Sandy exits. **Which direction
flag11 is, is not decoded here (open question)**; the forced-entry
attempt (§6.1) should try each direction while SEL=4 is frozen.

## 3. Why 1/2 does not lead to 1/3 (high)

1.2 main-loop SWITCH n=4 at 0x0805293c → [0x08052a09, 0x08052a30,
0x08052a8b, 0x08052b74]:

- SEL 1 → menu [1,2,3,4].
- SEL 2 → 0x08052a30: BRFLAG flag10 → 0x08052a4b; CALLs; **RELOAD 1 →
  1/1** (0x08052a89). The only exit, and it goes back to 1/1.
- SEL 3 → 0x08052a8b: Boss chain (BR var209==1 → flag202/flag441 checks;
  6-item menu [1,2,3,4,28,0] for Chukchuk, 8-item menu
  [1,2,3,4,28,0,15,0] for Hamteam). No RELOAD.
- SEL 4 → 0x08052b74: JMP main loop. Nothing.

1.2 attr map (blob 0x08246768, 1152 u16, 24 rows × 48): SEL tiles are
0x0402 (SEL 2) rows 19–22, cols 33–35 — the exit back to 1/1. No 0x0403
tile is an exit to 1/3. **Do not route 1/1 → 1/2 → 1/3; 1/2 is a dead
end for reaching 1/3.** (1/2 is still the Boss room for the
Chukchuk/Hamteam Love Shot chain — separate todo item.)

## 4. SEL-4 / SEL-5 in 1/3 (the flag163 trigger)

### 4.1 Room geometry (high)

1.3 attr map: blob 0x08248ddc (OP07 @0x08053eaf, dest 0x0201e2d0),
**1008 u16 = 21 rows × 48 cols, stride 48**. SEL tiles: **0x0402
(SEL 2) rows 14–18, cols 28–30** — the exit back to 1/1 (RELOAD 1,
flag10-gated, §1). **No 0x0404 / 0x0405 tiles** — SEL-4/SEL-5 are
NPC-record triggers, not tiles.

1.3 record table @0x080e2290 (installed by OP20 at 0x08053ebf; 8 records +
ent=255/sel=255 sentinel @0x080e2280):

| # | Record | ent | sel | shape | off | ext | ext2 |
|---|--------|-----|-----|-------|-----|-----|------|
| 0 | 0x080e2200 | 16 | 0 | rect | (12,4) | 32 | 16 |
| 1 | 0x080e2210 | 19 | 0 | rect | (6,4) | 34 | 16 |
| 2 | 0x080e2220 | 16 | **4** | rect | (12,8) | 24 | 32 |
| 3 | 0x080e2230 | 16 | **4** | rect | (0,8) | 44 | 16 |
| 4 | 0x080e2240 | 16 | **5** | rect | (12,−16) | 24 | 16 |
| 5 | 0x080e2250 | 19 | **6** | rect | (12,8) | 32 | 32 |
| 6 | 0x080e2260 | 19 | **6** | rect | (0,8) | 44 | 16 |
| 7 | 0x080e2270 | 19 | **7** | rect | (12,−16) | 32 | 16 |

(sel=0 / beh=0x2 records are collision-only.) The RECINSTALL at
0x08054058 (slot 6 ← ent 19 sel 6, rect off=(0,8) ext=40, 0x080e22b4)
fires only on the flag132==0 path, which does not apply here
(flag132==1).

### 4.2 NPC positions in 1/3 (high)

Setup sub 0x0805400e (called unconditionally from the 1.3 setup) places,
on the **flag132==1** path (this lineage — Offdoff learned):

- **ent 16 → tile (7,10), px (56,80)** — both the var133<4 branch
  (0x0805406d) and the var133≥4 branch (0x080540b1) place it here. Ent 16
  is the SEL-4/SEL-5 NPC. (On the flag132==0 path ent 16 is NOT placed
  at all — instead ent 19 goes to (18,6) and the slot-6 record is
  replaced. Not our lineage.)
- ent 19 → tile (12,10), px (96,80) — the SEL-6/SEL-7 NPC.
- ent 25 → (2,10); ent 24 → (17,2).
- ent 17 hidden (PLACE (0,0), b3=0xb0) iff flag332==1 AND flag399==1
  (0x08054089/0x08054091) — a setup-time indicator that both flags are
  set; ent 22 hidden instead on the var133≥4 branch.
- Hamtaro (ent 10) and ent 13: placed at (18,5)/(18,4) by 0x0805400e if
  var41==0, then **re-placed by the 0x08053f07 var40==1 branch at
  (30,14)** (see §4.4).

### 4.3 The SEL-4 / SEL-5 rects and the exact stand spots (high for the rects, medium for the anchor convention)

RectTest: Hamtaro's position must lie inside
[npc_px + off, npc_px + off + (ext, ext2)] (pixel rect). Ent 16 is at
px (56,80). Spots are chosen interior to the rects so the feet-vs-centre
anchor convention does not matter.

**SEL-4 — stand SOUTH of ent 16, face north (toward it).** Two records:

| Record | Rect (px) | Tile range | Best spots (col,row) |
|--------|-----------|------------|----------------------|
| A @0x080e2220 off=(12,8) ext=24 ext2=32 | x [68,92], y [88,120] | x 8.5–11.5, y 11–15 | (9,13), (10,14) |
| B @0x080e2230 off=(0,8) ext=44 ext2=16 | x [56,100], y [88,104] | x 7–12.5, y 11–13 | (7,11), (8,11), (9,11) |

**Recommended SEL-4 spot: (9,12)** — feet px (76,100), inside BOTH
rects (A: x 76∈[68,92], y 100∈[88,120]; B: x 76∈[56,100], y
100∈[88,104]). Pin file: `9 12`. Face north (pin default faces up).
Alternative: (8,11) (in B only).

**SEL-5 — stand NORTH-EAST of ent 16, face south (toward it).** One
record:

| Record | Rect (px) | Tile range | Best spots (col,row) |
|--------|-----------|------------|----------------------|
| @0x080e2240 off=(12,−16) ext=24 ext2=16 | x [68,92], y [64,80] | x 8.5–11.5, y 8–10 | **(9,9)**, (10,9), (9,8) |

**Recommended SEL-5 spot: (9,9)** — feet px (76,76), interior to the
rect. Pin file: `9 9`. Face south (turn with Down/K after pinning; the
pin script faces up by default). Note (9,10) is OUTSIDE (y 84 > 80) —
use rows 8–9 only.

Interaction type: **A-press** (2 s hold, as established for the 2/7,
2/11 and 2/18 NPC menus). All live NPC-menu precedents used a 2 s A
hold; no menu has ever opened from merely standing in a rect without
one. If the menu opens on step-on instead, the 2 s hold will pick the
single Lookie item anyway — safe either way for the 1-item menu, but
**verify the menu is the 1-item [10] menu before selecting** (see §6.3):
if the gates fail, the 4-item decoy opens instead and a blind pick risks
the decoy item-1 soft-lock seen in 2/18.

### 4.4 Hamtaro's entry position in 1/3 (high) and the SEL-2 caution

On entry from 1/1, var40=1 (set by the 1.1 setup) and var41=0 (set by the
1.3 entry sub 0x08053e07). In the 1.3 setup, 0x08053f07 runs before var40
is set to 3, so the **var40==1 branch (0x08053fb0) fires: PLACE ent 10
(Hamtaro) at tile (30,14), px (240,112)**, and ent 13 at (30,14) too
(if flag16), SETWORDVAR var34=200, var35=112, CALL 0x08054158. (The
var40==0 branch would place Hamtaro at (18,5); var41≥1 places nothing —
Hamtaro stays where a cutscene put him.)

**Caution: tile (30,14) is inside the SEL-2 block (rows 14–18,
cols 28–30).** Hamtaro spawns standing on the exit-back-to-1/1 tile.
The SEL-2 handler (0x08053643) needs flag10==1 to RELOAD 1; flag10 is a
live direction-button flag, so with no direction held on entry nothing
should fire — but **do not hold a direction button while standing on
(30,14) on entry**. Step west off the block (to col ≤ 27) before
navigating, and read SEL (0x03001fac) after entry: if SEL reads 2, move
off before pressing anything.

## 5. The flag163 setter path (confirmed, high)

### 5.1 SEL-4 handler (0x0805371c) and SEL-5 handler (0x08053778)

Identical gates; only the setter-arm address differs.

```
SEL-4 (0x0805371c):
  0x0805371c: BR var133>=4      -> 0x080537ad   ; var133>=4: skip to 4-item menu
  0x08053726: BRFLAG flag332 sense=0 -> 0x08053751 ; flag332==0: skip
  0x0805372e: BRFLAG flag399 sense=0 -> 0x08053751 ; flag399==0: skip
  0x08053736: OP45
  0x0805373c: MENU count=1 items=[10] items@0x0805415e pred@0x08054160
  0x08053746: SWITCH n=1 targets=['0x08053b26']      ; -> setter arm
  0x0805374c: JMP 0x0805352f (main loop)
  0x08053751: OP45                                    ; skip path
  0x08053757: MENU count=4 items=[1,2,3,4] items@0x084aab26 pred@0x084aab54
  0x08053761: SWITCH n=4 -> [0x08053932, 0x08053a11, 0x08053a64, 0x08053ada]
  0x08053773: JMP 0x0805352f

SEL-5 (0x08053778): same gates; MENU [10] at 0x08053798;
  SWITCH n=1 -> 0x08053b30. Skip path: var133>=4 -> 0x080537ad (own 4-item
  menu at 0x080537b3, SWITCH n=4 -> [0x08053985, 0x08053a2b, 0x08053a98,
  0x0805391e]); flag332/flag399 skip -> 0x08053751 (SEL-4's skip menu).
```

Gates for the Lookie menu: **var133<4 AND flag332==1 AND flag399==1**.
All three are met in this lineage (var133=0, flag332=true, flag399=true).

Lookie menu details: item table @0x0805415e = `[10, 0, 0, 26]` (first byte
10 = Lookie, word 10, a starter). Pred @0x08054160 =
`001a001a001a001a001a000000000000` (5× u16 0x1a00, then zeros; cf. the
standard 4-item pred @0x084aab54 = 8× `001a`). Forced 1-item menu.

### 5.2 Setter arms and forward path (high)

```
SEL-4 arm 0x08053b26: CALL 0x084aecd0 ; JMP 0x08053b35
SEL-5 arm 0x08053b30: CALL 0x084aed0a ; JMP 0x08053b35
Common block from 0x08053b35:
  0x08053b35: CALL 0x084ac58d
  0x08053b3a: CALL 0x084b3a3b
  0x08053b3f: TEXT slot=0 ptr=0x08470572 ::
      "Eh? This [f6 09]?[wait-line]Gyaa ha! You're gonna / wear it,
      [insert-e7]?[wait-line]In that case, / it's all yours![wait-line]
      Put it on, and you'll / surely get a laugh![end]"
  0x08053b45: TEXTWIN
  0x08053b48: op_3b 3b1100
  0x08053b4b: CALL 0x084ab50f
  0x08053b50: SETVAR var9=9
  0x08053b54: SETVAR var18=10
  0x08053b58: CALL 0x084b1c07
  0x08053b5d: TEXT slot=0 ptr=0x0846c644 :: "You got / [v2][f6 ff]![end]"
      (the "You got Lookie!" award text; [v2] = word name)
  0x08053b63: TEXTWIN
  0x08053b66: CALL 0x084ab52c
  0x08053b6b: SETFLAG flag163=1        ; <-- the setter
  0x08053b6f: SETFLAG flag332=0        ; <-- consumed
  0x08053b73: SET-ANIM ent=16 ptr=0x0868f0fc
  0x08053b79: SET-ANIM ent=19 ptr=0x08690012
  0x08053b7f: JMP 0x0805352f (main loop)
```

Expected pcs (live): menu pick → 0x08053b26 (SEL-4) or 0x08053b30
(SEL-5) → 0x08053b35 → 0x08053b3f (TEXT 1, 3 wait-lines — A-press per
line) → 0x08053b5d (TEXT 2, "You got Lookie!", A to dismiss) →
0x08053b6b (flag163=1) → 0x08053b6f (flag332=0) → 0x08053b7f → main loop
0x0805352f. The TEXTs are ordinary dialogue waits, not soft-locks: if the
pc sits at 0x08053b3f/0x08053b5d with mode 2, press A (plain X; the 2/18
decoy TEXT needed a 2 s hold — try a 2 s hold if a short tap does
nothing). No invisible-menu hazard here beyond the usual: the 1-item menu
is the same invisible-menu family as 2/7/2/11 (cursor sprite off-screen
is possible), so use the real cursor at 0x030007a1/0x030007a0 and the
2 s A hold to select.

### 5.3 SEL-6 / SEL-7 also have [10] menus — they do NOT set flag163 (high)

SEL-6 handler (0x080537d4) and SEL-7 handler (0x08053838) each open a
1-item [10] menu (at 0x080537fc / 0x08053858, same items/pred) but their
SWITCH n=1 targets are 0x08053d97 / 0x08053da1, which run CALLs then TEXT
0x08470779 ("What? You're searching / for a [f6 09]? / Seamore has
it.[wait-line]See…on his head…[wait-line]He's so silly! Ha ha ha!") and
JMP the main loop. **No SETFLAG flag163 anywhere on those paths.** Only
SEL-4 and SEL-5 reach the setter. Do not use ent 19 (12,10) for flag163.

## 6. Live verification sequence

### 6.1 Step 0 — the entry problem (BLOCKED naturally)

The operator is in Clubhouse 1/1 (Hamtaro (20,35), pc 0x0804f784).
There is no live-navigable route to 1/3 (§2.3). **Do not** hunt for a
SEL-4 tile/NPC in 1/1, do not go 1/1 → 1/2 hoping for a 1/3 exit, and
do not re-trace the SEL-4 handler — it is fully decoded and its trigger
simply does not exist in 1/1.

Candidate forced entries (NOT statically verified — for the live operator
/ parent agent to evaluate; listed in order of least invasive):

1. **Freeze SEL=4 in 1/1.** One-shot Lua: write SEL=4 to 0x03001fac
   AND set mode byte bit 2 (u8[0x03000785] |= 0x04) so TileToSelector /
   InteractionScan does not overwrite SEL (the bit-2 skip was found by
   the sel10 dispatch trace). The main loop should then dispatch the
   SEL-4 handler (0x0804f1c1) → gates → RELOAD 3. While frozen, hold a
   direction to satisfy the flag11 gate (§2.4) — try each direction if the
   first does not take the exit path. Unregister the freezer as soon as
   the scene changes (a holder that outlives the transition is the
   known 7/2 stranding hazard). Caveat: the force_sel10 analogue
   (SEL=10 + mode bit 1) did NOT dispatch in 2/18 — but that attempt did
   not set mode bit 2, which is the actual skip bit.
2. **Jump the script pc to the RELOAD.** One-shot Lua: set the script pc
   (0x03002c50) to 0x0804f2a2 (RELOAD subscene 3) while in 1/1, having
   first set var42=16, var34=0, var35=216 to match the exit arm's
   setup. The 1/3 setup places Hamtaro explicitly at (30,14) via the
   var40==1 branch, so the var34/var35 values are likely not load-bearing
   for the spawn. Higher risk (pc surgery); use only if (1) fails.
3. **Set the subscene before LOAD 1.** From the world map, set the
   subscene byte (0x03001f58) to 3 before the Clubhouse LOAD — the scene-1
   entry may honour it. Unverified; the 1.1 entry dispatch (op_29 +
   SWITCH n=4, var96 branches) does not obviously read the subscene byte.

Whichever method is used, verify on arrival: pc in the 1.3 range
(0x08053520–0x08054160), subscene byte (0x03001f58) == 3, Hamtaro at
(30,14), ent 16 at (7,10), ent 17 hidden (flag332+flag399 set).

### 6.2 Step 1 — pre-flight in 1/1 (before attempting entry)

Read live (one-shot): var133 (0x02003A15) < 4; flag332 (byte 0x03002199
mask 0x10) == 1; flag399 (byte 0x030021A1 mask 0x80) == 1; flag132 (byte
0x03002180 mask 0x10) == 1 (expected true — Offdoff learned); flag16
(byte 0x03002180 mask 0x02) == 1; var56 (0x020039C8) == 0. All are
already met in this lineage except var56/flag16, which need a live
re-read. Save a checkpoint in 1/1 before the entry attempt.

### 6.3 Step 2 — the SEL-4/SEL-5 interaction in 1/3

1. On arrival at (30,14), read SEL (0x03001fac) and position. Step west
   off the SEL-2 block (to col ≤ 27) without holding a direction on
   (30,14) itself (§4.4).
2. Walk/pin to **(9,12)** for SEL-4 (pin file `9 12`, facing north) or
   **(9,9)** for SEL-5 (pin file `9 9`, then face south with Down/K).
   Prefer SEL-4/(9,12) — it lies in both SEL-4 rects.
3. Verify the emulator is running (scene_sub.txt mtime advancing) and
   the pin is off before pressing A.
4. **2 s A hold** (plain X, 2 s). Read the menu from RAM before
   selecting: mode u16 at 0x03001f84 should be 2, item table at
   0x030007b0 should read `[10, ...]` (single item 10). If it reads
   `[1,2,3,4]` instead, the gates failed — STOP, do not select; re-check
   var133/flag332/flag399 live.
5. With the 1-item [10] menu confirmed, select with a **2 s A hold**
   (the router-entered invisible menus need the long hold; short taps
   are not sampled). Real cursor is (row,col) at 0x030007a1/0x030007a0.
6. TEXT 1 (0x08053b3f, 3 wait-lines): A-press per line (2 s hold if a
   short tap does nothing). TEXT 2 (0x08053b5d, "You got Lookie!"): A to
   dismiss.
7. Verify: **flag163 == 1** (byte 0x03002183, mask 0x04) and **flag332 ==
   0** (byte 0x03002199, mask 0x10 clear — consumed). Read both from a
   fresh one-shot (do not trust a stale script read).
8. Save checkpoint `clubhouse-13-flag163-done-2026-11-09.State`,
   md5-verify, and update `current_state.txt`.

### 6.4 What success unlocks

flag163=1 is the Sesam-E step-2 gate: with it set, the 2/18 SEL-10 /
SEL-3 Yep path (var107=3) becomes the next step — though note the SEL-10
step-on, SEL-3 route and force_sel10 fallback are all separately BLOCKED
live in 2/18 (see sesame_step2_trace / sel10_dispatch_trace); flag163
alone does not unblock them.

## 7. Confidence table

| Claim | Confidence | Basis |
|---|---|---|
| Only route to 1/3 is 1/1 SEL-4 → RELOAD 3 | High | Full main-loop decodes of 1.1–1.6; raw RELOAD-3 scan |
| No 1/1 → 1/2 → 1/3 route | High | 1.2 SWITCH n=4 fully decoded; no RELOAD 3 |
| SEL-4 has no trigger in 1/1 | High | Attr re-scan, record table, ROM-wide RECINSTALL scan, OP35 blob contents |
| 1.1 SEL-4 arm gates + exit sequence | High | Direct decode 0x0804f1c1–0x0804f2a2; blocked TEXTs read |
| flag11 is a live input flag | High | Zero SETFLAG flag11=1 sites in ROM; flag10–13 family |
| Which direction flag11 is | Low / open | Not decoded; live trial needed |
| Ent 16 at (7,10) in 1/3 (flag132==1) | High | Setup sub 0x0805400e, both var133 branches |
| SEL-4 spots (9,12)/(8,11); SEL-5 spot (9,9) | High for rects, medium for anchor | Rect records decoded; feet-vs-centre anchor unconfirmed, mitigated by interior spots |
| Hamtaro enters 1/3 at (30,14) | High | 0x08053f07 var40==1 branch; var40=1 from 1/1, var41=0 at entry |
| (30,14) is on the SEL-2 block; bounce risk | Medium | Tile confirmed; flag10 gate semantics by analogy with Sandy exits |
| Lookie menu [10] @0x0805415e, pred @0x08054160 | High | Raw bytes read |
| Setter path + TEXTs + pcs | High | Direct decode 0x08053b26/0x08053b30 → 0x08053b7f; TEXTs read |
| SEL-6/SEL-7 [10] arms do not set flag163 | High | Arms decoded to the Seamore TEXT; no SETFLAG on the path |
| Forced-entry candidates (§6.1) | Low / untested | Proposed from the dispatch mechanics, not verified live |

## 8. Do not redo

- Re-tracing the flag163 setter, the flag332 trigger, or the flag399
  setter (covered by sesame_step2_trace_2026-11-09.md and
  flag332_trigger_trace_2026-11-09.md).
- Hunting for a SEL-4 tile or NPC in 1/1 (none exists — §2.3).
- Routing through 1/2 to reach 1/3 (dead — §3).
- Using ent 19 / SEL-6 / SEL-7 in 1/3 for flag163 (Seamore hint only —
  §5.3).
- Re-tracing the SEL-10 → Yep path statically (fully decoded; the open
  question is the live dispatch discrepancy in 2/18).

## Appendix — probes and key addresses

Probes: `club13_a.py` (1.1/1.2/1.3 entries, SWITCHes, attr blobs),
`club13_b.py` (1.1/1.2/1.3 attr + PLACE + 1.1 SEL-4 arm gates),
`club13_c.py` (same, with LZ77 file-offset fix), `club13_d.py`
(1.2/1.3 attr maps, 1.1 SEL-4 arm), `club13_e.py` (RECINSTALL/OP34 scan,
record scan, 1.2 arms, 1.1 SEL-3/5/6/7 arms), `club13_f.py` (exact
RECINSTALL records, raw RECINSTALL scan, 1.3 SEL-1/2/3 handlers, setter
forward path + TEXTs, 1.3 PLACE lists), `club13_g.py` (record-pointer
table search, 1.1-A re-scan, 1.1 entry/setup, 1.3 setup), `club13_h.py`
(master record-table pointers, 1.1-A re-scan, 1.1 entry + 0x0804f0aa menu
+ setup, 1.3 setup), `club13_i.py` (true record tables 0x080e21a0 /
0x080e2290, 1.1 SEL-4 arm, 0x08053f07 branches, 1.1 setup sub 0x080510e9,
1.3 sub 0x0805410f), `club13_j.py` (ROM-wide RECINSTALL scan, 1.1 OP35
blobs, blocked TEXTs, 1.4/1.5/1.6 loops, 0x0805400e branches, 0x08054158),
`club13_k.py` (Lookie item table + pred, 1.3 SEL-4/SEL-5 handlers,
SEL-6/SEL-7 arms, SEL-8 handler), `club13_l.py` (RELOAD table block
0x0804eeba, routine 0x0804eec6, var96==4 path, entry SWITCH target).

Key addresses: 1.1 entry 0x0804ef60; 1.1 main SWITCH 0x0804efbf; 1.1 SEL-4
arm 0x0804f1c1; RELOAD 3 at 0x0804f2a2; 1.2 entry 0x08052900; 1.2 main
SWITCH 0x0805293c; 1.3 entry 0x08053520; 1.3 main SWITCH 0x08053560; 1.3
SEL-4 handler 0x0805371c; 1.3 SEL-5 handler 0x08053778; Lookie MENU
0x0805373c / 0x08053798; item table 0x0805415e; pred 0x08054160; setter
arms 0x08053b26 / 0x08053b30; SETFLAG flag163=1 at 0x08053b6b; SETFLAG
flag332=0 at 0x08053b6f; 1.3 record table 0x080e2290; 1.1 record table
0x080e21a0; 1.3 setup 0x08053e0c; 0x08053f07 branches; 0x0805400e PLACE
sub; 1.3 attr blob 0x08248ddc; 1.1 attr blob 0x082461a0.

Flag bytes: flag11 0x03002171/0x08; flag16 0x03002180/0x02; flag132
0x03002180/0x10; flag163 0x03002183/0x04; flag332 0x03002199/0x10; flag399
0x030021A1/0x80. Vars: var56 0x020039C8; var133 0x02003A15; var40
0x020039B8; var41 0x020039B9; var42 (word var) SETWORDVAR index 42.
RAM: SEL 0x03001fac; subscene 0x03001f58; script pc 0x03002c50; menu mode
u16 0x03001f84; menu cursor (row,col) 0x030007a1/0x030007a0; item table
0x030007b0; mode byte 0x03000785 (bit 2 = skip TileToSelector /
InteractionScan); attr map base 0x0201e2d0 (stride 48).

---
md5sum of the report body above (excluding this footer line):
`e8fdbb6fbba14f45fb73cca9f19f7cd6` (clubhouse13_flag163_trace_2026-11-09.md, 559 lines)
