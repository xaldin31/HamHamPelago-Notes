# World-map cursor-7 (Spat Tower) gate — re-derived from scratch

Date: 2026-11-07. Static only. No emulator, no live state, no repo changes.
Probes: `c7_a.py` … `c7_l.py` in `~/workspace/hamtaro/`.
Base ROM: `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`
(HAMUTARO3; local testing only).

## Verdict (read this first)

**FLAG390 is NOT a gate on the cursor-7 dispatch, and it is NOT the only
value that can open scene 7 — but it is effectively the only gate for
reaching cursor 7 via the world-map D-pad in normal play.** The distinction
matters:

1. **The dispatch itself has NO gate.** `0x080cffa5` reads only `VAR108`
   (byte var 108, `0x020039FC`). If `VAR108 == 7`, scene 7 (Spat Tower)
   loads unconditionally — no FLAG390 check, no area-flag-70 check, no
   VAR96 check anywhere in the dispatch or in any cursor-7 target.
   Proof in-game: the 6/6 Spat exit sets `VAR108 = 7` and LOADs scene 7
   directly (`0x080b5288`–`0x080b5290`), with no FLAG390 test.
2. **No script or resolved-native code path sets `VAR108 = 7` from FLAG390
   or from area flag 70.** The only script writer of `VAR108 = 7` is the
   6/6 exit above. No native writes `VAR108` at all (zero `u32` refs to
   literal `0x020039FC` ROM-wide). The world-map loop's script never writes
   `VAR108` (its op-0x23 streams assign only to word var 67).
3. **The D-pad cursor-movement mechanism — the only normal-play way
   `VAR108` changes on the world map — lives in the NATIVE/engine via a
   runtime-built IWRAM table (`0x03000820`) that could NOT be resolved
   statically.** No ROM writer of that table was found via literal scan.
   This is the one place a FLAG390 (or pending-flag) gate on cursor
   movement could hide, and static analysis cannot rule it in or out.
4. **Area availability in the game's own logic is driven by AREA FLAG 70,
   not by FLAG390.** The destination menu (`0x080507c4`) includes Spat
   Tower iff area flag 70 is set, and the area-flag ladder
   (`0x08051ae9`) maps area flag 70 → `VAR96 = 7`. FLAG390 appears only
   as the *input* to the promotion routine (`0x08032b3c`), which converts
   it into area flag 70.
5. **The 2026-11-06 live verdict ("area flag 70 = 1 alone is
   insufficient; no cursor 7 until FLAG390 = 1") is CONFIRMED as far as
   static analysis can reach**: there is no script or resolved-native path
   by which area flag 70 alone sets `VAR108 = 7` (the dispatch doesn't
   read it, the world-map loop doesn't write `VAR108` from it, and the
   area-flag menu is a text list, not the cursor). The live verdict is
   therefore consistent with the D-pad gate reading FLAG390 (or a
   pending-flag-derived IWRAM table) rather than area flag 70 — but the
   exact D-pad gate condition is **unresolved**, not proven.

**Can cursor 7 open without FLAG390?** Via the dispatch: **yes** — if
`VAR108` is 7 by any means, scene 7 loads (the 6/6 exit does exactly
this). Via the world-map D-pad in normal play: **almost certainly no**
(per the live verdict, and because FLAG390 is the only input to the
promotion chain that produces area flag 70). There is **no second,
independent gate value** (no flag, var, or count) that opens cursor 7 —
the only other value that produces `VAR108 = 7` is the 6/6 exit, which
is a return shortcut (it requires FLAG422, set only inside Spat Tower
7/1), not a first entry.

---

## 1. The world-map dispatch — no gate

### 1.1 Dispatch `0x080cffa5`

```
0x080cffa5: SEL = VAR108                 (op 0x29; VAR108 = byte var 108)
0x080cffa8: SWITCH n=7
    targets = [0x080cffd5, 0x080cffe6, 0x080cfff7, 0x080d0008,
               0x080d0019, 0x080d002a, 0x080d003b]
    (1-based: cursor 1 -> Clubhouse ... cursor 7 -> 0x080d003b)
0x080cffc6: JMP 0x080cfe33                 (fall-through / SEL==0)
```

Every target has the identical form: `SETWORDVAR var34=X, var35=Y`,
`CALL 0x080d004c`, `LOAD scene N`. Cursor 7:

```
0x080d003b: SETWORDVAR var34=34, var35=28
0x080d0046: CALL 0x080d004c
0x080d004b: LOAD scene 7
```

No flag, var, or count is tested before the `LOAD scene 7`. The
dispatch reads **only** `VAR108`.

### 1.2 The dispatch CALL `0x080d004c`

```
0x080d004c: op 0x0b
0x080d0050: BRFLAG flag2 sense=1 -> 0x080d0062
0x080d0058: CALL 0x084aa220
0x080d005d: JMP 0x080d0064
```

- The only flag checked on the dispatch path is **FLAG2** — not FLAG390,
  not area flag 70, not VAR96. FLAG2 has **zero script writers ROM-wide**
  and its live value is unknown.
- `0x084aa220` is **data, not a script entry**: decoding it as script
  gives garbage (`op 0xa`, `NATIVE 0x0801165d`, `op 0x0`,
  `BRFLAG flag19 ...`), and disassembling it as Thumb gives garbage.
  The CALL is reached only when `FLAG2 == 0`. Since the game does not
  crash on the world map, either FLAG2 is 1 in normal play (so the CALL
  is skipped) or the target is a valid entry this analysis could not
  decode as script. Either way it is **not a FLAG390 gate**.
- Raw bytes at `0x080d004c`: `0b cb 00 01 33 01 02 00 62 00 0d 08
  1e 20 a2 4a` (BRFLAG = `33 01 02 00 62 00 0d 08`, CALL = `1e 20 a2 4a 08`).

### 1.3 World-map entry `10/3` (`0x080cfe24`)

```
0x080cfe24: CALL 0x0805b98d
0x080cfe29: CALL 0x080cfe5a     ; FLAG393=0, SETVAR var96=0, RET
0x080cfe2e: CALL 0x080cfe63     ; BRFLAG flag393 -> 0x080cfe76, op 0x0a
0x080cfe33: (loop)
    OP05
    NATIVE 0x080498f5          ; input native (see §3)
    op 0x23 [0x0805749c]       ; word var 67 = (word var 0) & mask
    op 0x22 [0x080574e4] -> 0x080cffa1   ; if (word var 67 >= 1) -> dispatch
    op 0x23 [0x080574dc]       ; word var 67 = (word var 0) & 0xf0
    op 0x22 [0x080574e4] -> 0x080cffcb   ; if (word var 67 >= 1) -> cancel
    JMP 0x080cfe33
0x080cffa1: op 0x0a -> falls into dispatch SEL/SWITCH
0x080cffcb: CALL 0x080d0093     ; NATIVE 0x08032a75, NATIVE 0x08032515, RET
          JMP 0x080cfe33
```

`10/0` router `0x080cea78`: `SEL = VAR15`, `SWITCH n=13`; `VAR15 == 0`
→ `0x080ceab6` = `RELOAD 3` (→ 10/3 world map). No FLAG390/flag70
test on entry.

---

## 2. `VAR108` writers — exactly five script sites, one sets 7

`SETVAR var108` census (op `0x2d`, operand 108), ROM-wide:

| Address | Value | Context |
|---|---|---|
| `0x0805c851` | 2 | Sunny Peak |
| `0x080a9f7b` | 3 | `FLAG458=1`, `SETVAR var15=11`, `LOAD scene 3` |
| **`0x080b5288`** | **7** | **6/6 Spat exit (see below)** |
| `0x080dc478` | 1 | `FLAG448=1`, `SETVAR var127=0`, `SETVAR var15=1`, `LOAD scene 1` |
| `0x080df4c8` | 1 | — |

Pattern: `SETVAR var108 = N` is always paired with `LOAD scene N`.
`VAR108` is the "current area / world-map cursor", set on direct scene
transitions so the cursor remembers the last area.

The 6/6 Spat exit (the only `VAR108 = 7` writer):

```
0x080b5288: SETVAR var108=7
0x080b528c: SETVAR var15=1
0x080b5290: LOAD scene 7
```

Context (from `sel17_spat_exit_2026-11-06.md`): `SETVAR var140=6`,
`FLAG421=0`, `CALL 0x084aa03a`, `CALL 0x080be816`. This is a **return
shortcut, not a first entry** — it requires `VAR140 == 5` and
`FLAG422 == 1`, and FLAG422 is set only inside Spat Tower 7/1 (sole
writer `0x080c7ea6`). But as a mechanism it proves `VAR108 = 7` +
`LOAD scene 7` works with **no FLAG390 check**.

**No native writes `VAR108`**: zero `u32` refs to literal `0x020039FC`
ROM-wide.

---

## 3. The world-map loop — no `VAR108` write in script; D-pad mechanism unresolved

### 3.1 The input native `0x080498f5` (code at even `0x080498f4`)

- Reads `u16 [0x03001f54]` (input-state word; refs at engine `0x08000740`
  and the native-cluster literal pools).
- Masks `0xf0` (D-pad bits) and `0x30f` (A/B/Select/Start/R/L bits).
- Calls helper `0x08009754` with index 0 and 1 (mask lookup; the table
  pointer is IWRAM `0x03000820`, **runtime-built — cannot be read
  statically**; all 4 literal slots resolve to `0x03000820`; 11 `u32`
  refs to `0x03000820`, all in the helper family `0x08009674`–`0x080097a8`
  plus one data ref at `0x083e21ab`; **no ROM writer found via literal
  scan**).
- Writes the result to **word var 0** (`0x0201d0b0`) and to **flags 6–15**
  (`[0x03002170] = (result << 6) | (flags & 0x3f)`).
- Returns 0. **Does NOT write `VAR108`.**
- Literal pool at `0x08049938`: `[0x03001f54, 0x30f, 0x0201d0b0,
  0x03002170, 0x0400b570]`.
- 102 NATIVE call sites ROM-wide, including `0x080cfe34` (the world-map
  loop). Verified `0x080cfe34` is a real `op 0x1c` in the command map.

### 3.2 The op-0x23 / op-0x22 streams (decoded as assignments)

Opcode handlers (verified): op `0x22` handler = `0x08002d40`;
op `0x23` handler = `0x08002dbc`. Opcode handler table base
`0x08467434` (op `0x22` → `0x08002d40`, op `0x23` → `0x08002dbc`).

Expression tokens (shared format, `0x0800810c` / `0x080082f8`): `u16`
token = type (bits 13–15) | operator (bits 9–12) | operand (bits 0–8,
mask `0x1ff`). Types: `0x6000` byte var (base `0x02003990`),
`0x8000` word var (base `0x0201d0b0`), `0xa000` literal,
`0xc000` stream literal (next `u16`), `0x2000` flag (base
`0x03002170`), `0x4000` flag-NOT. Operators include `0x1400` ASSIGN,
`0x0400` AND, `0x0e00` `>=`, `0x1000` `==`.

Stream `0x0805749c` (op 0x23 #1): 9 groups, **all assigning to word var
67** — `word var 67 = (word var 0) & 1`, `& 2`, `& 8`, `& 4`, `& 0x40`,
`& 0x80`, `& 0x20`, `& 0x10`, `& 0xf0`. (Every ASSIGN token is `0x9443`
= word var 67, ASSIGN. Confirmed by full token dump in `c7_l.py`.)

Stream `0x080574dc` (op 0x23 #2): first group `word var 67 =
(word var 0) & 0xf0`. (The remainder of the stream is the op-0x22
expression at `0x080574e4` plus further tokens; the op-0x22 expression
is a suffix of this stream.)

Op-0x22 expression `0x080574e4`: `(word var 67 >= 1)` (then `word var
67 == 0`, flag 233, flag-NOT 233, … — a compound condition; the
first comparison is the one that gates the dispatch/cancel branch).

So per frame: bit 0 of word var 0 set → dispatch (`SEL = VAR108` → the
destination is chosen); bits 4–7 set → cancel (`CALL 0x080d0093`).
**Nothing in the loop writes `VAR108`.** The remaining groups/tokens
after the first in each stream are not evaluated per call (the stream
resets to the fixed pointer on each op-0x23 call; the helper's advancing
pointer at `[0x0300079c]` is only used within one evaluation).

### 3.3 The bit-scan native family (NOT the world-map cursor)

Native `0x08049948` (bit-scan): finds the first bit (0x200 down to 0x1)
set in both args, returns its 1-based rank among the mask's set bits,
and stores it to **`[0x03001fac]`** — the tile/menu selector cell
(destination literal at `0x08049964` = `0x3001fac`, confirmed).
Callers `0x08049990` / `0x080499b4` / `0x080499d8` / `0x080499fc`
are NATIVE functions with 33 / 58 / 29 / 0 call sites. One call site,
`0x080cfba6` (`NATIVE 0x080499b5`, verified real `op 0x1c`), sits in
scene-10 code just before the world-map entry, followed by a
`SWITCH n=4`. But **none of these natives is called from the 10/3
world-map loop** — they are a menu/selection helper, not the
world-map cursor mechanism, and they write the selector cell
(`0x03001fac`), not `VAR108`.

### 3.4 Unresolved: how D-pad changes `VAR108`

The D-pad **does** move the cursor in live play (the 1–6 cycle was
mapped live 2026-11-06), so `VAR108` changes via D-pad. Since no script
op and no resolved native writes `VAR108` in the world-map loop, the
movement must be in the NATIVE/engine via the IWRAM table at
`0x03000820` (runtime-built; no ROM writer found via literal scan).
**This is the one unresolved piece of the trace.** It is the only
place a FLAG390 (or pending-flag) gate on cursor movement could hide.

---

## 4. The ladder at `0x08051a8f` — `VAR96` is a current-area indicator, not a gate

The ladder has **two entry points** (not one routine — the pending-flag
part RETs; the area-flag part is a separate entry):

### 4.1 Pending-flag entry `0x08051a8f` (checked first, in order)

```
0x08051a8f: BRFLAG flag386 sense=0 -> 0x08051aa0 ; if 386==0, next
0x08051a97: SETVAR var96=3                        ; flag386==1 -> 3
0x08051a9b: JMP 0x08051ae8 (RET)
0x08051aa0: BRFLAG flag387 sense=0 -> 0x08051ab1 ; -> 4
0x08051aa8: SETVAR var96=4
0x08051aac: JMP 0x08051ae8 (RET)
0x08051ab1: BRFLAG flag388 sense=0 -> ...        ; -> 5
0x08051ac2: BRFLAG flag389 sense=0 -> ...        ; -> 6
0x08051ad3: BRFLAG flag390 sense=0 -> 0x08051ae4 ; -> 7
0x08051adb: SETVAR var96=7                        ; flag390==1 -> VAR96=7
0x08051ae4: SETVAR var96=0                        ; none set -> 0
0x08051ae8: RET
```

Mapping: pending 386 (Fun Land) → 3, 387 (Sandy) → 4, 388 (Boo) → 5,
389 (Wild) → 6, **390 (Spat) → 7**. Pending 384/385 are NOT checked.
Called from 4 sites (`0x0804ef7f`, `0x080516cb`, `0x080518e8`,
`0x08051b54`). Callers use `VAR96 >= 3` (or `VAR96 < 3`) to trigger
"new area unlocked" sequences:
- `0x0804ef7f`: `BR var96>=3 -> 0x0804f92b` (then PLAYERLOOP, OP41,
  `BR var96==4/2/3/5`, `SWITCH n=15`). `0x0804f92b` does
  `SETWORDVAR var43=64`, animation/WAITs, `CALL 0x08051b54` (the ladder
  again), `TEXT 0x0846cbac` — an unlock banner/cutscene.
- `0x080516cb`: `BR var96<3 -> 0x08051709`; else `FLAG686=1` (a "new
  area" marker).
- `0x080518e8`: `BR var96<3 -> 0x08051900`; else `OP06`, RET.
- `0x08051b54`: `JMP 0x08051b63` (the `SEL = VAR96` SWITCH, §4.3).

### 4.2 Area-flag entry `0x08051ae9` (separate entry point)

```
0x08051ae9: BRFLAG flag70 sense=0 -> 0x08051afa  ; if 70==0, next
0x08051af1: SETVAR var96=7                        ; flag70==1 -> VAR96=7
0x08051af5: JMP 0x08051b53 (RET)
0x08051afa: BRFLAG flag69 sense=0 -> 0x08051b0b  ; -> 6
0x08051b02: SETVAR var96=6
0x08051b0b: BRFLAG flag68 sense=0 -> 0x08051b1c  ; -> 5
0x08051b13: SETVAR var96=5
0x08051b1c: BRFLAG flag66 sense=0 -> 0x08051b2d  ; -> 3
0x08051b24: SETVAR var96=3
0x08051b2d: BRFLAG flag67 sense=0 -> 0x08051b3e  ; -> 4
0x08051b35: SETVAR var96=4
0x08051b3e: BRFLAG flag65 sense=0 -> 0x08051b4f  ; -> 2
0x08051b46: SETVAR var96=2
0x08051b4f: SETVAR var96=0                        ; none set -> 0
0x08051b53: RET
```

Mapping (note the check order: 70, 69, 68, 66, 67, 65 — highest area
first): **area flag 70 (Spat) → `VAR96 = 7`**, 69 (Wild) → 6,
68 (Boo) → 5, 66 (Fun Land) → 3, 67 (Sandy) → 4, 65 (Sunny) → 2.
Flag 64 (Clubhouse) is NOT checked. Called from `0x08051b5e`
(`CALL 0x08051ae9`), which is itself called from 3 sites
(`0x08050d9a`, `0x08052bd6`, `0x08052c5d`).

### 4.3 Downstream of the area-flag ladder — `var9 = 32 + VAR96`

After the area-flag ladder, `0x08051b63: SEL = VAR96`,
`SWITCH n=7` → sets `var9` (byte var 9, `0x02003999`):

| `VAR96` | Target | Result |
|---|---|---|
| 2 | `0x08051ba5` | `SETVAR var9=33` |
| 3 | `0x08051b84` | `SETVAR var9=34` |
| 4 | `0x08051b89` | `SETVAR var9=35` |
| 5 | `0x08051b8e` | `SETVAR var9=36` |
| 6 | `0x08051b93` | `BRFLAG flag477 sense=1 -> 0x08051ba5` (var9=33); else `SETVAR var9=37` |
| 7 | `0x08051ba0` | **`SETVAR var9=38`** |
| 1 | `0x08051ba9` | RET (no var9 set; the ladder never returns 1) |

So `var9 = 32 + VAR96` (33–38 for areas 2–7). `var9` is a "current
area" indicator used elsewhere (its exact consumer was not traced —
it is not `VAR108` and does not gate the dispatch).

**`VAR96` is a "current area / newly unlocked area" indicator used for
banners and positioning. It is NOT a gate for cursor 7.** The ladder
does not write `VAR108` and does not gate the dispatch. `VAR96 = 7`
means "Spat Tower is the current/newly unlocked area" — it is the
*output* of the FLAG390/area-flag-70 checks, not an input to the
cursor gate.

---

## 5. The area-flag destination menu — reads area flag 70, not FLAG390

Fragment at `0x080507c4` (preceded by `BRFLAG flag401`,
`CALL 0x084b3db5`, `TEXT 0x0846e09c`, `op 0x19` — an NPC/cutscene
prompt, "where do you want to go"):

```
0x080507c4: BRFLAG flag70 sense=1 -> 0x080508af   ; Spat unlocked?
0x080507cc: BRFLAG flag69 sense=1 -> 0x08050880   ; Wild?
0x080507d4: BRFLAG flag68 sense=1 -> 0x08050855   ; Boo?
0x080507dc: BRFLAG flag66 sense=1 -> 0x0805082e   ; Fun Land?
0x080507e4: BRFLAG flag67 sense=1 -> 0x0805080b   ; Sandy?
0x080507ec: (fall-through: none) MENU count=2 items=[88, 221]
```

| Area flags set | Menu | Items |
|---|---|---|
| flag70 (Spat) | 7-item | `[88, 238, 89, 91, 92, 93, 221]` |
| flag69 (Wild) | 6-item | `[88, 238, 89, 91, 92, 221]` |
| flag68 (Boo) | 5-item | `[88, 238, 89, 91, 221]` |
| flag66 (Fun Land) | 4-item | `[88, 238, 89, 221]` |
| flag67 (Sandy) | 3-item | `[88, 238, 221]` |
| none | 2-item | `[88, 221]` |

**Spat Tower (item 93, the 7th item) appears iff area flag 70 is
set.** This is the clearest code evidence that area availability is
driven by **AREA FLAG 70**, not by FLAG390. (This is a text MENU, not
the world-map cursor — but it confirms the game's area-availability
logic reads area flags.)

Related: `0x0804fe33: BRFLAG flag67 sense=1 -> 0x0804fe75`, then
`FLAG387=1`, `CALL 0x084a9ff2`, `BRFLAG flag686 ...` — a fragment that
re-derives the pending flag 387 from area flag 67 (the reverse
direction of the promotion; context is the unlock/banner code, not
the cursor gate).

### `BRFLAG flag64–71` census (op `0x33`, ROM-wide): 17 sites

- `0x0804fe33`: flag67 sense=1 (see above).
- `0x080507c4` / `0x080507cc` / `0x080507d4` / `0x080507dc` /
  `0x080507e4`: flag70 / 69 / 68 / 66 / 67 sense=1 (the menu, §5).
- `0x08051ae9` / `0x08051afa` / `0x08051b0b` / `0x08051b1c` /
  `0x08051b2d` / `0x08051b3e`: flag70 / 69 / 68 / 66 / 67 / 65 sense=0
  (the area-flag ladder, §4.2).
- `0x08052bef` / `0x08052c1d` / `0x08052c76` / `0x08052ca4`: flag67
  sense=1 (four sites in the `0x08052bxx`–`0x08052cxx` region, near
  the area-ladder callers — unlock/banner code, not the cursor).
- `0x080cf15a`: flag71 sense=0 (post-game marker; in scene-10 code,
  not the world-map dispatch).

**No `BRFLAG flag70` or `BRFLAG flag390` site exists in the world-map
dispatch, the 10/3 loop, or the 10/0 router.**

---

## 6. The promotion routine — FLAG390 is the input, area flag 70 the output

Promotion routine `0x08032b3c` (native; 0 `u32` refs, called via BL):
loops `r4 = 0..7`, tests pending flags `384 + r4`, shows a banner,
**clears** `384 + r4` and **sets** area flags `64 + r4`. So pending
FLAG390 → area flag 70. FLAG390 is the *input* to the unlock; area
flag 70 is the *output*. The sole FLAG390 reader ROM-wide is the
ladder's `BRFLAG` at `0x08051ad3` (§4.1); FLAG390's sole set site is
`0x080c103e` (unreachable per `flag390_how_set_2026-11-07.md`).

---

## 7. Reconciliation with the 2026-11-06 live verdict

Live verdict (2026-11-06): "No cursor 7 until FLAG390 = 1 (area flag
70 = 1 alone insufficient)."

From the code, area flag 70 alone cannot open cursor 7 because:
- the dispatch does not read area flag 70 (§1);
- the world-map loop's script does not write `VAR108` from area flag
  70 (§3.2);
- the area-flag menu reads area flag 70 but is a text list, not the
  cursor (§5);
- the area-flag ladder reads area flag 70 → `VAR96 = 7`, but `VAR96`
  is not `VAR108` and does not gate the dispatch (§4).

So the live verdict is **confirmed as far as static analysis can
reach**: no script or resolved-native path opens cursor 7 from area
flag 70 alone. The live verdict is consistent with the D-pad gate
reading FLAG390 (or a pending-flag-derived IWRAM table) rather than
area flag 70 — but the exact D-pad gate condition is **unresolved**
(§3.4), not proven from the code.

Note the tension this creates with §5: the game's area-availability
MENU reads area flag 70, while the world-map CURSOR (per the live
verdict) does not open from area flag 70 alone. The two UIs evidently
use different availability signals. The most likely explanation is
that the D-pad cursor's IWRAM table is built from the **pending**
flags (386–390) — i.e. from FLAG390 for Spat — rather than from the
area flags, but the table builder could not be located statically.

---

## 8. Open items (what would settle the D-pad mechanism)

1. **Find the IWRAM table (`0x03000820`) builder.** No ROM writer was
   found via literal scan. The builder likely computes the address
   (base + offset) or is in the engine's startup/input code. A live
   RAM watch on `0x03000820`–`0x03000827` across a world-map entry
   (with FLAG390 / area flag 70 varied) would show which flags feed it.
2. **Live FLAG390 injection test.** Set FLAG390 = 1 (only) via
   injection, enter the world map, and try D-pad to cursor 7. If it
   opens, the D-pad gate reads FLAG390. (Static-only task — not done
   here; needs a live session and must be reported as test-only.)
3. **Live area-flag-70 re-test with a fresh world-map entry.** The
   2026-11-06 verdict set area flag 70 = 1 but cursor 7 did not open.
   If the IWRAM table is built once (at startup or first world-map
   entry), an injection after the build would miss it. Re-test by
   setting area flag 70 = 1 *before* the first world-map entry in a
   fresh boot.
4. **Dispatch CALL `0x080d004c` / FLAG2.** FLAG2 has zero script writers
   and unknown live value; the `CALL 0x084aa220` target is data. If
   FLAG2 is 0 in normal play, this CALL executes into data — worth one
   live read of FLAG2 on the world map to rule out a hidden path.
   (Low priority: it is not a FLAG390/flag70 gate either way.)
5. **`var9` consumer.** `var9 = 32 + VAR96` (38 for Spat) is set by the
   area-flag ladder's SWITCH; its consumer was not traced. It is not
   `VAR108` and does not gate the dispatch, so it does not change the
   verdict, but pinning it would complete the "current area" picture.

---

## 9. Summary table — what gates cursor 7?

| Check | Address | Reads | Gates cursor 7? |
|---|---|---|---|
| World-map dispatch | `0x080cffa5` | `VAR108` only | **No — no gate; `VAR108==7` → LOAD scene 7** |
| Dispatch CALL | `0x080d004c` | FLAG2 only | No (FLAG2, not FLAG390/flag70) |
| 10/3 world-map loop | `0x080cfe24`–`0x080cffa5` | word var 0, word var 67 | No (never writes `VAR108`) |
| Input native | `0x080498f5` | `[0x03001f54]`, IWRAM table `0x03000820` | **Unknown — D-pad mechanism lives here; table is runtime-built** |
| `VAR108` writers | 5 sites; `0x080b5288` = 7 | — | Only the 6/6 exit sets 7 (return shortcut) |
| Pending-flag ladder | `0x08051a8f` | pending 386–390 | No — sets `VAR96` (banner/current-area), not `VAR108` |
| Area-flag ladder | `0x08051ae9` | area flags 70/69/68/66/67/65 | No — sets `VAR96` → `var9`, not `VAR108` |
| Destination menu | `0x080507c4` | area flags 70/69/68/66/67 | No (menu, not cursor) — but shows availability reads **area flag 70** |
| Promotion routine | `0x08032b3c` | pending 384–391 | Converts FLAG390 → area flag 70 |
| FLAG390 set site | `0x080c103e` | — | Unreachable in normal play (see `flag390_how_set_2026-11-07.md`) |

**Bottom line:** there is no second, independent gate value that opens
cursor 7. The dispatch is ungated; the only script route to
`VAR108 = 7` is the 6/6 return shortcut; and the only normal-play
route (the world-map D-pad) runs through an unresolved NATIVE/IWRAM
mechanism that, per the live verdict, does not open from area flag 70
alone. FLAG390 remains effectively the only gate for cursor 7 via the
world map — not because the dispatch checks it, but because it is the
only input to the promotion chain and the D-pad gate (whatever it
reads) does not accept area flag 70 alone. If the D-pad gate is ever
shown to read area flag 70 after all (e.g. via the open items in §8),
then area flag 70 would be a second, independent opener — but no code
path found here supports that.

---

## Probe files

All in `~/workspace/hamtaro/`:

- `c7_a.py` — dispatch decode (`0x080cffa5`), cursor-7 target, 10/3
  entry, `SETVAR var108` census.
- `c7_b.py` — dispatch CALL `0x080d004c` decode; `BRFLAG flag70`
  census (first pass).
- `c7_c.py` — world-map loop decode; op-0x23 stream pointers.
- `c7_d.py` — op-0x22 / op-0x23 handler identification
  (`0x08002d40` / `0x08002dbc`); opcode handler table base
  `0x08467434`.
- `c7_e.py` — input native `0x080498f5` disassembly + literal pool;
  helper `0x08009754` and IWRAM table `0x03000820` refs.
- `c7_f.py` — op-0x23 helper `0x080082f8` token-format decode
  (types/operators/operand mask `0x1ff`).
- `c7_g.py` — op-0x23 stream group decode (`word var 67 = (word var 0)
  & mask`).
- `c7_h.py` — `SETVAR var96` census (380 sites); `SETVAR var108`
  re-check; ladder caller decode (first pass).
- `c7_i.py` — ladder decode (pending-flag part); the 4 ladder callers'
  use of `VAR96`; `BRFLAG flag70` sites (2) and `BRFLAG flag64–71`
  sites (17).
- `c7_j.py` — full ladder decode (all branch targets); area-flag
  cluster; `0x0804fe33` flag67 check.
- `c7_k.py` — area-flag cluster targets (the destination menu);
  `u32` refs to area-flag ladder entry `0x08051ae9` (1, at
  `0x08051b5f`); `0x0804f92b` decode.
- `c7_l.py` — consolidated late verifications: stream token dumps
  (all ASSIGN targets are word var 67), 6/6 exit, bit-scan dest
  literal `[0x03001fac]`, NATIVE call-site census, `VAR96` SWITCH →
  `var9` targets, dispatch CALL raw bytes + `0x084aa220` as data.

Earlier probes `c7_a.py`–`c7_h.py` were written in a prior session of
this same trace; `c7_i.py`–`c7_l.py` were written and run in this
session. All probe outputs quoted in this report were produced by
running the probe files (or the equivalent inline commands they
consolidate) against the base ROM with `g11_lib.py` (hamtools) and
Capstone Thumb disassembly.

## References

- `flag390_how_set_2026-11-07.md` — FLAG390 has no set mechanism in
  normal vanilla play; sole set site `0x080c103e` unreachable.
- `flag390_wait_handler_2026-11-07.md` — Snorklie does not enter the
  wait handler; Hamscope is the only word that does; the wait handler
  cannot reach the FLAG390 subroutine by script flow.
- `flag390_callstack_2026-11-07.md` — the stale-RET hypothesis is
  closed (byte at `0x080c0ace` is op `0x01` END, stack empty, OPCODE
  stays stale).
- `var209_defeat_2026-11-07.md` — `VAR209 = 3` confirmed as the
  reliable defeat marker (single writer `0x080ca932`).
- `sel17_spat_exit_2026-11-06.md` — 6/6 Spat exit (`VAR140 = 5`,
  `FLAG422` set only in 7/1); first entry is world-map cursor 7.
- `wildwoods_exits_2026-11-07.md` — no usable exit from Wild Woods in
  this lineage; 6/15 Boutique route needs Ta-Dah/Clingie (closed here).
