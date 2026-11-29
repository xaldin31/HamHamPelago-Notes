# Hamtast var125=1 Entry Trace — 2026-11-11

**Task:** Static-only trace of the exact entry point that sets var125=1 (the "first Panda approach") for the Hamtast word lesson (word 67, FLAG137) in Hamtaro: Ham-Ham Heartbreak (GBA). Focus: var125=0 → 1 only. The already-known natural route (boards+strap → minecart → var125=7 → lesson) is NOT repeated here.

**Method:** hamtools `g11_lib.linear` script decoding + raw-byte scans + `g10_common.lz77` decompression of OP35 attr patches + Ghidra/PyGhidra decompiles (project `hamtaro.gpr`). No emulator, ROM file, repo, or live state touched.

**Confidence labels:** [verified] = confirmed by two independent methods or by raw bytes; [high] = single strong decode with consistent cross-checks; [medium] = plausible inference, one supporting datum; [low] = guess / untested.

**Prior work verified, not re-derived:** `hamtast_sel6910_trace_2026-11-11.md` (SEL-9 gate, generic menu, SEL-6/10 ungated, var416 writers) and `hamtast_lever_retrace_2026-11-11.md` (op 0x22 predicate, var125 census, lesson sub). This report VERIFIES those claims and extends them with the tile-SEL map, the Ghidra NATIVE decompile, and the op 0x3c finding.

---

## 1. SEL → handler table, 2.14 (Sunny Peak)

2.14 main loop `0x08065c6a` (OP05, PLAYERLOOP, OP41 selector→VAR96, BR var96==0 → SEL dispatch `0x08065c99`). SWITCH `@0x08065c99` n=10, table[SEL−1]:

| SEL | Handler | First ops | MENU (if any) | Notes |
|-----|---------|-----------|---------------|-------|
| 1 | `0x08065e6b` | CALL `0x084a9eee`; MENU | MENU `@0x08065e70` count=4 items=[1,2,3,4] items@`0x084aab26` pred@`0x084aab54`; SWITCH n=4 → [0x0806609a, 0x0806614b, 0x080661ec, 0x080662be]; JMP main loop | Generic 4-item menu (Hamha/Hif-hif/Tack-Q/Digdig). Item handlers are bare word-pick CALLs → JMP main loop (see §5). |
| 2 | `0x08065e17` | CALL `0x084aba08`; CALL `0x084a9fcc`; RELOAD 15 | none | Exit to 2.15. |
| 3 | `0x08065d54` | NATIVE `0x08049859`; op 0x23 / op 0x22 ×4; JMP main loop | none | "Wait for input" fragment (same op pattern as the op 0x3c branch targets, §3). This is the tile-B SEL-3 strip handler (face strip (8–10,23)). |
| 4 | `0x08065ef3` | SETVAR var18=19; BR var416<4 → `0x08065f2f` | MENU `@0x08065f06` count=6 items=[1,2,3,4,69,0] items@`0x08067500` pred@`0x08067506`; SWITCH n=6 → [0x080660cd, 0x0806619d, 0x08066200, 0x080662be, 0x08066355, 0x080663f0] | ent 19 talk. The BR var416<4 gates the menu: if var416>=4 the menu is skipped (falls to `0x08065f2f`). |
| 5 | `0x08065eb7` | SETVAR var18=16; BR var416==2 → main loop `0x08065c6a` | MENU `@0x08065eca` count=6 items=[1,2,3,4,57,0] items@`0x080674ec` pred@`0x080674f4`; SWITCH n=6 → [0x080660a4, 0x08066155, 0x080661f6, 0x080662c8, 0x0806634b, 0x080663f0] | ent 16 talk. **BR var416==2 suppresses ent-16 chat once var416==2** (the SEL-9 gate value). |
| 6 | `0x08065fce` | op 0x3c (10 bytes, target `0x08066032`); JMP `0x08065fec` | none | Tile SEL (feet, see §4). op 0x3c is a CONDITIONAL branch (§3) — not purely ungated. |
| 7 | `0x08065f87` | SETVAR var18=16; BR var125==2 → `0x08065f9e`; op 0x22 (predicate) | MENU `@0x08065fa3` count=4 items=[1,2,3,4] items@`0x084aab26` pred@`0x084aab54`; SWITCH n=4 → [0x080660f6, 0x080661a7, 0x08066229, 0x080662fc] | Panda (ent 28) talk. Item 1 (Hamha) → `0x080660f6` → CALL lesson sub `0x080669a8` (`@0x08066113`, sole caller). At var125==0 the lesson sub does NOT set var125 (see §3). |
| 8 | `0x08065e91` | CALL `0x084a9eee`; MENU | MENU `@0x08065e96` count=4 items=[1,2,3,4] items@`0x084aab26` pred@`0x084aab54`; SWITCH n=4 → [0x0806609a, 0x0806619d, 0x080661e2, 0x080662d7]; JMP main loop | Generic 4-item menu (same items/preds as SEL-1). |
| 9 | `0x08065e23` | NATIVE `0x08020769` (var416==2 gate); CALL `0x08057240`; CALL `0x0805727e`; CALL `0x08066702`; JMP `0x08065fec` | none | Tile SEL (feet, see §4). **Gated on var416==2** (§2). No menu in this handler. |
| 10 | `0x08065fdd` | op 0x3c (10 bytes, target `0x08066066`); JMP `0x08065fec` | none | Tile SEL (feet, see §4). op 0x3c is a CONDITIONAL branch (§3) — not purely ungated. |

Generic menu fragment `0x08065e45` (reached by SEL-1's inline MENU, SEL-8's inline MENU, and the SWITCH fall-through at `0x08065cc3`): CALL `0x084a9eee`; MENU `@0x08065e4a` count=4 items=[1,2,3,4] items@`0x084aab26` pred@`0x084aab54`; SWITCH n=4 → [0x0806609a, 0x0806614b, 0x080661e2, 0x080662be]; JMP main loop. **This is the menu the probe saw at pc `0x08065E4B` (MENU+1) — it is the GENERIC menu, not SEL-9's.** [verified]

---

## 2. NATIVE 0x08020769 — `Event_NativeJumpIfVarNotEqual` (JNE)

### 2.1 What it does [verified — Ghidra decompile + Capstone disassembly agree]

Ghidra decompile (PyGhidra, `hamtaro.gpr`, `/tmp/var125_ghidra.txt`):

```
// Event_NativeJumpIfVarNotEqual @ 08020768 (thumb)
void Event_NativeJumpIfVarNotEqual(char *param_1) {
  // copies 8 operand bytes to stack; cVar1 = operand[0] (type)
  if (cVar1 == '\0') {
    uVar3 = (ushort)*(byte *)((uint)uStack_14 + _DAT_08020798);  // byte var
  } else {
    uVar3 = *(ushort *)((uint)uStack_14 * 2 + _DAT_080207b4);     // word var
  }
  if (uStack_12 == uVar3) { uVar2 = 9; }          // equal -> fall through
  else { *_DAT_080207cc = uStack_10; uVar2 = 0xfffffffc; }  // not equal -> PC = target
  (*UNRECOVERED_JUMPTABLE)(uVar2);
}
```

Literals (verified in raw bytes): `_DAT_08020798` = `0x02003990` (byte-var base), `_DAT_080207b4` = `0x0201d0b0` (word-var base), `_DAT_080207cc` = `0x03002c50` (script PC). Function entry `0x08020769` (Thumb, `push {r4,r5,lr}` at `0x08020768`).

**Semantics:** a 14-byte operand block `[type u8 | var# u16 | value u16 | target u32]` (operands start at the byte after the native address). If `type==0`, read byte var `0x02003990 + var#`; if `type!=0`, read word var `0x0201d0b0 + 2*var#`. If var **==** value, fall through (return 9). If var **!=** value, set script PC = target (return −4). It is a **JNE** (jump-if-not-equal). It does NOT open a menu, move an NPC, or check flags — it is a pure var-comparison branch. 70 uses ROM-wide, all 14-byte layout. [verified]

### 2.2 The SEL-9 instance [verified]

SEL-9 handler `0x08065e23`, raw bytes (14): `1c 69 07 02 08 00 a0 01 02 00 6a 5c 06 08`
= op `0x1c`, native addr `0x08020769`, operands type=0, var#=416 (`0x01a0`), value=2, target=`0x08065c6a` (main loop).

**Parse:** if var416 **==** 2, fall through (continue SEL-9 handler → shared fragment → var125=1). If var416 **!=** 2, jump to main loop `0x08065c6a` (bail, no menu, no cutscene, no var change). **SEL-9 is gated on var416==2.** [verified]

### 2.3 The var416 entry-reset — SEL-9 is closed on entry [verified]

2.14 entry `0x08065c60`: CALL `0x08066dfa`, CALL `0x08066ea5`, then main loop `0x08065c6a`.

Entry helper `0x08066dfa`: BRFLAG flag234 → `0x08066ea4` (RET); FLAG724=0; BR var125>=2 → `0x08066e2c`; BR var125==1 → `0x08066e23` (SETVAR var416=4, JMP `0x08066e49`); else SETVAR var416=0, JMP `0x08066e49`. At `0x08066e49`: **SETVAR var416=0** (overwrites the var416=4 from `0x08066e23`), then SEL=VAR125, SWITCH n=8 → var429 mapping (var125=1→RET; 2–3→var429=0; 4→var429=1; 5→var429=2; 6→var429=3; 7–8→var429=4; var125=0 falls through to JMP `0x08066ea4` RET).

**Net effect: on every 2.14 entry var416 is reset to 0 regardless of var125.** The var416=4 at `0x08066e23` is dead (immediately overwritten at `0x08066e49`). [verified]

Entry gate `0x08066ea5`: BRFLAG flag391==0 → `0x08066ec4`; BR var125>=1 → `0x08066ec4`; else op 0xb, op 0xa, JMP `0x08066eec`.

**Consequence:** in the probe lineage (var125=0, no boards/strap), var416==0 on entry, so SEL-9's NATIVE gate (var416==2) **always bails**. SEL-9 cannot be entered from a fresh 2.14 entry without var416=2 being set during the visit. The var416=2 writers are `0x08061269` (fragment touching FLAG252/var110 — room attribution not done) and `0x08066502` (see §3); **both fragments have NO u32 referrer** (orphaned or reached via relative branch/SWITCH), so their trigger is unknown. [verified for the reset; the var416=2 trigger is an open item]

### 2.4 The other NATIVE in the shared fragment

- NATIVE `0x0801183d` (`Native_56sites`, Ghidra decompile): an entity-placement/movement native (entity struct stride `0x68`; offsets `0x18/0x1c/0x20/0x24/0x28/0x2c/0x60`; computes per-frame velocity via `Math_DivSigned`). It places/moves an NPC. Not a var125 gate. [high]
- NATIVE `0x08018859` (`Event_NativeJumpIfEntityAnim`, Ghidra decompile): conditional jump on an entity's animation — if entity's dir byte (+`0x60`)==0 OR entity's animPtr (+`0x04`) != operand, fall through (return 9); else PC = operand target (return −4). A "jump if entity is playing this anim" primitive. Not a var125 gate. [high]

---

## 3. The var125=1 chain — every gate

### 3.1 The shared fragment `0x08065fec` → CALL `0x08066781` → var125=1 [verified]

Shared fragment `0x08065fec`:
```
CALL 0x08057240, CALL 0x0805727e, op 0x3b,
SETVAR var56=1, SETVAR var12=0, SETWORDVAR var55=32,
SETVAR var228=10, SETVAR var232=3, SETVAR var231=3,
NATIVE 0x0801183d, OP05, NATIVE 0x08018859,
CALL 0x08066781, JMP 0x08065c6a (main loop)
```

Referrer census (raw-byte scan, u32): `0x08065fec` has exactly **THREE** referrers — `0x08065e41` (SEL-9's JMP), `0x08065fd9` (SEL-6's JMP), `0x08065fe8` (SEL-10's JMP). **SEL-6/9/10 are the ONLY entries to the shared fragment.** [verified]

`0x08066781` (full decode):
```
OP35 (15 bytes: src=0x082ae5c0, dst=0x0201e2d0, p1=96, p2=40, p3=96),
OP35 (sic — the linear output shows OP35 first; the fragment is:)
  OP35 src=0x082ae5c0 dst=0x0201e2d0,
  SETVAR var18=19, SETVAR var416=3,
  SETVAR var125=1 @0x08066798,
  op 0xb, CALL 0x084a9ff2, SETVAR var230=2, CALL 0x080d0138,
  CALL 0x08066ecd, SETVAR var416=4, SETVAR var230=0,
  op 0x44 ×2, RECORDS coll=0x0201e2d0 recl_src=0x080674d4,
  NATIVE 0x080187e5, CALL 0x084ac149, SETWORDVAR var45=128,
  op 0x10, OP05, op 0x3c, op 0x10, op 0xf, op 0x3e, OP05, op 0x3c,
  CALL 0x084b46d9, TEXT ptr 0x08476b58, op 0x19, op 0x3d, RET
```

Referrer census: `0x08066781` has exactly **ONE** u32 referrer — `0x08066029` (the CALL in the shared fragment). **The shared fragment is the ONLY entry to var125=1.** [verified]

**Once CALL `0x08066781` executes, var125=1 is set unconditionally** — there is no gate between the CALL and the SETVAR at `0x08066798` (only an OP35, two SETVARs var18=19 and var416=3 precede it). var416=3 is set just before var125=1. [verified]

The TEXT at `0x08476b58` is Panda's thank-you cutscene (decoded): *"Pwah! Thank you."* [remainder of the quote trimmed] This is the var125=1 cutscene (Panda, the bridge builder). [verified]

The var125=2 fragment `0x08066980`: SETWORDVAR var36=56, var37=144, CALL `0x084aca30`, CALL `0x084ad16f`, op 0x10, op 0x2, CALL `0x084a9fcc`, **SETVAR var125=2 @0x080669a2**, RELOAD 20. (Reached after the var125=1 cutscene's RET — the fragment at `0x08066980` follows the cutscene.) [verified]

### 3.2 The op 0x3c gate on SEL-6 / SEL-10 — NEW FINDING (corrects "ungated")

SEL-6 handler `0x08065fce` raw bytes (10): `3c 10 c0 20 69 08 32 60 06 08`
SEL-10 handler `0x08065fdd` raw bytes (10): `3c 10 c0 20 69 08 66 60 06 08`

op 0x3c is a **10-byte conditional branch** (events.py: length 10, BRANCH_TARGET[0x3c]=6 → target u32 at +6, fall-through to +10). Operands +1..+5 are identical for SEL-6 and SEL-10 (`10 c0 20 69 08`); only the branch target differs.

- SEL-6: op 0x3c target = `0x08066032`. Fall-through → JMP `0x08065fec` (shared fragment → var125=1).
- SEL-10: op 0x3c target = `0x08066066`. Fall-through → JMP `0x08065fec` (shared fragment → var125=1).

Branch targets (decoded):
- `0x08066032`: NATIVE `0x08049859`; op 0x23 / op 0x22 ×3; JMP main loop `0x08065c6a`. **No var125 change.**
- `0x08066066`: NATIVE `0x08049859`; op 0x23 / op 0x22 ×3; JMP main loop `0x08065c6a`. **No var125 change.**

So op 0x3c's condition determines the outcome for SEL-6/SEL-10:
- **Condition met → branch to `0x08066032`/`0x08066066` → main loop, var125 stays 0.**
- **Condition NOT met → fall through → shared fragment → CALL `0x08066781` → var125=1.**

**The prior trace's "SEL-6/SEL-10 are ungated" is therefore INCOMPLETE — they are gated by op 0x3c, whose exact condition is unknown.** [verified that op 0x3c is a conditional branch with these two outcomes; the condition itself is an open item]

**What op 0x3c's condition is (best evidence):** op 0x3c is a known open item in prior traces (boo533_var164_trace lists "Op 0x3c exact semantics" as unknown; described as a "wait loop" / "anim-branch"). The self-loop instance in the lesson sub at `0x080669c4` (raw `3c 10 a5 94 68 08 c3 69 06 08`, target `0x080669c3` = the OP05 just before it) is a spin-wait: OP05 → op 0x3c → (branch back to OP05 while condition unmet; fall through when met). This establishes op 0x3c as a **"wait/branch on an entity/animation condition"** op. The operands' first byte is `0x10` (=16, plausibly entity 16) and bytes +2..+5 are a ROM pointer (`0x086920c0` for SEL-6/10; `0x086894a5` for the lesson sub) — plausibly a pointer to animation/position data for that entity. **Hypothesis [medium]: op 0x3c branches when entity 16 is in a particular animation/state (the pointer identifies which).** The exact predicate is NOT decoded. A Ghidra decompile of the op 0x3c handler was not completed in this trace (the op dispatch table was not located).

**Practical consequence:** SEL-6/SEL-10 may or may not reach var125=1 depending on entity 16's state at the moment of the trigger. The live probe must read var125 AFTER the trigger and be prepared for a bail (pc returns to main loop `0x08065c6a` with var125 still 0). [high — the two outcomes are verified; which one fires live is unknown]

### 3.3 SEL-7 (Panda talk) at var125==0 does NOT set var125=1 [verified]

SEL-7 handler `0x08065f87`: SETVAR var18=16; BR var125==2 → `0x08065f9e`; op 0x22 (predicate: FLAG165 OR FLAG166 OR FLAG167 OR FLAG168 — boards/strap); if predicate ACCEPTS → clear fragment `0x08065fc4`; else fall through → MENU `0x08065fa3` (4 items [1,2,3,4]) → item 1 Hamha → `0x080660f6` → CALL lesson sub `0x080669a8` (`@0x08066113`, sole caller).

Lesson sub `0x080669a8` at var125==0:
```
CALL 0x084b3fe5; BR var125>=8 -> 0x08066afb (not taken);
TEXT 0x0846c695; op 0x10; OP05; op 0x3c (self-loop wait);
BR var125==7 -> 0x08066a74 (not taken);
NATIVE 0x08020769 [type=0, var#=125, value=2, target=0x08066a0d];
  -- if var125 != 2, jump to 0x08066a0d (skips the SETVAR var125=3);
  -- if var125 == 2, fall through to TEXTs then SETVAR var125=3 @0x08066a08 ("not ready")
BRFLAG flag118 sense=0 -> 0x080669f9; TEXT 0x08476c25; JMP 0x080669ff
```

**At var125==0: the NATIVE (var125!=2) jumps past the SETVAR var125=3, so var125 is NOT changed.** Talking to Panda at var125==0 shows dialogue only. The var125=1 entry does NOT come from SEL-7. [verified]

### 3.4 The var416=1 / var416=2 fragments are orphaned [verified]

- `0x080664c8`: SETVAR var416=1, JMP `0x08066506`. **Zero u32 referrers.**
- `0x08066502`: SETVAR var416=2, op 0x3d, RET. **Zero u32 referrers.**
- `0x08061269`: SETVAR var416=2 (in a fragment touching FLAG252/var110). Room attribution not done.

These are the only in-2.14 var416=1/var416=2 writers, and none has a reachable caller by u32 scan (they may be reached via relative branch or a SWITCH table entry). **How var416 becomes 2 during a visit is unknown.** This is the blocker for the SEL-9 route. [verified for the zero-referrer counts]

---

## 4. Tile-SEL map for 2.14

### 4.1 2.14 has NO op 0x07 attr blob of its own [verified]

Per `attr_npc_pinning_2026-11-09.md`, rooms without an op 0x07 blob in their entry DFS get SEL tiles via OP35 patches and/or inherit a previous room's map (2/6, 2/14 are in this class). 2.14's tile SELs come from **OP35 patches** (below) and/or the inherited map. A raw-byte search for the live RAM map values (0xf8c0 ×3, 0xf040 ×5, 0xf000 ×4) found NO hits in the ROM — the ROM blobs are LZ77-compressed, so direct value search does not work. [verified]

### 4.2 OP35 format [verified]

OP35 = 15-byte BLOBWRITE: op (`0x35`), src u32 @+1 (LZ77 ROM blob), dst u32 @+5, p1 u16 @+9 (patch width in bytes), p2 u16 @+11 (height in rows), p3 u16 @+13 (dst row stride in bytes, 96 = 48 u16 × 2). Both 2.14 patches: dst=`0x0201e2d0` (map base), p1=96, p2=40, p3=96. Both decompress (via `g10_common.lz77`) to 4608 bytes = 2304 u16 = a 48×48 map.

Tile encoding (from live map dumps + prior traces): bit 15 (`0x8000`) = face/front SEL, bit 10 (`0x0400`) = feet SEL, SEL number = tile & `0x3f`. E.g. `0x0406` = feet SEL-6, `0x0409` = feet SEL-9, `0x040a` = feet SEL-10, `0xf8c0` = face SEL-3, `0xf840` = face SEL-1.

### 4.3 Patch A — the "pre-cutscene" map, OP35 @`0x080666f2` (src `0x082aea40`)

This OP35 is the last op of the Spat bridge cutscene fragment (`0x080665a8`–`0x08066701`, TEXTs `0x08476937`/`0x08476977`/`0x084769cc`/`0x084769e4`/`0x08476a14` — Spat: *"Bwaaargh! I am not nice!! … Spat fell off the bridge! … this costume has wings! … BwaaaAAA… Now I'm super-mega unhappy!!"*). The fragment also does SETWORDVAR var55=32, var228=16, var232=3, var231=3, NATIVE `0x0801183d`, OP05, NATIVE `0x08018859`, op 0x3b, op 0x44, SETWORDVAR var44=597, op 0x10, OP35, RET.

**Decompressed layout (48×48, row-major, (col,row)):**

| Tile | Meaning | Count | Cells |
|------|---------|-------|-------|
| `0xf000` | wall | 56 | (walls — see note) |
| `0x0406` | **feet SEL-6** | **52** | row 11 cols 15–17; row 12 cols 15–17; row 13 cols 18–22; row 14 cols 15–22; row 15 cols 15–17; row 16 cols 15–22; row 17 cols 15–22; row 18 cols 15–22; row 19 cols 15–17; row 20 cols 15–17 |
| `0x0008` | (floor) | 15 | — |
| `0x0409` | **feet SEL-9** | **10** | **col 14, rows 11–20 (vertical strip)** |
| `0x040a` | **feet SEL-10** | **8** | row 13 cols 15–17; row 15 cols 18–22 |
| `0xf840` | face SEL-1 | 3 | row 22 cols 8–10 |

[verified by decompression + cell census]

**Key facts:**
- The SEL-6 feet block (cols 15–22, rows 11–20) is a large region overlapping the NPC area around (16,17). The NPC collision rect blocks standing on some of these cells (notably (16,15) is inside it; the game pushes Hamtaro back to (16,20)).
- The SEL-9 feet strip is **col 14, rows 11–20** — a vertical strip immediately WEST of the SEL-6 block. **(20,19) and (20,20) are NOT SEL-9 feet cells** (col 20 ≠ 14; rows 19–20 cols are 15–17 = SEL-6 only). This is consistent with §5: the probe's (20,19)/(20,20) "SEL-9" trigger was the generic menu, not SEL-9.
- The SEL-10 feet cells (row 13 cols 15–17; row 15 cols 18–22) are SUBSETS of the SEL-6 block's rows — they overlap the SEL-6 region. (If both a SEL-6 and a SEL-10 tile cover the same cell, the decompressed map holds only one value per cell; the census shows distinct cells: SEL-6 and SEL-10 cells are disjoint within the block — SEL-10 occupies row 13 cols 15–17 and row 15 cols 18–22, while SEL-6 occupies the other cells in those rows/cols. The exact per-cell assignment is as listed.)

### 4.4 Patch B — the "cutscene/post" map, OP35 @`0x08066781` (src `0x082ae5c0`)

This OP35 is the first op of the var125=1 fragment (`0x08066781`, §3.1). **Decompressed layout:**

| Tile | Meaning | Count | Cells |
|------|---------|-------|-------|
| `0xf000` | wall | 54 | — |
| `0x0008` | (floor) | 15 | — |
| `0xf040` | (face) | 5 | — |
| `0xf8c0` | **face SEL-3** | **3** | **row 23, cols 8–10** |
| `0xf0c0` | (face) | 1 | — |

**ZERO feet tiles (no bit-10 cells).** The cutscene map removes all SEL-6/9/10 feet triggers. The `0xf8c0` face SEL-3 strip at row 23 cols 8–10 matches the live map dump's `0xf8c0` strip at (8–10,23). [verified by decompression + cell census]

### 4.5 Which patch is active at var125=0? — THE OPEN QUESTION

**Evidence the live RAM map at var125=0 does NOT contain the SEL-6/9/10 feet tiles:**
- The live 2.14 map dump (driver run, Nov-10 lineage, var125=0) listed: `0x0008` (15 cells, cols 7–11 rows 14–16), `0xecc3` row 46, `0xe403` row 47 (south edge), `0xf000` walls (342), `0xf040` (18–22,12), `0xf0c0` (23,12), `0xf8c0` strip (8–10,23) = tile-B SEL-3. **NO `0x0406` / `0x0409` / `0x040a` tiles were listed.**
- The live map's `0xf8c0`/`0xf040`/`0xf0c0` signature matches Patch B's tiles, and its `0x0008` count (15) matches BOTH patches. The live map has far more `0xf000` walls (342) than either patch (54–56) and south-edge tiles (`0xecc3`/`0xe403`) in neither patch — so the RAM map is the **inherited base map + patches**, not a patch alone.
- Patch A's OP35 (`0x080666f2`) sits in the Spat cutscene fragment, which has **no u32 referrer** found for its fragment start (`0x080665a8`/`0x080665e0`/`0x08066600` and nearby starts all zero referrers). Its caller/trigger is unresolved — it is likely reached via a SWITCH entry or a relative branch, or as a fall-through from an earlier fragment in the same cutscene chain.

**Interpretation [high]:** Patch A (SEL-6/9/10 map) is installed by the Spat cutscene fragment, which has NOT run in the probe lineage (the probe entered 2.14 and reached free roam without the Spat cutscene playing). Therefore the SEL-6/9/10 feet tiles are **probably NOT present in the live 2.14 map at var125=0**, and stepping on their nominal cells will NOT dispatch SEL-6/9/10. **This must be verified live by a fresh RAM map dump before any tile probe** (the earlier dump could be incomplete — see §6 stage 0).

**Additional caveat [high]:** OP41 (the VAR96 selector) reads the **ROM base attr blob, NOT the RAM map with OP35 patches** (proven in the Fun Land return work). Feet-SEL tiles that exist only via OP35 **never set VAR96**. So even if Patch A IS installed, the SEL-6/9/10 feet tiles may not dispatch via the OP41/VAR96 path — they would need the tile-B / front-sampler path (which reads the RAM map) or another dispatch mechanism. Whether OP35-installed feet tiles dispatch live is **unproven** and must be tested by standing on a cell and watching pc/VAR96. [medium — the OP41/OP35 fact is verified; its consequence for these specific tiles is inferred]

---

## 5. Why the SEL-9 menu pick does NOT reach var125=1

Three independent reasons, any one sufficient:

1. **The menu the probe saw was not SEL-9's.** SEL-9's handler (`0x08065e23`) has **no MENU op** — it is NATIVE gate → CALLs → JMP shared fragment. The menu at pc `0x08065E4B` is the GENERIC menu at `0x08065e45` (MENU `@0x08065e4a`, pc=MENU+1), shared by SEL-1, SEL-8, and the SWITCH fall-through (`0x08065cc3`). The probe's (20,19)/(20,20) positions triggered the generic menu, not SEL-9. [verified]
2. **The generic menu's item handlers never touch var125 or var416.** All four (SWITCH targets [0x0806609a, 0x0806614b, 0x080661e2, 0x080662be]) are a bare word-pick CALL (`0x084ad5f5` / `0x084ad6a0` / `0x0805f0ec` / `0x084ae8c1`) followed by JMP main loop `0x08065c6a`. None writes var125 or var416. So all four picks (Hamha, Hif-hif, Tack-Q, Digdig) correctly returned to the main loop with var125=0. [verified]
3. **SEL-9 itself was gated shut.** var416 is reset to 0 on every 2.14 entry (§2.3), and SEL-9 requires var416==2 (§2.2). In the probe lineage var416==0, so even a genuine SEL-9 dispatch would have bailed at the NATIVE gate to the main loop with no menu and no var change. The probe never entered SEL-9. [verified]

**Correction to the probe-0 interpretation:** the (20,19)/(20,20) "SEL-9 menu" was the generic menu. Which SEL actually dispatched at (20,19)/(20,20) is unresolved — the cells are not SEL-6/9/10 feet cells in Patch A (they are SEL-6 cells at rows 19–20 cols 15–17 only; (20,19)/(20,20) are outside the SEL-6 block and outside the SEL-9 strip). Likely SEL-1/SEL-8 or a fall-through via a tile or the OP41 selector, but the exact dispatcher for (20,19)/(20,20) is **not established**. [low — unresolved]

---

## 6. Exact live probe recipe

**Precondition (all stages):** 2.14, var125=0. The Nov-10 probe lineage is suitable (var125=0, FLAG137=1 already set — the lesson itself is moot there, but the var125=1 ENTRY is still observable; var125 is the stage var, FLAG137 is the learn flag). Do NOT save (Shift+F4) during the probe — the Nov-10 lineage exists in RAM only; QS4 must stay `wild-619-mightt-learned` (md5 b9056990). Verify speed is 100% and the emulator is unpaused (pos_logger mtime advancing) before input.

### Stage 0 — VERIFY THE MAP (do this first; it determines whether stages 1–2 can work)

Dump the live RAM map (map base u32 `0x03002bec`, 48×48 u16 grid at `0x0201e2d0`) and count `0x0406` / `0x0409` / `0x040a` cells.
- **If ZERO such cells:** Patch A is not installed. **STOP — stages 1–2 cannot work by walking.** The Spat cutscene trigger must be found first (see §7, open item 1). Report the map dump and do not burn time stepping on nominal SEL cells.
- **If the cells ARE present** (Patch A installed, or the earlier dump was incomplete): proceed to stage 1. Record which cells hold `0x0406`/`0x0409`/`0x040a` and use THOSE (not the static Patch A list) as the probe targets.

### Stage 1 — SEL-6 (preferred entry; ungated except op 0x3c)

SEL-6 is preferred over SEL-9 (var416-gated shut) and SEL-10 (same op 0x3c gate, smaller tile set). Pick a SEL-6 feet cell **reachable and outside the NPC collision rect**. From Patch A, good candidates (verify against the live map dump in stage 0):
- **(15,11)** — row 11, col 15 (top-left corner of the SEL-6 block; far from the NPC at (16,17)).
- **(22,14)** — row 14, col 22 (right edge of the SEL-6 block).
- **(15,20)** — row 20, col 15 (bottom-left corner; note (16,20) is where the game pushes Hamtaro after the (16,18) talk, so the bottom row is reachable).

**Procedure (feet tiles are AUTO — no X-press should be needed, but confirm by the pc):**
1. One-shot setpos to the target cell (e.g. (15,11)). Use a NEW one-shot filename per run. Verify pos_logger shows the cell.
2. Pin OFF. If the cell is a feet AUTO tile, the SEL should dispatch on standing. Watch pc and VAR96.
   - If pc goes to the SEL-6 handler region (`0x08065fce`) or the shared fragment (`0x08065fec`) / CALL `0x08066781` (`0x08066781`): the trigger fired. Continue to stage 2.
   - If nothing happens (pc stays at main loop `0x08065c6a`, VAR96 stays 0): the OP35 feet tile does not dispatch via the live sampler (see §4.5 caveat). Try a single X-press (2s hold) while standing on the cell — if the tile is actually a front/face trigger, X may dispatch it. If still nothing, the patch is not installed or not dispatchable; STOP and report.
3. **Expected verification reads (if the trigger fires):** pc enters `0x08066781` (OP35) then `0x08066798` (SETVAR var125=1). Read var125 (RAM `0x02003A0D`): expect **var125=1** after the OP35/SETVARs execute, then the Panda cutscene TEXT (`0x08476b58`) plays, then var125=2 + RELOAD 20 (fragment `0x08066980`). Also expect var416=3 (set just before var125=1) then var416=4 (later in the fragment). **Read var125 only AFTER the cutscene TEXT has advanced / pc has returned toward the main loop** — a mid-cutscene read may show a stale value.
4. **If op 0x3c bails:** pc goes to `0x08066032` (NATIVE `0x08049859` + ops) then JMP main loop `0x08065c6a`, var125 stays 0. This is the op 0x3c condition firing (§3.2). If this happens consistently, the SEL-6 route is blocked by entity-16's state; try SEL-10 (stage 2) and report the bail pc.

**Do NOT use (16,15)** — it is inside the NPC collision rect (game pushes Hamtaro back to (16,20)). Do NOT use (20,19)/(20,20) — they are not SEL-6/9/10 feet cells and previously produced only the generic menu.

### Stage 2 — SEL-10 (fallback; same op 0x3c gate, different tiles)

If SEL-6 bails via op 0x3c or its cells are unreachable, try a SEL-10 feet cell from Patch A (verify against the live map dump first):
- **(16,13)** — row 13, col 16 (SEL-10 cell; near the NPC, may be collision-blocked — verify by pos).
- **(20,15)** — row 15, col 20 (SEL-10 cell; right side of the block).

Same procedure as stage 1. Expected: pc → `0x08065fdd` (SEL-10 handler) → op 0x3c → (fall-through) → shared fragment → var125=1. If op 0x3c branches to `0x08066066` → main loop, var125 stays 0 (same bail as SEL-6).

### Stage 3 — SEL-9 (NOT recommended as a first entry; gated)

SEL-9 requires var416==2, which is 0 on entry and has no known in-visit setter (the var416=2 fragments `0x08066502` and `0x08061269` are orphaned — §3.4). **Do not attempt SEL-9 until a var416=2 setter is found.** If one is found, the SEL-9 feet strip is col 14, rows 11–20 (e.g. pin (14,15)); the handler is `0x08065e23`, and a successful trigger goes NATIVE (var416==2, fall through) → CALLs → JMP shared fragment → var125=1. No menu is involved.

### What NOT to do
- Do not re-talk to Panda (SEL-7) at var125==0 expecting var125=1 — §3.3 proves it does not set var125. (It is still useful to confirm the dialogue, but it is not the entry.)
- Do not re-pick items in the generic menu (SEL-1/SEL-8/fall-through) expecting var125 to move — §5 proves none of the item handlers touches var125.
- Do not re-probe (16,18)/(20,17)/(20,19)/(20,20) — all proven var125=0 (probe 0, 2026-11-11 ~19:05 EST).

---

## 7. What is still unknown

1. **What triggers the Spat cutscene fragment (`0x080665a8`–`0x08066701`) that installs Patch A (the SEL-6/9/10 map)?** No u32 referrer to its fragment start was found. It may be reached via a SWITCH entry, a relative branch, or as a fall-through from an earlier fragment. Until its trigger is found, it is not established that Patch A is ever installed in a normal 2.14 visit at var125=0. This is the **single biggest blocker** for the tile probe. [open]
2. **Is Patch A installed in the live 2.14 map at var125=0?** The earlier live map dump listed no `0x0406`/`0x0409`/`0x040a` cells, suggesting no — but the dump may have been incomplete. Needs a fresh live map dump (probe §6 stage 0). [open — live verification required]
3. **Do OP35-installed feet tiles dispatch live?** OP41 reads the ROM base blob, not OP35 patches, so OP35 feet tiles never set VAR96. Whether the tile-B/front sampler (which reads the RAM map) dispatches them is unproven for these tiles. Needs a live stand-on-cell test. [open — live verification required]
4. **What is op 0x3c's exact condition?** It is a conditional branch (10 bytes, target at +6) that gates SEL-6/SEL-10 (and appears as a wait-loop in the lesson sub). The operand pointer (`0x086920c0` for SEL-6/10) and first byte (`0x10` = 16, plausibly entity 16) suggest an entity-animation/state check, but the handler was not decompiled. A Ghidra decompile of the op 0x3c handler (find the script-op dispatch table) would resolve it. [open — static]
5. **What sets var416=2 during a visit (the SEL-9 enabler)?** The var416=2 fragments (`0x08066502`, `0x08061269`) are orphaned (zero u32 referrers). Their trigger and room attribution are unknown. [open — static]
6. **Which SEL dispatched at (20,19)/(20,20) in probe 0?** The cells are not SEL-6/9/10 feet cells in Patch A. Likely SEL-1/SEL-8 or a fall-through, but the exact dispatcher is not established. [open — low priority]
7. **Which room does the `0x08061269` (var416=2) fragment belong to?** It touches FLAG252/var110; room attribution not done. [open — low priority]

---

## Appendix — key addresses and raw bytes

| Item | Address | Bytes / value |
|------|---------|---------------|
| SEL-9 NATIVE (JNE) | `0x08065e23` | `1c 69 07 02 08 00 a0 01 02 00 6a 5c 06 08` (type=0, var#=416, value=2, target=`0x08065c6a`) |
| SEL-6 op 0x3c | `0x08065fce` | `3c 10 c0 20 69 08 32 60 06 08` (target `0x08066032`) |
| SEL-10 op 0x3c | `0x08065fdd` | `3c 10 c0 20 69 08 66 60 06 08` (target `0x08066066`) |
| Shared fragment | `0x08065fec` | CALL `0x08066781` at `0x08066028` (sole referrer to `0x08066781`) |
| var125=1 | `0x08066798` | SETVAR var125=1 (in fragment `0x08066781`) |
| var125=2 | `0x080669a2` | SETVAR var125=2 (fragment `0x08066980`, + RELOAD 20) |
| Patch A OP35 | `0x080666f2` | src `0x082aea40`, dst `0x0201e2d0`, 96×40, stride 96 |
| Patch B OP35 | `0x08066781` | src `0x082ae5c0`, dst `0x0201e2d0`, 96×40, stride 96 |
| Lesson-sub NATIVE (JNE var125==2) | `0x080669d8` | `1c 69 07 02 08 00 7d 00 02 00 0d 6a 06 08` (type=0, var#=125, value=2, target `0x08066a0d`) |
| Lesson-sub op 0x3c (self-loop) | `0x080669c4` | `3c 10 a5 94 68 08 c3 69 06 08` (target `0x080669c3`) |
| var125 RAM | `0x02003A0D` | byte var (base `0x02003990` + 125) |
| var416 RAM | `0x02003B30` | byte var (base `0x02003990` + 416) |
| 2.14 map base | `0x0201e2d0` | 48×48 u16 |
| NATIVE 0x08020769 | `0x08020769` | `Event_NativeJumpIfVarNotEqual`; literals `0x02003990` @`0x08020798`, `0x0201d0b0` @`0x080207b4`, `0x03002c50` @`0x080207cc` |
| Panda cutscene TEXT | `0x08476b58` | "Pwah! Thank you." [trimmed] |
| Spat cutscene TEXTs | `0x08476937`/`0x08476977`/`0x084769cc`/`0x084769e4`/`0x08476a14` | "Spat fell off the bridge! … this costume has wings! … super-mega unhappy!!" |

**Files referenced:** `hamtast_sel6910_trace_2026-11-11.md` (prior trace), `hamtast_lever_retrace_2026-11-11.md` (natural route + var125 census), `flag423_619cutscene_2026-11-07.md` §2.1 (Capstone JNE disassembly), Ghidra decompile `/tmp/var125_ghidra.txt` (0x08020769, 0x0801183d, 0x08018859).
