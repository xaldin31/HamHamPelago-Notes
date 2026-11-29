# Add ent 19 (Pakapaka) to the 2.14 var125≥2 reclist — ROM-patch design

**Date:** 2026-11-12. **Status:** static-only design; NOT applied (needs user
decision — the user already chose this option over the [0x03002c40]=4 writer
and the new-RELOAD-edge alternatives). **Method:** hamtools `g11_lib`
decoding + whole-ROM raw-byte scans on the base ROM
`~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`
(MD5 42cca53c94c0bb8e5146631945bf0cd9). No emulator, no ROM writes, no repo
edits. Probes `e19_a.py`–`e19_r.py` in `~/workspace/hamtaro/`.
**Builds on:** `sunny_exits_trace_2026-11-12.md`,
`sunny_28sel7_214exit_trace_2026-11-12.md`,
`var125_56_and_28sel7_trace_2026-11-12.md`, `hamtast_var125_2to8_trace_2026-11-11.md`.
**Prior art (same rigor):** `mightt_deep_dive_2026-11-11.md` (§2, ROM-fix
design), `sel9_fix_design_2026-11-09.md` (1-byte patch).

## §0 Verdicts (up front)

1. **The reclist structure is three sub-lists sharing one pointer table, not
   two independent reclists.** The "full" reclist `0x080674c0` and the
   "Panda-only" reclist `0x080674e0` are the same table: `0x080674e0` is a
   suffix of `0x080674c0` (entries 8–10 of 11). The dispatcher selects a
   sub-list start address by var125/var416. The list is terminated by a
   pointer to a **terminator record** (ent `0xff`, SEL `0xff`) at
   `0x080674b0`, not by a `0xff` pointer.
2. **In-place extension of the var125≥2 sub-list is IMPOSSIBLE.** Sub-list C
   (`0x080674e0`, 3 pointers) is immediately followed by the SEL-5 menu
   items table at `0x080674ec` (`01 02 03 04 39 00 …`, items [1,2,3,4,57,0]).
   There is no room to insert ent 19 pointers in place.
3. **Recommended option (b): relocate the var125≥2 sub-list to verified-free
   0xFF space with ent 19 added, and update the two RECORDS ops that
   reference it.** New reclist at `0x086CC600` (20 bytes: ent 28 ×2, ent 19
   ×2, terminator). Two 4-byte in-place recl_src changes (file offsets
   `0x6741c`, `0x6743e`). Total new bytes in free space: 20 (reclist).
4. **Adding ent 19 to the reclist alone is NOT sufficient — a second patch
   is REQUIRED.** The SEL-4 handler (`0x08065ef3`) gates the Pakapaka menu
   on `BR var416<4 → generic menu`. After the give, var416=0, so even with
   ent 19 present the handler would open the generic 4-item menu, not
   Pakapaka. The design therefore includes a 25-byte trampoline in free
   space (at `0x086CC614`) that checks var125≥2 first, plus a 10-byte
   in-place replacement of the BR with a JMP to the trampoline (file offset
   `0x65ef7`). Total new bytes in free space: 45 (20 reclist + 25
   trampoline). Total in-place changed bytes: 18 (8 recl_src + 10 BR).
5. **Option (c) (install the full reclist for var125≥2) is UNSAFE and is
   NOT recommended.** It would also install ent 16 (Hamigos). The SEL-5
   handler does NOT gate on var125 (only on var416==2), and Hamigos pick-2
   runs the Spat cutscene → Patch A → SEL-6 → `SETVAR var125=1`. A player
   who talked to ent 16 at var125≥2 and picked Hamigos twice would REGRESS
   var125 from 6 back to 1, breaking the Hamtast chain. The recommended
   option adds ONLY ent 19, so this cannot happen.
6. **Open verification item: ent 19's physical PLACE.** The reclist controls
   interaction records; the NPC's physical placement comes from PLACE ops
   in 2.14 entry/cutscene routines. The live evidence establishes that ent
   19 has no interaction record at var125≥2; it does not conclusively
   establish whether ent 19 is physically present in the entity array at
   var125≥2. The live verification plan (§6) checks this first — if ent 19
   is not physically present, a PLACE patch is a follow-up (not designed
   here).

## §1 The 2.14 dispatcher (0x080673a2) — full decode

Entry dispatcher, decoded with `linear` (e19_a, e19_d):

| Address | Op | Meaning |
|---|---|---|
| `0x080673a2` | `BR var125>=2 → 0x08067421` | var125≥2 → OP35 + RECORDS sub-list C |
| `0x080673ac` | `OP35` | var125<2 fall-through: tile patch |
| `0x080673bb` | `BR var125>=2 → 0x0806740e` | (redundant; var125<2 here, not taken) |
| `0x080673c5` | `BR var416==2 → 0x080673ec` | var416==2 → OP35 + RECORDS sub-list B |
| `0x080673cf` | `BR var416==4 → 0x080673fb` | var416==4 → RECORDS sub-list B |
| `0x080673d9` | `RECORDS coll=0x201e2d0 recl_src=0x080674c0` | fall-through: RECORDS sub-list A |
| `0x080673eb` | `RET` | |
| `0x080673ec` | `OP35` | var416==2 path: tile patch |
| `0x080673fb` | `RECORDS coll=0x201e2d0 recl_src=0x080674d4` | var416∈{2,4}: RECORDS sub-list B |
| `0x0806740d` | `RET` | |
| `0x0806740e` | `RECORDS coll=0x201e2d0 recl_src=0x080674e0` | var125≥2 (2nd path): RECORDS sub-list C |
| `0x08067420` | `RET` | |
| `0x08067421` | `OP35` | var125≥2 (1st path): tile patch |
| `0x08067430` | `RECORDS coll=0x201e2d0 recl_src=0x080674e0` | var125≥2 (1st path): RECORDS sub-list C |
| `0x08067442` | `RET` | |

The dispatcher is called from exactly two places (u32 scan for
`0x080673a2`): a CALL at `0x080670cc` (in the 2.14 entry/setup code, after
two op-0x13 entity directives) and a CALL at `0x0806730d` (start of a second
entry routine). Both callers run it on room entry, so the reclist is
installed fresh on every 2.14 entry — the patch takes effect on entry with
no other trigger needed.

**Sub-list selection summary:**

| Condition | RECORDS recl_src | Sub-list | NPCs installed |
|---|---|---|---|
| var125≥2 (either path) | `0x080674e0` | C | ent 28 (Panda) only |
| var125<2, var416∈{2,4} | `0x080674d4` | B | ent 19 (Pakapaka) only |
| var125<2, var416∉{2,4} | `0x080674c0` | A | ent 16 (Hamigos) + ent 19 |

This matches every live observation: at var125=1 (var416=4) the dispatcher
installs sub-list B, so ent 19 is present and Pakapaka works; at var125≥2
it installs sub-list C, so ent 19 is absent and Pakapaka is blocked. The
var416∈{2,4} branches exist because the Hamigos sequence (var416=1→2→4)
changes which NPCs should be interactive at each stage.

## §2 Reclist format

### §2.1 Pointer list + terminator record

A reclist is a **u32 pointer list** (little-endian ROM addresses) in which
each pointer targets a 16-byte interaction record. The list ends at a
pointer to the **terminator record** at `0x080674b0`, whose first two bytes
are `ff 00 ff 00` (ent `0xff`, SEL `0xff`). The RECORDS op installs the
pointed-to records into the runtime record slots at `0x030021e0` (32 slots)
and stops at the terminator record — the live record-slot dump after a
var125≥2 entry shows slots [0..2] = `0x08067490/0x080674a0/0x080674b0`,
i.e. the terminator pointer itself is installed into a slot (where the
engine skips ent `0xff`), confirming the terminator is a record, not a
pointer value.

**Correction to the task brief:** the brief said reclist `0x080674e0` has
"[2]=0xff terminator". The ROM bytes show `[2]=0x080674b0` (a pointer), and
the record AT `0x080674b0` starts `ff 00 ff 00`. The "0xff terminator" is
the record's ent/SEL bytes, not a pointer value. There is no `0xff` or
`0xffffffff` pointer in the list.

### §2.2 The three sub-lists (one table, 11 pointers, 0x080674c0–0x080674ea)

| Sub-list | Start | Pointers (in order) | NPCs |
|---|---|---|---|
| A | `0x080674c0` | `0x08067460, 0x08067480, 0x08067450, 0x08067470, 0x080674b0` | ent 16 SEL 5 (×2), ent 19 SEL 4 (×2), TERM |
| B | `0x080674d4` | `0x08067450, 0x08067470, 0x080674b0` | ent 19 SEL 4 (×2), TERM |
| C | `0x080674e0` | `0x08067490, 0x080674a0, 0x080674b0` | ent 28 SEL 7 (×2), TERM |

Sub-list C is entries 8–10 of the same table as A and B; the dispatcher
selects it by pointing RECORDS at `0x080674e0` instead of `0x080674c0`.
The table is immediately followed at `0x080674ec` by the SEL-5 menu items
(`01 02 03 04 39 00 …`, items [1,2,3,4,57,0]) and at `0x08067500` by the
SEL-4 menu items (`01 02 03 04 45 00 …`, items [1,2,3,4,69,0]) — there is
no slack space between the table and the menus, so sub-list C cannot be
extended in place.

### §2.3 Record format (16 bytes)

Decoded by comparing the seven records (e19_c). Fields:

| Bytes | Type | Meaning |
|---|---|---|
| [0:2] | u16 LE | Entity id (`0x10`=16, `0x13`=19, `0x1c`=28, `0xff`=terminator) |
| [2:4] | u16 LE | SEL number (`0x04`=4, `0x05`=5, `0x07`=7, `0xff`=terminator) |
| [4:6] | u16 LE | `0x0001` in every record (constant; likely record-type/enabled flag) |
| [6:8] | u16 LE | Variant: `0x0002` (variant A) or `0x0000` (variant B) |
| [8:16] | 4× u16 LE | Trigger/geometry fields — **not fully decoded; reused verbatim** (see below) |

Per-record bytes:

| Record | Ent | SEL | Full 16 bytes |
|---|---|---|---|
| `0x08067450` | 19 | 4 | `13 00 04 00 01 00 02 00 08 00 08 00 20 00 10 00` |
| `0x08067470` | 19 | 4 | `13 00 04 00 01 00 00 00 00 00 10 00 28 00 18 00` |
| `0x08067460` | 16 | 5 | `10 00 05 00 01 00 02 00 08 00 08 00 20 00 10 00` |
| `0x08067480` | 16 | 5 | `10 00 05 00 01 00 00 00 00 00 00 00 00 00 00 00 10 00 20 00 18 00` |
| `0x08067490` | 28 | 7 | `1c 00 07 00 01 00 02 00 08 00 08 00 20 00 10 00` |
| `0x080674a0` | 28 | 7 | `1c 00 07 00 01 00 00 00 00 00 00 00 00 00 00 00 08 00 28 00 20 00` |
| `0x080674b0` | 0xff | 0xff | `ff 00 ff 00 00 00 00 00 00 00 00 00 00 00 00 00` |

Each ent/SEL has TWO records (variants A and B), differing in byte[6]
(`0x02` vs `0x00`) and in the trailing 8 bytes. The two variants are
presumably two interaction behaviours (e.g. facing/approach variants, or
pre/post-cutscene behaviour) — the exact semantics of byte[6] and
bytes[8:16] are not decoded here, and the patch does not need them: it
reuses both existing ent 19 records verbatim (the same two pointers
sub-list B already uses), so ent 19 behaves at var125≥2 exactly as it
does at var125<2.

## §3 The ent 19 record

Ent 19 (Pakapaka) has two records, both already in ROM and both already
referenced by sub-lists A and B:

- **Variant A: `0x08067450`** — `13 00 04 00 01 00 02 00 08 00 08 00 20 00 10 00`
  (ent 19, SEL 4).
- **Variant B: `0x08067470`** — `13 00 04 00 01 00 00 00 00 00 10 00 28 00 18 00`
  (ent 19, SEL 4).

Both pointers appear in sub-list A (`0x080674c0` indices 2, 3) and sub-list
B (`0x080674d4` indices 0, 1). The patch adds these same two pointers to
the new var125≥2 reclist — no new record data is created, so there is no
record-format risk.

The SEL-4 handler they dispatch to is at `0x08065ef3` (from the SWITCH
n=10 table at `0x08065c99`, index 3 → `0x08065ef3`). Its menu is items
[1,2,3,4,69,0] at `0x08067500` (Pakapaka=69, item 5), and the Pakapaka
pick target is `0x08066355` (cutscene setup → RELOAD 20 → 2.20). The
handler is gated on var416 (see §4.2) — that gate is part of this design.

## §4 Patch design (recommended option b)

### §4.1 Part 1 — Relocated var125≥2 reclist (ent 19 added)

**New reclist at GBA `0x086CC600` (file offset `0x6cc600`), 20 bytes, in
verified-free 0xFF space.** Layout (ent 28 first, preserving the existing
slot order, then ent 19, then terminator):

| Index | Pointer | Record |
|---|---|---|
| [0] | `0x08067490` | ent 28 SEL 7, variant A |
| [1] | `0x080674a0` | ent 28 SEL 7, variant B |
| [2] | `0x08067450` | ent 19 SEL 4, variant A |
| [3] | `0x08067470` | ent 19 SEL 4, variant B |
| [4] | `0x080674b0` | TERMINATOR (ent 0xff) |

Exact bytes (20): `90 74 06 08 a0 74 06 08 50 74 06 08 70 74 06 08 b0 74 06 08`

**Free-space verification (e19_e, e19_k):** the 0xFF run containing
`0x086CC600` starts at `0x086CC538` and is 2760 bytes long (ends
`0x086CCFFC`). The 48-byte window `0x086CC600–0x086CC62F` (reclist +
trampoline) is entirely `0xFF`. The Might-T design proposed 172 bytes at
`0x086CC538` (NOT applied, so still free); this design starts at
`0x086CC600`, after the Might-T region (`0x086CC538+172=0x086CC5E4`), so
the two designs do not overlap if both are later applied.

**In-place recl_src changes (2 × 4 bytes).** The RECORDS op is 18 bytes
with recl_src as a u32 at offset +14, followed by RET (`0x1f`). Both
RECORDS ops that reference sub-list C are changed from `0x080674e0` to
`0x086CC600`:

| RECORDS op | recl_src file offset | Old bytes | New bytes |
|---|---|---|---|
| `0x0806740e` (var125≥2, 2nd path) | `0x6741c` | `e0 74 06 08` | `00 c6 6c 08` |
| `0x08067430` (var125≥2, 1st path) | `0x6743e` | `e0 74 06 08` | `00 c6 6c 08` |

**Caller census (e19_k):** exactly two u32 references to `0x080674e0`
exist ROM-wide (the two RECORDS ops above). Changing both redirects every
user of sub-list C. The original sub-list C table at `0x080674e0` becomes
dead data (harmless; nothing else references it). Sub-lists A and B are
untouched, so var125<2 behaviour is byte-identical.

### §4.2 Part 2 — SEL-4 handler var416 gate (trampoline, REQUIRED)

**Why it is required.** The SEL-4 handler (`0x08065ef3`):

```
0x08065ef3  SETVAR var18=19
0x08065ef7  BR var416<4 -> 0x08065f2f     (generic 4-item menu)
0x08065f01  CALL 0x084a9eee
0x08065f06  MENU count=6 items=[1,2,3,4,69,0] @0x08067500   (Pakapaka menu)
0x08065f10  SWITCH n=6 -> Pakapaka pick = 0x08066355
```

After the give, var416=0, so `BR var416<4` is taken and the handler opens
the generic menu — Pakapaka (item 5, word 69) is not in it. Adding ent 19
to the reclist alone would make the NPC talkable but would NOT make the
Pakapaka exit available. The gate must be bypassed at var125≥2 while
being preserved at var125<2 (where it prevents Pakapaka before Hamigos —
the Pakapaka pick target `0x08066355` does not itself check var125/var416,
so removing the gate entirely would let the player pick Pakapaka at
var125=0 and skip var125=1, breaking the chain).

**Trampoline at GBA `0x086CC614` (file offset `0x6cc614`), 25 bytes,
immediately after the new reclist:**

```
0x086CC614  BR var125>=2 -> 0x08065f01     (Pakapaka menu; var125>=2 skips the var416 gate)
0x086CC61E  BR var416<4 -> 0x08065f2f       (generic menu; var125<2 and var416<4)
0x086CC628  JMP 0x08065f01                  (Pakapaka menu; var125<2 and var416>=4)
```

Exact bytes (25): `31 00 7d 00 02 00 01 5f 06 08 32 00 a0 01 04 00 2f 5f 06 08 0c 01 5f 06 08`

The BR encodings reuse the exact opcode/operand formats of the original
instructions (`0x31` = BR var>=value, `0x32` = BR var<value; format
`<op> 00 <var u16 LE> <value u16 LE> <target u32 LE>`), verified against
the dispatcher BR at `0x080673a2` and the original BR at `0x08065ef7`.

**In-place BR replacement (10 bytes, file offset `0x65ef7`).** The original
BR var416<4 is 10 bytes (`32 00 a0 01 04 00 2f 5f 06 08`). Replace with:

| Bytes | Meaning |
|---|---|
| `0c 14 c6 6c 08` (5 bytes) | JMP `0x086CC614` (trampoline) |
| `0c 01 5f 06 08` (5 bytes) | JMP `0x08065f01` (Pakapaka menu) — padding / fallback |

The second JMP is dead code (the first JMP is unconditional, so execution
never falls through to it), but it is a semantically correct fallback: if
execution ever reached it, it would go to the Pakapaka menu, which is the
correct fall-through for var416≥4. Using a JMP rather than zero padding
means the dead bytes are valid instructions, not garbage.

**Total patch footprint:**
- Free space: 45 bytes (`0x086CC600–0x086CC62C`): 20-byte reclist + 25-byte
  trampoline.
- In-place: 18 bytes (8 recl_src + 10 BR replacement).
- Nothing else in the ROM is touched. The OP35 tile patches, the
  dispatcher branches, the menus, the records, and sub-lists A/B are all
  byte-identical.

### §4.3 Options considered and rejected

**(a) Extend sub-list C in place — IMPOSSIBLE.** Sub-list C
(`0x080674e0`, 12 bytes) is immediately followed by the SEL-5 menu at
`0x080674ec`. There is no room for two more pointers (8 bytes) before the
menu data. Overwriting the menu would break the Hamigos menu (items
[1,2,3,4,57,0]).

**(c) Install the full reclist (sub-list A, `0x080674c0`) for var125≥2 —
UNSAFE, NOT recommended.** This would change the two RECORDS recl_src
values to `0x080674c0` instead of relocating. It adds ent 19, but it ALSO
adds ent 16 (Hamigos). The SEL-5 handler (`0x08065eb7`) does NOT gate on
var125 — it only returns early on `BR var416==2 → main loop`. At var125≥2
(var416=0), ent 16 would open the Hamigos menu, and picking Hamigos twice
runs the Spat cutscene (`0x0806634b` → CALL `0x0806648e`) → Patch A →
feet SEL-6 → `SETVAR var125=1` (`0x08066798`). That REGRESSES var125 from
6 back to 1, destroying the Hamtast chain the player just completed. The
recommended option adds ONLY ent 19, so this cannot happen.

**(d) Install sub-list B (`0x080674d4`) for var125≥2 — WRONG.** Sub-list B
is ent 19 only. It would REMOVE ent 28 (Panda) from the var125≥2 reclist,
breaking the SEL-7 lesson (the player needs Panda at var125=7 to learn
Hamtast). Rejected.

**(e) SETVAR var416=4 in the dispatcher var125≥2 path (instead of the
trampoline) — REJECTED as riskier.** Adding `SETVAR var416=4` before the
RECORDS in the var125≥2 paths would make the SEL-4 handler's BR var416<4
false, opening the Pakapaka menu. But var416 is read by the SEL-9 handler
(NATIVE JNE var416==2 gate at `0x08065e23`) and by the dispatcher itself
on re-entry, and var416=4 is a meaningful stage value (post-SEL-6). Forcing
it to 4 at var125≥2 entry could change SEL-9 behaviour and dispatcher
re-entry behaviour in ways that are hard to bound statically. The
trampoline confines the change to the SEL-4 menu decision only.

## §5 Risks and side effects

### §5.1 Of the recommended option (b + trampoline)

- **Ent 19's physical PLACE (open item, see §0.6).** The reclist controls
  interaction records. If ent 19 is not physically placed in 2.14 at
  var125≥2 (no NPC visible at (16,14)), the player cannot trigger SEL-4
  even with the record present. The 2.14 entry PLACE routines I traced
  (`0x08067290` region) place ent 16 and ent 29/hide-ent-15; the ent 19
  PLACEs (`0x08067180`, `0x0806718f`, `0x080671ba`, `0x080671de`,
  `0x080671fc`, `0x0806720b`, `0x0806721a`) sit in cutscene/entry routines
  whose var125 gating I did not fully resolve statically. The live
  verification (§6 step 1) checks physical presence first. If ent 19 is
  absent, a PLACE patch is needed as a follow-up (likely a gated PLACE
  row in the entry installer, Might-T style).
- **The trampoline's var125>=2 check uses the same BR opcode as the
  dispatcher.** Op `0x31` (BR var>=value) is confirmed from the dispatcher
  (`0x080673a2`: `31 00 7d 00 02 00 …` = BR var125>=2). The trampoline
  reuses it verbatim with a different target. Low risk.
- **The 5-byte JMP padding in the SEL-4 handler is dead code.** It is a
  valid JMP to the Pakapaka menu, so even in the (impossible) event of
  fall-through it behaves correctly. Low risk.
- **Free-space collision with the Might-T design.** This design starts at
  `0x086CC600`, after the Might-T design's 172 bytes (`0x086CC538–
  0x086CC5E3`), so they do not overlap. If the Might-T design is later
  applied, both patches coexist. (If a future patch also wants
  `0x086CC600`, it must pick a different offset in the 2760-byte free run.)
- **No effect on var125<2.** Sub-lists A/B, the dispatcher branches, the
  SEL-4 handler's var416<4 gate (for var125<2, via the trampoline's second
  BR), and the SEL-5 handler are all preserved. The var125=1 (Hamigos×2)
  and var125=2 (Pakapaka) steps are byte-identical to vanilla.
- **No effect on other rooms.** The changed RECORDS ops and the SEL-4
  handler are 2.14-specific. The reclist pointers and the trampoline
  reference only 2.14 code/data. No other room's dispatcher, reclist, or
  handler is touched.

### §5.2 What the patch does NOT fix

- It does not fix the 2.8 SEL-7 tile question (the return leg 2.8 →
  world map). The (b)+(c) trace found the SEL-7 tile statically in blob
  `0x08295eb8` at (20–22,26–28); that leg still needs a live verification
  (the driver's minecart attempts failed on a stuck menu). This patch only
  unblocks the 2.14 → 2.20 exit.
- It does not change the give mechanism (var125 += boards set), the 2.8
  gate (var125==6 + FLAG472==1 + FLAG165==0), or the SEL-7 lesson. Those
  are already verified.
- It does not make Pakapaka available before Hamigos. At var125<2 with
  var416<4, the trampoline still routes to the generic menu, exactly as
  vanilla.

### §5.3 If the live test shows ent 19 is not physically present

Then the reclist patch is necessary but not sufficient, and a second patch
is needed: a gated PLACE row for ent 19 in the 2.14 entry installer (the
routine that CALLs the dispatcher at `0x080670cc`), placed at (16,14)
with ent 19's anim pointer, gated on var125≥2 (or ungated, if the entry
installer runs only on 2.14 entry and ent 19's presence at var125<2 is
already handled by the existing PLACEs). That design is NOT done here —
it depends on the live finding.

## §6 Live verification plan

Build a patched ROM (apply the patch per §4; do NOT commit it — test ROM
only, kept outside the repo per the ROM rule), then:

1. **Ent 19 physical presence.** Load the patched ROM. Reach 2.14 at
   var125≥2 (e.g. load the QS6 probe state, or play through to the give).
   Confirm ent 19 is visible at (16,14) (screenshot / entity-array read:
   ent 19 should be in the entity array with position (16,14)). If it is
   NOT visible, stop — the PLACE follow-up (§5.3) is needed; do not
   proceed to step 2.
2. **Reclist install.** Read the runtime record slots at `0x030021e0`.
   Expect slots [0..4] = `0x08067490, 0x080674a0, 0x08067450, 0x08067470,
   0x080674b0` (ent 28 ×2, ent 19 ×2, terminator). If slots [2..3] are
   not the ent 19 records, the reclist patch did not take effect.
3. **SEL-4 menu.** Setpos (20,14), face west (dir=3), press X (2s). Expect
   the SEL-4 menu (pc `0x08065f06`, MENU count=6, items [1,2,3,4,69,0]).
   If the generic 4-item menu opens instead, the trampoline did not take
   effect (or var125<2 — confirm var125≥2 by fresh read first).
4. **Pakapaka pick → 2.20.** In the SEL-4 menu, Down ×4 (cursor_row=4,
   verify by RAM read), X (2s) → Pakapaka pick (target `0x08066355`) →
   cutscene → RELOAD 20 → 2.20 at (24,25), var125=2 (fresh read). This is
   the exit that was blocked; it proves the patch unblocks the route.
5. **No regression at var125<2.** From a var125<2 state (e.g. var125=1,
   var416=4), confirm Pakapaka still works via SEL-4 (menu + pick →
   2.20, var125=2). And from var125=0, var416=0, confirm ent 19's SEL-4
   still opens the generic menu (not Pakapaka) — the trampoline preserves
   the gate.
6. **No Hamigos regression.** At var125≥2, confirm ent 16 is NOT present
   (no NPC at (16,17) other than Panda, and no SEL-5 record in the slots).
   This confirms the patch did not add ent 16 (the option-(c) hazard).
7. **Full route (after steps 1–6 pass).** Give (3 boards + strap) at
   var125=3 → var125=6 → exit via Pakapaka → 2.20 → 2.2 → world map →
   var15=7 → 2.7 → minecart → 2.8 → gate → var125=7 → 2.8 SEL-7 menu
   item 4 → world map → var15=14 → 2.14 → SEL-7 lesson → FLAG137=1,
   var125=8. This is the complete natural Hamtast route the patch
   unblocks.

## §7 Proposed Rom.py patch entry (NOT applied — draft only)

Following `HAMTAST_LESSON_PATCH` and the sel-9 draft in
`Archipelago/worlds/hamham_heartbreak/Rom.py` (same `(offset, expect, new,
description)` tuple format; gated to `full_shuffle` like Hamtast — the
patch fixes a vanilla dead-end, so gating matches the sel-9 precedent):

```python
# Ent 19 (Pakapaka) in the 2.14 var125>=2 reclist, full_shuffle only
# (ent19_reclist_patch_design_2026-11-12.md). In the shipped ROM the 2.14
# entry dispatcher installs the Panda-only reclist (0x080674e0) at var125>=2,
# so ent 19 has no interaction record after the give and the player cannot
# leave 2.14 (destination menu dead, 2.15 a closed loop) — the Hamtast route
# dead-ends. Fix: relocate the var125>=2 reclist to free 0xFF space at
# 0x086CC600 with ent 19's two records added (ent 28 x2, ent 19 x2,
# terminator), and point both RECORDS ops at it. A second, required part:
# the SEL-4 handler gates the Pakapaka menu on var416<4, and var416=0 after
# the give, so a 25-byte trampoline at 0x086CC614 checks var125>=2 first
# (Pakapaka menu) and preserves the var416<4 gate only for var125<2.
# The BR at 0x08065ef7 is replaced with a JMP to the trampoline (+ a JMP
# to the Pakapaka menu as dead-code padding).
ENT19_RECLIST_PATCH = [
    # New reclist (20 bytes) at 0x086CC600: ent 28 x2, ent 19 x2, terminator.
    (0x6cc600, bytes(20 * b"\xff"),
     bytes.fromhex("90740608a07406085074060870740608b0740608"),
     "2.14 var125>=2 reclist: ent 28 x2, ent 19 x2, terminator"),
    # Trampoline (25 bytes) at 0x086CC614: var125>=2 -> Pakapaka menu;
    # var416<4 -> generic menu; else -> Pakapaka menu.
    (0x6cc614, bytes(25 * b"\xff"),
     bytes.fromhex("31007d000200015f06083200a00104002f5f06080c015f0608"),
     "SEL-4 handler trampoline: var125>=2 bypasses the var416<4 gate"),
    # RECORDS @0x0806740e recl_src: 0x080674e0 -> 0x086CC600.
    (0x6741c, bytes.fromhex("e0740608"), bytes.fromhex("00c66c08"),
     "2.14 var125>=2 RECORDS (2nd path) recl_src -> new reclist"),
    # RECORDS @0x08067430 recl_src: 0x080674e0 -> 0x086CC600.
    (0x6743e, bytes.fromhex("e0740608"), bytes.fromhex("00c66c08"),
     "2.14 var125>=2 RECORDS (1st path) recl_src -> new reclist"),
    # SEL-4 handler BR var416<4 (10 bytes) -> JMP trampoline + JMP Pakapaka menu.
    (0x65ef7, bytes.fromhex("3200a00104002f5f0608"),
     bytes.fromhex("0c14c66c080c015f0608"),
     "SEL-4 handler: BR var416<4 -> JMP trampoline (var125>=2 bypass)"),
]
```

Gating note: Hamtast and sel-9 are gated to `full_shuffle`; this patch is
drafted the same way. Whether it should also apply in `starters_vanilla`
is a separate decision (vanilla mode mirrors the shipped ROM; the dead-end
is a vanilla bug, so a vanilla-mode fix would deviate from "vanilla" —
but it would also make the vanilla Hamtast route completable).

## §8 Drafted unit test (NOT added to the repo — draft only)

In the style of `test_hamtast_lesson_patch_full_shuffle_only` in
`worlds/hamham_heartbreak/test/test_rom.py`:

```python
def test_ent19_reclist_patch_full_shuffle_only(self) -> None:
    """full_shuffle adds ent 19 to the 2.14 var125>=2 reclist and bypasses
    the SEL-4 var416 gate at var125>=2; other modes do not."""
    from worlds.hamham_heartbreak.Rom import ENT19_RECLIST_PATCH

    base_rom = get_base_rom_bytes()
    by_off = {off: (expect, patched) for off, expect, patched, _ in ENT19_RECLIST_PATCH}
    # The base ROM has 0xFF at the free-space offsets and the original
    # bytes at the in-place offsets.
    self.assertEqual(base_rom[0x6CC600:0x6CC600 + 20], bytes(20 * b"\xff"))
    self.assertEqual(base_rom[0x6CC614:0x6CC614 + 25], bytes(25 * b"\xff"))
    self.assertEqual(base_rom[0x6741C:0x6741C + 4], bytes.fromhex("e0740608"))
    self.assertEqual(base_rom[0x6743E:0x6743E + 4], bytes.fromhex("e0740608"))
    self.assertEqual(base_rom[0x65EF7:0x65EF7 + 10],
                     bytes.fromhex("3200a00104002f5f0608"))

    full = apply_modifications(
        rom_data=base_rom, seed_name="SEED", player_id=1, player_name="Player1",
        options={"walk_speed": "fast", "word_shuffle": "full_shuffle"},
    )
    # New reclist: ent 28 x2, ent 19 x2, terminator.
    self.assertEqual(full[0x6CC600:0x6CC600 + 20],
                     bytes.fromhex("90740608a07406085074060870740608b0740608"))
    # Both RECORDS ops now point at the new reclist.
    self.assertEqual(full[0x6741C:0x6741C + 4], bytes.fromhex("00c66c08"))
    self.assertEqual(full[0x6743E:0x6743E + 4], bytes.fromhex("00c66c08"))
    # SEL-4 handler BR replaced with JMP trampoline.
    self.assertEqual(full[0x65EF7:0x65EF7 + 10],
                     bytes.fromhex("0c14c66c080c015f0608"))

    vanilla = apply_modifications(
        rom_data=base_rom, seed_name="SEED", player_id=1, player_name="Player1",
        options={"walk_speed": "fast", "word_shuffle": "starters_vanilla"},
    )
    self.assertEqual(vanilla[0x6CC600:0x6CC600 + 20], bytes(20 * b"\xff"))
    self.assertEqual(vanilla[0x6741C:0x6741C + 4], bytes.fromhex("e0740608"))
    self.assertEqual(vanilla[0x65EF7:0x65EF7 + 10],
                     bytes.fromhex("3200a00104002f5f0608"))
```

## §9 Probe scripts

All in `~/workspace/hamtaro/`, static only, read-only ROM:

| script | md5 | what it did |
|---|---|---|
| e19_a.py | 0e9ae80d4cb064cc855b620a475414ed | dispatcher 0x080673a2 decode |
| e19_b.py | 5f3c2b6f0523722708d6ac38ecc15380 | branch targets 0x0806740e/0x08067421 + reclist raw bytes |
| e19_c.py | 99cf012fd294f800584dba1a8041d13e | record dumps (7 records) + reclist pointer list |
| e19_d.py | 8d6f5980ceee9ad590677198920887cf | var416 branch targets + OP35 decodes |
| e19_e.py | 93893a8cedc9fc295e9fd201f01ccfbe | free-space check at 0x086CC538 |
| e19_f.py | c61fe265a06be4f8f55f739ed54ac93d | SEL-4 handler decode (SEL-5 handler mis-addressed) |
| e19_g.py | 265e354fef91402b4b0d6e47cd01ed70 | SWITCH n=10 table + raw bytes near SEL-5 handler |
| e19_h.py | 3d5637dd2922c677157aef9b7b779668 | SEL-5 handler (correct addr 0x08065eb7) + SEL-4 var416 branch + SEL-7 handler |
| e19_i.py | a5437aebd1806e5241c9c4f35cce2f75 | Pakapaka pick + Hamigos pick-2 + SEL-9 handler |
| e19_j.py | acb5d9b7123fb70c7d7eb91997cc0a97 | exact bytes: RECORDS ops, BRs, CALL, JMP, RET |
| e19_k.py | 96dc52ba36cfdfb55af258ba0538bdd0 | RECORDS 18-byte confirm + free space 0x086CC600 + caller censuses |
| e19_l.py | c989134ea5c2a477c128e3b2d398ca0a | dispatcher caller refs |
| e19_m.py | f84fec7624570486212d23b5386e32e0 | entry code near dispatcher callers |
| e19_n.py | 66eb0399f221e00dc8bcf73f8107a0f3 | PLACE routine context + raw bytes |
| e19_o.py | c6fd06fca85db3219aa00dff03cf13cc | PLACE op decodes (3 PLACEs) + caller ref |
| e19_p.py | f3709f70a4eb217de4b79314ff397b44 | PLACE scan (ent 16/19/29/15) in 2.14 region |
| e19_q.py | f0e346e56e3c8767d20939a333b4a184 | PLACE routine context (linear decodes from 0x08067140/0x08067160, mid-instruction — not load-bearing) |
| e19_r.py | ef5f877c1534425edb07c0083eee5c5d | patch byte verification (dry run, all assertions pass) |

## §10 Decision needed (for the user / parent agent)

**UPDATE 2026-11-12 (driver run 06:15 EST) — live verification §6 step 1 DONE: ent 19 is NOT physically present in 2.14 at var125≥2.** QS6 (2.14, var125=4, FLAG472=1) entity dump (`test_harness/read_ents214_drv_2026-11-12.lua` → `/tmp/ents214_drv.txt`): no entity at (16,14), nothing on row 14 at all; active entities only at (31,3), (27,3), (24,3), (9,21), (6,3), (19,16)×2 (ent 16 + ent 28 Panda), (9,3)×2, player (15,18). Screenshot confirms empty sand west of Hamtaro at row 14. Reclist slots 0–2 = 0x08067490/0x080674a0/0x080674b0 (Panda-only, as expected unpatched). **The reclist + trampoline patch (§4) is necessary but NOT sufficient — a PLACE patch for ent 19 is required as follow-up (§5.3), not yet designed.** Do not live-verify §6 steps 2–7 until the PLACE design exists and the patch is applied.

1. **Apply the patch?** Design is complete and byte-verified (dry run,
   e19_r.py — all assertions pass); nothing was written to the ROM or the
   repo. If approved, the patch entry (§7) + test (§8) go into the world,
   gated to `full_shuffle`, and the suite + Generate + fuzz are re-run.
2. **Gating:** `full_shuffle` only (drafted), or also `starters_vanilla`?
3. **Live verification:** after applying, the §6 plan (patched-ROM live
   test, starting with ent 19 physical presence) is still needed — static
   analysis proves the reclist and the handler routing, not the NPC's
   physical placement or the 2.20 arrival.
4. **AP logic:** until/unless the patch ships, AP logic must not route
   Hamtast through the 2.14 post-give exit (it is a dead-end in the shipped
   ROM); if the patch ships, the Pakapaka exit becomes the route and the
   id 167 gating (boards + strap + Sunny Peak access, plus the var125+=
   boards give rule) becomes completable.
