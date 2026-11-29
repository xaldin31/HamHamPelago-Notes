# Fragment → Router trace — why var15=1 lands in 7/1, not 7/2

**Date:** 2026-11-08
**Author:** fragment/router trace subagent
**ROM:** `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (local testing only)
**Tooling:** `g11_lib.py` (script walker) + capstone (Thumb), probes `fr_a.py`–`fr_q.py` in `~/workspace/hamtaro/`
**Context:** Two live tests (driver run 23:30–00:05 EST, 2026-11-07) held var15=1 throughout the
world-map → Spat Tower transition (per-frame watcher: var15=1 on all 8003 frames; scene 7 sub 0 for
1 frame, then 7/1), yet both landed in 7/1. The flag2 trace §5 table said var15=1 → RELOAD 2 → 7/2.
This trace pins the mechanism.

---

## 0. Verdict (summary)

**The fragment does NOT bypass the router, and the router DOES read var15. The flag2 trace §5 table
was off by one: the script VM's SWITCH op (0x1d) indexes its target table by (SEL − 1), not by SEL.**

- var15=1 → SEL=1 → SWITCH table[0] → **RELOAD 1 → 7/1**. That is exactly the live result.
- var15=2 → SEL=2 → SWITCH table[1] → **RELOAD 2 → 7/2**. That is the real 7/2 value; it was never tried live.
- No code in the path clears var15, and no code reads a different var. The router read var15=1
  correctly and dispatched exactly as the code specifies — the *expectation* (var15=1 → 7/2) was wrong.
- The opcode dispatch table is at `0x08467434`; the SWITCH handler is `0x080029fc`, the SEL handler
  `0x080030fc`, the LOAD handler `0x08001df8`, the RELOAD handler `0x08001dbc`, the scene-entry fn
  `0x080009f8`. All verified by raw-byte decode and capstone disassembly.

**Correction to flag2_trace_2026-11-07.md §5 and spat72_entry_2026-11-07.md §1.4/§4.3/§7:**
every SWITCH mapping in those reports that assumed 0-based indexing is shifted by one. Details in §5.

---

## 1. The fragment's exit path (step by step)

Fragment `0x084aa220` (raw bytes verified, `fr_a.py`):

| Addr | Op | Effect |
|---|---|---|
| `0x084aa220` | op 0x0a (u16 `0x0142`) | undecoded setup op |
| `0x084aa224` | NATIVE `0x0801165d` (extra `0x02`) | FLAG19 = bit 2 of `[0x03002cb5] & 0x1f` |
| `0x084aa22a` | op 0x00 ×3 | (frame waits) |
| `0x084aa22d` | BRFLAG flag19 sense=1 → `0x084aa25e` | variant select |
| `0x084aa235` | NATIVE `0x0801165d` (extra `0x00`) | FLAG19 = bit 0 of `[0x03002cb5] & 0x1f` |
| `0x084aa23b` | op 0x00 ×3 | |
| `0x084aa23e` | BRFLAG flag19 sense=1 → `0x084aa252` | variant select |
| `0x084aa246` | op 0x13 (`13 00 01 38 16 67 08`) | struct entry 0, value 1, map data `0x08671638` (default) |
| `0x084aa24d` | JMP `0x084aa2af` | → wait loop |
| `0x084aa2af` | OP05 | yield one frame |
| `0x084aa2b0` | BR var96==0 → `0x084aa2af` | wait until a selection drives var96 to 0 |
| `0x084aa2ba` | RET (op `0x1f`) | return to caller |

The fragment contains **no CALL to the router, no LOAD, no RELOAD, no SETVAR var15, no SEL**.
It only creates the map-screen struct entry and waits for var96==0, then RETs.

Call chain after the RET (all verified, `fr_a.py`):

1. `0x080d004c` (A-press routine): `op 0x0b`; `BRFLAG flag2 sense=1 → 0x080d0062`
   (FLAG2==1 skips the map); `CALL 0x084aa220` at `0x080d0058`; `JMP 0x080d0064` → RET.
   With FLAG2==0 the fragment runs and RETs here.
2. World-map dispatch target for VAR108=7, `0x080d003b` (raw bytes verified):
   `SETWORDVAR var34=34`; `SETWORDVAR var35=28`; `CALL 0x080d004c`; **`LOAD scene 7`** (`0e 07`
   at `0x080d004a`).
3. LOAD scene 7 → scene-entry fn `0x080009f8` (scene 7, sub 0) → pc = scene-7 array sub 0
   entry = **`0x080c6c68` (the router)**. Verified against the scene-7 array at `0x084671e0`:
   sub 0 word+0 = `0x080c6c68`, sub 1 = `0x080c6d90` (7/1), sub 2 = `0x080c7f80` (7/2),
   sub 3 = `0x080c9a60` (7/3).

**Answer to question 1: the fragment does NOT bypass the router.** It RETs, the dispatch LOADs
scene 7, and scene 7 enters at sub 0 = the router. This is consistent with the live trace
(scene 7 sub 0 ran for 1 frame). There is no fragment→7/1 shortcut; the only way to 7/1 from
here is through the router's dispatch.

**Answer to question 4 (other world-map paths to the router): none.** The world-map loop
`0x080cfe33` has two exits: `0x080cffa1` (A-press → `SEL=VAR108`, `SWITCH n=7` → the seven
`CALL 0x080d004c` + `LOAD scene N` targets) and `0x080cffcb` (`CALL 0x080d0093` = natives
`0x08032a75` D-pad handler + `0x08032515`, then `JMP 0x080cfe33` back to the loop — cursor
update only, no scene load). Cursor 7 reaches the router only via `0x080cffa1` → `0x080d003b`.

---

## 2. The router and what its skip dispatch reads

Router entry `0x080c6c68` (raw bytes verified, `fr_a.py`):

| Addr | Op (raw) | Effect |
|---|---|---|
| `0x080c6c68` | CALL `0x080cbf80` (`1e 80 bf 0c 08`) | setup fragment (see §3) |
| `0x080c6c6d` | FLAG16=1 (`46 10 00 01`) | |
| `0x080c6c71` | SETVAR var40=0 (`2d 28 00 00`) | |
| `0x080c6c75` | BR var15>=1 → `0x080c6cce` (`31 00 0f 00 01 00 ce 6c 0c 08`) | var15≥1 → dispatch |
| `0x080c6c7f` | BRFLAG flag2 sense=0 → `0x080c6cce` (`33 00 02 00 ce 6c 0c 08`) | FLAG2==0 → dispatch |
| `0x080c6c87` | CALL `0x084a9f14` … MENU 4 items … SWITCH n=4 | menu (only when var15==0 AND FLAG2==1) |
| `0x080c6cce` | **SEL=VAR15** (`29 0f 00`) | **skip dispatch: reads var15** |
| `0x080c6cd1` | SETVAR var15=0 (`2d 0f 00 00`) | clears var15 *after* reading it |
| `0x080c6cd5` | SWITCH n=7 targets=[`0x080c6cf8`, `0x080c6cfa`, `0x080c6cfc`, `0x080c6cf8`, `0x080c6cf8`, `0x080c6cf8`, `0x080c6cfe`] | |
| `0x080c6cf3` | JMP `0x080c6cf8` | fall-through target (SEL==0) |
| `0x080c6cf8` / `0x080c6cfa` / `0x080c6cfc` / `0x080c6cfe` | RELOAD 1 / RELOAD 2 / RELOAD 3 / RELOAD 7 | |

**Answer to question 2: the skip dispatch reads var15 (index 15, RAM `0x0200399F`).**
`SEL=VAR15` at `0x080c6cce` is op `0x29` with u16 operand `0x000f` = 15 (raw bytes `29 0f 00`).
The SEL handler (`0x080030fc`, §4) reads byte `[0x02003990 + 15]` = `[0x0200399F]` and stores it
to SEL at `0x03001fac`. The `BR var15>=1` at `0x080c6c75` also reads var index 15
(raw `31 00 0f 00 ...`). There is no other var involved. The 9/0 router skip path
(`0x080cbead`) uses the identical pattern (`SEL=VAR15`, `SETVAR var15=0`, `SWITCH n=4`).

---

## 3. Nothing in the path clears var15 (all exonerated)

| Code | What it does | var15? |
|---|---|---|
| Router setup CALL `0x080cbf80` (script) | `BR var127>=1 → RET`; `FLAG272=0`; `FLAG409=0`; RET | No write to var15 |
| `FLAG16=1`, `SETVAR var40=0` (router) | flag 16; var40=0 | Not var15 |
| Fragment `0x084aa220` (script) | op 0x0a, FLAG19 natives, op 0x13 struct entry, wait loop, RET | No SETVAR/SEL at all |
| Record handler 0xa2, value 5 (map data uses `[0x03002dfc]=5`) | `0x0800e284`: `pop; bx` — immediate return, no-op | No write |
| Record-handler var-base sites (`0x0800e272`, `0x0800ec1c`, `0x0800ed84`, `0x0800ef04`, `0x0800f094`, `0x0800f238`, `0x0800f370`, `0x0800f4dc`, `0x0800f60a`) | `ldr rX,=0x02003990; adds rX,#0x60; strb rY,[rX]` — write **VAR96** (`0x02003990+0x60 = 0x020039F0`), the selection signal | Not var15 |
| Scene-entry fn `0x080009f8` | Writes scene→`[0x03002c48]` and VAR13 (`[0x02003990+0xd]`), sub→`[0x03001f58]` and VAR14 (`[0x02003990+0xe]`); zeroes `[0x03000014]` (word) and `[0x03000010]` (byte); stores entry to pc `[0x03002c50]`; calls cleanup `0x0800ab24` ×3 | No var15 write |
| LOAD handler `0x08001df8` (op `0x0e`, from dispatch table) | Reads scene from operand pointer; `bl 0x08000be0(2)` if scene≠9 and current≠9; `bl 0x080009f8` (scene, sub 0); stores byte 1 to `[0x0300001d]` | No var15 write |
| RELOAD handler `0x08001dbc` (op `0x0d`) | Reads current scene `[0x03002c48]` + new sub from operand; `bl 0x080009f8`; flag checks + `0x0800108c`/`0x0800ace4`/`0x0800ad0c` | No var15 write |
| Per-frame driver `0x08000984` callees | `0x08000d30`/`0x08000fec`/`0x08000ff0` are `bx lr` stubs; `0x08000d74` struct updater; `0x0800645c` entity movement; `0x08000dbc` struct setup; `0x08004548` UI (A/B edge) | No var-base ref in the scanned windows |
| Input packers (`0x08049858` etc.) | Rewrite flag-byte bits 6–15 each frame, preserve bits 0–5 | Flags, not vars |

The router's own `SETVAR var15=0` (`0x080c6cd1`) runs **after** the SEL read, so it cannot
explain the dispatch outcome (it only prevents a *second* router run from re-reading the value).

---

## 4. The mechanism: SWITCH indexes table[SEL−1]

Opcode dispatch table at **`0x08467434`** (found via the Thumb pointers to the op `0x28`
handler `0x080030a1` at `0x084674d4` and the op `0x41` handler `0x08003979` at `0x08467538`;
both give base `0x08467434`). Relevant handlers:

| Op | Handler | Role |
|---|---|---|
| `0x0d` RELOAD | `0x08001dbc` | (current scene, new sub) → scene-entry fn |
| `0x0e` LOAD | `0x08001df8` | (new scene, sub 0) → scene-entry fn |
| `0x1d` SWITCH | `0x080029fc` | **dispatches on table[SEL−1]** (see below) |
| `0x29` SEL=VARn | `0x080030fc` | reads byte `[0x02003990 + n]`, stores u16 to SEL `[0x03001fac]` |
| `0x2d` SETVAR | `0x080031ac` | writes byte to `[0x02003990 + n]` (var base `0x02003990` confirmed by literal) |
| `0x24` MENU | `0x08002e10` | calls menu engine `0x080084dc`, stores its (1-based) result to SEL `[0x03001fac]` |

**SWITCH handler `0x080029fc` (capstone, Thumb):**

```text
0x08002a04: ldr r0, [pc, #0x14]   ; r0 = [0x08002a1c] = 0x03001fac (SEL)
0x08002a06: ldrh r3, [r0]          ; r3 = SEL (u16)
0x08002a08: cmp r3, #0
0x08002a0a: bne #0x08002a28         ; SEL==0 → fall through (no jump)
0x08002a0c: ...                     ; SEL==0: advance pc past SWITCH (n*4+1), return
0x08002a28: ldrh r0, [r0]          ; r0 = SEL
0x08002a2a: subs r0, #1            ; r0 = SEL-1            <-- the −1
0x08002a2c: lsls r0, r0, #2         ; r0 = (SEL-1)*4
0x08002a2e: adds r2, r2, r0         ; r2 = target table + (SEL-1)*4
0x08002a3e..: copy 4 bytes [r2] → temp
0x08002a4c: ldr r0, [r5]            ; r0 = table[SEL-1]
0x08002a4e: str r0, [r6]            ; [0x03002c50] (pc) = table[SEL-1]  → jump
```

SEL storage is `0x03001fac` in **both** the SEL handler (literal at `0x0800312c` = `0x03001fac`)
and the SWITCH handler (literal at `0x08002a1c` = `0x03001fac`), and the var base is
`0x02003990` in both the SEL handler (literal at `0x08003130`) and the SETVAR handler
(literal at `0x080031e8`). The SEL that SWITCH reads is exactly the var the SEL op wrote.

**Cross-check — world-map dispatch (independent confirmation of SEL−1):**
`SEL=VAR108` (`0x080cffa5`) then `SWITCH n=7` (`0x080cffa8`) with targets
[`0x080cffd5` (LOAD scene 1), `0x080cffe6` (scene 2), `0x080cfff7` (scene 3),
`0x080d0008` (scene 4), `0x080d0019` (scene 5), `0x080d002a` (scene 6),
`0x080d003b` (scene 7)]. Live, VAR108=7 → Spat Tower (2026-11-07 15:12, RAM-verified).
Under SEL−1: SEL=7 → table[6] = `0x080d003b` → LOAD scene 7. ✓. Under 0-based indexing,
VAR108=7 would be out of range (n=7, indices 0–6) and VAR108=6 would map to Spat Tower —
contradicted by the live VAR108=7 read. **0-based indexing is refuted; SEL−1 is confirmed.**

**Corrected router dispatch (SEL−1):**

| var15 (= SEL) | SWITCH action | Destination |
|---|---|---|
| 0 | fall through → `JMP 0x080c6cf8` | RELOAD 1 → **7/1** |
| **1** | table[0] = `0x080c6cf8` | RELOAD 1 → **7/1** ← the live result |
| **2** | table[1] = `0x080c6cfa` | RELOAD 2 → **7/2** ← the real 7/2 value |
| 3 | table[2] = `0x080c6cfc` | RELOAD 3 → 7/3 |
| 4, 5, 6 | table[3..5] = `0x080c6cf8` | RELOAD 1 → 7/1 |
| 7 | table[6] = `0x080c6cfe` | RELOAD 7 → 7/7 |

So the driver tests did exactly what the code says: var15=1 held → SEL=1 → table[0] →
RELOAD 1 → 7/1. The router read var15 correctly; nothing was cleared, bypassed, or
misread. The flag2 trace §5 table (var15=1 → RELOAD 2 → 7/2) was the off-by-one error.

---

## 5. Corrections to prior reports (all from the SEL−1 indexing)

- **flag2_trace_2026-11-07.md §5 and spat72_entry_2026-11-07.md §1.4:** the router table
  was listed as var15=0→7/1, 1→7/2, 2→7/3, 6→7/7. Correct: 0→7/1, **1→7/1**, **2→7/2**,
  3→7/3, 4/5/6→7/1, 7→7/7. The "requirement for 7/2 is var15==1" is wrong; it is **var15==2**.
- **spat72 §1.2/§7 (router 4-item menu):** the menu's items map 1-based through the same
  SWITCH: item 0 (SEL=1) → RELOAD 1 (7/1), item 1 (SEL=2) → RELOAD 2 (7/2), item 2 (SEL=3) →
  RELOAD 3 (7/3), item 3 (SEL=4) → RELOAD 7 (7/7). The live procedure's "select the 2nd item,
  verify sel reads 1" is wrong: the 2nd item reads **SEL=2** (MENU returns a 1-based selection
  to `0x03001fac`; the 0-based reading was the same off-by-one). The 2nd item is still the
  right target for 7/2 — only the expected sel read was wrong.
- **spat72 §6.1/§1 (9-item room-select menu `0x080c6d08`):** item→var15 is unchanged
  (item 0→1, item 1→2, item 2→3, item 3→7, item 4→1, item 5→1), but the destinations shift:
  **item 1 (not item 0) is the 7/2 pick** (var15=2 → 7/2); item 0 → 7/1. The "pick item 0 →
  7/2" instruction was wrong.
- **spat72 §4.3 (Boutique 9/1 destination dispatch, SEL=VAR127, SWITCH n=7):** the VAR127
  index is also shifted by one: VAR127=7 (not 6) selects item 6 (SETVAR var15=2; LOAD scene 7).
  The var15=2 it sets **is** the correct 7/2 value under the corrected table — the Boutique
  path's var15 was right, only its VAR127 selector index was off by one. (The path remains
  unusable for the VAR127-writer / map-cursor reasons in spat72 §4.3.)
- **spat72 §4.2 (9/0 router skip path):** var15=1→9/1, 2→9/2, 3→9/3, 4→9/4 (not 0→1, 1→2, 2→3, 3→4).
- **World-map dispatch (mapnav_fragment §7.1 / spat72 §4.4):** VAR108=1→Clubhouse … VAR108=7→
  Spat Tower (not 0→Clubhouse … 6→Spat). Cursor values are 1–7; VAR108=0 falls through to the
  loop (no destination).
- **6/6 Spat exit (`0x080b5288`: SETVAR var108=7, `0x080b528c`: SETVAR var15=1, `0x080b5290`:
  LOAD scene 7):** under the corrected table var15=1 → **7/1**, not 7/2. It is a return to the
  tower entrance (7/1), consistent with its "return shortcut" role — not a 7/2 entry.
- **Pickup-note line 72 ("var15 dispatch happens ONLY when FLAG2==1"):** already refuted by the
  flag2 trace; the router's `BR var15>=1` (`0x080c6c75`) precedes the FLAG2 branch, so the
  dispatch runs with FLAG2==0. The dispatch itself is not FLAG2-gated; only the *menu* needs
  FLAG2==1 (with var15==0).

---

## 6. Remaining live route to 7/2

**Yes — one, and it was never tried: hold var15=2 (not 1) on the world map.**

- World map, cursor 7 (VAR108=7, RAM-verified), var15=2 held per-frame → A-press → map
  fragment (FLAG2==0, expected) → confirm (var96==0) → RET → `LOAD scene 7` → router →
  `BR var15>=1` → dispatch → SEL=2 → table[1] → **RELOAD 2 → 7/2**. Then checkpoint
  `spat-72-arrival` and verify VAR207=1 (set by 7/2 entry CALL `0x080c8fe7`), pc in
  `0x080c7f80`–`0x080c99a4`.
- The same value flows through the other (currently unusable) routes: 9-item menu item 1 →
  var15=2 → 7/2; Boutique 9/1 item 6 (VAR127=7) → var15=2 → LOAD scene 7 → 7/2.
- The 7/1 SEL=4 room-select trigger remains absent in variant A (probe 2026-11-07 ~23:00), so
  the in-tower menu route to var15=2 is still blocked; the world-map var15=2 hold is the
  only currently actionable route.

**Scope note:** the user decided 2026-11-08 ~01:26 EST to accept the static VAR209=3 trace as
the defeat_spat verification and not to pursue live 7/2 entry in this lineage. The var15=2
route above is a static finding, untested live; pursuing it would need a fresh user decision
(the re-scope stands until then). No live work was done for this trace (static only, per task).

---

## Appendix — key addresses

| Address | What |
|---|---|
| `0x084aa220` | destination-map fragment (op 0x13 struct entry + var96==0 wait + RET) |
| `0x084aa2af` / `0x084aa2b0` / `0x084aa2ba` | fragment wait loop (OP05; BR var96==0; RET) |
| `0x080d004c` | A-press routine (FLAG2 branch; CALL fragment `0x084aa220` @`0x080d0058`) |
| `0x080d003b` / `0x080d004a` | world-map dispatch target VAR108=7 (var34=34, var35=28, CALL, LOAD scene 7) |
| `0x080cffa1` / `0x080cffa5` / `0x080cffa8` | world-map dispatch (SEL=VAR108; SWITCH n=7) |
| `0x080cffcb` / `0x080d0093` | other world-map exit (D-pad/cursor natives only; returns to loop) |
| `0x080c6c68` | 7/0 router entry |
| `0x080c6c75` | BR var15>=1 → dispatch |
| `0x080c6c7f` | BRFLAG flag2 sense=0 → dispatch |
| `0x080c6cce` / `0x080c6cd1` / `0x080c6cd5` | SEL=VAR15 / SETVAR var15=0 / SWITCH n=7 |
| `0x080c6cf8` / `0x080c6cfa` / `0x080c6cfc` / `0x080c6cfe` | RELOAD 1 / 2 / 3 / 7 |
| `0x080cbf80` | router setup fragment (var127/FLAG272/FLAG409 only) |
| `0x08467434` | script-VM opcode dispatch table (4-byte Thumb-pointer entries) |
| `0x080029fc` | SWITCH handler (op `0x1d`): table[SEL−1]; SEL==0 falls through |
| `0x080030fc` | SEL handler (op `0x29`): `[0x02003990+n]` → SEL `[0x03001fac]` |
| `0x080031ac` | SETVAR handler (op `0x2d`): var base `0x02003990` |
| `0x08002e10` | MENU handler (op `0x24`): engine result (1-based) → SEL `[0x03001fac]` |
| `0x08001df8` / `0x08001dbc` | LOAD / RELOAD handlers (ops `0x0e` / `0x0d`) |
| `0x080009f8` | scene-entry fn (VAR13=scene, VAR14=sub; pc `[0x03002c50]`) |
| `0x084671e0` | scene-7 sub array (sub 0→`0x080c6c68`, 1→`0x080c6d90`, 2→`0x080c7f80`, 3→`0x080c9a60`) |
| `0x02003990` / `0x0200399F` / `0x03001fac` / `0x03002c50` | var base / var15 / SEL (u16) / script pc |
| `0x080c6d08` | 9-item room-select menu (item 1 → var15=2 → 7/2) |

Probes: `fr_a.py` (router/dispatch/fragment raw bytes), `fr_b.py` (router setup, var-base refs),
`fr_c.py` (router setup script, 7/1 + 7/2 entries), `fr_d.py` (0xa2/0xa7 handlers, scene/sub refs),
`fr_e.py` (0xa2, scene-load area), `fr_f.py` (scene-entry fn, per-frame driver, 0xa2 value-5),
`fr_g.py` (scene-entry literals, LOAD candidate, cleanup fn), `fr_h.py` (var-base store scan —
record sites write VAR96), `fr_i.py` (scene-entry callers, scene-7 array), `fr_j.py` (LOAD/RELOAD
fns, `0x08000be0`), `fr_k.py` (per-frame callees), `fr_l.py` (main loop, UI), `fr_m.py` (main loop),
`fr_n.py` (main-loop callee scan), `fr_o.py` (opcode dispatch table, LOAD/RELOAD handlers),
`fr_p.py` (SEL/SWITCH/SETVAR handlers), `fr_q.py` (literal resolution + cross-checks).
