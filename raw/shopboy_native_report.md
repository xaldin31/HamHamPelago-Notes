# Shop boy native behaviour — 2.13 ent 16

Static-only trace (read-only; emulator, savestates, RAM log, repo untouched).
Follow-up to `shopboy_block_report.md` (sboy) and `sel2_2.13_to_2.14_report.md` (s213).
Scripts: `sboyn_a.py`…`sboyn_n.py` (this session: `sboyn_h.py`…`sboyn_n.py`;
`a`–`g` from the prior session). Date: 2026-11-05.

## 0. Verdict (read this first)

**The boy does not move. There is no "approach" routine, no approach gate, and
nothing to outrun.** The boy is a static NPC at origin (56,72) px = tile (7,9),
and the "interception" is his **static beh-2 collision rectangle**, tested every
frame by the player-movement code. The rectangle covers the sel-2 trigger tiles,
so **the north path to 2.14 (sel-2 Up-trigger at feet (8–10,12)) is impassable
in every state** — not just while VAR110==3. VAR110, facing, Up-hold, flags, and
the shop are all irrelevant to it.

- The boy's collision rect (record ROM `0x08067460`): player-origin
  **x [24,88) px, y [48,96) px** = origin-tiles x [3,11), y [6,12).
  In feet tiles (origin = feet − (20,28)) that blocks **cols 6–13, rows 10–15**.
- The sel-2 trigger needs feet (8–10,12) → origin x [44,68), y [68,76) —
  **entirely inside the collision rect**. No approach direction, facing, or
  player state can put the player on the trigger while the boy is placed.
- The live observations are reproduced exactly by the rect (see §6): north
  stops at feet row 15, east stops at feet col ~5, "interception" at every
  column 6–13, "return to (7,9)" = the boy never moved.
- **Correction to the sboy report §1.3:** the claim that the boy's beh-2 record
  "never blocks walking" is **wrong**. It is true only of the *interaction* scan
  (`0x08007e28`, which skips beh-2). The sboy report did not decode the
  *movement* collision iterator `0x08007ab0`, which is the one that processes
  beh-2 records and is the actual blocker. See §2.
- **Prescription (§8):** do not retry the north path and do not farm seeds for
  the Rock (confirmed useless). The only remaining 2.13→2.14 route is the
  Digdig word (sel-3), which is blocked by the brother while VAR110==3
  (live-verified; the Digdig-interception mechanism was **not** traced here and
  is the critical next trace). The cart/Oilcan fallback is a dead end from the
  current state (Oilcan is in 2.9, and 2.9 cannot be exited back to 2.13).

---

## 1. The per-frame update — what actually runs, and what does not move ent 16

Per-frame update `0x0800631c` (decoded in `sboyn_a.py`…`sboyn_g.py`, confirmed
this session). Each frame it:

1. Checks `[0x030021d0]` bit 2 (VAR96 freeze flag) — if set, copies the produced
   selector and returns; otherwise clears the freeze bytes.
2. Calls `0x08001478` (arg 0x18,0), `0x080067d4`, then **player-move
   `0x08006508`**, then selector-update `0x0800689c`, then `0x08007348`
   (writes the player speed class to `[0x03000786]`).
3. Integrates the **player entity only** (index byte `[0x03002bfc]`,
   entity = `0x03002d88` + idx·0x68; pos += vel at +0x18/+0x24 and
   +0x20/+0x2c, then zeroes vel).
4. If the follower index `[0x03001f40]` != 0, calls `0x080068c0`
   (waypoint path-following) then `0x080069e8` (follower steering/animation)
   for the follower, and integrates it the same way.
5. Calls `0x08009754` with VAR[12] and increments it if negative.

**The follower is ent 13, not ent 16** (scene loader `0x080009f8`, subscene
table `0x08466944`: scene 2 sub 13 bytes [12..15] = [10, 13, 16, 19] →
`[0x03002bfc]`=10 player, `[0x03001f40]`=13 follower, `[0x03002bf4]`=16 boy,
`[0x03002bf0]`=19 Liber-T NPC). The per-frame update integrates **only** the
player (ent 10) and the follower (ent 13). **Ent 16 is never integrated, never
steered, and never has velocity written by any per-frame routine.**

`0x080067d4` (decoded this session, `sboyn_j.py`) is **not** an entity mover:
it reads a flag test `0x08009754(0x30f, 1)` and sets the state byte
`[0x03000785]` and the VAR96 source `[0x03002c40]` from `[0x030021d0]` bits.
It moves nothing.

The follower native `0x0804a24d` (cart-gated, inactive here) moves ent 10/13
only. No native routine in the per-frame path moves ent 16. A whole-ROM BL
caller census (`sboyn_n.py`) confirms the collision routines below have exactly
one caller each, all inside player-move — there is no second, hidden
entity-update loop that could move the boy.

**Consequence:** any sprite seen changing column/row to "intercept" the player
cannot be ent 16. The boy's sprite origin is fixed at (56,72) for the whole
visit (setup B places him there in all three flag branches; sboy §1.1).

---

## 2. Correction to the sboy report §1.3 — beh-2 records DO block walking

The sboy report correctly found the boy has two records, and correctly found
the *interaction* scan `0x08007e28` skips beh-2 records. It then concluded the
beh-2 record "never blocks walking". That inference is wrong: it checked only
the interaction scan, not the movement collision.

There are **two separate record consumers**:

| consumer | address | beh-2 handling | purpose |
|---|---|---|---|
| NPC (interaction) scan | `0x08007e28` | **skips** beh-2 (`0x08007e3c`: behaviour & 2 → next record) | X-gated interaction; produces event selector / hit entity `[0x03002164]` |
| Record collision iterator | `0x08007ab0` | **processes only** beh-2 (`0x08007ac0–0x08007ac8`: behaviour & 2 == 0 → skip) | walking collision; called from player-move every frame |

`0x08007ab0` (decoded this session, `sboyn_i.py`) is called from player-move
`0x08006508` at `0x08006686` with (r0=`[0x03000785]`, r1=player ent idx). It
iterates the record table at `0x030021e0` (up to 31 records, 4-byte pointers),
and for each non-null record it:

- reads record[0] (ent idx, u16) and skips it if it exceeds the active-entity
  bound byte at `[0x03002db0]`;
- reads record[6] (behaviour, u16) and skips unless `behaviour & 2` is set;
- reads the entity's byte at +0x60 and skips if it is 0 (entity not active);
- reads record[4] (u16 at +4 bytes = index 2): if **nonzero → rect test
  `0x08007ca4`**, if **zero → circle test `0x08007b28`**.

BL caller census (`sboyn_n.py`): `0x08007ab0` has exactly **one** caller
(`0x08006686`, player-move); `0x08007ca4` has exactly one caller
(`0x08007ae8`, inside `0x08007ab0`); `0x08007b28` has exactly one caller
(`0x08007af8`, inside `0x08007ab0`). The tile collision applier `0x08007480`
likewise has exactly one caller (`0x08006690`, player-move). Both collision
systems run **every frame the player moves**, unconditionally.

So the boy's beh-2 record is not inert for walking — it is the *only* record
that affects walking, and it is tested once per frame.

---

## 3. Record layout and the boy's two records

Record = 16 bytes = 8 u16s, calibrated from the 2.9 records at ROM
`0x08061544` / `0x08061554` (`sboyn_k.py`):

| index | bytes | meaning |
|---|---|---|
| [0] | +0 | entity index |
| [1] | +2 | selector (sel) |
| [2] | +4 | 1 = rect test (nonzero → `0x08007ca4`); 0 = circle test |
| [3] | +6 | behaviour: 2 = collision, 0 = interaction |
| [4] | +8 | x offset |
| [5] | +10 | y offset |
| [6] | +12 | x extent (rect) / radius (circle) |
| [7] | +14 | y extent (rect) |

2.9 calibration: `[27, 2, 1, 2, 16, 8, 24, 16]` (beh-2 collision) and
`[27, 2, 1, 0, 12, 4, 28, 20]` (beh-0 interaction) — matching s213's
"rec2 rect (12,4) size 28×20".

The 2.13 record block is at ROM `0x08067450`–`0x080674a0` (`sboyn_l.py`,
`sboyn_n.py`), terminated by `[255, 255, …]` at `0x080674b0`:

| address | record | entity |
|---|---|---|
| `0x08067450` | `[19, 4, 1, 2, 8, 8, 32, 16]` | ent 19, sel 4, beh-2 collision |
| `0x08067460` | **`[16, 5, 1, 2, 8, 8, 32, 16]`** | **ent 16 (boy), sel 5, beh-2 collision** |
| `0x08067470` | `[19, 4, 1, 0, 0, 16, 40, 24]` | ent 19, sel 4, beh-0 interaction |
| `0x08067480` | `[16, 5, 1, 0, 0, 16, 32, 24]` | ent 16 (boy), sel 5, beh-0 interaction |
| `0x08067490` | `[28, 7, 1, 2, 8, 8, 32, 16]` | ent 28, sel 7, beh-2 collision |
| `0x080674a0` | `[28, 7, 1, 0, 0, 8, 40, 32]` | ent 28, sel 7, beh-0 interaction |

Ent 19 and ent 28 are **not placed in 2.13** on this visit (only ent 16 is),
so their records are skipped by the +0x60-active check in `0x08007ab0` and by
the NPC scan. Only the boy's two records are live in 2.13. (The identical
boy record pair recurs at `0x08077840`/`0x08077850`, `0x080a5f90`/`0x080a5fa0`,
`0x080bff80`/`0x080bff90`, `0x080c2270`/`0x080c2280` — other rooms with a
shopkeeper in the same relative slot; the 2.13 pair is the one in the 2.13
script block, immediately before the `0x08067506` menu table.)

**Boy collision record** `[16, 5, 1, 2, 8, 8, 32, 16]`: [2]=1 (nonzero) →
the **rect** test `0x08007ca4` applies, not the circle test. The circle test
`0x08007b28` (centre = ent + (off8, off10), radius = record[12]) is never
reached for the boy.

---

## 4. The rect collision test and the push-out (the actual blocker)

`0x08007ca4` (`sboyn_j.py`, `sboyn_m.py`), called as
`0x08007ca4(player_ent_idx, record_ptr)`:

- ent = entity[record[0]]; the test point is the player's **next** position
  `(player.x + player.vx, player.y + player.vy)` >> 16 — the entity *origin*
  (not the feet point; no (16,24) offset — that offset belongs to the circle
  test only).
- Rect (all in pixels, entity origin = (56,72)):
  - min_x = ent.x + record[8] − 40;  min_y = ent.y + record[10] − 32
  - max_x = ent.x + record[12];      max_y = ent.y + record[14] + 8
- Collision iff `min_x <= player_next_x < max_x AND min_y <= player_next_y
  < max_y`.
- On collision it sets `[0x03001f98] |= 8`, writes the entity index to the hit
  entity `[0x03002164]`, then **rewrites the player's velocity** to push the
  player out to the nearest rect edge (+0.5 px), and records the push direction
  in `[0x03001f7c]` (1=north, 2=south, 3=west, 4=east):
  - pushed south: `vy = (max_y << 16) + 0x8000 − player_y`, `[0x03001f7c]`=2
  - pushed north: `vy = (min_y << 16) + 0x8000 − player_y`, `[0x03001f7c]`=1
  - pushed west:  `vx = (min_x << 16) + 0x8000 − player_x`, `[0x03001f7c]`=3
  - pushed east:  `vx = (max_x << 16) + 0x8000 − player_x`, `[0x03001f7c]`=4
  - if the computed velocity is 0, `[0x03001f7c]` is left unset.
  The choice of edge comes from two cross products of the player's position
  against the rect corners (computed at `0x08007d3e`–`0x08007d7c`).

This is a **push-out** collision, not a freeze: each frame the player's
velocity is redirected so the player ends up just outside the nearest edge.
That is why a sustained Up hold produces *zero net movement* — the player is
pushed back south every frame — rather than a hard stop or a slide.

The tile collision applier `0x08007480` (also called from player-move,
`0x08006690`) is a separate system: it samples the attribute map at 6
direction-dependent points around the player's next position via
`0x08007738` (table `0x08467b30` / `0x08467bb0` offsets, blocked-bit table
`0x08467b90`) and, if blocked, drives the wall-slide/bump logic
(`0x08007838` → `0x08007880` → `0x0800791c`, which re-tests beh-2 records via
`0x08007a28`/`0x08079a0`). It is **not** the cause of the north/east blocks:
the s213 attr map has rows 10–24, cols 3–12 all `0x0000` (open), and the
rect test alone predicts the observed stops exactly (§6).

Player-move `0x08006508` (`sboyn_g.py`, `sboyn_h.py`) sets the player's
velocity from the D-pad direction and the speed class (sb = 1 walk / 2 run,
velocity table at `0x08467af0`, indexed by (speed−1)·8 + (dir−1)·2) via
`0x0800af1c`, updates the facing/anim pointers (`0x08464dc8` /
`0x08464e18` tables), then calls the two collision appliers. The speed class
itself comes from `0x08007348` (reads the player's velocity high halfwords at
+0x26/+0x2e: 0 = still, 1 = speed-1 single-axis or diagonal, 2 = speed ≥ 2
single-axis) and is written to `[0x03000786]`; the follower uses it to match
the player's speed (`0x080069e8`). None of this touches ent 16.

---

## 5. The boy's collision rect — exact bounds

Boy origin (56,72) px. Collision record `[16, 5, 1, 2, 8, 8, 32, 16]`:

- min_x = 56 + 8 − 40 = **24**;  max_x = 56 + 32 = **88**
- min_y = 72 + 8 − 32 = **48**;  max_y = 72 + 16 + 8 = **96**
- **Player-origin rect: x [24,88) px, y [48,96) px** — 64 px wide × 48 px tall,
  i.e. origin-tiles x [3,11), y [6,12). In general form it is
  ent_pos + [−32,+32) × [−24,+24), the standard NPC collision box (all three
  2.13 beh-2 records share the (8,8,32,16) geometry).
- In feet tiles (player origin = feet point − (20,28)): the player is blocked
  whenever their feet are at **cols 6–13, rows 10–15** (feet x [5.5,13.5),
  feet y [9.5,15.5)).

For reference, the boy's *interaction* rect (beh-0 record
`[16, 5, 1, 0, 0, 16, 32, 24]`, via the NPC scan `0x08007e28`/`0x08007fa0`)
is x [16,88), y [56,104) px = tiles x [2,11), y [7,13) — matching sboy/s213.
The interaction rect is *larger* than the collision rect on the west/south
sides, which is why the player at (10,15) can open the word menu (X) instead
of the shop: the player origin there is inside the interaction rect but the
tile selector (SEL=7) and the X-gating mean the shop does not fire, while the
collision rect is what stops the walking.

---

## 6. The gate — positional only; every live observation reproduced

There is **no gate** in the sense of a VAR/flag/facing/input condition on the
boy. The rect test reads only: the boy's entity position (+0x18/+0x20,
fixed at (56,72)), the record fields (static ROM), and the player's next
origin point (+0x18/+0x24, +0x20/+0x2c). It does not read VAR110, VAR416,
VAR40, any flag, the player's facing, or the held buttons. The "gate" is
purely: **is the player's next origin point inside x [24,88), y [48,96)?**

Predictions vs the live facts (all match):

| live observation | rect prediction | match |
|---|---|---|
| 5 s speed run from (9,24) north reaches only (9,15) | Northward: blocked when origin_y would drop below 96 → feet y = 96+28 = 124 px = row 15.5 → overlay reports (9,15) | yes |
| 4 s Up+Tab hold from (9,15) = zero movement | At origin_y=96 (boundary), every north step collides and is pushed back south to 96.5; net zero | yes |
| Boy "intercepts" at cols 8, 9, 10, 11, 12, row ~14–15 | Rect covers origin_x [24,88) = feet cols 6–13; *every* northward column in that range is blocked at the same south edge (origin_y=96) | yes |
| Boy "returns to (7,9)" when the player moves away | He never moved; the player leaving the rect's south edge just stops the push-outs | yes |
| East along row 12 from (4,12) fails (no movement) | Eastward: blocked when origin_x would reach 24 → feet x = 24+20 = 44 px = col 5.5; the player moves ~7 px east from (4,12) then stops — sub-tile, reported as no movement | yes |
| X at (10,15) facing north opens the WORD MENU, not the shop | (10,15) is inside the *interaction* rect but the shop is X-gated and SEL-gated; the word menu is what X opens there. The boy's record rect does not cover (10,15) in the collision sense (the player is south of the collision rect's edge, not inside it) | yes |
| "Whoa…" single-page dialogue with the boy's portrait after a word selection | A word used while facing the boy inside his interaction rect produces his generic response; no destination menu, no reload (provisional — the exact word→response dispatch was not traced here) | consistent |

The "approach" is therefore an illusion produced by a wide, static rect: the
rect is 8 tiles wide, so whichever column the player walks north in (6–13),
they hit the same south edge at the same row, and the boy — whose sprite
origin is 3 tiles west and 6 rows north of the player's feet, with his sprite
extending down toward the player — *looks* as if he has stepped into the
player's column. He has not moved. (The green blocking sprite seen on screen
is the boy's sprite drawn from origin (56,72); his feet point is (76,100) =
tile (9,12), i.e. his drawn body overlaps the trigger approach. The white
sprite trailing south is the brother, ent 13, following by the waypoint
system — a different entity.)

---

## 7. Interruption / outrun — not applicable; the boy has no motion to interrupt

- **Speed:** the boy's velocity fields (+0x24/+0x2c) are never written; he is
  at speed 0 always. The player walks at speed class 1 and runs at 2
  (`0x08007348` / velocity table `0x08467af0`). The collision is positional
  and checked every frame regardless of speed, so outrunning is impossible —
  a faster approach just hits the same edge sooner.
- **Stopping / moving away:** the block only applies while the player's next
  origin is inside the rect. Walking south/west out of it removes the block,
  but re-approaching re-triggers it at the identical boundary. There is no
  hysteresis, cooldown, or "returning" state.
- **Word menu / dialogue:** opening the word menu (X) or a dialogue freezes
  the player via the per-frame freeze path (`[0x030021d0]` bit 2 → VAR96
  handling in `0x0800631c`); while frozen the player does not move, so the
  collision state does not change, and the boy does not move either. Closing
  the menu and walking north re-hits the same edge immediately. **The menu
  trick cannot help** — there is no "returning" boy to slip past.
- **Facing:** the rect test does not read facing. Facing north/south/east/west
  changes nothing about the block.
- **VAR110 / flags / shop:** the rect test reads none of them. Buying the Rock
  (FLAG[262]/FLAG[684]), failing (FLAG[685]), or refusing (FLAG[699]) leaves
  the boy at (7,9) with the same record on re-entry (sboy §1.1, §3) and does
  not touch the record table during the visit. No flag/VAR disables the
  collision. **Do not farm seeds for the Rock.**

---

## 8. Why the sel-2 trigger is unreachable, and the prescription

The sel-2 Up-trigger (s213) needs feet (8, 9 or 10, 12), facing north, hold
Up. Feet (8–10,12) → player origin x [44,68), y [68,76). The collision rect
is x [24,88), y [48,96). **The trigger's entire origin range is inside the
collision rect** (44 ≥ 24, 68 < 88, 68 ≥ 48, 76 < 96). The player can never
stand on the trigger tiles, from any approach direction:

- from the south (rows 16→12, cols 8–10): stopped at the rect's south edge,
  origin_y=96, feet row ~15.5;
- from the west along row 12 (cols 4→8): stopped at the rect's west edge,
  origin_x=24, feet col ~5.5;
- from the east along row 12 (cols 14→10): stopped at the rect's east edge,
  origin_x=88, feet col ~13.5;
- from the north (row 11): rows 10–15 at cols 6–13 are themselves inside the
  rect, so the player cannot get there to approach from above.

**The north path is impassable while the boy is placed at (7,9), in every
player state.** This does not depend on VAR110==3 — it would be equally
impassable with VAR110==0. The s213 report's "PRIMARY = sel-2 Up-trigger …
No VAR110/VAR416/flag gating. AUTO" is true of the *trigger* but is
unreachable in practice because the *collision rect* gates the stance, and
the s213 report did not decode the collision system.

### Prescription — concrete, in priority order

1. **Do not retry the north path, and do not farm seeds for the Rock.** Both
   are proven dead ends (rect is unconditional; the shop does not move the boy).
2. **The Digdig word (sel-3 → RELOAD 14, spawn (18,18)) is the only remaining
   2.13→2.14 route, and it is blocked by the brother while VAR110==3**
   (live-verified this session: word menu → Digdig → brother's "Um...will you
   take me to my house, please?" dialogue, no menu, no reload). The next work
   is a **static trace of the Digdig-word dispatch / brother interception**:
   find where the word selection checks VAR110 (or the follower) and whether
   there is any bypass — a specific stance, a flag, a dialogue choice, or a
   VAR110 change available in 2.13. The brother's dialogue text ("take me to
   my house") may be a hint about a required prior step; that is provisional.
   Do not assume Digdig works from a different tile until that trace lands.
3. **Cart/Oilcan fallback is a dead end from the current state.** The cart
   (sel-8, row 17 cols 17–23) is reachable — it is south of the collision
   rect (origin_y=108 > 96) — but using it needs Oilcan (flag 159), whose
   only write is the 2.9 sel-14 shop (trigger still unresolved). Worse, going
   back for it is a trap: 2.13 → 2.12 → 2.9 works (sel-1), but 2.9 cannot be
   exited back to 2.13 (sel-9 is the proven VAR96 deadlock; sel-8 has no
   trigger in var416=2; sel-7 needs VAR110==0, i.e. post-reunion). Do not go
   back to 2.9 unless the sel-14 shop trigger is first pinned *and* a 2.9 exit
   is found.
4. **No flag/VAR can disable the boy's approach, because there is no approach
   to disable.** There is no VAR/flag that removes or moves the boy's
   collision record (records are static ROM; no script writes the record
   table at `0x030021e0`; setup B's flag branches change only the sprite
   chunk). Do not look for one.
5. **Live verification (for the parent agent, when it resumes the emulator):**
   the decisive check is the one proposed in sboy §5.1, now with a predicted
   answer — read ent 16's live position while walking north; it will stay at
   origin (56,72) (ent 16 at `0x03002d88 + 16*0x68`, fixed-point u32s at
   +0x18/+0x20, pixel = value >> 16). If it ever reads anything else, this
   report's central claim is falsified and the trace must be reopened. A
   cheaper check: stand at feet (9,15), hold Up for 2 s, and confirm the
   overlay still reads (9,15) — already observed live, and now explained.

### Note on the vanilla design (provisional)

If the sel-2 trigger is unreachable in all states, the vanilla game cannot
have intended it as the 2.13→2.14 route — the intended route must be the
Digdig word. That makes the brother's Digdig interception the actual gate,
not the boy. Whether the interception is a vanilla softlock, a hint-gated
step (the brother's "house"), or an artefact of this playthrough's state
(e.g. VAR110==3 with a specific flag combination) is **unresolved** and is
the open question for the follow-up trace in prescription item 2. Do not
encode "sel-2 is the 2.13→2.14 route" as AP logic; it is not traversable.

---

## 9. What was decoded (function index)

| address | name / role | script |
|---|---|---|
| `0x0800631c` | per-frame update: freeze check, player-move, selector update, integrate player + follower (ent 13) only | sboyn_a–g |
| `0x080067d4` | per-frame state-byte setter (`[0x03000785]`, VAR96 source) — moves nothing | sboyn_j |
| `0x08006508` | player-move: D-pad decode, velocity table `0x08467af0` via `0x0800af1c`, facing/anim (`0x08464dc8`/`0x08464e18`), then both collision appliers, then snap/bump | sboyn_g, sboyn_h |
| `0x08007348` | player speed class (0/1/2) → `[0x03000786]` | sboyn_g |
| `0x080069e8` / `0x080068c0` | follower (ent 13) steering/animation + waypoint path-following; catch-up distance check (teleport branch `0x08006c42`) | sboyn_a–g |
| `0x08007ab0` | **record collision iterator** — the missing piece; sole caller `0x08006686` (player-move) | sboyn_i |
| `0x08007ca4` | **rect collision + push-out** (record[4] != 0) — sets `[0x03001f98]`\|=8, hit entity `[0x03002164]`, rewrites player velocity, `[0x03001f7c]` = push dir | sboyn_j, sboyn_m |
| `0x08007b28` | circle collision (record[4] == 0) — not used by the boy | sboyn_i |
| `0x08007480` | tile collision applier (attr-map sampling via `0x08007738`, tables `0x08467b30`/`0x08467bb0`/`0x08467b90`, slide/bump `0x08007838`/`0x08007880`/`0x0800791c`) — sole caller `0x08006690` | sboyn_i, sboyn_j, sboyn_m |
| `0x08007308` | grid/snap direction from velocity (0/1/2/3/4) | sboyn_i |
| `0x08007e28` / `0x08007fa0` | NPC interaction scan / rect test (skips beh-2) — sboy §1.3's scope, **not** the walking blocker | sboy_e |
| `0x0800761c` | TileToSelector (tile A bit 10 / tile B bit 11, 3-tile north lookahead) | sboy_e |
| `0x080009f8` / `0x08466944` | RELOAD scene loader / subscene table ([12..15]=[10,13,16,19] for scene 2) | sboyn_a–g |

Key addresses: entity array base `0x03002d88`, stride `0x68`, pos u32s +0x18/+0x20,
vel +0x24/+0x2c, state byte +0x60; record table `0x030021e0`; hit entity
`0x03002164`; collision flags `[0x03001f98]` (bit 3 = entity collision, bit 2 =
snap); push direction `[0x03001f7c]` (1=N, 2=S, 3=W, 4=E); player idx
`[0x03002bfc]`; follower idx `[0x03001f40]`; boy idx `[0x03002bf4]`; ent 19 idx
`[0x03002bf0]`; VAR110 `0x020039fe`; VAR416 `0x02003b30`; VAR40 `0x020039b8`;
VAR96 source `[0x03002c40]`; freeze byte `[0x030021d0]`; speed class
`[0x03000786]`; state byte `[0x03000785]`.

## 10. Provisional / not proven

- The "Whoa…" dialogue after a word selection at (10,15): consistent with a
  generic word response from the boy inside his interaction rect, but the
  exact word→response dispatch (which word was selected, Digdig vs Tack-Q)
  was not traced. It does not affect the collision conclusion.
- The vanilla-design note (§8, last paragraph) is inference, not a traced
  fact: the Digdig interception's mechanism and any bypass are undecoded.
- The record-table loading path (how the ROM record block at `0x08067450`
  gets its pointers into RAM `0x030021e0` on room entry) was not traced; the
  records' presence in 2.13 is established by the live shop interaction
  (beh-0) and the live blocks (beh-2), not by the loader.
- The `0x03002db0` active-entity bound in `0x08007ab0` was not decoded
  (it gates records whose ent idx exceeds it); it does not affect the boy,
  who is placed and active.

## 11. Scripts

- `sboyn_a.py`…`sboyn_g.py` (prior session): BL caller map; per-frame update
  `0x0800631c`; follower `0x080068c0`/`0x080069e8`; follower native
  `0x0804a24d`; `0x08007348`; player-move part 1.
- `sboyn_h.py` (this session): rest of player-move `0x08006508`, follower
  teleport branch, `0x08006f7c`.
- `sboyn_i.py`: collision appliers `0x08007ab0`/`0x08007480`, snap
  `0x08007308`, velocity setter `0x0800af1c`.
- `sboyn_j.py`: `0x080067d4`, rect `0x08007ca4`, tile lookup `0x0800772c`/
  `0x08007738`, rest of `0x08007480`.
- `sboyn_k.py`: 2.9 record calibration + boy-record pattern search.
- `sboyn_l.py`: whole-ROM record scan (ent=16), 2.13-region scan.
- `sboyn_m.py`: rest of `0x08007ca4`, circle response `0x08007c8c`,
  slide helpers `0x08007838`/`0x08007880`/`0x0800791c`.
- `sboyn_n.py`: 2.13 record block dump, BL caller census, geometry
  computation.
