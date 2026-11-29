# Sunny Peak destination map screen — static trace (2026-11-07)

Static, read-only trace of the Sunny Peak destination map screen and the
2/1 SEL=2 exit arm. Probes `destmap_a.py` … `destmap_l.py` in
`~/workspace/hamtaro/`, using `g11_lib.py` (hamtools walker) + capstone on
the base ROM. **No emulator, no BizHawk, no savestate, no ROM write.**

Context: the walking route 2/1→2/11 is BLOCKED (SEL=2 fires, var96=88
cutscene, then the game lands on the title screen, reproduced 3×). The
alternative route to the Sesam-E lesson in 2/7 is the world-map destination
menu: world map cursor 2 (Sunny Peak) → A → Sunny destination map screen →
select 2/8 → 2/8 SEL-6 → 2/7.

## Verdicts (one line each)

1. **Map screen wait loop:** pc `0x084aa2b0` is `BR var96==0` in a *shared*
   "wait for var96 ≠ 0" loop. The D-pad navigation is **not in script** — it
   lives in the native MENU engine (op `0x24` handler → `0x080084dc`, kind
   dispatch via jump table at `0x08008528`, kind from RAM `0x03001f84`).
   The selection is the SWITCH index at RAM `0x03001fac` (u16, 1-based).
2. **Menus CONFIRMED.** 6-item MENU at `0x080570c7` (items 138–143), item 3 →
   stub `0x0805715a` = **RELOAD 8 (2/8)**. 9-item MENU at `0x08057196`,
   item 3 → var15=8, var96=1. Both confirmed opcode-by-opcode (§2).
3. **Sunflower positions / D-pad sequence: NOT recoverable from script
   alone.** The positions are in the native menu layout code. The route
   report's "Down×2 then A" is an **unconfirmed assumption** and is
   probably wrong (the live screen pans spatially). No D-pad sequence is
   given here; live probing is required (§3).
4. **2/8 selection is UNGATED.** No flag/var/word gate on item 3 in either
   menu. FLAG117=0 (Sesam-E unlearned) and VAR107=1 do not block it. The
   only gates are on the menu *appearing at all*: var15==0 and flag2==1
   (§4).
5. **SEL=2 exit arm: RELOAD 11 is UNCONDITIONAL** (raw bytes `0d 0b` at
   `0x08057a15`; both flag16 branches converge). Neither CALL in the arm
   contains a LOAD/RELOAD. The arm's script **cannot** load scene 10.
   The title screen is scene 10 sub 1 (pc `0x080ced9e`), reached via LOAD
   scene 10 with var15==1 (10/0 router) or LOAD scene 0. The cutscene
   routine `0x084aca30` is a shared movement primitive that **can
   soft-lock** (loops while var221<2; blocked walk ⇒ never returns), which
   matches the stuck pc `0x084aca45`. The exact step from the cutscene to
   the title screen is **not explained by the exit arm's script** and is
   left as an open live question (§5). A confirmed adjacent hazard: if the
   destination menu returns sel=0, the 6-item SWITCH falls through to
   **LOAD scene 0 (title screen)** at `0x080570ed`.

---

## 1. The map screen around pc 0x084aa2b0

### 1.1 The wait loop

```
0x084aa2af: OP05
0x084aa2b0: BR var96==0 -> 0x084aa2af
0x084aa2ba: RET?
```

`0x084aa2b0` is a `BR var96==0` (op `0x30`, var 96, value 0, target
`0x084aa2af`). It loops `OP05` (yield one frame) until byte var 96
(RAM `0x020039F0`) becomes nonzero, then returns. That is all the script
does here: **it waits for var96 ≠ 0**.

### 1.2 This is a shared routine, not Sunny-specific

There are **seven identical** "wait for var96" fragments in the
`0x084aa1xx`–`0x084aa5xx` region, each preceded by a fragment that plays
`NATIVE 0x0801165d` animations and tests flag19, then JMPs to its wait
loop:

| fragment entry | wait loop | BR at |
|---|---|---|
| `0x084aa0a0`-ish | `0x084aa175` | `0x084aa176` |
| `0x084aa1a3`-ish | `0x084aa214` | `0x084aa215` |
| **`0x084aa220`** | **`0x084aa2af`** | **`0x084aa2b0`** |
| `0x084aa2d9`-ish | `0x084aa354` | `0x084aa355` |
| `0x084aa360` | `0x084aa3ef` | `0x084aa3f0` |
| `0x084aa3fb` (var96 dispatch) | `0x084aa486` | `0x084aa487` |
| `0x084aa492` (var96 dispatch) | `0x084aa522` | `0x084aa523` |

The fragment that reaches the live pc is at `0x084aa220` (probe
`destmap_b.py` §2):

```
0x084aa220: op 0x0a
0x084aa224: NATIVE 0x0801165d
0x084aa22a: op 0x00 x3
0x084aa22d: BRFLAG flag19 sense=1 -> 0x084aa25e
0x084aa235: NATIVE 0x0801165d
0x084aa23b: op 0x00 x3
0x084aa23e: BRFLAG flag19 sense=1 -> 0x084aa252
0x084aa246: op 0x13          (raw: 13 00 01 38 16 67 08 0c)
0x084aa24d: JMP 0x084aa2af
0x084aa252: op 0x13          (raw: 13 00 01 c4 16 67 08 0c)
0x084aa259: JMP 0x084aa2af
0x084aa25e: op 0x13          (raw: 13 00 01 50 17 67 08 0c)
0x084aa265: JMP 0x084aa2af
```

A CALL census (probe `destmap_c.py` §3) finds these fragments called from
**~100 sites across scenes 4, 5, 6, 7, 8** — they are shared engine
routines (show a marker/animation, wait for a selection), not Sunny
Peak code. The `0x084aa2b0` pc therefore tells us *that* the game is in a
"wait for a selection" routine, not *which* screen invoked it.

### 1.3 How the D-pad moves the selection — native menu engine, not script

The map screen itself is the **6-item MENU** (see §2). The script that
shows it is the scene-2 entry at `0x08057088` (probe `destmap_h.py` §8):

```
0x08057088: CALL 0x0805717e
0x0805708d: CALL 0x080cbf80
0x08057092: BR var15>=1 -> 0x080570ef      ; destination already chosen -> router
0x0805709c: BRFLAG flag2 sense=0 -> 0x080570ef ; flag2 clear -> router
0x080570a4: CALL 0x084a9f14                  ; map setup (op 0x18/0x06/0x09/0x39/0x2c, SETVAR var12=0)
0x080570a9: op 0x17 x3
0x080570af: op 0x15
0x080570b5: op 0x14
0x080570be: op 0x16
0x080570c0: op 0x3f
0x080570c2: CALL 0x084a9ee0                  ; OP45; RET
0x080570c7: MENU count=6 items=[138..143] pred@0x084aab54
0x080570d1: SWITCH n=6 -> RELOAD stubs
0x080570eb: op 0x17
0x080570ed: LOAD scene 0                     ; <-- fall-through = title screen
```

The MENU op (`0x24`) handler (`0x08002e10`, capstone, probe
`destmap_i.py` §9) reads the 8 operand bytes (count, items pointer, pred
pointer) into a struct, calls the menu display function `0x080084dc`,
and sets a "menu open / script waiting" byte — then **returns**. The
script engine holds the script while the menu is open; when the player
confirms, the menu engine writes the selection into the SWITCH index
(RAM `0x03001fac`, u16, 1-based) and the script resumes at the SWITCH.

The display function `0x080084dc` (probe `destmap_j.py` §10) reads a
menu *kind* u16 from RAM `0x03001f84` and dispatches via a jump table at
`0x08008528`:

| kind | layout fn |
|---|---|
| 0 | `0x08008544` |
| 1 | `0x0800881c` |
| 2 | `0x08008870` |
| 3 | `0x08008aec` |
| 4 | `0x08008b70` |
| 5 | `0x08008b10` |
| 6 | `0x08008b1c` |

The kind-0 function (`0x08008544`) and kind-1 function (`0x0800881c`)
were disassembled far enough to confirm they are display/layout code
(they call `0x08008e5c`, `0x0800ae4c`, `0x0800b018` to draw items), but
the per-frame D-pad input handler that moves the cursor between item
positions was **not** traced — it is a separate native function and is
outside what the script walker can reach.

**Therefore, statically:** the D-pad moves a cursor in the native menu
engine; the cursor position / selection lives in the SWITCH index
(`0x03001fac`); var96 (`0x020039F0`) is the confirmation/result signal
the shared wait loop watches. The D-pad is **not** a linear list cursor
in script — there is no script code that increments/decrements an index
on Up/Down for this screen.

**INFERENCE (labelled):** the parent's live observation (D-pad pans the
view spatially; A/B did nothing while the view was panned to the map's
right edge, mostly black) is consistent with the menu engine moving a
2D cursor between sunflower positions on a map: A confirms only when
the cursor is on a sunflower, and panning away from all sunflowers
leaves A/B with nothing to select. The wait loop's var96 is set by the
menu engine on confirm (the map screen does not run OP41, so the B
button's INPUT CELL cannot feed var96 here — this also explains why B
did nothing on the map screen). This inference is **not** proven by a
single opcode; it is the only reading consistent with (a) the MENU
handler returning immediately, (b) the script pc sitting in the shared
wait loop, and (c) the live A/B behaviour.

### 1.4 The menu predicate at 0x084aab54

The MENU pred pointer (`0x084aab54`) is **data, not code** (the walker
has no command there). First 128 bytes (probe `destmap_h.py` §8):

```
00 1a 00 1a 00 1a 00 1a 00 1a 00 1a 00 1a 00 1a 00 00
00 5e 00 3e 10 5e 10 3e 60 74 01 be 60 74 07 be 60 74 03 be
64 74 01 be 64 74 07 be 64 74 03 be ea 0e 18 19 96 1f 80 20 ...
```

It is shared by the 6-item menu, the 9-item menu, and the 2/11 4-item
menu (all use `pred@0x084aab54`). The leading `00 1a` ×9 (nine entries)
followed by position-like byte groups is consistent with a per-item
definition table (availability marker + coordinates), but its exact
record layout was **not** decoded — the MENU handler passes the pointer
to the native display function, and the record format lives in native
code. Do not use these bytes as (x,y) coordinates without a native
decode.

---

## 2. The two destination menus — CONFIRMED

### 2.1 Items table

`0x08057078`: `[138, 139, 140, 141, 142, 143, 95, 96, 103]` (9 bytes).
The first six are the Sunny destinations; the last three are the
9-item menu's extra entries (95 = award/return, 96 = learn/return,
103 = world map). Confirmed by byte search and by both MENU decodes
(probe `destmap_a.py` §1, `destmap_g.py` §7).

### 2.2 6-item MENU at 0x080570c7 (world-map entry menu)

```
0x080570c7: MENU count=6 items=[138,139,140,141,142,143] items@0x08057078 pred@0x084aab54
0x080570d1: SWITCH n=6 targets=[0x0805714c, 0x08057152, 0x0805715a, 0x0805715e, 0x08057162, 0x08057166]
```

| item | value | target | result |
|---|---|---|---|
| 1 | 138 | `0x0805714c` | **RELOAD 1** (2/1) |
| 2 | 139 | `0x08057152` | **RELOAD 4** (2/4) |
| **3** | **140** | **`0x0805715a`** | **RELOAD 8 (2/8)** |
| 4 | 141 | `0x0805715e` | **RELOAD 10** (2/10) |
| 5 | 142 | `0x08057162` | **RELOAD 12** (2/12) |
| 6 | 143 | `0x08057166` | **RELOAD 14** (2/14) |

Item 3 → 2/8 is **confirmed** (stub `0x0805715a` = RELOAD 8; raw bytes
at the stub are a 2-byte RELOAD). This menu is shown when entering
Sunny from the world map (var15==0, flag2==1); picking an item RELOADs
directly to that subscene.

### 2.3 9-item MENU at 0x08057196 (in-room destination menu)

```
0x08057196: MENU count=9 items=[138,139,140,141,142,143,95,96,103] items@0x08057078 pred@0x084aab54
0x080571a0: SWITCH n=9 targets=[0x080571cb, 0x080571d4, 0x080571dd, 0x080571e6, 0x080571ef, 0x080571f8, 0x08057201, 0x08057206, 0x0805720b]
```

| item | target | result |
|---|---|---|
| 1 | `0x080571cb` | SETVAR var15=1, SETVAR var96=1 |
| 2 | `0x080571d4` | SETVAR var15=4, SETVAR var96=1 |
| **3** | **`0x080571dd`** | **SETVAR var15=8, SETVAR var96=1** |
| 4 | `0x080571e6` | SETVAR var15=10, SETVAR var96=1 |
| 5 | `0x080571ef` | SETVAR var15=12, SETVAR var96=1 |
| 6 | `0x080571f8` | SETVAR var15=14, SETVAR var96=1 |
| 7 | `0x08057201` | SETVAR var96=2 |
| 8 | `0x08057206` | SETVAR var96=3 |
| 9 | `0x0805720b` | SETVAR var96=4 |

Routine at `0x08057191`, called from 21 places (one per Sunny room, via
`BR var96==4`). Item 3 sets **var15=8** (the 2/8 destination) and
var96=1; the caller then LOADs scene 2 and the router
(`0x080570ef`: `SEL=VAR15; SETVAR var15=0; SWITCH n=21` → RELOAD stubs,
stub k at `0x0805714c`+2k = RELOAD k+1) sends the player to 2/8.

### 2.4 How the map-screen selection feeds the menus

- On the map screen, the player picks a sunflower in the **6-item**
  menu. The menu engine writes the 1-based item number into the SWITCH
  index (`0x03001fac`). **Index 3 selects 2/8** (RELOAD 8). No var96
  value is involved in the 6-item menu's dispatch — it is a direct
  SWITCH on the item number.
- The **9-item** menu is a different, in-room menu (opened from a room
  when var96==4). Its item 3 writes var15=8 + var96=1, and the calling
  room's code LOADs scene 2 → router → 2/8. It is not the map screen.
- The scene-2 entry gates the map screen (see §1.3): if var15≥1 (a
  destination was already chosen, e.g. by the 9-item menu) the game goes
  straight to the router and **never shows the map screen**; if flag2==0
  it also skips the menu and goes to the router.

### 2.5 SWITCH fall-through hazard (confirmed, capstone)

The SWITCH handler (op `0x1d`, `0x080029fc`, probe `destmap_j.py` §10)
reads the sel u16 from `0x03001fac`. **If sel == 0**, it does not
dispatch: it advances the script pc past the SWITCH's target table and
falls through to the next command, leaving sel at 0. Concretely, for the
6-item menu:

```
sel == 0  ->  fall through past the SWITCH table to 0x080570eb (op 0x17)
             -> 0x080570ed: LOAD scene 0   (title screen)
```

So **if the destination menu is cancelled or returns no selection
(sel=0), the game LOADs scene 0 — the title screen.** This is a
confirmed static hazard of the map screen itself, and it is the most
likely explanation for any "map screen → title screen" transition. (It
does *not* explain the SEL=2 exit reset — see §5 — because the SEL=2
exit never opens this menu.)

---

## 3. Sunflower positions and the D-pad sequence to 2/8

**Not determinable from the script alone.** The sunflower (x,y)
positions are computed by the native menu layout code (`0x080084dc`
kind dispatch, §1.3), not by any script table the walker can read. The
pred table at `0x084aab54` (§1.4) is the only candidate position source
in ROM, and its record layout was not decoded.

What is known:
- The cursor starts at **item 1 (2/1)**, the bottom / palm-tree
  sunflower (parent's live observation).
- Item 3 is 2/8. The menu engine moves a 2D cursor between the six
  sunflower positions; the D-pad pans the view as the cursor moves
  (parent's live observation: Down "scrolled the map view", Right
  panned to the map's right edge, mostly black).
- The route report's **"Down×2 from item 1, then A" is an unconfirmed
  assumption** (it assumes a linear list cursor). The spatial-pan
  observation contradicts a pure linear list, so that sequence should
  **not** be relied on.

**Recommendation (live):** from the map screen, move the D-pad one
step at a time and watch the diag `sel` value (the SWITCH index at
`0x03001fac`) and var96. The sunflower that sets sel=3 is 2/8. Try
each D-pad direction from the item-1 start and note which one first
changes sel; the 2/8 sunflower's direction is the one that lands
sel=3. Do **not** press B on this screen (sel=0 → LOAD scene 0, §2.5),
and do not hold a direction long enough to pan past the sunflowers to
the map's black edge.

---

## 4. Gates on selecting 2/8

**There is no gate on item 3 (2/8) in either menu.**

- The 6-item MENU has no BRFLAG/BR before or inside its SWITCH that
  tests any flag or var for item 3. Picking item 3 goes straight to
  RELOAD 8.
- The 9-item MENU's item 3 likewise goes straight to `SETVAR var15=8,
  SETVAR var96=1` with no gate.
- **FLAG117 (Sesam-E learned, byte `0x0300217E` mask `0x20`) is not
  read anywhere in the destination-menu code.** It is only read by the
  2/7 lesson fragment (`0x0805e741`: SETVAR var118=47 → FLAG117=1).
  FLAG117=0 does **not** block selecting 2/8.
- **VAR107 (RAM `0x020039FB`) is not read by the destination-menu
  code.** VAR107=1 does not block selecting 2/8. (var107 is the 2/7
  entry chain counter, used by the lesson fragments, not by the map.)
- The only gates are on the menu **appearing at all** (scene-2 entry,
  §1.3): var15 must be 0 and flag2 must be 1. flag2 is the "Sunny Peak
  available" flag set during normal play; it is expected to be 1 in
  this save (it gates the menu, and the parent has already entered
  Sunny Peak and seen the map screen). **Verify flag2 live** — if it
  were 0, the game would skip the menu and go to the router with
  var15=0, which falls through to RELOAD 1 (2/1), not to a title
  screen. No flag/var in the current save state is known to block 2/8.

**Answer to the specific question:** selecting 2/8 is **not** gated by
FLAG117=0 or VAR107=1. The route is open as far as static analysis can
tell; the only remaining risk is the menu's native navigation (§3) and
the sel=0 fall-through hazard (§2.5).

---

## 5. The 2/1 SEL=2 exit arm — why it lands on scene 10

### 5.1 The RELOAD 11 is unconditional

The exit arm (probe `destmap_a.py` §1, `destmap_b.py` §2,
`destmap_f.py` §6), with raw bytes confirming each opcode:

```
0x08057999: NATIVE 0x0804a541
0x0805799e: op 0x10
0x080579a4: SETVAR var96=88
0x080579a8: SETVAR var97=24
0x080579ac: SETVAR var98=152
0x080579b0: SETVAR var99=56
0x080579b4: SETVAR var100=120
0x080579b8: SETVAR var101=0
0x080579bc: NATIVE 0x080152b1
0x080579c2: BRFLAG flag16 sense=0 -> 0x08057a06   ; flag16==0 skips the cutscene
0x080579ca: NATIVE 0x08049649
0x080579d0: op 0x2f
0x080579d8: CALL 0x084aca30                        ; cutscene routine
0x080579dd: op 0x10
0x080579e3: SETVAR var96=88
0x080579e7: SETVAR var97=24
0x080579eb: SETVAR var98=152
0x080579ef: SETVAR var99=56
0x080579f3: SETVAR var100=120
0x080579f7: SETVAR var101=1
0x080579fb: NATIVE 0x080152b1
0x08057a01: JMP 0x08057a09
0x08057a06: op 0x02                                ; flag16==0 path (WAIT)
0x08057a09: CALL 0x084a9fcc
0x08057a0e: op 0x13   (raw: 13 06 01 51 2d 6b 08)
0x08057a15: RELOAD 11   (raw bytes: 0d 0b)          ; <-- unconditional
```

Both flag16 branches converge at `0x08057a09` and fall through to
RELOAD 11. In this save flag16=1, so the flag16==1 path runs (the
cutscene routine is called); the flag16==0 path only selects the
var101 variant and is not a gate (as the SEL=2 debug report already
established).

### 5.2 Neither CALL in the arm can load a scene

- **`CALL 0x084aca30`** (cutscene routine), linear decode (probe
  `destmap_b.py` §2):

  ```
  0x084aca30: SETVAR var221=0
  0x084aca34: BRFLAG flag347 sense=1 -> 0x084aca44
  0x084aca3c: BRFLAG flag16 sense=0 -> 0x084aca5d   ; RET if flag16==0
  0x084aca44: OP05
  0x084aca45: NATIVE 0x0804a24d   (raw: 1c 4d a2 04 08 dd 24 25 01 0d 00 00 01 00 32 00)
  0x084aca53: BR var221<2 -> 0x084aca44
  0x084aca5d: RET?
  ```

  No LOAD/RELOAD. The live pc `0x084aca45` is the NATIVE call inside
  this loop — the game was executing this routine, as expected.
  It is a **shared** movement primitive: a CALL census (probe
  `destmap_k.py` §11) finds it called from **~100 sites across all
  scenes**. The NATIVE `0x0804a24d` (capstone, probe `destmap_k.py`
  §11) reads 11 operand bytes (first byte `0xdd` = 221, the step
  counter var), indexes a per-entity table, and moves an entity toward
  a target in steps, setting a per-step completion flag; the script
  loops until var221 ≥ 2 (two steps done).

- **`CALL 0x084a9fcc`** (probe `destmap_e.py` §5): `op 0x0a; op 0x13;
  op 0x02; NATIVE 0x0804a835; op 0x13; op 0x13; op 0x02; RET`. No
  LOAD/RELOAD. DFS from it reaches 8 addresses and no terminal.

**Conclusion: the exit arm's script cannot LOAD scene 10.** The
RELOAD 11 is the only scene transition in the arm, and it is
unconditional.

### 5.3 Where the title screen actually lives

The stuck pc `0x080ced9e` is the **title screen's input loop** (probe
`destmap_f.py` §6):

```
0x080ced9d: OP05
0x080ced9e: NATIVE 0x08049859          ; input refresh
0x080ceda3: BRFLAG flag9 sense=1 -> 0x080cedf7
0x080cedab: BRFLAG flag6 sense=1 -> 0x080cedf7   ; flag6 = A
0x080cedb3: BR var26>=1 -> 0x080cedc2
0x080cedbd: JMP 0x080ced9d
0x080cedc2: BR var24==2 -> 0x080cede5 (var24=3)
0x080cedcc: BR var24==3 -> 0x080cedee (var24=4)
0x080cedd6: BR var24==4 -> 0x080cedf7
```

(var24 is the title-menu cursor, cycling 2→3→4; var26 is a timer.) So
the game **did** reach the title screen — scene 10, sub 1. The scene
byte "10" is consistent: the title screen is scene 10 sub 1.

How a game reaches scene 10 sub 1:
- **LOAD scene 10** → 10/0 router (`0x080cea78`: `SEL=VAR15; op 0x23;
  SWITCH n=13` → RELOAD 1..13, probe `destmap_j.py` §10 /
  `destmap_k.py` §11). **var15==1 → RELOAD 1 (title screen)**;
  var15==3 → RELOAD 3 (world map); var15==0 → sel==0 fall-through →
  RELOAD 3 (world map, because the fall-through lands at `0x080ceab6`,
  which is the sel-3 target).
- **LOAD scene 0** → title screen directly (this is the 6-item menu's
  fall-through, §2.5).

### 5.4 The 2/11 loop cannot produce the title screen in this save

After RELOAD 11, the 2/11 entry (`0x080625f0`) runs: CALL
`0x08063052`, CALL `0x08063063`, `BRFLAG flag459 sense=0 →
0x080628b1` (first-entry setup), `BR var38==1 → 0x0806283c` (one-time
entry cutscene, ends `SETVAR var38=2`), then the main loop (`OP05;
PLAYERLOOP; OP41; BR var96==4/2/3/5; SWITCH n=8`). The only LOAD
scene 10 reachable from the 2/11 loop is via **var96==4 → CALL
`0x08057191` (9-item menu) → var96=4 (item 9) → `LOAD scene 10` at
`0x080626aa`**. That LOAD **does not set var15** (probe `destmap_l.py`
§12: `0x080626aa` is a bare `LOAD scene 10`). In the SEL=2 flow,
var15 is 0 (the Sunny router cleared it on entry, `0x080570f2`:
`SETVAR var15=0`), so a LOAD scene 10 from 2/11 would go to the
**world map (RELOAD 3)**, not the title screen. The 2/11 entry gates
(flag459, var38) are cutscene/setup gates, not scene-10 gates — the
earlier DFS "LOAD scene 10 in 2/11" hit was this main-loop exit, not an
entry gate (the two DFS addresses were `0x08062699` = LOAD scene 2 and
`0x080626aa` = LOAD scene 10, both in the 9-item-menu result dispatch,
not at `0x08062829`/`0x0806283a` as first misread).

### 5.5 The most likely live failure: the cutscene walk is blocked

The cutscene routine `0x084aca30` loops `NATIVE 0x0804a24d` while
var221 < 2. The native moves an entity in steps and sets a completion
flag per step. **If the movement is blocked, var221 never reaches 2
and the routine never returns** — the script soft-locks with pc stuck
at `0x084aca45`, exactly as observed live. The plausible blocker in
this attempt is the pin holding Hamtaro at (10,28) while the cutscene
tries to walk him (the exit arm's var97–var100 parameters,
24/152/56/120, describe the cutscene's movement), or the walk target
being unreachable from the pinned position. Note the parent reported
pin-off-early also failed identically, so the pin alone is not a
sufficient explanation — the walk may be blocked for a different
reason (e.g. the target tile is impassable in the current 2/1 state,
or the cutscene's entity is not Hamtaro).

**What is NOT explained:** a soft-lock in the cutscene routine does
not by itself LOAD scene 10. The title screen (pc `0x080ced9e`)
requires a LOAD scene 10 with var15==1 or a LOAD scene 0, and neither
is reachable from the exit arm's script or from the 2/11 loop with
var15==0. The step from "stuck at `0x084aca45`" to "title screen" is
therefore **not explained by the traced script**. Candidates, in order
of likelihood (all labelled as inference, none proven statically):
1. **A reset / state load intervened** (manual reset, or a recovery
   that reloaded a state whose entry is the title screen) while the
   cutscene was stuck — the 3× reproduction would then be "cutscene
   stuck, then reset", not "cutscene → title" as a single scripted
   transition.
2. **An untraced failure branch in NATIVE `0x0804a24d`** — only the
   first ~90 instructions were disassembled; a later branch (e.g. on a
   blocked/unreachable walk) could in principle request a scene load.
   No such branch was found in the traced portion.
3. **A stale var15==1** carried into a 2/11 → 9-item-menu → LOAD
   scene 10 path. This requires var96==4 in the 2/11 loop (INPUT CELL
   == 4) *and* var15==1 at that moment; var15==1 is set by the 9-item
   menu item 1 (`0x080571cb`) and by `0x08063d1d` (2/12 code), neither
   of which runs in the SEL=2 flow. Unlikely, but it is the only
   scripted path to the title screen from 2/11.

**Bottom line for the parent:** do not keep re-running the SEL=2 exit
expecting a different result — the arm itself is sound (RELOAD 11 is
unconditional), but the cutscene it calls can soft-lock if its walk is
blocked, and the title screen is a *separate* transition that the arm
cannot produce. The next live step should be to watch **var221**
(RAM `0x02003A6D`) during the cutscene: if it sticks below 2 while pc
stays at `0x084aca45`, the walk is blocked and the routine will never
return; if var221 reaches 2 and the script still ends at the title,
the transition is happening after the RELOAD and needs a fresh diag
(the scene byte alone is unreliable — capture subscene + pc + var15 +
var96 at the moment of the transition).

---

## 6. What this means for the route to 2/7

- **Destination-menu route is viable and ungated** (§4): world map
  cursor 2 → A → map screen → item 3 (2/8) → 2/8 SEL-6 → 2/7. The
  2/8 selection itself is not blocked by anything in the current save.
- **The open problem is navigation, not gating** (§3): the D-pad
  sequence to the 2/8 sunflower is not pinned statically and must be
  found live (one D-pad step at a time, watching sel at `0x03001fac`
  for the value 3).
- **Do not press B / cancel on the map screen**: sel=0 falls through
  the 6-item SWITCH to LOAD scene 0 (title screen) (§2.5). This is the
  same "title screen" symptom as the SEL=2 failure, so the two must
  not be confused.
- **The walking route Leg 1 (2/1 SEL=2 → 2/11) stays blocked**: the
  arm is sound but its cutscene can soft-lock on a blocked walk, and
  the title-screen transition is unexplained by the arm. Do not
  re-attempt it without watching var221 (§5.5).

## 7. Probe index

| probe | what it did |
|---|---|
| `destmap_a.py` | linear decodes: map region, dest menu, 9-item menu, router, SEL=2 exit arm |
| `destmap_b.py` | exit-arm tail, cutscene routine `0x084aca30`, walker census of `0x084aa000`–`0x084ac000`, 6-/9-item SWITCH targets |
| `destmap_c.py` | input-handler region, raw bytes of op `0x2b`/`0x3b`/`0x13`/`0x3f`, CALLers into the map region, menu predicate |
| `destmap_d.py` | capstone: opcode handlers for `0x02, 0x0a, 0x10, 0x13, 0x17, 0x2b, 0x2f, 0x3b, 0x3f` |
| `destmap_e.py` | routine `0x084a9fcc` + DFS, stuck-pc region (first, misaligned) disassembly, NATIVE `0x0804a24d` |
| `destmap_f.py` | 2/11 entry + DFS, script at stuck pc `0x080ced9e`, raw NATIVE/op bytes, raw RELOAD 11 |
| `destmap_g.py` | 2/11 gate region, scene-2 entry, menu predicate, 9-/6-item SWITCH target detail |
| `destmap_h.py` | 2/11 entry from real command starts, walker census `0x08062800`/`0x08057000`, pred-table bytes, CALLers into scene-2 entry |
| `destmap_i.py` | 2/11 main-loop branches, MENU handler (`0x08002e10`) disassembly |
| `destmap_j.py` | SWITCH handler (`0x080029fc`) disassembly, 10/0 router, menu display `0x080084dc` |
| `destmap_k.py` | CALLers of `0x084aca30` (~100), 10/0 router targets, NATIVE `0x0804a24d` full disassembly |
| `destmap_l.py` | 2/11 menu-result targets, SETVAR var15 sites in scene 2, menu-kind jump table at `0x08008528` |

## 8. Key addresses (for the parent's live work)

| symbol | address |
|---|---|
| var96 (byte) | RAM `0x020039F0` |
| var15 (byte) | RAM `0x0200399F` |
| var107 (byte) | RAM `0x020039FB` |
| var221 (byte) | RAM `0x02003A6D` (cutscene step counter — **watch this** in the SEL=2 cutscene) |
| SWITCH index / sel (u16) | RAM `0x03001fac` (1-based; 3 = 2/8 on the map screen) |
| INPUT CELL | RAM `0x03002c40` |
| menu kind (u16) | RAM `0x03001f84` |
| FLAG117 (Sesam-E) | `0x0300217E` mask `0x20` |
| flag2 (menu gate) | flag 2 |
| 6-item MENU | `0x080570c7`; SWITCH `0x080570d1`; item-3 stub `0x0805715a` = RELOAD 8 |
| 9-item MENU | `0x08057196`; SWITCH `0x080571a0`; item-3 `0x080571dd` = var15=8, var96=1 |
| scene-2 entry / map setup | `0x08057088` (menu gates: `BR var15>=1` at `0x08057092`, `BRFLAG flag2` at `0x0805709c`) |
| map-screen wait loop | `0x084aa2af` (OP05) / `0x084aa2b0` (BR var96==0) |
| SEL=2 exit arm | `0x08057999`; RELOAD 11 at `0x08057a15` (raw `0d 0b`) |
| cutscene routine | `0x084aca30`; NATIVE `0x0804a24d` |
| title screen input loop | `0x080ced9d`–`0x080cedbd` (pc `0x080ced9e`) |
| 10/0 router | `0x080cea78`; SWITCH n=13 at `0x080cea80` (var15==1 → RELOAD 1 title; var15==3 → RELOAD 3 world map) |
| 2/11 LOAD scene 10 | `0x080626aa` (via var96==4 → 9-item menu → var96=4; does not set var15) |
