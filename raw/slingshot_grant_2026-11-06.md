# Slingshot grant — exact trigger in 6/6 (static trace, 2026-11-06)

**Verdict in one line:** the 5-item Slingshot menu is reached by **SEL=3** in the
6/6 tile SWITCH (n=6 at `0x080b4c89`, target[2] `0x080b4ee0`), and SEL=3 is
produced by **standing on a `0x0003` tile and pressing X** — the same
stand-on-and-press mechanism as 6/14's dirt circle (SEL=7). The two NPCs the
parent talked to give SEL=0 (no record/tile hit) → the generic SPEAK menu.
The menu itself and the grant gates in wild_static §2.3 are **correct**; the
trigger was never specified there, and it is a tile SEL, not an NPC talk.

## 1. The 6/6 room loop and the SWITCH n=6 map

6/6 entry `0x080b4c50` → CALL `0x080b4cf7` (VAR140 stage advance), CALL
`0x080b4d4e` (setup: OP35 attr blob, NPC placements, RECORDS) → PLAYERLOOP
`0x080b4c62`, OP41 → VAR96 branches (==4 exit menu `0x080b4cc5`, ==2 award
`0x080b4e56`, ==3 learn `0x080b4e43`) → **SWITCH n=6 at `0x080b4c89`**:

| SEL | target | effect |
|---|---|---|
| 1 | `0x080b4e8f` | NATIVE `0x080498f5`; BRFLAG flag11 → RELOAD 13 (**6/13** exit) |
| 2 | `0x080b4eba` | 4-item word menu, MENU `0x080b4ebf` (pc `0x080b4ec0`) |
| **3** | **`0x080b4ee0`** | **SETVAR var18=16 → 5-item Slingshot menu, MENU `0x080b4ee9` (pc `0x080b4eea`)** |
| 4 | `0x080b4f0e` | SETVAR var18=19; if VAR140>=3 → 5-item menu `[1,2,3,4,50]` at `0x080b4f4f`; else 4-item menu `0x080b4f21` (pc `0x080b4f22`) |
| 5 | `0x080b4f74` | 5-item menu `[1,2,3,4,10]` at `0x080b4f79` (pc `0x080b4f7a`) |
| 6 | `0x080b4f9e` | 5-item menu `[1,2,3,4,10]` at `0x080b4fa3` (pc `0x080b4fa4`) |
| 0 / >6 | fall-through `0x080b4ca3` | NATIVE `0x0804988d`; BRFLAG flag9 → learn, flag8 → award, **flag6 → SPEAK menu** `0x080b4e69` → MENU `0x080b4e6e` (pc **`0x080b4e6f`**); else JMP back to loop |

The SEL=3 target (`0x080b4ee0`): SETVAR var18=16 → CALL `0x084a9eee` →
MENU count=5, items=[1,2,3,4,61] at `0x080b4ee9` (items `@0x080b6988`,
pred `@0x084aab54`) → SWITCH n=5 at `0x080b4ef3`, targets
[`0x080b4fd7`, `0x080b5546`, `0x080b559f`, `0x080b5740`, `0x080b574f`].

## 2. What produces SEL=3 — the `0x0003` tiles (stand on + X)

### 2.1 The tiles

From the parent's live attr dump (`/tmp/attr_66.txt`, 48 rows, no header,
line N = row N−1), the `0x0003` tiles are:

| tiles | position |
|---|---|
| (24,16), (24,17), (24,18) | vertical strip, col 24, rows 16–18 |
| (27,20), (28,20), (29,20), (30,20), (31,20) | horizontal strip, row 20, cols 27–31 |

These are open-floor tiles (not solid `0xf000`) with low 6 bits = 3 and
neither bit 10 (Tile A) nor bit 11 (Tile B) set — exactly the same shape as
6/14's dirt-circle `0x0007` tiles.

### 2.2 The mechanism (same as 6/14 SEL=7, forked_branch §2.1)

Tile selector `0x0800761c`, on A-press: if Tile A bit 10 → SEL = low 6
(AUTO); elif Tile B bit 11 → SEL = bits 6–9 (AUTO); elif A pressed: if
Tile A low 6 ≠ 0 → **SEL = Tile A low 6**; elif Tile B bits 6–9 ≠ 0 →
SEL = Tile B bits 6–9; else no selector. For a feet tile of `0x0003`:
bit 10 = 0, bit 11 = 0, low 6 = 3 → **SEL=3 on X-press while standing on
the tile**. Walking onto the tile does nothing (bit 10 = 0, not AUTO) —
the X-press is required, and the pin can place Hamtaro directly on the
tile (pin overrides collision, as in 6/14).

**Best stand: (28,20)** — centre of the 5-tile horizontal strip, open
floor, and (see §2.3) clear of every placed NPC's interaction circle, so
the record scan cannot overwrite SEL=3. Alternate: (24,17) (centre of
the vertical strip) — but see the ent-16 caveat in §2.3.

### 2.3 The NPC-record caveat (not confirmed; does not block the tile route)

6/6's RECORDS op (`0x080b4df7`) carries `recl_src=0`, which the op 0x20
handler (`0x08002b30`, disassembled this session) resolves as index 0
into a **RAM** table at `0x03002ba0` — so the room's record list is not
statically enumerable from the ROM. A ROM-wide scan of the record pool
(`0x080e2000`–`0x080e2a40`, 207 record-like hits) found exactly one
selector-3 ACTION record, **ent 16 sel=3 at `0x080e2350`** (circle r=40,
off (16,16)), in reclist `0x080e23b0` — but that reclist is referenced
only by op 0x20 sites at `0x08055989`/`0x080559a3` (**scene 2, Sunny
Peak**), not by 6/6 code. It is **not** 6/6's list; do not use it to
conclude ent 16 has a sel=3 record in 6/6.

NPCs placed at 6/6 entry with the current state (VAR140=1, VAR19=0,
FLAG234=0): ent 10 (9,24), ent 15 (22,11), ent 16 (27,14), ent 19
(22,14) [routine `0x080b66f5` places it at (9,10) first, routine
`0x080b645b` re-places it at (22,14)], ent 30 (12,16), ent 31 (17,17),
ent 29 (30,11); ents 8/18/20 at (0,0) (hidden). Ent 13 is **not**
placed (VAR19=0); ent 28 is **not** placed (VAR140<5).

Live discriminator (optional, not required for the grant): read the
installed record slots from RAM (`0x030021e0`, 32 slots) — if any ACTION
record has selector 3, note its entity; the tile route at (28,20) works
regardless, because the menu only cares that SEL=3 reaches the SWITCH.

One caution for the alternate tile (24,17): **if** ent 16 (at (27,14))
has an ACTION record with circle r=40 off (16,16) in 6/6, its centre is
(232,128) and a player centre at (24,17) = (208,160) is exactly 40.0 px
away — the circle test requires strictly < 40, so no hit; but (24,16)
= (208,152) is 33.9 px away and **would** hit, overwriting SEL=3 with
that record's selector. Prefer (28,20): distance from ent 16's
hypothetical centre is 56.6 px, and from every other placed NPC it is
farther — no record can overwrite SEL=3 there.

## 3. Why the two NPC talks opened the 4-item menu at pc `0x080b4e6f`

The parent talked to the rug hamster (~(2,16)) and the pink hamster
(~(18,3)) and both times got the 4-item menu [Hamha, Hif-hif, Tack-Q,
Digdig] at pc `0x080b4e6f`. That pc is **MENU `0x080b4e6e` + 1 — the
generic SPEAK menu**, reached only via the SEL=0 fall-through:
`0x080b4ca3` NATIVE `0x0804988d` → BRFLAG flag6 → `0x080b4e69` CALL
`0x084a9eee` → MENU `0x080b4e6e` → SWITCH n=4 at `0x080b4e78`,
targets [`0x080b4fc8`, `0x080b5537`, `0x080b5581`, `0x080b5740`] (all
speak-the-word handlers). The NATIVE `0x0804988d` (same family as the
doorway NATIVEs that set FLAG10–13) evidently sets FLAG6=1 when an
X-press finds no tile/record selector — i.e. a "talk to nothing in
particular" press falls through to SPEAK.

So those two NPCs produced **SEL=0**: they have no ACTION record that
hit (or no ACTION record at all in this room state). They are talk-only
NPCs; speaking a word to them cannot open the Slingshot menu. This is
the same pattern as 6/14, where the generic SPEAK menu (pc `0x080c0407`)
and the SEL=11 Forked Branch menu (pc `0x080c10a4`) showed identical
items and were distinguishable **only by pc**.

Menu-pc table for 6/6 (pc = MENU address + 1):

| menu | MENU address | pc while open | distinguishes |
|---|---|---|---|
| generic SPEAK (SEL=0 + FLAG6) | `0x080b4e6e` | **`0x080b4e6f`** | the parent's menu — speak only |
| SEL=2 | `0x080b4ebf` | `0x080b4ec0` | 4-item, different SWITCH |
| **SEL=3 Slingshot** | **`0x080b4ee9`** | **`0x080b4eea`** | **5-item `[1,2,3,4,61]`** |
| SEL=4 (VAR140<3) | `0x080b4f21` | `0x080b4f22` | 4-item |
| SEL=4 (VAR140>=3, FLAG467) | `0x080b4f4f` | `0x080b4f50` | 5-item `[1,2,3,4,50]` (Bog chain) |
| SEL=5 / SEL=6 | `0x080b4f79` / `0x080b4fa3` | `0x080b4f7a` / `0x080b4fa4` | 5-item `[1,2,3,4,10]` |

## 4. The grant — gates and exact writes (all satisfied in the current save)

In the SEL=3 menu, SWITCH n=5 at `0x080b4ef3` (1-based: selector N →
target[N−1], confirmed in forked_branch §3.2):

- Item 1 (Hamha) → `0x080b4fd7` → Spat-exit path (SEL=VAR140 SWITCH n=6
  at `0x080b4fe9`; VAR140=1 → target[0] `0x080b5008` — not the grant).
- Item 2 (Hif-hif) → `0x080b5546` → CALL `0x084ad707` → BR VAR19==3 →
  back to loop (no flag).
- Item 3 (Tack-Q) → `0x080b559f` → NATIVE/var0 dialogue branch → back
  to loop.
- Item 4 (Digdig) → `0x080b5740` → CALL `0x084ae8c1` → back to loop.
- **Item 5 (Putput, word 61) → `0x080b574f`** → CALL `0x080be412` →
  CALL `0x084afc3e` → CALL `0x084ac58d` → BRFLAG flag196 sense=1 →
  `0x080b5776` (already owned — CALL `0x080b6263`, back to loop) →
  BRFLAG flag195 sense=1 → `0x080b5780` → BRFLAG flag200 sense=1 →
  `0x080b579c` → CALLs `0x080b6272`, `0x080b6281`, `0x080b5bab` →
  **FLAG195=0 at `0x080b57bd`, FLAG200=0 at `0x080b57c1`, FLAG196=1 at
  `0x080b57c5`** → CALL `0x080b6290` → **SETVAR var140=2 at `0x080b57ce`**
  → JMP `0x080b5ab4` (back to the room loop).

Gate check against the current save (FLAG195=1, FLAG200=1, FLAG196=0,
FLAG131=1 Putput known, VAR140=1): FLAG196=0 passes the first branch,
FLAG195=1 routes to `0x080b5780`, FLAG200=1 routes to `0x080b579c` —
**the grant fires**. No VAR140 gate on the menu itself (the SWITCH
routes SEL=3 unconditionally; VAR140 only matters for the entry-stage
advance in CALL `0x080b4cf7`: 0→1, 2→3, 4→5 — current VAR140=1 takes
the else path, SETVAR var431=0). No VAR19 gate on the grant (VAR19==3
is only read by the item-1 Spat-exit path and the Bog fragment). The
5-item menu lists Putput because it is known (FLAG131=1; menu predicate
`@0x084aab54` filters by known words).

## 5. Concrete live procedure

Prereqs: in 6/6 (scene=6, sub=6), scene byte held at 6
(`fix_scene6_pf.lua`), FLAG195=1, FLAG200=1, FLAG131=1. The parent is
currently in 6/6 with the SPEAK menu open (cursor script forcing cy=1)
— cancel it first with Tab+Z (2.0s hold) to return to free roam.

### Step 0 — verify state (one Lua read; do not skip)

| value | address | expected |
|---|---|---|
| FLAG195 | byte `0x03002188`, mask `0x08` | 1 |
| FLAG200 | byte `0x03002189`, mask `0x01` | 1 |
| FLAG196 | byte `0x03002189`, mask `0x02` | 0 |
| FLAG131 (Putput) | byte `0x03002180`, mask `0x08` | 1 |
| VAR140 | byte var 140, `0x02003A1C` | 1 |

### Step 1 — SEL=3: stand ON a `0x0003` tile, press X

- **Pin Hamtaro to (28,20)** (centre of the row-20 `0x0003` strip,
  cols 27–31; open floor). **Pin OFF.**
- **Tab+X** (one press; the tile selector fires on the A-press — do
  NOT walk onto the tile, bit 10 = 0 so walking does nothing).
- **Check:** the funland log `sel=` field must read **3**, and the menu
  pc must be **`0x080b4eea`** (MENU `0x080b4ee9` + 1) with **cnt=5**.
  If pc is `0x080b4e6f`, the press produced SEL=0 — the pin did not
  land on a `0x0003` tile (re-check the pos_overlay CELL; it must read
  (28,20), and the feet tile must read `0x0003`).

### Step 2 — Putput: select item 5

- The menu is `[Hamha, Hif-hif, Tack-Q, Digdig, Putput]`, count 5.
- **Select item 5 (Putput, word 61).** Cursor row `0x030007a1` is
  0-based, so Putput is **row 4**. The per-frame cursor scripts fight
  (newest loaded wins): load a fresh copy forcing `0x030007a1 = 4`
  while menu state (`0x03001f84`, u16) == 2 — the same pattern as
  `/tmp/menu_cursor614_hey.lua` (cy=4) for the Heyhoo menu — then X
  to confirm. Stop the cursor script after selecting.
- **Check:** the grant sequence runs and **FLAG196=1** (byte
  `0x03002189`, mask `0x02`), **FLAG195=0**, **FLAG200=0**,
  **VAR140=2**. The "You got / [item]!" text (`0x0846c644` family)
  plays.
- **Save a named milestone immediately** (md5-verify):
  `wild-66-slingshot-2026-11-06.State`. Then continue to the sel-17
  award (VAR140=4 chain) and the Spat exit.

### Step 3 — if SEL=3 does not fire from the tile (diagnostic)

- Re-check the pin CELL and feet tile (`0x0003` at (28,20)).
- Try the alternate tile (24,17) — but note the ent-16 caveat in
  §2.3 (if a record overwrites SEL=3 there, the menu pc will not be
  `0x080b4eea`).
- Optional record check: read the installed record slots from RAM
  (`0x030021e0`, 32 slots — see forked_branch §1.3 for the scan) and
  look for an ACTION record with selector 3. If one exists, its
  entity's tile is an alternate trigger (stand adjacent, X-press). If
  none exists, the tile is the only trigger — do not go hunting for
  an NPC.

## 6. Corrections / notes for earlier work

- **wild_static §2.3:** the Slingshot menu → Putput → grant chain is
  correct in every address, but the trigger was never specified. It is
  **SEL=3 via the `0x0003` tiles**, not (as the "inventor room"
  framing might suggest) a talk-to-the-Inventor menu. The Inventor
  (ent 16, at (27,14)) stands just north of the `0x0003` strip, but
  the menu is opened by the tile selector, and the two NPCs the parent
  tried both yield SEL=0 → SPEAK.
- **wild_68_routes §2 (6/6 row):** only SEL=1 was listed. The full
  SWITCH n=6 map is in §1 above; SEL=3/4/5/6 are word menus, not
  exits. SEL=1 → 6/13 is the room's only tile exit.
- The 0x0003 tiles are the 6/6 analogue of 6/14's dirt circle
  (`0x0007` → SEL=7): a low-6-bits-only tile that yields its selector
  on an A-press while stood upon. The same "pin onto it, pin OFF,
  X-press" procedure applies.
- **Open item (not a blocker):** 6/6's NPC ACTION records are not
  statically enumerable (recl_src=0 → RAM table). The tile route
  makes this moot for the Slingshot, but any future 6/6 NPC-trigger
  work (e.g. the sel-17 award's exact entry selector, wild_static
  §3.1 "not pinned") will need the live record-slot read.
- The SEL=4 (VAR140>=3, FLAG467) menu `[1,2,3,4,50]` item 5 →
  `0x080b5836` is the Bog+Inventor quest fragment (VAR140/FLAG173
  chain) — the sel-17 award's neighbourhood, not the Slingshot.

## 7. Evidence / scripts

Probes written for this trace (all read-only, in `~/workspace/hamtaro/`):

- `sl_a.py` — 6/6 entry, SWITCH n=6 targets (SEL=3 → `0x080b4ee0`).
- `sl_b.py` — linear traces of all six SWITCH targets.
- `sl_c.py` — all MENU ops in `0x080b4c00`–`0x080b6000` (SPEAK at
  `0x080b4e6e` found); VAR96==2/3/4 branches.
- `sl_d.py` — fall-through after SWITCH (NATIVE `0x0804988d`,
  FLAG6 → SPEAK); refs to `0x080b4e6e`/`0x080b4ee0`.
- `sl_e.py` — FLAG6 path; op 0x20 sites (`0x080b4df7`,
  `0x080b6e17`); entry CALL `0x080b4cf7` VAR140 branches.
- `sl_f.py` — entry CALL `0x080b4d4e`; VAR140 branches; op 0x20 raw
  bytes (recl_src=0).
- `sl_g.py` — op 0x0F placements in 6/6 code.
- `sl_h.py` — CALL `0x080b6941` VAR140 SWITCH; op 0x20 handler
  `0x08002b30` disassembly (RAM table `0x03002ba0`).
- `sl_i.py` — handler literal-pool resolution (table base
  `0x03002ba0`, RAM — not ROM-readable).
- `sl_j.py` — entry NPC-placement routines (VAR140 SWITCHes).
- `sl_k.py` — grant path `0x080b574f`; Spat-exit path `0x080b4fd7`
  (attr-coord part failed: `/tmp/attr_66.txt` absent in this
  environment — coordinates taken from the parent's live dump
  instead, cross-checked against the no-header dump format).
- `sl_l.py` — grant continuation `0x080b5780`/`0x080b5792`; OP35 blob
  operand (`0x0823ba7c`, 288-byte LZ77 — not the full 48×48 map, so
  the live dump remains the attr authority).
- `sl_m.py` — grant `0x080b579c` (FLAG195=0 / FLAG200=0 / FLAG196=1 /
  VAR140=2); blob decompress attempt.
- `sl_n.py` — ROM-wide record-pool scan (207 hits; the only sel=3
  ACTION record is ent 16 at `0x080e2350`).
- `sl_o.py` — reclist `0x080e23b0` reconstruction ([ent16 coll,
  ent26 coll, ent27 coll, ent16 sel=3, ent26 sel=8, ent27 sel=9,
  sentinel, 0]).
- `sl_p.py` — reclist parse; refs to `0x080e23b0` (only at
  `0x08055989`/`0x080559a3`, scene 2).
- `sl_q.py` — scene-6 descriptor array (sub 6: entry `0x080b4c50`,
  f1 `0x080b69a0` native); op 0x20 sites using reclist `0x080e23b0`.
- `sl_r.py` — literal-pool refs to `0x03002ba0` (many — a global);
  sub-6 f1 is native code, not script.
- `sl_s.py` — routine `0x080b64e4` (ents 15/16/19); SWITCH n=5
  items 2/3/4 handlers; SEL=4 VAR140>=3 menu.

Key external sources re-used: `wild_static_2026-11-05.md` §2.3/§3.1,
`wild_68_routes_2026-11-06.md` §2/§6/§8, `forked_branch_sel11_2026-11-06.md`
§1.3/§2.1/§3.2 (record scan, tile selector, SWITCH 1-based),
`putput_lesson_2026-11-06.md` (op 0x0F calibration, VAR37), the parent's
live `/tmp/attr_66.txt` dump as quoted in the task, `ghidra_pass2_2026-11-05.md`
(op 0x20 handler `0x08002b30`), KB `event_scripts.md` (opcode table).
