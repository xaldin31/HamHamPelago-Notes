# Shop boy block — 2.13 north path to 2.14 (sel-2 Up-trigger)

Static-only trace. Read-only: emulator, xdotool, savestates, RAM log, and repo untouched.
Report date: 2026-11-05 ~02:45 EST. Scripts: `sboy_a.py` … `sboy_o.py` in `~/workspace/hamtaro/`.
Builds on the s213 report (`sel2_2.13_to_2.14_report.md`, `s213_*.py`); the attr-map decode is not redone here.

## Verdict (read this first)

1. **There is no script that makes the boy block the north path.** No background script
   watches the player, no script moves ent 16, and the boy's collision record cannot block
   walking. The "boy walks to intercept" has **no script-level cause** — it is either a
   native per-frame entity behaviour (not pinned here) or a misidentification of the moving
   sprite (see §1.5 and the decisive live test in §5).
2. **The shop does not unblock the path.** The only item sold at var110==3 is a Rock for
   20 seeds (19 haggled). Buying it, failing to buy it, or refusing the shop all leave the
   boy at the same tile (7,9) on the next entry. There is no flag, VAR, or purchase that
   moves him (§3).
3. **Correction — the player has 15 seeds, not 23.** The "23" in the handoff is the
   learned-word count (RAM-log column 7 / index 7); the seeds column (u16 at
   `0x0201D0C2`, log index 8) reads **15**. The Rock (20/19) is therefore unaffordable
   by 5/4 seeds, which is exactly why the live purchase failed (§2.3). Do not farm seeds
   for the Rock — it would not help anyway.
4. **The north path is open in the tile map and the trigger is reachable in principle.**
   Rows 10–24, cols 3–12 are all `0x0000` (open); the sel-2 trigger tiles (row 9, cols
   8–10) are `0xf880`. The block the player experiences is in the approach (rows 13–15),
   not at the trigger, and not in the tile map (§4).
5. **No proven live sequence to 2.14 exists from the current state yet**, because the
   blocking mechanism is not a script gate. §5 gives the ordered live tests that will
   identify it (a 1-minute RAM check is decisive) plus the fallback route if the north
   path is truly impassable.

---

## §1. The boy's movement / interception routine

### 1.1 What the boy is, statically

- Entity **ent 16**, placed by 2.13 setup B (`0x08064880`) at **(56,72) px = tile (7,9)**,
  anim/sprite pointer `0x086acc70`.
- Setup B branches on three flags, and **all three place him at the same (7,9)**:
  - Normal (no flags): CALL `0x08065bac`, then 0x0f ent 16 at (7,9) — `0x080648a5`.
  - FLAG[684]==1 (bought Rock) **or** FLAG[685]==1 (failed purchase): CALL `0x08065bbc`,
    then 0x0f ent 16 at (7,9), same anim — `0x080648b8` → `0x080648bd`.
  - FLAG[699]==1 (refused shop, "Buy somethin'!" chant): CALL `0x08065bbc`, then 0x0f
    ent 16 at (7,9) with a different anim (`0x086ad054`), plus 0x0f ent 17 at (7,9)
    (`0x080648d0` → `0x080648d5`/`0x080648e3`).
- The only difference between the branches is which compressed sprite chunk the op-0x35
  helper loads (table A `0x082aaad8` via `0x08065bac` vs table B `0x082aab10` via
  `0x08065bbc`; both are LZ77 blobs, `0x10` magic — cosmetic sprite data, not a
  position or record change). **No branch moves, despawns, or re-faces the boy.**
- The shop handler itself (sel-5, `0x08064ceb`) places ent 14/15 at (0,0) (hidden) and
  ent 17 at (7,9) during dialogue; it never re-places ent 16.

### 1.2 There is no background script watching the player in 2.13

- The only op-0x26 (parallel/background script) rooted in 2.13 is the **shared** routine
  at `0x084acca7`, which starts exactly two parallel scripts:
  - Script A `0x084accca`: VAR[219]=0; loop CALL native `0x0804a24d` with args
    `(0xdb, 0x22, 0x23, 0x00, 0x0a, 0x00, 0x00, 0x02, 0x01)` until VAR[219]>=2.
  - Script B `0x084accf1`: if FLAG[16]==0, ends; else VAR[221]=0; loop CALL native
    `0x0804a24d` with args `(0xdd, 0x24, 0x25, 0x01, 0x0d, 0x00, 0x00, 0x02, 0x01)`
    until VAR[221]>=2.
- Disassembly of native `0x0804a24d` shows it is a **"move entity toward a target"**
  routine: it reads a state byte at `0x02003990 + arg0`, takes entity index `arg4`
  (stride `0x68` from entity array base `0x03002d88`), and steers that entity toward
  the (x,y) halfwords at `0x0201D0B0 + arg1*2` / `+ arg2*2` (i.e. WORDVAR[34]/[35]
  for script A, WORDVAR[36]/[37] for script B), with signed offsets `arg5`/`arg6`.
  - Script A moves **ent 10** toward (WORDVAR[34], WORDVAR[35]).
  - Script B moves **ent 13** toward (WORDVAR[36], WORDVAR[37]).
- **Crucially, these two scripts are started ONLY by the cart (sel-8) handler**, at
  `0x080657dd` (menu case 2): it sets WORDVAR[34]=136, WORDVAR[35]=112,
  WORDVAR[36]=160, WORDVAR[37]=112, sets VAR[225]=VAR[226]=1, then CALLs `0x084acca7`.
  They are **not** started by 2.13 room setup. The 2.13 callers of `0x084acca7`
  (`0x080656d5`, `0x08065803`) are both inside the cart handler.
- On the current visit the cart has **not** been used (no Oilcan, FLAG[159]==0, so the
  cart only says "It's rusted and won't move"), so **ent 10 and ent 13 are not
  following anything**. They are stationary (placed off-screen at x=65480/65496 by
  `0x08065a72`/`0x08065a8a`/`0x08065a9d`, or at (7,10) only when entering from 2.14,
  VAR[40]==14 — see §1.4). They do not explain the north-path block.
- Therefore: **no script in 2.13 moves ent 16, ent 10, or ent 13 toward the player
  during normal walking.** The "interception" is not scripted.

### 1.3 The boy's collision record does not block walking (and is skipped entirely)

- The boy's only record: **ent 16, sel 5, beh 2** (physical-collision behaviour) +
  **ent 16, sel 5, beh 0**, rect off (0,16) ext (32,24) → tiles x [2,11), y [7,13).
- The rect test (`0x08007fa0`) has exactly **one** BL caller: the NPC scan
  (`0x08007e28`), which has exactly **one** BL caller: the per-frame selector update
  (`0x0800689c`, which also calls TileToSelector `0x0800761c` first). This is the
  **interaction** scan (it produces the event selector / hit entity at `0x03002164`),
  not a walking-collision check.
- The NPC scan **explicitly skips beh-2 records**: at `0x08007e3c` it loads the
  record's behaviour u16 at +6, tests `behaviour & 2`, and if nonzero jumps to the
  next record (`0x08007ea8`). So the boy's beh-2 record **never produces an
  interaction and never blocks walking**. The beh-0 record is X-gated only (it also
  requires the incoming tile selector to lack bit 3, or behaviour bit 0 set).
- The rect test itself reads the entity's **current** position from the entity array
  (stride `0x68`, fixed-point [0x18]/[0x20] plus velocity [0x24]/[0x2c]), so *if* the
  boy moved, his rect would follow — but since the scan skips beh-2, that is moot.
- **Distinction (task item 4):** the boy's "collision" (beh-2 record) and his
  "interception movement" are two different things, and **neither is the cause**:
  the record is inert (skipped), and there is no script movement. If the boy's
  sprite is genuinely changing tile, the mover is native code (see §1.5), not the
  record and not a script.

### 1.4 Entities near the north path on this visit

From the full 2.13-rooted 0x0f dump (corrected anim offset — see the note in §6):

| ent | placed at | when | note |
|-----|-----------|------|------|
| 16 (boy) | (56,72) = tile (7,9) | every setup-B branch | static shopkeeper |
| 17 | (56,72) = tile (7,9) | FLAG[699] setup branch; also during shop | same tile as boy |
| 10 | (56,80) = tile (7,10) | **only when VAR[40]==14** (entering from 2.14) | follower (cart); not placed on this visit |
| 13 | (56,80) = tile (7,10) | **only when VAR[40]==14** | follower (cart); not placed on this visit |
| 10 / 13 | (65480,0) / (65496,0) (off-screen) | routine `0x08065a72`+ | parked off-screen |
| 22 / 26 / 24 / 25 | (114,0), (200,0), (136,0), (136,0) | setup continuation | far north edge, decorative |
| 12 | (0,0) (hidden) | VAR[110]==2 branch only | not this visit (VAR110=3) |

The player entered 2.13 from 2.12 (VAR[40]=13 in the live state; the setup checks
VAR[40]==12 and ==14), so the ent 10/13 placement at (7,10) did **not** run on this
visit. The only entity anywhere near the north path is the boy at (7,9) (plus the
brother, who follows the player — see §1.5).

### 1.5 What could still move the boy — and what it is not

Ruled out statically:
- No script moves him (no op-0x26 watcher; setup places him once at (7,9)).
- No flag/VAR/shop outcome moves him (§3).
- His beh-2 record is inert (§1.3).
- Ent 10/13 (the only scripted followers) are cart-gated and inactive on this visit.

Remaining possibilities, in order of likelihood:
- **(a) A native per-frame entity behaviour.** The entity struct (0x68 bytes) carries a
  behaviour/animation pointer and velocity fields; the per-frame entity update and its
  behaviour dispatch were **not** decoded in this session. It is possible the boy's
  anim data (`0x086acc70`) or his type byte encodes an "approach the player" behaviour
  executed natively each frame. This is **provisional** — no such routine was found,
  and the two native routines that *were* decoded (selector update, follower native)
  do not move ent 16.
- **(b) Misidentification of the moving sprite.** The brother *does* follow the player
  (live-verified escort, VAR110=3). A small hamster sprite near the player, seen at low
  emulator frame rate with the camera centred on the player, could be the brother
  rather than the boy — or the fixed boy at (7,9) could be misread as a nearer tile
  because the camera shifts as the player changes column. The parent's report is
  specific (boy at the player's column, row ~14, returning to (7,9)), so this is
  offered as a hypothesis to test, not as a dismissal.
- **(c) A native entity-vs-player collision.** The boy's entity at (56,72) is only
  ~20 px north of the player's *origin* (feet − (20,28)) when the player stands at
  feet (9,15). If the movement code tests entity bounding boxes, the fixed boy could
  block northward steps from rows 15/14 even though his tile (7,9) is 6 rows away.
  This would explain the block but **not** the reported change of column (a fixed
  boy blocks the columns overlapping his x-range, not "whichever column the player
  approaches from"). Provisional; the exact collision box sizes were not decoded.

The decisive test is the live RAM check in §5 step 1.

---

## §2. Shop prices and stock at var110==3

### 2.1 Which shop runs at var110==3

Sel-5 handler `0x08064ceb`. After CALL `0x08057240`, CALL `0x080572bc`, op-0x3d,
CALL `0x08065ba6`, it clears FLAG[708] and FLAG[684], then:

- **VAR[110]==2 → `0x08064fc8` (banana branch).** Not active now.
- **Otherwise (var110==3) → `0x08064d0d` (rock branch):** FLAG[686]=1, rock-pitch
  dialogue, 0x0f placements, then menu 1 (Yep-P / No-P) at `0x08064d9c`.

### 2.2 The rock branch, fully walked

- Menu 1 (2 items) → SWITCH → `0x08064db0` (Yep-P) / `0x08064de2` (No-P).
- **Yep-P** (`0x08064db0`): CALL `0x084aeb8e`, CALL `0x08065ba6`, "Really? You're
  serious, right? Well then, keep talkin'!", then menu 2 (Rock / Never mind) at
  `0x08064dce` → SWITCH → `0x08064e39` (Rock) / `0x08064eef` (Never mind).
- **No-P** (`0x08064de2`): CALL `0x084aec09`, CALL `0x08065ba6`, haggle text
  ("Peh… I see how it is. What if I dropped it by one [seed]? How's it look now?
  Hm? That make you happy?"), **FLAG[708]=1**, then menu at `0x08064e04` (Yep-P /
  No-P again) → `0x08064db0` / `0x08064e18`. The second No-P (`0x08064e18`) sets
  FLAG[699]=1 and loops the "Buy somethin'! Buy! Buy! Buy!…" chant.
- **Rock purchase** (`0x08064e39`):
  - `VAR[11] >= 50 → 0x08064f8b` — VAR[11] is the **rock count** (cap 50).
    Target text: "What the…? You can't carry any more [rocks]! … Peh… Quit wastin'
    my time…". (Player has 1 rock; not the live failure.)
  - `FLAG[708]==1 → 0x08064e5f` — haggled price: **WORDVAR[6]=19**, FLAG[708]=0,
    then `VAR[9] < 19 → 0x08064f17` (fail).
  - Otherwise: **WORDVAR[6]=20**, then `VAR[9] < 20 → 0x08064f17` (fail).
  - On success (`0x08064e72`): **FLAG[262]=1, FLAG[684]=1, FLAG[686]=0**,
    CALL `0x08099fda` (deduct seeds, grant 1 rock), "Thanks, pals! Here you go!",
    WORDVAR[6]=1, CALL `0x084b1c43`, "You got a [rock]! It doesn't seem
    mysterious…", CALL `0x080659de`, "Heh heh heh… Thanks a bunch!", exit via
    `0x08064fbe` → CALL `0x08065bbc` → dispatch loop `0x0806465a`.
  - On fail (`0x08064f17`): **FLAG[685]=1, FLAG[686]=0**, "What the…? You don't have
    enough [seeds]! … Peh… Nice try!", exit the same way.
- **Never mind** (`0x08064eef`): "C'mon, now! Buy somethin', will ya?", then menu at
  `0x08064f03` (Yep-P / No-P) → `0x08064db0` / `0x08064e18`.
- Common exit `0x08064fbe`: CALL `0x08065bbc` (op-0x35 table-B sprite load), then
  JMP `0x0806465a` (the 2.13 dispatch loop head: op-0x05, op-0x21, `VAR[96]` read,
  SWITCH n=8 at `0x08064689`).

### 2.3 Price, affordability, and the seed-count correction

| Item (var110==3) | Price | Check | Result now |
|------------------|-------|-------|------------|
| Rock (1) | **20 seeds**; **19 if haggled** (FLAG[708]==1) | VAR[9] < price → fail; VAR[11] >= 50 → "can't carry more" | **unaffordable** |
| (nothing else) | — | — | Bananas are var110==2 only; not sold here |

- **VAR[9] is the seed count used by the check** (byte copy; loaded by the shop's
  native call before the menu — the exact loading native is not pinned, but all
  three shops in the game use VAR[9] identically for seed-price checks: 2.9 shop
  `< 20 / < 19 / < 5 / < 4`, 2.13 rock `< 20 / < 19`, 2.13 banana `< 10 / < 9 /
  < 5 / < 4`). **VAR[11] is the rock count** (cap 50; the u16 rock count lives at
  `0x0201D0C6`).
- **Seed-count correction.** The handoff said "Seeds = 23 (RAM log column 8)".
  That is wrong: in the log row `944410,evsel,2,13,1,0,1,23,15,0,1,4,0,0`,
  field 7 (0-based index 7) = **23 is `learned_count`** (u8 at `0x03003DB0`) and
  field 8 (0-based index 8) = **15 is `seeds`** (u16 at `0x0201D0C2`).
  The logger source confirms the field order (`learned`, `seeds`, `acorns`, `rocks`,
  …). So the player holds **15 seeds and 1 rock**.
- The live "You don't have enough sunflower seeds!" is therefore **correct
  behaviour**, not a bug: 15 < 19 (haggled) and 15 < 20. The player is **4–5 seeds
  short** of the Rock. The parent had already haggled (FLAG[708] was set by the
  No-P path in the live session), so the live price was 19.
- For reference, the var110==2 banana branch (not active now): bananas 10 seeds
  (9 haggled, sets FLAG[160]), plus the 5-seed / 4-haggled items in the same menu
  family. The player bought and fed the bananas earlier (FLAG[160] spent, FLAG[259]
  set, monkey gone) — that chain is complete and is not re-offered at var110==3.

### 2.4 What each purchase sets (var110==3)

- Buy Rock: FLAG[262]=1, FLAG[684]=1, FLAG[686]=0; +1 rock, −20 (or −19) seeds.
- Fail (not enough seeds): FLAG[685]=1, FLAG[686]=0.
- Fail (rock cap): FLAG[685]=1, FLAG[686]=0.
- Say No-P once (haggle): FLAG[708]=1 (price 20 → 19 for the next Rock attempt).
- Say No-P twice / refuse: FLAG[699]=1 (chant loop; affects next entry's sprite
  chunk only — see §3).
- FLAG[686] is set to 1 at shop entry and cleared on any purchase/failure; it is a
  transient "in-shop" flag, not a gate.

---

## §3. Gate condition — is there anything that makes the boy stop blocking?

**No.** Evidence:

- Setup B is the only code that places the boy, and it places him at (7,9) in every
  branch (§1.1). FLAG[684] (bought Rock), FLAG[685] (failed purchase), and FLAG[699]
  (refused shop) change only which compressed sprite chunk is loaded and (for 699)
  the anim pointer. None of them moves him, despawns him, or changes his record.
- The full 2.13 script was walked (dispatch SWITCH n=8 at `0x08064689`: sel-1 →
  `0x08064af0`, sel-2 → `0x08064bc7`, sel-3 → `0x08064c5a`, sel-4 → `0x08064c96`,
  sel-5 → `0x08064ceb` shop, sel-6 → `0x080654c3`, sel-7 → `0x0806554e`, sel-8 →
  `0x08065678` cart). **No handler writes a flag/VAR that setup B reads to move the
  boy, and no handler re-places ent 16.**
- The monkey/banana chain (FLAG[160] → fed → FLAG[259], VAR[423]) is already complete
  and is what produced VAR110=3; it does not affect the boy.
- Liber-T (2.14) has not happened yet and cannot affect 2.13's setup retroactively;
  nothing in 2.13 reads a Liber-T flag.
- The intended vanilla route to 2.14 **is** past the boy's area via the sel-2
  Up-trigger (§4). The boy is a shopkeeper standing next to the path, not a gate.
  There is no "buy something and he steps aside" mechanic in the script.

So: **while var110==3 (and in every other var110 value), the boy never stops
blocking in the script layer, because in the script layer he never blocks at all**
— he is a static NPC at (7,9) and the path around him is open. If the live game
nevertheless stops the player, the cause is outside the script layer (§1.5, §5).

---

## §4. Sel-2 trigger vs the boy

- Trigger (from s213, confirmed here by re-decoding the attr blob `0x082aa8d4`,
  stride 48, 42 rows): Tile-B `0xf880`, **row 9, cols 8–10**; the handler requires
  feet **(8, 9, or 10, 12), facing north, hold Up** → RELOAD 14 at `0x08064c58` →
  2.14 spawn (7,8). No VAR110/VAR416/flag gating; AUTO, so no record can override it.
- Attr map re-checked for the exact tiles in question (all `0x0000` = open):
  - (5,12) `0x0000` — the east step from (4,12) is open in the map.
  - (9,14), (10,14), (11,14) `0x0000` — the north steps from (9/10/11, 15) are open.
  - (8,12), (9,12), (10,12) `0x0000` — the trigger approach row is open.
  - Row 9, cols 8–10 `0xf880` (trigger); row 9, other cols `0xf000` (solid).
  - Row 11, cols 3–7 `0x0004` (ACTION sel-4 X-spots, not walls); col 2, rows 10–24
    `0x0401` (sel-1 west edge → 2.12); row 25 `0xf000` (south wall).
- The boy's record rect (tiles x [2,11), y [7,13)) **does not cover the trigger
  approach** in any case, and — as shown in §1.3 — the rect is skipped by the only
  code that reads it, so it cannot block walking or the trigger.
- The boy's entity tile (7,9) is adjacent to, but not on, the trigger approach
  (8–10, 12). In tile terms he does not overlap the trigger. The trigger is a
  Tile-B feet+facing check, independent of any NPC.
- **Conclusion:** the sel-2 trigger is reachable in principle and is not gated by
  the boy. The live block is in the **approach** (rows 13–15), not at the trigger,
  and not in the tile map.

---

## §5. Live prescription

### 5.1 Decisive test first (do this before anything else)

**Read ent 16's live position while walking north.** Use a Lua dump (or the
existing position overlay) to read the entity array entry for ent 16 — base
`0x03002d88`, stride `0x68`, so ent 16 is at `0x03002d88 + 16*0x68`; its fixed-point
position is the u32s at +`0x18` (x) and +`0x20` (y), pixel = value >> 16. Stand at
feet (9,15), note ent 16's (x,y), then hold Up (+Tab) and note it again each second.

- **If ent 16's (x,y) changes from (56,72) as the player walks north** (e.g. it
  tracks the player's column at y≈112): the boy moves **natively**. Record the
  positions and the exact feet row where he starts moving. That is a native
  behaviour routine, and the next step is to find it (candidate: the per-frame
  entity update / behaviour dispatch — not decoded here). Do not keep pushing north
  into him; note the trigger row and stop.
- **If ent 16 stays at (56,72)** while the player is blocked: the "boy" the player
  sees moving is **not ent 16**. Check the brother's entity and ent 17 the same way,
  and re-read the screenshot against the fixed boy position (7,9) with the camera
  offset accounted for. The block is then a different entity's collision (most
  likely the brother, who follows the player) or a misread.
- Also confirm the block is real and not an input/pause artifact: check the emulator
  is not paused (status-bar pause icon) and use a sustained Up+Tab hold, since
  single taps are often dropped at the current 3–6% frame rate.

### 5.2 If the boy is confirmed static (ent 16 stays at (7,9))

Then the north path is open and the block is an entity collision or a misread.
Try, in order:

1. **Far-east column.** Walk north at **column 13–15** (well east of the boy's
   x=56) to row 12, then walk west along row 12 to feet (8–10,12), face north,
   hold Up (+Tab) → RELOAD 14. If the block was the boy's x-range, the far-east
   column clears it. (If west along row 12 is itself blocked near col 8–10, note
   the exact feet where it stops — that bounds the collision.)
2. **Re-approach from the west corridor.** From (4,12), walk east along row 12 to
   (8,12) (the map says (5,12) is open; if east still fails, note whether the
   failure is at a specific column — that distinguishes a wall from an NPC).
3. **Separate the brother.** The brother trails the player; if he is the one
   physically in the way, walk north in short bursts so the brother stays south,
   or approach the corridor from the east side so the brother trails to the east.
   (Provisional — the brother's exact collision behaviour was not decoded.)

### 5.3 What NOT to do

- **Do not farm seeds to buy the Rock.** It costs 20 (19 haggled), the player has
  15, and buying it does not move the boy (§2, §3). The Rock is a normal shop item
  ("It doesn't seem mysterious…"), not a key.
- **Do not re-enter 2.13 expecting the shop flags to help.** FLAG[684]/[685]/[699]
  only change the next entry's sprite chunk; the boy returns to (7,9).
- **Do not use Digdig in 2.13 while escorting.** Confirmed live: the brother
  intercepts it ("Um...will you take me to my house, please?") in both 2.12 and 2.13.
- **Do not walk west onto cols 0–2** (sel-1 → 2.12) expecting a new route, and do
  not walk north into (14,6) in 2.9 (sel-9 deadlock — proven, see the sel-9 report).

### 5.4 Fallback if the north path is truly impassable

The player is in a pocket (2.12 ↔ 2.13, with 2.9 a dead end). The only other
2.13 exit is the **cart (sel-8 → 2.16)**, which needs the Oilcan (FLAG[159]).
The Oilcan is sold in 2.9's sel-14 shop (5 seeds; the player has 15). Route:
2.13 → 2.12 (sel-1 west) → 2.9 (sel-1) → find the sel-14 shop trigger
(**unresolved** — that trigger is still an open static question; do not walk north
into (14,6)) → buy Oilcan → back to 2.12 → 2.13 → cart → 2.16. From 2.16 the
route onward is not yet traced. This is a fallback, not a recommendation — the
north path should work once the real blocker is identified, and the 2.9 shop
trigger is unproven. The longer-term bypass (world map → Sunny → 2.0 hub menu
choice 6 → RELOAD 14 → 2.14 directly) is only reachable once the player can get
to the world map, which itself requires leaving this pocket.

### 5.5 If the boy is confirmed to move natively

Stop and report the ent-16 positions and the trigger row. Do not force the north
path. The next static step is to decode the per-frame entity update and the
behaviour dispatch for ent 16's anim/type, to find the approach routine and its
gate (radius/rect, VAR/flag). That routine was not found in this session and is
the single most important open item from this trace.

---

## §6. Notes, corrections, and open items

### Corrections to prior notes (from this trace)

- **Seeds = 15, not 23.** The "23" is `learned_count` (23 words learned). The Rock
  failure is correct behaviour (15 < 19/20). (Handoff brief §"Seeds = 23" is
  superseded.)
- **0x0f operand layout corrected.** The 0x0f command is **14 bytes**; the
  anim/sprite pointer is the u32 at **+10**, not +12. (Earlier sboy scripts read
  +12, producing garbage pointers like `0xf10c086a`.) Correct values used here:
  boy anim `0x086acc70`, FLAG[699] boy anim `0x086ad054`, ent 17 anim `0x086accd7`,
  ent 10 anim `0x0867e4e5`, ent 13 anim `0x08684da8`. The `0x0806cc70` /
  `0x0806988f` "behaviour function" in `sboy_h.py` is void (it was disassembling
  data at a wrong address — the garbage output with `vcge.f32`/`bkpt` confirms it).
  The anim pointers are **sprite data** (`0x086aXXXX`), not code.
- **Ent 10/13 are cart followers, not the brother and not the boy.** The shared
  follower scripts (A: ent 10, B: ent 13) are started only by the cart handler
  (`0x080657dd`), not by room setup. They are inactive on this visit.
- **The s213 "record rect" reading is refined.** The rect test is only called from
  the NPC (interaction) scan, and beh-2 records are skipped by that scan. The
  record geometry (pixel/origin form) from s213 stands, but the record has no
  walking-blocking role.

### Open items (not resolved here)

1. The native per-frame entity update and behaviour dispatch (what, if anything,
   moves ent 16 toward the player). Needs a live ent-16 position trace (§5.1) first.
2. The exact native that loads the seed count into VAR[9] (and rock count into
   VAR[11]) before a shop price check. (All three shops use VAR[9] identically, so
   the identity "VAR[9] = seeds at check time" is well supported; the loader is
   provisional.)
3. The 2.9 sel-14 (Oilcan) shop trigger — needed only for the §5.4 fallback.
4. The `0x35` op's exact semantics (it loads an LZ77 blob from a ROM pointer; the
   two tables A/B differ cosmetically). Not needed for the block.
5. Which entity slot the brother occupies in 2.13, and his exact follow/collision
   behaviour (relevant if §5.1 shows ent 16 is static).

### Key addresses (for the parent / follow-up)

- 2.13 dispatch SWITCH n=8: `0x08064689`; sel-5 shop: `0x08064ceb`; sel-2 trigger
  handler: `0x08064bc7` → RELOAD 14 at `0x08064c58`.
- Rock price/check: `0x08064e39` (VAR[11]>=50 → `0x08064f8b`; FLAG[708] → `0x08064e5f`,
  price 19; else price 20; VAR[9] < price → `0x08064f17` fail). Purchase body
  `0x08064e72` (FLAG[262]=1, FLAG[684]=1). Fail `0x08064f17` (FLAG[685]=1).
  Haggle (No-P): `0x08064de2` (FLAG[708]=1). Refuse: `0x08064e18` (FLAG[699]=1).
- Setup B: `0x08064880`; boy placements `0x080648a5` / `0x080648bd` / `0x080648d5`;
  op-0x35 tables A `0x082aaad8`, B `0x082aab10`. Ent 10/13 placement (VAR40==14):
  `0x08065b14`, caller `0x08064a08`.
- NPC scan `0x08007e28` (beh-2 skip at `0x08007e3c`); rect test `0x08007fa0`;
  circle test `0x08007ed4`; selector update `0x0800689c`; TileToSelector `0x0800761c`.
- Follower native `0x0804a24d` (entity array base `0x03002d88`, stride `0x68`;
  target array `0x0201D0B0` = WORDVAR base; state bytes `0x02003990 + arg0`).
  Shared follower-start `0x084acca7`; cart start `0x080657dd`.
- Attr blob `0x082aa8d4` (LZ77, stride 48, 42 rows); trigger `0xf880` row 9 cols 8–10.
- RAM: seeds u16 `0x0201D0C2`; rocks u16 `0x0201D0C6`; learned u8 `0x03003DB0`;
  VAR[9] = byte var 9 at `0x02003999`; VAR[11] at `0x0200399b`; VAR[110] at
  `0x020039fe`; entity array `0x03002d88`; hit entity `0x03002164`;
  produced selector `0x03001fac`.

### Scripts (all in `~/workspace/hamtaro/`)

- `sboy_a.py` — shop handler walk (sel-5, both branches, menus, texts).
- `sboy_b.py` — banana branch walk (var110==2) + rock-branch menu walk.
- `sboy_c.py` — Rock purchase/fail branches, FLAG[708]/VAR[11] branches, shop helpers.
- `sboy_d.py` — Thumb BL-caller census (NPC scan / rect / circle / TileToSelector
  each have exactly one caller) + VAR[9]/VAR[11]/FLAG[262,684,685,686,687,699,708]
  script census.
- `sboy_e.py` — Capstone disassembly of selector update, NPC scan, rect test, circle
  test; first (wrong-offset) 0x0f dump.
- `sboy_f.py` — literal pool, boy anim struct (wrong address — see §6), op-0x26
  census, full 0x0f dump (wrong anim offset — see §6), setup-B helper walk.
- `sboy_g.py` — shared 0x26 routine + parallel scripts A/B; callers of ent 10/13
  placement and shop helpers.
- `sboy_h.py` — anim-struct reads and disassembly at wrong addresses (void — see §6).
- `sboy_i.py` — setup-B FLAG[684]/[685]/[699] branches; ent 10/13 placement routine.
- `sboy_j.py` — op-0x35 tables A/B dump; setup VAR[19]/VAR[110] branches.
- `sboy_k.py` — attr-map re-decode for rows 9–25, cols 2–13 (key tiles); setup
  VAR[110] branches.
- `sboy_l.py` — follower native `0x0804a24d` disassembly (first half).
- `sboy_m.py` — callers of shared 0x26 routine and of `0x084aa082`; follower-native
  literal pool (first attempt, misaligned — corrected in `sboy_o.py`).
- `sboy_n.py` — follower-native literals (misaligned attempt); cart sel-8 handler walk.
- `sboy_o.py` — follower-native literals (correct, aligned); cart menu cases 1–2.

### How this report was produced

Static-only. No emulator input, no savestate load/save, no RAM-log modification,
no repo change, no push. All findings are from `hamtools.events.walk` of the base
ROM, Capstone disassembly of the cited natives, and the s213 attr-map decode.
Anything labelled "provisional" above is an inference from code shape, not a
traced fact, and is marked as such.
