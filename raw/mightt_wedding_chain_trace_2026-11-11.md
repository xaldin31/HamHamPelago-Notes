# Might-T Wedding-Chain Trace — 2026-11-11

**Question:** Is ent 26 (Bog/monkey, SEL-7) placement in Wild Woods 6/18 story-gated on the
wedding (Vast-T) + inventor/wife reunion (Wake-Q), or is it absent from the shipped ROM?

**Verdict: (b) STILL ABSENT — no conditional placement exists even after the wedding.**

The wedding chain is real and fully traced: the Vast-T lesson in 6/9 sets var198=1, and the
6/18 SEL-6/SEL-7 handlers exist and advance var198 1→2→3. But the handlers have **no trigger
in 6/18**: the 6/18 entry code places only ent 19, ent 21 and ent 8 (byte-level PLACE census),
installs **no interaction reclist at all** (its RECORDS op has recl_src = 0x00000000), and
there is **no SEL-7 tile** in 6/18's live map. The wedding sets var198=1, but it does not
place ent 26, does not install a reclist, and does not create a SEL-7 tile — none of those
three things is conditional on any wedding/Wake-Q flag or var anywhere in the ROM. The
guides' route describes the *intended* design; the shipped ROM's 6/18 entry lacks the
placement and the record. This is the same bug class as Hamtast ent 28 in Sunny 2/14
(reclist present, no trigger) — except here even the reclist is not installed in 6/18.

**Three decisive facts (all traced, with addresses):**
1. **6/18 entry (0x080c413c) places no ent 25 or ent 26.** Complete PLACE census of the
   entry path (0x080c413c..0x080c4500, plus the installer 0x080c4203 and the CALL 0x080c4420):
   ent 19 at (30,17) or (21,15) [var182==19 branch], ent 21 at (4,13) ×2, ent 8 at (0,0)
   hide. No other PLACE. No BRFLAG/BRVAR-guarded PLACE for ent 25/26 was missed — the census
   is byte-level over the whole entry span, not path-dependent.
2. **6/18 entry RECORDS (0x080c43ac) has recl_src = 0x00000000 (NULL).** Byte-verified against
   the identical op in 6/14 (recl_src 0x080e3124), 6/17 (0x080c40d0) and 6/19 (0x080c6c00),
   which differ only in that field. Per the RoomInitializer decompilation (0x0800618c,
   ghidra_pass2), a NULL reclist zeroes the 32 interaction-record slots at 0x030021e0 — so
   6/18 has **no active interaction records**. No code in 6/18's entry installs any other
   reclist (no CALL/JMP to the 6/17 setup 0x080c3dfa anywhere in the ROM).
3. **The SEL-7 record lives in 6/17's reclist (0x080c40d0), which can never be active in 6/18.**
   6/17 has no RELOAD 18 exit (graph: 6/17 → 15, 16, 19). 6/18 is entered only from 6/14
   (RELOAD 18 @0x080c0507) and 6/19 (RELOAD 18 @0x080c5fd1). 6/14's reclist gives ent 26
   SEL 11; 6/19's gives ent 26 SEL 9. Even if the record slots were *not* zeroed on 6/18
   entry (the one remaining ambiguity — see §7.4), an inherited record would dispatch to the
   6/18 SEL-11 or SEL-9 handler, never the SEL-7 handler. SEL-7 is unreachable in 6/18 under
   either reading.

**Consequence for the pending user decision (2026-11-11 ~06:12 EST, ON HOLD pending this
trace and the Hamtast lever re-trace):** the question is NOT moot. The trace confirms that
no natural route places ent 26 in 6/18 — an injection (one-shot PLACE ent 26 + install the
6/17 reclist, or equivalent) or a ROM fix is the only way to reach the SEL-7 handler in
6/18. The decision itself remains the user's; this trace only establishes that the
story-gating hypothesis is false.

**Live state at trace time:** 6/19 free roam, VAR198=0, VAR425=0, VAR19=1, VAR201=2,
learned_count=85 (only Might-T unlearned, FLAG109=0). Checkpoint
`wild-619-hampact-2026-11-11.State` md5 e5e9ee4e.

**Method:** static only. hamtools `g11_lib.linear` decoding + whole-ROM raw-byte scans
(SETVAR/SETFLAG/PLACE/RECORDS patterns) on the base ROM
`~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`. No emulator, no ROM writes,
no repo edits. Probes `mw_a.py`–`mw_w.py` in `~/workspace/hamtaro/`. All SETVAR sites
below were re-verified byte-for-byte against the raw ROM bytes.

---

## §1 The wedding — Vast-T (word 38, FLAG108), 6/9

**The wedding IS the Vast-T lesson.** Vast-T = word 38, learn flag = 38 + 70 = **FLAG108**.

- **6/9 entry (0x080b9210)** dispatches on **var61**, the wedding stage var:
  `BR var61==0 → 0x080b98f5` (long cutscene) · `BR var61==3 → 0x080b9d03` ·
  `BR var61==4 → 0x080b9e65` · `BR var61==5 → 0x080b9f49` (award + Vast-T lesson).
- **var61==5 branch (0x080b9f49):** SETVAR var121=16, CALL 0x080d0fb0 (award routine),
  then the lesson: `BRFLAG flag108 → 0x080ba0f2` (skip if Vast-T already learned), else
  fragment **0x080ba059**: SETVAR var118=38, CALL 0x080d01c4 (lesson routine), then the tail:
  - SETVAR var61=6 @0x080ba0d7
  - SETVAR var178=2 @0x080ba0db
  - **SETVAR var198=1 @0x080ba0df** ← the wedding's only var198 write
  - JMP 0x080b9215 (back to the 6/9 loop)
- **var61==0 branch (0x080b98f5):** long cutscene (animation ops, OP35/OP06, TEXTs) ending
  with SETVAR var61=1 @0x080b9cf5 and **SETVAR var197=1 @0x080b9cf9** (byte-verified).
  var197=1 is the Heyhoo-menu arm in 6/14 (see §8).
- **var61==3 branch (0x080b9d03):** long cutscene; sets **FLAG172=1 @0x080b9e29** and
  SETVAR var61=4 @0x080b9e44 (byte-verified).
- **var61==4 branch (0x080b9e65):** long cutscene (the wedding-singer hunt / pre-ceremony);
  tail sets var61=4 again @0x080ba323 (byte-verified, post-lesson region).
- **var61==2** is set by a 6/9 main-loop SEL handler @0x080b942f (byte-verified; exact SEL
  not pinned — see §13).
- **var61==7** @0x080bbc29 is in 6/10 code (post-wedding stage, not part of the chain).

**Wedding choreography (var61):** 0 → 1 (6/9 cutscene, +var197=1) → 2 (6/9 SEL handler)
→ 3 (6/12 SEL-10, FLAG172 branch — see §4) → 4 (6/9 var61==3 branch, +FLAG172=1) →
5 (6/3 cutscene) → 6 (Vast-T lesson tail, +var198=1). The 3↔4 ordering is the one soft
spot: the 6/12 SEL-10 cutscene sets var61=3 and the 6/9 var61==3 branch sets var61=4
*and* FLAG172=1, while the 6/12 SEL-10 cutscene itself *requires* FLAG172==1 — so the
first FLAG172=1 must come from a different writer (see §4.3). The live probe (§11) reads
var61 after each step rather than assuming the order.

**6/3 cutscene (the var61=5 step):** 6/3 entry (0x080b3550) CALLs 0x080b36a6/0x080b36ab,
then `BR var61>=5 → 0x080b3648` (skip if already past), else a long cutscene flowing
linearly to **SETVAR var61=5 @0x080b363d**, CALL 0x084a9fcc, **RELOAD 9** (back to 6/9).
Entering 6/3 with var61<5 plays the cutscene and sets var61=5. 6/3 is reached from 6/9
(RELOAD 3) or from the world map via the var15 router (var15=3).

**6/13 is a pass-through to 6/9:** 6/13 entry (0x080be920) CALLs 0x080bf897/0x080bf8cd,
NATIVE 0x08020769, SETVAR var176=3, **RELOAD 9**. The guides' "wedding-singer hunt" in
6/13 is the entry cutscene; it bounces to 6/9.

## §2 Wake-Q (word 58, FLAG128) and the inventor/wife reunion — 6/6

Wake-Q = word 58, learn flag = 58 + 70 = **FLAG128**.

- **Lesson fragment 0x080b5b25:** `BRFLAG flag128 sense=1 → 0x080b5b5f` (RET if learned);
  else SETVAR var118=58, CALL 0x080d01c4 (lesson routine). **No var198 write in Wake-Q.**
- **Inventor/wife reunion (selector 17) award, 6/6 @0x080b5acd:** SETVAR var121=17,
  FLAG258=1, CALL 0x080d0fb0 (award), CALL 0x080b4d4a, … flows into the Wake-Q lesson
  fragment at 0x080b5b25 (the decode runs 0x080b5acd..0x080b5b24 RET, fragment follows
  immediately). So the reunion award flows into the Wake-Q lesson.
- **Wake-Q gates (audit §3): Ta-Dah learned (FLAG120) + FLAG173.** Both are **0 in this
  lineage** (2026-11-06 live read in 6/6: VAR130=10, past the Ta-Dah window; FLAG120=0,
  FLAG173=0; Ta-Dah likely MISSABLE if couple 9 is done first). **Wake-Q is gated off in
  this lineage and cannot be reached by play without a Ta-Dah recovery** (which is itself
  likely impossible — the Ta-Dah window is closed).
- **Wake-Q is NOT a code gate for Might-T.** Nothing in the var198 chain (SEL-6/SEL-7
  handlers, 6/11 fragment, 6/18 entry lesson) reads FLAG128, FLAG120, FLAG173, or any
  Wake-Q state. The guides list the reunion as *story order* (wedding → reunion → Bog),
  not as a mechanical prerequisite. The wedding alone (var198=1) is the only var198
  input to the Might-T chain. **The Wake-Q miss does not block the wedding, and the
  wedding does not unblock ent 26** — the two facts are independent.

## §3 var198 writer census — exactly 7 sites, all byte-verified

Whole-ROM raw-byte scan for SETVAR var198 (`2d c6 00 <val>`), re-verified byte-for-byte:

| Value | Address | Room / context |
|---|---|---|
| =1 | **0x080ba0df** | 6/9 Vast-T lesson tail (the wedding). Only wedding write. |
| =2 | **0x080c47a5** | 6/18 SEL-6 item 1 (Hamha) handler 0x080c475e tail. |
| =3 | **0x080c4c7a** | 6/18 SEL-7 item 3 (Tack-Q) cutscene tail 0x080c4c6f. Also sets var19=3 @0x080c4c73 (the ONLY var19=3 site ROM-wide). |
| =4 | **0x080bd040** | 6/11 fragment 0x080bcf33→0x080bd036 tail. Also sets FLAG197=1 (Medicine Fruit) @0x080bd03c. |
| =5 | **0x080c5164** | 6/18 entry lesson tail (after the var198==4 lesson cutscene). |
| =6 | **0x080c525b** | 6/18 award tail (var121=18, var175=5, FLAG696=1, auto-RELOAD 19). |
| =7 | **0x080c4436** | 6/18 entry CALL 0x080c4420 (see §3.1). |

**The var198 state machine:** 0 →(wedding, Vast-T)→ 1 →(6/18 SEL-6 item 1)→ 2
→(6/18 SEL-7 item 3)→ 3 →(6/11 fragment, var425>=1 + var96!=1)→ 4 →(6/18 entry
lesson)→ 5 →(award tail)→ 6. Value 7 is a separate branch (below), not part of the
main chain. Every step except the first is inside 6/18 or 6/11, and steps 1→2→3 all
require the 6/18 SEL-6/SEL-7 handlers to be triggerable — which is exactly what is
missing (§7).

### §3.1 var198=7 — correction of the w618 trace (inversion)

6/18 entry CALL 0x080c4420 decodes as: NATIVE 0x08020769;
`BRFLAG flag400 sense=0 → 0x080c443a` (branch if FLAG400 is **clear**, skipping the set);
SETVAR var198=7 @0x080c4436; then FLAG685=0, FLAG695=0, RET.
So **var198=7 is set iff FLAG400==1** — the w618 trace's "iff FLAG400==0" is **inverted**.
FLAG400 has 3 set sites (0x0804d98a, 0x080530c9, 0x080ca9f8 epilogue); live FLAG400=0, so
var198=7 never fires in this lineage. Not a blocker, and not part of the Might-T chain
(the 6/18 entry lesson branches on var198==4, and the SEL-6 handler branches on
var198==6 — a var198=7 value would skip both).

### §3.2 var19 census (for the SEL-7 staging)

Whole-ROM scan for SETVAR var19 (`2d 13 00 <val>`): =1 @0x0804dacd, =1 @0x08061f75,
=2 @0x08063aad, =1 @0x080684db, **=3 @0x080c4c73** (SEL-7 cutscene tail — the ONLY =3
site ROM-wide), =1 @0x080c5036 (6/18 entry cutscene — resets var19=1 when the Medicine
Fruit is consumed). (Two further hits at 0x082ad88b and 0x084f0900 are data-region false
positives.) Live VAR19=1 — consistent with the entry cutscene having reset it, or with
the SEL-7 cutscene never having run.

### §3.3 var61 stage-var census (for the wedding choreography)

Whole-ROM scan for SETVAR var61 (`2d 3d 00 <val>`), script sites only (three data-region
false positives at 0x08467570, 0x08540b34, 0x0861ecc6 excluded): =5 @0x080b363d (6/3
cutscene), =2 @0x080b942f (6/9 SEL handler), =1 @0x080b9cf5 (6/9 cutscene tail),
=4 @0x080b9e44 (6/9 var61==3 branch), =6 @0x080ba0d7 (Vast-T tail), =4 @0x080ba323
(6/9 post-lesson), =7 @0x080bbc29 (6/10), =3 @0x080be243 (6/12 SEL-10 FLAG172 branch).
All byte-verified.

## §4 The 6/12 var61=3 step — SEL-10, FLAG172-gated

6/12 entry (0x080bd3f8): CALL 0x080bd802, CALL 0x080bd4d1, main loop, SWITCH n=18
(0x080bd431). The var61=3 site (0x080be243) is in the **FLAG172 branch target
(0x080be110)** of the SEL-10 handler (target[9] = 0x080be052):

- SEL-10 handler (0x080be052): `BR var19==3 → 0x080be0d8`; `BR var61>=3 → 0x080be06e`
  (skip if already past); `BRFLAG flag172 sense=1 → 0x080be110` (the wedding-arrangement
  cutscene); else → input poll → JMP loop.
- The 0x080be110 cutscene: op 0x44×2, CALLs, TEXT 0x849cd28, SETWORDVAR var34=152 /
  var35=120 / var36=192 / var37=120, SETVAR var225=2, var226=2, animation, TEXTs
  0x849cd50 / 0x849cd85 — the guides' wedding-arrangement texts ("Thank you so much. Now
  we can have our wedding." / "Let's have the ceremony right away. Let's go to the
  village!") — then **SETVAR var61=3 @0x080be243, RELOAD 9**.
- **Live map (traced):** 6/12 FEET SEL-10 rows 12–13 cols 23–27. So the step is: in 6/12,
  stand on the SEL-10 tile and trigger SEL-10 with var61<3 and FLAG172==1.

### §4.3 FLAG172 — the one choreography unknown

SETFLAG op layout confirmed as `46 <flag u16 LE> <value u8>` (FLAG197=1 is
`46 c5 00 01`; FLAG412=1 is `46 9c 01 01`). Whole-ROM scan for SETFLAG flag 172
(0x00ac): **0x0806ec90** (Fun Land scene-3 code), **0x080b9e29** (6/9 var61==3 branch),
**0x080ba2f9** (6/9 post-Vast-T code), **0x080ba528** (6/9), **0x080c1072** (6/14,
Red Marble grant region). The 6/9 var61==3 branch sets FLAG172=1 *and* var61=4, while
the 6/12 SEL-10 cutscene *requires* FLAG172==1 to set var61=3 — so the first FLAG172=1
in the chain must come from one of the other writers (most plausibly the Fun Land
0x0806ec90 site, whose enclosing routine was not decodable — the linear decoder fails
on animation-heavy code, a known limitation). **The exact first FLAG172 writer is
unpinned; the live probe reads FLAG172 at baseline and after each step rather than
assuming the order.** This does not affect the verdict (§7 is independent of it).

## §5 var425 writer census — exactly 20 sites; Wild Woods writers are only the three 6/7 exits

Whole-ROM raw-byte scan for SETVAR var425 (`2d a9 01 <val>`):

| Value | Address | Scene / context |
|---|---|---|
| =1 | 0x0806b7f0 | Fun Land scene-3 code |
| =2 | 0x0806b83f | Fun Land scene-3 code |
| =3 | 0x0806b8a7 | Fun Land scene-3 code |
| =0 | 0x0806b9af | Fun Land scene-3 code |
| =0 | 0x0806ba22 | Fun Land scene-3 code |
| =1 | 0x0806ba8a | Fun Land scene-3 code |
| =2 | 0x0806baf2 | Fun Land scene-3 code |
| =0 | 0x0806c12e | Fun Land scene-3 code |
| =0 | 0x0806c979 | Fun Land scene-3 code |
| =1 | 0x0806c9ad | Fun Land scene-3 code |
| =2 | 0x0806d284 | Fun Land scene-3 code |
| =0 | 0x0806d2b6 | Fun Land scene-3 code |
| =0 | 0x0806d2f8 | Fun Land scene-3 code |
| =0 | 0x08088753 | Sandy Bay scene-4 code |
| =0 | 0x0808894b | Sandy Bay scene-4 code |
| =0 | 0x0809ecda | Boo 5/7 drawer contents (var425 is also drawer VAR425) |
| =1 | **0x080b75c8** | **Wild Woods 6/7 exit** (byte-verified `2d a9 01 01`) |
| =2 | **0x080b8229** | **Wild Woods 6/7 exit** (byte-verified `2d a9 01 02`; tail 0x080b821e→0x080b8229→RELOAD 11 @0x080b8231) |
| =3 | **0x080b834e** | **Wild Woods 6/7 exit** (byte-verified `2d a9 01 03`; tail 0x080b8343→0x080b834e→RELOAD 11 @0x080b8356) |
| =0 | **0x080bcf51** | **6/11 fragment** — clears var425=0 (one-shot) before the var198=4 set |

**The only writers in Wild Woods scene code are the three 6/7 exits** (each followed by
RELOAD 11; the var425=2/3 tails also set var175). 6/7 SEL-1 (0x080b6f8d) is a direct
RELOAD 11 with NO var425 set — the var425 exits are the SEL-6 var175 branches / SEL-7
menu paths, exact SEL/tile not yet pinned (see §13). 6/7 entry 0x080b6b20, SWITCH n=7
targets [0x080b6f8d, 0x080b6ef5, 0x080b6f1b, 0x080b6f41, 0x080b6f67, 0x080b701e,
0x080b75d3].

**Caveat (labelled):** var425 is a single global byte var (0x02003B39). The 13 Fun Land
writes could in principle leave var425>=1 on arrival at 6/11 from another scene — but
their enclosing routines were not decoded here, and the 6/11 fragment clears var425=0
as a one-shot, so a stale value would only ever fire the fragment once. **The 6/7
detour is the known, traced route to satisfy the gate; the Fun Land writers are not
relied on.**

## §6 The medicine fruit / parakeet step — traced; the guides' parakeet has no grant

**The Medicine Fruit is FLAG197, granted in the 6/11 fragment together with var198=4:**

- 6/11 fragment 0x080bcf33→0x080bd036, reached **only** via the 6/11 entry
  `BR var425>=1 @0x080bc88a` (no CALL/JMP to 0x080bcf33 exists ROM-wide).
  The fragment: clears var425=0 @0x080bcf51 (one-shot), then
  `BR var19==3 → 0x080bcfc3` region, `BR var96==1 @0x080bcfc3` **skips** the var198=4
  set — so the fragment requires **var19==3 AND var96!=1 AND (entry) var425>=1** — then
  **FLAG197=1 (Medicine Fruit) @0x080bd03c + SETVAR var198=4 @0x080bd040**.
- The 6/18 entry cutscene then **clears FLAG197=0 @0x080c503a** (the fruit is consumed
  curing the monkey) and resets var19=1 @0x080c5036, before the var198==4 lesson branch.

**The guides' "shoot the green parakeet in the middle" has NO traced grant in 6/7.**
The backlog trace (§23) already established 6/7 has no ACORNS call; the Parakeet Acorn
(id 648) is UNFLAGGABLE. There is no SETFLAG for a parakeet/medicine-fruit flag in 6/7
code, and no var198/var425 write in 6/7 other than the three exits in §5. The most
plausible mapping is that the guides' parakeet step *is* the 6/7→6/11 transit that sets
var425 (the "medicine" is obtained by leaving 6/7 the right way, not by shooting a bird)
— or the parakeet is a visual/flavour element of the 6/7 minigame whose reward is the
var425-setting exit. **Either way, the mechanical requirement is var425>=1 on 6/11 entry,
satisfied by a 6/7 exit, and the fruit itself comes from the 6/11 fragment.** The 6/18
SEL-10 minigame (0x080c5276: op 0x44 ×2, CALL 0x084ac58d, OP05, NATIVE 0x08049649,
`BR wordvar0==128 → 0x080c52a1`, loop) is a sensor/minigame, not yet tied to the
parakeet step — it may be the parakeet-shooting mechanic, but it sets no var198/var425
or Medicine Fruit flag in its decoded head; its tail is undecoded.

## §7 The 6/18 entry — the decisive section

### §7.1 Complete PLACE census (byte-level, entry path 0x080c413c..0x080c4500)

The 6/18 entry (0x080c413c) CALLs 0x080c4420 (var198=7/flag clears, §3.1) then CALLs the
installer 0x080c4203 (tilemaps/graphics/PLACEs/RECORDS), then branches on var198==4
(lesson) or falls into the main loop (0x080c4150, SWITCH n=11 @0x080c417f). Independent
byte-level scan of the whole entry span for PLACE ops (op 0x0f) and cross-check by
linear decode of the installer:

- PLACE ent 19 at (30,17) @0x080c4351, and (21,15) @0x080c4364 — the var182==19 branch.
- PLACE ent 21 at (4,13) @0x080c4386 and @0x080c4399.
- PLACE ent 8 at (0,0) hide @0x080c4318.
- **No ent 25 PLACE. No ent 26 PLACE. No other PLACE.**
- The installer 0x080c4203 is tilemaps/graphics only; its RECORDS at 0x080c43ac is the
  only records install (see §7.2).
- The scan was byte-level over the entry span, not path-dependent — a BRFLAG/BRVAR-guarded
  PLACE for ent 25/26 anywhere in the entry path would have been caught. There is none.

### §7.2 The 6/18 RECORDS is NULL — no interaction records in 6/18

Byte comparison of the RECORDS op (0x20, 18 bytes) in four rooms — identical except the
reclist source field (+0x0e–+0x11):

| Room | RECORDS @ | recl_src |
|---|---|---|
| 6/14 | 0x080c02f6 | 0x080e3124 |
| 6/17 | 0x080c3dfa | 0x080c40d0 |
| **6/18** | **0x080c43ac** | **0x00000000 (NULL)** |
| 6/19 | 0x080c68b9 | 0x080c6c00 |

Per the RoomInitializer decompilation (0x0800618c, ghidra_pass2), a NULL reclist zeroes
the 32 interaction-record slots at 0x030021e0. So **6/18 installs no interaction
records and the slots are zeroed on entry**. No code in 6/18's entry installs any other
reclist, and there is no CALL/JMP to the 6/17 setup (0x080c3dfa) anywhere in the ROM
(fall-through only, inside 6/17's code).

### §7.3 Reclist inheritance — which SEL ent 26 gets, room by room

Reclists decoded directly from the ROM (pointer list + record structs; ent / SEL /
shape / behaviour / offsets):

| Room | Reclist | ent 25 SEL | ent 26 SEL | Notes |
|---|---|---|---|---|
| 6/9 | 0x080e2fa0 | — | **no record** | Only ents 30/32 (SEL 11/12) + terminator (ent 255). Ent 26 is placed in 6/9 at (5,10), (11,16), (16,18), (7,25) for cutscene visuals only — no interaction record. |
| 6/14 | 0x080e3124 | **SEL 10** (Red Marble) | **SEL 11** (Forked Branch) | Records: ent 25 SEL 10, ent 26 SEL 11 (each beh 2 collision + beh 0 action). |
| 6/17 | 0x080c40d0 | **SEL 6** | **SEL 7** | 12 records + terminator. Ent 25 SEL 6, ent 26 SEL 7 (each beh 2 + beh 0). **This is the reclist the w618 trace attributed to 6/18 — it is 6/17's.** |
| 6/18 | (NULL) | — | — | No reclist installed (§7.2). |
| 6/19 | 0x080c6c00 | SEL 8 | **SEL 9** | 17 records. Ent 26 SEL 9, ent 31 SEL 7 in 6/19. |

**Transit:** 6/18 is entered only from 6/14 (SEL-2 → RELOAD 18 @0x080c0507) and 6/19
(RELOAD 18 @0x080c5fd1). 6/17 has NO RELOAD 18 exit (graph: 6/17 → 15, 16, 19). So the
SEL-7 record is never the active reclist on entering 6/18 — and 6/18's own entry zeroes
the slots anyway. **Ent 26 is NEVER SEL 7 in 6/18 by normal transit.**

### §7.4 The one remaining ambiguity (does not change the verdict)

The op-0x20 handler resolves a reclist source < 0x10 "through pointer registers" — a
0x00000000 field could in principle mean "pointer register 0" rather than literal NULL,
and the RoomInitializer note flags that register 0's runtime value is unproven. But
under EITHER reading the verdict holds: if the slots are zeroed, there is no record to
hit; if they retain the previous room's reclist, the inherited SEL is 11 (from 6/14) or
9 (from 6/19), dispatching to the 6/18 SEL-11 handler (0x080c5310, a 4-item menu) or
SEL-9 handler (0x080c44f3, a 4-item menu) — never the SEL-7 handler (0x080c4980).
The SEL-7 handler is also unreachable by tile (no SEL-7 tile in 6/18's live map: FRONT
SEL-2 row 46; FEET SEL-1 cols 21–32 rows 7–9; FEET SEL-2 cols 38–42 rows 10–31) and has
no CALL/JMP caller ROM-wide (only the 6/18 SWITCH n=11 table references it). The
NATIVE 0x08020769 (called in 6/18's CALL 0x080c4420, the 6/17 setup, and the 6/14
post-installer) is undecoded — a shared setup native, not a per-room NPC placer — and
the live evidence (6/18 free roam, no ent 26 visible, pin (32,21)+X opening a
non-SEL-7 menu) agrees with the static census.

### §7.5 The 6/18 SWITCH n=11 (for reference)

Main loop 0x080c4150, SWITCH @0x080c417f: SEL-1 (0x080c458b) → RELOAD 14; SEL-2
(0x080c45a2) → RELOAD 19 (FRONT row 46, verified live); SEL-3/4 NPC dialogue; SEL-5/6/
7/8/9/11 4-item menus; SEL-10 minigame (0x080c5276). The SEL-6 handler (0x080c4708)
branches only on var198==6; its item-1 handler (0x080c475e) sets var198=2 @0x080c47a5.
The SEL-7 handler (0x080c4980) is a 4-item menu (MENU count=4 @0x080c4999, SWITCH
targets [0x080c4a06, 0x080c4a3c, **0x080c4a85**, 0x080c4ca7]); items 1/2/4 play TEXT
0x0849e528 ("not ready"), no var change; **item 3 (Tack-Q) → long cutscene (~15 TEXT
pages) → 0x080c4c6f: SETVAR var19=3 @0x080c4c73 + SETVAR var198=3 @0x080c4c7a**.
The 6/18 entry lesson (var198==4 → cutscene 0x080c4f90 → fragment 0x080c5655, gated
only on FLAG109) then awards (var121=18, var198=6, var175=5, FLAG696=1) and
auto-RELOADs 19. The lesson fragment gates on FLAG109 — the Might-T learn flag
(byte-verified: BRFLAG at 0x080c5655 is `33 01 6d 00 …`, flag 0x6d = 109, sense 1).

## §8 The 6/14 ent-26 placement and FLAG436 — dead in this lineage

The ONLY nearby ent-26 placement is in 6/14's setup chain (0x080c02b7): PLACE ent 21
(11,0) → `BRFLAG flag413 sense=0 → 0x080c02db` → PLACE ent 25 (24,27) @0x080c02cd →
`BRFLAG flag436 sense=0 → 0x080c02f1` → **PLACE ent 26 (32,20) @0x080c02e3** → CALL
0x080c1366 → RECORDS reclist 0x080e3124 @0x080c02f6.

- **FLAG436** (ent-26 gate): set sites — **only 0x080c07bb** (the Heyhoo cutscene in 6/14,
  0x080c0709: FLAG412=1 @0x080c071b, PLACE ent 26 (32,20) @0x080c07aa, FLAG436=1
  @0x080c07bb); cleared at 0x080c10cd (Forked Branch grant). The Heyhoo cutscene cannot
  re-run in this lineage: it is gated on `BRFLAG flag412 sense=1 → 0x080c07c4` (skip if
  FLAG412==1), and **FLAG412==1 already** (Forked Branch obtained live 2026-11-06).
  **FLAG436 can never be re-set to 1 by play in this lineage.**
- **FLAG413** (ent-25 gate): NO script writer sets it to 1 (only cleared at 0x080c1076,
  Red Marble grant). So ent 25 (SEL-6, the var198=2 step) is also unplaced in this
  lineage unless FLAG413 is 1 from initial save state (unestablished).
- **Consequence for the 2026-11-11 live "persistence" test:** it transited 6/14→6/18
  with FLAG436 almost certainly 0, so ent 26 was never placed in 6/14 — there was
  nothing to persist. The test did **not** establish that a placed ent 26 fails to
  persist; it established nothing about persistence. But persistence is moot for 6/18
  (§7.2/§7.3): even a placed ent 26 would have no active record and no SEL-7 tile there.
- 6/14 SEL-7 Heyhoo menu (handler 0x080c05f3): VAR197==0 → SPEAK; ==2 → 8-item menu;
  ==3 → 12-item menu; FLAG412==1 → 12-item menu; else (VAR197==1) 6-item menu
  [1,2,3,4,48,0], item 5 Heyhoo → 0x080c0709. VAR197=1 is set by the 6/9 cutscene tail
  (§1). Record-scan rule (forked_branch §1.3): per-frame scan 0x08007e28 skips a record
  if the entity's direction byte (+0x60) is 0; circle test hits iff player-centre
  distance to (npc+16, npc+32) < 40px; A-press required (behaviour 0).

## §9 Corrections to prior traces (recorded for the record)

1. **w618 trace — var198=7/FLAG400 inverted.** 6/18 entry CALL 0x080c4420 sets var198=7
   iff FLAG400==**1**, not ==0 (§3.1). Live FLAG400=0, so it never fires here.
2. **w618 trace — reclist attribution wrong.** The 0x080c40d0 reclist (ent 26 SEL 7) is
   **6/17's**, installed by the 6/17 setup RECORDS at 0x080c3dfa — not 6/18's. 6/18
   installs no reclist (§7.2). The w618 "6/18 NPCs come from the 0x080c40d0 reclist"
   claim is withdrawn.
3. **w618 trace — ent-26 persistence hypothesis.** The 6/14 (32,20) PLACE "may persist
   into 6/18" was tested live 2026-11-11 and the test was inconclusive (§8) — and is
   moot given §7.2/§7.3.
4. **rem trace — "work the 6/11 SELs (SEL-11 menu first)" is wrong** (already corrected by
   w618). SEL-11 (0x080bcef2) and SEL-12 (0x080bcc16) are plain word menus that never
   touch var198. The var198=4 fragment is entry-gated on var425>=1 (§6).
5. **words.json — NO discrepancy.** The summary of this session claimed words.json lists
   Might-T flag_id_int 127; a direct read of the current file shows **flag_id 0x6d,
   flag_id_int 109, ram_byte 0x300217d, mask 0x20** — consistent with the traced learn
   flag FLAG109 and with the client rule (word flag = word_id + 70 = 39 + 70 = 109).
   The claimed discrepancy does not exist in the current data. (locations.json Might-T,
   id 139, region is now "Wild Woods" after the 2026-11-11 region fix; resolution_flags
   is still empty — expected, since no resolution flag was ever traced for it.)

## §10 Why the guides' route cannot work in the shipped ROM

The three guides (CutyRamzez §4.10, 23jasdog23 "Wildwoods 4", Caiterz "Area 6") agree
on the *intended* sequence: wedding → reunion → Bog+monkey → Tack-Q → medicine fruit →
Might-T. Every *var* step of that sequence exists in the ROM and is traced above
(var198 0→1→2→3→4→5→6; var19=3; FLAG197; FLAG109). What does **not** exist is the
*trigger* for the middle steps: the 6/18 entry never places ent 25 or ent 26 and never
installs the reclist that would make them interactable, and there is no SEL-6/SEL-7
tile. The handlers are dead code reachable only through the SWITCH table — the same
bug class as Hamtast ent 28 in Sunny 2/14 (reclist present, NPC never placed, no SEL
tile), except that in 6/18 even the reclist install is absent (NULL).

Plausible explanations (labelled as inference, not traced): the 6/18 entry is missing
a PLACE + RECORDS that the designers intended (the 6/17 setup has both for the same
entities — ent 25 SEL 6 / ent 26 SEL 7 — suggesting the 6/18 entry was meant to mirror
it); or the intended Bog+monkey interaction was in 6/17 (where the SEL-7 record *is*
active) and the 6/18 SEL-7 handler is a leftover. Either way, **in the shipped ROM as
traced, the guides' route cannot be executed in 6/18 by play, with or without the
wedding.**

## §11 Cheapest live probe (falsification recipe)

The verdict's falsifiable prediction: **after completing the wedding (var198=1), ent 26
is still absent from 6/18.** The probe below tests it. It is a *probe*, not a working
route — if step 6 finds ent 26 present, the verdict is overturned and the remaining
steps (7–10) are the live Might-T recipe. If step 6 finds it absent (expected), the
verdict stands and no further live work on this chain is useful.

**Baseline (6/19 free roam):** one-shot reads (new filename per read) of VAR61, VAR197,
VAR198, VAR19, VAR425, FLAG108, FLAG172, FLAG412, FLAG436, FLAG413. Expect VAR198=0,
VAR425=0, VAR19=1, FLAG108=0 (Vast-T unlearned), FLAG412=1, FLAG436=0.

**Step 1 — 6/12 SEL-10 (var61=3).** World map → 6/12 (VAR108=6 one-shot + 2s X-hold,
then the var15 router is not needed — 6/12 is the world-map default). Pin the FEET
SEL-10 tile (rows 12–13, cols 23–27 — e.g. pin (25,12)), pin OFF, trigger SEL-10.
Read VAR61 (expect 3 **iff** FLAG172==1; if it stays, FLAG172 is 0 — proceed to step 2
and return here after step 3).

**Step 2 — 6/9 (var61 branches).** 6/12 → 6/9 (RELOAD 9 exit, per the room graph).
Entering 6/9 dispatches on var61 automatically (==0 cutscene → var61=1, var197=1;
==3 cutscene → FLAG172=1, var61=4; ==4 cutscene). Read VAR61/VAR197/FLAG172 after
entry and after advancing the cutscene. If FLAG172 is now 1 and VAR61<3, return to
step 1.

**Step 3 — 6/3 (var61=5).** 6/9 → 6/3 (RELOAD 3, or world-map var15=3). The entry
cutscene plays (var61<5) → SETVAR var61=5 → auto-RELOAD 9. Read VAR61 (expect 5).

**Step 4 — 6/9 (wedding, var198=1).** On re-entering 6/9 with var61==5, the award +
Vast-T lesson runs (SETVAR var121=16, CALL 0x080d0fb0, lesson fragment 0x080ba059).
Advance the lesson (2s X-holds; the lesson flag FLAG108 is set at the END of the lesson
routine 0x080d01c4 — do not judge by a mid-cutscene read). Read VAR198 (expect 1),
VAR61 (expect 6), FLAG108 (expect 1).

**Step 5 — 6/18 entry.** 6/9 → 6/12 → 6/11 → 6/14 → 6/18 (verified hops: 6/12→6/11
front SEL-2 row 46 with a VAR96=0 one-shot clear first; 6/11→6/14→6/18 pin (20,36)
FEET SEL-3 chain; pin OFF immediately on 6/18 arrival).

**Step 6 — THE CHECK (ent 26 in 6/18?).** Pin (32,21) + X (expect the same non-SEL-7
menu as 2026-11-11, pc 0x080C44D3, mode=2 — NOT the SEL-7 MENU pc 0x080c499a);
stand on (32,20) (expect empty terrain, no NPC); sweep the room for any NPC at the
6/17 reclist's ent-26 positions. Read VAR198 (expect still 1 — the wedding does not
change it in 6/18 unless a handler ran). **Expected outcome: ent 26 ABSENT → verdict
(b) confirmed, stop here.**

**Steps 7–10 — ONLY if step 6 finds ent 26 present (verdict overturned):**
7. SEL-6 (ent 25): 4-item menu → item 1 Hamha → var198=2 (verify by read).
8. SEL-7 (ent 26): 4-item menu → item 3 Tack-Q (Down ×2, cursor_row 2, 2s X) →
   cutscene → var19=3, var198=3 (verify by read).
9. var425 detour: 6/18 → 6/14 → 6/11 → 6/7 (RELOAD 7); in 6/7 take a var425-setting
   exit (SEL-6 var175 branches / SEL-7 menu paths — exact SEL/tile NOT yet pinned;
   read VAR425 after each candidate exit; expect 1/2/3) → auto-RELOAD 11.
10. 6/11 fragment: one-shot VAR96=0 clear immediately before entering 6/11 (VAR96 is
    persistently 1 in Wild Woods rooms and the fragment is skipped if VAR96==1);
    enter 6/11 with var425>=1 and var19==3 → fragment grants FLAG197 (Medicine Fruit)
    + var198=4 → 6/18 entry → lesson cutscene → FLAG109=1 (Might-T). Verify
    learned_count 85→86 and FLAG109=1 after pc returns to the 6/18 main loop (the
    lesson flag is set at the END of the lesson routine). Save to QS4 and back up the
    state.

**Prerequisites / blockers for the probe:** none beyond the current state — 6/12, 6/9
and 6/3 are all reachable from the world map (VAR108=6 / var15 router). Wake-Q is NOT
required for the probe (it is not a code gate, §2); the missed Ta-Dah does not block
the wedding.

## §12 What this means for the pending user decision

The 2026-11-11 ~06:12 EST question (inject/PLACE ent 26 in 6/18, or a ROM fix) is
**not moot** — the trace confirms it is the only way to reach the SEL-7 handler in
6/18. What the trace *does* change is the framing: the placement is not story-gated,
so completing the wedding chain first will not help; the injection/ROM fix is needed
regardless of wedding state. The cheapest version of the fix, if the user approves it,
would be a one-shot PLACE of ent 26 in 6/18 plus installing the 6/17 reclist
(0x080c40d0) — or, equivalently, a ROM fix adding the PLACE + RECORDS to the 6/18
entry. **Do not apply either without the user's decision** (per the 06:12 hold).
Note the SEL-6 step needs ent 25 placed as well (FLAG413 has no setter, §8), so a
fix must cover both entities, not just ent 26.

## §13 Open unknowns and caveats

1. **FLAG172 first writer** (§4.3): which writer sets FLAG172=1 first in the wedding
   chain is unpinned (candidates: Fun Land 0x0806ec90, 6/9 0x080b9e29, 6/9 0x080ba2f9,
   0x080ba528, 6/14 0x080c1072). The probe reads FLAG172 live instead of assuming.
2. **var61=2 SEL** (0x080b942f): the 6/9 main-loop SEL handler that sets var61=2 is not
   pinned to a SEL/tile. The probe reads var61 after 6/9 entry instead of assuming.
3. **6/7 var425 exits**: the exact SEL/tile for the var425-setting 6/7 exits is not
   pinned (SEL-6 var175 branches / SEL-7 menu paths). Only needed if the verdict is
   overturned (step 9).
4. **6/18 SEL-10 minigame tail** (0x080c5276): the sensor/minigame may be the
   parakeet-shooting mechanic; its tail is undecoded and it sets no var198/var425 or
   Medicine Fruit flag in its decoded head.
5. **RECORDS-NULL reading** (§7.4): the op-0x20 register-resolution nuance. Verdict is
   robust under either reading (inherited SEL would be 11 or 9, never 7).
6. **NATIVE 0x08020769** is undecoded (shared setup native in 6/14/6/17/6/18 entries).
   No evidence it places NPCs; live 6/18 observations agree with the static census.
7. **Wake-Q/FLAG173 in this lineage**: Ta-Dah is (likely) missable and was missed
   (VAR130=10, FLAG120=0, FLAG173=0). Wake-Q is not a Might-T code gate, so this does
   not affect the verdict — but it means the guides' full story order cannot be
   reproduced in this lineage even if ent 26 were placed.

## Appendix A — probe files (all in ~/workspace/hamtaro/, static only)

`mw_a.py`–`mw_q.py` (var198/var425 censuses, 6/18/6/14/6/11/6/9 entry decodes,
reclist decodes, FLAG436/FLAG413 censuses — from the session before this report);
`mw_r.py` (6/3 entry, var61=5 site, 6/9 var61==0 tail, 6/12 var61=3 region);
`mw_s.py` (6/9 var61==0 tail, 6/12 var61=3 region — mid-instruction starts, no usable
decode); `mw_t.py` (6/12 entry, 6/13 entry, 6/6 selector-17 award); `mw_u.py` (6/12
SEL-10 handler, Vast-T tail); `mw_v.py` (6/12 SEL-10 FLAG172 branch → var61=3,
SEL-11 handler); `mw_w.py` (FLAG172 site regions — mid-instruction starts, no usable
decode). Raw-byte census scans were run inline (SETVAR var198/var425/var19/var61;
SETFLAG flag 172/173; PLACE/RECORDS byte comparison).

## Appendix B — address index (traced)

- Wedding: 6/9 entry 0x080b9210 · var61 branches 0x080b98f5/0x080b9d03/0x080b9e65/
  0x080b9f49 · Vast-T fragment 0x080ba059 · var198=1 @0x080ba0df · var61=6 @0x080ba0d7
  · var197=1 @0x080b9cf9 · 6/3 cutscene 0x080b3550, var61=5 @0x080b363d · 6/13 entry
  0x080be920 (RELOAD 9) · 6/12 SEL-10 0x080be052, FLAG172 branch 0x080be110,
  var61=3 @0x080be243.
- Wake-Q: fragment 0x080b5b25 · selector-17 award 0x080b5acd · FLAG258=1 @0x080b5ad8.
- var198: =1 @0x080ba0df · =2 @0x080c47a5 · =3 @0x080c4c7a · =4 @0x080bd040 ·
  =5 @0x080c5164 · =6 @0x080c525b · =7 @0x080c4436 (iff FLAG400==1).
- var425: =1/2/3 @0x080b75c8/0x080b8229/0x080b834e (6/7 exits, +RELOAD 11) · =0
  @0x080bcf51 (6/11 fragment clear).
- Medicine Fruit: FLAG197=1 @0x080bd03c · cleared @0x080c503a · var19=3 @0x080c4c73
  (only site) · var19 reset @0x080c5036.
- 6/18: entry 0x080c413c · CALL 0x080c4420 · installer 0x080c4203 · RECORDS NULL
  @0x080c43ac · main loop 0x080c4150 · SWITCH n=11 @0x080c417f · SEL-6 handler
  0x080c4708 · SEL-7 handler 0x080c4980 · SEL-7 item-3 @0x080c4a85 · lesson fragment
  0x080c5655 (FLAG109) · award tail var198=6 @0x080c525b.
- 6/14: setup 0x080c02b7 · ent 25 PLACE @0x080c02cd (FLAG413) · ent 26 PLACE
  @0x080c02e3 (FLAG436) · RECORDS 0x080c02f6 (recl 0x080e3124) · Heyhoo cutscene
  0x080c0709 · FLAG412=1 @0x080c071b · FLAG436=1 @0x080c07bb · FLAG436 clear
  @0x080c10cd · FLAG413 clear @0x080c1076.
- Reclists: 6/9 0x080e2fa0 · 6/14 0x080e3124 · 6/17 0x080c40d0 · 6/19 0x080c6c00 ·
  6/18 (NULL).
- Room graph (Wild Woods): 6/0 → 1–19 (var15 router) · 6/3 → 9 · 6/6 → 13 ·
  6/7 → 11 · 6/9 → 3,8,10,13 · 6/12 → 9,11,13,16 · 6/13 → 9 (entry RELOAD) ·
  6/14 → 11,18 · 6/17 → 15,16,19 · 6/18 → 14,19 · 6/19 → 1,2,3,7,17,18.
