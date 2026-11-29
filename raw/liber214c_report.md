# liber214c — 2.14 sel-5 menu navigation anomaly, re-check + test-only unblock

Static ROM analysis only. Emulator, savestates and repo untouched.
Starting points: `liber214b_report.md`, `lib2_*.py`, and the live observation that the
sel-5 menu (ent 16, scene 2/14) let the parent select Hamigos at VAR416==0
(VAR416 0→1, verified live) but at VAR416==1 D-pad Down stops at Digdig (item 4)
and can never reach Hamigos (item 5), across every input method tried.

Scripts: `lib3_a.py`–`lib3_l.py` (this session). Raw outputs in `/tmp/lib3_*_out.txt`
(ephemeral; re-run the scripts to regenerate).

---

## 0. Verdict

**(a) Hamigos IS reachable at VAR416==1 via the real menu — Down×4 from Hamha.**
The static code shows the sel-5 menu is **identical** at VAR416==0 and VAR416==1:
no VAR416-dependent branch, count, item list, config, or skip-bit difference anywhere
in the handler, the record-init, or the menu builder. There is no off-by-one
(the Down bound is row 4 and Hamigos is row 4) and the Down-skip mechanism is
inert (its bitmask is reset to 0 by op `0x45` immediately before the menu opens).

**The live block is therefore NOT explained by the menu code.** It is real and
consistent (a hard stop at exactly item 4 across short taps, 2–10 s holds,
Tab fast-forward, and direct `--window` key events), so it is not a one-off
missed input — but no static cause for it exists in the handler or builder.
The most likely explanations, ranked in §2.5, are (1) the live menu at
VAR416==1 is the **4-item generic word menu**, not the 5-item sel-5 menu
(a 4-item menu caps the cursor at Digdig by construction), or (2) a
runtime/input-delivery state the static code cannot see. **§3 gives the live
diagnostic (five RAM reads) that distinguishes these in one look.**

**(b) The test-only unblock is fully specified and sufficient.**
Setting byte VAR416 (`0x02003b30`) to 2 **plus** installing the VAR416==2 attr
blob (ROM `0x082aea40`, decompressed, first **3840 bytes** to attr-map RAM
`0x0201e2d0`) replicates exactly the persistent effects of the 1→2 case-5
routine. The sel-9 AUTO tail that follows is unconditional once the blob's
tiles are live, and it sets VAR56=1, VAR416=4, VAR125=1 itself and reinstalls
the default blob. No other persistent state from the cutscene is needed.
Full Lua recipe in §4. **Test-only, same category as the FLAG127/FLAG270
forcing — do not encode any of this as AP logic.**

---

## 1. Task 1 — sel-5 handler: no VAR416-dependent menu difference

### 1.1 Handler walk (0x08065eb7)

| Addr | Op | Decoded |
|---|---|---|
| `0x08065eb7` | `0x2d` | VAR[18] = 16 |
| `0x08065ebb` | `0x30` | if VAR[416]==2 → `0x08065c6a` (skip the menu) |
| `0x08065ec5` | `0x1e` | CALL `0x084a9eee` |
| `0x08065eca` | `0x24` | MENU count=6, ids `0x080674ec`, preds `0x080674f4` |
| `0x08065ed4` | `0x1d` | SWITCH n=6 → `[0x080660a4, 0x08066155, 0x080661f6, 0x080662c8, 0x0806634b (case 5), 0x080663f0 (case 6)]` |

**The only VAR416 branch in the handler is `==2` (skip).** At VAR416==0 and
VAR416==1 the identical path runs: CALL → MENU → SWITCH. There is no second
op `0x24`, no different handler, and no `==1` branch anywhere in the handler.

Op `0x30` operand layout (from the raw bytes, e.g.
`30 00 a0 01 02 00 6a 5c 06 08` at `0x08065ebb`): var = u16 at command+2
(`0x01a0` = 416), value = u8 at command+4 (`0x02`), target = u32 at
command+6 (`0x08065c6a`). (An earlier decoder in this session read the var
at command+1 and produced VAR[40960]; the raw bytes confirm var 416.)

### 1.2 The MENU operands are immediates — no VAR416 dependence

Op `0x24` at `0x08065eca`, raw bytes
`24 06 ec 74 06 08 f4 74 06 08`: count = 6, ids_ptr = `0x080674ec`,
preds_ptr = `0x080674f4`. The ids and preds are fixed pointers into ROM:
ids `[1,2,3,4,57,0]` = [Hamha, Hif-hif, Tack-Q, Digdig, Hamigos, (none)],
preds `[0x1a00,0x1a00,0x1a00,0x1a00,0x3e7f,0x5e7f]` (liber214b §2).
Nothing in the command varies with VAR416.

### 1.3 CALL 0x084a9eee — op 0x45, no VAR416 dependence

Raw bytes at `0x084a9eee`: `45 09 00 00 00 00 1f …` — op `0x45` (6 bytes:
opcode + 5 operands `09 00 00 00 00`) followed by op `0x1f` (return).

Op `0x45` handler = `0x08002eb9` (dispatch table `0x08467434`, op `0x45` →
`0x08002eb9`; disassembled from `0x08002eb8`). It reads the 5 operand bytes
and writes:

- `[0x03002150]` = operand[0] = **`0x09`** (menu layout id 9)
- `[0x03001f48]` = operand[1] = `0x00`
- **`[0x030021d4]` = 0** (u16 store of 0 — the skip bitmask is RESET)
- struct `0x030005e8` +2/+0/+1 = operands[2..4] (all `0x00` here)
- `[0x03002a70]` = struct+2, then a byte-var lookup

No VAR416 read, no conditional. It runs identically before every sel-5 menu.

### 1.4 Record-init: same list at VAR416==0 and VAR416==1

Record-init `0x080673a2` (walked):

| Addr | Op | Decoded |
|---|---|---|
| `0x080673a2` | `0x31` | (record-list setup) |
| `0x080673ac` | `0x35` | install default blob `0x082ae5c0` → `0x0201e2d0` |
| `0x080673bb` | `0x31` | (record-list setup) |
| `0x080673c5` | `0x30` | if VAR[416]==2 → `0x080673ec` |
| `0x080673cf` | `0x30` | if VAR[416]==4 → `0x080673fb` |
| `0x080673d9` | `0x20` | (fall-through) |
| `0x080673eb` | `0x1f` | return |

The init branches **only** on VAR416==2 and VAR416==4. At VAR416==0 and
VAR416==1 it takes the identical fall-through path, so the record list
(ent 16 sel-5 first, list A `0x080674c0`) and the installed default attr blob
are the same. The X at the pinned feet cell therefore hits the same record
(ent 16, sel-5) and the same handler in both states.

### 1.5 Conclusion (Task 1)

**There is no VAR416-dependent menu difference.** No second op `0x24`, no
different handler, no different record list, no different layout. The menu
opened at VAR416==1 is the identical 6-item (5-visible) menu opened at
VAR416==0.

---

## 2. Task 2 — menu builder: cursor max, skip logic, and why the live block is not in the code

### 2.1 The builder and its state machine (0x080084dc)

Op `0x24` handler = `0x08002e11`. It copies ids_ptr/preds_ptr into a struct
at `0x030005e8`, reads u16 `[0x03001f84]` (menu state), and calls the builder
`0x080084dc` (count, ids_ptr, preds_ptr). The builder is a per-frame state
machine on `[0x03001f84]` (jump table at `0x08008528`):
state 0 = build, 1 = render, **2 = input**, 3, 4 = done, 5, 6.

**Build (state 0)** resets and rebuilds fresh on every open:

- `[0x030007a8]` (visible count) = 0
- `[0x030007a0]` (cursor col/X) = 0
- `[0x030007a1]` (cursor row/Y) = 0
- `[0x030007ac]` = 0
- `[0x03000798]` = preds_ptr, `[0x030007a4]` = ids_ptr

It then evaluates each of the 6 items' preds via `0x0800810c` and appends
every pred-true item to the visible-entry array at **`0x030007b0`**, 12 bytes
per entry:

| Entry field | Contents |
|---|---|
| +0 (u32) | 1-based **original item index** (i+1); 0 = empty slot |
| +4 (u32) | bit (original index i) of u16 **`[0x030021d4]`** — the skip flag |
| +8 | display/rendering data (word id / text pointer) |

A later pass (state 1, `0x080085a4`–`0x080085c4`) zeroes the +0 field of
entries from `count` to 8, so the array has 9 slots and anything past the
visible count reads as empty.

**Visible count is always 5 for this menu**, in both VAR416 states and
regardless of FLAG127: items 1–4 have pred `0x1a00` (always true); item 5
(Hamigos, pred `0x3e7f` = FLAG[127]) and item 6 (id 0, pred `0x5e7f` = NOT
FLAG[127]) are exact complements, so exactly one of them is always visible.
Count = 5 either way.

### 2.2 The config — a 1×5 grid, Down bound is row 4

The config pointer r5 = `[table[layout] + count*4 - 4]`, table base
`0x08468020`, layout = byte `[0x03002150]` = **9** (set by op `0x45`, §1.3).
Layout 9's pointer array is at `0x08467ea8` (shared by layouts 6/7/8/9).
For count = 5, config = array[4] = **`0x08467cb0`**:

```
count 5 @0x08467cb0: 1a 08 67 08 b4 0b 67 08 4d 13 67 08 aa 0b 67 08
                    01 05 08 ff c8 10 00 00 64 07 67 08 b4 0b 67 08
  [0x10] = 1   (columns / stride)
  [0x11] = 5   (rows)
  [0x12] = 8, [0x13] = 0xff
```

All counts 1–9 in this layout have `[0x10]=1, [0x11]=count` (verified for
counts 1–10). So the sel-5 menu is a **1-column × 5-row grid**.

In state 2 (input) the bounds are r6 = config[0x10]−1 = 0 (columns) and
r7 = config[0x11]−1 = **4** (rows). **Down's maximum row is 4, and Hamigos
is visible row 4 (0-based). There is no off-by-one: the bound includes
Hamigos.**

### 2.3 Input handling (state 2) — the Down-skip mechanism

State 2 reads the joypad via `0x08009754` twice (edge + held/repeat), OR'd
into r4. The bits used (GBA KEYINPUT mapping, confirmed by the handlers):

| Input bit | Action |
|---|---|
| `0x01` (A) | confirm / selection path |
| `0x10` | Right: `[0x030007a0]++` if < config[0x10]−1 |
| `0x20` | Left: `[0x030007a0]--` if > 0 |
| `0x80` | **Down**: `[0x030007a1] += step`, with skip logic, bounded by config[0x11]−1 |
| `0x40` | **Up**: `[0x030007a1] -= step`, with skip logic, bounded by 0 |

**Down handler** (`0x080089dc`–`0x08008a4e`, bit `0x80`):

```
step = 1; curY = [0x030007a1]; maxY = config[0x11]-1; remaining = maxY - curY
if step > remaining: give up
loop:
    index = (curY + step) * stride + curX        (stride = config[0x10] = 1)
    entry = [0x030007b4 + index*12]               (= entry+4 = skip bit)
    if entry == 0: accept — [0x030007a1] = curY + step; play sound; redraw
    else: step++; if step <= remaining: retry; else give up
```

**Up handler** (`0x08008a50`–`0x08008a8e`, bit `0x40`) is the mirror image
(decrement with the same skip test).

So Down **skips any target cell whose entry+4 field is nonzero**, i.e. any
item whose bit in `[0x030021d4]` is 1. It does NOT skip on the basis of the
item index, the word id, or VAR416.

**The skip bitmask `[0x030021d4]`** (u16 at `0x030021d4`):

- **Reset to 0** by op `0x45` (`0x08002eb9`: `movs r1,#0; strh r1,[r2]`),
  which runs via CALL `0x084a9eee` **immediately before** the sel-5 MENU op.
- **Set** only by op `0x5b` (`0x08003eb9`: `[0x030021d4]` = u16 from the
  command). Whole-ROM census: `0x030021d4` occurs as a pool literal in
  exactly 4 places — the op `0x45` handler, the op `0x5b` handler, and two
  unrelated code fragments (`0x0800073c`, `0x08008614`) that only reference
  the address as data, not as a write.
- **Op `0x5b` does not appear** in the sel-5 handler (`0x08065eb7`), in
  CALL `0x084a9eee`, or anywhere between the op `0x45` reset and the menu
  build. So at menu-build time `[0x030021d4]` = 0, all entry+4 fields are 0,
  and **the Down-skip logic is inert**.

There is also a fix-up path (`0x08008a8e`) that runs after any movement
attempt: it reads the *current* cell's entry+0 (item index) and, if 0 (empty
cell), decrements `[0x030007a0]` (col) until it finds a non-empty cell.
In a 1-column menu the col is always 0 and every cell 0–4 is non-empty, so
this path is a no-op here.

### 2.4 Why the live block is not in the code

Putting §2.1–§2.3 together, for the sel-5 menu at VAR416==1:

- visible count = 5, config = 1×5, Down bound = row 4 ✓
- Hamigos is visible row 4 (0-based) ✓
- skip bitmask = 0, so Down accepts the 3→4 step ✓
- handler, record list, layout, and menu are identical to VAR416==0 ✓

**By the static code, Down×4 from Hamha reaches Hamigos at VAR416==1,
exactly as it did at VAR416==0.** There is no off-by-one, no skipped-item
bug, and no VAR416-dependent behaviour in the menu system.

### 2.5 What could explain the live block (hypotheses, ranked)

The live observation (Down stops at Digdig, item 4, across short taps,
2–10 s holds, Tab fast-forward, and direct `--window` key events; Up works
4→3→2→1; no wrap) is a hard, consistent stop at exactly row 3. Since the
static menu code cannot produce it, the cause must be outside that code:

1. **Wrong menu — leading hypothesis.** The live menu at VAR416==1 is the
   **4-item generic word menu** (sel-1/sel-8, table `0x084aab26`, count=4:
   Hamha, Hif-hif, Tack-Q, Digdig), not the 5-item sel-5 menu. A 4-item
   menu has config `[0x11]=4`, max row 3 = Digdig, and Down physically
   cannot go to a 5th row because there is none — exactly the observed
   behaviour, on every input method, with no flakiness. This happens if
   the X hit a different record than ent 16 sel-5 (e.g. the sel-8 ACTION
   block, rows 14–16 cols 7–11, or another ent's rect) — possible if
   Hamtaro drifted after the teleport pin was removed, or if the pin's
   reported cell and the true feet cell differ by the known +2-col overlay
   offset in 2.14 (liber214b §5). The parent's visual — Hamha cut off at
   the top and **no Hamigos row visible at the bottom** while the cursor
   sat on Digdig — is consistent with a 4-row menu and inconsistent with
   a 5-row menu (in a 5-row menu with the cursor on row 3, Hamigos on row
   4 should be visible below Digdig). **Decisive live test: read byte
   `[0x030007a8]` (visible count) while the menu is open — 4 = generic
   menu, 5 = sel-5 menu (see §3).**
2. **Input-delivery artifact in the second session.** The Down bit is not
   reaching the builder's state-2 handler (e.g. fast-forward/TAB
   interaction, window focus, or the held-repeat not firing for the 4th
   step). Weaker than (1): the parent tried direct `--window` key events
   (1 row per press, no auto-repeat) and plain key presses, and Down
   *did* move 0→1→2→3 in the same session, so the Down bit demonstrably
   reaches the handler — it is specifically the 3→4 step that never
   lands. A pure input artifact would more likely be flaky, not a hard
   stop at exactly item 4. **Decisive live test: read `[0x030007a1]`
   (cursor row) after pressing Down from Digdig — if it stays 3, the
   handler refused the step; combined with the count and bitmask reads
   this separates (1) from (2)/(3).**
3. **Runtime skip-bitmask nonzero.** `[0x030021d4]` bit 4 = 1 at VAR416==1
   (set by some path outside the handler — e.g. the 0→1 counter routine,
   the word-use screen, or a stale value op `0x45` failed to clear).
   Then Down would skip Hamigos and give up at Digdig, exactly as
   observed. The static code says op `0x45` resets the mask to 0 before
   every menu, so this requires the reset to not have run or to have been
   overwritten — not visible statically. **Decisive live test: read u16
   `[0x030021d4]` while the menu is open — 0 = skip inert (rules out
   (3)), bit 4 set = the cause.**

**Recommendation:** before forcing VAR416=2, run the §3 diagnostic once
while the menu is open. It takes one Lua read and settles whether the menu
is the 4-item or 5-item one and whether the skip bit is set. If the count
is 4, the fix is positional (re-pin to the true sel-5 feet cell and X
again) — no forcing needed. If the count is 5 and the bitmask is 0, the
block is an input-delivery artifact and the recipe in §4 is the way
forward.

---

## 3. Task 3 — live menu cursor / selected-item addresses

All addresses are IWRAM (`0x03000000` range); read with the **"System Bus"**
memory domain in BizHawk Lua (`memory.read_u8` / `memory.read_u16`).

| Address | Size | Meaning |
|---|---|---|
| `0x030007a8` | u8 | **Visible item count** (number of pred-true items). Sel-5 menu: **5**. Generic 4-item word menu: **4**. |
| `0x030007a0` | u8 | **Cursor column (X)**, 0-based. Always 0 in these 1-column menus. |
| `0x030007a1` | u8 | **Cursor row (Y)**, 0-based over *visible* entries. 0=Hamha, 1=Hif-hif, 2=Tack-Q, 3=Digdig, **4=Hamigos**. |
| `0x03001f84` | u16 | **Menu state machine.** 0=build, 1=render, **2=input**, 3, 4=done/returning, 5, 6. While navigating it must be 2. |
| `0x03001fac` | u16 | **SEL — the selected item index the SWITCH reads.** 1-based over the *original* 6-item list: 1=Hamha, 2=Hif-hif, 3=Tack-Q, 4=Digdig, **5=Hamigos**, 6="?" (id 0). This is what case 5 needs (SEL=5). It is set by the op `0x24` handler from the builder's return. |
| `0x030021d4` | u16 | **Skip bitmask.** Bit *i* = 1 means Down/Up skips original item *i*. Should be **0** (reset by op `0x45` before the menu). Bit 4 = Hamigos. |
| `0x03002150` | u8 | Menu layout id. Sel-5 menu: **9**. |
| `0x030007b0` + i*12 | 12 B/entry | Visible-entry array, i = visible index. +0 (u32) = 1-based original item index (0 = empty slot); +4 (u32) = skip bit for that item; +8 = display data. |

Diagnostic Lua (run while the menu is open; prints one line per frame):

```lua
while true do
  local cnt   = memory.read_u8(0x030007a8, "System Bus")
  local cx    = memory.read_u8(0x030007a0, "System Bus")
  local cy    = memory.read_u8(0x030007a1, "System Bus")
  local state = memory.read_u16_le(0x03001f84, "System Bus")
  local sel   = memory.read_u16_le(0x03001fac, "System Bus")
  local mask  = memory.read_u16_le(0x030021d4, "System Bus")
  print(string.format("menu cnt=%d cursor=(%d,%d) state=%d SEL=%d mask=0x%04x",
        cnt, cx, cy, state, sel, mask))
  emu.frameadvance()
end
```

Interpretation:

- `cnt=5, cy=4, SEL=5` → Hamigos is selected; press A (X) → case 5 → VAR416=2.
- `cnt=4` → the 4-item generic menu; the 5th row does not exist. Re-pin and re-X.
- `cnt=5, cy stuck at 3, mask=0x0010` (bit 4) → the skip bit is set; the
  Down-skip is the cause (runtime state, not static code).
- `cnt=5, cy stuck at 3, mask=0` → the handler refused the step for a
  reason not in the static code; treat as an input-delivery artifact and
  use the §4 recipe.

---

## 4. Task 4 — test-only VAR416=2 + attr-blob install (Lua recipe)

### 4.1 What op 0x35 writes

Op `0x35` at `0x080666f2` (in the 1→2 case-5 routine), raw bytes
`35 40 ea 2a 08 d0 e2 01 02 60 00 28 00 60 00 1f`:

| Field | Value |
|---|---|
| blob_ptr | `0x082aea40` (LZ77-compressed, GBA type `0x10`) |
| dest | **`0x0201e2d0`** (attribute-map RAM) |
| a | 96 (row stride, bytes) |
| count | 40 (rows) |
| c | 96 (dest stride, bytes) |

Op `0x35` handler = `0x08003691` (function at `0x08003690`, disassembled
this session). It:

1. Copies the 15-byte command into a struct at `0x030005e8`, resolving
   small (≤`0xf`) pointers via table `0x03002ba0`.
2. Reads the LZ77 header (`u32 [blob_ptr] >> 8` = 24-bit decompressed size
   = **4608**) and allocates a buffer (`0x0800aa20`).
3. Decompresses the blob into the buffer via `0x080e5614` = BIOS SWI `0x11`
   (`LZ77UnCompVram`).
4. Loops **count = 40** times: `CpuSet` (`0x080e5600` = BIOS SWI `0x0B`,
   r2 = 48 halfwords = **96 bytes**) from `src` to `dest`, then
   `src += a (96)`, `dest += c (96)`.

**Net effect: the first 3840 bytes (40 rows × 96 bytes) of the
LZ77-decompressed `0x082aea40` blob are written to `0x0201e2d0`–`0x0201f1d0`.**
The attr map is 48 tiles/row × 2 bytes/tile × 40 rows = 3840 bytes.

Verified independently this session (Python LZ77 decompress of the ROM
blob): decompressed length = **4608** bytes. The first 3840 bytes contain
all 180 differing bytes; **bytes 3840–4608 are all zero in both the
VAR416==2 blob and the default blob**, so copying 3840 bytes is exactly
what the game does (copying all 4608 would also be harmless, but the extra
768 bytes are never installed by the game).

### 4.2 What the blob changes (diff vs the default blob 0x082ae5c0)

**180 bytes differ, in 37 runs**, all within the first 3840 bytes.
Attr-map coordinates: row = offset//96, col = (offset%96)//2, u16 per tile.

- **Tile-A selector 9** (u16 `0x0409` = bit 10 set + low 6 bits 9) — the
  sel-9 AUTO zone:
  - row 11: cols 14–17; row 12: cols 14–18
  - rows 13–18: cols 14–22
  - rows 19–20: cols 14–17
- **Solid-tile rearrangement** (u16 `0xf000` / `0xf040` / `0xf0c0`): the
  row-12 "bamboo bridge" strip (cols 19–23, `0xf040`/`0xf0c0` → `0xf000`),
  plus `0xf000` added at row 19 col 18, row 20 col 18, rows 21–22
  cols 7–16, and removed at rows 20–23 cols 6–19. These are solidity
  markers, not selectors.

**Correction to liber214 §6:** the `0x0409` tiles at cols 15–22, rows 13–18
are **sel-9 (Tile-A)**, not sel-6. Liber214's "sel-6 = cols 15–22 rows
11–20" and "sel-10 = row 13 cols 15–17 + row 15 cols 18–22" attributions
do not match the Tile-A decoding of this blob — there is no Tile-A sel-6
or sel-10 tile in the VAR416==2 blob (the only trigger value present is
`0x0409` = sel-9). The sel-6/sel-10 may arise from Tile-B lookahead reads
of adjacent tiles, or from a coordinate shift in the earlier decode; it
needs re-verification against the tile-selector native (`0x0800761c`).
**It does not change the procedure:** both liber214 walk targets —
**(14,19)** and **(15,20)** — lie inside the `0x0409` sel-9 zone, so
walking onto either fires sel-9 → the shared AUTO tail.

### 4.3 VAR416 address — confirmed

Byte var N lives at `0x02003990 + N`. VAR416 = `0x02003990 + 416`
= `0x02003990 + 0x1a0` = **`0x02003b30`**. (Also: VAR56 = `0x020039c8`,
VAR125 = `0x02003a0d`, VAR18 = `0x020039a2`.)

### 4.4 Sufficiency — is VAR416=2 + blob enough?

**Yes.** Traced this session:

**The 1→2 case-5 routine** (`0x080664d1`) does, in order: set WORDVAR
34–37 = (72,112,112,112), VAR[225]=3, VAR[226]=4; CALL `0x084acb3c`,
`0x084afb7c`, `0x084ac917`, then the cutscene `0x080665a8`; then
**VAR[416] = 2** (`0x0806502`); return. (The 0→1 branch `0x0806648e`
is the mirror: WORDVAR 34–37 = (40,112,80,112), VAR[225]=3, VAR[226]=4,
CALLs, short callee `0x08066577`, VAR[416] = 1.)

**The cutscene `0x080665a8`** (full command list `0x080665a8`–`0x08066701`,
walked this session) sets only transient values: WORDVAR 34–37 and 44
(0x2e ops: VAR[34]=144, VAR[35]=104, VAR[36]=144, VAR[37]=128,
VAR[44]=40 then 597, VAR[55]=192 then 32), VAR[225]=4, VAR[226]=4,
VAR[228]=16, VAR[232]=3, VAR[231]=3, plus text/animation CALLs. **It sets
no flag (no op `0x46` anywhere in it)** and does not set VAR416. The
WORDVARs/VARs it writes are cutscene/animation coordinates and counters,
overwritten by the cutscene itself and not read by the AUTO tail.

**The AUTO tail `0x08065fec`** (sel-9/sel-6/sel-10 shared tail) does:
CALL `0x08057240`, CALL `0x0805727e`, op `0x3b`, **VAR[56] = 1**,
VAR[12] = 0, VAR[55] = 32, VAR[228] = 10, VAR[232] = 3, VAR[231] = 3,
then CALL `0x08066781`, then JUMP `0x08065c6a`. **It contains no VAR416
gate** (no op `0x30` on VAR416) — it fires whenever the attr-map tile
produces the selector.

**CALL `0x08066781`** (the tail's continuation) does: op `0x35` reinstall
**default blob `0x082ae5c0`** → `0x0201e2d0`; VAR[18] = 19;
**VAR[416] = 3**; **VAR[125] = 1**; CALL `0x084a9ff2`; VAR[230] = 2;
CALL `0x080d0138`, CALL `0x08066ecd`; **VAR[416] = 4**; VAR[230] = 0;
then further animation/text ops. So the tail advances VAR416 2→3→4 and
sets VAR125=1 itself, and reinstalls the default blob (removing the
sel-9 tiles) — confirming and refining liber214's "VAR56=1, VAR416=4,
VAR125=1, default blob reinstalled".

The sel-9 tile exists **only** in the VAR416==2 blob, so the game needs no
VAR416 gate on the handler — the blob's presence *is* the gate. Forcing
VAR416=2 and installing the blob reproduces exactly the state the game
itself produces, and the tail then runs its own course. **No other
persistent state from the 1→2 cutscene is needed.**

### 4.5 Lua recipe

**Option A — full blob (most faithful).** The decompressed 3840 bytes are
saved as `~/workspace/hamtaro/blob_var416_2.bin`
(md5 `0a24460c7276d9fe249b4cfb3ffe7cc6`); the default blob for rollback is
`~/workspace/hamtaro/blob_default.bin`
(md5 `8b1bf3c19c10168a0f01d01dde074cd1`). A loader reads the file and
writes it to `0x0201e2d0` (BizHawk Lua `io.open` + `memory.write_u8`,
"System Bus").

**Option B — diff patch (self-contained, no file needed).** Only the 180
bytes that differ from the default blob, as 37 (offset, hex) runs.
Saved as `~/workspace/hamtaro/test_harness/blob_var416_2_patch.lua`
(it applies the patch once at load). This is the recommended option: it
is small, it assumes the default blob is currently installed (true on
2.14 entry — the record-init installs it at `0x080673ac`), and it cannot
overwrite anything outside the 180 differing bytes.

**Combined force script** (pin VAR416=2 every frame + apply the patch
once; stop forcing once the tail advances VAR416 to 4). Save as
`~/workspace/hamtaro/test_harness/force_var416_blob.lua`:

```lua
-- TEST-ONLY: force VAR416=2 + install the VAR416==2 attr blob (Liber-T unblock).
-- Replicates the persistent effects of the 1->2 case-5 routine (counter 0x080664d1):
--   VAR416=2  +  op 0x35 blob 0x082aea40 -> attr map 0x0201e2d0 (3840 bytes).
-- Source: liber214c static trace. Do NOT encode as AP logic.
-- After the sel-9 AUTO tail fires (VAR56=1, VAR416=4, VAR125=1), REMOVE this
-- script -- the tail reinstalls the default blob itself (CALL 0x08066781).
local VAR416_ADDR = 0x02003b30
local ATTR_BASE   = 0x0201e2d0
local PATCH = {
  {1084, "0904060406040604"},
  {1180, "090406040604060400"},
  {1190, "00"}, {1192, "00"}, {1194, "00"}, {1196, "00"}, {1198, "00"},
  {1276, "09040a040a040a0406040604060406040604"},
  {1372, "090406040604060406040604060406040604"},
  {1468, "09040604060406040a040a040a040a040a04"},
  {1564, "090406040604060406040604060406040604"},
  {1660, "090406040604060406040604060406040604"},
  {1756, "090406040604060406040604060406040604"},
  {1852, "0904060406040604"},
  {1861, "f0"},
  {1948, "0904060406040604"},
  {1957, "f0"}, {1959, "00"},
  {2043, "f0"}, {2045, "f0"}, {2047, "f0"}, {2049, "f0"},
  {2053, "00"}, {2055, "00"},
  {2127, "f040f840f840f8"},
  {2135, "f0"}, {2137, "f0"},
  {2141, "00"}, {2143, "00"}, {2145, "00"}, {2147, "00"},
  {2221, "00"}, {2223, "00000000000000"},
  {2231, "00"}, {2233, "00"}, {2235, "00"}, {2237, "00"},
}
local applied = false
local function apply_patch()
  for _, e in ipairs(PATCH) do
    local off, hx = e[1], e[2]
    for k = 1, #hx, 2 do
      memory.write_u8(ATTR_BASE + off + (k-1)/2, tonumber(hx:sub(k, k+1), 16), "System Bus")
    end
  end
  applied = true
end
while true do
  local v = memory.read_u8(VAR416_ADDR, "System Bus")
  if v == 1 or v == 2 then
    if v == 1 then memory.write_u8(VAR416_ADDR, 2, "System Bus") end
    if not applied then apply_patch() end
  end
  emu.frameadvance()
end
```

**Procedure after loading the script** (Hamtaro must be in free roam in
2.14, not in a menu):

1. Confirm in the RAM log / var overlay: VAR416 = 2, and the attr map
   shows the patch (e.g. byte at `0x0201e2d0`+1084 = `0x09`).
2. Walk (or re-pin via `teleport_pin.lua`) to feet **(14,19)** [overlay
   (16,19)] or **(15,20)** [overlay (17,20)] — both are `0x0409` sel-9
   tiles in the installed blob. The sel-9 AUTO tail fires on stepping
   onto the tile (no X press needed — it is an AUTO trigger).
3. Expect: VAR56 = 1, VAR416 = 4 (via 3), VAR125 = 1, and the default
   blob reinstalled (the `0x0409` tiles gone). **Save a named checkpoint
   at VAR416=4 immediately** (slot 4 is the only plausible overwrite —
   it is already menu-contaminated — verify by md5 and back up by name;
   do not overwrite slots 5/6/7/8/9).
4. Remove `force_var416_blob.lua` (the tail has already restored the
   default blob; leaving the script loaded would re-install the VAR416==2
   blob while VAR416 is 4, which the game never does).
5. Continue the Liber-T chain per liber214 §8: re-target the teleport pin
   to sel-4 feet (16,13) [true (14,13)], X → sel-4 menu → 5th row must
   read **"Pakapaka"** (FLAG139=1 verified) → Down×4 → Pakapaka → X →
   VAR416=5 → Liber-T learned → auto RELOAD 20 → 2.20. **Note:** the
   sel-4 menu uses the same builder and the same op `0x45` reset, so the
   same navigation behaviour applies — if the §2.5 hypothesis (1)
   (wrong menu) was the cause, it can recur for sel-4; verify the count
   (`[0x030007a8]` = 5) when the sel-4 menu opens.

**Rollback:** if the patch misbehaves, remove the script and load the
slot-8 clean base (`sunny2-14-entry-2026-11-05.State`, md5
`7964becc76e8548e3427c66e0f8c0254`); the record-init reinstalls the default
blob on 2.14 entry. The full default blob is also saved as
`blob_default.bin` for a manual rewrite if needed.

---

## 5. Corrections to earlier reports

- **liber214 §6 (sel-6/sel-10 attribution):** the `0x0409` tiles at cols
  15–22, rows 13–18 are **sel-9 (Tile-A)**, not sel-6. There is no Tile-A
  sel-6 or sel-10 tile in the VAR416==2 blob. The sel-6/sel-10
  attributions need re-verification against the tile-selector native
  (`0x0800761c`). The walk targets (14,19)/(15,20) are unaffected (both
  are sel-9 tiles).
- **liber214 §8 / liber214b §6 ("use the 5th item twice"):** incomplete
  in a second way — it is not only that case 5 is the word Hamigos gated
  on FLAG127 (liber214b), but the second selection is the one that
  installs the blob and advances VAR416 to 2. The full counter is now
  pinned: 0→1 (short callee `0x08066577`, no blob) and 1→2 (long cutscene
  `0x080665a8` + blob `0x082aea40` + VAR416=2, all in counter `0x080664d1`).
- **liber214's "VAR56=1, VAR416=4, VAR125=1" for the AUTO tail:** refined
  — VAR416 goes **2→3→4** (set to 3, then to 4) and VAR125=1 is set in
  the tail's continuation CALL `0x08066781`, which also reinstalls the
  default blob. The tail itself (`0x08065fec`) sets VAR56=1 (plus
  VAR12=0, VAR55=32, VAR228=10, VAR232=3, VAR231=3).
- **Op `0x30` operand layout:** var = u16 at command+2, value = u8 at
  command+4, target = u32 at command+6 (10 bytes total). An earlier
  decoder in this session read the var at command+1 (producing the
  spurious VAR[40960]); the raw bytes confirm var 416 in every case
  cited here.
- **Op `0x1c`:** a 1-byte opcode (absent from hamtools' `OPCODE_LENGTHS`)
  that appears in the AUTO tail and the 1→2 cutscene (e.g. `0x08066012`,
  `0x08066688`). Not decoded here; it terminates the linear walks, which
  is why the tail/cutscene had to be followed via the full-ROM command
  list (`w.commands`) instead. It does not affect the persistent-state
  conclusion — every VAR/flag/attr write in both routines is accounted
  for by the surrounding decoded ops.

## 6. Open items

- The live VAR416==1 menu block has **no static cause**. Do not encode
  any menu quirk as AP logic. Run the §3 diagnostic first; if the count
  is 4, the cause is positional (wrong menu), not a game bug.
- The sel-6/sel-10 Tile-B attribution needs a re-check of the
  tile-selector native (`0x0800761c`) against the `0xf000` tiles — for
  completeness of the attr-map decode, not for the Liber-T procedure.
- The op `0x1c` (1 byte) and op `0x31` (record-list setup) semantics are
  not fully decoded; neither affects the conclusions here.
- The `force_var416_blob.lua` script in §4.5 is written here as a recipe
  only — it was **not** created as a file and **not** loaded (static task
  only, no emulator contact). The parent should create it from §4.5 (or
  use the already-saved `test_harness/blob_var416_2_patch.lua` plus a
  VAR416 pin) when ready.

---

## Appendix — scripts used (all in `~/workspace/hamtaro/`)

| Script | What it did |
|---|---|
| `lib3_a.py` | sel-5 handler, case-5/counter walks, op `0x35` census |
| `lib3_b.py` | counter callees, op `0x35` dispatch |
| `lib3_c.py` | op `0x35` + op `0x24` handlers (pool-literal annotated) |
| `lib3_d.py` | menu builder `0x080084dc` full disassembly |
| `lib3_e.py` | `[0x030021d4]` pool-literal search — found op `0x45` (reset) and op `0x5b` (set) |
| `lib3_f.py` | dispatch-table lookup: op `0x45`→`0x08002eb9`, op `0x5b`→`0x08003eb9` |
| `lib3_g.py` | record-init `0x080673a2` + sel-5 handler re-walk |
| `lib3_h.py` | LZ77 decompress of the three 2.14 blobs; op `0x35` command parse; SWI-wrapper disassembly |
| `lib3_i.py` | blob diff with tile coords; 1→2 cutscene / AUTO tail / 0→1 callee walks |
| `lib3_j.py` | full-ROM command-list dump of the cutscene and AUTO tail (bypasses the `0x1c` walk stop) |
| `lib3_k.py` | AUTO-tail continuation `0x08065c6a`, CALL `0x08066781`, counter `0x0806648e`/`0x080664d1` |
| `lib3_l.py` | generated `blob_var416_2.bin`, `blob_default.bin`, `test_harness/blob_var416_2_patch.lua` |

Files produced (all in `~/workspace/hamtaro/`):

- `blob_var416_2.bin` — decompressed VAR416==2 blob, first 3840 bytes (op `0x35` copy), md5 `0a24460c7276d9fe249b4cfb3ffe7cc6`
- `blob_default.bin` — decompressed default blob, first 3840 bytes, md5 `8b1bf3c19c10168a0f01d01dde074cd1`
- `test_harness/blob_var416_2_patch.lua` — self-contained 180-byte / 37-run diff patch (applies once at load)
- `liber214c_report.md` — this report
