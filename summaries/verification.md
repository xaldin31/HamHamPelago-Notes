# Verification status

## What "verified" means here

Three levels are used in these notes. **Live** means observed in the running
game in BizHawk (mGBA core), with RAM reads and savestates. **Static** means
traced from the ROM by Ghidra disassembly or hamtools script decoding, with
no live run. (Hamtools was a modding repository for this game — a collection
of individual tools, since removed; no single author is known to attribute
it to.) **Waived** means the user explicitly waived live verification
for randomizer work on 2026-11-12, so a static + test-covered result stands
in. Waived items are listed as waived, not as verified.

## Live-verified

[Muse — live BizHawk] All in BizHawk on Linux, 2026-11-05 to 2026-11-17:

- All 86 words learned; the last, Might-T, on 2026-11-11 (flag 109=1,
  learned count 85→86).
- The full Hamtast chain: var125 0→8, flag 137=1, learned count 82→83
  (2026-11-12).
- The 2.2 flag-236 clear and SEL-5 exit to the world map (twice).
- The 2.8 gate (var125==6, flag 472==1, flag 165==0) and the 2.8 SEL-7
  return leg to the world map.
- Minecart boarding (2.7→2.8): stand south of the strip, press X and Up
  together. X alone opens the generic menu.
- The Fun Land return route (3/7→3/2, pin onto the feet SEL-1 strip).
- Wild Woods hops 6/12→6/11→6/14→6/18→6/19, and 6/19→6/18 via the front
  SEL-3 tapped from two cells west.
- All four Beach Jars captured (flags 175, 176, 177, 178).
- Spat Tower 7/1 entered live (cursor 7, flag 390=0); flags 673/674/675 fired
  in one visit.
- Couple reunions live: Oxnard, Arnie, Pashmina, Robot/Inventor, Go-P, and
  couple 9.
- The full AP loop: MultiServer, BizHawkClient authenticated as Player1, 34
  checks accepted in one session, including Lovedove through the flag 102
  proxy.
- Item notifications on screen, via a real location check (2026-11-17).
- The var15 router values 7, 8, 14 (live entries to 2/7, 2/8, 2/14) and 11
  (live entry to 2/11, 2026-11-09).

## Static-only

[Static — Ghidra/hamtools] Traced, not run live:

- The defeat itself (VAR209=3). The trace is complete (single writer,
  cutscene-gated, never reset), but the live RAM diff around a natural final
  fight was never done.
- Endings 2 and 3 (flag 401/402): full static traces, including the
  no-word-taught finding for Ending 2 and the no-word-count-gate finding
  for Ending 3. Ending 2's exact firing condition is open (native dispatch).
- The 20 newly traced lesson chains (2026-11-09): 18 of 20 were then learned
  live via AP items; Blushie and Gofor were learned via AP items too, so the
  chains are verified by learning even where the lesson site was not played.
- Boo Manor couple awards: static traces accepted as evidence; live
  verification was not viable because the awards are NPC-conditional and
  forcing does not spawn the NPCs.

## Waived (user decision, 2026-11-12)

[Muse — live BizHawk] [User — live play] The user waived live verification
for randomizer work: "No need for verification if it's towards the
randomizer project." The following stand on static tracing plus unit tests:

- The ent-19, Might-T, and sel-9 ROM patches (byte-verified, test-covered).
- The starter-branch patch live run (five-item checklist defined, not run).
- The 2026-11-13 sweep's bug fixes (each with a test verified to fail before
  and pass after).

## Test status

Suite: 133 passed + 14 subtests (2026-11-24, after the personal-info scrub).
Generate works in full_shuffle, starters_vanilla, and vanilla_words, for
both goals. Fuzz: 10/10 seeds. Sphere report: 187/187 checks reachable and
beatable, 11 spheres, goal beatable. The `.apworld` builds and loads.
[Static — Ghidra/hamtools] One test quirk: pytest was missing after a VM
reset and was reinstalled to the user site-packages; run tests with
`PYTHONPATH` extended to include it.

## EU comparison (2026-11-28, static)

[EU decomp / hamtaro-native] Three comparisons were run against the EU
matching decomp (josealmon/hamtaro-heartbreak, HEAD 14f0aec) and the
hamtaro-native port (josealmon/hamtaro-native):

- **Code diff:** the EU decomp rebuilds byte-identical on Linux (SHA-256
  `40196832…469ffd8`, all 14,487 segments, no EU ROM needed). 4,282 EU
  functions: 3,859 identical (97.9%), 82 differing (2.1%), 341 tiny
  unclassified. Only about 43 functions are genuinely different or absent
  (~6.7 KB). No single address shift exists; 1,875 distinct deltas.
- **Data diff:** English text 99.7% shared (14,037/14,082 strings present in
  the US ROM), English task scripts 98.2%, scene scripts 83.6%, actor visuals
  93.5%, palettes 95.2%, collision 99.8%, audio 94.4%, tiles 71.9%, background
  maps 74.9%. The EU-only bulk is the four non-English languages, dropped by
  design for a US port. AP anchors (JNE var125==6, SETVAR var125=7/8,
  SETVAR var209=3) are each a unique single site in both ROMs: relocated,
  not rewritten.
- **EU routing:** no change. All 168 map descriptors match; all regions,
  entrances, unlock gates, lessons, couples, and goals identical. All three
  US quirks (sel-9, Might-T staging, ent-19) are present in EU, so the same
  four patches apply at EU addresses. One debug-only menu differs (bank 4
  entry-0 option 6). A switch would cost addresses only.

US conversion estimate, after both diffs: 4–7 months (code phase 2–3 weeks,
data phase 4–8 weeks, build/verify/port/AP re-hook the rest). Ranking
unchanged: AP-on-EU-first is cheapest to a working native Archipelago
(2–4 weeks minimal), and keeping BizHawk/US is the best default. The port
is EU-only and Windows-only; the user plays on Linux. No further spike is
needed before starting; the next step, if pursued, is phase 3, the US
`segments.json`/`symbols.json` census.

## Raw files

- `raw/deliverables_checklist.md` — verification status per item
- `raw/hamtaro_native_analysis_2026-11-28.md` — the port, and why not to switch
- `raw/hamtaro_native_us_conversion_2026-11-28.md` — conversion feasibility
- `raw/hamtaro_native_code_diff_spike_2026-11-28.md` — code diff
- `raw/hamtaro_native_data_diff_spike_2026-11-28.md` — data diff
- `raw/hamtaro_native_eu_routing_2026-11-28.md` — EU routing comparison
- `raw/dynamic_testing_pickup_2026-11-06.md` — the running log (mostly
  driver-run health checks from 2026-11-12/13; read the head first)
