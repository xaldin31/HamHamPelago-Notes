# Fun Land (scene 3) — static Ghidra pass, 2026-11-05

Static-only. No emulator, no live game state, nothing written to the repo.
Method: hamtools script walker + selective Ghidra make-func/decompile (never full
auto-analysis). Scripts: `g5_a.py`–`g5_o.py` in `~/workspace/hamtaro/`; outputs
`/tmp/g5{a,b,c,d,f,g,h,i,k,l,m,n,o}.txt`; text dump `/tmp/funland_text/`
(3599 streams). ROM: `HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3).

Conventions used below: scene/subscene written `3/17`; `VARnn` = byte var nn
(`0x02003990 + nn`) unless marked `wordVAR`; `FLAGnn` = script flag nn
(`0x03002170 + (nn>>3)`, bit `nn&7`); op `0x0d` = RELOAD subscene, `0x0e` = LOAD
scene, `0x46` = set flag, `0x1e` = CALL, `0x1d` = SWITCH, `0x24` = MENU,
`0x41` = read tile/NPC selector into VAR96. `VAR79` = award selector
(`0x02003a09`); `VAR118` = pending learned word.

---

## 1. Award triggers

### 1.1 Couple 7 — Robot / Inventor, selector 11, room 3/17

**Trigger: NPC/menu, not an entry cutscene.** The award is reached from the
3/17 main loop through a menu item, gated on the Fun Land story var VAR144.

Full path, room entry → VAR79=11:

```
3/17 entry 0x08080770
  CALL 0x08080a59 → CALL 0x080808a4 → BR byteVAR144==1 → BRFLAG flag460
  PLAYERLOOP 0x080807a6
  OP41 → BR byteVAR96==0 → SWITCH n=13
    sel 10 → 0x080815f3
      CALL 0x084a9eee (word-menu open)
      MENU count=6 items=[1,2,3,4,10,11]   (Hamha,Hif-hif,Tack-Q,Digdig,Lookie,Scrub-E)
      SWITCH n=6 → sel 6 (menu item 6 = Scrub-E, word 11) → 0x08081780
        BR byteVAR144==6 → 0x080817a8 (fast-path skip; see caveat below)
        fall-through: FLAG712/713 wait loop, rejoins at 0x080817a8
        CALL 0x084aed7f → CALL 0x084ac7a6
        BR byteVAR144==5 → 0x080817f3        ← binding gate
        0x080817f3: SETVAR var144=6, var147=3, var149=2, var154=3, var167=4, var169=2
        0x0808180b: FLAG388=1
        cutscene (entity placement; word vars 38/39 = coords)
        NATIVE 0x0804bfb9
        CALL 0x084aabe4 (award prelude)
        FLAG234=1 → FLAG258=1
        0x08081a96: VAR79=11
        CALL 0x080d0fb0 (award routine)
```

**Caveat (BFS-path infeasibility).** The shortest graph path requires
VAR144==6 at `0x08081780` and then VAR144==5 at `0x080817cf`, but no VAR144
writer sits between the two gates (CALLs `0x084aed7f`/`0x084ac7a6` do not write
VAR144 — confirmed by dump). So that exact path is infeasible as a single
runtime path. The binding gate is **VAR144==5** at `0x080817cf`; VAR144==6 is a
fast-path skip for the already-advanced state. Do not encode the
VAR144==6-then-==5 sequence as logic.

**VAR144 stage machine (the 3/17 NPC chain).** Writers (whole-ROM):

| Value | Site | Room / context |
|---|---|---|
| 1 | `0x08079107`, `0x0807bcdf`, `0x0807e173` | 3/10, 3/12, 3/14 |
| 2 | `0x08081011` | 3/17, after CALL `0x084ac612`, gated on wordVAR0 ≥ 176 (a score check) |
| 3 | `0x08080e4c` | 3/17, after MENU [7,8] (Yep-P/No-P) item 1 → CALL `0x084aeb8e`, CALL `0x084ac612` |
| 5 | `0x080813cc` | 3/17, only if FLAG187 (Trash) is clear — BRFLAG flag187 sense=0 → `0x08081499` |
| 6 | `0x080817f3` | 3/17, the award path itself |
| 4 | `0x08081d10` | 3/17, post-award |

So the couple-7 quest is a multi-room NPC chain that advances VAR144 through
3/10 → 3/12 → 3/14 → 3/17, with a score gate (wordVAR0 ≥ 176) for stage 2, a
Yep-P/No-P menu for stage 3, and a Trash-not-owned gate for stage 5. The
Tiptop lesson is CALLed at `0x08081a57`, inside the award path just before
VAR79=11 — the lesson and the award are coupled.

**Resolution flag: NONE.** FLAG388=1 (`0x0808180b`) is single-write in the ROM
and is set in the award path, but it is the pending Boo Manor area flag
(388 → area flag 68 via the promotion ladder at `0x08051a8f`), not
couple-specific — the same situation as FLAG386 (Fun Land pending, set by the
Pashmina award in Sandy 4/12). Treat FLAG388 as the Boo unlock, not as couple
7's resolution flag. FLAG331=1 (`0x08081225`) is single-write but is a
first-talk flag (menu item 1 Hamha in the Chukchuk menu [1,2,3,4,28,0], via
SWITCH sel 8 `0x080811ad`), not the award. FLAG233/234/258 are shared
(150/218/65 writes). **Couple 7 has no clean single-write never-cleared
resolution flag — selector + loves increment only, same as couples 4 and 6.**

### 1.2 Couple 8 — Sandy / Maxwell, selector 8, room 3/12

**Trigger: ENTRY cutscene.** The award fires on room entry, not from a menu.

```
3/12 entry 0x0807b590
  CALL 0x0807b671 → CALL 0x0807b6ba → CALL 0x0807bb36 → CALL 0x0807bc09
  CALL 0x0807bce4 → 0x0807bce4: BR byteVAR167==5 → award
                      else RETURN (0x0807bcee)
  award subroutine 0x0807cadb:
    NATIVE 0x0804bf51
    CALL 0x084aabe4 (award prelude)
    0x0807cae5: VAR79=8
    FLAG258=1
    CALL 0x080d0fb0 (award routine)
    CALL 0x0807b6b6 → … → RETURN 0x0807cb2c
```

The Twirlie lesson is CALLed at `0x0807bd0d`, inside the entry award path —
lesson and award are coupled. Many referrers into the award region (SWITCH
targets at `0x0807b9b3`, `0x0807ba15`, `0x0807ba7b` → `0x0807ca90`/`0x0807c9b6`/
`0x0807c9ca`; many JMPs to `0x0807cab3`/`0x0807caa9`/`0x0807cabd`/`0x0807cac7`/
`0x0807cad1`), but the entry cutscene is the primary trigger.

**VAR167 progression (Sandy/Maxwell quest).** Writers:

| Value | Site | Room / context |
|---|---|---|
| 1 | `0x0807b680` | 3/12 entry, gated on VAR167==0 (init only — does NOT clobber VAR167=5) |
| 2 | `0x0807bcbe` | 3/12 |
| 3 | `0x08070f9d` | 3/2, after SETVAR var143=2 |
| 5 | `0x08078214` | 3/9, after SETVAR var149=7 — **this is the award gate** |
| 6 | `0x0807be4d` | 3/12, post-award |
| 4 | `0x08081803` | 3/17 award path (couple-7 chain sets VAR167=4) |

So the couple-8 quest advances VAR167 through 3/12 → 3/2 → 3/9, and
re-entering 3/12 at VAR167==5 fires the award. VAR168 is the companion quest
var (3/9: 3/5/8 at `0x08078025`/`0x080780fb`/`0x08078184`; 3/12: 1/4/6/7/9/2
at `0x0807c09d`/`0x0807c168`/`0x0807c20e`/`0x0807c34f`/`0x0807c416`/`0x0807ca57`).

**Resolution flag: NONE.** FLAG372=1 (`0x0807bf76`) is single-write but is a
first-talk flag (menu item 1 Hamha at SWITCH sel 9 `0x0807ba34` in 3/12, gated
on VAR167<6, VAR168<9, FLAG372 clear), not the award. The 3/12 award-region
flags (FLAG375 6 writes, FLAG406 only a clear, FLAG694 8, FLAG700 10, FLAG701 7,
FLAG702 8) are all shared. **Couple 8 has no clean single-write never-cleared
resolution flag — selector + loves increment only.**

### 1.3 Non-AP selector awards in scene 3 (for completeness)

Three VAR79 writes in scene 3 are NOT AP couples (not in the client couple
map). They must not be mistaken for AP checks:

- **Selector 10, 3/7** (`0x080764f3`). Award-animation native `0x0804bee9`.
- **Selector 13, 3/11** (`0x0807a3c5`). Entry path (not main loop): FLAG458,
  VAR58 gates (==5, ==4, ==7; VAR58 writers 4@`0x0807a144`, 5@`0x0807a162`,
  7@`0x0807a208`, 6@`0x0807a211`, 1@`0x0807a4ea`, 1@`0x0807b378`), FLAG697=1,
  NATIVE `0x0804abcd`/`0x0804bf1d`, prelude, VAR79=13, FLAG258=1, award,
  FLAG258=0, BRFLAG flag124 (never written by any script — always falls
  through), FLAG233=1, CALL `0x084aadf7`, VAR118=54 (Hardihar lesson). So the
  selector-13 award is coupled to the Hardihar lesson.
- **Selector 9, 3/14** (`0x0807ea7f`) — **new, pass 1 missed it.** Subroutine
  `0x0807ea60` (CALL `0x0807f305`, CALL `0x0807f3b2`, JMP `0x0807dc99`),
  entered by 13 JMP referrers (`0x0807e843`, `0x0807e87a`, `0x0807e88c`,
  `0x0807e896`, `0x0807e8a0`, `0x0807e8c2`, `0x0807e90f`, `0x0807e999`,
  `0x0807e9b9`, `0x0807e9d3`, `0x0807ea0f`, `0x0807ea2d`, `0x0807ea51`).
  Award at `0x0807ea75`: NATIVE `0x0804bf85` → prelude → VAR79=9 → FLAG258=1 →
  CALL award → Luck-E lesson subroutine at `0x0807eacd` (flag 94).
  **Which pair selector 9 is — open** (not in the client couple map; nearby
  text does not name it).

VAR79 writes in scene 3, complete (5 total): 10@`0x080764f3` (3/7), 13@
`0x0807a3c5` (3/11), 8@`0x0807cae5` (3/12, couple 8), 9@`0x0807ea7f` (3/14),
11@`0x08081a96` (3/17, couple 7).

---

## 2. Fun Land room graph

### 2.1 Subscene census

Descriptor array `0x08466b90`, 23 subscenes.

| Sub | Entry | Sub | Entry |
|---|---|---|---|
| 3/0 | `0x0806f29c` | 3/12 | `0x0807b590` |
| 3/1 | `0x0806f500` | 3/13 | `0x0807dafc` |
| 3/2 | `0x080706bc` | 3/14 | `0x0807dc80` |
| 3/3 | `0x08071804` | 3/15 | `0x0807f79c` |
| 3/4 | `0x08072340` | 3/16 | `0x0807fed0` |
| 3/5 | `0x080733f0` | 3/17 | `0x08080770` |
| 3/6 | `0x08074c20` | 3/18 | `0x080826f0` |
| 3/7 | `0x08075a7c` | 3/19 | `0x0804d420` (shared stub) |
| 3/8 | `0x08076ea0` | 3/20 | `0x0804d420` (shared stub) |
| 3/9 | `0x080778d0` | 3/21 | `0x08083799` |
| 3/10 | `0x08078c10` | 3/22 | `0x08083ef6` |
| 3/11 | `0x08079c40` | | |

3/19 and 3/20 share the stub at `0x0804d420`, which does LOAD scene 10 only
(world map). 3/13, 3/15, 3/21, 3/22 have no PLAYERLOOP in their range (entry
cutscene / stub rooms); 3/18 does have a PLAYERLOOP (`0x080826fb`) despite an
earlier misread.

### 2.2 Exits between subscenes (RELOAD targets, DFS no CALLs)

| From | To (RELOAD) | From | To (RELOAD) |
|---|---|---|---|
| 3/1 | 2, 16, 17 | 3/12 | 11, 13, 14 |
| 3/2 | 1, 3, 7 | 3/13 | 12 |
| 3/3 | 2, 4, 5, 6 | 3/14 | 12, 15, 16, 18 |
| 3/4 | 3 | 3/15 | 14 |
| 3/5 | 3 | 3/16 | 1, 14 |
| 3/6 | 3 | 3/17 | 1 |
| 3/7 | 2, 8 | 3/18 | 14 |
| 3/8 | 7, 9 | 3/21 | 10 |
| 3/9 | 8, 10, 11, 12 | 3/22 | (none found) |
| 3/10 | 9 | 3/19, 3/20 | (stub → world map) |
| 3/11 | 9, 12 | | |

Hub structure: 3/3 is the central junction (→ 2, 4, 5, 6); 3/9 is the
coaster junction (→ 8, 10, 11, 12); 3/14 is the far junction (→ 12, 15, 16,
18); 3/1 is the entry hub (→ 2, 16, 17). The graph is strongly connected
through 3/1–3/3–3/9–3/14 except for the leaf rooms (3/4, 3/5, 3/6 all return
to 3/3; 3/10 returns to 3/9; 3/13 returns to 3/12; 3/15 returns to 3/14;
3/17 returns to 3/1; 3/18 returns to 3/14; 3/21 returns to 3/10).

### 2.3 The 3/0 entry script (arrival from the world map)

3/0 is a router only (no PLAYERLOOP). Entry `0x0806f29c`:

```
CALL 0x0806f39e → CALL 0x080cbf80 → BR byteVAR15>=1 → 0x0806f303
  → BRFLAG flag2 sense=0 → 0x0806f303 → …
  MENU count=6 items=[144,145,146,147,148,149]  (0x0806f2db)
  SWITCH n=6 → [0x0806f36a, 0x0806f368, 0x0806f376, 0x0806f370, 0x0806f380, 0x0806f37a]
  …
  LOAD scene 0 at 0x0806f301
  0x0806f303: SEL=byteVAR15 → SETVAR var15=0 → SWITCH n=22 → RELOAD 1..22
```

The router reads VAR15 (the destination subscene, set by the exit menu — see
§2.4) and RELOADs it. BFS from the 3/0 entry to the LOAD scene 0 at
`0x0806f301` found **no path** — that LOAD is dead or reached only via a path
the walker does not follow. The world map loads scene 3 (which lands in 3/0);
VAR15 selects the subscene. The 6-choice menu [144–149] and the 9-choice menu
[144–149, 95, 96, 103] (shared with the in-room exit menu, `0x0806f3b1`) are
the destination pickers.

### 2.4 In-room exit: the shared exit menu

Every room's main loop dispatches on VAR96 (the tile/NPC selector, set by
op 0x41). The standard pattern:

```
PLAYERLOOP → OP41
  BR byteVAR96==4 → exit dispatch
  BR byteVAR96==2 → award handler
  BR byteVAR96==3 → word-use handler
  SWITCH n=N → tile/NPC handlers
```

Some rooms (3/1, 3/2, 3/3, 3/4, 3/6, 3/7, 3/8, 3/16, 3/17, 3/18) use the
variant: `BR byteVAR96==0 → SWITCH` (tile dispatch) and otherwise an
input-subtype SWITCH n=5 (SEL=byte@`0x03002c40`: 0 none, 1 B, 2 Select/L,
3 Start/R). Pressing Start/R on an exit tile CALLs the exit menu.

The exit dispatch (VAR96==4) is identical in every room:

```
CALL 0x0806f3b1 (exit menu)
  CALL 0x084a9ee0
  MENU count=9 items=[144,145,146,147,148,149,95,96,103]
  SWITCH n=9:
    sel 1 (144) → VAR15=3,  VAR96=1
    sel 2 (145) → VAR15=2,  VAR96=1
    sel 3 (146) → VAR15=9,  VAR96=1
    sel 4 (147) → VAR15=6,  VAR96=1
    sel 5 (148) → VAR15=14, VAR96=1
    sel 6 (149) → VAR15=2,  VAR96=1   (same destination as sel 2)
    sel 7 (95)  → VAR96=2
    sel 8 (96)  → VAR96=3
    sel 9 (103) → VAR96=4
SEL=byteVAR96 → SWITCH n=4:
  1 → CALL 0x0806f428 (no-op return) → LOAD scene 3   (hub; 3/0 router → VAR15)
  2 → CALL 0x0804e2fc                                  (see below)
  3 → JMP back to PLAYERLOOP                          (cancel)
  4 → CALL 0x0806f428 (no-op return) → LOAD scene 10  (world map)
```

So the 9-choice destination menu offers: six Fun Land subscenes (3, 2, 9, 6,
14, 2), one native-loaded destination (item 95, via `0x0804e2fc`), cancel, and
the world map. **Item 95 / `0x0804e2fc` is inferred to be Boutique Ham
(scene 9)** — it is the only other Fun Land destination, and LOAD scene 9
appears as a direct site only in 3/1 (`0x0806fd9f`) and 3/18 (`0x080833b4`).
This is an inference, not a traced fact: a selective Ghidra decompile of
`0x0804e2fc` returned a garbled merge (make-func at `0x0804e2fc` pulled in the
surrounding function `0x0804d7ce`–`0x0804dbd0`; the disassembly fragment shows
a small stub branching to `0x0804e144`). The destination identity of item 95
should be confirmed by live test or a cleaner decompile.

### 2.5 Exit back to the world map / Boo Manor

- **World map:** LOAD scene 10 is present in most rooms (via the exit menu,
  VAR96=4) and is the sole action of the 3/19 and 3/20 stubs
  (`0x0804d420`). World-map travel dispatch is scene-10 code at `0x080cffa5`
  (SWITCH n=7; cursor = byte var 108; destinations 1 Clubhouse, 2 Sunny,
  3 Fun, 4 Sandy, 5 Boo, 6 Wild, 7 Spat).
- **Boo Manor:** **no LOAD scene 5 anywhere in scene 3 — there is no direct
  Fun → Boo exit.** The reverse (Boo → Fun) exists: 5/23 loads scene 3. The
  Fun → Boo route must therefore go via the world map (LOAD 10 → cursor 5),
  or via an unmapped on-foot route. Do not encode a 3→5 exit.
- **Boutique Ham (scene 9):** direct LOAD scene 9 only in 3/1 (`0x0806fd9f`)
  and 3/18 (`0x080833b4`); plus the presumed exit-menu item 95
  (`0x0804e2fc`). 5/5 and 5/34 also load scene 9 (Boo → Boutique).

### 2.6 Main-loop dispatch table (for reference)

| Room | PLAYERLOOP | Dispatch |
|---|---|---|
| 3/0 | none (router) | VAR15 → RELOAD 1–22 |
| 3/1 | `0x0806f50b` | BR VAR96==0 → SWITCH n=9; input-subtype SWITCH n=5 |
| 3/2 | `0x080706cc` | BR VAR96==0 → SWITCH n=13 |
| 3/3 | `0x0807180f` | BR VAR96==0 → SWITCH n=9 |
| 3/4 | `0x0807234b` | BR VAR96==0 → SWITCH n=6 |
| 3/5 | `0x0807340f` | BR VAR96==4/2/3 → SWITCH n=14; VAR134<3 entry gate |
| 3/6 | `0x08074c2b`, `0x0807570e` | two PLAYERLOOPs (second = Tic Tack-Q game loop) |
| 3/7 | `0x08075a91` | BR VAR96==0 → SWITCH n=11 |
| 3/8 | `0x08076eb0` | BR VAR96==0 → SWITCH n=6 |
| 3/9 | `0x080778e2` | BR VAR96==4/2/3 → SWITCH n=8 |
| 3/10 | `0x08078c2c` | BR VAR96==4/2/3 → SWITCH n=5 |
| 3/11 | `0x08079c52` | BR VAR96==4/2/3/5 → SWITCH n=12 |
| 3/12 | `0x0807b5c0` | BR VAR96==4/2/3 → SWITCH n=13 |
| 3/13 | none | entry cutscene only |
| 3/14 | `0x0807dca1` | BR VAR96==4/2/3 → SWITCH n=9 |
| 3/15 | none | entry cutscene only |
| 3/16 | `0x0807fee0` | BR VAR96==0 → SWITCH n=5; input-subtype SWITCH n=5 |
| 3/17 | `0x080807a6` | BR VAR96==0 → SWITCH n=13; input-subtype SWITCH n=5 |
| 3/18 | `0x080826fb` | BR VAR96==0 → SWITCH n=10; input-subtype SWITCH n=5 |
| 3/19, 3/20 | none | stub → LOAD scene 10 |
| 3/21, 3/22 | none | (3/21 → RELOAD 10; 3/22 → no exits found) |

Note: 3/13, 3/15, 3/21, 3/22 have no PLAYERLOOP in their descriptor range —
they are entry-cutscene or stub rooms. 3/5's entry has a `BR byteVAR134<3`
gate before the main loop.

**Limitation:** the op 0x20 interaction-record lists in scene 3 could not be
decoded — the `recl_src` pointers resolve to data that does not parse as
records under the established 16-byte layout (same failure as pass 2 for
4/5/4/6). Tile-level triggers (which exact tile/NPC gives which VAR96) were
therefore not established from the record lists; the room graph above is
built from RELOAD/LOAD edges and main-loop SWITCH targets, not from tile
records.

---

## 3. The 6 Fun Land backlog overworld locations

Source: `data/locations.json` + `docs/backlog-overworld-tracing.md`. Verdicts
below are script-trace verdicts; a location is only listed as resolvable if a
flag/mechanism was actually traced.

### 3.1 Flower Waltz (513) — RESOLVABLE: FLAG326

Room: Fun Land Tic Tack-Q (3/6). Requires Tack-Q. "Perfect Tic-Tack-Q score."

The Tic Tack-Q game loop is the second PLAYERLOOP in 3/6 (`0x0807570e`):
natives `0x0801d26d` / `0x0801d61d`, BRFLAG flag253, op 0x20, FLAG678=1 at
`0x080757d2` (game end). The prize is a VAR450 score tier dispatch at
`0x080757dc`:

```
BR byteVAR450==8 → 0x080758da   (perfect: all 8 balloons)
BR byteVAR450>=6 → 0x080758b9   (2 rocks)
BR byteVAR450>=5 → 0x08075851   (1 rock + batch AddRocks)
BR byteVAR450>=3 → 0x08075830   (1 rock)
BR byteVAR450>=1 → 0x0807580f   (3 rocks)
else RETURN
```

Perfect tier (`0x080758da`):

```
0x080758da: BRFLAG flag326 sense=1 → 0x08075908   (skip if already won)
0x080758e2: FLAG326=1
0x080758e6: CALL 0x084b568d
0x080758f4: CALL 0x084ab73a        (prize subroutine)
0x080758f9: SETVAR var9=7
0x080758fd: CALL 0x0804def2
0x08075902: CALL 0x084ab757
0x08075907: RETURN
```

- **FLAG326 is single-write in the whole ROM** (=1 at `0x080758e2`, never
  cleared) and is set by the perfect-score prize itself, guarded by its own
  flag (skip if already won). It is the same quality as Oxnard 235 / Arnie
  240 / candidate FLAG312.
- VAR450 is the minigame score var: in 3/6 it is read only by the Tic Tack-Q
  tier checks (`0x08075360` ≥2, `0x0807536a` ≥1, `0x080753b8` <8, and the
  `0x080757dc` dispatch). It is also read by other games at `0x080b0064`+
  (a different scene's minigames), so VAR450 is a shared "minigame score"
  var — in 3/6 it holds the Tic Tack-Q balloon count (0–8). Its script
  writers are at `0x080aff27`–`0x080aff70` (values 0–3, a different context);
  the Tic Tack-Q natives update it directly in RAM.
- The prize text uses variant index 0x0e ("Flower Waltz") from the text-variant
  table at `0x08465e28` (45 entries/row; i=0x0e = Flower Waltz), inserted into
  the "You got …!" text (`0x0846c5b4`).

**Resolution flag: FLAG326.** Recommend recording `resolution_flags: [326]`
for Flower Waltz (513) — pending the same user decision as FLAG312, since it
adds a new resolution flag to the world data. (Not applied here; this pass
writes nothing to the repo.)

### 3.2 Go Ham Rangers (514) — NO clean flag

Room: Fun Land Ranger Stage (3/3). Requires Fussfuss. "Complete both Ham
Ranger shows."

The show is triggered from the 3/3 sel-5 handler (`0x08071f79`):

```
CALL 0x084ad5f5 → CALL 0x084ac16d
BRFLAG flag684 sense=1 → 0x08071fa2
  clear: FLAG684=1 → CALL 0x0807209a (show) → JMP 0x0807203b
  set:   FLAG684=0 → CALL 0x0807209a (show) → JMP 0x0807203b
```

The show routine `0x0807209a` is NATIVE `0x08049649` with a score check
(BR wordVAR1 ≥ 164 → CALL `0x084b55c5`, else CALL `0x084b55bb`); the two
variants are text/cutscene subroutines that set no flag. FLAG684 is a
**toggle**, not a completion marker: it is set by the first show and cleared
by the second, so after both shows FLAG684 is back to 0 — indistinguishable
from the initial state. FLAG684 has 28 writes ROM-wide (many rooms) and is a
shared "show/cutscene in progress" toggle.

**No persistent "both shows done" flag exists in script.** The completion
state is not observable from flags. Unresolvable from static evidence as a
single flag; a live RAM diff around the second show would be needed to find
any native-set marker (and the show routine itself sets none in script).

### 3.3 Roller Coaster Dig Seeds (516) — NO flag (native-only grant)

Room: Fun Land Roller Coaster (3/9 / 3/10). Requires Digdig. "Dig the patch
just left of the roller-coaster stairs for fifty seeds."

- **No script calls to `Event_AddSeedsAnimated` (`0x0804adc8`) exist anywhere
  in the ROM** (0 hits in the whole-ROM op 0x1c census). Seeds are never
  granted by script; the 50 seeds are granted by the Digdig word-use native
  when it finds a dig spot.
- The 3/9 word-use handler (VAR96==3 → `0x08077b49`) just CALLs `0x080d01c4`
  (generic word-use) and `0x080779af` — no flag, no seed call. The 3/10
  word-use handler (`0x08078e15`) toggles FLAG718 and CALLs natives
  `0x0804a8c5` / `0x0804a96d` — again no seed call and no dig-spot flag.
- The 3/9 / 3/10 flag landscape is ride/NPC state, not a dig marker:
  FLAG682 (21 writes), FLAG683 (18), FLAG708 (23), FLAG718 (9) are all shared
  toggles. FLAG344 (2 writes, `0x08077e74`/`0x08077e9c`) and FLAG349
  (single-write, `0x08077eaa`) are an NPC dialogue chain in 3/9 (sel-7
  handler, MENU [1,2,3,4,32,0,20,0]): FLAG344 = first-talk, FLAG349 = second
  stage when VAR149 ≥ 2 and FLAG344 is already set. FLAG351 (single-write,
  `0x080792c2`, 3/10) sits in a handler that leads to a Yep-P/No-P menu and a
  5-rock prize (SETWORDVAR var6=5, CALL `0x084aafba` at `0x0807933d`) — it is
  a ride/prize handler, not the dig. FLAG375 (6 writes: 3 sets in 3/9,
  3 clears in 3/12) is shared quest progress.

**No resolution flag or mechanism for the dig was found in script.** The dig
is a native-only effect with no script marker. Unresolvable from static
evidence. (A live RAM diff while digging the patch could reveal a
native-set marker, but none is visible statically.)

### 3.4 Green Ham Acorn (517) — UNRESOLVED

Room: Fun Land Green Ham. Requires Hamha. "Talk to the green hamster twice
after Spat is driven out of Fun Land."

- **No script calls to `Event_AddAcornsAnimated` (`0x0804b3b4`) exist anywhere
  in the ROM** (0 hits). Acorns are never granted by script; the acorn must
  come from a native (minigame result or a "give" native) with no script flag.
- No NPC in the text dump is identified as "green" (0 hits for "green" in
  dialogue; the hamster is identified visually, not by text). The 3/16
  FLAG373 NPC is the "lost wallet" hamster (text `0x08482ecc`: "Gee whiz…
  I'm beat… This is the only place left to look… Please be here…", wallet /
  butterfly quest, Lost-T word use at `0x08483213`), not the green hamster.
  FLAG373=1 (`0x080800d1`) is a first-talk flag for that NPC, single-write
  but not a prize flag.
- Single-write flags in the candidate rooms that could be the green-hamster
  chain, but whose exact trigger was not established: FLAG368=1
  (`0x08083203`, 3/18, in the `0x08083195` handler — a [1,2,3,4] word menu
  gated on FLAG368 itself), FLAG430=1 (`0x08083073`, 3/18). FLAG457
  (`0x08080122`=1, `0x080802fe`=0, 3/16) is a toggle, not clean. 3/18 also has
  Nok-Nok menus ([1,2,3,4,33,0] at `0x08082b61` and `0x080832ec`, gated on
  VAR58 and flags 363/369) and a FLAG453=1 site (`0x080833e1`, menu item 2
  Hif-hif in the `0x080833b6` handler).

**Unresolvable from static evidence.** The green hamster's room/NPC and the
acorn-grant site could not be pinned; no acorn-grant flag exists in script.
Live identification (which NPC, which room, and a RAM diff around the second
talk) is required.

### 3.5 Carnival Acorn Prize (518) — NO flag (native-only grant)

Room: Fun Land Carnival Games. Repeatable. "Carnival games can award acorns;
the AP check represents the first prize."

The carnival games are Tic Tack-Q (3/6), Stickie Note (3/4), and Digdig It
(3/5). Their prize tiers are script-visible (see §3.1, §5, §3.6) and give
rocks and the Flower Waltz / Green Marble — **none of them sets an acorn
flag, and no script call grants acorns anywhere in the ROM** (§3.4). The
acorn prize is therefore granted by the minigame natives (`0x0801cxxx`) with
no script marker, and "first prize" has no script-level once-only flag.

**No resolution flag or mechanism. Unresolvable from static evidence.**

### 3.6 Digdig It Rock Prize (519) — NO flag

Room: Fun Land Digdig It (3/5). Requires Digdig. Repeatable. "Digdig It has
no documented unique prize; the rock is the generic game reward."

The 3/5 game-result handlers grant rocks via script CALLs (CALL `0x084aafba`
at `0x08074402` and `0x080744a0`; CALL `0x084ab180` at `0x0807440c`) and a
batch `AddRocksAnimated` (`0x0804b1e9` at `0x080744e9`: 5× type 11). Flag
writes in 3/5 are only FLAG233/234/258/3 — **no prize flag at all**. Rocks
have no per-site flag (AddRock sets only transient flag 0x13), consistent
with rock_shuffle staying a documented no-op.

**No resolution flag or mechanism. Unresolvable from static evidence** (and
consistent with the standing rule: do not fill rock locations from type
guesses).

### Backlog verdict summary

| ID | Location | Verdict | Flag / mechanism |
|---|---|---|---|
| 513 | Flower Waltz | **Resolvable** | **FLAG326** (single-write, perfect-score tier, 3/6) |
| 514 | Go Ham Rangers | No clean flag | FLAG684 is a toggle (set by show 1, cleared by show 2) |
| 516 | Roller Coaster Dig Seeds | No flag | Seed grant is native-only; no script marker |
| 517 | Green Ham Acorn | Unresolved | Acorn grant native-only; hamster/room unpinned |
| 518 | Carnival Acorn Prize | No flag | Acorn grant native-only; no once-only flag |
| 519 | Digdig It Rock Prize | No flag | Rock grant, no per-site flag (rock_shuffle no-op) |

Contrast (already reportable, for calibration): Green Marble (512) is granted
in 3/4 at `0x0807315e` (FLAG171=1) with a companion single-write flag
FLAG295=1 (`0x08073162`, sole write in the ROM) in the same handler, followed
by CALL `0x084ab5b6`, SETVAR var9=17, CALL `0x084b1c54`, CALL `0x084ab3eb`.
Trash (515) is FLAG187=1 at `0x080712fd` (3/2). Both are clean single-write
flags set by the event itself — the same bar FLAG326 meets.

---

## 4. Word lessons in Fun Land

14 lessons, all sharing one subroutine pattern: guard = the word's own learn
flag (word_id + 70) — BRFLAG flag(word_id+70) sense=1 → skip/return if already
learned; else CALL `0x084aadf7` → FLAG233=1 → SETVAR var118=N → op 0x0b →
CALL `0x080d01c4` → CALL `0x084aae46`. (FLAG124 is word 54's learn flag; it has
zero script writes because it is set natively.)

| Word (id) | Room | Lesson CALL site | Trigger (menu / entry) | Gates |
|---|---|---|---|---|
| Chukchuk (28) | 3/1 | `0x0806fed1` ← `0x0806f9bb` | Main-loop SWITCH n=9 sel 7 → MENU [1,2,3,4] → item 1 (Hamha) | **VAR144 ≥ 6** (`0x0806f99f`); FLAG691 (first-talk) |
| Koochi-Q (27) | 3/1 | `0x0806ff2f` | Chained inside Chukchuk's subroutine (CALL `0x0806fecb`) | Same as Chukchuk |
| Scrub-E (11) | 3/2 | `0x08071382` ← `0x080712ef` | SWITCH n=13 sel 11 → MENU [1,2,3,4,10,11,0] → item 6 (Scrub-E) | FLAG710 (checked `0x080710ec`); VAR225/VAR226 = 1 |
| Blash-T (19) | 3/3 | `0x08072066` ← `0x08072014` | SWITCH n=9 sel 9 → MENU [1,2,3,4,37,0] → item 5 (Goodgo, word 37) | — (menu item only) |
| Goodgo (37) | 3/5 | `0x0807451d` ← `0x08073cf4` | SWITCH n=14 sel 3 → MENU [1,2,3,4,10,15,0] → item 6 (Hamteam, word 15) | VAR134 < 3 entry gate (`0x08073402`) |
| Delin-Q (18) | 3/6 | `0x0807558c` ← `0x08075544` | SWITCH n=4 sel 4 → MENU [1,2,3,4,13] → item 5 (Stickie, word 13) | FLAG678=1 set in the handler (`0x08075492`); FLAG88 checked (`0x080754df`) |
| Lost-T (20) | 3/7 | `0x08076924` ← `0x0807639e` | SWITCH n=11 sel 10 → MENU [1,2,3,4] → item 1 (Hamha) | **VAR169 == 3** (`0x0807634a`); VAR169==2 entry branch (`0x08075a86`) |
| Trust-T (25) | 3/7 | `0x08076969` ← `0x08076485` | Same NPC/menu as Lost-T (sel 10, item 1) | **VAR169 == 5** (`0x08076331` → `0x08076427`) |
| Hardihar (54) | 3/11 | `0x0807a45f` | Coupled to the selector-13 award (see §1.3) | Award path (FLAG458, VAR58 gates) |
| Hamteam (15) | 3/12 | `0x0807cb42` ← `0x0807c9fc` | SWITCH n=13 sel 10 → MENU [1,2,3,4,72,0] → item 5 (Gasp-P, word 72) | **VAR167 ≥ 5** (`0x0807ba5e`); **VAR168 == 0** (`0x0807c9d4`) |
| Minglie (26) | 3/12 | `0x0807cb81` ← `0x0807c41a` | SWITCH n=13 sel 10 → MENU [1,2,3,4] → item 1 (Hamha) → SEL VAR168 → SWITCH n=9 sel 8 → MENU [7,8] → item 2 (No-P) | **VAR167 ≥ 6** (post-award, `0x0807c05b`); **VAR168 == 8**; ends with VAR168=9 (`0x0807c416`) |
| Twirlie (23) | 3/12 | `0x0807cbc0` ← `0x0807bd0d` | Coupled to the couple-8 entry award (see §1.2) | VAR167 == 5 (award gate) |
| Luck-E (24) | 3/14 | `0x0807eae2` ← `0x0807e75b` | **Entry cutscene** (103-cmd path from 3/14 entry: VAR40/VAR147/VAR465 staging) | VAR147 == 5/6, VAR40 == 15 → 14, VAR465 stages |
| Tiptop (35) | 3/17 | `0x08081f37` ← `0x08081a57` | Coupled to the couple-7 award path (see §1.1) | VAR144 == 5 (award gate) |

Rooms with no lessons: 3/0, 3/4, 3/8, 3/9, 3/10, 3/13, 3/15, 3/16, 3/18,
3/19, 3/20, 3/21, 3/22.

**Lesson-gate notes (do not encode without a decision).** The only lessons
with genuine prerequisite VAR gates are: Chukchuk (VAR144 ≥ 6), Lost-T /
Trust-T (VAR169 == 3 / == 5 — the same NPC teaches different words at
different VAR169 stages), Hamteam (VAR167 ≥ 5, VAR168 == 0), Minglie
(VAR167 ≥ 6, VAR168 == 8), and the award-coupled lessons (Twirlie, Tiptop,
Hardihar, Luck-E). All other Fun Land lessons are reached by a menu item
with no VAR gate beyond the word's own learn flag. In particular, **no
lesson gate was invented**: where a lesson is menu-only, that is stated.

**VAR169 stage machine (3/7).** Writers: 4@`0x0807640b`, 6@`0x08076500`,
5@`0x08076509`, 3@`0x0807689b`, 6@`0x08076976`, 5@`0x0807697f`, 1@`0x080790f9`,
1@`0x0807bcd1`, 1@`0x0807e165`, 5@`0x0808030a`, 2@`0x08081807`. The 3/7 NPC
chain stages VAR169 through 1 → 3 → 5 → 6, teaching Lost-T at stage 3 and
Trust-T at stage 5.

---

## 5. Other Fun Land state worth recording

### 5.1 Item pickups with flags

- **Green Marble (512)** — FLAG171=1 at `0x0807315e` (3/4, Stickie Note top
  prize; see §3). Companion single-write FLAG295=1 at `0x08073162`.
- **Trash (515)** — FLAG187=1 at `0x080712fd` (3/2). Cleared once at
  `0x080813d0` (3/17, in the couple-7 chain — the Trash-not-owned gate for
  VAR144 stage 5).
- No other item-grant flags in scene 3. The item-to-flag table
  (`0x084a7bd0`: IDs 0–46 → flags `0x009e + ID`, ID 47 → `0x009d`) is the
  only other item mechanism; no Fun Land handler sets an item flag directly
  other than the two above.

### 5.2 Minigames

- **Tic Tack-Q (3/6)** — "Roll the ball, pop the balloons, and get some swell
  prizes!" Game loop = second PLAYERLOOP `0x0807570e` (natives `0x0801d26d`,
  `0x0801d61d`, `0x0801d211`). Score = VAR450 (balloons, 0–8). Prize tiers at
  `0x080757dc` (see §3.1). FLAG678 is the game-loop flag (set at game end
  `0x080757d2` and in several handlers; cleared at `0x0807554e`,
  `0x080759e0`) — a shared game-state flag, not a prize flag. FLAG326 is the
  perfect-score (Flower Waltz) flag. 3/6 also has a [236,237] menu
  (`0x08074fe4`) and a [199,200] menu — non-word menu items (game options).
- **Stickie Note (3/4)** — prize tiers at `0x08073183` (1 rock) and
  `0x080731a4` (1 rock + NATIVE `0x0801c621`); top prize = Green Marble
  (FLAG171/FLAG295). Batch AddRocksAnimated sites in 3/4 (×5: `0x080731e7`,
  `0x0807325e`, `0x08073270`, `0x080732ec`, `0x080732fe`).
- **Digdig It (3/5)** — minigame natives `0x0801c8c5`, `0x0801c945`,
  `0x0801c989`, `0x0801c9e5`, `0x0801ca91`, `0x0801cb6d` (×8). Rock prizes via
  CALL `0x084aafba` / `0x084ab180` and batch AddRocks (5× type 11 at
  `0x080744e9`). No flag. Digdig board RAM `0x02003b36` (u8[9]), attempts
  `0x02003b3f`, pairs `0x02003997` (KB).
- **Super Coaster (3/9, 3/10)** — "Step right up! Here lies the entrance to
  the Super Coaster!" Ride handlers use shared toggles FLAG682/683/708/718
  and a 5-rock prize in 3/10 (SETWORDVAR var6=5, CALL `0x084aafba` at
  `0x0807933d`, gated by a Yep-P/No-P menu at `0x080792dc`).
- **Ham Rangers show (3/1, 3/3)** — "Go go Ham Ranger!" / "HAMFORM". Show
  routine `0x0807209a` (native `0x08049649`, wordVAR1 ≥ 164 selects the
  variant). FLAG684 toggles per show (see §3.2). Ham Red texts in 3/1 and 3/3.
- **No seed/acorn grant natives in script.** Whole-ROM op 0x1c census: zero
  calls to `Event_AddSeedsAnimated` (`0x0804adc8`) or
  `Event_AddAcornsAnimated` (`0x0804b3b4`). Seeds and acorns are granted by
  native code only. This is why the seed/acorn backlog locations have no
  script flag.

### 5.3 NPC chains that gate progress

- **VAR144 (Fun Land story var)** — the couple-7 chain (§1.1). Stages 1–6
  across 3/10, 3/12, 3/14, 3/17.
- **VAR167 / VAR168 (Sandy/Maxwell quest)** — the couple-8 chain (§1.2).
  VAR167 stages 1–6 across 3/12, 3/2, 3/9; VAR168 is the companion quest
  var (0–9).
- **VAR149 (Super Coaster)** — stages the 3/9 NPC chain (FLAG344 first-talk,
  FLAG349 second stage at VAR149 ≥ 2). Writers include `0x08078214`
  (VAR149=7, in the couple-8 chain) and `0x08081803` (VAR149=2, in the
  couple-7 chain) — the coaster var is written by both award chains.
- **VAR58 (3/11 / 3/18)** — stages the selector-13 award (3/11) and gates
  3/18 menus (==4, ==5). Writers: 4@`0x0807a144`, 5@`0x0807a162`,
  7@`0x0807a208`, 6@`0x0807a211`, 1@`0x0807a4ea`, 1@`0x0807b378`.
- **VAR169 (3/7)** — stages the Lost-T / Trust-T lessons (§4).
- **VAR147 (3/14 / 3/17)** — stages the 3/14 entry cutscene (Luck-E) and is
  set to 3 in the couple-7 award path (`0x080817f3`).
- **VAR154 (3/17)** — set to 3 in the couple-7 award path.
- **VAR170 (3/16)** — read in the 3/16 Dingding handler (`0x08080160`).
- **3/16 wallet hamster** — FLAG373 first-talk (`0x080800d1`); the NPC lost
  his wallet, caught a butterfly for his child (text `0x08482ecc`–
  `0x08483213`); Lost-T word use is part of the chain. A side quest, not a
  backlog location.
- **3/17 Control Room** — Spat's takeover ("I have taken over this…
  Control Room!! The Ferris wheel? Mine! The Super Coaster…"). The couple-7
  award is the "drive Spat out of Fun Land" event; FLAG388 (Boo unlock) is
  set in the same path.

### 5.4 Batch rocks in scene 3 (for the record)

`Event_AddRocksAnimated` (`0x0804b1e9`) sites: 3/4 ×5, 3/5 ×1, 3/6 ×3.
Groups: 3/4 = 1×22, 2×25, 3×8; 3/5 = 5×11; 3/6 = 1×24, 5×11. No single
AddRock (`0x0804af40`) sites in scene 3. No per-site flag for any rock grant.

### 5.5 Single-write flags in scene 3 (complete list, for the record)

From the whole-ROM op 0x46 census, the single-write (=1, never cleared) flags
whose sole write is in scene 3: FLAG326 (`0x080758e2`, 3/6, Flower Waltz —
§3.1), FLAG325 (`0x0807a58b`, 3/11), FLAG330 (`0x08070d49`, 3/2), FLAG336
(`0x0807e8be`, 3/14), FLAG349 (`0x08077eaa`, 3/9, NPC chain — §3.3),
FLAG351 (`0x080792c2`, 3/10, ride/prize handler — §3.3), FLAG358
(`0x08083fd0`, 3/22), FLAG368 (`0x08083203`, 3/18), FLAG373 (`0x080800d1`,
3/16, wallet-hamster first-talk — §3.4), FLAG403 (`0x0807db3d`, 3/13),
FLAG430 (`0x08083073`, 3/18), FLAG460 (`0x08081ed6`, 3/17). Only FLAG326 is
a prize flag; the rest are first-talk / NPC-stage / room-state flags and are
not resolution-flag candidates for a check without further tracing of their
exact trigger.

### 5.6 In-game names (differ from walkthrough names)

- "Tic Tack-Q" (not "Tic-Tack-Q") — 3/6 game room.
- "Super Coaster" (not "Roller Coaster") — 3/9 / 3/10.
- "Ham Rangers" show — 3/1, 3/3 (Ham Red).
- "Stickie Note" — 3/3 sign, 3/4 attendant.
- "Digdig It" — 3/5 game room.
- "Flower Waltz" and "Go Ham Rangers" do not appear in dialogue text; they
  are prize/event names in the text-variant table at `0x08465e28`
  (i=0x0d Go Ham Rangers, i=0x0e Flower Waltz, i=0x0f Moonlight [Boo],
  i=0x09 Condor's Wings, i=0x0a Dizzy for You, i=0x0b Hidden Riches, i=0x0c
  Great Springs), inserted into "You got …!" text via the f1/fb variant
  controls. "acorn", "Carnival", "green ham" have 0 hits in dialogue.

---

## 6. Decisions / open items for the user

- **(h) FLAG312 as couple 5's resolution flag** — still pending (asked
  2026-11-05, not re-asked here). Same class of decision now arises for
  **FLAG326 as Flower Waltz (513)'s resolution flag**: single-write,
  never-cleared, set by the perfect-score prize itself, same quality as
  Oxnard 235 / Arnie 240 / candidate FLAG312. Recommend recording
  `resolution_flags: [326]` for Flower Waltz (513) if FLAG312 is approved —
  but do not apply either without the user's go-ahead. This pass writes
  nothing to the repo.
- **Couple 7 and couple 8 have no clean resolution flag.** Detection stays
  selector + loves increment (the client already does this). Do not use
  FLAG388 (Boo unlock) or FLAG331/FLAG372 (first-talk) as a couple flag.
- **No Fun → Boo exit in script.** The Fun → Boo route is via the world map
  (or an unmapped on-foot route); do not encode a 3→5 exit.
- **Exit-menu item 95 / native `0x0804e2fc`** is inferred to be Boutique Ham
  (scene 9) but was not cleanly decompiled — confirm by live test or a
  cleaner decompile before relying on it.
- **Selector 9 (3/14)** is a non-AP award whose pair identity is open. If it
  turns out to be an AP couple, the client couple map needs updating; as it
  stands it is not in the map.
- **Live verification still needed** (blocked on the D-pad input issue):
  the couple-7 menu path (VAR144==5 gate), the couple-8 entry cutscene
  (VAR167==5), the Flower Waltz perfect-score prize (FLAG326), and the
  green-hamster acorn (room/NPC identity + any native-set marker).

## 7. Method notes / limitations

- BFS graph paths are not necessarily feasible runtime paths — the 3/17
  VAR144==6-then-==5 case (§1.1) is the concrete example; every gate chain
  above was checked for contradictory var requirements and for writers
  between gates.
- The op 0x20 interaction-record lists in scene 3 could not be decoded
  (recl_src pointers do not parse as records under the established 16-byte
  layout), so tile-level triggers were not established from record lists.
- A selective Ghidra decompile of `0x0804e2fc` failed to produce a clean
  function (make-func merged the surrounding function); the disassembly
  fragment and the exit-menu structure are reported instead.
- Text-variant indices (Flower Waltz = 0x0e, Go Ham Rangers = 0x0d) are from
  the variants table at `0x08465e28`, not from dialogue.
