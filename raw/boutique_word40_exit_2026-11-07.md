# Boutique / Word-40 / Wild Woods Exit — static trace (2026-11-07)

**Task:** option (b) from `loves20_2026-11-07.md` §9.2 — find a genuinely new exit from Wild
Woods (scene 6) to the world map / Sandy Bay. Static only; no emulator, ROM, repo, savestate,
or flag file touched. Probes `bw40_a.py`–`bw40_AD.py` in `~/workspace/hamtaro/`.

## Verdict: VIABLE — two independent exits, both statically complete

**Route A (primary): the exit menu is NOT dead code.** Every Wild Woods room's main loop CALLs
the exit menu (`0x080B1EA2`) when `VAR96==3`, and the menu's item 9 sets `VAR96=4`, which the
caller's return dispatch turns into `LOAD scene 10` → world map (`10/3`). This works from the
current save's room (6/17) with no word, flag, or couple prerequisite. One live question
remains: what sets `VAR96=3` (prime candidate: Start — see §1.3).

**Route B (backup): 6/12 Digdig.** `6/12 SEL=1` → 4-item menu → item 4 (Digdig) → `LOAD scene 10`
at `0x080BD994` → `10/3` world map. Needs the SEL=1 tile location (not pinned statically) and
Digdig learned. No Ta-Dah / word-40 / couple prerequisite.

**Lead 1 (word 40): CLOSED for this save.** Lesson site found (6/12 Bog fragment), but gated
on Ta-Dah (FLAG120=0 live; Ta-Dah window closed, VAR130=10) and FLAG201 (live value unknown).

**Lead 2 (Boutique): CLOSED for this save (unreachable), though the Boutique itself has exits.**
Reaching it from Wild Woods needs word 40 via 6/15's Entry-card menu; 6/19 SEL=11 is dead and
6/14 SEL=10 is not an Entry-card menu (corrections below).

**Lead 3 (6/15): reachable, but not needed for the exit.** Reachable via the exit menu's item 6
(VAR15=15) or 6/17's Entry-card menu (word 40 — blocked). It has its own Entry-card menu →
Boutique and its own exit-menu wiring.

---

## 1. Route A — the exit menu (primary)

### 1.1 The static chain (complete, room by room)

Every Wild Woods room main loop has the same shape (6/12 shown; 6/14/6/15/6/16/6/17/6/19
verified identical in structure):

```
OP05, PLAYERLOOP, OP41 selector->VAR96, BR var96==0 -> tile SWITCH
op 0x28, SWITCH n=5 -> [loop, h1, h2, CALL exit menu, loop]
```

`VAR96==3` → `CALL 0x080B1EA2` (exit menu). Call sites ROM-wide (18): `0x080B220A`,
`0x080B290D`, `0x080B38AA`, `0x080B40BD`, `0x080B4CC5`, `0x080B6B7C`, `0x080B86E4`,
`0x080B92E4`, `0x080BBE32`, `0x080BC8FA`, `0x080BD480` (6/12), `0x080BE9AC`,
`0x080C0098` (6/14), `0x080C1498` (6/15), `0x080C23C4` (6/16), `0x080C2C70` (6/17),
`0x080C41B2` (6/18), `0x080C5CE7` (6/19).

Exit menu `0x080B1EA2`: 9-item menu `[162,163,164,165,166,167,95,96,103]` at `0x080B1EA7`,
then `SWITCH n=9` at `0x080B1EB1`. Item mapping (verified):

| item | sets | effect (via caller return dispatch) |
|---|---|---|
| 1–6 | `VAR15=12/1/5/9/14/15` + `VAR96=1` | `LOAD scene 6` → 6/0 router → `RELOAD VAR15` (rooms 6/12, 6/1, 6/5, 6/9, 6/14, 6/15) |
| 7 | `VAR96=2` | `CALL 0x0804E2FC`, back to main loop |
| 8 | `VAR96=3` | back to main loop (cancel) |
| **9** | **`VAR96=4`** (at `0x080B1F1C`) | **`LOAD scene 10`** → world map |

Return dispatch (identical pattern in every room; 6/17 verified in full):

```
0x080C2C70: CALL 0x080B1EA2        (6/17 main loop, VAR96==3 target)
0x080C2C75: SEL=VAR96
0x080C2C78: SWITCH n=4 -> [0x080C2C8F, 0x080C2C9B, 0x080C2CA5, 0x080C2CAA]
  0x080C2C8F (VAR96=1): CALL 0x080C36A7, CALL 0x080B1F24, LOAD scene 6
  0x080C2C9B (VAR96=2): CALL 0x0804E2FC, JMP main loop
  0x080C2CA5 (VAR96=3): JMP main loop
  0x080C2CAA (VAR96=4): CALL 0x080C36A7, CALL 0x080B1F24, LOAD scene 10  @ 0x080C2CB4
```

Same 4th-branch `LOAD scene 10` confirmed in 6/12 (`0x080BD4BA`), 6/14 (`0x080C00D2`),
6/15 (`0x080C14DC`).

### 1.2 World-map landing: `10/3` is the world map (proven)

`LOAD scene 10` → room entry (subscene 0) → `10/0` router `0x080CEA78`: `SEL=VAR15`,
`SWITCH n=13` → `RELOAD 1..13`; `SEL=0` falls through to `0x080CEAB6` = `RELOAD 3`
(verified: `0x080CEAB6` decodes as `RELOAD 3`; fall-through semantics confirmed by the
6/0-router precedent). `10/3` entry `0x080CFE24` → loop → dispatch at `0x080CFFA5`:
**`SEL=VAR108`** (world-map cursor) → `SWITCH n=7` → `LOAD scene 1..7`
(cursor 1→Clubhouse, 2→Sunny Peak, 3→Fun Land, **4→Sandy Bay**, 5→Boo Manor,
6→Wild Woods, 7→Spat Tower). `VAR15` is almost certainly 0 in 6/12/6/17 (6/0 router resets
it to 0 on scene-6 entry at `0x080B1E1D`; no `SETVAR var15` in 6/11–6/19 room code except
Bluhoo `=5`, not taken) — but this **needs a live read** (see §1.4).

### 1.3 The one open live question: what sets `VAR96==3`?

No script `SETVAR var96` exists anywhere in scene 6 (ROM-wide scan of `0x080B0000–0x080D0000`
found none). `VAR96` is written by `OP41` (from the selector), by natives (`PLAYERLOOP`
input handling), and by the exit menu itself. Live evidence:

- **For Start:** in 6/19, pressing Start left `VAR96==3` ("Start gives 3", 2026-11-07 live
  note), and 6/19's `VAR96==3` target `0x080C5CE7` **is** `CALL 0x080B1EA2` (decoded this
  trace) — so Start → exit menu in 6/19, not the Ham Dictionary as the driver run described
  it (likely a misidentification of the 9-item word menu).
- **Against / conflicting:** a 6/14 live test recorded "Start does nothing in the overworld
  in 6/14". This conflicts with the static wiring (6/14's `VAR96==3` → `CALL 0x080B1EA2`
  at `0x080C0098`, verified). Possible explanations: the press didn't register (holds <0.5 s
  often register nothing — documented), or the test ran while `VAR96` was stuck nonzero / a
  menu was open. **This needs one live re-test, not a veto of the route.**

Assumption (labelled): Start sets `VAR96=3` via the shared `PLAYERLOOP` native in all
Wild Woods rooms. If the re-test shows Start does something else in 6/17, the fallback is
to find the `VAR96=3` setter live (watch `0x03002C40` while pressing each button).

### 1.4 Live recipe — Route A (from 6/17 free roam, current save)

1. Save state first (named backup, verify md5). Confirm free roam in 6/17.
2. **Pre-checks (live reads):** `VAR96` (`0x03002C40`) == 0; `VAR15` (byte var 15,
   `0x0200399F`) == 0. If `VAR15 != 0`, do NOT proceed blind — the `10/x` landing changes
   (`VAR15=12` → 10/12 Clubhouse chain; `VAR15=1` → 10/1, destination not established).
3. Press **Start** (Tab+Enter, hold ~1 s). Expect the 9-item menu to open; `VAR96` should
   read 3. If nothing opens, hold longer and re-read `VAR96`; report the result.
4. Navigate to **item 9 (last item)** and select it (A / Tab+X). `VAR96` should read 4.
5. `LOAD scene 10` → `10/0` router → `RELOAD 3` → **10/3 world map** on screen. Confirm.
6. World-map cursor Down to **4 (Sandy Bay)** → `LOAD scene 4` → Sandy Bay.
7. Save a named checkpoint on arrival (Sandy Bay) and update `current_state.txt`.

No word, flag, couple, or loves prerequisite. Works from any Wild Woods room with the
menu wired in (all of 6/1–6/19 per the 18 call sites).

---

## 2. Route B — 6/12 Digdig (backup)

- `6/12 SEL=1` handler `0x080BD934`: 4-item menu `[1,2,3,4]` → item 4 (Digdig, word 4) →
  `0x080BD973`: `SETWORDVAR var34=184, var35=72`; speak routine `0x084AE77C` (Digdig bark
  `0x0846C6B0`, returns normally, no gate); `CALL 0x084AA220` (input-wait, returns normally);
  `SETVAR var177=0`; `CALL 0x080BE816` (clears vars 183–196); **`LOAD scene 10` at
  `0x080BD994`**. No `BR` gates on the linear path; no `VAR15` write. Same pattern as
  Sunny 2/8 (sel-7 → Digdig → `LOAD scene 10`).
- Landing: same as Route A — `VAR15=0` → `10/3` world map → cursor 4 → Sandy Bay.
- **Recipe from 6/17:** 6/17 SEL=3 → 6/16; 6/16 Tile B sel=2 → 6/12 (entry takes the
  `VAR40==16` branch `0x080BE671`, avoiding the stuck op-0x3c wait in the default branch —
  see §5). In 6/12, find the SEL=1 tile (see gap below) → menu → item 4 Digdig.
- **Pre-checks:** `VAR15==0`; FLAG74 (Digdig learned) == 1 — presumed 1 (Digdig was used in
  Sunny 2.9/2.8) but not confirmed in this save's live-state list; `VAR40==16` on 6/12 entry.
- **Gap (open):** the SEL=1 tile's location in 6/12 is NOT pinned statically. The 6/12 attr
  map was not found: no op 0x07 in `0x080BD3F8–0x080BE920`, no op 0x06 with dst
  `0x0201E2D0` in scene 6, and descriptor f1 `0x080BE87C` is a native jump table
  (`0x00000026`, then pointers `0x080451BD`, `0x08045615`, …), not the map. The map is
  presumably installed by the shared room-entry native from the descriptor. Live: sweep
  6/12 with a selector display (pin/walk method used for 6/13/6/17). Known 6/12 tiles from
  live notes: SEL=3 east strip cols 39–43 rows 10–31 (Tile A `0x0403`); SEL=4 Tile A row 36.
  SEL=5 (Bog, §3) is likewise a tile, location unknown.

---

## 3. Lead 1 — word 40: lesson site found, CLOSED for this save

- **Lesson site:** `SETVAR var118=40` at `0x080BE43F`, inside lesson routine `0x080BE425`
  (`BRFLAG flag110 sense=1` → skip if learned; FLAG233=1; FLAG234=1; NATIVE `0x0804CEF5`;
  `CALL 0x084AADF7`; `SETVAR var118=40`; …; TEXT `0x0846C67D` "You learned [word]!").
  Word flags are set by the learn native, not op 0x46 — FLAG110 and FLAG91 have no op 0x46
  writers ROM-wide.
- **Sole caller:** `0x080BDE3B`, inside the Bog fragment in **6/12** (entry `0x080BD3F8`,
  main loop `0x080BD402`, tile SWITCH n=18 at `0x080BD431`).
- **Path:** 6/12 SEL=5 → 8-item menu `[1,2,3,4,19,0,50,0]` at `0x080BDAB5` → item 7
  (word 50, Ta-Dah) → `0x080BDC44` → speak routine `0x084AFA78` (Ta-Dah bark
  `0x0846C84E`, returns normally) → `BRFLAG flag201 sense=1` at `0x080BDC49` → Bog fragment
  (`0x080BDC86`, TEXTs "Bog say thank you! Bog teach special skill!", "Baaaaaa!!") →
  `0x080BDE3B` CALL lesson → TEXT `0x0849CC9C` "Hee hee… [word] let's you swing from vine
  to vine and travel around like a monkey!" (word 40 = vine-swing / Entry card).
- **Gates (both block live):** (a) Ta-Dah must be learned — FLAG120=0 live, so menu item 7
  shows as "?" and selecting "?" does NOT run the handler (proven 2026-11-07). Ta-Dah's own
  lesson (Sandy 4/1, VAR130 must be 5/6) is closed: live VAR130=10. (b) FLAG201==1 — only
  writers ROM-wide: `=1` at `0x0805C2EA` (Sunny Peak 2/5, Hot Spring Egg dig), `=0` at
  `0x080BDD1B` (end of the Bog fragment itself); live value unknown statically.
- This 6/12 Bog lesson fragment is NOT the sel-17 report's "Bog fragment" (6/6, sel-17
  Inventor+wife award, gates VAR140==3 + FLAG173 + Ta-Dah). The 6/12 fragment has no
  VAR140/FLAG173 gate in the traced path.
- **Verdict:** word 40 is NOT learnable from the current live state. The 6/12 lesson route
  is closed unless Ta-Dah is learned first (its window is closed).

### Corrections to prior claims (word 40 / Entry card)

- **6/17 SEL=4 Entry-card menu item 5 does NOT load the Boutique.** Target `0x080C3014`:
  `SETWORDVAR var34=32, var35=112, var36=72, var37=112`; `BR var19==3` → `CALL 0x084AD088`;
  `SETVAR var225=2, var226=2`; `CALL 0x084AF61E`; `CALL 0x084A9FCC`; FLAG690=1;
  `SETVAR var182=17`; **`RELOAD 15` at `0x080C305B`**. It is a 6/15 shuttle (needs word 40
  anyway: item 5 shows "?" while word 40 is unlearned). The sel12_617 / loves20 §8.4 claim
  that it LOADs scene 9 is wrong.
- **6/14 SEL=10 is NOT an Entry-card menu.** Handler `0x080C1047` opens a 4-item word menu
  `[1,2,3,4]`; DFS (follow_calls, budget 600 hit) shows no `LOAD scene 9` in 6/14 at all.
  The loves20 §8.4 claim is wrong. (Caveat: DFS hit budget; but the handler's opening
  command is the 4-item menu, not the 6-item Entry-card menu `[1,2,3,4,40,0]`.)
- **6/12 SEL=11 Entry-card menu** (`0x080BE249`, `[1,2,3,4,40,0]`) item 5 → FLAG684=1 →
  **`RELOAD 11`**, not the Boutique. Different rooms' Entry-card menus lead different places.

---

## 4. Lead 2 — Boutique (scene 9): has exits, but unreachable from this save

Scene-9 array `0x08467260` (5 subscenes): 9/0 `0x080CBDB8`, 9/1 `0x080CBF93`,
9/2 `0x080CCD28`, 9/3 `0x080DF870`, 9/4 `0x080CD930`.

- **9/0:** router only (`RELOAD 1–4`). **9/2:** `RELOAD 1/4` only.
- **9/1 (main room):** entry `0x080CBF93`: `BR wordvar14==20 → 0x080DC4A1` (the loves==20
  cutscene is also checked on Boutique entry — 7th BR site); main loop with tile SWITCH
  n=11. Exits found: **`LOAD scene 10` at `0x080CC807`** (preceded by `CALL 0x084AA220`
  input-wait at `0x080CC802` — an ungated leave-the-shop exit, reached from a tile/menu
  handler; exact trigger selector not pinned) → world map; and a destination dispatch at
  `0x080CC260`: `SEL=VAR127` → `SWITCH n=7` → `SETVAR var15=12` then `LOAD scene 2..7`
  (2→Sunny, 3→Fun Land, 4→Sandy, 5→Boo, 6→Wild Woods, 7→Spat). (`VAR127` has no writer
  inside 9/1 — set by the preceding destination menu; not decoded further.)
- **9/3:** same scene 2–7 dispatch (`0x080DF9E2–0x080DFA00`) plus four `LOAD scene 0`
  stubs (`0x080DFA02–0x080DFA08`, purpose unresolved — likely invalid-destination padding).
- **9/4:** `RELOAD 1/2` and **`LOAD scene 7` (Spat Tower) at `0x080CDCFB`**, gated on
  FLAG400 (`BRFLAG flag400` at `0x080CDCC0`) among other conditions — a Boutique→Spat Tower
  exit, not needed for the Wild Woods exit goal.
- **How the Boutique is reached (LOAD scene 9 sites):** `0x0805A1CC`, `0x08063D21`,
  `0x0806FD9F`, `0x080833B4`, `0x08090D05`, `0x08098E61`, `0x0809D9EE`, `0x080B112C`,
  `0x080C16BB` (**6/15 Entry-card**, see §5), `0x080C60E7` (6/19 SEL=11 — dead, no sel-11
  tile/NPC in 6/19 reclist `0x080C6C00`), `0x080C7C2E`, `0x080C84A1`, `0x080C9E27`.
  From Wild Woods specifically only 6/15 (word 40) and the dead 6/19 SEL=11 exist.
- **Verdict:** the Boutique's exits are real, but the Boutique is unreachable from the
  current save (word 40 unlearnable). If a future save has word 40, 6/15 Entry-card →
  Boutique → `LOAD scene 10` (`0x080CC807`) → world map is a third exit route.

---

## 5. Lead 3 — room 6/15: reachable (via the exit menu), not needed for the exit

- Entry `0x080C1430`, main loop `0x080C143A` (same shape as §1.1: `VAR96==3` → `CALL 0x080B1EA2`
  at `0x080C1498`; return dispatch `SEL=VAR96`, `SWITCH n=4` → `VAR96=1` → `LOAD scene 6`
  `0x080C14C1`, `VAR96=4` → `LOAD scene 10` `0x080C14DC`).
- Tile SWITCH n=10 at `0x080C1469`. Includes an **Entry-card menu** `[1,2,3,4,40,0]` at
  `0x080C166E` (tile SEL=3 → `0x080C1669` → menu); item 5 → `SETVAR var15=1` (`0x080C16B7`)
  → **`LOAD scene 9` (Boutique) at `0x080C16BB`**. Also a `[1,2,3,4,70,0]` menu
  (`0x080C15DA`), several 4-item word menus, `RELOAD 16` at `0x080C17AD`, FLAG674/FLAG411
  references.
- **How 6/15 is reached:** `RELOAD 15` exists at exactly two sites ROM-wide in scene 6:
  `0x080B1E90` (6/0 router, `VAR15=15` — reachable via exit-menu item 6, `VAR15=15`) and
  `0x080C305B` (6/17 Entry-card item 5 — needs word 40). No tile in any Wild Woods room
  RELOADs 15. So 6/15 is reachable from the current save **via Route A**: open the exit
  menu in 6/17, choose item 6 (`VAR15=15`) → `LOAD scene 6` → 6/0 router → `RELOAD 15`.
  The loves20 claim that 6/15 is "isolated" is true only while the exit menu is believed
  dead; it is not.
- 6/15's own exits mirror the other rooms (exit menu → world map); it adds no new exit
  beyond Routes A/B, but it is the Boutique's doorway for a future word-40 save.

---

## 6. Corrections to prior reports (summary)

| Prior claim | Correction (this trace) |
|---|---|
| loves20 §8.1: "No Wild Woods room has a direct world-map exit" | Wrong twice over: 6/12 Digdig → `LOAD scene 10` (`0x080BD994`), and the exit menu's item 9 → `LOAD scene 10` in every room (6/12 `0x080BD4BA`, 6/14 `0x080C00D2`, 6/15 `0x080C14DC`, 6/17 `0x080C2CB4`). |
| "Exit menu is dead code — no trigger exists" (2026-11-07) | Wrong. Called from 18 main-loop sites on `VAR96==3` (all Wild Woods rooms). The prior test forced `VAR96=4` (the menu's *output* state) instead of `VAR96=3` (its *input* trigger); `OP41` overwrites `VAR96` mid-frame, so forcing never worked. |
| loves20 §8.4 / sel12_617: "6/17 SEL=4 Entry-card item 5 LOADs scene 9 (Boutique)" | Wrong — it `RELOAD`s 15 (6/15 shuttle), `0x080C3014`→`0x080C305B`. |
| loves20 §8.4: "6/14 SEL=10 menu LOADs scene 9" | Wrong — 6/14 SEL=10 is a 4-item word menu; no `LOAD scene 9` in 6/14. |
| Driver run: "Start opens the Ham Dictionary in 6/19" | 6/19's `VAR96==3` target `0x080C5CE7` is `CALL 0x080B1EA2` (exit menu), not a dictionary routine. Likely a misidentification of the 9-item word menu. Supports Start → `VAR96=3`. |
| "6/15 is isolated" | Reachable via exit-menu item 6 (`VAR15=15`) from any Wild Woods room. |
| loves20 §9.2 premise: only the 6/19 cutscene / Bluhoo / 6/6 Spat exits exist | The exit menu and the 6/12 Digdig exit were missed; both are live-reachable. |

What still stands: loves==20 unreachable in this lineage (sole writer `Event_UpdateRescueAward`
phase 1; max ~12); Bluhoo circular (needs FLAG423 ← Sunny 2/5); 6/6 Spat exit blocked
(Ta-Dah missable, VAR130=10); 6/19 SEL=11 Boutique dead; word 40 unlearnable (this report, §3).

## 7. Scene-10 survey (supporting)

Descriptor array `0x084672B0`: 10/0 `0x080CEA78` (router, §1.2), 10/1 `0x080CEAD4`
(338 cmds; var24 phase 1→5 machine with flags 6/9, var26; four `LOAD scene 10` sites —
Clubhouse→map transition/intro, not the map display; full decode not needed for the exit),
10/2 `0x080CF484`, **10/3 `0x080CFE24` = world map** (§1.2), 10/4 `0x080D0207`,
10/5 `0x080D0FEB`, 10/6 `0x080D2998`, 10/7 `0x080D7500` (95 cmds, no scene loads — cutscene
room), 10/8/10/9 STUB `0x0804D420`, 10/10 `0x080D97B0` (RELOAD only), 10/11 `0x080DB63A`
(`LOAD scene 7` at `0x080DBFBA` — routes to Spat Tower), 10/12 `0x080DC450` (contains the
loves==20 cutscene `LOAD scene 10` at `0x080DC4E3`), 10/13 `0x080DF2E0` (`LOAD scene 10` at
`0x080DF4D4`), 10/14+ STUB.

## 8. Open items (live verification needed — none blocks the static verdict)

1. **What sets `VAR96==3`?** Prime candidate Start (6/19 live: "Start gives 3"); conflicts
   with a 6/14 "Start does nothing" test. Re-test in 6/17 with a ~1 s hold and a `VAR96`
   read after the press. If Start fails, watch `0x03002C40` while trying Select / A.
2. **Live `VAR15`** in 6/17 (expected 0; decides the `10/x` landing — §1.4 step 2).
3. **Live FLAG74** (Digdig learned) for Route B.
4. **Live FLAG201** (gates the word-40 lesson; §3) — only matters if word 40 is ever pursued.
5. **6/12 SEL=1 / SEL=5 tile locations** (Route B trigger; §2 gap) — live sweep with a
   selector display.
6. **9/1 `LOAD scene 10` (`0x080CC807`) trigger selector** and 9/3's `LOAD scene 0` stubs —
   only relevant for a future word-40 save's Boutique route.
7. **10/1's var24 machine** — not needed for the exit (10/3 is the map); leave unless
   `VAR15` ever reads 1 on arrival.

## 9. Key addresses (all verified this trace)

- Exit menu `0x080B1EA2`; menu `0x080B1EA7`; item SWITCH `0x080B1EB1`; item 9 → `VAR96=4`
  at `0x080B1F1C`; item 1–6 → `VAR96=1` at `0x080B1EE0/0x080B1EE9/0x080B1EF2/0x080B1EFB/
  0x080B1F04/0x080B1F0D` (with `VAR15=12/1/5/9/14/15`).
- Exit-menu calls: 6/12 `0x080BD480`, 6/14 `0x080C0098`, 6/15 `0x080C1498`, 6/16 `0x080C23C4`,
  6/17 `0x080C2C70`, 6/19 `0x080C5CE7` (+12 more in 6/1–6/11/6/13/6/18).
- `LOAD scene 10` (exit-menu return): 6/12 `0x080BD4BA`, 6/14 `0x080C00D2`, 6/15 `0x080C14DC`,
  6/17 `0x080C2CB4`.
- 6/12 Digdig: SEL=1 menu `0x080BD934`; Digdig branch `0x080BD973`; `LOAD scene 10`
  `0x080BD994`; tile SWITCH n=18 `0x080BD431`.
- Word-40 lesson routine `0x080BE425`; `SETVAR var118=40` `0x080BE43F`; sole caller
  `0x080BDE3B`; SEL=5 menu `0x080BDAB5`; Ta-Dah branch `0x080BDC44`; FLAG201 gate
  `0x080BDC49`; FLAG201 writers `=1` `0x0805C2EA`, `=0` `0x080BDD1B`.
- 6/15: entry `0x080C1430`; Entry-card menu `0x080C166E`; item 5 → `LOAD scene 9`
  `0x080C16BB` (`SETVAR var15=1` `0x080C16B7`); `RELOAD 15` sites `0x080B1E90`, `0x080C305B`.
- 6/17 Entry-card item 5 → `0x080C3014` → `RELOAD 15` `0x080C305B`.
- Boutique: 9/1 entry `0x080CBF93`; `LOAD scene 10` `0x080CC807`; VAR127 dispatch
  `0x080CC260`; 9/4 `LOAD scene 7` `0x080CDCFB` (FLAG400 gate `0x080CDCC0`); 9/3 dispatch
  `0x080DF9E2`.
- 10/0 router `0x080CEA78` (SWITCH n=13 at `0x080CEA80`, fall-through `0x080CEAB6` =
  `RELOAD 3`); **10/3 world map** `0x080CFE24` (cursor dispatch `SEL=VAR108` at `0x080CFFA5`,
  `SWITCH n=7` → `LOAD scene 1..7`).
- LOAD handler `0x08001DF8`; RELOAD handler `0x08001DBC`; 6/0 router `0x080B1DAC`
  (`VAR15=15` → `RELOAD 15` at `0x080B1E90`).
- RAM: `VAR96` byte var 96 `0x03002C40`; `VAR15` byte var 15 `0x0200399F`; `VAR40`
  `0x020039B8`; `VAR108` world-map cursor (byte var 108); loves word var 14 `0x0201D0CC`;
  scene byte `0x03002C48`.

## 10. Probe inventory (all in `~/workspace/hamtaro/`, static only)

`bw40_a.py`–`bw40_v.py` (prior session: word-40 census/lesson, 6/12 Digdig + Bog, 6/0 + 10/0
routers, 10/x survey, exit-menu decode, handler disassembly) · `bw40_w.py` (10/0 fall-through
→ RELOAD 3; DFS 10/3 = world map) · `bw40_x.py` (op 0x06 scan, Boutique 9/0–9/4 exits,
6/15 DFS, 6/17 Entry-card target, RELOAD 15 census) · `bw40_y.py` (6/17 Entry-card
continuation → RELOAD 15; 6/15 entry; 9/1 entry + dispatch; 9/4 LOAD scene 7 context) ·
`bw40_z.py` (9/1 LOAD-10 predecessors; 6/15 var96 targets; 6/14 entry + SWITCHes) ·
`bw40_AA.py` (6/14 var96=3 target; 6/15 return dispatch; 6/14 SEL=10/11 DFS; 6/19 main
loop) · `bw40_AB.py` (6/14 return dispatch; 6/14 SEL=10/11 follow-calls DFS; 6/19 VAR96
targets; SETVAR var96 scan — none in scene 6) · `bw40_AC.py` (18 exit-menu call sites;
6/12 main loop; 6/19 VAR96 targets; 6/14 return dispatch) · `bw40_AD.py` (6/12/6/17/6/16
exit-menu return dispatch; exit-menu item→VAR96 mapping).
