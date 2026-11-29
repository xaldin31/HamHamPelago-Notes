# Static completion — Hamtaro: Ham-Ham Heartbreak (2026-11-05)

**Date:** 2026-11-05 (evening/night) · **Scope:** static only (Ghidra 12.1 + PyGhidra,
hamtools `events.walk`, selective make-func, never full auto-analysis, never Gradle).
No emulator, no BizHawk, no live game state touched. Nothing written to the repo
`xaldin31/HamHamPelago`.
**ROM:** `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3)

## Passes consolidated here

| Pass | Report | Lines/scripts |
|---|---|---|
| Ghidra pass 1 (scene map, batch rocks, script engine) | `ghidra_pass_2026-11-05.md` | — |
| Ghidra pass 2 (4/5, 4/6, 4/12, area flags, op 0x50, 5/33) | `ghidra_pass2_2026-11-05.md` | `g4_a.py`–`g4_d.py` |
| Fun Land (scene 3) | `funland_static_2026-11-05.md` | 726 lines, `g5_a.py`–`g5_o.py` |
| Boo Manor (scene 5) | `boo_static_2026-11-05.md` | 319 lines, `g6_a.py`–`g6_j.py` |
| Wild Woods (scene 6) | `wild_static_2026-11-05.md` | 647 lines, `g7_a.py`–`g7_j.py` |
| Hula Island + Spat Tower (scene 4 subscenes + scene 7) | `hula_spat_static_2026-11-05.md` | 1039 lines, `g8_a.py`–`g8_r.py` |
| Clubhouse + Sunny Peak backlog (scenes 1+2) | `clubhouse_sunny_backlog_2026-11-05.md` | ~31 KB, `g9_a.py`–`g9_m.py` |
| Open-questions sweep (10 questions) | `open_questions_sweep_2026-11-05.md` | 612+ lines, `g10_common.py` + `g10_a.py`–`g10_j.py` |

Earlier static work (2026-10-31–11-05, live-verified where noted) is in
`mapping_progress_2026-10-31.md`, `sandy_bay_report.md`, `sel7_trigger_report.md`,
`s42_progression_report.md`, `flag169_2item_report.md`, `flag408_prereq_report.md`.

**Conventions (all passes):** `N/M` = scene/subscene. `VARnn` = byte var nn
(**decimal** index, RAM `0x02003990 + nn`) **except VAR79 = HEX index 0x79 =
121 decimal (RAM `0x02003a09`), the award selector** — the numbering correction
from the open-questions sweep; earlier prose used "VAR79" for the hex index.
Flags are decimal throughout: `FLAGnn` = script flag nn
(RAM `0x03002170 + (nn>>3)`, bit `nn&7`). Op `0x0d` = RELOAD subscene,
`0x0e` = LOAD scene, `0x46` = set flag, `0x1e` = CALL, `0x1d` = SWITCH,
`0x24` = MENU, `0x41` = read tile/NPC selector into VAR96.
Resolution-flag quality bar: **single op-0x46 write in the whole ROM, never
cleared** (same as Oxnard 235, Arnie 240). Never use flags 263/264/265 (global
learn-state) or 296 (treasure hunter) as resolution flags. Rock grants have no
per-site flag (rock_shuffle is a documented no-op) — a rock pile is only
"resolvable" if its handler sets a flag alongside the grant.

## 1. Area-flag identity (settled)

64 Clubhouse, 65 Sunny Peak, 66 Fun Land, 67 Sandy Bay, 68 Boo Manor,
69 Wild Woods, 70 Spat Tower, **71 = post-game/8th-area marker** (pending 391
promotes to 71 via `0x08032b3c`; world-map 10/1 reads FLAG71; only 7 cursor
destinations, so its in-game meaning is most likely post-game — hypothesis).
Flag 71 stays read-only for AP. Pending flags 384–391 promote to area flags
64–70 (388→68 Boo, 389→69 Wild, 390→70 Spat). World-map cursor = byte var 108,
cursor N → scene N, dispatch at `0x080cffa5`. **Hula Island is NOT a world-map
destination** (7 destinations only) — it lives inside scene 4 (Sandy Bay) as
subscenes 4/8 (dock), 4/10 (plaza), 4/11 (lobby), 4/13 (contest hall), 4/14
(green room). Scene 8 = stub alias of scene 0. Scene 9 = Boutique Ham.

## 2. Couple award triggers (all 12, static)

| Couple | Sel | Room | Trigger | Clean resolution flag? |
|---|---|---|---|---|
| 1 Oxnard/Pepper | 1 | 2/10 | — | **FLAG235** (sole write `0x080592fd`, never cleared) |
| 2 Arnie | 2 | 2/10 | — | **FLAG240** (sole write `0x0806219c`, never cleared) |
| 3 Hamlift Duo | 3 | — | — | none known |
| 4 Seamore/Barrette | 4 | 4/5 | Entry cutscene, gated VAR133==3 (FLAG427 single-write, Clubhouse panic stage) | none (shared FLAG258/FLAG234) |
| 5 Pashmina/Penelope | 5 | 4/12 | Fall-through from `0x08094d41` cutscene (menu item 5 = Tuggie, word 44) | **FLAG312 candidate** (sole write `0x080951c0`) |
| 6 Sea Captain | 6 | 4/6 | Entry cutscene, gated VAR137==5 (set in a 4/4 farewell cutscene) | none (shared FLAG258/FLAG234) |
| 7 Robot/Inventor | 11 | 3/17 | NPC/menu: 6-item menu → Scrub-E → binding gate VAR144==5 | none (FLAG388 is Boo pending area flag, not couple-specific) |
| 8 Sandy/Maxwell | 8 | 3/12 | Entry cutscene, gated VAR167==5 (set in 3/9) | none |
| 9 Blue Tail/Shy Girl | 7 | 4/1 | Entry cutscene, phase C (VAR416==4) | none (FLAG258 shared) |
| 10 Strong Couple | 12 | 5/14 | NPC/menu, VAR151 stage machine, Libert-T menu item | none (FLAG356 stage-2 only) |
| 11 Go-P/Closet Girl | 15 | 5/3 | Entry cutscene, gated FLAG676=1 (arrived from 5/7) AND VAR148==2 (5/7 dresser-quiz top tier; chain 5/33 Silver Card → 5/7 quiz → re-enter 5/3) | none |
| 12 Howdy/Dexter | 14 | 5/16 | NPC/menu, Jamout on piano, needs FLAG327 (Moonlight won) AND VAR158==4 | none |

Non-AP selectors that also fire awards: 9 in 3/14 (Luck-E coupled, pair open),
10 in 3/7, 13 in 3/11 (Hardihar coupled), 16 in 6/9 (village wedding, VAR61==5),
17 in 6/6 (Inventor + wife), 18 in 6/18 (Monkey + Bog). None is one of AP's 12.

**Verdict:** only Oxnard (235) and Arnie (240) have clean resolution flags, plus
the FLAG312 candidate for Pashmina. All other couples are selector + loves
increment only. Couple 9 fired live 2026-11-05 via a test-only trigger
(slot 4, md5 `aebfcac1`).

## 3. Backlog overworld locations — verdicts (50 total)

### 3.1 Resolvable as flag candidates (10) — all need a user decision

| Flag | Location | Site | Caveat |
|---|---|---|---|
| **FLAG312** | Couple 5 Pashmina (not backlog — couple flag) | `0x080951c0` (4/12 award) | — |
| **FLAG326** | Flower Waltz (513, Fun Land) | `0x080758e2` | Tic Tack-Q perfect score (VAR450==8) |
| **FLAG327** | Moonlight (582, Boo) | `0x080aef95` | 5/31 piano-quiz win (4/4) before Ham-Jam grant |
| **FLAG324** | Dizzy for You (448, Hula) | `0x08096504` (4/13) | — |
| **FLAG449** | Entrance Acorn (704, Spat) | `0x080c7af4` (7/1) | Only other write is a provably dead clear `@0x080c6db6` |
| **FLAG470** | Left Rubble Pile (705, Spat) | `0x080caace` (7/3) | Left/right assignment OPEN (sel 12 = 470, sel 13 = 471) |
| **FLAG471** | Right Rubble Pile (706, Spat) | `0x080caafe` (7/3) | Same as above; 25 seeds first / 5 repeat |
| **FLAG321** | Condor's Wings (Sunny 2/7) | `0x0805e343` | — |
| **FLAG322** | Great Springs (Sunny 2/5) | `0x0805c32b` | 2nd Digdig |
| **FLAG189** | Cave Acorn (Sunny 2/15) | `0x08067761` | No AddAcorns executes on the first-use path (live check needed) |
| **FLAG249** | Mine Cart Rock Pile (Sunny 2/13) | `0x080656b5` | Misnomer: marks the Putput/oilcan interaction, grants no rock |

### 3.2 Unresolvable statically (40)

- **Fun Land (5 of 6):** Go Ham Rangers (514, FLAG684 toggle 28 writes),
  Roller Coaster Dig Seeds (516, zero AddSeeds calls in ROM),
  Green Ham Acorn (517, zero acorn-grant calls; FLAG368/430 unestablished),
  Carnival Acorn Prize (518, native-only), Digdig It Rock Prize (519, rock no-op).
- **Boo Manor (7 of 8):** Five Rocks (583, inside FLAG389 cutscene),
  Coffin Acorn (584, random tier), Rose Seeds (585, Hif-hif sniff random),
  Closet Game Seeds (586, 7-tier drawer dispatch), Rug Seeds (587, FLAG695
  shared 13 writes), Mirror Ghost Rematch Seeds (588, shared VAR450 counter),
  Cave Rock Pile (589, rock no-op).
- **Wild Woods (4 of 4):** all unresolvable statically.
- **Hula Island (4 of 5):** Class B Rock Prize (450, AddRock type 16, no flag),
  Class A Rock Prize (451, AddRock type 9, no flag),
  Dance Seeds (452, 10 first / 3 repeat, no flag),
  Dock Sunflower Seeds (453, 3-or-5 random, FLAG700 shared + cleared on entry).
- **Spat Tower (2 of 5):** Dresser Seeds (707, no grant/handler in scene 7),
  Cave Rock Pile (708, no AddRock anywhere in scene 7).
- **Clubhouse + Sunny Peak (8 of 12):** Tutorial Sunflower Seeds (no mechanism —
  only grant is new-game init `0x080daf02`, unreachable from any Clubhouse room),
  Accessory Shop Pooie Earrings (native-side; ownership is a RAM byte
  `0x0201e2b0`, no script flag), Acorn by Boutique (2/3, no flag),
  Sunflower Dig Spot (2/6, no grant), Cave Rock Pile (2/8 or 2/23, random rock,
  no flag), Sunflower Lift Seeds (2/6, no grant), Scoochie Sunflower Seeds
  (2/6, 5-seed grant confirmed, no flag), Seedric's Acorn Trade (2/4, no flag).
- **Sandy Bay (10):** no consolidated per-location flag-verdict table exists in
  these passes (room graph traced; per-location verdicts not consolidated) —
  see §6 item 8.

### 3.3 Corrections to earlier premises (traced)

- Slingshot flag is **196, not 192** (FLAG196=1 at `0x080b57c5`, 6/6, sole write;
  FLAG192's only site is the hint chain). Quest: Rubber Band FLAG195 +
  Forked Branch FLAG200 → Putput menu grants Slingshot FLAG196.
- **Forked Branch discrepancy (open, do NOT silently correct):** its only grant
  is via a 4-item menu item 2 = Hif-hif, but `locations.json` says Heyhoo is
  required. Needs live verification.
- **FLAG390 confirmed** (sole `=1` at `0x080c103e`, never cleared) but its entry
  is unestablished — the Spat-costume cutscene fragment has no script referrer,
  no data pointer, no literal-pool entry; likely a native callback (6/14 cblist,
  20 functions, not yet examined).
- Op 0x0d = RELOAD, op 0x0e = LOAD scene (mapping doc had them swapped).
  Op 0x0e operand 10 IS a world-map load. Op 0x20's interaction-record pointer
  is at +0x0e, not +1. Op 0x50 = var = Util_RandomRange(lo, hi).
- Flag 296 = treasure-hunter marker (Sandy 4/6), NOT Jar Trade. Flags 263/264/265
  are global learn-state flags, never location flags.
- Batch rocks solved: `Event_AddRocksAnimated` (`0x0804b1e8`) reads types from
  word vars 34+ (base `0x0201d0b0`), count from word var 6.
- The `0x080507c4` chain is a HINT system, not travel code; real travel dispatch
  is scene-10 code at `0x080cffa5`.

## 4. Routes (traced)

- **Hula Island:** Sandy pier 4/4 → Hula dock 4/8 by boat (captain's sail
  dialogue, sel 8 handler `@0x0808b0c5`: Hamha → Yep-P → RELOAD 8). Chain:
  4/8 → RELOAD 9 → 4/9 → RELOAD 10 → 4/10 → RELOAD 11/13 → 4/11/4/13;
  4/11 → RELOAD 14 → 4/14; 4/14 → RELOAD 13 → 4/13. Return: 4/8 → RELOAD 4.
  **Open:** whether the captain's sail option is itself gated on the Sea
  Captain reunion (no gate found inside the handler; the AP Access item is
  the logic gate).
- **Spat Tower:** Wild Woods 6/6 → LOAD scene 7. 7/1 → RELOAD 2 → 7/2 →
  RELOAD 3 → 7/3 → RELOAD 2 → 7/2 (back). 7/0 router reaches 1, 2, 3, 7.
  7/1, 7/2, 7/3 all LOAD scene 9 (Boutique).
- **Fun Land:** 23 subscenes; hubs 3/3, 3/9, 3/14, 3/1; 3/0 is a VAR15 router.
  Shared exit menu `0x0806f3b1` (VAR96=1 → LOAD scene 3 hub, =2 → CALL
  `0x0804e2fc`, =3 cancel, =4 → LOAD scene 10 world map). **No LOAD scene 5
  anywhere in scene 3 — no direct Fun→Boo exit** (via world map). Exit-menu
  item 95 / `0x0804e2fc` inferred Boutique Ham — **unconfirmed**.
- **Sandy Bay:** 20 subscenes; exits traced (see `sandy_bay_report.md`).
  4/18, 4/19 share the stub entry `0x0804d420` (LOAD scene 10 only).

## 5. defeat_spat — static verdict

**No script flag marks the victory.** FLAG202 = Love Shot acquisition
(pre-fight, set when obtained, `@0x08053066`). FLAG134 = Pooie word flag
(zero script writes, set natively, injectable/false-fires). FLAG400 = epilogue
(3 writers: `0x0804d98a`, `0x080530c9`, `0x080ca9f8`). **Do not ship any of
these as a detector.**
Best static marker: **VAR209 2→3 at `0x080ca932`**, set at the end of the
defeat cutscene (after the Pooie lesson and the "saved love" text) — but it is
a byte var, not a flag, and a RAM write could set it. Whether it can serve as
a detector depends entirely on live evidence (see §6 item 1).
**Interim: defeat_spat stays on the logic Victory proxy.**

## 6. Where static ends — dynamic work required

1. **defeat_spat live RAM diff** around a natural final fight: whether VAR209
   2→3 is the completion transition and when it flips vs the final blow; whether
   any other persistent byte changes and survives save/reload; whether VAR209==3
   is reachable without the fight (injectability); negative controls (enter 7/3
   without fighting, lose the fight, disconnect/reconnect during the fight,
   re-enter after the epilogue); sampling points (before final blow, after
   cutscene starts, after VAR209=3, after epilogue, after save/load); whether
   the Haminator fight has any HP/counter in entity RAM.
2. **Input fix (D-pad)** — blocks ALL live work. Hamtaro cannot move by any
   tested method (Tab+direction, joypad.set, Virtual Pad, IJKL rebind, fresh
   Xvfb). Mode-bit-3 force makes the tile selector read correctly (sel=4 at
   (2,35)) but the exit dispatch needs a genuine walking step (VAR96 stays 0).
3. **Fun Land live verification:** couple-7 menu path, couple-8 entry cutscene,
   Flower Waltz prize (FLAG326), green-hamster acorn identity, exit-menu
   item 95 identity.
4. **Boo Manor live verification:** couples 10/11/12 triggers, Moonlight prize
   (FLAG327).
5. **Wild Woods live verification:** Forked Branch Hif-hif vs Heyhoo discrepancy,
   Slingshot quest, FLAG390 fragment entry.
6. **Hula/Spat live verification:** rubble-pile left/right assignment,
   rubble-pile word requirement (guide says Stickie, trace says Hif-hif),
   Dresser Seeds mechanism, Cave Rock Pile mechanism, captain's sail gate,
   4/8→4/4 return trigger, contest-entry dance step (VAR41=3 stamp trigger),
   Pooie lesson runtime path, FLAG202 subroutine entry, Dock Seeds
   repeatability, 7/1 acorn tile identity.
7. **Clubhouse/Sunny live verification:** Condor's Wings display + trigger word
   (Hif-Hif vs Hamha), Cave Acorn first-use grant, Mine Cart FLAG249 + no rock,
   Pooie Earrings RAM byte (`0x0201e2b0` + slot → 41), Scoochie grant,
   2/9 acorn identity (which `locations.json` check is it, if any).
8. **Sandy Bay backlog verdict table:** the 10 Sandy Bay backlog locations still
   need a consolidated per-location flag verdict (room graph is traced; the
   verdict table was not produced by these passes).
9. **Live confirmation of each flag candidate** (§3.1) before any repo write —
   a live capture confirming the flag sets on the actual pickup/award.
10. **Client verification (live):** reunite to exactly required_couples (<12,
    once + reconnect resend), shuffled-mode negative control,
    disconnect/reconnect test, natural Spat fight.
11. **Open questions that survived static:** exit-menu item 95 / `0x0804e2fc`
    identity (strong circumstantial case for Boutique Ham, unconfirmed);
    FLAG390 fragment entry; the 2/9 acorn; sel-9 in 3/14 (which pair);
    9/1 room identity (locked door, trapped voice, digging sounds).

## 7. Decisions needed (user)

All in the same class as FLAG312 (decision h, pending since 2026-11-05):
adopt each flag as a resolution flag in `data/couples.json` / `data/locations.json`,
or leave the location unresolvable. None is applied. **FLAG312 (couple 5
Pashmina) is already pending — not re-asked here.** The other ten are new:
FLAG326 (Flower Waltz), FLAG327 (Moonlight), FLAG324 (Dizzy for You),
FLAG449 (Entrance Acorn, caveat), FLAG470/FLAG471 (rubble piles, left/right open),
FLAG321 (Condor's Wings), FLAG322 (Great Springs), FLAG189 (Cave Acorn, caveat),
FLAG249 (Mine Cart, misnomer).

## 8. What static analysis established for the world

- Runtime pool stays 135 checks (86 words + 12 couples + 37 flagged overworld)
  until flag decisions are made; the 50 backlog locations stay out of the pool.
- If all 11 flag decisions are approved, 10 backlog locations re-enter the pool
  (plus couple 5 gains a resolution flag) — pool would become 145 checks.
- All 86 word lessons are ungated by design (no lesson gates encoded); the
  lesson-prerequisite traces (Lovedove, Liber-T, Hamlift, etc.) are documented
  but not encoded as AP logic.
- Area unlocks as Access items (7 progression items) are logic-only; the
  in-game gates (flag 67 for Sandy, FLAG386 for Fun, etc.) are not client logic.
