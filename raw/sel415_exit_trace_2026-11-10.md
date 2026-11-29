# 4/15 → 4/7 return exit — static trace

**Date:** 2026-11-10. **Method:** static only (hamtools walker + linear decodes). No emulator, ROM, repo, or savestate touched.

## Verdict (up front)

**The exit is SEL-4, item 4 (Digdig).** Stand on the SEL-4 tile **(x=8, y=12)**, X-press → 4-item menu `[1,2,3,4]` → **Down ×3 → item 4 Digdig** (2 s hold) → **RELOAD 7** → 4/7. **No gate** — the SEL-4 handler has no flag/var check, and the item-4 target goes straight to RELOAD 7 after two transition CALLs. It is the **only** RELOAD in 4/15 (DFS over the 4/15 call graph, 1817 nodes, finds exactly one RELOAD: `0x080992c4`).

**The tile is already live-verified:** the parent X-pressed at (8,12) on 2026-11-10 ~03:05 EST and the menu opened at pc `0x08098e8f` — exactly the SEL-4 MENU op (`0x08098e8e`) + 1. The parent closed it with B without picking; the pick itself (item 4 → RELOAD 7) is code-proven below.

**Arrival in 4/7:** not pinned with confidence — the target sets `var34=48, var35=80`; calibrating against the 4/7→4/15 Digdig (`var34=208, var35=120` → arrival (13,12)) gives an expected arrival around **(x≈2–3, y≈8)** in 4/7 (low confidence; see §5). Verify live via `pos_live.txt` right after the RELOAD. No state is clobbered on re-entry: `var132` stays 3 and `var135` stays 1 (§5).

## 1. 4/15 main SWITCH — all 8 SEL targets

Entry `0x08098ba0` → `PLAYERLOOP` (`0x08098bb2`, the live free-roam pc) → `OP41 selector→VAR96` → BRs on VAR96 (2/3/4 = cutscene states) → **SWITCH n=8 @ `0x08098bd9`** (the census prints `0x0808bd9` — a dropped `9`; that address is outside ROM).

| SEL | Target | What it does |
|---|---|---|
| 1 | `0x08098dd6` | NATIVE; `BRFLAG flag6` → else JMP main loop. No menu, no exit. |
| 2 | `0x08098e0e` | NATIVE; `BRFLAG flag12` → LOAD scene 9 branch (§6); `BRFLAG flag6` → menu block `0x08098db0` (see below); else JMP loop. |
| 3 | `0x08098e63` | 4-item menu `[1,2,3,4]` → items go to generic word-use targets; item 4 → `0x0809929c` (CALL; JMP loop). No exit. |
| **4** | **`0x08098e89`** | **4-item menu `[1,2,3,4]` → item 4 → `0x080992a6` → RELOAD 7. THE EXIT.** |
| 5 | `0x08098eaf` | Hamha/Fussfuss handler (var135=1 setter, already done). |
| 6 | `0x08098f73` | `BRFLAG flag291` → 4-item menu; items set `var132=5` + lesson CALLs. No exit. |
| 7 | `0x08098fdf` | 4-item menu; items go to generic targets. No exit. |
| 8 | `0x08099005` | 4-item menu; items go to generic targets. No exit. |

## 2. The exit path in full (SEL-4)

```
0x08098e89: CALL 0x084a9eee          ; pre-menu setup (same as SEL-3/5/7/8)
0x08098e8e: MENU count=4 items=[1,2,3,4] items@0x084aab26 pred@0x084aab54
            ; items table 0x084aab26 = 01 02 03 04 = Hamha, Hif-hif, Tack-Q, Digdig
0x08098e98: SWITCH n=4 targets=[0x0809902b, 0x080990a0, 0x080991b3, 0x080992a6]
            ; item 4 (cursor (3,0)) -> 0x080992a6
0x080992a6: SETWORDVAR var34=48
0x080992ab: SETWORDVAR var35=80
0x080992b0: CALL 0x084ae77c          ; transition effect (NATIVE + SEL=VAR96; no gate)
0x080992b5: SETWORDVAR var34=48
0x080992ba: SETWORDVAR var35=80
0x080992bf: CALL 0x084aa220          ; fade-wait (NATIVE 0x0801165d x2, waits on FLAG19 = transient "fade done")
0x080992c4: RELOAD 7                ; -> 4/7
```

No `BR`, `BRFLAG`, or var/flag check appears anywhere between the SEL-4 handler entry and RELOAD 7. The FLAG19 waits in `0x084aa220` are a transition synchronisation (FLAG19 is set by the fade routine itself), not a state gate. The FLAG16 branches in `0x084ae795` select animation variants and converge to RET. **The exit is ungated in the current live state** (var135=1, var132=3, var137=3, FLAG293=1, FLAG287=1, var133=4 — none of these are read on this path).

## 3. The SEL-4 tile — (x=8, y=12), ACTION (X-press)

- **Live evidence (parent, 2026-11-10 ~03:05 EST):** pin (x=8, y=12) + X-press (2 s hold) → menu open, mode 2, cursor (0,0), items `[1,2,3,4,0,0]`, **pc `0x08098e8f`** = SEL-4 MENU op (`0x08098e8e`) + 1. The parent closed it with B. This is the same pin+X-press protocol that opens the SEL-5 menu at (20,13)/(24,17), and the pc matches the SEL-4 handler exactly (it does not match any other menu in 4/15).
- The tile is conveniently close to the 4/15 entry point (arrival (13,12)) — 5 cells west.
- **Why the parent's other X-presses did not find it:** (14,14) and (12,15) are **SEL-2** tiles, not SEL-4. SEL-2's FLAG6 branch reaches a separate 4-item menu block at `0x08098db0` (MENU op `0x08098db5`, pc `0x08098db6` — exactly what the parent saw there); its SWITCH is `[0x0809902b, 0x080990a0, 0x080991a9, 0x0809929c]`, and its item 4 goes to `0x0809929c` (generic CALL, JMP loop) — **not** the exit. The pc distinguishes the two menus: SEL-4 menu pc = `0x08098e8f`, SEL-2 menu pc = `0x08098db6`.
- **Blob caveat:** the census's 4/15 attr blob (`0x0834d214`, 19 rows × 48) is **not** the SEL map — a raw u16 dump contains neither `0x0005` (SEL-5) nor `0x0004` (SEL-4) anywhere, and the values look like a tilemap/compressed data. The four other map pointers in the 4/15 entry setup (`0x0834a644`, `0x0834c6f4`, `0x0834ccb0`, `0x0834cdd4`, from op 0x06/0x34/0x35 commands) also contain no raw `0x0004`/`0x0005` at the known tiles, so the SEL map is either compressed and decompressed into RAM at entry, or stored in a form this trace did not decode. **The full SEL-4 tile set therefore could not be enumerated statically; (8,12) is the one tile confirmed live, and it is sufficient.** (The census's SEL-5 tile coordinates are nonetheless correct live — the blob address, not the coordinates, is wrong.) 4/15 has no NPC records (`RECORDS ... recl_src=0x0` in the entry setup), so the exit is tile-based, not NPC-based.

## 4. Why walking the edges failed

The parent tried west (rows 5/12/13), north (20,1), south (20,18), east (46,10)→(49,9) — all walled or exit-less. That is consistent with this trace: **4/15 has no walk-to (AUTO) exit at all.** Its only exit is the SEL-4 **ACTION** (X-press) menu pick. The signpost with the west-pointing red arrow near (13–15, 14–16) is scenery, not the trigger. The "RELOAD 7 (only exit)" line in the census is correct about the destination; it just never said the trigger is a menu pick.

## 5. Arrival in 4/7 + state on re-entry

- The Digdig target sets `var34=48, var35=80` before the transition CALLs. Calibration point: the 4/7→4/15 Digdig target (`0x0808fa3c`) sets `var34=208, var35=120` and Hamtaro arrives in 4/15 at (13,12) settled. If arrival scales as x = var34/16, y = var35/10, the return arrival is **(3, 8)**; if the transient (8,12) read is the true spawn (x = var34/26), it is **(~2, 8)**. Either way the arrival is in the **northwest of 4/7, around (2–3, 8)** — low confidence, verify live. (The plain AUTO exits do not set var34/var35 at all — e.g. 4/6 SEL-2 → RELOAD 7 sets neither — so var34/var35 are specific to the Digdig/menu exits.)
- **No state clobber on re-entering 4/7:** the 4/7 entry setup (`0x0808f912`) would set `var132=4` only if FLAG290==1 AND var40!=15 AND var132==3. In the live state FLAG290==0 and var40==15 (set by the 4/15 entry), so both branches skip it — **var132 stays 3, var135 stays 1**. (var40=15 is set by the 4/15 entry setup `0x08098d7d`.)
- After arriving in 4/7, the known routes resume: 4/7→4/6 via SEL-3 west edge (pin (1,10), step west); 4/6→4/4 via SEL-1 south (pin (20,35), step south onto row 36). Then the SEL-8 step in 4/4 (row 27, cols 16–18, var135==1): X-press → 4-item menu → item 3 Tack-Q → item 1 Yep-P → RELOAD 8.

## 6. Side note — the other apparent exit (SEL-2 → LOAD scene 9)

SEL-2's FLAG12 branch (`0x08098e28`) does `SETVAR var127=4, var15=1` → **LOAD scene 9** (Boutique). FLAG12 is a transient live-input flag (per the lesson-gates report, a spin-wait, not a persistent gate), so this is not a usable exit in normal play — and it does not go to 4/7 anyway. It is listed here only so the parent does not mistake it for the return.

## 7. Exact live instructions

Starting point: 4/15 free roam (main loop pc `0x08098bb3`), var135=1 checkpointed.

1. **Pin (x=8, y=12)** (write `8 12` to `/tmp/pin_target.txt`, wait ~2 s, then `off`). Confirm `pos_live.txt` reads cell (8,12).
2. **X-press (2 s hold)** → 4-item menu. Verify pc `0x08098e8f`, mode 2, cursor (0,0). (If pc reads `0x08098db6` instead, Hamtaro is on a SEL-2 tile, not SEL-4 — re-pin to (8,12).)
3. **Down ×3** (plain K, 0.15 s taps) → cursor (3,0) = item 4 Digdig.
4. **Select with a 2 s A hold** → transition → RELOAD 7 → 4/7. Read `pos_live.txt` immediately: expect sub=7, arrival around (2–3, 8); confirm subscene=7 and pc in the 4/7 main loop (`0x0808f4fc`).
5. **Do not press A again** until the pc has settled in the 4/7 main loop — extra A-presses on the arrival tile could re-trigger a menu.

### If the (8,12) menu does not open
Re-pin to (8,12) and confirm the feet cell reads (8,12) before X-pressing (the trigger uses the feet cell, same protocol as the SEL-5 tiles). If it still does not open, the tile may have shifted with var135=1 (the 4/6/4/7 menu variants change with var135, but no var135 reader exists in the 4/15 SEL-4 path — so this is not expected). Do not pick item 4 in the `0x08098db6` (SEL-2) menu — it goes to `0x0809929c`, not the exit.

## Probe files

`sel415_a.py`–`sel415_l.py`, outputs `sel415_*_out.txt` in `~/workspace/hamtaro/`.
Key results: main SWITCH + all 8 SEL targets (sel415_a), all menu item targets incl. RELOAD 7 (sel415_c), entry setup + RECORDS + `0x08098db0` menu block (sel415_d), blob fingerprint scan + entry pointers (sel415_e/f), var34/var35 calibration (sel415_g/h), 4/7 entry var132 branch (sel415_i), CALL-chain gate check + items table (sel415_j), RELOAD census/DFS (sel415_k), SEL-2 LOAD-9 branch (sel415_l).
