# 2.14 sel-5 — why X-ing ent 16 opens the "word menu" (static trace)

Static-only trace (read-only; no emulator, no savestates, no repo, nothing pushed).
ROM: base `HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3/AH3E).
Scripts: `lib2_a.py` … `lib2_h.py` in `~/workspace/hamtaro/`.
Prior reports read first: `sel2_2.13_to_2.14_report.md` (s213), `liber214_report.md`
(liber214). This report overturns liber214 §5's "word menu" explanation and
s213/liber214's implied claim that the sel-5 counter is selectable as-is.

Live state this answers: scene 2/14, FLAG391=1, FLAG270=0, VAR416=0, VAR125=0,
VAR110=0, VAR56=0, loves=1, learned=22 words (slot-3 timeline, pre-reunion).
X at feet (16,20) or (15,19) facing north → RAM log `hit_entity=16`, but the
menu shows Hamha / Hif-hif / Tack-Q / Digdig / `?`; selecting `?` gives
"You haven't learned that word yet." and VAR416 stays 0.

---

## 0. Bottom line — read this first

**There is no wrong menu. The menu the parent saw IS the sel-5 6-item counter
menu.** Its items are words: `[Hamha, Hif-hif, Tack-Q, Digdig, Hamigos, (id 0)]`
(`0x24` at `0x08065eca`). Case 5 is the word **Hamigos (57)**, and case 5 is
gated on the word-learned flag **FLAG127** — Hamigos is not learned in this
timeline (learned=22, pre-reunion), so item 5 is **hidden** by the menu system
and the visible 5th row `?` is **item 6 (id 0)**, whose case is the shared
"You haven't learned that word yet." routine. The parent selected item 6, not
the counter. **The counter cannot advance in this timeline at all: Hamigos is
learned only via the 2.10 Arnie reunion, and the current run skipped it**
(loaded slot 3, which predates the reunion). §7 gives the procedure once
FLAG127=1, and the routing problem of getting a Hamigos-known state into 2.14.

How to tell the menus apart on sight: the generic word menu (sel-1/sel-8,
table `0x084aab26`) has exactly **4 rows** (Hamha/Hif-hif/Tack-Q/Digdig, no
`?`). The sel-5/sel-4 counter menu always shows **5 rows**: the 5th row is
`?` while the gated word is unlearned, and reads **Hamigos** (sel-5) /
**Pakapaka** (sel-4) once it is learned.

---

## 1. The sel-5 menu is a word menu — decoded in full

The sel-5 handler (`0x08065eb7`) does `VAR[18]=16`, skips only if VAR416==2,
CALLs `0x084a9eee`, then runs op `0x24` at `0x08065eca`:

```
0x24 count=6  ids_ptr=0x080674ec  preds_ptr=0x080674f4
ids  = [1, 2, 3, 4, 57, 0]  -> [Hamha, Hif-Hif, Tack-Q, Digdig, Hamigos, (none)]
preds (u16 LE, 6x) = [0x1a00, 0x1a00, 0x1a00, 0x1a00, 0x3e7f, 0x5e7f]
SWITCH n=6 at 0x08065ed4 -> [0x080660a4, 0x08066155, 0x080661f6, 0x080662c8,
                              0x0806634b (case 5 = counter 0x0806648e),
                              0x080663f0 (case 6)]
```

The sel-4 handler (`0x08065ef3`) is the same shape (`0x24` at `0x08065f06`):

```
ids  = [1, 2, 3, 4, 69, 0]  -> [Hamha, Hif-Hif, Tack-Q, Digdig, Pakapaka, (none)]
preds = [0x1a00, 0x1a00, 0x1a00, 0x1a00, 0x3e8b, 0x5e8b]
SWITCH n=6 -> [..., 0x08066355 (case 5 = Pakapaka), 0x080663f0 (case 6)]
```

The generic 4-item word menu the parent saw earlier (sel-1/sel-8) is a
different command (`0x24` at `0x08065e4a` / `0x08065e70` / `0x08065e96` /
`0x08065f34` / `0x08065fa3`, count=4, ids_ptr=`0x084aab26` = [1,2,3,4],
preds all `0x1a00`). A 4-item menu cannot show 5 rows, so the 5-row menu
the parent got from ent 16 is **not** sel-1/sel-8. liber214 §5's "sel-8,
not sel-1" guess for the ent-16 X is wrong: the X hit sel-5 (see §4), and
the menu is sel-5's own.

## 2. The menu-predicate format — decoded (closes the `00 1a` backlog item)

Op `0x24` handler is `0x08002e10`; it copies the command into a menu-state
struct and calls the menu builder native `0x080084dc`. The builder evaluates
each item's 2-byte pred with the evaluator `0x0800810c` and **skips items
whose pred is false** (`0x0800856c`: `bl 0x0800810c; cmp r0,#0; beq
0x0800859e` — jump straight to the next item, never added to the menu).
False-pred items are hidden and the cursor skips them; the menu stores the
**item index** (1-based over all 6 items), not the visible-row index.

Pred u16 layout (evaluator `0x0800810c`, resolver `0x0800824c`):

```
bits 15-13 (kind) | bits 12-9 (operator) | bits 8-0 (operand)
kind 0x0000 = literal 0            kind 0x2000 = FLAG[operand]
kind 0x4000 = NOT FLAG[operand]    kind 0x6000 = byte VAR[operand]
kind 0x8000 = u16 [0x0201d0b0+2*operand]   kind 0xa000 = literal operand
kind 0xc000 = indirect (next u16 = address)
operator 0x1a00 = always TRUE      operator 0x1e00 = return resolved value
(other operators are arithmetic/comparison combinators for compound preds)
FLAG read (kind 0x2000, at 0x080082be): byte = [0x03002170 + operand>>3],
  bit = operand & 7.  Kind 0x4000 (0x080082d8) is the same read, inverted
  (r3 = 1 & ~flag).
```

Applied to the sel-5 menu (word flag = word_id + 0x46):

| item | word | pred | kind / operand | meaning |
|---|---|---|---|---|
| 1–4 | Hamha/Hif-hif/Tack-Q/Digdig | `0x1a00` | always TRUE | always shown |
| 5 | **Hamigos (57)** | `0x3e7f` | FLAG[127] | shown iff Hamigos learned |
| 6 | (id 0, no word) | `0x5e7f` | NOT FLAG[127] | shown iff Hamigos NOT learned |

Sel-4 is identical with Pakapaka (69): item 5 pred `0x3e8b` = FLAG[139]
(69+70), item 6 pred `0x5e8b` = NOT FLAG[139]. The pred byte is the word's
learned-flag number in both menus (0x7f=127 for Hamigos, 0x8b=139 for
Pakapaka) — that is the proof the low byte is a flag, not an arbitrary id.

**Consequence in the live state (FLAG127=0):** item 5 (Hamigos) has a false
pred and is **excluded**; item 6 (id 0) has a true pred and is **included**,
displaying as `?` (word id 0 has no name). Visible menu:
`[Hamha, Hif-hif, Tack-Q, Digdig, ?]` — the `?` is item 6. The cursor
Down×4 from item 1 walks visible rows 1→2→3→4→6 (item 5 hidden, skipped)
and lands on item 6. Selecting it stores SEL=6; the SWITCH (op `0x1d`,
handler `0x080029fc`, reads SEL from `0x03001fac`, dispatches (SEL-1))
runs case 6 → `0x080663f0` → CALL `0x0805ec0c` → TEXT `0x0846c535`
("You haven't learned that word yet."). That text has exactly **one**
reference in the whole ROM (`0x0805ec17`); `0x0805ec0c` is the shared
not-learned routine with 74 callers (one per room's word-menu case 6).
**The parent's selection dispatched case 6, never case 5.** VAR416=0 is
the expected outcome, not a navigation failure.

When FLAG127=1 (Hamigos learned) the situation inverts: item 5 is included
and displays "Hamigos"; item 6 is excluded. The visible 5th row is then
Hamigos, Down×4 selects it, SEL=5, case 5 runs the counter
(`0x0806634b` → `0x0806648e`: VAR416 0→1, or 1→2 via `0x080664d1`).

## 3. The record side is correct — the X really did hit sel-5

Record-init `0x080673a2` (re-walked) installs the list purely on VAR125 /
VAR416 — **no FLAG391 or FLAG270 read anywhere in it or its callers**
(`0x08067083`, `0x0806730d`):

```
VAR125>=2 -> list C (0x080674e0) ; VAR416==2 -> VAR416==2 blob + list B (0x080674d4)
VAR416==4 -> list B ; else (VAR125=0, VAR416=0, live state) -> list A (0x080674c0)
```

List A slots in scan order (pointer list; `0x20` native `0x0800618c`
copies 32 pointers into RAM `0x030021e0`; sentinel ent 255 ends it):

```
slot 0: 0x08067460  ent 16 sel-5 beh=2 (collision body — scan skips beh bit 1)
slot 1: 0x08067480  ent 16 sel-5 beh=0 (X-record)  off (0,16) ext (32,24)
slot 2: 0x08067450  ent 19 sel-4 beh=2 (skipped)
slot 3: 0x08067470  ent 19 sel-4 beh=0 (X-record)  off (0,16) ext (40,24)
slot 4: 0x080674b0  sentinel
```

Rect test (liber214 formula; player origin = feet px − (20,28);
ent 16 at px (112,112) → x[72,144) y[96,144); ent 19 at px (112,88) →
x[72,152) y[72,120)):

| feet | ent 16 sel-5 | ent 19 sel-4 | on sel-8 ACTION block (rows 14–16, cols 7–11)? |
|---|---|---|---|
| (16,20) | **HIT** (origin (108,132)) | miss (y 132 ≥ 120) | no |
| (15,19) | **HIT** (origin (100,124)) | miss (y 124 ≥ 120) | no |
| (14,20) | HIT | miss | no |
| (14,13) | miss (y 76 < 96) | HIT | no |

Both live X positions hit ent 16 sel-5 cleanly, miss ent 19, and are not on
the sel-8 block. The live `hit_entity=16` is a genuine record hit (the scan
stores the hit ent at `0x03002164`). **Nothing is wrong with the approach,
the rects, or the record list. The block is entirely the menu's FLAG127
pred on item 5.**

## 4. The white NPC is Spat; the "villain dialogue" is the FLAG270 cutscene

The three texts of cutscene routine `0x08066508`, decoded with
`hamtools.text.read_stream` / `format_entry`:

- `0x084766b8`: "Bwaa haa haaa!\nIsn't this refreshing!?[wait-line]You with all
  your fond\nmemories of luuuuuv!\nWell, don't forget this![end]"
- `0x08476724`: "[callback 01]Bwa hya!! [callback 02]**Spatastic!**\nI'm never
  going to stop![wait-line][callback 10]Bwaa haa haaa![wait-line][callback 05]
  …Err?[end]"
- `0x0847676f`: "Meddlers! [wait]Why aren't\nyou somewhere else?[wait-line]
  [callback 09]I get it… [wait][callback 04]Sabotage!\nYou'd like to unravel
  \nmy plans, again? Pfpth![end]"

These are verbatim the parent's quotes ("Isn't this refreshing!?",
"I'm never going to stop! Bwaa haa haaa!", "I'm… you somewhere else?
I get it…", "You'd like to unravel my plans, a..."). The speaker is
**Spat** ("Spatastic!") — the white/grey trident hamster is Spat.

Invocation (liber214's CALL census missed it because it is a conditional
branch, not a CALL): setup B reaches the gate at `0x080670f1` /
`0x080670f9`:

```
0x080670f1: op 0x33  FLAG[391]==0 -> 0x08067101 (return)
0x080670f9: op 0x33  FLAG[270]==0 -> 0x08066508 (cutscene)
0x08067101: return
```

The cutscene's only ROM reference is that branch operand (`0x080670fd`).
It runs on **every** 2.14 entry while FLAG391==1 AND FLAG270==0 — hence it
re-firing after each reload of slot 8 (FLAG270=0 in that state). Its body:

```
WORDVAR34/35=(56,120), WORDVAR36/37=(56,144)  [tiles (7,15)->(7,18): walks
  Hamtaro up the rope line to the cliff top]
op 0x10 re-anim ent 10 (0x08679a7c), ent 13 (0x08681977)
CALL 0x084b3b85 ; TEXT 0x084766b8 ; TEXT 0x08476724
op 0x10 re-anim ent 16 (0x08691db8)
PLACE ent 15 at (0,0) [hide] ; op 0x3e ; op 0x02
TEXT 0x0847676f ; op 0x19 ; FLAG[270]=1 ; op 0x10 ; return
```

It writes **only FLAG270**. No VAR416 / VAR56 / FLAG391 write. It does not
gate Liber-T; it only has to finish once (FLAG270=1) to stop re-firing.
The two blank portrait boxes the parent saw after the dialogue, cleared by
Select+Z, are the cutscene's tail UI (op `0x02`/`0x19` region); they are not
a Liber-T step. The pink hamster above Spat is **not identified** by this
trace — it is not the cutscene speaker (all three texts are Spat's), and it
is not ent 16/19 by position; candidates are ent 13 (placed (7,32)) or a
persistent entity from the slot-3 hub state. It needs a correct live entity
dump to settle (see §8; the parent's `dump_entities.lua` read wrong
offsets — every ent showed tile (30,30) — so do not use it).

Note on overlay coords: the cutscene walks Hamtaro to true tiles
(7,15)→(7,18); the parent's overlay reported (9,15)–(9,18) for the same
walk, i.e. the overlay reads **+2 cols** here. The rects in §3 are in ROM
attr-map tile space and do not depend on the overlay.

## 5. Hamigos is reunion-only — the current timeline cannot do Liber-T

- The Hamigos lesson sub `0x080623c5` (VAR118=57) has exactly **one** caller
  in the ROM: `0x08061f8b`, inside the 2.10 Arnie reunion (sel-4 handler).
- Whole-ROM census: **no** op-`0x46` writer of FLAG127 exists. FLAG127 is
  set only by the word-learn native when the lesson runs.
- Therefore Hamigos (word 57, FLAG127) is learnable **only** by completing
  the Arnie reunion in 2.10. The parent's current run loaded slot 3 (hub,
  pre-reunion: loves=1, learned=22, FLAG127=0), so the sel-5 counter is
  unreachable from it. The reunion was completed in a different timeline
  (slot 6: 2.10 post-award, loves=2, learned=23, FLAG127=1; slot 7: 2.9
  post-reunion, var416=7, loves=2, learned=23) — that timeline holds the
  only Hamigos-known states.
- The same gating applies downstream: the sel-4 menu's case 5 is Pakapaka
  (69), gated on FLAG139 (69+70). **Verify FLAG139=1 live before attempting
  sel-4 case 5** (Pakapaka should be known from the parent's Trip-2 play —
  the `sunny-pakapaka` state exists — but it is not verified in the slot-3
  timeline; if the sel-4 menu's 5th row shows `?`, Pakapaka is not known
  and case 5 will dispatch case 6 instead).

## 6. Live procedure (once a Hamigos-known state is in 2.14)

Prerequisite: FLAG127=1 (byte 15 of `0x03002170`, mask `0x80`). Do not
start the chain without it — the menu will silently substitute item 6.

1. Feet **(14,20)** (any of rows 19–21, cols 12–20 works; (14,20) is
   cleanest), face north, X → sel-5 menu. It must show **5 rows with the
   5th reading "Hamigos"** (not `?`). If the 5th row is `?`, stop: FLAG127
   is 0 (see §5).
2. Down×4 → Hamigos, X → case 5 → **VAR416=1**. (Menu navigation: short
   Tab+Down taps, one row each — long holds auto-repeat and overshoot;
   confirm the highlight is on Hamigos before selecting.)
3. X again → sel-5 menu → Down×4 → Hamigos, X → **VAR416=2**. The
   VAR416==2 attr blob (`0x082aea40`) is installed by this same routine
   (`0x080666f2`); no re-entry needed. Do **not** X ent 16 again (the
   sel-5 handler loops at VAR416==2).
4. Walk north to **(14,19)** (or east to (15,20)) — sel-9 (col 14,
   rows 11–20) / sel-6 (cols 15–22, rows 11–20) fire **automatically** on
   the tile (no X) → shared tail → **VAR56=1, VAR416=4, VAR125=1**.
   Save a checkpoint (VAR416=4).
5. Feet **(14,13)**, face north, X → sel-4 menu → 5th row must read
   **"Pakapaka"** (verify FLAG139 first; if `?`, stop). Down×4 →
   Pakapaka, X → case 5 → VAR416=5 → Liber-T learned → the game
   **auto-loads 2.20**. Save a checkpoint in 2.20 immediately.
6. Continue per s213 §6 / f384 §8 (Lovedove prologue, verify FLAG13,
   sel-2 → 2.11 → 2.1 → Digdig hole → world map → Clubhouse → Boss →
   flag 67).

**The routing problem (open, not solved here):** no Hamigos-known state
is currently in 2.14. Candidates: (a) load slot 7 (2.9 post-reunion,
FLAG127=1) and reach the world map → hub → 2.14 — the 2.9 exit is the
unproven step (sel-7 absent in var416=7, sel-9 is a deadlock; Digdig
from 2.9 is the sel7 §8 prescription, live test inconclusive because the
word menu would not navigate); (b) from the current 2.14, return to the
hub, do the reunion in 2.10, then return to 2.14 — the 2.14→hub leg is
likewise unmapped (the east exit to 2.13 was found accidentally). Slot 6
(2.10 post-award) is a verification checkpoint, not a transit state: its
only exits are sel-1 → 2.9 (blocked while FLAG681==1) and the already
consumed reunion tail. Do not spend live time X-ing in 2.14 while
FLAG127=0 — the menu will keep substituting item 6.

## 7. Corrections to earlier reports

- **liber214 §5 (and the parent summary's "X-ing the white NPC gave
  sel-1"):** wrong mechanism. No sel-1 is produced. The X hit ent 16
  sel-5 (rects §3, live `hit_entity=16`), and the menu is sel-5's own
  6-item menu, whose items happen to be words. The 4-item sel-1/sel-8 menu
  and the 5-row sel-5 menu are different commands; row count tells them
  apart (4 vs 5).
- **s213 §5 / liber214 §4 (counter procedure):** incomplete — neither noted
  that case 5 is the *word* Hamigos and is pred-gated on FLAG127. The
  "use the 5th item twice" instruction works only after the reunion.
  The 6th item (id 0) is the NOT-FLAG127 fallback whose case is the shared
  not-learned routine; it is what the parent actually selected.
- **liber214 §1 (white/pink NPCs "not ents 16/19"):** half right. The
  white NPC is Spat, speaking the FLAG270 cutscene; whether Spat's sprite
  is ent 10, 13 or 16 is still open (the cutscene re-anims all three), but
  ent 16 *is* placed at (14,14) and *is* X-able (FLAG391=1) — the chain's
  blocker was never placement, it was the FLAG127 pred.
- **Backlog item "decode the `00 1a` menu-predicate format":** closed (§2).
  Pred = (kind:3 | operator:4 | operand:9); kinds 0x2000=FLAG,
  0x4000=NOT FLAG, 0x6000=byte VAR, 0x8000=u16 array, 0xa000=literal,
  0xc000=indirect; operator 0x1a00=TRUE, 0x1e00=value. False-pred items
  are excluded from the menu, not greyed out.
- **liber214 §8 step 0 (entity dump offsets):** the offsets given there
  (`0x03002d88` stride `0x68`, x +0x18, y +0x20, active +0x60) produced
  garbage live (all ents at (30,30)), so they are **not verified** — the
  op `0x0f` handler routes placement through helper natives
  (`0x0800ae4c`/`0x0800b018`/`0x0800b02c`/`0x0800b054`/`0x0800af00`) and
  the true struct layout was not re-derived here. Use `hit_entity` +
  rects (§3) to identify NPCs live instead.

## 8. Open items (not settled by this trace)

- Pink hamster identity (entity index + sprite). Needs a correct live
  entity dump (offsets unverified — see §7).
- Exact display of menu item id 0: inferred `?` from the live menu (the
  only included item that can display as `?` in the FLAG127=0 state);
  the word-name lookup for id 0 was not disassembled.
- Routing a Hamigos-known state into 2.14 (§6) — the 2.9 exit / Digdig
  leg is the critical unproven step.
- Whether the FLAG270 cutscene's op `0x02`/`0x19` tail (the two blank
  portrait boxes) can softlock input if interrupted — the parent cleared
  it with Select+Z once; no static issue found.

## 9. Script inventory (all in `~/workspace/hamtaro/`)

- `lib2_a.py` — menu-table dumps (`0x08067506`/`0x084aab26` as preds, not
  commands); all `0x24` commands in 2.14-rooted code with ids/preds;
  sel-5/sel-4 handler walks.
- `lib2_b.py` — record-init walk + all `0x20` RECLISTs + callers;
  FLAG270 cutscene walk + text search; Hamigos lesson-sub callers;
  FLAG127 writer census (none); sel-5/sel-4 case-5 walks.
- `lib2_c.py` — setup-B placement walk; VAR416==2 / VAR125>=2 record-init
  targets; full opcode dispatch table (op `0x24` → `0x08002e10`).
- `lib2_d.py` — Capstone disassembly of the op `0x24` handler
  (`0x08002e10`) — copies the command, calls menu builder `0x080084dc`.
- `lib2_e.py` — setup-B FLAG234==0 path, record-init caller, FLAG270 gate
  (`0x080670f1`/`0x080670f9`); raw refs to the cutscene (sole ref
  `0x080670fd`); full decode of the three Spat texts.
- `lib2_f.py` — rect tests for feet (16,20)/(15,19)/(14,20)/(14,13) vs
  ent 16/ent 19 + sel-8 block check; "haven't learned" text location
  (`0x0846c535`); menu-builder `0x080084dc` disassembly (pred loop).
- `lib2_g.py` — predicate evaluator `0x0800810c` + operand resolver
  `0x0800824c` disassembly (pred format, FLAG/NOT-FLAG kinds); SWITCH
  handler `0x080029fc` (SEL from `0x03001fac`, 1-based).
- `lib2_h.py` — shared not-learned routine `0x0805ec0c` walk + its 74
  callers + SWITCH census; resolver rest (FLAG vs NOT FLAG).
