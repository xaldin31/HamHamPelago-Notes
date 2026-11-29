# Flag332 trigger trace — Sunny Peak 2/11 (2026-11-09)

**Task:** find what reaches `SETFLAG flag332=1` at **0x08063005** in Sunny Peak 2/11.
**Method:** static only (hamtools walker + raw-byte verification + Capstone). No emulator, ROM, or repo touched.
**Base ROM:** `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (file offset = GBA addr − 0x08000000).
**Probes:** `flag332_a.py`, `flag332_b.py`, `flag332_c.py`, `flag332_d.py`, `flag332_e.py` in `~/workspace/hamtaro/`.

## Verdict (high confidence)

**flag332 is the tail of the Offdoff lesson (word 62), NOT the Blushie lesson.**
The trigger is the **SEL-7 tile in 2/11** (rows 26–29, cols 26–34; NPC ent 26 at (28,33)),
armed by **var38==2**, reached by picking **item 5 (Heyhoo, word 48)** in the 6-item
word menu. The lesson runs (var118=62 → 1-item menu [62] → cutscene tail) and ends with
`SETVAR var38=3` + `SETFLAG flag332=1`.

flag332's full natural chain (all static, high confidence except where noted):

```
2.17  Mega-Q chain (var37==5 entry): Putput lesson arm 0x08068b95
        -> SETVAR var38=1 at 0x08068bea
2.11  entry with var38==1 (and flag459==1): cutscene 0x0806283c
        -> SETVAR var38=2 at 0x080628a8
2.11  SEL-7 tile, var38==2: 6-item menu [1,2,3,4,48,0] -> item 5 (Heyhoo)
        -> Offdoff lesson (SETVAR var118=62 at 0x08062e07; skipped if flag132 set)
        -> 1-item menu [62] -> cutscene tail
        -> SETVAR var38=3 + FLAG332=1 at 0x08063001 / 0x08063005
1.3   SEL-4/SEL-5, var133<4, flag332==1, flag399==1 -> Lookie menu -> flag163=1, flag332=0
        (already traced in sesame_step2_trace_2026-11-09.md; not re-traced here)
```

## 1. The SETFLAG site and its immediate context (high)

Raw bytes verified by direct read:

| Address | Bytes | Decoded |
|---|---|---|
| 0x08063001 | `2d 26 00 03` | `SETVAR var38=3` (SETVAR op 0x2d; idx u16 LE @+1 = 0x0026 = 38; value u8 @+3 = 3) |
| 0x08063005 | `46 4c 01 01` | `SETFLAG flag332=1` (SETFLAG op 0x46; flag u16 LE @+1 = 0x014c = 332; value u8 @+3 = 1) |

flag332 byte = 0x03002170 + (332>>3) = **0x03002199**, mask = 1<<(332&7) = **0x10**.

After the SETFLAG: op 0x06, then `JMP 0x0806260c` (2/11 main loop). The tail is a straight-line
sequence with no further gates.

## 2. The path into the tail: Offdoff lesson arm (high)

The SETFLAG is reached from the lesson arm via a confirmed junction:

- `0x08062f85` ← referrer `0x08062f7f` (single referrer; the dump from 0x08062f7f flows
  continuously through TEXTs/CALLs to `0x08062ff3` → `SETVAR var38=3` → `FLAG332=1`).
- The lesson arm itself, from the SEL-7 item-5 target **0x08062ccc**:
  - `0x08062df6  BRFLAG flag132 sense=1 -> 0x08062e41` — skips ONLY the lesson block if
    Offdoff is already learned; the rest of the cutscene (including flag332) still runs.
    **flag332 is set even if Offdoff is already learned** (the 0x08062e41 skip target
    rejoins the identical sequence: PLACE ent 29 (0,0), CALL, TEXT, 1-item menu [62], …).
  - `0x08062dfe  FLAG233=1`
  - `0x08062e02  CALL 0x084aadf7` (generic lesson sub)
  - `0x08062e07  SETVAR var118=62` — the only var118=62 in the 2/11 region
    (the other ROM hit at 0x0804daf9 is in the 1.1/tutorial region).
  - TEXTs, then `0x08062e7c  1-item menu [62]` (forced pick of Offdoff itself),
    `SWITCH n=1 -> 0x08062e8c`, more TEXTs, `0x08062f85` → … → `0x08062ff3` →
    `SETVAR var38=3` → `FLAG332=1` → `JMP 0x0806260c`.
- The path from the lesson to flag332 is continuous (junction confirmed by referrers:
  `0x08062f85 ← 0x08062f7f`; `0x08062ff3 ← 0x08062fed`).

## 3. The trigger: SEL-7 handler (high)

2/11 main-loop SWITCH at **0x0806263e, n=8**:

| SEL | Target | Content |
|---|---|---|
| 1 | 0x08062709 | — |
| 2 | 0x0806270f | — |
| 3 | 0x0806272a | — |
| 4 | 0x08062745 | — |
| 5 | 0x08062760 | — |
| **6** | **0x080627a8** | **Blushie menu [1,2,3,4,13,0]** |
| **7** | **0x080627d7** | **Offdoff handler** |
| 8 | 0x08062815 | 4-item menu [1,2,3,4] |

SEL-7 handler at **0x080627d7**:

- `BR var38==2 -> 0x080627e6` (OP45, then **MENU [1,2,3,4,48,0]** at 0x080627ec,
  items @0x0806360f, pred @0x08063644, `SWITCH n=6` at 0x080627f6 →
  `[0x0806296a, 0x08062974, 0x0806297e, 0x08062988, 0x08062ccc (item 5, Heyhoo),
  0x08063048 (item 6, word 0 → CALL 0x0805ec0c, JMP main loop — cancel/back path)]`).
- If var38 != 2 → `JMP 0x080626da` (OP45 + generic 4-item menu [1,2,3,4]).
- **The Heyhoo menu only appears when var38==2.** Raw bytes of the MENU at 0x080627ec
  verified: `24 06 0f 36 06 08 44 36 06 08` (count 6, items @0x0806360f, pred @0x08063644);
  items bytes @0x0806360f = `[1, 2, 3, 4, 48, 0]`.

### Tile and NPC (high)

- SEL-7 tile block: **rows 26–29, cols 26–34**, attr value **0x0007** (plain interaction tile —
  **A-press**, NOT an AUTO/step-on tile; contrast 2/18 SEL-10 attr 0x040a).
- NPC: **ent 26 at tile (28,33)**, placed by the room-setup placement fragment:
  `0x080634d2  PLACE ent=26 tile=(28,33)` (raw `0f 1a 01 72 e0 00 f8 ff 08 01 2c 47 6b 08`),
  in fragment 0x080634c4, called from room setup at **0x080631ce** (`CALL 0x080634c4`).
  Ent 26's placement has no var38/var41 gate inside the fragment (the gates after it —
  BRFLAG flag723, BR var41==4 — affect ents 32/31, not ent 26). Exactly one PLACE ent 26
  exists in the 2/11 region.
- Trigger (medium-high, by analogy to the Blushie SEL-6 A-press tile and the Pakapaka
  SEL-9 A-press on ent 19): **A-press while standing on the SEL-7 tile / facing ent 26
  at (28,33)**. Whether it is an A-press tile vs an AUTO step-on tile is NOT directly
  confirmed from the handler code (the main-loop SWITCH dispatches SEL from the
  interaction system, OP21/OP41), but the attr value 0x0007 (vs 0x040n for AUTO tiles)
  and the Blushie precedent make A-press the live trigger to try first.

### Menu pred table (medium)

- SEL-7 menu pred @0x08063644 (6 items × 2-byte entries): items 1–4 = (0x00, 0x1a),
  item 5 = (0x76, 0x3e), item 6 = (0x76, 0x5e). Byte 0x76 = 118 = Heyhoo learn flag
  (48+70). The SEL-6 menu pred (@0x08063618) has item 5 = (0x53, 0x3e) where 0x53 = 83 =
  Stickie learn flag (13+70); the normal 4-item menu pred (@0x084aab54) is all (0x00, 0x1a).
- The pred format itself is NOT fully decoded (byte1 values 0x1a=26, 0x3e=62, 0x5e=94 are
  unexplained — 0x3e=62 matches the Offdoff word id for SEL-7 item 5 but is 62, not 60
  (Blushie), for SEL-6 item 5), so the **Heyhoo-learned requirement rests on the byte
  match, not on a decoded pred handler**. Practically: verify FLAG118 (Heyhoo learned;
  byte 0x0300217E mask 0x40) before picking item 5. See §7 for the live menu-substitution
  anomaly, which may also affect this menu.

## 4. var38 state machine (high)

var38 writers (complete, per stage_var_census_2026-11-09.md, re-verified here):

| Writer | Address | Context |
|---|---|---|
| `SETVAR var38=1` | **0x08068bea** (2.17) | Mega-Q chain tail (see §5) |
| `SETVAR var38=2` | **0x080628a8** (2.11) | var38==1 entry cutscene tail |
| `SETVAR var38=3` | **0x08063001** (2.11) | Offdoff lesson tail (this trace) |

var38 readers: `BR var38==1` at 0x08062602 (2.11 entry); `BR var38==2` at 0x080627d7
(SEL-7 handler) and at 0x08063582 (setup sub).

### var38==1 entry cutscene (high)

In the room-entry path, before the main loop at 0x0806260c:

- `0x08062602  BR var38==1 -> 0x0806283c`.
- Cutscene 0x0806283c: PLACEs ent 11 at (0,0) [despawn/hide] and ent 22 at (37,20),
  CALLs 0x084ac1dc / 0x084ac209 / 0x084b196d, then **`SETVAR var38=2` at 0x080628a8**,
  `JMP 0x0806260c` (main loop).

### flag459 first-entry subtlety (high — new finding)

- `0x080625fa  BRFLAG flag459 sense=0 -> 0x080628b1` (first-visit setup block).
- The 0x080628b1 block: PLACE ent 13 at (24,8) and ent 21 at (24,8) (the Blushie NPCs),
  SETWORDVAR var55=90, SETVAR var228=21 / var232=7 / var231=2, TEXT 0x08475751,
  PLACE ent 11 at (0,0), then **`FLAG459=1` at 0x08062961**, `JMP 0x0806260c` (main loop).
- **It does NOT rejoin the var38==1 check at 0x08062602.** So on the FIRST entry to 2/11
  (flag459==0), the setup runs and the var38==1 cutscene does NOT run on that entry.
  On SUBSEQUENT entries (flag459==1), the entry path falls through to the var38==1 check.
  **Live consequence:** if flag459==0 on entry, the operator must enter 2/11 twice
  (or verify flag459 is already 1) before the var38==1 cutscene can fire. In the
  worldmap-wild-entry lineage flag459 is very likely already 1 (2/11 was visited in
  normal play), but verify it live (flag459 byte = 0x03002170 + 57 = 0x030021A9,
  mask 1<<(459&7) = 0x08).

### Second var38==2 reader (high)

Setup sub at **0x08063582** (CALL 0x08063216 from 0x0806357d; also referrers 0x08063561,
0x08063578): `BR var38==2 -> 0x08063591`, then `BR var41==4 -> 0x080635a9` (skip);
else `PLACE ent 22 at (34,20)`. I.e. when the Offdoff chain is armed (var38==2) but the
Offdoff lesson is not yet done (var41!=4), ent 22 is placed at (34,20). (Ent 22 is also
placed at (37,20) by the var38==1 cutscene.) Ent 22's NPC identity is not pinned by
this trace; it is a chain-state marker, not the lesson trigger.

## 5. var38=1 writer: 2/17 Mega-Q chain (high for the writer; medium for the entry trigger)

- Writer verified: **0x08068bea `SETVAR var38=1`** (raw `2d 26 00 01`), referrer 0x08068be6.
- It sits in the arm at **0x08068b95** (a SWITCH n=2 target at 0x08068b86):
  CALL 0x084aebaa, CALL 0x084b499f, TEXT 0x084778b7, FLAG233=1, CALL 0x084aadf7,
  **`SETVAR var118=61` at 0x08068bbb** (word 61 = **Putput**, flag 131), CALL 0x080d01c4,
  `SETVAR var41=3` at 0x08068bcd, CALL 0x08068d9f, CALLs, TEXT 0x08471917,
  `FLAG233=0` at 0x08068be6, `SETVAR var38=1` at 0x08068bea, `JMP 0x08068c90`.
- So var38=1 is the tail of the **Putput lesson** (word 61) inside the 2/17 Mega-Q chain,
  not of the Mega-Q lesson itself (var118=68 at 0x08068c5a, reached via the 0x08068c43 path).
- Stage-var context (stage_var_census_2026-11-09.md, re-verified by byte scan):
  `SETVAR var37=3` exists at **0x080683da** (2.17); `SETVAR var37=5` at 0x080680be,
  0x08068159, 0x08068905, 0x080696ed, 0x0806a6e3. The Mega-Q window is var37==5
  (hold Up when entering 2/17; Mega-Q flag12 is a live-input spin-wait, not a gate —
  lesson_gates_hypotheses_2026-11-09.md).
- **Gap (medium):** the exact 2/17 dispatch that reaches the 0x08068b95 arm (which menu
  pick / tile / NPC) is NOT fully traced here — the arm is a SWITCH n=2 target and its
  selector was not decoded. The natural-chain claim "2/17 Mega-Q chain → var38=1"
  rests on the census + the writer's position in the chain, not on a traced 2/17 trigger.
  A live 2/17 attempt (or a follow-up trace of the 2/17 dispatch) is needed to close it.

## 6. Blushie relationship: INDEPENDENT handlers, shared room (high)

Blushie (SEL-6) and Offdoff (SEL-7) are **independent handlers sharing the room; no
ordering dependency**:

- Blushie: SEL-6 handler 0x080627a8 → MENU [1,2,3,4,13,0] at 0x080627ae
  (items @0x080635f9, verified raw `[1, 2, 3, 4, 13, 0]`; pred @0x08063618) →
  item 5 (Stickie) → 0x080629fa → CALL 0x084aef7a (shared dialogue sub; referrers at
  0x08058e57, 0x080629fa, 0x0806f93c, 0x08073d0f, 0x0809cf56, 0x0809cda2, 0x080caa6f,
  0x080caaaa — NOT Blushie-specific) → SEL=VAR419 → SWITCH n=3 at 0x08062a0c →
  [0x08062a1a (VAR419 0/1, lesson arm), 0x08062aa4 (VAR419 2, FLAG698 arm),
  0x08062b35 (VAR419 3, FLAG698 arm)].
- Offdoff: SEL-7 handler 0x080627d7 → var38==2 gate → item 5 (Heyhoo) → lesson → flag332.
- **No var38 gate on Blushie; no var419 gate on Offdoff.** The only shared state is var41
  (3 after Blushie at 0x08062a70, 3 after Putput at 0x08068bcd, 4 after Offdoff at
  0x08062e20 — var41 is a generic lesson-completion marker, not a cross-lesson gate).
- The var38==1 entry cutscene does not touch Blushie content. The flag332 trigger is
  "part of the 2/11 content" only in the loose sense (same room), NOT part of the
  Blushie lesson chain.
- The flag459 first-visit setup DOES place the Blushie NPCs (ent 13/21 at (24,8)) —
  that is the only structural link between the two chains, and it is room setup, not
  a lesson gate.

### Blushie lesson arm detail (high, for the live-anomaly context in §7)

Lesson arm at **0x08062a1a** (reached at VAR419∈{0,1} — VAR419=0 falls through the
SWITCH to 0x08062a1a; VAR419=1 takes target[0]=0x08062a1a):
CALL 0x080633c5 (shared sub: `BR VAR419>=2 -> RETURN`, else op 0x1c), TEXT 0x08475415,
CALL 0x084ac224, TEXT 0x0847541f, `BRFLAG flag130 sense=1 -> 0x08062a91` (skip lesson if
already learned), FLAG233=1, CALL 0x084aadf7, `SETVAR var118=60` at 0x08062a57,
CALL 0x080d01c4, `SETVAR var41=3` at 0x08062a70, CALL 0x08063063 (scene-setup ops +
CALL 0x084a9f14), CALLs, TEXT 0x084718f3, JMP main loop.
**Unlike Offdoff, the Blushie arm has NO 1-item word-pick menu [60]** — the FLAG130 set
site inside the arm is not identified (candidates: CALL 0x080d01c4 at 0x08062a66, or the
generic lesson sub 0x084aadf7). Open gap (low).

VAR419==1 arm at 0x08062aa4 and VAR419==2 arm at 0x08062b35 both set **FLAG698=1**
and do NPC placement (ent 9/11 despawn; ent 28 at (25,2)) — **no lesson**. So once
VAR419 reaches 2, the Blushie lesson is no longer reachable via the item-5 pick.

## 7. Live anomalies that qualify the static picture (parent's live attempt, 2026-11-09 17:45–17:49 EST)

The parent attempted Blushie live (entered 2/11 via var15=11; prerequisites VAR419=0,
FLAG130=false, FLAG83 Stickie=true, learned_count=23; pinned SEL-6 tile (26,8);
2s A hold opened the menu at pc 0x080627af, mode 2). Two anomalies vs the static decode:

1. **Menu items live were [1,2,3,4,5,0] (words 1–5), NOT [1,2,3,4,13,0].**
   The ROM items table @0x080635f9 is verified `[1, 2, 3, 4, 13, 0]`, and the menu that
   opened is at pc 0x080627af = MENU+1 of the 0x080627ae menu — so the live menu's
   5th item was **Smoochie (word 5)**, not Stickie (13). The menu builder
   (0x080084dc, called by the MENU handler at 0x08002e10 with (count, items, pred))
   must substitute/replace items at runtime via the pred table. The pred format is
   not decoded, so the substitution rule is unknown. **Hypothesis (medium):** the
   var15-router entry skips scene setup (CALL 0x084a9f14 and ops 0x17/0x15/0x14/0x16/0x3f)
   that the menu pred depends on, so router-entered menus can differ from
   normally-entered ones. Unverified.
2. **Picking item 5 advanced VAR419 0→1 but did NOT set FLAG130.**
   No SETVAR var419=1 exists anywhere in the ROM (byte-scan verified; the only op-0x2f
   var419 write is at 0x0836ce35, outside scene 2), and no op in the 2/11 Blushie path
   (item-5 arm, lesson arm, shared sub 0x080633c5, CALL 0x084aef7a, CALL 0x08063063)
   writes VAR419=1. The increment mechanism is **unresolved** (only un-decoded writer
   candidate in the path: the NATIVE 0x08049400 at 0x08062a02, between the SEL=VAR419 op
   and the SWITCH). The pick DID reach the item-5 arm (VAR419 is that arm's selector),
   but the lesson did not complete (FLAG130 false). The SEL-6 tile does not re-trigger
   the menu after the pick. Checkpoint `sunny-211-var419-1-2026-11-09.State` md5 5989696f
   (2/11, VAR419=1).
3. **Consequence for flag332:** the SEL-7 menu may show the same substitution live
   (item 5 might not be Heyhoo=48). **Do NOT blind-pick item 5 in the SEL-7 menu —
   dump the RAM item table (0x030007b0) at menu-open time first.** And the Blushie
   lesson via the SEL-6 tile is NOT verified; it has two live anomalies to resolve
   before any further Blushie attempt.

## 8. Live verification sequence for flag332

Starting point: a 2/11 entry via the var15=11 router (proven live 2026-11-09;
holder `keep_var15_11.lua`, world-map cursor to Sunny Peak, A-press → RELOAD 11).
All flag/var addresses below are live RAM (BizHawk "System Bus" domain).

### Pre-flight (one-shot reads, fresh filenames)
- var38 (0x020039B6) — must be **2** before the SEL-7 menu will appear.
- flag459 (byte 0x030021A9, mask 0x08) — must be **1** for the var38==1 entry cutscene
  to have run; if 0, re-enter 2/11 once (see §4).
- FLAG118 Heyhoo learned (byte 0x0300217E, mask 0x40) — must be **1** (pred gate, medium).
- FLAG132 Offdoff learned (byte 0x03002180, mask 0x10) — expect **0** (lesson not yet done);
  if 1, flag332 can still be set (the flag132 skip rejoins the tail — §2), but the lesson
  block is skipped.
- FLAG312 (Pashmina, byte 0x03002197 mask 0x01) — informational only; not a gate here.

### Path A — natural chain (preferred; proves the whole chain)
1. **2/17 first:** enter 2/17 (var15=17 router, or walk 2/11→2/17 — note the walking
   route resets to title at Leg 2 in this lineage; the router is the reliable entry).
   Enter with var37==5 (Mega-Q window; hold Up on entry). Complete the Putput lesson
   arm (0x08068b95) — **gap:** the exact 2/17 dispatch to that arm is not traced (§5);
   verify var38==1 (0x020039B6) after the 2/17 lesson. If var38 is still 0, the arm
   was not reached — do not proceed to 2/11.
2. **Enter 2/11** (var15=11 router). If flag459==1 and var38==1, the entry cutscene
   (0x0806283c) plays and sets var38=2. Verify var38==2 after entry. If var38 is still 1,
   check flag459 (§4) and re-enter.
3. **SEL-7 tile:** go to rows 26–29, cols 26–34 (ent 26 stands at (28,33)). Pin onto
   the tile (e.g. (28,28) or directly adjacent to ent 26), pin OFF, then **A-press
   (2s hold — the proven selection method for these invisible menus)**.
   Expect: menu opens, pc parks at 0x080627ed (MENU+1), mode=2.
4. **Verify the live menu items BEFORE picking:** dump the RAM item table at 0x030007b0
   (6 entries × 12 bytes). Expect [1,2,3,4,48,0]. If item 5 is not 48 (Heyhoo), STOP —
   the §7 substitution is in play; dump the table + pred + VAR419/flag132/var41 and
   report before picking.
5. **Pick item 5 (Heyhoo):** one Down-tap sequence to cursor row 4 (item 5) with quick
   0.15s taps (1 spot per tap), then a 2s A hold to select. The Offdoff lesson runs
   (var118=62; TEXTs; 1-item menu [62] — pick Offdoff with a 2s A hold).
6. **Verify:** flag332 byte **0x03002199 mask 0x10 == 1**; var38==3 (0x020039B6);
   FLAG132 (Offdoff learned) byte 0x03002180 mask 0x10 == 1 (if the lesson block ran).
   Then **save immediately** to a named checkpoint (e.g.
   `sunny-211-flag332-done-2026-11-09.State`, md5-verify, update `current_state.txt`).
7. Proceed to Clubhouse 1.3 for flag163 (already traced; needs flag399==1 as well —
   flag399 is set at 0x08069bec in 2/18 via the decoy menu item-1 arm).

### Path B — injection shortcut (test-only; isolates the SEL-7 menu)
If Path A's 2/17 leg is blocked, inject var38=2 directly (one-shot Lua,
`memory.write_u8(0x020039B6, 2)`, fresh filename) after entering 2/11, verify the
write, then run steps 3–6 above. This tests the SEL-7 menu → lesson → flag332 leg
without the 2/17 chain. (Injection of chain state for verification is within the
2026-11-08 user-approved injection scope; the natural chain still needs Path A for
a full proof.)

### Do NOT
- Do not pick item 5 in the SEL-7 menu without verifying the live item table (§7).
- Do not expect the SEL-7 tile to fire by stepping onto it — it is an A-press tile
  (attr 0x0007), not AUTO.
- Do not confuse this with Blushie (SEL-6): the two lessons are independent (§6), and
  the Blushie live anomalies (§7) do not block flag332 — but they do warn against
  blind menu picks in router-entered 2/11.

## 9. Open questions

1. **SEL-7 menu pred format** (medium): byte1 values 0x1a/0x3e/0x5e unexplained; the
   Heyhoo-learned gate rests on the 0x76 byte match. The live substitution (§7) may
   be a pred effect — decoding the pred handler (0x0800810c) and the menu builder
   (0x080084dc) would resolve both.
2. **2/17 dispatch to the Putput/var38=1 arm** (medium): the 0x08068b95 arm is a SWITCH
   n=2 target; its selector and the tile/NPC that reaches it are not traced.
3. **VAR419 0→1 increment mechanism** (low): no script writer found; only candidate is
   NATIVE 0x08049400 (0x08062a02). Does not block flag332.
4. **Blushie FLAG130 set site** (low): no 1-item menu [60] in the Blushie arm (unlike
   Offdoff's [62]); candidates CALL 0x080d01c4 / lesson sub 0x084aadf7. Does not block
   flag332.
5. **Ent 22 identity** (low): repositioned by the chain ((37,20) after the var38==1
   cutscene; (34,20) while var38==2 and var41!=4). Not the lesson trigger.

## 10. Probes and verification

- `flag332_a.py` — SETFLAG site, SEL-7 handler, var38==1 entry cutscene, main-loop SWITCH.
- `flag332_b.py` — Offdoff lesson arm (0x08062ccc → 0x08062f85), Blushie arm, SEL-6/SEL-7
  menus + pred tables, var38 writer/reader census.
- `flag332_c.py` — lesson-arm → flag332 junction (0x08062f7f → 0x08062ff3), SEL-7/SEL-6
  handler re-decode, ent-26 placement search.
- `flag332_d.py` — referrers; ent-26 placement fragment (0x080634c4); flag459==0 entry
  setup (0x080628b1) and its non-rejoin of the var38 check; junction re-confirmation;
  2/17 Mega-Q context around the var38=1 writer (0x08068b80 → 0x08068c5a).
- `flag332_e.py` — Blushie lesson arm (0x08062a1a), VAR419==1/2 arms, shared sub
  0x080633c5, CALL 0x084aef7a target, var419-write scan, placement-fragment referrers.

Key raw-byte verifications (all by direct ROM read):
- 0x08063001 `2d 26 00 03` (SETVAR var38=3); 0x08063005 `46 4c 01 01` (SETFLAG flag332=1).
- SEL-6 MENU @0x080627ae `24 06 f9 35 06 08 18 36 06 08`, items @0x080635f9 `[1, 2, 3, 4, 13, 0]`.
- SEL-7 MENU @0x080627ec `24 06 0f 36 06 08 44 36 06 08`, items @0x0806360f `[1, 2, 3, 4, 48, 0]`.
- SETVAR var419=1: **no hit** in the whole ROM (byte scan `2d a3 01 01`).
- SETVAR var37=3: 0x080683da, 0x08193ec7. SETVAR var37=5: 0x080680be, 0x08068159,
  0x08068905, 0x080696ed, 0x0806a6e3.

Confidence key: **high** = raw bytes + walker junctions + referrer census all agree;
**medium** = one line of evidence (byte match, analogy, or an un-decoded selector);
**low** = unresolved gap, stated as such.
