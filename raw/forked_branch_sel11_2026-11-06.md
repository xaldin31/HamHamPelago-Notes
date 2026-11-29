# Forked Branch SEL=11 — exact trigger (static trace, 2026-11-06)

**Verdict in one line:** SEL=11 is real and producible, but it is **not** a tile and it is
**not** the dirt circle. It is **entity 26's ACTION record** (a 40 px circle at tile
(32,20)), and entity 26 is **only placed after the Heyhoo cutscene** (SEL=7 menu),
which sets FLAG436=1. The parent's live attempts failed for two independent reasons:
(1) FLAG436==0, so entity 26 was never placed; (2) the dirt-circle X-presses were made
from open floor, which yields SEL=0 (the generic SPEAK menu), not SEL=7.

The earlier static claim (wild_static §2.2) is **correct about the SEL=11 menu itself**
(Hif-hif → FLAG200=1) but **wrong/incomplete about how SEL=11 is produced**: it assumed
the dirt circle produced SEL=11. It does not. The dirt circle produces **SEL=7**, and
only when Hamtaro is **standing on** a `0x0007` tile. The `locations.json` note
"Heyhoo required" is also **correct after all** — Heyhoo is the prerequisite word for
the SEL=7 menu that unlocks the Forked Branch NPC; it is not (and never was) an item
in the Forked Branch menu itself.

## 1. What produces SEL=11

### 1.1 The interaction record (op 0x20)

6/14 entry `0x080c002c` → CALL `0x080c010f` → op 0x20 RECORDS at **`0x080c02f6`**
(`coll=0x0201e2d0`, `recl_src=0x080e3124`). Reclist at `0x080e3124`:

```
[0x080e30e4, 0x080e30f4, 0x080e3104, 0x080e3114, 0]
```

Record layout (confirmed against the 4/12 calibration in ghidra_pass2, and KB
`structs.md`): `+0x00 u16 entity, +0x02 u16 selector, +0x04 u16 shape (0 circle,
1 rect), +0x06 u16 behavior (bit 1 physical collision, bit 0 auto trigger),
+0x08/+0x0a s16 offsets, +0x0c u16 extent_x, +0x0e s16 extent_y`.

| record | entity | selector | shape | behavior | offset | extent |
|---|---|---|---|---|---|---|
| `0x080e30e4` | 25 | **10** | 0 (circle) | 0 | (16,32) | 40 |
| `0x080e30f4` | 25 | 0 | 1 (rect) | 2 (collision) | (8,8) | (32,16) |
| `0x080e3104` | 26 | **11** | 0 (circle) | 0 | (16,32) | 40 |
| `0x080e3114` | 26 | 0 | 1 (rect) | 2 (collision) | (8,8) | (32,16) |

- **Entity 26 → SEL 11 (Forked Branch).** ACTION circle, behaviour 0 (not automatic:
  requires an A-press; not a collision record).
- **Entity 25 → SEL 10 (Red Marble).** Same geometry.
- The `beh=2` records are the NPCs' physical collision boxes (ignored by the NPC
  scan — confirmed in the record-scan disassembly, §1.3).

### 1.2 Entity positions (op 0x0F placements, entry)

op 0x0F = "place entity (x,y,z) + animation", 14 bytes; the placed position is
`(u16@+4, u16@+8)` in pixels (`y` at +6 is always 0 = ground level). All values are
exact multiples of 8 (tile-aligned). Entry placements in `0x080c010f`:

| op 0x0F | entity | pixel (x,z) | tile | notes |
|---|---|---|---|---|
| `0x080c0279` / `0x080c028c` | 19 | (216,128) / (216,120) | (27,16) / (27,15) | dirt-circle object; VAR182==18 picks the second |
| `0x080c02a9` | 16 | (88,72) | (11,9) | only if VAR197==1 |
| `0x080c02b7` | 21 | (88,0) | (11,0) | always |
| `0x080c02cd` | **25** | (192,216) | **(24,27)** | **only if FLAG413==1** (`0x080c02c5`) |
| `0x080c02e3` | **26** | (256,160) | **(32,20)** | **only if FLAG436==1** (`0x080c02db`) |

The two placements are **gated on entry**:

```
0x080c02c5: BRFLAG flag413 sense=0 -> 0x080c02db   ; skip ent 25 unless FLAG413==1
0x080c02cd: op 0x0F ent 25
0x080c02db: BRFLAG flag436 sense=0 -> 0x080c02f1   ; skip ent 26 unless FLAG436==1
0x080c02e3: op 0x0F ent 26
0x080c02f1: CALL 0x080c1366
0x080c02f6: RECORDS (op 0x20)
```

- **Ent 26 (SEL=11) is at tile (32,20)** — open floor (`0x0000`), in the central
  corridor (rows 19–27, cols 24–38 are open).
- **Ent 25 (SEL=10) is at tile (24,27)** — on a solid (`0xf000`) tile at the east
  edge of the solid block (cols 20–25, rows 24–27); approach from (26,27) or
  (24,28), which are open.
- The two NPCs the parent already talked to (yellow-scarf ~(28,5), trident ~(4,10))
  are **not** entities 25/26; they are other entities (ent 10/13 at (28,5) are
  placed by cutscene code at `0x080c11d6`/`0x080c11ee`). The parent has never been
  near (32,20) or (24,27).

### 1.3 How the record scan turns a nearby A-press into SEL=11

Per-frame interaction path (`0x080068a6`): **tile selector `0x0800761c` runs first,
then the record scan `0x08007e28`**; the scan overwrites the selector when it hits.
Record scan `0x08007e28` (disassembled with capstone, this session), per record slot
(32 slots at `0x030021e0`):

1. Skip if record pointer is NULL.
2. Skip if `record->entity > u8[0x03002db0]` (entity-count/limit byte).
3. Skip if `behavior & 2` (physical-collision records are ignored by the NPC scan).
4. Skip if the entity's direction byte (`entity+0x60`) is 0 — **the entity must be
   spawned/active**. This is why an unplaced entity's record is inert.
5. Run the shape test (circle `0x08007ed4`, rect `0x08007fa0`). If no hit, skip.
6. If the A-button bit (`0x08` of the input byte) is set, produce the selector
   regardless of behaviour bit 0. If A is not pressed, produce it only if
   `behavior & 1` (auto trigger). Our records have behaviour 0, so **an A-press
   is required**.
7. Produce: call `0x08007708(selector)` → writes the selector to **`0x03001fac`**,
   and stores the entity index to `0x03002164` (hit-entity).

Circle test `0x08007ed4` (disassembled): hit iff the Euclidean distance from the
**player centre** to the **circle centre** is **strictly less than the radius**.

- Circle centre = `(npc_pixel_x + off_x, npc_pixel_y + off_y)` = `(npc_x+16, npc_y+32)`.
- Player centre = `(player_pixel_x + 16, player_pixel_y + 24)`.
- Radius = `extent_x` = **40 px (5 tiles)**.
- No facing check anywhere in the test.

For ent 26 at pixel (256,160): circle centre = **(272,192)**. Player-centre distance
by stand tile (player centre = `(tile_x*8+16, tile_y*8+24)`):

| stand tile | player centre | distance | hit? |
|---|---|---|---|
| (32,21) directly south | (272,192) | 0 | yes |
| (32,20) same tile as NPC | (272,184) | 8 | yes (blocked by collision; use pin) |
| (31,20) / (33,20) | (264/280,184) | 11.3 | yes |
| (31,21) / (33,21) | (264/280,192) | 8 | yes |
| (32,22) / (32,19) | (272,200/176) | 8 / 16 | yes |
| (32,25) 5 tiles south | (272,224) | 32 | yes |
| (32,26) 6 tiles south | (272,232) | 40 | **no** (must be < 40) |

**Best stand: (32,21), directly south of ent 26, facing north.** Any adjacent tile
works; the 40 px radius is generous (up to ~5 tiles away).

For ent 25 at pixel (192,216): circle centre = (208,248). Best stands: (24,28)
(distance 0), (25,27) (11.3), (26,27) (17.9), (26,28) (16).

### 1.4 The FLAG436 gate — why ent 26 was never placed

ROM-wide writers of FLAG436 (op 0x46):

- **`0x080c07bb`: FLAG436=1** — inside the Heyhoo cutscene (see §2).
- `0x080c10cd`: FLAG436=0 — the Forked Branch grant clears it.

ROM-wide writers of FLAG413 (the ent-25 gate):

- **`0x080c1076`: FLAG413=0** — the Red Marble grant clears it.
- **No script anywhere in the ROM sets FLAG413=1.** It is read only by the entry
  branch at `0x080c02c5`. It may be set by a native or be 1 in the save's initial
  flag state; that is **not established statically**. Read FLAG413 live before
  attempting SEL=10 (see §4).

So in the current save FLAG436 is (almost certainly) still 0: the Heyhoo cutscene
has never run, so **entity 26 was never placed, so no A-press anywhere could
produce SEL=11**. That is the primary reason the live attempts failed.

## 2. The prerequisite chain: dirt circle → SEL=7 → Heyhoo → FLAG436=1

### 2.1 The dirt circle gives SEL=7, not SEL=11 — and only when stood upon

Tile selector `0x0800761c` (disassembled; matches the 2.12 report). Tile A = feet
tile; Tile B = feet + facing lookahead (down +1 row, up/left/right +3). On A-press:

```
if Tile A bit 10 (0x0400): SEL = Tile A low 6 bits            (AUTO)
elif Tile B bit 11 (0x0800): SEL = Tile B bits 6-9            (AUTO)
elif A pressed:
    if Tile A low 6 != 0: SEL = Tile A low 6
    elif Tile B bits 6-9 != 0: SEL = Tile B bits 6-9
    else: no selector
else: no selector
```

The dirt-circle tiles are **`0x0007`** (rows 15–18, cols 24–30; 28 tiles). They have
low 6 bits = 7 but **no bit 10 and no bit 11**, and bits 6–9 = 0. Therefore:

- **Standing ON a `0x0007` tile and pressing X** → Tile A low 6 = 7 → **SEL=7**.
- **Standing next to it and facing it (the parent's attempts)** → Tile A = open floor
  (`0x0000`, low 6 = 0), Tile B = `0x0007` (bits 6–9 = 0) → **SEL=0** → the tile
  SWITCH falls through to the generic SPEAK menu. This is exactly what the parent
  observed (pc `0x080c0407`).

The parent's X-press at (28,14) facing south: feet (28,14) = `0x0000`,
lookahead (28,15) = `0x0007` → SEL=0. Correct behaviour, not a bug.

### 2.2 The SEL=7 path and the Heyhoo menu

SWITCH n=11 at `0x080c0065`, target[6] = `0x080c05f3`:

```
0x080c05f3: BR var197==0 -> 0x080c0401   ; SPEAK menu (quest not started)
0x080c05fd: BR var197==2 -> 0x080c068d   ; 8-item menu [1,2,3,4,10,0,41,0]
0x080c0607: BR var197==3 -> 0x080c06c3   ; 12-item menu [1,2,3,4,48,0,10,0,21,0,41,0]
0x080c0611: BRFLAG flag412 sense=1 -> 0x080c0647   ; 12-item menu (already Heyhoo'd)
0x080c0619: CALL 0x084a9eee
0x080c061e: MENU count=6 items=[1,2,3,4,48,0] items@0x080c1393   ; Heyhoo menu
0x080c0628: SWITCH n=6 targets=[0x080c0571,0x080c0580,0x080c058f,0x080c05da,0x080c0709,0x080c05e9]
```

- **VAR197==1 is the state that opens the 6-item Heyhoo menu.** VAR197 writers
  ROM-wide (op 0x2d): only `0x080b9cf9: SETVAR var197=1` (6/9 cutscene tail, right
  after `SETVAR var61=1` at `0x080b9cf5` — the wedding cutscene the parent already
  watched) and `0x080c0395: SETVAR var197=3` (6/14 entry, when VAR197==2 on entry).
  So VAR197 is **expected to be 1** in the current save; confirm live
  (byte var 197 at **`0x02003A55`** = `0x02003990+197`).
- **Item 5 of that menu is Heyhoo (word 48)** → target[4] = **`0x080c0709`**,
  the Heyhoo cutscene.

### 2.3 The Heyhoo cutscene sets FLAG436=1 and places ent 26

`0x080c0709` linear trace:

```
0x080c0709: CALL 0x084af9ae
0x080c070e: CALL 0x084ac4ce
0x080c0713: BRFLAG flag412 sense=1 -> 0x080c07c4
0x080c071b: FLAG412=1
0x080c071f: CALL 0x084b3b99
0x080c0724: TEXT ptr 0x0849d298
... (cutscene: TEXTs, op 0x0F placements, NATIVE 0x08049649)
0x080c07aa: op 0x0F ent 26 -> (256,160) = tile (32,20)   ; places the Forked Branch NPC
0x080c07b8: op 0x19
0x080c07bb: FLAG436=1
0x080c07bf: JMP 0x080c0036   ; back to main loop
```

So after the Heyhoo cutscene, **ent 26 is placed immediately** (no re-entry needed),
and FLAG436=1 makes the entry place it again on subsequent 6/14 entries.

## 3. The SEL=11 menu and the SWITCH n=4 indexing (re-verified)

### 3.1 The menu the parent opened was the generic SPEAK menu, not SEL=11

When the tile SWITCH n=11 at `0x080c0065` receives SEL=0 it falls through to
`0x080c0093: JMP 0x080c0401`, which is the **generic SPEAK menu**:

```
0x080c0401: CALL 0x084a9eee
0x080c0406: MENU count=4 items=[1,2,3,4] items@0x084aab26 pred@0x084aab54
0x080c0410: SWITCH n=4 targets=[0x080c0571, 0x080c0580, 0x080c058f, 0x080c05da]
0x080c0422: JMP 0x080c0036
```

All four targets are pure "speak the word" handlers (`CALL 0x080be412` + a
word-specific routine, then back to the loop). The parent's observed pc
**`0x080c0407` = MENU `0x080c0406` + 1** — this is the SPEAK menu, proven by the pc.
The identical-looking menus are distinguished **only by pc** (and by what follows
the selection):

| menu | MENU address | pc while open | item-2 (Hif-hif) target | result |
|---|---|---|---|---|
| generic SPEAK (SEL=0 fall-through) | `0x080c0406` | `0x080c0407` | `0x080c0580` | speaks "Hif-hif...", no flag |
| generic (SEL=3/4/5/6) | `0x080c042c`/`0x080c0452`/`0x080c0478`/`0x080c049e` | +1 | `0x080c0580` | speaks "Hif-hif...", no flag |
| **SEL=10 Red Marble** | `0x080c104c` | `0x080c104d` | `0x080c106d` | **FLAG172=1** |
| **SEL=11 Forked Branch** | `0x080c10a3` | `0x080c10a4` | `0x080c10c4` | **FLAG200=1** |

All four menus show the same four items `[Hamha, Hif-hif, Tack-Q, Digdig]`
(items `[1,2,3,4]` at `0x084aab26`). **The items do not identify the menu; the pc
does.** The parent selected Hif-hif in the SPEAK menu, so no flag could result.
That behaviour is correct, not a defect in the static claim.

### 3.2 SWITCH n=4 indexing is 1-based — Hif-hif IS the right choice in the SEL=11 menu

Two independent confirmations:

1. **Decompiled `Event_CmdSwitch` (`0x080029fc`)** (rubber_band_trigger report):
   the SWITCH index is the u16 at `0x03001fac`, 1-based: selector 1 → target[0],
   selector 0 falls through.
2. **Live-confirmed case, 6/8:** SWITCH n=6 at `0x080b86c5`, targets
   `[0x080b8a11, 0x080b8a2e, 0x080b8a4b, ...]`; live, sel=1 → RELOAD 1 (via
   target[0] `0x080b8a11`), sel=2 → RELOAD 2 (target[1]), sel=3 → RELOAD 9
   (target[2] `0x080b8a4b`, RELOAD 9 at `0x080b8a58`). Selector N → target[N−1].

Applied to the SEL=11 menu's SWITCH n=4 at `0x080c10ad`, targets
`[0x080c0571, 0x080c10c4, 0x080c058f, 0x080c05da]`:

- SEL=1 (Hamha) → target[0] `0x080c0571` → speak Hamha.
- **SEL=2 (Hif-hif) → target[1] `0x080c10c4` → `CALL 0x084ad707` →
  `FLAG200=1` at `0x080c10c9`, `FLAG436=0` at `0x080c10cd`, `SETVAR var9=46`,
  TEXT `0x0846c644` "You got / [v2][f6 ff]!".**
- SEL=3 (Tack-Q) → target[2] `0x080c058f` → speak Tack-Q.
- SEL=4 (Digdig) → target[3] `0x080c05da` → speak Digdig.

The menu result is the **1-based position**, not the word ID (proven by the 6/6
Putput menu: items `[1,2,3,4,61]`, position 5 → target[4] → Putput; a word-ID
index of 61 could not index a 5-target SWITCH). So **in the SEL=11 menu, Hif-hif
(item 2) is the correct and only selection that grants FLAG200**. The earlier
reports concluded Hif-hif correctly; the error was only in how SEL=11 is reached,
not in which item to pick once there.

The SEL=10 menu is the parallel structure: SWITCH n=4 at `0x080c1056`, targets
`[0x080c0571, 0x080c106d, 0x080c058f, 0x080c05da]`; item 2 → `0x080c106d` →
**FLAG172=1** (Red Marble) at `0x080c1072`, FLAG413=0. Only target[1] differs
between the two menus; targets [0], [2], [3] are shared speak handlers.

## 4. Answers to the four questions

1. **What produces SEL=11?** Entity 26's ACTION record (circle, centre
   `(npc_x+16, npc_y+32)`, radius < 40 px), triggered by an A-press while
   Hamtaro's centre is inside that circle. Entity 26 is at **tile (32,20)**
   (pixel (256,160)). It is **not a tile**: the attr map contains no `0x040B` or
   `0x0AC0` anywhere (distinct values: `f000`, `0401` sel=1, `0000`, `0402` sel=2,
   `0003` ACTION sel-3 ×7, `0007` dirt ×28, `f880` Tile-B sel=2, `e000`). The dirt
   circle is `0x0007` = SEL=7, and only as the feet tile.
2. **Which menu did the parent open?** The generic SPEAK menu (MENU `0x080c0406`,
   pc `0x080c0407`), reached by the SEL=0 fall-through (`0x080c0093` →
   `0x080c0401`). Distinguish live by pc: SPEAK `0x080c0407`, SEL=10
   `0x080c104d`, SEL=11 `0x080c10a4`. Also check `sel=` in the funland log before
   the menu opens: it must read **11** for the Forked Branch menu.
3. **SWITCH n=4 indexing:** 1-based, confirmed twice (§3.2). SEL=2 (Hif-hif) →
   target[1] → FLAG200=1. The earlier Hif-hif conclusion stands.
4. **Is SEL=11 producible as the room stands?** **Not yet — but the blocker is a
   missing prerequisite, not a dead end.** Entity 26 is absent because FLAG436==0
   (the Heyhoo cutscene has not run). Once the Heyhoo cutscene runs (§2),
   FLAG436=1 and ent 26 is placed (immediately by the cutscene, and on every
   later entry). No other flag/var/NPC state is needed. The parallel SEL=10
   (Red Marble) path is **currently blocked on FLAG413**, which no script in the
   ROM ever sets to 1 — read it live; if it is 0, ent 25 is absent and SEL=10
   cannot fire until whatever sets FLAG413 (native or initial save state,
   not established statically) does so. That does **not** block the Forked
   Branch, which needs only FLAG436.

## 5. Corrections to earlier reports

- **wild_static §2.2 / wild_614_routes / wild_68_routes §2:** the SEL=11 menu →
  Hif-hif → FLAG200=1 chain is correct, but the trigger was misattributed to the
  dirt circle. The dirt circle is the SEL=7 trigger (Heyhoo prerequisite), not
  SEL=11. SEL=11 comes from entity 26's record at (32,20), gated on FLAG436.
- **`locations.json` "Heyhoo required" is correct** (as a prerequisite): Heyhoo
  (word 48) must be spoken in the SEL=7 menu to run the cutscene that spawns the
  Forked Branch NPC. The earlier "do NOT silently correct locations.json" note
  remains right, but for a better reason: the requirement is real, it just lives
  one step upstream of the Forked Branch menu.
- **Parent's live note "SEL=1 was the Tile B lookahead hitting the sel=1 strip at
  rows 0–3" is wrong:** the sel=1 strip (`0x0401`) is at **rows 6–9, cols 26–32**,
  not rows 0–3. Hamtaro at (28,6) was standing **on** a sel=1 AUTO tile.
- **Parent's note "6/11 sel=3 is rows 24–25" was already corrected to rows 36–37;**
  the analogous correction here: the 6/14 south sel=2 strip (`0x0402`) is at
  **row 36, cols 19–33**, not row 24.
- The `0x0003` tiles (7 total, incl. row 13 cols 24–25) are ACTION sel-3 tiles;
  X-pressing one with it as the feet tile gives SEL=3 (generic speak menu), not
  anything Forked Branch-related.

## 6. Concrete live procedure

Prereqs: in 6/14 (scene=6, sub=14), scene byte held at 6 (`fix_scene6_pf.lua`),
FLAG195=1. All RAM addresses below are live-read addresses; flag byte =
`0x03002170 + (flag>>3)`, mask = `1 << (flag&7)`.

### Step 0 — verify state (one Lua read; do not skip)

| value | address | expected |
|---|---|---|
| VAR197 | `0x02003A55` (byte var 197 = `0x02003990+197`) | **1** |
| FLAG412 | byte `0x030021A3`, mask `0x10` | 0 |
| FLAG436 | byte `0x030021A6`, mask `0x10` | 0 |
| FLAG200 | byte `0x03002189`, mask `0x01` | 0 |
| FLAG413 | byte `0x030021A3`, mask `0x20` | (note for §6.5; expected 0) |
| ent 26 direction | entity base `u32[0x03002d88]` + `26*0x68`, byte `+0x60` | 0 now (not yet placed) |

- If VAR197==0: SEL=7 opens the SPEAK menu, not the Heyhoo menu. VAR197=1 is set
  by the 6/9 cutscene tail (`0x080b9cf9`, after `SETVAR var61=1`); the parent
  already watched the 6/9 wedding cutscene, so 1 is expected. If it reads 0, the
  6/9 event has not fired in this lineage — do not proceed; re-check 6/9 first.
- If VAR197==2: it becomes 3 on the next 6/14 entry (entry routine `0x080c0386`);
  re-enter, then SEL=7 opens the 12-item menu whose item 5 (Heyhoo) goes to
  `0x080c07dd` (a different routine from the one traced here — verify before using).
- If VAR197==3: SEL=7 opens the 12-item menu; item 5 → `0x080c07dd` (same caveat).

### Step 1 — SEL=7: stand ON the dirt circle, press X

- **Pin Hamtaro onto a dirt-circle tile, e.g. (28,16)** (rows 15–18, cols 24–30
  are `0x0007`; (28,16) is central). The dirt tiles are **not** AUTO exits, so
  pinning onto them is safe.
- **Pin OFF**, then **Tab+X** (one press; the tile selector fires on the A-press).
- **Check:** the funland log `sel=` field must read **7**, and the menu pc must be
  the Heyhoo menu (MENU `0x080c061e`, pc `0x080c061f`, `cnt=6`). If pc is
  `0x080c0407`, the press produced SEL=0 — the pin did not land on a `0x0007`
  tile (re-check the pos_overlay CELL) or VAR197==0.

### Step 2 — Heyhoo: select item 5

- The menu is `[Hamha, Hif-hif, Tack-Q, Digdig, Heyhoo, (empty)]`, count 6.
- **Select item 5 (Heyhoo, word 48).** Cursor row `0x030007a1` is 0-based, so
  Heyhoo is **row 4**. D-pad Down did not move this menu family reliably; adapt
  the per-frame cursor script to force `0x030007a1 = 4` while menu state
  (`0x03001f84`, u16) == 2, then X to confirm. Stop the cursor script after
  selecting.
- **Check:** the Heyhoo cutscene plays (TEXTs from `0x0849d298` etc.). When it ends
  (back to main loop pc `0x080c0038`), verify **FLAG412=1 and FLAG436=1**, and that
  **ent 26 is placed**: entity 26's direction byte (`+0x60`) is nonzero and its
  position (`+0x18`/`+0x20`, >>16) reads pixel (256,160) = tile (32,20).
- If the cutscene does not run (menu closes with no cutscene), the selection was
  not Heyhoo — re-check the cursor row (it must be 4, not 1).

### Step 3 — SEL=11: stand by entity 26, press X

- **Pin Hamtaro to (32,21)** (directly south of ent 26 at (32,20); open floor
  `0x0000`). **Pin OFF.** Face north (toward the NPC; facing is not checked by
  the record scan, but it is the natural interaction).
- **Tab+X** (one press).
- **Check before the menu opens:** the funland log `sel=` field must read **11**,
  and the menu pc must be **`0x080c10a4`** (MENU `0x080c10a3` + 1). If pc is
  `0x080c0407`, the press produced SEL=0 — Hamtaro is not inside ent 26's circle
  (re-check the pin CELL and ent 26's live position) or ent 26 is not placed
  (re-check FLAG436 and ent 26's direction byte). If pc is `0x080c104d`, you hit
  the SEL=10 (Red Marble) menu instead — you are standing by ent 25, not ent 26.

### Step 4 — Hif-hif: select item 2, verify FLAG200

- The menu is `[Hamha, Hif-hif, Tack-Q, Digdig]`, count 4.
- **Select item 2 (Hif-hif).** Cursor row `0x030007a1` = **1** (the existing
  `/tmp/menu_cursor614.lua` already forces 1 while state==2; confirm it is still
  loaded and active, or set cy=1 the same way). Stop the cursor script after
  selecting.
- **Check:** the "You got / [item]!" text (`0x0846c644`) plays, and **FLAG200=1**
  (byte `0x03002189`, mask `0x01`). FLAG436 is cleared to 0 by the grant
  (`0x080c10cd`) — that is expected (ent 26 will no longer be placed on re-entry;
  the Forked Branch is consumed by the Slingshot grant later anyway).
- **Save a named milestone immediately** (md5-verify): `wild-614-forkedbranch-2026-11-06.State`.
  Then continue to Putput (word 61) → 6/6 Slingshot grant.

### Step 5 — Red Marble (SEL=10) — separate, optional, currently gated

- Read FLAG413 live (byte `0x030021A3`, mask `0x20`). If it is 1, ent 25 is
  placed at (24,27); stand at (24,28) (distance 0 from its circle centre
  (208,248)) or (25,27), X-press, expect `sel=10` and menu pc `0x080c104d`,
  then select item 2 (Hif-hif) → FLAG172=1.
- If FLAG413 is 0 (expected), **ent 25 is absent and SEL=10 cannot fire**.
  No script in the ROM sets FLAG413=1 (only the grant clears it at `0x080c1076`),
  so whatever sets it is a native or initial save state — not established here.
  Do not force it; note it as an open item. It does not block the Forked Branch.

## 7. Evidence / scripts

Probes written for this trace (all read-only, in `~/workspace/hamtaro/`):

- `g14_a.py` — 6/14 entry, SWITCH n=11 targets, SEL=10/11 paths, SWITCH n=4
  targets, FLAG200 path, entry CALL `0x080c0386`.
- `g14_b.py` — SEL=3/4/5/6 menu follow-ups (all target[1]=`0x080c0580`, speak
  Hif-hif), `0x080c0386` region, 6/8 SWITCH indexing check, op 0x20 site.
- `g14_c.py` — `0x080c0395`/`0x080c0399` region, speak handlers, reclist parse.
- `g14_d.py` — all commands `0x080c0380`–`0x080c0560` (found the SPEAK menu at
  `0x080c0401`–`0x080c0410` and pc `0x080c0407` = MENU+1), 4/12 op 0x20 calibration,
  SEL=7 path, scene-6 descriptors.
- `g14_e.py` — scene-6 descriptors, VAR96 dispatch, SEL=7/8/9 paths.
- `g14_f.py` — room data at `0x080c13d0`, entry CALL `0x080c010f` raw commands.
- `g14_g.py` / `g14_h.py` / `g14_i.py` / `g14_j.py` — capstone disassembly of the
  record scan `0x08007e28`, circle test `0x08007ed4`, rect test `0x08007fa0`,
  tile selector `0x0800761c`, caller `0x080068a6` (with literal-pool resolution).
- `g14_k.py` — op 0x0F placements in 6/14, op 0x0F handler `0x080021c0`.
- `g14_l.py` — op 0x0F coordinate calibration (all values exact multiples of 8),
  6/14 entry placements.
- `g14_m.py` — entry-flow DFS, attr map around (24,27)/(32,20)/(28,5)/(4,10),
  op 0x0F near the visible NPCs.
- `g14_n.py` — entry branch flow (`0x080c0225`/`0x080c0232`/`0x080c0261`),
  ent 25/26 animation pointers.
- `g14_o.py` — linear flow `0x080c029a`–`0x080c02f6`, full 6/14 walkability grid.
- `g14_p.py` — commands `0x080c02b7`–`0x080c02f6` (FLAG413/FLAG436 entry gates),
  unmapped attr values.
- `g14_q.py` — ROM-wide writers/readers of FLAG413/FLAG436/FLAG172/FLAG200.
- `g14_r.py` — FLAG436=1 context (Heyhoo cutscene `0x080c0709`).
- `g14_s.py` — VAR197 writers/readers, SEL=7 VAR197==2/==3 paths, FLAG412==1 path,
  FLAG436=1 context.
- `g14_t.py` — VAR197=1 context in 6/9 (`0x080b9cf9`, after `SETVAR var61=1`).

Key external sources re-used: `wild_static_2026-11-05.md` §2.2, `wild_614_routes_2026-11-06.md`,
`wild_68_routes_2026-11-06.md` §2/§6, `ghidra_pass2_2026-11-05.md` (op 0x20 handler
`0x08002b30`, record layout, 4/12 calibration), `2.12_to_2.9_trigger_report.md`
(tile selector `0x0800761c`, 1-based dispatch), `rubber_band_trigger_2026-11-06.md`
(decompiled `Event_CmdSwitch` `0x080029fc`, 1-based), `liber214c_report.md` §4.1
(op 0x35 attr-blob format — used to exclude op 0x35 as an entity spawner),
KB `event_scripts.md` opcode table (op 0x0F place entity, op 0x20, op 0x24 menu),
KB `structs.md` (record layout `+0x06` behaviour bits), live attr dump
`/tmp/attr_614.txt` (48×48, re-read this session).

## 8. Open items (not blockers for FLAG200)

- FLAG413 has no script writer that sets it to 1; if live FLAG413==0, the Red
  Marble NPC (ent 25) is absent and SEL=10 is unobtainable until its setter is
  found (native trace or live observation needed).
- VAR197==2/==3 SEL=7 paths (8-item / 12-item menus, Heyhoo target `0x080c07dd`)
  were not fully traced; the procedure above assumes VAR197==1 (expected).
- The visible NPCs at (28,5) (ent 10/13) and (4,10) are placed by cutscene/other
  code, not by the entry placements traced here; their identities do not affect
  the Forked Branch chain.
