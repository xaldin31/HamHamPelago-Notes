# Native menu D-pad handler — Sunny Peak destination map screen

**Date:** 2026-11-07 · **Probes:** `mapnav_a.py`–`mapnav_p.py` · **Method:** read-only static analysis with `g11_lib.py` + capstone on the base ROM (`~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`). No emulator, no BizHawk, no savestate, no ROM writes.

**Status: the D-pad engine is fully decoded (kind-1 menu function). The sunflower grid positions are NOT fully recovered — the pred table is a bytecode program, not a position table, and the map-data pointers are compressed graphics. §5 and §6 give the movement model plus a concrete live procedure to map the grid empirically. §7 explains the A-at-sel=0 result.**

---

## 0. The two map screens — read this first

There are **two different map screens**, and the live pc proves which one the parent was on.

| Screen | Code | Live pc | Role |
|---|---|---|---|
| **Fragment map screen** | script fragment `0x084aa220` (op 0x13 + wait loop `0x084aa2af`/`0x084aa2b0`) | **`0x084aa2b0`** ← the parent's live pc | Shown by the **world-map A-press** path (routine `0x080d004c`, called from 7 sites in the world-map dispatch `0x080cffd0`–`0x080d0045`). Sets up a map via op 0x13, then waits for `var96 != 0`. |
| **Destination MENU** | 6-item MENU at `0x080570c7` (items 138–143) in the scene-2 entry `0x08057088` | — (not reached yet live) | Shown when scene 2 loads with `var15 == 0` and `flag2 == 1`. Its SWITCH at `0x080570d1` dispatches to the subscenes. |

**Evidence the live screen is the fragment, not the MENU:** BFS with `follow_calls=True` from the scene-2 entry `0x08057088` reaches the MENU at `0x080570c7` directly but does **not** reach fragment `0x084aa220` (probe `mapnav_c.py`). The fragment is called from the world-map side (CALL at `0x080d0058`, inside routine `0x080d004c`). The live pc `0x084aa2b0` is the fragment's `BR var96==0` wait loop. The MENU handler has not run yet when the parent is pressing D-pad on this screen.

**Consequence:** the D-pad handler decoded in §1 (the MENU kind-1 function) is the engine for the *MENU* screen. The fragment screen's D-pad handling is a *related but distinct* path (§3). Both share the same grid-cursor RAM and the same movement semantics, but the fragment's exact input reader is the open item in §6. The live observations are consistent with the grid model in either case.

---

## 1. The per-frame D-pad input handler (MENU engine)

### 1.1 Call chain

```
MENU op handler 0x08002e10
  └─ display fn 0x080084dc (arg0=count, arg1=items ptr, arg2=pred ptr)
       ├─ kind = u16[0x03001f84]; if kind > 6 → 0x08008b70
       ├─ else jump to table[kind] at 0x08008528:
       │    kind 0 → 0x08008544 (layout/setup)
       │    kind 1 → 0x0800881c (INPUT / NAVIGATION — this section)
       │    kind 2 → 0x08008870 (input read, shared with kind-1)
       │    kind 3 → 0x08008aec   kind 4 → 0x08008b70
       │    kind 5 → 0x08008b10   kind 6 → 0x08008b1c
       └─ returns the selection; MENU handler stores it: strh r0, [0x03001fac]
```

The display fn is the per-frame menu driver: the "menu kind" at `0x03001f84` is a state machine (0 = layout, 1 = input/navigation, 5/6 = confirm/cancel exits). The MENU handler stores the display fn's return value in **sel** (`0x03001fac`) — the display fn *blocks* until a selection is made (correction to the dest-map trace, which described it as returning immediately).

### 1.2 Input read (kind-1 / kind-2, `0x08008870`)

```arm
0x08008870: movs r0, #3            ; mask 3
0x08008872: movs r1, #1            ; index 1
0x08008874: bl #0x08009754         ; input_helper(3, 1) — A/B edge bits
0x0800887c: movs r0, #0xf0         ; mask 0xf0
0x0800887e: movs r1, #2            ; index 2
0x08008880: bl #0x08009754         ; input_helper(0xf0, 2) — D-pad bits
0x08008884: orrs r4, r0            ; r4 = A/B edge | D-pad
```

`input_helper 0x08009754(mask, index)` returns `u16[0x03000820 + index*2] & mask` (the input-state words built every frame by poller `0x08009614` from `KEYINPUT 0x04000130`).

**Bit assignment in `r4` (verified against GBA KEYINPUT and the OP41 trace):**

| r4 bit | Source | Meaning |
|---|---|---|
| 0 (`0x01`) | helper(3,1) | **A newly pressed** (edge) |
| 1 (`0x02`) | helper(3,1) | **B newly pressed** (edge) |
| 4 (`0x10`) | helper(0xf0,2) | **Right** (D-pad) |
| 5 (`0x20`) | helper(0xf0,2) | **Left** (D-pad) |
| 6 (`0x40`) | helper(0xf0,2) | **Up** (D-pad) |
| 7 (`0x80`) | helper(0xf0,2) | **Down** (D-pad) |

Note the test order in kind-1: bit 0 (A) is tested first (`0x080088a0`), then the B/cancel path (`0x0800891c`), then Right (`0x08008992`), Left (`0x080089b4`), Down (`0x080089d4`), Up (`0x08008a50`). **A and B are edge-triggered** (helper index 1 is the edge word). The D-pad word (index 2) is read fresh every frame the kind-1 function runs.

### 1.3 The cursor is a 2D grid (row, col)

The cursor position is **two separate bytes in RAM** (not the SWITCH index):

| RAM | Name | Meaning |
|---|---|---|
| `0x030007a0` | **col** | cursor column (0-based) |
| `0x030007a1` | **row** | cursor row (0-based) |
| `0x030007a8` | count | number of available items in the menu (set by kind-0 setup) |
| `0x030007b0` | record table | 12-byte records, indexed by **grid position** `row*width + col` (see §1.4) |
| `0x03001fac` | **sel** | SWITCH index (u16, 1-based). *Derived* from the grid position — see §2. |

The grid dimensions come from the current item descriptor `r5` (a pointer fetched as `r5 = [r8 + (count-1)*4]`, where `r8 = [0x08468020 + byte[0x03002150]*4]`):

- **width** = byte `[r5+0x10]` (columns per row); max col = width − 1.
- **height** = byte `[r5+0x11]` (rows); max row = height − 1.

### 1.4 Movement rules (kind-1, `0x0800898e`–`0x08008a8e`)

All four directions are tested independently each frame, in the order Right, Left, Down, Up. `sb` is a "moved" flag (0 = no move yet this frame).

**Right — bit `0x10` (`0x08008992`):**
```arm
r0 = col; if (col >= width-1) skip;       ; clamped at right edge
sb = 1; col++
```
Moves the column **+1, unconditionally** (no check whether the target cell contains an item). Clamped at `width-1`.

**Left — bit `0x20` (`0x080089b4`):**
```arm
r0 = col; if (col == 0) skip;             ; clamped at left edge
sb = 1; col--
```
Moves the column **−1, unconditionally** (no check for an item). Clamped at 0.

**Down — bit `0x80` (`0x080089d4`):** a *scan*, not a single step.
```arm
r4 = (height-1) - row                     ; rows remaining below
for (r3 = 1; r3 <= r4; r3++):
    idx = (row + r3)*width + col
    if ([0x030007b0 + idx*12 + 4] == 0):  ; offset-4 field of record[idx]
        row = row + r3; sb++; break       ; MOVE to the first such cell
    else: continue                        ; cell blocked/occupied → try next row
if (no cell found) no move.
```
Scans *down the same column* for the first cell whose record offset-4 field is 0, and moves there. If every cell below is blocked (offset-4 ≠ 0) or there are no rows below, **the cursor does not move at all**.

**Up — bit `0x40` (`0x08008a50`):** the mirror image — scans *up* the same column (r3 = 1, 2, …) for the first cell with offset-4 == 0 and moves there; no move if none found. (The Up block is structurally identical to Down with the row arithmetic reversed; the disassembly after `0x08008a70` follows the same scan pattern.)

**A (confirm) — bit `0x01` (`0x080088a0`):** computes `idx = row*width + col`, reads `record[idx].offset_0` (the 1-based item position), and runs the confirm sequence (calls `0x08009158`, `0x0800b018`, `0x08009110(0, 0x88, [r5+4])`, then `0x080095f8` and `0x0800e4188(304)`). The selected item's position becomes the display fn's return value → stored in sel.

**B (cancel) — bit `0x02` (`0x0800891c`–`0x08008968`):** reads **pending-sel** `u16[0x03002a70]`, calls `0x08008cd0(r5, pending-sel)`, sets `[0x030007ac] = 8` and menu kind `0x03001f84 = 5` (or 6 if pending-sel == 0). This is the cancel path — it does **not** simply clear sel.

### 1.5 What the record table means

Kind-0 setup (`0x08008544`) builds the table at `0x030007b0` (12-byte records, indexed by available-item index, which for a laid-out grid equals the grid position `row*width + col`):

| Record offset | Written by kind-0 | Meaning |
|---|---|---|
| `+0` (u32) | `r6+1` | 1-based position of this item in the MENU's item list (0 = no item in this cell) |
| `+4` (u32) | bit `r6` of `u16[0x030021d4]` | availability/blocked bit for this item (see note) |
| `+8` (u32) | 0 (zeroed for records `count..8`) | unused / reserved |

**Note on the offset-4 bit sense (inference, labelled):** kind-0 stores bit `r6` of `u16[0x030021d4]` here. The Down/Up scans move to the first cell with this field == 0 and *skip* cells where it is ≠ 0. The natural reading is that the bit marks a cell as **blocked/occupied** (≠ 0 = do not land here; 0 = free to land on). It is *not* an "item present" flag — the "item present" test is the offset-0 field (see §2). The exact provenance of `u16[0x030021d4]` (which script/native code sets its bits) was not traced; treat the sense as established by the scan behaviour, not by the bit's name.

### 1.6 Exit path — empty-cell snap-left (`0x08008a8e`)

After any D-pad move, kind-1 re-derives the item under the cursor:

```arm
idx = row*width + col
r0 = record[idx].offset_0                 ; 1-based item position, 0 = empty cell
if (r0 != 0) → highlight via 0x08008b94, exit
else:                                      ; EMPTY cell — scan LEFT
    sb = 1
    loop: col--; idx = row*width + col; r0 = record[idx].offset_0
          if (r0 == 0) repeat              ; keep scanning left
    (no lower-bound check on col — see §2.3)
```

So when the cursor lands on an **empty** grid cell, the engine scans **left in the same row** for the nearest cell that *does* contain an item, and moves the cursor there (updating `col`). This is the "snap to nearest item to the left" behaviour.

---

## 2. Where the cursor lives, and how it maps to sel

### 2.1 Cursor vs sel — they are different variables

- **Cursor (navigation state):** `(row, col)` = bytes at **`0x030007a1` / `0x030007a0`**. This is what the D-pad changes. It persists across frames while the menu is open.
- **sel (SWITCH index):** u16 at **`0x03001fac`**. This is what the *script* reads (the SWITCH handler at `0x080029fc` reads it, and the diag script reports it). It is **derived** from the cursor, not moved by the D-pad directly.

**Mapping (kind-1 exit, §1.6):** after each move, `sel` (as returned by the display fn and stored by the MENU handler) is the `record[row*width + col].offset_0` value — the 1-based position of the item in that grid cell. If the cell is empty, the offset-0 is 0, and (after the snap-left scan) sel is the position of the item the cursor snapped to — or 0 if no item is found in the row to the left.

**Practical consequence:** reading `sel` alone does not tell you the cursor's `(row, col)`. Two different `(row, col)` positions can give the same sel (e.g., sel = 0 for every empty cell), and sel = 0 does **not** mean the cursor is at a fixed place — it means the cursor is on an empty cell (or on a cell whose record is 0). **To navigate reliably, read `row` (`0x030007a1`) and `col` (`0x030007a0`) alongside sel.** The diag script should be extended with these two bytes (they are plain IWRAM bytes; no new mechanism is needed).

### 2.2 Why the initial sel is 2

The cursor starts on the grid cell whose record offset-0 is 2 (the 2nd item in the MENU's item list = item 139 → destination 2/4). The initial `(row, col)` is set by the kind-0 layout / display-fn initialisation (the exact initialiser was not isolated; the initial sel = 2 is the observed fact and is consistent with the cursor starting on item 2's cell).

### 2.3 The sel = 0 trap (why "no D-pad direction recovers sel from 0")

This is the most important behavioural finding, and it follows directly from the code:

1. **Right/Left move `col` by exactly ±1 with no item check.** If the neighbouring cell is empty, the cursor is now on an empty cell → `record.offset_0 = 0` → **sel = 0**.
2. The exit path then scans **left** for an item. If the row contains **no item at all to the left of the cursor**, the scan decrements `col` past 0. There is **no lower-bound check** in the scan loop (`0x08008ab0`–`0x08008acc`): `col` is a byte, so it underflows to 255, 254, … and the loop keeps reading `record[row*width + col]` at out-of-range indices until it happens to read a nonzero offset-0 (stale/garbage data) or wraps. In practice the cursor ends up in an undefined column and sel stays 0.
3. **Up/Down do not recover it** because the Up/Down scan looks for a cell with offset-4 == 0 in the *same column*. Once `col` has underflowed (or is sitting on an empty column with no valid cells above/below), the scan finds nothing and the cursor does not move. Hence: **sel = 0 is (in practice) a one-way trap on this screen** — exactly as observed live ("NO D-pad direction recovers sel from 0").

**Do not press Left/Right from the start position** (see §5). If sel does reach 0, the reliable recovery is to **reload the checkpoint** (QS1 `sunny21-entry`), not to keep pressing D-pad directions.

---

## 3. The fragment map screen (the screen actually live)

The live screen (fragment `0x084aa220`) is set up and driven differently from the MENU, but it uses the same cursor RAM and the same grid semantics.

### 3.1 Setup — op 0x13 (`0x08001e2c`)

Fragment `0x084aa220`:
```arm
0x084aa220: op 0x0a
0x084aa224: NATIVE 0x0801165d        ; flag 0x13 set/clear (marker animation)
0x084aa22d: BRFLAG flag19 sense=1 → 0x084aa25e
0x084aa235: NATIVE 0x0801165d
0x084aa23e: BRFLAG flag19 sense=1 → 0x084aa252
0x084aa246: op 0x13  (00 01 38 16 67 08)   ; entry 0, value 1, ptr 0x08671638
0x084aa24d: JMP 0x084aa2af
0x084aa2af: OP05
0x084aa2b0: BR var96==0 → 0x084aa2af      ; ← live pc: wait for var96 ≠ 0
0x084aa2ba: RET?
```
The three `flag19` branches select one of three data pointers (`0x08671638`, `0x086716c4`, `0x08671750` — they differ in a single byte at offset `0x1e`: `0x3a` / `0x3b` / `0x3f`).

**Op 0x13 handler (`0x08001e2c`) — decoded:**
- Operands: byte0 = entry index, byte1 = value byte, next 4 bytes = data pointer (or a small index 0–15 resolved via the table at `0x03002ba0`).
- Writes into a struct array whose base is the pointer at **`0x03003060`**, **44 bytes per entry** (`entry = base + index*44`):
  - `[entry+0]` = value byte (here 1).
  - `[entry+0x18]` = data pointer (here `0x08671638` etc.), if nonzero.
- Sets advance = 6, opcode = 0 (op 0x13 is 7 bytes).

### 3.2 The three map-data pointers are NOT sunflower positions

Dumped (probe `mapnav_e.py`): the data at `0x08671638`, `0x086716c4`, `0x08671750` begins `8c 00 02 00 00 00 05 00 00 a7 05 a3 fe fe a4 f0 …` and repeats with small variations. This is **compressed map/graphics data** (a record stream), not an `(x, y)` table. The sunflower positions are *not* recoverable from these three pointers by inspection.

### 3.3 Per-frame driver for the struct array

- Per-frame driver `0x08000984` calls `0x08000d30` first, which reaches the struct updater **`0x0800d2f0`**: it iterates the entries at `[0x03003060]` (count = byte at the literal near `0x0800d318`), and for each entry whose value byte is nonzero and ≠ `0xff`, calls `0x0800d32c` → **`0x0800d350`** (the entry interpreter).
- `0x0800d350` reads `[entry+0x18]` (data pointer) and `[entry+0]` (type byte) and dispatches:
  - type `0x84` → `0x0800d560` (animation: decrement `[entry+1]`, set `[entry+0x1c]`)
  - type `0x91` → `0x0800d958` (position/alpha easing on `[entry+0x1e]`)
  - type `0x97` → `0x0800da50` (movement: `[entry+0x22] += [entry+0x26]`, `[entry+0x24] += [entry+0x28]`)
  - type `0x9f` / `0xa0` → `0x0800dd90` (movement + flag-set at `[0x03002189+0xfa]` for `0x9f`)
  - type `0xae` → `0x0800f4f8`
  - otherwise → the data parser at `0x0800d3fa`, which dispatches on `(first_data_byte − 0x80)` through a **RAM jump table at `0x020002d4`** (built at runtime; contents not statically recoverable) via `0x0800e57f4`.
- The **select-one** helper **`0x0804a834`** clears the value byte (`[entry+0] = 0`) of *every* entry in the struct array except the one whose index is passed in. This is the "exactly one entry selected" primitive for the map objects. It has no direct BL caller in `0x08000000`–`0x080e0000` (verified with a capstone BL decoder checked against known calls) — it is most plausibly reached via a function pointer or from code above `0x080e0000`; do not treat the absence of a BL caller as evidence it is dead.

**Open item (labelled):** the fragment screen's *D-pad reader* — the exact function that converts a D-pad press on this screen into a cursor move and a sel write — was not pinned to a single address. The strongest candidates are the per-frame UI state machine **`0x08004548`** (called by the per-frame driver; reads A/B edge via `input_helper(3,1)` into `[0x03001fa0]`, then dispatches on the struct at `[0x03000608]`) and the struct-updater/type-handler chain above. What *is* established is that the fragment screen updates the same `(row, col)` cursor RAM and the same sel (`0x03001fac`) as the MENU engine, and that the live behaviour matches the grid model of §1. The MENU kind-1 engine (§1) is therefore the correct model to navigate by, even though the fragment's own reader is a sibling path.

---

## 4. The pred table at `0x084aab54` — decoded (it is NOT a position table)

The dest-map trace left this open. It is now decoded.

- The MENU op at `0x080570c7` is `24 06 78 70 05 08 54 ab 4a 08` → `MENU count=6, items_ptr=0x08057078, pred_ptr=0x084aab54`.
- The predicate function **`0x0800810c`** (op 0x22 handler) is a **recursive-descent evaluator for a small bytecode language**. It reads a u16 from the pred pointer, advances the pointer by 2 (stored via the literal at `0x0800810e`), and dispatches on bit fields of the u16:
  - `r1 = word & 0xe000` (top 3 bits), `r6 = word & 0x1e00` (bits 9–12, the "opcode"), `r2 & mask` → passed to `0x0800824c` (a flag/word lookup).
  - The dispatch compares `r6` against `0xc00`, `0x600`, `0x800`, `0x1000`, `0x1400`, `0x1200`, `0x1c00`, `0x1a00`, `0x1800`, … (branches at `0x0800812e`–`0x080081a4`), with recursion at `0x080081a6` / `0x080081c0` (nested predicates).
- The table's first 9 u16s are `0x1a00` (`00 1a` ×9), then `0x0000`, then `0x5e00, 0x3e10, 0x5e10, 0x3e60, 0x7401, 0xbe60, …`. These are **bytecode instructions** (opcode `0x1a00` = bits 9–12 value `0xd` = 13, repeated), not coordinates.
- **Conclusion: the pred table contains no sunflower (x, y) positions.** It is a program that decides, per item, whether the item is in the menu. Do not use it for navigation. The sunflower grid positions live in the menu-item descriptors reached via the r8 table (`0x08468020`, indexed by `byte[0x03002150]`), whose entries are function-pointer tables (`0x08467bf0`, `0x08467bd8`, `0x08467bc0`, `0x08467c38`, …) — the per-item structs' `[0x10]`/`[0x11]` fields are the grid width/height for that item's descriptor (probe `mapnav_p.py`). The specific descriptor selected for the destination map (i.e. the value of `byte[0x03002150]` on this screen) was not determined statically; see §6.

---

## 5. Explaining the live observations

All three live observations follow from the grid model (§1) plus a sparse sunflower layout.

### 5.1 Why Up/Down do not change sel from 2

Up (`0x40`) and Down (`0x80`) are **scans, not single steps**. Each scans the *same column* for the first cell whose record offset-4 field is 0. From the starting cell (item 2):

- Either there is **no row above/below in the same column** (the cursor is already at the top/bottom edge of the grid in that column), or
- every cell above/below in that column has offset-4 ≠ 0 (blocked/occupied), so the scan exhausts and **the cursor does not move at all**.

In both cases `row` and `col` are unchanged, so `record[row*width+col].offset_0` is unchanged, so **sel stays 2**. This is *not* a missed input — it is the scan finding nothing to move to. (A long hold does not help: the scan is re-run each frame with the same result; and if the D-pad word is edge-triggered on this screen, a hold is a single step anyway — see §5.3.)

### 5.2 Why Left/Right move sel to 0

Left (`0x20`) and Right (`0x10`) move `col` by **exactly ±1 with no item check and no scan**. The cells immediately left and right of the starting cell are **empty** (no sunflower; `record.offset_0 = 0`). So after one Left or one Right press the cursor is on an empty cell → **sel = 0**. This also tells us the sunflowers are **not horizontally adjacent** in the grid — the layout is sparse, with at least one empty column between the starting sunflower and its horizontal neighbours.

### 5.3 Holds vs taps (inference, labelled)

The MENU kind-1 D-pad read uses `input_helper(0xf0, 2)`. Whether word 2 (`0x03000824`) is the *held* or the *edge* D-pad word determines whether a hold repeats. The live evidence (a 1.0–3.0 s hold producing at most one grid step, and no sel change for Up/Down) is consistent with **edge-triggered movement on this screen: one grid step per press**. **Recommendation: use single short D-pad taps (one press = one step), and verify `row`/`col`/`sel` after each tap.** Long holds are not a substitute for repeated taps here, and they risk the cursor walking into the sel = 0 trap (§2.3) without the operator noticing.

### 5.4 The initial sel = 2

The cursor starts on the cell for item 2 (MENU item index 2 = item 139 → destination 2/4). This is the layout's initial cursor placement (set by kind-0/display-fn initialisation), not a D-pad result.

---

## 6. The correct D-pad sequence to sel = 3 (2/8)

**Direct answer: the exact sequence cannot be given from static analysis alone, because the sunflower grid positions were not recovered** (§4 — the pred table is bytecode, the map-data pointers are compressed graphics, and the r8 descriptor selected on this screen was not pinned). What follows is the movement model plus the procedure that *will* determine the sequence live. Do not use "Down×2 then A" — that was an unconfirmed assumption in the dest-map trace and is inconsistent with the grid model (Down is a *scan*, not a fixed step, and from the start position Down does not move at all).

### 6.1 What is known about the layout

- The menu has 6 items in a grid of `width` columns × `height` rows (from the item descriptor `[r5+0x10]` / `[r5+0x11]`).
- The starting cell (item 2) has **empty cells immediately left and right** (§5.2) and **no scannable cell directly above/below in its column** (§5.1).
- Therefore item 3 (2/8) is **not** one column left/right of item 2, and **not** reachable by a single Up/Down scan in item 2's column. It is at a different `(row, col)` — most plausibly in a different column *and* a different row (a diagonal neighbour in grid terms), or in the same row but two or more columns away.
- **Inference (labelled, moderate confidence):** the sunflowers are laid out to mirror the Sunny Peak map geography, so item 3 (2/8) is most plausibly reached by first moving to a *different column* via the Up/Down scan (which jumps to the next valid cell in a column) and then a Left/Right step — or by a combination of Up/Down scans that land on an intermediate sunflower, from whose column a Left/Right step reaches item 3. The exact path depends on the grid, which must be read live.

### 6.2 Recommended live procedure (to map the grid, then navigate)

1. **Extend the diag script** to also log `row = u8[0x030007a1]` and `col = u8[0x030007a0]` alongside `sel`, `var96`, and `pc`. (These are plain IWRAM bytes.) Confirm the emulator is running (fresh diag mtime) before every input.
2. From the map screen (sel = 2), **single-tap** each direction once, recording `(row, col, sel)` after each tap, reloading QS1 (`sunny21-entry`) after any tap that sends sel to 0. This maps the reachable neighbours of the start cell:
   - If a **Down** tap moves the cursor (row increases, sel becomes a nonzero value), note the new sel — that is the item below. Repeat Down from there if needed.
   - If an **Up** tap moves the cursor, note likewise.
   - **Do not tap Left/Right from the start cell** — they are known to land on empty cells (sel = 0).
3. Once the grid is mapped (each sunflower's `(row, col)` and sel), navigate to item 3's cell with the minimal tap sequence, then **A-press (clean ~2.0 s hold, as for the world-map A)** to confirm. Verify sel = 3 on the diag line *immediately before* the A-press.
4. **If sel ever reads 0, reload QS1 immediately** — do not try to recover with further D-pad presses (§2.3).

### 6.3 Why "Down×2 then A" is wrong

Down is not "move down one cell". It is a *scan* that jumps to the first scannable cell below in the same column, or does not move at all. From the start position Down does not move (live, 3 attempts). Pressing it twice therefore does nothing (or, if the first press *had* moved, the second would scan from the new position — unpredictable without the grid). The dest-map trace's "Down×2 then A" assumed a list cursor; the engine is a 2D grid cursor.

---

## 7. Why A at sel = 0 landed in 2/1 stuck at `0x084aa355` (not the title screen)

### 7.1 What the SWITCH handler does when sel = 0

SWITCH handler, op `0x1d` (`0x080029fc`), literals resolved (probe `mapnav_b.py`):

```arm
0x08002a04: ldr r0, [pc, #0x14]   ; r0 = 0x03001fac (sel)
0x08002a06: ldrh r3, [r0]          ; r3 = sel
0x08002a08: cmp r3, #0
0x08002a0a: bne 0x08002a28         ; sel != 0 → dispatch
; --- sel == 0 path ---
0x08002a0c: ldr r0, [pc, #0x10]   ; r0 = 0x03000014 (advance)
0x08002a0e: lsls r1, r1, #2        ; r1 = n*4
0x08002a10: adds r1, #1            ; r1 = n*4+1
0x08002a12: str r1, [r0]           ; advance = 4n+1
0x08002a14: ldr r0, [pc, #0xc]    ; r0 = 0x03000010 (opcode)
0x08002a16: strb r3, [r0]          ; opcode = 0
0x08002a18: b 0x08002a58           ; return (no dispatch)
; --- sel != 0 path ---
0x08002a28: ...                    ; target = table[sel-1]
0x08002a3e: ...                    ; copy 4 bytes (target addr) to operand buffer 0x030005e8
0x08002a4c: ldr r0, [r5]           ; r0 = [0x030005e8] (target)
0x08002a4e: str r0, [r6]           ; script pc [0x03002c50] = target
0x08002a52: str r0, [r7]           ; [0x03000014] = 0
0x08002a56: strb r0, [r1]          ; [0x03000010] = 0
```

For the destination SWITCH at `0x080570d1` (`n = 6`): sel = 0 sets **advance = 25**. The script engine advances the pc past the whole SWITCH (2 + 4·6 = 26 bytes), landing on the next command at **`0x080570eb`** (op `0x17`), then **`0x080570ed`: `LOAD scene 0`** — the title screen. **This is the dest-map trace's prediction, and it is correct for a genuine sel = 0 at SWITCH time.**

### 7.2 Why live it went to 2/1 instead

The live result (scene 2, sub 1 = 2/1) is **inconsistent with sel = 0 at the moment the SWITCH ran**. It is consistent with **sel = 1** at that moment, because SWITCH target[0] for sel = 1 is `0x0805714c` = **RELOAD 1** (2/1). The two readings are reconciled as follows (inference, labelled — the exact instant sel changed was not captured):

- **Most likely: the diag read of sel = 0 was stale, or sel changed between the read and the A-press.** The A-press is processed by the map screen's input handling, which (on confirm) re-derives the selection from the cursor. If the cursor was on an empty cell (sel = 0), the confirm path evidently resolved to **item 1** (the first/default sunflower, 2/1) rather than to "no selection". The kind-1 exit's snap-left behaviour (§1.6) is the mechanism by which an empty-cell cursor is resolved to a real item — on the fragment screen the equivalent resolution landed on item 1.
- **Alternative (also consistent):** the Left/Right presses that "moved sel to 0" had actually left the cursor in a state where a subsequent A-press re-read the grid and found item 1 (e.g., the snap-left scan, which has no lower-bound check, wrapped `col` and landed on item 1's cell). Either way, **sel = 1, not 0, was the value the SWITCH dispatched on.**

**Practical rule: do not trust a single diag line's sel = 0 as the value at confirm time.** Verify sel on a *fresh* diag line immediately before the A-press, and treat sel = 0 as "do not press A" — reload instead.

### 7.3 Why it then stuck at pc `0x084aa355` in 2/1

`0x084aa355` is the `BR var96==0` inside the wait loop at `0x084aa354`, which belongs to fragment **`0x084aa2d9`**:

```arm
0x084aa2d9: op 0x3f
0x084aa2db: op 0x13
0x084aa2e2: JMP 0x084aa354
0x084aa354: OP05
0x084aa355: BR var96==0 → 0x084aa354      ; ← stuck pc (var96 = 0, never advances)
```

This fragment is called from 17 sites (`0x080519b0`, `0x08053469`, `0x080911e6`, `0x0809b7a2`, `0x0809c5cf`, `0x080a425b`, `0x080a5528`, `0x080a84dd`, `0x080aa9fa`, `0x080af0cb`, `0x080afb50`, `0x080b65ce`, `0x080cb228`, `0x080cb2bb`, `0x080dc506`, `0x080df22a`, `0x080df6e9` — probe `mapnav_i.py`). It is a "show something, then wait for var96" fragment, of the same family as `0x084aa220` and `0x084aa20b` (the latter is called from 2/1 at `0x08057da9`).

The deadlock mechanism (established): the fragment waits for **`var96 != 0`**, but `var96` (`0x020039f0`) is only (re)set by **OP41** (the `VAR96 = INPUT CELL` copy) in a room's main loop, or by the menu engine on confirm. After the RELOAD 1 into 2/1, the script entered a path that called a var96-wait fragment **before** the 2/1 main loop (`0x08057502`: `OP05; PLAYERLOOP; OP41; BR var96==0`) was running — so OP41 never executed, `var96` stayed 0, and the wait loop never exits. A and B presses do not help because the input CELL is only copied into var96 by OP41, which is not running. **This is a genuine deadlock, not a slow cutscene — recovery is by reloading QS1.** (Whether the 2/1 entry itself or a RELOAD side-path calls `0x084aa2d9` was not pinned: BFS from the 2/1 entry setup CALLs `0x08057825` / `0x080575b9` does not reach it via script CALLs alone, so the call likely goes through a NATIVE or the RELOAD mechanism. Open item — see §8.)

**Note:** this also explains why the earlier QS2-copy load landed in the same stuck wait loop (`pc 0x084aa355`, `var96 = 0`) — that load path also entered 2/1 with var96 = 0 and hit the same fragment before the main loop started.

---

## 8. Summary of findings and open items

### Established (static, with addresses)

| # | Finding | Evidence |
|---|---|---|
| 1 | D-pad input for menus is read per-frame by kind-1 (`0x0800881c`) / kind-2 (`0x08008870`) via `input_helper 0x08009754`: A/B edge = `helper(3,1)`, D-pad = `helper(0xf0,2)`; bits: A `0x01`, B `0x02`, Right `0x10`, Left `0x20`, Up `0x40`, Down `0x80` | `mapnav_l.py`, `mapnav_m.py` |
| 2 | Cursor is a 2D grid: **row `0x030007a1`, col `0x030007a0`**; grid width `[r5+0x10]`, height `[r5+0x11]`; record table `0x030007b0` (12-byte records, `[+0]` = 1-based item position, `[+4]` = blocked bit) | `mapnav_l.py`, `mapnav_m.py`, `mapnav_n.py` |
| 3 | Right/Left = `col ± 1`, clamped, **no item check** → landing on an empty cell gives sel = 0. Up/Down = **column scans** for the first cell with offset-4 == 0; no move if none found | `mapnav_m.py` |
| 4 | Empty-cell snap-left in the kind-1 exit (`0x08008a8e`): scans left for an item, with **no lower-bound check on `col`** (underflow) — this is why sel = 0 is effectively unrecoverable by D-pad | `mapnav_n.py` |
| 5 | **sel (`0x03001fac`) is derived** from the grid position (`record[row*width+col].offset_0`), not moved by the D-pad directly. The MENU handler stores the display fn's return in sel | `mapnav_b.py`, `mapnav_n.py` |
| 6 | Fragment map screen (`0x084aa220`) is the live screen (world-map side), not the MENU. Setup via op 0x13 (44-byte struct at `[0x03003060]`, `[entry+0x18]` = map-data pointer). Per-frame updater `0x0800d2f0` → interpreter `0x0800d350` → data parser `0x0800d3fa` (RAM jump table `0x020002d4`) | `mapnav_c.py`–`mapnav_k.py` |
| 7 | Pred table `0x084aab54` is a **bytecode program** for predicate evaluator `0x0800810c`, not sunflower positions. The three op-0x13 map-data pointers are compressed graphics, not position tables | `mapnav_e.py`, `mapnav_o.py` |
| 8 | SWITCH sel = 0 sets advance = `4n+1` and skips to the next command → `LOAD scene 0` (title) for the destination SWITCH. The live 2/1 landing therefore means sel was **1, not 0**, at SWITCH time | `mapnav_a.py`, `mapnav_b.py` |
| 9 | Stuck pc `0x084aa355` is the `BR var96==0` wait in fragment `0x084aa2d9` — a var96 deadlock (OP41 not running, var96 = 0). Recovery is QS1 reload, not button presses | `mapnav_i.py`, `mapnav_j.py` |
| 10 | MENU handler stores display-fn return in sel (`strh r0, [0x03001fac]` at `0x08002e62`); kind = `u16[0x03001f84]`; kind-4 exit path and pending-sel `0x03002a70` govern B/cancel | `mapnav_b.py`, `mapnav_l.py` |

### Open items (not established — do not treat as fact)

1. **Sunflower grid positions** for the destination map (which `(row, col)` each of items 138–143 occupies, and the grid `width`/`height`). Needs the value of `byte[0x03002150]` on this screen (selects the r8 descriptor at `0x08468020`) and the per-item descriptors it points to. **Live resolution:** extend the diag with `row`/`col` and map the grid by single taps (§6.2).
2. **The fragment screen's exact D-pad reader** (which function converts a D-pad press on fragment `0x084aa220`'s screen into a cursor move/sel write). Prime candidates: per-frame UI state machine `0x08004548` and the struct-updater/type-handler chain. The MENU kind-1 engine is the correct *model* to navigate by, but the fragment's reader is a sibling path.
3. **The exact call path from the A-press (RELOAD 1) to fragment `0x084aa2d9`** (stuck pc `0x084aa355`). The 2/1 entry setup CALLs do not reach it via script CALLs alone; the path likely goes through a NATIVE or the RELOAD mechanism.
4. **The provenance/sense of `u16[0x030021d4]`** (the bit word behind record offset-4). The scan behaviour establishes that offset-4 ≠ 0 blocks landing; the bit's source was not traced.

### Practical rules for the live operator (derived from the above)

- **Never press Left/Right from the starting sel = 2 position** — the adjacent cells are empty and sel = 0 is effectively unrecoverable by D-pad.
- **Never press A while sel reads 0** — verify sel = 3 on a *fresh* diag line immediately before confirming; if sel = 0, reload QS1.
- **Use single D-pad taps, not holds**, and read `row` (`0x030007a1`) + `col` (`0x030007a0`) + `sel` after each tap.
- **Do not use "Down×2 then A"** — Down is a column scan, not a fixed step.
- If the game lands at pc `0x084aa355` (var96 wait), it is deadlocked — **reload QS1**; no button press will advance it.

---

## Appendix — key addresses

| Symbol | Address | Notes |
|---|---|---|
| MENU handler (op 0x24) | `0x08002e10` | stores display return in sel |
| Display fn | `0x080084dc` | kind dispatch via table `0x08008528`, kind = `u16[0x03001f84]` |
| Kind-0 (layout) | `0x08008544` | builds record table `0x030007b0` |
| Kind-1 (input/nav) | `0x0800881c` | D-pad grid navigation (this report) |
| Kind-2 (input read) | `0x08008870` | `input_helper` calls |
| Input helper | `0x08009754` | `(mask, index)` → `u16[0x03000820+index*2] & mask` |
| Input poller | `0x08009614` | builds `0x03000820` from `KEYINPUT` |
| SWITCH handler (op 0x1d) | `0x080029fc` | sel = `u16[0x03001fac]`; sel = 0 → advance `4n+1` |
| Predicate evaluator | `0x0800810c` | bytecode interpreter; pred table `0x084aab54` |
| Op 0x13 handler | `0x08001e2c` | 44-byte struct at `[0x03003060]` |
| Struct updater | `0x0800d2f0` | per-frame, via per-frame driver `0x08000984` |
| Entry interpreter | `0x0800d350` | type dispatch (`0x84`/`0x91`/`0x97`/`0x9f`/`0xa0`/`0xae`) |
| Data parser | `0x0800d3fa` | RAM jump table `0x020002d4` |
| Select-one helper | `0x0804a834` | clears non-selected struct entries |
| Per-frame UI state machine | `0x08004548` | A/B edge → `[0x03001fa0]`; struct `[0x03000608]` |
| Fragment (map screen) | `0x084aa220` | wait loop `0x084aa2af`/`0x084aa2b0` |
| Fragment (stuck wait) | `0x084aa2d9` | wait loop `0x084aa354`/`0x084aa355` |
| Fragment (2/1 caller) | `0x084aa20b` | called from 2/1 at `0x08057da9` |
| World-map A-press routine | `0x080d004c` | CALLs fragment `0x084aa220` when `flag2 == 0` |
| Destination MENU | `0x080570c7` | 6 items, `items 0x08057078`, `pred 0x084aab54` |
| Destination SWITCH | `0x080570d1` | n = 6; sel 3 → `0x0805715a` = RELOAD 8 (2/8) |
| Cursor row / col | `0x030007a1` / `0x030007a0` | bytes |
| Cursor count | `0x030007a8` | available-item count |
| Record table | `0x030007b0` | 12-byte records |
| sel (SWITCH index) | `0x03001fac` | u16, 1-based |
| Menu kind | `0x03001f84` | u16 |
| Pending-sel | `0x03002a70` | u16 |
| r8 descriptor table | `0x08468020` | indexed by `byte[0x03002150]` |
| Struct-array base ptr | `0x03003060` | 44-byte entries (op 0x13) |
| Input state | `0x03000820` | 4× u16 words |
