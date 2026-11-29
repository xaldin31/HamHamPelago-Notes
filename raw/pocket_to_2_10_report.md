# Pocket → 2.10 with VAR110==3 — static trace

**Task:** trace every candidate route from the pocket (2.12 / 2.13 / 2.9) to 2.10
for the Arnie reunion, with the brother following (VAR110==3).
**Scope:** static-only, read-only. Builds on `digdig_intercept_report.md`,
`shopboy_native_report.md` (sboyn), `sel2_2.13_to_2.14_report.md` (s213),
`shopboy_block_report.md` (sboy), `sel9_fire_report.md`.
**Scripts:** `p210_a.py` … `p210_l.py` in `~/workspace/hamtaro/`.
**Date:** 2026-11-05.

## Headline verdict

**No route exists from the pocket to 2.10 with VAR110==3 in the traced code.**
The pocket with the brother following is a closed loop — 2.13 ↔ 2.12 → 2.9
(dead end) — with no exit to 2.10, 2.14, 2.8, 2.1, 2.6, or the world map.
Every candidate fails for a distinct, traced reason (§1–§4). The player must
reload a pre-brother savestate to make progress, and — critically — the
dig §6.3 reorder's second half (pick up the brother after Liber-T, then reach
2.10) has **no traced solution either**: after the brother is picked up in
2.12, the player is back in the same pocket with the same missing exit (§5).
Either an untraced mechanism exists (the `[0x03002c40]=3` destination-menu
writer, a FLAG127 native writer, or a route not yet decoded), or the vanilla
intended order differs from the assumed one. Do **not** attempt the reorder
until that gap is resolved — it gets Liber-T but strands the reunion.

---

## 1. 2.9 sel-8 → 2.10 (var416=7): circular, unusable for first entry

### 1.1 Whole-ROM census of var416 writes (byte var 416, `0x02003b30`)

All `op 0x2d` (write byte var) with var == 416, by root:

| Address | Value | Root |
|---|---|---|
| `0x080569f2` | 0 | 1.6 |
| `0x0805f511` | 0 | 2.8 |
| `0x080611ed` | 1 | 2.9 (map-select, else branch) |
| **`0x08061214`** | **7** | **2.9 (map-select, VAR40==10 branch)** |
| `0x08061269` | 2 | 2.9 (map-select, VAR40==12 branch) |
| `0x080664c8` | 1 | 2.14 (counter) |
| `0x08066502` | 2 | 2.14 (counter) |
| `0x08066794` | 3 | 2.14 (counter) |
| `0x080667b3` | 4 | 2.14 (counter) |
| `0x08066832` | 5 | 2.14 (counter) |
| `0x08066e1a` | 0 | 2.14 (setup A, VAR125==0) |
| `0x08066e23` | 4 | 2.14 (setup A, VAR125==1) |
| `0x08066e49` | 0 | 2.14 (setup A, VAR125>=2) |
| `0x08087c3c` | 3 | 4.2 |
| `0x08087d4e` | 1 | 4.2 |
| `0x08087d5b` | 2 | 4.2 |
| `0x08087d72` | 1 | 4.2 |
| `0x08087d7f` | 4 | 4.2 |
| `0x0809a37d` | 0 | 5.1 |
| `0x0809a930` | 0 | 5.1 |

No `op 0x41` (copy-to-var) targets var416 anywhere. No `op 0x2e`
(word var) targets var416 (different array).

**The only script write of var416=7 in the entire ROM is `0x08061214`,
root 2.9, inside the 2.9 map-select.**

### 1.2 The 2.9 map-select (`0x080611a1`) — the only path to 7

```
0x080611d1: FLAG[234]==1 -> 0x0806129c (skip; post-reunion only)
0x080611d9: VAR[40]==10 -> 0x08061214        (var416=7 branch)
0x080611e3: VAR[40]==12 -> 0x08061262        (var416=2 branch)
0x080611ed: VAR[416]=1                        (else branch)
            ... then VAR[40]=9 in every branch, return
0x08061214: VAR[416]=7; NATIVE 0x08049991; NATIVE 0x080172e9;
            CALL 0x08060faf; CALL 0x08060441;
            WORDVAR[42]=24; WORDVAR[43]=24; ... VAR[40]=9
0x08061262: VAR[416]=2; NATIVE 0x08049991; NATIVE 0x080172e9;
            VAR[110]==0 -> skip FLAG[252]=0;
            CALL 0x08060faf; CALL 0x08060441;
            CALL 0x08060b0e (guidance); VAR[40]=9
```

VAR40 is the last-subscene register (the subscene the player came from).
**VAR40==10 means "entered 2.9 from 2.10".** So var416=7 is set only when
entering 2.9 from 2.10. The map-select overwrites var416 on every 2.9 entry,
so no prior value survives.

### 1.3 No native writer produces 7

- The map-select natives `0x08049991` / `0x080172e9` are **map loaders**
  (disassembled from the even entry points `0x08049990` / `0x080172e8`:
  they read a u16 map id, call `0x08009754`, then call the
  decompress/copy helper `0x08049948`). They do not write var416.
- The only literal `0x02003b30` (the var416 address) in the ROM is at
  `0x0809ab06` (scene 5.1 code) — a read, not a write of 7, and in any case
  the 2.9 map-select overwrites var416 on entry.
- The 2.14 setup A (`0x08066dfa`) sets VAR416 from VAR125: 0 → 0,
  1 → 4, ≥2 → 0. Never 7. The 4.2 writes are 1/2/3/4. Never 7.
- (Open, unchanged: the live var416=3 value is native-written by an
  unidentified writer — candidates remain the `0x0d` RELOAD handler
  `0x08001dbc` and the guidance routine. No candidate writes 7.)

### 1.4 The sel-8 gate is the record, not a var416 check

The sel-8 handler (`0x08060605`) does **not** test var416. It does a map-load
native, `op 0x41` VAR96 = produced selector, entity placement, CALL
`0x084aa220`, FLAG[690]=0, then reloads to 2.10. The gate is whether the
sel-8 **record** exists in the loaded map variant (var416=7 map: yes;
var416=2 map: no — consistent with the earlier "7/7b yes, 2 no" note).
Confirmed by the attribute maps (§3.3): neither 2.9 map blob contains a
sel-8 **tile**, so the trigger must be a record present only in the
var416=7 variant.

### 1.5 Verdict (§1)

**VAR40==10 is the only path to var416=7. The circularity is confirmed and
definitive: entering 2.9 from 2.10 sets VAR40==10 → var416=7 → sel-8
record exists → sel-8 → 2.10. To FIRST reach 2.10 via sel-8 you would need
var416=7, which requires already having been in 2.10. sel-8 is unusable as
a first-entry route to 2.10.**

---

## 2. The 2.1 / 2.6 / 2.8 Digdig return holes with VAR110==3: they work — but are unreachable from the pocket

### 2.1 Brother-routine call census — the decisive result

Every `op 0x1e` CALL to the brother routine (`0x0805738b` / `0x08057399`),
by root:

| Call site | Target | Root |
|---|---|---|
| `0x08060583`, `0x080606ee`, `0x08060761`, `0x08060c36`, `0x08060eb2`, `0x08060ee8`, `0x08060f1e` | `0x0805738b` | 2.9 |
| `0x08063b56`, `0x08063f3f`, `0x080641e3` | `0x0805738b` | 2.12 |
| `0x08063b87`, `0x08063b96`, `0x08063ba5`, `0x08063c5a`, `0x08063d6b` | `0x08057399` | 2.12 |
| `0x08064ab9` | `0x0805738b` | 2.13 |
| `0x08064ac8`, `0x08064ad7`, `0x08064ae6`, `0x08064bbd`, `0x08064cde` | `0x08057399` | 2.13 |
| `0x080cc8cc` | `0x08057399` | 9.1 |

**Zero brother-routine calls in 2.1-, 2.6-, or 2.8-rooted code.** The brother
routine is a script routine reachable only via `op 0x1e` CALL, so it
**cannot** fire in 2.1, 2.6, or 2.8. The brother does not block any of the
three return holes.

### 2.2 2.1 sel-1 case 4 Digdig (`0x080578f3`) → world map

```
0x080578b4: CALL 0x084a9eee; op 0x24 (4-item menu)
0x080578c3: SWITCH n=4 -> [0x0805788c, 0x080578da, 0x080578e9, 0x080578f3]
  case 1 (0x0805788c): CALL 0x084ad5f5 (Hamha) -> loop
  case 2 (0x080578da): CALL 0x084ad6a0 (Hif-hif) -> loop
  case 3 (0x080578e9): CALL 0x084ad8bc (Tack-Q) -> loop
  case 4 (0x080578f3): FLAG[16]==0 -> 0x0805792b
                       FLAG[235]==1 -> 0x0805792b
                       else: CALL 0x084b4567; VAR[126]==2 -> 0x0805791d
                             TEXT "…need to find Pepper first." -> loop
0x0805792b: op 0x23; op 0x23; CALL 0x084ae77c; op 0x0b;
            CALL 0x084aa220; NATIVE 0x08020769; VAR[37]=4;
            LOAD scene 10 (world map) at 0x08057955
```

Gated only by FLAG16==0 OR FLAG235==1. Live FLAG235==1 (Oxnard reunited).
**No brother call, no VAR110 check. Works with VAR110==3.**

### 2.3 2.6 sel-9 case 4 Digdig (`0x0805d0f4`) → world map

2.6 entry `0x0805cb2c` → wait loop `0x0805cb3b` → dispatch SWITCH n=10 at
`0x0805cb6a`; sel-9 → target[8] = `0x0805d09b`:
```
0x0805d09b: CALL 0x084a9eee; op 0x24 (4-item menu)
0x0805d0aa: SWITCH n=4 -> [0x0805ce9e, 0x0805d0c1, 0x0805d0d0, 0x0805d0f4]
  case 4 (0x0805d0f4): FLAG[16]==0 -> 0x0805d12c
                       FLAG[235]==1 -> 0x0805d12c
                       else: "need to find Pepper" text -> loop
0x0805d12c: WORDVAR[34]=192; WORDVAR[35]=216; CALL 0x084ae77c;
            op 0x0b; CALL 0x084aa220; NATIVE 0x08020769; VAR[37]=4;
            LOAD scene 10 (world map) at 0x0805d15d
```

Identical gate to 2.1. **No brother call, no VAR110 check. Works with
VAR110==3.**

### 2.4 2.8 sel-7 case 4 Digdig (`0x0805f21b`) → world map (direct)

2.8 entry `0x0805ec20` → wait loop `0x0805ec2a` → dispatch SWITCH n=12 at
`0x0805ec59`; sel-7 → target[6] = `0x0805ed9b`:
```
0x0805ed9b: CALL 0x084a9eee; op 0x24 (4-item menu)
0x0805edaa: SWITCH n=4 -> [0x0805ef47, 0x0805f04e, 0x0805f0d9, 0x0805f21b]
  case 4 (0x0805f21b): WORDVAR[34]=152; WORDVAR[35]=200;
                       CALL 0x084ae77c; WORDVAR[34]=152; WORDVAR[35]=200;
                       CALL 0x084aa220; NATIVE 0x08020769; VAR[37]=4;
                       LOAD scene 10 (world map) at 0x0805f24b
```

**Correction to the parent summary / dig §6.3:** the 2.8 return hole is a
**direct** world-map load. It does **not** call the Digdig word-use routine
(`0x084ae8c1` lives at `0x0805f211`, a different address reached via
another path), does **not** go through the destination menu, has **no flag
gate**, **no brother call, and no VAR110 check**. It works with VAR110==3
unconditionally. (The live playthrough's "destination menu choice 7" for
the 2.8 return was a misattribution — there is no destination menu on this
path.)

### 2.5 Corrections established while tracing §2

**(a) Destination-menu choice mapping — "choice 7 → world map" is wrong.**
Destination menu (`0x08057191`): `op 0x24` 9-item menu, SWITCH n=9
(1-based) → targets in order:

| Choice | Sets | Post-menu result (2.8 switch `0x0805ec98`, n=4, 1-based) |
|---|---|---|
| 1 | VAR15=1, VAR96=1 | LOAD 2 (hub) |
| 2 | VAR15=4, VAR96=1 | LOAD 2 (hub) |
| 3 | VAR15=8, VAR96=1 | LOAD 2 (hub) |
| 4 | VAR15=10, VAR96=1 | LOAD 2 (hub) |
| 5 | VAR15=12, VAR96=1 | LOAD 2 (hub) |
| 6 | VAR15=14, VAR96=1 | LOAD 2 (hub) |
| 7 | VAR96=2 | loop (no-op) |
| 8 | VAR96=3 | loop (no-op) |
| **9** | **VAR96=4** | **LOAD 10 (world map)** |

Post-menu switch (`0x0805ec98`): VAR96=1 → `0x0805ecaf` LOAD 2;
=2 → `0x0805ecba` loop; =3 → `0x0805ecc4` loop; =4 → `0x0805ecc9`
LOAD 10. **The world map is choice 9, not choice 7.** The 2.9 post-menu
switch (`0x0805f7c1`, n=4) has the same shape (VAR96=1 → LOAD 2 at
`0x0805f7d8`; =4 → LOAD 10 at `0x0805f803`). Any future live use of the
destination menu must select **choice 9** for the world map and verify the
on-screen labels before selecting. (This does not affect the 2.8 return
hole, which bypasses the menu entirely.)

**(b) Op `0x41` is a COPY, not a MOVE — the dig report's §4.3 claim is
wrong.** Disassembly of the `op 0x41` handler (`0x08003978`) with its
literal pool (`0x080039b4`= `0x030005e8`, `0x080039b8`= `0x02003990`
byte-var base, `0x080039bc`= `0x03000014`, `0x080039c0`= `0x03000010`):
it copies `count` bytes from the source pointer to var base + var index,
then stores 7 to `0x03000014` and **0 to `0x03000010`** (interpreter state).
It does **not** clear the source `[0x03002c40]`. `[0x03002c40]` persists
across frames; the room-loop n=5 switch therefore reads a persistent
subtype, not a one-shot. Consequence: the n=5 switch is live whenever
`[0x03002c40]` is nonzero — the destination menu is gated by whatever
writes `[0x03002c40]`, which remains the open item (see §5).

**(c) `[0x03002c40]` writer (KB correction).** The KB (`challenges.md`)
says `[0x03002c40]` = B:1 / Select-L:2 / Start-R:3. The input handler
(`0x080067d4`) writes **0 or 8** to `[0x03002c40]` (r4); the values 1, 2, 3
go to **different** cells (literals at `0x0800683c` / `0x08006874` /
`0x08006898`). So button input does not produce subtype 3 or 4, and does
not open the destination menu. The writer of `[0x03002c40]=3` (2.13) /
`=4` (2.8) is still **not found** — open item, carried from dig.

### 2.6 Verdict (§2)

**All three return holes work with VAR110==3.** But none is reachable from
the pocket: the pocket's only exits are 2.13 sel-1 → 2.12, 2.12 sel-1 → 2.9,
and the cart (see §3). There is no pocket → 2.1 / 2.6 / 2.8 path with
VAR110==3 (2.9 sel-7 needs VAR110==0; 2.9 sel-9 is the deadlock). The
return holes are the escape **once the player is already outside the
pocket**, not a way out of it.

---

## 3. The cart → 2.16 route: leads to 2.8, but the Oilcan is a one-way trip into 2.9

### 3.1 2.16's exits — exactly two RELOADs in 2.16-rooted code

| Address | Operation |
|---|---|
| `0x08067d28` | RELOAD subscene 8 (2.8) |
| `0x08067d2e` | RELOAD subscene 23 (2.23) |

2.16 entry (`0x08067a1c`) is a linear setup chain ending in JUMP
`0x08067d24`: VAR[40]=16, **RELOAD 8 (2.8)** — the default cart exit.
The RELOAD 23 path (`0x08067d2a`: VAR[40]=16, RELOAD 23) is reached only
via the FLAG[334]==1 branch at `0x08067a6a` (CALL `0x08067bc8`, CALL
`0x08067d1b`, JUMP `0x08067d2a`). Entering 2.16 from the cart (VAR40=13,
FLAG334 presumably 0) takes RELOAD 8. **No 2.16 exit leads to 2.10, 2.14,
or the world map directly.** The useful exit is 2.8 — which has the
return hole (§2.4). So the cart route, if usable, is:
cart (2.13 sel-8) → 2.16 → RELOAD 8 → 2.8 → sel-7 case 4 Digdig →
world map → hub → 2.10.

### 3.2 The 2.9 sel-14 Oilcan shop — handler traced, trigger unresolved

Handler (`0x0805f93a`, dispatch sel-14 → target[13]):
```
0x0805f93a: CALL 0x08060257
  FLAG[684]==1 -> 0x08060065; FLAG[707]==1 -> 0x0806012d;
  FLAG[685]==1 -> 0x080600c9
  CALL 0x08057240; CALL 0x0805727e; CALL 0x0805ff7b;
  FLAG[708]=0; FLAG[684]=0; FLAG[686]=1
  FLAG[159]==1 -> 0x0805fcdb (already owns Oilcan)
  else: shop dialogue ("Hey, there! You two lookin' for some deals?"),
  item offer via op 0x35 / op 0x06 (flag 0x9f = 159, price 5),
  2-item menu (buy/no) then 3-item menu.
  Buying sets FLAG[159]=1 at 0x0805fafb — the only flag-159 write in the ROM.
```
The handler does **not** check VAR110 — the shop works with the brother
following, if the trigger can be reached. Price is 5 seeds.

**Trigger: not pinned.** Both decoded 2.9 attribute maps contain **no**
sel-14 tile (see §3.3), and the 2.9 record table has exactly two records,
both ent 27 sel 2 (ROM `0x08061544` = [27,2,1,2,16,8,24,16],
`0x08061554` = [27,2,1,0,12,4,28,20], terminator `0xffff` at
`0x08061564`). So sel-14 is neither a tile trigger in the decoded maps nor
a record in the default record table. It is likely a record in a
var416-dependent record-table variant (the var416=7 branch calls
`0x08060441` where the var416=1/2 branch calls `0x0806034d`) or a trigger
decoded from the `0x14` map table (backlog item — the two-level table
`0x084b996c` / `0x084b9924` via loader `0x08001c38` was not fully decoded).
**This does not change the route verdict (§3.4), but the exact sel-14 tile
remains open.**

### 3.3 2.9 attribute maps decoded (new)

Two LZ77 blobs contain the sel-9 Tile-B `0xfa40`:

| Blob | Size | sel-9 tiles | Selectors present |
|---|---|---|---|
| `0x082989c4` | 4608 B = 2304 u16 (48×48) | row 3, cols 12–16 (5) | B3 (20), B4 (20), B5 (26), B9 (5) |
| `0x08298c1c` | 4608 B = 2304 u16 (48×48) | row 3, cols 11–17 (7) | B3 (20), B4 (20), B5 (26), B9 (7) |

Neither contains a sel-7, sel-8, sel-10–15 tile. (The 5-tile variant is
presumably the default map; the 7-tile variant the var416=7 map. Which blob
the map-select loads for which var416 was not pinned — the `0x14` table
decode is the backlog item.) Note: 2.9 does **not** use 2.12's blob
(`0x082a57b8`, which has only sel-1/2/4/5) — the "inherits 2.12's map" note
in the parent summary refers only to the absence of an `op 0x07` load in
2.9; 2.9's selectors come from its own `0x14`-installed maps.

### 3.4 Verdict (§3)

**The cart route is unusable from the pocket with VAR110==3, even though
2.16 → 2.8 is a real exit.** The Oilcan is only in 2.9 (sel-14 shop). To
get it the player must go 2.13 → 2.12 → 2.9 — and then cannot return to
2.13 to use the cart: 2.9 sel-9 → 2.12 is the proven deadlock, 2.9 sel-7 →
2.8 needs VAR110==0, 2.9 sel-8 → 2.10 needs var416=7 (§1). The Oilcan
does not open any 2.9 exit. So the player can have the Oilcan **or** be in
2.13, but not both, with VAR110==3. The cart is a dead end from the
current state.

---

## 4. Whether any flag/state lifts the boy's beh-2 collision record: no

### 4.1 The record table is read-only during gameplay

The movement collision iterator (`0x08007ab0`, sole caller `0x08006686`)
and the interaction scan (`0x08007e28`) only **read** the record table at
`0x030021e0` (disassembled `0x08007a80`–`0x08007b40`: `ldrh` from the
record, rect test `0x08007ca4`, no stores to the table). The iterator
skips a record only if its entity's state byte (+0x60) is 0 — i.e. the
record is inert only if the entity is not placed/active. The table is
populated from ROM at scene load and never modified in play.

### 4.2 The boy is placed on every 2.13 entry except FLAG127==1

2.13 setup (`0x08064856` region) places ent 16 (the boy, `op 0x0f` with
first operand byte `0x10` = 16) in **all three** shop-flag branches:
- default (FLAG684/685/699 all 0): `0x080648a5`
- FLAG684==1 or FLAG685==1: `0x080648b8` → `0x080648bd`
- FLAG699==1: `0x080648d0` → `0x080648d5`

Only FLAG127==1 (`0x08064880` → `0x080648f1`) skips the boy's placement.
The collision rect is computed from the record's static fields, not the
entity's live position, so even moving the boy's sprite would not open
the path.

### 4.3 FLAG127 has no script writer

Whole-ROM census: **zero** `op 0x46` writes to FLAG127. It is read in 2.9
(`0x08060c50`, `0x080613a0`, `0x080613be`), 2.10 (`0x08061926`,
`0x080623c5`), and 2.13 (`0x080646f4`, `0x0806470e`, `0x08064880`,
`0x08064a2c`, `0x08064a46`, `0x08064a6a`, `0x08064b55`) but never written
by script. It is a native-set flag with an unknown writer — like FLAG13
and flags 64–70. It is 0 in the live state, and no traced script action
sets it. **Liber-T (VAR56=1) does not affect FLAG127 or the boy's
placement.**

### 4.4 No north approach to the sel-2 trigger

2.13 attribute map (blob `0x082aa8d4`, stride 48): rows 5–9 are solid
`0xf000` except the sel-2 Tile-B `0xf880` at row 9, cols 8–10. Rows 5–8
are a wall; the player cannot stand north of the trigger (row 8) and face
south. The only firing position is feet (8–10, 12) facing north, which is
entirely inside the boy's collision rect (feet cols 6–13, rows 10–15).
Combined with §4.1–§4.3, the sel-2 north path is impassable in every
state reachable by traced script actions.

### 4.5 Verdict (§4)

**No traced flag, VAR, or script lifts the boy's beh-2 record or opens
the 2.13→2.14 sel-2 path.** The only gate is FLAG127 (native-set, no
script writer, 0 live). After Liber-T the return journey 2.13→2.14 still
cannot use sel-2; it would need the hub (choice 6 → RELOAD 14) or the
destination menu via the unresolved `[0x03002c40]=3` writer.

---

## 5. Route verdict: no pocket → 2.10 route with VAR110==3 exists

### 5.1 The pocket is a closed loop (VAR110==3)

| Room | Exits with VAR110==3 | Result |
|---|---|---|
| 2.13 | sel-1 → 2.12 (works); sel-2 → 2.14 (boy rect, §4); sel-3 → 2.14 (no mechanism, dig); sel-8 cart → 2.16 (needs Oilcan, §3) | only 2.12 / cart |
| 2.12 | sel-1 → 2.9 (works); sel-2 → 2.13 (works) | only 2.9 / 2.13 |
| 2.9 | sel-7 → 2.8 (needs VAR110==0); sel-8 → 2.10 (needs var416=7, §1); sel-9 → 2.12 (**deadlock**) | **dead end** |

The return holes (§2) work with VAR110==3 but are not reachable from the
pocket. The cart (§3) needs an Oilcan that can only be fetched by walking
into the 2.9 dead end. **There is no traced exit from the pocket to 2.10,
2.14, 2.8, 2.1, 2.6, or the world map with VAR110==3.**

### 5.2 What the vanilla game must therefore intend (provisional)

The reunion (2.10 sel-4, `0x08061cf7`) requires VAR110==3, and the brother
is picked up in 2.12 (sel-5 patch, flag 260). Since no VAR110==3 route
leads from the pocket to 2.10, the vanilla intended order cannot be
"pick up the brother in 2.12, then walk to 2.10 through the pocket."
The most likely resolutions, in order of plausibility (all provisional
until traced or live-verified):

1. **An untraced mechanism opens 2.13→2.14.** The destination menu via
   the unresolved `[0x03002c40]=3` writer is the leading candidate: if a
   word, button, or native sets `[0x03002c40]=3` in 2.13, the wait-loop
   n=5 switch calls the destination menu (`0x08057191`), whose choice 6
   (VAR15=14) → hub → 2.14. Finding that writer is the highest-value
   open trace. (The FLAG127 native writer is the other candidate for the
   sel-2 path, but it is less likely to be the intended route.)
2. **The player is meant to reach 2.10 via the hub before picking up the
   brother, and the brother is then brought to 2.10 by a route that does
   not go through the pocket.** No such route is traced; this would
   require a 2.10 → 2.12 path that avoids the sel-9 deadlock, which does
   not exist in the traced code.
3. **The vanilla game softlocks here** (a design bug in the escort
   chain), and the AP world must route around it (e.g. by not requiring
   the pocket traversal, or by the sel-9 1-byte patch plus a hub-based
   reunion path).

### 5.3 Implication for the dig §6.3 reorder — DO NOT attempt yet

The reorder (reload a pre-brother VAR110==0 savestate → 2.9 sel-7 → 2.8 →
return hole → world map → hub choice 6 → 2.14 Liber-T) is still valid for
reaching **Liber-T**, because it starts from VAR110==0. But its second
half — "return to the world map and pick up the brother for the reunion"
— has **no traced solution**: after Liber-T, picking up the brother in
2.12 puts the player back in the pocket with VAR110==3 and no route to
2.10 (§5.1). Attempting the reorder now would get Liber-T and then strand
the reunion exactly where it is stranded today. **Resolve §5.2 item 1
(the `[0x03002c40]=3` writer) or find another pocket → 2.10 route with
VAR110==3 before reloading a pre-brother state.** The current checkpoint
(slot 9, `sunny2-13-boyblock-2026-11-05.State`) remains the pocket anchor;
do not overwrite it.

### 5.4 The concrete route, if the destination-menu writer is found

Conditional on a `[0x03002c40]=3` trigger in 2.13 (unproven):
2.13 → (destination menu) choice 6 → hub (VAR15=14) → hub menu choice 6 →
RELOAD 14 → 2.14 → Liber-T chain (s213) → auto RELOAD 20 → 2.20
(Lovedove, FLAG13 check) → sel-2 → 2.11 → sel-2 → 2.1 → sel-1 Digdig
case 4 (FLAG235==1) → world map → Sunny → 2.0 hub menu choice 4 →
RELOAD 10 → 2.10 → sel-4 reunion (VAR110==3). Every step after 2.14 is
traced; the only unproven link is the destination-menu trigger in 2.13.

---

## Appendix — corrections to earlier reports (fold into MEMORY.md)

1. **Destination menu: world map is choice 9, not choice 7** (§2.5a).
   Corrects dig §6.3 and the parent summary's "choice 7 → world map".
   Choices 7–8 are no-ops (loop).
2. **2.8 return hole is a direct world-map load, not a destination-menu
   route** (§2.4). Corrects the parent summary's "2.8 → Digdig → destination
   menu → choice 7 → world map".
3. **Op `0x41` is a COPY; it does not clear `[0x03002c40]`** (§2.5b).
   Corrects dig §4.3 ("MOVE + clear"). `[0x03002c40]` persists.
4. **KB correction: `[0x03002c40]` is not B:1 / Select:2 / Start:3.**
   The input handler writes 0 or 8 there; 1/2/3 go to other cells (§2.5c).
5. **2.9 does not use 2.12's attribute map for selectors** (§3.3). It uses
   its own `0x14`-installed maps (blobs `0x082989c4` / `0x08298c1c`).
   The "inherits 2.12's map" note refers only to the missing `op 0x07`.
6. **sel-8's gate is the record's presence in the var416=7 map variant,**
   not a var416 check in the handler (§1.4).

## Open items carried forward

- Writer of `[0x03002c40]=3` in 2.13 / `=4` in 2.8 (destination-menu
  trigger). Highest value — it is the leading candidate for a
  pocket → 2.14 route.
- FLAG127 native writer (only gate that would lift the boy's placement).
- Exact sel-14 (Oilcan shop) trigger tile/record in 2.9 (likely a
  var416-dependent record-table variant; needs the `0x14` table decode,
  backlog item).
- Which `0x14` blob (`0x082989c4` vs `0x08298c1c`) the map-select loads for
  which var416 value.
- The live var416=3 writer (native; candidates `0x08001dbc`, guidance
  routine).
- Live verification (when the emulator is available): that the 2.1 / 2.6 /
  2.8 return holes indeed load the world map with VAR110==3 (static
  prediction from §2), and that destination-menu choice 9 (not 7) is the
  world-map choice.
