# Might-T Staging in Wild Woods 6/17 — Static Trace — 2026-11-11

**Question:** Is the Might-T staging (ent 26, SEL-7) reachable in Wild Woods 6/17
instead of 6/18?

**Verdict: (b) 6/17 DOES NOT stage it either.**

6/17's reclist *does* contain the ent-26 SEL-7 record (re-verified from raw bytes),
and 6/17 *is* reachable in normal play — but ent 26 is **never placed** in 6/17,
6/17 has **no SEL-7 tile**, and 6/17's SWITCH dispatches SEL-7 to a **generic
ent-31 word menu (0x080c2d98), not the staging handler (0x080c4980)**. The staging
handler is referenced exactly once in the entire ROM — by 6/18's SWITCH table.
Census-level proof: the var writes that define staging (var19=3, var198=2, var198=3)
each have exactly **one** site ROM-wide, and all three sit inside 6/18's code
(0x080c47a5, 0x080c4c73, 0x080c4c7a). No handler in 6/16 or 6/17 can write them.
Bonus finding: 6/16 has the same dead end (its reclist also holds ent 26 SEL 7;
it also never places ent 26; its SEL-7 handler is also generic). Three rooms hold
the record; none places the NPC; only 6/18 holds the handler.

**Live state at trace time:** 6/19 free roam, VAR198=0, VAR425=0, VAR19=1,
learned_count=85 (only Might-T unlearned, FLAG109=0). Checkpoint
`wild-619-hampact-2026-11-11.State` md5 e5e9ee4e.

**Method:** static only. hamtools `g11_lib.linear` decoding + whole-ROM raw-byte
scans (PLACE/RECORDS/reclist-record patterns) on the base ROM
`~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`. No emulator, no ROM
writes, no repo edits. Probes `m617_a.py`–`m617_o.py` in `~/workspace/hamtaro/`.
No injection or ROM fix is proposed in this trace (per the task).

---

## §1 6/17 entry and main-loop SWITCH

- **6/17 entry: 0x080c2c00** (scene-6 descriptor table 0x084670a0; descriptor +0x00).
  `CALL 0x080c3a4d` · `CALL 0x080c3a9c` (flag routines: FLAG234/FLAG686/var178/var40
  checks) · `OP05` · `PLAYERLOOP` (0x080c2c0b) · `OP41` → VAR96 (0x080c2c0c) ·
  `BR var96==0 → 0x080c2c39` · op `0x28` (input poll) · `SWITCH n=5` (0x080c2c23)
  · **`SWITCH n=12` @0x080c2c39** (the main dispatch).

### 6/17 SWITCH n=12 table (SEL-1..12 → handler → result)

| SEL | Handler | Result (decoded) |
|---|---|---|
| 1 | 0x080c2d1e | 4-item menu [1,2,3,4] |
| 2 | 0x080c2f68 | FLAG690=1, SETVAR var182=17, **RELOAD 19** |
| 3 | 0x080c2f51 | FLAG690=1, SETVAR var182=17, **RELOAD 16** |
| 4 | 0x080c2dc2 | 6-item menu [1,2,3,4,40,0]; item 5 → 0x080c3014 → FLAG690=1, SETVAR var182=17, **RELOAD 15** @0x080c305b |
| 5 | 0x080c2d44 | SETVAR var18=31, 4-item menu |
| 6 | 0x080c2d6e | SETVAR var18=31, 4-item menu |
| 7 | **0x080c2d98** | SETVAR var18=31, 4-item menu (§2 — NOT the staging handler) |
| 8 | 0x080c2e7f | CALL 0x080c39cb (SEL-sub-dispatch) + FLAG428 branch → CALL 0x080c359a; no RELOAD |
| 9 | 0x080c2f22 | FLAG686 toggle (op 0x51 / op 0x0b / op 0x0a) |
| 10 | 0x080c2efd | FLAG686 clear, SETVAR var201=6, CALL 0x080c3428 (cutscene) |
| 11 | 0x080c2df0 | SETVAR var18=19, 6-item menu [1,2,3,4,15,0] |
| 12 | 0x080c2e4d | SETVAR var18=16, 6-item menu [1,2,3,4,45,0] |

**6/17's exits are exactly: SEL-2 → 19, SEL-3 → 16, SEL-4 item-5 → 15.**
This confirms the wedding-chain trace's graph (6/17 → 15, 16, 19) and confirms
6/17 has **no RELOAD 18 exit**. (The raw `0d`-byte hits at 0x080c2cc7/0x080c2ce8,
0x080c351c, 0x080c3a31, 0x080c3ded/0x080c3dfc/0x080c3f05 are all false positives —
inside CALL 0x080d01c4 / CALL 0x080d0fb0 operands, op-0x3e/op-0x10 operands, and
PLACE/RECORDS operands respectively.)

## §2 6/17's SEL-7 is ent 31's generic menu, not the staging handler

**6/17 SEL-7 handler 0x080c2d98:**
```
SETVAR var18=31
CALL 0x084a9eee
MENU count=4 items=[1,2,3,4]
SWITCH n=4 targets=[0x080c2f89, 0x080c2fbd, 0x080c2fd8, 0x080c3005]
JMP 0x080c2c0a (loop)
```

| Pick | Handler | Decoded result |
|---|---|---|
| Item 1 Hamha | 0x080c2f89 | CALL 0x080be412 + CALL 0x084ad5f5 (word routine) |
| Item 2 Hif-hif | 0x080c2fbd | CALL 0x080be412 + CALL 0x084ad707 + SETVAR var194=0 |
| Item 3 Tack-Q | 0x080c2fd8 | CALL 0x080be412 + CALL 0x084ad8bc (word routine) |
| Item 4 Digdig | 0x080c3005 | CALL 0x080be412 + CALL 0x084ae8c1 (word routine) |

None of these is the staging chain. The 6/18 SEL-7 item-3 handler (0x080c4a85)
runs a ~15-page cutscene ending in `SETVAR var19=3 @0x080c4c73 + SETVAR var198=3
@0x080c4c7a`; the 6/17 item-3 handler (0x080c2fd8) is two CALLs and a JMP.
**SEL-5 (0x080c2d44) and SEL-6 (0x080c2d6e) are the same ent-31 menu** (all three
set var18=31; item handlers shared except item-2/3 variants: SEL-5 item-3 →
0x080c2ff6, CALL 0x080b203c + CALL 0x080c3fca, targets not decoded in this trace;
SEL-6 item-2 → 0x080c2fa7, SETVAR var193=0). So in 6/17, SEL-5/6/7 are three
entry points to one NPC's (ent 31's) menu — the reclist's ent-25/26 SELs (6/7)
collide with ent 31's handler, and since ent 25/26 are never placed (§3), those
records are dead.

**The staging handler exists in exactly one SWITCH, ROM-wide.** Raw-byte scan for
the u32 `0x080c4980` (staging handler) finds **1 hit: @0x080c4199** — 6/18's SWITCH
table entry (target[6]). Scan for the u32 `0x080c4708` (SEL-6 handler, var198=2
step) finds **1 hit: @0x080c4195** — 6/18's SWITCH table entry (target[5]).
No other room's SWITCH routes to either handler.

## §3 PLACE census — ent 25/26 are never placed in 6/17 (or 6/16)

Byte-level PLACE scan (op 0x0f, 14-byte struct, sanity-filtered) over the whole
6/17 code region **0x080c2c00..0x080c4100**:

| PLACE @ | ent | Tile (col,row) |
|---|---|---|
| 0x080c36cb | 41 | (14,0) |
| 0x080c37cb | 18 | (9,14) |
| 0x080c3c49 | 22 | (13,17) |
| 0x080c3c57 | 31 | (6,27) |
| 0x080c3cd8 | 16 | (18,22) |
| 0x080c3ce6, 0x080c3d18 | 19 | (14,19) ×2 |
| 0x080c3d34 | 40 | (6,0) |
| 0x080c3dde | 10 | (0,0) |
| 0x080c3dec | 13 | (0,0) |
| (several) | 9/11/12/20/27/28/29/32–39 | (0,0) hides |

**No ent 25 PLACE. No ent 26 PLACE.** The installer places exactly the reclist's
ents 16/19/22/31/40/41 (+ hides) — everything except 25/26. Cross-check: the raw
3-byte patterns `0f 19 01` (ent 25) and `0f 1a 01` (ent 26) do not occur **anywhere**
in 0x080c2360..0x080c4100 (6/16 + 6/17 code) — the nearest hits are 6/14's
(0x080c02cd ent 25, 0x080c02e3/0x080c07aa ent 26) below the range and 0x080c71f4 /
0x080ca333 above it. (The unfiltered ROM-wide counts — 153× `0f 19 01`, 112×
`0f 1a 01` — are dominated by false positives in code/data; the structured census
above is the authority, and the region-absence check is the cross-check.)

The same census over **6/16's code (0x080c2360..0x080c2c00)** finds ent 31 (6,28),
ent 30 (0,22), ent 10 (7,13), ent 13 (7,12) ×2, and (0,0) hides — **no ent 25/26
there either** (§7).

## §4 The reclist IS installed in 6/17 — the record exists, the NPC doesn't

Re-parsed from raw bytes (pointer list + 16-byte records; record = ent u16, SEL
u16, shape u16, beh u16, off s16×2, ext u16, ext2 s16):

**Reclist 0x080c40d0 — 13 pointers (12 records + terminator ent 255):**

| Slot | Record @ | ent | SEL | beh |
|---|---|---|---|---|
| 0 | 0x080c4010 | 40 | 8 | 1 |
| 1 | 0x080c4000 | 41 | 10 | 1 |
| 2–3 | 0x080c4020/0x080c4030 | 16 | 12 | 2 / 0 |
| 4–5 | 0x080c4040/0x080c4050 | 19 | 11 | 2 / 0 |
| 6–7 | 0x080c4060/0x080c4070 | 25 | 6 | 2 / 0 |
| **8–9** | **0x080c4080/0x080c4090** | **26** | **7** | **2 / 0** |
| 10–11 | 0x080c40a0/0x080c40b0 | 31 | 5 | 2 / 0 |
| 12 | 0x080c40c0 | 255 | 255 | 0 (terminator) |

Installed by **RECORDS @0x080c3dfa** (byte-verified: `20 0a 0d 00 00 01 40 01
20 01 d0 e2 01 02 d0 40 0c 08`, recl_src field @0x080c3e08 = 0x080c40d0).
The installer tail (from 0x080c3dd5): OP07 attr blob @0x083bf8d8 (9 bytes: `07` +
blob ptr + RAM base 0x0201e2d0), PLACE ent 10, PLACE ent 13, RECORDS, NATIVE
0x08020769, OP06s. This confirms the wedding-chain trace's attribution (0x080c40d0
is 6/17's, not 6/18's) and the w618 reclist decode. **The record is real and
active on 6/17 entry — but with no PLACE, ent 26 has no on-screen position for
the record's circle test to hit.** Same bug class as 6/18, one room earlier:
reclist present, NPC never placed.

## §5 No SEL-7 tile in 6/17

- **Base attr blob (OP07 @0x080c3dd5 → 0x083bf8d8), cell-aligned scan, 2304 cells,
  width 48:** front SELs found: SEL-3 ×1 at (18,1); SEL-8 ×1 at (29,44). Feet
  SELs found: SEL-0 ×2 at (26,24),(18,28); SEL-1 ×1 at (17,19); SEL-6 ×1 at
  (36,15); SEL-13 ×1 at (34,15). **No 0xf9c0 (front SEL-7), no 0x0407 (feet
  SEL-7).**
- **OP35 patches (the live SEL tiles come from OP35, not the base blob — see
  caveat):** 6 OP35 ops in 6/17's setup (patch-data ptrs 0x083bee80, 0x083bef54,
  0x083bf00c, 0x083bf68c, 0x083bf82c, 0x083bf89c). Full byte-scan of the patch
  region **0x083bee80..0x083bf8d8: no 0x0407, no 0xf9c0 anywhere.** No further
  OP35 ops exist in 6/17's code (0x35-byte scan of 0x080c2c00..0x080c3a00 finds
  only CALL-operand false positives, e.g. `1e 9a 35 0c 08` = CALL 0x080c359a).

**Caveats (labelled):** (a) The OP35 patch format is undecoded, so the patch check
is a byte-pattern scan, not a semantic decode — but a SEL-7 tile would have to
appear as a raw 0x0407/0xf9c0 u16 in the patch data, and it does not, in the
entire patch region. (b) Blob-method validation: the return trace's claim that
3/16's live dump "matched ROM blob 0x0830ce84 cell-for-cell" does **not**
reproduce here — scanning 0x0830ce84 (width 48) finds only one 0xf880 at (33,4)
and one 0xf8c0 at (36,5), not the live strips (front SEL-2 row 37 cols 16–31;
front SEL-3 row 46 all cols; rows 37/46 of the blob contain no 0xf880/0xf8c0
at all). The live SEL strips therefore come from OP35 patches applied on top of
the base blob, which is why the OP35 scan above is the decisive tile check, not
the blob scan. (c) One misaligned-byte false positive was caught and discarded:
a byte-level `07 04` match at odd offsets inside the blob is not a 0x0407 cell.
Even if a SEL-7 tile existed, it would dispatch to the generic menu (§2), not
the staging handler — the tile question is moot for staging, and is answered
here for completeness.

## §6 How 6/17 is entered, and why the route dead-ends anyway

**Entries to 6/17 (all three traced):**
- **World map → 6/17 via the var15 router.** 6/0 entry 0x080b1dac: `BR var15>=1 →
  0x080b1e1a` → `SEL=VAR15; SETVAR var15=0; SWITCH n=19 @0x080b1e21` with 19
  two-byte RELOAD targets; target[16] (var15=17) = **0x080b1e94 = RELOAD 17**.
  (Spot-checked: target[0]=RELOAD 1, [4]=RELOAD 5, [8]=RELOAD 9, [11]=RELOAD 12,
  [13]=RELOAD 14, [14]=RELOAD 15, [15]=RELOAD 16.) So a var15=17 holder (same
  mechanism as the proven var15=11→2/11 and var15=7→2/7 routes) reaches 6/17
  from the world map.
- **6/19 SEL-2 → RELOAD 17 @0x080c5fbe.** 6/19 main loop 0x080c5c7d, SWITCH n=13
  @0x080c5cac; SEL-2 handler 0x080c5fad: CALLs, SETVAR var182=19, RELOAD 17.
  (6/19 SEL-3 → RELOAD 18 @0x080c5fd1, to 6/18.)
- **6/16 SEL-3 → RELOAD 17 @0x080c25ce.** 6/16 SWITCH n=9 @0x080c2399; SEL-3
  handler 0x080c25b9: CALLs, FLAG690=1, SETVAR var182=16, RELOAD 17.
- The 6/14 `0d 11` hit @0x080c0799 is a **false positive** (mid-op inside op
  0x10 @0x080c0798 in the Heyhoo cutscene decode from 0x080c0709). 6/14 does not
  RELOAD 17; the wedding-chain graph (6/14 → 11, 18) stands.

**Exits from 6/17:** SEL-2 → 6/19, SEL-3 → 6/16, SEL-4 item-5 → 6/15 (§1).

**The route to the 6/11 fragment exists geographically but is moot:** 6/17 →
(SEL-3) → 6/16 → (SEL-2 → RELOAD 12 @0x080c25b7) → 6/12 → (front SEL-2, verified
live) → 6/11. But the 6/11 fragment (0x080bcf33) requires **var19==3** (plus
var425>=1 on entry and var96!=1 at the fragment), and var19=3 has exactly one
site ROM-wide — inside the unreachable 6/18 staging chain. Entering 6/11 from
this route would run the fragment only if var19 were already 3, which nothing in
6/16/6/17 can produce. The chain is blocked at the staging step, not at routing.

## §7 Bonus: 6/16 is the same dead end, one room earlier

6/16's reclist **0x080c2be0** (8 pointers: ent 30 SEL 8; ent 25 SEL 6 ×2;
ent 26 SEL 7 ×2 @0x080c2bb0 beh 2 / @0x080c2bc0 beh 0; ent 31 SEL 5 ×2;
terminator) is installed by **RECORDS @0x080c294f** (recl_src field = 0x080c2be0,
byte-verified). 6/16 entry 0x080c2360, SWITCH n=9 @0x080c2399: SEL-1 menu,
SEL-2 → RELOAD 12, SEL-3 → RELOAD 17, SEL-4 menu, SEL-5 (var18=31) menu,
SEL-6 menu, **SEL-7 → 0x080c2504 (generic 4-item menu, items @0x080c25da /
0x080c260e / 0x080c2629 / 0x080c2687 — all CALL 0x080be412 + word routines; item 2
sets var192=0)**, SEL-8 CALL 0x080c39cb, SEL-9 FLAG686 toggle. PLACE census
(§3): no ent 25/26. So 6/16 holds the SEL-7 record and the same generic menu,
and also never places ent 26. The record-without-placement pattern spans
6/16, 6/17, and 6/18 — three rooms, one missing NPC.

## §8 ROM-wide ent-26 record census (every room with an ent-26 record)

Raw-byte scan for record structs (`ent=0x1a`, shape=1) + pointer-list resolution
for each hit. (Note on format: in 6/14's and 5/25's reclists the beh-2 collision
records carry SEL=0 in the +0x02 field while the beh-0 action records carry the
real SEL; in 6/15/6/16/6/17/6/19's reclists both records carry the SEL. The
**action record's SEL is the dispatch SEL** in all cases.)

| Room | Reclist | ent 26 SEL | Action record | Collision record | Installed by RECORDS @ |
|---|---|---|---|---|---|
| 6/9 | 0x080e2fa0 | — none — | — | — | 0x080bb0f9, 0x080bb113 (list: ent 30 SEL 0/11, ent 32 SEL 0/12, terminator) |
| 6/14 | 0x080e3124 | 11 | @0x080e3104 | @0x080e3114 (SEL field 0) | 0x080c02f6 |
| 6/15 | 0x080c2300 | 10 | @0x080c2260 | @0x080c2250 | ~0x080c1f9f (recl_src @0x080c1fad) |
| 6/16 | 0x080c2be0 | **7** | @0x080c2bc0 | @0x080c2bb0 | 0x080c294f |
| 6/17 | 0x080c40d0 | **7** | @0x080c4090 | @0x080c4080 | 0x080c3dfa |
| 6/18 | (NULL) | — none — | — | — | 0x080c43ac (recl_src NULL) |
| 6/19 | 0x080c6c00 | 9 | @0x080c6b60 | @0x080c6b50 | 0x080c68b9 |
| 5/25 | 0x080e2d70 | 6 and 7 | @0x080e2d40 (SEL 6), @0x080e2d50 (SEL 7) | @0x080e2d30 (SEL field 0) | 0x080aae13, 0x080aae2d |

**The 5/25 outlier is a different entity.** The 0x080e2d70 reclist is installed by
RECORDS ops at 0x080aae13/0x080aae2d in **scene-5 (Boo Manor) code**, in a routine
that sets `SETVAR var40=25 @0x080aae4d` — Boo Manor 5/25. Its ent 26 is a
scene-5-local entity id (entity IDs are scene-local: scene-6 ent 26 is
consistently the monkey across 6/14/6/15/6/16/6/17/6/19, with different SELs
per room; scene 5 has its own NPC set), not the Wild Woods monkey. Its SEL-7
record is therefore **not** a Might-T staging candidate. (Inference, labelled:
the scene-locality of entity IDs is the standard reading of the per-scene
reclist/placement data; the 5/25 records also have different geometry —
off (12,4)/(14,4)/(4,4), ext 26/24/36 — from every scene-6 ent-26 record —
off (16,8)/(12,4), ext 24/28.)

**Answer to the task's question 6:** apart from 6/17, the only other room whose
reclist contains an ent-26 **SEL-7** record is **6/16** (0x080c2be0). The 5/25
reclist also contains one, but for a different scene's entity.

## §9 Why the guides' route cannot work in 6/17 either

The guides (CutyRamzez §4.10, 23jasdog23 "Wildwoods 4", Caiterz "Area 6",
toby_lover §3.24) describe Bog + monkey → Hamha Bog → Tack-Q → medicine fruit →
Might-T as a Wild Woods sequence. The wedding-chain trace showed the var steps
exist but the 6/18 trigger does not. This trace shows the same for 6/17, with
one additional twist: 6/17 *does* install the reclist that 6/18 lacks — so the
"missing RECORDS" half of the 6/18 bug is absent here — but the other two halves
remain: **no PLACE** (§3) and **no staging handler in the SWITCH** (§2). The
designers' intent is visible in the reclists (ent 26 SEL 7 in both 6/16 and
6/17, SEL 11 in 6/14, SEL 10 in 6/15, SEL 9 in 6/19 — the monkey is "supposed"
to be talkable in every Wild Woods room), but the shipped ROM never places the
NPC in 6/16/6/17/6/18 and never routes SEL-7 to the staging handler outside
6/18. The staging handler itself (0x080c4980) is 6/18-only code; 6/16's and
6/17's SEL-7 targets are copy-paste generic menus for ent 31.

## §10 Cheapest live probe (falsification recipe)

The verdict's falsifiable prediction: **ent 26 is absent from 6/17, and SEL-7
there opens a generic menu, not the staging chain.** This probe is listed for
completeness; the static census (no PLACE + no handler + no tile + single-site
var writes, §§2–3, §5) makes overturning it near-impossible, so it is **not**
recommended as a priority use of live time.

1. Baseline (6/19 free roam): fresh one-shot reads of VAR19, VAR198 (expect 1, 0).
2. Enter 6/17: world-map VAR108=6 one-shot + 2s X-hold → 6/12, then 6/12 →
   6/11 → 6/14 → 6/19 (verified hops), then **6/19 SEL-2 → RELOAD 17** (pin the
   6/19 SEL-2 tile; handler 0x080c5fad). Or: world map + var15=17 holder
   (same mechanism as var15=11→2/11; holder must stop when the scene leaves
   the world map).
3. In 6/17, sweep for ent 26 (no PLACE exists, so no expected tile — check the
   reclist's neighbouring NPCs instead: ent 31 at (6,27), ent 16 at (18,22),
   ent 19 at (14,19) should be present and talkable). Dump the live map and
   confirm no SEL-7 tile.
4. X-press on any NPC-adjacent tile and read mode/cursor/pc: expect a generic
   4-item menu (pc 0x080c2da1 region for SEL-7), never the staging MENU pc
   0x080c499a.
5. Fresh reads: VAR19/VAR198 unchanged (1/0). **Expected outcome: ent 26
   absent, verdict (b) confirmed, stop here.**

## §11 Consequence for the pending user decision

The 2026-11-11 ~06:12 EST question (inject/PLACE ent 25+26, or a ROM fix, or
leave Might-T unlearned) is **not** changed by this trace — but its scope is now
wider: the staging is unreachable by play in **6/16, 6/17, and 6/18 alike**, not
just 6/18. 6/18 remains the only room where the staging *handler* exists at all,
so any future fix discussion (a user decision, not proposed here) would centre
on 6/18, not 6/17. No live Might-T recipe exists from 6/17 — there is nothing
to stage with, and no handler to stage into.

## §12 Open unknowns and caveats

1. **OP35 patch format undecoded** (§5): the tile check is a byte-pattern scan
   over the full patch region, not a semantic decode. A SEL-7 tile encoded in a
   transformed way would be missed — but no known SEL tile in any live map has
   ever appeared in a transformed form; they appear as raw 0x040x/0xf8xx u16s.
2. **6/17 SEL-5 item-3 targets (0x080b203c, 0x080c3fca) not decoded.** Irrelevant
   to Might-T: the var19=3 / var198=2 / var198=3 censuses (exactly one site each,
   all in 6/18's code) rule out any 6/17 handler staging it, whatever those
   CALLs do.
3. **Record-format SEL-0 quirk** (§8): beh-2 records in 6/14's/5/25's reclists
   carry SEL=0 while their beh-0 partners carry the real SEL. The dispatch SEL
   is taken from the action record; this does not affect any verdict.
4. **6/15's reclist attribution** (0x080c2300, ent 26 SEL 10) rests on location
   (records + pointer list immediately before 6/16's entry, RECORDS op at
   ~0x080c1f9f in 6/15's code region) — labelled as inferred, not entry-decoded.
   It does not affect the 6/17 verdict (SEL 10 ≠ 7, and 6/15's SEL-10 handler
   was not decoded).
5. **NATIVE 0x08020769** (called in 6/14/6/16/6/17/6/18/6/19 entries) remains
   undecoded — a shared setup native, not a per-room NPC placer; no evidence it
   places NPCs, and the byte-level PLACE censuses (§3) are independent of it.
6. **6/17's entry CALLs (0x080c3a4d/0x080c3a9c)** are flag routines; the path by
   which execution reaches the installer (PLACEs @0x080c3c49+, RECORDS @0x080c3dfa)
   was not fully traced. The PLACE census is byte-level over the whole region,
   not path-dependent, so this does not weaken §3.

## Appendix A — probe files (all in ~/workspace/hamtaro/, static only)

`m617_a.py` (6/17 entry decode) · `m617_b.py` (setup CALLs, SEL-7 handler) ·
`m617_c.py` (all 12 SWITCH handler heads, setup region) · `m617_d.py` (reclist
0x080c40d0 re-parse, SEL-6/SEL-7 item handlers, 6/17 PLACE census) · `m617_e.py`
(installer tail, SEL-8/SEL-10, staging-handler refs, RELOAD-17 scan, ent-26
SEL-7 record patterns) · `m617_f.py` (second record copy @0x080c2bb0, pointer
lists, ent-25 SEL-6 patterns, installer from 0x080c3d50, RELOAD-17 contexts) ·
`m617_g.py` (pointer list @0x080c2bd8, recl_src u32 scans, 6/16 entry, installer
from 0x080c3dd5) · `m617_h.py` (6/16 setup CALLs, RELOAD-17 contexts, OP07 raw
bytes) · `m617_i.py` (RECORDS-op census via recl_src scans, 6/16 handlers, 6/14
Heyhoo decode, 6/17 blob scan) · `m617_j.py` (SEL-pattern scan, 3/16 blob
comparison, OP35 raw bytes, 6/16 SEL-7 items, 6/16 PLACE census) · `m617_k.py`
(full blob scan, OP35 patch dumps, 6/19 entry, 6/0 router, 6/17 SEL-8 targets) ·
`m617_l.py` (3/16 validation, OP35 windows, 6/19 SWITCH, 6/0 targets, 6/17
RELOAD census) · `m617_m.py` (3/16 rows 37/46, OP35-region scan, 6/19 SEL-2/3,
6/0 dispatch, SEL-4 item-5, 0x080c2c6b/0x080c351c/0x080c3a31) · `m617_n.py`
(RELOAD-15 confirmation, OP35 extension, ent-26 record census) · `m617_o.py`
(6/9 + 6/14 pointer lists, per-record pointer resolution) · plus inline
exec probes (0x080e2d70 list, 0x080aae13 decode, ent-25/26 PLACE-pattern scans).

## Appendix B — address index (traced)

- 6/17: entry 0x080c2c00 · main loop 0x080c2c0b · SWITCH n=12 @0x080c2c39 ·
  SEL-2 → RELOAD 19 @0x080c2f7d · SEL-3 → RELOAD 16 @0x080c2f66 · SEL-4 item-5
  → RELOAD 15 @0x080c305b · SEL-7 handler 0x080c2d98 (var18=31) · item handlers
  0x080c2f89/0x080c2fbd/0x080c2fd8/0x080c3005 · setup CALLs 0x080c3a4d/0x080c3a9c ·
  OP07 @0x080c3dd5 (blob 0x083bf8d8) · RECORDS @0x080c3dfa (recl 0x080c40d0).
- 6/16: entry 0x080c2360 · SWITCH n=9 @0x080c2399 · SEL-2 → RELOAD 12 @0x080c25b7 ·
  SEL-3 → RELOAD 17 @0x080c25ce · SEL-7 handler 0x080c2504 · RECORDS @0x080c294f
  (recl 0x080c2be0).
- 6/19: main loop 0x080c5c7d · SWITCH n=13 @0x080c5cac · SEL-2 → RELOAD 17
  @0x080c5fbe · SEL-3 → RELOAD 18 @0x080c5fd1 · SEL-12 handler 0x080c5e8d.
- 6/0 router: entry 0x080b1dac · var15 dispatch 0x080b1e1a · SWITCH n=19
  @0x080b1e21 · var15=17 → RELOAD 17 @0x080b1e94.
- Staging handler 0x080c4980: sole ref @0x080c4199 (6/18 SWITCH). SEL-6 handler
  0x080c4708: sole ref @0x080c4195 (6/18 SWITCH). var19=3 @0x080c4c73 ·
  var198=2 @0x080c47a5 · var198=3 @0x080c4c7a (each the only site ROM-wide).
- Reclists: 6/9 0x080e2fa0 · 6/14 0x080e3124 · 6/15 0x080c2300 · 6/16 0x080c2be0 ·
  6/17 0x080c40d0 · 6/19 0x080c6c00 · 5/25 0x080e2d70 · 6/18 (NULL).
- Room graph (Wild Woods, amended): 6/0 → 1–19 (var15 router) · 6/16 → 12, 17 ·
  6/17 → 15, 16, 19 · 6/19 → 17, 18 (+1,2,3,7 per prior trace).
