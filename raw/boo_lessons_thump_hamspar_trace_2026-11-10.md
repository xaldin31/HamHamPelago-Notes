# Boo Manor Word Lessons — Thump-P (5/4) and Hamspar (5/11)

**Date:** 2026-11-11 · **Scope:** static only. No emulator, no BizHawk, no live game
state, no ROM/repo writes, no `emulator_active` / `driver.lock` touched.
**ROM:** `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3)
**Probes:** `~/workspace/hamtaro/boo57th_a.py` … `boo57th_i.py` (new, this task)
**Method:** hamtools `events.walk(data)` via `g11_lib` (linear decode / DFS /
whole-ROM censuses), Thumb disassembly of the script-engine SWITCH handler
(`capstone`), the modding kb (`event_scripts.md`) for MENU/SWITCH semantics.
Same method as `boo54_sel3_trace_2026-11-10.md` and
`boo511_sel10_trace_2026-11-10.md` (TileToSelector rules reused verbatim).

**Conventions:** `N/M` = scene/subscene; `VARnn` = byte var nn (`0x02003990 + nn`);
`FLAGnn` = script flag nn. Opcodes: `0x0d` RELOAD, `0x1d` SWITCH, `0x24` MENU,
`0x2d` SETVAR, `0x33` BRFLAG, `0x46` FLAG set/clear. SWITCH indexes
table[SEL−1]; the selector is the u16 at `0x03001fac`.

## 0. Verdicts (read this first)

| # | Lesson | Recipe (one line each) |
|---|---|---|
| 1 | **Thump-P (word 71, flag 141)** in 5/4 | From 5/3: pin (28,15) + Right hold → 5/4. Pin **(25,18)** (SEL-6 `0x0406` strip) → pin OFF → advance the one-shot dialogue → 8-item menu opens → **Down ×5 to Heyhoo (last row) → X** → cutscene → `SETVAR var118=71` → lesson routine → **FLAG141=1**. Verify: `learned_count` 75→76, FLAG141=1. |
| 2 | **Hamspar (word 31, flag 101)** in 5/11 | From 5/4: SEL 5, pin (9,11) facing north → 5/11. Pin **(23,14)** (SEL-8 `0x0008` tile) → X → 4-item menu → **item 1 Hamha → X** (sets `var150=2`) → X again on the same tile → now a 6-item menu → **Down ×4 to Blash-T (item 5) → X** → cutscene → lesson sub → **FLAG101=1**. Verify: `learned_count` 76→77, FLAG101=1, var150=3. |

Both lessons are reachable from the current live state (5/3 free roam,
`learned_count`=75, FLAG102/185/388/679/687/359/103/104 all 1). No VAR15
holder, no injection, no flag pre-set is needed for either lesson.
Go-P (word 16) is already learned — not traced here, per the task.

## 1. Menu-indexing proof (applies to both lessons — read once)

The one fact that decides both recipes is how a menu pick maps to the
SWITCH table after the menu. Two sources settle it:

1. **Modding kb, `event_scripts.md`:** op `0x24` (MENU) is
   "u8 count, ptr menu item IDs, ptr item predicates; **result to
   selector**", and: "**Menu initialization at `0x08008544` retains
   original one-based item positions when filtering items, rather than
   renumbering the surviving list.**" The `0` entries (empty slots) are
   filtered out of the *display*, but the surviving items keep their
   **original one-based positions** as the selector result.
2. **Disassembly of the SWITCH handler (`0x080029fc`, Thumb, capstone):**
   it loads the selector (u16 at `0x03001fac`), branches to fall-through
   if it is 0, otherwise computes `(selector−1)*4` and reads
   `table[selector−1]` — **no bounds check**. Confirmed by resolving the
   literal pool (`ldr r0, [pc, #0x14]` → `0x03001fac`).

**Consequence:** in a menu `[1,2,3,4,13,0,48,0]`, Heyhoo (48) is displayed
as the 6th row (the `0` at position 6 is hidden) but picking it sets the
selector to **7** (its original position), so the SWITCH dispatches to
table[6]. A pick is addressed by the item's *original* position, not its
displayed row. The same holds for the 5/11 menu `[1,2,3,4,19,0]` (Blash-T
is original position 5 = displayed row 5; the trailing `0` changes nothing).

**Correction to the 5/4 trace:** its §7 claim that "SEL-10 item 7
(`0x0809cc14`) toggles the map variant / flips FLAG675" is **wrong**.
Decoded here, `0x0809cc14` is a TEXT routine (`CALL 0x084b1b9a`, TEXT
`0x0846c6f8`, `BRFLAG flag185`, TEXT `0x08491c63`, loop) — it writes
neither FLAG675 nor any OP07 blob. There is no FLAG675 flip in the SEL-10
menu. The live fact that the SEL-5 exit works with FLAG675=0 stands; the
trace's variant-gate explanation for it does not.

## 2. Thump-P (word 71, learn flag 141) — 5/4

### 2.1 The lesson entry and its sole caller

Whole-ROM census: the **only** reference to the lesson entry `0x0809cde8`
is the u32 at `0x0809c9af` — the 7th entry of the SEL-6 menu's SWITCH
table. No CALL, no JMP, no BR reaches it. The lesson site `0x0809ce2c`
is reached by fall-through inside that routine only.

```
0x0809cde8: SETVAR var426=1
0x0809cdec: CALL 0x084af9ae
0x0809cdf1: CALL 0x084ac444
0x0809cdf6: OP06
0x0809cdff: OP06
0x0809ce08: CALL 0x084b7767
0x0809ce0d: TEXT ptr 0x08491a37          ; cutscene dialogue
0x0809ce13: op 0x19
0x0809ce16: BRFLAG flag141 sense=1 -> 0x0809ce82   ; already learned: skip to repeat text
0x0809ce1e: CALL 0x084aadf7
0x0809ce23: NATIVE 0x0804cef5
0x0809ce28: FLAG233=1
0x0809ce2c: SETVAR var118=71             ; <-- Thump-P lesson site (audit §4)
0x0809ce30: op 0xb
0x0809ce34: CALL 0x080d01c4               ; lesson routine (sets learn flag 141 = 71+70)
0x0809ce39: FLAG234=1
0x0809ce3d: CALL 0x0809d2ff
0x0809ce42: FLAG233=0
0x0809ce46: CALL 0x084aae46
0x0809ce4b: OP06 ×4
0x0809ce6f: OP05
0x0809ce70: CALL 0x084b1c32
0x0809ce75: SETVAR var9=71
0x0809ce79: TEXT ptr 0x0846c67d           ; "You learned" tail
0x0809ce7f: op 0x19
0x0809ce82: CALL 0x084b7753
0x0809ce87: TEXT ptr 0x08491a80           ; repeat text (also reached when flag141==1)
0x0809ce8d: op 0x19
0x0809ce90: SETVAR var426=1
0x0809ce94: op 0x10
0x0809ce9a: JMP 0x0809c82a (loop)
```

**Gate: only learn flag 141** (audit §4 confirmed). `FLAG141` is currently
0, so the lesson branch is taken. The `BRFLAG flag141` is the only gate —
no VAR426, FLAG675, FLAG185 or award pre-condition.

### 2.2 The SEL-6 menu (the only trigger)

5/4's main-loop SWITCH is `0x0809c859` n=10 (boo54 trace). SEL 6 →
`0x0809c922`:

```
0x0809c922: SETVAR var18=16
0x0809c926: NATIVE 0x080499b5
0x0809c92d: SWITCH n=1 targets=['0x0809c965']   ; menu path
0x0809c933: BRFLAG flag488 sense=1 -> 0x0809c82a (loop)   ; one-shot seen: loop
0x0809c93b: CALL 0x080c39cb
0x0809c940: op 0x44
0x0809c948: op 0x10
0x0809c94e: FLAG488=1
0x0809c952: CALL 0x084b7753
0x0809c957: TEXT ptr 0x0849197e          ; one-shot dialogue (first SEL-6 trigger only)
0x0809c95d: op 0x19
0x0809c960: JMP 0x0809c82a (loop)

0x0809c965: CALL 0x080c39cb
0x0809c96a: SETVAR var18=16
0x0809c96e: op 0x44
0x0809c976: op 0x10
0x0809c97c: BR var426==1 -> 0x0809c9bc   ; VAR426==1: the other menu (below)
0x0809c986: CALL 0x084a9eee
0x0809c98b: MENU count=8 items=[1, 2, 3, 4, 13, 0, 48, 0]   ; Hamha, Hif-hif, Tack-Q, Digdig, Stickie, (0), Heyhoo, (0)
0x0809c995: SWITCH n=8 targets=[0x0809ccea, 0x0809cd35, 0x0809cd7a, 0x0809cd8e,
                                 0x0809cda2, 0x0809cbc0, 0x0809cde8, 0x0809cbc0]
0x0809c9b7: JMP 0x0809c82a (loop)
```

SWITCH table (raw, verified by re-reading the table bytes):

| Pos | Item (word) | Target | Effect |
|---|---|---|---|
| 1 | Hamha (1) | `0x0809ccea` | greeting + `BRFLAG flag687` (already 1), loop |
| 2 | Hif-hif (2) | `0x0809cd35` | TEXT `0x084919e0`, loop |
| 3 | Tack-Q (3) | `0x0809cd7a` | `CALL 0x0809d08a`, loop |
| 4 | Digdig (4) | `0x0809cd8e` | `CALL 0x0809d08a`, loop |
| 5 | Stickie (13) | `0x0809cda2` | TEXT `0x084919fd`; if `var426==2` → TEXT `0x08491afe` → `JMP 0x0809cf74` |
| 6 | (empty) | `0x0809cbc0` | `CALL 0x0805ec0c` (error TEXT `0x0846c535`), loop |
| **7** | **Heyhoo (48)** | **`0x0809cde8`** | **SETVAR var426=1 → Thump-P lesson (§2.1)** |
| 8 | (empty) | `0x0809cbc0` | error routine, loop |

**Heyhoo (word 48) is learned** (not in the unlearned list; learn flag 118
is set), so it renders by name and is pickable. It is the **last displayed
row** (6th row) of the menu, at **original position 7** — the pick sets the
selector to 7 (§1).

### 2.3 VAR426 — what it is and why it starts at 0

Whole-ROM census of `SETVAR var426` (`2d aa 01 XX`):

| Value | Sites in 5/4 | Meaning |
|---|---|---|
| 0 | `0x0809d2f2` (loop prologue `0x0809d2ea`) | **Reset on every 5/4 entry** (unless FLAG234==1, the lesson/award completion flag, which skips the reset). So every 5/4 visit starts with VAR426==0 and the SEL-6 menu above. |
| 1 | `0x0809cde8` (Heyhoo pick → lesson entry) and `0x0809ce90` (lesson tail) | Set by the lesson itself. |
| 2 | `0x0809cb61` (SEL-9 handler, `0x0809cb5b`) | Standing on the SEL-9 tile (`0x0409` L-shape) while VAR426==1 advances it to 2. |

The other `var426=1` hits (`0x0806b8xx`, `0x080a5bbb`, `0x080a6e19`,
`0x080ab97c`) belong to other rooms. **VAR426 is a per-visit 5/4 stage
var, not a gate** — the lesson does not require it to be pre-set; the
Heyhoo pick sets it as its first action.

**The VAR426==1 menu (for reference, not needed for the lesson):** once
VAR426==1, SEL-6 opens a different menu at `0x0809c9bc` — `BRFLAG flag186`
(Bronze Card) sense=1 → 6-item menu `[1,2,3,4,13,0]` at `0x0809c9d8`, else
8-item menu `[1,2,3,4,13,0,50,0]` (item 7 = **Ta-Dah, word 50**, target
`0x0809cf88`). FLAG186's live state was not read; it does not affect the
lesson (the lesson is on the VAR426==0 menu). Do not chase the Ta-Dah
item — Ta-Dah is already learned in this lineage.

### 2.4 SEL-6 tile and live recipe

- **Tile:** `0x0406` strip, **row 18, cols 22–28** (boo54 trace §3). AUTO
  (bit 10) — standing on it fires SEL 6. No NPC stands on it (nearest:
  ent 27 at (24,14), ent 16 at (25,12)). 5/4's RECORDS installs no
  records, so no NPC can mask it.
- **Pin cell: (25,18)** (middle of the strip). Backups: any (c,18),
  c ∈ 22–28.
- **Route from 5/3:** pin (28,15) → pin OFF → hold Right (L) 2s → SEL 3
  → RELOAD 4 → 5/4 arrival (4,15) facing east (proven live 2026-11-11).
- **Recipe:**
  1. Pin **(25,18)** → pin OFF. SEL 6 fires on standing.
  2. If the one-shot dialogue appears (FLAG488==0, TEXT `0x0849197e`),
     advance it with short X taps until it closes. The AUTO tile
     re-fires on the next frame and the menu opens. (If the menu does not
     open after the dialogue, step off the strip and pin (25,18) again.)
  3. Menu shows 6 rows: Hamha, Hif-hif, Tack-Q, Digdig, Stickie,
     **Heyhoo**. **Down ×5** to Heyhoo (last row) — verify by screenshot
     that the cursor is on Heyhoo — then **X (2s hold)**.
  4. Cutscene plays (TEXT `0x08491a37` etc.). Advance with short X taps
     in small batches until the "You learned" tail (TEXT `0x0846c67d`)
     and the repeat text (TEXT `0x08491a80`) have both closed and the
     game is in free roam (pc back at the loop `0x0809c82c`).
  5. **Verify:** FLAG141=1, `learned_count` 75→76, VAR426=1. (A fresh
     read with a new filename — do not reuse a one-shot name.)
- **Do NOT:** pick Stickie (item 5) expecting the lesson — it only
  dialogues (and jumps to `0x0809cf74` if VAR426==2); press B during the
  cutscene; stand on the SEL-9 `0x0409` L-shape (cols 20/30 rows 15–20,
  row 21 cols 20–30) after the lesson unless VAR426=2 is wanted.
  After the lesson, go straight to the 5/4→5/11 exit (below) — do not
  re-open the SEL-6 menu (it is now the VAR426==1 menu, whose Heyhoo
  slot is replaced by Ta-Dah / removed).

## 3. Hamspar (word 31, learn flag 101) — 5/11

### 3.1 The lesson sub and its sole caller

Whole-ROM census: the **only** CALL to the lesson sub `0x080a0bf6` is at
`0x080a0944`.

```
0x080a0bf6: BRFLAG flag101 sense=1 -> 0x080a0c47 (RET)   ; already learned: no-op
0x080a0bfe: FLAG233=1
0x080a0c02: FLAG234=1
0x080a0c06: NATIVE 0x0804cef5
0x080a0c0b: CALL 0x084aadf7
0x080a0c10: FLAG674=1
0x080a0c14: SETVAR var118=31             ; <-- Hamspar lesson site (audit §4)
0x080a0c18: op 0xb
0x080a0c1c: CALL 0x080d01c4               ; lesson routine (sets learn flag 101 = 31+70)
0x080a0c21: CALL 0x080a0256
0x080a0c26: CALL 0x084aae46
0x080a0c2b: op 0x25
0x080a0c31: SETVAR var9=31
0x080a0c35: CALL 0x084b1c16
0x080a0c3a: TEXT ptr 0x0846c67d           ; "You learned" tail
0x080a0c40: op 0x19
0x080a0c43: FLAG233=0
0x080a0c47: RET?
```

**Gate: only learn flag 101** (audit §4 confirmed). `FLAG101` is currently
0. `FLAG674=1` is set alongside (already 1 in this lineage — it was set by
the 5/11→5/10 exit).

The caller, `0x080a090b` (reached via the SEL-8/SEL-9 menu item 5, §3.2):

```
0x080a090b: SETWORDVAR var34=176, var35=88, var36=216, var37=88
0x080a091f: SETVAR var225=2, var226=2
0x080a0927: CALL 0x084acbb5
0x080a092c: CALL 0x084af124
0x080a0931: CALL 0x084ac58d
0x080a0936: CALL 0x084b43cd
0x080a093b: TEXT ptr 0x08492588           ; cutscene dialogue
0x080a0941: op 0x19
0x080a0944: CALL 0x080a0bf6               ; <-- Hamspar lesson sub
0x080a0949: CALL 0x084b43cd
0x080a094e: TEXT ptr 0x08492661
0x080a0954: CALL 0x084b44bd
0x080a0959: TEXT ptr 0x08492677
0x080a095f: op 0x19
0x080a0962: op 0x10 ×2
0x080a096e: OP05
0x080a096f: op 0x3c
0x080a0979: op 0x3b ×2
0x080a097f: SETVAR var150=3
0x080a0983: CALL 0x080a0e51               ; OP35 patch reinstall
0x080a0988: JMP 0x080a01c0 (loop)
```

### 3.2 The two-step trigger: var150 must be 2 first

5/11's main-loop SWITCH is `0x080a01ef` n=9 (boo511 trace). SEL 8 →
`0x080a083f`, SEL 9 → `0x080a09de`. Both handlers branch on `var150`:

| var150 | SEL-8 / SEL-9 menu | Item 5 |
|---|---|---|
| 1 (entry state) | 4-item `[1,2,3,4]` (Hamha, Hif-hif, Tack-Q, Digdig) | — (no item 5) |
| **2** | **6-item `[1,2,3,4,19,0]`** (… Digdig, **Blash-T**, (0)) | **Blash-T → `0x080a090b` → lesson sub** |
| 3 (after lesson) | 4-item `[1,2,3,4]` again (the `var150==2` branch is no longer taken) | — |

Whole-ROM census of `SETVAR var150` (`2d 96 00 XX`): the **only** sites
are `=1` at `0x080a0b77` (5/11 entry sequence), `=2` at `0x080a08b5`
(SEL-8 item 1) and `0x080a0a54` (SEL-9 item 1), `=3` at `0x080a097f`
(lesson tail). **There is no other way to reach var150=2.**

- **SEL-8 item 1 (Hamha), `0x080a089d`:** `CALL 0x084ad5f5`,
  `CALL 0x084ac58d`, `CALL 0x084b43cd`, TEXT `0x08492438`, op 0x19,
  **`SETVAR var150=2`**, `JMP 0x080a0997` (animation ops → loop).
- **SEL-9 item 1 (Hamha), `0x080a0a3c`:** same shape, TEXT `0x084926d4`,
  **`SETVAR var150=2`**, `JMP 0x080a0997`.

So the lesson needs **two menu visits**: first pick Hamha (item 1) to arm
`var150=2`, then re-open the same menu and pick Blash-T (item 5).

**Blash-T (word 19) is learned** (not in the unlearned list; learn flag 89
is set), so it renders by name and is pickable. The 6-item menu displays
5 rows (the trailing `0` is hidden); Blash-T is displayed row 5 =
original position 5 — no indexing ambiguity (the `0` is trailing, §1).

**var150 live state:** the 5/11 entry sequence (`0x080a0b77`, in the
FLAG674==0 branch at `0x080a0b6e`) set var150=1 on the first entry.
FLAG674 is now 1 (set by the 5/11→5/10 SEL-1 exit), so the entry
sequence does **not** replay on re-entry — no entry dialogue to advance,
and var150 is still 1. **Verify var150==1 on arrival** (fresh read); if
it already reads 2, skip step 1.

### 3.3 SEL-8 / SEL-9 tiles and live recipe

- **Tiles (boo511 trace §3):** `0x0008` (SEL 8, ACTION) at (19,11),
  (19,12), **(22–25,14)**; `0x0009` (SEL 9, ACTION) at **(26–29,14)**,
  (32,11), (32,12). ACTION = stand + X (feet tile low 6 bits = SEL).
  5/11's RECORDS installs no records, so no NPC can mask the tile.
- **Pin cells:** SEL-8 **(23,14)** (middle of the row-14 run); SEL-9
  **(27,14)**. Backups: any cell in the same run. Avoid the row-11 cells
  ((19,11)/(32,11)) — ent 16 (24,11) and ent 19 (28,11) stand on row 11.
  The row-14 runs are clear of NPCs.
- **Route from 5/4:** SEL 5, pin (9,11) facing north → RELOAD 11 → 5/11
  arrival (7,13)→(7,15) (proven live 2026-11-11, FLAG675=0 works).
- **Recipe:**
  1. (Optional but recommended) Fresh read: confirm var150==1,
     FLAG101==0, `learned_count`==76 (after Thump-P).
  2. **Step 1 — arm:** pin **(23,14)** → pin OFF → **X (2s hold)** →
     4-item menu [Hamha, Hif-hif, Tack-Q, Digdig] opens (pc
     `0x080a084e`). **Item 1 Hamha is already selected — X again (2s
     hold)** → short dialogue (TEXT `0x08492438`) → **var150=2** → back
     to free roam (pc at the loop `0x080a01c0`). Verify var150==2 with a
     fresh read (new filename).
  3. **Step 2 — lesson:** pin **(23,14)** again → pin OFF → **X (2s
     hold)** → now the 6-item menu [Hamha, Hif-hif, Tack-Q, Digdig,
     **Blash-T**] opens (pc `0x080a0874`). **Down ×4** to Blash-T
     (item 5) — verify by screenshot that the cursor is on Blash-T —
     then **X (2s hold)**.
  4. Cutscene plays (TEXT `0x08492588` → lesson sub → "You learned"
     tail TEXT `0x0846c67d` → TEXTs `0x08492661`/`0x08492677`). Advance
     with short X taps in small batches until the text box is gone and
     the game is in free roam.
  5. **Verify:** FLAG101=1, `learned_count` 76→77, var150=3. Save a
     checkpoint (QS4) once verified.
- **SEL-9 as an alternative:** the same two steps work from pin
  **(27,14)** (item 1 Hamha → var150=2 at `0x080a0a54`, TEXT
  `0x084926d4`; item 5 Blash-T → same `0x080a090b`). Use it if the SEL-8
  tile misbehaves.
- **Do NOT:** pick item 5 in the 4-item menu (there is none — the menu
  has only 4 items while var150==1); pick Hif-hif/Tack-Q/Digdig
  expecting var150 to move (only Hamha, item 1, sets it — items 2/3/4
  go to `0x080a0574`/`0x080a08be`/`0x080a061c`, none of which writes
  var150); press B during the lesson cutscene.

## 4. Full live sequence (from 5/3 free roam)

1. **5/3 → 5/4:** pin (28,15) → pin OFF → hold Right (L) 2s → SEL 3 →
   RELOAD 4 → 5/4 arrival (4,15) facing east. (Proven live.)
2. **Thump-P (§2.4):** pin (25,18) → pin OFF → advance one-shot dialogue
   → menu → Down ×5 → Heyhoo → X → advance cutscene → verify FLAG141=1,
   `learned_count`=76. Save QS4.
3. **5/4 → 5/11:** pin (9,11) → pin OFF (facing north) → SEL 5 →
   RELOAD 11 → 5/11 arrival (7,13)→(7,15). (Proven live, FLAG675=0.)
   Do not wander onto the SEL-9 `0x0409` L-shape in 5/4 on the way
   (it would set VAR426=2 — harmless, but pointless).
4. **Hamspar (§3.3):** pin (23,14) → X → item 1 Hamha → verify var150=2
   → pin (23,14) → X → Down ×4 → Blash-T → X → advance cutscene →
   verify FLAG101=1, `learned_count`=77, var150=3. Save QS4.
5. **After both lessons:** unlearned words remaining are 15, 24, 25, 39,
   43, 60, 70, 75, 78 (Hamteam, Luck-E, Trust-T, Might-T, Hampact,
   Blushie, Wait-Q, Gofor, Tinglie) — none of them is a Boo Manor lesson.

## 5. Corrections to prior traces (recorded here so they are not re-used)

- **boo54 trace §7 (SEL-10 item 7 "flips FLAG675"):** falsified (§1).
  `0x0809cc14` is a TEXT routine with no FLAG675 write and no blob
  install. The SEL-5 exit working with FLAG675=0 is a live fact; its
  mechanism is not the SEL-10 menu.
- **boo54 trace §5 (SEL-6 "VAR426==1 → `0x0809c9bc` (undecoded)"):** now
  decoded — the VAR426==1 SEL-6 menu is FLAG186-gated (6-item
  `[1,2,3,4,13,0]` if the Bronze Card is held, else 8-item
  `[1,2,3,4,13,0,50,0]` with Ta-Dah as item 7). Irrelevant to the
  lesson, which is on the VAR426==0 menu.
- **boo511 trace §2 (SEL-8/SEL-9 "word routines, no exit"):** the
  item-5 targets were only shallow-decoded there. Item 5 (Blash-T) in
  the var150==2 menu calls the Hamspar lesson sub — decoded in full
  here (§3.1–3.2). The "no exit" verdict stands; the lesson is not an
  exit.

## 6. Open items (labelled, not guessed)

- **The SEL-6 handler's `SWITCH n=1` (`0x0809c92d`) / `NATIVE 0x080499b5`:**
  the exact selector value that routes the first SEL-6 trigger to the
  one-shot dialogue vs the menu path was not fully resolved (the native
  is ARM code and did not disassemble cleanly as Thumb). The live
  behaviour per the boo54 trace is "one-shot dialogue first, then the
  menu" — if the menu does not open after the dialogue, re-pin (25,18).
  This does not affect the lesson trigger (the menu itself is fully
  decoded).
- **FLAG186 (Bronze Card) live state** was not read; it only selects
  which VAR426==1 SEL-6 menu appears after the lesson. Not needed.
- **TEXT contents** (`0x08491a37`, `0x08492588`, etc.) were not decoded
  — the parent agent reads them from screenshots, as usual.
- **SEL-5's exact live tile in 5/4** (the `0xf940` row-8 strip vs the
  pin-(9,11) route) remains the boo54 trace's open item; the pin route
  is proven live and is what §4 uses.

## 7. Probe files

All in `~/workspace/hamtaro/` (this task; outputs were printed to stdout,
not saved):

- `boo57th_a.py` — 5/4 region `0x0809cde0`–`0x0809cf00`, SEL-6
  continuation `0x0809c9bc`, SEL-9 handler, SEL-6 handler head.
- `boo57th_b.py` — `SETVAR var426` censuses (0/1/2), CALL censuses for
  `0x0809ce2c` / `0x0809cde8` / `0x080a0bf6`, SEL-6 SWITCH target
  `0x0809c965`, `0x0809c9d8`, SEL-9 `0x0809cb5b`.
- `boo57th_c.py` — linear from `0x0809cde8` (lesson) and `0x0809ce90`,
  SEL-6 menu item targets (both menus).
- `boo57th_d.py` — SEL-10 item-7 target `0x0809cc14`, Stickie
  VAR426==2 branch `0x0809cdcf`, menu items@/pred@ raw bytes, Hamspar
  lesson sub `0x080a0bf6`, caller `0x080a0944`.
- `boo57th_e.py` — dead target `0x0809cbc0`, refs to `0x080a0944`,
  SEL-8/SEL-9 handlers.
- `boo57th_f.py` — `0x0805ec0c` (error routine), SEL-8/SEL-9
  var150==2 branches.
- `boo57th_g.py` — SEL-8/9 item-5 target `0x080a090b`, item-6 target
  `0x080a098d`, `SETVAR var150` census, refs to `0x0809cde8`, entry
  sequence `0x080a0b6e`.
- `boo57th_h.py` — var150=2 setters, SEL-8/SEL-9 4-item menu targets,
  entry branch `0x080a0aae`.
- `boo57th_i.py` — post-var150=2 tail `0x080a0997`, `0x080a0256`, 5/4
  loop prologue `0x0809d2ea`, raw SWITCH tables for both menus.
- (Inline probes: word names/flags from
  `HamHamPelago/Archipelago/worlds/hamham_heartbreak/data/words.json`;
  SWITCH-handler disassembly + literal-pool resolution with capstone;
  NATIVE `0x080499b5` and OP41 `0x08003978` disassembly attempts.)

## References

- `boo54_sel3_trace_2026-11-10.md` (§2 TileToSelector; §3 5/4 map —
  `0x0406` row 18 cols 22–28; §5 SEL 6/7/8/9; §7 FLAG675 blobs —
  §7's item-7 claim corrected here).
- `boo511_sel10_trace_2026-11-10.md` (§1 loop + SWITCH n=9; §1.2
  entry dialogue / var150=1; §2 SEL table; §3 map — `0x0008`/`0x0009`
  tiles; §5 OP35 patch).
- `boo_static_2026-11-05.md` §4 (lesson table: Thump-P site
  `0x0809ce2c`, Hamspar site `0x080a0c14` — both confirmed in full
  here, with the complete trigger chains the audit did not give).
- `HamHamPelago/hamtaro-hamham-modding/kb/event_scripts.md` (op table:
  `0x1d` SWITCH "selector 1 chooses first; selector zero falls
  through", `0x24` MENU "result to selector"; "Menu initialization at
  `0x08008544` retains original one-based item positions when filtering
  items" — the decisive menu-indexing fact, §1).
- `word_lesson_audit_2026-11-08.md` (86-word lesson sites; learn flag =
  word_id + 70).
- `HamHamPelago/Archipelago/worlds/hamham_heartbreak/data/words.json`
  (word 19 = Blash-T flag 89; word 48 = Heyhoo flag 118; word 50 =
  Ta-Dah flag 120; word 71 = Thump-P flag 141; word 31 = Hamspar
  flag 101).
