# Board respawn trace — do the three board pickups reappear after Panda's give?

**Date:** 2026-11-12. **Author:** subagent (driver run 04:00 EST).
**Scope:** static only (hamtools `g11_lib` walker + raw ROM scans; no emulator,
no ROM/repo/savestate writes, no `current_state.txt` touched).
**ROM:** `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3).
**Probes:** `~/workspace/hamtaro/br_a.py` … `br_p.py` (+ inline exec checks).
**Question:** after Panda's give in 2.14, the clear sub (`0x08066c07`) sets
FLAG166/FLAG167/FLAG168 (the three boards) to 0. Do the three board pickups
RESPAWN — i.e., can the player re-obtain boards after a give, enabling a
second give? This decides whether var125=6/7 is vanilla-reachable via two gives.

**Background (taken as established, verified where cited):** give increment rule
(<3 boards → var125 += 1; all 3 boards → += 2) and the clear sub's flag list,
from `var125_56_and_28sel7_trace_2026-11-12.md`; give predicate
(FLAG165 OR FLAG166/167/168) at `0x08065f95` and the clear-sub decode, from
`flag165_census_2026-11-09.md`; 5/33 room map/SELs, from
`boo533_mirror_trace_2026-11-10.md`; 4/5 blob-select, from
`jar3_jar4_triggers_2026-11-08.md`.

## 0. Verdicts (read this first)

| Board | Site | Respawn after a give? | Mechanism |
|---|---|---|---|
| Sandy (FLAG166) | 4/5, SEL-3 menu item 2 | **NO** | One-shot guard FLAG404 (`0x0808cba7`); give never clears FLAG404. The SEL-3 tile itself is also removed: after the pickup the blob-select loads blob `0x0832ac2c`, which contains **zero** `0x0003` tiles. |
| Boo (FLAG167) | 5/33, SEL-11 menu item 2 | **NO** | Grant is dispatched purely on **var165** (`0x080b0570`); on the first 5/33 entry after a give the entry chain (`0x080aff79`) sets **var165=3** (when var166==1, FLAG371==1, no board flags set), so the next grant is the FLAG188 item, not a board. No writer can return var165 to 0/1/2 post-give. |
| Sandy / Boss's via 5/33 | 5/33, SEL-11 menu item 2 | **NO** | Same var165=3 mechanism. The sync fragment (`0x080b077b`) and re-grant fragment (`0x080b0840`) can only move var165 using a board flag the player already holds — circular post-give — and var166==2 (the re-grant gate) is wiped by the entry sub on every re-entry. |
| Boss's (FLAG168) | 1/1, Boss NPC fragment `0x08050135` | **NO** | One-shot guard FLAG466 (`0x08050139`); give never clears FLAG466. Single writer, never cleared. |

**Overall verdict: NO board respawns. A player who gives all 3 boards at
var125=3 is stuck at var125=5** (3→5 via the +2 bonus, no boards left for a
second give), exactly as the task's stated consequence. **BUT the stronger
claim "var125=6 is unreachable in vanilla" is FALSE** — see §5: var125=6 is
reachable without any respawn, by giving **one board per give (1+1+1)**,
because the three pickups are three *separate* one-shots. The 1+1+1 path
has one additional gate: the Boss's board in 1/1 requires FLAG400==1, which
in reachable code is set only by the Spat final fight (§3.3) — so the third
single give can only happen post-Spat. Hamtast is therefore vanilla-reachable,
but only after Spat is defeated (unless the player never wastes a board).

## 1. Sandy Board — FLAG166, scene 4/5 — NO RESPAWN

### 1.1 Handler and presence gate

- The pickup is reached through the **SEL-3** menu in 4/5. Room SWITCH n=6
  at `0x0808c833` targets `['0x0808cab1', '0x0808cad5', '0x0808cafb',
  '0x0808cb21', '0x0808cb47', '0x0808cb6d']`; SEL 3 → `0x0808cafb` →
  `MENU count=4 [1,2,3,4]` → `SWITCH n=4` targets `['0x0808cb93',
  '0x0808cba7', '0x0808ce1a', '0x0808ce2e']`; **item 2 (Hif-hif) →
  `0x0808cba7`**, the board fragment. (Correction to the background note:
  the board is item 2 of the SEL-3 menu, not item 3 of the SEL-4/jar menu.
  SEL 4 → `0x0808cb21` is the Jar 4 menu; item 2 there → `0x0808cc01`.)
- The SEL-3 tile is the `0x0003` tile. In the pre-pickup blob `0x0832ab5c`
  (loaded when VAR133≥4, FLAG404==0, FLAG405==0) it sits at **(col 22,
  rows 7–11) and (cols 18–19, row 14)** (decompressed with `g10_common.lz77`,
  `br_h.py`). Stand on one + X → SEL=3.
- Board fragment `0x0808cba7` (`br_c.py`):
  ```
  0x0808cba7: CALL 0x084ad6a0            ; Hif-hif word routine stub
  0x0808cbac: BRFLAG flag404 sense=1 -> 0x0808cbfc   ; if FLAG404==1, skip
  0x0808cbb4: FLAG404=1
  0x0808cbb8: FLAG166=1                 ; Sandy board
  0x0808cbbc: FLAG475=1
  0x0808cbc0: op 0x3b
  0x0808cbc3: OP35
  0x0808cbd2: OP06
  0x0808cbdb: CALL 0x084ab3bf            ; item grant
  0x0808cbe0: SETVAR var9=12            ; item 12 = Sandy board
  0x0808cbe4: CALL 0x084b1c43
  0x0808cbe9: TEXT ptr 0x0846c644        ; "You got ..." pickup text
  0x0808cbef: CALL 0x084ab3c4
  0x0808cbf4: op 0x19
  0x0808cbf7: CALL 0x0808dce7            ; reload blob-select
  0x0808cbfc: JMP 0x0808c804              ; main loop
  ```

### 1.2 Why it does not respawn (two independent blocks)

1. **The fragment guard is FLAG404, not FLAG166.** The give's clear sub
   clears FLAG166 but never touches FLAG404 (FLAG404 has exactly one writer
   in the ROM, `=1` at `0x0808cbb4`, zero `=0` writers; §4). Re-entering the
   fragment after a give hits `BRFLAG flag404 sense=1 -> 0x0808cbfc` and
   jumps straight back to the main loop — no grant, no text, nothing.
2. **The tile itself disappears.** The blob-select `0x0808dce7` (`br_c.py`,
   `br_d.py`):
   - VAR133<4 → base blob `0x0832aa40` (no `0x0003`, no `0x0004`).
   - FLAG404==0, FLAG405==0 → blob `0x0832ab5c` (has `0x0003` + `0x0004`).
   - FLAG404==0, FLAG405==1 → blob `0x0832ad00` (has `0x0003`, no `0x0004`).
   - FLAG404==1, FLAG405==0 → blob `0x0832ac2c` (**`0x0003` count = 0**;
     `0x0004` at (21,4–6) + (16–18,9)).
   - FLAG404==1, FLAG405==1 → base blob (neither tile).
   After the board pickup the fragment itself CALLs the blob-select
   (`0x0808cbf7`), so the SEL-3 tile is gone immediately, and every later
   4/5 entry (FLAG404==1) loads a blob with no `0x0003` tile. The player
   cannot even open the SEL-3 menu again, let alone re-grant.
   (Note: the SEL-4/jar tile `0x0004` *does* survive the board pickup
   — blob `0x0832ac2c` still has it — so Jar 4 remains obtainable; only the
   board tile is removed.)

### 1.3 Verdict: NO. The Sandy board is a strict one-shot, gated on FLAG404.

## 2. Boo Board (and Sandy/Boss's re-grants) — scene 5/33 — NO RESPAWN

### 2.1 The SEL-11 grant handler `0x080b0570` — dispatched purely on var165

(`br_a.py`; confirms and extends `boo_static_2026-11-05.md` §5.2.)

```
0x080b0570: CALL 0x084ad723
0x080b0575: op 0x3b
0x080b0578: BR var165==3 -> 0x080b05dd
0x080b0582: BR var165==1 -> 0x080b05ab
0x080b058c: BR var165==2 -> 0x080b05b8
0x080b0596: FLAG167=1                 ; fall-through: var165==0 → Boo board
0x080b059a: FLAG371=1
0x080b059e: FLAG476=1
0x080b05a2: SETVAR var9=13            ; item 13 = Boo board
0x080b05a6: JMP 0x080b05c0
0x080b05ab: FLAG166=1                 ; var165==1 → Sandy board
0x080b05af: SETVAR var9=12
0x080b05b3: JMP 0x080b05c0
0x080b05b8: FLAG168=1                 ; var165==2 → Boss's board
0x080b05bc: SETVAR var9=14
0x080b05c0: OP35
0x080b05cf: OP06
0x080b05d8: JMP 0x080b0601
0x080b05dd: FLAG188=1                 ; var165==3 → NOT a board
0x080b05e1: FLAG362=1
0x080b05e5: SETVAR var9=34            ; item 34 (not a board flag)
0x080b05e9: OP35
0x080b05f8: OP06
0x080b0601: CALL 0x084ab3bf            ; item grant
0x080b0606: CALL 0x084b1c43
0x080b060b: TEXT ptr 0x0846c644
0x080b0611: CALL 0x084ab3c4
0x080b0616: op 0x19
0x080b0619: SETVAR var166=1           ; *** marks "a board was just granted"
0x080b061d: CALL 0x080b0db7
0x080b0622: JMP 0x080afe14             ; main loop
```

Reached from the SEL-11 handler `0x080b0336` → `MENU [1,2,3,4]` →
`SWITCH n=4` targets `['0x080b049d', '0x080b0570', '0x080b0627',
'0x080b063b']`; **item 2 (Hif-hif) → `0x080b0570`**. SEL-11 tile is
`0x000b` at **(10–14,25) and (8,26–28)** (live map, `boo533` §4). The menu
items are the four starter words; item 2 is offered unconditionally (no
predicate hides it). **The handler has NO flag guard at all** — it grants
 purely on the current value of var165. So the whole respawn question for
5/33 reduces to: *what is var165 when the player re-enters 5/33 after a give?*

### 2.2 var165 writers — complete census (only five sites, all in 5/33)

SETVAR var165 raw scan (`2d a5 00 XX`) = walker census, exact agreement:

| Site | Value | Fragment | Meaning |
|---|---|---|---|
| `0x080affbc` | 3 | 5/33 entry chain (`0x080aff79`) | §2.3 — the post-give trap |
| `0x080b07a9` | 0 | Sync fragment `0x080b077b` | FLAG167 held → var165=0 |
| `0x080b07b6` | 1 | Sync fragment `0x080b077b` | FLAG166 held (167 clear) → var165=1 |
| `0x080b07c3` | 2 | Sync fragment `0x080b077b` | FLAG168 held (166/167 clear) → var165=2 |
| `0x080b07ec` | 3 | Sync fragment `0x080b077b` | FLAG188 held → var165=3 |

**No other SETVAR var165 exists in the ROM.** var165 is never reset to 0/1/2
by any entry, exit, or room code — only by the two fragments above.

### 2.3 The entry chain — the decisive mechanism (`0x080aff79`)

5/33 entry runs `CALL 0x080afec5` first (`0x080afe00`). Inside that entry
subroutine (`br_b3.py` — full command listing `0x080afe00–0x080b0000`):

```
0x080aff79: BR var166==1 -> 0x080aff8c   ; only run the chain if a board was granted last visit
0x080aff83: SETVAR var166=0
0x080aff87: JMP 0x080affc4               ; (var166 != 1: reset var166, skip chain)
0x080aff8c: BRFLAG flag362 sense=1 -> 0x080affc4   ; skip unless FLAG362==0
0x080aff94: BRFLAG flag371 sense=0 -> 0x080affc4   ; skip unless FLAG371==1 (Boo ever granted)
0x080aff9c: BRFLAG flag166 sense=1 -> 0x080affc4   ; skip if still holding Sandy
0x080affa4: BRFLAG flag167 sense=1 -> 0x080affc4   ; skip if still holding Boo
0x080affac: BRFLAG flag168 sense=1 -> 0x080affc4   ; skip if still holding Boss's
0x080affb4: BRFLAG flag188 sense=1 -> 0x080affc4   ; skip if FLAG188 already granted
0x080affbc: SETVAR var165=3
0x080affc0: SETVAR var166=0
0x080affc4: SETVAR var429=0              ; mirror-game vars reset
0x080affc8: SETVAR var430=0
0x080affcc: SETVAR var432=0
0x080affd0: SETVAR var433=0
0x080affd4: SETVAR var434=0
0x080affd8: op 0x0a
0x080affdc: RET?
```

**Semantics.** var166==1 means "a board was granted during the last 5/33
visit" (set only by the grant tail `0x080b0619`). On re-entry the chain
runs; it sets **var165=3** exactly when the player now holds **no** board
flag (FLAG166/167/168 all 0) **and** FLAG371==1 (the Boo board was granted
at least once — FLAG371 is set only alongside the var165==0 grant) **and**
FLAG362==0 / FLAG188==0 (the var165==3 grant has not happened yet). The
give produces exactly that state (it clears 166/167/168 and touches nothing
else), so **the first 5/33 entry after a give sets var165=3** (given
var166==1 at that entry, which holds whenever the last 5/33 visit ended
with a grant and no intervening entry consumed it; if var166==0 because an
earlier post-give entry already ran the chain, var165 is *already* 3).
After that, the SEL-11 handler takes the var165==3 branch: FLAG188=1,
FLAG362=1, item 34 — **not a board**. The Boo/Sandy/Boss's board flags can
never be set by this handler again (var165 stays 3: the entry chain's
FLAG362==1 check then blocks re-setting it, and no other writer sets
var165 to 0/1/2 without a held board flag — §2.4).

Two corollaries worth recording:
- The chain does **not** fire while the player still holds any board flag
  (any of the three `BRFLAG … sense=1 -> skip` edges). So re-entering 5/33
  *between* grants, while holding a board, leaves var165 untouched.
  The trap springs only once the player holds zero boards — i.e. after a give.
- If the player never granted in 5/33 before their first give (var166==0,
  FLAG371==0), the chain is skipped on entry and var165 stays 0 — so the
  Boo board can still be granted once afterwards (this is what makes the
  1+1+1 path in §5 work even when Boo is not the first board given).

### 2.4 The sync fragment `0x080b077b` — cannot create a board from nothing

SEL-9 menu item 5 (word 61) target (`br_b.py`, `br_b2.py`):

```
0x080b077b: BRFLAG flag167 sense=1 -> 0x080b07a5
0x080b0783: BRFLAG flag166 sense=1 -> 0x080b07b2
0x080b078b: BRFLAG flag168 sense=1 -> 0x080b07bf
0x080b0793: BRFLAG flag188 sense=1 -> 0x080b07e8
0x080b079b: CALL 0x080b0906              ; none held → TEXT only, return
0x080b07a0: JMP 0x080afe14
0x080b07a5: FLAG167=0 ; SETVAR var165=0 ; JMP 0x080b07c7
0x080b07b2: FLAG166=0 ; SETVAR var165=1 ; JMP 0x080b07c7
0x080b07bf: FLAG168=0 ; SETVAR var165=2 ; JMP 0x080b07c7
0x080b07c7: op 0x0f (PLACE) ; op 0x53 ; op 0x53 ; JMP 0x080b080c
0x080b07e8: FLAG188=0 ; SETVAR var165=3 ; op 0x0f ; op 0x53 ; op 0x53
0x080b080c: SETWORDVAR var34=56 ; var35=200 ; var36=96 ; var37=200
0x080b0811: (cont.) var225=2 ; var226=2 ; CALL 0x084acc2e ; CALL 0x084afcfd
0x080b0832: SETVAR var166=2
0x080b0836: CALL 0x080b0d87
0x080b083b: JMP 0x080afe14
```

This fragment **consumes** a held board flag (first match in priority order
167 > 166 > 168 > 188), records its index in var165, and sets var166=2.
It can only move var165 using a board flag the player **already holds**;
after a give (all three flags 0) its ladder falls through to the TEXT call
and changes nothing. It is also effectively unreachable in the live room:
SEL 9 has no tile and no record in 5/33 (`boo533` §3–§4, re-confirmed by
tile scan — zero `0x0009`/`0x0409`/`0xf8c0` cells — and the reclist parse,
which installs only ent 24 sel 0/8). Whether or not SEL 9 is reachable
through some unexamined OP35 patch variant, the fragment cannot help
post-give: it needs a held board to do anything.

### 2.5 The re-grant fragment `0x080b0840` — gated on var166==2, wiped on re-entry

Targets[4] of the SEL-10 menu SWITCH (`0x080b031b`, menu `[1,2,3,4,62]`,
item 5 = word 62; SEL-10 tile `0x000a` at (11–13,33)) (`br_i.py`, `br_p.py`):

```
0x080b0840: BR var166==2 -> 0x080b0854
0x080b084a: CALL 0x080b0915              ; var166 != 2 → TEXT only, return
0x080b084f: JMP 0x080afe14
0x080b0854: BR var165==1 -> 0x080b087b
0x080b085e: BR var165==2 -> 0x080b0884
0x080b0868: BR var165==3 -> 0x080b088d
0x080b0872: FLAG167=1                   ; fall-through: var165==0 → Boo
0x080b0876: JMP 0x080b0891
0x080b087b: FLAG166=1                   ; var165==1 → Sandy
0x080b087f: JMP 0x080b0891
0x080b0884: FLAG168=1                   ; var165==2 → Boss's
0x080b0888: JMP 0x080b0891
0x080b088d: FLAG188=1                   ; var165==3
0x080b0891: SETWORDVAR var34=72 ; var35=240 ; var36=112 ; var37=240
0x080b089b: (cont.) var225=2 ; var226=2 ; CALL 0x084acca7 ; op 0x0f
0x080b08c0: CALL 0x084afdbd
0x080b08c5: SETVAR var166=1             ; back to "granted" state
0x080b08c9: CALL 0x080b0d97
0x080b08ce: JMP 0x080afe14
```

This is the mirror game's "return the board" step: it re-sets the board
flag for the current var165 — but **only when var166==2**, which is set
solely by the sync fragment's tail (`0x080b0832`) in the same visit. The
entry subroutine resets var166 to 0 on every entry where var166!=1
(`0x080aff83`), so var166==2 **does not survive leaving and re-entering
5/33**. Post-give, var166==2 is unreachable (the sync fragment cannot run
without a held board), so the re-grant fragment always takes its TEXT
branch. It cannot re-create a board flag after a give. (For completeness:
the extra FLAG166/167/168 `=1` writers at `0x080b087b`/`0x080b0872`/
`0x080b0884` found by the §4 census are exactly this fragment — not a
third grant path.)

### 2.6 Verdict: NO. After a give, 5/33 grants FLAG188 (item 34), never a board.

## 3. Boss's Board — FLAG168, scene 1/1 (Clubhouse) — NO RESPAWN

### 3.1 Handler and presence gate

Board fragment `0x08050135` (`br_d.py`), called from three paths in the
Boss NPC interaction fragment (`0x0804ffe7` → `CALL 0x08050135` at
`0x08050046`, `0x0805006f`, `0x08050079`; the NPC fragment itself is
targets[0] of the menu SWITCH at `0x0804f498`):

```
0x08050135: SETVAR var96=0
0x08050139: BRFLAG flag466 sense=1 -> 0x0805024b   ; if FLAG466==1, RET (skip)
0x08050141: BRFLAG flag400 sense=0 -> 0x0805024b   ; if FLAG400==0, RET
0x08050149: BRFLAG flag126 sense=0 -> 0x0805024b   ; if FLAG126==0, RET
0x08050151: CALL 0x084ac58d
0x08050156: CALL 0x084b44d1
0x0805015b: TEXT ptr 0x0846ceb0
0x08050161: op 0x19
0x08050164: OP45
0x0805016a: MENU count=2 items=[7, 8]               ; Yep-P / No-P
0x08050174: SWITCH n=2 targets=['0x08050183', '0x0805022e']
0x0805017e: JMP 0x08050164
0x08050183: (Yep-P) CALL 0x084aebaa ; CALL 0x084b44d1 ; TEXT 0x0846cf68
            op 0x19 ; OP35 ; OP06 ; ... (placement/cutscene ops)
0x080501f4: SETVAR var9=14            ; item 14 = Boss's board
0x080501f8: CALL 0x084b1c43
0x080501fd: TEXT ptr 0x0846c644        ; "You got ..." pickup text
0x08050203: op 0x19
0x08050206: FLAG168=1                 ; Boss's board
0x0805020a: op 0x10 ; op 0x10 ; OP05 ; op 0x3c
0x08050221: FLAG466=1                 ; *** companion one-shot flag
0x08050225: SETVAR var96=1
0x08050229: JMP 0x0805024b (RET)
0x0805022e: (No-P) ... TEXT 0x0846cf7d ; JMP 0x0805024b
```

### 3.2 Why it does not respawn

The fragment's first check is the one-shot guard **FLAG466**: if
FLAG466==1 the fragment returns immediately, before any dialogue or menu.
FLAG466 has exactly one writer in the ROM (`=1` at `0x08050221`, the grant
tail) and **zero `=0` writers** (raw scan + walker, `br_e.py`). The give
clears FLAG168 but never touches FLAG466. So after the first grant, the
Boss NPC fragment can never offer the board again. **NO respawn.**

### 3.3 First-obtainability caveat (affects §5, not the respawn verdict)

The fragment additionally requires **FLAG400==1 and FLAG126==1** to offer
the board at all. Both preconditions resolve as follows (`br_e.py`,
`br_g.py`, `br_k.py`, `br_m.py`, `br_n.py`, `br_o.py`):

- **FLAG126 = Rubrub learned (word 56, learn flag 126).** Word 56 is
  Rubrub ("Polish", `words.json`: `flag_id_int` 126). Its lesson is the
  standard lesson fragment in 2.14 at `0x0806e104`–`0x0806e15a`:
  `BRFLAG flag126 sense=1 -> skip`, `CALL 0x084aadf7`, `SETVAR var118=56`
  at `0x0806e11a`, `CALL 0x080d01c4` (teach routine — sets FLAG126 natively),
  "You learned [word]!" text `0x0846c67d`. The lesson fragment is walked
  (reachable from a scene-entry root). So FLAG126 is settable in vanilla by
  learning Rubrub in 2.14. (The only op-0x46 FLAG126=1 writer,
  `0x080530c5` in an unreferenced fragment, is *not* needed — see below.)
- **FLAG400: in reachable code, set only by the Spat final fight.**
  Writers (whole-ROM op-0x46 census; zero `=0` writers):
  - `0x080530c9` — inside the fragment at `0x080530c0` (see below).
  - `0x0804d98a` — inside a fragment setting flags 321–326 + FLAG400 then
    `LOAD scene 10` (raw bytes `46 41 00 01 … 46 90 01 01 0e 0a …`).
  - `0x080ca9f8` — **walked**, in the Spat final-fight cutscene
    (SETVAR var209=3 at `0x080ca932` → … → SETVAR var209=4 at `0x080ca9f0`,
    SETVAR var207=5 at `0x080ca9f4`, FLAG400=1 at `0x080ca9f8`).
  - No op-0x23 record stream touches FLAG400 (`br_m.py`: 219 walked op-0x23
    commands scanned; none contains a flag word for 400).
  - The two non-Spat writers sit in fragments with **zero references
    anywhere in the ROM** (exhaustive raw re-scan for CALL/JMP/bare-LE forms
    of `0x080530c0` and `0x0804d972`: 0 occurrences each; neither fragment
    is in the walker's `cmdset`). They are dead code — most plausibly
    leftovers of a disconnected cutscene (the `0x080530c0` fragment sets
    FLAG126=1 *and* FLAG400=1 together, i.e. it was the intended "arm the
    Boss's board" step, and the `0x0804d98a` fragment looks like a
    debug/grant-all leftover). They cannot be relied on in vanilla play.
  - **Consequence:** in vanilla, FLAG400==1 only after defeating Spat
    (VAR209=3/4). The Boss's board in 1/1 is therefore obtainable only
    **post-Spat** (plus Rubrub learned). This does not change the respawn
    verdict (FLAG466 blocks re-grants regardless), but it gates the 1+1+1
    path in §5: the third single give must wait until after Spat.
  - Note for the record: this also confirms the standing memory note
    "Vanilla pre-Spat play cannot set FLAG400" — now with the mechanism
    (the only reachable writer is the final-fight cutscene).

## 4. Writer censuses (whole-ROM op-0x46 raw scan + walker agreement)

Method: raw byte scan for `46 <id u16 LE> <value>`; each hit checked against
the walker's decoded-command set (`cmdset`). All hits below are walked
commands unless marked DATA (unwalked bytes — each such hit was inspected).

### 4.1 var165 (SETVAR `2d a5 00 XX`) — 5 writers, all in 5/33 (§2.2)

`=3 @0x080affbc` (entry chain), `=0 @0x080b07a9`, `=1 @0x080b07b6`,
`=2 @0x080b07c3`, `=3 @0x080b07ec` (sync fragment). No other writer exists.
In particular **nothing resets var165 on room entry/exit** except the entry
chain (which only ever sets it to 3).

### 4.2 The one-shot companion flags — each has exactly one `=1` writer and no `=0` writer

| Flag | `=1` writer | `=0` writers | Set alongside | Cleared by the give? |
|---|---|---|---|---|
| FLAG404 | `0x0808cbb4` (4/5) | 0 | FLAG166 + FLAG475 (Sandy grant) | **No** |
| FLAG371 | `0x080b059a` (5/33) | 0 | FLAG167 + FLAG476 (Boo grant) | **No** |
| FLAG476 | `0x080b059e` (5/33) | 0 | FLAG167 + FLAG371 (Boo grant) | **No** |
| FLAG475 | `0x0808cbbc` (4/5) | 0 | FLAG404 + FLAG166 (Sandy grant) | **No** |
| FLAG466 | `0x08050221` (1/1) | 0 | FLAG168 (Boss's grant) | **No** |
| FLAG362 | `0x080b05e1` (5/33) | 0 | FLAG188 (var165==3 grant) | **No** |

### 4.3 Board flags themselves — complete writer lists

| Flag | `=1` writers | `=0` writers |
|---|---|---|
| FLAG166 (Sandy) | `0x0808cbb8` (4/5), `0x080b05ab` (5/33 var165==1), `0x080b087b` (5/33 re-grant) | `0x08066c0f` (give clear sub), `0x080b07b2` (sync) |
| FLAG167 (Boo) | `0x080b0596` (5/33 var165==0), `0x080b0872` (5/33 re-grant) | `0x08066c20` (give clear sub), `0x080b07a5` (sync) |
| FLAG168 (Boss's) | `0x08050206` (1/1), `0x080b05b8` (5/33 var165==2), `0x080b0884` (5/33 re-grant) | `0x08066c31` (give clear sub), `0x080b07bf` (sync) |

Every `=1` writer other than the three first-grant sites (4/5, 5/33
var165==0/1/2, 1/1) is either the re-grant fragment (gated on var166==2,
§2.5) or the sync fragment's counterpart — none of them can fire with no
board flag held. The give's clear sub is the only `=0` writer outside 5/33.

### 4.4 Other flags checked

- **FLAG188:** `=1` at `0x080b05dd` (var165==3 grant) and `0x080b088d`
  (re-grant); `=0` at `0x080b07e8` (sync). FLAG188 is not in the give
  predicate, so the var165==3 grant cannot feed a give.
- **FLAG126:** op-0x46 `=1` only at `0x080530c5` (dead fragment, §3.3);
  set natively by the Rubrub lesson (`SETVAR var118=56` at `0x0806e11a` →
  teach routine `0x080d01c4`). No op-0x23 stream touches it.
- **FLAG400:** op-0x46 `=1` at `0x080530c9` (dead), `0x0804d98a` (dead),
  `0x080ca9f8` (Spat fight, walked); `=0` none; no op-0x23 stream touches it.
- **Op-0x23 record evaluator:** 219 walked op-0x23 commands scanned; 34
  streams contain flag words (type `0x2000`), but **none** touches flags
  126/400/404/466/371/476/475/362/188 — so the evaluator cannot set or
  clear any one-shot flag in this trace. (Flag-word encoding used:
  type `0x2000` | opcode `0xF` (set) | index; e.g. `0x3ea8` = set flag 168,
  per the flag165 census's op-0x22 note.)

## 5. Overall verdict and the vanilla arithmetic

### 5.1 No respawn — the direct answer

None of the three board pickups respawns after a give. Each site is a
strict one-shot, gated on a companion flag the give never clears
(FLAG404 for Sandy, FLAG466 for Boss's) or on the var165 stage counter
(5/33), which the post-give entry chain parks at 3.

### 5.2 Consequence for a player who gives all 3 boards at once — STUCK AT 5

A 3-board give at var125=3 gives +2 → var125=5 and consumes all three
board flags. No board can be re-obtained, so no second give is possible and
var125=6 (the 2.8 gate requirement) is unreachable for that player without
intervention. This is the task's stated consequence, and it stands.

### 5.3 But var125=6 IS vanilla-reachable — via three single-board gives (1+1+1)

The three pickups are three *separate* one-shots, so the player has exactly
three boards per playthrough — one per site — and the give consumes only
what is held at the time. The give increment is +1 for any give with fewer
than 3 boards, so:

| Give | Boards held | var125 | Notes |
|---|---|---|---|
| 1st | 1 (any single board) | 3 → 4 | +1; consumes that board's flag |
| 2nd | 1 (a different site's board) | 4 → 5 | +1; consumes that board's flag |
| 3rd | 1 (the last site's board) | 5 → 6 | +1; **var125=6 reached** |

Then the 2.8 gate (var125==6 AND FLAG472==1 AND FLAG165==0 — FLAG472 set
by the first give's clear sub, never cleared; FLAG165 cleared by the first
give, never re-set) fires on the next 2.8 entry → var125=7 → back to 2.14,
SEL-7 lesson → FLAG137=1 (Hamtast), var125=8. **No respawn is needed for
this path; it only needs the player to give one board at a time.**
Order of the three single gives is free, with two constraints:
- **At most one board may come from 5/33**, and it must be granted while
  var165==0 — i.e. either before the first give, or after a give *only if*
  5/33 was never granted in before (var166==0, FLAG371==0, so the entry
  chain is skipped). Once 5/33 has granted a board and a give has happened,
  its entry chain parks var165 at 3 and 5/33 can never grant a board again.
- **The Boss's board must come last (or at least post-Spat)**, because 1/1
  requires FLAG400==1, reachable only via the Spat final fight (§3.3), plus
  Rubrub learned (FLAG126==1, 2.14 lesson). The other two boards (Sandy,
  Boo) are obtainable pre-Spat.
- **Any give of 2+ boards breaks the path:** a 2-board give (+1) followed
  by a single give (+1) totals +2 → stuck at 5; a 3-board give (+2) leaves
  no boards → stuck at 5. The +2 "complete set" bonus is a trap in vanilla
  sequencing: it can only be earned on the *first* give, and earning it
  spends all three boards at once.

### 5.4 var125=7 via a give is NOT vanilla-reachable

The live probe "3 boards at var125=5 → 7" used one-shot flag injection.
In vanilla it cannot be reproduced: reaching var125=5 always consumes at
least 2 boards (a 3-board give consumes 3; two single gives consume 2),
leaving at most 1 obtainable board — never 3 simultaneously. The only
vanilla route to var125=7 is the 2.8 gate (from var125=6).

### 5.5 Net AP-logic consequence

- Hamtast (word 67 / FLAG137) **is** vanilla-reachable, but only via the
  1+1+1 give sequence **and** only after Spat is defeated (Boss's board
  gate). It is not reachable pre-Spat through this chain: pre-Spat the
  player can hold at most 2 boards (Sandy + Boo) and caps at var125=5.
- The `hamtast_id167_gating_draft_2026-11-12.md` should therefore gate
  Hamtast on (3 boards obtained one-per-give, or equivalent) **and** on
  Spat defeated (FLAG400 / VAR209), not merely on "3 boards + strap +
  Sunny Peak access". The "give all 3 at once" route must be called out as
  a soft-lock (stuck at var125=5) in the logic/notes — a player who does
  that in vanilla cannot recover without intervention.
- The earlier trace verdict "var125=5/6 unreachable in vanilla" is now
  fully superseded: 5 and 6 are reachable via gives (live-probed), 7 via
  the 2.8 gate; only 7-*via-a-give* is unreachable.

## 6. Live-test recipes

All recipes assume the standard probe setup (speed ≈100%, one-shot read
scripts with fresh filenames, `pos_logger` running; verify every save by md5).
**No recipe below needs the emulator to be modified; all are read/verify
except where a flag is set by one-shot to simulate a post-give state.**

### 6.1 Negative test — Sandy board does not respawn (4/5)

1. Start from QS6 (2.14, var125=4, FLAG472=1) or any state; set by one-shot:
   **FLAG404=1, FLAG166=0, FLAG405=0, VAR133=4** (simulates "board picked,
   then given away"; VAR133≥4 is needed for the `0x0003` blob to load at all).
2. Enter 4/5. Dump the attr map (MAPBASE `0x0201E2D0`): **expect ZERO
   `0x0003` cells** (blob `0x0832ac2c` is loaded). Control: with FLAG404=0
   the same dump shows `0x0003` at (22,7–11) and (18–19,14).
3. (If a `0x0003` tile were present anyway:) stand on it + X → SEL-3 menu →
   item 2 → read FLAG166 afterwards: **expect FLAG166 stays 0** (fragment
   guard `0x0808cbac` skips). Either way the verdict is NO.

### 6.2 Negative test — 5/33 grants FLAG188, not a board, after a give

1. Set by one-shot (simulating a post-give state in which 5/33 granted
   before): **FLAG166=0, FLAG167=0, FLAG168=0, FLAG371=1, FLAG362=0,
   FLAG188=0, var166=1, var165=0**.
2. Enter 5/33. Read var165 fresh on entry: **expect var165==3** (entry
   chain `0x080aff79` fired). Also read var166: expect 0.
3. Stand on the SEL-11 tile `0x000b` at **(12,25)** + X → menu `[1,2,3,4]`
   → item 2 (Hif-hif) → advance text → read flags: **expect FLAG188=1,
   FLAG362=1, FLAG167==0, FLAG166==0, FLAG168==0** (var165==3 branch).
4. Control (pre-give state): same steps with FLAG167=1 held → entry chain
   skips, var165 stays 0, and the SEL-11 grant sets FLAG167 (already 1) —
   confirming the chain only fires when no board flag is held.

### 6.3 Negative test — Boss's board does not respawn (1/1)

1. Set by one-shot: **FLAG466=1, FLAG168=0, FLAG400=1, FLAG126=1**
   (Rubrub learned; post-Spat FLAG400) — i.e. "board picked, then given
   away, preconditions met".
2. Talk to the Boss NPC in 1/1 (fragment `0x0804ff99`, menu SWITCH
   `0x0804f498` targets[0]; **exact NPC/tile not pinned in this static
   pass** — locate the Boss NPC live; its dialogue includes texts
   `0x0846ceb0`/`0x0846cf68`/`0x0846cf7d`).
3. **Expect: no board offer** — the fragment returns at `0x08050139`
   (FLAG466==1) before any menu; FLAG168 stays 0.
4. Control (first-obtainability): same setup with **FLAG466=0** → the
   Yep-P/No-P menu appears, Yep-P grants FLAG168=1 + FLAG466=1. This also
   confirms the 1/1 site works when its preconditions are met.

### 6.4 Positive test — the 1+1+1 path to var125=6 (needs a fresh-ish lineage)

1. Start from a state at var125=3 with **all three boards unpicked**
   (FLAG404=0, FLAG466=0, var165=0, FLAG371=0, FLAG126 learned or not as
   needed). If reusing the probe lineage, clear the relevant flags by
   one-shot instead of replaying (note it as simulated, not vanilla).
2. Obtain **one** board from any single site (e.g. Boo in 5/33: SEL-11
   tile (12,25) + X → item 2). In 2.14, SEL-7 (16,18) → give → read
   var125: **expect 3 → 4**.
3. Obtain a **second** board from a different site (e.g. Sandy in 4/5:
   SEL-3 tile (22,9) + X → item 2; needs VAR133≥4). Give in 2.14 →
   **expect var125 4 → 5**.
4. Obtain the **third** board (Boss's in 1/1 — requires FLAG400==1, i.e.
   post-Spat, and Rubrub learned). Give in 2.14 → **expect var125 5 → 6**.
5. Minecart 2.7 → 2.8 → gate fires → **expect var125==7**; back to 2.14,
   SEL-7 Hamha → **expect FLAG137=1, var125=8** (Hamtast).
6. **Residual assumption to confirm live:** a *single board-only* give
   (FLAG165==0, exactly one board flag) at var125=4 and at var125=5 gives
   +1. The <3 rule was live-probed board-only for 2-board and 3-board
   gives and with-strap for 1-board; the board-only 1-board case is an
   interpolation of the same rule, but it is the load-bearing step of this
   path, so probe it explicitly (steps 2–4 above do exactly that).

## 7. Open items / residual uncertainties (labelled, not guessed)

- **OP35 patch operands in 5/33 not fully decoded.** The entry patch subs
  `0x080b0d87`/`0x080b0da7`/`0x080b0d97` are single `OP35` + `RET`; their
  operands (which blob, which destination) were not decoded, so whether
  any entry patch adds/removes the SEL-11 (`0x000b`) tile by var165/flag
  state is unestablished. It does not affect the verdict: with the tile
  present the handler grants FLAG188 (var165=3); with it absent the player
  cannot even open the menu.
- **SEL-9 reachability in 5/33.** No tile/record produces SEL 9 in the
  live room, but an unexamined OP35 patch variant could in principle
  install one. It does not affect the verdict: the sync fragment consumes
  a held board and cannot create one post-give.
- **1/1 Boss NPC trigger not pinned.** The board fragment's caller chain
  (menu SWITCH `0x0804f498` targets[0] → `0x0804ff99`) is established, but
  the exact NPC entity / stand tile in 1/1 was not decoded in this pass
  (the 1/1 reclist/attr map was not dumped). Recipe §6.3 flags this.
- **Item 34 identity.** The var165==3 grant sets var9=34; the item table
  was not consulted. It is not a board (it sets FLAG188/FLAG362, and
  FLAG188 is not in the give predicate), so its identity does not affect
  the verdict.
- **Single board-only give (+1) at var125=4/5.** Inferred from the <3
  rule; live-probed only with strap (1-board) or with 2/3 boards
  (board-only). Recipe §6.4 step 6 covers it.
- **The dead fragments (`0x080530c0`, `0x0804d972`).** Both are
  unreferenced by every immediate-address mechanism in the ROM (raw scan,
  walker). The residual possibility of a dispatch mechanism the walker
  does not model (e.g. a computed jump) is noted but considered negligible:
  all script branches/CALLs/SWITCH tables in this ROM use absolute u32
  targets, and both fragments' bytes appear nowhere as such a target.

## 8. Probe scripts (all in `~/workspace/hamtaro/`, outputs to stdout)

- `br_a.py` — 5/33 handler `0x080b0570` + branch targets; SETVAR var165
  census; op-0x46 censuses for FLAG371/476/404/475/188/362.
- `br_b.py` / `br_b2.py` / `br_b3.py` — var165 machine region; sync-fragment
  ladder targets; 5/33 entry subroutine `0x080afec5` full listing.
- `br_c.py` — 4/5 SEL-4 handler, board fragment `0x0808cba7`, jar fragment,
  blob-select `0x0808dce7`.
- `br_d.py` — 4/5 room SWITCH; blob-select branches; 1/1 region around
  `0x08050206`.
- `br_e.py` — 4/5 SEL-1/2/3 handlers; FLAG466/126/400 censuses; referrers
  of `0x08050135`.
- `br_f.py` — 1/1 caller region; FLAG126/FLAG400 fragment neighbourhood.
- `br_g.py` — unwalked `0x080530c0` region; walked FLAG400=1 site
  `0x080ca9f8` context.
- `br_h.py` — FLAG166/167/168 writer censuses; 4/5 blob `0x0003`/`0x0004`
  inventories (lz77); referrers of `0x080530c0`; raw bytes at `0x0804d970`.
- `br_i.py` — re-grant region `0x080b083c–0x080b08a0`; referrers of
  `0x080b0840`/`0x080530d7`/`0x080530e1`.
- `br_j.py` — 1/1 SWITCH-table targets (menu at `0x08052b14`).
- `br_k.py` — subroutine `0x0805ec0c`; FLAG126 readers; referrers of the
  flags-321-326 fragment; exhaustive re-scan for `0x080530c0`.
- `br_l.py` — FLAG126 readers' context; op-0x23 encoding + sites in 1/1.
- `br_m.py` — op-0x23 stream scan for flag words (targets
  126/400/404/466/371/476/475/362/188).
- `br_n.py` — SETVAR var118=56 census (Rubrub lesson site).
- `br_o.py` — Rubrub lesson fragment `0x0806e104–0x0806e15a`.
- `br_p.py` — re-grant tail; entry OP35 subs; entry continuation
  `0x080b0ce0`.
- Inline exec checks — 1/1 main-loop SWITCH n=15 (`0x0804efbf`) and the
  menu SWITCH at `0x0804f498`; raw byte dumps at `0x080530b0`,
  `0x080ca9c0`, `0x0804d970`.

## References

- `var125_56_and_28sel7_trace_2026-11-12.md` (§a give/clear decode, live
  probe table; its "unreachable in vanilla" verdict is superseded by §5
  here and by the live probes).
- `flag165_census_2026-11-09.md` (clear sub `0x08066c07`, FLAG165/472
  censuses, 2.8 gate `0x08066c54`, give predicate `@0x08065f95`).
- `boo533_mirror_trace_2026-11-10.md` (§2 SEL table, §3 reclist, §4 live
  map, §6 ent-24 placement; its §9 open item — the var164=4 trigger — is
  partly answered here: the var165 machine is the sync/re-grant pair, but
  SEL 9's own trigger remains unpinned).
- `boo_static_2026-11-05.md` (§5.2 board flow summary; §3.7 mirror
  rematch tiers).
- `couple_flags_census_2026-11-08.md` (FLAG404/475 single-writer entries
  in the 4.5 sweep; FLAG371/476/362 single-writer entries in §5.2).
- `jar3_jar4_triggers_2026-11-08.md` (§2.2 blob-select, §2.3 VAR133 chain).
- `hamtast_id167_gating_draft_2026-11-12.md` (needs updating per §5.5).

---

## RECONCILIATION ADDENDUM — driver run 2026-11-12 ~04:30 EST (main agent)

**The trace's core verdict (NO respawn, §1–§4 mechanisms) STANDS and is
accepted. Its §5 arithmetic does NOT stand — it rests on the buggy give
rule, corrected live this run. Read §5 with the corrections below.**

### The bug (found this run, in the probe scripts the trace took as given)
- The v1/v4/v5 "3-board" set scripts wrote `0xE1` to byte `0x03002184`
  claiming FLAG168 is bit 0 of that byte. **FLAG168 is bit 0 of byte
  `0x03002185`** (flag N → byte `0x03002170 + (N>>3)`). The scripts set
  **FLAG160** instead of FLAG168, and their readback read the same wrong
  byte — self-concealing. Every "3-board" probe was really 2 boards
  (166+167); the "2-board" probe was really 1 board (166 only).
- The evaluator decompile (`v30j_evaluator_decompile_2026-11-12.txt`,
  RecordEvaluator `0x080082f8`) pins the mechanism independently:
  clear-sub word `0x767d` = byte-var 125, opcode **0xB (+=)**, addend 1;
  each clear-sub op 0x23 site is BRFLAG-guarded by its board flag.
  **True rule: var125 += (number of board flags set at the give).**
- **Corrected live probe this run** (`set_3board_fixed_2026-11-12.lua`,
  RMW on both bytes, pre-give readback FLAG166=1 FLAG167=1 FLAG168=1
  FLAG160=0, var125=4; QS6, SEL-7 (16,18)): **3 boards at var125=4 →
  var125=7 (+3)**, all board flags 0 afterwards, FLAG472=1, FLAG723=1.
  The "<3 → +1; all 3 → +2" rule in the trace's Background and §5 is
  **wrong and superseded**.

### Corrected §5 — what actually follows (with NO respawn)
- **§5.2 "STUCK AT 5" is WRONG.** A 3-board give at var125=3 gives **+3
  → var125=6, the 2.8 gate requirement, in ONE give**. The player who
  gives all 3 at once is NOT stuck; that is the optimal play, not a trap.
- **§5.3's 1+1+1 path still works, but it is not the only path.** With
  +=N per give, ANY split of the 3 boards across gives totals +3 →
  var125=6 (1+1+1, 2+1, 3+0, 1+2 — all reach 6). The sequencing
  constraint the trace derived from the +2 rule does not exist.
- **§5.4's conclusion (7-via-give impossible in vanilla) STANDS, but
  for a different reason:** reaching var125=4 requires a give, which
  consumes ≥1 board, so at most 2 boards can be held at var125=4 → a
  give there gives at most +2 → 6. (The trace's stated reason —
  "reaching 5 consumes ≥2 boards" — was derived from the +2 rule and is
  superseded; the conclusion survives re-derivation.)
- **§5.5's net consequence needs restating:** Hamtast IS vanilla-reachable
  (any give split totaling 3 boards → 6 → gate → 7 → lesson), **but
  only post-Spat**, because the Boss's board (FLAG168) requires FLAG400==1
  (§3.3 — only reachable writer is the Spat final fight) + Rubrub
  (FLAG126). The gating draft should therefore gate Hamtast on (3 boards
  + strap + Sunny Peak access **+ Spat defeated**), not on "one board per
  give". The "give all 3 at once = soft-lock" warning in §5.5 is WRONG
  and must NOT be encoded — it is the optimal route.
- **§6.4 step 6 residual assumption is now CONFIRMED:** a board-only
  give (FLAG165==0) at var125=4 with 3 boards gave +3 live this run, and
  the original 1-board probe (FLAG167, var125=3→4, +1) confirms the
  single-board case. The +=N rule holds board-only.
- **§6.1–6.3 negative-test recipes stand as written** (they test the
  one-shot guards, unaffected by the give-rule correction). §6.4's
  positive path still works, but the simpler positive test is now: hold
  all 3 boards at var125=3 → one give → **expect var125=6**.

### What remains open (unchanged by this reconciliation)
- (b) 2.8→world-map return (no SEL-7 tile in 2.8) and (c) 2.14 post-give
  exit (no vanilla exit from 2.14 after the give). These are now the
  binding blockers for the vanilla route: after the give the player is in
  2.14 and must reach 2.7 (minecart), and after the gate they must return
  from 2.8 to 2.14 for the lesson. Follow-up trace spawned by this
  driver run (pending).
