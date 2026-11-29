# Sesam-E step 2 static trace — 2/18 SEL-10 → var107=3

Date: 2026-11-09. Static only (hamtools walker + Capstone + a small script-VM
simulator). Probes: `s2_a.py`–`s2_e.py` in `~/workspace/hamtaro/`.
ROM: base ROM, file offset = GBA addr − 0x08000000.

## Headline

**NONE of the four items of the 4-item menu leads to var107=3.** The 4-item
menu the operator interacted with live is a decoy "use word" menu belonging to
a *different* handler (SEL 7/8/9, flag16 branch). The real step-2 path is:

> Step onto the SEL-10 AUTO tile (36,10) with **flag163==1** → Yep/No menu
> `[7,8]` at 0x08069832 → pick **item 1 (Yep)** → `SETVAR var107=3` at
> 0x0806992e (flag163 is cleared by the handler).

The SEL-10 handler has **no 4-item menu**. The blocker live was not the menu
pick — it was that **pinning does not fire AUTO tiles** (no step event), so
the A-press on the pinned tile opened decoy menus instead, and flag163 was
false in the true post-step-1 state.

## Q1 — Which item of the first 4-item menu leads to var107=3? NONE.

Two different 4-item menus were hit live; both are dead ends (simulation cases
F and G, `s2_d.py`).

### The 0x08069766 menu (SEL 7/8/9 handler, flag16 branch) — the one hit first

- Belongs to the SEL 7/8/9 handler at 0x080696fb (`SETFLAG flag350=1`,
  spin-wait, `PLACE`, `SETVAR var18=19`, then `BRFLAG flag16` → 0x08069760).
- `MENU [1,2,3,4]` at 0x08069766; `SWITCH n=4` at 0x08069770, targets
  `[0x08069bba, 0x08069c1c, 0x08069c68, 0x08069c94]` (selector 1-based).
  **Correction to the task brief:** the SWITCH is n=4, not n=5.
  0x08069782 is the fall-through address after the SWITCH table, not a target.
- Item 1 (Hamha) → 0x08069bba → word-use animation/call chain → TEXTs →
  **`SETFLAG flag399=1` at 0x08069bec** (path 0x08069bba → 0x08069bbf →
  0x08069bc4 → 0x08069bc9 → 0x08069be3 → 0x08069be9 → 0x08069bec, confirmed
  by forward BFS). Simulation case F: 800 steps maxed in the word-use wait
  loop, VAR107 stays 2. **Item 1 does not advance var107 — it sets flag399,
  which is a prerequisite for the flag163 setter (see Q4).** The operator's
  live item-1 pick ended at pc 0x08069bd2, *before* the SETFLAG at 0x08069bec,
  so flag399 was (probably) not set in that attempt.
- Items 2/3/4 → 0x08069c1c / 0x08069c68 / 0x08069c94 (other word-use actions).
  None touches var107. (Not individually simulated; all four arms are
  word-use sequences in the same handler, and the handler contains no
  `SETVAR var107` — the only `SETVAR var107=3` in the scene is at 0x0806992e,
  which is not reachable from this SWITCH.)

### The 0x08069576 menu (SWITCH n=1 path) — the one hit second

- `MENU [1,2,3,4]` at 0x08069576, reached from the main-loop fall-through /
  SWITCH n=1 path (predecessors 0x080694ec, 0x080695d2, 0x08069614, 0x08069669).
- Simulation case G (pick item 1): reaches the main loop in 46 steps, VAR107
  stays 2. Dead end.

## Q2 — How is BRFLAG flag163 at 0x08069796 reached?

Directly from the **main-loop `SWITCH n=13` at 0x080694af** (SEL 1-based):
SEL 10 → target[9] = **0x08069796**. Its only predecessor is 0x080694af.
It is NOT a target of the 0x08069760 menu's SWITCH.

The SEL-10 handler (0x08069796) is:
```
BRFLAG flag163 sense=0 -> 0x080694e5        ; flag163==0: skip, back to main loop
BRFLAG flag16  sense=1 -> 0x080697d5        ; flag16==1: skip the flag16 branch
TEXT 0x08477f22 ; TEXT 0x08477f4a           ; dialogue
OP45 (0x0806982c, operand 02)
MENU count=2 items=[7,8] at 0x08069832      ; Yep / No
SWITCH n=2 [0x0806984b (Yep), 0x08069946 (No)]
  Yep arm: ... SETFLAG flag163=0 at 0x080698c6 ...
           ... BR var1>=64 (bank 1) ...
           SETVAR var107=3 at 0x0806992e
           JMP 0x0806947e (main loop)
```
Simulation case A (SEL-10 entry, flag163=1, pick Yep): **VAR107=3,
flag163=CLEAR, back to main loop in 202 steps.** Case B (pick No): VAR107
stays 2. Case C (flag163=0): 6 steps to main loop via the BRFLAG skip.

### The SEL-3 cutscene handler is a second route to the same Yep/No menu

Handler at 0x080695d9:
```
BRFLAG flag163 sense=0 -> 0x08069600        ; flag163==0: skip
BR var107>=3 -> 0x08069600                  ; var107>=3: skip
NATIVE (0x080695eb)
BR var0>=88 (bank 1) -> 0x08069600          ; wordvar0>=88: skip
JMP 0x0806979e                               ; into the SEL-10 dialogue, past the flag163 gate
... else (0x08069600): CALL 0x084aa5df -> SWITCH n=2 -> RELOAD 19 or JMP 0x08069570
```
Simulation case D (SEL-3 entry, flag163=1, var107=2, wordvar0=0, pick Yep):
**VAR107=3, flag163=CLEAR.** Case E (SEL-3, flag163=0): VAR107 stays 2,
RELOAD 19 path (which resets to title in this lineage).

So the Yep/No menu comes from **SEL-10 (step-on) or SEL-3 (east-edge step-on)**,
never from a 4-item menu. SEL-3 needs one extra condition the SEL-10 path does
not: **wordvar0 (word var 0 at 0x0201D0B0) < 88** — verify live before relying
on the SEL-3 route.

## Q3 — Exact live trigger sequence for step 2

Prerequisites: **VAR107=2** (done, step 1) and **FLAG163=1**.
(FLAG163 is false in the true post-step-1 state. For a test, inject it; for
the natural chain, see Q4. Note: a QuickSave1 load was observed resetting
var107=1 and flag163=false — re-inject both before resuming.)

1. In 2/18, get Hamtaro to **(35,10)** (pin is fine for positioning).
2. **Step east onto (36,10) with a genuine D-pad step** — a single brief
   Right tap (~0.15s at 100% speed). **Pinning onto (36,10) does NOT fire
   the AUTO tile** (no step event); that is why the A-press opened decoy
   menus. Do NOT A-press while standing on the tile — the A-press triggers
   the decoy word menus, not SEL-10.
3. The SEL-10 handler runs (dialogue TEXTs, then the Yep/No menu `[7,8]`).
   The menu is invisible (same as 2/7 — cursor sprite off-screen at
   x=0x0100,y=0x0100). Advance TEXTs with A, then pick **item 1 (Yep)** with
   a **2-second A hold** (short taps are not sampled in these invisible
   router menus).
4. Verify **VAR107=3** (flag163 will be cleared by the handler). Save a
   checkpoint.
5. Then return to 2/7 with var107=3 for the Sesam-E lesson (→ FLAG117).

**Overshoot note:** if the Right tap carries Hamtaro to col 37–39 (SEL-3),
that is *not* a failure provided flag163==1, var107<3, and wordvar0<88 — the
SEL-3 cutscene branch jumps to the same Yep/No menu. If any of those three
fails, SEL-3 takes RELOAD 19 (title reset in this lineage). The earlier live
title reset on walking east happened with flag163==0, i.e. the RELOAD branch.

**Do NOT** brute-force items 3/4 in the decoy 4-item menus (simulation cases
F/G: they cannot advance var107).

## Q4 — What sets FLAG163 naturally?

**The only SETFLAG flag163=1 in the ROM is at 0x08053b6b, in scene 1.3
(Clubhouse).** Raw scan for `46 a3 00` finds exactly three hits: 0x08053b6b
(SET, value 1), 0x080698c6 (CLEAR, value 0 — the Yep-path clearer), and
0x0842b639 (data-table false positive, value 71).

### Trigger (scene 1.3, SEL-4 and SEL-5 handlers)

Both handlers are identical in their gates:
```
SEL-4 at 0x0805371c / SEL-5 at 0x08053778:
  BR var133>=4 (bank 0) -> 0x080537ad        ; var133>=4: skip (already done)
  BRFLAG flag332 sense=0 -> 0x08053751       ; flag332==0: skip
  BRFLAG flag399 sense=0 -> 0x08053751       ; flag399==0: skip
  OP45 ; MENU count=1 items=[10]             ; forced pick: word 10 = Lookie (starter)
  SWITCH n=1 -> 0x08053b26 (SEL-4) / 0x08053b30 (SEL-5)
    ... CALLs, TEXT 0x08470572, TEXT 0x0846c644 ...
    SETVAR var9=9 ; SETVAR var18=10
    SETFLAG flag163=1 at 0x08053b6b
    SETFLAG flag332=0 at 0x08053b6f           ; flag332 is consumed
    ... JMP 0x0805352f (main loop)
```
(The setter block itself re-checks flag399 at 0x08053b06.) Reachability
confirmed by forward BFS from SEL-4 and SEL-5 without going through the main
loop; SEL 1/2/3/6/7/8 do not reach it.

### The two prerequisite flags

- **flag399** — set at **0x08069bec in 2/18**, reached via the 0x08069766
  menu item 1 (Hamha) → 0x08069bba arm (see Q1). This is the *only* flag399
  setter in the ROM (raw scan for `46 8f 01`: one hit, value 1; no CLEAR
  site). The operator's live item-1 pick was on this path but stopped at
  pc 0x08069bd2, before the SETFLAG — let the handler run to completion
  (animation + TEXTs) and verify flag399 live.
- **flag332** — set at **0x08063005 in scene 2.11** (Sunny Peak 2/11, the
  Blushie room), preceded by `SETVAR var38=3`. This is the only flag332=1
  site (raw scan for `46 4c 01`: 0x08063005 value 1; 0x08053b6f value 0 is
  the consumer). The exact trigger (which SEL/NPC in 2/11) is **not yet
  traced** — open item. It is plausible this is part of the 2/11 (Blushie)
  content, which would make Sesam-E step 2 depend on progress in 2/11.

### Natural chain (summary)

```
2/18: 0x08069766 menu item 1 (Hamha) -> flag399=1
2/11: (untraced trigger) -> SETVAR var38=3 -> flag332=1
1.3:  SEL-4 or SEL-5, var133<4, flag332==1, flag399==1
      -> 1-item menu (Lookie) -> flag163=1, flag332=0
2/18: step onto SEL-10 (36,10) -> Yep/No -> Yep -> var107=3
2/7:  lesson cutscene -> FLAG117 (Sesam-E learned)
```

Confidence: high for the setter site, gates, and flag399 path (simulation +
forward/reverse BFS + raw census). Medium for the natural *order* (the chain
is assembled from separate static facts; it has not been played through live).
Low/unknown for the flag332 trigger in 2/11.

## Q5 — Is the route trace's claim correct?

**Partially correct.**

- Correct: the Yep/No menu `[7,8]` at 0x08069832 is real, and picking item 1
  (Yep) does lead to `SETVAR var107=3` at 0x0806992e (simulation case A).
- Wrong: the claim that flag163 "is probably set when var107 becomes 2"
  (step 1). Verified live false 2026-11-09 — step 1 does not set flag163.
  Flag163 is set in Clubhouse 1.3, gated on flag332 and flag399.
- Misleading/omitted: the SEL-10 handler has **no 4-item menu** before the
  Yep/No menu. The 4-item menus the operator hit are decoy "use word" menus
  from other handlers (SEL 7/8/9 flag16 branch; SWITCH n=1 path). The claim
  also omits that SEL-10 is an AUTO tile that must be **stepped onto**
  (pinning does not fire it) and that the Yep/No menu only opens when
  flag163==1.

## Simulator notes and assumptions

- `s2_d.py`: a small script-VM simulator (walker boundaries + Capstone
  operand layouts verified against raw bytes). Operand layouts: SETVAR 0x2d
  value u8 at +3; SETWORDVAR 0x2e value u16 LE at +3; BR-var 0x30/0x31/0x32
  value u8 at +4, target u32 at +6; BRFLAG 0x33 target at +4; SWITCH 0x1d
  selector 1-based (selector 0 falls through); MENU result goes to SEL
  (1-based position). Op 0x1f is a subroutine RETURN; op 0x01 is halt.
- Natives 0x08049648, 0x080499b4, 0x0804a8c4, 0x0804a914 are 'fixed'
  (event_natives.csv). Wait-loops (BR var223<2 at 0x084acf57, BR var98>=1 /
  var102>=1 in 0x084ac212/0x084ac551) are fast-forwarded on the assumption
  the native wait completes; BR-anim (0x3c) is treated as fall-through
  (animation assumed complete). Case F's 800-step cap is a simulator
  artifact of the un-modelled word-use animation loop, not evidence the
  path is infinite — the live game completes the animation and reaches
  0x08069bec.
- Cases run: A (SEL-10, flag163=1, Yep → var107=3 ✓), B (SEL-10, No →
  stays 2), C (SEL-10, flag163=0 → skip, stays 2), D (SEL-3, flag163=1,
  var107=2, wordvar0=0, Yep → var107=3 ✓), E (SEL-3, flag163=0 → RELOAD 19,
  stays 2), F (0x08069760 menu item 1 → word-use wait, stays 2), G
  (0x08069576 menu item 1 → main loop in 46 steps, stays 2).

## Open items for the live operator

1. Re-inject **var107=2 and flag163=1** if the current state was reset by a
   QuickSave load, then **step** (do not pin, do not A-press) onto (36,10).
2. Verify **wordvar0 (0x0201D0B0) < 88** before relying on the SEL-3
   overshoot path.
3. Trace the **flag332 trigger in 2/11** (0x08063005, after SETVAR var38=3)
   if the natural (non-injected) flag163 chain is to be played.
4. Verify **flag399** is set after letting the 0x08069766 menu item-1
   handler run to completion.
