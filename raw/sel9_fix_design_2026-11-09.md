# Sel-9 ROM fix — design and verification (2026-11-09)

Static-only design of the 1-byte ROM fix for the sel-9 vanilla deadlock
(Sunny Peak 2.9 → 2.12 cannot complete). Read-only hamtools walk of the base
ROM; no emulator, no savestates, no repo edits. This report designs and
verifies the fix only — **it is NOT applied** (needs the user's decision).

- Prior trace: `~/workspace/hamtaro/sel9_fire_report.md` (2026-11-05,
  md5 b8376274990dda1b054d5589e3ff454a) — proved the deadlock mechanism and
  proposed the fix (§7). This report independently re-decodes every element
  of that mechanism with fresh probes and verifies the patch bytes, the
  reader/writer census, and the safety case.
- Probe scripts: `~/workspace/hamtaro/sel9_a.py` … `sel9_h.py` (md5s in §7).
- Reference patch (same defect class, same style): `HAMTAST_LESSON_PATCH` in
  `Archipelago/worlds/hamham_heartbreak/Rom.py` (1-byte value change,
  `07 00` → `02 00` at file offset 0x669d2).

## 1. Verdict

**What is broken.** The sel-9 handler (0x0806065b) CALLs the room-transition
subroutine at its **VAR96=0 entry (0x0806d884)** instead of its VAR96=1 entry
(0x0806d88d). The subroutine's first command sets VAR96=0, pre-loads 2.12's
graphics/maps, waits 190 frames, then CALLs the shared routine 0x084aa220 a
second time. That routine's tail is a spin-wait (`yield`; `BR var96==0 →
yield`) that only exits when VAR96 != 0. VAR96=0 and nothing can change it
(no background scripts in 2.9, player frozen, tile selector doesn't write
VAR96), so the handler **never reaches RELOAD 12** and the 2.9 → 2.12
transition deadlocks. The corrupted screen seen live is pre-loaded 2.12
graphics over 2.9.

**The exact patch (1 byte).**

| field | value |
|---|---|
| Instruction | CALL at GBA 0x080606a4 |
| File offset of changed byte | **0x606a5** (2nd byte of the 5-byte CALL) |
| Expected original byte | **0x84** |
| New byte | **0x8d** |
| Original CALL bytes | `1e 84 d8 06 08` → target 0x0806d884 (VAR96=0 entry) |
| Patched CALL bytes | `1e 8d d8 06 08` → target 0x0806d88d (VAR96=1 entry) |
| Effect | The transition subroutine now sets VAR96=1 instead of VAR96=0, so the shared routine's spin-wait exits at once and the handler reaches RELOAD 12. |

**Confidence: high.** Every element was re-decoded independently in this
pass (not taken on trust from the 2026-11-05 report): the handler, the
subroutine's two entries, the spin-wait, the byte values, and the
reader/writer census. The strongest single confirmation: the patched CALL
bytes (`1e 8d d8 06 08`) are **byte-identical to the working 2.12 sel-1 exit's
CALL at 0x08063c0e**, which calls the same VAR96=1 entry and completes with
RELOAD 9. The fix makes sel-9 use the exact same subroutine entry as a
known-working transition.

**Scope.** The fix is proposed gated to `full_shuffle` (Hamtast style), so
vanilla ROMs stay byte-identical outside the metadata block. Extending it to
all modes is a one-line gating change in Rom.py.

## 2. The sel-9 handler, decoded (0x0806065b)

Dispatch: 2.9's SWITCH n=15 at 0x0805f771 maps sel-9 → handler 0x0806065b
(ex29_2.9_exits_report.md §1). Full instruction stream (sel9_b.py):

| address | op | bytes | meaning |
|---|---|---|---|
| 0x0806065b | 0x31 | `31 00 6e 00 01 00 69 06 06 08` | BR var110>=1 → 0x08060669 (var110=0 only adds a FLAG251 clear) |
| 0x08060665 | 0x46 | `46 fb 00 00` | FLAG251=0 |
| 0x08060669 | 0x1c | `1c 91 99 04 08 02 00` | NATIVE 0x08049991 (extra `02 00`) |
| 0x08060670 | 0x41 | `41 01 60 00 ac 1f 00 03` | var96 = byte at 0x03001fac (SEL) → **var96=9** (sel-9 active) |
| 0x08060678 | 0x1c | `1c 65 74 01 08 01 2b 6e` | NATIVE 0x08017465 (extra `01 2b 6e`) |
| 0x08060680 | 0x0f | `0f 1e 01 71 50 00 ea ff 16 00 73 44 6b 08` | PLACE entity |
| 0x0806068e | 0x2e | `2e 22 00 60 00` | SETWORDVAR var34=96 |
| 0x08060693 | 0x2e | `2e 23 00 20 00` | SETWORDVAR var35=32 |
| 0x08060698 | 0x1e | `1e 20 a2 4a 08` | **CALL 0x084aa220 (1st)** — returns at once (var96=9, see §3) |
| 0x0806069d | 0x11 | `11 1e 00 00 00 00 00` | set entity animation |
| **0x080606a4** | **0x1e** | **`1e 84 d8 06 08`** | **CALL 0x0806d884 (VAR96=0 entry) — THE BUG** |
| 0x080606a9 | 0x46 | `46 b2 02 00` | FLAG690=0 |
| 0x080606ad | 0x33 | `33 00 d4 02 be 06 06 08` | BRFLAG flag724 sense=0 → 0x080606be |
| 0x080606b5 | 0x0b | `0b d4 00 00` | (undocumented op) |
| 0x080606b9 | 0x0c | `0c c2 06 06 08` | JUMP 0x080606c2 |
| 0x080606be | 0x0b | `0b cf 00 00` | (undocumented op) |
| 0x080606c2 | 0x0d | `0d 0c` | **RELOAD 12 → 2.12 (never reached in vanilla)** |
| 0x080606c4 | 0x29 | `29 6e 00` | SEL=var110 |
| 0x080606c7 | 0x1d | `1d 03 3a f7 05 08 ee 06 06 08 da 06 06 08` | SWITCH n=3 → wait-loop dispatch |

Notes on op 0x41: the kb (`hamtaro-hamham-modding/kb/event_scripts.md`)
does not document its semantics, but its operand layout is consistent across
140 var96 sites: `41 01 <var> 00 <ptr u16 LE> 00 03`, i.e. "var = byte at
0x03000000 + ptr". Here ptr = 0x1fac → 0x03001fac = SEL, so var96 = SEL = 9.
In the 2.12 wait loop the same op reads ptr 0x2c40 → 0x03002c40 (engine
subtype). The 2026-11-05 report's "VAR96=9 (0x41)" reading is consistent
with this layout.

The trigger: Tile-B north lookahead is 3 tiles (ROM tables 0x08467b98 /
0x08467ba8); sel-9 fires at feet row 6, cols 12–16, facing north — i.e.
walking north into (14,6) in 2.9 (sel9_fire_report.md §1).

## 3. The deadlock mechanism, re-decoded

### 3a. The transition subroutine (0x0806d884 / 0x0806d88d)

Two entry points, one shared body (sel9_c.py):

| address | op | bytes | meaning |
|---|---|---|---|
| 0x0806d884 | 0x2d | `2d 60 00 00` | **SETVAR var96=0** (sel-9's entry) |
| 0x0806d888 | 0x0c | `0c 96 d8 06 08` | JUMP 0x0806d896 |
| 0x0806d88d | 0x2d | `2d 60 00 01` | **SETVAR var96=1** (2.12 sel-1's entry) |
| 0x0806d891 | 0x0c | `0c 96 d8 06 08` | JUMP 0x0806d896 |
| 0x0806d896 | 0x1e | `1e a1 d8 06 08` | CALL 0x0806d8a1 (room setup: LZ77 loads + BLOBWRITE map patches) |
| 0x0806d89b | 0x1e | `1e a6 d9 06 08` | CALL 0x0806d9a6 (waits + 2nd CALL 0x084aa220) |
| 0x0806d8a0 | 0x1f | `1f` | RETURN |

The second subroutine (0x0806d9a6, sel9_d.py): wait 100 frames (`02 64 00`),
wait 90 frames (`02 5a 00`) — **190 frames total** — NATIVE 0x08049679,
**CALL 0x084aa220 (2nd)**, RETURN. The 190-frame wait is NOT the stall
(sel9_fire_report.md); the stall is the spin-wait in the 2nd CALL.

### 3b. The spin-wait tail of shared routine 0x084aa220 (sel9_e.py, sel9_f.py)

```
0x084aa2af: 05                          yield
0x084aa2b0: 30 00 60 00 00 00 af a2 4a 08  BR var96==0 -> 0x084aa2af
0x084aa2ba: 1f                          RETURN
```

Edges confirmed: 0x084aa2b0 → [0x084aa2ba, 0x084aa2af]. The routine only
returns when var96 != 0; while var96==0 it yields one frame per iteration
and re-tests, with no timeout.

### 3c. Why the spin never exits (vanilla)

1. Handler's op 0x41 sets var96=9 (SEL). 1st CALL 0x084aa220 returns at once.
2. CALL 0x0806d884 sets var96=0. Room setup runs, 190 frames elapse.
3. 2nd CALL 0x084aa220 hits the spin-wait with var96==0 → loops forever.
4. Nothing can set var96≠0 meanwhile: no background scripts in 2.9 (zero
   op-0x26 rooted in 2.9), the player is frozen during the transition, and
   the tile selector doesn't write VAR96. The handler never reaches RELOAD 12.

### 3d. The control case — 2.12 sel-1 (working reverse transition)

The 2.12 sel-1 handler (sel9_g.py) is structurally identical but calls the
VAR96=1 entry:

| address | op | bytes | meaning |
|---|---|---|---|
| 0x08063bf6 | 0x1e | `1e 08 ba 4a 08` | CALL 0x084aba08 |
| 0x08063bfb | 0x2e | `2e 22 00 20 00` | SETWORDVAR var34=32 |
| 0x08063c00 | 0x2e | `2e 23 00 80 00` | SETWORDVAR var35=128 |
| 0x08063c05 | 0x1e | `1e 20 a2 4a 08` | CALL 0x084aa220 (1st) |
| 0x08063c0a | 0x0b | `0b dd 00 00` | (undocumented op) |
| **0x08063c0e** | **0x1e** | **`1e 8d d8 06 08`** | **CALL 0x0806d88d (VAR96=1 entry)** |
| 0x08063c13 | 0x0d | `0d 09` | **RELOAD 9 → 2.9 (reached; completes)** |

With var96=1 the 2nd CALL's spin-wait exits immediately, and RELOAD 9 fires.
The sel-9 fix makes sel-9's CALL byte-identical to this working CALL.

## 4. Verification

### 4a. Byte checks (sel9_g.py, read directly from the base ROM)

- CALL bytes at file offset 0x606a4: `1e 84 d8 06 08` — opcode 0x1e (CALL),
  target u32 LE 0x0806d884. **Matches the expected original.**
- Byte at file offset 0x606a5 (target low byte): **0x84. Matches.**
- Patched bytes `1e 8d d8 06 08` decode to target u32 LE **0x0806d88d** — the
  VAR96=1 entry. **Matches the intended target.**
- 0x0806d88d bytes: `2d 60 00 01` = SETVAR var96=1. 0x0806d884 bytes:
  `2d 60 00 00` = SETVAR var96=0. **Both entries confirmed.**
- Patched CALL is byte-identical to the working 2.12 sel-1 CALL at file
  offset 0x63c0e (`1e 8d d8 06 08`). **Confirmed.**

### 4b. Caller census (whole-ROM, walker edges)

| target | callers | notes |
|---|---|---|
| 0x0806d884 (VAR96=0) | exactly 1 — sel-9 handler 0x080606a4 | After the fix: **zero** callers (dead code, harmless) |
| 0x0806d88d (VAR96=1) | exactly 1 — 2.12 sel-1 0x08063c0e | After the fix: **two** callers (sel-9 + 2.12 sel-1) |
| 0x084aa220 (shared routine) | 80+ callers ROM-wide | Shared transition helper; the fix does not touch it |

No other code calls either entry, so redirecting sel-9's CALL affects no
other transition.

### 4c. VAR96 reader/writer census (sel9_f.py, sel9_h.py)

The patched instruction is a CALL; it touches no var/flag directly. It
changes which subroutine entry runs, which changes **VAR96 (0 → 1)**. Census
of VAR96 in the affected paths:

- **Writers (op 0x2d, var 0x60):** 380 walked SETVAR var96 sites ROM-wide —
  var96 is a heavily-used scratch var (menu selections, cutscene stages,
  88/104/86/80 values elsewhere). Within the transition subroutine the only
  writers are the two entry points (0x0806d884 =0, 0x0806d88d =1). The fix
  changes only which of these two sel-9 executes.
- **Readers that matter:**
  - **Spin-wait** (0x084aa2b0): `BR var96==0 → yield`. This is the fix's
    target: with var96=1 it exits at once. Intended effect, not a break.
  - **2.12 wait loop** (0x080636c8): `BR var96==0 → 0x080636ed` (SEL
    dispatch). Safe: the wait loop re-derives var96 from the engine subtype
    byte via op 0x41 (`41 01 60 00 40 2c 00 03`, var96 = byte at 0x03002c40)
    at 0x080636c0 **before** the check, so the var96 value on arrival in
    2.12 is transient and does not persist into dispatch. The reverse
    transition already arrives in 2.9 with var96=1 and works.
  - **Sel-9 handler post-CALL code** (FLAG690=0, BRFLAG flag724, RELOAD 12):
    does not read var96. Unaffected.
  - **FLAG724** (0x080606ad, `BRFLAG flag724 sense=0 → 0x080606be`): the fix
    does not touch FLAG724 or its branch; both post-CALL paths converge on
    RELOAD 12. Unaffected.
- **Other 2.9 exits:** sel-8 → 2.10 never calls 0x0806d884 (no second
  0x084aa220, so no spin); sel-7 → 2.8 likewise. Neither is affected by the
  fix. (Sel-8 has no trigger in the live var416=2 map; sel-7's trigger exists
  only in the var416=1 map — separate issues, not touched here.)

### 4d. What the fix does NOT change

- The trigger (Tile-B north lookahead, feet row 6 cols 12–16 facing north).
- The room setup (0x0806d8a1 map patches) and the 190-frame wait.
- FLAG251 / FLAG690 / FLAG724 handling in the handler.
- The RELOAD 12 target (2.12) and the 2.12 entry code.
- Any other transition: 0x0806d884 becomes dead code (zero callers) rather
  than being deleted; the shipped ROM's other 80+ 0x084aa220 callers are
  untouched.

### 4e. Residual risk / what static analysis cannot prove

- The fix's *in-game* completion (actually arriving in 2.12 free-roam)
  needs a live test in a patched ROM; static analysis proves the spin-wait
  exits and RELOAD 12 is reached, but not what 2.12's entry does afterwards.
  (The 2.12 entry is the same code path every 2.12 arrival takes, so the
  risk is low, but it is a live-verification item, not a static one.)
- Op 0x41's exact semantics are inferred from operand layout (140 sites,
  consistent `41 01 <var> 00 <ptr> 00 03` pattern), not from the kb, which
  leaves it undocumented. The inference is corroborated by the wait-loop
  use (ptr 0x2c40 = subtype byte) and the handler use (ptr 0x1fac = SEL).
  If op 0x41 did something else, the var96=9 step would need re-reading —
  but the deadlock itself (var96=0 + spin-wait) does not depend on it.

## 5. Proposed Rom.py patch entry (NOT applied — draft only)

Following `HAMTAST_LESSON_PATCH` in
`Archipelago/worlds/hamham_heartbreak/Rom.py` (same `(offset, expect, new,
description)` tuple format; gated to `full_shuffle` like Hamtast):

```python
# Sel-9 exit fix, full_shuffle only (vanilla bug, sel9_fix_design_2026-11-09.md).
# The 2.9 -> 2.12 transition deadlocks in the shipped ROM: the sel-9 handler
# CALLs the room-transition subroutine at its VAR96=0 entry (0x0806d884),
# which sets VAR96=0 and then CALLs the shared routine 0x084aa220 a second
# time; that routine's tail spin-waits (yield; BR var96==0 -> yield) until
# VAR96 != 0, but nothing can change VAR96 (no background scripts in 2.9,
# player frozen), so the handler never reaches RELOAD 12. Fix: redirect the
# CALL at 0x080606a4 to the VAR96=1 entry (0x0806d88d) — the same entry the
# working 2.12 sel-1 exit uses. The CALL target low byte is at file offset
# 0x606a5; change 0x84 -> 0x8d. With VAR96=1 the spin-wait exits at once
# and RELOAD 12 fires. The patched CALL bytes (1e 8d d8 06 08) are identical
# to the working 2.12 sel-1 CALL at 0x08063c0e.
SEL9_EXIT_PATCH = [
    (0x606a5, bytes.fromhex("84"), bytes.fromhex("8d"),
     "sel-9 exit: CALL 0x0806d884 (VAR96=0) -> CALL 0x0806d88d (VAR96=1)"),
]
```

Gating note: Hamtast is gated to `full_shuffle`; this patch is drafted the
same way. Whether sel-9 should also be fixed in `starters_vanilla` is a
separate decision (vanilla mode is meant to mirror the shipped ROM; the
deadlock is a vanilla bug, so a vanilla-mode fix would deviate from
"vanilla" — but it would also make the vanilla route completable).

## 6. Drafted unit test (NOT added to the repo — draft only)

In the style of `test_hamtast_lesson_patch_full_shuffle_only` in
`worlds/hamham_heartbreak/test/test_rom.py`:

```python
def test_sel9_exit_patch_full_shuffle_only(self) -> None:
    """full_shuffle redirects sel-9's transition CALL to the VAR96=1 entry; other modes do not."""
    from worlds.hamham_heartbreak.Rom import SEL9_EXIT_PATCH

    base_rom = get_base_rom_bytes()
    offset, expect, patched, _ = SEL9_EXIT_PATCH[0]
    self.assertEqual(base_rom[offset : offset + 1], expect)
    self.assertEqual(expect, bytes.fromhex("84"))
    self.assertEqual(patched, bytes.fromhex("8d"))

    full = apply_modifications(
        rom_data=base_rom, seed_name="SEED", player_id=1, player_name="Player1",
        options={"walk_speed": "fast", "word_shuffle": "full_shuffle"},
    )
    self.assertEqual(full[offset : offset + 1], patched)
    # The patched CALL must target the VAR96=1 entry (0x0806d88d).
    call = full[offset - 1 : offset + 4]
    self.assertEqual(call[0], 0x1E)
    self.assertEqual(int.from_bytes(call[1:5], "little"), 0x0806D88D)
    # And it must be byte-identical to the working 2.12 sel-1 CALL.
    self.assertEqual(call, base_rom[0x63C0E : 0x63C0E + 5])

    vanilla = apply_modifications(
        rom_data=base_rom, seed_name="SEED", player_id=1, player_name="Player1",
        options={"walk_speed": "fast", "word_shuffle": "starters_vanilla"},
    )
    self.assertEqual(vanilla[offset : offset + 1], expect)
```

## 7. Probe scripts

All in `~/workspace/hamtaro/`, static only, read-only ROM:

| script | md5 | what it did |
|---|---|---|
| sel9_a.py | 8b02549c1d43debe4cc4f4366e468d22 | handler bytes + walker edges + referrers |
| sel9_b.py | b2cd6d6ecdb312865f606fb0cd0a2e44 | per-command bytes for the handler |
| sel9_c.py | 3dd373836c68e1c1600c094b20d02215 | transition subroutine 0x0806d884 |
| sel9_d.py | a639adf122e4fd0f3f89d5e5e00cc826 | subroutine 0x0806d9a6 + referrers |
| sel9_e.py | c12c6407cf1113180768379759815f5b | shared routine 0x084aa220 + op 0x41 |
| sel9_f.py | 685365f591cb3ed1cf9fd6f611424797 | spin-wait tail + var96 writer census |
| sel9_g.py | 02cb181f06d98f28d5c75365313f014b | byte verification + 2.12 sel-1 handler |
| sel9_h.py | 391eb89857bb6e39e3d6fff4d87a1ea2 | 2.12 wait loop + FLAG724 + op 0x41 census |

## 8. Decision needed (for the user)

1. **Apply the patch?** Design is complete and verified; nothing was written
   to Rom.py or the repo. If approved, the patch entry (§5) + test (§6) go
   into the world, gated to `full_shuffle` (Hamtast style), and the suite +
   Generate + fuzz are re-run.
2. **Gating:** `full_shuffle` only (drafted), or also `starters_vanilla`?
   (Vanilla-mode fix deviates from "vanilla mirrors the shipped ROM", but
   makes the vanilla route completable.)
3. **Live verification:** after applying, a patched-ROM live test (walk north
   into (14,6) in 2.9, confirm arrival in 2.12 free-roam) is still needed —
   static analysis proves the spin exits and RELOAD 12 is reached, not the
   2.12 entry behaviour.
4. **AP logic:** until/unless the patch ships, AP logic must not route
   through sel-9 (unchanged); if the patch ships, sel-9 becomes a usable
   2.9 → 2.12 route and the "do not walk north into (14,6)" rule lifts for
   patched ROMs only.
