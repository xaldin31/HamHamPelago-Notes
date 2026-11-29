# SEL-10 dispatch trace — why the 2/18 SEL-10 AUTO tile sometimes opens the decoy and sometimes opens nothing

**Date:** 2026-11-09
**Scope:** static only. Base ROM `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`. No emulator, ROM, or repo touched.
**Question:** explain the live dispatch discrepancy for the SEL-10 AUTO tile in Sunny Peak 2/18, and give reliable live sequences for var107=3 (Yep/No menu) and flag399.
**Not re-traced:** the SEL-10 handler's Yep path, the flag163 setter, the flag332 trigger (see `sesame_step2_trace_2026-11-09.md`, `flag332_trigger_trace_2026-11-09.md`).

**Probes:** `sel10_a.py`–`sel10_h.py` in `~/workspace/hamtaro/` (md5s at the end).

---

## 1. The dispatch chain, confirmed by disassembly (high confidence)

### 1.1 Main loop (2/18 script at 0x0806947e)

```
0x0806947e  OP21          ; per-frame engine update (calls 0x0800631c, see §1.3)
0x0806947f  OP41 01 60 00 40 2c 00 03   ; copy 1 byte 0x03002c40 -> r6+0x60
0x08069487  BR var96==4 -> 0x08069600
0x08069491  BR var96==2 -> 0x08069600
0x0806949b  BR var96==3 -> 0x08069600
0x080694a5  BR var96==5 -> 0x08069600
0x080694af  SWITCH n=13 ; SEL 1-13 -> handlers; SEL 10 -> 0x08069796
0x080694e5  NATIVE 0x080499b4 ; fallthrough (SEL==0 or no handler)
            SWITCH n=1 -> 0x08069570
            OP05 (yield) at 0x080694f2
0x080694f3  JMP 0x0806947e ; raw bytes: 0c 7e 94 06 08
```

**pc 0x080694f3 is the idle main loop with SEL=0** (the JMP after the yield), NOT a stuck state and NOT the SEL-10 handler. pc 0x0806947f is the loop top (OP41). A sampler reading pc once per frame will usually see 0x080694f3 (just after the yield) and occasionally 0x0806947f — that is loop-phase sampling noise, not proof Hamtaro moved. **The reliable signal that a menu is open is mode (u16 0x03001f84) == 2 and a non-zero item table, not the pc.**

### 1.2 Where SEL comes from — TileToSelector + InteractionScan (high confidence)

The SEL-update chain, verified by targeted disassembly (the linear-sweep BL scan in `sel10_g.py` desynced on data and is unreliable; the direct disassembly is authoritative):

```
script VM main loop
  -> OP21 handler 0x08002c60
       -> 0x0800631c            ; mode-byte gate, see §1.3
            -> 0x0800689c       ; interaction-update wrapper:
                 ldrb r0, [r5] ; mode byte
                 ldrb r1, [r4] ; ent index
                 bl 0x0800761c  ; TileToSelector(mode, ent)
                 ldrb r0, [r5]
                 ldrb r1, [r4]
                 bl 0x08007e28  ; InteractionScan(mode, ent)
  -> SWITCH n=13 (next loop iteration) dispatches SEL
       ; SWITCH handler 0x080029fc: SEL==0 -> fallthrough; else
       ; pc = table[SEL-1] and clears the ready flag/mode byte (consumes SEL)
```

**TileToSelector (0x0800761c) rules, confirmed by disassembly:**

- **Rule 1 — feet tile bit 10 set → SEL = feet_tile & 0x3f, stored via 0x08007708. This is mode-independent** (it does not check mode bit 3). The (36,10) tile is attr **0x040a** (bit 10 set, low 6 bits = 10) → **SEL 10**.
- Rule 2 (tileB bit 11 clear): mode bit 3 clear → no dispatch; tileA & 0x3f != 0 → tileA & 0x3f; tileB bits 6–9 == 0 → no dispatch; else (tileB & 0x3c0) >> 6.
- Rule 3 (tileB bit 11 set) → (tileB & 0x3c0) >> 6.
- On a no-dispatch outcome SEL is **NOT cleared** (it is sticky); the SEL-store helper 0x08007708 stores SEL and sets mode bit 1 ("SEL ready") and clears a byte.

**The trigger is level-triggered, not edge-triggered.** TileToSelector recomputes SEL from Hamtaro's current position **every main-loop frame** (while the update runs — see §1.3). There is no per-tile "already triggered" / one-shot state in the attr map or in the dispatch code. Standing on (36,10) should re-assert SEL=10 on every frame. A single step-on edge being consumed cannot explain a persistent no-dispatch while Hamtaro remains on the tile.

**InteractionScan (0x08007e28)** iterates the record pointer table (max 32, NULL-terminated), first hit wins. Per record: `ent <= threshold`; `beh` bit 1 set → skip; ent direction byte (ent+0x60)==0 → skip (NPC not placed); shape==0 → CircleTest else RectTest; result 0 → skip; mode bit 3 set → HIT, else require `beh` bit 0; on HIT store SEL via 0x08007708 + store ent.

### 1.3 The mode-byte gate on the dispatch itself — NEW (high confidence for the mechanism, low for what sets it)

`0x0800631c` (called by OP21 every frame) reads the **mode byte u8[0x03000785]** and tests **bit 2 (0x04)**:

```
0x0800631c: ...
  r7 = [pc+0x30]          ; pointer to mode byte 0x03000785
  r4 = [r7]               ; mode
  r0 = 4 & r4
  if r0 == 0 -> 0x0800637c   ; UPDATE PATH: calls 0x08006508, 0x0800689c,
                             ;   0x08007348 (0x0800689c calls TileToSelector
                             ;   + InteractionScan)
  else -> state clearing, b 0x0806452   ; UPDATE SKIPPED entirely
```

**If mode byte bit 2 is set, TileToSelector/InteractionScan never run that frame, SEL is never recomputed, and no dispatch happens — even though Hamtaro is standing on the AUTO tile.** This is a second gate on the dispatch itself, distinct from the SEL-10 handler's flag163 gate. The OP21 handler also calls the reset function 0x080062d8 (which clears mode bit 2, `and 0xfb`) only when a frame counter at [r4]==0, so the bit is not cleared every frame.

**What sets mode bit 2 was not identified statically in this trace.** It is a bit in the menu/input-mode byte (0x03000785); plausible setters are a menu/cutscene state machine or the VM's input handling, but no setter was traced. This is the leading candidate for Attempt B (see §3.2).

### 1.4 The attr map and the op35 patch (high confidence)

2/18 attr blob 0x082bdbbc (37 rows × 48 u16), verified in `sel10_f.py`:

| Attr | Position | Meaning |
|------|----------|---------|
| 0x040a | col 36, rows 6,7,**9,10,11,12,13** | **SEL 10 AUTO** — (36,10) IS 0x040a |
| 0x040b | (8,36) | SEL 11 |
| 0x0403 | cols 37–39, rows 6–7,9–13 and 24–35 | SEL 3 (east edge) |
| 0x0402 | cols 0–2, rows 6–7,9–13 | SEL 2 |
| 0x0001 | row 8, cols 3–10,23–35 | solid |
| 0x0000 | (35,10) and most of the room | no trigger |

The **op35 patch blob 0x082bdd88** (17×8, dst rows 6–13 cols 23–39) contains only 0x0001, 0x0403, 0x0405; **the patch value at (36,10) is 0x0000** — the patch erases the SEL-10 tile **if it runs**. It runs in exactly two places:
- the 2/18 entry setup fragment at 0x08069f0f, gated by **`BR var107<3 -> skip`** (raw bytes at 0x08069f05: `32 00 6b 00 03 00 1e 9f 06 08` = BR var107<768, i.e. var107<3);
- the SEL-10 Yep path itself at 0x08069932 (after var107=3 is set).

In Attempt B var107 was 1 then 2 on entry, so **the setup patch did NOT run** and the tile was live 0x040a (confirmed by the screenshot showing tile 0x040a at (36,10)). The patch is therefore **not** the cause of Attempt B. The patch erasing the tile after Yep is by design (one-shot).

### 1.5 The SEL-10 handler's own gate (high confidence, already decoded)

Handler at 0x08069796; raw bytes `33 00 a3 00 e5 94 06 08` = **BRFLAG flag163 sense=0 → 0x080694e5** (fallthrough, no menu). With flag163==1 it proceeds: OP3b, SET-ANIMs, OP44, BRFLAG flag16, SETWORDVAR var43=4096, OP05, BR-anim wait, PLACE, then TEXT 0x08477f22, TEXT 0x08477f4a, then **MENU [7,8] at 0x08069832** (Yep/No; raw bytes near 0x08069800–0x08069832 show TEXT 0x08477f22, TEXT 0x08477f4a, then `24 02 2a ab 4a 08 54 ab` = MENU count 2, items [7,8]). Yep arm: SETFLAG flag163=0, **SETVAR var107=3 at 0x0806992e** (raw bytes `2d 6b 00 03` — SETVAR layout is op, var-idx u16 LE @+1, value u8 @+3; decoders reading the value at +2 are wrong), then the op35 patch and JMP main loop.

### 1.6 Records near (36,10) — the record-override hypothesis is REFUTED (high confidence)

2/18 reclist (pointer table 0x080e2610; records 16B: ent, sel, shape, beh, off(ox,oy), ext, ext2):

| ent | sel | shape | beh | off | ext | ext2 | placed at |
|-----|-----|-------|-----|-----|-----|------|-----------|
| 19 | 0 | 1 | 2 | — | — | — | — (skipped, beh bit 1) |
| 32 | 0 | 1 | 2 | — | — | — | — (skipped, beh bit 1) |
| 33 | 0 | 1 | 2 | — | — | — | — (skipped, beh bit 1) |
| 19 | 9 | 0 | 0 | (16,16) | 48 | 0 | **(28,7)** (PLACE 0x0806a34a) |
| 32 | 12 | 0 | 0 | (16,16) | 40 | — | **(8,10)** (PLACE 0x0806a303: x=64, y=80) |
| 33 | 13 | 0 | 0 | (16,16) | 40 | — | **(21,32)** (PLACE 0x0806a319: x=168, y=256) |

PLACE layout confirmed from two known examples (ent 19 → (28,7): bytes 4–5 = x_px u16 LE = 224, bytes 8–9 = y_px u16 LE = 56; ent 26 → (28,33): x=224, y=264). No record rect is near (36,10). **No NPC record can override or shadow the (36,10) tile.** The sel=0 records are skipped outright (beh bit 1 set).

---

## 2. The decoy menu and the item-1 path (high confidence)

### 2.1 The decoy is the SEL 7/8/9 handler, and SEL 7/8/9 has no tile source in 2/18

The 4-item decoy menu [1,2,3,4] lives at **0x08069766** in the **SEL 7/8/9 handler (0x080696fb)**, reached via its **flag16==1 branch** (`BRFLAG flag16 sense=0 -> 0x08069729` is the flag16==0 branch, which opens the 6-item menu [1,2,3,4,10,0]; the flag16==1 fallthrough at 0x08069766 opens the 4-item decoy). The handler's pre-menu sequence is: SETFLAG flag350=1, spin-wait, PLACE, SETVAR var18=0, then the flag16 branch.

**There is no SEL 7/8/9 tile in 2/18.** The attr map contains no 0x0407/0x0408/0x0409 tile. The only SEL 7/8/9 source in the room is **NPC ent 19 (record sel 9) at (28,7)**, via a CircleTest record hit. Therefore **stepping onto the (36,10) SEL-10 tile cannot produce the decoy menu**. Any decoy observed in 2/18 came from an interaction with/near ent 19, not from the (36,10) tile.

### 2.2 The item-1 "soft-lock" pcs are TEXT waits, not soft-locks (high confidence)

Forward walk from the decoy item-1 arm (0x08069bba), CALL treated as return, TEXT treated as advance-on-A (`sel10_h.py`):

```
0x08069bba  CALL 0x084ad5f5      ; word-use animation
0x08069bbf  CALL 0x084ac612
0x08069bc4  CALL 0x084b6317
0x08069bc9  BRFLAG flag398 sense=1
   flag398==0 -> 0x08069bd1 TEXT 0x08477b04   ; pc during wait = 0x08069bd2
   flag398==1 -> skip to 0x08069be3
0x08069bd7  TEXTWIN
0x08069bda  CALL 0x084b6317
0x08069bdf  SETFLAG flag398=1
0x08069be3  TEXT 0x08477b4b      ; pc during wait = 0x08069be4
0x08069be9  TEXTWIN
0x08069bec  SETFLAG flag399=1    ; raw bytes 46 8f 01 01
```

- **pc 0x08069bd2 = TEXT+1 of the TEXT at 0x08069bd1** (flag398==0 branch of the decoy item-1 arm). It is a TEXT box waiting for an A-press.
- **pc 0x08069b9f = TEXT+1 of the TEXT at 0x08069b9e** (the flag397==1 branch of the **6-item menu** item-1 arm at 0x08069b7c, reached when flag16==0). Also a TEXT wait.
- The 6-item menu item-1 arm (0x08069b7c) was walked to completion: CALLs → TEXT (0x08477be0 or 0x08477c09) → TEXTWIN → PLACE → JMP main loop. **It does NOT reach flag399.** So flag399 is reachable only through the **decoy (flag16==1) item-1 arm**, and only after advancing its TEXT(s).
- **Decoy item-1 live sequence:** pick item 1 (2s A hold) → TEXT 0x08477b04 appears (pc 0x08069bd2) → **press A (plain X)** → TEXTWIN → (flag398 set) → TEXT 0x08477b4b appears (pc 0x08069be4) → **press A (plain X)** → TEXTWIN → **SETFLAG flag399=1 at 0x08069bec**. If flag398 is already 1, only the second TEXT (0x08477b4b) appears. Do not conclude a soft-lock from pc 0x08069bd2/0x08069b9f; advance with A.

---

## 3. Attempt A vs Attempt B

### 3.1 What is established (high confidence)

- Attempt A and Attempt B had the same var107/flag163/flag16/wordvar0 (var107=2, flag163=1 injected, flag16=true, wordvar0=1).
- The (36,10) tile was live 0x040a in Attempt B (screenshot + attr map), the op35 patch had not run (var107<3), and no NPC record covers (36,10).
- The decoy menu requires SEL 7/8/9, which the (36,10) tile cannot produce. So **Attempt A's decoy did not come from stepping onto (36,10)**.
- In Attempt B, Hamtaro was verified standing on (36,10) with mode 0 and pc idle (0x080694f3). The SEL-10 handler (with flag163=1) has no silent early exit — if SEL=10 had been dispatched, the handler would have reached the TEXTs/MENU and parked at a TEXT+1 or MENU+1 with mode 2. It did not. **So in Attempt B, SEL was not 10 at dispatch.**

### 3.2 Attempt A — explanation (medium confidence)

The decoy in Attempt A came from an **interaction with NPC ent 19 (sel 9) at (28,7)**, not from the (36,10) step. Two sub-possibilities, which the compacted log cannot distinguish:
- (i) An A-press (or a step) near ent 19 fired its CircleTest record (sel 9) while flag16==1, opening the decoy. The pickup note records Hamtaro at feet cell (20,35) at 22:37 during Attempt A — far from (36,10) and in the vicinity of the room's southern area, consistent with the session having involved movement/interactions elsewhere before the (36,10) step. The compacted summary conflated the decoy opening with the (36,10) step.
- (ii) A stale SEL from an earlier ent-19 interaction was still pending when the (36,10) step happened (SEL is sticky on no-dispatch, §1.2) and was consumed by the SWITCH before the tile's SEL=10 was recomputed.

Either way, the (36,10) tile itself is not the source of the decoy. **Do not treat "stepping onto (36,10) opens the decoy" as a fact.**

### 3.3 Attempt B — explanation (medium confidence for the leading candidate; the tile/patch/record causes are refuted)

Static facts predict SEL=10 → handler → menu, yet nothing opened. The causes that are **refuted**:
- The tile being erased by the op35 patch — refuted (§1.4: patch gated on var107>=3; var107 was 1→2).
- An NPC record overriding the tile — refuted (§1.6: no record near (36,10)).
- The handler's flag163 gate — refuted (flag163=1 injected and verified live).
- A step-on edge being consumed once (flag163=0 first step) — refuted (§1.2: the trigger is level-triggered; SEL is recomputed every frame, so a later step with flag163=1 should re-dispatch).
- The pin script teleporting Hamtaro — refuted as a cause (§1.2: TileToSelector reads the entity position directly, not a step event; pinning onto (36,10) yields SEL 10).

**Leading remaining candidate (medium confidence): mode byte bit 2 was set during Attempt B's steps, so 0x0800631c skipped the TileToSelector/InteractionScan update (§1.3).** The mechanism is confirmed by disassembly, but what sets bit 2 was not identified statically, so this is not proven. A secondary candidate (low–medium) is emulator/input timing: the steps were sent across pause/resume boundaries (Lua Console interaction and F4-loads pause the emulator, and a blind Pause press can pause a running one), so the frames in which the SEL update should have run may not have been sampled cleanly — but the screenshot proves Hamtaro arrived on (36,10) and stood there, and the level-triggered update should have fired on subsequent frames, so timing alone is a weak explanation unless the mode bit was also set.

**Honest conclusion:** the static evidence cannot fully determine which of these caused Attempt B. The actionable conclusion is that **the SEL-10 step-on is unreliable in this lineage/state, and the operator should use the verified alternatives below rather than keep stepping on (36,10).**

---

## 4. Reliable live sequences

### 4.1 var107=3 (Yep/No menu) — use the SEL-3 route (high confidence)

The SEL-3 handler at 0x080695d9 (verified by forward walk, `sel10_h.py`):

```
0x080695d9  BRFLAG flag163 sense=0 -> 0x08069600   ; flag163==0 -> skip
0x080695e1  BR var107>=768 -> 0x08069600            ; var107>=3 -> skip
0x080695eb  NATIVE 0x08049649
0x080695f0  BR var0(bank1)>=22528 -> 0x08069600     ; wordvar0>=88 -> skip
0x080695fa  JMP 0x0806979e                          ; into SEL-10 dialogue,
                                                    ; past the flag163 gate
```

Preconditions: **flag163=1, var107<3, wordvar0<88** (all satisfied in this lineage: var107=2, flag163=1 injected, wordvar0=1). If flag163==0 or wordvar0>=88, the handler falls through to 0x08069600 → CALL 0x084aa5df → SWITCH n=2 → **RELOAD 19 (title reset)** — so verify the preconditions live before stepping east.

**Sequence:**
1. Load the 2/18 checkpoint (`sunny-218-var107-2-flag163-1-2026-11-09.State`, md5 baffd1b2). Verify the emulator is running (scene_sub.txt mtime advancing) and speed is 100%.
2. Verify preconditions live (one-shot read): flag163=1, var107=2, wordvar0<88, flag399=false. If flag163=0, inject flag163=1 first.
3. Pin Hamtaro to **(36,10)** (pin file "36 10"), verify CELL (36,10) by screenshot, then set pin "off".
4. **One 0.1s Right tap** (Tab+L). Hamtaro lands on (37,10) — attr 0x0403, SEL 3. Even a 2-tile overshoot to (38,10)/(39,10) is still SEL 3 (cols 37–39 are all 0x0403), so this step is robust against the overshoot that previously caused a title reset.
5. SEL-3 dispatches → JMP 0x0806979e → animations → **TEXT 0x08477f22** (press A, plain X) → **TEXT 0x08477f4a** (press A) → **MENU [7,8] Yep/No** (mode 2, pc near 0x08069832).
6. Pick **item 1 (Yep)** with a **2-second A hold** (the router-entered invisible menus need the long hold; short taps are not sampled). This sets SETFLAG flag163=0 and **SETVAR var107=3** (0x0806992e), then the op35 patch erases the (36,10) tile (expected — one-shot by design).
7. Verify var107=3 live, then save immediately to a named checkpoint.

**Alternative (SEL-10 step-on, less reliable):** fresh 2/18 entry, verify mode byte u8[0x03000785] bit 2 is **clear** before stepping (if it is set, the update is blocked — see §1.3), step onto (36,10) once, wait 2–3 frames, read mode/SEL. If mode stays 0, abandon and use the SEL-3 route above. Do not repeat the step-on more than twice.

**Direct-handler-invocation fallback (medium confidence, not yet tested live):** if both tile routes fail, a short-lived one-shot Lua can write SEL=10 to 0x03001fac and set mode bit 1 (u8[0x03000785] |= 0x02) for a few frames, letting the next SWITCH iteration dispatch SEL 10 directly. This bypasses TileToSelector and the mode-bit-2 gate; the handler's own flag163 gate still applies, so flag163 must be 1. Stop the holder as soon as the menu (mode 2) opens.

### 4.2 flag399 — use the ent-19 decoy route (high confidence)

Preconditions: **flag16=1** (verify live; if flag16==0 the 6-item menu [1,2,3,4,10,0] opens instead, and its item 1 does NOT lead to flag399 — see §2.2). flag398 may be 0 or 1.

**Sequence:**
1. In 2/18 (same checkpoint as §4.1; var107/flag163 values do not matter for this route).
2. Verify flag16=1 live. (If flag16==0, do not pick item 1 in the 6-item menu expecting flag399; find what sets flag16 first — out of scope for this trace.)
3. Pin Hamtaro adjacent to **ent 19 at (28,7)** — e.g. (28,8) facing north, or (27,7) facing east — verify by screenshot, then set pin "off".
4. **A-press (2-second hold, plain X).** The CircleTest record (sel 9) fires → SEL-7/8/9 handler → SETFLAG flag350=1, spin-wait, PLACE, SETVAR var18=0 → flag16==1 branch → **4-item decoy menu [1,2,3,4]** (mode 2, pc 0x08069767).
5. Pick **item 1 (Hamha)** with a 2-second A hold.
6. **TEXT 0x08477b04** appears (pc 0x08069bd2) → press A (plain X). (If flag398 was already 1, this TEXT is skipped.)
7. **TEXT 0x08477b4b** appears (pc 0x08069be4) → press A (plain X).
8. **SETFLAG flag399=1 at 0x08069bec.** Verify flag399 live, then save immediately to a named checkpoint.

**Do not** conclude a soft-lock from pc 0x08069bd2 or 0x08069b9f — both are TEXT waits; advance with A.

---

## 5. Confidence summary

| Claim | Confidence |
|---|---|
| pc 0x080694f3 = idle loop, SEL=0 (JMP 0x0806947e) | high |
| TileToSelector rule 1: (36,10)=0x040a → SEL 10, mode-independent | high |
| Trigger is level-triggered (recomputed every frame); no per-tile one-shot state | high |
| op35 patch did not run in Attempt B (var107<3 gate); tile was live | high |
| No NPC record covers (36,10); record-override refuted | high |
| Decoy menu is SEL 7/8/9 handler (flag16==1 branch); no SEL 7/8/9 tile in 2/18 | high |
| pc 0x08069bd2 / 0x08069b9f are TEXT waits, not soft-locks | high |
| 6-item menu item 1 does not reach flag399; decoy item 1 does (2 TEXTs then SETFLAG) | high |
| SEL-3 route to Yep/No (flag163=1, var107<3, wordvar0<88) | high |
| SETVAR var107=3 at 0x0806992e (raw `2d 6b 00 03`) | high |
| Attempt A's decoy came from ent 19, not the (36,10) tile | medium (high that the tile cannot produce it; medium on the exact ent-19 moment) |
| Attempt B caused by mode byte bit 2 blocking the update | medium (mechanism high; trigger not identified) |
| Direct SEL=10 write as a fallback | medium (untested live) |

## 6. Open / not resolved by this trace

- **What sets mode byte 0x03000785 bit 2.** The gate is confirmed by disassembly of 0x0800631c, but no setter was traced. A live read of the mode byte before/after the (36,10) step, and a trace of its writers, would confirm or kill the leading Attempt-B candidate.
- The exact moment in Attempt A when the decoy opened (the compacted log conflates it with the (36,10) step; the pickup note's (20,35) position is the only surviving anchor).
- Whether flag16 is reliably 1 in this lineage at the moment of the ent-19 interaction (verify live before the flag399 attempt; if 0, the 6-item menu opens and item 1 is a dead end for flag399).

---

## Probe md5s

```
dd20d368f2bbc3049f5e8ab4507320b0  sel10_a.py
df2cd3ae7c9584afa2d00e5d4b4543bd  sel10_b.py
2b0da72ea48794a8ed6f8dd8e4450a63  sel10_c.py
2d90f145f8685127ef36ed112008bbbf  sel10_d.py
03269a714e064dd8c0691ff58143deb1  sel10_e.py
fbf2e464be3db1d831f1ec2bade03b37  sel10_f.py
c5c963a248823989948b4ffb5338c9a5  sel10_g.py
2577b376ee34fa5ee5aa28e49c785063  sel10_h.py
```
