# Memory map

All addresses are GBA addresses for the USA ROM (AH3E). File offset = GBA
address − `0x08000000`. [Static — Ghidra/hamtools]

## Flags

Event flags: 96 bytes at `0x03002170`. Flag N lives at byte
`0x03002170 + (N>>3)` with mask `1 << (N & 7)`. [Static — Ghidra/hamtools]

Flags that matter to the randomizer:

| Flag | Byte / mask | Meaning |
|---|---|---|
| 67 | `0x03002178` / `0x08` | Sandy Bay unlocked |
| 102 | `0x0300217C` / `0x40` | Dingding learned (proxy for couple 11) |
| 137 | `0x03002181` / `0x02` | Hamtast learned |
| 147 | `0x0300217E` / `0x08` | Lovedove learned (proxy for couple 3) |
| 165 | `0x03002184` / `0x20` | Strap given to Panda |
| 166 | `0x03002184` / `0x40` | Sandy Bay board given |
| 167 | `0x03002184` / `0x80` | Boo Manor board given |
| 168 | `0x03002185` / `0x01` | Boss's board given |
| 175/177/176 | — | Beach Jars 1/2/3 |
| 235 | `0x0300218D` / `0x08` | Oxnard reunited |
| 236 | `0x0300218D` / `0x10` | Blocks the 2.2 SEL-5 install; clear it to enter 2.2 properly |
| 240 | `0x03002190` / `0x01` | Arnie reunited |
| 312 | `0x03002197` / `0x01` | Pashmina reunited |
| 386 | `0x030021A0` / `0x04` | Fun Land gate |
| 388 | `0x030021A0` / `0x10` | Robot/Inventor reunited |
| 391 | `0x030021A0` / `0x80` | 2.14 entry gate |
| 400/401/402 | `0x030021A2` / `0x01/0x02/0x04` | Endings 1/2/3 reached |
| 472 | `0x030021AB` / `0x01` | Strap was set at the give (Hamtast chain) |

Correction, stated once: flag 168 is byte `0x03002185` bit 0.
[Static — Ghidra/hamtools] [Muse — live BizHawk] Byte `0x03002184` bit 0 is
flag 160, not 168. Two early "3-board" probes wrote the wrong byte and were
really 2-board probes. The true 3-board give was re-verified live after the
correction (`raw/board_respawn_trace_2026-11-12.md`).

Flags 64–71 are the area flags (64 Clubhouse, 65 Sunny, 66 Fun Land, 67
Sandy, 68 Boo, 69 Wild Woods, 70 Spat, 71 pending). Flag 2 and flag 390 have
no writer in the shipped ROM; do not use them as gates. Flag 296 is the
Sandy 4/6 treasure hunter, not the Jar Trade. Flags 263/264/265 are global
learn-state flags, never location flags. Rock grants have no per-site flag:
`AddRock` sets only transient flag 0x13. [Static — Ghidra/hamtools]

## Variables

Byte variables: 512 bytes at `0x02003990`; VARn is at base+n. Word variables
follow after the byte array. [Static — Ghidra/hamtools]

| Var | Address | Meaning |
|---|---|---|
| VAR15 | `0x0200399F` | World-map router value (room select) |
| VAR40 | `0x020039B8` | Room number on entry |
| VAR96 | `0x020039F0` | Scratch/selector; OP41 sets it from the ROM attr blob |
| VAR108 | `0x020039FC` | World-map cursor (1–7) |
| VAR125 | `0x02003A0D` | Hamtast chain state (0–8) |
| VAR127 | `0x02003A0F` | Story chapter (0 Clubhouse/free, 1–7 area chapters, 8 post-game) |
| VAR141 | `0x02003A1D` | Hula contest class progress |
| VAR198 | `0x02003A56` | Wedding chain state (Might-T staging gate) |
| VAR209 | `0x02003A61` | Spat fight state (3 = defeated) |
| VAR416 | `0x02003B30` | 2.14 state |
| VAR429 | `0x02003B3D` | 2.14 entry placement switch |

VAR125 has exactly five SETVAR sites in the ROM: =1, =2, =3, =7 (2.8 gate),
=8 (lesson). Values 4/5/6 are written only by the op 0x23 evaluator in the
give chain: var125 increases by the number of board flags set at the give.
[Static — Ghidra/hamtools] [Muse — live BizHawk] Verified live with 1-board,
2-board, and true 3-board gives.

VAR209 has exactly six SETVAR sites: =1 (7/3 intro), =2 (second phase), =3
(defeat, `0x080CA932`), =4 (epilogue on re-entry), =5 (7/1 exit), =6 (7/7
post-game). No =0 site. [Static — Ghidra/hamtools]

## Words, loves, counts

Learned-word count: `0x03003DB0`. Word flags: word_id + 70, in the flag
array. Word acquisition list: `0x030037C0`. Loves: `0x0201D0CC`. Seeds /
acorns / rocks: `0x0201D0C2` / `0x0201D0C4` / `0x0201D0C6`.
[Static — Ghidra/hamtools]

## Entities and script engine

Entity array: 0x68-byte structs. The base address is read from u32
`0x03002D88` at runtime; it is a heap pointer that moves per scene. Do not
hard-code it. Player index is at `0x03002BFC`. Record pointers are 32 u32
values at `0x030021E0`; they are pointers to 16-byte ROM records, not records
themselves. Script pc is at `0x03002C50` (garbage on the world map and in
2.15; use scene/sub plus the screen there). Subscene is at `0x03001F58`.
Menu mode is at `0x03001F84`; menu cursor (row, col) at `0x030007A1` /
`0x030007A0`. [Static — Ghidra/hamtools] [Muse — live BizHawk]

Script opcodes that recur in the traces: SETVAR 0x2d, SETFLAG/CLRFLAG 0x46,
CALL 0x1e, BR-var 0x30/0x31, BRFLAG 0x33, MENU 0x24, SWITCH 0x1d (indexes
table[SEL−1]), RELOAD 0x0d, LOAD 0x0e, PLACE 0x0f, RECORDS 0x20, op 0x22
predicate-gated jump, op 0x23 record evaluate, OP35 install attr patch, OP41
set VAR96. [Static — Ghidra/hamtools]

## EU addresses (for reference only)

[EU decomp / hamtaro-native] The EU ROM re-lays RAM out; it is not a shift.
Flags base EU `0x03002180` (US `0x03002170`), byte vars EU `0x02004520` (US
`0x02003990`), learned count EU `0x03003E30` (US `0x03003DB0`; note that
`0x03003DB0` in EU is scanline-profile storage, so reusing US constants would
silently read wrong data). Word acquisition EU `0x030037F0` (US `0x030037C0`).
Derived EU equivalents: flag 400 → `0x030021B2`, var125 → `0x0200459D`,
var209 → `0x020045F1`.

## Raw files

- `raw/flag165_census_2026-11-09.md`, `raw/couple_flags_census_2026-11-08.md`
- `raw/word_lesson_audit_2026-11-08.md` — lesson sites and flag mapping
- `raw/board_respawn_trace_2026-11-12.md` — flag 168 correction
- `raw/var209_defeat_2026-11-07.md` — VAR209 census
- `raw/hamtaro_native_analysis_2026-11-28.md` — EU address table
