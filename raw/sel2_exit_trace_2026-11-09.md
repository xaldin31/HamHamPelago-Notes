# SEL=2 exit in Sunny Peak 2/1 (route to 2/11) — static trace

**Date:** 2026-11-09
**Author:** sel2 trace subagent
**ROM:** `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (read-only; local testing only)
**Tooling:** hamtools `events.walk` + capstone (Thumb), probes `sel2_a.py`–`sel2_r.py` in `~/workspace/hamtaro/`
**Context:** Live, stepping on the pin at tile (10,28) in 2/1 fires SEL=2, runs a var96=88 cutscene
(pc `0x084aca45`), then the game goes to scene 10 pc `0x080ced9e` and lands on the TITLE SCREEN instead
of 2/11. Walking north at col 21 also resets to title; south/west/east edges are terrain-blocked. The
Blushie (word 60) and Offdoff (word 61) lessons live in 2/11, so this blocks their live verification.

---

## 0. Verdict (summary)

**Q1 — What SEL=2 should load: 2/11 (scene 2, sub 11). Confirmed.** The 2/1 SEL dispatch
(SWITCH n=6 at `0x08057531`) maps SEL=2 → handler `0x08057999`, which sets var96=88, CALLs the
cutscene `0x084aca30`, then executes **RELOAD 11** (`0d 0b` at `0x08057a15`). The scene-2 descriptor
array has a valid sub-11 entry (entry_fn `0x080625f0`, data `0x08063650`), and the 2/11 entry fragment
is a real room fragment (CALLs, BRFLAG, var96 dispatch, SWITCH n=8). SEL=2 is unambiguously the
2/1→2/11 exit.

**Q2 — Where it fails: there is NO static defect in the transition code.** The full path was traced
instruction by instruction (§2–§4): the SEL dispatcher, the var96=88 setup, the cutscene (which
returns normally), the RELOAD 11 bytes, the RELOAD handler (`0x08001dbc`), the scene-entry fn
(`0x080009f8`), the scene-array-pointer table, the scene-2 array, and the scene-2 router are ALL
sound. The pickup note's hypothesis — "the RELOAD opcode or the scene-2 router is diverting it"
(`dynamic_testing_pickup_2026-11-06.md` line 831) — is **refuted by the static code**: the RELOAD
opcode reads the scene byte and the operand correctly, the scene-entry fn indexes the correct array,
and the router is not even involved in a RELOAD. **The live scene-10 landing is therefore a
LIVE-STATE issue, not a static code defect.** The leading live-state hypothesis (§5) is that the
scene byte `[0x03002c48]` is 10 rather than 2 when RELOAD executes (it is the one input the RELOAD
handler trusts, and the summary already warns it is "NOT a stable scene ID") — but this hypothesis
is INCOMPLETE, because scene 10 + sub 11 would land at `0x080db63a` (sub 11), while the observed
stall pc `0x080ced9e` is in scene-10 **sub 1** (title screen). The exact live-state cause cannot be
pinned statically; it needs a live RAM read of `[0x03002c48]`, VAR15, SEL and VAR96 at the moment
RELOAD 11 executes (§5, falsifier).

**Q3 — Minimal ROM fix: NO clean 1-byte fix exists for this exit.** The RELOAD 11 instruction is
correct (`0d 0b`), the scene-entry mechanism is correct, and the 2/11 array entry is valid — there
is no wrong branch value to correct (unlike Hamtast, where a single `07 00` → `02 00` fixed a
mutually-exclusive branch). Changing the RELOAD operand would break a correct instruction. A ROM
fix would first require identifying the live-state root cause (§5). **No patch is proposed.**
(§6 gives the reasoning and the non-minimal alternative that was considered and rejected.)

**Q4 — Alternative static route to 2/11: YES, verified — the scene-2 router skip dispatch.**
Hold **var15=11** on the world map and enter Sunny Peak (LOAD scene 2). The scene-2 router
(`0x08057088`) takes the skip path (`BR var15>=1` → `0x080570ef`): SEL=VAR15=11 → SWITCH n=21
table[10] → **RELOAD 11 → 2/11**. This is the exact analogue of the proven var15=2 → 7/2 route
(fragment_router_2026-11-08.md §6) and bypasses the broken 2/1 SEL=2 exit entirely. (§7.)

**Confidence:** Q1 high. Q2 (no static defect) high — the RELOAD/handler/array/router were each
verified by raw-byte decode and, where relevant, capstone disassembly. Q3 (no clean 1-byte fix)
high, conditional on Q2. Q4 (var15=11 router route) high statically, untested live.

---

## 1. What SEL=2 in 2/1 should load — 2/11 (scene 2, sub 11)

### 1.1 The scene-2 descriptor array

The scene-array-pointer table is at **`0x08466944`**, indexed by scene (`table[scene]`).
Verified by raw scan (sel2_k.py):

| table index (scene) | array address |
|---|---|
| 0 | `0x08466970` |
| 1 (Clubhouse) | `0x08466990` |
| **2 (Sunny Peak)** | **`0x08466a00`** |
| 3 (Fun Land) | `0x08466b90` |
| 4 (Sandy Bay) | `0x08466d00` |
| 5 (Boo Manor) | `0x08466e40` |
| 6 (Wild Woods) | `0x084670a0` |
| 7 (Spat Tower) | `0x084671e0` |
| 8 (= scene 0 alias) | `0x08466970` |
| 9 (Boutique) | `0x08467260` |
| 10 (system/title/world map) | `0x084672b0` |

Scene-2 array base `0x08466a00`, 16 bytes per sub (entry_fn u32, data_ptr u32, w2 u32, w3 u32).
Relevant entries (sel2_c.py):

| sub | array addr | entry_fn | data_ptr |
|---|---|---|---|
| 0 (router/hub) | `0x08466a00` | `0x08057088` | `0x00000000` |
| 1 (2/1) | `0x08466a10` | `0x080574f8` | `0x00000000` |
| 8 (2/8) | `0x08466a80` | `0x0805ec20` | `0x084a6470` |
| 9 (2/9) | `0x08466a90` | `0x0805f730` | `0x08061634` |
| 10 (2/10) | `0x08466aa0` | `0x080616d0` | `0x080625b8` |
| **11 (2/11)** | **`0x08466ab0`** | **`0x080625f0`** | **`0x08063650`** |

Cross-checks: sub 1 entry_fn `0x080574f8` is the 2/1 entry fragment and the live 2/1 pc
`0x08057504` sits 12 bytes inside it. Sub 9 entry_fn `0x0805f730` matches the ex29 report's
2/9 entry. Sub 8 entry_fn `0x0805ec20` is just before the 2/8 dispatch SWITCH n=12 at
`0x0805ec59`. The array base is therefore correct, and **sub 11 exists with a valid,
non-zero entry_fn (`0x080625f0`) and data_ptr (`0x08063650`)**. The array is not the problem.

The 2/11 entry fragment at `0x080625f0` is a real room fragment (sel2_h.py):
```
CALL 0x08063052 ; CALL 0x08063063
BRFLAG flag459 (0x1cb) sense=0 -> 0x080628b1
BR var38==1 -> 0x0806283c
op 0x05 ; op 0x21 ; op 0x41 ...
BR var96==4 -> 0x0806267a ; BR var96==2 -> 0x080626c3
BR var96==3 -> 0x080626ac ; BR var96==5 -> 0x080626ac
SWITCH n=8 -> [0x08062709, 0x0806270f, 0x0806272a, 0x08062745,
               0x08062760, 0x080627a8, 0x080627d7, 0x08062815]
```
Its data_ptr `0x08063650` points to a plausible table (first u32 `0x00000018` = 24, then
pointers `0x08017b21`, `0x08017b39`, …). 2/11 is a fully-formed subscene, not a stub.

### 1.2 The 2/1 SEL dispatch — SWITCH n=6 at `0x08057531`

The 2/1 entry fragment (`0x080574f8`, sel2_d.py / sel2_e.py):
```
0x080574f8: CALL 0x08057825 ; CALL 0x080575b9
0x08057502: op 0x05 ; op 0x21 ; op 0x41 (8 bytes)
0x0805750c: BR var96==0 -> 0x08057531        ; wait loop
0x08057516: op 0x28 (SEL = engine subtype)  ; var96 != 0 path
0x0805751b: SWITCH n=5 -> [0x08057502, 0x08057853, 0x08057840, 0x0805755a, 0x08057550]
0x08057531: SWITCH n=6 -> [0x080578b4, 0x08057957, 0x08057a17, 0x08057b18, 0x08057b48, 0x08057d18]
```
This mirrors the 2.9 structure (ex29): a wait loop, a subtype SWITCH (n=5) for the
destination-menu path when var96 != 0, and the main SEL dispatch (n=6) when var96 == 0
(free-roam, tile trigger pending). The SWITCH op (`0x1d`) indexes **table[SEL−1]**
(fragment_router §4; handler `0x080029fc` does `subs r0,#1` before indexing), so:

| SEL | SWITCH n=6 target | handler |
|---|---|---|
| 1 | `0x080578b4` | CALL `0x084a9eee` + MENU 4 items (generic word menu) |
| **2** | **`0x08057957`** | **trigger dispatcher → 2/11 exit (§2)** |
| 3 | `0x08057a17` | CALL `0x084a9eee` + MENU 6 items |
| 4 | `0x08057b18` | CALL + MENU 4 items (generic) |
| 5 | `0x08057b48` | BRFLAG-conditional, then CALL + MENU |
| 6 | `0x08057d18` | CALL + MENU 4 items (generic) |

The pin at tile (10,28) sets SEL=2 (position trigger). The wait loop sees var96==0, jumps to
the n=6 dispatch, and SEL=2 → `0x08057957`. **SEL=2 is the 2/1→2/11 exit selector.**

---

## 2. The SEL=2 handler, step by step (2/1 → cutscene → RELOAD 11)

### 2.1 The dispatcher at `0x08057957` (sel2_i.py)

The SEL=2 target is not a single handler but a **trigger dispatcher**: four
(op `0x23`, op `0x22`) pairs, each checking a trigger record (operand pointers
`0x080574bc`, `0x080574ac`, `0x080574b4`, `0x0805749c`; condition pointer `0x080574e4`)
and branching to a sub-handler on match; if none match, `JMP 0x08057502` (wait loop).

| pair | op 0x22 target | sub-handler |
|---|---|---|
| 1 | `0x08057999` | **var96=88 cutscene + RELOAD 11 (§2.2)** |
| 2 | `0x08057840` | `op 0x0b` + CALL `0x080d01c4` + CALL `0x080575a4` + JMP wait loop |
| 3 | `0x08057853` | `op 0x0b` + CALL `0x080d0fb0` + CALL `0x080575a4` + JMP wait loop |
| 4 | `0x08057866` | CALL `0x084a9eee` + MENU 4 items (generic) |

The live observation (var96=88 cutscene runs) proves the **first pair matches** for the
(10,28) pin — `0x08057999` is the only sub-handler that sets var96=88 and CALLs the
cutscene. The other three pairs are lesson/menu handlers for other triggers in the room.

### 2.2 The 2/11 exit handler at `0x08057999` (sel2_i.py / sel2_e.py)

```
0x08057999: NATIVE 0x0804a541        ; snapshot player pos -> word vars 16/17, facing -> VAR17
0x0805799e: op 0x10 (6 bytes)
0x080579a4: SETVAR var96=88         ; 2d 60 00 58 — the cutscene/walk ID
0x080579a8: SETVAR var97=24         ; 2d 61 00 18
0x080579ac: SETVAR var98=152        ; 2d 62 00 98
0x080579b0: SETVAR var99=56         ; 2d 63 00 38
0x080579b4: SETVAR var100=120       ; 2d 64 00 78
0x080579b8: SETVAR var101=0         ; 2d 65 00 00
0x080579bc: NATIVE 0x080152b1
0x080579c2: BRFLAG flag16 sense=0 -> 0x08057a06   ; if FLAG16==0, skip the cutscene tail
0x080579ca: NATIVE 0x08049649
0x080579d0: op 0x2f (8 bytes)
0x080579d8: CALL 0x084aca30          ; the var96=88 cutscene routine (§3)
0x080579dd: op 0x10 (6 bytes)
0x080579e3: SETVAR var96=88         ; re-asserted after the cutscene
0x080579e7: SETVAR var97=24
0x080579eb: SETVAR var98=152
0x080579ef: SETVAR var99=56
0x080579f3: SETVAR var100=120
0x080579f7: SETVAR var101=1         ; was 0 before the cutscene, 1 after
0x080579fb: NATIVE 0x080152b1
0x08057a01: JMP 0x08057a09
0x08057a09: CALL 0x084a9fcc
0x08057a0e: op 0x13 (7 bytes: 13 06 01 51 2d 6b 08)  ; struct entry, data 0x086b2d51
0x08057a15: RELOAD 11               ; 0d 0b — verified raw bytes (sel2_m.py)
```

Both FLAG16 branches converge at `0x08057a09` → **RELOAD 11 is unconditional in this
handler** (as the pickup note stated). var96–var101 are the walk parameters for the cutscene
(var96=88 is the walk ID; var97–var100 are coordinates; var101 is a phase flag, 0→1 across
the cutscene). NATIVE `0x0804a541` (sel2_q.py) only snapshots the player entity position
(x at ent+`0x1a` → word var 16, y at ent+`0x22` → word var 17, facing low nibble → VAR17);
it does not write the scene byte.

---

## 3. The cutscene routine `0x084aca30` — returns normally; exonerated

(sel2_e.py; callers confirmed by walker edges + raw scan — ~90 CALL sites ROM-wide, including
`0x080579d8` in this handler and `0x08057a99`. It is a SHARED generic walk routine, not
2/1-specific.)

```
0x084aca30: SETVAR var221=0                        ; 2d dd 00 00 (var 0xdd = 221)
0x084aca34: BRFLAG flag347 (0x15b) sense=1 -> 0x084aca44
0x084aca3c: BRFLAG flag16 sense=0 -> 0x084aca5d    ; FLAG16==0 -> RET (skip cutscene)
0x084aca44: op 0x05
0x084aca45: NATIVE 0x0804a24d                       ; walk engine (live pc)
0x084aca4a: <data block: dd 24 25 01 0d 00 00 01 ...>
0x084aca53: BR var221>=2 -> 0x084aca44              ; loop until var221 >= 2
0x084aca5d: RET (op 0x1f)
```

The walk engine NATIVE `0x0804a24d` was disassembled from its true even start `0x0804a24c`
(sel2_q.py; an earlier attempt from the odd address produced garbage). It reads a data block
(first byte = var index `0xdd` = 221), then reads VAR221:
- VAR221==0 → setup (`VAR222=0x80`, `VAR221=1`), then movement code.
- VAR221==1 → movement code (entity base `0x03002d88`, word vars `0x0201d0b0`, position math).
- VAR221>=2 → jump to `0x0804a42a` (done path).

The loop therefore runs the engine until VAR221 reaches 2, then RETs. The live observation
(var221 reached 2) matches normal completion, consistent with the pickup note. **The engine
reads/writes only vars and entity positions; it contains no reference to the scene byte
`0x03002c48` and no call to the scene-entry fn.** The cutscene is exonerated as a cause of
a scene change. (The two functions in the `0x08049xxx` region that DO reference the scene
byte — literals at `0x08049074` / `0x080492a0`, sel2_n.py — are a savestate serialiser that
only READS `[0x03002c48]`/`[0x03001f58]` into a save buffer; they do not write them.)

---

## 4. The RELOAD 11 mechanism — verified sound

### 4.1 RELOAD handler `0x08001dbc` (sel2_f.py, capstone)

```
push {r4, lr}
adds r1, r0, #0            ; r1 = operand pointer
ldr r4, [pc, #0x30]        ; r4 = [0x08001df4] = 0x03002c48 (scene byte)
ldrb r0, [r4]              ; r0 = current scene
ldrb r1, [r1]              ; r1 = RELOAD operand (new sub)
bl 0x080009f8              ; scene-entry fn (scene, sub)
ldrb r0, [r4]              ; post-load: if (scene-1) <= 8, call 0x08001458(1),
subs r0, #1                ;   then maybe 0x0800108c
... ; bl 0x0800ace4 ; bl 0x0800ad0c
pop {r4}; pop {r0}; bx r0
```

The handler reads the scene from `[0x03002c48]` and the sub from the RELOAD operand byte.
For the `0d 0b` at `0x08057a15`: sub = 11. If `[0x03002c48]` = 2, it calls the scene-entry fn
with (2, 11). The post-load calls (`0x08001458`, `0x0800108c`, `0x0800ace4`, `0x0800ad0c`)
run on every RELOAD and are not specific to this exit; other RELOADs in the same scene
(e.g. 2.9 sel-7 → RELOAD 8, sel-8 → RELOAD 10) work live, so they are not the culprit.

### 4.2 Scene-entry fn `0x080009f8` (sel2_f.py / sel2_g.py, capstone)

```
r0 = scene (byte), r3 = sub (byte, from r1)
strb r0, [0x03002c48]      ; scene byte = scene
strb r0, [0x02003990+0x0d] ; VAR13 = scene
strb r3, [0x03001f58]      ; subscene byte = sub
strb r3, [0x02003990+0x0e] ; VAR14 = sub
r5 = [table + scene*4]     ; table base 0x08466944 (§1.1) -> scene array
r0 = [scene_array + sub*16 + 4]   ; data_ptr
if data_ptr == 0: r7 = 0
else: r8 = data_ptr+4 ; r7 = [data_ptr+4]
r4 = scene_array + sub*16
... store [r4+0x0a], [r4+0x0b] bytes ...
r0 = [r4]                  ; entry_fn
str r0, [0x03002c50]       ; pc = entry_fn
... cleanup calls 0x0800ab24, struct setup ...
```

For (scene=2, sub=11): `table[2]` = `0x08466a00`; entry = `0x08466a00 + 11*16` =
`0x08466ab0`; entry_fn = `0x080625f0`; **pc = `0x080625f0`** (the 2/11 entry fragment).
The data_ptr `0x08063650` is non-zero, so the r7/r8 path is taken (no early-out). The
mechanism is exact and contains no scene-10 fallback, no off-by-one, and no conditional
that could divert a (2, 11) request.

### 4.3 The scene-2 router is not involved in a RELOAD — and is itself sound

The scene-2 sub-0 entry `0x08057088` (sel2_h.py) is the router:
```
CALL 0x0805717e ; CALL 0x080cbf80
BR var15>=1 -> 0x080570ef
BRFLAG flag2 sense=0 -> 0x080570ef
CALL 0x084a9f14 ; ... menu setup ... ; CALL 0x084a9ee0
MENU 6 items ; SWITCH n=6 -> RELOAD 1,2,3,4,5,6
op 0x17 1f ; LOAD 0
0x080570ef: SEL=VAR15 ; SETVAR var15=0
           SWITCH n=21 -> [0x0805714c .. 0x08057174]  (RELOAD 1..21)
```
It is the exact analogue of the scene-7 router (fragment_router §2): a skip dispatch on
var15 (SEL−1 indexing: SEL=k → table[k−1] → RELOAD k). It is entered only on LOAD scene 2
(sub 0), never by a RELOAD. **A RELOAD 11 does not pass through the router**, so the router
cannot divert it. The router is also independently sound (see §7 for its var15=11 use).

### 4.4 The 2/11 entry fragment does not load scene 10 for this entry (sel2_p.py / sel2_r.py)

The 2/11 entry's var96 branches:
- var96==4 → `0x0806267a`: CALL `0x08057191` (9-item destination menu) → SEL=VAR96 →
  SWITCH n=4 → [LOAD 2 (hub), CALL + loop, loop, **LOAD 10 (world map)**]. This is the
  standard destination-menu path; it is reached only when var96==4 (menu choice 4 → LOAD 10).
- var96==2 → `0x080626c3` (lesson handler, CALL `0x080d0fb0`, SETVAR var41=2).
- var96==3 / ==5 → `0x080626ac` (lesson handler, CALL `0x080d01c4`, SETVAR var41=1).
- Otherwise (var96=88) → SWITCH n=8 on SEL.

The LOAD 10 at `0x080626aa` is the destination-menu's world-map choice, reachable only via
var96==4 + menu choice 4. **var96=88 does not reach it.** The LOAD 2 at `0x08062699` is the
menu's hub choice, likewise gated on var96==4. For var96=88 the entry falls through to the
SWITCH n=8; with SEL=0 (normal room-entry state) it falls through the SWITCH to the room
setup. (Note: if SEL were still 2 on 2/11 entry, SWITCH n=8 SEL=2 → `0x0806270f` → CALL
`0x084aa569` → SWITCH n=2 → SEL=2 → `0x08062723` → CALL `0x080635e2` → RELOAD 1 → back to
2/1. That would be a bounce to 2/1, not to scene 10, and SEL is normally cleared on room
entry — flagged here as a minor untraced edge, not the observed failure.)

**Conclusion of §4: every static component of the 2/1→2/11 transition is correct. The
pickup-note hypothesis that "the RELOAD opcode or the scene-2 router is diverting it" is
refuted.** The RELOAD opcode reads its inputs correctly; the router is bypassed by design
and is itself sound; the scene-2 array entry for sub 11 is valid; the 2/11 entry fragment
contains no unconditional LOAD 10 for this entry state.

---

## 5. So why does live land on scene 10? — live-state hypotheses (not statically decidable)

The RELOAD handler's only scene input is the byte `[0x03002c48]`. If that byte is 10 rather
than 2 when RELOAD 11 executes, the scene-entry fn indexes `table[10]` = `0x084672b0`
(scene 10) instead of `table[2]`. The summary already warns this byte is "NOT a stable
scene ID — use pc + VAR207/VAR209 + subscene for room ID." The writers of `[0x03002c48]`
found by literal census (sel2_m.py, 7 hits) are: the scene-entry fn itself (`0x08000a3c`),
the RELOAD handler (`0x08001df4`), the LOAD handler (`0x08001e24`), two functions at
`0x08003aa4`/`0x08003b64`, and the savestate serialiser (`0x08049074`/`0x080492a0`, read-only).
No writer in the SEL=2 / cutscene path sets it to 10 — which is why this remains a
live-state question, not a static finding.

**Problem with the simple scene-byte hypothesis:** scene 10 + sub 11 would land at the
scene-10 sub-11 entry_fn `0x080db63a` (`0x08467360`: entry `0x080db63a`, data `0x00000000`),
but the observed stall pc `0x080ced9e` lies inside the scene-10 **sub-1** fragment
(`0x080cead4`–`0x080cf484`, sel2_l.py — a long title-screen setup: SETVARs, CALLs, palette/
sprite ops `0x18`/`0x06`/`0x35`). Sub 1 is reached from the scene-10 router
(`0x080cea78`: SEL=VAR15 → SWITCH n=13 → var15=1 → table[0] → RELOAD 1 → sub 1) after a
**LOAD 10**, not a RELOAD. So a complete explanation needs BOTH a LOAD 10 and var15=1 in
the live state — neither of which appears in the traced SEL=2 path. The live state at the
moment of failure therefore differs from the static path in a way this trace cannot see
(most plausibly a stale savestate: `sunny21-entry-2026-11-07.State` may carry a
`[0x03002c48]`/var15/SEL combination from an earlier world-map/title state, since savestates
restore RAM verbatim).

**What would settle it (live, not static):** at the moment RELOAD 11 at `0x08057a15`
executes (breakpoint or a one-shot RAM dump just before it), read `[0x03002c48]`
(scene byte), `[0x03001f58]` (subscene), VAR15 (`0x0200399F`), SEL (`0x03001fac`),
VAR96 (`0x020039F0`) and VAR221 (`0x02003A6D`). Predictions:
- If `[0x03002c48]`=2, VAR15=0, SEL=2, VAR96=88 → the static path is being followed and
  the failure is inside the scene-entry fn or later (would falsify §4 — unlikely given
  the verification, but this is the decisive test).
- If `[0x03002c48]`=10 → the scene byte is stale/wrong; the fix is to correct the
  entry state (fresh entry via the router, §7), not to patch the RELOAD.
- If a LOAD 10 is observed before the RELOAD (pc `0x08057955` or `0x080575a2` or
  `0x080626aa`) → the failure is a different path taking over, and the trace target
  shifts to that LOAD's caller.

---

## 6. Q3 — Is there a minimal (Hamtast-class) ROM fix? NO

The Hamtast fix worked because a single branch value was provably wrong (`BR var125==7`
in a context where var125 could only be 2 — mutually exclusive, so the lesson could never
fire). Here there is no analogous wrong value:

| candidate | why it is not a fix |
|---|---|
| RELOAD 11 operand `0x0b` → another sub | The operand is correct: 11 IS 2/11 (scene-2 array sub 11). Changing it sends the player to a different, wrong room. |
| RELOAD (`0x0d`) → LOAD (`0x0e`) at `0x08057a15` | LOAD 11 would be LOAD scene 11 (nonexistent; scene table has 0–10). LOAD 2 (`0e 02`) would enter the router — but only helps if var15=11, which the handler does not set; and it is a 2-byte change, not 1-byte, and it abandons the (correct) direct RELOAD for an unproven reason. |
| Skip the cutscene (change a BRFLAG sense / NOP the CALL `0x084aca30`) | The cutscene returns normally and its NATIVE does not touch the scene byte (§3). Skipping it would not fix a scene-byte problem, and the cutscene is a shared routine (∼90 callers) — patching it would affect every room. |
| Change a branch in the 2/11 entry fragment | The entry fragment is clean for var96=88 (§4.4); its LOAD 10 is gated on var96==4 + a menu choice, which does not occur here. |
| Change the scene-2 array sub-11 entry | The entry is valid (`0x080625f0` / `0x08063650`). Nothing to correct. |

**No patch is proposed.** A ROM fix can only be specified once the live-state root cause is
known (§5). Patching a correct RELOAD to work around an unknown live-state fault would be
exactly the kind of speculative change the Hamtast work avoided (there the branch was
proven wrong first). If the live test in §5 shows `[0x03002c48]`=10, the correct fix is
likely at the ENTRY into 2/1 (ensuring the scene byte is 2 — e.g. entering via the router,
§7) rather than in the exit handler.

A non-minimal alternative that was considered and set aside: rewrite the SEL=2 handler tail
to `SETVAR var15=11 ; LOAD 2` (route through the scene-2 router instead of the direct
RELOAD). That is a 6-byte replacement of a 2-byte RELOAD plus a preceding SETVAR, it
overwrites following code, and it is unjustified while the direct RELOAD is proven correct
statically. It is recorded here only so it is not re-proposed without the §5 live test.

---

## 7. Q4 — Alternative static route to 2/11: the scene-2 router skip dispatch (var15=11)

**Verified statically; bypasses the broken 2/1 SEL=2 exit entirely.**

The scene-2 router (`0x08057088`, §4.3) on LOAD scene 2 (sub 0):
```
BR var15>=1 -> 0x080570ef          ; var15 >= 1 -> skip dispatch
BRFLAG flag2 sense=0 -> 0x080570ef ; FLAG2 == 0 -> skip dispatch
... (6-item menu only when var15==0 AND FLAG2==1) ...
0x080570ef: SEL=VAR15 ; SETVAR var15=0
           SWITCH n=21 -> [0x0805714c, 0x0805714e, ..., 0x08057174]  (RELOAD 1..21)
```
Under SWITCH table[SEL−1] indexing, the table entries are consecutive RELOADs:
table[0]=`0x0805714c` (RELOAD 1), table[1]=`0x0805714e` (RELOAD 2), …,
**table[10]=`0x08057160` (RELOAD 11)**, …, table[20]=`0x08057174` (RELOAD 21).
So **SEL=11 (var15=11) → table[10] → RELOAD 11 → 2/11**. (sel2_d.py lists all 21 RELOADs
`0x0805714c`–`0x08057174`; sel2_h.py confirms the router bytes.)

**Live procedure (for the parent agent; NOT done here — static trace only):**
1. On the world map, set var15=11 (RAM `0x0200399F`) and hold it (the router reads it once
   on entry and then clears it with `SETVAR var15=0`, so a hold through the transition is
   required — same pattern as the var15=2 hold for 7/2, fragment_router §6).
2. World-map cursor 2 (Sunny Peak, VAR108=2), A-press → map fragment → `LOAD scene 2`.
3. Scene-entry fn (2, 0) → router → `BR var15>=1` → skip dispatch → SEL=11 → RELOAD 11.
4. Verify: scene 2, sub 11, pc in `0x080625f0`–`0x080628xx`; checkpoint `sunny-211-arrival`.
   Then verify Blushie prerequisites (VAR419=0, FLAG130=0, FLAG83=1 — already confirmed
   in `sunny21-entry`) and attempt the Blushie lesson (SEL=6 tile block rows 8–9, cols 24–28;
   NPC ents 13/21 at (24,8); attr_npc_pinning_2026-11-09.md).

This is the direct analogue of the proven var15=2 → 7/2 route: the same router pattern,
the same SWITCH off-by-one, the same hold-until-dispatch requirement. It does not depend on
the 2/1 SEL=2 exit, the var96=88 cutscene, or the `[0x03002c48]` value on entry to 2/1
(the router entry itself sets the scene byte correctly via the scene-entry fn).

**Other routes checked and ruled out:**
- Walking 2/1→2/11 by D-pad: the north exit at col 21 and the (10,28) sel=2 pin both reset
  to title live; south/west/east edges are terrain-blocked (task context). No other walking
  exit from 2/1 exists in the dispatch (only SEL 1–6, §1.2; SEL 1/3/4/6 are menus, SEL 5 is
  a BRFLAG-gated menu, SEL 2 is the broken exit).
- From 2/10 or 2/9: no RELOAD 11 in their dispatch tables (ex29: 2.9 handlers reload to
  2/8, 2/10, 2/12 only; 2/10's exits are the reunion tail to 2/9 and sel-1 gated on
  FLAG681==0). No other scene-2 room exits to 2/11.
- The destination menu (LOAD 2 = hub / LOAD 10 = world map) does not offer 2/11 as a
  choice; the hub (2/0) routes through the same scene-2 router, so var15=11 + LOAD 2
  from the hub would also work (same mechanism as the world-map route above).
- The 2/11 entry fragment's own LOAD 2 / LOAD 10 are exit choices (destination menu),
  not entries.

---

## 8. Corrections to prior material

- **`dynamic_testing_pickup_2026-11-06.md` line 831** ("the RELOAD opcode or the scene-2
  router is diverting it"): **refuted.** The RELOAD opcode (`0x08001dbc`) reads the scene
  byte and the operand correctly; the scene-entry fn (`0x080009f8`) indexes the correct
  array and sets pc to the correct entry_fn; the scene-2 router is not on the RELOAD path
  at all. The failure is a live-state issue (§5), not a defect in the RELOAD or the router.
- **No correction to the SWITCH off-by-one** (fragment_router §4): this trace relies on
  table[SEL−1] throughout and confirms it in three independent dispatches (2/1 n=6,
  scene-2 router n=21, scene-10 router n=13, 2/11 entry n=8).
- **The "var96=88 cutscene soft-locks" idea** (early live reading): refuted — the cutscene
  routine returns normally (var221 reaches 2) and its NATIVE does not touch the scene byte
  (§3). The stall is after the cutscene, at the title screen, not inside it.

---

## Appendix — key addresses

| Address | What |
|---|---|
| `0x08466944` | scene-array-pointer table (`table[scene]`) |
| `0x08466a00` | scene-2 array (sub 0 `0x08057088`, sub 1 `0x080574f8`, sub 11 `0x080625f0`) |
| `0x08466ab0` | scene-2 sub-11 entry (entry_fn `0x080625f0`, data `0x08063650`) |
| `0x08057088` | scene-2 sub-0 entry = router |
| `0x080570ef` | scene-2 router skip dispatch (SEL=VAR15; SWITCH n=21 → RELOAD 1..21) |
| `0x08057160` | RELOAD 11 (router table[10] target) |
| `0x080574f8` | 2/1 entry fragment |
| `0x08057531` | 2/1 SEL dispatch, SWITCH n=6 → SEL=2 → `0x08057957` |
| `0x08057957` | SEL=2 trigger dispatcher (op 0x23/0x22 pairs) |
| `0x08057999` | SEL=2 exit handler (var96=88 setup; NATIVE `0x0804a541`) |
| `0x080579d8` | CALL cutscene `0x084aca30` |
| `0x08057a15` | **RELOAD 11** (`0d 0b`) |
| `0x084aca30` | var96=88 cutscene routine (SETVAR var221=0; NATIVE `0x0804a24d`; BR var221>=2; RET) |
| `0x0804a24c` | walk-engine NATIVE (even start; reads VAR221, moves entity; no scene-byte write) |
| `0x0804a540` | NATIVE `0x0804a541` (player-pos snapshot → word vars 16/17, facing → VAR17) |
| `0x080625f0` | 2/11 entry fragment |
| `0x0806263e` | 2/11 entry SWITCH n=8 (on SEL) |
| `0x080626aa` | LOAD 10 in 2/11 (destination-menu world-map choice; gated on var96==4 + menu choice 4) |
| `0x08001dbc` | RELOAD handler (scene=`[0x03002c48]`, sub=operand → scene-entry fn) |
| `0x08001df8` | LOAD handler (scene=operand, sub=0 → scene-entry fn) |
| `0x080009f8` | scene-entry fn (pc = `table[scene][sub].entry_fn`) |
| `0x08467434` | script-VM opcode dispatch table |
| `0x080029fc` | SWITCH handler (op `0x1d`): table[SEL−1]; SEL==0 falls through |
| `0x080030fc` | SEL handler (op `0x29`): `[0x02003990+n]` → SEL `[0x03001fac]` |
| `0x080cea78` | scene-10 sub-0 router (SEL=VAR15; SWITCH n=13 → RELOAD 1..13) |
| `0x080cead4` | scene-10 sub-1 entry (title-screen setup; contains stall pc `0x080ced9e`) |
| `0x080db63a` | scene-10 sub-11 entry_fn (for the (10,11) hypothesis, §5) |
| `0x03002c48` / `0x03001f58` / `0x03002c50` | scene byte / subscene byte / script pc |
| `0x02003990` / `0x0200399F` / `0x020039F0` / `0x03001fac` | var base / var15 / var96 / SEL (u16) |

Probes: `sel2_a.py` (scene-2 array via router pointer), `sel2_b.py` (array scan),
`sel2_c.py` (descriptor-region dump), `sel2_d.py` (2/1 SWITCH/RELOAD census),
`sel2_e.py` (SEL=2 handler + cutscene decode), `sel2_f.py` (RELOAD handler +
scene-entry fn disassembly), `sel2_g.py` (scene-entry fn cont. + literals + 2/11 entry/data +
stall-pc region), `sel2_h.py` (2/11 entry walk + cutscene callers + scene-2 router),
`sel2_i.py` (SEL=2 handler region linear decode), `sel2_j.py` (natives, misaligned attempt),
`sel2_k.py` (scene-array-pointer table), `sel2_l.py` (scene-10 sub-1 walk + LOAD 10 census),
`sel2_m.py` (scene-byte literal census + RELOAD 11 bytes), `sel2_n.py` (savestate-serialiser
disassembly), `sel2_o.py` (op-0x22 sub-handlers + LOAD 10 @ `0x08057955` + scene-10 router),
`sel2_p.py` (2/11 SWITCH n=8 + RELOAD/LOAD census), `sel2_q.py` (walk-engine NATIVE,
correct even start), `sel2_r.py` (2/11 var96 handlers + LOAD 2/LOAD 10).

## Confidence and falsifiers

- **SEL=2 → 2/11 (Q1): high.** Falsifier: a live trace showing the RELOAD at `0x08057a15`
  is not reached from the (10,28) pin (e.g. a different op-0x22 pair matches instead).
  The var96=88 cutscene already corroborates the first pair.
- **No static defect in RELOAD/router (Q2): high.** Falsifier: the §5 live RAM test showing
  `[0x03002c48]`=2, VAR15=0, SEL=2, VAR96=88 at RELOAD time yet still landing on scene 10 —
  that would mean the defect is inside the scene-entry fn or later, contradicting §4.
- **No clean 1-byte ROM fix (Q3): high, conditional on Q2.** Falsifier: identification of a
  single wrong branch value in the SEL=2 path (none was found in the full decode).
- **var15=11 router route (Q4): high statically, untested live.** Falsifier: live test holding
  var15=11 on the world map and entering Sunny Peak lands anywhere other than 2/11.
