# Fun Land 3/11 → 3/12 exit trace — static-only (2026-11-11)

Static only. No emulator, live state, repo, or ROM touched. Method: hamtools
script walker (`g11_lib.py`: `linear`, `dfs`, `decode`) + LZ77 attr-blob dumps
+ Capstone Thumb disassembly of the input-flag natives. Probe scripts
`f311_a.py` … `f311_i.py` in `~/workspace/hamtaro/`; outputs under
`/tmp/f311_*.out` (ephemeral — this report is the durable record). Base ROM:
`~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3).

Conventions: scene/subscene written `3/11`, `3/12`; `VARnn` = byte var nn
(`0x02003990 + nn`); `FLAGnn` = script flag nn (byte `0x03002170 + (nn>>3)`,
bit `nn&7`); op `0x0d` = RELOAD subscene, `0x0e` = LOAD scene, `0x1e` = CALL,
`0x1d` = SWITCH (1-based: `table[SEL−1]`), `0x24` = MENU, `0x41` = OP41
(selector → VAR96). `VAR96` = `0x020039f0`. Input flags are script flags
6–13, recomputed from held/pressed keys by the natives (see §1).

Live starting state (from the parent agent, NOT re-checked here): Hamtaro in
Fun Land 3/11 free roam (sub=11, pc `0x08079c53`), arrived from 3/9 via pin
(37,20) + hold Right. Live 3/11 map dump (`/tmp/map311_2026-11-11.txt`):
`0xf880` strip row 37 (all cols), `0xf8c0` strip row 46 (all cols),
`0x0008` block rows 28–30 cols 15–23, `0x000a` row 11 cols 2–7 and 31–36,
`0x000c` row 30 cols 6–10. X-pressing SEL-2/3/8/12 tiles all opened the
generic 4-item word menu [Hamha, Hif-hif, Tack-Q, Digdig]. A pin (25,45) +
Down tap parked the pc at `0x084AA5FA` for many seconds (explained in §4).

## Verdicts up front

1. **3/11 → 3/12 exit: FOUND, ungated.** SEL-3 handler `0x08079db1` →
   direction helper `0x084aa5df` → exit stub `0x08079dc5`
   (`CALL 0x0807b363; RELOAD 12`). **Trigger: face the front-encoded
   `0xf8c0` tile (row 46) and HOLD RIGHT.** No var/flag gate on the exit
   (the `flag347` branch in the helper only changes the walk length,
   10 vs 13 steps — see §3). SEL-5's handler `0x08079de0` is the same
   exit via the same helper, but SEL-5 has no tile (NPC-only, unpinned).
2. **The parent's Down attempt failed for a precise reason: the SEL-3
   helper checks flag10 = Right, and Down is flag13.** The helper polls
   every frame; holding the wrong direction just waits (pc parks at the
   `op 0x2b` wait, `0x084aa5fa`). Hold **Right** (`xdotool l`), not Down.
3. **Direction-flag mapping, proven by disassembly (§1): flag10 = Right,
   flag11 = Left, flag12 = Up, flag13 = Down; flag6 = A, flag7 = B,
   flag8 = Select, flag9 = Start.**
4. **Route correction — the earlier "3/9 → 3/12 pin (37,20)+Right" was
   wrong; the real chain is 3/9 → 3/11 → 3/12.** Likewise "3/7 → 3/9 pin
   (25,1)" was compressed: the chain is 3/7 → 3/8 → 3/9 → 3/11 → 3/12
   (§6). 3/8's SEL-3 is a DIRECT RELOAD 9 (no direction check), which is
   why a mere Down TAP worked there but not in 3/11.
5. **3/9 → 3/11 confirmed:** 3/9 blob `0x082f3fec` has SEL-3 as a FEET
   strip `0x0403`, col 37, rows 10–30 (row 12 is a 1-cell SEL-5 island).
   Stand on it + hold Right (flag10) → `0x08077c51` → RELOAD 11.
6. **Static-doc correction:** the 3/11 SWITCH n=12 is at `0x08079c83`,
   NOT `0x08079c52` as `funland_static_2026-11-05.md` §"main loops"
   lists — `0x08079c52` is the PLAYERLOOP head. Same one-word slip for
   3/9: its SWITCH n=8 is at `0x08077909`, not `0x080778e2`.

## 1. Input-flag mapping (definitive)

NATIVE `0x08049859` (held keys), `0x0804988d` (pressed keys),
`0x080498f5` (held+pressed poll) all funnel into the same shape
(disassembled Thumb, entry aligned even):

```
push {lr}
ldr r0, [pc, #0x24]      ; key-state pointer
ldrh r0, [r0]
movs r1, #0               ; 0 = held (0x0804988d uses r1=1, 0x080498c0 r1=2)
bl #0x08009754            ; returns key bits
lsls r0, r0, #0x10 / lsrs r0, r0, #0x10   ; zero-extend u16
ldr r1, [pc, #0x18]       ; flag-word address
strh r0, [r1]             ; store raw
ldr r3, [pc, #0x18]
lsls r0, r0, #6            ; << 6
ldrh r2, [r3]
movs r1, #0x3f / ands r1, r2   ; keep low 6 bits
orrs r0, r1
strh r0, [r3]             ; flag word |= keybits << 6
```

GBA KEYINPUT bits are 0=A, 1=B, 2=Select, 3=Start, 4=Right, 5=Left, 6=Up,
7=Down. Shifted left 6, the flag numbers are key-bit + 6:

| flag | input | flag | input |
|------|-------|------|-------|
| 6 | A | 10 | **Right** |
| 7 | B | 11 | **Left** |
| 8 | Select | 12 | **Up** |
| 9 | Start | 13 | **Down** |

Cross-checks: `c7_funland_entry_trace_2026-11-10.md` §4.1 already had
flag13 = Down and flag11 = Left from the 4/1 SEL-4 handler; the
remaining-lessons trace had 3/14 pin (24,35)+Down → flag13 → RELOAD 16.
All consistent.

## 2. 3/11 main loop and SWITCH n=12

Main loop `0x08079c40`:

```
0x08079c40  CALL 0x0807ab91        ; init: var41=0, var87=60, FLAG686/695/696/697/714=0
0x08079c45  CALL 0x0807abae        ; shared setup: RECORDS, OP35 patches (see §5)
0x08079c4a  BRFLAG flag458 sense=1 -> 0x0807a01b   ; selector-13 award path
0x08079c52  PLAYERLOOP
0x08079c53  OP41 selector->VAR96
0x08079c5b  BR var96==4 -> 0x08079cd0   ; exit-menu handler (see below)
0x08079c65  BR var96==2 -> 0x08079d25   ; word-use variant (CALL 0x080d0fb0, var41=2)
0x08079c6f  BR var96==3 -> 0x08079d02   ; word-use (CALL 0x080d01c4, var41=1)
0x08079c79  BR var96==5 -> 0x08079d02
0x08079c83  SWITCH n=12 targets=[0x08079d6f, 0x08079d96, 0x08079db1, 0x08079dcc,
              0x08079de0, 0x08079df4, 0x08079eb3, 0x08079f13, 0x08079f3a,
              0x08079f9a, 0x08079fc5, 0x08079ff4]
0x08079cb5  NATIVE 0x080499b5        ; walk-on tile sampler
0x08079cbc  SWITCH n=3 targets=[0x08079d02, 0x08079d25, 0x08079d48]
0x08079cca  OP05
0x08079ccb  JMP 0x08079c52
```

VAR96==4 handler `0x08079cd0`: `CALL 0x0806f3b1` (destination menu,
sets VAR96 to the pick), `SEL=VAR96`, `SWITCH n=4` →
`[0x08079cef LOAD scene 3, 0x08079cf1 CALL 0x0804e2fc, 0x08079cfb JMP loop
(cancel), 0x08079d00 LOAD scene 10 (world map)]`. **Trigger for
VAR96==4 is unknown** — Start (flag9) and Select (flag8) map to the
var96==3 / var96==2 handlers respectively in the 3/9 tail poll, so
neither is the VAR96==4 trigger. Not needed for the route; do not spend
live time hunting it.

SWITCH n=12 handlers (only the first command or two shown; all menu
handlers are `OP45; MENU [1,2,3,4]; SWITCH n=4` on the pick unless noted):

| SEL | handler | what it does |
|-----|---------|--------------|
| 1 | `0x08079d6f` | generic 4-item menu |
| 2 | `0x08079d96` | `CALL 0x084aa5a4` (flag11/Left helper); `SWITCH n=2 → [0x08079d48 menu, 0x08079daa exit]` |
| 3 | `0x08079db1` | `CALL 0x084aa5df` (flag10/Right helper); `SWITCH n=2 → [0x08079d48 menu, 0x08079dc5 exit]` |
| 4 | `0x08079dcc` | `CALL 0x084aa5a4`; `SWITCH n=2 → [0x08079f9a (SEL-10 menu), 0x08079daa exit]` |
| 5 | `0x08079de0` | `CALL 0x084aa5df`; `SWITCH n=2 → [0x08079f9a, 0x08079dc5 exit]` |
| 6 | `0x08079df4` | menu; gated `var58>=6 → 0x08079e8c`, `var58>=2 → 0x08079e2f` |
| 7 | `0x08079eb3` | menu; gated `var161>=2 → 0x08079ee4` |
| 8 | `0x08079f13` | generic 4-item menu (live-confirmed: pin (19,29)+X) |
| 9 | `0x08079f3a` | menu; gated `var58>=5 → 0x08079f6b` (NPC-only, no tile) |
| 10 | `0x08079f9a` | 5-item menu `[1,2,3,4,10]` (live tile row 11) |
| 11 | `0x08079fc5` | menu; `BRFLAG flag715==0 → 0x08079ff4` (falls through to SEL-12 handler) |
| 12 | `0x08079ff4` | generic 4-item menu (live-confirmed: pin (7,30)+X) |

Exit stubs (shared by the SEL-2/4 and SEL-3/5 pairs):

```
0x08079daa  CALL 0x0807b363 ; RELOAD 9     (SEL-2 / SEL-4 exit → 3/9)
0x08079dc5  CALL 0x0807b363 ; RELOAD 12    (SEL-3 / SEL-5 exit → 3/12)
```

Tile sources (live dump, §0): SEL-2 = front `0xf880` row 37, all cols;
SEL-3 = front `0xf8c0` row 46, all cols. SEL-4 and SEL-5 have NO tiles —
NPC-only (records at `recl_src=0x080e27d0`, format not fully decoded;
positions unpinned). SEL-1/6/7/9/11 are likewise NPC-only.

## 3. The direction helpers (the core mechanism)

SEL-2/4 helper `0x084aa5a4` (flag11 = Left):

```
0x084aa5a4  NATIVE 0x08049859                      ; flags = held keys
0x084aa5a9  BRFLAG flag11 sense=1 -> 0x084aa5c7    ; Left held → exit branch
0x084aa5b1  NATIVE 0x0804988d                      ; flags = pressed keys
0x084aa5b6  BRFLAG flag6 sense=1 -> 0x084aa5c3     ; A pressed → menu branch
0x084aa5be  OP05
0x084aa5bf  op 0x2b operand 0                       ; wait; selector := 0 (re-poll)
0x084aa5c2  RET?
0x084aa5c3  op 0x2b operand 1                       ; selector := 1 (menu)
0x084aa5c6  RET?
0x084aa5c7  BRFLAG flag347 sense=1 -> 0x084aa5d7
0x084aa5cf  op 0x3b operand 0x030a                  ; walk dir 3 (Left), 10 steps
0x084aa5d2  JMP 0x084aa5da
0x084aa5d7  op 0x3b operand 0x030d                  ; walk dir 3 (Left), 13 steps
0x084aa5da  JMP 0x084aa615                          ; walk sequence (below)
```

SEL-3/5 helper `0x084aa5df` (flag10 = Right) — identical shape:

```
0x084aa5df  NATIVE 0x08049859
0x084aa5e4  BRFLAG flag10 sense=1 -> 0x084aa602    ; Right held → exit branch
0x084aa5ec  NATIVE 0x0804988d
0x084aa5f1  BRFLAG flag6 sense=1 -> 0x084aa5fe     ; A pressed → menu branch
0x084aa5f9  OP05
0x084aa5fa  op 0x2b operand 0                       ; <-- parent's parked pc
0x084aa5fd  RET?
0x084aa5fe  op 0x2b operand 1
0x084aa601  RET?
0x084aa602  BRFLAG flag347 sense=1 -> 0x084aa612
0x084aa60a  op 0x3b operand 0x040a                  ; walk dir 4 (Right), 10 steps
0x084aa60d  JMP 0x084aa615
0x084aa612  op 0x3b operand 0x040d                  ; walk dir 4 (Right), 13 steps
```

Walk sequence (shared), `0x084aa615`:

```
0x084aa615  CALL 0x084aba08
0x084aa61a  BRFLAG flag16 sense=0 -> 0x084aa62c
0x084aa622  CALL 0x084a9fcc
0x084aa627  JMP 0x084aa631
0x084aa62c  CALL 0x084aa014
0x084aa631  op 0x2b operand 2                       ; selector := 2 (exit)
0x084aa634  RET?
```

Then the SEL handler's `SWITCH n=2` reads the selector set by `op 0x2b`:
1 → `table[0]` = menu (`0x08079d48` or `0x08079f9a`); 2 → `table[1]` =
exit stub (`0x08079daa` RELOAD 9 / `0x08079dc5` RELOAD 12); 0 → the
SWITCH falls through to `JMP 0x08079c52` (loop head — re-poll next
frame). `op 0x2b` is a per-frame wait that sets the switch selector
(operand 0/1/2); `op 0x3b` is "walk (dir, steps)" with dir in the high
byte (1=up, 2=down, 3=left, 4=right) — cross-checked against the 4/1
SEL-4 handler (`op 0x3b 0x020a` = walk down 10 steps → RELOAD 2).

**flag347 is NOT a gate.** Both of its branches converge on the same
walk sequence; only the step count differs (10 vs 13). ROM-wide census:
exactly 2 FLAG347 writers, both in scene 5 (Boo Manor):
`0x080a29e7 FLAG347=0`, `0x080a8329 FLAG347=1`. It is never written in
scene 3, so in Fun Land it just carries whatever value it had — and it
does not matter.

## 4. Why the parent's Down attempt stalled (and why A gave the menu)

Sequence in 3/11: pin (25,45) → pin-off (dir stays north) → short Down
tap turns Hamtaro south, facing tile (25,46) = `0xf8c0` → sampler sets
SEL=3 → main loop dispatches to handler `0x08079db1` → `CALL 0x084aa5df`.
The helper polls: flag10 (Right)? Down is held, so no. flag6 (A)? No.
→ `OP05; op 0x2b operand 0` — a per-frame wait — then RET, SWITCH
falls through, loop re-enters the helper. **The pc parks at
`0x084aa5fa` (the wait op) between polls** — exactly what the parent
observed for many seconds. Holding Down can never satisfy a flag10
check, so the helper waits forever; pressing X sets flag6 → menu branch
→ generic menu (`0x08079d48`, pc `0x08079d4f` = its MENU op), exactly as
observed. The 2 s Down hold did nothing because the checked flag was
never set. **Fix: hold Right instead of Down.**

Note the turn itself is safe: the 0.3 s Down tap turned Hamtaro south
(dir=2) without stepping (cell stayed (25,45) — confirmed in the
parent's pos log). Do NOT walk south onto row 46: standing ON the
`0xf8c0` tile gives feet SEL = `0xf8c0 & 0x3f` = 0, and facing south
from row 46 gives tile B = (c,47) = `0xe000` — the trigger is lost.

## 5. 3/11 setup: RECORDS / OP35 / shared entry

Main-loop head CALLs `0x0807ab91` (init) and `0x0807abae` (shared
setup). `0x0807abae` runs: `op 0x17`, var41/flag234/flag458 branches,
`CALL 0x084a9f14`, OP35 patches at `0x0807ac5c` and `0x0807ace8`,
`RECORDS coll=0x0201e2d0 recl_src=0x080e27d0` at `0x0807acf8` (and
again at `0x0807ad12`, gated on flag16). A third OP35 sits at
`0x0807a509`. **No `op 0x07` blob-load in the 3/11 region** — the attr
blob is loaded by shared code outside it, so the ROM blob address for
3/11 was not identified; the parent's live map dump is authoritative
for the tiles. The reclist at `0x080e27d0` is a pointer table
(`0x080e2760, 0x080e2770, 0x080e2780, 0x080e27a0, 0x080e27b0,
0x080e2790, 0x080e27c0`, then record structs) whose field layout was
not decoded far enough to attribute SELs to ent numbers — SEL-9 /
SEL-4 / SEL-5 NPC positions are therefore **unpinned** (see §8).

3/12 entry `0x0807b590` (for the landing): CALLs `0x0807b671`
(var167==0 gate), `0x0807b6ba` (shared setup incl. OP35 patches at
`0x0807b711`/`0x0807b720`), `0x0807bb36` (var40=12 unless already 13),
`0x0807bc09`, `0x0807bce4` (var167 gates); main loop `0x0807b5c0`,
SWITCH n=13 at `0x0807b5e7`. The RELOAD-12 spawn cell was not pinned
— verify arrival via `pos_live.txt` (expect sub=12) and proceed with
the already-proven-live 3/12 → 3/14 leg (pin (36,20) + hold Right;
close any SEL-6 menu with B first).

## 6. Route corrections (3/7 → 3/12 chain)

The earlier notes compressed this chain wrongly. Decoded:

- **3/7 → 3/8:** pin (25,1) in 3/7 (SEL-2 tile `0x0402`) — the
  transition includes an NPC dialogue ("still haven't fou… / is no
  laughi…"); advance it, then 3/8.
- **3/8 → 3/9:** 3/8 main loop `0x08076eb0`, SWITCH n=6 at `0x08076ede`
  (reached when VAR96==0): **SEL=2 → RELOAD 7** (`0x08077091`),
  **SEL=3 → RELOAD 9** (`0x080770a0`) — both DIRECT RELOADs, no
  direction check (walk shape `CALL 0x084aba08; op 0x2; CALL 0x084a9fcc;
  RELOAD`). SEL-3's tile is the front `0xf8c0` row 46; facing it (turn
  south from row 45) fires RELOAD 9 on the turn frame. This is why the
  parent's Down TAP worked in 3/8. (3/8's other SWITCH n=5 at
  `0x08076ec8` is the VAR96 dispatch: 2/3 → word-use, 4 → exit menu.)
- **3/9 → 3/11:** 3/9 blob `0x082f3fec` (48×36, from `op 0x07`
  @`0x08078b03`): SEL-1 (18,16) `0x0401`; SEL-2 row 35 cols 8–30
  `0x0402`; **SEL-3 col 37 rows 10–30 `0x0403`** (row 12 is a 1-cell
  SEL-5 island `0x0405`); SEL-5 (37,12). 3/9 SWITCH n=8 at `0x08077909`:
  SEL=1 → flag12 (Up) → coaster setup (`0x08077bb2`, SETWORDVAR
  var34=128/var35=96/var36=128/var37=120, var225=var226=1);
  **SEL=2 → flag13 (Down) → `0x08077c29` → RELOAD 8**;
  **SEL=3 → flag10 (Right) → `0x08077c51` → RELOAD 11**;
  SEL=5 → flag10 → same `0x08077c51` (RELOAD 11), else flag6 (A) →
  SEL-4 menu. So the parent's pin (37,20) stood ON the SEL-3 feet
  strip and holding Right fired RELOAD 11. ✓
- **3/11 → 3/12:** SEL-3 front tile row 46 + hold Right → RELOAD 12
  (§2–§4).

## 7. Live probe recipe — 3/11 → 3/12

Preconditions: Hamtaro in 3/11 free roam (pc `0x08079c53`, sub=11), no
menu or text box open (if a menu is open, press B first; if the pc is
parked at `0x084aa5fa`, the helper is already polling — just hold Right).

1. Pin `(25,45)` (`echo "25 45" > /tmp/pin_target.txt`), wait for the
   pos log to read `cell=(25,45)`.
2. Focus the game window; pin OFF (`echo "off" > /tmp/pin_target.txt`).
3. Short Down tap (`xdotool keydown k; sleep 0.3; keyup k`) — turns
   Hamtaro south to face tile (25,46) = `0xf8c0`. Verify dir=2 and cell
   still (25,45). **Do not hold Down longer** (would step onto row 46
   and lose the trigger) and **do not press X** (A opens the menu).
4. Hold Right: `xdotool keydown l; sleep 2; keyup l`. Expect pc to
   leave the helper (`0x084aa5df`/`0x084aa5fa`) → walk sequence
   (`0x084aa615`) → stub `0x08079dc5` → RELOAD 12.
5. Verify arrival: `pos_live.txt` should read sub=12 (3/12). If the pc
   is still parked at `0x084aa5fa` after the hold, the Right key did not
   register (check speed OSD / window focus) — re-hold Right for 2 s.
6. Then proceed with the proven 3/12 → 3/14 leg: pin (36,20) + hold
   Right (close any SEL-6 menu with B first).

Fallbacks if the tile route fails: SEL-5's handler is the same RELOAD-12
exit via the same flag10 helper, but its NPC is unpinned — find it via
the pos overlay (it prints NPC/record hits) and X-press it, then hold
Right in the helper. SEL-2 (row 37) + hold Left (flag11) goes BACK to
3/9 — do not use it unless retreating. Any column on row 45 works for
the SEL-3 pin (the `0xf8c0` strip spans all cols); col 25 leaves a
clear eastward walk (10–13 steps) along row 45.

## 8. Open / unresolved (do not block on these)

- 3/11 ROM attr-blob address unidentified (no `op 0x07` in the 3/11
  region; blob loaded by shared code). Live dump is authoritative.
- Reclist `0x080e27d0` record-field layout not decoded: SEL-9 / SEL-4 /
  SEL-5 NPC ent numbers and placed coords unpinned (live pos-overlay
  check if ever needed).
- Exact VAR96 arbitration at the main-loop BRs (why the tile-SEL path
  is not intercepted by `BR var96==3` on an X-press) is unresolved,
  but immaterial: live behavior shows facing a SEL-2/3/4/5 tile enters
  the direction helper, which then arbitrates A (menu) vs direction
  (exit) per frame.
- 3/12 RELOAD-12 spawn cell unpinned — verify via pos log on arrival.
- VAR96==4 exit-menu trigger unknown (not Start/Select); the menu
  itself decodes to LOAD scene 3 / CALL `0x0804e2fc` / cancel / LOAD
  scene 10. Not needed for the route.
- 3/12 SWITCH n=13 per-SEL exits were not individually decoded (DFS
  terminals are polluted by shared menu-item handlers); the 3/12 → 3/14
  leg is already proven live, so no re-trace was done.

## Probes

`f311_a.py` (3/11 + 3/9 SWITCH tables), `f311_b.py` (exit stubs,
helpers), `f311_c.py` (native disassembly — first attempt misaligned;
superseded by `f311_d.py`), `f311_d.py` (aligned Thumb disassembly of
`0x08049859`/`0x0804988d`/`0x080498f5`/`0x080499b5`, helper operands and
branch targets), `f311_e.py` (3/9 exit stubs, RECORDS/OP35 census,
FLAG347 writers), `f311_f.py` (3/9 blob `0x082f3fec`, subscene table
`0x08466c00`, `op 0x2b` operand at `0x084aa631` = 2), `f311_g.py` (3/11
entry `0x0807b4c0` — not a command start; 3/12 entry `0x0807b590`;
reclist hex), `f311_h.py` (3/12 entry subs + SWITCH n=13 RELOAD scan),
`f311_i.py` (3/8 main loop + SWITCH n=5/n=6). All in
`~/workspace/hamtaro/`; outputs in `/tmp/f311_*.out`.
