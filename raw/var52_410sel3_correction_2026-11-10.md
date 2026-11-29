# 4/10 SEL=3 (→4/13) correction — static re-check, 2026-11-10

## Verdict (up front)

**The trace's coordinates and gates are CORRECT — no correction to them is needed.
The live failure is NOT explained by a wrong tile or a missed gate in the handler.**

- Blob B (active at var145=2) has 0x0403 at **cols 18–22, rows 1–3**; pin (20,3) is on a
  0x0403 tile. Confirmed by re-dump.
- The SEL=3 handler (0x08092498 → 0x080924b2) has exactly two gates — **var52≠4 and
  var145≥2** — and at var52=5, var145=2 both pass, so the handler reaches
  **RELOAD 13 @0x080924d3**. **var52=5 (post-quest) OPENS the exit; it does not close it.**
- The tile SWITCH (n=9 @0x080921bd) routes SEL=3 to 0x08092498 with no var429 / mode-byte
  condition in the dispatch path.

**The live failure is in the input/SEL layer, not in the tile or the handler.**
The key finding of this re-check is the FLAG12 mechanism (see §4): FLAG12 is **not a
persistent flag**. It is **recomputed from held keys AND an input mask at the start of
every SEL entry**, which (a) makes the flag-holder Lua method incapable of firing a
gated exit, and (b) leaves two live hypotheses — mask bit 6 clear in this state, or
SEL≠3 at the probed cells. The exact live diagnostic to discriminate them is in §6.
Do not repeat blind pin + I-hold grid probes; they cannot distinguish the two causes.

Static only. No emulator, ROM, repo, or savestate touched. Probes
`v410sel3_a.py`–`v410sel3_p.py` (+ `*_out.txt`) in `~/workspace/hamtaro/`.

---

## 1. Attr blobs re-dumped — coordinates CONFIRMED

Convention validated against the 4/9 control (row-major, width 48): cell index
`idx = row*48 + col`.

| blob | address | active when | 0x0403 cells (idx) | (col, row) |
|---|---|---|---|---|
| A | 0x0833d26c | var145 < 2 | 162–166 | **cols 18–22, row 3** |
| B | 0x0833d4b8 | var145 ≥ 2 | 66–70, 114–118, 162–166 | **cols 18–22, rows 1–3** |

- Blob selection (setup @0x08092e39): `BR var145>=2 → 0x08092ea8` (op 0x07 loads blob B,
  0x0833d4b8); var145<2 falls through to 0x08092e9f (op 0x07 loads blob A, 0x0833d26c).
  **At var145=2, blob B is active.** Pin (20,3) is on a 0x0403 tile in the active blob.
- No other SEL-like u16 values (0x0400–0x040f / 0xf800–0xffff) appear in either blob.
  The only u32 references to the blob addresses in the ROM are at 0x08092ea0 (blob A)
  and 0x08092ea9 (blob B).
- 0x0401 (SEL=1) and 0x0402 (SEL=2) in blob B, re-confirmed: **0x0401 = col 37,
  rows 7–26** (idx 373–1285); **0x0402 = col 2, rows 7–26** (idx 338–1250), identical
  in both blobs. **The blob's col-37 claim for SEL=1 is correct.** The live fire at
  pin (35,8) is explained by the probe method: the pin was turned OFF before the L
  hold, so Hamtaro drifted/stepped east ~2 cells onto col 37 during the 2s hold.
  (SEL=2 fired with the pin ON at (2,15) + J hold, i.e. no drift, on col 2 exactly.)
  No blob correction is needed for SEL=1 either.

## 2. SEL=3 handler decoded — gates: var52≠4, var145≥2 ONLY

Entry @0x08092498 (linear decode):

```
0x08092498  NATIVE 0x08049859            ; recompute flag word from held keys AND mask
0x0809249d  BRFLAG flag6 sense=1 -> 0x0809228c   ; A pressed -> 4-item word menu
0x080924a5  BRFLAG flag12 sense=1 -> 0x080924b2  ; held-Up -> exit handler
0x080924ad  JMP 0x0809218e                ; else back to main loop
```

Handler @0x080924b2:

```
0x080924b2  BR var52==4 -> 0x080924f2    ; TEXT (blocked while var52==4)
0x080924bc  BR var145<2 -> 0x080924d5    ; TEXT (blocked while var145<2)
0x080924c6  CALL 0x084aba08
0x080924cb  op 0x2
0x080924cc  CALL 0x084a9fcc
0x080924d1  JMP 0x080924d3
0x080924d3  RELOAD 13                     ; -> 4/13
```

- **Every gate listed:** FLAG6 (A → menu, not a gate on the exit), FLAG12 (held-Up →
  handler), var52==4 (TEXT divert), var145<2 (TEXT divert). **No other var, flag,
  or mode-byte check exists in the entry or the handler.** No FLAG1, no var429,
  no var146, no additional flag.
- **var52=5 verified from the code:** `BR var52==4` falls through at var52=5;
  `BR var145<2` falls through at var145=2; execution reaches RELOAD 13 @0x080924d3.
  The quest trace's claim that the exit works at var52=5 is correct. (The trace's
  earlier phrasing described the *blocking* conditions — var52==4 or var145<2 —
  which is why it read as if var52==4 gated the exit; it is the opposite.)
- SEL=1 and SEL=2 entries are structurally identical (NATIVE; flag6→menu;
  flag10/flag11→RELOAD handler), so the mechanism is uniform across the three exits.

## 3. Tile SWITCH dispatch — SEL=3 routes to 0x08092498, no state condition

4/10 main loop @0x0809218e:

```
0x0809218e  OP05
0x0809218f  PLAYERLOOP
0x08092190  OP41  selector -> VAR96
0x0809219f  BR var96==0 -> 0x080921bd   ; tile SWITCH
0x080921bd  SWITCH n=9  targets=[SEL1 0x080923fe, SEL2 0x08092446, SEL3 0x08092498,
                                 SEL4 0x080922b3, SEL5 0x080922da, SEL6 0x08092305,
                                 SEL7 0x0809235d, SEL8 0x08092384, SEL9 0x080923cf]
```

- The SWITCH handler (op 0x1d, native 0x080029fc) reads the switch variable, and if it
  is 0 falls through past the table (to the JMP at 0x080921e3 → the word-menu code at
  0x0809228c); if non-zero it jumps to table[SEL−1]. **SEL=3 → 0x08092498.**
- There is no var52 / var145 / var429 / mode-byte condition in the dispatch path
  itself. The SWITCH dispatches purely on SEL. If SEL=3 is set and FLAG12 is set on
  entry, the exit fires. The blockers can only be (a) SEL≠3, or (b) FLAG12=0 on entry.

## 4. KEY FINDING — FLAG12 mechanism: NATIVE recompute clobbers flag holders

### The NATIVE

Every SEL entry (SEL=1/2/3) begins with **NATIVE 0x08049859** (code at even
0x08049858, Thumb). Disassembly:

```
push {lr}
r0 = u16 @ 0x03001f54                    ; the input MASK
r1 = 0
r0 = helper_0x08009754(r0, 0)            ; r1=0 selects HELD keys
r0 = (u16)result
strh r0 -> wordvar0 (0x0201d0b0)
r3 = 0x03002170                          ; flag word
r0 = result << 6
r2 = u16 @ flag word
r1 = r2 & 0x3f                           ; preserve low 6 bits
r0 |= r1
strh r0 -> flag word                     ; overwrite flag word
return 0
```

Helper 0x08009754(mask, sel) loads the u16 from the input struct at
0x03000820 + sel*2 (sel 0 = held @+0, 1 = pressed edge @+2, 2 = repeat @+4,
3 = @+6), ANDs it with the mask (u16 @ 0x03001f54), and returns it. The native
family is 0x08049858 (r1=0, held), 0x0804988c (r1=1, pressed), 0x080498c0
(r1=2, repeat), ~0x080498f4 (r1=3). The SEL entries call the **held** variant.

### Bit mapping (result bit → flag word bit)

| held-key bit | key | → flag word bit | flag |
|---|---|---|---|
| 0 | A | 6 | FLAG6 |
| 4 | Right | 10 | FLAG10 (east) |
| 5 | Left | 11 | FLAG11 (west) |
| 6 | Up | 12 | **FLAG12 (north)** |
| 7 | Down | 13 | FLAG13 (south) |

So **FLAG12 = (held Up key) AND (mask bit 6)**, where mask = u16 @ 0x03001f54.
The NATIVE runs at the START of every SEL entry, BEFORE the BRFLAG checks, and
**recomputes the whole flag word from held keys AND mask on every dispatch**.

### Consequences (all new)

1. **The flag-holder method is invalid for gated exits.** A Lua
   `event.onframestart` write to 0x03002171 (`|= 0x10`) is overwritten by the
   NATIVE the moment the SEL entry dispatches. The holder can only ever show the
   byte set when read *outside* an entry dispatch (e.g. the 4/11 read of 0x18
   while the game was parked in a cutscene). **Do not rely on flag holders for
   gated exits.** The 4/10 FLAG12-holder test (pin (20,3), holder on, no key held)
   was methodologically incapable of firing the exit: with no key held, the
   NATIVE recomputed FLAG12 = 0 regardless of the holder.
2. **The only way to set FLAG12 is to hold I (Up) AND have mask bit 6 set.**
   The I hold is the correct method — it worked in 4/11 (SEL=2 fired with pin
   (23,3) + I hold). The fact that the identical method fails in 4/10 means
   either mask bit 6 is clear in the 4/10 state, or SEL≠3 at the probed cells.
3. **Mask writer NOT identified (open).** The mask address 0x03001f54 appears as a
   u32 literal in only 6 ROM places: 0x08000740 (a data-table literal, not a code
   pool — the surrounding 0x08000600–0x08000740 region is data) and the native
   family's five literal pools (0x08049850/80/b4/e8/938, which READ the mask).
   **No reference to 0x03001f54 exists in the 4/10 or 4/11 room scripts** (DFS of
   the 4/10 main loop, 4/10 setup, and 4/11 entry: 0 hits). So the mask is NOT
   written by the room scripts — it is either a fixed/boot value or written by
   native engine code I could not identify. **Its bit-6 value in 4/10 at
   var52=5/var145=2 could not be determined statically.** This is the one
   remaining static gap; it needs the live read in §6.
4. **Facing does not block FLAG12.** The 4/11 SEL=2 fire happened with the pin
   forcing dir=1 (north) while holding I (north). Holding north while facing
   north works. The earlier "facing-north blocks FLAG12" hypothesis is refuted.

## 5. pc 0x08092293 is the MENU op, not the main loop — reinterprets the X-press test

- The word-menu code is at 0x0809228c: `OP45; MENU count=4 items=[1,2,3,4] @0x08092292;
  SWITCH n=4 @0x0809229c`. The MENU op is at **0x08092292**, so pc **0x08092293 =
  MENU op + 1**. The parent's "main loop alternation 0x08092190/0x08092293" in 4/10
  is the VM passing through the MENU op every frame (the tile SWITCH falls through
  to the menu code whenever SEL=0 — see §3), not a two-address main loop.
- The MENU handler (op 0x24, native 0x08002e10) builds the menu (calls the menu
  builder 0x080084dc) and returns; it does not park at op+1 waiting for input the
  way a TEXT op does. So pc 0x08092293 does **not** prove a menu is open, and the
  X-press at (20,3) leaving pc at 0x08092293 is **ambiguous**: it is consistent
  both with "SEL=3 was set and the menu opened (FLAG6 branch)" and with "SEL=0
  and the VM merely passed through the MENU op". **Do not use pc 0x08092293 as
  evidence for or against SEL=3.** Judge the X-press by whether a menu is visible
  on screen / the menu mode u16 @0x03001f84 reads 2 (input wait).

## 6. Why the live failure is unexplained — and the exact live diagnostic

Statically, the exit should fire at pin (20,3) + I hold. The live failure leaves
exactly two candidate causes, and they need one live read to discriminate:

| hypothesis | what it means | discriminating read (while pinned at (20,3), holding I) |
|---|---|---|
| **(A) mask bit 6 clear** | FLAG12 can never be set in this state, however long I is held | u16 @ 0x03001f54 bit 6 (0x40) = 0, and/or flag byte 0x03002171 bit 4 (0x10) = 0 while I is held |
| **(B) SEL≠3 at the probed cells** | the tile sampler (PLAYERLOOP → 0x0800631c / OP41 @0x08003979) reads a different anchor than the pin's feet cell, so the 0x0403 tile never sets SEL=3 | SEL byte 0x03001fac ≠ 3 at (20,3) (and at the other probed cells), even while FLAG12 reads 1 |

**Diagnostic one-shot (new file, do not reuse an old name):** read, in one Lua run
while Hamtaro is pinned at (20,3) with I held for ≥2s, and write to a fresh output
file:
- u16 @ **0x03001f54** (mask) — bit 6 (0x40) is the FLAG12 enable.
- u8 @ **0x03002171** (flag byte) — bit 4 (0x10) is FLAG12.
- u8 @ **0x03001fac** (SEL).
- u16 @ **0x03001f84** (menu mode; 2 = a menu is waiting for input).
- Also read the pc / subscene as usual.

Interpretation:
- **Mask bit 6 = 0** → hypothesis (A) confirmed. The 4/10 SEL=3 exit is dead in this
  state by the mask; use the 4/14 alternative (§7) or find what sets the mask.
- **Mask bit 6 = 1 and FLAG12 = 1 but SEL ≠ 3** → hypothesis (B) confirmed. The tile
  sampling anchor is off; probe a wider grid *while reading SEL live* (not by
  scene change) to find where SEL actually reads 3.
- **Mask bit 6 = 1, FLAG12 = 1, SEL = 3** → the exit should have fired; the failure
  is timing (the I hold was not overlapping a dispatch, or the emulator was paused
  — verify scene_sub mtime advancing first) or the game was not in the main loop.
  Re-try the I hold with the pin ON and scene_sub verified advancing.

Notes for the diagnostic: read SEL from a **fresh** one-shot while the pin is ON and
I is held — the SEL byte is transient (menu code overwrites it every frame), so a
stale read is meaningless. Do not use a flag holder during the diagnostic (it is
clobbered and only confuses the read).

## 7. Alternative route to 4/13 — 4/14 champions dance (RELOAD 13 @0x0809821b)

If the 4/10 route is dead by the mask, the only other RELOAD 13 (→4/13) in the game
is in 4/14. Decoded from the 4/14 main-loop DFS:

- Trigger: **ent 19 SEL=4** in 4/14 → (chain) → **Yep/No menu [7,8] @0x080980c1**
  (items@0x084aab2a, pred@0x084aab54). **Item 1 (Yep, word 7)** → 0x080980f4 →
  the dance chain. Item 2 (No, word 8) → 0x080980da → TEXT → main loop.
  (Correction to the tile trace: item 1 does NOT JMP the main loop — it enters the
  dance chain, which can reach RELOAD 13.)
- Dance chain (from 0x080980f4): SETVAR var384=4; NATIVEs; `BR var96>=1 → 0x0809813d`;
  then a var141 stage ladder:
  - var141<3 → SETVAR var141=2, TEXT, SETWORDVAR var6=1, `BR wordvar9>=1 → 0x080981cd`
  - var141<5 → SETVAR var141=4, TEXT, SETWORDVAR var6=3, `BR wordvar9>=3 → 0x080981cd`
  - var141<7 → SETVAR var141=6, TEXT, SETWORDVAR var6=5, `BR wordvar9>=5 → 0x080981cd`
  - else (wordvar9 < threshold) → JMP 0x0809821d (TEXT → main loop, no exit).
- Shared block @0x080981cd: NATIVE 0x0804ae89; TEXTs 0x0848f418/0x0848f430;
  CALL 0x084a9fcc; **FLAG685=1 @0x08098213; FLAG1=0 @0x08098217;
  RELOAD 13 @0x0809821b → 4/13.**
- **This is a multi-stage dance, not a one-shot exit.** Each successful Yep advances
  var141 by 2 (2 → 4 → 6) and the RELOAD fires only when wordvar9 ≥ the stage
  threshold (1 / 3 / 5). wordvar9 is a wordvar (u16 array @0x0201d0b0, index 9);
  its exact semantic (dance count / word count) was not decoded here. The exact
  ent-19 trigger cell in 4/14 was not re-derived in this pass (tile trace: ent 19
  at (21,5) when var41<4). **Use this route only if the §6 diagnostic confirms the
  4/10 mask is clear; expect repeated Yep picks and read var141 + wordvar9 live
  between attempts.**

## 8. Exact live instruction for 4/10→4/13

1. **First, run the §6 diagnostic** (one-shot Lua, pin (20,3) ON, I held ≥2s):
   read mask 0x03001f54, flag byte 0x03002171, SEL 0x03001fac, menu mode
   0x03001f84. Do this before any further grid probing.
2. **If mask bit 6 = 1 and SEL = 3:** pin (20,3), pin ON, verify scene_sub mtime
   is advancing (emulator not paused), hold **I (Up) 3s**. The exit must fire
   (subscene 10 → 13, RELOAD 13 @0x080924d3). If it still does not, the I hold is
   not reaching the held-keys struct — check focus and that no other key is held.
3. **If mask bit 6 = 0:** the 4/10 exit is dead in this state. Do not probe further
   positions. Go 4/10 → 4/9 (SEL=1, pin (35,8) + L hold — or the pin-ON variant),
   4/9 → 4/12 (SEL=4, if it fires; else the var429 route is already satisfied),
   4/12 → 4/14, then use the §7 champions-dance route (ent 19 SEL=4 → Yep/No →
   item 1 Yep, repeated, watching var141/wordvar9) to reach 4/13.
4. **If mask bit 6 = 1 but SEL ≠ 3 at (20,3):** read SEL live while pinned at each
   cell of rows 1–6 × cols 14–28 (pin ON, no key held — SEL is set by position,
   not by the key) and find where SEL reads 3; then hold I there.
5. **Do not use the FLAG12 holder** for this exit (see §4) — it is clobbered by
   the NATIVE on every dispatch.

## 9. What changed vs the earlier traces

| claim | status |
|---|---|
| SEL=3 tile = 0x0403, cols 18–22, rows 1–3 (blob B) | **CONFIRMED** — no correction |
| SEL=1 tile = col 37, rows 7–26 | **CONFIRMED** — the (35,8) live fire is a pin-OFF drift artefact, not a blob error |
| SEL=2 tile = col 2, rows 7–26 | **CONFIRMED** |
| Handler gates = FLAG12 + var52≠4 + var145≥2 | **CONFIRMED** — no additional gate; var52=5 opens the exit |
| Tile SWITCH routes SEL=3 → 0x08092498 | **CONFIRMED** — no state condition in dispatch |
| "FLAG12 holder can force the exit" | **REFUTED** — NATIVE 0x08049859 recomputes the flag word from (held keys AND mask) at the start of every SEL entry, clobbering holder writes |
| "pc 0x08092293 is the 4/10 main loop" | **CORRECTED** — it is the MENU op (0x08092292) executing; the VM passes through it every frame when SEL=0. Ambiguous as evidence for/against SEL=3 |
| "4/14 SEL=4 Yep/No item 1 JMPs the main loop (decoy)" | **CORRECTED** — item 1 (Yep) enters the champions-dance chain, which can reach RELOAD 13 @0x0809821b when wordvar9 ≥ the var141-stage threshold |
| "facing north blocks FLAG12" | **REFUTED** — the 4/11 SEL=2 fire held I while facing north (pin forces dir=1) |
| Mask bit 6 value in 4/10 at var52=5/var145=2 | **OPEN** — mask not written by room scripts; writer unidentified; needs the §6 live read |
| SEL-from-position sampling anchor | **OPEN** — PLAYERLOOP (→0x0800631c) / OP41 not fully decoded; needs the §6 live SEL read |

## 10. Probe index (this task)

- `v410sel3_a.py` — blob re-dump (both 4/10 blobs, exact idx/coords).
- `v410sel3_b.py` — setup/blob selection + SEL=3 entry/handler decode.
- `v410sel3_c.py` — main loop + tile SWITCH dispatch.
- `v410sel3_d.py` — pc 0x08092293 = MENU-op park (0x08092292+1).
- `v410sel3_e.py` — opcode dispatch table (op 0x05/0x1a/0x1d/0x21/0x24/0x41).
- `v410sel3_f.py` — KEYINPUT literal 0x04000130 refs (2 places).
- `v410sel3_g.py` — NATIVE 0x08049859 decode (flag recompute; helper 0x08009754).
- `v410sel3_h.py` — OP41 handler decode (even 0x08003978).
- `v410sel3_i.py` — mask-address (0x03001f54) literal refs.
- `v410sel3_j.py` — code around the 0x08000740 mask literal (data region).
- `v410sel3_k.py` — DFS of 4/10 main loop/setup and 4/11 entry; 0 hits for 1f54;
  NATIVE inventories.
- `v410sel3_l.py` — SWITCH handler (0x080029fc) and MENU handler (odd-start
  mis-decode).
- `v410sel3_m.py` — MENU handler (even 0x08002e10) and OP45 handler.
- `v410sel3_n.py` — SEL-literal (0x03001fac) refs, mask-literal refs, PLAYERLOOP
  handler (0x08002c60).
- `v410sel3_o.py` — push scan near 0x08000740; 4/14 RELOAD 13 lead-in.
- `v410sel3_p.py` — 4/14→4/13 champions-dance chain decode (var141/wordvar9,
  FLAG685/FLAG1, RELOAD 13 @0x0809821b); 4/14 tile SWITCH.

Each has a matching `v410sel3_*_out.txt` in `~/workspace/hamtaro/`.
