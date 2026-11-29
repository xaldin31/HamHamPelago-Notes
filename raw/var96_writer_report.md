# var96 writer trace — the [0x03002c40] destination-menu trigger in 2.13

**Date:** 2026-11-05 ~03:40 EST. **Scope:** static only (read-only; emulator, savestates, RAM log, repo untouched).
**Scripts:** `~/workspace/hamtaro/v96_a.py` … `v96_k.py`. **Builds on:** `pocket_to_2_10_report.md` (p210),
`digdig_intercept_report.md` (dig), `shopboy_native_report.md` (sboyn), `sel2_2.13_to_2.14_report.md` (s213),
`sel9_fire_report.md` (sf), `empty_box_2.9_report.md` (eb).

---

## 0. Headline — the task's premise is wrong by one, and the menu is unreachable

**There is no writer of `[0x03002c40]=4` anywhere in the ROM, and the destination menu
requires `[0x03002c40]=4`, not 3.**

- The dig report (and the task brief) assumed the room loop's `0x1d` SWITCH is indexed by
  VAR96 with 0-based indexing, so that VAR96==3 → the menu handler `0x080646b0`.
  **That is wrong.** The `0x1d` handler (`0x080029fc`, disassembled §2) computes
  `target = table[selector − 1]` — **1-based**: selector 1 → first target, selector 0 →
  fall-through. The KB says the same (`kb/event_scripts.md` L334: *"selector 1 chooses
  first; selector zero falls through"*), and the live 2.9 sel-7 behaviour (VAR110=3 → third
  text, loop, NOT the fall-through reload) confirms it.
- Under 1-based indexing, the 2.13 n=5 switch `[loop, 0x08064a6a, 0x08064a46, 0x080646b0, loop]`
  maps: `1 → loop`, `2 → 0x08064a6a`, `3 → 0x08064a46`, **`4 → 0x080646b0` (destination menu)**,
  `5 → loop`.
- The whole-ROM census (§1) finds exactly **three** writers of `[0x03002c40]`, and they write
  only **0** (per-frame clear, every frame), **1, 2, 3** (input handler, on new button presses).
  **No code in the ROM writes 4 to `[0x03002c40]`** — not native, not script (op `0x42` is a
  store-to-pointer op, but no `0x42` in the ROM targets `0x03002c40`; §1.4).
- **Consequence: the 9-item destination menu (`0x08057191`) is dead code in the vanilla ROM.**
  It is reachable only via the room loops' n=5 switch target[3], which requires
  `[0x03002c40]=4`. No button, word, tile, record, menu case, or script in any room produces 4.
  The dig §4 / p210 §2.5 "conditional route" (2.13 → destination menu → 2.14/world map) is
  **invalid and must be discarded**. Do not spend live time pressing Start/Select expecting the
  menu — see §6 for what those buttons actually do in 2.13.

The writer of `[0x03002c40]=3` **does** exist (the input handler, on a new Start or R press),
but 3 routes to the subtype handler `0x08064a46` (sound/effect, loop), not the menu. The
task asked for the writer of `=3`; the answer is in §3, and the reason `=3` does not open the
menu is in §2.

---

## 1. Whole-ROM census of writes to [0x03002c40] (deliverable 1)

### 1.1 Method
Scanned the ROM for the u32 literal `0x03002c40` (191 occurrences), then classified each by
whether it sits inside a walked script command (`hamtools.events.walk`, 98,214 commands) and,
for the remainder, whether a Thumb `ldr` references it as a literal-pool entry (`v96_a.py`,
`v96_b.py`).

| Class | Count | Meaning |
|---|---|---|
| op `0x41` source pointer | 118 | **Reads.** `VAR[n] = bytes from [0x03002c40]` (the room loops' `VAR96 = [0x03002c40]`). Not a write. |
| op `0x28` pointer | 65 | **Reads.** `selector = byte at [0x03002c40]`. Not a write. |
| native literal pool | 7 | The only native code that even loads the address. All in `0x08006200–0x08006898`. |
| false positive | 1 | `0x0839a2a5`, odd-aligned, inside a data blob (disassembly is garbage: `cdp`/`mcr2`/nonsense). Not code. |

### 1.2 The seven native sites — every one disassembled (`v96_c.py`)

| Literal | `ldr` site | Function | Access | Value written |
|---|---|---|---|---|
| `0x08006310` | `0x080062f0` r0 | clear fn `0x080062d8` | `strb r2, [r0]` | **0** (`movs r2, #0` at `0x080062da`) |
| `0x0800636c` | `0x08006346` r0 | per-frame update `0x0800631c` (freeze path) | `strb r3, [r0]` | **0** (`movs r3, #0` at `0x08006320`) |
| `0x08006420` | `0x08006384` r0 | per-frame update `0x0800631c` (normal path) | `strb r5, [r0]` | **0** (r5 = 0 on the normal path; see §1.3) |
| `0x080066ec` | `0x08006668` r0 | player-move `0x08006508` | `ldrb r0, [r0]` | **read only** (if `[0x03000785]==8` and `[0x03002c40]==1`, skip velocity zeroing) |
| `0x0800683c` | `0x0800682c` r1 | input handler `0x080067d4` | `strb r0, [r1]` | **1** (`movs r0, #1` at `0x0800682e`) |
| `0x08006874` | `0x08006868` r0 | input handler `0x080067d4` | `strb r3, [r0]` | **2** (r3 = 2, set at `0x08006814`) |
| `0x08006898` | `0x08006886` r1 | input handler `0x080067d4` | `strb r0, [r1]` | **3** (`movs r0, #3` at `0x08006888`) |

**No other native code in the ROM references `0x03002c40`.** The literal scan is exhaustive
for literal-pool addressing; a store via a computed base+offset (e.g. `0x03002c00 + 0x40`) was
checked by the fact that the per-frame/input code is the only code that touches this cell's
neighbourhood — the neighbouring cells `[0x03002c00]`/`[0x03002c48]` appear only in the
save/load routines (`0x080491d4`, `0x08049242`), which copy the whole block and do not write
`[0x03002c40]` selectively. No ARM-mode literal pool references the address either (the
u32 scan covers ARM pools too).

### 1.3 The per-frame update always writes 0 (`0x0800631c`)
```
r5 = ([0x030021d0] & 4)          ; 0 or 4  (bit 2 = freeze)
if r5 != 0:  freeze path: [0x03002c40] = r3 = 0 ; + [0x03001f98]=0x10, [0x03001f7c]=0, [0x03002164]=0
else:        normal path: [0x03002c40] = r5 = 0 ; + [0x03001f98]=0, [0x03001f7c]=0, [0x03002164]=0, [0x03000785]=0
then: bl 0x080067d4              ; input handler — may set 1/2/3
      bl 0x08006508              ; player-move (reads [0x03002c40])
      bl 0x0800689c              ; selector update
```
So `[0x03002c40]` is **cleared to 0 every frame** and then, in the same frame, the input
handler may set it to 1/2/3 if a button was newly pressed. It is a per-frame "input subtype",
not a persistent state. (This also confirms p210 §2.5b: op `0x41` is a COPY — the room loop
reads the cell each frame; the cell itself is re-written by the per-frame/input code, not by
the script.)

### 1.4 No script op writes [0x03002c40]
- op `0x41` (handler `0x08003978`, disassembled `v96_c.py`): copies count bytes **from** the
  pointer **to** the byte-var array (`0x02003990 + var`). Read only.
- op `0x42` (handler `0x080039e8`, disassembled `v96_h.py`): the reverse — copies from the
  **word**-var array (`0x0201d0b0 + var*2`) **to** the pointer. It **is** a store-to-pointer op.
  But a scan of all walked op `0x42` commands (8 total in the ROM) shows their pointers are
  `0x03001fac`, `0x0201d0cc` (loves), `0x03003db0`, `0x0201d0c2/4/6` (seeds etc.) — **none is
  `0x03002c40`**. The literal census (§1.1) independently rules out an unwalked `0x42` (or
  `0x53` pointer-register) targeting `0x03002c40`, because any such command would contain the
  u32 `0x03002c40` and appear in the 191 occurrences.
- op `0x40` (handler `0x08003900`): a wait/arithmetic op on a byte var. op `0x44` (handler
  `0x080024b4`): entity placement / `bl 0x0800af1c`. Neither writes to a pointer.

### 1.5 The op 0x41 handler confirms the copy semantics (for the record)
`0x08003978` copies `count` bytes from `[0x030005e8+4]` (the source pointer, with the
`<=0xf` pointer-register indirection) to `0x02003990 + var`, then stores 7 to
`[0x03000014]` (operand advance) and 0 to `[0x03000010]` (interpreter state). It never
writes to the source. p210 §2.5b (COPY, not MOVE) is confirmed.

---

## 2. The switch-indexing proof — why the menu needs 4, not 3 (the crux)

### 2.1 The op 0x1d handler, disassembled (`0x080029fc`, `v96_i.py`)
```
0x080029fc: push {r4,r5,r6,r7,lr}
0x080029fe: r2 = r0                        ; operand pointer
0x08002a00: r1 = ldrb [r2]                 ; r1 = count N
0x08002a02: r2 += 1                        ; r2 -> first target
0x08002a04: r0 = [0x03001fac]              ; produced selector
0x08002a06: r3 = ldrh [r0]                 ; r3 = selector
0x08002a08: cmp r3, #0
0x08002a0a: bne 0x08002a28                 ; selector != 0 -> jump path
; selector == 0: fall through, skip 4*N+1 bytes
0x08002a0c: r1 = N<<2; r1 += 1; str r1, [0x03000014]   ; advance = 4*N+1
0x08002a28: r0 = selector; r0 -= 1; r0 <<= 2; r2 += r0
            ; r2 = &table[selector-1]
0x08002a30: copy 4 bytes from [r2] to [0x030005e8]
0x08002a4c: [0x03002c50] = target          ; jump destination
```
**`target = table[selector − 1]`. Selector 1 → first target; selector 0 → fall-through.**
This is unambiguous from the code (`subs r0, #1` before the `lsls #2`).

### 2.2 Corroboration
- KB `kb/event_scripts.md` L334: *"0x1d … u8 N, N absolute targets; **selector 1 chooses
  first; selector zero falls through**"*. L286–289: *"selector k reads entry k, even past N,
  and selector 0 falls through after N entries."*
- Live 2.9 sel-7 (empty-box correction, verified live): handler `0x08060538` is
  `SEL=VAR[110]; SWITCH n=3 -> [0x08060568, 0x0806059c, 0x080605d0]` with fall-through →
  `CALL 0x0804e00e, FLAG 690=0, RELOAD 8`. At VAR110=3 the player gets the third text
  (*"Where are you going? Not that way!"*) and **loops in 2.9** — it does NOT take the
  fall-through reload to 2.8. Under 0-based indexing VAR110=3 would be out of range and
  would fall through to 2.8. So 1-based is confirmed by live behaviour as well as by code.
- The op `0x28` handler (`0x080030a0`, disassembled `v96_j.py`) copies the byte at `[ptr]`
  straight into the selector `[0x03001fac]` with no transformation, so the switch reads
  exactly `[0x03002c40]`.

### 2.3 Consequence for the 2.13 n=5 switch
`0x08064673: SWITCH n=5 -> [0x0806465a, 0x08064a6a, 0x08064a46, 0x080646b0, 0x0806465a]`
(1-based, selector = `[0x03002c40]`):

| `[0x03002c40]` | Target | Effect |
|---|---|---|
| 1 | `0x0806465a` | loop (no-op) |
| 2 | `0x08064a6a` | subtype handler 1 (§4) |
| 3 | `0x08064a46` | subtype handler 2 (§4) |
| **4** | **`0x080646b0`** | **destination menu `0x08057191`** |
| 5 | `0x0806465a` | loop (no-op) |

**Correction to dig §1.5/§4 and p210 §2.5:** the dig labels `[loop, VAR96=1, VAR96=2, VAR96=3,
loop]` are off by one. The correct labels are `[loop, =2, =3, =4(menu), loop]`. The
handlers `0x08064a6a`/`0x08064a46` are the `[0x03002c40]==2` / `==3` handlers, not
`VAR96==1` / `VAR96==2`. The menu is the `==4` handler, and 4 is never produced.

### 2.4 The n=5 census across all rooms (`v96_g.py`)
65 room loops have the `op 0x28 [0x03002c40]` → `SWITCH n=5` pattern. In **every** room that
has a destination-menu handler, it is at **target index 3** (the 4th target): 2.1, 2.2, 2.6,
2.8, 2.9, 2.10, 2.12, 2.13, 2.14, 2.15, 2.23, 2.24. Rooms 1.6, 3.x, 4.x, 5.x, 6.x, 7.2,
10.10 have no menu handler in the switch at all. So the menu is unreachable in **every**
room, not just 2.13 — it needs `[0x03002c40]=4` everywhere, and 4 is never written.
The only 21 callers of `0x08057191` in the whole walk are those n=5 switch targets; there
is **no direct `CALL 0x08057191` from any other script**.

---

## 3. The input handler — the writer of =1, =2, =3 (deliverable 1, continued)

`0x080067d4`, disassembled `v96_c.py`. It is called once per frame from the per-frame update,
**after** `[0x03002c40]` has been cleared to 0.

### 3.1 What r2 is
`r2 = 0x08009754(0x30f, 1)` = `u16 at [0x03000822]` AND `0x30f`.
The keypad updater (`0x08009614`, disassembled in the course of this trace) reads
`REG_KEYINPUT (0x04000130)`, inverts it (pressed=1), and maintains:
- `[0x03000820]` = **held** (currently pressed)
- `[0x03000822]` = **newly pressed (edge, this frame)**
- `[0x03000824]` = newly pressed (copy, key-repeat)
- `[0x03000826]` = newly released

So **r2 = newly-pressed buttons** among the mask `0x30f` = bits 0,1,2,3,8,9 = **A, B, Select,
Start, R, L** (GBA keypad bit order). The input handler is edge-triggered: it responds to a
**new** press, not a held button.

`[0x030021d0]` is a state byte: bit 2 (value 4) = **freeze** (set by the tile-trigger helper
`0x08006f64` when a tile selector fires, cleared each frame by the clear fn / per-frame
update). Bits 0, 1, 3 are set/cleared by the bit-setter `0x08002d04`, whose callers were not
located in this trace (no `BL` to it found by the scan; it may be called via the opcode
dispatch). Their live values during free-roam are **provisional** — see §6.3 for the 1-line
live check. During normal free-roam `[0x030021d0]` is expected to be 0 (only bit 2 is set
transiently on tile triggers).

### 3.2 Exact conditions (traced branch by branch)
```
[0x03000785] = 0                                    ; always first
if ([0x030021d0] & 8) == 0 AND (r2 & 1):           ; A newly pressed, bit3 clear
    [0x03000785] = 8; return                        ; no [0x03002c40] write
if ([0x030021d0] & 2) != 0 AND (r2 & 2):           ; bit1 set AND B newly pressed
    [0x03000785] = 8; [0x03002c40] = 1; return
if ([0x030021d0] & 1) != 0: return                  ; bit0 set blocks the 2/3 paths
if (r2 & 8):                                        ; Start newly pressed
    [0x03000785] = 8; [0x03002c40] = 3; return
if (r2 & 4) OR (r2 & 0x200):                        ; Select OR L newly pressed
    [0x03000785] = 8; [0x03002c40] = 2; return
if (r2 & 0x100):                                    ; R newly pressed
    [0x03000785] = 8; [0x03002c40] = 3; return
return                                              ; nothing pressed: [0x03002c40] stays 0
```
In short (normal free-roam, `[0x030021d0]` bit 0 clear, bit 1 clear):
- **B newly pressed → `[0x03002c40] = 1`** (only if `[0x030021d0]` bit 1 is set; in plain
  free-roam bit 1 is 0, so B normally leaves `[0x03002c40] = 0` and the tile interaction runs).
- **Select or L newly pressed → `[0x03002c40] = 2`**
- **Start or R newly pressed → `[0x03002c40] = 3`**
- **Nothing / A / D-pad → `[0x03002c40] = 0`**

This **vindicates the KB's** `"[0x03002c40] = B:1 / Select:2 / Start:3"` (with L→2, R→3 as
well) and **corrects p210 §2.5c**, which said the input handler writes only 0 or 8 to
`[0x03002c40]`. p210 conflated the two cells: `[0x03000785]` gets 0/8, `[0x03002c40]` gets
1/2/3. (The literals at `0x0800683c`/`0x08006874`/`0x08006898` are the `[0x03002c40]`
addresses used by the `strb` instructions that write 1/2/3 — not "different cells".)

**There is no branch that writes 4.** The three `strb` sites use immediates 1, 2, 3. No
combination of buttons can produce 4.

---

## 4. What the values 1/2/3 actually do in 2.13 (deliverable 2)

The 2.13 room loop (`0x0806465a`):
```
0x0806465a: op 0x05 (yield)
0x0806465b: op 0x21 (wait for interaction)
0x0806465c: op 0x41 VAR[96] = byte at [0x03002c40]
0x08064664: op 0x30 VAR[96]==0 -> 0x08064689 (sel dispatch, n=8)
0x0806466e: op 0x28 selector = byte at [0x03002c40]
0x08064673: op 0x1d SWITCH n=5 -> [loop, 0x08064a6a, 0x08064a46, 0x080646b0, loop]
```
- `=1` → loop (no-op; B is handled by the tile selector / sel dispatch when VAR96==0).
- `=2` → `0x08064a6a` (`v96_f.py`): `FLAG[127]==1` branch, op `0x0b` (sound 212/221),
  `CALL 0x080d0fb0`, `CALL 0x080646ec`, `JUMP loop`. No menu, no reload, no
  `[0x03002c40]` write.
- `=3` → `0x08064a46` (`v96_f.py`): same shape, `CALL 0x080d01c4` instead of `0x080d0fb0`.
  No menu, no reload, no `[0x03002c40]` write.
- The callees (`v96_j.py`): `0x080d0fb0` sets `VAR[105]=0`, `FLAG[490]=0`, calls `0x084aa0a0`,
  sets `FLAG[8]=1`, calls native `0x080349f1` (a "clear pending / interaction" routine).
  `0x080d01c4` checks `VAR[118]` (pending word), calls `0x084aa0a0`, sets `FLAG[8]=1`, calls
  native `0x0803396d`. `0x080646ec` does `FLAG[3]`/`FLAG[127]` checks, op `0x0a` sounds, and
  LZ77/entity work (`0x084a9f14`, op `0x06`/`0x35`). These are **button-press sound/particle
  effects** (the "press Select/Start" feedback). They do not open any menu and do not write
  `[0x03002c40]`.

So pressing Select or Start in 2.13 produces a sound/effect and returns to the loop. It does
not open the destination menu, and it does not change the pocket state.

### The destination menu itself (for the record)
`0x080646b0`: `CALL 0x08057191`, then `SEL=VAR[96]`, `SWITCH n=4 -> [0x080646cf, 0x080646d6,
0x080646e0, 0x080646e5]`.
`0x08057191` (`v96_g.py`): `CALL 0x084a9ee0`, 9-item Ham-Chat menu (`op 0x24 n=9`), then
`SWITCH n=9` (1-based):
- choices 1–6 → `VAR[15] = 1/4/8/10/12/14`, `VAR[96] = 1`
- choice 7 → `VAR[96] = 2`; choice 8 → `VAR[96] = 3`; choice 9 → `VAR[96] = 4`
- cancel (SEL=0) → `VAR[96] = 0`

Post-menu switch (1-based, `SEL=VAR[96]`):
- `VAR96=1` (choices 1–6) → `0x080646cf`: `CALL 0x08044a9f`, `LOAD scene 2` (the 2.0 hub;
  `VAR[15]` is the return point, so choice 6 (`VAR15=14`) reloads to 2.14 via the hub menu)
- `VAR96=2` (choice 7) → `0x080646d6`: `CALL 0x0804e2fc`, loop
- `VAR96=3` (choice 8) → `0x080646e0`: loop
- `VAR96=4` (choice 9) → `0x080646e5`: `CALL 0x08044a9f`, `LOAD scene 10` (world map)

This matches the dig report's description of the menu's *effects* (choice 6 → 2.14 via hub,
choice 9 → world map). The menu routine itself is correctly decoded; it is simply
**unreachable**, because its only entry requires `[0x03002c40]=4`.

---

## 5. Candidates (a)–(f) — all tested (deliverable 3)

**(a) 2.13 sel handlers (sel-1..sel-8).** None calls the destination menu and none writes
`[0x03002c40]`. The sel dispatch (`0x08064689`, n=8) routes to the sel handlers; the menu is
reachable only through the n=5 switch target[3]. The sel handlers' `op 0x22`/`0x23` chains
and their callees contain no `0x42` store to `0x03002c40` (and the literal census rules one
out anywhere in the ROM). **Negative.**

**(b) Word-use natives `0x08049ed0` / `0x08049f54` / `0x08049fbc`.** Disassembled (`v96_h.py`).
`0x08049ed0` (Digdig) writes **only** `VAR[96]` (byte var `0x020039f0`) = **1 or 2**
(`strb r0, [r1]`, `r1 = 0x02003990+0x60`, `r0 ∈ {1,2}`), based on the feet-zone computation.
It never touches `[0x03002c40]`. `0x08049f54`/`0x08049fbc` call `0x08049ed0` and write the
produced selector `[0x03001fac]` = `VAR[96]` or 1/2. None writes `[0x03002c40]`. **Negative.**
(Confirms dig §4.3 on this point.)

**(c) VAR96==1/2 handlers' callees (`0x080d0fb0`, `0x080d01c4`, `0x080646ec`).** Walked
(`v96_j.py`). They set flags/vars and call sound/entity natives; they do not write
`[0x03002c40]` and do not open a menu. See §4. **Negative.**

**(d) Room-transition subroutine `0x0806d884`/`0x0806d88d`.** It is a *script* routine (called
via op `0x1e`); script code can only write `[0x03002c40]` via op `0x42`, and no `0x42`
targets it (§1.4). The literal census shows no native code in that subroutine's range
references `0x03002c40`. **Negative.**

**(e) The 2.8 Digdig path.** The 2.8 return hole is a **direct** world-map load
(`0x0805f21b → LOAD 10 at 0x0805f24b`, p210 §2.4), not a destination-menu route. The 2.8
room loop's n=5 switch has the menu at target[3] too (`0x0805ec43 -> [..., 0x0805ec90, ...]`),
so it also needs `[0x03002c40]=4`, which is unwritable in 2.8 as well. The 2.8 subtype
handlers (`0x0805ecf0`/`0x0805ecd4`, walked `v96_j.py`) do `NATIVE 0x0804cef5`, op `0x0b`,
`CALL 0x080d0fb0`/`0x080d01c4`, `FLAG[234]=1`, `CALL 0x0805f51f` (sound/graphics), `JUMP loop`
— no menu, no `[0x03002c40]` write. **There is no `[0x03002c40]=3` writer in 2.8's context
beyond the same input handler, and the menu needs 4 there too. Negative.**

**(f) Ham-Chat full-word-list menu dispatch.** Word-use routines are script routines that
call a native via op `0x1c` (e.g. Digdig `0x084ae8c1` → `0x08049ed0`); they set `VAR[96]`,
not `[0x03002c40]`. The literal census proves **no** word-use code (script or native)
references `[0x03002c40]` at all — the only native references are the seven in §1.2.
Selecting a word from the full list therefore cannot set `[0x03002c40]`. **Negative.**
(The full-list dispatch itself was not separately decoded, but the census makes the
conclusion independent of it: there is no code path from any word to a `[0x03002c40]` write.)

---

## 6. What the parent's 2.8 "destination menu" observation was

The summary records a live finding that "in 2.8, the destination menu DOES open after Digdig".
That cannot have been the 9-item destination menu (`0x08057191`):
- The 2.8 sel-7 handler opens a **4-item** word menu (`op 0x24 n=4` at `0x0805ed11`), whose
  case 4 is Digdig → direct `LOAD 10` (world map). That 4-item menu is the most likely thing
  observed (and it is the menu that actually leads to the world map from 2.8).
- Pressing Start/Select in 2.8 runs the subtype handlers (§5e), which play a sound/effect
  and loop — they open no menu.
- The 9-item menu is unreachable in 2.8 for the same reason as in 2.13 (`[0x03002c40]=4`
  unwritable).

**Correction:** the 2.8 observation should be re-labelled as the 4-item sel-7 word menu, not
the 9-item destination menu. The p210 correction (2.8 return hole = direct `LOAD 10`) stands.

---

## 7. Live prescription (deliverable 5) — DEFINITIVE

**The 9-item destination menu cannot be opened in 2.13 from the current state, and it cannot
be opened in any room in the vanilla ROM. Do not attempt it.**

- Pressing **Start** (or R) in 2.13 sets `[0x03002c40]=3` for one frame, which runs the
  `0x08064a46` subtype handler (sound/effect, loop). It does **not** open the menu.
- Pressing **Select** (or L) sets `[0x03002c40]=2` → `0x08064a6a` handler (sound/effect, loop).
- Pressing **B** leaves `[0x03002c40]=0` in plain free-roam (the B path needs
  `[0x030021d0]` bit 1 set) and the room loop takes the tile-sel dispatch as normal.
- There is no button, word, tile, or menu case that produces `[0x03002c40]=4`.

**What must change first:** nothing the player can do in-game opens this menu. The escape
must come from a different mechanism (§8). If a future live test is ever run to confirm
this, the cheapest check is: in 2.13, press Start once and watch the RAM log — expect
`[0x03002c40]` to read 3 for one frame and `VAR[96]` to read 3, with no menu appearing and
the scene staying 2/13. (That check is optional; the static proof — handler code + KB +
census — is already decisive. Do not spend live time on it unless a live confirmation is
wanted for the record.)

---

## 8. Next-best pocket-escape candidates, in priority order (deliverable 4)

The pocket (2.12/2.13/2.9, VAR110==3) is still closed. With the destination menu eliminated,
the candidates are:

### 1. FLAG127 native writer — HIGHEST VALUE, unblocks sel-2 directly
`FLAG[127]==1` skips the shop boy's placement in 2.13 (p210 §4), which would open the sel-2
north path to 2.14. FLAG127 has **zero script writes** in the ROM; its writer is native and
unknown, and it is 0 live. **Next trace:** find the native writer of flag 127 (byte
`0x0300217f`, mask `0x80`). Method: census of writes to `0x0300217f` / the flag array
(`0x03002170`), same literal-pool technique as §1; then trace the writer's trigger (which
game event / native routine sets it). **Caveat:** FLAG127 alone opens 2.14 → Liber-T, but it
does not by itself deliver the brother to 2.10 — after Liber-T the player would still need
a pocket → 2.10 exit with VAR110==3 (see candidate 2). Still the highest-value trace because
it is the only no-ROM-fix route out of the pocket at all.

### 2. 2.9 sel-14 Oilcan trigger + sel-9 1-byte fix — THE ONLY KNOWN ROUTE THAT DELIVERS THE BROTHER TO 2.10
- The Oilcan is sold in 2.9 (sel-14 shop handler `0x0805f93a`, 5 seeds, flag 159, no VAR110
  check), but its **trigger tile is unpinned** (neither decoded 2.9 attr map contains a
  sel-14 tile; 2.9's record table has exactly two records, both ent 27 sel 2). **Next trace:**
  decode the `0x14` map-ID→blob table (`0x084b9924` / loader `0x08001c38`) and find the
  2.9 var416 map variant that contains a sel-14 tile, or find the sel-14 record.
- The Oilcan lets the player ride the 2.13 cart → 2.16 → 2.8 (RELOAD 8) → world map (Digdig
  return hole, direct `LOAD 10`). But getting the Oilcan strands the player in 2.9 unless
  the **sel-9 1-byte fix is applied** (open decision (a): ROM `0x080606a4`, CALL target
  `0x0806d884` → `0x0806d88d`, file offset `0x606a5` byte `0x84` → `0x8d`; sf report). With
  the fix, 2.9 → 2.12 works, then 2.12 → 2.13, then the cart. `VAR[110]` is a byte var with
  only four script writes in the ROM (`0x08057400`=2, `0x080621a4`=0 reunion, `0x08063aa1`=1,
  `0x080640c6`=3), so it **should persist** through the cart ride, 2.16, 2.8, the world map,
  and the hub — delivering the brother (VAR110==3) to 2.10 for the reunion. (Persistence
  through the cart/world-map/hub transitions is **provisional** — verify live once the route
  is attempted.)
- **This route needs a user decision (the sel-9 fix) and the sel-14 trigger.** It is the only
  traced route that both exits the pocket *and* keeps VAR110==3 into 2.10.

### 3. Reorder (pre-brother VAR110==0 state → Liber-T) — Liber-T only, reunion still blocked
Reload a pre-brother state (`sunny2-9-var416-2` / `sunny2-9-east` / `sunny2-9-cave` / 2.8
equivalents), go 2.9 sel-7 (VAR110==0) → 2.8 → return hole → world map → Sunny → 2.0 hub
choice 6 → RELOAD 14 → 2.14 → Liber-T chain (s213). This reaches Liber-T, but picking up
the brother afterwards puts the player back in the same pocket with the same missing exit
to 2.10 (p210 §5.3). **Do not attempt until candidates 1–2 are resolved**, for the reason
p210 gives. It is a Liber-T route, not a reunion route.

### Not candidates (closed)
- Destination menu (`[0x03002c40]=4`) — **proven unreachable** (this report).
- 2.9 sel-8 → 2.10 (var416=7) — **circular** (p210 §1).
- Digdig in 2.12/2.13 — **no mechanism at any VAR110** (dig).
- Sel-2 north path — **impassable** (boy beh-2 rect, sboyn); only FLAG127 lifts it.
- Farming seeds for the Rock — **useless** (sboy/sboyn).

---

## 9. Corrections to prior reports (fold into notes)

1. **dig §1.5/§4, p210 §2.5, and the task brief — switch indexing.** The room-loop n=5
   switch is **1-based** (handler code `0x080029fc`, KB L334, live 2.9 sel-7). The dig labels
   `[loop, VAR96=1, VAR96=2, VAR96=3(menu), loop]` are off by one; correct is
   `[loop, =2, =3, =4(menu), loop]`. The destination menu needs `[0x03002c40]=4`, not 3.
2. **p210 §2.5c — input handler.** The input handler `0x080067d4` **does** write 1, 2, 3 to
   `[0x03002c40]` (at `0x0800682e`, `0x0800686a`, `0x08006888`). It does not write "0 or 8"
   to that cell; 0/8 go to `[0x03000785]`. The KB's `"B:1 / Select:2 / Start:3"` is **correct**
   (with L→2, R→3). p210's correction of the KB was wrong.
3. **p210 §2.5a / dig §4.1 — "VAR96==3 destination menu".** There is no `VAR96==3` → menu
   path. `VAR96==3` (i.e. `[0x03002c40]==3`, Start/R) → `0x08064a46` (sound/effect, loop).
4. **Parent's 2.8 "destination menu" live finding.** Re-label as the 4-item sel-7 word menu
   (§6). The 9-item menu was not observed in 2.8.
5. **p210 §5.3 "leading candidate".** The `[0x03002c40]=3` writer is found (input handler,
   Start/R), but it does not open the menu. The leading candidates are now FLAG127 (§8.1)
   and the sel-14 Oilcan trigger + sel-9 fix (§8.2).
6. **Op `0x41` is a COPY** (p210 §2.5b) — confirmed by the handler disassembly (§1.5).
   `[0x03002c40]` persists across frames only in the sense that the per-frame/input code
   re-writes it each frame; the script never writes it.

## 10. Open items / provisional labels

- `[0x030021d0]` bits 0 and 1 (gating the B path and the Select/Start paths): set/cleared by
  `0x08002d04`; its callers were not located in this trace. Live values during free-roam are
  **provisional** (expected 0). One-line live check if ever needed: read `[0x030021d0]` in
  2.13 during free-roam; expect `0x00` (or `0x04` transiently on a tile trigger).
- `VAR[110]` persistence through the cart ride / world map / hub (candidate 2): **provisional**,
  verify live when the route is attempted.
- Whether the key word `[0x03000822]` is "newly pressed": **confirmed** by the keypad updater
  disassembly (`0x08009614`: `[0x03000822] = pressed & (pressed ^ prev_held)`).
- The `0x0839a2a5` literal occurrence is a false positive in data (disassembly is garbage).
- The 2.13 sel-1/sel-2 handlers' `op 0x22`/`0x23` chains were not fully walked to their
  RELOADs in this trace (not needed: the sel handlers cannot write `[0x03002c40]`, per §1.4).

## 11. Scripts

| Script | What it does |
|---|---|
| `v96_a.py` | Census: 191 u32 `0x03002c40` occurrences → 118 op `0x41` reads, 73 non-script |
| `v96_b.py` | Classifies the 73: 65 inside op `0x28` commands, 8 outside (7 native literals + 1 false positive); finds the referencing `ldr` for each |
| `v96_c.py` | Disassembles the 7 native sites (clear fn, per-frame update, player-move, input handler) + op `0x41` handler |
| `v96_d.py` | Disassembles `0x08009754` (r2 = key word & mask); census of literal `0x030021d0` (13) |
| `v96_e.py` | Disassembles the `[0x030021d0]` bit-setter region + save/load uses; walks the 2.13 room loop verbatim |
| `v96_f.py` | Walks handlers `0x08064a6a`/`0x08064a46`, sel-1/sel-2 handlers, the 2.8 room loop; disassembles the clear fn head (r2=0) |
| `v96_g.py` | Census of all 65 room-loop n=5 switches (menu always at target index 3); walks the destination menu routine `0x08057191` |
| `v96_h.py` | Disassembles op `0x42` (store-to-pointer), op `0x40`, op `0x44`; scans walked op `0x42` for pointer `0x03002c40` (0 found); disassembles Digdig natives `0x08049ed0`/`0x08049f54`/`0x08049fbc` |
| `v96_i.py` | Disassembles the op `0x1d` SWITCH handler `0x080029fc` (the indexing proof); census of literal `0x03000820` (11) |
| `v96_j.py` | All direct `CALL 0x08057191` sites (21, all n=5 switch targets); op `0x28` handler; 2.8 subtype handlers; 2.13 callees `0x080d0fb0`/`0x080d01c4`/`0x080646ec`; keypad updater region |
| `v96_k.py` | `BL` callers of `0x08002d04` (none found by scan); `[0x030021d0]` uses at `0x08006f74`/`0x0802a694`; false-positive `0x0839a2a5` disassembly; 2.8 callee `0x0805f51f` |
| (inline) | Keypad updater `0x08009614` disassembly (key array layout) — run via `python3 -c` during the trace; the layout is recorded in §3.1 |
