# 2.9 sel-7 trigger — static trace (post-Arnie-reunion state)

**Date:** 2026-11-05. **Scope:** static only (read-only hamtools walk +
Capstone disassembly of the base ROM; emulator, savestates, RAM log, repo
untouched).
**Scripts:** `~/workspace/hamtaro/sel7_a.py` … `sel7_l.py`.
**Builds on:** `ex29_2.9_exits_report.md` (ex29), `sel14_trigger_report.md`
(s14), `s210_exits_report.md` (e210), `var96_writer_report.md` (v96),
`digdig_intercept_report.md` (dig), `sel9_fire_report.md` (sf).

---

## 0. Headline — the e210 prescription is wrong as stated

**The sel-7 handler DOES reload to 2.8 when VAR110==0 (confirmed), but the
sel-7 trigger does not exist in the post-reunion 2.9.** The B7 trigger
tiles exist in exactly one attribute-map variant — the **var416=1** map.
The live post-reunion entry (from 2.10, VAR40==10) installs the **var416=7
default map, which contains only sel-5 tiles**. There is no brother NPC
placed in that map, and the 2.9 record table contains only sel-2 records
(the brother's word menu). So in the live state (2.9, VAR416=7, VAR110=0)
**sel-7 cannot fire by any traced mechanism** — not by walking, not by
X-ing the brother, not by any tile. The parent's live observation (walking
the corridor rows 9–14 produced no `event_selector=7`) is exactly what
the code predicts.

The handler half of e210 §8.3 is correct; the trigger half is not.
**Do not spend further live time hunting for sel-7 in 2.9 var416=7.**
Revised next step: §8 (test Digdig from 2.9 — the shared return-hole
routine is reachable there and was never actually tested in 2.9).

---

## 1. The sel-7 handler — VAR110==0 DOES reload to 2.8 (verified)

`sel7_a.py` (verbatim walk) + `sel7_c.py` (Capstone disassembly of the
op `0x1d` handler):

```
0x08060538: op 0x29  SEL = VAR[110]
0x0806053b: op 0x1d  SWITCH n=3 -> [0x08060568, 0x0806059c, 0x080605d0]
0x08060549: (fall-through) CALL 0x084aba08
0x0806054e: WORDVAR[34]=216
0x08060553: WORDVAR[35]=63
0x08060558: CALL 0x084aa220
0x0806055d: CALL 0x0804e00e
0x08060562: FLAG[690]=0
0x08060566: op 0x0d  RELOAD subscene 8
```

SWITCH targets (all end with JUMP back to the wait loop `0x0805f73a`):

| target | text |
|---|---|
| `0x08060568` | "Um, Arnie? / Are we gonna / go home?" |
| `0x0806059c` | "Waaaaaa! / Where are you takin' me?" |
| `0x080605d0` | "Where are you going? / Not that way!" |

**The `0x1d` SWITCH is 1-based — proved, not assumed.** Disassembly of
the handler at `0x080029fc` (`sel7_c.py`):

```
0x080029fc: push {r4-r7, lr}
0x08002a00: r1 = ldrb [r2]            ; r1 = n (count byte)
0x08002a04: r0 = [pc+0x14]           ; pointer to SEL (u16)
0x08002a06: r3 = ldrh [r0]           ; r3 = SEL
0x08002a08: cmp r3, #0
0x08002a0a: bne 0x08002a28           ; SEL != 0 -> table lookup
0x08002a0c: (SEL == 0) r1 = n*4+1, store ; skip past the switch = fall-through
0x08002a28: r0 = ldrh [r0]
0x08002a2a: subs r0, #1              ; SEL - 1
0x08002a2c: lsls r0, r0, #2          ; (SEL-1)*4
0x08002a2e: r2 += r0                 ; table[SEL-1]
```

So **SEL==0 falls through; SEL=k (1..n) jumps to table[k-1]**.
Cross-check: the 2.9 dispatch SWITCH n=15 at `0x0805f771` has table
`[0x0805f81f (sel-1), 0x0805f845 (sel-2), …, 0x08060538 (sel-7), …]` —
table[0] is the sel-1 handler and table[6] is the sel-7 handler, exactly
as 1-based indexing requires.

Applied to sel-7 (`SEL = VAR110`):

| VAR110 | result |
|---|---|
| 1 | table[0] → "Um, Arnie? Are we gonna go home?" → loop |
| 2 | table[1] → "Waaaaaa! Where are you takin' me?" → loop |
| 3 | table[2] → "Where are you going? Not that way!" → loop |
| **0** | **fall-through → CALLs → FLAG690=0 → RELOAD 8 → 2.8** |

**Correction to ex29 §1:** its "requires var110=3" reading assumed a
0-based SWITCH and is wrong. e210's 1-based reading is correct. The
reunion (which sets VAR110=0) is exactly the state that opens the
sel-7 exit — *if the trigger exists* (it does not, in var416=7 — §3).

**RELOAD 8 is scene 2, subscene 8.** The op `0x0d` handler (`0x08001dbc`,
disassembled `sel7_c.py`) reads the current scene and calls the reload
handler `0x080009f8` with the operand as the new subscene — the same
mechanism as sel-8 RELOAD 10 → 2.10 and sel-9 RELOAD 12 → 2.12.

---

## 2. The map-select and the var416=7 setup — no brother, no B7 map

`sel7_e.py`, `sel7_f.py`, `sel7_g.py` (verbatim walks).

### 2.1 Map-select `0x080611a1`

```
0x080611a1: 0x14 layer 2 map 0x16 ; 0x14 layer 3 map 0x17   (graphics layers)
0x080611cd: FLAG[3]=0
0x080611d1: FLAG[234]==1 -> 0x0806129c      (skip the whole var416 setup, §2.3)
0x080611d9: VAR[40]==10 -> 0x08061214       (var416=7 branch)
0x080611e3: VAR[40]==12 -> 0x08061262       (var416=2 branch)
0x080611ed: VAR[416]=1                     (else)
  ... natives 0x08049991 / 0x080172e9, CALL 0x08060faf (record init),
      CALL setup (0x0806034d for var416=1, 0x08060441 for var416=2/7),
      VAR[40]=9, END
```

The live post-reunion entry (RELOAD 9 from 2.10, so VAR40==10 at entry,
FLAG234==0 — it had reverted to 0 in 2.10 before the RELOAD) took the
**var416=7 branch**. VAR416=7 on the overlay confirms this: had
FLAG234==1, var416 would never have been assigned at all.

### 2.2 var416=7 branch (`0x08061214` → setup `0x08060441` → shared setup `0x08061305` → `0x08061475`)

```
0x08061475: 0x14 layer 0 map 0x19 ; 0x14 layer 1 map 0x1d
0x08061487: VAR[40]>=10 -> 0x080614a7      (skip ent-29 placement)
0x08061491: FLAG[688]==1 -> 0x080614a7     (skip ent-29 placement)
0x08061499: op 0x0f place ent 29          (only if VAR40<10 AND FLAG688==0)
0x080614a7: VAR[110]==1 -> 0x080614f2      (blob 0x08299548, A12 tiles)
0x080614b1: FLAG[688]==1 -> 0x080614cd     (blob 0x08299304, B8 tiles)
0x080614b9: 0x35 blob 0x082990c4 -> 0x0201e2d0, params (96, 40, 96)  (DEFAULT)
0x080614dc: FLAG[724]=0 ; FLAG[234] check ; sound ; END
```

Live post-reunion entry (VAR40==10, VAR110=0): **ent 29 is NOT placed**
(the VAR40>=10 check skips it), and **ent 27 (the brother) is not placed
anywhere in this branch**. The only entities present are Hamtaro and
Bijou (the follower, placed by the engine, not by this code) — exactly
what the live screenshots show. With FLAG688==0 the installed blob is
**`0x082990c4`** (sel-5 only, §3). With FLAG688==1 it would be
`0x08299304` (sel-5 + sel-8 → 2.10, a loop back, not progress).

### 2.3 The FLAG234==1 entry path (`0x0806129c`) — also no B7 map

`sel7_f.py`, `sel7_k.py`. When FLAG234==1 at 2.9 entry, the map-select
is skipped entirely:

```
0x0806129c: op 0x0f place ent 10 ; op 0x0f place ent 13
0x080612b8: CALL 0x08060faf (record init)
0x080612bd: NATIVE 0x0804cf81
0x080612c2: SEL=VAR110, SWITCH n=3 -> [0x080612dd, 0x080612e7, 0x080612dd]
            (VAR110=1/3 -> NATIVE 0x0804d111; VAR110=2 -> NATIVE 0x0804d1d9;
             VAR110=0 -> fall-through NATIVE 0x0804d049)
0x080612ed: CALL 0x08061305 (shared map setup — branches on VAR416!)
0x080612f4: CALL 0x084aa1b1
0x080612f9: FLAG[234]=0        (one-shot: cleared, so this path runs once)
```

Crucially, this path **never assigns VAR416**, so `0x08061305` branches
on VAR416's stale value from 2.10 (0 on the overlay) → fall-through
blob **`0x08298764`** (B3/B4/B5/B6 — no sel-7, §3). So even the vanilla
FLAG234==1 post-reunion entry does not install the B7 map. (FLAG234 was
0 in the live run, so this path did not run; it matters only for the
vanilla-flow analysis.)

---

## 3. Attribute-blob census — sel-7 tiles exist in ONE map only

`sel7_h.py` (LZ77 decode + selector census, installed height 40 rows,
stride 48; Tile A = bit `0x0400`, sel = low 6 bits; Tile B = bit
`0x0800`, sel = bits 6–9). `sel7_j.py` (tile grids).

| variant (0x35 blob) | selectors present (rows 0–39) | sel-7? |
|---|---|---|
| **var416=1** `0x08298e78` | B3 (60), **B7 (60, value `0x79c0`)** | **YES — rows 0–19, cols 31–33** |
| var416=2 `0x082989c4` | B3, B4, B5, B9 | no |
| var416=other `0x08298764` | B3, B4, B5, B6 | no |
| **var416=7 default `0x082990c4` (live)** | **B5 only (90 tiles, rows 21–23, cols 0–29)** | **no** |
| var416=7 FLAG688 `0x08299304` | B5, B8 | no |
| var416=7 VAR110==1 `0x08299548` | A12, B5 | no |
| unreferenced `0x08298c1c` | B3, B4, B5, B9 | no |

**B7 trigger geometry (var416=1 map only).** Tile B fires on the
feet-plus-facing-lookahead tile (3 tiles for up/left/right, 1 for down).
The B7 tiles sit at rows 0–19, cols 31–33, behind a `0x7000` wall
column at col 30. Approach (`sel7_j.py` grid): rows 9–14 are open
`0x0000` floor from the corridor (col ~14) east to col 29. Standing at
**feet cols 28–29, facing east** (lookahead cols 31–33) in rows 0–19
produces sel-7. It fires **on position alone** through the room loop
(VAR96==0 → dispatch): the sel-9 Tile-B deadlock fires by walking, with
no X — the same mechanism applies here. **Do not X the brother** to
trigger it: a record hit overrides the tile selector (§4) and would
open the word menu instead.

**Why the live walk found nothing:** the live map is `0x082990c4`.
Its rows 0–19, cols 10–29 are open floor (a `0xf000` wall column at
cols 28–29, rows 5–18, and `0x000d` tiles at rows 5–7, cols 12–16), and
its only selectors are the B5 tiles at rows 21–23. Walking rows 9–14
crosses no selector at all — consistent with `event_selector` staying 0.

---

## 4. Trigger type: tile, not record — "X the brother" is a misnomer

`sel7_i.py`. The 2.9 record table is a **single static table** at ROM
`0x08061544` (re-verified bytes):

```
[27,2,1,2,16,8,24,16]   (ent 27, sel 2, rect, beh 2)
[27,2,1,0,12,4,28,20]   (ent 27, sel 2, rect, beh 0)
terminator 0xffff
```

Installed by op `0x20` at `0x08060fc0` inside `0x08060faf`, which runs
on every var416 path (its VAR110 SWITCH only selects which of two
identical op-`0x20` calls / a no-op branch runs — `0x08060fd3` installs
the same table, `0x08060fe9` CALLs `0x080615d7`, which returns unless
VAR110==2). **No sel-7 record exists in any variant.** The only
record-produced selector in 2.9 is sel-2 — the brother's word menu,
which is exactly what live X-ing the brother opened in var416=2.

So "sel-7 (X the brother)" in e210/ex29 conflates two things: the
handler's texts are brother-themed, but the trigger is the east-wall
Tile-B patch in the var416=1 map. The brother's presence is irrelevant
to the trigger — and in the live post-reunion state he is not even in
the room (he stays in 2.10 after the reunion; he follows only while
VAR110 is 1–3).

---

## 5. VAR416-dependence — how the B7 map is (and is not) installed

- sel-7 exists **only** when VAR416==1 at the moment `0x08061305`
  runs. VAR416 is set at 2.9 entry from VAR40: 10→7, 12→2, else→1.
- The **only** entry that yields var416=1 is from a room other than
  2.10/2.12 — in practice **from 2.8 via sel-5 (RELOAD 9, VAR40=8)**.
  From 2.10 (reunion or sel-1) it is always 7; from 2.12 (sel-1) always 2.
- Post-reunion 2.9 therefore **never** has the B7 map, in either entry
  variant (§2.2 var416=7, §2.3 FLAG234==1 → VAR416=0 → "other" map).
- The attribute map is installed **once at entry** by op `0x35`; later
  VAR416 changes do not reinstall it — with one exception: the **sel-5
  handler re-runs setup** (`0x08060441` at `0x08060426`, `sel7_i.py`),
  which re-installs the blob for the *current* VAR416. See §7 for why
  this does not rescue the live state.

---

## 6. VAR96 precondition — resolved: the handler sets it itself

`sel7_d.py`. The fall-through CALLs `0x0804e00e`, which is a script
routine:

```
0x0804e00e: op 0x2d  VAR[96]=3
0x0804e012: op 0x0c  JUMP 0x0804e032   (return)
```

**The sel-7 handler sets VAR96=3 itself; there is no spin-wait and no
arrival precondition.** The parent summary's "VAR96 must be nonzero on
arrival (sel-7 spin risk)" was a sel-9 analogy and does not apply.
Likewise **FLAG690 is written (=0), never read** in this path — its
prior value is irrelevant. The only precondition for the RELOAD is
producing selector 7 with VAR110==0.

Note: VAR96=3 persists into 2.8 on the RELOAD. The 2.8 wait loop only
acts on VAR96!=0 when the engine subtype `[0x03002c40]` is also 4
(destination menu); the subtype is 0 in free roam (cleared every frame
by `0x0800631c`), so no spurious menu is expected on arrival in 2.8.
(Per v96/ex29; not re-verified here.)
For reference, the 2.9 wait loop (`0x0805f73a`, `sel7_g.py`): VAR96==0
→ straight to the sel dispatch; VAR96!=0 → subtype SWITCH n=5 (1-based:
subtype 4 → destination menu `0x0805f7b9`; 1/5 → loop; 2 → `0x0806029e`;
3 → `0x08060271`).

---

## 7. The live VAR416 7→6→5 decrement — native writer, unresolved

`sel7_i.py`. Whole-ROM op-`0x2d` census of VAR416 writes (20 total):

- 2.9: =1 (`0x080611ed`), =7 (`0x08061214`), =2 (`0x08061269`) — entry only.
- 2.14: =1/=2/=3/=4/=5/=0 (Liber-T step chain). 4.2: =1/=2/=3/=4.
  1.6 / 2.8 / 5.1: =0.

**No VAR416=6 write exists anywhere in the ROM**, and VAR416=5 is
written only in 2.14 (`0x08066832`, Liber-T learned) — a room the
player has not visited. The live 7→6→5 decrement while walking south
in 2.9 therefore has **no script writer**: it is a native zone/edge
stamp, the same phenomenon as ex29 §4's unexplained live VAR416=3
(which also appeared on a walk in 2.9, not on an entry). The writer is
unidentified — candidates remain the reload/edge native `0x08001dbc`
and the entry natives `0x08049991`/`0x080172e9` — and settling it needs
the live test ex29 §4 proposed (log byte `0x02003B30` per frame during
walks), not more static work.

Effect on routing: **none for the installed map** (fixed at entry), and
no post-entry 2.9 reader of VAR416 exists except sel-3's "VAR416==1"
branch. One speculative mechanism, **not a prescription**: if VAR416
kept decrementing to exactly 1 *and* the player then stepped on a B5
tile (rows 21–23), the sel-5 handler's setup re-run (§5) would install
the var416=1 blob with its B7 tiles. There is no evidence the
decrement reaches 1, and no script path for it. Do not rely on this.

---

## 8. Revised live plan — what to do instead of sel-7

The live state is 2.9, var416=7, B5-only map, no brother, no sel-7.
Exits actually present in that map: **none** (sel-5 re-runs setup and
loops; sel-8 → 2.10 exists only if FLAG688==1, and 2.10 only exits back
to 2.9 — a loop, not progress).

**Next live test — Digdig from 2.9** (`sel7_l.py`): the sel-1/sel-2
4-item menu's case 4 CALLs the **shared Digdig routine `0x084ae8c1`**
(native `0x08049ed1` → SEL=VAR96 → SWITCH n=2 at `0x084ae8d3`) — the
same routine as 2.8's live-verified return hole. p210's "no return hole
in 2.9" was based on the room-script Digdig cases (2.1/2.6/2.8 have
direct LOAD-10 cases; 2.9's goes through the shared routine + the
destination menu), so it is **not settled** for this path. Test: in 2.9,
open the 4-item menu (sel-1/sel-2 — X on Bijou opens one), choose
Digdig (4th item, ~2.0 s Down + X), advance the "Digdig can be used
here!" text fully, and watch for the world map (LOAD 10) or the
9-item destination menu. Try feet in the corridor (col 14, rows 9–14)
and near the south wall (rows 17–19) — the dig native sets VAR96 by
feet zone, and the zone→VAR96 mapping is undecoded, so position
matters. If the destination menu appears, choice 7 → world map.

If Digdig in 2.9 does not reach the world map: remaining traced
options are (a) check FLAG688 — if 1, sel-8 → 2.10 exists (loop only);
(b) the speculative sel-5/VAR416 mechanism (§7 — do not rely on it);
(c) reload the slot-6 reunion checkpoint and re-examine the entry —
but the FLAG234==1 variant also installs a no-sel-7 map (§2.3), so it
is not expected to help with sel-7 specifically.

**For a future sel-7 use** (once 2.9 is re-entered from 2.8, which is
the only var416=1 entry): walk east along row 9–14 to **feet col 28–29,
facing east** → the 3-tile lookahead lands on the B7 tiles (cols 31–33)
→ sel-7 fires on position (no X) → with VAR110==0, RELOAD 8 → 2.8.
Verify on arrival that the overlay reads VAR416==1, and confirm
`event_selector=7` in the RAM log on the first eastward step. Save a
named checkpoint in 2.9 var416=1 — it is the only 2.9 state from which
sel-7 exists.

---

## 9. Corrections to prior reports (fold into notes)

1. **ex29 §1 — sel-7 "requires var110=3". Wrong** (0-based SWITCH
   misreading). Correct: VAR110=0 → RELOAD 8; VAR110=1/2/3 → the three
   brother dialogues, loop. The fall-through is the exit.
2. **ex29 §1 — "live, X the brother in 2.9 with var110=3". Wrong on
   both counts.** The trigger is a Tile-B patch (var416=1 map only),
   not the brother (whose record yields sel-2), and the exiting VAR110
   value is 0, not 3.
3. **s14 §2.4 — "the sel-7 brother exit (VAR110==0) is then the only
   way out" of var416=7. Wrong.** There is no sel-7 trigger in any
   var416=7 map. The var416=7 default map has no exit tile at all.
4. **e210 §8.3/§9 — "2.9 (var416=7) → sel-7 (VAR110==0) → RELOAD 8 →
   2.8". Handler half right, trigger half wrong.** The prescription
   needs the revision in §8. The 2.9→2.8 leg of the post-reunion route
   is currently without a traced exit; the Digdig test (§8) is the open
   item.
5. **Parent summary — "VAR96 must be nonzero on arrival (sel-7 spin
   risk)". Does not apply.** The sel-7 handler writes VAR96=3 itself
   (§6). (The sel-9 spin-wait is a different handler and remains as
   traced in sf.)
6. **ex29 §5 — destination-menu subtype numbering.** The wait-loop
   subtype SWITCH n=5 is 1-based like all `0x1d` SWITCHes, so the
   destination menu is subtype **4** (table[3]), not "case 3" in
   0-based terms. This matches v96 ("the menu needs `[0x03002c40]=4`").

---

## 10. Scripts

| Script | What it does |
|---|---|
| `sel7_a.py` | sel-7 handler `0x08060538` verbatim + its 3 SWITCH targets |
| `sel7_b.py` | op dispatch table dump (op `0x1d` handler = `0x080029fd`) |
| `sel7_c.py` | Capstone disassembly: `0x1d` handler (1-based proof), `0x29` handler, `0x0d` handler, `0x0804e00e` (garbage — it is script, see `sel7_d.py`) |
| `sel7_d.py` | CALL targets `0x0804e00e` (VAR96=3), `0x084aba08`, `0x084aa220` as script |
| `sel7_e.py` | map-select `0x080611a1` + var416=7/2/1 assignment branches verbatim |
| `sel7_f.py` | FLAG234==1 path `0x0806129c`, setup `0x08060441`, shared setup `0x08061305`, var416=7 branch `0x08061475`, record init `0x08060faf` |
| `sel7_g.py` | var416=7 blob paths, var416=1 branch, record-init SWITCH targets, 2.9 dispatch SWITCH n=15 table, wait loop `0x0805f73a` |
| `sel7_h.py` | LZ77 decode + selector census of all 7 candidate 2.9 blobs (sel-7 coords) |
| `sel7_i.py` | whole-ROM VAR416 write census; VAR96 writes in 2.9-rooted code; sel-5 handler; setup `0x0806034d`; record table bytes |
| `sel7_j.py` | tile-value grids: var416=1 approach region, var416=7 default map + B5 coords |
| `sel7_k.py` | FLAG234==1 path VAR110 SWITCH targets + join (shared-setup call, FLAG234=0 clear) |
| `sel7_l.py` | 4-item menu Digdig case 4 + shared Digdig routine post-native switch |

## 11. Open items / provisional labels

- **Digdig from 2.9 → world map?** The shared routine is reachable
  (§8); the zone→VAR96 mapping and the subtype-4 question are
  undecoded. Live test pending — this is now the post-reunion route's
  open item, replacing sel-7.
- VAR416 native writer (7→6→5 decrement; ex29 §4's VAR416=3) —
  unidentified; needs the per-frame `0x02003B30` live log.
- Which 2.9 event sets FLAG688=1 (`0x08060832`) — matters only for the
  sel-8 → 2.10 loop, not for reaching 2.8.
- The FLAG234==1 path's natives (`0x0804cf81`, `0x0804d049`,
  `0x0804d111`, `0x0804d1d9`) and placed ents 10/13 — not decoded;
  the path installs the "other" map, so it does not affect the sel-7
  verdict.
- VAR96=3 persisting into 2.8 on the sel-7 RELOAD — expected harmless
  (subtype 0 in free roam); not live-verified in this trace.
