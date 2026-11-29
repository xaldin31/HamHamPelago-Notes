# Overworld backlog trace — 25 non-rock removed locations

Date: 2026-11-08. Method: hamtools (`events.walk`, selective make-func only;
never full auto-analysis or Gradle) + Ghidra-free ROM reads. Base ROM MD5
`42cca53c94c0bb8e5146631945bf0cd9` (local testing only, never shared). No
emulator, ROM, repo, or savestate was touched. Report only — no
`locations.json` entries were edited.

## Question

Of the 36 locations removed from the runtime pool (see
`HamHamPelago/Archipelago/worlds/hamham_heartbreak/docs/backlog-overworld-tracing.md`),
the 11 rock piles are already resolved as unflaggable (AddRock sets no
per-site flag). This pass traces the remaining **25 non-rock** locations and
asks, for each: does it have a **sole-write, never-cleared op-0x46 flag**
that would let it be re-added to the check pool, on the model of the
15-flag batch (2026-11-06)?

## Verdicts

- **RE-ADDABLE** — a flag with exactly one op-0x46 `=1` writer in the whole
  ROM and no `=0` clear anywhere.
- **UNFLAGGABLE** — no per-location flag (grant is native-side, shared-flag,
  cleared elsewhere, random/repeatable with no marker, or no grant at all).
- **NEEDS-LIVE** — a candidate sole-write flag exists but the trace is
  ambiguous; live play must resolve it before adoption.

## Summary

| Verdict | Count |
|---|---|
| RE-ADDABLE | **0** |
| UNFLAGGABLE | **24** |
| NEEDS-LIVE | **1** |
| INCOMPLETE | 0 |

The pool stays at **149 checks** (86 words + 12 couples + 51 flagged
overworld). The single NEEDS-LIVE candidate is Seedric's Acorn Trade
(FLAG239); confirming it live would make 150.

Four region-group traces were fanned out in parallel and are consolidated
below: Clubhouse+Sunny (7), Sandy+Hula (5), Fun Land+Boo (9), Wild
Woods+Spat (4). Every grant site and flag census below was re-derived
fresh from the ROM this session; prior reports
(`clubhouse_sunny_backlog_2026-11-05.md` = g9, `funland_static_2026-11-05.md`,
`boo_static_2026-11-05.md`, `sandy_bay_verdict_table_2026-11-06.md`,
`hula_spat_static_2026-11-05.md`) were used as pointers only, and
re-verification found material corrections to three of them (listed in
§"Corrections to prior reports").

## Global findings (apply to all 25)

- **Shared grant routines set NO flag.** Full DFS of the acorn routine
  (`CALL 0x084ab171` and entries `0x084ab08c`/`0x084ab0b2`/`0x084ab0d8`) and
  the seed routines (`CALL 0x084aaf99` + entries `0x084aaf77`/`0x084aaf94`,
  branch `0x084aafab`) found **zero op-0x46 writes in any of them**. A
  location whose grant is just "call the shared seed/acorn helper" has no
  flag unless the *caller* writes one — and in 24 of 25 cases it does not.
- **Menu-position mapping verified independently:** in a `[1,2,3,4]` word
  menu, SWITCH `target[0]`=Hamha, `[1]`=Hif-hif, `[2]`=Tack-Q,
  `[3]`=Digdig (proven by display-CALL identity and by the live-verified
  7/1 SEL=4 menu). Several `locations.json` required-word entries are
  wrong against this mapping — see §"Data corrections".
- **No use of flags 263/264/265 or 296** anywhere in this trace.
- **Flag byte/mask convention:** byte = `0x03002170 + (flag>>3)`,
  mask = `1<<(flag&7)`.

---

## Clubhouse (2)

### 1. Clubhouse – Tutorial Sunflower Seeds | id 256 | ap 0x88430100 | event

- **Granting fragment:** new-game intro `0x080daf02` only. MENU `[1,3,2]` @
  `0x080daf0a` → SWITCH → Digdig branch `0x080daf40`: `SETWORDVAR var6=10` @
  `0x080daf48`, TEXT `0x084a42a7`, **AddSeeds @ `0x080daf5d`**.
- **Flag:** none found. No op-0x46 anywhere in the fragment.
- **Census / reachability:** whole-ROM referrer search into `0x080daf02`
  returns **0 script referrers** (no CALL/JMP/BR/SWITCH reaches it —
  entered from ARM/title code). Whole-ROM AddSeeds census: only 8 sites
  (`0x080548f5`, `0x08088c04`, `0x08098a27`, `0x080daf5d`, shared helper
  `0x084aafd4`/`0x084aafe4`, `0x084ab017`/`0x084ab027`); BFS from the 1/6
  entry reaches **no** AddSeeds at all (only RemoveSeeds `0x08055fff` /
  `0x080561df`, the shop prices).
- **Verdict: UNFLAGGABLE** — no script-traced Clubhouse mechanism grants
  the tutorial seeds.

### 2. Clubhouse – Accessory Shop: Pooie Earrings | id 264 | ap 0x88430108 | shop

- **Granting fragment:** 1/6 shop, purchase subroutine `0x08055f41`: recipe
  check NATIVE `0x08014dfc` @ `0x08055f89` → `BR VAR104==1` → RemoveSeeds @
  `0x08055fff` → **craft NATIVE `0x08014fb8` @ `0x08056004`** → TEXT
  `0x0847117a` ("Voila!"). **No op-0x46 in the subroutine.**
- **Flag:** none found for the purchase. Nearest flags: **FLAG257** (byte
  `0x03002190`, mask `0x02`) — sole op-0x46 write `=1` @ `0x08055eca`,
  never cleared — but it is set in the shop-intro fragment `0x08055e8e`,
  *before any purchase can happen*; it is a first-visit flag, not a
  purchase flag. **FLAG673** is set @ `0x08056168` and *cleared* @
  `0x08055f71` inside the purchase flow — multi-use, unusable. BFS from
  the 1/6 entry (1592 cmds): only flags 3, 8, 20, 21, 234, 257, 274, 490,
  672, 673 — no other candidate.
- **Verdict: UNFLAGGABLE via flags** — purchase is native-side; the only
  machine-readable marker is the accessory-inventory RAM byte
  (`0x0201e2b0` + slot becoming 41), a client RAM watch, not a flag.

---

## Sunny Peak (5)

### 3. Sunny Peak – Acorn by Boutique | id 322 | ap 0x88430142 | item

- **Granting fragment:** 2/3 main-loop SWITCH n=8 @ `0x08059ae9`, 5th target
  `0x08059e3a` → MENU `[1,2,3,4]` @ `0x08059e51` → SWITCH @ `0x08059e5b` →
  **item 2 (Hif-Hif) → `0x08059fa1`**: `SETWORDVAR var6=1` @ `0x08059fa9`,
  TEXT `0x0846c586`, **AddAcorns @ `0x08059fbe`**. No op-0x46 in the handler.
- **Flag:** none found. BFS from the 2/3 entry (1796 cmds): flags 3, 8, 20,
  21, 165, 233, 234, 274, 472, 490, 696, 700 — 165/472 are the Panda-bridge
  flags, 696/700 the Boutique-exit flow, 233/234 shared stage flags; none
  is tied to the acorn.
- **Caveat — requirement word is wrong in locations.json:** the entry says
  req word Tack-Q, but the traced grant is the **Hif-Hif** pick. The
  Tack-Q pick (item 3 → `0x0805a001`: CALL `0x084ad8bc` Tack-Q roll, JMP
  main loop) grants nothing and sets no flag. Tack-Q is at most a soft
  prerequisite (knocking the acorn down); the grant itself is Hif-Hif.
- **Verdict: UNFLAGGABLE.**

### 4. Sunny Peak – Sunflower Dig Spot | id 323 | ap 0x88430143 | dig

- **Granting fragment:** none. 2/6 main-loop SWITCH n=10 @ `0x0805cb6a`,
  3rd target `0x0805d15f` → MENU `[1,2,3,4]` → item 4 (Digdig) → handler
  `0x0805cebc`: **CALL `0x084ae8c1` (dig animation + "Digdig!" text only)
  → JMP `0x0805cb3b` (main loop)**. That is the whole handler.
- **Flag:** none found — no grant exists to flag. The only AddSeeds
  reachable from 2/6 are the shared-helper sites used by the Hif-Hif
  sniff spots and the Scoochie handler.
- **Verdict: UNFLAGGABLE (no grant at all).**

### 5. Sunny Peak – Sunflower Lift Seeds | id 333 | ap 0x8843014D | item

- **Granting fragment:** none. 2/6 SWITCH n=10, 7th target `0x0805d409` →
  MENU `[1,2,3,4,10,12,0]` @ `0x0805d40e` → SWITCH @ `0x0805d418` →
  **item 6 (Hamlift, word 12) → `0x0805d497`**: entity placement, TEXT
  `0x0846c6f8` ("Hamlift!"), Pepper's story (TEXTs `0x08473af9` /
  `0x08473b12` / `0x08473b54` "It's…it's Oxnard…"), yes/no MENU `[7,8]`,
  `SETVAR var126=2`, entity placement, JMP main loop. **No AddSeeds, no
  op-0x46 anywhere in the handler.**
- **Flag:** none found — the Hamlift interaction exists (lift to Pepper on
  the sunflower) but yields no seeds.
- **Verdict: UNFLAGGABLE (no grant at all).**

### 6. Sunny Peak – Scoochie Sunflower Seeds | id 334 | ap 0x8843014E | item

- **Granting fragment:** 2/6 SWITCH n=10, 4th target `0x0805d18f` → MENU
  `[1,2,3,4,9]` → SWITCH → **item 5 (Scoochie, word 9) → `0x0805d255`**:
  TEXT `0x0846c6dd`, climb cutscene, `FLAG23=1` @ `0x0805d292`, then
  `SETWORDVAR var6=5` @ `0x0805d3fa` → CALL `0x0805d83d` → shared seed
  helper → **AddSeeds (5 seeds)**. Grant confirmed.
- **Flag:** none usable. The only flag in the handler is **FLAG23** (byte
  `0x03002172`, mask `0x80`) — whole-ROM census: **33 writes (32× `=1`,
  1× `=0`)**, a shared stage flag, not a resolution flag. Other
  2/6-reachable flags (233, 234, 704, 705, 706) are all multi-write. No
  single-write flag in the handler or its reachable set.
- **Verdict: UNFLAGGABLE via flags** (grant confirmed, no per-location flag).

### 7. Sunny Peak – Seedric's Acorn Trade | id 336 | ap 0x88430150 | gift

- **Granting fragment:** 2/4 trade subroutine `0x0805b26c`:
  **RemoveAcorns @ `0x0805b2cc`** (sole RemoveAcorns site in the ROM) →
  NATIVE `0x08015ebc` → CALL `0x084aafab` (seed helper → AddSeeds). No
  op-0x46 inside the subroutine itself.
- **Flag candidate — FLAG239** (byte `0x0300218D`, mask `0x80`): **exactly
  1 op-0x46 write in the whole ROM: `=1` @ `0x0805b003`, never cleared**;
  sole reader is op-0x33 @ `0x0805affb`. Path: 2/4 main SWITCH n=10 @
  `0x0805aa82`, 5th target `0x0805ada2` → menu SWITCH @ `0x0805adb1` →
  item 2 (Hif-Hif) → `0x0805af8d` → `BR wordVAR10>=1` (has an acorn) →
  CALL `0x0805b3a7` → yes/no MENU `[7,8]` @ `0x0805afd3` → item 7 (Yes)
  → `0x0805afec` → CALL `0x0805b26c` (the trade) → `BRFLAG flag239
  sense=1` → if clear, **`FLAG239=1` @ `0x0805b003`**, then CALL
  `0x0805b3b6` (TEXT `0x08472c42`, decoded: *"My name's Seedric… Trade
  with me if you find some more [acorns]"*). Repeat trades branch to TEXT
  `0x08472d23` ("Thanks oodles!…"). So FLAG239 is set immediately after
  the first Seedric trade **on this path**, and only then.
- **The ambiguity — a second Seedric trade path sets no flag:** the trade
  subroutine `0x0805b26c` has a **second caller, `0x0805b093`**, on a
  second yes/no MENU `[7,8]` @ `0x0805b075`, reached via the 6th
  main-SWITCH target `0x0805adc8` → menu SWITCH @ `0x0805adeb` → item 2
  (Hif-Hif) → `0x0805b02f` → `BR wordVAR10>=1` → `0x0805b06a` → MENU →
  Yes → `0x0805b08e` → CALL `0x0805b26c` (identical exchange) → CALL
  `0x0805b41f` (TEXT `0x084731b7`, also Seedric: *"Thanks oodles!… come
  and trade with me… say 'hi' to Cappy for me"*). This path sets **no
  flag**. Both paths are Seedric, in the same room (2/4), with independent
  VAR109 staging (2 vs 6) and no visible cross-gating — both look
  independently reachable from their respective SEL/menu cases.
- **Verdict: NEEDS-LIVE.** FLAG239 is a genuine sole-write, never-cleared
  first-trade marker on path 1, but a player's first trade could go
  through path 2 instead and never set it. Live verification must
  establish which interaction point (SEL/menu case) is which — e.g.
  whether the two paths are different NPC positions/phases, or whether
  one is only reachable after the other — before FLAG239 can be adopted
  as the resolution flag. **Do NOT re-add on FLAG239 yet.**

---

## Sandy Bay (3)

### 8. Sandy Bay – Soccer Perfect Round Seeds | id 392 | ap 0x88430188 | event

- **Room:** `sandy_bay.soccer_field` = **4/2** (FC Pineapple texts
  `0x08485d34`–`0x08485d9f`, refs in 4/2).
- **Granting fragment:** `0x08088b8e`–`0x08088c20` (4/2): VAR97/98 +
  wordVAR34/35 setup, NATIVE `0x08049e11`, then **wordVAR6=20 @
  `0x08088bf4`**, CALL `0x084b1c43`, TEXT `0x0846c565` ("You got [value]
  [v1][f6 01]!"), **NATIVE AddSeeds `0x0804adc9` @ `0x08088c04`**,
  VAR12=0. Quantity 20 confirmed. It is the only `wordVAR6` write in all
  of 4/2.
- **Flag:** **none.** No op-0x46 anywhere in the fragment or its
  neighbourhood (`0x08088500`–`0x08088c30` contains exactly one flag write,
  below).
- **Nearest candidates, all rejected:** FLAG447=1 @ `0x0808877c`
  (sole-write, never cleared; byte `0x030021a7`, mask `0x80`) — but it is
  the **4/2 entry/minigame-init stamp** (BRFLAG 447==1 → skip, preceded by
  VAR420–426/96–98 zeroing, CALLs `0x08089133`/`0x08089124`), set before
  any round is played, so it cannot mark a perfect round. FLAG290 (4 set
  sites), FLAG291 (2 sites), FLAG293 (2 sites) are multi-site 4/7–4/15
  stage flags, not soccer. FLAG318 (sole-write @ `0x08086bca`, 4/2) sits
  with an AddRock, not this grant.
- **Verdict: UNFLAGGABLE.** Caveats: the "perfect" gating (which score
  branch reaches `0x08088b8e`) was not fully pinned — the grant fragment
  itself is certain, the perfect-score condition is not. The
  locations.json "Hamha" requirement was not traced to this fragment (no
  Hamha menu pick leads to it in script). A live perfect-round flag-watch
  is the confirmation route.

### 9. Sandy Bay – Palm Tree Seeds | id 395 | ap 0x8843018B | item

- **Room:** `sandy_bay.pail_area`. Assumption: pail_area = 4/3 (same room_id
  as the Blue Marble follow-up, id 396, whose handler is pinned in 4/3).
  Note the only "palm tree" texts in the ROM are the 4/1 couple-9 chain
  ("I'll wait under the palm tree", refs in 4/1, Shy Girl/Blue Tail at
  (10,9)/(15,9)), so the physical palm tree may be in 4/1; both rooms
  were checked.
- **Granting fragment:** **not pinned.** Every Tack-Q (menu item 3)
  handler in 4/1 (`0x08084e67` CALL `0x084ad8bc`, `0x08084e71` CALL
  `0x084ad9d3`, `0x08084f60`/`0x0808500c` NATIVE `0x080496e1`), 4/2
  (`0x08087165`/`0x0808716f`/`0x0808723b`), and 4/3 (`0x08089d11` → CALL
  `0x0805f0ec`) is a **generic shared Tack-Q routine that grants nothing
  in script and sets no flag**: `0x0805f0ec` is just NATIVE `0x0801715d`,
  NATIVE `0x08020769` ×2, CALL `0x084ad9d3` (itself only JMP `0x084ad9e2`),
  wordVAR68=0, RETURN; it has 21 callers ROM-wide. A 30-command scan of
  all 87 distinct 4/2, 61 distinct 4/1, and 65 distinct 4/3 SWITCH
  targets found no seed grant in any Tack-Q handler, and none of the 7
  scene-4 seed grants (exhaustive census: direct AddSeeds `0x08088c04`
  (4/2, soccer), `0x08098a27` (4/14, dance); CALL `0x084aafab` @`0x0808e98c`
  (4/6, Jar Trade tail); CALL `0x084ab0d8` @`0x08090d1b` (4/8 dock),
  @`0x080928bc` (4/10, FLAG683 event), @`0x08098328` (4/14 dance flow);
  CALL `0x084aaf99` @`0x08089d91` (4/3, marble follow-up)) is a palm-tree
  Tack-Q grant.
- **Flag:** **none.** Sole-write never-cleared flags in 4/1: only FLAG299=1
  @ `0x080858eb` (byte `0x03002195`, mask `0x08`), which sits in the
  VAR130 story chain (immediately before the Ta-Dah FLAG169 set) — a
  story-stage flag, not a palm-tree grant. FLAG285/318/447 are accounted
  for in §8/§10/rock-pile work.
- **Verdict: UNFLAGGABLE** (no per-location flag exists anywhere in scene 4
  that could mark it). Caveat: the seed-grant mechanism itself is unpinned
  in script — the seeds may come from a native path or the guide
  description may conflate interactions — so a live capture (Tack-Q the
  palm tree, watch the flag array) is the way to confirm the absence
  rather than the mechanism.

### 10. Sandy Bay – Blue Marble Follow-up Seeds | id 396 | ap 0x8843018C | dig

- **Room:** `sandy_bay.pail_area` = **4/3** (confirmed: the Blue Marble
  handler is SEL 7 in 4/3).
- **Granting fragment:** the SEL-7 Digdig (item 4) handler @ `0x08089d43`:
  CALL `0x084ae7d4`, then **BRFLAG 285==1 → `0x08089d87`** (the follow-up
  branch, taken only after the marble is taken). Follow-up @ `0x08089d87`:
  CALL `0x084ae818`, **wordVAR6=1**, CALL `0x084aaf99` → SWITCH →
  `0x084aafba`/`0x084aafab` → CALL `0x084ab0fe`, CALL `0x084b1c54`, TEXT
  `0x0846c565`, NATIVE AddSeeds @ `0x084aafd4`. Quantity is **1 seed**
  (wordVAR6=1), not a pack — the "Seed Pack" wording is data-side.
- **Flag:** **none in the follow-up branch** (zero op-0x46 in
  `0x08089d87`–`0x08089d96` or anywhere downstream in the shared seed
  tail). The first-time branch sets **FLAG285=1 @ `0x08089d72`**
  (sole-write, never cleared; byte `0x03002193`, mask `0x20`) and
  **FLAG170=1 @ `0x08089d76`** (the marble itself, already reportable) —
  but FLAG285 is the marble-pickup companion flag, and the follow-up
  branch is entered *because* FLAG285==1, so FLAG285 cannot distinguish a
  follow-up dig from the first pickup. Do not use 285 or 170 for this
  location.
- **Verdict: UNFLAGGABLE.**

---

## Hula Island (2)

### 11. Hula Island – Dance Seeds | id 452 | ap 0x884301C4 | gift

- **Room:** `hula_island.contest_hall` = **4/14** (green room).
- **Granting fragment:** quantity branch @ `0x08097c16`: first dance
  (VAR55<3) → TEXT `0x0848f8ff`, **wordVAR6=10 @ `0x08097c4d`**; repeat
  (VAR55≥3) → VAR55=3 @ `0x08097c5c`, TEXT `0x0848f992`, **wordVAR6=3 @
  `0x08097c71`**; both CALL `0x080989c4` → CALL `0x084b1c54`, TEXT
  `0x0846c565`, **NATIVE AddSeeds `0x0804adc9` @ `0x08098a27`**. Quantity
  confirmed: **10 seeds first, 3 on repeat** (the notes' "ten seeds" is
  the first-time amount only).
- **Flag:** **none.** No op-0x46 in the grant chain (`0x080989c4`–
  `0x08098a54`) or the quantity branch. Nearby flags in the dance flow are
  all shared/multi-write: FLAG702 (4 sets, 4 clears), FLAG703 (4 sets, 4
  clears), FLAG684 (13 sets, 15 clears), FLAG685 (19 sets, 17 clears),
  FLAG686 (24 sets, 35 clears), FLAG698 (5 sets, 5 clears).
- **Verdict: UNFLAGGABLE.** Repeatable by design (10 → 3), so no
  first-time flag could mark it even in principle.

### 12. Hula Island – Dock Sunflower Seeds | id 453 | ap 0x884301C5 | item

- **Room:** `hula_island.dock` = **4/8**.
- **Granting fragment:** handler @ `0x08090d07`: BRFLAG 700==1 → skip;
  **FLAG700=1 @ `0x08090d0f`**; CALL `0x084ae6de`; **CALL `0x084ab0d8` @
  `0x08090d1b`** (random-quantity seed helper: op 0x50, VAR96==1 →
  wordVAR6=5, else wordVAR6=3) → AddSeeds. Quantity is **3 or 5 seeds,
  random**.
- **Flag:** FLAG700 only — and it **fails the bar**: **5× `=1` sites**
  (`0x0805a32a`, `0x0807be51`, `0x0807c04d`, `0x08090d0f`, `0x080aedf2`)
  and **5× `=0` sites** (`0x08059b84`, `0x0807b6a1`, `0x0807bbff`,
  `0x08090701`, `0x080aedb9`); the 4/8 entry **unconditionally clears it
  @ `0x08090701`**, so the pickup respawns on every visit. FLAG700 byte
  `0x030021c7`, mask `0x10` — do not use it.
- **Verdict: UNFLAGGABLE.**

---

## Fun Land (4)

### 13. Fun Land – Go Ham Rangers | id 514 | ap 0x88430202 | event

- **Granting fragment:** 3/3 sel-5 handler `0x08071f79`: `BRFLAG flag684
  sense=1 → 0x08071fa2`, else `FLAG684=1` at `0x08071f8b` → `CALL
  0x0807209a` (show); set-branch `FLAG684=0` at `0x08071fa2` → same `CALL
  0x0807209a`. Show routine `0x0807209a`: NATIVE `0x08049649`, score check
  `wordVAR1>=164` → variant `CALL 0x084b55c5` else `CALL 0x084b55bb`.
  Both variants are 3-instruction stubs calling shared text subs.
- **Flag census:** FLAG684 — **28 writes ROM-wide (13 set, 15 clear)**,
  incl. `0x08071f8b=1` / `0x08071fa2=0` in 3/3. Byte `0x030021C5`,
  mask `0x10`. It is a **toggle**: set by show 1, cleared by show 2, so
  after both shows it reads 0 — identical to the initial state. A bounded
  BFS from the show path (1,379 nodes) finds no other flag write except
  shared/transient flags 233/234/258/8/3/274/490/20/21.
- **Caveat:** the `locations.json` requirement "Fussfuss" was not traced to
  this path — the 3/3 sel-5 handler opens no word menu; Fussfuss (word 49)
  appears in menus elsewhere in scene 3 (e.g. `0x0807702f` in 3/9).
- **Verdict: UNFLAGGABLE** — no persistent "both shows done" flag exists in
  script.

### 14. Fun Land – Roller Coaster Dig Seeds | id 516 | ap 0x88430204 | dig

- **Granting fragment:** 3/9 sel-7 handler `0x08077dee`: word menu
  `[1,2,3,4]` → item 4 = **Digdig** → `0x08077fa0`: `BR byteVAR152>=2 →
  0x08077f96` (already-done text sub `CALL 0x084ae8c1`); else `CALL
  0x084ae6de`, then `VAR152==1 → wordVAR6=10` at `0x08077fc3`, else
  `wordVAR6=50` at `0x08077fb9` → `CALL 0x084aafab` at `0x08077fc8` →
  `SETVAR var152=2` at `0x08077fcd`. The 50-seed first grant is a **script
  grant, not native-only** (corrects the prior pass, which missed this
  handler; the other sel handlers' Digdig item 4 all route to the
  already-done `0x08077f96`). The generic 3/9 word-use handler
  (`0x08077b49`) just CALLs generic word-use `0x080d01c4`; the 3/10 handler
  (`0x08078e15`) only toggles FLAG718 (9 writes, set/clear in the same
  handler).
- **Flag census:** **none** — the grant block `0x08077fa0`–`0x08077fd1`
  writes no flag. State is byte var VAR152 (`0x02003A28`): sole writers
  ROM-wide are `VAR152=1` at `0x080779a6` (3/9 entry) and `VAR152=2` at
  `0x08077fcd` (the grant). Worse, 3/9 entry **resets VAR152 2→1**
  (`0x08077997`–`0x080779a6`), so after the first 50 seeds every re-entry
  allows another 10-seed grant — VAR152==2 is not even a stable post-grant
  marker. Nearby single-write flags are the NPC chain, not the dig:
  FLAG349 (`0x08077eaa`, byte `0x0300219B` mask `0x20`, sole write) and
  FLAG344 (2 writes) are sel-7 dialogue stages gated on VAR149.
- **Caveat (assumption):** sel-7 is the specific dig interaction (only its
  Digdig item reaches the grant); the tile identity (patch left of the
  stairs) is not established from the op-0x20 records, which the Fun Land
  pass could not decode.
- **Verdict: UNFLAGGABLE** — script grant traced, but gated by a resetting
  byte var with no flag. A flag-based client cannot report it; a var-based
  detector would also false-fire on the repeatable 10-seed grants.

### 15. Fun Land – Green Ham Acorn | id 517 | ap 0x88430205 | gift

- **Granting fragment:** **none found.** No acorn-grant CALL
  (`0x084ab171`/`0x084ab180`) exists anywhere in the candidate rooms 3/16
  or 3/18. Scene-3 acorn CALLs are only in 3/4 (`0x0807319e`, Stickie
  tier), 3/5 (`0x0807440c`, Digdig It tier) and 3/6 (`0x0807584b`,
  `0x080758d4`, Tic Tack-Q tiers) — all minigame prizes, none a hamster
  gift.
- **Flag census (candidate single-write flags in 3/18, both verified
  sole-write/never-cleared):** FLAG368 (`0x08083203`, byte `0x0300219E`
  mask `0x01`) — first-talk flag in handler `0x08083195` (menu item 1
  Hamha → `FLAG368=1` + `CALL 0x084b6e1b`, no grant); FLAG430
  (`0x08083073`, byte `0x030021A5` mask `0x40`) — set after `CALL
  0x084b55bb` (Ham Ranger show variant B) in a handler gated on VAR58 /
  FLAG430 itself, i.e. a show flag, not an acorn. A BFS from the 3/18
  handlers (1,808 nodes) finds no acorn grant and no other candidate flag
  (only 368/430/453/363/369/689, all first-talk/show/room-state). The 3/16
  FLAG373 hamster (`0x080800d1`, sole write) is the "lost wallet" NPC, not
  the green hamster. No dialogue text identifies a "green" hamster (0 hits,
  as in the prior pass).
- **Verdict: UNFLAGGABLE** — no grant site and no grant-tied flag in script.
  Live play could identify the NPC, but no script flag exists for the acorn
  gift to report.

### 16. Fun Land – Carnival Acorn Prize | id 518 | ap 0x88430206 | event

- **Granting fragment:** acorn prizes **are** script-granted via the shared
  routine `CALL 0x084ab180` — the prior "no script call grants acorns
  anywhere" claim was the even-address bug already corrected in the Boo
  report. Sites: Tic Tack-Q 3/6 — 1 acorn at `0x08075830` (VAR450>=3 tier,
  `wordVAR6=1`, `CALL 0x084ab180` at `0x0807584b`) and 2 acorns at
  `0x080758b9` (VAR450>=6 tier, `CALL` at `0x080758d4`); Stickie Note 3/4 —
  1 acorn at `0x08073183` (`CALL` at `0x0807319e`); Digdig It 3/5 — acorn
  tier at `0x0807440c`. All are repeatable score tiers.
- **Flag census:** a BFS over all four acorn tiers (234 nodes) finds **no
  flag write at all** except shared text flags 20/21. No once-only /
  first-prize flag exists; the "first prize" has no script-level marker.
- **Verdict: UNFLAGGABLE** — repeatable minigame acorn tiers with no
  per-location flag.

---

## Boo Manor (5)

### 17. Boo Manor – Coffin Acorn | id 584 | ap 0x88430248 | item

- **Granting fragment:** 5/16 is the only acorn grant in scene 5 — `CALL
  0x084ab171` at `0x080a4aec`, inside the rose-sniff prize sub
  `0x080a4abf`. Chain: sel-7 Jamout on the piano (`0x080a4c22`, menu
  `[1,2,3,4,76,0]`, item 5) → after Moonlight (FLAG327) `FLAG690=1` at
  `0x080a4d8d`, then `OP50` rand VAR0 [1,11): >=10 → VAR427=2, >=7 →
  VAR427=1, else VAR427=0 (`0x080a4dcb` / `0x080a4de2` / `0x080a4e03`).
  Then sel-6 Hif-hif rose sniff (`0x080a4a88`): if FLAG690=1 and FLAG691=0
  → prize sub: VAR427==0 → 1 acorn (`wordVAR6=1`, `CALL 0x084ab171`);
  VAR427==1 → 5 seeds; VAR427==2 → 1 rock (type 21). So the acorn is one
  random tier (~6/10 of piano plays) of a repeatable per-entry prize.
- **Flag census:** FLAG691 — **12 writes (7 set, 5 clear)**, byte
  `0x030021C6` mask `0x08`; set at the grant `0x080a4acc` but **cleared on
  every 5/16 entry** (`0x080a47d2`) — a per-entry claimed marker, not a
  resolution flag. FLAG690: 23 writes. VAR427 writers ROM-wide:
  `0x080a4dcb` / `0x080a4de2` / `0x080a4e03` (5/16) plus `0x08087863`,
  `0x080cda1e`, `0x080ce128`, `0x080ce2e1` (other scenes) — a shared
  random-tier var.
- **Verdict: UNFLAGGABLE** — random, repeatable prize tier; no flag marks
  the acorn grant.

### 18. Boo Manor – Rose Seeds | id 585 | ap 0x88430249 | item

- **Granting fragment:** the note's "Tack-Q the roses" is **wrong**
  (confirmed). Tack-Q handlers in 5/16 grant nothing: sel-8 item 3
  (`0x080a4e3d`) is a score-check display (NATIVE `0x08049649`, FLAG719
  set/clear, 4 writes); sel-10 item 3 (`0x080a4fa8`) sets vars/text only.
  The actual seed grants are both **Hif-hif**: sel-6 rose sniff prize sub
  (`0x080a4abf`): VAR427==1 → 5 seeds (`wordVAR6=5`, `CALL 0x084aafab` at
  `0x080a4afb`); sel-9 item 2 (`0x080a4f19`): `OP50` [1,3) → random 3 or 5
  seeds (`CALL 0x084aafab` at `0x080a4f4e` or `CALL 0x084affd` at
  `0x080a4f64`).
- **Flag census:** FLAG693 (set before both sel-9 branches, `0x080a4f47` /
  `0x080a4f5d`) — **7 writes (4 set, 3 clear)**, byte `0x030021C6` mask
  `0x20`, cleared on 5/16 entry (`0x080a47ca`). FLAG691 (sel-6 gate) — 12
  writes, entry-cleared (see §17).
- **Verdict: UNFLAGGABLE** — no flag; random count (3 or 5), repeatable per
  entry.

### 19. Boo Manor – Closet Game Seeds | id 586 | ap 0x8843024A | item

- **Granting fragment:** 5/7 dresser quiz "What's Inside the Dresser?" —
  five drawers opened with **Nok-Nok (word 33)**, single-item menus `[33]`
  (not Hamlift — no Hamlift appears in 5/7's menus; the note's "Hamlift
  the curtain" is wrong). Prize `SWITCH n=7` at `0x0809e82c` (SEL =
  drawer-content var 164/165/166/167/169): tier 0 → 3 seeds (`0x0809e8da`),
  **tier 1 → 5 seeds** (`wordVAR6=5` at `0x0809e8fa`, `CALL 0x084aafab`
  at `0x0809e905`), tier 2 → 10 seeds, tiers 3–5 → 1 rock (types 18/27/28),
  tier 6 → VAR148=2 (Go-P chain, `0x0809ea66`).
- **Flag census:** **no flag is written in any prize tier**
  (`0x0809e8cf`–`0x0809ea6d`). Drawer-content vars are shared across rooms
  (VAR164 writers in 5/32/5/33, VAR165/166 in 5/33 Board flow, VAR169's
  only SETVAR writers are in Fun Land scene 3); no 5/7 writer for the
  drawer contents was found, so the content-setting mechanism itself is
  unestablished statically (likely via natives in the drawer handlers).
- **Verdict: UNFLAGGABLE** — the 5-seed tier is one branch of a 7-way
  random dispatch with no flag.

### 20. Boo Manor – Rug Seeds | id 587 | ap 0x8843024B | item

- **Granting fragment:** 5/23 rug event, mechanism matches the note: trip
  on the rug (text `0x0849574f`, block `0x080a9a14`), Tuggie cutscene at
  `0x080a9964`, then Hif-hif sniff handler `0x080a9aa9` (menu item 2):
  `CALL 0x084ad707`, **`FLAG695=1` at `0x080a9aae`**, `OP50` [1,3) —
  vestigial, both branches set `wordVAR6=20` (`0x080a9ac7` / `0x080a9ad1`)
  → `CALL 0x084aafab` at `0x080a9ad6` (20 seeds).
- **Flag census:** FLAG695 — **13 writes ROM-wide (5 set, 8 clear)**, byte
  `0x030021C6` mask `0x80`; set sites `0x0807a62d`, `0x080916b1`,
  `0x0809521d`, `0x08099ab4`, `0x080a9aae`; cleared at 8 sites incl.
  `0x080a964b`. Shared per-interaction marker, fails the sole-write
  never-cleared bar.
- **Verdict: UNFLAGGABLE** — grant traced exactly, but its only flag is
  shared and cleared elsewhere.

### 21. Boo Manor – Mirror Ghost Rematch Seeds | id 588 | ap 0x8843024C | event

- **Granting fragment:** 5/33 mirror room, Tack-Q prize handler
  `0x080b04b1` branches on byte var VAR450 (`0x02003B52`): VAR450==0 →
  Silver Card (FLAG185=1, VAR148=1, Go-P chain stage 1); **VAR450==1 →
  20 seeds** (`wordVAR6=20` at `0x080b04fe`, `CALL 0x084aafab` at
  `0x080b0503`); VAR450>=2 → 1 rock (type 9, or 16 if ==3).
- **Flag census:** **no flag** in the handler. VAR450 is a shared minigame
  counter (also the Tic Tack-Q balloon score in 3/6, where ==8 is the
  Flower Waltz tier); its only op-0x2d writers ROM-wide are in 5/33
  (`0x080aff27`=0, `0x080aff5e`=1, `0x080aff67`=2, `0x080aff70`=3) and it
  is overwritten by other minigames. It is a byte var, not a flag, and the
  rematch tier is repeatable by re-playing.
- **Verdict: UNFLAGGABLE** — no flag marks the VAR450==1 rematch-seed tier.

---

## Wild Woods (3)

### 22. Wild Woods – Entrance Acorn | id 647 | ap 0x88430287 | item

- **Granting fragment:** none found. Room 6/1 (entry `0x080b21a0`): DFS
  (134 cmds) + full subroutine closure finds **zero grant CALLs in the
  room**. Its three `[1,2,3,4]` menus' Tack-Q picks are display/dialogue
  only: `0x080b2683` (`CALL 0x084ad8bc`), `0x080b268d` (`CALL 0x084ad9d3`),
  `0x080b2697` (dialogue chain, inventor's-wife texts). Across all of
  scene 6, every menu-reached grant is via **Hif-hif** (`target[1]`);
  **no Tack-Q pick in Wild Woods grants an acorn or anything else**.
- **Flag:** none found. No flag is written anywhere in 6/1's grant-less
  handlers (only FLAG678=1 at `0x080b25d4`, part of the Hulahula-lesson
  chain — see §25).
- **Verdict: UNFLAGGABLE** — no grant exists in the entrance room, and no
  Tack-Q grant exists anywhere in scene 6 to attach the location to.

### 23. Wild Woods – Parakeet Acorn | id 648 | ap 0x88430288 | item

- **Granting fragment:** none found. Room 6/7 (entry `0x080b6b20`,
  parakeet gang): DFS (766 cmds) + subroutine closure finds **no ACORNS
  CALL in the room at all**. Hamha pick (`target[0]` = `0x080b6f9c`) =
  `CALL 0x084ad5f5` (Hamha display) only; Tack-Q pick (`0x080b6fba`) =
  Tack-Q display only. The room's only grant is the SEEDS call at
  `0x080b7886` via Hif-hif (see §24).
- **Flag:** none found. (FLAG673=1 at `0x080b7140` in 6/7 is shared — 7×
  `=1` ROM-wide — and is not in any grant path; FLAG23 has 32× `=1`.)
- **Verdict: UNFLAGGABLE** — the Hamha revisit grants nothing in 6/7.

### 24. Wild Woods – Mushroom Seeds | id 649 | ap 0x88430289 | item

- **Granting fragments (two candidates, neither via Tack-Q, neither
  flagged):**
  - **(a) 6/7, `CALL 0x084aaf77` at `0x080b7886`:** MENU `0x080b75d8` →
    SWITCH `target[1]` = **Hif-hif** → `0x080b75f9` (NATIVE `0x08049649`)
    → `CALL 0x084ad707` (item-get) → `JMP 0x080b786c` → `BR var233==2` →
    SEEDS; else `CALL 0x084ab206`. No FLAG write in the fragment. The
    `var233==2` gate has **no SETVAR=2 writer anywhere in the ROM** (only
    `=1` at `0x080b6ea4`, `=0` at `0x080bcff1` / `0x080bd02d`) — the `=2`
    value must come from a native/random op (NATIVE `0x08049649`, not
    decoded statically). This matches the note's random-outcome shape
    (seeds vs laughter/coughing) but is reached via Hif-hif, not Tack-Q.
  - **(b) 6/11 state fragment (~`0x080bcf78`–`0x080bd031`, no menu ancestor
    — tile/NPC-triggered):** `BR var19==3` → Medicine Fruit (FLAG197=1 at
    `0x080bd03c`, **cleared at `0x080c503a`**, so it fails never-cleared);
    `BR var233==2` → `CALL 0x084aaf77` at `0x080bcffa` + `SETVAR var9=3`
    + TEXT `0x0846c5b4` + AddRock + `CALL 0x084aaf94` at `0x080bd025`;
    else → `CALL 0x084ab171` (ACORNS) at `0x080bcfec`. Per-pickup state is
    byte vars var233/var198, not flags. No seed-specific flag exists in
    any branch.
- **Flag:** none found. No text anchor either ("mushroom" has zero hits in
  scene-6 texts).
- **Verdict: UNFLAGGABLE** — the "first seed result" framing is unworkable:
  the seed grant is a random branch of a shared flag-less routine, and no
  persistent per-outcome flag exists. Live capture could at most confirm
  which fragment is the mushrooms; it cannot produce a client-visible
  flag, so this is not NEEDS-LIVE.

---

## Spat Tower (1)

### 25. Spat Tower – Dresser Seeds | id 707 | ap 0x884302C3 | item

- **Room correction: the "post-game couple room" is NOT scene 7. It is
  scene 9, subscene 4 (9/4)**, entry `0x080cd930`, loop `0x080cd93f`, tile
  SWITCH n=10 at `0x080cd96e`. Evidence: George's love award (VAR79=19 at
  `0x080ce398`) sits in 9/4's code region, and 9/4's cblist is
  `0x080ce9a0`.
- **Granting fragment (assumed dresser, SEL=8):** MENU `0x080cdda2`
  `[1,2,3,4]` → SWITCH targets `[0x080ce0b0, 0x080ce100, 0x080ce14f,
  0x080ce359]` → `target[3]` = item 4 = **Digdig** → `0x080ce359`:
  `BRFLAG flag678==1` → `0x080ce2f3` (already-done: `CALL 0x084ae8c1`
  Digdig display); else **FLAG678=1 at `0x080ce361`** → `CALL 0x084ae6de`
  → `SETWORDVAR var6=10` → **`CALL 0x084aafab` (SEEDS branch, grants 10
  seeds) at `0x080ce36f`** → JMP loop.
- **Word mismatch:** `locations.json` says Tack-Q; the granting pick is
  **Digdig**. All 8 menus in 9/4 were checked: every Tack-Q target
  (`0x080ce14f` display, `0x080ce159` display, `0x080ce163` / `0x080ce1f5`
  dialogue branches, `0x080ce291` dialogue) grants nothing. Same
  discrepancy family as Forked Branch (guide Heyhoo vs traced Hif-hif) and
  the Rubble Piles (guide Stickie vs traced Hif-hif). Full 9/4 DFS +
  subroutine closure: exactly 3 grants in the room (this seeds grant +
  ACORNS at `0x080ce12f` SEL=9/Hif-hif/var427=2 and `0x080ce145`
  SEL=10/Hif-hif/var428=2); no other seeds grant exists in 9/4 or scene 7.
- **Flag: FLAG678 — byte `0x030021C4`, mask `0x40`. Census: `=1` ×10**
  (`0x08055b46`, `0x080557bf`, `0x080750fb`, `0x080756cd`, `0x080757d2`,
  `0x08075440`, `0x08075492`, `0x0808ec3e`, `0x080b25d4`, `0x080ce361`);
  **`=0` ×9** (including `0x080b21a0`, cleared on 6/1 entry). It is a
  shared generic one-shot marker (also set in the 6/1 Hulahula-lesson
  chain at `0x080b25d4`). **Fails sole-write/never-cleared.**
- **Verdict: UNFLAGGABLE.**
- **Caveats:** (1) SEL=8 = dresser is a labelled assumption: it is the sole
  seeds grant in the room, and SEL=8 has no NPC record (record list
  `0x080e3430` covers only SEL=9 ent 26 / SEL=10 ent 27, the two acorn
  NPCs), so SEL=8 is tile-triggered, matching furniture — but the 9/4
  attr-blob install was not located, so the top-left tile position is not
  statically confirmed. Either way the verdict stands: if SEL=8 is not the
  dresser, then no Tack-Q/any grant for a dresser exists in the room at
  all. (2) Do NOT reuse FLAG446 (`0x030021A7`/`0x40`) or FLAG433
  (`0x030021A6`/`0x02`) for this location: both are sole-write
  never-cleared, but they belong to the 7/3 Radar-the-reporter Hamha talk
  event (`0x080cae65`, decoded TEXTs `0x084a15d8` / `0x084a171a` prove it),
  which grants no item. (3) Do not reuse flags 470/471 (rubble piles,
  already re-added). (4) Two unexamined SEEDS-branch CALLs exist in 7/1
  (`0x080c7b2b`, `0x080c7bd8`, var6=5) — out of scope here (wrong room),
  noted for completeness.

---

## Summary table

| # | Location | AP id | Granting fragment | Flag | Verdict |
|---|---|---|---|---|---|
| 1 | Clubhouse – Tutorial Sunflower Seeds | 256 / 0x88430100 | intro `0x080daf02`, AddSeeds @`0x080daf5d` | none | UNFLAGGABLE |
| 2 | Clubhouse – Accessory Shop: Pooie Earrings | 264 / 0x88430108 | 1/6 purchase sub `0x08055f41`, craft NATIVE @`0x08056004` | none (FLAG257 first-visit; FLAG673 multi-use) | UNFLAGGABLE |
| 3 | Sunny Peak – Acorn by Boutique | 322 / 0x88430142 | 2/3 SWITCH @`0x08059ae9`, Hif-Hif → `0x08059fa1`, AddAcorns @`0x08059fbe` | none | UNFLAGGABLE |
| 4 | Sunny Peak – Sunflower Dig Spot | 323 / 0x88430143 | 2/6 Digdig handler `0x0805cebc` (animation only) | none — no grant | UNFLAGGABLE |
| 5 | Sunny Peak – Sunflower Lift Seeds | 333 / 0x8843014D | 2/6 Hamlift handler `0x0805d497` (story only) | none — no grant | UNFLAGGABLE |
| 6 | Sunny Peak – Scoochie Sunflower Seeds | 334 / 0x8843014E | 2/6 Scoochie handler `0x0805d255`, AddSeeds (5) | FLAG23, 33 writes, shared | UNFLAGGABLE |
| 7 | Sunny Peak – Seedric's Acorn Trade | 336 / 0x88430150 | 2/4 trade sub `0x0805b26c` | **FLAG239, sole write `=1` @`0x0805b003`, never cleared** (byte `0x0300218D`, mask `0x80`) — but a second trade path sets no flag | **NEEDS-LIVE** |
| 8 | Sandy Bay – Soccer Perfect Round Seeds | 392 / 0x88430188 | 4/2 `0x08088b8e`, AddSeeds @`0x08088c04` (20) | none (FLAG447 is 4/2 entry stamp) | UNFLAGGABLE |
| 9 | Sandy Bay – Palm Tree Seeds | 395 / 0x8843018B | not pinned (all Tack-Q handlers generic) | none | UNFLAGGABLE |
| 10 | Sandy Bay – Blue Marble Follow-up Seeds | 396 / 0x8843018C | 4/3 SEL-7 follow-up @`0x08089d87`, AddSeeds (1) | none in follow-up (FLAG285 = first-pickup companion) | UNFLAGGABLE |
| 11 | Hula Island – Dance Seeds | 452 / 0x884301C4 | 4/14 branch @`0x08097c16`, AddSeeds @`0x08098a27` (10 first, 3 repeat) | none; repeatable | UNFLAGGABLE |
| 12 | Hula Island – Dock Sunflower Seeds | 453 / 0x884301C5 | 4/8 handler @`0x08090d07`, seed helper @`0x08090d1b` (3/5 random) | FLAG700, 5 set / 5 clear, entry-cleared | UNFLAGGABLE |
| 13 | Fun Land – Go Ham Rangers | 514 / 0x88430202 | 3/3 sel-5 `0x08071f79`, show `0x0807209a` | FLAG684, 28 writes, toggle | UNFLAGGABLE |
| 14 | Fun Land – Roller Coaster Dig Seeds | 516 / 0x88430204 | 3/9 sel-7 Digdig → `0x08077fa0`, 50 seeds @`0x08077fc8` | none; VAR152-gated, resets on entry | UNFLAGGABLE |
| 15 | Fun Land – Green Ham Acorn | 517 / 0x88430205 | none found (no acorn CALL in 3/16/3/18) | FLAG368/430 sole-write but first-talk/show, no grant | UNFLAGGABLE |
| 16 | Fun Land – Carnival Acorn Prize | 518 / 0x88430206 | Tic Tack-Q/Stickie/Digdig It acorn tiers, `CALL 0x084ab180` | none (repeatable tiers) | UNFLAGGABLE |
| 17 | Boo Manor – Coffin Acorn | 584 / 0x88430248 | 5/16 prize sub `0x080a4abf`, acorn @`0x080a4aec`, VAR427==0 | FLAG691, 12 writes, entry-cleared | UNFLAGGABLE |
| 18 | Boo Manor – Rose Seeds | 585 / 0x88430249 | 5/16 Hif-hif: sel-6 VAR427==1 → 5 seeds; sel-9 → random 3/5 | FLAG693, 7 writes, entry-cleared | UNFLAGGABLE |
| 19 | Boo Manor – Closet Game Seeds | 586 / 0x8843024A | 5/7 prize SWITCH @`0x0809e82c`, tier 1 → 5 seeds @`0x0809e8fa` | none (7-way random dispatch) | UNFLAGGABLE |
| 20 | Boo Manor – Rug Seeds | 587 / 0x8843024B | 5/23 Hif-hif `0x080a9aa9`, 20 seeds @`0x080a9ad6` | FLAG695, 13 writes (5 set / 8 clear) | UNFLAGGABLE |
| 21 | Boo Manor – Mirror Ghost Rematch Seeds | 588 / 0x8843024C | 5/33 Tack-Q handler `0x080b04b1`, VAR450==1 → 20 seeds @`0x080b04fe` | none; VAR450 shared minigame counter | UNFLAGGABLE |
| 22 | Wild Woods – Entrance Acorn | 647 / 0x88430287 | 6/1: zero grant CALLs in room | none — no grant | UNFLAGGABLE |
| 23 | Wild Woods – Parakeet Acorn | 648 / 0x88430288 | 6/7: no ACORNS CALL in room | none — no grant | UNFLAGGABLE |
| 24 | Wild Woods – Mushroom Seeds | 649 / 0x88430289 | 6/7 Hif-hif `0x080b7886` / 6/11 `0x080bcffa`, random var233==2 branch | none (random branch, shared routine) | UNFLAGGABLE |
| 25 | Spat Tower – Dresser Seeds | 707 / 0x884302C3 | 9/4 SEL=8 Digdig → `0x080ce359`, 10 seeds @`0x080ce36f` | FLAG678, 10 set / 9 clear, shared | UNFLAGGABLE |

## Count

- **RE-ADDABLE: 0 of 25.**
- **UNFLAGGABLE: 24 of 25.**
- **NEEDS-LIVE: 1 of 25** (Seedric's Acorn Trade, FLAG239 — see §7; live play
  must establish which of the two Seedric trade paths is the reachable
  first trade before adoption; if confirmed, the pool would go 149 → 150).

## Why so few are flaggable

The pattern across all 25 is consistent, and it is structural, not a
failure of the trace: the game's seed/acorn grants almost always go through
the **shared, flag-less** helper routines (`CALL 0x084aaf99` / `0x084aafab`
seeds, `CALL 0x084ab171` / `0x084ab180` acorns), and the per-location code
around them writes no flag. The 15-flag batch succeeded because those 14
locations happened to have a dedicated flag in their own handler; these 25
do not. The recurring failure modes:

1. **No grant at all** (4): Sunflower Dig Spot, Sunflower Lift Seeds,
   Entrance Acorn, Parakeet Acorn — the guide-described interaction exists
   but yields no item in script (and Green Ham Acorn has no grant site in
   its rooms at all).
2. **Grant via a shared/random/repeatable mechanism with no flag** (11):
   Scoochie (shared FLAG23), Soccer (no flag), Dance Seeds (repeatable
   10→3), Carnival Prize (repeatable tiers), Coffin Acorn / Rose Seeds
   (random per-entry prize tiers), Closet Game (7-way random dispatch),
   Mirror Rematch (shared VAR450 counter), Mushroom Seeds (random
   var233==2 branch), Roller Coaster Dig (VAR152-gated, resets on entry),
   Blue Marble Follow-up (no flag in the follow-up branch).
3. **Grant traced, only a shared/cleared flag** (7): Pooie Earrings
   (native craft; FLAG257 first-visit), Dock Seeds (FLAG700, entry-cleared),
   Go Ham Rangers (FLAG684 toggle), Rug Seeds (FLAG695, 13 writes),
   Dresser Seeds (FLAG678, 10 set / 9 clear), plus Palm Tree Seeds (grant
   unpinned; no scene-4 flag could mark it) and Tutorial Seeds (intro-only
   fragment, no flag).
4. **One genuine candidate with a dual-path ambiguity** (1): Seedric's
   FLAG239.

## Data corrections found (for locations.json / the backlog doc)

These do not change any verdict, but the guide-derived entries are wrong and
should be fixed if the locations are ever re-added or their requirements
reused:

- **id 322 Acorn by Boutique:** req word is Hif-Hif, not Tack-Q.
- **id 585 Rose Seeds:** the seed grants are Hif-hif, not Tack-Q.
- **id 586 Closet Game Seeds:** drawers open with Nok-Nok, not Hamlift.
- **id 707 Dresser Seeds:** the granting pick is Digdig, not Tack-Q; and the
  room is **scene 9/4**, not Spat Tower scene 7.
- **id 514 Go Ham Rangers:** the "Fussfuss" requirement was not traced to
  the 3/3 sel-5 handler (no word menu there).
- **id 392 Soccer Perfect Round Seeds:** the "Hamha" requirement was not
  traced to the grant fragment; the perfect-score gating was not fully
  pinned.
- **id 396 Blue Marble Follow-up Seeds:** quantity is **1 seed**, not a pack.
- **id 452 Dance Seeds:** quantity is **10 first, 3 on repeat**.
- **id 453 Dock Sunflower Seeds:** quantity is **3 or 5, random**.
- **id 395 Palm Tree Seeds:** assumption pail_area = 4/3 (same room_id as
  id 396); the palm-tree texts are in 4/1, so the physical tree may be in
  4/1.

## Corrections to prior reports

1. **g9 (`clubhouse_sunny_backlog_2026-11-05.md`) §12 is incomplete
   (material):** "No op 0x46 flag anywhere in the trade handler" looked only
   inside subroutine `0x0805b26c`. **FLAG239 is set in the caller
   continuation at `0x0805b003`, immediately after the first trade** — the
   prior report missed it. The corrected picture is still not cleanly
   re-addable (second path, see §7), hence NEEDS-LIVE rather than
   RE-ADDABLE.
2. **g9 §4 address typo:** "5th target `0x0805e3a`" should be
   **`0x08059e3a`** (SWITCH @ `0x08059ae9`).
3. **Fun Land pass §3.3 (id 516):** the 50-seed first grant **is** a script
   grant gated by VAR152 — the prior "no script marker / native-only" claim
   is wrong (it missed the 3/9 sel-7 handler). Verdict unchanged
   (UNFLAGGABLE — VAR152 resets on entry).
4. **Fun Land pass §3.5 (id 518):** acorn prizes **are** script-granted via
   shared `CALL 0x084ab180` — the prior "no script call grants acorns
   anywhere" claim was the even-address bug already corrected in the Boo
   report. Verdict unchanged (UNFLAGGABLE — repeatable tiers, no flag).

## What would change the outcome

- **Live verification (Seedric only):** play the Seedric trade in 2/4 from
  both interaction points and watch FLAG239 (byte `0x0300218D`, mask
  `0x80`). If exactly one path is the reachable first trade, FLAG239 can
  be adopted and id 336 re-added (pool 149 → 150). Worth doing; it is the
  only candidate this pass produced.
- **Live flag-array watches (confirmatory only):** a perfect soccer round
  (id 392) and Tack-Qing the palm tree (id 395) — to confirm no flag moves.
  These cannot create a flag; they can only confirm the static absence.
- **Non-flag reporting:** the only conceivable non-flag paths are RAM
  watches, not flags — Pooie Earrings (accessory-inventory byte
  `0x0201e2b0` + slot becoming 41) and Roller Coaster Dig Seeds (VAR152),
  but VAR152 resets on entry and repeats, so it is not a stable completion
  marker even for a var-based detector. Any re-add of the other 24 would
  need a ROM patch or a transient scene-context detector, both out of scope
  for this report.
- **The 11 rock piles** remain resolved as unflaggable (AddRock sets no
  per-site flag) and were not re-traced, per the task brief.

## Probes / sources

- Region-group probes: Clubhouse+Sunny `~/workspace/hamtaro/kl_a.py`,
  `kl_b.py`, `kl_c.py` (outputs `/tmp/kl_a.txt`, `/tmp/kl_b.txt`,
  `/tmp/kl_c.txt`); Sandy+Hula `~/workspace/hamtaro/seed_a.py`–`seed_k.py`;
  Fun Land+Boo `~/workspace/hamtaro/verify_9loc_2026-11-08.py` (+ /tmp
  follow-ups); Wild Woods+Spat `~/workspace/hamtaro/ww_a.py`–`ww_l.py`.
- Prior reports re-verified (not copied): `beach_jar_triggers_2026-11-08.md`,
  `jar3_jar4_triggers_2026-11-08.md`, `clubhouse_sunny_backlog_2026-11-05.md`,
  `funland_static_2026-11-05.md`, `boo_static_2026-11-05.md`,
  `sandy_bay_verdict_table_2026-11-06.md`, `hula_spat_static_2026-11-05.md`,
  `sel17_spat_exit_2026-11-06.md`, `spat71_events_2026-11-07.md`.
- Backlog: `HamHamPelago/Archipelago/worlds/hamham_heartbreak/docs/backlog-overworld-tracing.md`;
  entries: `.../data/locations.json` (read-only; 25/25 found with stable AP IDs).
