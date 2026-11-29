# Tile selector / attr-patch bit semantics — static trace (2026-11-05)

Read-only static trace. No emulator, no savestates, no repo edits.
Base ROM: `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`.
Scripts: `~/workspace/hamtaro/ts_a.py` … `ts_s.py` (plus one inline check).
Tools: hamtools (`events.walk`), Capstone (Thumb, literal-pool resolved).

## Headline — the patch-bit question is answered, and the s42 route is wrong

1. **The 0x0400 bit is required for AUTO (walk-on) triggering only, NOT for
   ACTION (X-press) triggering.** A bare `0x0001` / `0x0006` / `0x000c` **is a
   functional ACTION selector**: press X (A) while standing on the tile and the
   tile selector produces sel 1 / 6 / 12. The live negatives (stepping onto the
   sel-1 tile holding Down; pinning onto a sel-6 tile) are fully explained:
   neither pressed X, so no ACTION selector was ever produced.
2. **The "patch values" were never new at VAR130=2.** The small values
   (`0x0001`/`0x0006`/`0x000c`) are in the **default blob** (`0x0831efb0`)
   itself. Live VAR130=2 map = default blob + patch A, verified with **0 diffs
   over all 36 rows**. Patch A only *removes* the default's sel-7/8 tiles
   (zeroes them) and adds `0xf000` walls. The premise "VAR130=2 gains patch
   values" is incorrect — the values were present at VAR130=1 too, just not
   recognised as selectors (they lack the 0x0400 bit).
3. **CORRECTION to the s42 trace: sel 1 does NOT lead to 4/2.** Case 1
   (sel 1, `0x08084835`) opens a 4-item word menu if FLAG6 is set, else returns
   to the main loop — it contains **no RELOAD**. The RELOAD 2
   (`0x0808488f`) sits in case 2 (`0x0808486d`), which is **dead code**: the
   main loop intercepts VAR96==2 *before* the SWITCH and routes it to the
   award-caller (`0x080847f8`). So even a correct ACTION sel-1 (X on the tile)
   cannot reach 4/2. The s42 "sel 1 + Down → RELOAD 2" route is wrong on both
   counts (wrong case, and the case it names is unreachable).
4. **The only reachable RELOAD 2 in scene 4 is the 4/0 hub router's**
   (`0x080843c1`), taken when entering the hub with **VAR15==2**. No scene-4
   script sets VAR15=2 and no hub menu offers it. Test-only route: force
   VAR15=2, LOAD 4 → router → RELOAD 2 → 4/2 (procedure in §6).
5. **The live, natural next step at VAR130=2 is 4/1 → 4/7, not 4/1 → 4/2.**
   Case 5 (sel 5) is live: walk onto the Tile-A sel-5 AUTO tile at **(12,2)**
   while holding Left → RELOAD 7 → 4/7. From there the room-level RELOADs
   4/7→4/3 and 4/3→4/4 exist (provisional — exact sel/gates need a follow-up
   trace). **VAR136 is a multi-room story counter**: its writers outside 4/1
   are all in **4/4** (`0x0808b71d`=4, `0x0808b7d5`=1, `0x0808ba65`=2,
   `0x0808bac6`=6, `0x0808c3df`=5). The intended VAR130 2→3 progression is:
   explore Sandy Bay rooms (4/4 raises VAR136), re-enter 4/1 with VAR136≥2,
   entry machine sets VAR130=3, cutscene B → VAR130=4. The 4/1 5-item menus
   (also VAR136=3) are *not* reachable at VAR130=2 because patch A zeroes the
   sel-7/8 tiles (see §3/§5).

---

## 1. The tile selector native `0x0800761c` — disassembled (traced)

Thumb, literal-pool resolved (`ts_a.py`). Single caller `0x080068a6`
(per-frame interaction path; runs before the NPC record scan `0x08007e28`).
Args: `r0` = input bits (u8), `r1` = entity index (u8). It fetches the player
entity (`[0x03002d88]` + idx·`0x68`), computes origin
`((x_raw+vx)>>16, (y_raw+vy)>>16)`, direction `([ent+0x60]-1)&3`, then:

- Tile A = feet tile, via `0x08007738` (feet = origin + (20,28) px, /8).
  Returns a pointer into the attr array (base `[0x03002bec]`, stride u16
  `[0x02000138]`, i.e. `base + (row·stride + col)·2`).
- Tile B = feet + facing lookahead, via `0x080077bc` (vectors at `0x08467bb0`,
  multipliers at `0x08467ba8`; facing west/east/up → 3 tiles, down → 1).
- `r2 = [TileA]`, `r1 = [TileB]`, then the decision (addresses are the
  disassembled instructions):

```
0x08007684: r2 = ldrh [TileA]; r1 = ldrh [TileB]
0x08007688: r0 = 0x80 << 3            ; 0x0400
0x0800768c: r0 &= r2                  ; TileA & 0x0400
0x0800768e: cmp r0, #0
0x08007690: beq 0x080076a8            ; bit 10 clear -> try Tile B
0x08007692: r0 = 0x3f & r2            ; TileA low 6 bits
0x08007696: bl 0x08007708             ; WRITE selector = TileA & 0x3f
0x0800769a: b 0x080076f4              ; return
0x080076a8: r0 = 0x80 << 4            ; 0x0800
0x080076ac: r0 &= r1                  ; TileB & 0x0800
0x080076ae: cmp r0, #0
0x080076b0: beq 0x080076bc            ; bit 11 clear -> try A-press
0x080076b2: r0 = 0xf0 << 2            ; 0x03c0
0x080076b6: r0 &= r1                  ; TileB & 0x03c0 (bits 6-9)
0x080076b8: r1 = r0 >> 6              ; selector = TileB bits 6-9
0x080076ba: b 0x080076e2              ; -> bl 0x08007708 (write selector)
0x080076bc: r0 = 8; r7 &= 8           ; input_bits & 0x08 (A button)
0x080076c0: cmp r7, #0
0x080076c2: beq 0x080076f4            ; A not pressed -> NO selector, return
0x080076c4: r0 = 0x3f & r2            ; TileA low 6
0x080076c8: cmp r0, #0
0x080076ca: beq 0x080076d4            ; TileA low 6 == 0 -> try Tile B
0x080076cc: r2 = r0; bl 0x08007708    ; WRITE selector = TileA low 6
0x080076d2: b 0x080076f4
0x080076d4: r0 = 0x3c0; r1 &= r0      ; TileB bits 6-9
0x080076da: r0 = r1 << 0x10; cmp r0,#0
0x080076de: beq 0x080076ea            ; TileB bits 6-9 == 0 -> NO selector
0x080076e0: r1 = r0 >> 0x16           ; selector = TileB bits 6-9
0x080076e2: bl 0x08007708             ; WRITE selector
0x080076ea: [0x03001f98] |= 2         ; status bit 1 only, no selector
0x080076f4: return
```

Writer `0x08007708`: `strh r0 -> [0x03001fac]` (the produced selector),
`[0x03001f98] |= 2`, `[0x03000794] = 0`. On **no match it does not write
`[0x03001fac]`** — a logged selector value can be stale (already known;
re-confirmed here: the only write to `[0x03001fac]` in this function is via
`0x08007708`).

### Exact semantics (traced)

| Tile A value | Tile B value | A pressed? | Result |
|---|---|---|---|
| bit 10 (`0x0400`) set | — | — | **AUTO** selector = Tile A low 6 bits |
| bit 10 clear | bit 11 (`0x0800`) set | — | **AUTO** selector = Tile B bits 6–9 |
| bit 10 clear | bit 11 clear | yes | **ACTION** selector = Tile A low 6 if nonzero, else Tile B bits 6–9 if nonzero, else none |
| bit 10 clear | bit 11 clear | no | no selector |

**Consequences (traced):**
- `0x0400` is required for AUTO (walk-on) only. A bare `0x0001` is a
  functional **ACTION sel-1** tile; `0x0006` = ACTION sel-6; `0x000c` =
  ACTION sel-12; `0x0007`/`0x0008` = ACTION sel-7/8; `0x000b` = ACTION
  sel-11. They are not "non-functional" — the live tests never pressed X on
  them, so the ACTION branch never ran.
- The ACTION branch reads the **feet tile** (Tile A), not the facing tile.
  Standing on the tile and pressing X produces the selector. (Tile B is only
  consulted on A-press if Tile A's low 6 bits are zero.)
- `0xf000` (solid/wall) has neither bit 10 nor bit 11 set and low 6 bits 0,
  so it produces no selector in any branch. `0x0000` (open floor) likewise.
- The tile selector reads the attr array at base `[0x03002bec]` with stride
  `[0x02000138]` (= 48 for 4/1). The 4/1 attr map lives at `0x0201e2d0`
  (36 rows × 48 cols, 3456 bytes); the patch dst `0x0201e63c` is inside that
  range (see §3).

## 2. Tile-B decoding — `0xf8c0` (traced)

`0xf8c0` = `1111 1000 1100 0000b`. Bit 11 (`0x0800`) is set; bits 6–9 =
`(0xf8c0 >> 6) & 0xF` = `0x3E3 & 0xF` = **3**. So the row-36 mat is Tile-B
sel 3, exactly as the prior traces stated. Confirmed by the native's Tile-B
branch (`0x080076a8`–`0x080076ba`: `0x0800` test, mask `0x03c0`, `>> 6`).
Same decoding: `0xf840` → Tile-B sel 1; `0xf880` → Tile-B sel 2;
`0x0880` → Tile-B sel 2; `0x0840` → Tile-B sel 1 (the 2.12 values).
Note: the row-36 `0xf8c0` mat is **not in the 4/1 default blob** (36 rows,
rows 0–35); it is stale RAM from the previous room (Clubhouse 1/1's identical
south-exit mat) that the tile selector still reads, because the attr RAM is
42 rows and the blob only initialises 36. It produces VAR96==3 (learn
handler) live, as observed — it is not a 4/1 exit.

## 3. What the patch values actually encode (traced)

### The op 0x35 layout (corrected)

The `s42_common.annot` reading of op 0x35 (`len=u16(a+1) src=u32(a+3)
dst=u32(a+7)`) is **wrong for this op**. Raw bytes of the three patch writes
in routine `0x080863ff`:

```
0x0808643a: 35 <src u32> <dst u32> <u16> <u16> <u16>   (15 bytes)
  patch B: src=0x0831f174 dst=0x0201e63c  f1=0x0030 f2=0x000e f3=0x0060
0x0808644a: patch C: src=0x0831f1dc dst=0x0201e63c  f1=0x0030 f2=0x000e f3=0x0060
0x0808645a: patch A: src=0x0831f250 dst=0x0201e63c  f1=0x0030 f2=0x000e f3=0x0060
```

All three patches write to the **same dst `0x0201e63c`**. The trailing u16s
decode as a 2D blit: `f1=0x30` (48 = bytes per source row = 24 u16),
`f2=0x0e` (14 rows), `f3=0x60` (96 bytes = 48 u16 = destination row stride).
So each patch is **14 rows × 24 cols**, blitted at attr index
`(0x0201e63c − 0x0201e2d0)/2 = 438` = **(row 9, col 6)**, covering rows
9–22, cols 6–29. The blit is a **full overwrite including zeros** (a zero
patch entry erases the underlying default value).

### Default blob vs patches (traced, LZ77-decompressed)

| blob | src | len | small values (counts) |
|---|---|---|---|
| default | `0x0831efb0` | 3456 B (1728 u16, 36×48) | `0x0001`×15, `0x0006`×20, `0x0007`×13, `0x0008`×13, `0x000c`×6; plus `0x0402`×36, `0x0403`×22, `0x0404`×1, `0x0405`×1, `0xf000`×116 |
| patch A | `0x0831f250` | 672 B (336 u16) | `0x0001`×9, `0x0006`×14, `0x000c`×6, `0xf000`×26; **no `0x0007`/`0x0008`** |
| patch B | `0x0831f174` | 672 B | `0x0001`×9, `0x0006`×7, `0x0007`×7, `0x0008`×5, `0xf000`×46 |
| patch C | `0x0831f1dc` | 672 B | `0x0001`×9, `0x0006`×3, `0x0009`×5, `0x000a`×5, `0x000b`×6, `0xf000`×56 |

### Verification against the live VAR130=2 map (traced)

`default blob + patch A` (2D blit, 24 cols/row, dst idx 438) reproduces
`/tmp/attr_41c_var130_2.txt` with **0 diffs over all 36 rows** (`ts_g.py`).
`default alone` differs in 56 cells (all rows 16–17: the default's
`0x0007`/`0x0008`/`0xf000` that patch A zeroes). `default + patch B` differs
in 57 cells; `default + patch C` in 62. So the live VAR130=2 map is
**exactly** default + patch A.

**Therefore (traced):**
- The small values are **not patch inventions and not new at VAR130=2**.
  They are ACTION selectors baked into the **default blob**. Patch A only
  *removes* the default's sel-7/8 tiles (its blit region rows 9–22, cols
  6–29 covers all 13 sel-7 tiles — (16,15–19), (18,12), (19,12), (20,12),
  (22,15–19) — and all 13 sel-8 tiles — (16,20–24), (18,27), (19,27),
  (20,27), (22,20–24)) and adds `0xf000` walls.
- The patch dst `0x0201e63c` **is inside the tile-selector read range**
  (attr base `0x0201e2d0`, 36 rows × 48 cols). There is no "different RAM
  region" issue. The patches write exactly where the tile selector reads.
- The live VAR130=2 ACTION tiles (from the verified map) are:
  - sel 1 (`0x0001`): rows 14–16, cols 27–31 (15 tiles).
  - sel 6 (`0x0006`): row 12, cols 3–9 and 20–30; row 17, cols 33–34
    (20 tiles).
  - sel 12 (`0x000c`): row 14, cols 12–17 (6 tiles).
  - sel 7 / sel 8: **absent** at VAR130=2 (zeroed by patch A).
  - AUTO tiles (unchanged from VAR130=1): sel 2 (`0x0402`) row 35, cols
    3–38; sel 3 (`0x0403`) col 2, rows 13–34; sel 4 (`0x0404`) (35,2);
    sel 5 (`0x0405`) (12,2).
- **VAR130→patch indexing is 1-based (traced, resolved).** The blob routine
  `0x080863ff`: op 0x07 loads the default blob, then BLOB-SEL VAR130 +
  SWITCH n=11 → [`0x0808645a`(A), `0x0808645a`(A), `0x08086439`(none),
  `0x08086439`(none), `0x0808643a`(B)×5, `0x0808644a`(C), `0x08086439`(none)].
  Selector k → targets[k−1] (see §4), so VAR130 1–2 → patch A, 3–4 → none
  (default only), 5–9 → patch B, 10 → patch C, 11 → none. The live
  VAR130=2 map matching default+patch A (and *not* default alone) proves
  the 1-based reading; the 0-based reading (VAR130=2 → no patch) is falsified.
  Consequence: at VAR130 3–4 the default's sel-7/8 tiles are present again;
  at VAR130 5–9 patch B restores sel 7/8; at VAR130 10 patch C provides
  sel 9/10/11 (the only sel-9/10/11 tiles anywhere in scene 4).

## 4. Case 1 (sel 1) re-dump — the s42 route is wrong (traced)

### Main-loop dispatch (`0x08084559`, traced)

```
0x08084559: op 0x05
0x0808455a: NATIVE 0x08049835
0x08084561: op 0x21
0x08084562: op 0x41 selector -> VAR[96]
0x0808456a: op 0x30 VAR[96]==4 -> 0x080845e0   (exit handler)
0x08084574: op 0x30 VAR[96]==2 -> 0x080847f8   (award-caller)
0x0808457e: op 0x30 VAR[96]==3 -> 0x080847e1   (learn handler)
0x08084588: op 0x1d SWITCH n=13 [0x08084835, 0x0808486d, 0x08084891,
             0x080848b5, 0x080848cf, 0x080848e9, 0x0808490f, 0x080849ff,
             0x08084aef, 0x08084b53, 0x08084bb7, 0x08084c35, 0x08084c5b]
```

Raw bytes confirm the three intercepts (`30 00 60 00 04 00 …`,
`30 00 60 00 02 00 …`, `30 00 60 00 03 00 …`).

### SWITCH indexing — 1-based, confirmed two ways (traced)

- kb `event_scripts.md`: op 0x1d "selector 1 chooses first; selector zero
  falls through"; "selector *k* reads entry *k*, even past N".
- Handler `0x080029fc` disassembled (`ts_m.py`): reads selector from
  `[0x03001fac]`; if 0 → fall through; else `r0 = (selector − 1) · 4`,
  `pc = targets + r0`. So **selector k → targets[k−1]**.
- Therefore sel 1 → targets[0] = `0x08084835`; sel 2 → targets[1] =
  `0x0808486d`; sel 5 → targets[4] = `0x080848cf`; sel 6 → targets[5] =
  `0x080848e9`; sel 12 → targets[11] = `0x08084c35`.

### Case 1 (sel 1, `0x08084835`) — full dump (traced)

```
0x08084835: NATIVE 0x080498f5          (button recompute -> flags 6-15)
0x0808483a: FLAG[6]==1 -> 0x08084847   (A held? -> word menu)
0x08084842: JUMP 0x08084559            (else: back to main loop, nothing)
0x08084847: CALL 0x084a9eee
0x0808484c: MENU count=4 ids=0x084aab26 preds=0x084aab54
0x08084856: SWITCH n=4 [0x08084c81, 0x08084e42, 0x08084e67, 0x080850bf]
0x08084868: JUMP 0x08084559
```

**Case 1 has no RELOAD, no Down/Left check, and no fall-through to the
RELOAD-2 block.** It opens the generic 4-item word menu when FLAG6 is set,
otherwise it does nothing. (FLAG6 is a live-button flag set by the recompute
native `0x080498f5`; see below.)

### The RELOAD 2 block is in dead case 2 (traced)

```
0x0808486d (SWITCH targets[1], i.e. sel 2):
  NATIVE 0x080498f5
  FLAG[13]==1 (Down) -> 0x0808487f     ; RELOAD 2 path
  JUMP 0x080845be                      ; fall-through flag checks
0x0808487f: op 0x3b; CALL 0x084aba08; op 0x02; CALL 0x084a9fcc
0x0808488f: RELOAD 2
```

Referrers of `0x0808486d`: **only** the main-loop SWITCH (`0x08084588`).
But sel 2 never reaches the SWITCH: VAR96==2 is intercepted at `0x08084574`
→ award-caller `0x080847f8` (CALL award routine `0x080d0fb0`, CALL
`0x08084659`, JUMP main loop). **Case 2 is dead code; the RELOAD 2 at
`0x0808488f` is unreachable via normal dispatch.** The same applies to case 3
(sel 3 → learn handler `0x080847e1`, so the RELOAD 7 at `0x080848b3` in case 3
is dead) and case 4 (sel 4 → exit handler `0x080845e0`, so its Down/Left
branches are dead). The only RELOAD 2 in the whole 4/1 script range besides
the hub router's is this dead one (whole-range census: RELOAD 2 only at
`0x080843c1` (hub router) and `0x0808488f` (dead case 2)).

**This falsifies the s42 live walkthrough step "4/1 → 4/2: trigger sel 1 in
4/1, hold Down → RELOAD 2".** Sel 1 never reaches the RELOAD-2 block, and
the block's own case (sel 2) is intercepted before the SWITCH. The parent's
live sel-1 step failing is therefore expected twice over: (a) no X was
pressed, so no ACTION selector was produced at all; (b) even with X, sel 1
leads only to the word menu / nothing, never to RELOAD 2.

### What the other live cases do (traced)

- **Case 5 (sel 5, `0x080848cf`) — LIVE.** NATIVE recompute;
  FLAG11 (Left)==1 → `0x080848a3` → **RELOAD 7** (→ 4/7); FLAG6==1 →
  `0x080848e9` (case-6 menu); else JUMP `0x080845be` (FLAG9 → learn,
  FLAG8 → award, FLAG6 → menu `0x0808480f`).
- **Case 6 (sel 6, `0x080848e9`) — LIVE.** 4-item word menu, SWITCH →
  [`0x08084c81`, `0x08084e38`, `0x08084e71`, `0x080850b5` (Digdig routine)].
- **Case 12 (sel 12, `0x08084c35`) — LIVE.** 4-item word menu, SWITCH →
  [`0x08084c81`, `0x08084e38`, `0x08085071`, `0x080850b5`]. Item 3
  (`0x08085071`) sets VAR437=1 and PLACEs ent 30 at (13,16) then (6,16)
  (this is how ent 30 gets placed; VAR437==0 at the checkin, so ent 30 is
  unplaced until this menu item is used).
- **Case 7 (sel 7, `0x0808490f`) — the FLAG169 / VAR136 menu.** VAR18=16;
  VAR133==2 → 1-item menu; VAR130==5/6 → alternate menu; VAR132<3 →
  5-item menu (ids `0x0808646a`, item 5 → `0x080850dd`); else 4-item menu.
  Item 5 of the 5-item menu (`0x080850dd`) sets **VAR136=3** (at
  `0x080850f1`, gated VAR136>=3 → skip). Cases 8/9/10/11 have the same
  5-item-menu structure (item 5 → `0x080850dd` or `0x08085148`, the second
  VAR136=3 handler at `0x08085160`).
- **Exit handler (VAR96==4, `0x080845e0`)**: CALL `0x080843ed`, BLOB-SEL
  VAR96, SWITCH n=4 → [LOAD 4 (hub), CALL, JUMP loop, LOAD 10 (world map)].
  VAR96==4 → targets[3] = LOAD 10. So the sel-4 AUTO tile (35,2) → world
  map (already known live).

### FLAG6 identity (traced, with one provisional step)

Button recompute `0x080498f5` (Thumb from `0x080498f4`, pool-resolved):
reads input u16 `[0x03001f54]`; splits it as `(input & 0x00f0)` via
helper(`0x08009754`, 0) and `(input & 0x030f)` via helper(., 1); the helper
ANDs the masked input with a table entry at `[0x03000820 + 2·r1]`; the
combined value is stored to `[0x0201d0b0]`, then `<< 6` OR'd into the flag
array `[0x03002170]` preserving flags 0–5 — so the button value occupies
**flags 6–15**. The helper's table `[0x03000820]` is RAM-initialised, so its
exact entries are **provisional** statically; the natural identity reading
(consistent with the live-verified FLAG10=Right, FLAG11=Left, FLAG12=Up,
FLAG13=Down, i.e. D-pad bits 4–7 → flags 10–13) is FLAG6=A, FLAG7=B,
FLAG8=Select, FLAG9=Start, FLAG14=R, FLAG15=L. Under that reading, case 1's
FLAG6 gate is "A still held when the handler runs" — i.e. pressing X on a
sel-1 tile and *holding* it opens the word menu; tapping X and releasing
before the handler runs returns to the main loop. Either way case 1 never
reaches 4/2, so FLAG6's exact identity does not change the route conclusion.

## 5. What the patch values mean — summary table (traced)

| value | meaning | AUTO? | ACTION? | present at VAR130=2? |
|---|---|---|---|---|
| `0x0401`–`0x0405` etc. (bit 10) | Tile-A selector = low 6 | yes | (also via ACTION) | yes (sels 2,3,4,5) |
| `0x0800`+bits 6–9 (bit 11) | Tile-B selector = bits 6–9 | yes | (also via ACTION) | yes (sel 3 mat, stale) |
| `0x0001`, `0x0006`, `0x000c` | ACTION selectors 1, 6, 12 | no | **yes, on X** | yes |
| `0x0007`, `0x0008` | ACTION selectors 7, 8 | no | **yes, on X** | **no — zeroed by patch A** |
| `0x0009`, `0x000a`, `0x000b` | ACTION selectors 9, 10, 11 | no | **yes, on X** | no — only in patch C (VAR130=10) |
| `0xf000` | solid / no selector | no | no | yes |
| `0x0000` | open floor / no selector | no | no | yes |

## 6. Live procedures / alternative routes

### A. Trigger sel 1 / sel 6 / sel 12 at VAR130=2 (traced — correct expectation)

These are ACTION tiles: **standing on them does nothing; X must be pressed
while standing on one.** Pin Hamtaro onto the tile, pin OFF, then press X
(Tab+X hold ~1s, or a tap — a *tap* is preferable for case 1, so FLAG6/A is
released by the time the handler runs).

- **Sel 1:** feet on any of rows 14–16, cols 27–31 → X → sel 1 → case 1 →
  word menu (if A held) or nothing (if A released). **Does NOT go to 4/2.**
  Use only to confirm the ACTION decoding (menu_diag should show a 4-item
  menu, SEL=1).
- **Sel 6:** feet on row 12, cols 3–9 or 20–30, or row 17, cols 33–34 → X →
  sel 6 → case 6 → 4-item word menu. (Also reachable via case 5 + FLAG6.)
  Confirms the ACTION decoding. Does not advance VAR130/VAR136.
- **Sel 12:** feet on row 14, cols 12–17 → X → sel 12 → case 12 → 4-item
  word menu. **Item 3 of this menu** (`0x08085071`) sets VAR437=1 and places
  ent 30 — the only known way to place ent 30. Worth doing once for the
  sel-13 record, but it does not advance VAR130/VAR136.
- **Sel 7 / sel 8:** **not available at VAR130=2** (zeroed by patch A).
  Do not hunt for them in the current checkin. They return at VAR130 3–4
  (no patch) or 5–9 (patch B).

### B. The live natural exit: 4/1 → 4/7 via sel 5 + Left (traced)

The sel-5 tile at **(12,2)** is Tile-A AUTO (`0x0405`). Procedure:
pin Hamtaro to (12,3) (one tile east of the sel-5 tile), pin OFF, then
**Tab+Left hold** to walk west onto (12,2) while still holding Left. On the
step-on, sel 5 → case 5 → FLAG11 (Left)==1 → **RELOAD 7 → 4/7**.
(Approaching from the east while holding Left is the point: Left must be held
at the instant case 5 runs its button recompute. If Left is not held, case 5
falls through to the FLAG6/FLAG8/FLAG9 checks and no exit fires; step off and
retry.) This is the only live RELOAD exit out of 4/1 via the tile dispatch
(the other is sel 4 → world map).

### C. The 4/1 → 4/2 route must come from elsewhere (traced)

- **Hub router (test-only, concrete):** the only reachable RELOAD 2 in scene 4
  is the hub router's (`0x080843c1`). Procedure (test-only): set **VAR15=2**
  (byte var 15 at `0x0200399f`), then LOAD scene 4 (hub). The router at
  `0x08084300`: VAR15>=1 → skip menu → BLOB-SEL VAR15 → VAR15=0 → SWITCH
  n=19 → targets[1] = `0x080843c1` → **RELOAD 2 → 4/2**. (Natural entry
  from the world map sets VAR15=1 → RELOAD 1 → 4/1; the hub's own menus do
  not offer VAR15=2 — the 6-item hub menu → RELOAD 1, 5, 6, 15, 8, 14, and
  the 9-item hub menu sets VAR15 ∈ {1, 5, 6, 15, 8, 1} or VAR96 ∈ {2, 3, 4}.
  No scene-4 script writes VAR15=2. A world-map 9-item menu item sets
  VAR15=2 (`0x080c6d4b`), but that menu's UI trigger is unpinned — see open
  items. So the hub-router route is test-only unless that menu is pinned.)
- **Natural continuation (provisional):** 4/1 →(B)→ 4/7 → 4/3 → 4/4.
  Room-level RELOADs exist in live SWITCH cases: 4/7's room SWITCH (n=11,
  `0x0808f529`) contains RELOAD 3 (`0x0808f9d0`, in cases `0x0808f9bc` /
  `0x0808f996`); 4/3's room SWITCH (n=8, `0x08089959`) contains RELOAD 4
  (`0x08089bfc`, in cases `0x08089bf2` / `0x08089be6` / `0x08089b9a` /
  `0x08089bc0`) and RELOAD 2 (`0x08089bf0`, same cases). **But** 4/7 and 4/3
  use a different dispatch idiom than 4/1 (VAR96==0 → room SWITCH; else an
  op 0x28 subtype SWITCH n=5), so which sel/subtype reaches those RELOADs
  is **not yet verified** — a follow-up trace of the 4/7 and 4/3 main loops
  (and the subtype `[0x03002c40]` semantics) is needed before this route can
  be driven live. Do not assume the s42 room-exit list ("4/7→1,3,6",
  "4/3→2,4,7") is per-selector correct; it was over-merged through shared
  tail code.
- **VAR130 progression (traced — the actual next milestone, not 4/2):**
  VAR136 is a multi-room story counter. Whole-ROM census of VAR136 writers:
  `0x080850f1`=3 and `0x08085160`=3 (4/1 5-item-menu item 5, unreachable at
  VAR130=2 — see §5), plus **all in 4/4**: `0x0808b7d5`=1, `0x0808ba65`=2,
  `0x0808b71d`=4, `0x0808c3df`=5, `0x0808bac6`=6 (room attribution by entry
  range: 4/4 entry `0x0808aa80` ≤ addr < 4/5 entry `0x0808c7f0`). So the
  intended path to VAR130=3 is: reach 4/4, advance its story (VAR136≥2),
  re-enter 4/1 — the entry machine (`0x08084612`: VAR130==2 and VAR136>=2
  → 3, op 0x32 at `0x08084638`) sets VAR130=3, then cutscene B (seven TEXTs)
  → VAR130=4. At VAR130=4 (no patch) the sel-7/8 ACTION tiles return, which
  unlocks the FLAG169 step (2-item menu item 1 → Ta-Dah + FLAG169=1 +
  VAR130=7) and the s42 Steps 0–7 (with the correction that the 4/1→4/2 leg
  is via the hub router or the 4/7→4/3→4/2 chain, **not** via sel 1).
  VAR130 writer census (whole ROM, 12 — matches the sel7 trace):
  `0x0808462f`=1, `0x08084642`=3, `0x08084da3`=6, `0x08084dfd`=7,
  `0x0808532d`=2, `0x080853c6`=4, `0x080854f6`=9, `0x080855a5`=9,
  `0x08085700`=10, `0x08086832`=8, `0x08087c37`=5, `0x08088486`=11.
  FLAG169 writers (whole ROM, 2 — matches): `0x08085906`=1, `0x08085732`=0.

## 7. Corrections to prior traces (traced)

1. **s42 "4/1 → 4/2 via sel 1 + Down → RELOAD 2" — wrong.** Sel 1 →
   case 1 (word menu / nothing); the RELOAD 2 is in case 2, which is dead
   (VAR96==2 intercepted before the SWITCH). Do not retry the sel-1 step.
2. **"VAR130=2 gains patch values (sel 1/6/12)" — wrong.** The values are in
   the default blob; VAR130=1 had them too. What patch A changes at VAR130=2
   is *removing* sel 7/8 and adding walls. The live VAR130=2 map is default +
   patch A, 0 diffs.
3. **`s42_common.annot` op 0x35 layout — wrong.** Correct layout: op(1),
   src u32, dst u32, u16, u16, u16 (15 bytes total). The old reading
   (`len=u16(a+1) src=u32(a+3) dst=u32(a+7)`) produced nonsense
   (`len=61812 src=0xe63c0831 dst=0x300201`). The VRAM writes at
   `0x080846de` / `0x08085890` / `0x0808590e` / `0x080866de` are tile-graphics
   uploads (dst `0x0601xxxx`), not attr writes — only the three writes in
   `0x080863ff` target the attr map (`0x0201e63c`).
4. **VAR130→blob indexing — resolved: 1-based.** VAR130 1–2 → patch A,
   3–4 → none, 5–9 → patch B, 10 → patch C, 11 → none. (Proven by the live
   VAR130=2 map matching default+patch A.)
5. **The 4/1 row-36 `0xf8c0` mat is stale 1/1 data**, not a 4/1 attr tile
   (the default blob has no `0xf8c0`; the blob is 36 rows, the mat is row
   36). It still produces Tile-B sel 3 because the tile selector reads the
   42-row attr RAM. Do not treat it as 4/1 geography.

## 8. Open items

- (a) The 4/7 and 4/3 main-loop dispatch idiom (VAR96==0 → room SWITCH;
  else op 0x28 subtype SWITCH n=5): which sel/subtype reaches the RELOAD 3
  (4/7→4/3) and RELOAD 2/4 (4/3→4/2 / 4/3→4/4)? Needed before driving the
  4/1→4/7→4/3→4/2 chain live. Also what sets the subtype `[0x03002c40]`
  (1/2/3) — tile selector, record scan, or word-reaction natives?
- (b) The world-map 9-item menu (`0x080c6d0d`, called from `0x080c6ef9`,
  `0x080c7ff4`, `0x080c9b02`): what UI is it, and does its item 2 (VAR15=2)
  lead to scene 4 (→ hub router → RELOAD 2 → 4/2) naturally? Its ids table
  (`0x080c6c5c`) does not decode as word ids — needs a menu-id-format check.
- (c) The button-recompute helper table `[0x03000820]` (RAM-initialised):
  exact FLAG6/7/8/9/14/15 → button mapping. Provisional identity reading
  (FLAG6=A) is consistent with live FLAG10–13 but the table entries were not
  recovered statically. Only matters for fine menu timing, not for routing.
- (d) The 4/1 entry cutscene's VAR136 gate is now explained by the 4/4
  writers, but the exact 4/4 story events that set VAR136=1/2/4/5/6 (and
  their triggers/NPCs) are unpinned — needed for the live VAR136-raising
  walkthrough in 4/4.
- (e) The 4/2 sel-1 tile + Up RELOAD-1-before-VAR130=8 hazard (from the s42
  trace) stands, but is moot until 4/2 is actually entered.

## Files

- Report: `~/workspace/hamtaro/tile_selector_report.md` (this file).
- Scripts: `~/workspace/hamtaro/ts_a.py` (tile selector + helpers),
  `ts_b.py` (blob routine + patch A), `ts_c.py` (live map + patches B/C +
  default blob), `ts_d.py` (VAR130=1 dump, setup calls, blit geometry),
  `ts_e.py` (op 0x35 at `0x080846de`, second blob-routine caller),
  `ts_f.py` (default blob at the extra positions, all op 0x35 in scene 4),
  `ts_g.py` (default+patch vs live, 0 diffs), `ts_h.py` (case 1, main loop,
  hub router, button recompute), `ts_i.py` (VAR96 checks, award/learn/exit
  handlers, all RELOAD 2, referrers, button recompute ARM/Thumb),
  `ts_j.py` (button recompute pool resolution, VAR15 writers, hub menu ids),
  `ts_k.py` (helper `0x08009754`, 0x08084427 context, world-map area select),
  `ts_l.py` (cases 5/6/7/12, hub 9-item SWITCH referrers, world-map menu),
  `ts_m.py` (SWITCH handler `0x080029fc`, dispatch table),
  `ts_n.py` (hub 9-item SWITCH, scene-4 entries), `ts_o.py` (4/7 and 4/3
  main loops), `ts_p.py` (4/7/4/3 SWITCH RELOADs, VAR136 handlers),
  `ts_q.py` (4-item-menu item targets, VAR136-handler referrers),
  `ts_r.py` (VAR136/VAR130/FLAG169 writer censuses),
  `ts_s.py` (scene-4 entries, VAR136-writer room attribution).

No AP logic was encoded. No repo, emulator, or savestate was modified.
