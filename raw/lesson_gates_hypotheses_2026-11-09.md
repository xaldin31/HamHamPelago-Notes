# Lesson Gates — Hypothesised (2026-11-09)

Static-only synthesis. Sources: `word_lesson_audit_2026-11-08.md` (all 86 lesson
sites traced), `stage_var_census_2026-11-09.md` (stage-var writers/readers),
`flag165_census_2026-11-09.md` (var125/Hamtast), plus the dedicated lesson
reports named inline. **No new lesson sites were audited here** — that work is
closed. This document synthesises the traced facts into hypothesised gates and
labels every hypothesis as such.

## How to read this document

- **Traced fact** — a code fact from the audit/census (fragment address, menu
  item, BRFLAG/BR gate, SETVAR writer). Cited to its source.
- **Hypothesis** — an inference about what the traced facts imply for
  reachability, ordering, or AP logic. Labelled **HYPOTHESIS** with a
  confidence level and a falsifier (the live observation that would confirm or
  kill it).
- **Confidence**: **High** = the trace directly supports it (a menu item is
  the prerequisite word, or a BR gate is explicit). **Medium** = inferred from
  a menu item plus a plausible ordering, but a branch semantic or the live
  reachability is not fully pinned. **Low** = speculative ordering with no
  direct trace support.
- **Learn flag** for a word = word_id + 70 (e.g. Heyhoo 48 → FLAG118).
  A "menu item 5 is X" gate means the word X must be known for the menu to
  offer it (the menu predicate table only lists known words); the lesson then
  fires on picking that item. This is the mechanism behind most
  lesson→lesson chains.

---

## 1. The Heyhoo hub chains

Heyhoo (word 48, FLAG118) is the hub word: it gates three downstream lessons
directly and one shared routine, and is a 7/1 FLAG422 event word and a
couple-8 requirement.

### 1.1 Heyhoo → Tuggie → Snorklie

- **Traced facts.** Heyhoo lesson: Sunny 2/2, fragment 0x08058f5e,
  SEL=6 tile (0x0406 strip row 14 cols 3–12), cutscene tail
  (audit §3.1). Tuggie lesson: Sandy 4/13, Heyhoo cutscene tail with the
  wise-hamster storyteller (entity 16, tile (14,19)); gates FLAG319==1,
  FLAG306==1, FLAG312==0, FLAG114==0, Heyhoo learned (FLAG118=1, inferred)
  (`tuggie_lesson_2026-11-07.md`). Snorklie lesson: Sandy 4/12, tail of the
  Pashmina/Penelope couple-5 reunion cutscene (SEL=3 ent 19 → 6-item menu →
  item 5 Tuggie); gates FLAG312==0, var429!=2, FLAG91==0
  (`snorklie_lesson_2026-11-07.md`); FLAG312 byte is 0x03002197 mask 0x01.
- **HYPOTHESIS (High): Heyhoo is a hard prerequisite for Tuggie.**
  The Tuggie cutscene is entered via a Heyhoo menu pick (the 4/13 Heyhoo
  cutscene), and the audit lists Heyhoo-learned as a gate. Falsifier: a live
  4/13 Heyhoo cutscene that teaches Tuggie while FLAG118==0, or a Tuggie
  lesson firing with FLAG118==0.
- **HYPOTHESIS (High): Tuggie is a hard prerequisite for Snorklie.**
  The Snorklie lesson is the tail of a cutscene whose menu item 5 is Tuggie
  (the couple-5 reunion menu offers Tuggie only if known). Falsifier: a live
  Snorklie lesson firing with FLAG114 (Tuggie learn flag) == 0.
- **HYPOTHESIS (Medium): the chain is strictly ordered Heyhoo → Tuggie →
  Snorklie, and Snorklie cannot be learned before the couple-5 reunion.**
  Snorklie's lesson is inside the couple-5 reunion cutscene, so it requires
  the reunion to have happened (FLAG312 is the couple-5 resolution flag).
  Falsifier: a Snorklie lesson firing outside the 4/12 reunion cutscene.
- **HYPOTHESIS (Medium): the var146 stage advance in the 4/13 Heyhoo
  cutscene is the Tuggie gate's stage var.** The Tuggie report left var146
  (0x02003A22) as the open item: branch B needs var146=2. If var146 sticks
  at 1, keep selecting Heyhoo. Falsifier: a live var146 read that does not
  advance 1→2 across Heyhoo selections in 4/13.

### 1.2 Heyhoo → Offdoff

- **Traced facts.** Offdoff lesson: Sunny 2/11, fragment 0x08062df6,
  SEL=7 handler (BR var38==2) → 6-item menu [1,2,3,4,48,0] → item 5
  (Heyhoo) → lesson (audit §3.8). Gates: FLAG132==0, var38==2, Heyhoo
  learned (menu item 48 offered only if known). var38 is the cross-room
  Offdoff stage var: 0 → 1 (set in 2.17 by the Mega-Q chain) → 2 (2.11
  var38==1 cutscene) → 3 (Offdoff lesson, one-shot, FLAG332=1)
  (census var38). Offdoff is a couple-8 requirement + location-required
  (Battery).
- **HYPOTHESIS (High): Heyhoo is a hard prerequisite for Offdoff.**
  The Offdoff menu item 5 is Heyhoo; the menu only offers known words.
  Falsifier: a live Offdoff lesson firing with FLAG118==0.
- **HYPOTHESIS (High): Offdoff additionally requires the Mega-Q chain to
  have run (var38==2).** The SEL=7 handler branches on var38: ==2 → Heyhoo
  menu / Offdoff path; !=2 → falls through to the Stickie menu / Blushie
  path. var38==1 is set only by the 2.17 Mega-Q chain (entered at
  var37==5), and var38==2 is set only by the 2.11 var38==1 cutscene.
  Falsifier: a live Offdoff lesson firing with var38!=2.
- **HYPOTHESIS (Medium): the 2.11 var38==1 cutscene fires on entry to
  2.11 once var38==1, so the Offdoff chain is: Mega-Q (2.17) → enter 2.11
  (cutscene sets var38=2) → SEL=7 → Heyhoo → Offdoff.** The census shows
  a BR var38==1 at 0x08062602 (2.11 main-loop entry) → 0x0806283c (the
  cutscene ending with var38=2). Falsifier: entering 2.11 with var38==1
  and the cutscene not firing, or var38 staying 1.

### 1.3 Heyhoo → Liber-T (2/20 shared routine)

- **Traced facts.** The 2/20 shared lesson routine (teaches word 12, word 77
  Lovedove, word 66) is entered via sel-4/sel-5 menu case 5 (Heyhoo)
  (audit §2; `lovedove220` memory). Liber-T (65) is also in 2/14 (sel-4
  case 5 Pakapaka — see §1.6).
- **HYPOTHESIS (Medium): Heyhoo gates the 2/20 Liber-T/Hamlift/Lovedove
  routine.** The routine is entered via a menu case 5 that is Heyhoo, so
  the routine is reachable only when Heyhoo is known. Falsifier: the 2/20
  routine firing with FLAG118==0. Note: the 2/20 routine's reachability in
  the live VAR123=4 state is itself unresolved (the sel-14/15/17 tiles exist
  only in the VAR123=1/3/6 blobs, not the VAR123=4 blob) — so this
  hypothesis is doubly conditional.

### 1.4 Heyhoo → 7/1 FLAG422 event

- **Traced facts.** FLAG422 is set only inside Spat Tower 7/1 (sole writer
  0x080c7ea6 in subroutine 0x080c7e62), called from four 7/1 fragments each
  setting one of FLAG673/674/675/676. Heyhoo fires FLAG674. All four must
  fire in one visit (leaving 7/1 resets 673/674/675). FLAG422 was set live
  2026-11-08 (checkpoint `spat-71-flag422-done-2026-11-08.State`).
- **HYPOTHESIS (High): Heyhoo is a hard prerequisite for FLAG422.**
  The FLAG674 event requires picking Heyhoo in the 7/1 word menu, and the
  menu only offers known words. Falsifier: FLAG422 set live with FLAG118==0
  (already falsified in the other direction — FLAG422 was set live with
  Heyhoo known, which is consistent).

---

## 2. Gasp-P → Hamteam → Goodgo → Blash-T

- **Traced facts.** Gasp-P lesson: Sandy 4/5, fragment 0x0808d580, armed via
  SEL-11 menu in 4/4; fires on entry while var133==1 (fired live 2026-11-08
  during the Jar 4 chain) (`gasp_p_lesson_2026-11-07.md`). Hamteam lesson:
  Fun Land 3/12 via SEL-10 item 5 Gasp-P; gates var167<5, var168∈{0,1},
  FLAG142=1 (Gasp-P learned) (`chukchuk_hamteam_lessons_2026-11-07.md`).
  Goodgo menu item is Hamteam. Blash-T menu item is Goodgo (audit §2).
  Gasp-P is a couple-8 requirement. Hamteam + Chukchuk feed the Love Shot /
  FLAG202 Boss sequence for defeat_spat.
- **HYPOTHESIS (High): Gasp-P is a hard prerequisite for Hamteam.**
  The Hamteam menu item 5 is Gasp-P, and FLAG142==1 is an explicit gate.
  Falsifier: a live Hamteam lesson firing with FLAG142==0.
- **HYPOTHESIS (High): Hamteam is a hard prerequisite for Goodgo, and
  Goodgo for Blash-T.** Each is the menu item 5 of the next lesson's menu.
  Falsifier: a live Goodgo lesson firing with FLAG85 (Hamteam learn flag)
  == 0, or a Blash-T lesson firing with Goodgo's learn flag == 0.
- **HYPOTHESIS (Medium): the chain is strictly ordered and each step
  requires the previous word to be known at the time of the menu pick.**
  This is the standard menu-item mechanism; no stage var is known to
  substitute for the word. Falsifier: any step firing without its
  predecessor word known.
- **HYPOTHESIS (Medium): Hamteam's var167/var168 gates make the chain
  missable.** Hamteam requires var167<5 and var168∈{0,1}; if the player
  advances var167/var168 past the window (by doing Fun Land content in a
  different order), Hamteam may become unreachable, which would block
  Goodgo, Blash-T, and the Love Shot sequence. Falsifier: a live Hamteam
  lesson firing with var167>=5 or var168>=2.

---

## 3. Bluhoo → Oopsie

- **Traced facts.** Bluhoo lesson: Sunny 2/2, fragment 0x08058e8f, SEL=3 →
  4-item menu → item 1 (Hamha) → lesson (audit §3.2). Gates: FLAG115==0,
  FLAG237==0 (first-talk flag). The var126==3 skip is a **dead branch** (no
  =3 writer; census var126). Oopsie lesson: Sunny 2/6, fragment
  0x0805d7e8, SEL=8 → 6-item menu [1,2,3,4,45,0] → item 5 (Bluhoo, word 45)
  → lesson (audit §3.14). Gates: FLAG116==0, Bluhoo learned (menu item 45
  offered only if known — pred table 0x0805db44). Bluhoo is a couple-1
  requirement.
- **HYPOTHESIS (High): Bluhoo is a hard prerequisite for Oopsie.**
  The Oopsie menu item 5 is Bluhoo. Falsifier: a live Oopsie lesson firing
  with FLAG115==0.
- **HYPOTHESIS (Medium): Bluhoo itself is ungated apart from its own
  learn flag and FLAG237.** The var126==3 skip is dead (census), so the
  only gates are FLAG115==0 and the first-talk FLAG237==0. Falsifier: a
  live Bluhoo lesson failing to fire with FLAG115==0 and FLAG237==0.

---

## 4. Pakapaka → Liber-T

- **Traced facts.** Pakapaka lesson: Sunny 2/18, fragment 0x08069ce7,
  SEL=7 → 6-item menu [1,2,3,4,10,0] → item 5 (Lookie, word 10, a starter
  so always known) → lesson (audit §3.11). Gates: FLAG139==0 (checked
  twice), flag350==0, flag16==0. Pakapaka is a couple-2 (Arnie) requirement.
  Liber-T lesson: Sunny 2/14, sel-4 case 5 is Pakapaka
  (`liber214_report.md`; audit §2). Decision (b) — encode Liber-T ←
  Pakapaka as AP logic — was **applied 2026-11-09** (locations.json id 165
  required_words=["Pakapaka"], commit 49dc2fd5).
- **HYPOTHESIS (High): Pakapaka is a hard prerequisite for Liber-T.**
  The Liber-T menu case 5 is Pakapaka. Falsifier: a live Liber-T lesson
  firing in 2/14 with FLAG139 (Pakapaka learn flag) == 0.
- **HYPOTHESIS (Medium): Pakapaka itself is ungated apart from its own
  learn flag and the flag350/flag16 branches.** Lookie is a starter, so the
  menu item is always offered; the only gates are FLAG139==0, flag350==0,
  flag16==0. Falsifier: a live Pakapaka lesson failing to fire with all
  three gates satisfied.

---

## 5. Ta-Dah → Clingie / Wake-Q

- **Traced facts.** Ta-Dah lesson: Sandy 4/1, fragment 0x0808580a
  (`tadah_flag173_2026-11-06.md`). Clingie gates: Ta-Dah learned +
  FLAG201. Wake-Q gates: Ta-Dah learned + FLAG173 (audit §2). Ta-Dah is a
  couple-6 (Sea Captain) requirement. **Ta-Dah is MISSABLE**: the window is
  VAR130∈{5,6}; in the main lineage VAR130=10 (past the window) because
  couple 9 was done first (MEMORY.md).
- **HYPOTHESIS (High): Ta-Dah is a hard prerequisite for Clingie and for
  Wake-Q.** Each gates on Ta-Dah learned plus a second flag. Falsifier: a
  live Clingie lesson firing with FLAG120 (Ta-Dah learn flag) == 0, or a
  live Wake-Q lesson firing with FLAG120==0.
- **HYPOTHESIS (High): Ta-Dah is missable, and missing it blocks Clingie,
  Wake-Q, and couple 6.** The VAR130 window {5,6} closes once couple 9
  advances VAR130 past it. This is already observed live (VAR130=10 in the
  main lineage). Falsifier: a live Ta-Dah lesson firing with VAR130 outside
  {5,6}.
- **HYPOTHESIS (Medium): FLAG201 (Clingie) and FLAG173 (Wake-Q) are
  independent second gates, not Ta-Dah side effects.** FLAG173 is the
  marble/Bog flag (set in the 6/6 Bog chain); FLAG201's writer was not
  censused. If either flag is missable or order-dependent, the corresponding
  downstream word is blocked even with Ta-Dah known. Falsifier: a live
  Clingie lesson firing with FLAG201==0, or a Wake-Q lesson firing with
  FLAG173==0.

---

## 6. Thump-P → Go-P

- **Traced facts.** Thump-P lesson: Boo 5/4, fragment 0x0809ce2c
  (`boo_static_2026-11-05.md` §4). Go-P menu item 5 is Thump-P; offered
  only while VAR159!=4 (before the couple-11 award) (audit §2). Go-P is a
  couple-10 requirement.
- **HYPOTHESIS (High): Thump-P is a hard prerequisite for Go-P.**
  The Go-P menu item 5 is Thump-P. Falsifier: a live Go-P lesson firing
  with FLAG141 (Thump-P learn flag) == 0.
- **HYPOTHESIS (Medium): Go-P is missable — it must be learned before the
  couple-11 award (VAR159==4).** The menu item is offered only while
  VAR159!=4. Falsifier: a live Go-P lesson firing with VAR159==4.

---

## 7. Scrub-E → couple 7 award

- **Traced facts.** Scrub-E lesson: Fun Land 3/2, fragment 0x080712ef
  (`funland_static_2026-11-05.md` §4). Scrub-E is a couple-7 requirement
  (couples.json required_words). Couple 7's persistent flag is FLAG388
  (set @0x0808180b in Fun Land 3/17, gated VAR144==5; `couple_flags_census_2026-11-08.md`).
  FLAG388 is also the natural source of area flag 68 (Boo Manor unlock).
  The couple-7 award itself is **not yet verified live** — it needs the
  sel-10 ACTION menu + VAR144==5 quest chain + Scrub-E (open live item).
- **HYPOTHESIS (High): Scrub-E is a hard prerequisite for the couple-7
  award.** couples.json lists it, and the award is in the same Fun Land
  quest chain (VAR144==5). Falsifier: a live couple-7 award (FLAG388 set)
  with FLAG81 (Scrub-E learn flag) == 0.
- **HYPOTHESIS (Medium): the couple-7 award requires the VAR144==5 quest
  chain to be complete, and entering 3/17 early (var144=6) closes the
  Chukchuk window.** The Fun Land route notes that 3/17 sets var144=6 with
  the couple-7 award, and Chukchuk (Love Shot) requires var144<6 — so the
  order matters: Chukchuk before couple 7. Falsifier: a live Chukchuk
  lesson firing with var144>=6.

---

## 8. Jamout → couple 12 award

- **Traced facts.** Jamout lesson: Sandy 4/1, fragment 0x08085862
  (`sandy_bay_report.md` §3, couple-9 award handler region). Jamout is a
  couple-12 requirement + location-required (Moonlight/Coffin Acorn).
  Couple 12 (Strong Couple) has no persistent flag — transient
  selector+loves only (`couple_flags_census_2026-11-08.md`). The couple-12
  award is NPC-conditional (VAR158==4 + Jamout → VAR79=14) per the Boo
  static pass; not verified live.
- **HYPOTHESIS (High): Jamout is a hard prerequisite for the couple-12
  award.** couples.json lists it, and the static trace has Jamout in the
  award gate (VAR158==4 + Jamout). Falsifier: a live couple-12 award
  (VAR79=14) with FLAG146 (Jamout learn flag) == 0.
- **HYPOTHESIS (Medium): the couple-12 award additionally requires
  VAR158==4 (a stage var whose writers were not censused).** If VAR158
  cannot reach 4 in a given playthrough order, the award is blocked even
  with Jamout known. Falsifier: a live couple-12 award firing with
  VAR158!=4.

---

## 9. The Mega-Q chain (var37 / var38)

- **Traced facts.** Mega-Q lesson: Sunny 2/17, fragment 0x08068478,
  SETVAR var118=14 at 0x08068489 (audit §3.10). Trigger: 2/17 entry
  cutscene, entered at var37==5 (0x08067e20 → BR var37==5 → 0x08068387 →
  SWITCH n=3 → target[0] → BRFLAG flag12 → SWITCH n=1 → 0x080683da:
  SETVAR var37=3 → CALL 0x080690fd → … → 0x08068bea: SETVAR var38=1 → …
  → 0x08068c5a: SETVAR var118=68 (Mega-Q lesson — note: the audit's
  fragment address for the lesson is 0x08068478/var118=14, while the
  census's var118=68 at 0x08068c5a is the Bestest lesson; see the note
  below) → SETVAR var41=4. var37 is the Sunny Peak quest-stage var
  (values 1–6; 5 = Mega-Q window; 6 = a later stage; 4 = a common
  intermediate) (census var37). var38 is the Offdoff chain var (see §1.2).
  The flag12 question is resolved in §11 below.
- **Note on the var118 values.** The audit (§3.10) gives the Mega-Q lesson
  as SETVAR var118=14 at 0x08068489; the census's Mega-Q chain walk gives
  SETVAR var118=68 at 0x08068c5a, which is the **Bestest** lesson (word 68,
  audit §3.9, fragment 0x08068c49). The two are in the same 2.17 chain: the
  Mega-Q entry chain (var37==5) runs through to the Bestest lesson as
  well, or the census's walk conflated the two fragments. Either way, the
  chain sets var38=1 and advances var37 5→3. This discrepancy is recorded
  here, not resolved — it does not affect the var38=1 signal.
- **HYPOTHESIS (High): var37==5 on 2/17 entry is a hard gate for the
  Mega-Q chain.** The entry branches on var37 (==6 → 0x080681b7; ==5 →
  0x08068387). Falsifier: the Mega-Q chain firing on 2/17 entry with
  var37!=5.
- **HYPOTHESIS (High): the Mega-Q chain is the sole source of var38==1,
  and var38==1 is required for the Offdoff chain.** The census found
  exactly one var38=1 writer (0x08068bea, in the Mega-Q chain). Falsifier:
  a live var38==1 with the Mega-Q chain never having run, or an Offdoff
  lesson firing with var38 never having been 1.
- **HYPOTHESIS (Medium): var37==5 is a one-shot window — once the chain
  runs it sets var37=3, so re-entering 2/17 does not re-run it.** The
  chain sets var37=3 at 0x080683da, and the entry branch requires ==5.
  Falsifier: the Mega-Q chain firing twice, or var37 returning to 5 after
  the chain.
- **HYPOTHESIS (Low): var37==6 (the other entry branch, → 0x080681b7) is
  a later stage of the same quest, and var37==4 is a "before the window"
  state.** The exact per-value meanings (1, 2, 6) are not pinned (census).
  Falsifier: a live var37 value whose room/behaviour contradicts the
  assigned meaning.

---

## 10. Other hypothesised gating

### 10.1 Gossip-P window (2/2 entry, var126==4)

- **Traced facts.** Gossip-P lesson: Sunny 2/2, fragment 0x08058ed4, fires
  on 2/2 entry when FLAG235==0 (Oxnard not yet awarded) AND var126==4
  (audit §3.4). var126=4 is written at 0x0805d6f5 (in 2/6-area code).
- **HYPOTHESIS (Medium): Gossip-P is missable — it must be learned on a
  2/2 entry with var126==4 and before the Oxnard reunion (FLAG235==0).**
  Entry-triggered lessons fire once on room entry; if the player enters 2/2
  with var126!=4 or after FLAG235 is set, the window is missed unless
  re-entry with the right state is possible. Falsifier: a live Gossip-P
  lesson firing with var126!=4 or FLAG235==1.

### 10.2 Hamboree one-shot (2/5 entry, var111==2)

- **Traced facts.** Hamboree lesson: Sunny 2/5, fragment 0x0805c436, fires
  on 2/5 entry at var111==2; the cutscene sets var111=3 after (audit
  §3.13). var111 is a clean one-shot quest-stage var: 0 → 1 → 2 →
  Hamboree fires → 3 → 4 (census var111).
- **HYPOTHESIS (High): Hamboree is a one-shot entry window — if var111 is
  already 3 (or never 2) when the player first enters 2/5, the lesson is
  missed.** The census confirms the one-shot sequence. Falsifier: a live
  Hamboree lesson firing with var111!=2 on entry.

### 10.3 Rubrub entry (2/23, var40==24)

- **Traced facts.** Rubrub lesson: Sunny 2/23, fragment 0x0805d7e8 (audit
  §3.16), entry-triggered (var40==24 + flag conditions). var40 is the room
  number on entry (census var40).
- **HYPOTHESIS (Medium): Rubrub fires only when entering 2/23 from 2/24
  (var40==24), so it is order-dependent.** Falsifier: a live Rubrub lesson
  firing on a 2/23 entry with var40!=24.

### 10.4 Hamtast / var125 (2/14)

- **Traced facts.** Hamtast lesson: Sunny 2/14, fragment 0x08066a89,
  SETVAR var118=67 at 0x08066a9f. In vanilla the lesson is in the var125==7
  branch, but the menu that reaches it requires var125==2 — mutually
  exclusive, so Hamtast is **unlearnable in the shipped ROM** (flag165
  census). The 2026-11-09 ROM fix (`HAMTAST_LESSON_PATCH` in Rom.py,
  full_shuffle only) changes the lesson branch at 0x080669ce from BR
  var125==7 to BR var125==2, so the first Hamha pick at var125==2 teaches
  Hamtast and sets var125=8. The 2.14 entry cutscene gating is resolved in
  §10 below.
- **HYPOTHESIS (High, conditional on the ROM fix): with the patch, Hamtast
  is learned on the first Hamha pick at the 2.14 SEL-7 NPC with var125==2,
  and the var125=8 set makes it one-shot.** The lesson branch first checks
  FLAG137 (skip if already learned), so the fix is idempotent in-game.
  Falsifier: a patched-ROM live test in which the first Hamha pick at
  var125==2 does not teach Hamtast.
- **HYPOTHESIS (Medium, vanilla): Hamtast is unlearnable in the shipped
  ROM, and the only falsifier is a live observation of FLAG137 set.**
  (Already recorded in the flag165 census; the ROM fix supersedes it for
  full_shuffle.)

### 10.5 Blushie / VAR419 (2/11)

- **Traced facts.** Blushie lesson: Sunny 2/11, fragment 0x08062a46, SEL=6
  → 6-item menu [1,2,3,4,13,0] → item 5 (Stickie) → SEL=VAR419 → SWITCH
  n=3 → target[0] (VAR419==1) → lesson (audit §3.7). The census corrected
  this: the lesson fires at **VAR419 ∈ {0,1}**; VAR419==1 has NO writer, so
  Blushie is reachable in normal play with VAR419==0. **Hazard:** returning
  to 2/11 after Sandy/Boo can leave VAR419 at 5/10/15/20; picking Stickie
  then reads past the n=3 SWITCH table (likely crash). Blushie live
  verification is blocked by 2/11 travel (see the 2/11 blocked note,
  2026-11-09).
- **HYPOTHESIS (High): Blushie requires VAR419∈{0,1} and Stickie learned,
  and is safe only when VAR419∈{0,1}.** Falsifier: a live Blushie lesson
  firing with VAR419∉{0,1}, or a live Stickie pick in 2/11 with VAR419=5
  that does not crash.

### 10.6 Chukchuk / Hamteam — Love Shot (defeat_spat)

- **Traced facts.** Chukchuk lesson: Fun Land 3/1, HARD gate var144<6.
  Hamteam lesson: Fun Land 3/12, gates var167<5, var168∈{0,1}, FLAG142=1
  (Gasp-P). Clubhouse 1/2 Boss: X on ent 19 tile (17,7) with VAR209==1 AND
  FLAG202==0 → 6-item menu → Chukchuk → FLAG441=1 → X again → 8-item menu
  → Hamteam → FLAG202=1 (`chukchuk_hamteam_lessons_2026-11-07.md`).
  Decision (c) — encode Boss/Hamlift (Chukchuk + Hamteam) as a defeat_spat
  requirement — was **applied 2026-11-09** (Rules.py, commit 49dc2fd5).
- **HYPOTHESIS (High): Chukchuk and Hamteam are both hard requirements for
  defeat_spat, and both windows close.** Chukchuk closes at var144=6
  (the couple-7 award sets var144=6); Hamteam closes at var167>=5 or
  var168>=2. Falsifier: a live defeat_spat (VAR209=3) with FLAG98
  (Chukchuk) == 0 or FLAG85 (Hamteam) == 0.

### 10.7 Nopookie → Wild Woods unlock (FLAG389)

- **Traced facts.** Nopookie gates the Wild Woods unlock (FLAG389) via the
  5/30 8-item menu item 7 (audit §2). FLAG389's sole writer is @0x080ad75d
  (5.30 menu branch) (`couple_flags_census_2026-11-08.md`).
- **HYPOTHESIS (Medium): Nopookie is a hard prerequisite for the Wild
  Woods unlock.** Falsifier: a live FLAG389 set with Nopookie's learn flag
  == 0.

### 10.8 Hamigos (Arnie reunion tail)

- **Traced facts.** Hamigos lesson: Sunny 2/10, fragment 0x080623c5, SEL=4
  cutscene tail (the Arnie reunion), sets var19=1 just before the lesson
  (audit §3.6). Hamigos is a couple-3 requirement.
- **HYPOTHESIS (High): Hamigos is granted only as the tail of the Arnie
  reunion cutscene, so it requires the reunion to have happened.** This is
  already consistent with the live record (the Arnie reunion tail grants
  Hamigos). Falsifier: a live Hamigos lesson firing outside the 2/10 SEL=4
  reunion cutscene.

### 10.9 Bestest (2/17, SEL=8)

- **Traced facts.** Bestest lesson: Sunny 2/17, fragment 0x08068c49, SEL=8
  → 4-item menu → item 1 (Hamha) → lesson (audit §3.9). Gates: FLAG138==0,
  flag266==0. FLAG131 (Putput learned) is a **dialogue branch, not a hard
  gate** (if Putput is learned the chain jumps ahead and still reaches the
  lesson). Bestest is a couple-2 (Arnie) requirement.
- **HYPOTHESIS (Medium): Bestest is ungated apart from its own learn flag
  and flag266==0.** The Putput branch is explicitly not a gate. Falsifier:
  a live Bestest lesson failing to fire with FLAG138==0 and flag266==0.

---

## 11. Loose end (a) — 2.14 entry cutscene gating: VERDICT

**Verdict: the 2.14 entry cutscene (fragment 0x08066781) is NOT
first-entry-only. It re-runs whenever SEL=9 is triggered, and whenever
SEL=6 or SEL=10 is triggered while entity 16's animation is not
0x086920c0. There is no var125-based or flag-based gate preventing a
re-run.**

### Traced call chain

The cutscene fragment 0x08066781 has exactly **one caller**: CALL at
0x08066028. That CALL is the tail of a shared entry-setup block at
0x08065fec–0x0806602d (CALL 0x08057240, CALL 0x0805727e, SETVAR var56=1,
var12=0, SETWORDVAR var55=32, var228=10, var232=3, var231=3, NATIVEs, CALL
0x08066781, JUMP back to the main loop at 0x08065c6a). The setup block has
no conditional branch in it — it is straight-line code.

The setup block is reached from three SEL handlers in the 2.14 main-loop
SWITCH (n=10 at 0x08065c99; SWITCH indexes table[SEL−1]):

| Path | How it reaches the setup block | Gate on the cutscene? |
|---|---|---|
| **SEL=9** (target[8] = 0x08065e23) | NATIVE → CALLs → CALL 0x08066702 → JUMP 0x08065fec | **None.** The SEL=9 handler has no conditional branch before the JUMP; it always runs the cutscene. |
| **SEL=6** (target[5] = 0x08065fce) | op 0x3c (entity 16 anim == 0x086920c0 → branch to 0x08066032, skip) → else fall through → JUMP 0x08065fec | **Entity-16 animation gate.** Runs the cutscene only if entity 16's animation is NOT 0x086920c0. |
| **SEL=10** (target[9] = 0x08065fdd) | op 0x3c (same animation check → branch to 0x08066066, skip) → else fall through → JUMP 0x08065fec | **Entity-16 animation gate** (same). |

Op 0x3c is "branch if entity N's current animation pointer matches"
(kb/event_scripts.md): `3c <entity u8> <anim ptr u32> <target u32>`. At
0x08065fce and 0x08065fdd it is `3c 10 c0 20 69 08 <target>` — entity 16,
animation pointer 0x086920c0.

### What sets the animation (and what does not)

Op 0x10 is "set entity animation" (u8 entity, ptr animation script). Exactly
two walker-reached sites set entity 16's animation to 0x086920c0:

- 0x080666ec (in subroutine 0x080666e7, ends with RETURN at 0x08066701) —
  **no CALL site found** (dead/unreached by the walker).
- 0x0806676b (in subroutine 0x08066702, ends with RETURN at 0x08066780) —
  called from exactly one place: **CALL at 0x08065e3b, inside the SEL=9
  handler**.

Crucially, **neither the cutscene fragment (0x08066781) nor its var125=2
tail (0x08066980) calls either subroutine.** The cutscene's CALLs are to
0x084a9ff2, 0x080d0138, 0x08066ecd, 0x084ac149, 0x084b46d9, 0x084aadf7,
0x080d01c4, 0x084aae46, 0x084b1c32, 0x084acb3c (fragment) and 0x084aca30,
0x084ad16f, 0x084a9fcc, 0x084b3fe5 (tail) — none of which is 0x080666e7 or
0x08066702. So **the cutscene does not set the animation itself**.

### What the cutscene does to var125

- Fragment 0x08066781: SETVAR var18=19, SETVAR var416=3, **SETVAR var125=1**
  (0x08066798), CALL 0x084a9ff2, SETVAR var230=2, CALLs, SETVAR var416=4,
  SETVAR var230=0.
- Tail 0x08066980 (reached by fall-through from 0x0806697b): … CALL
  0x084a9fcc, **SETVAR var125=2** (0x080669a2), **RELOAD 20** (0x080669a6,
  op 0x0d). So a full cutscene run sets var125 0→1→2 and reloads the room.

### Consequence

- If the player triggers SEL=6 or SEL=10 in 2.14 **before ever triggering
  SEL=9**, the cutscene runs (entity 16's animation is not 0x086920c0),
  and re-triggering SEL=6/SEL=10 re-runs it, resetting var125 to 1 then 2.
- Once SEL=9 has run, entity 16's animation is 0x086920c0, so SEL=6/SEL=10
  skip the cutscene (branch to 0x08066032/0x08066066, which return to the
  main loop).
- **But SEL=9 itself always re-runs the cutscene** — there is no gate on
  the SEL=9 path. So even after SEL=9 has run, a further SEL=9 trigger
  resets var125 to 1 then 2.
- Therefore, **if a player with var125=7 re-enters 2.14 and triggers SEL=9
  (or SEL=6/SEL=10 before SEL=9), the cutscene re-runs and wipes
  var125=7 back to 2.** In vanilla this would make Hamtast unlearnable
  again (var125=7 is only set in 2.8, so the player would have to return
  to 2.8). With the Hamtast ROM fix (lesson fires at var125==2), the
  reset **re-arms** the lesson instead — the fix makes the re-run harmless.
- **Impact: low**, as flagged in the task — the ROM fix neutralises the
  hazard. The verdict is recorded here for correctness. The remaining
  live question (which SEL the player naturally triggers first in 2.14,
  and whether SEL=9 is repeatable in practice) is a runtime ordering
  question, not a static one.

---

## 12. Loose end (b) — Mega-Q chain's BRFLAG flag12: VERDICT

**Verdict: FLAG12 is a live-input spin-wait on the Up button, not a
persistent gate and not a lesson gate. It is a red herring as a gate — the
Mega-Q chain cannot proceed until the player holds Up, but that is a
transient input condition, not a state requirement. In normal play it is
transparent.**

### Traced code

The Mega-Q entry chain (2.17, entered at var37==5):

```
0x08067e20  (2/17 entry)
  BR var37==6 -> 0x080681b7
  BR var37==5 -> 0x08068387          (0x08067e34: op 0x30, var37==5)
0x08068387  NATIVE 0x08019371
0x0806838c  NATIVE 0x08019479
0x08068391  NATIVE 0x080194f1
0x08068396  SWITCH n=3 -> [0x080683aa, 0x0806854f, 0x08068665]
0x080683a4  op 0x05
0x080683a5  JUMP 0x08068387            (fall-through / re-entry loop)
0x080683aa  NATIVE 0x08049859          (input poll — see below)
0x080683af  BRFLAG flag12 sense=1 -> 0x080683bd
             bytes: 33 01 0c 00 bd 83 06 08
0x080683b7  op 0x05
0x080683b8  JUMP 0x08068387            (loop back to chain start)
0x080683bd  op 0x44
0x080683c5  NATIVE 0x08019571 (9 bytes incl. extra operand ec 00 78 00)
0x080683ce  SWITCH n=1 -> [0x080683da]
0x080683d4  op 0x05
0x080683d5  JUMP 0x080683c5
0x080683da  SETVAR var37=3
0x080683de  CALL 0x080690fd
  ... -> 0x08068bea: SETVAR var38=1 -> ... -> Mega-Q lesson
```

BRFLAG is op 0x33 (8 bytes: `33 <sense u8> <id u16 LE> <target u32 LE>`);
sense=1 branches when the flag is 1. At 0x080683af the instruction is
`33 01 0c 00 bd 83 06 08` — **BRFLAG flag12 sense=1 → 0x080683bd**. The
walker's edge list confirms both successors: 0x080683af → 0x080683bd
(branch) and 0x080683af → 0x080683b7 (fall-through).

### What each branch does

- **FLAG12==1 (Up held):** jump to 0x080683bd → op 0x44 → NATIVE →
  SWITCH n=1 → 0x080683da (SETVAR var37=3) → the chain proceeds to the
  Mega-Q lesson and sets var38=1.
- **FLAG12==0 (Up NOT held):** fall through to 0x080683b7 → JUMP
  0x08068387 — back to the start of the chain. It re-runs the three
  NATIVEs, the SWITCH, the input poll (NATIVE 0x08049859), and the BRFLAG
  check. This is a **spin-wait loop**: it polls the live Up button until
  it is held, then proceeds.

The NATIVE at 0x080683aa calls 0x08049859, immediately before the BRFLAG.
FLAG10–13 are live per-frame button flags (10=Right, 11=Left, 12=Up,
13=Down), recomputed by native 0x080498f5 (MEMORY.md). The NATIVE
0x08049859 in this chain is the input poll that refreshes those live flags
before the check — consistent with a wait-for-input pattern.

### Why it is not a gate

- It reads a **live, per-frame** button flag, not a persistent flag. No
  saved state is consulted. It cannot block the lesson in the way a
  var/flag gate can — it only delays it until the player presses Up.
- The only other BRFLAG flag12 sites in the ROM (32 walker-reached sites,
  all sense=1) follow the same pattern: a brief branch to a nearby target
  (typically +0x15 to +0x25 bytes ahead), i.e. the same "wait for Up /
  check Up" idiom used across room entries and cutscenes. FLAG12 is a
  generic live-input check, not a Mega-Q-specific gate.
- In normal play the player holds Up to walk into 2/17, so the check
  passes on the first iteration and the chain proceeds. The only scenario
  in which it matters is **injection/savestate testing**: if you load into
  2/17 with var37==5 without holding Up, the chain spins at 0x08068387
  until Up is pressed. If you are testing the Mega-Q lesson by injection,
  hold Up (or press it) when the entry chain runs.

### Practical note for live verification

When live-testing the Mega-Q lesson (var37==5, enter 2/17), **hold Up
during the entry**. If the lesson does not fire, check first that Up was
held — a spin at 0x08068387 with no progress is the signature of this
wait, not a missing gate.

---

## 13. Summary table of hypotheses

| # | Hypothesis | Confidence | Falsifier (live observation) |
|---|---|---|---|
| 1.1 | Heyhoo → Tuggie (hard) | High | Tuggie lesson with FLAG118==0 |
| 1.1 | Tuggie → Snorklie (hard) | High | Snorklie lesson with FLAG114==0 |
| 1.1 | Chain strictly ordered; Snorklie needs couple-5 reunion | Medium | Snorklie outside the 4/12 reunion |
| 1.1 | var146 is the Tuggie stage var (needs =2) | Medium | var146 not advancing 1→2 in 4/13 |
| 1.2 | Heyhoo → Offdoff (hard) | High | Offdoff lesson with FLAG118==0 |
| 1.2 | Offdoff needs Mega-Q chain (var38==2) | High | Offdoff lesson with var38!=2 |
| 1.2 | 2.11 var38==1 cutscene fires on entry | Medium | Enter 2.11 with var38==1, no cutscene |
| 1.3 | Heyhoo → 2/20 Liber-T routine | Medium | 2/20 routine firing with FLAG118==0 |
| 1.4 | Heyhoo → FLAG422 (hard) | High | FLAG422 set with FLAG118==0 |
| 2 | Gasp-P → Hamteam (hard) | High | Hamteam lesson with FLAG142==0 |
| 2 | Hamteam → Goodgo → Blash-T (hard) | High | Goodgo/Blash-T without predecessor |
| 2 | Hamteam window closes (var167/var168) | Medium | Hamteam lesson with var167>=5 or var168>=2 |
| 3 | Bluhoo → Oopsie (hard) | High | Oopsie lesson with FLAG115==0 |
| 3 | Bluhoo ungated apart from FLAG115/FLAG237 | Medium | Bluhoo failing with both gates satisfied |
| 4 | Pakapaka → Liber-T (hard) | High | Liber-T lesson with FLAG139==0 |
| 4 | Pakapaka ungated apart from FLAG139/flag350/flag16 | Medium | Pakapaka failing with all gates satisfied |
| 5 | Ta-Dah → Clingie / Wake-Q (hard) | High | Clingie/Wake-Q lesson with FLAG120==0 |
| 5 | Ta-Dah missable (VAR130 window) | High | Ta-Dah lesson with VAR130∉{5,6} |
| 5 | FLAG201/FLAG173 are independent second gates | Medium | Clingie with FLAG201==0 / Wake-Q with FLAG173==0 |
| 6 | Thump-P → Go-P (hard) | High | Go-P lesson with FLAG141==0 |
| 6 | Go-P missable before couple-11 (VAR159==4) | Medium | Go-P lesson with VAR159==4 |
| 7 | Scrub-E → couple 7 (hard) | High | Couple-7 award (FLAG388) with FLAG81==0 |
| 7 | Couple-7 order matters (Chukchuk before var144=6) | Medium | Chukchuk lesson with var144>=6 |
| 8 | Jamout → couple 12 (hard) | High | Couple-12 award (VAR79=14) with FLAG146==0 |
| 8 | Couple-12 needs VAR158==4 | Medium | Couple-12 award with VAR158!=4 |
| 9 | Mega-Q needs var37==5 on 2/17 entry | High | Mega-Q chain firing with var37!=5 |
| 9 | Mega-Q chain is sole source of var38==1 | High | var38==1 without the Mega-Q chain |
| 9 | Mega-Q is one-shot (var37 5→3) | Medium | Mega-Q chain firing twice |
| 9 | var37==6 later stage; ==4 "before window" | Low | Live var37 behaviour contradicting |
| 10.1 | Gossip-P missable (var126==4 + FLAG235==0) | Medium | Gossip-P lesson with var126!=4 or FLAG235==1 |
| 10.2 | Hamboree one-shot (var111==2) | High | Hamboree lesson with var111!=2 |
| 10.3 | Rubrub needs var40==24 (enter from 2/24) | Medium | Rubrub lesson with var40!=24 |
| 10.4 | Hamtast learned at var125==2 with the ROM fix | High | Patched-ROM Hamha pick at var125==2 not teaching Hamtast |
| 10.5 | Blushie needs VAR419∈{0,1} + Stickie | High | Blushie lesson with VAR419∉{0,1} |
| 10.6 | Chukchuk + Hamteam both required for defeat_spat; both windows close | High | VAR209=3 with FLAG98==0 or FLAG85==0 |
| 10.7 | Nopookie → Wild Woods unlock (FLAG389) | Medium | FLAG389 set with Nopookie learn flag == 0 |
| 10.8 | Hamigos only as Arnie reunion tail | High | Hamigos lesson outside the 2/10 SEL=4 cutscene |
| 10.9 | Bestest ungated apart from FLAG138/flag266 | Medium | Bestest failing with both gates satisfied |

## 14. Probes used (kept in ~/workspace/hamtaro/)

- `lg_a.py` — Mega-Q chain: decoded the BRFLAG flag12 at 0x080683af
  (sense=1 → 0x080683bd), the SWITCH n=3 at 0x08068396, and the loop-back
  JUMP at 0x080683b8 → 0x08068387; censused all 32 walker-reached BRFLAG
  flag12 sites.
- `lg_b.py` — Mega-Q follow-up: walker commands in 0x080683bd..0x080683da
  (op 0x44, NATIVE 0x08019571 with 4 extra operand bytes `ec 00 78 00`,
  SWITCH n=1 → 0x080683da SETVAR var37=3); confirmed the walker edges
  0x080683af → {0x080683bd, 0x080683b7} and 0x080683b8 → 0x08068387.
- `lg_c.py` — 2.14 cutscene: single caller of 0x08066781 (CALL at
  0x08066028); the setup block 0x08065fec–0x0806602d; fragment 0x08066781
  sets var125=1 (0x08066798).
- `lg_d.py` — 2.14 entry flow 0x08065c60..0x08066030; var125=2 site
  0x080669a2 (SETVAR var125=2, then RELOAD 20 at 0x080669a6).
- `lg_e.py` — path to 0x0806601a; var125=2 tail 0x08066980 (fall-through
  from 0x0806697b).
- `lg_f.py` — walker commands 0x08065f87..0x08066030 (SEL=7 handler,
  BR var125==2 → 0x08065f9e, 4-item menu, SWITCH n=4); the setup block
  reached from SEL=6 (0x08065fce) and SEL=10 (0x08065fdd) via op 0x3c.
- `lg_g.py` — raw references to animation pointer 0x086920c0 (7 sites);
  the two op 0x3c sites (0x08065fce, 0x08065fdd, entity 16); the skip
  targets 0x08066032/0x08066066.
- `lg_h.py` — op 0x10 ("set entity animation") sites setting entity 16's
  animation to 0x086920c0 (0x080666ec, 0x0806676b), both in subroutines
  ending with RETURN.
- `lg_i.py` — CALL sites: 0x08066702 called only from 0x08065e3b (SEL=9
  handler); 0x080666e7 has no CALL site; the cutscene fragment and its
  tail do NOT call either subroutine.
- `lg_j.py` — confirmed 0x08065e3b is in the SEL=9 handler (SWITCH
  target[8] = 0x08065e23) and that the SEL=9 handler JUMPs to 0x08065fec
  (the setup block) at 0x08065e40.

## 15. Open items this document does NOT close

- The Mega-Q/Bestest var118 discrepancy (§9 note): audit §3.10 gives the
  Mega-Q lesson as var118=14 at 0x08068489, while the census's chain walk
  gives var118=68 at 0x08068c5a (Bestest). Needs one more walk to pin which
  fragment the var37==5 chain actually ends in. Does not affect the
  var38=1 signal or any hypothesis above.
- Live verification of every hypothesis in §13 (the falsifiers are listed
  per row; the highest-value live checks are Heyhoo→Offdoff, the Mega-Q
  chain, and the Hamtast fix).
- The 2.14 SEL=9 repeatability question (§11): whether the player can
  trigger SEL=9 again after the first cutscene run, and which SEL the
  player naturally triggers first in 2.14. Live-only.
- The 2/2 blob-2 values at (11,21)/(12,21) and the FLAG201 writer
  (audit §d items 7–8) — untouched here.
