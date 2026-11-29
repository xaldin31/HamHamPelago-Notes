# Wild Woods exits — comprehensive static sweep (no loves==20)

**Date:** 2026-11-07
**Scope:** Static only. No emulator, BizHawk, live game state, or repo files touched.
**Base ROM:** `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (local testing only).
**Method:** Three parallel static sweeps, each with its own report and probes:
- LOAD / RELOAD census — `wx_load_reload_census_2026-11-07.md` (probes `wxlr_a.py`–`wxlr_p.py`)
- Entry-gate sweep — `wx_entry_gate_sweep_2026-11-07.md` (probes `wxeg_a.py`–`wxeg_h.py`)
- Word-menu / item-use / NPC-triggered exits — `wx_word_npc_exits_2026-11-07.md` (probes `wxwn_a.py`–`wxwn_o.py`)

All three used hamtools (`g11_lib.py`: `events.walk`, `dfs`, `linear`, `decode`, `u8/u16/u32`) + LZ77 decompression + Capstone Thumb disassembly + raw-byte census. Every candidate was verified by at least two independent methods (forward DFS + reverse BFS from the LOAD/RELOAD back to its anchors), because forward DFS alone produced the false positives behind the earlier bw40/loves20 errors (branches leaking through the main-loop dispatch and speak-routine CALLs).

**Lineage facts used:** loves=0, points=0; VAR130=10 (Ta-Dah window closed, FLAG120=0); FLAG173=0; FLAG312=0 (Pashmina not done); FLAG240=0 (Arnie not done); FLAG386=1; FLAG67=1; area flags 68/69/70=1; FLAG390=0; FLAG400=0; VAR197=1 (6/9 wedding done); Lookie + Bluhoo learned; Tuggie / Snorklie / Hamscope NOT learned; VAR140=2 (Slingshot granted); FLAG422=0 (never entered Spat); VAR19=0; VAR201=1, FLAG423=0; word 40 Clingie NOT learned; max loves from sandy-41 is 18 < 20.

## Verdict (TL;DR)

**No usable exit from Wild Woods exists in the current save lineage.**

The complete census of scene-6 code `[0x080b1dac, 0x080c6c68)` finds **42 LOADs and 66 RELOADs**. LOAD targets: scene 6 ×18, scene 10 ×19, scene 9 ×2, scene 2 ×1, scene 7 ×1, scene 0 ×1. **Zero RELOAD-outs** — all 66 RELOAD operands are subscenes 1–19, and RELOAD is scene-relative (the scene byte is written only by LOAD, which is terminal).

Two NEW routes were found, but neither opens an exit in this lineage:

1. **6/15 SEL=2 tile → LOAD scene 9 (Boutique), `0x080c16bb` — REAL, UNGATED, tile-triggered.** The closest thing to a usable exit. But 6/15 itself is unreachable in this lineage: its only entries are the dead exit menu (item 6) and the 6/17 Entry-card menu item 5 (needs word 40 Clingie, unlearned). Learning Clingie needs word 50 Ta-Dah, taught only in Sandy Bay and missed here (FLAG120=0, VAR130=10). In a playthrough where Ta-Dah was learned, the chain opens: 6/15 → Boutique → (9/1 LOAD scene 10 per bw40 §4, **not verified in this sweep** — scene 9 was out of scope) → world map.
2. **LOAD scene 0, `0x080b1e18` (6/0 router menu-cancel) → scene-0 stub (`SETVAR var15=1; LOAD scene 10` at `0x0804d424`) → world map.** A real script path prior reports missed. But it is reachable in practice only when *entering* Wild Woods from the world map with VAR15==0 **and** FLAG2==1 (FLAG2 has zero script writers ROM-wide; value unknown). The only in-scene route back to the router is exit-menu item 1, which needs the dead exit menu. Circular for a player already stuck inside.

Everything else is dead, circular, or blocked (see the ranked table below). The decision space is unchanged: (a) restart from a save where awards were earned naturally so loves accumulates (but max loves from sandy-41 is 18 < 20, so (a) from sandy-41 cannot reach the loves==20 cutscene — reaching 20 needs a new game), or (c) re-scope the FLAG390 / defeat_spat verification.

## Ranked candidates by feasibility (current lineage)

| Rank | Exit | Trigger | Gate / blocker | Verdict |
|---|---|---|---|---|
| 1 | 6/15 SEL=2 tile → Boutique (scene 9) `0x080c16bb` | Tile-B row 5, cols 17–21 in 6/15; A-press facing | **None in-handler.** Blocked one step earlier: reaching 6/15 needs word 40 Clingie ← Ta-Dah (FLAG120=0, VAR130=10) | **REAL + UNGATED, but room unreachable.** Closest to usable. Needs Ta-Dah learned in a different save; Boutique→world map (9/1 LOAD 10 `0x080cc807`) still unverified here. |
| 2 | 6/0 router menu-cancel → LOAD scene 0 `0x080b1e18` → scene-0 stub → LOAD scene 10 | Cancel the 6-item router menu (SEL=0 fall-through) | VAR15==0 **and** FLAG2==1 on scene-6 entry; FLAG2 value unknown, zero script writers; only reachable from world-map entry | **REAL script path, wrong direction.** Circular for a player already inside. |
| 3 | 6/6 SEL=3 menu item 1 Hamha → Yep → Spat Tower (scene 7) `0x080b5290` | Inventor tile (`0x0003`, best (28,20)) → 5-item menu → Hamha → Yep | VAR140==5 (live 2) + FLAG422==1 (live 0, set only inside Spat 7/1) + VAR19≠3 (passes). Needs Bog fragment: FLAG173=1 + Ta-Dah (both 0) | **REAL, BLOCKED.** Also a return shortcut, not first entry (FLAG422 only set in Spat). |
| 4 | 6/17 SEL=12 Bluhoo → Sunny 2/5 (scene 2) `0x080c3426` | NPC ent 16 at (18,22), VAR201==7 phase only → menu → Bluhoo → Yep | VAR201==7 ← FLAG423 ← Sunny Peak 2/5; live VAR201=1, FLAG423=0, NPC not placed | **REAL, CIRCULAR.** |
| 5 | 6/19 entry cutscene → world map (scene 10) `0x080dc4e3` | Enter 6/19 | loves == 20 exactly; live 0, max 18 < 20 | **REAL, UNREACHABLE (math).** |
| 6 (dead) | 6/12 SEL=1 Digdig → world map `0x080bd994` | None exists | No sel-1 tile (attr map sels 2/3/4/10 only) and no sel-1 NPC (reclist sels 5,7,9,12,13,16,17,18) | **DEAD trigger.** Handler real. |
| 6 (dead) | 6/19 SEL=11 Digdig → Boutique `0x080c60e7` | None exists | No sel-11 tile (attr map only sel-2/sel-3) and no sel-11 NPC (reclist sels 10,12,8,9,4,5,6,7) | **DEAD trigger.** Handler real; gate VAR19≠3 passes. |
| 6 (dead) | Exit-menu item 9 → world map (×18, one per room) | VAR96==4 to open the menu | Input CELL `[0x03002c40]` never holds 4 (input handler writes only 1/2/3; per-frame clear writes 0). No word/item/NPC handler CALLs the menu or writes VAR96 | **DEAD trigger.** Menu is a 9-item travel menu (see §1.2). |

## 1. LOAD census (op `0x0e`) — complete

Scene-6 code `[0x080b1dac, 0x080c6c68)` (6/0 entry to just before the 7/0 router at `0x080c6c68`): **42 LOADs**. LOAD is 2 bytes: `0x0e <scene>`. Targets: scene 6 ×18, scene 10 ×19, scene 9 ×2, scene 2 ×1, scene 7 ×1, scene 0 ×1.

### 1.1 LOAD-out table (target scene != 6)

| # | Address | Target | Room | Handler / context | Gate | Verdict |
|---|---|---|---|---|---|---|
| L1 | `0x080b1e18` | scene 0 → stub → scene 10 | 6/0 router | menu-cancel fall-through after SWITCH n=6 | VAR15==0 **and** FLAG2==1 on entry, then cancel the 6-item menu | Real script path, unreachable from inside (§7) |
| L2 | `0x080b223a` | scene 10 | 6/1 | exit-menu item 9 | exit menu (VAR96==4) | Dead |
| L3 | `0x080b293d` | scene 10 | 6/2 | exit-menu item 9 | exit menu | Dead |
| L4 | `0x080b38da` | scene 10 | 6/4 | exit-menu item 9 | exit menu | Dead |
| L5 | `0x080b40ed` | scene 10 | 6/5 | exit-menu item 9 | exit menu | Dead |
| L6 | `0x080b4cf5` | scene 10 | 6/6 | exit-menu item 9 | exit menu | Dead |
| L7 | `0x080b6bb6` | scene 10 | 6/7 | exit-menu item 9 (via `CALL 0x080b1f24` stub prefix) | exit menu | Dead |
| L8 | `0x080b871e` | scene 10 | 6/8 | exit-menu item 9 | exit menu | Dead |
| L9 | `0x080b9314` | scene 10 | 6/9 | exit-menu item 9 | exit menu | Dead |
| L10 | `0x080bbe62` | scene 10 | 6/10 | exit-menu item 9 | exit menu | Dead |
| L11 | `0x080bc934` | scene 10 | 6/11 | exit-menu item 9 | exit menu | Dead |
| L12 | `0x080bd4ba` | scene 10 | 6/12 | exit-menu item 9 | exit menu | Dead |
| L13 | `0x080bd994` | scene 10 | 6/12 | SEL=1 handler → 4-item menu → item 4 Digdig | SEL=1 trigger (none exists) | Dead (§4) |
| L14 | `0x080be9e6` | scene 10 | 6/13 | exit-menu item 9 (via `CALL 0x080b1f24`) | exit menu | Dead |
| L15 | `0x080c00d2` | scene 10 | 6/14 | exit-menu item 9 | exit menu | Dead |
| L16 | `0x080c14dc` | scene 10 | 6/15 | exit-menu item 9 | exit menu | Dead |
| L17 | `0x080c23fe` | scene 10 | 6/16 | exit-menu item 9 | exit menu | Dead |
| L18 | `0x080c2cb4` | scene 10 | 6/17 | exit-menu item 9 (via `CALL 0x080c36a7` + `CALL 0x080b1f24`) | exit menu | Dead |
| L19 | `0x080c41ec` | scene 10 | 6/18 | exit-menu item 9 | exit menu | Dead |
| L20 | `0x080c5d21` | scene 10 | 6/19 | exit-menu item 9 (via `CALL 0x080b1f24`) | exit menu | Dead |
| L21 | `0x080b5290` | scene 7 (Spat 7/1) | 6/6 | SEL=3 word menu → item 1 Hamha → Yep → VAR140==5 chain | VAR140==5, FLAG422==1, VAR19≠3, Yep | Real but blocked (§4) |
| L22 | `0x080c3426` | scene 2 (Sunny 2/5) | 6/17 | SEL=12 → Bluhoo menu → Yep | VAR201==7 (→ FLAG423 ← Sunny), Bluhoo known | Real but circular (§4) |
| L23 | `0x080c16bb` | scene 9 (Boutique) | 6/15 | tile SWITCH target[1] (SEL=2) | none in-handler; needs reaching 6/15 | **NEW — real, trigger exists** (§6) |
| L24 | `0x080c60e7` | scene 9 (Boutique) | 6/19 | SEL=11 → 4-item menu → item 4 Digdig | SEL=11 trigger (none exists) | Dead (§4) |
| L25 | `0x080dc4e3` | scene 10 | shared cutscene `0x080dc4a1` | 6/19 entry JNE loves==20 → JMP cutscene | loves (word var 14) == 20 | Real but unreachable (§3) |

Notes:
- 6/3 has **no** LOAD at all (cutscene room; only RELOAD 9).
- Every exit-menu LOAD-10 (L2–L12, L14–L20) is the 4th target of that room's exit-menu SWITCH n=4 (targets: `[LOAD 6, CALL 0x0804e2fc, JMP loop, LOAD 10]`), reached only via `CALL 0x080b1ea2` from the main-loop CELL SWITCH target[3] (VAR96==4).
- LOAD scene 6 sites (18 in-range, exit-menu item 1, one per room except 6/3) are router re-entries, not exits. Three more LOAD scene 6 sites exist outside scene 6: world-map dispatch `0x080d0039` (cursor 6, no VAR15 set), and `0x080cc29d` / `0x080df9fa` (in `SETVAR var15=N; LOAD scene N` table-like sequences, not reachable from any scene-6 entry).
- Two unreachable `LOAD scene 10` byte sequences (`0x080b1e9a`, `0x080c6d00`: `0e 0a 05 0c …`) sit after RELOAD-stub tables with **no incoming edge ROM-wide** (no predecessor, no SWITCH target). They are unreachable dead bytes, not a missed exit; even if executed they would be `LOAD scene 10` — the same world-map destination the dead exit menu already offers.

### 1.2 The exit menu, corrected (9 items, not 4)

`CALL 0x080b1ea2` (shared routine, called from every room's CELL SWITCH target[3]):

```
0x080b1ea2 CALL 0x084a9ee0 (menu open)
0x080b1ea7 MENU count=9 items=[162,163,164,165,166,167,95,96,103]
0x080b1eb1 SWITCH n=9:
  item 1 -> SETVAR var15=12, SETVAR var96=1
  item 2 -> SETVAR var15=1,  SETVAR var96=1
  item 3 -> SETVAR var15=5,  SETVAR var96=1
  item 4 -> SETVAR var15=9,  SETVAR var96=1
  item 5 -> SETVAR var15=14, SETVAR var96=1
  item 6 -> SETVAR var15=15, SETVAR var96=1
  item 7 -> SETVAR var96=2
  item 8 -> SETVAR var96=3
  item 9 -> SETVAR var96=4
  (fall-through, SEL=0) -> SETVAR var96=0; RET
```

Caller: `SEL=VAR96; SWITCH n=4` → 1: LOAD scene 6 (router fast-travel to the room in VAR15), 2: `CALL 0x0804e2fc` then JMP main loop, 3: JMP main loop (cancel), 4: LOAD scene 10 (world map). The 6/0 router's own 6-item menu `[162..167]` maps to the same six rooms (RELOAD 12, 1, 5, 9, 14, 15). Item 7's callee `0x0804e2fc`: DFS (342 cmds) contains **no LOAD/RELOAD** and ends in RETs; it is a native-heavy shared helper called from 100+ sites ROM-wide. It does not leave scene 6 by any script LOAD/RELOAD. Its exact function was not determined (native disassembly needed to fully rule out a native scene change — see §9). The earlier claim "exit-menu item 2 → Boutique" is not supported as a script exit.

## 2. RELOAD census (op `0x0d`) — no RELOAD-out

All **66 RELOADs** in scene-6 code have operands 1–19 (histogram: 1:2, 2:2, 3:3, 4:2, 5:2, 6:2, 7:2, 8:4, 9:9, 10:4, 11:7, 12:4, 13:4, 14:3, 15:2, 16:4, 17:3, 18:3, 19:4). **Zero have a target outside 6/0–6/19.**

Why no RELOAD can leave scene 6: RELOAD reloads subscene N of the *current* scene (handler `0x08001dbc` reads the scene byte at `0x03002c48`). The scene byte is written only by LOAD, which is terminal — no RELOAD executes after a LOAD in the same flow except LOAD scene 6 → 6/0 router → RELOAD, which stays in scene 6. No script op writes the scene byte directly. The DFS union over all scene-6 entries contains no out-of-range RELOAD at all (including shared callees: award handler, cutscene `0x080dc4a1`, doorway helper).

Full RELOAD table (address → target): 6/0 router `0x080b1e74`→1, `0x080b1e76`→2, `0x080b1e78`→3, `0x080b1e7a`→4, `0x080b1e7c`→5, `0x080b1e7e`→6, `0x080b1e80`→7, `0x080b1e82`→8, `0x080b1e84`→9, `0x080b1e86`→10, `0x080b1e88`→9, `0x080b1e8a`→12, `0x080b1e8c`→13, `0x080b1e8e`→14, `0x080b1e90`→15, `0x080b1e92`→16, `0x080b1e94`→17, `0x080b1e96`→18, `0x080b1e98`→19 (19 RELOADs; SWITCH n=19 covers rooms 1–19, with 9 listed twice and 11 missing — the router never dispatches to 6/11 directly). Other rooms: 6/1 `0x080b254d`→8; 6/2 `0x080b2d41`→8; 6/3 `0x080b3646`→9, `0x080b36a4`→9; 6/4 `0x080b3c11`→10; 6/5 `0x080b4325`→10; 6/6 `0x080b4eb8`→13; 6/7 `0x080b6f9a`→11, `0x080b75cc`→11, `0x080b8231`→11, `0x080b8356`→11; 6/8 `0x080b8a2c`→1, `0x080b8a49`→2, `0x080b8a58`→9; 6/9 `0x080b93e7`→8, `0x080b9402`→10, `0x080b9433`→13, `0x080b98f3`→3, `0x080b9f47`→3; 6/10 `0x080bc059`→4, `0x080bc084`→5, `0x080bc0a8`→9; 6/11 `0x080bccbb`→7, `0x080bccce`→12, `0x080bcce1`→14; 6/12 `0x080bd9a7`→11, `0x080bd9b6`→13, `0x080bd9c9`→16, `0x080be247`→9, `0x080be2ba`→11; 6/13 `0x080be93c`→9, `0x080bec5d`→9, `0x080bec6c`→12, `0x080bec78`→6; 6/14 `0x080c04e2`→11, `0x080c0507`→18; 6/15 `0x080c17ad`→16; 6/16 `0x080c25b7`→12, `0x080c25ce`→17; 6/17 `0x080c2f66`→16, `0x080c2f7d`→19, `0x080c305b`→15; 6/18 `0x080c45a0`→14, `0x080c45b7`→19, `0x080c5274`→19; 6/19 `0x080c5fbe`→17, `0x080c5fd1`→18.

## 3. Entry-gate sweep (rooms 6/1–6/19)

All 19 entries found via the scene-6 descriptor array `0x084670a0` (word 0 = entry; stride 16). Every preamble CALL target was DFSed with a routine-local DFS (CALLs followed, PLAYERLOOP as a stop) — **none contains a LOAD or RELOAD** in its setup routines. The setup routines only install maps/text/entities and write VAR40 (= room number), wordvars 42/43 (positions), and the exit-relevant vars listed in §3.3.

| Room | Entry | Conditional branches in preamble | Entry-gate LOAD/RELOAD? |
|---|---|---|---|
| 6/1 | `0x080b21a0` | none | none |
| 6/2 | `0x080b2850` | 5, all skip-only clears (VAR199, FLAG414/415, VAR430) | none |
| 6/3 | `0x080b3550` | BR var61>=5 | RELOAD 9 both branches (cutscene room) — intra-scene |
| 6/4 | `0x080b3840` | none | none |
| 6/5 | `0x080b4050` | none | none |
| 6/6 | `0x080b4c50` | none in linear path; pre-check CALL advances VAR140 (see §3.3) | none |
| 6/7 | `0x080b6b20` | none | none |
| 6/8 | `0x080b868c` | none | none |
| 6/9 | `0x080b9210` | 4 × BR var61 | RELOAD 3 or main loop only — intra-scene |
| 6/10 | `0x080bbdb0` | none | none |
| 6/11 | `0x080bc880` | BR var425>=1 | none (fragment returns to main loop; only exit-relevant effect is the var198=4 set, needs VAR19==3 — closed) |
| 6/12 | `0x080bd3f8` | none | none |
| 6/13 | `0x080be920` | JNE var176 != 2 | **RELOAD 9 iff var176 == 2 — NEW, intra-scene** (see below) |
| 6/14 | `0x080c002c` | none | none |
| 6/15 | `0x080c1430` | none | none |
| 6/16 | `0x080c2360` | none | none |
| 6/17 | `0x080c2c00` | none | none |
| 6/18 | `0x080c413c` | BR var198==4 | **RELOAD 19 iff var198 == 4** (award cutscene; intra-scene) |
| 6/19 | `0x080c5c30` | JNE loves != 20 | **LOAD scene 10 iff loves == 20 — the only entry-gated exit** |

### 3.1 6/13 — VAR176 == 2 → RELOAD 9 (NEW; intra-scene, currently closed)

Entry `0x080be920`: CALLs, then NATIVE JNE `0x08020769` at `0x080be92a` (operands `[type 0 | var 176 | value 2 | target 0x080be93e]`). JNE semantics (jump iff var != value): **var176 != 2 → jump to `0x080be93e`** (OP05, PLAYERLOOP); **var176 == 2 → fall through** to `0x080be938` SETVAR var176=3, then **RELOAD 9 at `0x080be93c`** → 6/9 (wedding room). This resolves the old `wild_static` §1.6 caveat ("entry tail-calls into the loop; the linear tail is likely dead padding") — the linear tail is live, and it is the var176 == 2 branch. VAR176 writers ROM-wide: =3 `0x080be938` (this fall-through), =1 `0x080bed43`, =4 `0x080bf0dd`, =5 `0x080bf515` (all 6/13 handlers), **=2 only at `0x080c1b52`** (6/15 Thank-Q handler, `0x080c1ae0`–`0x080c1b56`). Satisfiability: **currently CLOSED** (live VAR176 = 1). Satisfiable in principle only by reaching 6/15 and firing that handler. **Destination is 6/9 either way — not an exit from Wild Woods.**

### 3.2 6/18 — VAR198 == 4 → award cutscene → RELOAD 19 (intra-scene; arming closed)

Entry `0x080c413c`: CALL `0x080c4420` (pre-check), CALL `0x080c4203` (setup), BR var198==4 → `0x080c4f90` at `0x080c4146`. Target is the sel-18 award cutscene (SETVAR var121=18 at `0x080c518b`, FLAG258=1, CALL award presentation `0x080d0fb0`, SETVAR var198=5 then 6, **RELOAD 19 at `0x080c5274`** → 6/19). So the gate's payoff is one loves increment (sel 18) and a trip to the 6/19 loves gate — not an exit. Pre-check `0x080c4420` only promotes var198 6→7 when FLAG400==1 (FLAG400's sole writer `0x080ca9f8` is in the Spat 7/3 end-cutscene, i.e. post-defeat). The =4 writer `0x080bd040` fires only inside the 6/11 entry fragment when VAR425 >= 1 **and** VAR19 == 3. A sibling trace (`var425_var19_arming_2026-11-07.md`) proved **VAR19==3 is unachievable**: its only script writer is `0x080c4c73` inside the dead 6/18 SEL=7 handler (no sel-7 tile, no NPC, entry selector never 7); no native writes var19. **VAR198 can never become 4; the 6/18 gate is closed in this lineage.** (VAR425 >= 1 itself is achievable — 6/7 SEL=6 tile → RELOAD 11 — but it is not the binding constraint.)

### 3.3 Entry preambles that set exit-relevant vars/flags (no direct LOAD-out)

| Room / routine | Write | Meaning for exits |
|---|---|---|
| 6/6 pre-check CALL `0x080b4cf7` | var140: 0→1; 2→3 + FLAG417=0, FLAG420=0; 4→5 + FLAG421=0; common tail SETVAR var431=0 | Entry advances the VAR140 chain one step per re-entry. The exit itself (var140=6 → LOAD 7 at `0x080b5290`) is a main-loop handler, reached via the Yep/No menu. Chain needs var140=4 (Bog award, needs FLAG173=1 + Ta-Dah FLAG120 + VAR19≠3) — **blocked**: FLAG173=0, Ta-Dah window shut (VAR130=10). |
| 6/19 pre-check CALL `0x080c659a` | FLAG674=0; SETVAR var201=3 when var201<3 and var109>=4 | VAR201 is the 6/17/6/19 Bluhoo-chain stage var. |
| 6/19 setup CALL2 `0x080c65e5` | SETVAR var201=1; also `0x080c6382` SETVAR var201=5, gated on FLAG423==1 | FLAG423=0 in this lineage, so the var201=5 branch does not fire. VAR201=7 (needed for the 6/17 SEL=12 NPC) is written only in 6/17 — circular, needs Sunny Peak. |
| 6/18 pre-check CALL `0x080c4420` | var198 6→7 iff FLAG400==1; FLAG685=0, FLAG695=0 | Promotion only; FLAG400 is post-Spat. |
| 6/14 setup CALL1 `0x080c0386` | SETVAR var197=3 | VAR197 stage advance (wedding state); current VAR197=1. |
| 6/13 fall-through | SETVAR var176=3 | Consumes the var176==2 gate (§3.1). |
| 6/9 award fragment | SETVAR var198=1 (`0x080ba0df`) | Seeds the VAR198 chain; already spent. |

### 3.4 6/19 — loves == 20 → LOAD scene 10 (the only entry-gated exit; closed)

Entry `0x080c5c30`: CALLs, NATIVE JNE `0x08020769` at `0x080c5c3a` (operands `[type 1 | wordvar 14 | value 20 | target 0x080c5c7d]`; word var 14 = loves, `0x0201D0CC`). **loves != 20 → jump to main loop `0x080c5c7d`**; **loves == 20 → fall through** → CALL `0x084ac1c0` → JMP `0x080dc4a1` → SETVAR var15=12, **LOAD scene 10 at `0x080dc4e3`**. Satisfiability: **closed**. Loves = 0; wordvar14 has no SETWORDVAR writer ROM-wide (only the native award routine increments it, +1 per award); max loves from sandy-41 is < 20 (3 awards done, 2 not done, 16 unknown → max 18 new < 20).

## 4. Word-menu exits

All 154 MENU ops in the scene-6 span were traced item-by-item, then every LOAD/RELOAD hit was re-verified by reverse BFS. The complete census finds exactly **five** word/NPC-triggered LOAD-outs (the same five in §1.1: L21, L13, L22, L24, L23). Details:

### 4.1 6/6 SEL=3 → LOAD scene 7 (Spat), via Hamha — real, blocked (broader trigger than previously documented)

SEL=3 is the Inventor tile (`0x0003`, best tile (28,20)); handler `0x080b4ee0` opens the 5-item menu `[1,2,3,4,61]` at `0x080b4ee9`. Item 1 (Hamha) → `0x080b4fd7`: CALL `0x080be412`, speak CALLs, then `SEL=VAR140`, SWITCH n=6 at `0x080b4fe9` → target[4] `0x080b50ea` (VAR140==5) → `BRFLAG flag422 sense=1 → 0x080b5163` → Yep/No menu `[7,8]` at `0x080b5178` → item 1 Yep → cutscene → **`LOAD scene 7` at `0x080b5290`**. Gates: **VAR140==5** (live 2), **FLAG422==1** (live 0 — set only inside Spat Tower 7/1, `0x080c7ea6`), **VAR19≠3** (live 0, passes). Items 2–4 do NOT reach the LOAD; item 5 (Putput) is the Slingshot grant. This is the sel-17 Spat-exit chain: VAR140 must advance 2 → 3 (Bog fragment, needs FLAG173=1 + Ta-Dah FLAG120=1 — both 0 live, Ta-Dah window closed at VAR130=10) → 4 (sel-17 award) → 5 (re-entry). **Blocked, not a new exit** — but the trigger is broader than the prior description: any Hamha selection at the Inventor once VAR140==5 and FLAG422==1 enters the exit, not only the award fragment.

### 4.2 6/12 SEL=1 → LOAD scene 10, via Digdig — handler real, trigger dead

Handler `0x080bd934` opens 4-item menu `[1,2,3,4]`; item 4 (Digdig) → `0x080bd973` → **`LOAD scene 10` at `0x080bd994`**. No BR gate on the linear path. Trigger does not exist: no sel-1 tile in the 6/12 attr map (selectors sel-2/3/4/10 only; VAR181==12 variant adds sel-15/16) and no sel-1 NPC in reclist `0x080e30c0` (sels 5,7,9,12,13,16,17,18). Live-confirmed dead (walked 6/17→6/16→6/12, pinned, no Digdig menu).

### 4.3 6/17 SEL=12 → LOAD scene 2, via Bluhoo — known, circular (excluded)

Handler `0x080c2e4d`, menu `[1,2,3,4,45,0]`; item 5 (Bluhoo) → `0x080c32e4` → Yep/No menu → item 1 Yep → FLAG690=1, VAR15=5, **`LOAD scene 2` at `0x080c3426`**. Gates: none in-handler beyond Bluhoo learned (FLAG115=1 live). Blocked upstream: SEL=12 is NPC ent 16, placed only when VAR201=7; live VAR201=1, FLAG423=0, ent 16 not placed.

### 4.4 6/19 SEL=11 → LOAD scene 9 (Boutique), via Digdig — handler real, trigger dead

Handler `0x080c5e41` opens 4-item menu `[1,2,3,4]`; item 4 (Digdig) → `0x080c60b7`: `BR var19==3 → 0x080c60e9` (skip) → **`LOAD scene 9` at `0x080c60e7`**. Gate VAR19≠3 passes live (VAR19=0); Digdig learned (FLAG74, presumed 1). Trigger dead: no sel-11 tile in the 6/19 attr map (only Tile B sel-2 row 46, sel-3 col 46) and no sel-11 record in reclist `0x080c6c00` (sels 10,12,8,9,4,5,6,7).

### 4.5 Word menus with NO LOAD/RELOAD from any item (traced, both methods)

- **6/14 SEL=7 menu** `[1,2,3,4,48,0,10,0,21,0,41,0]` (`0x080c064c`): items Heyhoo (48), Lookie (10), Snorklie (21), Hamscope (41). No LOAD/RELOAD from any item branch. The wait handler `0x080c0a72` → FLAG390 subroutine `0x080c0d2b`; raw scan of `0x080c0a00`–`0x080c1100` finds **zero** LOAD/RELOAD ops. Selecting a wait-handler word runs the beehive dispatcher / FLAG390 check only; it cannot change scene. (Lookie live-tested: beehive dialogue only, FLAG390=0. Snorklie/Hamscope unlearned live, so their handlers cannot run yet — but the traced branches contain no scene change regardless.)
- **6/13 SEL=8 menu** (Wait-Q lesson): lesson only (FLAG140=1, VAR176=1). No LOAD/RELOAD. The Hamscope single-item menu `[41]` at `0x080bf4ef` → JMP `0x080bf40f`; no scene change.
- **6/19 Bizzaroo (81) / Lovedove (77) menus** (`0x080c5efe`, `0x080c5f2e`): no LOAD/RELOAD from any item by both methods. Branches are NPC dialogue/quest fragments.
- **6/5 menu** `[1,2,3,4,50,0,64,0]` (Ta-Dah 50, Pooie 64), **6/6 menus** `[1,2,3,4,50]` Ta-Dah / `[1,2,3,4,10]` Lookie, **6/7 menu** item 6 Hamscope, **6/8 menu** `[1,2,3,4,26,0]` Minglie, **6/15 Wait-Q menu** `[1,2,3,4,70,0]`, **6/17 Hamteam menu** `[1,2,3,4,15,0]` (word 15 → FLAG428 fragment), **6/2 menus** `[1,2,3,4,7,8]`, **6/18 choice menu** `[228,229,230]` and all other plain `[1,2,3,4]` menus — no LOAD/RELOAD from any item except the three catalogued above (6/12 SEL=1 Digdig, 6/19 SEL=11 Digdig, 6/7 SEL=6 items 1–5 → RELOAD 11, intra-scene).
- **Word-triggered RELOAD-outs (intra-scene only):** 6/7 SEL=6 menu items 1–5 → RELOAD 11 (gates var175==0 and var422>=3, live values unknown); 6/12 Entry-card item 5 Clingie → RELOAD 11 (needs word 40, unlearned); 6/15 Entry-card item 5 Clingie → RELOAD 16 (needs word 40); 6/17 Entry-card item 5 Clingie → RELOAD 15 (needs word 40); 6/13 SEL=12/13/14 → cutscene → RELOAD 9/12/6; 6/0 router menu items 1–6 → RELOAD 12/1/5/9/14/15 (reachable only via LOAD scene 6, i.e. exit-menu VAR96==1 branch).
- **The exit menu is not fed by any word/item/NPC path:** zero menu-item branches in the full 154-menu census CALL the exit menu `0x080b1ea2`, and no SEL handler CALLs it either (the only CALL sites are the 18 main-loop VAR96==3 dispatches). No word/item/NPC handler writes VAR96=3 (or VAR96 at all). So the exit menu cannot be opened by speaking a word, using an item, or talking to an NPC.

## 5. Item-use exits — none exists

- **Mechanism decoded:** the inventory list is built by native `Menu_BuildOwnedItemList` (`0x08034c78`, Thumb entry `0x08034c79`). Candidate IDs are the 48 bytes at `0x084a7ba0` (`0..47`); the flag table at **`0x084a7bd0`** maps item id → flag id (`158+id`, except id 47 → 157); each candidate is tested and owned IDs are collected to RAM `0x030038d0`.
- **Sole script caller:** routine at `0x080d1833` (NATIVE `0x08034c79`), called from `0x080d1828` ← `0x080d14cc` / `0x080d19ce` — all in scene-10 (Status, 10/5) code. There are **zero** script CALLs to `0x08034c78` anywhere in the ROM, and exactly one script NATIVE call (`0x080d1838`). **No scene-6 script calls any item routine.**
- **The item screen has no scene-change path:** DFS (follow-CALLs) from the 10/4 Ham Dictionary entry (`0x080d0207`) and the 10/5 Status entry (`0x080d0feb`) finds **zero** LOAD / RELOAD / MENU ops; a raw scan of `0x080d0f00`–`0x080d3000` likewise finds zero LOAD and zero MENU ops. The Status/item screen is native-driven (pause menu); using an item there cannot LOAD a scene. Start/Select open these screens natively from the overworld (10/4 dictionary, 10/5 status) and return to the same room — they are pause menus, not exits.
- **"Entry card" is not an item:** word 40 is Clingie (flag 110), a Ham-Chat word, not one of the 48 inventory items (flags 157–204). Its exits are the word-menu RELOADs in §4.5, not item uses.
- **Verdict: no item-use LOAD-out exists in scene 6.** Limit, stated plainly: the native item-selection handler inside 10/5 was not fully disassembled; the conclusion rests on (a) no script LOAD anywhere in the 10/5 code region, (b) the item screen's only script interaction being the list builder, and (c) no scene-6 code path into the item screen except the native pause-menu open/return.

## 6. NEW finding in detail — 6/15 SEL=2 tile → Boutique (scene 9), ungated

Reverse-BFS from 6/15 entry `0x080c1430` (16 cmds, no gates):

```
0x080c1430 CALL 0x080c1ce6; CALL 0x080c1d2b
0x080c143a OP05; 0x080c143b PLAYERLOOP; 0x080c143c OP41
0x080c1444 BR var96==0 -> 0x080c1469
0x080c1469 SWITCH n=10 target[1] (SEL=2) -> 0x080c1697
0x080c1697 CALL 0x084aba08; SETWORDVAR var34=136, var35=32
0x080c16a9 CALL 0x084aa220; CALL 0x080c1ba4
0x080c16b3 SETVAR var127=6; 0x080c16b7 SETVAR var15=1
0x080c16bb LOAD scene 9        (bytes 0e 09)
```

**Trigger exists.** 6/15's attr map is installed on entry by op `0x07` at `0x080c1fd0` (in installer `0x080c1f9f`): blob `0x083b93e4`, 4608B, selectors = **Tile-B sel-2 only, 5 tiles at row 5, cols 17–21**. No sel-2 NPC in the 6/15 reclist (pointer table `0x080c2300` → array `0x080c2230`: NPC SELs {5,6,7,8,9,10}), so the trigger is purely the tile. Tile-B selectors fire on A-press while facing the tile; by analogy with other Tile-B row strips, the most likely pin is **feet row 4 facing south, cols 17–21** (east/west alternatives if that fails — exact feet cell needs one live pin test). No flag/var/word gate sits between the tile SWITCH and the LOAD. (VAR127=6 is the Boutique's return-destination marker — 9/1's dispatch sends VAR127=6 back to scene 6; VAR15=1 routes 9/0 → RELOAD 1, the Boutique main room.)

**Correction of prior attribution.** The three `[1,2,3,4,40,0]` Entry-card menus in scene 6 do **not** lead to this LOAD. Their item-5 targets: 6/12 menu (`0x080be24e`) item 5 → `0x080be277` (spawn, `BR var19==3`, no LOAD); 6/15 menu (`0x080c166e`) item 5 → `0x080c1771` (spawn, `BR var19==3`, no LOAD — it leads to RELOAD 16 at `0x080c17ad`); 6/17 menu (`0x080c2dc7`) item 5 → `0x080c3014` → `FLAG690=1`, `SETVAR var182=17`, **RELOAD 15** (`0x080c305b`). The `0x080c16bb` LOAD is reached only through the 6/15 tile SWITCH. The bw40 §5 claim "item 5 → SETVAR var15=1 → LOAD scene 9" conflated two adjacent code regions.

**Getting into 6/15 is the problem.** RELOAD 15 exists at exactly two sites ROM-wide in scene 6: `0x080b1e90` (6/0 router, VAR15=15 — reachable only via exit-menu item 6, dead trigger) and `0x080c305b` (6/17 Entry-card menu item 5 — needs word 40 Clingie, unlearned). No tile in any Wild Woods room RELOADs 15. The Entry-card route needs word 40, and learning word 40 needs word 50 — see §6.1.

### 6.1 The word-40 chain (gate for the 6/15 exit)

Word 40 is **Clingie** (flag 110 = 40+0x46). Word 50 is **Ta-Dah** (flag 120).

- Clingie lesson: subroutine `0x080be425` (6/12 code): `BRFLAG flag110 sense=1 → RET` (skip if known), else `FLAG233=1`, `FLAG234=1`, `SETVAR var118=40` (pending-word tail → `Ham_ApplyPendingLearnedWord` sets FLAG110). Sole caller: `0x080bde3b`, in the 6/12 SEL=5 cutscene fragment. Reverse-BFS from 6/12 entry: main loop → tile SWITCH target[4] (SEL=5) → `0x080bdab5` → 8-item menu `[1,2,3,4,19,0,50,0]` → **item 7 (word 50, Ta-Dah)** → `0x080bdc44` → `BRFLAG flag201 sense=1 → 0x080bdc86` (if FLAG201==0, a TEXT + return instead) → long cutscene (`FLAG201=0` at `0x080bdd1b`, i.e. one-shot) → `CALL 0x080be425`.
- SEL=5 trigger exists: 6/12 NPC ent 16, sel=5 (circle test, A-press required).
- FLAG201: sole setter `0x0805c2ea` (Sunny Peak, gated FLAG426==0); sole clearer `0x080bdd1b` (this cutscene). Likely 1 in the current save (set during Sunny Peak; the cutscene never fired, since Clingie is unlearned) — but that is a live value, not proven here.
- **Ta-Dah is the binding constraint.** Its only lesson site found is `SETVAR var118=50` at `0x0808581f` (Sandy Bay code, gated `FLAG120==0`), i.e. in Sandy Bay — unreachable from Wild Woods. FLAG120==0 and VAR130=10 (past the Ta-Dah window) in this save. So: no Ta-Dah → menu item 7 unselectable ("?") → no Clingie → no RELOAD 15 → no 6/15 SEL=2 → no Boutique. **In a playthrough where Ta-Dah was learned before Wild Woods, the whole chain opens.**

## 7. NEW script path in detail — LOAD scene 0 → world map (6/0 router menu-cancel)

6/0 router entry `0x080b1dac`: `FLAG16=1`, `VAR40=0`, `BR var15>=1 → 0x080b1e1a` (dispatch), `BRFLAG flag2 sense=0 → 0x080b1e1a` (skip menu if FLAG2==0). If VAR15==0 **and** FLAG2==1, the 6-item menu `[162..167]` is shown (`0x080b1dee`, SWITCH n=6 → RELOAD 12/1/5/9/14/15). Cancelling it (SEL=0) falls through past the SWITCH table (`0x080b1df8`+26 = `0x080b1e12`) through three small ops (`0x16`, `0x17`, `0x17`) to **`LOAD scene 0` at `0x080b1e18`** (bytes `0e 00`). Scene 0's table is at `0x08466970` (scene 8 aliases it); subscene 0/0 entry is `0x0804d420`: `SETVAR var15=1; LOAD scene 10` (`0x0804d424`) → world map.

Why it does not help the current save: (a) the router menu is shown only on scene-6 entry with VAR15==0 and FLAG2==1. FLAG2 has **zero script writers ROM-wide** (no op `0x46` flag2) — its value is set natively if at all, and is unknown for this save. VAR15 on entry: the world-map dispatch (`0x080cffa5`, SEL=VAR108 cursor) cursor 6 → `LOAD scene 6` at `0x080d0039` sets **no** VAR15 (only spawn `var34/35` + `CALL 0x080d004c`), so VAR15 is whatever stale value it had — the router itself clears it (`SETVAR var15=0` at `0x080b1e1d`) on every entry, so after any in-Woods stay VAR15 is 0 unless a room handler set it. (b) The only in-scene route back to the router is exit-menu item 1, which needs the dead exit menu. So L1 is reachable in practice only when *entering* Wild Woods from the world map with VAR15==0 and FLAG2==1 — circular for a player already stuck inside. Also note the router's SEL=0 dispatch fall-through (`0x080b1e6f` `JMP 0x080b1e8a`) means VAR15==0 + FLAG2==0 enters 6/12 (the default hub room), not the menu.

## 8. NPC-triggered exits

Reclist layout correction (verified against the known 6/17 SEL=12 record at `0x080c4030` and the 6/13 ents 32/33/34): op `0x20` RECORDS' `recl_src` points to a **table of u32 pointers** to 16-byte records (ent, sel, a, b, c, d, ex, ey), terminated by a pointer to the (ent=255, sel=255) record (or a null pointer in 6/10, 6/11, 6/12, 6/14). Records live immediately before the pointer table. (Reading the table as records gives garbage — the earlier `wxwn_d.py` dump did this and was superseded.)

**Active NPC records per room** (b&2 skipped records omitted; a=1 rectangle, a=0 circle; b&1 AUTO, else A-press):

| Room | NPC sels (ent: sel, trigger) | Reclist |
|---|---|---|
| 6/1 | 16: 3 (A-press ×2 variants) | `0x080e2e30` |
| 6/2 | 16: 3 (AUTO ×2), 19: 4 (A-press ×2) | `0x080e2eb0` |
| 6/4 | 16: 3, 19: 4 (A-press) | `0x080e2f30` |
| 6/9 | 30: 11 (circle), 32: 12 (circle) | `0x080e2fa0` |
| 6/10 | 26: 8 (circle) | `0x080e2fe0` |
| 6/11 | 25: 10, 26: 11 | `0x080e302c` |
| 6/12 | 22: 9 (circle), **16: 5 Bog** (circle), 25: 17, 26: 18 | `0x080e30c0` |
| 6/13 | **32: 14 AUTO, 33: 13 AUTO, 34: 12 AUTO**, 25: 10, 26: 11, 16: 8, 30: 6, 31: 7 | `0x080bfff0` |
| 6/14 | 25: 10 (circle), 26: 11 (circle) | `0x080e3124` |
| 6/15 | 25: 9, 26: 10, 16: 8, 28: 5, 29: 6, 30: 7 | `0x080c2300` |
| 6/16 | **30: 8 AUTO**, 25: 6, 26: 7, 31: 5 | `0x080c2be0` |
| 6/17 | **40: 8 AUTO, 41: 10 AUTO**, **16: 12**, 19: 11, 25: 6, 26: 7, 31: 5 | `0x080c40d0` |
| 6/19 | **32: 10 AUTO**, 16: 12 (×2), 25: 8, 26: 9, 28: 4, 29: 5, 30: 6, 31: 7 | `0x080c6c00` |
| 6/5, 6/6, 6/7, 6/8, 6/18 | **no reclist** (`recl_src=0`) — tile triggers only | — |
| 6/3 | no RECORDS op found in room code | — |

**NPC-handler outcomes** (handler = tile-SWITCH target for that SEL; every handler traced by forward DFS + reverse BFS):
- **Only NPC-triggered LOAD-out: 6/17 ent 16 sel 12 → Bluhoo → LOAD scene 2** (circular, §4.3). No other NPC handler in any room reaches a LOAD.
- **NPC-triggered RELOAD-outs (intra-scene):** 6/13 ents 32/33/34 (sel 14/13/12, AUTO) → Hamscope cutscene `0x080bf0a9` → lesson → tail **RELOAD 9 / 12 / 6** (by entry route VAR40) — back to the room you came from, not out of scene 6. Their trigger is itself gated (ents 32/33/34 placed only by the cutscene-resume paths, VAR176 3–5).
- **Other NPC handlers — no scene change:** 6/12 ent 16 sel 5 (Bog) → 8-item menu; item 7 Ta-Dah → word-40 lesson fragment (gated FLAG120=0 + FLAG201) — a lesson, not an exit. 6/17 ent 40 sel 8 (AUTO) / ent 41 sel 10 (AUTO) / ent 19 sel 11 → the VAR201 phase machine (VAR201 → 6 → 7, FLAG428 via word 15) — no scene change; blocked upstream (VAR201=1 live, no in-6/17 writer to 5; FLAG423=0). 6/12 ent 25 sel 17 → Inventor+wife award fragment (VAR140==3, FLAG173=1, Ta-Dah — blocked); ent 26 sel 18 → sel-18 award, entry-gated on VAR198==4, **closed** (VAR19==3 unachievable). 6/14 ents 25/26, 6/15 ents 25/26/16/28/29/30, 6/16 ents 25/26/31, 6/17 ents 25/26/31, 6/19 ents 25/26/28/29/30/31, 6/1/6/2/6/4 ent 16/19, 6/9 ents 30/32, 6/10 ent 26, 6/11 ents 25/26 → plain 4-item word menus / dialogue fragments; no LOAD/RELOAD from any item branch. 6/19 ent 32 sel 10 (AUTO) and ent 16 sel 12 → the Bizzaroo/Lovedove menu handlers — no LOAD/RELOAD.
- NPC handlers that call the award/learn dispatcher (`0x080d1644`, lesson routines) never LOAD: the award handler's only scene effect is the loves/points increment; the lesson routines set word flags. No NPC handler CALLs the exit-menu routine.

## 9. Excluded routes (already closed — one line each)

- **Exit menu (all rooms) → world map:** dead — input CELL `[0x03002c40]` never holds 4; no word/item/NPC feeds it (`var96_trigger_2026-11-07.md`).
- **6/12 Digdig → world map:** dead — no sel-1 tile or NPC in 6/12 (`sel1_612_digdig_2026-11-07.md`, live-confirmed).
- **6/19 loves==20 cutscene → world map:** unreachable — loves=0, max 18 new loves from sandy-41 < 20 (`loves20_2026-11-07.md`).
- **6/17 Bluhoo → Sunny 2/5:** circular — needs FLAG423 from Sunny Peak; VAR201=1, FLAG423=0, NPC not placed (`sel12_617_2026-11-07.md`).
- **6/6 Spat exit → Spat Tower:** blocked — VAR140 chain needs Ta-Dah (FLAG120=0, VAR130=10) + FLAG173=1 (live 0); FLAG422 only set inside Spat, so it is a return shortcut, not first entry (`sel17_spat_exit_2026-11-06.md`).
- **6/18 sel-18 award → 6/19:** closed — entry gate VAR198==4 unachievable; VAR19==3 has no live writer (only writer is in the dead 6/18 SEL=7 handler) (`var425_var19_arming_2026-11-07.md`; sibling trace, MEMORY 2026-11-07 11:19 EST).

## 10. Corrections to prior work (found during this sweep)

| Prior claim | Correction |
|---|---|
| Scene-6 code extends to `0x080c7350` | **Wrong.** Scene-6 code ends at `0x080c6c68` (7/0 router entry, proven by the u32 pointer at the scene-7 array `0x084671e0`). `0x080c6f18` (LOAD 7), `0x080c6f29` (LOAD 10), `0x080c6ccc` (LOAD 0) are **scene 7 (Spat Tower)**, not 6/19. `0x080c6d90` is a 7/x entry with main loop `0x080c6e78`–`0x080c6e80` and its own exit menu. |
| Exit menu is a 4-item menu | **Wrong.** It is a **9-item travel menu** (`CALL 0x080b1ea2`, items `[162..167,95,96,103]`): items 1–6 fast-travel to rooms 12/1/5/9/14/15 via LOAD 6, item 7 → `CALL 0x0804e2fc` (no LOAD/RELOAD, returns to loop), item 8 cancels, item 9 → LOAD 10. |
| `wild_static_2026-11-05.md`: "exit-menu item 2 → Boutique" | **Not supported as a script exit.** Item 7 calls `0x0804e2fc`, which contains no LOAD/RELOAD and returns to the main loop. |
| bw40 §5: "6/15 Entry-card menu item 5 → SETVAR var15=1 → LOAD scene 9 (Boutique)" | **Wrong.** Item 5 → RELOAD 16 (`0x080c17ad`). The LOAD scene 9 is in the **SEL=2 tile handler** (`0x080c1697` → `0x080c16bb`), ungated, no word 40 needed. |
| loves20 §8.1: "No Wild Woods room has a direct world-map exit" / "the only non-menu LOAD scene 10 is the 6/19 cutscene" | **Incomplete.** LOAD scene 0 (§7) is a second script path to the world map, and the exit menu is a 9-item travel menu. |
| loves20 §8.4: "Boutique dead on every route" | **Incomplete.** 6/15 SEL=2 → LOAD scene 9 is a live Boutique route (§6), gated on Clingie ← Ta-Dah. The 6/19 SEL=11 and Entry-card claims in that section stand (re-confirmed here). |
| bw40 §2 (implied): the 6/6 Spat exit is entered only via the sel-17 award fragment | **Broadened.** The SEL=3 (Inventor) menu's item 1 (Hamha) also enters the exit chain (VAR140 dispatch → Yep/No → LOAD 7). Same gates, same blocked status — a new trigger detail, not a new exit. |
| loves20 §8.4: "6/15 is isolated" | **Partly wrong.** 6/15 is reachable via RELOAD 15 (Entry-card menu, needs Clingie) or via the router fast-travel/menu (needs the exit menu or a world-map entry). It has a tile exit to the Boutique that no prior trace listed. |
| 6/13 entry tail is dead padding (`wild_static` §1.6) | **Wrong.** The linear tail is live: it is the var176 == 2 → RELOAD 9 branch (§3.1). |
| FLAG422 byte/mask (one subagent draft) | **FLAG422 is byte `0x030021A4` mask `0x40`** (set inside Spat Tower 7/1, `0x080c7ea6`). Byte `0x030021C6` mask `0x04` belongs to FLAG690 (the Bluhoo/room-exit marker). |
| Item table framing (task premise) | **`0x084a7bd0` is the item→flag table** (id → flag 158+id, id 47 → 157); the ID list itself is at `0x084a7ba0` (0–47). |
| Reclist layout (earlier dumps) | **Reclists are pointer tables, not record arrays.** Op `0x20` `recl_src` points to a table of u32 pointers to 16-byte records; records live immediately before the table. |
| Attr-map install op | **Single-map rooms use op `0x07`** (LZ77 src → dst), **variant rooms use op `0x35`**. An op-`0x35`-only search misses the 6/15, 6/16, 6/17, 6/19 maps. |
| `g11_lib.successors()` / `cmd_len` | **Stock DFS misses NATIVE JNE targets** (target at `a+10`, 14-byte layout) and `cmd_len` wrongly returns 5 for the JNE native. Uncorrected DFS falsely showed the 6/13 and 6/19 main loops unreached. All reachability here uses a corrected DFS that adds the JNE target as a successor. |
| FLAG390=1 at `0x080c103e` (walker omits it) | **Confirmed by raw bytes** (`46 86 01 01`, then JMP `0x080c0036`). ROM-wide pointer scan finds **0 pointers to it** — still no entry. It is a 6/14 menu-handler tail returning to the main loop, not an entry gate. |
| 6/19 SEL=11 "no trigger" | **Re-confirmed independently** (attr map + reclist), not just inherited. |

## 11. Open items / unknowns (labelled, not guessed)

1. **Boutique (scene 9) exit to the world map — unverified in this sweep.** The 6/15→Boutique route is only useful if scene 9 can reach the world map. bw40 §4 claims 9/1 has an ungated `LOAD scene 10` at `0x080cc807` (leave-the-shop exit). Scene 9 was out of scope for the census. Needs a scene-9 LOAD/RELOAD trace or a live test before the 6/15 route is fully validated even where Ta-Dah is known.
2. **Exit-menu item 7 (`CALL 0x0804e2fc`).** No script LOAD/RELOAD in its 342-cmd DFS; it returns to the main loop. Its exact function was not determined (native-heavy). A native scene change is not indicated (both known Boutique warps are plain LOAD 9), but ruling it out completely needs Thumb disassembly of natives `0x08011ae5` / `0x08011b25` / `0x08011b21` / `0x080498c1`.
3. **FLAG2 live value.** No script writer exists; if it is 1 in the current save, the router menu (and hence LOAD scene 0) is one world-map entry away. One live flag read would settle it.
4. **6/15 SEL=2 exact pin.** Tile-B row 5, cols 17–21, in blob `0x083b93e4`. Most likely feet row 4 facing south; east/west facing is possible. One live pin test.
5. **FLAG201 live value** (likely 1, unproven statically) — matters only if Ta-Dah is ever learned; the Ta-Dah gate dominates.
6. **Live var175 / var422** (gates on the 6/7 → RELOAD 11 word route). Irrelevant to leaving scene 6 (intra-scene), but needed if that route is ever used for routing inside Wild Woods.
7. **Live FLAG74** (Digdig learned) — presumed 1 (used in Sunny 2.9/2.8); only matters for the dead-trigger 6/12 and 6/19 Digdig handlers.
8. **Op `0x0b` semantics** (operand `0xd0`/`0xe2` in the 6/15 SEL=2 sub-call `0x080c1ba4`): the handler disassembly went off-track; the subroutine is flag bookkeeping around FLAG686, returns unconditionally, and cannot affect the LOAD — but its exact effect is not decoded.
9. **Native item-selection handler in 10/5** not fully disassembled (§5) — the no-item-LOAD conclusion rests on the region-wide absence of script LOAD/MENU ops, not on a full native trace.
10. **6/1 and 6/3 main-loop dispatch** was not fully reconstructed (entries are native-dispatched; no tile SWITCH found by the loop heuristic). Their LOAD census is still complete (§1: only the exit-pair LOADs, and their menus show no LOAD/RELOAD item branches).
11. **6/15 Thank-Q handler's own trigger** (the only var176=2 writer, `0x080c1ae0`–`0x080c1b56`) — not traced. Irrelevant to the exit question (its gate's destination is 6/9), but it decides whether the 6/13 gate could ever open.

## Key addresses (quick reference)

| Item | Address |
|---|---|
| Scene-6 code range | `0x080b1dac`–`0x080c6c68` |
| Scene-6 descriptor array | `0x084670a0` (16B entries; word 0 = entry) |
| 6/0 router entry / menu / LOAD 0 | `0x080b1dac` / `0x080b1dee` / `0x080b1e18` |
| Scene-0 stub (→ world map) | `0x0804d420`: `SETVAR var15=1`, `LOAD scene 10` at `0x0804d424` |
| Scene-0 table | `0x08466970` (scene 8 aliases it) |
| Exit-menu routine | `0x080b1ea2` (MENU 9 items at `0x080b1ea7`, SWITCH n=9 at `0x080b1eb1`) |
| Exit-menu item 7 callee | `0x0804e2fc` (no LOAD/RELOAD) |
| 6/15 LOAD scene 9 | `0x080c16bb` (handler `0x080c1697`, tile SWITCH `0x080c1469`) |
| 6/15 attr map (op `0x07`) | install `0x080c1fd0`, blob `0x083b93e4` (Tile-B sel-2 row 5 cols 17–21) |
| 6/15 reclist | pointer table `0x080c2300` → array `0x080c2230` |
| 6/19 LOAD scene 9 | `0x080c60e7` (handler `0x080c5e41`, map blob `0x083c8764`: no sel-11) |
| 6/17 Bluhoo LOAD scene 2 | `0x080c3426` |
| 6/6 Spat LOAD scene 7 | `0x080b5290` |
| 6/12 Digdig LOAD scene 10 | `0x080bd994` |
| Shared cutscene LOAD scene 10 | `0x080dc4e3` (cutscene `0x080dc4a1`, gate loves==20) |
| 6/13 VAR176==2 gate | JNE `0x080be92a` → fall-through RELOAD 9 `0x080be93c` |
| 6/18 VAR198==4 gate | BR `0x080c4146` → `0x080c4f90`; RELOAD 19 `0x080c5274` |
| 6/19 loves==20 gate | JNE `0x080c5c3a` → cutscene `0x080dc4a1` |
| VAR198=4 arming setter | `0x080bd040` (6/11 entry fragment; needs VAR425>=1 + VAR19==3 — closed) |
| VAR19==3 sole writer | `0x080c4c73` (dead 6/18 SEL=7 handler) |
| FLAG400=1 sole writer | `0x080ca9f8` (Spat 7/3 end-cutscene, post-defeat) |
| FLAG390=1 | `0x080c103e` (raw bytes only, 0 pointers) |
| Clingie (word 40) lesson | `0x080be425` (sole caller `0x080bde3b`; 6/12 SEL=5 NPC ent 16) |
| Ta-Dah (word 50) lesson | `0x0808581f` (Sandy Bay; gated FLAG120==0) |
| FLAG201 set / clear | `0x0805c2ea` =1 (Sunny) / `0x080bdd1b` =0 |
| World-map dispatch | `0x080cffa5` (cursor 6 → LOAD scene 6 at `0x080d0039`, no VAR15 set) |
| 6/0 router SWITCH n=19 | `0x080b1e21` (RELOAD 1–19; 9 twice, 11 missing) |
| 7/0 router entry | `0x080c6c68` (scene-7 array `0x084671e0`) |
| Boutique 9/1 LOAD scene 10 (unverified here) | `0x080cc807` (per bw40 §4) |
| Item list builder | `Menu_BuildOwnedItemList` `0x08034c78` (Thumb `0x08034c79`); ID list `0x084a7ba0`; flag table `0x084a7bd0` |
| JNE native | `0x08020769`; target at `a+10` |

## Probe inventory

- LOAD/RELOAD census: `wxlr_a.py`–`wxlr_p.py` in `~/workspace/hamtaro/` (see `wx_load_reload_census_2026-11-07.md` appendix for what each does).
- Entry-gate sweep: `wxeg_a.py`–`wxeg_h.py` in `~/workspace/hamtaro/` (see `wx_entry_gate_sweep_2026-11-07.md` §9).
- Word/NPC/item exits: `wxwn_a.py`–`wxwn_o.py` in `~/workspace/hamtaro/` (see `wx_word_npc_exits_2026-11-07.md` §10).
