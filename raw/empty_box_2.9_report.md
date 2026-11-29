# Empty brother-portrait box in 2.9 (VAR110=3) — static trace

Read-only hamtools walk of the base ROM. No emulator, no savestates, no repo edits.
Scripts: `~/workspace/hamtaro/eb_a.py` … `eb_n.py` (14 scripts).
Walk: 98,214 commands, 0 problems.

## 0. Headline: ex29's sel-7 conclusion is WRONG — correct it in MEMORY.md

ex29 (and q210's summary) read the sel-7 handler `0x08060538` as
"SEL=VAR110, SWITCH n=3 → [var110=0,1,2 texts]; fall-through (var110>=3) → RELOAD 8".
That reading assumes the `0x1d` SWITCH is 0-based (SEL=k → target[k]).
It is not. The kb (`kb/event_scripts.md`, "Script quirks") states:
**"selector k reads entry k, even past N, and selector 0 falls through after N entries"**
— i.e. the switch is **1-based**: SEL=1 → 1st target, SEL=2 → 2nd, SEL=3 → 3rd,
SEL=0 → fall-through (the code after the table).

Corroboration inside the walk:
- The 2.0 hub-menu switch (`0x080570d1`, n=6) jumps into a run of RELOAD commands at
  `0x0805714c/52/5a/5e/62/66` = RELOAD 1/4/8/10/12/14. "Choice 4 → RELOAD 10"
  (q210) is target[3], i.e. SEL=4 → 4th entry. 1-based.
- The destination-menu switch (`0x080571a0`, n=9) targets set VAR96:
  target[0..5]=VAR96=1 (+VAR15), target[6]=VAR96=2, target[7]=VAR96=3,
  target[8]=VAR96=4, fall-through VAR96=0. The world-map item must land on
  target[7] or target[8]; the menu's item table (`0x08057078` =
  [138,139,140,141,142,143,95,96,103]) puts the world-map item at 8th/9th
  position, consistent with a 1-based SEL.
- A 0-based reading of sel-7 would make VAR110=3 read entry 3 = the u32 at
  `0x08060549` = `0x4aba081e` (the bytes of the `CALL 0x0804e00e` instruction) —
  an invalid jump target. The game is beatable and the brother-talk at
  VAR110=3 is on the intended route, so a crash-on-X at VAR110=3 cannot be the
  design. 1-based is the only self-consistent reading.

**Corrected sel-7 handler (`0x08060538`, SEL=VAR110, SWITCH n=3, targets
`[0x08060568, 0x0806059c, 0x080605d0]`):**
- VAR110=1 → `0x08060568`: text `0x08474410` "[callback 21]Um, Arnie? / Are we
  gonna / go home?…" → loop (`0x0805f73a`).
- VAR110=2 → `0x0806059c`: text `0x0847443c` "[callback 24]Waaaaaa! [wait]Where
  are / you takin' me?…" → loop.
- VAR110=3 → `0x080605d0`: text `0x0847448d` "[callback 21]Where are you going?
  [wait-line]Not that way![end]" → loop. **No reload.**
- VAR110=0 → fall-through `0x08060549`: CALL `0x0804e00e` (sets VAR96=3),
  FLAG[690]=0, **RELOAD 8 (2.8) at `0x08060566`**. This is the ONLY reload in
  the handler, and it is the VAR110=0 path, not VAR110=3.

**Consequence: X'ing the brother in 2.9 at VAR110=3 does NOT go to 2.8.**
It shows "Where are you going? Not that way!" and stays in 2.9. The
"sel-7 → 2.8 requires var110=3" route in ex29/MEMORY.md is invalid.
(The VAR110=0 fall-through is unreachable in practice: with VAR110=0 the
brother is not following/in 2.9, so there is no brother to X.)

## 1. Which routine opens the empty brother-portrait box?

**Negative result (traced): no walked 2.9 script routine produces an empty
brother-portrait dialogue box.** I enumerated every `0x1a`/`0x1b` (show-text)
command in 2.9-rooted code (eb_b.py) — all 60+ have non-empty text streams.
There is no empty (zero-length / `[end]`-only) text in 2.9-rooted code, no
indirect (pointer-register) text command in 2.9-rooted code, and only two
empty-ish texts in the whole ROM, both in other scenes (4.3 at `0x08089fff`,
6.18 at `0x080c50e1`, both `0x1b` to a bare `[end]` stream — not reachable
from 2.9).

Eliminated candidates, with the traced reason each cannot fire here
(state: VAR110=3, VAR416=2, VAR40=12, FLAG251=1, FLAG234=0, FLAG240=0):

| candidate | address | why it cannot be the box |
|---|---|---|
| Guidance dialogue | `0x08060b0e` (called from entry `0x08061292`) | Guarded: `VAR[110]<3 → return` (`0x08060b0e`), `FLAG[251]==1 → return` (`0x08060b18`). FLAG251=1 in this lineage, so it returns immediately. Texts are non-empty anyway (`0x084744b2` "Wait!…", `0x08474568` "…I think…"). |
| Yippee / door routine | `0x08060c50` (called from sel-6 `0x080604e8`) | Guarded: `FLAG[127]==1 → return`, `VAR[416]<7 → return` (`0x08060c58`), `FLAG[252]==1 → return`. VAR416=2, so it returns. Its texts are non-empty (`0x08474c91` door, `0x08474c1f` Yippee). |
| sel-7 X-talk | `0x08060538` | At VAR110=3 it shows the real text `0x0847448d` "Where are you going? Not that way!" (see §0). It is a `0x1a` (show-text-and-wait, slot 0), dismissible with A. It also requires X; the box opens on movement without X (t193, t196). |
| "Return to sign" comments | `0x08060b8f` ("Oh, no… We're right back…", texts `0x08474573`/`0x084745a1`/`0x08474612`) and `0x08060afa` ("Huh? We're back at the place with the sign again…", `0x08474681`) | Both are called ONLY from the FLAG689 tail `0x080604fc` (`0x0806052d` → `0x08060b8f`; `0x08060522` → `0x08060afa`). FLAG689 is **never set to 1 in scene 2** by any walked `0x46`: the only `0x46` FLAG689=1 writes in the ROM are in scenes 3.18 (`0x08082e4f`), 5.15 (`0x080a3dba`), 6.10 (`0x080bc395`); in 2.9 the only FLAG689 write is the tail's own clear (`0x08060504`, val 0). So the tail cannot run in 2.9 via walked code. (A native writer for FLAG689 is not in `kb/event_natives.csv` — the natives `0x08049991`/`0x080172e9` called in every 2.9 entry/handler are not in the CSV.) |
| sel-3/4/5/6 patch handlers | `0x080602d7`/`0x08060379`/`0x080603ec`/`0x0806046e` | In this state they converge to the wait loop with no text: sel-3's four checks (VAR416==1 / FLAG251 / FLAG240 / VAR110>=1) all route to `0x0806033f` (FLAG689 check → loop); sel-4/5/6 call map/entity helpers (`0x08061305`, `0x0806089f`, `0x080602cb` wait-for-VAR42==0, `0x08060faf`, `0x08060441`) then the FLAG689 check → loop. No `0x1a`/`0x1b` in any of them in this state. |
| sel-14 shop | `0x0805f93a` | Real texts (shopkeeper greeting `0x084746d9` "Hey, there!…"), shopkeeper portrait, not the brother's; and its trigger record is unresolved. |
| sel-1/2/10/11/13 menus, sel-12, sel-15 | dispatch `0x0805f771` | Menus (`0x24`) or loop; no brother-portrait dialogue box. Menus are dismissible with B. |
| 2.9 record list (auto-trigger) | installed by `0x08060faf` → `0x20` list `0x08061580` | The installed list is only two real records, both **ent=27, sel=2** (at `0x08061544`: shape=1 rect, beh=2 physical-collision; at `0x08061554`: beh=0), then sentinel ent=255 at `0x08061564`. Neither has beh bit 0 (automatic trigger), so they only fire on X, and sel=2 is the generic 4-item menu. The brother (party ent 12) is NOT in the list. No record can auto-open a box on movement. |

The 2.9 entry chain itself (`0x0805f730` → `0x08061020` → `0x08061035` →
map-select `0x080611a1` → VAR40==12 branch `0x08061262`: VAR416=2, FLAG252=0,
CALL `0x08060faf` [record install], CALL `0x08060441`, CALL guidance
`0x08060b0e` [guarded, returns], VAR40=9) shows no box on entry.

**So the box is not a walked 2.9 script text.** The remaining possibilities
are (a) a **native-drawn box** (the follower/escort update code, or the
`0x21` player-update path in the wait loop, drawing a dialogue window
without a script `0x1a`), or (b) a routine the walker does not reach
(called via a native callback/table rather than a script CALL/jump/switch).
Static walking alone cannot identify it — see §5 for the live diagnostic
that would.

## 2. Why is the text EMPTY?

No traced text-ID computation in 2.9 yields an empty text, because every
`0x1a`/`0x1b` in 2.9-rooted code points at a non-empty ROM text stream
(full list in eb_b.py output). Specifically ruled out:
- **Not the Yippee text gated by VAR416>=7 resolving to null.** The Yippee
  path (`0x08060c93`) is never entered at VAR416=2 (guard `0x08060c58`
  returns first); its text `0x08474c1f` is non-empty.
- **Not a var110=3 switch case with no text.** The var110=3 case of sel-7
  HAS a text (`0x0847448d`, "Not that way!"). The fall-through (no text) is
  the VAR110=0 case, not VAR110=3 (§0).
- **Not a variable text ID that is 0/out of range.** No indirect text
  command exists in 2.9-rooted code (walker `indirect` list is empty for
  2.9); all text pointers are immediate ROM addresses.
- **Not the guidance text.** Guidance is guarded off (FLAG251=1) and its
  texts are non-empty.

The most likely static explanation for "portrait present, text absent" is
that the box is drawn by a path that loads the brother's portrait/window
(the shared dialogue-setup helper `0x084b6803` → `0x084b80c0`, called before
every brother text in sel-7/guidance/`0x08060b8f`) but never issues a text
command — i.e. the script/native stalls between the portrait/window setup
and the `0x1a`, or the box is a native UI element rather than a script
dialogue. This is **inferred, not traced**: the walker cannot see native
control flow.

Note on the "undismissible" symptom: a normal `0x1a` (show-text-and-wait)
waits for A. If A does nothing, the game is not sitting in a `0x1a` wait —
it is stuck before the text is issued (e.g. in a wait loop such as
`0x080602cb`, "wait until VAR42==0", or in the `0x08060f75` movement-wait
loop "VAR96<2 / VAR98<2 → loop", or in a native wait), with the window
already drawn. That matches "box open, no text, A/B/Start/L/R do nothing".

## 3. What dismisses it, and what follows?

**Traced: nothing in the walked 2.9 script dismisses an empty box, because
no walked routine opens one.** For the real dialogues that look similar:
- sel-7 "Not that way!" (`0x0847448d`) is a `0x1a`: A advances/dismisses it,
  then the handler returns to the wait loop (`0x0805f73a`). It does NOT lead
  to RELOAD 8 / 2.8.
- Guidance texts are `0x1a`: A advances them; after the routine the game
  returns to the wait loop (no reload).
- The FLAG689 comment routine `0x08060b8f` is A-advanced text, then returns
  to the loop (no reload).

**If the intended flow cannot complete in this state: the sel-7 → 2.8 flow
cannot complete at VAR110=3 at all** (§0). The state that would be needed
for the sel-7 reload is VAR110=0 (fall-through), which contradicts the
escort (the brother would not be following). There is no traced state in
which X'ing the brother at VAR110=3 leads to 2.8.

## 4. Live sequence from this 2.9 entry state to 2.8 WITHOUT the box

**There is no traced sequence from this state (2.9, VAR110=3, VAR416=2) to
2.8 via sel-7.** The premise of the planned route was the ex29 misreading
(§0). What is traced:
- **Back out to 2.12:** sel-9's record exists in the var416=2 map; sel-9
  handler `0x0806065b` → RELOAD 12 (`0x080606c2`) → 2.12. (This is the
  reverse of the entry route; it does not need the brother.)
- **From 2.12, bypass 2.9 entirely:** the 2.0 hub-menu bypass (q210) —
  world map → Sunny → 2.0 entry shows the 6-item menu (VAR15==0 and
  FLAG2==1) and choice 4 reloads directly to 2.10 (`0x0805715e`), skipping
  2.9 and the sel-7 problem. That is the traced path to the Arnie reunion.
- **Avoiding the box:** since no walked routine opens it, I cannot give a
  tile/facing to avoid. The box correlates with north/east movement and
  with elapsed time after entry, and not with the one south walk — but the
  south walk was a single observation, and the trigger is not identified
  statically. Do not keep X'ing the brother or walking north/east in 2.9
  expecting the sel-7 reload; that route does not exist at VAR110=3.

If 2.8 specifically is required (rather than the 2.10 reunion), the state
change needed is unresolved statically: the only traced sel-7 reload is at
VAR110=0, and no traced route sets VAR110=0 while keeping the escort.
Treat "2.9 → 2.8 at VAR110=3" as **not a route** until live evidence shows
otherwise.

## 5. What would settle the box (live diagnostic, for the parent agent)

Static walking has hit its limit here. The discriminating live test is to
capture **which script address is executing when the box is open**:
- In the Lua console, log the script interpreter state when the box appears
  (current event PC / opcode at `0x03000010`–`0x0300001c`, and the operand
  cursor `0x03002c50`), plus whether a `0x1a` is pending. If the PC is
  inside `0x080605d0` (sel-7 "Not that way!") the box is that dialogue
  with its text not drawing; if it is in `0x080602cb`/`0x08060f75` (wait
  loops) or in a native, the box is orphaned by a stall.
- Simultaneously log VAR110/VAR416/FLAG251/FLAG689 and the tile selector
  output, to pin whether a sel-3/4/5/6 fired on the north/east walk.
- A selective Ghidra read of the follower-update / `0x21` player-update
  path (natives `0x08049991`, `0x080172e9`, `0x08017465`) would settle
  whether a native can open a dialogue box or set FLAG689.

## Appendix — addresses established in this trace

- 2.9 entry `0x0805f730`; wait loop `0x0805f73a`; dispatch SWITCH n=15
  `0x0805f771` (targets in eb output; sel-7 = target[6] `0x08060538`).
- sel-7 handler `0x08060538`: SEL=VAR110 (`0x29`), SWITCH n=3
  `0x0806053b` targets `[0x08060568, 0x0806059c, 0x080605d0]`;
  fall-through `0x08060549` → RELOAD 8 `0x08060566`.
- sel-7 texts: `0x08474410` (VAR110=1), `0x0847443c` (VAR110=2),
  `0x0847448d` (VAR110=3, "Not that way!"). All `0x1a` slot 0.
- Guidance `0x08060b0e` (guards `0x08060b0e`/`0x08060b18`); Yippee/door
  `0x08060c50` (guards `0x08060c50`/`0x08060c58`/`0x08060c62`).
- FLAG689 tail `0x080604fc` (FLAG240 check `0x080604fc`, clear `0x08060504`,
  VAR110==0 → CALL `0x08060afa` at `0x08060522`, VAR110==3 → CALL
  `0x08060b8f` at `0x0806052d`); called from sel-3/4/5/6 when FLAG689==1
  (`0x0806033f`, `0x080603de`, `0x0806042b`, `0x080604ed`).
- FLAG689=1 writes (whole ROM): `0x08082e4f` (3.18), `0x080a3dba` (5.15),
  `0x080bc395` (6.10). None in scene 2.
- Record install `0x08060faf` → `0x20` list `0x08061580`; records
  `0x08061544` (ent 27, sel 2, beh 2 collision) and `0x08061554`
  (ent 27, sel 2, beh 0); sentinel ent 255 at `0x08061564`.
- Dialogue-setup helper `0x084b6803` → `0x084b80c0` (called before every
  brother text in sel-7, guidance, `0x08060b8f`).
- Destination-menu item table `0x08057078` = [138,139,140,141,142,143,
  95,96,103]; menu switch `0x080571a0` targets set VAR96 (see §0);
  subtype switch 2.12 `0x0806371c` targets
  `[LOAD 2, loop, loop, LOAD 10]`; 2.9 subtype `0x0805f7c1` same shape.
- 2.0 hub-menu switch `0x080570d1` targets jump into the RELOAD run at
  `0x0805714c` (RELOAD 1/4/8/10/12/14).
- Candidate 2.9 attribute-map blobs (unconfirmed which is map 0x1a/0x1f):
  `0x082a1750` (3552 B, 48-wide; 0404 patch rows 0–3 cols 7–21, 0403 cols
  40–42 rows 6–13, 0005 row 18 cols 16–22, 0006 rows 8–9 cols 24–28;
  walkable at (14,11); f000 at row 18 cols 5/24/35) and `0x082af31c`
  (2208 B; 0880 col 46 rows 11–18, f040 ledge row 12). The map-ID→blob
  table (`0x14` handler `0x08001f54`) was not decoded in this pass.
