# 2.10 exits — full decode, and how vanilla play reaches the Arnie reunion

**Report:** `s210_exits_report.md` · **Scripts:** `e210_a.py` … `e210_w.py`
**Date:** 2026-11-05 · **Method:** static-only (`hamtools.events.walk` on the base ROM),
Capstone disassembly of the RELOAD handler (`0x080009f8`) and the room-transition
script (`0x0806d884`). Read-only; emulator, savestates, RAM log, repo untouched.
**Builds on:** sboy / sboyn / s213 / dig / p210 / v96 / f127 / s14 / sf / q210.
Nothing in those reports is re-derived here except where a correction is flagged.

---

## 0. Headline verdict (read this first)

1. **2.10 has exactly TWO exits, and both go to 2.9 (RELOAD 9).**
   There is **no 2.10 → 2.12 exit, no 2.10 → 2.14 exit, no 2.10 → 2.8 exit,
   and no 2.10 → world-map exit** anywhere in 2.10-rooted code.
2. **The Arnie reunion (sel-4, `0x08061cf7`) has NO `VAR110==3` gate in
   2.10-rooted script code.** The whole-ROM VAR110 census (e210_w.py) finds
   exactly **one** VAR110 read with root 2.10: the cosmetic player-animation
   branch at `0x080624bf`. The reunion handler and the Hamigos lesson sub
   (`0x080623c5`) contain no VAR110 read, and none of their callees do either
   (the shared `VAR110>=1` routines at `0x084abd91` / `0x084abdf9` have no
   2.10 root). **The "reunion requires VAR110==3" claim is a
   walkthrough/story assumption, not a traced script gate.**
   The "He's not here…" text is the **entry cutscene** (`0x08062413`), which
   runs on first entry regardless of VAR110 — it is not a reunion gate.
3. **Consequence: the pocket problem may evaporate.** If the reunion fires
   with `VAR110==0` (live test prescribed in §9), no route is needed to bring
   the brother (VAR110==3) into 2.10 — because the brother does not need to be
   there. The p210 §5.2 item-2 hypothesis ("reach 2.10 via the hub, then bring
   the brother by a 2.10 → 2.12 path") is **half-dead**: its second half is
   unnecessary if the reunion is ungated, and its first half (hub → 2.10) is
   the correct approach for a different reason than assumed.
4. **The 2.10 → 2.9 → sel-8 round-trip is real but useless for the brother.**
   Entering 2.9 from 2.10 gives `VAR40==10` → `var416=7` → sel-8 tiles exist
   iff `FLAG688==1` AND `VAR110≠1` (FLAG688 is settable in 2.9 by the signpost
   menu case). The round-trip shuttles 2.10 ↔ 2.9, but `var416=7` has **no
   sel-9 tiles** and sel-9 is deadlocked anyway, so it never reaches 2.12.
5. **New AP-relevant fact:** the 2.12 first meeting with the brother sets
   **`FLAG16=1`** (`0x08063aa9`) — the same flag the reunion sets
   (`0x08061f71`). FLAG16 gates the 2.1/2.6 return holes
   (`FLAG16==0 OR FLAG235==1`). With `FLAG235==1` (Oxnard reunited) live, the
   holes still work; without it, meeting the brother would close them.
6. **VAR40 mechanism (partially pinned):** the RELOAD handler (`0x080009f8`)
   writes scene → VAR13 and subscene → VAR14 natively; it does **not** write
   VAR40. VAR40 is the "current subscene", set at room entry (2.9's
   map-select reads it *before* 2.9 overwrites it with 9). 2.10/2.12/2.13 have
   **no script VAR40 writes** — the native that sets VAR40=10/12 at their
   entry is unpinned (provisional). The *behaviour* (VAR40==12 on 2.12 → 2.9
   entry → `var416=2`) is live-verified; the 2.10 leg follows the same
   mechanism but is **not yet live-verified**.

---

## 1. 2.10 entry and setup

### 1.1 Entry — `0x080616d0`

```
CALL 0x08061a5a          ; FLAG[682]=0, op 0x0a, return
CALL 0x0806179c          ; main setup (see §1.2)
FLAG[681]==1 -> room loop (0x080616f1)
VAR[19]==1  -> room loop
CALL 0x08062413          ; "He's not here" cutscene, first entry only
-> room loop
```

The cutscene is gated on `FLAG681==0 AND VAR19≠1`. After the reunion
(`VAR19==1`, `FLAG681==0`) it is skipped; on re-entry after the first visit
(`FLAG681==1`) it is skipped. It is **not** gated on VAR110.

### 1.2 Main setup — `0x0806179c`

```
FLAG[3]=0
CALL 0x084a9f14
graphics loads
FLAG[240]==0 -> skip patch (else skip 0x080625a0 geometry patch)
op 0x14 maps 0x18/0x1c (layers 0/1) + 0x16/0x17 (layers 2/3)
FLAG[234]==1 -> 0x080618b7
op 0x22 record -> 0x080625e0
op 0x07 at 0x080618d8: attribute blob 0x0829bb84 -> RAM 0x0201e2d0
FLAG[681]==0 -> skip 0x08062590 (sel-4 patch install)
FLAG[240]==0 -> CALL 0x080625a0 (geometry patch)
FLAG[683]==1 -> 0x08061918 (place Arnie)
FLAG[681]==1 -> 0x08061967 (place ent 16/15, crying pose)
FLAG[240]==1 -> 0x0806198d (place Arnie, post-reunion pose)
default -> 0x080619d7 (place ents 22, 23, 24)
VAR[19]==2 -> 0x08061a23 (follower-less branch)
op 0x20 ents=[10,13] reclist=0 (NULL — no record table in 2.10;
        contrast 2.9's op 0x20, whose u32@+14 is pointer table 0x08061580)
CALL 0x080624bf          ; setup tail (see §1.3)
op 0x3d
NATIVE 0x08049835
op 0x23 record -> 0x080625d4
return
```

### 1.3 Setup tail — `0x080624bf`

```
VAR[110]==3 -> 0x080624dc   ; player ent 10 anim variant 0x8679a0e
                            ; (else anim 0x8679fae) — COSMETIC ONLY
VAR[19]==2 -> 0x08062502    ; SKIP placing ent 13 (follower)
place ent 10 + ent 13 (follower, px (104,288) = tile (13,36))
WORDVAR[34]=104, WORDVAR[35]=272
CALL 0x084aa2e7
```

**This is the ONLY VAR110 read in all of 2.10-rooted code** (whole-ROM census,
e210_w.py §b). It selects a player-animation variant; it gates nothing.
`VAR19==2` (set at the 2.12 first meeting, §8.2) skips the follower placement —
i.e. once the brother has been met in 2.12, 2.10 does not place a follower
entity on entry. The follower is re-positioned by the per-frame follower
system, not by this placement.

### 1.4 VAR19==2 branch — `0x08061a23`

```
op 0x20 ents=[10] only (no follower in the entity init)
FLAG[234]==1 -> 0x08061a47
CALL 0x080624bf
```

### 1.5 FLAG234==1 setup tail — `0x08061a47`

```
CALL 0x0806245c
op 0x3d
NATIVE 0x08049835
op 0x23 record -> 0x080625d4
return
```

### 1.6 "He's not here" entry cutscene — `0x08062413`

```
place ent 16
TEXT "He's not here… Arnie's still not home…"
TEXT "Waa… waa… waa… Waaaaaaaaaah!"
CALL 0x08062590          ; install the sel-4 trigger patch
FLAG[681]=1 (0x08062457)
return
```

**FLAG681 is set here, on first entry, unconditionally.** Its only other
2.10 write is `=0` at the reunion tail (`0x08062194`). Other rooms' writes:
1.5, 3.14, 4.11, 5.15, 7.3. FLAG681==1 is what makes the sel-1 exit **blocked**
(§3, sel-1) and what installs the sel-4 patch (§2.3).

### 1.7 Entity-placement branches (setup)

| condition | placement |
|---|---|
| FLAG683==1 | ent 19 Arnie at px (112,168), anim `0x086a1f15` |
| FLAG127==1 | skip placing ent 16 / ent 15 |
| (default) | ent 16 at (72,168), ent 15 at (0,0) |
| FLAG681==1 | ent 16 at (72,144), anim `0x086a5c20`; ent 15 at (0,0) |
| FLAG240==1 | ent 19 at (136,128), anim `0x086a1f4d` |
| FLAG682==1 | skip ent 16 |
| (default) | ent 16 at (56,128) |
| (fall-through default) | ent 22 (104,32), ent 23 (0,112), ent 24 (184,112) |

**Arnie (ent 19) is NOT placed on first entry** (all three flags 0) **or in the
FLAG681==1 branch — the reunion cutscene places him itself.**

---

## 2. Room loop, dispatch, and the trigger maps

### 2.1 Room loop — `0x080616f1`

```
yield, wait
op 0x41 VAR[96] = byte at [0x03002c40]
VAR[96]==0 -> sel dispatch SWITCH n=9 at 0x08061720
else -> n=5 switch at 0x0806170a:
     [loop, 0x08061a76, 0x08061a63, 0x0806174b (destination menu, ==4), loop]
```

The n=5 switch is **1-based** (v96): the destination menu needs
`[0x03002c40]=4`, which no code in the ROM writes — **dead code** (v96).
The menu's LOAD 2 (hub) at `0x0806176f` and LOAD 10 (world map) at
`0x08061785` are unreachable.

### 2.2 Dispatch — SWITCH n=9 at `0x08061720` (1-based)

| sel | handler | what it is |
|---|---|---|
| 1 | `0x08061ad7` | **EXIT → 2.9** (gated FLAG681==0) — §3 |
| 2 | `0x08061b69` | 4-item word menu |
| 3 | `0x08061c29` | 5-item menu (incl. the "picture" interaction, §3) |
| 4 | `0x08061cf7` | **REUNION** — §4 |
| 5 | `0x080621bd` | 4-item word menu |
| 6 | `0x080622ee` | 4-item word menu |
| 7 | `0x08061b8f` | 4-item word menu |
| 8 | `0x08061bb5` | 4-item word menu |
| 9 | `0x08061bdb` | 4-item word menu |

There are **no sel-10 … sel-15 handlers** in 2.10. The dispatch has 9 entries.

### 2.3 Trigger maps

- **Attribute map blob `0x0829bb84`** (op 0x07 → RAM `0x0201e2d0`,
  decompresses to 4050 bytes = 2025 u16). **Only selector tiles are Tile-B
  sel-1 (`0xf840`) at row 36, cols 13–17** (south edge; fires from feet row 35
  facing south). Corrected mask: Tile-B sel = `(v>>6)&0xF` (the old `&0x3f`
  mask folded bit 11 in and wrongly gave sel-33).
- **sel-4 trigger — Tile-A patch blob `0x0829bd88`** (routine `0x08062590`):
  11 wide × 9 rows at map rows 16–24, cols 6–16. Tile-A sel-4 (`0x0404`) at
  (row 20, col 8), (row 21, cols 8,16), (row 22, cols 8,16),
  (row 23, cols 8,16), (row 24, cols 8–16).
  Installed when `FLAG681==1` (setup `0x080618e9`) AND by the "He's not here"
  cutscene (`0x08062452`). Only two callers of `0x08062590` in the ROM.
- **Geometry patch blob `0x0829bdb8`** (routine `0x080625a0`, when
  `FLAG240==0`): 30 wide × 9 rows at rows 16–24, cols 0–29. Rows 16–18 solid
  wall (closes the north corridor); rows 19–21 partial; row 22 open; row 23
  has `0x5` values; row 24 has `0x2` values.
- **Player spawn:** px (104,272) = tile (13,34). The sel-4 zone (rows 20–24)
  is **north of the spawn and south of the rows 16–18 wall** — reachable by
  walking north from the spawn along col 8 or col 16 (row 24, col 8 is the
  first sel-4 tile met).
- The word-menu sels (2, 3, 5, 6, 7, 8, 9) are Tile-A / ACTION triggers in the
  base map / geometry patch. **Their exact trigger tiles are not pinned** —
  they do not matter for exits (all are menus; none reloads). Labelled
  unpinned, not assumed.

---

## 3. All sel handlers (sel-1 … sel-9)

### sel-1 — `0x08061ad7` — THE ONLY NON-REUNION EXIT

```
NATIVE 0x08049859
op 0x23 / 0x22 record-evaluate chain
-> 0x08061b1e:
   FLAG[681]==1 -> 0x08061b40   ; "Waaaaaaaaaah! Don't…GOOOOOOO!" + loop
                                 ; EXIT BLOCKED while FLAG681==1
   else:
     CALL 0x084aba08
     WORDVAR[34]=104, WORDVAR[35]=272
     CALL 0x084aa220
     RELOAD 9  (0x08061b3e)      ; -> 2.9
```

- **Trigger:** Tile-B sel-1, row 36, cols 13–17; fire from feet row 35
  facing south.
- **Gate:** `FLAG681==0`. FLAG681 is 1 from the first-entry cutscene until the
  reunion clears it. **So on the first visit the sel-1 exit is blocked; after
  the reunion it is open.** (On a hypothetical entry where the cutscene was
  skipped for another reason, the gate is still just FLAG681.)
- **Destination:** 2.9, with `VAR40==10` at 2.9 entry (→ `var416=7`, §7).

### sel-2 — `0x08061b69` · sel-5 — `0x080621bd` · sel-6 — `0x080622ee` ·
### sel-7 — `0x08061b8f` · sel-8 — `0x08061bb5` · sel-9 — `0x08061bdb`

All six: `CALL 0x084a9eee` + **4-item word menu** + `SWITCH n=4` → word-use
routines (Hamha / Hif-hif / Tack-Q / Digdig shapes). **No RELOAD, no LOAD.**
Zero brother-routine (`0x0805738b` / `0x08057399`) calls in 2.10-rooted code.

### sel-3 — `0x08061c29` — 5-item menu

`CALL 0x084a9eee` + **5-item menu** + `SWITCH n=4`-shaped dispatch.
**Digdig case 4 = `0x08061acd`: `CALL 0x084ae8c1` + loop — NO reload, NO
LOAD 10. 2.10 has NO Digdig return hole.** The "picture" interaction is in
this handler's area: `0x08061cb1`: `VAR19==2 -> 0x08061ce4`, else
`CALL 0x084ac0c4`, `CALL 0x084b4571`, TEXT "There's a picture here. These
hamsters look so much like each other.", loop. Flavor only.

### sel-4 — `0x08061cf7` — THE REUNION — see §4

---

## 4. The reunion — sel-4 handler `0x08061cf7`

```
FLAG[683]=1 (0x08061cf7)
long cutscene:
  "Don't worry, we'll find the little tyke sooner or later…"
  "Ah! Arnie!"
  "Hey, little bro! Where were you?!? I looked all over!"
  "Waaah! I thought you'd forgotten me!"
  "Best bros forever!…"
  "Brotherly love has been saved!…"
  "By the way, who are you again?"
  "Waaaaaaaaaah!"
  "Um…"
  "I'm just joshin' ya! Stop cryin'… OK?"
  "It looks like they're getting along…"
FLAG[16]=1   (0x08061f71)
VAR[19]=1    (0x08061f75)
FLAG[234]=1  (0x08061fd8)
VAR[121]=2   (0x08061fec)
FLAG[258] toggled
CALL lesson sub 0x080623c5   (see below)
tail:
  FLAG[681]=0  (0x08062194)
  FLAG[683]=0  (0x08062198)
  FLAG[240]=1  (0x0806219c, SOLE write in ROM — the AP couple flag)
  VAR[110]=0   (0x080621a4)
  RELOAD 9     (0x080621bb)   ; -> 2.9
```

### Lesson sub — `0x080623c5`

```
FLAG[127]==1 -> return            ; Hamigos already known
FLAG[233]=1, FLAG[234]=1
NATIVE 0x0804cef5
CALL 0x084aadf7
VAR[118]=57  (0x080623df, the ONLY Hamigos grant in the ROM)
CALL 0x080d01c4
CALL 0x08061787
CALL 0x084aae46
VAR[9]=57
TEXT "You learned [word]!"
FLAG[233]=0
return
```

**FLAG683** writes: `=1` at sel-4 start (`0x08061cf7`), `=0` at
`0x08062198`; also in 1.5, 3.10, 4.10, 5.15, 7.1.
**FLAG240** (`0x0806219c`) is the sole write in the ROM and is the AP
"Arnie Reunited" flag. **VAR110 is set to 0 by the reunion tail** — the
reunion *ends* the escort state; it does not require it.

### Whether the cutscene text branches on VAR110 — NOT exhaustively decoded

The handler's text flow was walked for its flag/var writes, which are
unconditional in the walked code. Whether individual dialogue lines vary
with VAR110 (e.g. a different line if the brother is present) was **not**
exhaustively decoded. The live test (§9) will show the actual text. This
does not affect the exit/flag verdict.

---

## 5. The VAR110 question — the reunion gate that isn't there

### 5.1 Whole-ROM VAR110 census (e210_w.py §b; e210_s.py)

| address | op | roots |
|---|---|---|
| `0x080621a4` | WRITE VAR[110]=0 (reunion tail) | 2.10 |
| `0x080624bf` | READ VAR110==3 → `0x080624dc` (player-anim branch) | 2.10 |

That is **all** of the 2.10-rooted VAR110 traffic. No op-0x29
`selector=VAR110` in 2.10 (all such ops are in 2.9). No VAR110 check in the
sel-4 handler, the 2.10 entry/setup, or any 2.10 sel handler.

The two shared `VAR110>=1` reads at `0x084abd91` / `0x084abdf9` (in the
shared word-menu routines) have roots in dozens of rooms — **but not 2.10**.
They are not reachable from 2.10-rooted code.

### 5.2 Verdict

**Mechanically, the reunion does NOT require VAR110==3.** The only 2.10
VAR110 read is a cosmetic animation branch (`0x080624bf`: player anim
`0x8679a0e` vs `0x8679fae`). Nothing in the reunion path reads VAR110, FLAG127,
or any brother state. The "requires VAR110==3" claim traces to the
walkthrough/story assumption (the brother must be *with* you when you meet
Arnie), not to a traced script gate. The "He's not here…" text is the entry
cutscene (`0x08062413`), which runs on first entry regardless of VAR110 and
is itself the thing that *installs* the sel-4 trigger patch.

**Caveat (standard native-code reservation):** the census covers script
commands. A *native* routine called on the reunion path (e.g. the word-learn
native `0x0803369c`, or the lesson sub's natives `0x0804cef5` / `0x080d01c4`)
could in principle read VAR110 without appearing here. There is no evidence
for such a gate, and natives in this engine overwhelmingly do animation /
sound / flag work, but only the live test (§9) can close it definitively.

### 5.3 What VAR110 *does* gate (for contrast)

- 2.9 sel-7 (brother X): VAR110==3 → three "go home" texts, loop;
  VAR110==0 → fall-through → `CALL 0x0804e00e` (VAR96=3), FLAG690=0,
  RELOAD 8 → 2.8.
- 2.9 sel-8 (→ 2.10): needs `VAR110≠1` (and FLAG688==1, §7).
- 2.12 sel-5 patch: VAR110 2→3 (the escort completion).
- 2.13 shop: banana branch only at VAR110==2; rock branch at VAR110==3.
- 2.10: **nothing** — the reunion is the exception.

---

## 6. Exits inventory — the definitive answer to deliverable (2)

| exit | trigger | gate | handler | destination |
|---|---|---|---|---|
| **sel-1** | Tile-B row 36, cols 13–17; feet row 35 facing south | FLAG681==0 | `0x08061ad7` → `0x08061b1e` → RELOAD 9 (`0x08061b3e`) | **2.9** |
| **reunion tail** | sel-4 tiles rows 20–24, cols 8/16 (after the cutscene) | none (no VAR110/flag gate traced) | `0x08061cf7` → RELOAD 9 (`0x080621bb`) | **2.9** |
| 2.10 → 2.12 | — | — | **NONE EXISTS** | — |
| 2.10 → 2.14 | — | — | **NONE EXISTS** | — |
| 2.10 → 2.8 | — | — | **NONE EXISTS** | — |
| 2.10 → world map | — | — | **NONE EXISTS** (no Digdig return hole; destination menu is dead code) | — |

No CALLs to the room-transition subroutine (`0x0806d884` / `0x0806d88d`)
from 2.10-rooted code. The destination-menu LOAD 2 / LOAD 10 at
`0x0806176f` / `0x08061785` is unreachable dead code (v96).

**Entries into 2.10:** only two — the 2.0 hub menu choice 4 → RELOAD 10
(`0x0805715e`, q210; menu-predicate table `0x084aab54` undecoded, so choice 4
being offered live is provisional) and 2.9 sel-8 → RELOAD 10 (§7).

---

## 7. The 2.10 → 2.9 → sel-8 round-trip (deliverable 3)

### 7.1 The sequence

1. **2.10 sel-1 → 2.9.** RELOAD 9 (`0x08061b3e`). Gated FLAG681==0
   (i.e. post-reunion, or on an entry where the cutscene never ran).
2. **2.9 entry — map-select `0x080611a1`:**
   ```
   FLAG[234]==1 -> skip (0x0806129c)
   VAR[40]==10 -> 0x08061214   ; var416=7
   VAR[40]==12 -> 0x08061262   ; var416=2
   else -> VAR[416]=1
   then VAR[40]=9 (in every branch: 0x08061208 / 0x08061256 / 0x08061297)
   ```
   Entering from 2.10 gives `VAR40==10` → **`var416=7`**.
3. **2.9 var416=7 map variants** (s14 §2.2, corrected):
   - default (`0x082990c4`): B5 only — **no sel-8, no sel-9**.
   - FLAG688==1 (`0x08299304`): B5, **B8** — sel-8 tiles present.
   - VAR110==1 (`0x08299548`): B5, A12 — sel-8 absent.
   Sel-8 is a Tile-B tile (`0xfa00`, row 3, cols 12–16) in blob
   `0x08299304`, installed only in the var416=7 branch when FLAG688==1.
4. **sel-8 gate:** `FLAG688==1` **AND** `VAR110≠1`.
   - **FLAG688** is settable in 2.9: `=1` at `0x08060832`, reached via the
     menu SWITCH at `0x0805f896` (a sel-10/sel-11 menu case — the signpost:
     TEXT at `0x08060859`, "It says: Peak / Base"). `=0` at `0x08061028`.
     So the player can enable sel-8 by reading the signpost in 2.9.
     (FLAG688's exact menu item / sel-10-vs-sel-11 attribution is unpinned;
     the set itself is traced.)
   - Sel-8 handler → RELOAD 10 → **2.10**.
5. **Result: a working 2.10 ↔ 2.9 shuttle** (provided FLAG688==1 and
   VAR110≠1 when in 2.9 var416=7).

### 7.2 Is it a viable round-trip for fetching the brother? **No.**

- `var416=7` has **no sel-9 tiles** (no 2.9 → 2.12 path in this variant),
  and sel-9 is a proven deadlock in any case (sf report).
- The shuttle returns the player to 2.10 — where they started. It never
  reaches 2.12 (where the brother is), 2.13, or 2.14.
- Its only use would be re-entering 2.10 after leaving via sel-1 — a loop
  with no progress value. **Do not spend live time on it as an escape route.**

### 7.3 VAR40 — what sets it (partially pinned)

- **Script census (e210_w.py §a):** VAR40 is written by entry code of 2.0
  (=0), 2.3 (=3), 2.4 (=4), 2.5 (=5), 2.7 (=7), 2.8 (=8), 2.9 (=9, three
  branches), 2.11 (=11), 2.14 (=14, three), 2.15 (=15, two), 2.16 (=16, two),
  2.17 (=17), 2.18 (=18), 2.19 (=19), 2.20 (=20), 2.23 (=23), 2.24 (=24).
  **No script writes exist for 2.1, 2.2, 2.6, 2.10, 2.12, or 2.13.**
- **RELOAD handler `0x080009f8`** (Capstone disassembly): literal pools
  `0x02003990` (byte-var base) and `0x03002c48` (scene state). It stores
  scene → VAR13 (`base+0xd`) and subscene → VAR14 (`base+0xe`), and scene /
  subscene → `[0x03002c48]` and `[r2+0xd]` / `[r2+0xe]`. **It does NOT write
  VAR40.** No op-0x41 COPY targets VAR40 anywhere (0 occurrences); no
  literal `0x020039b8` occurs in the ROM.
- **Room-transition script `0x0806d884` / `0x0806d88d`** (VAR96=0/1 entries)
  → body `0x0806d896` → `CALL 0x0806d8a1` (pre-load 2.12 graphics/maps) +
  `CALL 0x0806d9a6` (wait 100+90=190 frames, NATIVE `0x08049679`,
  `CALL 0x084aa220`). **No VAR40 write.**
- **Working model (provisional on the exact writer):** VAR40 is the "current
  subscene", set at each room's entry (by the entry script where one exists,
  otherwise by an unpinned native in the entry chain). 2.9's map-select reads
  it *before* 2.9 overwrites it with 9, so it sees the subscene the player
  came from. Live evidence: VAR40==12 on 2.12 → 2.9 entry (→ var416=2,
  verified repeatedly); VAR40==13 on arrival in 2.13 from 2.12. The 2.10 leg
  (VAR40==10 → var416=7) follows the same mechanism but is **not yet
  live-verified** — it is the one leg of the round-trip that still needs a
  live check (it is verified as a side effect of §9 if the reunion fires
  and the player lands in 2.9 var416=7).
- **Do not encode VAR40 as AP logic** (same standing rule as before: it is a
  shared last-subscene register, and the 2.9 map-select's use of it is the
  only place it matters).

---

## 8. The vanilla-order hypothesis, tested (deliverable 4)

### 8.1 The hypothesis (p210 §5.2 item 2, provisional)

> The player reaches 2.10 via the hub BEFORE picking up the brother, and the
> brother is then brought to 2.10 by a route that does not go through the
> pocket. No such route was traced; it would require a 2.10 → 2.12 path that
> avoids the sel-9 deadlock.

### 8.2 Test against the decoded exits

- **"A 2.10 → 2.12 path exists": FALSE.** 2.10's only exits are to 2.9.
  There is no 2.10 → 2.12 exit in any form (no RELOAD 12, no LOAD 12, no
  room-transition call, no destination-menu route — the menu is dead code).
- **"The brother must be brought to 2.10": FALSE (on current evidence).**
  The reunion has no VAR110 gate (§5). The brother does not need to be
  present.
- **"Reach 2.10 via the hub before picking up the brother": TRUE and is the
  correct approach** — but for a different reason than the hypothesis assumed:
  not as a staging step for fetching the brother, but as the way to do the
  reunion itself.

### 8.3 What the vanilla order most likely is (revised)

1. World map → Sunny Peak → 2.0 hub → choice 4 → **2.10** (VAR110==0).
2. First-entry cutscene ("He's not here…") → FLAG681=1 → sel-4 patch
   installed.
3. Walk to the sel-4 tiles (rows 20–24, cols 8/16) → **reunion fires**
   → Hamigos lesson → FLAG240=1 → VAR110=0 → RELOAD 9 → 2.9.
4. 2.9 (var416=7) → sel-7 (VAR110==0) → RELOAD 8 → 2.8 → Digdig return
   hole → world map → Clubhouse → love-note → Boss → Sandy Bay.

The 2.12 escort chain (monkey → bananas → sel-5 patch → VAR110=3) is then
either a **separate quest thread** (finding the brother *after* the reunion,
or an optional/alternate path to the same reunion in a different story
branch), or content whose reunion-side payoff is elsewhere — **not** a
prerequisite for the Arnie reunion. Which of those it is cannot be decided
from 2.10 alone; it needs the live test plus, if the test passes, a later
trace of what VAR110==3 *does* unlock (if anything) post-reunion.

### 8.4 From the current live state (2.13, VAR110==3, pocketed)

**No sequence in the traced code gets VAR110==3 into 2.10.** The exits do
not exist (2.12 → 2.9 is the only way out of the pocket toward 2.10's
neighbourhood, and 2.9 → 2.10 needs var416=7, which needs VAR40==10, which
needs having come *from* 2.10 — circular). **No such sequence is needed** if
§5 holds: abandon the pocketed state, reload a pre-brother anchor, and do
the reunion with VAR110==0 (§9). The pocket (slot 9, `sunny2-13-boyblock`)
remains the anchor for the reorder decision only if the §9 live test fails.

### 8.5 From a pre-brother state (VAR110==0)

The exact sequence is §9. It does not involve the brother at all.

### 8.6 The missing link, stated precisely

There is **no missing exit**. The missing piece was a false premise: that
the reunion requires the brother present. If the §9 live test confirms the
reunion fires with VAR110==0, the chain is complete and the pocket, the
sel-9 deadlock, FLAG127's circularity, and the destination menu's deadness
all become irrelevant to the Arnie reunion. **If the live test fails** (the
reunion does not fire with VAR110==0), then the gating mechanism is in
**native code** (not script) or in an undecoded branch of the sel-4 handler,
and the next step is a live RAM diff around the sel-4 trigger plus a native
trace of the lesson sub's callees — not another script census.

---

## 9. Live prescription (deliverable 5)

**Do this from a pre-brother anchor. Do NOT attempt it from slot 9
(pocketed, VAR110==3).**

1. **Load a pre-brother anchor** — slot 6 (`sunny2-8-east`), slot 5
   (`sunny2-8-cave`), or `sunny2-9-var416-2-2026-11-04.State` (VAR110==0).
   **Verify VAR110==0 on the overlay after loading.**
2. **Reach the world map:** from 2.8, use the Digdig return hole
   (sel-7, Digdig case 4 → direct LOAD 10, no gate, no brother call). From
   2.9 with VAR110==0: sel-7 (X the brother) → RELOAD 8 → 2.8 → Digdig hole.
3. **World map → Sunny Peak → 2.0 hub.** Verify the entry menu appears
   (VAR15==0 AND FLAG2==1). **Save a named checkpoint here** (hub entry,
   VAR110==0) so the test is repeatable.
4. **Hub menu choice 4 → RELOAD 10 → 2.10.** Verify on arrival:
   VAR110==0, VAR40==10. The "He's not here…" cutscene should play (first
   entry); advance it with Tab + sustained X holds. Verify FLAG681==1 after
   it (sel-4 patch installed).
5. **Walk to the sel-4 tiles.** Spawn is tile (13,34). Walk west to col 8,
   then north. The first sel-4 tile met is **(row 24, col 8)** (patch tiles
   also at rows 20–23, cols 8/16). Use short Tab bursts; check position on
   the overlay. **Do not walk north past row 24 on col 8** — the trigger
   fires on stepping onto the tile.
6. **Observe and record:**
   - **If the reunion cutscene fires** ("Don't worry, we'll find the little
     tyke sooner or later…", "Ah! Arnie!", …): the reunion is confirmed
     ungated. Let it play through the Hamigos lesson ("You learned [word]!").
     Verify in the RAM log: award selector 2, FLAG240=1, VAR110=0, RELOAD 9
     → 2.9. **Save a named checkpoint immediately** (the reunion checkpoint)
     and back it up by name (verify md5). Then continue per §8.3 step 4:
     2.9 sel-7 (VAR110==0) → 2.8 → Digdig hole → world map → Clubhouse.
   - **If it does NOT fire** (no cutscene, a loop, "He's not here…" again, or
     any other text): record exactly what happens (RAM log + screenshot),
     note the exact feet tile / facing / VAR110 / FLAG681 / FLAG240, reload
     the hub checkpoint, and report. Do not force it, do not retry with a
     different VAR110 value until the failure mode is analysed — the gate
     would be native, and the next step is a RAM diff, not a retry.
7. **Side verification (free, same run):** on landing in 2.9 after the
   reunion, check the overlay: VAR40 should read 10 at entry and the room
   should be var416=7 (sel-8 tiles present iff FLAG688==1 — read the signpost
   first if testing sel-8). This verifies the §7 round-trip leg.

**Checkpoint discipline:** keep slot 9 (`sunny2-13-boyblock`) as the pocket
anchor; do not overwrite it. The hub checkpoint (step 3) and the reunion
checkpoint (step 6) get fresh named saves, backed up by name immediately
(verify md5).

---

## 10. New findings for AP logic (from this trace)

1. **FLAG16=1 is set at the 2.12 first meeting** (`0x08063aa9`), not only at
   the reunion (`0x08061f71`). Full first-meeting sequence (`0x08063a99`):
   `VAR110=1` (`0x08063aa1`), `FLAG246=1` (`0x08063aa5`), **`FLAG16=1`**
   (`0x08063aa9`), `VAR19=2` (`0x08063aad`), `VAR423=1` (`0x08063ab9`).
   FLAG16 gates the 2.1/2.6 return holes (`FLAG16==0 OR FLAG235==1`). AP
   implication: meeting the brother closes those holes unless Oxnard is
   reunited (FLAG235==1). Do not encode the holes as unconditional.
2. **VAR19=2 means "brother met"** (set at the 2.12 first meeting). VAR19
   writes, whole ROM: `=1` at 2.10 reunion (`0x08061f75`), `=2` at 2.12 first
   meeting (`0x08063aad`), `=1` at 2.17 (`0x080684db`), `=3`/`=1` at 6.18
   (`0x080c4c73` / `0x080c5036`). VAR19 reads in 2.10: `==1` → room loop
   (`0x080616e2`), `==2` → follower-less branch (`0x08061a02`) and
   `==2` → `0x08061ce4` in the sel-3 picture interaction (`0x08061cb1`).
   VAR19 is a shared story-progress var; **do not encode it as AP logic**
   (same rule as VAR40).
3. **FLAG688 (sel-8 gate) is settable by the player in 2.9** (signpost menu
   case, `0x08060832`). It is not a hidden/story flag. This matters only for
   the 2.10 ↔ 2.9 shuttle, which has no AP value — noted for completeness.
4. **The reunion is the only couple whose handler has no escort gate in
   script.** The other 11 couples' reunion gates were not re-examined here;
   do not generalise this finding to them.

---

## 11. Open items / what remains undecoded

- **Live test (§9)** — the decisive verification. Everything in §5 is
  static; a native gate cannot be excluded from script alone.
- **Sel-4 handler text branching on VAR110** — whether dialogue lines vary
  with the brother present (flag/var writes are unconditional; text flow
  not exhaustively decoded).
- **The native that sets VAR40=10/12 at 2.10/2.12 entry** — behaviour is
  live-verified for 2.12; the writer is unpinned. (Candidates: a scene-load
  native in the entry chain; the RELOAD handler is excluded — it writes
  VAR13/VAR14, not VAR40.)
- **FLAG688's exact menu item** (sel-10 vs sel-11, which case) — the set
  itself is traced; the attribution is unpinned.
- **Word-menu sel trigger tiles in 2.10** (sel-2/3/5/6/7/8/9) — unpinned;
  irrelevant to exits.
- **What VAR110==3 unlocks post-reunion, if anything** — the escort chain's
  purpose if the reunion does not need it. (Follow-up trace, only if §9
  passes.)
- **Hub menu-predicate table `0x084aab54`** — choice 4 being offered live is
  still provisional (q210). §9 step 3 verifies it live.

---

## Appendix A — address index (2.10)

| item | address |
|---|---|
| entry | `0x080616d0` |
| room loop | `0x080616f1` |
| n=5 switch (VAR96≠0) | `0x0806170a` |
| destination menu (dead code) | `0x0806174b` (LOAD 2 `0x0806176f`, LOAD 10 `0x08061785`) |
| dispatch SWITCH n=9 | `0x08061720` |
| main setup | `0x0806179c` |
| attribute blob (op 0x07) | `0x0829bb84` → `0x0201e2d0` |
| sel-4 patch blob (op 0x35, routine `0x08062590`) | `0x0829bd88` |
| geometry patch blob (routine `0x080625a0`) | `0x0829bdb8` |
| entry cutscene "He's not here" | `0x08062413` (FLAG681=1 at `0x08062457`) |
| first-entry routine | `0x08061a5a` (FLAG682=0) |
| VAR19==2 branch | `0x08061a23` |
| FLAG234==1 setup tail | `0x08061a47` |
| setup tail (VAR110 anim branch) | `0x080624bf` (VAR110==3 → `0x080624dc`) |
| sel-1 (exit → 2.9) | `0x08061ad7` (exit path `0x08061b1e`, RELOAD 9 `0x08061b3e`, blocked text `0x08061b40`) |
| sel-2 | `0x08061b69` |
| sel-3 (5-item menu) | `0x08061c29` (Digdig case 4 `0x08061acd`; picture `0x08061cb1`) |
| sel-4 reunion | `0x08061cf7` (tail `0x08062194`–`0x080621bb`) |
| sel-5 | `0x080621bd` |
| sel-6 | `0x080622ee` |
| sel-7 | `0x08061b8f` |
| sel-8 | `0x08061bb5` |
| sel-9 | `0x08061bdb` |
| lesson sub (Hamigos, VAR118=57) | `0x080623c5` (VAR118=57 at `0x080623df`) |
| FLAG240=1 (sole write) | `0x0806219c` |
| VAR110=0 (reunion tail) | `0x080621a4` |
| FLAG16=1 (reunion) | `0x08061f71` |
| VAR19=1 (reunion) | `0x08061f75` |
| FLAG234=1 (reunion) | `0x08061fd8` |
| VAR121=2 (reunion) | `0x08061fec` |
| RELOAD handler (native) | `0x080009f8` (VAR13=scene, VAR14=subscene) |
| room-transition script | `0x0806d884` (VAR96=0) / `0x0806d88d` (VAR96=1) → body `0x0806d896` |
| 2.9 map-select | `0x080611a1` (VAR40==10 → `0x08061214`; ==12 → `0x08061262`; VAR40=9 at `0x08061208` / `0x08061256` / `0x08061297`) |
| 2.9 dispatch SWITCH n=15 | `0x0805f771` |
| FLAG688=1 (signpost menu case) | `0x08060832` (via SWITCH `0x0805f896`) |
| 2.12 first meeting | `0x08063a99` (VAR110=1 `0x08063aa1`, FLAG246=1 `0x08063aa5`, FLAG16=1 `0x08063aa9`, VAR19=2 `0x08063aad`) |

## Appendix B — scripts

`e210_a.py` … `e210_w.py` in `~/workspace/hamtaro/`. New in this final pass:
`e210_u.py` (entry routine `0x08061a5a`, `0x08061a23`, `0x08061a47`, VAR19
write/read census), `e210_v.py` (2.12 first meeting, FLAG688 context,
`0x08061cb1` picture interaction), `e210_w.py` (VAR40 census, VAR110 census
filtered to root 2.10, RELOAD-handler literal pools, first-meeting and
FLAG688 summaries). Earlier scripts (e210_a–e210_t) decoded the entry,
dispatch, sel handlers, reunion, lesson sub, setup, attribute/sel-4/geometry
blobs, entity placements, and the VAR110 census.
