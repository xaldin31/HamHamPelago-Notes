# Mapping progress — overworld / area / rock / lesson state (first pass, 2026-10-31)

Local notes only, NOT pushed to the repo. No flag was invented here and
nothing below was written into `locations.json` / `couples.json`.
Confidence labels: confirmed = emulator-poked or ROM-table-verified;
likely = ROM table / description evidence, needs the emulator poke check;
open = not yet established.

## Starting point (already known, restated for scope)

- `locations.json`: 173 overworld entries, 0 with `resolution_flags`.
  Categories: item 31, gift 20, event 19, dig 7, shop 5, chest 5.
  Word lessons (86) and couples (12) are the only client-reportable checks.
- Save persistence (KB `save.md`): only 512 byte vars, 256 word vars,
  96 bytes of event flags (768 bits), the opaque core block at
  `0x02002320` (0x270 bytes), rock records, acquisition order, learned
  count, scene/subscene. Any persistent overworld check must live in one
  of those, or in inventory ownership (below), or in a counter/record.
- The old BizHawk pipeline is no longer running (no MultiServer/EmuHawk
  processes at 17:25 EDT), so the emulator poke validation below is the
  next step, not something done in this pass.

## 1. Key-item ownership flags — the main overworld breakthrough

Mechanism (KB `items_words.md`, ROM-verified in this pass):
- Inventory menu rebuild at `0x08034c78` tests one flag per item ID.
- Menu-order table at `0x084a7ba0` is identity (0..47).
- Item-to-flag table at `0x084a7bd0`, read directly from the ROM in
  this pass: IDs 0..46 map to flags `0x009e + ID`, ID 47 maps to
  `0x009d`. Byte = `0x03002170 + (flag >> 3)`, mask = `1 << (flag & 7)`.
- Oilcan = ID 1 / flag `0x009f` is the only one emulator-confirmed
  (flag-only poke rebuilt the inventory slot).

Name mapping in this pass: decoded the item-description stream
(pointers at `0x084a7ea8`, offsets at `0x084a7e4a`). Descriptions are
one concatenated stream split by `[fc 04..]` markers; marker `fc(4+ID)`
starts ID's description. Names below are inferred from the description
text, so they are LIKELY except Oilcan. Items whose descriptions are
identical cannot be distinguished by this method alone (marked *).

| ID | Flag | Likely item (description evidence) |
|----|------|------------------------------------|
| 0 | 0x009e | ? "Used to pacify a child! So I've heard…" |
| 1 | 0x009f | Oilcan — CONFIRMED ("Filled to the brim with oil. Great on rust!") |
| 2 | 0x00a0 | ? "They look bad! They may cause a tummy ache." |
| 3 | 0x00a1 | ? "There's plenty of energy left for something…" |
| 4 | 0x00a2 | ? "An amazing hat made of real …" |
| 5 | 0x00a3 | ? "A booster seat for the smaller ones in need…" |
| 6 | 0x00a4 | ? "It says: …! Yummy! Thank you, ukiki." |
| 7 | 0x00a5 | Strap ("A strong strap made of leather.") |
| 8 | 0x00a6 | * wood piece ("A piece of wood that seems strong.") |
| 9 | 0x00a7 | * wood piece (same text) |
| 10 | 0x00a8 | * wood piece (same text) |
| 11 | 0x00a9 | Love Note (letter text, palm tree) |
| 12 | 0x00aa | Blue Marble |
| 13 | 0x00ab | Green Marble |
| 14 | 0x00ac | Red Marble |
| 15 | 0x00ad | Legendary Spoon ("The legendary … So mysterious…") |
| 16 | 0x00ae | Orange Hibiscus |
| 17 | 0x00af | * "Trade it for seeds at the beach house." |
| 18 | 0x00b0 | * same trade text |
| 19 | 0x00b1 | * same trade text |
| 20 | 0x00b2 | * same trade text |
| 21 | 0x00b3 | Riddle / Riddle Note (treasure-island riddle letter) |
| 22 | 0x00b4 | ? "A tasty ball, but don't say that to Coach!" |
| 23 | 0x00b5 | ? "Actual proof that you are a couple." |
| 24 | 0x00b6 | Flyer (Ham-Swap advert) |
| 25 | 0x00b7 | Journal Page (Boo Manor search note) |
| 26 | 0x00b8 | Gold Card |
| 27 | 0x00b9 | Silver Card |
| 28 | 0x00ba | Bronze Card |
| 29 | 0x00bb | Trash |
| 30 | 0x00bc | ? "A sturdy frame with nothing of value inside." |
| 31 | 0x00bd | Rainbow Key |
| 32 | 0x00be | Wave Key |
| 33 | 0x00bf | Ice Key |
| 34 | 0x00c0 | Moon Key |
| 35 | 0x00c1 | Sun Key |
| 36 | 0x00c2 | Star Key |
| 37 | 0x00c3 | Rubber Band ("You can use it as elastic…") |
| 38 | 0x00c4 | ? "A certified …! Perfect design!" |
| 39 | 0x00c5 | Medicine Fruit ("Tastes bad, but it cures most stomach pain.") |
| 40 | 0x00c6 | ? "Entry card for the new Ham-Chat contest." |
| 41 | 0x00c7 | Pooie Earrings Recipe (lists Ammonite / Banana Stone / Glass Beads) |
| 42 | 0x00c8 | ? "Perfect for the broken …" |
| 43 | 0x00c9 | Hot Spring Egg |
| 44 | 0x00ca | ? "Filled with the power of love." (Uni-Star / Peace Moon text follows) |
| 45 | 0x00cb | unknown — no description span (KB: IDs 45..47 need mapping) |
| 46 | 0x00cc | unknown — no description span |
| 47 | 0x009d | unknown — no description span |

Consequence, if the poke check confirms it: every overworld location
whose vanilla reward is one of these 48 key items IS reportable via its
ownership flag, with no new script flag needed. That covers, by name
matching against `locations.json`, at least: Strap, Rainbow Key, Board
(one of the wood IDs), Forked Branch (another wood ID), Blue/Green/Red
Marbles, Spoon, Flyer, Journal Page, Bronze/Silver/Gold Cards, Trash,
Star Key, Pooie Earrings Recipe, Slingshot components (Rubber Band),
Hot Spring Egg, Medicine Fruit, Riddle, Love Note. The wood IDs
(8/9/10) and the beach-house trade IDs (17..20) still need the item-name
table (not the description stream) to be assigned to Board / Forked
Branch / Jar / Banana etc.

## 2. Everything that is NOT a key item — different persistence

- Sunflower Seed Pack / Acorn: counters at `0x0201D0C2` / `0x0201D0C4`
  (caps 999 / 50). A seed/acorn "check" has no flag; in vanilla the
  one-time-ness of a seed pile must come from somewhere else (map
  object state or a story flag), not from the counter. Do NOT treat a
  counter increase as a check.
- Rock / Polished Rock: rock records, see §3. A rock pile's contents
  are record types, not a flag.
- Shop / Ham-Swap purchases: seed spend + key-item ownership flag
  (above) for the bought item; the shop itself has no per-purchase flag
  found in this pass.
- Gift / event rewards that are seeds, acorns or rocks: same counter /
  record problem. Gift rewards that are key items: ownership flag.
- Contest keys (Ice/Wave/Moon/Sun): IDs 33/35/32/34 above — these ARE
  key items, so their ownership flags are candidate resolution flags
  for the contest locations, even though those locations are currently
  filler-only in Rules.py. That does not change the logic proxy issue
  (in-game contest still needs all 86 words); it only gives a reporting
  path if the contest is ever made reportable.

## 3. Rock records — table decoded, "unresolved" closed

- Records: 64 slots at `0x0201BF90`, stride 4. First u16: low 7 bits =
  type ID, bits 7..11 = occupancy/state.
- Metadata at `0x08465E48`: exactly 60 four-byte entries (entry 60 is
  the start of the next table — pointer bytes `0x0846AB…`), so valid
  type IDs are 0..59. KB's "total entry count unresolved" is resolved.
- Decoded with `Menu_AllocateRockRecord` (`0x08009194`) and
  `Menu_GetRockRecordInfo` (`0x0800923C`):
  - Allocate writes the type into byte 0 and the metadata byte-1
    high 5 bits (`byte1 >> 3`) into record bits 7..11 as the initial
    state.
  - GetInfo output: +4 = metadata byte 0 & 3 (category), +5 =
    `(u16 >> 2) & 0x7F` (name selector), +6 = `byte1 >> 3` (initial
    state), +7 = record state, +8 = a byte-1-derived field (varies
    0/1/2 within the generic groups).
- Structure of the 60 types:
  - 0..29: category 2, name selector 1..30 in order, initial states
    5,5,5,5,5,5,2,2,3,4,4,3,4,2,4,3,3,3,3,3,2,2,1,2,2,2,1,1,1,1.
    These are the 30 distinct named rocks/gems.
  - 30..53: category 3, name selector 2, initial state 1 — 24 entries
    identical except the +8 field (groups of 8 with values 0, 2, 1).
    Likely generic / unpolished variants, not 24 distinct names.
  - 54..59: category 0, name selector 6 (54..56) or 2 (57..59),
    initial state 1, +8 field varying the same way.
- Still open for a real rock shuffle: which type ID each in-game rock
  pile / prize / shop rock actually gives (that type is chosen by the
  giving script's word array, e.g. `Event_AddRocksAnimated` at
  `0x0804B1E8`, or by map entity data — not yet traced per location),
  and what the +8 field and the polish state transitions mean.
  Rock-count reporting alone (displayed total at `0x0201D0C6`) is NOT
  a check, because it is recomputed from occupied records.

## 4. Area gates — no global area-unlock flag found

- Searched KB and save blocks: no per-area flag, no world-map unlock
  byte, and no entry in the 96-byte flag array is identified as an
  area unlock. In-game travel is by walking through exits, with story
  progression gating individual exits / NPCs, so the mapping target
  is per-exit blocking scripts, not one flag per area.
- The AP Access chain (Hamha→Sunny, Oxnard→Sandy, etc.) therefore
  stays logic-only until those per-exit gates are traced. Next step:
  pick one exit (e.g. Clubhouse→Sunny Peak, Sunny Peak→Sandy Bay) and
  find the script / native gate that blocks it before its story event.
- Not changed: `Unlocks.py` chain, Rules.py gates.

## 5. Lesson-completed vs word-known — still open, method set

- Learning native `Ham_ApplyPendingLearnedWord` (`0x0803369C`):
  new word sets its word flag, notification flag `0x0107`, appends
  the acquisition order, increments the learned count. Starter batch
  also sets `0x0108`/`0x0109`. No separate lesson flag is visible in
  that native.
- Raw ROM search for its call pointer found 88 sites, mostly a
  repeating 9-byte table at `0x0804DA6B` onward — that table needs
  decoding before any claim about a lesson script's extra flag writes.
- Next step: decode one concrete lesson segment (e.g. Boss Hamha
  lesson in the Clubhouse Ham-Jam room) end-to-end with
  `hamtools.events.walk`, and list every opcode `0x46` flag write in
  that segment excluding the word flag itself. If none exists, the
  lesson-completed flag does not exist for that lesson, and the
  cascade stays load-bearing (as documented in Client.py).

## 6. Persistent couple state — no change

- Re-confirmed the 2026-10-31 result: only Oxnard (`0x00EB`) and
  Arnie (`0x00F0`) have a clean single-write flag in their award
  segments; the other 10 AP couples have none in script analysis.
  No new persistent couple state was found in this pass (save blocks
  contain no per-couple array). Selector detection stays transient.

## Update — poke validation, 2026-10-31 evening (base ROM, BizHawk)

Menu access, established by playing, not from a supplied state:
- Start (Return) in free movement opens the Ham-Chat Dictionary
  (10/86 learned in vanilla: 4 tutorial + 6 starter words, confirming
  the earlier starter-words-known finding).
- Select (Space) in free movement opens the Status screen, with
  tabs Items / Gems / End Game. A on Items opens the Items screen,
  which rebuilds the list at `0x030038d0` (confirmed: empty list
  reads all `0xff`, then a poked flag appears in slot 0).
- Menu access is locked during scripted scenes (bedroom, Ham-Jam
  tutorial). Tutorial completion route used: Hamha, then Tack-Q,
  then Hif-hif, then Digdig, each chosen from the word menu when it
  appears; after Digdig, Boss dialogue continues to free movement
  in the Clubhouse main room (scene 1.1).

Flag -> item ID validation (loop poke script
`test_harness/poke_item_loop.lua`, driven by `/tmp/poke_item.txt`,
exit Items with B, re-enter with A, read `/tmp/inventory.json`):
- IDs 0..45 confirmed by slot-0 ID: flag `0x009e + ID` gives ID,
  for every flag 158..203, with two read races (flags 161 and 172)
  that returned an empty inventory file at read time; their IDs
  (3 and 14) follow the same ROM-table pattern and the neighbouring
  IDs, but were not directly read in that loop.
- Oilcan re-confirmed: flag 159 -> slot 0 = 1, screen shows
  "Oilcan / Filled to the brim with oil. Great on rust!".
- ID 44 confirmed by screen: flag 202 -> slot 0 = 44, screen shows
  "Love Shot / Filled with the power of love." (not Uni-Star).
- IDs 46 and 47 NOT validated: after flag 203 (ID 45) the loop's
  rebuilds for flags 204 and 157 returned the stale ID 45, and the
  game window then went permanently white (game logic still running
  in Lua dumps, scene 10.5, video blank). Whether the blank is
  caused by displaying ID 46/47 or is an unrelated renderer fault
  is not established. Treat 46/47 as unvalidated and do not assume
  they are displayable inventory items; they also have no
  description span, as noted above.
- Names for the ambiguous IDs (8/9/10 wood, 17..20 trade, plus
  0..6, 22/23, 30, 38, 40, 42, 45) were NOT captured in this session
  because the video blanked before their screenshots. The ID
  mapping above is sufficient to assign a resolution flag once a
  location's vanilla reward item is identified by name; the name
  capture for those IDs needs a fresh emulator session (replay
  tutorial, then poke only the ambiguous flags with a screenshot
  per flag, stopping before 46/47).

Lesson finding (§5, now answered in part):
- The only Hamha learning site in the ROM is the starter batch at
  `0x0804da66` (`2d 76 00 01` + learning native call), which also
  learns words 2, 3, 4, 7, 8, 9, 10, 13, 63 in order.
- No learning native call is reachable from the Ham-Jam room
  root 1.2 (`0x08052900`, walker BFS, 1631 commands). The Boss
  Ham-Jam lesson therefore does not learn words at all; it teaches
  use of words the starter batch already set. A separate
  lesson-completed flag cannot be a learning-native side effect.
  Flag writes in the immediate 1.2 segment include 0x0183, 0x018c,
  0x01ba, 0x01b9, 0x0102 (set, then cleared at `0x08052f92`),
  0x00ca, 0x02ad, 0x02ae, 0x00ea — none is identified as a
  Hamha-lesson-completed flag, and 0x0102/0x00ea are already known
  shared award-tail flags. The cascade therefore stays
  load-bearing, as documented in Client.py.

## Update — area exit trace, entry scripts only (2026-10-31 evening)

- Area entry scripts (Sunny 2.0 at `0x08057088`, Sandy 4.0 at
  `0x08084300`, Fun 3.0, Boo 5.0, Wild 6.0) all start with the same
  pattern: a `0x31` switch and a `0x33` branch, both to the same
  target just before the script's `0x0e` terminator. The `0x33`
  is flag 2, wanted 0 (opcode format: u8 wanted, u16 flag, ptr).
- Flag 2 is set exactly once, in the starter batch at
  `0x0804dac4` (`46 02 00 01`, after the learning calls). It is
  therefore a "game initialised" flag, not a per-area unlock.
  The entry branch only skips first-entry setup on later visits;
  it does not gate the area.
- Conclusion for the exit trace: the blocking script/flag is NOT
  in the destination area's entry script. It must be in the
  previous area: either a map warp (not an event script) or a
  gatekeeper NPC script in the source area (e.g. a hamster
  blocking the Sunny -> Sandy path until a Sunny story event).
  Finding that needs emulator position data for the border
  subscene, so it is folded into the fresh emulator session
  below, not answered statically here.

## Update — one rock-giving script traced (2026-10-31 evening)

- AddRock native is `0x0804af41`, called as opcode `0x1c` with
  2 extra bytes = u16 rock type ID directly (not a word array).
  18 call sites in the ROM, extra types: 28, 26, 22, 28, 24, 15,
  24, 29, 16, 9, 14, 29, 27, 18, 27, 28, 21, 21 — all in 0..29,
  i.e. the named category-2 rocks.
- Concrete script: Sunny Peak subscene 2.8 (root `0x0805ec20`,
  reached via walker BFS), text "You got ...!" at
  `0x0805f4bb`, then AddRock type 28 at `0x0805f4d3`, then
  AddRock type 26 at `0x0805f4df`. So that one event gives two
  named rocks, types 28 and 26, name selectors 29 and 27,
  initial state 1 for both.
- Metadata byte1 packing, from `Menu_GetRockRecordInfo`
  (`0x0800923c`): bits 3..7 = initial state (record bits 7..11),
  bits 1..2 = the GetInfo +8 field, bit 0 unused in that field.
  The +8 field is therefore a static per-type property, not a
  dynamic polish state: named types 0..5 have +8 = 2, types
  20/22/25/27 have +8 = 1, most others 0. Its UI meaning
  (gem vs rock vs polished variant) is still open, but it is
  not the polish transition — polish must act on the record
  state bits, whose initial values are the byte1>>3 table above.
- For a real rock shuffle, the per-location type is therefore
  simply the AddRock extra u16 at that location's script site;
  no word-array decoding is needed. What remains is mapping
  each AddRock site to a `locations.json` rock/dig location
  (18 sites, some giving two rocks in one script).

## Update — overworld reporting coding round, pushed (2026-10-31 evening)

- Only the two screen-confirmed flags were filled in
  `data/locations.json`: Sunny Peak - Ham-Swap: Oilcan ->
  flag 159 (0x009f), Clubhouse - Harmony's Love Shot ->
  flag 202 (0x00ca). No description-inferred flags were filled;
  a diff against remote before push showed exactly those two
  entries changed.
- `Client.py` now scans overworld locations with
  `resolution_flags` in the watcher, in addition to the
  existing couple-flag scan. Overworld locations are
  filler-only in Rules.py, so reporting one means the player
  obtained its vanilla key item, which is the check itself.
- Two new unit tests (flag set reports both, flag clear
  reports neither; Hamha set only for the live-game guard).
  One test bug was caught and fixed: Oilcan flag 159 is
  byte 19, mask 0x80, not 0x20.
- Full suite 92 passed (was 90), Generate 5/5.
- Pushed as commit `a3922e643e1eeac4c29ff4f16dc9d6b169df6b1d`
  (3 files, verified on remote main, no .gba).

## Update — Boss Hamha lesson, end-to-end decode attempt (2026-10-31 evening)

- Root 1.2 (`0x08052900`) is only a dispatch: byte var 0x60
  (quiz stage) branches to `0x08052a09`, `0x08052a30`,
  `0x08052a8b`, `0x08052b74`, then a 0x1d table to
  `0x08052b79/83/a1/97`, which are script calls to
  `0x084ad5f5/6a0/9d3/e8c1`. Those are stubs (native
  `0x08049ed1`, byte var 0x60 write, jump to
  `0x084ad607/6b2`), which dispatch again and call shared
  code at `0x084b1b7c`. The quiz is a stub-heavy chain, not
  a single linear script, and the word menu itself is a
  native UI, not a script flag write.
- Stronger, segment-local result: in the 1.2 segment itself
  (`0x08052900`–`0x08053520`), the only flag writes are
  387, 396, 441, 442, 685, 686 (set/cleared across several
  branches, i.e. stage progress, not per-word), shared
  award tails 0x00ea and 0x0102, Love Shot flag 202 at
  `0x08053066` (a different 1.2 sub-interaction, not the
  Boss quiz), and flag 3 cleared at `0x08053110`. No flag
  write in the segment is unique to Hamha success.
- Conclusion unchanged, now with the dispatch chain
  documented: there is no Hamha lesson-completed flag to
  report, and the word-lesson cascade stays load-bearing.

## Update — fresh emulator session, stuck in living room (2026-10-31 evening)

- Fresh EmuHawk session (Xvfb :99, window 2097295 again),
  3 Lua scripts loaded one at a time (separate xdotool
  type/key calls; a combined type+key call concatenates
  paths and the literal string "keyReturn" into the file
  dialog). Scripts: dump_inventory, poke_item_loop,
  dump_couple_ram, all active.
- Game reached bedroom free movement (200,136, scene 10/10)
  without a manual name entry — a QuickSave0.State was
  created at 18:38 during script loading, and the game
  appears to have advanced through title/name entry on its
  own during that period; the exact trigger is not
  established, do not rely on it.
- Bedroom navigation: Tab is fast-forward and helps a lot
  (normal speed ~0.75 px/s, Tab ~35 px/s). Beds block Left
  at x=184 for y=32..67. Down to the bottom snaps x to
  200, y=152 (railing gate). Right from the gate warped to
  the downstairs living room (blue floor, Boss pink-hat,
  table), scene still 10/10. Down there snapped to
  (32.5, 128.5), the same position that triggered the
  downstairs scene in the previous session.
- Menu is locked in the living room: Start, Select, L, R
  all did nothing, A facing Boss did nothing. This state
  is not a usable Items-screen state. Next attempt should
  start from title and play the intro/tutorial properly
  (name entry, bedroom dialogue, downstairs scene, Ham-Jam
  quiz) to reach Clubhouse main room, where menu access
  was verified, rather than continuing from this
  QuickSave/living-room state. Do NOT poke 46/47 in this
  state.

## Update — Sunny -> Sandy gate is Panda's bridge, not a flag (2026-10-31 evening)

- Bridge scripts in Sunny Peak (scene 2): attempt text at
  `0x080662b8d` ("There's no bridge… It's impassable."),
  Panda script at `0x080669ee` ("I can see that you two
  want to cross here. Sorry, but it's under repairs…").
- Panda needs boards and an item inserted as `[f6 0b]`
  (dialogue calls it glue). Progress is tracked by byte
  var 0x7d (stages 5, 6, 7, 8 in the 0x30/0x31 branches
  at `0x08066a2e`, `0x08066a45`, `0x08066a74` onward),
  not by a single gate flag. Completion text at
  `0x08066a74` ("I'm all finished with the bridge
  repairs!"), then a learning call for word 0x43.
- At completion, the script clears flags 0x00a5, 0x00a6,
  0x00a7, 0x00a8 (at `0x08066c07`–`0x08066c42`) — those
  are key-item flags for IDs 7, 8, 9, 10, i.e. the
  boards (and Strap, if ID 7 is Strap) are consumed by
  the bridge. This strongly supports wood IDs 8/9/10
  being boards, though their individual names are still
  not screen-confirmed.
- Completion also sets flags 0x01d8 (472) and 0x02d3
  (723) at `0x08066c46`, and the shared award-tail flag
  0x00ea at `0x08066aac`. Flag 472 is also the branch
  checked at `0x08066a26` for the completed state, so
  472 is the best single "bridge done" flag, but the
  gate itself is the board+glue quest, not 472 alone.
- Consequence for AP: in-game Sunny -> Sandy travel
  requires the vanilla bridge quest, regardless of the
  AP Sandy Bay Access item. Access remains logic-only,
  and this bridge quest is now documented as the
  in-game gate, not an unmapped flag.

## Update — ambiguous item names captured by screen, 2026-10-31 evening

- Fresh session, played properly from title: name entry
  (Hamtaro/Bijou), intro, bedroom dialogue, downstairs
  scene (Boss "Oh no" at living-room position 32.5,128.5),
  Clubhouse Ham-Jam quiz in order Hamha, Tack-Q, Hif-hif,
  Digdig (one wrong pick looped the quiz once, then
  Hif-hif selected correctly), Boss wrap-up in Clubhouse
  main room ("I've taught you all I can. So... Go get
  Bijou!"), scene changed to 1/1.
- Menu lock confirmed: Select did nothing in bedroom
  free movement and in the living room, and did not open
  Status in the Ham-Jam room while tutorial dialogue was
  pending. After tutorial completion, in Clubhouse main
  room scene 1/1, Select opened Status (Loves 0, Ham-Chat
  10, Seeds 10, Acorns 0, Rocks 0) and A opened Items.
  So menu access requires finishing the Boss tutorial
  and moving to the new zone, as xaldin31 suggested.
- Poke loop (21 flags, slot 0 read, screenshot per flag,
  all IDs matched flag-158 pattern, including flag 161
  = ID 3, resolving the earlier read race):
  ID 0 Rattle ("Used to pacify a child!"), 1 Oilcan
  (re-confirmed), 2 Bananas, 3 Battery, 4 Acorn cap,
  5 Training seat, 6 Monkey's note, 8 Board, 9 Board,
  10 Board (all three identical name, icon and text
  "A piece of wood that seems strong."), 17 Jar, 18 Jar,
  19 Jar, 20 Jar (all four identical, "Trade it for
  seeds at the beach house."), 22 Pineapple, 23 ID card
  ("Actual proof that you are a couple." — so ID Card
  is ID 23, not ID 38 as guessed earlier), 30 Picture,
  38 Slingshot ("A certified slingshot! Perfect
  design!"), 40 Entry card ("Entry card for the new
  Ham-Chat contest."), 42 Forked branch ("Perfect for
  the broken slingshot.").
- ID 45: slot 0 read 0x2d, but its screenshot came out
  white, and the game window then went permanently
  white again (Lua dumps still updating, so logic is
  alive, video blank). This time the blank followed
  ID 45, not 46/47, so it is NOT specifically caused by
  displaying ID 46/47 — it may be cumulative Items-screen
  reopening, or ID 45's own display. Either way, ID 45's
  name is still unknown, and IDs 46/47 remain unvalidated
  and must not be poked in a session that already blanked.
- Consequence: Board and Jar locations cannot be
  distinguished by item name alone (all Boards identical,
  all Jars identical); the flag ID is the only
  distinguishing data, so a Board/Jar location must be
  matched to its flag by its pickup script, not by name.
  Forked branch (42) and Slingshot (38) are a pair:
  Forked branch repairs the broken slingshot, so the
  Wild Woods Slingshot location's vanilla reward is
  likely Slingshot (38) or Forked branch (42) — check
  locations.json naming before assigning.

## Update — overworld reporting batch 2, pushed 2026-10-31

- Filled, by unique screen-confirmed name only:
  Training Seat 163, Bananas 160, Battery 161,
  Monkey's Note 164, Pineapple 180, ID Card 181,
  Forked Branch 200, Slingshot 196. Diff against remote
  main was exactly 8 hunks in locations.json.
- Client.py scan needed no logic change (it already
  scans any location with resolution_flags); only its
  comment was updated to list the batch. One new test
  (all 8 flags, correct byte/mask per flag) added.
- Full suite 93 passed (was 92), Generate 5/5.
- Pushed as commit
  f9bd52e5c66c1ff8e9ca1324cf93d6b84720c292
  (3 files, base a3922e6, verified on remote main,
  Client.py remote blob e39dd880 matches push).
- Reportable overworld locations are now 10 of 87
  non-word overworld checks. Boards (166/167/168) and
  Jars (175-178) remain unassigned: names identical,
  so they need pickup-script tracing, not name matching.

## Update — overworld reporting batch 3, pushed 2026-10-31

- Script-traced flag writes (walker, opcode 0x46, value 1)
  for all key-item flags 157-204, with scene attribution.
  Boss's Board = 168, confirmed by Clubhouse 1.1 text
  ("I've got one board that I don't need" -> "Great!
  It's yours" -> flag 168). Sandy Board = 166 in Sandy
  4.5, Boo Board = 167 by elimination (one Board flag
  per area scene, three Board locations). Contest keys
  are four separate switch branches in Clubhouse 1.1:
  Ice 191, Wave 190, Moon 192, Sun 193.
- Filled 27 flags: Boards 166/167/168, contest keys
  190-193, plus Strap 165, Hot Spring Egg 201, Rainbow
  Key 189, Legendary Spoon 173, Blue Marble 170, Love
  Note 169, Riddle Note 179, Orange Hibiscus 174, Green
  Marble 171, Trash 187, Flyer 182, Bronze Card 186,
  Journal Page 183, Gold Card 184, Silver Card 185,
  Red Marble 172, Star Key 194, Pooie Recipe 199,
  Medicine Fruit 197, Rubber Band 195. These are
  script-traced (flag write in matching area scene +
  ROM item-to-flag table), NOT screen-captured like
  batches 1-2; the Client.py comment says so.
- HELD: Jars 175-178. Four Jar flags, three beach
  pickups (scenes 4.2, 4.3, 4.4, 4.5), and the Jar Trade
  script in Sandy 4.6 *clears* Jar flags 175-178 in
  order while giving seeds, so trade is not a Jar flag
  set and Beach Jar 1-3 ordering is not established
  by scene-to-room mapping. Needs mGBA watchpoint
  gameplay or chest interaction-ID tracing.
- Full suite 94 passed (was 93), Generate 5/5.
- Pushed as commit aadeec3156a0b82344102fdc47c7f9b07cb47be9
  (3 files, base f9bd52e5, verified on remote main,
  Client.py remote blob cb8b21ba matches push).
- Reportable overworld locations now 37 of 87;
  total reportable checks 135 of 185 (86 word + 12
  couple + 37 overworld). Progression locations were
  already 98/98; this batch adds filler-only checks.

## Next steps, in order

1. Emulator poke validation of the key-item table: for each ID 0..47,
   set only its ownership flag, reopen the inventory, record which
   item name appears. This resolves the wood IDs (8/9/10), the
   beach-house trade IDs (17..20), IDs 0..6, 22/23, 30, 38, 40, 42, 44
   and IDs 45..47. This is the same method as the Oilcan confirmation.
2. One lesson segment decoded end-to-end (§5).
3. One area exit gate traced (§4).
4. One rock-giving script traced to its type ID (§3) — e.g. a named
   rock pile location from `locations.json`.
5. Only after 1–4 pass: write any confirmed flag into
   `locations.json` under the existing per-couple empirical rule
   (flag 0 before / 1 after in two independent captures for script
   flags; flag-only inventory poke for key items). Do not bulk-fill
   from description inference alone.

## Ghidra static analysis, 2026-10-31 evening (Ghidra 12.1 + pudii loader, hamtools project)

- Ghidra 12.1 + Temurin JDK 21 in ~/workspace/tools/ (persistent). pudii/gba-ghidra-loader cloned there, built by direct javac (Gradle daemon IPC fails in this VM); only fix was deleting an unused org.python.bouncycastle.util.Arrays import in GBACartrHeader.java. Extension installed in Ghidra user extensions dir; headless import auto-detects "GBA Loader", ARM:LE:32:v4t. Explicit -loader "GBA Loader" arg fails validation, auto-detect works.
- hamtools ghidra init: full auto-analysis timed out at 1800s (exit 124, program never saved). Re-ran init --force --no-analyze: succeeded, symbols applied, project saved. Selective make-func + decompile used thereafter, NOT full analysis. Decompiler caveat: no full analysis, so globals show as _DAT_ addresses, jumptable warnings, and function sizes are make-func estimates.
- Event_UpdateRescueAward (0x08034490) is a phase dispatcher, not the increment: reads byte var 0x61 (award phase), jumps via table at 0x080344e0 (phase*4). Table: 0:0x080344e4, 1:0x08034510, 2:0x080349dc, 3:0x08034594, 4:0x080349dc, 5:0x0803463c, 6:0x0803470c, 7:0x08034734, 8:0x0803479c, 9:0x080349dc, 10:0x080347dc, 11:0x080348a4; phase>10 goes elsewhere.
- AwardPhase1 (0x08034510): timer at award-struct+0x48 counts up; at 0x30 (48 frames) loves at struct+0x1c increments, copied to +0x44, byte var 0x60 cleared, Menu_DrawStatusCounter(0), sound 0x14c; at 0x60 (96 frames) phase=2, timer=0. So loves increments mid-animation, ~48 frames after phase 1 starts, not at award start. Selector is set before the award call and is not cleared by this phase, consistent with client polling.
- Ham_ApplyPendingLearnedWord (0x0803369c): pending word byte at 0x02003a06 (gHamChatPendingWord). If pending !=0, high bit clear: if flag (pending+0x46) already set, skip; else SetFlag(pending+0x46,1), append pending to acquisition array, increment learned count. This CONFIRMS word flag = word_id + 0x46 in compiled code, not just from the table. If pending == 0xff: sets flags 0x47,0x48,0x49,0x4a,0x4d,0x4e,0x4f,0x50,0x53,0x85 and acquisition 1,2,3,4,7,8,9,10,0xd,0x3f — exactly the 10 starter words — plus extra flags (one is 0x108, two via literals to resolve). High-bit pending clears the high bit and sets two flags (one is 0x108).
- Menu_BuildOwnedItemList (0x08034c78): clears 0x30 slots to 0xff, iterates 0x30 items, Event_GetFlag(table[i]) appends owned IDs in order, then sets a page/count byte by thresholds 0x11/0x19/0x21/0x29/0x30. Confirms 48-entry inventory list and flag-table lookup.
- Event_AddRockAnimated (0x0804af40): Menu_CountOccupiedRockRecords, Menu_AllocateRockRecord(type), on success SetFlag(0x13,1), on full SetFlag(0x13,0). Flag 0x13 is a rock-obtained transient, not a per-rock flag.
- Menu_AllocateRockRecord (0x08009194): scans 64 records stride 4, occupied if (u16 & 0xfff)>>7 != 0, first free slot gets byte0 = (old & 0x80)|(type & 0x7f), u16 |= (metadata byte1>>3)<<7, returns -1 if full. Menu_GetRockRecordInfo (0x0800923c): category = metadata byte0 & 3, name selector = (u16 & 0x1ff)>>2, initial state = metadata byte1>>3, record state = (u16 & 0xfff)>>7, static = (metadata byte1 & 7)>>1. Confirms earlier rock metadata parsing.
- Event_SetFlag (0x08001478) and opcode 0x46 handler Event_CmdSetFlag (0x08003b8c): flag byte = id>>3, bit = id&7, set/clear, handler reads 3 operand bytes (flag u16 + value u8) and sets operand advance 3. Confirms client flag logic exactly.
- Save_PackCoreBlock (0x08048f94): acquisition order copied to payload+0x338, 0x56=86 bytes, then 7 bytes (learned count etc.); Save_PackExtendedBlock (0x08049088): copies at +0x40 (0x68), +0x1e0 (0x70), +0x3a0, +0x3f8 (0x78), +0x5d8 (0x40), plus 9+9 bytes at +0x6d8. Roughly consistent with earlier save layout, offsets to re-check against kb/save.md before using.

## Continued static analysis, 2026-10-31 late evening (same Ghidra project, no full analysis)

### Award points commit (new, compiled-code confirmed)
- `Event_UpdateRescueAward` prologue (0x08034490-0x080344d0, disassembled, not just decompiled) runs on EVERY award call before phase dispatch:
  - r3 = 0x0201d0b0 (word-var base); r7 = [0x0201d0c8] = love-meter level, r6 = [0x0201d0ca] = love-meter points.
  - r2 = 0x02003990 (byte-var base); selector = byte var 0x79 at 0x02003a09; r5 = kLoveAwardPointWeights[selector] (table 0x084a7b88, literal at 0x080344d8; bytes 0-21: 0,4,3,3,4,4,2,2,4,2,2,2,2,2,4,3,2,2,3,2,2,2; sum of indexes 1-21 = 56).
  - points + weight is clamped to 0x38 (56): if sum > 56, r5 = 56 - points. So the increment is pre-clamped in the prologue, not at commit.
- Points commit is AwardPhase7 (0x08034734): struct+0x1a (points) += r5 (the clamped increment); if level*14 + 14 <= points, level++ and meter redraw (Menu_DrawLoveMeterFill/Frame), phase then 8/11. So: loves increments in phase 1 at 48 frames, points commit later in phase 7, level = floor(points/14) with cap 56 (levels 0-4).
- AwardPhase5 (0x0803463c), Phase6, Phase8, Phase10, Phase11 are sprite/animation/wait phases, NOT points logic. Phase0 (0x080344e4) is a short dispatch stub. Do not attribute points to them.
- Caveat: phase 1's early branch compares points against 0x44 (68); since points cap at 56 this branch is effectively always taken (animation path) unless points were poked above cap. Treat as a dead-ish guard, not a second cap.

### Currency caps in compiled code (confirm client caps)
- Event_AddSeedsAnimated (0x0804adc8): gain = min(requested, 0x3e7 - current) with cap literal 0x3e7 = 999 at 0x0804ae10. Event_RemoveSeedsAnimated (0x0804ae88): removal clamped so balance never goes below 0. Event_AddAcornsAnimated (0x0804b3b4): gain = min(requested, 0x32 - current), cap 50 literal in code. All three use the same animated-counter pattern (small gains animate per-unit, large gains jump). This confirms the client's 999 seeds / 50 acorns caps are the game's own caps, not AP inventions.

### Generic add natives (trade/shop arithmetic, not trade-specific)
- Native 0x08049400 (94 call sites, 5 extra bytes): copies extra bytes to a struct at +3..+7, then *ptr_at_+4 += byte_at_+3, and sets script condition bits via 0x080014b8 (bit 1, zero) and 0x080014e0 (bit 2, carry): zero set iff result == 0, carry set iff result < addend. It is a byte add-with-flags for script branching.
- Native 0x080494e0 (18 sites, 6 extra bytes): same pattern for u16: *ptr += u16_at_+2, carry iff result < addend, zero iff result == 0.
- 0x080014b8 / 0x080014e0 are just set/clear of condition bits 0x02 / 0x04 in a VM flag byte, not flag-setters. Do not confuse them with Event_SetFlag.
- In the Jar trade, per-jar loop calls are: byte-add 1 to 0x02003990, byte-add 10 to 0x02003991, word-add 10 to 0x0201d0bc (counters for the trade loop, not the wallet itself; wallet award happens later in the trade flow).

### Opcode 0x0d / 0x0e — CORRECTED 2026-11-05 (handlers were swapped here)
- Op 0x0d handler (`0x08001dbc`) is RELOAD subscene: `Scene_Load(current_scene, operand)` — the operand is a SUBSCENE index within the current scene. Op 0x0e handler (`0x08001df8`) is LOAD scene: `Scene_Load(operand, 0)` — the operand is a SCENE id. Decompile-proven in the 2026-11-05 Ghidra pass (report `ghidra_pass_2026-11-05.md` §0); the Ghidra symbol names ("Op0e_LoadScene" for 0x08001dbc, "Op0d_ReloadSubscene" for 0x08001df8) are also wrong. The earlier claim that "the 297 walked 0x0e sites with operand 10 are subscene-10 loads inside their own scenes, not area warps" was WRONG — op 0x0e operand 10 IS a load of scene 10 (world map), subscene 0. (Op 0x50 handler `0x08003db0` is var = Util_RandomRange(lo, hi) for byte or word vars.)
- Op 0x20's interaction-record pointer is at **+0x0e**, not +1 — earlier census "reclist" values (e.g. `0x0000000d`) were misreads. Operand layout: +0x01–+0x04 entity indices, +0x05 initializer options, +0x06/+0x08 map/coordinate limits, +0x0a collision-data pointer, +0x0e interaction-record pointer-list source.

### Jar trade: first-trade flag candidate 296 (NOT yet filled, needs the batch-4 decision)
- Sandy 4.6 trade segment (0x0808e8b8-0x0808ec91, walker-decoded): for each Jar flag 175/176/177/178 that is set, clear it, then run the three counter natives above. After the loop and trade dialogue, at 0x0808ec76 the script branches on flag 296 (0x0128): if already set, skip; else at 0x0808ec91 sets flag 296 = 1, then continues to post-trade dialogue.
- Flag 296 is written exactly once in the whole walk (0x0808ec91 = 1) and never cleared anywhere. That self-guarded, never-cleared pattern inside the trade flow is the strongest script-traced candidate yet for "Jar Trade (first trade)" in locations.json, whose own note already defines the AP check as the first trade.
- NOT filled in this round: the standing rule for new fills is script-trace plus the empirical check where feasible, and this turn was analysis-only. Candidate for batch 4: Jar Trade -> resolution_flags [296]. Before filling, confirm the 296 set is on the completed-trade path (not a cancelled-trade path) by checking the branch into 0x0808ec76 from the trade-success dialogue vs the no-jars dialogue at 0x0808e964-0x0808e9f9.

### Jar pickups: 4 flags, 3 beach locations (hypothesis, NOT a fill)
- Pickup flag writes (walker, set-only): 175 at 0x080874d9 (4.2), 176 at 0x08089dbf (4.3), 177 at 0x0808bc0f (4.4), 178 at 0x0808cc17 (4.5).
- Shared tail: 175 and 176 both also set 302 and 316; 177 also sets 300, 302, 316 (316 is cleared earlier in 4.4 at 0x0808b91f, so it is a 4.4-local transient, not a Jar marker); 178 sets neither 302 nor 316, and its segment is embedded in a story event that also sets 404 and 475 and places an entity after the pickup.
- Hypothesis (unproved): the three beach jars are 175/176/177 (4.2/4.3/4.4, sharing the 302 tail), and 178 (4.5) is a fourth tradable Jar from a non-beach source. Even under this hypothesis, the beach_club / dock_area / umbrella_area ordering among 175/176/177 is still NOT established. Do not fill any Jar flag on this basis; dynamic capture (room + flag together) is still the resolution path.
- Trade consequence worth noting: because the trade clears all four Jar flags, vanilla jars may be re-collectable after a trade. The 175 pickup guard (0x33 at 0x080874cc, target 0x08087426, an earlier exit path) reads as flag-set-gated, which would mean clearing re-arms it, but that exit path has not been fully traced, so re-arm is likely but unconfirmed. This would be consistent with locations.json marking Jar Trade repeatable while the individual jars are AP-once. The AP client only reports on set, so re-collection after a trade would not un-report, but a second trade must not re-report Jar Trade either; flag 296 staying set handles that.

## Batch 4 verification, 2026-10-31 late evening — flag 296 is NOT Jar Trade (correction, do not fill)
- Branch semantics confirmed by decompiling the handlers (Ghidra, same project): opcode 0x30 = branch if var == value; 0x31 = branch if var >= value; 0x32 = branch if var < value; 0x33 = branch if flag bit == sense, where the first operand byte is the sense (1 = jump if set, 0 = jump if clear). This confirms the earlier readings: trade loop branch 33 00 <jar> skips the clear when the jar flag is clear, pickup guard 33 01 <jar> skips the pickup when the jar flag is set.
- The 296 set segment (0x0808ec59-0x0808ec95) is reached ONLY from two Ham-Chat menu switches at 0x0808eb4f and 0x0808eb79 in Sandy 4.6. Decoding the surrounding show-text streams shows this is a different NPC's dialogue tree, not the trade:
  - Treasure hunter: greeting "Hello? Ham-haaa!!", intro "I'm a real-life, bona fide treasure hunter!", "I saw what you did! Grabbin' that [f6 15]! That means you want to solve the riddle!", tanning-oil / sesame-oil / olive-oil jokes.
  - First-time path (0x0808ec83, text 0x0848a3d6): "You got it! All the qualities of world-class treasure hunters! ... I'll tell ya a secret only I know... Somewhere close, an old tunnel leads to the treasure island. The only clues I've found are a [f6 15] and a [f6 19]." Then flag 296 = 1 at 0x0808ec91.
  - Repeat path (flag 296 already set): a random switch over joke secrets — bellybutton lint, nose hair, brown polyester pants, steamed spinach.
- The actual jar trade loop (0x0808e8b8-0x0808e964) is a separate interaction in the same subscene (captain's wife: "Welcome! Welcome!", jar-counting texts "Hmmm... [f6 15]. That's [value] [f6 01], right?", "Thanks again.", cancel text "If you change your mind, just drop on by."). Its completion sets no unique flag in the walked segment.
- Conclusion: flag 296 = treasure hunter's first-secret marker. Filling Jar Trade with [296] would have reported Jar Trade on first talking to the treasure hunter with zero jars traded. Batch 4 as conceived is CANCELLED; nothing was pushed. Jar Trade remains unreportable by a set-only flag, as originally recorded. Flag 296 has no matching entry in locations.json (no treasure-hunter-secret location exists there); do not invent one without a source check.

## Continued analysis, 2026-10-31 late evening — word-learn flags resolved, rock sites mapped

### Ham_ApplyPendingLearnedWord literal flags resolved: 263, 264, 265
- Literal-pool words read from ROM: 0x080336e4 = 0x107 (263), 0x080337fc = 0x107 (263), 0x08033800 = 0x109 (265), 0x0803384c = 0x107 (263); 0x108 (264) was already literal in the decompile. Full semantics from the decompile in /tmp/ghidra_decomp2.txt:
  - Normal learn (pending != 0, high bit clear): set word flag (pending + 0x46) AND flag 263.
  - Starter batch (pending == 0xff): set the 10 starter word flags AND flags 263, 264, 265.
  - High-bit pending (pending & 0x80, != 0xff): set flags 263 and 264, then clear the high bit (pending becomes the word id for a later call).
- Script-side, flags 263/264/265 are only written/checked in scene 10.4: checked at sequence entry (0x080d020c sense-0 on 263, 0x080d0214 on 265, 0x080d021c on 264), cleared near the end (263 at 0x080d0b21 and 0x080d0b5e, 264 at 0x080d0b62). They are global learn-state flags, not per-word or per-check flags.
- Consequence: never use 263/264/265 as a resolution flag for any location. They would fire on any word learn (263) or on the starter batch (264/265). No client change needed: the client scans word flags 0x47-0x9c and the learned count, and 263-265 sit outside that range. This closes the literal-pool follow-up from the first Ghidra round.

### Rock grant sites: 19 single + 10 batch, and why rock shuffle stays hard
- Single AddRockAnimated (0x0804af40) call sites, walker-verified, type = first u16 extra (corrects the earlier "18 sites" count to 19):
  - Sunny (scene 2, 9 sites): 2.8 types 28, 26; 2.12 type 22; 2.13 types 29, 28, 24 (also reached from 2.9); 2.19 type 15; 2.23 types 24, 29.
  - Sandy (scene 4, 3 sites): 4.13 types 16, 9; 4.15 type 14.
  - Boo Manor (scene 5, 6 sites): 5.1 types 29, 27; 5.7 types 18, 27, 28; 5.16 type 21.
  - Wild Woods (scene 6, 1 site): 6.11 type 21.
- Batch AddRocksAnimated (0x0804b1e8) call sites, 10 total, extra byte 0x22: Fun Land 3.4 (5 calls), 3.5 (1), 3.6 (3), Boo Manor 5.30 (1). Per kb, batch types come from an event word array, not from the call site, so batch sites cannot be typed statically.
- Mapping problem, stated plainly: rock types repeat across sites (type 29 at 2.13, 2.23, and 5.1; type 28 at 2.8, 2.13, 5.7; type 27 at 5.1 and 5.7; type 21 at 5.16 and 6.11), AddRock sets only the transient flag 0x13, and there is no per-site flag. locations.json has only 11 rock-ish entries (7 piles + 4 prizes/events) against 29 grant sites, which fits grant sites being largely repeatable dig sources rather than one-time checks.
- Consequence for rock_shuffle: a real implementation cannot be built on records or flags alone. It would need transient scene-context detection at grant time (same family as couple selector detection, but worse: a repeatable dig would re-fire), or a ROM patch that replaces grant sites. Until one of those is designed, rock_shuffle correctly stays a documented no-op and rock grants stay filler-only. Do not fill any rock location from a type-to-site guess.
