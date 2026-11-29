# FLAG408 prerequisites — static trace report

**Date:** 2026-11-05. **Scope:** static ROM analysis only (hamtools event walker + Capstone
Thumb), no emulator. Follow-up to `flag169_2item_report.md` (read it first for the FLAG169 chain).
**Live state at trace time:** scene 4/7 free roam, VAR130=4, VAR136=3, VAR131=1,
FLAG408=0, FLAG180=0, FLAG712=0, FLAG713=0, FLAG290=0, FLAG291=0 (all confirmed live / RAM log).
Hamtaro at (32,19) in 4/7. 4/7 attr map at `/tmp/attr_47.txt`.

## Answer in one paragraph

**FLAG712/713 are not a prerequisite the player must arrange, and triggering the FLAG408
handler cannot soft-lock on them.** The FLAG408 handler at `0x0809005c` itself starts the two
NPC-placement routines as background scripts (op 0x26: slot 1 → `0x08090505`, which sets
FLAG712=1; slot 2 → `0x08090522`, which sets FLAG713=1) and only then polls FLAG712/713, so
the poll succeeds once those background routines finish. FLAG712/713 are 0 in free roam because
nothing has started those background routines yet — that is the normal state, not a blocker.
The route to the handler is: **case 8 (ACTION sel-8 tile) in 4/7 → word menu, item 2 → sets
FLAG291=1 → re-trigger case 8 → 11/10-item menu, item 9 → FLAG408 handler → FLAG180=1,
FLAG408=1.** The FLAG408 gate for VAR130=5 is absolute (sole VAR130=5 writer, four callers, all
FLAG408-gated; no other FLAG408 writer is reachable in the current scenes).

---

## Correction to the flag169 report (and to prior annots)

**Op 0x41 is NOT "selector → VAR". It is `VAR[idx] = byte at [ptr]`.** The s42_common annot
was wrong. Evidence: the operand layout is opcode + u8 + u16 VAR index + u32 pointer, and a
whole-ROM census of op 0x41 shows it reads from many different pointers (most commonly
`0x03002c40`, the per-frame input subtype, x118; the tile selector at `0x03001fac` only x7).
Both the 4/1 and 4/7 main loops use `VAR[96] = byte at 0x03002c40` — i.e. **VAR96 is the input
subtype** (0 none, 1 B, 2 Select/L, 3 Start/R), not the tile selector. The tile selector stays
in the script interpreter's selector register (set by op 0x21, the interaction loop), and the
case SWITCHes dispatch on that register, 1-based. This correction does not change any of the
flag169 report's conclusions about VAR130/FLAG169 — those rest on the SWITCH targets and the
VAR/FLAG writes, which are unaffected — but it does change the reading of the 4/7 main-loop
dispatch (see Q2), and it is the reason the flag169 report's "FLAG712/713 poll" worry was
misplaced: the poll is preceded by the op 0x26 background starts, which the old annot did not
decode (op 0x26 has no annot in s42_common).

---

## Q1 — When and how are FLAG712 and FLAG713 set?

### Writer census (op 0x46 is the sole flag-write op; clear on 0, set otherwise)

| Flag | =1 writes | =0 writes |
|---|---|---|
| FLAG712 | `0x08082578` (3.17), `0x0809051d` (4/7 NPC routine), `0x080aff23` (5.33) | `0x08082541` (3.17), `0x08090505` (4/7 NPC routine), `0x080af3fc` (5.32), `0x080aff17` (5.33), `0x080b076e` (5.33) |
| FLAG713 | `0x08082595` (3.17), `0x08090568` (4/7 NPC routine), `0x080a18e4` (5.13) | `0x0808257d` (3.17), `0x08090522` (4/7 NPC routine), `0x080a18fb` (5.13) |
| FLAG408 | `0x080900a6` (4/7 handler), `0x08099464` (4.15) | — (never cleared anywhere) |
| FLAG180 | `0x080900a2` (4/7 handler), `0x08099460` (4.15) | `0x08087ba9` (the VAR130=5 routine itself) |

Scene labels are from the scene-table roots (nearest root at or below the address).

### FLAG712/713 are generic "NPC placed" scratch flags, reused across scenes

They are written in scenes 3.17, 4.7, 5.13, 5.32, 5.33 — always in the same pattern: a
routine clears the flag, places NPCs (CALLs to placement natives), then sets the flag. They
are **not story flags**; they mean "the NPC-placement routine for this scene has run". That is
why the 4/7 copies are 0 in free roam: the 4/7 placement routine has not run in this session.

### The 4/7 NPC routine (`0x08090505` / `0x08090522`) — how it is entered

It has **zero CALL/JUMP/SWITCH referrers**, which is why the flag169 trace could not find its
caller. It is entered via **op 0x26 (background script / context start)**, which the
referrer scan does not cover. The only op 0x26 sites that target it are inside the FLAG408
handler itself:

```
0x0809005c: op 0x26 slot=1 entry=0x08090505   # start bg script: NPC routine A
0x08090062: op 0x26 slot=2 entry=0x08090522   # start bg script: NPC routine B
```

- Routine A (`0x08090505`): `FLAG[712]=0`, places NPC (WORDVAR[34]=48, [35]=184, CALLs),
  `FLAG[712]=1` at `0x0809051d`, op 0x27 (terminator). Runs to completion, then ends.
- Routine B (`0x08090522`): `FLAG[713]=0`, NATIVE `0x08049649`, position branches, places NPC,
  `FLAG[713]=1` at `0x08090568`, op 0x27 (terminator). Runs to completion, then ends.

### The 4/7 entry script does NOT start the NPC routine

The 4/7 entry code (`0x0809045f`–`0x08090504`) places entities directly (PLACE ent 10/13, CALLs
to `0x084abdb9`/`0x084aa082`/`0x084abe51`/`0x084abceb`/`0x084ac06a`/`0x080902f4`/`0x084aa2e7`/
`0x084ac073`) and ends with op 0x1f (return) at `0x08090504`. It contains no CALL to
`0x08090505` and no op 0x26 targeting it. So merely entering 4/7 never sets FLAG712/713.

### Why FLAG712/713 have never been 1 in this playthrough

The RAM-log scan (1913 full rows) shows FLAG712/713/408/290/291 have **never** been 1. That is
expected: the only 4/7 code that starts the NPC background routines is the FLAG408 handler
(`0x0809005c`), and the player has never triggered it (the player only ever used the 4/7 AUTO
transition tiles sel-1/sel-2, never an ACTION tile that opens case 8's menu). There is no
earlier step that sets them; they are set on demand by the handler that needs them.

### The FLAG408 handler, full (`0x0809005c`–`0x08090150`)

```
0x0809005c: op 0x26 slot=1 entry=0x08090505   # start bg NPC routine A (sets FLAG712)
0x08090062: op 0x26 slot=2 entry=0x08090522   # start bg NPC routine B (sets FLAG713)
0x08090068: op 0x05
0x08090069: FLAG[712]==0 -> 0x08090068        # poll until FLAG712==1
0x08090071: FLAG[713]==0 -> 0x08090068        # poll until FLAG713==1
0x08090079: op 0x3d
0x0809007a: CALL 0x084b0200
0x0809007f: CALL 0x084ac58d
0x08090084: FLAG[408]==1 -> 0x0809012c        # already set: alternate TEXT
0x0809008c: CALL 0x084b60fb
0x08090091: TEXT 0x0848ba82                    # "pineapple diet" / pelt dialogue
0x08090097: FLAG[408]==1 -> 0x0809012c
0x0809009f: op 0x19
0x080900a2: FLAG[180]=1
0x080900a6: FLAG[408]=1
0x080900aa: op 0x3b
0x080900ad: BLOBWRITE len=44736 src=0x77a00823 dst=0x600601
0x080900bc: op 0x06
0x080900c5: op 0x10
0x080900cb: PLACE ent=8 tile=(0,0)
... TEXT 0x0846c644 ("You got/found" template), TEXT 0x0848bb1d (pelt dialogue)
0x08090127: JUMP 0x808f4fa (main loop)
0x0809012c: (FLAG408 already set) CALL, TEXT 0x0848bb6b, JUMP loop
```

**No soft-lock risk from FLAG712/713==0 in free roam.** The handler starts the two background
routines before polling, and both routines terminate after setting their flag, so the poll
must succeed. (The only way this could hang is if a background context slot were already
occupied by a stuck script; slots 1/2 are the NPC-placement slots and are free in 4/7 free
roam. This is the game's own code path, used in natural play.)

TEXT identifiers (raw bytes decode to readable English with control codes):
- `0x0848ba82` (the FLAG408 TEXT): "…haa… don't you think… Well, of course you do…
  pelt to… your senses… think my pineapple diet is working…" — distinctive "pineapple diet".
- `0x0848bb6b` (FLAG408-already-set variant): same "pineapple diet" opening, continues
  "…Yes… Very… Gaze and be amazed… They…".
- `0x0846c644`: "You got… You got… You found… You got…" (item-get template, after FLAG408 sets).

---

## Q2 — Which selector value(s) in 4/7 route to the FLAG408 handler?

### The 4/7 main loop and top-level dispatch (corrected for op 0x41)

```
0x0808f4fc: op 0x41 VAR[96] = byte at 0x03002c40   # VAR96 = INPUT SUBTYPE (not tile sel)
0x0808f504: VAR[96] == 0 -> 0x808f529              # no B/Select/Start pressed -> tile dispatch
0x0808f50e: op 0x28 selector = byte at 0x03002c40  # a button was pressed -> dispatch on it
0x0808f513: SWITCH n=5 [0x808f4fa, 0x808f956, 0x808f93c, 0x808f55c, 0x808f4fa]
0x0808f529: SWITCH n=11 [0x808f9bc, 0x808f9d2, 0x808f9e8, 0x808f996, 0x808fa59,
                          0x808fa9f, 0x808fb5c, 0x808fba9, 0x80901ab, 0x80901db, 0x808f9fe]
```

The n=11 SWITCH dispatches 1-based on the **tile selector** (still in the selector register
from op 0x21). Selector N → targets[N-1]. The case handlers are:

| Selector | Handler | Effect |
|---|---|---|
| 1 | `0x0808f9bc` | CALL, RELOAD 3 (south → 4/3) |
| 2 | `0x0808f9d2` | CALL, RELOAD 1 (east → 4/1) |
| 3 | `0x0808f9e8` | CALL, RELOAD 6 (west → 4/6) |
| 4 | `0x0808f996` | 4-item word menu |
| 5 | `0x0808fa59` | 4-item word menu |
| 6 | `0x0808fa9f` | 4-item word menu |
| 7 | `0x0808fb5c` | 4-item word menu |
| **8** | **`0x0808fba9`** | **the FLAG408 path (see below)** |
| 9 | `0x080901ab` | (menu handler) |
| 10 | `0x080901db` | (menu handler) |
| 11 | `0x0808f9fe` | 4-item word menu |

(Cases 4–7, 9, 11 open a 4-item word menu, ids `0x084aab26`, and SWITCH on the result; they do
not lead to `0x0809005c`. Cases 1–3 are the AUTO exits.)

### Case 8 dispatch (`0x0808fba9`) — the only route to `0x0809005c`

```
0x0808fba9: VAR[133] == 2 -> 0x808fd93     # 1-item menu (dead end for FLAG408)
0x0808fbb3: FLAG[291]==1 -> 0x808fc77      # 11/10-item menu (THE FLAG408 PATH)
0x0808fbbb: FLAG[290]==1 -> 0x808fc1d      # 5/4-item menu
0x0808fbc3: VAR[135] >= 1 -> 0x808fbf7     # 4-item menu
0x0808fbcd: CALL 0x84a9eee                  # else: 5-item menu
0x0808fbd2: MENU count=5 ids=0x809056d
0x0808fbdc: SWITCH n=5 [0x808fdad, 0x808feae, 0x808fe0f, 0x808fe49, 0x8090145]
```

The FLAG408 handler `0x0809005c` is at **index 8** of all four sub-dispatch SWITCHes, which are
reached only from the FLAG291==1 branch:

| Sub-dispatch | Menu | Reached when (inside FLAG291==1) |
|---|---|---|
| `0x0808fc98` SWITCH n=11 | count=11, ids `0x080905a6` | FLAG290==1, VAR135==0 |
| `0x0808fcda` SWITCH n=10 | count=10, ids `0x080905a6` | FLAG290==1, VAR135>=1 |
| `0x0808fd22` SWITCH n=11 | count=11, ids `0x080905a6` | FLAG290==0, VAR135==0 |
| `0x0808fd64` SWITCH n=10 | count=10, ids `0x080905a6` | FLAG290==0, VAR135>=1 |

In every case the SWITCH is 1-based on the menu result, so **menu item 9 (1-based) →
targets[8] = `0x0809005c`**. The menu count (10 vs 11) depends on VAR135, but item 9 is the
FLAG408 handler in both.

### The FLAG291 gate — set by case-8 word-menu item 2

FLAG291 writers in the whole ROM (op 0x46, both =1): `0x0808ff1f` (4/7) and `0x080990fc`
(4/15). The 4/7 writer is inside handler `0x0808feae`:

```
0x0808feae: CALL 0x84ad707
0x0808feb3: FLAG[291]==0 -> 0x808fef2
0x0808febb: CALL 0x84b1c32
0x0808fec0: TEXT 0x848b52f            # "sweet scent / autograph" dialogue
... (FLAG291==1 path: different TEXTs, no write)
0x0808feed: JUMP 0x808f4fa
0x0808fef2: (FLAG291==0 path) CALL, TEXT 0x848bc30, TEXT 0x848bc5b, op 0x1b, op 0x19, op 0x10
0x0808ff1f: FLAG[291]=1
0x0808ff23: JUMP 0x808f4fa
```

Handler `0x0808feae` is **menu item 2** in every case-8 word menu:
- 5-item menu SWITCH (`0x0808fbdc`, n=5): `[0x808fdad, 0x808feae, 0x808fe0f, 0x808fe49, 0x8090145]`
- 4-item menu SWITCH (`0x0808fc06`, n=4): `[0x808fdad, 0x808feae, 0x808fe0f, 0x808fe49]`
- 5-item menu SWITCH (`0x0808fc36`, n=5): `[0x808fe85, 0x808feae, 0x808ff28, 0x808ff58, 0x8090145]`
- 4-item menu SWITCH (`0x0808fc60`, n=4): `[0x808fe85, 0x808feae, 0x808ff28, 0x808ff58]`

(For reference, items 1/3/4 of those menus set FLAG290=1 — handlers `0x0808fdad`,
`0x0808fe0f`, `0x0808fe49` — and item 5 → `0x08090145`. FLAG290 does not block the FLAG408
path: item 9 is the handler in both the FLAG290==0 and FLAG290==1 sub-cases.)

TEXT identifiers for the FLAG291 step:
- `0x0848bc30` / `0x0848bc5b` (FLAG291==0 path): "…That's the smell of a delicious…
  Exquisite aroma… yes…" — distinctive "Exquisite aroma".
- `0x0848b52f` (FLAG291==1 path): "What a sweet scent… again… My, you don't ever give
  up, do you… If you're after my autograph, just ask…"

### The sel-8 tile (from live `/tmp/attr_47.txt`, re-verified this session)

ACTION sel-8 tiles (bare value `0x0008`, press X), (col, row):
`(3,21) (13,21) (3,22) (13,22) (3,23) (13,23) (3,24) (13,24) (6,26) (7,26) (8,26)
(9,26) (10,26)`.
**Recommended: pin to (13,22), pin off, press X.** (Closest to the live position (32,19);
the col-13 strip rows 21–24 is a vertical run, so the pin has margin. Alternates: (13,21),
(13,23), (13,24), or (6–10,26).) Do NOT use the AUTO strips (sel 1 south rows 36–38,
sel 2 east cols 38–41, sel 3 west cols 0–1/46–47) — those are exits, not case 8.

### Preconditions to verify live before starting

- **VAR133 != 2.** If VAR133==2, case 8 opens a 1-item menu (`0x0808fd93` → item 1 →
  `0x0809002f`) and FLAG291 cannot be set. VAR133 writers are only in 4/4
  (`0x0808b721`=1, `0x0808c8b8`=3, `0x0808d21c`=2, `0x0808d4ff`=4); the flag169 report
  established VAR133!=2 from the 4/1 5-item menu, and the player has not re-entered 4/4
  since. If the 1-item menu opens instead of a 4/5-item menu, stop — VAR133 is 2.
- **VAR135** (writers: 4/4 `0x0808b0fe`=2, `0x0808c34f`=4; 4/7 `0x0808f0d6`=5,
  `0x08090d70`=3; 4/15 `0x08099368`=1) only chooses 4- vs 5-item word menu and 10- vs
  11-item menu; it does not block either step. No need to force it.
- **FLAG290/FLAG291 are 0** (RAM-log verified: never 1 in the session), so the first case-8
  trigger opens the 5-item (or 4-item, if VAR135>=1) word menu, not the 11/10-item menu.

---

## Q3 — Is the FLAG408 gate absolute for VAR130=5?

**Yes.** Re-verified this session:

- **VAR130=5 has exactly one writer in the ROM:** `0x08087c37` (last op of routine
  `0x08087ba9`). The full VAR130 writer census (op 0x2d) is unchanged from the flag169 report:
  1 (`0x0808462f`), 2 (`0x0808532d`), 3 (`0x08084642`), 4 (`0x080853c6`), 5 (`0x08087c37`),
  6 (`0x08084da3`), 7 (`0x08084dfd`), 8 (`0x08086832`), 9 (`0x080854f6`/`0x080855a5`),
  10 (`0x08085700`), 11 (`0x08088486`). No other =5 writer exists.
- **Routine `0x08087ba9` has exactly four callers**, all in the 4/2 case-5 menu item-1/item-2
  handlers, all on FLAG408==1-gated branches (verified in the flag169 report; caller list
  re-confirmed this session): `0x08086cfd`, `0x08086d4e`, `0x08086fc0`, `0x0808701b`.
  There is no FLAG408==0 path in those handlers that calls `0x08087ba9`, and no other
  referrer of the routine. If FLAG408==0, the 4/2 case-5 handlers run dialogue-only paths and
  VAR130 stays 4.
- **FLAG408 has exactly two writers in the ROM** (op 0x46, both =1, never cleared):
  `0x080900a6` (the 4/7 handler above) and `0x08099464` (routine `0x08099460` in 4/15, which
  sets FLAG180=1 then FLAG408=1 directly, no poll). 4/15 is not yet accessible. In the
  currently accessible scenes (4/1, 4/7, 4/3, 4/2, 4/4), the 4/7 handler is the only way
  to set FLAG408. There is no other VAR130=5 route and no FLAG408 bypass.

---

## Live procedure — FLAG408=1 from the current state

Current state: 4/7 free roam, Hamtaro (32,19), VAR130=4, VAR136=3, VAR131=1, FLAG408=0,
FLAG180=0, FLAG712=0, FLAG713=0, FLAG290=0, FLAG291=0. (The flag408_diag.lua per-frame
script is loaded and can verify each step live.)

### Step 1 — Set FLAG291 (case 8, word menu item 2)

1. Pin to **(13,22)** (col 13, row 22, ACTION sel-8 tile), pin off, press X.
   (Alternates: (13,21), (13,23), (13,24), (6–10,26).)
2. Expect a **4- or 5-item word menu** (ids `0x0809056d`). If a **1-item menu** opens instead,
   VAR133==2 — stop and re-trace (do not proceed; FLAG291 cannot be set from the 1-item menu).
3. Select **menu item 2** (second from top).
4. Expect TEXTs including "Exquisite aroma" (`0x0848bc30`/`0x0848bc5b`). Advance through them
   with Tab+X holds.
5. Verify **FLAG291=1** (byte `0x03002194`, mask `0x08`) before continuing. FLAG408 is still 0;
   that is expected.

### Step 2 — Trigger the FLAG408 handler (case 8, 11/10-item menu item 9)

6. Re-trigger case 8: pin to (13,22) again (Hamtaro may have moved), pin off, press X.
7. Expect an **11-item or 10-item menu** (ids `0x080905a6`; count depends on VAR135).
   If the 4/5-item word menu opens again, FLAG291 did not set — repeat Step 1.
8. Select **menu item 9** (the 9th entry in the menu's internal list; SWITCH index 8).
   The menu's ids (u8, at `0x080905a6`) are `[1, 2, 3, 4, 0x44, 0, 0x11, 0, 0x4e, 0, 0x0a]`
   — entries 6, 8, 10 have id 0 and may be filtered out by the item predicates, so the
   target (entry 9, id `0x4e`) may appear as the **7th visible item** if only 8 items are
   shown. Count the visible items live; the target is the entry at internal position 9.
   Navigation: long Tab+Down hold drives to the bottom (menus stop, no wrap); from the
   bottom, come back up to the target. Verify by the dialogue that follows.
9. Expect the FLAG408 handler: it starts the background NPC routines (invisible), then shows
   TEXT `0x0848ba82` ("pineapple diet" / pelt dialogue). Advance through it and the
   following TEXTs (`0x0846c644`, `0x0848bb1d`) with Tab+X holds. (If TEXT `0x0848bb6b`
   appears instead, FLAG408 was already 1 — verify and continue.)
10. Verify **FLAG408=1** (byte `0x030021A3`, mask `0x01`) and **FLAG180=1** (byte
    `0x03002186`, mask `0x10`). FLAG712/713 should also read 1 now (set by the background
    routines). If FLAG408 is still 0 after the TEXTs, the menu item chosen was not item 9 —
    re-check the menu count/position and repeat Step 2.

### Step 3 — Continue the FLAG169 chain (per flag169 report)

11. Go to 4/2 (4/7 sel-1 south → 4/3 sel-4 east → 4/2), case 5 menu item 1 or 2 →
    VAR131=2, **VAR130=5**.
12. Return to 4/1, case 7 or 8, menu item 1 → 2-item menu item 1 → Ta-Dah + FLAG169=1 +
    VAR130=7. Save slot 4 + named backup, md5-verify.

## Do not retry / do not assume

- Do **not** treat FLAG712/713==0 in free roam as a blocker or try to set them first — the
  FLAG408 handler starts the routines that set them. There is no separate "set FLAG712/713"
  step.
- Do **not** press X on a sel-8 tile expecting the FLAG408 handler on the first trigger —
  the first trigger opens the word menu (FLAG291 must be set first via item 2).
- Do **not** select menu item 1, 3, or 4 in the case-8 word menu expecting FLAG291 — those
  set FLAG290, not FLAG291. Only item 2 sets FLAG291.
- Do **not** expect the 11/10-item menu on the first case-8 trigger — it appears only after
  FLAG291=1.
- The 4/15 FLAG408 path (`0x08099460`) is real but not accessible yet; it is not a shortcut
  for the current state.

## Provisional / unproven (needs a live test)

- **Menu item 9 visible position.** The 11/10-item menu's ids table has id-0 entries at
  internal positions 6, 8, 10 that may be predicate-filtered, so the FLAG408 target (internal
  position 9) may be the 7th visible item rather than the 9th. The parent must count the
  visible items live. If the menu shows all 11 (or 10) items, the target is the 9th visible
  item. The SWITCH-index mapping (item 9 → `0x0809005c`) is certain; only the visible
  position is provisional.
- **Menu item labels.** The ids are u8 word IDs; entry 9 is word `0x4e` (78). The displayed
  word for each entry was not decoded. Identify the target by position/count, not by label.
- **VAR133 live value.** Assumed !=2 from the flag169 report (4/1 5-item menu) and no 4/4
  re-entry since. If the 1-item menu opens at Step 1, VAR133 is 2 and the procedure stalls
  — re-trace before forcing anything.
- **Background-slot contention.** The handler starts bg slots 1 and 2; assumed free in 4/7
  free roam. If the poll ever hung (pc parked at `0x08090069`/`0x08090071` with FLAG712/713
  still 0 after several seconds), that assumption would be wrong — but it is the game's own
  code path, so this is unlikely.

## Corrections to prior reports

1. **flag169: "the 4/7 handler polls FLAG712/713" (as a prerequisite concern) — incomplete.**
   The handler first starts the two NPC routines as background scripts (op 0x26 at
   `0x0809005c`/`0x08090062`), which set FLAG712/713. FLAG712/713==0 in free roam is normal
   and is not a blocker; there is no separate step to set them. Do not try to set them first.
2. **s42_common annot: op 0x41 is NOT "selector → VAR".** It is `VAR[idx] = byte at [ptr]`.
   In the 4/1 and 4/7 main loops it copies the input subtype (`0x03002c40`) into VAR96. The
   tile selector remains in the selector register and is what the case SWITCHes dispatch on.
   (This does not change the flag169 VAR130/FLAG169 conclusions.)
3. **flag169: "4/7 tile coordinates for the FLAG408 handler — provisional, needs a live attr
   dump" — now resolved.** The handler is reached via case 8 (selector 8), whose ACTION tiles
   are (3/13, 21–24) and (6–10, 26); use (13,22). But note it takes two triggers (item 2,
   then item 9), not one.
