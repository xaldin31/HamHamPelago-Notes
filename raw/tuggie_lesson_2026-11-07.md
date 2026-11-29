# Tuggie word lesson — static trace (2026-11-07)

Static only. No emulator, live state, repo, or ROM touched. Method: hamtools
events walker (`g11_lib.py`: `events.walk`, `command_roots`, `dfs`, `linear`,
`decode`) + Capstone Thumb disassembly + raw-byte census, same method as
`lesson613_2026-11-06.md`, `hamscope_trigger_2026-11-07.md`,
`flag390_entry_2026-11-06.md`, `tadah_flag173_2026-11-06.md`,
`snorklie_lesson_2026-11-07.md`.
Probes: `tuggie_a.py` … `tuggie_p.py` in `~/workspace/hamtaro/`.
Base ROM: `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`.

## Verdict (TL;DR)

**Tuggie (word 44, flag 114) is taught in Sandy Bay 4/13, as the tail of a
Heyhoo cutscene with the wise-hamster storyteller (entity 16).** It is NOT
taught in Sunny Peak 2/24 — 2/24 is a *use* of Tuggie (the marble stand),
not the lesson site. The trigger is **SEL=5 (entity 16)** → 6-item menu →
**item 5 = Heyhoo (word 48, already learned)** → cutscene → fragment
(SEL=VAR146 SWITCH, branch B) → Tuggie lesson (FLAG114=1). The player does
**not** select Tuggie to learn it (that would be circular — an unlearned word
shows as "?" and cannot be selected). Gates: **FLAG319==1** (set in 4/13
itself by menu item 1, Hamha), **FLAG306==1** (set in 4/9 when var52 becomes
5 — the var52 quest), **FLAG312==0** (couple 5 not yet awarded),
**FLAG114==0**, and **Heyhoo learned (FLAG118=1)**. Route from 6/14: world
map → Sandy 4/1 → 4/2 → 4/3 → 4/4 → 4/8 → 4/9 → 4/10 → 4/11 → 4/14 →
4/11 → 4/10 → 4/9 (confirm var52=5, FLAG306=1) → 4/10 → 4/13. **Key open
item:** the var146 stage advance (branch B needs the switch value to be 2,
but the only code writer of var146=2 is inside branch B itself) — see §7.1.

## 1. Lesson site

- **Room: Sandy Bay 4/13** (scene 4, subscene 13). Entry function
  `0x08095b50`; scene-4 subscene table entry at `0x08466dc0` + 13×16
  (`entry_fn=0x08095b50`, `data_ptr=0x080972c0`). Table base `0x08466d00`,
  20 entries (4/0–4/19).
- **SETVAR var118=44 at `0x080969bf`** — the sole walker-confirmed code site.
  Raw scan for bytes `2d 76 00 2c` found exactly two hits: `0x0804db9c`
  (inside a data table of SETVAR var118 commands for words 1–86,
  `in_walker=False`) and `0x080969bf` (`in_walker=True`). Census of all
  SETVAR var118 sites confirms each word lesson has exactly one code site
  (80 in-walker sites, values 1–86).
- **Flag: word 44 → flag 114 (44 + 0x46 = 114). CONFIRMED.** Raw scan for
  op 0x46 flag 114 value 1 (`46 72 00 01`) found **zero** hits, and FLAG114=0
  also zero hits. FLAG114 is set natively by the learn routine, which sets
  flag = word_id + 0x46. No script writes FLAG114 directly.
  FLAG114 byte **`0x0300217E`** mask **`0x04`** (114>>3=14, 114&7=2).
- **The lesson is a fall-through fragment inside the Heyhoo cutscene, not a
  separately-called subroutine.** The fragment starts at `0x0809694e`
  (SEL=VAR146). It is reached only via **BRFLAG flag306 sense=1 at
  `0x0809684d`** (sole referrer of `0x0809694e`), from the Heyhoo branch
  (`0x08096832`, menu item 5 of the SEL=5 6-item menu). The lesson itself
  (SETVAR var118=44) sits in branch B of the fragment's var146 SWITCH.
- **TEXT `0x0846c67d` = "You learned <word>!"** — the same pointer as
  Snorklie's "You learned Snorklie!". It is a generic template filled from
  var9 (here var9=44 → "You learned Tuggie!"). The preceding TEXTs
  (`0x0848e92e`, `0x0848ead1`, `0x0848eb16`) decode (font bytes, garbled) to
  the wise-hamster's three-part tale: "two Pashminas fighting over little
  Penelope… a very wise hamster… Which of us is the best mother for this
  child?" (part 1), "How did that go? Anyway, he told them…" (part 2),
  "…and the answer will be clear… What is it? I think…" (part 3).

## 2. Full lesson chain

### 4/13 entry and main loop

Entry at `0x08095b50`: op 0x2f, CALL `0x08096a43` (sets var41=0,
var384=4), CALL `0x08096a68` (entry init: record scan, attr install, entity
placements, SETVAR var40=13, FLAG3=0), BR var430==14 → `0x08095d61` (a
separate entry cutscene for the var430==14 phase — DFS confirms it does
**not** reach the lesson; the lesson path requires var430!=14),
PLAYERLOOP at `0x08095b6c`.

- Main loop: OP41 (selector → VAR96), BR var96==4 → `0x08095bce` (exit
  menu: CALL `0x080843ed`, SEL=VAR96, SWITCH n=4 → LOAD scene 4 / LOAD
  scene 10), BR var96==2 → `0x08095c17` (award animation: CALL
  `0x080d0fb0`, SETVAR var41=2), BR var96==3 → `0x08095c00` (learn
  animation: CALL `0x080d01c4`, SETVAR var41=1), BR var96==5 →
  `0x08095c00`, then tile SWITCH n=5 at `0x08095b9d` with targets
  `[0x08095c55, 0x08095c7c, 0x08095c92, 0x08095cb9, 0x08095d09]`
  (SEL 1–5). Then NATIVE `0x080499b5`, SWITCH n=3 → `0x08095c00` /
  `0x08095c17` / `0x08095c2e` (the 4-item menu at `0x08095c2e`).
- SEL handlers: SEL=1 (`0x08095c55`), SEL=3 (`0x08095c92`), SEL=5
  (`0x08095d09`) are word menus; SEL=2 (`0x08095c7c`) is a CALL +
  SWITCH n=2 (→ 4-item menu `0x08095c2e` or RELOAD 10 at `0x08095c90`);
  SEL=4 (`0x08095cb9`) is a CALL + 4-item menu. 4/13 RELOAD exits
  (DFS from entry): **RELOAD 10 and RELOAD 14** (consistent with the
  snorklie route table: 4/13→{10,14}).

### SEL=5 handler → FLAG319 gate → Heyhoo menu

`0x08095d09`: OP45 → **BRFLAG flag319 sense=1 → `0x08095d38`** → else
MENU count=4 items=`[1, 2, 3, 4]` (items@`0x084aab26`,
pred@`0x084aab54`), SWITCH n=4 targets `[0x080967a8, 0x080963d7,
0x080967e3, 0x080963eb]`.

- **FLAG319==0 (first visit):** the 4-item menu. **Item 1 (Hamha) →
  `0x080967a8`:** CALL `0x084ad611`, CALL `0x084ac58d`, SETVAR var18=16,
  CALL `0x084b77df`, TEXT `0x0848e731`, op 0x19, BRFLAG flag319 →
  main loop (if already 1), CALL `0x084b4567`, TEXT `0x0848e737`,
  op 0x19, **FLAG319=1 at `0x080967da`** (sole writer), JMP main loop.
  So the player must first select **item 1 (Hamha)** to unlock the
  6-item menu.
- **FLAG319==1:** `0x08095d38`: **MENU count=6 items=`[1, 2, 3, 4, 48, 0]`**
  (items@`0x080972a0`, pred@`0x080972a8`), SWITCH n=6 targets
  `[0x080967a8, 0x080963d7, 0x080967e3, 0x080963eb, 0x08096832,
  0x08096a39]`. **Item 5 = Heyhoo (word 48) → target `0x08096832`.**
  (Item 6 = empty slot 0 → `0x08096a39`, CALL `0x0805ec0c`, JMP main
  loop.)

### Heyhoo branch → fragment entry

`0x08096832`: SETVAR var18=16 → CALL `0x084af9ca` → CALL `0x084ac58d` →
CALL `0x084b77df` → **BRFLAG flag312 sense=1 → `0x08096855`** (if couple
5 already awarded, divert to the var431 dialogue SWITCH — no lesson) →
**BRFLAG flag306 sense=1 → `0x0809694e`** (the fragment; if FLAG306==0,
fall through to the var431 dialogue at `0x08096855`).

- `0x08096855` (FLAG312==1 or FLAG306==0 path): SEL=VAR431, NATIVE
  `0x08049401`, SWITCH n=3 → `[0x08096870, 0x0809688b, 0x08096896]`
  (three dialogue variants, TEXTs `0x0848e765` / `0x0848e857` /
  `0x0848e8c5`), then SETVAR var431=2, SEL=VAR96 SWITCH n=3 → three
  tales (`0x0848eb55` wise hamster + three children + arrow,
  `0x0848ec2f` turtle race, `0x0848ecea` naughty hamster + cat) with
  SETVAR var433=1/2/3, then three morals (`0x0848ee25` / `0x0848ee4f` /
  `0x0848ee74`), JMP main loop. This is the post-award / pre-quest
  dialogue — **not** the lesson.

### The fragment (0x0809694e) → var146 SWITCH → lesson

`0x0809694e`: SEL=VAR146 → NATIVE `0x08049401` → **SWITCH n=3 targets
`[0x08096969, 0x08096986, 0x08096a0c]`**.

- **Branch A (`0x08096969`, switch value 0 or 1):** TEXT `0x0848e92e`
  (tale part 1: two Pashminas / wise hamster), TEXT `0x0848e731`,
  op 0x19, **SETVAR var146=1**, CALL `0x08096fb1`, JMP main loop.
- **Branch B (`0x08096986`, switch value 2):** TEXT `0x0848ead1` (tale
  part 2), TEXT `0x0848e731`, op 0x19, op 0x11, op 0x11, OP05,
  op 0x3c, **BRFLAG flag114 sense=1 → `0x08095b6c`** (if Tuggie already
  learned, skip the lesson, back to main loop), FLAG233=1, CALL
  `0x084aadf7`, **SETVAR var118=44** (`0x080969bf`), op 0x0b, NATIVE
  `0x0804a8c5`, **CALL `0x080d01c4`** (learn routine wrapper — same as
  Snorklie), NATIVE `0x0804a915`, SETVAR var41=3, CALL `0x08096a68`,
  CALL `0x084aae46`, op 0x25, **SETVAR var9=44**, CALL `0x084b1c32`,
  **TEXT `0x0846c67d`** ("You learned Tuggie!"), op 0x23, op 0x19,
  **SETVAR var146=2**, JMP main loop.
- **Branch C (`0x08096a0c`, switch value 3):** TEXT `0x0848eb16` (tale
  part 3: "…and the answer will be clear…"), TEXT `0x0848e731`,
  op 0x19, op 0x11, op 0x11, OP05, op 0x3c, JMP main loop (no var146
  write).

**Learn routine `0x080d01c4`** (same wrapper as Snorklie — see
`snorklie_lesson_2026-11-07.md` §2): BR var118==255 → skip; BR
var118>=1 → proceed; CALL `0x084aa0a0`; FLAG8=1; NATIVE `0x0803396d`;
op 0x18; NATIVE `0x08033a05`; FLAG274=0; FLAG234=1; FLAG8=0; RET.
`Ham_ApplyPendingLearnedWord` (`0x0803369c`) sets flag = word_id + 0x46
(here 44 + 0x46 = 114).

### Resulting state after the lesson

FLAG114=1, FLAG319=1, var41=3, var9=44, var146=2, FLAG233=1 (set in the
lesson branch; no clear in the visible fragment — transient), FLAG306
and FLAG312 unchanged. On the next SEL=5 interaction, the 6-item menu
is still offered (FLAG319 stays 1); re-selecting Heyhoo re-enters the
fragment, but the lesson is skipped via the BRFLAG flag114 (already
learned) and the fragment goes to branch B's tail or branch C.

## 3. Gates

| Gate | Condition | Live status |
|---|---|---|
| 6-item menu unlocked | FLAG319==1 (else SEL=5 gives a 4-item menu with no Heyhoo) | **Unknown — likely 0.** Set in 4/13 by SEL=5 menu item 1 (Hamha), sole writer `0x080967da`. Must be done first in 4/13. FLAG319 byte `0x03002197` mask `0x80` (319>>3=39, 319&7=7). |
| Fragment entry | FLAG306==1 (else the Heyhoo branch falls through to the var431 dialogue, no fragment) | **Unknown — likely 0.** Sole writer `0x08091ff0` in 4/9, immediately after SETVAR var52=5 (`0x08091fec`). Requires the var52 quest (see below). FLAG306 byte `0x03002196` mask `0x04` (306>>3=38, 306&7=2). |
| Couple not yet awarded | FLAG312==0 (else the Heyhoo branch diverts to the var431 dialogue at `0x08096845`) | **Satisfied** — FLAG312=0 live (given). Byte `0x03002197` mask `0x01`. |
| Lesson not already learned | FLAG114==0 (else branch B skips the lesson via the BRFLAG at `0x080969ae`) | **Satisfied** — FLAG114=0 live (given). |
| Heyhoo selectable | Heyhoo (word 48) learned, FLAG118=1, for menu item 5 to be selectable as a named item. If unlearned it shows as "?" and selecting it gives "You haven't learned that" (per the live "?" test, 2026-11-07) | **Inferred satisfied** — Heyhoo appears NAMED (pos 5) in the live 6/14 SEL=7 12-item menu, which means the menu predicate already passes for it. Verify live: FLAG118 byte `0x0300217E` mask `0x40` (118>>3=14, 118&7=6). |
| Normal phase | var430!=14 (the var430==14 entry cutscene at `0x08095d61` is a separate phase; DFS confirms it does not reach the lesson) | **Expected satisfied** — var430 is a Sandy Bay quest var; the live save is early in that quest (var52=0). Verify live if the 4/13 entry behaves unexpectedly. |
| var146 stage | Fragment branch B needs the switch value to be 2 (see §7.1) | **Open item** — var146 live value unknown; watch it live (`0x02003A22`). |

**var52 quest (for FLAG306):** var52 writers (code): =1 `0x08097b32`
(4/14), =2 `0x08097f9a` (4/14), =3 `0x08093474` (4/11), =4
`0x08092a4f` (4/10), =5 `0x08091fec` (4/9), =6 `0x080951c4` (4/12
award). var52 advances 1→5 as the player passes through
4/14 → 4/11 → 4/10 → 4/9. The 4/9 FLAG306 fragment (`0x08091f83`–
`0x08091ff4`) is reached on the var429==2 path (`0x08091fa9` BR
var429==2 → `0x08091fd7` → CALL `0x08091998` → SETVAR var52=5 →
FLAG306=1 → JMP `0x0809208b`). DFS from the 4/9 entry reaches the
fragment from most SEL handlers (1, 2, 3, 5, 6, 8, 9) via shared
cutscene code, so the exact 4/9 trigger interaction is **not pinned**
(see §7.5) — but the fragment is in 4/9's ordinary interaction flow,
not a hidden room. **Given live state:** var52=0, so the quest has not
started; the player must walk 4/14 → 4/11 → 4/10 → 4/9 and watch
var52 (`0x020039C4`) advance to 5 and FLAG306 flip to 1.

**Given live flags vs. this lesson:** FLAG196 (Slingshot)=1, FLAG140
(Wait-Q)=1, VAR176=1, VAR197=1, FLAG390=0, FLAG413=0, FLAG80 (Lookie)=1,
FLAG111 (Hamscope)=0, FLAG91 (Snorklie)=0, FLAG386 (Fun Land)=1, VAR52=0,
VAR429=0 — **none of these gate the Tuggie lesson.** They are Wild Woods
/ 6/13 / 6/14 state (FLAG196, FLAG140, VAR176, VAR197) or the beehive
subroutine state this lesson is meant to unlock the test of (FLAG390,
FLAG413), or the downstream couple state (FLAG312, FLAG91). The only
live prerequisites are FLAG312==0 and FLAG114==0 (both satisfied) and
FLAG118==1 (inferred satisfied), plus FLAG319==1 and FLAG306==1 (both
to be earned in Sandy Bay).

## 4. SEL=5 trigger (entity 16)

- **The 4/13 attr map contains NO SEL=5 tiles.** The op 0x07 at
  `0x08096b1a` (LZ77 `0x08347a0c`) decompresses to 3552 bytes (not the
  4608-byte 48×48 of the 4/12 blobs — see §7.7); its census finds only
  Tile A sel=2 (3 tiles) and zero SEL=5 tiles. SEL=5 is therefore an
  **NPC record**, not a tile.
- **The SEL=5 record is entity 16.** The 4/13 record list (recl_src
  `0x080e2a80`, installed by op 0x20 at `0x08096b29` / `0x08096b43`,
  coll=`0x0201e2d0`) is a table of 7 pointers to 16-byte records
  `[u16 ent, u16 sel, u16 a, u16 b, u16 c, u16 d, u16 ext_x, u16 ext_y]`,
  terminated by ent=255/sel=255:
  - ent=22, sel=0, ext=(32,16) (placement-type record)
  - ent=23, sel=0, ext=(28,9) (placement-type record)
  - ent=16, sel=0, ext=(24,8) (placement-type record)
  - ent=22, sel=3, ext=(40,0)
  - ent=23, sel=4, ext=(40,0)
  - **ent=16, sel=5, ext=(40,0)**
  - terminator (ent=255, sel=255)
  (Record format confirmed against the 4/12 reclist at `0x08095b20`,
  where ent 19 sel 3 / ent 22 sel 4 match the snorklie trace.)
- **Entity 16's tile position in 4/13 (entry init `0x08096a68` → placement
  block `0x08096d6d`):** two op 0x0F placements, phase-dependent:
  - **Normal phase (var430!=14): ent 16 at px (112,154) → tile (14,19)**
    (`0x08096d93`).
  - var430==14 phase: ent 16 at px (80,56) → tile (10,7) (`0x08096ebe`,
    only if var141!=8).
  Entity 16 is the wise-hamster storyteller. The live operator should
  walk 4/13 and read SEL — approach the storyteller NPC and X-press
  when SEL reads **5**. The record extent (40,0) means the interaction
  zone is close to the NPC.

## 5. Live recipe (from 6/14)

**Pre-flight reads** (before leaving 6/14):
- FLAG114 (Tuggie) byte `0x0300217E` mask `0x04` — must be **0**.
- FLAG118 (Heyhoo) byte `0x0300217E` mask `0x40` — must be **1**
  (expected 1: Heyhoo is named in the live 6/14 menu).
- FLAG312 byte `0x03002197` mask `0x01` — must be **0**.
- FLAG306 byte `0x03002196` mask `0x04` — expect **0** (quest not
  started); note it for the 4/9 check.
- FLAG319 byte `0x03002197` mask `0x80` — expect **0**; note it for
  the 4/13 check.
- var52 `0x020039C4` — expect **0**. var146 `0x02003A22` — note its
  value (stage for the fragment).

**Route to 4/13** (static room graph; each hop is a RELOAD exit — the
exact trigger tile per hop needs live confirmation by walking and
reading SEL, using the standard pattern: walk onto AUTO tiles and stop
+ wait ≥60 s, X-press ACTION tiles with the +3 facing lookahead):
- Exit 6/14 to the world map (exit menu or a room exit), select
  **Sandy Bay (world-map cursor 4)**, enter **4/1**.
- Walk: **4/1 → 4/2 → 4/3 → 4/4 → 4/8 → 4/9 → 4/10 → 4/11 → 4/14**
  (var52 quest start). Static RELOAD adjacency (snorklie §5):
  4/1→{2,7}, 4/2→{1,3}, 4/3→{2,4,7}, 4/4→{3,5,6,8,17}, 4/5→{4},
  4/6→{4,7}, 4/7→{1,3,6,15}, 4/8→{4,9}, 4/9→{8,10,12}, 4/10→{9,11,13},
  4/11→{10,14}, 4/12→{9}, 4/13→{10,14}, 4/14→{11,13}, 4/15→{7}.
- In 4/14, 4/11, 4/10, 4/9, watch **var52 (`0x020039C4`) advance 1→5**
  as the quest progresses (the exact per-room trigger is not pinned —
  see §7.5; interact with the room NPCs / walk the rooms and watch
  var52). In 4/9, confirm **FLAG306 → 1** (byte `0x03002196` mask
  `0x04`). If FLAG306 is still 0 after passing through 4/9, the 4/9
  stage interaction was missed — re-enter 4/9 and interact (see §7.5).
- Then **4/9 → 4/10 → 4/13**.

**In 4/13:**
- Find entity 16 (wise hamster, tile **(14,19)** in the normal phase).
  Walk and read SEL; X-press when SEL reads **5**.
- **First SEL=5 interaction (FLAG319==0):** 4-item menu
  `[Hamha, Hif-hif, Tack-Q, Digdig]`. Select **item 1 (Hamha, cursor
  row 0)** → dialogue → **FLAG319 → 1** (byte `0x03002197` mask
  `0x80`). This unlocks the 6-item menu.
- **Second SEL=5 interaction:** 6-item menu `[Hamha, Hif-hif, Tack-Q,
  Digdig, Heyhoo, (empty)]`. Select **item 5 = Heyhoo (cursor row 4)**.
- The wise-hamster tale plays (multi-text). Advance with **short
  0.6s Tab+X taps** — the Slingshot-cutscene rule; long holds stall
  TEXT-advance cutscenes. Do not press buttons during WAITs.
- Watch, in order: **var146 (`0x02003A22`)** and **FLAG114
  (`0x0300217E` mask `0x04`)**. If the first Heyhoo selection tells
  tale part 1 (var146 → 1) without the lesson, **select Heyhoo again**
  (SEL=5 → 6-item menu → item 5) — see §7.1 for why a repeat may be
  needed. When the lesson fires: **FLAG114 → 1** and the "You learned
  Tuggie!" text (TEXT `0x0846c67d`).
- **Save a milestone immediately** (e.g.
  `sandy-413-tuggie-2026-11-07.State`), md5-verify, update
  `current_state.txt`.
- Then proceed to 4/12 for the couple-5 reunion (see
  `snorklie_lesson_2026-11-07.md` §5): 4/13 → 4/10 → 4/9 → 4/12,
  SEL=3 (entity 19) → 6-item menu → **item 5 = Tuggie** → reunion
  cutscene → FLAG312=1, FLAG386=1, then FLAG91=1 ("You learned
  Snorklie!").

## 6. Corrections to prior reports

- **`hula_spat_static_2026-11-05.md` (§ "Tuggie (44) — 4/13,
  VAR118=44 @0x080969bf") and `sandy_bay_report.md` ("Tuggie | 44 |
  `0x080969bf` | 4/13 | FLAG114"): CONFIRMED** — the lesson site
  (4/13) and the SETVAR address (`0x080969bf`) are exactly right. This
  trace adds the full chain (Heyhoo menu item, FLAG319/FLAG306 gates,
  var146 SWITCH), which those reports did not include.
- **`tadah_flag173_2026-11-06.md`:** its framing ("Tuggie is USED in
  Sunny Peak 2/24, SEL=4 6-item menu item 5 → FLAG173 marble-stand
  routine") is **correct as a use, but 2/24 is NOT the lesson site**.
  Do not route to 2/24 to learn Tuggie; the lesson is 4/13. (This was
  already flagged as a non-assumption in the task; now confirmed.)
- **`snorklie_lesson_2026-11-07.md`:** its statement "Tuggie (word 44)
  MUST be learned first — without it, the 4/12 SEL=3 menu item 5 shows
  '?' and gives 'You haven't learned that'" is **confirmed**, and the
  lesson site is now pinned (4/13). Its open item #2 ("FLAG114 live
  state… if 0, the couple path is blocked until Tuggie is learned (its
  lesson site is a separate trace)") is **now resolved by this report**.
  No contradictions with the snorklie trace; the two lessons form a
  chain (4/13 Tuggie → 4/12 Snorklie).
- **Menu-item correction (new):** the item to select in 4/13 is
  **Heyhoo (word 48)**, not Tuggie (word 44). Any assumption that the
  Tuggie lesson is reached by selecting Tuggie is **wrong** — an
  unlearned word cannot be selected (live "?" test, 2026-11-07), and
  the 4/13 6-item menu's item 5 is Heyhoo (`[1,2,3,4,48,0]`), not
  Tuggie. (Contrast with 4/12, where the reunion IS triggered by
  selecting Tuggie — there Tuggie is already learned.)
- **FLAG114 byte `0x0300217E` mask `0x04`** (given in the task) is
  **confirmed** by the flag arithmetic (114>>3=14, 114&7=2).

## 7. Open items / unknowns (do not guess)

1. **var146 stage advance (KEY OPEN ITEM).** The SWITCH is proven
   1-based by Capstone disassembly of `Event_CmdSwitch` (`0x080029fc`):
   value 0 falls through to the next command; value N≥1 jumps to
   target[N−1] (`subs r0,#1; lsls r0,r0,#2`). The op 0x29 (SEL=VAR)
   handler (`0x080030fd`) stores the raw byte-var value into the
   switch register (no +1). So the fragment's SWITCH maps var146=0/1
   → branch A (tale part 1, sets var146=1), var146=2 → branch B
   (the lesson, sets var146=2), var146=3 → branch C (tale part 3).
   The only code writers of var146 are =1 (`0x08096978`, branch A)
   and =2 (`0x08096a03`, branch B itself). So the code as written
   cannot advance var146 from 1 to 2 — the advance must come from the
   **NATIVE `0x08049401`**, which runs between SEL=VAR146 and the
   SWITCH and could modify the switch register (its disassembly shows
   a record-scan/counter helper calling flag-bit setters
   `0x080014b8`/`0x080014e0` and storing 5; its exact effect on the
   selector is not resolved), or from var146 already being 2 in the
   live save. **Live test:** watch var146 (`0x02003A22`) across
   Heyhoo selections. If it advances 0→1→2, the lesson fires on the
   2nd (or 3rd) Heyhoo selection. If it sticks at 1 and branch A
   repeats, keep selecting Heyhoo (the native may randomise the
   branch) until FLAG114 flips. Do **not** assume a fixed number of
   Heyhoo selections.
2. **FLAG306 live state.** Expected 0 (var52=0), but verify before
   the 4/13 attempt (byte `0x03002196` mask `0x04`). If it is already
   1, the 4/9 quest step is done and the 4/13 lesson can be attempted
   directly (after FLAG319).
3. **FLAG319 live state.** Expected 0, verify in 4/13 (byte
   `0x03002197` mask `0x80`). If already 1, the 6-item menu is
   available on the first SEL=5 interaction.
4. **FLAG118 (Heyhoo) live state.** Inferred 1 (Heyhoo is named in
   the live 6/14 SEL=7 menu), but verify (byte `0x0300217E` mask
   `0x40`). If 0, Heyhoo must be learned first (its lesson site is a
   separate trace) and the 4/13 path is blocked.
5. **Exact 4/9 trigger for var52=5 / FLAG306=1.** The fragment
   (`0x08091f83`–`0x08091ff4`) is reached on the var429==2 path, and
   DFS from the 4/9 entry reaches it from most SEL handlers (1, 2, 3,
   5, 6, 8, 9) via shared cutscene code, so the exact interaction
   (which NPC/tile, which menu item) is not pinned. The fragment is
   in 4/9's ordinary interaction flow. Live diagnostic: walk 4/9,
   interact with its NPCs, and watch var52 (`0x020039C4`) → 5 and
   FLAG306 → 1.
6. **Entity 16's exact live tile.** Statically (14,19) in the normal
   phase, (10,7) in the var430==14 phase. Confirm live by walking
   4/13 and reading SEL near the storyteller NPC.
7. **4/13 attr blob size.** The op 0x07 at `0x08096b1a` (LZ77
   `0x08347a0c`) decompresses to 3552 bytes, not the 4608-byte 48×48
   of the 4/12 blobs. It may be a different map layer or a smaller
   map (48×37). Its census finds only Tile A sel=2 (3 tiles) and zero
   SEL=5 tiles, which is consistent with SEL=5 being an NPC record,
   so this does not affect the trigger — but the attr census for 4/13
   is incomplete and should not be cited as a full map.
8. **The 6-item menu predicate (`0x080972a8`).** Not disassembled.
   Its table values (`0x001a` per item) match the standard menu
   predicate (`0x084aab54`), so it is assumed to be the learned-state
   check by analogy. If Heyhoo is learned, this does not matter for
   the attempt.
9. **Exact internal call path from the learn wrapper `0x080d01c4` to
   `Ham_ApplyPendingLearnedWord` (`0x0803369c`).** Same open item as
   snorklie §7.6: the wrapper CALLs `0x084aa0a0` and NATIVES
   `0x0803396d` / `0x08033a05` (same region as `0x0803369c`); the flag
   mechanism (word_id + 0x46) is confirmed by census, but the precise
   internal edge is not traced.
10. **The op 0x20 handler disassembly** (`0x08002b31`) was not usable
    (same limitation as snorklie §7.8); op 0x20's exact semantics were
    not re-derived here. The reclist findings rest on the walker
    decode + raw record parsing, which is consistent with the 4/12
    reclist.

## 8. Reference — addresses

| Item | Address / value |
|---|---|
| Tuggie SETVAR var118=44 | `0x080969bf` |
| Lesson fragment start | `0x0809694e` (SEL=VAR146; sole entry BRFLAG flag306 `0x0809684d`) |
| var146 SWITCH | `0x0809695b` (n=3 → `[0x08096969, 0x08096986, 0x08096a0c]`) |
| Heyhoo branch (menu item 5) | `0x08096832` |
| SEL=5 6-item menu | `0x08095d38` (items `[1,2,3,4,48,0]`, pred `0x080972a8`) |
| SEL=5 4-item menu (FLAG319==0) | `0x08095d17` (items `[1,2,3,4]`, pred `0x084aab54`) |
| FLAG319=1 (sole writer) | `0x080967da` (via SEL=5 menu item 1 Hamha, `0x080967a8`) |
| FLAG306=1 (sole writer) | `0x08091ff0` (4/9, after SETVAR var52=5 `0x08091fec`) |
| Learn routine (wrapper) | `0x080d01c4` |
| "You learned Tuggie!" TEXT | `0x0846c67d` (generic template, var9=44) |
| SEL=5 handler | `0x08095d09` |
| SEL=5 record | ent 16, sel 5, ext (40,0) (reclist `0x080e2a80`, rec5 `0x080e2a60`) |
| Entity 16 placement | tile (14,19) normal phase (`0x08096d93`); tile (10,7) var430==14 phase (`0x08096ebe`) |
| 4/13 entry | `0x08095b50` (scene-4 table `0x08466dc0` + 13×16) |
| 4/13 RELOAD exits | RELOAD 10, RELOAD 14 |
| FLAG114 (Tuggie) | byte `0x0300217E` mask `0x04` |
| FLAG118 (Heyhoo) | byte `0x0300217E` mask `0x40` |
| FLAG306 | byte `0x03002196` mask `0x04` |
| FLAG319 | byte `0x03002197` mask `0x80` |
| FLAG312 | byte `0x03002197` mask `0x01` |
| var146 | `0x02003A22` |
| var52 | `0x020039C4` |
| var41 | `0x020039B9` |
| var118 | `0x02003A06` |
| var9 | `0x02003999` |
| Event_CmdSwitch | `0x080029fc` (1-based, fall-through on 0) |
| op 0x29 (SEL=VAR) handler | `0x080030fd` (raw value, no +1) |
