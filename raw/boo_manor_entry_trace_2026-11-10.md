# Boo Manor — Entry Trace, Couple 11 Chain, and Word Lessons

**Date:** 2026-11-10 · **Scope:** static only. No emulator, no BizHawk, no live game state
touched. No ROM writes, no repo writes, no `emulator_active` / `driver.lock` touched.
**ROM:** `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3)
**Probes:** `~/workspace/hamtaro/boo_a.py` … `boo_yy.py` (outputs `/tmp/boo_*.txt`, ephemeral)
**Method:** hamtools `events.walk(data)` via `g11_lib` (selective linear decode / DFS,
whole-ROM SETVAR/SETFLAG censuses, Capstone Thumb disassembly for two natives);
reuses `worldmap_cursor_table_2026-11-07.md` (cursor-move native + transition tables)
and `boo_static_2026-11-05.md` (scene-5 pass), verifying its key claims fresh where
they matter for entry and for the couple-11 chain.

**Conventions:** `N/M` = scene/subscene; `VARnn` = byte var nn (`0x02003990 + nn`);
`FLAGnn` = script flag nn (`0x03002170 + (nn>>3)`, bit `nn&7`); `VAR79` = award selector
= byte var **121** (`0x02003a09`); `VAR118` = pending learned word; learn flag for
word id N is N+70. Opcodes: `0x0d` RELOAD, `0x0e` LOAD scene, `0x46` set flag,
`0x1e` CALL, `0x1d` SWITCH, `0x24` MENU, `0x41` tile/NPC selector → VAR96,
`0x33` flag branch, `0x30/0x31/0x32` var branch. Area flags: 64 Clubhouse, 65 Sunny,
66 Fun, 67 Sandy, **68 Boo**, 69 Wild, 70 Spat. Pending flags 384–391 promote to
area flags 64–70 (388→68 Boo).

## 0. Verdicts (read this first)

| Item | Verdict |
|---|---|
| World-map cursor for Boo Manor | **VAR108=5** — dispatch case 5 at `0x080d0019` → LOAD scene 5, ungated. The gate is the D-pad cursor-move native (FLAG68 destination test + transition-table selection). |
| Area-flag gate | **Area flag 68.** No script writer exists for it anywhere in the ROM; it is set only by the promotion routine `0x08032b3c` from pending flag 388. Pending 388 has exactly one write: the couple-7 award (`0x0808180b`, already done live 2026-11-10 ~15:47). **The AP item 9104 sets nothing in-game** (Client.py: Access items are logic-only). Whether area flag 68 is set in the live lineage is **unverified — live check #1**. |
| Natural landing | **5/1** (entrance / Ham-Swap shop). 5/0 router `0x08099dcc`: VAR15==0 (or >37) falls through the SWITCH to RELOAD 1. VAR15=k → RELOAD k, so the var15 holder trick works (VAR15=7 → 5/7, VAR15=3 → 5/3 — but see the VAR40 caveat in §2.5). |
| Couple numbering conflict | **RECONCILED — both numbers are real, in different systems.** AP couple id is **11** ("Go-P Hamster and Closet Girl", `couples.json` id 11, `location_id` 11). MEMORY.md's "15" is the in-game award selector **VAR79=15** (`SETVAR var121=15` at `0x0809c004`, sole VAR79=15 site ROM-wide). The pickup note's "AP 11" is correct. |
| Couple 11 resolution flag | **None clean** (as in `boo_static` §1.1). `couples.json` lists `[102]` — the Dingding learn flag — and that proxy is **sound**: `SETVAR var118=32` (Dingding) has exactly **one** site ROM-wide, `0x0809c0a1`, inside the award tail. FLAG102 flips only when the award runs. |
| Couple 11 chain | Fully traced statically: 5/33 Silver Card (VAR148=1) → 5/7 dresser-quiz top tier (VAR148=2) → enter 5/3 **from 5/7** (VAR40==7) → award (VAR79=15, FLAG102 proxy). VAR148 has exactly 3 writers ROM-wide. The 5/7 drawer contents are **re-rolled on every 5/7 entry** (OP50 rolls in the entry sub) — the tier-6 drawer is random per entry, live-only. |
| 5/7 entry (dresser quiz) | Reachable two ways: (a) **5/14 sel-7, D-pad Up** in the input poll (`0x080a22b8`–`0x080a22fa` → RELOAD 7); (b) VAR15=7 holder on the world map → 5/0 router → RELOAD 7. No other room RELOADs 7; the 5/0/exit menus do not offer 7. |
| Boo word lessons | **11 sites**, all traced (audit + `boo_static` §4); two re-verified fresh this pass by whole-ROM census: Dingding (var118=32, sole site `0x0809c0a1`) and Go-P (var118=16, sole site `0x080af880`). Genuine gates: only the award-coupled lessons and Go-P's VAR159!=4 menu condition. |
| Data note (not traced further) | `locations.json` labels the Go-P lesson (id 116) region **'Fun Land'** — wrong, it is Boo 5/32 (same mislabel class as Heyhoo/Zuzuzu). `couples.json` lists couple 11 `required_words: ['Hamlift']`, which does not match the traced chain (Nok-Nok is the quiz word; Hamlift belongs to the Strong Couple chain) — open data question. |

## 1. Boo Manor world-map entry

### 1.1 The dispatch: VAR108=5 → LOAD scene 5 (verified fresh, `boo_a2.py`)

World-map dispatch at `0x080cffa5`: `SEL=VAR108`, `SWITCH n=7`
(targets `0x080cffd5`, `0x080cffe6`, `0x080cfff7`, `0x080d0008`, `0x080d0019`,
`0x080d002a`, `0x080d003b`; SWITCH indexes table[SEL−1], so case index 4 = VAR108 5):

```
VAR108=1 -> 0x080cffd5: SETWORDVAR var34=142, var35=50,  CALL 0x080d004c, LOAD scene 1
VAR108=2 -> 0x080cffe6: SETWORDVAR var34=172, var35=16,  CALL 0x080d004c, LOAD scene 2
VAR108=3 -> 0x080cfff7: SETWORDVAR var34=120, var35=89,  CALL 0x080d004c, LOAD scene 3
VAR108=4 -> 0x080d0008: SETWORDVAR var34=46,  var35=105, CALL 0x080d004c, LOAD scene 4
VAR108=5 -> 0x080d0019: SETWORDVAR var34=180, var35=101, CALL 0x080d004c, LOAD scene 5
VAR108=6 -> 0x080d002a: SETWORDVAR var34=78,  var35=40,  CALL 0x080d004c, LOAD scene 6
VAR108=7 -> 0x080d003b: SETWORDVAR var34=34,  var35=28,  CALL 0x080d004c, LOAD scene 7
```

(var34/var35 = the world-map cursor pixel position for the area icon; the
`CALL 0x080d004c` is the shared load-scene setup.) The dispatch reads only
VAR108 — **no flag gate on the A-press itself**, same as every other cursor.
The gate is upstream, in the cursor move.

### 1.2 The D-pad gate: area flag 68 + transition-table selection

Per `worldmap_cursor_table_2026-11-07.md` (not re-derived here; its mechanism
is cited, not re-proven), the cursor-move native `0x08032a74` allows a move
only if (a) the transition table selected by the **count r6 of area flags
64–70 set** contains a nonzero entry for (current cursor, direction), and
(b) the destination test `FLAG(next + 63)` passes — for cursor 5, **FLAG68**.

Transition tables (ROM `0x084a76d8`–`0x084a7798`, via pointer table `0x086cb250`);
rows are [Right, Left, Up, Down]:

| Table | r6 | Row 2 | Row 3 | Row 5 |
|---|---|---|---|---|
| A2 | 4 | [0,1,0,1] | [1,4,1,0] | all 0 — **no 5 anywhere** |
| A3 | 5 | [0,1,0,**5**] | [**5**,4,1,0] | [0,3,1,0] |
| A4 | 6 | [0,1,0,**5**] | [**5**,4,1,0] | [0,3,1,0] |
| A5 | 7 | [0,1,0,**5**] | [**5**,4,1,0] | [0,3,2,0] |

So with area flag 68 set (r6≥5), the D-pad routes into cursor 5 are:
**cursor 2 + Down → 5**, or **cursor 3 + Right → 5**. From 5: Left → 3, Up → 1
(A3/A4; A5 row 5 Up = 2). With r6=4 (i.e. only flags 64–67 set, 68 clear),
table A2 is selected and **cursor 5 is unreachable by D-pad at all**, and the
destination test would fail anyway.

**Live consequence.** The 10:45 pre-flight (2026-11-10) read the area-flag byte
`0x03002178 = 0x8f` — flags 64, 65, 66, 67 set (plus flag 71, bit 7). That was
*before* the couple-7 award. Whether flag 68 (bit 4, `0x10`) has been set since
is **not recorded anywhere — live check #1** (see §4). If it is 0, do not waste
D-pad presses on cursor 5: the table cannot propose it.

### 1.3 How area flag 68 gets set — and why the award alone does not prove it

- **Pending flag 388: exactly one write ROM-wide** (fresh census, `boo_e.py`):
  `FLAG388=1` at `0x0808180b`, in the couple-7 (Robot/Inventor) award in Fun
  Land 3/17. Done live 2026-11-10 ~15:47 (FLAG388=1 read live; AP confirmed
  "Boo Manor Access").
- **Area flag 68: zero script writers ROM-wide** (fresh census). Area flags are
  set only by the promotion routine `0x08032b3c` (native; `wct` §5), which loops
  r4=0..7, tests pending flag 384+r4, and sets area flag 64+r4 for each set one.
  Its single NATIVE call site is `0x080d00b6`, inside fragment `0x080d009e`
  (FLAG393=1, var96=0, CALL `0x080cfe63`, var34=0, CALL `0x080d00b6`, RET).
  Fragment `0x080d009e` has exactly 4 CALL sites, all in Clubhouse code:
  `0x0804f9d2`, `0x0804fe60`, `0x08052c39`, `0x08052cc0` — unlock/banner code
  near the pending-flag ladder (`0x08051ad3`) and area-flag ladder (`0x08051ae9`).
- **The couple-7 award tail does NOT call the promotion fragment.** Traced the
  tail from `0x0808180b` through `0x08081b69` (`JMP 0x080807a5`, back to the 3/17
  main loop): texts, CALLs, `SETVAR var121=11` at `0x08081a96`, award routine
  `CALL 0x080d0fb0` — no CALL to `0x080d009e` or `0x080d00e4` anywhere in it.
- **The variant-2 unlock fragment does not promote either.** Fragment
  `0x08081eea` (`CALL 0x080d00e4`, …) has **no CALL/JMP/SWITCH/BR refs at all**
  in the static graph (orphaned as far as this pass can tell) and, in any case,
  `0x080d00e4` calls NATIVE `0x08032cb9` and (via `0x080d010a`) NATIVE
  `0x08032bad` — Capstone disassembly (`boo_n.py`) shows the former is a
  4×0x68-byte struct copy and the latter a cursor/sprite-positioning helper
  (reads a byte var, indexes an (x,y) table, calls `0x08008f60`/`0x08009054`);
  neither is the promotion routine. The `wct` report's description of
  `0x080d00e4` as an "unlock-fragment variant" is not contradicted, but its
  contents are **not** a promotion path.
- **The AP item 9104 sets nothing in-game.** `Client.py` (~line 290, verified
  this pass): "Anything else (e.g. Access items) is logic-only by design: the
  client ignores it on receipt, because in-game the player already did the
  check that unlocks the area." So the server-side unlock and the in-game area
  flag are decoupled; the in-game flag depends entirely on the vanilla
  promotion having run since FLAG388 was set.
- **When does promotion run, then?** Open (minor). The four `0x080d009e` call
  sites are Clubhouse code, and the world-map entry path contains the
  FLAG393/VAR96 check fragment `0x080d0065` (single CALL site `0x080cfecd`, in
  scene-10 code just before the world-map loop) — but the fragment it calls
  does not itself invoke promotion. Best hypothesis (labelled, medium
  confidence): promotion runs when the player returns to the Clubhouse / talks
  through the Clubhouse unlock sequence after a reunion, as it evidently did
  for FLAG386→66 (Fun Land area flag was set in this lineage). The live
  session should first **read** flag 68; if 0, the next things to try are
  re-entering the world map and returning to the Clubhouse (cursor 1) to see
  whether the flag flips. Fallback is direct injection of area flag 68
  (precedent: area flags have been injected in this lineage before; the
  `funland_workaround` holder forced FLAG386). Do **not** inject pending flag
  388 — it is already 1.

### 1.4 The 5/0 router: natural landing 5/1, VAR15 routing (verified fresh)

5/0 entry `0x08099dcc` (`boo_b.py`, `boo_b2.py`):

```
0x08099dcc: CALL 0x080cbf80        ; BR var127>=1 -> RET; else FLAG272=0, FLAG409=0
0x08099dd1: SETVAR var40=0
0x08099dd5: BR var15>=1 -> 0x08099e36
0x08099ddf: BRFLAG flag2 sense=0 -> 0x08099e36
0x08099de7: CALL 0x084a9f14 ...    ; (VAR15==0 AND FLAG2==1 only)
0x08099e0a: MENU count=6 items=[156, 157, 158, 159, 160, 161] pred@0x084aab54
0x08099e14: SWITCH n=6 -> [0x08099ed3, 0x08099ee7, 0x08099eef, 0x08099efd, 0x08099f0d, 0x08099f01]
          ;   = RELOAD 1, 9, 13, 20, 26, 22 (6th sets var40=18 first)
0x08099e34: LOAD scene 0           ; unreachable fall-through
0x08099e36: SEL=VAR15
0x08099e39: SETVAR var15=0
0x08099e3d: SWITCH n=37 -> [RELOAD 1, RELOAD 2, ..., RELOAD 37] in order
          ;   fall-through (VAR15==0 or >37) -> 0x08099ed3 = RELOAD 1
```

Notes:

- **FLAG2 has no writer in the shipped ROM** (standing fact, `flag2_trace_2026-11-07.md`),
  so the `BRFLAG flag2 sense=0` at `0x08099ddf` is always taken in vanilla and
  the 6-item menu is **dead code** — same pattern as the Fun Land 3/0 router.
- The SWITCH at `0x08099e3d` is 150 bytes long (2+4×37), so its fall-through
  address is `0x08099ed3`, which holds RELOAD 1 — exactly as in the 3/0 router,
  where the fall-through is RELOAD 2 (`c7` §5.2). **Natural landing with
  VAR15==0 is therefore 5/1.**
- VAR15=k (1..37) → RELOAD k (SWITCH indexes table[SEL−1]). The **var15 holder
  trick works here exactly as in Fun Land**: hold VAR15=7 while on the world
  map → LOAD scene 5 → RELOAD 7 (5/7); VAR15=3 → 5/3; VAR15=32 → 5/32, etc.
  The holder must stop when the scene leaves the world map (established
  gotcha: a holder outliving the router dispatch breaks the transition).
- The 5/0 entry sets **no** area-flag check: once LOAD scene 5 has happened,
  the router is ungated.
- The shared exit-menu subroutine `0x08099f35` (called from every room's
  var96==4 path) offers a 9-item menu `[156..161, 95, 96, 103]`: items 156–161
  set `var15 = {1, 9, 13, 20, 26, 37}` + `var96=1` (→ LOAD scene 5 → router →
  that room); 95 → var96=2 (Boutique, `CALL 0x0804e2fc`); 96 → var96=3
  (cancel); 103 → var96=4 (→ LOAD scene 10, world map). **5/7 is not among
  the hub-menu destinations.** The per-room exit dispatch is
  VAR96=1 → LOAD scene 5 (hub), =2 → Boutique, =3 → cancel, =4 → LOAD
  scene 10 (verified in 5/14: `0x080a1d11`/`0x080a1d18`/`0x080a1d22`/`0x080a1d27`).

## 2. The Boo Manor couple: Go-P / Closet Girl

### 2.1 Numbering reconciliation (verified from the data + world code)

| Number | System | Evidence |
|---|---|---|
| **11** | AP couple id / AP location id | `couples.json`: `{"id": 11, "name": "Go-P Hamster and Closet Girl", "area": "Boo Manor", "location_id": 11, "required_words": ["Hamlift"], "resolution_flags": [102], ...}`. `Locations.py` builds couple locations as `"{name} Reunited"` with `code = location_id` — so the AP check is **"Go-P Hamster and Closet Girl Reunited", code 11**. |
| **15** | In-game award selector (VAR79) | `SETVAR var121=15` at `0x0809c004` (sole VAR79=15 site ROM-wide, fresh census). VAR79 is byte var 121 (`0x02003a09`). The `boo_static` / MEMORY "couple 15" / "sel 15" labels refer to this selector and to the 5/3 entry-cutscene award. |

**The pickup note's "AP 11" is correct for the AP numbering; MEMORY.md's "15"
is the in-game selector, not an AP id.** No data change is needed; the two
numbers coexist (as with couple 7: AP id 7, VAR79=11 at `0x08081a96`).

Caveat: `couples.json` lists couple 11 `required_words: ['Hamlift']`. The
traced chain (§2.3) uses **Nok-Nok** (dresser quiz) and no Hamlift anywhere;
Hamlift (word 12) is the Strong Couple (couple 10) chain word (5/14 sel-6,
`0x080a2226`). The `required_words` entry looks like a data error (or a
placeholder) — flagged as an open data question, not resolved here.

### 2.2 Resolution flag: none clean; the [102] proxy is sound

- `boo_static` §1.1: no clean resolution flag — FLAG677 has 6 writes, FLAG676
  has 12, FLAG258 has 65 (fresh censuses this pass confirm: 676 → 12 writes,
  677 → 6, 258 → 65). Selector (VAR79=15) + loves increment only, in-game.
- `couples.json` `resolution_flags: [102]` = the **Dingding learn flag**
  (word 32 + 70 = 102). Verified fresh this pass: `SETVAR var118=32` has
  exactly **one** site in the whole ROM, `0x0809c0a1`, inside the couple-11
  award tail (§2.3). Dingding is taught nowhere else. So FLAG102 flips if and
  only if the award runs — the proxy is sound, and the client detects it via
  the `resolution_flags` scan (`Client.py` ~476–510). This is the same class
  as the FLAG102/147 proxies already in use (Lovedove 147, Dingding 102).

### 2.3 The chain (verified fresh this pass unless noted)

Stage var **VAR148** (whole-ROM SETVAR census, fresh — exactly 3 writers):

| Value | Site | Room / meaning |
|---|---|---|
| 1 | `0x080b04d9` | 5/33, Silver Card prize (mirror game, first claim) |
| 2 | `0x0809ea66` | 5/7, dresser-quiz top tier |
| 3 | `0x0809c156` | 5/3, award tail |

**Stage 1 — Silver Card (5/33).** Mirror room 5/33, entry `0x080afe00`,
main-loop `SWITCH n=11` at `0x080afe43`. The Tack-Q prize handler at
`0x080b04b1` branches on **VAR450** (mirror-ghost win counter; whole-ROM
writers only in 5/33: 0@`0x080aff27`, 1@`0x080aff5e`, 2@`0x080aff67`,
3@`0x080aff70`):

```
VAR450==0 -> FLAG185=1 (Silver Card), SETVAR var159=3, SETVAR var148=1,
            var9=31, TEXT 0x0846c644 "You got [v2][f6 ff]!"
VAR450==1 -> 20 seeds (SETWORDVAR var6=20, CALL 0x084aafab)
VAR450>=2 -> 1 rock, type 9 (VAR450!=3) or 16 (VAR450==3)
```

So the **first** mirror prize claim yields the Silver Card + VAR148=1.
Which SEL starts the mirror game / how VAR450 increments per win is **not
pinned statically** — live-only (entity dump in 5/33 + play the game once and
watch VAR450). The handler itself (`0x080b04b1`–`0x080b04f9`) is confirmed
fresh this pass.

**Stage 2 — dresser quiz top tier (5/7).** Room 5/7, entry `0x0809e4a0`
(`CALL 0x0809ecc2`, `CALL 0x0809ed3f`, `CALL 0x0809eaf5`, `JMP 0x0809eb22` —
intro texts + Yep/No menu, then the quiz). Five drawers, each opened with
**Nok-Nok (word 33)** — single-item menus `[33]` in the sel-3..sel-7 handlers
(`0x0809e67c`, `0x0809e6d1`, `0x0809e726`, `0x0809e77b`, `0x0809e7d0`) — each
sets VAR96=drawer index, `SEL=byteVAR164/165/166/167/169`, and jumps to the
prize `SWITCH n=7` at `0x0809e82c` (targets `0x0809e8cf`, `0x0809e8ef`,
`0x0809e90f`, `0x0809e92f`, `0x0809e974`, `0x0809e9b9`, `0x0809e9fe`):

| Drawer-content value | Prize |
|---|---|
| 0 | 3 seeds |
| 1 | 5 seeds |
| 2 | 10 seeds |
| 3 / 4 / 5 | 1 rock, types 18/27/28 |
| **6** | **VAR148=2** (`0x0809ea66`, text `0x084920dc`) — the Go-P chain step |

Tier-6 handler verified fresh: `0x0809e9fe` → … → `0x0809ea51` (TEXT
`0x084920dc`) → `0x0809ea66: SETVAR var148=2`. The quiz host recognises stage
1: at `0x0809ebf4`, `BR byteVAR148==1 -> 0x0809ec1c` (Silver-Card-holder line,
text `0x08491e46`) — verified fresh.

**Drawer contents are re-rolled on every 5/7 entry** (new finding, medium-high
confidence): the 5/7 entry sub `0x0809ecc2` resets FLAG684 and vars 420–425 to
0 and then executes three `OP50` (random-var) ops at `0x0809ece8`/`0x0809ecf0`/
`0x0809ecf8` (with a `BR wordvar11>=50` branch). This is the mechanism
`boo_static` §3.5 could not find (it searched for SETVAR writers of
VAR164–167/169; the contents are produced by the OP50 rolls at entry, not by
SETVAR). Live consequence: **the tier-6 drawer is random per entry** — try all
five drawers; if none yields tier 6, leave and re-enter 5/7 to re-roll. The
exact roll→drawer mapping is undecoded (live-only).

**Stage 3 — the award (5/3, entry cutscene).** Room 5/3, entry `0x0809bb50`
(verified fresh):

```
0x0809bb50: CALL 0x0809c3bd
0x0809bb55: CALL 0x0809c3ca        ; setup sub (below)
0x0809bb5a: BRFLAG flag676 sense=1 -> 0x0809bde1   ; the cutscene
0x0809bb62: PLAYERLOOP ... SWITCH n=8 (main loop)
```

Setup sub `0x0809c3ca` (verified fresh): branches on VAR40 (7/34/4 skip a
block), then at `0x0809c490`: `BR var40==7 -> 0x0809c49f`, where
`0x0809c49f: FLAG676=1`; then `CALL 0x0809c6c1`, RECORDS, `0x0809c4e2:
SETVAR var40=3`, `FLAG3=0`, RET. So **FLAG676=1 is set exactly when the
player arrived from 5/7** (VAR40 is the previous-room stamp; see §2.5).
Cutscene `0x0809bde1` (verified fresh):

```
BR var148==2 -> 0x0809be97   ; the award path
BR var148>=3 -> 0x0809be43   ; repeat text 0x084915bb, back to loop
fall-through (var148 0/1) -> same repeat text, back to loop — no award
```

Award path `0x0809be97` → `0x0809bf62`: texts `0x08491600` ("I have no idea…
What could have happened…?"), `0x0849162d`, `0x08491646`, `0x084916b3`,
`0x084916bd`; prelude `CALL 0x084aabe4` at `0x0809bfff`; **`SETVAR var121=15`
at `0x0809c004`**; `FLAG258=1`; award routine `CALL 0x080d0fb0` at
`0x0809c01e`; `SETVAR var41=3`. Award tail (verified fresh, `0x0809c008`–
`0x0809c16d`): Dingding lesson inline — `BRFLAG flag102 sense=1 ->
0x0809c0df` (skip if learned); `FLAG233=1`; `CALL 0x084aadf7`;
**`SETVAR var118=32` at `0x0809c0a1`**; `CALL 0x080d01c4`; "You learned"
text `0x0846c67d`; then `SETVAR var148=3` at `0x0809c156`, **`SETVAR var159=4`
at `0x0809c15a`**, **`FLAG677=1` at `0x0809c15e`**, `BR wordvar14==20 ->
0x080dc4a1` (shared tail → LOAD scene 10) else `JMP 0x0809bb62` (main loop).

### 2.4 VAR159 — the 5/32 stage var (verified fresh)

Whole-ROM SETVAR census: VAR159 writers are 1@`0x080af26b`, 2@`0x080af574`,
3@`0x080b04d5` (5/33 Silver Card, alongside VAR148=1), 4@`0x0809c15a`
(award tail). The 1→2 steps happen on **5/32 entry**: entry `0x080af1b0`
calls `0x080af25c` (`BR var159==0 -> 0x080af26b: SETVAR var159=1`) and
`0x080af4e7` (`BR var159==1 -> 0x080af4f2`: cutscene → `SETVAR var159=2` at
`0x080af574`). So entering 5/32 the first time advances VAR159 0→1→2 in one
visit; the Silver Card advances it to 3; the award to 4. VAR159 gates the
**Go-P word lesson**, not the couple award: in 5/32, sel-5 handler
`0x080af463` does `BR var159==4 -> 0x080af49b` (plain 4-item menu `[1,2,3,4]`);
otherwise it offers the 6-item menu `[1,2,3,4,71,0]` at `0x080af472`
(pred@`0x080afd60`), whose item 5 = **Thump-P (word 71)** → `0x080af821`
(`BRFLAG flag86 sense=1 -> skip`; `CALL 0x080af86f` lesson sub;
`SETVAR var118=16` at `0x080af880` — **sole var118=16 site ROM-wide**, fresh
census). So the Go-P lesson is available in 5/32 any time before the award
(VAR159!=4) — it is not itself a couple-chain step.

5/32 main loop: `SWITCH n=6` at `0x080af1ee` → SEL 1..6 =
`0x080af3a2`, `0x080af402`, `0x080af423`, `0x080af449`, `0x080af463` (sel-5,
Go-P lesson), `0x080af4c1`. Entry cutscenes at `0x080af1b0`–`0x080af1ba`.

### 2.5 VAR40 stamping — the award requires a genuine 5/7→5/3 arrival

Fresh census of `SETVAR var40` in scene 5: every room's entry stamps its own
number exactly once (5/1→1 at `0x0809a36a`, 5/2→2 at `0x0809b32b`, 5/3→3 at
`0x0809c4e2`, 5/4→4 at `0x0809d7a0`, 5/5→5, 5/6→6, **5/7→7 at `0x0809ee4f`**,
5/9→9, …, 5/32→32 at `0x080af351`, 5/33→33 at `0x080b0467`, 5/34→34 at
`0x080b0fff`, 5/37→37 at `0x080b1b69`). The 5/0 router stamps var40=0
(`0x08099dd1`). Therefore:

- Entering 5/3 by RELOAD 3 **from 5/7** leaves VAR40==7 at the 5/3 setup
  test → FLAG676=1 → award cutscene (given VAR148==2).
- Entering 5/3 via a **VAR15=3 holder** (world map → 5/0 router → RELOAD 3)
  leaves VAR40==0 → FLAG676 stays 0 → **no award**, only the main loop.
  The holder shortcut does NOT work for the award entry. The 5/7→5/3 leg
  must be walked through the room graph (5/7's only exit is RELOAD 3).

### 2.6 Room route for the chain (from the room graph, `boo_static` §2)

```
5/1 → 5/2 (SEL 2, RELOAD 2) → 5/4 → 5/3 → 5/34 → 5/32 → 5/33   (Silver Card)
5/33 → 5/32 → 5/34 → 5/3 → 5/4 → 5/11 → 5/10 → 5/14 → 5/7      (quiz)
5/7 → 5/3                                                        (AWARD)
```

Per-room RELOAD edges (DFS, `boo_static` §2 + fresh spot-checks): 5/1→2;
5/2→1,4; 5/3→34,4 (SEL 2/4 → RELOAD 34, SEL 3/5 → RELOAD 4 — each via a
2-way SWITCH whose branch condition, `CALL 0x084aa6ab`/`0x084aa6e6`, is
undecoded; live-only); 5/4→11,2,3,5; 5/34→3,32; 5/32→33,34; 5/33→32;
5/10→11,14,37; 5/11→10,12,4; 5/14→10 (plus sel-7 → 5/7, §2.7); 5/7→3.
Every room also has LOAD scene 10 (world map) and LOAD scene 5 (hub) via the
exit menu (§1.4). 5/14 sel-7 is the only in-graph way into 5/7 (see §2.7);
the VAR15=7 holder is the only other way.

### 2.7 How 5/7 is entered: 5/14 sel-7 (Up) — verified fresh

A whole-ROM scan for RELOAD 7 found only three live candidates in/near scene 5,
and two are in other scenes (the `0x080992c4` one is Sunny Peak 2/7 code; the
`0x080b1e80` one is the Wild Woods 6/0 router table). The scene-5 one is in
5/14: the sel-7 handler at `0x080a22b8` (5/14 main-loop `SWITCH n=10` at
`0x080a1cc3`, SEL 7 → `0x080a22b8`):

```
0x080a22b8: NATIVE 0x08049859
0x080a22bd: op23 [0x0805749c]  ; word var 67 = (word var 0) & 1    (A)
0x080a22c2: op22 -> 0x080a234b  ; if A: open the 4-item menu (stay in 5/14)
0x080a22cb: op23 [0x080574ac]  ; & 8    (Start)
0x080a22d0: op22 -> 0x080a2018  ; if Start: lesson/award tail fragment
0x080a22d9: op23 [0x080574b4]  ; & 4    (Select)
0x080a22de: op22 -> 0x080a203b  ; if Select: award-routine fragment
0x080a22e7: op23 [0x080574bc]  ; & 0x40 (D-pad Up, held)
0x080a22ec: op22 -> 0x080a22fa  ; if Up held: the transition fragment
0x080a22f5: JMP 0x080a1c94      ; else back to the main loop
0x080a22fa: CALL 0x08057240, CALL 0x0805727e, SETWORDVAR var34=16, var35=72,
          CALL 0x084ac99a, SETWORDVAR var36=16, var37=72, CALL 0x084aca30,
          CALL 0x084a9fcc, RELOAD 7     ; -> 5/7
```

So the 5/14 sel-7 interaction is an input poll (NATIVE `0x08049859` +
op23/op22 chain): **D-pad Up held → RELOAD 7 (5/7)**; A → the 4-item word
menu. Which NPC/tile is sel-7 in 5/14 is **live-only** (needs a 5/14 entity
dump; the tile/NPC records are not in the attr blob). The other two Boo
couples share 5/14/5/16 (Strong Couple sel-9/10 Libert-T at `0x080a272a`/
`0x080a2c4a`, 8-item menu `[1,2,3,4,45,0,65,0]`, item 7 → award `0x080a2800`,
VAR79=12 — verified fresh; its menu predicate `pred@0x080a3140` remains
undecoded, per `boo_static` §1.2).

## 3. Boo Manor word lessons (11)

From `word_lesson_audit_2026-11-08.md` + `boo_static` §4. "Gate" = what must
hold besides the word's own learn flag (word N + 70). Two sites re-verified
fresh this pass by whole-ROM census (Dingding, Go-P — marked ★).

| Word | Id | Flag | Site | Room | Trigger / gate |
|---|---|---|---|---|---|
| Dingding | 32 | 102 | `0x0809c0a1` ★ | 5/3 | Coupled to the couple-11 award tail (§2.3). Gate: the award's gates (VAR148==2 + arrival from 5/7). Sole var118=32 site ROM-wide. |
| Thump-P | 71 | 141 | `0x0809ce2c` | 5/4 | NPC cutscene in 5/4 (VAR426=1 at `0x0809cde8`). Gate: only learn flag 141. |
| Hamspar | 31 | 101 | `0x080a0c14` (sub `0x080a0bf6`) | 5/11 | Lesson sub; FLAG674=1 set alongside. Gate: only learn flag 101. |
| Flipflop | 55 | 125 | `0x080a2d3a` (sub `0x080a2d20`) | 5/14 | Called from the Strong Couple (couple 10) award cutscene (`CALL 0x080a2d20` at `0x080a2b90`). Gate: the couple-10 award's gates (VAR151 chain + Libert-T menu). |
| Nok-Nok | 33 | 103 | `0x080a40d1` (sub `0x080a40b7`) | 5/15 | 5/15 NPC handler; exact SEL not established. Gate: only learn flag 103. |
| Pushie | 34 | 104 | `0x080a4127` (sub `0x080a410d`) | 5/15 | Same room/handler family. Gate: only learn flag 104. |
| Nopookie | 52 | 122 | `0x080a417d` (sub `0x080a4163`) | 5/15 | Same room/handler family. Gate: only learn flag 122. |
| Stead-E | 30 | 100 | `0x080a5422` (sub `0x080a5408`) | 5/16 | Called from the Howdy/Dexter (couple 12) award tail (`CALL 0x080a5408` at `0x080a5338`). Gate: the couple-12 award's gates (FLAG327 + VAR158==4). |
| Hardihar | 54 | 124 | `0x080aa147` | 5/24 | 5/24 NPC handler; exact SEL not established. Also has a Fun Land 3/11 site (`0x0807a45f`). Gate: only learn flag 124. |
| Perksie | 53 | 123 | `0x080aba5a` (inline `0x080aba36`) | 5/26 | 5/26 NPC handler. Gate: only learn flag 123. |
| Go-P | 16 | 86 | `0x080af880` ★ (sub `0x080af86f`) | 5/32 | Called from the 5/32 sel-5 menu item 5 = **Thump-P (word 71)** handler at `0x080af821`. The Thump-P item is offered only when **VAR159!=4** (`BR var159==4 -> 0x080af49b`, plain menu) — i.e. before the couple-11 award. Sole var118=16 site ROM-wide. |

All use the standard lesson pattern (`BRFLAG` learn-flag → skip; `FLAG233=1`;
`CALL 0x084aadf7`; `VAR118=N`; `CALL 0x080d01c4`; `CALL 0x084aae46`;
"You learned [word]!" text `0x0846c67d`). No other gates were found; none
were invented. Open items carried from `boo_static` §6: the 5/15 lesson SELs,
the 5/24 Hardihar SEL, and the 5/14 Libert-T menu predicate (`pred@0x080a3140`).

Other Boo Manor facts worth carrying (from `boo_static`, not re-verified):
Moonlight (5/31 piano quiz, 4/4 correct) is resolvable via **FLAG327**
(single-write at `0x080aef95`, never cleared) — still needs a user decision.
FLAG389 (5/30 Nopookie cutscene, `0x080ad75d`) is the Wild Woods unlock
(pending 389 → area flag 69); the 5/30 8-item menu needs FLAG435=1. 5/23 →
LOAD scene 3 (Boo→Fun, sets FLAG458=1, var15=11, var108=3). 5/5 and 5/34 →
LOAD scene 9 (Boutique).

## 4. Live instructions for the next live session

**Starting point:** 3/17 free roam, checkpoint `funland-317-couple7-2026-11-10.State`
(md5 16d80251), instance 1, AP link up. Do not touch instance 1's ROM/repo.

### 4.1 Route to the world map (already verified live 2026-11-10)

1. 3/17 → 3/1: SEL=1 front strip, row 37, cols 16–24 — pin (c,40)+X
   (pin one row south, facing north), c in {6,10,14,34,38,42,46}; the hit shows
   no menu and sub 17→1. (X-press on those tiles opens a generic menu if the
   pin is wrong; pin OFF + immediate X-press fires the exit.)
2. 3/1 → 3/2: walk east to col 46 (SEL=2).
3. 3/2 → world map: walk south onto row 37 (SEL=1) → LOAD scene 10,
   sub 3, pc `0x080cfe34`.
4. Save a world-map checkpoint on arrival (explicit keydown shift + F4 +
   keyup shift; verify QS4 md5 changed) before proceeding — the #57 loss
   was a world-map arrival that was never saved.

### 4.2 On the world map — verify BEFORE pressing A on cursor 5

Run a reader script (one-shot, like `read_wm_a.lua`) and confirm **all three**:

1. **Area flag 68 = 1** — byte `0x03002178`, bit 4 (`0x10`). This is the
   single most important read of the session. If 0: **do not D-pad toward
   cursor 5** (table A2 cannot propose it). Try in order: (a) re-enter the
   world map from the Clubhouse (cursor 1) and re-read — the promotion
   callers are Clubhouse code; (b) if still 0, inject area flag 68 directly
   (precedent: area flags injected before in this lineage). Do not inject
   pending flag 388 — it is already 1.
2. **VAR108** (byte `0x020039fc`) and **VAR15** (`0x0200399f`) — expect VAR15==0
   on a natural arrival. If VAR15!=0, clear it first (or use it deliberately:
   VAR15=7 → 5/7 direct, but see §2.5 — the award needs the genuine 5/7→5/3
   leg, so do not use a VAR15=3 holder for the award entry).
3. Also record the area-flag byte as a whole (`0x03002178`) for the log.

Then move the cursor: with flag 68 set (r6≥5, table A3/A4/A5), from **cursor 2
press Down once → 5**, or from **cursor 3 press Right once → 5**. RAM-verify
VAR108=5 after the move (D-pad on the world map is unreliable — verify every
move), then **A with a 2.0s hold** → LOAD scene 5 → **5/1** (natural landing,
VAR15==0). Verify: scene 5, sub 1, pc near `0x0809a06c`.

### 4.3 First room: 5/1 (entrance / Ham-Swap shop)

First three things to verify live, in order:

1. **Arrival state:** subscene 1, spawn cell, pc. Check FLAG314 (Ghost Night
   entry flag, single write in 5/2) and VAR142: 5/1 entry does `BRFLAG flag314
   sense=0 -> skip; BR var142==1 -> 0x0809ae73` (sets var142=2 + cutscene).
   In this lineage FLAG314 is expected false — if the cutscene plays, note it
   and let it run; it is the Ghost Night intro, not the Boo chain.
2. **5/1 → 5/2 exit:** SEL 2 → RELOAD 2 (`0x0809a497` fragment, RELOAD 2 at
   `0x0809a504`). Entity-dump 5/1 first (NPC records are not in the attr
   blob), then pin+X the SEL-2 tile/NPC. (SEL 1 in 5/1 → LOAD scene 10, the
   way back to the world map — do not mistake it for the exit.)
3. **Save the 5/1 checkpoint** (named backup + `current_state.txt`) once the
   arrival is confirmed — Boo Manor has no checkpoint yet.

### 4.4 After 5/1 — the chain in live order

1. 5/1 → 5/2 → 5/4 → 5/3 → 5/34 → 5/32 (entry cutscenes advance VAR159
   0→1→2 — verify VAR159 reads 2 on arrival) → 5/33.
2. In 5/33: entity-dump, find the mirror-game SEL, play until the first
   Tack-Q prize claim → verify **FLAG185=1 (Silver Card), VAR148=1,
   VAR159=3**. (If the prize is seeds/a rock instead, VAR450 was already ≥1 —
   note it; the Silver Card is only the VAR450==0 tier.)
3. 5/33 → 5/32 → 5/34 → 5/3 → 5/4 → 5/11 → 5/10 → 5/14. In 5/14: entity-dump,
   find the sel-7 NPC, X-press it, then **D-pad Up (hold) in the input poll**
   → RELOAD 7 → 5/7. (A opens the word menu instead — do not press A
   expecting the transition.)
4. In 5/7: let the intro run (FLAG348 first-entry text, Yep/No menu). Then
   Nok-Nok each of the five drawers (sel-3..sel-7) and watch for the tier-6
   text (`0x084920dc`) / **VAR148=2**. If no drawer yields tier 6, leave
   (5/7 → 5/3) and re-enter 5/7 — contents re-roll per entry (§2.3).
5. 5/7 → 5/3 (RELOAD 3, the room's only exit). On 5/3 entry, verify
   **VAR40==7** (previous-room stamp) and **FLAG676=1** before the cutscene
   fires; the award cutscene should play automatically (VAR148==2). Watch
   for VAR79=15, then **FLAG102=1** (Dingding learned — the AP proxy) and
   VAR148=3 / VAR159=4 / FLAG677=1 in the tail. Save a checkpoint the moment
   FLAG102 flips (AP should confirm "Go-P Hamster and Closet Girl Reunited").
6. Do **not** use a VAR15=3 holder for step 5 — it arrives with VAR40==0 and
   the award will not fire (§2.5).

### 4.5 What remains live-only (do not guess these)

- SEL tile/NPC positions in every Boo room (5/1 SEL-2, 5/2/5/4/5/3 exits,
  5/34/5/32/5/33 transitions, 5/10/5/11/5/14 route, 5/14 sel-7 NPC,
  5/33 mirror-game SEL, 5/7 drawer NPCs, 5/15/5/24/5/26 lesson NPCs).
- Area flag 68 in the live lineage (§1.3) and what (if anything) flips it
  after the couple-7 award.
- Which 5/7 drawer is tier 6 on a given entry (random per entry).
- The 5/3 SEL 2/3/4/5 branch conditions (`CALL 0x084aa6ab`/`0x084aa6e6`
  return values) and the 5/14 Libert-T menu predicate (`pred@0x080a3140`).
- The exact live spawn cell in 5/1 and the 5/1→5/2 SEL-2 tile.
- Whether FLAG314/VAR142 fire a cutscene on first 5/1 entry in this lineage.

## 5. Probe files

All in `~/workspace/hamtaro/` (outputs `/tmp/boo_*.txt`, ephemeral):

- `boo_a.py` / `boo_a2.py` — world-map dispatch `0x080cffa5` (all 7 cases),
  10/3 entry helpers, unlock fragments `0x080d009e`/`0x080d00b6`/`0x080d00e4`.
- `boo_b.py` / `boo_b2.py` — 5/0 router entry, DFS terminals, VAR15 dispatch,
  menu SWITCH targets, setup `CALL 0x080cbf80`.
- `boo_c.py` / `boo_d.py` — 5/3 entry, setup sub, award cutscene + award path,
  FLAG676 set site.
- `boo_e.py` — whole-ROM SETVAR/SETFLAG censuses: VAR148 (3 writers), VAR159
  (4), FLAG676 (12), FLAG677 (6), FLAG388 (1), FLAG68 (0), FLAG258 (65),
  VAR79=11/12/14/15 sites.
- `boo_f.py` / `boo_h.py` — award tail (Dingding lesson, VAR148=3/VAR159=4/
  FLAG677=1), 5/7 tier-6 handler, 5/33 prize handler, unlock variant 2.
- `boo_g.py` — CALL-site censuses for the unlock fragments; couple-7 award
  region; 10/3 helpers.
- `boo_i.py` / `boo_j.py` / `boo_r.py` — 5/32 sel-5 handler + VAR159==4 menu
  branch, VAR159=1/2 contexts, 5/1 entry, 5/7 tier-6 continuation, 5/7 quiz-host
  VAR148==1 check, 5/32 region MENU/BR159/SWITCH scan.
- `boo_k.py` / `boo_l.py` — VAR159=1/2 contexts, 5/1 + 5/3 DFS terminals,
  room DFS (5/2/4/5/6/32/34) with CALL-following, exit-menu sub.
- `boo_m.py` — RELOAD 7 scan, SETVAR var15=7 scan (sole site `0x080c6d5d`,
  Wild Woods), exit-menu SWITCH targets (var15={1,9,13,20,26,37}).
- `boo_n.py` — Capstone Thumb disassembly of natives `0x08032bac` and
  `0x08032cb8` (variant-2 unlock fragment subs).
- `boo_o.py` / `boo_p.py` / `boo_q.py` — couple-7 award tail, RELOAD-7 refs,
  0x08081eea fragment callers, variant-1 caller contexts, 0x080cfecd region,
  5/14 sel-7 refs.
- `boo_s.py` / `boo_t.py` / `boo_u.py` / `boo_v.py` / `boo_w.py` / `boo_x.py` —
  var15=7 site context, 5/32 + 5/7 entries, 5/14 sel-7 fragment contexts,
  5/14 main-loop SWITCH, sel-6/7 handlers, exit-menu targets, sel-9/10
  Libert-T menus, op22/op23 raw bytes in the sel-7 input poll, 5/3 SEL handlers.
- `boo_y.py` / `boo_z.py` / `boo_yy.py` — 5/32 entry sub `0x080af4e7`,
  5/7 main loop, 5/33 entry, var118=32/16 censuses (sole sites), 5/1 SEL
  handlers, VAR40 stamping census (each room stamps its own number).

## References

- `boo_static_2026-11-05.md` — scene-5 static pass (room graph, §1 awards,
  §3 backlog verdicts, §4 lessons, §5 FLAG389/435). This report verifies its
  entry/couple-11 claims fresh and corrects nothing in it except by addition:
  the 5/7 entry route (5/14 sel-7 Up), the drawer re-roll, the VAR40 stamping
  rule, and the promotion-fragment analysis.
- `worldmap_cursor_table_2026-11-07.md` — cursor-move native `0x08032a74`,
  transition tables A0–A5/B0, promotion routine `0x08032b3c`, FLAG390 decoupling.
- `c7_funland_entry_trace_2026-11-10.md` — model for this report; 3/0 router
  structure (VAR15 fall-through → RELOAD 2) and the var15 holder trick.
- `word_lesson_audit_2026-11-08.md` — all-86-words lesson table (Boo rows cited
  in §3).
- `flag2_trace_2026-11-07.md` — FLAG2 has no writer in the shipped ROM (the
  5/0 6-item menu is dead code).
- `HamHamPelago/Archipelago/worlds/hamham_heartbreak/data/couples.json` —
  couple 11 (id 11, resolution_flags [102]); `data/locations.json` (Go-P lesson
  id 116 mislabelled 'Fun Land'); `Locations.py` (couple locations generated
  as "{name} Reunited", code = location_id); `Client.py` (~line 290: Access
  items are logic-only; ~476–510: resolution-flag detection scan).
