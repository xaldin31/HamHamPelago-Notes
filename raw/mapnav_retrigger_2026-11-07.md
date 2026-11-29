# Map-screen cursor does not move on D-pad — re-trigger trace (MAPRET)

Date: 2026-11-07. Probes `mapret_a.py`–`mapret_t.py` (plus `mapret_p.py`,
`mapret_q.py`, `mapret_r.py`, `mapret_s.py`). Read-only static analysis with
hamtools `g11_lib.py` + capstone on the base ROM. No emulator, no BizHawk,
no savestate, no ROM writes.

## 0. Verdict

**Hypothesis (b) is correct, and it is the decisive, statically-provable
blocker.** The D-pad → entity-direction writer exists
(`0x08006508` → `0x0800b018`, entity record +0x60), but it runs **only
inside the PLAYERLOOP opcode handler** (`0x08002c60` → `0x0800631c` →
`0x08006508`). The map-screen fragment (`0x084aa220`) contains **no
PLAYERLOOP opcode** (op 0x21) — it is op 0x13 struct entries + OP05 + a BR
wait loop. So during the map screen the entity-10 direction byte is never
written from the D-pad; it stays at its stale value (0 in practice — the
live cursor never drifts). The 0xfd cursor-move handler reads that byte;
with direction 0 it does nothing. **The cursor cannot move on D-pad input
in this state, no matter how often the record program re-runs.**

Hypothesis (a) is **wrong in its stated mechanism but right in its
conclusion**. The struct updater *does* re-run the interpreter every frame
(see §1) — the "updater does not re-run it" claim is false. But the 0xfd
opcode is in practice unreachable anyway: the data program is consumed
linearly, the 0x80 handler that follows every record's 0xa2 can continue
the program past **at most ~5 records** (one per flag byte at entry+3..+6),
and the 0xfd sub-op lives only in records **14–16** of the 16-record
default blob. So the 0xfd move does not re-trigger per frame — not because
the updater is idle, but because the program never gets there and the
entry dies first. Both hypotheses point the same way; (b) is the one that
is provable without any assumption about stale RAM.

Two corrections to the MAPFRAG report are folded in (§6): the default blob
is **16 records, not 5**, and the fragment's BR wait loop exits when
**var96 != 0, not when var96 == 0** (the 0xa2 handler setting VAR96=0
*keeps* the map open).

---

## 1. Q1 — The struct updater: does it re-run the data program every frame?

### 1.1 The updater runs every frame (main loop, not the per-frame driver)

Full-ROM BL scan with a capstone-validated Thumb BL decoder (6/6 sanity
checks against capstone, see `mapret_p.py`; note: the J2 bit is hw2 bit 12
and the hw2 imm10 is 11 bits — the first scan in `mapret_k.py` used J2 =
bit 11 and missed callers):

| function | sole BL caller |
|---|---|
| struct updater `0x0800d2f0` | `0x08000248` (main loop) |
| input poller `0x08009614` | `0x0800022c` (main loop) |
| per-frame driver `0x08000984` | `0x0800023c` (main loop) |
| entity velocity apply `0x0800645c` | `0x08000990` (per-frame driver) |
| UI state machine `0x08004548` | `0x080009a0` (per-frame driver) |
| record interpreter `0x0800d350` | `0x0800d338` (per-entry tick) |
| per-entry tick `0x0800d32c` | `0x0800d30c` (struct updater) |

Main loop `0x08000224` (every frame, in order):

```
0x08000224: bl 0x0800e5620
            [0x03001f4c] = 0
0x0800022c: bl 0x08009614      ; input poller — fresh input state every frame
            if [0x03002e20] != 0: bl 0x08001116c
0x0800023c: bl 0x08000984      ; per-frame driver (script step, entity velocity, UI)
0x08000240: bl 0x0800f7b4
0x08000244: bl 0x0800b274
0x08000248: bl 0x0800d2f0      ; STRUCT UPDATER
0x0800024c: bl 0x0800a844
0x08000250: bl 0x080003d8
            [0x03001f4c] = 1; FLAG4 test; loop back to 0x08000224
```

**Correction to MAPFRAG §1.3:** the chain "per-frame driver `0x08000984` →
struct updater `0x0800d2f0`" is wrong as a direct call chain. The updater
is called from the **main loop** (`0x08000248`), *after* the per-frame
driver returns. (MAPNAV-native's claim that `0x08000984` reaches the
updater via `0x08000d30` is also wrong: `0x08000d30` is a bare `bx lr`
no-op stub, as are `0x08000fec` and `0x08000ff0`.)

### 1.2 The updater / tick / interpreter loop (`mapret_a.py`)

```
0x0800d2f0 updater: r4 = [0x03003060] (struct array base); r5 = 0
  loop while r5 < byte[0x03002e00] (entry count):
    r0 = byte [r4]                       ; entry value byte
    if r0 == 0 or r0 == 0xff: skip
    else: bl 0x0800d32c (entry)          ; per-entry tick
    r4 += 0x2c (44 bytes per entry); r5++

0x0800d32c tick(entry):
  loop:
    r0 = u16 [entry+0x1c]                ; timer
    if r0 != 0: r0 -= 1; store; return    ; countdown, no interpreter call
    bl 0x0800d350 (entry)                ; interpreter
    if return == 0: return
    else: loop                           ; interpreter returned nonzero -> run again

0x0800d350 interpreter(entry):
  r4 = [entry+0x18]                      ; data pointer
  r0 = byte [entry]                      ; entry type
  if type == 0x84/0x91/0x97/0x9f/0xa0/0xae: dispatch to a special handler
  else:                                  ; data-program path
    r0 = signed byte [r4]
    if r0 < 0 (byte >= 0x80): goto 0x0800d3fa   ; opcode dispatch
    else:                                  ; "timer-set" path (positive byte)
      [entry+0x1c] = byte                ; set timer
      r1 = 0x05000000 + (u16 [r4+1] << 1)
      r2 = u32 [r4+3]
      bl 0x0800e5610 (r2)                ; (copy routine)
      r4 += 4; [entry+0x18] = r4
      return 0                           ; tick stops this frame

0x0800d3fa data parser:
  opcode = byte [r4]; index = opcode - 0x80; r4 += 1
  handler = u32 [0x020002d4 + index*4]   ; RAM jump table (ROM table @0x086ca4ec)
  call handler(entry, data_ptr) via bx trampoline 0x0800e57f4
  return (handler's r0 & 0xff)
```

So: **the updater calls the interpreter every frame for every active
entry (value != 0, != 0xff), and within one tick the interpreter is called
repeatedly until it returns 0.** A return of 0 happens only on the
"positive byte" timer-set path. Every record handler returns 1 (see
§1.3), so the tick consumes opcodes until it hits a timer-set byte or the
data runs out.

### 1.3 What the record handlers do (`mapret_c.py`–`mapret_h.py`)

All handlers return **1** (continue) and store the advanced data pointer
to `[entry+0x18]` — except the 0xa2 handler, which stores the pointer at
its operand (see below), and the 0x80 handler (§1.4).

| opcode | handler | operands | effect |
|---|---|---|---|
| 0x8c | `0x0800da98` | 8 | `[entry+0x1c] = operand0` (**timer**); copies `operand1>>1` u16s from data to u32 at operands 2–5 (in the map data: 1 u16 `0x0000` → `0x05000000`, palette RAM); returns 1 |
| 0x9a | `0x0800db84` | 3 | calls `0x0800e9c0`, `0x0800a448(0xf)`, `0x0800a844`; returns 1 |
| 0xa7 | `0x0800de00` | 1 | `[0x03002dfc] = operand` (current item/type byte); if `[0x02000398] != 0` calls `0x0800ab24` and clears it; jump-table dispatch on (value−1) setting `[0x02000398]` (cursor-struct pointer; for value 5 → `0x0800de74`); returns 1 |
| 0xa3 | `0x0800e388` | 2 | sub-op byte: `0xff` → `0x0800e3d4` (positional set), `0xfe` → `0x0800e51c` (snap), `0xfd` → `0x0800e42c` (directional move), else direct x/y set to cursor struct +3/+4; returns 1 |
| 0xa4 | `0x0800e558` | 4 | cursor struct +5..+8; returns 1 |
| 0xa5 | `0x0800e588` | 3 | cursor struct +9..+0xb, clears +0xd/+0xe; returns 1 |
| 0xa1 | `0x0800dfb0` | 7 | cursor struct +0/+1/+2, IO regs `0x04000048/0x0400004a/0x04000040/0x04000042/0x04000044/0x04000046`; returns 1 |
| 0xa2 | `0x0800e078` | 1 | **finalize** — see §1.5 |
| 0x80 | `0x0800d58c` | 0 | **reset/stop** — see §1.4 |

**The 0x8c timer is 0 in the map data** (operand 0 = `0x00` in every
record), so nothing paces consumption: one tick consumes opcodes back to
back until a handler returns 0.

### 1.4 Handler 0x80 — the reset/stop gate (`mapret_g.py`)

After every record's `a2 80`, the 0xa2 handler stores the data pointer
*at* the `0x80` operand byte, so the next interpreter call re-reads `0x80`
as opcode 0x80 → handler `0x0800d58c`:

```
0x0800d58c: r3 = entry
  if byte [entry+6] != 0: r1 = 3; goto apply
  else: scan i = 2, 1, 0 (r1 = 3,2,1,0):
          if byte [entry+3+i] != 0: goto apply with r2 = i
          if all three are 0: byte [entry] = 0; return 0    ; ENTRY DIES
  apply:
    byte [entry+3+r2] = 0                                  ; consume one flag
    [entry+0x18] = u32 [entry+8+4*r2]                      ; reset data pointer
    return 1
```

So the 0x80 handler is a **3-slot (4 with +6) continuation table**: each
record consumes exactly one flag byte (`entry+3..+6`) and resets the data
pointer to a saved pointer (`entry+8/+12/+16/+20`). **The program can
survive at most ~5 records** (the initial record + one per flag byte),
because no traced code ever *sets* those flags or pointers — see §1.6.

### 1.5 Handler 0xa2 — finalize, and the VAR96 write (`mapret_c/d/f.py`)

**Correction to MAPFRAG:** the 0xa2 jump-table targets printed there
(`0x0800e224`, `0x0800e228`, …) are capstone misdecodes of the table
*bytes* as instructions. The actual u32 words at `0x0800e0a0` are:

| idx | `[0x03002dfc]` | target |
|---|---|---|
| 0 | 1 | `0x0800e0c0` |
| 1 | 2 | `0x0800e0c0` |
| 2 | 3 | `0x0800e0d4` |
| 3 | 4 | `0x0800e0d4` |
| **4** | **5** | **`0x0800e0e8`** |
| 5 | 6 | `0x0800e0c0` |
| 6 | 7 | `0x0800e0d4` |
| 7 | 8 | `0x0800e110` |

For the map data (`[0x03002dfc]` = 5, set by every 0xa7 operand), index 4
→ `0x0800e0e8`: clear cursor struct +0xc/+0xd/+0xe, call `0x0800ea24`
(position accumulator update), `r5 = [0x03002dfc] + 0xb` (= 16), then the
common exit `0x0800e154`: DMA setup (`0x040000b0/0x040000b4/0x040000b8/
0x040000ba`), world-state bitfield `[0x03002cb5]` updates, `[0x03002c80]`
bit 0 set, call `0x08009f48(16)` (writes 16 to `[0x03001f5c]`, manipulates
bits of `[0x03002dc4]` — **does not touch VAR96**), then:

```
0x0800e272: r0 = 0x02003990 + 0x60 = 0x020039F0     ; VAR96
0x0800e276: r1 = 0
0x0800e278: strb r1, [r0]                          ; VAR96 = 0
0x0800e27a: r2 = r8 (data ptr, at the 0x80 operand)
0x0800e27c: str r2, [r7, #0x18]                    ; [entry+0x18] = data ptr
0x0800e27e: movs r0, #1                            ; return 1
```

**Every 0xa2 sets VAR96 = 0.** Combined with the BR semantics in §1.7,
that *keeps* the map open (it does not close it).

### 1.6 Op 0x13 does NOT initialise the continuation table (`mapret_q.py`)

The op 0x13 handler (`0x08001e2c`, opcode table `0x08467434`) sets exactly
two things:

```
[entry+0] = value (1)                 ; entry+0 = operand[1]
[entry+0x18] = data pointer           ; operand u32 (0x08671638 etc.)
```

It does **not** initialise `[entry+3..+6]` (flags) or `[entry+8..+0x13]`
(saved data pointers). Those bytes are stale RAM from whatever previously
used that entry slot. The scene-load reset (`0x080009f8`) calls
`0x0800ab24`, which is a linked-list free/search routine, not a struct
zeroer. **Static analysis therefore cannot determine the live flag/pointer
values — but it can bound them: at most 4 flags, so at most ~5 records
before the entry dies.** The 0xfd records are far beyond that bound.

### 1.7 The fragment's wait loop — BR semantics corrected (`mapret_r.py`)

BR handler (op 0x30, `0x0800330c`): if var == value, `PC = target`
(branch taken); else fall through. Fragment bytes at `0x084aa2af`:

```
0x084aa2af: OP05
0x084aa2b0: BR byte-var96 == 0 -> 0x084aa2af    ; bytes 30 00 60 00 00 00 af a2 4a 08
0x084aa2ba: RET (op 0x1f)
```

So the loop **spins while var96 == 0** and **RETs (map closes) when var96
becomes nonzero**. This inverts MAPFRAG §1.1 ("parks … until var96 becomes
0 … then RETs") and the "var96==0 wait closes the map" phrasing: the 0xa2
handler's VAR96=0 *sustains* the wait. What sets var96 nonzero to close
the map on a Left/Right tap is **not pinned by this pass** (no writer to
VAR96=1 was found in the record program, the UI state machine, or the
0xa2 callees `0x0800ea24`/`0x08009f48`) — see open item §5. It does not
affect the cursor-move verdict.

### 1.8 The blob is 16 records; 0xfd lives only in the last three

Simulation of the default blob `0x08671638` (`mapret_g.py`, opcode lengths
from the handlers): **16 records, 556 bytes**, each `8c … | [9a …] | a7 05 |
a3 <fe|ff|fd> | a4 … | a5 … | a1 … | a2 80`. The 0xa3 sub-ops:

| records | sub-op | meaning |
|---|---|---|
| 1–13 | `0xfe` (odd) / `0xff` (even) | snap / positional set (absolute cursor position) |
| **14, 15, 16** | **`0xfd`** | **directional move (the only D-pad move)** |

The FLAG19-bit0 variant `0x086716c4` parses as 12 records with 0xfd in
records 10–12 (same structure: fd only at the end). The FLAG19-bit2
variant pointer `0x08671650` lands 24 bytes into the default blob
(mid-record-1, first byte `0x00`) — an anomaly; it is not the live variant
(FLAG19 bits 0 and 2 are 0 live), so it was not pursued. The stuck
fragment's blob `0x0867167a` is 14 records with 0xfd in records 12–14.

**Consequence:** even if the entry flags were all set and the saved
pointers chained perfectly, the program would need 13 successful 0x80
resets to reach record 14. Only 4 flag slots exist. **The 0xfd opcode is
unreachable in the default blob's program.**

---

## 2. Q2 — Per-frame driver: what still runs during the fragment wait loop?

Per-frame driver `0x08000984` (sole BL caller `0x0800023c`, main loop):

```
bl 0x08000d30   ; no-op stub (bx lr) — does NOT reach the struct updater
bl 0x08000d74   ; script VM step — runs the fragment's OP05 + BR wait loop
bl 0x0800645c   ; entity velocity apply (see §3.1)
bl 0x08000dbc   ; script-state save/restore
bl 0x08000fec   ; no-op stub
bl 0x08000ff0   ; no-op stub
bl 0x08004548   ; UI state machine (A/B edge only, no D-pad read, no VAR96 write)
FLAG5-gated DMA block (0x0800e478c / 0x0800060c / 0x0800078c / FLAG5=0 / 0x080e4808)
```

Main-loop order per frame (§1.1): **input poller → per-frame driver →
struct updater**. All of these run **every frame, ungated by the script VM
state**. The fragment's wait loop is just script bytecode stepped by
`0x08000d74`; it does not gate the input poller, the entity velocity
apply, the UI machine, or the struct updater. The only thing the wait loop
gates is the *script's own* progress (no PLAYERLOOP executes — §3).

So the input state `[0x03000820]` is fresh every frame, the UI machine
sees A/B edges every frame, and the struct updater runs the record program
every frame — but none of those paths writes the entity direction byte.

---

## 3. Q3 — The D-pad → entity-direction writer

### 3.1 The writer, pinned

`0x08006508` (D-pad → velocity/direction), sole BL caller `0x080063a4`
(inside per-frame update `0x0800631c`):

```
r0 = input helper(0xf0, 0)          ; D-pad held bits
if r0 == 0: [0x03000778] = 0; [0x03000786] = 0; goto tail
r4 = direction from bits: 0x40 (Up) -> 1, 0x80 (Down) -> 2,
                          0x20 (Left) -> 3, else -> 4 (Right)
... velocity table lookup at 0x08467af0, apply velocity via 0x0800af1c ...
0x08006628: bl 0x0800b018 (player_index [0x03002bfc], direction r4)
```

`0x0800b018` **is the direction-byte writer**:

```
0x0800b018: r2 = [0x03002d88]                 ; entity array base
            r3 = [r2]
            r0 = r0 * 0x68
            r0 = r0 + r3 + 0x60
            strb r1, [r0]                    ; ent[r0] + 0x60 = r1 (direction)
            bx lr
```

(The 0x0800b018 helper has many BL callers ROM-wide — it is a shared
setter — but the *D-pad* path to it goes only through `0x08006508`.)

### 3.2 The gate: it only runs inside PLAYERLOOP

```
PLAYERLOOP handler 0x08002c60
  └─ 0x08002c74: bl 0x0800631c      ; per-frame update (SOLE BL caller)
       └─ 0x080063a4: bl 0x08006508  ; D-pad→velocity (SOLE BL caller)
            └─ 0x08006628: bl 0x0800b018  ; ent+0x60 = direction
```

`0x0800645c` (called from the per-frame driver every frame) is **not**
the direction writer — it only applies velocity to position
(`ent.x += ent.vx; ent.y += ent.vy; ent.vx = ent.vy = 0`, gated on bytes
`[0x03001f40]` and `[0x03002160]` nonzero) and never reads the D-pad or
writes +0x60.

The fragment `0x084aa220` contains **no op 0x21 (PLAYERLOOP)** — verified
by byte scan of the fragment (hamtools decode confirms: op 0x13 entries,
OP05, BR, RET only). Therefore, while the map screen is up:

- `0x0800631c` never runs → `0x08006508` never runs → `0x0800b018` is
  never called from the D-pad path → **the entity-10 direction byte is
  never written from the D-pad**.
- It stays at whatever value it had when the map opened (0 in practice:
  the live cursor never drifts on its own, and Down/Up taps change
  nothing).

### 3.3 The 0xfd handler reads that byte — and does nothing else

`0x0800e42c` (sub-handler 0xfd, called from the 0xa3 handler):

```
r6 = 0x0800a4a0()                    ; (entity-table lookup)
FLAG347 ? entity 13 : entity 10
r4 = u16 [0x0201d104] (ent 10) or [0x0201d106] (ent 13)   ; step (word vars 42/43)
r5 = direction byte (ent + 0x60)     ; 0x470 for ent 10, 0x5a8 for ent 13
X = ent.x (+0x1a) + u16[r6+0x6a] + 20
Y = ent.y (+0x22) + u16[r6+0x6c] + 20
if B held (input helper(2,0)): step *= 2     ; the B double-step
switch (r5):
  1 (Up):    Y += step
  2 (Down):  Y -= step
  3 (Left):  X -= step
  4 (Right): X += step
  default (0): no move
cursor struct +3 = X, +4 = Y
```

It **never writes VAR96 and never tests item overlap** — it only moves
the cursor. With direction 0 it is a pure no-op. The 0xfe snap
(`0x0800e51c`) and 0xff positional set (`0x0800e3d4`) likewise only set
cursor +3/+4 from entity positions; they never write VAR96 either.

---

## 4. Q4 — Verdict and implications

### 4.1 Which hypothesis is correct

**(b) is correct and decisive.** The 0xfd handler's per-frame re-trigger
is moot: its input — the entity-10 direction byte — is never set by the
D-pad on this screen, because the only D-pad→direction path runs inside
PLAYERLOOP, which the fragment never executes. Even a perfectly re-running
record program would see direction 0 and move nothing.

(a) is wrong in mechanism (the updater *does* re-run the interpreter
every frame for active entries) but right in effect (the 0xfd opcode is
unreachable: it lives in records 14–16, past the ~5-record bound imposed
by the 0x80 continuation table, and the entry dies first). The two are
not mutually exclusive; (b) is the one that needs no assumption about
stale RAM.

### 4.2 Could anything move the cursor live?

- **A different FLAG19 map variant: no.** The bit0 variant (`0x086716c4`)
  has the same structure (0xfd only in its last 3 of 12 records) and the
  same direction-byte dependency. The bit2 variant pointer
  (`0x08671650`) lands mid-record and was not pursued (not the live
  variant).
- **B-held double step: no.** It only doubles the step *inside* the 0xfd
  handler, which never moves the cursor (direction 0 / unreachable).
- **The 0xfe snap / 0xff positional set: they set the cursor, but only to
  absolute positions baked into the record program at setup.** They are
  not a D-pad navigation mechanism — they are how the cursor gets its
  start position (CX=192, CY=36). No live input changes them.
- **Making the direction byte update: not possible from the map screen
  without changing the fragment.** The D-pad→direction writer
  (`0x08006508`) would need PLAYERLOOP to execute, and the fragment has
  no PLAYERLOOP. Adding one is a ROM/script change, not a live maneuver.
  No input path on this screen (D-pad, A, B, Start, Select) writes
  ent+0x60 — the UI state machine reads A/B edges only, and the input
  poller only fills `[0x03000820]`.

### 4.3 Consequence for the Sesam-E route

The destination-menu route (world map → Sunny → map screen → item 3 →
2/8 → 2/7) is **not D-pad-navigable in this state**. Item 3 (2/8) cannot
be reached by tapping, because the cursor cannot be moved at all. The
Left/Right "exit to 2/1" is the only D-pad response observed, and it
selects item 1 — its exact close mechanism (the var96-nonzero writer) is
an open item (§5), but it does not move the cursor to item 3.

### 4.4 Live procedure to confirm (b) empirically

In the diag, after each D-pad tap on the map screen, read:

1. **Entity-10 direction byte:** `u8([u32[0x03002d88]] + 10*0x68 + 0x60)`
   — i.e. byte at entity-array base + `0x470`. If it stays 0 across
   Down/Up/Left/Right taps, (b) is confirmed live: the D-pad never
   reaches the entity.
2. **Struct entry 0 state:** value byte at `[u32[0x03003060]] + 0`, data
   pointer at `+0x18`, timer at `+0x1c`, flags at `+3..+6`. If the value
   byte reads 0 after the first frame, the entry died after record 1
   (the 0x80 kill path) — confirming the program never reaches the 0xfd
   records. If it reads 1 with the data pointer advancing, note the
   pointer: if it never passes `0x08671638 + 468` (record 14), the 0xfd
   records are never reached.
3. **CX/CY** (`[[0x02000398]]` +3/+4) after each tap — the ground truth
   for whether the cursor moved.
4. **VAR96** (`0x020039F0`) after a Left/Right tap that exits the map —
   to pin the close mechanism (§5): if it reads 1 (nonzero) at the exit,
   the close is a var96-nonzero write from a path this pass did not
   trace; note the pc at the same moment.

---

## 5. Open items

1. **The var96-nonzero writer that closes the map on Left/Right.**
   The 0xa2 handler sets VAR96=0 (keeps the map open); the fragment RETs
   when var96 != 0. No writer to VAR96=1 was found in the record program,
   the UI state machine (`0x08004548`), or the 0xa2 callees
   (`0x0800ea24`, `0x08009f48`). Candidates not yet traced: the main-loop
   functions `0x0800f7b4` / `0x0800b274` (called every frame after the
   per-frame driver), or a D-pad edge path in the input handler that runs
   outside PLAYERLOOP. Live read (4) in §4.4 pins it.
2. **Stale entry flags/pointers.** Op 0x13 does not initialise
   `[entry+3..+6]` / `[entry+8..+0x13]`; their live values decide how many
   records the program survives. Live read (2) in §4.4 settles it.
3. **FLAG19-bit2 variant pointer `0x08671650`** lands 24 bytes into the
   default blob (mid-record-1). Either the variant is a different
   sub-stream starting with the timer-set path, or the MAPFRAG variant
   mapping needs re-examination. Not the live variant; not pursued.
4. **The 0xa7 jump-table targets** (`0x0800de5c/0x0800de68/0x0800de74/
   0x0800de80`, for `[0x03002dfc]` = 1–2 / 3–4 / 5–6 / 7–8) set
   `[0x02000398]` (cursor-struct pointer) — the exact values were not
   decoded. They do not affect the verdict (they select which cursor
   struct the records write, not whether the D-pad moves it).

## 6. Corrections to prior reports (for the record)

- **MAPFRAG §1.1 / §8:** the fragment's BR wait loop exits when **var96
  != 0**, not when var96 == 0. The 0xa2 handler's VAR96=0 *sustains* the
  wait; a var96-nonzero write closes the map. The "var96==0 wait closes
  the map" phrasing is inverted.
- **MAPFRAG §1.3 / MAPNAV-native §215:** the struct updater is called
  from the **main loop** (`0x08000248`), not from the per-frame driver
  `0x08000984` (and not via `0x08000d30`, which is a no-op stub).
- **MAPFRAG §4 (blob decode):** the default blob `0x08671638` is **16
  records (556 bytes), not 5**. The 0xa3 sub-ops are `0xfe`/`0xff` in
  records 1–13 and `0xfd` only in records 14–16.
- **MAPFRAG §2.2 (0xa2 jump table):** the table targets are the u32 words
  at `0x0800e0a0` (`0x0800e0c0/0x0800e0c0/0x0800e0d4/0x0800e0d4/
  0x0800e0e8/0x0800e0c0/0x0800e0d4/0x0800e110`), not the branch targets
  capstone derives by decoding the table bytes as instructions.
- **MAPFRAG §6 leading hypothesis ("Down or Left then Right" to sel=3):**
  superseded — no D-pad sequence can move the cursor, because the
  direction byte is never set (§3). Do not grind the map screen live
  without a new theory; the live procedure in §4.4 is the next step.
- **Methodology note:** the first BL-caller scan in this pass used J2 =
  hw2 bit 11 and a 10-bit hw2 imm10, and missed callers (e.g. the
  `bl 0x0800645c` at `0x08000990`). The correct Thumb BL decode is J2 =
  **hw2 bit 12**, hw2 imm10 = **11 bits**; `mapret_p.py` validates 6/6
  against capstone. The 24-bit BL formula stands; the scan bug was in
  the *field extraction*, not the formula.

## 7. Probes

`mapret_a.py` (updater/tick/interpreter), `mapret_b.py` (0xa2/0xa7/0xa3
first pass — note: odd Thumb addresses desync capstone; re-done in
`mapret_c.py` with even addresses), `mapret_c.py` (0xa2/0xa3/0xfd),
`mapret_d.py` (0xa2 common exit), `mapret_e.py` (0xa1/0xa4/0xa5/0x9a/
0x8c), `mapret_f.py` (0xa2 exit tail, `0x0800ea24`, index-7 target),
`mapret_g.py` (handler 0x80, handler 0xa7, blob-consumption simulation),
`mapret_h.py` (handler 0x8c, 0xa7 jump table), `mapret_i.py` (per-frame
driver, first BL scan), `mapret_j.py` (driver callees), `mapret_k.py`
(updater caller region, first BL scan), `mapret_l.py` (entity velocity
`0x0800645c`), `mapret_m.py` (D-pad→velocity `0x08006508`),
`mapret_n.py` (callers of `0x08006508`/`0x0800631c`, direction writer
`0x0800b018`, fragment PLAYERLOOP scan), `mapret_o.py` (corrected BL scan,
first version), `mapret_p.py` (definitive BL scan, capstone-validated),
`mapret_q.py` (op 0x13 handler, 0xa7 jump table), `mapret_r.py` (BR
handler, fragment wait loop), `mapret_s.py` (0xfd tail, 0xfe handler),
`mapret_t.py` (UI state machine `0x08004548`, `0x08009f48`).
