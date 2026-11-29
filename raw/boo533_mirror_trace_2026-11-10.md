# Boo Manor 5/33 — Main-Loop SWITCH, the Mirror Game, and the Silver Card Claim

**Date:** 2026-11-11 · **Scope:** static only. No emulator, no BizHawk, no live game
state, no ROM/repo writes, no `emulator_active` / `driver.lock` touched.
**ROM:** `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3)
**Probes:** `~/workspace/hamtaro/boo533_a.py` … `boo533_o.py` (new, this task)
**Method:** hamtools `events.walk(data)` via `g11_lib` (linear decode / DFS /
whole-ROM censuses), precise re-parse of the live map
`/tmp/live_map_533_2026-11-10.txt`. Same method as
`boo532_sel33_trace_2026-11-10.md` and `boo534_sel32_trace_2026-11-10.md`
(§2 TileToSelector rules reused verbatim — not re-derived here).
SETVAR encoding confirmed here: op `0x2d`, var **u16 LE**, value u8
(e.g. `2d ad 01 01` = SETVAR var429=1; `2d 28 00 21` = SETVAR var40=33).

**Conventions:** `N/M` = scene/subscene; `VARnn` = byte var nn (`0x02003990 + nn`);
`FLAGnn` = script flag nn; `VAR79` = award selector = byte var 121 (`0x02003a09`).
Opcodes: `0x0d` RELOAD, `0x0e` LOAD scene, `0x1d` SWITCH, `0x24` MENU,
`0x41` selector→VAR96, `0x28` subtype read, `0x20` RECORDS, `0x0f` PLACE,
`0x07` attr-blob install, `0x35` attr patch. SWITCH indexes table[SEL−1];
a MENU's SWITCH indexes by **menu position (0-based)** — confirmed by the
5/32 Go-P precedent (menu `[1,2,3,4,71,0]`, item 5 → targets[4]).
Direction flags (live per-frame, recomputed by NATIVE `0x08049859`):
**FLAG10=Right held, FLAG11=Left held, FLAG12=Up held, FLAG13=Down held**;
**FLAG6=A pressed** (NATIVE `0x0804988d`) — see `clubhouse_boss_report.md`
§1.1 and the pickup note's FLAG10–13 correction.

## 0. Verdicts (read this first)

| # | Question | Answer |
|---|---|---|
| 1 | 5/33 main-loop SWITCH | **`0x080afe43`, SWITCH n=11** (loop head `0x080afe14`). SEL 1→`0x080b01fd` (**Down → RELOAD 32**), SEL 2→`0x080b023b` (4-item menu), SEL 3–7→`0x080b0261`/`0x080b026a`/`0x080b0273`/`0x080b027c`/`0x080b0285` (**SETVAR var429=1..5 → 1-item menu [13]**), SEL 8→`0x080b02b2` (**4-item menu; item 2 → the Silver Card claim**), SEL 9→`0x080b02d8` (5-item menu [1,2,3,4,61] — **no live tile, dead in this variant**), SEL 10→`0x080b030c` (5-item menu [1,2,3,4,62]), SEL 11→`0x080b0336` (4-item menu; item 2 → var165 branches). **No live SEL loads the world map** (only one RELOAD in the whole 5/33 region). |
| 2 | SEL for the Silver Card claim | **SEL 8 — only.** Its menu (`0x080b02b7`, `[1,2,3,4]`) has SWITCH targets `['0x80b049d', '0x80b04b1', '0x80b0627', '0x80b063b']`; **item 2 → `0x080b04b1`** (the claim). |
| 3 | Which word claims the Silver Card | **Item 2 = Hif-hif (word 2). NOT Tack-Q — this corrects `boo534_sel32_trace_2026-11-10.md` §7** (see §7). Pick item 2 in the SEL-8 menu. |
| 4 | How SEL 8 is produced | **An NPC record, not a tile.** 5/33's RECORDS (`0x080b0130`, `recl_src=0x080e2de0`) installs exactly two records: **ent 24, sel 0** (placement) and **ent 24, sel 8**. No tile in the live map decodes to SEL 8. **Ent 24 is NOT placed in the live entry dump** (x=0 y=0) — it is placed later, only when var164>=4 (§6). |
| 5 | How the mirror game starts | **Tiles, not an NPC.** The five mirrors are the `0x0003`–`0x0007` **ACTION** patches (stand + X): SEL 3 (4–8,25), SEL 4 (10–14,17), SEL 5 (20–24,23), SEL 6 (27–31,17), SEL 7 (34–38,26). Standing on one + X → SETVAR var429=1..5 → 1-item menu **[13]** → pick word 13 → `0x080b0645` (var433 branches, §5). |
| 6 | Live claim recipe | **Staged (see §8).** (A) Mirror patch + X → var429 → word-13 pick. (B) Once ent 24 is placed (var164>=4), pin adjacent to ent 24, face it, pin OFF, X → SEL-8 menu → **item 2 (Hif-hif)** → claim → **FLAG185=1, VAR159=3, VAR148=1** (VAR450==0 tier). |
| 7 | The 5/32 return | **SEL 1 + Down held → RELOAD 32.** Tile: the `0x0401` AUTO block at **(19–21,35) + (18–22,36)**. Return spawn in 5/32 ≈ **(20,35)** (SETWORDVAR var34=144, var35=256). **Only RELOAD in 5/33's code** (`0x080b0239`). |
| 8 | What NOT to do | **Do NOT step south onto the `0x0401` block (18–22,35–36) with Down held before the claim** — it exits to 5/32 immediately (Hamtaro spawns at (17,34), one step north of it). **Do NOT press A/X on a `0x0401` tile expecting the claim** (A branches to the SEL-3 word menu). Do NOT chase SEL 9 (no tile, no record — dead). Do NOT chase the `0xf880` row 37 (residue, §4). Do NOT pin + X ent 13 (22,34) or ent 16 (20,22) expecting the mirror game — neither has a record (§3). |
| 9 | Prior note verdict | `boo_manor_entry_trace` §2.6 ("5/33→32") is **VERIFIED** — the only exit is SEL 1 → RELOAD 32. The chain note's claim (FLAG185=1, VAR159=3, VAR148=1, VAR450==0 tier) is **VERIFIED at the claim branch** — but its "Tack-Q pick" label is **CORRECTED to Hif-hif (item 2)** (§7). |

## 1. The 5/33 main loop and SWITCH

Live loop pc `0x080b092a` sits inside TEXT subroutine `0x080b0915`
(`CALL 0x084b1c16; TEXT 0x084753c4; op 0x19; RET`) — a parked text wait,
not the loop. The actual main loop is at `0x080afe14` (shared address
range with 5/32; all menu-item targets JMP back to it) (`boo533_d.py`):

```
0x080afe14: OP05
0x080afe15: NATIVE 0x08049835
0x080afe1c: PLAYERLOOP
0x080afe1d: OP41 selector->VAR96
0x080afe25: BR var96==4 -> 0x080afe93   ; subtype 4: shared exit menu (dead in vanilla)
0x080afe2f: BR var96==2 -> 0x080b01a5   ; subtype 2: award routine
0x080afe39: BR var96==3 -> 0x080b0173   ; subtype 3: lesson routine
0x080afe43: SWITCH n=11 targets=['0x80b01fd', '0x80b023b', '0x80b0261', '0x80b026a',
                                  '0x80b0273', '0x80b027c', '0x80b0285', '0x80b02b2',
                                  '0x80b02d8', '0x80b030c', '0x80b0336']
0x080afe71: NATIVE 0x0804988d            ; button flags (post-SWITCH fall-through)
0x080afe76: BRFLAG flag9 sense=1 -> 0x080b0173   ; lesson
0x080afe7e: BRFLAG flag8 sense=1 -> 0x080b01a5   ; award
0x080afe86: BRFLAG flag6 sense=1 -> 0x080b01d7   ; A → 4-item word menu
0x080afe8e: JMP 0x080afe14
```

Same shape as the 5/3, 5/4, 5/32 and 5/34 loops (direct BRs for subtypes
2/3/4, then the main SWITCH; the fall-through after the SWITCH is the button
check, not an exit). The subtype-4 target `0x080afe93` is the shared exit
menu (`CALL 0x08099f35`), unreachable in vanilla (no code writes 4 to
`[0x03002c40]`; see `exit_menu_trigger_2026-11-07.md`).

## 2. Full SEL→handler table (`boo533_e.py`)

| SEL | Handler | Effect |
|---|---|---|
| **1** | `0x080b01fd` | NATIVE `0x080498f5`; **BRFLAG flag13 (Down) → `0x080b020f`**; else JMP `0x080afe71`. `0x080b020f` = BR var164==3 → `0x080b021e` / JMP `0x080b0222` — **both converge** on `0x080b0222` = op `0x3b`, `CALL 0x084aba08`, **SETWORDVAR var34=144, var35=256**, `CALL 0x084aa220`, **RELOAD 32 → 5/32**. The var164==3 branch only adds an op `0x0b`; it does not gate the exit. |
| 2 | `0x080b023b` | `CALL 0x084a9eee`, MENU count=4 `[1,2,3,4]`, SWITCH n=4 → `0x080b049d` / `0x080b04a7` / `0x080b0631` / `0x080b063b` (Hamha / Hif-hif / Tack-Q `CALL 0x084ad9d3` / Digdig `CALL 0x084ae8c1`), JMP loop. **No exit, no claim** — plain word menu. |
| 3 | `0x080b0261` | **SETVAR var429=1**; JMP `0x080b028e` (→ 1-item menu [13], §5). |
| 4 | `0x080b026a` | **SETVAR var429=2**; JMP `0x080b028e`. |
| 5 | `0x080b0273` | **SETVAR var429=3**; JMP `0x080b028e`. |
| 6 | `0x080b027c` | **SETVAR var429=4**; JMP `0x080b028e`. |
| 7 | `0x080b0285` | **SETVAR var429=5**; JMP `0x080b028e`. |
| **8** | **`0x080b02b2`** | `CALL 0x084a9eee`, MENU count=4 `[1,2,3,4]`, SWITCH n=4 → `0x080b049d` / **`0x080b04b1`** / `0x080b0627` / `0x080b063b`. **Item 2 → the claim** (§7). JMP loop. |
| 9 | `0x080b02d8` | BR var166>=2 → `0x080b01d7` (menu); else `CALL 0x084a9eee`, MENU count=5 `[1,2,3,4,61]`, SWITCH n=5 → `0x080b049d` / `0x080b04a7` / `0x080b0627` / `0x080b063b` / `0x080b077b` (item 5 = word 61 → flag checks → `CALL 0x080b0906` TEXT). **No live tile and no record — dead in this variant** (§3, §4). |
| 10 | `0x080b030c` | `CALL 0x084a9eee`, MENU count=5 `[1,2,3,4,62]`, SWITCH n=5 → `0x080b049d` / `0x080b04a7` / `0x080b0627` / `0x080b063b` / `0x080b0840` (item 5 = word 62 → BR var166==2 → `CALL 0x080b0915` TEXT). Tile: `0x000a` (11–13,33). No exit. |
| 11 | `0x080b0336` | `CALL 0x084a9eee`, MENU count=4 `[1,2,3,4]`, SWITCH n=4 → `0x080b049d` / `0x080b0570` / `0x080b0627` / `0x080b063b`. Item 2 → `0x080b0570` = `CALL 0x084ad723`, op `0x3b`, BR var165==3/1/2 → `0x080b05dd`/`0x080b05ab`/`0x080b05b8`; fall-through sets **FLAG167=1, FLAG371=1, FLAG476=1, SETVAR var9=13**. Tile: `0x000b` (10–14,25; 8,26–28). No exit. |

**RELOAD/LOAD census, 0x080b0000–0x080b0900 (`boo533_e.py`):** exactly **one**
RELOAD — **RELOAD 32 at `0x080b0239`** (the SEL-1 Down arm). No LOAD scene
10 anywhere in the region; no other exit exists in the room's code.

### 2.1 Resulting truth table

| Standing on / facing | Input | Handler does |
|---|---|---|
| `0x0401` (SEL 1) at (19–21,35), (18–22,36) | **Down (K)** | **RELOAD 32 → 5/32** (return spawn ≈ (20,35)) |
| `0x0401` (SEL 1) | **A (X)** | SEL-3 word menu (no exit) |
| `0x0401` (SEL 1) | nothing / Up / Left / Right | loop (nothing) |
| `0x0003`–`0x0007` (SEL 3–7) mirror patches | **A (X)** | SETVAR var429=1..5 → 1-item menu **[13]** → word-13 handler (§5) |
| ent 24 (SEL 8 record), once placed | **A (X)** facing it | SEL-8 menu → **item 2 (Hif-hif) → Silver Card claim** (§7) |
| `0x0002` (SEL 2) row 12 | **A (X)** | 4-item word menu (no exit, no claim) |
| `0x000a` (SEL 10) at (11–13,33) | **A (X)** | 5-item menu [1,2,3,4,62] (word 62 → TEXT) |
| `0x000b` (SEL 11) at (10–14,25), (8,26–28) | **A (X)** | 4-item menu; item 2 → var165 branches + FLAG167/371/476 |

## 3. Why SEL 8 is an NPC — and why ent 24 is not placed yet

5/33's entry runs **RECORDS at `0x080b0130` with `recl_src=0x080e2de0`**
— a real reclist, unlike 5/32/5/34/5/4 (`recl_src=0`). Parsing it by the
5/3 record format (16-byte records `[ent, 00, sel, 00, …]`, pointer table
of u32s; `boo533_c.py` / `boo533_h.py`):

| Pointer | Record bytes | Meaning |
|---|---|---|
| `0x080e2dc0` | `18 00 00 00 …` | ent 24, sel 0 (placement only) |
| `0x080e2dd0` | `18 00 08 00 …` | **ent 24, sel 8** |

**Only ent 24 has a selector record in 5/33.** The placed NPCs in the
live dump (`/tmp/boo533_2026-11-10.txt`, pc `0x080b092a`) — ent 2 (24,3),
ent 13 (22,34), ent 16 (20,22), ent 25 (13,3), ent 0 (31,3), ent 15 (4,3),
ent 17 (0,3), ent 30 (23,3), ent 31 (20,3) — have **no records** and cannot
produce a SEL. **Do not pin + X ent 13 or ent 16 expecting the mirror
game.** Ent 24 itself is at cell (2,3) with x=0 y=0 in the live dump —
**not placed**. It is placed later, only when var164>=4 (§6).

## 4. The live 5/33 attr map — precise coordinates

Live map `/tmp/live_map_533_2026-11-10.txt` (48×48, pc `0x080b092a`, sub 33),
re-parsed exactly (`boo533_i.py`). All non-`0x0000`/`0xf000` cells:

| Value | Cells (col, row) | TileToSelector decode | SEL |
|---|---|---|---|
| `0x0002` | row 12: cols 0–10, 14–27, 31–39 (34) | low 6 = 2 | **2, ACTION** (stand + X → word menu) |
| `0x0003` | (4–8,25) (5) | low 6 = 3 | **3, ACTION — mirror 1** (stand + X → var429=1) |
| `0x0004` | (10–14,17) (5) | low 6 = 4 | **4, ACTION — mirror 2** (var429=2) |
| `0x0005` | (20–24,23) (5) | low 6 = 5 | **5, ACTION — mirror 3** (var429=3) |
| `0x0006` | (27–31,17) (5) | low 6 = 6 | **6, ACTION — mirror 4** (var429=4) |
| `0x0007` | (34–38,26) (5) | low 6 = 7 | **7, ACTION — mirror 5** (var429=5) |
| `0x000a` | (11–13,33) (3) | low 6 = 10 | **10, ACTION** (stand + X → menu [1,2,3,4,62]) |
| `0x000b` | (10–14,25), (8,26–28) (8) | low 6 = 11 | **11, ACTION** (stand + X → menu; item 2 → var165 branches) |
| `0x0401` | **(19–21,35), (18–22,36) (8)** | bit 10, low 6 = 1 | **1, AUTO** (stand; Down → 5/32) |
| `0xf880` | (23–27,37) (5) | bit 11, bits 6–9 = 2 | **2, AUTO (face) — residue** (5/4) |

**Room layout (from the map):** a single open room (rows 12–36, cols 0–39
walkable, `0xf000` walls elsewhere). Hamtaro spawns at **(17,34)** — one
step north of the SEL-1 exit block (rows 35–36). The five mirror patches
(`0x0003`–`0x0007`) are scattered across the room floor; the SEL-10 floor
(`0x000a`) is at (11–13,33), just west of the spawn; the SEL-11 floor
(`0x000b`) is at (10–14,25) and (8,26–28). **No tile decodes to SEL 8 or
SEL 9** (`boo533_o.py`: zero `0x0009`/`0x0409`/`0xf8c0` cells) — SEL 8 is
ent-24-only (§3) and SEL 9 is dead in this variant.

### 4.1 The f880 row 37 is residue

Row 37 is outside every 5/33 attr install and sits at the identical
position (row 37, cols 23–27, with the `0xd000` back row at row 36 in
earlier rooms) in 5/4 (where it was the live SEL-2 exit), 5/3, 5/32 and
5/34 — the map buffer simply was not cleared below row 36 on those
transitions. **Treat the f880 strip as inert in 5/33.** (If it were live
it would decode to SEL 2 → the plain word menu, so even a wrong call here
cannot claim the card or exit by mistake.)

## 5. The mirror game — SEL 3–7 → var429 → word 13

Standing on a mirror patch (SEL 3–7) and pressing X runs the SEL handler,
which sets **SETVAR var429=1..5** (one per mirror: `2d ad 01 01` …
`2d ad 01 05` at `0x080b0261`/`0x080b026a`/`0x080b0273`/`0x080b027c`/
`0x080b0285`) and JMPs to `0x080b028e` (`boo533_e.py`, `boo533_f.py`):

```
0x080b028e: BR var164>=4 -> 0x080b01d7   ; if the game is already advanced, generic menu
0x080b0298: CALL 0x084a9eee
0x080b029d: MENU count=1 items=[13] items@0x080b0dc8
0x080b02a7: SWITCH n=1 targets=['0x080b0645']
0x080b02ad: JMP 0x080afe14
```

The 1-item menu offers only **word 13**. Picking it runs `0x080b0645`:

```
0x080b0645: CALL 0x084aefc6          ; word-13 routine
0x080b064a: OP05
0x080b064b: BR var433==0 -> 0x080b0776   ; -> JMP 0x080afe14 (back to loop)
0x080b0655: OP05
0x080b0656: op 0x3c
0x080b0660: OP05
0x080b0661: BR var433==2 -> 0x080b0670   ; -> OP05, op 0x3c, JMP 0x080b0670 (wait loop)
0x080b066b: JMP 0x080b0776
```

So the mirror interaction is: **pick a mirror (SEL 3–7) → var429 →
word-13 pick → a var433-gated step** (var433==0 returns to the loop;
var433==2 enters a wait loop, presumably a mirror animation/cutscene).
var433 is the mirror-game progress var (its only SETVAR in this region is
`SETVAR var433=0` at `0x080affd0`). The exact var433 advance (which step
sets it to 2, and what the wait loop waits on) is **not fully decoded**
(see §9) — but the entry point is certain: mirror patch + X, then the
single word-13 item.

## 6. Ent 24 placement — gated on var164>=4

Ent 24 (the SEL-8 NPC) is placed by subroutine `0x080b0c50`
(`boo533_l.py`):

```
0x080b0c50: op 0x0f (PLACE …)
0x080b0c5e: BR var164<4 -> 0x080b0ce0   ; skip placement while var164<4
0x080b0c68: SEL=VAR430
0x080b0c6b: SWITCH n=5 targets=['0x80b0c86', '0x80b0c99', '0x80b0cac',
                                  '0x80b0cbf', '0x80b0cd2']
0x080b0c81: JMP 0x080b0ce0
```

Each target is a PLACE ent 24 followed by JMP `0x080b0ce0`:

| VAR430 | PLACE ent 24 at |
|---|---|
| 0 | (8,16) |
| 1 | (5,10) |
| 2 | (15,15) |
| 3 | (32,10) |
| 4 | (29,16) |

(The fifth target `0x080b0cd2` additionally branches on var165==3 /
var166==1 / var166==2 before its PLACE.) The common continuation
`0x080b0ce0` branches on var165==3 / var166==1 / var166==2 into the OP35
stair/mirror patch calls (`0x080b0d87` / `0x080b0da7`) and JMPs to
`0x080b0d7c` (the 5/34 OP07 install — shared code). **Ent 24 is therefore
placed only once var164>=4.** var164 progression in 5/33
(`boo533_m.py`, `boo533_o.py`): **2** (entry, `0x080b0404` and `0x080b0458`)
→ **3** (tiny setter subroutine at `0x080b0498`: op `0x0b`, op `0x0a`,
SETVAR var164=3, RET) → **4** (`0x080b076a`, in/near the SEL-9 item-5
word-61 path). **The exact live trigger that advances var164 to 4 is the
one open item (§9)** — SEL 9 has no tile and no record in the live room,
so the live path to var164=4 (and hence to ent-24 placement) is not yet
pinned down statically. The parent must verify live whether ent 24
appears after the mirror + word-13 step (re-dump entities) and, if not,
probe the SEL-10/SEL-11 interactions and re-check var164.

## 7. The Silver Card prize claim — decoded, and the Hif-hif correction

The claim branch at `0x080b04b1` (`boo533_b.py`, re-verified here):

```
0x080b04b1: CALL 0x084ad707        ; word-routine stub (NATIVE 0x08049ed1; SEL=VAR96)
0x080b04b6: op 0x3b
0x080b04b9: SETVAR var430=0
0x080b04bd: BR var450==1 -> 0x080b04fe
0x080b04c7: BR var450>=2 -> 0x080b050d
0x080b04d1: FLAG185=1             ; Silver Card (VAR450==0 tier)
0x080b04d5: SETVAR var159=3
0x080b04d9: SETVAR var148=1
0x080b04dd: CALL 0x084ab2e1
0x080b04e2: SETVAR var9=31
0x080b04e6: CALL 0x084b1c54
0x080b04eb: TEXT ptr 0x0846c644
0x080b04f1: CALL 0x084ab306
0x080b04f6: op 0x19
0x080b04f9: JMP 0x080b0557
0x080b04fe: (VAR450==1) SETWORDVAR var6=20; CALL 0x084aafab  ; a lesser prize
0x080b050d: (VAR450>=2) BR var450==3 -> 0x080b0521; ...        ; another tier
```

This **confirms the chain note's state effects exactly**: on the
VAR450==0 fall-through the claim sets **FLAG185=1, VAR159=3, VAR148=1**
(live VAR450=0 in this lineage, so the Silver Card tier is available).
If VAR450 was already ≥1 the claim yields a lesser prize instead
(seeds/a rock) — the Silver Card is only the VAR450==0 tier.

**Correction — the claiming word is Hif-hif, not Tack-Q.** The claim
`0x080b04b1` is reached as **targets[1] of the SEL-8 menu's SWITCH**
(`0x080b02c1`, targets `['0x80b049d', '0x80b04b1', '0x80b0627',
'0x80b063b']`). The menu is `[1,2,3,4]` = [Hamha, Hif-hif, Tack-Q,
Digdig], and a MENU's SWITCH indexes by **menu position (0-based)** —
proven by the 5/32 Go-P case (menu `[1,2,3,4,71,0]`, item 5 → targets[4]
= the Go-P lesson). So targets[1] is the **2nd item = word 2 = Hif-hif**.
The standard Tack-Q routine is `CALL 0x084ad9d3` — which is targets[2]
(`0x080b0627`) in this very menu, i.e. the plain Tack-Q pick with no
claim. The stub `CALL 0x084ad707` at the claim head is a word-routine stub
in the same family as the standard Hif-hif stub `0x084ad6a0` (both:
NATIVE `0x08049ed1`; `SEL=VAR96`; JMP) — the routine address does not
select the word; VAR96 (the picked menu item) does. `boo534_sel32_trace_2026-11-10.md`
§7's "Tack-Q pick (CALL 0x084ad707)" is therefore a **mislabel: the live
pick is item 2 (Hif-hif)**. The 5/34 trace's state effects (FLAG185=1,
VAR159=3, VAR148=1, VAR450==0 tier) are unaffected and confirmed.

## 8. Live instructions

1. **Mirror game — stage A (verified entry):** pin onto a mirror patch
   (e.g. **(6,25)** SEL 3, or (12,17) SEL 4, (22,23) SEL 5, (29,17)
   SEL 6, (36,26) SEL 7) → pin OFF → **X-press (2 s)** → var429 is set
   and the **1-item menu [13]** opens → pick the only item (**word 13**)
   with a 2 s X hold → the var433-gated mirror step runs (§5). Verify
   var429 changed and the menu appeared; do not press B (it would close
   the menu without picking).
2. **Check whether ent 24 has appeared (live gate, §6/§9):** after the
   mirror + word-13 step, re-dump entities. If ent 24 is placed (one of
   (8,16), (5,10), (15,15), (32,10), (29,16)), proceed to stage B. If
   ent 24 is still at (2,3) x=0 y=0, **do not force the claim** — the
   mirror step has not yet advanced var164 to 4. Probe the SEL-10 floor
   (11–13,33) and SEL-11 floor (10–14,25) interactions (X-press → menus
   → pick through their items) and re-check var164 / ent 24 after each.
   The var164=4 trigger is the open item; the claim cannot fire before
   ent 24 is placed.
3. **Claim — stage B (verified):** once ent 24 is placed, pin Hamtaro
   **adjacent to ent 24, facing it** (pin onto the cell next to ent 24
   on the side facing it; pin forces north — set stored facing with a
   real D-pad tap first if needed, then pin OFF), then **X-press (2 s)**
   → the SEL-8 menu `[1,2,3,4]` opens → **Down ×1 to item 2 (Hif-hif)**
   → select with a 2 s X hold → the claim branch runs → verify
   **FLAG185=1, VAR159=3, VAR148=1** (and VAR450 still 0). **Do NOT pick
   item 3 (Tack-Q)** — that is the plain Tack-Q routine (`0x080b0627`),
   not the claim. Save a checkpoint the moment FLAG185 flips
   (`boo-533-silvercard`).
4. **Return to 5/32 (verified):** pin **(20,35)** (or (19,35)) — a
   `0x0401` tile — → pin OFF → **hold Down (K)** until the transition
   fires → **RELOAD 32 → 5/32**, arrival ≈ (20,35). No X-press (A on a
   `0x0401` tile opens the word menu instead of exiting).
5. **Do NOT:** step south onto the `0x0401` block (18–22,35–36) with Down
   held before the claim (it exits to 5/32 and the mirror progress is
   lost for that visit); press A/X on a `0x0401` tile expecting the
   claim; chase SEL 9 (dead — no tile, no record); chase the f880 row 37
   (residue); pin + X ent 13 (22,34) or ent 16 (20,22) (no records).

## 9. Open items (labelled, not guessed)

- **The exact live trigger advancing var164 to 4 (and hence placing
  ent 24).** var164=4 is set at `0x080b076a`, in/near the SEL-9 item-5
  (word 61) path — but SEL 9 has no tile and no record in the live room,
  so the live path to var164=4 is not pinned down statically. It may be
  reached through the mirror + word-13 chain (var433) or through the
  SEL-10/SEL-11 interactions; the parent must determine it live by
  re-dumping entities/var164 after each mirror interaction. **Do not
  assume the claim is reachable immediately on entry.**
- **The var433 state machine** (word-13 handler `0x080b0645`): var433==0
  returns to the loop; var433==2 enters a wait loop at `0x080b0670`
  (OP05, op `0x3c`, JMP self — presumably a mirror animation/cutscene
  wait). Which step sets var433 to 2, and what the wait loop waits on,
  is not decoded. It does not affect the claim branch itself.
- **VAR40=33 stamp timing.** SETVAR var40=33 exists at `0x080b0467` and
  `0x080b046c` (both `2d 28 00 21`), but the live arrival dump read
  VAR40=32 — the stamp fires later in the entry/placement flow, not on
  the first frame in 5/33. Record VAR40 live after the mirror step; the
  5/32 return spawn (≈ (20,35)) does not depend on it.
- **Op `0x3b` / op `0x3c` exact semantics** — `0x3b` appears at the claim
  head and at the SEL-11 item-2 handler; `0x3c` at the word-13 wait loop.
  Neither gates the claim or the exit (both converge on the same
  RELOAD/claim branches), so the probe does not depend on them.
- **NATIVE `0x080498f5` exact semantics** — the flag-recompute at each
  directional handler head; the BRFLAG targets after it are unambiguous,
  so the exit behaviour does not depend on it.
- **SEL 9's trigger, if any.** No tile and no record produce SEL 9 in
  the live room; it may belong to a map variant (as 5/4's FLAG675 variant
  does for SEL 5) or to a different entry path. It is not needed for the
  Silver Card (the claim is SEL 8).

## 10. Probe files

All in `~/workspace/hamtaro/` (this task; outputs were printed to stdout,
not saved):

- `boo533_a.py` — 5/33 live loop pc linear decode attempt + region scan
  0x080b0000–0x080b1200 (SWITCH/OP41/RECORDS/PLACE/MENU/OP07/OP35).
- `boo533_b.py` — linear decode attempts near live pc `0x080b092a`;
  claim branch `0x080b04b1` full decode; menu `0x080b02b7` context.
- `boo533_c.py` — reclist `@ 0x080e2de0` raw dump; 5/33 entry attempt
  from `0x080b0000`; menu-item target first lines.
- `boo533_d.py` — common JMP target `0x080afe14` (the main loop);
  TEXT subroutines `0x080b0906`/`0x080b0915`; reclist sub-lists
  `@ 0x080e2dc0`/`0x080e2dd0`; entry-approach decode attempts.
- `boo533_e.py` — all 11 SEL handlers (linear 25 each); subtype-2/3
  targets; post-SWITCH A-menu; RELOAD/LOAD census 0x080b0000–0x080b0900
  (exactly one RELOAD: RELOAD 32 at `0x080b0239`).
- `boo533_f.py` — SEL-1 Down branch `0x080b020f`; var429 post-set target
  `0x080b028e`; routines `0x084ad707`/`0x084ad6a0`/`0x084ad9d3`
  (claim-head vs Hif-hif vs Tack-Q stubs); lesser-prize branches.
- `boo533_g.py` — SEL-1 Down continuation `0x080b021e`/`0x080b0222`
  (→ RELOAD 32); word-13 handler `0x080b0645`; SEL-11 item-2 handler
  `0x080b0570`; SETVAR var40=33 census attempt (encoding corrected in §0).
- `boo533_h.py` — raw bytes at `0x080b0467`/`0x080b046c` (var40=33
  stamps); word-13 var433 branches `0x080b0670`/`0x080b0776`; reclist
  region `0x080e2d80`–`0x080e2e20` record scan.
- `boo533_i.py` — live-map precise TileToSelector parse; PLACE ent-24
  SWITCH `0x080b0c6b` context; CALL-target scan; `0x080b0670` raw bytes.
- `boo533_j.py` — reference scan for ent-24 PLACE addresses; SETVAR
  var433 census; SETVAR raw scan 0x080b0000–0x080b0d00 (established the
  `0x2d` + u16-LE-var + u8-value encoding).
- `boo533_k.py` — entry region `0x080b0400`–`0x080b0470`; SWITCH n=5
  `0x080b06b7` context (`SEL=VAR430`); ent-24 SWITCH approach decodes.
- `boo533_l.py` — var433=0 site context; subroutine containing the ent-24
  SWITCH (`0x080b0c50`: PLACE, BR var164<4, SEL=VAR430, SWITCH n=5);
  PLACE ent-24 target decodes.
- `boo533_m.py` — entry region from `0x080b0404` (SETVAR var164=2, RET);
  common target `0x080b0ce0`; SETVAR var164 sites (2, 2, 3, 4).
- `boo533_n.py` — var164=4 site context; post-placement branches
  `0x080b0d16`/`0x080b0d1b`/`0x080b0d33`; SEL-9 item-5 handler `0x080b077b`.
- `boo533_o.py` — var164=3 site context (tiny setter subroutine);
  RECORDS census (only one real reclist in 5/33); `0x0009`/`0x0409`/
  `0xf8c0` absence check (SEL 9 has no tile).

## References

- `boo534_sel32_trace_2026-11-10.md` (§2 TileToSelector mechanism, bit-10/
  bit-11 rules; §4 RECORDS with `recl_src=0`; §6 VAR159 census; §7 the 5/33
  Silver Card claim `0x080b04b1` — **state effects confirmed here; the
  "Tack-Q pick" label is corrected to Hif-hif (item 2) in §7 above**).
- `boo532_sel33_trace_2026-11-10.md` (§2 TileToSelector; §4 RECORDS with
  `recl_src=0`; §6 Go-P lesson / menu-position indexing — the precedent
  for the Hif-hif correction; §7 the pin + short-tap probe pattern).
- `boo53_sel34_trace_2026-11-10.md` (§2 TileToSelector; §3 the Left/Right
  directional helpers and op `0x2b`; §5 RECORDS with a real reclist — the
  record format `[ent, 00, sel, 00, …]` reused here in §3; §6 the pin +
  direction-hold probe pattern).
- `boo54_sel3_trace_2026-11-10.md` (§2 TileToSelector; §4 RECORDS with
  `recl_src=0`; §7 OP07 blob variants + OP35 patches; the SEL RELOAD
  handler shape `CALL 0x084aba08; CALL 0x084aa360; RELOAD`).
- `boo51_sel2_trace_2026-11-10.md` (§1 loop shape, §2 TileToSelector,
  §6 subtype-4 exit menu unreachable).
- `boo_manor_entry_trace_2026-11-10.md` (§2.6 room graph: 5/33→32 —
  **verified here**; §4 FLAG676 award gate; the 5/33 Silver Card chain note
  — **state effects confirmed; word label corrected**).
- `clubhouse_boss_report.md` (§1.1: NATIVE `0x08049859` flag mapping
  FLAG10=Right / FLAG11=Left / FLAG12=Up / FLAG13=Down; directional
  handlers reload only when the matching direction is held).
- `exit_menu_trigger_2026-11-07.md` (subtype-4 exit menu unreachable).
- `dynamic_testing_pickup_2026-11-06.md` (live 5/33 map + entity dump;
  FLAG10–13 correction).
