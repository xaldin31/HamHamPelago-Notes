# var52 quest trace — Sandy Bay 4/14 → 4/11 → 4/10 → 4/9 (FLAG306=1 for Tuggie)

**Date:** 2026-11-10 · **Method:** static (hamtools walker + GBA LZ77 attr-blob census). No emulator/ROM/repo touched.

## Verdict up front

The var52 quest is **mostly entry-driven, not interaction-driven**: three of the five advances happen in **room-entry cutscenes**, and the 4/9 finish (var52=5 + FLAG306=1) fires in the **4/9 entry init chain**. Only two steps need a menu pick (4/14 item 7; 4/10 SEL=7 item 2 for var145). The route order in the task is correct, **with two corrections that matter for live play**:

1. **The 4/10→4/13 exit is NOT gated on var52==4 — the opposite.** RELOAD 13 (and RELOAD 11) fire only when `var52 != 4` **and** `var145 >= 2`. When var52==4 (or var145<2) the exit tile instead plays a TEXT dialogue. So at var52=5 (post-quest) the 4/10→4/13 exit **works** — no need to take it while var52==4. (The hula_spat phrasing "gated on VAR52==4 and VAR145<2" describes the *blocking* conditions, not the enabling ones.)
2. **After the 4/9 finish, SEL=2 (→4/10) is temporarily blocked.** var429 is derived once at 4/9 entry (var52==4 → var429=2) and is *not* re-derived when the fragment sets var52=5. SEL=2/SEL=3 check `var429==2` and divert to a TEXT instead of exiting. To get 4/9→4/10 after the finish, either exit via SEL=4 → 4/12 and re-enter 4/9 (re-entry re-derives var429=3 from var52=5), then SEL=2 → 4/10; or reload the 4/9 state. See §5.

**Live starting point (per MEMORY.md update):** Hamtaro is already in **4/10 at (33,15)**, var52=0, FLAG306=false, checkpoint `sandy-410-var135-2-2026-11-10.State` (md5 c7b9d0dd). The quest starts in 4/10, not 4/8. **D-pad movement is DEAD in 4/9/4/10 post-reset** (dir sticks south; pin repositions but does NOT fire the Tile-B AUTO exit) — **use X-press on exit tiles** (proven: 4/9→4/10 via X-press on SEL-2 tile (46,20)).

## 1. The var52 chain (all six writers confirmed)

| var52 | Address | Room | Mechanism |
|---|---|---|---|
| 1 | 0x08097b32 | 4/14 | **Entry cutscene**, `BR var52==0` @0x0809738a → 0x08097a57 → … → SETVAR var52=1, JMP main loop |
| 2 | 0x08097f9a | 4/14 | **7-item menu, pick item 7** (word 63) @0x08097657 → cutscene → `FLAG684=1` (0x08097f96) → SETVAR var52=2, JMP main loop |
| 3 | 0x08093474 | 4/11 | **SEL=1 exit**, taken while var52==2: `BR var52==2` @0x08093465 → SETVAR var52=3 → RELOAD 10 |
| 4 | 0x08092a4f | 4/10 | **Entry cutscene**, `BR var52==3` @0x08092184 → 0x080929cf → … → SETVAR var52=4, JMP main loop |
| 5 | 0x08091fec | 4/9 | **Entry init chain**, fragment 0x08091f83 → `BR var429==2` @0x08091fa9 → 0x08091fd7 → SETVAR var52=5, then `FLAG306=1` @0x08091ff0 |
| 6 | 0x080951c4 | 4/12 | Pashmina award (not part of this quest) |

var52 byte var = 0x020039C4. FLAG306 byte = 0x03002196, mask 0x04. FLAG319 byte = 0x03002197, mask 0x80. FLAG114 (Tuggie) byte = 0x0300217E, mask 0x04.

## 2. 4/10 — exits, var145 gate, var52=4 entry

**Entry (0x08092170):** CALL 0x08092dc8 (derives var429: var145<2 → 0; else var52<6 → 3; else 4), CALL 0x08092df9, then:
- `BR var145==0 → 0x080928ca` — entry cutscene, ends `SETVAR var145=1` @0x08092907, JMP main loop. **Checked first**: if var145==0 on an entry, the var52==3 branch is skipped that entry (re-enter to get it).
- `BR var52==3 → 0x080929cf` — entry cutscene (positioning + CALLs), ends `SETVAR var52=4` @0x08092a4f, JMP main loop.
- Main loop: `SWITCH n=9` @0x080921bd (tile SEL).

**Tile SWITCH n=9 @0x080921bd** (SEL → handler): 1→0x080923fe, 2→0x08092446, 3→0x08092498, 4→0x080922b3, 5→0x080922da, 6→0x08092305, 7→0x0809235d, 8→0x08092384, 9→0x080923cf. SEL=4/5/6/7/9 are word menus; SEL=8 is a cutscene (FLAG350=1). **SEL=1/2/3 are the exits:**

| SEL | Flag branch | Gate (fall-through = exit) | Divert if blocked |
|---|---|---|---|
| 1 | FLAG10 → 0x0809242d | `var145>=2` → CALLs → **RELOAD 9** (→4/9) @0x08092444 | var145<2 → TEXT 0x0848cad7 @0x080924d5 |
| 2 | FLAG11 → 0x08092475 | `var52!=4` AND `var145>=2` → **RELOAD 11** (→4/11) @0x08092496 | var52==4 → TEXT 0x0848cb2f @0x080924f2; var145<2 → TEXT @0x080924d5 |
| 3 | FLAG12 → 0x080924b2 | `var52!=4` AND `var145>=2` → **RELOAD 13** (→4/13) @0x080924d3 | var52==4 → TEXT @0x080924f2; var145<2 → TEXT @0x080924d5 |

(FLAG6 in each of SEL=1/2/3 diverts to a 4-item word menu instead of the exit branch. FLAG6/10/11/12 are live input/direction flags, not persistent gates.)

**var145 — the hidden gate on all three exits.** Only two SETVAR var145 sites exist in the ROM:
- `SETVAR var145=1` @0x08092907 (4/10 entry cutscene, above).
- `SETVAR var145=2` @0x0809288b — tail of a TEXT sequence (0x080927bb…) reached from the **SEL=7 4-item menu, item 2 (Hif-hif)**: SEL=7 @0x0809235d → MENU [1,2,3,4] → item 2 → 0x080927bb → TEXTs (0x0848c92a, 0x0848c941, 0x0848c967, 0x0848c9af, 0x0848c9ee) → SETVAR var145=2 → JMP main loop. (SEL=7's `BR var145>=2 → 0x08092336` means the menu only opens while var145<2.)

**So the first thing to do in 4/10 is get var145=2** (SEL=7, item 2 Hif-hif), otherwise every exit tile plays a TEXT. var145 byte var = 0x02003A21 — read it live before starting.

**Tile coordinates for SEL=1/2/3/7 in 4/10: NOT pinned statically.** The 4/10 attr layer was not found in the decompressed op-0x07 blobs (0x0833d26c, 0x0833d4b8 — both 48×48, no 0xf8xx/0xf9xx SEL tiles; a full 0x08330000–0x08350000 LZ77 scan found SEL tiles only in the 4/9 blob 0x08339f90 and two unrelated blobs). **Live method:** walk the room and read SEL (0x03001fac is unreliable — judge by which handler fires / pc), or X-press candidate tiles and identify the handler by pc (SEL=1 exit branch 0x0809242d, SEL=2 0x08092475, SEL=3 0x080924b2, SEL=7 menu 0x0809235d). The 4/10→4/11 exit is SEL=2; the 4/10→4/13 exit is SEL=3; the 4/10→4/9 exit is SEL=1.

## 3. 4/11 — SEL=1 sets var52=3; SEL=2 goes to 4/14

**Entry (0x08093300):** CALLs, `BRFLAG flag335==0 → 0x08093b2e`, `BR var52==2 → 0x08093c96` (a positioning cutscene that does **not** set var52 — it ends JMP main loop). Main loop: tile `SWITCH n=6` @0x0809334b: 1→0x08093458, 2→0x0809347a, 3→0x0809342d, 4→0x080934ce, 5→0x080935f7, 6→0x0809363e.

**SEL=1 (0x08093458) — the return to 4/10, and the var52=3 step:**
- FLAG6==1 → 4-item menu @0x08093406 (no exit).
- Else CALLs, then `BR var52==2 → 0x08093474` → **SETVAR var52=3** → **RELOAD 10** (→4/10) @0x08093478. If var52!=2, RELOAD 10 without setting var52.

**SEL=2 (0x0809347a) — the exit to 4/14:**
- FLAG6==1 → menu @0x08093406. FLAG12==0 → back to main loop (no exit). **`BR var52==2 → 0x080934b1` — a TEXT dialogue, no exit.** So SEL=2 is **blocked while var52==2**; it works at var52==0 or 1.
- Else CALLs, **`FLAG338=1` @0x080934ab**, **RELOAD 14** (→4/14) @0x080934af.

**Tiles for SEL=1/SEL=2 in 4/11: NOT pinned statically** (same attr-layer gap as 4/10). Live-probe by handler pc (SEL=1 0x08093458, SEL=2 0x0809347a).

## 4. 4/14 — var52=1 (entry), var52=2 (7-item menu item 7), returns

**Entry (0x08097380):** CALLs, `BR var52==0 → 0x08097a57` — entry cutscene (TEXTs 0x0848ee88, 0x0848eedf, 0x0848ef06…), ends `SETVAR var52=1` @0x08097b32, JMP main loop. `BRFLAG flag686==1 → 0x08097b3c` (skips the var52==0 cutscene when FLAG686 already set). Main loop: tile `SWITCH n=7` @0x080973cd: 1→0x080974f1, 2→0x08097518, 3→0x0809752e, 4→0x0809768a, 5→0x08097753, 6→0x080977e2, 7→0x08097809.

**var52=2 — the 7-item menu @0x08097657.** `MENU count=7 items=[49, 0, 65, 0, 46, 0, 63]` (items table 0x08098aae), `SWITCH n=7` @0x08097667:
- item 1 (49) → 0x08097de3 (TEXT, loops back to menu)
- item 3 (65) → 0x08097dfd (TEXT, loops back)
- item 5 (46) → 0x08097e17 (TEXT, loops back)
- items 2/4/6 (0) → 0x0809834e (empty-slot handler, loops back)
- **item 7 (63) → 0x08097e34** → TEXTs (0x0848f134, 0x0848f185) → long cutscene (0x08097e83…, TEXTs 0x0848f18f/0x0848f1f3/0x0848f218/0x0848f25c) → `FLAG684=1` @0x08097f96 → **`SETVAR var52=2`** @0x08097f9a → JMP main loop.

**Pick item 7.** Items 1/3/5 just replay TEXT and return to the menu; they do not advance var52.

**Which SEL opens the 7-item menu: NOT fully pinned.** The menu code sits immediately before the SEL=4 handler (0x0809768a) and is referenced by JMPs at 0x08097dc1 and 0x08098353; the SEL=4 handler itself opens a *4-item* menu (FLAG684==1 → targets [0x08097fa3, 0x08097fc9, 0x08098017, 0x08098035]; FLAG684==0 → [0x08098083, 0x08097fc9, 0x0809822d, 0x08098035]). The 7-item menu is most plausibly reached through the SEL=4 interaction chain (its item-1 target 0x08098083 opens a 2-item Yep/No menu whose branch may lead to it), but the exact entry SEL was not resolved. **Live method:** trigger SEL=4 in 4/14 and look for the 7-item menu (items [49,0,65,0,46,0,63]); if SEL=4 opens the 4-item menu instead, try its items (item 1 opens the Yep/No menu). Verify var52=2 after.

**4/14→4/11 return — SEL=2 (0x08097518):** CALL 0x084aa569 (interaction scan on live flags 13/6), then `SWITCH n=2` → 0x080974ca (4-item menu) or **0x0809752c = RELOAD 11** (→4/11). The menu branch is the alternative when the scan finds an interactable; the RELOAD 11 branch is the exit. If SEL=2 opens a menu, close it and re-trigger from a different tile/angle.

**4/14→4/13 — RELOAD 13 @0x0809821b: not on the quest route.** Per hula_spat it follows the champions dance + FLAG685=1, FLAG1=0. Not needed here (the quest returns 4/14→4/11), and its trigger was not re-derived. Do not use it for the quest.

## 5. 4/9 — var52=5 + FLAG306=1 (entry fragment), and the post-finish exit subtlety

**var429 is derived at 4/9 entry** (init CALL 0x08091bd9):
- var52==6 → var429=4; var52>=5 → var429=3; **var52==4 → var429=2** (@0x08091c15); FLAG305==1 → var429=1; else var429=0.

**The fragment (0x08091f83) is in the entry init chain** (CALL 0x08091c65 → `SEL=VAR424; SWITCH n=2` → long setup chain → `SWITCH n=4` @0x08091e0e → branch 0x08091e98 → `BR var429==2 → 0x08091ea9` → … → 0x08091f83). BFS from the 4/9 entry finds exactly one path to it. Inside:
- `BR var40==8 → 0x08091ff9`, `BR var40==12 → 0x0809204d`, then `BR var429==2 → 0x08091fd7`:
  - 0x08091fd7: CALLs, **`SETVAR var52=5` @0x08091fec, `FLAG306=1` @0x08091ff0**, JMP 0x0809208b.
  - var429!=2 branch: different cutscene, no var52/FLAG306.

**So: entering 4/9 with var52==4 should set var52=5 + FLAG306=1 automatically** (no SEL interaction needed in 4/9). Caveats: the chain passes a `SWITCH n=4` @0x08091e0e (dispatches on VAR424 — value not decoded) and a `BRFLAG flag234==0 → 0x08091f66` (FLAG234 is the learn-in-progress flag; normally 0). **Verify var52=5 and FLAG306=1 after entering 4/9; if they did not flip, the VAR424 branch is the suspect, not the tile.**

**4/9 exits (tile SWITCH n=9 @0x08091409):** SEL=1 4-item menu; **SEL=2 → 4/10** (`BR var429==2 → 0x08091a27` TEXT divert, else RELOAD 10 @0x08091515); **SEL=3 → 4/8** (same var429==2 TEXT divert, else RELOAD 8 @0x0809154e); **SEL=4 → 4/12** (no var429 check — positioning + RELOAD 12); SEL=5 6-item menu; SEL=8/9 4-item menus. Validated attr blob 0x08339f90: SEL-2 = col 46 rows 7–28 (0xf880); SEL-3 = row 29 cols 11–15 (0xf8c0); SEL-4 = row 5 cols 11–15 (0xf900). (4/9→4/10 via X-press on SEL-2 tile (46,20) already proven live.)

**Post-finish exit subtlety:** when the player enters 4/9 with var52==4, var429 is set to 2 at entry and **stays 2** after the fragment sets var52=5 (var429 is only re-derived at entry). So SEL=2/SEL=3 in 4/9 will still divert to the TEXT (0x08091a27) instead of exiting. **Workaround:** take SEL=4 → 4/12 (no var429 check), then 4/12→4/9 (RELOAD 9), which re-enters 4/9 with var52=5 → var429 re-derived to 3 → SEL=2 → 4/10 works. (Alternatively reload a 4/9 checkpoint.) Verify var429 (0x02003B3D) live if SEL=2 shows a TEXT.

## 6. Full route — live instructions

Pre-flight (read live): var52 (0x020039C4) = 0, var145 (0x02003A21), var429 (0x02003B3D), FLAG306 (0x03002196 & 0x04) = 0, FLAG319 = 0, FLAG114 = 0, FLAG118 (Heyhoo) = 1. Hamtaro in 4/10.

| Step | Room | Do | Verify after |
|---|---|---|---|
| 1 | 4/10 | **Get var145=2 first.** Trigger SEL=7 (4-item menu), pick **item 2 (Hif-hif)** → TEXT sequence → var145=2. (If SEL=7 instead jumps to 0x08092336, var145 is already >=2 — skip.) | var145 = 2 |
| 2 | 4/10 → 4/11 | Trigger **SEL=2** (FLAG11 branch) → RELOAD 11. Needs var52!=4 (true, var52=0) and var145>=2. If a TEXT plays instead, var145<2 — redo step 1. | Arrive 4/11; var52 = 0 |
| 3 | 4/11 → 4/14 | Trigger **SEL=2** (FLAG12 branch) → FLAG338=1 → RELOAD 14. (If a TEXT plays, var52==2 — that means var52 already advanced; skip to step 6.) | Arrive 4/14; var52 = 0 |
| 4 | 4/14 | **Entry cutscene fires automatically** (var52==0) → var52=1. Advance the TEXT with A-presses until free roam. | var52 = 1 |
| 5 | 4/14 | Open the **7-item menu** (SEL=4 interaction area; see §4) and pick **item 7** (word 63) → long cutscene → FLAG684=1 → var52=2. Items 1/3/5 only replay TEXT. | var52 = 2, FLAG684 = 1 |
| 6 | 4/14 → 4/11 | Trigger **SEL=2** → RELOAD 11. (If a 4-item menu opens instead, close it and re-trigger from a different tile/angle.) | Arrive 4/11; var52 = 2 |
| 7 | 4/11 → 4/10 | Trigger **SEL=1** → var52=3 → RELOAD 10. **Do NOT use SEL=2 here** (blocked at var52==2 — TEXT only). | Arrive 4/10; var52 = 3 |
| 8 | 4/10 | **Entry cutscene fires automatically** (var52==3) → var52=4. (If var145==0 on this entry, the var145 cutscene runs instead and var52 stays 3 — enter 4/10 again.) Advance TEXT until free roam. | var52 = 4 |
| 9 | 4/10 → 4/9 | Trigger **SEL=1** (FLAG10 branch) → RELOAD 9. Works at var52==4 (no var52 check on this branch); var145>=2 already. (SEL=2/SEL=3 are TEXT-blocked at var52==4 — do not use them.) | Arrive 4/9; var52 = 4 |
| 10 | 4/9 | **Entry fragment fires automatically** (var52==4 → var429=2) → var52=5, **FLAG306=1**. Advance any TEXT until free roam. | var52 = 5, FLAG306 = 1 |
| 11 | 4/9 → 4/10 | **Do NOT use SEL=2 directly** (var429 still 2 → TEXT). Take **SEL=4 → 4/12** (row 5, cols 11–15), then 4/12→4/9, then **SEL=2 → 4/10** (var429 now 3). Or reload a 4/9 checkpoint. | Arrive 4/10; var52 = 5, FLAG306 = 1 |
| 12 | 4/10 → 4/13 | Trigger **SEL=3** (FLAG12 branch) → RELOAD 13. Gate is var52!=4 (true, var52=5) and var145>=2 (true). **No ordering problem — the exit works at var52=5.** | Arrive 4/13; var52 = 5, FLAG306 = 1 |

**Then Tuggie in 4/13** (per tuggie_lesson_2026-11-07.md): SEL=5 ent 16 tile (14,19) → 4-item menu → item 1 Hamha → FLAG319=1 → SEL=5 again → 6-item menu → item 5 Heyhoo → fragment (var146 stage; watch var146 0x02003A22) → FLAG114=1. Checkpoint `sandy-413-tuggie-2026-11-10.State`, md5-verify, update current_state.txt.

## 7. Open items / not resolved statically

- **Exact tiles for 4/10 SEL=1/2/3/7, 4/11 SEL=1/2, 4/14 SEL=2/4.** Their attr layer was not found among the decompressed op-0x07 blobs (only the 4/9 blob 0x08339f90 carries SEL tiles in the scanned range). Live-probe by handler pc (listed above) and X-press on candidate tiles; D-pad is dead in 4/9/4/10 post-reset, so X-press is the trigger method there.
- **Which SEL opens the 4/14 7-item menu.** Menu code @0x08097657, adjacent to the SEL=4 handler; most likely reached through the SEL=4 interaction chain, but the exact entry SEL was not resolved. Item 7 is the advancing pick (confirmed).
- **VAR424 branch @0x08091e0e in the 4/9 entry chain.** If var52=5/FLAG306=1 do not flip on 4/9 entry with var52==4, VAR424's value at entry is the suspect — read it (0x02003B48) and report.
- **4/14→4/13 RELOAD 13 @0x0809821b trigger not re-derived** (hula_spat: after champions dance + FLAG685=1, FLAG1=0). Not needed for this route.
- **4/13 exits:** RELOAD 10 @0x08095c90, RELOAD 14 @0x0809603b (per hula_spat) — return to 4/10 after Tuggie via RELOAD 10.

## 8. Corrections to prior notes

- hula_spat "4/10 RELOAD 11/13 gated on VAR52==4 and VAR145<2": **inverted**. Those are the *divert* (TEXT) conditions; the exits require var52!=4 AND var145>=2.
- tuggie §7.5 "exact 4/9 trigger not pinned": **resolved** — the var52=5/FLAG306=1 fragment is in the 4/9 *entry* init chain (CALL 0x08091c65 → … → var429==2 branch), not a SEL interaction. The trigger is entering 4/9 with var52==4.
- var52=4 is **not** set by a SEL interaction in 4/10 — it is the 4/10 *entry* cutscene on var52==3. Likewise var52=1 is the 4/14 entry cutscene on var52==0, and var52=3 is the 4/11 SEL=1 exit taken while var52==2.
- var146 stage advance (tuggie §7.1) remains open: only writers are var146=1 (branch A) and var146=2 (branch B itself). Watch var146 across Heyhoo selections in 4/13.

## Probe files

`~/workspace/hamtaro/v52_a.py` … `v52_z.py` (+ `*_out.txt` outputs). Key evidence: 4/10 entry/SWITCH (v52_a–e), var145=2 (v52_f–g), 4/11 SEL=1/2 + var52=3 (v52_i–j), 4/14 entry + SEL=4/7-item menu (v52_k–l, v52_x–z), 4/9 entry + fragment + DFS path (v52_m–q), attr-blob LZ77 census incl. validated 4/9 control (v52_r–v).
