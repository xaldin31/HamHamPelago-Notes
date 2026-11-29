# VAR130 re-audit report — Sandy Bay 4/1 cutscene A on RELOAD

**Date:** 2026-11-05
**Scope:** static-only re-audit. Base ROM `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`.
Tools: hamtools (`events.walk`), Capstone (Thumb, literal-pool-resolving disassembly).
**Barred from:** emulator, BizHawk, savestates, live game, repo. None touched.

**Headline: no missed gate was found.** Every link in the chain — entry script, cutscene A,
the TEXT routine, the TEXT op handler, RELOAD/LOAD/room-entry, the dispatcher, the
"played" marker — was re-dumped and re-verified against the ROM, and the prior
VAR130 trace stands as written. Cutscene A is unconditional when VAR130==1, and
nothing in the static code can prevent the "Oh yeah!!" TEXT from showing on a
RELOAD re-entry with VAR130==1.

The audit did produce **two genuinely new findings** that bear on how the live
evidence should be read (both in §5/§7): the script engine has **17 script contexts**
(slot 0..16), and `pc_diag` reads the **live/active context's** PC — so the "idle"
pc `0x084aa355` is the *shared* VAR96-wait spin loop, not the 4/1 main loop, and
the live pc readings cannot by themselves prove which context the entry script ran in.
That is the sharpest remaining lead for the live-vs-static gap, with concrete live
tests in §8.

Scripts used (all in `~/workspace/hamtaro/`): `r130_a.py`–`r130_l.py`.

---

## 1. Entry script 0x08084540 — confirmed, no branch, no missed op

Raw bytes `0x08084540..0x0808455a` (traced):

```
1e 12 46 08 08 | 1e 5d 46 08 08 | 1e 9c 52 08 08 | 1e 49 53 08 08 | 1e da 53 08 08 | 05
```

| addr | op | target |
|---|---|---|
| `0x08084540` | `0x1e` CALL | `0x08084612` entry machine |
| `0x08084545` | `0x1e` CALL | `0x0808465d` setup |
| `0x0808454a` | `0x1e` CALL | `0x0808529c` cutscene A |
| `0x0808454f` | `0x1e` CALL | `0x08085349` cutscene B |
| `0x08084554` | `0x1e` CALL | `0x080853da` cutscene C |
| `0x08084559` | `0x05` | (main-loop marker, see §3d) |

Five unconditional CALLs and nothing else — no `0x1d` SWITCH, no `0x29` BLOB-SEL,
no flag/var branch between them. **No missed gate here (traced).**

Scene-table confirmation (this audit caught and corrected its own misread — see note
below): the scene descriptors are **16 bytes** (entry at +0, roomdata at +4,
+8/+12 are packed non-pointer data, e.g. `0x10201f20` / `0x13100d0a`). Scene 4
array `0x08466d00`, stride 16: **4/1 entry = `0x08084540`**, 4/2 entry = `0x08086580`.
All 20 entries are valid code addresses. The prior trace's identification of
`0x08084540` as the 4/1 entry script is correct. (An 8-byte-stride read interleaves
descriptors and produces garbage "entries" such as `0x10201f20` — a trap for future
traces; the s4 trace's 16-byte stride was right.)

## 2. Cutscene A 0x0808529c–0x08085348 — full dump, one gate only

```
0x0808529c: op 0x30 VAR[130] == 1 -> 0x080852a7
0x080852a6: op 0x1f                      (END — return if VAR130 != 1)
0x080852a7: op 0x0b (operand u16 0x01df, byte 0x01)
0x080852ab: op 0x0b (operand u16 0x002c, byte 0x00)
0x080852af: op 0x0a (operand u16 0x00d6, byte 0x01)
0x080852b3: op 0x1e CALL 0x08085c36       (TEXT routine)
0x080852b8: op 0x2e WORDVAR[45]=40
0x080852bd: op 0x44
0x080852c5: op 0x10
0x080852cb: op 0x02
0x080852ce: op 0x3b
0x080852d1: op 0x13
0x080852d8: op 0x10
0x080852de: op 0x02
0x080852e1: op 0x10
0x080852e7: op 0x02
0x080852ea: op 0x10
0x080852f0: op 0x02
0x080852f3: op 0x13
0x080852fa: op 0x0f PLACE ent=15 tile=(0,0)
0x08085308: op 0x3e
0x0808530d: op 0x02
0x08085310: op 0x10
0x08085316: op 0x02
0x08085319: op 0x44
0x08085321: op 0x10
0x08085327: op 0x02
0x0808532a: op 0x3b
0x0808532d: op 0x2d VAR[130]=2
0x08085331: op 0x0b
0x08085335: op 0x1e CALL 0x084a9ff2
0x0808533a: op 0x2d VAR[230]=4
0x0808533e: op 0x1e CALL 0x080d00e4
0x08085343: op 0x1e CALL 0x08084659
0x08085348: op 0x1f
```

**Conditions before the TEXT CALL (`0x080852b3`): exactly one — `VAR[130]==1`.**
The two `0x0b` ops and the `0x0a` op were disassembled via the opcode dispatch table
(`0x08467434`): `0x0b` → handler `0x08001a21`, `0x0a` → handler `0x08001945`.
Both are fire-and-forget animation/sound dispatchers (3-byte operands: u16 table
index + 1 flag byte; table lookups, calls to `0x080e42bc`/`0x080e4330`/`0x080e4254`
/`0x080e57f0`, then set advance=3 / opcode=0). Neither reads a flag, a var, or
button state that could branch away, and neither yields. They cannot block the TEXT.
After the TEXT CALL returns, the path to `VAR[130]=2` (`0x0808532d`) contains no
branch op at all (`0x02`/`0x10`/`0x13`/`0x3b`/`0x3e`/`0x44` are animation ops,
`0x0f` is PLACE, `0x2e` is a word-var write). **No missed gate here (traced).**

The `VAR[130]` read was verified at the handler level (§2a): op `0x30` handler
(`0x0800330c`, aligned) reads the byte-var base `0x02003990` and indexes it by the
operand var id. For cutscene A the operand bytes are `30 00 82 00 01 00 a7 52 08 08`:
flag byte `0x00` (byte-var path), var id u16 `0x0082` = 130, value `0x01`, target
`0x080852a7`. So the script checks byte `0x02003990 + 130 = 0x02003a12` — **the
same byte `var130_diag` reads**. Op `0x2d` (VAR write) handler (`0x080031ac`) likewise
writes a single byte at `0x02003990 + id`. There is no byte-vs-word aliasing subtlety:
the word-var path (base `0x0201d0b0`) is taken only when the op's flag byte is
non-zero, and cutscene A's flag byte is `0x00`.

## 3. TEXT routine 0x08085c36 and the TEXT op handler — no silent skip

### 3a. TEXT routine

```
0x08085c36: op 0x1e CALL 0x084b3b8f
0x08085c3b: op 0x1a TEXT 0x08484940      (6 bytes: op, index 0x00, u32 text ptr)
0x08085c41: op 0x19
0x08085c44: op 0x1f
```

`0x084b3b8f` (the "shared native" named in the task — it is a *script* routine, reached
by CALL, not a native) is a short chain of CALLs/JUMPs (`0x084b80ef`, `0x084b80cf`,
`0x084b1e79`, `0x084b80ac`, `0x084b81ac`): portrait/actor setup for the TEXT. It
contains no flag/var test and no path that skips the following TEXT op. **No gate
here (traced).**

### 3b. TEXT op handler 0x080027a8 (full, literal-resolved)

State machine on the TEXT-state byte `[0x03000018]`:

- **state 0 → display (unconditional).** Looks up the text definition (44-byte entry
  in the table at `0x08464e30`, indexed by the op's index byte via `[0x03000600]`),
  calls the display routine `0x0800438c` with the entry's portrait/position fields,
  then sets `[0x03000604 + index]=1`, state `[0x03000018]=1`, `[0x0300001d]=1`
  (yield). **There is no early-return path from state 0.** If the script PC reaches
  the TEXT op with state 0, the text is displayed and the script parks there.
- **state 1 → advance bookkeeping** (copies the 4 operand bytes to `0x030005e8`,
  checks a per-frame byte at `[0x03002df8 + … + 0x38]`, calls `0x08004258`, sets
  state = index+2). Waits (no advance) while the dismiss condition is unmet.
- **state ≥ 2 → finish check.** Reads a "text finished" byte via the pointer table
  at `0x030005f0`; if it is 1, sets advance `[0x03000014]=5`, opcode
  `[0x03000010]=0` (advance past the 6-byte TEXT op), yield flag `[0x0300001d]=1`.
  If not finished, waits (no advance, no display change).

So the handler can *stall* (wait) but can never *silently skip* the text: the only
way past a TEXT op is through state 0 (display) first. **No missed gate here (traced).**

### 3c. The TEXT state cannot be "stuck" non-zero

The advance routine at `0x08001530` (invoked by the dispatcher whenever an op sets
an advance) does: `PC += advance`, reads the next opcode into `[0x03000010]`,
**resets the TEXT state `[0x03000018] = 0`**, clears advance, `PC += 1`. So the
TEXT state is reset to 0 on *every* op advance. A TEXT op is therefore always first
dispatched with state 0 (fresh) in its context. The hypothesis "the TEXT handler
starts in a non-zero state and skips the display" is **falsified (traced)** — the
reset is unconditional in the advance path.

### 3d. Op 0x05 (main-loop marker)

Handler `0x08001638`: sets `[0x0300001c]=0`, `[0x0300001d]=1` (yield),
`[0x03000010]=0` (opcode). It is a yield marker, not a jump. The 4/1 main loop head
is `0x08084559` (op `0x05`), `0x0808455a` NATIVE `0x08049835`, `0x08084561` op `0x21`,
`0x08084562` op `0x41` (selector → VAR[96]), then VAR96 dispatch (`==4` → exit,
`==2` → award, `==3` → learn, else SWITCH n=13), falling through to NATIVE
`0x0804988d`, flag checks, `JUMP 0x08084559`.

## 4. RELOAD / LOAD / room-entry — no bypass

- **RELOAD handler `0x08001dbc`:** reads the operand subscene and the current scene
  byte `[0x03002c48]`, calls room-entry `0x080009f8(scene, subscene)` unconditionally,
  then (scene 1..9 only) calls `0x08001458(1)` / `0x0800108c`, then `0x0800ace4` /
  `0x0800ad0c`. No branch that skips room-entry.
- **LOAD handler `0x08001df8`:** same shape; calls room-entry with
  (operand scene, subscene 0); sets `[0x0300001d]=1`. No bypass.
- **Room-entry `0x080009f8` (full, literal-resolved):** stores scene →
  `[0x03002c48]` and VAR[13], subscene → `[0x03001f58]` and VAR[14]; indexes the
  scene table at `0x08466944` (`array = table[scene]`, `descriptor = array +
  subscene*16` — confirming the 16-byte stride); reads descriptor bytes +10/+11
  into `[0x03002c70]`/`[0x03002e00]`; **sets the script PC `[0x03002c50] = [descriptor+0]
  (the entry script)**; sets advance `[0x03000014]=0`, opcode `[0x03000010]=0`;
  then entity-list teardown/setup, DMA setup, and roomdata-driven init. There is
  **no "room already visited" flag, no check that skips the entry script, and no
  jump to the main loop**. LOAD and RELOAD are identical in this respect (both CALL
  room-entry, which sets the PC to the entry script). **No missed gate here (traced).**

## 5. Script contexts — the one structural subtlety (NEW finding, traced)

The context switcher at `0x08000dbc` (found via the dispatch-table refs
`0x08000dac`/`0x08000fe8`) iterates the context array at **`0x03000050`**,
**17 slots (0..16), 0x54 bytes each; slot N base = `0x03000050 + N*0x54`**
(slot 0 `0x03000050`, slot 1 `0x030000a4`, slot 2 `0x030000f8`, …, slot 16
`0x03000590`). For each valid slot (saved PC at slot+0x00 ≠ 0) it saves the live
state (PC `[0x03002c50]` → slot0+0x00, opcode `[0x03000010]` → slot0+0x4c, advance
`[0x03000014]` → slot0+0x44, TEXT state `[0x03000018]` → slot0+0x4e, and the
`[0x0300001a]`/`[0x0300001c]`/`[0x0300001d]`/`[0x03001fac]` fields) into slot 0's
struct, then restores that slot's saved state into the live registers, so the
dispatcher runs that slot's next op. The loop runs slots 1..16 (`cmp r0, #0x10`).

**Consequence:** `pc_diag` reads the *live* registers (`0x03002c50` etc.), which hold
whichever context is currently swapped in — **not necessarily the room script
(slot 0)**. A pc reading is only attributable to the room script if slot 0 is the
active context at that sample. The injection precondition "ctx_slot1 `[0x030000a4]`
== 0" is exactly slot 1's saved PC (slot+0x00); it checks slot 1 is inactive.

**The "idle" pc `0x084aa355` is NOT the 4/1 main loop.** It is a shared routine:

```
0x084aa354: op 0x05
0x084aa355: op 0x30 VAR[96] == 0 -> 0x084aa354
0x084aa35f: op 0x1f
```

i.e. a spin loop: while VAR96==0, loop between `0x084aa354` (op 0x05) and the
VAR96 check; when VAR96≠0, fall through to END. This is the shared
"wait for a selector" park. The 4/1 main loop proper is at `0x08084559`–`0x080845db`
and JUMPs back to `0x08084559`, so a pc of `0x084aa355` means the executing script
is in the shared wait routine, not in the 4/1 main-loop head. **How the 4/1 main
loop reaches `0x084aa355` (which CALL/NATIVE transfers control there) was not
traced in this audit — open item (§7).** It matters because it decides whether
the "idle" readings are slot 0 parked in the wait loop or a *different* context
that `pc_diag` happened to sample.

**How to detect the active context live (§8):** read the saved PC at slot+0x00
for all 17 slots (`0x03000050 + N*0x54`) in the same frame as the live PC
(`0x03002c50`). The live PC belongs to the slot whose saved state was most
recently restored; slot 0's saved PC is the room script's PC when slot 0 is
swapped out. If the live PC is `0x084aa355` while slot 0's saved PC is in the
entry-script range, the entry script is running in slot 0 and `pc_diag` is
showing another slot.

## 6. "Played" marker census — VAR130 itself is the only marker

Writes inside cutscene A (`0x0808529c..0x08085348`): `WORDVAR[45]=40`
(`0x080852b8`), `VAR[130]=2` (`0x0808532d`), `VAR[230]=4` (`0x0808533a`). **No flag
write at all.** The CALLs after the TEXT (`0x084a9ff2`, `0x080d00e4`, `0x08084659`)
cannot gate cutscene A — it checks only VAR130. Whole-ROM census of `VAR[130]`
writers (op `0x2d`, 12 total): `0x0808462f`=1, `0x08084642`=3, `0x08084da3`=6,
`0x08084dfd`=7, `0x0808532d`=2 (cutscene A), `0x080853c6`=4, `0x080854f6`/`0x080855a5`=9,
`0x08085700`=10, `0x08086832`=8, `0x08087c37`=5, `0x08088486`=11. **None falls
inside any of the setup's eight called subroutines** (`0x084a9f14`, `0x080863ff`,
`0x080861f2`, `0x080862cb`, `0x080863d3`, `0x08085e31`, `0x084abe51`, `0x080861ef` —
each walked to its END; zero VAR130 writers inside). The setup therefore cannot
change VAR130 by script ops. The setup's sole caller is the entry script
(`0x08084545` CALL `0x0808465d` — the only referrer in the ROM), so the live setup
PCs prove the 4/1 entry script ran. The setup ends with a normal return
(`0x080847dc` VAR[40]=1, `0x080847e0` op `0x1f`). The entry machine (`0x08084612`)
was re-dumped: for VAR130=1 it writes nothing to VAR130 (only VAR[41]=0 and the
VAR437 housekeeping), then returns. **No separate "played" flag exists; VAR130=2
is the marker, and it is not set live (VAR130=1). No missed gate here (traced).**

Readers of VAR130 in the 4/1 entry region confirm the gating is exactly as traced:
cutscene A reads `==1` (`0x0808529c`), cutscene B reads `==3` (`0x08085349`),
cutscene C reads `==8` (`0x080853da`); the entry machine reads `==0`/`==2`
(`0x08084616`/`0x08084620`).

## 7. Conclusion — what the re-audit did and did not find

**No missed gate.** Re-dumped byte-by-byte and disassembled with literal resolution:
entry script (§1), cutscene A and its pre-TEXT ops (§2), the TEXT routine and the
full TEXT-op state machine including the advance-time state reset (§3), RELOAD /
LOAD / room-entry (§4), the dispatcher and context switcher (§5), and the
"played"-marker census (§6). In every case the prior VAR130 trace is confirmed.
Statically, a RELOAD re-entry into 4/1 with VAR130=1 **must** run cutscene A and
**must** display the "Oh yeah!!" TEXT (TEXT 0x08484940) and park on it until A is
pressed, after which VAR130 becomes 2.

The live observation (entry script runs through the setup to the idle pc, no TEXT,
VAR130 stays 1) is therefore **not explained by any static gate**. The remaining
explanations are live-state, not static-code:

- (a) **Context misattribution (most testable).** `pc_diag` reads the live/active
  context's PC. If the entry script is running in slot 0 while `pc_diag` samples
  a different slot parked at the shared wait loop `0x084aa355`, the readings would
  look exactly like the observed ones *even if* slot 0 were parked at the TEXT —
  except the TEXT would still be visible on screen, and it is not. So (a) alone
  does not explain the missing *visible* dialogue; it only explains the pc
  readings. Still, it must be ruled out before any other conclusion, because it
  decides whether the pc trace is even evidence about the room script.
- (b) **A transient VAR130 ≠ 1 at the op-0x30 instant.** The per-frame diag reads
  VAR130=1, but the entry script's op `0x30` executes once, between diag samples.
  Something would have to set VAR130 ≠ 1 and restore it within one frame. No
  script op in the entry path can do this (§6); a *native* called from the setup
  could write byte `0x02003a12` directly and would be invisible to the script-op
  census. This is provisional and unproven — it is the only remaining
  static-invisible mechanism.
- (c) **The RELOAD injection corrupting dispatcher/context state.** The injector
  sets PC/opcode/advance but does not touch the context call stack (context
  struct +0x04..+0x44 region) or the yield flags. A stale call stack cannot
  prevent reaching the TEXT (the TEXT precedes any END in cutscene A), so this
  is unlikely to be the cause, but the stack state after an injection was not
  verified. Provisional.

## 8. Live tests to run (for the parent agent — static work cannot do these)

1. **Context-aware diag.** Extend the per-frame diag to read, in one frame: live
   PC `0x03002c50`, opcode `0x03000010`, advance `0x03000014`, TEXT state
   `0x03000018`, flags `[0x0300001c]`/`[0x0300001d]`, VAR130 `0x02003a12`, **and
   the saved PC at slot+0x00 for all 17 slots (`0x03000050 + N*0x54`,
   N=0..16)**. After a RELOAD 1, log every frame. Decisive datum: whether the
   live PC ever reads `0x0808529c` (cutscene A entry) or `0x08085c3c` (TEXT
   operand). If it never enters cutscene A, the entry script's CALL chain is
   broken live (contradicting §1 — then inspect the call stack, test 3). If it
   enters cutscene A and exits within one frame, VAR130 was ≠ 1 at that instant
   (then test 2).
2. **VAR130 write watch.** Log every write to byte `0x02003a12` (VAR130) for the
   frames spanning a RELOAD (a per-frame read is too coarse if the value flickers
   within a frame). If a write to ≠ 1 lands between the entry machine and
   cutscene A, identify the writer by correlating the frame with the native
   calls in the setup path.
3. **Call-stack / context sanity after injection.** Before and after a RELOAD
   injection, dump the active context struct (`0x03000050` + the slot's 0x54
   bytes, especially the +0x04..+0x44 call-stack region) and the live
   `[0x0300001c]`/`[0x0300001d]`. If the stack holds stale return addresses from
   before the injection, the entry script's returns will misbehave (this would
   show up *after* the TEXT, not before it — so a clean stack would rule this
   out as the cause).
4. **Control: natural re-entry.** Enter 4/1 naturally (world map → Sandy Bay →
   4/0 hub → RELOAD 1 → 4/1) with the context-aware diag running, instead of the
   PC injection. If the TEXT appears on the natural entry but not on the injected
   one, the injection itself is disturbing dispatcher/context state, and the
   entry-script path is exonerated. (The original session's r313 showed the TEXT
   on a natural first entry, which already points this way — provisional.)

## Open items

- The path from the 4/1 main loop (`0x08084559`) to the shared wait loop
  (`0x084aa355`) is untraced — which CALL/NATIVE transfers control there, and in
  which context. Needed to interpret "idle" pc readings.
- Whether any native called from the 4/1 setup path writes byte `0x02003a12`
  (VAR130) directly. A native-level census of the setup's callees was not done.
- The exact contents/layout of the 0x54-byte context struct beyond the fields the
  switcher touches (notably the call stack at +0x04..+0x44) — inferred, not decoded.
- (Correction note for future traces) Scene descriptors are 16 bytes, not 8;
  an 8-byte read interleaves descriptors. The s4/s42/VAR130 room labels are
  unaffected (they used the 16-byte stride), but any new table-driven trace
  should use stride 16.

## Files

- Report: `~/workspace/hamtaro/var130_reaudit_report.md` (this file)
- Audit scripts: `~/workspace/hamtaro/r130_a.py` … `r130_l.py`
- No repo, emulator, or savestate files were modified.
