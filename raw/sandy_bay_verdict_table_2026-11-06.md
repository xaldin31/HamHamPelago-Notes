# Sandy Bay backlog verdict table

**Date:** 2026-11-06. **Method:** static only (hamtools `events.walk` on the base ROM
`~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`; op-0x46 flag census
for scene 4 and whole-ROM sole-write/never-cleared checks; handler context dumps).
No emulator, no BizHawk, no live game state touched. Nothing written to the repo.
This closes the known static gap (static_completion §6 item 8).

**Verdict key:**
- **RESOLVABLE** — a sole-write, never-cleared flag marks this exact pickup/award.
- **UNRESOLVABLE** — no such flag exists (rock grants, seed grants, trade clears).
- **NEEDS-LIVE** — static evidence is ambiguous; only a live capture can settle it.
- **ALREADY-REPORTABLE** — already in the 37 reportable overworld checks.

**Quality bar (same as Oxnard 235 / Arnie 240):** a resolution flag must be a single
op-0x46 write in the whole ROM, never cleared. Never use flags 263/264/265 (global
learn-state) or flag 296 (treasure-hunter marker) as a resolution flag.

## Verdict table (10 locations)

| # | Location (id) | Verdict | Flag | Sole-write address | Evidence / notes |
|---|---|---|---|---|---|
| 1 | Sandy Bay - Hidden Riches (385) | **RESOLVABLE** | **323** | `0x0808fb92` (4/7) | Sole op-0x46 write in the whole ROM (`=1`), never cleared. Handler: word-menu item 2 (Hif-hif) → CALL `0x084ad707` (event setup) → FLAG323=1 → VAR9=4 → CALL `0x0804decf` (event helper). Same shape as Condor's Wings (FLAG321), Great Springs (FLAG322), Flower Waltz (FLAG326), Moonlight (FLAG327), Dizzy for You (FLAG324). Event-name table `0x08465e28` lists Hidden Riches at i=0x0b; this 4/7 caller is the only unattributed Sandy Bay event-helper caller (Dizzy for You is 4/13). Trigger Hif-hif matches the location's "sniff the note" requirement (Tack-Q is the boulder prerequisite). |
| 2 | Sandy Bay - Beach Jar 1 (386) | **NEEDS-LIVE** | — (175/176/177/178 unassigned) | set sites `0x080874d9` (4/2, flag 175), `0x08089dbf` (4/3, flag 176), `0x0808bc0f` (4/4, flag 177), `0x0808cc17` (4/5, flag 178) | Four jar pickups set four per-site flags (each a single `=1` site), but only three Beach Jar locations exist and the physical mapping is unestablished. Do NOT assign 175/176/177 to Jar 1/2/3 without a capture. Live capture needed: pick up the jars one at a time in a known physical order (beach_club, dock_area, umbrella_area) and record which flag sets at each pickup; also determine which of the four pickups has no Beach Jar location entry. Note the flags are cleared by the Jar Trade (clear sites `0x0808e8c0`, `0x0808e8eb`, `0x0808e916`, `0x0808e941`), so a resolution flag here would only be valid if polled promptly after pickup. |
| 3 | Sandy Bay - Beach Jar 2 (387) | **NEEDS-LIVE** | — (same as above) | same set sites as above | Same as Beach Jar 1. The mapping of the three named locations (beach_club, dock_area, umbrella_area) to flags 175/176/177/178 is the open item. |
| 4 | Sandy Bay - Beach Jar 3 (388) | **NEEDS-LIVE** | — (same as above) | same set sites as above | Same as Beach Jar 1. |
| 5 | Sandy Bay - Jar Trade (389) | **UNRESOLVABLE** | — | — | The trade loop (captain's wife, `0x0808e8b8`–`0x0808e964`, 4/6) only clears flags 175–178 (clear sites `0x0808e8c0`, `0x0808e8eb`, `0x0808e916`, `0x0808e941`) and grants AddRocks (3 per jar); it sets no unique flag. Flag 296 (`=1` at `0x0808ec91`, 4/6) is the treasure-hunter's first-secret marker, not the trade — never use it. The trade is also repeatable, so no first-time marker exists. (Side note: the loop grants AddRock x3 per jar, not seeds as `locations.json` says — a data discrepancy worth confirming, but it does not change the verdict.) |
| 6 | Sandy Bay - Soccer Perfect Round Seeds (392) | **UNRESOLVABLE** | — | — | No sole-write, never-cleared flag in scene 4 is attributable to a perfect soccer round (full scene-4 and whole-ROM op-0x46 census done). The 4/7–4/8 flag cluster that might look like candidates (FLAG290 with 4 set sites, FLAG291 with 2, FLAG293 with 2) are multi-site stage flags in an NPC/cutscene sequence, not a perfect-round marker. A perfect round is a repeatable minigame score outcome; the seed grant is via a native with no accompanying script flag (same pattern as Scoochie Sunflower Seeds, "5-seed grant confirmed, no flag"). A live perfect-round capture (watching the flag array) would confirm the absence. |
| 7 | Sandy Bay - Beach Cave Rock Pile (393) | **UNRESOLVABLE** | — | — | Rock grants use op 0x1c AddRock, which sets only the transient flag 0x13 and has no per-site persistent flag. `rock_shuffle` stays a documented no-op for this reason. Note: FLAG318 is a sole-write, never-cleared flag (`=1` at `0x08086bca`, 4/2) set in a code block that also does an AddRock (`0x08086be7`), i.e. a first-time marker alongside a repeatable rock grant — but it cannot be attributed to the Beach Cave (or Treasure Island) rock pile on static evidence: the physical rock pile for the 4/2 handler is unidentified and the backlog rock piles are Digdig spots whose AddRock sites are not pinned. A live capture (Digdig at each rock pile, watch flags) could attribute FLAG318 if it proves to be one of them. |
| 8 | Sandy Bay - Treasure Island Rock Pile (394) | **UNRESOLVABLE** | — | — | Same as Beach Cave Rock Pile. AddRock, no per-site flag. Same FLAG318 caveat (unattributed 4/2 first-time flag + AddRock; needs a live capture to attribute). |
| 9 | Sandy Bay - Palm Tree Seeds (395) | **UNRESOLVABLE** | — | — | No sole-write flag in scene 4 maps to the palm-tree Tack-Q seed grant. The only unattributed single-write flag in 4/1 is FLAG299 (`=1` at `0x080858eb`), which sits in the 4/1 entry-cutscene / VAR130 progression (immediately before the Ta-Dah FLAG169 set) and is a story-stage flag, not a palm-tree grant. Seed grants carry no accompanying script flag (precedent: Scoochie Sunflower Seeds). A live capture (Tack-Q the palm tree, watch the flag array) would confirm the absence. |
| 10 | Sandy Bay - Blue Marble Follow-up Seeds (396) | **UNRESOLVABLE** | — | — | No sole-write flag marks the follow-up dig. The Blue Marble pickup itself sets FLAG170 (already reportable) plus companion FLAG285 (`=1` at `0x08089d72`, set in the same handler immediately before FLAG170, never cleared) — FLAG285 is part of the marble pickup, not the follow-up dig. The follow-up (Digdig the spot again after taking the marble) is a separate seed grant with no flag set alongside it. A live capture (Digdig the blue-marble spot after taking the marble, watch the flag array) would confirm the absence. |

## Summary

- **RESOLVABLE: 1 of 10** — Hidden Riches (385), flag **323** (sole write `0x0808fb92`, 4/7, never cleared). This is the only Sandy Bay backlog location with a clean resolution flag. If the user approves it, adding `resolution_flags: [323]` to its `locations.json` entry re-adds it to the runtime pool (pool 135 → 136).
- **NEEDS-LIVE: 3 of 10** — Beach Jar 1/2/3 (386/387/388). The four jar flags (175/176/177/178) are per-site sole-write set sites, but the mapping of the three named locations to the four flags is unestablished. One live capture settles all three: pick up the jars one at a time in a known physical order and record which flag sets at each pickup (and which pickup, if any, has no location entry).
- **UNRESOLVABLE: 6 of 10** — Jar Trade (389), Soccer Perfect Round Seeds (392), Beach Cave Rock Pile (393), Treasure Island Rock Pile (394), Palm Tree Seeds (395), Blue Marble Follow-up Seeds (396). Reasons: the trade sets no flag (and clears the jar flags); the soccer perfect round is a repeatable minigame score with no flag; the rock piles use AddRock (transient flag 0x13 only); the two seed grants have no accompanying script flag.
- **ALREADY-REPORTABLE: 0 of 10** — none of the ten is in the 37 reportable overworld checks; none has a `resolution_flags` entry in `locations.json`.

## Live captures that would settle the NEEDS-LIVE ones

- **Beach Jars (one capture, settles all three):** starting from a fresh Sandy Bay save, pick up the jar in the beach_club area, note which of flags 175/176/177/178 sets; repeat for the dock_area jar and the umbrella_area jar (one at a time, checking the flag array after each). This establishes the physical→flag mapping and reveals which of the four pickups (4/2, 4/3, 4/4, 4/5) has no Beach Jar location entry. Do the capture before any Jar Trade, since the trade clears all four flags.
- **Confirmations of absence (optional, for the UNRESOLVABLE seed/rock/soccer ones):** play a perfect soccer round, Tack-Q the palm tree, Digdig the blue-marble spot after taking the marble, and Digdig each rock pile, watching the flag array after each. If no flag sets, the UNRESOLVABLE verdicts are confirmed live. For the rock piles, also watch whether FLAG318 sets at either pile (that would attribute it).

## Notes / open leads

- **FLAG318** (sole write `=1` at `0x08086bca`, 4/2, never cleared, set alongside a repeatable AddRock) is the one unassigned sole-write flag in Sandy Bay that could be a rock-pile first-time marker. It is deliberately NOT assigned to either rock pile here because its physical pile is unidentified. If a live capture attributes it, one rock pile becomes resolvable.
- **FLAG285** (sole write `=1` at `0x08089d72`, 4/3, never cleared) is a companion flag set in the Blue Marble pickup handler immediately before FLAG170. It is not a separate location; do not use it as a resolution flag for anything other than (potentially) the Blue Marble itself, which already uses FLAG170.
- **Jar Trade reward discrepancy:** the trade loop grants AddRock x3 per jar, but `locations.json` says the trade gives a Sunflower Seed Pack (10 seeds each). The seeds may be granted by the CALL at `0x0808e96e` after the loop, or the data entry may be wrong. Worth confirming live; it does not affect the UNRESOLVABLE verdict.
- **FLAG299** (`=1` at `0x080858eb`, 4/1) is a story-stage flag in the VAR130 progression, not a location flag. Do not use it for Palm Tree Seeds.
- The couple flags in Sandy Bay (FLAG312 candidate for Pashmina) are out of scope here — they are couple flags, not backlog overworld locations.

## Sources

- `docs/backlog-overworld-tracing.md` (the 10 locations, the 296/263-265/ordering rules)
- `data/locations.json` (ids 385, 386, 387, 388, 389, 392, 393, 394, 395, 396; none has `resolution_flags`)
- `sandy_bay_report.md` (scene-4 room graph, couples, word lessons, FLAG386, jar/trade/296 notes)
- `static_completion_2026-11-05.md` (§3.1 flag candidates, §3.2 unresolvable, §6 item 8 — the gap this closes)
- `open_questions_sweep_2026-11-05.md` (Q5 attr blobs, Q6 Sea Captain farewell, Q8 Pashmina award, event-helper callers)
- `funland_static_2026-11-05.md` §5.6 and `clubhouse_sunny_backlog_2026-11-05.md` §3 (event-name table `0x08465e28`, event helper `0x0804decf`/`0x0804def2`, Condor's Wings FLAG321 / Great Springs FLAG322 pattern)
- New scans this pass: `/tmp/sb_verdict_scan.py` (scene-4 op-0x46 census, AddRock sites, native CALL targets), `/tmp/sb_ctx.py` (handler contexts), `/tmp/sb_verify.py` (whole-ROM sole-write check for candidate flags + FLAG323 handler), `/tmp/sb_trade.py` (Jar Trade loop), `/tmp/sb_soccer.py` (FLAG290/291 region). Scan outputs in `/tmp/sb_scan_out.txt`.
