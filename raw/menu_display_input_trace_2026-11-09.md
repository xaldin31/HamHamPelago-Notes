# Menu display/input trace — why the var15-router word menus are invisible and unselectable

**Date:** 2026-11-09 ~16:50 EST. **Author:** subagent (static trace, read-only).
**Target:** `~/workspace/hamtaro/menu_display_input_trace_2026-11-09.md`
**Prior report:** `sel56_handler_trace_2026-11-09.md` (md5 d5914acf) — SEL-5/SEL-6 handlers,
MENU op 0x24, gate-byte hypothesis. **The gate byte is REFUTED live (gate=0, mode=2); it is not
re-litigated here.**
**Scope:** static analysis only (hamtools + base ROM). No emulator, no savestates, no ROM writes.
Probes: `sel56b_a.py`–`sel56b_n.py` in `~/workspace/hamtaro/`.

## 0. Ground truth taken as given (live, 2026-11-09 ~16:35–16:38 EST)

- Free roam, 2/7 entry checkpoint (pc 0x0805dba1): `u32(0x03002df8)=0x0202E484`,
  gate `u8(ptr+0x38)=0`, mode `u16(0x03001f84)=0`, VAR107=1.
- After A-press on the SEL-5 tile (stuck, pc 0x0805dfb2): gate=0, mode=2 (input wait).
  The menu **did** build and reach input-wait.
- The menu is **invisible** (nothing renders) even in mode 2.
- `u8(0x03004431)` read as a "cursor" was erratic (2 → 3 → 7 → written 0 → 15 after one A).
- A-press does **not** select: pc stays 0x0805dfb2, VAR107 stays 1. Mode stays 2, gate stays 0.
- Control case: the 7/1 word menu (FLAG422, 8 items, same pred 0x84aab54, same OP45) **worked**,
  reached by a **normal** world-map A-press (no var15 holder). 2/7 and 2/11 were entered via the
  var15-router (hold var15 on the world map → router skip → RELOAD n).

---

## Q1. MENU DISPLAY — why the menu does not render even though mode reaches 2

### 1a. Correction first: 0x03004431 is NOT the menu cursor (high confidence)

Xref scan (`sel56b_d.py`): the only occurrence of the 4-byte value `0x03004431` in the ROM is as
**unaligned data inside a byte stream** at 0x0829c55b (surrounding bytes are small values, not a
pointer table — coincidence, not a code reference). **No code in the ROM references 0x03004431.**
The menu state machine's real cursor is **(row, col) at 0x030007a1 / 0x030007a0** (used throughout
modes 0/1/2 and the redraw helper 0x08008b94). The parent's "erratic cursor" readings at
0x03004431 are a **red herring** — that address is some other variable whose live changes under
D-pad/A are real but unrelated to the menu. The "A doesn't select" and "menu invisible"
observations stand on their own (VAR107 stays 1, pc stays MENU+1, screenshots show no menu).

**Falsifier:** if a live read of `u8(0x030007a1)` / `u8(0x030007a0)` while stuck shows a stable
(row, col) in range for the menu, the cursor is healthy and the 0x03004431 values are confirmed
irrelevant. If (row, col) is out of range, see §Q2.

### 1b. What mode 0 (build) and mode 1 (display) actually do

Menu mode machine (mode `u16` at 0x03001f84; entry 0x080084dc; jump table 0x08008528):

| mode | fn | behaviour (decoded `sel56b_b.py`) |
|---|---|---|
| 0 | 0x08008544 | gate check; filter items through pred evaluator 0x0800810c into the item table at **0x030007b0** (12-byte entries, indexed by word id; [0]=display index, [4]=learned/enabled flag); conditional calls 0x08006f7c / 0x08007028; calls 0x08009110, 0x0800e908, 0x080096c8 (0x1e, 8), 0x0800e4188 (0x132); sets mode=1 |
| 1 | 0x0800881c | gate check; calls 0x08008e5c(r5) [sets initial cursor (row, col) via 0x0800e5604/0x0800e5608 from the saved value at **0x030007a4**]; **0x0800ae4c(0)**, **0x0800b018(0,1)**, **0x0800ae4c(1)**, **0x0800b018(1,1)**, **0x08008b94(r5)** [redraw cursor highlight]; sets mode=2 |
| 2 | 0x08008870 | input wait (see §Q2) |
| 3 | 0x08008aec | close |
| 4 | 0x08008b70 | exit |

MENU handler 0x08002e11 (`sel56b_c.py`): copies 8 operand bytes to 0x030005e8 (items ptr, pred ptr;
each ≤0xf is an index into table 0x03002ba0, else a direct pointer), calls the menu fn with
(count, items, pred), stores the returned selection to **SEL u16(0x03001fac)**; if mode==4 after
the call, resets mode to 0 and sets [0x03000014]=9, [0x03000010]=0 (menu finished, VM advances
past MENU).

Menu fn entry 0x080084dc (`sel56b_c.py`): `r8 = u32(0x08468020 + u8(0x03002150)*4)` (menu-struct
table pointer for this menu type, OP45's op0); mode dispatched via the jump table; mode > 6 →
mode-4 epilogue.

### 1c. The display path: sprite objects + BG text

The menu is drawn through **two** channels:

**Sprites (mode 1).** `0x0800ae4c(n)` initialises a 0x68-byte sprite-object struct at
`[u32(0x03002d88)] + n*0x68` (sets [struct]=0, [struct+4]=0, [struct+0x4e]=0xf0,
[struct+0x50]=0xa0, [struct+0x3c]=[struct+0x3e]=0x100, etc.). `0x0800b018(n, flag)` sets byte
`[struct+0x60] = flag` (visibility). `0x08008e5c(r5)` finds the saved cursor value [0x030007a4]
in the item table and sets the initial (row, col) = (index/cols, index%cols) via
0x0800e5604/0x0800e5608, defaulting to (0,0). `0x08008b94(r5)` redraws the cursor highlight
(calls 0x08009158, 0x0800af54, 0x0800af00). **The menu is drawn via OAM sprites, not BG tiles.**

**BG text (mode 0).** Mode 0's helpers write text tile data to VRAM **0x06000020** and
**0x0600b520** (`sel56b_e.py`, via 0x0800434c / 0x0800430c / 0x08004284 / 0x08004258).

**Per-frame sprite processor 0x0800b274** (called every frame from the main loop, `sel56b_l.py`):
```
r5 = [u32(0x03002d88)]                       ; sprite array pointer
count = u8([u32(0x03002da0)] + 0x10)         ; sprite count
for r6 in 0..count-1:
    sprite = r5 + r6*0x68
    if u8(sprite+0x60) == 0: skip            ; visibility flag
    0x0800b2f0(sprite)                       ; update position/anim
    if u8(sprite+0x61) & 0x80: skip          ; hide bit
    0x0800bd64(sprite)                       ; draw to OAM
```
Note: `0x0800ae4c` sets `[struct+0x3c]=[struct+0x3e]=0x100` (256) — a "default/hidden"
position; the per-frame update + draw functions move it to the menu's on-screen position.

### 1d. Why the menu is invisible — the leading candidates

Mode 0 and mode 1 **ran to completion** (mode reached 2), so the build/display code itself
executed. The invisibility must come from the display state those modes depend on. Ranked:

1. **Sprite count `[0x03002da0]+0x10` does not cover the menu's sprites, or the sprite array
   pointer `[0x03002d88]` is stale** (medium). The scene-entry fn (see §Q3) frees and reallocates
   the sprite array on every room entry, so it *should* be fresh in 2/7/2/11 — but the sprite
   **count** comes from a different struct at `[0x03002da0]`. If that struct/count was not reset
   for the router-entered room, the processor may iterate 0 sprites (nothing drawn) or the wrong
   range. The room's own sprites (Hamtaro, NPCs, cave) ARE visible, so the count is > 0 for the
   room's objects — but the menu's sprites (objects 0 and 1) sit at the **start** of the array,
   and if the count/offset is wrong they may be skipped. **Falsifier:** live-read
   `u32(0x03002d88)` (array ptr), `u8(u32(0x03002da0)+0x10)` (count), and sprite 0/1
   `+0x60` (visibility), `+0x61` (hide bit), `+0x3c`/`+0x3e` (x/y) while stuck. If +0x60==1,
   +0x61 bit 0x80 clear, and count covers sprites 0–1, the sprite channel is healthy and the
   fault is elsewhere (BG text / palette).
2. **Menu sprites created but positioned off-screen** (medium-low). `0x0800ae4c` sets
   +0x3c/+0x3e = 0x100 (256), off the 240×160 screen. The per-frame update (0x0800b2f0) and draw
   (0x0800bd64) are supposed to move them on-screen; if those depend on a menu base-position
   that the router entry never initialised, the sprites stay at (256,256) → invisible.
   **Falsifier:** live-read sprite 0/1 `+0x3c`/`+0x3e` while stuck. If they are 0x100 (256),
   the sprites are off-screen; if they are sensible on-screen coordinates, this is ruled out.
3. **BG text tiles written but palette/BG not set up** (low-medium). Mode 0 writes text to VRAM
   0x06000020 / 0x0600b520, but if the menu's palette or BG layer enable was not loaded for the
   router-entered room, the text renders transparent/invisible. The room's own BG is fine, so
   this would be a menu-specific palette/BG, not the room's. **Falsifier:** if the sprite
   channel (candidate 1) is healthy, the fault is in the BG text path; a VRAM read of
   0x06000020 while stuck would show whether text tiles were written.

**What is NOT the cause (high):** the gate byte (refuted live, gate=0); the sprite array
allocation (the scene-entry fn reallocates it on every RELOAD, see §Q3); the menu code itself
(mode 0/1 ran and mode reached 2).

---

## Q2. MENU INPUT — why the cursor was erratic and why A doesn't select

### 2a. How mode 2 reads input (decoded, `sel56b_b.py` / `sel56b_c.py` / `sel56b_e.py`)

Mode 2 (0x08008870) calls the input helper **0x08009754(mask, kind)**:
- `helper(3, 1)` → `u16(0x03000820 + 2*1) & 3` = **newly-pressed edge** at 0x03000822, bits 0=A, 1=B.
- `helper(0xf0, 2)` → `u16(0x03000820 + 2*2) & 0xf0` = **repeat** at 0x03000824, D-pad bits
  0x10/0x20/0x40/0x80.
- r4 = (A/B edge) | (D-pad repeat).

**A-press path** (bit0 set): selection index = `row*cols + col` from **(0x030007a1, 0x030007a0)**;
entry = `u32(0x030007b0 + index*12)`; saves it to [sp,#0x18]; sound/BG cleanup; plays sound
0x130; sets mode=3. **B path** (bit1): checks [0x03001f48] bit 0x10 / bit 0, reads
u16(0x03002a70), may set mode 5 or 6. **D-pad:** bit 0x10 → increment `u8(0x030007a0)` (clamped
by [r5+0x10]-1), bit 0x20 → decrement `u8(0x030007a0)`, bit 0x80 → right/column move, bit 0x40
→ left/column move; end of mode 2 re-checks the entry under the cursor and calls redraw
0x08008b94 if it moved.

Input helper 0x08009754: returns `u16(0x03000820 + 2*kind) & mask`. Kinds: 0 = held, 1 = newly
pressed (edge), 2 = repeat, 3 = released.

**Input updater 0x08009614** (`sel56b_e.py`): reads KEYINPUT `u16(0x04000130)`, r5 = ~KEYINPUT &
0x3ff (held); `[0x03000820]` = held; `[0x03000822]` = newly pressed = (held ^ prev) & held;
`[0x03000824]` = repeat (initially newly pressed, re-armed to held when the repeat counter at
[0x03000820+0x10] expires, reload from [0x03000820+0xe]); `[0x03000826]` = released =
(held ^ prev) & prev; prev held kept at [0x03000838]. Also remaps the D-pad nibble via tables at
0x08469cb4/0x08469ca4 into [0x03000820+8].

### 2b. The input struct IS refreshed every frame (high)

Input updater has **exactly one caller** (`sel56b_f.py` BL scan): **0x0800022c, in the main loop.**
Main-loop driver (`sel56b_g.py`): loop at 0x08000224 calls VBlank wait 0x0800e5620, sets
[0x03001f4c]=0, calls input updater 0x08009614, then per-frame updates 0x08000984, 0x0800f7b4,
0x0800b274, 0x0800d2f0, 0x0800a844, 0x080003d8, sets [0x03001f4c]=1, calls frame dispatcher
0x08001458 (r0=4), loops while it returns 0. **Therefore the input struct 0x03000820 IS updated
every frame in the main loop — input is NOT stale.** This rules out "frozen input struct" as the
cause; the A-edge should be visible to mode 2 on the frame A is pressed.

### 2c. Why A doesn't select, then? — the honest answer and the candidates

Given the input struct is fresh, A **should** register. The fact that it doesn't is not explained
by staleness. Ranked candidates:

1. **The A edge is consumed before mode 2 runs / the press is too short for the edge to be
   sampled** (medium). The A press that opens the menu is still held when mode 2 starts; its
   edge already passed. A *fresh* A press is needed. If the parent's taps (`xdotool key x`) are
   shorter than one frame (~16 ms), the updater may sample KEYINPUT before the press and after
   the release, so **no edge is ever recorded** in [0x03000822]. The SEL trigger, by contrast,
   may read KEYINPUT directly (level) rather than the edge struct, so a short tap opens the menu
   but never registers as a mode-2 selection. **Falsifier:** live-read `u16(0x03000822)` while
   holding A (X) for a full 2 seconds. If bit 0 sets during the hold but mode stays 2, this is
   ruled out and the fault is in mode 2's A-handling (candidate 2). If bit 0 never sets even
   during a 2 s hold, the input path itself is broken in this context.
2. **The real cursor (0x030007a0/0x030007a1) is out of range, so the A-path computes a bad
   index** (medium-low). Mode 1 sets the cursor from [0x030007a4] via 0x08008e5c; if [0x030007a4]
   is a stale value (e.g. left over from the world map), the cursor could be set to an
   out-of-range (row, col). The A-path then reads `u32(0x030007b0 + index*12)` for an index
   outside the menu, and the entry may be 0/garbage — mode 2 may still set mode=3, but the
   returned selection would be wrong, OR the entry read could fault/silently fail. Note the
   parent never read the real cursor, so this is **untested**. **Falsifier:** live-read
   `u8(0x030007a1)` / `u8(0x030007a0)` while stuck. For the 4-item 2/7 menu, valid (row, col)
   is row 0–3, col 0. If (row, col) is out of range, the cursor is the fault (see §Q4 fix).
3. **The menu-struct index (0x030007a8) is wrong, so mode 2 reads the wrong r5 (cols/rows/table)**
   (low). The menu fn's r5 comes from the struct table indexed by [0x030007a8]; if that index is
   stale (world-map value), mode 2's column clamp and index computation use the wrong menu's
   geometry. **Falsifier:** live-read `u16(0x030007a8)` while stuck and compare with the value
   in the working 7/1 menu (if available).

**What is NOT the cause (high):** a stale/frozen input struct (updater runs every frame); the
gate byte (0); the 0x03004431 "cursor" (not referenced by any menu code — the erratic values
there are a red herring and do not indicate the menu's cursor is broken).

---

## Q3. ROUTER vs NORMAL ENTRY — what the router skip bypasses

### 3a. The scene-2 router, fully decoded (`sel56b_j.py`)

```
0x08057088  CALL 0x0805717e          ; runs on BOTH paths
0x0805708d  CALL 0x080cbf80          ; runs on BOTH paths
0x08057092  BR var15>=1 -> 0x080570ef     ; SKIP path if var15>=1
0x0805709c  BRFLAG flag2 sense=0 -> 0x080570ef ; SKIP path if FLAG2==0
0x080570a4  CALL 0x084a9f14          ; normal-path ONLY
0x080570a9  op 0x17
0x080570ab  op 0x17
0x080570ad  op 0x17
0x080570af  op 0x15
0x080570b5  op 0x14
0x080570be  op 0x16
0x080570c0  op 0x3f
0x080570c2  CALL 0x084a9ee0          ; normal-path ONLY (= OP45; RET)
0x080570c7  MENU count=6 items=[138,139,140,141,142,143] items@0x08057078 pred@0x084aab54
0x080570d1  SWITCH n=6 targets=[0x0805714c, 0x08057152, 0x0805715a, 0x0805715e, 0x08057162, 0x08057166]
0x080570eb  op 0x17
0x080570ed  LOAD scene 0
--- skip path ---
0x080570ef  SEL=VAR15
0x080570f2  SETVAR var15=0
0x080570f6  SWITCH n=21 targets=[RELOAD 1, RELOAD 2, ..., RELOAD 21]
            (var15=11 -> RELOAD 11 @0x08057160; var15=7 -> RELOAD 7 @0x08057158)
```

The skip path bypasses, in order: **CALL 0x084a9f14**, **ops 0x17, 0x17, 0x17, 0x15, 0x14, 0x16,
0x3f**, **CALL 0x084a9ee0**, and the **6-item destination MENU** (items 138–143, the Sunny Peak
sub-area select) plus its SWITCH. It goes straight to `SEL=VAR15; SETVAR var15=0; SWITCH n=21 →
RELOAD n`.

`CALL 0x084a9f14` (`sel56b_k.py`) decodes to: op 0x18, OP06, OP06, op 0x9, op 0x18, SETVAR
var12=0, op 0xf, op 0x39, op 0x39, op 0x39, op 0x2c, RET. `CALL 0x084a9ee0` is a bare OP45
(menu-context setup) + RET.

### 3b. What the scene-entry fn DOES run on the router path (so it is NOT skipped)

RELOAD handler 0x08001dbc (`sel56b_k.py`) calls the scene-entry fn **0x080009f8(scene, room)**.
The scene-entry fn (`sel56b_k.py`, `sel56b_l.py`):
- Sets the scene byte [0x03002c48], subscene [0x03001f58], byte vars 13/14.
- Loads the room's script pointer into [0x03002c50] (the script pc) from the scene array
  (table 0x08466944, 16-byte descriptors, script ptr at +0, entry fn at +4).
- Sets [0x03002c70] = descriptor byte 0xa, [0x03002e00] = descriptor byte 0xb.
- Resets [0x03000014]=0, [0x03000010]=0.
- **Frees** (via 0x0800ab24) the structs at [0x03003060], **[0x03002df8]** (gate struct!),
  [0x03002e1c], [0x03002d8c], **[0x03002d88]** (sprite array!) — if non-null.
- **Allocates a fresh sprite array**: `[0x03002d88] = malloc(descriptor.byte8 * 0x68)`.
- Then calls the room entry fn (e.g. 2/7's 0x0805db90, 2/11's 0x080625f0) if non-null.

The 2/7 room entry 0x0805db90 (`sel56b_h.py`): CALL 0x0805dc47 (FLAG710=0, BR var107==0/==3),
CALL 0x0805dc7f (op 0x17, BRFLAG flag234, BR var40==8, op 0x52/0x18, CALL 0x084a9f14, OP05/OP06/
OP35 room object placement), CALL 0x0805e04c (BR var107==4), OP05, PLAYERLOOP, OP41
(selector→VAR96), BR var96==4/==2/==3, SWITCH n=8 (SEL dispatch; SEL=5 → 0x0805dfac).
**These room-entry CALLs run on router entry too** (RELOAD jumps to the room entry fn) — so the
skipped setup is **NOT** in the room entry itself; it is in the scene-2 LOAD / router path or the
world-map exit.

The scene table (`sel56b_h.py`, base 0x08466a00, 16-byte descriptors): scene 0 = 0x08057088
(router/hub), scene 1 = 0x080574f8 (2/1), scene 2 = 0x08058134, scene 7 = 0x0805db90 (2/7 entry
fn), scene 10 = 0x080616d0 (world map), scene 11 = 0x080625f0 (2/11 entry fn). (Note:
scene-table index ≠ scene byte; scene byte 2 = Sunny Peak, subscene = room number.)
Scene-2 entry 0x08058134: CALL 0x08058629, CALL 0x08058218, BRFLAG flag235 sense=1 → 0x0805815a,
BR var126==4 → 0x08058155, JMP 0x0805815a.

### 3c. Ranked list of skipped router-entry setup steps

| # | skipped step | what it would have initialised | link to Q1/Q2 | confidence |
|---|---|---|---|---|
| 1 | **CALL 0x084a9f14** (scene-setup subroutine: op 0x18, OP06×2, op 0x9, op 0x18, var12=0, op 0xf, op 0x39×3, op 0x2c) | Scene-level setup for Sunny Peak (object/map/palette state). The same subroutine is also called by the 2/7 room entry (0x0805dc7f), so its *room-level* effects run — but the *router-level* invocation may set scene-wide state the room entry does not. | Display/input context | **medium** |
| 2 | **ops 0x17, 0x17, 0x17, 0x15, 0x14, 0x16, 0x3f** (router normal path) | Map/BG/object setup ops for the Sunny Peak hub. Their native handlers (dispatch table 0x08467434: op 0x14→0x08001f55, 0x15→0x080020a9, 0x16→0x08002179, 0x17→0x0800219d, 0x3f→0x0800386d) could not be cleanly decoded by linear Thumb disassembly (literal pools interleave; Capstone produced invalid shifts) — their exact effects are **unresolved**. They are the most likely carriers of the skipped display/input setup, but this is inference from position, not decoded behaviour. | Display/input context | **medium-low** |
| 3 | **CALL 0x084a9ee0 (OP45)** | Menu-context setup (OP45 writes menu-context RAM; same op at every word-menu site incl. the working 7/1). The 2/7 SEL-5 handler itself runs OP45 before its MENU, so this is redundant for the menu — **unlikely** to be the cause. | — | **low** |
| 4 | **The 6-item destination MENU** (items 138–143) + SWITCH | The Sunny Peak sub-area select menu. If the menu state machine needs to have run once to initialise some global (e.g. the saved cursor [0x030007a4], the menu-struct index [0x030007a8], or a sprite/palette allocation), the skip path's first-ever menu fails. But the 7/1 menu worked without any prior destination menu, so a "menu must run once" global is **not** required in general — this would have to be Sunny-Peak-scene-specific. | Cursor/struct index | **low** |
| 5 | **World-map exit cleanup** (the normal world-map A-press path vs the var15-holder path) | The normal world-map exit runs the world-map scene's exit script; the var15 holder keeps var15=11/7 while on the map and the router consumes it. If the world-map exit resets the menu/input/display state, the holder path may leave a stale value. No specific world-map-exit setup was decoded; this is a hypothesis, not a traced step. | Input/display context | **low** |

**Most likely cause (ranked by evidence):** the skipped **scene-level setup in CALL 0x084a9f14 and the
router normal-path ops (0x17/0x15/0x14/0x16/0x3f)** — items 1–2 — because they are the only
setup the skip path bypasses that the room entry does not re-run, and the menu's display/input
depends on scene-level display/input state. **But the exact missing state (which address) is not
identified statically** — the opcode handlers for 0x14–0x17/0x3f resisted clean decoding, and the
live reads in §Q4 are needed to pin it down. Confidence in "the cause is in the skipped
router-path setup" is **medium**; confidence in any *specific* address is **low** until the live
diagnostic (§Q4) reads the real menu/input/sprite state.

**What is NOT skipped (high):** the room entry fn (runs on RELOAD); the sprite-array
free/realloc (scene-entry fn runs on RELOAD); the gate-struct free (scene-entry fn frees
[0x03002df8] — consistent with gate=0 live); the input updater (main loop, every frame).

### 3d. Control diff: 7/1 (working) vs 2/7/2/11 (broken)

- **7/1:** entered by a **normal** world-map A-press (cursor to Spat Tower, VAR108=7, no var15
  holder) → LOAD scene 7 → scene-entry(7,1) → 7/1 room entry → A-press on the SEL-4 tile →
  8-item word menu → **visible, selectable, FLAG422 set**. No router, no skip.
- **2/7 / 2/11:** entered via the **var15 router** (holder var15=7/11 on the world map → router
  skip → RELOAD 7/11) → scene-entry(2,7/11) → room entry → A-press on the SEL-5/SEL-6 tile →
  word menu → **mode reaches 2 but menu invisible and A doesn't select**.
- The **only** systematic difference is the router skip (the scene-2 normal path setup in §3a).
  The room entries, the MENU opcode, the pred, and OP45 are the same in both cases. This is the
  strongest evidence that the fault is the skipped router-path setup, not the menu code itself.
  **Confidence: high** that the router skip is the *locus*; **medium** that items 1–2 (§3c)
  carry the specific missing state.

---

## Q4. FIX / WORKAROUND — concrete, falsifiable next live step

### 4a. Primary step: diagnostic read of the RIGHT addresses (do this first)

There is **no verified live workaround yet**, because the exact missing state is not identified
statically. The highest-value next step is a **diagnostic one-shot Lua** that reads the real
menu/input/sprite state while stuck in mode 2 — this discriminates all the candidates in §Q1–Q2
in a single run. Do NOT write anything yet; read first.

**Setup:** from the 2/7 entry checkpoint (`sunny-27-var15-7-entry-2026-11-09.State`, QS4),
confirm the emulator is running (bottom-bar ✓, scene_sub.txt mtime advancing), pin (13,14),
A-press to open the (invisible) menu, confirm mode=2 via a fresh one-shot. Then run a **new**
one-shot Lua (new filename — BizHawk reuses Lua state) that writes the following to a fresh
`/tmp/menu_diag.txt`:

```
mode      = u16(0x03001f84)          ; expect 2
row       = u8(0x030007a1)           ; real menu cursor row
col       = u8(0x030007a0)           ; real menu cursor col
menu_idx  = u16(0x030007a8)          ; menu-struct index
saved_cur = u16(0x030007a4)          ; saved cursor value (mode 1 searches for this)
item0     = u32(0x030007b0 + 0*12)   ; item-table entry 0 (display idx+1)
item1     = u32(0x030007b0 + 1*12)
item2     = u32(0x030007b0 + 2*12)
item3     = u32(0x030007b0 + 3*12)
held      = u16(0x03000820)          ; input held
pressed   = u16(0x03000822)          ; input newly-pressed edge
repeat    = u16(0x03000824)          ; input repeat
prev_held = u16(0x03000838)          ; previous held (updater's prev)
spr_ptr   = u32(0x03002d88)          ; sprite array pointer
spr_count = u8(u32(0x03002da0)+0x10) ; sprite count
s0_vis    = u8(spr_ptr + 0*0x68 + 0x60)  ; sprite 0 visibility
s0_hide   = u8(spr_ptr + 0*0x68 + 0x61)  ; sprite 0 hide bit (0x80)
s0_x      = u16(spr_ptr + 0*0x68 + 0x3c) ; sprite 0 x
s0_y      = u16(spr_ptr + 0*0x68 + 0x3e) ; sprite 0 y
s1_vis    = u8(spr_ptr + 1*0x68 + 0x60)  ; sprite 1 visibility
s1_hide   = u8(spr_ptr + 1*0x68 + 0x61)
s1_x      = u16(spr_ptr + 1*0x68 + 0x3c)
s1_y      = u16(spr_ptr + 1*0x68 + 0x3e)
sel       = u16(0x03001fac)          ; SEL
var107    = u8(0x020039fb)           ; VAR107
```

Then, **while still in mode 2, hold A (X) for a full 2 seconds** and re-run the same one-shot
(new filename) to capture `pressed` and `mode` during the hold.

**How to read the result (falsifiers):**

| observation | conclusion | next action |
|---|---|---|
| `pressed` bit 0 sets during the 2 s A-hold, but mode stays 2 | Input reaches the struct; mode 2's A-handling is broken (cursor/index/entry fault). Go to fix (b). | §4b |
| `pressed` bit 0 never sets during the 2 s A-hold | Input path broken in this context (updater not seeing A, or A not reaching KEYINPUT). The fault is the input path, not the menu. | Report; do not write cursor/sprite values (they are not the fault). |
| (row, col) out of range for a 4-item 1-col menu (row ≥ 4 or col ≥ 1) | Cursor is bad; the A-path computes an out-of-range index. | Fix (b): write (row, col) = (0, 0). |
| sprite 0/1 `+0x60` == 0 | Mode 1 did not set sprite visibility (or the array pointer is wrong). | Fix (c): write sprite 0/1 +0x60 = 1. |
| sprite 0/1 `+0x3c`/`+0x3e` == 0x100 (256) | Menu sprites are off-screen (default/hidden position never updated). | Fix (d): write on-screen x/y — but the correct values are unknown; prefer reporting this. |
| `spr_count` == 0 | No sprites are drawn at all (but the room's sprites are visible, so this is unlikely). | Report; the count struct is the fault. |
| All of the above are healthy (cursor in range, pressed edge sets, sprites visible/on-screen) yet A still doesn't select and the menu is still invisible | The fault is deeper (BG text path or a menu-struct/index fault). | Report the full diagnostic; do not guess a write. |

### 4b. Candidate writes (apply ONLY after the diagnostic identifies the fault)

**(b) Smallest write — restore the cursor.** If (row, col) is out of range:
```
write_u8(0x030007a1, 0)   ; row = 0
write_u8(0x030007a0, 0)   ; col = 0
```
Expected observable: A-press then selects item 1 (Hamha) → mode goes 2→3→4, pc advances past
MENU, VAR107 becomes 2. **Falsifier:** if (row, col) were already (0,0) in the diagnostic,
this write does nothing and the fault is elsewhere — do not re-apply it.

**(c) Force sprite visibility.** If sprite 0/1 `+0x60` == 0:
```
spr = u32(0x03002d88)
write_u8(spr + 0*0x68 + 0x60, 1)
write_u8(spr + 1*0x68 + 0x60, 1)
```
Expected observable: the menu's sprite objects appear on screen. **Falsifier:** if +0x60 is
already 1 in the diagnostic, this write does nothing — do not re-apply it.

**(d) Do NOT write the menu-struct index (0x030007a8) or the saved cursor (0x030007a4) blind.**
The correct values are unknown statically; a wrong index would point mode 2 at the wrong menu
geometry and could select a wrong item or crash. Only write these if the diagnostic shows a
specific wrong value *and* a known-good value is available from the working 7/1 menu.

**Do NOT** re-write 0x03004431 (not the cursor), do NOT write the gate byte (refuted, gate=0),
and do NOT blind-navigate the invisible menu (cursor goes out of range).

### 4c. Different entry method (b) — none available for 2/7/2/11 in this lineage

- **Walking route** (2/11→2/17→2/18→2/19→2/6→2/7): broken at Leg 2 — the 2/11→2/17 tile exit
  resets to the title screen (live 2026-11-09). Dead.
- **Router normal path** (var15==0, FLAG2==1 → destination MENU → RELOAD): unreachable —
  FLAG2 has **no writer** in the shipped ROM, so the normal path never runs. Dead.
- **Normal world-map A-press to Sunny Peak** (VAR108=2, no holder): loads scene 2 (the router)
  with var15==0 and FLAG2==0 → skip path → RELOAD 1 (room 1), not room 7 or 11. Cannot reach
  2/7/2/11 this way.
- **Conclusion:** there is **no entry method to 2/7/2/11 that performs the skipped setup** in this
  lineage. The var15 router is the only entry, so the fix must be a Lua write (§4b) or a ROM
  patch (§4d).

### 4d. ROM-patch sketch (design only — do NOT apply)

If no Lua write restores the menu, the minimal patch is to make the router's skip path run the
skipped scene-level setup before RELOAD. At the skip path (0x080570ef), insert a CALL to the
scene-setup subroutine 0x084a9f14 before `SEL=VAR15`. This requires re-pointing the skip path
(the router script is a fixed command stream; inserting a CALL shifts subsequent bytes), so the
practical form is a **trampoline**: overwrite the `BR var15>=1 -> 0x080570ef` target or the skip
entry with a jump to a free script area that CALLs 0x084a9f14 (and the ops 0x17/0x15/0x14/0x16/
0x3f, if they prove necessary) and then jumps back to 0x080570ef. **This is a design sketch only.**
The exact setup to add is not identified statically (the 0x14–0x17/0x3f handlers resisted clean
decoding), so the patch cannot be written correctly from this trace alone — the live diagnostic
(§4a) must first identify which state is missing. **Do not apply any patch on the basis of this
report.** Gating, if ever applied, would be full_shuffle only (consistent with the Hamtast patch),
and would need a user decision.

---

## Summary of findings

- **0x03004431 is NOT the menu cursor** (high). Real cursor is (row, col) at 0x030007a1/0x030007a0.
  The "erratic cursor" was a red herring.
- **Input is NOT stale** (high). The updater 0x08009614 runs every frame from the main loop
  (0x0800022c). The A-edge should be visible to mode 2.
- **The gate byte is NOT the cause** (high, refuted live). Mode reaches 2; gate=0.
- **The router skip bypasses** CALL 0x084a9f14, ops 0x17/0x15/0x14/0x16/0x3f, CALL 0x084a9ee0,
  and the 6-item destination MENU (high — decoded). The room entry, sprite-array realloc, and
  gate-struct free **do** run on the router path (high — scene-entry fn 0x080009f8 runs on RELOAD).
- **Most likely cause:** the skipped scene-level setup in CALL 0x084a9f14 and the router
  normal-path ops (medium). The exact missing state is **not identified statically** (low for any
  specific address) — the 0x14–0x17/0x3f handlers resisted clean decoding.
- **No alternative entry** to 2/7/2/11 performs the skipped setup (high — walking route broken,
  router normal path unreachable via FLAG2, normal world-map entry goes to room 1).
- **Next live step:** the diagnostic one-shot Lua in §4a (read the real cursor, input struct,
  sprite state while stuck, plus a 2 s A-hold). Apply the targeted write in §4b only if the
  diagnostic identifies the fault. If the diagnostic is fully healthy yet the menu is still
  broken, report the full diagnostic and do not guess a write.

## Confidence and falsifier index

| claim | confidence | falsifier |
|---|---|---|
| 0x03004431 is not the menu cursor; real cursor is 0x030007a1/0x030007a0 | high | A live read of 0x030007a1/0x030007a0 while stuck showing a stable in-range (row, col) confirms the real cursor; 0x03004431 values are then irrelevant. |
| Input struct 0x03000820 is refreshed every frame (updater 0x08009614, main loop 0x0800022c) | high | A live read of `pressed` (0x03000822) bit 0 setting during a 2 s A-hold confirms the updater is live. |
| Gate byte is not the cause | high (live-refuted) | Already refuted: gate=0, mode=2. |
| Router skip bypasses CALL 0x084a9f14, ops 0x17/0x15/0x14/0x16/0x3f, CALL 0x084a9ee0, destination MENU | high (decoded) | The decoded router at 0x08057088–0x080570f6 shows the skip path jumping past these. |
| Scene-entry fn runs on RELOAD (sprite array freed/reallocated, gate struct freed) | high (decoded) | The RELOAD handler 0x08001dbc calls 0x080009f8; its body frees/reallocates [0x03002d88] and frees [0x03002df8]. |
| Skipped router-path setup is the most likely cause of the invisible/unselectable menu | medium | If the §4a diagnostic shows the menu/input/sprite state is fully healthy, the cause is not the skipped setup but a deeper menu-struct/BG fault. |
| A specific missing address (which write fixes it) | low (not identified) | The §4a diagnostic — a specific fault (cursor out of range / sprite +0x60==0 / edge never sets) identifies the address; if none is found, no write is justified. |
| No alternative entry to 2/7/2/11 performs the skipped setup | high | Walking route resets to title (live); FLAG2 has no writer (static); normal world-map entry goes to room 1 (router decode). |

## Probes used

`sel56b_a.py` (lib: opcode walker, MENU/opcode handlers), `sel56b_b.py` (menu mode machine 0/1/2),
`sel56b_c.py` (menu fn entry 0x080084dc, MENU handler 0x08002e11, input helper 0x08009754),
`sel56b_d.py` (0x03004431 xref scan — no code references it), `sel56b_e.py` (input updater
0x08009614, display helpers 0x0800ae4c/0x0800b018/0x08008e5c/0x08008b94), `sel56b_f.py`
(input updater caller scan — exactly one caller, 0x0800022c), `sel56b_g.py` (main loop
0x08000224), `sel56b_h.py` (scene table 0x08466a00, 2/7 entry 0x0805db90, 2/11 entry
0x080625f0), `sel56b_i.py` (re-checks), `sel56b_j.py` (scene-2 router 0x08057088 full decode),
`sel56b_k.py` (CALL 0x084a9f14 / 0x084a9ee0, RELOAD handler 0x08001dbc, scene-entry 0x080009f8),
`sel56b_l.py` (opcode dispatch table 0x08467434 — verified: op 0x24→0x08002e11, op 0x45→
0x08002eb9; scene-entry rest; sprite processor 0x0800b274), `sel56b_m.py` (opcode handlers
0x14/0x15/0x16/0x17/0x3f/0x18/0x09/0x0f/0x39/0x2c — linear Thumb decode unreliable due to
literal pools; exact effects unresolved), `sel56b_n.py` (dispatch-table verification).
All in `~/workspace/hamtaro/`. Prior trace probes `sel56_a.py`–`sel56_s.py` reused for patterns
and the corrected literal rule.
