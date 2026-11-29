# Couple detection live progress — 2026-10-31, session continuing after compaction

## Live pipeline (still running)
- MultiServer localhost 127.0.0.1:38282, BizHawk 2.10, BizHawkClient auto-authenticated Player1
- Seed: test_harness/output_couple_diff/unzipped/AP_13515657874892102023 (vanilla_words)
- RAM dump: test_harness/dump_couple_ram.lua, writes /tmp/couple_ram.json every frame
- /tmp/couple_before.json is the Sunny Peak before snapshot (loves 0)
- /tmp cleaned 2026-10-31 ~08:30 EDT: removed all /tmp/*.xwd (tmpfs was full, 512M), kept .png screenshots couple1..couple146

## Key finding, 2026-10-31 ~08:30 EDT
- Start menu (Return) shows Ham-Chat Learned 86/86. Vanilla_words precollect DID inject in-game.
- The A-button book in the field is NOT the full dictionary. It is a contextual list
  (4 words at river south bank, 6 at entrance: Hamha/Hif-hif/Tack-Q/Digdig plus
  Scoochie/Scrit-T at entrance). Full dictionary is via Start, sorted, 86 entries.
- So Hamlift / Yep-P / Bluhoo are known in-game (86/86), but the field A-menu only
  shows them when the game considers them relevant to the facing NPC/object.
  Hamha works as a greeting for any NPC (tested on Bijou follower).

## Sunny Peak geography mapped so far
- Entrance field: sign + mound bottom-left, large tree right, river across top,
  island with tree stump + red can in river, pink butterfly bottom-right.
- River south bank: red can (static, not a boat), seed pile on ground, dock/brown patch.
  Moving Right along south bank triggered Pepper's "Eeeeeeek!" cutscene once.
- Crossing river: at a dock x east of the can, moving Up transitions to a north
  grass field with logs west, river north, large rock/cliff east, Bijou following.
  That field's north is again a river with a plank at top-right, yellow stepping
  rocks at top-left. Its south exit is back to the south bank room (west move).
- Oxnard NOT yet found. He is top-left in the CutyRamzez map (Heyhoo podium, logs
  behind two hams). The two hams (Hamlift duo, sunflower couple) are also not yet
  identified in-game. Bijou (pink/tan follower) is not Oxnard or Pepper.

## RAM diff, current vs before
- loves still 0, meter 0/0. No couple reunited yet.
- Newly set since before: 0x0d (byte1 mask 0x20), 0x12 (byte2 mask 0x4),
  0x1cb (byte57 mask 0x8, earlier Pepper-scream candidate), 0x2cd (byte89 mask 0x20)
- Cleared since before: flag 0x06 (byte0 0x40 -> 0x00)
- These are NOT written to couples.json. They are story-progress candidates only,
  need reproduction in a second session before any use.

## What is still needed
1. Find Oxnard in Sunny Peak, Hamha him, then find the Hamlift duo, learn/use
   Hamlift on Pepper (sunflower petals / leaf), say Yep-P, then Bluhoo, then
   return to Oxnard to trigger the reunion, wait for award animation, confirm
   loves 0 -> 1 in /tmp/couple_ram.json, then diff.
   - Walkthrough route now re-read (CutyRamzez 4.1, lines 370-448 in
     supercheats txt): entrance -> forward (Bijou screams) -> Hifhif seeds ->
     over river -> Stickie moving bushes (Blushie) -> right to Bijou crying ->
     Hifhif seeds, back -> forward to two hams, jump up logs behind them ->
     Hamha Oxnard (Bluhoo) -> tree trunk (Heyhoo) -> blanket (Gogo) ->
     newspaper/strap -> Tack-Q tree (acorn) -> Hifhif bush hamster (20 seeds)
     -> Digdig seeds -> Hamha feather (Condor's Wings) -> down vine x2 ->
     left, Lookie near Arnie (Pakapaka) -> right, boat, Pakapaka rope ->
     Hamha orange hamster, Yep-P (Putput) -> left, Heyhoo swan/Seamore
     (Offdoff) -> Offdoff swan, battery bridge, Offdoff battery -> forward,
     up logs, right x3, down vine, Digdig hole, re-enter (battery -> log)
     -> boat, Putput battery, ride up to Bijou (Mega-Q) -> boat to orange
     hamster, get out, left, forward, Heyhoo two hams (Hamlift) -> boat to
     leftmost dock, left, Hamha Arnie -> back left, up vine, Hamlift dead
     leaves, Yep-P, Bluhoo (Oopsie) -> back to Oxnard (Gossip-P, reunion).
   - Field A-menu is contextual: 4 words by default, 7 words (Hamha/Hif/Tack/
     Dig/Lookie/Putput/Offdoff) when facing the river can/boat area.
     Menu navigation via Down taps is unreliable (missed presses).
   - South bank room (can in river, island with stump, seed pile) and
     north bank room (logs west, rock east, Bijou following) are mapped,
     but the log climb to Oxnard and the boat dock have not been found yet.
     Screenshot-only navigation is the bottleneck.
2. Reproduce any candidate flag in a second session before writing it.
3. Only after all 12 couples have reproducible flags: fill couples.json, tests,
   full suite, Generate, push (scoped repo approval already given).

## Navigation notes
- Short holds (1s) move a small step; long holds (3-5s) cross a whole field.
  Taps alone do not move reliably.
- Game window id 2097295, Lua console 2097703. Use windowraise for game before
  sending movement keys, otherwise keys go to Lua console.
- Screenshots: xwd to /tmp/s.xwd, convert to png, delete xwd immediately to
  avoid filling /tmp again.

## Script tracing, 2026-10-31 (method switched by xaldin31: tracing instead of playing)
- Award selector is byte var 0x79 (RAM 0x02003a09). Exactly one script site sets
  each selector 1-21. Both award call sites (0x080d1610, 0x080d1767) are in shared
  Status/award subroutines (root 10.5), not couple scripts.
- Selector -> AP couple, confirmed by announcement text in the same script:
  1 Oxnard and Pepper (0x0805926f, "Oxnard and Pepper are back together")
  2 Arnie and his little brother (0x08061fec, "Brotherly love has been saved")
  3 Hamlift Duo (0x0806ceb9, sunflower couple, Lovedove word 0x4d in reunion text)
  4 Seamore and Barrette (0x0808d526, game spells Barrette; couples.json says Barette)
  5 Pashmina and Penelope (0x0809522b)
  6 Sea Captain and his Wife (0x0808f220)
  7 Blue Tail and Shy Girl (0x08085775, "super cute blue tail", "very, very shy",
     palm-tree letter; note: this script is Sandy Bay beach, not Boo Manor as
     couples.json area says)
  8 Sandy and Maxwell (0x0807cae5)
  11 Robot and Inventor (0x08081a96, "bond between hamster and machine")
  12 Strong Couple (0x080a2ae7, "mighty couple ... even stronger")
  14 Howdy and Dexter (0x080a52da)
  15 Go-P Hamster and Closet Girl (0x0809c004, trunk scene, Dingding learned
     after announcement; Dingding is a required word for this couple in couples.json)
- Non-AP selectors: 9 Fun Land Ferris-wheel date ("A new love has been born!
  Though it appears that hers was born first!"), 10 family wallet story,
  13 Ham Red mother, 16 Wild Woods wedding, 17 Wild Woods inventor and wife,
  18 Bog and the sick Monkey, 19 George and his sweetie (Boo Manor area script 9.4),
  20 ending/test, 21 Cappy and Seedric (hot springs, friendship).
- Event-flag search result (negative, important): only 2 of the 12 AP couples
  have a clean single-write flag set in their award segment:
  1 Oxnard -> flag 0x00eb=1 at 0x080592fd, reads in Sunny Peak scripts
  2 Arnie -> flag 0x00f0=1 at 0x0806219c, reads in Sunny Peak scripts
  Selector 21 (non-AP) follows the same pattern: flag 0x01a7=1 at 0x0805c572,
  guarded by branch on 0x01a7==0 at 0x0805c56a.
  For selectors 3-15, no single-write flag is set in the award segment or in
  the containing root script's reachable flag writes that reads as a
  post-reunion gate. Shared flags 0x00ea / 0x0102 are set before every award
  and are NOT couple-specific.
- Conclusion: the game does not appear to store a persistent per-couple
  resolution flag in event flags for most couples. Story progression is
  tracked by loves count + story-stage flags, and couples cannot repeat
  because their scenes move on. Therefore resolution_flags should NOT be
  filled from script analysis alone, and NOT filled for only 1-2 couples
  (all-or-none rule from push c8ff840).
- Viable client detection instead: transient selector capture. Client polls
  RAM at 0.25s; when loves (u16 0x0201D0CC) increments, byte var 0x79
  (0x02003a09) holds the selector for that award, set before the award call
  and not cleared until a later scene/Status change. Map selector -> AP
  couple id (1,2,3,4,5,6,7,8,11,12,14,15 -> AP 1,2,3,4,5,6,9,8,7,10,12,11).
  Limitation: a reunion done while the client is disconnected cannot be
  recovered from RAM on reconnect (selector is cleared, count alone does
  not identify the couple); the server already knows checks reported in
  earlier connected sessions.
- couples.json NOT changed by tracing. Next step, if approved: implement
  selector-based detection in Client.py with unit tests, keeping count
  fallback only for the pre-existing behaviour until it is replaced.
