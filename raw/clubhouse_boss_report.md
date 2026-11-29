# Clubhouse (scene 1) → Sandy Bay unlock trace

**Date:** 2026-11-05 (~09:00 EST)
**Scope:** static-only, read-only. ROM: `HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3/AH3E).
**Scripts:** `lib7_a.py` … `lib7_k.py` (all in `~/workspace/hamtaro/`).
**Builds on:** `flags384_writer_report.md` (f384), `scene_change_report.md`,
`lovedove220_report.md` (lib6), `liber214b_report.md` (menu predicates),
`flag2_var15_report.md` (f2v).
**Live state at trace time:** game in Clubhouse 1/1, free roam. VAR56 held at 1
by test-only per-frame `force_var56_1_pf.lua`. VAR40=1, VAR15=0, VAR416=0,
VAR125=0. FLAG67=0, FLAG387=0 (Sandy locked). Learned=23 (Liber-T word 65 +
Lovedove word 77; note: FLAG135/FLAG147 were cleared across the injection
transitions and restored test-only by `force_wordflags.lua` — see MEMORY.md).
X on the white-hat hamster (ent 19, feet (13,22)) in 1/1 opens only the
generic 4-item word menu.

## Headline verdict

**Two verified routes from the current state to FLAG67=1 (Sandy Bay), and one
promising shortcut to test first.**

| Route | Where | Trigger | Gate (live state) |
|---|---|---|---|
| **Shortcut: 1/1 case-9 menu** | 1/1, X ent 19 (13,22) | 4-item menu → select **Hamha (item 1)** | VAR56 ∈ {1,2} (held=1 ✓), FLAG67==0 ✓, FLAG360==0 ✓ |
| **Path B: 1.2 Boss menu** | 1/2, X Boss ent 19 (17,7) | word menu → select **Hamha (item 1)** | VAR56 ∈ {1,2} (held=1 ✓), FLAG67==0 ✓ |
| **Path A: 1.1 panic** | 1/1, VAR96 dispatch | panic → VAR56=4 → FLAG387 routine | needs re-entry with VAR56==1 (cutscene) first; see §6 |

**The 1/1 → 1/2 exit is pinned:** a single Tile-A sel-2 cell at **attr
(row 17, col 27)** — pin Hamtaro to feet **(27,17)** and hold **Right**
(FLAG10) while stepping on it → `RELOAD 2` → 1/2. This is the only sel-2
tile in 1/1 (raw `0x0402`, verified).

**The 1/0 bounce is explained (not a room bug):** the 1/0 entry dispatches
on **VAR15** — VAR15==1 → `RELOAD 1` (1/1) directly, no menu, no FLAG2
check. The bounce was `force_worldmap2` (LOAD 10 while scene≠10) fighting
`force_clubhouse/2` (LOAD 1 while scene≠1). The 1/0 entry itself always
lands in 1/1 (see §2). The natural world-map X entry (cursor=1, VAR15=1)
works for exactly this reason.

**Why the 1.1 entry cutscene did not fire:** the 1.1 entry dispatches on
**VAR56** (op 0x29 BLOB-SEL + SWITCH n=4). The love-note cutscene runs
**only when VAR56==1** on entry. Live entry had VAR56==0 (reset by the 2.11
entry), so it fell through to the main loop with no cutscene and no VAR56=2.
**Re-entering 1/1 with VAR56==1 held WILL play the cutscene** (sets VAR56=2
and FLAG676=1). See §3.

---

## 1. Clubhouse room graph (scene 1)

Room table: scene-1 pointer `0x08466990` (= table `0x08466944` + 1×4);
descriptors are 16 bytes each (`+0` = entry script, `+4` = roomdata).

| Subscene | Entry script | Roomdata | Notes |
|---|---|---|---|
| 1/0 | `0x0804ee48` | `0x00000000` (none) | Hub / VAR15 dispatch (see §2). NOT a playable room. |
| 1/1 | `0x0804ef60` | `0x08052820` | Main Clubhouse room. Current live room. |
| 1/2 | `0x08052900` | `0x080534c0` | **Boss room** (FLAG387 Boss menu lives here). |
| 1/3 | `0x08053520` | `0x08054170` | West/east room (see §4). |
| 1/4 | `0x080541e0` | `0x080552a0` | Reached from 1/1 sel-7 + Up. |
| 1/5 | `0x08055330` | `0x08055be0` | Reached from 1/1 sel-5 + Left. |
| 1/6 | `0x08055bfc` | `0x00000000` (none) | Reached from 1/1 sel-6 + Up. |

Scene 1 has subscenes 0–6 (subscene 7 at `0x08466a00` is scene 2's
descriptor `0x08057088`, so the table ends at 6).

### 1.1 exits (from the 1.1 main-loop SWITCH n=15 + RELOAD/LOAD scan)

The 1.1 main loop (`0x0804ef8e`) reads the tile/NPC selector into VAR96
(op 0x41) and dispatches: VAR96==4 → `0x0804f010`, ==2 → `0x0804f076`,
==3/5 → `0x0804f042`, else SWITCH n=15 (sel 1–15 handlers). The
directional (tile-exit) handlers recompute the live button flags first
(native `0x08049859`: FLAG10=Right, FLAG11=Left, FLAG12=Up, FLAG13=Down
held — same mapping as lovedove220) and reload only when the matching
direction is held (step-on transition; standing on the tile does not fire,
per the live tile-exit rule).

| Sel | Handler | Trigger | Destination |
|---|---|---|---|
| 2 | `0x0804f0f8` → `0x0804f10b` | step on sel-2 tile + **Right** held | **RELOAD 2 → 1/2 (Boss room)** |
| 3 | `0x0804f14b` → `0x0804f166` | step on sel-3 tile + **Down** held | **LOAD 10 → world map** (south exit) |
| 4 | `0x0804f1c1` → `0x0804f1dc` | step on sel-4 tile + **Left** held | VAR56==0 → **RELOAD 3 → 1/3**; VAR56≠0 → dialogue TEXT `0x0846df92` only |
| 5 | `0x0804f2a4` → `0x0804f2bf` | step on sel-5 tile + **Left** held | RELOAD 5 → 1/5 |
| 6 | `0x0804f34a` → `0x0804f364` | step on sel-6 tile + **Up** held | RELOAD 6 → 1/6 |
| 7 | `0x0804f3ae` → `0x0804f3c8` | step on sel-7 tile + **Up** held | RELOAD 4 → 1/4 |
| 1, 8–15 | menus / dialogues | X on NPC / tile | see §4.3 (case 9 is the FLAG387 shortcut) |

Spawn coordinates into the destination are set in WORDVAR[36]/[37]
(pixel x/y) just before the RELOAD/LOAD:
- → 1/2 (sel 2): WORDVAR[36]=200, [37]=112 → tile **(25,14)** in 1/2.
- → world map (sel 3): WORDVAR[34]=144, [35]=256.
- → 1/3 (sel 4, VAR56==0): WORDVAR[34]=0, [35]=216.
- → 1/5 (sel 5): WORDVAR[34]=0, [35]=152.
- → 1/6 (sel 6): WORDVAR[34]=80, [35]=64.
- → 1/4 (sel 7): WORDVAR[34]=144, [35]=64.

### 1.2 exits

The 1.2 main loop (`0x0805290a`) is the same shape (op 0x41 → VAR96;
VAR96==4/2/3/5 branches; else SWITCH n=4). Its only attr-map selector is
sel 2 (see §5.2), and the sel-2 handler (`0x08052a30` → FLAG10==1 →
`0x08052a4b`) ends in **RELOAD 1 → 1/1** (spawn WORDVAR[36]=248,
[37]=144 → tile **(31,18)** in 1/1). So the 1.2 sel-2 block is the door
back to the main room. The 1.2 Boss menu is reached via an NPC record
(sel 3), not a tile — see §5.

---

## 2. The 1/0 entry — VAR15 dispatch (bounce resolved)

Entry script `0x0804ee48`:

```
VAR[40] = 0
VAR[15] >= 1  -> 0x0804ee8b
FLAG[2] == 0  -> 0x0804ee8b
CALL 0x084a9f14 ; op 0x15 ; op 0x14 ; op 0x16 0x08 ; op 0x45 ; op 0x3f 0x08
op 0x24 MENU count=6 ids=0x0804ef45 preds=0x084aab54   ; hub menu
JUMP 0x0804eea0
0x0804ee8b: VAR[15] < 7 -> 0x0804ee99 ; else VAR[15] = 0
0x0804ee99: op 0x29 BLOB-SEL VAR[15] ; VAR[15] = 0
0x0804eea0: SWITCH n=6 -> [RELOAD 1, RELOAD 2, RELOAD 3, RELOAD 4, RELOAD 5, RELOAD 6]
  case 1 (VAR15==1) -> 0x0804eeba : RELOAD 1 (1/1)
  case 2 (VAR15==2) -> 0x0804eebc : RELOAD 2 (1/2)
  case 3 (VAR15==3) -> 0x0804eebe : RELOAD 3 (1/3)
  case 4 (VAR15==4) -> 0x0804eec0 : RELOAD 4 (1/4)
  case 5 (VAR15==5) -> 0x0804eec2 : RELOAD 5 (1/5)
  case 6 (VAR15==6) -> 0x0804eec4 : RELOAD 6 (1/6)
```

So **1/0 is a VAR15-driven subscene router, exactly like the 2.0 hub's
VAR15 mechanism (f2v)**. The 6-item hub menu is reached only when
VAR15==0 **and** FLAG[2]==1 — and FLAG2 has no script writer anywhere in
the ROM (f2v census), so the menu itself is vestigial. But the VAR15
path is live and is how the world map enters the Clubhouse: the world-map
area-select sets VAR15 to the destination subscene (1 for the main room)
and LOADs scene 1, and 1/0 routes straight to 1/1. With VAR15==0 and
FLAG2==0 the SWITCH still falls through to case 1 (RELOAD 1), so **LOAD 1
always lands in 1/1**; the 1/0 → 10/0 bounce seen live was the two
per-frame injectors fighting (`force_worldmap2` re-injecting LOAD 10
whenever scene≠10), not the 1/0 entry returning to the world map.

**Consequence (test-only, for the parent's toolkit):** the 1/0 VAR15 router
is a clean, game-native way to reach any Clubhouse subscene by injection:
set VAR15=N (byte var 15 at `0x0200399f`), then LOAD 1 (operand
`0x080cffe5`, op `0x0e` at `0x080cffe4`). VAR15==2 → 1/2 (Boss room)
directly, without walking the 1/1 sel-2 exit. This uses the game's own
dispatch, but it IS an injection — label it test-only, and prefer the
natural sel-2 exit (§4.2) for the live run.

---

## 3. The 1.1 entry — VAR56 dispatch (why the cutscene did not fire)

Entry script `0x0804ef60`:

```
CALL 0x08050eed            ; FLAG[686]=0, VAR[41]=0
CALL 0x08050ef6            ; room setup: op 0x07 attr blob 0x082461a0 -> 0x0201e2d0;
                           ; VAR[40]=1, FLAG[3]=0
op 0x29 BLOB-SEL VAR[56]   ; selector = VAR56
op 0x1d SWITCH n=4 -> [0x0804f722, 0x0804ef7f, 0x0804ef7f, 0x0804ef7f]
  case 1 (VAR56==1) -> 0x0804f722 : love-note cutscene (below)
  cases 2/3/4 (VAR56==2/3/4) -> 0x0804ef7f
  VAR56==0 -> fall through to 0x0804ef7f
0x0804ef7f: CALL 0x08051a8f
           VAR[96] >= 3 -> 0x0804f92b   ; -> transfer call 0x0804f9d2 (promotes
                                        ;    any pending flags; see f384 §2.2)
           else -> main loop 0x0804ef8e
```

### 3.1 The love-note cutscene (VAR56==1 only), `0x0804f722`

A long cutscene (REANIMs of ent 19 and ent 31, PLACEs, op 0x35 blob
install, TEXTs `0x0846dab0`, `0x0846db38`, `0x0846db3f`, `0x0846db4e`,
`0x0846dc22`, `0x0846dc3f`, `0x0846dcf0`, `0x0846dd5a`, `0x0846dd7e`).
It sets **`FLAG[676]=1`** at `0x0804f8b7` (the cutscene sets flag 676,
not 67 — confirming the summary's note) and falls through into the setup
at `0x0804f8e6` (PLACE ent 15, WORDVAR[55]=120, VAR[228]=10, VAR[232]=3,
VAR[231]=3, NATIVE `0x0801183d`), which writes **`VAR[56]=2`** at
`0x0804f919`, then (if FLAG[16]==1) runs op 0x3d, then jumps to the main
loop `0x0804ef8e`.

### 3.2 Why live entry did nothing

Live entry had VAR56==0 (the 2.11 entry script reset the Liber-T
VAR56==1). The entry SWITCH therefore fell through to `0x0804ef7f`,
VAR96 was 0 (< 3), and control went straight to the main loop —
**no cutscene, no VAR56=2, no FLAG676**. This is not a bug and not a
missing trigger: the cutscene is gated on VAR56==1 at the moment of
room entry, and VAR56 was 0 at that moment.

### 3.3 Re-triggering it

**Leave 1/1 (south exit → world map) and re-enter the Clubhouse with
VAR56==1 held** (the per-frame setter already does this). On re-entry the
dispatch sees VAR56==1 → cutscene `0x0804f722` plays → VAR56=2,
FLAG676=1 → main loop. (Caveat: the per-frame setter forces VAR56 back
to 1 on the next frame after the cutscene writes 2; both 1 and 2 satisfy
every downstream gate in §5–§6, so this does not block the chain. If the
panic path (§6) is attempted, the setter must be OFF, because the panic
needs VAR56 to reach 4.)

### 3.4 The VAR96>=3 entry path (`0x0804f92b`)

Reached only when VAR96>=3 on entry (VAR96 is the word-use/interaction
result; it is normally 0 on a fresh entry). It plays a short cutscene
(TEXT `0x0846cbac`, `0x0846cbe4`, `0x0846cc2e`), then calls the transfer
invoker at `0x0804f9d2` (CALL `0x080d009e`, VAR[41]=4) — promoting
whatever pending flags are set, without writing FLAG387 itself. Not
relevant to the current live state (VAR96==0 on entry).

---

## 4. The 1/1 attr map and the exits (static tile census)

Attr blob `0x082461a0` (installed by op 0x07 in entry CALL `0x08050ef6`
→ attr RAM `0x0201e2d0`). LZ77 decompresses to 3552 bytes = 1776 u16 =
**37 rows × 48 cols**. Selector decoding (same as lovedove220): Tile A
(bit 10 set) → sel = low 6 bits; Tile B (bit 11 set) → sel = bits 6–9.
Coordinates below are **attr (row, col) = overlay/pin feet-cell
(row, col)** — the convention proven live for 2.14/2.20 (attr coords =
overlay feet coords directly). Raw values spot-checked:
(r17,c27)=`0x0402`, (r36,c20)=`0x0f8c0`→Tile-B sel 3,
(r13,c11)=`0x0406`, (r13,c20)=`0x0407`.

| Sel | Kind | Cells (row, col) | Handler / destination |
|---|---|---|---|
| **2** | **A** | **(17,27) — single cell** | **case 2 → RELOAD 2 → 1/2 (Boss room), hold Right** |
| 6 | A | (13,10), (13,11), (13,12) | case 6 → RELOAD 6, hold Up |
| 7 | A | (13,19), (13,20), (13,21) | case 7 → RELOAD 4, hold Up |
| 3 | B | (36,18)–(36,22) | case 3 → LOAD 10 → world map, hold Down (south-exit mat) |
| 4 | B | (27,47)–(31,47) | case 4 → VAR56==0: RELOAD 3 → 1/3, hold Left; VAR56≠0: dialogue only |
| 5 | B | (19,47)–(23,47) | case 5 → RELOAD 5, hold Left |

Cross-checks: the sel-3 Tile-B strip at row 36, cols 18–22 is the south
mat — Hamtaro entered 1/1 at feet (20,37), one row south of it, which
matches. The sel-2 cell at (17,27) is on the east side of the room
(mid-height); the 1.2 spawn from it is tile (25,14).

**Live procedure for the 1/1 → 1/2 exit (natural):** pin Hamtaro to feet
`(27,17)` (pin target `27 17`), pin OFF, then walk/step onto the cell
holding **Right** (Tab+Right hold, ~1–2 s). The case-2 handler fires on
the step-on transition while Right is held (FLAG10==1) and RELOADs to
1/2. Do NOT X on the tile — X runs the interaction scan, not the tile
handler (same step-on rule as 2.11 sel-2 / 2.20 sel-2). Verify on the
log/diag: scene 1/2, VAR40=2.

### 4.3 The 1/1 sel handlers that open menus (case 9 = FLAG387 shortcut)

Most n15 cases open the generic 4-item word menu (ids `0x084aab26` =
Hamha/Hif-hif/Tack-Q/Digdig, preds `0x084aab54` = all-true). The
exceptions: case 11 and case 14 open a 5-item menu (ids `0x080527c8`);
cases 2–7 are the directional exits above; case 10 checks VAR56>=1
before its menu; case 12/13 call setup routines first.

**Case 9 (`0x0804f464`) is the important one.** It dispatches on VAR56:

```
BLOB-SEL VAR[56] ; SWITCH n=4 -> [0x0804f4f5, 0x0804f4f5, 0x0804f51c, 0x0804f51c]
  VAR56==1 or 2 -> 0x0804f4f5 : op 0x45, MENU count=4 (generic),
                    SWITCH n=4 -> [0x0804fe10, 0x0804feda, 0x0804fef2, 0x0804fad3]
                      case 1 -> 0x0804fe10 = the FLAG387 routine (§6.1)
  VAR56==3 or 4 -> 0x0804f51c (different handler)
  VAR56==0 -> fall through 0x0804f479 : CALL 0x08051baa, VAR96>=1 -> 0x0804f4af,
                    else MENU count=4 -> SWITCH n=4 ->
                    [0x0804ff99, 0x0805024c, 0x080502b8, 0x0805030e]
                    (Boss-greeting path; includes the Boss reply at 0x08050010)
```

So **with VAR56 ∈ {1,2}, the case-9 4-item menu's item 1 (Hamha) jumps
straight to the FLAG387 routine** — no panic, no VAR56=4 needed. The
FLAG387 routine itself gates only on FLAG360==0 and FLAG67==0 (§6.1),
so it will fire from this menu.

**Which NPC/tile produces sel 9 in 1/1? — NOT directly verified.**
The 1.1 record list was not decoded in this trace (no op 0x4d record
installs in the 1.1/1.2 script ranges; the reclist is installed via the
roomdata/native path, which was not decoded). The live evidence points
at ent 19 (the white-hat hamster at feet (13,22)): X-ing him twice
opened a generic 4-item menu (cnt=4, both at VAR56==0 and VAR56==1),
which is consistent with the case-9 menu, but cases 1/8/10/12/13/15
open an identical-looking generic 4-item menu, so the menu alone does
not prove sel 9. **Live test (cheap, safe):** with VAR56==1 held, X ent
19, and in the 4-item menu select **Hamha (item 1)**. If it is the
case-9 menu, the FLAG387 routine runs (watch FLAG387 transient, then
FLAG67=1 + banner). If it is another case's menu, Hamha just plays a
normal word-use and nothing is lost. If the test fails, proceed to
Path B (§5), which does not depend on the sel-9 link.

---

## 5. Path B — the 1.2 Boss menu (fully verified)

### 5.1 Room and Boss placement

1/2 entry `0x08052900`: CALL `0x080530e1` (FLAG[396]=0, FLAG[686]=0,
VAR[41]=0), CALL `0x080530ee` (setup: op 0x07 attr blob `0x08246768` →
`0x0201e2d0`; VAR[40]=2; FLAG[3]=0). Main loop `0x0805290a` (same shape
as 1/1; SWITCH n=4 → [`0x08052a09`, `0x08052a30`, `0x08052a8b`,
`0x08052b74`]).

Entity placements in 1/2 (op 0x0f PLACE, script range):
- ent 26 (0,16), ent 27 (7,16), ent 28 (13,16), ent 29 (19,16) — row of
  background hamsters.
- ent 30 (25,20).
- **ent 19 at (17,7)** (placed twice, `0x08053345` and `0x080533ba`) —
  the Boss (same entity index as the white-hat hamster in 1/1; entity
  indices are per-room, but ent 19 is the Boss NPC in both rooms).
- ent 10 at (31,19), ent 13 at (35,20) — Hamtaro / Bijou (player and
  companion; ent 10 is reanimated throughout the 1.2 handlers).

### 5.2 The 1.2 attr map

Blob `0x08246768` → 2304 bytes = 1152 u16 = **24 rows × 48 cols**. The
ONLY selector in 1/2 is **Tile-A sel 2, a 4×3 block at rows 19–22,
cols 33–35**. It triggers main-loop case 2 (`0x08052a30` → FLAG10==1 →
`0x08052a4b` → **RELOAD 1 → 1/1**, spawn tile (31,18)). So the sel-2
block is the door back to the main room. **There is no tile that opens
the Boss menu** — the Boss menu is reached by X-ing the Boss NPC
(record sel 3 → main-loop case 3, `0x08052a8b`).

### 5.3 Reaching the Boss menu (case 3, `0x08052a8b`)

```
VAR[209] == 1 -> 0x08052a9a : FLAG[202] == 0 -> 0x08052b06 (6-item Boss menu)
else -> 0x08052aa2:
  FLAG[685] == 1 -> 0x08052adf (4-item menu)
  FLAG[680] == 1 -> loop (no menu)
  VAR[123] < 3   -> loop (no menu)
  VAR[56] == 0   -> 0x08052ad0 : CALL 0x08051baa ; VAR[96] >= 1 -> loop ;
                     else fall to 0x08052adf (4-item menu)
  VAR[56] < 5    -> 0x08052adf (4-item menu)
  else (VAR56>=5) -> 0x08052ad0
0x08052adf: op 0x45, MENU count=4 (generic ids 0x084aab26),
           SWITCH n=4 -> [0x08052bab, 0x08052d7f, 0x08052de2, 0x08052e41]
             case 1 -> 0x08052bab (Boss case 1)
```

VAR[209] writers (whole-ROM census, op 0x2d): `0x080ca2b2`=1,
`0x080ca5a9`=2, `0x080ca932`=3, `0x080ca9f0`=4, `0x080c775b`=5,
`0x080cb276`=6 — all in the world-map/area-select code region
(`0x080c7xxx`–`0x080cbxxx`), i.e. VAR209 is set by the world-map
area-select, not by Clubhouse code. Its live value in 1/2 is therefore
whatever the world-map entry left (most likely 1, the Clubhouse
selection). **Live state favours the 4-item menu path:** VAR123=4
(≥3 ✓, from the 2.20 Lovedove prologue), FLAG680 is 0 (the 1.1 entry
cutscene branch that sets it, `0x0804fa04`, was not taken — VAR96 was 0
on entry), FLAG685 is unconfirmed live (its writer was not traced; if
FLAG685==1 the 4-item menu opens unconditionally). Either menu works:
**both menus' item 1 is Hamha, and both lead to Boss case 1
(`0x08052bab`).**

The 6-item Boss menu (`0x08052b06`), for reference: FLAG[441]==1 →
`0x08052b3d` (8-item menu); else op 0x45, MENU count=6,
ids `0x08053489` = **[1, 2, 3, 4, 28, 0]** (Hamha, Hif-hif, Tack-Q,
Digdig, word 28, none), preds `0x08053498` = [`0x1a00` ×4,
`0x3e62` = FLAG[98], `0x5e62` = NOT FLAG[98]] — i.e. item 5 is word 28
iff FLAG98 (word 28 learned) is set, else the 6th slot shows the
not-learned entry; exactly one of items 5/6 is ever visible (same
predicate format as liber214b). SWITCH n=6 →
[`0x08052bab`, `0x08052d7f`, `0x08052de2`, `0x08052e41`, `0x08052e80`,
`0x080530d7`]. Case 1 (Hamha) → `0x08052bab`.

### 5.4 Boss case 1 (`0x08052bab`) — the FLAG387 write, verified in full

```
VAR[18] = 10
CALL 0x084ad602 ; CALL 0x084ac612
FLAG[401] == 1 -> 0x08052d51   (later-progress text, no write)
FLAG[400] == 1 -> 0x08052d01   (FLAG442 text, no write)
FLAG[396] == 1 -> 0x08052c5d   (second FLAG387 block, below)
CALL 0x0805346f ; CALL 0x08051b5e
--- Block 1 gate (VAR56 in {1,2} AND FLAG67==0) ---
VAR[56] == 0 -> 0x08052bfb (skip) ; VAR[56] >= 3 -> skip ; FLAG[67] == 1 -> skip
else VAR[9] = 35
CALL 0x084b39c3 ; TEXT 0x0846fdb8 ; WAIT
--- Block 2 gate (same) ---
VAR[56] == 0 -> 0x08052c4e (skip) ; VAR[56] >= 3 -> skip ; FLAG[67] == 1 -> skip
FLAG[387] = 1              ; <-- 0x08052c25
CALL 0x084a9ff2 ; sound ; NATIVE 0x0804a8c5
CALL 0x080d009e             ; <-- transfer invoker (0x08052c39)
NATIVE 0x0804a915 ; VAR[41] = 4 ; CALL 0x080530ee ; op 0x16 0x08
0x08052c4e: REANIM ent 19 ; FLAG[396] = 1 ; JUMP 1.2 loop
--- Second block (0x08052c5d, reached when FLAG396==1) ---
CALL 0x08051b5e ; same VAR56/FLAG67 gates (VAR56==0 / >=3 / FLAG67==1 -> 0x08052c82)
else VAR[9] = 35 ; CALL 0x084b39c3 ; TEXT 0x0846fe85 ; WAIT
same gates again -> FLAG[387] = 1   ; <-- 0x08052cac
CALL 0x084a9ff2 ; sound ; NATIVE 0x0804a8c5
CALL 0x080d009e             ; <-- transfer invoker (0x08052cc0)
NATIVE 0x0804a915 ; VAR[41] = 4 ; CALL 0x080530ee ; op 0x16 0x08
```

**Gates confirmed: VAR56 must be 1 or 2 AND FLAG67==0.** No VAR110,
couple-flag, word-count, or FLAG360 condition. FLAG396=1 is set at the
end of the first block, so a repeat visit takes the second block (same
gates, same write) — the handler is idempotent, and FLAG67==1 skips
both writes. The transfer invoker (`0x080d009e` → thunk `0x080d00b6` →
native `0x08032b3c`) runs **immediately** in the same handler, so
**FLAG387 is never observed set in a stable state**: it is set, then
promoted to FLAG67 and cleared, and the Sandy unlock banner displays
(position (56,121) on the world-map screen) before control returns.

### 5.5 Live procedure (Path B)

1. In 1/1, pin to feet **(27,17)**, pin OFF, step onto the cell holding
   **Right** → scene 1/2 (verify VAR40=2; Hamtaro spawns ~(25,14)).
2. In 1/2, pin Hamtaro adjacent to the Boss (ent 19 at (17,7)) —
   e.g. feet **(17,8)** facing north — pin OFF, **X** (Tab+X hold).
   A word menu opens (4-item generic, or 6-item if VAR209==1 and
   FLAG202==0). Confirm the menu count via `menu_diag.txt`
   (`cnt=4` or `cnt=6`).
3. Select **item 1 (Hamha)** — Down×0 (it is the first row); confirm
   with a long Tab+X hold (~2.5 s, per the menu-navigation lesson).
   The Boss dialogue runs (TEXT `0x0846fdb8` / `0x0846fe85`), FLAG387
   is set and the transfer runs in the same handler.
4. Verify: unlock banner (Sandy Bay); FLAG67=1 (byte `0x03002178`
   mask `0x08`); FLAG387=0 (byte `0x030021a0` mask `0x08`, cleared by
   the transfer). Then leave 1/2 via the sel-2 block (rows 19–22,
   cols 33–35, hold Right) → 1/1 → south exit (sel-3 mat, row 36,
   hold Down) → world map → Sandy Bay selectable (cursor can move
   onto it; flag 67 in `worldmap_diag.txt` byte 8 bit 3).

---

## 6. Path A — the 1.1 panic chain (fallback, and the case-9 shortcut)

### 6.1 The FLAG387 routine (`0x0804fe10`), verified in full

```
CALL 0x084ad5f5 ; CALL 0x084ac58d ; CALL 0x084b44e5 ; op 0x3b
FLAG[360] == 1 -> 0x0804fe97   (already-done dialogue, no write)
TEXT 0x0846dd97 ; WAIT
FLAG[67] == 1 -> 0x0804fe75    (skip: FLAG[360]=1, REANIM ent 16, back to loop)
FLAG[387] = 1                  ; <-- 0x0804fe3b
CALL 0x084a9ff2
FLAG[686] == 1 -> 0x0804fe55
sound ; NATIVE 0x0804a8c5 (args 0a 0d)
CALL 0x080d009e                 ; <-- transfer invoker (0x0804fe60)
NATIVE 0x0804a915 ; VAR[41] = 6 ; CALL 0x08050ef6 ; op 0x16 0x08
-> falls into 0x0804fe75: FLAG[360] = 1, REANIM ent 16, PLACE ent 15, back to loop
```

**Gates: FLAG360==0 and FLAG67==0 only.** No VAR56 check in the routine
itself. FLAG360 is set to 1 at the end of the routine (both the success
path and the FLAG67==1 skip path), so the routine runs once.

### 6.2 How the routine is reached

The routine's only referrer in the walked ROM is the SWITCH at
`0x0804f505` (case 1). That SWITCH is the menu dispatch of the n15
case-9 handler (§4.3): with VAR56 ∈ {1,2}, the case-9 4-item menu's
item 1 → `0x0804fe10`. (The SWITCH at `0x0804f505` has no jump/CALL
referrer; it is reached by fall-through from the menu at `0x0804f4fb`,
which is the VAR56∈{1,2} branch of the case-9 handler.)

The f384 "panic" route is the other way the chain converges here: the
VAR96 dispatch at `0x0804fdb7` (reached by fall-through from the
`0x0804fd51` handler — TEXT `0x0846dfd5`, PLACE ent 31, FLAG126 checks,
REANIMs, op 0x3c anim-branch, NATIVE `0x08012c49`) sets **VAR56=4**
("panic", `0x0804fe07`: VAR56=4, FLAG[427]=1) for every VAR96 value
0–4 (VAR96==0 → direct; ==1 → fall-through CALL `0x084ad2c9` → panic;
==2 → CALL `0x084ad2c9` → panic; ==3 → CALL `0x084ad1b1` → panic;
==4 → CALL `0x084ad229` → panic). The `0x0804fd51` handler is CALLed
from `0x0804fd46` and from `0x0804ff75`; `0x0804fd3c` (which CALLs
`0x0804fd51` via `0x0804fd46`) is SWITCH case 1 of the switch at
`0x0804f459`. **The exact live trigger (which NPC/tile starts the
`0x0804fd51` → panic chain) was not pinned to a button press in this
trace** — it is the "love-note" progression that follows the entry
cutscene (VAR56=2). The case-9 menu route (§4.3) reaches the same
routine without the panic and is the route to try first in 1/1.

### 6.3 Path A live procedure (if the shortcut and Path B both fail)

1. Re-enter 1/1 with VAR56==1 held (§3.3): south exit → world map →
   Clubhouse. The entry cutscene plays (VAR56=2, FLAG676=1).
2. In the main loop, play the love-note progression (talk to the
   hamsters; the `0x0804fd51` handler / VAR96 dispatch is the
   convergence point). When the panic fires (VAR56=4, FLAG427=1),
   the FLAG387 routine runs on the next dispatch.
   **Note:** the per-frame VAR56=1 setter must be OFF for this path —
   it would force VAR56 back to 1 and block the 2→4 step.
3. Verify as in §5.5 step 4.

---

## 7. The VAR56=1 → 0 live revert (open item)

Whole-ROM census of op 0x2d writers of VAR56 (lib7_k): exactly five —
`0x0804f919`=2 (1.1 setup), `0x0804fe07`=4 (1.1 panic),
`0x08065ff9`=1 (2.14 Liber-T tail), `0x0808d220`=3 and `0x0808d507`=0
(both scene 3.x, Fun Land). **There is no op 0x2d VAR56=0 writer in
the 1.1 script range**, so the live revert of the one-shot VAR56=1
(observed: set to 1, verified, then back to 0 after X-ing ent 19 and
closing the menu) was **not** caused by a script op 0x2d in 1/1. The
remaining candidates are a native (an op 0x1c CALL, or a menu-system
native) or the op 0x41 main-loop reader having a VAR56 side effect.
This was not pinned in this trace because the per-frame setter
(`force_var56_1_pf.lua`) already holds VAR56=1 against it, and the
revert does not block any of the three routes. **Keep the per-frame
setter loaded** for the shortcut and Path B; turn it off only for the
panic path (§6.3).

---

## Notes for the live run

- **Try the 1/1 case-9 shortcut first** (§4.3): X ent 19 at feet
  (13,22) with VAR56==1 held, select Hamha (item 1). If it is the
  case-9 menu, FLAG387=1 + transfer fires in the same handler.
- **If that fails, Path B** (§5.5): sel-2 tile (row 17, col 27) + Right
  → 1/2; X the Boss (ent 19, tile (17,7)); select Hamha (item 1).
- **If both fail, Path A** (§6.3): re-enter 1/1 with VAR56==1 held
  (cutscene → VAR56=2), setter OFF, play the love-note progression to
  the panic (VAR56=4) → FLAG387 routine.
- **Verification (all routes):** watch for the Sandy unlock banner;
  FLAG67=1 = byte `0x03002178` mask `0x08`; FLAG387=0 afterwards
  (byte `0x030021a0` mask `0x08`, cleared by the transfer).
  `worldmap_diag.txt` byte 8 bit 3 shows FLAG67 on the world map.
- **Test-only vs natural:** the pin (`teleport_pin.lua`), the
  per-frame VAR56=1 setter, and the `force_wordflags.lua` word-flag
  restore are test-only. The 1/0 VAR15 + LOAD 1 injection (§2) is a
  clean game-native dispatch but still an injection — prefer the
  natural sel-2 exit to 1/2. Every FLAG387 write and every transfer
  call above is the game's own scripted code; the live test only
  drives the game's own inputs (walk, X, menu select).
- **Do not encode as AP logic:** the love-note / Boss sequence, the
  VAR56/FLAG387 chain, and FLAG67 must stay read-only observation for
  AP purposes (open decision (d)) unless a separate decision is made.
  The case-9 shortcut's ent-19→sel-9 link is inferred, not proven
  (§4.3); if the live test shows ent 19 is a different sel, note the
  result and use Path B.
- **Open items (not resolved by this trace):** (1) the 1/1 record list
  / which NPC produces sel 9; (2) the exact live trigger of the panic
  chain (`0x0804fd51` handler entry); (3) the native mechanism of the
  VAR56=1 → 0 revert; (4) live values of FLAG680, FLAG685, VAR209,
  FLAG202 in 1/2 (they select which Boss menu variant opens, not
  whether case 1 fires); (5) the 1/1 Tile-B sel-4 geometry (east-edge
  strip vs the Left-held handler) — irrelevant to Sandy.
...[truncated 4054 chars]