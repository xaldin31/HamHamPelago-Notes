# Boo Manor 5/7 dresser quiz — static trace (2026-11-11)

**Method:** `g11_lib` linear decode + whole-ROM censuses on the base ROM
(`~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`).
Probes: `boo57_a.py`…`boo57_m.py` (plus `boo57_j/k/l` re-runs). No emulator, no ROM/repo writes.

## VERDICT

- **VAR148=2 recipe:** advance the intro, answer **Yep-P (item 1)** at the Yep/No menu, read **VAR420–VAR425** from RAM (`0x02003B34`–`0x02003B39`) — the drawer whose value is **7** is the tier-6 drawer — pin onto that drawer block, pin OFF, **X-press → [Nok-Nok] → X**; the tier-6 text `0x084920dc` plays, **VAR148=2**, and the prize tail **auto-exits to 5/3**.
- **5/7→5/3 exit recipe:** there is **no walkable exit** — the prize tail after opening **any** drawer auto-exits (`RELOAD 3`); the only other exit is declining the intro twice (No-P, No-P). **Do NOT use the 0401 strip (SEL 1) as an exit — it only shows a hint TEXT / word menu.**

## 0. Corrections to prior knowledge (read first)

1. **SIX drawers, not five.** SEL 2–7 are the drawers (SEL 2 = `0002` block, SEL 3–7 = `0003`–`0007` blocks). The prior trace's "five drawers sel-3..sel-7" missed SEL 2.
2. **Drawer contents are VAR420–VAR425**, not byteVAR164/165/166/167/169. Each drawer handler does `SEL=VAR42x` then jumps to the prize SWITCH.
3. **SEL 1 (0401 strip, 18–22,34–35) is NOT an exit.** Its handler (`0x0809e5ca`) is an input poll: Down → hint TEXT `0x0849205d`, A → 4-item word menu, else loop. No RELOAD, no jump to the exit. A reverse-reference scan finds exactly **three** jumps to the RELOAD-3 exit (`0x0809ecb8`): prize tail `0x0809eab4`, intro No/No `0x0809ebdf`, prize-SWITCH default `0x0809e8ca`. None is reachable from SEL 1.
4. **You open exactly ONE drawer per 5/7 visit.** Every prize (any tier) ends in the prize tail → `RELOAD 3`. There is no "try all six drawers, then leave" — each visit is one drawer, then an auto-exit, then a re-entry (which re-rolls).
5. **Word-ID corrections (from `words.json`):** Yep-P = word **7**, No-P = word **8**, Nok-Nok = word **33**, Go-P = word **16** (not 71), Thump-P = word **71**. The Yep/No menus are `[7,8]` = `[Yep-P, No-P]`; item 1 = Yep-P (proceed), item 2 = No-P (decline).

## 1. Room entry (`0x0809e4a0`)

```
CALL 0x0809ecc2   ; re-roll sub (below)
CALL 0x0809ed3f   ; installer sub (below)
CALL 0x0809eaf5   ; FLAG348 first-entry text sub
JMP  0x0809eb22   ; intro
```

### 1a. Re-roll sub `0x0809ecc2` — drawer contents re-roll on EVERY entry

```
FLAG684=0
SETVAR var420=0, var421=0, var422=0, var423=0, var424=0, var425=0
BR wordvar11>=50 -> 0x0809ed05
  OP50 var97=[1,7), OP50 var98=[1,7), OP50 var99=[1,7)      ; wordvar11 < 50
  JMP 0x0809ed1d
0x0809ed05:
  OP50 var97=[1,4), OP50 var98=[1,4), OP50 var99=[1,4)      ; wordvar11 >= 50
0x0809ed1d:
BR var148==1 -> 0x0809ed31
  NATIVE 0x080290ad ; no Silver Card
  JMP 0x0809ed3e
0x0809ed31:
  OP50 var96=[0,6)  ; Silver Card held: one extra roll, a drawer index 0-5
  NATIVE 0x080290f9 ; Silver-Card mapping native
0x0809ed3e: RET?
```

`OP50` layout (calibrated against the 5/16 piano `OP50 var0=[1,11)` at `0x080a4da1`,
raw `50 00 00 00 01 00 0b 00`): `50 <type=00> <var:u16> <lo:u16> <hi:u16>`,
value drawn from `[lo, hi)`. The three rolls (var97/98/99, 1–6, or 1–3 when
wordvar11 ≥ 50) feed ARM natives `0x080290ad` / `0x080290f9`, which assign the
six drawer values into VAR420–VAR425. The natives are **not statically
decodable** — but the result is readable live in RAM, which is what matters.
Hypothesis (consistent with the extra `VAR96=[0,6)` drawer-index roll and the
separate native): the Silver-Card path places a tier-6 (value 7) drawer;
without the card the drawers roll 1–6 only. **Live VAR420–VAR425 read decides
per visit regardless.** `wordvar11` (u16 var 11) has no script writer found —
engine-maintained; ≥ 50 makes the rolls 1–3 (lower tiers).

### 1b. Installer sub `0x0809ed3f`

OP35s install the drawer tiles + the 0401 strip; `RECORDS` has `recl_src=0`
(**no NPC records — every trigger in 5/7 is a tile**); `SETVAR var40=7`
(room stamp); `FLAG3=0`; RET. The live map (`/tmp/live_map_57_2026-11-10.txt`)
is the post-installer map.

### 1c. FLAG348 text sub `0x0809eaf5`

`BRFLAG flag348 sense=1 → skip; CALL 0x084b4571; TEXT 0x08491d48; FLAG348=1; RET.`
Census: `0x0809eb17` is the **only** FLAG348 writer ROM-wide. The intro text
shows exactly once per save (first 5/7 entry). Live pc is currently parked at
this text (`0x0809eb12` = `0x08491D48 + 1`).

## 2. Intro (`0x0809eb22`, verified fresh)

```
TEXT 0x08491d5f, TEXT 0x08491dcf, TEXT 0x08491dfb
MENU count=2 items=[7,8] @0x0809eb76        ; [Yep-P, No-P]
SWITCH n=2 -> [0x0809ebe4 (Yep), 0x0809eb8a (No)]
0x0809eb8a (No): TEXT 0x08491f46
  MENU count=2 items=[7,8] @0x0809eba3      ; second Yep/No
  SWITCH n=2 -> [0x0809ebb7 (Yep), 0x0809ebcc (No)]
  0x0809ebb7 (Yep): TEXT 0x08491fa7, JMP 0x0809eb67 (back to menu#1's TEXT 0x08491dfb)
  0x0809ebcc (No):  TEXT 0x08492004, JMP 0x0809ecb8 -> CALL 0x084aa360 -> RELOAD 3  ; EXIT to 5/3
0x0809ebe4 (Yep): TEXT 0x08491e40
  BR var148==1 -> 0x0809ec1c (TEXT 0x08491e46, Silver-Card-holder line)
  BRFLAG flag684 sense=0 -> 0x0809ec11 (TEXT 0x08491ea8) else TEXT 0x08491e7d
  JMP 0x0809ec22: TEXT 0x08491ed4, TEXT 0x08491f26, JMP loop 0x0809e4b4
```

Notes: FLAG684 is cleared by the entry re-roll sub before the intro, so the
intro always takes the `TEXT 0x08491ea8` branch in practice (the `0x08491e7d`
branch is dead in the linear entry flow). With VAR148==1 (this lineage) the
Silver-Card line `0x08491e46` plays. Declining twice is the only
no-drawer exit.

## 3. Main loop (`0x0809e4b4`) and the SEL table

```
OP05, PLAYERLOOP, OP41 selector->VAR96
BR var96==0 -> main SWITCH 0x0809e4e3
else subtype SWITCH n=5 @0x0809e4cd:
  [0x0809e4b4 loop, 0x0809e569 award CALL 0x080d0fb0 + SETVAR var41=2,
   0x0809e556 lesson CALL 0x080d01c4 + SETVAR var41=1,
   0x0809e514 VAR96 dispatch, 0x0809e50a CALL 0x0804d624]
```

Main SWITCH `0x0809e4e3`, n=8, targets
`[0x0809e5ca, 0x0809e627, 0x0809e67c, 0x0809e6d1, 0x0809e726, 0x0809e77b, 0x0809e7d0, 0x0809e5a3]`
= SEL 1–8:

| SEL | Handler | Effect |
|-----|---------|--------|
| 1 | `0x0809e5ca` | Input poll (NATIVE `0x080498f5`, a ROM-wide generic poll): Down → TEXT `0x0849205d` + loop; A → 4-item word menu `[1,2,3,4]` @`0x0809e582`; else loop. **No exit.** Tile: 0401 strip (18–22,34–35). |
| 2 | `0x0809e627` → drawer `0x0809e642` | `SEL=VAR420`, VAR96=0, knock pos var34=0/var35=88. Tile: 0002 block (2–6,12–14). |
| 3 | `0x0809e67c` → drawer `0x0809e697` | `SEL=VAR421`, VAR96=1, knock (72,88). Tile: 0003 block (11–15,12–14). |
| 4 | `0x0809e6d1` → drawer `0x0809e6ec` | `SEL=VAR422`, VAR96=2, knock (144,88). Tile: 0004 block (20–24,12–14). |
| 5 | `0x0809e726` → drawer `0x0809e741` | `SEL=VAR423`, VAR96=3, knock (88,216). Tile: 0005 block (13–17,28–30). |
| 6 | `0x0809e77b` → drawer `0x0809e796` | `SEL=VAR424`, VAR96=4, knock (160,216). Tile: 0006 block (22–26,28–30). |
| 7 | `0x0809e7d0` → drawer `0x0809e7eb` | `SEL=VAR425`, VAR96=5, knock (232,216). Tile: 0007 block (31–35,28–30). |
| 8 | `0x0809e5a3` | 4-item word menu `[1,2,3,4]` (same as SEL 1's). |

Drawer handler (each): `NATIVE 0x08029149`, OP06s, `SETVAR var34/var35`
(knock pos), `BRFLAG flag185 sense=1 → skip CALL 0x0809ec8c` (that sub is just
knock-animation ops + RET, skipped while the Silver Card is held — FLAG185=1
live), `MENU count=1 items=[33]` (Nok-Nok), `OP05`, `JMP loop`; on pick:
`OP41`, `SEL=VAR42x`, `SWITCH n=1 → 0x0809e82c` (prize SWITCH). Pressing B in
the `[33]` menu returns to the loop with VAR96 unchanged and no prize.
The 4-item menu item handlers (`0x0809eab9/0x0809eac3/0x0809eacd/0x0809eae1`)
are plain word-use CALLs + JMP loop — no exit.

VAR96 dispatch (subtype target 3, `0x0809e514`): `CALL 0x08099f35`,
`SEL=VAR96`, `SWITCH n=4` → VAR96=1 → `CALL 0x084a9fcc + LOAD scene 5`;
VAR96=2 → `CALL 0x0804e2fc`; VAR96=3 → loop; VAR96=4 → `CALL 0x084a9fcc +
LOAD scene 10` (world map). Reached only via the subtype switch (subtype 3);
nothing in 5/7's own code sets the subtype to 3 during the quiz flow, and
`LOAD 5` would need VAR15=3 (nothing in 5/7 sets it) to reach 5/3 — **not the
live exit path**.

## 4. Prize SWITCH (`0x0809e82c`, n=7) and the tier system

Selector `SEL = VAR42x` (the drawer content); the engine indexes
`table[SEL-1]`, so drawer values are 1–7. Targets
`[0x0809e8cf, 0x0809e8ef, 0x0809e90f, 0x0809e92f, 0x0809e974, 0x0809e9b9, 0x0809e9fe]`:

| SEL (= drawer value) | Tier | Handler | Prize |
|---|---|---|---|
| 1 | 0 | `0x0809e8cf` | `SETWORDVAR var6=3` + `CALL 0x084aafab` = **3 seeds** |
| 2 | 1 | `0x0809e8ef` | **5 seeds** |
| 3 | 2 | `0x0809e90f` | **10 seeds** |
| 4 | 3 | `0x0809e92f` | `var6=1` + `CALL 0x084aaf77` + `CALL 0x084b1c43` + TEXT `0x0846c5b4` = **1 rock** (type 18) |
| 5 | 4 | `0x0809e974` | 1 rock (type 27) |
| 6 | 5 | `0x0809e9b9` | 1 rock (type 28) |
| 7 | **6** | `0x0809e9fe` | **VAR148=2** (see below) |

Tier-6 handler `0x0809e9fe`: `NATIVE 0x08029589`; `BR var96>=3 →
0x0809ea4c` (`CALL 0x084b5da9`) else `CALL 0x084b5db3` — the two CALLs are
top-row vs bottom-row drawer-open animations (var96 = drawer index 0–2 top,
3–5 bottom); both converge at `0x0809ea51`: `TEXT 0x084920dc` →
`0x0809ea66 SETVAR var148=2` → prize tail.

**Prize tail `0x0809ea6d` (all tiers):** `OP05`, `CALL 0x084ac58d`,
`CALL 0x084b57af`, `TEXT 0x084920f2`, `TEXT 0x0849213c`,
`JMP 0x0809ecb8 → CALL 0x084aa360 → RELOAD 3` (5/3). Unconditional.
Prize-SWITCH default (SEL out of range, `0x0809e84f`–`0x0809e8ca`):
`TEXT 0x08492167 → JMP 0x0809ecb8 → RELOAD 3`.

**VAR148 census — exactly 3 writers ROM-wide:** `0x080b04d9` (=1, Silver
Card claim in 5/33), `0x0809ea66` (=2, 5/7 tier 6), `0x0809c156` (=3, 5/3
award tail). Confirmed.

## 5. Exits from 5/7 — complete list

Reverse-reference scan for `0x0809ecb8`/`0x0809ecc0` (the RELOAD-3 exit)
inside `0x0809e400`–`0x0809f000` finds exactly three JMPs:

1. `0x0809eab4` — prize tail (after **any** drawer prize) → RELOAD 3.
2. `0x0809ebdf` — intro Yep/No#2 "No" (declined twice) → RELOAD 3.
3. `0x0809e8ca` — prize-SWITCH default (SEL out of range) → RELOAD 3.

**There is no other RELOAD/LOAD in 5/7's own code** (census `0x0809e400`–
`0x0809f000`: sole RELOAD is `0x0809ecc0`; LOADs are scene 5 @`0x0809e538`
and scene 10 @`0x0809e554`, both inside the unreachable-in-practice VAR96
dispatch). The 0401 strip (SEL 1) is an interaction poll, not an exit.

## 6. 5/3 entry / award leg (verified fresh)

Entry `0x0809bb50`: `CALL 0x0809c3bd` (clears `FLAG676=0` @`0x0809c3c1`),
`CALL 0x0809c3ca` (setup), `BRFLAG flag676 sense=1 → 0x0809bde1` (cutscene),
else main loop (`SWITCH n=8` @`0x0809bb93`).

Setup `0x0809c3ca`: `BR var40==7 → 0x0809c49f FLAG676=1`; then
`CALL 0x0809c6c1`, `RECORDS`, `CALL 0x0809c4eb`, `SETVAR var40=3`,
`FLAG3=0`, RET. FLAG676 census: the 5/3-relevant writers are `0x0809c3c1`
(=0, entry clear) and `0x0809c49f` (=1, VAR40==7). FLAG676 is recomputed on
every 5/3 entry — no stale state; arriving from 5/7 (VAR40==7) is what arms
the cutscene. A VAR15=3 holder arrives with VAR40==0 → FLAG676 stays 0 →
no award (do not use it for the award leg).

Cutscene `0x0809bde1`: `BR var148==2 → 0x0809be97` (award path);
`BR var148>=3 → 0x0809be43` (repeat TEXT `0x084915bb`); var148 0/1 → same
repeat text. Award path head `0x0809be97` (`CALL 0x084b5da9`, TEXT
`0x08491600`, `SETWORDVAR var43=8`, …, TEXT `0x0849162d`); award tail
(prior trace, consistent with census: var148=3 @`0x0809c156`, var159=4
@`0x0809c15a`, FLAG677=1 @`0x0809c15e`, Dingding `SETVAR var118=32`
@`0x0809c0a1`): **VAR79=15, VAR148=3, VAR159=4, FLAG677=1**; AP should
confirm "Go-P Hamster and Closet Girl Reunited" (AP couple id 11).

**Same-visit question: NO same-visit constraint.** VAR148 is not reset by
5/7 entry (only FLAG684 + VAR420–425 are) nor by 5/3 entry. The award fires
on ANY 5/3 entry with VAR148==2 AND VAR40==7. The tier-6 prize tail
auto-exits to 5/3 with VAR40==7 stamped (5/7 installer sets VAR40=7), so the
award fires on that immediate entry.

## 7. Exact live recipe (current state: 5/7, pc parked at FLAG348 text, VAR148=1, FLAG185=1)

1. Advance the FLAG348 intro text with short X taps until Yep/No menu#1
   `[Yep-P, No-P]` opens. (FLAG348=0 live — first entry.)
2. Pick **item 1 (Yep-P)** — cursor starts at item 1; X. (Item 2 No-P →
   menu#2; item 2 again → exit to 5/3 without playing.)
3. Advance the intro TEXTs (`0x08491e40`, `0x08491e46` Silver-Card line,
   `0x08491ea8`, `0x08491ed4`, `0x08491f26`) until free roam (pc at the
   main-loop head `0x0809e4b4`).
4. **Read VAR420–VAR425** (byte vars, RAM `0x02003990+420`…`+425` =
   `0x02003B34`–`0x02003B39`). The drawer whose value is **7** is the
   tier-6 drawer. If none is 7, there is no tier-6 drawer this visit —
   go to step 7.
5. Pin onto that drawer's block (pin OFF after), then **X-press** →
   1-item menu `[33]` (Nok-Nok) → **X** (only item). Pin cells (any cell
   in the block works):

   | Drawer | SEL | Content var | Pin cell |
   |---|---|---|---|
   | top-left | 2 | VAR420 | (4,13) |
   | top-mid | 3 | VAR421 | (13,13) |
   | top-right | 4 | VAR422 | (22,13) |
   | bottom-left | 5 | VAR423 | (15,29) |
   | bottom-mid | 6 | VAR424 | (24,29) |
   | bottom-right | 7 | VAR425 | (33,29) |

   (Pin-OFF leaves dir=north; the drawers are feet-tile ACTION tiles, so
   the X-press — not a direction hold — is the trigger. Do NOT press A/X
   on a 0401 tile expecting an exit; do NOT hold a direction on a drawer
   tile.)
6. Watch for the tier-6 TEXT `0x084920dc` and verify **VAR148=2**. The
   prize tail then **auto-exits to 5/3** — no separate exit step. On 5/3
   entry verify **VAR40==7 → FLAG676=1** before the cutscene, then the
   award plays automatically. **Save a checkpoint the moment the award
   tail lands** (VAR148=3, VAR159=4, FLAG677=1, VAR79=15).
7. **If no drawer is 7:** open ANY drawer (Nok-Nok → seeds or a rock) —
   the prize tail auto-exits to 5/3. Advance the 5/3 repeat text
   (VAR148==1, no award), then re-enter 5/7 via the proven walked chain
   **5/3→5/4** (pin (28,15) + Right hold → SEL 3 → RELOAD 4) **→5/11**
   (SEL 5, pin (9,11) facing north) **→5/10** (SEL 1, pin (1,15) +
   pin OFF, AUTO) **→5/14** (SEL 6, pin (8,11) facing north; FLAG687=1
   already set) **→5/7** (SEL 7, pin (4,12) + Up hold; FLAG679=1
   already set). Each re-entry re-rolls VAR420–VAR425; repeat from step 1
   (the FLAG348 text and the intro play every entry — FLAG348 only gates
   the first-entry text, the Yep/No intro itself repeats). Do NOT use a
   VAR15 holder for the award leg; a VAR15 route to 5/7 for a *re-roll*
   visit is unverified — use the walked chain.

## 8. Open / undecoded (not needed for the live recipe)

- The native mapping (`0x080290ad` / `0x080290f9`, ARM) from the OP50 rolls
  (var97/98/99) to VAR420–VAR425 — live RAM read bypasses it. Whether the
  Silver-Card path *guarantees* a 7 is a hypothesis, not a proof.
- `wordvar11` (u16 var 11): no script writer found; engine-maintained.
  ≥ 50 → rolls are 1–3 instead of 1–6.
- Rock types for tiers 3/4/5 (18/27/28) per the prior trace; the type source
  in the prize handlers was not re-decoded (irrelevant — rocks are not
  progression).
- TEXT contents (`0x0849205d` hint, `0x084920dc` tier-6, `0x084920f2` /
  `0x0849213c` prize tail, `0x08492167` default) are pointers only; wording
  is live-only.
- FLAG684's role in the intro is vestigial in 5/7 (cleared on entry, so the
  `TEXT 0x08491ea8` branch always runs); it is a shared scratch flag with
  28 writers ROM-wide.
