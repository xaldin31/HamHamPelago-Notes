# Hamtast var125=1→2 Trigger Trace — 2026-11-11

**Task:** Static-only trace of how byte var125 (RAM 0x02003A0D) goes 1→2 in Sunny Peak room 2.14, for the Hamtast word (67, FLAG137) lesson chain. Starting state (per task): var125=1, var416=3, FLAG137=0, FLAG167=1, Hamtaro in 2.14. var125=0→1 was verified live (SEL-5 Hamigos ×2 → Spat cutscene → Patch A → feet SEL-6 (20,16) → shared fragment → CALL 0x08066781 → var125=1).

**Method:** hamtools `g11_lib.linear` script decoding + whole-ROM raw-byte u32 referrer scans + `g10_common.lz77` decompression of OP35 attr patches. No emulator, ROM file, repo, or live state touched.

**Confidence labels:** [verified] = confirmed by two independent methods or by raw bytes; [high] = single strong decode with consistent cross-checks; [medium] = plausible inference, one supporting datum; [low] = guess / untested; [open] = unresolved, needs a live probe.

**Headline result [verified]: the ONLY static path to var125=2 is SEL-4 (ent 19 talk) → menu item 5 Pakapaka (word 69) → fragment 0x08066355 → JMP 0x08066832 → long cutscene chain → SETVAR var125=2 → RELOAD 20.** SEL-7 (Panda talk) does NOT set var125=2 — the lesson sub sets var125=3, and only when var125==2 already. The Panda thank-you TEXT is in the var125=1 fragment, not the var125=2 fragment.

---

## (a) Fragment 0x08066980 — full decode [verified]

```
0x08066980: SETWORDVAR var36=56
0x08066985: SETWORDVAR var37=144
0x0806698a: CALL 0x084aca30
0x0806698f: CALL 0x084ad16f
0x08066994: op 0x10 (6 bytes)
0x0806699a: op 0x02 (3 bytes)
0x0806699d: CALL 0x084a9fcc
0x080669a2: SETVAR var125=2
0x080669a6: RELOAD 20
```

The fragment is 9 ops, terminal (ends in RELOAD 20 — reloads room 2.20; no RET). It is the tail of a much longer fall-through chain that starts at 0x08066832 (see §b). The two CALLs (0x084aca30, 0x084ad16f) and op 0x10 / op 0x02 are animation/placement setup; the load-bearing ops are SETVAR var125=2 followed immediately by RELOAD 20.

**var125 SETVAR census [verified — full-ROM scan for bytes `2d 7d 00 XX`]: exactly 5 sites, no others.**
| Value | Address | Fragment |
|---|---|---|
| var125=1 | 0x08066798 | var125=1 fragment 0x08066781 (shared-fragment CALL target) |
| var125=2 | 0x080669a2 | fragment 0x08066980 (this section) |
| var125=3 | 0x08066a08 | lesson sub 0x080669a8 |
| var125=8 | 0x08066af6 | lesson sub, var125==7 lesson branch |
| var125=7 | 0x08066c88 | 2.8 entry gate 0x08066c54 |

There is exactly ONE var125=2 setter in the ROM. Any route to var125=2 must pass through 0x08066980.

**The Panda thank-you TEXT (0x08476b58) is NOT in this fragment [verified].** It is in the var125=1 fragment 0x08066781, at 0x08066827 (CALL 0x084b46d9; TEXT 0x08476b58; op 0x19; op 0x3d; RET op 0x1f at 0x08066831). The var125=1 fragment ends with RET (op 0x1f, 1 byte) and returns to the shared fragment 0x08065fec, which JMPs to the main loop. So var125=1 (thank-you cutscene) and var125=2 are **two separate steps with a main-loop return in between**, not one continuous cutscene. The live var125=1 read (var125=1, not 2) is consistent with this.

---

## (b) Caller table for 0x08066980 [verified]

**Direct u32 referrers to 0x08066980: ZERO.** The u32 `80 69 06 08` does not appear anywhere in the ROM. 0x08066980 is reached **only by fall-through** from the chain that starts at 0x08066832.

| Step | Address | Mechanism | Evidence |
|---|---|---|---|
| 1. Menu pick | SEL-4 SWITCH table entry [4] | SWITCH dispatch (SEL=4, item 5) | u32 `55 63 06 08` appears exactly once in ROM, in the SEL-4 SWITCH table at 0x08065f22 (table entry [4]); prev byte 0x08 = high byte of preceding target 0x080662be |
| 2. Fragment | 0x08066355 | SEL-4 item-5 handler | Sets word vars 34–39, var225=1, var226=4; op 0x26 ×2; OP05; BR var225>=1 / BR var226>=1 loops; CALL 0x084b0014; SETWORDVAR var42=40; op 0x10; op 0x02; NATIVE 0x0801183d; CALL 0x084ac149; **JMP 0x08066832** |
| 3. JMP | 0x080663ba | op 0x0c JMP, target u32 at +1 | Raw bytes `0c 32 68 06 08`; sole u32 referrer to 0x08066832 in the ROM (1 hit) |
| 4. Chain | 0x08066832 → 0x08066980 | Fall-through (no exit) | 72 ops linearly decoded 0x08066832→0x080669a6; the ONLY control-flow op in the chain is BRFLAG flag135 → 0x080668e1, which jumps *forward inside the chain* (skips the Libert-T word-learn, see below); all op 0x3c ops are "wait" loops whose targets are themselves−1 (fall through once the animation condition clears) |
| 5. Setter | 0x08066980 → 0x080669a2 | Fall-through | SETVAR var125=2, then RELOAD 20 |

**What the 0x08066832 chain does (abridged, in order):** SETVAR var416=5 → placement/animation ops (op 0x10/0x02/0x0f/0x3e, OP06, OP05) → CALL 0x084b46d9 → TEXT 0x08476bab → op 0x19 → **BRFLAG flag135 sense=1 → 0x080668e1** → (flag135==0 path only:) CALL 0x084aadf7, NATIVE 0x0804cef5, FLAG233=1, SETVAR var118=65, op 0x0b, **CALL 0x080d01c4 (word-learn routine — learns word 65, Libert-T)**, CALL 0x08066ecd, FLAG233=0, CALL 0x084aae46, OP06 ×2, CALL 0x084b1c32, SETVAR var9=65, TEXT 0x08476c67d, op 0x19 → (0x080668e1:) CALL 0x084b46d9, TEXT 0x08476bc1, op 0x19 → SETWORDVAR var45 sequence with op 0x3c waits → SETWORDVAR var34=56, var35=144, var36=56, var37=120, SETVAR var225=2, var226=2, CALL 0x084acb3c, op 0x10, SETVAR var97=10, var98=24, SETWORDVAR var34=56, var35=144, NATIVE 0x08049e11 → **0x08066980: SETVAR var125=2, RELOAD 20.**

**Libert-T note:** the chain teaches Libert-T (word 65, FLAG135) via CALL 0x080d01c4 — but only if FLAG135==0. In the current lineage all 86 words are learned, so FLAG135=1 and the BRFLAG flag135 jumps over the learn. The chain then proceeds to var125=2 regardless. So the redundant learn is a non-issue here; the chain is effectively "Panda bridge cutscene → var125=2 → 2.20."

**SEL-4 handler (0x08065ef3) [verified]:**
```
0x08065ef3: SETVAR var18=19
0x08065ef7: BR var416<4 -> 0x08065f2f        (menu SKIPPED if var416<4)
0x08065f01: CALL 0x084a9eee
0x08065f06: MENU count=6 items=[1,2,3,4,69,0] items@0x08067500 pred@0x08067506
0x08065f10: SWITCH n=6 targets=[0x080660cd, 0x0806619d, 0x08066200, 0x080662be, 0x08066355, 0x080663f0]
0x08065f2a: JMP 0x08065c6a (main loop)
```
Item 5 is word 69. **Correction to prior notes:** word 69 is **Pakapaka** (flag 139, "Bite"), not Mega-Q — per `words.json` (id 69, flag_id_int 139). The summary's "69=Mega-Q" is wrong. Word 65 is Libert-T (flag 135, "Freedom"); word 67 is Hamtast (flag 137). Pakapaka is learned in this lineage (learned_count=86), so item 5 renders as its name and CAN be picked. Item 6 (word 0) is the shared leave handler 0x080663f0.

**SEL-4 menu gate [verified, load-bearing]:** the BR var416<4 at 0x08065ef7 skips the menu entirely when var416<4. The menu opens only when var416>=4.

**var416 value — task discrepancy resolved [verified]:** the task states var416=3, but var416=4 is the authoritative value after var125=1, by TWO independent mechanisms:
- The var125=1 fragment sets var416=3 (@0x08066794) then var416=4 (@0x080667b3).
- The 2.14 entry helper 0x08066dfa: BR var125==1 → 0x08066e23, which is SETVAR var416=4; JMP 0x08066e49. (Entry with var125==0 sets var416=0; entry with var125>=2 takes the 0x08066e2c path, which sets FLAG723=1 iff FLAG472==1 AND FLAG165==0.)
So a live read should show var416=4, and the SEL-4 menu gate is satisfied. If a live read genuinely shows var416=3, treat it as transient (mid-fragment, before the 0x080667b3 write) and re-read after the fragment completes; do not attempt the SEL-4 menu until var416>=4 is confirmed. (If var416 were stuck at 3, the fallback is exit + re-enter 2.14 — the entry helper sets var416=4 when var125==1.)

---

## (c) SEL-7 handler decode (Panda / ent 28 talk) [verified]

**Handler 0x08065f87, raw bytes:** `2d 12 00 10 | 30 00 7d 00 02 00 9e 5f 06 08 | 22 20 75 06 08 c4 5f 06 08 | 1e ee 9e 4a 08 | 24 04 ...`
```
0x08065f87: SETVAR var18=16
0x08065f8b: BR var125==2 -> 0x08065f9e        (op 0x30, 10 bytes; type=0 byte-var, var#=125, value=2)
0x08065f95: op 0x22                            (9 bytes; predicate ptr 0x08067520, target 0x08065fc4)
0x08065f9e: CALL 0x084a9eee
0x08065f9f: MENU count=4 items=[1,2,3,4] items@0x084aab26 pred@0x084aab54
0x08065fa9: SWITCH n=4 targets=[0x080660f6, 0x080661a7, 0x08066229, 0x080662fc]
0x08065fbf: JMP 0x08065c6a (main loop)
```
(Note: the linear decoder's addresses for CALL/MENU are off by one vs the raw-byte parse above — the raw bytes are authoritative: CALL starts at 0x08065f9e, MENU at 0x08065f9f. The BR target 0x08065f9e is the CALL, i.e. the menu path.)

**Branches:**
- **var125==2 → jump to 0x08065f9e (MENU).** The op 0x22 predicate is skipped; the 4-item menu opens directly.
- **var125!=2 → fall through to op 0x22.** Predicate = FLAG165 OR FLAG166 OR FLAG167 OR FLAG168 (strap or any board; evaluator 0x0800810c, per the lever retrace).
  - **Predicate ACCEPTS → jump to 0x08065fc4:** `CALL 0x08066b19; JMP main loop.` No menu opens. 0x08066b19 is the give subroutine (see below).
  - **Predicate REJECTS → fall through to 0x08065f9e (MENU).**

**At var125==1 (current state) [verified]:** the BR var125==2 is NOT taken, so the op 0x22 predicate runs. FLAG167=1 (a board) is set, so the predicate **ACCEPTS → CALL 0x08066b19 → JMP main loop. The menu does NOT open.**

**Give subroutine 0x08066b19 [verified]:**
```
0x08066b19: CALL 0x084ac917
0x08066b1e: op 0x3b
0x08066b21: CALL 0x084b3fe5
0x08066b26: BRFLAG flag165 sense=1 -> 0x08066b68   (strap set → different path)
0x08066b2e: BR var125==5 -> 0x08066b50
0x08066b38: TEXT ptr 0x084770e8
0x08066b3e: op 0x19
0x08066b41: CALL 0x08066c9f
0x08066b46: CALL 0x08066c07                          (clear sub)
0x08066b4b: JMP 0x08066ba1
```
**Clear sub 0x08066c07 [verified]:** zeroes FLAG166, FLAG167, FLAG168 (each guarded by its own BRFLAG), then — only if FLAG165 (strap) was set — zeroes FLAG165 and sets FLAG472=1, FLAG723=1. Then CALL 0x084ac917, RET.

**HAZARD [verified — do not trigger SEL-7 at var125==1 with only a board]:** at var125==1 with FLAG167=1 and FLAG165=0 (no strap), triggering SEL-7 runs the give subroutine, whose clear sub zeroes FLAG167 **without** setting FLAG472/FLAG723 (those require FLAG165). The board flag is consumed and the minecart route's FLAG472 gate is never satisfied. The give step is designed for var125==3 (after var125=2→3 via the lesson sub), when the player holds boards+strap together. **Do NOT talk to Panda (SEL-7) while var125==1.** This is the single most important operational consequence of this trace.

**Does SEL-7 call 0x08066980 or 0x08066781? [verified] Neither.** SEL-7 calls 0x08066b19 (give sub) on the predicate-ACCEPT path, and the lesson sub 0x080669a8 on the menu item-1 path (via 0x080660f6 → CALL 0x080669a8 @0x08066113, sole caller). It never references 0x08066980 or 0x08066781.

**Lesson sub 0x080669a8 — var125 flow [verified]:**
```
0x080669a8: CALL 0x084b3fe5
0x080669ad: BR var125>=8 -> 0x08066afb
0x080669b7: TEXT ptr 0x0846c695
0x080669bd: op 0x10; OP05; op 0x3c (wait)
0x080669ce: BR var125==7 -> 0x08066a74        (lesson branch)
0x080669d8: NATIVE 0x08020769 (JNE) — 14 bytes: type=0, var#=125, value=2, target=0x08066a0d
           JNE: var125!=2 → jump 0x08066a0d; var125==2 → fall through
0x080669e6: BRFLAG flag118 sense=0 -> 0x080669f9
0x080669ee: TEXT ptr 0x08476c25; JMP 0x080669ff
0x080669f9: TEXT ptr 0x08476d40
0x080669ff: TEXT ptr 0x08476e50; op 0x19; SETVAR var125=3 @0x08066a08; RET (op 0x1f)
0x08066a0d: (var125!=2 path) BRFLAG flag118 sense=0 -> 0x08066a20; TEXT ptr 0x08476f0c ("not ready"); JMP 0x08066a26 — no var125 change, RET
0x08066a74: (var125==7 lesson branch) TEXTs 0x08477348/0x084773b4/0x084773c4; BRFLAG flag137 sense=1 -> 0x08066ae2;
           CALL 0x084aadf7; NATIVE 0x0804cef5; FLAG233=1; SETVAR var118=67; CALL 0x080d01c4 (word-learn — sets FLAG137, Hamtast);
           FLAG234=1; CALL 0x08066ecd; FLAG233=0; CALL 0x084aae46; OP06 ×2; CALL 0x084b1c32; SETVAR var9=67;
           TEXT 0x0846c67d; CALL 0x084b3fe5; TEXT 0x084773eb; SETVAR var125=8 @0x08066af6; RET
```
So the lesson sub sets var125=3 (from var125==2) and var125=8 (from var125==7, after teaching Hamtast). At var125==1 it shows a "not ready" dialogue (TEXT 0x08476f0c) and changes nothing. **SEL-7 + lesson sub can never produce var125=2.**

**SEL-7 menu item handlers (for completeness):** item 1 (Hamha) → 0x080660f6 → CALL lesson sub 0x080669a8, then BR var125>=7 → 0x08066140 else JMP main loop. Item 2 → 0x080661a7 (TEXT 0x0847709b, JMP main loop). Item 3 → 0x08066229 (TEXT 0x084770dc, JMP main loop). Item 4 → 0x080662fc (BR var125<7 → 0x080662be; TEXT 0x084774ac; JMP main loop). Only item 1 touches var125.

**SEL-7 trigger — how the player reaches the handler [medium/open, see §e]:** SEL-7 is SWITCH table entry [6] at 0x08065c99 (target 0x08065f87). The SWITCH dispatches on VAR96 (SEL register). VAR96 is set by OP41 from the **feet tile** or by the **interaction system** when the player faces an NPC and presses A.
- **Feet tile: NONE [verified].** The var125>=2 dispatcher patch (OP35 src 0x082ae7fc, decompressed 48×48) has **zero feet SEL tiles** (FACE SELs only: SEL-1 ×13, SEL-2 ×8, SEL-3 ×3). Patch A (src 0x082ae5c0) has feet SEL-6/9/10 only; Patch B has zero feet tiles; the base map has zero feet tiles. There is **no feet SEL-7 tile in any 2.14 map variant**. SEL-7 cannot be triggered by stepping.
- **NPC interaction (talking to Panda/ent 28): the only candidate mechanism [medium].** Panda (ent 28) is at (16,17), stacked with ent 16 (also (16,17)). Before var125=1, talking from (16,18) facing north dispatches ent 16 first (SEL-5), so SEL-7 is shadowed. After var125=1, the var125=1 fragment's RECORDS (recl_src 0x080674d4) and the dispatcher (var416==2 and var416==4 paths) install RECORDS 0x080674d4, which drops ent 16 — but the live observation is that talking from (16,18) then opens the **GENERIC menu (pc 0x08065E4B)**, not SEL-7. That means in the current visit, after ent 16 is dropped, **no NPC is dispatched from (16,18)** — either ent 28 has no interaction record consulted by the talk system, or the RECORDS drop only takes effect on re-entry (the already-placed ent 16 entity persists in the entity array until the room is reloaded, and the talk system reads the entity array, not the records).
- **Most likely resolution [medium, needs live test]:** re-enter 2.14 at var125>=2. On entry the dispatcher (0x080673a2: BR var125>=2 → 0x08067421) installs the var125>=2 OP35 patch + RECORDS 0x080674e0, which presumably place Panda (ent 28) as the talkable NPC at (16,17) with SEL-7 and no ent 16 to shadow it. Then talking from (16,18) facing north should trigger SEL-7. **But this is NOT verified statically** — my reclist dump produced garbage (wrong struct layout), so I could not confirm ent 28 is in reclist 0x080674e0 with SEL-7. Treat as a hypothesis for the live probe, not a fact.
- **Note:** the var125=1→2 step does NOT need SEL-7 at all (it needs SEL-4). The SEL-7 trigger only matters for the NEXT step (var125=2→3 via the lesson sub, and var125=7 for the lesson), after the player returns to 2.14 from 2.20.

---

## (d) Live probe recipe — reach var125=2 from var125=1, var416=4, FLAG137=0, FLAG167=1, in 2.14

**Prerequisites [verified]:** Pakapaka (word 69) is learned in this lineage (learned_count=86), so SEL-4 menu item 5 can be picked. FLAG135 (Libert-T) is already 1, so the chain's word-learn is skipped. Speed must be 100% (re-raise with `=` after any load; at 25% X holds do not advance dialogues). Console at (750,80); verify the file dialog by screenshot before typing any path (see prior session notes).

1. **Verify state first (fresh one-shot read, NEW filename).** Expect var125=1, var416=4, FLAG137=0, FLAG167=1, pc in the 2.14 main loop (0x08065C6C). If var416 reads 3, re-read once after the current fragment settles (var416=3 is set mid-fragment at 0x08066794, then var416=4 at 0x080667b3); if it is genuinely 3, exit 2.14 and re-enter (the entry helper sets var416=4 when var125==1) and re-verify. **Do not proceed to step 3 until var416>=4 is confirmed** — the SEL-4 menu is gated on it.
2. **Do NOT talk to Panda (SEL-7) while var125==1.** Do not press X at (16,18)/(16,20) expecting Panda — that risks the give subroutine consuming FLAG167 (see §c hazard). Avoid (16,18) entirely for this probe.
3. **Setpos Hamtaro to (16,13), facing south (dir=2).** Ent 19 is at (16,14); (16,13) is the cell immediately north of it. (16,15) is inside the NPC collision rect — do NOT setpos there. Alternate: setpos to (15,14) facing east (dir=4) or (17,14) facing west (dir=3). Use a NEW one-shot setpos filename; verify the position by pos_live.txt after the setpos. (If no dir=2 setpos copy exists, make one from setpos_hamtast9 with dir=2, or setpos to (16,13) then tap Down (K) 0.3s to face south and verify dir=2 and that the cell is still (16,13).)
4. **Press/hold X (2s) → SEL-4 handler → MENU.** Expect the menu pc (MENU @0x08065F06, so pc parks at 0x08065F07) with mode bit3=1. Verify by pos_live.txt / funland log before navigating. If the generic menu (pc 0x08065E4B) opens instead, Hamtaro is not facing ent 19 — re-check position/dir and retry from the alternate cell. If NO menu opens and pc returns to the main loop, var416<4 (go back to step 1).
5. **Navigate Down ×4 (0.3s holds) → Pakapaka (item 5) highlighted.** Verify by screenshot — Pakapaka should be the highlighted row (the menu items are Hamha / Hif-hif / Tack-Q / Digdig / Pakapaka / [item 6]). Do NOT press X before navigating (that selects item 1 Hamha).
6. **Select with a 2s X hold → fragment 0x08066355 → JMP 0x08066832 → cutscene chain.** Advance the cutscene TEXTs with 2s X holds. Expected pcs in order: 0x08066355 (fragment start) → 0x08066832 (var416=5) → TEXT 0x08476bab (0x08066883) → (FLAG135=1, so BRFLAG jumps over the Libert-T learn) → TEXT 0x08476bc1 (0x080668e6) → ... → 0x08066980 → SETVAR var125=2 → **RELOAD 20** (pc leaves 2.14; sub becomes 20, scene stays 2).
7. **Verify var125=2 by FRESH read (NEW filename) after the RELOAD settles** (pc in the 2.20 main loop). Expect var125=2, var416=5. If the game is still in 2.14, keep advancing TEXTs — the chain is long (72 ops) and the op 0x3c waits can park the pc.
8. **Do NOT save (Shift+F4) during the probe.** The game is now in 2.20 with var125=2. To continue the Hamtast chain (var125=2→3), return to 2.14 (2.20 exit) and re-enter — on entry at var125>=2 the dispatcher installs the var125>=2 patch + RECORDS 0x080674e0 — then test the SEL-7 trigger by talking to Panda from (16,18) facing north (see §e, open question 1). Restore QS4 (wild-619-mightt-learned, md5 b9056990) by F4-load when done, and verify FLAG109=1, learned_count=86.

**Fallback if SEL-4 will not trigger:** if no cell/direction opens the SEL-4 menu (ent 19 untalkable), the in-visit one-shot fallback is to set var416=4 (if not already) and re-try; there is no traced one-shot that directly sets var125=2 (the setter is inside the cutscene chain, not a standalone write — a one-shot SETVAR var125=2 would mimic the outcome but would NOT run the chain's RECORDS/RELOAD, so it is not equivalent and should only be used as a diagnostic, not as the verification). Report the SEL-4 trigger failure rather than forcing var125=2.

---

## (e) Open questions [labelled]

1. **SEL-7 trigger after var125>=2 [open, medium].** Static evidence says SEL-7 has no feet tile in any map variant and must be an NPC talk, but the live observation (generic menu from (16,18) after var125=1) shows Panda does not dispatch SEL-7 in the current visit. Hypothesis: re-entering 2.14 at var125>=2 (dispatcher RECORDS 0x080674e0) places Panda talkably. Needs a live probe: re-enter 2.14 at var125=2, talk from (16,18) facing north, and report the pc (SEL-7 menu pc 0x08065FA3+1 vs generic menu 0x08065E4B). If SEL-7 still does not trigger, the next hypothesis is that ent 28's interaction record is absent and SEL-7 is reachable only via a different cell/direction or not at all by talking.
2. **Reclist contents (0x080674d4, 0x080674e0, 0x080674c0) [open, low].** My 16-byte-record dump of these reclists produced nonsense values, so the record struct layout I assumed is wrong (or the recl_src pointers need a different base). The claim "reclist 0x080674d4 drops ent 16" is inherited from the prior trace, not re-verified here. A correct reclist decode (or a live entity dump after re-entry) would settle whether ent 28 is placed with SEL-7 in the var125>=2 records.
3. **Why the generic menu opens from (16,18) after var125=1 [open, medium].** If ent 16 is dropped by RECORDS but ent 28 is present in the entity array at (16,17), the talk system should find ent 28. The generic menu suggests it finds neither — consistent with (a) the talk system reading the records (ent 16 removed, ent 28 absent from records) or (b) the talk system reading the entity array but ent 28 having no talk SEL. Live entity + record dumps after re-entry would distinguish these.
4. **op 0x3c exact condition [open, low].** The op 0x3c waits in the 0x08066832 chain (targets = self−1) are "wait for animation/condition" loops per the prior trace; the exact condition (entity-16 state / anim) is undecoded. It does not affect the var125=2 outcome (the chain falls through once the waits clear), but a stuck op 0x3c would stall the probe at step 6 — if the pc parks at an op 0x3c address for >10s, report it rather than forcing input.
5. **var416=3 vs 4 in the task state [resolved, verified].** The task's var416=3 is a transient/stale read. Both the var125=1 fragment (SETVAR var416=4 @0x080667b3) and the entry helper (SETVAR var416=4 @0x08066e23 when var125==1) set var416=4. Expect 4 live; the SEL-4 gate (var416>=4) is satisfied.
6. **Word 69 name correction [verified].** Word 69 is Pakapaka (flag 139), not Mega-Q. Prior notes saying "69=Mega-Q" are wrong; correct them if reused. (Mega-Q, if it exists as a distinct word, is a different ID — not verified here.)

---

## Appendix — var125 state machine (2.14) [verified]

| var125 | Trigger | Handler / fragment | Result |
|---|---|---|---|
| 0 | Feet SEL-6/9/10 (Patch A) | Shared fragment 0x08065fec → CALL 0x08066781 | var125=1; Patch B installed; var416=3→4; thank-you TEXT 0x08476b58; RET → main loop |
| 1 | SEL-4 (ent 19) menu item 5 Pakapaka | 0x08066355 → JMP 0x08066832 → chain (Libert-T learn skipped if FLAG135=1) → 0x08066980 | **var125=2; var416=5; RELOAD 20** |
| 2 | SEL-7 (Panda) menu item 1 Hamha | Lesson sub 0x080669a8 (JNE var125==2 passes) | var125=3; RET → main loop |
| 3 | SEL-7 (Panda), op 0x22 predicate ACCEPTS (has boards/strap) | Give sub 0x08066b19 → clear sub 0x08066c07 | Flags 165–168 zeroed; FLAG472=1 + FLAG723=1 iff strap (FLAG165) was set |
| 3 | SEL-7, predicate REJECTS | Menu → item 1 → lesson sub | "Not ready" dialogue (TEXT 0x08476f0c path); var125 unchanged |
| 7 | SEL-7 menu item 1 Hamha (after minecart 2.8→2.14, predicate REJECTS) | Lesson sub var125==7 branch 0x08066a74 | **FLAG137=1 (Hamtast learned)**; FLAG234=1; var125=8 |
| 7 | 2.8 entry (FLAG472==1 AND FLAG165==0) | Entry gate 0x08066c54 | var125=7 (set at 0x08066c88) |

**SEL → handler table (2.14, SWITCH @0x08065c99 n=10) — relevant rows [verified]:** SEL-4 → 0x08065ef3 (ent 19; menu gated var416>=4; item 5 → 0x08066355 → var125=2 chain). SEL-5 → 0x08065eb7 (ent 16; bails to main loop iff var416==2; item 5 Hamigos → 0x0806634b). SEL-7 → 0x08065f87 (Panda; see §c). SEL-6/9/10 → feet-tile handlers (0x08065fce / 0x08065e23 / 0x08065fdd) → shared fragment 0x08065fec → CALL 0x08066781 (var125=1). SEL-6/10 start with op 0x3c; SEL-9 is gated on var416==2 (NATIVE 0x08020769 JNE).

**Scripts used (this trace):** `~/workspace/hamtaro/v125_2_a.py` … `v125_2_s.py` (19 probe scripts; `g11_lib.linear` + raw-byte u32 scans + `g10_common.lz77`). No emulator, ROM, or repo touched.
