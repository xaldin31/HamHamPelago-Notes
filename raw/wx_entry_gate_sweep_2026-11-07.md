# Wild Woods entry-gate sweep — rooms 6/1–6/19 (static)

**Date:** 2026-11-07
**Scope:** Static only. No emulator, BizHawk, live state, or repo touched.
Base ROM: `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (local testing only).
Method: hamtools walker via `g11_lib.py` (`events.walk`, `dfs`, `linear`, `decode`, `u8/u16/u32`),
plus a corrected routine-local DFS, ROM-wide writer censuses, LZ77 attr-map census,
and record-list decodes. Probes: `wxeg_a.py` … `wxeg_h.py` in `~/workspace/hamtaro/`.
Conventions: `VARnn` = byte var nn (`0x02003990+nn`); `wordVARnn` = word var (`0x0201d0b0+2*nn`);
`FLAGnn` = script flag nn. Op `0x0d` = RELOAD, `0x0e` = LOAD scene, `0x1e` = CALL,
`0x1d` = SWITCH (1-based), `0x30/0x31/0x32` = BR, `0x33` = BRFLAG, `0x1c` = NATIVE
(incl. `0x08020769` JNE: `[type|var# u16|value u16|target u32]`, jump iff var != value),
`0x21` = PLAYERLOOP (main-loop start).

## Verdict (TL;DR)

**No new exit from Wild Woods exists at entry time.** Every room 6/1–6/19 was found
(descriptor table `0x084670a0`, word 0 = entry; all 20 entries verified against
`wild_static_2026-11-05.md` §1.1). Of the 19 entry preambles:

- **Exactly one entry-gated LOAD out of scene 6 exists: 6/19, loves == 20 → LOAD scene 10.**
  Already known; closed in this lineage (loves = 0; max from sandy-41 < 20 — see MEMORY
  2026-11-07 11:15 EST entry).
- **One other entry-gated RELOAD-out exists, previously unlisted: 6/13, VAR176 == 2 →
  RELOAD 9.** NEW finding of this sweep. It is intra-scene (6/9 wedding room), not an
  exit, and currently closed (live VAR176 = 1).
- **One more entry gate exists but is also intra-scene: 6/18, VAR198 == 4 → award
  cutscene → RELOAD 19.** Its arming condition (VAR19 == 3) is unachievable — a sibling
  trace (`var425_var19_arming_2026-11-07.md`, MEMORY 11:19 EST) proved the only VAR19==3
  writer sits in the dead 6/18 SEL=7 handler; my trace independently confirms the
  fragment structure. Even if it fired, it only leads to 6/19 (loves gate).
- **All other entry branches are intra-scene cutscene/award fragments** (6/3, 6/9 VAR61;
  6/11 VAR425) or pure flag/var clears (6/2), or the preamble has **no conditional
  branch at all** (6/1, 6/4, 6/5, 6/6, 6/7, 6/8, 6/10, 6/12, 6/14, 6/15, 6/16, 6/17).
- **Whole-scene-6 LOAD census (corrected — see §6) finds no other LOAD out of scene 6
  beyond the already-known main-loop ones**, each independently closed: 6/12 Digdig
  (no sel-1 trigger), 6/17 Bluhoo (needs FLAG423, circular), 6/15 Boutique (word 40),
  6/19 SEL=11 Boutique (no trigger — **new independent confirmation**: no sel-11 tile
  in the 6/19 attr map, no sel-11 NPC record), 6/6 Spat (VAR140 chain blocked on
  Ta-Dah/FLAG173), and the per-room exit-menu LOAD 10s (dead: input CELL never holds 4).

## 1. Method note — why two DFS passes were needed

`wxeg_b.py` used `g11_lib.dfs(follow_calls=True)`, which follows a CALL to **both**
the callee and the fall-through after the CALL. Branch-target DFSes therefore leaked
through shared routines into the main loop and reported LOAD 10/LOAD 6 terminals that
belong to the exit-menu arm, not to the entry branch (and hit the 800-command budget
in shared text code, so a `[]` there proved nothing). `wxeg_d.py` re-ran every target
with a **fixed routine-local DFS**: CALL → [callee, fall-through], expansion **stops
at PLAYERLOOP** (recorded, not expanded), LOAD/RELOAD recorded as terminals. All
fixed-DFS runs completed below budget (visited counts in §2), so their terminal sets
are complete for the entry-gated subgraphs. Linear decodes (`wxeg_a/c/d/e/f/g`)
were used to confirm each gate's exact semantics and each fragment's terminal.

## 2. Per-room entry preambles (6/1–6/19)

"Preamble" = entry address through the first PLAYERLOOP (or terminal RELOAD/JMP).
SETVAR var40 = room number is written by every room's setup CALL2 (not listed per room).

| Room | Entry | Preamble (linear) | Conditional branches in preamble | Entry-gate LOAD/RELOAD? |
|---|---|---|---|---|
| 6/1 | `0x080b21a0` | FLAG678=0; var41=0; op 0x0a; CALL `0x080b2240`; OP05; NATIVE `0x08049835`; PLAYERLOOP `0x080b21b9` | none | none |
| 6/2 | `0x080b2850` | var41=0; BR var199>=1; BRFLAG flag414; BRFLAG flag415; BR var430>=1; BR var199==0; op 0x0a; JMP `0x080b28a3` → CALL `0x080b2956`; OP05; NATIVE `0x08049835`; PLAYERLOOP `0x080b28b0` | 5, all skip-only clears (see §2.1) | none (fixed DFS from entry: 139 cmds, no LOAD/RELOAD, reaches PLAYERLOOP) |
| 6/3 | `0x080b3550` | CALL `0x080b36a6`; CALL `0x080b36ab`; BR var61>=5 → `0x080b3648`; cutscene → var61=5 → RELOAD 9 `0x080b3646` | BR var61>=5 | **RELOAD 9** both branches (cutscene room, no PLAYERLOOP) — intra-scene |
| 6/4 | `0x080b3840` | var41=0; op 0x0a; CALL `0x080b38e0`; OP05; NATIVE `0x08049835`; PLAYERLOOP `0x080b3855` | none | none |
| 6/5 | `0x080b4050` | CALL `0x080b40ef`; CALL `0x080b4110`; OP05; NATIVE `0x08049835`; PLAYERLOOP `0x080b4062` | none | none |
| 6/6 | `0x080b4c50` | CALL `0x080b4cf7` (VAR140 pre-check); CALL `0x080b4d4e`; OP05; NATIVE `0x08049835`; PLAYERLOOP `0x080b4c62` | none in linear path; pre-check CALL advances VAR140 (see §5) | none |
| 6/7 | `0x080b6b20` | CALL `0x080b6e7c`; CALL `0x080b6bcd`; OP05; PLAYERLOOP `0x080b6b2b` | none | none |
| 6/8 | `0x080b868c` | CALL `0x080b8928`; CALL `0x080b8735`; OP05; PLAYERLOOP `0x080b8697` | none | none |
| 6/9 | `0x080b9210` | CALL `0x080baf63`; CALL `0x080baf6c`; BR var61==0 → `0x080b98f5`; BR var61==3 → `0x080b9d03`; BR var61==4 → `0x080b9e65`; BR var61==5 → `0x080b9f49`; OP05; PLAYERLOOP `0x080b9243` | 4 × BR var61 | RELOAD 3 or main loop only (see §3.3) — intra-scene |
| 6/10 | `0x080bbdb0` | CALL `0x080bbe64`; CALL `0x080bbe6d`; CALL `0x080bc15c`; OP05; NATIVE `0x08049835`; PLAYERLOOP `0x080bbdc7` | none | none |
| 6/11 | `0x080bc880` | CALL `0x080bcba4`; CALL `0x080bc94b`; BR var425>=1 → `0x080bcf33`; OP05; PLAYERLOOP `0x080bc895` | BR var425>=1 | none (fragment returns to main loop; see §3.4) |
| 6/12 | `0x080bd3f8` | CALL `0x080bd802`; CALL `0x080bd4d1`; OP05; PLAYERLOOP `0x080bd403` | none | none |
| 6/13 | `0x080be920` | CALL `0x080bf897`; CALL `0x080bf8cd`; NATIVE JNE var176 != 2 → `0x080be93e` (OP05, PLAYERLOOP `0x080be93f`); fall-through SETVAR var176=3; RELOAD 9 `0x080be93c` | JNE var176 | **RELOAD 9 iff var176 == 2** — NEW, intra-scene (see §3.1) |
| 6/14 | `0x080c002c` | CALL `0x080c0386` (VAR197 2→3 advance); CALL `0x080c010f`; OP05; PLAYERLOOP `0x080c0037` | none | none |
| 6/15 | `0x080c1430` | CALL `0x080c1ce6`; CALL `0x080c1d2b`; OP05; PLAYERLOOP `0x080c143b` | none | none |
| 6/16 | `0x080c2360` | CALL `0x080c26a8`; CALL `0x080c26f7`; OP05; PLAYERLOOP `0x080c236b` | none | none |
| 6/17 | `0x080c2c00` | CALL `0x080c3a4d`; CALL `0x080c3a9c`; OP05; PLAYERLOOP `0x080c2c0b` | none | none |
| 6/18 | `0x080c413c` | CALL `0x080c4420` (pre-check); CALL `0x080c4203`; BR var198==4 → `0x080c4f90`; OP05; PLAYERLOOP `0x080c4151` | BR var198==4 | **RELOAD 19** iff var198 == 4 (award cutscene; see §3.2) — intra-scene |
| 6/19 | `0x080c5c30` | CALL `0x080c659a` (pre-check); CALL `0x080c65e5`; NATIVE JNE wordvar14 != 20 → `0x080c5c7d` (main loop); fall-through → CALL `0x084ac1c0`; JMP `0x080dc4a1` | JNE loves != 20 | **LOAD scene 10 iff loves == 20** (see §3.5) — the only entry-gated exit |

Setup-CALL DFS (fixed, `wxeg_d.py`): every preamble CALL target was DFSed with
CALLs followed and PLAYERLOOP as a stop — **none contains a LOAD or RELOAD**
(visited 7–438 commands each, all complete). The setup routines only install maps/
text/entities and write VAR40 (= room number), wordvars 42/43 (positions), and the
exit-relevant vars listed in §5.

### 2.1 6/2 preamble branches (all skip-only clears, no gate)

- `0x080b2854` BR var199>=1 → `0x080b2866` (skip SETVAR var199=0); var199 writers:
  =0 entry, =2 `0x080b2cda`, =1 `0x080b2ebf` (both in-room shop code).
- `0x080b2866` BRFLAG flag414 → skip FLAG414=0; `0x080b2872` BRFLAG flag415 → skip
  FLAG415=0 (shop flags, set+cleared in 6/2).
- `0x080b287e` BR var430>=1 → skip SETVAR var430=0; `0x080b288c` BR var199==0 →
  `0x080b289f` (skip op 0x0a, JMP `0x080b28a3` either way). All paths converge on
  CALL `0x080b2956` → PLAYERLOOP. No scene load on any branch (fixed DFS).

## 3. The entry gates, in detail

### 3.1 6/13 — VAR176 == 2 → RELOAD 9 (NEW; intra-scene, currently closed)

- Entry `0x080be920`: CALL `0x080bf897`, CALL `0x080bf8cd`, then NATIVE `0x08020769`
  at `0x080be92a`, 14 bytes, operands `[type 0 | var 176 | value 2 | target 0x080be93e]`
  (true length = next-command minus address; `g11_lib.cmd_len` returns 5 for this
  native and must not be trusted — same pitfall as the 6/19 native).
- Semantics (JNE, proven in `flag423_619cutscene_2026-11-07.md` §2.1): **var176 != 2 →
  jump to `0x080be93e`** (OP05, then PLAYERLOOP `0x080be93f`, tile SWITCH n=14);
  **var176 == 2 → fall through** to `0x080be938` SETVAR var176=3, then
  **RELOAD 9 at `0x080be93c`** → 6/9 (wedding room). Fixed DFS from `0x080be938`:
  2 commands, terminal RELOAD 9. This resolves the old `wild_static` §1.6 caveat
  ("entry tail-calls into the loop; the linear tail is likely dead padding") — the
  linear tail is live, and it is the var176 == 2 branch, not padding.
- VAR176 writers ROM-wide (op 0x2d census): =3 `0x080be938` (this fall-through),
  =1 `0x080bed43`, =4 `0x080bf0dd`, =5 `0x080bf515` (all 6/13 handlers), **=2 only at
  `0x080c1b52`** (6/15 handler, `0x080c1ae0`–`0x080c1b56`, associated with the Thank-Q
  lesson per `wild_static` §3 — SETVAR var178=1, SETVAR var176=2, JMP `0x080c143a`
  main loop).
- Satisfiability in this lineage: **currently CLOSED** (live VAR176 = 1, per the
  hamscope live read in 6/14). Satisfiable in principle only by reaching 6/15 and
  firing that handler (6/15 is reachable from 6/17 via RELOAD 15 at `0x080c305b`
  and from the 6/0 router); this sweep did not trace that handler's own trigger.
  **Destination is 6/9 either way — not an exit from Wild Woods.**

### 3.2 6/18 — VAR198 == 4 → award cutscene → RELOAD 19 (intra-scene; arming closed)

- Entry `0x080c413c`: CALL `0x080c4420` (pre-check, below), CALL `0x080c4203`
  (setup; SETVAR var40=18), BR var198==4 → `0x080c4f90` at `0x080c4146`.
- Target `0x080c4f90` (fixed DFS: 773 cmds, terminal **RELOAD 19 at `0x080c5274`**):
  long award cutscene — SETVAR var19=1 (`0x080c5036`), FLAG197=0 (`0x080c503a`),
  sel-18 award (VAR79=18 at `0x080c518b` per `wild_static` §1), SETVAR var198=5
  (`0x080c5164`), SETVAR var198=6 (`0x080c525b`), RELOAD 19 → 6/19 entry.
  So the gate's payoff is one loves increment (sel 18) and a trip to the 6/19
  loves gate — not an exit.
- Pre-check CALL `0x080c4420` (7 cmds, no LOAD/RELOAD): NATIVE JNE var198 != 6 →
  `0x080c443a` (skip); if var198 == 6: BRFLAG flag400 sense=0 → `0x080c443a`
  (skip); else SETVAR var198=7. Then FLAG685=0, FLAG695=0, RET. So the pre-check
  only promotes var198 6 → 7 when FLAG400 == 1.
- VAR198 writers ROM-wide: =1 `0x080ba0df` (6/9 var61==5 award), =2 `0x080c47a5`
  (6/18 handler, head `0x080c475e`, referrer SWITCH `0x080c4721`), =3 `0x080c4c7a`
  (6/18 SEL=7 handler fragment, head `0x080c4c05`), **=4 only `0x080bd040`**
  (6/11 entry VAR425 fragment — see §3.4), =5 `0x080c5164`, =6 `0x080c525b`
  (both in the award cutscene itself), =7 `0x080c4436` (this pre-check).
- The =4 writer `0x080bd040` fires only inside the 6/11 entry fragment when
  VAR425 >= 1 **and** VAR19 == 3 (`0x080bcfcd` BR var19==3 → `0x080bd036`:
  FLAG197=1, SETVAR var198=4, …, JMP `0x080bc894` main loop). VAR19 == 3's only
  script writer is `0x080c4c73`, inside the 6/18 SEL=7 handler fragment
  (SETVAR var175=1, SETVAR var19=3, SETVAR var198=3) — and a sibling trace
  (`var425_var19_arming_2026-11-07.md`, MEMORY 11:19 EST) proved that SEL=7
  handler has **no trigger** (no sel-7 tile, no NPC, entry selector never 7)
  and no native writes var19. **VAR198 can never become 4; the 6/18 gate is
  closed in this lineage.** (VAR425 >= 1 itself is achievable — 6/7 SEL=6 tile
  → RELOAD 11 per the sibling trace — but it is not the binding constraint.)
- FLAG400 (the 6 → 7 promotion) is downstream of Spat, not a way there: sole
  writer FLAG400=1 at `0x080ca9f8`, in the Spat Tower 7/3 end-cutscene fragment
  (enclosing head `0x080ca93e`; SETVAR var209=4, SETVAR var207=5, FLAG400=1,
  JMP `0x080c9a88`), immediately after the defeat marker VAR209 2→3 at
  `0x080ca932` (→ SETVAR var15=11, LOAD scene 10 at `0x080ca93c`). So var198=7
  requires having already beaten Spat.

### 3.3 6/9 — VAR61 branches (all intra-scene; award already spent)

- BR var61==0 → `0x080b98f5` (cutscene, SETVAR var61=1 at `0x080b9cf5`, also
  SETVAR var197=1 at `0x080b9cf9`; fixed DFS 765 cmds, no LOAD/RELOAD, reaches
  PLAYERLOOP `0x080b9243`).
- BR var61==3 → `0x080b9d03` (cutscene, SETVAR var61=4 at `0x080b9e44`;
  fixed DFS terminal RELOAD 3 at shared tail `0x080b98f3`).
- BR var61==4 → `0x080b9e65` (cutscene; fixed DFS 107 cmds, terminal
  RELOAD 3 at `0x080b9f47`).
- BR var61==5 → `0x080b9f49` (wedding award: SETVAR var121=16 at `0x080b9fcb`,
  FLAG258=1, CALL `0x080d0fb0` award routine, SETVAR var61=6 at `0x080ba0d7`,
  **SETVAR var198=1 at `0x080ba0df`**; fixed DFS terminal RELOAD 3 at `0x080b98f3`).
- Fall-through (var61 ∉ {0,3,4,5}) → PLAYERLOOP. RELOAD 3 = 6/3 cutscene room,
  which itself only RELOADs 9 (§3.6). **No LOAD out on any branch.**
- Satisfiability: wedding done in this lineage (VAR197=1), so var61 is past 5
  and the var61==5 award is spent; entry falls through to the main loop.

### 3.4 6/11 — VAR425 >= 1 → fragment (returns to main loop; only exit-relevant effect is the var198=4 set)

- BR var425>=1 → `0x080bcf33`: op 0x0f, CALL `0x080bd354`, SETVAR var425=0
  (`0x080bcf51`), BR var96==3 → `0x080bd066`, BR var19==3 → `0x080bcf95` →
  `0x080bcfa3` (CALL `0x080bd0f1`, BR var96==1 → `0x080bd060`, BR var19==3 →
  `0x080bd036`: FLAG197=1, **SETVAR var198=4**, …, JMP `0x080bc894` main loop).
  Fixed DFS: 155 cmds, **no LOAD/RELOAD**, reaches PLAYERLOOP `0x080bc895`.
- VAR425 writers: Sunny/Sandy/Boo quest code plus Wild Woods 6/7 =1 (`0x080b75c8`),
  6/8 =2 (`0x080b8229`) / =3 (`0x080b834e`); the 6/11 fragment itself resets it
  to 0. Live VAR425 in this lineage is unknown (not in the task's state list),
  but it cannot matter for an exit: every path through the fragment ends in the
  6/11 main loop. Its only exit-relevant effect is the var198=4 set, which needs
  VAR19==3 (closed — §3.2).

### 3.5 6/19 — loves == 20 → LOAD scene 10 (the only entry-gated exit; closed)

- Entry `0x080c5c30`: CALL `0x080c659a` (pre-check), CALL `0x080c65e5` (setup;
  SETVAR var201=1 at `0x080c6a75`, SETVAR var40=19 at `0x080c6ac1`), NATIVE
  `0x08020769` at `0x080c5c3a`, 14 bytes, operands `[type 1 | wordvar 14 | value 20
  | target 0x080c5c7d]`. Word var 14 = loves (`0x0201D0CC`).
- **loves != 20 → jump to main loop `0x080c5c7d`** (PLAYERLOOP `0x080c5c7e`,
  tile SWITCH n=13 at `0x080c5cac`); **loves == 20 → fall through** → CALL
  `0x084ac1c0` → JMP `0x080dc4a1` → SETVAR var15=12, **LOAD scene 10 at
  `0x080dc4e3`**. Fixed DFS from the fall-through (`0x080c5c48`): 220 cmds, sole
  terminal LOAD scene 10. (Confirms `flag423_619cutscene_2026-11-07.md` §2.)
- Satisfiability: **closed**. Loves = 0 in this lineage; wordvar14 has **no**
  SETWORDVAR writer ROM-wide (only the native award routine increments it, +1
  per award); max loves from sandy-41 is < 20 (3 awards done incl. Oxnard sel 1
  and wedding sel 16, 2 not done, 16 unknown → max 18 new < 20; MEMORY 11:15 EST).
  The 6/18 sel-18 award (§3.2) would add at most 1 and is itself closed.

### 3.6 6/3 — VAR61 >= 5 → RELOAD 9 (cutscene room; intra-scene)

- Entry `0x080b3550`: CALL `0x080b36a6`, CALL `0x080b36ab` (SETVAR var40=3),
  BR var61>=5 → `0x080b3648` (short text → RELOAD 9 at `0x080b36a4`); else the
  full cutscene → SETVAR var61=5 (`0x080b363d`) → RELOAD 9 at `0x080b3646`.
  Fixed DFS from entry: 152 cmds, terminals RELOAD 9 ×2, no PLAYERLOOP (no
  free roam in this room). Current lineage (var61 ≥ 5, wedding done) takes the
  immediate RELOAD 9 → 6/9. Intra-scene.

## 4. Entry preambles that set exit-relevant vars/flags (no direct LOAD-out)

| Room / routine | Write | Meaning for exits |
|---|---|---|
| 6/6 pre-check CALL `0x080b4cf7` | var140: 0→1 (`0x080b4d1a`); 2→3 + FLAG417=0, FLAG420=0 (`0x080b4d23`); 4→5 + FLAG421=0 (`0x080b4d34`); common tail SETVAR var431=0 (`0x080b4d41`) | Entry advances the VAR140 chain one step per re-entry. The exit itself (var140=6 → LOAD 7 at `0x080b5290`) is a **main-loop** handler (§5), reached via the Yep/No menu at `0x080b5163` (BR var19==3 → `0x080b52a6` non-exit menu; else MENU [7,8] → item 1 → `0x080b5191` → falls through `0x080b51fa` → var140=6 → LOAD 7). Chain needs var140=4 (Bog award at `0x080b597d`, needs FLAG173=1 + Ta-Dah FLAG120 + VAR19≠3) — **blocked**: FLAG173=0, Ta-Dah window shut (VAR130=10). |
| 6/19 pre-check CALL `0x080c659a` | BRFLAG flag234 → skip; FLAG674=0; BR var201>=3 → `0x080c65c3`; BR var109>=4 → `0x080c65bf` SETVAR var201=3; `0x080c65c3`: BR var195>=1 / var196>=1 → `0x080c65e0`; FLAG679=0 | Sets VAR201=3 when var201<3 and var109>=4. VAR201 is the 6/17/6/19 Bluhoo-chain stage var (see below). |
| 6/19 setup CALL2 `0x080c65e5` (init fragment `0x080c6431`–) | SETVAR var201=1 (`0x080c6a75`); SETVAR var40=19; also `0x080c6382` SETVAR var201=5, gated on BRFLAG flag423 (`0x080c6366`: if FLAG423==1 → var201=5, else TEXT + JMP `0x080c5c7d` main loop) | VAR201=5 branch is inside the entry init, but its only effect is the var write + main loop; FLAG423=0 in this lineage, so it does not fire. VAR201=7 (needed for the 6/17 SEL=12 NPC) is written only in 6/17 (`0x080c35dc`, after the Bluhoo Yep path: var201=6 at `0x080c2f14`, =8 at `0x080c32e4`, =7 at `0x080c35dc`) — circular, needs Sunny Peak. |
| 6/18 pre-check CALL `0x080c4420` | var198 6→7 iff FLAG400==1 (§3.2); FLAG685=0, FLAG695=0 | Promotion only; FLAG400 is post-Spat. |
| 6/14 setup CALL1 `0x080c0386` | SETVAR var197=3 (`0x080c0395`) | VAR197 stage advance (wedding state); current VAR197=1. The 6/14 SEL=1/2 handlers carry JNE var197 != 1 → RELOAD 11/18 (`0x080c04d0`/`0x080c04f5`), but both paths end at the same RELOAD — the JNE changes nothing (op 0x0b skipped). Intra-scene. |
| 6/13 fall-through | SETVAR var176=3 (`0x080be938`) | Consumes the var176==2 gate (§3.1). |
| 6/9 award fragment | SETVAR var198=1 (`0x080ba0df`) | Seeds the VAR198 chain (§3.2); already spent. |

## 5. Whole-scene-6 LOAD census — no other LOAD out (and the main-loop ones are all closed)

Every op `0x0e` in scene-6 code (`0x080b1dac`–`0x080c6c68`; see §6 for the end
boundary), classified by enclosing room (nearest entry ≤ address):

- **Per-room exit-menu pair LOAD 6 / LOAD 10** in 6/1 (`0x080b2229`/`0x080b223a`),
  6/2, 6/4, 6/5, 6/6, 6/7, 6/8, 6/9, 6/10, 6/11, 6/12, 6/13, 6/14, 6/15, 6/16,
  6/17, 6/18, 6/19 (e.g. 6/19: `0x080c5d0b`/`0x080c5d21`). All are reached only
  via the VAR96==4 arm → CALL `0x080b1ea2` (shared exit menu: item 1 → LOAD 6,
  item 2 → Boutique CALL `0x0804e2fc`, item 3 → cancel, item 4 → LOAD 10).
  **Dead**: the input CELL `[0x03002c40]` never holds 4 (input handler
  `0x080067d4` writes only 1/2/3; per-frame clear writes 0) — see
  `exit_menu_trigger_2026-11-07.md` / `var96_trigger_2026-11-07.md`.
- **LOAD 7 at `0x080b5290`** (6/6, Spat Tower): main-loop exit cutscene (§4).
  Blocked on the VAR140 chain (Ta-Dah/FLAG173).
- **LOAD 2 at `0x080c3426`** (6/17, Sunny 2/6): Bluhoo main-loop handler
  (MENU [1,2,3,4,45,0] → item 5 Bluhoo → Yep → FLAG690=1, VAR15=5, LOAD 2).
  Needs the SEL=12 NPC (ent 16), placed only when VAR201=7, which needs
  FLAG423 (Sunny Peak 2/5) — circular (`sel12_617_2026-11-07.md`,
  `flag423_619cutscene_2026-11-07.md`).
- **LOAD 9 at `0x080c16bb`** (6/15, Boutique): reached via the 6/15 main-loop
  dispatch — PLAYERLOOP `0x080c143b`, OP41, BR var96==0 → SWITCH n=10 at
  `0x080c1469`, target[1] `0x080c1697` (SETVAR var127=6, var15=1, LOAD 9).
  The Boutique route in this room is the Entry-card menu
  (MENU [1,2,3,4,40,0] at `0x080c166e`, word 40) — needs word 40, unlearned,
  Ta-Dah closed (`boutique_word40_exit_2026-11-07.md`).
- **LOAD 9 at `0x080c60e7`** (6/19, Boutique): main-loop tile handler, **not**
  entry. Tile SWITCH n=13 at `0x080c5cac`, target[10] `0x080c5e41` (SEL=11):
  MENU [1,2,3,4] → SWITCH n=4 → item 4 → `0x080c60b7` (BR var19==3 →
  `0x080c60e9`, else … SETVAR var33=5, LOAD 9). **No trigger — confirmed
  independently in this sweep (wxeg_g/h):** the 6/19 attr map (LZ77 blob
  `0x083c8764`, 4608 bytes = 48×48 u16, loaded by op 0x07 at `0x080c68b0`)
  contains **only Tile-B sel-2 (48 tiles) and sel-3 (col 46, rows 10–35)** —
  no sel-11 tile; and the 6/19 record list (`0x080c6c00`, op 0x20 at
  `0x080c68b9`) contains sels 10, 12, 8, 9, 4, 5, 6, 7 (16 records + terminator)
  and **no sel-11 record**. Control: the same decoder finds sel-11 (ent 19)
  in the 6/17 list and sel-12 (ent 16) in the 6/19 list, so the absence is real.
  (Warning: a 2048-byte blob at `0x083c7dc0` shows a value that decodes as
  "sel-11" under the attr rule — that blob is a **tile layer** (dense tile
  indices), not the attr map; it must not be read as selectors.)
- **LOAD 10 at `0x080bd994`** (6/12, world map): the Digdig handler, main-loop,
  **not** entry. Tile SWITCH n=18 at `0x080bd431`, target[0] `0x080bd934`
  (SEL=1): MENU [1,2,3,4] → SWITCH n=4 → item 4 → `0x080bd973` (… CALL
  `0x080be816`, LOAD 10). **No trigger**: no sel-1 tile in the 6/12 attr map
  (sels 2/3/4/10 only; VAR181==12 variant adds 15/16) and no sel-1 NPC
  (`sel1_612_digdig_2026-11-07.md`, live-confirmed). This is the known-dead
  option (b).
- **LOAD 10 at `0x080dc4e3`** (6/19 entry cutscene, loves==20): §3.5. The only
  entry-gated LOAD out.
- LOAD 6s are router re-entries (exit-menu item 1); LOAD 0 at `0x080b1e18` is
  the 6/0 router's own. 6/3 has no LOAD at all (cutscene room).
- Cross-room RELOADs (for completeness — all intra-scene): 6/0 router table
  (RELOAD 1–19); 6/1→8, 6/2→8, 6/3→9, 6/4→10, 6/5→10, 6/6→13, 6/7→11 (×4),
  6/8→1/2/9, 6/9→8/10/13/3, 6/10→4/5/9, 6/11→7/12/14, 6/12→11/13/16/9,
  6/13→9/12/6, 6/14→11/18, 6/15→16, 6/16→12/17, 6/17→16/19/15/14,
  6/18→14/19, 6/19→17/18. (Full site list in `wxeg_d.py` output.)

## 6. Corrections to prior work (found during this sweep)

1. **Scene-6 code does not extend to `0x080c7350`.** The "6/19 block" LOADs at
   `0x080c60e7` (LOAD 9, genuinely 6/19 — see §5), `0x080c6ccc` (LOAD 0),
   `0x080c6f18` (LOAD 7) and `0x080c6f29` (LOAD 10) were attributed to "6/19,
   shared code" in `wild_static_2026-11-05.md` §1.4. Only `0x080c60e7` is 6/19.
   The other three are **scene 7 (Spat Tower)**: `0x080c6c68` is the 7/0 router
   entry (same shape as 6/0: FLAG16=1, VAR40=0, BR var15>=1, BRFLAG flag2, area
   menu [168–171] → RELOAD 1/2/3/7, 9-item exit menu) — proven by the u32
   pointer at `0x084671e0` (the scene-7 descriptor array) → `0x080c6c68`, the
   only data-pointer hit for that address. `0x080c6d90` is a 7/x entry
   (VAR204/var140 checks, CALL `0x080c7350`) with main loop `0x080c6e78`–
   `0x080c6e80` (tile SWITCH n=13) and its own exit menu at `0x080c6ef9`
   (SWITCH n=4: [LOAD 7, CALL Boutique `0x0804e2fc`, cancel, LOAD 10]).
   So the scene-6 census range is `0x080b1dac`–`0x080c6c68`, and "LOAD scene 7
   at `0x080c6f18` — context not established" is resolved: it is Spat Tower's
   exit-menu item 1 (stay in scene 7). The LOAD 0 at `0x080c6ccc` is the 7/0
   router's fall-through after its area-menu SWITCH (targets RELOAD 1/2/3/7).
2. **FLAG390=1 at `0x080c103e` confirmed by raw bytes, though the walker omits
   it.** Bytes at `0x080c103e`: `46 86 01 01` = op `0x46`, flag `0x0186` = 390,
   value 1; followed by `0c 36 00 0c 08` = JMP `0x080c0036` (6/14 main-loop
   head). The walker has no path to it (it is not in `w.commands`), confirming
   `wild_static` §2.4 ("no script referrer"). A ROM-wide u32 pointer scan
   found **0 pointers to `0x080c103e`** (region hits are text-data
   coincidences). The fragment (`0x080c0f80`–`0x080c1042`, TEXTs `0x0849d5f5`/
   `0x0849d607`, SETVAR var230=6) is a 6/14 menu-handler tail whose entry is
   still unestablished. It is **not** an entry gate (it returns to the 6/14
   main loop), and its trigger remains the open FLAG390 question — now with
   the entry confirmed absent from both code and data references.
3. **6/19 SEL=11 "no trigger" re-confirmed independently** (attr map + reclist,
   §5) — it is not just inherited from prior notes.
4. **6/13 entry tail is live, not dead padding** (§3.1) — the var176==2 branch.

## 7. Rooms where the entry routine was not found

**None.** All 19 entries (6/1–6/19) were found via the scene-6 descriptor array
`0x084670a0` (stride 16, word 0 = entry pointer); every word-0 value matches the
entry used in prior traces. 6/0 (`0x080b1dac`, router) is out of the assigned
range but was used as context for the LOAD census.

## 8. Open items / not traced in this sweep

1. The 6/15 handler that writes var176=2 (`0x080c1ae0`–`0x080c1b56`, Thank-Q
   lesson) — its own trigger/gate was not traced. Irrelevant to the exit
   question (its gate's destination is 6/9), but it decides whether the 6/13
   gate could ever open.
2. Live VAR425 and VAR19 values in this lineage (VAR19==3 is statically
   unachievable per the sibling trace; VAR425 is achievable via 6/7).
3. The 6/17 SEL=12 NPC's exact placement conditions beyond VAR201=7 were not
   re-traced here (prior work stands).
4. Which 6/18 main-loop SEL handler the VAR198=2 fragment (`0x080c475e`,
   via SWITCH `0x080c4721`) belongs to — not needed: the chain breaks at =3
   (SEL=7, no trigger).
5. The 6/6 VAR140-check fragment at `0x080b67a0` (var140<5 / >=6 / >=4
   dispatch) — its caller was not pinned; it is main-loop code, not entry.

## 9. Probe files & key addresses

- Probes: `wxeg_a.py` (descriptor table + linear preambles), `wxeg_b.py`
  (first-pass branch/CALL DFS — superseded, see §1), `wxeg_c.py` (writer
  censuses + JNE list; note: its routine-local DFS was CALL-truncated and its
  `[]` results are **not** relied on), `wxeg_d.py` (fixed DFS + linear
  decodes + LOAD/RELOAD census), `wxeg_e.py` (enclosing-routine contexts +
  referrers + 6/19/6/12 SWITCH-target DFS), `wxeg_f.py` (FLAG390 bytes +
  pointer scans + scene-7 code listing + VAR209/FLAG400), `wxeg_g.py` (6/19
  attr census + 6/6 exit-cutscene entry + VAR140 checks), `wxeg_h.py`
  (6/19/6/17/6/12 record-list decodes). All in `~/workspace/hamtaro/`.
- Entry addresses: 6/1 `0x080b21a0`, 6/2 `0x080b2850`, 6/3 `0x080b3550`,
  6/4 `0x080b3840`, 6/5 `0x080b4050`, 6/6 `0x080b4c50`, 6/7 `0x080b6b20`,
  6/8 `0x080b868c`, 6/9 `0x080b9210`, 6/10 `0x080bbdb0`, 6/11 `0x080bc880`,
  6/12 `0x080bd3f8`, 6/13 `0x080be920`, 6/14 `0x080c002c`, 6/15 `0x080c1430`,
  6/16 `0x080c2360`, 6/17 `0x080c2c00`, 6/18 `0x080c413c`, 6/19 `0x080c5c30`.
- Gates: 6/13 JNE var176!=2 → `0x080be93e` (`0x080be92a`); 6/18 BR var198==4 →
  `0x080c4f90` (`0x080c4146`); 6/19 JNE loves!=20 → `0x080c5c7d` (`0x080c5c3a`).
- Destinations: 6/13 RELOAD 9 `0x080be93c`; 6/18 RELOAD 19 `0x080c5274`;
  6/19 LOAD 10 `0x080dc4e3` (via JMP `0x080dc4a1`).
- Writers: var176=2 `0x080c1b52`; var198=4 `0x080bd040`; var198=7 `0x080c4436`;
  FLAG400=1 `0x080ca9f8`; FLAG390=1 `0x080c103e` (raw bytes only, no referrer);
  var140=6 `0x080b5272`; LOAD 7 (6/6) `0x080b5290`; LOAD 2 (Bluhoo)
  `0x080c3426`; LOAD 9 (6/15) `0x080c16bb`; LOAD 9 (6/19 SEL=11) `0x080c60e7`;
  LOAD 10 (Digdig) `0x080bd994`; scene-7 array `0x084671e0` → 7/0 entry
  `0x080c6c68`.
