# FLAG400 Set-Sites Trace — 2026-11-11

Static-only trace of the two unidentified FLAG400 set sites in Hamtaro: Ham-Ham
Heartbreak (GBA), and the verdict on whether a vanilla pre-Spat playthrough can
set FLAG400. No emulator, ROM, repo, or live state was touched; no data files
were edited. Probes: `flag400_a.py`–`flag400_h.py`, `flag400_ghidra.py`,
`flag400_ghidra2.py` (all in `~/workspace/hamtaro/`).

## Background (from `mightt_deep_dive_2026-11-11.md` §1.7, verified here)

- FLAG400 = event flag 400, byte `0x030021A2` bit 0. It gates the Wild Woods 6/18
  entry: CALL `0x080C4420` runs `BRFLAG flag400 sense=0 → 0x080C443A` @`0x080C442E`,
  skipping `SETVAR var198=7` @`0x080C4436` iff FLAG400 is clear — i.e. var198=7
  iff FLAG400==1. var198=7 blocks the Might-T lesson (needs var198==4).
- SETFLAG 400=1 has exactly 3 sites ROM-wide (byte pattern `46 90 01 01`):
  `0x0804D98A`, `0x080530C9`, `0x080CA9F8`. SETFLAG 400=0 has 0 sites — FLAG400
  is never cleared by script.
- Site 3, `0x080CA9F8`, was traced in the deep dive and re-verified here: it is the
  post-Spat epilogue (Spat Tower 7/3; `SETVAR var209=4`, `SETVAR var207=5`,
  FLAG400=1, `JMP 0x080C9A88`). var209=4 is one past defeat_spat's var209=3.

## Verdict (up front)

**A vanilla player CANNOT reach the 6/18 entry with FLAG400==1 before beating
Spat.** Confidence: **high**.

- Site 1 is a **debug-menu-only** shortcut ("Area Clear" → "End 1"): it sets
  FLAG400 as the "Ending 1 reached" marker. The debug menu has no script-level
  entry point at all, so it is not reachable in normal play.
- Site 2 is **unreachable dead code**: a 5-command block in the Clubhouse Boss
  room (1/2) with no CALL, JMP, BR, SWITCH, or data reference to it anywhere in
  the ROM, and its only fall-through predecessor is a JMP that jumps away.
- Site 3 is the only setter reachable in normal play, and it is the post-Spat
  epilogue (var209=4). A pre-Spat run cannot have run it.

**Implication for the Might-T ROM fix:** the fix design's assumption — a fresh
pre-Spat run has FLAG400==0, so the FLAG400 gate at the 6/18 entry can be left
untouched — is **confirmed by this trace and needs no change**. The gate is the
game's own post-ending behaviour (see §4), not a bug. The one caveat is outside
vanilla play: anything that writes RAM (an AP client, a Lua injection, a debug
menu) can set FLAG400, as this lineage's `inject_var209.lua` did; the fix's
var198-gated PLACE is the remedy for the missing staging, and the FLAG400 gate
correctly remains as a vanilla guard.

---

## 1. Site 1 — `0x0804D98A`: the debug "Area Clear" → "End 1" shortcut

### 1.1 What it is

Site 1 is rung 7 of a 9-rung fall-through ladder at `0x0804D7F9`–`0x0804DA4D`,
reached through a 9-item MENU + SWITCH. Decoding the menu item IDs through the
menu-init function (`0x08008544`, Ghidra) identifies it unambiguously as a
**developer debug menu**:

- Menu labels come from two tables: items < 87 index a text-pointer table at
  `0x084A7840` (the Ham-Chat words); items ≥ 87 index a text-pointer table at
  `0x084AA740`. Both tables' entries were decoded verbatim with hamtools text.
- The ladder menu items (at `0x084AAB4A`) are:
  `[239 "After OP", 240 "Clear 2", 242 "Clear 4", 241 "Clear 3", 243 "Clear 5",
  244 "Clear 6", 245 "End 1", 246 "End 2", 247 "End 3"]`.
- The ladder menu is itself selector 8 ("Area Clear", item 111) of an outer
  9-item debug menu at `0x0804D458`, whose items (at `0x084AAB39`) are:
  `[102 "Ham-Chat Animation", 103 "Area Move", 105 "Sound", 108 "Item",
  109 "Name", 110 "Boutique", 94 "other", 111 "Area Clear",
  98 "Ham-Ham Dictionary"]`.
- Neighbouring debug submenus confirm the identification: the "Area Move" list
  (at `0x084AAB2A`) is `[7 "yep-P", 8 "no-P", 87 "Clubhouse", 88 "Sunny Peak",
  89 "Fun Land", 90 "Sandy Bay", 91 "Boo Manor", 92 "Wildwoods",
  93 "Spat Tower", 94 "other", 111 "Area Clear"]`, and another list
  (at `0x084AAB42`) is `[201 "Trolley Demo", 202 "Aboard Ship",
  203 "Roller Coaster", 204 "Tea Cups", 205 "End 1", 206 "R Show",
  207 "End 2", 208 "End 3"]` — minigame demos and ending labels.

### 1.2 The ladder, rung by rung

Outer menu SWITCH (n=9 @`0x0804D462`, targets
`[0x0804D48D, 0x0804D668, 0x0804D69C, 0x0804D785, 0x0804D79B, 0x0804D7B8,
0x0804DDA9, 0x0804D7BF, 0x0804DE74]`): selector 8 ("Area Clear") →
`0x0804D7BF`, the ladder MENU (9 items, above) + SWITCH n=9 @`0x0804D7C9`,
targets
`[0x0804D7F4, 0x0804D807, 0x0804D86F, 0x0804D832, 0x0804D8A3, 0x0804D8E9,
0x0804D938, 0x0804D990, 0x0804D9ED]`.

Each SWITCH target is the tail CALL sequence of one rung; execution then falls
into the *next* rung's head (SETVAR var108 + SETFLAGs + LOAD scene 10), and the
LOAD ends the script for that scene (see §1.3). The 9 word-grant routines
(`0x0804DA4F`, `0x0804DAC9`, `0x0804DB78`, `0x0804DB58`, `0x0804DBB3`,
`0x0804DBD4`, `0x0804DC19`, `0x0804DD1D`, plus one more) grant **all 86 words
exactly once** between them (verified: 71 + 15 = 86, no overlap), via
`Ham_ApplyPendingLearnedWord` (`0x0803369C`, Ghidra-confirmed: reads var118 and
sets flag word_id + 70).

Per-choice result (menu position → flags set → words granted):

| Sel | Label | Flags set | Words |
|-----|-------|-----------|-------|
| 1 | After OP | 64, 65 | 10 |
| 2 | Clear 2 | 64, 65, 67 | 24 |
| 3 | Clear 4 | 64–67 | 30 |
| 4 | Clear 3 | 64–68 | 33 |
| 5 | Clear 5 | 64–69 | 43 |
| 6 | Clear 6 | 64–70 | 52 |
| 7 | **End 1** | **64–70 + FLAG400** | 58 |
| 8 | End 2 | 64–70 + FLAG401 | 71 |
| 9 | End 3 | 64–70 + FLAG402 | 86 |

**Site 1 (`0x0804D98A`, FLAG400=1) is set only by the "End 1" choice
(selector 7).** Rung 7's head (`0x0804D96A`) sets var108=7, area flags 64–70,
and FLAG400=1, then LOADs scene 10 (world map). Note the menu's 3rd/4th items
("Clear 4"/"Clear 3", items 242/241) are swapped relative to the flag
progression — a debug-menu authoring quirk, not a decode error (the item list
itself has 242 before 241).

### 1.3 LOAD semantics (needed to read the ladder)

The LOAD handler (`0x08001DF8`, Ghidra) calls `Scene_Load` and sets a flag,
returning to the interpreter dispatch. The ladder is only coherent if LOAD ends
the current script's execution for that scene: each menu choice must run exactly
one rung's flag-sets plus the CALLs at its SWITCH target. If LOAD did not halt,
all 9 choices would fall through to the end (all flags 64–70 + FLAG400/401/402
+ all 86 words) and the 9 distinct labels would be meaningless. Confidence in
LOAD-halting: **high** (design coherence + handler shape).

### 1.4 Callers / entry

- The ladder menu is entered **only** from the outer debug menu's SWITCH
  (target[7] = `0x0804D7BF`); the single u32 reference to `0x0804D7BF` ROM-wide
  is that SWITCH table entry.
- The outer debug menu routine (`0x0804D458`) has **no script-level entry at
  all**: it is not in the hamtools walker command set, it has zero u32
  references ROM-wide, and no walker command branches to it. It can only be
  entered by native code (a debug key-combo / title-screen hook), which is not
  traceable in script and is by definition not normal play.

### 1.5 Gating / in-game conditions

To reach site 1 the player must (a) open the debug menu (native entry, not
available in normal play), (b) pick "Area Clear", (c) pick "End 1". There is no
flag/var gate inside the ladder itself — the gate is the debug menu's existence.
**Not reachable in a normal pre-Spat playthrough, and not reachable in normal
play at all.**

### 1.6 What FLAG400 means here

FLAG400/401/402 are the "Ending 1/2/3 reached" markers. Each has a debug
shortcut in the ladder *and* a real in-game setter:

- FLAG400: debug "End 1" (`0x0804D98A`) **and** the post-Spat epilogue
  (`0x080CA9F8`, var209=4, Spat Tower 7/3).
- FLAG401: debug "End 2" (`0x0804D9E7`) **and** a world-map routine
  (`0x080DC46C`, root 10.12; gated on flag440==0; also sets FLAG448=1, var127=0,
  var108=1, var15=1, then LOADs scene 1 — a post-Ending-2 return to Clubhouse).
- FLAG402: debug "End 3" (`0x0804DA49`) **and** a Sandy Bay 4/14 cutscene
  (`0x08097A4E`, root 4.14; followed by `JMP 0x0809739C`).

This parallel structure is the strongest corroboration of the debug-menu
identification: the ladder is a shortcut to the three ending states.

---

## 2. Site 2 — `0x080530C9`: unreachable block in the Clubhouse Boss room (1/2)

### 2.1 What it is

The block at `0x080530C0` (room 1/2, the Clubhouse Boss room; room entry
`0x08052900`, main loop `0x0805290A`):

```
0x080530C0  CALL 0x084AD6A0        (shared talk routine)
0x080530C5  FLAG126=1             (FLAG126's ONLY setter ROM-wide)
0x080530C9  FLAG400=1             <-- site 2
0x080530CD  SETWORDVAR var12=1
0x080530D2  JMP 0x0805290A         (back to the room main loop)
```

It sits between the Love Shot cutscene arm (`0x08052EF6`, which grants FLAG202=1
= Love Shot, triggered by menu item 7 = word 15 Hamteam, gated on var209==1 +
flag202==0 + flag441==1) and the "haven't learned that word" arm
(`0x080530D7` = CALL `0x0805EC0C`, JMP loop).

### 2.2 Reachability: none (dead code)

- **Zero u32 references** to `0x080530C0` / `0x080530C5` / `0x080530CD` /
  `0x080530D2` anywhere in the ROM.
- **Zero walker branch references** to `0x080530C0` (no CALL/JMP/BR/BRFLAG/
  SWITCH target, from any routine).
- **Not a SWITCH target**: the room's 8-item menu SWITCH (n=8 @`0x08052B6E`)
  targets `[0x08052B79, 0x08052B83, 0x08052B8D, 0x08052B97, 0x08052BA1,
  0x08052BAB, 0x08052EF6, 0x080530D7]` — the last two bracket the site block but
  neither lands on it.
- **No fall-through**: the immediately preceding command is
  `JMP 0x0805290A` @`0x080530BB` (the Love Shot arm's tail), which jumps away.
- The block is **not in the walker command set** at all.
- The room's interaction records are NULL (recl_src = 0x0), so no record can
  invoke it; the shared talk routine it CALLs (`0x084AD6A0`) returns to its own
  caller and never jumps to `0x080530C0`; the room-entry and room-setup
  routines (`0x080530E1`, `0x080530EE` → `0x08053115`, `0x080531E9`) dispatch on
  var41 and never reach it.

Confidence that site 2 is statically unreachable: **high**.

### 2.3 What it was (best reconstruction, labelled assumption)

The block sets FLAG126+FLAG400 together, and the 1/2 room-setup routine
(`0x08053115`) runs two op-0x34 commands only when **both** flag126==1 **and**
flag400==1 (`0x08053182` BRFLAG flag126, `0x0805319A` BRFLAG flag400 sense=0).
The most coherent reading is that this block is the **orphaned tail of an
earlier version of the Love Shot award**: an earlier design set FLAG126+FLAG400
on the award; the design was changed to track the post-Love-Shot state with
var41==3 / FLAG202 / FLAG685 instead, and the old block was left unreachable —
along with the room-setup branch that reads the two flags, which is therefore
also dead in vanilla play. (Assumption, labelled: the block's *function* is
inferred from its flag pair and its readers, not from a reachable execution.)

### 2.4 Callers / gating

None. No caller, no gate, no in-game event reaches it. **Not reachable in a
normal pre-Spat playthrough — not reachable at all.**

---

## 3. Corrections to the deep dive

1. **Site 2 is not in Sunny Peak scene-2 code.** It is in scene 1 (Clubhouse),
   room 1/2 (Boss room). The deep dive's scene attribution was wrong.
2. **Site 1's neighbourhood is not target-free.** The deep dive's "no CALL/JMP
   targets into its neighbourhood" was window-limited: the shared room-exit
   routine CALL `0x0804D624` (10 callers, all room-loop SWITCH "exit" arms) is
   0x266 bytes before the site, and the ladder dispatch (MENU+SWITCH at
   `0x0804D7BD`) is 0x1C9 bytes before it.
3. **The deep dive's "post-game/ending behaviour" reading of site 1 is now
   confirmed and refined:** site 1 is the debug "Area Clear" → "End 1"
   shortcut; site 3 is the real Ending-1 epilogue; FLAG401/402 are the
   Ending-2/3 markers with their own real setters (10.12 and 4.14).
4. **The live FLAG400=1 origin is now resolved** (it was left open in the deep
   dive): `test_harness/inject_var209.lua` deliberately sets VAR209=3,
   VAR207=5, and **FLAG400=1** (simulating the epilogue state). The lineage's
   FLAG400=1 came from that injection, not from any vanilla path — which is
   consistent with this trace finding no vanilla pre-Spat setter.

---

## 4. When FLAG400 matters (BRFLAG readers, brief)

The full BRFLAG flag400 census (28 sense=1, 16 sense=0) is already known and
was not redone. The readers now identifiable in the Clubhouse Boss rooms show
FLAG400 is read as a **post-Ending-1 marker** there:

- `0x08052BC1` (1/2, sense=1) → `0x08052D01`: "Oh, it's you… You know I'm
  counting on you starlets to stop all of Spat's slimy fun. Scoot! Scoot!"
  (post-Ending-1 Boss dialogue).
- `0x08052BB9` (1/2, BRFLAG flag401 sense=1) → `0x08052D51`: "Hamhaaa. It's
  so comfortable here, isn't it? Tee hee hee!" (post-Ending-2 Boss dialogue).
- `0x080500D9`, `0x08050D92`, `0x080525F6` (1/1, sense=1): FLAG400-gated Boss
  dialogue in the 1/1 room.
- `0x0805319A` (1/2 room setup, sense=0): the flag126+flag400 room-dressing
  branch (§2.3), dead in vanilla play because FLAG126 can only be set by the
  unreachable site-2 block.

So FLAG400's only in-game *effect* outside the 6/18 entry gate is post-ending
Boss dialogue — consistent with it being an ending marker, and with the
ROM-fix design leaving the gate untouched.

---

## 5. What this means for the Might-T ROM fix

The fix design (2 in-place patches + 172 bytes in verified-free 0xFF space at
`0x086CC538`: reclist + entry trampoline, var198-gated PLACE of ent 25/26 in
6/18) preserves the FLAG400 gate untouched and assumes a fresh pre-Spat run has
FLAG400==0. **That assumption is confirmed; no change to the design is needed.**

- In vanilla play the gate can only be set by the post-Spat epilogue, which a
  pre-Spat Might-T run cannot have reached. The gate therefore does exactly
  what the game intends (keep the 6/18 entry in its pre-ending state) and must
  not be bypassed.
- The two alternative setters cannot fire in vanilla play: site 1 needs the
  debug menu, site 2 is dead code.
- Caveat, outside vanilla play: anything writing RAM can set FLAG400 (this
  lineage's `inject_var209.lua` did exactly that), and then the 6/18 entry gate
  will still set var198=7 and block the lesson. That is a test-harness/cheat
  artefact, not a ROM defect; the existing live workaround (clear FLAG400
  before the 6/18 entry) covers it, and the ROM fix does not need to defend
  against it.

---

## 6. Live-probe recipe (for independent confirmation)

No live probe is strictly needed to close this question — the static evidence
(3 setters ROM-wide; 2 of them debug-only / dead; 1 post-Spat) plus the
identified injection source already account for the live FLAG400=1. If an
independent check is wanted:

1. **Fresh-game flag watch (the decisive probe).** From a fresh save, watch
   byte `0x030021A2` (bits 0/1/2 = FLAG400/401/402) through the whole pre-Spat
   playthrough. Expected: all three bits stay 0 until the post-Spat epilogue
   (7/3), where bit 0 (FLAG400) flips to 1. Any earlier flip would falsify the
   verdict — note the exact room/pc when it happens.
   One-shot Lua (do not load into the emulator as part of this static task;
   for a live run only):
   `memory.read_u8(0x030021A2, "System Bus")` logged at ~4 Hz to a file, or
   sampled on every room entry.
2. **Debug-menu confirmation (optional, debug-only).** If the debug menu's
   native entry (key combo) is ever found: open it → "Area Clear" → "End 1" →
   confirm FLAG400=1, area flags 64–70 set, var108=7, and 58 words learned.
   This confirms the ladder mapping but is not needed for the verdict.
3. **Site-2 non-entry (negative probe, optional).** In the 1/2 Boss room after
   the Love Shot award, confirm FLAG126 stays 0 (it can only be set by the
   unreachable site-2 block) — a live corroboration of the dead-code verdict.

---

## Appendix — key addresses

| Item | Address |
|---|---|
| Site 1 (FLAG400=1, debug "End 1") | `0x0804D98A` |
| Ladder rung 7 head | `0x0804D96A` |
| Ladder MENU + SWITCH | `0x0804D7BF` / `0x0804D7C9` |
| Ladder menu items | `0x084AAB4A` ("After OP" … "End 3") |
| Outer debug menu + SWITCH | `0x0804D458` / `0x0804D462` |
| Outer menu items | `0x084AAB39` |
| Word-label tables | `0x084A7840` (items < 87), `0x084AA740` (items ≥ 87) |
| Menu init (Ghidra) | `0x08008544` |
| Site 2 (FLAG400=1, dead block) | `0x080530C9` (block head `0x080530C0`) |
| 1/2 room entry / loop | `0x08052900` / `0x0805290A` |
| Love Shot arm / FLAG202=1 | `0x08052EF6` / `0x08053066` |
| FLAG126 only setter | `0x080530C5` (site-2 block) |
| Site 3 (FLAG400=1, epilogue) | `0x080CA9F8` (var209=4 @`0x080CA9F0`) |
| FLAG401 2nd setter (10.12) | `0x080DC46C` |
| FLAG402 2nd setter (4.14) | `0x08097A4E` |
| 6/18 entry FLAG400 gate | `0x080C442E` / `0x080C4436` (var198=7) |
| `Ham_ApplyPendingLearnedWord` | `0x0803369C` |
| LOAD handler | `0x08001DF8` |
