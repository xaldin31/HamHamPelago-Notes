# Attr/tile + NPC pinning for the 19 newly traced word lessons

**Date:** 2026-11-09
**Task:** Audit follow-up #3 — pin the attr tile(s) and NPC record(s) for the rooms holding the 19 newly traced lessons (all rooms except Sunny 2/2, already pinned in the audit §3.5).
**Method:** Static trace only. No emulator, ROM, repo, or savestate touched. hamtools (`events.walk`, attr/blob reads) + raw ROM reads. No full auto-analysis, no Gradle.
**Sources:** `word_lesson_audit_2026-11-08.md` (lesson sites, fragments), `stage_var_census_2026-11-09.md` (stage-var corrections), plus the probes in `~/workspace/hamtaro/` (`pin_a.py`–`pin_e.py`) and their outputs in `/tmp/pinA_*`, `/tmp/pinC_*`, `/tmp/pinE_*`, `/tmp/pin_2_3.txt`, `/tmp/pin_23.txt`.

## Method notes (established during this task)

- **Attr blob (op 0x07).** Ptrs at u32(a+1) = ROM blob (LZ77), u32(a+5) = dest 0x0201e2d0 (attr collection in RAM). Decompress, read as u16s. **Stride 48 is correct** (verified on the 2/3 blob: at stride 48 every selector group forms clean axis-aligned strips/blocks; at stride 45 they are diagonal/scattered). Blobs are N rows × 48 u16; most are 37 or 42 rows (the 2025-u16 blobs = 42 rows × 48 + 9 trailing zero u16 of padding). Live attr stride [0x02000138] is 48 in every room examined here (the 2/1 exception — live 48 vs blob 45 — does not recur).
- **SEL value forms.** Raw small value (e.g. 0x0003 = SEL 3, 0x0007 = SEL 7, 0x0008 = SEL 8) and A-bit form (0x0400|sel, e.g. 0x0406 = SEL 6, 0x0408 = SEL 8, 0x0404 = SEL 4). Both forms occur; a room's blob may use either for a given SEL.
- **RECORDS op 0x20 (18 bytes).** ents u8 a+1..a+4, opts u8 a+5, u32 a+6 (constant 0x01200140 or 0x012000f0), coll u32 a+10 = 0x0201e2d0, recl_src u32 a+14 (pointer table, or 0 = none). The reclist pointer table points at record arrays; records are 16 bytes: ent(u16), sel(u16), shape(u16), beh(u16), off(ox,oy signed h), ext, ext2. The record list runs from the min(ptr-table entries) to the table address; successive table pointers are phase starts into one shrinking list (NPCs drop off as the quest advances). Terminator record ent=255 sel=255.
- **PLACE op 0x0f (14 bytes).** ent = u8(a+1), tile = (u16(a+4)//8, u16(a+8)//8). PLACE positions are in *tiles* (pixel coords ÷ 8). A PLACE of (0,0) is a despawn/hide, not a real position.
- **op 0x35 BLOBWRITE (15 bytes) — layout decoded during this task.** op, src u32 @+1 (LZ77 ROM blob), dst u32 @+5, p1/p2/p3 u16 @+9/+11/+13. **p1 = patch width in BYTES** (p1/2 = width in u16s), **p2 = height in rows**, **p3 = 96 = dst row stride in bytes** (48 u16 × 2). Decompressed size = p1/2 × p2 u16s. The patch is a rectangle copied to dst, each row placed p3 bytes after the previous. Validated by clean rectangle-outline shapes in the 2/10 patch. op 0x35 patches to the attr collection (dst 0x0201e2d0, or an offset into it) are how rooms *without* their own op 0x07 get/alter SEL tiles. (The g10_common annot for op 0x35 uses wrong field offsets — do not use it.)
- **op 0x06 = LZ77 to VRAM/palette (graphics), NOT attr.** The shared setup routine CALL 0x084a9f14 (called from ~150 room setups) loads graphics + PLACE ent 2 (Hamtaro) — it contains NO op 0x07.
- **SWITCH indexing.** The script VM's SWITCH op indexes table[SEL−1]. This matters for 2/18 (see below).

## Summary table

| Room | Word | SEL | Attr value | Tile row/col | NPC entity | Gates | Confidence |
|---|---|---|---|---|---|---|---|
| 2/3 | Gogo (59) | 8 | 0x0408 | rows 19–21, cols 19–21 (3×3 block) | ent 16 at (23,17) nearby (unconfirmed as teacher); Hamtaro spawns (20,18), adjacent | VAR122==1 (lesson branch); not NPC-gated | **high** |
| 2/5 | Hamboree (73) | — (entry) | — | — | — | var111==2 (one-shot; sets 3 after) | **confirmed** (entry-triggered) |
| 2/6 | Oopsie (46) | 8 | 0x0008 | (23,9) single; (26,4), (26,5), (26,6) strip of 3 | — (attr tile via op35 patch) | var126==2 (patch gate); Bluhoo learned (menu item 5); FLAG116==0 | **high** (tile), **medium-high** (gate) |
| 2/10 | Hamigos (57) | 4 | 0x0404 | U-border: col 8 rows 20–23; col 16 rows 21–23; row 24 cols 8–16 | — (attr tile via op35 patch); Arnie NPC unconfirmed (recl_src=0) | FLAG681==1 (patch gate); Arnie reunion context | **high** (tile), **medium** (gate) |
| 2/11 | Blushie (60) | 6 | 0x0006 | rows 8–9, cols 24–28 (2×5 block) | ents 13/21 at (24,8), on the tile | FLAG130==0; VAR419 ∈ {0,1}; Stickie learned | **high** |
| 2/11 | Offdoff (62) | 7 | 0x0007 | rows 26–29, cols 26–34 (4×9 block) | ent 26 at (28,33), on the tile | FLAG132==0; var38==2; Heyhoo learned | **high** |
| 2/14 | Hamtast (67) | 7 | — (NPC) | — | **ent 28, sel 7** (reclist); PLACE position **NOT found** | FLAG137==0; var125==7 (set in 2.8); var125==2 to reach the menu | **high** (NPC id), **unpinned** (position) |
| 2/17 | Bestest (68) | 8 | — (NPC) | — | **ent 16, sel 8** at **(21,28)** (var41==0) | FLAG138==0; flag266==0; Putput learned (dialogue branch, not a hard gate) | **high** (NPC), **medium-high** (position/stage) |
| 2/17 | Mega-Q (14) | — (entry) | — | — | — | var37==5 | **confirmed** (entry-triggered) |
| 2/18 | Pakapaka (69) | 7/8/9 → same handler | — (NPC) | — | **ent 19, sel 9** at **(28,7)** | FLAG139==0; flag350==0; flag16==0; Lookie (starter, always known) | **high** (NPC/position via SEL-9); SEL-7/8 sources **unpinned** (not needed — SEL-9 reaches the handler) |
| 2/23 | Rubrub (56) | — (entry) | — | — | — | FLAG126==0; var40==24; flag726/727/728/234/343 conditions | **confirmed** (entry-triggered) |
| 1/1 | Zuzuzu (36) | 10 | — (NPC) | — | **ent 19, sel 10** at **(4,32)** (var41==0) / (4,9) (var41==6) | FLAG106==0; var56==0 (menu skipped once var56>=1) | **high** (NPC), **medium** (position choice) |
| 1/1 | Gofor (75), Tran-Q (83), Passchat (84), Lalalala (85) | 13 | — (NPC) | — | **ent 32, sel 13** at **(32,19)** | var56/var96 tutorial stage chain (no learn-flag gate) | **high** |

Headline: **11 of 13 lesson rows are pinned (tile or NPC + position).** The two gaps are 2/14 Hamtast (NPC identity pinned, tile position unpinned — no PLACE for ent 28 exists in 2/14) and the 2/18 SEL-7/SEL-8 tile sources (moot, because SEL-9 via ent 19 reaches the same handler). Three lessons are entry-cutscene-triggered (no tile/NPC at all): Hamboree, Mega-Q, Rubrub.

---

## Per-room detail

### 2/3 — Gogo (59), SEL-8 — PINNED (high)

- **Attr blob:** 0x0827d1dc, **42 rows × 48 u16** (2025 u16 + 9 trailing zero u16), installed by the op 0x07 at 0x0805a9c4 in the room setup.
- **SEL-8 tile:** attr value **0x0408** (A-form), a **3×3 block, rows 19–21, cols 19–21**. This is the cleanest pin in the set: the block is axis-aligned and isolated at stride 48 (stride 45 scatters it diagonally, which is how stride 48 was validated).
- **Other SELs in the same blob (for orientation):** A1 vertical strip col 2 rows 11–20; A2 vertical strip col 37 rows 9–22; raw3 3×5 block rows 12–14 cols 11–15; raw4 strip row 11 cols 21–28; raw6 row 11 cols 12–14; raw7 row 11 cols 32–35.
- **NPC:** RECORDS recl_src = 0 (no reclist), so no NPC record pins the trigger. The lesson is **tile-triggered, not NPC-gated**: the main-loop SWITCH n=8 at 0x08059ae9 routes SEL-8 to target[7] 0x08059eca, and the VAR0/VAR122 switches there reach the lesson. Nearby PLACEs (for live navigation): Hamtaro (ent 10) spawns at **(20,18)**, immediately adjacent (one tile west) of the SEL-8 block — step east onto the block and press A. Ent 16 at **(23,17)** is a nearby NPC (possible Gogo teacher, **unconfirmed**); ent 13 at (15,18). Ent 10 at (20,18) is the player spawn, not a lesson NPC.
- **Gates:** FLAG129==0 (learn flag, word 59 + 70); VAR122==1 selects the lesson branch in the SEL-8 handler (VAR122 is 2/3-local; per the stage-var census, Gogo fires on VAR122==1). No NPC gate.
- **Confidence: high.** The 3×3 block is unambiguous at the validated stride.

### 2/5 — Hamboree (73), entry cutscene — CONFIRMED (entry-triggered, no tile)

- **Attr blob:** 0x082863b8, **37 rows × 48 u16**, installed in the setup. Sels present: A1, A3, A4, raw10, raw16, raw9. **No SEL tile is involved** — the lesson fires from the room-entry cutscene.
- **Trigger:** entry cutscene at fragment 0x0805c436, gated on **var111==2** (one-shot; the lesson sets var111=3 after). RECORDS recl_src = 0. No NPC, no attr tile. The player only needs to enter 2/5 with var111==2.
- **Confidence: confirmed** (entry-triggered; the audit's var111==2 gate stands, and the stage-var census confirms var111 is a clean one-shot 2.5 var: 0→1→2→lesson→3→4).

### 2/6 — Oopsie (46), SEL-8 — PINNED VIA op35 PATCH (high tile; medium-high gate)

- **Attr blob:** **none.** 2/6 has NO op 0x07 in its entry DFS. The room gets its SEL tiles from op 0x35 attr patches.
- **SEL-8 tile:** from op35 patch @0x0805db07 — src 0x0828c1f8, dst 0x0201eab2 (offset **1009 u16** from the attr base), params **(26, 6, 96)** → patch **13 wide × 6 tall**, top-left at **(row 21, col 1)**. SEL-8 (raw 0x0008) cells inside the patch:
  - patch (row 2, col 8) → **(23, 9)**, a single cell;
  - patch (row 5, cols 3–5) → **(26, 4), (26, 5), (26, 6)**, a strip of 3.
  Either cell triggers the SEL-8 handler (main-loop SWITCH n=10 at 0x0805c???, SEL-8 → target[7] 0x0805d5f8). The (26,4–6) strip is the more likely primary trigger (a designed 3-cell platform); (23,9) is a single-cell secondary. The same patch also carries a raw-3 (SEL-3) strip at (23,10–13), adjacent to the (23,9) cell.
- **When the patch runs (gate):** the patch is applied by the fragment at **0x0805dacb**, which is called in exactly two places: (a) the 2/6 setup routine (0x0805cbea), where the var126 branch `BR var126==2 → 0x0805cd48 (CALL 0x0805dacb)` fires on entry when var126==2; and (b) the quest fragment at 0x0805d5d6, which does `SETVAR var126=2` then `CALL 0x0805dacb` immediately. So the SEL-8 tiles are present **when var126==2** (and are re-applied on re-entry at var126==2). The other 2/6 op35 attr patches (0x0805cd0c setup, 0x0805da51, 0x0805da73, 0x0805da8a, 0x0805dabb) contain NO SEL-8.
- **NPC:** the 2/6 reclist (table 0x080e249c) has only ent 30 (sel 5, shape 0, off (16,32); and sel 0, shape 1, beh 0x2, off (8,8)) — **no sel-8 record**. The trigger is the attr tile, not an NPC.
- **Gates:** FLAG116==0 (learn flag); **var126==2** (patch/tile gate); Bluhoo learned (the SEL-8 handler offers a 6-item menu and Oopsie is item 5, Bluhoo).
- **Confidence: high** for the tile positions (the rectangle interpretation is validated by the clean patch shape and the var126==2 call sites); **medium-high** for the var126==2 gate (traced to the setup BR and the var126=2 writer; not yet confirmed live).

### 2/10 — Hamigos (57), SEL-4 — PINNED VIA op35 PATCH (high tile; medium gate)

- **Attr blob:** 0x0829bb84, **42 rows × 48 u16**, installed in the setup. Sels present: raw2, raw3, raw7, raw8, raw9. **No SEL-4 cells in the blob.**
- **SEL-4 tile:** from op35 patch @0x08062590 — src 0x0829bd88, dst 0x0201e8dc (offset **774 u16**), params **(22, 9, 96)** → patch **11 wide × 9 tall**, top-left at **(row 16, col 6)**. SEL-4 (A-form **0x0404**) cells form a **U-shaped rectangular border**:
  - left edge: **col 8, rows 20–23**;
  - right edge: **col 16, rows 21–23**;
  - bottom: **row 24, cols 8–16** (9 cells).
  The bottom strip (row 24, cols 8–16) is the most accessible trigger — a horizontal 9-cell strip. The second op35 patch @0x080625a0 has no SEL-4.
- **When the patch runs (gate):** the patch is a subroutine starting at 0x08062590, called in exactly two places: (a) the 2/10 setup, where `BRFLAG flag681 sense=0 → skip` guards `CALL 0x08062590` — so on entry with **FLAG681==1** the SEL-4 tiles are installed; and (b) the Arnie reunion cutscene (0x08062452, after TEXTs 0x08474f24/0x08474f4b). So the gate is **FLAG681==1** (its exact meaning is unpinned — it is the condition for the patch, and it is set by the time the reunion is available; a FLAG681 writer census would close it).
- **NPC:** RECORDS recl_src = 0, so there is no reclist to identify the Arnie NPC. The trigger is the attr tile, not an NPC. The PLACEs in the 2/10 region include ents 19, 16, 15, 22, 23, 24, 13, 17, 18, 25, 8 — none confirmed as Arnie. The lesson is the tail of the Arnie reunion cutscene (SEL-4 handler → long cutscene → lesson), so the player steps on a SEL-4 tile while FLAG681==1 and the reunion is available.
- **Gates:** FLAG127==0 (learn flag, word 57 + 70); **FLAG681==1** (patch/tile gate); Arnie reunion context (the SEL-4 handler is the reunion entry).
- **Confidence: high** for the tile positions (clean U-border rectangle); **medium** for the FLAG681 gate (traced to the setup BRFLAG; FLAG681's meaning and writers are unpinned).

### 2/11 — Blushie (60), SEL-6 — PINNED (high)

- **Attr blob:** 0x082a1750, **37 rows × 48 u16**, installed by the op 0x07 at 0x080631b2.
- **SEL-6 tile:** attr value raw **0x0006**, a **2×5 block, rows 8–9, cols 24–28**.
- **NPC on the tile:** ents 13 and 21 are both PLACEd at **(24,8)** — the top-left cell of the SEL-6 block. (Whether ent 13 or ent 21 is the Blushie teacher is unconfirmed; ent 13 is also placed at (18,37), suggesting it may be a follower/partner. For live verification, approach the NPC at (24,8) or use another cell of the block, e.g. (25,8) or (26,8).)
- **Gates:** FLAG130==0 (learn flag); **VAR419 ∈ {0,1}** (per the stage-var census — VAR419==1 has NO writer, so the lesson is reachable in normal play with VAR419==0; no injection needed); Stickie learned (the SEL-6 handler offers a menu and Blushie is item 5, Stickie).
- **No op35 attr patches in the 2/11 DFS.** The blob is the only attr source.
- **Confidence: high.**

### 2/11 — Offdoff (62), SEL-7 — PINNED (high)

- **Attr blob:** same 0x082a1750, 37×48.
- **SEL-7 tile:** attr value raw **0x0007**, a **4×9 block, rows 26–29, cols 26–34**.
- **NPC on the tile:** ent 26 is PLACEd at **(28,33)** — inside the SEL-7 block (row 28, col 33). (Whether ent 26 is the Offdoff teacher is unconfirmed; for live verification, approach the NPC at (28,33) or use another cell of the block.)
- **Gates:** FLAG132==0 (learn flag); **var38==2** (cross-room Offdoff chain: 2.17 sets var38=1 → 2.11 cutscene sets var38=2 → lesson sets var38=3); Heyhoo learned (the SEL-7 handler offers a menu and Offdoff is item 5, Heyhoo).
- **Confidence: high.**

### 2/14 — Hamtast (67), SEL-7 — PINNED VIA NPC, POSITION UNPINNED

- **Attr blob:** **none.** 2/14 has NO op 0x07 in its entry DFS. Its attr map comes from op35 patches that install full 48×48 maps (5 patches, dst offset 0, params (96,40,96); e.g. src 0x082aea40). Those patches contain SEL-8 (raw 0x0008, 15 cells) but **NO SEL-7**. So Hamtast's SEL-7 is NOT an attr tile.
- **NPC record (pinned):** the 2/14 reclist (inline tables 0x08067450/0x08067470/0x08067490/0x080674a0/0x08067460/0x08067480) contains **ent 28, sel 7** (shape 1, beh 0x2 off (8,8) ext 32 ext2 16; and a second variant beh 0x0 off (0,8) ext 40 ext2 32). This is the ONLY sel-7 record in 2/14. The same reclist also has ent 19 sel 4 and ent 16 sel 5 (both PLACEd: ent 19 at (14,11); ent 16 at (14,14), (17,13), (19,13), (21,13), (23,13), (13,10)).
- **PLACE position: UNPINNED.** There is NO PLACE ent=28 anywhere in 2/14's code — not in the setup region (0x08066000–0x08068000), not in the entry/main-loop range (0x08065c60–0x08066000), and not anywhere in the 2/14 DFS (2323 commands). The PLACE ent=28 commands elsewhere in the ROM are in other rooms (e.g. 0x08062b4a tile (25,2) in 2/11's region; 0x0806a1be tile (8,0) in the 2/17 region). So ent 28's tile in 2/14 must be set by a mechanism not decoded here (dynamic placement during a cutscene, or a placement op other than 0x0f). **Live verification (or a deeper trace of the placement mechanism) is needed to find where ent 28 stands in 2/14.**
- **Handler note:** the SEL-7 handler at 0x08065f87 does `SETVAR var18=16` then `BR var125==2 → 0x08065f9e`, then a 4-item word menu (item 1 = Hamha). The var18=16 is recorded as an observation — it may be a dialogue/portrait ID or the menu presenter, but it does NOT match the trigger NPC (ent 28 is the only sel-7 record; ent 16 is sel 5 in the reclist). Do not use var18=16 to identify the trigger NPC.
- **Gates:** FLAG137==0 (learn flag); **var125==7** (per the stage-var census — the lesson is in the var125==7 branch, set in 2.8 gated FLAG472==1 + FLAG165==0; the audit's fall-through reading is inverted; var125 values 4/5/6 have no writer and are dead); var125==2 is required to reach the menu branch.
- **Confidence: high** for the NPC identity (ent 28, sel 7 — the only sel-7 source in 2/14); **unpinned** for the tile position.

### 2/17 — Bestest (68), SEL-8 — PINNED VIA NPC (high NPC; medium-high position)

- **Attr blob:** 0x082ba1b4, **37 rows × 48 u16**, installed in the setup. Sels present: A2, A3, A4, A6, A7, raw1, raw5. **No SEL-8 cells.** No op35 attr patches in the DFS. So Bestest's SEL-8 is NOT an attr tile.
- **NPC record (pinned):** the 2/17 reclist (table 0x080e2580; arrays 0x080e2510/0x080e2540/0x080e2520/0x080e2530) contains **ent 16, sel 8** (shape 0, beh 0x0, off (16,16), ext 40, ext2 0). This is the only sel-8 record in 2/17.
- **PLACE position:** ent 16 is PLACEd at **(21,28)** by the op 0x0f at 0x0806939b. The enclosing fragment (0x08069350–0x080693a9) gates it on var41: the PLACE at 0x0806939b runs when **var41 < 1 (var41==0)** (the `BR var41>=1 → 0x080693a9` at 0x08069391 skips it); a var41==5 branch places a different NPC instead. So ent 16 stands at (21,28) in the early stage (var41==0). Whether the Bestest lesson is taken at var41==0 is the residual uncertainty — var41 is a shared scratch var (set to 3 by the Blushie lesson tail, 4 by Offdoff), so its 2/17-local meaning at the time of the Bestest lesson is not fully pinned.
- **Gates:** FLAG138==0 (learn flag); flag266==0; Putput learned is a dialogue branch in the SEL-8 handler, not a hard gate.
- **Confidence: high** for the NPC identity (ent 16, sel 8); **medium-high** for the position (21,28) and its var41==0 stage (PLACE confirmed; the stage's alignment with the Bestest lesson window is the open point).

### 2/17 — Mega-Q (14), entry cutscene — CONFIRMED (entry-triggered, no tile)

- **Attr blob:** same 0x082ba1b4, 37×48 (no SEL tile involved).
- **Trigger:** entry cutscene at fragment 0x08068478, gated on **var37==5**. No NPC, no attr tile. The player only needs to enter 2/17 with var37==5.
- **Note:** FLAG12 appears in the entry chain, but FLAG12 is a live Up-button flag, not a persistent gate (its role is unresolved; do not treat it as a prerequisite).
- **Confidence: confirmed** (entry-triggered; var37 is the Sunny quest-stage var and 5 is the Mega-Q window per the stage-var census).

### 2/18 — Pakapaka (69), SEL-7 — RESOLVED VIA SEL-9 (high)

- **Attr blob:** 0x082bdbbc, **37 rows × 48 u16**, installed by the op 0x07 at 0x08069efb in the setup routine (called from the entry via CALL 0x08069ddb / 0x08069df0). Sels present: A10, A11, A2, A3, A4, A5, A6, raw1. **No SEL-7 cells.** The two op35 attr patches in the DFS (0x08069932 and 0x08069f0f, both src 0x082bdd88, dst 0x0201e53e, params (34,8,96)) also contain **no SEL-7**.
- **Reclist:** table 0x080e2610; full list 0x080e25a0: ent 19 sel 0 / ent 32 sel 0 / ent 33 sel 0 / **ent 19 sel 9** / ent 32 sel 12 / ent 33 sel 13. **No sel-7 record.**
- **Resolution — SEL 7/8/9 all reach the same handler.** The 2/18 main-loop SWITCH n=13 at 0x080694af has targets[6], targets[7], and targets[8] ALL equal to **0x080696fb** (the Pakapaka handler). Because SWITCH indexes table[SEL−1], SEL=7 → target[6], SEL=8 → target[7], SEL=9 → target[8] — all three land on 0x080696fb, and the handler does not re-read SEL. So the audit's "SEL-7" is the handler's nominal value, but **SEL-9 is an equally valid trigger, and it is the one with a pinned source.**
- **NPC record (pinned):** **ent 19, sel 9** (reclist). PLACE ent 19 at **(28,7)** (op 0x0f at 0x0806a34a, in the 2/18 code region). So the practical trigger is: talk to / press A on the ent-19 NPC at **tile (28,7)** in 2/18, which fires SEL-9 → the Pakapaka handler (0x080696fb) → `SETVAR var18=19` → 6-item menu [1,2,3,4,10,0] → item 5 (Lookie) → lesson.
- **SEL-7/SEL-8 tile sources: unpinned, and not needed.** No attr tile and no reclist record for SEL-7 or SEL-8 was found in 2/18. Open hypotheses (unverified, and now moot for live verification): 2/18 might inherit 2/17's attr map in some branch (the 2/17 blob HAS A7), or the SEL-7 tile comes from a fragment the DFS did not reach. Since SEL-9 reaches the identical handler, do not spend further effort on SEL-7/SEL-8 sources.
- **Gates:** FLAG139==0 (learn flag); flag350==0; flag16==0; Lookie is a starter word (always known).
- **Confidence: high** for the NPC (ent 19, sel 9) and its position (28,7), and for the SEL-7/8/9 → same-handler equivalence (directly read from the SWITCH target table).

### 2/23 — Rubrub (56), entry cutscene — CONFIRMED (entry-triggered, no tile)

- **Attr blob:** 0x082d0d84, **48 rows × 48 u16**, installed by the op 0x07 at 0x0806e54f. (Two other op 0x07s in the DFS go to non-attr RAM dests 0x0200fb90 / 0x02011b90 — graphics, not the attr collection.) Sels present: B2 (7 cells), raw1 (30), raw3 (11). No SEL tile is involved.
- **Trigger:** entry cutscene at fragment 0x0806e104 (123 BFS nodes). Gates: FLAG126==0 (learn flag), flag726/727/728/234/343 conditions, and **var40==24** (var40 is the current room/subscene number on entry, per the stage-var census — so the gate is effectively "entered as room 2/23"). No NPC, no attr tile.
- **Confidence: confirmed** (entry-triggered; the var40==24 gate is the room-number check, not a separate quest stage).

### 1/1 (Clubhouse tutorial) — Zuzuzu (36), SEL-10 — PINNED VIA NPC (high NPC; medium position)

- **Attr blob:** 0x082461a0, **37 rows × 48 u16**, installed by the op 0x07 at 0x08050efd. Sels present: A2, A6, A7, raw1, raw11, raw14, raw15. **No SEL-10 cells.** No op35 attr patch for SEL-10. The trigger is NPC, not tile.
- **NPC record (pinned):** the 1/1 reclist (table 0x080e21a0; arrays 0x080e2110/0x080e2130/0x080e2120/0x080e2140/0x080e2150/0x080e2170/0x080e2160/0x080e2180) contains **ent 19, sel 10** (shape 1, beh 0x0, off (12,-8), ext 28, ext2 16).
- **PLACE position — two candidates, stage-dependent.** The placement fragment at 0x0805179c places NPCs based on var41 (the tutorial stage var):
  - **var41 < 1 (var41==0):** PLACE ent 19 at **(4,32)** (op 0x0f at 0x080517e1), then PLACE ent 32 at (32,19).
  - **var41 >= 1:** the (4,32) placement is skipped; only ent 32 is placed.
  - **var41 == 6:** a separate fragment (0x08051821) PLACEs ent 19 at **(4,9)** (op 0x0f at 0x0805182b).
  The SEL-10 handler requires **var56==0** (the menu is skipped once var56>=1), i.e. the early tutorial stage. That aligns with the var41==0 placement, so **(4,32) is the primary position for the Zuzuzu lesson**; (4,9) is a later-stage position (var41==6). A third PLACE ent 19 at 0x080dc431 tile (12,0) is outside the 1/1 code and belongs to another scene — ignore it.
- **Gates:** FLAG106==0 (learn flag, word 36 + 70); var56==0 (the SEL-10 menu is only offered while var56==0). The SEL-10 handler offers a menu; Zuzuzu is item 1 or item 4 (Hamha) — the audit lists both; the exact item is the residual detail.
- **Confidence: high** for the NPC identity (ent 19, sel 10); **medium** for the position choice ((4,32) is the var41==0 placement and the var56==0 gate points at the early stage, but the exact var41 value during the Zuzuzu lesson is not pinned).

### 1/1 (Clubhouse tutorial) — Gofor (75), Tran-Q (83), Passchat (84), Lalalala (85), SEL-13 — PINNED VIA NPC (high)

- **Attr blob:** same 0x082461a0, 37×48. **No SEL-13 cells.** The trigger is NPC, not tile.
- **NPC record (pinned):** the 1/1 reclist contains **ent 32, sel 13** (shape 0, beh 0x0, off (16,16), ext 40, ext2 0).
- **PLACE position:** ent 32 is PLACEd at **(32,19)** — twice, at 0x08051812 and 0x08051862, both giving the same tile (32,19). The placement is unconditional within the fragment (both the var41<1 and var41>=1 paths reach it). Consistent across both PLACE sites, so the position is solid.
- **Trigger:** the shared SEL-13 menu (item 1) → VAR96 SWITCH targets: Passchat VAR96==1 (0x0805045f), Tran-Q VAR96==2 (0x080504d2), Gofor VAR96==3 (0x08050545), Lalalala VAR96==4 (0x080505b8). All four lessons are inline teaches with no learn-flag gate; only the tutorial stage chain (var56/var96) governs which fires.
- **Confidence: high** (NPC identity, position, and the VAR96 dispatch are all directly read).

---

## Full attr-install census (reference)

110 op 0x07 commands with dest 0x0201e2d0 exist in the whole ROM. The blobs relevant to this task:

| Room | Blob address | Size (rows × 48) | SELs in blob |
|---|---|---|---|
| 1/1 | 0x082461a0 | 37×48 | A2, A6, A7, raw1, raw11, raw14, raw15 |
| 2/2 | 0x08276ffc / 0x08277204 | 42×48 | (audit §3.5 — SEL-3 raw, SEL-6 0x0406, SEL-7 0x0007, SEL-1 0x0401, SEL-4 0x0004) |
| 2/3 | 0x0827d1dc | 42×48 | A1, A2, A8, raw3, raw4, raw6, raw7 |
| 2/5 | 0x082863b8 | 37×48 | A1, A3, A4, raw9, raw10, raw16 |
| 2/10 | 0x0829bb84 | 42×48 | raw2, raw3, raw7, raw8, raw9 |
| 2/11 | 0x082a1750 | 37×48 | A2, A3, A4, raw5, raw6, raw7 |
| 2/17 | 0x082ba1b4 | 37×48 | A2, A3, A4, A6, A7, raw1, raw5 |
| 2/18 | 0x082bdbbc | 37×48 | A2, A3, A4, A5, A6, A10, A11, raw1 |
| 2/23 | 0x082d0d84 | 48×48 | B2, raw1, raw3 |

Rooms **without** an op 0x07 attr blob in their entry DFS (they get SEL tiles via op 0x35 patches and/or inherit a previous room's map): **2/6, 2/14**. Rooms whose blob lacks the lesson SEL (the SEL comes from an op35 patch or an NPC): **2/6** (SEL-8 via patch), **2/10** (SEL-4 via patch), **2/14** (SEL-7 via NPC ent 28), **2/17** (SEL-8 via NPC ent 16), **2/18** (SEL-7/8/9 via NPC ent 19 sel 9), **1/1** (SEL-10 via NPC ent 19; SEL-13 via NPC ent 32).

## Open items and assumptions

1. **2/14 ent 28 position — UNPINNED (the one genuinely unresolved case).** No PLACE ent=28 exists in 2/14's code. The NPC must be placed dynamically (during a cutscene) or by a mechanism other than op 0x0f. Needs live verification or a deeper placement-mechanism trace. Do not guess a tile.
2. **2/18 SEL-7/SEL-8 tile sources — unpinned, moot.** No attr tile or reclist record for SEL-7 or SEL-8 exists in 2/18, but SEL-9 (ent 19 at (28,7)) reaches the identical handler, so live verification should use SEL-9. The "2/18 inherits 2/17's map (which has A7)" hypothesis is unverified and unnecessary.
3. **2/10 FLAG681 meaning — unpinned.** FLAG681==1 is the condition for the SEL-4 patch (traced to the setup BRFLAG at 0x080618e1). Its writers and exact meaning are not censused. A FLAG681 writer census would close it.
4. **1/1 ent 19 position choice — assumption (labelled).** (4,32) is taken as the Zuzuzu position because it is the var41==0 placement and the SEL-10 menu requires var56==0 (early tutorial). If live verification finds ent 19 at (4,9) instead, the lesson is at var41==6 — the NPC identity (ent 19, sel 10) is unchanged either way.
5. **2/17 ent 16 stage — assumption (labelled).** (21,28) is the var41==0 placement. The Bestest lesson window's var41 value is not pinned; if the lesson is taken at a later var41, ent 16 may have moved (the var41==5 branch places a different NPC).
6. **2/6 Oopsie tile choice — assumption (labelled).** Both (23,9) and (26,4–6) are SEL-8 cells from the same patch; the (26,4–6) strip is treated as the primary trigger (a designed 3-cell platform) and (23,9) as a secondary single cell. Either should fire the handler.
7. **2/11 NPC-on-tile observations.** Ents 13/21 stand at (24,8) on the Blushie SEL-6 block, and ent 26 stands at (28,33) on the Offdoff SEL-7 block. Whether these are the lesson teachers (vs. blockers/followers) is unconfirmed; the attr tiles themselves are pinned regardless.
8. **2/14 var18=16.** The SEL-7 handler sets var18=16. This is recorded as an observation only; it does not identify the trigger NPC (ent 28 is the only sel-7 record). Do not use var18 to override the reclist.
9. **Live stride.** All blobs here are 48 wide and the live stride is 48 (validated on 2/3). The 2/1 live-48-vs-blob-45 exception does not recur in these rooms. For the op35-patched rooms (2/6, 2/10, 2/14), the live attr is the patched map at stride 48.

## What this unblocks

- **Live verification of the 20 newly traced chains** can now target exact tiles/NPCs instead of sweeping rooms: Gogo (2/3 block rows 19–21 cols 19–21), Oopsie (2/6 (26,4–6) once var126==2), Hamigos (2/10 bottom strip row 24 cols 8–16 once FLAG681==1), Blushie/Offdoff (2/11 blocks), Hamtast (2/14 ent-28 NPC — position still needed), Bestest (2/17 ent 16 at (21,28)), Pakapaka (2/18 ent 19 at (28,7) via SEL-9), Zuzuzu (1/1 ent 19 at (4,32)), and the four SEL-13 tutorial words (1/1 ent 32 at (32,19)).
- **AP logic / client notes:** no new flags are proposed here (this is a pinning trace, not a world-code change). The stage-var corrections from the census are reinforced: Hamtast gates on var125==7 (not the fall-through), Blushie fires at VAR419 ∈ {0,1} (no injection), and the 2/18 Pakapaka handler is reachable by SEL 7, 8, or 9 (so a client that watches SEL should treat all three as the Pakapaka trigger, with SEL-9 the one that actually occurs via the NPC).
