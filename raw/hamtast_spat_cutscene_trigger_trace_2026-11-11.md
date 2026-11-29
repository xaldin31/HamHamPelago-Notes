# Hamtast Spat Cutscene Trigger Trace — 2026-11-11

**Task:** Static-only trace of what triggers the Spat cutscene fragment in Sunny Peak 2.14 that installs Patch A (the SEL-6/9/10 feet-tile map), in Hamtaro: Ham-Ham Heartbreak (GBA). Follow-up to `hamtast_var125_entry_trace_2026-11-11.md`, whose §7 open item 1 was "what triggers the Spat cutscene fragment … that installs Patch A". This report resolves it.

**Method:** hamtools `g11_lib.linear` script decoding + whole-ROM raw-byte u32 referrer scans + `g10_common.lz77` cross-checks. No emulator, ROM file, repo, or live state touched.

**Confidence labels:** [verified] = confirmed by two independent methods or by raw bytes; [high] = single strong decode with consistent cross-checks; [medium] = plausible inference, one supporting datum; [low] = guess / untested.

**Prior work (not re-derived):** `hamtast_var125_entry_trace_2026-11-11.md` (SEL→handler table, NATIVE 0x08020769 JNE, var416 entry-reset, op 0x3c gate, Patch A/B decompression, tile encoding) and `hamtast_sel6910_trace_2026-11-11.md` (SEL-9 gate, generic menu). This report VERIFIES the prior claim that the Spat fragment had "no u32 referrer" and CORRECTS it.

---

## 0. Headline verdict

**The Spat cutscene fragment (0x080665a8) IS called — by the SEL-5 Hamigos subroutine on the SECOND Hamigos pick.** The prior trace's "no u32 referrer" conclusion was wrong: it scanned for referrers to the fragment *start* as a bare u32, but the actual call is a `CALL` op whose 5-byte encoding (`1e a8 65 06 08`) contains the target u32 at an offset (+1) the earlier scan's start-address list did not cover as a fragment start. A full-range referrer scan (every address in 0x080665a8–0x08066701) finds the CALL at **0x080664fd → 0x080665a8**. [verified]

**The full chain (verified end to end):**
1. Talk to ent 16 → SEL-5 handler (0x08065eb7) → 6-item menu [1,2,3,4,57,0] → pick item 5 = word 57 **Hamigos** → handler 0x0806634b → **CALL 0x0806648e** (Hamigos subroutine).
2. **1st Hamigos pick** (var416==0): subroutine falls through → dialogue fragment 0x08066577 (TEXTs 0x084768f6/0x0847690c) → **SETVAR var416=1** @0x080664c8 → RET. (var416 0→1.)
3. **2nd Hamigos pick** (var416==1): subroutine BR var416==1 → 0x080664d1 → **CALL 0x080665a8 (Spat cutscene)** → **SETVAR var416=2** @0x08066502 → RET. (var416 1→2; Patch A installed by the cutscene's OP35.)
4. Now the SEL-6/9/10 feet tiles are live in the RAM map AND var416==2 (SEL-9 gate open). Step on the SEL-9 feet strip (col 14, rows 11–20) → SEL-9 handler → shared fragment → **var125=1**. (SEL-6/SEL-10 are the op-0x3c-gated alternatives.)

**Consequence:** the var125=1 entry is NOT blocked at the tile layer once the player has picked Hamigos twice in the SEL-5 menu during a visit. The blocker in the probe lineage was that nobody had done the two Hamigos picks — Patch A was never installed, so the SEL-6/9/10 tiles were absent. [verified for the call chain; the live tile-dispatch step is still to be confirmed live — see §6]

---

## 1. The Spat cutscene fragment — full decode [verified]

Fragment `0x080665a8`–`0x08066701` (RET at 0x08066701). Linear decode from 0x080665a8:

```
0x080665a8: CALL 0x084b3b85
0x080665ad: TEXT ptr 0x08476937
0x080665b3: op 0x19
0x080665b6: SETWORDVAR var44=40
0x080665bb: op 0x10
0x080665c1: OP05
0x080665c2: op 0x3c
0x080665cc: CALL 0x084b3b85
0x080665d1: TEXT ptr 0x08476977
0x080665d7: op 0x19
0x080665da: op 0x10
0x080665e0: op 0x02
0x080665e3: CALL 0x084b3b85
0x080665e8: TEXT ptr 0x084769cc
0x080665ee: op 0x19
0x080665f1: op 0x44
0x080665f9: op 0x3b
0x080665fc: op 0x0a
0x08066600: op 0x02
0x08066603: op 0x44
0x0806660b: CALL 0x084b1c16
0x08066610: TEXT ptr 0x084769e4
0x08066616: op 0x19
0x08066619: SETWORDVAR var34=144
0x0806661e: SETWORDVAR var35=104
0x08066623: SETWORDVAR var36=144
0x08066628: SETWORDVAR var37=128
0x0806662d: SETVAR var225=4
0x08066631: SETVAR var226=4
0x08066635: CALL 0x084acca7
0x0806663a: CALL 0x084b3b8f
0x0806663f: TEXT ptr 0x084769fe
0x08066645: op 0x19
0x08066648: op 0x44
0x08066650: op 0x10
0x08066656: op 0x02
0x08066659: op 0x53
0x08066660: op 0x53
0x08066667: SETWORDVAR var55=192
0x0806666c: CALL 0x084ad0df
0x08066671: op 0x02
0x08066674: op 0x10
0x0806667a: op 0x10
0x08066680: op 0x44
0x08066688: NATIVE 0x08018731
0x0806668f: op 0x0f
0x0806669d: NATIVE 0x08018771
0x080666a4: CALL 0x084b3b85
0x080666a9: TEXT ptr 0x08476a14
0x080666af: op 0x19
0x080666b2: op 0x3b
0x080666b5: SETWORDVAR var55=32
0x080666ba: SETVAR var228=16
0x080666be: SETVAR var232=3
0x080666c2: SETVAR var231=3
0x080666c6: NATIVE 0x0801183d
0x080666cd: OP05
0x080666ce: NATIVE 0x08018859
0x080666dc: op 0x3b
0x080666df: op 0x44
0x080666e7: SETWORDVAR var44=597
0x080666ec: op 0x10
0x080666f2: OP35 src=0x082aea40 dst=0x0201e2d0 p1=96 p2=40 p3=96   ← Patch A
0x08066701: RET
```

Notes:
- Six TEXTs, not five: the prior trace missed **TEXT 0x084769fe** @0x0806663f. All six TEXT pointers have exactly one u32 referrer each, all inside this fragment (0x080665af, 0x080665d3, 0x080665ea, 0x08066612, 0x08066641, 0x080666ab) — no other fragment uses these texts. [verified]
- The OP35 @0x080666f2 raw bytes: `35 40 ea 2a 08 d0 e2 01 02 60 00 28 00 60 00` = op 0x35, src 0x082aea40, dst 0x0201e2d0, p1=96, p2=40, p3=96. [verified]
- SETWORDVAR var55=192 @0x08066667 (mid-cutscene) then var55=32 @0x080666b5 (after the last TEXT) — the prior trace's "var55=32" is the post-cutscene value. [verified]

---

## 2. The trigger — CALL 0x080664fd from the Hamigos subroutine [verified]

### 2.1 Full-range referrer scan

A u32 scan for **every** address in 0x080665a8–0x08066701 (not just the fragment starts) returns five hits:

| Target | Referrer (u32 location) | What it is |
|--------|------------------------|------------|
| `0x080665a8` | `0x080664fe` | **CALL operand** — the CALL op at 0x080664fd (`1e a8 65 06 08` = CALL 0x080665a8). **This is the trigger.** |
| `0x08065c1` | `0x08065c8` | op 0x3c branch target (internal self-loop: OP05 @0x08065c1 → op 0x3c @0x08065c2 → branch back). Not a caller. |
| `0x080665b` | `0x083bd6a0` | Data-table false positive (u32 inside a data structure at 0x083bd6a0). Not code. |
| `0x0806665` | `0x083a82a3` | Data-table false positive (u32 inside a data structure at 0x083a82a3). Not code. |
| `0x08066cd` | `0x08066d8` | NATIVE 0x08018859 operand (internal jump target). Not a caller. |

Only the first is a genuine caller. The prior trace's "no u32 referrer" was an artefact of scanning only a few start addresses as bare u32s and missing that the CALL's target u32 sits at +1 inside the 5-byte CALL encoding. [verified]

### 2.2 The Hamigos subroutine — full decode [verified]

Subroutine `0x0806648e` (called from SEL-5 item-5 handler 0x0806634b). Referrer census: exactly one u32 referrer to 0x0806648e, at 0x0806634c (the CALL operand in 0x0806634b). [verified]

```
0x0806648e: BR var416==1 -> 0x080664d1
0x08066498: SETWORDVAR var34=40
0x0806649d: SETWORDVAR var35=112
0x080664a2: SETWORDVAR var36=80
0x080664a7: SETWORDVAR var37=112
0x080664ac: SETVAR var225=3
0x080664b0: SETVAR var226=4
0x080664b4: CALL 0x084acb3c
0x080664b9: CALL 0x084afb7c
0x080664be: CALL 0x084ac917
0x080664c3: CALL 0x08066577          ← 1st-pick dialogue fragment
0x080664c8: SETVAR var416=1
0x080664cc: JMP 0x08066506
```

var416==1 branch `0x080664d1`:

```
0x080664d1: SETWORDVAR var34=72
0x080664d6: SETWORDVAR var35=112
0x080664db: SETWORDVAR var36=112
0x080664e0: SETWORDVAR var37=112
0x080664e5: SETVAR var225=3
0x080664e9: SETVAR var226=4
0x080664ed: CALL 0x084acb3c
0x080664f2: op 0x3d
0x080664f3: CALL 0x084afb7c
0x080664f8: CALL 0x084ac917
0x080664fd: CALL 0x080665a8          ← SPAT CUTSCENE (installs Patch A)
0x08066502: SETVAR var416=2
0x08066506: op 0x3d
0x08066507: RET
```

Raw-byte confirmation of the CALL: bytes at 0x080664fd–0x08066501 are `1e a8 65 06 08` = op 0x1e (CALL) + u32 0x080665a8. The u32 scan's hit at 0x080664fe is exactly this CALL's operand. [verified]

The 1st-pick dialogue fragment `0x08066577` (called from 0x080664c3; exactly one referrer, at 0x080664c4):

```
0x08066577: CALL 0x084b3b85
0x0806657c: TEXT ptr 0x084768f6
0x08066582: TEXT ptr 0x0847690c
0x08066588: op 0x19
0x0806658b: SETWORDVAR var44=32
0x08066590: op 0x10
0x08066596: OP05
0x08066597: op 0x3c
0x080665a1: op 0x10
0x080665a7: RET
```

It ends with RET at 0x080665a7; the Spat fragment starts immediately after at 0x080665a8 (adjacent, not fall-through — the 1st-pick path returns via the CALL, the 2nd-pick path CALLs the Spat fragment explicitly). [verified]

### 2.3 The SEL-5 → Hamigos link [verified]

- SEL-5 handler 0x08065eb7: SETVAR var18=16; BR var416==2 → main loop; CALL 0x084a9eee; MENU @0x08065eca count=6 items=[1,2,3,4,57,0]; SWITCH n=6 → [0x080660a4, 0x08066155, 0x080661f6, 0x080662c8, **0x0806634b**, 0x080663f0]. Item 5 = word 57 (Hamigos) → 0x0806634b. [verified — prior trace]
- 0x0806634b: CALL 0x0806648e; JMP main loop. Its sole referrer is the SWITCH table entry at 0x08065ee6. [verified]
- **Precondition for the cutscene:** var416==1 at the moment of a Hamigos pick. var416 is reset to 0 on every 2.14 entry (helper 0x08066dfa → 0x08066e49; see §4), so both Hamigos picks must happen **during a single visit**, in order: pick 1 (var416 0→1), pick 2 (var416==1 → Spat cutscene → var416=2). [verified]
- **No other gate on the cutscene itself:** the fragment 0x080665a8 has no flag/var check before its TEXTs/OP35 — it runs unconditionally once CALLed. The only gate is the BR var416==1 in the subroutine. [verified]
- **Correction to the prior trace §3.4:** the var416=1 fragment (0x080664c8) and var416=2 fragment (0x08066502) are NOT orphaned. They are reached via the Hamigos subroutine (CALL 0x0806648e from the SEL-5 item-5 handler): the var416==0 fall-through reaches 0x080664c8, and the var416==1 branch reaches 0x08066502 by fall-through from 0x080664d1. They have zero *direct* u32 referrers because they are reached by fall-through/relative branch inside the subroutine, not by a CALL/JMP to their start addresses. The prior trace's "how var416 becomes 2 is unknown" is therefore RESOLVED: it becomes 2 via the second Hamigos pick. [verified]

---

## 3. The second Patch A installer — the map/records dispatcher [verified]

### 3.1 A second OP35 with the same src

There is a **second** OP35 installing Patch A (src 0x082aea40), at **0x080673ec**. Raw bytes: `35 40 ea 2a 08 d0 e2 01 02 60 00 28 00 60 00` — identical operands to the Spat fragment's OP35. The u32 0x082aea40 occurs exactly twice ROM-wide: at 0x080666f3 (Spat OP35 operand) and 0x080673ed (this OP35 operand). **Patch A is installed by exactly two OP35s.** [verified]

The fragment at 0x080673ec:

```
0x080673ec: OP35 src=0x082aea40 dst=0x0201e2d0   ← Patch A
0x080673fb: RECORDS coll=0x0201e2d0 recl_src=0x080674d4
0x0806740d: RET
```

### 3.2 The dispatcher fragment 0x080673a2 [verified]

```
0x080673a2: BR var125>=2 -> 0x08067421
0x080673ac: OP35 src=0x082ae5c0 dst=0x0201e2d0   ← Patch B (face SEL-3 map)
0x080673bb: BR var125>=2 -> 0x0806740e
0x080673c5: BR var416==2 -> 0x080673ec          ← Patch A + RECORDS 0x080674d4
0x080673cf: BR var416==4 -> 0x080673fb          ← RECORDS 0x080674d4 only
0x080673d9: RECORDS coll=0x0201e2d0 recl_src=0x080674c0   ← entry records
0x080673eb: RET
```

Branch targets:
- `0x08067421`: OP35 src=**0x082ae7fc** (a *third* patch blob) + RECORDS recl_src=0x080674e0 + RET. (var125>=2 map+records.)
- `0x0806740e`: RECORDS recl_src=0x080674e0 + RET. (var125>=2 records only.)

The dispatcher is a map/records installer keyed on var125 and var416. Its behaviour on entry (var125=0, var416=0 — the probe lineage):
- BR var125>=2? No → fall through.
- OP35 Patch B (installs the face-SEL-3 map). ← **This is why the live map at var125=0 matches Patch B.**
- BR var125>=2? No → fall through.
- BR var416==2? No → fall through.
- BR var416==4? No → fall through.
- RECORDS recl_src=0x080674c0 (entry records: ent 16, ent 19, ent 28). ← **Matches the live record dump.**
- RET.

[verified by decode + the live map/record dumps matching Patch B + reclist 0x080674c0]

### 3.3 The reclists [verified]

- `0x080674c0` (entry records): [0x08067460, 0x08067480, 0x08067450, 0x08067470, 0x080674b0, 0x08067450, 0x08067470, 0x080674b0, 0x08067490, 0x080674a0, 0x080674b0, …] = ent 16 SEL-5 (×2), ent 19 SEL-4 (×2), terminator, ent 19 SEL-4 (×2), terminator, ent 28 SEL-7 (×2), terminator. Identical to the live record dump. [verified]
- `0x080674d4` (post-cutscene records): [0x08067450, 0x08067470, 0x080674b0, 0x08067490, 0x080674a0, 0x080674b0, …] = ent 19 SEL-4, terminator, ent 28 SEL-7, terminator. **Ent 16's records are removed** (consistent with SEL-5's BR var416==2 suppressing the ent-16 chat once var416==2). [verified]
- `0x080674e0` (var125>=2 records): [0x08067490, 0x080674a0, 0x080674b0, …] = ent 28 SEL-7 only, terminator. (Post-lesson, only Panda remains.) [verified]

### 3.4 Who calls the dispatcher [verified for the callers; load-path timing open]

The dispatcher (0x080673a2) has exactly two u32 referrers:
- `0x080670d0` — the CALL operand of a CALL at 0x080670cf, in a fragment with op 0x13 entity-setup ops and a BR var125>=2. (A room-load/setup fragment.)
- `0x0806730e` — the CALL operand of a CALL at 0x0806730d. The fragment at 0x0806730d is: CALL 0x080673a2 (dispatcher); OP06; OP06; BR var125<2 → 0x0806733c; OP06; JMP 0x0806734e. (OP06 = load visual tilemap — a room-load fragment.) Its sole referrer is at 0x08067084 — the CALL operand of a CALL at 0x08067083, in a fragment gated by **BRFLAG flag234** (at 0x0806707b, target 0x0806708a): if flag234 is set, the dispatcher call is skipped.

**Load-path caveat [high]:** the dispatcher is called from room-load/setup fragments, NOT from the 2.14 entry script 0x08065c60 (which only CALLs 0x08066dfa and 0x08066ea5). Whether it runs on a world-map entry, and whether it runs before or after the entry helper's var416 reset, is **not fully resolved**. The parent agent's live test is decisive on the outcome: entering 2.14 from the world map with var416==2 (one-shot, pre-entry) did **NOT** install Patch A — the live map had zero 0x0406/0x0409/0x040a cells. So the dispatcher's var416==2 branch does **not** fire on a world-map entry (either the dispatcher is skipped on that path — e.g. by the BRFLAG flag234 gate — or it runs after the var416 reset). **Do not rely on the dispatcher to install Patch A on entry; the Spat cutscene (Hamigos #2) is the live path.** [verified — live test + decode]

### 3.5 The var125>=2 patch (src 0x082ae7fc) [high]

The OP35 at 0x08067421 uses src 0x082ae7fc — a third patch blob, installed only when var125>=2 (i.e. after the var125=1 cutscene has run and var125 advanced). It is not Patch A and is not relevant to the var125=0→1 entry. Its contents were not decompressed here. [high — address/src verified, contents not decompressed]

---

## 4. The var416 entry-reset — and its flag234 exception [verified]

2.14 entry `0x08065c60`: CALL 0x08066dfa; CALL 0x08066ea5; then main loop 0x08065c6a. (Referrers confirmed: 0x08066dfa ← 0x08065c61; 0x08066ea5 ← 0x08065c66.) [verified]

Entry helper `0x08066dfa`: **BRFLAG flag234 → 0x08066ea4 (RET)**; FLAG724=0; BR var125>=2 → 0x08066e2c; BR var125==1 → 0x08066e23 (SETVAR var416=4, JMP 0x08066e49); else SETVAR var416=0, JMP 0x08066e49. At 0x08066e49: **SETVAR var416=0**, then SEL=VAR125, SWITCH n=8 → var429 mapping. [verified — prior trace]

**Nuance (new):** the reset is conditional on flag234==0. If flag234 is set on entry, the helper RETs immediately and var416 is **not** reset. The dispatcher-call fragment is likewise gated by BRFLAG flag234 (0x0806707b). So flag234 is a "skip 2.14 setup" flag. When flag234 is set in normal play is not established here. In the probe lineage flag234 is evidently 0 (var416 was 0 on entry; the parent's pre-entry var416=2 one-shot was wiped). [verified for the code; flag234's set sites not traced]

**Consequence for the live recipe:** a pre-entry var416=2 one-shot is futile (wiped by the reset, and the dispatcher does not install Patch A on world-map entry). var416 must be set **during the visit** via the two Hamigos picks. [verified]

---

## 5. The other var416=2 writer — 0x08061269 (different room) [high]

The var416=2 fragment at 0x08061269:

```
0x08061262: op 0x13
0x08061269: SETVAR var416=2
0x0806126d: NATIVE 0x08049991
0x08061274: NATIVE 0x080172e9
0x0806127a: BR var110==0 -> 0x08061288
0x08061284: FLAG252=0
0x08061288: CALL 0x08060faf
0x0806128d: CALL 0x08060441
0x08061292: CALL 0x08060b0e
0x08061297: SETVAR var40=9
0x0806129b: RET
```

It is reached via **BR var40==12 → 0x08061262** from a var40 dispatcher at 0x080611d1:

```
0x080611d1: op 0x33 (BRFLAG) -> 0x0806129c
0x080611d9: BR var40==10 -> 0x08061214   (SETVAR var416=7)
0x080611e3: BR var40==12 -> 0x08061262   (SETVAR var416=2 fragment)
0x080611ed: SETVAR var416=1
0x080611f1: NATIVE 0x08049991
0x080611ff: CALL 0x08060faf
0x08061204: CALL 0x0806034d
0x08061209: SETVAR var40=9
0x0806120d: op 0x13
0x08061214: (SETVAR var416=7) ...
```

**Room attribution [medium]:** this dispatcher is at 0x080611xx, well below 2.14's script block (0x08065c60+), and it sets var40=9. var40 is the room/scene-progress var (var40=14 in the 2.14 load fragment at 0x08067360; var40=9 here). The fragment's CALL targets (0x08060faf, 0x08060441, 0x08060b0e, 0x0806034d) are in the 0x08060xxx block. The dispatcher has **no u32 referrer** to its start (0x080611d1), so its caller is unresolved (SWITCH entry or fall-through). It is **not** a 2.14 fragment. The most likely attribution is an earlier Sunny Peak room's transition/entry code (the var40 values 9/10/12 suggest a staged progression), but the exact room is **not established**. [medium — the code is verified; the room attribution is inferred]

**Why it does not help the 2.14 gate:** even if this setter fires in its own room, var416 is reset to 0 on every 2.14 entry (flag234==0). It cannot carry var416==2 into 2.14. It is therefore **moot for the SEL-9 gate**. (It may matter for that other room's own logic, which is out of scope.) [high]

---

## 6. Exact live recipe to install Patch A (and reach var125=1)

**Precondition:** 2.14, var125=0, during a single visit (var416 resets to 0 on entry). The Nov-10 probe lineage is suitable. Do NOT save (Shift+F4) during the probe — QS4 must stay `wild-619-mightt-learned` (md5 b9056990). Verify speed is 100% and the emulator is unpaused before input.

### Stage 1 — Arm var416 with two Hamigos picks (SEL-5 menu)

1. Trigger the SEL-5 menu (ent 16 talk). The SEL-5 handler is 0x08065eb7; its MENU is @0x08065eca, count=6, items=[1,2,3,4,57,0] (pc=MENU+1 = **0x08065ECB** when open). The prior live work found the (16,18) south talk opens the ent-16 *dialogue* directly; the SEL-5 *menu* trigger cell/direction is the remaining live unknown — the 2026-11-10 probe did reach pc 0x08065ECB, so the menu is triggerable, but the exact cell is not recorded in this trace. Try the cells adjacent to ent 16 at (16,17) and watch for pc 0x08065ECB (not the generic-menu pc 0x08065E4B and not a bare dialogue).
2. In the SEL-5 menu, pick **item 5 (Hamigos, word 57)** — Down ×4 from cursor row 0, verify cursor_row=4 by RAM read, then select with a 2s X hold. Expect: the 1st-pick dialogue fragment (TEXTs 0x084768f6/0x0847690c) plays, then **var416=1**. Verify by a fresh one-shot read (var416 RAM 0x02003B30): expect 1.
3. Trigger the SEL-5 menu again and pick **Hamigos (item 5) a second time**. Expect: the **Spat cutscene** plays (TEXTs 0x08476937/0x08476977/0x084769cc/0x084769e4/0x084769fe/0x08476a14 — "Bwaaargh! I am not nice!! … Spat fell off the bridge! … this costume has wings! … super-mega unhappy!!"). Advance the TEXTs with 2s X holds (the cutscene dialogue rhythm). After it, **var416=2** and **Patch A is installed**. Verify: fresh read var416 (expect 2); fresh RAM map dump — expect 0x0406/0x0409/0x040a cells present (SEL-6: 52 cells cols 15–22 rows 11–20; SEL-9: col 14 rows 11–20; SEL-10: row 13 cols 15–17 + row 15 cols 18–22).

### Stage 2 — Step on a SEL-9 (or SEL-6/SEL-10) tile

4. With Patch A installed and var416==2, step onto the **SEL-9 feet strip: col 14, rows 11–20** (e.g. pin (14,15)). Feet tiles are AUTO — no X-press should be needed; watch pc and VAR96.
   - Expected: pc → SEL-9 handler 0x08065e23 → NATIVE (var416==2, fall through) → CALLs → JMP 0x08065fec (shared fragment) → CALL 0x08066781 → **SETVAR var125=1 @0x08066798** → Panda cutscene TEXT 0x08476b58 → var125=2 + RELOAD 20 (fragment 0x08066980). Read var125 only AFTER the cutscene has advanced / pc has returned toward the main loop.
   - Alternative: SEL-6 cell, e.g. (15,11), (22,14), or (15,20). Note the op 0x3c gate (§7 of the prior trace): if it branches to 0x08066032 → main loop with var125 still 0, the gate fired; try SEL-10 (16,13) or (20,15), or re-try after moving ent 16.
5. **Do NOT use (16,15)** — inside the NPC collision rect. Do NOT use (20,19)/(20,20) — not SEL-6/9/10 cells (generic menu only).

### Caveats for the live run
- **OP41/VAR96 caveat [medium]:** OP41 reads the ROM base attr blob, not the RAM map with OP35 patches, so OP35-installed feet tiles may never set VAR96. The main loop goes to SEL dispatch when var96==0, so a feet tile that leaves VAR96 at 0 still reaches the dispatch — but whether the SEL register then holds 6/9/10 (vs. a stale/0 value from the base blob) is **unproven for these tiles**. If standing on a Patch A cell does nothing (pc stays at main loop 0x08065c6a, VAR96 stays 0, SEL stays 0/1), try a single 2s X hold while standing on the cell (the front/tile-B sampler reads the RAM map and may dispatch it). If still nothing, report the pc/VAR96/SEL reads — do not burn time re-stepping the same cells.
- **var416 must stay 2 through stage 2:** do not leave 2.14 between the Hamigos picks and the tile step (leaving and re-entering resets var416 to 0 and the dispatcher installs Patch B, not Patch A — the parent's live test proved the re-entry path does not install Patch A).
- **The SEL-5 menu trigger cell is the one live unknown in stage 1.** If no adjacent cell opens pc 0x08065ECB, the fallback is a one-shot var416 set *during the visit* (set var416=1, then trigger SEL-5 → Hamigos → the subroutine's BR var416==1 fires → Spat cutscene → var416=2). That tests the cutscene+Patch A path without needing the natural 1st pick. (One-shot var sets during a visit are established verification technique; a *pre-entry* var416=2 one-shot is futile — §4.)

### What NOT to do
- Do not set var416=2 before entering 2.14 and expect Patch A — the entry reset wipes it and the dispatcher does not install Patch A on world-map entry (parent live test, 2026-11-11). [verified]
- Do not re-talk to Panda (SEL-7) at var125==0 expecting var125=1 — the lesson sub skips the SETVAR var125=3 when var125!=2. [verified — prior trace §3.3]
- Do not re-pick items in the generic menu (pc 0x08065E4B) expecting var125 to move — none of its item handlers touches var125. [verified — prior trace §5]
- Do not step on (15,11)/(22,14)/(15,20) *before* the two Hamigos picks — Patch A is not installed yet, so those cells are plain floor. [verified — live map dump]

---

## 7. What is still unknown

1. **The exact SEL-5 menu trigger cell/direction.** The SEL-5 menu (pc 0x08065ECB) was reached in the 2026-11-10 probe, but the cell is not recorded. The (16,18) south talk opens the ent-16 dialogue, not the menu; (15,17)/(17,17)/(16,16) talks do nothing (parent live probe, 2026-11-11). The menu trigger is a live question. [open — live]
2. **Whether OP35-installed feet tiles dispatch live** (OP41/VAR96 vs. tile-B sampler). See §6 caveats. Needs a live stand-on-cell test after Hamigos #2. [open — live]
3. **op 0x3c's exact condition** (gates SEL-6/SEL-10). Hypothesis: entity-16 animation/state (operand pointer 0x086920c0, first byte 0x10=16). Needs a Ghidra decompile of the op 0x3c handler (find the script-op dispatch table). [open — static]
4. **When flag234 is set** (it skips both the var416 entry-reset and the dispatcher call). Its set sites were not traced. If flag234 is set on some entry path, var416 could persist into 2.14. [open — static, low priority]
5. **Room attribution of the var40 dispatcher (0x080611d1) and its var416=2 fragment (0x08061262).** No u32 referrer to 0x080611d1; likely an earlier Sunny Peak room (var40=9/10/12 staging). Moot for the 2.14 gate (entry reset). [open — static, low priority]
6. **Contents of the var125>=2 patch (src 0x082ae7fc, OP35 @0x08067421).** Not decompressed; not relevant to the var125=0→1 entry. [open — static, low priority]
7. **What the op 0x13 fragments do** (0x08061262, 0x080670c0 region — repeated `13 <u8> <u16> <u32-anim-ptr>` patterns). Probably entity/animation setup ops. Not needed for the trigger question. [open — static, low priority]

---

## Appendix — key addresses and raw bytes

| Item | Address | Bytes / value |
|------|---------|---------------|
| Spat fragment start | `0x080665a8` | CALL 0x084b3b85; TEXT 0x08476937; …; OP35 @0x080666f2; RET @0x08066701 |
| CALL → Spat fragment | `0x080664fd` | `1e a8 65 06 08` = CALL 0x080665a8 (in Hamigos subroutine, var416==1 branch) |
| Hamigos subroutine | `0x0806648e` | BR var416==1 → 0x080664d1; fall-through → CALL 0x08066577, SETVAR var416=1 |
| 1st-pick dialogue | `0x08066577` | TEXTs 0x084768f6/0x0847690c; RET @0x080665a7 |
| SEL-5 item-5 handler | `0x0806634b` | CALL 0x0806648e; JMP main loop (SWITCH table entry @0x08065ee6) |
| SEL-5 MENU | `0x08065eca` | count=6 items=[1,2,3,4,57,0]; pc 0x08065ECB when open |
| Patch A OP35 (Spat) | `0x080666f2` | `35 40 ea 2a 08 d0 e2 01 02 60 00 28 00 60 00` (src 0x082aea40) |
| Patch A OP35 (dispatcher) | `0x080673ec` | identical operands (src 0x082aea40); + RECORDS 0x080674d4; RET |
| Patch B OP35 | `0x080673ac` | src 0x082ae5c0 (in dispatcher; var125=0 path) |
| var125>=2 OP35 | `0x08067421` | src 0x082ae7fc (not decompressed) |
| Dispatcher | `0x080673a2` | BR var125>=2 → 0x08067421; OP35 Patch B; BR var125>=2 → 0x0806740e; BR var416==2 → 0x080673ec; BR var416==4 → 0x080673fb; RECORDS 0x080674c0; RET |
| Dispatcher callers | `0x080670cf`, `0x0806730d` | CALL 0x080673a2 (room-load fragments; 0x0806730d reached via CALL @0x08067083, gated by BRFLAG flag234 @0x0806707b) |
| Entry reclist | `0x080674c0` | ent 16 SEL-5, ent 19 SEL-4, ent 28 SEL-7 (+ terminators) |
| Post-cutscene reclist | `0x080674d4` | ent 19 SEL-4, ent 28 SEL-7 (ent 16 removed) |
| var125>=2 reclist | `0x080674e0` | ent 28 SEL-7 only |
| var40 dispatcher | `0x080611d1` | BR var40==10 → var416=7; BR var40==12 → 0x08061262 (var416=2); else var416=1 |
| var416=2 (other room) | `0x08061269` | SETVAR var416=2 (in var40 dispatcher; not a 2.14 fragment) |
| var416 RAM | `0x02003B30` | byte var (base 0x02003990 + 416) |
| var125 RAM | `0x02003A0D` | byte var (base 0x02003990 + 125) |
| Spat TEXTs | `0x08476937`/`0x08476977`/`0x084769cc`/`0x084769e4`/`0x084769fe`/`0x08476a14` | "Bwaaargh! I am not nice!! … Spat fell off the bridge! … this costume has wings! … super-mega unhappy!!" |
| 1st-pick TEXTs | `0x084768f6`/`0x0847690c` | (Hamigos 1st-pick dialogue; text not decoded) |

**Probe scripts:** `spat_a.py`–`spat_o.py` in `~/workspace/hamtaro/` (linear decodes + whole-ROM u32 referrer scans + reclist dumps).

**Files referenced:** `hamtast_var125_entry_trace_2026-11-11.md` (prior trace — SEL table, NATIVE JNE, var416 reset, op 0x3c, Patch A/B decompression), `hamtast_sel6910_trace_2026-11-11.md` (SEL-9 gate, generic menu).
