# Clubhouse + Sunny Peak backlog — static Ghidra pass (2026-11-05)

Static-only pass for the 12 Clubhouse (scene 1) + Sunny Peak (scene 2) backlog
overworld locations in Hamtaro: Ham-Ham Heartbreak (GBA, HAMUTARO3).
No emulator touched, nothing written to the repo `xaldin31/HamHamPelago`.
Ghidra 12.1 + PyGhidra (`~/workspace/tools/`), hamtools `events.walk` (script
bytecode), selective make-func + decompile only, no full auto-analysis.

Scripts: `~/workspace/hamtaro/g9_a.py`–`g9_m.py`.
Outputs: `/tmp/g9e.txt`, `/tmp/g9f.txt`, `/tmp/g9g.txt`, `/tmp/g9i.txt`,
`/tmp/g9j.txt`, `/tmp/g9l.txt`, `/tmp/g9m.txt` (walker),
`/tmp/g9h.txt`, `/tmp/g9k.txt` (Ghidra decompiles),
`/tmp/funland_text2/` (regenerated text/variant dump — the original
`/tmp/funland_text/` and `/tmp/g9a.txt`–`/tmp/g9d.txt` were lost in VM
replacement #16; their findings are preserved in this report).
Note: the `g9_a.py`–`g9_d.py` runs happened before the replacement; the
findings below re-verify the ones this report depends on (flag write counts
re-run in `g9_m.py`).

## Conventions

- Room written `N/M` (scene/subscene). `VARnn` = decimal byte-var index
  (`0x02003990 + nn`) unless marked `wordVAR`. **Correction (open-questions
  sweep): the award selector is `VAR79` = HEX index `0x79` = 121 decimal
  (RAM `0x02003a09`); all other VAR numbers here are decimal.**
  `FLAGnn` = decimal script flag (`0x03002170 + (nn>>3)`, bit `nn&7`).
- Opcodes: `0x0d` = RELOAD subscene, `0x0e` = LOAD scene, `0x46` = set flag,
  `0x1e` = CALL, `0x1d` = SWITCH, `0x24` = MENU, `0x41` = read tile/NPC
  selector into VAR96. Grants: AddSeeds `0x0804adc8`, RemoveSeeds `0x0804ae88`,
  AddRock `0x0804af40`, AddRocks `0x0804b1e8`, RemoveAcorns `0x0804b2fc`,
  AddAcorns `0x0804b3b4` (all op `0x1c` natives, thumb bit normalised).
- "SWITCH target N" = Nth target (1-based) of the listed SWITCH; the exact
  VAR96 numeric value for a tile selector is NOT pinned by BFS (the SWITCH is
  indexed by the selector, and the walker follows all targets). Handler
  addresses, menu items, and flag sites are the traced facts.
- Resolution-flag quality bar: single op `0x46` write in the whole ROM, never
  cleared — same as Oxnard FLAG235, Arnie FLAG240, and the sibling candidates
  FLAG312 (Pashmina, sole write `0x080951c0`), FLAG326 (Flower Waltz, sole
  write `0x080758e2`), FLAG327 (Moonlight, sole write `0x080aef95`, all
  re-verified in `g9_m.py`). Flags 263/264/265 (global learn-state) and 296
  (treasure hunter) are never used. Rock grants have no per-site flag by
  design (rock_shuffle is a documented no-op) — a rock pile is only
  "resolvable" if its handler sets a flag alongside the grant.

## Verdict table

| Location | Verdict | Mechanism / reason |
|---|---|---|
| Tutorial Sunflower Seeds (Clubhouse) | NO mechanism | Only 10-seed grant is new-game init `0x080daf02`, unreachable from any Clubhouse room |
| Accessory Shop: Pooie Earrings (1/6) | UNRESOLVABLE via flags | Purchase is native-side; ownership is a RAM byte (accessory inventory `0x0201e2b0`), no script flag |
| Condor's Wings (2/7) | RESOLVABLE (candidate) | **FLAG321** `=1` at `0x0805e343`, single-write, never cleared |
| Acorn by Boutique (2/3) | UNRESOLVABLE via flags | Hif-Hif acorn, AddAcorns `0x08059fbe`, no flag in handler |
| Sunflower Dig Spot (2/6) | UNRESOLVABLE (no grant) | Digdig handler only runs the dig animation; no AddSeeds, no flag |
| Great Springs (2/5) | RESOLVABLE (candidate) | **FLAG322** `=1` at `0x0805c32b`, single-write, never cleared (2nd Digdig) |
| Cave Acorn (2/15) | RESOLVABLE (candidate, caveat) | **FLAG189** `=1` at `0x08067761`, single-write, never cleared — but no AddAcorns executes on the first-use path (see §7) |
| Cave Rock Pile (2/8 or 2/23) | UNRESOLVABLE via flags | Both candidate piles grant a random rock with no flag |
| Mine Cart Rock Pile (2/13) | RESOLVABLE (candidate, misnomer) | **FLAG249** `=1` at `0x080656b5`, single-write, never cleared — marks the Putput/oilcan interaction, grants no rock |
| Sunflower Lift Seeds (2/6) | UNRESOLVABLE (no grant) | Hamlift handler is a Pepper cutscene; no AddSeeds, no flag |
| Scoochie Sunflower Seeds (2/6) | UNRESOLVABLE via flags | Grant confirmed (5 seeds) but no flag in handler |
| Seedric's Acorn Trade (2/4) | UNRESOLVABLE via flags | RemoveAcorns `0x0805b2cc` → AddSeeds, no flag in handler |

4 of 12 resolvable as flag candidates (FLAG321, FLAG322, FLAG189, FLAG249),
all needing a user decision in the same class as FLAG312/FLAG326/FLAG327.
8 of 12 unresolvable statically (2 with no grant at all in script).

## 1. Tutorial Sunflower Seeds — NO resolution mechanism

The only 10-seed grant in the ROM is the new-game intro at `0x080daf02`:
MENU `[1,3,2]` at `0x080daf0a` → SWITCH → Digdig branch `0x080daf40`:
CALL `0x084ad707`, wordVAR6=10 at `0x080daf48`, CALL `0x084ab0fe`
(seed setup), TEXT `0x084a42a7`, **AddSeeds at `0x080daf5d`**.
Whole-ROM referrer search for `0x080daf02` returns **zero** script
CALL/JMP/BR/SWITCH referrers — it is entered from ARM/title code, not from
any room script. No Clubhouse room's BFS reachable set contains it (1/0–1/6
reach only: 1/4 gem-polish AddSeeds/AddAcorns `0x080548f5`/`0x080548ff`,
1/5 shared AddSeeds, 1/6 RemoveSeeds `0x08055fff`/`0x080561df`).
There is no script-traced Clubhouse check that grants the tutorial seeds.
The Tutorial region correctly contains only the 4 tutorial word lessons.

## 2. Accessory Shop: Pooie Earrings (1/6) — UNRESOLVABLE via flags

Flow traced (1/6, entry `0x08055bfc`): room dispatch → SWITCH n=5 →
sel 3/5 → CALL `0x084a9eee`, MENU `[1,2,3,4]` → item 1 (Hamha) →
CALL `0x084ad5f5` → CALL `0x084ac444` → NATIVE `0x08013dc0` →
CALL `0x08055e8e` (shop intro) → purchase subroutine `0x08055f41`.

- Shop intro `0x08055e8e`: TEXT `0x084710c0`, BRFLAG flag257 sense=0 →
  `0x08055ec4` (first-visit text `0x084711e8`), **FLAG257=1 at `0x08055eca`
  (sole write in ROM, never cleared)**. FLAG257 is read at `0x08055e9e`
  and `0x08056c9c` — it is a **first-visit flag** ("has heard the shop
  intro"), NOT a purchase flag. It is set before any purchase can happen.
- Purchase subroutine `0x08055f41`: CALL `0x084b5633`, SWITCH, TEXT
  `0x08471120` ("Is [accessory] OK?"), NATIVE `0x08014dfc` (recipe check),
  BR VAR104==1, OP22 recipe check `item_ptr=0x08057074`, then
  **RemoveSeeds at `0x08055fff` / `0x080561df`** (price, two purchase
  paths), NATIVE `0x08014fb8` (craft), TEXT `0x0847117a` ("Voila!").
- Decompiled (Ghidra, `g9_k.py`, literal pools resolved from ROM):
  - `0x08014dfc` = recipe check: loops the 3-entry recipe table at
    `0x084661a4` (stride `0x18`), compares the player's material counts
    (materials array `0x0201c090`) with the required quantities, writes
    can-craft to **byte VAR104** (`0x02003990+0x68`). The script's
    `BR VAR104==1` reads this result.
  - `0x08014e70` = free-slot scan: scans the accessory inventory at
    `0x0201e2b0` (30 bytes) for the first zero byte, writes the slot
    index to **byte VAR422** (`0x02003990+0x1a6`).
  - `0x08014fb8` = craft: reads the selected accessory index from
    wordVAR224 (`0x0201d0b0+0x1c0`), deducts the 3 recipe ingredients
    from the materials array (`0x0201c090` + material index), then
    **stores the accessory index into the accessory inventory byte at
    `0x0201e2b0` + VAR422 (the free slot)**. No script flag is set.
  - `0x08013dc0` = shop setup: zeroes 0x28 words of shop state.
- The Pooie Earrings' accessory index is **41** (f8/fe accessory table
  `0x08465e1c`, index 41 = "pooie earring"/"pooie earrings").
- Verdict: no script flag marks a purchase. The only machine-readable
  purchase marker is the RAM byte in the accessory inventory
  (`0x0201e2b0[0..29]` becoming 41) — a client RAM watch, not a flag.
  Needs live confirmation that the stored index is 41.

## 3. Condor's Wings (2/7) — RESOLVABLE, FLAG321

**Room is 2/7, not 2/8.** BFS from 2/7 entry `0x0805db90` reaches the
handler in 14 steps; BFS from 2/8 entry cannot reach it (negative
control: 2/7 → AddRock `0x0805f4d3` is UNREACHABLE, so the rock pile is
in 2/8 and the event is in 2/7).

- 2/7 entry → OP41 → BR VAR96==4/2/3 → SWITCH n=8 at `0x0805dbc7` →
  8th target `0x0805e026` → CALL `0x084a9eee`, MENU `[1,2,3,4]` →
  SWITCH n=4 at `0x0805e035` → 2nd target `0x0805e336` (menu item 2 =
  **Hif-Hif**).
- Handler `0x0805e336`: CALL `0x084ad707` → CALL `0x084ab77e` (event
  setup) → **FLAG321=1 at `0x0805e343`** → SETVAR var9=2 → CALL
  `0x0804decf` (event-name helper) → CALL `0x084ab7bb` →
  SETVAR var124=2 → CALL `0x0805eb31`.
- The event helper `0x0804decf`: NATIVE `0x08011690`, NATIVE `0x08049470`,
  TEXT `0x0846c99b` ('You got "[fb ff]"!'), CALL `0x0804df2f`
  (SEL=byteVAR9, SWITCH n=10 — var9 selects a post-text action;
  var9=2 → entity-placement fragment at `0x0804df61`).
- FLAG321: **total 1 write (=1 at `0x0805e343`), never cleared**
  (`g9_m.py`). Same quality as FLAG312/326/327.
- Event identity by elimination: the fb event table `0x08465e28` lists
  Condor's Wings (9), Dizzy for You (10), Hidden Riches (11),
  Great Springs (12), Go Ham Rangers (13), Flower Waltz (14), Moonlight
  (15), Monkey Salsa (16), Hamour (17). The event helper's direct
  callers are 2/5 (Great Springs, FLAG322), 2/7 (this one), `0x0808fb9a`
  (scene 4), `0x080c5564`/`0x080c8b69` (scene 6); its `0x0804def2` entry
  is called from 3/6 (Flower Waltz), 5/31 (Moonlight) and `0x080964e8`.
  Condor's Wings is the only Sunny event in the table besides
  Great Springs, and 2/7 is the only other Sunny caller.
- Caveats: (a) the traced trigger word is **Hif-Hif (menu item 2)**,
  not Hamha as the walkthrough says ("Hamha feather") — needs live
  confirmation; (b) the exact fb-index derivation from the setup call
  `0x084ab77e` is unestablished (the index is set by natives
  `0x08049470`/`0x08049400`, which copy 5 operand bytes into the text
  engine's selected-entry struct — decompiled in `g9_h.py`/`g9_k.py`,
  but the operand decoding was not completed).

## 4. Acorn by Boutique (2/3) — UNRESOLVABLE via flags

- 2/3 entry `0x08059ab0` → OP41 → BR VAR96==4/2/3 → SWITCH n=8 at
  `0x08059ae9` → 5th target `0x0805e3a` → CALL `0x084a9eee`,
  MENU `[1,2,3,4]` → SWITCH → 2nd target `0x0805fa1` (Hif-Hif).
- Handler `0x0805fa1`: CALL `0x084ad707`, wordVAR6=1 at `0x08059fa9`,
  CALL `0x084ab228`, CALL `0x084b1c43`, TEXT `0x0846c586`
  ('You got [v2][f6 02]!' = acorn), **AddAcorns at `0x08059fbe`**,
  CALL `0x084ab24d`, SETVAR var12=0, SETVAR var421=2, CALL `0x0805a9c4`.
- No op `0x46` flag anywhere in the handler or in 2/3's reachable flag
  set (FLAG165/472 = Panda bridge, FLAG696/700 = Boutique-exit flow).
  The room has the Boutique exit (LOAD scene 9 at `0x0805a1cc`), which
  is why this acorn is "by Boutique" — by elimination the other acorn
  (2/15) is the Cave Acorn.

## 5. Sunflower Dig Spot (2/6) — UNRESOLVABLE, no grant

- 2/6 entry `0x0805cb2c` → OP41 → BR VAR96==0 → SWITCH n=10 at
  `0x0805cb6a` → 3rd target `0x0805d15f` → CALL `0x084a9eee`,
  MENU `[1,2,3,4]` → SWITCH → 4th target `0x0805cebc` (Digdig).
- Handler `0x0805cebc`: **CALL `0x084ae8c1` → JMP `0x0805cb3b`** (main
  loop). That is the whole handler.
- The dig subroutine `0x084ae8c1`: NATIVE `0x08049ed0`, SEL=byteVAR96,
  SWITCH → CALL `0x084b45f3`/`0x084b45fd` (award-routine flag toggles
  FLAG20/21 — no grant), TEXT `0x0846c6b0` ('[red][fa 04][normal]!' =
  Digdig!), OP41, entity placement, RETURN. It grants nothing and sets
  no flag. Decompiled `0x08049ed0` (`g9_k.py`) does not grant either —
  it reads an interaction-record word field (offset `0x50`, stride
  `0x68`, minus `0x47` = 71, the word-flag base) and writes VAR96 = 1
  or 2 (a word-menu variant selector).
- The only AddSeeds reachable from 2/6 are the Hif-Hif sniff spots
  (random 3-or-5 via `0x084ab0b2` → `0x084aafab`/`0x084aafba`) and the
  Scoochie handler's fixed 5 — none of them is the Digdig spot.
  The walkthrough's "Digdig → Seed Pack" has no traced grant in 2/6.

## 6. Great Springs (2/5) — RESOLVABLE, FLAG322

- 2/5 entry `0x0805b8c0` → OP41 → BR VAR96==4/2/3 → SWITCH n=16 at
  `0x0805b8f7` → 16th target `0x0805be0d` → CALL `0x084a9eee`,
  MENU `[1,2,3,4]` → SWITCH → 4th target `0x0805c1f0` (Digdig) →
  BRFLAG flag426 sense=0 → `0x0805c29a` → CALL `0x084ae8c1` →
  CALL `0x0805c2de` (dig handler).
- Handler `0x0805c2de`, three stages:
  - 1st dig (FLAG426 clear): **FLAG426=1 at `0x0805c2e6`**,
    **FLAG201=1 at `0x0805c2ea`** (Hot Spring Egg item flag — FLAG201
    is `0x9e`+43, item 43 = hot spring egg; it has one clear site at
    `0x080bdd1b`, the standard item-ownership pattern), CALL
    `0x0805c3ec`, SETVAR var9=47, TEXT `0x0846c644`
    ('You got [v2][f6 ff]!').
  - 2nd dig (FLAG426 set, FLAG322 clear): **FLAG322=1 at `0x0805c32b`**,
    CALL `0x0805c3ec`, SETVAR var9=5, CALL `0x0804decf` (event helper
    → 'You got "Great Springs"!'), CALL `0x0805c411`.
  - 3rd+ digs (both set): OP50 rand VAR96 `[0,3)` → random rock/seed
    outcomes (branch at `0x0805c35b`).
- FLAG322: **total 1 write (=1 at `0x0805c32b`), never cleared**.
  FLAG426: also single-write never-cleared, but it is the first-dig
  marker (set with the egg), not the event itself.

## 7. Cave Acorn (2/15) — RESOLVABLE, FLAG189 (with a first-use caveat)

- 2/15 entry `0x08067530` → OP41 → BR VAR96==0 → SWITCH n=4 at
  `0x08067569` → 4th target `0x08067654` → CALL `0x084a9eee`,
  MENU `[1,2,3,4]` → SWITCH → 2nd target `0x0806768e` (Hif-Hif).
- Handler `0x0806768e`: CALL `0x084ad707` → BRFLAG flag189 sense=0 →
  `0x0806771f` (first use; FLAG189 set → JMP `0x08067773` repeat).
  - First use (`0x0806771f`): SETVAR var431=2, wordVAR6=1, var34=0,
    CALL `0x084ab3bf`, NATIVE `0x08049ed0`, SEL=byteVAR96, SWITCH,
    SETVAR var9=35, TEXT `0x0846c644` ('You got [v2][f6 ff]!'),
    **FLAG189=1 at `0x08067761`**, CALL `0x084ab3c4`.
  - Repeat (`0x08067773`): SETVAR var431=2, wordVAR6=1,
    CALL `0x084ab206`, CALL `0x084b1c43`, TEXT `0x0846c586`
    ('You got [v2][f6 02]!'), **AddAcorns at `0x0806778f`**.
- FLAG189: **total 1 write (=1 at `0x08067761`), never cleared**.
- Caveat: **no AddAcorns/AddSeeds native executes in the first-use
  path.** The common pickup preamble/teardown (`0x084ab88a` /
  `0x084ab8cc`) contain only entity/text-placement ops (op `0x0f` /
  `0x10` / `0x3e` / `0x05` / `0x3c`, plus BRFLAG flag347) — no grant.
  Decompiled `0x08049ed0` does not grant (see §5). So FLAG189 marks
  the first Hif-Hif use and the 'You got' text shows, but the acorn
  increment on first use is not script-visible — it may be granted by
  the map-entity system natively. **Live verification required** that
  the acorn count actually increments on first use.
- Related: the same room's Tack-Q handler (menu item 3 → `0x080676b4`:
  BR VAR431>=1 → `0x080676a0` CALL `0x0805f0ec` (Tack-Q roll);
  first time → CALL `0x084adbbe` → SETVAR var431=1, CALL `0x084add24`)
  sets up the spot (var431=1) before Hif-Hif (var431=2). The Hif-Hif
  handler itself does not gate on var431, so Tack-Q is a soft
  prerequisite at most (entity spawn), not a script gate.
- Room identity: 2/15 has no NPC dialogue (only the two 'You got'
  texts) — its identity as a cave is assigned by elimination (2/3 has
  the Boutique exit, so 2/3 = Acorn by Boutique and 2/15 = Cave Acorn),
  not confirmed by dialogue.
- Note: there is a THIRD Sunny Hif-Hif acorn in 2/9 (menu item 2 →
  wordVAR6=1 → CALL `0x08060fef` → CALL `0x084ab15f` acorn helper →
  TEXT `0x0846c593` → AddAcorns `0x084ab19a`), with **no flag**.
  It matches no backlog location (2/9 is the escort room) and is
  unassigned — see open items.

## 8. Cave Rock Pile (2/8 or 2/23) — UNRESOLVABLE via flags

Two cave rock piles, both grant a random rock with no flag:

- **2/8** (damp cave; 'Something smells damp… with a faint aroma of
  hamsters…'): entry `0x0805ec20` → OP41 → BR VAR96==0 → SWITCH n=12
  at `0x0805ec59` → 2nd target `0x0805ee7f` → menu `[1,2,3,4]` →
  SWITCH → 2nd target `0x0805f0ae` (Hif-Hif) → BR wordVAR11>=50 →
  CALL `0x084ad707` → CALL `0x0805f46e` → wordVAR6=1 → CALL
  `0x084ab3bf` → NATIVE `0x08049ed0` → SEL → SWITCH → TEXT
  `0x0846c5b4` ('You got [v2][f6 03]!') → OP50 rand VAR96 `[0,2)` →
  **AddRock type 28 (dinosaur fossil) at `0x0805f4d3`** or
  **type 26 (feather stone) at `0x0805f4df`**. No flag.
- **2/23** (hidden/Rubrub cave; 'find [f6 03] rocks to [word 38]
  Rubrub'): wordVAR6=1 at `0x0806e330`, var34=0, CALL `0x084ab3bf`,
  NATIVE `0x08049ed0`, SEL, SWITCH, TEXT `0x0846c5b4`, OP50 rand
  `[0,2)` → **AddRock type 24 (berry stone) at `0x0806e37c`** or
  **type 29 (glass bead) at `0x0806e388`**, CALL `0x084ab3c4`. No flag.
- Rock types are the u16 operand at site+5, mapped via the f7 gem
  table (`0x08465e10`): 15 sapphire, 22 ham stone, 24 berry stone,
  26 feather stone, 28 dinosaur fossil, 29 glass bead.
- Which of 2/8 vs 2/23 is "the Cave Rock Pile" is not established
  (2/8 is the damp cave, 2/23 the hidden cave) — it does not change
  the verdict, since neither is flagged.
- Adjacent flagged rock piles (NOT the Cave Rock Pile — both Hif-Hif,
  non-cave rooms, and the backlog requirement is Tack-Q):
  - **2/12** (monkey room): sel target 7 of SWITCH n=8 at `0x080636ed`
    → menu item 2 (Hif-Hif) → BRFLAG flag242 sense=1 → `0x08064169`
    → BR wordVAR11>=50 → CALL `0x084ad707` → CALL `0x084aaf33` →
    wordVAR6=1 → TEXT `0x0846c5b4` → **AddRock type 22 (ham stone)
    at `0x08064190`** → CALL `0x084aaf50` → FLAG242=0 →
    **FLAG243=1 at `0x080641ae`** (total 1 write, never cleared).
    FLAG242 is the gate (set at `0x08063ad6` by the monkey request).
    FLAG164=1 at `0x0806415b` (item flag, training seat, sole write)
    is a different handler in the same room.
  - **2/19** (upper peak): SWITCH n=9 → menu item 2 (Hif-Hif) →
    BR wordVAR11<50 → `0x0806ab65` → CALL `0x084ad707` → CALL
    `0x084aaf77` → wordVAR6=1 → TEXT `0x0846c5b4` →
    **AddRock type 15 (sapphire) at `0x0806ab8a`** → CALL `0x084aaf94`
    → **FLAG730=1 at `0x0806aba0`** (total 1 write, never cleared).

## 9. Mine Cart Rock Pile (2/13) — RESOLVABLE, FLAG249 (misnomer)

The mine cart is **not** a rock pile, and the requirement is **not**
Tack-Q. It is a Putput/oilcan interaction, and the three AddRock sites
in 2/13 belong to the shop-boy purchase.

- Mine-cart handler: 2/13 entry `0x08064650` → OP41 → SWITCH n=8 at
  `0x08064689` → 8th target `0x08065678` → handler at `0x08065687`,
  SWITCH n=3 → 1st target `0x0806569a`: BRFLAG flag159 sense=1 →
  `0x080656b5` (oilcan owned) else TEXT `0x08476634` ('The mining car
  is rusted and won't move! And there's nothing to [red][word 3d]
  here…' — word 0x3d = 61 = **Putput**).
- Oilcan branch `0x080656b5`: **FLAG249=1 at `0x080656b5`**,
  wordVAR34=136/35=112/36=176/37=112, var225=2, var226=2, CALL
  `0x084acca7`, entity placement, CALL `0x084b1c32`, TEXT `0x0847667f`
  ('You [red][word 3d][normal] the [f6 05].' = 'You Putput the
  sunflower seed.'). **No AddRock, no AddSeeds, no RemoveSeeds.**
- FLAG249: **total 1 write (=1 at `0x080656b5`), never cleared**.
  FLAG159 (the gate) is the Oilcan ownership flag (`0x9e`+1, item 1 =
  oilcan): sole write at `0x0805fafb` in 2/8, never cleared.
- The 2/13 AddRock sites (types 29/28/24 at `0x080659fb` /
  `0x08065a03` / `0x08065a0b`) are the **shop-boy's mysterious-rock
  purchase**: MENU `[175,174]` → item 175 → price wordVAR6=19/20
  (FLAG708 haggle) → FLAG262=1 at `0x08064e72` (single-write,
  never cleared — a purchase marker for this shop) → FLAG684=1 →
  TEXT `0x08475e2e` ('Thanks, pals! Here you go!') → CALL `0x084aaf77`
  → TEXT `0x08475e49` ('You got a [f6 03]!…') → CALL `0x080659de`
  (random-rock sub: OP50 rand `[1,5)` → one of the three AddRock
  sites, weighted 2:1:1). The same purchase exists in 2/9 (two
  handlers at `0x0805fbd2` / `0x0805fe72`, texts `0x0847498c` /
  `0x084749bb` 'You got a mysterious rock!'), also flagless apart
  from the shared FLAG684/708 toggles (FLAG684: 28 writes).
- Verdict: FLAG249 marks the mine-cart oiling interaction. If the AP
  check is "the mine-cart interaction", FLAG249 works. If it is "get a
  rock from the mine cart", no such grant exists in script — the
  walkthrough conflated the mine cart with the shop-boy rock purchase
  in the same room.

## 10. Sunflower Lift Seeds (2/6) — UNRESOLVABLE, no grant

- 2/6 main-loop SWITCH n=10 at `0x0805cb6a` → 7th target `0x0805d409`
  → CALL `0x084a9eee`, MENU `[1,2,3,4,10,12,0]` → SWITCH n=7 →
  6th target `0x0805d497` (Hamlift, word 12).
- Handler `0x0805d497`: wordVAR34=80/35=160/36=120/37=160, var225=2,
  var226=2, CALL `0x084acb3c`, CALL `0x084b1b9a`, TEXT `0x0846c6f8`
  ('[red][fa 0c][normal]!' = Hamlift!), CALL `0x084aee19`, Pepper's
  story (TEXT `0x08473af9` 'Pepper! Nice to see you!',
  `0x08473b12`, `0x08473b54` 'It's…it's Oxnard… He doesn't like me
  anymore…', `0x08473b9b`, `0x08473beb`), yes/no MENU `[7,8]`,
  SETVAR var126=2, CALL `0x0805dacb` (entity placement, no grant),
  CALL `0x084aee72` (entity placement, no grant), JMP main loop.
- No AddSeeds, no flag anywhere in the handler. The Hamlift
  interaction exists (lift Hamtaro up to Pepper on the sunflower)
  but yields no seeds.

## 11. Scoochie Sunflower Seeds (2/6) — UNRESOLVABLE via flags

- 2/6 main-loop SWITCH n=10 at `0x0805cb6a` → 4th target `0x0805d18f`
  → CALL `0x084a9eee`, MENU `[1,2,3,4,9]` → SWITCH n=5 → 5th target
  `0x0805d255` (Scoochie, word 9).
- Handler `0x0805d255`: CALL `0x084b1b7c`, TEXT `0x0846c6dd`
  ('[red][fa 09][normal]…' = Scoochie…), climb cutscene
  (wordVAR34=24/35=160, NATIVE `0x08049e10`, FLAG23=1 at `0x0805d292`
  — FLAG23 has **33 writes** ROM-wide, a stage flag, not a resolution
  flag), then **wordVAR6=5 at `0x0805d3fa`** → CALL `0x0805d83d` →
  CALL `0x084aafab` → AddSeeds (`0x084aafd4`, 5 seeds, plural text
  `0x0846c565`). Grant confirmed.
- No single-write flag in the handler or its reachable set (the
  reachable flags are FLAG23/233/234/704/705/706/8/274/490/20/21 —
  all multi-write stage/award flags).

## 12. Seedric's Acorn Trade (2/4) — UNRESOLVABLE via flags

- 2/4 entry `0x0805aa50` → OP41 → BR VAR96==4/2/3 → SWITCH n=10 at
  `0x0805aa82` → 5th target `0x0805ada2` → CALL `0x084a9eee`,
  MENU `[1,2,3,4]` → SWITCH → 2nd target `0x0805af8d` (Hif-Hif) →
  CALL `0x084ad72d` → CALL `0x084ac612` → BR VAR109==2 →
  CALL `0x0805b398` → CALL `0x0805b389` → BR wordVAR10>=1 →
  CALL `0x0805b3a7` → MENU `[7,8]` → 1st target `0x0805afec`
  (item 7) → CALL `0x084aebb4` → CALL `0x0805b26c` →
  **RemoveAcorns at `0x0805b2cc`** (sole RemoveAcorns site in the
  ROM) → … → NATIVE `0x08015ebc` → CALL `0x084aafab` (seed helper)
  → AddSeeds.
- No op `0x46` flag anywhere in the trade handler. The trade is a
  fungible exchange (1 acorn out, N seeds in) with no marker.
- Not the trade: the 2/4 Digdig→5 seeds handler (menu item 4 →
  `0x0805b151`: FLAG697=1 at `0x0805b159`, CALL `0x084ae6de`,
  wordVAR6=5, seed helper) is a separate repeatable dig spot;
  FLAG697 has 6 writes (3 set / 3 clear) and is not a resolution flag.

## Room-graph gaps filled (only where they block a verdict)

- **2/6 sunflower field** (entry `0x0805cb2c`): main-loop SWITCH n=10
  at `0x0805cb6a` → targets `0x0805cec6` (item checks, OP22
  `0x080574e4`), `0x0805cf91` (item checks), `0x0805d15f` (4-word menu:
  Digdig → `0x0805cebc`), `0x0805d18f` (5-word menu `[1,2,3,4,9]`:
  Scoochie → `0x0805d255`; Tack-Q → `0x0805d1b9` roll), `0x0805d753`
  (Hif-Hif → random 3/5 seeds via `0x084ab0b2`), `0x0805d7ae`
  (Hif-Hif → random 3/5 seeds), `0x0805d409` (7-word menu
  `[1,2,3,4,10,12,0]`: Lookie(10) → `0x0805d47b`, Hamlift(12) →
  `0x0805d497`), `0x0805d5f8` (6-word menu `[1,2,3,4,45,0]`:
  Bluhoo(45) → `0x0805d687`), `0x0805d09b` (menu; Hif-Hif →
  `0x0805d0c1`), `0x0805d716` (menu; Tack-Q → `0x0805d73c`).
  Shared word handlers: Hamha → CALL `0x084ad5f5`, Hif-Hif →
  CALL `0x084ad6a0`, Tack-Q → CALL `0x084ad8bc`, Digdig →
  CALL `0x084ae8c1` (all at `0x0805ce9e`–`0x0805cebc`).
- **2/7** (entry `0x0805db90`): main-loop SWITCH n=8 at `0x0805dbc7`
  → 8th target `0x0805e026` is the Condor event menu (§3). 2/7 is
  Arnie's little brother's room; the condor event lives here, not 2/8.
- **2/8** (entry `0x0805ec20`): main-loop SWITCH n=12 at `0x0805ec59`;
  rock pile via 2nd target `0x0805ee7f` → Hif-Hif → `0x0805f46e`
  (§8). Oilcan pickup: FLAG159 sole write at `0x0805fafb`.
  Menu targets: Hamha → `0x0805ef47`, Hif-Hif → `0x0805f044`,
  Tack-Q → `0x0805f0d9` (roll via `0x0805f0ec`), Digdig →
  `0x0805f211` (CALL `0x084ae8c1`).
- **2/15** (entry `0x08067530`): main-loop SWITCH n=4 at `0x08067569`
  → 4th target `0x08067654` is the acorn menu (§7); Tack-Q setup at
  menu item 3 (`0x080676b4` → var431=1). No NPC dialogue in the room.
- **2/13** (entry `0x08064650`): main-loop SWITCH n=8 at `0x08064689`;
  8th target → mine-cart handler `0x08065687` (§9); 6th target
  `0x080654c3` → shop menu (6-word `[1,2,3,4,7,8]`, item 5 →
  `0x080655ec` → purchase flow). Shop-boy texts `0x08475e2e` /
  `0x08475e49` / `0x08476051` ([f1 01] = 'tear source', 5 seeds) /
  `0x084760bb` ([f6 04], 10 seeds, 'to soothe little ones') /
  `0x0847622b` ('You got a [f1 01]! …It stings a little bit…').
- **2/12** (entry `0x080636b4`): rock pile §8; FLAG164 (training
  seat) at `0x0806415b`; FLAG242 gate (set `0x08063ad6`).
- **2/19** (entry `0x0806a400`): rock pile §8 (FLAG730); seed spot
  at `0x0806aba9`: CALL `0x084ad707` → FLAG723=1 → BRFLAG flag722 →
  wordVAR6=5 → seed helper → **FLAG722=1 at `0x0806abc7`**
  (single-write, never cleared); repeat use → CALL `0x084ab0d8`
  (random 3/5 seeds). Same pattern in 2/18: Hif-Hif → FLAG724=1 →
  BRFLAG flag721 → **FLAG721=1 at `0x08069d9c`** (single-write,
  never cleared) → wordVAR6=5 → seed helper; repeat → random 3/5.
  FLAG721/722 are first-time-bonus flags on repeatable sniff spots —
  not backlog locations, but available markers if the coordinator
  maps them.
- **2/9** (entry `0x0805f730`): escort room; Hif-Hif acorn (§7 note);
  two mysterious-rock shop handlers (§9). **2/3** (§4) and **2/4**
  (§12) dispatch traced in full above.

## Shared mechanisms (for the integrator)

- **Seed helper** (shared, `0x084aaf99`): NATIVE `0x08049ed0`,
  SEL=byteVAR96, SWITCH n=2 → `0x084aafab`/`0x084aafba` → CALL
  `0x084ab0fe` (setup) → CALL `0x084b1c43`/`0x084b1c54` (text variant)
  → BR wordVAR6==1 → TEXT `0x0846c558` (singular) / `0x0846c565`
  (plural) → AddSeeds `0x084aafd4`/`0x084aafe4`. Random-quantity
  variants at `0x084ab08c` / `0x084ab0b2` / `0x084ab0d8`
  (OP50 rand `[0,2)` → wordVAR6=3 or 5). Callers set wordVAR6 first.
  Every seed grant in Sunny/Clubhouse funnels through this helper —
  that is why fungible seed spots cannot be told apart by flags.
- **Acorn helper** (`0x084ab15f`): NATIVE `0x08049ed0`, SEL, SWITCH →
  CALL `0x084ab206` → CALL `0x084b1c43`/`0x084b1c54` → TEXT
  `0x0846c593` (wordVAR6>1) / `0x0846c586` (=1) → AddAcorns
  `0x084ab19a`/`0x084ab1aa`. Used by 2/9 only in Sunny.
- **Pickup setup/teardown** (`0x084ab3bf` / `0x084ab3c4`): JMP stubs
  into the common preamble `0x084ab88a` / teardown `0x084ab8cc`
  (entity/text placement only, BRFLAG flag347) — they do NOT grant.
  Inline AddRock/AddAcorns/AddSeeds natives after the TEXT are the
  actual grants.
- **Event helper** (`0x0804decf`): shows 'You got "[fb ff]"!' then
  SEL=byteVAR9 + SWITCH n=10 (post-text action; var9=2 → entity
  fragment, var9=5 → no-op). Callers: 2/5 (Great Springs),
  2/7 (Condor), `0x0808fb9a` (scene 4), `0x080c5564`/`0x080c8b69`
  (scene 6); entry `0x0804def2` called from 3/6 (Flower Waltz),
  5/31 (Moonlight), `0x080964e8`.
- **Dig subroutine** (`0x084ae8c1`): animation + 'Digdig!' text only;
  the result is the caller's business (2/5 sets flags; 2/6 sets
  nothing).
- **NATIVE `0x08049ed0`** (decompiled): reads an interaction-record
  word field (offset `0x50`, stride `0x68`, minus `0x47`=71) and
  writes VAR96 = 1 or 2. It does NOT grant. This is what makes the
  2/15 first-use acorn path grantless in script (§7 caveat).
- **Text tables** (decoded `0x08465df8` f6 currency: 1 sunflower seed,
  2 acorn, 3 rock, 4/5/6 sunflower seed; `0x08465e04` f6 items, 49
  entries, 44 hot spring egg, 45 Love Shot; `0x08465e1c` f8
  accessories, 41 pooie earring; `0x08465e28` fb events, 9 Condor's
  Wings, 12 Great Springs; `0x08465e10` f7 gems for rock types).

## Open items / live verification needed

1. **Condor's Wings**: confirm live that the 2/7 event displays
   "Condor's Wings" (fb-index derivation unestablished) and that the
   trigger word is Hif-Hif, not Hamha as the walkthrough says.
2. **Cave Acorn (2/15)**: confirm live that the acorn count increments
   on the FIRST Hif-Hif use (FLAG189 sets, text shows, but no script
   grant executes on that path).
3. **Mine Cart (2/13)**: confirm live that FLAG249 sets when the
   Oilcan is used on the cart, and that no rock is granted; decide
   whether the AP check is the interaction (FLAG249 works) or a rock
   (no mechanism).
4. **Pooie Earrings**: confirm live that the accessory inventory byte
   (`0x0201e2b0` + slot) becomes 41 on purchase, if a RAM watch is
   pursued instead of a flag.
5. **Scoochie (2/6)**: confirm live the 5-seed grant (script says yes;
   no flag to watch).
6. **2/9 acorn** (third Sunny Hif-Hif acorn, no flag): which
   `locations.json` check is it, if any? It is not one of the 12
   backlog items as named; the coordinator should check whether it
   is a separate removed location or a duplicate of the 2/3/2/15
   acorns.
7. **Cave Rock Pile**: 2/8 vs 2/23 assignment is open (both
   unflagged, so it does not change the verdict).
8. **User decisions needed** (same class as FLAG312/FLAG326/FLAG327):
   adopt FLAG321 (Condor's Wings), FLAG322 (Great Springs),
   FLAG189 (Cave Acorn), FLAG249 (Mine Cart) as resolution flags, or
   leave those 4 locations unresolvable. FLAG243 (2/12 rock),
   FLAG730 (2/19 rock), FLAG721/722 (2/18/2/19 sniff spots),
   FLAG262 (2/13 shop purchase) are verified single-write flags
   available if the coordinator maps them to locations.
9. **Not re-verified here**: the `g9_a.py`–`g9_d.py` outputs were lost
   in VM replacement #16; the room-entry table (1/0–1/6, 2/0–2/24)
   and the whole-ROM grant census are quoted from the session record
   of those runs. The flag write counts that the verdicts depend on
   were re-run and verified in `g9_m.py`.
