# Goals and endings

## The two AP goals

`reunite_couples`: reunite the required number of couples (option
`required_couples`, 1–12, default 12). The client counts server-acknowledged
AP couple checks, not loves or the love meter. `defeat_spat`: defeat Spat.
The Spat Tower entrance needs only its Access item by default.

[User — live play] The decoupling was the user's decision on 2026-11-16: get
rid of the required-couples part of defeat_spat and make repair-love its own
goal, because "a win is a win for archipelago, encourages skips". The gate
survives as its own option, `spat_requires_couples` (default off): when on,
the Spat Tower entrance also requires the `required_couples` count. The old
option `spat_without_couples` was removed; any saved YAML that sets it will
fail Generate. The goal choice itself was not renamed: `reunite_couples` is
the repair-love goal.

Victory needs Chukchuk + Hamteam as well, in both goals. [Static — Ghidra/hamtools]
That encodes the Love Shot / flag 202 Boss sequence: Harmony teaches
Chukchuk, then Hamteam, then the Love Shot, before the final fight.

## Defeat (VAR209=3, flag 400)

The fight is in Spat Tower 7/3. [Static — Ghidra/hamtools] SEL=3 intro sets
VAR209=1 (`0x080CA2B2`); SEL=1 with VAR430==4 runs the native fight;
VAR209=3 is set at `0x080CA932`. That is the single writer, reached only
through the final-fight cutscene, never reset. VAR96==1 is the fight-won
signal. Word 64 / flag 134 is learned only in the defeat fragment.

The win reports in the epilogue on re-entering 7/3: VAR209=4 (`0x080CA9F0`),
VAR207=5, flag 400=1 at `0x080CA9F8`, then a jump back to the room loop.
[Static — Ghidra/hamtools] Flag 400 is the "Ending 1 reached" marker and the
client's defeat watch. It is set by the epilogue only; the debug menu and one
piece of dead Clubhouse code are the other set sites. The client sends
CLIENT_GOAL when the goal byte is defeat_spat (1) and flag 400 is set, so a
client connecting after the epilogue still reports the win. Before this watch
was added (2026-11-13), defeat_spat mode could never report a win.

Only three checks are post-Spat in-game: Hamtast (id 167), Hamcheer (id 174),
and Hamour (id 709). Everything else is reachable pre-fight. That is why
Hamtast and Hamcheer are filler-only in logic (see `words-couples.md`).

[Muse — live BizHawk] The defeat itself was never verified live: playable 7/2
is unreachable in this lineage because the 7/2 entry cutscene loops. The
static VAR209=3 trace stands in. See `verification.md`.

## Ending 2 (flag 401, all couples)

Trigger: a world-map record routine at `0x080DC450`. [Static — Ghidra/hamtools]
Its only script-level gate is flag 440==0 (a transient "couples dance in
progress" guard). The sequence: Boss welcome (var40=12), a 20-routine
all-couples celebration dance, Harmony speech, then flag 401=1, flag 448=1,
var127=0, var108=1, var15=1, LOAD scene 1 (Clubhouse). Harmony teaches no
word, despite the "will teach you a new Ham-Chat!" line: there is no var118
set and no "You learned" text in the block. A native inside the routine could
in principle grant a word; that was not ruled out (open question).

The exact firing condition is open. The block is entered only through a raw
u32 pointer (record 4 of a 6-record table at `0x08467340`); the dispatcher is
native, and the record's data words are not decodable from script. Whether
it requires all 12 couples and/or flag 400 is undetermined.

Effects of flag 401: the Clubhouse performance menu gains the "Couples" act,
and three NPC lines change. No area opens or closes. Free play continues via
the flag 448 Clubhouse return.

## Ending 3 (flag 402, Hula dance contest)

Trigger: win the contest in Sandy Bay 4/14. [Static — Ghidra/hamtools] Var141
advances 1→2→3/4→5→7 through the classes (C, B, A, hula masters); the
fragment at `0x08097BD7` then teaches Hamcheer (word 74) if flag 144 is
clear, and sets flag 402=1. There is no word-count gate: the "dictionary
full" line plays unconditionally, and no learned-count check precedes the
flag. Ending 3 is the dance-master ending, not a learn-all-words ending.

Effects of flag 402: the Clubhouse menu gains the "Ham-Hams" act, and the
4/14 fragment becomes one-shot. Free play continues in place.

## The three endings together

Independent in code: no ending's routine checks another ending's flag.
[Static — Ghidra/hamtools] Ending 1 = defeat Spat, Ending 2 = save all
couples, Ending 3 = win the dance contest. None has a credits roll or a
title-screen return. The shared post-game reward is the Clubhouse
performance menu (`0x0804FB0F`, items 231–235: "Nightmare", "Duet",
"Couples", "Ham-Hams", "?????"). Each ending unlocks exactly one act: none
→ Nightmare only; Ending 1 → +Duet; Ending 2 → +Couples; Ending 3 →
+Ham-Hams. The menu's own trigger (which NPC or action opens it) was not
traced.

Var127 is the story-chapter variable: 0 = Clubhouse/free, 1–7 = area
chapters, 8 = post-game. Ending 2 resets it to 0.

## Raw files

- `raw/endings_2_3_trace_2026-11-16.md` — Endings 2 and 3, full trace
- `raw/flag400_setsites_trace_2026-11-11.md` — flag 400 census
- `raw/var209_defeat_2026-11-07.md` — VAR209 census and fight chain
- `raw/spat71_events_2026-11-07.md` — 7/1 events
- `raw/deliverables_checklist.md` — decoupling decision (2026-11-16)
