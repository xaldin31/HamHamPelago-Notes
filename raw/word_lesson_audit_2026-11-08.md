# Word Lesson Audit — HamHamPelago (2026-11-08)

Static-only audit + trace of all 86 Ham-Chat word lesson sites. Static analysis
only (hamtools walker + selective probes; no emulator, no ROM/repo edits).
Deliverable for the subagent task of 2026-11-08 19:42 EST.

## Method

- **Census:** hamtools walker (`g11_lib.py`, probe `wla_a.py`) — every op 0x2d
  SETVAR with var==118 (pending word) in the walker command map, plus a raw-byte
  scan for the pattern `2d 76 00 <val>` for values the walker missed.
  Lesson fragments follow a standard template, confirmed on every traced
  lesson: `BRFLAG <learn-flag> sense=1 -> skip; FLAG233=1; CALL 0x084aadf7;
  SETVAR var118=<word>; ... ; FLAG233=0`. The learn flag is always
  word_id + 70 (e.g. word 48 Heyhoo → FLAG118), matching words.json's
  flag = word_id + 0x46.
- **Census discrepancy — RESOLVED:** the first census reported 80 sites / 77
  distinct values vs 79 sites / 76 in-range values. The follow-up probe
  (all values, including out-of-range) shows **80 sites, 77 distinct values,
  of which one is out-of-range: SETVAR var118=255 at 0x080db28f** — a sentinel
  ("clear pending word") write, not a lesson. In-range: **79 sites, 76 distinct
  values** (73 single-site + 3 double-site: Dazzlie 17, Hardihar 54, Swellie 86).
  76 in-range values + 10 starters with no site = 86 words. ✓
- **Tracing:** for each un-traced word, `wla_b.py` finds the lesson fragment
  (walk back from the SETVAR site to the BRFLAG learn-flag gate), its sole
  caller (u32 ref scan), and `wla_j.py` / `wla_g.py` run a BFS with parent
  tracking from the room entry to the caller, giving the full trigger chain
  (SEL → menu → item → cutscene → lesson). Room assignment is pinned by a
  sweep: BFS from every scene-1/scene-2 subscene entry, reporting which
  entries reach each fragment.
- **What "traced" means here:** fragment address + room + trigger chain +
  gates are recorded from the static graph. **Attr/tile pinning** (exact tile
  or NPC position) was done for Sunny 2/2 only; for other rooms the SEL number
  + menu is pinned but the exact tile/NPC is not. **Live verification** of the
  20 newly traced chains has NOT been done (static only, per task).

## Headline result

| Category | Count |
|---|---|
| Traced before this pass (dedicated report or room table) | 56 |
| Partial before this pass (Bluhoo 45 — fragment+room+menu known, no dedicated report) | 1 |
| Traced in this pass (previously un-traced) | 19 |
| **Total traced after this pass** | **76** |
| Starters — no lesson site by design (known from the start) | 10 |
| **Total words** | **86** |
| **Still un-traced after this pass** | **0** |

All 19 previously un-traced words now have a fragment + room + trigger chain,
and Bluhoo (45) is completed. The remaining work on word lessons is depth,
not coverage: exact tile/NPC pinning outside 2/2, stage-var semantics, and
live verification (§5).

## (a) Audit table — all 86 words

Level: **D** = dedicated trace report · **R** = room-table entry in a big
static pass · **N** = traced in this pass · **S** = starter, no site by design.
Fragment = lesson-fragment start (BRFLAG learn-flag gate), or the SETVAR site
where the fragment is an inline tutorial teach (no gate). SETVAR = the
SETVAR var118=<id> address.

| id | Word | Flag | Level | Room | Fragment | SETVAR | Report / ref |
|---|---|---|---|---|---|---|---|
| 1 | Hamha | 71 | S | — | — | — | starter, no site |
| 2 | Hif-Hif | 72 | S | — | — | — | starter, no site |
| 3 | Tack-Q | 73 | S | — | — | — | starter, no site |
| 4 | Digdig | 74 | S | — | — | — | starter, no site |
| 5 | Smoochie | 75 | N | Sunny 2/2 | 0x08058f19 | 0x08058f2a | this report §3 |
| 6 | Gossip-P | 76 | N | Sunny 2/2 | 0x08058ed4 | 0x08058ee5 | this report §3 |
| 7 | Yep-P | 77 | S | — | — | — | starter, no site |
| 8 | No-P | 78 | S | — | — | — | starter, no site |
| 9 | Scoochie | 79 | S | — | — | — | starter, no site |
| 10 | Lookie | 80 | S | — | — | — | starter, no site |
| 11 | Scrub-E | 81 | R | Fun Land 3/2 | 0x080712ef | 0x08071382 | funland_static_2026-11-05.md §4 |
| 12 | Hamlift | 82 | D | Sunny 2/20 | 0x0806cb49* | 0x0806cb62 | lovedove220_report.md |
| 13 | Stickie | 83 | S | — | — | — | starter, no site |
| 14 | Mega-Q | 84 | N | Sunny 2/17 | 0x08068478 | 0x08068489 | this report §3 |
| 15 | Hamteam | 85 | D | Fun Land 3/12 | 0x0807cb2d | 0x0807cb42 | chukchuk_hamteam_lessons_2026-11-07.md |
| 16 | Go-P | 86 | R | Boo 5/32 | 0x080af86f | 0x080af880 | boo_static_2026-11-05.md §4 |
| 17 | Dazzlie | 87 | R | Sandy 4/7 (+4/15 dup) | — | 0x08090257 (+0x080994bd) | sandy_bay_report.md §3 |
| 18 | Delin-Q | 88 | R | Fun Land 3/6 | — | 0x0807558c | funland_static_2026-11-05.md §4 |
| 19 | Blash-T | 89 | R | Fun Land 3/3 | — | 0x08072066 | funland_static_2026-11-05.md §4 |
| 20 | Lost-T | 90 | R | Fun Land 3/7 | — | 0x08076924 | funland_static_2026-11-05.md §4 |
| 21 | Snorklie | 91 | D | Sandy 4/12 | — | 0x080953d3 | snorklie_lesson_2026-11-07.md |
| 22 | Fend-D | 92 | R | Sandy 4/5 | — | 0x0808d5db | sandy_bay_report.md §3 |
| 23 | Twirlie | 93 | R | Fun Land 3/12 | — | 0x0807cbc0 | funland_static_2026-11-05.md §4 |
| 24 | Luck-E | 94 | R | Fun Land 3/14 | — | 0x0807eae2 | funland_static_2026-11-05.md §4 |
| 25 | Trust-T | 95 | R | Fun Land 3/7 | — | 0x08076969 | funland_static_2026-11-05.md §4 |
| 26 | Minglie | 96 | R | Fun Land 3/12 | — | 0x0807cb81 | funland_static_2026-11-05.md §4 |
| 27 | Koochi-Q | 97 | R | Fun Land 3/1 | — | 0x0806ff2f | funland_static_2026-11-05.md §4 |
| 28 | Chukchuk | 98 | D | Fun Land 3/1 | 0x0806fed1 | 0x0806fee7 | chukchuk_hamteam_lessons_2026-11-07.md |
| 29 | Bye-Q | 99 | R | Wild 6/8 | 0x080b8fcf | 0x080b8fe9 | wild_static_2026-11-05.md §5 |
| 30 | Stead-E | 100 | R | Boo 5/16 | — | 0x080a5422 | boo_static_2026-11-05.md §4 |
| 31 | Hamspar | 101 | R | Boo 5/11 | 0x080a0bf6 | 0x080a0c14 | boo_static_2026-11-05.md §4 |
| 32 | Dingding | 102 | R | Boo 5/3 | — | 0x0809c0a1 | boo_static_2026-11-05.md §4 |
| 33 | Nok-Nok | 103 | R | Boo 5/15 | 0x080a40b7 | 0x080a40d1 | boo_static_2026-11-05.md §4 |
| 34 | Pushie | 104 | R | Boo 5/15 | 0x080a410d | 0x080a4127 | boo_static_2026-11-05.md §4 |
| 35 | Tiptop | 105 | R | Fun Land 3/17 | — | 0x08081f37 | funland_static_2026-11-05.md §4 |
| 36 | Zuzuzu | 106 | N | Clubhouse 1/1 | 0x080519b6 | 0x080519c7 | this report §3 |
| 37 | Goodgo | 107 | R | Fun Land 3/5 | — | 0x0807451d | funland_static_2026-11-05.md §4 |
| 38 | Vast-T | 108 | R | Wild 6/9 | 0x080b9f47 | 0x080ba059 | wild_static_2026-11-05.md §5 |
| 39 | Might-T | 109 | R | Wild 6/18 | 0x080c5655 | 0x080c566f | wild_static_2026-11-05.md §5 |
| 40 | Clingie | 110 | D | Wild 6/12 | 0x080be425 | 0x080be43f | boutique_word40_exit_2026-11-07.md |
| 41 | Hamscope | 111 | D | Wild 6/13 | — | 0x080bf056 | lesson613_2026-11-06.md |
| 42 | Thank-Q | 112 | R | Wild 6/15 | 0x080c1b5b | 0x080c1b71 | wild_static_2026-11-05.md §5 |
| 43 | Hampact | 113 | R | Wild 6/19 | 0x080c6509 | 0x080c651f | wild_static_2026-11-05.md §5 |
| 44 | Tuggie | 114 | D | Sandy 4/13 | — | 0x080969bf | tuggie_lesson_2026-11-07.md |
| 45 | Bluhoo | 115 | N | Sunny 2/2 | 0x08058e8f | 0x08058ea0 | this report §3 (was partial) |
| 46 | Oopsie | 116 | N | Sunny 2/6 | 0x0805d7e8 | 0x0805d802 | this report §3 |
| 47 | Sesam-E | 117 | D | Sunny 2/7 | 0x0805e741 | 0x0805e752 | sesame_lesson_2026-11-07.md |
| 48 | Heyhoo | 118 | N | Sunny 2/2 | 0x08058f5e | 0x08058f6f | this report §3 |
| 49 | Fussfuss | 119 | R | Sandy 4/3 | — | 0x0808a413 | sandy_bay_report.md §3 |
| 50 | Ta-Dah | 120 | D | Sandy 4/1 | 0x0808580a | 0x0808581f | tadah_flag173_2026-11-06.md |
| 51 | Hulahula | 121 | R | Wild 6/1 | 0x080b2765 | 0x080b277a | wild_static_2026-11-05.md §5 |
| 52 | Nopookie | 122 | R | Boo 5/15 | 0x080a4163 | 0x080a417d | boo_static_2026-11-05.md §4 |
| 53 | Perksie | 123 | R | Boo 5/26 | 0x080aba36 | 0x080aba5a | boo_static_2026-11-05.md §4 |
| 54 | Hardihar | 124 | R | Fun Land 3/11 + Boo 5/24 | — | 0x0807a45f + 0x080aa147 | funland_static_2026-11-05.md §4; boo_static_2026-11-05.md §4 |
| 55 | Flipflop | 125 | R | Boo 5/14 | 0x080a2d20 | 0x080a2d3a | boo_static_2026-11-05.md §4 |
| 56 | Rubrub | 126 | N | Sunny 2/23 | 0x0806e104 | 0x0806e11a | this report §3 |
| 57 | Hamigos | 127 | N | Sunny 2/10 | 0x080623c5 | 0x080623df | this report §3 |
| 58 | Wake-Q | 128 | D | Wild 6/6 | 0x080b5b25 | 0x080b5b36 | sel17_spat_exit_2026-11-06.md |
| 59 | Gogo | 129 | N | Sunny 2/3 | 0x0805a338 | 0x0805a349 | this report §3 |
| 60 | Blushie | 130 | N | Sunny 2/11 | 0x08062a46 | 0x08062a57 | this report §3 |
| 61 | Putput | 131 | D | Sunny 2/17 | — | 0x08068bbb | putput_lesson_2026-11-06.md |
| 62 | Offdoff | 132 | N | Sunny 2/11 | 0x08062df6 | 0x08062e07 | this report §3 |
| 63 | Scrit-T | 133 | S | — | — | — | starter, no site |
| 64 | Pooie | 134 | D | Spat 7/3 | 0x080ca801 | 0x080ca81d | var209_defeat_2026-11-07.md |
| 65 | Liber-T | 135 | D | Sunny 2/14 | — | 0x080668a2 | liber214_report.md |
| 66 | Bloat-T | 136 | D | Sunny 2/20 | 0x0806cb49* | 0x0806cbfe | lovedove220_report.md |
| 67 | Hamtast | 137 | N | Sunny 2/14 | 0x08066a89 | 0x08066a9f | this report §3 |
| 68 | Bestest | 138 | N | Sunny 2/17 | 0x08068c49 | 0x08068c5a | this report §3 |
| 69 | Pakapaka | 139 | N | Sunny 2/18 | 0x08069ce7 | 0x08069cf8 | this report §3 |
| 70 | Wait-Q | 140 | D | Wild 6/13 | — | 0x080beffd | lesson613_2026-11-06.md |
| 71 | Thump-P | 141 | R | Boo 5/4 | — | 0x0809ce2c | boo_static_2026-11-05.md §4 |
| 72 | Gasp-P | 142 | D | Sandy 4/5 | 0x0808d580 | 0x0808d595 | gasp_p_lesson_2026-11-07.md |
| 73 | Hamboree | 143 | N | Sunny 2/5 | 0x0805c436 | 0x0805c452 | this report §3 |
| 74 | Hamcheer | 144 | R | Sandy 4/14 | — | 0x080978f0 | sandy_bay_report.md §3 |
| 75 | Gofor | 145 | N | Clubhouse 1/1 | 0x0805055b | 0x08050560 | this report §3 |
| 76 | Jamout | 146 | D/R | Sandy 4/1 | — | 0x08085862 | sandy_bay_report.md §3 (couple-9 award handler region) |
| 77 | Lovedove | 147 | D | Sunny 2/20 | 0x0806cb49* | 0x0806cbaf | lovedove220_report.md |
| 78 | Tinglie | 148 | R | Sandy 4/1 | 0x080857c7 | 0x080857dc | sandy_bay_report.md §3 |
| 79 | Blanko | 149 | R | Sandy 4/6 | — | 0x0808edf1 | sandy_bay_report.md §3 |
| 80 | Hambond | 150 | R | Sandy 4/6 | — | 0x0808ee9b | sandy_bay_report.md §3 |
| 81 | Bizzaroo | 151 | R | Sandy 4/6 | — | 0x0808ee46 | sandy_bay_report.md §3 |
| 82 | Greatchu | 152 | R | Sandy 4/10 | — | 0x08092c34 | sandy_bay_report.md §3 |
| 83 | Tran-Q | 153 | N | Clubhouse 1/1 | 0x080504e8 | 0x080504ed | this report §3 |
| 84 | Passchat | 154 | N | Clubhouse 1/1 | 0x08050475 | 0x0805047a | this report §3 |
| 85 | Lalalala | 155 | N | Clubhouse 1/1 | 0x080505ce | 0x080505d3 | this report §3 |
| 86 | Swellie | 156 | R | Boutique 9/4 | 0x080ce3ff | 0x080ce410 | hula_spat_static_2026-11-05.md §5 |

\* 12/66/77 share the 2/20 lesson routine 0x0806cb49 (word-gated: Hamlift FLAG82,
Lovedove FLAG147, Bloat-T FLAG136); the SETVAR addresses are the per-word
teach sites inside it. Jamout (76) is listed D/R: no dedicated report, but the
sandy_bay_report §3 entry pins it to the couple-9 award handler region
0x0808545e–0x08085862, so it counts as traced at room-table level.

Corrections to prior guesses, established by this pass's room sweep:
- Gogo (59) is in **2/3**, not 2/5. Hamboree (73) is in **2/5**.
- Oopsie (46) is in **2/6**. Hamtast (67) is in **2/14**. Rubrub (56) is in
  **2/23**, not 2/24. Offdoff (62) and Blushie (60) are in **2/11**, not 2/10
  (Hamigos 57 is the 2/10 one). All five Clubhouse words are in **1/1**
  (the tutorial), not spread across Clubhouse rooms.

## (b) Prerequisite ranking — why each word matters

Ranking is by downstream impact: words that gate other lessons, couple
reunions, area unlocks, or the defeat_spat chain rank highest. Sources:
couples.json required_words (confidence "provisional" — may differ from
traced mechanics), locations.json required_words counts, Rules.py, and the
lesson reports. **Assumption (labelled):** couples.json required_words is
taken at face value where no traced mechanic contradicts it; where a trace
contradicts it (e.g. couple 5's menu item is Tuggie, not Tack-Q/Lookie),
the trace wins.

### Lesson → lesson chains (established by traces)

| Chain | Evidence |
|---|---|
| Heyhoo (48) → Tuggie (44) → Snorklie (21) | Tuggie gates: Heyhoo learned (FLAG118=1, inferred). Snorklie gates: Tuggie learned + FLAG312==0. |
| Gasp-P (72) → Hamteam (15) → Goodgo (37) → Blash-T (19) | Hamteam menu item is Gasp-P. Goodgo menu item is Hamteam. Blash-T menu item is Goodgo. |
| Bluhoo (45) → Oopsie (46) | Oopsie menu item 5 is Bluhoo (2/6 SEL-8 menu [1,2,3,4,45,0]). **New this pass.** |
| Heyhoo (48) → Offdoff (62) | Offdoff menu item 5 is Heyhoo (2/11 SEL-7 menu [1,2,3,4,48,0]). **New this pass.** |
| Pakapaka (69) → Liber-T (65) | Liber-T menu case 5 is Pakapaka (2/14 sel-4). Open decision (b): encode as AP logic. |
| Heyhoo (48) → Liber-T chain (2/20 case-5 menu) | The 2/20 shared lesson routine is entered via sel-4/sel-5 menu case 5 (Heyhoo). |
| Ta-Dah (50) → Clingie (40), Wake-Q (58) | Clingie gates: Ta-Dah learned + FLAG201. Wake-Q gates: Ta-Dah learned + FLAG173. |
| Thump-P (71) → Go-P (16) | Go-P menu item 5 is Thump-P; offered only while VAR159!=4 (before the couple-11 award). |
| Scrub-E (11) → couple 7 award | couples.json required_words for couple 7. |
| Jamout (76) → couple 12 award | couples.json required_words for couple 12; also location-required by Moonlight/Coffin Acorn. |

### Ranked list (highest value first)

1. **Heyhoo (48)** — the hub word. Gates Tuggie → Snorklie; gates Offdoff;
   gates the 2/20 Liber-T/Hamlift/Lovedove lesson routine (case-5 menu item);
   is the 7/1 FLAG422 event word (Heyhoo→FLAG674); is a couple-8
   requirement; is location-required (Forked Branch). **Traced this pass
   (§3).**
2. **Pakapaka (69)** — gates Liber-T (open decision (b)) and is a couple-2
   (Arnie) requirement. **Traced this pass (§3).**
3. **Bestest (68)** — couple-2 (Arnie) requirement. **Traced this pass (§3).**
4. **Hamigos (57)** — couple-3 (Hamlift Duo) requirement; granted as the tail
   of the Arnie reunion cutscene in 2/10. **Traced this pass (§3).**
5. **Offdoff (62)** — couple-8 (Sandy/Maxwell) requirement + location-required
   (Battery). Gated on Heyhoo. **Traced this pass (§3).**
6. **Bluhoo (45)** — couple-1 (Oxnard/Pepper) requirement; gates Oopsie.
   **Completed this pass (§3).**
7. **Gasp-P (72)** — gates Hamteam → Goodgo → Blash-T; couple-8 requirement.
   Already traced (dedicated report); fired live 2026-11-08 during the Jar 4
   chain.
8. **Tuggie (44)** — gates Snorklie; is the couple-5 reunion menu item
   (contradicts couples.json's Tack-Q/Lookie listing — trace wins). Already
   traced (dedicated report).
9. **Ta-Dah (50)** — gates Clingie + Wake-Q; couple-6 (Sea Captain)
   requirement; MISSABLE (VAR130 window 5/6 — closes once couple 9 advances
   VAR130 past it). Already traced (dedicated report).
10. **Scrub-E (11)** — couple-7 requirement. Already traced (room table).
    Related: the couple-flags census (2026-11-08, couple_flags_census_2026-11-08.md)
    found **FLAG388 as a clean persistent flag for couple 7** (set 0x0808180b
    in Fun Land 3/17, VAR144==5 quest-complete) — 4/12 couples now have
    persistent flags, up from 3/12.
11. **Jamout (76)** — couple-12 requirement + location-required. Already
    traced (room table).
12. **Dingding (32)** — couple-11 requirement; also the word-flag proxy for
    couple 11 itself (FLAG102, single lesson site in the award fragment —
    per the couple-flags census; adopting the proxy would make the Dingding
    word check and the couple-11 check share a flag, and requires correcting
    couples.json, which lists Dingding as a prerequisite when it is a
    reward). Already traced (room table).
13. **Thump-P (71)** — gates Go-P (16); Go-P is a couple-10 requirement.
    Already traced (room table).
14. **Nopookie (52)** — gates the Wild Woods unlock (FLAG389) via the 5/30
    8-item menu item 7. Already traced (room table).
15. **Chukchuk (28) / Hamteam (15)** — the Love Shot chain feeding
    defeat_spat (Clubhouse 1/2 Boss: Chukchuk → FLAG441, then Hamteam →
    FLAG202). Both already traced (dedicated report). Both windows close
    (Chukchuk at var144=6; Hamteam at var167>=5 / var168>=2).
16. **Progression-only words with no known downstream** (all traced this
    pass): Gogo (59), Rubrub (56), Smoochie (5), Gossip-P (6), Mega-Q (14),
    Hamtast (67), Hamboree (73), Blushie (60). Their value is as progression
    checks (all 8 are in the 45-word progression set) and as logic coverage;
    none appears in couples.json required_words or locations.json
    required_words.
17. **Tutorial words** (36, 75, 83, 84, 85): taught in the 1/1 intro
    sequence; progression checks only. Lowest tracing priority — now traced.

### Words the world-code decisions still need (unchanged by this pass)

- (b) Encode Liber-T ← Pakapaka prerequisite (now trace-confirmed:
  Liber-T menu case 5 is Pakapaka; Pakapaka site pinned to 2/18).
- (c) Encode Boss/Hamlift sequence as AP logic (Chukchuk → Hamteam chain).
- The `static_completion_2026-11-05.md` §8 claim — "all 86 word lessons are
  ungated by design" — is **not supported by the traces**: at least the
  lesson→lesson chains above are real gates (menu items offered only when the
  prerequisite word is known), and several lessons have hard stage gates
  (var144<6, var167<5, VAR130∈{5,6}, FLAG391). The claim should be treated as
  superseded for AP-logic purposes; the per-word gates in §3 and the earlier
  reports are the evidence base.

## (c) Per-word details — traced in this pass (20 words)

Common template (all 20): the lesson fragment is `BRFLAG <learn-flag>
sense=1 -> skip; FLAG233=1; CALL 0x084aadf7; SETVAR var118=<id>; ...;
FLAG233=0`, except the four 1/1 tutorial words 75/83/84/85, which are taught
inline with no learn-flag gate (see §3.19). "SEL" is the OP41 selector value
in the room's main loop (table[SEL−1] indexing). Menu items are word ids:
1 Hamha, 2 Hif-Hif, 3 Tack-Q, 4 Digdig, 10 Lookie, 13 Stickie, 45 Bluhoo,
48 Heyhoo. All fragment/room/trigger claims below come from BFS paths from
the room entry (probes `wla_b.py`, `wla_j.py`, `wla_g.py`); stage-var
meanings are labelled assumptions where unpinned.

### 3.1 Heyhoo (48) — Sunny 2/2 — flag 118

- Fragment: **0x08058f5e**; SETVAR var118=48 at **0x08058f6f**.
- Trigger: 2/2 main loop (0x0805815a) → OP41 → VAR96 → SWITCH n=7
  (0x08058189) → **SEL=6** (target[5] 0x08058d52) → long cutscene fragment
  (CALL 0x0805930d, TEXTs 0x0847228e / 0x0847229b / 0x084722c2 / 0x084722d0 /
  0x084722eb, FLAG702=1) → CALL 0x08058f5e (lesson).
- Gates: FLAG118==0 (lesson skip); FLAG16-gated branches inside the cutscene
  (FLAG16's meaning unpinned — likely a 2/2 quest-stage flag); FLAG702=1 is
  set in the cutscene immediately before the lesson CALL.
- Attr pinning (2/2, blob 0x08276ffc, 42 rows × 48): the SEL=6 tile is the
  **0x0406 strip at row 14, cols 3–12**. (SEL=5 has no attr tile — see
  Smoochie.)
- Caveats: the cutscene is long (56 BFS nodes); the exact runtime branch
  taken through the FLAG16 checks depends on live FLAG16. The lesson fires
  at the cutscene tail. **Highest-value word in the audit (§2).**

### 3.2 Bluhoo (45) — Sunny 2/2 — flag 115

- Fragment: **0x08058e8f**; SETVAR var118=45 at **0x08058ea0**.
- Trigger: 2/2 main loop → SWITCH n=7 → **SEL=3** (target[2] 0x08058758) →
  CALL 0x084a9eee → 4-item menu [1,2,3,4] (0x0805875d) → **item 1 (Hamha)**
  (target[0] 0x0805877e) → FLAG237=1, TEXT 0x08471a2c → CALL 0x08058e8f.
- Gates: FLAG115==0 (lesson skip); FLAG237==0 (first-talk flag, set in the
  fragment); var126!=3 (BR var126==3 → 0x0805890b skips the lesson).
  **Assumption / open item:** var126 has NO =3 writer anywhere in the ROM
  (writers are =1 at 0x0805d48e, =2 at 0x0805d5d6, =4 at 0x0805d6f5), so the
  var126==3 branch is probably dead — but var126 could be written natively,
  so this is not proven.
- Attr pinning (2/2, blob 1): the SEL=3 tile is **0x0003 at (11,21), (12,21),
  and row 14 cols 15–17**. In blob 2 (0x08277204) the row-14 strip is 0x0004
  instead (see §3.5) — the two blobs are room variants, likely pre/post
  Oxnard reunion (FLAG235).
- Caveats: the earlier putput report cited the 5-item menu [1,2,3,4,13] at
  0x08058e03 as Bluhoo's menu — that menu is SEL=7's menu (§3.3 note); the
  Bluhoo lesson CALL is reached from the SEL-3 4-item menu, not the 5-item
  menu. The 5-item menu's item 5 (Stickie) goes to 0x08058e57 (FLAG703 set),
  not to a lesson.

### 3.3 Smoochie (5) — Sunny 2/2 — flag 75

- Fragment: **0x08058f19**; SETVAR var118=5 at **0x08058f2a**.
- Trigger: 2/2 main loop → SWITCH n=7 → **SEL=5** (target[4] 0x080589ca) →
  long cutscene fragment (movement/NATIVE waits, TEXTs 0x08471f90 /
  0x084720a8 / 0x08471fb5 / 0x08471fc4 / 0x0847201c, SETVAR var230=2 then 0)
  → FLAG680=1 → CALL 0x08058f19 (lesson).
- Gates: FLAG75==0 (lesson skip). The cutscene's NATIVE 0x080495d1
  `BR var0==4` waits are movement conditions (exact semantics unpinned).
- Attr pinning: **no SEL=5 attr tile in the 2/2 map** — the trigger is
  presumably an NPC record (reclist not decoded in this pass) or a
  var-gated placement. Open item.
- Caveats: 113-node BFS path; the lesson is the cutscene tail.

### 3.4 Gossip-P (6) — Sunny 2/2 — flag 76

- Fragment: **0x08058ed4**; SETVAR var118=6 at **0x08058ee5**.
- Trigger: **2/2 entry cutscene, not the main loop.** Entry (0x08058134):
  BRFLAG flag235 (Oxnard awarded) → main loop if set; else **BR var126==4
  → 0x08058155 → CALL 0x08059014** → cutscene (FLAG679=1, TEXTs 0x08471bba /
  0x08471c08, SETVAR var225/var226=1) → CALL 0x08058ed4 (lesson).
- Gates: FLAG235==0 (Oxnard not yet awarded) **and** var126==4 on entry;
  FLAG76==0 (lesson skip). var126=4 is written at 0x0805d6f5 (in 2/6-area
  code — the 2/2 quest var is advanced elsewhere in Sunny Peak).
- Caveats: entry-triggered lessons fire once on room entry; if the player
  enters 2/2 with var126!=4 (or after FLAG235 is set) the window is missed
  unless re-entry with the right state is possible. **Assumption:** var126
  can still be 4 after the Oxnard reunion is complete — unverified live.

### 3.5 2/2 attr map (shared by §3.1–3.4)

Two blobs (op 0x07 at 0x080599c1 → 0x08276ffc; op 0x07 at 0x080599cb →
0x08277204), each 42 rows × 48 cols. SEL tiles (raw values):

| Value | Cells | SEL / handler |
|---|---|---|
| 0x0003 | (11,21), (12,21), row 14 cols 15–17 (blob 1 only) | SEL 3 → Bluhoo menu |
| 0x0004 | row 14 cols 15–22 (blob 2 only) | SEL 4 → 4-item menu (0x08058848) |
| 0x0007 | row 12 cols 30–34 (both blobs) | SEL 7 → 5-item menu [1,2,3,4,13] |
| 0x0401 | row 35 cols 11–21 (both blobs) | SEL 1 → NATIVE door stub (exit) |
| 0x0406 | row 14 cols 3–12 (both blobs) | SEL 6 → Heyhoo cutscene |

SEL 2 (NATIVE door stub, 0x080586ff) and SEL 5 (Smoochie cutscene) have no
attr tiles — presumably NPC-record triggers. The blob 1→2 difference at row
14 (0003 strip → 0004 strip, cols 15–22) is **assumed** to be the pre/post
Oxnard-reunion variant (entry branches on FLAG235); the (11,21)/(12,21)
cells' blob-2 values were not censused — open item.

### 3.6 Hamigos (57) — Sunny 2/10 — flag 127

- Fragment: **0x080623c5**; SETVAR var118=57 at **0x080623df**. Sole caller:
  CALL at **0x08061f8b**.
- Trigger: 2/10 entry (0x080616d0) → main loop → SWITCH n=9 (0x08061720)
  → **SEL=4** (target[3] 0x08061cf7) → long cutscene fragment (108 BFS
  nodes; CALLs, TEXTs, SETVAR var19=1 at 0x08061f75) → CALL 0x080623c5.
- Gates: FLAG127==0 (lesson skip). var19=1 is set in the cutscene just
  before the lesson (var19 is the "reunion in progress" var, also seen in
  the Bog/sel-17 chain).
- Caveats: consistent with MEMORY's note that the Arnie reunion tail grants
  Hamigos. Attr/tile pinning not done for 2/10 (SEL=4's tile/NPC unpinned).
  Couple-3 requirement.

### 3.7 Blushie (60) — Sunny 2/11 — flag 130

- Fragment: **0x08062a46**; SETVAR var118=60 at **0x08062a57**. Reached by
  fall-through from the cutscene fragment at 0x08062a1a (no u32 ref to the
  fragment start — it is a SWITCH-target tail).
- Trigger: 2/11 entry (0x080625f0) → main loop → SWITCH n=8 (0x0806263e)
  → **SEL=6** (target[5] 0x080627a8; also reachable from SEL=7 when
  var38!=2, see §3.8) → 6-item menu [1,2,3,4,13,0] (0x080627ae) → **item 5
  (Stickie)** (target[4] 0x080629fa) → CALL 0x084aef7a → SEL=VAR419 →
  SWITCH n=3 (0x08062a0c) → **target[0] (VAR419==1)** 0x08062a1a → CALLs,
  TEXTs 0x08475415 / 0x0847541f → fall-through → lesson.
- Gates: FLAG130==0 (lesson skip); VAR419==1 (stage var — **meaning
  unpinned**); Stickie learned (menu item 13 offered only if known — pred
  table 0x08063618). The lesson tail also sets SETVAR var41=3.
- Caveats: room is **2/11, not 2/10** (the 0x08062xxx code block is shared
  by both rooms' entries; the sweep pins this fragment to 2/11 only).
  Attr/tile pinning not done for 2/11.

### 3.8 Offdoff (62) — Sunny 2/11 — flag 132

- Fragment: **0x08062df6**; SETVAR var118=62 at **0x08062e07**. Reached by
  fall-through from the cutscene fragment at 0x08062dd7.
- Trigger: 2/11 entry → main loop → SWITCH n=8 → **SEL=7** (target[6]
  0x080627d7) → BR var38==2 → 0x080627e6 → 6-item menu [1,2,3,4,48,0]
  (0x080627ec) → **item 5 (Heyhoo)** (target[4] 0x08062ccc) → cutscene
  (movement, CALLs, TEXTs) → fragment 0x08062dd7 (TEXTs 0x084754cc /
  0x08475511) → fall-through → lesson.
- Gates: FLAG132==0 (lesson skip); **var38==2** (the SEL-7 handler branches
  on var38: ==2 → Heyhoo menu / Offdoff path; !=2 → falls through to the
  Stickie menu / Blushie path, §3.7); **Heyhoo learned** (menu item 48
  offered only if known). The lesson tail sets SETVAR var41=4.
- Caveats: var38 is the 2/11 quest-stage var (**writers not censused in
  this pass — meaning unpinned**). Room is 2/11, not 2/10. Attr/tile
  pinning not done for 2/11. Couple-8 requirement + location-required
  (Battery).

### 3.9 Bestest (68) — Sunny 2/17 — flag 138

- Fragment: **0x08068c49**; SETVAR var118=68 at **0x08068c5a**. Fall-through
  tail (no u32 ref).
- Trigger: 2/17 entry (0x08067e20) → var37 branches (==6 → 0x080681b7;
  ==5 → 0x08068387) → main loop → SWITCH n=10 (0x08067e6f) → **SEL=8**
  (target[7] 0x08068167) → BRFLAG flag266 sense=1 → skip; 4-item menu
  [1,2,3,4] (0x08068188) → **item 1 (Hamha)** (target[0] 0x08068b2a) →
  CALLs → BRFLAG flag268 → CALL 0x084b499f → BRFLAG flag131 (Putput
  learned) → BRFLAG flag269 → lesson.
- Gates: FLAG138==0 (lesson skip); flag266==0 (else the SEL-8 handler is
  skipped); flags 268/269 are one-shot dialogue-stage flags (**exact
  semantics unpinned**). FLAG131 (Putput learned) is a **dialogue branch,
  not a hard gate**: if Putput is learned the chain jumps ahead to
  0x08068c2a and still reaches the lesson.
- Caveats: attr/tile pinning not done for 2/17. Couple-2 (Arnie)
  requirement.

### 3.10 Mega-Q (14) — Sunny 2/17 — flag 84

- Fragment: **0x08068478**; SETVAR var118=14 at **0x08068489**.
  Fall-through tail.
- Trigger: **2/17 entry cutscene.** Entry (0x08067e20): BR var37==6 →
  0x080681b7; **BR var37==5 → 0x08068387** → SWITCH n=3 (0x08068396) →
  target[0] 0x080683aa → BRFLAG flag12 → SWITCH n=1 → 0x080683da:
  SETVAR var37=3 → CALL 0x080690fd → BRFLAG flag16 sense=0 → 0x08068436
  → CALLs → BRFLAG flag267 sense=1 → back to main loop (skip) → CALL
  0x084acaa0 → CALL 0x084b4571 → lesson.
- Gates: **var37==5 on 2/17 entry**; FLAG84==0 (lesson skip); flag267==0
  (else skip back to main loop); flag16 branch (see caveat).
- Caveats: **flag12 is a live Up-button flag** (FLAG10–13 are live
  per-frame button flags, recomputed by native 0x080498f5 — see MEMORY.md),
  so the BRFLAG flag12 in this entry chain reads the live Up button. Its
  role here is unresolved — possibly the entry fragment is shared with a
  movement check, or the branch distinguishes which door the player entered
  by. Do not treat it as a persistent gate. var37 is the 2/17 quest var
  (writers not censused in this pass). Attr pinning N/A (entry-triggered).

### 3.11 Pakapaka (69) — Sunny 2/18 — flag 139

- Fragment: **0x08069ce7**; SETVAR var118=69 at **0x08069cf8**.
  Fall-through tail of the menu-item-5 fragment.
- Trigger: 2/18 entry (0x08069460) → var37 branches (==6 → 0x080699c7;
  ==5 → 0x080699e4) → main loop → SWITCH n=13 (0x080694af) → **SEL=7**
  (target[6] 0x080696fb) → BRFLAG flag350 sense=1 → skip; SETVAR var18=19;
  BRFLAG flag16 sense=1 → skip → 6-item menu [1,2,3,4,10,0] (0x08069728)
  → SWITCH n=6 → **item 5 (Lookie, word 10)** (target[4] 0x08069cbf) →
  SETVAR var1=19; CALLs; BRFLAG flag139 (already-learned check) → CALL
  0x084b6317 → fall-through → lesson.
- Gates: FLAG139==0 (lesson skip, checked twice in the chain); flag350==0
  (else the SEL-7 handler is skipped); flag16==0 (else skip to 0x08069760);
  Lookie learned (menu item 10 is a starter word, so always known —
  no practical gate).
- Caveats: attr/tile pinning not done for 2/18. **Gates Liber-T (65)**
  (open decision (b)) and is a couple-2 requirement.

### 3.12 Gogo (59) — Sunny 2/3 — flag 129

- Fragment: **0x0805a338**; SETVAR var118=59 at **0x0805a349**. Sole caller:
  CALL at **0x0805a234**.
- Trigger: 2/3 entry (0x08059ab0) → main loop → SWITCH n=8 (0x08059ae9)
  → **SEL=8** (target[7] 0x08059eca) → SEL=VAR0 → SWITCH n=4 (0x08059ee2)
  → BRFLAG flag16 sense=0 → 0x08059f69 → SEL=VAR122 → SWITCH n=4
  (0x08059f6c) → **target[0]** 0x0805a1fb → CALLs (0x0805a5e9, 0x0805a3b8,
  0x0805a414, 0x0805a5f8, 0x0805a59d, 0x0805a607) → CALL 0x0805a338.
- Gates: FLAG129==0 (lesson skip); flag16 branch; VAR0 and VAR122 stage
  switches (**meanings unpinned** — writers not censused in this pass).
- Caveats: room is **2/3, not 2/5** (prior guess corrected by the sweep).
  Attr/tile pinning not done for 2/3. The intermediate SWITCH targets
  (VAR0 target[1..3], VAR122 target[1..3]) were not decoded — the lesson
  is on target[0] of both.

### 3.13 Hamboree (73) — Sunny 2/5 — flag 143

- Fragment: **0x0805c436**; SETVAR var118=73 at **0x0805c452**. Sole caller:
  CALL at **0x0805beef**.
- Trigger: **2/5 entry cutscene.** Entry (0x0805b8c0) → CALL 0x0805be33 →
  **BR var111==2 → 0x0805be3e** → chain of CALLs (0x0805c6fb, 0x0805c70a,
  0x0805c4c4, 0x0805c719, 0x0805c728, 0x0805c737, 0x0805c743, 0x0805c74f,
  0x0805c75b, 0x0805c767) → SETVAR var111=3 → CALL 0x0805c436 (lesson).
- Gates: **var111==2 on 2/5 entry** (the cutscene sets var111=3 after, so
  it is a one-shot entry window); FLAG143==0 (lesson skip).
- Caveats: var111's writers/meaning not censused in this pass. If var111
  is already 3 (or never 2) when the player first enters 2/5, the window
  may be missed — **assumption:** var111 advances 0→1→2 through the
  2/5 quest chain before the lesson entry; unverified live. Attr pinning
  N/A (entry-triggered).

### 3.14 Oopsie (46) — Sunny 2/6 — flag 116

- Fragment: **0x0805d7e8**; SETVAR var118=46 at **0x0805d802**. Sole caller:
  CALL at **0x0805d6bb**.
- Trigger: 2/6 entry (0x0805cb2c) → main loop → SWITCH n=10 (0x0805cb6a)
  → **SEL=8** (target[7] 0x0805d5f8) → CALL 0x084a9eee → 6-item menu
  [1,2,3,4,45,0] (0x0805d5fd) → SWITCH n=6 → **item 5 (Bluhoo, word 45)**
  (target[4] 0x0805d687) → CALLs (0x084af8b5, 0x084ac58d, 0x084b3d3d,
  0x084b4567) → CALL 0x0805d7e8 (lesson).
- Gates: FLAG116==0 (lesson skip); **Bluhoo learned** (menu item 45
  offered only if known — pred table 0x0805db44). **New chain: Bluhoo →
  Oopsie.**
- Caveats: attr/tile pinning not done for 2/6. Note the 2/6 code region
  (0x0805dxxx) also holds the var126 writers (=1/=2/=4) used by the 2/2
  Gossip-P/Bluhoo gates.

### 3.15 Hamtast (67) — Sunny 2/14 — flag 137

- Fragment: **0x08066a89**; SETVAR var118=67 at **0x08066a9f**.
  Fall-through tail.
- Trigger: 2/14 entry (0x08065c60) → main loop → SWITCH n=10 (0x08065c99)
  → **SEL=7** (target[6] 0x08065f87) → SETVAR var18=16; BR var125==2 →
  0x08065f9e → CALL 0x084a9eee → 4-item menu [1,2,3,4] (0x08065fa3) →
  SWITCH n=4 → **item 1 (Hamha)** (target[0] 0x080660f6) → CALLs → BR
  var125>=7 → 0x08066108; CALL 0x080669a8 → BR var125>=8 → 0x08066afb
  (skip); BR var125==7 → 0x08066a74 (divert); fall-through → lesson.
- Gates: FLAG137==0 (lesson skip); **var125 stage**: the lesson is on the
  fall-through path (var125 < 7 and != 7, i.e. var125 ≤ 6); var125==7 and
  var125>=8 divert elsewhere (**the outcomes of those two branches were
  not decoded — unpinned**). var125==2 is required to reach the menu at
  all (BR var125==2 at 0x08065f8b).
- Caveats: attr/tile pinning not done for 2/14. Note 2/14 is also the
  Liber-T room (sel-4 case 5 Pakapaka) — the two lessons share the room but
  use different SELs (Liber-T sel-4, Hamtast sel-7).

### 3.16 Rubrub (56) — Sunny 2/23 — flag 126

- Fragment: **0x0806e104**; SETVAR var118=56 at **0x0806e11a**.
  Fall-through tail of a long entry chain.
- Trigger: **2/23 entry cutscene** (123 BFS nodes). Entry (0x0806dad0) →
  CALLs → flag726/727/728 checks → flag234 → flag343 → **BR var40==24 →
  0x0806e713** → ... → CALL 0x0806e075 → ... → lesson.
- Gates: FLAG126==0 (lesson skip); the entry chain's flag726/727/728/234/
  343 conditions and var40==24 (**meanings unpinned** — writers not
  censused in this pass; var40 is likely the 2/23 quest-stage var).
- Caveats: room is **2/23, not 2/24** (prior guess corrected by the sweep).
  The exact entry condition that starts this chain was not pinned — the
  BFS path is the shortest static path, and the live branch taken depends
  on the flag/var state at entry. Attr pinning N/A (entry-triggered).

### 3.17 Zuzuzu (36) — Clubhouse 1/1 — flag 106

- Fragment: **0x080519b6**; SETVAR var118=36 at **0x080519c7**. **Two**
  callers: CALL at **0x080506a8** and CALL at **0x0805070f**.
- Trigger: 1/1 entry (0x0804ef60) → SEL=VAR56 → SWITCH n=4 → main loop
  (OP41 → VAR96) → SWITCH n=15 (0x0804efbf) → **SEL=10** (target[9]
  0x0804f537) → SETVAR var18=19; BR var56>=1 → skip (menu only when
  var56==0) → 4-item menu [1,2,3,4] (0x0804f54b) → SWITCH n=4 →
  **item 1 (Hamha)** (target[0] 0x08050690) → CALLs → CALL 0x080519b6.
  The second caller (0x0805070f) is in the same menu's **item 4** fragment
  (target[3] 0x080506f7) — Zuzuzu is taught from both item 1 and item 4 of
  the SEL-10 menu (different dialogue branches, same lesson).
- Gates: FLAG106==0 (lesson skip); **var56==0** (tutorial stage var —
  the menu is skipped once var56>=1); FLAG686 is read after the SETVAR
  (0x080519cb: BRFLAG flag686 — post-lesson branch, exact role unpinned).
- Caveats: 1/1 is the tutorial/intro room. Attr/tile pinning not done for
  1/1. var56 is the 1/1 tutorial-stage var (also the entry SEL).

### 3.18 Gofor (75) — Clubhouse 1/1 — flag 145

- Fragment: **0x0805055b** (no learn-flag BRFLAG gate — inline tutorial
  teach); SETVAR var118=75 at **0x08050560**. No u32 refs (SWITCH-target
  tail).
- Trigger: 1/1 entry → main loop → SWITCH n=15 → **SEL=13** (target[12]
  0x0804f660) → CALLs → BR var96>=1 → 4-item menu [1,2,3,4] (0x0804f6aa)
  → SWITCH n=4 → **item 1 (Hamha)** (target[0] 0x0805033f) → long chain
  (BRFLAG flag126 sense=0 → 0x080503c1; SETVAR var225/var226=1; CALLs;
  SEL=VAR96 → SWITCH n=4 (0x0805044d) → **target[2] (VAR96==3)**
  0x08050545 → SETVAR var18=16; CALL 0x084b39af → fragment 0x0805055b
  (CALL 0x084aadf7; SETVAR var118=75).
- Gates: **none of the learn-flag kind** — the tutorial sequence gates it
  (var56/var96 stage chain). BRFLAG flag686 follows the SETVAR
  (0x08050564) — post-lesson branch, role unpinned.
- Caveats: same chain as §3.19–3.21 (one shared tutorial sequence teaches
  four words via the VAR96 SWITCH). Attr pinning not done for 1/1.

### 3.19 Tran-Q (83) — Clubhouse 1/1 — flag 153

- Fragment: **0x080504e8** (inline tutorial teach, no learn-flag gate);
  SETVAR var118=83 at **0x080504ed**. No u32 refs.
- Trigger: same shared chain as Gofor (§3.18) through the SEL-13 menu item
  1 (Hamha) → SEL=VAR96 → SWITCH n=4 (0x0805044d) → **target[1]
  (VAR96==2)** 0x080504d2 → SETVAR var18=16; CALL 0x084b39af →
  fragment 0x080504e8 (CALL 0x084aadf7; SETVAR var118=83).
- Gates: tutorial stage chain only (var56/var96). BRFLAG flag686 follows
  the SETVAR (0x080504f1).

### 3.20 Passchat (84) — Clubhouse 1/1 — flag 154

- Fragment: **0x08050475** (inline tutorial teach); SETVAR var118=84 at
  **0x0805047a**. No u32 refs.
- Trigger: same shared chain as Gofor (§3.18) → SEL=VAR96 SWITCH n=4
  (0x0805044d) → **target[0] (VAR96==1)** 0x0805045f → fragment
  0x08050475 (CALL 0x084aadf7; SETVAR var118=84).
- Gates: tutorial stage chain only. BRFLAG flag686 follows the SETVAR
  (0x0805047e).

### 3.21 Lalalala (85) — Clubhouse 1/1 — flag 155

- Fragment: **0x080505ce** (inline tutorial teach); SETVAR var118=85 at
  **0x080505d3**. No u32 refs.
- Trigger: same shared chain as Gofor (§3.18) → SEL=VAR96 SWITCH n=4
  (0x0805044d) → **target[3] (VAR96==4)** 0x080505b8 → fragment
  0x080505ce (CALL 0x084aadf7; SETVAR var118=85).
- Gates: tutorial stage chain only. BRFLAG flag686 follows the SETVAR
  (0x080505d7).
- Caveats (§3.18–3.21): the four words are the tutorial's inline teaches;
  the VAR96 values 1–4 select which word, so the order they are learned in
  is the tutorial script's order, not the player's choice. **Assumption:**
  VAR96 here is the tutorial's own stage counter, not the room SEL — the
  SEL=VAR96 at 0x0805044a re-reads the selector after the menu, so the four
  targets correspond to four successive tutorial stages. Live verification
  would confirm the order.

## (d) Remaining un-traced words and next-highest-value work

### Un-traced count after this pass: 0

Every one of the 86 words is now in one of two buckets: **76 traced**
(fragment + room + trigger chain + gates) or **10 starters with no lesson
site by design** (Hamha, Hif-Hif, Tack-Q, Digdig, Yep-P, No-P, Scoochie,
Lookie, Stickie, Scrit-T — known from the start; their only raw hits are in
the teach-word data table at 0x0804da66, not code). The exact new-game init
mechanism that grants the starters is still unverified — open item, low
value (it does not affect any check).

### Next-highest-value work (depth, not coverage)

Ranked by value to the randomizer:

1. **Live verification of the 20 newly traced chains** (not done — static
   only, per task). Highest value: Heyhoo (48, 2/2 SEL-6 cutscene),
   Pakapaka (69, 2/18 SEL-7 item 5 Lookie), Offdoff (62, 2/11 SEL-7
   var38==2 item 5 Heyhoo), Hamigos (57, 2/10 SEL-4 cutscene tail),
   Gossip-P (6, 2/2 entry var126==4). The emulator is in Sandy Bay 4/5 on
   the main lineage; reaching Sunny Peak rooms live needs the lineage's
   Sunny checkpoints (sunny21-entry-2026-11-07.State, 2/1 VAR107=1) or a
   fresh save.
2. **Stage-var semantics census** — the writers/meanings of the vars that
   gate the new chains: var37 (2/17, 2/18), var38 (2/11), var111 (2/5),
   var125 (2/14), var126 (2/2, 2/6), var40 (2/23), VAR419 (2/11),
   VAR0/VAR122 (2/3), var56 (1/1), var18/var19 (cutscene staging). A
   whole-ROM SETVAR census per var (same probe pattern as the var126
   census in §3.2) would pin each one in one pass.
3. **Attr/tile + NPC-record pinning outside 2/2** — for rooms 2/3, 2/5,
   2/6, 2/10, 2/11, 2/14, 2/17, 2/18, 2/23, and 1/1: decompress each
   room's attr blob(s) (op 0x07) and decode the RECORDS ops, the way §3.5
   does for 2/2. This turns "SEL=7, menu item 5" into a walkable tile/NPC
   position for live verification.
4. **Resolve the Mega-Q flag12 question** (§3.10): is the BRFLAG flag12 in
   the 2/17 entry chain a live Up-button read, and if so, what does it
   distinguish? One Ghidra look at the entry fragment's surroundings or a
   live test (enter 2/17 with var37==5 holding vs not holding Up).
5. **Rubrub (2/23) and Hamboree (2/5) entry conditions** (§3.13, §3.16):
   pin the exact var/flag state that starts each entry chain (var111
   writers for Hamboree; flag726/727/728/234/343 + var40 writers for
   Rubrub), and confirm the one-shot windows are reachable in a normal
   playthrough (not just by injection).
6. **Hamtast var125 branches** (§3.15): decode the var125==7 (0x08066a74)
   and var125>=8 (0x08066afb) divert targets to confirm they do not also
   teach Hamtast (which would change the gate from "var125≤6" to
   "always").
7. **Bluhoo var126==3 branch** (§3.2): confirm whether var126 can ever be
   3 (no SETVAR writer exists; check for native/increment writers). If
   it cannot, the branch is dead and Bluhoo's only gates are FLAG115 and
   FLAG237.
8. **2/2 blob-2 values at (11,21)/(12,21)** (§3.5): census the second
   2/2 attr blob's values at those cells to complete the pre/post-reunion
   variant map.
9. **Word-lesson gates → AP logic** (needs user decisions (b) and (c),
   unchanged): encode the §2 chains that the logic should respect —
   Liber-T ← Pakapaka, the Boss/Hamlift sequence, and the missable windows
   (Ta-Dah VAR130∈{5,6}; Chukchuk var144<6; Hamteam var167<5). The
   `static_completion` §8 "ungated by design" claim is superseded (§2).
10. **Checklist update** (not done in this pass — report only, per task):
    `deliverables_checklist.md` word-lesson items should move from
    "un-traced" to traced with the §(a) table as the source. Also note the
    related pool update recorded 2026-11-08: Seedric's Acorn Trade FLAG239
    verified live (pool 149→150 pending user approval as a world-code
    change) and FLAG388 found as a clean couple-7 flag (couple_flags_census_2026-11-08.md).

## Probes used in this pass (kept in ~/workspace/hamtaro/)

- `wla_a.py` — SETVAR var118 census (walker + raw-byte scan).
- `wla_b.py` — lesson tracer: fragment start + sole caller + caller context.
- `wla_c.py` — room entry + main-loop decode.
- `wla_d.py` — enclosing-fragment decode + refs.
- `wla_e.py` — room dispatch map (MENU/SWITCH/SETVAR/RELOAD).
- `wla_f.py` — linear decode of address lists.
- `wla_g.py` — BFS path from room entry to targets (full path).
- `wla_h.py` — room attr/reclist + var census.
- `wla_i.py` — room attr blobs + entity placements.
- `wla_j.py` — ROM-wide SWITCH-target scan + compact BFS path (decision
  commands only) + room sweep driver (inline variant used for the
  scene-1/scene-2 entry sweeps).

## Files referenced

- `~/workspace/hamtaro/word_lesson_audit_2026-11-08.md` — this report.
- `~/workspace/hamtaro/HamHamPelago/Archipelago/worlds/hamham_heartbreak/data/words.json` — 86 words (read only).
- Prior reports cited in §(a): `snorklie_lesson_2026-11-07.md`,
  `tuggie_lesson_2026-11-07.md`, `gasp_p_lesson_2026-11-07.md`,
  `sesame_lesson_2026-11-07.md`, `chukchuk_hamteam_lessons_2026-11-07.md`,
  `putput_lesson_2026-11-06.md`, `lesson613_2026-11-06.md`,
  `tadah_flag173_2026-11-06.md`, `sel17_spat_exit_2026-11-06.md`,
  `var209_defeat_2026-11-07.md`, `liber214_report.md`,
  `lovedove220_report.md`, `boutique_word40_exit_2026-11-07.md`,
  `funland_static_2026-11-05.md`, `sandy_bay_report.md`,
  `boo_static_2026-11-05.md`, `wild_static_2026-11-05.md`,
  `hula_spat_static_2026-11-05.md`, `static_completion_2026-11-05.md`,
  `couple_flags_census_2026-11-08.md`.
