# LOAD / RELOAD census across Wild Woods (scene 6) — 2026-11-07

Static only. No emulator, live state, repo, or ROM touched. Base ROM:
`~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (local testing
only). Method: hamtools walker via `g11_lib.py` (`events.walk`, `dfs`,
`decode`, `u8/u16/u32`) + LZ77 decompressor copied from
`hamscope_trig_b.py`. Probes: `wxlr_a.py` … `wxlr_p.py` in
`~/workspace/hamtaro/` (prefix `wxlr_`).

## Verdict (TL;DR)

- **Complete census in scene-6-owned code `[0x080b1dac, 0x080c6c68)`**
  (6/0 entry to just before the 7/0 router at `0x080c6c68`):
  **42 LOADs, 66 RELOADs.** LOAD targets: scene 6 ×18, scene 10 ×19,
  scene 9 ×2, scene 2 ×1, scene 7 ×1, scene 0 ×1.
- **No RELOAD-out exists.** All 66 RELOAD operands are subscenes 1–19,
  and RELOAD is scene-relative (see §2).
- **One NEW exit found: 6/15 SEL=2 → LOAD scene 9 (Boutique)** at
  `0x080c16bb`. Real, ungated, tile-triggered (Tile-B row 5, cols 17–21).
  Prior reports misattributed this LOAD to the Entry-card menu; it is a
  plain tile handler in 6/15's main loop. **But the route into 6/15 needs
  word 40 (Clingie), and learning Clingie needs word 50 (Ta-Dah)** — which
  is unlearned and its window closed in this save (FLAG120=0, VAR130=10).
  So the exit is real but blocked one step earlier in this lineage; it is
  open in a playthrough where Ta-Dah was learned.
- **One NEW script path to the world map found: LOAD scene 0** at
  `0x080b1e18` (6/0 router menu cancel) → scene-0 stub
  (`SETVAR var15=1; LOAD scene 10` at `0x0804d424`) → world map. Gated on
  reaching the router menu (VAR15==0 **and** FLAG2==1 on scene-6 entry;
  FLAG2 has no script writer, value unknown) and on menu-cancel
  fall-through. Only reachable from outside Wild Woods (world-map entry)
  or via the dead exit menu — circular for the current save, but a real
  script path prior reports missed.
- **Correction: the "exit menu" is a 9-item travel menu**, not 4 items.
  `CALL 0x080b1ea2` shows MENU `[162,163,164,165,166,167,95,96,103]`;
  items 1–6 set VAR15=12/1/5/9/14/15 and VAR96=1 → LOAD scene 6 → router
  fast-travel; item 7 (VAR96=2) → `CALL 0x0804e2fc` (no LOAD/RELOAD,
  returns to loop); item 8 (VAR96=3) → cancel; item 9 (VAR96=4) →
  LOAD scene 10. Fast travel is moot while the menu itself is unopenable.
- **Everything else is as previously reported, now exhaustively
  confirmed:** all 18 exit-menu LOAD-10s dead (need VAR96==4 to open the
  menu); Digdig LOAD-10 dead (no SEL=1 trigger); Bluhoo LOAD-2 real but
  circular; Spat LOAD-7 real but blocked (Ta-Dah + FLAG173); 6/19
  cutscene LOAD-10 (shared `0x080dc4e3`) real but needs loves==20
  (unreachable; max 18 new loves from sandy-41); 6/19 SEL=11 LOAD-9 dead
  (no sel-11 tile — confirmed here from the ROM attr map — and no sel-11
  NPC).
- **Bottom line for the current save: still no usable exit.** The one new
  exit (6/15 → Boutique) is blocked at Ta-Dah, and the Boutique's own
  exit to the world map is **not verified in this trace** (scene 9 out of
  scope) — it needs a scene-9 trace or a live test before the route is
  fully validated even where Ta-Dah is known.

## Method notes (pitfalls found while doing this)

1. **Operand format (verified).** LOAD is 2 bytes: `0x0e <scene>`.
   RELOAD is 2 bytes: `0x0d <subscene>`. E.g. `0x080c16bb`: bytes
   `0e 09 …` = LOAD scene 9; `0x080b1e18`: bytes `0e 00 …` = LOAD scene 0;
   `0x080c3426`: bytes `0e 02 …` = LOAD scene 2. The extra bytes shown in
   raw dumps below the 2-byte instruction belong to the next command.
2. **`g11_lib.successors()` misses NATIVE JNE targets.** Op `0x1c`
   (NATIVE `0x08020769`, JNE) has layout
   `1c <u32 native> <u8 is_wordvar> <u16 var> <u16 value> <u32 target>`
   (14 bytes total; e.g. `0x080c5c3a`: flag=1, var=14, value=20,
   target=`0x080c5c7d`). The stock DFS treats it as fall-through only,
   which falsely made the 6/13 and 6/19 main loops (and their LOADs)
   look unreached. All reachability below uses a corrected DFS that adds
   the JNE target (`u32(a+10)`) as a successor. With the correction, only
   ONE in-range LOAD/RELOAD is graph-unreached: LOAD scene 0 at
   `0x080b1e18` (see §3.7 — reachable only via SWITCH fall-through, which
   the graph does not model).
3. **SWITCH fall-through is real code.** A SWITCH with value 0 (or
   out of range) falls through to the instruction after its table. Three
   independent instances: 6/19 exit-menu SWITCH n=4 falls through to
   `JMP main loop` (`0x080c5d01`); exit-menu routine SWITCH n=9 falls
   through to `SETVAR var96=0; RET` (`0x080b1ed7`); 6/0 router SWITCH n=19
   falls through to `JMP 0x080b1e8a` (RELOAD 12, `0x080b1e6f`). This is
   the evidence that the 6/0 menu-cancel path (§3.7) can execute.
4. **Reclists are pointer tables, not record arrays.** `0x080e30c0`
   (6/12), `0x080c2300` (6/15), `0x080c6c00` (6/19) hold u32 pointers
   16 bytes apart into one record array; records are 16 bytes =
   8 u16s `(ent, sel, a, b, c, d, ex, ey)`, terminator `(255, 255)`.
   Reading the table as records gives garbage. Corrected dumps were used
   throughout (§3.5, §3.6, §4).
5. **Attr maps: single-map rooms use op `0x07`, variant rooms use
   op `0x35`.** Op `0x07` = LZ77 `src → dst`, operands
   `u32 src @a+1, u32 dst @a+5` (e.g. 6/13 install at `0x080bfb05`:
   src `0x083aea88` → dst `0x0201e2d0`). Rooms 6/15, 6/16, 6/17, 6/19
   install their maps with op `0x07`, which is why an op-`0x35`-only
   search finds no map for them. Tile A: bit `0x0400` → sel = low 6 bits.
   Tile B: bit `0x0800` → sel = bits 6–9. Maps are 48 cols wide.

## 1. LOAD census (op `0x0e`)

24 LOAD-outs in range + 1 shared LOAD-out reachable from scene 6.
(18 LOAD scene 6 are internal; listed in §1.4.)

### 1.1 LOAD-out table

| # | Address | Target | Room | Handler / context | Gate | Verdict |
|---|---|---|---|---|---|---|
| L1 | `0x080b1e18` | scene 0 → stub → scene 10 | 6/0 router | menu-cancel fall-through after SWITCH n=6 | VAR15==0 **and** FLAG2==1 on scene-6 entry, then cancel the 6-item menu | **Real script path, unreachable from inside** (§3.7) |
| L2 | `0x080b223a` | scene 10 | 6/1 | exit-menu item 9 | exit menu (VAR96==4) | Dead |
| L3 | `0x080b293d` | scene 10 | 6/2 | exit-menu item 9 | exit menu | Dead |
| L4 | `0x080b38da` | scene 10 | 6/4 | exit-menu item 9 | exit menu | Dead |
| L5 | `0x080b40ed` | scene 10 | 6/5 | exit-menu item 9 | exit menu | Dead |
| L6 | `0x080b4cf5` | scene 10 | 6/6 | exit-menu item 9 | exit menu | Dead |
| L7 | `0x080b6bb6` | scene 10 | 6/7 | exit-menu item 9 (via `CALL 0x080b1f24` stub prefix) | exit menu | Dead |
| L8 | `0x080b871e` | scene 10 | 6/8 | exit-menu item 9 | exit menu | Dead |
| L9 | `0x080b9314` | scene 10 | 6/9 | exit-menu item 9 | exit menu | Dead |
| L10 | `0x080bbe62` | scene 10 | 6/10 | exit-menu item 9 | exit menu | Dead |
| L11 | `0x080bc934` | scene 10 | 6/11 | exit-menu item 9 | exit menu | Dead |
| L12 | `0x080bd4ba` | scene 10 | 6/12 | exit-menu item 9 | exit menu | Dead |
| L13 | `0x080bd994` | scene 10 | 6/12 | SEL=1 handler → 4-item menu → item 4 Digdig | SEL=1 trigger (none exists) | Dead (§3.2) |
| L14 | `0x080be9e6` | scene 10 | 6/13 | exit-menu item 9 (via `CALL 0x080b1f24`) | exit menu | Dead |
| L15 | `0x080c00d2` | scene 10 | 6/14 | exit-menu item 9 | exit menu | Dead |
| L16 | `0x080c14dc` | scene 10 | 6/15 | exit-menu item 9 | exit menu | Dead |
| L17 | `0x080c23fe` | scene 10 | 6/16 | exit-menu item 9 | exit menu | Dead |
| L18 | `0x080c2cb4` | scene 10 | 6/17 | exit-menu item 9 (via `CALL 0x080c36a7` + `CALL 0x080b1f24`) | exit menu | Dead |
| L19 | `0x080c41ec` | scene 10 | 6/18 | exit-menu item 9 | exit menu | Dead |
| L20 | `0x080c5d21` | scene 10 | 6/19 | exit-menu item 9 (via `CALL 0x080b1f24`) | exit menu | Dead |
| L21 | `0x080b5290` | scene 7 (Spat 7/1) | 6/6 | SEL=3 word menu → item 1 → VAR140==5 chain | VAR140==5, FLAG422==1, VAR19≠3, Yep | Real but blocked (§3.4) |
| L22 | `0x080c3426` | scene 2 (Sunny 2/5) | 6/17 | SEL=12 → Bluhoo menu → Yep | VAR201==7 (→ FLAG423 ← Sunny), Bluhoo known | Real but circular (§3.3) |
| L23 | `0x080c16bb` | scene 9 (Boutique) | 6/15 | tile SWITCH target[1] (SEL=2) | none in-handler; needs reaching 6/15 | **NEW — real, trigger exists** (§3.5) |
| L24 | `0x080c60e7` | scene 9 (Boutique) | 6/19 | SEL=11 → 4-item menu → item 4 | SEL=11 trigger (none exists) | Dead (§3.6) |
| L25 | `0x080dc4e3` | scene 10 | shared cutscene `0x080dc4a1` | 6/19 entry JNE loves==20 → JMP cutscene | loves (word var 14) == 20 | Real but unreachable (§3.1) |

Notes:
- 6/3 has **no** LOAD at all (cutscene room; only RELOAD 9 at
  `0x080b3646` / `0x080b36a4`).
- Every exit-menu LOAD-10 (L2–L12, L14–L20) is the 4th target of that
  room's exit-menu SWITCH n=4 (targets: `[LOAD 6, CALL 0x0804e2fc,
  JMP loop, LOAD 10]`), reached only via `CALL 0x080b1ea2` from the
  main-loop CELL SWITCH target[3] (VAR96==4). `0x080b1f24` is a bare RET
  stub called before the LOAD in 6/7, 6/13, 6/17, 6/19.
- LOAD scene 6 sites ROM-wide: the 18 in-range (exit-menu item 1, one
  per room except 6/3) + 3 outside: world-map dispatch `0x080d0039`
  (cursor 6, no VAR15 set — see §3.7), and `0x080cc29d` / `0x080df9fa`,
  which sit in `SETVAR var15=N; LOAD scene N` table-like sequences
  (VAR15=15 before the `0x080cc29d` LOAD 6) and are not reachable from
  any scene-6 entry.

### 1.2 The exit menu, corrected (9 items, not 4)

`CALL 0x080b1ea2` (shared routine, called from every room's CELL SWITCH
target[3]):

```
0x080b1ea2 CALL 0x084a9ee0 (menu open)
0x080b1ea7 MENU count=9 items=[162,163,164,165,166,167,95,96,103]
0x080b1eb1 SWITCH n=9:
  item 1 -> SETVAR var15=12, SETVAR var96=1
  item 2 -> SETVAR var15=1,  SETVAR var96=1
  item 3 -> SETVAR var15=5,  SETVAR var96=1
  item 4 -> SETVAR var15=9,  SETVAR var96=1
  item 5 -> SETVAR var15=14, SETVAR var96=1
  item 6 -> SETVAR var15=15, SETVAR var96=1
  item 7 -> SETVAR var96=2
  item 8 -> SETVAR var96=3
  item 9 -> SETVAR var96=4
  (fall-through, SEL=0) -> SETVAR var96=0; RET
```

Caller: `SEL=VAR96; SWITCH n=4` → 1: LOAD scene 6 (router fast-travel
to the room in VAR15), 2: `CALL 0x0804e2fc` then JMP main loop,
3: JMP main loop (cancel), 4: LOAD scene 10 (world map). The 6/0
router's own 6-item menu `[162..167]` maps to the same six rooms
(RELOAD 12, 1, 5, 9, 14, 15). Item 7's callee `0x0804e2fc`: DFS
(342 cmds) contains **no LOAD/RELOAD** and ends in RETs (`0x0804e467`,
`0x0804e8e6`, `0x0804ec2b`); it is a native-heavy shared helper called
from 100+ sites ROM-wide (OP41, `CALL 0x084ebe7`, NATIVEs `0x08011ae5` /
`0x08011b25` / `0x08011b21`, BRFLAGs on flags 12/13/6/7). It does not
leave scene 6 by any script LOAD/RELOAD. Its exact function (a native
scene change is not indicated, but was not disassembled) is the one
loose end in this census — see §5.

### 1.3 LOAD scene 6 (internal, for completeness)

One per room except 6/3: 6/1 `0x080b2229`, 6/2 `0x080b292c`,
6/4 `0x080b38c9`, 6/5 `0x080b40dc`, 6/6 `0x080b4ce4`, 6/7 `0x080b6ba0`,
6/8 `0x080b8708`, 6/9 `0x080b9303`, 6/10 `0x080bbe51`, 6/11 `0x080bc91e`,
6/12 `0x080bd4a4`, 6/13 `0x080be9d0`, 6/14 `0x080c00bc`, 6/15 `0x080c14c1`,
6/16 `0x080c23e8`, 6/17 `0x080c2c99`, 6/18 `0x080c41d6`, 6/19 `0x080c5d0b`.
All are exit-menu item 1 (VAR96==1) → 6/0 router → RELOAD VAR15's room.

### 1.4 Reachability method

Corrected DFS (JNE-aware, follow CALLs) from all 20 entries
(6/0 `0x080b1dac` … 6/19 `0x080c5c30`). Every in-range LOAD/RELOAD is
graph-reached from its own room's entry **except** LOAD scene 0
`0x080b1e18` (fall-through only — see §3.7). The DFS union contains
exactly one out-of-range LOAD/RELOAD: shared LOAD scene 10 `0x080dc4e3`
(L25). The doorway helper `0x084a9fcc` (8 cmds, ends RET) contains no
LOAD/RELOAD.

## 2. RELOAD census (op `0x0d`) — no RELOAD-out

All 66 RELOADs in scene-6 code have operands 1–19 (histogram: 1:2, 2:2,
3:3, 4:2, 5:2, 6:2, 7:2, 8:4, 9:9, 10:4, 11:7, 12:4, 13:4, 14:3, 15:2,
16:4, 17:3, 18:3, 19:4). **Zero have a target outside 6/0–6/19.**

Why no RELOAD can leave scene 6: RELOAD reloads subscene N of the
*current* scene (handler `0x08001dbc` reads the scene byte at
`0x03002c48`). The scene byte is written only by LOAD, which is
terminal — no RELOAD executes after a LOAD in the same flow except
LOAD scene 6 → 6/0 router → RELOAD, which stays in scene 6. No script
op writes the scene byte directly. The DFS union over all scene-6
entries contains no out-of-range RELOAD at all (including shared
callees: award handler, cutscene `0x080dc4a1`, doorway helper).

Full table (address, room, target): 6/0 router RELOADs
`0x080b1e74`→1, `0x080b1e76`→2, `0x080b1e78`→3, `0x080b1e7a`→4,
`0x080b1e7c`→5, `0x080b1e7e`→6, `0x080b1e80`→7, `0x080b1e82`→8,
`0x080b1e84`→9, `0x080b1e86`→10, `0x080b1e88`→9, `0x080b1e8a`→12,
`0x080b1e8c`→13, `0x080b1e8e`→14, `0x080b1e90`→15, `0x080b1e92`→16,
`0x080b1e94`→17, `0x080b1e96`→18, `0x080b1e98`→19 (19 RELOADs; the
SWITCH n=19 covers rooms 1–19, with 9 listed twice and 11 missing —
the router never dispatches to 6/11 directly). Other rooms:
6/1 `0x080b254d`→8; 6/2 `0x080b2d41`→8; 6/3 `0x080b3646`→9,
`0x080b36a4`→9; 6/4 `0x080b3c11`→10; 6/5 `0x080b4325`→10;
6/6 `0x080b4eb8`→13; 6/7 `0x080b6f9a`→11, `0x080b75cc`→11,
`0x080b8231`→11, `0x080b8356`→11; 6/8 `0x080b8a2c`→1, `0x080b8a49`→2,
`0x080b8a58`→9; 6/9 `0x080b93e7`→8, `0x080b9402`→10, `0x080b9433`→13,
`0x080b98f3`→3, `0x080b9f47`→3; 6/10 `0x080bc059`→4, `0x080bc084`→5,
`0x080bc0a8`→9; 6/11 `0x080bccbb`→7, `0x080bccce`→12, `0x080bcce1`→14; 6/12 `0x080bd9a7`→11,
`0x080bd9b6`→13, `0x080bd9c9`→16, `0x080be247`→9, `0x080be2ba`→11;
6/13 `0x080be93c`→9, `0x080bec5d`→9, `0x080bec6c`→12, `0x080bec78`→6;
6/14 `0x080c04e2`→11, `0x080c0507`→18; 6/15 `0x080c17ad`→16;
6/16 `0x080c25b7`→12, `0x080c25ce`→17; 6/17 `0x080c2f66`→16,
`0x080c2f7d`→19, `0x080c305b`→15; 6/18 `0x080c45a0`→14, `0x080c45b7`→19,
`0x080c5274`→19; 6/19 `0x080c5fbe`→17, `0x080c5fd1`→18.
(6/11: `0x080bccbb`→7, `0x080bcce1`→14, `0x080bccce`→12.)

## 3. Per-candidate gate analysis

Reverse-BFS shortest paths (entry → LOAD) were computed for every
non-exit-menu LOAD-out; the exit-menu LOADs were verified structurally
(§1.2).

### 3.1 Shared cutscene → world map (L25, `0x080dc4e3`)

6/19 entry `0x080c5c30` → CALLs → NATIVE JNE `0x080c5c3a`
(word var 14 != 20 → main loop `0x080c5c7d`) → fall-through cutscene
(`SETWORDVAR var42/43=24`, `CALL 0x084ac1c0`, `JMP 0x080dc4a1`) →
`SETVAR var15=12; LOAD scene 10` at `0x080dc4e3`. Gate: loves == 20
exactly. Unreachable from sandy-41 (max 18 new loves). Confirmed in
`loves20_2026-11-07.md`; re-verified here.

### 3.2 Digdig → world map (L13, `0x080bd994`)

6/12 main loop → tile SWITCH n=18 (`0x080bd431`) target[0] (SEL=1) →
`0x080bd934` → 4-item menu → item 4 → `SETWORDVAR var34=184/35=72`,
`CALL 0x084ae77c`, `SETVAR var177=0`, `CALL 0x080be816`,
`LOAD scene 10`. No in-handler gate (the menu item is the gate).
**Trigger does not exist:** 6/12 attr maps (op-`0x35` blobs
`0x083a9884` / `0x083a9a80`, 3648B) contain selectors {2,3,4,10} only
(+15/16 in the VAR181==12 variant) — no sel-1 tile; 6/12 reclist
(pointer table `0x080e30c0` → array `0x080e3040` + continuation) has
NPC SELs {5,7,9,12,13,16,17,18} — no sel-1 NPC. Dead, as previously
reported; independently re-confirmed here.

### 3.3 Bluhoo → Sunny Peak (L22, `0x080c3426`)

6/17 main loop → tile SWITCH n=12 target[11] (SEL=12) → `0x080c2e4d`
→ 6-item menu `[1,2,3,4,45,0]` → item 5 Bluhoo (`0x080c32e4`,
`SETVAR var201=8`) → Yep/No menu `[7,8]` → Yep (`0x080c3362`) →
`FLAG690=1` (`0x080c3414`), `SETVAR var15=5` (`0x080c3422`),
`LOAD scene 2`. Trigger: SEL=12 NPC ent 16 at tile (18,22), placed
only when VAR201==7; VAR201==7 needs FLAG423 (Sunny Peak 2/5,
`0x0805c572`) — circular, since FLAG423 is only obtainable from Sunny
Peak. Bluhoo itself (word 45, FLAG115) is learned. Real but circular.

### 3.4 Spat Tower (L21, `0x080b5290`)

6/6 main loop → tile SWITCH target (SEL=3) → 5-item menu
`[1,2,3,4,61]` → item 1 → `CALL 0x080be412` → `SEL=VAR140` →
SWITCH n=6 target[4] (VAR140==5) → `0x080b50ea` →
`BRFLAG flag422 sense=1 → 0x080b5163` → `BR var19==3 → 0x080b52a6`
(skip) → Yep/No menu → Yep (`0x080b5191`) → cutscene →
`SETVAR var140=6`, `FLAG421=0`, `SETVAR var108=7`, `SETVAR var15=1`,
`LOAD scene 7`. Gates: VAR140==5 (needs the Bog award chain:
VAR140==3, FLAG173==1, Ta-Dah known FLAG120==1, VAR19≠3), FLAG422==1
(set only in Spat 7/1 — the exit is a *return* shortcut, not first
entry), VAR19≠3. Blocked in this save: FLAG120=0, FLAG173=0, Ta-Dah
window closed (VAR130=10).

### 3.5 NEW — 6/15 SEL=2 → Boutique (L23, `0x080c16bb`)

Reverse-BFS from 6/15 entry `0x080c1430` (16 cmds, no gates):

```
0x080c1430 CALL 0x080c1ce6; CALL 0x080c1d2b
0x080c143a OP05; 0x080c143b PLAYERLOOP; 0x080c143c OP41
0x080c1444 BR var96==0 -> 0x080c1469
0x080c1469 SWITCH n=10 target[1] (SEL=2) -> 0x080c1697
0x080c1697 CALL 0x084aba08; SETWORDVAR var34=136, var35=32
0x080c16a9 CALL 0x084aa220; CALL 0x080c1ba4
0x080c16b3 SETVAR var127=6; 0x080c16b7 SETVAR var15=1
0x080c16bb LOAD scene 9        (bytes 0e 09)
```

**Trigger exists.** 6/15's attr map is installed on entry by op `0x07`
at `0x080c1fd0` (in installer `0x080c1f9f`, reached by fall-through
from the entry setup chain; both JNE branches converge on the install):
blob `0x083b93e4`, 4608B, selectors = **Tile-B sel-2 only, 5 tiles at
row 5, cols 17–21**. No sel-2 NPC in the 6/15 reclist (pointer table
`0x080c2300` → array `0x080c2230`: NPC SELs {5,6,7,8,9,10}), so the
trigger is purely the tile. Tile-B selectors fire on A-press while
facing the tile (cf. 6/13 selB=5, 6/17 sel-2/sel-3 exits); by analogy
with other Tile-B row strips, the most likely pin is **feet row 4
facing south, cols 17–21** (east/west alternatives if that fails —
exact feet cell needs one live pin test). No flag/var/word gate sits
between the tile SWITCH and the LOAD.

**Getting into 6/15** is the problem. RELOAD 15 sites: `0x080c305b`
(6/17 SEL=4 Entry-card menu item 5 — see below) and the 6/0 router
(RELOAD 15, via LOAD scene 6 with VAR15=15 — i.e. exit-menu fast
travel, dead, or the router menu, §3.7). The Entry-card route needs
word 40, and learning word 40 needs word 50 — see §3.8.

**Correction of prior attribution.** The three `[1,2,3,4,40,0]`
Entry-card menus in scene 6 do **not** lead to this LOAD. Their item-5
targets: 6/12 menu (`0x080be24e`) item 5 → `0x080be277` (spawn
`var34=24/35=112`, `BR var19==3`, no LOAD); 6/15 menu (`0x080c166e`)
item 5 → `0x080c1771` (spawn `var34=32/35=80`, `BR var19==3`, no LOAD);
6/17 menu (`0x080c2dc7`) item 5 → `0x080c3014` → `FLAG690=1`,
`SETVAR var182=17`, **RELOAD 15** (`0x080c305b`). The `0x080c16bb`
LOAD is reached only through the 6/15 tile SWITCH.

### 3.6 6/19 SEL=11 → Boutique (L24, `0x080c60e7`)

6/19 main loop → tile SWITCH n=13 (`0x080c5cac`) target[10] (SEL=11)
→ `0x080c5e41` → 4-item menu → item 4 → `0x080c60b7` →
`BR var19==3 → 0x080c60e9` (skip) → spawn `var34=232/35=200`,
`SETVAR var33=5`, `LOAD scene 9`. Gate in-handler: VAR19≠3 only
(live VAR19=0 passes). **Trigger does not exist:** 6/19 attr map
(op `0x07` at `0x080c68b0`, blob `0x083c8764`, 4608B) has only Tile-B
sel-2 (row 46) and sel-3 (col 46, rows 10–35) — no sel-11 tile; 6/19
reclist (pointer table `0x080c6c00` → array `0x080c6af0`) has NPC SELs
{10,12,8,9,4,5,6,7} — no sel-11 NPC. Dead. (This confirms
`loves20_2026-11-07.md` §8.4 from the ROM map rather than live attr.)

### 3.7 NEW — LOAD scene 0 → world map via the scene-0 stub (L1, `0x080b1e18`)

6/0 router entry `0x080b1dac`: `FLAG16=1`, `VAR40=0`,
`BR var15>=1 → 0x080b1e1a` (dispatch), `BRFLAG flag2 sense=0 →
0x080b1e1a` (skip menu if FLAG2==0). If VAR15==0 **and** FLAG2==1,
the 6-item menu `[162..167]` is shown (`0x080b1dee`, SWITCH n=6 →
RELOAD 12/1/5/9/14/15). Cancelling it (SEL=0) falls through past the
SWITCH table (`0x080b1df8`+26 = `0x080b1e12`) through three small ops
(`0x16`, `0x17`, `0x17`) to **`LOAD scene 0` at `0x080b1e18`**
(bytes `0e 00`). Scene 0's table is at `0x08466970` (scene 8 aliases
it); subscene 0/0 entry is `0x0804d420`: `SETVAR var15=1;
LOAD scene 10` (`0x0804d424`) → world map.

Why it does not help the current save: (a) the router menu is shown
only on scene-6 entry with VAR15==0 and FLAG2==1. FLAG2 has **zero
script writers ROM-wide** (no op `0x46` flag2) — its value is set
natively if at all, and is unknown for this save. VAR15 on entry:
the world-map dispatch (`0x080cffa5`, SEL=VAR108 cursor) cursor 6 →
`LOAD scene 6` at `0x080d0039` sets **no** VAR15 (only spawn
`var34/35` + `CALL 0x080d004c`), so VAR15 is whatever stale value it
had — the router itself clears it (`SETVAR var15=0` at `0x080b1e1d`)
on every entry, so after any in-Woods stay VAR15 is 0 unless a room
handler set it. (b) The only in-scene route back to the router is
exit-menu item 1, which needs the dead exit menu. So L1 is reachable
in practice only when *entering* Wild Woods from the world map with
VAR15==0 and FLAG2==1 — circular for a player already stuck inside.
Also note the router's SEL=0 dispatch fall-through (`0x080b1e6f`
`JMP 0x080b1e8a`) means VAR15==0 + FLAG2==0 enters 6/12 (the default
hub room), not the menu.

### 3.8 The word-40 chain (gate for the 6/15 exit)

Word 40 is **Clingie** (flag 110 = 40+0x46; `words.json`:
`{id:40, name:'Clingie', meaning:'Hang', flag_id_int:110}`).
Word 50 is **Ta-Dah** (flag 120; `{id:50, name:'Ta-Dah',
meaning:'Show', flag_id_int:120}`).

- Clingie lesson: subroutine `0x080be425` (6/12 code):
  `BRFLAG flag110 sense=1 → RET` (skip if known), else `FLAG233=1`,
  `FLAG234=1`, `SETVAR var118=40` (pending-word tail →
  `Ham_ApplyPendingLearnedWord` sets FLAG110). Sole caller:
  `0x080bde3b`, in the 6/12 SEL=5 cutscene fragment. Reverse-BFS from
  6/12 entry: main loop → tile SWITCH target[4] (SEL=5) → `0x080bdab5`
  → 8-item menu `[1,2,3,4,19,0,50,0]` → **item 7 (word 50, Ta-Dah)**
  → `0x080bdc44` → `BRFLAG flag201 sense=1 → 0x080bdc86` (if
  FLAG201==0, a TEXT + return instead) → long cutscene
  (`FLAG201=0` at `0x080bdd1b`, i.e. one-shot) → `CALL 0x080be425`.
- SEL=5 trigger exists: 6/12 NPC ent 16, sel=5 (`0x080e3070`:
  a=0 circle test, b=0 A-press required, c=16, d=16, ex=40, ey=0).
- FLAG201: sole setter `0x0805c2ea` (Sunny Peak, gated FLAG426==0);
  sole clearer `0x080bdd1b` (this cutscene). Likely 1 in the current
  save (set during Sunny Peak; the cutscene never fired, since Clingie
  is unlearned) — but that is a live value, not proven here.
- **Ta-Dah is the binding constraint.** Its only lesson site found is
  `SETVAR var118=50` at `0x0808581f` (Sandy Bay code, gated
  `FLAG120==0`), i.e. in Sandy Bay — unreachable from Wild Woods.
  FLAG120==0 and VAR130=10 (past the Ta-Dah window) in this save.
  So: no Ta-Dah → menu item 7 unselectable ("?") → no Clingie →
  no RELOAD 15 → no 6/15 SEL=2 → no Boutique. In a playthrough where
  Ta-Dah was learned before Wild Woods, the whole chain opens.

## 4. What this changes vs. prior reports

- `loves20_2026-11-07.md` §8.1 ("No Wild Woods room has a direct
  world-map exit" / "the only non-menu LOAD scene 10 is the 6/19
  cutscene"): now incomplete — LOAD scene 0 (§3.7) is a second script
  path to the world map, and the exit menu is a 9-item travel menu, not
  a 4-item menu.
- `loves20_2026-11-07.md` §8.4 ("Boutique dead on every route"):
  now incomplete — 6/15 SEL=2 → LOAD scene 9 is a live Boutique route
  (§3.5), gated on Clingie ← Ta-Dah. The 6/19 SEL=11 and Entry-card
  claims in that section stand (re-confirmed here, §3.6, §3.5).
- `wild_static_2026-11-05.md` ("exit-menu item 2 → Boutique"):
  not supported as a script exit — item 7 of the 9-item menu calls
  `0x0804e2fc`, which contains no LOAD/RELOAD and returns to the main
  loop (§1.2, §5).
- The "6/15 is isolated" framing is now precise: 6/15 is reachable
  via RELOAD 15 (Entry-card menu, needs Clingie) or via the router
  fast-travel/menu (needs the exit menu or a world-map entry). It has
  a tile exit to the Boutique that no prior trace listed.

## 5. Open items / unknowns (do not guess)

1. **Boutique (scene 9) exit to the world map — unverified.** The
   6/15→Boutique route is only useful if scene 9 can reach the world
   map. Scene 9 was out of scope for this census. Needs a scene-9
   LOAD/RELOAD trace or a live test.
2. **Exit-menu item 7 (`CALL 0x0804e2fc`).** No script LOAD/RELOAD in
   its 342-cmd DFS; it returns to the main loop. Its exact function
   was not determined (native-heavy). A native scene change is not
   indicated (both known Boutique warps are plain LOAD 9), but ruling
   it out completely needs Thumb disassembly of natives `0x08011ae5` /
   `0x08011b25` / `0x08011b21` / `0x080498c1`.
3. **FLAG2 live value.** No script writer exists; if it is 1 in the
   current save, the router menu (and hence LOAD scene 0) is one
   world-map entry away. One live flag read would settle it.
4. **6/15 SEL=2 exact pin.** Tile-B row 5, cols 17–21, in
   `0x083b93e4`. Most likely feet row 4 facing south; east/west
   facing is possible (Tile-B facing offsets differ by direction in
   prior reports). One live pin test.
5. **FLAG201 live value** (likely 1, unproven statically) — matters
   only if Ta-Dah is ever learned; the Ta-Dah gate dominates.
6. LOAD scene 6 sites `0x080cc29d` / `0x080df9fa` sit in
   `SETVAR var15=N; LOAD scene N` table-like sequences and are not
   reachable from any scene-6 entry; not pursued further.

## Appendix — probe files

- `wxlr_a.py` — raw census: all op `0x0d`/`0x0e` in
  `[0x080b1dac, 0x080c6c68)`. 42 LOADs, 66 RELOADs; histograms.
- `wxlr_b.py` — DFS (stock successors) per 6/x entry; room mapping.
- `wxlr_c.py` — debug of the 6/13 / 6/19 / 6/0 DFS gaps.
- `wxlr_d.py` — NATIVE JNE extra-byte layout; XREFs to key blocks.
- `wxlr_e.py` — **corrected DFS** (JNE target at `a+10`); all
  LOAD/RELOAD in the visited union, in-range and shared.
- `wxlr_f.py` — exit-menu SWITCH n=4 per room; `CALL 0x0804e2fc`
  sites; scene-table pointer search.
- `wxlr_g.py` — DFS from `0x0804e2fc` and `0x080b1f24`; SWITCH→LOAD
  mapping; LOAD9 block decodes; Bluhoo chain.
- `wxlr_h.py` — reverse-BFS entry→LOAD for Bluhoo, Spat, Digdig,
  6/15 LOAD9, 6/19 LOAD9, shared cutscene LOAD10, exit-menu LOAD10s;
  `0x080b1ea2` menu decode; XREFs to the 6/15 LOAD9 block.
- `wxlr_i.py` — reclist dumps (first pass — misread pointer tables
  as records; corrected in `wxlr_j.py`); op-`0x35` census;
  Entry-card menu list.
- `wxlr_j.py` — pointer-table reclists for 6/15, 6/19; attr-blob
  census from op-`0x35` srcs; Entry-card item-5 targets.
- `wxlr_k.py` — 6/15 entry callees; op-`0x35` dst table; LZ77 scan
  `[0x083b3000, 0x083c8000)`.
- `wxlr_l.py` — extended LZ77 scan + op-`0x35` referrers; 6/15
  installer DFS.
- `wxlr_m.py` — scene-6 subscene table at `0x084670a0` (16B entries);
  scene tables at `0x08466944` / `0x08467100`.
- `wxlr_n.py` — **op-`0x07` attr-map census** (the 6/15, 6/16, 6/17,
  6/19 maps, incl. 6/15 sel-2 tiles and 6/19 no-sel-11 proof).
- `wxlr_o.py` — scene-0 table `0x08466970` + stub DFS; 6/0
  fall-through bytes; `0x080b1ea2` SWITCH n=9 targets; XREFs to the
  6/15 installer.
- `wxlr_p.py` — FLAG2 census (0 writers); `SETVAR var15=0` sites;
  LOAD scene 6 ROM-wide; world-map dispatch decode; SWITCH n=19
  fall-through.
- Word-40/word-50/FLAG201 checks: inline `python3 -c` runs against
  `g11_lib` (no probe file saved) — FLAG110 writers (none), FLAG110
  readers (`0x080bd6bb`, `0x080be425` region), `SETVAR var118=40`
  (`0x080be43f`, sole site), `SETVAR var118=50` (`0x0808581f`, sole
  site), FLAG201 writers (`0x0805c2ea`=1, `0x080bdd1b`=0), sole caller
  of `0x080be425` (`0x080bde3b`), 6/12 reclist pointer-table dump
  (sel-5 NPC ent 16 at `0x080e3070`), word names from
  `HamHamPelago/Archipelago/worlds/hamham_heartbreak/data/words.json`
  (40=Clingie, 50=Ta-Dah).

## Key addresses (quick reference)

| Item | Address |
|---|---|
| Scene-6 code range | `0x080b1dac`–`0x080c6c68` |
| 6/0 router entry / menu / LOAD 0 | `0x080b1dac` / `0x080b1dee` / `0x080b1e18` |
| Scene-0 stub (→ world map) | `0x0804d420`: `SETVAR var15=1`, `LOAD scene 10` at `0x0804d424` |
| Exit-menu routine | `0x080b1ea2` (MENU 9 items, SWITCH n=9 at `0x080b1eb1`) |
| 6/15 LOAD scene 9 | `0x080c16bb` (handler `0x080c1697`, tile SWITCH `0x080c1469`) |
| 6/15 attr map (op `0x07`) | install `0x080c1fd0`, blob `0x083b93e4` (Tile-B sel-2 row 5 cols 17–21) |
| 6/19 LOAD scene 9 | `0x080c60e7` (handler `0x080c5e41`, map blob `0x083c8764`: no sel-11) |
| 6/17 Bluhoo LOAD scene 2 | `0x080c3426` |
| 6/6 Spat LOAD scene 7 | `0x080b5290` |
| 6/12 Digdig LOAD scene 10 | `0x080bd994` |
| Shared cutscene LOAD scene 10 | `0x080dc4e3` (cutscene `0x080dc4a1`, gate loves==20) |
| World-map dispatch | `0x080cffa5` (cursor 6 → LOAD scene 6 at `0x080d0039`, no VAR15 set) |
| Clingie (word 40) lesson | `0x080be425` (sole caller `0x080bde3b`; 6/12 SEL=5 NPC ent 16) |
| Ta-Dah (word 50) lesson | `0x0808581f` (Sandy Bay; gated FLAG120==0) |
| FLAG201 set / clear | `0x0805c2ea` =1 (Sunny) / `0x080bdd1b` =0 |
| Subscene table (scene 6) | `0x084670a0` (16B entries; 6/15 p2 `0x084a7118` = callback list) |
| JNE native | `0x08020769`; target at `a+10` |
