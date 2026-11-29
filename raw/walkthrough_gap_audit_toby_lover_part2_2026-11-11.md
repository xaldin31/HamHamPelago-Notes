# Walkthrough Gap Audit — toby_lover part 2 (2026-11-11)

Static-only continuation of `walkthrough_gap_audit_2026-11-11.md`. No emulator,
ROM, repo, or live-state touches. No data files edited — findings only.

**Walkthrough read:** toby_lover — supercheats walkthrough02.txt, **lines
543–3804 read in full this run** (lines 0–543 were read in the prior audit;
the file is 3804 lines total, fetched live from
`https://www.supercheats.com/gameboyadvance/walkthroughs/hamtarohamhamheartbreak-walkthrough02.txt`).
Sections covered this run: Sunny Peak Trip 1 (rest) through Finishing Up
(§3.40), plus Extras §4.1 Ham-Chat List, §4.2 Ham-Jam List, §4.3 Gem List,
§4.4 Accessory List, §5.0/5.1.

**Our data (as read 2026-11-11, post region-fix):** `locations.json` 173
entries (region counts: Clubhouse 21, Sunny Peak 41, Sandy Bay 30, Hula 6,
Fun Land 22, Boo 25, Wild Woods 21, Spat 7); `words.json` 86 words;
`couples.json` 12 couples. The 22 region fixes from the prior audit are
already applied locally. Cross-checked against `word_lesson_audit_2026-11-08.md`,
`hamtast_lever_retrace_2026-11-11.md`, `mightt_wedding_chain_trace_2026-11-11.md`,
`mightt_617_staging_trace_2026-11-11.md`, and
`hamjam_flag_trace_2026-11-11.md`.

---

## (a) Executive summary — what is actually new

### 1. The 22 region fixes are verified by a fourth independent guide (CLOSES prior audit §(a).3 verification)
Programmatic comparison of toby_lover's §4.1 Ham-Chat list (word → area for
all 86 words) against post-fix `locations.json` `region` finds agreement on
**83/86**. The only 3 differences are starter words (Lookie, Stickie,
Yep-P — see §2.1), whose region labels are arbitrary by design. All 22
previously-wrong labels (Heyhoo, Might-T, Gofor, Tran-Q, Libert-T, etc.) now
match toby. The region-fix batch is complete and independently corroborated
by all four guides; nothing further to trace here.

### 2. toby_lover orders Might-T BEFORE Wake-Q — the prior audit's "wedding + Wake-Q" framing is wrong, but the ent-26 decision is UNCHANGED
toby does the wedding (Vast-T) and Might-T in Wildwoods Trip 3 (§3.24), and
the inventor/wife reunion (Wake-Q) only in Wildwoods Trip 4 (§3.26). The
other three guides put Wake-Q first. This corroborates the wedding-chain
trace verdict that **Wake-Q is NOT a code gate for Might-T** — the wedding
(var198) is the gate that matters, and toby shows Might-T proceeding without
Wake-Q done. **It does not change the pending ent-26 decision:** the
staging handler still exists only in 6/18 and ent 26 is still never placed
in 6/16/6/17/6/18, so injection/ROM fix remains the only route. Correct the
prior audit's §(a).2 phrasing ("after the wedding and the inventor/wife
reunion") to "after the wedding (Vast-T)"; Wake-Q ordering is
guide-dependent, not a story gate.

### 3. toby's Ham-Jam methods corroborate the flag trace exactly — pool 149→152 proposal stands, now four-guide + trace corroborated
- **Go Ham Rangers:** re-watch the Ham Ranger show after the Ham Red/son
  reunion; the bow-tie ham gives it (§3.18) — matches FLAG325's second-show
  grant site `0x0807a4f3`.
- **Monkey Salsa:** Bog with a "little duckling", name it, receive the song
  (§3.35) — matches FLAG328's 6/18 SEL-11 Bog handler with the name-the-chick
  menu (items 228–230, var200).
- **Hamour:** talk to the large-eared hamster inside Spat Tower, then Hamha
  the black hamster with the umbrella outside (§3.36) — matches FLAG329's
  gate: FLAG433 (Radar the reporter, 7/3, post-defeat) then Drizzle in 7/2.
No change to the proposal (add ids 651 + 709, flag id 514 with 325); it
still needs the user's call to apply.

### 4. Hamtast corroborated a fourth time, with a new logic detail: board 3 comes from Boss AFTER Spat
toby §3.38: give Panda the boards + strap, "climb down the rope and use
Gogo on the mine cart to the switch that switches the tracks. Panda will
call you. Go back up" → Hamha → Hamtast. The "lever" is the red minecart
switch — matches the lever re-trace (FLAG472 / var125=7 mechanism). New
detail: the third board is given by **Boss in Clubhouse Trip 11, after
Spat is defeated** (§3.34). Our data has Boss's Board (id 263, flag 168)
requiring only `["Hamha"]` and Hamtast requiring nothing — so in logic
Hamtast looks reachable pre-Spat, while in-game it needs the post-Spat
board. **Data-fix candidate** (add a post-Spat requirement to id 263 or to
Hamtast); needs a user decision, same class as the region fix.

### 5. toby_lover guide error: the inventor/wife reunion teaches "Wait-Q" (§3.26) — wrong word
Wait-Q was already taught in Wildwoods Trip 1 (§3.20 header). The couple
teaches **Wake-Q** (all three other guides + our audit agree). Do not
"fix" our data to match toby here; record it as a guide error.

---

## (b) Per-category findings

### 2.1 Ham-Chat words (86) — list matches exactly; areas agree on all 76 traced words

**Word list: exact match, zero differences** (programmatic comparison of
toby's §4.1 against `words.json`, normalizing case/hyphens: no word in
either set missing from the other). Spellings are the game's canonical
ones (`Libert-T`, `Ta-dah`, `Hif-hif`); no variants like 23jasdog23's
`CHUCKCHUCK`/`PERSKIE`. Unlike Caiterz, toby marks **no** word "Location
unknown" — every word carries an area, and every area agrees with the
lesson audit.

**Region comparison (post-fix): 83/86 agree.** The 3 remaining differences
are all starters, cosmetic only:

| Word | toby §4.1 | `locations.json` region | Note |
|---|---|---|---|
| Lookie | Clubhouse | Sandy Bay | Starter; label arbitrary (prior audit §2.1) |
| Stickie | Clubhouse | Sunny Peak | Starter; label arbitrary |
| Yep-P | Clubhouse | Sunny Peak | Starter; label arbitrary |

The other 7 starters are already Clubhouse. The prior audit's cosmetic
suggestion (label all ten starters Clubhouse) would make toby agree 86/86.
**Disposition:** fold into the same user-approved data-fix batch as any
other region touch-up; cosmetic, no logic effect (starters are learned in
the tutorial before any region gate).

**Lesson-site agreements worth recording** (all match the audit; toby is
the fourth guide to agree on each): Blushie via Stickie bushes (Sunny
Peak, §3.2); Bizzaroo via Tack-Q on the sunglasses hamster (Sandy Bay,
§3.6); Go-P via Thump-P on the blue hamster (Boo Manor, §3.14); Luck-E
via Gossip-P → Koochi-Q → Smoochie on the Ferris wheel (§3.16 — matches
our live 3/15 menu chain exactly); Hampact via Hamha + Bizzaroo on Cappy
(Wildwoods Trip 1, §3.20 — matches our live 6/19 SEL-12 lesson);
Hamboree from Cappy/Seedric (Sunny Peak Trip 4, §3.23); Clingie via Ta-dah
+ Hot Spring Egg to Bog (§3.24); Hamscope from the slingshot hamster
(§3.24); Vast-T after the wedding (§3.24); Swellie from the TV couple in
Spat Tower (§3.36); Lalalala from Harmony after the Love Meter fills
(§3.37); Hamcheer from Boss + Harmony after the Class A win (§3.39).

### 2.2 Harmony words are taught at three separate checkmarks, not one shared trigger — logic treats them as simultaneous (LOW)
toby splits the three Harmony words across three Clubhouse visits:
**Passchat** in Clubhouse Trip 5 (§3.9, before Fun Land), **Tran-Q** in
Clubhouse Trip 7 (§3.15, after Boo Manor), **Gofor** in Clubhouse Trip 8
(§3.19, after Fun Land Trip 3). The other guides teach all three together
after Spat Tower 2. Both are consistent with the Love Meter checkmark
mechanism toby itself documents (§2.2: "When you reach one of the
checkmarks, you can go back to the Clubhouse and talk to Harmony to learn
a new Ham-Chat") — the words unlock at successive love counts, so the
visit order is guide-dependent. Our data has all three as bare Clubhouse
1/1 entries with no requirements, and `Rules.py` has no per-word rules at
all, so logic treats them as simultaneously available once in the
Clubhouse. **Impact is sphere-timing only** (none of the three gates an
area Access item), but the prior audit's "one shared chain" phrasing
needs the nuance: same room (1/1), different triggers. **Disposition:**
no action unless the project decides to encode love-count gating for
Harmony words — a design decision, not a data error.

### 2.3 Wild Woods / Spat walkthrough — matches our data and traces; two order notes

- **Might-T sequence (§3.24):** after the wedding, "go down… to see Bog
  and a monkey. Say Hamha to Bog and Tack-Q the monkey… Go up three times.
  Stand underneath the fruit. Get the target on the green bird and shoot
  it twice… Bog will give the monkey the fruit… The two will teach you
  Might-T and you'll save another love." Matches the prior audit's
  summary exactly (medicine fruit = shoot the green parakeet, not the
  blue ones). **Order note:** this happens in Trip 3, *before* Wake-Q in
  Trip 4 — see §(a).2.
- **Clingie (§3.24):** "say Ta-dah to Bog. He will take the Hot Spring
  Egg… Bog will teach you Clingie." Confirms the Hot Spring Egg (id 324,
  FLAG201) → Clingie chain. ✓
- **Hampact (§3.20):** "Say Hamha and then Bizzaroo to Cappy. He will
  teach you Hampact" — in Wildwoods Trip 1, i.e. 6/19. Matches our live
  lesson. ✓
- **Cappy/Seedric (§3.22–3.23):** Lovedove to Cappy → Bog traps you →
  Hamteam → chase → Bluhoo → Sunny Peak scene → Hamboree + love. Matches
  the selector-21 mapping (Cappy/Seedric → Hamboree word check). ✓
- **Spat Tower Trip 1 (§3.28):** "Stand on the pile of leaves… use
  Lookie, Heyhoo, Sesam-E, and Stickie. The door will not open!" —
  corroborates that Spat entry is not word-gated; entry needs the
  Hamapult 2 (area flag 70), consistent with our FLAG390 finding. ✓
- **Spat Tower Trip 2 (§3.30):** Hamapult 2 (Gogo + Stickie) over the
  gate, bridge puzzle, Perksie on the cave door, "say Passchat to the
  guard. Say Libert-T and Yep-P to the guard and he will let you
  inside", Hamscope the Haminator → thrown out. Matches our data
  (Perksie/Libert-T/Passchat all in pool). ✓
- **Love Shot (§3.31):** "Go upstairs and say Chukchuk to Harmony. Use
  the last word and the list and she will give you a Love Shot." The
  phrasing is garbled ("the last word and the list" is unexplained —
  presumably Hamteam), but the Chukchuk requirement matches our Love
  Shot entry (id 262, flag 202, req Chukchuk). No contradiction; no
  action. The other guides' Chukchuk → Hamteam → Love Shot sequence is
  the clearer account.
- **Pooie / defeat (§3.32):** Hamscope + Love Shot into the Haminator's
  mouth when open → Spat becomes an angel, teaches Pooie, credits roll.
  Matches our defeat_spat gating (VAR209=3 via the final-fight cutscene)
  and Love Shot flag 202. ✓
- **Strap mechanic (§3.2):** stand on the strap, leave, re-enter, stand
  on the newspaper, leave, re-enter, stand on the strap — "Now you get
  to keep it." Corroborates the strap pickup (flag 165) needing re-entry.
  No action.
- **Rubrub room (§3.34):** blue door opens after learning Rubrub; "The
  higher your love meter is, the harder you can rub… When you Rubrub
  rocks, you might also find acorns and sunflower seeds. The rock might
  even just disappear altogether!" Corroborates Rubrub strength scaling
  with the Love Meter (already noted from toby §2.2 in the prior audit).
  No action.

### 2.4 Ham-Jams — list matches; methods corroborate the flag trace

toby's §4.2 lists all 10 songs with the same trip pointers as the other
guides. Method-by-method, against `hamjam_flag_trace_2026-11-11.md`:

| Song | toby's method | Trace | Verdict |
|---|---|---|---|
| Hamtaro Time | Starter | FLAG320, correctly excluded | ✓ |
| Condor's Wings | Hamha the feather, Sunny Peak Trip 1 | FLAG321 | ✓ |
| Great Springs | Digdig twice in Seedric's hot spring (egg, then song), Sunny Peak Trip 3 | FLAG322 | ✓ |
| Hidden Riches | Music-rock puzzle, Tack-Q big rock, Hif-hif note | FLAG323 | ✓ |
| Dizzy for You | Light-blue hamster, Hula audience | FLAG324 | ✓ |
| Go Ham Rangers | 2nd Ham Ranger show after Ham Red/son reunion; bow-tie ham | FLAG325 `0x0807a4f3` | ✓ corroborated |
| Flower Waltz | Perfect score at Tic-Tack-Q | FLAG326 | ✓ |
| Moonlight | Jamout piano quiz (Beethoven / Piano / Moonlight) | FLAG327 | ✓ |
| Monkey Salsa | Bog + "little duckling", name it (§3.35) | FLAG328, 6/18 SEL-11, name menu | ✓ corroborated ("duckling" = the chick; naming menu items 228–230) |
| Hamour | Large-eared hamster inside, then umbrella hamster outside (§3.36) | FLAG329, FLAG433 Radar 7/3 → Drizzle 7/2 | ✓ corroborated |

`locations.json` still has Go Ham Rangers (id 514) unflagged and no
Monkey Salsa / Hamour entries — unchanged since the prior audit, and the
flag trace already resolved flaggability. **Disposition:** user decision
to apply the 149→152 pool change; toby adds no new requirement, but its
Hamour ordering (Radar talk *inside* first, then Drizzle *outside*)
matches the trace's FLAG433 gate exactly and should be kept in the entry
notes when applied.

### 2.5 Gems — 30, fourth corroboration; one trivial guide-vs-guide difference
toby's §4.3 lists **30 gems**: 6 unique 5-star (Uni-Star Spat Tower,
Peace Moon Boo Manor, Sun Stone Wildwoods, Wave Stone Sandy Bay, Ice
Stone Fun Land, Rainbow Stone Sunny Peak), 12 birthstones, 12 others —
same names and areas as CutyRamzez §6 and 23jasdog23 §4. The corrected
count of 30 (prior audit §(d).3) is now corroborated by all four guides.
One trivial difference: toby's **Crystal** entry lists Sunny Peak, Sandy
Bay, Fun Land, Boo Manor, Wildwoods — no Spat Tower line — while its
description says "it can be found all over!" Gems are correctly excluded
as checks (rock/dig no-op); no action, noted only for completeness.

### 2.6 Accessories — 75 listed, guide admits incomplete; Pooie Earrings recipe matches exactly
toby's §4.4 lists **75 accessories** (counted by hand), with the author's
own caveat: "I'm not sure if this is a list of all of the accessories in
the game. I'm probably missing a bunch of them." CutyRamzez listed 80, so
toby's is a subset, not a competing count. **Pooie Earrings: 1 Ammonite +
1 Banana Stone + 2 Glass Beads + 20 seeds** — identical to CutyRamzez and
to our Recipe entry (id 642). ✓ No accessory check is missing (crafting
sink, no per-accessory flag). One curiosity: toby lists a **"Silver Key"**
accessory (2 Amethysts, 20 seeds) — a cosmetic accessory, unrelated to
the Silver Card/keycard or the six cave keys. Our data has no accessory
entries, so there is nothing to confuse; noted only to pre-empt a future
misreading.

### 2.7 Couples / loves — 21, with Swellie penultimate (agrees with 23jasdog23's numbering)
Counting toby's "save a love / earn another love" events across the
walkthrough gives **21 loves**: Oxnard/Pepper, Arnie, Hamlift Duo
(Lovedove), Seamore/Barrette (Fend-D), Pashmina/Penelope (Snorklie),
Sea Captain (Hambond), Robot/Inventor (Tiptop), Sandy/Maxwell (Twirlie),
lost-wallet family (Trust-T), Ferris-wheel date (Luck-E), Blue Tail/Shy
Girl (Jamout), Ham Red + son (Hardihar), Strong Couple (Flipflop),
Go-P/Closet Girl (Dingding), Howdy/Dexter (Stead-E), wedding couple
(Vast-T), Bog + Monkey (Might-T), inventor/wife (Wake-Q), Cappy/Seedric
(Hamboree), George/TV couple (Swellie — "second to last love"), and
Hamtaro/Bijou ("the last couple", §3.37). toby's story order puts
Swellie 20th and Hamtaro/Bijou 21st, matching 23jasdog23's numbering;
the prior audit's table ordered the same 21 by selector ID instead
(Cappy/Seedric as #21), which is a numbering convention, not a
disagreement. The 12 AP couples / 9 non-AP loves design decision stands;
no couple check is missing. toby's word-count aside in §3.26 ("that
should be your eightieth word! Six more to go!") also checks out:
80 after Wake-Q + Pooie, Swellie, Lalalala, Hamtast, Greatchu, Hamcheer
= 86. ✓

### 2.8 Story / area progression — matches the 7 Access items; Class A corroborated, Class B still a guess
- Area order and gating match `Rules.py` (Sunny → Sandy → Fun Land →
  Boo → Wild Woods → Spat, Hula via the captain). No new area or story
  beat. ✓
- **Class A dance list matches exactly** (Greatchu, Delin-Q, Zuzuzu,
  Hamtast, Bye-Q, Goodgo, Bloat-T, Blushie, Hamtast, Dazzlie, Lalalala,
  §3.39) — fourth corroboration. Hamcheer taught by Boss + Harmony after
  the Class A win confirms Hamcheer is gated on Hamtast; our Hamcheer
  entry (confidence `guess`, no requirements) still does not encode this
  (already noted in the prior audit §2.4).
- **Class B is still a guess, and toby says so explicitly:** "(SOMEONE
  PLEASE CORRECT ME HERE IF THIS DOESN'T WORK!) I think any combination
  that you use will work if you have Hulahula in the dance." (§3.39).
  The prior audit's "Class B (Hulahula anywhere)" should carry toby's
  uncertainty flag — it is toby's own speculation, not a confirmed
  recipe. No logic depends on it (Class B prize is a rock, a no-op), so
  no action; downgrade the confidence of the claim in our notes.
- **sel-9 deadlock (2.9→2.12):** toby traverses the Sunny Peak minecart
  area via Gogo rides (§3.4, §3.25) and never describes walking 2.9→2.12,
  so it neither confirms nor resolves the open question from the prior
  audit §2.5. The deadlock question stands as-is.
- **Keys/caves (§3.40):** all six keys + cave doors match the prior
  audit (Rainbow Key via Tack-Q the rock after Panda's bridge; Wave/Sandy,
  Ice/Fun Land via Nok-nok on the bathroom stall, Moon/Boo via Tack-Q the
  wall crack, Sun/Wildwoods via the Clingie vine, Star/Spat from the
  queen). One locational note: toby places the Sunny Peak cave entrance
  "where you fed [the monkey] bananas" — consistent with the Sesam-E /
  monkey area (2/7), no contradiction. ✓

---

## (c) Findings table (new items only; prior-audit findings not repeated)

| # | Finding | Severity | Disposition |
|---|---|---|---|
| 1 | 22 region fixes verified by toby (83/86 agree; rest are starters) | — (verification) | None — fix batch confirmed complete |
| 2 | 3 starter labels differ from toby (Lookie Sandy Bay, Stickie Sunny Peak, Yep-P Sunny Peak; toby says Clubhouse for all) | Cosmetic | Fold into a future data-fix batch; no logic effect |
| 3 | Might-T precedes Wake-Q in toby; prior audit's "wedding + Wake-Q" framing wrong | Low (wording) | Correct the framing; **ent-26 decision unchanged** |
| 4 | Ham-Jam methods corroborate FLAG325/328/329 exactly (incl. Hamour's Radar-first order) | — (corroboration) | None — pool 149→152 proposal unchanged, still needs user call |
| 5 | Board 3 from Boss is post-Spat (toby §3.34), but id 263 requires only Hamha; Hamtast requires nothing | Medium (logic timing) | **Data fix, needs user decision** — gate id 263 or Hamtast on post-Spat state |
| 6 | Harmony words unlock at three separate checkmarks (Passchat / Tran-Q / Gofor), not one shared trigger; logic treats them as simultaneous | Low (sphere timing) | Design decision if ever encoded; no action now |
| 7 | toby §3.26 mislabels the inventor/wife word as "Wait-Q" (already taught in §3.20); correct word is Wake-Q | — (guide error) | Do not regress; our data is right |
| 8 | Class B dance ("Hulahula anywhere") is toby's own flagged guess, not a confirmed recipe | Low (confidence) | Downgrade the claim's confidence in our notes |
| 9 | Crystal gem: toby lists 5 areas, no Spat Tower, despite "found all over" | Trivial | None — gems excluded as checks |
| 10 | "Silver Key" accessory (2 Amethysts) is cosmetic, not a cave key | Trivial | None — pre-empts a future misreading |

---

## (d) Walkthrough errors our traces/data already corrected (toby-specific; do not regress)

1. **toby §3.26: inventor/wife teaches "Wait-Q".** Wrong — Wait-Q was
   taught in §3.20 (Wildwoods Trip 1). The word is Wake-Q (all three
   other guides + audit agree; our `words.json` / `locations.json` say
   Wake-Q, Wild Woods).
2. **toby's Harmony-words ordering vs the other guides.** toby splits
   Passchat/Tran-Q/Gofor across three visits; CutyRamzez/Caiterz teach
   all three together after Spat Tower 2. Both are consistent with the
   Love Meter checkmark mechanism (different love counts), so neither is
   "wrong" — but do not encode toby's visit order as three hard story
   gates without a trace.
3. **toby's Class B dance recipe is the author's guess**, flagged as such
   in the text. Do not treat it as a verified requirement.

## Coverage, limitations, and follow-ups

- **toby_lover is now read in full (all 3804 lines).** The prior audit's
  §6 follow-up ("finish toby_lover lines 543–3804") is DONE. No
  walkthrough remains partially read among the four audited.
- **Nothing in toby changes the pending ent-26 decision** (inject/PLACE
  ent 26 in 6/18 vs ROM fix vs leave Might-T unlearned). toby's
  Might-T-before-Wake-Q order removes Wake-Q as a supposed prerequisite
  but leaves the placement absence untouched.
- **Nothing changes the Ham-Jam pool proposal (149→152).** toby
  corroborates all three flag-trace methods; adoption still awaits the
  user's call.
- **Open data-fix candidates from this part:** (i) 3 starter region
  labels → Clubhouse (cosmetic); (ii) Boss's Board id 263 / Hamtast
  post-Spat gating (logic timing); (iii) Hamcheer gating on Hamtast via
  the Class A win (from the prior audit, re-corroborated here). All need
  user approval; none applied in this audit.
- No live verification was done (static-only by task design).

## Sources

- Walkthrough: toby_lover (supercheats walkthrough02.txt, 3804 lines,
  read in full: lines 0–543 in the prior audit, 543–3804 here).
- Prior audit: `walkthrough_gap_audit_2026-11-11.md` (667 lines).
- Our data: `HamHamPelago/Archipelago/worlds/hamham_heartbreak/data/locations.json`
  (173 entries), `data/words.json` (86 words), `data/couples.json`,
  `Rules.py` (265 lines, no per-word rules).
- Traces: `word_lesson_audit_2026-11-08.md`,
  `hamtast_lever_retrace_2026-11-11.md`,
  `mightt_wedding_chain_trace_2026-11-11.md`,
  `mightt_617_staging_trace_2026-11-11.md`,
  `hamjam_flag_trace_2026-11-11.md` (FLAG325/328/329).
