# Sesam-E Lesson Site — Static Trace (2026-11-07)

**Word 47, Sesam-E → flag 117.** Lesson site is **CONFIRMED real, reachable, and in Sunny Peak 2/7**,
driven by a `var107` state machine that spans 2/7 → 2/18 → 2/7. No flag injection needed;
the word is learned in-game through a short multi-room quest chain.

Static only — no emulator, no live state touched. All addresses are ROM (0x080xxxxx).

## 1. The lesson fragment (CONFIRMED)

**Fragment entry 0x0805e741.** Full decode:

| Addr | Op |
|---|---|
| 0x0805e741 | `BRFLAG flag117 sense=1 -> 0x0805e782` (skip if Sesam-E already learned) |
| 0x0805e74a | `CALL 0x0804adf7` |
| 0x0805e74e | `FLAG233=1` |
| **0x0805e752** | **`SETVAR var118=47`** (bytes `2d 76 00 2f`) |
| 0x0805e756 | op 0x0b ×2, op 0x3b |
| 0x0805e75d | `CALL 0x080d01c4` (learning script → sets flag 117, see §5) |
| 0x0805e762 | `CALL 0x0805dc7b` (room re-init) |
| 0x0805e767 | `CALL 0x0804ae46` |
| 0x0805e76c | `SETVAR var9=47` |
| 0x0805e770 | `CALL 0x0804b1c32` |
| 0x0805e775 | `TEXT ptr 0x0846c67d` (generic lesson text, shared with words 5/6) |
| 0x0805e77d | op 0x19 |
| 0x0805e782 | `RET` |

Sole u32 reference to 0x0805e741 is at 0x0805e10f = a **CALL at 0x0805e10e** inside the cutscene
below. The 0x0804db2f pattern match is a **FALSE POSITIVE** inside the teach-word data table
at 0x0804da66 — do NOT treat it as a lesson site. (Same false-positive pattern as Snorklie's
0x0804dba5 entry.)

## 2. The cutscene that calls the lesson

**Cutscene 0x0805e057** (entered via `BR var107==4 -> 0x0805e057` at 0x0805e04c):

- `SETWORDVAR var34=72, var35=80, var36=112, var37=80` (position the speakers)
- `SETVAR var225=1, var226=1`
- CALLs to 0x0804acb3c, 0x0805e6c0/6cc/6d8/6e4, 0x0805e59b, op 0x10 ×2,
  CALLs 0x0805e6f3/6ff/70b, op 0x10, CALLs 0x0805e717/723, op 0x10 ×2, op 0x44 ×2,
  op 0x02 (WAIT), op 0x10 ×2, op 0x44 ×2, CALL 0x0805e732, CALL 0x0805e61b, op 0x10,
  op 0x02 (WAIT)
- **`SETVAR var107=5`** (0x0805e10a), then **`CALL 0x0805e741`** (the lesson), `RET`.

The subroutines 0x0805e6c0–0x0805e732 are short dialogue fragments, one per speaker
(four distinct text-presentation CALLs: 0x0804b6817, 0x0804b638f, 0x0804b81ac, 0x0804b822d),
with TEXTs at 0x0847410e, 0x0847411d, 0x0847412d, 0x08474189, 0x0847419c, 0x084741bd,
0x084741f8, 0x0847422f, 0x0847425d, 0x08474265. **This is a dialogue cutscene between
hamsters, ending in the Sesam-E lesson** — not a standalone NPC lesson.

## 3. The room: Sunny Peak 2/7 (CONFIRMED)

- Scene-2 table base **0x08466a00** (pointer array at 0x08466944). 2/7 = idx 7 → **entry 0x0805db90**.
  Anchors: 2/5 entry 0x0805b8c0 at idx 5 (known), 2/17 Putput entry 0x08067e20 at idx 17 (known).
- Main loop 0x0805db90: `CALL 0x0805dc47` → `CALL 0x0805dc7f` (setup) → `CALL 0x0805e04c`
  (var107 dispatcher) → OP05 → PLAYERLOOP → OP41 selector→VAR96 →
  `BR var96==4 -> 0x0805dc0b` → `BR var96==2 -> 0x0805de74` → `BR var96==3 -> 0x0805de5a` →
  `SWITCH n=8 [0x0805deb4, 0x0805def9, 0x0805df4c, 0x0805df86, 0x0805dfac, 0x0805dfd2, 0x0805dffc, 0x0805e026]`
  → NATIVE 0x0804988d → BRFLAG flag9/8/6 → JMP 0x0805db9f.
- **2/7 has NO NPC records** (RECORDS at 0x0805ddf4 and 0x0805de0b both recl_src=0).
  All SELs are tile-based.
- Attr map: op 0x07 at 0x0805eb31, LZ77 src **0x08291808** → dst 0x0201e2d0;
  2496 bytes = **26 rows × 48 cols**. Overlays (OP35, LZ77-decompress first):
  A src 0x08291954 (rows 8–14, var107 4–5, flag710=0), B src 0x082919c4 (var107 4–5,
  flag710=1, adds sel-1 at (10,14)), C src 0x08291a34 (rows 19–22, var124=1, adds sel-8).

### 2/7 attr map (base, ACTION = feet Tile A low 6 bits ≠ 0 on A-press; AUTO = bit 10)

| SEL | Tiles (row, col) | Trigger |
|---|---|---|
| 2 | (24,23) | AUTO |
| 3 | col 2 rows 9–20, 22 | AUTO (west exit strip) |
| 4 | row 11 cols 4–8, 20–25 | ACTION (exit/destination menu) |
| **5** | **(11,9), (11,19), row 13 cols 12–16** | **ACTION — var107 1→2 (see §4)** |
| 6 | rows 13–17 cols 21–27 | ACTION (menu [1,2,3,4,10]) |
| 7 | row 11 cols 12–16 (overlay A/B, var107 4–5) | ACTION (menu [1,2,3,4,47] — Sesam-E USE) |
| 8 | row 19 cols 26–29, (20,24), (21,24), (22,24) (overlay C, var124=1) | ACTION (menu [1,2,3,4]) |
| 1 | (10,14) (overlay B only, var107 4–5 + flag710=1) | ACTION |

### 2/7 exits (RELOAD census: 2/7 → 4, 6, 8)

| SEL | Gate | Destination |
|---|---|---|
| 1 | flag12=1 → fragment 0x0805dece | RELOAD 8 → 2/8 |
| 2 | flag13=1 → fragment 0x0805df13 | RELOAD 6 → 2/6 |
| 3 | flag11=1 → fragment 0x0805df66 | RELOAD 4 → 2/4 |
| 4 | (none — destination menu) | Fast travel: 2/1, 2/4, 2/8, 2/10, 2/12, 2/14, or world map (LOAD scene 10) |

Flags 11/12/13 gate the three walking exits. They are early Sunny Peak progression flags
and are expected to be set in this save (all areas unlocked); **verify live** — if flag13=0,
use the SEL-4 menu fallback in §6.

## 4. The var107 state machine (drives the lesson)

SETVAR var107 sites: =1 at 0x0805dc64, =4 at 0x0805dc6d, =5 at 0x0805e10a (cutscene),
=2 at 0x0805e132, =3 at 0x0806992e. **VAR107 RAM = 0x02003990+107 = 0x020039FB.**

| Step | Transition | Where / how |
|---|---|---|
| 0→1 | First 2/7 entry | Entry setup 0x0805dc47: `BR var107==0 -> 0x0805dc64` (sets 1). Automatic. |
| **1→2** | **2/7 SEL-5 + Hamha** | SEL-5 handler 0x0805dfac → menu [1,2,3,4] → **item 1 (Hamha)** → fragment 0x0805e11e: `SETVAR var107=2` (0x0805e132). |
| **2→3** | **2/18 SEL-10 + Yep** | 2/18 SEL-10 handler 0x08069796 → menu [7,8] (Yep/No) → **item 1 (Yep)** → fragment 0x0806990b: `SETVAR var107=3` (0x0806992e). |
| 3→4 | Re-enter 2/7 | Entry setup 0x0805dc47: `BR var107==3 -> 0x0805dc6d` (sets 4). Automatic. |
| **4→5 + LESSON** | **Cutscene on 2/7 entry** | Dispatcher 0x0805e04c: `BR var107==4 -> 0x0805e057` → cutscene → var107=5 → CALL 0x0805e741 → **Sesam-E learned, FLAG117=1**. |

### 2/18 (the middle room)

- Entry **0x08069460**. Main loop 0x0806947e. SWITCH n=13; SEL 10 → target[9] = 0x08069796.
- **SEL-10 tiles are AUTO (Tile B bit 10 set): col 36, rows 6, 7, 9, 10, 11, 12, 13**
  (attr blob 0x082bdbbc, 37 rows × 48 cols). Walk onto col 36 in that row range — no
  A-press needed (confirm live; if it does not fire, try an A-press while standing on it).
- SEL-10 handler 0x08069796: gated on flag163 (BRFLAG flag163 sense=0 → skip);
  dialogue TEXTs 0x08477f22 / 0x08477f4a / 0x08477f95 / 0x08477fde / 0x08477ffa, then
  `MENU count=2 items=[7,8]` (Yep/No, table 0x084aab2a) → SWITCH [0x0806984b, 0x08069946].
  Item 1 (Yep) → 0x0806984b → var107=3 tail at 0x0806990b.
- 2/18 reclist at **0x080e2610**: ent 19 sel 9, ent 32 sel 12, ent 33 sel 13 (circle triggers);
  sel=0 rect records are blocking, not interaction. SEL 10 is a **tile**, not an NPC.
- 2/18 exits (RELOAD census): → 17, 19.

### Sunny Peak room graph (RELOAD census, for routing)

2/1→11 · 2/2→3,20 · 2/3→2,4 · 2/4→3,5,7 · 2/5→4 · 2/6→2,7,19 · 2/7→4,6,8 ·
2/8→7,9 · 2/9→8,10,12 · 2/10→9 · 2/11→1,17,20 · 2/12→9,13 · 2/13→12,14,16 ·
2/14→13,15,20 · 2/15→14 · 2/16→8,23 · 2/17→11,18 · 2/18→17,19 · 2/19→6,18 ·
2/20→2,11 · 2/23→16,24.

## 5. Flag 117 confirmation

- **Flag = word + 0x46** (Ham_ApplyPendingLearnedWord 0x0803369c). Confirmed by the lesson
  fragments' own BRFLAG gates (word 5→flag75 at 0x08058f19, word 6→flag76 at 0x08058ed4,
  word 47→flag117 at 0x0805e741).
- **Flag 117: byte 0x03002170 + (117>>3) = 0x03002170 + 14 = 0x0300217E, mask 1<<(117&7) = 1<<5 = 0x20.**
- Learning script 0x080d01c4 (called from the lesson): `BR var118==255 -> ...` →
  `BR var118>=1 -> ...` → CALL 0x0804aa0a0 → FLAG8=1 → NATIVE 0x0803396d →
  op 0x18 → NATIVE 0x08033a05 → FLAG274=0 → FLAG234=1 → FLAG8=0 → RET.
  (0x0803369c itself is native Thumb code; the flag set is via the learn routine.)
- Word name table at **0x0846a188** confirms word 47 = "Sesam-E". Words 7 (Yep) and 8 (No)
  have NO real lesson sites (only the 0x0804da table entries) — they are the game's yes/no
  responses, available from the start; the 2/18 menu [7,8] is a Yep/No choice.

## 6. Route from Spat Tower 7/1 (live-execution checklist)

Current state: game in 7/1 free roam (checkpoint `spat-71-entrance-2026-11-07.State`,
md5 92746f95). Sesam-E NOT learned (flag 117 = 0).

**Pre-flight RAM reads** (before leaving 7/1): VAR107 (0x020039FB) — if already ≥1 the chain
is partway advanced (skip the corresponding steps); FLAG117 (0x0300217E mask 0x20) must read 0.

1. **7/1 → world map.** SEL=1 → LOAD scene 10 (0x080c7782). (Known: 7/1 SEL=1 → world map.)
2. **World map → Sunny Peak.** Cursor 2 (Sunny Peak). ~2.0s A-press to select.
   Sunny entry shows a 6-item destination menu [138–143]: item 1→2/1, 2→2/4, **3→2/8**,
   4→2/10, 5→2/12, 6→2/14. **Pick item 3 → RELOAD 8 (2/8).**
3. **2/8 → 2/7.** 2/8 is 30 cols × 38 rows (attr blob 0x08295eb8 via OP35 0x0805f6a8).
   **SEL-6 is Tile B (facing): row 37, cols 6–12** → RELOAD 7. Stand on **row 36, cols 6–12,
   facing SOUTH**, wait (AUTO-tile rule: Hamtaro stopped, ~24 WAIT frames ≈ 60s at throttled
   rate, no buttons). Verify SEL=6 on the overlay before/while waiting.
   (2/8 SEL-5, row 12 cols 18–24 facing, goes to 2/9 — do NOT use.)
4. **2/7 entry.** On entry var107 0→1 (automatic). Confirm VAR107=1. Save a checkpoint
   (`sesame-27-var107-1`) — this is the chain anchor.
5. **2/7: var107 1→2.** Stand on a SEL-5 tile — **best: row 13, cols 12–16** (5-tile strip;
   alternates (11,9), (11,19)) — A-press → 4-item word menu [1,2,3,4] → **item 1 (Hamha)**.
   Confirm VAR107=2. (If an NPC sprite occupies the tile, use an alternate.)
   Note: SEL-5 is ACTION (feet Tile A), so stand ON the tile and press A.
6. **2/7 → 2/6.** SEL-2 AUTO tile at **(24,23)** → RELOAD 6. Requires **flag13=1**;
   verify flags 11/12/13 before relying on this. (If flag13=0, use the SEL-4 menu fallback:
   SEL-4 tile (row 11) → 9-item destination menu → item 1 (2/1) → 2/1→2/11→2/17→2/18.)
7. **2/6 → 2/19.** RELOAD 19 at 0x0805d073 (handler from 0x0805d025). Exact exit tile not
   pinned statically — confirm via the overlay SEL read (see OPEN items).
8. **2/19 → 2/18.** RELOAD 18 (sites 0x0806a55b / 0x0806a8cf / 0x0806ab4f). Exact exit tile
   not pinned statically — confirm via the overlay SEL read.
9. **2/18: var107 2→3.** Walk onto **col 36, rows 6, 7, 9–13** (AUTO) → Yep/No menu [7,8] →
   **item 1 (Yep)** → var107=3 cutscene. Confirm VAR107=3. Save a checkpoint
   (`sesame-218-var107-3`).
10. **2/18 → 2/7 (return).** Shortest: 2/18→2/19 (RELOAD 19) → 2/19→2/6 (RELOAD 6, sites
    0x0806a596 / 0x0806a64d) → 2/6→2/7 (RELOAD 7). Fallback: 2/18→2/17→2/11→2/1→SEL-4
    menu→2/8→SEL-6→2/7.
11. **2/7 re-entry.** Entry sets var107 3→4; the dispatcher fires the cutscene
    (0x0805e057) → var107=5 → lesson 0x0805e741 → **FLAG117 flips to 1**.
    Confirm: FLAG117 byte 0x0300217E mask 0x20 = 1. Save a checkpoint
    (`sesame-learned-2026-11-07.State`) and update current_state.txt.
12. **Return to 7/1** for the FLAG422 chain: 2/7 SEL-4 menu → item 9 (world map) →
    world map cursor 7 (Spat Tower) → 7/1. The SEL=4 menu's Sesam-E event can then fire.

### Live input notes (from AGENTS.md, 2026-11-07)

- Emulator runs ~1fps after restarts (Lua frameadvance + throttling): button presses need
  LONG holds (3.0s for A to open/select; 0.5s for a single menu step, borderline).
  Verify every input with a screenshot/pc read.
- BizHawk hotkeys were unbound 2026-11-07 (Tab fast-forward, I quick-save, X/Z RA confirm/cancel
  conflicted with Tab+letter bindings). If input timing goes weird or spurious "Saved state"
  messages appear, re-check config.ini HotkeyBindings.
- Console interaction PAUSES the emulator (press Pause once to resume) and often BOUNCES the
  game to another scene — reload the checkpoint via the File menu after.
- The Lua Console overlapping the game window hides the right-side menu — move it away
  (xdotool windowmove) before reading a menu.

## 7. OPEN items (with the live probe that would settle each)

1. **var107's current value in this save.** If the save has entered 2/7 before, var107 may
   already be 1, 2, or 3. Probe: read VAR107 (0x020039FB) in 7/1 before starting; skip
   completed steps accordingly.
2. **Flags 11/12/13 (2/7 exit gates).** Expected 1 but not verified live. Probe: read flag
   bytes (flag 11: 0x03002171 mask 0x08; flag 12: 0x03002171 mask 0x10; flag 13: 0x03002171
   mask 0x20) in 7/1. If flag13=0, use the SEL-4 menu fallback (step 6).
3. **2/8 SEL-6 trigger mode.** Statically Tile B (facing) at row 37 cols 6–12; the facing
   lookahead rule (down +1 row) says stand on row 36 facing south. Probe: stand at (36, 9)
   facing south, watch the overlay SEL read 6, then wait for RELOAD 7. If it does not fire,
   try standing ON row 37 or facing from row 38.
4. **Best 2/7 SEL-5 tile.** Three candidates: (11,9), (11,19), row 13 cols 12–16. An NPC
   sprite may occupy one. Probe: pin (13,14) (center of the row-13 strip) first; confirm
   SEL=5 on the overlay, then A-press. Fall back to (11,9) / (11,19).
5. **Exact exit tiles on the 2/6 / 2/19 legs** (2/6→2/19, 2/19→2/18, 2/19→2/6, 2/6→2/7).
   Room graph (RELOAD targets) is confirmed; only the tile coordinates need live pinning.
   Probe: in each room, walk the edges and watch the overlay SEL read; the exit tiles are
   the ones whose SEL matches the room's SWITCH target for that RELOAD.
6. **2/18 SEL-10 trigger mode.** Statically AUTO (bit 10). Probe: walk onto col 36 (rows 6–7
   or 9–13) and confirm the Yep/No menu opens without an A-press. If it does not fire,
   A-press while standing on the tile.
7. **2/7 entry spawn from 2/8.** The SEL-6 handler sets var34=56, var35=264 (spawn coords),
   but the 26-row attr parse makes row 33 look off-map. Probe: note the overlay CELL on
   2/7 entry from 2/8 and record the actual spawn cell.
8. **flag710 / var124 states.** They gate the sel-1 (overlay B) and sel-8 (overlay C) tiles
   in 2/7 — not needed for the Sesam-E path itself, but the overlay may show sel-1/sel-8
   tiles that do not belong to this chain. Probe: read flag710 / var124 if a sel-1 or sel-8
   tile appears unexpectedly.
9. **Cutscene TEXT contents.** The dialogue TEXTs (0x0847410e–0x08474265) were not decoded
   to English. Not needed for execution; decode only if the cutscene's content matters for
   the report.

## 8. What this does NOT do

- This trace does **not** propose flag injection as a substitute for learning Sesam-E.
  The word is learned in-game via the chain above.
- The 0x0804db2f site is a data-table false positive, not a lesson site. There are only two
  SETVAR var118=47 sites ROM-wide; 0x0805e752 is the real one.
- Sesam-E is required for the 7/1 FLAG422 chain (SEL=4 menu event). Learning it here
  unblocks that event; the FLAG422 events themselves (Lookie, Heyhoo, Sesam-E, Stickie)
  still need to be fired in 7/1 afterwards.
