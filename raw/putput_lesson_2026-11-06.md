# Putput (word 61) — lesson location (static trace, 2026-11-06)

**Verdict in one line:** Putput is learned in **Sunny Peak room 2/17** (NOT 2/16),
from NPC **entity 16** at tile **(21,28)**. Talk to it (SEL=8), speak **Hamha**
(item 1), answer **Yep** — gated on **VAR37==4**. The world-data guess
("Sunny Peak", confidence "likely") was right about the area but never named the
room; the lesson site is unique and unambiguous (the only `SETVAR var118=61` in
the ROM, at `0x08068bbb`).

## 1. Where Putput is learned

### 1.1 The lesson site (unique in the ROM)

A ROM-wide scan of the walker command map for `SETVAR var118` (byte var 0x76
= pending word, `0x02003a06`) found **80 sites** (one per word lesson) and
**exactly one** with value 61:

| site | value |
|---|---|
| `0x08068bbb` | `SETVAR var118=61` (Putput) |

Context (`put_b.py`):

```
0x08068b95: (Yep path) CALL 0x084aebaa, CALL 0x084b499f, TEXT 0x084778b7
0x08068bab: FLAG233=1
0x08068baf: CALL 0x084aadf7
0x08068bb4: NATIVE 0x0804a8c5
0x08068bbb: SETVAR var118=61
0x08068bbf: op 0x0b
0x08068bc3: CALL 0x080d01c4        ; learning script -> Ham_ApplyPendingLearnedWord 0x0803369c
0x08068bc8: NATIVE 0x0804a915
0x08068bcd: SETVAR var41=3
0x08068bd1: CALL 0x08068d9f        ; re-place NPCs / reinstall RECORDS
0x08068bd6: CALL 0x084aae46
0x08068bdb: CALL 0x084b1c16
0x08068be0: TEXT 0x08471917
0x08068be6: FLAG233=0
0x08068bea: SETVAR var38=1
0x08068bee: JMP 0x08068c90 (loop)
```

`Ham_ApplyPendingLearnedWord` (`0x0803369c`) sets flag `word_id + 0x46`:
Putput = word 61 → **flag 131**. That is independently confirmed by the
handler's re-entry branch at `0x08068c0d` (`BRFLAG flag131` = "already learned").

### 1.2 Which room: 2/17, entry `0x08067e20` (not 2/16)

Scene-2 descriptor array base `0x08466a00` (16-byte entries; confirmed by the
known 2/13 entry `0x08064650` at index 13):

| idx | entry script |
|---|---|
| 16 | `0x08067a1c` |
| 17 | `0x08067e20` |

- **RELOAD 17 → `0x08067e20`** is the lesson room's entry: it CALLs
  `0x08068d8a` (reset vars), CALLs `0x08068d9f` (place NPCs + install the
  interaction RECORDS, including entity 16 SEL=8), runs the VAR37 entry
  branches, then falls into the room main loop (`PLAYERLOOP 0x08067e3e`,
  tile SWITCH n=10 at `0x08067e6f`).
- **RELOAD 16 → `0x08067a1c` is a transit dispatcher, NOT the lesson room.**
  It runs setup CALLs and ends in `SETVAR var40=16` + **RELOAD 8**
  (`0x08067d28`) or **RELOAD 23** (`0x08067d2e`). It never reaches the room
  loop. Do not confuse 2/16 with 2/17: they share loop code, but only RELOAD 17
  enters the room.

### 1.3 The trigger: entity 16's ACTION record (SEL=8)

The reclist installed by the entry flow (`RECORDS` at `0x08068eb7` /
`0x08068ed1`, `recl_src=0x080e2580`, via `0x08068d9f`):

| record | entity | selector | shape | behavior | offset | extent |
|---|---|---|---|---|---|---|
| `0x080e2540` | **16** | **8** | 0 (circle) | 0 | (16,16) | **40** |
| `0x080e2550` | 34 | 9 | 0 (circle) | 0 | (16,16) | 40 |
| `0x080e2560` | 35 | 10 | 0 (circle) | 0 | (16,16) | 40 |

Entity placements (routine `0x08069293`, called just before the RECORDS
install; `op 0x0F`: ent = byte1, tile = (`u16@+4`/8, `u16@+8`/8)):

| entity | tile | selector |
|---|---|---|
| **16** | **(21,28)** | **8 — Putput teacher** |
| 34 | (4,7) | 9 |
| 35 | (22,7) | 10 |
| 26 | (11,0) | — |
| 21 | (37,24) | — |
| 22 | (4,20) | — |
| 24 | (8,35) | — |
| 27 | (28,35) | — |

Circle test (same mechanism as the 6/14 Forked Branch trace): hit iff the
player-centre distance to the circle centre is **< 40 px**; centre =
(npc_px + 16, npc_py + 16) = **(184,240)** for ent 16 at pixel (168,224);
player centre = (tile_x·8+16, tile_y·8+24). **Best stand: (21,27)**
(directly north of the NPC, distance 0). Any adjacent tile works; (21,28)
itself is distance 8 but blocked by collision (use the pin). No facing check.

Room loop dispatch (SWITCH n=10 at `0x08067e6f`):

| SEL | target | effect |
|---|---|---|
| 2 | `0x08067f72` | RELOAD 11 → 2/11 |
| 3 / 4 | `0x08067f8d` / `0x08067fa8` | RELOAD 18 → 2/18 |
| 5 | `0x08067fc1` | if VAR37==4 → 8-item menu `[1,2,3,4,61,0,62,0]` (see §3.3) |
| 6 / 7 | `0x08068008` / `0x080680d0` | NATIVE-gated doors → RELOAD 11 / 18 |
| **8** | **`0x08068167`** | **Putput lesson trigger** |
| 9 / 10 | `0x08068339` / `0x08068360` | OP45 (talk handlers for ents 34/35) |

SEL=8 handler (`0x08068167`):

```
0x08068167: FLAG266=1
0x0806816b: OP05 / BRFLAG flag266 -> wait loop
0x08068174: op 0x0f
0x08068182: OP45
0x08068188: MENU count=4 items=[1,2,3,4]      ; Hamha, Hif-hif, Tack-Q, Digdig
0x08068192: SWITCH n=4 targets=[0x08068b2a, 0x08068ca6, 0x08068cbe, 0x08068d01]
```

**Select item 1 (Hamha)** → target[0] `0x08068b2a`, the lesson handler
(items 2–4 are speak-only handlers).

### 1.4 The lesson handler (0x08068b2a) — full path

```
0x08068b2a: CALL 0x084ad5f5, CALL 0x084ac58d
0x08068b34: BRFLAG flag268 sense=1 -> 0x08068c08   ; talked before?
0x08068b3c: FLAG268=1                              ; first time
0x08068b40: CALL 0x084b499f
0x08068b45: BRFLAG flag16 sense=0 -> 0x08068b58
0x08068b4d: TEXT 0x08477977  /  0x08068b58: TEXT 0x0847782f
0x08068b5e: BR var37==4 -> 0x08068b6d                ; *** THE GATE ***
0x08068b68: JMP 0x08068c90                          ; var37 != 4: leave, no lesson
0x08068b6d: TEXT 0x08477882
0x08068b73: op 0x19
0x08068b76: OP45
0x08068b7c: MENU count=2 items=[7,8]                ; Yep / No
0x08068b86: SWITCH n=2 targets=[0x08068b95 (Yep), 0x08068bf3 (No)]
```

- **Yep (item 1)** → `0x08068b95` → §1.1 → **FLAG131=1 (Putput learned)**.
- **No (item 2)** → `0x08068bf3`: CALLs + TEXT `0x08477941`, back to loop.
  Nothing is consumed; the lesson can be re-offered.
- **Repeat path** (`0x08068c08`, flag268 already set): CALL `0x084b499f`;
  `BRFLAG flag131` → `0x08068c2a` (TEXT `0x084779cf`, "already know it");
  else `BR var37==4` → `0x08068b6d` (re-offers the Yep/No menu); else
  TEXT `0x08477969`, back to loop. **The lesson is repeatable until learned.**

## 2. Gates and prerequisites

### 2.1 The gate: VAR37==4 (exact)

- **VAR37** = byte var 37, RAM **`0x020039B5`** (`0x02003990+37`).
- The handler branches on `var37==4` at `0x08068b5e` (and the repeat path at
  `0x08068c15`). Any other value → no lesson offered (clean exit, nothing
  consumed).
- No other flag/var gates the lesson: FLAG268 is set by the handler itself on
  first talk; Hamha (word 1) is a starter word, always known; no item is
  required.

### 2.2 What VAR37 is, and what sets it to 4

VAR37 is the Sunny Peak quest-stage var, written across scene 2. The
setters that matter:

| value | sites | meaning |
|---|---|---|
| 4 | `0x0805718c`, `0x0806f3ac` | exit-menu routines: `if var37 != 0 -> var37=4` |
| 4 | `0x08057951` (2/1), `0x0805d152` (2/6), `0x0805f247` (2/8) | leave-to-world-map transitions: `... NATIVE 0x08020769; SETVAR var37=4; LOAD scene 10` |
| 4 | `0x0806822a`, `0x0806858c`, `0x080688de`, `0x08068991`, `0x08068a0a` | inside room 2/17's own quest chain |
| 3 | `0x080683da` (2/17 entry path), `0x0806a80a` | earlier stage |
| 5 | `0x080680be`, `0x08068159`, `0x08068905` (2/17), `0x080696ed`, `0x0806a6e3` | later stage |
| 6 | `0x0806ab44` (2/19) | later stage |

**Expected value in the current save:** the parent has completed Sunny
Peak's story (bridge built, Sandy Bay reached, now in Wild Woods with
FLAG195=1, FLAG200=1) and has left Sunny Peak for the world map many times —
each such exit sets VAR37=4. So VAR37 is almost certainly **4, 5, or 6**,
not 0–3. **Check it live on arrival** (address above); do not assume.

### 2.3 VAR37==5 / ==6 on entry — the room self-corrects

- **VAR37==6:** the 2/17 entry branches to `0x080681b7`, which runs a
  placement/cutscene sequence and then **`SETVAR var37=4` at `0x0806822a`**
  before reaching the loop. The lesson is available after the entry sequence.
- **VAR37==5:** the entry branches to `0x08068387` (NATIVES + SWITCH n=3):
  target `0x0806854f` sets **var37=4** (`0x0806858c`); target `0x080683aa`
  sets var37=3 (`0x080683da`); target `0x08068665` loops back to the dispatch.
  Which branch is taken depends on the entry NATIVEs' runtime state (not
  resolved statically). If it lands on **3**, advance it in-room: the SEL=5
  menu's var36 dialogue chain sets var37=4 (`0x080688de` / `0x08068991` /
  `0x08068a0a` — talk to the SEL=5 NPC and work the dialogue; see §3.3).
- **VAR37<4:** the Sunny Peak story has not reached this stage. Advance it by
  playing the Sunny Peak quest; leaving any Sunny room for the world map sets
  var37=4 (sites in §2.2). This case is not expected in the current save.

### 2.4 Entering 2/17 is ungated

The 2/17 entry (`0x08067e20`) itself has no flag/var gate — it only resets
vars, places NPCs, installs RECORDS, and branches on VAR37 for the entry
sequence. No prior room, item, word, or couple is required to walk in.

## 3. Route from 6/14 (Wild Woods) to 2/17

### 3.1 Wild Woods leg (known, per wild_68_routes_2026-11-06.md §2)

```
6/14 --SEL=1--> 6/11 --SEL=2--> 6/12 --SEL=4 (Tile A row 36)--> 6/16
     --SEL=3--> 6/17
```

All walked live before. From 6/17 there are two ways out to Sunny Peak.

### 3.2 Route A — 6/17 Bluhoo exit → Sunny 2/6 (preferred if Bluhoo known)

6/17 tile SWITCH n=12 (`0x080c2c39`): SEL=1 word menu → shared path
**LOAD scene 2 at `0x080c3426`** (Bluhoo + Yep-P → FLAG690=1, VAR15=5) →
**Sunny 2/6**. Quest-gated on knowing **Bluhoo (word 45)**.

- **Pre-check (live, in 6/14):** Bluhoo learned flag = flag **115**
  (45+70), byte `0x0300217E`, mask `0x08`. If 1, Route A is open.
- **If Bluhoo is NOT known:** its lesson is in **room 2/2**
  (`SETVAR var118=45` at `0x08058ea0`; 5-item menu `[1,2,3,4,13]` at
  `0x08058e03`; gated only on flag115==0). But reaching 2/2 requires being
  in Sunny Peak already — so use Route B instead, learn Bluhoo in 2/2
  (2/6→2/2 is a graph edge) if it is ever needed later. Route A is only
  usable with Bluhoo already known.

Sunny leg from 2/6 (room graph from `put_v.py` DFS sets + `put_al/am.py`
per-SEL resolution; see §3.4 for verification status):

```
2/6 --?--> 2/19 --SEL=2/4--> 2/18 --SEL=2/4--> 2/17 (lesson room)
```

- **2/19 SEL=2 (or SEL=4)** → RELOAD 18 (clean: `CALL 0x084aa5a4` door
  routine, `0x0806a542` / `0x0806a598`).
- **2/18 SEL=2 (or SEL=4)** → RELOAD 17 (clean: `CALL 0x084aa5a4`,
  `0x080695be` / `0x0806961b`).
- **2/6 → 2/19:** 2/6's tile SWITCH n=10 (`0x0805cb6a`) SEL=1/2/5 are
  NATIVE-gated door stubs (`NATIVE 0x08049859` + op 0x23/0x22 movement
  sequences) whose destinations are {RELOAD 7, RELOAD 19} by runtime flag —
  **the exact SEL→destination split was not resolved statically**. Verify
  live: read the SEL off the facing tile with pos_overlay and note which
  RELOAD fires (7 = 2/7, 19 = 2/19). If 2/7 comes up instead, 2/7 → 2/8 →
  2/9 → 2/12 → 2/13 → 2/16(bounce)→… is the long way round; prefer
  re-trying the other SEL in 2/6.

### 3.3 Route B — world map → 2/1 → 2/11 → 2/17

- Wild Woods exit menu (VAR96==4 → CALL `0x080b1ea2`, 9-item menu) item 9 →
  LOAD scene 10 (world map). **The exit-menu trigger (VAR96==4) from Wild
  Woods is still unknown** (candidate: a tile/NPC selector write; Start is
  subtype 3, not the menu) — this is the blocker for Route B.
- World map: cursor 2 → scene 2 (Sunny Peak). Cursor dispatch is cursor N →
  scene N; cursor 2 is inside the previously observed {1,2,5} subgraph, so
  Sunny Peak should be reachable.
- Sunny leg: **2/1 → 2/11** (RELOAD 11; 2/1's only exit per DFS), then
  **2/11 SEL=3 → RELOAD 17** (clean: `CALL 0x084aa5df` at `0x0806272a`).
  2/11 SEL=2 → RELOAD 1, SEL=4 → RELOAD 20.
- Route B is shorter inside Sunny Peak (2 hops) but depends on the unknown
  exit-menu trigger; Route A is fully specified except the 2/6 door split.

### 3.4 Verification status of the Sunny edges

| edge | status |
|---|---|
| 6/17 Bluhoo → LOAD 2 → 2/6 | static (wild_68_routes §2); needs Bluhoo known |
| 2/19 SEL=2/4 → 2/18 | **verified static** (door CALL, single RELOAD) |
| 2/18 SEL=2/4 → 2/17 | **verified static** (door CALL, single RELOAD) |
| 2/11 SEL=3 → 2/17 | **verified static** (door CALL, single RELOAD) |
| 2/6 → 2/19 (vs 2/7) | graph edge only (DFS set {7,19}); SEL split **needs live check** |
| 2/1 → 2/11 | graph edge only (DFS set {11}); SEL **needs live check** |
| 2/17 SEL=2 → 2/11; SEL=3/4 → 2/18 | verified static (return exits) |

Room-graph DFS sets (upper bounds, `put_v.py`): 2/1→{11}, 2/6→{2,7,19},
2/7→{4,6,8}, 2/8→{7,9}, 2/9→{10,12}, 2/11→{1,17,20}, 2/12→{9,13},
2/13→{12,14,16}, 2/14→{15,20}, 2/15→{14}, 2/17→{11,18}, 2/18→{17,19},
2/19→{6,18}, 2/20→{2,11}. (2/0's full list is shared scene code, ignore.)

### 3.5 Do not confuse: the SEL=5 menu in the same room

Room 2/17 also has SEL=5 → (VAR37==4) → 8-item menu
`[1,2,3,4,61,0,62,0]` at `0x08067fd6` → SWITCH n=8. Its item 5 is Putput
(word 61) → target[4] `0x08068a5f`, and item 7 is word 62 → target[6]
`0x08068abc`. Those targets are the **var36 NPC dialogue chain** (var36
1↔2, FLAG161), NOT the lesson. Speaking Putput there does not teach it.
The lesson is only via **SEL=8 → Hamha (item 1)** → `0x08068b2a`.

## 4. Concrete live procedure

Prereqs: in Wild Woods 6/14, FLAG195=1, FLAG200=1, scene byte held at 6.

### Step 0 — checks (one Lua read; do not skip)

| value | address | expected / meaning |
|---|---|---|
| VAR37 | byte var 37, **`0x020039B5`** | **4** = lesson available; 6 = resets to 4 on 2/17 entry; 5 = entry dispatch (may land 3/4); <4 = Sunny story incomplete |
| FLAG115 (Bluhoo) | byte `0x0300217E`, mask `0x08` | 1 = Route A open; 0 = use Route B |
| FLAG131 (Putput) | byte `0x03002180`, mask `0x08` | 0 (not yet learned; if 1, already done) |
| FLAG268 | byte `0x03002191`, mask `0x10` | 0 first time / 1 talked before (repeat path still works) |

### Step 1 — reach 2/17

- **Route A** (if FLAG115=1): 6/14 → 6/11 → 6/12 → 6/16 → 6/17 (all
  SELs per §3.1); in 6/17 speak **Bluhoo**, answer **Yep-P** → LOAD 2 →
  Sunny 2/6; then 2/6 → 2/19 (verify SEL live, §3.2) → 2/19 SEL=2 → 2/18
  → 2/18 SEL=2 → **2/17**.
- **Route B** (if FLAG115=0, once the exit-menu trigger is known): exit
  menu item 9 → world map → cursor 2 → Sunny 2/1 → 2/11 → 2/11 SEL=3 →
  **2/17**.

### Step 2 — on entry to 2/17, re-check VAR37

- VAR37==4 → proceed.
- VAR37==6 → the entry sequence runs and resets it to 4; proceed after
  the sequence ends (back to main loop).
- VAR37==5 → the entry dispatch runs; re-read VAR37 after entry. If 4,
  proceed. If 3, work the SEL=5 NPC dialogue (talk, 8-item menu) until
  VAR37 reads 4 (the var36 chain sets it at `0x080688de`/`0x08068991`/
  `0x08068a0a`), then proceed.
- VAR37<4 → stop; the Sunny story stage is not reached in this save
  (unexpected — report it; the fix is Sunny Peak story progress, then
  leave for the world map to set VAR37=4).

### Step 3 — trigger SEL=8 (entity 16)

- **Pin Hamtaro to (21,27)** (directly north of ent 16 at (21,28); open
  floor). **Pin OFF.** Face south (toward the NPC; facing is not checked
  by the record scan, but it is the natural interaction).
- **Tab+X** (one press).
- **Check:** the funland log `sel=` field must read **8**, and the menu
  must be the 4-item word menu (pc `0x08068189`, MENU `0x08068188` + 1).
  If `sel=0` (generic SPEAK menu, pc `0x080c0407`-family), Hamtaro is not
  inside ent 16's circle — re-check the pin CELL and ent 16's live
  position (entity base `u32[0x03002d88]` + 16·0x68; position +0x18/+0x20
  should read pixel (168,224)).

### Step 4 — Hamha, then Yep, verify FLAG131

- The menu is `[Hamha, Hif-hif, Tack-Q, Digdig]`, count 4.
- **Select item 1 (Hamha).** Cursor row `0x030007a1` = **0**. (Adapt the
  per-frame cursor script to force 0 while menu state `0x03001f84` == 2.)
- The handler plays TEXT(s); then the **Yep/No menu** `[7,8]` opens.
  **Select item 1 (Yep).** Cursor row 0 again (same menu family).
- **Check:** the learn sequence runs (CALL `0x080d01c4`), the "You got"
  text plays, and **FLAG131=1** (byte `0x03002180`, mask `0x08`).
  FLAG233 is set during the lesson and cleared after; SETVAR var38=1.
- **Save a named milestone immediately** (md5-verify):
  `sunny-217-putput-2026-11-06.State`. Then return to 6/6 for the
  Slingshot grant (Putput menu item 5 → FLAG195=0, FLAG200=0, FLAG196=1
  at `0x080b57c5`, VAR140=2).

### Step 5 — return to 6/6

From 2/17: SEL=2 → 2/11 → (world map or 2/11 SEL=?) → Wild Woods.
The Wild Woods return is the reverse of §3.1/§3.2 (world map cursor 6, or
the 6/17 Bluhoo path in reverse — Bluhoo + Yep-P from Sunny is not the
documented direction; the world map is the known return). Verify the
return route live; it is not traced here.

## 5. Corrections / notes for earlier work

- **`locations.json` "Ham-Chat Lesson: Putput"** (region Sunny Peak,
  `room_id: sunny_peak.word_lesson`, confidence "likely") is **confirmed as
  Sunny Peak, now pinned to room 2/17** with the exact trigger. No correction
  to the area is needed; the room number was previously unidentified.
- **2/16 vs 2/17:** RELOAD 16 is a transit dispatcher (→ RELOAD 8 or 23),
  not a room you stand in. Any note that says "the Putput room is 2/16" is
  wrong; it is **2/17**. (The two share loop code, which is why the
  confusion is easy.)
- The 2/15 attr blob (`0x082af31c`, 48×23) was initially misread as 2/16's;
  2/16/2/17 install no OP35 attr blob in script code (the map likely comes
  from the scene loader). SEL=8 is an **NPC record**, not a tile — no attr
  tile carries it, which is why the attr-map search came up empty.
- VAR37 is shared Sunny Peak quest state, not local to 2/17; its value
  depends on the whole Sunny storyline. The live read (§4, Step 0) is the
  deciding check, not any static assumption about the save.
- **Open item (not a blocker):** the exact SEL in 2/6 that gives RELOAD 19
  (vs 7) and the SEL in 2/1 that gives RELOAD 11 were not resolved
  statically (NATIVE-gated door stubs / merged resolver output). Resolve
  live with pos_overlay SEL reads on the first traversal and record them.
- **Open item (not a blocker):** the Wild Woods exit-menu trigger
  (VAR96==4) is still unknown, which is what blocks Route B. Route A
  avoids it entirely (given Bluhoo known).

## 6. Evidence / scripts

Probes written for this trace (all read-only, in `~/workspace/hamtaro/`):

- `put_a.py` — ROM-wide `SETVAR var118` scan (80 sites; unique Putput
  site `0x08068bbb`).
- `put_b.py` — context around the Putput site; Yep/No menu; learn CALL.
- `put_c.py` — all code references into `0x08068a00..0x08068d00` (SWITCH
  n=4 at `0x08068192`, SWITCH n=8 at `0x08067fe0`).
- `put_d.py`/`put_e.py`/`put_f.py` — room loop `0x08067e3e`, dispatch,
  refs to the loop, SEL=8 path.
- `put_g.py` — entry-region commands `0x08067800..0x08067e3e`.
- `put_h.py`/`put_i.py`/`put_j.py`/`put_k.py`/`put_l.py` — scene
  descriptor table (`0x08466944`: scenes 0–10), scene-2 array base
  `0x08466a00`, index = subscene (idx 13 = 2/13 `0x08064650` anchor).
- `put_m.py`/`put_n.py`/`put_o.py`/`put_p.py` — room dispatch, SEL=5
  8-item menu, SWITCH n=8 targets.
- `put_q.py` — all `SETVAR var37` sites (20); record list `0x08067a10`
  (ent 31 sel=4 only — the 2/15 list, not 2/17's).
- `put_r.py`/`put_s.py` — var37 stage machine in-room and outside;
  exit-menu/world-map setters of var37=4.
- `put_t.py`/`put_u.py` — var37==6/==5 entry paths (reset to 4 / dispatch).
- `put_v.py` — Sunny Peak room graph (DFS RELOAD sets per subscene).
- `put_w.py`/`put_x.py` — per-room PLAYERLOOP + tile SWITCH tables and
  per-SEL RELOAD resolution.
- `put_y.py` — 2/19 SWITCH n=9, 2/6 linear target resolution.
- `put_z.py`/`put_z2.py` — Sunny exit-menu routine `0x08057191`
  (VAR15 destinations, items 95/96/103 → VAR96=2/3/4).
- `put_aa.py`/`put_ab.py`/`put_ac.py` — attr-blob hunt (2/15 blob
  `0x082af31c`, 48×23, GBA LZ77 verified against the 2/14 blob).
- `put_ad.py`/`put_ae.py` — OP35 audit (no attr install in 2/16/2/17
  script code; 2/15 blob correctly attributed).
- `put_af.py` — RECORDS ops from 2/16/2/17 entries; reclist
  `0x080e2580` (ent 16 sel=8, ent 34 sel=9, ent 35 sel=10).
- `put_ag.py`/`put_ah.py`/`put_ai.py`/`put_aj.py` — op 0x0F placements
  (ent=byte1, tile=(u16@+4/8, u16@+8/8), calibrated on 6/2/6/14);
  routine `0x080690fd` var37 dispatcher; routine `0x08069293` NPC
  placements (ent 16 at (21,28)); RECORDS-install routine flow.
- `put_ak.py` — 2/16 entry ends in RELOAD 8/23 (transit proof).
- `put_al.py`/`put_am.py`/`put_an.py` — 2/19 SEL→RELOAD, 2/6 tile
  SWITCH n=10, 2/6 door-stub structure.
- `put_ao.py` — Bluhoo lesson site (`SETVAR var118=45` at `0x08058ea0`,
  room 2/2).
- `put_ap.py`/`put_aq.py` — No path, SEL=8 handler start, flag131-already
  path.

Key external sources re-used: `g11_lib.py` (walker), `wild_static_2026-11-05.md`
§2.3/§2.4 (6/6 Putput menu, Slingshot grant), `wild_68_routes_2026-11-06.md`
§2 (6/17 Bluhoo exit, Wild Woods room graph, exit menu),
`forked_branch_sel11_2026-11-06.md` (op 0x20 record layout, circle test,
op 0x0F calibration), `liber214c_report.md` §4.1 (op 0x35 attr-blob format),
`ghidra_pass2_2026-11-05.md` (scene table correction), KB
`event_scripts.md` (opcode table) and `items_words.md`
(`Ham_ApplyPendingLearnedWord` `0x0803369c`, pending var 0x76, flag
`word_id+0x46`), `clubhouse_sunny_backlog_2026-11-05.md` §7 (2/13 mine-cart
Putput usage, word 0x3d = 61).
