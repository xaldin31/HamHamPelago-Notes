# Blue Tail / Shy Girl reunion (award selector 7) — 4/1 trigger trace

**Date:** 2026-11-05. **Scope:** static only (hamtools walk + whole-ROM
referrer/census scans of the base ROM; emulator, savestates, RAM log, repo
untouched).
**Scripts:** `~/workspace/hamtaro/s7b_a.py` … `s7b_j.py`.
**Builds on:** `sandy_bay_report.md` (s4_a–s4_l), `clubhouse_boss_report.md`,
`s210_exits_report.md`, `sel7_29_report.md` (a *different* sel-7: the 2.9
tile selector — not this award).
**Convention:** "sel N" below means the *tile/record selector* (VAR96);
"award selector 7" means VAR79==7 (byte var 0x79, var index 121), the
Blue Tail / Shy Girl couple id. These are different variables.

---

## 0. Headline — the award is an ENTRY cutscene, not a main-loop trigger

**No 4/1 main-loop case, tile selector, or record leads to the award.**
A CALL-following forward DFS/BFS from every 4/1 main-loop case (sels
1–13 and the VAR96==2/==3/==4 handlers) reaches the full main-loop
reachable set (9298 nodes) and finds **NO path** to the VAR79=7 site at
`0x08085775`.

The award fires only from the **4/1 room-entry script**, in the cutscene
routine `0x080853da`, gated on **VAR130==8 AND VAR416==4**:

- 4/1 entry (`0x08084540`) CALLs `0x080853da` (`0x08084554`), which
  runs only if VAR130==8 on entry (`0x080853da: VAR[130]==8 ->
  0x080853e5`, else op `0x1f` END).
- Inside, `0x08085449: BLOB-SEL VAR[416]` + `0x0808544c: SWITCH n=4 ->
  [0x08085463, 0x08085463, 0x08085507, 0x080855b6]` (1-based):
  VAR416=0 → fall-through `0x0808545e` JUMP join (no award);
  VAR416=1/2 → phase A `0x08085463` (VAR130=9, no award);
  VAR416=3 → phase B `0x08085507` (VAR130=9, no award);
  **VAR416=4 → phase C `0x080855b6` (VAR130=10, AWARD)**.
- Phase C CALLs the award subroutine `0x0808574f` at `0x0808571b`
  (the subroutine's **sole caller** in the whole ROM).

So the live trigger is: **complete the 4/2 story progression that sets
VAR130=8 and VAR416=4, then re-enter 4/1 (RELOAD 1). On entry the
cutscene runs phase C and the award fires.** There is no X, no tile
step, and no menu item inside 4/1 free roam that produces it.

---

## 1. The award site (traced)

Subroutine `0x0808574f` (entered only via CALL from `0x0808571b`):

```
0x0808574f: PLACE ent=22 tile=(10,9)
0x0808575d: PLACE ent=23 tile=(15,9)
0x0808576b: NATIVE 0x0804bfed
0x08085770: CALL 0x084aabe4
0x08085775: VAR[121]=7              <- VAR79=7 (award selector 7)
0x08085779: op 0x13
0x08085780: FLAG[258]=1
0x08085784: op 0x0b
0x08085788: op 0x0b
0x0808578c: CALL 0x080d0fb0          <- award routine (loves increment)
0x08085791: CALL 0x08084659
0x08085796: NATIVE 0x0804bfed
0x0808579b: CALL 0x084aac6f
0x080857a0: op 0x3b
0x080857a3: PLACE ent=22 tile=(0,0)  (hide Blue Tail)
0x080857b1: op 0x3e
0x080857b6: CALL 0x08085df5
0x080857bb: CALL 0x084aad5b
0x080857c0: op 0x10
0x080857c6: op 0x1f                  (END — does NOT fall through to Tinglie)
```

The subroutine places ents 22/23 at (10,9)/(15,9) — the Blue Tail and
Shy Girl positions for the award — sets VAR79=7, then CALLs the award
routine. It ends at `0x080857c6` (op `0x1f`); the Tinglie lesson at
`0x080857c7` is a *separate* entry point (see §5), not a fall-through.

Phase C (`0x080855b6`, VAR416=4) in full outline: PLACE ent 15 (0,0);
CALLs; PLACE ent 26 (22,6); PLACE ent 19 (17,7); PLACE ent 18 (0,0);
VAR130=10 (`0x08085700`); CALL `0x08085de6`; **CALL `0x0808574f`**
(award, `0x0808571b`); CALL `0x08085e04`; CALL `0x0808584d` (Jamout
lesson, VAR118=76); CALL `0x08085e13`; FLAG169=0; VAR131=7
(`0x08085736`); JUMP `0x0808573f` (join point, ends op `0x1f`).

Referrers into the award region `0x08085400–0x08085862` (whole-ROM
scan, JUMP/CALL/branch/SWITCH): only `0x08084cdb` CALL `0x080857c7`
(Tinglie, §5), `0x08084de4` CALL `0x0808580a` (Ta-Dah, §5), the
VAR416 SWITCH itself, phase-C's CALL `0x0808574f`, and internal
join/branch targets. **No referrer into `0x08085775` itself** — it is
reached by fall-through inside the subroutine only.

---

## 2. Per-case results — nothing in the main loop reaches the award (traced)

4/1 main loop (`0x08084559`): op `0x41` selector→VAR96, then
VAR96==4 → `0x080845e0` (exit), VAR96==2 → `0x080847f8`
(award-caller, §4), VAR96==3 → `0x080847e1` (learn), else
SWITCH n=13 (1-based) → sel 1 `0x08084835`, sel 5 `0x080848cf`,
sel 6 `0x080848e9`, sel 7 `0x0808490f`, sel 8 `0x080849ff`,
sel 9 `0x08084aef`, sel 10 `0x08084b53`, sel 11 `0x08084bb7`,
sel 12 `0x08084c35`, sel 13 `0x08084c5b`. (Sels 2/3/4 are intercepted
before the SWITCH, so their SWITCH table entries are dead.)

CALL-following forward DFS (explicit call stack, CALLs entered *and*
skipped on return, max depth 12) from each case start to `0x08085775`,
and a BFS shortest-path search from case 13:

| starting selector | case entry | path to award? |
|---|---|---|
| 1 | `0x08084835` | **none** |
| 2 (VAR96==2) | `0x080847f8` | **none** (see §4) |
| 3 (VAR96==3) | `0x080847e1` | **none** |
| 4 (VAR96==4) | `0x080845e0` | **none** |
| 5 | `0x080848cf` | **none** |
| 6 | `0x080848e9` | **none** |
| 7 | `0x0808490f` | **none** |
| 8 | `0x080849ff` | **none** |
| 9 | `0x08084aef` | **none** |
| 10 | `0x08084b53` | **none** |
| 11 | `0x08084bb7` | **none** |
| 12 | `0x08084c35` | **none** |
| 13 | `0x08084c5b` | **none** (BFS, 9298 nodes) |

The DFS from the 4/1 **entry script** (`0x08084540`) DOES reach the
award (3002 nodes) — via the entry CALL `0x080853da` only. The
main-loop reachable set is a strict subset that excludes the award.
This is a negative result with a complete search behind it, not an
absence of tracing.

What the cases actually do (traced, from the case-body dumps):

- **Case 1 (sel 1):** NATIVE button recompute; FLAG6==1 → menu, else
  loop. Directional/button check only.
- **Cases 2/3 (sel 2/3 in SWITCH table):** dead (intercepted); the
  bodies are exit/menu stubs.
- **Case 5 (sel 5):** NATIVE; FLAG11/FLAG6 checks; else loop. No menu.
- **Case 6 (sel 6):** generic 4-item word menu → items
  `0x08084c81` / `0x08084e38` / `0x08084e71` / `0x080850b5`
  (word uses + Digdig routine `0x084ae8c1` at `0x080850b5`).
- **Cases 7/8/9/10/11 (sel 7–11):** VAR18 set (16/19), VAR133/VAR130/
  VAR132 dispatch to a 4-item, 5-item, or 1-item word menu. Item
  handlers are word uses, lesson CALLs, and VAR130 advances (§6).
  **No item handler in any of these cases CALLs the award
  subroutine or sets VAR79.**
- **Case 12 (sel 12):** 4-item word menu → items `0x08084c81` /
  `0x08084e38` / `0x08085071` (VAR437=1 + PLACE ent 30, §7) /
  `0x080850b5` (Digdig).
- **Case 13 (sel 13):** generic 4-item word menu → items
  `0x08084c81` (word use, CALL `0x084ad5f5`), `0x08084e51`
  (VAR437=2), `0x08084e67` (word use), `0x080850b5` (Digdig).
  **None leads to the award.**

---

## 3. (a) Does the sel-13 menu lead to sel 7? NO (traced)

Case 13 (`0x08084c5b`, reached by X-ing ent 30's sel-13 record) opens
the **generic 4-item word menu** (MENU count=4, ids `0x084aab26` =
Hamha/Hif-hif/Tack-Q/Digdig, preds `0x084aab54`), SWITCH n=4 →
[`0x08084c81`, `0x08084e51`, `0x08084e67`, `0x080850b5`]. BFS from
case 13 to the award: **NO PATH** (9298 nodes explored). Item 2 sets
VAR437=2 (`0x08084e5e`); item 4 is the shared Digdig routine
(`0x084ae8c1`, the same routine as 2.8's return hole — it does not
CALL the award). **No item sets VAR79 or CALLs `0x0808574f`.**

Caveat on an apparent positive: a reachability check reports the
*Tinglie lesson* (`0x080857c7`) as reachable from case 13 — but the
shortest path goes **back through the main loop** (`0x08084c7c` JUMP
`0x08084559`) and then into **case 9 (sel 9)**, whose 5-item menu
item 1 (`0x08084c8b`) CALLs Tinglie. That is not a consequence of
case 13; it requires separately triggering sel 9, which has no live
trigger in 4/1 (§5). Do not read it as "case 13 leads to Tinglie".

---

## 4. (b) Does any TILE selector lead to sel 7? NO (traced)

Live 4/1 attr map (VAR130=1 variant, `attr_41b.txt`): Tile-A sel 5
(12,2), sel 3 strip (col 2, rows 13–34), sel 4 (35,2), sel 2 strip
(row 35, cols 3–38); Tile-B sel 3 mat (row 36, cols 18–22). Mapping
through the main-loop dispatch:

| tile sel | dispatch | outcome |
|---|---|---|
| 2 (row-35 strip) | VAR96==2 → `0x080847f8` | award-caller — see below |
| 3 (col-2 strip / mat) | VAR96==3 → `0x080847e1` | learn handler (CALL `0x080d01c4`, CALL `0x08084659`); no VAR79 write |
| 4 ((35,2)) | VAR96==4 → `0x080845e0` | exit handler (BLOB-SEL VAR96 → LOAD 4 / LOAD 10); no award |
| 5 ((12,2)) | case 5 `0x080848cf` | directional check only; no menu, no award |

No tile produces sels 7–13, so cases 7–13 are unreachable from tiles
in the live map. **None of the tile paths reaches the award.**

### VAR96==2 handler pinned (task (d))

```
0x080847f8: op 0x0b
0x080847fc: op 0x0b
0x08084800: CALL 0x080d0fb0     <- award routine
0x08084805: CALL 0x08084659
0x0808480a: JUMP 0x08084559
```

**It does NOT set VAR79** (no op `0x2d` VAR[121] anywhere in it).
It CALLs the award routine with whatever VAR79 currently holds. It is
a re-fire path, not a couple selector: if VAR79 was set to 7 by the
entry cutscene, stepping on a sel-2 tile re-invokes the award routine
with VAR79=7 (the award routine itself guards re-entry via FLAG258,
set to 1 by the award subroutine before the CALL — see §1; the exact
FLAG258 gate semantics inside `0x080d0fb0` were not re-decoded here).
If VAR79 is 0/stale, the handler fires the routine with no couple
selected. **Do not treat a sel-2 step as the reunion trigger.**

---

## 5. The lessons are separable from the award (traced)

The three 4/1 lessons in the award region are independent entry
points, each also reachable from menu-item handlers — they do **not**
imply the award fired:

- **Tinglie (word 78, VAR118=78)** at `0x080857c7` (FLAG148==1 →
  `0x08085809`; else VAR41=1, CALL `0x084aadf7`, FLAG233=1,
  VAR118=78). CALLed from menu-item handler `0x08084cdb` (case 9's
  5-item menu item 1, via `0x08084c8b`). Reachable from case 9 only.
- **Ta-Dah (word 50, VAR118=50)** at `0x0808581f` (FLAG120==1 →
  `0x0808584c`; else VAR41=2, …, VAR118=50). CALLed from menu-item
  handler `0x08084de4` (the 2-item menu item 1 after VAR130=6).
- **Jamout (word 76, VAR118=76)** at `0x08085862` (FLAG146==1 →
  `0x0808588f`; else VAR41=3, …, VAR118=76). CALLed from phase C
  (`0x08085728`) and from menu code.

The award subroutine ends at `0x080857c6` (op `0x1f`) and does **not**
fall through into Tinglie. A live Tinglie learn therefore proves
nothing about VAR79=7; only selector 7 + loves increment in the RAM
log proves the award.

---

## 6. The gates: VAR130==8 and VAR416==4 (traced; upstream is 4/2)

### VAR130 (the 4/1 story phase) — whole-ROM write census

| write | location | context |
|---|---|---|
| `0x0808462f`: =1 | 4/1 entry machine | VAR130==0 → 1 on entry |
| `0x08084642`: =3 | 4/1 entry machine | VAR130==2 & VAR136>=2 → 3 on entry |
| `0x0808532d`: =2 | entry cutscene `0x08085308` (VAR130==1) | after phase-1 cutscene |
| `0x080853c6`: =4 | entry cutscene `0x08085354` (VAR130==3) | after phase-3 cutscene |
| `0x08084da3`: =6 | menu handler (case 8, 5-item item 1) | 4/1 gameplay |
| `0x08084dfd`: =7 | 2-item menu item 1 (after VAR130=6) | 4/1 gameplay; also CALLs Ta-Dah (`0x08084de4`) |
| **`0x08086832`: =8** | **4/2 tile/cutscene code** | set by 4/2, then RELOAD 1 back to 4/1 |
| `0x080854f6`/`0x080855a5`: =9 | phases A/B of the entry cutscene | |
| `0x08085700`: =10 | phase C (award) | |
| `0x08087c37`: =5 | 4/2 entry machine | |
| `0x08088486`: =11 | 4/3-range code | |

**No VAR130=8 write exists in 4/1's own code.** It is written only
at `0x08086832`, which is inside 4/2 (4/2 entry `0x08086580`,
4/3 entry `0x08089920`). Reached by JUMPs from three 4/2 handlers
(`0x08087580`, `0x080875b1`, `0x080876a6`); the block then CALLs
`0x084a9fcc` and RELOADs 1 (back to 4/1). The `0x080876a6` path is
gated on FLAG278/FLAG279/VAR131==6. The FLAG12 (Up) fall-through
into `0x08086820` hits a RELOAD 1 *before* the VAR130=8 write, so it
does not set it — only the three JUMP referrers do.

### VAR416 (the phase selector) — whole-ROM write census

No VAR416 write exists in the entire 4/1 script range
(`0x08084000–0x08087000`). In the Sandy Bay area it is written only
in 4/2:

- `0x08087d7f`: VAR416=4, gated **VAR131==6** (branch `0x08087d68`).
  Other 4/2 writes in the same machine (`0x08087cef`): VAR416=1
  (`0x08087d4e`, FLAG278=1), =2 (`0x08087d5b`, FLAG279=1), =1
  (`0x08087d72`).
- `0x08087c3c`: VAR416=3 (4/2 cutscene).
- `0x08087c37`: VAR130=5 (same 4/2 block).

VAR131=6 is set at `0x080878d4` (4/2 cutscene, reached by
fall-through inside a long cutscene block; no JUMP/CALL referrer —
the block itself is the trigger, not yet pinned to a tile/menu).
The 4/2 entry machine (`0x08086643`) advances VAR131 0→1 and
≥4→4, and reads VAR131==3/5/6 as branch conditions.

**Net upstream precondition (traced, 4/2-side detail partial):**
in 4/2, advance VAR131 to 6 (cutscene `0x080878d4`), which enables
VAR416=4 (`0x08087d7f`); separately reach a 4/2 handler that sets
VAR130=8 and RELOADs to 4/1 (`0x08086832` via `0x08087580` /
`0x080875b1` / `0x080876a6`); then 4/1 entry runs phase C and the
award fires. The exact 4/2 tile/menu that starts the VAR131=6
cutscene is **not pinned** (open item).

### 4/1-side progression (traced)

Entry cutscenes advance VAR130 0→1→2→3→4 across visits
(entry machine + `0x0808529c`/`0x08085349`). Menu play advances
VAR130 to 6 then 7 (`0x08084da3`, `0x08084dfd`). **Caveat:** the
VAR130=6/7 menu handlers sit behind cases 7/8/9 (sels 7/8/9),
which have no trigger in the live VAR130=1 attr map (§4). How
those sels become available is **unpinned** — see §8: the 4/1 attr
blob is VAR130-selected (§8), so later VAR130 values may install
different tile selectors. This does not affect the award verdict
(the award is entry-only regardless), but it blocks a complete
live walkthrough of the VAR130 4→6→7 leg from the current checkin.

---

## 7. (c) Ent 30 — identity, placement, and the sel-13 X rect (traced)

**Records (installed at 4/1 setup).** Setup `0x0808465d` installs
reclist `0x080e2880` via op `0x20` at `0x08084791` (live-verified in
`records_41c.txt`): `[ent 30, sel 0, beh 2, off (12,8), ext (26,12)]`
(collision) and `[ent 30, sel 13, beh 0, off (16,24), ext (32,0)]`
(X-record). The beach NPCs (ents 2/12/13/14/15/16/19/31) have no
records — confirmed by the live table.

**Placement (traced).** The 4/1 setup does **not** PLACE any entity
(no op `0x0f` in `0x0808465d–0x080847e0`). Instead, setup CALLs the
placement routine `0x080863d3` at `0x080847b4`:

```
0x080863d3: PLACE ent=31 tile=(32,11)     (always)
0x080863e1: VAR[437]==1 -> 0x080863f0
0x080863eb: JUMP 0x080863fe                 (END)
0x080863f0: PLACE ent=30 tile=(6,16)       (only if VAR437==1)
0x080863fe: op 0x1f
```

Ent 31 at origin tile (32,11) → feet (34,14), matching the live ent
dump (idx 31 at (34,14)) — this confirms PLACE tile = origin tile
(origin px = tile×8; feet = origin + (20,28) px).

VAR437 writes (whole ROM): `0x08084650`=0 (4/1 entry machine resets
it unless already 1), `0x08084e5e`=2 (case-13 menu item 2),
`0x0808507b`=1 (menu handler `0x08085071`, case-12 item 3),
`0x080a90b5`=2 (other room), `0x080c2204`=0. **In the live checkin
VAR437 is presumably 0** (neither setter has run — both sit behind
sels 12/13 with no live trigger for sel 12), so **ent 30 is
unplaced at setup** — consistent with its absence from the live ent
dump and with X attempts on the beach opening nothing.

**What ent 30 is (provisional):** a hidden/trigger entity, same role
as Clubhouse ent 30 — it carries the room's only X-record but has no
visible beach-NPC identity. Its sprite/role is unpinned; it is
*not* one of the beach NPCs (they have no records). Do not X a beach
NPC expecting sel 13.

**Sel-13 X rect (traced, conditional on placement).** Record rect test
(`0x08007fa0`): hit iff `npc_x + offX − 40 <= subj_origin_x <
npc_x + extX` AND `npc_y + offY − 32 <= subj_origin_y < npc_y +
extY + 8`; player origin = feet − (20,28) px. For sel 13,
off (16,24), ext (32,0):

- If ent 30 is at **(6,16)** (the setup placement, VAR437==1):
  origin px (48,128) → player-feet rect **FC 6–12, FR 19–20**.
- If ent 30 is at **(13,16)** (the transient placement in handler
  `0x08085071`, before it re-places to (6,16) at `0x080850a2`):
  origin px (104,128) → player-feet rect **FC 13–19, FR 19–20**.
- If ent 30 is unplaced (live checkin state, origin (0,0)):
  rect FC 0–6, FR 3–4 (top-left corner, off the beach) — effectively
  unreachable, which is why the live X attempts opened nothing.

**Live implication:** the sel-13 menu is only X-able after VAR437=1
has been set (case-12 item 3, itself behind sel 12 — no live
trigger) and 4/1 re-entered. In the current checkin, **do not spend
live time hunting the sel-13 menu**; it is not the award path (§3)
and its NPC is not currently placed.

---

## 8. Open items / provisional labels

- **4/2 trigger for VAR131=6** (`0x080878d4`): the cutscene block
  that sets it is located, but which 4/2 tile/menu starts that block
  is not pinned. Needed for a complete live walkthrough of the
  award chain.
- **VAR130 4→6→7 leg:** the menu handlers exist (cases 7/8/9) but
  need sels 7/8/9. The 4/1 attr blob is VAR130-selected (routine
  `0x080863ff`, BLOB-SEL VAR130, SWITCH n=11, called from setup at
  `0x0808478b`) — later VAR130 values likely install different tile
  selectors. The VAR130→blob mapping was not decoded. **Provisional:**
  cases 7/8/9 become reachable only after VAR130 advances past the
  entry cutscenes.
- **Ent 30 identity/sprite:** provisional (hidden trigger entity).
  Its live position can only be confirmed by an ent dump after
  VAR437=1 + re-entry.
- **FLAG258 gate inside the award routine `0x080d0fb0`:** not
  re-decoded here; the routine's "FLAG258==1 skip" (from s4_k) sits
  *after* the subroutine sets FLAG258=1, so the skip's exact scope
  (setup vs. award) is unresolved. Does not affect the trigger.
- **VAR96==2 re-fire:** if VAR79 is stale/0, the handler CALLs the
  award routine with no couple selected. Whether the routine no-ops
  or mis-fires in that case is unpinned (live observation only).
- **Phase A/B vs. phase C:** phases A/B (VAR416=1/2/3) set VAR130=9
  with no award. What gameplay sets VAR416 to 1/2/3 vs. 4 in 4/2
  (the `0x08087cef` machine reads VAR417/VAR427/VAR131) is traced
  only at the machine level, not to a player action.

## 9. Corrections / notes for the live run

1. **Do not hunt the award inside 4/1 free roam.** No tile, no
   X-record, no menu item there produces VAR79=7. The award is an
   entry cutscene; the live test is: reach 4/2, set VAR130=8 +
   VAR416=4, RELOAD into 4/1, watch for selector 7 + loves
   increment in the RAM log on entry.
2. **Do not use the sel-2 tile strip as the reunion trigger.** The
   VAR96==2 handler CALLs the award routine without setting VAR79
   (§4). A sel-2 step before the entry cutscene proves nothing.
3. **Do not expect the sel-13 menu (or any menu) to lead to the
   award.** Case 13's items are word uses / VAR437=2 / Digdig (§3).
4. **Do not expect X-ing a beach NPC to open anything.** The live
   4/1 record table contains only ent-30 records, and ent 30 is
   unplaced while VAR437==0 (§7).
5. **A Tinglie/Ta-Dah/Jamout learn is not evidence of the award.**
   The lessons are independently callable from menu handlers (§5).
6. **Watch VAR130, not VAR416, as the 4/1 progress marker.**
   VAR130 advances 0→1→2→3→4 at entry and 6→7 in menus; VAR416 is
   never written by 4/1 code and arrives from 4/2 (or 2.14).

## 10. Scripts

| Script | What it does |
|---|---|
| `s7b_a.py` | 4/1 main loop, VAR96 handlers, SWITCH n=13 case bodies |
| `s7b_b.py` | sel-7 handler region dump; referrers into `0x08085400–0x08085862` and into `0x08085775` |
| `s7b_c.py` | CALL-following forward DFS from each main-loop case to `0x08085775` |
| `s7b_d.py` | reachability of handler/lesson/entry addrs from cases vs. entry; referrers into handler entry; VAR416 census |
| `s7b_e.py` | VAR130/131/132/133/416 write censuses; ent-30/ent-22/23 PLACE censuses; 4/2 VAR416 machine |
| `s7b_f.py` | scene-4 subscene table; menu-item handlers (VAR130=6/7); VAR130=8 site context |
| `s7b_g.py` | menu-item handler tail + ent-30 PLACEs; 4/2 entry/main loop; referrers into VAR130=8; 4/1 roomdata scan |
| `s7b_h.py` | VAR130=8 JUMP referrer contexts; VAR131=6 site; referrers into VAR131=6 / VAR416=4; 4/1 setup op-`0x0f` check; ent-30 placement context |
| `s7b_i.py` | BFS shortest path case 13 → Tinglie (via main loop + case 9) and case 13 → award (none); referrers into ent-30 placement routine; menu-id reads |
| `s7b_j.py` | ent-30 placement routine dump; VAR437 census; 4/1 setup CALL list |
