# var52 tiles trace — exact SEL trigger positions for the Sandy Bay var52 quest

**Date:** 2026-11-10. **Static only** (hamtools + Ghidra-style linear decode; no emulator, ROM, repo, or savestate touched).
**Reads:** `var52_quest_trace_2026-11-10.md` (handlers), `tuggie_lesson_2026-11-07.md` §4 (reclist format), `sandy_bay_report.md` (reclist lead).
**Probes:** `vt_a.py` … `vt_ad.py` (reclists, placements, blob census reuse from `v52_s/t/u`, handler decodes).

## Verdict

All eight SEL triggers are pinned. **Two corrections to the var52 quest trace:**

1. **var52=2 is via SEL=3 (ent 16), NOT SEL=4.** The 7-item menu [49,0,65,0,46,0,63] @0x08097657 is reached through a three-menu chain that starts at SEL=3 (X-press, FLAG6==1): 4-item menu @0x08097603 → item 3 → 7-item menu #2 [6,0,46,0,13,48,0] @0x08097624 → item 5 (word 46) → 7-item menu #1 @0x08097657 → item 7 (word 63) → FLAG684=1 + var52=2. SEL=4 (ent 19) opens a 4-item menu whose item 1 leads to a Yep/No menu that returns to the main loop — a decoy. (Exhaustive referrer scan: no external transfer to 0x08097657 exists except the chain above.)
2. **The 4/10 exits (SEL=1/2/3) and 4/11 SEL=2 are DIRECTION-FLAG-GATED — a pin alone will NOT fire them.** Each has a SWITCH entry that requires a direction flag (FLAG10/11/12) AND FLAG6==0; a pin sets neither, and an X-press sets FLAG6==1 (opens the word menu instead). This is different from 4/7, whose exit handlers RELOAD unconditionally (that is why the pin fired 4/7→4/6). The 4/11 SEL=1 exit has NO flag gate — a pin fires it directly. See §3 for the live workaround (flag-holder Lua).

## Trigger table (all coordinates x=col, y=row)

| Step | Room | SEL | Kind | Tile / NPC | Handler pc | Exit / effect |
|---|---|---|---|---|---|---|
| 1 | 4/10 | 7 | NPC ent 25 | **(14,10)**; pin (14,11) + X | 0x0809235d | 4-item menu → item 2 Hif-hif → **var145=2** |
| 2 | 4/10 | 2 | Tile-A 0x0402 | **col 2, rows 7–26**; pin (2,15) | 0x08092446 entry → 0x08092475 | RELOAD 11 → 4/11 (needs FLAG11 west + FLAG6==0) |
| 3 | 4/11 | 2 | Tile-A 0x0402 | **cols 21–25, rows 2–4**; pin (23,3) | 0x0809347a | FLAG338=1 → RELOAD 14 → 4/14 (needs FLAG12 north + FLAG6==0, var52≠2) |
| 4 | 4/14 | — | entry | — | — | entry cutscene → **var52=1** (automatic) |
| 5 | 4/14 | 3 | NPC ent 16 | **(13,11)**; pin (13,12) + X | 0x0809752e | menu chain → item 7 → **var52=2**, FLAG684=1 |
| 6 | 4/14 | 2 | Tile-A 0x0402 | **cols 14–16, row 35**; pin (15,35) | 0x08097518 | RELOAD 11 → 4/11 (likely needs FLAG13 south + FLAG6==0) |
| 7 | 4/11 | 1 | Tile-A 0x0401 | **col 37, rows 7–26**; pin (37,15) | 0x08093458 | **var52=3** → RELOAD 10 → 4/10 (NO flag gate — pin fires) |
| 8 | 4/10 | — | entry | — | — | entry cutscene → **var52=4** (automatic) |
| 9 | 4/10 | 1 | Tile-A 0x0401 | **col 37, rows 7–26**; pin (37,15) | 0x080923fe entry → 0x0809242d | RELOAD 9 → 4/9 (needs FLAG10 east + FLAG6==0) |
| 10 | 4/9 | — | entry | — | — | entry fragment → **var52=5, FLAG306=1** (automatic) |
| 11 | 4/9 | 4 | Tile-B 0xf900 | **row 5, cols 11–15**; pin + X | 0x08091550 | RELOAD 12 → 4/12 (no flag gate); re-enter 4/9 → var429=3 → SEL=2 → 4/10 |
| 12 | 4/10 | 3 | Tile-A 0x0403 | **cols 18–22, row 3** (rows 1–3 once var145=2); pin (20,3) | 0x08092498 entry → 0x080924b2 | RELOAD 13 → 4/13 (needs FLAG12 north + FLAG6==0; var52≠4) |

NPC interaction method: pin to the tile directly **south** of the NPC (the pin faces UP/north), then X-press (2s hold). The NPC record ext (40,0) means the interaction zone extends from the NPC tile; standing adjacent and facing it is the reliable trigger. Do NOT pin directly onto the NPC tile (the scan looks at the facing tile).

Tile-A interaction method: Tile-A (0x0400|sel) is the "step-on" (AUTO) form. In 4/7 a pin onto the tile fired the exit because 4/7's handlers have no flag gate. In 4/10/4/11/4/14 the handlers ARE flag-gated (§3), so a pin alone is not enough — see the workaround. If D-pad works at the exit tile, step onto it in the exit direction instead (that is the natural trigger and sets the direction flag).

## 1. 4/10 SEL=7 — NPC ent 25 at (14,10) → var145=2

- **Reclist** variant (a) @0x080e2980 (active: `BR var429>=4` selects variant (b); live var429=0 → (a)): ent 19 sel 0 ext (32,16); ent 19 sel 6 ext (40,0); ent 25 sel 0 ext (24,24); **ent 25 sel 7 ext (40,0)**. Full record: ent=25 sel=7 a=0 b=0 c=16 d=16 ext=(40,0).
- **Placement** (setup @0x08092e39, place D @0x0809317c): ent 23 at (14,0), ent 24 at (23,0) always; **ent 25 at (14,10)** iff `var145<2` (`BR var145>=2 → RET` skips it). Live var145=1 → placed. (Place A puts ent 19 SEL=6 at (14,7) when var52<3 and var145<2; place B/C do not place a SEL NPC in the live state.)
- **Handler** 0x0809235d: OP45, MENU count=4 items=[1,2,3,4], SWITCH n=4 targets [0x0809250f, **0x080927bb**, 0x08092523, 0x0809252d]. Item 2 → 0x080927bb → TEXTs → **SETVAR var145=2 @0x0809288b**.
- **Live:** pin (14,11), X-press 2s → verify pc 0x0809235d and a 4-item menu [1,2,3,4] → Down ×1 → item 2 (Hif-hif) → 2s hold → verify var145=2. After var145=2, ent 25 is no longer placed (do not re-trigger SEL=7).

## 2. 4/10 exits SEL=1/2/3 — Tile-A, flag-gated

- **Attr blobs** (op 0x07; both variants censused, LZ77): 0x0833d26c (var145<2, live) and 0x0833d4b8 (var145>=2). Both contain:
  - 0x0401 (20 cells): **col 37, rows 7–26** → SEL=1.
  - 0x0402 (20 cells): **col 2, rows 7–26** → SEL=2.
  - 0x0403: **cols 18–22, row 3** (0x0833d26c) / **rows 1–3** (0x0833d4b8) → SEL=3.
  - (Control: the same census reproduces 4/9's SEL-2/3/4 exactly, so the Tile-A read is trusted.)
- **Dispatch** (tile SWITCH n=9 @0x080921bd): SEL=1 → entry 0x080923fe; SEL=2 → entry 0x08092446; SEL=3 → entry 0x08092498. Each entry: NATIVE 0x08049859, `BRFLAG flag6==1 → word menu`, `BRFLAG flagN==1 → RELOAD handler`, else JMP main loop (nothing).
  - SEL=1: flag6 → 0x08092418 (menu); **flag10 → 0x0809242d → RELOAD 9** (4/9).
  - SEL=2: flag6 → 0x08092460 (menu); **flag11 → 0x08092475 → RELOAD 11** (4/11); also `BR var52==4 → TEXT` (0x080924f2) and `BR var145<2 → TEXT` (0x080924d5) in the handler.
  - SEL=3: flag6 → 0x0809228c (menu); **flag12 → 0x080924b2 → RELOAD 13** (4/13); same var52==4 / var145<2 TEXT guards.
- **Direction mapping** (geography + flag semantics): FLAG10 = east (SEL=1 is the east edge, col 37 → 4/9), FLAG11 = west (SEL=2 is the west edge, col 2 → 4/11), FLAG12 = north (SEL=3 is the north edge, row 3 → 4/13). FLAG6 = A-press/interact. FLAG10–13 are live input flags (byte 0x03002171: FLAG10 mask 0x04, FLAG11 0x08, FLAG12 0x10, FLAG13 0x20; FLAG6 is byte 0x03002170 mask 0x40).
- **Consequence:** pinning onto the tile sets SEL but leaves FLAG10/11/12=0 and FLAG6=0, so the entry JMPs to the main loop — no exit. Pin + X-press sets FLAG6=1 → the 4-item word menu opens, not the exit. The natural trigger is stepping onto the tile in the exit direction (D-pad), which sets the direction flag.

## 3. The flag-gate problem and the live workaround

**Why the pin worked in 4/7 but will not work here:** 4/7's exit handlers RELOAD unconditionally (SEL=3 @0x0808f9e8: CALL/CALL/RELOAD 6; SEL=1 @0x0808f9bc: RELOAD 3; SEL=2 @0x0808f9d2: RELOAD 1 — no flag checks anywhere). 4/10/4/11/4/14 route their exits through flag-checking SWITCH entries. Do not assume "pin fires AUTO exits" in these rooms.

**Workaround options for the flag-gated exits (steps 2, 3, 6, 9, 12):**
- **(a) Try D-pad first.** Pin adjacent to the exit tile, then step onto it with the plain D-pad key in the exit direction (east L for SEL=1, west J for SEL=2, north I for SEL=3 / 4/11 SEL=2, south K for 4/14 SEL=2). D-pad was dead at the spots tried in 4/9/4/10, but it may work at the exit tiles; if a step registers, the direction flag is set and the exit fires. This is the cleanest method if it works.
- **(b) Flag-holder Lua (recommended fallback).** A continuous one-shot that sets the needed direction flag every frame while Hamtaro is pinned on the exit tile, e.g. `memory.write_u8(0x03002171, bit.bor(memory.read_u8(0x03002171), 0x08))` for FLAG11 (west). The script's SEL dispatch reads the flag each frame while SEL is set, so a per-frame hold guarantees the exit fires. Remove/unregister the holder immediately after the room changes (it must not persist into the next room). Flag bytes: 0x03002171 masks FLAG10=0x04 (east), FLAG11=0x08 (west), FLAG12=0x10 (north), FLAG13=0x20 (south). FLAG6 (0x03002170 mask 0x40) must stay 0 — do not X-press while the holder is active.
- **(c) One-shot flag set (risky).** A single write may be cleared by the engine's input polling before the script reads it; prefer (b).
- **Open question:** whether FLAG12 is derived from Hamtaro's facing (the pin faces north). If so, the two north exits (4/10 SEL=3, 4/11 SEL=2) would fire on a pin alone. Test by pinning onto 4/10 SEL=2 first (west; facing north should NOT set FLAG11) — if it fires, the facing hypothesis is wrong and the holder is needed everywhere; if the north exits later fire on pin alone, the hypothesis is confirmed for north.

**Not flag-gated (pin works directly):** 4/11 SEL=1 (step 7) — handler 0x08093458 has no flag checks, SWITCH targets it directly. 4/9 SEL=2 and SEL=4 (step 11) — handlers 0x080914f7 / 0x08091550 have no flag checks; X-press on the Tile-B works (SEL=2 proven live).

## 4. 4/11 SEL=1/2

- **Attr blobs** (all three variants 0x0834028c, 0x08340708, 0x083404c8 censused; 0x0401/0x0402 identical in all three):
  - 0x0401 (20 cells): **col 37, rows 7–26** → SEL=1.
  - 0x0402 (15 cells): **cols 21–25, rows 2–4** → SEL=2.
  - (0x08340708 additionally has 0x0406 at (17,7)/(29,7)/rows 8–13 — SEL=6, a different variant; not needed.)
- **SEL=1** (step 7): tile SWITCH n=6 @0x0809334b → 0x08093458 directly. Handler: CALL, CALL, `BR var52==2 → 0x08093474` → **SETVAR var52=3** → RELOAD 10 (→4/10). No flag checks. **Pin (37,15) fires it** (verify var52=2 first).
- **SEL=2** (step 3): SWITCH → 0x0809347a. Handler: NATIVE, `BRFLAG flag6==1 → 0x08093406` (4-item menu), `BRFLAG flag12==0 → 0x0809331c` (loop, no exit), `BR var52==2 → 0x080934b1` (TEXT, no exit), else **FLAG338=1 @0x080934ab → RELOAD 14** (→4/14). Needs FLAG12 (north) + FLAG6==0 + var52≠2. Live var52=0 at this step → the var52==2 TEXT does not apply. **Pin (23,3) + FLAG12 via (a) or (b).**
- **SEL=1/2 are TILES, not NPCs:** 4/11 reclist @0x080e29f0 has only ent 16 sel 0/4/5/6 (two sub-lists); no sel 1/2 records. (Ent 16 at (21,6) is the SEL=4/5/6 NPC — not needed for the quest.)

## 5. 4/14 SEL=3 — the var52=2 chain (CORRECTED)

- **Reclist** @0x080e2b30: ent 16 sel 0; ent 19 sel 0; **ent 16 sel 3 ×3** (ext (24,24), (24,16), (40,16)); **ent 19 sel 4 ext (40,0)**; ent 39 sel 0; ent 39 sel 7 ext (40,0). (SEL=2 is a tile — no sel 2 record.)
- **Ent 16 placement** (place @0x08098752 → 0x0809886e): `BR var41==5 → (19,21)`; `BR var41==4 → RET`; `BR var52==0 → (13,11)`; `BR var52>=2 → …`; else (var52==1) → (13,14). At 4/14 entry, init A sets var41=0 and var52=0 (the entry cutscene sets var52=1 only after placement), so **ent 16 is at (13,11)** for the quest. (If re-entering with var52=1 already set, it would be at (13,14) — not the quest path.)
- **The chain (verified by decoding every link):**
  1. SEL=3 handler 0x0809752e: NATIVE, `BRFLAG flag6==1 → 0x08097540` (FLAG6==0 → main loop, nothing). 0x08097540 → … → JMP 0x080975e6 → OP45 @0x080975fd → **MENU count=4 items=[1,2,3,4] @0x08097603**, SWITCH n=4 @0x0809760d targets [0x08097cd6, 0x08097cf0, **0x08097d0a**, 0x08097d38].
  2. **Item 3 → 0x08097d0a**: SETVAR var1=16, CALLs, TEXT 0x0848efa8, JMP **0x08097624** → OP45 → **MENU count=7 items=[6, 0, 46, 0, 13, 48, 0]**, SWITCH n=7 @0x08097634 targets [0x08097d61, 0x08098344, 0x08097d7b, 0x08098344, **0x08097d95**, 0x08097dc6, 0x08098344].
  3. **Item 5 (word 46) → 0x08097d95**: CALLs, TEXT 0x0848f057, JMP **0x08097657** → OP45 → **MENU count=7 items=[49, 0, 65, 0, 46, 0, 63]**, SWITCH n=7 @0x08097667 targets [0x08097de3, 0x0809834e, 0x08097dfd, 0x0809834e, 0x08097e17, 0x0809834e, **0x08097e34**].
  4. **Item 7 (word 63) → 0x08097e34**: TEXTs + cutscene → **FLAG684=1 @0x08097f96 → SETVAR var52=2 @0x08097f9a** → JMP main loop. Items 1/3/5 only replay TEXT and loop back to the menu.
- **Why SEL=4 is wrong:** the SEL=4 handler 0x0809768a (FLAG684==0 → 0x080976f1; FLAG684==1 → 4-item menu @0x080976cb; var141==8 → 4-item menu @0x08097727) opens only 4-item menus whose items lead to TEXTs and a 2-item Yep/No menu (item 1 → 0x08098083 → MENU [7,8] @0x080980c1 → targets 0x080980f4/0x080980da → both JMP 0x080982d6, main loop). Exhaustive u32 referrer scan over the whole walker command set finds NO external transfer to 0x08097657 except the SEL=3 chain above (the other JMPs to it are the 7-item menu's own loop-backs).
- **Ent 19 (SEL=4) placement** for reference: (21,5) when var41<4 (place @0x08098766); (21,9) when var41==4/5. Live var41=0 → (21,5). Do not use SEL=4 for var52=2.
- **Live:** pin (13,12) (south of ent 16, facing north), X-press 2s → verify pc 0x0809752e then a 4-item menu → Down ×2 → item 3 → 2s hold → expect the 7-item menu #2 [6,0,46,0,13,48,0] → Down ×4 → item 5 (word 46) → 2s hold → expect the 7-item menu #1 [49,0,65,0,46,0,63] → Down ×6 → item 7 (word 63) → 2s hold → long cutscene → verify var52=2 and FLAG684=1. (Read the menu items from RAM before picking — the two 7-item menus have different item tables; do not pick by position alone.)

## 6. 4/14 SEL=2 — Tile-A (cols 14–16, row 35) → 4/11

- **Attr blob** 0x0834a47c (3552 bytes = 48×37): 0x0402 (3 cells) at **cols 14–16, row 35** → SEL=2. (No 0x0401/0x0403 in this blob — SEL=1/3 are NPC/menu-only here.)
- **Handler** 0x08097518: CALL 0x084aa569, SWITCH n=2 targets [0x080974ca (4-item word menu), **0x0809752c (RELOAD 11)**]. The SWITCH dispatches on the interaction type (CALL 0x084aa569 computes it); by analogy with 4/10/4/11 the word menu is the FLAG6 (X-press) branch and RELOAD 11 is the direction (south/FLAG13) branch. **Treat as flag-gated (south); pin (15,35) + FLAG13 via §3(a)/(b).** If the pin + X-press opens the 4-item menu instead of exiting, that confirms the FLAG6 branch — close it (B) and use the flag-holder.
- **SEL=2 is a TILE** (no sel 2 record in the 4/14 reclist).

## 7. 4/9 exits (step 11)

Already known; confirmed no flag gate:
- **SEL=4 (Tile-B 0xf900), row 5 cols 11–15** → handler 0x08091550 (positioning + `BR var52==5 → RELOAD 12`; no FLAG6/direction check) → 4/12. Pin + X-press (same method as the live-proven SEL=2 exit).
- **SEL=2 (Tile-B 0xf880), col 46 rows 7–28** → handler 0x080914f7 (`BR var429==2 → TEXT`, else RELOAD 10); no flag gate. Proven live via pin (46,20) + X-press. After the var52=5 finish, var429 stays 2 until re-entry — hence the 4/12 detour.

## 8. Live route (var52_quest_trace §6 order, with pins)

Starting state: 4/10 at (33,15), var52=0, var145=1, var429=0, FLAG306=false. D-pad dead in 4/10 — use pin + X-press for NPC menus; use §3(a)/(b) for the flag-gated tile exits. Verify the handler pc at each trigger (pos_logger + a RAM read of pc) before picking.

1. **4/10 SEL=7 → var145=2.** Pin (14,11), X-press 2s. Verify pc 0x0809235d, 4-item menu [1,2,3,4]. Down ×1, item 2 (Hif-hif), 2s hold. Verify var145=2 (0x02003A21). Do this FIRST — var145>=2 gates all 4/10 exits.
2. **4/10 SEL=2 → 4/11.** Pin (2,15). Needs FLAG11 (west) + FLAG6==0 — use §3(a) D-pad step west, else §3(b) FLAG11 holder (0x03002171 |= 0x08). Verify pc 0x08092446/0x08092475, RELOAD 11. Arrive 4/11.
3. **4/11 SEL=2 → 4/14.** Pin (23,3). Needs FLAG12 (north) + FLAG6==0, var52≠2 (live var52=0). Use §3(a) D-pad step north, else §3(b) FLAG12 holder (0x03002171 |= 0x10). Verify pc 0x0809347a, FLAG338=1, RELOAD 14. Arrive 4/14.
4. **4/14 entry.** Cutscene → var52=1 (automatic). Verify var52=1 before proceeding. Ent 16 is at (13,11) (placed while var52==0).
5. **4/14 SEL=3 → var52=2.** Pin (13,12), X-press 2s. Verify pc 0x0809752e, 4-item menu. Item 3 → menu #2 [6,0,46,0,13,48,0]; item 5 (word 46) → menu #1 [49,0,65,0,46,0,63]; item 7 (word 63) → cutscene → var52=2, FLAG684=1. (Do NOT use SEL=4/ent 19 at (21,5) — decoy.)
6. **4/14 SEL=2 → 4/11.** Pin (15,35). Likely needs FLAG13 (south) — use §3(a)/(b) (0x03002171 |= 0x20). Verify pc 0x08097518, RELOAD 11. Arrive 4/11.
7. **4/11 SEL=1 → 4/10, var52=3.** Pin (37,15). NO flag gate — the pin fires it. Verify pc 0x08093458, var52=3, RELOAD 10. Arrive 4/10.
8. **4/10 entry.** Cutscene → var52=4 (automatic). Verify var52=4.
9. **4/10 SEL=1 → 4/9.** Pin (37,15). Needs FLAG10 (east) + FLAG6==0. Use §3(a) D-pad step east, else §3(b) FLAG10 holder (0x03002171 |= 0x04). Verify pc 0x080923fe/0x0809242d, RELOAD 9. Arrive 4/9.
10. **4/9 entry.** Fragment → var52=5, FLAG306=1 (automatic). Verify both. (var429 stays 2 — do NOT use SEL=2 yet.)
11. **4/9 SEL=4 → 4/12 → re-enter 4/9 → SEL=2 → 4/10.** Pin row 5 (e.g. (13,5)) + X-press → RELOAD 12 → 4/12. Then 4/12→4/9 (RELOAD 9, its only exit). Re-entry re-derives var429=3 (var52=5). Then pin (46,20) + X-press → SEL=2 → RELOAD 10 → 4/10. Verify var52=5, FLAG306=1 on arrival.
12. **4/10 SEL=3 → 4/13.** Pin (20,3). Needs FLAG12 (north) + FLAG6==0; var52=5 (≠4, so the exit is open). Use §3(a)/(b) (0x03002171 |= 0x10). Verify pc 0x08092498/0x080924b2, RELOAD 13. Arrive 4/13 → Tuggie (SEL=5, ent 16 at (14,19); see tuggie_lesson_2026-11-07.md).

**Checkpoint after step 10** (var52=5 + FLAG306=1 in 4/9 or 4/10) and after step 12 (in 4/13). Save to QS4 + named backup, md5-verify, update current_state.txt.

## 9. Evidence index (probes in ~/workspace/hamtaro/)

- `vt_a.py` — 4/10/4/11/4/14 entry + SWITCH ranges, op 0x07 blobs.
- `vt_b.py` — 4/10 setup BRs (var145/var429), 4/11/4/14 setup, var52=2 fragment.
- `vt_c.py` — reclist parse (pointer-table format; 4/10 (a)/(b), 4/11, 4/14, 4/13 control).
- `vt_d.py` — full 16-byte records for all reclists.
- `vt_e.py` — attr-blob dump (4/9 control, 4/10 blobs).
- `vt_f.py` — placement subroutine decodes (4/10 A–D, 4/11, 4/14).
- `vt_g.py` — op 0x0F placement scan (all ent/tile pairs).
- `vt_h.py` / `vt_i.py` — phase branching (var145/var429/var52/var41).
- `vt_j.py` — 4/14 place rest, 4/11 place var40 branches.
- `vt_k.py` — 4/14 SEL=4 handler, 7-item menu, 4/10 SEL=7, 4/11 SEL=1/2 handlers; referrers of 0x08097657.
- `vt_l.py` / `vt_m.py` — SEL=4 FLAG684 branches, Yep/No targets (dead end for the 7-item menu).
- `vt_n.py` — SEL=1/3/5/6/7 handlers in 4/14 (none opens the 7-item menu).
- `vt_o.py` — 7-item menu item handlers (item 7 → var52=2; items 1/3/5 loop back).
- `vt_p.py` — exhaustive u32 referrer scan for 0x08097657; full reclist records.
- `vt_q.py` — SEL=3 flag6 branch; fall-through check (none into the 7-item menu).
- `vt_r.py` — SEL=4 var141==8 branch; SEL=5 Yep/No targets.
- `vt_s.py` — commands around 0x08097dc1 (the handler that JMPs to the 7-item menu).
- `vt_t.py` — referrers of 0x08097d95 → SWITCH @0x08097634 (menu #2).
- `vt_u.py` — decode 0x080975e6..0x08097657; menu #2 item handlers.
- `vt_v.py` — **menu #2 found**: MENU [6,0,46,0,13,48,0] @0x08097624, SWITCH @0x08097634.
- `vt_w.py` — 4/10 SEL=1/2/3 handlers (var145/var52 guards, RELOADs).
- `vt_x.py` — 4/10 SEL=1/2/3 SWITCH entries (FLAG6/FLAG10/11/12 dispatch); 4/11 tile SWITCH.
- `vt_y.py` — 4/14 SEL=2 handler; 4/14 ent 16 placement region.
- `vt_z.py` — 4/14 SEL=2 SWITCH targets (menu vs RELOAD 11); var41==4/5 placements.
- `vt_aa.py` / `vt_ab.py` — 4/7 tile SWITCH + SEL=1/2/3 handlers (unconditional RELOADs — the pin-fired precedent).
- `vt_ac.py` / `vt_ad.py` — 4/9 tile SWITCH; 4/11 SEL=2 recheck; 4/9 SEL=4/SEL=2 handlers (no flag gate).
- Blob census outputs reused: `v52_s_out.txt` (4/9 control), `v52_t_out.txt` (4/11 + 4/14 blobs), `v52_u_out.txt` (4/10 blobs + 4/14 37×48).

## 10. Open items / risks for live play

- **Flag-holder Lua for the gated exits.** The holder (one-shot setting FLAG10/11/12/13 per frame) is proposed but not written or tested — the operator should write it as a fresh one-shot (new filename), verify the flag byte reads back set while Hamtaro is on the tile, and unregister it after the room change. If the engine clears the flag between the Lua write and the script read, the holder may need to run on `event.onframestart` (which it does by default in this harness).
- **FLAG12-from-facing hypothesis.** Unresolved whether the pin's facing-UP sets FLAG12. The step-2 pin test (west exit) will discriminate.
- **4/14 SEL=2 SWITCH var.** The CALL 0x084aa569 that computes the n=2 SWITCH index was not decoded; the south/FLAG13 assignment is by analogy. If pin + FLAG13 holder does not fire RELOAD 11, read the switch var live.
- **Ent 16 (SEL=3) record variants.** Three ent 16 sel 3 records exist (ext (24,24)/(24,16)/(40,16)); all share sel=3, so the interaction should work from (13,12) facing north. If the X-press opens no menu, try pinning to (12,11) (west, facing east) or (14,11) (east, facing west) — the pin only faces north, so east/west approaches need a direction set; prefer (13,12) first.
- **var52=2 chain is long.** Three menus + a cutscene; the operator must read each menu's items from RAM (mode 0x03001f84, cursor 0x030007a1/0x030007a0, table 0x030007b0) before picking, because the two 7-item menus differ only in their item tables.
