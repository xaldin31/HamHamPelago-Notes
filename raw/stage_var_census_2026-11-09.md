# Stage-var semantics census — 2026-11-09

**Date:** 2026-11-09
**Scope:** static-only trace (hamtools `events.walk`, raw ROM reads, Capstone Thumb
disassembly of three natives + the SWITCH handler). No emulator, ROM, repo, or
savestate touched.
**ROM:** `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`
**Method:** one whole-ROM SETVAR census per var (walker + raw byte-scan cross-check),
plus a census of op 0x2f (decoded below — it is a var-copy op and can write byte vars),
BR/SEL readers, and context dumps around every writer/reader.
**Probes:** `~/workspace/hamtaro/svc_a.py` (master census, `/tmp/svc_a.txt`),
`svc_b.py` (context dumps, `/tmp/svc_b.txt`), `svc_c.py` (native disassembly,
`/tmp/svc_c.txt`), `svc_d.py` (2.11 SEL=6 handler, `/tmp/svc_d.txt`),
`svc_e.py` (SWITCH handler + 0x2f range scan, `/tmp/svc_e.txt`),
`svc_f.py` (var125=1 writer, Blushie tail, `/tmp/svc_f.txt`).
**Follows up:** `word_lesson_audit_2026-11-08.md` ranked follow-up #2.

**Conventions:** byte var *n* lives at RAM `0x02003990 + n`. Flag *f* lives at byte
`0x03002170 + (f>>3)`, mask `1<<(f&7)`. SETVAR is op 0x2d (4 bytes);
SETWORDVAR is op 0x2e (5 bytes, writes the *word*-var array at 0x0201d0b0 — a
different array, excluded from byte-var writer counts). Confidence scale:
confirmed / high / medium / low / unknown.

---

## Summary table

| Var | RAM | Writers (SETVAR) | Reachable values | Meaning | Confidence |
|---|---|---|---|---|---|
| VAR419 | 0x02003B33 | 5 (=10 4.5; =20/=15/=5 5.1; =0 6.7) + 3× op 0x2f copy | 0, 5, 10, 15, 20 (+ var0/var104 via copy) | Shared scratch / dialogue-stage var, reused per room. In 2.11: 3-way Stickie dialogue selector — **0 or 1 → Blushie lesson** (see §1) | Medium (2.11 role high) |
| var38 | 0x020039B6 | 3 (=1 2.17; =2 2.11; =3 2.11) | 0, 1, 2, 3 | Cross-room quest-stage var for the Offdoff chain: 2.17 sets 1 → 2.11 cutscene sets 2 → Offdoff lesson sets 3 | High |
| var56 | 0x020039C8 | 5 (=2, =4 1.1; =1 2.14; =3, =0 4.5) | 0–4 | Shared scratch/stage var, reused per room: 1.1 tutorial stage (0–4), 2.14 entry (=1), 4.5 var133 sub-stage (=3/=0) | Medium |
| var126 | 0x02003A0E | 3, all 2.6 (=1, =2, =4). **NO =3 writer — confirmed** | 0, 1, 2, 4 | 2.6/2.2 quest-stage var (0→1→2→4). The var126==3 branch in 2.2 is **dead** — Bluhoo is not gated by it | High |
| var37 | 0x020039B5 | 20, values 1–6, across 2.0/2.1/2.6/2.8/2.17/2.18/2.19/3.0 | 0–6 | Sunny Peak quest-stage var shared across 2.x rooms. **5 = Mega-Q window** (2.17/2.18); the Mega-Q chain sets var37=3 and var38=1 | High (Mega-Q link) |
| var111 | 0x020039FF | 4, all 2.5/10.3 (=1, =2, =3, =4) | 0–4 | Clean one-shot 2.5 quest-stage var: 0→1→2→ Hamboree lesson →3→4 | Confirmed |
| var125 | 0x02003A0D | 5 (=1, =2, =3, =8 2.14; =7 2.8). **NO =4/=5/=6 writers** | 0, 1, 2, 3, 7, 8 | 2.14 quest-stage var. **Hamtast lesson fires when var125==7** (set in 2.8), not on the fall-through — audit reading corrected (§7) | High |
| var40 | 0x020039B8 | 145 (one per room entry) | room/subscene number | **Current room/subscene number within the scene**, written on room entry | Confirmed |
| VAR0 | 0x02003990 | 41 SETVAR + 17 RAND (bank 0) + shared-code 0x2f copies | 0–19 | General-purpose scratch var, not a stage var | Confirmed |
| VAR122 | 0x02003A0A | 6, all 2.3 (=1, =2, =3, =4, =4, =2) | 0–4 | 2.3-local stage var; Gogo lesson on VAR122==1 | High |
| VAR96 | 0x020039F0 | Heavily written everywhere (0–4 room entry, 1–7 in 1.1, =88 in 2.1, …) | 0–88 | **Global room main-loop selector / scratch result** (kb/ram.md: byte var 0x0060 = gEventScratchResult), not a quest-stage var | Confirmed |

---

## Headline findings (three corrections to the word-lesson audit)

### 1. VAR419 / Blushie — the lesson fires at VAR419 ∈ {0, 1}, and VAR419==1 has NO writer

The audit said the Blushie lesson (word 60) requires VAR419==1 on the SEL=6 →
Stickie path in 2.11. That is incomplete. The 2.11 SWITCH is at 0x08062a0c,
`SWITCH n=3 → [0x08062a1a, 0x08062aa4, 0x08062b35]`, and the command immediately
after it is **also 0x08062a1a** (the SWITCH is 14 bytes: 2 + 4×3). The SWITCH
handler (0x080029fc, disassembled) takes a special path when SEL==0: it stores
`n*4+1` and 0 and returns **without branching**, so execution falls through to
the next command — 0x08062a1a, the same address as target[0] (SEL==1).

**Consequence:** the Blushie lesson (SETVAR var118=60 @0x08062a57, in the tail at
0x08062a1a) fires when VAR419 is **0 or 1**. VAR419 starts at 0 in a new game
and **no writer runs before 2.11 in normal play order** (all five SETVAR writers
are in 4.5, 5.1, 6.7 — later areas). So the lesson **is reachable in normal play**
with VAR419==0; VAR419==1 is never needed and never written.

The VAR419 BRs at 0x08062997/0x080629b4/0x080629be that the audit grouped with
the Stickie path actually belong to **menu items 2 (Hif-hif) and 3 (Tack-Q)**:
the menu SWITCH at 0x080627b8 targets `[0x0806296a, 0x08062992, 0x080629b4,
0x08062988, 0x080629fa, 0x08063048]` — item 2 → 0x08062992 (the VAR419 BRs),
item 3 → 0x080629b4 (BR VAR419==0), item 5 (Stickie) → 0x080629fa (CALL
0x084aef7a → SEL=VAR419 → NATIVE 0x08049400 → SWITCH).

The VAR419==2 and ==3 SWITCH targets are post-lesson dialogue variants
(==2 → 0x08062aa4: FLAG698=1 + dialogue; ==3 → 0x08062b35: FLAG698-gated
dialogue). They have **no SETVAR writer** either. The only route by which
VAR419 could become 2 or 3 is the op 0x2f copy `var419 = var0` in 5.1
(0x0809aa02, 0x0809ab94) if var0 happens to be 2 or 3 there — **possible but
unverified** (low confidence). On a return visit to 2.11 after Sandy/Boo,
VAR419 would more likely be 5/10/15/20 — see the hazard in §12.

### 2. var125 / Hamtast — the lesson is in the var125==7 branch, not the fall-through (audit reading inverted)

The audit said the Hamtast lesson (word 67, 2.14) is on the fall-through path
(var125 < 7 and != 7) and that var125==7 / >=8 divert elsewhere. The dumps show
the opposite. In sub 0x080669a8 (called from the SEL=7 item-1 handler):

- BR var125>=8 → 0x08066afb (dialogue only, no lesson; the =8 writer is the tail
  of the preceding fragment at 0x08066af6).
- BR var125==7 → **0x08066a74: FLAG233=1, SETVAR var118=67 (Hamtast lesson)**
  @0x08066a9f, CALL 0x080d01c4, FLAG234=1, SETVAR var9=67 — gated on FLAG137==0
  (already-learned skip).
- Fall-through (var125 != 7, < 8): TEXTs, then **SETVAR var125=3** @0x08066a08
  (a "not ready yet" advance, not a lesson).

var125=7 is set in **2.8** @0x08066c88, gated on FLAG472==1 and FLAG165==0
(0x08066c62/0x08066c6a). So the Hamtast chain is: 2.8 sets var125=7 → 2.14
SEL=7 → item 1 → sub 0x080669a8 → var125==7 → lesson. **AP logic must gate
Hamtast on var125==7 (equivalently: the 2.8 stage), not on var125 ≤ 6.**
The var125==2 check at the SEL=7 handler entry (0x08065f8b) only skips one op
(0x22) — it is not a menu gate; both paths reach the menu at 0x08065fa3.

Values 4/5/6 have **no writer** (SETVAR or 0x2f — confirmed by the range scan,
§11). The readers checking ==5 (0x08066b2e), ==6 (0x08066a45) and <6
(0x08066a2e) are dead or defensive; <6 fires for the reachable values 0–3.

### 3. var126 / Bluhoo — the var126==3 skip is a dead branch (confirmed)

The whole-ROM SETVAR census finds exactly three var126 writers, all in 2.6:
=1 @0x0805d48e, =2 @0x0805d5d6, =4 @0x0805d6f5. **No =3 writer exists**
(walker and raw byte-scan agree; the only extra raw hit is data). The 2.2 reader
BR var126==3 @0x08058788 (Bluhoo skip) can therefore never fire. **Bluhoo
(word 45, 2.2) is not gated by var126 in practice.** var126 is a 2.6/2.2
quest-stage var with the sequence 0→1→2→4 (3 skipped); var126==4 gates the
Gossip-P entry in 2.2 (0x08058146/0x08058353).

---

## Per-var sections

### VAR419 (byte var 419, RAM 0x02003B33) — shared scratch / dialogue-stage var

**SETVAR writers (complete, walker + raw scan agree):**

| Addr | Value | Room | Context / gate |
|---|---|---|---|
| 0x0808ccf3 | 10 | 4.5 | After `2f 00 a3 01 68 00 01 00` (var419 = var104); a save/restore around a temporary use of var419 |
| 0x0809a93c | 20 | 5.1 | Vars 416–419 staged (0, 50, 15, 20) |
| 0x0809ab30 | 15 | 5.1 | Vars 416–419 staged (25, 10, 15) |
| 0x0809ab41 | 5 | 5.1 | Vars 416–419 staged (5, 5, 5) |
| 0x080b7c1b | 0 | 6.7 | Vars 418–421 zeroed |

**Op 0x2f (var-copy) writers** — op 0x2f is a var-array memcpy (decoded from its
handler at 0x0800328c; format `2f <mode> <dst var u16> <src var u16> <count u16>`,
mode 0 = byte vars at 0x02003990, mode != 0 = word vars at 0x0201d0b0):

| Addr | Copy | Room |
|---|---|---|
| 0x0808cceb | var419 = var104 (1 byte) | 4.5 (immediately precedes the =10 writer) |
| 0x0809aa02 | var419 = var0 (1 byte) | 5.1 (interleaved with TEXT? ops — staging a value for dialogue) |
| 0x0809ab94 | var419 = var0 (1 byte) | 5.1 (same pattern) |

The 0x2f range scan found **no** block copy whose [dst, dst+count) covers 419
other than these three (all count=1, dst=419). No writer sets 1, 2, or 3.

**Readers:**

| Addr | Check | Room | Effect |
|---|---|---|---|
| 0x08062997 | BR VAR419==2 | 2.11 (menu item 2) | → 0x080629a5 |
| 0x080629b4 | BR VAR419==0 | 2.11 (menu item 3) | → 0x080629da |
| 0x080629be | BR VAR419==1 | 2.11 (menu item 3) | → 0x080629d0 |
| 0x080629ff | SEL = VAR419 | 2.11 (Stickie path) | SWITCH n=3 @0x08062a0c |
| 0x080633c5 | BR VAR419>=2 | 2.11 (shared sub, called by SWITCH targets 0 and 1) | → RETURN (skip NATIVE 0x08049400) |
| 0x0809ad46 | SEL = VAR419 | 5.1 | SWITCH (targets not dumped; values 5/15/20 staged just before) |
| 0x080b7dc1 | BR VAR419==1 | 6.7 | (near the =0 writer; context not dumped) |

**Natives in the 2.11 chain do NOT write VAR419** (disassembled): NATIVE
0x08049400 operates on the struct at 0x02000300 (IWRAM; its literals are
0x20000300) — a dialogue/NPC-state helper, not a var writer. NATIVE 0x08049ed0
(called via sub 0x084aef7a just before SEL=VAR419) reads the var-array base
0x02003990 but writes 1 or 2 to [struct+0x60] (a struct field, likely VAR96 —
see VAR96 below); it does not write VAR419.

**Meaning:** shared scratch / dialogue-stage var, reused per room (values 5/10/
15/20 in 5.1 look like staged dialogue parameters or scores, multiples of 5).
In 2.11 it is a 3-way Stickie dialogue selector whose only reachable value in
normal play is 0 (fresh game) — and 0 reaches the Blushie lesson via the
SWITCH fall-through. **Confidence: medium** for a unified meaning (clearly
reused scratch); **high** for the 2.11 role and the {0,1} lesson gate.

### var38 (byte var 38, RAM 0x020039B6) — Offdoff quest-stage var (cross-room)

**SETVAR writers (complete):**

| Addr | Value | Room | Context / gate |
|---|---|---|---|
| 0x08068bea | 1 | 2.17 | Mega-Q chain: after TEXT 0x8471917, FLAG233=0; JMP 0x08068c90 (leads to the Mega-Q lesson, var118=68 @0x08068c5a) |
| 0x080628a8 | 2 | 2.11 | Tail of the var38==1 handler fragment (0x0806283c): CALLs 0x084ac209/0x084b196d, then =2, JMP main loop |
| 0x08063001 | 3 | 2.11 | Offdoff lesson tail: =3, FLAG332=1, JMP main loop |

(The RAND at 0x0806e638 in 2.23 is bank=1 — the word-var array, not byte var38.)

**Readers:**

| Addr | Check | Room | Effect |
|---|---|---|---|
| 0x08062602 | BR var38==1 | 2.11 (main-loop entry) | → 0x0806283c (the cutscene that ends with var38=2) |
| 0x080627d7 | BR var38==2 | 2.11 (SEL=7 handler) | → 0x080627e6: 6-item menu [1,2,3,4,48,0] (Heyhoo item 5); else JMP 0x080626da |
| 0x08063582 | BR var38==2 | 2.11 | (second ==2 reader; context not dumped) |
| 1.1 | BR var38==0 / >=1 | 1.1 | Tutorial-stage checks (var38 is 0 during the tutorial) |

**Meaning:** a cross-room quest-stage var for the **Offdoff (word 62) chain**:
0 (initial) → **1** set in 2.17 by the Mega-Q chain → player enters 2.11, the
var38==1 cutscene runs and sets **2** → SEL=7 menu offers Heyhoo (48) →
Offdoff lesson → **3** (one-shot, FLAG332=1). Linked to var37: the 2.17 Mega-Q
chain (entered at var37==5) sets var37=3 and var38=1. **Confidence: high.**

### var56 (byte var 56, RAM 0x020039C8) — shared scratch/stage var (per-room reuse)

**SETVAR writers (complete):**

| Addr | Value | Room | Context / gate |
|---|---|---|---|
| 0x0804f919 | 2 | 1.1 | Tutorial fragment (var232=3, var231=3, NATIVE 0x0801183c) |
| 0x0804fe07 | 4 | 1.1 | Shared sub tail: =4, FLAG427=1, RETURN |
| 0x08065ff9 | 1 | 2.14 | Room entry: CALL 0x08057240/0x0805727e, then =1, var12=0, SETWORDVAR var55=32, var228=10, var232=3, var231=3 |
| 0x0808d220 | 3 | 4.5 | After SETVAR var133=2 (4/5 stage var); CALLs follow |
| 0x0808d507 | 0 | 4.5 | After SETVAR var133=4, var22=0 |

**Readers:** many BRs in 1.1 (==0, >=1, ==3, ==4) and 1.2 (==0, <5, >=3);
SEL=var56 in 1.1 (6 sites, tutorial word-select chain — the Gofor lesson chain).
No readers in 2.14 or 4.5 were found that discriminate var56's values there
(the 2.14/4.5 writes look like local stage markers).

**Meaning:** a shared scratch/stage var reused independently per room — 1.1
tutorial stage (0–4, tied to the Gofor lesson chain), 2.14 entry marker (=1),
4.5 sub-stage tracking var133 (=3 when var133=2, =0 when var133=4). There is no
single cross-room meaning. **Confidence: medium** (the per-room reuse is clear;
the 1.1 tutorial role is the primary one).

### var126 (byte var 126, RAM 0x02003A0E) — 2.6/2.2 quest-stage var; ==3 dead

**SETVAR writers (complete — NO =3 writer, confirmed by walker + raw scan):**

| Addr | Value | Room | Context / gate |
|---|---|---|---|
| 0x0805d48e | 1 | 2.6 | Cutscene tail: CALL 0x084b1c32, TEXT 0x8473a7e, =1, JMP 0x0805cb3b |
| 0x0805d5d6 | 2 | 2.6 | Before a 6-item menu [1,2,3,4,45,0] (Bluhoo item 5) @0x0805d5fd |
| 0x0805d6f5 | 4 | 2.6 | Before a 4-item menu @0x0805d71b; fragment ends RELOAD 2 @0x0805d714 |

**Readers:**

| Addr | Check | Room | Effect |
|---|---|---|---|
| 0x08058788 | BR var126==3 | 2.2 | Bluhoo skip — **DEAD branch** (no writer sets 3) |
| 0x08058146 / 0x08058353 | BR var126==4 | 2.2 | Gossip-P entry |
| 0x080584f4 | BR var126<4 | 2.2 | |
| 0x0805… | BR var126>=2 | 1.1 | Tutorial check |
| 0x0805… | BR var126==2 | 2.1 | |
| 0x0805… | BR var126==0/1/2 | 2.6 | Stage dispatch |

**Meaning:** 2.6/2.2 quest-stage var, sequence 0→1→2→4 (3 skipped). **Confidence:
high.** AP note: do not gate Bluhoo on var126==3; the skip never fires.

### var37 (byte var 37, RAM 0x020039B5) — Sunny Peak quest-stage var

**SETVAR writers (complete, 20 sites, values 1–6):**

| Value | Addresses | Rooms |
|---|---|---|
| 4 | 0x0805718c, 0x08057951, 0x0805d152, 0x0805f247, 0x0806822a, 0x0806858c, 0x080688de, 0x08068991, 0x08068a0a, 0x0806a9f1, 0x0806f3ac | 2.0, 2.1, 2.6, 2.8, 2.17 (×5), 2.19, 3.0 |
| 5 | 0x080680be, 0x08068159, 0x08068905, 0x080696ed, 0x0806a6e3 | 2.17 (×3), 2.18, 2.19 |
| 3 | 0x080683da | 2.17 (Mega-Q chain) |
| 2 | 0x08069a37 | 2.18 |
| 1 | 0x0806a80a | 2.19 |
| 6 | 0x0806ab44 | 2.19 |

(Two extra raw-scan hits, 0x08193ec7 and 0x081ace3f, are data false positives.)

**Readers:** 2.17 entry BR var37==6 → 0x080681b7 and BR var37==5 → 0x08068387
(Mega-Q chain); ==4/==3/>=5 inside 2.17; ==6/==5/==2/>=5 in 2.18; ==5/==0/
>=2/==1 in 2.19; ==0 in 1.1/2.0/3.0.

**The Mega-Q chain (2.17, entered at var37==5):** 0x08068387 NATIVEs → SWITCH
n=3 → target[0] 0x080683aa → SWITCH n=1 → 0x080683da: **SETVAR var37=3** →
CALL 0x080690fd → … → 0x08068bea: **SETVAR var38=1** → … → 0x08068c5a:
**SETVAR var118=68 (Mega-Q lesson)**, SETVAR var41=4. So the Mega-Q chain
advances var37 5→3 and sets var38=1, which unlocks the Offdoff chain in 2.11
(see var38).

**Meaning:** Sunny Peak quest-stage var shared across 2.x rooms (values 1–6).
**5 = the Mega-Q window** (2.17/2.18); 6 = a later stage (2.19); 4 = a common
intermediate stage written in many rooms. The exact per-room meaning of each
value (1, 2, 6) is not fully pinned. **Confidence: high** for the Mega-Q link
and the shared-stage-var role; **medium** for individual value meanings.

### var111 (byte var 111, RAM 0x020039FF) — one-shot 2.5 quest-stage var

**SETVAR writers (complete):**

| Addr | Value | Room | Context / gate |
|---|---|---|---|
| 0x0805b9ba | 1 | 2.5 | Dispatch: BR var111==0 → =1 |
| 0x0805b9c3 | 2 | 2.5 | Dispatch: BR var40==0 (entering 2.5 from scene entry) → =2 |
| 0x0805beeb | 3 | 2.5 | Hamboree lesson tail (one-shot) |
| 0x0805b998 | 4 | 10.3 | World-map entry, gate var111==3 |

**Readers:** BR var111==2 @0x0805be33 (Hamboree entry — fires the lesson chain,
ends =3); BR var111==0 @0x0805b9a1; BR var111>=3 @0x0805b9… (2.5); BR
var111==3 @0x0805b9… (10.3, gate for =4); BR var111<3 @0x0806… (6.12);
SEL=var111 in 2.5 (7 sites).

**Meaning:** clean one-shot quest-stage var for the **Hamboree lesson (2.5)**:
0 → 1 (first entry) → 2 (entering from scene entry) → Hamboree fires on entry
at var111==2 → 3 → 4 (world-map entry). **Confidence: confirmed.**

### var125 (byte var 125, RAM 0x02003A0D) — 2.14 quest-stage var; lesson at ==7

**SETVAR writers (complete — NO =4/=5/=6 writers):**

| Addr | Value | Room | Context / gate |
|---|---|---|---|
| 0x08066798 | 1 | 2.14 | Cutscene: SETVAR var18=19, var416=3, =1, CALL 0x084a9ff2, …, var416=4 |
| 0x080669a2 | 2 | 2.14 | Cutscene tail: CALL 0x084a9fcc, =2, RELOAD 20 |
| 0x08066a08 | 3 | 2.14 | "Not ready" path in sub 0x080669a8 (fall-through after the ==7/>=8 checks) |
| 0x08066c88 | 7 | 2.8 | Gated FLAG472==1 and FLAG165==0 (0x08066c62/0x08066c6a); TEXTs 0x8477219/0x8477247, NATIVE 0x08018834 |
| 0x08066af6 | 8 | 2.14 | Tail of the fragment before the >=8 divert target (post-lesson "already done" marker) |

No 0x2f op writes var125 (the 120–130 dst range is empty in the 0x2f census).

**Readers:** BR var125==2 @0x08065f8b (SEL=7 handler entry — skips one op only,
not a menu gate); BR var125>=7 @0x08060fb/0x0806118 (item-1 handler — skips the
lesson-setup fragment); BR var125>=8 @0x08069ad (→ 0x08066afb dialogue);
BR var125==7 @0x08069ce (→ 0x08066a74 **Hamtast lesson**); BR var125<6
@0x08066a2e, BR var125==6 @0x08066a45, BR var125==5 @0x08066b2e (dead/
defensive — no writer sets 4/5/6); BR var125>=2 @0x0806… (1.1);
SEL=var125 @0x08066e4d (2.14).

**Meaning:** 2.14 quest-stage var. Progression 0→1→2→3 in 2.14, then **7 set in
2.8** (the Hamtast-ready stage), then the lesson fires in 2.14 when var125==7;
8 = done. **Confidence: high** for the lesson gate (var125==7) and the 2.8
source; **medium** for the 1→2→3 sub-progression (the exact triggers of the
=1/=2 writers' cutscenes are not fully pinned). Open: FLAG165's lifecycle —
FLAG165=1 is set in 2.3 (Gogo chain, 0x0805a2c5) alongside FLAG472=1, yet the
2.8 gate requires FLAG165==0; whether FLAG165 is cleared before 2.8, or the
2.8 fragment runs before the 2.3 chain, is not yet traced.

### var40 (byte var 40, RAM 0x020039B8) — current room/subscene number

**SETVAR writers:** 145, one per room entry, value = the room/subscene number
(e.g. 2.3→3, 2.14→14, 5.30→30; scene entries reset =0). Exceptions: 5.0 sets
14/18/10 (return paths); 3.10/3.21 share =21. One extra raw hit (0x081f9683)
is data. One op 0x2f copy writes it: `var40 = var430` @0x08095b50 (4.13).

**Readers:** BR checks everywhere ("where did I come from" tests). The Rubrub
chain: 2.23 entry BR var40==24 @0x0806e670 → 0x0806e713 (NATIVEs, CALL
0x084aa4be, …) — the check runs **during 2.23 entry, before var40 is set to 23**
(SETVAR var40=23 @0x0806e7d2), so Rubrub fires when entering 2/23 **from 2/24**.

**Meaning:** **current room/subscene number within the scene, written on room
entry.** **Confidence: confirmed.**

### VAR0 (byte var 0, RAM 0x02003990) — general scratch

**Writers:** 41 SETVAR (values 0–19, across all scenes) + 17 RAND (bank 0, the
byte-var array) + shared-code op 0x2f copies `var0 = var105` (0x084ad3fe,
0x084ad438, 0x084ad49b, 0x084ad4d5, 0x084ad538, 0x084ad59b, 0x084aec8d — called
from many rooms) + `var0 = var105` is the standard "restore scratch" idiom.
Shared-code SETVAR var0=10 at 0x084adxxx has dozens of roots (generic helpers).

**Readers:** BR/SEL uses everywhere. In 2.3, the Gogo chain uses SEL=VAR0
SWITCH @0x08059ee2 (n=4, local dispatch — var0 was just set by the preceding
fragment).

**Meaning:** general-purpose scratch var, not a stage var. **Confidence:
confirmed.**

### VAR122 (byte var 122, RAM 0x02003A0A) — 2.3-local stage var

**SETVAR writers (complete, all 2.3):**

| Addr | Value | Context / gate |
|---|---|---|
| 0x08059b78 | 1 | Entry: BR VAR122==0 → =1 (first entry); var417=0, FLAG696=0, FLAG700=0 |
| 0x0805a252 | 2 | SEL=VAR122 SWITCH target[1] tail (CALLs, =2, JMP 0x0805a32a) |
| 0x0805a290 | 3 | Same SWITCH target[1]: BRFLAG flag472 sense=0 → =3 |
| 0x0805a299 | 4 | Same SWITCH target[1]: BRFLAG flag472 sense=1 → =4 |
| 0x0805a2eb | 4 | SEL=VAR122 SWITCH target[2] tail (… FLAG165=1, FLAG472=1, =4) |
| 0x0805a321 | 2 | SEL=VAR122 SWITCH target[3] tail (CALLs, =2, JMP 0x0805a32a → FLAG700=1) |

**Readers:** BR VAR122==0 @0x08059b69; BR VAR122==2 @0x0805a967; BR VAR122==3
@0x0805a971; SEL=VAR122 @0x08059f69 → SWITCH n=4 @0x08059f6c →
[0x0805a1fb, 0x0805a25b, 0x0805a2a2, 0x0805a2f4]. **Gogo lesson on
VAR122==1**: SWITCH target[0] 0x0805a1fb → … → 0x0805a338: BRFLAG flag129
sense=1 → skip; CALL 0x084aadf7, FLAG233=1, **SETVAR var118=59 (Gogo)**,
CALL 0x080d01c4, SETVAR var9=59.

**Meaning:** 2.3-local stage var (0–4); Gogo lesson fires on VAR122==1
(SWITCH target[0]). **Confidence: high.**

### VAR96 (byte var 96, RAM 0x020039F0) — global main-loop selector / scratch result

**Writers:** heavily written everywhere — 0–4 on room entry, 1–7 in 1.1
(tutorial: 0x08051a97 =3, 0x08051aa8 =4, 0x08051ab9 =5, 0x08051aca =6,
0x08051adb =7, gated on flags 386–390), =88 in 2.1, etc. One op 0x2f copy:
`var96 = var97` @0x084ac118 (shared code). kb/ram.md: byte var 0x0060 =
gEventScratchResult ("menu/page counts, Boss random hint, challenge results").
NATIVE 0x08049ed0 writes 1 or 2 to [struct+0x60] — consistent with writing
VAR96 as a result code.

**Readers:** SEL=VAR96 everywhere (the main-loop dispatch in every room:
BR VAR96==4/==2/==3/==5 then SWITCH). Tutorial: SEL=VAR96 SWITCH
@0x0805044d (n=4) selects the word lesson (targets 1–4 → Passchat/Tran-Q/
Gofor/Lalalala; target[0] 0x0805045f teaches word 84 Passchat via
SETVAR var118=84).

**Meaning:** **global room main-loop selector / scratch result var**, not a
quest-stage var. **Confidence: confirmed.**

---

## Method notes

### Op 0x2f is a var-copy op (newly decoded)
Handler at 0x0800328c (Thumb): copies its 6 operand bytes into a buffer, then
- mode (first operand byte) == 0: copies `count` bytes **from byte-var varB to
  byte-var varA** (base 0x02003990; the literal 0x02003990 is in its pool at
  0x080032dc);
- mode != 0: calls 0x080e5600 with (dst, src, count) where dst/src are
  word-var indices ×2 — a word-var array copy.
Format: `2f <mode u8> <dst var u16> <src var u16> <count u16>` (8 bytes).
200 sites in the ROM. The 0x2f census is therefore part of the writer census
for every byte var; the range scan (any [dst, dst+count) covering a target var)
found only count=1 copies for the vars in this report, except the shared-code
`var0 = var105` idiom. Op 0x2c (11 bytes, 139 sites) is an entity/movement
record, not a var writer (handler 0x08002104 writes an 11-byte record into an
entity array).

### SWITCH SEL==0 falls through (handler 0x080029fc)
When SEL==0 the handler stores `n*4+1` and 0 and returns without branching;
the dispatcher advances past the SWITCH and continues at the next command.
This is what makes VAR419==0 reach the Blushie lesson (the next command is
target[0]). The handler does **no bounds check** for SEL > n — it reads
table[SEL-1] unconditionally.

### Natives checked
- NATIVE 0x08049400 (5 extra bytes, 94 sites): copies its 5 bytes into the
  struct at 0x02000300, increments a struct byte, stores 5 to a global.
  Does **not** write the byte-var array.
- NATIVE 0x08049ed0 (0 extra bytes, 116 sites): indexes a 104-byte-struct
  array, reads a u16 at +0x50, subtracts 0x47 (71 — a word-id/flag offset),
  writes 1 or 2 to [struct+0x60]. Likely a "word known?" check for menus.
  Does **not** write VAR419 (or any census var other than possibly VAR96).

---

## Open items and hazards

1. **VAR419 out-of-range hazard (inference from the handler code, not live-tested).**
   If the player returns to 2.11 after Sandy/Boo, VAR419 will be 5, 10, 15, or
   20 (from the 4.5/5.1 writers). Picking Stickie (item 5) then sets SEL=5/10/
   15/20 and the n=3 SWITCH reads table[SEL-1] **past the end of the table**
   (no bounds check in the handler) — a garbage jump target, likely a crash or
   a jump into mid-code. Worth a live test only if the project ever needs
   late-game 2.11 Stickie picks; the AP world does not route through it.
2. **VAR419==2 / ==3 reachability.** No SETVAR writer sets 2 or 3. The only
   possible route is `var419 = var0` in 5.1 (0x0809aa02, 0x0809ab94) if var0 is
   2 or 3 at that point — unverified. If unreachable, the ==2/==3 SWITCH
   targets in 2.11 are dead code.
3. **var125 values 4/5/6.** No writer (SETVAR or 0x2f). The ==5/==6/<6 readers
   are dead or defensive. No action needed unless a native writer is found.
4. **FLAG165 lifecycle vs the 2.8 var125=7 gate.** The gate needs FLAG472==1
   and FLAG165==0, but the 2.3 Gogo chain sets both FLAG165=1 and FLAG472=1
   (0x0805a2c5/0x0805a2c9). Whether FLAG165 is cleared before 2.8, or the 2.8
   fragment runs before the 2.3 chain, is not traced. A FLAG165 writer census
   would close this.
5. **var37 individual values.** Values 1, 2, 6 are written but their per-room
   meanings are not pinned (only 5 = Mega-Q window and 4 = common intermediate
   stage are). A var37 reader census per room would pin them; low priority —
   the AP logic only needs the Mega-Q link (var37==5 → var38=1 → Offdoff).
6. **var56 in 2.14/4.5.** The =1 (2.14 entry) and =3/=0 (4.5) writes have no
   discriminating readers found; they look like local stage markers. No action
   needed.

## AP-logic consequences (for the parent agent)

- **Blushie (word 60):** gate is VAR419 ∈ {0, 1} — in practice VAR419==0
  (fresh game). Do **not** require VAR419==1; no injection of VAR419=1 is
  needed. FLAG130 (already-learned) is the one-shot guard.
- **Hamtast (word 67):** gate is **var125==7**, set in 2.8 (FLAG472==1,
  FLAG165==0). The audit's "var125 ≤ 6 fall-through" gate is wrong — correct
  it in any logic/notes that cite it.
- **Bluhoo (word 45):** the var126==3 skip is dead; do not gate Bluhoo on
  var126. (var126==4 gates Gossip-P in 2.2 — separate.)
- **Offdoff (word 62):** chain is var38: 2.17 (Mega-Q, var37==5) sets var38=1
  → 2.11 cutscene sets var38=2 → SEL=7 menu (Heyhoo) → lesson sets var38=3.
  The Mega-Q lesson (var118=68) and the var38=1 signal are in the same 2.17
  chain.
- **Hamboree (word, 2.5):** var111 0→1→2→ lesson →3→4, one-shot. Clean.
- **Gogo (word 59, 2.3):** VAR122==1, SWITCH target[0]. Clean.
- **var40 / VAR96 / VAR0:** infrastructure vars, no AP-logic changes.
