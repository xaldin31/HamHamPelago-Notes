# Word-menu / item-use / NPC-triggered exits from Wild Woods (scene 6) — static trace

**Date:** 2026-11-07
**Scope:** static only. No emulator, no BizHawk, no live game state, no repo files touched.
**Base ROM:** `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`
**Probes:** `wxwn_a.py`–`wxwn_o.py` in `~/workspace/hamtaro/` (prefix `wxwn_`)
**Method:** hamtools events walker (`g11_lib.py`: `events.walk`, `dfs`, `linear`, `decode`)
+ raw-byte census + Capstone Thumb disassembly + LZ77 decompression. Two independent
methods were used for every candidate: (i) forward pruned DFS from each menu item
branch / SEL handler, (ii) reverse BFS from each LOAD/RELOAD back to its anchors,
with main-loop dispatch regions as stop nodes so a branch that JMPs back to the
main loop cannot leak into other handlers (the false-positive mode that produced
the loves20 §8.4 / bw40 errors — see §7). A candidate is only reported as real
if both methods agree.
**Lineage facts used:** Lookie + Bluhoo learned; Tuggie / Snorklie / Hamscope NOT
learned; VAR130=10 (Ta-Dah closed); FLAG173=0; FLAG312=0; FLAG240=0; FLAG386=1;
FLAG67=1; area flags 68/69/70=1; FLAG390=0; FLAG400=0; VAR197=1; loves=0;
VAR140=2 (Slingshot granted); FLAG422=0 (never entered Spat); VAR19=0; VAR201=1,
FLAG423=0 (Bluhoo NPC not placed); word 15 (Hamteam) not learned; word 40
(Clingie / "Entry card") not learned. Max loves from sandy-41 is 18 < 20
(MEMORY 2026-11-07), so the 6/19 loves==20 cutscene stays closed.

## 0. Verdict (read this first)

**No NEW usable exit from Wild Woods exists in the current save lineage.**
The complete census of scene-change ops in scene 6 (§1) finds exactly five
word/NPC-triggered LOAD-outs (scene != 6), and all five are dead, circular, or
blocked in this lineage. No item-use LOAD-out exists (§3). No NPC handler
other than the known Bluhoo one LOADs out (§4).

The five word/NPC LOAD-outs (all of scene 6, exhaustive — see §1):

| # | Room / trigger | Word / menu | LOAD | Status in this lineage |
|---|---|---|---|---|
| 1 | 6/6 SEL=3 (Inventor tile) menu item 1 **Hamha** → Yep | Hamha (word 1) | scene 7 (Spat) `0x080b5290` | **BLOCKED** — same chain as sel-17: needs VAR140==5 (live 2) + FLAG422==1 (live 0). New detail: Hamha, not just the award fragment, enters the chain (§2.1). |
| 2 | 6/12 SEL=1 menu item 4 **Digdig** | Digdig (word 4) | scene 10 `0x080bd994` | **DEAD trigger** — no sel-1 tile or NPC in 6/12 (confirms sel1_612_digdig). |
| 3 | 6/17 SEL=12 (ent 16) menu item 5 **Bluhoo** → Yep | Bluhoo (word 45) | scene 2 `0x080c3426` | **CIRCULAR, excluded** — needs VAR201=7 ← FLAG423 ← Sunny Peak; live VAR201=1, FLAG423=0, NPC not placed. |
| 4 | 6/19 SEL=11 menu item 4 **Digdig** | Digdig (word 4) | scene 9 (Boutique) `0x080c60e7` | **DEAD trigger** — no sel-11 tile or NPC in 6/19 (reclist sels 10,12,8,9,4,5,6,7; attr map only sel-2/3). Gate VAR19≠3 passes live (VAR19=0). |
| 5 | 6/15 SEL=2 **tile** (row 5, cols 17–21) — no word | — (direct handler) | scene 9 (Boutique) `0x080c16bb` | **REAL and UNGATED, but 6/15 itself is unreachable** (§5). Corrects bw40 §5 (the Boutique LOAD is in the SEL=2 handler, NOT the Entry-card menu item 5). |

Plus the exit-menu LOAD scene 10 in every room (VAR96==4 branch) — dead trigger
per `var96_trigger_2026-11-07.md`, and **no word/item/NPC handler sets VAR96=3
or CALLs the exit menu** (zero hits in the full menu census, §2.5).

Word/NPC-triggered **RELOAD-outs** (intra-scene, 6/x → 6/y) do exist, but none
leaves scene 6: 6/7 → 6/11 (menu items 1–5), 6/12 Entry-card → 6/11,
6/15 Entry-card → 6/16, 6/17 Entry-card → 6/15, 6/13 SEL=12/13/14 → 6/9/6/12/6/6,
plus plain tile RELOADs in 6/2, 6/6, 6/9, 6/10. Full list in §2.4/§4.

## 1. Complete LOAD census for scene 6 (the "prove none exists" base)

Raw census of **all** `LOAD` (op `0x0e`) commands in the scene-6 code span
`0x080b1dac`–`0x080c6f18` (`wxwn_c.py`), cross-checked against per-room DFS
with and without CALL-following (`wxwn_a.py`, `wxwn_b.py`):

- Per room, the exit-menu return dispatch contributes exactly `LOAD scene 6`
  (VAR96==1 branch) + `LOAD scene 10` (VAR96==4 branch). Present in every room
  except 6/3, 6/13 (pair at `0x080be9d0`/`0x080be9e6`, reached only via the
  dispatch), and 6/19 (pair at `0x080c5d0b`/`0x080c5d21`).
- The **only** other LOADs in the whole span are the five in the verdict table
  (`0x080b5290` scene 7, `0x080bd994` scene 10, `0x080c16bb` scene 9,
  `0x080c3426` scene 2, `0x080c60e7` scene 9), plus `LOAD scene 0` stubs at
  `0x080b1e18` (6/0 router) and `0x080c6ccc` (shared routine tail).
- Follow-CALL DFS from every room entry adds **no** further LOAD: the only
  additional menu reached is the exit menu itself (`0x080b1ea7`, 9-item
  destination menu `[162,163,164,165,166,167,95,96,103]`), and the loves==20
  cutscene LOAD at `0x080dc4e3` (reached from the 6/19 entry only).
- Raw-byte check (`wxwn_n.py`): 84 `0x0e` bytes in the span are not decoded
  commands; every one sits inside a multi-byte operand (RECORDS operands,
  op `0x0f`/`0x13`/`0x3b`/`0x3c`/`0x3e` operands, NATIVE extra bytes, BR
  target addresses) — none is a missed LOAD, except two 8-byte sequences
  (`0x080b1e9a`, `0x080c6d00`: `0e 0a 05 0c …`) sitting after RELOAD-stub
  tables with **no incoming edge ROM-wide** (no predecessor, no SWITCH
  target). They are unreachable dead bytes, not a missed exit; even if
  executed they would be `LOAD scene 10` in the 6/0-router tail / shared
  destination-menu routine — the same world-map destination the dead exit
  menu already offers, not a new Wild Woods exit. Noted here so the
  completeness claim is honest (cf. the `0x080bfecd` walker-miss precedent
  in the hamscope trace).

## 2. Word-menu exits (§1 of task)

All 154 MENU ops in the scene-6 span were traced item-by-item (`wxwn_e.py`),
then every LOAD/RELOAD hit was re-verified by reverse BFS (`wxwn_f.py`).
Word names/flags from `words.json` (repo data). "?" rule applies throughout:
selecting an unlearned word shows "You haven't learned that" and does NOT run
the handler (proven live 2026-11-07).

### 2.1 REAL word-triggered LOAD-outs

**6/6 SEL=3 → LOAD scene 7 (Spat Tower), via Hamha — same blocked chain,
broader trigger than previously documented.**
- SEL=3 is the Inventor tile (`0x0003`, best tile (28,20)); handler `0x080b4ee0`
  opens the 5-item menu `[1,2,3,4,61]` (Hamha, Hif-Hif, Tack-Q, Digdig,
  **Putput**) at `0x080b4ee9`, SWITCH `0x080b4ef3`.
- Item 1 (Hamha) → `0x080b4fd7`: CALL `0x080be412` (skip-if-VAR19==3 stub),
  speak CALLs, then `SEL=VAR140`, SWITCH n=6 at `0x080b4fe9` → target[4]
  `0x080b50ea` (VAR140==5) → `BRFLAG flag422 sense=1 → 0x080b5163` →
  Yep/No menu `[7,8]` at `0x080b5178` → item 1 Yep → `0x080b5191` → cutscene →
  **`LOAD scene 7` at `0x080b5290`**. Reverse BFS anchors: SEL=3 handler,
  menu item 1, SWITCH target[4], Yep item 1 — all four confirmed.
- Gates (all must hold): **VAR140==5** (live **2** — Slingshot grant only),
  **FLAG422==1** (live **0** — set only inside Spat Tower 7/1, `0x080c7ea6`),
  **VAR19≠3** (live 0, passes). Items 2–4 of this menu do NOT reach the
  LOAD; item 5 (Putput) is the Slingshot grant (FLAG196=1, VAR140=2).
- This is the sel-17 Spat-exit chain (`sel17_spat_exit_2026-11-06.md`):
  VAR140 must advance 2 → 3 (Bog fragment, needs FLAG173=1 + Ta-Dah
  FLAG120=1 — both 0 live, Ta-Dah window closed at VAR130=10) → 4 (sel-17
  award) → 5 (re-entry). **Blocked, not a new exit** — but the trigger is
  broader than the prior description: any Hamha selection at the Inventor
  once VAR140==5 and FLAG422==1 enters the exit, not only the award fragment.

**6/12 SEL=1 → LOAD scene 10 (world map), via Digdig — handler real, trigger dead.**
- Handler `0x080bd934` (tile SWITCH n=18 target[0]) opens 4-item menu
  `[1,2,3,4]` at `0x080bd939`; item 4 (Digdig) → `0x080bd973` →
  **`LOAD scene 10` at `0x080bd994`**. No BR gate on the linear path.
  Reverse BFS anchors: SEL=1 handler + menu item 4. Confirms bw40 §2's code
  path and sel1_612_digdig's trigger verdict: no sel-1 tile in the 6/12 attr
  map (selectors sel-2/3/4/10 only; VAR181==12 variant adds sel-15/16) and
  no sel-1 record in reclist `0x080e30c0` (sels 5,7,9,12,13,16,17,18).
  Live-confirmed dead (walked 6/17→6/16→6/12, pinned, no Digdig menu).

**6/17 SEL=12 → LOAD scene 2 (Sunny 2/5), via Bluhoo — KNOWN, circular (excluded).**
- Handler `0x080c2e4d`, menu `[1,2,3,4,45,0]` at `0x080c2e56`; item 5
  (Bluhoo) → `0x080c32e4` → Yep/No menu at `0x080c332b` → item 1 Yep →
  FLAG690=1, VAR15=5, **`LOAD scene 2` at `0x080c3426`**. (Item 2 No-P
  only loops back to the Yep/No menu — reverse BFS shows it as an anchor
  only via the re-prompt, not a direct LOAD.) Gates: none in-handler beyond
  Bluhoo learned (FLAG115=1 live). Blocked upstream: SEL=12 is NPC ent 16,
  placed only when VAR201=7; live VAR201=1, FLAG423=0, ent 16 not placed
  (`sel12_617_2026-11-07.md`).

**6/19 SEL=11 → LOAD scene 9 (Boutique), via Digdig — handler real, trigger dead.**
- Handler `0x080c5e41` (tile SWITCH n=13 target[10]) opens 4-item menu
  `[1,2,3,4]` at `0x080c5e46`; item 4 (Digdig) → `0x080c60b7`:
  `BR var19==3 → 0x080c60e9` (skip) → **`LOAD scene 9` at `0x080c60e7`**.
  Reverse BFS anchors: SEL=11 handler + menu item 4. Gate VAR19≠3 passes
  live (VAR19=0); Digdig learned (FLAG74, presumed 1 — used in Sunny 2.9/2.8).
  Trigger dead: no sel-11 tile in the 6/19 attr map (only Tile B sel-2 row 46,
  sel-3 col 46) and no sel-11 record in reclist `0x080c6c00` (sels
  10,12,8,9,4,5,6,7).

### 2.2 Word-triggered RELOAD-outs (intra-scene only)

| Room / menu | Item → target | Destination |
|---|---|---|
| 6/7 SEL=6 menu `[1,2,3,4,10,41,0]` (`0x080b7096`) | items 1–5 (Hamha, Hif-Hif, Tack-Q, Digdig, **Lookie**) → tail `0x080b7431` | **RELOAD 11** (`0x080b75cc`) — gates var175==0 AND var422>=3 (live values unknown, not in lineage facts). Item 6 (**Hamscope**) does NOT reach it (separate FLAG672/688 fragment). 6/7 has no reclist, so SEL=6 is tile-triggered. |
| 6/12 SEL=11 Entry-card menu `[1,2,3,4,40,0]` (`0x080be24e`) | item 5 **Clingie** (word 40) → `0x080be277` | **RELOAD 11** (`0x080be2ba`); gate BR var19==3 → skip. Needs word 40 (unlearned live). |
| 6/15 SEL=3 Entry-card menu `[1,2,3,4,40,0]` (`0x080c166e`) | item 5 **Clingie** → `0x080c1771` | **RELOAD 16** (`0x080c17ad`); gate BR var19==3 → skip. Needs word 40 (unlearned). **This corrects bw40 §5** — item 5 does NOT LOAD the Boutique (see §5). |
| 6/17 SEL=4 Entry-card menu `[1,2,3,4,40,0]` (`0x080c2dc7`) | item 5 **Clingie** → `0x080c3014` | **RELOAD 15** (`0x080c305b`); gate BR var19==3 → skip. Needs word 40 (unlearned). |
| 6/0 router menu `[162..167]` (`0x080b1dee`) | items 1–6 | RELOAD 12/1/5/9/14/15 (`0x080b1e8a/74/7c/84/8e/90`). Reached only via LOAD scene 6 (exit-menu VAR96==1 branch). |

### 2.3 Word menus with NO LOAD/RELOAD from any item (traced, both methods)

- **6/14 SEL=7 menu** `[1,2,3,4,48,0,10,0,21,0,41,0]` (`0x080c064c` and
  duplicate `0x080c06c8`): items Heyhoo (48), Lookie (10), Snorklie (21),
  Hamscope (41). No LOAD/RELOAD from any item branch. The wait handler
  `0x080c0a72` → FLAG390 subroutine `0x080c0d2b`; raw scan of
  `0x080c0a00`–`0x080c1100` finds **zero** LOAD/RELOAD ops. Selecting a
  wait-handler word runs the beehive dispatcher / FLAG390 check only; it
  cannot change scene. (Lookie live-tested: beehive dialogue only,
  FLAG390=0. Snorklie/Hamscope unlearned live, so their handlers cannot run
  yet — but the traced branches contain no scene change regardless.)
  Same verdict for the 6-item Heyhoo menu (`0x080c061e`) and 8-item
  Lookie/Hamscope menu (`0x080c0692`) in 6/14, and the plain menus in 6/14
  including SEL=10 (`0x080c1047` — a 4-item word menu, NOT an Entry-card
  menu; confirms the bw40 §3 correction).
- **6/13 SEL=8 menu** (Wait-Q lesson, NPC ent 16): lesson only
  (FLAG140=1, VAR176=1 at `0x080bed43`). No LOAD/RELOAD. The Hamscope
  single-item menu `[41]` at `0x080bf4ef` (inside the SEL=12/13/14 cutscene
  fragment) → SWITCH n=1 → `0x080bf504` → JMP `0x080bf40f`; no scene change.
- **6/19 Bizzaroo (81) / Lovedove (77) menus** (`0x080c5efe`
  `[1,2,3,4,81,0]`, `0x080c5f2e` `[1,2,3,4,81,0,77,0]`; flags 151/147):
  forward DFS (budget 600) and reverse BFS from all three 6/19 LOADs agree —
  no LOAD/RELOAD from any item. Branches are NPC dialogue/quest fragments
  (Bizzaroo: `BR var109>=3`, `SETVAR var109=3`; Lovedove: NATIVE
  `0x08049761`, `BR var0==4`). Learned states unknown live; irrelevant to
  the verdict (unlearned → "?" → handler never runs; learned → handler runs
  but does not LOAD).
- **6/5 menu** `[1,2,3,4,50,0,64,0]` (`0x080b4352`): Ta-Dah (50),
  Pooie (64) — no LOAD/RELOAD from any item.
- **6/6 menus** `[1,2,3,4,50]` Ta-Dah (`0x080b4f4f`), `[1,2,3,4,10]`
  Lookie (`0x080b4f79`, `0x080b4fa3`) — no LOAD/RELOAD (the LOAD7 path runs
  only through the SEL=3 menu's item 1, §2.1).
- **6/7 menu** `[1,2,3,4,10,41,0]` item 6 Hamscope — no LOAD/RELOAD
  (see §2.2: only items 1–5 reach RELOAD 11).
- **6/8 menu** `[1,2,3,4,26,0]` Minglie (26, `0x080b8c8e`) — no LOAD/RELOAD.
- **6/15 Wait-Q menu** `[1,2,3,4,70,0]` (`0x080c15da`) — no LOAD/RELOAD.
- **6/17 Hamteam menu** `[1,2,3,4,15,0]` (`0x080c2e03`, word 15 → FLAG428
  fragment) — no LOAD/RELOAD. (Word 15 not learned live, so the item shows
  "?" anyway.)
- **6/2 menus** `[1,2,3,4,7,8]` (`0x080b3058`, `0x080b3086` — items 5/6 are
  Yep-P/No-P words, not a Yep/No menu) — no LOAD/RELOAD.
- **6/18 choice menu** `[228,229,230]` (`0x080c54e4`) — not words; no
  LOAD/RELOAD. All other 6/18 menus are plain `[1,2,3,4]` — no LOAD/RELOAD.
- All remaining plain `[1,2,3,4]` menus in 6/1, 6/2, 6/4, 6/5, 6/8, 6/9,
  6/10, 6/11, 6/12, 6/13, 6/14, 6/15, 6/16, 6/17, 6/18, 6/19 — no
  LOAD/RELOAD from any item except the three catalogued above
  (6/12 SEL=1 Digdig, 6/19 SEL=11 Digdig, 6/7 SEL=6 items 1–5).
  (Yep/No `[7,8]` menus elsewhere are confirmations inside already-traced
  branches — 6/6 Spat Yep, 6/17 Bluhoo Yep — not independent exits.)

### 2.4 The exit menu is not fed by any word/item/NPC path

Zero menu-item branches in the full 154-menu census CALL the exit menu
`0x080b1ea2`, and no SEL handler CALLs it either (the only CALL sites are
the 18 main-loop VAR96==3 dispatches). No word/item/NPC handler writes
VAR96=3 (or VAR96 at all). So the exit menu cannot be opened by speaking a
word, using an item, or talking to an NPC — its trigger remains the dead
input-CELL path proven in `var96_trigger_2026-11-07.md`.

### 2.5 Plain tile RELOADs (for completeness — not word/NPC exits)

Room DFS (`wxwn_a.py`) lists every room's tile RELOADs; all stay in scene 6:
6/1→8, 6/2→8, 6/4→10, 6/5→10, 6/6→13, 6/7→11, 6/8→1/2/9, 6/9→8/10/13/3,
6/10→4/5/9, 6/11→7/12/14, 6/12→11/13/16/9, 6/13→9, 6/14→11/18, 6/15→16,
6/16→12/17, 6/17→16/19/15, 6/18→14/19, 6/19→(native-gated; live: SEL=2→17).

## 3. Item-use exits (§2 of task) — none exists

- **Mechanism decoded** (`wxwn_i.py`, `wxwn_j.py`, `wxwn_k.py`): the inventory
  list is built by native `Menu_BuildOwnedItemList` (`0x08034c78`, Thumb entry
  `0x08034c79`). Disassembly: candidate IDs are the 48 bytes at `0x084a7ba0`
  (`0..47`); the flag table at **`0x084a7bd0`** maps item id → flag id
  (`158+id`, except id 47 → 157); each candidate is tested via `0x08001458`
  and owned IDs are collected to RAM `0x030038d0`, with a count-page byte
  written to byte-var 386 (`0x02003990+0x182`). (Correction to the task's
  framing: `0x084a7bd0` is the item→flag table, indexed by item id — the ID
  list itself is at `0x084a7ba0`.)
- **Sole script caller:** routine at `0x080d1833` (NATIVE `0x08034c79`), called
  from `0x080d1828` ← `0x080d14cc` / `0x080d19ce` — all in scene-10 (Status,
  10/5) code. There are **zero** script CALLs to `0x08034c78` anywhere in the
  ROM, and exactly one script NATIVE call (`0x080d1838`). **No scene-6 script
  calls any item routine.**
- **The item screen has no scene-change path:** DFS (follow-CALLs) from the
  10/4 Ham Dictionary entry (`0x080d0207`) and the 10/5 Status entry
  (`0x080d0feb`) finds **zero** LOAD / RELOAD / MENU ops; a raw scan of
  `0x080d0f00`–`0x080d3000` likewise finds zero LOAD and zero MENU ops.
  The Status/item screen is native-driven (pause menu); using an item there
  cannot LOAD a scene. Start/Select open these screens natively from the
  overworld (10/4 dictionary, 10/5 status) and return to the same room —
  they are pause menus, not exits.
- **"Entry card" is not an item:** word 40 is Clingie (flag 110), a Ham-Chat
  word, not one of the 48 inventory items (flags 157–204). Its exits are the
  word-menu RELOADs in §2.2, not item uses.
- **Verdict: no item-use LOAD-out exists in scene 6.** Limit, stated
  plainly: the native item-selection handler inside 10/5 was not fully
  disassembled; the conclusion rests on (a) no script LOAD anywhere in the
  10/5 code region, (b) the item screen's only script interaction being the
  list builder, and (c) no scene-6 code path into the item screen except the
  native pause-menu open/return.

## 4. NPC-triggered exits (§3 of task)

**Reclist layout correction** (`wxwn_d2.py`, `wxwn_d3.py`): op `0x20`
RECORDS' `recl_src` points to a **table of u32 pointers** to 16-byte records
(ent, sel, a, b, c, d, ex, ey), terminated by a pointer to the
(ent=255, sel=255) record (or a null pointer in 6/10, 6/11, 6/12, 6/14).
Records live immediately before the pointer table. (The earlier
`wxwn_d.py` dump read the pointer table as records — wrong; all NPC data
below is from the corrected dump. Note op `0x20` also carries the tilemap
descriptor fields — see `hamscope_trigger_2026-11-07.md` §1.4 — but the
pointer table it references is the genuine reclist: verified against the
known 6/17 SEL=12 record at `0x080c4030` and the 6/13 ents 32/33/34.)

**Active NPC records per room** (b&2 skipped records omitted; a=1 rectangle,
a=0 circle; b&1 AUTO, else A-press):

| Room | NPC sels (ent: sel, trigger) | Reclist |
|---|---|---|
| 6/1 | 16: 3 (A-press ×2 variants) | `0x080e2e30` |
| 6/2 | 16: 3 (AUTO ×2), 19: 4 (A-press ×2) | `0x080e2eb0` |
| 6/4 | 16: 3, 19: 4 (A-press) | `0x080e2f30` |
| 6/9 | 30: 11 (circle), 32: 12 (circle) | `0x080e2fa0` |
| 6/10 | 26: 8 (circle) | `0x080e2fe0` |
| 6/11 | 25: 10, 26: 11 | `0x080e302c` |
| 6/12 | 22: 9 (circle), **16: 5 Bog** (circle), 25: 17, 26: 18 | `0x080e30c0` |
| 6/13 | **32: 14 AUTO, 33: 13 AUTO, 34: 12 AUTO**, 25: 10, 26: 11, 16: 8, 30: 6, 31: 7 | `0x080bfff0` |
| 6/14 | 25: 10 (circle), 26: 11 (circle) | `0x080e3124` |
| 6/15 | 25: 9, 26: 10, 16: 8, 28: 5, 29: 6, 30: 7 | `0x080c2300` |
| 6/16 | **30: 8 AUTO**, 25: 6, 26: 7, 31: 5 | `0x080c2be0` |
| 6/17 | **40: 8 AUTO, 41: 10 AUTO**, **16: 12**, 19: 11, 25: 6, 26: 7, 31: 5 | `0x080c40d0` |
| 6/19 | **32: 10 AUTO**, 16: 12 (×2), 25: 8, 26: 9, 28: 4, 29: 5, 30: 6, 31: 7 | `0x080c6c00` |
| 6/5, 6/6, 6/7, 6/8, 6/18 | **no reclist** (`recl_src=0`) — tile triggers only | — |
| 6/3 | no RECORDS op found in room code | — |

**NPC-handler outcomes** (handler = tile-SWITCH target for that SEL; every
handler traced by forward DFS + reverse BFS from its LOAD/RELOADs):

- **Only NPC-triggered LOAD-out: 6/17 ent 16 sel 12 → Bluhoo → LOAD scene 2**
  (circular, §2.1 #3). No other NPC handler in any room reaches a LOAD.
- **NPC-triggered RELOAD-outs (intra-scene):** 6/13 ents 32/33/34 (sel 14/13/12,
  AUTO) → Hamscope cutscene `0x080bf0a9` → lesson → tail **RELOAD 9 / 12 / 6**
  (`0x080bec5d` / `0x080bec6c` / `0x080bec78`, by entry route VAR40) — back to
  the room you came from, not out of scene 6. Their trigger is itself gated
  (ents 32/33/34 placed only by the cutscene-resume paths, VAR176 3–5;
  see `hamscope_trigger_2026-11-07.md`).
- **Other NPC handlers — no scene change:** 6/12 ent 16 sel 5 (Bog) → 8-item
  menu `[1,2,3,4,19,0,50,0]`; item 7 Ta-Dah → word-40 lesson fragment
  (`0x080be425`, `SETVAR var118=40`) gated on Ta-Dah learned (FLAG120=0 live)
  + FLAG201 (live unknown) — a lesson, not an exit. 6/17 ent 40 sel 8 (AUTO)
  / ent 41 sel 10 (AUTO) / ent 19 sel 11 → the VAR201 phase machine
  (VAR201 → 6 → 7, FLAG428 via word 15) — no scene change; blocked upstream
  (VAR201=1 live, no in-6/17 writer to 5; FLAG423=0). 6/12 ent 25 sel 17 →
  Inventor+wife award fragment (VAR140==3, FLAG173=1, Ta-Dah — blocked);
  ent 26 sel 18 → sel-18 award, entry-gated on VAR198==4, **closed**
  (VAR19==3 unachievable per MEMORY 2026-11-07). 6/14 ents 25/26, 6/15
  ents 25/26/16/28/29/30, 6/16 ents 25/26/31, 6/17 ents 25/26/31,
  6/19 ents 25/26/28/29/30/31, 6/1/6/2/6/4 ent 16/19, 6/9 ents 30/32,
  6/10 ent 26, 6/11 ents 25/26 → plain 4-item word menus / dialogue
  fragments; no LOAD/RELOAD from any item branch (full census §2.3).
  6/19 ent 32 sel 10 (AUTO) and ent 16 sel 12 → the Bizzaroo/Lovedove menu
  handlers (§2.3) — no LOAD/RELOAD.
- NPC handlers that call the award/learn dispatcher (`0x080d1644`,
  lesson routines) never LOAD: the award handler's only scene effect is
  the loves/points increment; the lesson routines set word flags.
  No NPC handler CALLs the exit-menu routine.

## 5. NEW finding: 6/15 SEL=2 tile → Boutique, ungated — but 6/15 is unreachable

This corrects `boutique_word40_exit_2026-11-07.md` §5 (which attributed the
Boutique LOAD to the Entry-card menu's item 5).

- **The Boutique LOAD belongs to the SEL=2 handler, not the Entry-card menu.**
  Reverse BFS from `LOAD scene 9` (`0x080c16bb`) finds exactly one anchor:
  tile-SWITCH `0x080c1469` target[1] (SEL=2) → `0x080c1697`. The Entry-card
  menu item 5 (`0x080c1771`) is **not** an anchor for it — it leads to
  RELOAD 16 (§2.2). The bw40 claim "item 5 → SETVAR var15=1 → LOAD scene 9"
  conflated two adjacent code regions (the SEL=2 handler's code sits between
  the menu op at `0x080c166e` and its SWITCH targets in address order).
- **Handler** (`0x080c1697`, linear, no branches): CALL `0x084aba08`
  (speak), op `0x02`, SETWORDVAR var34=136 / var35=32, CALL `0x084aa220`
  (input-wait), CALL `0x080c1ba4` (3-command flag-bookkeeping subroutine:
  `BRFLAG flag686` then op `0x0b` on both branches, RET — no LOAD/RELOAD,
  returns unconditionally), `SETVAR var127=6`, `SETVAR var15=1`,
  **`LOAD scene 9` at `0x080c16bb`**. No BR/BRFLAG gate on the path: the
  LOAD is unconditional once the handler runs. (VAR127=6 is the Boutique's
  return-destination marker — 9/1's dispatch sends VAR127=6 back to scene 6;
  VAR15=1 routes 9/0 → RELOAD 1, the Boutique main room.)
- **Trigger:** SEL=2 is a **Tile B** strip in the 6/15 attr map (LZ77 blob
  `0x083b93e4` → `0x0201e2d0`, op `0x07` at `0x080c1fd0`; decompressed 4608
  bytes): exactly 5 tiles, **row 5, cols 17–21**, and it is the map's only
  selector. Tile B = A-press (ACTION) trigger. No NPC record with sel 2
  exists in 6/15. No word, flag, or couple prerequisite.
- **Why it does not open a current exit:** 6/15 has exactly two entry
  routes, and both are blocked. RELOAD 15 exists at exactly two sites
  ROM-wide in scene 6 (`wxwn_g.py`): `0x080b1e90` (6/0 router, VAR15=15 —
  reachable only via exit-menu item 6, dead trigger) and `0x080c305b`
  (6/17 Entry-card menu item 5 — needs word 40 Clingie, unlearned, and
  itself gated on Ta-Dah/FLAG201 via the 6/12 Bog lesson). No tile in any
  Wild Woods room RELOADs 15. So the ungated 6/15→Boutique leg is real but
  stranded behind an unreachable room. It matters for a future save that
  reaches 6/15 (e.g. via the exit menu if its trigger is ever found, or
  with word 40 learned): from 6/15, the Boutique needs no word at all, and
  the Boutique's own `LOAD scene 10` (`0x080cc807`, 9/1, ungated
  leave-the-shop exit per bw40 §4) then reaches the world map.

## 6. Reachability in the current save lineage (summary)

| Candidate exit | Needs | Live state | Verdict |
|---|---|---|---|
| 6/19 cutscene → world map | loves==20 | loves=0, max 18 from sandy-41 | Unreachable |
| Exit menu (all rooms) → world map | VAR96==3 trigger | No input produces it; no word/item/NPC feeds it | Dead |
| 6/17 Bluhoo → Sunny 2/5 | VAR201=7 ← FLAG423 | VAR201=1, FLAG423=0, NPC absent | Circular + unplaced |
| 6/6 Hamha → Spat Tower | VAR140==5, FLAG422==1, VAR19≠3 | VAR140=2, FLAG422=0, VAR19=0 ✓ | Blocked (Ta-Dah/FLAG173 chain) |
| 6/12 Digdig → world map | SEL=1 trigger | No sel-1 tile/NPC | Dead trigger |
| 6/19 Digdig → Boutique | SEL=11 trigger | No sel-11 tile/NPC | Dead trigger |
| 6/15 SEL=2 tile → Boutique | Reach 6/15 first | 6/15 unreachable (exit menu / word 40) | Stranded (room unreachable) |
| 6/14 wait words → FLAG390 | Snorklie/Hamscope learned | Not learned; branches contain no scene change anyway | Not an exit |
| 6/7 menu → RELOAD 11 | var175==0, var422>=3 | Unknown; intra-scene only | Not an exit from scene 6 |
| Any item use → anywhere | — | No item-use LOAD exists | Not an exit |
| 6/13 SEL=12/13/14 → Hamscope | VAR176 3–5 (resume placement) | VAR176=1 | Dead trigger (cutscene itself would only RELOAD intra-scene) |

**Bottom line for the parent:** nothing in the word-menu / item-use / NPC
space opens a new exit from Wild Woods in this lineage. The only
not-previously-documented route fragment is the ungated 6/15 SEL=2 →
Boutique leg (§5), which still needs 6/15 entry. The decision space is
unchanged: (a) restart the Wild Woods leg from a save where awards were
earned naturally (loves accumulates), or (c) re-scope the FLAG390 /
defeat_spat verification — per the parent's framing and the MEMORY update
(max loves 18 from sandy-41; sel-18 closed).

## 7. Corrections to prior reports

| Prior claim | Correction (this trace) |
|---|---|
| bw40 §5: "6/15 Entry-card menu item 5 → SETVAR var15=1 → LOAD scene 9 (Boutique)" | **Wrong.** Item 5 → RELOAD 16 (`0x080c17ad`). The LOAD scene 9 is in the **SEL=2 tile handler** (`0x080c1697` → `0x080c16bb`), ungated, no word 40 needed. (Reverse BFS: SEL=2 handler is the sole anchor.) |
| bw40 §5 / loves20 §8.4: "6/17 SEL=4 Entry-card item 5 LOADs scene 9" | Already corrected in bw40 §3 (RELOAD 15); re-confirmed here by reverse BFS (anchors: SEL=4 handler + menu item 5 → `0x080c305b`). |
| loves20 §8.4: "6/14 SEL=10 menu LOADs scene 9" | Already corrected in bw40 §3; re-confirmed (6/14 SEL=10 is a plain 4-item menu, no LOAD/RELOAD). |
| bw40 §2 (implied): the 6/6 Spat exit is entered only via the sel-17 award fragment | **Broadened.** The SEL=3 (Inventor) menu's item 1 (Hamha) also enters the exit chain (VAR140 dispatch → Yep/No → LOAD 7). Same gates, same blocked status — a new trigger detail, not a new exit. |
| loves20 §8.4: "6/15 is isolated" | **Partly wrong** (already corrected in bw40 §5 for reachability via exit-menu item 6). Added here: 6/15's own Boutique leg needs no word 40 — but 6/15 entry is still exit-menu / word-40 gated. |
| sel12_617 / loves20: 6/19 SEL=11 handler described only via its menu | Confirmed end-to-end by reverse BFS: SEL=11 → menu → item 4 Digdig (VAR19≠3) → LOAD scene 9. The handler is real; only its trigger is dead. |
| Task premise: "6/12 SEL=5 Bog menu" listed among word menus | Confirmed: Bog menu is `[1,2,3,4,19,0,50,0]` (Blash-T 19, Ta-Dah 50); no item reaches a LOAD/RELOAD. Its Ta-Dah branch is the word-40 lesson (gated FLAG120=0 + FLAG201), not an exit. |

What still stands: loves==20 unreachable; exit menu trigger dead; Bluhoo
circular; 6/6 Spat exit blocked on Ta-Dah/FLAG173; 6/12 Digdig trigger dead;
6/19 SEL=11 trigger dead; 6/14 wait words cannot change scene; no item-use
LOAD (new here).

## 8. Open items / unknowns (labelled, not guessed)

1. **Live var175 / var422** (gates on the 6/7 → RELOAD 11 word route).
   Irrelevant to leaving scene 6 (intra-scene), but needed if that route is
   ever used for routing inside Wild Woods.
2. **Live FLAG74** (Digdig learned) — presumed 1 (used in Sunny 2.9/2.8);
   only matters for the dead-trigger 6/12 and 6/19 Digdig handlers.
3. **Live FLAG201** — gates the word-40 lesson in the 6/12 Bog fragment;
   only matters if word 40 is ever pursued.
4. **Op `0x0b` semantics** (operand `0xd0`/`0xe2` in the 6/15 SEL=2
   sub-call `0x080c1ba4`): the handler disassembly went off-track; the
   subroutine is flag bookkeeping around FLAG686, returns unconditionally,
   and cannot affect the LOAD — but its exact effect is not decoded.
5. **Two unreachable `LOAD scene 10` byte sequences** (`0x080b1e9a`,
   `0x080c6d00`) with no incoming edge ROM-wide (§1) — dead bytes as far as
   the walker + predecessor scan can tell; a native jumping directly into
   script mid-routine is not excluded in principle, but no such caller was
   found.
6. **Native item-selection handler in 10/5** not fully disassembled (§3) —
   the no-item-LOAD conclusion rests on the region-wide absence of script
   LOAD/MENU ops, not on a full native trace.
7. **6/1 and 6/3 main-loop dispatch** was not fully reconstructed (entries
   are native-dispatched; no tile SWITCH found by the loop heuristic).
   Their LOAD census is still complete (§1: only the exit-pair LOADs, and
   their menus show no LOAD/RELOAD item branches).

## 9. Key addresses

- Scene-6 subscene table `0x084670a0` (16 B/entry); entries 6/1 `0x080b21a0`
  … 6/19 `0x080c5c30` (`wxwn_a.py`).
- Exit menu `0x080b1ea2`; 9-item menu `0x080b1ea7`; item 9 → VAR96=4 at
  `0x080b1f1c`; 6/0 router menu `0x080b1dee`, SWITCH n=19 `0x080b1e21`.
- 6/6 Spat: SEL=3 menu `0x080b4ee9`; item 1 → `0x080b4fd7`; VAR140 SWITCH
  `0x080b4fe9`; FLAG422 gate `0x080b50ea`; Yep/No menu `0x080b5178`;
  **LOAD scene 7 `0x080b5290`**.
- 6/12 Digdig: SEL=1 handler `0x080bd934`; menu `0x080bd939`; item 4 →
  `0x080bd973`; **LOAD scene 10 `0x080bd994`**; reclist `0x080e30c0`.
- 6/15 Boutique: SEL=2 handler `0x080c1697`; sub-call `0x080c1ba4`;
  **LOAD scene 9 `0x080c16bb`**; attr blob `0x083b93e4` (sel-2 Tile B,
  row 5 cols 17–21); Entry-card menu `0x080c166e`, item 5 → RELOAD 16
  `0x080c17ad`; RELOAD 15 sites `0x080b1e90`, `0x080c305b`.
- 6/17 Bluhoo: SEL=12 handler `0x080c2e4d`; menu `0x080c2e56`; item 5 →
  `0x080c32e4`; Yep/No `0x080c332b`; **LOAD scene 2 `0x080c3426`**;
  reclist `0x080c40d0` (pointer table; records precede it).
- 6/19 SEL=11: handler `0x080c5e41`; menu `0x080c5e46`; item 4 Digdig →
  `0x080c60b7` (BR var19==3 skip); **LOAD scene 9 `0x080c60e7`**;
  reclist `0x080c6c00`.
- 6/14 wait: SEL=7 menu `0x080c064c`; wait handler `0x080c0a72`;
  FLAG390 sub `0x080c0d2b`; zero LOAD/RELOAD in `0x080c0a00`–`0x080c1100`.
- 6/13: SEL=12/13/14 handlers `0x080beb3b`/`0x080bebc4`/`0x080bec05`;
  cutscene `0x080bf0a9`; `[41]` menu `0x080bf4ef`; tail RELOADs
  `0x080bec5d` (9) / `0x080bec6c` (12) / `0x080bec78` (6); reclist
  `0x080bfff0` (ents 32/33/34 AUTO).
- 6/7: menu `0x080b7096`; tail `0x080b7431` (BR var175>=1, BR var422<3);
  RELOAD 11 `0x080b75cc`.
- Items: `Menu_BuildOwnedItemList` `0x08034c78` (Thumb `0x08034c79`); ID list
  `0x084a7ba0` (0–47); flag table `0x084a7bd0` (id → flag 158+id, id 47 → 157);
  output list RAM `0x030038d0`; sole script caller `0x080d1833` (NATIVE at
  `0x080d1838`); 10/4 entry `0x080d0207`; 10/5 entry `0x080d0feb`.
- Words: 40 Clingie flag 110; 15 Hamteam flag 85; 21 Snorklie flag 91;
  41 Hamscope flag 111; 45 Bluhoo flag 115; 48 Heyhoo flag 118; 50 Ta-Dah
  flag 120; 64 Pooie flag 134; 70 Wait-Q flag 140; 77 Lovedove flag 147;
  81 Bizzaroo flag 151.
- RAM: VAR140 byte var 140 `0x02003a1c`; VAR19 byte var 19 `0x020039a3`;
  VAR201 `0x02003A59`; VAR96 `0x03002C40`; VAR15 `0x0200399F`;
  FLAG422 byte `0x030021A4` mask `0x40` (set inside Spat Tower 7/1,
  `0x080c7ea6`); FLAG690 byte `0x030021C6` mask `0x04` (the Bluhoo/room-exit
  marker). Byte = `0x03002170 + (flag >> 3)`, mask = `1 << (flag & 7)` —
  verified against FLAG312 = `0x03002197` mask `0x01`.

## 10. Probe inventory (all in `~/workspace/hamtaro/`, static only)

- `wxwn_a.py` — subscene table + per-room DFS (no CALLs): LOAD/RELOAD/MENU census.
- `wxwn_b.py` — per-room DFS with CALL-following.
- `wxwn_c.py` — raw census of all LOAD / RECORDS / non-trivial MENU / SWITCH n≥5 in the scene-6 span.
- `wxwn_d.py` — first (incorrect) reclist dump; superseded by `wxwn_d3.py`.
- `wxwn_d2.py` — reclist layout resolution (pointer table + records).
- `wxwn_d3.py` — corrected reclist dump for every room.
- `wxwn_e.py` — every MENU (154) traced item-by-item (pruned DFS); flags menus with LOAD/RELOAD hits.
- `wxwn_f.py` — reverse BFS from each LOAD/RELOAD of interest to its anchors (leak filter) + shared-routine / region decodes.
- `wxwn_g.py` — 6/15 SEL=2 handler + attr-map census; 6/19 word-81/77 branches; `0x080c6caa` caller census; RELOAD 15 sites.
- `wxwn_h.py` — `0x080c1ba4` decode; 6/13 + 6/14 region scans; reverse-BFS anchors for RELOAD 11/15; item-table dump + xrefs.
- `wxwn_i.py` — Capstone disassembly of `Menu_BuildOwnedItemList`.
- `wxwn_j.py` — its literal pool (misaligned first pass; corrected in `wxwn_k.py`); caller-region disassembly.
- `wxwn_k.py` — aligned pool; sole script NATIVE call to `0x08034c79` at `0x080d1838`.
- `wxwn_l.py` — 10/4 + 10/5 DFS; item-ID list + flag table; raw LOAD/MENU scan of the 10/5 region.
- `wxwn_m.py` — per-SEL-handler table attempt (tile-SWITCH heuristic picked the VAR96 switch in several rooms — its 6/6, 6/9, 6/10 rows are usable; other rooms are covered by `wxwn_a/b/c/e/f` instead; see §8.7).
- `wxwn_n.py` — raw `0x0e` missed-LOAD scan; word flag lookup; op `0x0b` bytes.
- `wxwn_o.py` — the two stub-table `LOAD scene 10` byte sequences (no incoming edges); op `0x0b` handler lookup.
