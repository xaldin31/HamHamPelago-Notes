# SEL-5 / SEL-6 handler trace — 2/7 Sesam-E and 2/11 Blushie soft-locks

Static trace only. Read-only ROM. No emulator, BizHawk, savestate, or repo touched.
Date: 2026-11-09. ROM `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`
(MD5 `42cca53c94c0bb8e5146631945bf0cd9`; file offset = GBA addr − `0x08000000`).
Tools: hamtools (`events.py`, walker) + Capstone Thumb disassembly of the native
MENU implementation. Probes: `~/workspace/hamtaro/sel56_a.py` … `sel56_s.py`.

## Bottom line

Both soft-locks are the **same failure in the same place**: the script VM is parked
inside the native word-menu opcode (`MENU`, op `0x24`), at `MENU+1`, waiting for a
menu selection that can never arrive because the menu **never builds/displays**.
The script handlers themselves are correct — they open the right menus, and the
menu→lesson links check out (Hamha → var107=2; Stickie → Blushie path). The block
is one level down, in the native menu state machine: modes 0/1/3 all refuse to run
while a "UI busy" gate byte (`u8(u32(0x03002df8) + 0x38)`) is non-zero, and when the
gate is set mode 0 aborts without advancing, so the MENU re-runs mode 0 every frame
forever. The live state (VAR107=1, FLAG117=0, VAR419=0, FLAG130=0, Stickie learned)
does **not** gate either menu. The most likely reason the gate byte is set is the
**var15-router entry** (LOAD scene 2 → router skip → RELOAD 7/11) bypassing the
normal room-entry UI cleanup — both rooms were entered that way, while the one
working word menu (7/1, FLAG422) was entered by a normal world-map A-press. This
is therefore probably **not a vanilla bug in the SEL handlers**; it is an
entry-method artefact. The falsifiable live test and the workaround are in §Q4.

---

## Q1 — What code is at the stuck pcs

### The stuck instruction (both cases)

Both stuck pcs are **1 byte past the start of a `MENU` opcode** — i.e. the VM has
consumed the opcode byte and is executing/waiting inside the MENU op. This is not
a script spin-wait, not a BRFLAG, not a CALL that never returns. It is the native
MENU implementation (handler `0x08002e11`, see below) being re-invoked once per
frame while the menu is "active", with the script pc held at `MENU+1` until the
menu completes (mode 4), at which point the VM advances past the 10-byte MENU op.

| | 2/7 Sesam-E | 2/11 Blushie |
|---|---|---|
| Stuck pc | `0x0805dfb2` | `0x080627af` |
| MENU op at | `0x0805dfb1` (in cmdset, op `0x24`) | `0x080627ae` (in cmdset, op `0x24`) |
| MENU bytes | `24 04 26 ab 4a 08 54 ab 4a 08` | `24 06 f9 35 06 08 18 36 06 08` |
| Decoded | `MENU count=4 items=[1,2,3,4] items@0x84aab26 pred@0x84aab54` | `MENU count=6 items=[1,2,3,4,13,0] items@0x80635f9 pred@0x8063618` |

Free-roam pcs (`0x0805dba1`, `0x0806260e`) **are** command starts (op `0x41`),
so a parked pc at `MENU+1` (not a command start) is diagnostic of "inside MENU".

### 2/7 SEL-5 handler (Sesam-E) — entry `0x0805dfac` [high]

SEL SWITCH for 2/7 at `0x0805dbc7`: `SWITCH n=8 targets=[0x805deb4, 0x805def9,
0x805df4c, 0x805df86, 0x805dfac, 0x805dfd2, 0x805dffc, 0x805e026]` — SEL is
1-based into this table, so **SEL=5 → `0x0805dfac`**. Decoded:

```
0x0805dfac: CALL 0x84a9eee          ; OP45 wrapper (sets up word-menu context; see below)
0x0805dfb1: MENU count=4 items=[1,2,3,4] items@0x84aab26 pred@0x84aab54
            ^^^ stuck pc 0x0805dfb2 = this op + 1
0x0805dfbb: SWITCH n=4 targets=[0x805e11e, 0x805e363, 0x805e3e2, 0x805e447]
0x0805dfcd: JMP 0x805db9f            ; back to 2/7 main loop
```

Menu→lesson link confirmed [high]: item 1 (Hamha) target `0x0805e11e`:

```
0x0805e11e: CALL 0x84ad5f5
0x0805e123: CALL 0x84ac58d
0x0805e128: BR var107==2 -> 0x805e14f
0x0805e132: SETVAR var107=2        ; <-- the Sesam-E step-1 advance
```

This matches the prior route trace (SEL-5 → 4-item menu → Hamha → var107=2).
No var/flag gate precedes the MENU in this handler.

### 2/11 SEL-6 handler (Blushie) — entry `0x080627a8` [high]

SEL SWITCH for 2/11 at `0x0806263e`: `SWITCH n=8 targets=[0x8062709, 0x806270f,
0x806272a, 0x8062745, 0x8062760, 0x80627a8, 0x80627d7, 0x8062815]` — **SEL=6 →
`0x080627a8`**. Decoded:

```
0x080627a8: OP45  (6 bytes: 45 09 00 00 00 00)
0x080627ae: MENU count=6 items=[1,2,3,4,13,0] items@0x80635f9 pred@0x8063618
            ^^^ stuck pc 0x080627af = this op + 1
0x080627b8: SWITCH n=6 targets=[0x806296a, 0x8062992, 0x80629b4, 0x8062988, 0x80629fa, 0x8063048]
0x080627d2: JMP 0x806260c            ; back to 2/11 main loop
```

Menu→lesson link confirmed [high]: item 5 (word 13 = Stickie) target `0x080629fa`:

```
0x080629fa: CALL 0x84aef7a
0x080629ff: SEL=VAR419
0x08062a02: NATIVE 0x8049401
0x08062a0c: SWITCH n=3 targets=[0x8062a1a, 0x8062aa4, 0x8062b35]   ; VAR419=0 -> 0x8062a1a
0x08062a1a: CALL 0x80633c5; ... TEXT ...; BRFLAG flag130 sense=1 -> 0x8062a91
```

So with VAR419=0, picking Stickie (item 5) reaches the Blushie lesson path
(FLAG130 check at `0x08062a46`). The other items are inert (item 1/4 → CALL +
JMP back; item 2/3 → VAR419-gated TEXT/CALL; item 6 → CALL + JMP back).
No var/flag gate precedes the MENU in this handler either.

### The native MENU implementation (why pc parks at MENU+1) [high]

Opcode dispatch table `0x08467434`: op `0x24` (MENU) → handler `0x08002e11`;
op `0x45` → handler `0x08002eb9`. Thumb-disassembled (Capstone):

- **MENU handler (`0x08002e10`)**: reads count + items ptr + pred ptr from the
  script, resolves pointer-register indirection, then calls the menu state
  machine `0x080084dc(count, items, pred)` **once per invocation**. After the
  call it reads the menu **mode** (u16 at `0x03001f84`): if mode == 4 it resets
  mode to 0 and sets `[0x03000014]=9`, `[0x03000010]=0` (menu finished — the VM
  then advances pc past the MENU op); otherwise it sets `[0x0300001d]=1` (menu
  active) and returns **without advancing pc**. Hence a menu that never reaches
  mode 4 leaves pc at `MENU+1` forever.
- **Menu state machine (`0x080084dc`)**: mode u16 at `0x03001f84`, jump table at
  `0x08008528` (modes 0–6):
  - mode 0 (`0x08008544`) — **build**: filter items through the pred expression
    evaluator (`0x0800810c`, a recursive bytecode interpreter; see §Q2), build
    display entries, then set mode=1 (`0x08008804`: `ldr r1,=0x03001f84;
    movs r0,#1; b 0x8008b6e` → `strh r0,[r1]`).
  - mode 1 (`0x0800881c`) — display setup; then sets mode=2.
  - mode 2 (`0x08008870`) — **input wait**: reads buttons via `0x08009754`,
    moves cursor / selects.
  - mode 3 (`0x08008aec`) — close; sets mode=4.
  - mode 4 (`0x08008b70`) — exit/cleanup (return to MENU handler).
  - mode 5 (`0x08008b10`) — countdown on `[0x03007ac]`; mode 6 (`0x08008b1c`) —
    teardown after countdown.
- **The gate**: modes 0, 1 and 3 **all** begin with the same check —
  `ldr r0,=0x03002df8; ldr r0,[r0]; adds r0,#0x38; ldrb r0,[r0]; cmp r0,#0` —
  and if that byte is **non-zero** they branch straight to the mode-4 epilogue
  (`b 0x8008b70`) **without advancing the mode**. Mode 0 aborting this way is
  the soft-lock: mode stays 0, the MENU re-runs mode 0 every frame, the menu is
  never built, never displayed, and no input is ever read. This matches the
  observed symptoms exactly (no menu, B/X/D-pad dead, pc stuck, emulator running).

### OP45 (the pre-MENU setup) — not the blocker [high]

OP45 handler (`0x08002eb8`) only writes menu-context RAM: `[0x03002150]=op0`,
`[0x03001f48]=op1`, `[0x030021d4]=0`, `[0x030005e8]=op2/op3/op4` (a var read),
then `[0x03000014]=5`, `[0x03000010]=0`. It does **not** touch the menu mode
(`0x03001f84`) or the gate byte. Its operand is `09 00 00 00 00` at essentially
every word-menu site in the ROM (including the working 7/1 menu), so it cannot
explain the difference between working and broken menus. `CALL 0x84a9eee`
(2/7 SEL-5) is just `OP45; RET` — identical to the inline OP45 in 2/11 SEL-6.

---

## Q2 — What is each handler waiting for?

### The wait itself

Both handlers are waiting for **a word-menu selection** (D-pad + A to pick an
item, B to cancel) — that is the only thing the MENU op waits on; there is no
script-level `BRFLAG`/`BR var` spin-wait in either handler. The menu's input
mode (mode 2) is never reached, because the build (mode 0) never runs.

### The blocking condition: the gate byte [medium-high]

- **Condition**: `u8(u32(0x03002df8) + 0x38) == 0` is required for mode 0 (build),
  mode 1 (display) and mode 3 (close) to proceed. If it is non-zero, mode 0
  aborts to the epilogue without setting mode=1, and the MENU loops on mode 0
  forever.
- **Live value**: not directly readable by static analysis — **this is the one
  fact that must be confirmed live** (see the falsifiable test in §Q4). The
  deduction that it is non-zero in the stuck states is strong [medium-high]:
  if it were 0, mode 0 would build the menu (the preds evaluate to "show", see
  below) and mode 1 would display it, contradicting the observed "no menu".
- **What the byte is**: a field at offset `0x38` in a struct pointed to by the
  IWRAM pointer at `0x03002df8` (referenced by 16 native functions). Its exact
  semantic name is not recoverable statically [low]; by its role (checked by
  every menu mode before touching the UI) it is a **"UI/textbox busy" flag** —
  set while a dialogue box, cutscene, or other UI owns the screen. In the
  stuck states no textbox is visible, so the byte is **stale/spurious**, not
  reflecting a genuinely open dialogue.

### The live script state does NOT block either menu [high]

| Live value (given) | Relevance |
|---|---|
| VAR107=1 (2/7) | Expected pre-lesson value; the menu item-1 target sets it to 2. Not a gate — no branch on VAR107 precedes the MENU. |
| FLAG117=false (Sesam-E unlearned) | Expected; the lesson sets it later (on re-entry with var107=3). Not a gate. |
| VAR419=0 (2/11) | Expected; the Stickie target SWITCHes on it and VAR419=0 is the valid Blushie path (`0x8062a1a`). Not a gate. |
| FLAG130=false (Blushie unlearned) | Expected; checked only *after* picking Stickie (`0x08062a46`), not before the menu. Not a gate. |
| FLAG83=true (Stickie learned) | Required for Stickie to **appear** in the 2/11 menu (see pred below). Satisfied. |
| learned_count=23 | Irrelevant to these menus — the preds do not consult it. |

### The preds: the items DO show (so this is not a 0-item menu) [high]

The pred is a stream of u16 expressions evaluated by `0x0800810c` (recursive
bytecode: variable reads via `0x0800824c` — type `0x6000`=byte var
`0x02003990[]`, `0x8000`=word var `0x0201D0B0[]`, `0x2000`/`0x4000`=other
sources — plus operators AND/OR/ADD/SUB/`==`/`<`/`>=`/NOT and constants).
Decoded:

- **2/7 SEL-5** (pred `0x84aab54`, items `[1,2,3,4]`): first u16s are
  `0x1a00` ×9. `0x1a00` evaluates to constant **TRUE** (operator field
  `0x1A00` → `movs r5,#1` at `0x0800819e`). So **all 4 items show**.
- **2/11 SEL-6** (pred `0x8063618`, items `[1,2,3,4,13,0]`): u16s are
  `0x1a00, 0x1a00, 0x1a00, 0x1a00, 0x3e53, 0x5e53, …`. Items 1–4 are TRUE
  (show). Item 5 (Stickie, 13) uses `0x3e53`: type `0x2000`, low bits `0x53`
  = **83 = FLAG83 (Stickie)**. FLAG83 is true in this lineage, so **Stickie
  shows**. Item 6 (word 0, blank slot) uses `0x5e53` (type `0x4000`, index 83);
  its visibility is immaterial (empty slot).

So neither menu is empty after filtering. The "menu never displays" symptom
is therefore **not** a pred/0-item problem; it is the mode-0 gate abort.

### Can the waited-for condition ever be satisfied in this lineage?

The menu selection itself is satisfiable (the items are all present and the
picks are valid). The **gate byte** is the question: it will only clear if
whatever set it finishes or is cleared. If it was set by the var15-router entry
and nothing in 2/7/2/11 ever clears it, then **no** (it is a dead wait in this
lineage unless cleared manually — see §Q4). If it is set transiently by the
A-press interaction itself, it might clear on a later frame — but the parent
observed it stuck across seconds and multiple attempts, so in practice it does
not clear on its own [medium].

---

## Q3 — Shared cause?

**Yes — same opcode, same native handler, same gate, same stuck mode.**
[high]

- Both handlers are `OP45 + MENU + SWITCH` with the identical MENU op
  (`0x24`, handler `0x08002e11`) and the identical OP45 setup operand (`09`).
- Both park at `MENU+1` (the MENU op active, mode machine not reaching mode 4).
- Both have **no** script-level gate before the MENU; both menus' preds
  evaluate to "show" for the items that matter.
- The blocking mechanism is the same in both: the mode-0/1/3 gate byte at
  `[0x03002df8]+0x38`.

Differences (not causal): the 2/7 menu uses the shared pred `0x84aab54` (also
used by the working 7/1 menu) and 4 items; the 2/11 menu uses its own pred
`0x8063618` and 6 items including a `0` blank slot. Neither difference matters
— the pred is not the blocker in either case.

The control case sharpens the picture: the **working** 7/1 menu (8 items
`[1,2,3,4,10,48,47,13]`, Sesam-E at item 7, same pred `0x84aab54`, same OP45
via `CALL 0x84a9eee`) is reached through the 7/1 main-loop SWITCH n=13 branch
(`0x80c77e3`) and is **gated by `BRFLAG flag6 sense=1`** (`0x080c77e8`) — if
FLAG6==0 the menu is cleanly skipped (JMP back to the main loop), never
soft-locking. The 2/7/2/11 SEL handlers have no such gate, so a blocked menu
has no clean exit. But FLAG6 is **not** the cause of the 2/7/2/11 hang (those
handlers never test it); the cause is the native gate byte, and the most likely
reason it is set in 2/7/2/11 but not in 7/1 is the entry method (see §Q4).

---

## Q4 — Correct live trigger and next live step

### Verdict: the A-press is the correct trigger in both cases [high]

- **Sesam-E (2/7)**: A-press on the SEL-5 tile → 4-item menu → pick **item 1
  (Hamha)** → `0x0805e11e` sets **var107=2**. (The lesson FLAG117 itself fires
  on a later re-entry with var107=3, per the route trace — step 1 is only the
  var107 advance.)
- **Blushie (2/11)**: A-press on the SEL-6 tile → 6-item menu → pick **item 5
  (Stickie)** → `0x080629fa` → VAR419=0 path (`0x08062a1a`) → Blushie lesson
  (FLAG130). Tile entry alone correctly does nothing (the lesson is
  menu-triggered, not entry-triggered).

Do **not** keep A-pressing as-is — it re-enters the same blocked MENU. Do the
gate-byte check/clear first.

### Falsifiable live test (do this first — one shot, no state change)

From the 2/7 entry checkpoint (`sunny-27-var15-7-entry`, QS4) in free roam,
**before** pressing A, run a one-shot Lua (new filename) that reads and logs:

```
ptr  = memory.read_u32_le(0x03002df8)     -- gate struct pointer
gate = memory.read_u8(ptr + 0x38)         -- the mode-0/1/3 gate byte
mode = memory.read_u16_le(0x03001f84)     -- menu state-machine mode
```

- **If `gate != 0` in free roam**: the gate-byte hypothesis is **confirmed**,
  and the byte was already set on entry (supports the var15-router-entry
  explanation, since no menu/textbox is open). Proceed to the workaround below.
- **If `gate == 0` in free roam but `gate != 0` after the A-press soft-lock**:
  the A-press interaction itself sets the gate — different root cause (the
  A-press path sets a UI-busy flag that never clears); report the two readings
  and do not clear blindly.
- **If `gate == 0` both before and after, and `mode` reads 2**: the menu is in
  input-wait but not accepting input — the gate hypothesis is **refuted**; the
  next step is to read the word-menu cursor (`0x03004431`) and the item list
  (`0x03007b0`) while stuck.
- **If `mode` reads 0 while stuck**: consistent with the mode-0 gate abort
  (mode never advances past 0).

### Workaround / next live step (per lesson)

If `gate != 0` (expected), clear it with a one-shot Lua **before** the A-press
(the byte is stale — no textbox is open, so clearing it is safe; it is a
native UI flag, not a progression flag):

```
ptr = memory.read_u32_le(0x03002df8)
memory.write_u8(ptr + 0x38, 0)
```

then, in the same session:

- **Sesam-E**: pin off, A-press on the SEL-5 tile (14,13). Expected: the
  4-item menu appears; Down-tap (0.15 s) is not needed — item 1 (Hamha) is
  already the cursor default; press A. Expected: pc leaves `0x0805dfb2`,
  **VAR107 becomes 2**. If the menu appears but item 1 cannot be picked,
  read `0x03004431` (cursor) and report.
- **Blushie**: pin off, A-press on the SEL-6 tile (rows 8–9, cols 24–28).
  Expected: the 6-item menu appears; four quick Down taps (0.15 s each) to
  item 5 (Stickie); press A. Expected: pc leaves `0x080627af`, the Blushie
  cutscene TEXT appears, and **FLAG130 becomes true** (verify with a fresh
  one-shot read; a stale read shows 0).

If clearing the gate byte unblocks the menu, the hypothesis is confirmed and
both lessons become verifiable in this lineage. If it does **not** unblock it,
the gate hypothesis is refuted — re-read `gate`/`mode` after the clear attempt
and report the values (do not clear anything else).

### Why the gate is (probably) set: the var15-router entry [medium]

Both rooms were entered by holding var15 on the world map and pressing A
(LOAD scene 2 → router skip → RELOAD 7/11). The world-map A-press starts a UI
interaction; the router RELOAD jumps straight to the destination room,
bypassing the normal room-entry cleanup that would clear the UI-busy flag.
The one working word menu (7/1, FLAG422) was entered by a **normal** world-map
A-press (cursor to Spat Tower, no var15 holder), which runs the normal entry
path. Free-roam still works after a router entry because PLAYERLOOP/OP41 do
not consult the menu gate byte — only the MENU op does. This also explains why
the failure is identical in two different rooms with different menus: it is a
property of the entry, not of either SEL handler.

**Unreachability verdict if the gate cannot be cleared**: the lessons would
remain unreachable *by A-press in this lineage* only so long as the gate byte
stays set; the handlers, items, and picks are all valid, so there is no
script-level unreachability. The gate-byte clear (above) is the intended
unblock; failing that, a fresh (non-router) entry into 2/7/2/11 would be the
alternative, but no walking route into either room is currently open in this
lineage (2/11 Leg 2 resets to title; 2/7 walking entry unproven), so the
clear is the practical path.

---

## Q5 — Is this a vanilla bug? Patch sketch

### Verdict: probably NOT a vanilla bug in the SEL handlers [medium]

In vanilla play the player enters 2/7 and 2/11 by walking through tile exits,
which run the normal room-entry path (and presumably clear the UI state), so
these menus would open normally. The soft-lock arises from the **var15-router
entry method** (a test-harness artefact), not from a defect in the SEL-5/SEL-6
handlers — the handlers open the correct menus with the correct items and the
correct lesson links. No script-level patch to the handlers is needed or
indicated. (Contrast sel-9, where the handler itself calls the wrong
subroutine entry — a genuine vanilla defect with a 1-byte script fix.)

That said, if live testing confirms the gate byte is the blocker and it is set
by the router entry, a **native workaround patch** is possible. Design only —
**do not apply**:

### Sketch: disable the mode-0/1/3 gate checks in the menu state machine

The gate check in each mode is `cmp r0,#0; b<cond> exit`. Removing the exit
branch makes the mode proceed to build/display/close regardless of the stale
byte. Three sites (Thumb, file offset = GBA addr − `0x08000000`):

| Mode | Site (GBA) | Current bytes (file) | Patch | Effect |
|---|---|---|---|---|
| 0 (build) | `0x0800854e` | `00 d0` (`BEQ +0` → `0x08008552`) | file offset `0x854f`: `0xd0` → `0xe0` (`B +0`) | mode 0 always proceeds to build |
| 1 (display) | `0x08008832` | `00 d0` (`BEQ +0` → `0x08008836`) | file offset `0x8833`: `0xd0` → `0xe0` (`B +0`) | mode 1 always proceeds to display |
| 3 (close) | `0x08008af6` | `3b d1` (`BNE +0x3b` → `0x08008b70`) | file offsets `0x8af6–0x8af7`: `3b d1` → `c0 46` (`NOP`, `mov r8,r8`) | mode 3 always proceeds to close |

All three are needed for a complete workaround (mode 0 alone would let the
menu build and display, but mode 1's gate would then block display, and mode
3's gate would block closing). Total: 4 bytes changed across 3 sites.

**Cautions** (why this is a workaround, not a recommended fix): the gate exists
to keep a menu from opening while a textbox/cutscene owns the screen; removing
it could let a menu open over live dialogue in genuine vanilla situations and
corrupt the UI. The cleaner fix is at the entry level (clear the stale byte on
router entry, or enter via a path that clears it) — i.e. a test-harness fix,
not a shipped ROM patch. Do not ship the gate-removal patch in the randomizer
without a live test proving the menu behaves correctly over dialogue, and
prefer the one-shot Lua clear (§Q4) for verification work.

---

## Confidence and falsifiers

| Claim | Confidence | Falsifier |
|---|---|---|
| Stuck pcs are `MENU+1` (VM inside the MENU op, not a script spin-wait) | High | Find a command start at `0x0805dfb2`/`0x080627af` in the walker, or a `BRFLAG`/loop at those addresses. |
| 2/7 SEL-5 handler is `0x0805dfac`; item 1 (Hamha) → var107=2 | High | The 2/7 SWITCH n=8 table at `0x0805dbc7` would have to map SEL=5 elsewhere, or `0x0805e11e` would have to not set var107=2. |
| 2/11 SEL-6 handler is `0x080627a8`; item 5 (Stickie) → Blushie path (VAR419=0) | High | The 2/11 SWITCH n=8 table at `0x0806263e` would have to map SEL=6 elsewhere, or `0x080629fa` would have to not reach the FLAG130 check. |
| Both menus' items show (preds TRUE; Stickie shows via FLAG83) | High | A live read showing the built item list (`0x03007b0`) empty, or a pred evaluation returning 0 for these items. |
| MENU parks at `MENU+1` until mode 4; mode 0 abort on gate byte → infinite loop | High (mechanism) | A disassembly showing the MENU handler advancing pc without mode 4, or mode 0 setting mode=1 before the gate check. |
| Gate byte `[0x03002df8]+0x38` is non-zero in the stuck states | Medium-high | Live read of the gate byte == 0 while stuck (then see §Q4 refutation branches). |
| Gate byte set by the var15-router entry (not by the handlers) | Medium | Gate byte == 0 in free roam after a router entry, or gate byte != 0 after a *normal* entry into 2/7/2/11. |
| Not a vanilla bug in the SEL handlers | Medium | Reproduce the soft-lock after a normal (non-router) walking entry into 2/7 or 2/11. |
| Gate-removal patch sketch (bytes/offsets) | High (bytes verified) | Re-read the bytes at `0x0800854e`/`0x08008832`/`0x08008af6` — they are `00 d0` / `00 d0` / `3b d1`. |

## Files

- This report: `~/workspace/hamtaro/sel56_handler_trace_2026-11-09.md`
- Probes: `~/workspace/hamtaro/sel56_a.py` … `sel56_s.py` (18 probes; key ones:
  `sel56_a` handler linear decode, `sel56_b` SWITCH tables + pred tables,
  `sel56_e` MENU/OP45 handlers, `sel56_f/g/h` menu fn + pred evaluator,
  `sel56_k` mode jump table, `sel56_p` mode-0→1 advance, `sel56_r` 7/1 control
  case, `sel56_s` byte verification).
- Cited prior work (not re-traced): `sunny21_to_27_route_2026-11-07.md`,
  `sesame_lesson_2026-11-07.md`, `attr_npc_pinning_2026-11-09.md`,
  `word_lesson_audit_2026-11-08.md`, `sel9_fix_design_2026-11-09.md`.
