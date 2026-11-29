# Sel-1 (2.12 → 2.9) prologue: word var 67 decoded (2026-11-05)

Read-only static trace. No emulator, no savestates, no repo edits.
Scripts: `~/workspace/hamtaro/v67_a.py` … `v67_g.py`.
Prior reports this corrects/extends: `2.12_to_2.9_trigger_report.md` (tr129),
`ex29_2.9_exits_report.md`.

## Headline — the prologue is a live BUTTON test, not a story gate

The tr129 claim "once sel-1 is produced, the transition to 2.9 is
unconditional" is **wrong**. The sel-1 handler's `0x23`/`0x22` prologue tests
**which button is currently held**. The 2.9 reload fires only while the
**Left D-pad button is held** at the frame the handler evaluates. The
checkpoint state lacks no story bit; the t105 success vs the checkpoint
failures differ only in input timing (t105 held Left; the replications
tapped/released it or pressed X/A instead).

## Q1 — the prologue, completely decoded

### The handler (`0x08063baf`, dispatch idx0, SWITCH n=8 at `0x080636ed`)

| Addr | Cmd | Meaning |
|---|---|---|
| `0x08063baf` | `0x1c 0x08049859` | native: `wordvar0 = pressed_buttons AND state154` (see below) |
| `0x08063bb4` | `0x23 stream 0x080574cc` | `wordvar67 = wordvar0 AND 0x20` (Left) |
| `0x08063bb9` | `0x22 item 0x080574e4 → 0x08063bf6` | if `wordvar67 >= 1` → accept path → **RELOAD 9** (`0x0d 09` at `0x08063c13`) → 2.9 |
| `0x08063bc2` | `0x23 stream 0x0805749c` | `wordvar67 = wordvar0 AND 0x01` (A) |
| `0x08063bc7` | `0x22 item → 0x08063c15` | A held → 4-item menu (`0x24` + SWITCH n=4), **no reload** |
| `0x08063bd0` | `0x23 stream 0x080574ac` | `wordvar67 = wordvar0 AND 0x08` (Start) |
| `0x08063bd5` | `0x22 item → 0x08063ae7` | Start held → CALL `0x08040dc1`, CALL `0x08063750`, wait loop |
| `0x08063bde` | `0x23 stream 0x080574b4` | `wordvar67 = wordvar0 AND 0x04` (Select) |
| `0x08063be3` | `0x22 item → 0x08063afa` | Select held → CALL `0x08040fb0`, CALL `0x08063750`, wait loop |
| `0x08063bec` | `0x0c → 0x080636be` | all fail → back to wait loop (no dialogue, no reload) |

### What word var 67 is

- Word vars are u16 at `0x0201d0b0 + 2*index`. **Word var 67 = u16 at
  `0x0201d136` — a scratch/temporary**, written only by these `0x23` terms.
  It holds `wordvar0 AND <button-mask>` for one test, then is overwritten
  by the next pair. It is **not** a story/progress variable.
- **Word var 0 = u16 at `0x0201d0b0`.** No script command in the walked ROM
  writes it (no `0x2e` idx 0, no `0x23` ASSIGN to index 0, no `0x50` into
  it). It is written only by native code.

### How word var 0 is computed (traced ARM)

- Handler-start native `0x08049858` (entry A, r1=0; natives CSV: 111 sites,
  extra 0): reads u16 at `0x03001f54`, calls helper `0x08009754(input, 0)`,
  stores the result to `wordvar0`, and also mirrors it into flags 6–15
  (`flags_word0 = (result << 6) | (flags_word0 & 0x3f)`).
- Helper `0x08009754(input, N)` returns `u16[0x03000820 + 2*N] AND input`.
  N=0 → `[0x03000820]` = **currently-pressed buttons**; N=1/2 → newly
  pressed; N=3 → released. (Table at `0x03000820` is refreshed every frame
  from KEYINPUT by the main loop: updater `0x08009614`, sole BL caller
  `0x080022c` in the main loop at `0x0800224–0x0800266`. It computes
  pressed = `~KEYINPUT & 0x3ff`.)
- The other factor, `u16[0x03001f54]` ("state154"), is set by script native
  `0x08049834` (natives CSV: extra 2, 121 sites): `0x1c 0x08049835 <u16>`
  stores the u16 to `0x03001180` and sets `[0x03001f54] = u16 & 0x3ff`.
  **Every one of the 121 call sites in the ROM passes `0x03ff`** (all 10
  button bits allowed), including 2.12's at `0x08063a67` (runs in the
  2.12 entry setup, CALL `0x08063765` from entry `0x080636b9`, common path
  through `0x08063a66`) and 2.13's at `0x08064a13`.
- Therefore in 2.12: **`wordvar0 = pressed_buttons AND 0x3ff =
  pressed_buttons`**. The prologue is a pure button test.

### Button-bit mapping (GBA KEYINPUT `0x04000130`, pressed = bit clear)

| Mask | Button | Term address |
|---|---|---|
| `0x01` | A | `0x0805749c` |
| `0x02` | B | `0x080574a4` |
| `0x04` | Select | `0x080574b4` |
| `0x08` | Start | `0x080574ac` |
| `0x10` | Right | `0x080574d4` |
| `0x20` | Left | `0x080574cc` |
| `0x40` | Up | `0x080574bc` |
| `0x80` | Down | `0x080574c4` |
| `0xf0` | all D-pad | `0x080574dc` |

Each `0x23` evaluates exactly one 4-word term
`[0x9443 (WORDVAR 67, ASSIGN), 0x8400 (WORDVAR 0, AND), 0xde00 (IMM),
<mask>]` = `wordvar67 = wordvar0 AND <mask>`. (The 12-word printouts in
tr129 are three consecutive terms of the shared table, not one stream.)
The shared `0x22` item `0x080574e4` evaluates (predicate `0x0800810c`,
op `0x0e00` = GE, RHS immediate 1) to **`wordvar67 >= 1`**, i.e. the
masked button is currently pressed.

### Sel-2 (east) is the mirror image

Sel-2 handler `0x08063c64` has the identical prologue shape, but its first
test is mask `0x10` (Right) → accept path `0x08063cab` → **RELOAD 13**
(`0x0d 0d` at `0x08063cb8`) → 2.13. Its A/Start/Select fallbacks are
`0x08063b0d` / `0x08063ae7` / `0x08063afa`. This is why the east walk
(holding Right) fired live while the west walk did not: Right was held,
Left was not (or not at the handler frame).

### Accept path (sel-1, mask `0x20`)

`0x08063bf6`: CALL `0x08044aba`; `0x2e` wordvar 34 = 32; `0x2e` wordvar 35
= 128; CALL `0x08044aa2`; `0x0b dd 00 00`; CALL `0x08068dd8`;
**`0x0d 09` RELOAD 9 at `0x08063c13`** → 2.9 (arrival ~(26,11)).

## Q2 — what sets/clears the relevant bit

- The relevant "bit" is **not persistent state at all**: it is the live
  Left-button bit in the per-frame pressed mask `[0x03000820]`. It is set
  while Left is physically held and cleared the frame Left is released.
  No script, flag, or story step sets or clears it.
- The only other factor, state154, is `0x3ff` (all buttons allowed) from
  2.12 entry setup and never changes during the room visit. It cannot be
  the blocker, and the checkpoint cannot "lack" it (the checkpoint was
  saved in 2.12 after entry setup, so `0x3ff` is in the saved RAM; and
  the pressed mask is re-derived from live KEYINPUT every frame anyway).
- The task's hypothesis — "sel-1's bit is clear in the checkpoint state
  but was set in the t105 run" — is **falsified as a state hypothesis**.
  The difference is input: t105 held Left for seconds (`Left 3s + Left
  2s`); the checkpoint replications used discrete taps / short holds, or
  pressed X (A). A tap's press+release can fall between the handler's
  evaluation frames, and X routes to the A-button menu path, not the
  reload.

## Q3 — exact live sequence that fires the reload

From `sunny2-12-happy` (slot 4), 2.12, VAR110=3:

1. Walk west along row 16 to feet **(6,16)** (or (5,17)) **facing west**
   (tile B = (3,16)/(2,17) = `0x0840`, SEL=1 — already confirmed live).
2. **Hold Left with a sustained keydown** (`xdotool keydown Left`), **not**
   discrete `xdotool key Left` taps. Keep it held continuously through
   arrival and for 2–3 s after.
3. **Do NOT press X (A).** A routes to the menu path (`0x08063c15`); a
   generic menu left open also absorbs D-pad input (prior lesson).
4. Expect: RELOAD 9 → scene 2,9 within a frame or two of Left being held
   at the trigger position. The tile selector produces sel-1 every frame
   while standing there facing west, and the handler re-runs each frame,
   so the reload fires on the first frame Left is held — no re-approach
   is needed if already standing at the spot; just `keydown Left` and hold.

No prior story step, 2.13 visit, or shop purchase is required. The
checkpoint state is sufficient as-is; only the input method was wrong.

## Q4 — if the prologue is not the blocker

It **is** the blocker (the Left-held test). Secondary gates that would
matter only if the Q3 sequence still fails:

- **Facing**: tile B is feet + 3 tiles in the facing direction; sel-1
  requires facing west. If the player ends up facing another way (e.g.
  after a menu or a bump), tile B is not `0x0840` and no sel-1 is
  produced at all (overlay SEL would not be 1).
- **Position**: feet must be in rows 15–19 and col ≤ 6 (tile B on cols
  1–3). Rows 20–24 give only ACTION sel-3 (tr129).
- **Wait-loop re-dispatch**: after a failed prologue the handler jumps to
  the wait loop (`0x080636be`); `0x21` re-runs the tile selector each
  frame, so the test repeats — a later sustained Left hold at the same
  spot should still fire it. If a sustained Left hold at the correct
  spot/facing still does not fire, the next diagnostic is the live
  pressed-mask value (`u16[0x03000820]`) and `wordvar0` (`u16[0x0201d0b0]`)
  during the hold — if bit `0x20` is absent there while Left is held,
  the input is not reaching the game (emulator focus / key mapping),
  not the script.
- Nothing else in the handler gates the reload: the `0x1c` setup native
  only computes `wordvar0`; there is no flag, var, or progress test in
  the sel-1 path.

## Corrections to prior notes

- tr129 "unconditional once sel-1 is produced": **wrong** — the handler
  dispatches on the currently-held button; Left-held is required for the
  2.9 reload, Right-held for the 2.13 reload, A/Start/Select route
  elsewhere.
- "word var 67" is a scratch (`0x0201d136`), not a story variable. The
  meaningful variable is **word var 0** (`0x0201d0b0`) = live pressed
  buttons (AND `0x3ff` in 2.12).
- No 2.13 visit, shop step, or prior story step is needed to "set the
  bit". The 2.13-entered lineage of the t105 success is coincidental to
  the input method, not causal.

## Traced vs inferred vs unknown

**Traced**: the full sel-1/sel-2 prologue (addresses above); the `0x23`
expression evaluator (`0x080082f8`: ASSIGN/AND/OR/XOR/ADD/SUB/+=/-=,
flag set/clear in default op) and the `0x22` predicate (`0x0800810c`:
recursive, op `0x0e00` = GE); leaf resolver `0x0800824c` (tag `0x8000` =
word var, `0x6000` = byte var, `0x2000`/`0x4000` = flag / NOT flag,
`0xa000` = literal, `0xc000` = stream immediate); native `0x08049858`
(wordvar0 writer) + helper `0x08009754` (mask AND); native `0x08049834`
(state154 setter, all 121 sites pass `0x03ff`); mask-table updater
`0x08009614` (pressed/newly-pressed/released from KEYINPUT, called from
the main loop at `0x080022c`); 2.12 entry setup runs the setter at
`0x08063a67`; no script writes word var 0.

**Inferred**: Start/Select fallback targets (`0x08063ae7`/`0x08063afa`,
CALLs `0x08040dc1`/`0x08040fb0`) are the journal/Status openers (Start =
Ham-Chat journal, Select = Status, per live behaviour) — not decoded in
detail; the A-button target `0x08063c15` is a 4-item menu (IDs at
`0x08054a26`, predicates at `0x08054a54`) — its items not decoded.

**Unknown**: none material to the four questions. (The `0x0b dd 00 01`
prefix on the Start/Select paths and the exact contents of the A-button
menu are undecoded but do not affect the reload path.)
