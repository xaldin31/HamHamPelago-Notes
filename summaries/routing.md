# Routing

## Regions

Ten regions. [Static — Ghidra/hamtools] Menu (origin) → Tutorial → Clubhouse.
The Clubhouse is the hub: it connects to Sunny Peak, Sandy Bay, Fun Land, Boo
Manor, Wild Woods, and Spat Tower. Sandy Bay connects to Hula Island. The
Victory event sits in Spat Tower. There is no region for the Boutique; it is
reached through Spat Tower's rooms.

## Entrances and Access items

Each entrance requires its Access item, locked to one unlock check.
[Static — Ghidra/hamtools]

| Entrance | Access item | Locked to |
|---|---|---|
| Clubhouse → Sunny Peak | Sunny Peak Access | Ham-Chat Lesson: Hamha |
| Clubhouse → Sandy Bay | Sandy Bay Access | Oxnard and Pepper Reunited |
| Clubhouse → Fun Land | Fun Land Access | Pashmina and Penelope Reunited |
| Clubhouse → Boo Manor | Boo Manor Access | Robot and Inventor Reunited |
| Clubhouse → Wild Woods | Wild Woods Access | Strong Couple Reunited |
| Clubhouse → Spat Tower | Spat Tower Access | Ham-Chat Lesson: Hamscope |
| Sandy Bay → Hula Island | Hula Island Access | Sea Captain and his Wife Reunited |

Access items never enter the item pool. They are placed by
`place_locked_item`. The `free_areas` option drops the Access requirements
from entrances; the Victory rules still apply.

## The in-game side of the gates

World-map cursor is var108: 1 Clubhouse, 2 Sunny, 3 Fun Land, 4 Sandy, 5 Boo,
6 Wild Woods, 7 Spat. [Static — Ghidra/hamtools] Area flags are 64–71
(64 Clubhouse, 65 Sunny, 66 Fun Land, 67 Sandy, 68 Boo, 69 Wild Woods, 70
Spat). Cursor 7 is gated on area flag 70, not on flag 390.

The var15 router: on the world map, var15=N with var108=2 goes directly to
room 2/N, bypassing the 6-item destination menu. [Muse — live BizHawk] Proven
for N=7, 8, 14. The router is a SWITCH that indexes its table at SEL−1, so
var15=2 selects the 7/2 entry. That off-by-one was found live on 2026-11-08;
before that, var15=1 was wrongly assumed to mean 7/1 in some traces.

## Unlocks that are not what they first looked like

- **Sandy Bay (flag 67).** [Static — Ghidra/hamtools] Flag 67 is set by the
  Clubhouse chain (var56==1 plus the chain), not by reuniting Oxnard. The
  AP logic still locks Sandy Bay Access to the Oxnard reunion check, which is
  the story beat, but the in-game flag is not the reunion. The client logs
  the flag 67 transition as an observation only.
- **Fun Land (flag 386).** [Static — Ghidra/hamtools] Set exactly once, in
  Sandy Bay 4/12 at the Pashmina award.
- **Spat Tower (area flag 70).** [Muse — live BizHawk] Entered live
  2026-11-07 with flag 390 = 0: cursor 6, one Left press, var108=7 verified
  in RAM, A-press, scene 7 loaded (7/1 free roam).
- **Flag 390.** [Static — Ghidra/hamtools] No setter in normal vanilla play.
  The only set site is in the debug menu. It does not gate cursor 7, and it
  does not block Spat Tower entry. Earlier notes that said otherwise were
  corrected by the cursor-table trace (`raw/worldmap_cursor_table_2026-11-07.md`).
- **Flag 2.** [Static — Ghidra/hamtools] No writer in the shipped ROM. Do not
  gate anything on it.

## Room graph

Scene banks: 1 Clubhouse, 2 Sunny, 3 Fun Land, 4 Sandy, 5 Boo, 6 Wild Woods,
7 Spat, 9 Boutique, 10 world map/system. [Static — Ghidra/hamtools] Hula
Island is inside scene 4 (Sandy Bay): the pier 4/4 → Hula dock 4/8 by boat.
Spat Tower: Wild Woods 6/6 → scene 7; 7/1 → 7/2 → 7/3, then scene 9
(Boutique). Scene 8 is a stub/alias of scene 0.

Tile encoding, for anyone re-tracing exits: a feet SEL tile has bit 10 set
(SEL = tile & 0x3f); a face SEL tile has bit 15 set (SEL = (tile>>6) & 0xF).
[Static — Ghidra/hamtools] AUTO tiles (0x040n) fire when walked onto. Face
tiles are wall tiles: hold the direction toward the strip. Pins do not fire
feet SELs in 2.2/2.20; walking is required there.

## EU comparison

[EU decomp / hamtaro-native] Switching to the EU ROM would not change
routing. All 168 map descriptors match (0 mismatches), all ten regions, all
seven entrances, all unlock gates, all 86 lessons, all 12 couples, and both
goals are identical, relocated not rewritten. The world-map router is
byte-identical in structure (US `0x080570EF`, EU `0x08032DF3`). The one
difference found is a debug-only menu: bank 4 entry-0 option 6 sets var15=14
+ flag 16 in EU versus var15=1 in US, and it only appears when flag 2 is
set, which only the debug menu does. Full detail in
`raw/hamtaro_native_eu_routing_2026-11-28.md`.

## Raw files

- `raw/sunny_exits_trace_2026-11-12.md` — Sunny Peak exits
- `raw/hula_spat_static_2026-11-05.md` — Hula and Spat structure
- `raw/worldmap_cursor_table_2026-11-07.md` — cursor 7 gate (flag 70, not 390)
- `raw/flag390_how_set_2026-11-07.md` — flag 390 has no setter
- `raw/fragment_router_2026-11-08.md` — SWITCH off-by-one
- `raw/funland_static_2026-11-05.md`, `raw/boo_static_2026-11-05.md`,
  `raw/wild_static_2026-11-05.md` — per-area static structure
- `raw/hamtaro_native_eu_routing_2026-11-28.md` — EU vs US routing
