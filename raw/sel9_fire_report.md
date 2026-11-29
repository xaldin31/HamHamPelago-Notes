# sel-9 fire failure — 2.9 → 2.12 (why the reload never completes)

Static-only trace. No emulator, xdotool, savestate, RAM log, or repo touched.
Read-only; nothing pushed.

Live state at time of trace: scene 2 subscene 9 (2.9), VAR416=2, VAR110=3,
VAR40=9, feet (14,17), brother (party ent 12) following. Symptom (3x):
walking north from (14,10) in Tab+Up bursts reaches ~(14,6), the screen goes
black with a circular viewport, the overlay feet/ORIGIN jump to garbage, and
the RAM log stays scene 2,9 after 12 s. Reloading slot 7 restores normal play.

## Verdict (read this first)

**The sel-9 handler deadlocks before the RELOAD ever executes. There is no
live sequence (walking, X, waiting, Tab, moving the brother) that completes
2.9 → 2.12 from this state, because the deadlock is in the script logic,
not in the input or the timing.**

The handler calls the room-transition subroutine at the **VAR96=0 entry
(`0x0806d884`)** instead of the VAR96=1 entry (`0x0806d88d`). That subroutine
pre-loads 2.12's graphics/maps, waits 190 frames, and then CALLs the shared
routine `0x084aa220` a second time. The shared routine ends in a spin-wait
that only exits when **VAR96 != 0**. Since VAR96=0 and nothing can change it
while the handler is spinning, the handler **never reaches the `0x0d RELOAD
12`**. The scene byte stays 2,9 because the reload handler (`0x08001dbc` →
`0x080009f8`, which writes the new subscene to RAM) never runs. The corrupted
screen is the pre-loaded 2.12 graphics/maps displayed over 2.9 — the
room-setup ran *before* the deadlock. The brother is not the cause.

**Do not keep walking north into (14,6). Reload slot 4 (`sunny2-12-happy`,
2.12, VAR110=3) and do not re-enter 2.9 via sel-1.** The alternative route
is in §6. A 1-byte ROM fix exists (§7, for the parent to decide — not applied
here).

Two corrections to the prior s9 report are load-bearing for this conclusion
and are proven in §8: (a) the CALL target in the sel-9 handler is
**`0x084aa220`, not `0x08044aa2`** (the s9 report misread the little-endian
u32); (b) the s9 handler offsets were misaligned after the natives, so the
s9 report missed the second CALL (`0x0806d884`) entirely.

---

## 1. Tile B lookahead for NORTH facing — 3 tiles (PROVEN)

### 1a. The tables (read directly from ROM)

LayerLookup2 (`0x080077bc`, decompile in `return_hole_trace/LayerLookup2.txt`)
computes the facing tile as `feet cell + step[dir] * unit[dir]`:

| dir | unit (`0x08467b98`) | step (`0x08467ba8`) |
|-----|--------------------|--------------------|
| 0 = up | (0, −1) | **3** |
| 1 = down | (0, +1) | 1 |
| 2 = left | (−1, 0) | 3 |
| 3 = right | (+1, 0) | 3 |

LayerLookup1 offsets (`0x08467bb0`) are (20, 28) for all four directions
(feet = origin + (20, 28)). The overlay's `STEPS = {3, 1, 3, 3}` matches
the ROM tables exactly.

**North lookahead = 3 tiles.** The parent's note "overlay shows face() 2
tiles ahead" is not supported by the tables or the decompile; the overlay
code computes `face = feet + 3 * (0, −1)` for up. (A screenshot showing
`face(14,4)` with feet `(14,6)` is a mid-step frame in which the feet cell
was actually (14,7), not a step-2 lookahead.)

### 1b. Which feet row produces sel-9 (verified against the LIVE dump)

Selector logic (TileToSelector `0x0800761c`, decompile-faithful, mode bit 3
= 0 in the live state):

- feet tile bit 10 set → selector = feet tile & 0x3f
- else facing tile bit 11 set → selector = (facing tile & 0x3c0) >> 6
- else (facing bit 11 clear, mode bit 3 clear) → no dispatch

Applied to the live dump (`/tmp/attr_2.9.txt`, script `sf_a.py`), col 14,
facing north:

| feet | facing tile | selector |
|------|-------------|----------|
| (14,17)…(14,8) | 0x0000 | none |
| (14,7) | (14,4) = 0xe000 (bit 11 clear) | none (mode bit 3 clear) |
| **(14,6)** | **(14,3) = 0xfa40 (bit 11 set, bits 6–9 = 9)** | **sel-9** |
| (14,5) | (14,2) = 0x0000 | none |
| (14,4) | (14,1) = 0x0000 | none (feet tile 0xe000, bit 10 clear) |

**The only feet cells that produce sel-9 facing north are
(12,6), (13,6), (14,6), (15,6), (16,6)** — row 6, directly below the
0xfa40 row (row 3). There are **no sel-8 producers facing north anywhere**
in the live map. The trigger is exactly feet row 6, cols 12–16, facing
north; the corruption "around (14,9)–(14,6)" is the 0.8 s burst landing on
row 6.

X (A) at (14,6)/(14,7) cannot produce sel-9: the record scan
(InteractionScan `0x08007e28`) runs *after* the tile path and overwrites
the selector on a hit, and the ent-27 sel-2 record rect (12,4)–(40,24)
covers the whole gate area — so X always yields sel-2 → generic menu.
Walking (AUTO, no X) is the only way sel-9 is produced, and it *is*
produced at row 6. The handler then runs — and deadlocks (§4).

---

## 2. What the sel-9 handler's natives and CALL do

### 2a. Walker-corrected handler (the s9 offsets were misaligned)

The s9 report mis-aligned the handler after the two `0x1c` natives (each
native returns the operand-byte count it consumes: `0x08049991` returns 2,
`0x08017465` returns 3) and treated `0x0f` as 8 bytes (it is 14). The
hamtools walker gives the true command boundaries (`sf_a.py`):

```
0x0806065b  31  VAR[110] >= 1 -> 0x08060669        (VAR110=3, so skip next)
0x08060665  46  FLAG[251] = 0                      (skipped when VAR110>=1)
0x08060669  1c  NATIVE 0x08049991, operand u16 = 2
0x08060670  41  01 60 00 ac 1f 00 03                 (VAR96 = [0x03001fac])
0x08060678  1c  NATIVE 0x08017465, operand 01 2b 6e
0x08060680  0f  PLACE-ENT 1e 01 71 50 00 ea ff 16 00 73 44 6b 08
0x0806068e  2e  WORDVAR[34] = 96
0x08060693  2e  WORDVAR[35] = 32
0x08060698  1e  CALL 0x084aa220                     (NOT 0x08044aa2 — see §8)
0x0806069d  11  1e 00 00 00 00 00                    (set entity 30 animation)
0x080606a4  1e  CALL 0x0806d884                     (VAR96=0 entry — THE BUG)
0x080606a9  46  FLAG[690] = 0
0x080606ad  33  FLAG[724] == 0 -> 0x080606be
0x080606b5  0b
0x080606b9  0c  -> 0x080606c2
0x080606be  0b
0x080606c2  0d  RELOAD 12                          (NEVER REACHED)
```

### 2b. Native `0x08049991` (code `0x08049990`) — button read + selector clear

```asm
push {r4,lr}; r4 = u16 operand (here 2)
r0 = fn 0x08009754(r0=2, r1=0)     ; returns [0x03000820] & 2 (live button bits)
r0 = (u16)result
bl 0x08049948(r0, r1=2)            ; clears selector [0x03001fac] = 0, bit-counts
r0 = 2; return                      ; consumes 2 operand bytes
```

`0x08009754` reads a halfword of `0x03000820` (the live button/input
mirror) selected by its second argument, ANDs it with the u16 operand.
`0x08049948` writes 0 to the selector at `0x03001fac` and does a short
bounded bit loop. **No wait, no loop, no follower read. Returns immediately.**

### 2c. Opcode `0x41` — `VAR96 = selector`

Handler `0x08003978` (`sf_c.py`): copies its 7 operand bytes into a
descriptor at `0x030005e8`, then copies N = descriptor[1] bytes from the
source pointer at descriptor[4] to byte-var base `0x02003990` + u16 at
descriptor[2]. For the sel-9 operand `01 60 00 ac 1f 00 03`: N=1, dest var
96, source `0x03001fac` (the produced selector). **So `VAR96 = 9` at this
point.** (It is overwritten to 0 by the `0x0806d884` entry later — §4.)
The `0x41` also sets the map-loader dirty flag `0x03000014 = 7` and clears
`0x03000010`. The same `0x41` (`41 01 60 00 40 2c 00 03`, source
`0x03002c40`) opens every room entry, including 2.9 and 2.12.

### 2d. Native `0x08017465` (code `0x08017464`) — entity position compare

Literal-resolved disassembly (`sf_j.py`):

- `r5 = operand[0]` (1), `ip = operand[1]` (0x2b = 43),
  `r7 = byte var [0x02003990 + operand[2]]` with operand[2] = 0x6e = 110,
  i.e. **it reads VAR110**.
- `r0 = [0x03002d88]` (entity array base). It compares **entity 13**
  (base + 0xa9*8 = base + 0x548 = 13 × 0x68) against **entity 10**
  (base + 0x82*8 = base + 0x410 = 10 × 0x68): first their `+0x18`
  x-coords (`(x13 − x10) >> 16`), then their `+0x20` y-coords, and
  derives a direction code (2 / 3 / `operand[0] − 1`).
- Returns 3 (consumes 3 operand bytes).

It reads two entity structs' positions and VAR110. **It does not read the
follower's tile, does not test whether the brother blocks anything, and
does not wait or loop.** Which in-game entities are indices 10 and 13 in
2.9 is not pinned (the live entity list was not dumped), but the native
cannot stall the handler regardless of what it computes.

### 2e. Opcode `0x0f` — place entity 30

Handler `0x080021c0` (`sf_b2.py`): operand = entity, two bytes, 6 bytes
(copied to a buffer), 4 bytes (an animation-script pointer). For sel-9:
entity **30** (`0x1e`), animation pointer `0x08084473`. It calls the
entity-placement helpers (`0x0800ae4c`, `0x0800b018`, `0x0800b02c`,
`0x0800b054`, `0x0800af00`, `0x0800af54`). This is the most likely source
of the overlay's garbage ORIGIN/feet: it (re)positions entity 30 while the
screen is still showing 2.9. Whether entity 30 is the player, the brother,
or another NPC is not pinned statically — but it is a placement, not a
gate, and it does not block the reload.

### 2f. The CALL target is `0x084aa220`, not `0x08044aa2` (CORRECTION)

The handler bytes at `0x08060698` are `1e 20 a2 4a 08`. As a little-endian
u32 the target is **`0x084aa220`**. The s9 report's `0x08044aa2` is a
misread (it would be bytes `a2 4a 04 08`). Consequences:

- `0x084aa220` **is** a walked script routine, called from **~90 sites**
  across the ROM (`sf_e.py`). `0x08044aa2` is native Thumb code with
  **zero** script callers — it is unrelated.
- The s9 claim "CALL `0x08044aa2` does X with wordvar34=96, wordvar35=32"
  is void. `wordvar34/35` are the standard exit-coordinate pair set before
  the shared routine (cf. the working 2.12 sel-1 Left branch, which sets
  wordvar34=32, wordvar35=128 before the same CALL). Their exact use inside
  `0x084aa220` (via its `0x13` commands and native `0x0801165d`) is not
  fully decoded, but they are inputs to the shared routine, not a spawn
  in themselves.
- The shared routine `0x084aa220` (`sf_g.py`): `0x0a`, native
  `0x0801165d` (reads a layer-descriptor bit, calls `0x08001478`), flag-19
  branches to three `0x13` commands, all converging on the tail:
  ```
  0x084aa2af: 05                                   ; yield one frame
  0x084aa2b0: 30 VAR[96] == 0 -> 0x084aa2af       ; spin while VAR96 == 0
  0x084aa2ba: 1f                                   ; return (only if VAR96 != 0)
  ```
  This tail is a **spin-wait on VAR96 != 0**. It is the deadlock (§4).

---

## 3. What the 2.12 RELOAD-12 entry does on arrival

Entry `0x080636b4` (`sf_d.py`):

```
0x080636b4  1e CALL 0x08063a74   (setup A — VAR40 / flag guards, see below)
0x080636b9  1e CALL 0x08063765   (setup B — graphics + maps, see below)
0x080636be  05 yield
0x080636bf  21                   (player/interaction loop)
0x080636c0  41 VAR96 = [0x03002c40]
0x080636c8  30 VAR[96] == 0 -> 0x080636ed   (normal: 8-way sel dispatch)
0x080636d2  28 selector = [0x03002c40]
0x080636d7  1d SWITCH n=5                 (special arrival / dest-menu path)
0x080636ed  1d SWITCH n=8                 (sel-1..8 dispatch)
```

### 3a. Setup A (`0x08063a74`) — VAR110 is safe

```
VAR[40] == 9  -> 0x08063a91 ; VAR[40] == 21 -> 0x08063a91
0x08063a91: 0b ; 0x08063a99:
  33 FLAG[246] == 1 -> 0x08063ab1        ; if flag 246 already set, skip
  2d VAR[110] = 1 ; 46 FLAG[246] = 1 ; 46 FLAG[16] = 1 ; 2d VAR[19] = 2
0x08063ab1:
  33 FLAG[259] == 1 -> return           ; if flag 259 set, skip
  2d VAR[423] = 1 ; return
```

- If flag 246 were 0, setup A would clobber VAR110 to 1. But flag 246 is
  set by setup A itself on the first 2.12 entry, and the parent has entered
  2.12 before with VAR110=3 intact — so **flag 246 = 1 and VAR110 stays 3**.
- If flag 259 were 0, setup A would set VAR423=1 (monkey present). Flag
  259 = 1 in the live state (monkey fed/gone), so the monkey stays gone.
- On arrival in 2.12 from sel-9, setup A is a no-op. **The entry does not
  expect the player without a follower** — there is no follower/party check
  anywhere in the entry.

### 3b. Setup B (`0x08063765`) — graphics + maps

Loads 2.12's tile graphics into VRAM (`0x082a1918` → `0x06004000`, plus
`0x35`/`0x34` tile loads), palettes, and installs **0x14 maps 0x18 (layer
0), 0x1c (layer 1), 0x16 (layer 2), 0x17 (layer 3)**. Note: **0x18/0x1c
are 2.12's maps** — the s9 report's attribution of them to "2.9 var416=1"
is wrong (see §8). The attribute map (`0x082a57b8` → `0x0201e2d0`) is
loaded by 2.12's sel-8 handler (`0x080641e8`, op `0x07`), not by the entry;
2.9 has no op `0x07`, which is why it inherits 2.12's map.

### 3c. Arrival spawn

The entry itself places no entity. The arrival position is determined by
the exiting handler's `0x0f` (place entity 30) and the shared routine
`0x084aa220` (wordvar34=96, wordvar35=32). The exact 2.12 arrival tile
is not pinned statically (the shared routine's use of wordvar34/35 is
not fully decoded), but by analogy with the working reverse trip
(2.12 sel-1 Left sets wordvar34=32, wordvar35=128 for the 2.9 arrival at
feet (14,11)), wordvar34/35 are the arrival coordinates in pixels
(96, 32) → tile (12, 4) in 2.12. **Provisional.**

---

## 4. The deadlock — why the reload never completes (PROVEN)

### 4a. The full sel-9 path, with VAR96 tracked

| step | command | VAR96 afterwards |
|------|---------|------------------|
| 1 | `0x31` VAR110>=1 (VAR110=3, skip flag-251 clear) | unchanged |
| 2 | native `0x08049991` (button read, selector clear) | unchanged |
| 3 | `0x41` — VAR96 = selector (9) | **9** |
| 4 | native `0x08017465` (entity 13 vs 10 compare) | 9 |
| 5 | `0x0f` place entity 30 | 9 |
| 6–7 | wordvar34=96, wordvar35=32 | 9 |
| 8 | **CALL `0x084aa220` (1st)** — tail spin exits immediately (VAR96=9) | 9 |
| 9 | `0x11` set entity 30 animation | 9 |
| 10 | **CALL `0x0806d884`** — first command is `2d VAR[96] = 0` | **0** |
| 11 | CALL `0x0806d8a1` (room setup: 2.12 graphics/maps into VRAM) | 0 |
| 12 | CALL `0x0806d9a6`: **wait 100 frames, wait 90 frames** (op `0x02`, §4c), native `0x08049679` (wordvar34/35 = entity 10 x/y), **CALL `0x084aa220` (2nd)** | 0 |
| 13 | **2nd CALL `0x084aa220` tail: `05; 30 VAR96==0 -> yield` — SPINS FOREVER** | 0 |
| — | `0x46` flag 690=0, `0x33` flag 724, **`0x0d` RELOAD 12** | *never reached* |

### 4b. Why the spin never exits

The spin yields one frame (`0x05`) per iteration and re-tests VAR96.
VAR96 can only change if something writes it. The writers are:

- Script `0x2d` / `0x41` writes — the only script running during the
  spin is the spinning handler itself (foreground interpreter). No other
  script command executes.
- Native `0x08049ed1` (Digdig zone → VAR96) — only runs when the player
  uses Digdig; the player is frozen (the `0x21` player loop exited when
  the handler started), so Digdig cannot be used.
- **Background scripts (op `0x26`) — there are none in 2.9.**
  A whole-ROM walk finds **zero** `0x26` commands rooted in 2.9
  (`sf_l` check). Nothing runs in parallel that could set VAR96.
- The tile selector writes the *selector* (`0x03001fac`), not VAR96,
  and it does not run during a handler (it runs inside the `0x21` loop).

**Therefore the spin is infinite.** The handler never reaches the `0x0d`,
so `0x080009f8` never writes the new subscene to `[0x03002c48]` /
`[0x03001f58]` — which is exactly why the RAM log (which reads those two
bytes) stays scene 2, subscene 9. This is a **soft-lock, not a freeze**:
the `0x05` yields let the game keep rendering frames (the overlay keeps
updating, the emulator CPU stays busy), but the player cannot move and
the scene never changes. Waiting 12 s (or any length of time) cannot
help, because the spin has no timeout.

### 4c. The 190-frame wait is real but is NOT the stall

`0x0806d9a6` does `02 64 00` (wait 100 frames) then `02 5a 00` (wait 90
frames). The `0x02` handler (`0x08001580`, `sf_g.py`) is a genuine
frame-count wait: first call loads the u16 count into the counter at
`0x0300001a`, each subsequent frame decrements it, and it ends at 0.
190 frames = 3.2 s of game time (≈ 53–106 s of wall time at the
emulator's 3–6% normal speed, much less under Tab). This wait elapses
*before* the deadlock, so it is not the cause of the permanent stall —
but it does mean the corruption appears several seconds (game time) after
the sel-9 fires, which can make the stall look like "the transition
started and then hung" rather than "the handler never finished."

### 4d. What the corrupted screen actually is

The room-setup `0x0806d8a1` (called from `0x0806d884`) loads 2.12's tile
graphics into VRAM and installs 2.12's `0x14` background maps (0x18/0x1c)
**while the display is still showing 2.9**. So the screen shows 2.9's
map rendered with 2.12's tiles/palettes — garbled, mostly black. The
"circular viewport" is most plausibly 2.12's background/map showing
through the 2.9 viewport (the exact circular shape's origin is **not**
fully traced — provisional). The overlay's garbage feet/ORIGIN come from
the `0x0f` entity-30 placement and the entity array being in a
transitional state. **It is not the reload starting and failing** — the
reload never starts. The `0x0d` handler (`0x08001dbc`, `sf_b2.py`) itself
is short and cannot stall: it calls `0x080009f8` (sets pending
scene/subscene immediately), optionally saves if scene 1–9 and flag 1 is
set, then calls `0x0800ace4`/`0x0800ad0c` (bounded entity-list rebuilds,
no waits).

### 4e. The control case — the WORKING exit proves VAR96 is the variable

The 2.12 sel-1 Left branch (the exit the parent already used successfully
to reach 2.9) is the exact same subroutine, called at the *other* entry:

```
0x08063bf6  1e CALL 0x084aba08
0x08063bfb  2e WORDVAR[34] = 32
0x08063c00  2e WORDVAR[35] = 128
0x08063c05  1e CALL 0x084aa220        (VAR96 = ? — returns; see note)
0x08063c0a  0b
0x08063c0e  1e CALL 0x0806d88d        (VAR96=1 entry)
0x08063c13  0d 09 RELOAD 9            (completes — parent did this live)
```

Call-site census over the whole ROM (`sf_i.py`):

| entry | call sites in the entire ROM |
|-------|------------------------------|
| `0x0806d884` (VAR96=0) | **exactly 1** — the sel-9 handler (`0x080606a4`, roots 2.9) |
| `0x0806d88d` (VAR96=1) | **exactly 1** — the 2.12 sel-1 Left branch (`0x08063c0e`, roots 2.12) |

The two entries differ **only** in the VAR96 value they set before the
identical room-setup + waits + second `0x084aa220` call. The VAR96=1
call completes; the VAR96=0 call deadlocks in the spin. That is the
whole difference, and it is the whole explanation.

Note: the working exit's *first* CALL to `0x084aa220` also has to return.
At that point VAR96 is whatever the 2.12 entry left it as
(`[0x03002c40]` via the entry's `0x41`). The parent's live success proves
it was nonzero there. The sel-9 handler's first CALL is safe for a
different reason (its own `0x41` set VAR96=9 just before). Only the
*second* CALL — after `0x0806d884` reset VAR96 to 0 — deadlocks.

### 4f. The other 2.9 exits do not deadlock (for the same reason)

- **sel-8 → 2.10** (`0x08060605`, `sf_i.py`): natives, `0x41`, `0x0f`,
  wordvar34/35, CALL `0x084aa220`, `0x11`, flag 690=0, flag-724 branch,
  RELOAD 10. **It never calls `0x0806d884` at all**, so it has no second
  `0x084aa220` and cannot hit the spin. It would complete — but it has no
  trigger tile or record in the live var416=2 map (§1b), so it cannot be
  produced.
- **sel-7 → 2.8** (`0x08060538`, `sf_i.py`, post-reunion, VAR110=0):
  `0x29` + SWITCH on VAR110, CALL `0x084aba08`, wordvar34=216,
  wordvar35=63, CALL `0x084aa220`, CALL `0x0804e00e` (sets VAR96=3),
  flag 690=0, RELOAD 8. It never calls `0x0806d884`. Its single CALL to
  `0x084aa220` returns iff VAR96 != 0 at that point, where VAR96 =
  `[0x03002c40]` (set by the 2.9 entry's `0x41` on arrival). Whether
  `[0x03002c40]` is nonzero on arrival in 2.9 from 2.10 (post-reunion) is
  **not pinned statically — flag as a live check** (read VAR96 /
  `[0x03002c40]` on arrival in 2.9 from 2.10 before X-ing the brother).
  The reunion is the designed progression, so sel-7 is *expected* to
  work, but the VAR96 value on arrival is the one number to verify.

---

## 5. The brother

**The brother is not the cause, and moving him aside will not fix it.**

- He produces no selector (not in the record list; the tile selector
  reads the *player's* feet and facing, not the follower's).
- Neither native in the handler gates on the follower: `0x08049991`
  reads buttons + clears the selector; `0x08017465` compares entity 13
  vs entity 10 positions and reads VAR110. The deadlock (VAR96=0 spin)
  is unconditional — it does not read the brother's position at all.
- The `0x0f` places entity 30; whether that is the brother is unpinned,
  but a placement cannot unblock the spin (the spin only tests VAR96).

Do not spend live time parking the brother. The fix is to avoid sel-9
(§6) or patch the CALL target (§7).

---

## 6. What to do instead — exact live sequence and alternative route

### 6a. There is no live sequence that completes sel-9 → 2.12

No feet coordinates, facing, walk-vs-X choice, Tab hold, wait duration,
or brother position completes it. The trigger itself works (feet row 6,
cols 12–16, facing north, walking — §1b) and the handler *starts*; it
then deadlocks in the VAR96 spin before the RELOAD. **Stop walking north
into (14,6).**

### 6b. Recover and reroute (from the current 2.9 state)

1. **Reload slot 4** — `sunny2-12-happy-2026-11-04.State`
   (2.12, VAR110=3, brother happy, monkey gone). Verify VAR110=3 on the
   var overlay.
2. **Do not re-enter 2.9 via sel-1** (west walk, Left+Tab). That returns
   to the dead-end room.
3. **From 2.12, reach the world map via the Digdig destination menu,
   then the 2.0 hub-menu bypass to 2.10.** This is the route to the
   Arnie reunion. Details and caveats:
   - 2.12's exits are sel-1 (→2.9 west / →2.13 east, button test) and
     sel-2 (→2.13, button test). 2.12 has **no direct world-map exit**.
   - The Digdig destination menu is the way out: selecting Digdig from
     the Ham-Chat menu calls native `0x08049ed0`, which sets VAR96 = 1
     or 2 from the player/follower structs' `+0x50` fields (minus
     `0x47`), and opens the destination menu. The ex29 trace found
     2.12's subtype cases go through the destination menu (VAR96=0
     cancel → LOAD 2 hub; VAR96=3 choice 7 → LOAD 10 world map).
     **The exact 2.12 Digdig feet zone that yields a world-map choice is
     NOT yet pinned statically** — the Digdig native sets VAR96=1/2,
     while the world-map choice was traced for VAR96=3 (the 2.8
     return-hole path, via script `0x0804e00e`). **Live test required:**
     in 2.12, open the Ham-Chat menu (Start), select Digdig at a few
     feet spots, note whether the 9-item destination menu opens and
     which choices it offers; if a world-map choice appears, take it.
     If Digdig in 2.12 only offers the hub (cancel → LOAD 2), take the
     hub — the 2.0 hub menu is the same destination either way (the hub
     is reached from the world map *and* from a cancelled destination
     menu).
   - **World map → Sunny Peak → 2.0 hub menu → choice 4 → 2.10.**
     The hub-menu bypass is traced (q210): on 2.0 entry with VAR15==0
     and FLAG[2]==1, a 6-item menu offers reloads 1, 4, 8, 10, 12, 14,
     and choice 4 reloads directly to 2.10. Caveat (from q210): the
     menu-predicate table (`0x084aab54`) is undecoded, so the 2.10
     choice being offered in the live state is **not statically proven**
     — verify live that the 2.10 choice appears; if it does not, report
     the offered choices.
   - **Check VAR110 after any world-map travel** — if it reset from 3,
     reload slot 4 and rethink (per the standing instruction).
4. **Arnie reunion (todo 1):** in 2.10 with VAR110==3, X Arnie's tile
   (sel-4) → Hamigos (word 57), selector 2, **flag 240**, VAR110=0,
   reload 2.9. Save a named checkpoint at the reunion.
5. **Post-reunion:** in 2.9 with VAR110=0, X the brother (sel-7) →
   2.8 → Digdig zone 7 → destination menu choice 7 → world map →
   Clubhouse; love-note cutscene → Hamha Boss → check world map for
   Sandy (flag 67). **Before X-ing the brother, verify live that VAR96
   is nonzero on arrival in 2.9 from 2.10** (sel-7's single CALL to
   `0x084aa220` needs VAR96 != 0 — §4f). If VAR96 reads 0 there, stop
   and report it; do not X the brother into a second spin.

### 6c. var416=1 / var416=7 — do they change anything?

- **No, they do not fix sel-9.** The deadlock is in the *handler*,
  which is identical for every var416. var416 only selects which
  attribute/background maps the 2.9 entry installs (via the map-select
  at `0x08061035`), i.e. *where* the sel-9 tiles are — not whether the
  handler completes. sel-9 deadlocks in var416=1, 2, and 7 alike.
- **var416=7 may make sel-8 available** (the s9 report places sel-8 in
  the var416=7 map, 0x14 IDs 0x19/0x1d). sel-8 → 2.10 does not deadlock
  (§4f), so a var416=7 sel-8 would be a direct 2.9 → 2.10 exit.
  But reaching var416=7 requires entering 2.9 with **VAR40 == 10**, and
  VAR40 is the "subscene you came from" register (set by native code on
  entry) — i.e. you must come from **2.10**. The parent cannot reach
  2.10 yet, so var416=7 is currently unreachable. Circular; do not
  chase it.
- **How to enter 2.9 with a different VAR40** (for reference): VAR40 is
  stamped on entry from the subscene you came from. From 2.12 → VAR40
  12 → var416=2 (current state). From 2.10 → VAR40 10 → var416=7.
  From anywhere else → var416=1 (and flag 234==1 skips the map-select
  entirely, post-reunion). There is no scripted way to set VAR40
  arbitrarily; it follows the entry route.

### 6d. If the Digdig / hub route stalls

Fallback that progresses the story without 2.10: from slot 4, go
2.12 → 2.13 (sel-2) → 2.14 (sel-2) → Liber-T chain (2.14 sel-4, local
counter ≥ 4 → Pakapaka case 5 → Liber-T) → 2.20 (Lovedove, via the
direct 2.14→2.20 load) → Hamlift Duo reunion. This does not give Arnie,
but it advances Sunny 2 and may open a path toward 2.1/2.2 and their
Digdig return holes. Treat it as a fallback, not the primary route.

---

## 7. The 1-byte fix (NOT applied — for the parent to decide)

The deadlock is a wrong CALL target in the sel-9 handler: it calls the
VAR96=0 entry (`0x0806d884`) where the working exit calls the VAR96=1
entry (`0x0806d88d`). The two entries are 9 bytes apart and differ only
in the VAR96 value. Changing the sel-9 handler's CALL target from
`0x0806d884` to `0x0806d88d` should make sel-9 complete exactly like the
working 2.12 exit:

- ROM address `0x080606a4`, bytes `1e 84 d8 06 08` → `1e 8d d8 06 08`
  (file offset `0x606a5`: byte `0x84` → `0x8d`).

This is a vanilla-ROM bug fix (the sel-9 exit is almost certainly
unintended to deadlock — the vanilla progression never *needs* 2.9→2.12
after the guidance, which is likely why it shipped broken). I did not
apply it: this task is read-only, and the parent tests on the unpatched
base ROM.

**Implication for the AP world (flag for the parent):** the 2.9→2.12 exit
is broken in the vanilla ROM. The randomizer's logic must not route the
player through sel-9 unless the patch above (or an equivalent) is in the
AP ROM patch. If the AP world ever needs a 2.9→2.12 traversal, either
patch this byte in `Rom.py` or route around 2.9. Worth a decision, not a
silent assumption.

---

## 8. Corrections to prior reports (record these)

1. **CALL target `0x084aa220`, not `0x08044aa2`.** The handler bytes
   `1e 20 a2 4a 08` are a little-endian u32 = `0x084aa220`. The s9
   report's `0x08044aa2` is a misread. `0x084aa220` is a shared script
   routine with ~90 call sites; `0x08044aa2` is unrelated native code
   with zero script callers. Every s9 statement about "CALL `0x08044aa2`
   does X with wordvar34/35" is void and is replaced by §2f.
2. **s9 handler offsets were misaligned after the natives.** The true
   boundaries are in §2a (0x1c natives consume 2 and 3 operand bytes;
   0x0f is 14 bytes). The s9 report consequently **missed the second
   CALL (`0x0806d884`)**, the `0x11`, and misplaced flag 690 / flag 724.
   The sel-8 handler decode in the s9 report has the same misalignment;
   its corrected form is in §4f.
3. **0x14 maps 0x18/0x1c are 2.12's maps, not "2.9 var416=1 maps".**
   The 2.12 entry (`0x08063765`) installs 0x18/0x1c/0x16/0x17, and the
   sel-9 handler's room-setup (`0x0806d8a1`) pre-installs the same
   0x18/0x1c. The 2.9 entry's map-select installs different maps per
   var416; the s9 report conflated the two.
4. **The 190-frame wait is not the stall.** It is real (100 + 90 frames
   in `0x0806d9a6`) and elapses before the deadlock. The permanent stall
   is the VAR96 spin in the second CALL to `0x084aa220`.
5. **The sel-9 trigger row is exactly feet row 6** (producer cells
   (12,6)–(16,6) facing north), not "around (14,9)–(14,6)". Feet (14,7)
   facing north produces no selector at all (lookahead (14,4) = 0xe000,
   mode bit 3 clear).

---

## 9. What is still unproven (do not treat as fact)

- The exact visual origin of the "circular viewport" (most plausibly
  2.12's background/map showing through the 2.9 viewport after the
  preload; the preload itself is proven, the circle shape is not).
- Which in-game entities are indices 10 and 13 in 2.9 (the two structs
  native `0x08017465` compares), and whether entity 30 (the `0x0f`
  placement) is the player, the brother, or another NPC. Neither affects
  the deadlock conclusion.
- The exact 2.12 arrival tile from sel-9 (wordvar34=96, wordvar35=32
  → tile (12,4) by analogy with the working reverse trip; provisional).
- The exact 2.12 Digdig feet zone that yields a world-map destination-
  menu choice (§6b). Needs a live test.
- Whether `[0x03002c40]` (hence VAR96) is nonzero on arrival in 2.9
  from 2.10, which decides whether the post-reunion sel-7 exit spins
  (§4f). Needs a live read on arrival.
- Whether the 2.0 hub menu offers the 2.10 choice in the live state
  (menu-predicate table `0x084aab54` undecoded; q210 caveat stands).
- What writes `[0x03002c40]` (the entry-code byte the room entries copy
  into VAR96). Not needed for the deadlock conclusion.

---

## Scripts (in `~/workspace/hamtaro/`)

- `sf_a.py` — selector verification on the live dump (sel-9 producers,
  feet row 6) + walker command boundaries in the sel-9 handler.
- `sf_b.py` / `sf_b2.py` — Capstone Thumb disassembly of the natives,
  `0x08044aa2`, and the `0x0d`/`0x0e`/`0x0f`/`0x1c`/`0x1e` handlers
  (`sf_b2_out.txt` has the full output; note the Thumb-LSB correction:
  odd native pointers disassemble from the even address).
- `sf_c.py` — walk of CALL `0x0806d884` / `0x0806d8a1` / `0x0806d9a6`;
  disassembly of opcode `0x41` handler, `0x0d` callees, pending-scene
  setter, save, and native-1 callees.
- `sf_d.py` — 2.12 and 2.9 entry walks; CALL-site census for
  `0x0806d8a1` / `0x0806d884`; `0x0d` callee B and native-1 callees.
- `sf_e.py` — proof that the CALL target is `0x084aa220` (LE u32),
  its ~90 call sites, and walks of `0x084aa220`, 2.12 setup A/B.
- `sf_f.py` — 2.12 setup-A branches, 2.9 map-select, shared routine
  `0x084a9f14`, pending-scene setter `0x080009f8`, natives
  `0x0801165d` / `0x08009754` / `0x08049948`.
- `sf_g.py` — 2.12 dispatch + sel-1/sel-2 button-test handlers; the
  `0x084aa220` tail (VAR96 spin); `0x02` wait handler; natives
  `0x08049679` / `0x08049835`.
- `sf_h.py` — WORKING 2.12 sel-1 Left branch (VAR96=1 entry);
  whole-ROM census of VAR96 writes (`0x2d`) and `0x41` VAR96 copies.
- `sf_i.py` — sel-8 and sel-7 handler walks; CALL-site census for the
  two `0x0806d884` / `0x0806d88d` entries (1 site each).
- `sf_j.py` — 2.12 sel-3/6/7/8 handlers; native `0x08017465` literal
  resolution (entity 13 vs 10, VAR110).
- `sf_k.py` — Digdig native `0x08049ed0` disassembly (VAR96 = 1/2 by
  `+0x50`-field computation).
- Inline check (no file): zero op-`0x26` background-script commands
  rooted in 2.9 — closes the "something sets VAR96 during the spin"
  gap.
