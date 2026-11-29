# Ghidra static-analysis pass 2 — 2026-11-05

Follow-up to `ghidra_pass_2026-11-05.md` (pass 1). Static only: no emulator,
no BizHawk, no savestates, nothing written to the repo.

Setup: Ghidra 12.1 + Temurin JDK 21 under `~/workspace/tools/`, PyGhidra,
pudii loader, hamtools project. Selective make-func + decompile only, never
full auto-analysis. Scripts for this pass: `g4_a.py`, `g4_b.py`, `g4_c.py`,
`g4_d.py` in `~/workspace/hamtaro/` (analysis snippets; the report is the
deliverable).

Confidence labels: **confirmed** (decompile + walker + raw-byte agreement),
**likely** (one strong line of evidence, one gap), **open** (unresolved).

---

## Item 1 — Sandy 4/5 (Seamore/Barrette, sel 4) and 4/6 (Sea Captain, sel 6) triggers

### "Roomdata" is a callback list, not a tile-attr map — dead end (confirmed)

The scene descriptor's +0x04 field is a **counted callback list** (first u32 =
count, then Thumb function pointers), not a tile-attr map: 4/1 = 64, 4/5 = 44,
4/6 = 28, 4/12 = 26. The attr-blob decode for 4/5 and 4/6 was abandoned on
this route; the trigger was found by entry-flow tracing instead (below).

### Op 0x20 / pointer register 0 (confirmed)

- Op 0x20 sites in 4/5 (`0x0808c9e7`) and 4/6 (`0x0808e11b`, `0x0808e132`)
  use recl_src = 0 = **pointer register 0**.
- No op 0x53 exists anywhere in scene 4, and the BFS paths from the 4/5 and
  4/6 entries to their op 0x20 contain **no op 0x1c native calls and no op
  0x53 before the op 0x20**.
- Scene_Load (`0x080009f8`, decompiled) does not touch pointer registers.
- Op 0x53 handler decompiled (`0x08003240`): 6 operand bytes, idx = u16 at +1,
  value = u32 at +3, advance 6. Corrected re-parse of the 19 ROM-wide op 0x53
  sites: they set regs 0/1 to data pointers/coordinates (e.g. `0x086b4b20`,
  `0x086b4b50`, `0x00140000` = 20.0, `0xffdc0000` = -36.0 fixed-point), none of
  them an interaction-record list.
- Op 0x20 handler decompiled (`0x08002b30`): operands +0x01–+0x04 entity
  indices, +0x05 options, +0x06–+0x0d (lim1, lim2, collision ptr), +0x0e–+0x11
  reclist source; collision ptr and reclist each resolved through pointer
  registers when < 0x10; advance 0x11. Tail call `func_0x08002cbc` (when
  options bit 0x80 clear) only zeroes advance/opcode globals (literals
  `0x03000014`/`0x03000010`), not pointer registers.
- RoomInitializer decompiled (`0x0800618c`): collision ptr — if `(*ptr & 0xf)==1`
  LZ77-decompress into RAM, else custom copy `0x080e5600`; reclist NULL
  (param_9==0) → zeroes the 32 record slots at `0x030021e0`. So recl_src
  resolving to 0 plausibly means **"no interaction records"** — consistent
  with 4/5 and 4/6 being tile-selector rooms, though pointer register 0's
  runtime value remains unproven.

### 4/5 award = ENTRY cutscene gated on byteVAR133==3 (confirmed)

- Entry CALL `0x0808d25b` (sole caller: 4/5 entry at `0x0808c7ff`) branches
  `VAR133==3 → 0x0808d266` → long cutscene → CALL `0x0808d516` (sole caller
  `0x0808d4a1`) → NATIVE `0x0804c021` → CALL prelude `0x084aabe4` →
  `VAR79=4` at `0x0808d526`.
- VAR133 advances 2→3 on 4/5 entry (CALL `0x0808c8a1`: `BR byteVAR133==2 →
  0x0808c8b0`, then `BRFLAG flag427 sense=0 → skip`, else `VAR133=3`).
- FLAG427 has exactly **1 write in the ROM** (`0x0804fe0b`=1, never cleared),
  set in Clubhouse code next to `VAR56=4` (the Clubhouse panic stage) with
  nearby text `0x0846dd97`: "So you see, Seamore doesn't feel so hot… I need
  you to go to Sandy Bay and see what's up."
- VAR133 writers: `0x0808b721`=1, `0x0808c8b8`=3, `0x0808d21c`=2,
  `0x0808d4ff`=4 (award sets 4, so it does not re-fire).
- 4/5 main-loop dispatch: PLAYERLOOP `0x0808c80c`, `BR VAR96==4 →
  0x0808c86f`, `==2 → 0x0808ca61`, `==3 → 0x0808ca37`, SWITCH n=6 at
  `0x0808c833`.

### 4/6 award = ENTRY cutscene gated on byteVAR137==5 (confirmed)

- Entry branch at `0x0808de0e` (`BR byteVAR137==5 → 0x0808f0a3`, sole
  referrer) → cutscene → `VAR137=6` at `0x0808f0d2`, `VAR135=5`, TEXTs,
  NATIVE `0x0804c055`, CALL prelude, `FLAG234=1`, `FLAG258=1`, `VAR79=6` at
  `0x0808f220`.
- VAR137=5 is set in a 4/4 cutscene: TEXT `0x08488a58` ("Hey, you two! I'm
  gonna go drop in on the missis for a spell! I appreciate all you've done,
  mateys!" — the Sea Captain's farewell), then `VAR139=3`, `VAR135=4`,
  `VAR137=5` at `0x0808c34b`–`0x0808c353`, reached via JMP from `0x0808b531`
  in 4/4.
- 4/6 main-loop dispatch: PLAYERLOOP `0x0808de19`, `BR VAR96==0 →
  0x0808de47` (SWITCH n=8), else `SEL=byte@0x03002c40` (op 0x28; input
  subtype) → SWITCH n=5 at `0x0808de31`.
- The two op 0x20 in 4/6 are inside entry-setup CALLs (`0x0808c8d2`,
  `0x0808debf`), gated by flag checks (FLAG234/233/258, VAR137<6, FLAG16
  chooses between the two sites).

### Resolution flags for couples 4 and 6 (confirmed: none)

- 4/5 award flag writes: only FLAG258=1 (shared, 65 writes ROM-wide).
- 4/6 award: FLAG234=1, FLAG258=1/0 (shared; FLAG234 has 218 writes).
- 4/1 phase C: only FLAG169=0 (a clear).
- So couples 4 (Seamore/Barrette) and 6 (Sea Captain) have **no clean
  resolution flag** — selector + loves increment only.

### Still open (item 1)

- The tile-attr blob for 4/5 and 4/6 was not decoded (roomdata is a callback
  list, not an attr map).
- The exact 4/4 trigger leading to the VAR137=5 Sea Captain farewell cutscene
  is open (the cutscene is reached via JMP from `0x0808b531` in 4/4; what
  fires that path is not pinned).

---

## Item 2 — Sandy 4/12 Pashmina/Penelope award entry mechanism (SOLVED)

### Explicit record list at 0x08095b20 (confirmed)

Used by op 0x20 at `0x0809594a`: ent 19 → sel 3 (ACTION rect off (4,4) ext
20/20), ent 22 → sel 4 (ACTION rect off (20,4) ext 36/20); each entity also
has a physical-collision record (beh=0x2, ignored by the NPC scan); slot 4 is
the ent=255/sel=255 sentinel. Record layout per KB: +0x00 u16 entity, +0x02
u16 selector, +0x04 u16 shape (0 circle, nonzero rect), +0x06 u16 behavior
(bit 1 physical collision, bit 0 automatic trigger), +0x08/+0x0a s16 offsets,
+0x0c u16 radius/extent, +0x0e s16 extra extent.

### Full trigger chain (confirmed, BFS path, 226 cmds)

4/12 entry → CALL `0x08095562`, CALL `0x080955e0` (SEL=byteVAR424, SWITCH
n=4) → PLAYERLOOP `0x0809417b` → `BR VAR96==0 → 0x080941a9` → SWITCH n=6,
sel4 → `0x0809438c` (SETVAR byteVAR18=22; `BR VAR429==2 → skip`; `BRFLAG
flag312 sense=1 → skip`; CALL `0x084a9eee`) → MENU count=6 at `0x080943a7`
(items ptr `0x08095b34`) → SWITCH n=6, **menu sel5 → `0x08094a5d`** →
cutscene → CALL `0x08094d41` (at `0x08094ad4`; also called from `0x08094a53`)
→ long linear cutscene (TEXTs `0x0848d6e8` "Ookwee?", `0x0848d1ac`,
`0x0848d1d3`, `0x0848d256`, `0x0848d28a`, `0x0848d2aa`, `0x0848d2ef`,
`0x0848d33e`, `0x0848d369`, `0x0848d37b`, `0x0848d3b0`, `0x0848d3b9`,
`0x0848d410`, `0x0848d44f`, `0x0848d45f`, `0x0848d470`, `0x0848d4c1`,
`0x0848d4d1`) → **fall-through into award subroutine at `0x080951a4`** (CALL
`0x084ad0d3` there; FLAG386=1 at `0x080951b8`, VAR79=5 at `0x0809522b`).

This resolves pass 1's "zero referrers" mystery: the award is entered by
**fall-through from the `0x08094d41` cutscene**, not by a jump/call. The other
CALLs from the task (`0x08094b7d`, `0x08094ade`, `0x08094bc5`) are other
menu-item/NPC handlers, not the award path.

### Menu item 5 = Tuggie (word 44) (confirmed)

Menu items are u8 word IDs (calibrated by the known 4/4 sel-12 menu at
items_ptr `0x0808c74e` = [1,2,3,4,10] = Hamha/Hif-Hif/Tack-Q/Digdig/
Lookie(10)); the menu result is the 1-based position. 4/12 count-6 menu items
= [1,2,3,4,44,0] = Hamha, Hif-Hif, Tack-Q, Digdig, Tuggie, 0. Texts confirm:
`0x0848d1ac` "Hey! You want us to [word 44] on Penelope?!", `0x0848d1d3`
"The one who can [word 44] on Penelope the hardest cares the most! That will
prove who's truthful!", `0x0848d256` "Grrr! I keep saying I'm the real one!!"

### VAR429 / VAR52 gating of the two op 0x20 (confirmed)

Two op 0x20 in 4/12, chosen by VAR429 and VAR52: VAR429==2 AND VAR52==5 →
op 0x20 at `0x0809596a` (recl=0); otherwise op 0x20 at `0x0809594a`
(recl=`0x08095b20`, the explicit list). VAR429 writers in 4/12:
`0x0809557a`=0, `0x08095583`=1, `0x0809558c`=2, `0x08095219`=3 (award),
`0x08095396`=1. VAR52 writers: `0x080951c4`=6 (award), plus `0x08091fec`=5,
`0x08092a4f`=4, `0x08093474`=3, `0x08097b32`=1, `0x08097f9a`=2.

### FLAG312 — couple 5 resolution-flag candidate (confirmed single-write)

**FLAG312 has exactly 1 write in the whole ROM (`0x080951c0`=1, in the 4/12
award), never cleared** — a resolution-flag candidate for couple 5
(Pashmina/Penelope), same quality as Oxnard 235 / Arnie 240. It gates the
sel4 path (skip if set) and is read at `0x080942fb`, `0x0809439a`,
`0x0809584d`, `0x08096845`. FLAG427 also single-write (see item 1). By
contrast FLAG695 (13 writes), FLAG641 (11), FLAG684 (28), FLAG234 (218),
FLAG258 (65) are all shared.

**This is a finding to report, NOT to write into the repo** — it needs a repo
decision (open decision (h) in the project notes).

---

## Item 3 — Area-flag identity: flags 69, 70, 71 (SOLVED except flag 71's consumer)

### World-map cursor dispatch (confirmed)

At `0x080cffa5`: `SEL=byteVAR108` (op 0x29: selector = byte var 108), then
SWITCH n=7 at `0x080cffa8`:
- sel1 → `0x080cffd5` → **LOAD scene 1** (Clubhouse)
- sel2 → `0x080cffe6` → **LOAD scene 2** (Sunny Peak)
- sel3 → `0x080cfff7` → **LOAD scene 3** (Fun Land)
- sel4 → `0x080d0008` → **LOAD scene 4** (Sandy Bay)
- sel5 → `0x080d0019` → **LOAD scene 5** (Boo Manor)
- sel6 → `0x080d002a` → **LOAD scene 6** (Wild Woods)
- sel7 → `0x080d003b` → **LOAD scene 7** (Spat Tower — see below)

So **byte var 108 is the world-map cursor, and cursor position = scene
number**. This matches the live observation (Sandy Bay is cursor 4; the cursor
starting at 1 after exiting the Clubhouse is cursor 1 = scene 1).

### Ladders (confirmed, from pass 1 + re-verified)

- Promotion ladder at `0x08051a8f` (script): pending 386→VAR96=3, 387→4,
  388→5, 389→6, 390→7, none→0; RET.
- Area-flag ladder at `0x08051ae9` (script): flag70→VAR96=7, flag69→6,
  flag68→5, flag66→3, flag67→4, flag65→2, none→0; RET.
- Combined with the cursor dispatch: flag65→cursor 2 (Sunny Peak),
  flag66→cursor 3 (Fun Land), flag67→cursor 4 (Sandy Bay), flag68→cursor 5
  (Boo Manor), **flag69→cursor 6 (Wild Woods)**, **flag70→cursor 7 (scene 7)**.

### Area-flag identity (confirmed)

- **Area flag 69 = Wild Woods.** Pending 389's sole write is in Boo 5/30
  (`0x080ad75d`, confirmed by raw byte search — the only site), and the
  ladder maps 389→cursor 6→scene 6 (Wild Woods, entry `0x080b1dac`).
- **Area flag 70 = scene 7 = Spat Tower.** Pending 390's sole raw site is
  `0x080c103e` in Wild Woods (scene 6) — a script fragment the walker does not
  reach (`FLAG390=1` followed by `JMP 0x080c0036`), consistent with the
  unlock chain "Wild Woods Slingshot → Spat Tower". Scene 7 is Spat Tower by
  its own dialogue: 7/3 TEXT `0x084a0fe0` ("Bwaa…? Those wouldn't happen to
  be [v1][f6 30]?! That's not your BIG PLAN, is it? … You won't beat me by
  carrying them around!") and `0x084a1087` ("You so-called 'legendary heroes'!
  Take this!!") are Spat taunting the player. 7/2 TEXT `0x084a0525` ("What a
  creepy flower…") fits Spat Tower's atmosphere. Scene 7 has 5 real rooms
  (7/0, 7/1, 7/2, 7/3, 7/7; 7/4–7/6 are the shared stub `0x0804d420`).
  7/1 writes flags 672–677, 683; 7/3 writes flags 679, 680, 684–688.
- **Flag 64 = Clubhouse, flag 65 = Sunny Peak** (the always-unlocked base):
  the unlock fragments below set {64, 65} in every stage, and the area ladder
  maps flag65→cursor 2 (Sunny Peak); cursor 1 = scene 1 (Clubhouse).

### World-map unlock fragments (confirmed, raw decode)

Nine fragments at `0x0804d7f9`–`0x0804da29`, each: SETVAR VAR108=cursor,
set area flags, LOAD scene 10. They are the "return to world map" snapshots
at successive story stages:
- VAR108=1, flags [64, 65]
- VAR108=2, flags [64, 65, 67]
- VAR108=3, flags [64, 65, 66, 67, 68]
- VAR108=4, flags [64, 65, 66, 67]
- VAR108=5, flags [64, 65, 66, 67, 68, 69]
- VAR108=6, flags [64, 65, 66, 67, 68, 69, 70]
- VAR108=7, flags [64, 65, 66, 67, 68, 69, 70, 400]
- VAR108=1, flags [64, 65, 66, 67, 68, 69, 70, 401]
- VAR108=1, flags [64, 65, 66, 67, 68, 69, 70, 402]

Note the flag sets are story-stage snapshots, not a single cumulative
sequence (e.g. the VAR108=2 fragment has 67 but not 66). Flags 400/401/402
are story-progress flags set alongside the area flags in the last three
fragments; flag 400 is read in ~48 places (heavily in scene 7 = Spat Tower
code and scene 10), flag 401 in 4 places, flag 402 in 2 places (one in Sandy
scene 4 at `0x08097a4e`). Their exact meaning is open.

### Flag 71 (open — never set by any script)

- **Zero raw op 0x46 FLAG71=1 sites anywhere in the ROM** (raw byte search).
- Pending 391 is written once, in Sunny scene 2 at `0x0806c24c` (in a flow
  with CALLs `0x0806cf07`, `0x0806cf13`, `0x0806ce66`, `0x0806cfba`,
  `0x0806cfc9`, `0x0806cf95`, `0x0806cfa1`, `0x0806cfab`), and read only in
  Sunny scene 2 (`0x08066dc2`, `0x08066dde`, `0x08066ea5`, `0x08066ecd`,
  `0x080670f1`, `0x0806713e`, `0x0806b730`, `0x0806c22b`).
- Area flag 71 has exactly **one script reader**: op 0x33 at `0x080cf15a`
  (sense=0, in scene 10 world-map code) → jump to `0x080cf16b` if clear. But
  the world-map cursor dispatch has only 7 destinations (scenes 1–7), so
  flag 71 gates something else on the world map, not an 8th cursor position.
- Most likely flag 71 is set by **native code** (the transfer function
  `0x08032b3c` promoting pending 391 → area 71) or is a dead flag. Its
  consumer is unknown.

### Hula Island is not a world-map destination (confirmed by elimination)

The world-map dispatch has exactly 7 destinations (scenes 1–7) and the
promotion ladder tests pending flags 386–390 only. Hula Island (unlocked by
"Sea Captain Reunited", couple 6) is therefore **not reached via the world
map** — it must be reached on foot (e.g. from Sandy Bay via the sea/boat) or
as a subscene of another scene. Which route is open.

### Scene table correction (confirmed)

Scene 8's descriptor array is `0x08466970`, the SAME array as scene 0
(entry `0x0804d420`, the shared handler). Scene 8 is a stub/alias of scene 0,
not a real area. Scene 7's descriptor array at `0x084671e0` has exactly 8
entries (7/0–7/7); the entries past 7/7 that look like scene 9/10 aliases are
just the adjacent arrays (scene 9 at `0x08467260`, scene 10 at `0x084672b0`)
read past the end of scene 7's array.

### The 0x080507c4 area-selection chain — NOT area travel (corrected)

The chain at `0x080507c4` is script bytecode (do NOT decompile as native code
— it produces garbage). Its six SWITCH targets (`0x08051dbd`,
`0x08052178`, `0x08051ea0`, `0x08052328`, `0x0805246a`, `0x080525c8`) each
CALL `0x084b3db5`, show TEXT(s), then JMP `0x080527b7` — they are **not scene
loads**. The TEXTs decoded are sleepy-hamster hint dialogues, not area names:
`0x0846e3ac` (Spat / "try talking to him"), `0x0846e861` (two Pashminas /
Elder Ham), `0x0846ee8b` (slob / thrown away), `0x0846f1d3` (ghost twins
dislike couples), `0x0846f5ce` (spoon hidden on Sunny Peak), `0x0846f792`
(strong enemies' weak spots), `0x0846e7c4` ("tell the captain that his wife
is worried"). This region is a **hint system whose available topics grow with
unlocked area flags** (the menu grows 3→7 items as flags 67/66/68/69/70 are
set), not the world-map travel code. The real travel dispatch is the scene-10
code at `0x080cffa5` above.

---

## Item 4 — Op 0x50 operand layout (SOLVED, confirmed)

Handler `0x08003db0` decompiled (Op50_RandomVar): operands **u8 bank, u16 idx,
u16 low, u16 high (8 bytes total)**; `var = Util_RandomRange(low, high)`;
bank 0 = byte var (`0x02003990` base), nonzero = word var (`0x0201d0b0`
base); advance 7. The 4/6 site bytes `50 00 00 00 01 00 05 00` =
**byte var 0 = random in [1, 5)**. Matches the KB table; now
decompile-confirmed.

---

## Item 5 — 5/33 Board-flag writes (SOLVED: own flow, not shared tail code)

The Board writes sit in a **var165 dispatch at `0x080b0570`–`0x080b05e1`**,
reached ONLY from 5/33's own SWITCH at `0x080b0345` sel2 (sole referrer to
`0x080b0570`): CALL `0x084ad723`, then `BR var165==3 → 0x080b05dd`, `==1 →
0x080b05ab`, `==2 → 0x080b05b8`; fall-through (var165==0/other) at
`0x080b0596`: FLAG167=1, FLAG371=1, FLAG476=1; var165==1 → FLAG166=1 at
`0x080b05ab`; var165==2 → FLAG168=1 at `0x080b05b8`; var165==3 → FLAG188=1,
FLAG362=1 at `0x080b05dd`. VAR165 writers: `0x080b07a9`=0, `0x080b07b6`=1,
`0x080b07c3`=2, `0x080b07ec`=3, `0x080affbc`=3. Mapping: var165 0→FLAG167
(Boo Board), 1→FLAG166 (Sandy Board), 2→FLAG168 (Boss's Board). 5/33's main
loop: PLAYERLOOP, `BR VAR96==4/2/3`, SWITCH n=11 at `0x080afe43`; entry CALLs
`0x080afec5`, `0x080afff4`, `0x080b035c`, `0x080b045d`.

---

## Opcode / VM facts established in pass 2 (for reuse)

- op 0x30/0x31/0x32 (10 bytes): u8 bank, u16 idx, u16 value, u32 target;
  bank 0 = byte vars, nonzero = word vars. (Earlier "var24576 val=1024"
  readings were a +1 misparse.)
- op 0x33 (8 bytes): u8 sense, u16 flag, u32 target; sense 1 = jump if set,
  0 = jump if clear.
- op 0x1d SWITCH (2+4N): u8 N, N absolute targets; selector 1 chooses first;
  selector 0 falls through after N entries.
- op 0x24 MENU (10 bytes): u8 count, ptr items (u8 word IDs), ptr predicates;
  result = 1-based position to selector.
- op 0x29: selector = byte var; op 0x28: selector = byte at ptr (e.g.
  `0x03002c40` = per-frame input subtype: 0 none, 1 B, 2 Select/L, 3 Start/R).
- op 0x41 appears immediately after PLAYERLOOP (op 0x21) in every room's main
  loop; its exact function is not yet decoded.
- Interaction-record scan stops on null pointer or entity index beyond the
  scene's count; op 0x4d changes one pointer slot (u8 slot, u32 pointer).
- `hamtools text show <addr>` needs `HAMTARO_ROM` env var set to the ROM
  path; it failed once on `0x0848a58` ("stream offset outside data") because
  the real pointer was `0x08488a58` (a misread of the operand bytes).

---

## Open questions

1. **Flag 71's consumer and setter.** Never set by any script (zero raw
   sites); one reader only (`0x080cf15a`, sense=0, world-map code). Likely
   set by native transfer `0x08032b3c` from pending 391. What does the
   world map do with it at `0x080cf16b`?
2. **Hula Island's route.** Not a world-map destination (7 destinations only,
   scenes 1–7). Reached on foot from Sandy Bay, or as a subscene of another
   scene? The "Sea Captain Reunited → Hula Island" Access item needs its
   physical route traced.
3. **Flags 400/401/402 meaning.** Set in the unlock fragments alongside area
   flags; flag 400 read ~48 times (heavily in Spat Tower scene 7 and world
   map); flag 402 has a writer in Sandy scene 4 (`0x08097a4e`). Likely
   post-Spat-Tower story stages; not pinned.
4. **4/5 and 4/6 tile-attr blobs.** Roomdata is a callback list, not an attr
   map; the attr decode for these two rooms was not completed. (Their awards
   are entry cutscenes, so the attr blob matters less for the award itself,
   but the rooms' other triggers remain undecoded.)
5. **Exact 4/4 trigger for the VAR137=5 Sea Captain farewell cutscene.**
   Reached via JMP from `0x0808b531` in 4/4; what fires that path is open.
6. **Op 0x41's function.** Appears right after PLAYERLOOP in every room's
   main loop; not yet decoded.
7. **The 0x080507c4 hint system's exact trigger.** The menu grows with area
   flags; which NPC/room hosts it and what selects the topic is not pinned
   (it is not the world-map travel code).

## Repo decisions this pass creates (do NOT apply silently)

- **(h) FLAG312 as couple 5 (Pashmina/Penelope) resolution flag** — single
  write in the 4/12 award (`0x080951c0`=1), never cleared, same quality as
  Oxnard 235 / Arnie 240. Needs a user decision before writing into
  `data/couples.json`.
- Couples 4 (Seamore/Barrette) and 6 (Sea Captain) have **no clean resolution
  flag** — selector + loves increment only. No change to make; record for the
  detection design.
- Area-flag identity is now settled for the AP unlock chain: 64 Clubhouse,
  65 Sunny Peak, 66 Fun Land, 67 Sandy Bay, 68 Boo Manor, 69 Wild Woods,
  70 Spat Tower. Hula Island has no area flag / world-map cursor — its Access
  item is a walking route, not a world-map unlock.
