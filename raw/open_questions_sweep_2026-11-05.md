# Open-Questions Sweep — Hamtaro: Ham-Ham Heartbreak (GBA)

**Date:** 2026-11-05 · **ROM:** `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3)
**Method:** static only. No emulator, no live game state, nothing written to the repo
`xaldin31/HamHamPelago`. Script tracing with `hamtools.events.walk` /
`command_roots` + `hamtools.text.read_stream`; selective Ghidra 12.1 make-func /
decompile only (never full auto-analysis, never Gradle).
**Scripts:** `g10_common.py`, `g10_a.py`, `g10_a2.py`, `g10_a3.py`, `g10_b.py`,
`g10_c.py`, `g10_c2.py`, `g10_d.py`, `g10_e.py`, `g10_f.py`, `g10_g.py`,
`g10_h.py`, `g10_i.py`, `g10_j.py` (in `~/workspace/hamtaro/`); raw outputs
`/tmp/g10a.txt`, `g10a2.txt`, `g10a3.txt`, `g10b.txt`, `g10c.txt`, `g10c2.txt`,
`g10d.txt`, `g10e.txt`, `g10f.txt`, `g10g.txt`, `g10h.txt`, `g10i.txt`, `g10j.txt`.

**Verdict key:** RESOLVED (traced end-to-end) · BOUNDED (mechanism identified,
a defined sub-detail remains open) · UNCONFIRMED (the evidence does not settle
it statically). Traced facts are stated as facts; anything else is labelled
hypothesis.

## Conventions and one correction to prior-pass notation

- Scene/subscene written `N/M`. `VARnn` = byte var nn (`0x02003990 + nn`) unless
  marked wordVAR. `FLAGnn` = script flag nn (`0x03002170 + (nn>>3)`, bit `nn&7`).
  Op `0x0d` = RELOAD subscene, `0x0e` = LOAD scene, `0x46` = set flag,
  `0x1e` = CALL, `0x1d` = SWITCH, `0x24` = MENU, `0x41` = read tile/NPC selector
  into VAR96. VAR79 = award selector. VAR118 = pending learned word.
  Script PC `0x03002c50`, flags `0x03002170`, byte vars `0x02003990`,
  word vars `0x0201d0b0`. Area flags: 64 Clubhouse, 65 Sunny Peak, 66 Fun Land,
  67 Sandy Bay, 68 Boo Manor, 69 Wild Woods, 70 Spat Tower. Never use flags
  263/264/265 (global learn-state) as location flags.
- **VAR-numbering ambiguity — verified by raw bytes this pass, must be kept in
  mind when reading earlier reports.** The award-selector writes are index byte
  `0x79` (raw bytes at `0x08081a96`, `0x0807ea7f`, `0x0807cae5`, `0x0808d526`,
  `0x0808f220`, `0x0809522b` are all `2d 79 00 <val>`), i.e. "VAR79" is the **hex**
  index `0x79` = 121 decimal, RAM `0x02003a09`. But other VARs in prior-pass
  prose are **decimal** indices: VAR130 site `0x08086832` raw bytes
  `2d 82 00 08` (idx `0x82` = 130 decimal); VAR118 site `0x0807eae2` raw bytes
  `2d 76 00 18` (idx `0x76` = 118 decimal). Flags are decimal throughout
  (verified: raw scan for flag 391 found `0x0806c24c`). Below, the raw index
  byte is given in hex (and the RAM address for key vars) wherever it matters.
- Op `0x2d` = opcode, u16 index LE, u8 value (4 bytes); op `0x46` = opcode,
  u16 flag (decimal), u8 value; op `0x30/0x31/0x32` = u8 bank, u16 idx at +2,
  u16 value at +4, u32 target at +6 (10 bytes); op `0x33` = u8 sense, u16 flag
  at +2, u32 target at +4; op `0x07` = LZ77 load, u32 src at +1, u32 dst at +5
  (attr RAM `0x0201e2d0`); op `0x20` = 18 bytes, reclist pointer = u32 at +14;
  MENU result = 1-based position (not the item value).
- Op `0x20` record lists are **pointer tables**, not flat record arrays: the
  reclist pointer heads a list of u32 pointers into 16-byte records
  (ent u16, sel u16, shape u16, beh u16, off x/i16, off y/i16, ext u16,
  ext2 u16), terminated by a NULL pointer or by a pointed-to record with
  ent=255/sel=255. (This corrects the flat-array parse used in `g10_f.py`;
  see Q8.)

---

## Q1 — Flag 71: RESOLVED — native-only setter via the pending→area transfer; not dead

**Verdict: resolved.** Flag 71 is set **only** by native code, through the
pending-flag transfer function `0x08032b3c`, and it is consumed by the
world-map reader at `0x080cf15a`.

**Evidence.**

- Zero script writers. Walker op `0x46` census finds none; independent raw-byte
  scan for `46 47 00 <val>` finds only 4 hits with values 62, 7, 72, 72 (none
  1 or 0, all in non-script regions); raw scan for `46 47 00 00` (a clear site)
  finds nothing.
- The transfer function `0x08032b3c`, decompiled cleanly this pass
  (`/tmp/g10g.txt`):
  ```c
  void g10_08032b3c(void) {
    uVar3 = 0;
    do {
      iVar1 = Event_GetFlag(uVar3 + 0x180);      // pending flags 384..391
      if (iVar1 != 0) {
        psVar2 = (short *)(uVar3 * 4 + _DAT_08032b90);
        func_0x08008f60(uVar3 + 0x12 & 0xff, 1, 0x74,
                        (int)*psVar2, (int)psVar2[1], 0, _DAT_08032b94);
        Event_SetFlag(uVar3 + 0x180, 0);
        Event_SetFlag(uVar3 + 0x40, 1);          // area flags 64..71
        break;
      }
      uVar3 = uVar3 + 1 & 0xff;
    } while (uVar3 < 8);
    ...
  }
  ```
  The loop runs `uVar3` = 0..7: the first set pending flag 384+i is cleared
  and area flag 64+i is set. So pending **391 → area flag 71** (i=7).
  The decompile's tail is a jumptable the decompiler could not recover, but
  the flag logic is unambiguous.
- The pending flag 391 is set by script exactly once: `0x0806c24c` (=1, Sunny
  Peak 2.20, in the VAR123==3 branch; fall-through from the FLAG391 check at
  `0x0806c22b`). Its readers are only in Sunny 2.14/2.20.
- Sole consumer: op `0x33` at `0x080cf15a`, sense=0, in world-map scene 10/1
  (entry `0x080cead4`, roots `10.1`), first case of the SWITCH n=4 at
  `0x080cf135` on VAR25. If FLAG71 set → VAR29=1, JMP `0x080cf27d` (map tail:
  VAR30=0, NATIVE `0x08031501`, VAR29>=3 skips ent-26 placement, else PLACE
  ent 26 tile (14,0)). If clear → CALL `0x080cf268` (tiny stub: ops `0x3b`,
  `0x0b`, `0x40`, `0x0b`, `0x05`, RETURN), NATIVE `0x08049859`, FLAG15/14
  checks, NATIVE `0x0804a4c5`, reset VAR24–31 and VAR8 to 0, CALL `0x080cf484`
  (10/2 entry), then VAR417==1 → VAR24=5, else VAR15=10 + LOAD scene 10.
  VAR25 writers are only `=0` (`0x080cead8`, `0x080cf194`); VAR29 writers:
  `=1` at `0x080cf162` (flag71-set path) and `0x080cf026`, `=3` at
  `0x080cf0bd`/`0x080cf1f4`, `=4` at `0x080cf22c`, `=2` at `0x080cf354`.
- Ghidra xrefs to the flag-71 byte `0x03002178`: none (native code reaches the
  flag array through a base register loaded from a literal pool, so the xref
  list is expected to be empty — not evidence against the setter).

**What this means.** Flag 71 is the 8th area flag (64–71), the counterpart of
pending flag 391. The chain is: Sunny 2.20 sets FLAG391=1 → native transfer
`0x08032b3c` promotes 391→71 → world-map 10/1 reads FLAG71. It is not dead.
**Still open (minor):** which caller invokes `0x08032b3c` and when (on scene
load? per frame?); and what the 8th area *is* in game terms — the world map
has only 7 cursor destinations (1 Clubhouse … 7 Spat Tower), so flag 71 most
plausibly marks Hula Island (reached on foot, not a world-map destination),
but that is a hypothesis. Neither affects AP logic: flag 71 must stay
read-only for the randomizer, like the other area flags.

---

## Q2 — Flags 400/401/402: RESOLVED — three set-once late/post-game story-stage flags, each unlocking one Clubhouse hint topic

**Verdict: resolved.** All three are set-once, never cleared (walker census +
raw scan: no `=0` sites for any of them). Each is set by exactly one in-game
event plus one shared unlock fragment, and each unlocks one more topic in the
Clubhouse 1.1 hint menu.

**Evidence — writers.**

- Unlock fragments (`0x0804d7f9`–`0x0804da29`+, raw-decoded; 9 fragments, each
  SETVAR VAR108=cursor, area flags, LOAD scene 10, then dead-after-LOAD CALLs
  + SETWORDVAR 12/13/14). They are **stage snapshots, not cumulative**:
  frag 1 VAR108=1 {64,65}; frag 2 VAR108=2 {64,65,67}; frag 3 VAR108=3
  {64,65,66,67,68}; frag 4 VAR108=4 {64,65,66,67}; frag 5 VAR108=5
  {64,65,66,67,68,69}; frag 6 VAR108=6 {64,65,66,67,68,69,70};
  frag 7 VAR108=7 {64,65,66,67,68,69,70,**400**} (`0x0804d98a`);
  frag 8 VAR108=1 {64,65,66,67,68,69,70,**401**} (`0x0804d9e7`);
  frag 9 VAR108=1 {64,65,66,67,68,69,70,**402**} (`0x0804da49`).
- **FLAG400** writers (3):
  - unlock frag 7 (`0x0804d98a`);
  - Spat Tower 7/3 at `0x080ca9f8` (BFS 41 cmds from 7/3 entry `0x080c9a60`:
    VAR209==3 → TEXTs `0x084a14a2` "your next mission is to find those poor
    hamsters and give them the greatest gift of all…love!", `0x084a156d`
    "…As for me, I must return home… I'll be watching over you!",
    `0x084a15b9` "Now we must part. Good-bye!!", natives `0x0804aaf1`/
    `0x0804ab25`, VAR209=4, VAR207=5, FLAG400=1) — **Harmony departs after
    Spat's defeat**;
  - an un-walked Clubhouse 1.2 fragment at `0x080530c9` (CALL `0x084ad6a0`,
    FLAG126=1, FLAG400=1, SETWORDVAR var12=1, JMP `0x0805290a`).
    Its exact trigger is **still open**: no walked referrer, and a raw
    pointer scan finds no referrer to `0x080530c0` or `0x080530b2`. It sits
    in the 1.2 dispatch region immediately after the FLAG396/FLAG685 handler
    at `0x080530b2` (FLAG396=1, FLAG685=1, JMP `0x0805290a`), sharing the
    JMP back to the 1.2 main-loop return `0x0805290a`; the neighbouring
    address `0x080530d7` is a SWITCH target of the 1.2 word-menu dispatch
    (referenced from `0x08052b34`/`0x08052b63`/`0x08052b6b`). Most likely a
    specific 1.2 NPC/word interaction; the trigger is not established.
    VAR209 writers: 5@`0x080c775b` (7.1), 1@`0x080ca2b2`,
    2@`0x080ca5a9`, 3@`0x080ca932`, 4@`0x080ca9f0`, 6@`0x080cb276`
    (all 7.3). VAR207 writers: 6@`0x080c7743` (7.1), 3@`0x080c871c`,
    4@`0x080c88bc`, 1@`0x080c8fe7` (7.2), 5@`0x080ca9f4` (7.3),
    2@`0x080cc821` (9.1), 7@`0x080ce0a7` (9.4).
- **FLAG401** writers (2):
  - unlock frag 8 (`0x0804d9e7`);
  - world-map 10/12 at `0x080dc46c` (BFS 6 cmds from 10/12 entry `0x080dc450`:
    FLAG440 check → CALLs `0x080dc482`/`0x080dc4e5`/`0x080dc6da`/`0x080def46`
    → FLAG401=1, FLAG448=1, VAR127=0, VAR108=1, VAR15=1, LOAD scene 1;
    TEXT `0x084a4824` "Hey! Look! The [f1 03] is completely full! We've
    gotta go tell Harmony the good news! Let's get back to the Clubhouse!")
    — **the ending (love meter full, return to Clubhouse)**. VAR15=12
    writers (i.e. who enters 10/12): `0x080571ef` (scene 2 rooms),
    `0x080b1edc` (scene 6), `0x080cc281` (9.1), `0x080dc4df`.
- **FLAG402** writers (2):
  - unlock frag 9 (`0x0804da49`);
  - Sandy Bay 4/14 at `0x08097a4e` (BFS 108 cmds from 4/14 entry
    `0x08097380`: VAR52==0 → FLAG686/685 handling → VAR141 staging
    3→5→7→8, TEXTs `0x0848f837` "Yea! Congrats!", `0x0848f897`,
    `0x0848fa00`, `0x0848fa19` "Winning the dance competition is no easy
    task!", `0x0848fa65`, `0x0848fac3`, `0x0848fb04`, `0x0848fb16`,
    `0x0848fb21` "Your Ham-Ham Dictionary is full of Ham-Chats!",
    `0x0848fb6f`, `0x0848fbd4`, `0x0848fc23`, `0x0848fc5b`, `0x0848fc90`,
    `0x0848fcca`, NATIVE `0x0804abcd`, CALL `0x08098955`, FLAG402=1) —
    **winning the Sandy Bay dance competition (4/14, VAR141=8)**.
    VAR141 writers: 3@`0x08096194`, 5@`0x08096263`, 7@`0x08096338` (4.13),
    8@`0x08097bdd`, 1@`0x080980ae`, 2@`0x0809815b`, 4@`0x08098181`,
    6@`0x080981a7` (4.14).

**Evidence — readers.** Clubhouse 1.1 hint menu at `0x0804fb1a`–`0x0804fb95`
(nested checks; menu items are topic IDs, not word IDs): FLAG402 set →
MENU [231,232,233,234]; else FLAG401 set → [231,232,233,235]; else FLAG400
set → [231,232,235,235]; else [231,235,235,235]. So each flag unlocks one
more topic (402→234, 401→233, 400→232). Other FLAG400 readers: 1.1/1.2
(many), 6.18 (`0x080c442e`), 7.1 (`0x080c7350/66/7c`, trivial op `0x0a`/
`0x0b` toggles), 7.2, 7.3, 7.7, 9.4 (Boutique), 10.5 (`0x080d105b`).
FLAG401 readers: 1.1 only, 4 sites (`0x0804fb43`, `0x0805008c`,
`0x080507ae`, `0x08052bb9` in 1.2). FLAG402 readers: 1.1 (`0x0804fb1a`)
and 4.14 (`0x08097bf0`, sense=0 → `0x08097830`).

**What this means.** 400 = post-Spat (Harmony departed), 401 = ending (love
meter full), 402 = dance competition won. They are pure story-stage flags
with no AP-logic use; the only reason they matter to the randomizer is that
they gate hint-menu topics (see Q7). **Still open:** the exact trigger of
the 1.2 FLAG400 fragment at `0x080530c9`.

---

## Q3 — Selector 9 in Fun Land 3/14: RESOLVED — Hank & Heidi, the Ferris-wheel date couple; not an AP couple

**Verdict: resolved.** Selector 9 is the Ferris-wheel date couple **Hank &
Heidi**. It is a non-AP award (same class as sel 10 in 3/7 and sel 13 in
3/11), and the client couple map correctly has no sel-9 entry.

**Evidence.**

- Award subroutine `0x0807ea60` (CALLs `0x0807f305`/`0x0807f3b2`, JMP
  `0x0807dc99`); body at `0x0807ea75`: NATIVE `0x0804bf85`, CALL prelude
  `0x084aabe4`, **VAR79=9 at `0x0807ea7f`** (raw `2d 79 00 09`), FLAG258=1,
  CALL award `0x080d0fb0`, then Luck-E lesson subroutine `0x0807eacd`
  (FLAG94 guard, CALL `0x084aadf7`, FLAG233=1, VAR118=24 at `0x0807eae2`).
- BFS 105 cmds from 3/14 entry `0x0807dc80`: CALLs `0x0807dd42`/
  `0x0807dd6c`/`0x0807e32d`, VAR40==15→14, VAR147==5 then ==6, VAR465
  staging, entity-placement CALLs, then CALLs `0x0807ee94`–`0x0807eec7`
  (the date dialogue) → CALL `0x0807ea6f` → award. It fires from the 3/14
  entry cutscene, gated on VAR147==5/6 and VAR40 staging.
- The 13 JMP referrers into `0x0807ea60` (`0x0807e843`, `0x0807e87a`,
  `0x0807e88c`, `0x0807e896`, `0x0807e8a0`, `0x0807e8c2`, `0x0807e90f`,
  `0x0807e999`, `0x0807e9b9`, `0x0807e9d3`, `0x0807ea0f`, `0x0807ea2d`,
  `0x0807ea51`) are the Ferris-wheel/date sub-handlers (VAR147 stages,
  FLAG336/FLAG681, Yep-P/No-P menu [7,8] at `0x0807e8d8`).
- Naming evidence (texts referenced from 3/14 commands): `0x0848262f`
  "Hank, thanks for doing that… You know, I… I [love] you, too, Hank!
  Really!", `0x0848267c` "So, will you… be my girlfriend?",
  `0x084826a5` "…You oaf… I thought that I already was your girlfriend.",
  `0x08482711` "A new love has been born!", `0x08482757` "Thanks to you,
  Heidi and I are the best couple EVER!"; earlier date texts: "my date
  can't seem to speak. He just trips over his tongue…", "the Ferris wheel
  isn't moving", "My guy is very shy, and not good with words".
  3/14 main loop: PLAYERLOOP `0x0807dca1`, SWITCH n=9; op `0x20` at
  `0x0807de65` with recl_src=0. VAR147 writers: 1@`0x0807dd51`,
  2@`0x0807e161`, 3@`0x0807e6f2`, 7@`0x0807e7b4` (3.14), 6@`0x0807f9af`,
  5@`0x0807f9b8` (3.15), 3@`0x080817f7` (3.17), 4@`0x08082ffc`/
  `0x080832ba` (3.18).
- No clean resolution flag (FLAG258 shared; FLAG336 single-write at
  `0x0807e8be` is in a VAR147>=3 handler; FLAG681 is a toggle at
  `0x0807ea32`–`0x0807ea48`).

**What would resolve it if still open:** nothing needed — the pair is named
in the award's own dialogue. (Live verification of the date sequence would
only confirm the static trace.)

---

## Q4 — Exit-menu item 95 / `0x0804e2fc`: UNCONFIRMED by decompile; strong circumstantial case for Boutique Ham (scene 9)

**Verdict: unconfirmed by decompile (bounded).** The cleaner decompile was
not achievable: the region `0x0804d7ce`–`0x0804dbd0` mixes script fragments,
tables and native code, and the earlier make-func created a bogus merged
"function" that cannot be repaired by make-func alone. The circumstantial
case for Boutique Ham is now much stronger, but it remains an inference.

**Evidence — why the decompile fails.**

- `function_info("0x0804e2fc")` reports `exit_dest2 @ 0804e2fc (thumb),
  1038 bytes`, no callers, no callees. (Native xrefs are empty because the
  callers are script CALLs, which Ghidra does not see — expected, not
  evidence against the routine.)
- Re-decompiling `0x0804e2fc` and decompiling `0x0804e144` (the branch target
  seen in the garbled decompile) both produce the identical garbage: the
  decompiler removes unreachable blocks all over `0x0804d7ce`–`0x0804dbd0`
  (including the unlock-fragment script region `0x0804d7f9`–`0x0804da29`)
  and ends in `UNRECOVERED_JUMPTABLE` at `0x0804dbd0`. Both "functions"
  cover the same merged region.
- `disassemble` from `0x0804e280` snaps to `0x0804e2fc` and lists bytes that
  are plainly script opcodes as Thumb (`41 01` = op `0x41` selector read;
  `1e e7` = op `0x1e` CALL), then "jumps" to `0x080507c4` (the hint chain —
  script data) and to `0x080e3d4c`/`0x080e3d5c` (unrelated native code).
  The listing is incoherent and unusable.
- Raw bytes at `0x0804e2fc` (`41 01 60 00 b5 2c 00 03 1e e7 eb 04 08 52
  01 1c e5 1a 01 08 18 01 00 00 00 08 90 f3 00 02 1c 25 1b 01 08 05 00 01
  00 2c ec 04 08 1c 25 1b 01 08 00 00 03 00 3f ec 04 08 1c 21 1b 01 08 56
  ec 04 08 1c 21 1b`) contain repeated `1c 25 1b 01 08` / `1c 21 1b 01 08`
  patterns — table-like, not a clean Thumb prologue (`push {..,lr}`) at
  `0x0804e2fc`. The true function boundary, if one exists at this address,
  lies elsewhere and was not recovered.

**Evidence — the circumstantial case (new this pass).**

- `0x0804e2fc` is called from **~120 script sites** spanning the whole ROM
  (`0x0804f031` through `0x080cd9de`, Clubhouse through Spat Tower) — a
  universal exit-destination routine, not a Fun-Land-only one.
- The 1.2 exit-menu dispatch is decisive structurally. SWITCH n=4 at
  `0x08052968` (after SEL=VAR96 at `0x08052965`) has targets:
  `0x0805297f` = **LOAD scene 1** (Clubhouse hub — the current scene's
  hub), `0x08052981` = **CALL `0x0804e2fc`**, `0x0805298b` = JUMP
  `0x0805290a` (cancel/back), `0x08052990` = **LOAD scene 10** (world map).
  The Fun Land shared exit menu `0x0806f3b1` has the same 4-way shape
  (VAR96=1 → LOAD 3 hub; =2 → CALL `0x0804e2fc`; =3 → cancel; =4 → LOAD 10).
  So in every room's exit menu, `0x0804e2fc` is the one travel destination
  that is neither the current-scene hub nor the world map.
- Scene 9 (Boutique Ham) is the only scene that fits that role: the one
  shared destination reachable from all areas besides the world map.
- **Correction to the earlier report:** direct LOAD scene 9 does *not*
  appear only in 3/1 (`0x0806fd9f`) and 3/18 (`0x080833b4`). There are **13**
  direct LOAD scene 9 sites: `0x0805a1cc`, `0x08063d21`, `0x0806fd9f`,
  `0x080833b4`, `0x08090d05`, `0x08098e61`, `0x0809d9ee`, `0x080b112c`,
  `0x080c16bb`, `0x080c60e7`, `0x080c7c2e`, `0x080c84a1`, `0x080c9e27`.

**What would resolve it.** (a) Manual boundary analysis: scan backwards from
`0x0804e2fc` for the real Thumb prologue/epilogue (`push {..,lr}` /
`pop {..,pc}` / `bx lr`) and cross-check each candidate against the
script-fragment map, then decompile only the verified function. (b) A live
test (out of scope for this static pass): open any room's exit menu, pick the
2nd option, and see where the game lands. Until one of those is done, the
Boutique Ham identity stays an inference — a strong one, but an inference.

---

## Q5 — The 4/5 + 4/6 attr blobs: RESOLVED as to what they are; they do NOT change the award conclusions

**Verdict: resolved** (blob identity, tile selectors, and the no-effect-on-awards
conclusion). One sub-detail stays **bounded**: the exact semantics of the
small-value cells (see below).

**Method correction.** Only op `0x07` sites with dst = attr RAM `0x0201e2d0`
are attr blobs. The first pass (`g10_c.py`) inventoried op `0x06` sites
broadly; most of those are graphics loads, not attr maps. Corrected in
`g10_c2.py`. Scene-wide attr-blob list includes 4/1 `0x0831efb0`, 4/2
`0x08321c38`, 4/3 `0x083242c0`, 4/4 `0x08326ed8`, 4/5 (4 sites below), 4/6
`0x0832eb58`, 4/7 `0x08332ef8`, 4/8 `0x08336e5c`, 4/9 `0x08339f90`, 4/10 (2),
4/11 (several), 4/12 (2), 4/13 `0x08347a0c`, 4/14 `0x0834a47c`, 4/15
`0x0834d214`.

**Evidence — 4/5 (entry `0x0808c7f0`).** Loader routine at `0x0808dce7`.
Always loads base blob `0x0832aa40` (declared/decompressed 2208 bytes =
1104 u16 = 23 rows × 48 cols). If VAR133>=4: (FLAG404=0, FLAG405=0) → load
`0x0832ab5c`; (404=0, 405=1) → `0x0832ad00`; (404=1, 405=0) → `0x0832ac2c`;
(1,1) → no patch. Each variant is 1536 bytes = 768 u16 = 16 rows × 48
(overwrites the top 16 rows of the base map; rows 16–22 keep base values).
- Base Tile-A selectors (0x0400 bit, stride 48): ONLY sel 1 — vertical strip
  col 37, rows 10–20 (11 cells). Variants: same sel-1 strip, rows 10–15
  (6 cells). 0xF000 cells: 67 in base (a diagonal/boundary wall pattern:
  row 0 cols 17–29, narrowing down to row 21 cols 30–39); variants have
  133/109/71 × 0xF000. Small values: `2` at row 3 cols 18–27 (10 cells),
  `5` at rows 10–12 cols 12–15 (12 cells).
- 4/5 main loop PLAYERLOOP `0x0808c80c`, SWITCH n=6 (`0x0808c833`): sel 1 →
  `0x0808cab1` (NATIVE + FLAG10 check → RELOAD 4, exit to 4/4); sels 2–6 →
  word menus [1,2,3,4] (NPC interactions). op `0x20` at `0x0808c9e7` has
  recl_src=0, coll=`0x0201e2d0`.
- Loader CALLers: `0x0808c9e1` (setup), `0x0808cbf7` (the FLAG404-setting
  handler), `0x0808cdf7`. NPC-placement routine just before the loader
  (`0x0808dbd9`+) branches on VAR133 (2/3/>=4) and FLAG258/VAR41 to place
  ent 25/26/27 at different tiles; FLAG404/405 gate ent 25 at (15,6) and
  ent 27 at (15,3).
- FLAG404: sole writer `0x0808cbb4`=1 (in the sel-3 word-menu item-2
  (Hif-hif) handler at `0x0808cba7`: CALL `0x084ad6a0`, FLAG404=1,
  FLAG166=1, FLAG475=1, item grant VAR9=12 with TEXT `0x0846c644`
  "You got [v2][f6 ff]!", CALL `0x0808dce7` to reload the attr map);
  readers only in 4/5 (`0x0808cbac`, `0x0808dc8f`, `0x0808dcfa`).
  FLAG405: sole writer `0x0808cc13`=1 (handler at `0x0808cc01`: CALL
  `0x084ad341`, CALL `0x084ad6a0`, FLAG405=1, FLAG178=1, PLACE ent 8
  tile (0,0), item grant VAR9=24, TEXT `0x0846c644`); readers only in 4/5
  (`0x0808cc0b`, `0x0808dca5`, `0x0808dd02`, `0x0808dd14`).
  So flags 404/405 are 4/5-local NPC item-grant flags that select the
  post-award attr variant.

**Evidence — 4/6 (entry `0x0808de04`).** Single blob `0x0832eb58` at
`0x0808e10a` (declared 4609 bytes = 2304 u16 = 48 rows × 48 + 1 trailing
byte). Tile-A sel 1: block rows 36–38, cols 3–39 (111 cells); sel 2: block
rows 10–35, cols 38–41 (104 cells). 0xF000 cells: 1147 (rows 0–8 and 39–47
are solid 0xF000 — top/bottom wall bands; the room occupies rows 9–38).
Small values: `3` (row 10 cols 22–37; row 16 cols 16–19), `7` (rows 12–15
col 26/36; rows 18, 20–24), `6` (row 16 cols 13–15), `4` (rows 17, 20–24),
`5` (rows 19, 22–24, 26). Main loop PLAYERLOOP `0x0808de19`, SWITCH n=8
(`0x0808de47`): sel 1 → `0x0808e25b` RELOAD 4; sel 2 → `0x0808e271`
RELOAD 7; sels 3–8 NPC word menus / VAR137 quest handlers (sel 6 handler
at `0x0808e34f` branches on VAR133/VAR137; sel 7 at `0x0808eb2c` has
5-item menu [1,2,3,4,10]). op `0x20` sites `0x0808e11b`/`0x0808e132`,
recl_src=0.

**Evidence — 4/4 blob (for Q6 context).** Blob `0x08326ed8`, 4609 bytes =
2304 u16 (48 rows × 48). Tile-A sel 1: rows 0–20, cols 38–41 (84 cells);
Tile-A sel 3: rows 12–20, cols 0–1 and 46–47 (36 cells); Tile-A sel 10:
rows 17–20, cols 12–21 (16 cells, U-shape); Tile-B sel 2: row 46, cols
2–39 (38 cells). 0xF000: 1336 cells. Small values: 4 (1 cell), 5 (12),
6 (12), 9 (22), 12 (12), plus 0x8000 (3), 0x4000 (4), 0xC000 (37),
0x0100 (1).

**Conclusion — no change to the award conclusions.** The blobs encode only
tile exits (4/5: sel 1 → 4/4; 4/6: sel 1 → 4/4, sel 2 → 4/7) plus
wall/small-value cells. Both awards are **entry cutscenes** (4/5 gated
VAR133==3, 4/6 gated VAR137==5) that run before the main loop ever reads
the attr map, and the 4/5 variants apply only when VAR133>=4, i.e.
**post-award**. Nothing in either blob contradicts or alters the earlier
award conclusions.

**Bounded sub-detail — small-value cell semantics.** The small values
(2/3/4/5/6/7 in 4/5 and 4/6; 4/5/6/9/12 in 4/4) form coherent shapes
(strips and blocks) and match the pattern from the 4/1 patches, where
values 0x1/0x6/0x7/0x8/0xb/0xc were read as selectors 1/6/7/8/11/12.
**Hypothesis (not proven):** small values are tile selectors without the
0x0400 bit (the 0x0400 bit then marks a different trigger type, e.g.
ACTION vs AUTO). Under that reading, 4/4's tile sels would be 1, 2, 3, 4,
5, 6, 9, 10, 12 — consistent with its SWITCH n=14, with sels 7, 8, 11, 13
left to NPC records and sel 14 to the one NPC record found (see Q6).
The 4/6 48-row assumption rests on the 48-col stride validated for 4/1
(default blob `0x0831efb0`, 3456 B = 36 rows × 48, sels 2/3/4/5 matching
the live dump) and 4/2 (`0x08321c38`, 3168 B = 33 rows × 48, sels 1/2/3).
**What would resolve it:** a live attr-map dump while standing on a
small-value tile (out of scope for this static pass), or finding the
native tile-selector reader and its bit tests.

---

## Q6 — The 4/4 trigger for the VAR137=5 Sea Captain farewell cutscene: RESOLVED (trigger chain traced)

**Verdict: resolved** at the script level. The trigger is a two-talk sequence
with the Sea Captain plus a gift, with defined VAR/flag prerequisites.

**Evidence — the full chain** (BFS 68 cmds from 4/4 entry `0x0808aa80`):
entry CALLs `0x0808ae10`/`0x0808ab6c` → PLAYERLOOP `0x0808aaae` → VAR96==0
→ SWITCH n=14 (`0x0808aadc`) sel 9 → `0x0808b346` (the Sea Captain NPC
handler) → CALL `0x084a9eee` → MENU count=6 items [1,2,3,4,10,48] =
Hamha, Hif-hif, Tack-Q, Digdig, Lookie, Heyhoo → **menu item 6 = Heyhoo
(word 48)** → `0x0808b3ac`: CALL `0x084af9ae`, VAR135 gates, coords, CALL
`0x084acca7`, FLAG675 gate, TEXT `0x0848874c` "Sorry to keep you
landlubbers ashore! Shall we shove off?", FLAG174 gate, TEXT `0x0848879a`
"Hm? By the by, I hear gale force talk of somethin' 'orangeish!'…",
MENU count=5 items [49,0,7,50,0] = Fussfuss, (0), Yep-P, Ta-Dah, (0) →
**item 4 = Ta-Dah (word 50, showing the gift)** → `0x0808b4b6`: CALL
`0x084afa78`, VAR9=20, TEXT `0x084888dc` "Wha..? Hey, there! That's the
missis and my [f6 ff], isn't it?!?", FLAG174=0, CALL `0x08090eac`, TEXT
`0x0848891a` "I've got to give this to the missis.", CALL `0x08090f05`,
TEXT `0x08488940` "She'll be speechless!… Pack up the sails… I think I'm
gonna stop by and drop in on the missis for a while!… I appreciate all
you've done, mateys!" → JUMP `0x0808c34b` → farewell tail: TEXT
`0x08488a58` "Hey, you two! I'm gonna go drop in on the missis for a
spell! I appreciate all you've done, mateys!", VAR139=3, VAR135=4,
**VAR137=5** (at `0x0808c34b`–`0x0808c353`), then RELOAD 6.

**Correction to an earlier in-conversation reading:** the menu item that
fires the farewell is item 6 **Heyhoo**, not item 5 Lookie — the BFS path
goes through SWITCH target 6 (`0x0808b3ac`); target 5 (`0x0808b374`,
Lookie) instead does entity placement + RELOAD 17.

**Evidence — prerequisites.**

- **VAR135 ∈ {1,2,3}** (must not be 0 or 4): at `0x0808b3b1`/`0x0808b3bb`,
  VAR135==0 or ==4 → `0x0808b5da`, JMP back to the main loop. VAR135=2 is
  set by the sel-8 handler `0x0808b0c5` (CALL `0x084a9eee`, MENU [1,2,3,4],
  item 1 Hamha → CALL `0x084ad5f5`, CALL `0x084b7c49`, TEXT `0x08488b42`,
  VAR135=2 at `0x0808b0fe`, then a Yep-P/No-P menu [7,8]) — i.e. **talk to
  the captain once first (sel 8, Hamha)**, then talk again (sel 9).
  VAR135 writers: 2@`0x0808b0fe` (4/4 sel-8 handler), 4@`0x0808c34f`
  (farewell itself), 5@`0x0808f0d6` (4/6 award), 3@`0x0808090d70` (4/8),
  1@`0x0808099368` (4/15). VAR137 writers: 5@`0x0808c353` (farewell),
  2@`0x0808e4bd`, 4@`0x0808e507`, 2@`0x0808e60d`, 2@`0x0808e68b` (4/6),
  6@`0x0808f0d2` (4/6 award), 3@`0x080809936c` (4/15). VAR139 writers:
  3@`0x0808c34b` (farewell), 1@`0x080906bf`, 2@`0x080906dc`,
  3@`0x08090d74` (4/8).
- **FLAG174 = 1 required** (the gift must be held): at `0x0808b440`,
  FLAG174 clear → `0x0808b536`, the non-farewell tail (ent 21 placement,
  TEXT `0x08488786` "OK! Anchors aweigh!", RELOAD 8). FLAG174 writers:
  =1 at `0x0809617f` (4/13 — the gift is obtained there), =0 at
  `0x0808b4cd` (consumed by the farewell itself) and `0x08090d45` (4.8).
  Readers: `0x0808b440` (4.4, sense=0) and `0x08090d2a` (4.8, sense=1).
  The other gift-menu items lead to the non-farewell tail: item 1
  Fussfuss → `0x0808b486` (TEXT `0x08488814`), item 3 Yep-P →
  `0x0808b49e` (TEXT `0x0848889a`); both JMP `0x0808b536`.
- **FLAG675 is NOT a hard gate** (refinement this pass): at `0x0808b3e6`,
  BRFLAG FLAG675 sense=1 → `0x0808b3f3`; fall-through CALLs `0x0808c1df`
  (`0x0808b3ee`) and then reaches `0x0808b3f3` anyway (PLACE ent 21 tile
  (11,0)). So FLAG675 set only skips the placement CALL `0x0808c1df`.
  FLAG675 writers in 4/4: =1 at `0x0808ae38` and `0x0808c21d`; =0 at
  `0x0808aeed`, `0x0808af07`, `0x0808af21` (sel 1/2/3 handlers),
  `0x0808b2ea`, `0x0808c242`, `0x0808c39a` (farewell tail). It is also
  written in 1.4, 5.4, 7.x and elsewhere — a shared flag, not a 4/4-local
  gate.
- 4/4 entry prologue: VAR135==3 → `0x0808c247`; VAR136==4 → `0x0808aaa3`
  → VAR133==4 → `0x0808c3df` (VAR136=5, FLAG673=1).
- Op `0x20` at `0x0808ad26` (raw: `20 0a 0d 00 00 01 40 01 20 01 d0 e2
  01 02 9c 28 0e 08`): ents [10,13], lim1 0x0140, lim2 0x0120,
  coll=`0x0201e2d0`, recl_src=`0x080e289c`. The reclist at `0x080e289c`
  is a pointer table `[0x080e288c, NULL]` holding a **single** record:
  ent 22 → sel 14, shape 0, beh 0, off (20,148), ext 16, ext2 0
  (record bytes at `0x080e288c`: `16 00 0e 00 00 00 00 00 14 00 94 00
  10 00 00 00`). The neighbouring bytes (`0x080e2880`: pointers
  `0x080e2860`, `0x080e2870`, NULL) belong to a different reclist.

**Bounded sub-detail.** The sel-9 NPC is identified as the **Sea Captain**
from the handler's dialogue (his voice, the pier, the missis, the
anniversary gift), not from the record list — the 4/4 reclist contains
only ent 22 → sel 14, so the tile/entity that yields sel 9 is not
established from the records, and the record's field semantics (notably
ext2=0 and the large Y offset 148) are not fully understood. What would
resolve it: a live check of which tile/entity yields sel 9 in 4/4 (out of
scope for this static pass).

---

## Q7 — The hint system's host NPC: RESOLVED — the sleepy hamster in the Clubhouse (1.1)

**Verdict: resolved.** The hint system lives in Clubhouse 1/1, hosted by the
sleepy hamster NPC, reached via main-loop sel 10 → word menu item 1
(Hamha).

**Evidence.**

- BFS 30 cmds from 1/1 entry `0x0804ef60` to the hint chain `0x080507c4`:
  entry → CALL `0x08050eed`, CALL `0x08050ef6`, SEL=byteVAR56, SWITCH n=4
  → CALL `0x08051a8f` (promotion ladder), VAR96>=3 check, PLAYERLOOP,
  VAR96==4/2/3/5 dispatch, SWITCH n=15 → **sel 10 → `0x0804f537`** →
  VAR18=19, VAR56>=1 → `0x0804f56c` → CALL `0x08051d0f`, VAR56==3/4
  → `0x0804f5b1` (a different 1-item menu [72] path) — otherwise the
  4-item word menu [1,2,3,4] at `0x0804f58b` → SWITCH n=4 → **item 1
  (Hamha) → `0x08050690`** → CALL `0x084ad602`, CALL `0x084ac612`, CALL
  `0x084b3db5`, TEXT `0x0846d66a`, CALL `0x080519b6`, JMP `0x080507ae` →
  BRFLAG FLAG401 sense=1 → `0x0805266d` (else fall through) → CALL
  `0x084b3db5`, TEXT `0x0846e09c`, then the flag checks of the chain head
  at `0x080507c4`.
- The greeting TEXT `0x0846d66a` identifies the speaker: "…[wait-anim]
  Aaaahhh… Hamhaaaa… You need something? Zzz…zzz…". The other menu-item
  texts in the same handler confirm the sleepy hamster: item 2 →
  `0x0846d63f` "Yaaaawn… I was having…such a good dream…", item 3 →
  `0x0846d6a9` "…", item 4 → `0x0846d631` "Hmm…wha…zzzz…". The hint-menu
  prompt is TEXT `0x0846e09c` "What do you want to talk about?", and every
  hint TEXT uses callback `0x34` and ends "[callback 1b]Zzz…zzz…" (e.g.
  `0x0846e3ac` "Maybe Spat just wants a friend for himself…",
  `0x0846e861` two Pashminas/Elder Ham, `0x0846f5ce` spoon on Sunny Peak,
  `0x0846f792` strong enemies' weak spots, `0x0846e7c4` "tell the captain
  that his wife is worried"); the exit text is `0x0846e0be` "So sleepy…
  yaaaawn… Zzz…zzz…".
- Chain head at `0x080507c4` (zero direct referrers — entered by
  fall-through inside this handler): flag checks in order FLAG70 →
  `0x080508af` (7-item menu), FLAG69 → `0x08050880` (6-item), FLAG68 →
  `0x08050855` (5-item), FLAG66 → `0x0805082e` (4-item), FLAG67 →
  `0x0805080b` (3-item), else 2-item menu at `0x080507f2`. Menus:
  [88,221], [88,238,221], [88,238,89,221], [88,238,89,91,221],
  [88,238,89,91,92,221], [88,238,89,91,92,93,221]; SWITCH targets
  `0x08051dbd`, `0x08052178`, `0x08051ea0`, `0x08052328`, `0x0805246a`,
  `0x080525c8`, exit `0x080508e2` (CALL `0x084b3db5` + TEXT `0x0846e0be`
  + JMP `0x080508f5` → JMP `0x0804ef8e`). Each topic target is a large
  multi-text dispatch (topic 1 at `0x08051dbd` spans to `0x080527b7`,
  gated on FLAG270, VAR125, VAR107, FLAG399, FLAG235, etc.); tail
  `0x080527b7` JMPs back to `0x080507b6` (re-show menu) or `0x080508f5`.
  Menu items 88/238/89/91/92/93/221 are hint-topic IDs, not word IDs
  (words max 86). CALL `0x084b3db5` referrers include `0x0805069a`,
  `0x080506d5`, `0x08050701`, `0x08050723`, `0x08050778`, `0x080507b6`
  (just above the chain) plus the six topic targets, `0x080508e2` and
  `0x0805266d`.
- The code above the chain (`0x08050480`–`0x080507c4`) is the same 1.1
  handler's other word-menu items: repeated lesson-grant blocks
  (VAR118=83/75/85 with FLAG233=1, FLAG686 checks, TEXT `0x0846c67d`),
  confirming the handler is a multi-purpose NPC interaction, not a
  dedicated hint room.
- Note: the hint path requires VAR56>=1 **and** VAR56∉{3,4} (VAR56==3/4
  sends sel 10 to the 1-item menu [72] at `0x0804f5b1` instead).

**What would resolve it if still open:** nothing needed — the host NPC,
room, selector, menu item and greeting text are all traced. (A live check
could confirm which tile the sleepy hamster occupies in 1/1, but the
script identity is settled.)

---

## Q8 — The 4/12 Pashmina award's exact menu/NPC entry: CONFIRMED, no contradictions

**Verdict: resolved (confirmed).** The earlier solution stands unchanged,
with the record-list parse corrected (pointer table, not flat array).

**Evidence.**

- Menu items at `0x08095b34` re-verified from raw bytes: **[1,2,3,4,44,0]**
  (Hamha, Hif-hif, Tack-Q, Digdig, Tuggie, 0). Raw dump `0x08095a90`–
  `0x08095b80` shows the pointer `0x08095b10` at `0x08095b30` followed by
  the menu items at `0x08095b34`.
- BFS 226 cmds from 4/12 entry `0x08094170` → award `0x080951a4`: CALLs
  `0x08095562`/`0x080955e0`, PLAYERLOOP, VAR96==0 → SWITCH n=6
  (`0x080941a9`) sel 4 → `0x0809438c` (VAR18=22; VAR429==2 → skip; FLAG312
  set → skip; CALL `0x084a9eee`) → MENU → SWITCH n=6 sel 5 (item 5
  Tuggie, word 44) → `0x08094a5d` (entity placement, TEXTs `0x0848d6e8`
  "Ookwee?", `0x0848d1ac` "Hey! You want us to [word 44] on Penelope?!")
  → CALL `0x08094d41` → long cutscene (TEXTs `0x0848d1d3`,
  `0x0848d256`, `0x0848d27d`, `0x0848d28a`, `0x0848d2aa`, `0x0848d2ef`,
  `0x0848d33e`, `0x0848d369`, `0x0848d37b`, `0x0848d3b0`, `0x0848d3b9`,
  `0x0848d410`, `0x0848d44f`, `0x0848d45f`, `0x0848d470`, `0x0848d4c1`,
  `0x0848d4d1`) → fall-through into award at `0x080951a4`: CALL
  `0x084ad0d3`, FLAG386=1 (`0x080951b8`), FLAG684=0, **FLAG312=1
  (`0x080951c0`)**, VAR52=6, VAR424=0, TEXTs `0x0848d4f9`/`0x0848d523`,
  FLAG641=0, VAR429=3, FLAG695=1, **VAR79=5 at `0x0809522b`** (raw
  VAR[121]=5), FLAG258=1.
- **Record list corrected.** The reclist pointer `0x08095b20` heads a
  **pointer table of 5 pointers** — `[0x08095ad0, 0x08095ae0, 0x08095af0,
  0x08095b00, 0x08095b10]` — into the record array at `0x08095ad0`:
  - `0x08095ad0`: ent 19, sel 3, shape 1, beh 0x2 (physical), off (8,8),
    ext 32, ext2 16
  - `0x08095ae0`: ent 19, sel 3, shape 1, beh 0x0 (ACTION), off (4,4),
    ext 20, ext2 20
  - `0x08095af0`: ent 22, sel 4, shape 1, beh 0x2 (physical), off (8,8),
    ext 32, ext2 16
  - `0x08095b00`: ent 22, sel 4, shape 1, beh 0x0 (ACTION), off (20,4),
    ext 36, ext2 20
  - `0x08095b10`: ent 255, sel 255 (sentinel)
  This confirms pass 2's claim exactly: ent 19 → sel 3 (ACTION rect off
  (4,4) ext 20/20); ent 22 → sel 4 (ACTION rect off (20,4) ext 36/20).
  The earlier flat-array parse in `g10_f.py` was misaligned and is
  superseded by this decode.
- FLAG312: sole writer `0x080951c0`=1; readers `0x080942fb`,
  `0x0809439a` (sense 1, 4.12), `0x0809584d` (sense 0, 4.12),
  `0x08096845` (sense 1, 4.13). FLAG386: sole writer `0x080951b8`; sole
  reader `0x08051a8f` (promotion ladder, 1.1). VAR429 writers in 4.12:
  0@`0x0809557a`, 1@`0x08095583`, 2@`0x0809558c`, 3@`0x08095219`
  (award), 1@`0x08095396`; VAR52 writers: 5@`0x08091fec` (4.9),
  4@`0x08092a4f` (4.10), 3@`0x08093474` (4.11), 6@`0x080951c4` (4.12
  award), 1@`0x08097b32`, 2@`0x08097f9a` (4.14). op `0x20` at
  `0x0809594a` uses recl_src `0x08095b20`; the second op `0x20` at
  `0x0809596a` uses recl_src=0.

**What would resolve it if still open:** nothing needed — nothing
contradicts the solution; the menu, the ent-22 record, the fall-through
and the award writes are all re-verified.

---

## Summary table

| Q | Question | Verdict | Headline |
|---|----------|---------|----------|
| 1 | Flag 71 setter/consumer | **Resolved** | Native-only setter: transfer fn `0x08032b3c` promotes pending 391 → area 71; consumer is world-map 10/1 reader `0x080cf15a`. Not dead. |
| 2 | Flags 400/401/402 | **Resolved** | Set-once story-stage flags: 400 = post-Spat (Harmony departed, 7/3 `0x080ca9f8`), 401 = ending / love meter full (10/12 `0x080dc46c`), 402 = dance competition won (4/14 `0x08097a4e`). Each unlocks one Clubhouse hint topic. One sub-detail open: trigger of the 1.2 FLAG400 fragment `0x080530c9`. |
| 3 | Selector 9, Fun Land 3/14 | **Resolved** | Hank & Heidi, Ferris-wheel date couple; Luck-E coupled; no clean flag; not an AP couple. |
| 4 | Exit-menu item 95 / `0x0804e2fc` | **Unconfirmed** (bounded) | Cleaner decompile not achievable (merged function over mixed script/table/native region). Strong circumstantial case for Boutique Ham (scene 9): ~120 call sites in every scene; 1.2 exit menu shape [LOAD 1, CALL `0x0804e2fc`, cancel, LOAD 10]; 13 direct LOAD scene 9 sites (correcting "only 3/1 and 3/18"). |
| 5 | 4/5 + 4/6 attr blobs | **Resolved** | Blobs are per-room attr maps; Tile-A exits only (4/5 sel 1 → 4/4; 4/6 sel 1 → 4/4, sel 2 → 4/7); 4/5 variants load only post-award (VAR133>=4, flags 404/405 set by NPC item-grant handlers). Awards unchanged. Small-value cell semantics bounded (hypothesis: bare tile selectors). |
| 6 | 4/4 Sea Captain farewell trigger | **Resolved** | Sel 9 → word menu item 6 Heyhoo → gift menu item 4 Ta-Dah → farewell tail `0x0808c34b` (VAR137=5). Prerequisites: VAR135 ∈ {1,2,3} (set to 2 by sel-8 Hamha talk), FLAG174=1 (gift, set in 4/13 `0x0809617f`); FLAG675 only skips a placement CALL, not a hard gate. Correction: Heyhoo, not Lookie. |
| 7 | Hint-system host NPC | **Resolved** | Sleepy hamster, Clubhouse 1/1, main-loop sel 10 (`0x0804f537`, VAR18=19, VAR56>=1 and ∉{3,4}) → word menu item 1 Hamha → greeting TEXT `0x0846d66a` → hint chain `0x080507c4`. |
| 8 | 4/12 Pashmina award entry | **Resolved** (confirmed) | Menu [1,2,3,4,44,0]; ent 22 → sel 4 (ACTION rect off (20,4) ext 36/20) via pointer-table reclist; item 5 Tuggie → cutscene `0x08094d41` → fall-through award `0x080951a4` (FLAG386=1, FLAG312=1, VAR79=5). |

## Notes for the randomizer (decisions NOT taken here — nothing was written to the repo)

- FLAG312 (couple 5, Pashmina/Penelope) and FLAG326 (Flower Waltz 513)
  remain single-write candidates pending a user decision (open decision h
  and its sibling); this sweep confirms FLAG312's sole writer and readers
  but does not resolve the decision.
- Flags 400/401/402 and flag 71 stay read-only for AP logic (story-stage /
  area flags, not progression).
- Selector 9 (Hank & Heidi) needs no client change — correctly ignored as a
  non-AP award.
- The Q4 Boutique Ham inference must not be encoded as a travel destination
  until the decompile or a live test confirms it.
- The Q5 small-value-selector hypothesis must not be encoded as tile logic
  until the native tile-selector reader is found or a live attr dump
  confirms it.
