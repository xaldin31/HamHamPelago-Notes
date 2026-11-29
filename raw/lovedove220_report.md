# Lovedove / 2.20 trace report (lib6)

Static ROM analysis only. No emulator, savestate, or repo touched.
Scripts: `lib6_a.py`–`lib6_m.py` in `~/workspace/hamtaro/`.
Live state assumed: scene 2,20, VAR123=4 (prologue fired), VAR416=5, VAR125=2,
VAR56=1, FLAG135=1, FLAG16=1, FLAG235=1, FLAG13=0.

## 1. Headline — FLAG13 is a live button flag, not a lesson flag

The s213 guess ("FLAG13 is set by native code, most likely by the Lovedove
lesson/prologue") is **wrong**. FLAG13 is recomputed from the live button state
on every sel-1 / sel-2 / sel-11 trigger, and no lesson, NPC, or tile sets it.

- Whole-ROM op `0x46` census: **zero writes to FLAG13** (reconfirmed).
- Both sel-1 (`0x0806b4bd`) and sel-2 (`0x0806b578`) handlers, and the sel-11
  handler (`0x0806b777`), **start** with NATIVE `0x080498f5`, then test the
  flags with op `0x33`.
- Native `0x080498f5` (disassembled, `lib6_g.py`/`lib6_i.py`):
  reads `[0x03001f54]` (u16 button mask), calls lookup `0x08009754` twice
  (r4 = lookup(mask&0xf0, index 0) = **held** buttons;
  r0 = lookup(mask&0x30f, index 1) = **newly pressed** buttons),
  result = r0|r4, then writes flags u16 at `0x03002170` =
  `(result<<6) | (old & 0x3f)` — i.e. **flags 6–15 = the 10-bit result**,
  flags 0–5 preserved. Lookup reads the button-state array at `0x03000820`
  (index 0 = held, index 1 = newly pressed), maintained by the input function
  at `0x08009614` (r5 = 0x3ff & ~KEYINPUT, active-high pressed buttons).
- Button→flag mapping (GBA KEYINPUT bits: 0=A, 1=B, 2=Select, 3=Start,
  4=Right, 5=Left, 6=Up, 7=Down, 8=R, 9=L; flag (6+k) = button bit k):
  **FLAG10 = Right held, FLAG11 = Left held, FLAG12 = Up held,
  FLAG13 = Down held, FLAG14 = R pressed, FLAG15 = L pressed** (FLAG6–9 =
  A/B/Select/Start pressed).
- The mask `[0x03001f54]` is set by the function at `0x08049830`
  (`[0x03001f54] = (u16 at 0x03001180) & 0x3ff`; boot init at `0x080006d6`
  zeroes it). The directional branches of sel-1/sel-11 prove the mask
  includes `0xf0` (directions) in this room, so **holding Down sets FLAG13**.
- Consequence: the native **overwrites** flags 6–15 on every trigger, so
  FLAG13 has no memory. A one-shot RAM force of FLAG13 would be cleared by
  the next trigger; the correct live procedure is to **hold Down** while
  triggering sel-2 (see §3). No Lovedove lesson is needed for the exit.

## 2. VAR123 state machine (2.20 entry script `0x0806b170`)

Setup routine `0x0806b26b`:

- VAR[41]=0, FLAG[716]=0, FLAG[696]=0; VAR[430] handling; FLAG261 logic.
- VAR[123]==0 → 1 (`0x0806b2b9`).
- **VAR[40]==14 → VAR[123]=4** (`0x0806b2cc`) — the prologue. Live-confirmed.
  (VAR40 holds the *previous* subscene at entry; arriving from 2.14 gives 14.)
- VAR[123]==5 → 6 (`0x0806b2df`).
- Whole-ROM VAR123 writer census — only 6 writes:
  `0x0806b2b9`=1, `0x0806b2cc`=4, `0x0806b2df`=6, `0x0806c13a`=5,
  `0x0806c68f`=2, `0x080df4c4`=3 (different room).
- VAR123=5 is written only in routine `0x0806c0e0` (`0x0806c13a`), which has
  **zero script CALL/JMP callers** — dead by script. The setup's
  VAR123==5→6 branch is therefore also dead by script.
- VAR123=2 is written in the case-5 (word-48) flow at `0x0806c68f`.
- VAR123=3 is written only at `0x080df4c4` (different room); the
  VAR123==3 region (`0x0806c1ef`) sets **FLAG391=1** (`0x0806c24c`) when
  FLAG391==0. FLAG391 is already 1 in the live run.

## 3. Exit tiles — live blob `0x082c9504` (VAR123=4)

Attr-blob install routine `0x0806d70d`: op `0x29` VAR[123], then SWITCH n=6
(1-based) → `0x0806d72b` / `0x0806d735` / `0x0806d73f` / `0x0806d735` /
`0x0806d735` / `0x0806d749`, each an op `0x07` LZ77 install to attr-map RAM
`0x0201e2d0`:

| VAR123 | blob | note |
|---|---|---|
| 1 | `0x082c9320` | first-visit; has sel-14/15/16/24/25 |
| 2, 4, 5 | `0x082c9504` | **live blob** |
| 3 | `0x082c96cc` | has sel-9 (47 cells), sel-15/16/24/25 |
| 6 | `0x082c98b8` | has sel-17 at (35,25) |

All blobs are 36 rows × 48 cols (3456 bytes decompressed). Attr tile coords =
overlay/pin feet-cell coords directly (live-verified correction).

Live blob `0x082c9504` selector cells (Tile-A, feet tile):

- **sel-2: row 35, cols 9–27 (19 cells)** — the south-edge exit strip.
  Handler `0x0806b578`: NATIVE `0x080498f5`, then FLAG13==1 → `0x0806b58a`
  (RELOAD 11 → 2.11); else JMP `0x0806b20d` (loop, does nothing).
  **Cleanest feet cell: (35, 18)** (centre of the strip).
  **Live procedure: walk south onto row 35 while holding Down.**
  SEL becomes 2 on the tile; the handler's button test sees Down held →
  FLAG13=1 → RELOAD 11 → 2.11. If the AUTO fire does not trigger on walking,
  stand on (35,18) facing south and press X while still holding Down.
  **No Lovedove lesson, no FLAG13 pre-set, and no word use is required.**
- sel-1: row 13, cols 14–25 (12 cells). Handler `0x0806b4bd`: same button
  test; FLAG12 (Up) → `0x0806b4e7` → **RELOAD 2 → 2.2**; FLAG13 (Down) →
  `0x0806b978` (long VAR425/VAR426 movement sequence); FLAG11/10
  (Left/Right) → `0x0806bb74` (movement sequence, no RELOAD in the walked
  portion, ends back at the main loop).
- sel-11: rows 16 (cols 14–25), 19 (cols 13–26), 22 (cols 12–27) — 42 cells,
  the sunflower-field strips. Handler `0x0806b777` is the **same directional
  dispatcher as sel-1**, except FLAG12 (Up) → `0x0806b7a9` (a 4-stage VAR425
  sequence; VAR425==3 → `0x0806b4e7` → RELOAD 2) and FLAG6 (A pressed) →
  `0x0806b5c2` → generic 4-item word menu (sel-3 handler `0x0806b59c`).
  Hamtaro spawns on a sel-11 cell (22,21). This is the field traversal, not
  an exit by itself.
- Other live-blob selectors: sel-20 (16,13),(19,12); sel-21 (16,26),(19,27);
  sel-22 (22,11); sel-23 (22,28). Handlers at `0x0806be26`/`0x0806be58`/
  `0x0806be8a`/`0x0806bebc` (not walked; single-cell field-corner triggers,
  none JMP to the sel-4/sel-5 menu).
- Full dispatch SWITCH n=25 at `0x0806b1a7` (1-based): sel 1→`0x0806b4bd`,
  2→`0x0806b578`, 3→`0x0806b59c`, 4→`0x0806b5f2`, 5→`0x0806b650`,
  6→`0x0806b6ae`, 7→`0x0806b6dc`, 8→`0x0806b70a`, 9→`0x0806b730`,
  10→`0x0806b751`, 11→`0x0806b777`, 12→`0x0806bcce`, 13→`0x0806bcf8`,
  14→`0x0806bd22`, 15→`0x0806bd54`, 16→`0x0806bd86`, 17→`0x0806bdb8`,
  18→`0x0806bdd2`, 19→`0x0806bdf8`, 20→`0x0806be26`, 21→`0x0806be58`,
  22→`0x0806be8a`, 23→`0x0806bebc`, 24→`0x0806beee`, 25→`0x0806bf20`.

## 4. The Lovedove lesson — routine, trigger, and why it is NOT reachable now

Lesson routine `0x0806cb49` (shared, 2 callers: `0x0806c466`, `0x0806c6a0`):
teaches three words in sequence, each gated on its learned flag — word **12**
(gated FLAG82), word **77 Lovedove** (gated FLAG147; `0x0806cbaf`: FLAG233=1,
**VAR118=77**, CALL `0x080d01c4`, CALL `0x0806b2e8`, VAR9=77), word **66**
(gated FLAG136). Tail (`0x0806cc2b`): cutscene, **VAR[121]=3** (`0x0806ceb9`),
**FLAG[258]=1** (`0x0806cec4`). No FLAG13 write anywhere in it.
(Lovedove learned flag = 77 + 0x46 = **147**, byte 18 mask `0x04`.)

The lesson is called from the case-5 (word-48) flow: sel-4/sel-5 menu case 5
→ routine `0x0806cacb` → JMP `0x0806c60e` → **VAR[123]=2** (`0x0806c68f`),
CALL `0x0806d735` (install blob `0x082c9504`), FLAG16==0 → `0x0806c1ae`,
else CALL `0x0806cb49` (lesson). FLAG16==1 in the live run, so the lesson
*would* run if the case-5 flow ran.

**But the case-5 flow is not reachable in the live state.** The sel-4/sel-5
handlers (`0x0806b5f2`/`0x0806b650`) open the 6-item menu
(ids `0x0806d759` = bytes `[01 02 03 04 30 00]` = words
[Hamha, Hif-hif, Tack-Q, Digdig, **word 48**, (none)],
preds `0x0806d76c` = `[0x1a00 ×4, 0x3e76, 0x5e76]` = word 48 gated on
**FLAG118** (48+0x46=118); item 6 = NOT FLAG118). The sel-4/sel-5 handlers
are referenced from only two places each outside the dispatch: sel-14
(`0x0806bd22`) JMPs to sel-4, sel-15 (`0x0806bd54`) and sel-17
(`0x0806bdb8`) JMP to sel-5. And **sel-14/15/17 tiles exist only in other
blobs**: sel-14 at (22,13) and sel-15 at (22,26) in the VAR123=1 blob
(`0x082c9320`); sel-15 at (22,17),(22,26) in the VAR123=3 blob
(`0x082c96cc`); sel-17 at (35,25) in the VAR123=6 blob (`0x082c98b8`).
**The live VAR123=4 blob (`0x082c9504`) has no sel-14/15/17 tiles.**
There are only two op `0x20` record-installs in the whole 2.20 script range
(`0x0806b40e`, `0x0806b425`), both using the same reclist (see §5), so no
record supplies sel-4/5/6 either. Sel-6 (word-12 menu, `0x0806b6ae`) is
likewise tile/record-less in the live state.

So: **in the current VAR123=4 state the Lovedove lesson cannot be triggered
by any traced live interaction.** This is a property of the blob, not of the
test-only RELOAD — a natural arrival from 2.14 also sets VAR123=4 (prologue).
The lesson's tiles belong to the VAR123=1/3/6 blobs, i.e. to a different
visit state (plausibly a re-entry after the prologue, or an arrival from a
room other than 2.14). The exact VAR123 advance 4→1/3 is **not traced**;
do not assume it.

## 5. Hamlift / Lovedove NPC

- The active record list (reclist `0x080e26c0`, installed by both op `0x20`
  variants in setup `0x0806b2e8`) contains exactly two records, both for
  **ent 21**:
  - `0x080e26a0`: ent=21, sel=0, shape=1, beh=2 (collision body),
    off=(16,8), ext=(26,12).
  - `0x080e26b0`: ent=21, sel=10, shape=0, beh=0 (X-record),
    off=(16,24), ext=(32,0).
- Sel-10 handler `0x0806b751` opens the **generic 4-item word menu**
  (count=4, ids `0x084aab26`, preds `0x084aab54`) → SWITCH n=4. So ent 21 is
  the only X-interactable NPC in 2.20, and it offers the generic word menu —
  **not** the word-48 menu. Ent 21 is the best Hamlift candidate, but its
  placement tile is not pinned by this trace (placement routine not decoded;
  live entity dump shows idx 13 (17,21), 16 (29,22), 19 (34,22), 24/25/26
  far south, 28 (6,21) — ent 21 was not in that dump's listed set; find it
  live with `ent_dump.lua` and X near it for the sel-10 menu).
- The "Hamlift" for the Lovedove lesson is **word 48**, used via the
  sel-4/sel-5 6-item menu (§4), not a distinct NPC entity in the record list.
  Sel-6 menu (word 12, ids `0x0806d753` = `[01 02 03 04 0c 00]`, gated on
  FLAG82) is the same shape.

## 6. Test-only alternatives (only if the live procedure fails)

- **Sel-2 exit: none needed.** Walk south to row 35 holding Down. If the
  exit still does not fire, first verify live that the active blob really is
  `0x082c9504` (attr tile (35,18) should read `0x0402`) and that SEL becomes 2
  on row 35; then try X while holding Down on (35,18). A one-shot FLAG13
  RAM write (byte `0x03002171` |= `0x20`) is **not** a viable alternative on
  its own — the button-test native overwrites flags 6–15 on the next trigger,
  so it would need a per-frame force (like `force_hamigos.lua`) active while
  the sel-2 handler runs, and holding Down is strictly simpler.
- **Lovedove lesson (word 77 check, not needed for Sandy Bay):** the minimal
  test-only route is to force **VAR123=1** (byte var 123 at `0x02003a0b` = 1)
  and re-enter / RELOAD 2.20 so the setup installs blob `0x082c9320`, then
  trigger sel-14 at feet **(22,13)** or sel-15 at **(22,26)** → 6-item menu
  → case 5 (word 48). Precondition: **FLAG118=1** (word 48 learned;
  flag array byte 14, mask `0x40`) — if FLAG118=0 the menu shows item 6
  ("not learned") instead of word 48, and FLAG118 would itself need forcing
  (byte `0x0300217e` |= `0x40`). After the lesson, verify VAR118=77,
  FLAG147=1 (byte 18 mask `0x04`), VAR123=2, VAR121=3, FLAG258=1.
  Alternatively force the lesson outcome directly (VAR118=77 + FLAG147=1)
  and report it as test-only; do not encode any of this as AP logic.

## 7. What the live side should do next (in order)

1. **Exit first (no lesson needed):** from the 2.20 field, walk south to row
   35 holding Down; cleanest target feet cell **(35,18)**. Expect SEL=2,
   FLAG13=1, RELOAD 11 → 2.11. **Save a 2.11 checkpoint immediately**
   (reuse slot 4 after backing up `sunny2-20-entry` by name; md5-verify).
2. 2.11 → sel-2 → RELOAD 1 → 2.1 → Digdig return hole (feet ON mound
   (11,33); gate FLAG16==0 OR FLAG235==1, live FLAG235=1) → world map →
   Clubhouse → 1.1 entry cutscene (VAR56 1→2) → panic (VAR56=4) or Boss menu
   case 1 → FLAG387=1 → transfer `0x08032b3c` → **FLAG67=1** (byte
   `0x03002178` mask `0x08`) → Sandy selectable → enter Sandy Bay.
3. Lovedove (word 77) is a separate check to revisit after the Sandy Bay
   checkin; it is not on the critical path. Its trigger state (VAR123=1/3/6
   blob) still needs a live/static answer for how VAR123 leaves 4.

## 8. Corrections to earlier reports

- s213 §"FLAG13 … set by native code, most likely by the Lovedove
  lesson/prologue sequence": **falsified.** FLAG13 is a live Down-button flag
  recomputed by native `0x080498f5` on every sel-1/sel-2/sel-11 trigger; the
  lesson routine `0x0806cb49` contains no FLAG13 write, and the prologue
  (`0x0806bff0`) does not set it either. FLAG13 must never be treated as a
  persistent lesson/progress flag in AP logic.
- The sel-2 exit does **not** require the Lovedove lesson, any word use, or
  any NPC interaction — only the row-35 tile plus Down held.
- VAR123=5 (routine `0x0806c0e0`) has no script callers; the setup's
  VAR123==5→6 branch is dead by script. Do not assume VAR123 advances 4→5
  in normal play.

## 9. Addresses index

- Entry script `0x0806b170`; setup `0x0806b26b`; VAR123=4 at `0x0806b2cc`;
  VAR123==5→6 at `0x0806b2df`; room setup `0x0806b2e8`; blob-install
  `0x0806d70d`; dispatch SWITCH n=25 `0x0806b1a7`.
- sel-1 `0x0806b4bd`, sel-2 `0x0806b578`, sel-3 `0x0806b59c`,
  sel-4 `0x0806b5f2`, sel-5 `0x0806b650`, sel-6 `0x0806b6ae`,
  sel-10 `0x0806b751`, sel-11 `0x0806b777`, sel-14 `0x0806bd22`,
  sel-15 `0x0806bd54`, sel-17 `0x0806bdb8`.
- Button-test native `0x080498f5`; button-state array `0x03000820`;
  mask `[0x03001f54]`; mask setter `0x08049830`; input fn `0x08009614`;
  lookup `0x08009754`.
- Lesson routine `0x0806cb49`; Lovedove learn at `0x0806cbaf` (VAR118=77);
  case-5 flow `0x0806c60e`; VAR123=2 at `0x0806c68f`; VAR123=5 routine
  `0x0806c0e0` (write at `0x0806c13a`); FLAG391 writer `0x0806c24c`.
- Blobs: `0x082c9320` (VAR123=1), `0x082c9504` (VAR123=2/4/5, live),
  `0x082c96cc` (VAR123=3), `0x082c98b8` (VAR123=6); attr-map RAM
  `0x0201e2d0`; roomdata `0x0806d780`; room descriptor `0x08466b40`.
- Reclist `0x080e26c0`; records `0x080e26a0` (ent 21 sel-0 beh-2),
  `0x080e26b0` (ent 21 sel-10 beh-0).
- Flag 13 = flag-array byte 1 (`0x03002171`) mask `0x20`; flag 118 = byte 14
  (`0x0300217e`) mask `0x40`; flag 147 = byte 18 (`0x03002182`) mask `0x04`;
  VAR123 byte var at `0x02003a0b`; VAR118 at `0x02003a06`.
