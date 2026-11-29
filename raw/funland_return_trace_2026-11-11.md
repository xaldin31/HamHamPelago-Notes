# Fun Land return route — 3/14 → world map (static trace, 2026-11-11)

Static-only trace (hamtools `g11_lib`, base ROM read-only). No emulator/ROM/repo/live state touched.
Probes: `frt_a.py`–`frt_t.py` (+ inline exec checks), outputs in `/tmp/frt_*.out`.
Live starting point (per parent): Fun Land 3/14, free roam at (17,23), pc 0x0807DCA2,
Luck-E DONE (FLAG94=1, learned_count=82). Goal: world map → VAR108=6 → Wild Woods (Might-T 6/18 + Hampact 6/19).

## 0. Headline result

**Primary route (A) — one step, no room chain.** Stand on a 3/14 SEL-4 feet tile
(pin **(7,22)** or **(35,23)**) → the **exit menu opens automatically**
(VAR96==4 → CALL 0x0806f3b1) → **Down ×8 → verify cursor_row=8 → 2s X (item 9) →
LOAD scene 10 (world map)**. The VAR96==4 trigger from a SEL-4 feet tile is a
STATIC INFERENCE (mechanism proven in structure, not yet live-verified — see §6).
If the 4-item word menu opens instead, close with B and use route (B) or (C).

**Shortcut (C') — if route (A) fails, the on-foot chain is 6 hops, not 7:**
3/14 → 3/12 → 3/11 → 3/9 → 3/8 → 3/7 → **world map directly from 3/7**
(feet SEL-1 strip + Start → exit menu → item 9). No need to go through 3/2.

## 1. The shared exit menu (0x0806f3b1) — decoded, all targets verified

```
0x0806f3b1  CALL 0x084a9ee0
0x0806f3b6  MENU count=9 items=[144,145,146,147,148,149,95,96,103]
0x0806f3c0  SWITCH n=9
```

| Menu item | Target | Effect (verified by linear decode) |
|---|---|---|
| 1 | 0x0806f3eb | SETVAR var15=3, var96=1 → LOAD scene 3 → 3/3 |
| 2 | 0x0806f3f4 | SETVAR var15=2, var96=1 → LOAD scene 3 → 3/2 |
| 3 | 0x0806f3fd | SETVAR var15=9, var96=1 → LOAD scene 3 → 3/9 |
| 4 | 0x0806f406 | SETVAR var15=6, var96=1 → LOAD scene 3 → 3/6 |
| 5 | 0x0806f40f | SETVAR var15=14, var96=1 → LOAD scene 3 → 3/14 |
| 6 | 0x0806f3f4 | SETVAR var15=2, var96=1 → LOAD scene 3 → 3/2 |
| 7 (word 95) | 0x0806f418 | SETVAR var96=2 → CALL 0x0804e2fc (Boutique, scene 9) |
| 8 (word 96) | 0x0806f41d | SETVAR var96=3 → cancel (JMP loop) |
| 9 (word 103) | 0x0806f422 | **SETVAR var96=4 → LOAD scene 10 (world map)** |

The caller then does `SEL=VAR96; SWITCH n=4 → [LOAD scene 3, CALL Boutique, cancel, LOAD scene 10]`.
Verified instances of that dispatch (all end in LOAD scene 10 for VAR96=4):
3/14 var96==4 handler 0x0807dd10 → target[3] 0x0807dd40 = LOAD scene 10;
3/7 Start/R 0x08075af2 → target[3] 0x08075b27 = CALL 0x0806f428; LOAD scene 10;
3/8 Start/R 0x08076efd → target[3] 0x08076f36 = CALL 0x0806f428; op 0xb; LOAD scene 10;
3/2 Start/R 0x08070735 → target[3] 0x0807076a = CALL 0x0806f428; LOAD scene 10.
(3/7 VAR96=1 target 0x08075b11 = CALL 0x0806f428; LOAD scene 3 — confirms items 1–6 route via the 3/0 router.)

## 2. Dispatch models (two room families)

### 2a. Standard-dispatch rooms (3/9, 3/11, 3/12, 3/14)
Main loop: `OP41 → BR var96==4 → exit-menu handler; BR var96==2 → word-use;
BR var96==3 → word-use; SWITCH n=N` on VAR96 (feet-tile / NPC SEL).
Handlers poll direction flags (flag10=Right, flag11=Left, flag12=Up, flag13=Down;
flag6=A, flag7=B, flag8=Select, flag9=Start — proven by Capstone on native 0x08049859).
**Consequence: in 3/14, standing on a SEL-4 feet tile sets VAR96=4, so the
exit-menu handler fires BEFORE the SWITCH — the SEL-4 SWITCH handler (4-item word
menu) is unreachable via feet tiles.** Same logic makes SEL-4 handlers dead in the
other standard rooms. The 3/14 word menus (SEL-4/5/7) contain only word-use CALLs
(0x084ad5f5 etc.) — no LOAD scene 10 pick exists there (unlike 4/1's Digdig menu).

### 2b. Variant-dispatch rooms (3/1, 3/2, 3/7, 3/8, 3/16)
Main loop: `PLAYERLOOP; OP41 selector→VAR96; BR var96==0 → tile SWITCH;
else op 0x28; SWITCH n=5` (input subtypes: 0 none→loop, 1 B→word-use,
2 Select/L→word-use, 3 Start/R→exit menu, 4→loop).
- **OP41 sets VAR96 from the FEET tile (and NPCs) only — NOT from the front tile.**
- **VAR96==0 → tile SWITCH, which reads the FRONT (facing) tile, 1-cell facing step
  in all directions.** Proven live: 3/8 (25,45)+Down-tap → front (25,46) SEL-3 → RELOAD 9;
  3/7 (25,1) facing north → front (25,0) SEL-2 → RELOAD 8; 3/2 (46,20) facing north →
  front (46,17)/(46,19) SEL-3 → RELOAD 7. (Note: this 1-cell step differs from the
  Boo rooms' 3-cell tile-B step — a different sampler.)
- **VAR96!=0 (standing on a feet SEL tile or facing an NPC) + Start (Enter) → exit menu.**
  All five variant rooms' subtype-3 targets are `CALL 0x0806f3b1; SEL=VAR96; SWITCH n=4`
  (verified: 3/1 @0x0806f569, 3/2 @0x08070735, 3/7 @0x08075af2, 3/8 @0x08076efd,
  3/16 @0x0807ff29).

## 3. Per-room SEL→handler tables

### 3/14 — loop 0x0807dc99, SWITCH n=9 @0x0807dcc8; VAR96==4 handler 0x0807dd10
| SEL | Handler | Destination / effect |
|---|---|---|
| 1 | 0x0807df42 | flag13/Down → RELOAD 16 (3/16) |
| 2 | 0x0807df71 | flag11/Left → RELOAD 12 (3/12) |
| 3 | 0x0807dfa0 | flag10/Right → RELOAD 18 (3/18) |
| 4 | 0x0807dfcf | 4-item word menu (unreachable via feet — see §2a) |
| 5 | 0x0807dff5 | menu |
| 6 | 0x0807e01b | flag11/Left → RELOAD 12; A → SEL-5 menu |
| 7 | 0x0807e035 | menu |
| 8 | 0x0807e05b | lesson/menu (item 1 → Yep/No → No-P → RELOAD 15 if var147>=3) |
| 9 | 0x0807e0c1 | flag10/Right → RELOAD 18; A → SEL-4 menu |
Direction branches: SETVAR var463=0; op 0x3b walk; CALL 0x084aba08; op 0x2;
CALL 0x084a9fcc; NATIVE 0x0804a869; then RELOAD.
**Answer to task Q1: no SEL goes directly to 3/12 or 3/13 except SEL-2 (+Left) and
SEL-6 (+Left) → RELOAD 12. There is no 3/13 exit from 3/14 at all.**
Attr blob **0x08307e60** (op07 @0x0807f6bc, 48×36): SEL-1 (0x0401) row 35 cols 16–31;
SEL-2 (0x0402) col 2 rows 17, 21–30; SEL-3 (0x0403) (37,24),(37,25);
SEL-6 (0x0406) (2,18),(2,19),(2,20); SEL-9 (0x0409) (37,21),(37,22),(37,23).
**No SEL-4/5/7/8 tiles in the base blob** — they are OP35-installed at entry; the live
map dump proves SEL-4 at (5–9,22),(34–36,23), SEL-7 at (10–14,22), SEL-8 at (18–22,22).

### 3/12 — loop 0x0807b5c0, SWITCH n=13 @0x0807b5e7; VAR96==4 handler 0x0807b63f
| SEL | Handler | Destination / effect |
|---|---|---|
| 1 | 0x0807b888 | **flag11/Left → RELOAD 11 (3/11)** |
| 2 | 0x0807b8b0 | flag10/Right → RELOAD 14 (3/14) |
| 3 | 0x0807b8d8 | flag11/Left → RELOAD 11; A → menu |
| 4 | 0x0807b8f2 | flag10/Right → RELOAD 14; A → menu |
| 5 | 0x0807b90c | A → menu only |
| 6–13 | menus | couple-8 quest |
Attr blob **0x082fd824** (op07 @0x0807d918) and **0x082fdaf8** (op07 @0x0807d936) —
identical SEL content, 48×36: SEL-1 (0x0401) **col 2 rows 14–30**;
SEL-2 (0x0402) col 36 rows 14–30; SEL-3 (0x0403) single cell (2,13);
SEL-4 (0x0404) single cell (36,13). (Two blobs = base + variant; SELs identical.)

### 3/11 — loop 0x08079c52, SWITCH n=12 @0x08079c83 (per f311 trace)
SEL-2/4 + hold Left (flag11 helper → stub 0x08079daa) → RELOAD 9 (3/9);
SEL-3/5 → RELOAD 12 (3/12); SEL-1,6,7,8,9,10,11,12 → word menus.
**Pin cells for SEL-2/4 are NOT pinned in this trace** (see §6); use the f311 trace
(`funland_311_exit_trace_2026-11-11.md`, 359 lines) + a live 3/11 map dump.
(The op07 blob candidate 0x082f5ea0 is only 48×29 with two 5-cell strips — not the
full 3/11 map; do not use it for tiles.)

### 3/9 — loop 0x080778e2, SWITCH n=8 @0x08077909; VAR96==4 handler 0x0807794d
| SEL | Handler | Destination / effect |
|---|---|---|
| 1 | 0x08077ba0 | flag12/Up → coaster setup (NOT an exit) |
| 2 | 0x08077c17 | **flag13/Down → RELOAD 8 (3/8)** |
| 3 | 0x08077c3f | flag10/Right → RELOAD 11 (3/11) |
| 4 | menu | — |
| 5 | 0x08077c8d | flag10/Right → RELOAD 11; A → menu |
| 6 | var149 menu | — |
| 7, 8 | menus | — |
Attr blob **0x082f3fec** (op07 @0x08078b03, 48×36): SEL-1 (0x0401) single cell (18,16);
SEL-2 (0x0402) **row 35 cols 8–30**; SEL-3 (0x0403) col 37 rows 10–30 (minus row 12);
SEL-5 (0x0405) single cell (37,12).

### 3/8 — variant loop 0x08076eb0, tile SWITCH n=6 @0x08076ede
| SEL | Handler | Destination / effect |
|---|---|---|
| 1 | 0x08076f9f | menu |
| 2 | 0x08077091 | **RELOAD 7 direct (3/7)** |
| 3 | 0x080770a0 | **RELOAD 9 direct (3/9)** |
| 4, 5, 6 | menus | — |
Attr blob **0x082ef3e8** (op07 @0x080776db, 48×48): SEL-2 = front 0xf880 row 37 (all cols);
SEL-3 = front 0xf8c0 row 46 (all cols). (Matches the live 3/8 map dump.)
Arrival carries an INVISIBLE MENU (mode=2, pc 0x08076F7F) — press B (Z) first.

### 3/7 — variant loop 0x08075a91, tile SWITCH n=11 @0x08075abf
| SEL | Handler | Destination / effect |
|---|---|---|
| 1 | 0x08075e58 | RELOAD 2 direct (see caveat below) |
| 2 | 0x08075e67 | RELOAD 8 direct |
| 3–11 | menus | — |
Attr blob **0x082aa8d4** (op07 @0x08064877, 48×42): SEL-1 = feet 0x0401
**cols 0–2 rows 10–24** (45 cells); SEL-2 = front 0xf880 row 0 cols 16–27
+ row 9 cols 8–10. (The (25,1) forward pin facing north → front (25,0) = front
SEL-2 → RELOAD 8 — this is what proves the 1-cell facing step.)
**CAVEAT — do NOT rely on a direct 3/7→3/2 RELOAD:** the SEL-1 strip is feet-encoded,
so standing on it sets VAR96=1 → the input-subtype SWITCH (loop / word-use / exit
menu), NOT the tile SWITCH. The tile SWITCH's SEL-1→RELOAD 2 target needs a FRONT
SEL-1 tile, which is absent from the base blob (possibly OP35-installed — 11 OP35
sites in the 3/7 entry, 0x08075b57–0x08075c16 — or effectively unreachable).
**Use the strip for the exit menu instead (Start → item 9 → world map, §5 step 6).**
Entry has `BR var169==2 → 0x0807689b` cutscene branch.

### 3/2 — variant loop 0x080706cc, tile SWITCH n=13 @0x080706fa
| SEL | Handler | Destination / effect |
|---|---|---|
| 1 | 0x08070aa3 | **LOAD scene 10 (world map)** — with a `BR var96==0` wait loop (see §5 note) |
| 2 | 0x08070ac7 | RELOAD 3 (3/3) |
| 3 | 0x08070ad6 | RELOAD 7 (3/7) |
| 4 | 0x08070ae5 | RELOAD 1 (3/1) |
| 5–13 | menus | SEL-9 Trash NPC, SEL-10 Scrub-E NPC, SEL-12 couple-7 var143=1 |
Attr blob **0x082db2a0** (op07 @0x08071727, 48×48) — **all front-encoded, no feet tiles**:
SEL-1 = front 0xd840 **row 37 cols 16–24**; SEL-2 = front 0xe880 row 46 cols 10–29;
SEL-3 = front 0xb8c0 col 46 rows 8–30; SEL-4 = front 0x7900 col 41 rows 8–30.
(The (46,20) forward pin facing north → front (46,17)/(46,19) = front SEL-3 → RELOAD 7.)

### 3/16 — variant loop 0x0807fee0, tile SWITCH n=5 @0x0807ff0e
SEL-1 menu; SEL-2 → 0x0808006f RELOAD 1 direct; SEL-3 → 0x08080060 RELOAD 14 direct;
SEL-4/5 menus. Start/R → exit menu 0x0807ff29 (verified CALL 0x0806f3b1).

### 3/1 — variant loop 0x0806f50b, tile SWITCH n=9 @0x0806f53e
SEL-1 menu; SEL-2 → 0x0806f79b RELOAD 2 direct; SEL-3 → 0x0806f7aa RELOAD 16 direct;
SEL-4 → 0x0806f7b9 RELOAD 17 direct; SEL-5–9 menus. Start/R → exit menu 0x0806f569.

## 4. RELOAD graph (Fun Land, confirmed by decodes + live hops)
3/1→2,16,17; 3/2→1,3,7; 3/7→2,8; 3/8→7,9; 3/9→8,10,11,12; 3/11→9,12;
3/12→11,13,14; 3/14→12,15,16,18; 3/16→1,14. 3/19/3/20 are stubs → LOAD scene 10 only.
3/2 SEL-1 → LOAD scene 10 is the only direct world-map exit in the chain.

## 5. Live recipes

### Route (A) — PRIMARY, 1 step (static inference, needs one live check)
Starting state: 3/14 free roam at (17,23), pc 0x0807DCA2.
1. **Pin (7,22)** (SEL-4 feet tile, 0x0004 block (5–9,22)) → **pin OFF** → wait ~2s.
   Expected: the 9-item exit menu opens with NO button press (mode byte 0x03001f84 == 2).
   Verify by a fresh one-shot RAM read (new filename): mode==2.
   - If instead the 4-item word menu opens → the VAR96==4 inference is wrong for this
     tile: press B to close, then use route (B) or (C). Do NOT pick anything in the word menu.
2. **Down ×8** (0.3s holds) → verify cursor_row (0x030007a1) == 8 by fresh one-shot read.
3. **2s X-hold** → item 9 → VAR96=4 → LOAD scene 10.
4. Verify arrival: scene 10, sub 3, pc 0x080CFE34 (world map). **SAVE (QS4, verify md5).**
   Then VAR108=6 one-shot + 2s X-hold → 6/12 (Wild Woods).

### Route (B) — 2 steps (all hops proven or mechanism-proven)
1. 3/14 → 3/16: pin **(24,35)** (SEL-1 strip 0x0401 row 35 cols 16–31) → pin OFF →
   hold Down (K) 2s → RELOAD 16 → 3/16. (Proven pre-2026-11-11.)
   Verify: sub=16.
2. In 3/16, stand on any feet SEL tile (e.g. the SEL-2/SEL-3 area — if no feet tile is
   handy, face any NPC) → press **Start (Enter)** → exit menu → Down ×8 →
   cursor_row=8 → 2s X → world map. Verify as in (A) step 4.

### Route (C) — on-foot fallback, 6 hops (shortcut via 3/7 exit menu)
1. **3/14 → 3/12:** pin **(2,25)** (SEL-2 strip 0x0402 col 2 rows 21–30; avoid rows 18–20,
   which are SEL-6) → pin OFF → **hold Left (J) 2s** → RELOAD 12 → 3/12 arrival (2,43).
   Verify: sub=12, pc ~0x0807B5C1.
2. **3/12 → 3/11:** pin **(2,20)** (SEL-1 strip 0x0401 col 2 rows 14–30) → pin OFF →
   **hold Left 2s** → RELOAD 11 → 3/11. Verify: sub=11, pc ~0x08079C53.
3. **3/11 → 3/9:** SEL-2/4 + hold Left (flag11 helper → RELOAD 9), per the f311 trace.
   **Pin cell NOT pinned in this trace — confirm from `funland_311_exit_trace_2026-11-11.md`
   or a live 3/11 map dump before this hop.** Verify: sub=9, pc ~0x080778E3.
4. **3/9 → 3/8:** pin **(19,35)** (SEL-2 strip 0x0402 row 35 cols 8–30) → pin OFF →
   **hold Down (K) 2s** → RELOAD 8 → 3/8. Verify: sub=8. (On 3/8 arrival an invisible
   menu is open — press B first.)
5. **3/8 → 3/7:** pin **(25,36)** (plain feet; row 36 is inert 0xd000) → pin OFF →
   **short Down tap (0.3s, turn south only, do NOT step)** → front (25,37) = front
   SEL-2 → tile SWITCH → RELOAD 7 → 3/7. Verify: sub=7.
   (Mirrors the confirmed 3/8→3/9: pin (25,45) + Down tap → front (25,46) SEL-3 → RELOAD 9.)
6. **3/7 → world map (exit-menu shortcut — do NOT go to 3/2):** pin **(1,17)**
   (SEL-1 feet strip 0x0401 cols 0–2 rows 10–24) → pin OFF → press **Start (Enter)** →
   exit menu opens → **Down ×8 → cursor_row=8 → 2s X** → LOAD scene 10.
   Verify: scene 10, sub 3, pc 0x080CFE34. **SAVE (QS4, verify md5).**
   (The 3/7 Start/R target 0x08075af2 = CALL 0x0806f3b1, and its VAR96=4 target
   0x08075b27 = LOAD scene 10 — both verified.)

### Route (D) — alternative, 4 hops (less pinned; only if (A)–(C) fail)
3/14 → 3/16 (SEL-1 + Down, as in (B)) → 3/1 (3/16 SEL-2 direct RELOAD 1) →
3/2 (3/1 SEL-2 direct RELOAD 2) → world map (3/2 front SEL-1 row 37: pin (20,36) →
pin OFF → short Down tap to face south → front (20,37) = front SEL-1 → LOAD scene 10).
Note: the 3/2 SEL-1 handler (0x08070aa3) has a `BR var96==0` wait loop before the LOAD;
if the LOAD stalls after facing the tile, tap Down once to step onto row 37.
The 3/16→3/1 and 3/1→3/2 front tiles are not pinned in this trace (3/16/3/1 blobs
not dumped) — confirm by live map dump if this route is used.

## 6. Open items / caveats for the live run
- **Route (A) VAR96==4 inference (the one live check that matters):** the mechanism is
  proven in structure (3/14 loop BR var96==4 → 0x0807dd10 CALL 0x0806f3b1; SEL-4 SWITCH
  handler unreachable via feet), and the SEL-4 tiles are proven present in the live map
  (dump_live_map314), but the auto-opening of the exit menu from a SEL-4 tile has not
  been observed live. If it fails, routes (B)/(C) do not depend on it.
- **3/11→3/9 pin cell:** not pinned here; take it from the f311 trace or a live 3/11 dump.
- **3/7 direct RELOAD 2:** do not rely on it (see §3 3/7 caveat). The exit-menu shortcut
  replaces it.
- **3/2 front SEL-1 wait loop:** the LOAD follows the handler's `BR var96==0` loop; allow
  a few seconds, then step south once if stalled.
- **Direction-flag gotcha (proven):** in standard rooms the exit fires only while the
  CORRECT direction is held (flag11=Left for 3/14→3/12 and 3/12→3/11; flag13=Down for
  3/9→3/8). A parked pc at 0x084aa5fa means "re-hold the right direction", not a soft-lock.
  Never press X while a direction helper is waiting (X = flag6 = menu branch).
- **Menu rule:** menu picks use ORIGINAL one-based positions; cursor_row (0x030007a1) is
  0-based over displayed rows; verify cursor by fresh one-shot RAM read (new filename
  per read) before selecting. The exit menu has 9 items; item 9 = cursor_row 8.
- **Pin rule:** pin OFF before any X/Start press (pin-on blocks A-press dispatch);
  after pin-off dir stays north (1) — turn with a short tap. The 0.3s Down tap turns
  without stepping (proven in 3/8).

## 7. Corrections to prior findings (recorded here so they are not re-derived)
- **OP06 ≠ attr blob.** The frt_h note ("3/14 blob 0x083015a8 via OP06 @0x0807dd7e") is
  WRONG: 0x083015a8 (and the other first-OP06 blobs 0x082f91d8, 0x082e843c, 0x082d6f34)
  are visual tilemaps — decoding them as attr maps yields flip-bit noise (SEL 0–63,
  hundreds of scattered cells). **OP06 loads visual tilemaps; op 0x07 loads the SEL
  attr blobs.** The real 3/14 attr blob is **0x08307e60** (op07 @0x0807f6bc). The
  g11_lib `decode()` bug (raw GBA addresses instead of file offsets for ops
  0x06/0x35/0x41/0x45) is real and was worked around with BASE subtraction.
- **0x082db2a0 is 3/2's blob, not 3/17's.** The 0xd840 row-37 front SEL-1 strip is a
  pattern shared by 3/2's world-map exit and 3/17's exit, not unique to 3/17. 0x082db2a0
  matches 3/2 on two independent fingerprints (front SEL-3 at (46,17)/(46,19) =
  the forward pin's facing cells; front SEL-1 row 37 = the LOAD-10 exit).
- **The 3/12 / 3/7 / 3/2 "OP06 blob" addresses from frt_h are tilemaps, not attr maps.**
  Correct attr blobs (all via op07, found by ROM-wide scan): 3/12 **0x082fd824** /
  **0x082fdaf8**; 3/7 **0x082aa8d4**; 3/2 **0x082db2a0**; 3/9 **0x082f3fec** (already known);
  3/8 **0x082ef3e8**; 3/14 **0x08307e60**.
- **Variant tile SWITCH facing step is 1 cell** (not 3). The 3-cell step belongs to the
  Boo rooms' tile-B AUTO sampler, a different mechanism.
- **3/14 SEL-4/5/7/8 tiles are not in the base attr blob** (OP35-installed at entry).
  The live map dump is the authority for their presence, not the blob.
- **3/2 has no feet SEL tiles at all** (all four exits are front-encoded). The exit menu
  is therefore not directly available in 3/2 (no VAR96!=0 without facing an NPC) —
  use the front SEL-1 tile (row 37) for the world-map exit.

## 8. Probe index (scripts in ~/workspace/hamtaro, outputs in /tmp)
- frt_a: 3/14 loop/SWITCH, var96==4 handler, SEL-1/2/3 direction branches, SEL-4/5/7 menus.
- frt_b: 3/12 loop/SWITCH, SEL-1/2 direction branches.
- frt_c: 3/9 loop/SWITCH (SEL-1 coaster, SEL-2/3 direction branches).
- frt_d: 3/8 variant loop/tile SWITCH; 3/7 variant loop/tile SWITCH + entry cutscene branch.
- frt_e: 3/2 variant loop/tile SWITCH; SEL-1 handler (LOAD 10 + wait loop).
- frt_f: 3/16 + 3/1 variant loops; Start/R targets.
- frt_g: 3/14 SEL-4/5/7 word-menu targets (word-use CALLs, no LOAD).
- frt_h: OP06 operand layout (u32 at +1); OP06 sites per room (later corrected: tilemaps).
- frt_i: exit-menu SWITCH n=9 targets (item→VAR96); blob dumps (3/12, 3/9, 3/7, 3/2 first-OP06);
  3/8 OP06 hunt.
- frt_j: op 0x07 sites per room entry region (only 3/9 found there).
- frt_k: alternate OP06 blobs (small / noise — not attr layers).
- frt_l: clean-window scan of first-OP06 blobs (no clean attr window — proves they are tilemaps).
- frt_m: ROM-wide op 0x07 scan (154 sites; attr-blob candidates by size + SEL≤13).
- frt_n: fingerprint test of Fun Land op07 blobs (3/14 blob identified: 0x08307e60;
  3/12 blobs identified: 0x082fd824/0x082fdaf8).
- frt_o: ROM-wide fingerprint scan (3/2 blobs 0x08326ed8/0x08332ef8 found by feet fingerprint —
  later shown to be other rooms); full dumps of 3/12, 3/14, 3/2-candidate, 3/7-candidate blobs.
- frt_p: full dumps of 0x08326ed8/0x08332ef8; 3/2 SEL-1 + 3/7 SEL-1/SEL-2 handlers;
  OP35 sites in 3/7, 3/2, 3/14 entries.
- frt_q: ROM-wide FRONT-tile fingerprint scan (3/2 blob 0x082db2a0 + 3/7 blob 0x082aa8d4 found).
- frt_r: full dumps of 0x082db2a0 (3/2) and 0x082aa8d4 (3/7).
- frt_s: variant main loops (3/7, 3/2, 3/8) — exact OP41/BR/tile-SWITCH/input-SWITCH structure.
- frt_t: Start/R targets in all five variant rooms (all CALL 0x0806f3b1); 3/11 blob candidate.
- Inline: exit-menu VAR96=4 targets in 3/7, 3/8, 3/2 (all LOAD scene 10) + 3/7 VAR96=1 (LOAD scene 3).
