# Chukchuk + Hamteam Lesson Sites — Static Trace (2026-11-07)

**Word 28, Chukchuk → flag 98. Lesson site is CONFIRMED real, reachable,
in Fun Land 3/1** — taught by the venting hamster (ent 19, tile (24,7))
via SEL-7 → Hamha → Yep, **but ONLY while `var144 < 6`** (the Fun Land
Control Room quest var). Once var144 reaches 6 (with the couple-7 award),
the cutscene plays alternate dialogue and never calls the lesson.

**Word 15, Hamteam → flag 85. Lesson site is CONFIRMED real, reachable,
in Fun Land 3/12** — taught by Stan via SEL-10 → Gasp-P (word 72, must
already be known), **but ONLY while `var167 < 5` AND `var168 ∈ {0,1}`**
(the 3/12 quest vars). Both windows are closable by ordinary quest
progress, so **read VAR144 / VAR167 / VAR168 live before travelling** —
if any window is already closed, the corresponding word cannot be learned
in this save by any statically known route (each lesson fragment has
exactly one caller).

Static only — no emulator, no live state touched. All addresses are ROM
(0x080xxxxx). Base ROM `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`
(local testing only). hamtools `g11_lib.py` / `g10_common.py` + hamtext
decodes. Probes: `chh_a.py` … `chh_p.py` in `~/workspace/hamtaro/`.

## 0. Verdicts in one table

| word | lesson fragment | room | trigger | hard gates (lesson window) |
|---|---|---|---|---|
| **Chukchuk (28)** | `0x0806fed1` (SETVAR `0x0806fee7`) | **Fun Land 3/1** | X ent 19 at (24,7) → SEL-7 → 4-item menu → item 1 (Hamha) → Yep | **var144 < 6**; FLAG691==0 on SEL-7 (cleared on 3/1 entry); answer Yep (var105=1) |
| **Hamteam (15)** | `0x0807cb2d` (SETVAR `0x0807cb42`) | **Fun Land 3/12** | X SEL-10 NPC → 6-item menu → item 5 (**Gasp-P**, word 72) | **var167 < 5**; **var168 ∈ {0,1}**; Gasp-P known (FLAG142=1) |

Flag verification (computed programmatically, `chh_a.py` / `chh_m.py`;
words.json agrees): flag = word + 0x46; byte = `0x03002170 + (flag>>3)`,
mask = `1 << (flag&7)`.

| value | flag | byte | mask | RAM var |
|---|---|---|---|---|
| Chukchuk known | FLAG98 | `0x0300217C` | `0x04` | — |
| Hamteam known | FLAG85 | `0x0300217A` | `0x20` | — |
| Gasp-P known | FLAG142 | `0x03002181` | `0x40` | — |
| var144 (Chukchuk gate) | — | — | — | VAR144 `0x02003A20` |
| var167 (Hamteam gate) | — | — | — | VAR167 `0x02003A37` |
| var168 (Hamteam gate) | — | — | — | VAR168 `0x02003A38` |
| FLAG691 (3/1 repeat-visit) | FLAG691 | `0x030021C6` | `0x08` | — |
| FLAG11 / FLAG10 (3/12 exits) | — | `0x03002171` | `0x08` / `0x04` | — |

---

# PART A — CHUKCHUK (word 28, flag 98)

## A1. The lesson fragment (CONFIRMED)

**Fragment entry `0x0806fed1`.** Full decode (`chh_b.py`):

| Addr | Op |
|---|---|
| `0x0806fed1` | `BRFLAG flag98 sense=1 -> 0x0806ff18` (skip if Chukchuk already learned) |
| `0x0806fed9` | `CALL 0x084aadf7` |
| `0x0806fede` | `NATIVE 0x0804cef5` |
| `0x0806fee3` | `FLAG233=1` |
| **`0x0806fee7`** | **`SETVAR var118=28`** (bytes `2d 76 00 1c`) |
| `0x0806feeb` | op 0x0b ×2, op 0x3b |
| `0x0806feef` | `CALL 0x080d01c4` (learning script → sets flag 98, see §A5) |
| `0x0806fef4` | `FLAG234=1` |
| `0x0806fef8` | `CALL 0x080701b8` (3/1 room re-init) |
| `0x0806fefd` | `FLAG233=0` |
| `0x0806ff01` | `CALL 0x084aae46` |
| `0x0806ff06` | `CALL 0x084b1c32` |
| `0x0806ff0b` | `SETVAR var9=28` |
| `0x0806ff0f` | `TEXT ptr 0x0846c67d` ("You learned [word ff]!", shared lesson text) |
| `0x0806ff15` | op 0x19 |
| `0x0806ff18` | `RET?` |

Sole u32 reference to `0x0806fed1` ROM-wide is at `0x0806f9bc` = the
**CALL at `0x0806f9bb`** inside the SEL-7 cutscene below — exactly one
caller. The `0x0804db61` pattern match is a **FALSE POSITIVE** inside the
teach-word data table at `0x0804da66` (same cluster as Sesam-E's
`0x0804db2f` and Snorklie's `0x0804dba5`). Full `SETVAR var118` census
(`chh_a.py`): var118=28 occurs at exactly one real site (`0x0806fee7`).
Neighbouring fragment right after it teaches Koochi-Q (var118=27 at
`0x0806ff2f`, fragment from `~0x0806ff21`).

## A2. The cutscene that calls the lesson

**Cutscene entry `0x0806f946`** (sole ref: SEL-7 menu SWITCH target[0],
u32 at `0x0806f735`). Reached from the 3/1 SEL-7 handler (`0x0806f70a`,
§A3). Full path (`chh_c.py`, `chh_f.py`, `chh_g.py`):

```
0x0806f946: CALL 0x084ad5f5, CALL 0x084ac917, CALL 0x084b605b
            TEXT 0x08479288   ; "What do YOU want? …Uh, wait…this is good
                              ;  timing, because I need to get something off
                              ;  my chest before I explode! You WILL listen, right?"
            CALL 0x0807001e   ; Yep/No menu [7,8] -> SETVAR var105=1 (Yep) / 2 (No)
            SEL=VAR105, SWITCH n=2 -> [0x0806f983 (Yep), 0x0806f970 (No)]
0x0806f970: (No) CALL 0x084b605b, TEXT 0x08479316 ("Oh, really?!? Unbelievable! Pah!")
            -> JMP 0x0806ff91 (end, no lesson; re-triggerable)
0x0806f983: (Yep) CALL 0x084b605b, FLAG691=1
            BR var144>=6 -> 0x0806f9c5        ; <-- THE GATE (see §A4)
            TEXT 0x0847933b   ; "What's up with this…Fun Land place? …Not a
                              ;  single ride is working! …More like Lame Land…"
            TEXT 0x0847942a   ; "Whew… I feel much better! …To [word 1c] that
                              ;  idea now would be admitting defeat, right?♪"
            CALL 0x0806fed1   ; <-- THE LESSON (FLAG98=1)
            JMP 0x0806ff9f (end)
0x0806f9c5: (var144>=6) BRFLAG flag703 sense=1 -> 0x0806f9fb
            FLAG703=1, TEXT 0x08479556 (Digdig It rant), TEXT 0x084796a4
            ("…I'm not gonna [word 1c]. That would be silly!♪")
            -> JMP 0x0806ff9f (end, NO lesson call)
0x0806f9fb: (var144>=6, flag703==1) FLAG703=0, TEXT 0x08479764 (Tic Tack-Q rant),
            TEXT 0x084798ab -> JMP 0x0806ff9f (end, NO lesson call)
```

Note the var144>=6 TEXTs *say* word 28 (`[word 1c]`) but never teach
it — the lesson CALL sits only on the var144<6 fall-through. The
hamster is venting about Fun Land's broken rides; Chukchuk is the word
for venting frustration (the TEXT literally embeds `[word 1c]` = 28).

## A3. The room: Fun Land 3/1 (CONFIRMED)

- Scene-3 array base `0x08466b90` (pointer table `0x08466944` + 3×4).
  3/1 = idx 1 → **entry `0x0806f500`**, roomdata `0x084a66f8`.
- Main loop `0x0806f50a`: OP05 → PLAYERLOOP → OP41 selector→VAR96 →
  walk-on SWITCH n=5 (targets `[0x0806f50a, 0x0806f5e3, 0x0806f5a5,
  0x0806f569, 0x0806f50a]`) → X-press SWITCH n=9 at `0x0806f53e`,
  targets `[0x0806f647, 0x0806f79b, 0x0806f7aa, 0x0806f7b9, 0x0806f676,
  0x0806f66d, 0x0806f70a, 0x0806f775, 0x0806f621]` = SEL 1..9.
  SEL 2 → RELOAD 2 (→ 3/2); SEL 3 → RELOAD 16 (→ 3/16);
  SEL 4 → RELOAD 17 (→ 3/17); **SEL 7 → `0x0806f70a`** (the lesson
  handler); SEL 5/6 → var467 conversation (`0x0806f676`/`0x0806f66d`,
  FLAG692=0/1 selects the 4- vs 5-item word menu — the Stickie
  word-13 slot advances var467; not on the lesson path).
- **SEL-7 handler `0x0806f70a`** (`chh_f.py`): `SETVAR var18=19`,
  `BRFLAG flag691 sense=1 -> 0x0806f74a` (repeat-visit alternate menu,
  targets `[0x0806fa60, 0x0806fa29, 0x0806fad8, 0x0806fa56]` — dialogue
  only, no lesson: `0x0806fa60` branches on FLAG716/var144>=6 to TEXTs
  `0x08479a3b`/`0x08479a6f`; `0x0806fad8` is a plain dialogue fragment),
  else `CALL 0x0807015d`, `CALL 0x084a9eee`, **MENU count=4
  items=[1,2,3,4]** → SWITCH `[0x0806f946, 0x0806fa29, 0x0806fa33,
  0x0806fa56]` — **item 1 (Hamha) → the cutscene (§A2)**.
- **Trigger — PINNED via reclist.** 3/1 RECORDS op (`0x080704b8`,
  coll=`0x0201e2d0`, recl_src=`0x08070680`) points to a pointer table
  `[0x08070650, 0x08070660, <empty>]` whose records are
  **ent 19 sel 7** (two records: shape=1 beh=0x2 off=(8,8); shape=0
  off=(16,16)). Ent 19 is placed by the entry setup at **tile (24,7)**
  (PLACE ops `0x08070450`/`0x08070475`). So: **stand adjacent to the
  hamster at (24,7), face it, press X → SEL-7**.
- Attr map: op 0x07 at `0x0807048b`, LZ77 src `0x082d6cd8` → dst
  `0x0201e2d0`; 4608 bytes = **48 rows × 48 cols**. Tile-B (walk-on)
  cells only: **B2 = col 46, rows 0–35** (east edge → 3/2);
  **B3 = row 46, all cols** (south edge → 3/16);
  **B4 = col 41, rows 29–32** (→ 3/17). No A-cells in the base map —
  SELs 1/5/6/8/9 fire via NPC records/menus whose tiles were not all
  resolved (see §7); only SEL 7 is pinned, and it is the only one the
  lesson needs.
- Entry setup (`0x0807019f`, called from `0x0806f500`):
  `BRFLAG flag234 sense=1 -> RET` (skip clears if a lesson was just
  learned); else **FLAG691=0, SETVAR var467=0, FLAG716=0, SETVAR
  var41=0**. So on a normal first entry FLAG691 is reset to 0 and the
  lesson menu is available. FLAG234 is a transient "just learned"
  flag (set by the learning script `0x080d01c4`/`0x080d01fe`, cleared
  by many room entries, e.g. `0x0807055b` FLAG234=0 in 3/1's code) —
  live check FLAG691 after entering 3/1; if it reads 1, the entry
  clear was skipped (FLAG234==1) and SEL-7 gives the alternate menu.

## A4. The var144 state machine (drives the lesson window)

SETVAR var144 sites ROM-wide (`chh_f.py`): =1 at `0x08079107` (3/10),
`0x0807bcdf` (3/12 entry routine — only if var144==0), `0x0807e173`
(3/13); =2 at `0x08081011`, =3 at `0x08080e4c`, =4 at `0x08081d10`,
=5 at `0x080813cc`, **=6 at `0x080817f3`** — all five in **3/17
(Control Room)** code (3/17 entry `0x08080770`). The =6 fragment
(`0x080817f3`–`0x0808180f`) also sets var147=3, var149=2, var154=3,
**var167=4**, var169=2, **FLAG388=1** — it is the couple-7 award
fragment. **VAR144 RAM = `0x02003A20`.**

| var144 | meaning |
|---|---|
| 0 | never entered 3/10/3/12/3/13 (entry bumps it to 1) |
| 1–5 | Fun Land quest in progress — **Chukchuk window OPEN** |
| **6** | Control Room quest complete / couple-7 awarded — **window CLOSED, permanently** (no writer ever decreases var144) |

**Consequence:** if the save already has couple 7 awarded (FLAG388=1,
byte `0x030021A0` mask `0x10`) or VAR144 reads 6, Chukchuk **cannot**
be learned in this save by any statically known route — the lesson
fragment's only caller bypasses it at var144>=6. Do the Chukchuk
lesson **before** any 3/17 Control Room quest work.

## A5. Flag 98 confirmation

- **Flag = word + 0x46** (Ham_ApplyPendingLearnedWord `0x0803369c`).
  Confirmed by the fragment's own BRFLAG gate (word 28 → flag 98 at
  `0x0806fed1`) and by words.json (id 28, flag 98, byte `0x300217c`,
  mask `0x4`).
- **Flag 98: byte `0x03002170 + (98>>3)` = `0x0300217C`, mask
  `1<<(98&7)` = `1<<2` = `0x04`.** Verified programmatically.
- Learning script `0x080d01c4` (called from the lesson): sets the flag
  via the learn routine; the fragment then shows TEXT `0x0846c67d`
  ("You learned [word ff]!").

---

# PART B — HAMTEAM (word 15, flag 85)

## B1. The lesson fragment (CONFIRMED)

**Fragment entry `0x0807cb2d`.** Full decode (`chh_b.py`):

| Addr | Op |
|---|---|
| `0x0807cb2d` | `BRFLAG flag85 sense=1 -> 0x0807cb6b` (skip if Hamteam already learned) |
| `0x0807cb35` | `CALL 0x084aadf7` |
| `0x0807cb3a` | `SETVAR var41=1` |
| `0x0807cb3e` | `FLAG233=1` |
| **`0x0807cb42`** | **`SETVAR var118=15`** (bytes `2d 76 00 0f`) |
| `0x0807cb46` | op 0x0b ×2, op 0x3b |
| `0x0807cb4a` | `CALL 0x080d01c4` (learning script → sets flag 85) |
| `0x0807cb4f` | `CALL 0x0807b6b6` (3/12 room re-init) |
| `0x0807cb54` | `CALL 0x084aae46` |
| `0x0807cb59` | `SETVAR var9=15` |
| `0x0807cb5d` | `CALL 0x084b1bf8` |
| `0x0807cb62` | `TEXT ptr 0x0846c67d` ("You learned [word ff]!") |
| `0x0807cb68` | op 0x19 |
| `0x0807cb6b` | `RET?` |

Sole u32 reference to `0x0807cb2d` ROM-wide is at `0x0807c9fd` = the
**CALL at `0x0807c9fc`** inside fragment `0x0807c9ca` below — exactly
one caller. The `0x0804dc1b` pattern match is a **FALSE POSITIVE** in
the `0x0804da66` data table. Full `SETVAR var118` census: var118=15
occurs at exactly one real site (`0x0807cb42`). Neighbouring fragment
right after it teaches Minglie (var118=26 at `0x0807cb81`).

## B2. The cutscene that calls the lesson

**Fragment `0x0807c9ca`** (SEL-10 menu item 5 target; `chh_g.py`,
`chh_l.py`):

```
0x0807c9ca: CALL 0x084b00e0, CALL 0x084ac612
            BR var168==0 -> 0x0807c9f7
            BR var168==1 -> 0x0807c9f7        ; <-- lesson iff var168 in {0,1}
            BR var168>=6 -> 0x0807ca86        ; dialogue only (CALL 0x0807d139)
            JMP 0x0807ca7c                    ; var168 2-5: dialogue only (CALL 0x0807d12a)
0x0807c9f7: CALL 0x0807d0d8
              ; TEXT 0x0848153d: "!! Thanks, [Hamtaro]! You really understand
              ;  my worries, don't you? That's it! Listen, I've a great idea.
              ;  Will you [word 0f] with me and lend a paw? It's for my
              ;  younger sister, so…please?!"   ([word 0f] = 15 = Hamteam)
            CALL 0x0807cb2d                    ; <-- THE LESSON (FLAG85=1)
            CALL 0x0807d0e7                    ; TEXT 0x084815fc: "Will you do
                                              ;  a favor for Stan?"
            OP45, MENU count=2 items=[7,8] (Yep/No)
            SWITCH n=2 -> [0x0807ca25 (Yep), 0x0807ca68 (No)]
0x0807ca25: (Yep) CALLs, SETVAR var168=2, SETVAR var149=3, FLAG375=0
            -> JMP 0x0807cab3 (join; TEXT 0x084816a9: "Really?!? …take
            Maxwell's book from him! That'll get him, right?" — the quest:
            steal Maxwell's book)
0x0807ca68: (No) CALL 0x084aec09, CALL 0x084ac612, CALL 0x0807d0f6
            ("Oh, I see… No, no, that's all right. …you can't abandon
            those in need!") -> JMP 0x0807cab3. Word is KEPT (lesson already
            fired); var168 stays 0/1, so re-selecting Gasp-P re-offers Yep.
```

The NPC is **Stan** (the older brother; the quest is for his younger
sister, and the follow-up is stealing Maxwell's book — the Sandy/
Maxwell couple thread). Note the lesson fires **before** the Yep/No
menu, so answering No does not lose the word.

## B3. The room: Fun Land 3/12 (CONFIRMED)

- Scene-3 array base `0x08466b90`. 3/12 = idx 12 → **entry
  `0x0807b590`**, roomdata `0x0807d9d0`.
- Main loop `0x0807b5b8`: OP05 → NATIVE `0x08049835` → PLAYERLOOP →
  OP41 selector→VAR96 → `BR var96==4 -> 0x0807b63f` (exit menu),
  `BR var96==2 -> 0x0807b83a` (award handler), `BR var96==3 ->
  0x0807b827` (lesson handler: op 0x0b, CALL `0x080d01c4`) →
  **SWITCH n=13** at `0x0807b5e7`, targets `[0x0807b888, 0x0807b8b0,
  0x0807b8d8, 0x0807b8f2, 0x0807b90c, 0x0807b944, 0x0807b96a,
  0x0807b9d2, 0x0807ba34, 0x0807ba5e, 0x0807bac4, 0x0807baea,
  0x0807bb10]` = SEL 1..13.
  SEL 1 → RELOAD 11 (→ 3/11, gated FLAG11); SEL 2 → RELOAD 14
  (→ 3/14, gated FLAG10); SEL 3/4 → flag-gated exits/menu;
  SEL 5 → flag6-gated (→ `0x0807b91e`); SEL 6 → 4-item menu
  (`0x0807b944`); **SEL 10 → `0x0807ba5e`** (the lesson
  handler).
- **SEL-10 handler `0x0807ba5e`** (`chh_f.py`): `BR var167>=5 ->
  0x0807ba9a` (4-item menu `[1,2,3,4]`, targets `[0x0807c05b,
  0x0807c51a, 0x0807c724, 0x0807c8c5]` — no lesson route); else
  `SETVAR var18=19`, `CALL 0x084a9eee`, **MENU count=6 items=[1, 2,
  3, 4, 72, 0]** items@`0x0807d99a` pred@`0x0807d9a8` (preds
  `[0x1a00×4, 0x3e8e, 0x5e8e]` — slot 5 = **Gasp-P (word 72)** iff
  FLAG142 set, else slot 6 = blank word 0) → SWITCH n=6 targets
  `[0x0807c05b, 0x0807c51a, 0x0807c724, 0x0807c8c5, 0x0807c9ca,
  0x0807ca90]` — **slot 5 (Gasp-P) → `0x0807c9ca` (§B2)**; slot 6
  (blank) → `0x0807ca90` (CALL `0x0805ec0c`, main loop). Slot-vs-
  displayed index caveat applies as in the Love Shot trace (§7).
- **Trigger — SEL-10 NPC NOT pinned (see §7).** 3/12's RECORDS op
  (`0x0807b7d1`, coll=`0x0201e2d0`, recl_src=`0x080e2820`) resolves
  to a pointer table `[0x080e2800, 0x080e2810]` whose only records are
  **ent 37 sel 13** (ent 37 placed at (5,19)) plus a sel-0 blocking
  rect. The SEL-10 NPC is therefore **not** in the reclist — its
  trigger (which NPC/tile to X) must be pinned live with pos_overlay
  (stand by each NPC, X, watch pc → `0x0807ba5e`). Candidates from
  the fragment PLACE ops: ent 16 at (21,10)/(15,17)/(26,22); ent 19
  at (21,13)/(15,19)/(20,17)/(10,17)/(6,10); ent 22 at
  (21,10)/(26,10)/(20,17)/(11,10); ent 25 at (21,10)/(26,10).
  The handler sets var18=19, suggesting the NPC is ent 19.
- Attr map: installed by routine `0x0807d90e` (called from entry
  setup and from the fragment join `0x0807cad1`): `BR var167>=5 ->
  0x0807d936` (blob `0x082fdaf8`) else blob `0x082fd824` (op 0x07 at
  `0x0807d918`); both 3456 bytes = **36 rows × 48 cols**, same SELs:
  **A1 = col 2, rows 14–30** (west edge → 3/11); **A2 = col 36,
  rows 14–30** (east edge → 3/14); A3 = (13,2); A4 = (13,36).
  No A-cells for SELs 5–13 — those are NPC/menu SELs.
- Entry setup (`0x0807b590`): CALL `0x0807b671` (var167==0 → =1);
  CALL `0x0807b6ba` (attr/misc setup); CALL `0x0807bb36` (var40==13
  → =12; spawn coords var34=128, var35=104, var36=168, var37=104);
  CALL `0x0807bc09` (var167==1 → `0x0807bc14` cutscene setup);
  CALL `0x0807bce4` (var167==5 → `0x0807bcef` cutscene setup);
  `BR wordvar14==20 -> 0x080dc4a1`; CALL `0x080713b6` (var58/var147/
  FLAG95 gates). The var167=2 writer (`0x0807bcbe`) sits in the
  entry routine at `0x0807bcb0` (also sets var169=1 and var144=1 if
  var144==0), so first entry leaves var167 at 1–2.

## B4. The var167 / var168 state machines (drive the lesson window)

**var167** — SETVAR sites (`chh_f.py`/`chh_l.py`): =1 at `0x0807b680`
(3/12 entry, if 0); =2 at `0x0807bcbe` (3/12 entry routine); =3 at
`0x08070f9d` (3/2, with var143=2); =4 at `0x08081803` (3/17, the
couple-7 award fragment — same fragment that sets var144=6);
=5 at `0x08078214` (3/9, with var149=7); =6 at `0x0807be4d` (3/12,
with FLAG700=1, FLAG701=1). **VAR167 RAM = `0x02003A37`.**

| var167 | meaning | Hamteam window |
|---|---|---|
| 0–2 | fresh / early 3/12 | OPEN (SEL-10 gives the 6-item menu) |
| 3 | 3/2 stage done | OPEN |
| 4 | couple-7 awarded (3/17) | OPEN (still <5) |
| **5** | 3/9 stage done | **CLOSED** (SEL-10 gives the 4-item menu) |
| 6 | 3/12 late stage | CLOSED |

**var168** — SETVAR sites: =1 at `0x0807c09d` (3/12 fragment
`0x0807c05b`, fall-through when var168==0 — the menu-item-1 Hamha
path); =2 at `0x0807ca57` (post-lesson Yep); =3 at `0x08078025`,
=5 at `0x080780fb`, =8 at `0x08078184` (all 3/9 code); =4 at
`0x0807c168`, =6 at `0x0807c20e` (with the 8-item menu
`[1,2,3,4,62,48,19,0]`), =7 at `0x0807c34f`, =9 at `0x0807c416`
(all 3/12 code). **VAR168 RAM = `0x02003A38`.**
The `0x0807c05b` fragment (SEL-7 menu item 1 when var167>=4, and
SEL-10 menu item 1 when var167>=5) is the var168 chain driver:
`SEL=VAR168, SWITCH n=9` → per-stage dialogue subroutines, with
Yep/No menus at stages 3, 5, 8. Stage 1 (`0x0807c0a6`, CALL
`0x0807cd9f`: "C'mon, sis! Cheer up!…") is dialogue only and does
**not** advance var168 — so at var168==1 the window stays open
until the player either says Gasp-P (lesson) or advances the chain
elsewhere. **The window is var168 ∈ {0,1}**; at var168 2–5 the
Gasp-P fragment plays dialogue only (`0x0807ca7c`); at var168>=6
likewise (`0x0807ca86`).

**The SEL-7 route never teaches Hamteam.** At var167>=4, SEL-7's
menu item 5 → `0x0807c8ed` → `SEL=VAR167, SWITCH n=6` → var167==4
→ `0x0807c940` (FLAG694 Tea Cups dialogue); var167==5/6 →
`0x0807c97b` (dialogue chain → join `0x0807cac7`); var167==1 →
`0x0807c914` (skip); var167==2/3 → `0x0807c919` (var171=2 dialogue).
No path from `0x0807c8ed` reaches the lesson CALL.

## B5. Flag 85 confirmation

- **Flag = word + 0x46.** Confirmed by the fragment's own BRFLAG
  gate (word 15 → flag 85 at `0x0807cb2d`) and by words.json (id 15,
  flag 85, byte `0x300217a`, mask `0x20`).
- **Flag 85: byte `0x03002170 + (85>>3)` = `0x0300217A`, mask
  `1<<(85&7)` = `1<<5` = `0x20`.** Verified programmatically.

---

# PART C — GASP-P PREREQUISITE (word 72, flag 142)

Hamteam's trigger menu slot 5 is Gasp-P, shown iff FLAG142=1
(pred `0x3e8e`). If Gasp-P is unlearned in this save, Hamteam
cannot be triggered until it is learned. Its lesson fragment is
**confirmed real** (lead only — caller NOT traced here):
fragment entry `0x0808d580` (`BRFLAG flag142 sense=1 ->
0x0808d5c5`), **SETVAR var118=72 at `0x0808d595`**, `CALL
0x080d01c4` at `0x0808d5a4`, TEXT `0x0846c67d` — in Sandy Bay 4/5
code (4/5 entry `0x0808c7f0`, 4/6 entry `0x0808de04`). Flag 142:
byte `0x03002181` mask `0x40` (words.json agrees). A follow-up
trace of its caller (u32 refs to `0x0808d580`) is needed if live
reads show FLAG142=0.

---

# PART D — FUN LAND ROOM GRAPH (RELOAD census, scene 3)

| room | RELOAD → | LOAD → |
|---|---|---|
| 3/0 (router) | dest menu → 2, 3, 6, 9, 11, 14 | 0 |
| 3/1 | 2, 16, 17 | 3, 9, 10 |
| 3/2 | 1, 3, 7 | 3, 10 |
| 3/3 | 2, 4, 5, 6 | 3, 10 |
| 3/7 | 2, 8 | 3, 10 |
| 3/8 | 7, 9 | 3, 10 |
| 3/9 | 8, 10, 11, 12 | 3, 10 |
| 3/11 | 9, 12 | 3, 10 |
| 3/12 | 11, 13, 14 | 3, 10 |
| 3/13 | 12 | — |
| 3/14 | 12, 15, 16, 18 | 3, 10 |
| 3/16 | 1, 14 | 3, 10 |
| 3/17 | 1 | 3, 10 |

Transit SELs pinned at the handler level (main-loop SWITCH targets +
RELOAD sites; exact exit *tiles* need live overlay pinning):
- 3/2: SEL 4 → 3/1 (`0x08070ae5` → RELOAD 1 at `0x08070af2`);
  SEL 3 → 3/7; SEL 2 → 3/3.
- 3/7: SEL 2 → 3/8 (`0x08075e67` → RELOAD 8); SEL 1 → 3/2.
- 3/8: SEL 3 → 3/9 (`0x080770a0` → RELOAD 9); SEL 2 → 3/7.
- 3/9: SEL 3 → 3/11 (`0x08077c3f` → RELOAD 11 at `0x08077c65`);
  SEL 2 → 3/8; SEL 1 → 3/10. **3/9 → 3/12 direct is NOT a plain
  exit** — its only RELOAD-12 site (`0x08077b9e`) is reached from
  the var167=5 quest tail (ref at `0x0807823d`), which CLOSES the
  Hamteam window. Do not use it.
- 3/11: SEL 3 → 3/12 (`0x08079db1` → RELOAD 12 at `0x08079dca`);
  SEL 2 → 3/9.
- 3/1: SEL 2 → 3/2; SEL 3 → 3/16; SEL 4 → 3/17.
- 3/12: SEL 1 → 3/11 (needs FLAG11); SEL 2 → 3/14 (needs FLAG10).
- 3/14 → 3/12 is flag11-gated (handler chain `0x0807df71` →
  `0x0807df83` → RELOAD 12 at `0x0807df9e`); exact SEL unpinned.
- 3/16 → 3/14 / 3/1 exit SELs unpinned (RELOAD 14 at `0x0808006d`,
  RELOAD 1 at `0x0808007c`, adjacent handlers).

Fun Land entry (3/0, `0x0806f29c`): if VAR15>=1 or FLAG2==0 → VAR15
routing (`0x0806f303`, SWITCH n=22 over VAR15); else a **6-item
destination menu items=[144..149]** → SWITCH targets `[RELOAD 3,
RELOAD 2, RELOAD 9, RELOAD 6, RELOAD 14, RELOAD 11]` in slot order —
i.e. slot 2 → 3/2, slot 3 → 3/9, slot 6 → 3/11, slot 5 → 3/14
(slot-index reading; same caveat as the Love Shot trace §7).
FLAG2 (byte `0x03002170` mask `0x04`) gates the menu.

## Route from Spat Tower 7/1 (live-execution checklist)

Current state: game in 7/1 free roam (checkpoint
`spat-71-entrance-2026-11-07.State`, md5 92746f95). Chukchuk and
Hamteam learned status unknown; Gasp-P status unknown.

**Pre-flight RAM reads** (before leaving 7/1 — if a word is already
known, skip its lesson; if a gate var is already past its window,
STOP and report, do not travel):
- FLAG98 (`0x0300217C`/0x04), FLAG85 (`0x0300217A`/0x20),
  FLAG142 (`0x03002181`/0x40) — the three words.
- **VAR144 (`0x02003A20`) — must be < 6** for Chukchuk.
- **VAR167 (`0x02003A37`) — must be < 5** for Hamteam.
- **VAR168 (`0x02003A38`) — must be 0 or 1** for Hamteam.
- FLAG11 (`0x03002171`/0x08), FLAG10 (`0x03002171`/0x04) — 3/12
  exit gates (expected 1; all areas unlocked). FLAG2
  (`0x03002170`/0x04) — Fun Land menu gate.

1. **7/1 → world map.** SEL=1 → LOAD scene 10 (known).
2. **World map → Fun Land.** Cursor 3 (Fun Land, area flag 66).
   ~2.0s A-press. 3/0 destination menu opens (if FLAG2=1).
3. **3/0 menu → slot 2 → 3/2** (Fun Land entrance).
4. **3/2 → 3/1.** SEL-4 exit (handler `0x08070ae5` → RELOAD 1).
   Confirm entry to 3/1. Save a checkpoint (`funland-31-entry`).
5. **3/1: Chukchuk.** On entry verify FLAG691=0 (byte `0x030021C6`
   mask `0x08`; entry clears it when FLAG234==0). Walk to ent 19
   at **tile (24,7)**, face it, press X → SEL-7 handler → 4-item
   word menu → **item 1 (Hamha)** → venting cutscene → Yep/No menu
   → **Yep (var105=1)** → FLAG691=1 → (var144<6) TEXTs →
   **FLAG98 flips to 1** (`0x0300217C` mask `0x04`, at
   `0x0806fed1`/`0x0806fee7`). Confirm: FLAG98=1. Save a checkpoint
   (`funland-31-chukchuk`).
   - If a 4-item menu opens but item 1 leads to the alternate
     cutscene (`0x0806f74a`, pc → `0x0806fa60` etc.), FLAG691 was 1
     on entry — re-check FLAG234/FLAG691 live and report.
   - If the cutscene plays the Digdig It / Tic Tack-Q rants instead
     of the Lame Land rant, var144>=6 — the window is closed; STOP
     and report (do not proceed to 3/17).
6. **3/1 → 3/2.** SEL-2 exit (east edge, col 46) → RELOAD 2.
7. **3/2 → 3/7.** SEL-3 exit → RELOAD 7.
8. **3/7 → 3/8.** SEL-2 exit → RELOAD 8.
9. **3/8 → 3/9.** SEL-3 exit → RELOAD 9.
10. **3/9 → 3/11.** SEL-3 exit → RELOAD 11. (Do NOT use the
    3/9 → 3/12 direct transition — it is the var167=5 quest tail.)
11. **3/11 → 3/12.** SEL-3 exit → RELOAD 12. Save a checkpoint
    (`funland-312-entry`, var167/var168 as read).
12. **3/12: Hamteam.** Find the SEL-10 NPC live (pos_overlay; the
    handler sets var18=19, so ent 19 is the prime candidate —
    fragment PLACE positions for ent 19: (21,13), (15,19), (20,17),
    (10,17), (6,10)). Face it, press X → expect pc
    `0x0807ba5e` → **6-item menu [1,2,3,4,72,0]** → **item 5
    (Gasp-P)** → pc `0x0807c9ca` → (var168 0/1) dialogue
    (`0x0807d0d8`, "[word 0f] with me") → **FLAG85 flips to 1**
    (`0x0300217A` mask `0x20`, at `0x0807cb2d`/`0x0807cb42`) →
    "Will you do a favor for Stan?" → Yep/No → **Yep** →
    var168=2, var149=3, FLAG375=0. Confirm: FLAG85=1, VAR168=2.
    Save a checkpoint (`funland-312-hamteam`) and update
    current_state.txt.
    - If a 4-item menu opens instead of the 6-item menu, var167>=5
      — the window is closed; STOP and report.
    - If the 6-item menu opens but slot 5 is blank, Gasp-P is
      unlearned (FLAG142=0) — STOP; trace the Gasp-P caller
      (fragment `0x0808d580`, Sandy 4/5) first.
    - If Gasp-P is selected but only dialogue plays (pc →
      `0x0807ca7c`/`0x0807ca86`), var168>=2 — the window is closed;
      STOP and report.
    - Answering No to the favor keeps the word (lesson already
      fired) and re-offers Yep on re-trigger; it is not a lockout.
13. **Return to 7/1** for the Love Shot detour: 3/12 exit menu
    (walk-on var96==4 handler `0x0807b63f` → exit menu) → LOAD 10
    world map (exact menu slot to confirm live; LOAD 10 exists in
    3/12's code) → cursor 7 → 7/1. (Alternative: 3/12 SEL-1 → 3/11
    → SEL-2 → 3/9 → … → 3/2 → world map via the 3/0 router.)

### Live input notes (from AGENTS.md, 2026-11-07)

- Emulator runs ~1fps after restarts (Lua frameadvance + throttling):
  button presses need LONG holds (3.0s for A to open/select; 0.5s
  for a single menu step, borderline). Verify every input with a
  screenshot/pc read.
- BizHawk hotkeys were unbound 2026-11-07. If input timing goes
  weird or spurious "Saved state" messages appear, re-check
  config.ini HotkeyBindings.
- Console interaction PAUSES the emulator (press Pause once to
  resume) and often BOUNCES the game to another scene — reload the
  checkpoint via the File menu after.
- The Lua Console overlapping the game window hides the right-side
  menu — move it away (xdotool windowmove) before reading a menu.

## OPEN items (with the live probe that would settle each)

1. **var144 / var167 / var168 live values in this save.** All three
   windows are closable by ordinary quest progress and none is
   recoverable statically. Probe: read VAR144 (`0x02003A20`),
   VAR167 (`0x02003A37`), VAR168 (`0x02003A38`) in 7/1 before
   travelling. If var144>=6, Chukchuk is unlearnable in this save;
   if var167>=5 or var168>=2, Hamteam is unlearnable in this save.
   (Note: var168==1 is still open; var167==4 is still open.)
2. **Gasp-P learned status + its caller.** FLAG142 live read
   settles the status. If 0, trace the caller of fragment
   `0x0808d580` (u32 refs; Sandy Bay 4/5) before attempting Hamteam.
3. **SEL-10 NPC identity in 3/12.** Not in the reclist (only ent 37
   sel 13 is recorded). Probe: in 3/12 free roam, walk to each NPC
   (prime candidate ent 19), press X, watch pc → `0x0807ba5e`
   and the 6-item menu; record the tile/NPC that produces SEL-10.
4. **3/12 exit-menu → world map slot.** LOAD 10 exists in 3/12's
   code; the var96==4 handler (`0x0807b63f` → CALL `0x0806f3b1` →
   SWITCH n=4) opens the exit menu. Probe: trigger it and note
   which slot loads the world map.
5. **Transit exit tiles (3/2 SEL-4, 3/7 SEL-2, 3/8 SEL-3, 3/9
   SEL-3, 3/11 SEL-3, 3/1 SEL-2).** SEL numbers and RELOAD targets
   are pinned; the tile coordinates are not. Probe: in each room,
   walk the edges and watch the overlay SEL read; the exit tiles
   are the ones whose SEL matches the room's SWITCH target for
   that RELOAD.
6. **Menu SWITCH index: slot vs displayed position.** Same caveat
   as the Love Shot trace: the slot-index reading rests on the
   word-0 slots having their own targets (`0x0807ca90` for the
   Gasp-P menu; `0x080530d7` for the Boss menu). Live check: on
   confirming Gasp-P, watch pc → `0x0807c9ca`; if pc goes to
   `0x0807ca90` instead, the index is displayed-based and this
   trace's slot mapping must be revisited. Same for the 3/0
   destination menu (slot 2 → 3/2, slot 6 → 3/11).
7. **FLAG691 / FLAG234 state on 3/1 entry.** FLAG691 is cleared on
   entry only when FLAG234==0. Probe: read FLAG691
   (`0x030021C6`/0x08) and FLAG234 (`0x0300218D`/0x04) on 3/1
   entry; if FLAG691=1, SEL-7 gives the alternate menu and the
   lesson is unreachable until FLAG691 clears.
8. **3/14 → 3/12 and 3/16 → 3/14 exit SELs** (alternate route
   3/1 → 3/16 → 3/14 → 3/12). Flag gates are known (3/14→3/12
   needs FLAG11; 3/14→3/16 needs FLAG13; 3/14→3/18 needs FLAG10)
   but the SEL numbers are not pinned. Only needed if the primary
   3/9 → 3/11 route is unavailable.
9. **3/1 SEL-5/6 (var467) conversation and SEL-1/8/9 handlers.**
   Not on the lesson path; their tile/NPC triggers were not
   resolved (only SEL-7 is pinned via the reclist). Relevant only
   if the var467 quest turns out to gate something else in 3/1.

## What this does NOT do

- This trace does **not** propose flag injection as a substitute for
  learning either word. Both words are learned in-game via the
  chains above, provided the windows are still open.
- The `0x0804db61` (Chukchuk) and `0x0804dc1b` (Hamteam) pattern
  matches are data-table false positives, not lesson sites. There
  is exactly one real SETVAR var118 site per word ROM-wide.
- Gasp-P's caller is **not** traced here — only its lesson fragment
  (`0x0808d580`, Sandy 4/5) is confirmed as a lead.
- No live verification was done: the windows (var144/var167/var168)
  and the learned flags (FLAG98/85/142) were never read in the
  save. The pre-flight reads in §D are mandatory before travelling.
- If a window is already closed, this trace offers no recovery:
  var144 never decreases, and no second caller exists for either
  lesson fragment. That outcome, if observed live, is a project
  decision (restart / new lineage / AP logic change), not a trace
  gap.

## Probe files

All in `~/workspace/hamtaro/`. Each is a standalone hamtools probe
(`from g11_lib import *` or `from g10_common import *`); run with
`python3 <probe>.py`.

| probe | what it established |
|---|---|
| `chh_a.py` | Raw SETVAR var118=28/15 search (2 hits each: 1 real + 1 table false positive); full var118 census; BRFLAG flag98/85 readers; flag-byte arithmetic |
| `chh_b.py` | Full linear decodes of both lesson fragments; sole u32 refs (Chukchuk `0x0806f9bc`, Hamteam `0x0807c9fd`); skip targets; neighbour var118=27/26 fragments |
| `chh_c.py` | Scene pointer table (`0x08466944`) + subscene entries; caller CALL decodes; walk-backs |
| `chh_d.py` | Corrected scene-array layout (pointer table, 16-byte subscene stride); room mapping (3/1, 3/12); Chukchuk/Hamteam caller regions; JMP targets after the lesson CALLs |
| `chh_e.py` | 3/1 + 3/12 main loops; cutscene walk-backs; Chukchuk TEXT raw decodes |
| `chh_f.py` | 3/1 + 3/12 SWITCH targets; Chukchuk cutscene forward decode; var144/105/167/168/171/482/469/467 censuses; fragment-start refs |
| `chh_g.py` | Shared routines (`0x080700b5`, `0x084a9eee`, `0x0807001e`); FLAG692 menus; var144>=6 branch (`0x0806f9c5`/`0x0806f9fb`); FLAG691/692/694 censuses; Hamteam post-lesson targets; SEL-10 menu preds; 3/12 entry setup |
| `chh_h.py` | FLAG692 menus (5-item incl. Stickie); var144>=6 + flag703 TEXTs; n=7 SWITCH targets; Hamteam var168 branches; var167=6 context; 3/1 + 3/12 entry routines |
| `chh_i.py` | op 0x06/0x07/0x35/0x20 in both rooms; scene-3 RELOAD census; hamtext TEXT decodes |
| `chh_j.py` | 3/1 setup sequence; attr inventories (4 blobs 3/1, 2 blobs 3/12); reclist parses (3/1 ent 19 sel 7; 3/12 ent 37 sel 13); SEL-7 alternate menu; var144=1 writer; var168 SWITCH targets (partial — crashed on missing `linear` import, rerun in `chh_k.py`) |
| `chh_k.py` | Reclist pointer tables (proper parse); 3/12 attr install routine `0x0807d90e` + refs; 3/12 exit handlers; var168 SWITCH targets; 3/2 + 3/9 main loops |
| `chh_l.py` | FLAG234 census (writers/readers); var167 chain contexts; Hamteam dialogue subroutines + hamtext decodes; transit RELOAD pinning (3/2, 3/7, 3/8, 3/9) |
| `chh_m.py` | 3/7 + 3/8 main loops; transit refs; Yep/No No-branch (var105=2); RAM address verification; 3/12 entry NPC search (no entry PLACE ops) |
| `chh_n.py` | Transit SELs for 3/9, 3/11, 3/16 (3/14 SWITCH not found by helper — see `chh_p.py`) |
| `chh_o.py` | 3/16 SEL-2 handler (award, not exit — heuristic correction); 3/14 entry/main loop start; 3/14 RELOAD sites |
| `chh_p.py` | 3/14 exit-handler cluster (flag-gated RELOADs 15/16/12/18); 3/16 RELOAD 14/1 fragment |
| (inline) | 3/0 destination menu decode (items [144..149] → RELOADs 3/2/9/6/14/11); Gasp-P fragment verification (`0x0808d580`, SETVAR var118=72 at `0x0808d595`) |

## Key addresses (consolidated)

| address | meaning |
|---|---|
| `0x0806fed1` | **Chukchuk lesson fragment** (BRFLAG flag98 skip) |
| `0x0806fee7` | SETVAR var118=28 |
| `0x0806f946` | Chukchuk cutscene entry (SEL-7 menu item 1) |
| `0x0806f983` | Yep branch (FLAG691=1, var144 gate) |
| `0x0806f9c5` / `0x0806f9fb` | var144>=6 alternate TEXTs (no lesson) |
| `0x0806f500` | **3/1 (Fun Land) entry** |
| `0x0806f70a` | 3/1 SEL-7 handler |
| `0x08070650` / `0x08070660` | 3/1 reclist: ent 19 sel 7 |
| `0x082d6cd8` | 3/1 attr map (48×48; B2/B3/B4 exits) |
| `0x0807cb2d` | **Hamteam lesson fragment** (BRFLAG flag85 skip) |
| `0x0807cb42` | SETVAR var118=15 |
| `0x0807c9ca` | Hamteam Gasp-P fragment (var168 branches) |
| `0x0807c9f7` | Hamteam pre-lesson dialogue + lesson CALL |
| `0x0807ca25` / `0x0807ca68` | Post-lesson Yep (var168=2) / No |
| `0x0807b590` | **3/12 (Fun Land) entry** |
| `0x0807ba5e` | 3/12 SEL-10 handler |
| `0x0807c05b` | var168 chain driver fragment |
| `0x082fd824` / `0x082fdaf8` | 3/12 attr maps (var167<5 / >=5) |
| `0x0808d580` | Gasp-P lesson fragment (Sandy 4/5; caller untraced) |
| `0x0808d595` | SETVAR var118=72 (Gasp-P) |
| `0x0806f29c` | 3/0 Fun Land destination menu |
| `0x0300217C` / 0x04 | FLAG98 (Chukchuk) byte/mask |
| `0x0300217A` / 0x20 | FLAG85 (Hamteam) byte/mask |
| `0x03002181` / 0x40 | FLAG142 (Gasp-P) byte/mask |
| `0x02003A20` | VAR144 RAM (must be < 6) |
| `0x02003A37` | VAR167 RAM (must be < 5) |
| `0x02003A38` | VAR168 RAM (must be 0 or 1) |
