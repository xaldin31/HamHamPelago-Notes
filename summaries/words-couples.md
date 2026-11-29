# Words and couples

## The 86 words

All 86 Ham-Chat words are traced to lesson sites. [Static — Ghidra/hamtools]
76 have sites; the 10 starters have none by design (Hamha, Hif-Hif, Tack-Q,
Digdig, Yep-P, No-P, Scoochie, Lookie, Stickie, Scrit-T). Learn flag =
word_id + 70. The lesson template: BRFLAG learn-flag → skip; FLAG233=1; CALL
the lesson routine; SETVAR var118=<word id>; FLAG233=0.

Lesson chains are real gates, not flavour. [Static — Ghidra/hamtools]
Heyhoo is the hub word: it gates Tuggie → Snorklie, Offdoff, and Liber-T.
Pakapaka gates Liber-T. Gasp-P chains to Hamteam. The word list matches all
three fully-read guides exactly (86/86). [Guide — CutyRamzez]
[Guide — 23jasdog23] [Guide — Caiterz]

[Muse — live BizHawk] All 86 words were learned live by 2026-11-11. The last
was Might-T (flag 109, learned count 85→86). Blushie and Gofor were learned
via AP items, not at their lesson sites, in that lineage.

### Hamtast (word 67, id 167)

The hardest word in the game, and the one most likely to be re-derived
wrong. [Muse — live BizHawk] [Static — Ghidra/hamtools]

The chain runs on var125. Entering 2.14 and doing the Hamigos menu twice
sets var125=1. The Pakapaka menu sets var125=2. A Hamha lesson at var125=2
sets var125=3. Giving Panda the boards and strap adds the number of board
flags set: a true 3-board give at var125=3 reaches var125=6. The 2.8 gate
needs exactly var125==6, flag 472==1 (strap was set), and flag 165==0; it
sets var125=7. A Hamha lesson at var125=7 teaches Hamtast (flag 137=1) and
sets var125=8. Verified live 2026-11-12: flag 137=1, var125=8, learned count
82→83.

The earlier "unlearnable" verdict was wrong. It claimed the lesson (needs
var125==7) and the menu (reachable only at var125==2) were mutually
exclusive, missing that var125==7 is set in 2.8, not 2.14. [Guide — CutyRamzez]
[Guide — 23jasdog23] [Guide — Caiterz] All three guides describe the natural
route: give Panda the 3 boards and the strap, go down to the lever / first
floor, come back up, Hamha → Hamtast. The lever trip is the state transition
the trace had missed. The 1-byte lesson patch that was drafted for this
(`0x669D2`) was removed and must not be re-applied.

In AP logic, Hamtast and Hamcheer are filler-only. The Boss's board is
post-Spat in-game (flag 400, epilogue only) but reachable in logic once Hamha
is known, so a progression item placed at either check would soft-lock
defeat_spat seeds in practice. See `rom-patches.md` and `goals-endings.md`.

### Might-T (word 69, id 139)

[Muse — live BizHawk] Learned live 2026-11-11 in 6/18: flag 109=1, learned
count 85→86. The lesson requires the 6/18 entry with var198=4 and flag 197=1,
and flag 400 must be clear before entry or var198=7 blocks the lesson.

[Static — Ghidra/hamtools] The 6/18 entry installer never places ent 25 (Bog)
or ent 26 (monkey). That is missing staging, not a story gate: the deep dive
(`raw/mightt_deep_dive_2026-11-11.md`) ruled the story-gated reading out.
The ROM patch places them (see `rom-patches.md`).

### Blocked lessons

Sesam-E, Chukchuk, and Hamteam lessons are blocked in the live lineage.
[Static — Ghidra/hamtools] Sesam-E step 2 needs the 2/18 SEL-10 AUTO tile
with flag 163==1; the route resets to title. Chukchuk/Hamteam need the Boss
sequence at var209=0 and soft-lock. The words arrive as AP items and the
checks report through the flag cascade, so they do not block seeds. Do not
re-attempt the Boss dialogue for Gofor: Harmony teaches Gofor, Passchat, and
Tran-Q in the Clubhouse. [Guide — CutyRamzez] [Guide — 23jasdog23]
[Guide — Caiterz]

## The 12 couples

[Static — Ghidra/hamtools] [Muse — live BizHawk] Six have persistent
detection:

| AP couple | Pair | Detection |
|---|---|---|
| 1 | Oxnard / Pepper | Flag 235 |
| 2 | Arnie | Flag 240 |
| 3 | Hamlift Duo | Flag 147 (Lovedove, word-flag proxy) |
| 4 | Seamore / Barrette | Transient only |
| 5 | Pashmina / Penelope | Flag 312 |
| 6 | Sea Captain | Transient only |
| 7 | Robot / Inventor | Flag 388 |
| 8 | Sandy / Maxwell | Transient only |
| 9 | Blue Tail / Shy Girl | Transient only |
| 10 | Strong Couple | Transient only |
| 11 | Go-P / Closet Girl | Flag 102 (Dingding, word-flag proxy) |
| 12 | Howdy / Dexter | Transient only |

The other six are transient: award selector plus loves increment only. A
reunion while the client is disconnected cannot be recovered from RAM. The
failure mode is a missed check, never a misattributed one. Finding persistent
markers for the six transient couples is the largest open research item;
it needs new RAM work, not re-reading the traces.

The award selector values are 1–21, one per love. [Guide — CutyRamzez]
[Guide — 23jasdog23] The game has 21 loves; only 12 are AP couples by
deliberate design. The other nine map to word checks: Ferris-wheel date →
Luck-E, lost wallet → Trust-T, Ham Red + son → Hardihar, wedding → Vast-T,
inventor + wife → Wake-Q, Bog + monkey → Might-T, George (TV couple) →
Swellie, Cappy + Seedric → Hamboree. Hamtaro/Bijou is the ending, not a
check. No couple check is missing.

## Overworld checks

54 flagged overworld checks are in the pool, plus the 86 words and 12
couples: 152 in the pool, 187 in the catalog. [Static — Ghidra/hamtools] 35
overworld locations were removed because they have no per-site flag:
seed/acorn grants go through shared flag-less helpers, and rock grants have
no per-site flag at all. Three Ham-Jams were adopted in 2026-11-13 (Go Ham
Rangers flag 325, Monkey Salsa flag 328, Hamour flag 329). Gems (30, not 28)
are correctly excluded: rock/dig grants are a no-op for reporting.
[Guide — CutyRamzez] [Guide — 23jasdog23] The 30-gem count is from the
guides; the earlier working count of 28 was wrong.

## Raw files

- `raw/word_lesson_audit_2026-11-08.md` — all 86 lesson sites
- `raw/lesson_gates_hypotheses_2026-11-09.md` — hypothesised gates, labelled
- `raw/hamtast_var125_2to8_trace_2026-11-11.md`, `raw/board_respawn_trace_2026-11-12.md`
- `raw/mightt_deep_dive_2026-11-11.md`, `raw/mightt_wedding_chain_trace_2026-11-11.md`
- `raw/couple_detection_progress_2026-10-31.md`, `raw/couple_flags_census_2026-11-08.md`
- `raw/walkthrough_gap_audit_2026-11-11.md` — guides vs data, region labels, gems
- `raw/hamjam_flag_trace_2026-11-11.md` — Ham-Jam flags
- `raw/overworld_backlog_trace_2026-11-08.md` — why the 35 stay out
