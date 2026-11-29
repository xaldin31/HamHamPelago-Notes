# Exit menu trigger — static trace (2026-11-07)

Static only. No emulator, live state, repo, or ROM touched. Method: hamtools
events walker (`g11_lib.py`: `events.walk`, `command_roots`, `dfs`, `linear`,
`decode`) + Capstone Thumb disassembly + raw-byte census, same method as
`lesson613_2026-11-06.md`, `hamscope_trigger_2026-11-07.md`,
`flag390_entry_2026-11-06.md`, `tadah_flag173_2026-11-06.md`,
`snorklie_lesson_2026-11-07.md`, `tuggie_lesson_2026-11-07.md`.
Probes: `exitmenu_a.py` … `exitmenu_m.py` in `~/workspace/hamtaro/`.
Base ROM: `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`.
Builds directly on `var96_writer_report.md` (2026-11-05) and
`wild_614_routes_2026-11-06.md` §3.2 / `wild_68_routes_2026-11-06.md` §2.

## Verdict (TL;DR)

**The Wild Woods exit menu (`0x080b1ea2`, 9-item) is dead code in the vanilla
ROM. There is no natural trigger for it, and no script, tile, NPC, word, or
button can open it.** Every room's dispatch reaches the menu only when the
per-frame input-subtype cell `[0x03002c40]` equals 4 — and no code in the ROM
writes 4 to that cell (whole-ROM literal census: only 0, 1, 2, 3 are ever
written). Per-frame Lua forcing of VAR96=4 / `[0x03002c40]`=4 cannot work
either: the Family B dispatch reads `[0x03002c40]` **directly** (op `0x28`),
and the Family A dispatch reads VAR96 immediately after OP41 copies
`[0x03002c40]` into it — the forced value is overwritten (or never read)
before the branch is evaluated. **Do not spend any more live time on the
exit menu.**

**The way out of 6/14 to Sandy Bay is the room graph, not the menu:**
6/14 SEL=2 → 6/18 → 6/19 SEL=2 → 6/17 → **SEL=12 → Bluhoo menu → item 5
Bluhoo → Yep → FLAG690=1, VAR15=5, LOAD scene 2 (Sunny Peak 2/5)** →
walk Sunny to 2/8 → **sel-7 menu → item 4 Digdig → LOAD scene 10 (world
map)** → cursor 4 → Sandy Bay 4/1 → the tuggie/snorklie route. The Bluhoo
chain and the 2/8 Digdig hole are both verified below; the Sunny 2/5→2/8
leg and the Sandy 4/1→4/13 hops still need live trigger-tile confirmation.

## 1. The exit-menu routine 0x080b1ea2 (verified)

- `0x080b1ea2`: CALL `0x084a9ee0` (menu-open prep).
- `0x080b1ea7`: MENU count=9, items=[162, 163, 164, 165, 166, 167, 95, 96,
  103] (text IDs: six room names, then Boutique, cancel, world map),
  items@`0x080b1d9c`, pred@`0x084aab54`.
- `0x080b1eb1`: SWITCH n=9 → `0x080b1edc` … `0x080b1f1c`. Fall-through
  (cancel, SEL=0): SETVAR var96=0, RET.
- Item handlers (each SETVAR + RET):
  - item 1 → var15=12, var96=1 (6/12)
  - item 2 → var15=1, var96=1 (6/1)
  - item 3 → var15=5, var96=1 (6/5)
  - item 4 → var15=9, var96=1 (6/9)
  - item 5 → var15=14, var96=1 (6/14)
  - item 6 → var15=15, var96=1 (6/15)
  - item 7 → var96=2 (Boutique Ham)
  - item 8 → var96=3 (cancel)
  - item 9 → var96=4 (world map)
- After RET, the calling room runs `SEL=VAR96` → SWITCH n=4 (verified in
  6/14, 6/17, 6/18, 6/19):
  - VAR96=1 → CALL `0x080b1f24`, LOAD scene 6 (back to the 6/0 router,
    carrying VAR15 as the destination)
  - VAR96=2 → CALL `0x0804e2fc` (Boutique Ham)
  - VAR96=3 → JMP back to loop (cancel)
  - VAR96=4 → CALL `0x080b1f24`, LOAD scene 10 (world map)

This matches `wild_614_routes_2026-11-06.md` §3.2 exactly. The routine
itself is correctly decoded; it is simply unreachable.

## 2. All callers of 0x080b1ea2 (deliverable 1, part 1)

Census of every op `0x1e` CALL with target `0x080b1ea2` in the whole walked
command set: **exactly 18 sites**, identical to the `wild_614_routes` list:

| Room | CALL site |
|---|---|
| 6/1 | `0x080b220a` |
| 6/2 | `0x080b290d` |
| 6/4 | `0x080b38aa` |
| 6/5 | `0x080b40bd` |
| 6/6 | `0x080b4cc5` |
| 6/7 | `0x080b6b7c` |
| 6/8 | `0x080b86e4` |
| 6/9 | `0x080b92e4` |
| 6/10 | `0x080bbe32` |
| 6/11 | `0x080bc8fa` |
| 6/12 | `0x080bd480` |
| 6/13 | `0x080be9ac` |
| 6/14 | `0x080c0098` |
| 6/15 | `0x080c1498` |
| 6/16 | `0x080c23c4` |
| 6/17 | `0x080c2c70` |
| 6/18 | `0x080c41b2` |
| 6/19 | `0x080c5ce7` |

No SWITCH in the ROM has `0x080b1ea2` as a direct target (the SWITCH n=5
targets are the small dispatch stubs, and the CALL sits inside the SEL=4
stub). **No word handler, NPC handler, cutscene, or other script CALLs
`0x080b1ea2`.** Every call site sits in a room's VAR96 dispatch, reached
only when the dispatch selector equals 4. (For comparison, the Sunny
destination menu `0x08057191` has 21 CALL sites, all in 2.x room
dispatches — also all dead, per `var96_writer_report.md` §2.4.)

## 3. The 6/14 dispatch (deliverable 3) — Family B, verified command by command

6/14 entry `0x080c02e3` → setup → main loop at `0x080c0036`:

```
0x080c0036: OP05
0x080c0037: PLAYERLOOP
0x080c0038: OP41  (VAR96 = byte at [0x03002c40])
0x080c0040: BR var96==0 -> 0x080c0065   (tile SWITCH n=11)
0x080c004a: op 0x28  (SEL = byte at [0x03002c40])
0x080c004f: SWITCH n=5 -> [0x080c0036, 0x080c03db, 0x080c03b1, 0x080c0098, 0x080c0036]
0x080c0065: SWITCH n=11 (tile/NPC dispatch)
0x080c0098: CALL 0x080b1ea2              (exit menu — SWITCH target[3], SEL=4)
0x080c009d: SEL=VAR96
0x080c00a0: SWITCH n=4 -> [0x080c00b7, 0x080c00be, 0x080c00c8, 0x080c00cd]
0x080c00b7: CALL 0x080b1f24, LOAD scene 6
0x080c00be: CALL 0x0804e2fc (Boutique), JMP loop
0x080c00c8: JMP loop (cancel)
0x080c00cd: CALL 0x080b1f24, LOAD scene 10 (world map)
```

Raw-byte confirmation (this trace, not inherited):
- op `0x28` at `0x080c004a`: bytes `28 40 2c 00 03` — the pointer operand is
  `0x03002c40`. The SWITCH n=5 is indexed by the cell `[0x03002c40]`
  **directly**, not by VAR96.
- OP41 at `0x080c0038`: bytes `41 01 60 00 40 2c 00 03` — copies
  `[0x03002c40]` into VAR96 (var 0x60 = 96).

The SWITCH is 1-based (`Event_CmdSwitch` `0x080029fc`: target =
table[selector−1]; selector 0 falls through): SEL=1 → loop, SEL=2 → award
(`0x080c03db`, CALL `0x080d0fb0`), SEL=3 → learn (`0x080c03b1`, CALL
`0x080d01c4`), **SEL=4 → exit menu** (`0x080c0098`), SEL=5 → loop.
There is **no 6/14-specific path** (NPC, tile, word, cutscene) that sets
VAR96=4 or `[0x03002c40]`=4 — and even a SETVAR var96=4 would be
irrelevant here, because the SWITCH reads the cell `[0x03002c40]`
directly, bypassing VAR96 entirely.

## 4. Family A rooms — the same wall, one step earlier

Family A (6/1, 6/2, 6/4, 6/5, 6/6, 6/9, 6/10) uses an explicit BR chain
instead of the SWITCH n=5. Verified in 6/6:

```
0x080b4c62: PLAYERLOOP
0x080b4c63: OP41  (VAR96 = [0x03002c40])
0x080b4c6b: BR var96==4 -> 0x080b4cc5   (CALL 0x080b1ea2)
0x080b4c75: BR var96==2 -> 0x080b4e56   (award)
0x080b4c7f: BR var96==3 -> 0x080b4e43   (learn)
0x080b4c89: SWITCH n=6 (tile dispatch)
```

The BR reads VAR96 immediately after OP41 copies `[0x03002c40]` into it
in the same loop iteration. A SETVAR var96=4 anywhere else is overwritten
by OP41 before the BR is evaluated. So Family A is dead for the same
reason as Family B: the value tested is `[0x03002c40]`, and 4 is never
written there.

Whole-ROM census of op `0x30` BR var96==4 (this trace): the sites are all
in 2.x/3.x/4.x/5.x/7.x room loops (the same BR-chain shape); every one
sits immediately after an OP41 in its room's loop. There is no BR
var96==4 anywhere that is not preceded by OP41 in the same iteration.

## 5. Why [0x03002c40]==4 never happens (deliverable 2)

This is the `var96_writer_report.md` result, re-verified at the points
this trace depends on (the census itself is not re-run; its method and
conclusion are adopted and its key claims re-checked):

- **Whole-ROM literal census** (191 occurrences of the u32 `0x03002c40`):
  118 are op `0x41` read sources, 65 are op `0x28` read sources, 7 are
  native literal-pool entries. The 7 native sites write only **0**
  (per-frame clear, `0x080062d8` / `0x0800631c`), **1** (B newly pressed,
  `0x0800682c`), **2** (Select/L newly pressed, `0x08006868`), **3**
  (Start/R newly pressed, `0x08006886`). **No code writes 4.**
- The per-frame update (`0x0800631c`) clears `[0x03002c40]` to 0 every
  frame, then the input handler (`0x080067d4`) may set it to 1/2/3 on a
  **new** button press (edge-triggered on `[0x03000822]`). There is no
  branch in the input handler that writes 4, and no button combination
  produces 4.
- The input mapping (normal free-roam, `[0x030021d0]` bits 0/1 clear):
  B → 1 (only if `[0x030021d0]` bit 1 is set; normally 0, so B leaves the
  cell at 0), Select/L → 2, Start/R → 3, A/D-pad/nothing → 0.
- **Live consequence, already observed:** Select opens the pause/status
  menu (the `==2` handler's sound/effect path plus the status-menu open),
  Start does nothing in the overworld (the `==3` handler is a
  sound/effect + loop). Neither can produce 4. The one accidental
  exit-menu sighting (VAR96 forcing + Select → item 3 → 6/5) is explained
  as a Lua-write timing artifact (a forced value landing in the cell
  during the exact frame the dispatch read it), not a reproducible
  natural trigger — per-frame forcing was re-tested 2026-11-07
  (`exit_menu.lua`) and did **not** open the menu.

**So the natural trigger for the exit menu does not exist.** The menu is
reachable only by writing the script PC directly to a CALL site
(`0x03002c50` = the room's CALL `0x080b1ea2` address, e.g. `0x080c0098`
in 6/14) — a test-only injection, not a natural trigger. (That injection
is how the menu was presumably reached in earlier testing, if at all;
it is not a route the vanilla game offers.)

## 6. SETVAR var96=4 census — all 16 sites are menu results, none is a trigger

Census of op `0x2d` SETVAR var=96, value=4 across the whole walked
command set: **16 sites**. For each, a state-tracked DFS (state =
(address, passed-OP41), following CALLs, budget 5000) was run to test
whether control can reach a CALL `0x080b1ea2` / `0x08057191` without
passing through an OP41. **Result: none of the 16 sites can reach any
menu CALL at all** — cleanly or via OP41. They are all leaf fragments
inside menu-item handlers that RET to a post-menu dispatch:

| Site | What it is |
|---|---|
| `0x0804e017` | Sunny menu helper (item → var96=4) |
| `0x0804ef40` | Sunny menu helper (item → var96=4) |
| `0x08051aa8`, `0x08051b35`, `0x08051c01`, `0x08051c3a`, `0x08051c93` | Sunny 2.x menu-item handlers |
| `0x0805720b` | Sunny destination menu `0x08057191` item 9 (world map) |
| `0x0806f422` | Sunny 2/24 menu-item handler |
| `0x08084467`, `0x08099faf`, `0x0809e7c4` | Sandy Bay 4.x menu-item handlers |
| `0x080b1f1c` | **Wild Woods exit menu `0x080b1ea2` item 9** (world map) |
| `0x080c6d82` | Spat Tower 7/1 menu item 9 (see §7) |
| `0x080cbf40` | Spat Tower 7/3 menu item 9 (see §7) |
| `0x080d11f1` | Shared helper fragment (var96=3, NATIVE, op 0x42, var96=4, NATIVE) |

Every one of these sets VAR96=4 as a **return value** for its caller,
which then does `SEL=VAR96` → SWITCH n=4 → LOAD scene 10 (world map)
or the equivalent. That is the menu's *output*, not its *input*. None of
them CALLs the menu, JMPs to a dispatch, or otherwise opens it. (The DFS
cannot model RET-to-caller, so the formal statement is: no *direct*
JMP/CALL path exists from any =4 site to a menu CALL; combined with the
structural fact that all menu CALL sites sit in room dispatch code after
OP41, no =4 site can arm the dispatch.)

No SETWORDVAR var96 exists anywhere in the ROM (0 sites). The op `0x42`
(store-to-pointer) census from `var96_writer_report.md` §1.4 stands: its
8 pointers are `0x03001fac`, `0x0201d0cc` (loves), `0x03003db0`,
`0x0201d0c2/4/6` (seeds) — none is `0x03002c40` or `0x020039F0` (VAR96).

## 7. Spat Tower has its own parallel menus (also dead)

Spat Tower 7/1 and 7/3 each have their **own** 9-item destination menu
(not the shared `0x080b1ea2`), entered through their rooms' VAR96
dispatch by the same dead mechanism:

- 7/1 menu post-dispatch SWITCH n=9 at `0x080c6d17`: items 1–6 →
  var15=1/2/3/7/1/1, var96=1 (Spat subscene destinations); item 7 →
  var96=2; item 8 → var96=3; **item 9 → var96=4** (`0x080c6d82`).
- 7/3 menu post-dispatch SWITCH n=9 at `0x080cbee5`: items 1–2 →
  var15=1/2, var96=1; items 3–6 → var96=0 (disabled); item 7 → var96=2;
  item 8 → var96=3; **item 9 → var96=4** (`0x080cbf40`).

(The tiny `SETVAR var96=4; RET` fragments at `0x080c6d82` /
`0x080cbf40` are these menus' item-9 handlers.) Their entry is the same
VAR96==4 dispatch, so they are dead for the same reason. Note 7/1
already has a **direct** world-map exit that does not need any menu:
**7/1 SEL=1 → LOAD scene 10** (at `0x080c7782`, per
`sel17_spat_exit_2026-11-06.md`) — that is the Spat Tower → world map
route once inside.

## 8. The room-graph route 6/14 → Sandy Bay (deliverable 5)

The exit menu being dead, inter-scene travel uses specific LOAD exits.
The verified route from the current live position (6/14) to Sandy Bay
4/13 is:

### 8.1 Wild Woods leg — all hops verified statically

| Hop | Trigger | Handler | Destination |
|---|---|---|---|
| 6/14 → 6/18 | SEL=2 (tile SWITCH n=11, target[1]) | `0x080c04e4`: CALLs + SETVAR var182=14 + NATIVE `0x08020769` → **RELOAD 18** | 6/18 |
| 6/18 → 6/19 | SEL=2 (tile SWITCH n=11, target[1]) | `0x080c45a2`: FLAG696=1, CALLs, SETVAR var182=18 → **RELOAD 19** | 6/19 |
| 6/19 → 6/17 | SEL=2 (tile SWITCH n=13, target[1]) | `0x080c5fad`: CALLs, SETVAR var182=19 → **RELOAD 17** | 6/17 |

Each hop is the same shape as the proven SEL=1 exits (CALL
`0x084aba08` → WAIT → CALL `0x084a9fcc` → SETVAR var182 → NATIVE
`0x08020769` → RELOAD): stop Hamtaro ON the SEL=2 strip, press NO
buttons, wait ≥60 s, watch subscene `0x03001f58`. The exact trigger
tiles in 6/18 and 6/19 were **not** pinned in this trace (only the
handlers); find them live by reading SEL via the overlay, using the
standard pattern (walk onto AUTO tiles and stop; X-press ACTION tiles
with the +3 facing lookahead). For reference, 6/18's other exits:
SEL=1 → 6/14 (RELOAD 14, `0x080c458b`); 6/19's SEL=3 → 6/18 (RELOAD 18,
`0x080c5fc0`). All three rooms are Family B (same dead exit-menu
dispatch at SWITCH n=5 target[3]).

### 8.2 6/17 Bluhoo exit → Sunny Peak 2/5 — verified end to end

- 6/17 tile SWITCH n=12, **SEL=12** → `0x080c2e4d`: SETVAR var18=16 →
  CALL `0x084a9eee` → **MENU count=6 items=[1, 2, 3, 4, 45, 0]**
  (items@`0x080c4118`, pred@`0x080c411e`). Item 5 = **word 45 =
  Bluhoo** (45 + 0x46 = flag 115; FLAG115=1 live, learned).
- Item 5 → `0x080c32e4`: SETVAR var201=8, CALLs, TEXTs → Yep/No
  **MENU count=2 items=[7, 8]** at `0x080c332b` → SWITCH n=2:
  Yep → `0x080c3362`, No → `0x080c333f` (loops back to the Yep/No menu).
- Yep branch → cutscene TEXTs/CALLs → **FLAG690=1** (`0x080c3414`),
  CALL `0x084a9ff2`, CALL `0x080c36b9`, **SETVAR var15=5**
  (`0x080c3422`), **LOAD scene 2** (`0x080c3426`). This is the only
  LOAD scene 2 in the whole 0x080c2c00–0x080c5000 range.
- Landing: scene-2 router at `0x080570ef` does SEL=VAR15 → SETVAR
  var15=0 → SWITCH n=21, targets laid out as RELOAD 1…21 in order
  (verified: target[0]=`0x0805714c` RELOAD 1, target[13]=`0x08057166`
  RELOAD 14). **VAR15=5 → target[4] = `0x08057154` = RELOAD 5 → Sunny
  Peak 2/5.**
- Gate check: the Bluhoo menu item 5 is selectable only if Bluhoo is
  learned (menu predicate `0x080c411e`, standard learned-state check by
  analogy). FLAG115=1 live (per the Putput note), so the gate is open.
  No FLAG/VAR gate was found on the Yep branch itself. (The other 6/17
  6-item menus — [1,2,3,4,40,0] at `0x080c2dc7` (item 5 = word 40,
  Entry card → 6/15?) and [1,2,3,4,15,0] at `0x080c2e03` — are separate
  word menus, not the Bluhoo exit.)

### 8.3 Sunny 2/5 → world map via the 2/8 Digdig hole — verified

- The Panda bridge (Sunny→Sandy direct, script `0x080669ee`) is a
  **quest**, not a walk-across: Panda needs boards + an item, stages
  var125 (0x7d) 1→2→3→7→8, completion FLAG472=1 + FLAG723=1 (at
  `0x0806c46`/`0x0806c4a`). Whether it is done in the live save is
  **unverified** (check FLAG472 live). Prefer the Digdig route below,
  which needs no quest.
- **2/8 return hole (verified):** 2/8 sel-7 handler → 4-item word menu
  at `0x0805ed11` → SWITCH n=4 targets [`0x0805ef47`, `0x0805f044`,
  `0x0805f0d9`, `0x0805f211`]. Item 4 = Digdig → `0x0805f211` →
  `0x0805f21b`: SETWORDVARs, CALLs, NATIVE `0x08020769`, SETVAR
  var37=4, **LOAD scene 10** (`0x0805f24b`, world map). This is a
  direct world-map load, not the dead destination menu (contra the
  parent's earlier 2.8 "destination menu" label — see §9.4).
  Digdig is learned live (it appears in the 6/13 SEL=8 menu), so the
  gate is open.
- Sunny leg 2/5 → 2/8: **not traced in this pass** (open item §10.1).
  Expected shape (per the Ta-Dah route note): 2/5 → 2/6 → 2/7 → 2/8 by
  RELOAD exits; confirm each hop's trigger tile live. Then 2/8 sel-7 →
  Digdig → world map → cursor 4 → Sandy Bay 4/1.

### 8.4 Sandy Bay leg (per tuggie/snorklie reports — not re-traced here)

World map cursor 4 → Sandy 4/1 → 4/2 → 4/3 → 4/4 → 4/8 → 4/9 → 4/10 →
4/11 → 4/14 → 4/11 → 4/10 → 4/9 (confirm var52=5, FLAG306=1) → 4/10 →
4/13. In 4/13: SEL=5 (ent 16, tile (14,19)) → 4-item menu → item 1
Hamha (FLAG319→1) → SEL=5 again → 6-item menu → item 5 Heyhoo →
watch var146 / FLAG114→1 ("You learned Tuggie!"). Then 4/13 → 4/10 →
4/9 → 4/12: SEL=3 (ent 19) → 6-item menu → item 5 Tuggie → reunion
cutscene → FLAG312=1, FLAG91=1 ("You learned Snorklie!"). Then back to
6/14 for the FLAG390 test.

### 8.5 Live recipe (from 6/14), step by step

1. **Stop the exit-menu forcing.** `exit_menu.lua` is already stopped
   (red square in the console). Do not re-enable VAR96 forcing; it
   cannot work and it suppresses Select's normal status-menu behaviour.
2. In 6/14, find the SEL=2 strip (read SEL via the overlay), stand ON
   it, stop, press NO buttons, wait ≥60 s → subscene 18. Save
   `wild-618-arrival-2026-11-07.State`, update `current_state.txt`.
3. In 6/18, same pattern on SEL=2 → subscene 19. Save.
4. In 6/19, same pattern on SEL=2 → subscene 17. Save.
5. In 6/17, find SEL=12 (tile SWITCH n=12 target[11] handler at
   `0x080c2e4d`), X-press → 6-item menu → **item 5 Bluhoo (cursor
   row 4)** → advance TEXTs (short 0.6 s taps) → Yep/No menu →
   **Yep (item 1)** → cutscene → watch FLAG690→1, VAR15→5 → LOAD
   scene 2 → Sunny 2/5. Save `sunny-25-bluhoo-2026-11-07.State`.
6. Sunny 2/5 → 2/6 → 2/7 → 2/8 (RELOAD exits; confirm tiles live).
   In 2/8, sel-7 → 4-item menu → **item 4 Digdig** → LOAD scene 10
   (world map). Save `worldmap-sandy-entry-2026-11-07.State`.
7. World map cursor 4 → Sandy Bay 4/1. Continue per §8.4.

If any Wild Woods hop fails to fire after 90 s stopped on the strip,
step OFF the strip and back ON (AUTO-tile rule), re-check SEL, and do
not press buttons while waiting.

## 9. Corrections to prior reports

1. **`wild_614_routes_2026-11-06.md` §3.2 ("How the exit menu is
   opened") — WRONG.** It advises "try Start first, then Select" and
   says "the live team should confirm which button produces VAR96==4".
   No button produces VAR96==4: Start/R writes 3, Select/L writes 2
   (input handler `0x080067d4`, disassembled in
   `var96_writer_report.md` §3). Start and Select were both tested live
   2026-11-07 and neither opens the menu. The "Route A (exit menu)"
   in that report and in `wild_68_routes_2026-11-06.md` §2/§5 is
   **not a live route** — it is dead code. The room-graph routes
   (Route B) in those reports stand.
2. **Task brief / summary premise — WRONG.** "Every room has an
   exit-menu branch … the problem is VAR96 is copied from the input
   subtype" understates it: the menu is not merely hard to trigger, it
   is **unreachable in the vanilla ROM** — `[0x03002c40]=4` has no
   writer, and the Family B dispatch bypasses VAR96 entirely (reads the
   cell directly via op `0x28`), so even a VAR96 write cannot arm it.
3. **`var96_writer_report.md` §2.4 — NEEDS NUANCE, not wrong.** "Rooms
   1.6, 3.x, 4.x, 5.x, 6.x, 7.2, 10.10 have no menu handler in the
   switch at all" is true **for the Sunny menu `0x08057191`** (its 21
   CALL sites are all in 2.x rooms). But scene-6 rooms **do** have a
   menu handler in their SWITCH n=5 — the **Wild Woods menu
   `0x080b1ea2`** at target[3] (SEL=4), with 18 CALL sites. The two
   menus are different routines with the same dead trigger. The
   var96 report's core conclusion (no writer of `[0x03002c40]=4`;
   destination menu unreachable) is confirmed and extended here to
   `0x080b1ea2`.
4. **Parent's 2.8 "destination menu" live finding — RE-LABEL.**
   `var96_writer_report.md` §6 already corrected this: what opens in
   2.8 is the **4-item sel-7 word menu** (`0x0805ed11`), whose Digdig
   case loads the world map directly (`0x0805f24b`). It is not the
   9-item destination menu. This trace re-verifies the Digdig →
   LOAD 10 path (§8.3) and it is the recommended world-map route.
5. **`wild_68_routes_2026-11-06.md` §5 fallback ("exit menu from the
   current room (Route A)") — REMOVE.** The fallback is dead; the
   6/17 Bluhoo route (§8.2) replaces it as the inter-scene fallback.
6. **`wild_614_routes_2026-11-06.md` §3.2 claim "VAR15=14 is only ever
   set by the exit menu" — TRUE but moot.** VAR15=14 (6/14) is set only
   by the exit menu's item 5, and the exit menu is unreachable, so
   6/14 is reachable in practice only by walking (6/11 SEL=3 →
   RELOAD 14), which is how the live session got there.

## 10. Open items / unknowns (do not guess)

1. **Sunny 2/5 → 2/8 leg.** The RELOAD exits 2/5→2/6→2/7→2/8 and
   their trigger tiles were not traced in this pass. Expected from
   the Ta-Dah route note (2/6→2/7→2/8→2/9…); confirm live. If 2/5
   does not connect forward, the fallback is the Panda bridge quest
   (§8.3) or a fresh Sunny room-graph trace.
2. **Panda bridge state in the live save.** FLAG472 (byte
   `0x030021AB` mask `0x01` — 472>>3=59, 472&7=0) and var125
   (`0x02003A0D`) were not read live.
   If FLAG472=1 the bridge is already built and Sunny→Sandy is open
   directly; if 0, the bridge quest (boards + item) must be done.
   This only matters if the 2/8 Digdig route fails.
3. **Exact trigger tiles for 6/18 SEL=2 and 6/19 SEL=2.** Handlers
   verified (RELOAD 19 / RELOAD 17); the tiles/records that produce
   SEL=2 in each room were not pinned. Live: read SEL via the overlay.
4. **6/17 SEL=12 trigger tile.** The handler (`0x080c2e4d`, SETVAR
   var18=16 → Bluhoo menu) is verified, but whether SEL=12 is a tile
   or an NPC record, and its exact position, were not pinned. Live:
   read SEL near the 6/17 NPCs/tiles; X-press when SEL reads 12.
   (Note: 6/17's tile SWITCH n=12 has 12 targets; SEL=12 is
   target[11].)
5. **7/1 and 7/3 menu entry dispatch.** Their 9-item menus were
   verified only at the post-dispatch SWITCH (n=9). Their entry
   (presumably a VAR96==4 dispatch in each room's loop) was not
   separately decoded; by analogy with every other room it uses the
   same dead `[0x03002c40]==4` trigger. Irrelevant in practice:
   7/1 already has the direct SEL=1 → LOAD scene 10 exit.
6. **The 6/17 Entry-card menu** ([1,2,3,4,40,0] at `0x080c2dc7`,
   item 5 = word 40) was not traced; it presumably leads to 6/15
   (Boutique-adjacent). Not needed for the Sandy route.
7. **DFS limitation.** The reachability test (§6) cannot model RET
   returning to a caller, so a SETVAR var96=4 site inside a subroutine
   is tested only for direct JMP/CALL paths to a menu CALL. The
   conclusion rests jointly on that test and on the structural facts
   (§3–§5: all menu CALL sites sit after OP41 in room dispatch code,
   and the Family B SWITCH reads `[0x03002c40]` directly). If a
   future trace finds a caller that JMPs from a =4 site into a room
   dispatch *without* passing OP41, §6 would need revision — no such
   caller was found in this pass.

## 11. Reference — addresses

| Item | Address / value |
|---|---|
| Exit-menu routine (Wild Woods) | `0x080b1ea2` (MENU 9 at `0x080b1ea7`, SWITCH n=9 at `0x080b1eb1`) |
| Exit-menu item 9 (world map) | `0x080b1f1c`: SETVAR var96=4, RET |
| 6/14 dispatch | OP41 `0x080c0038`, BR var96==0 `0x080c0040`, op 0x28 `0x080c004a`, SWITCH n=5 `0x080c004f`, CALL `0x080b1ea2` at `0x080c0098`, post-menu SWITCH n=4 `0x080c00a0` |
| 6/6 dispatch (Family A) | PLAYERLOOP `0x080b4c62`, OP41 `0x080b4c63`, BR var96==4 `0x080b4c6b` → `0x080b4cc5` |
| Input subtype cell | `[0x03002c40]` (per-frame clear `0x0800631c`; input handler `0x080067d4` writes 1/2/3) |
| VAR96 | byte var 96, RAM `0x020039F0` |
| 6/14 SEL=2 → 6/18 | handler `0x080c04e4` → RELOAD 18 |
| 6/18 SEL=2 → 6/19 | handler `0x080c45a2` → RELOAD 19 |
| 6/18 SEL=1 → 6/14 | handler `0x080c458b` → RELOAD 14 |
| 6/19 SEL=2 → 6/17 | handler `0x080c5fad` → RELOAD 17 |
| 6/19 SEL=3 → 6/18 | handler `0x080c5fc0` → RELOAD 18 |
| 6/17 Bluhoo menu | `0x080c2e56`, items [1,2,3,4,45,0]; item 5 → `0x080c32e4` |
| 6/17 Yep/No menu | `0x080c332b`, items [7,8]; Yep → `0x080c3362` |
| 6/17 Bluhoo exit | FLAG690=1 `0x080c3414`, var15=5 `0x080c3422`, LOAD scene 2 `0x080c3426` |
| Scene-2 router | `0x080570ef` (SEL=VAR15 → SWITCH n=21); VAR15=5 → target[4] `0x08057154` = RELOAD 5 (Sunny 2/5) |
| 2/8 Digdig hole | menu `0x0805ed11`, Digdig case → `0x0805f211` → LOAD scene 10 `0x0805f24b` |
| 7/1 menu post-dispatch | SWITCH n=9 `0x080c6d17`; item 9 → `0x080c6d82` (var96=4) |
| 7/3 menu post-dispatch | SWITCH n=9 `0x080cbee5`; item 9 → `0x080cbf40` (var96=4) |
| 7/1 SEL=1 → world map | LOAD scene 10 `0x080c7782` |
| Panda bridge script | `0x080669ee`; var125 (0x7d) stages 1→2→3→7→8; FLAG472=1 + FLAG723=1 at `0x0806c46`/`0x0806c4a` |
| Sunny destination menu | `0x08057191` (21 CALL sites, all 2.x rooms; also dead) |
| op 0x1d SWITCH handler | `0x080029fc` (1-based: target = table[selector−1]) |
| op 0x28 handler | `0x080030a0` (SEL = byte at [ptr], no transformation) |
| op 0x41 handler | `0x08003978` (copy [ptr] → byte-var array; read-only w.r.t. the source) |
| FLAG690 | byte `0x030021C6` mask `0x04` (690>>3=86, 690&7=2) — verify live |
| FLAG115 (Bluhoo) | byte `0x0300217E` mask `0x08` (115>>3=14, 115&7=3) |
