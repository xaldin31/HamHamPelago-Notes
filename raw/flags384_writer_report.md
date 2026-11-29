# Flags 384–391 writer trace — "pending area unlock" flags

**Date:** 2026-11-05 (~04:00–04:30 EST)
**Scope:** static-only, read-only. ROM: `HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3/AH3E).
**Scripts:** `f384_a.py` … `f384_l.py` (all in `~/workspace/hamtaro/`).
**Builds on:** f127 (FLAG127 census), p210 (pocket→2.10), v96 (destination menu dead code), s213/dig/sboy/sboyn.

## Headline verdict

**Flag 387 (→ Sandy Bay flag 67) has exactly three writers, all in the Clubhouse
love-note / Boss chain, and each is immediately followed by a call to the
transfer invoker — so Sandy Bay is promoted to flag 67 the moment it is set.**

| Address | Flag → Area | Root | Trigger |
|---|---|---|---|
| `0x0804fe3b` | **387 → 67 Sandy Bay** | 1.1 (Clubhouse) | 1.1 routine after VAR[56]=4 "panic", gated on FLAG[360]==0 and FLAG[67]==0 |
| `0x08052c25` | **387 → 67 Sandy Bay** | 1.2 (Clubhouse) | Boss menu case 1, 1st block, gated on VAR[56]==1 or 2 and FLAG[67]==0 |
| `0x08052cac` | **387 → 67 Sandy Bay** | 1.2 (Clubhouse) | Boss menu case 1, 2nd block, same gates |

**The whole-ROM census finds exactly 7 script writes to flags 384–391
(all op 0x46, all SET =1, no clears), zero record-evaluator flag words for
384–391, and zero generic-helper (0x08001478) calls that can yield 384–391 —
except one residual toggle site (see §6), which is in a different subsystem
and cannot be the Sandy unlock.**

**The transfer routine `0x08032b3c` promotes every set pending flag 384–391
to the matching active flag 64–71 in a single pass, showing an unlock banner
per area. It runs ONLY via the 1.1 wrapper `0x080d009e`, from exactly 4
Clubhouse call sites, all in the love-note / Boss chain. It is NOT per-frame,
NOT on scene load in general, and NOT on world-map entry.**

**Consequence for the live game:** the Sandy Bay unlock does NOT require the
Arnie reunion and does NOT require VAR110==3. It requires VAR[56]==1 (set in
2.14 by the Liber-T chain) followed by the Clubhouse love-note chain. The
reorder (pre-brother VAR110==0 → 2.14) can therefore deliver the Sandy unlock
even though the reunion itself remains blocked by the pocket. See §8 for the
live prescription.

---

## 1. The transfer routine 0x08032b3c — verified

Disassembly (all addresses `%08x`):

```
push {r4,r5,r6,lr}
r4 = 0
loop:
  r5 = r4 + 0x180            ; 384 + r4
  call flag-read 0x08001458 with r0 = 384 + r4
  if set:
    r0 = r4 + 0x12          ; 18 + r4 (banner id)
    r2 = r4 * 4
    r1 = 0x084a76bc          ; area label/icon position table
    load two i16s from [r2], [r2+2]
    call 0x08008f60 with r0=18+r4, r1=1, r2=0x74 (116), r3=table[i][0],
        [sp]=table[i][1], [sp+4]=0, [sp+8]=0x086c3888 (unlock banner display)
    r0 = 384 + r4, r1 = 0
    bl 0x08001478            ; CLEAR flag 384+r4
    r0 = r4 + 0x40           ; 64 + r4
    r1 = 1
    bl 0x08001478            ; SET flag 64+r4
  loop while r4 <= 7          ; r4 = 0..7
```

So for each set pending flag it: shows a banner (position from the table),
clears the pending flag, and sets the matching active world-map flag.

**Table `0x084a76bc` (8 entries, i16 pairs — area label/icon positions):**

| index | flag → area | position (x, y) |
|---|---|---|
| 0 | 384 → 64 Clubhouse | (152, 66) |
| 1 | 385 → 65 Sunny | (182, 32) |
| 2 | 386 → 66 Fun Land | (130, 105) |
| 3 | 387 → 67 Sandy Bay | (56, 121) |
| 4 | 388 → 68 Boo Manor | (190, 117) |
| 5 | 389 → 69 Wild Woods | (88, 56) |
| 6 | 390 → 70 Spat Tower/Hula | (44, 44) |
| 7 | 391 → 71 (unknown area) | (0, 0) |

Neighbouring table `0x084a76b8` is the same table shifted by one entry
(index 0 = (0,0), indices 1–8 = the 8 area positions); the transfer routine
uses base `0x084a76bc` (= table+4), i.e. area index r4+1 in the 9-entry
table. The icon-display natives `0x08032bad` / `0x08032bfd` index
`0x084a76b8` by the area index in byte vars 0xe6/0xe5, so **area index =
(flag − 384) + 1**.

**Entry points into the transfer routine:**
- BL callers of `0x08032b3c`: **0**.
- Op 0x1c native calls to `0x08032b3c`: **0**.
- u32 literal `0x08032b3c` occurrences: **0**.
- The ONLY entry is via the Thumb pointer `0x08032b3d`: exactly **1** u32
  literal occurrence, inside the op 0x1c command at **`0x080d00b6`**
  (`1c 3d 2b 03 08`). That command lives in the thunk `0x080d00b6`, called
  only from the 1.1 wrapper `0x080d009e` (see §2).

**Note on the address:** the routine's `bl 0x08001478` instruction that sets
flag 64+r4 sits at `0x08032b88` — that is the "+0x40 flag-helper caller"
mentioned in the f127 report, and it is an *instruction inside* the transfer
routine, not a separate function. (Python `%#x` drops leading zeros; the
address is `0x08032b88`, NOT `0x080332b88`.)

---

## 2. Transfer caller chain — only from the Clubhouse

### 2.1 The 1.1 wrapper `0x080d009e` (the transfer invoker)

```
FLAG[393] = 1                 ; "unlock in progress" marker (provisional)
VAR[96] = 0
CALL 0x080cfe63
WORDVAR[34] = 0
CALL 0x080d00b6               ; thunk
return
```

The thunk `0x080d00b6`:

```
op 0x1c -> transfer native 0x08032b3c
yield loop (op 0x05; op 0x1c -> 0x08049401; WORDVAR[34] >= 210 -> exit, else loop)
CALL 0x084a9ff2
op 0x1c -> 0x0804a4c5
FLAG[393] = 0
return
```

FLAG[393] is set at the start and cleared at the end of each unlock wrapper
— an "unlock in progress" marker (provisional).

### 2.2 Call sites targeting the wrapper `0x080d009e`: exactly 4

| Call site | Root | Context |
|---|---|---|
| `0x0804f9d2` | 1.1 | 1.1 entry cutscene, after VAR[56]=2, gated on FLAG[16]==1; sets VAR[41]=4 after. **No FLAG[387] write in its window — it promotes whatever pending flags are currently set** (e.g. 386/388/389/391 set in other scenes). |
| `0x0804fe60` | 1.1 | FLAG[387] routine `0x0804fe10` (after VAR[56]=4 "panic"); sets VAR[41]=6 after. |
| `0x08052c39` | 1.2 | Boss menu case 1, 1st block; sets VAR[41]=4 after. |
| `0x08052cc0` | 1.2 | Boss menu case 1, 2nd block; sets VAR[41]=4 after. |

Call sites targeting the thunk `0x080d00b6`: exactly 1 (`0x080d00b0`, inside
the 1.1 wrapper).

### 2.3 The 2.2 / 2.14 wrappers do NOT promote flags

- 2.2 wrapper `0x080d00e4` and 2.14 wrapper `0x080d0138` call only the
  icon-display natives (`0x08032bad` / `0x08032bfd`). Their call sites:
  2.2 wrapper ← 2.2, 3.17, 4.1, 5.2, 6.9, 7.2 (one per scene);
  2.14 wrapper ← 2.4, 2.14, 3.17, 4.12, 5.30, 6.19, 7.3 (one per scene).
- Byte vars 0xe5 (229) / 0xe6 (230) are area-index variables for the icon
  display: `0x08032bad` copies 0xe6→0xe5 and displays table[0xe6];
  `0x08032bfd` reads 0xe5, clears it, displays table[0xe5].

### 2.4 When the transfer runs — and when it does NOT

- **NOT per-frame.** No per-frame routine calls the wrapper.
- **NOT on scene load in general.** The wrapper is called only from the 4
  Clubhouse sites in the love-note / Boss chain.
- **NOT on world-map entry.** The world-map entry (root 10.3, commands at
  `0x080d0093`/`0x080d0098`) calls only the cursor native (`0x08032a75` =
  `0x08032a74`|1) and native `0x08032514`. World-map entry only READS flags
  63–70; it never promotes pending flags.
  - Native `0x08032514`: reads `[0x030010fd]`; if nonzero, calls
    `0x08032548` for the cursor (byte var 0x6c) and `[0x030010fc]`, then
    clears `[0x030010fd]`.
  - Native `0x08032548`: reads flag (63 + arg) — i.e. flags 63–70 for cursor
    indices 0–7.
  - The cursor native `0x08032a74` counts flags 64–70 only (loop r4 = 0..6,
    flag = 64+r4); **flag 71 is NOT counted** by the cursor. It reads pressed
    D-pad via `0x08009754` (newly pressed), indexes a row table (RAM
    `0x02001038` or `0x02001050`, chosen by byte var 22) by
    cursor*4 + direction; if the target byte is 0, no move.
- **It runs during the Clubhouse love-note / Boss chain** (see §3 for the
  exact gates): the 1.1 entry cutscene (after VAR[56]=2, FLAG[16]==1), the
  1.1 FLAG[387] routine (after VAR[56]=4), and the 1.2 Boss menu case 1
  (VAR[56]==1 or 2, FLAG[67]==0).
- **Gating:** each call site has its own gate (§3). The transfer itself
  (the loop) is ungated — it promotes *every* set pending flag 384–391 in
  one pass. So a single transfer call promotes all pending flags set so far,
  not just Sandy.

### 2.5 Open question: how are Fun / Boo / Wild promoted after the chain?

The transfer's only call sites are the 4 Clubhouse love-note / Boss-chain
sites. The pending flags for Fun (386), Boo (388), Wild (389) and area-71
(391) are set in their areas (scenes 4, 3, 5, 2.20 respectively), which the
player visits *after* the love-note chain. For the vanilla game to unlock
those areas, at least one transfer call site must run again on a later
Clubhouse visit. The leading candidate is the 1.1 entry-cutscene transfer
(`0x0804f9d2`), which promotes stale pending flags without setting 387 — but
**the 1.1 entry dispatch (which handler runs on scene entry, and whether the
VAR[56]=2 / transfer cutscene re-runs on later visits) was not decoded in
this trace**. The 1.1 entry setup at `0x0804f8e6` is reached by fall-through
from an earlier handler (before `0x0804f800`) or directly from the scene
loader — no op 0x0c jump or op 0x1e CALL targets `0x0804f8e6` /
`0x0804f919` / `0x0804f9b1` from inside the walked ROM, so the entry
dispatch is outside the decoded window. **This is the one remaining unknown
in the promotion path.** It does not affect the Sandy verdict (§3), because
the Sandy writers call the transfer themselves immediately.

---

## 3. Flag 387 → Sandy Bay — the three writers in detail

### 3.1 Op 0x33 sense (verified)

Using the reunion guard at `0x080623c5` (`33 01 7f 00 12 24 06 08` →
FLAG[127]==1 → return, skip reunion): **sense 01 = jump if flag SET (==1);
sense 00 = jump if flag CLEAR (==0).** All gates below use this reading.

### 3.2 Writer 1: `0x0804fe3b`, root 1.1 (Clubhouse)

The 1.1 routine at `0x0804fe10` (reached after the VAR[96] dispatch at
`0x0804fdb7` converges on the "panic" step):

```
0x0804fdb7: VAR[96] dispatch (op 0x30, four cases):
    VAR96==0 -> 0x0804fe07
    VAR96==4 -> 0x0804fdf3 (CALL 0x084ad1b1, jump to 0x0804fe07)
    VAR96==3 -> 0x0804fde9 (CALL 0x084ad369, jump to 0x0804fe07)
    VAR96==2 -> 0x0804fddf (CALL 0x084ad2c9, jump to 0x0804fe07)
    VAR96==1 -> 0x0804fdd5 (jump to 0x0804fde9)
0x0804fe07: VAR[56] = 4              ; "panic" step
0x0804fe0b: FLAG[427] = 1
0x0804fe0f: op 0x1f (return)
0x0804fe10: CALL 0x084ad5f5 (Hamha word-use)
            CALL 0x084ac58d
            CALL 0x084b44e5
            op 0x3b
            FLAG[360]==1 -> 0x0804fe97 (alternate path)
            op 0x1a text 0x0846dd97
            op 0x19
            FLAG[67]==1 -> 0x0804fe75 (skip — Sandy already unlocked;
                there: FLAG[360]=1, text, sprite, return to loop)
            FLAG[387] = 1            ; <-- 0x0804fe3b
            CALL 0x084a9ff2
            FLAG[686]==1 -> 0x0804fe55
            sounds
            op 0x1c -> 0x0804a8c5 (args 0a 0d)
            CALL 0x080d009e           ; <-- transfer invoker (0x0804fe60)
            op 0x1c -> 0x0804a915
            VAR[41] = 6
            CALL 0x08050ef6
            op 0x16 0x08
```

**Gates:** VAR[56] must have reached 4 (the panic step, which precedes this
routine in the chain); FLAG[360]==0; FLAG[67]==0. The 1.1 entry cutscene sets
VAR[56]=2 at `0x0804f919` (see §2.4 — the entry cutscene is the start of this
chain). FLAG[360] is an earlier-progress marker (its writer was not traced
here; the gate is simply "FLAG[360]==0").

**Live trigger:** in the Clubhouse (1.1), after the 2.14 Liber-T chain has
set VAR[56]=1, the entry cutscene sets VAR[56]=2; the chain then runs the
VAR[96] dispatch → panic (VAR[56]=4, FLAG[427]=1) → this routine sets
FLAG[387] and immediately calls the transfer, promoting 387→67 and showing
the Sandy unlock banner. The exact NPC / dialogue step that enters the
VAR[96] dispatch was not decoded to a button press in this trace (the
dispatch is reached from the 1.1 entry cutscene after VAR[56]=2 and from a
handler at `0x0804ff75`); see §8 for the live sequence at the level verified.

### 3.3 Writers 2–3: `0x08052c25` and `0x08052cac`, root 1.2 (Clubhouse)

The 1.2 Boss-menu handler. The menu dispatch:

```
0x08052b06: FLAG[441]==1 -> 0x08052b3d (8-item menu at 0x08052b43)
            else: 6-item Ham-Chat menu (op 0x24 at 0x08052b14,
                  then op 0x1d SWITCH n=6 ->
                  [0x08052bab, 0x08052d7f, 0x08052de2,
                   0x08052e41, 0x08052e80, 0x080530d7])
```

Menu case 1 (`0x08052bab`, the 1-based first SWITCH target) contains the
repeated pattern in two blocks. **Block 1:**

```
VAR[18] = 0x0a
CALLs ...
FLAG[401] / FLAG[400] / FLAG[396] tests
VAR[56]==0 -> skip ; VAR[56]>=3 -> skip ; FLAG[67]==1 -> skip
    (i.e. VAR[56] must be 1 or 2 AND FLAG[67]==0)
VAR[9] = 0x23 (35)
CALL 0x084b39c3
op 0x1a text ; op 0x19
```

**Block 2** (same gates re-checked):

```
VAR[56]==0 -> skip ; VAR[56]>=3 -> skip ; FLAG[67]==1 -> skip
FLAG[387] = 1            ; <-- 0x08052c25
CALL 0x084a9ff2
sound
op 0x1c -> 0x0804a8c5
CALL 0x080d009e           ; <-- transfer invoker (0x08052c39)
op 0x1c -> 0x0804a915
VAR[41] = 4
CALL 0x080530ee
op 0x16 0x08
```

The FLAG[67]==1 targets (`0x08052c4e` / `0x08052cd5`) do text +
`FLAG[396]=1` and jump back to the menu dispatch (no transfer call).

**Third write `0x08052cac`:** a second FLAG[387]=1 in the same case-1
handler, in a further block with the same VAR[56]∈{1,2} / FLAG[67]==0
gates, again followed by CALL `0x080d009e` (`0x08052cc0`). The three writes
are belt-and-braces in one dialogue chain: the handler sets 387 (and
promotes it) in each of its successive blocks.

**Live trigger:** talk to Boss Hamha in 1.2 and choose menu case 1 of the
6-item Ham-Chat menu (the first SWITCH target) while VAR[56] is 1 or 2 and
FLAG[67] is clear. (Menu-item labels are encoded text, not decoded here;
the case number is the verified identifier.)

### 3.4 Summary of the Sandy trigger

VAR[56] is the love-note variable: 2.14 sets 1 (`0x08065ff9`), the 1.1 entry
cutscene sets 2 (`0x0804f919`), the panic step sets 4 (`0x0804fe07`). The
Sandy unlock fires from **either** the 1.1 routine (after VAR[56]=4) **or**
the 1.2 Boss-menu case 1 (while VAR[56] is 1 or 2). In both cases the gate
is FLAG[67]==0 (not already unlocked), and in both cases the transfer
invoker is called immediately, so **FLAG[387] is promoted to FLAG[67] in the
same handler — there is no window in which 387 is set but 67 is not.**
FLAG[387] is therefore never observed set in a stable state; it is a
transient pending flag.

---

## 4. The other writers (whole-ROM census)

Op 0x46 census over the walked ROM (1928 commands, 349 distinct flags):
**exactly 7 writes to flags 384–391, all SET (=1), no clears, no writes to
384, 385, or 390.**

| Address | Flag → Area | Root | Trigger (as traced) |
|---|---|---|---|
| `0x0804fe3b` | 387 → 67 Sandy Bay | 1.1 | §3.2 |
| `0x08052c25` | 387 → 67 Sandy Bay | 1.2 | §3.3 |
| `0x08052cac` | 387 → 67 Sandy Bay | 1.2 | §3.3 |
| `0x0806c24c` | 391 → 71 (unknown) | 2.20 | Lovedove room, Sunny. Gated on VAR[123]==3 (`0x0806c203`) AND FLAG[391]==0 (`0x0806c22b`, sense 00). After the write: CALLs `0x0806cf95`/`0x0806c612`/`0x0806cfa1`/`0x0806ce66`/`0x0806cfab`, jump to `0x0806cb3a`. **No transfer-invoker call nearby** — the pending flag is promoted only when a Clubhouse transfer later runs (§2.5). Preceded by FLAG[261]=0 (`0x0806c1e6`), VAR[123] tests (==1 → `0x0806c217`; ==3 → `0x0806c226`; >=6 → `0x0806c242`), and a long CALL chain (`0x0806d1a2`/`0x0806d1b1`/`0x0806d1c0`/`0x0806d1cf`/`0x0806d1de`, op 0x10 text `0x0867270b`). |
| `0x0808180b` | 388 → 68 Boo Manor | 3.17 | Fun Land (§5). Preceded by VAR[144]=6, VAR[147]=3, VAR[149]=2, VAR[154]=3, VAR[167]=4, VAR[169]=2; gated by VAR[144]==5 → `0x080817f3` and FLAG[712]/FLAG[713] tests (`0x08081797`/`0x0808179f`, sense 00). After the write: CALL `0x084b7645`, op 0x1a/`0x19`. Also sets FLAG[460]=1 (`0x08081ed6`) and calls both icon wrappers (2.2 at `0x08081eea` with VAR[0xe6]=3; 2.14 at `0x08081f0a` with VAR[0xe6]=3 then 2). |
| `0x080951b8` | 386 → 66 Fun Land | 4.12 | Sandy Bay (§5). Preceded by VAR[228]=0x16 (22), VAR[232]=3, VAR[231]=3; op 0x1c → `0x0801183d`; CALL `0x084ad0d3`; VAR[0xe6]=4; op 0x1c → `0x0804cef5`; FLAG[386]=1; then FLAG[684]=0, FLAG[312]=1, VAR[52]=6, VAR[424]=0, sound, CALL `0x084a9ff2`, CALL `0x080d0138` (2.14 wrapper — icon display, NOT the flag transfer). |
| `0x080ad75d` | 389 → 69 Wild Woods | 5.30 | Boo Manor (§5). Preceded by FLAG[707]=1 (`0x080ad759`); followed by VAR[208]=7, text, CALL `0x080ae33e`, op 0x06; calls the 2.14 wrapper at `0x080ad848` (FLAG[482]=0 and sound before it, VAR[0xe6]=0 after). Preceded in the same handler by VAR[228]=0x0a/0x1f, VAR[232]=3, VAR[231]=3, op 0x1c → `0x0801183d`, WORDVAR[34]=0x80, WORDVAR[35]=0xa0, WORDVAR[36]=0xa8, WORDVAR[37]=0xa0. |

**Flags with NO writer found:** 384 (→64 Clubhouse), 385 (→65 Sunny),
390 (→70 Spat Tower/Hula). Clubhouse and Sunny are unlocked from the start
(post-Trip-1 live state is flags 64+65 only), so they need no pending-flag
writer. **Spat Tower (390) has no writer anywhere in the census** — how
flag 70 is set is still unknown (see §7).

---

## 5. Scene identification (3 = Fun, 4 = Sandy, 5 = Boo)

The flag writes fit the pattern **"completing area X sets the pending flag
for the NEXT area"** if scene 3 = Fun Land, scene 4 = Sandy Bay,
scene 5 = Boo Manor (scene 6 = Wild Woods, scene 7 = Spat Tower):

| Scene | Sets pending flag for | Next area (vanilla order) |
|---|---|---|
| 3.17 | 388 → Boo Manor | Fun → Boo ✓ |
| 4.12 | 386 → Fun Land | Sandy → Fun ✓ |
| 5.30 | 389 → Wild Woods | Boo → Wild ✓ |

The alternative (3=Sandy, 4=Fun, 5=Boo) fits only 1 of 3. The vanilla
unlock order is Sunny → Sandy → Fun → Boo → Wild → Spat, and the
pending-flag pattern matches it exactly under 3=Fun / 4=Sandy / 5=Boo.

**Independent confirmation (icon index):** scene 3.17 sets VAR[0xe6]=3
immediately before calling the 2.2 wrapper; the wrapper's thunk copies
0xe6→0xe5 and displays the icon at table index 3 = (130,105) = the Fun Land
position (bc-table entry 2). So scene 3 displays the **Fun Land** icon.
Scene 4.12 sets VAR[0xe6]=4; the corresponding icon index 4 = (56,121) =
the Sandy Bay position. (Caveat: in 4.12 the VAR[0xe6]=4 is followed by a
2.14-wrapper call, which reads 0xe5 rather than 0xe6, so the icon argument
for 4=Sandy is consistent but not independently decisive — the pending-flag
pattern plus vanilla order is the primary evidence for 4 and 5.)

Text dumps at the handler text pointers did not identify the areas (game
text is in an encoded/compressed format, not ASCII — the dumps show pointer
tables and control bytes). The KB grep for scene names found nothing.

---

## 6. Generic-helper (0x08001478) census — bounded, with one residual

109 BL callers of the flag set/clear helper `0x08001478` were classified.
**No immediate 384–391** (the 37 immediates are 5, 19, 23, 24, 71–74,
77–80, 83, 133, 253, 255). Computed patterns:

| Pattern | Range | Can it yield 384–391? |
|---|---|---|
| word + 0x46 (word-learn, `0x08033818`) | max 156 | No |
| item + 0x9e (`0x08035468`) | 158–205 | No (item-region loops: r4=0..15+158 → 158–173; r4+174 → 174–189; 32+158+r4 → 190–205) |
| 64 + r4, r4=0..7 (`0x08032b88`) | 64–71 only | No — this is the transfer routine itself |
| +0x9d (`0x080137c4`) | r0 = stack byte (compared to 6) + 157 → ~158–163 | No |
| LSL #1 immediates | 0x80→256, 0x84→264, 0x89→274, 0xb7→366 | No (none is 192/193/194/195, needed for 384/386/388/390) |
| LSL #2 immediates | 0xa0→640, 0xa8→672, 0xac→688, 0xad→692 | No (none is 96/97, needed for 384/388) |
| `0x080172ca` | flag = 459 + VAR416 → 459–466 | No |
| Record-interpreter r5-fed sites (`0x08027814`/`0x0802781e`/`0x08027e30`/`0x08027e3a`) | r5 = [sp+0x2c]+1, record-derived | No flag-127/384–391 words in any op-0x23 record (§6.1); the interpreters `0x08026f60`/`0x08027368`/`0x08027924` have ZERO BL callers (invoked via the opcode dispatch, not BL) |
| LSL #12 sites (`0x0802f3d8`/`0x0802f488`) | **resolved: literal 695** | No — the "lsls r0, r0, #0xc" in the earlier window was a misaligned-window artefact (literal-pool bytes disassembled as code). Both sites load r0 from a literal pool immediately before the BL: `0x0802f3e0` = 695 and `0x0802f494` = 695. One sets flag 695 (r1=1), one clears it (r1=0). |
| subs #0xb8 site (`0x0801b768`) | **resolved: constant flag 675** | No — the earlier reading (flag = wordvar[225] − 184) was wrong: r0 at that point holds 0x35b (859, loaded at `0x0801b75c`), so `subs r0, #0xb8` computes 859 − 184 = **675**. The function sets flag 675 when wordvar[225] > 859 AND > wordvar[66] (a score/record update: wordvar[66] = wordvar[225], set flag 675; else clear flag 675 at `0x0801b794`). Wordvar[225] is a score (incremented by 30 at `0x0801c1e8`, set to 256 by root 6.7, 0 by root 3.4). Flag 675 is a score flag, not an area flag. |
| Nearby r4/r5-fed sites (`0x0801b7e0`/`0x0801b80a`) | flags 672, 673, 253 | No — wordvar[224] score thresholds (672 if wordvar[224] > 79 and flag 672 clear; 673 if > 1799 and flag 673 clear; 253 if > 3599). |
| `0x08011ca6` (toggle) | **residual — see below** | Unbounded by inspection |

### 6.1 Record-evaluator path: clean

- 219 op-0x23 commands, 46 distinct record pointers; 32-word scan over all
  46 records: **ZERO flag 384–391 words** (set words `0x3f80`–`0x3f87`,
  clear words `0x5f80`–`0x5f87`).
- Whole-ROM u16 scan: `0x3f80` (SET 384) 254 occurrences, `0x3f81`
  (SET 385) 301 occurrences — but all in data/compressed/text, not record
  words (the only "inside walked cmd" hits are op 0x34/0x10/0x3c/0x33
  operands, not record words).
- The record evaluator `0x080082f8` has 12 callers (1 external via the
  op 0x23 handler `0x08002de8` + 11 recursive). Op 0x45 is NOT the
  record-evaluate opcode (handler `0x08002eb8`, single BL → `0x080084d0`).

### 6.2 The one residual: the toggle function `0x08011c80`

```
0x08011c80: r4 = ([0x03003640] << 6) + ([0x03003db8] << 3) + [0x03003554]
            (u16 truncated)
            r0 = r4
            r1 = 1 ^ flag-read(r4)     ; TOGGLE
            bl 0x08001478               ; toggle flag r4
```

- **BL callers of `0x08011c80`: 0.** It IS reachable via script: exactly one
  op 0x1c call, at **`0x0804e543`** (root 1.1), and exactly one u32 literal
  `0x08011c81` occurrence (at `0x0804e544`, the same command). The calling
  handler (0x0804e500–0x0804e580) tests FLAG[15]==1 / FLAG[14]==1, calls
  native `0x08011bdd` four times with args 1, 2, 3, 4, then calls the toggle,
  then jumps to `0x0804e570`. It is a stats/journal subsystem routine (the
  0x08011xxx region is a family of counter functions; the cells are zeroed /
  initialised by `0x08011ae4`: [0x03003554]=0, [0x03003db8]=[0x03003ac4]*2+1,
  [0x03003640]=0 — so at init r4 = 8·(2·[0x03003ac4]+1) = 24 when
  [0x03003ac4]=1).
- The toggled flag is a packed counter value 64A + 8B + C. For it to be
  384–391 (with A,B,C each 0–7) would need A=6, B=0, C=0–7 — **not
  established, and not excluded by inspection alone**, because the runtime
  values of the three cells were not decoded. **However:** (a) it TOGGLES
  rather than SETs, which is not the area-unlock pattern (all 7 found
  writes are SET =1 in cutscene handlers); (b) it is in a stats/journal
  subsystem, not an area cutscene; (c) it does not call the transfer
  invoker, so even if it ever toggled 387 it would not promote it to 67;
  (d) the Sandy unlock is already fully explained by the three op-0x46
  writes, each followed by the transfer. **The toggle is therefore not a
  Sandy writer. It is recorded here as the single unbounded helper caller
  for completeness; decoding the 0x08011xxx stats subsystem is the only way
  to bound it fully.**

---

## 7. Flag → area mapping (final)

| Pending flag | Active flag | Area | Writer(s) | Promotion |
|---|---|---|---|---|
| 384 | 64 Clubhouse | Clubhouse | **none** (unlocked from start) | n/a |
| 385 | 65 Sunny | Sunny Peak | **none** (unlocked from start / Trip 1) | n/a |
| 386 | 66 Fun Land | Fun Land | `0x080951b8` (4.12, Sandy Bay) | later Clubhouse transfer (§2.5) |
| **387** | **67 Sandy Bay** | **Sandy Bay** | **`0x0804fe3b` (1.1), `0x08052c25` + `0x08052cac` (1.2)** | **immediate, same handler** |
| 388 | 68 Boo Manor | Boo Manor | `0x0808180b` (3.17, Fun Land) | later Clubhouse transfer (§2.5) |
| 389 | 69 Wild Woods | Wild Woods | `0x080ad75d` (5.30, Boo Manor) | later Clubhouse transfer (§2.5) |
| 390 | 70 Spat Tower/Hula | Spat Tower/Hula | **none found** | unknown — see below |
| 391 | 71 (unknown) | unknown area | `0x0806c24c` (2.20, Lovedove room) | later Clubhouse transfer (§2.5) |

**Flag 390 (Spat Tower/Hula) has no writer.** No op 0x46 write, no record
word, no helper pattern yields 390. The only residual is the toggle (§6.2),
which is not an area-cutscene writer. How flag 70 is set remains unknown —
candidates: a later scene handler outside the walked set, the toggle (only
if A=6,B=0,C=6 at the time — unestablished), or a native path not yet
decoded. This does not affect the Sandy verdict.

**Flag 391 → area 71** is set in 2.20 (Lovedove room) when VAR[123]==3 and
FLAG[391]==0. Area 71 is not counted by the world-map cursor native (which
counts flags 64–70 only), so its purpose is unknown — possibly a
cut/unused area, or a later area. Not pursued further here.

**Op 0x46 high-flag landscape:** 276 distinct flags ≥ 256 have script
writes; in the 384–391 range only 386 (×1), 387 (×3), 388 (×1), 389 (×1),
391 (×1) appear.

---

## 8. Live prescription — setting flag 387 and verifying flag 67

**Prerequisite (already established by earlier traces):** VAR[56]==1, set by
the 2.14 Liber-T chain tail (sel-6/9/10 → `0x08065ff9`). Reaching 2.14
requires the reorder (pre-brother VAR110==0 state → 2.9 sel-7 → 2.8 →
Digdig return hole → world map → 2.0 hub menu choice 6 → 2.14). **The
reunion is NOT a prerequisite for the Sandy unlock** — the FLAG[387]
writers are gated on VAR[56] and FLAG[67], not on VAR[110] or any couple
flag. So the Sandy unlock can be delivered by the reorder even though the
Arnie reunion itself remains blocked by the pocket.

**Sequence:**

1. **Reach 2.14 via the reorder** (reload a pre-brother VAR110==0 savestate;
   verify VAR110==0 on the overlay). 2.9 sel-7 (X the brother; VAR110==0
   fall-through → CALL `0x0804e00e`, FLAG 690=0, RELOAD 8 → 2.8).
   2.8 Digdig return hole (zone 7) → world map (direct LOAD 10; the
   destination menu is dead code — do not press Start/Select expecting it).
   World map → Sunny Peak → 2.0 hub menu, choice 6 → RELOAD 14 → 2.14.
2. **In 2.14, run the Liber-T chain:** sel-5 case 5 twice (VAR416 0→2);
   sel-6/9/10 tail → **VAR[56]=1** (verify on the overlay). Then sel-4
   case 5 Pakapaka → Liber-T → auto RELOAD 20 → 2.20 → Lovedove →
   sel-2 (FLAG13==1) → 2.11 → sel-2 → 2.1 → sel-1 Digdig case 4
   (FLAG235==1) → world map.
3. **World map → Clubhouse.** Enter 1.1. The entry cutscene sets
   VAR[56]=2 (`0x0804f919`); if FLAG[16]==1 it also runs the transfer
   (`0x0804f9d2`), promoting any pending flags.
4. **Trigger the FLAG[387] write by either path:**
   - **Path A (1.1):** let the love-note chain run to the panic step
     (VAR[56]=4, FLAG[427]=1) — the routine at `0x0804fe10` then sets
     FLAG[387]=1 and calls the transfer.
   - **Path B (1.2):** talk to Boss Hamha and choose menu case 1 of the
     6-item Ham-Chat menu while VAR[56] is 1 or 2 and FLAG[67] is clear —
     the handler sets FLAG[387]=1 (twice, in successive blocks) and calls
     the transfer each time.
   (The exact NPC / dialogue step that enters the VAR[96] dispatch in
   Path A was not decoded to a button press in this trace; if Path A does
   not fire on entry, use Path B.)
5. **Verify:** the unlock banner should display (Sandy Bay position
   (56,121) on the world-map screen). Then check flag 67 on the world map:
   Sandy Bay must be selectable (cursor can move onto it). In the RAM log,
   flag 67 = byte `0x03002178` mask `0x08`; flag 387 = byte `0x030021a0`
   mask `0x08` (387//8 = 48 = 0x30, so `0x03002170`+0x30; 387%8 = 3, so
   mask 1<<3). After the transfer, FLAG[387] must be 0 (cleared) and
   FLAG[67] must be 1.
6. **Checkpoint:** save a named savestate at the Sandy-unlocked state and
   back it up by name immediately (verify md5).

**What to watch for:** if the banner shows but Sandy is not selectable on
the world map, the transfer ran but the cursor native is not seeing flag 67
— report the RAM-log values of flags 67 and 387 rather than forcing
anything. If neither Path A nor Path B fires, the love-note chain has not
reached the VAR[56]=1/2/4 states — check VAR[56] on the overlay and report.

**Note on the current live state:** the emulator is still in the 2.13 pocket
(feet (10,15), slot 9 boyblock checkpoint). The prescription above starts
from a pre-brother reorder state, not from the pocket — do not attempt it
from slot 9.

---

## 9. Corrections and notes

- **Op 0x33 sense:** sense 01 = jump if flag SET; sense 00 = jump if flag
  CLEAR (verified against the reunion guard at `0x080623c5`).
- **Address formatting:** Python `%#x` / `hex()` drops leading zeros.
  The transfer routine's +0x40 helper caller is at `0x08032b88`, NOT
  `0x080332b88`. All addresses in this report use `%08x` formatting.
- **`0x08032b88` is not a function:** it is the `bl 0x08001478`
  instruction *inside* the transfer routine `0x08032b3c`. The routine has
  zero BL callers; its only entry is the Thumb pointer `0x08032b3d` at
  `0x080d00b6`.
- **The subs #0xb8 site (f127's provisional reading) is corrected:** it
  sets constant flag 675, not wordvar[225] − 184.
- **The LSL #12 sites (f384_d's heuristic) are corrected:** they load
  literal 695, not a shifted value.
- **The 2.14 menu records** (`0x3e7f`/`0x5e7f` at `0x080674fc`) are the
  only flag-127 words in the ROM and are predicate tests in the op 0x24
  menu operands, not writes — unchanged from f127; no flag 384–391 words
  exist in any record.
- **Flag 67 stays read-only observation for AP purposes** — this trace
  establishes *how* vanilla sets it (via the pending-flag transfer), but
  that does not make it AP logic. Do not encode the love-note / Boss
  sequence as AP logic without a separate decision.
- **The 1.1 entry dispatch** (whether the VAR[56]=2 / transfer cutscene
  re-runs on later Clubhouse visits) is the one remaining unknown in the
  promotion path (§2.5). It matters for Fun/Boo/Wild promotion, not for
  Sandy.

## 10. Open items / next steps

1. **Decode the 1.1 entry dispatch** — which handler runs on 1.1 entry and
   whether the `0x0804f9d2` transfer re-runs on later visits (determines how
   Fun/Boo/Wild pending flags are promoted after the love-note chain).
2. **Find the flag-390 (→70 Spat Tower/Hula) writer**, if one exists —
   no writer found in this census.
3. **Decode the 0x08011xxx stats subsystem** (the toggle at `0x08011c80`
   and the `0x08011bdd` native) to bound the one residual helper caller.
4. **Live verification** of §8 (after the reorder delivers VAR[56]=1):
   confirm the banner, FLAG[67]=1, FLAG[387]=0, and Sandy selectable on
   the world map; save the checkpoint.
5. Op 0x45's identity (handler `0x08002eb8`, single BL → `0x080084d0`)
   remains open (from f127) — not needed for this trace.
