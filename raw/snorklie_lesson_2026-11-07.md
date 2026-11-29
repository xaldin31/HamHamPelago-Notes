# Snorklie word lesson — static trace (2026-11-07)

Static only. No emulator, live state, repo, or ROM touched. Method: hamtools
events walker (`g11_lib.py`: `events.walk`, `command_roots`, `dfs`, `linear`,
`decode`) + Capstone Thumb disassembly + raw-byte census, same method as
`lesson613_2026-11-06.md`, `hamscope_trigger_2026-11-07.md`,
`flag390_entry_2026-11-06.md`, `tadah_flag173_2026-11-06.md`.
Probes: `snorklie_a.py` … `snorklie_s.py` in `~/workspace/hamtaro/`.
Base ROM: `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`.

## Verdict (TL;DR)

**Snorklie (word 21, flag 91) is taught in Sandy Bay 4/12, as the tail of the
Pashmina/Penelope couple-5 reunion cutscene.** It is not a standalone lesson
site. The trigger is **SEL=3 (entity 19, Pashmina/Penelope)** → 6-item menu →
**item 5 = Tuggie** → reunion cutscene → couple award (FLAG312=1, VAR79=5) →
Snorklie lesson (FLAG91=1). Gates: FLAG312==0, var429!=2 (automatically true
pre-award), FLAG91==0 for the lesson part, and **Tuggie must be learned
(FLAG114=1)** for item 5 to be selectable. Route from 6/14: world map →
Sandy Bay 4/1 → 4/2 → 4/3 → 4/4 → 4/8 → 4/9 → 4/12. Once learned, Snorklie
is the remaining wait-handler item to test in the 6/14 SEL=7 menu for FLAG390.

## 1. Lesson site

- **Room: Sandy Bay 4/12** (scene 4, subscene 12). Entry function
  `0x08094170`; scene-4 subscene table entry at `0x08466dc0`
  (`entry_fn=0x08094170`, `data_ptr=0x084a6c1c`). Table base `0x08466d00`,
  20 entries (4/0–4/19; 4/18, 4/19 are scene-0 stubs).
- **SETVAR var118=21 at `0x080953d3`** — the sole walker-confirmed code site.
  Raw scan for bytes `2d 76 00 15` found exactly two hits: `0x0804dba5`
  (inside a data table of SETVAR var118 commands for words 1–86,
  `in_walker=False`) and `0x080953d3` (`in_walker=True`). Census of all
  SETVAR var118 sites confirms each word lesson has exactly one code site.
- **Flag: word 21 → flag 91 (21 + 0x46 = 91). CONFIRMED.** Raw scan for
  op 0x46 flag 91 value 1 (`46 5b 00 01`) found **zero** hits, and FLAG91=0
  also zero hits. FLAG91 is set natively by the learn routine, which sets
  flag = word_id + 0x46. No script writes FLAG91 directly.
- **The lesson is a fall-through fragment inside the reunion cutscene, not a
  separately-called subroutine.** The reunion cutscene starts at
  `0x08094d41` (preceded by FLAG307=1 at `0x08094d3c` and RET at
  `0x08094d40`). It is CALLed from exactly two sites, both in the Tuggie
  cutscene branches: `0x08094a53` (CALL `0x08094d41`, from the
  `0x08094962` branch) and `0x08094ad4` (CALL `0x08094d41`, from the
  `0x08094a5d` branch). Both are reached only via menu item 5 (Tuggie) in
  the SEL=3 6-item menu. DFS from `0x08094962` (follow_calls=True) visits
  2277 commands and reaches the lesson at `0x080953d3` — the chain is
  confirmed reachable from menu item 5.
- **TEXT `0x0846c67d` = "You learned Snorklie!"** (decoded from the game's
  font-encoded text bytes). The preceding TEXTs (`0x0848d52c`,
  `0x0848d560`, `0x0848d597`, `0x0848d59f`, …) decode to Pashmina/Penelope
  reunion dialogue ("Pashmina and Penelope have survived their troubles…
  That was one world-class mix-up, wasn't it? Penelope: 'Okwee… So I was
  the one who stepped all over Pashmina's…'"), confirming the cutscene is
  the couple-5 reunion.

## 2. Full lesson chain

### 4/12 entry and main loop

Entry at `0x08094170`: CALL `0x08095562`, CALL `0x080955e0`, OP05,
PLAYERLOOP at `0x0809417b`.

- `0x08095562`: FLAG695=0; maps var52 → var429 (var52==5 → var429=1,
  var52==6 → var429=2, else var429=0); JMP `0x0809590`.
- `0x080955e0`: SEL=VAR424, SWITCH n=4 → `0x08095602` / `0x0809561c` /
  `0x08095636` / `0x08095643` (VAR424 entry-phase dispatch; VAR424==3 →
  var424=1, VAR424==4 → var424=2). The award sets VAR424=0.
- Main loop: OP41 (selector → VAR96), BR var96==0 → tile SWITCH n=6 at
  `0x080941a9` with targets `[0x0809428a, 0x080942b0, 0x080942ed,
  0x0809438c, 0x0809441c, 0x0809444e]` (SEL 1–6); else VAR96 SWITCH n=5 at
  `0x08094193` with targets `[0x0809417a, 0x08094239, 0x0809420e,
  0x080941c8, 0x0809417a]` (VAR96==2/3 are learn/award dispatch, VAR96==4
  is the exit menu at `0x080941c8`: CALL `0x080843ed`, SEL=VAR96, SWITCH
  n=4 → LOAD scene 4 / LOAD scene 10).

### SEL=3 handler → Tuggie menu

`0x080942ed`: SETVAR var18=19 → BR var429==2 → `0x08094357` → BRFLAG
flag312 sense=1 → `0x08094331` → else MENU count=6 items=`[1, 2, 3, 4,
44, 0]` at `0x08094308` (items@`0x08095b34`, pred@`0x08095b3a`),
SWITCH n=6 targets `[0x08094594, 0x0809474d, 0x08094779, 0x08094863,
0x08094962, 0x08094494]` (SWITCH is 1-based, confirmed).

- var429==2 path (`0x08094357`): 4-item menu `[1, 2, 3, 4]` (no Tuggie).
- FLAG312==1 path (`0x08094331`): 4-item menu `[1, 2, 3, 4]` (no Tuggie).
- **Item 5 = Tuggie (word 44) → target `0x08094962`.** `0x08094962`:
  BR var18==19 → `0x08094985` (var18 was set to 19 by the SEL=3 handler
  itself, so always taken from this path) → cutscene (positioning,
  CALLs), TEXT `0x0848d1ac`, TEXT `0x0848d6e8`, then CALL `0x08094d41`
  at `0x08094a53`. A second CALL to `0x08094d41` exists at `0x08094ad4`
  (from a parallel cutscene branch at `0x08094a5d`).

### Reunion cutscene → couple award → Snorklie lesson

The cutscene runs linearly from `0x08094d41` through the Pashmina/
Penelope TEXTs to the lesson. Key commands in order:

**Award sequence (`0x080951b8`–`0x0809526d`):**
- FLAG386=1 (Fun Land area gate — written exactly once, here)
- FLAG684=0
- **FLAG312=1 at `0x080951c0`** (sole writer; the Pashmina couple
  resolution flag)
- SETVAR var52=6 (`0x080951c4`)
- SETVAR var424=0
- CALL `0x080d0138`, CALL `0x08095650`
- SETVAR var230=0
- TEXT `0x0848d4f9`, TEXT `0x0848d523`
- FLAG641=0
- **SETVAR var429=3** (`0x08095219`)
- FLAG695=1
- CALL `0x080954d0`, CALL `0x084aabe4`
- **SETVAR var121=5 at `0x0809522b`** (VAR79 hex = 121 decimal; the
  couple-5 award selector — this is what the AP client reads)
- FLAG258=1
- NATIVE `0x0804cef5`
- CALL `0x080954a1` (SEL=VAR424 SWITCH — learn/award animation selector)
- **CALL `0x080d0fb0`** (the award routine — increments loves, reports the
  couple via selector VAR79=5)
- FLAG258=0, CALL `0x08095650`, CALL `0x080954d0`
- FLAG234=1, CALL `0x084aac6f`
- TEXT `0x0848d52c`, TEXT `0x0848d560`, TEXT `0x0848d597`, … (reunion
  dialogue continues)

**Snorklie lesson fragment (`0x08095392`–`0x08095427`):**
- FLAG695=0
- SETVAR var429=1
- SETWORDVAR var55=32
- SETVAR var228=10, SETVAR var232=3, SETVAR var231=3
- NATIVE `0x0801183d`, OP05
- **BR wordvar55>=1 → `0x080953b2`** (wait loop)
- **BRFLAG flag91 sense=1 → `0x08095427`** (if Snorklie already learned,
  skip the lesson, jump to RET — the cutscene/award still ran)
- CALL `0x084aadf7`, NATIVE `0x0804cef5`
- FLAG233=1
- **SETVAR var118=21** (`0x080953d3`) — pending word = Snorklie
- CALL `0x080954a1` (SEL=VAR424 SWITCH — learn animation selector)
- **CALL `0x080d01c4`** (learn routine)
- FLAG234=1
- CALL `0x08095650`
- FLAG233=0
- CALL `0x084aae46`
- CALL `0x084b1c32`
- **SETVAR var9=21**
- TEXT `0x0846c67d` ("You learned Snorklie!")
- op 0x19, RET at `0x08095427`

**Learn routine `0x080d01c4`** (linear decode):
- BR var118==255 → `0x080d01dc` (skip if no pending word)
- BR var118>=1 → `0x080d01dc` (proceed if a word is pending)
- CALL `0x084aa0a0`
- FLAG8=1
- NATIVE `0x0803396d`
- op 0x18
- NATIVE `0x08033a05`
- FLAG274=0
- FLAG234=1
- FLAG8=0
- RET

`Ham_ApplyPendingLearnedWord` (`0x0803369c`) sits in the same native
region as `0x0803396d` / `0x08033a05`; the exact internal call path from
the `0x080d01c4` wrapper to `0x0803369c` is not fully traced (open item),
but the flag mechanism (word_id + 0x46) is confirmed by census: no script
anywhere sets FLAG91, so the native learn path is the only writer.

### Resulting state after the cutscene

FLAG91=1, FLAG312=1, FLAG386=1, var52=6, var424=0, var429=1 (the lesson
fragment overwrites the award's var429=3), FLAG695=0 (lesson fragment
overwrites the award's FLAG695=1), FLAG234=1, FLAG233=0, FLAG258=0,
FLAG684=0, FLAG641=0, var9=21, loves incremented (couple-5 award reported
via selector VAR79=5). On the next 4/12 entry, var52==6 → var429=2 →
SEL=3 gives the 4-item menu (couple is one-shot).

## 3. Gates

| Gate | Condition | Live status |
|---|---|---|
| Couple not yet awarded | FLAG312==0 (else SEL=3 gives a 4-item menu with no Tuggie) | Expected 0 (couple 5 not yet done live); **verify live** — FLAG312 byte `0x03002197` mask `0x01` (see correction §5) |
| Menu not blocked | var429!=2 (else SEL=3 gives a 4-item menu) | **Satisfied automatically pre-award.** var429 is re-derived on every 4/12 entry from var52 (var52==5→1, var52==6→2, else 0). var52=6 is set only BY the award (`0x080951c4`), so pre-award var429 is 0 or 1. var52 does NOT need to be 5. |
| Lesson not already learned | FLAG91==0 (else the lesson is skipped via the BRFLAG at `0x080953bd`; the cutscene and award still run) | **Satisfied** — FLAG91=0 live |
| Tuggie selectable | Tuggie (word 44) learned, FLAG114=1, for menu item 5 to be selectable as a named item. If unlearned it shows as "?" and selecting it shows "You haven't learned that" (per the live "?" test, 2026-11-07) | **NOT in the given live state — PRE-FLIGHT CHECK REQUIRED.** FLAG114 byte `0x0300217E` mask `0x04` |

**var52 writers (complete, code only):** =1 `0x08097b32` (4/14), =2
`0x08097f9a` (4/14), =3 `0x08093474` (4/11), =4 `0x08092a4f` (4/10),
=5 `0x08091fec` (4/9), =6 `0x080951c4` (the 4/12 award). (A seventh
hit, var52=221 at `0x083307d6`, is data, not code.) var52 is a Sandy Bay
quest-stage var that advances 1→2→3→4→5 as the player passes through
4/14 → 4/11 → 4/10 → 4/9. It does **not** gate the SEL=3 menu — only
var52==6 (post-award) blocks it, via var429==2.

**Given live flags vs. this lesson:** FLAG196 (Slingshot)=1, FLAG140
(Wait-Q)=1, VAR176=1, VAR197=1, FLAG390=0, FLAG413=0, FLAG80 (Lookie)=1,
FLAG111 (Hamscope)=0, FLAG91 (Snorklie)=0 — **none of these gate the
Snorklie lesson.** They are Wild Woods / 6/13 / 6/14 state (FLAG196,
FLAG140, VAR176, VAR197) or the beehive subroutine state that this lesson
is meant to unlock the test of (FLAG390, FLAG413). The only live
prerequisites are FLAG312==0, FLAG91==0 (both satisfied/expected), and
FLAG114==1 (unverified — check first).

## 4. SEL=3 trigger (entity 19)

- **The attr maps contain NO SEL=3 tiles.** Both 4/12 attr blobs
  (LZ77 `0x083446e4` and `0x0834491c`, each 4608 bytes = 48×48) have only
  Tile B sel=2 (5 tiles, row 23, cols 11–15 → the SEL=2 exit). SEL=3 is
  therefore an **NPC record**, not a tile.
- **The SEL=3 record is entity 19.** The 4/12 record list (recl_src
  `0x08095b20`, installed by op 0x20 at `0x0809594a` on the var52!=5
  entry path) is a table of 5 pointers to 16-byte records
  `[u16 ent, u16 sel, u16 a, u16 b, u16 c, u16 d, u16 ext_x, u16 ext_y]`,
  terminated by ent=255/sel=255:
  - ent=19, sel=3, ext=(32,16)
  - ent=19, sel=3, ext=(20,20)
  - ent=22, sel=4, ext=(32,16)
  - ent=22, sel=4, ext=(36,20)
  - terminator (ent=255, sel=255)
  (Record format confirmed against the 6/13 reclist at `0x080bff10`,
  where ent 32/33/34 sel 14/13/12 with ext (256,336)/(336,336) match the
  lesson613 trace.)
- **Entity 19's exact tile position in 4/12 is NOT pinned by this pass**
  (open item, §6). Entity 19 is the Pashmina/Penelope NPC. The live
  operator should walk 4/12 and read SEL — approach the Pashmina/
  Penelope NPCs and X-press when SEL reads 3. The record extents
  (32×16 and 20×20 px) mean the interaction zone is close to the NPC.
- **Room-init branch (var52):** the room-init at `0x08095915` branches
  on var52==5 → `0x08095961` (attr blob `0x0834491c`, op 0x20
  recl_src=`0x0`) vs. var52!=5 → `0x08095941` (attr blob `0x083446e4`,
  op 0x20 recl_src=`0x08095b20`). The two attr blobs differ only in a
  row-15 strip (cols 5–24, high byte `0xf0` in the var52==5 blob vs
  `0x00` — a terrain/solidity attribute, not a selector). See §6 for the
  recl_src=`0x0` ambiguity.

## 5. Live recipe (from 6/14)

**Pre-flight reads** (before leaving 6/14):
- FLAG114 (Tuggie) byte `0x0300217E` mask `0x04` — must be **1**. If 0,
  Tuggie must be learned first (separate lesson-site trace needed); the
  couple path is blocked.
- FLAG312 byte `0x03002197` mask `0x01` — must be **0**.
- FLAG91 (Snorklie) byte `0x0300217B` mask `0x08` — must be **0**.

**Route to 4/12** (static room graph; each hop is a RELOAD exit — the
exact trigger tile per hop needs live confirmation by walking and
reading SEL, using the standard pattern: walk onto AUTO tiles and stop
+ wait ≥60 s, X-press ACTION tiles with the +3 facing lookahead):
- Exit 6/14 to the world map (exit menu or a room exit), select **Sandy
  Bay (world-map cursor 4)**, enter **4/1**.
- Walk: **4/1 → 4/2 → 4/3 → 4/4 → 4/8 → 4/9 → 4/12**.
  Static RELOAD adjacency (bounded DFS per subscene entry):
  4/1→{2,7}, 4/2→{1,3}, 4/3→{2,4,7}, 4/4→{3,5,6,8,17}, 4/5→{4},
  4/6→{4,7}, 4/7→{1,3,6,15}, 4/8→{4,9}, 4/9→{8,10,12}, 4/10→{9,11,13},
  4/11→{10,14}, 4/12→{9}, 4/13→{10,14}, 4/14→{11,13}, 4/15→{7}.
  (4/0 is a router and 4/16/4/17 are exit-menu dispatchers — ignored.)
  Note 4/12's only exit is back to 4/9 (RELOAD 9).
- The var52 quest rooms (4/14 → 4/11 → 4/10 → 4/9) set var52 1→5, but
  **do not need to be visited first** for the couple: the SEL=3 menu
  gate is only FLAG312==0 and var429!=2, both satisfied pre-award
  regardless of var52 (see §3).

**In 4/12:**
- Find entity 19 (Pashmina/Penelope). Walk and read SEL; X-press when
  SEL reads **3**. (Exact tile not pinned — §6.)
- SEL=3 → 6-item menu `[Hamha, Hif-hif, Tack-Q, Digdig, Tuggie,
  (empty)]`. Select **item 5 = Tuggie (cursor row 4)**.
- The reunion cutscene plays (long, multi-text). Advance with **short
  0.6s Tab+X taps** — the Slingshot-cutscene rule; long holds stall
  TEXT-advance cutscenes. Do not press buttons during WAITs.
- Watch, in order: **FLAG312 → 1** (byte `0x03002197` mask `0x01`),
  **VAR79 → 5** (byte `0x02003A09`), **FLAG386 → 1** (Fun Land gate,
  byte `0x030021A0` mask `0x04`), then **FLAG91 → 1** (byte
  `0x0300217B` mask `0x08`) and the "You learned Snorklie!" text.
- **Save a milestone immediately** (e.g.
  `sandy-412-snorklie-2026-11-07.State`), md5-verify, update
  `current_state.txt`.
- Return to 6/14 (4/12 → 4/9 → 4/8 → 4/4 → 4/3 → 4/2 → 4/1 → world
  map → Wild Woods 6/14) and test Snorklie in the SEL=7 menu (pos 9,
  displayed row 6), watching **VAR197 1→2** (`0x02003A55`),
  **FLAG413 0→1** (byte `0x030021A3` mask `0x20`), **FLAG390 0→1**
  (byte `0x030021A0` mask `0x40`).

## 6. Corrections to prior reports

- **`flag390_entry_2026-11-06.md`:**
  - Its Snorklie listing ("pos 9 Snorklie → wait handler") is
    **CONFIRMED** — Snorklie is a wait-handler item in the 6/14 SEL=7
    12-item menu, and this trace establishes it is learnable (4/12).
  - Its note "whether selecting a '?' item runs its handler is UNTESTED"
    is now **RESOLVED (live 2026-11-07)**: it does NOT run the handler
    ("You haven't learned that"). Snorklie MUST be learned first. This
    closes the "?" shortcut; no code change needed, just a status update.
  - Its H3 ("Snorklie then Hamscope", low-medium) is **superseded**: the
    test is now Snorklie ALONE. Hamscope is unreachable by the natural
    route (`hamscope_trigger_2026-11-07.md`), so the "then Hamscope"
    step is not available. The FLAG390 trigger hypothesis is now:
    Snorklie (the remaining wait-handler item) — or the trigger is not a
    wait-handler word at all.
  - No other contradictions with flag390_entry.
- **FLAG312 flag-byte correction (summary / MEMORY.md):** the summary's
  "FLAG312 byte `0x030021A3` mask `0x20`" is **WRONG**. Correct:
  FLAG312 = byte **`0x03002197`**, mask **`0x01`** (312>>3=39,
  `0x03002170`+39=`0x03002197`, 312&7=0). `0x030021A3` mask `0x20` is
  FLAG413, not FLAG312.
- **SEL=3 is an NPC record, not a tile** — corrects any assumption that
  the 4/12 SEL=3 trigger is a walkable tile. Both 4/12 attr blobs
  contain zero SEL=3 tiles.

## 7. Open items / unknowns (do not guess)

1. **Entity 19's exact tile position in 4/12.** The record gives
   extents (32×16, 20×20 px) but not the NPC's spawn tile. Live
   identification needed (walk 4/12, read SEL near Pashmina/Penelope).
2. **FLAG114 (Tuggie) live state.** Not in the given live state;
   pre-flight read required (byte `0x0300217E` mask `0x04`). If 0, the
   couple path is blocked until Tuggie is learned (its lesson site is a
   separate trace).
3. **FLAG312 live state.** Expected 0 (couple 5 not yet done live), but
   verify before the attempt (byte `0x03002197` mask `0x01`).
4. **Exact trigger tile for each hop on the 4/1→4/12 route.** The
   RELOAD adjacency is traced, but each hop's tile/record trigger and
   any per-hop gate needs live confirmation.
5. **recl_src=`0x0` semantics (var52==5 entry path).** The room-init
   installs recl_src=`0x08095b20` (the ent-19/ent-22 record list) on
   the var52!=5 path, but recl_src=`0x0` on the var52==5 path — and
   var52==5 is the expected pre-award state (set in 4/9). Whether
   recl_src=0 means "no records" (which would make SEL=3 unobtainable
   in the expected pre-award state — unlikely by design) or "default
   records" / "records installed elsewhere" is NOT resolved by this
   pass. The `hamscope_trigger` correction (op 0x20 is a tilemap
   descriptor, not the reclist installer; the record-scan buffer is
   staged at `0x030005e8`, small-ID table at `0x03002ba0`) suggests the
   records may be installed by a mechanism other than op 0x20. **Live
   diagnostic:** on 4/12 entry, read var52 (`0x020039C4`) and var429
   (`0x02003B3D`); walk near Pashmina/Penelope and check whether SEL
   reads 3. If SEL=3 never reads, var52/var429 state is the prime
   suspect.
6. **Exact internal call path from the learn wrapper `0x080d01c4` to
   `Ham_ApplyPendingLearnedWord` (`0x0803369c`).** The wrapper CALLs
   `0x084aa0a0` and NATIVES `0x0803396d` / `0x08033a05` (same region as
   `0x0803369c`); the flag mechanism (word_id + 0x46) is confirmed by
   census, but the precise internal edge is not traced.
7. **The 4/12 SEL=3 menu predicate at `0x08095b3a`.** Assumed to be a
   learned-state check by analogy with the 6/14 menu predicate
   (`0x080c13a8` / `0x084aab54`); not disassembled. If Tuggie is
   learned, this does not matter for the attempt.
8. **The op 0x20 handler disassembly** (`0x08002b31`) was not usable
   (linear Thumb disassembly produced garbage — likely inline data or
   misalignment); op 0x20's exact semantics were not re-derived here.
   This does not affect the findings above, which rest on the walker
   decode + raw census + record parsing.

## 8. Reference — addresses

| Item | Address / value |
|---|---|
| Snorklie SETVAR var118=21 | `0x080953d3` |
| Reunion cutscene start | `0x08094d41` (CALLed from `0x08094a53`, `0x08094ad4`) |
| FLAG312=1 (sole writer) | `0x080951c0` |
| VAR79=5 (award selector) | `0x0809522b` (SETVAR var121=5; RAM `0x02003A09`) |
| FLAG386=1 (Fun Land gate) | `0x080951b8` |
| Learn routine (wrapper) | `0x080d01c4` |
| "You learned Snorklie!" TEXT | `0x0846c67d` |
| SEL=3 handler | `0x080942ed` |
| SEL=3 6-item menu | `0x08094308` (items `[1,2,3,4,44,0]`, pred `0x08095b3a`) |
| Tuggie cutscene target | `0x08094962` |
| 4/12 entry | `0x08094170` (scene-4 table `0x08466dc0`) |
| 4/12 reclist | `0x08095b20` (ent 19 sel 3; ent 22 sel 4) |
| 4/12 attr blobs | `0x083446e4`, `0x0834491c` (48×48; only Tile B sel=2) |
| FLAG91 | byte `0x0300217B` mask `0x08` |
| FLAG114 (Tuggie) | byte `0x0300217E` mask `0x04` |
| FLAG312 | byte `0x03002197` mask `0x01` (corrected) |
| FLAG386 | byte `0x030021A0` mask `0x04` |
| FLAG390 | byte `0x030021A0` mask `0x40` |
| FLAG413 | byte `0x030021A3` mask `0x20` |
| var52 | `0x020039C4` |
| var429 | `0x02003B3D` |
| var118 | `0x02003A06` |
| var424 | `0x02003B38` |
| VAR197 | `0x02003A55` |
