# Hamtast AP-logic gating — DRAFT proposal for locations.json id 167

**Status: APPLIED 2026-11-13 (option (b), full gate — see §Options and the
"Applied 2026-11-13" note below). The draft's interim option (a) was NOT
used. Prepared 2026-11-12 while the var125=5/6 trace (subagent f56f7c33)
ran; applied 2026-11-13 under the user's "Work on all those" approval.**

## Live-verified chain (the facts this gating rests on)

- Hamtast (word 67, flag 137) is learned from Panda in 2.14 via the SEL-7
  lesson menu, item 1 (Hamha), at **var125==7**.
- var125 chain: 0 →(Hamigos×2, Patch A, SEL-6) 1 →(Pakapaka, RELOAD 20) 2
  →(SEL-7 Hamha lesson) 3 →(SEL-7 give, consumes boards+strap; **+N where N
  = boards held, so a 3-board give at 3 → 6 directly**) →(2.8 gate) 7
  →(SEL-7 Hamha lesson) 8 + FLAG137=1. Splits also work (give 1 at 3 → 4,
  give 2 at 4 → 6); 7-via-give is impossible (at most 2 boards can be held
  at var125=4). See Revision 1 + Revision 3.
- **2.8 gate (verified live 2026-11-12):** requires **var125==6** (JNE
  @0x08066c54) AND **FLAG472==1** AND **FLAG165==0**. FLAG472 is set by the
  give's clear sub, gated on FLAG165 (strap) being set before the give.
  Board-only gives set nothing; the strap is the binding item.
- **var125=5/6 mechanism is TRACED (Revision 1, corrected; Revision 3
  live-verifies the var125=3 → 6 case).** No 0x2d SETVAR site writes 5 or 6
  (ROM census: only 1, 2, 3, 7, 8) — the increment lives in the give
  sub's op 0x23 record evaluator: each board flag cleared adds +1
  (clear-sub stream `0x08067514`, word `0x767d`, opcode 0xB +=, addend
  immediate 1). **Rule: var125 += (number of board flags set at the
  give).** The minecart ride does NOT set var125 (live: still 0 on 2.8
  arrival).
- **Minecart boarding (verified live by the driver, reset #74 run):** stand
  (20,38) facing north + X and Up simultaneously → SEL-1 handler → RELOAD 8
  → 2.8. There is NO feet SEL-1 tile in 2.7's live map; the trigger is the
  face SEL-1 strip (row 37) + simultaneous X+Up.
- **2.8 SEL-7 tile EXISTS (static + LIVE-VERIFIED this driver run).** Feet/ACTION tile `0x0007` at cols 20–22, rows 26–28 in attr
  blob `0x08295eb8`, installed unconditionally by OP35 `@0x0805f6a8`;
  handler `0x0805ed9b` → 4-item menu → item 4 → LOAD scene 10 (world
  map). The earlier live "no SEL-7 tile" claim was a dump artifact (blob
  vs live map / bounding box); there is genuinely no FACE SEL-7 tile.
  Live recipe (verified 2026-11-12 ~05:40 EST): QS7 (2.8, var125=7) →
  pin (21,27) dir=1 → X → SEL-7 menu (Hamha/Hif-hif/Tack-Q/Digdig) →
  item 4 → world map (scene 10, sub 3, pc 0x080cfe34).
- **2.14 post-give exit: NO VANILLA EXIT (Revision 3 — trace question (c)
  ANSWERED).** After the give (var125≥2), ent 19 (Pakapaka) is absent
  from the Panda-only reclist `0x080674e0`, the destination menu is dead
  (`[0x03002c40]=4` has no writer in the ROM), and 2.15 is a dead end.
  The vanilla player can reach var125=6 but cannot leave 2.14 to reach
  the minecart/2.8. **This is the binding blocker: a user decision on a
  ROM intervention is required** — options: (1) add ent 19 to the
  var125≥2 reclist, (2) add a writer of 4 to `[0x03002c40]`, (3) add a
  new RELOAD edge from 2.14.

## Current id 167 entry (ungated)

```json
{
 "name": "Ham-Chat Lesson: Hamtast", "id": 167, "region": "Sunny Peak",
 "category": "word", "word_id": 67,
 "required_words": [], "requirements": [], "required_items": [],
 "resolution_flags": [], "room_id": "sunny_peak.word_lesson"
}
```

## The gating proposal

Gate id 167 on: **3 boards + strap + Sunny Peak access**.

The boards and strap are four locations, each with a script-traced
resolution flag:

| Location | id | flag | item field |
|---|---|---|---|
| Sunny Peak - Strap | 320 | 165 | "Strap" |
| Sandy Bay - Board | 398 | 166 | "Board" |
| Boo Manor - Board | 590 | 167 | "Board" |
| Clubhouse - Boss's Board | 263 | 168 | "Board" |

## Mechanism problem (the reason this is a draft, not a patch)

`Rules.py` resolves a `requirements` string to a location-gate ONLY via
`item_to_location`, which requires the pickup's `item` field to be UNIQUE
across locations.json. It explicitly refuses ambiguous names ("Board",
"Acorn", "Rock").

- **"Strap" is unique** (only id 320) → gating on `"Strap"` works today:
  it becomes `state.can_reach("Sunny Peak - Strap", "Location", player)`.
- **"Board" is NOT unique** (ids 263, 398, 590 all have item "Board") →
  gating on `"Board"` is silently left UNENFORCED (free text). There is
  currently no way to gate on all three boards via `requirements`.
- **"Sunny Peak Access" is a progression item** in items.json → gating on
  it works today via `state.has("Sunny Peak Access", player)`. Note: Sunny
  Peak Access is locked to the tutorial check, so it is nearly always
  available; it is a weak gate on its own but correct to include.

## Options

### (a) Partial gate, enforceable now (recommended as the interim step)
Set id 167:
```json
"requirements": ["Strap", "Sunny Peak Access"],
"required_items": ["Sunny Peak Access"]
```
- Enforces the binding item (the strap is what makes FLAG472 possible;
  board-only gives set nothing) plus area access.
- Does NOT enforce the three boards. A seed could in principle place
  Hamtast reachable with the strap but without all boards; in-game the
  player would still need the boards to give. This is a logic
  approximation, documented here.
- No code or item-name changes. Test suite + Generate re-run to confirm.

### (b) Unique board item names (data change)
Rename the three boards' `item` fields to unique names, e.g.
`"Board (Sandy Bay)"`, `"Board (Boo Manor)"`, `"Board (Boss)"`, then gate
id 167 on all four strings + Sunny Peak Access. This makes the full gate
enforceable via the existing mechanism.
- Cost: the `item` field is the in-game pickup name shown to players; the
  rename is user-facing and must be checked against every other reference
  to "Board" (client display, docs, other requirements). The three board
  locations are all `EXCLUDED` (filler-only) today, so the rename does not
  change the item pool, but it is still a visible data change.
- Needs a decision on the display names.

### (c) A `required_locations` mechanism (code change)
Add a `required_locations` list to the locations.json schema and a
corresponding branch in `Rules.py` (resolve location names directly to
`state.can_reach`). This is the cleanest long-term fix and would also
serve other location-gated checks, but it is a schema + code change that
needs review and a test-suite pass.

### (d) Leave id 167 ungated until the var125=5/6 mechanism is traced
The 4→5→6 step is still unknown. If it turns out to require something
else (a specific room, a flag, a post-Spat state), the gating may need to
change. Deferring avoids encoding a gate that later proves wrong.

## Interactions and caveats (must be decided alongside the gate)

1. **Board 3 post-Spat gating (toby §3.34, pending proposal).** If board 3
   (id 263, Boss's Board) is gated post-Spat, then gating Hamtast on all
   three boards makes **Hamtast effectively post-Spat** in logic. That is
   a large consequence: Hamtast is a Sunny Peak word, and making it
   endgame changes sphere timing for every seed. If (a) is chosen, this
   interaction is avoided (the strap is not post-Spat). If (b)/(c) is
   chosen, the board-3 post-Spat decision must be settled first.
2. **The var125==6 precondition.** The gate's JNE means the player must
   reach var125=6 before the 2.8 gate fires. The mechanism is now traced
   (Revision 1): a 3-board give at var125=3 reaches 6 in one give, so the
   item proxy (boards+strap+access) expresses this step exactly — no
   further logic gap here. The encoding above gates on the *items*
   (boards+strap+access), which is the closest available proxy.
3. **2.14 post-give exit (ANSWERED — no vanilla exit; Revision 3).** The
   (b)+(c) trace (`sunny_28sel7_214exit_trace_2026-11-12.md`) confirms
   there is no vanilla route 2.14 (post-give) → 2.7 → 2.8 → 2.14. The
   Hamtast route needs a ROM intervention (options in the top section)
   or a logic intervention. Do not finalize the gate until the user
   decides which.
4. **Hamtast is a word, not a couple.** Its `resolution_flags` stays empty
   (the client reports it via the word flag 137, word_id + 0x46). No
   Client.py change is needed for the gate itself.

## Recommendation

Apply **(a)** as the interim encoding once the user decides the 2.14
post-give exit intervention, and revisit (b)/(c) when the board-3
post-Spat decision is made. Do not apply any option before the user
approves it.

## Applied 2026-11-13 — option (b), full gate (supersedes the recommendation above)

Under the user's 2026-11-13 "Work on all those" approval and the
2026-11-12 autonomy grant, **option (b) was applied directly** — no
interim (a) step:

- id 167: `requirements: ["Strap", "Board (Sandy Bay)", "Board (Boo Manor)", "Board (Boss)", "Sunny Peak Access"]`, `required_items: ["Sunny Peak Access"]`.
- Board renames: id 263 "Board (Boss)", id 398 "Board (Sandy Bay)", id 590 "Board (Boo Manor)". "Strap" (id 320) was already unique.
- **Correction to this draft's option (b) cost claim:** the `item` field is NOT the in-game pickup name shown to players and the rename is NOT user-facing. Verified 2026-11-13 by grep over the world: `LocationData.item` is consumed ONLY by `Rules.py`'s `item_to_location` map; the `.item` references in Client.py:210 and Rom.py:330 are AP `Item` objects, not `LocationData`. "Board"/"Strap" are not in items.json (not AP items). The rename is internal metadata.
- **Caveat 1 resolved:** board 3 IS post-Spat in-game (FLAG400, set only by the post-Spat epilogue — see the walkthrough audit). It is recorded on id 263 as an unenforced "Defeat Spat" requirement (free text in Rules.py). Hamtast is therefore effectively post-Spat in-game, but reachable in logic once Hamha is known — a sphere-timing gap only, since Hamtast is progression:false and holds no progression item.
- **Caveat 3 resolved:** the 2.14 post-give exit is fixed by the ent-19 ROM patch (user chose option (1) 2026-11-12; applied + pushed commit e3ee2581, full_shuffle only).
- Suite 108 passed, Generate OK, sphere report re-run (all 187 checks reachable, BEATABLE).

---

## REVISION 2026-11-12 ~04:25 EST (driver run) — var125=5/6 mechanism TRACED; give rule CORRECTED

**The "unknown 4→5→6" step is now resolved — option (d) is closed.**

### Evaluator decompile (v30_j.py retry, this run — SUCCEEDED)
- Ghidra needed `GHIDRA_INSTALL_DIR` + `JAVA_HOME` (+ `java` on PATH);
  the three addresses also needed `make-func` first (`v30_k.py`, ARM
  attempt failed on the evaluator — it is **Thumb**: `f0 b5` push).
  Fixed with `v30_l.py` (remove bad ARM function, clear, re-disassemble
  Thumb, 450 bytes). Decompiles saved to
  `v30j_evaluator_decompile_2026-11-12.txt`.
- **RecordEvaluator 0x080082f8** opcode table (opcode = word & 0x1e00):
  0x000 sequence, 0x400 AND, 0x600 OR, 0x800 XOR, 0xa00 ADD, 0xc00 SUB,
  0xe00 flag-set/clear, **0x1400 ASSIGN (SET)**, **0x1600 ADD-ASSIGN (+=)**,
  0x1800 SUB-ASSIGN (-=), 0x1a00 const 1, 0x1c00 const 0, 0x1e00
  flag-set/clear. Leaf types: 0x6000 byte var, 0x8000 halfword var,
  0x2000 flag bit, 0x4000 NOT-flag, 0xa000 immediate (= index), 0xc000
  next stream word. **MenuItemPredicate 0x0800810c** (op 0x22): same leaf
  resolver; opcodes 0x400 AND, 0x600 OR, 0x800 XOR, 0xa00 ADD, 0xc00 SUB,
  0xe00 >=, 0x1000 ==, 0x1200 >, 0x1a00 true, 0x1c00 false.
- Clear-sub stream `0x08067514` word `0x767d` = byte-var 125, opcode
  **0xB (+=)**, addend = next word `0xbe01` (immediate 1) → **var125 += 1
  per board flag cleared**. Each of the three clear-sub op 0x23 sites
  (`0x08066c13/24/35`, all stream `0x08067514`) is BRFLAG-guarded by its
  board flag. Tail stream `0x08067518` (`0x7400, 0xac06, 0x7e7d`) is
  **var0 = 6 - var125** (scratch; `0x7e7d` only READS var125 — opcode 0xF
  sets flags only, it does not write byte vars, correcting the trace's
  "0x7e7d = set" label).

### CORRECTION: the "3-board gives +2" live rule was WRONG — probe-script bug
- The v1/v4/v5 set scripts wrote `0xE1` to byte `0x03002184` claiming
  "165=0x20, 166=0x40, 167=0x80, 168=0x01" — but **FLAG168 is bit 0 of
  byte 0x03002185, not bit 0 of 0x03002184** (flag N → byte
  `0x03002170 + (N>>3)`, bit `N&7`). The scripts set **FLAG160** instead
  of FLAG168, and their readback read the same wrong byte, so the bug
  was self-concealing (reported "FLAG168=1" while reading FLAG160).
- Every "3-board" probe was really 2 boards (166+167); the "2-board"
  probe (166+168) was really 1 board (166 only). The observed deltas
  (+2, +2, +2, +1, +1) are exactly **+= (boards actually set)**.
- **CORRECTED RULE (live-verified this run): var125 += number of board
  flags set at the give.** Corrected probe (`set_3board_fixed_2026-11-12.lua`,
  RMW on both bytes, verified FLAG166=1 FLAG167=1 FLAG168=1 FLAG160=0
  pre-give): 3 boards at var125=4 → **var125=7 (+3)**,
  `read_give_fixed_post_2026-11-12.lua`: byte84 0x00, byte85 0xa0,
  all board flags 0, FLAG472=1, FLAG723=1, FLAG137=0, learned 82.
- **Consequences:** a 3-board give at var125=3 → **var125=6, the 2.8
  gate requirement, in ONE give**. A 3-board give at var125=4 → 7
  (skips the gate; the SEL-7 lesson teaches Hamtast directly). **No
  second give is needed on the optimal route, so the board-respawn
  question is MOOT for it** — it only matters for suboptimal play
  (giving <3 boards first). A board-respawn trace subagent is still
  running this run; its answer now informs AP gating for suboptimal
  play only.
- **"Board-only gives set nothing" (above) is WRONG as stated:** board
  gives DO increment var125 (+N); what they do NOT do is set FLAG472 —
  the clear sub sets FLAG472=1/FLAG723=1 only if FLAG165 (strap) was set
  (`BRFLAG flag165` @0x08066c3a). So the strap is required for FLAG472
  (gate condition 2) and the boards are required for var125==6 (gate
  condition 1). Both are needed for the 2.8 gate; neither alone suffices.

### What is still open (unchanged)
- (b) 2.8→world-map return (no SEL-7 tile in 2.8 at var125=0 or 7;
  follow-up trace pending) and (c) 2.14 post-give exit (no vanilla exit
  at var125=4; the player who gives at var125=3→6 still needs to leave
  2.14 to reach the minecart). The gate must not be finalized until
  these land.
- Recommendation (a) as interim still stands, with the strengthened
  justification that the boards are now known to be the var125==6
  mechanism — the full gate (b)/(c) is better motivated than before,
  but still needs the board-3 post-Spat decision and user approval.

### REVISION 3 — true 3-board give at var125=3 verified live; 2.8 SEL-7 tile exists (static); 2.14 exit question ANSWERED — no vanilla exit (~04:50 EST main agent + (b)+(c) trace, reconciled by this driver run)

- **TRUE 3-BOARD GIVE AT var125=3 → 6 VERIFIED LIVE (main agent,
  ~04:50 EST).** FLAG168 set via the CORRECT byte `0x03002185`,
  FLAG160=0, all three boards + strap at var125=3 → **var125=6 (3+3)**.
  This is the optimal-route case (the driver's corrected probe had
  shown 3 boards at var125=4 → 7). A single 3-board give at var125=3
  reaches the 2.8 gate's requirement directly — no second give needed,
  and board respawn (confirmed NO) is irrelevant for the gate.
- **2.8 SEL-7 TILE EXISTS (static, `(b)+(c)` trace
  `sunny_28sel7_214exit_trace_2026-11-12.md` §1).** Feet/ACTION tile
  `0x0007` at (20–22, 26–28) in attr blob `0x08295eb8`, installed
  unconditionally by OP35 `@0x0805f6a8`; feet SWITCH n=12 `@0x0805ec59`,
  SEL-7 → handler `0x0805ed9b` → 4-item menu → item 4 → LOAD scene 10
  (world map), no flag gate. The earlier live "no SEL-7 tile" claim is
  contradicted — the dump must have missed it (blob vs live map, or the
  dump bounding box). **The 2.8 return leg IS vanilla-viable — LIVE-VERIFIED
  this driver run (~05:40 EST):** QS7 (2.8, var125=7, FLAG472=1,
  FLAG137=0, learned 82) → pin (21,27) dir=1 → X → pc 0x0805eda1
  (SEL-7 handler) → 4-item menu (Hamha/Hif-hif/Tack-Q/Digdig) → item 4
  (Down to Digdig, X) → LOAD scene 10 → world map (scene 10, sub 3,
  pc 0x080cfe34, properly initialized). Menu nav gotcha: `key k` taps
  mostly MISSED (only 1 of 5 registered); 0.4s Down holds moved exactly
  one row each. The var15 holder was re-unregistered before the LOAD
  (unregister_keepvar15_drv2) — the world map initialized cleanly.
  QS4 restored after (wild-619 b9056990, 6/19 pc 0x080c5c7f).
  The top-section "2.8 has NO SEL-7 tile" bullet is corrected above.
- **2.14 POST-GIVE EXIT — QUESTION (c) ANSWERED: NO VANILLA EXIT
  (`sunny_28sel7_214exit_trace_2026-11-12.md` §2, net verdict).** At
  var125≥2 the entry dispatcher (`0x080673ac`) selects reclist
  `0x080674e0` (Panda only, ent 28 SEL-7 ×2); ent 19 (Pakapaka) and ent
  16 (Hamigos) are not installed. The destination menu is dead
  (`[0x03002c40]=4` has no writer anywhere in the ROM — 191-literal
  census); 2.15 is a dead end; SEL-1/SEL-8 menus are word-use CALLs
  only. **Net verdict: NO VANILLA ROUTE 2.14 (post-give) → 2.7 → 2.8
  → 2.14.** The player can reach var125=6 but cannot leave 2.14 to
  reach the minecart/2.8. **USER DECISION REQUIRED** — fix options
  (all ROM interventions): (1) add ent 19 to the var125≥2 reclist
  (Pakapaka available again); (2) add a writer of 4 to `[0x03002c40]`
  (destination menu works); (3) add a new RELOAD edge from 2.14.
- **Status of the gate:** the item mechanism is now fully traced
  (boards + strap + Sunny Peak access + Spat defeated, via the
  post-Spat Boss's board). The remaining unknown is NOT a tracing gap
  — it is the user's choice of ROM intervention for the 2.14 exit.
  Recommendation (a) as the interim encoding stands, to be applied
  once the user decides the intervention; the full gate (b)/(c) still
  needs the board-3 post-Spat decision (now answered: board 3 IS
  post-Spat in vanilla) and user approval. Option (d) stays closed.
- **QS7 (ba147f9d)** holds the post-gate 2.8 state (var125=7) for the
  live SEL-7-tile verification; QS4/QS1 = wild-619 b9056990 (safe
  lineage) remain the restore point.

### REVISION 2 — board-respawn trace reconciled (~04:30 EST, same run)
- **No board respawns** (`board_respawn_trace_2026-11-12.md`): Sandy is
  a FLAG404 one-shot (tile removed via blob-select); Boo is a var165
  stage counter (post-give entry chain parks var165=3 → FLAG188 item);
  Boss's is a FLAG466 one-shot. The trace's §5 arithmetic rested on the
  buggy +2 rule and is corrected in its reconciliation addendum:
  **any split of the 3 boards across gives totals +3 → var125=6** —
  there is no "1+1+1 only" constraint and no "give all 3 at once =
  soft-lock" trap (that is the optimal play).
- **Hamtast is vanilla-reachable but only post-Spat:** the Boss's board
  (1/1) requires FLAG400==1, whose only reachable writer is the Spat
  final fight (`0x080ca9f8`), plus Rubrub learned (FLAG126). The gate
  should therefore be on (3 boards + strap + Sunny Peak access **+
  Spat defeated**). The board-3 post-Spat question (caveat 1 above) is
  now answered by the trace: board 3 IS post-Spat in vanilla.
- 7-via-a-give remains impossible in vanilla (reaching var125=4 consumes
  ≥1 board, so at most 2 can be held there) — the only route to 7 is the
  2.8 gate from 6. The §6.4 residual assumption (board-only single give
  +1) is confirmed by this run's corrected probe (3-board board-only
  give at var125=4 → +3).
