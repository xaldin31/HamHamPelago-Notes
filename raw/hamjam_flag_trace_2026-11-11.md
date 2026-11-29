# Ham-Jam flag trace — Go Ham Rangers / Monkey Salsa / Hamour (2026-11-11)

**Question (from the walkthrough gap audit, `walkthrough_gap_audit_2026-11-11.md` §2.4):**
three Ham-Jams were not reportable checks — Go Ham Rangers (id 514, in
`locations.json` but unflagged), Monkey Salsa and Hamour (not in
`locations.json` at all). If each has a sole-write, never-cleared
resolution flag set by its grant, the reportable pool grows 149 → 152.

**Verdict: ALL THREE ARE FLAGGABLE.** Each has exactly one `=1` write in
the whole ROM, never cleared, set immediately beside the shared Ham-Jam
grant call with the correct song number in var9. This meets the same
resolution-flag bar as the six already-flagged Ham-Jams
(FLAG321/322/323/324/326/327).

**Method:** static only, read-only ROM. ROM byte scan for the flag-set
script op (`0x46 <flag u16 LE> 0x01`, verified against the four known
sites: FLAG321 `0x0805e343`, FLAG322 `0x0805c32b`, FLAG326 `0x080758e2`,
FLAG327 `0x080aef95`), then `hamtools`/`g11_lib` linear decode of each
site, text decode of the surrounding dialogue, and dispatch tracing
(SWITCH target tables + scene sub-arrays) to pin the room. Probes:
`/tmp/hj_a.py` … `/tmp/hj_i.py` (not saved; results below).
No emulator, ROM, repo, or savestate touched. No data change applied —
adoption still needs the user's call (flag decisions need approval).

## 1. Census — flags 318–331, set (`46 <flag> 01`) and clear (`46 <flag> 00`)

| flag | song # | set sites | clear sites |
|---|---|---|---|
| 321 | 2 Condor's Wings | `0x0805e343` (known) | — |
| 322 | 3 Great Springs | `0x0805c32b` (known) | — |
| 323 | 4 Hidden Riches | `0x0808fb92` (known) | — |
| 324 | 5 Dizzy for You | `0x08096504` (known) | — |
| **325** | **6 Go Ham Rangers** | **`0x0807a58b`** | — |
| 326 | 7 Flower Waltz | `0x080758e2` (known) | — |
| 327 | 8 Moonlight | `0x080aef95` (known) | — |
| **328** | **9 Monkey Salsa** | **`0x080c555c`** | — |
| **329** | **10 Hamour** | **`0x080c8b61`** | — |
| 320 | 1 Hamtaro Time (starter) | `0x080d4c06` | `0x08346598` (data region — not a script clear; starter, correctly excluded) |

Pattern confirmed: flag = 319 + song number. var9 = song number at the
grant (Condor 2, Great Springs 3, Hidden Riches 4, Dizzy 5, Go Ham
Rangers 6, Flower Waltz 7, Moonlight 8, Monkey Salsa 9, Hamour 10).
All three grant CALLs land inside the one shared Ham-Jam grant
subroutine (`0x0804decf` / `0x0804dee8` / `0x0804def2` — capstone Thumb
decode shows a single routine body; `0x0804def2` is the entry the Boo
trace documented for Moonlight).

## 2. Go Ham Rangers — FLAG325, `0x0807a58b`, Fun Land

```
0x0807a28d: BR var58==7 -> 0x0807a4f3        ; second show reached
0x0807a4f3: BRFLAG flag325 sense=1 -> 0x0807a5a4 ; already-have branch
0x0807a500: TEXT 0x847ff72  "Phew! Safe… Weren't you two at the last
           show, too? … OK! Just for you, I have a big present!"
0x0807a568: SETVAR var9=6
0x0807a56c: CALL 0x0804dee8                    ; Ham-Jam grant
0x0807a58b: FLAG325=1
0x0807a599: TEXT 0x8480044  "Keep on cheering for the Ham Rangers!"
0x0807a5a4: (already-have) TEXT 0x848006c "Phew! Safe… keep on
           cheering for the Ham Rangers!"
```

The already-have branch (BRFLAG 325 → alternate text) proves the flag
is the song's once-only marker, not a show-progress flag. The bow-tie
ham's dialogue matches the guide (re-watch the Ham Ranger show after
reuniting Ham Red + son).

**Correction to the backlog trace:** `overworld_backlog_trace_2026-11-08.md`
row 13 concluded Go Ham Rangers UNFLAGGABLE on FLAG684 (28 writes,
toggle) — but that trace examined the *show* fragment (`3/3 sel-5
0x08071f79`, show `0x0807209a`), not the second-show grant at
`0x0807a4f3`. FLAG684 is the show flag; FLAG325 is the separate
sole-write jam-grant flag. The backlog verdict does not survive this
site — it never looked at it.

**Proposed change (id 514 already exists):** add
`"resolution_flags": [325]`. Nothing else changes. Entry already has
region Fun Land, room `fun_land.ranger_stage`, requirements
`["Fussfuss", "Complete both Ham Ranger shows"]`.

## 3. Monkey Salsa — FLAG328, `0x080c555c`, Wild Woods 6/18

```
0x080c417f: SWITCH n=11 (6/18 main loop) targets=[…, 0x080c5310]
            ; target index 10 (SEL-11) = Bog handler
0x080c5310: CALL 0x084a9eee
0x080c5315: MENU count=4 items=[1,2,3,4] (Hamha …)
0x080c531f: SWITCH n=4 targets=[0x080c5336, 0x080c5361, 0x080c53f7, 0x080c5455]
0x080c54e4: MENU count=3 items=[228,229,230]   ; NAME THE CHICK
0x080c54fc/505/50e: SETVAR var200=1/2/3        ; chosen name
0x080c554e: TEXT 0x849edb3 "Bog happy! Give this to [Hamtaro] and [Bijou]."
0x080c555c: FLAG328=1
0x080c5560: SETVAR var9=9
0x080c5564: CALL 0x0804decf                     ; Ham-Jam grant
```

Surrounding dialogue confirms the identity: `0x849ecf1` "Bog have
baby! … Cute! … It follow Bog.", `0x849ee72` "Koraaaaa!! No break Bog
house! … Baby fall. Get boo boo!!!", `0x849ed97` "Understand! Name
is [chosen]!". The naming menu (items 228–230, var200 = chosen name)
is the guide's "name the chick" step, and the grant follows it
immediately. Room: **Wild Woods 6/18** — dispatched from the 6/18
main-loop SWITCH at `0x080c417f` (same entry the Might-T trace mapped,
`0x080c413c`).

**Proposed new entry (next free Wild Woods id 651, no ap-id clash):**

```json
{
  "name": "Wild Woods - Monkey Salsa",
  "id": 651,
  "region": "Wild Woods",
  "area": "Wild Woods",
  "room_id": "wild_woods.word_lesson",
  "category": "event",
  "requirements": ["Might-T", "Hot Spring Egg"],
  "required_words": ["Might-T"],
  "required_items": [],
  "source": "gamefaqs:22971",
  "confidence": "likely",
  "area_confidence": "likely",
  "repeatable": false,
  "item": "Monkey Salsa",
  "notes": "Bog's Hot Spring Egg hatches; name the chick in 6/18 to receive the Ham-Jam.",
  "ap_location_id": "0x8843028b",
  "resolution_flags": [328]
}
```

Notes on the proposal: (a) `room_id` — 6/18 has no event room_id in
the data yet; `wild_woods.word_lesson` is a placeholder reusing the
room the 6/18 lessons use (Might-T itself is there). A dedicated
`wild_woods.bog_hut`-style room_id would be cleaner if the project
wants one — the flag/room facts above don't depend on the choice.
(b) Requirements — "Hot Spring Egg" maps in `Rules.py` via
`item_to_location` to the already-flagged pickup "Sunny Peak - Hot
Spring Egg" (id 324, FLAG201), so it gates on reaching that pickup;
"Might-T" is enforced only if it is a progression word, else free
text. (c) The egg-hatch precondition itself (what flips Bog to the
naming menu) was *not* re-traced here — the audit's guide claim
(Might-T chain + hatched egg) is taken as the requirement; the
flaggability verdict does not depend on it. (d) Consequence for the
Might-T decision: Monkey Salsa is gated on the Might-T chain, so
leaving Might-T unlearned also leaves this check unreachable in-game.

## 4. Hamour — FLAG329, `0x080c8b61`, Spat Tower 7/2

```
0x080c7f80: entry 7/2 (scene-7 sub array 0x084671e0: sub 2 -> 0x080c7f80)
0x080c7f8b: PLAYERLOOP; 0x080c7fb9: SWITCH n=13
            ; target index 4 (SEL-5) = 0x080c8a6b (Drizzle handler)
0x080c8a6b: MENU count=4 items=[1,2,3,4]; SWITCH -> 0x080c8a91 (item 1 Hamha)
0x080c8a9b: BRFLAG flag329 sense=1 -> 0x080c8aab   ; already-have
0x080c8aa3: BRFLAG flag433 sense=1 -> 0x080c8b4e   ; grant branch
0x080c8aab: BRFLAG flag432 sense=1 -> 0x080c8b2d   ; first-talk branch
0x080c8ab3: FLAG432=1 (first-talk marker, single write)
0x080c8b4e: TEXT 0x84a09ab "…That's right, I'm Drizzle, your local
           newspaper editor! …here's a present!"
0x080c8b5c: CALL 0x084ab77e
0x080c8b61: FLAG329=1
0x080c8b65: SETVAR var9=10
0x080c8b69: CALL 0x0804decf                     ; Ham-Jam grant
0x080c8b78: TEXT 0x84a0a75 "It's not on sale yet. But you get it early!"
```

Gate: **FLAG433**, single write at `0x080cae89` in 7/3, set together
with FLAG446 at `0x080cae85` in the Radar first-talk fragment
(`0x080cae65`; TEXT `0x084a171a` "I'm the reporter on the spot!
Radar! The tower mystery! Where'd the funny-dressed hamster vanish
to?"). FLAG433 is already documented in
`overworld_backlog_trace_2026-11-08.md` §7/line 930 as "first talk to
Radar the reporter … a 'met Radar' cross-room flag" — this trace
independently re-confirms the site and its read in 7/2. The 7/3
fragment is in the VAR209==3 (post-defeat) epilogue path, so in-game
Hamour requires defeat_spat + the Radar talk + Hamha to Drizzle in
7/2. The Yes/No menu (items 7,8) on the non-grant path only plays
"That's good to hear" / "That's no good!" and grants nothing.

**Proposed new entry (next free Spat Tower id 709, no ap-id clash):**

```json
{
  "name": "Spat Tower - Hamour",
  "id": 709,
  "region": "Spat Tower",
  "area": "Spat Tower",
  "room_id": "spat_tower.second_floor",
  "category": "event",
  "requirements": ["Hamha", "Defeat Spat"],
  "required_words": ["Hamha"],
  "required_items": [],
  "source": "gamefaqs:22971",
  "confidence": "likely",
  "area_confidence": "likely",
  "repeatable": false,
  "item": "Hamour",
  "notes": "Post-Spat: talk to Radar the reporter in 7/3, then Hamha Drizzle the newspaper editor in 7/2 to receive the Ham-Jam.",
  "ap_location_id": "0x884302c5",
  "resolution_flags": [329]
}
```

Notes on the proposal: (a) `room_id` — no 7/2 room exists in the
data (7/1 = `spat_tower.entrance`, 7/3 = `spat_tower.boss_arena`);
`spat_tower.second_floor` is a proposed new room_id, a naming choice
for the applier. (b) "Defeat Spat" is free text in `Rules.py` and is
deliberately left unenforced in logic (same treatment as other
unenforceable requirements), so in logic Hamour is reachable once in
Spat Tower 7/2, earlier than in-game (where FLAG433 needs the
post-defeat Radar talk). The *check* is still correct — the client
only reports when FLAG329=1, which in-game can only happen
post-defeat — the gap is sphere timing only. If the project wants the
logic to match, that needs a defeat-gated rule, which is a separate
decision from adopting the flag.

## 5. What adopting this means (on approval)

- `locations.json`: add ids 651 + 709 as above; add
  `"resolution_flags": [325]` to id 514. Region counts: Wild Woods
  21 → 22, Spat Tower 7 → 8 (total entries 173 → 175); rebuild the
  region blocks the same way `apply_region_fixes_2026-11-11.py` did.
- Reportable pool: 149 → **152** (86 words + 12 couples + 54 flagged
  overworld). `Client.py` needs no change — it reports any location
  with `resolution_flags` (Client.py:476–510).
- After applying: run the test suite (was 101 passed) and a Generate
  (reunite_couples) check; the new locations are filler-eligible by
  default, like the other flagged Ham-Jams.
- No live verification is outstanding for flaggability: the flags are
  single-write/never-cleared and the grant adjacency is byte-level.
  A live check (set FLAG325/328/329 in-game and watch the client
  report) is optional confirmation, not a blocker.

## 6. Still open (not this trace)

- toby_lover guide lines 543–3804 still unread (audit caveat).
- Hamtast AP-logic gating (3 boards + strap + Sunny Peak access) still
  not encoded in `locations.json` requirements.
- The Might-T decision (inject ent 26 / ROM fix / leave unlearned) is
  unchanged by this trace — except that leaving Might-T unlearned also
  strands Monkey Salsa (see §3d).
