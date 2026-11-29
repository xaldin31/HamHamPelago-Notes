# World-map cursor table builder and D-pad → VAR108 path

Date: 2026-11-07. Static only. No emulator, no live state, no repo changes.
Probes: `wct_a.py` … `wct_w.py` in `~/workspace/hamtaro/`.
Base ROM: `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`
(HAMUTARO3; local testing only).

This trace resolves the ONE unresolved piece left from the FLAG390
re-scope (`cursor7_gate_2026-11-07.md` §3.4 / §8.1): the runtime IWRAM
table at `0x03000820` and the D-pad → VAR108 path. It uses methods the
c7 trace did not: computed-address store search, BL-caller censuses of
the helper family and the input native, the world-map 10/3 entry code,
and a content search for the transition tables.

## Verdict (read this first)

**FLAG390 does NOT gate the world-map D-pad cursor. Area flag 70 does.**
Three findings, each traced to code:

1. **The `0x03000820` "table" is the runtime INPUT STATE, not a
   flag-derived cursor-availability table.** It is built every frame by
   the input poller `0x08009614` from the raw hardware KEYINPUT register
   (`0x04000130`). No flag, no byte/word var, and no area data feeds it.
   The c7 §8.1 hypothesis — that the table is built from the pending
   flags 386–390 (i.e. FLAG390 for Spat Tower) — is **REFUTED**. The c7
   claim that "no ROM writer of `0x03000820` was found via literal scan"
   is superseded: the writer is the poller, whose literal-pool entry at
   `0x08009674` was in c7's own ref list but whose function
   (`0x08009614`) was never disassembled.
2. **The D-pad → VAR108 path is the cursor-move native `0x08032a74`
   (NATIVE `0x08032a75`), called from exactly one script site:
   `0x080d0093`, the D-pad branch of the world-map 10/3 loop.** It moves
   VAR108 through a ROM transition table selected by the COUNT of area
   flags 64–70 set, and then vets the destination with an area-flag
   test. The transition tables were found in ROM (pointer table
   `0x086cb250`; tables at `0x084a76d8`–`0x084a7798`). The full table
   (all 7 areas unlocked) contains exactly three transitions into
   cursor 7: **4-Up → 7, 6-Left → 7, 6-Up → 7**.
3. **The destination gate is `FLAG(next_cursor + 63)`** — tested at
   `0x08032b02` via the flag-test helper `0x08001458`. For cursor 7
   that is **FLAG70 (area flag 70)**, not FLAG390. The sole `BRFLAG
   flag390` site ROM-wide is the pending-flag ladder at `0x08051ad3`;
   no code on the cursor path reads FLAG390. FLAG390's only role is as
   the *input* to the promotion routine (`0x08032b3c`), which converts
   it into area flag 70.

**Consequences for the live verdict.** The 2026-11-06 live conclusion —
"area flag 70 = 1 alone is insufficient; no cursor 7 until FLAG390 =
1" — is **OVERTURNED as a statement about the gate value**. What the
code shows for that session: all of flags 64–70 were set (`b70=0xff`
in the flag390_watch read), so the full table (A5) was selected and
the FLAG70 destination test would pass. The session's failure to find
cursor 7 is explained by an incomplete D-pad search, not by a FLAG390
check: of the three 7-transitions in A5 (4-Up, 6-Left, 6-Up) the
session tried only 6-Up — and the cursor icon *did* move to the
top-left castle (Spat Tower) on that press. The follow-up A-press
loading 6/1 is inconsistent with the traced mechanism if VAR108 was 7
at press time and is most plausibly an input-sequencing artifact (see
§7); it needs one clean live re-test, not a new static trace. Note
also that the "FLAG390 = 1 required" half of the live verdict was
never a live observation at all — no live test ever set FLAG390 = 1
(the injection test was never run); it was an inference, and the code
refutes it.

**Can cursor 7 open without FLAG390?** Via the D-pad: **YES** — if area
flag 70 = 1 and all seven area flags are set (table A5 selected), D-pad
4-Up, 6-Left, or 6-Up moves VAR108 to 7, and A loads scene 7. FLAG390
is irrelevant to the cursor. (FLAG390 still has no known set mechanism
in normal play — see `flag390_how_set_2026-11-07.md` — but that no
longer blocks Spat Tower entry, because the cursor never reads it.
What blocks entry in practice is area flag 70, which the promotion
routine sets from pending flag 390 — so the FLAG390 set-mechanism
question remains open for *natural* unlock, but injection of area
flag 70 alone, with the other area flags set, is sufficient for the
cursor.)

---

## 1. The `0x03000820` table: runtime input state, built by poller `0x08009614`

### 1.1 The poller (the "builder" c7 could not find)

Function `0x08009614` (`push {r4, r5, lr}`), sole BL caller `0x0800022c`
(the engine main loop — see §1.3). Full disassembly in `wct_e.py`:

```
0x08009614: push {r4, r5, lr}
0x08009616: ldr r0, [pc] = 0x04000130        ; KEYINPUT (active-low)
0x08009618: ldrh r1, [r0]                     ; r1 = raw KEYINPUT
0x0800961a: ldr r2, [pc] = 0x3ff
0x0800961c: adds r0, r2, #0
0x0800961e: adds r5, r0, #0                   ; r5 = 0x3ff
0x08009620: bics r5, r1                       ; r5 = pressed keys (active-high)
0x08009622: ldr r2, [pc] = 0x03000820         ; table base
0x08009624: ldr r4, [pc] = 0x03000838         ; prev-pressed cell
0x08009626: ldrh r3, [r4]                     ; r3 = prev pressed
0x08009628: adds r0, r5, #0
0x0800962a: eors r0, r3                       ; r0 = pressed ^ prev (changed)
0x0800962c: adds r1, r5, #0
0x0800962e: ands r1, r0                       ; r1 = pressed & changed = newly pressed
0x08009630: strh r1, [r2, #2]                 ; table[1] = newly pressed (edge)
0x08009632: strh r1, [r2, #4]                 ; table[2] = newly pressed (repeat base)
0x08009634: ands r0, r3                       ; r0 = changed & prev = newly released
0x08009636: strh r0, [r2, #6]                 ; table[3] = newly released
0x08009638: strh r5, [r2]                     ; table[0] = currently pressed
0x0800963a: cmp r1, #0
0x0800963c: beq 0x08009646
0x0800963e: cmp r1, r5
0x08009640: bne 0x08009646
0x08009642: ldrh r0, [r2, #0xc]               ; if edge == all pressed:
0x08009644: strh r0, [r2, #0x10]              ;   countdown = table[6] (repeat delay)
0x08009646: ldrh r0, [r2, #0x10]              ; countdown--
0x08009648: subs r0, #1
0x0800964a: strh r0, [r2, #0x10]
0x0800964c: lsls r0, r0, #0x10
0x0800964e: cmp r0, #0
0x08009650: bne 0x08009658
0x08009652: strh r5, [r2, #4]                 ; countdown hit 0: table[2] = held (KEY REPEAT)
0x08009654: ldrh r0, [r2, #0xe]
0x08009656: strh r0, [r2, #0x10]              ;   countdown = table[7] (repeat interval)
0x08009658: ldrh r0, [r4]                     ; if pressed unchanged:
0x0800965a: cmp r5, r0
0x0800965c: bne 0x0800967c
0x0800965e: ldrh r1, [r2, #0x12]              ;   hold counter++
0x08009660: mvns r0, r1
0x08009662: lsls r0, r0, #0x10
0x08009664: cmp r0, #0
0x08009666: beq 0x0800967c
0x08009668: adds r0, r1, #1
0x0800966a: b 0x0800967e
0x0800967c: movs r0, #0                       ; else hold counter = 0
0x0800967e: strh r0, [r2, #0x12]              ; [0x03000832] = hold counter
0x08009680: strh r5, [r4]                     ; [0x03000838] = pressed (save as prev)
0x08009682: movs r0, #0xf0
0x08009684: ands r0, r5                       ; D-pad bits
0x08009686: lsrs r5, r0, #4                   ; D-pad nibble (1..15)
0x08009688: cmp r5, #0
0x0800968a: beq 0x0800969e
0x0800968c: ldr r0, [pc] = 0x08469cb4         ; ROM table B (high bytes)
0x0800968e: adds r0, r5, r0
0x08009690: ldrb r1, [r0]
0x08009692: lsls r1, r1, #8
0x08009694: ldr r0, [pc] = 0x08469ca4         ; ROM table A (low bytes)
0x08009696: adds r0, r5, r0
0x08009698: ldrb r0, [r0]
0x0800969a: orrs r0, r1
0x0800969c: strh r0, [r2, #8]                 ; table[4] = D-pad direction value
0x0800969e: pop {r4, r5}
0x080096a0: pop {r0}
0x080096a2: bx r0
```

Table layout (`0x03000820`, all u16 unless noted):

| Offset | Contents | Set by |
|---|---|---|
| `+0x00` | currently pressed keys (`KEYINPUT ^ 0x3ff`) | poller, every frame |
| `+0x02` | newly pressed (edge) | poller |
| `+0x04` | newly pressed, re-asserted on key-repeat | poller |
| `+0x06` | newly released | poller |
| `+0x08` | D-pad direction value (see §1.2) | poller, only when a D-pad bit is held |
| `+0x0c` | key-repeat initial delay | setters `0x080096ac` / `0x080096c8` (r0) |
| `+0x0e` | key-repeat interval | setters (r1) |
| `+0x10` | repeat countdown | poller |
| `+0x12` | hold counter (frames keys unchanged) | poller |
| `+0x18` (`0x03000838`) | previous frame's pressed keys | poller |

No flag, byte var, or word var is read anywhere in this function.
The only ROM tables it consults are the fixed D-pad nibble tables
(§1.2). **The c7 §8.1 hypothesis is refuted: the table is not built
from pending flags 386–390, and FLAG390 cannot gate the D-pad through
it.**

Why c7 missed the writer: the literal-pool entry at `0x08009674`
(`0x03000820`) belongs to this poller, not to a reader helper. c7's
literal scan listed all 11 refs (including `0x08009674`) but the
function at `0x08009614` was never disassembled — the "helper family"
label covered it without examining it. (The other 10 refs are genuine
reader literals in helpers `0x080096dc` / `0x08009754`, plus the
coincidental data ref at `0x083e21ab`, §6.)

### 1.2 D-pad direction value (table `+8`)

ROM tables indexed by the D-pad nibble (`(pressed & 0xf0) >> 4`;
nibble bit 0 = Right, 1 = Left, 2 = Up, 3 = Down):

- `0x08469ca4` (low bytes):  `[0,4,3,0, 1,4,3,0, 2,4,3,0, 0,0,0,0]`
- `0x08469cb4` (high bytes): `[0,3,7,0, 1,2,8,0, 5,4,6,0, 0,0,0,0]`

Combined `u16 = (high << 8) | low`: Right `0x0304`, Left `0x0703`,
Up `0x0101`, Down `0x0502`; diagonals e.g. R+U `0x0204`, L+D
`0x0603`. This is a generic 2-D direction encoding (two bytes, read
separately by the byte-reader helper `0x080096dc`: low byte at `+8`,
high byte at `+8` shifted) used by movement code. It is a fixed ROM
mapping — it does not depend on area flags.

### 1.3 Engine startup / main loop (input-init context)

Main loop (from `0x08000224`, `wct_i.py`):

```
0x08000204: bl 0x080097ac      ; DMA setup (DMA3; see below)
0x08000208: bl 0x080095f8      ; INPUT INIT (see below)
0x0800020c: ... engine inits ...
0x08000222: ldr r5, [pc] = 0x03001f4c
0x08000224: bl 0x080e5620
0x08000228: movs r0, #0
0x0800022a: str r0, [r5]
0x0800022c: bl 0x08009614      ; <-- input poller, ONCE PER FRAME
0x08000230: ... per-frame engine work (0x08000984, 0x0800f7b4, ...) ...
0x08000254: movs r4, #1
0x08000256: str r4, [r5]
0x08000258: movs r0, #4
0x0800025a: bl 0x08001458      ; FLAG4 test (main-loop exit/quit check)
0x0800025e: cmp r0, #0
0x08000260: beq 0x08000224     ; loop
```

Input init `0x080095f8` (`push {lr}`; BL callers `0x08000208`,
`0x080088fc`, `0x08008b66`):

```
0x080095fa: movs r0, #0x5a     ; repeat delay 90 frames
0x080095fc: movs r1, #4        ; repeat interval 4 frames
0x080095fe: movs r2, #0
0x08009600: movs r3, #0
0x08009602: bl 0x080096ac      ; setter(0x5a, 4, 0, 0)
0x08009606: ldr r1, [pc] = 0x03000838
0x08009608: movs r0, #0
0x0800960a: strh r0, [r1]      ; prev-pressed = 0
```

The setters (the only other writers of the `0x03000820` struct):

- `0x080096ac(r0, r1, r2, r3)`: `[0x0300082c]=r0`, `[0x0300082e]=r1`,
  `[0x03000830]=0`, `[0x03000832]=0`, byte `[0x03000834]=r2`, byte
  `[0x03000835]=r3`. BL callers: `0x08009602` (init, 0x5a/4) and
  `0x08011ad2` (0x1e/4 — a second input-config site in engine code
  around `0x08011abc`, which first clears `[0x030036f4]` and sets
  `[0x03003ac4]=1`).
- `0x080096c8(r0, r1)`: `[0x0300082c]=r0`, `[0x0300082e]=r1`,
  `[0x03000830]=0`. BL callers: `0x080087f8` (0x1e/8 — at the end of a
  large sprite/VRAM setup function) and `0x08031546` (0x10/8).

Note the setters write at base `+0x0c` (`0x0300082c`), i.e. the
repeat-config half of the same struct — there is no second instance;
`0x03000820` and `0x0300082c` are one 0x18-byte input-state struct.
(The "two instances" reading in early probing was wrong; the readers
use `+0x00..+0x08`, the setters use `+0x0c..+0x15`, the poller uses
the whole struct.)

### 1.4 The reader helpers and their callers

- `0x08009754(mask, index)` returns `table[index] & mask` (u16
  `table[index]` at `0x03000820 + 2*index`, indices 0–3). **33 BL
  callers** (corrected census, `wct_q.py`): the input native
  (`0x08049900`, `0x08049912`), the cursor-move native (`0x08032a7a`),
  the bit-scan natives (`0x0804999e`, `0x080499c2`, `0x080499e6`,
  `0x08049a0c`, `0x08049a1c`), menu/engine code (`0x080015f4`,
  `0x08004558`, `0x080045be`, `0x0800640a`, `0x0800653c`,
  `0x08006566`, `0x080067da`, `0x08008874`, `0x08008880`,
  `0x0800e4a2`, `0x08011d68`, `0x08012068`, `0x08012552`,
  `0x08019384`, `0x080228f6`, `0x0802298c`, `0x08022a22`,
  `0x08022ab2`, `0x08031228`, `0x0803a07c`, `0x08049860`,
  `0x08049894`, `0x080498c8`, `0x0804a5f0`, `0x0804a768`).
  It is a generic "masked input bit test" (e.g. `0x08004558`:
  `helper(3, 1)` → stored to `[0x03001fa0]`; `0x080067da`:
  `helper(0x30f, 1)`; `0x08008880`: `helper(0xf0, 2)` — index 2,
  the key-repeat entry, is used). Indices 0, 1, 2 are all used by
  callers; index 3 is used only by the helper's own dispatch.
- `0x080096dc(mask, index)` is the byte variant: it checks
  `(table[index] & 0xf0) != 0`, then returns the low byte of the
  D-pad direction value (`table[4]`) — or the high byte if its first
  argument is 1. **Zero BL callers, zero NATIVE call sites, zero u32
  refs** (corrected census). Unreachable by every static method tried;
  most likely dead code. It does not affect the verdict.

### 1.5 The input native `0x080498f5` (code at even `0x080498f4`)

Re-verified (`wct_e.py` / `c7_e.py`); sole direct BL caller
`0x0802dcc6` (a "wait for keypress" native that then reads word var 0
bits 1/2), plus 102 NATIVE script call sites including the world-map
loop at `0x080cfe34`:

```
ldr r5, [pc] = 0x03001f54     ; input-state mirror (u16; written by engine code)
ldrh r1, [r5]
movs r0, #0xf0; ands r0, r1   ; D-pad bits
movs r1, #0; bl 0x08009754    ; table[0] & D-pad = HELD D-pad bits
... lsls/lsrs (zero-extend) -> r4
ldrh r1, [r5]
ldr r0, [pc] = 0x30f; ands r0, r1
movs r1, #1; bl 0x08009754    ; table[1] & 0x30f = NEWLY-PRESSED buttons
orrs r0, r4
ldr r1, [pc] = 0x0201d0b0     ; word var 0
strh r0, [r1]                 ; word var 0 = held D-pad | newly-pressed buttons
ldr r3, [pc] = 0x03002170     ; flag base
lsls r0, r0, #6
ldrh r2, [r3]
movs r1, #0x3f; ands r1, r2
orrs r0, r1
strh r0, [r3]                 ; flags 6-15 = input bits (low 6 flags preserved)
```

So word var 0's D-pad bits are HELD (table[0]) and its button bits
are EDGE (table[1]). The native writes only word var 0 and flags
6–15 — never VAR108. (`[0x03001f54]` itself is an engine-maintained
input mirror; its writer was not traced in this pass — it is read by
the native cluster at `0x08049850`/`0x08049880`/`0x080498b4`/
`0x080498e8` and by engine code at `0x08000740`, which is a DMA
setup routine, not a writer. Not needed for the verdict.)

---

## 2. The world-map loop and the D-pad → VAR108 path

### 2.1 The 10/3 loop (re-verified, with a correction to c7)

```
0x080cfe24: CALL 0x0805b98d     ; BR var111==3 -> ..., else RET (entry guard)
0x080cfe29: CALL 0x080cfe5a     ; FLAG393=0, SETVAR var96=0, RET
0x080cfe2e: CALL 0x080cfe63     ; op 0x17, BRFLAG flag393, op 0x0a
0x080cfe33: (loop)
    OP05                        ; handler 0x08001638: [0x0300001c]=0,
                                ;   [0x0300001d]=1, [0x03000010]=0 (frame sync)
    NATIVE 0x080498f5           ; input native -> word var 0
    op 0x23 [0x0805749c]        ; word var 67 = (word var 0) & 1  (A button)
    op 0x22 [0x080574e4] -> 0x080cffa1   ; if >= 1 -> dispatch
    op 0x23 [0x080574dc]        ; word var 67 = (word var 0) & 0xf0 (D-pad)
    op 0x22 [0x080574e4] -> 0x080cffcb   ; if >= 1 -> cursor move
    JMP 0x080cfe33
0x080cffa1: op 0x0a -> dispatch 0x080cffa5 (SEL=VAR108, SWITCH n=7)
0x080cffcb: CALL 0x080d0093     ; cursor-move fragment (see §2.2)
0x080cffd0: JMP 0x080cfe33
```

**Correction to c7 §3.2:** each `op 0x23` evaluates exactly ONE
4-token group, not all nine groups of the stream. The op-0x23 handler
(`0x08002dbc`) copies 8 bytes from the command's stream pointer into
`0x030005e8` and calls the evaluator `0x080082f8` once; the evaluator
advances the stream pointer at `[0x0300079c]` within that 8-byte
window. The 9-group stream at `0x0805749c` is a SHARED table of
single-group expressions: the op-0x23 operand census (`wct_w.py`,
219 sites) shows sites pointing at individual group offsets —
`0x0805749c` (mask 1, A): 39 sites; `0x080574a4` (mask 2): 1;
`0x080574ac` (mask 8): 39; `0x080574b4` (mask 4): 39; `0x080574bc`
(mask 0x40): 11; `0x080574c4` (mask 0x80): 7; `0x080574cc` (mask
0x20): 5; `0x080574d4` (mask 0x10): 6; `0x080574dc` (mask 0xf0): 2
(the world-map loop at `0x080cfe47` and one other at `0x080a9951`).
The world-map loop's first op-0x23 therefore tests ONLY the A button
(mask 1) and its second tests ONLY the D-pad (mask 0xf0). No op in the
loop writes VAR108. OP05 is a frame sync (handler `0x08001638`,
disassembled at its even address — c7's earlier garbage disassembly
was an off-by-one: the handler address from the table is odd/Thumb,
code starts at the even address).

### 2.2 The cursor-move fragment `0x080d0093`

```
0x080d0093: NATIVE 0x08032a75    ; cursor-move native (see §3)
0x080d0098: NATIVE 0x08032515    ; cursor feedback (sound/animation)
0x080d009d: RET
```

- NATIVE `0x08032a75`: exactly **1** script call site (`0x080d0093`).
  No BL callers.
- NATIVE `0x08032515`: exactly **1** script call site (`0x080d0098`).
  It reads `[0x030010fd]` (cursor-moved flag, set by the move native)
  and `[0x030010fc]` (previous VAR108), calls the sound/animation
  helper `0x080032548` for the old and new cursor, then clears the
  moved flag. It does not gate anything.

---

## 3. The cursor-move native `0x08032a74` — the gate

Full disassembly in `wct_j.py` / `wct_k.py` (code at even `0x08032a74`,
NATIVE `0x08032a75`):

```
0x08032a74: push {r4, r5, r6, r7, lr}
0x08032a76: movs r0, #0xf0
0x08032a78: movs r1, #1
0x08032a7a: bl 0x08009754          ; table[1] & 0xf0 = NEWLY-PRESSED D-pad
0x08032a7e: lsls r0, r0, #0x10
0x08032a80: cmp r0, #0
0x08032a82: beq 0x08032b24         ; no D-pad edge -> return
0x08032a84: lsrs r1, r0, #0x14     ; r1 = D-pad nibble (bit0=R,1=L,2=U,3=D)
0x08032a86: movs r5, #0
0x08032a88: movs r0, #1
0x08032a8a: ands r0, r1            ; Right pressed?
0x08032a8c: ldr r3, [pc] = 0x02003990   ; byte-var base
0x08032a8e: cmp r0, #0
0x08032a90: bne 0x08032aa8         ; yes -> direction 0 (Right)
0x08032a92: movs r2, #1
0x08032a94: adds r0, r5, #1        ; scan r5 = 1..3 for first set bit
0x08032a96: lsls r0, r0, #0x18
0x08032a98: lsrs r5, r0, #0x18
0x08032a9a: cmp r5, #3
0x08032a9c: bhi 0x08032aa8
0x08032a9e: adds r0, r1, #0
0x08032aa0: asrs r0, r5
0x08032aa2: ands r0, r2
0x08032aa4: cmp r0, #0
0x08032aa6: beq 0x08032a94
0x08032aa8: adds r0, r3, #0        ; r5 = direction: 0=R, 1=L, 2=U, 3=D
0x08032aaa: adds r0, #0x6c
0x08032aac: ldrb r7, [r0]          ; r7 = VAR108 (current cursor)
0x08032aae: movs r6, #0
0x08032ab0: movs r4, #0
0x08032ab2: adds r0, r4, #0
0x08032ab4: adds r0, #0x40
0x08032ab6: bl 0x08001458          ; FLAG(64 + r4)  -- flag-test helper
0x08032aba: cmp r0, #0
0x08032abc: beq 0x08032ac4
0x08032abe: adds r0, r6, #1        ; r6 = COUNT of area flags 64..70 set
0x08032ac0: lsls r0, r0, #0x18
0x08032ac2: lsrs r6, r0, #0x18
0x08032ac4: adds r0, r4, #1
0x08032ac6: lsls r0, r0, #0x18
0x08032ac8: lsrs r4, r0, #0x18
0x08032aca: cmp r4, #6
0x08032acc: bls 0x08032ab2         ; loop r4 = 0..6
0x08032ace: ldr r2, [pc] = 0x02003990
0x08032ad0: ldrb r0, [r2, #0x16]   ; byte var 22
0x08032ad2: cmp r0, #0
0x08032ad4: beq 0x08032ae4
0x08032ad6: ldr r1, [pc] = 0x02001050   ; table B pointer table (RAM)
0x08032ad8: subs r0, #1            ; idx = var22 - 1
0x08032ada: b 0x08032ae8
0x08032ae4: ldr r1, [pc] = 0x02001038   ; table A pointer table (RAM)
0x08032ae6: subs r0, r6, #2        ; idx = r6 - 2
0x08032ae8: lsls r0, r0, #2
0x08032aea: adds r0, r0, r1
0x08032aec: ldr r1, [r0]           ; r1 = transition-table pointer
0x08032aee: lsls r0, r7, #2        ; VAR108 * 4
0x08032af0: adds r0, r0, r1
0x08032af2: adds r0, r0, r5        ; + direction
0x08032af4: ldrb r4, [r0]          ; r4 = table[VAR108*4 + dir] (next cursor)
0x08032af6: cmp r4, #0
0x08032af8: beq 0x08032b24         ; 0 = no move
0x08032afa: adds r0, r4, #0
0x08032afc: adds r0, #0x3f         ; r0 = next + 63
0x08032afe: lsls r0, r0, #0x18
0x08032b00: lsrs r0, r0, #0x18
0x08032b02: bl 0x08001458          ; *** FLAG(next + 63) — THE GATE ***
0x08032b06: cmp r0, #0
0x08032b08: beq 0x08032b24         ; destination area flag clear -> NO MOVE
0x08032b0a: ldr r2, [pc] = 0x030010fc
0x08032b0c: ldr r0, [pc] = 0x02003990
0x08032b0e: adds r0, #0x6c
0x08032b10: ldrb r1, [r0]          ; old VAR108
0x08032b12: strb r1, [r2]          ; [0x030010fc] = old VAR108
0x08032b14: strb r4, [r0]          ; *** VAR108 = next cursor ***
0x08032b16: ldr r1, [pc] = 0x030010fd
0x08032b18: movs r0, #1
0x08032b1a: strb r0, [r1]          ; [0x030010fd] = 1 (moved)
0x08032b1c: movs r0, #0x97; lsls r0, #1   ; r0 = 0x12e
0x08032b20: bl 0x080e4188          ; play cursor-move sound
0x08032b24: movs r0, #0
0x08032b26: pop {r4, r5, r6, r7}
0x08032b28: pop {r1}
0x08032b2a: bx r1
```

The flag-test helper `0x08001458(flag)` (disassembled `wct_k.py`):
reads bit `flag & 7` of byte `0x03002170 + (flag >> 3)` and returns it.
The flag-set helper is `0x08001478(flag, value)`.

**The gate, in plain terms.** A D-pad move succeeds only if BOTH:
(a) the transition table selected for the current unlock count
contains a nonzero entry for (current cursor, direction), and
(b) the DESTINATION area flag is set: `FLAG(next + 63)` — cursor 1
← flag 64, 2 ← 65, 3 ← 66, 4 ← 67, 5 ← 68, 6 ← 69, **7 ← 70**.
FLAG390 is never read. (Also corrected here: c7's "no native writes
VAR108" is wrong — the write is at `0x08032b14`, via the byte-var
base `0x02003990 + 0x6c`, a computed address that the literal scan
for `0x020039FC` could not see. That is exactly the computed-address
pattern this trace was asked to search for.)

Edge case (noted, not observed): if `r6 < 2`, the table index
`r6 - 2` is negative and the pointer read wraps (wild pointer).
In practice `r6 >= 2` once the tutorial is done (Clubhouse/Sunny);
FLAG64 = 1 is observed live (moves into cursor 1 succeed, e.g.
"2 Left → 1"), although no script writer for FLAG64 (or pending
384/385) exists — it is presumably set by new-game/save
initialisation, which was not traced (the flag array at `0x03002170`
is populated from save data; the mechanism is a minor open item and
does not affect the gate).

---

## 4. The transition tables (found in ROM)

Content search (`wct_p2.py`): a bytes-regex for runs of 32+ bytes all
in 0..7, row 0 all zero, scored against the live-observed graph.
One 6-pointer run matched decisively. ROM pointer table at
`0x086cb250`:

```
0x086cb250: 0x084a76d8   (table A, idx 0: r6 = 2)
0x086cb254: 0x084a76f8   (table A, idx 1: r6 = 3)
0x086cb258: 0x084a7718   (table A, idx 2: r6 = 4)
0x086cb25c: 0x084a7738   (table A, idx 3: r6 = 5)
0x086cb260: 0x084a7758   (table A, idx 4: r6 = 6)
0x086cb264: 0x084a7778   (table A, idx 5: r6 = 7)
0x086cb268: 0x084a7798   (table B, idx 0: var22 = 1)
0x086cb26c: 0x086c39cd   (not a cursor table; later entries point at
0x086cb270: 0x086c39ce    0x086c39xx data — the ROM table continues past
0x086cb274: 0x086c39e5    the cursor pointers into other map data)
...
0x086cb28c: 0x80000003   (not a pointer; end of the pointer run)
```

Each table is 8 rows × 4 columns (bytes, row = current cursor 0–7,
column = direction [Right, Left, Up, Down]), value = next cursor
(0 = no move):

| Table | Address | Rows 1–7 ([R, L, U, D]) |
|---|---|---|
| A0 (r6=2) | `0x084a76d8` | 1:[2,0,2,0], 2:[0,1,0,1], rest 0 |
| A1 (r6=3) | `0x084a76f8` | 1:[2,4,2,4], 2:[0,1,0,1], 4:[1,0,1,0], rest 0 |
| A2 (r6=4) | `0x084a7718` | 1:[2,0,2,3], 2:[0,1,0,1], 3:[1,4,1,0], 4:[3,0,0,0], rest 0 |
| A3 (r6=5) | `0x084a7738` | 1:[2,0,2,3], 2:[0,1,0,5], 3:[5,4,1,0], 4:[3,0,0,0], 5:[0,3,1,0], rest 0 |
| A4 (r6=6) | `0x084a7758` | 1:[2,6,2,3], 2:[0,1,0,5], 3:[5,4,1,0], 4:[3,0,6,0], 5:[0,3,1,0], 6:[1,0,0,4], 7:0 |
| **A5 (r6=7)** | **`0x084a7778`** | 1:[2,6,2,3], 2:[0,1,0,5], 3:[5,4,1,0], **4:[3,0,7,0]**, 5:[0,3,2,0], **6:[1,7,7,4], 7:[6,0,0,4]** |
| B0 (var22=1) | `0x084a7798` | 1:[0,4,0,4], 4:[1,0,1,0], rest 0 (only cursors 1↔4) |

**The 7-transitions in the full table A5 are: 4-Up → 7, 6-Left → 7,
6-Up → 7.** From 7: Right → 6, Down → 4. No other table contains a
7 anywhere (A0–A4 rows 7 are all zero, and no 7 appears in any row of
A0–A4). So the unlock-count selection is a real second gate: with
fewer than 7 area flags set, no D-pad move can even *propose* cursor
7, regardless of FLAG70.

Table B (var22 = 1) connects only cursors 1 and 4. `var22` is set to 1
only by the scene-8 fragment at `0x0808d256` (a long cutscene fragment
at `0x0808d203`–`0x0808d25a`: coordinate SETWORDVARs, sub-CALLs, OP05 /
NATIVE wait loops on var96) and reset to 0 by the sibling fragment at
`0x0808d503` (var133 = 4, var22 = 0, var56 = 0). The narrative role of
that scene-8 fragment (intro? ending?) was not pinned — it does not
affect the verdict, because the 2026-11-06 live graph proves table A
was active in that session (table B cannot produce a 1-2-3-4-5-6
graph). The world-map loop never sets var22; it is 0 in normal
world-map play.

**Live-graph verification of A5** (against the 2026-11-06 sessions,
`~/memory/2026-11-06.md` lines 278/295/451; columns [R, L, U, D]):

| Live observation | A5 row | Match? |
|---|---|---|
| 5 Up → 2 | 5:[0,3,2,0] U=2 | ✓ |
| 2 Left → 1 | 2:[0,1,0,5] L=1 | ✓ |
| 1 Left → 6 | 1:[2,6,2,3] L=6 | ✓ |
| 6 Up → top-left castle (7) | 6:[1,7,7,4] U=7 | ✓ |
| 6 Down → 4 | 6 D=4 | ✓ |
| 4 Right → 3 | 4:[3,0,7,0] R=3 | ✓ |
| 3 Right → 5 | 3:[5,4,1,0] R=5 | ✓ |
| 5 Left → 3 | 5 L=3 | ✓ |
| 5 Right → (nothing) | 5 R=0 | ✓ |
| 2 Right → (nothing) | 2 R=0 | ✓ |
| 1 Right/Up → 2 | 1 R=2, U=2 | ✓ |
| 2 Down → 5 | 2 D=5 | ✓ (295 session; 451 session reported "nothing" — see §7) |
| 5 Up → 2 (excludes A4: A4 row 5 U=1) | — | ✓ (this single observation proves A5, not A4) |

12 of 13 observations match A5 exactly. The 2026-11-05 graph
matches A3 on 7/8 moves (the single mismatch, "Sunny Down →
Clubhouse", contradicts every table and is most likely a misread or
a move made while a smaller table was selected mid-session).

**RAM pointer tables.** The native reads the table pointers from RAM:
table A at `0x02001038`, table B at `0x02001050`. No code anywhere in
the ROM loads `0x02001038` / `0x02001050` / `0x02001000` as a literal
except the native's own pool entries (definitive ldr-literal census,
`wct_n.py`; the many u32 occurrences of `0x02001000`/`0x02001050`
elsewhere are coincidental bytes inside LZ-compressed data blobs —
disassembly around them is garbage). So the RAM tables are populated
by code that computes the address (struct-base + offset, or a DMA
copy from the ROM table at `0x086cb250`). **The populating code was
not located statically** — that is the one remaining static gap, and
it is minor: the pointer VALUES are established (ROM table
`0x086cb250` holds exactly these 7 pointers in order), and the
content + live-graph match confirm the tables. A live RAM read of
`0x02001038`/`0x02001050` on the world map would close it trivially.

---

## 5. The promotion routine — when FLAG390 becomes area flag 70

Promotion routine `0x08032b3c` (native; code immediately follows the
cursor-move native). It loops `r4 = 0..7`, tests pending flag
`384 + r4` via `0x08001458`, and for each set one shows the unlock
banner (coordinates from ROM table `0x084a76bc`, sound via
`0x08001478`) and **sets area flag `64 + r4`** via `0x08001478`
(`wct_k.py` disassembly of `0x08032b3c`–`0x08032baa` confirms the
c7 §6 reading). It has **zero BL callers** (corrected census) and
exactly **one NATIVE script call site: `0x080d00b6`** (the earlier
`wct_n.py` census for the even target `0x08032b3c` found 0 sites
because the script operand is the odd/Thumb address `0x08032b3d`).

The call site sits inside the unlock fragment:

```
0x080d009e: FLAG393=1, SETVAR var96=0, CALL 0x080cfe63,
            SETWORDVAR var34=0, CALL 0x080d00b6, RET
0x080d00b6: NATIVE 0x08032b3d      ; promotion routine
            OP05, NATIVE 0x08049401,
            loop while wordvar34 < 210, CALL 0x084a9ff2,
            NATIVE 0x0804a4c5, FLAG393=0, RET
```

Callers of the fragment (CALL sites, `wct_t.py`):
- `CALL 0x080d009e`: 4 sites — `0x0804f9d2`, `0x0804fe60`,
  `0x08052c39`, `0x08052cc0` (unlock/banner code near the ladder
  callers).
- `CALL 0x080d00e4` (a second unlock-fragment variant, starting with
  NATIVE `0x08032cb9`): 6 sites — `0x08058bda`, `0x08081eea`,
  `0x0808533e`, `0x0809b8a1`, `0x080b9a0c`, `0x080c90d4` (spread across
  scenes — the per-area unlock call sites, e.g. after couple
  reunions that set a pending flag).
- `CALL 0x080d0065` (the FLAG393/VAR96 check fragment): 1 site —
  `0x080cfecd`, in scene-10 code just before the world-map entry.

So in natural play FLAG390 = 1 → the promotion fragment runs at the
next unlock event / world-map check → area flag 70 = 1 (with the
banner). FLAG390 and area flag 70 are set in quick succession, which
is why the live test could not distinguish them — but the code can:
**the cursor reads only the area flag.**

---

## 6. The data ref at `0x083e21ab` — resolved (coincidental)

The u32 at `0x083e21ab` is `0x03000820`, but it is UNALIGNED (it
straddles the halfwords at `0x083e21aa`–`0x083e21ad`) inside a
data/compressed blob: surrounding bytes are `... cc cf bb 03 cc d4
20 | 08 00 03 bc ...` with repeated `0xcc`/`0xdd`/`0xfb` patterns
(`wct_b.py`). No code loads from or references this address (it
appears only as a byte pattern, never as a literal-pool entry of a
real `ldr`). It is a coincidental byte occurrence, not a pointer and
not a reference to the input-state table. Closed.

---

## 7. Reconciliation with the 2026-11-06 live verdict

Live verdict (memory log 2026-11-06, line 451): "Area flag 70 = 1
alone does NOT make cursor 7 D-pad reachable. … FLAG390 = 1 … is the
likely gate."

Against the traced mechanism, that session's data actually shows:

1. **Table A5 was selected.** `b70 = 0xff` (the flag byte holding
   flags 64–71 was all set) → `r6 = 7` → `idx = 5`. The observed
   graph matches A5 12/13, and the observation "5 Up → 2" excludes
   A4 (whose row 5 Up = 1). Table B is excluded (it connects only
   1↔4).
2. **The FLAG70 destination test would pass.** `area70 = 1` was read
   live by flag390_watch.lua in that session.
3. **The 7-transitions in A5 are 4-Up, 6-Left, 6-Up.** The session
   tried only 6-Up of the three — and the cursor icon *did* move to
   the top-left castle, i.e. the Spat Tower icon. It never tried 4-Up
   or 6-Left.
4. **The "2 Down → nothing" observation contradicts every table**
   (A2–A5 all have 2 Down → 5; the 295 session confirms 2 Down →
   5). It is best explained as a missed/unregistered D-pad input —
   D-pad unreliability on the world map is documented in the same
   logs ("~50% register" for menu cursor keys; world-map A-presses
   need ~2.0s holds, 1.0s holds do nothing).
5. **The A-press anomaly.** "The top-left castle loads 6/1" is
   inconsistent with the traced mechanism *if* VAR108 was 7 at the
   moment of the A-press (the dispatch at `0x080cffa5` reads only
   VAR108; 7 → LOAD scene 7 unconditionally, and FLAG2 — the only
   flag on the dispatch CALL path — must have been 1, since the
   dispatch ran and loaded a scene at all). The most plausible
   explanations, in order: (a) the A-press was a short hold that did
   not register, and a later A-press happened after the cursor had
   moved back to 6 (e.g. Right from 7 → 6, per A5 row 7); (b) the
   "loads 6/1" test was a separate press from the "6 Up" move and
   VAR108 was 6 at that time; (c) the Up edge was missed on a
   re-press. None of these overturns the traced mechanism, but the
   anomaly is real and should be closed by live test, not by further
   static work.

**Clean live re-test (one item, for the main agent):** on the world
map with area flag 70 = 1 and flags 64–69 set, from cursor 6 press
Left ONCE, RAM-verify VAR108 = 7 (`0x020039FC`), then A with a 2.0s
hold and verify scene 7 loads. (4-Up is an equivalent alternative.)
If VAR108 reads 7 but A still loads 6/1, then something outside the
traced path (7/1 entry code — no bounce to 6/1 is documented in the
sel-17 report, but it was not re-verified here) would need a fresh
look.

---

## 8. Methodology corrections (affecting earlier probes, including c7)

1. **Thumb BL decode.** The BL-caller scans in `wct_b.py`,
   `wct_d.py`, `wct_f.py`, and `wct_o.py` used a WRONG formula:
   `(S<<23)` with 24-bit sign extension. The correct classic Thumb
   BL offset is 23 bits: `(S<<22) | (imm10<<12) | (imm11<<1)`,
   sign-extended from bit 22. Forward calls were unaffected; BACKWARD
   calls were missed entirely. Corrected census (`wct_q.py`, sanity
   check: the cursor native's `bl 0x08001458` at `0x08032ab6` is now
   found): helper `0x08009754` has **33** BL callers, not 9; setter
   `0x080096ac` has a second caller `0x08011ad2`; setter `0x080096c8`
   has a second caller `0x08031546`; the flag-test helper
   `0x08001458` has 195 BL callers (it is the universal flag test);
   the promotion routine still has **zero** BL callers (confirmed
   with the correct formula). Any earlier BL-based caller census that
   used the wrong formula should be re-run before being relied on
   for backward callers; u32-ref and NATIVE-site censuses are
   unaffected.
2. **NATIVE operands are odd (Thumb) addresses.** The `wct_n.py`
   census for the promotion routine searched the even target
   `0x08032b3c` and found 0 sites; the correct odd target
   `0x08032b3d` has 1 site (`0x080d00b6`). (The c7 NATIVE census for
   `0x080498f5` used the odd address and is unaffected.)
3. **Handler disassembly must use the even address.** The opcode
   handler table holds odd (Thumb-bit) addresses; disassembling at
   the odd address shifts the byte stream by one and produces
   garbage (this is what made the op-0x05 handler look undecodable
   in `wct_g.py`; at the even address `0x08001638` it is a clean
   6-instruction function).

---

## 9. Summary table — what gates cursor 7?

| Check | Address | Reads | Gates cursor 7? |
|---|---|---|---|
| World-map dispatch | `0x080cffa5` | VAR108 only | No — ungated; VAR108==7 → LOAD scene 7 |
| Input poller (the `0x03000820` "builder") | `0x08009614` | KEYINPUT `0x04000130` only | **No — pure input state; no flag input** |
| Input native | `0x080498f5` | input mirror, table[0]/[1] | No — writes word var 0 + flags 6–15 only |
| World-map loop | `0x080cfe33`–`0x080cfe55` | word var 0, word var 67 | No — never writes VAR108 |
| **Cursor-move native** | **`0x08032a74`** | **area flags 64–70 (count + destination test)** | **YES — FLAG(next+63); for 7, FLAG70** |
| Transition tables | `0x084a76d8`–`0x084a7798` (via `0x086cb250`) | (selected by unlock count / var22) | YES — only A5 contains 7-transitions |
| Promotion routine | `0x08032b3c` | pending flags 384–391 | No (cursor) — converts FLAG390 → area flag 70 |
| Pending-flag ladder | `0x08051ad3` | pending 386–390 (sole FLAG390 read) | No — sets VAR96 (banner), not VAR108 |
| Area-flag ladder | `0x08051ae9` | area flags 70/69/68/66/67/65 | No — sets VAR96 → var9, not VAR108 |
| Destination menu | `0x080507c4` | area flags 70/69/68/66/67 | No (menu, not cursor) — but also reads area flag 70 |
| FLAG390 | — | — | **No read anywhere on the cursor path** |

**Bottom line:** the D-pad cursor gate is two-fold, and both folds
read **area flags**: (1) the transition table selected by the count of
area flags 64–70 set — only the full table (A5, `r6 = 7`) contains
any transition into cursor 7 (4-Up, 6-Left, 6-Up); (2) the destination
test `FLAG(next + 63)` — for cursor 7, area flag 70. FLAG390 is never
read on this path; its only connection to Spat Tower entry is as the
promotion routine's input, which produces area flag 70. A new game
does not change any of this (the gate is in the ROM, not the save),
and FLAG390's missing set mechanism no longer blocks Spat Tower
entry via the cursor — area flag 70 (plus flags 64–69, for the table
selection) is sufficient.

---

## 10. Open items

1. **Live re-test (single most informative, for the main agent):**
   world map, area flags 64–70 set, cursor 6 → Left once → RAM-verify
   VAR108 = 7 → 2.0s A-press → verify scene 7 loads. (Equivalently
   cursor 4 → Up.) This closes the session-451 A-press anomaly (§7.5).
   If VAR108 reads 7 but A loads 6/1, re-examine the 7/1 entry code
   for a bounce condition.
2. **RAM pointer-table populator:** the code that copies the ROM
   pointer table `0x086cb250` into RAM `0x02001038` / `0x02001050`
   was not located (no literal loads; it computes the address or uses
   DMA). The values are established, so this is bookkeeping, not a
   verdict blocker. A live RAM read of `0x02001038` on the world map
   closes it.
3. **FLAG64's setter:** no script writer exists, yet live moves into
   cursor 1 succeed (proving FLAG64 = 1 live). Presumably set by
   new-game/save initialisation. Not traced; does not affect the
   verdict.
4. **`r6 < 2` edge case:** a negative table index (wild pointer read)
   if fewer than 2 area flags are set. Theoretical only; not observed.
5. **Scene-8 / var22 fragment's narrative role:** which sequence sets
   var22 = 1 (table B, cursors 1↔4 only) and when. Not needed for the
   verdict; the live graph proves table A is active on the world map.
6. **FLAG390's set mechanism** remains unknown (see
   `flag390_how_set_2026-11-07.md`) — but it is now decoupled from
   Spat Tower entry: the cursor needs area flag 70, not FLAG390.
   Natural unlock still routes through promotion (FLAG390 → area
   flag 70), so the how-set question still matters for a *natural*
   playthrough, just not for cursor access.

---

## Probe files

All in `~/workspace/hamtaro/`:

- `wct_a.py` — helper family `0x08009674`–`0x080097b4` disassembly
  with literal resolution (found the setters writing `0x0300082c`).
- `wct_b.py` — BL caller census (BUGGY BL formula — see §8.1; counts
  for forward callers stand, backward callers were missed); data ref
  at `0x083e21ab`; u32 refs to `0x0300082c` / `0x03000820`.
- `wct_c.py` — setter caller `0x080087f8`, input-native BL caller
  `0x0802dcc6` contexts.
- `wct_d.py` — raw push scan (function starts); 9 helper callers
  (forward only); u32 function-pointer refs to the helpers.
- `wct_e.py` — functions `0x080095f8` (input init) and `0x08009614`
  (THE POLLER — the table builder).
- `wct_f.py` — BL callers of poller/init (forward only); D-pad nibble
  ROM tables; u32 refs to `0x03001f54` / `0x03000838` / `0x04000130`.
- `wct_g.py` — opcode handler table dump; op-0x05 handler
  (mis-decoded — off-by-one, see §8.3); op-0x23 handler; 10/3 linear
  decode.
- `wct_h.py` — handler-table verification; raw op-0x23 stream token
  dumps (`0x0805749c` / `0x080574dc`).
- `wct_i.py` — op-0x05 handler at the EVEN address (`0x08001638`);
  op-0x22 handler `0x08002d40`; engine main loop `0x080001e0`.
- `wct_j.py` — cancel-path natives `0x08032a74` (CURSOR MOVE) and
  `0x08032514` (feedback); engine `0x08000740`; evaluator `0x080082f8`.
- `wct_k.py` — cursor-move native continued (`0x08032b00`, incl. the
  FLAG(next+63) test and the VAR108 write); flag-test `0x08001458`;
  u32 refs to `0x02001038` / `0x02001050`; SETVAR var22 census.
- `wct_l.py` — refs to `0x02001050` (coincidental compressed-data
  hits); SETVAR var22 script context; u32 refs to `0x02001000`-family
  bases.
- `wct_m.py` — `0x02001000` pool refs in code regions (all in
  compressed data — false positives).
- `wct_n.py` — definitive ldr-literal census for the addresses of
  interest; NATIVE call sites for the cursor natives (even-target
  bug for the promotion routine — see §8.2); 10/3 entry prologue.
- `wct_o.py` — BL callers (BUGGY formula) of promotion/cursor
  natives; var22 script neighbourhoods.
- `wct_p.py` — transition-table content search (superseded by
  `wct_p2.py`; never executed — see `wct_p2.py`).
- `wct_p2.py` — FAST transition-table content search (bytes regex):
  found the 6-table run and the ROM pointer table `0x086cb250`.
- `wct_q.py` — CORRECTED BL caller census (23-bit formula) for all
  key functions.
- `wct_r.py` — NATIVE census for the promotion routine with the
  correct odd target (`0x08032b3d`, 1 site `0x080d00b6`); u32 pointer
  refs; second setter-caller contexts.
- `wct_s.py` — dispatch + CALL-fragment command map (`0x080cffa0`–
  `0x080d0100`); promotion-fragment decode.
- `wct_t.py` — FLAG64/384/385 set-site census (zero); CALL sites to
  the unlock fragments; BRFLAG flag390 census (sole site `0x08051ad3`).
- `wct_u.py` — early-engine flag-set/test callers (`0x080009d8` sets
  FLAG5=0; `0x0800025a` tests FLAG4 in the main loop).
- `wct_v.py` — table B dump (`0x084a7798`); ROM pointer table dump;
  u32 refs to the pointer table; scene-8 command neighbourhood.
- `wct_w.py` — op-0x23 operand census (219 sites, 46 stream
  pointers; one group per call).

## References

- `cursor7_gate_2026-11-07.md` — the c7 trace this supersedes in
  part (§3.4, §8.1, and the §7 live-verdict confirmation are
  overturned; the dispatch analysis, ladder decodes, and promotion
  description stand).
- `flag390_how_set_2026-11-07.md` — FLAG390 has no known set
  mechanism in normal vanilla play; sole set site `0x080c103e`.
- `flag390_wait_handler_2026-11-07.md`, `flag390_callstack_2026-11-07.md`
  — the wait-handler premise is reversed; the stale-RET hypothesis is
  closed.
- `var209_defeat_2026-11-07.md` — VAR209 = 3 is the confirmed defeat
  marker.
- `sel17_spat_exit_2026-11-06.md` — the 6/6 Spat exit (return
  shortcut, VAR108 = 7, LOAD scene 7).
- `~/memory/2026-11-06.md` lines 91, 278, 295, 451 — live world-map
  cursor graphs used to verify the transition tables.
