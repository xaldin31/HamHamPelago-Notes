# liber214d — sel-4 (Pakapaka / Liber-T) trigger in 2.14 at VAR416=4

Static ROM trace only. No emulator, savestate, or repo touched.
Scripts: `lib4_g.py` (pre-existing, run), `lib4_h.py`, `lib4_i.py` (new).
Builds on liber214 / liber214b / liber214c. Live state assumed:
2.14, VAR416=4, VAR125=1, VAR56=1 (forced), FLAG391=1, FLAG127=1 (forced),
FLAG139=1, FLAG270=1 (forced). Record list is list A (installed at 2.14 entry,
VAR416=0/1); record-init never re-ran at VAR416=2 or 4.

## 0. Verdict (short)

- **List A DOES contain ent 19 sel-4.** The record list is NOT the blocker.
- **The ent-19 sel-4 rect DOES cover every live-tried cell** — (14,13), (16,13),
  (14,15), (13,15) all hit it if ent 19 is at his placement position.
  So the rect is not the blocker either.
- **The op 0x32 gate in the sel-4 handler is not the blocker.** At VAR416==4
  the handler falls through to the 6-item counter menu (Pakapaka); under either
  reading of op 0x32 a menu opens at VAR416==4. "Nothing opens" therefore means
  the scan never reached/fired ent 19 sel-4, or the X never registered.
- **The "Don't do that, pfpth!" dialogue is NOT a Spat bump-talk.** It is the
  FINAL text of the Hamigos 1→2 cutscene (`0x080665a8`), referenced only by
  TEXT at `0x080666a9` → `0x08476a14`. There is no separate bump-talk handler.
- **The VAR416 4→2 reversion is two Hamigos (sel-5 case-5) selections** through
  the counter branch (`0x0806648e`): 4→1 (0→1 path) then 1→2 (1→2 routine +
  cutscene, which also reinstalls the VAR416==2 blob). This is the mechanism,
  and it confirms the X-spam was reaching the sel-5 menu, not sel-4.
- **Leading explanation for "X opens nothing": ent 19 (and ent 16) have moved
  from their placement positions.** The rect follows the entity's CURRENT
  position, not its placement tile. Both cliff-top NPCs are re-animated/moved
  by cutscenes, and Spat is seen at several positions live. The static rect is
  only valid while the NPC stands on his placement tile. Live procedure in §7:
  find ent 19's CURRENT position first, then pin adjacent to THAT.
- **sel-4 case 5 is fully traced past op 0x1c** (§6): VAR416=5, Liber-T is word
  id **65** (learned flag **135**), VAR125=2, RELOAD scene 20 → 2.20. The
  minimal test-only unblock is specified in §8.

## 1. Ent-19 sel-4 record rect — re-derived, both coordinate spaces

Record structs (lib4_a, re-confirmed here):
- ent 19 sel-4 beh=2 (collision body) @ `0x08067450`: off (8,8), ext (32,16).
- ent 19 sel-4 beh=0 (X-record) @ `0x08067470`: off (0,16), ext (40,24).
- ent 16 sel-5 beh=2 @ `0x08067460`: off (8,8), ext (32,16).
- ent 16 sel-5 beh=0 (X-record) @ `0x08067480`: off (0,16), ext (32,24).
- ent 28 sel-7 beh=0 @ `0x080674a0`: off (0,8), ext (40,32).
- Lists: A @ `0x080674c0` = [16 sel-5 beh2, 16 sel-5 beh0, 19 sel-4 beh2,
  19 sel-4 beh0, SENTINEL]; B @ `0x080674d4` = [19 sel-4 beh2, 19 sel-4 beh0,
  SENTINEL]; C @ `0x080674e0` = [28 sel-7 beh2, 28 sel-7 beh0, SENTINEL].

Placement (op 0x0f, `0x08067147` routine; confirmed in every VAR416 branch):
- ent 16 at px (112,112) = tile (14,14) at VAR416=0; hidden at (0,0) at
  VAR416=1/2; placed at (136,104)/(152,104)/(168,104) in other branches.
- **ent 19 at px (112,88) = tile (14,11) in EVERY branch** (anim `0x08699d31`).
  Placement never re-ran in the live run (entered at VAR416=0), so ent 19
  starts at (112,88); ent 16 starts at (112,112).

Rect test `0x08007fa0` (re-confirmed, lib4_b/c): hit iff
`npc_x + offX − 40 <= subj_origin_x < npc_x + extX` AND
`npc_y + offY − 32 <= subj_origin_y < npc_y + extY + 8`,
where origins are (x_raw + vx) >> 16 (16.16 fixed point).
Player origin = feet − (20,28) px. Overlay/pin feet cell (FC,FR) means
feet px ∈ [8·FC, 8·FC+8) × [8·FR, 8·FR+8); origin ≈ (8·FC+4−20, 8·FR+4−28)
= (8·FC−16, 8·FR−24) at cell centre.

Ent 19 sel-4 X-record (off (0,16), ext (40,24), NPC origin (112,88)):
- x: 112+0−40 = 72 ≤ ox < 112+40 = 152 → ox ∈ [72,152)
- y: 88+16−32 = 72 ≤ oy < 88+24+8 = 120 → oy ∈ [72,120)
- In overlay feet cells: FC ∈ [11,20], FR ∈ [12,17] (centre-origin mapping).
  (Using the reports' "true" space, FC_true ∈ [12,21], FR_true ∈ [13,18] —
  same cells, +1 shift; the overlay/pin numbers below are the live ones.)

**Overlay feet cells that hit ent 19 sel-4: FC 11–20, FR 12–17.**
All five live-tried cells are inside it: (16,13) ✓, (14,13) ✓, (14,15) ✓,
(13,15) ✓, (15,13) ✓.

Ent 16 sel-5 X-record (off (0,16), ext (32,24), NPC origin (112,112)):
- x: 72 ≤ ox < 144; y: 96 ≤ oy < 144.
- Overlay feet cells: FC 11–19, FR 15–20.

**Overlap (scan order: ent 16 sel-5 checked BEFORE ent 19 sel-4):**
FC 11–19, FR 15–17 hit ent 16 first → sel-5 wins there.
**Clean sel-4-only zone: FR 12–14 (any FC 11–20), plus FC 20, FR 15–17.**
Cleanest: **overlay feet (14,13)** (centre of the sel-4-only zone).
(14,15) and (13,15) are in the OVERLAP — they hit ent 16 sel-5 first, so
an X there should open the sel-5 menu, not sel-4. That they opened NOTHING
is itself evidence ent 16 is also not at (112,112) live (see §5).

## 2. Which record list is active at VAR416=4 — list A, and it has ent 19

Record-init `0x080673a2` installs list A for VAR125=0/VAR416=0 (entry state).
The VAR416==2 branch (`0x080673ec`) and VAR416==4 branch (`0x080673fb`)
install list B — but record-init only runs on room ENTRY, and the live run
never re-entered 2.14 at VAR416=2 or 4. **Active list = A.**
**List A contains ent 19 sel-4** (slot 3, beh=0 X-record `0x08067470`).
List B also contains it (slot 1). So the list cannot explain the failure:
ent 19 sel-4 is present in the active list either way.
Difference that DOES exist: in the real flow the shared AUTO tail
(`0x08066781`, op 0x20 at `0x08067cb`) installs list B (removing ent 16);
the forced run kept list A (ent 16 still present). This only affects the
overlap zone (§1) — it does not remove ent 19.

## 3. The sel-4 handler and its op 0x32 gate — not the blocker

sel-4 handler `0x08065ef3` (full walk, lib4_h/i):
```
0x08065ef3: op 0x2d  VAR[18]=19
0x08065ef7: op 0x32  var 416, value 4, target 0x08065f2f   (10 bytes:
            [op][00][var u16][value u8][00][target u32] — same layout as op 0x30)
0x08065f01: CALL 0x084a9eee
0x08065f06: op 0x24  MENU count=6        <- counter menu (Pakapaka)
0x08065f10: op 0x1d  SWITCH n=6
...
0x08065f2a: JUMP 0x08065c6a
0x08065f2f: (op 0x32 target)
            CALL 0x084a9eee
            op 0x24  MENU count=4        <- generic 4-item word menu
            op 0x1d  SWITCH n=4
```
op 0x32 jumps to the 4-item menu when its condition holds, else falls through
to the 6-item counter menu. The design intent (and the sel-5 analogue, where
op 0x30 VAR416==2 jumps to the epilogue `0x08065c6a`, skipping the menu once
the counter is done) is that the counter menu opens exactly at VAR416==4
and the generic menu opens otherwise. Under EITHER sense of op 0x32 a menu
opens at VAR416==4 (6-item if the gate means "!= 4 → generic", 4-item if it
means "== 4 → generic"). **"Nothing opens" cannot be produced by this gate
at VAR416==4 — the scan must not be firing ent 19 at all, or the X never
registered.** (op 0x32's exact sense could not be confirmed by disassembly —
the dispatch-table handler addresses disassemble as data — but it does not
matter for the verdict: no sense yields "no menu" at VAR416==4.)

Note: the sel-4 menu uses the same builder and the same op 0x45 reset as
sel-5 (liber214c §5), so `menu_diag` should read cnt=5 when it opens, with
the 5th visible row "Pakapaka" (FLAG139=1 already verified live).

## 4. Spat's identity and the (15,13) dialogue — it is the 1→2 cutscene, not a bump talk

- The "Don't do that, pfpth!…" dialogue starts at text `0x08476a14`
  (entry `0x08476a14`: "[callback 0d]Don't do that, pfpth!\nThat could've
  been\nhorribly, terribly\nuncomfortable, pfpth!![wait-line]How unlucky
  for you\nthis costume has wings![wait-line][callback 0e]BwaaaAAA… Now
  I'm\nsuper-mega unhappy!![wait-line]I won't let you off so\neasy next
  time, pfpth![wait-line][callback 0d]Don't you forget it![end]").
  Its ONLY ROM reference is the TEXT command at `0x080666a9`, inside the
  Hamigos 1→2 cutscene `0x080665a8`. **There is no separate Spat bump-talk
  handler or NPC talk record for this text.**
- The 1→2 cutscene `0x080665a8` (full walk, lib4_i) is a long Spat sequence:
  TEXT `0x08476937` ("…Eh?!…"), REANIM ent 16, TEXT `0x08476977`
  ("Bwaaargh! I am not nice!! I can't be frien…"), REANIM ent 29,
  TEXT `0x084769cc` ("…Err? Bwaa hya!!???"), TEXT `0x084769e4`
  ("Spat fell off the bridge!"), TEXT `0x084769fe` ("I didn't fall,
  pfpth!"), REANIM ent 16, REANIM ent 10, REANIM ent 13, PLACE ent 27 at
  (0,0), TEXT `0x08476a14` ("Don't do that, pfpth!…"), REANIM ent 16,
  **op 0x35 at `0x080666f2` installs the VAR416==2 attr blob `0x082aea40`**.
- Who is Spat? Ent 16 is re-animated in BOTH Spat cutscenes (FLAG270 cutscene
  `0x08066508` re-anims ent 16 to `0x08691db8`; the 1→2 cutscene re-anims ent 16
  three times: `0x08690ab3`, `0x08691f72`, `0x086920c0`). Ent 29 is re-animated
  once in the 1→2 cutscene (`0x086b4c14`); ent 29 is placed at (184,0) — the
  bridge/rope area, not the cliff-top NPC. **Ent 16 is Spat** (the cliff-top
  NPC at (14,14) you use Hamigos on); ent 19 is the other cliff-top NPC
  (at (14,11)) you use Pakapaka on. The pink hamster's entity is not
  identified here and does not matter for sel-4.
- Why (15,13) "talked to Spat": it did not. The 1→2 cutscene was ALREADY
  playing (started by a Hamigos selection at VAR416==1 — see §5); its final
  text (`0x08476a14`) simply appeared while Hamtaro stood at (15,13), and
  the X presses there were advancing the cutscene. The dialogue opening
  "spontaneously" (no X) is consistent: the cutscene was mid-playback from
  an earlier selection, not triggered by the (15,13) X.
- `hitent=19` in the RAM log during that dialogue: Hamtaro pinned at (15,13)
  stands inside ent 19's collision body (beh=2 record `0x08067450`, off
  (8,8) ext (32,16) → body px x[120,144), y[96,104); the movement iterator
  `0x08007ab0` processes beh-bit-1 records only and its test functions log
  the overlapped entity). It is a collision artifact of standing in ent 19's
  body, NOT evidence that the X-scan fired ent 19 sel-4 (if the X-scan had
  fired ent 19, the sel-4 handler/menu would have run, not the 1→2 cutscene).

## 5. The VAR416 4→2 reversion — two Hamigos case-5 selections

Counter branch `0x0806648e` (lib4_d, re-confirmed): op 0x30 VAR416==1 →
`0x080664d1` (1→2 routine: CALLs cutscene `0x080665a8`, sets VAR416=2 at
`0x08066502`, returns); ANY other VAR416 (including 0 AND 4) falls through
to the 0→1 path (CALL `0x08066577`, sets VAR416=1 at `0x080664c8`).
So from VAR416=4:
1. Hamigos (case-5) selection #1 → 0→1 path → VAR416=1 (and re-anims ent 16;
   does not hide/move ent 19).
2. Hamigos selection #2 → 1→2 routine → cutscene `0x080665a8` runs (its tail
   is the "Don't do that" text, §4) → VAR416=2, and the cutscene's op 0x35
   (`0x080666f2`) installs the VAR416==2 blob (tile `0x0409` at attr (14,19)).
**4→2 = two case-5 selections via X-spam while the sel-5 menu was open.**
The X-spam was reaching ent 16 sel-5 (Hamtaro was in ent 16's rect during
the spam — the pin was being retargeted through the overlap zone), never
ent 19 sel-4. This also explains why the blob reappeared without any
force script. (The 0→1 callee `0x08066577` and the 1→2 cutscene do not
hide/move ent 19.)

## 6. sel-4 case 5 (Pakapaka) — full tail past op 0x1c

Routine `0x08066355` (full walk, lib4_h/i). After the word-use sequence
(WORDVARs 34–39, VAR225=1, VAR226=4, CALLs `0x084accca` / `0x080663bf`,
CALL `0x08044b14`, WORDVAR42=40, re-anims, op 0x02, op 0x1c, CALL
`0x08084ac149`) it jumps (`0x080663ba`) to `0x08066832`:
```
0x08066832: op 0x2d  VAR[416]=5
0x08066836: op 0x10  REANIM ent 19 anim 0x08699f62
0x0806683c: op 0x02
0x0806683f: op 0x10  REANIM ent 19 anim 0x08699fcc
0x08066845: op 0x0f  PLACE ent 18 at (0,0)   (hide)
0x08066853: op 0x3e  ent 18
0x08066858: op 0x0f  PLACE ent 20 at (0,0)   (hide)
0x08066866: op 0x3e  ent 20
0x0806686b: op 0x02
0x0806686e: op 0x10  REANIM ent 19 anim 0x08697e91
0x08066874: op 0x06  CALL native 0x08081d5cac
0x0806687d: op 0x05
0x0806687e: CALL 0x084b46d9
0x08066883: TEXT 0x08476bab
0x08066889: op 0x19
0x0806688c: op 0x33  (flag branch)
0x08066894: CALL 0x084aadf7
0x08066899: op 0x1c
0x0806689e: op 0x46  FLAG[233]=1
0x080668a2: op 0x2d  VAR[118]=65        <- Liber-T, word id 65
0x080668a6: op 0x0b
0x080668aa: CALL 0x080d01c4
0x080668af: CALL 0x08066ecd            <- word-learn handler (cf. Hamigos 0x080623c5)
0x080668b4: op 0x46  FLAG[233]=0
0x080668b8: CALL 0x084aae46
... (TEXT 0x0846c67d with VAR[9]=65, TEXT 0x08476bc1, walk/anim sequences) ...
0x0806699d: CALL 0x084a9fcc
0x080669a2: op 0x2d  VAR[125]=2
0x080669a6: op 0x0d  RELOAD scene 20    <- auto RELOAD 20 -> 2.20
```
**Liber-T = word id 65. Learned flag = 65 + 0x46 = 135**
(byte 16 of the flag array, `0x03002180`, mask `0x80`).
The learn sequence is FLAG233=1 → VAR118=65 → CALL `0x080d01c4` →
CALL `0x08066ecd` → FLAG233=0 (same shape as the Hamigos learn).
VAR416=5 is written FIRST (before the learn), VAR125=2 and the RELOAD 20
come last. The tail also hides ents 18/20 and re-anims ent 19 three times.

## 7. Why X at (14,13) opens nothing — ruling-out and live procedure

Ruled OUT by this trace: record list (A has ent 19 sel-4, §2), rect
(covers all tried cells, §1), op 0x32 gate (a menu opens at VAR416==4
under either sense, §3), a separate Spat bump-talk consuming the X (§4 —
the dialogue seen is the 1→2 cutscene tail, not an X interaction).

Remaining explanations, ranked:
1. **Ent 19 has moved from his placement tile (112,88).** The rect test uses
   the entity's CURRENT x/y (from the entity struct), not the placement
   tile. Ent 16 (Spat) is re-animated by both Spat cutscenes and is seen at
   several positions live; the cliff-top NPCs are not pinned to their
   placement tiles. If ent 19 wandered (or was re-positioned by a cutscene),
   (14,13) is no longer in his rect. Supporting evidence: (14,15)/(13,15)
   are in ent 16's sel-5 rect too, yet opened nothing — consistent with
   BOTH NPCs having moved from (14,14)/(14,11).
2. **A dialogue/cutscene was still open** during some attempts, swallowing
   the X (it advances dialogue instead of opening a menu). The 1→2 cutscene
   is long and deceptive (see §4/§5); several step-4 attempts happened while
   it was plausibly still playing.
3. Input flakiness (single X presses are unreliable; the proven method is a
   windowfocus + Tab+X ~2.0s hold). Unlikely to explain ALL attempts, but
   it compounds (1) and (2).

**Live procedure (do this, in order):**
1. Confirm free roam with NO dialogue open (RAM log shows no new text
   advance on a Tab+X hold; overlay shows Hamtaro idle). If any Spat text
   is still on screen, advance it to completion first — do not X for a menu
   while dialogue is open.
2. **Find ent 19's CURRENT position.** Use `dump_entities.lua` / the entity
   dump (ent 19 = index 19; x_raw/u32 at ent+0x18, y_raw at ent+0x20, same
   offsets as the player overlay) or the pos overlay if it shows NPCs.
   Convert his current origin px to a tile: col = floor((ox+20)/8),
   row = floor((oy+28)/8) (origin = feet − (20,28); feet cell is what the
   pin takes). Do NOT assume (14,11).
3. Pin Hamtaro at an overlay feet cell in ent 19's CURRENT sel-4-only zone:
   the rect is NPC-origin-relative — feet cells with FR = ent19_row + 1 …
   ent19_row + 3 are the clean band north of him (the analogue of FR 12–14
   when he is at row 11), FC within ent19_col − 3 … ent19_col + 6, and
   AVOID the overlap band FR ≥ ent19_row + 4 (where ent 16 sel-5 wins if
   ent 16 is south of ent 19). Face north (pin default). If ent 19 IS still
   at (14,11), this reduces to the static answer: pin overlay **(14,13)**,
   face north.
4. **One** careful X (windowfocus + Tab+X ~2.0s hold). Check `menu_diag`
   (`/tmp/menu_diag.txt`): expect **cnt=5**. Screenshot and confirm the 5th
   visible row reads **"Pakapaka"** (FLAG139=1). If cnt=4, the menu open is
   the generic word menu — stop, do not select; the handler fell through to
   the op 0x32 target, meaning VAR416 was not 4 at that moment.
5. **Pin OFF** (`off` in `/tmp/pin_target.txt`) BEFORE selecting (the pin
   blocks the case-5 counter write — proven for Hamigos step 2).
6. Navigate with **one continuous Tab+Down hold (~3–4s)** from row 0 to
   row 4 (Pakapaka); screenshot-confirm the highlight, then select with
   Tab+X ~2.5s. Advance the word-use screen + dialogue with Tab+X ~2.0s
   holds (count them; do not over-press near the end) until free roam.
7. Verify **VAR416=5**, Liber-T learned (learned 22→23, flag 135 set), and
   the auto-RELOAD to **2.20** (scene 2/20 in the RAM log). Save a 2.20
   checkpoint immediately (slot 4 is free; back it up by name; md5-verify).
8. If step 4 still opens nothing after confirming ent 19's current position
   AND free roam AND a good X hold, the NPC is unreachable by X in this
   state — use the §8 unblock instead of more X-spam (X-spam risks another
   4→1→2 reversion through the sel-5 menu).

## 8. Minimal test-only unblock (if the menu is not reachable by X)

Replicate the sel-4 case-5 tail's RAM effects (§6) with a Lua force script
(test-only, same class as force_var416_blob / force_auto_tail):
- **VAR416 = 5** — byte var 416 at `0x02003b30`.
- **FLAG135 = 1** (Liber-T learned) — flag array byte 16 at `0x03002180`,
  mask `0x80` (read-modify-write; do not clear the byte's other bits).
  This is word id 65 + 0x46, the same flag the learn handler
  (`0x08066ecd`, called with VAR118=65) would set. Learned count 22→23.
- **VAR125 = 2** — byte var 125 at `0x02003a0d`.
- VAR56 = 1 already (byte var 56 at `0x020039c8`).
- Then transition to scene **2.20** (the tail's op 0x0d RELOAD 20). A Lua
  script cannot run a script op; arrange the scene change on the live side
  (existing hook/teleport infrastructure, or a savestate whose scene is
  2.20). Do NOT set VAR416=5 in 2.14 and then walk — there is no normal
  2.14→2.20 exit; the RELOAD is the only route.
- After the unblock, verify in 2.20: VAR416=5, VAR125=2, flag 135 set,
  FLAG56=1, then continue the f384 route (Lovedove → sel-2 → 2.11 → 2.1 →
  Digdig hole → world map → Clubhouse).

## 9. Corrections to earlier reports / notes

- liber214d interim note "Spat bump text … proximity/collision trigger, not
  an X interaction": REVISED. The text `0x08476a14` is the 1→2 cutscene's
  final TEXT (`0x080666a9`); there is no separate bump-talk handler. The
  dialogue appeared during X-spam because the cutscene was already playing.
- liber214 §6 / summary "hitent=19 = X-scan fired ent 19": REVISED.
  hitent=19 at (15,13) is the movement/collision iterator logging Hamtaro
  standing inside ent 19's beh-2 body — it does not show the X-scan firing
  ent 19 sel-4.
- op 0x32 layout: 10 bytes, `[op][00][var u16][value u8][00][target u32]`
  (same shape as op 0x30, corrected from lib4_d's mis-parse). Its exact
  jump sense could not be confirmed by handler disassembly (dispatch-table
  entries disassemble as data), but the verdict does not depend on it (§3).
- The 1→2 cutscene (`0x080665a8`) — not the 0→1 callee — installs the
  VAR416==2 blob (op 0x35 at `0x080666f2`) and its tail is the "Don't do
  that" dialogue. The 1→2 routine sets VAR416=2 at `0x08066502`.
- Ent 16 = Spat (re-animated in both Spat cutscenes); ent 19 = the Pakapaka
  NPC. Ent 29 (placed (184,0)) is a bridge-area entity re-animated once in
  the 1→2 cutscene, not a cliff-top NPC.
- The sel-4 case-5 tail hides ents 18/20 (PLACE (0,0)) and re-anims ent 19
  three times; it does not move ent 19.

## 10. Files

- `~/workspace/hamtaro/liber214d_report.md` (this file)
- `~/workspace/hamtaro/lib4_g.py` (movement iterator `0x08007ab0` +
  op `0x0f`/`0x10`/`0x20` handler addresses; pre-existing, run this session)
- `~/workspace/hamtaro/lib4_h.py` (sel-4 case 5, shared tail, placement walks)
- `~/workspace/hamtaro/lib4_i.py` (sel-4 case-5 tail to RELOAD 20; TEXT refs
  to `0x08476a14`; 1→2 cutscene full walk)
