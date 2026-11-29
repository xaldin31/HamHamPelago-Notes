# FLAG390 — the call-stack / END-RET question (static trace, 2026-11-07)

**Verdict up front: the stale-RET hypothesis is CLOSED.** The byte at
`0x080c0ace` is **op 0x01 (END), not a RET**. Its handler (`0x08001568`)
writes two state bytes and never touches the call stack, the depth counter,
or the PC — there is no pop at all. The true RET is op `0x1f` (handler
`0x08002af8`), which appears **nowhere** on the live path. On top of that,
the call stack is **empty (depth 0)** when the END executes: every CALL on
the path is balanced by a RET-terminated callee. And even the fallback
("execution resumes at the dispatcher after the END") fails: after the END,
PC = `0x080c0acf` but OPCODE stays stale at `0x01`, so subsequent step calls
re-dispatch the no-op END forever; the dispatcher bytes are never fetched as
opcodes. FLAG390 cannot be reached by this mechanism. The residual
uncertainty flagged in `flag390_how_set_2026-11-07.md` §7(a) is resolved
against it.

Probes: `cs_a.py`–`cs_h.py` in `~/workspace/hamtaro/`.
Prior work reused: `flag390_wait_handler_2026-11-07.md` (probes `fh_a`–`fh_j`),
`flag390_how_set_2026-11-07.md` (probes `f390_j`–`f390_v`).

## 1. The opcode table, and END (op 0x01) vs RET (op 0x1f)

The script engine's opcode handler table is at **`0x08467434`** (entries carry
the Thumb bit; found by `cs_a.py` matching 10/11 known handlers in opcode
order). Relevant entries:

| op | handler | role |
|---|---|---|
| `0x00` | `0x08001530` | fetch next opcode (PC += ADVANCE; OPCODE = [PC]; PC += 1; ADVANCE = 0) |
| **`0x01`** | **`0x08001568`** | **END — see below** |
| `0x02` | `0x08001580` | WAIT (countdown in `0x0300001a`; sets byte_1d = 1) |
| `0x0c` | `0x08001d78` | JMP (PC = operand u32) |
| `0x1c` | `0x080029bc` | NATIVE |
| `0x1d` | `0x080029fc` | SWITCH (index u16 at `0x03001fac`, 1-based; index 0 = fall through) |
| `0x1e` | `0x08002a70` | CALL (pushes [PC], depth++) |
| **`0x1f`** | **`0x08002af8`** | **RET — pops CALLSTACK[depth], PC = popped value** |
| `0x21` | `0x08002c60` | PLAYERLOOP (frame yield) |
| `0x24` | `0x08002e10` | MENU (builds the menu natively; no stack use) |
| `0x28` | `0x080030a0` | SEL (reads input CELL → selector `0x03001fac`; no stack use) |

### op 0x01 handler (0x08001568) — the whole handler, all 7 instructions

```
0x08001568: ldr  r1, [pc, #0xc]   ; r1 = 0x0300001c
0x0800156a: movs r0, #0
0x0800156c: strb r0, [r1]         ; [0x0300001c] = 0
0x0800156e: ldr  r1, [pc, #0xc]   ; r1 = 0x0300001d
0x08001570: movs r0, #1
0x08001572: strb r0, [r1]         ; [0x0300001d] = 1
0x08001574: bx   lr
```

It writes **0 to byte `0x0300001c`** and **1 to byte `0x0300001d`**, then
returns. It does not read `0x03002c00` (call stack), `0x03002be0` (depth),
or `0x03002c50` (PC). **It cannot pop a return address, stale or otherwise.**
The byte at `0x080c0ace` is `0x01`, so the FLAG672 path ends in this handler,
not in a RET.

### op 0x1f handler (0x08002af8) — the real RET

```
0x08002af8: ldr  r3, [pc, #0x20]   ; r3 = 0x03002c50 (PC)
0x08002afa: ldr  r2, [pc, #0x24]   ; r2 = 0x03002c00 (CALLSTACK)
0x08002afc: ldr  r1, [pc, #0x24]   ; r1 = 0x03002be0 (DEPTH)
0x08002afe: ldrb r0, [r1]          ; r0 = DEPTH
0x08002b00: subs r0, #1
0x08002b02: strb r0, [r1]          ; DEPTH--
0x08002b04: lsls r0, r0, #0x18
0x08002b06: lsrs r0, r0, #0x16     ; r0 = (DEPTH-1) * 4
0x08002b08: adds r0, r0, r2
0x08002b0a: ldr  r0, [r0]          ; r0 = CALLSTACK[DEPTH-1]
0x08002b0c: str  r0, [r3]          ; PC = popped value
0x08002b0e: ldr  r1, [pc, #0x18]   ; ADVANCE = 4
0x08002b10: movs r0, #4
0x08002b12: str  r0, [r1]
0x08002b14: ldr  r1, [pc, #0x14]   ; OPCODE = 0
0x08002b16: movs r0, #0
0x08002b18: strb r0, [r1]
0x08002b1a: bx   lr
```

Note: **no underflow check**. At depth 0 it would decrement to `0xff`,
read `CALLSTACK[0x3fc]` (slot 255 — stale/garbage), and set PC to that.
This matters only if an op `0x1f` ever executes at depth 0; none does on
the live path (§4).

### op 0x1e CALL handler (0x08002a70) — push semantics

Copies the 4-byte target operand into the OPERANDS buffer (`0x030005e8`);
if the target u32 is `<= 0xf` it is an index into the routine table at
**`0x03002ba0`** (table[target] replaces the operand), otherwise it is a
direct ROM address. Then:

```
r0 = DEPTH; DEPTH = r0 + 1
CALLSTACK[r0] = [PC]        ; push the return address (the command after the CALL)
PC = target
ADVANCE = 0; OPCODE = 0
```

So CALL pushes the address of the command following the CALL, and the
matching RET pops exactly that slot. A CALL is balanced iff its callee
reaches an op `0x1f` (or the script ends / the scene changes first).

## 2. The step loop: what bytes 0x0300001c / 0x0300001d mean

The engine's step function is at **`0x08000d74`**, called once per driver
invocation (single BL caller at `0x0800098c`, inside the per-frame driver at
`0x08000984`):

```
0x08000d74: push {r4, lr}
0x08000d76: [0x0300001d] = 0                    ; clear "round done"
0x08000d7c: r4 = handler table 0x08467434
0x08000d7e: r1 = OPCODE; handler = table[OPCODE]
0x08000d86: r0 = [PC]; call handler
0x08000d90: if [0x0300001d] == 0: goto 0x08000d7e   ; dispatch next opcode
0x08000d98: if [0x0300001c] != 0: goto 0x08000d7e   ; ... unless told to continue
0x08000da0: return                                  ; else end this step
```

- **byte `0x0300001d`** = "end this dispatch round" (1 = stop now).
- **byte `0x0300001c`** = "keep dispatching after the round ends"
  (1 = loop again, 0 = return from the step function).

Handlers that yield for a frame set byte_1d = 1 and leave byte_1c = 1 (or
set it): **op 0x04** (`0x08001620`) writes byte_1c = 1, OPCODE = 0;
**PLAYERLOOP** (op `0x21`) sets byte_1d = 1 while its frame condition is
unmet, and clears OPCODE when the condition is met so the next dispatch
fetches the following command; **WAIT** (op `0x02`) sets byte_1d = 1 and
clears OPCODE when its countdown (`0x0300001a`) reaches 0.
**OP05** (op `0x05`, `0x08001638`) writes byte_1c = 0, byte_1d = 1,
OPCODE = 0 — "end the step here; resume next frame by fetching the next
command" (this is the yield idiom used at the top of the 6/14 main loop and
inside the wait handler at `0x080c0a97`).

**Op 0x01 (END) writes byte_1c = 0, byte_1d = 1, and does NOT clear
OPCODE.** That is the whole difference from OP05, and it is decisive (§6).

Scene-load (`0x080009f8`, the RELOAD/LOAD path) resets `ADVANCE = 0`,
`OPCODE = 0`, and `PC = entry` — so a script restarts cleanly at its entry
on re-entry regardless of any stale OPCODE/PC.

## 3. The live path, with the call stack simulated

Live state assumed (current save): VAR197 == 1, FLAG412 == 1 (Forked Branch
done), VAR19 == 0, Hamscope selected (menu item 11), FLAG672 set by the
wait-spin native. Depth starts at 0 on room entry (the entry CALLs are
balanced; see below).

| step | address | command | stack effect | depth after |
|---|---|---|---|---|
| entry | `0x080c002c` | CALL `0x080c0386` (setup) | push ret `0x080c0031` | 1 |
| entry | `0x080c0386`… | …RET at `0x080c03a7`/`0x080c03b0` | pop | 0 |
| entry | `0x080c0031` | CALL `0x080c010f` (setup) | push ret `0x080c0036` | 1 |
| entry | `0x080c010f`… | …RET at `0x080c0385` | pop | 0 |
| main loop | `0x080c0036` | OP05 / PLAYERLOOP / OP41 / BR / op 0x28 / SWITCH n=5 | none (no stack use) | 0 |
| main loop | `0x080c0065` | SWITCH n=11 → SEL=7 → `0x080c05f3` | none (JMP-like) | 0 |
| SEL=7 | `0x080c05f3` | BRs (VAR197==1: none taken); BRFLAG flag412==1 → `0x080c0647` | none | 0 |
| SEL=7 | `0x080c0647` | CALL `0x084a9eee` (menu helper) | push ret `0x080c064c` | 1 |
| SEL=7 | `0x084a9eee`… | …RET at `0x084a9ef4` | pop | 0 |
| SEL=7 | `0x080c064c` | MENU 12-item | none (no stack use) | 0 |
| SEL=7 | `0x080c0656` | SWITCH n=12 → item 11 → `0x080c09d5` (Hamscope) | none | 0 |
| Hamscope | `0x080c09d5` | BR var19==3 — not taken (VAR19==0) | none | 0 |
| Hamscope | `0x080c09f3` | CALL `0x084acddc` | push ret `0x080c09f8` | 1 |
| Hamscope | `0x084acddc`… | …RET at `0x084ace26` | pop | 0 |
| Hamscope | `0x080c09f8` | JMP `0x080c0a1b` | none | 0 |
| Hamscope | `0x080c0a1c` | CALL `0x080be412` | push ret `0x080c0a21` | 1 |
| Hamscope | `0x080be412`… | …RET at `0x080be41c`/`0x080be424` | pop | 0 |
| Hamscope | `0x080c0a21` | CALL `0x084af795` | push ret `0x080c0a26` | 1 |
| Hamscope | `0x084af795`… | …RET at `0x084af7c4` | pop | 0 |
| Hamscope | `0x080c0a26`… | BR var19==3 (not taken) → op 0x10, JMP `0x080c0a41` → op 0x09 ×3, op 0x10, SETWORDVAR var38/var39 | none | 0 |
| wait handler | `0x080c0a72` | CALL `0x080c10f5` (beehive helper) | push ret `0x080c0a77` | 1 |
| wait handler | `0x080c10f5`… | …RET at `0x080c112c` | pop | 0 |
| wait handler | `0x080c0a77`… | op 0x0f, op 0x39, op 0x13, FLAG672=0, FLAG688=0, OP05, NATIVE `0x0802db8d` (spin), BRFLAGs → FLAG672 path | none | 0 |
| FLAG672 path | `0x080c0aba` | NATIVE `0x0802dd09` | none | 0 |
| FLAG672 path | `0x080c0ac0` | NATIVE `0x0802ded1` | none | 0 |
| FLAG672 path | `0x080c0ac9` | op 0x28 (SEL) | none | 0 |
| FLAG672 path | **`0x080c0ace`** | **op 0x01 END** | **none — no pop** | **0** |

**Stack depth at the END is 0. There is nothing on the stack to pop.**

The VAR19==3 variant of the Hamscope branch (CALL `0x084ac99a` at
`0x080c09fd`-path, CALL `0x084acff2`) is also balanced — both callees end
only in op `0x1f` — so depth is 0 at the wait handler in that variant too.

### Callee terminal census (all 10 CALL targets on the path)

Every callee's reachable terminal set (DFS, no call-following) contains
**only op `0x1f` (RET)** — no op `0x01` (END), no RELOAD/LOAD, no TERM:

| callee | RET sites |
|---|---|
| `0x080c0386` (entry setup) | `0x080c03a7`, `0x080c03b0` |
| `0x080c010f` (entry setup) | `0x080c0385` |
| `0x084a9eee` (menu helper) | `0x084a9ef4` |
| `0x084acddc` | `0x084ace26` |
| `0x080be412` | `0x080be41c`, `0x080be424` |
| `0x084af795` | `0x084af7c4` |
| `0x084ac99a` (VAR19==3 path) | `0x084ac9b7` |
| `0x084acff2` (VAR19==3 path) | `0x084ad00f` |
| `0x080c10f5` (wait-handler helper) | `0x080c112c` |
| `0x080c112d` (FLAG688-path helper) | `0x080c1156` |

So no CALL on the path leaks a return address, and no callee ends the
script early. (The fh report's "END/RET" label for `0x080c10f5`'s terminator
is resolved: it is op `0x1f` at `0x080c112c`, a true RET.)

### Path scan (51 commands, main loop → END)

- op `0x1f` (RET) on the path itself: **NONE**.
- op `0x01` (END) on the path: **only `0x080c0ace`**.
- op `0x1e` (CALL) on the path: 6 sites (listed in the table above), all
  balanced.

## 4. MENU / SWITCH / SEL do not use the call stack

- **MENU (op `0x24`, handler `0x08002e10`)**: copies the 8 operand bytes
  into OPERANDS, resolves small values via the table at `0x03002ba0`, calls
  the native menu builder `0x080084dc`, stores the selection in
  `0x03001fac`. If `[0x03001f84] == 4` it sets ADVANCE = 9, OPCODE = 0
  (skip the menu); otherwise it sets byte_1d = 1 (yield until the menu
  closes). **No access to CALLSTACK / DEPTH / PC.**
- **SWITCH (op `0x1d`, handler `0x080029fc`)**: reads the switch index u16
  from **`0x03001fac`** (the selector written by SEL/MENU), 1-based;
  index 0 sets ADVANCE = 4n+1 and falls through; otherwise it copies the
  selected target into the OPERANDS buffer and sets PC to it (JMP-like).
  **No stack access.**
- **SEL (op `0x28`, handler `0x080030a0`)**: copies 4 operand bytes,
  resolves via the table, reads the byte at the resolved address, stores
  it as the selector u16 at `0x03001fac`, sets ADVANCE = 4, OPCODE = 0.
  **No stack access.**

So the menu dispatch that gets Hamscope selected cannot leave a return
address behind either. The only stack users on the whole path are the
CALL/RET pairs in §3, all balanced.

## 5. No resumption into the dispatcher after the END

After the END at `0x080c0ace` executes, the machine state is:

- PC = `0x080c0acf` (the fetch had already advanced PC past the opcode
  byte before dispatching the handler).
- OPCODE = `0x01` (stale — the op 0x01 handler does not clear it).
- byte_1c = 0, byte_1d = 1 → the step function returns.

On the next driver invocation the step function clears byte_1d and
dispatches `handler[OPCODE]` = `handler[0x01]` — the END handler again,
which sets byte_1c = 0, byte_1d = 1 and returns. **The script is stuck
re-executing the no-op END on every frame** until something external
resets the script state (scene re-entry via RELOAD/LOAD, which resets
PC/OPCODE/ADVANCE per §2). The dispatcher bytes starting at `0x080c0acf`
are never fetched as opcodes, because the dispatch loop only fetches a new
opcode when OPCODE has been cleared to 0 (by the fetch op itself, op 0x04,
OP05, or a JMP/CALL/RET that sets OPCODE = 0) — and no handler runs after
the END to clear it.

Even in the hypothetical case where OPCODE were somehow reset to 0, the
fetch at PC = `0x080c0acf` would read OPCODE = `[0x080c0acf]` = `0x00`,
dispatch the fetch op again, and then fetch OPCODE = `[0x080c0ad0]` =
`0x8d` — and `table[0x8d]` is `0x0866e444`, a data address (the handler
table proper ends at op `0x67`; entries `>= 0x68` are a different data
structure — ASCII, zeros, and `0x0866dxxx` pointers). Dispatching it would
jump into data in ARM mode (the pointer is even), i.e. a crash, **not** a
landing on the BR at `0x080c0b5f`. The dispatcher region is not valid code
when entered at `0x080c0acf`; its real command boundaries (the checks at
`0x080c0b37`, `0x080c0b47`, `0x080c0b54` and the BR at `0x080c0b5f`) have no
incoming edge from the region head — the byte immediately before the BR
(`0x080c0b59`) is an op `0x10` (6 bytes), so there is no fall-through
entry either, and the FLAG688 path's JMP to the tail (`0x080c0cf9`) goes
to the main loop, not back into the checks.

## 6. Verdict

**The stale-RET hypothesis is CLOSED, on three independent grounds:**

1. **Op 0x01 is not a RET.** The END at `0x080c0ace` writes two state
   bytes and never reads the call stack. There is no pop. The true RET
   (op `0x1f`) appears nowhere on the live path.
2. **The stack is empty at the END.** All six CALLs on the path (both
   VAR19 variants) are balanced by RET-terminated callees; depth is 0.
   There is nothing stale to pop — and a hypothetical op-`0x1f` RET at
   depth 0 would read `CALLSTACK[0x3fc]` (slot 255, garbage), not the
   dispatcher.
3. **No resumption into the dispatcher.** After the END, OPCODE stays
   stale at `0x01`, so the script re-executes the no-op END forever until
   scene re-entry; the dispatcher bytes are never fetched. Even a forced
   OPCODE reset would derail at `0x080c0ad0` (`0x8d`), not reach the BR.

**FLAG390 remains without any known set mechanism.** With the wait-handler
hypothesis dead (`flag390_wait_handler_2026-11-07.md`), the how-set census
negative (`flag390_how_set_2026-11-07.md`), and now the stale-RET
hypothesis closed, the remaining FLAG390 avenues are: (b) re-deriving the
world-map cursor-7 gate (is FLAG390 the only gate, or does area flag 70 /
VAR96=7 / something else also open it?), and (c) the live Hamscope test /
TAS route check (the TAS's single N=7 selection). If (b) shows FLAG390 is
the only gate and (c) cannot produce FLAG390=1, then FLAG390 is
unreachable in this ROM revision and Spat Tower first entry cannot be
verified by natural play — defeat_spat stays on the logic Victory proxy
with VAR209=3 as the statically-confirmed marker
(`var209_defeat_2026-11-07.md`).

**Do NOT re-run** the callee-terminal census, the path RET scan, or the
op-0x01 handler disassembly expecting a different result — all three are
complete and negative for the stale-RET hypothesis.

## 7. Probes (in `~/workspace/hamtaro/`)

| Probe | What it does |
|---|---|
| `cs_a.py` | Locates the opcode handler table (`0x08467434`) by matching known handlers |
| `cs_b.py` | First-pass disassembly of op 0x00/0x01/0x0c/0x1d/0x1e/0x1f/0x24 handlers |
| `cs_c.py` | Full CALL/RET/END handler disassembly with literal-pool resolution |
| `cs_d.py` | Literal readers of bytes `0x0300001c`/`0x0300001d`; MENU handler start |
| `cs_e.py` | PLAYERLOOP + WAIT handler disassembly; step-function BL callers |
| `cs_f.py` | 6/14 entry/main loop, SEL=7 menu region, Hamscope branch, wait handler |
| `cs_g.py` | SEL=7 handler path, Hamscope CALL inventory, callee terminal census, MENU/SEL handler stack audit |
| `cs_h.py` | SWITCH handler literals, scene-load reset check, path RET scan, dispatcher head bytes |

## 8. Key addresses (consolidated)

| Address | Meaning |
|---|---|
| `0x08467434` | opcode handler table (Thumb-bit-set entries) |
| `0x08000d74` | script step function (dispatch loop) |
| `0x08000984` | per-frame driver (single BL caller of the step function) |
| `0x080009f8` | scene-load (resets ADVANCE=0, OPCODE=0, PC=entry) |
| `0x08001530` | op 0x00 handler (fetch next opcode) |
| `0x08001568` | op 0x01 handler (END: byte_1c=0, byte_1d=1) |
| `0x08001580` | op 0x02 handler (WAIT, countdown `0x0300001a`) |
| `0x08001620` | op 0x04 handler (byte_1c=1, OPCODE=0 — continue) |
| `0x08001638` | op 0x05 handler (OP05: byte_1c=0, byte_1d=1, OPCODE=0 — yield, resume by fetch) |
| `0x08001d78` | op 0x0c handler (JMP) |
| `0x080029fc` | op 0x1d handler (SWITCH, index u16 at `0x03001fac`) |
| `0x08002a70` | op 0x1e handler (CALL: push [PC], depth++; small targets index table `0x03002ba0`) |
| `0x08002af8` | op 0x1f handler (RET: depth--, PC = CALLSTACK[depth]; no underflow check) |
| `0x08002c60` | op 0x21 handler (PLAYERLOOP, frame yield) |
| `0x08002e10` | op 0x24 handler (MENU, no stack use) |
| `0x080030a0` | op 0x28 handler (SEL → selector `0x03001fac`, no stack use) |
| `0x03002c50` | script PC |
| `0x03002c00` | script call stack (u32 entries) |
| `0x03002be0` | call-stack depth (byte) |
| `0x03002ba0` | small-target routine table (CALL/MENU/SEL/SWITCH operand resolution) |
| `0x03000010` | current OPCODE byte |
| `0x03000014` | ADVANCE (u32) |
| `0x0300001a` | WAIT countdown (u16) |
| `0x0300001c` | byte_1c: continue-dispatching flag |
| `0x0300001d` | byte_1d: end-this-dispatch-round flag |
| `0x03001fac` | selector u16 (SEL/MENU result; SWITCH index) |
| `0x030005e8` | operand buffer |
| `0x080c002c` | 6/14 entry (CALL setup ×2, then main loop) |
| `0x080c0036` | 6/14 main loop (OP05, PLAYERLOOP, OP41, SWITCH n=5, SWITCH n=11) |
| `0x080c05f3` | SEL=7 handler (VAR197 BRs, BRFLAG flag412 → `0x080c0647`) |
| `0x080c0647` | CALL `0x084a9eee` → 12-item MENU at `0x080c064c` (FLAG412==1 path) |
| `0x080c0656` | SWITCH n=12 → item 11 (Hamscope) → `0x080c09d5` |
| `0x080c09d5` | Hamscope branch (CALLs `0x084acddc` / `0x084ac99a` / `0x084acff2` / `0x080be412` / `0x084af795`, all RET-terminated) |
| `0x080c0a72` | wait handler (CALL `0x080c10f5`, OP05, NATIVE spin, BRFLAGs) |
| `0x080c0aba` | FLAG672 path (NATIVE, NATIVE, op 0x28, END) |
| `0x080c0ace` | **op 0x01 END — stack depth 0, no pop** |
| `0x080c0acf` | dispatcher region head (byte `0x00`; never fetched as an opcode) |
| `0x080c0b5f` | BR var197==1 → FLAG390 sub (no incoming edge) |
| `0x080c0d2b` | FLAG390 subroutine (FLAG390=1 at `0x080c103e`) |
