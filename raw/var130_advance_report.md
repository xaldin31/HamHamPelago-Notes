# Why VAR130 does not advance 1 → 2 on re-entering Sandy Bay 4/1 — static trace

**Date:** 2026-11-05. **Scope:** static only (hamtools `events.walk` + whole-ROM
censuses + Capstone disassembly of the base ROM). No emulator, BizHawk, savestates,
or live game touched. Nothing here is encoded as AP logic.
**Scripts:** `v130_a.py`–`v130_g.py` in `~/workspace/hamtaro/`.
**Builds on:** `sel7_trigger_report.md` (s7b_a–s7b_j), `s42_progression_report.md`
(s42_a–s42_j), `sandy_bay_report.md` (s4_a–s4_l).

**Status labels:** **Traced** = read directly from ROM scripts/native code with an
address. **Provisional** = inferred, not yet confirmed by a test.

---

## 0. Headline — the advance is TEXT-gated, not automatic on entry

**VAR130 advances 1 → 2 only after the player advances through the 4/1 entry
cutscene's TEXT dialogue.** It is not set by merely entering 4/1. The entry script
CALLs cutscene A (0x0808529c) on every 4/1 entry, cutscene A shows the
"Oh yeah!!" TEXT dialogue (TEXT 0x08484940, via CALL 0x08085c36), and
VAR130=2 is written at 0x0808532d **after** that TEXT call returns. The TEXT op
(0x1a) displays the dialogue box and the script waits for the player to press A
to advance it. If the TEXT is not advanced — or the cutscene is interrupted
before the TEXT returns — VAR130 stays 1.

The same pattern holds for the next legs: cutscene B (VAR130 3 → 4) contains
**seven** TEXT routines and sets VAR130=4 only after all of them are advanced;
and the award cutscene C (VAR130==8, VAR416==4) likewise contains TEXT/CALL
routines before the award subroutine. **Forcing the gate values (VAR130=8,
VAR416=4, FLAG169=1) is not sufficient — the entry cutscene TEXTs must be
advanced through for the writes to land.** This is the static explanation for
both live observations in the task: (a) VAR130 staying 1 across re-entries, and
(b) the forced award not firing on re-entry.

---

## 1. The 4/1 entry script — all five CALLs are unconditional (traced)

4/1 entry script at **0x08084540** (confirmed as the 4/1 entry by the scene table:
scene-4 array 0x08466d00, descriptor 4/1 word 0 = 0x08084540, word 1 (roomdata) =
0x08086470):

```
0x08084540: CALL 0x08084612   (entry machine — VAR130 0→1, 2→3 if VAR136>=2)
0x08084545: CALL 0x0808465d   (room setup — attr blob, records, placements)
0x0808454a: CALL 0x0808529c   (cutscene A — VAR130==1 → VAR130=2)
0x0808454f: CALL 0x08085349   (cutscene B — VAR130==3 → VAR130=4)
0x08084554: CALL 0x080853da   (cutscene C — VAR130==8 → award phases)
0x08084559: op 0x05          (main-loop entry)
```

There are **no branches or jumps** in the entry script — it is five sequential
CALLs then op 0x05. Every run of the entry script calls all five routines. The
gating is **inside** each routine (see §2). The entry script has no script
referrers (it is reached via the scene table / room-entry native code, not by a
script CALL — expected for a room entry point).

**Consequence:** there is no entry path that skips cutscene A. If the entry
script runs and VAR130==1, cutscene A runs. The only ways VAR130 stays 1 are
(a) the entry script did not run at all, or (b) cutscene A started but did not
reach its VAR130=2 write (TEXT not advanced, or cutscene interrupted).

---

## 2. Cutscene A (VAR130 1 → 2) — the TEXT gate (traced)

Routine **0x0808529c**:

```
0x0808529c: VAR[130] == 1 -> 0x080852a7
0x080852a6: op 0x1f END                     (VAR130 != 1: return immediately)
0x080852a7: op 0x0b                          (wait)
0x080852ab: op 0x0b                          (wait)
0x080852af: op 0x0a
0x080852b3: CALL 0x08085c36                  (TEXT routine — see below)
0x080852b8: WORDVAR[45]=40
0x080852bd: op 0x44
0x080852c5: op 0x10
0x080852cb: op 0x02
0x080852ce: op 0x3b
0x080852d1: op 0x13
0x080852d8: op 0x10
0x080852de: op 0x02
0x080852e1: op 0x10
0x080852e7: op 0x02
0x080852ea: op 0x10
0x080852f0: op 0x02
0x080852f3: op 0x13
0x080852fa: PLACE ent=15 tile=(0,0)
0x08085308: op 0x3e
0x0808530d: op 0x02
0x08085310: op 0x10
0x08085316: op 0x02
0x08085319: op 0x44
0x08085321: op 0x10
0x08085327: op 0x02
0x0808532a: op 0x3b
0x0808532d: VAR[130]=2                      (only here — after the TEXT)
0x08085331: op 0x0b
0x08085335: CALL 0x084a9ff2
0x0808533a: VAR[230]=4
0x0808533e: CALL 0x080d00e4
0x08085343: CALL 0x08084659
0x08085348: op 0x1f END
```

The TEXT routine **0x08085c36**:

```
0x08085c36: CALL 0x084b3b8f   (shared native — speaker/portrait setup)
0x08085c3b: TEXT 0x08484940   (op 0x1a)
0x08085c41: op 0x19
0x08085c44: op 0x1f END
```

The TEXT at **0x08484940** was read from the ROM: its bytes decode (in the
game's text encoding) to the dialogue the live run already saw — **"Oh yeah!!"**,
"Oh my gosh", "... is sooo dreamy ...", "... mm, yeah" — with the trident
hamster's portrait. This is the exact dialogue visible in the live run's
screenshot r313 (trident hamster portrait, "Oh yeah!!"). **Traced:** cutscene
A's TEXT is that dialogue.

The TEXT op (0x1a) handler (native 0x080027a8) sets up the text box from a
0x2c-byte text-table entry and puts the script into a waiting state; the script
does not proceed past the TEXT until the player presses A to advance/dismiss
it (the live run confirms this: the "Oh yeah!!" dialogue stayed on screen at
pc 0x08085c3c, opcode 0x1a, until a Tab+X hold advanced it, moving the pc to
0x080852cc — back inside cutscene A, past the CALL). Op 0x19 follows the TEXT
in the routine (text-close/advance bookkeeping).

**There is no other TEXT in cutscene A** — the single TEXT (via 0x08085c36)
is the only player-input gate before VAR130=2. After it returns, the block runs
animation ops (0x44/0x10/0x02/0x3b/0x13/0x3e — REANIM/wait/sound class ops;
none is a branch or an early END) and reaches VAR130=2 at 0x0808532d. There is
no op 0x1f (END) anywhere in the block before 0x0808532d, so cutscene A cannot
return early once it starts — it either completes (TEXT advanced → VAR130=2)
or is interrupted from outside (script-load hazard, savestate load, scene
change).

**Why the live re-entries showed VAR130=1 (traced mechanism + provisional
reconstruction):** in the one instance where the TEXT was seen and advanced
(r313 → Tab+X → pc 0x080852cc), cutscene A was then **interrupted by the
script-load hazard** (loading var130_diag.lua returned the game to Clubhouse
1/1) before it reached 0x0808532d — so VAR130 never became 2. On the later
RELOAD / world-map re-entries, the entry script re-ran cutscene A and the TEXT
was displayed again, but it was **not advanced** (the live run was waiting on
diag reads, not sending A/X inputs), so the cutscene stayed parked at the TEXT
and VAR130 stayed 1. The pc readings of "idle" (0x084aa355, a native address)
during those waits are **provisional** — they most likely reflect stale pc_diag
sampling (the diag file is only refreshed while the per-frame scripts run, and
a TEXT wait can coincide with the emulator being effectively paused from the
diag's point of view) rather than the entry script having completed; they do
not overturn the static fact that the entry script unconditionally calls
cutscene A and cutscene A cannot return before VAR130=2 without an outside
interruption. A live test that watches for the TEXT and advances it (§6)
distinguishes this cleanly.

---

## 3. Cutscene B (VAR130 3 → 4) — also TEXT-gated, seven TEXTs (traced)

Routine **0x08085349**:

```
0x08085349: VAR[130] == 3 -> 0x08085354
0x08085353: op 0x1f END
0x08085354: CALL 0x08057240
0x08085359: CALL 0x0805727e
0x0808535e: WORDVAR[55]=64
0x08085363: VAR[228]=16; VAR[232]=3; VAR[231]=3
0x0808536f: NATIVE 0x0801183d
0x08085376: op 0x02
0x08085379: CALL 0x08085c45   (TEXT routine, same CALL+TEXT+0x19+END pattern)
0x0808537e: CALL 0x08085c5d   (TEXT routine)
0x08085383: CALL 0x08085c51   (TEXT routine)
0x08085388: CALL 0x08085c69   (TEXT routine)
0x0808538d: CALL 0x08085c93   (TEXT routine)
0x08085392: CALL 0x08085c69   (TEXT routine)
0x08085397: CALL 0x08085c9f   (TEXT routine)
0x0808539c: WORDVAR[55]=64
0x080853a1: VAR[228]=10; VAR[232]=3; VAR[231]=3
0x080853ad: NATIVE 0x0801183d
0x080853b4: op 0x02
0x080853b7: VAR[234]=0
0x080853bb: WORDVAR[55]=1
0x080853c0: CALL 0x084ad0f9
0x080853c5: op 0x05
0x080853c6: VAR[130]=4
0x080853ca: CALL 0x08085287
0x080853cf: CALL 0x080861f2
0x080853d4: CALL 0x080862cb
0x080853d9: op 0x1f END
```

Each CALL target (0x08085c45, 0x08085c5d, 0x08085c51, 0x08085c69, 0x08085c93,
0x08085c9f) follows the same shape as 0x08085c36 (CALL a shared native, TEXT,
op 0x19, END) — verified by the dump in v130_d (each is a CALL + TEXT +
0x19/END sequence). So cutscene B shows **seven TEXT dialogues** and sets
VAR130=4 only after the last one is advanced. Live procedure: advance all
seven with Tab+X holds (each may be multi-page).

---

## 4. The entry machine and VAR136 (traced)

Entry machine **0x08084612** (called first by the entry script):

```
0x08084612: VAR[41]=0
0x08084616: VAR[130] == 0 -> 0x0808462f   (VAR130=1)
0x08084620: VAR[130] == 2 -> 0x08084638   (VAR136 check)
0x0808462a: JUMP 0x08084646
0x0808462f: VAR[130]=1
0x08084633: JUMP 0x08084646
0x08084638: VAR[136] < 2 -> 0x08084646    (skip: VAR136 too low)
0x08084642: VAR[130]=3
0x08084646: VAR[437]==1 -> 0x08084654 (keep); else VAR[437]=0
0x08084654: op 0x0a; op 0x1f END
```

So on entry:
- VAR130==0 → 1.
- VAR130==2 **and** VAR136>=2 → 3.
- Otherwise VAR130 is unchanged by the machine.

**VAR136 does NOT gate the 1 → 2 advance** (cutscene A has no VAR136 test).
It gates only the 2 → 3 advance. VAR136 writers (whole-ROM census, op 0x2d):
4/1: 0x080850f1 (=3), 0x08085160 (=3). 4/2 range: 0x0808b71d (=4),
0x0808b7d5 (=1), 0x0808ba65 (=2), 0x0808bac6 (=6), 0x0808c3df (=5).
The two 4/1 writers sit in menu-handler routines (0x080850dd and 0x08085148)
that are reached by CALLs from main-loop cases — referrers into 0x080850dd are
0x08084970, 0x080849ca, 0x08084aba, 0x08084b38 (case-7/8/9/10/11 menu-item
handlers); referrers into 0x08085148 are 0x08084a60, 0x08084b9c. Both writers
are guarded (VAR136>=3 → skip), so they set VAR136=3 at most once each.
**Traced:** VAR136 reaches >=2 through normal 4/1 menu interaction (the same
main-loop cases that advance VAR130 to 6/7 — see §5). The exact menu item that
first sets VAR136=3 is **unpinned** (both routines are reached from several
case handlers); the live run should watch VAR136 after each 4/1 menu
interaction. VAR136's story meaning is unpinned.

**Per-entry VAR130 flow (traced, single entry):** the machine runs first, then
cutscene A, then B, then C. So:
- Entry with VAR130==1 → machine: no change → cutscene A runs (TEXT) →
  VAR130=2. Cutscene B sees 2 (not 3) → skip. Net: 1 → 2.
- Entry with VAR130==2 and VAR136>=2 → machine: VAR130=3 → cutscene A sees
  3 → skip → cutscene B runs (seven TEXTs) → VAR130=4. Net: 2 → 3 → 4 in one
  entry.
- Entry with VAR130==2 and VAR136<2 → machine: no change → cutscene A sees
  2 → skip → cutscene B sees 2 → skip. Net: no advance (this is the state
  that needs VAR136 raised by gameplay first).
- Entry with VAR130==3 (e.g. machine already set it on a prior entry, or a
  savestate) → cutscene B runs → VAR130=4.

---

## 5. LOAD vs RELOAD — no distinction in the entry path (traced)

Capstone disassembly of the native handlers:
- **RELOAD handler 0x08001dbc:** reads the current scene (native scene var),
  reads the operand (new subscene), CALLs room-entry **0x080009f8** with
  (scene, subscene). Then some scene-index checks and CALLs (0x08001458,
  0x0800108c, 0x0800ace4, 0x0800ad0c — save/transition bookkeeping).
- **LOAD handler 0x08001df8** (the dump starting at 0x08001df9 was misaligned;
  the handler starts at 0x08001df8 `push {r4, lr}`): reads the operand (new
  scene), CALLs room-entry **0x080009f8** with (scene, subscene 0).
- **Room-entry 0x080009f8:** writes scene/subscene to the native vars, looks
  up the scene descriptor array (`table[scene]`), takes descriptor
  `array + subscene*16`, stores descriptor word 0 (the entry script) into the
  script-PC RAM slot, then does entity/camera setup and returns. **There is no
  branch in 0x080009f8, the RELOAD handler, or the LOAD handler that
  distinguishes LOAD from RELOAD, and no path that skips setting the script PC
  to the entry script.** Both LOAD and RELOAD run the room's entry script in
  full (all five CALLs).

**Traced:** a RELOAD 1 into 4/1 runs exactly the same entry script (0x08084540)
as a LOAD into 4/1. The earlier live finding that "RELOAD does not advance
VAR130" is therefore **not** a LOAD/RELOAD difference — it is the TEXT gate
(§2): the cutscene ran and parked at its TEXT, which was never advanced (or
was interrupted). A savestate load, by contrast, does **not** run the entry
script at all — it restores RAM (including the script PC) as saved, so an F4
restore to a free-roam checkin leaves the game in free roam with VAR130
unchanged. That is why F4 alone never advances VAR130.

**Cutscene C and the forced award (traced mechanism, provisional
explanation):** cutscene C (0x080853da) gates on VAR130==8 and runs phase C via
BLOB-SEL VAR416. Phase C (0x080855b6) contains CALLs to TEXT routines
(0x08085de6, 0x08085e04, 0x08085e13 — same CALL+TEXT pattern) **before** the
award subroutine CALL (0x0808571b → 0x0808574f → VAR79=7). So even with
VAR130=8 and VAR416=4 forced, the award does not fire until those phase-C
TEXTs are advanced. The live forced re-entries showed no award and no reported
TEXT — consistent with the cutscene parking at its first TEXT (unadvanced) or
being interrupted. **Provisional:** forcing the values is not sufficient because
the TEXTs still have to be advanced; the natural 4/2 progression is the
reliable path, since it arrives at the entry with the story state that the
cutscene expects. Whether phase C has any *additional* gate beyond VAR130==8
and VAR416==4 (e.g. a flag set only by the 4/2 handler) is **not** established
by this trace and remains open — the TEXT explanation alone accounts for the
live negative result.

---

## 6. Live procedure to advance VAR130 1 → 2 → 4 (concrete, testable)

Prerequisites (live checkin state): scene 4/1, VAR130=1, VAR136=0 (verify with
var130_diag; add VAR136 to the diag — byte var 136 at 0x02003990+136 =
**0x02003a18**). No forces active. Pin file "off".

**Step 1 — VAR130 1 → 2 (entry cutscene A).** The checkin is already in 4/1,
but a savestate load does not run the entry script, so re-enter 4/1 to trigger
it. Reliable re-entry: use the world-map exit (LOAD 10) then re-enter Sandy
Bay — or a RELOAD 1 (both run the entry script, §5). On entry, **watch the
screen for the "Oh yeah!!" TEXT dialogue** (trident hamster portrait). Advance
it with **Tab+X holds (~2–2.5 s each)** until the dialogue box closes and the
game returns to free roam. Do **not** load any Lua script and do **not** press
F4 while the dialogue is up (either interrupts the cutscene). Then read
var130_diag: **expect VAR130=2**. If the dialogue does not appear on entry,
the entry script did not run — check pc_diag for pc in 0x08084540–0x08084559
(entry) or 0x0808529c–0x08085348 (cutscene A) during the entry; if the pc never
enters that range, the entry was a savestate restore rather than a real
LOAD/RELOAD.

**Step 2 — raise VAR136 to >= 2 (4/1 gameplay).** With VAR130=2, play in 4/1:
trigger main-loop menu cases (the Tile-A sel-2 strip, sel-3/sel-4/sel-5 tiles,
and — once the VAR130=2 blob is live — any new tiles) and select menu items.
After each menu interaction, read the VAR136 diag. **Expect VAR136 to become
3** after one of the case-7/8/9/10/11 menu-item handlers runs (the exact item
is unpinned; watch VAR136, do not guess). Do not leave 4/1 yet — VAR136 is a
persistent var, but the VAR130=3 step needs a re-entry.

**Step 3 — VAR130 2 → 3 → 4 (one re-entry, entry machine + cutscene B).**
Leave 4/1 and re-enter (world map → Sandy Bay, or RELOAD 1). On this entry:
the entry machine sees VAR130==2 and VAR136>=2 → sets VAR130=3; then cutscene
B runs and shows **seven TEXT dialogues** — advance **all** of them with Tab+X
holds until free roam returns. Then read var130_diag: **expect VAR130=4**.
(If VAR130 is still 2 after this entry, VAR136 was <2 — repeat Step 2. If
VAR130 is 3 but not 4, cutscene B was interrupted mid-TEXTs — re-enter and
advance the remaining TEXTs.)

**Step 4 — verify the VAR130=4 blob.** At VAR130=4, dump the 4/1 attr map
(dump_attr_41c-style one-shot, new filename). **Expect** the patch-B tiles
(sels 7/8) to be present if the BLOB-SEL/SWITCH is 0-based (patch B at VAR130
4–8), or absent until VAR130=5 if it is 1-based (patch B at VAR130 5–9). This
resolves the indexing ambiguity from the s42 report. If sel-7/8 tiles are
present, the FLAG169 step (2-item menu item 1 → Ta-Dah + FLAG169=1 + VAR130=7)
and the sel-1 tile (4/1 → 4/2, RELOAD 2) should now be reachable — proceed
with the s42 walkthrough Steps 0–1.

**What NOT to do (traced):**
- Do not expect F4 (savestate load) to advance VAR130 — it restores RAM as
  saved and does not run the entry script.
- Do not load a Lua script or press F4 while an entry-cutscene TEXT is on
  screen — it interrupts the cutscene before the VAR130 write.
- Do not treat a pc reading of the native idle address (0x084aa355) during a
  TEXT wait as proof the entry script finished — check whether a dialogue box
  is visible on screen first.
- Do not force VAR130/VAR416/FLAG169 and expect the award without advancing
  the entry cutscene TEXTs — the TEXTs gate the writes.
- Do not use the sel-2 tile strip as the reunion trigger (VAR96==2 handler
  CALLs the award routine without setting VAR79 — sel7 report §4).

---

## 7. Open items / provisional labels

1. **Residual pc puzzle (provisional):** the live RELOAD/world-map re-entries
   showed pc at the native idle address (0x084aa355) with VAR130=1 and no TEXT
   reported. The static code says cutscene A must have run and parked at its
   TEXT. The most likely resolution is stale/misread pc_diag sampling while a
   TEXT was displayed (see §2), but a script-context subtlety (entry script
   running in a different context slot than pc_diag reads) is not ruled out.
   Test: on the next entry, screenshot the moment the entry script runs and
   confirm the "Oh yeah!!" TEXT is visible; check pc_diag at that exact moment.
2. **VAR136 exact trigger (unpinned):** which menu case/item first sets
   VAR136=3. Resolved live by watching VAR136 during 4/1 menu play (Step 2).
3. **Phase-C additional gates (open):** whether the award cutscene needs
   anything beyond VAR130==8, VAR416==4, and advancing its TEXTs. Only the
   natural 4/2 progression settles this.
4. **VAR130→blob indexing (open):** resolved by the Step-4 attr dump at
   VAR130=4 (and, if absent, at VAR130=5).
5. **Setup slowness (unexplained, non-blocking):** the 4/1 setup routine
   (0x0808465d, big blob/map loads) appeared to take many seconds live. It
   contains no WAIT that would stall it indefinitely; likely emulator/Lua
   overhead, not a script gate.

## 8. Scripts

| Script | What it does |
|---|---|
| `v130_a.py` | 4/1 entry script, entry machine, cutscene A/B/C region dumps |
| `v130_b.py` | Referrers into entry/cutscene addrs; VAR136 write/read censuses; VAR130 read census |
| `v130_c.py` | Capstone: RELOAD/LOAD handlers + room-entry 0x080009f8; scene-4 table read |
| `v130_d.py` | CALL 0x08085c36 (cutscene A TEXT routine); opcode dispatch table; handlers for ops 0x0b/0x44/0x10/0x02/0x3b/0x13/0x3e |
| `v130_e.py` | TEXT (op 0x1a) and op 0x19/0x1f/0x05 handlers; raw TEXT bytes at 0x08484940; native 0x084b3b8f |
| `v130_f.py` | Setup routine 0x0808465d; cutscene B full; VAR136 writers' context; VAR130=6/7 handlers |
| `v130_g.py` | Approach to VAR130=6 handler; referrers into VAR136 routines; TEXT op bytes |
