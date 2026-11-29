# The Archipelago client

## How it works

`HamHamBizHawkClient` (in `Client.py`) talks to BizHawk through the generic
BizHawk Lua connector (`connector_bizhawk_generic.lua`, loaded from the
Archipelago data path; a copy elsewhere fails on `lua_5_3_compat`). It polls
game RAM every frame and reports location checks to the multiworld server.
[Muse — live BizHawk] The full loop was verified end to end on 2026-11-09:
MultiServer on 127.0.0.1:38281, BizHawkClient authenticated as Player1, 34
checks accepted live, including a Lovedove check reporting through the flag
102 proxy.

## What it watches

- **Word checks:** the word flags (word_id + 70) plus the learned-count
  guard. It reports nothing unless learned_count (`0x03003DB0`) is non-zero
  and equals the count of set word flags. [Muse — live BizHawk] That guard
  caught a real failure live in 2026-11-08: injected words had bypassed the
  count (23 vs 27 flags set), so the client correctly reported nothing until
  the count was fixed. The guard is correct behaviour, not a bug.
- **Overworld checks:** their resolution flags, read directly.
- **Couples:** persistent flags (235, 240, 312, 388), word-flag proxies
  (147 Lovedove, 102 Dingding), or transient selector+loves. The selector
  table is `SELECTOR_TO_COUPLE_ID` in `Client.py`. A partial read leaves
  loves/selector as None, and the loves baseline advances only on a complete
  poll, so a short read cannot skip past an unreported reunion.
- **Sandy Bay unlock:** flag 67 is logged on its 0→1 transition as an
  observation. It never reports a location check.
- **Defeat:** flag 400, gated on the goal byte (see `goals-endings.md`).

## Receiving items

Items arrive by direct RAM writes, never by calling the lesson routine.
[Muse — live BizHawk] For a word: the flag is set, the word is appended to
the acquisition list at `0x030037C0`, and learned_count is incremented. For
seeds, acorns, and rocks: the counter is incremented, capped at 999/50/999.
Access items are ignored on receipt; they are logic-only. A failed RAM read
no longer consumes a received item: each item has its own `received` flag,
and a failed read returns without advancing the index.

On-screen notifications: the client opts in to the INCOMING and OUTGOING
text categories in `set_auth`, so the server's ItemSend messages appear as
an on-screen banner with the item's true Archipelago name (for example,
"Player1 found their Sunflower Seed Pack (Sunny Peak - Strap)").
[Muse — live BizHawk] Verified live 2026-11-17 with a real location check
(`/send_location`). The cheat `/send` does not produce a banner: it emits no
ItemSend PrintJSON. Only real location checks do.

## The re-report fix

On (re)connect, `ctx.checked_locations` is empty until RoomUpdate lands, so
the watcher recomputed every check from RAM and re-sent all of them every
poll (about 99 checks, server-deduped, filling the log). [Muse — live BizHawk]
The fix tracks sent locations per socket (`_sent_locations` + `_last_socket`)
and filters them out. A new socket clears the set, so a check lost to a
dropped connection is re-sent.

## Limits, stated plainly

- A reunion while disconnected is lost. The six transient couples have no
  persistent marker in RAM. Nothing in the client can recover it.
- Currency re-injection on client restart: received seeds/acorns/rocks are
  re-applied to a fresh game file, bounded by the caps. Deliberately not
  fixed; persisting the index would starve a fresh game file.
- The connector stops listening after a disconnect. Restart EmuHawk for a
  fresh session.
- The client reads the goal byte and required-couples count from a metadata
  block in the patched ROM (goal byte at offset 78). If the metadata read
  fails, both are reset to None rather than going stale.
- The emulator must run without frameadvance auto scripts for a stable
  client link; the connector link flaps under ~1fps throttling.
  [Muse — live BizHawk]

## Raw files

- `raw/deliverables_checklist.md` — client fixes and verification (B1–B12)
- `HamHamPelago/Archipelago/worlds/hamham_heartbreak/Client.py` — the client
  as shipped (not copied into this package)
- `HamHamPelago/Archipelago/worlds/hamham_heartbreak/docs/setup_en.md` —
  player setup guide
