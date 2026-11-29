# Open questions and dead ends

## Open questions

1. **Ending 2's firing condition.** [Static — Ghidra/hamtools] The record at
   `0x08467370` is dispatched by native code. Whether it requires all 12
   couples, requires flag 400, or fires on a world-map tile is undetermined.
   Live probe: from a save with all 12 couples reunited, enter the world map
   and watch for pc `0x080DC450` and flag 401 0→1; repeat with flag 400 clear.
   Full recipe in `raw/endings_2_3_trace_2026-11-16.md` §7.
2. **The live flag-67 setter.** [Static — Ghidra/hamtools] Only debug-ladder
   sites were found. The in-game setter was never located. The client logs
   the flag transition; the logic does not depend on it.
3. **The 7/2 cutscene loop.** [Muse — live BizHawk] Var15=2 reaches the 7/2
   entry cutscene, which loops and never reaches free roam. Partly an
   artifact of a var15 holder outliving the router dispatch; whether the
   in-game cutscene loops identically is unconfirmed in either region.
4. **Persistent markers for the six transient couples.** [Provenance unclear]
   Needs new RAM research. A reunion while disconnected is currently lost.
   Failure mode is a missed check, never a misattributed one.
5. **The 35 unreportable overworld locations.** [Static — Ghidra/hamtools]
   Seed/acorn grants go through shared flag-less helpers; rock grants have
   no per-site flag. Per-location reporting needs a ROM patch or transient
   scene-context detection. The pool would go 152→187.
6. **Flag 189 shared by Rainbow Key and Cave Acorn.** [Static — Ghidra/hamtools]
   Needs tracing of Rainbow Key's real flag. Removing it would drop the pool
   to 151.
7. **Currency re-injection on client restart.** [Muse — live BizHawk]
   Documented in `Client.py`, bounded by the caps. Deliberately not fixed.
8. **The Clubhouse performance menu's trigger.** [Static — Ghidra/hamtools]
   Which NPC or action opens the `0x0804FB0F` block was not traced. The flag
   chain and the four menus were decoded.
9. **Whether Ending 2 teaches a word via a native.** [Static — Ghidra/hamtools]
   No script-level lesson exists in the Harmony routine, but six natives are
   called. A before/after learned-count read settles it.
10. **The sel-9 guide discrepancy.** [Guide — CutyRamzez] [Guide — Caiterz]
    The guides traverse 2.9→2.12 without mentioning a deadlock. Reconcile
    their route against the sel-9 handler before calling the deadlock
    unconditional. The fix is unaffected.

## Dead ends — do not redo

- **FLAG2 / FLAG390 hunting.** [Static — Ghidra/hamtools] Neither has a
  writer in the shipped ROM. Flag 390 does not gate cursor 7 (area flag 70
  does). Closed 2026-11-07.
- **Walking 2/1→2/11, or a sel-2 ROM fix.** [Muse — live BizHawk]
  [Static — Ghidra/hamtools] SEL=2 should load 2/11, but the live landing
  is the title screen; no static defect exists in the transition code, so no
  clean 1-byte fix exists. Use var15=11 on the world map instead (proven
  live 2026-11-09).
- **The Hamtast lesson patch.** [Muse — live BizHawk] Removed; the natural
  route exists. Do not re-apply it.
- **Seedric's FLAG239.** [Static — Ghidra/hamtools] Path 2 is reachable
  before the first trade, so the flag must not be adopted for id 336.
  Resolved, do not adopt. Closed 2026-11-08.
- **Rock locations from type guesses.** [Static — Ghidra/hamtools] Rocks have
  no per-site flag. `rock_shuffle` stays a documented no-op.
- **Flag 296 as a location flag.** [Static — Ghidra/hamtools] It is the Sandy
  4/6 treasure hunter, not the Jar Trade. The Jar Trade sets no unique flag.
- **Re-adding the required_couples gate to defeat_spat.** [User — live play]
  User decision, 2026-11-16. The gate survives only as the opt-in
  `spat_requires_couples`.
- **The starter-leak live run.** [User — live play] Waived by the user,
  2026-11-12. The patch is expect-then-write and test-covered.
- **Sesam-E step 2 and the Chukchuk/Hamteam lessons.** [Muse — live BizHawk]
  Blocked in the live lineage; the words arrive as AP items. Do not spend
  another live session on them without a new route.
- **The 2.15 route.** [Static — Ghidra/hamtools] Statically normal, but the
  only exit is a closed loop and live entry lands off-map. Do not route
  through 2.15.
- **The "3-board" probes that wrote flag 160.** [Muse — live BizHawk]
  Superseded by the corrected probe. Do not reuse the old scripts.

## Guide errors already corrected (do not regress)

[Guide — Caiterz] Bloat-T is in Sunny Peak (2/20), not Wild Woods; Caiterz's
own walkthrough says so, contradicting its word list. [Guide — Caiterz] The
game has 21 loves, not 20; Caiterz's header excludes the finale.
[Guide — 23jasdog23] Spellings CHUCKCHUCK / PERSKIE / RUB-RUB are the
guide's variants; the game's spellings are Chukchuk, Perksie, Rubrub.
[Guide — Caiterz] The duplicated Harmony-words passage teaches Passchat +
Tran-Q + Gofor once, not twice. [Guide — Caiterz] The Cappy/Bog passage
merges two events: Hampact (6/19) and the Cappy/Seedric love (selector 21).
[Guide — toby_lover] "Wait-Q" in §3.26 is a guide error; the word is Wake-Q.
[Guide — Caiterz] Bloat-T "Wild Woods" (see above); the Class B dance recipe
is toby_lover's own guess, low confidence. [Provenance unclear] The gem count
is 30, not 28; both guides with a gem list agree.

## Raw files

- `raw/endings_2_3_trace_2026-11-16.md` — open questions 1, 8, 9, with probes
- `raw/walkthrough_gap_audit_2026-11-11.md` — guide errors and omissions
- `raw/overworld_backlog_trace_2026-11-08.md` — the 35 unreportable locations
- `raw/deliverables_checklist.md` — open decisions and their resolutions
- `raw/dynamic_testing_pickup_2026-11-06.md` — running log of what was tried
