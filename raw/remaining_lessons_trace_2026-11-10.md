# Remaining word lessons — static trace (2026-11-11)

Static trace only (hamtools `g11_lib`: linear decode / BFS / whole-ROM
censuses / SWITCH tables). No emulator, no ROM/repo writes. Conventions as in
`boo_lessons_thump_hamspar_trace_2026-11-10.md`: menu init retains original
one-based item positions when filtering; SWITCH indexes table[SEL−1]; a pick
is addressed by the item's **original** position, but the live Down-count uses
the **displayed** row. RELOAD n = room n. All four lesson fragments are gated
ONLY on their own learn flag (BRFLAG → RET if set) — confirmed.

## Verdicts (one line per lesson)

- **Luck-E (word 24, FLAG94) — Fun Land 3/14, ENTRY cutscene.** Enter 3/14
  from 3/15 with var40==15 AND var147==6 → lesson fires on entry. Chain:
  3/18 SEL-7 (FLAG368 arm, Hamteam pick → var147=4) → 3/14 SEL-8 item 1 →
  No-P → 3/15 menu chain (Gossip-P → Koochi-Q → Smoochie → var147=6) →
  auto-RELOAD 14 → 3/14 entry lesson. Route from 5/11: world map → cursor 3
  → 3/2 → 3/7 → 3/9 → 3/12 → 3/14 → 3/18 → 3/14 → 3/15 → 3/14.
- **Might-T (word 39, FLAG109) — Wild Woods 6/18, ENTRY cutscene.**
  Enter 6/18 with var198==4 → cutscene → lesson → award tail auto-RELOADs
  to 6/19. var198 becomes 4 in 6/11 (fragment 0x080bcfb6+, BR var19==3 →
  SETVAR var198=4 @0x080bd040); var19=3 (+var198=3) is set in 6/18 itself
  (SEL-7 talk area, @0x080c4c6f). Route from 5/11: world map → cursor 6 →
  6/12 → 6/11 → 6/14 → 6/18 (first visit, SEL-7 talk) → 6/11 (var198=4) →
  6/18 (lesson).
- **Hampact (word 43, FLAG113) — Wild Woods 6/19, SEL-12 menu pick.**
  6/19 SEL-12 → 6-item menu (needs var201>=2; arm with item 1 Hamha) →
  item 5 Bizzaroo → lesson, provided var109<3 at the pick (and var109<4 to
  reach that menu at all). **Live var109 read is decisive: var109==4 blocks
  Hampact in this lineage.** Route: same Wild Woods chain as Might-T; the
  Might-T award tail auto-RELOADs into 6/19.
- **Tinglie (word 78, FLAG148) — Sandy Bay 4/1, SEL-9 (or SEL-7) item 1.**
  4/1 SEL-9 → menu → item 1 Hamha → lesson, provided var130 ∉ {7,9,10,11}
  and var133 != 2. Route from 5/11: world map → cursor 4 → 4/1 (entry room).

Suggested order: **Tinglie → Luck-E → Might-T + Hampact** (Tinglie is one
menu pick in the entry room; Luck-E is the longest chain; the Wild Woods pair
is done together, Might-T's award tail delivering the player into 6/19).

## Pre-read checklist (read live BEFORE starting; values decide the route)

| Var | Addr | Decides |
|---|---|---|
| VAR147 | 0x02003A23 | Luck-E staging: 4 → go straight to 3/15; 3 → start at 3/18 arm; 6 → go straight to 3/14 (from 3/15 only); 5 → re-arm needed (see §1) |
| VAR198 | 0x02003A56 | Might-T staging: 4 → enter 6/18 now; 3 → go to 6/11 for the var198=4 step; ≤2 → 6/18 SEL-7 talk first; 7 → unknown, report live |
| VAR19 | 0x020039A3 | Might-T staging: must be 3 for the 6/11 var198=4 fragment |
| VAR109 | 0x020039FD | Hampact: 4 = BLOCKED in this lineage (no decreaser); 1/2 = reachable; 0 = reachable |
| VAR201 | 0x02003A59 | Hampact: ≥2 → 6-item menu at once; <2 → arm with SEL-12 item 1 first |
| VAR130 | 0x02003A12 | Tinglie: must be ∉ {7,9,10,11} |
| VAR133 | 0x02003A15 | Tinglie: must be != 2 |
| FLAG94/109/113/148 | — | all must be 0 (lessons unlearned); learned_count must be 80 |

Byte-var addresses: VARn = 0x02003990 + n. (VAR147 = base+147 = 0x02003A23;
VAR198 = base+198 = 0x02003A56; VAR19 = base+19; VAR109 = base+109;
VAR201 = base+201; VAR130 = base+130; VAR133 = base+133.)

---

## 1. Luck-E (word 24, learn flag 94) — Fun Land 3/14

### Lesson fragment (0x0807eacd) — gate is ONLY FLAG94
```
BRFLAG flag94 sense=1 → RET
CALL 0x084aadf7; SETVAR var41=0; FLAG233=1; SETVAR var118=24
CALL 0x080d01c4; …; TEXT 0x0846c67d; RET
```
Sole caller: CALL at 0x0807e75b, inside the **3/14 ENTRY cutscene chain**
(0x0807e32d). It is NOT the selector-9 award — the funland report's
"award → Luck-E lesson" claim is misleading; the only u32 ref to the lesson
chain entry 0x0807e701 is the BR operand at 0x0807e640.

### Entry gates (BOTH required on 3/14 entry)
Entry chain (0x0807e32d):
```
BR var40==15 → 0x0807e33c        (else SETVAR var40=14 + RET: cutscene skipped)
SETVAR var40=14
BR var147==5 → 0x0807e443
BR var147==6 → 0x0807e443
… BR var147==6 → 0x0807e701 (lesson chain) @0x0807e63a
    else tail: SETVAR var147=3 + RET (no lesson)
```
- **var40==15 means "came from 3/15"**: each room stamps var40 to its own
  subscene on entry (3/13→13 @0x0807dc46, 3/14→14 @0x0807e337/0x0807e33c,
  3/15→15 @0x0807fa93); the 3/14 entry reads var40 BEFORE stamping it to 14.
- **var147==5 at entry does NOT work** (proven by BFS: the cutscene flow from
  0x0807e443 visits 941 nodes and never reaches var147=6 @0x0807f9af; the
  shared CALLs 0x084ac99a/0x084acb3c/0x084acbb5 don't set it). A var147==5
  entry ends with var147=3 — the chain must be re-staged from 3/18.
- Lesson tail: SETVAR var147=7 @0x0807e7b4.

### var147 progression (whole-ROM census)
=1 @0x0807dd51 (first 3/14 entry: `BR var147==0 → SETVAR var147=1`);
=2 @0x0807e161 (3/14, couple-7 quest: sets var169=1, var144=1);
=3 @0x0807e6f2 (3/14 entry tail) and @0x080817f7 (3/17 couple-7 award path);
=4 @0x08082ffc (3/17, not reachable from 3/17 entry BFS) and @0x080832ba (3/18);
=5 @0x0807f9b8 (3/15 menu); =6 @0x0807f9af (3/15 menu);
=7 @0x0807e7b4 (Luck-E lesson tail).

### Stage 1 — var147=4 via 3/18 SEL-7 (two-step arm)
3/18 main loop: PLAYERLOOP, OP41, `BR var96==0 → SWITCH n=10`.
SEL-7 = target[6] 0x08083195:
```
BRFLAG flag368 sense=1 → 0x08031c3   (6-item menu [1,2,3,4,15,0], Hamteam item 5)
else 4-item menu [1,2,3,4] → item 1 (Hamha) → FLAG368=1 @0x08083203
```
FLAG368's sole set site ROM-wide is 0x08083203. **Two-step arm:** talk to the
3/18 SEL-7 NPC → 4-item menu → item 1 Hamha → FLAG368=1 → talk again →
6-item menu → **item 5 (Hamteam, word 15) → SETVAR var147=4** @0x080832ba.
Hamteam is learned in this lineage. Displayed menu on 2nd talk:
[Hamha, Hif-hif, Tack-Q, Digdig, Hamteam] — Hamteam is displayed row 5
(Down ×4, X). 3/18 SEL-7 tile/NPC: **not pinned statically — verify live via
pos_overlay** (stand on the SEL-7 tile / face the NPC, X-press).

### Stage 2 — 3/14 → 3/15 via SEL-8 item 1 (needs var147>=3)
3/14 main loop at 0x0807dc99, SWITCH n=9. Direction-held exits (NATIVE
0x080498f5 poll + live button flags 10–13): flag13 → RELOAD 16 @0x0807df6f;
flag11 → RELOAD 12 @0x0807df9e; **flag10 → RELOAD 18 @0x0807dfcd**.
SEL-8 handler (0x0807e05b):
```
BR var147>=3 → 0x0807e093   (6-item menu [1,2,3,4,72,0], Gasp-P item 5)
else 4-item menu [1,2,3,4]
both share item-1 target 0x0807e8a5 → BR var147>=3 → 0x0807e8c7
  → Yep/No menu [7,8] → item 2 (No-P) → JMP 0x0807df34 → RELOAD 15
```
If var147<3, SEL-8 item 1 instead goes to the selector-9 award subroutine
(0x0807ea60 → CALL 0x0807f305, CALL 0x0807f3b2, JMP loop) — no lesson, no
RELOAD 15. (Also a cutscene path via 0x0807e323, gated on var465==2 —
var465 has NO SETVAR writers ROM-wide, native-set, meaning unpinned.)
3/14 has NO NPC records (RECORDS coll=0x201e2d0 recl_src=0x0) — all SELs are
tile-based. The 3/14 attr blob is a 256-row map (blob 0x083015a8, OP06 at
0x0807dd7e); SEL-8 ACTION (0x0408) cells in the rows 0–47 window:
(24,44), (24,46), (26,47), (27,24), (28,17), (36,8), (36,25), (44,2),
(45,11), (46,3), (47,26) — **candidates only; verify live via pos_overlay**
(the 3/14→3/16 exit pin (24,35)+Down is proven, so the live window is
rows 0–47; which 0x0408 cell is the SEL-8 tile is not determinable from the
blob alone). The 3/14→3/18 hop is the flag10 direction-held exit: the other
proven exit on row 24 is (24,35)+Down → 3/16 (flag13); **(24,20) is the
candidate tile for the flag10/flag11 exits — hypothesis, verify live**
(try direction-holds on (24,20) and (24,35); RELOAD 18 = flag10).

### Stage 3 — 3/15 menu chain → var147=6 (one shot per visit)
3/15 entry (chain at 0x0807f7ac): `BR var147==4 → 0x0807f7f0` →
`BR var162>=2 → 0x0807f808`; the var162<2 fall-through **sets var162=2**
@0x0807f7fa, CALLs 0x0807faa5, and joins at 0x0807f80d — **var162 is NOT a
gate, it is auto-initialised to 2** (writers =2 @0x0807f7fa, =1 @0x0807f9d4,
both in 3/15 code). Entry (var147!=4) fall-through: var463 checks
(@0x0807f7b6/0x0807f7c0, SETVAR var463=1, CALL 0x0807fcc6, JMP 0x0807fa98).
From 0x0807f808: CALL 0x0807fab1, CALL 0x0807fabd, CALL 0x0807fac9, OP45, then:

**Menu 1 [5,6,12,10]** (Smoochie, Gossip-P, Hamlift, Lookie) @0x0807f81d,
SWITCH n=4 [0x0807f83e, 0x0807f852, 0x0807f857, 0x0807f86b]:
- item 1/3/4 → CALLs → JMP 0x0807f9b8 → **SETVAR var147=5**, FLAG369=1 →
  JMP 0x0807fa98 (RELOAD 14 — wrong outcome, see below).
- **item 2 (Gossip-P) → JMP 0x0807f87f → Menu 2.**

**Menu 2 [36,0,14,69,27,0]** (Zuzuzu, Mega-Q, Pakapaka, Koochi-Q),
SWITCH n=6 [0x0807f8c7, 0x0807f898, 0x0807f8e0, 0x0807f8f4, 0x0807f90d,
0x0807f898]: items 1/3/4 → var147=5; **item 5 (Koochi-Q, displayed row 4,
original position 5) → 0x0807f90d → Menu 3.**

**Menu 3 [46,29,0,5,31,0]** (Oopsie, Bye-Q, Smoochie, Hamspar),
SWITCH n=6 [0x0807f955, 0x0807f969, 0x0807f926, 0x0807f982, 0x0807f987,
0x0807f926]: items 1/2/5 → var147=5; **item 4 (Smoochie, displayed row 3,
original position 4) → 0x0807f982 → CALLs → SETVAR var147=6** @0x0807f9af.

All menu words are learned in this lineage, so the displayed rows hold.
Post-menu (both outcomes): JMP 0x0807fa98 → op 0x2, op 0x2, CALL 0x084a9fcc,
**RELOAD 14** @0x0807faa3 — the 3/15→3/14 return is AUTOMATIC after the menu,
no separate exit tile. **Only the exact chain M1-item2 → M2-item5 → M3-item4
yields var147=6**; any other pick yields var147=5 → 3/14 entry resets it to
3, and the chain must be re-staged from 3/18 (cheap retry: FLAG368 stays 1,
so the 6-item menu is available on the first 3/18 talk).

### Live recipe — Luck-E
1. Read VAR147 live. If 4, skip to step 4. If 6, skip to step 6 (must enter
   3/14 FROM 3/15 — do not walk into 3/14 from 3/12/3/16/3/18).
2. Reach 3/14 (world map cursor 3 → 3/2 → 3/7 pin (46,20) → 3/9 pin (25,1)
   → 3/12 pin (37,20)+hold Right → 3/14 pin (36,20)+Right; close any SEL-6
   menu with B first).
3. 3/14 → 3/18: direction-held exit, flag10 (candidate tile (24,20) —
   verify live). In 3/18, talk to SEL-7 NPC: menu → item 1 Hamha (FLAG368=1);
   talk again → menu → Down ×4 → Hamteam (item 5) → var147=4. SAVE.
4. 3/18 → 3/14: return trigger **not decoded** (3/18 main loop SWITCH n=10
   targets not scanned this session — open item; likely a direction-held
   exit by analogy). If no return is found, re-enter 3/14 from the world map
   (var147 stays 4 across rooms; only the 3/14 ENTRY with var147==5 resets it).
5. In 3/14, SEL-8 tile (verify live) → X → 6-item menu → item 1 Hamha →
   Yep/No menu → Down ×1 → item 2 No-P → RELOAD 15 → 3/15.
6. In 3/15, Menu 1 → Down ×1 → item 2 Gossip-P; Menu 2 → Down ×3 → item 5
   Koochi-Q (displayed row 4); Menu 3 → Down ×2 → item 4 Smoochie
   (displayed row 3). Then auto-RELOAD 14 → 3/14 entry → **Luck-E lesson**
   (FLAG94=1, learned_count 80→81). SAVE immediately.
   If a wrong pick is made (var147=5): the 3/14 entry resets var147 to 3 —
   redo from step 3 (FLAG368 persists, so one 3/18 talk suffices).

### 3/14 SEL→handler table (main loop 0x0807dc99, SWITCH n=9)
| SEL | Handler | Effect |
|---|---|---|
| 8 | 0x0807e05b | Menu (4- or 6-item); item 1 → Yep/No → No-P → RELOAD 15 (if var147>=3) |
| — (flag13 held) | 0x0807df6f | RELOAD 16 (proven pin (24,35)+Down) |
| — (flag11 held) | 0x0807df9e | RELOAD 12 |
| — (flag10 held) | 0x0807dfcd | RELOAD 18 |

---

## 2. Might-T (word 39, learn flag 109) — Wild Woods 6/18

### Lesson fragment (0x080c5655) — gate is ONLY FLAG109
```
BRFLAG flag109 sense=1 → RET; FLAG233=1; FLAG234=1; NATIVE 0x0804cef5
CALL 0x084aadf7; SETVAR var118=39; CALL 0x080d01c4; …; TEXT 0x0846c67d
FLAG233=0; RET
```
Sole caller: CALL at 0x080c5168, in the **6/18 ENTRY cutscene** (BFS from
6/18 entry 0x080c413c, 84 nodes).

### Entry cutscene (only entry gate is var198==4)
Entry → CALL 0x080c4420, CALL 0x080c4203 → **`BR var198==4 → 0x080c4f90`**
(cutscene → lesson); fall-through (var198!=4) → main loop (PLAYERLOOP, OP41,
`BR var96==0 → SWITCH n=11`, else SWITCH n=5).
Cutscene: CALL 0x08057240, NATIVE 0x08049649, `BR wordvar0<272 → 0x080c4fb7`
— **wordvar0 is NOT a lesson gate** (both branches converge at 0x080c4fb7;
the <272 branch only skips SETWORDVAR var38=280 + CALL 0x084ad02e, a
bonus/score branch). Then TEXT 0x0849e872 ("Monkey!!! Bog got…"),
SETVAR var19=1, FLAG197=0, … → **SETVAR var198=5** @0x080c5164 →
CALL 0x080c5655 (lesson) → award tail: NATIVE 0x0804c18d, FLAG234=1,
FLAG258=1, **SETVAR var121=18**, CALL 0x080d0fb0 (award routine),
TEXTs 0x0849e8ff ("True friendship spans all boundaries! Even species!"),
… → **SETVAR var198=6, SETVAR var175=5, FLAG696=1 → RELOAD 19** @0x080c5274
(6/18→6/19, automatic after the lesson).
This is the selector-18 award (Monkey + Bog friendship) — wild report §3.3:
entry gate BR var198==4, FLAG197=0, SETVAR var19=1, VAR79=18 @0x080c518b,
"Monkey sick after Spat's bees; Medicine Fruit cures him". Not one of AP's
12 couples; it increments loves via the shared award routine.

### var198 state machine (whole-ROM census + predecessor scans)
Writers: =1 @0x080ba0df; =2 @0x080c47a5 (6/18 SEL-6 area); =3 @0x080c4c7a
(6/18 SEL-7 area, see below); =4 @0x080bd040 (6/11 fragment, see below);
=5 @0x080c5164 (lesson tail); =6 @0x080c525b (award tail);
=7 @0x080c4436 (6/18 entry region — meaning unpinned, open item).
- **var198=3 (+var19=3):** fragment at 0x080c4c6f (6/18 SEL-7 area):
  `SETVAR var175=1; SETVAR var19=3; op 0x49; SETVAR var198=3;
  CALL 0x080c587d; op 0x3d; JMP 0x080c4c9c` — which joins the SEL-7 item-3
  "already progressed" dialogue at 0x080c4c89 (CALL 0x080c5625,
  TEXT 0x0849e52a, CALL 0x080c55b7, JMP 0x080c4150 loop). Its exact entry
  point (which SEL-7 pick first talks the Monkey) is **not yet pinned** —
  the SEL-7 item-3 handler (0x080c4a85) flows through TEXT 0x0849e538 +
  SETVAR var225=1, var226=1 and continues past the decoded window toward
  0x080c4c6f; the item-1/2/4 handlers all check `BR var19==3` and otherwise
  play TEXT 0x0849e528. **Live recipe: in 6/18, open the SEL-7 menu and work
  the picks (item 3 first) until VAR19 reads 3 and VAR198 reads 3.**
- **var198=4:** fragment at 0x080bcfb6+ (6/11 code): `CALL 0x080bd0f1;
  BR var96==1 → 0x080bd060 (main loop); BR var19==3 → 0x080bd036;
  … 0x080bd036: op 0x10; 0x080bd03c: FLAG197=1; SETVAR var198=4;
  CALL 0x084ab846; SETVAR var9=43; CALL 0x084b1c43; TEXT 0x0846c644;
  CALL 0x084ab863; op 0x19; 0x080bd060: op 0x3d; JMP 0x080bc894 (6/11 main
  loop)`. The fragment's own entry (6/11 entry chain vs a specific SEL
  handler) is **not yet pinned** — predecessor chain is a run of op 0x44
  animation commands. **Live recipe: enter 6/11 with VAR19==3 and read
  VAR198; if it is still 3, work the 6/11 SELs (SEL-11 menu first) until it
  flips to 4, then return to 6/18.**
- var19 writers (whole-ROM census): =1 @0x08061f75, =1 @0x080684db,
  =1 @0x080c5036, =2 @0x08063aad, **=3 @0x080c4c73** (only =3 site).

### 6/18 main-loop SWITCH n=11 (decoded this session)
| SEL | Target | Effect |
|---|---|---|
| 1 | 0x080c458b | FLAG696=1, CALLs, SETVAR var182=18, **RELOAD 14** @0x080c45a0 |
| 2 | 0x080c45a2 | FLAG696=1, CALLs, SETVAR var182=18, **RELOAD 19** @0x080c45b7 |
| 3 | 0x080c45b9 | SETVAR var181=19, CALL 0x080c587d, JMP loop (NPC dialogue) |
| 4 | 0x080c45ea | SETVAR var181=14, CALL 0x080c587d, JMP loop (NPC dialogue) |
| 5 | 0x080c46a3 | 4-item menu [1,2,3,4] |
| 6 | 0x080c4708 | `BR var198==6 → 0x080c4738`; 4-item menu [1,2,3,4] |
| 7 | 0x080c4980 | `BR var198==6 → 0x080c49ba; BR var198==7 → 0x080c49e0`; 4-item menu [1,2,3,4] — the Monkey/Bog NPC; its pick handlers check var19==3 (see §2 state machine) |
| 8 | 0x080c4e2e | 4-item menu [1,2,3,4] |
| 9 | 0x080c44f3 | 4-item menu [1,2,3,4] |
| 10 | 0x080c5276 | OP05 / NATIVE loop, `BR wordvar0==128` (minigame/sensor — not an exit) |
| 11 | 0x080c5310 | 4-item menu [1,2,3,4] |

SEL 1/2 handlers have no menu — they fire immediately, so they are AUTO
(walk-onto) or ACTION (X-press) exit tiles. **SEL-2 tile = the 6/18→6/19
walk; SEL-2/SEL-7 tile cells not pinned statically — verify live via
pos_overlay.** Note SEL 1 and SEL 2 both set var182=18 first.

### Live recipe — Might-T
1. Read VAR198 + VAR19 live. If VAR198==4 → skip to step 4.
2. If VAR198<=2: in 6/18, find the SEL-7 tile/NPC (verify live) → X →
   4-item menu → work the picks (item 3 first) until VAR19==3 and
   VAR198==3. (The SEL-7 menu items are the standard [Hamha, Hif-hif,
   Tack-Q, Digdig]; the talk progression is in the pick handlers.)
3. If VAR198==3: go to 6/11 (6/18 SEL 1 → RELOAD 14 → 6/14 → RELOAD 11 →
   6/11) and trigger the var198=4 fragment (enter 6/11 first and read
   VAR198; if still 3, work the 6/11 SELs, SEL-11 menu first). SAVE when
   VAR198==4.
4. Return to 6/18 (6/11 → RELOAD 14 → 6/14 → RELOAD 18 → 6/18). **Entry
   with var198==4 → cutscene → Might-T lesson** (FLAG109=1) → award tail →
   auto-RELOAD 19 → 6/19. SAVE immediately (the award tail lands in 6/19,
   Hampact's room — do not walk away before saving).

---

## 3. Hampact (word 43, learn flag 113) — Wild Woods 6/19

### Lesson fragment (0x080c6509) — gate is ONLY FLAG113
```
BRFLAG flag113 sense=1 → RET; CALL 0x084aadf7; NATIVE 0x0804cef5
FLAG233=1; SETVAR var118=43; CALL 0x080d01c4; FLAG234=1; CALL 0x080c65e5
FLAG233=0; …; TEXT 0x0846c67d; RET
```
Sole caller: CALL at 0x080c61d9, in the 6/19 SEL-12 handler.

### Trigger — 6/19 SEL-12 handler (main loop 0x080c5c7d, SWITCH n=13, SEL-12 = target[11] 0x080c5e8d)
```
SETVAR var18=16; CALL 0x084a9eee
BR var109>=4 → 0x080c5f2e   (8-item menu [1,2,3,4,81,0,77,0] — item 5 there
                             → 0x080c62c5, dialogue only, NO lesson)
fall-through (var109<4): NATIVE 0x08049761; SEL=VAR0; SWITCH n=4
  (all targets converge at 0x080c5ee5)
  BR var201>=2 → 0x0807fefe  (6-item menu [1,2,3,4,81,0], Bizzaroo item 5)
  else 4-item menu [1,2,3,4] (no item 5)
both menus share SWITCH n=6 @0x080c5f08, targets
  [0x080c610d, 0x080c613a, 0x080c614b, 0x080c6183, 0x080c6194, 0x080c5fd3]
item 5 (Bizzaroo, word 81) → 0x080c6194:
  CALL 0x084b0260, CALL 0x084ac917, CALL 0x084b42a1
  BR var109>=3 → 0x080c61e7 (TEXT 0x0849f166, no lesson — repeat/skip text)
  else SETVAR var109=3, TEXT 0x0849f01c, FLAG674=1, CALL 0x080c6509 (lesson),
  FLAG674=0, JMP 0x080c61f0 → loop
```
**Requirements: var109<4 (to reach the 6-item-menu path) AND var201>=2 (to
get the 6-item menu at all) AND Bizzaroo learned (YES in this lineage) AND
var109<3 at the pick AND FLAG113==0.** Two-step arm (same shape as Hamspar):
pick item 1 (Hamha) → target 0x080c610d sets **var201=2** → re-open the
SEL-12 menu → now the 6-item menu → item 5 Bizzaroo → lesson. Displayed
6-item menu: [Hamha, Hif-hif, Tack-Q, Digdig, Bizzaroo] — Bizzaroo is
displayed row 5 (Down ×4, X). 6/19 SEL-12 tile/NPC: **not pinned statically
(attr/reclist not yet run for 6/19; reclist at 0x080c6c00 per wild report) —
verify live via pos_overlay.**

### var109 — the decisive gate (Sunny 2/4 stage var; BFS from 2/4 entry 0x0805aa50)
0→1 on first 2/4 entry (`BR var109==0 → SETVAR var109=1` @0x0805ab19);
→2 via SEL-5 menu item 2 (@0x0805afa1, skipped if already 2);
→4 via SEL-7 cutscene (@0x0805ae41). Other writers: =6 @0x080b043,
=5 @0x080b99c (Wild 6/1/6/9 code), =3 lesson tail only.
**Live var109 MUST be read first — if var109==4, Hampact is BLOCKED in this
lineage** (no decreaser exists). If var109 ∈ {0,1,2}, the lesson is reachable.
var201 writers: =6 @0x080c2f14, =8 @0x080c32e4, =7 @0x080c35dc (6/16/6/17
area), =2 @0x080c611c/0x080c6165 (6/19 SEL-12 menu items 1/3), =5 @0x080c6382,
=3 @0x080c65bf, =1 @0x080c6a75. Likely 0 in this lineage (Wild Woods not yet
visited) — the arm (item 1) will be needed.
6/19 entry (0x080c5c30): CALL 0x080c659a, CALL 0x080c65e5, NATIVE 0x08020769,
SETWORDVAR var42/var43=24, CALL 0x084ac1c0, JMP 0x080dc4a1 (shared loop).
6/19 main loop at 0x080c5c7d: PLAYERLOOP, OP41, `BR var96==0 → SWITCH n=13`
(targets [0x080c5d69, 0x080c5fad, 0x080c5fc0, 0x080c5ddb, 0x080c5de4,
0x080c5ded, 0x080c5e17, 0x080c5d8f, 0x080c5db5, 0x080c5f5f, 0x080c5e41,
0x080c5e8d, 0x080c5e67]), else SWITCH n=5.

### Live recipe — Hampact
1. Read VAR109 + VAR201 live. If VAR109==4 → STOP, Hampact blocked in this
   lineage (report it; do not burn the trip).
2. In 6/19 (arrive via the Might-T award tail, or 6/18 SEL 2 → RELOAD 19),
   find the SEL-12 tile/NPC (verify live) → X → menu.
3. If the menu has 4 items (var201<2): pick item 1 Hamha (sets var201=2) →
   re-open the menu. If it has 5 displayed items already, skip the arm.
4. 6-item menu → Down ×4 → item 5 Bizzaroo → X → cutscene → **Hampact
   lesson** (FLAG113=1, learned_count 81→82 if Might-T is done first, else
   80→81). SAVE immediately.

---

## 4. Tinglie (word 78, learn flag 148) — Sandy Bay 4/1

### Lesson fragment (0x080857c7) — gate is ONLY FLAG148
```
BRFLAG flag148 sense=1 → RET; SETVAR var41=1; CALL 0x084aadf7; FLAG233=1
SETVAR var118=78; CALL 0x080d01c4; CALL 0x08084659; …; TEXT 0x0846c67d; RET
```
Sole caller: CALL at 0x08084cdb.

### Trigger — 4/1 SEL-9 (main-loop SWITCH n=13 at 0x08084588, SEL-9 = target[8] 0x08084aef), BFS from 4/1 entry 0x08084540 (29 nodes)
SEL-9 handler:
```
BR var133==2 → 0x080849e5   (divert — see below)
BR var132<3 → 0x08084b29   (5-item menu [1,2,3,4,10] with Lookie)
fall-through → 4-item menu [1,2,3,4]
Either menu: item 1 (Hamha) → 0x08084c8b → CALL 0x0808524e, CALL 0x084ad5f5,
  var130 checks, CALL 0x080859ae, CALL 0x080857c7 (Tinglie)
```
**SEL-7 (target[6] 0x0808490f, the couple-9 award SEL) item 1 also →
0x08084c8b** — Tinglie is reachable from both SEL-7 and SEL-9.
4/1 entry: OP41, `BR var96==4 → 0x08045e0` (exit menu),
`BR var96==2 → 0x08047f8`, `BR var96==3 → 0x08047e1`, else SWITCH n=13.

### Gates
- **Tinglie fires when var130 ∉ {7,9,10,11}**: in the 0x08084c8b chain,
  var130==7 → 0x08084ce5 CALL 0x08085a59; ==9 → 0x08084cef CALL 0x08085a68;
  ==10 → 0x08084ca9 → re-check → 0x08084cf9 CALL 0x08085a77; ==11 →
  0x08084d03 CALLs 0x08085acb/0x08085aed/0x08085b00; all JMP 0x08084d12 with
  NO lesson; any other var130 → fall-through → Tinglie. var130=5/6 (Ta-Dah
  window) also passes. **var130 live likely 1–6** (couple 9 NOT done in this
  lineage; 4/1 entry sets var130 0→1 @0x0808462f, 2→3 @0x08084642; other
  writers =5 @0x08087c37, =6 @0x08084da3, =7 @0x08084dfd, =9 @0x080854f6/
  0x080855a5, =10 @0x08085700, =11 @0x08088486, =2 @0x0808532d, =4 @0x080853c6,
  =8 @0x08086832). Must be read live to confirm ∉ {7,9,10,11}.
- **var133==2 BLOCKS Tinglie via SEL-7/9** (diverts to 0x080849e5: 1-item menu
  [72] Gasp-P only → SWITCH n=1 → 0x080851a4). var133 writers (all in Sandy
  4/3–4/5 code): =1 @0x0808b721, =3 @0x0808c8b8, =2 @0x0808d21c, =4 @0x0808d4ff.
  Likely 4 in this lineage (couple-4 award needs VAR133=4) — must be read
  live; if ==2, advance it in 4/5 first (trigger for =4 at 0x0808d4ff not yet
  traced).
- **var132 does NOT gate Tinglie** (both branches lead to a menu with item 1
  → 0x08084c8b). var132 writers: =4 @0x0808f933, =1 @0x08098c5e, =2 @0x08099044,
  =5 @0x08099075/0x080990e1/0x08099270/0x08099308, =6 @0x08099097,
  =3 @0x08099364, =7 @0x080993c7.
- 4/1 SEL-9 (and SEL-7) tile/NPC: **not pinned statically (attr/reclist not
  yet run for 4/1) — verify live via pos_overlay.** 4/1 is the Sandy entry
  room (world-map cursor 4 → scene 4/1); Route A (4/1 → world map) uses
  SEL-1 (pin (30,15) + X → menu → Digdig) — proven live twice.

### Live recipe — Tinglie
1. Read VAR130 + VAR133 live. If VAR133==2 → detour to 4/5 first (advance
   var133; =4 trigger at 0x0808d4ff untraced). If VAR130 ∈ {7,9,10,11} →
   STOP and report (var130 must be moved out of that set first; writers
   above).
2. World map cursor 4 → 4/1. Find the SEL-9 tile/NPC (verify live; SEL-7
   works too) → X → menu (4- or 5-item) → item 1 Hamha → X → cutscene →
   **Tinglie lesson** (FLAG148=1, learned_count 80→81). SAVE immediately.
   (If the menu shows 5 items, item 1 is still Hamha — displayed row 1.)

---

## 5. Routes from Boo 5/11

### World map
World-map cursor = byte var 108 (1=Clubhouse, 2=Sunny, 3=Fun Land, 4=Sandy,
5=Boo, 6=Wild Woods, 7=Spat). From 5/11: return through the verified Boo
chain (5/11→5/10→5/14→5/7→[drawer pick]→5/3→5/2→5/1) and leave via 5/1
SEL-1 (0xd840 row → LOAD scene 10). Boo→Fun direct exit 5/23 → LOAD scene 3
exists per the task brief but its trigger was NOT re-verified this session;
prefer the world-map route. Do NOT use a VAR15 holder for these legs — walked
routes exist for all four lessons.

### Fun Land (Luck-E) — proven walked chain (from task brief)
World map cursor 3 → 3/0 router (VAR15==0, FLAG2==0 → RELOAD 2 → 3/2).
3/2→3/7 pin (46,20); 3/7→3/9 pin (25,1); 3/9→3/12 pin (37,20)+hold Right;
3/12→3/14 pin (36,20)+Right (close SEL-6 menu with B first);
3/14→3/16 pin (24,35)+Down; 3/16→3/1 walk south from (24,34).
**Return leg Fun Land → world map not traced this session** (likely a 3/1 or
3/2 SEL-1 exit by analogy with 4/1 Route A — verify live).

### Sandy Bay (Tinglie)
World-map cursor 4 → scene 4/1 (entry room). Route A back to the world map
proven live twice (pin (30,15) + X → SEL-1 menu → Digdig).

### Wild Woods (Might-T + Hampact) — NEW FINDING, corrects wild_static_2026-11-05.md §1.2
The 6/0 router (entry 0x080b1dac) does `BR var15>=1 → 0x080b1e1a` (VAR15
router: SEL=VAR15, SETVAR var15=0, SWITCH n=19 → RELOAD 1..19) and
`BRFLAG flag2 sense=0 → 0x080b1e1a` (raw bytes verified:
`33 00 02 00 1a 1e 0b 08`). **The area menu (MENU count=6 items [162–167] at
0x080b1dee → RELOAD 12/1/5/9/14/15) is reached ONLY if FLAG2==1, and FLAG2
has NO script writer — the menu is DEAD in the shipped ROM.** With VAR15==0
(world-map entry) the SWITCH n=19 falls through (selector 0 falls through)
→ 0x080b1e6f: JMP 0x080b1e8a → **RELOAD 12. World-map cursor 6 → 6/12 by
default** (needs live verification). (If the menu were reachable, item 5 →
RELOAD 14: SWITCH n=6 targets [0x080b1e8a, 0x080b1e74, 0x080b1e7c, 0x080b1e84,
0x080b1e8e, 0x080b1e90] = RELOAD 12/1/5/9/14/15.)

Scene-6 RELOAD graph (per-room census, op 0x0d): 6/0 → 1–19 (router);
6/1 → 8; 6/2 → 8; 6/3 → 9; 6/4 → 10; 6/5 → 10; 6/6 → 13; 6/7 → 11;
6/8 → 1,2,9; 6/9 → 3,8,10,13; 6/10 → 4,5,9; 6/11 → 7,12,14;
6/12 → 9,11,13,16; 6/13 → 6,9,12; 6/14 → 11,**18**; 6/15 → 16;
6/16 → 12,17; 6/17 → 15,16,**19**; 6/18 → 14,19;
6/19 → 1,2,3,7,17,18 (1/2/3/7 in shared code at 0x080c6cf8+; 17 @0x080c5fbe,
18 @0x080c5fd1 in 6/19 code).
**Walked chain: 6/12 → 6/11 → 6/14 → 6/18 → (Might-T award tail RELOAD 19)
→ 6/19.** Hop RELOAD sites (handler tails — no menus, so these are
walk-onto/direction-held exit tiles; exact tiles NOT pinned, verify live):
6/12→6/11 RELOAD 11 @0x080bd9a7 (SETVAR var182=12) and @0x080be2ba
(FLAG684=1 — a second exit tile); 6/11→6/14 RELOAD 14 @0x080bcce1 (SETVAR
var182=11); 6/14→6/18 RELOAD 18 @0x080c0507; 6/18→6/14 RELOAD 14 (SEL 1,
@0x080c45a0); 6/18→6/19 RELOAD 19 (SEL 2, @0x080c45b7); 6/19→6/18 RELOAD 18
@0x080c5fd1; 6/19→6/17 RELOAD 17 @0x080c5fbe. Exit menu (shared, VAR96==4):
item 1 → back to 6/0 router (LOAD scene 6), item 2 → Boutique
(CALL 0x0804e2fc), item 3 → cancel, item 4 → world map (LOAD scene 10).
There is no traced entry into Wild Woods from Boo Manor (no LOAD scene 6 in
scene 5).

---

## 6. Corrections to prior traces

- **wild_static_2026-11-05.md §1.2 (6/0 area menu): WRONG as a live route.**
  The menu requires FLAG2==1, which has no writer — it is dead. Default
  world-map entry is 6/12, not the menu. (Menu decoding itself is correct:
  items [162–167] → RELOAD 12/1/5/9/14/15.)
- **funland_static_2026-11-05.md (Luck-E): the lesson is entry-cutscene-only,
  not award-coupled.** It fires on 3/14 ENTRY with var40==15 AND var147==6.
  var147==5 at entry does NOT work (ends var147=3). var162 is auto-set to 2,
  not a gate. The 3/15→3/14 return is automatic (RELOAD 14 after the menu).
- **sandy_bay_report.md (Tinglie): the dispatch is SEL-9/SEL-7 item 1**, not
  only the couple-9 award handler — SEL-7 item 1 and SEL-9 item 1 both reach
  the lesson chain at 0x08084c8b, subject to the var130/var133 gates.
- **boo54 trace (SEL-10 8-item menu) / 5/32 Go-P floor coords / "Go-P = word
  71"**: already corrected in prior sessions; not re-litigated here.

## 7. Open items (labelled, not guessed)

1. **Pin cells — verify live via pos_overlay before trusting any recipe:**
   3/14 SEL-8 tile; 3/18 SEL-7 NPC/tile; 4/1 SEL-9 and SEL-7 tiles/NPCs;
   6/18 SEL-2 and SEL-7 tiles; 6/11 SEL-11 tile; 6/19 SEL-12 tile/NPC;
   Wild Woods hop exit tiles (6/12→6/11, 6/11→6/14, 6/14→6/18). The 3/14
   attr blob is a 256-row map and its SEL cells are scattered — do not pin
   from it without a live map dump. (Candidates: 3/14 SEL-8 0x0408 cells in
   rows 0–47 listed in §1; (24,20) as the flag10/flag11 exit-tile candidate.)
2. **3/18 → 3/14 return trigger** not decoded (3/18 main-loop SWITCH n=10
   targets not scanned). Workaround: re-enter 3/14 from the world map
   (var147 persists across rooms).
3. **3/14 flag10 direction** (which held direction fires RELOAD 18) not
   pinned statically — try direction-holds on the row-24 exit tiles live.
4. **Might-T chain, two unpinned links:** (a) exact 6/18 SEL-7 pick that sets
   var19=3/var198=3 (fragment @0x080c4c6f; likely the item-3 first-talk path
   through TEXT 0x0849e538 + var225/var226); (b) exact entry into the 6/11
   var198=4 fragment @0x080bcfb6 (entry chain vs SEL handler — live check:
   enter 6/11 with var19==3 and read var198). Also var198=7 @0x080c4436
   meaning unknown; var198 1→2 step (@0x080c47a5, 6/18 SEL-6 area) not
   traced to a trigger.
5. **Fun Land → world map return leg** not traced (likely 3/1 or 3/2 SEL-1).
6. **5/23 Boo→Fun Land exit trigger** not re-verified this session (given in
   the task brief; prefer the world-map route).
7. **var465** (read in 3/14 entry, no SETVAR writers ROM-wide, native-set) —
   meaning/writer unknown; low priority (its cutscene path is an alternative
   to the SEL-8 route, not needed for Luck-E).
8. **3/17 var147=4 fragment (@0x08082ffc)** trigger not reachable from 3/17
   entry BFS — low priority (3/18 is the working var147=4 source).

## 8. Probe files (this session)

`~/workspace/hamtaro/rem_a.py` … `rem_av.py` (lesson fragments, callers,
BFS, censuses, SWITCH scans, RELOAD graph, 6/0 router); `rem_aw.py` (6/18
SWITCH n=11 targets); `rem_ax.py`/`rem_ay.py`/`rem_az.py`/`rem_ba.py`/
`rem_bb.py`/`rem_bc.py`/`rem_bd.py`/`rem_be.py`/`rem_bf.py`/`rem_bg.py`
(var198/var19 predecessor chains, 3/15 menu chain + post-menu RELOAD 14,
hop RELOAD handlers). Reused: `wla_b.py` (fragment + caller),
`wla_j.py` (BFS from room entries), `wla_h.py` (attr/reclist/var census),
`wla_i.py` (attr blobs; 3/14 output saved in the agent tool-output log —
blob 0x083015a8, 256 rows × 48).
