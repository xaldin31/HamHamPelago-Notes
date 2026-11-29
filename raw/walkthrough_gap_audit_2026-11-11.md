# Walkthrough Gap Audit — HamHamPelago (2026-11-11)

Static-only audit. No emulator, ROM, repo, or live-state touches. Compares four
walkthroughs against our Archipelago world data (`locations.json`, `couples.json`,
`words.json`), the traced lesson sites (`word_lesson_audit_2026-11-08.md`), and
`Client.py` / `Rules.py` / `deliverables_checklist.md`.

**Walkthroughs read**
1. **CutyRamzez** — Complete Walkthrough/FAQ v3.75 (2006), supercheats
   walkthrough01.txt — READ IN FULL (all 3247 lines).
2. **toby_lover** — supercheats walkthrough02.txt — PARTIALLY read (lines 0–543
   only: TOC, controls, characters, areas, Clubhouse Trip 1, Sunny Peak Trip 1).
   The rest (Wild Woods/Spat sections, Ham-Chat list, Ham-Jam list, Gem list,
   Accessory list) was NOT compared — see §6.
3. **23jasdog23** — Guide and Walkthrough v1.1 (2010), GameFAQs faqs/48174 —
   READ IN FULL (all 2558 lines).
4. **Caiterz** — Guide and Walkthrough v1.3, GameFAQs faqs/22896 — READ IN FULL
   (all 1448 lines).

**Our data (as read 2026-11-11)**
- `locations.json`: 173 entries — word 86, item 31, gift 20, event 19, dig 7,
  shop 5, chest 5. Pool is 149 checks (86 words + 12 couples + 51 flagged
  overworld); 36 entries are unflagged/removed (see `docs/backlog-overworld-tracing.md`).
- `couples.json`: 12 AP couples (selector IDs 1,2,3,4,5,6,7,8,11,12,14,15).
- `words.json`: 86 words, learn flag = word_id + 70.
- Live state (2026-11-11): 85/86 words learned; only Might-T remains, blocked
  on ent-26 placement in 6/18. Blushie/Gofor learned via AP items.

---

## (a) Executive summary — the top 5 things we are actually missing

Ranked by impact on the randomizer (logic correctness first, then pool completeness).

### 1. Hamtast has a natural route in all three fully-read guides — our "vanilla bug" verdict needs re-tracing (HIGHEST PRIORITY)
CutyRamzez §4.11, 23jasdog23 "Sunny Peak 5", and Caiterz §3 all describe the
same sequence: give Panda the **3 boards + the strap**, go **down to the lever /
first floor**, go back up, Hamha → Panda teaches **Hamtast**. Our checklist
(`deliverables_checklist.md`, flag165 census) concludes Hamtast is "UNLEARNABLE
in the shipped ROM — vanilla bug (lesson sub reachable only via var125==2 menu,
lesson branch requires var125==7, mutually exclusive; no var125 writer on the
path)". The guides' **lever step** — going down to the first floor after giving
the boards and coming back up — is a state transition our trace may have missed
and may be exactly the var125 writer that resolves the contradiction. The
bundled 1-byte patch (var125==7→==2, `Rom.py`, untested, unpushed) may be
unnecessary. **Next step: re-trace the Panda board-giving + lever sequence
statically (and live, if the lineage can reach it) before applying any patch.**
Do NOT push the patch until this is resolved. See §2.6.

### 2. Might-T has a natural route in all three fully-read guides — our "ent 26 has no PLACE" verdict needs revision (HIGHEST PRIORITY)
CutyRamzez §4.10, 23jasdog23 "Wildwoods 4", and Caiterz "Area 6" all describe
the same sequence, in the same story order: **after the wedding (Vast-T) and
the inventor/wife reunion (Wake-Q)**, find **Bog + the monkey (Ukii)** in Wild
Woods, Hamha Bog, Tack-Q the monkey (ate bad bananas), get the **medicine
fruit** (shoot the green parakeet in the middle, not the blue ones), return to
Bijou + the monkey → **Might-T**, love [19]/21. Our live 6/18 had VAR198=0
(wedding not done) and VAR425=0 — the ent-26 placement is almost certainly
**gated on the wedding/Wake-Q story state our lineage never reached**, not
absent from the game. The trace's 6/14 (32,20) PLACE with var19==1 branches
and the 6/11 var198=4 fragment (ENTRY-gated on var425>=1) both point the same
way: the staging exists but requires the wedding chain first. **Next step:
complete the var198 wedding chain live (or trace what sets var198/var425),
then re-check 6/18 for Bog + the monkey.** Do NOT inject ent 26 or ROM-fix
until the story-gated placement is ruled out. See §2.6.

### 3. 22 of 76 traced word lessons have the wrong `region` in `locations.json` — and region drives AP gating (LOGIC-AFFECTING)
Programmatic comparison of every traced lesson site
(`word_lesson_audit_2026-11-08.md` table (a)) against the `region` field in
`locations.json` finds **22 mismatches** (29% of traced words). `Locations.py`
builds each AP location's region from that field, and `Rules.py` gates regions
by area Access item — so each mislabeled word is gated on the **wrong Access
item**. Worst cases:
- **Heyhoo** (hub word: gates Tuggie→Snorklie, Offdoff, Liber-T) — labeled
  **Boo Manor**, learned **Sunny Peak 2/2**. Logic gates the whole Heyhoo chain
  behind Boo Manor Access.
- **Might-T** — labeled **Sunny Peak**, learned **Wild Woods 6/18**. Logic
  thinks it is reachable with Sunny Peak Access alone. This is the dangerous
  direction: a progression item placed at Might-T would look early to logic
  but be unreachable in-game without Wild Woods Access + the wedding chain.
- **Gofor / Tran-Q** — labeled **Wild Woods**, learned **Clubhouse 1/1**
  (Harmony words). Logic demands Wild Woods Access for Clubhouse words.
- Six Boo Manor words labeled Fun Land or Wild Woods: **Dingding, Flipflop,
  Hamspar, Pushie, Nopookie, Stead-E**.
- **Liber-T** — labeled **Spat Tower** (confidence `guess` in the data),
  learned **Sunny Peak 2/14**.
Full list with audit sites in §2.1. This is a **data fix** (the audit already
has the right sites), not a trace gap — but it needs a user-approved data
change, and the test suite's region counts will need updating. See §2.1.

### 4. Two Ham-Jams are absent from `locations.json` entirely: Monkey Salsa and Hamour
6 of 10 Ham-Jams are flagged checks (Condor's Wings 321, Great Springs 322,
Hidden Riches 323, Dizzy for You 324, Flower Waltz 326, Moonlight 327).
Go Ham Rangers is in the data (id 514) but unflagged (removed). **Monkey Salsa
and Hamour are not in `locations.json` at all** — not even as removed entries.
Both are post-game and progression-adjacent: Monkey Salsa is gated on the
Might-T chain (Bog's Hot Spring Egg hatches, name the chick) and Hamour is
gated on defeating Spat (reporter rabbit in Spat Tower + Drizzle/parasol
hamster outside). They need flag traces to determine whether they are
reportable; if flaggable, the pool grows 149 → 151. Hamtaro Time is correctly
excluded (starter). See §2.4.

### 5. Gofor / Tran-Q / Passchat are Harmony (Clubhouse) words — our "blocked via Boss dialogue" framing was wrong
All three fully-read guides + the audit agree: Harmony teaches **Passchat,
Tran-Q, and Gofor** in the Clubhouse (after Spat Tower 2). We previously
treated Gofor as "blocked/unobtainable via Boss dialogue" and only resolved it
when an AP item arrived. The Boss dialogue was the wrong place to look; the
natural route was Harmony all along. Gofor/Tran-Q are now learned (AP items),
so this is moot for the live lineage, but their `region` labels (Wild Woods)
are wrong (see #3) and the lesson-site record should be corrected so the
mistake is not repeated. See §2.1 and §2.6.

---

## (b) Per-category findings

### 2.1 Ham-Chat words (86) — list matches exactly; lesson sites match the audit; 22 region labels are wrong

**Word list: exact match, zero differences.** All three guides with a Ham-Chat
list name 86 words, and all 86 match our `words.json` / `locations.json`:
- CutyRamzez §5 (86 words A–Z) — programmatic comparison, ZERO differences
  either way (reported pre-compaction, re-verified by inspection).
- 23jasdog23 §3 (86 words A–Z) — counted by hand from the list: 86 entries,
  same set. Spelling variants only: `CHUCKCHUCK` (ours: Chukchuk), `PERSKIE`
  (ours: Perksie), `RUB-RUB` (ours: Rubrub). These are the guide's own
  spellings, not data errors.
- Caiterz §2 (86 words) — counted by hand: 86 entries, same set. Caiterz
  marks 13 words "Location unknown" (Bye-Q, Dazzlie, Goodgo, Hamboree,
  Hamcheer, Hampact, Hamscope, Hamtast, Hulahula, Lalala, Scrit-T, Smoochie,
  Stickie) — the guide itself does not know those sites, so it does not
  contradict our traces. Its known locations all match the audit (see below).

**Lesson sites: the walkthroughs agree with our traced sites wherever both
give one.** Cross-checked against `word_lesson_audit_2026-11-08.md` table (a)
(all 86 words traced; 76 with sites + 10 starters). Notable agreements:
- **Blushie** — CutyRamzez §4.1, toby_lover §3.2, Caiterz Area 2 + §2: Stickie
  the moving bushes in Sunny Peak → a hamster jumps out → Blushie. Audit:
  Sunny 2/11. Our traces had recorded FLAG130's set site as unknown; the
  guides had the answer. (Moot live — learned via AP item.)
- **Bizzaroo** — CutyRamzez §4.2 + FAQ, 23jasdog23 §3, Caiterz Area 6 + §2:
  Tack-Q the tanning hamster in Sandy Bay. Audit: Sandy 4/6. Our data:
  Sandy Bay. **The earlier "Bizzaroo location mismatch" concern is withdrawn:**
  the 6/19 SEL-12 site is where Bizzaroo is *used* (Hampact lesson), not where
  it is learned. The guides are right; there is no mismatch.
- **Go-P** — CutyRamzez §4.4 ("use Thump-P on the blue hamster to learn
  Go-P"), Caiterz Area 5 ("Use Thump-P on the boy Ham. He will teach you
  Go-P"). Audit: Boo 5/32. Our data region says Fun Land — wrong (see below).
- **Luck-E** — Caiterz Area 5: "Go in the Ferris wheel. Use Gossip-P. Now
  Koochi-Q. Then Smoochie. Another Love Saved. You get Luck-E." This confirms
  the Ferris-wheel date (selector 9 in `Client.py`) IS the Luck-E couple.
  Audit: Fun Land 3/14. Our live Luck-E (3/15 menu chain) is consistent.
- **Hampact** — CutyRamzez §4.8 ("Use Hamha then Bizzaroo on [Cappy]. He'll
  teach you 'Hampact'"). Our live lesson was Wild 6/19 SEL-12 ent 16, item 5
  Bizzaroo. The guide's "Wild Woods Part I" framing does not pin a sub-room;
  our live verification (6/19) stands. No contradiction.
- **Koochi-Q** — Caiterz Area 4 ("Tack-Q the balloons. You get Koochi-Q",
  Fun Land) and §2 ("From the ham in Fun Park Hiding In The Balloons").
  Audit: Fun Land 3/1. Our data region says Sandy Bay — wrong.
- **Tuggie** — Caiterz Area 3 ("Go to elder ham. Use Heyhoo. Use Heyhoo
  again. You learn Tuggie", Hula Island). Audit: Sandy 4/13 (learned live
  2026-11-10). Our data region says Sunny Peak — wrong.
- **Offdoff / Blushie** — Caiterz Area 2 (Offdoff from the training-seat ham
  at the beach; Blushie from the bushes). Audit: both Sunny 2/11. Our data:
  Blushie Sunny Peak ✓, Offdoff Fun Land ✗.
- **Liber-T** — Caiterz Area 2 ("Use PakaPaka. You learn Liber-T", Sunny Peak
  cave) and §2 ("The Ham Couple In Sunny Park caves"). Audit: Sunny 2/14
  (`liber214_report.md`). Our data spells it **Libert-T** (matching the
  guides and the game), region **Spat Tower**, confidence `guess`. Wrong region.
- **Zuzuzu** — Caiterz Area 2 ("Say Hamha to snoozer. You learn Zu Zu Zu",
  Clubhouse) and §2 ("You get it from Snoozer"). Audit: Clubhouse 1/1. Our
  data region says Boo Manor — wrong (already known, pending).
- **Heyhoo** — Caiterz Area 2 ("Stand on the stump. You learn Heyhoo!").
  Audit: Sunny 2/2. Our data region says Boo Manor — wrong (already known,
  pending).

**Region-label mismatches (22 of 76 traced words).** Programmatic comparison:
audit room → area vs `locations.json` `region`. The `region` field agrees with
the `regions.location_names` block (0 internal disagreements), and
`Locations.py` builds each AP location's region from that field — so these are
real gating labels, not cosmetic tags.

| Word | Audit site | Correct area | `locations.json` region |
|---|---|---|---|
| Go-P | Boo 5/32 | Boo Manor | Fun Land (known, pending) |
| Koochi-Q | Fun Land 3/1 | Fun Land | Sandy Bay |
| Stead-E | Boo 5/16 | Boo Manor | Wild Woods |
| Hamspar | Boo 5/11 | Boo Manor | Fun Land |
| Dingding | Boo 5/3 | Boo Manor | Fun Land |
| Pushie | Boo 5/15 | Boo Manor | Fun Land |
| Zuzuzu | Clubhouse 1/1 | Clubhouse | Boo Manor (known, pending) |
| Might-T | Wild 6/18 | Wild Woods | Sunny Peak |
| Thank-Q | Wild 6/15 | Wild Woods | Clubhouse |
| Tuggie | Sandy 4/13 | Sandy Bay | Sunny Peak |
| Sesam-E | Sunny 2/7 | Sunny Peak | Clubhouse |
| Heyhoo | Sunny 2/2 | Sunny Peak | Boo Manor (known, pending) |
| Nopookie | Boo 5/15 | Boo Manor | Fun Land |
| Flipflop | Boo 5/14 | Boo Manor | Fun Land |
| Rubrub | Sunny 2/23 | Sunny Peak | Clubhouse |
| Offdoff | Sunny 2/11 | Sunny Peak | Fun Land |
| Libert-T | Sunny 2/14 | Sunny Peak | Spat Tower (confidence `guess`) |
| Bloat-T | Sunny 2/20 | Sunny Peak | Clubhouse |
| Bestest | Sunny 2/17 | Sunny Peak | Clubhouse |
| Gofor | Clubhouse 1/1 | Clubhouse | Wild Woods |
| Lovedove | Sunny 2/20 | Sunny Peak | Wild Woods |
| Tran-Q | Clubhouse 1/1 | Clubhouse | Wild Woods |

The 10 starters (Hamha, Hif-Hif, Tack-Q, Digdig, Yep-P, No-P, Scoochie,
Lookie, Stickie, Scrit-T) have no lesson site by design; their region labels
are arbitrary (Lookie=Sandy Bay, Stickie=Sunny Peak, Yep-P=Sunny Peak, rest
Clubhouse). Cosmetic only, but Clubhouse would be the honest label for all ten.

**Impact.** `Rules.py` gates AP regions by area Access item (Clubhouse →
Sunny Peak needs Sunny Peak Access, etc.) and gates locations on their
`required_words`/`required_items`. A word in the wrong region therefore gets
the wrong Access gate. The dangerous direction is a word labeled as an
*earlier* area than its real site (logic thinks it is reachable early):
**Might-T** (labeled Sunny Peak, actually Wild Woods 6/18 — plus the wedding
chain) is the clearest softlock vector for progression items placed there.
The reverse direction (labeled later than reality: Heyhoo, Gofor, Tran-Q,
Dingding, Flipflop, Hamspar, Pushie, Nopookie, Stead-E, Sesam-E, Rubrub,
Offdoff, Bloat-T, Bestest, Lovedove, Libert-T, Koochi-Q, Tuggie, Thank-Q,
Zuzuzu, Go-P) makes logic overly conservative — seeds stay beatable in logic
but items are placed as if those words were later than they are. Heyhoo is the
most consequential of these because it is the hub word (gates Tuggie→Snorklie,
Offdoff, Liber-T, and the Hamlift chain).

### 2.2 Couples / pairs — 21 loves in the walkthroughs, 12 AP couples by design (not an oversight)

All three fully-read guides count the same loves, with the same numbering:
- CutyRamzez: "18/21 loves" after Might-T; "save the last 2 loves" post-Spat;
  final love is Hamtaro + Bijou (21st).
- 23jasdog23: loves numbered [17] wedding/Vast-T, [18] Wake-Q, [19] Might-T,
  [20] Swellie, [21] Hamtaro/Bijou; "21 loves have been saved!"
- Caiterz: header says "20 Loves to be saved" but that count excludes the
  final Hamtaro/Bijou love; its walkthrough describes the same 21 events.
  (Counting convention, not a disagreement.)

The 21 loves, mapped to our data and to the award selector (`Client.py`
`SELECTOR_TO_COUPLE_ID` + its comment, which names every non-AP selector):

| # | Pair (walkthrough) | Selector | Our status |
|---|---|---|---|
| 1 | Oxnard / Pepper | 1 | AP couple 1 ✓ |
| 2 | Arnie / little brother | 2 | AP couple 2 ✓ |
| 3 | Hamlift Duo | 3 | AP couple 3 ✓ (Lovedove) |
| 4 | Seamore / Barrette | 4 | AP couple 4 ✓ (Fend-D) |
| 5 | Pashmina / Penelope | 5 | AP couple 5 ✓ (Snorklie) |
| 6 | Sea Captain / wife | 6 | AP couple 6 ✓ (Hambond) |
| 7 | Blue Tail / Shy Girl | 7 | AP couple 9 ✓ (Jamout) |
| 8 | Sandy / Maxwell | 8 | AP couple 8 ✓ (Twirlie) |
| 9 | Ferris-wheel date (Luck-E couple) | 9 | Not an AP couple — word check Luck-E (id 124) covers it |
| 10 | Lost-wallet hamster + family | 10 | Not an AP couple — word check Trust-T (id 125) covers it |
| 11 | Robot / Inventor | 11 | AP couple 7 ✓ |
| 12 | Green + red hamsters, Boo Manor cage ("Strong Couple") | 12 | AP couple 10 ✓ (Flipflop) |
| 13 | Ham Red + son (ghost mother/son) | 13 | Not an AP couple — word check Hardihar (id 154) covers it |
| 14 | Howdy / Dexter | 14 | AP couple 12 ✓ (Stead-E) |
| 15 | Go-P hamster / Closet Girl | 15 | AP couple 11 ✓ (Dingding) |
| 16 | Wild Woods wedding couple | 16 | Not an AP couple — word check Vast-T (id 138) covers it |
| 17 | Inventor / wife | 17 | Not an AP couple — word check Wake-Q (id 158) covers it |
| 18 | Bog + Monkey (Ukii) | 18 | Not an AP couple — word check Might-T (id 139) covers it |
| 19 | George + sweetie (TV couple, Spat Tower) | 19 | Not an AP couple — word check Swellie (id 186) covers it |
| 20 | Hamtaro / Bijou (ending) | 20 | Not a check — the finale; correctly excluded |
| 21 | Cappy / Seedric (Acorn Ham) | 21 | Not an AP couple — word check Hamboree (id 173) covers it |

**Verdict: the 9 non-AP loves are correctly excluded, by a deliberate and
documented design decision** (`Client.py` lines ~69–97: "Selectors with no
entry here are loves the AP world does not track … and must never be
attributed to an AP couple"). Every one of the 9 is tied to a word lesson that
IS a check in the pool (8 of them) or is the ending (1). The pattern is
coherent: the 12 AP couples are the selector awards that gate area unlocks /
the reunite_couples goal; the other 9 are word-lesson-adjacent reunions whose
check is the word itself. **No couple check is missing.** Two mappings were
resolved by this audit and are worth recording:
- Selector 9 (Ferris-wheel date) = the Luck-E couple — confirmed by Caiterz
  Area 5 ("Go in the Ferris wheel… You get Luck-E") and §2 ("From the Ham
  Couple On The Ferris Wheel").
- Selector 19 (George) = the TV couple — confirmed by 23jasdog23 "Spat Tower
  3" ("you learn his name is George … you'll learn SWELLIE and save you're
  20th love!").
- The "Strong Couple" (AP 10) = the green + red hamsters freed when Hamtaro
  is rescued from the cage in Boo Manor — confirmed by CutyRamzez §4.4 and
  Caiterz Area 5 ("Hamtaro + Howdy are free! … You learn Flipflop").

**Couples.json notes.** AP 11 `required_words` is `["Hamlift"]` while our
traces say the Go-P/Closet Girl chain is gated on Nok-Nok (already pending,
user decision). AP 10 "Strong Couple" area is Boo Manor ✓. No other couple
discrepancy against the walkthroughs.

### 2.3 Overworld checks — marbles, boards, keys, gems, seeds/acorns

**Marbles (3/3 in pool, all flagged).** Blue Marble (id 384, flag 170, Digdig
by the pail, Sandy Bay), Green Marble (id 512, flag 171, Stickie Note 600–790
points, Fun Land), Red Marble (id 640, flag 172, wedding, Wild Woods). All
three guides agree on locations and methods (CutyRamzez §4.2/§4.3/§4.10;
23jasdog23 §7 Marbles; Caiterz §6). No mismatch. The marble → spoon chain
(Putput 3 marbles into the sword/spoon device, Tuggie → Legendary Spoon, id
327, flag 173, req Putput + Tuggie) matches all three guides.

**Boards (3/3 in pool, all flagged).** Board 1 — Barrette's board, Sandy Bay
(id 398, flag 166, "Hifhif the board she was on"); Board 2 — Boo Manor cliff
after the Silver Card (id 590, flag 167); Board 3 — from Boss after Spat
(id 263, flag 168, "Clubhouse - Boss's Board"). All three guides agree
(CutyRamzez §4.2/§4.4/§4.11 + FAQ; 23jasdog23 "Wildwoods 6" — "talk to Boss
and he'll give you an extra wood board"; Caiterz §7). The Silver Card (id 579,
flag 185, req Stickie) and the other Boo Manor cards (Bronze 578/flag 186 req
Ta-Dah; Gold 580/flag 184 req Scrub-E + Pushie; ID Card 577/flag 181 via
Ham-Swap) are all flagged and match the guides. No mismatch.

**Keys (6/6 in pool, all flagged).** Rainbow Key (id 326, flag 189 — same flag
as Cave Acorn, first-use caveat noted in the backlog doc), Wave/Ice/Moon/Sun
Keys from the Ham-Chat Contest (ids 259/258/260/261, flags 190/191/192/193, req
Lookie), Star Key (id 641, flag 194, req Pooie + Ta-Dah). All three guides
agree: 4 keys from the contest (Postie/mailham — "use Lookie on the paper near
the couch and choose all 4 words"), Rainbow Key from Panda after strap + 3
boards (Caiterz §3: "give the strap and 3 boards to panda and then go all the
way down till he says 'heyhoo!'"), Star Key from the rich lady via Pooie
Earrings + Ta-Dah. The 6 cave doors (one per area) are mechanics, not checks —
correctly absent. The Pooie Earrings chain is fully covered at its endpoints:
Recipe (id 642, flag 199, req Pooie) and Star Key (id 641) are flagged; only
the Accessory Shop purchase itself (id 264) is unflagged, which is the known
shop-purchase gap (no per-purchase flag). No mismatch.

**Slingshot chain (fully in pool).** Forked Branch (id 644, flag 200, req
Heyhoo), Rubber Band (id 645, flag 195, Ham-Swap 4 seeds), Slingshot (id 646,
flag 196, req Putput), Hamscope (word id 141, Wild 6/13). All three guides
agree on the chain (stick from Spat/Heyhoo on the dirt circle + rubber band →
inventor makes the slingshot → Hamscope). Matches `Rules.py` Access item
"Wild Woods Slingshot -> Spat Tower" (9106).

**Gems (30 — correctly excluded, but our count was wrong).** Both guides with
a gem list name **30 gems**: 6 unique 5-star (Uni-Star Spat Tower, Peace Moon
Boo Manor, Sun Stone Wild Woods, Wave Stone Sandy Bay, Ice Stone Fun Land,
Rainbow Stone Sunny Peak), 12 birthstones (Garnet, Amethyst, Aquamarine,
Diamond, Emerald, Pearl, Ruby, Peridot, Sapphire, Opal, Topaz, Turquoise),
12 others (Cube, Cheese, Storm, Ham, Banana, Berry, Sweet, Feather, Ammonite,
Dino Fossil, Glass Bead, Crystal). CutyRamzez §6 and 23jasdog23 §4 agree
exactly (same names, same area lists). **Our earlier working count of 28 was
wrong; the correct count is 30.** Gems come from Digdig spots and big rocks in
caves; unique gems come from one big rock per area and reappear if the
accessory made with them is thrown out (CutyRamzez FAQ). Our `locations.json`
has only 7 `dig` entries and rock grants are a documented no-op (shared
`AddRock` helper, no per-site flag — see backlog doc). Verdict: correctly
excluded as checks. The only progression-relevant gem use is the Pooie
Earrings recipe (1 Ammonite + 1 Banana Stone + 2 Glass Beads), whose endpoints
are already flagged (see Keys above).

**Seeds / acorns / rocks (correctly excluded; every guide spot maps onto a
known entry).** Every seed/acorn spot in 23jasdog23 §7 and CutyRamzez §9
(Tips) maps onto a `locations.json` entry that is either flagged or in the
removed backlog with a documented reason: Spat Tower rubble piles (ids
705/706, flags 470/471 — flagged ✓), Dresser Seeds (707, unflagged — shared
helper), Mushroom Seeds (649), Sunflower Lift Seeds (333), Scoochie Sunflower
Seeds (334), Seedric's Acorn Trade (336 — FLAG239 rejected per var109 census),
Roller Coaster Dig Seeds (516), Soccer Perfect Round Seeds (392), Blue Marble
Follow-up Seeds (396), Palm Tree Seeds (395), Jar Trade (389 — no unique flag,
clears 175–178), Dance Seeds (452), Mirror Ghost Rematch Seeds (588), Rose
Seeds (585), Closet Game Seeds (586), Rug Seeds (587 — Tuggie on the rug,
CutyRamzez FAQ), Coffin Acorn (584 — Jamout piano → coffin opens, CutyRamzez
§9 tip), Parakeet Acorn (648 — Hif-hif acorn → parakeets steal → shoot green
one twice), Entrance Acorn (647), Green Ham Acorn (517), Carnival Acorn Prize
(518), Acorn by Boutique (322 — Tack-Q tree), Sunflower Dig Spot (323),
Class A/B Rock Prizes (450/451 — rocks, no-op), Five Rocks (583), all six
Cave Rock Piles (331/393/394/589/650/708 — rocks, no-op), Tutorial Sunflower
Seeds (256), Dock Sunflower Seeds (453). **Nothing in the guides' seed/acorn
lists is in NEITHER our flagged list nor the removed backlog.** The backlog
doc's structural reason stands: seed/acorn grants go through shared flag-less
helpers, so per-location reporting is impossible without a ROM patch or
transient scene-context detection.

**Beach Jars (3/3 flagged; Jar 4 correctly has no entry).** Jar 1 (386, flag
175), Jar 2 (387, flag 177), Jar 3 (388, flag 176) — all flagged, all captured
live 2026-11-08. The 4th jar (flag 178, 4/5) has no location entry, which is
correct (it is a world-state flag, not a Beach Jar). Jar Trade (389) is
unflaggable (no unique flag; clears 175–178) — correctly excluded. The guides
mention "collect all three of the jars on the beach and go to the captain's
wife to exchange them for 10 seeds each" (23jasdog23 §7) — consistent.

**Other flagged overworld entries verified against the guides.** Hot Spring Egg
(id 324, flag 201 — Digdig in Seedric's spring; 23jasdog23 §5: "Digdig
anywhere and you'll get a hot spring egg. Digdig again and you'll get [Great
Springs]"), Strap (id 320, flag 165 — given to Panda; see §2.6), Battery (id
335, flag 161, req Offdoff), Monkey's Note (id 337, flag 164), Riddle Note
(397, flag 179), Love Note (391, flag 169), Pineapple (390, flag 180, req
Hif-Hif + Tinglie), Orange Hibiscus (449, flag 174 — Hula dance prize),
Photo Studio Training Seat (257, flag 163, req Lookie), Harmony's Love Shot
(262, flag 202, req Chukchuk), Medicine Fruit (643, flag 197, req Hamscope —
the Might-T medicine fruit), Spat Tower Entrance Acorn (704, flag 449),
Left/Right Rubble Piles (705/706, flags 470/471). All present and consistent
with the guides. No disagreements on room or requirement found in this pass.

### 2.4 Ham-Jams, photos, accessories, dances, clothes

**Ham-Jams (10 songs; 6 flagged, 1 in-data unflagged, 2 absent, 1 starter).**

| # | Song | Our status | Guide method (all three agree) |
|---|---|---|---|
| 1 | Hamtaro Time | Correctly excluded (starter) | Default, have it from the start |
| 2 | Condor's Wings | Flagged (321, flag 321) | Hamha the feather, Sunny Peak |
| 3 | Great Springs | Flagged (325, flag 322) | Digdig in Seedric's hot spring (2nd Digdig) |
| 4 | Hidden Riches | Flagged (385, flag 323) | Tack-Q the big rock after the music puzzle; Hifhif the note |
| 5 | Dizzy for You | Flagged (448, flag 324) | Blue ham in the Hula contest hall |
| 6 | Go Ham Rangers | **In data (id 514) but unflagged** | Re-watch the Ham Ranger show after reuniting Ham Red + son; bow-tie ham gives it |
| 7 | Flower Waltz | Flagged (513, flag 326) | Perfect score at Tic-Tack-Q, Fun Land |
| 8 | Moonlight | Flagged (582, flag 327) | Nok-Nok + Pushie wall, Jamout piano, 3 questions (Moonlight/Beethoven/Piano) |
| 9 | Monkey Salsa | **NOT in `locations.json` at all** | Post-game: Bog's Hot Spring Egg hatched; name the chick |
| 10 | Hamour | **NOT in `locations.json` at all** | Post-game: reporter rabbit in Spat Tower, then Drizzle/parasol hamster outside |

**Go Ham Rangers** (id 514, req Fussfuss, no `resolution_flags`) is a known
removed entry (backlog doc, Fun Land). It is gated on the Ham Red/son reunion
and the second Ham Ranger show. It needs a flag trace — if a sole-write flag
exists for the song grant, it is re-addable and the pool grows 149 → 150.
**Monkey Salsa** and **Hamour** are not even catalogued. Both are post-game
and gated on tracked state (Monkey Salsa on the Might-T chain + Hot Spring Egg
id 324; Hamour on defeat_spat + the Spat Tower post-game NPCs). They need the
same treatment: catalogue them, trace for a flag, and add them if reportable
(pool 149 → 151 if both flaggable). None of the three is progression-critical
in vanilla (they are post-game collectibles), so the impact is pool
completeness, not logic breakage — but Monkey Salsa is gated on the Might-T
chain, which is itself the last unlearned word, so it belongs in the same
verification pass as Might-T.

**Photos.** The Photo Studio Training Seat is a flagged check (id 257, flag
163, req Lookie) — the Clubhouse photo studio is in the pool. The Boo Manor
picture ("found a picture at Boo Manor… help you get across that gap in the
floor after you give the board to Panda", CutyRamzez FAQ) is a mechanic, not a
check — correctly absent. No photo collectible is missing.

**Accessories (80 listed, CutyRamzez §7 — guide admits partial).** Crafted
from gems at the Accessory Shop (Boutique). Correctly excluded as checks: they
are a crafting sink bought with filler currency, with no per-accessory flag.
The single progression-relevant accessory is **Pooie Earrings** (#54: 1
Ammonite + 1 Banana Stone + 2 Glass Beads) → Ta-dah to the rich lady → Star
Key. That chain's endpoints are flagged (Recipe id 642, Star Key id 641); only
the shop purchase (id 264) is unflagged. No accessory check is missing.

**Dances.** The Class A Hula Contest dance (Greatchu, Delin-Q, Zuzuzu,
Hamtast, Bye-Q, Goodgo, Bloat-T, Blushie, Hamtast, Dazzlie, Lalalala — all
three guides agree, including Hamtast twice) requires Hamtast, Blushie, and
Lalalala. The contest reward is a rock ("mysterious rock") — a no-op. The
dance steps are all word checks already in the pool. Verdict: correctly
excluded as a separate check. Class B (Hulahula anywhere) and Class C (edit
one thing) are likewise not checks. Note the dependency: the Class A dance
cannot be completed without Hamtast, so **Hamcheer (the final word, taught by
Harmony + Boss after the Class A win) is gated on Hamtast** — another reason
the Hamtast route in §2.6 matters.

**Clothes / outfits (not tracked at all).** 23jasdog23 §6 (new in v1.1) lists
clothing shops in 6 areas (Fun Land, Boo Manor, Spat Tower, Wildwoods, Sunny
Peak, Sandy Beach) with seed prices (3–20 seeds per item: Reindeer Suit, Santa
Cap, Wedding Dress, Astro Suit, Tuxedo, Cowboy Hat, etc.). Neither CutyRamzez
nor Caiterz lists clothes. Our data has no clothing entries at all. Verdict:
correctly excluded — cosmetic, bought with filler currency (seeds), no flags,
no progression effect. Noted here only because it is a guide-covered category
with zero representation in our data.

### 2.5 Story / area progression — matches our 7 Access items and Rules.py gating

The walkthroughs' area order matches our 7 Access unlock items and the
`Rules.py` entrance gating exactly:
Tutorial/Clubhouse → Sunny Peak (Tutorial Seeds → Sunny Peak Access, 9101) →
Sandy Bay (Oxnard Reunited → Sandy Bay Access, 9102) → Fun Land (Pashmina
Reunited → Fun Land Access, 9103) → Boo Manor (Robot Reunited → Boo Manor
Access, 9104) → Wild Woods (Strong Couple Reunited → Wild Woods Access, 9105)
→ Spat Tower (Wild Woods Slingshot → Spat Tower Access, 9106), plus Hula
Island (Sea Captain Reunited → Hula Island Access, 9107). CutyRamzez's TOC
order (Sunny → Sandy → Fun Land → Boo → Sandy II → Boo II → Fun Land II →
Wild Woods → Sunny II → Wild Woods II → Spat → Sandy III) and 23jasdog23's
chapter order (Sunny Peak 1 → Sandy Bay 1 → Fun Land 1 → Boo Manor 1 →
Sandy Bay 2 → Boo Manor 2 → Fun Land 2 → Boo Manor 3/Fun Land 3 → Wildwoods 1
→ Sunny Peak 2 → Wildwoods 2/Sunny Peak 3 → Wildwoods 3 → Sunny Peak 4 →
Wildwoods 4 → Sunny Peak 5 → Wildwoods 5/Spat Tower 2 → Wildwoods 6 → Spat
Tower 3 → Sandy Bay 3/Sunny Peak 5/Sandy Bay 4/END) both follow the same
gating. No area, room, or story beat in the guides is unaccounted for in our
logic, with the following specific checks:

- **Slingshot / Hamapault.** All three guides: stick (Heyhoo on the dirt
  circle) + rubber band (Ham-Swap, 4 seeds) → inventor makes the slingshot →
  Hamscope → Hamapault 2 to Spat Tower. Matches our data (644/645/646 + word
  141) and Access item 9106. ✓
- **Love Shot / Boss sequence.** All three guides: after Spat Tower 2, Harmony
  teaches Passchat + Tran-Q + Gofor; then Chukchuk → Hamteam on Harmony →
  Love Shot; then Hamscope Spat's mouth when open → Pooie → defeat. Matches
  our `Rules.py` defeat_spat gating (Chukchuk + Hamteam) and the Love Shot
  check (id 262, flag 202). One correction: the guides say Harmony teaches
  **three** words at that point (Passchat, Tran-Q, Gofor), not just Gofor —
  our audit confirms all three are Clubhouse 1/1. ✓
- **Ta-Dah marbles.** All three guides: 3 marbles → Putput into the
  sword/spoon device in the Sunny Peak minecart cave → Tuggie → Legendary
  Spoon → inventor's wife (Ta-Dah) → Wake-Q → Hamapault 2. Matches our data
  (384/512/640 + 327 + 643 + 158). The guides do **not** mention Ta-Dah being
  missable or the couple-9 ordering constraint; our trace (Ta-Dah window 5/6,
  missable if couple 9 is done first) is not contradicted by the guides, but
  also not corroborated by them. No action — the trace stands.
- **FLAG390.** The guides never mention a FLAG390-like gate (it is an internal
  flag). They describe Spat Tower entry via the slingshot/Hamapault, which is
  consistent with our finding that area flag 70 (not FLAG390) gates world-map
  cursor 7. No contradiction.
- **loves==20 unreachable (this lineage).** The guides describe the full
  21-love path. Our finding is lineage-specific (our lineage's loves max is
  ~12 because of missed reunions + AP distribution), not a game fact. The
  guides do not contradict it.
- **sel-9 deadlock (2.9→2.12).** The guides describe traversing Sunny Peak
  through 2.9→2.12 without mentioning a deadlock. Our trace proves the 2.9
  SEL-9 handler deadlocks (wrong CALL target, spin-waits on var96==0). Either
  the guides' route uses a different exit from 2.9, or the deadlock is
  conditional on state our lineage had (VAR96). **Open question, low
  priority:** re-check the exact walkthrough route through 2.9 against the
  sel-9 handler before treating the deadlock as unconditional. The 1-byte fix
  design (file offset 0x606a5, 0x84→0x8d) is unaffected by this question, but
  the "proven vanilla bug" claim should carry the caveat until the guides'
  route is reconciled.

### 2.6 Known gaps, cross-checked against the walkthroughs

| Known gap | What the walkthroughs say | Verdict |
|---|---|---|
| **sel-9 deadlock (2.9→2.12)** | Guides traverse 2.9→2.12 without mentioning a deadlock. | Not contradicted, not corroborated. Open question whether the guides' route uses a different exit or the deadlock is state-conditional. See §2.5. |
| **Hamtast unobtainable (var125==2 vs ==7)** | **All three fully-read guides describe a natural route** (see §(a).1): 3 boards + strap → Panda → down to the lever/first floor → back up → Hamha → Hamtast. 23jasdog23 gives the same route (paraphrased): hand Panda the collected boards and the strap, go back down to the lever on the first floor, then come back up, after which Panda teaches Hamtast. Caiterz §3: "give the strap and 3 boards to panda and then go all the way down till he says 'heyhoo!'" | **HIGHEST PRIORITY — our "unlearnable" verdict is likely wrong.** The lever trip is a state transition our trace likely missed and may be the var125 writer. Re-trace before patching. |
| **Might-T ent-26 missing placement** | **All three fully-read guides describe a natural route** (see §(a).2): post-wedding + post-Wake-Q, Bog + monkey in Wild Woods → Hamha Bog → Tack-Q monkey → medicine fruit (green parakeet) → Might-T. | **HIGHEST PRIORITY — our "blocked" verdict needs revision.** Placement is story-gated (wedding/Wake-Q), not absent. Complete the var198 wedding chain, then re-check 6/18. |
| **FLAG390 no set mechanism** | Guides describe Spat Tower entry via slingshot/Hamapault; no FLAG390-like gate mentioned. | Consistent with our finding (area flag 70 gates cursor 7). No contradiction. |
| **Ta-Dah missable** | Guides do not mention missability or the couple-9 ordering constraint. | Not contradicted, not corroborated. Trace stands. |
| **loves==20 unreachable (lineage)** | Guides describe the full 21-love path. | Lineage-specific, not a game fact. No contradiction. |
| **Gofor / Blushie blocked-then-AP-learned** | **Guides had the answers all along.** Blushie: Stickie bushes, Sunny Peak (all three guides + toby_lover). Gofor: Harmony teaches it in the Clubhouse with Passchat + Tran-Q (all three guides + audit Clubhouse 1/1). We looked for Gofor in the Boss dialogue; the natural route was Harmony. | **Lesson recorded:** walkthroughs can resolve "blocked" words. Both words are now learned (AP items), so this is moot live — but the region labels (Gofor Wild Woods, Blushie Sunny Peak ✓) and the lesson-site record should be corrected. |

---

## (c) Table of every omitted pair / collectible, with verdict

### Omitted pairs (the 9 loves not among our 12 AP couples)

| Pair | Selector | Word check that covers it | Verdict |
|---|---|---|---|
| Ferris-wheel date (Luck-E couple, Fun Land) | 9 | Luck-E (id 124) | Correctly excluded — deliberate design decision (`Client.py`); mapping confirmed by Caiterz |
| Lost-wallet hamster + family (Fun Land) | 10 | Trust-T (id 125) | Correctly excluded — deliberate design decision |
| Ham Red + son, ghost mother/son (Fun Land) | 13 | Hardihar (id 154) | Correctly excluded — deliberate design decision |
| Wild Woods wedding couple | 16 | Vast-T (id 138) | Correctly excluded — deliberate design decision |
| Inventor + wife (Wild Woods) | 17 | Wake-Q (id 158) | Correctly excluded — deliberate design decision |
| Bog + Monkey / Ukii (Wild Woods) | 18 | Might-T (id 139) | Correctly excluded as a couple check — but the Might-T word itself is the open blocked item (see §(a).2); the award tail sets var121=18, proving this pair does produce a selector award |
| George + sweetie, TV couple (Spat Tower) | 19 | Swellie (id 186) | Correctly excluded — deliberate design decision; "George" mapping confirmed by 23jasdog23 |
| Hamtaro + Bijou (ending) | 20 | — (no word) | Correctly excluded — the finale, not a check |
| Cappy + Seedric, Acorn Ham (Sunny Peak) | 21 | Hamboree (id 173) | Correctly excluded — deliberate design decision |

### Omitted collectibles

| Collectible | Guide source | Our status | Verdict |
|---|---|---|---|
| Monkey Salsa (Ham-Jam #9) | CutyRamzez §8/§10; 23jasdog23 §5 | **Not in `locations.json` at all** | **Missing from data — needs flag trace; candidate check** (pool 149→150 if flaggable). Gated on Might-T chain + Hot Spring Egg |
| Hamour (Ham-Jam #10) | CutyRamzez §8/§10; 23jasdog23 §5 | **Not in `locations.json` at all** | **Missing from data — needs flag trace; candidate check** (pool 149→151 if flaggable). Post-Spat |
| Go Ham Rangers (Ham-Jam #6) | CutyRamzez §8/§10; 23jasdog23 §5 | In data (id 514) but unflagged (removed) | Needs live verification / flag trace — potentially missing check. Gated on Ham Red/son reunion + 2nd show |
| Hamtaro Time (Ham-Jam #1) | All guides | Not in data | Correctly excluded — starter |
| Gems (30: 6 unique + 12 birthstones + 12 others) | CutyRamzez §6; 23jasdog23 §4 | Not in data as checks (7 `dig` entries only) | Correctly excluded — rock/dig grants are a documented no-op (shared `AddRock`, no per-site flag). Correct our working count from 28 to **30** |
| Accessories (80 listed, partial) | CutyRamzez §7 | Not in data as checks | Correctly excluded — crafting sink, no per-accessory flag. Pooie Earrings chain endpoints already flagged (Recipe 642, Star Key 641) |
| Clothes / outfits (6 shops) | 23jasdog23 §6 only | Not in data at all | Correctly excluded — cosmetic, seed-bought, no flags, no progression effect |
| Photos (Boo Manor picture) | CutyRamzez FAQ | Not in data | Correctly excluded — mechanic (cross the floor gap after giving Panda the board), not a check. Photo Studio Training Seat (257) is flagged |
| Seeds (all spots: rubble, dresser, mushrooms, sunflower lift, Scoochie sunflower, soccer headers, roller coaster dig, palm tree, rug, mirror rematch, roses, closet game, dance, dock) | CutyRamzez §9; 23jasdog23 §7; Caiterz §7 | Flagged (705/706 only) or in removed backlog with documented reason | Correctly excluded — shared flag-less helpers; every guide spot maps onto a known entry (flagged or removed). Nothing is in NEITHER list |
| Acorns (all spots: boutique tree, cave, coffin, parakeet, entrance tree, green ham, carnival prize) | CutyRamzez §9; 23jasdog23 §7 | In removed backlog (322/584/648/647/517/518) or Seedric trade (336, FLAG239 rejected) | Correctly excluded — shared flag-less helpers |
| Rocks (cave rock piles ×6, Class A/B prizes, Five Rocks, Digdig It prize) | CutyRamzez §6/§7; 23jasdog23 §7 | Removed (rock_shuffle documented no-op) | Correctly excluded — no per-site flag |
| Jar Trade (captain's wife, 10 seeds/jar) | 23jasdog23 §7 | In data (389) but unflagged | Correctly excluded — no unique flag (clears 175–178); flag 296 is the treasure hunter's marker, not the trade |
| Seedric's Acorn Trade (20 seeds/acorn) | All guides | In data (336) but unflagged | Correctly excluded — FLAG239 rejected per var109 census (Path 2 reachable before first trade) |
| Cave doors (6, one per area) | CutyRamzez §4.13; Caiterz §3 | Not in data | Correctly excluded — mechanics (key usage), not checks. The 6 keys are all flagged |
| Hula dance prizes (Class A rock, Class B rock, Dance Seeds) | 23jasdog23 §7; CutyRamzez §4.12 | Removed (450/451/452) | Correctly excluded — rock/currency, no-op |
| Tutorial Sunflower Seeds | — | Removed (256) | Correctly excluded — filler |

---

## (d) Walkthrough errors our traces already corrected (do not regress)

These are places where a guide is wrong and our traces/data are right. Do not
"fix" our data to match the guide.

1. **Caiterz §2 word list: Bloat-T "in Wild Woods".** Caiterz's own
   walkthrough (Area 6, Sunny Peak section) says "Hamha the hamster laying
   down. (the ones with the seeds.) You learn Bloat-T" in Sunny Peak, and our
   audit pins Bloat-T to Sunny 2/20. The §2 word-list entry ("Hamster Laying
   Down in Wild Woods") contradicts its own walkthrough. Our data (Sunny Peak)
   is right.
2. **Caiterz header: "20 Loves to be saved".** The game has 21 loves (20 +
   Hamtaro/Bijou). CutyRamzez and 23jasdog23 both count 21, and `Client.py`
   documents 21 selector sites (1–21). Caiterz's 20 excludes the finale. Our
   count of 21 is right; do not "correct" it to 20.
3. **Our earlier working gem count (28) was wrong, not the guides'.** Both
   CutyRamzez §6 and 23jasdog23 §4 list 30 gems (6 + 12 + 12). Correct our
   notes to 30.
4. **23jasdog23's word spellings `CHUCKCHUCK`, `PERSKIE`, `RUB-RUB`.** These
   are the guide's variants. The game's canonical spellings (per our data and
   CutyRamzez) are Chukchuk, Perksie, Rubrub. Do not rename our words to match
   23jasdog23.
5. **Caiterz's duplicated Harmony-words passage.** Caiterz teaches Passchat +
   Tran-Q + Gofor twice (Area 5 and again in Area 6: "Wait.. Didn't we just
   learn those??"). The guide itself flags the duplication. It is a guide
   quirk, not two separate lessons. Our audit (all three Clubhouse 1/1, one
   shared chain) is right.
6. **Caiterz's Cappy/Bog passage (Area 6) merges two events.** It describes
   Cappy being captured, Bog letting him go, and "Another love is Saved!"
   in one breath, conflating the Hampact lesson (Wild 6/19 SEL-12, Bizzaroo)
   with the Cappy/Seedric love (selector 21, Hamboree). Our traces keep them
   separate (Hampact lesson 6/19; Cappy/Seedric award selector 21). Do not
   merge them.
7. **The guides' implication that 2.9→2.12 is traversable.** CutyRamzez and
   Caiterz describe passing through Sunny Peak 2.9→2.12 without mentioning a
   deadlock. Our trace proves the 2.9 SEL-9 handler deadlocks (wrong CALL
   target). **Caveat:** this is only a confirmed guide gap if the guides'
   route actually uses the sel-9 exit; it may use a different exit or the
   deadlock may be state-conditional (see §2.5). Do not drop the sel-9 fix
   design on the guides' say-so, but do reconcile the route before calling the
   deadlock unconditional.

**Withdrawn concerns (things the summary flagged as possible walkthrough
mismatches that this audit resolves in the guides' favour):**
- *Bizzaroo's lesson site.* The guides say Sandy Bay (tanning hamster); our
  audit says Sandy 4/6. There is no mismatch — 6/19 SEL-12 is where Bizzaroo
  is *used*, not learned.
- *Go-P's lesson.* The guides say "Thump-P on the blue hamster" in Boo Manor;
  our audit says Boo 5/32. They agree. Only our data's `region` label (Fun
  Land) is wrong.
- *The 21 loves vs our 12 AP couples.* Not a guide error and not a data
  omission — a deliberate, documented design decision (`Client.py`). Every
  non-AP love maps to a word check or the ending.

---

## Coverage, limitations, and follow-ups

- **toby_lover is only partially read (lines 0–543).** Its Wild Woods / Spat
  sections, Ham-Chat list, Ham-Jam list, Gem list, and Accessory list were NOT
  compared. Its confirmed contributions so far: controls (Start/R = dictionary,
  L = Select, B = run), the status menu (loves, words, seeds, acorns, rocks,
  Love Meter), Harmony teaching words at Love Meter checkmarks, Rubrub
  strength scaling with the Love Meter, Blushie via Stickie bushes (Sunny Peak
  Trip 1), and Oxnard/Pepper requiring Bijou. **Follow-up:** finish toby_lover
  lines 543–3804 and fold any new findings into this report.
- **No live verification was done in this audit** (static-only by task design).
  The two highest-priority findings (§(a).1 Hamtast, §(a).2 Might-T) are
  walkthrough + audit corroborations that *contradict prior trace conclusions*;
  they need a re-trace (Hamtast: Panda board-giving + lever sequence) and live
  verification (Might-T: complete the var198 wedding chain, then re-check
  6/18) before any patch or injection is applied.
- **Region-label fix (§(a).3) needs a user-approved data change.** The fix is
  mechanical (22 `region` fields in `locations.json` + the matching
  `regions.location_names` lists, which currently agree with the wrong labels),
  but it changes AP region assignment and therefore seed generation; the test
  suite's region counts will need updating. Do not apply silently.
- **Ham-Jam flag traces (Monkey Salsa, Hamour, Go Ham Rangers)** are the
  remaining pool-completeness work from this audit. If all three are flaggable,
  the pool grows 149 → 152.
- **Deliverables checklist staleness confirmed.** It still lists Blushie/Gofor
  as the only unlearned words (both learned via AP items 2026-11-11) and states
  Hamtast is "UNLEARNABLE in the shipped ROM" — the latter is now disputed by
  three independent guides (§(a).1). The checklist should be updated when the
  Hamtast re-trace lands.

---

## Sources

- Walkthroughs: CutyRamzez v3.75 (supercheats walkthrough01.txt, 3247 lines);
  toby_lover (supercheats walkthrough02.txt, lines 0–543); 23jasdog23 v1.1
  (GameFAQs faqs/48174, 2558 lines); Caiterz v1.3 (GameFAQs faqs/22896, 1448 lines).
- Our data: `HamHamPelago/Archipelago/worlds/hamham_heartbreak/data/locations.json`
  (173 entries), `data/couples.json` (12 couples), `data/words.json` (86 words),
  `data/items.json` (Access items 9101–9107), `Client.py`
  (`SELECTOR_TO_COUPLE_ID` + selector census comment), `Rules.py` (entrance +
  location access rules), `Locations.py` (region built from entry `region` field).
- Traces: `word_lesson_audit_2026-11-08.md` (table (a), all 86 lesson sites),
  `deliverables_checklist.md` (flag165/Hamtast census, Ta-Dah, FLAG390),
  `docs/backlog-overworld-tracing.md` (36 removed locations + reasons),
  `wild_618_619_sel7_sel12_trace_2026-11-11.md` (Might-T ent-26),
  `hamtast_retrace_2026-11-10.md` (Hamtast var125).
