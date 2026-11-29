# Scene-change trace: Lua-writable transition to 2.20

**Verdict: YES — a Lua-writable transition exists.** No RAM buffer or injected
script bytes are needed. Point the script PC at the existing ROM `RELOAD 20` op
in the sel-4 tail (`0x080669a6`) and set the opcode to `0x0d`; the game's own
interpreter runs it on the next frame, and the room-entry routine loads 2.20 and
hands control to 2.20's entry script. Static ROM analysis only; nothing below
touches the emulator, savestates, or the repo.

## 1. Native scene variables (not VAR13/VAR14)

| Quantity | Address | Size | Notes |
|---|---|---|---|
| Native scene | `0x03002c48` | u8 | What the RAM log reads (`log_ram_changes_sel.lua:39`) |
| Native subscene | `0x03001f58` | u8 | RAM log (`:40`) |
| VAR13 (scene copy) | `0x0200399d` | u8 | byte-var base `0x02003990` + 13 |
| VAR14 (subscene copy) | `0x0200399e` | u8 | byte-var base + 14 |
| VAR40 ("current subscene") | `0x020039b8` | u8 | byte-var base + 40, set at room entry |

Room-entry (`0x080009f8`, `0x08000a10`–`0x08000a18`) writes the scene to
**both** `0x03002c48` and VAR13, and the subscene to **both** `0x03001f58` and
VAR14. Writing the native scene/subscene bytes alone does **not** load a room
(no room data, entities, or tiles are loaded) — the room-entry routine must run.
So the transition is done by executing a `RELOAD`, not by poking the scene bytes.

## 2. The transition mechanism: room-entry, not a "pending" flag

There is **no pending-transition flag/variable** that the main loop polls.
`RELOAD` (op `0x0d`) and `LOAD` (op `0x0e`) load the room **synchronously,
inline**, by calling the room-entry routine directly:

- Op dispatch table: `0x08467434` (32-bit Thumb pointers, indexed by opcode).
- `RELOAD` handler `0x08001dbc`: `r0 = [0x03002c48]` (current scene),
  `r1 = [PC]` (operand byte = target subscene), `bl 0x080009f8` (room-entry),
  then `bl 0x0800ace4` / `bl 0x0800ad0c` (post-load entity-table rebuild).
  It does **not** set the yield flag and does **not** store an advance length.
- `LOAD` handler `0x08001df9`: `bl 0x080009f8` with `(scene operand, 0)`,
  then `strb 1, [0x0300001d]` (yield). LOAD loads scene N, subscene 0 only —
  it cannot reach 2.20 (subscene is hard-coded 0), so it is not the route here.

**Room-entry `0x080009f8` (the whole transition, `0x08000a04`–`0x08000a6c`):**
```
scene    -> [0x03002c48]  and VAR13   (0x08000a10/0x08000a12)
subscene -> [0x03001f58]  and VAR14   (0x08000a16/0x08000a18)
room entry = room_table[scene] + subscene*16   (room table base 0x08466944)
[0x03002c70] = room entry byte +10
[0x03002e00] = room entry byte +11
[0x03002c50] = [room entry + 0]   = the room's ENTRY SCRIPT pointer  (0x08000a5a)
[0x03000014] = 0                 (advance = 0)
[0x03000010] = 0                 (opcode = 0)
... then the full synchronous room setup (free/alloc entities, player spawn, ...)
```
The last three lines are the key: **room-entry replaces the script PC with the
new room's entry script and resets opcode/advance to 0**, so the interpreter
dispatches op `0x00` next, which advances the PC by `advance+1 = 1` and loads
the entry script's first opcode. This is why `RELOAD` does not loop and does
not need a PC advance of its own — the sel-4 tail's `CALL` after the `RELOAD`
is abandoned; the new room's entry script takes over.

## 3. Interpreter model (what runs the injected op)

- Script PC (u32) `0x03002c50` — points at the current op's **operand**
  (opcode address + 1). Current opcode (u8) `0x03000010`. Advance (u32)
  `0x03000014` (operand length). Yield flag (u8) `0x0300001d`
  (with companion `0x0300001c`).
- Per-frame script runner `0x08000d74`, called every frame by the per-frame
  step (`0x08000984` at `0x0800098c`): clears `[0x0300001d]`, then loops
  dispatching `table[[0x03000010]]` with `r0 = [0x03002c50]` until
  `[0x0300001d] != 0` (and `[0x0300001c] == 0`). So in 2.14 free roam the
  interpreter **is running every frame**; writing PC + opcode between frames
  is picked up on the next frame.
- Op `0x00` handler `0x08001530` = PC advance: `PC += [0x03000014]`, opcode =
  `[PC]`, `[0x03000014] = 0`, `PC += 1`. Handlers set `[0x03000010] = 0` and
  `[0x03000014] = operand length` to trigger it (e.g. op `0x2d` set-VAR stores
  3 into `[0x03000014]`, 0 into `[0x03000010]`).
- A second, context-based interpreter `0x08000dbc` also runs each frame but
  only if context slot 1 (`[0x030000a4]`, slots 0x54 bytes from `0x03000050`)
  is nonzero. In 2.14 free roam it should be inactive; verify
  `[0x030000a4] == 0` live before triggering (if nonzero, the two interpreters
  share the same PC/opcode globals and would interfere).

## 4. Lua recipe (test-only) — load 2.20 from 2.14

**Precondition:** live state is 2.14 free roam, no menu/dialogue open, no
cutscene running. The script writes **once** (guarded) — do not leave a
per-frame writer running, or it will re-trigger the reload every frame.

```lua
-- force_scene_220.lua  (test-only; BizHawk 2.10, "System Bus" domain)
local BUS = "System Bus"
local fired = false
while true do
  if not fired then
    -- (a) Liber-T unblock (liber214d §8); skip lines already set
    memory.write_u8(0x02003b30, 5, BUS)              -- VAR416 = 5
    local f = memory.read_u8(0x03002180, BUS)
    memory.write_u8(0x03002180, f | 0x80, BUS)       -- FLAG135 = 1 (read-modify-write)
    memory.write_u8(0x02003a0d, 2, BUS)              -- VAR125 = 2
    memory.write_u8(0x020039c8, 1, BUS)              -- VAR56 = 1 (already set)
    -- (b) Trigger the existing ROM RELOAD 20 op at 0x080669a6.
    --     PC points at its operand (0x080669a7 = 0x14 = 20).
    memory.write_u32_le(0x03002c50, 0x080669a7, BUS)  -- script PC
    memory.write_u8(0x03000010, 0x0d, BUS)           -- opcode = RELOAD
    memory.write_u32_le(0x03000014, 0, BUS)          -- advance = 0
    fired = true
  end
  emu.frameadvance()
end
```

**What happens on the next frame:** the per-frame runner dispatches `RELOAD`
with `r0 = 0x080669a7`, reads subscene `0x14` (20), calls
`room-entry(2, 20)`. Room-entry writes scene 2 / subscene 20 to the native
variables and VAR13/VAR14, loads the 2.20 room, and sets the script PC to
2.20's entry script **`0x0806b170`** (room entry at `0x08466b40`:
`script = 0x0806b170`, `roomdata = 0x0806d780`). The entry script then runs
(first bytes `1e 6b b2 06 08 1e ec b2 06 08 1e f0 bf 06 08 05 ...` — three
`CALL`s, the Lovedove prologue setup).

**Why no RAM buffer is needed:** the `RELOAD 20` op already exists in ROM at
`0x080669a6` (`0d 14`, verified bytes `... 0d 14 1e e5 3f 4b 08 ...` — the
`RELOAD 20` followed by `CALL 0x084b3fe5`). Pointing the PC at its operand
executes exactly the transition the normal flow performs.

**Timing:** one-shot; the transition lands on the next frame after the writes.
No hold / multi-frame request is needed — the writes persist in RAM until the
interpreter consumes them. Unload or stop the script after the scene changes.

**Verify afterward:**
- RAM log shows `scene = 2`, `subscene = 20` (`0x03002c48 = 2`,
  `0x03001f58 = 20`); VAR13 = 2, VAR14 = 20.
- VAR416 = 5 (`0x02003b30`), VAR125 = 2 (`0x02003a0d`), FLAG135 set
  (`0x03002180` bit 7).
- Script PC is now in the 2.20 entry script (`0x03002c50 ≈ 0x0806b170+`),
  and the Lovedove prologue is running. Save a named checkpoint immediately.
- Sanity: `[0x030000a4] == 0` (context slot 1 inactive) before triggering.

## 5. Liber-T unblock values — confirmed, no interference with the transition

| Value | Address | Check |
|---|---|---|
| VAR416 = 5 | `0x02003b30` (`0x02003990` + 416) | ✓ |
| FLAG135 = 1 | `0x03002180` mask `0x80` (flag 135 = byte 16, bit 7; word 65 + `0x46` = 135) | ✓ read-modify-write |
| VAR125 = 2 | `0x02003a0d` (`0x02003990` + 125) | ✓ |
| VAR56 = 1 | `0x020039c8` (`0x02003990` + 56) | ✓ already set |

These are exactly the values the real sel-4 case-5 tail sets before its
`RELOAD 20`, so 2.20's entry script sees the authentic post-Liber-T state.
No flag must be 0 for the transition, and VAR125 = 2 does not install a
different attr blob on 2.20 entry: the room-entry bytes the transition stores
(`[0x03002c70]` = room byte +10, `[0x03002e00]` = room byte +11) are
`0x20` / `0x10` for both 2.14 and 2.20, and the spawn fields (room bytes
12–15: `0a 0d 10 13`) are identical for 2.14 and 2.20. The only test-only
aspect is the grant itself (forced rather than earned via the menu); the
learned-word flag (FLAG135) makes the resulting state consistent.

## 6. Fallbacks — not needed

- **Savestate edit:** not required. The scene is stored in the savestate only
  insofar as the savestate holds full RAM (scene `0x03002c48`, subscene
  `0x03001f58`, script PC `0x03002c50` are all RAM), but patching a
  `.State` file is fragile and unnecessary given the Lua route above.
- **Hub-menu hook (`force_hub_menu.lua`, FLAG2/VAR15):** cannot reach 2.20.
  The hub menu offers only 2.1 / 2.4 / 2.8 / 2.10 / 2.12 / 2.14. 2.20 is not
  a hub choice, so this hook is not an alternative for this step.

## 7. Trace notes (for the record)

- `RELOAD` handler `0x08001dbc` disassembled from raw bytes (verified, not a
  capstone misread): no store to opcode/advance/yield. The PC advance after
  `RELOAD` comes from room-entry's PC reset (`0x08000a5a`–`0x08000a6c`), found
  by scanning all 37 `ldr` sites for the script-PC literal `0x03002c50`.
- Room table `0x08466944`; scene 2 subscene table `0x08466a00`; 2.14 entry
  `0x08466ae0` (script `0x08065c60`); 2.20 entry `0x08466b40` (script
  `0x0806b170`, roomdata `0x0806d780`).
- `0x08001458` (called by `RELOAD` with arg 1) is the generic flag-read
  helper (191 call sites; loads flag-array base `0x03002170`), not a
  transition function. `0x0800108c` (called by `RELOAD` and op `0x46`) rebuilds
  a per-room entity structure; it does not touch script state.
- Scripts: `lib5_a.py`–`lib5_t.py` in `~/workspace/hamtaro/` (dispatch table,
  `RELOAD`/`LOAD` handlers, room-entry, interpreter loops `0x08000d74` /
  `0x08000dbc`, opcode/advance/yield model, script-PC writer scan).
