# Sandy Bay (scene 4) — static trace report

**Date:** 2026-11-05. **Method:** static only (hamtools `events.walk` + Capstone on the base ROM at `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`). No emulator, BizHawk, savestates, or live game touched. Nothing here is encoded as AP logic; open decisions rest with the user/parent.

**Status labels:** **Traced** = read directly from ROM scripts with an address. **Provisional** = inferred, not yet confirmed by a test. Anything not labelled is traced.

## 0. Corrections to earlier premises (important)

Three premises in the task and in the earlier session summary are wrong; the corrections below change the room graph and the couple/word attribution.

1. **Scene 4 has 20 subscenes (4/0–4/19), not 24.** Scene table base `0x08466944`; scene 4 descriptor array at `0x08466d00`, scene 5 array at `0x08466e40` — a gap of `0x140` = 20 descriptors of 16 bytes. The earlier `s4_a.py` read 4 subscenes past the end of scene 4's array into scene 5's array. **"4/20", "4/21", "4/22", "4/23" are actually Boo Manor 5/0, 5/1, 5/2, 5/3** (entries `0x08099dcc`, `0x0809a06c`, `0x0809b0ec`, `0x0809bb50` — these are scene 5's descriptor-array entries, confirmed by the scene table). Scene 5 has 38 subscenes (array `0x08466e40`, next array scene 6 at `0x084670a0`, gap `0x260` = 38 descriptors). So RELOAD 26 and RELOAD 34 in "5/0" and "5/3" are valid Boo loads (5/26, 5/34), not out-of-range cross-scene loads.
2. **Couple 11 (Go-P Hamster and Closet Girl) and the Dingding lesson are Boo Manor, not Sandy Bay.** Selector 15 is written at `0x0809c004` and Dingding (VAR118=32) at `0x0809c0a1`, both inside Boo 5/3 (entry `0x0809bb50`). `couples.json` area "Boo Manor" is correct for couple 11. The couple-detection doc already records this site as "trunk scene, Dingding learned after announcement".
3. **Couple 8 (Sandy and Maxwell) is Fun Land, not Sandy Bay.** Selector 8 is written at `0x0807cae5` (scene 3, Fun Land). `couples.json` area "Fun Land" is correct. The task premise naming couple 8 as a Sandy Bay couple is wrong.
4. **Couple 9 (Blue Tail and Shy Girl) IS awarded in Sandy Bay** despite `couples.json` area "Boo Manor". Selector 7 is written at `0x08085775` in 4/1 (the beach); the couple-detection doc confirms by announcement text ("super cute blue tail", "very, very shy", palm-tree letter) and already notes "this script is Sandy Bay beach, not Boo Manor as couples.json area says".

Net: **the couples awarded in Sandy Bay (scene 4) are 4, 5, 6, and 9** — not 4/5/6/8, and not 4/5/6/9/11. The Sandy Bay word lessons are **15**, not 16 (Dingding is Boo 5/3).

## 1. Scene table and room graph

Scene table base `0x08466944` (11 valid entries, scenes 0–10). Descriptor-array sizes by differencing consecutive arrays:

| Scene | Array | Subscenes | Identity |
|---|---|---|---|
| 0 | `0x08466970` | 2 | generic/shared (both entries `0x0804d420`) |
| 1 | `0x08466990` | 7 | Clubhouse |
| 2 | `0x08466a00` | 25 | Sunny Peak |
| 3 | `0x08466b90` | 23 | Fun Land |
| 4 | `0x08466d00` | 20 | **Sandy Bay** (4/0–4/19) |
| 5 | `0x08466e40` | 38 | Boo Manor |
| 6 | `0x084670a0` | 20 | Wild Woods |
| 7 | `0x084671e0` | — | (count not derivable by differencing; scene 8 pointer duplicates scene 0's array) |
| 8 | `0x08466970` | — | pointer duplicates scene 0's array (see §7) |
| 9 | `0x08467260` | 5 | hub scene, identity unpinned (see §7) |
| 10 | `0x084672b0` | — | world map |

### Sandy Bay subscenes (entry script / roomdata)

| Sub | Entry | Roomdata | Notes |
|---|---|---|---|
| 4/0 | `0x08084300` | none | hub/router (see below) |
| 4/1 | `0x08084540` | `0x08086470` | **the beach entry** (live 4/1; Hamtaro feet (29,15)) |
| 4/2 | `0x08086580` | `0x08089840` | |
| 4/3 | `0x08089920` | `0x084a6b84` | |
| 4/4 | `0x0808aa80` | `0x0808c754` | |
| 4/5 | `0x0808c7f0` | `0x0808dd50` | Seamore/Barette reunion |
| 4/6 | `0x0808de04` | `0x0808f47c` | Sea Captain reunion; treasure hunter (FLAG296) |
| 4/7 | `0x0808f4f0` | `0x080905d0` | |
| 4/8 | `0x08090600` | `0x080913a0` | LOAD scene 9 exit |
| 4/9 | `0x080913d0` | none | |
| 4/10 | `0x08092170` | `0x08093270` | Greatchu lesson (VAR141 gate) |
| 4/11 | `0x08093300` | `0x08094110` | |
| 4/12 | `0x08094170` | `0x084a6c1c` | Pashmina reunion + **FLAG386 (Fun pending)** |
| 4/13 | `0x08095b50` | `0x080972c0` | VAR141 writers |
| 4/14 | `0x08097380` | `0x08098ae0` | VAR141 writers |
| 4/15 | `0x08098ba0` | `0x08099a40` | LOAD scene 9 exit; 2nd Dazzlie site |
| 4/16 | `0x08099a7c` | none | one-time text room → RELOAD 8 |
| 4/17 | `0x08099c2c` | none | transit → RELOAD 4 (hub) |
| 4/18 | `0x0804d420` | none | shared handler → LOAD scene 10 (world map) |
| 4/19 | `0x0804d420` | none | same as 4/18 |

### 4/0 hub/router (traced)

Entry `0x08084300`: VAR[40]=0; VAR[15]>=1 or FLAG[2]==0 → skip the 6-item hub menu at `0x0808433e` (MENU count=6, ids `0x080842f0` = `[0x9796, 0x9998, 0x9b9a, 0x605f, 0x0167, 0x0302]`, preds all-true `0x084aab54`). At `0x0808436a`: BLOB-SEL VAR[15], VAR[15]=0, SWITCH n=19 with sequential RELOAD targets `0x080843bf`..`0x080843e3` (RELOAD 1..19) — VAR15=N → RELOAD N, **except the entry for N=11 holds RELOAD 9** (duplicate at `0x080843d3`): VAR15=11 → RELOAD 9, so **subscene 11 is unreachable via the 4/0 router** (it is reachable by RELOAD 11 from 4/10 and 4/14). The menu SWITCH n=6 maps menu items → RELOAD [1, 5, 6, 15, 8, 14]; the hub menu offers subscenes 1, 5, 6, 15, 8, 14 (display names not decoded). FLAG2 has no writer in the whole ROM (vestigial hub-menu gate, as in 2.0/1.0).

### Per-room exits (traced, room-level reachability)

Every room's entry region contains a LOAD scene 4 (back to the 4/0 hub) and a LOAD scene 10 (world map) branch. The RELOAD (intra-scene) exits reachable from each room's main-loop SWITCH cases (DFS, following jumps/branches/switches, not CALLs) are:

| Room | RELOAD exits | LOAD exits | Notes |
|---|---|---|---|
| 4/1 | 2, 7 | 4 (hub), 10 (world map) | exit handler `0x080845e0` (see §5) |
| 4/2 | 1, 3 | 4, 10 | |
| 4/3 | 2, 4, 7 | 4, 10 | |
| 4/4 | 3, 5, 6 | 4, 10 | |
| 4/5 | 4 | 4, 10 | |
| 4/6 | 4, 7 | 4, 10 | |
| 4/7 | 1, 3, 6 | 4, 10 | |
| 4/8 | 9 | 4, 10, **9** (`0x08090d05`, VAR33=3) | scene 9 exit |
| 4/9 | 8, 10, 12 | 4, 10 | |
| 4/10 | 9, 11, 13 | 4, 10 | |
| 4/11 | 10, 14 | 4, 10 | |
| 4/12 | 9 | 4, 10 | |
| 4/13 | 10 | 4, 10 | RELOAD 10 via sel 2 only |
| 4/14 | 11 | 4, 10 | |
| 4/15 | — (none from SWITCH) | 4, 10, **9** (`0x08098e61`) | scene 9 exit |
| 4/16 | 8 | — | text room: TEXT `0x08490750` once (FLAG303-gated), FLAG695=1, RELOAD 8 if VAR40==4 |
| 4/17 | 4 | — | SWITCH n=2, both cases → RELOAD 4 |
| 4/18 | — | 10 | shared handler `0x0804d420`: VAR15=1, LOAD scene 10 |
| 4/19 | — | 10 | same as 4/18 |

Caveat: the per-case DFS over-merges (case handlers share tail code via nested SWITCHes), so the table above is room-level reachability, not per-selector attribution. Which exact tile/NPC selector leads to which exit inside a room is not fully pinned (open item).

### Boo Manor 5/0–5/3 (for the record — these were mislabelled 4/20–4/23)

| Sub | Entry | Roomdata | Exits |
|---|---|---|---|
| 5/0 | `0x08099dcc` | none | router SWITCH n=6 → RELOAD 1/9/13/20/22/26 |
| 5/1 | `0x0809a06c` | `0x0809b098` | LOAD 5 (`0x0809a106`), LOAD 10 (`0x0809a11c`, `0x0809a495`), RELOAD 2 |
| 5/2 | `0x0809b0ec` | `0x0809bae0` | LOAD 5 (`0x0809b17a`), LOAD 10 (`0x0809b190`), RELOAD 1, RELOAD 4 |
| 5/3 | `0x0809bb50` | `0x0809c7d0` | LOAD 5 (`0x0809bbef`), LOAD 10 (`0x0809bc00`), RELOAD 4, RELOAD 34; Go-P award + Dingding lesson |

## 2. Sandy Bay couples — award sites, selectors, resolution flags

Award-selector writes in scene 4 (VAR79 = byte var 0x79, RAM `0x02003a09`; whole-ROM census, one site per selector). All five Sandy Bay award sites share the tail: CALL `0x084aabe4`, VAR79=N, op `0x13`, FLAG[258]=1, CALL `0x080d0fb0` (award routine, §6), then a room-specific CALL, NATIVE, CALL `0x084aac6f`. No couple-specific sole-write flag appears in any award tail — only generic flags 233/234/258 (and room state flags). This matches the couple-detection conclusion: **for couples 4, 5, 6, 9 there is no usable resolution flag; detection is selector + loves-increment only.**

| AP couple | Selector | Award site | Room | Announcement/context (from couple-detection doc + windows) |
|---|---|---|---|---|
| 4 Seamore and Barette | 4 | `0x0808d526` | 4/5 | preceded by VAR[133]=4, VAR[22]=0, VAR[56]=0, NATIVE `0x0804c021` |
| 5 Pashmina and Penelope | 5 | `0x0809522b` | 4/12 | same handler as FLAG386 (§4); FLAG[641]=0, FLAG[695]=1, FLAG[234]=1 in tail |
| 6 Sea Captain and his Wife | 6 | `0x0808f220` | 4/6 | FLAG[234]=1 before award; dialogue TEXT `0x0848afa5` after; PLACE ent 23 (12,14), ent 24 (17,14) |
| 9 Blue Tail and Shy Girl | 7 | `0x08085775` | 4/1 | "super cute blue tail", "very, very shy", palm-tree letter; PLACE ent 22 (10,9), ent 23 (15,9); followed by Tinglie/Ta-Dah/Jamout lessons (§3) |

For comparison (not Sandy Bay): couple 8 (Sandy and Maxwell) selector 8 at `0x0807cae5` (Fun Land, scene 3); couple 11 (Go-P/Closet Girl) selector 15 at `0x0809c004` (Boo 5/3, "trunk scene", Dingding learned after the announcement). Non-AP selectors (9 Ferris-wheel date, 10, 13, 16, 17, 18, 19, 20, 21) have no writes in scene 4.

**Resolution flags:** none for couples 4, 5, 6, 9. The only clean single-write couple flags in the whole game are Oxnard flag 235 (`0x080592fd`) and Arnie flag 240 (`0x0806219c`), both Sunny Peak. Do not fill `resolution_flags` for the Sandy Bay couples from script analysis (all-or-none rule from push `c8ff840`); the client already implements selector + loves-increment detection (commit `34656ad2`).

**Required words (from `couples.json`, not re-traced here):** couple 4 requires Hif-Hif, Lookie; couple 5 requires Tack-Q, Lookie; couple 6 requires Ta-Dah. Ta-Dah (word 50) is itself a Sandy Bay 4/1 lesson (§3), so couple 6's Ta-Dah requirement is satisfiable in Sandy Bay.

### Award triggers — what is pinned vs open

- **Sel 7 (4/1, Blue Tail/Shy Girl):** the award handler is a long cutscene routine spanning ~`0x0808545e`–`0x08085862` (it continues into the three 4/1 word lessons). Jumps converge at `0x0808573f` from `0x0808545e`, `0x08085502`, `0x080855b1`, `0x0808573a`. The handler is reached via a CALL chain from a 4/1 menu case (the DFS from the main-loop sels does not reach it without following CALLs). **Provisional:** triggered by talking to an NPC in 4/1 (ents 22/23 are placed at (10,9)/(15,9) in the handler). The exact menu item / NPC selector is unpinned.
- **Sel 4 (4/5, Seamore/Barette):** 4/5 and 4/6 have **no interaction records** (op 0x20 reclist `0x00000000`), so this reunion is most likely triggered by a **tile selector** (attr map), like the 2.10 sel-4 tile patch. The attr blobs for 4/5/4/6 are not decoded (open item).
- **Sel 6 (4/6, Sea Captain):** same as sel 4 — 4/6 has no records; tile-selector trigger is the likely mechanism (provisional). FLAG[296]=1 at `0x0808ec91` (4/6) is the treasure-hunter marker, NOT a couple flag and NOT Jar Trade.
- **Sel 5 (4/12, Pashmina/Penelope):** in the same long 4/12 handler as FLAG386 (§4). The 4/12 record list has ent 19 sel 3 and ent 22 sel 4; the award is probably reached from a menu case off one of those records, but the exact trigger is unpinned (the DFS from the 4/12 main-loop sels does not reach `0x080951b8`/`0x0809522b` without following CALLs; the handler is entered via CALLs `0x08094b7d`/`0x08094ade`/`0x08094d41`/`0x08094bc5` from the 4/12 menu region).

## 3. Word lessons in Sandy Bay

16 VAR118 sites were found in the scene-4 address range, but one (Dingding, `0x0809c0a1`) is in Boo 5/3. **Sandy Bay has 15 word lessons.** Every lesson follows the same pattern: a FLAG test on the word's own learned flag (word_id + 70) that skips if already learned, then FLAG[233]=1, VAR118=word, CALL `0x080d01c4` (learn handler), VAR[9]=word, TEXT `0x0846c67d` (the learned-word text). The "gate" is only the already-learned check — **no Sandy lesson gates on another word or on a couple**, with one exception (Greatchu, below).

| Word | ID | Site | Room | Learned-flag gate (word_id + 70) |
|---|---|---|---|---|
| Tinglie | 78 | `0x080857dc` | 4/1 | FLAG148 |
| Ta-Dah | 50 | `0x0808581f` | 4/1 | FLAG120 |
| Jamout | 76 | `0x08085862` | 4/1 | FLAG146 |
| Fussfuss | 49 | `0x0808a413` | 4/3 | FLAG119 |
| Gasp-P | 72 | `0x0808d595` | 4/5 | FLAG142 |
| Fend-D | 22 | `0x0808d5db` | 4/5 | FLAG92 |
| Blanko | 79 | `0x0808edf1` | 4/6 | FLAG149 |
| Bizzaroo | 81 | `0x0808ee46` | 4/6 | FLAG151 |
| Hambond | 80 | `0x0808ee9b` | 4/6 | FLAG150 |
| Dazzlie | 17 | `0x08090257` | 4/7 | FLAG87 |
| Greatchu | 82 | `0x08092c34` | 4/10 | FLAG152 **+ VAR141 >= 5** (see below) |
| Snorklie | 21 | `0x080953d3` | 4/12 | FLAG91 |
| Tuggie | 44 | `0x080969bf` | 4/13 | FLAG114 |
| Hamcheer | 74 | `0x080978f0` | 4/14 | FLAG144 |
| Dazzlie (2nd site) | 17 | `0x080994bd` | 4/15 | FLAG87 (same flag; second site is a no-op once learned) |

(Boo 5/3: Dingding, word 32, site `0x0809c0a1`, gate FLAG102 — listed here only to correct the earlier attribution.)

**Greatchu is the one gated lesson.** At `0x08092be6`: op `0x32` VAR[141] < 5 → `0x08092c4a` (alternate TEXT `0x0848c3fe`); at `0x08092bf0`: FLAG[309]==1 → `0x08092c4a`; then FLAG[309]=1 is set (`0x08092bf8`), TEXT `0x0848c6f9`, then the FLAG152 already-learned test, then the lesson. So Greatchu requires **VAR141 >= 5** and is a first-attempt-only lesson (FLAG309 marks it attempted).

**VAR141** is an 8-stage story/task counter. Writers (whole ROM): `0x08096194`=3, `0x08096263`=5, `0x08096338`=7 (all in 4/13); `0x08097bdd`=8, `0x080980ae`=1, `0x0809815b`=2, `0x08098181`=4, `0x080981a7`=6 (all in 4/14). Tests: VAR141>=5 at `0x08092be6` (Greatchu gate, 4/10); VAR141>=8 / ==8/6/4 in 4/11–4/14; and VAR141<3, >=3, >=7 in the Clubhouse Boss room 1/2 (`0x08052246`, `0x0805227b`, `0x08052789`). **Provisional:** VAR141 is a Sandy Bay story-progress counter with 8 stages, advanced in 4/13/4/14; its exact story meaning (which task each stage is) is unpinned. The Greatchu gate (VAR141>=5) is the only Sandy lesson with a non-trivial prerequisite, and it is a story-stage gate, not a word/couple gate.

**No Sandy lesson gates on a Sunny word or couple.** Gasp-P (required for couple 8, Fun Land) and Ta-Dah (required for couple 6) are ungated in Sandy Bay; Jamout (required for couple 12, Boo) is ungated in 4/1.

## 4. The Fun Land gate (FLAG386)

**Traced:** FLAG[386]=1 is written exactly once in the whole ROM, at `0x080951b8` in Sandy Bay **4/12**. Pending flag 386 → area flag 66 (Fun Land) via the `0x08032b3c` transfer (called via the 1.1 wrapper `0x080d009e`). The write sits in the long 4/12 cutscene handler that also contains the Pashmina award (VAR79=5 at `0x0809522b`) and the Snorklie lesson (VAR118=21 at `0x080953d3`). The handler context: VAR[228]=22, VAR[232]=3, VAR[231]=3; CALL `0x084ad0d3`; VAR[0xe6]=4; NATIVE `0x0804cef5`; then FLAG[386]=1, FLAG[684]=0, FLAG[312]=1, VAR[52]=6, VAR[424]=0, CALL `0x084a9ff2`, CALL `0x080d0138` (icon display).

**Trigger (provisional, not fully pinned):** the handler is in the 4/12 cluster (`0x08094a00`–`0x0809522b`), entered via CALLs `0x08094b7d` / `0x08094ade` / `0x08094d41` / `0x08094bc5` from the 4/12 menu region (the 4/12 SWITCH n=5 cases and the 6-item menus at `0x08094308`/`0x080943a7`/`0x08094425`). The exact NPC/menu item that starts it is unpinned. **Thematic note:** the Fun Land gate is awarded in the same handler as the Pashmina/Penelope reunion, so in vanilla play Fun Land unlocks alongside (or as part of) that reunion sequence. Do not encode that as AP logic without a decision.

Correction to the task premise: pending flag 388 → Boo Manor (written in Fun Land 3.17 at `0x0808180b`); **386 → Fun Land, written in Sandy Bay 4/12**. No writes to flags 384/385/390 anywhere in scene 4; only 386 (×1).

## 5. The 4/1 main loop, tile handlers, and world-map return

4/1 entry `0x08084540`: five CALLs (`0x08084612`, `0x0808465d`, `0x0808529c`, `0x08085349`, `0x080853da`) — the second, `0x0808465d`, is the room setup (LZ77 map loads, blob-write, CALL `0x080863ff`, the op 0x20 record init at `0x08084791`, then FLAG234/233/258=0, VAR40=1). Then op `0x05`, NATIVE `0x08049835`, op `0x21`. Main loop at `0x0804559`: op `0x41` reads the tile/NPC selector into VAR96; VAR96==4 → `0x080845e0`, ==2 → `0x08047f8`, ==3 → `0x08047e1`; else SWITCH n=13 (cases at `0x08084835`…`0x08084c5b`). Fall-through: NATIVE `0x0804988d`, then FLAG[9]==1 → `0x08047e1`, FLAG[8]==1 → `0x08047f8`, FLAG[6]==1 → `0x080480f`, then JUMP back to `0x0804559`.

**Tile-selector handlers (traced):**
- **VAR96==4 (`0x080845e0`) — the exit handler.** CALL `0x080843ed`, BLOB-SEL VAR96, SWITCH n=4 with targets `0x080845ff` (LOAD scene 4, hub), `0x08084601`, `0x0808460b`, `0x08084610` (LOAD scene 10, world map). So stepping on the exit tile offers the hub and the world map (the two middle targets are unclassified; the choice is made by the BLOB-SEL on VAR96).
- **VAR96==3 (`0x080847e1`) — word-related handler.** op `0x0b` ×2, CALL `0x080d01c4` (learn handler), CALL `0x08084659`, JUMP main loop. Provisional: a word-use/lesson tile handler; it calls the learn handler without setting VAR118 in this path, so its exact effect is unpinned.
- **VAR96==2 (`0x080847f8`) — award handler.** op `0x0b` ×2, **CALL `0x080d0fb0`** (award routine, §6), CALL `0x08084659`, JUMP main loop. So a tile selector 2 step calls the award routine directly. Provisional: this is the tile-trigger path for a reunion (consistent with 4/5/4/6 having no NPC records — their reunions are tile-triggered).
- FLAG[6]/[8]/[9] in the fall-through are live button/interaction flags (cf. clubhouse FLAG10–13 = direction buttons). Note FLAG[8] is also set transiently inside the award routine (§6), so its meaning is context-dependent.

**World-map return (Digdig):** LOAD scene 10 (world map) is reachable from every Sandy Bay room (entry-region branch + the VAR96==4 exit handler in 4/1). **No Digdig-specific return hole was identified in scene 4.** In 2.1 the Digdig hole was a menu case (sel-1 → 4-item menu → Digdig case → LOAD 10 if FLAG16==0 OR FLAG235==1); no analogous Digdig-gated LOAD 10 was found in scene 4's scripts. The 4/1 VAR96==3 handler calls the learn handler but is not identified as a Digdig use. **Open item:** whether any Sandy Bay room has a Digdig word-use handler (needs a search for Digdig-word (word 1?) use sites in scene 4, or a live test).

## 6. The award routine `0x080d0fb0` (traced)

Walked in full (script routine, 15 commands):
```
0x080d0fb0: VAR[105]=0
0x080d0fb4: FLAG[490]=0
0x080d0fb8: FLAG[258]==1 -> 0x080d0fc4   (skip op 0x0a if FLAG258 set)
0x080d0fc0: op 0x0a
0x080d0fc4: CALL 0x084aa0a0
0x080d0fc9: FLAG[8]=1
0x080d0fcd: NATIVE 0x080349f1
0x080d0fd3: op 0x18
0x080d0fdd: NATIVE 0x08034a89
0x080d0fe2: FLAG[234]=1
0x080d0fe6: FLAG[8]=0
0x080d0fea: return
```
It is called at every award site (after VAR79=N and FLAG258=1) and by the 4/1 VAR96==2 tile handler. The loves increment itself happens inside CALL `0x084aa0a0` or the natives `0x080349f1`/`0x08034a89` (not visible in script). FLAG[8] is set=1 around the two natives and cleared after — a transient "award in progress" flag. This is consistent with the client design (poll loves + VAR79 at 0.25s; report the mapped couple only when loves increments with an AP selector).

## 7. Record tables / NPC interaction

Record struct (16 bytes, u16s): `[entity, selector, f2, beh, offX, offY, extX, extY]`; offX/offY signed. X-record is beh=0; collision body is beh=2. A record list is a ROM array of u32 pointers to 16-byte records, terminated by a pointer to the sentinel record (ent 255, sel 255) and/or a zero pointer. Rect test (`0x08007fa0`): hit iff `npc_x + offX − 40 <= subj_origin_x < npc_x + extX` AND `npc_y + offY − 32 <= subj_origin_y < npc_y + extY + 8`; player origin = feet − (20,28) px.

### 4/1 (the beach) — the live NPCs' records are NOT pinned

- The only op 0x20 (record init) in the whole 4/1 script range is at `0x08084791` (in setup `0x0808465d`): ents [10, 13], opt 1, limits (320,288), collision `0x0201e2d0`, reclist `0x080e2880`. That list has only two records: ent 30 sel 0 beh 2 off (12,8) ext (26,12) [collision body] and ent 30 sel 13 beh 0 off (16,24) ext (32,0) [X-record]. **Ent 30 is not in the live 4/1 entity dump** (idx 10 Hamtaro (29,15); idx 2 (24,3); idx 12 (4,3); idx 13 (2,18); idx 14 (2,3); idx 15 (2,3); idx 16 (17,23); idx 19 (12,23); idx 31 (34,14); idx 11 hidden) — it is a hidden/trigger entity. Sel 13 matches main-loop case 13 (a 4-item menu at `0x08084c5b`).
- The live NPCs (ents 2/12/13/14/15/16/19/31) have **no op-0x20-installed records in the 4/1 script range**. Their X-records must be installed via the roomdata (`0x08086470`) through a native, or via the shared setup CALL `0x084abe51` — both unpinned. The live 4/1 record table was never captured (the earlier attempt took 1/1 data by mistake). **Open item:** decode the live 4/1 NPCs' record rects (needs either the roomdata/native install path or a live record-table dump).
- The main-loop SWITCH n=13 (cases `0x08084835`…`0x08084c5b`) gives the selector count: cases 1–5 reach the shared exit/menu cluster (nested SWITCH), cases 6–13 are 4-item menus (case 7 also reaches a 1-item and 5-item menu). Per-case attribution is over-merged by the shared tail code (open item).

### Other rooms' record lists (traced, op-0x20 census)

| Room | Reclist | Records (ent sel beh) |
|---|---|---|
| 4/2 | `0x00000000` (none) | — |
| 4/3 | `0x0808aa60` | ent 21 sel 8 beh 0; sentinel |
| 4/4 | `0x080e289c` | ent 22 sel 14 beh 0 off (20,148) ext (16,0) |
| 4/5 | `0x00000000` (none) | — (reunion likely tile-triggered) |
| 4/6 | `0x00000000` (none) | — (reunion likely tile-triggered) |
| 4/7 | `0x080e2904` | ent 22 sel 6 beh 0 + sel 0 beh 2; ent 25 sel 7 beh 0 + sel 0 beh 2; ent 26 sel 10 beh 0 + sel 0 beh 2 |
| 4/8 | `0x00000000` | — |
| 4/9 | `0x08092140` | ent 16 sel 8 beh 2 + beh 0; ent 23 sel 9 beh 2 + beh 0 |
| 4/10 | `0x080e2980` / `0x080e2994` (two variants) | (a) ent 19 sel 0 beh 2 + sel 6 beh 0; ent 25 sel 0 beh 2 + sel 7 beh 0; (b) ent 19 sel 0 beh 2 + sel 8 beh 0 |
| 4/11 | `0x080e29f0` | ent 16 sel 0 beh 2 + sel 4/5/6 beh 0 (list appears to contain two sub-lists; structure unpinned) |
| 4/12 | `0x08095b20` | ent 19 sel 3 beh 2 + beh 0; ent 22 sel 4 beh 2 + beh 0 |
| 4/13 | `0x080e2a80` | ent 22/23/16 sel 0 beh 2; ent 22 sel 3, ent 23 sel 4, ent 16 sel 5 beh 0 |
| 4/14 | `0x080e2b30` | ent 16/19 sel 0 beh 2; ent 16 sel 3 beh 0 ×3 variants; ent 19 sel 4 beh 0; ent 39 sel 0 beh 2 + sel 7 beh 0 |
| 4/15 | `0x00000000` | — |
| 4/16 | — | (text room, no records) |
| 4/17 | — | (transit room) |

Caveat: lists end at the ent-255/sel-255 sentinel; bytes after it are not part of the list (several lists showed out-of-ROM garbage past the sentinel).

## 8. Scene 9 and scene 0 (unpinned identities)

- **Scene 9** (5 subscenes, array `0x08467260`): 9/0 entry `0x080cbdb8` is a hub — VAR[40]=0; VAR[15]>=1 or FLAG[2]==0 → skip a 6-item menu (MENU count=6, ids `0x080cbda8`, preds all-true `0x084aab54`, same preds as the 4/0 hub); SWITCH n=6; then LOAD scene 0. Entered from Sandy Bay 4/8 (`0x08090d05`: WORDVAR[34]=232, WORDVAR[35]=88, CALL `0x084ae77c`, CALL `0x084aa220`, **VAR[33]=3**, LOAD scene 9) and 4/15 (`0x08098e61`). The 9/0 entry tests VAR[33]==255 → `0x080cbdd9`, so VAR33 selects the scene-9 variant. **Identity (which in-game place) is unpinned** — needs the 9/1 roomdata (`0x080ccd00`) / text or a live visit. Provisional candidates (unverified): a Sandy Bay sub-area (cave/underwater) or a minigame hub.
- **Scene 0** (2 subscenes, array `0x08466970`, both entries `0x0804d420`): the shared handler sets VAR[15]=1 and LOADs scene 10 (world map). It is the target of the 4/0 hub menu (LOAD scene 0 at `0x08084368`) and of the 9/0 hub. It is a generic "return to world map" stub, not a place.
- **Scene 8's array pointer duplicates scene 0's** (`0x08466970`). Provisional: scene 8 either does not exist as a distinct scene or shares the generic handler; do not treat it as a separate area without further evidence.

## 9. Other flagged items (traced)

- FLAG[296]=1 at `0x0808ec91` (4/6) is the Sandy 4.6 treasure-hunter marker — **not** Jar Trade, never use as a resolution flag.
- FLAG[676]=1 at `0x0808ed48` (4/6); FLAG[678]=1 at `0x0808ec3e` (4/6); FLAG[675] set/cleared at several 4/4–4/5 sites; FLAG[447]=1 at `0x0808877c` (4/2); FLAG[1]=1 at `0x08097b3c` (4/13); FLAG[312]=1 at `0x080951c0` (4/12, in the FLAG386 handler).
- FLAG[233]/[234]/[258] are written repeatedly across scene 4 (generic lesson/award flags, set and cleared — never couple-specific).
- 4/16's TEXT `0x08490750` is shown once (FLAG303-gated) and sets FLAG[695]=1.

## 10. Open items (provisional / needs a test)

1. **Live 4/1 NPC record rects** — the beach NPCs' (ents 2/12/13/14/15/16/19/31) X-record rects in feet cells. Not installed by any op 0x20 in the 4/1 script range; install path (roomdata `0x08086470` via native, or shared CALL `0x084abe51`) unpinned, and no live 4/1 record-table dump exists. Resolve by a live record-table dump in 4/1 or by tracing the roomdata install.
2. **Exact award triggers** — which NPC/menu item starts each reunion handler (sel 7 in 4/1, sel 5 + FLAG386 in 4/12). The handlers are reached via CALL chains from menu cases; the DFS without following CALLs does not reach them. Resolve by a call-graph walk from the 4/1 and 4/12 menu cases, or by live play (talk to the NPCs and watch the RAM log).
3. **4/5 and 4/6 attr tile selectors** — the Seamore (sel 4) and Sea Captain (sel 6) reunions are most likely tile-triggered (no records), but the attr blobs are not decoded. Resolve via the setup routines (op `0x35` blob write / the LZ77 loads in each entry) or live tile-selector logging.
4. **Digdig return hole in scene 4** — no Digdig-gated LOAD 10 was found. Resolve by searching for the Digdig word-use handler in scene 4 or by live test (use Digdig on the beach / in rooms).
5. **Scene 9 identity** — which in-game place it is (entered from 4/8 and 4/15, VAR33=3). Resolve via the 9/1 roomdata (`0x080ccd00`) / text, or a live visit through the 4/8 exit.
6. **VAR141's exact story meaning** — it is an 8-stage counter (writers in 4/13/4/14, Greatchu gate at >=5), but which task each stage is, is unpinned. Resolve by live VAR141 logging during Sandy Bay story play.
7. **VAR96==3 handler (`0x080847e1`)** — calls the learn handler without setting VAR118 in this path; its exact effect is unpinned.
8. **4/11 record list structure** — appears to contain two sub-lists (slots 00–02 then 03–07 repeating with extra sels); unpinned.
9. **Per-case exit attribution** — which exact tile/NPC selector leads to which RELOAD/LOAD inside each room (the DFS over-merges through shared tail code). Resolve with a call-graph-aware walk or live play.

## Scripts used (in `~/workspace/hamtaro/`)

- `s4_a.py` — scene-4 descriptor table decode (assumed 24 subscenes; **corrected by §0** — scene 4 has 20).
- `s4_b.py` — census (VAR79, VAR118, FLAG writes, RELOAD/LOAD, op 0x20 misparsed as RECLIST — superseded by `s4_d.py` for op 0x20).
- `s4_c.py` — walk 4/0 router + 4/1 entry. `s4_d.py` — op 0x20 census + 4/0 VAR15 dispatch. `s4_e.py` — record-list decodes + op 0x06/0x07 census (noisy). `s4_f.py` — context windows around all VAR79/VAR118 sites (output `/tmp/s4_f_out.txt`, 637 lines, fully read). `s4_g.py` — per-room SWITCH case classification. `s4_h.py` — DFS reachability per room + referrers. `s4_i.py` — tile handlers (with a dropped-digit address typo, corrected in `s4_j.py`), FLAG386 referrers, scene table. `s4_j.py` — scene table (all scenes), corrected VAR96 handlers, FLAG386/award7 reachability. `s4_k.py` — award routine `0x080d0fb0`, handler-entry referrers, scene 9/0. `s4_l.py` — 4/1 entry CALL targets, 4/16 entry, shared handler `0x0804d420`, record-list decode (note: `s4_l.py`'s decode reads the pointer array as records — use `s4_e.py`'s dereferencing decode instead).
