# Sandy Bay 4/1 — live notes (2026-11-05, post-checkin)

## State
- Scene 4/1, Hamtaro entry feet (29,15). FLAG67=1 (byte8 0x8b), cursor=4.
- Checkpoint: slot 4 = sandy-bay-checkin-2026-11-05.State (md5 6d446a47). Restore with F4.

## 4/1 attr map (attr_41b.txt, 48 cols x 42 rows, live-verified)
Tile selectors (attr coords = overlay feet-cell coords):
- Tile-A sel=5 at (row 12, col 2).
- Tile-A sel=3 strip, col 2, rows 13-34 (west edge).
- Tile-A sel=4 at (row 35, col 2).
- Tile-A sel=2 strip, row 35, cols 3-38 (south edge).
- Tile-B sel=3 mat, row 36, cols 18-22 (south exit mat, same pattern as 1/1 world-map exit).
No other selectors. The sel-2 strip and sel-3 mat are the exits to trace (static subagent running).

## 4/1 entities (ent_dump_41.txt, live)
- idx 10 Hamtaro (29,15) entry.
- idx 2 (24,3); idx 12 (4,3); idx 13 (2,18); idx 14 (2,3); idx 15 (2,3).
- idx 16 (17,23) — grey/white hamster with blue trident (seen live, bottom area).
- idx 19 (12,23) — pink/red hamster (seen live, bottom area).
- idx 31 (34,14).
- idx 11 hidden (x_raw huge).
NPC identities unconfirmed (Seamore likely the trident hamster; Sandy/Barette candidates for the pink one). A static Sandy Bay trace (subagent 70da6752) is decoding the 4/1 records, room graph, couple handlers, and Fun Land gate.

## Live interaction attempts (negative so far)
- X at (12,24) facing north toward idx 19 (12,23): nothing opened.
- X at (17,24) facing north toward idx 16 (17,23): nothing opened.
- Cause unknown: 4/1 record table was NOT captured (records_41b.txt holds 1/1 data — see below). Rects unknown until the static trace lands. Do not re-try blind X positions.

## Movement / stuck warning
- Tab+direction walking in 4/1 is UNRELIABLE and can leave Hamtaro stuck: after pinning to (12,34)/(12,33) and Tab+Down / Tab+Right holds, Hamtaro did not move (stayed (12,33)); pc moved to 0x08085c3c, opcode 0x1a, var40 0->1, suggesting a script engaged. F4 restore to the checkin clears it.
- Prefer the teleport pin for positioning in 4/1; avoid free-walking, especially near the row-35 sel-2 strip, until the static trace explains the sel handlers.

## Script-load hazard (observed twice)
- Loading a SECOND one-shot dump script in a row returned the game to Clubhouse 1/1 with FLAG67=0 (records_41.txt and records_41b.txt both captured 1/1 data). The first load after an F4 restore works; the second does not. Recovery is F4 (checkin, FLAG67=1 intact). Lesson: load one-shot dumps ONE at a time, screenshot-confirm the Lua Console is open before each load, and verify scene==4/1 (pc_diag) after each. The attr_41b.txt and ent_dump_41.txt captures above ARE genuine 4/1 data (taken on a first load after restore).

## Open
- 4/1 record table (live) — pending static decode.
- sel-2 / sel-3 exit destinations — pending static trace.
- NPC identities, word lessons, couple (Seamore/Barette, Sandy/Maxwell) handlers — pending static trace.
- Fun Land (flag 66) gate from Sandy Bay.

## Live 4/1 record table CAPTURED 2026-11-05 ~10:08 EST (records_41c.txt)
- Captured while in scene 4/1 (one-at-a-time load worked; game stayed 4/1, FLAG67=1).
- Live table = reclist at 0x080e2880 copied to RAM 0x030021e0. Slots 00-01: 0x080e2860, 0x080e2870; slot 02: 0x00000000 (terminator); slot 07: 0x080e288c; remaining slots are stale/other data.
- Records decoded (16-byte [ent, sel, f2, beh, offX, offY, extX, extY]):
  - 0x080e2860: ent 30, sel 0, beh=2 (collision), off (12,8), ext (26,12).
  - 0x080e2870: ent 30, sel 13, beh=0 (X-record), off (16,24), ext (32,0).
  - 0x080e288c: ent 22, sel 14, beh=0, off (20,148), ext (16,0).
- CONFIRMS the static trace: the live beach NPCs (ents 2/12/13/14/15/16/19/31) have NO X-records installed in 4/1. That is why X at (12,24) and (17,24) opened nothing. The only X-record is ent 30 sel 13 (a 4-item menu, main-loop case 13). Ent 30 is a hidden/trigger entity (not in the live ent dump); its position is unpinned (possibly the signpost).
- Implication: the Blue Tail/Shy Girl sel-7 award is NOT triggered by X-ing a beach NPC directly. It is reached via a CALL chain from a 4/1 menu case (per the trace). A focused static trace of the sel-7 trigger is needed.

## Award-gate forcing — NEGATIVE RESULT 2026-11-05 ~10:45 EST
- Forced (test-only, per-frame): VAR130=8 (force_var130_8.lua), VAR416=4, FLAG169=1 (force_flag169.lua). All confirmed by var130_diag.lua (VAR130=8, VAR416=4, FLAG169=1, FLAG278=0, FLAG279=0).
- Tried both RELOAD 1 re-entry (force_reload41/41b/41c) and fresh LOAD entry (world map → Sandy Bay via 4/0 hub → RELOAD 1 → 4/1) with the gates forced. In NEITHER case did the award fire: RAM log shows no selector 7, loves stays 1, learned stays 22. The entry cutscene (0x080853da, phase C) did NOT run.
- Interpretation (provisional): forcing the gate VALUES is not sufficient. The award likely requires VAR130=8 to be set BY the 4/2 handler (0x08086832), which may carry additional state (a flag or var) that the entry cutscene checks, OR the entry cutscene only runs on a specific entry path. The natural 4/2 progression is required; forcing alone cannot verify the award.
- Also confirmed: RELOAD does NOT advance VAR130 (stayed 1 across RELOADs), and a fresh world-map re-entry did NOT advance VAR130 either (stayed 1). The VAR130 1→2 advance via the entry cutscene (0x08085308) did not run on re-entry. The VAR130 advance mechanism is not just re-entry; it likely requires the 4/1 NPC/cutscene interactions.
- LOAD/RELOAD PC injections are UNRELIABLE in 4/1: force_reload41b landed in 2/14, force_worldmap41c landed in 2/13 (wrong scene). The injections race with the script-load hazard (which returns the game to 1/1 or 2/x). Do not rely on PC injections for scene changes in 4/1; prefer natural exits or the hub router.
- Script-load hazard: loading a script (even one at a time) has repeatedly returned the game to 1/1 (Clubhouse, FLAG67=0) — now five times total. Recovery is F4 (Sandy checkin, FLAG67=1 intact). The per-frame force scripts (force_var130_8, force_flag169) KEEP RUNNING across F4 restores and re-apply their values.
- Current live state: scene 4/1, VAR130=8 (forced), VAR416=4 (forced), FLAG169=1 (forced), FLAG67=1. The forces are test-only and should be REMOVED (or the game restored from the clean checkin) before any natural-progression testing, since they mask the true VAR130/VAR416/FLAG169 values.

## Clean restore 2026-11-05 ~10:55 EST (after award-gate forcing)
- Restarted BizHawk (killed mono PID 5673, relaunched PID 9730) to clear the test-only award-gate forces (force_var130_8, force_flag169, force_reload41*, force_worldmap41*). Slot 4 had drifted (md5 470cf08e); restored from the named backup sandy-bay-checkin-2026-11-05.State (md5 6d446a47) and reloaded via F4.
- Reloaded ONLY the safe scripts, one at a time (pc_diag, log_ram_changes_sel, worldmap_diag, var56_diag, teleport_pin, force_var56_1_pf, force_wordflags, force_flag676, var130_diag). One script-load hazard during reload (force_var56_1_pf → 1/1); recovered by F4.
- Clean state verified: scene 4/1, FLAG67=1, cursor=4, VAR130=1, VAR131=0, VAR417=0, VAR427=0, FLAG169=0, FLAG278=0, FLAG279=0, VAR416=0, VAR56=1 (held). The award-gate forces are GONE. Game is ready for natural-progression work once the user decides the path.

## VAR130=2 attr map (live, /tmp/attr_41c_var130_2.txt, 2026-11-05 ~11:13 EST)
- At VAR130=2, the 4/1 attr map GAINS new tile selectors (patch A installed):
  - **Sel 1 (0x0001)**: rows 14–17, cols 27–31 (a block). This is the 4/1 → 4/2 route (sel 1 + Down → RELOAD 2). Patch A present at VAR130=2.
  - **Sel 6 (0x0006)**: row 12, cols 3–9 and 20–30; row 18, cols 33–34.
  - **Sel 12 (0x000c)**: row 14, cols 12–17.
  - Retained from VAR130=1: sel 5 (12,2), sel 3 strip col 2 rows 13–34, sel 4 (35,2), sel 2 strip row 35 cols 3–38, Tile-B sel 3 mat row 36 cols 18–22.
- Patch values (0x0001/0x0006/0x000c) lack the 0x0400 Tile-A bit — the tile selector reads the low 6 bits, so 0x0001 = sel 1, 0x0006 = sel 6, 0x000c = sel 12. The patch bit semantics are now confirmed live: patch values are raw selector numbers.
- VAR130=2 milestone saved (slot 4 + sandy-bay-var130-2-2026-11-05.State, md5 fc88adb0). VAR136=0 at VAR130=2 (needs raising to >=2 for the VAR130 2→3 step).
