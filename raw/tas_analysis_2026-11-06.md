# WIP TAS file — deep analysis (2026-11-06)

Source: https://tasvideos.org/UserFiles/Info/639145498189055783
"Hamtaro - Ham-Ham Heartbreak (USA) 291-2111 WIP-Tower.bk2" by r3gamerz
"WIP but almost done, reached Spat Tower."

## 1. File identity (verified)

- Original file: `~/workspace/hamtaro/hamtaro_wip_tower.bk2` (98,981 bytes)
- Header: BizHawk v2.0.0 movie, emuVersion 2.11.1 (orig 2.9.1), Platform GBA,
  GameName "Hamtaro - Ham-Ham Heartbreak (USA)", Core mGBA, rerecordCount 4833.
- **ROM SHA1 `2525CC23524068DFB3A2B4E0CE7B736F95023E82` — MATCHES the local base ROM
  exactly.** The movie is for the same ROM.
- Frames: **254,378** (Input Log has 254,379 data lines). Duration **~70.98 min**
  at 59.7275 fps. BizState is empty (power-on start).

## 2. Container problem — found and fixed

The downloaded `.bk2` is **NOT a BizHawk movie ZIP**. `file` reports it as
**gzip compressed data** (uncompressed size 130,541 bytes). `unzip` fails
("End-of-central-directory signature not found"). The download is a gzip'd TAR
that, when extracted, yields the movie's component files (Header.txt,
Input Log.txt, SyncSettings.json, BizState, Subtitles.txt, Comments.txt,
BizVersion.txt) plus a copy of the tar itself.

Consequence: BizHawk 2.10's Play Movie dialog could not parse it — it listed the
file with **Frames: 0, Length 00:00:00.000**, and on OK reported
"Movie system Id () does not match the currently loaded platform (GBA), unable
to load". The "Match current game hash" filter also hid it (the unparsed
movie had no hash to match).

**Fix applied:** rebuilt a proper `.bk2` ZIP from the extracted components:
`~/workspace/hamtaro/bizhawk/Movies/hamtaro_wip_tower_fixed.bk2` (44,185 bytes,
ZIP_DEFLATED, 7 entries). After the rebuild the Play Movie dialog shows it
correctly: SysID GBA, Game "Hamtaro - Ham-Ham He…", **Length 01:10:58.976,
Frames 254378, Fps 59.7275**. The fixed file plays (loads) — see §3 for the
sync problem.

## 3. Playback / sync — BLOCKED by missing GBA BIOS

On loading the fixed `.bk2`, BizHawk warns:
**"A BIOS is required for deterministic recordings! Open the firmware manager now?"**

The movie's SyncSettings.json has `"SkipBios": false` and the header records
`GBA_Firmware_Bios 300C20DF6731A33952DED8C436F7F186D25D3492` — the author recorded
**with the GBA BIOS**. Our BizHawk config has SkipBios=true (no BIOS file is
present in this environment). Clicking "No" (do not open the firmware manager)
loads the movie, but the screen stays **black** and nothing renders after
~18 s (Turbo on). The movie is desynced from frame 0: the BIOS boot sequence
the inputs were timed against is absent, so every subsequent input lands on the
wrong game state.

**No GBA BIOS is available in this environment, and a copyrighted BIOS must not
be downloaded.** Therefore synced playback with the flagwatch
(`tas_flagwatch.lua`) is NOT possible here, and exact flag-flip frames
(FLAG390, FLAG120/173, VAR209) **cannot** be recovered by playback in this
environment. The remaining analysis is static (Input Log), §4–§5.

## 4. Static Input Log analysis (the full 254,379 frames)

LogKey order: Up, Down, Left, Right, Start, Select, B, A, L, R, Power.
Only **six** inputs are ever used: **U, D, L, R, B, A**. Start, Select, L-shoulder,
R-shoulder, Power are never pressed.

Button totals (frames held):
- B (run): **66,965** (~26% of the movie) — the author runs almost everywhere.
- R (Right): 17,029 · L (Left): 13,364 · U (Up): 8,956 · D (Down): 7,623
- A: **2,367** frames (short taps for text/menu advance).
- Total D-pad frames: 46,972 (~18%).

### 4.1 Per-minute activity (selected)

The movie is mostly **idle** (no input) — 1,700–3,500 idle frames per minute
out of 3,583. This is a story-driven TAS: long waits for cutscenes/text and for
NPC/timing windows, punctuated by bursts of running.

- **Min 0 (f0–3583): A=257, idle=3324.** Title/intro A-mash. The densest A
  windows in the whole movie are here: f0–600 (A=236) and f300–900 (A=257).
  First D-pad input at f823. First B (run) at f3582.
- **Longest idle run: f889, len 2,693 (45.1 s).** Immediately after the intro
  A-mash — the opening story cutscene. Gameplay effectively starts at ~f3582
  (1.0 min).
- **Min 8 (f28664): move=1,376, B=1,196** — heavy walking (early area traversal).
- **Min 9 (f32247): move=0, idle=3,237** — a full minute with no movement
  (long cutscene or forced wait).
- **Min 11 (f39413): move=1,798, B=1,786** — the most active minute (running).
- **Min 17 (f60911): move=4, idle=3,332** — near-total wait.
- **Min 39 (f139737): move=0, idle=3,484** — no movement (cutscene).
- **Min 54 (f193482): A=69** — the highest A count outside the intro (text/menu
  dense). See §4.3.
- **Min 61 (f218563): move=125, idle=3,159** — low movement near the end.

### 4.2 Longest sustained inputs (distinctive traversals)

Single-direction runs (one D-pad direction held, no other direction):
- **L ×661 frames (11.1 s) at 53.5 min (f191894)** — the longest walk in the
  movie. A sustained west walk. [Candidate: a long Wild Woods room crossing.]
- R ×526 (8.8 s) at 29.1 min (f104404); R ×509 (8.5 s) at 11.8 min (f42464);
  R ×496 (8.3 s) at 8.3 min (f29700); R ×491 (8.2 s) at 48.0 min (f171839).
- L ×469 (7.9 s) at 47.1 min; L ×466 (7.8 s) at 50.1 min.
- L ×385 (6.4 s) at 68.0 min (f243786); L ×384 (6.4 s) at 65.9 min (f236341)
  — long west walks in the final stretch.
- D ×355 (5.9 s) at 35.2 min; U ×301 (5.0 s) at 35.1 min.

B-hold (running) runs:
- **B held 1,162 frames (19.5 s) at 60.0 min (f215139)** — the longest run in
  the movie. A ~20 s continuous run. [Candidate: a long Spat Tower corridor.]
- B held 1,004 (16.8 s) at 29.1 min; 801 (13.4 s) at 23.9 min;
  759 (12.7 s) at 40.2 min; 738 (12.4 s) at 56.7 min.

### 4.3 Menu-selection pattern (the author's word-select signature) — DEEP FINDING

Every menu word selection in the movie follows one exact template:
**A (1f) → idle 21f → D×N (1f taps, 1f gaps) → A (1f)**.
The author opens a menu (A), waits 21 frames for it to draw, taps Down N times
(one frame per tap, one idle frame between taps — TAS-precise cursor stepping),
then presses A to select. This is a word-menu selection: N = the 0-based row
selected (N+1 = the 1-based item).

Distribution of N (from 114 A→A patterns with D+U≥3):
- **N=3, 4, 5 dominate** (dozens of occurrences each) — the author usually
  selects the 4th, 5th, or 6th item in a menu.
- **N=6 occurs exactly 3 times:** 6.8 min (f24289), 21.4 min (f76732),
  **54.9 min (f196895)**.
- **N=7 occurs exactly ONCE:** **68.2 min (f244331)**.
- **N=10 (or 9, 11) occurs ZERO times.** There is NO "A, D×10, A" anywhere in
  the movie.

### 4.4 The FLAG390 candidates — and what the absence of D×10 means

**H1 (Hamscope via the SEL=7 menu) is NOT supported as the author's method.**
Hamscope is item 11 (row 10, 0-based) in the 6/14 SEL=7 12-item menu. Selecting
it from the top requires D×10 (or U×2 to wrap around). The movie contains
**no D×10 pattern** and no tight "A, U×2, A" menu wrap-around (the U=2 patterns
all have gaps of 146–937 frames — ordinary movement, not a menu selection).
The author therefore did NOT select Hamscope by navigating down 10 rows.

**Best remaining candidates (unconfirmed — no game state to verify):**
- **D×6 at 54.9 min (f196895).** In the Wild Woods → Spat Tower window.
  After the selection: ~30 s of cutscene/text (mostly idle + sparse A, B held
  intermittently), then an **8-second continuous run** (f198608–199088, B+move
  120/120 for four consecutive 2-s bins). A word selection → cutscene → long
  travel. This is the most plausible FLAG390-trigger shape in the movie. But
  D×6 selects the 7th item, which is NOT Hamscope in the 12-item menu as
  traced (pos 11). It matches only if the author's menu composition differs
  (different known-word set) or the trigger word is not Hamscope.
- **D×7 at 68.2 min (f244331).** The only D×7 in the movie. Followed by ~40 s
  of mostly-idle cutscene/text, then ~5 s of running (f247006–247366). But
  68.2 min is ~3 min before the movie ends, and the author is by then in/near
  Spat Tower — too late to be the FLAG390 gate (which must precede Spat Tower
  entry). More likely a Spat Tower word selection.
- **The 54.7-min A×23 cluster (f195887–196267)** immediately precedes the
  D×6: the author runs (B held) while mashing A (23 taps in ~6.4 s) — rushing
  through a room while interacting — then does the D×6 menu selection. The
  pairing (rush + menu select) fits arriving at the 6/14 dirt circle and
  opening the SEL=7 menu.

### 4.5 Other distinctive inputs

- **16.7-min D/U jitter (f59916–60498, 50 taps):** `DUDUDU…(×19)…LLLLL R LL R LLL UUUU`
  over ~9.7 s, sandwiched between idle periods (A=6/B=57 before, A=3/B=8
  after). A 2D input sequence with no B held — not running, not a menu.
  Most likely a minigame or a special interaction (possibly RNG manipulation).
  Not world-map navigation (no travel follows it).
- **Last 3 minutes (68.0–71.0 min):** heavy running at 68.0–68.1 (move 228/343),
  the D×7 at 68.2, a long idle/cutscene 68.3–68.7, running at 68.8–69.0, sparse
  text 69.1–69.9, A×10 at 70.4, heavy running at 70.6 (move 257), A×8 at 70.9.
  The movie **ends mid-action** (WIP — "almost done, reached Spat Tower");
  the author is still actively playing at f254300, the final A press.

### 4.6 What the static data does NOT establish

- **No exact flag-flip frames.** Without synced playback, the Input Log cannot
  tell us the frame on which FLAG390, FLAG120 (Ta-Dah), FLAG173, or VAR209
  changed, nor the scene/subscene at those moments. Any assignment of a cluster
  to a specific cutscene is an inference, not a measurement.
- **No room identity.** Movement directions alone do not identify rooms; the
  same D-pad pattern occurs in many rooms.
- **No menu-selection content.** A D-pad + A sequence that opens a word menu
  and picks an item looks identical to walking + talking. The Hamscope
  selection (if present) cannot be isolated from inputs alone.
- **No world-map cursor path.** Menu navigation (A, D×N, A) and world-map
  cursor movement (D-pad taps, then A) are indistinguishable from inputs
  alone — both are isolated D-pad taps without B. The cursor-7 route cannot be
  reconstructed from the log.

## 5. What this means for the FLAG390 / Spat Tower question

The TAS author **did reach Spat Tower** (per the TASVideos description, and the
movie runs a full 71 min with active late-game play). The movie therefore
contains a natural FLAG390 trigger and a natural Spat Tower entry — but in this
environment we cannot extract the exact frames.

**The deep menu-pattern analysis changes the H1 assessment.** H1 said the trigger
is Hamscope (item 11, row 10) in the SEL=7 12-item menu. The author's word
selections follow the exact template A → idle 21f → D×N → A, and N is almost
always 3, 4, or 5. **There is no D×10 anywhere in the movie**, and no tight
U×2 wrap-around. The author did NOT select Hamscope by navigating down 10 rows.
H1 as literally stated (Down ×10 to Hamscope) is therefore **not the author's
method**. Either the trigger word is not Hamscope, or the author's menu
composition places the trigger word at a different row (D×6 at 54.9 min is the
best candidate — a word selection followed by a ~30 s cutscene and an 8 s run —
but D×6 is the 7th item, not Hamscope as traced in our save's menu).

Useful constraints from the static pass:
- The author never presses Start/Select/L/R. The Spat Tower entry uses only
  D-pad + B + A — consistent with the world-map D-pad route (no shoulder or
  menu shortcut is used to reach it).
- The late game (min 50–71) is the Wild Woods → Spat Tower window. The dense
  A cluster at **54.7 min (f195887–196267, A ×23)** and the long west walk
  **L ×661 at 53.5 min (f191894)** are the most distinctive inputs in that
  window and are the best candidates to re-examine if synced playback becomes
  available. The ~20 s run at **60.0 min (f215139, B ×1,162)** is the longest
  continuous run and sits just before the 61.1 min A ×20 cluster — a
  traversal-then-text pattern consistent with arriving somewhere and triggering
  a scene.
- The movie's first hour is the full story route (all areas). The Spat Tower
  approach is a late-game event, not an early shortcut — consistent with the
  FLAG390 gate being a Wild Woods endgame step.
- **Bottom line:** the TAS cannot confirm the FLAG390 trigger word or frame
  without synced playback (blocked by the missing BIOS). The live path — learn
  Hamscope in 6/13, then test the 6/14 SEL=7 menu directly — remains the way
  to settle it. The TAS's main contribution is negative (no D×10) plus the
  D×6-at-54.9-min candidate and the confirmation that the route uses only
  D-pad + B + A.

## 6. Next steps (if synced playback is wanted)

1. Obtain the GBA BIOS matching SHA1 `300C20DF6731A33952DED8C436F7F186D25D3492`
   and configure it in BizHawk (Firmware Manager), with SkipBios=false. This
   is the only way to get deterministic playback and the flagwatch log.
   (Not attempted here — no BIOS is present and it must not be downloaded.)
2. With a BIOS, load `hamtaro_wip_tower_fixed.bk2` (Play Movie, Read-only,
   Turbo) and load `test_harness/tas_flagwatch.lua` before starting. It logs
   FLAG120/173/422/390/70/196/195/200/128 + VAR140/209/19 flips with
   frame/scene/sub/pc to `/tmp/tas_flagwatch.txt`.
3. If playback still desyncs (2.10 vs 2.11.1), the fallback is to analyse the
   Input Log against the game's script addresses by simulation — a larger job
   (re-implementing the relevant script dispatch), not attempted here.

## 7. Files

- Original (gzip'd tar, NOT a valid .bk2 ZIP):
  `~/workspace/hamtaro/hamtaro_wip_tower.bk2`
- Rebuilt valid .bk2 ZIP (playable, but desyncs without BIOS):
  `~/workspace/hamtaro/bizhawk/Movies/hamtaro_wip_tower_fixed.bk2`
- Extracted components: `~/workspace/hamtaro/tas_wip/`
  (Header.txt, Input Log.txt, SyncSettings.json, BizState 1.0, Subtitles.txt,
  Comments.txt, BizVersion.txt, hamtaro_wip_tower.tar)
- Flagwatch (ready, unused because playback desyncs):
  `~/workspace/hamtaro/test_harness/tas_flagwatch.lua`
- Config change: `~/workspace/hamtaro/bizhawk/config.ini` — `MoviesOnDisk`
  set false → **true** (line 1468) so the Play Movie dialog lists files.
