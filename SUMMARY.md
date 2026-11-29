# HamHamPelago — summary

## The project in one paragraph

HamHamPelago is an Archipelago multiworld randomizer for Hamtaro: Ham-Ham
Heartbreak (GBA, USA release). [Static — Ghidra/hamtools] [Muse — live
BizHawk] It shuffles the 86 Ham-Chat words, the 12 couple reunions, and 54
flagged overworld checks into the Archipelago item pool, gates the seven areas
behind Access items, and reports checks from a BizHawk client that watches
game RAM. Status: done. The test suite passes 133 tests plus 14 subtests,
Generate works in all modes, fuzz passes 10/10 seeds, and the sphere report
shows all 187 checks reachable and beatable. [Muse — live BizHawk] The last
live end-to-end check ran 2026-11-17. Remote commit `4f7029a3` (2026-11-24).

## Routing

Ten regions. [Static — Ghidra/hamtools] Menu → Tutorial → Clubhouse (ungated).
The Clubhouse connects to Sunny Peak, Sandy Bay, Fun Land, Boo Manor, Wild
Woods, and Spat Tower. Sandy Bay connects to Hula Island. The Victory event
sits in Spat Tower.

Seven Access items gate the entrances, each locked to one unlock check:
Tutorial Seeds (Hamha lesson) → Sunny Peak; Oxnard Reunited → Sandy Bay;
Pashmina Reunited → Fun Land; Robot Reunited → Boo Manor; Strong Couple
Reunited → Wild Woods; Wild Woods Slingshot (Hamscope lesson) → Spat Tower;
Sea Captain Reunited → Hula Island. [Static — Ghidra/hamtools] The `free_areas`
option drops the Access requirements. The in-game side of the same gates:
area flags 64–71, world-map cursor var108 (1 Clubhouse, 2 Sunny, 3 Fun Land,
4 Sandy, 5 Boo, 6 Wild Woods, 7 Spat), and the var15 router (7→2/7, 8→2/8,
11→2/11, 14→2/14, 17→3/17, 1→7/1, 2→7/2). The var15 router indexes its table
at SEL−1, so var15=2 is the 7/2 value. [Muse — live BizHawk] That off-by-one
was found live on 2026-11-08 after a wrong assumption cost a day.

Sandy Bay does not need a reunion. [Static — Ghidra/hamtools] Flag 67 is the
unlock, and it is set by the Clubhouse chain, not by reuniting Oxnard.
Fun Land needs flag 386, set once in Sandy Bay 4/12 at the Pashmina award.
Spat Tower needs area flag 70 for world-map cursor 7. Flag 390 does not gate
anything in normal play: it has no setter in the shipped ROM except a debug
menu. [Muse — live BizHawk] Cursor 7 was entered live with flag 390 = 0.

Detail: `summaries/routing.md`. Raw: `raw/sunny_exits_trace_2026-11-12.md`,
`raw/hula_spat_static_2026-11-05.md`, `raw/worldmap_cursor_table_2026-11-07.md`.

## Memory map

Event flags: 96 bytes at `0x03002170`, flag N at byte `0x03002170 + (N>>3)`,
mask `1 << (N & 7)`. [Static — Ghidra/hamtools] Byte variables: 512 bytes at
`0x02003990`, VARn at base+n. Word variables follow. Learned-word count at
`0x03003DB0`. Loves at `0x0201D0CC`. Word learn flag = word_id + 70
(`WORD_FLAG_OFFSET`).

Key addresses: VAR15 `0x0200399F`, VAR108 `0x020039FC`, VAR125 `0x02003A0D`
(Hamtast chain), VAR209 `0x02003A61` (Spat defeat), VAR416 `0x02003B30`
(2.14 state), script pc `0x03002C50`, entity array base read from u32
`0x03002D88` (it moves per scene; never use a fixed address), record pointers
at `0x030021E0` (32 u32 pointers, dereference them).

Key flags: 67 Sandy Bay unlock, 137 Hamtast, 165 strap, 166/167/168 the three
boards, 235 Oxnard, 240 Arnie, 312 Pashmina, 388 Robot/Inventor, 400 Ending 1,
401 Ending 2, 402 Ending 3, 472 strap-given marker. [Muse — live BizHawk]
Correction: flag 168 is byte `0x03002185` bit 0, not `0x03002184`. The earlier
byte was flag 160, and two "3-board" probes were really 2-board probes. The
true 3-board give was re-verified live after the correction.

Detail: `summaries/memory-map.md`. Raw: `raw/flag165_census_2026-11-09.md`,
`raw/couple_flags_census_2026-11-08.md`, `raw/word_lesson_audit_2026-11-08.md`.

## Words and couples

86 Ham-Chat words, all traced to lesson sites. [Static — Ghidra/hamtools] 76
have sites; the 10 starters (Hamha, Hif-Hif, Tack-Q, Digdig plus Yep-P, No-P,
Scoochie, Lookie, Stickie, Scrit-T) have none by design. Learn flag = word_id
+ 70. Lesson chains are real gates: Heyhoo is the hub word (Tuggie, Offdoff,
Liber-T); Pakapaka gates Liber-T; Gasp-P chains to Hamteam. [Muse — live
BizHawk] All 86 words were learned live by 2026-11-11, the last being Might-T.

12 couples. [Static — Ghidra/hamtools] [Muse — live BizHawk] Six have
persistent detection: Oxnard (flag 235), Arnie (240), Pashmina (312),
Robot/Inventor (388), plus two word-flag proxies, Lovedove (flag 147) for the
Hamlift Duo and Dingding (flag 102) for Go-P/Closet Girl. The other six are
transient: selector plus loves increment only. A reunion while disconnected
cannot be recovered from RAM. That is a known limitation, not a bug to fix
by re-reading: the data is not there.

The game has 21 loves; only 12 are AP couples by design. [Guide — CutyRamzez]
[Guide — 23jasdog23] [Guide — Caiterz] The other nine map to word checks
(Ferris-wheel date → Luck-E, wedding → Vast-T, Bog + monkey → Might-T) or to
the ending (Hamtaro/Bijou). No couple check is missing.

Detail: `summaries/words-couples.md`. Raw: `raw/word_lesson_audit_2026-11-08.md`,
`raw/couple_detection_progress_2026-10-31.md`, `raw/walkthrough_gap_audit_2026-11-11.md`.

## Goals and victory

Two goals. `reunite_couples`: reunite the required number of couples
(default 12). `defeat_spat`: defeat Spat; the Spat Tower entrance needs only
its Access item by default. [User — live play] That decoupling was the user's
decision on 2026-11-16 ("a win is a win, encourages skips"). The old couple
gate survives as `spat_requires_couples`, default off. Victory also needs
Chukchuk + Hamteam in both goals.

Defeat is VAR209=3. [Static — Ghidra/hamtools] Single writer at `0x080CA932`,
reached only through the final-fight cutscene (VAR430==4), never reset. The
client watches flag 400 instead: it is set in the 7/3 epilogue on re-entering
the room (`0x080CA9F8`), the only vanilla setter, so a client connecting after
the epilogue still reports the win.

Three endings, independent in code. [Static — Ghidra/hamtools] Ending 1 =
defeat Spat (flag 400). Ending 2 = save all couples (flag 401, world-map
record routine `0x080DC450`, script gate only flag 440==0; Harmony teaches no
word despite the dialogue line). Ending 3 = win the Hula dance contest
(flag 402, var141 reaching 7 in Sandy Bay 4/14; Hamcheer is taught there if
not already known; there is no word-count gate). No ending has a credits roll.
Each unlocks one act in the Clubhouse performance menu.

Detail: `summaries/goals-endings.md`. Raw: `raw/endings_2_3_trace_2026-11-16.md`,
`raw/flag400_setsites_trace_2026-11-11.md`, `raw/var209_defeat_2026-11-07.md`.

## ROM patches

Four gameplay patches ship in the patched ROM, all in free `0xFF` space or
single-byte retargets. [Static — Ghidra/hamtools] [Muse — live BizHawk]

1. **Starter branch** (full_shuffle only): file `0x33748`, `4d 20` → `40 e0`.
   Stops the vanilla starter batch from pre-learning the six non-tutorial
   starters. The `42 e0` variant resets the game; never use it.
2. **Ent-19 reclist + place** (full_shuffle, starters_vanilla): new reclist
   at file `0x6CC600`, SEL-4 trampoline at `0x6CC614`, place trampoline at
   `0x6CC630`, retargets at `0x6741C`, `0x6743E`, `0x67155`. Fixes the 2.14
   post-give exit: ent 19 is absent at var125≥2 in the shipped ROM, so the
   player cannot leave 2.14 after giving Panda the boards.
3. **Might-T staging** (full_shuffle, starters_vanilla): reclist at file
   `0x6CC538`, trampoline at `0x6CC5B8`, entry call retarget at file
   `0xC4142`, RECORDS source at file `0xC43BA`. The 6/18 entry installer
   never places ent 25 (Bog) or ent 26 (monkey), so Might-T cannot be learned
   in the shipped ROM. The patch places them, gated on var198 (post-wedding).
4. **Sel-9 exit** (full_shuffle, starters_vanilla): file `0x606A5`,
   `84` → `8d`. The 2.9→2.12 transition calls the wrong entry of the room
   transition routine and spin-waits forever on var96==0.

`vanilla_words` gets none of these; it keeps the shipped ROM. All four were
verified by byte checks and unit tests. [Muse — live BizHawk] Live
verification of patches 2–4 was waived by the user on 2026-11-12; the waiver
is recorded, not hidden.

Detail: `summaries/rom-patches.md`. Raw: `raw/ent19_reclist_patch_design_2026-11-12.md`,
`raw/ent19_place_patch_design_2026-11-12.md`, `raw/mightt_deep_dive_2026-11-11.md`,
`raw/sel9_fix_design_2026-11-09.md`.

## The Archipelago client

`HamHamBizHawkClient` polls RAM through the BizHawk Lua connector.
[Muse — live BizHawk] Word checks report from the word flags plus the
learned-count guard: it reports nothing unless learned_count is non-zero and
equals the count of set word flags. That guard caught a real failure live in
2026-11-08, when injected words had bypassed the count. Overworld checks
report from their resolution flags. Couples report from persistent flags,
word-flag proxies, or transient selector+loves.

Two fixes matter. First, the re-report loop: on reconnect, the client resent
every check because `ctx.checked_locations` was empty until RoomUpdate landed.
It now tracks sent locations per socket (`_sent_locations`), cleared on a new
connection. Second, received items are now shown on screen: the client opts
in to the INCOMING and OUTGOING text categories, so the server's ItemSend
messages appear as an on-screen banner (e.g. "Player1 found their Sunflower
Seed Pack"). [Muse — live BizHawk] Verified live 2026-11-17 with a real
location check. The cheat `/send` does not produce a banner; only real checks
do.

Items arrive by direct RAM writes, never by calling the lesson routine: word
flags set, acquisition list appended, learned count incremented; seeds, acorns,
and rocks incremented with caps 999/50/999. A failed RAM read no longer
consumes a received item. A reunion while disconnected is lost (see above).

Detail: `summaries/client.md`. Raw: `raw/deliverables_checklist.md` (client
section), `HamHamPelago/Archipelago/worlds/hamham_heartbreak/Client.py`.

## Verification status

Live-verified in BizHawk: all 86 words learned; the full Hamtast chain
(var125 0→8, flag 137); the 2.2 flag-236 clear and SEL-5 exit; the 2.8 gate;
the minecart boarding; the Fun Land return route; the Wild Woods hops; the
Beach Jars; the 7/1 Spat Tower entry; couple reunions for Oxnard, Arnie,
Pashmina, Robot/Inventor, Go-P, and couple 9; the full AP loop (MultiServer,
BizHawkClient, 34 checks accepted in one session). [Muse — live BizHawk]

Static-only (no live run, by decision or by blocker): the defeat itself
(VAR209=3) — playable 7/2 is unreachable in this lineage because the 7/2
entry cutscene loops; the three ROM patches (live verification waived by the
user, 2026-11-12); the Sesam-E, Chukchuk, and Hamteam lessons (words arrive
as AP items; the lessons are blocked in the live lineage and do not block
seeds). Ending 2's exact firing condition is open: its record is dispatched
by native code, and whether it requires all 12 couples or flag 400 is
undetermined. [Static — Ghidra/hamtools]

The EU comparison (2026-11-28) is also static. [EU decomp / hamtaro-native]
Code is 97.9% identical between EU and US; English text is 99.7% shared;
English task scripts 98.2%; scene scripts 83.6%. Routing does not change on
a switch to EU: all 168 map descriptors match, all unlock gates match, and
all three US quirks (sel-9, Might-T staging, ent-19) are present in EU. A
switch would cost addresses only. It was not adopted: the port is EU-only and
Windows-only, and the user plays on Linux.

Detail: `summaries/verification.md`. Raw: `raw/hamtaro_native_eu_routing_2026-11-28.md`,
`raw/hamtaro_native_data_diff_spike_2026-11-28.md`.

## Known bugs and quirks

- **Sel-9 deadlock** (2.9→2.12): wrong CALL target, spin-waits on var96==0.
  Fixed by patch 4. [Static — Ghidra/hamtools]
- **Might-T staging** (6/18): ent 25/26 never placed. Fixed by patch 3.
  [Static — Ghidra/hamtools] [Guide — CutyRamzez] The guides describe the
  natural route (post-wedding, Bog + monkey in Wild Woods); the staging is
  missing, not merely story-gated. The deep dive settled that.
- **Ent-19 absent at var125≥2** (2.14): the entry placement routine has a
  three-gate chain and places only ent 29, ent 16, and hidden ent 15. Fixed
  by patch 2. [Static — Ghidra/hamtools] [Muse — live BizHawk] Verified
  absent live.
- **Shop boy blocks 2.13→2.14**: static collision rect with the sel-2 trigger
  inside it; Digdig has no effect. [Static — Ghidra/hamtools]
- **7/2 entry cutscene loops**: var15=2 reaches the cutscene but it never
  reaches free roam. [Muse — live BizHawk] Partly an artifact of a var15
  holder outliving the router dispatch; whether the in-game cutscene loops
  identically is unconfirmed in either region.
- **Flag 390 has no setter** in normal play; flag 2 likewise. Neither gates
  anything. [Static — Ghidra/hamtools]
- **Hamtast was wrongly called unlearnable**: the "mutually exclusive"
  verdict (lesson needs var125==7, reachable only via var125==2) missed that
  var125==7 is set in 2.8, not 2.14. [Guide — CutyRamzez] [Guide — 23jasdog23]
  [Guide — Caiterz] All three guides describe the natural route (give the
  boards and strap, go down to the lever, come back up). [Muse — live BizHawk]
  Verified live 2026-11-12: flag 137=1, var125=8, learned count 82→83.
- **Ta-Dah is missable** if couple 9 is done first (var130 passes its
  window). AP logic must not require it for defeat_spat. [Static — Ghidra/hamtools]
- **Loves==20 is unreachable in this lineage** (one writer, max about 12).
  Lineage-specific, not a game fact. [Muse — live BizHawk]

Detail: `summaries/open-questions.md`. Raw: `raw/mightt_deep_dive_2026-11-11.md`,
`raw/board_respawn_trace_2026-11-12.md`, `raw/flag390_how_set_2026-11-07.md`.

## Open questions and dead ends (do not redo)

Open: Ending 2's exact firing condition; the live flag-67 setter (only
debug-ladder sites found); the 7/2 loop (live, either region); persistent
markers for the six transient couples; the 35 unreportable overworld
locations (seed/acorn grants go through shared flag-less helpers, so
per-location reporting is impossible without a ROM patch); flag 189 shared
by Rainbow Key and Cave Acorn; currency re-injection on client restart
(bounded by caps, documented, deliberately not fixed).

Closed, do not reopen: FLAG2 and FLAG390 hunting; walking 2/1→2/11 or a
sel-2 ROM fix (no clean fix exists); the Hamtast lesson patch (removed, the
natural route exists); Seedric's FLAG239 (Path 2 is reachable before the
first trade, so the flag must not be adopted); the 5/2 world-map exit; rock
locations from type guesses (rocks have no per-site flag); the starter-leak
live run (waived); re-adding the required_couples gate to defeat_spat (user
decision, 2026-11-16).

Detail: `summaries/open-questions.md`.
