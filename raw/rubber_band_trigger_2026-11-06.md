# Rubber Band (FLAG195) trigger — Ham-Swap shop, Wild Woods 6/2

**Date:** 2026-11-06 · **Method:** static only (hamtools walker + selective Ghidra make-func/decompile of `Event_CmdSwitch` `0x080029fc` and op 0x41 handler `0x08003978`; no full auto-analysis). No ROM, repo, or live emulator state modified. No emulator touched.

## TL;DR — the answer

**The Rubber Band is a PURCHASE, not a trade and not a menu-only grant. It costs 5 sunflower seeds (4 after you say No once).** The trigger is answering **Yep-P** in the shop menu, and the only condition is having enough seeds.

- **Cost:** 5 sunflower seeds on the first offer; **4 seeds** if you first answer No (the shopkeeper "slashes the price by one").
- **Condition:** seed total (`wordvar9`, RAM `0x0201d0c2`, `gSunflowerSeeds`) ≥ price. Below the price you get the "You don't have enough sunflower seeds!" text and no grant.
- **Trigger:** Yep-P (word 7) in either the **6-item shop menu** `[Hamha, Hif-hif, Tack-Q, Digdig, Yep-P, No-P]` or the **2-item Yep/No menu** that follows the first shopkeeper conversation.
- **No item trade, no word requirement, no acorns.** No other flag/VAR gates the grant itself.

## 1. The FLAG195=1 site and its exact gate (confirmed by byte read)

`FLAG195=1` at `0x080b2ec7` (op 0x46, flag `0xc3` = 195, value 1). The region entry is `0x080b2e90`:

```
0x080b2e90  33 01 c4 02 ac 2e 0b 08   BRFLAG flag708 == 1 -> 0x080b2eac
0x080b2e98  2e 06 00 05 00           SETWORDVAR var6 = 5            (price = 5)
0x080b2e9d  32 01 09 00 05 00 0a 30 0b 08   BR wordvar9 < 5 -> 0x080b300a (skip)
0x080b2ea7  0c bf 2e 0b 08           JMP 0x080b2ebf
0x080b2eac  2e 06 00 04 00           SETWORDVAR var6 = 4            (price = 4, slashed)
0x080b2eb1  46 c4 02 00              SETFLAG flag708 = 0
0x080b2eb5  32 01 09 00 04 00 0a 30 0b 08   BR wordvar9 < 4 -> 0x080b300a (skip)
0x080b2ebf  2d c7 00 01              SETVAR var199 = 1
0x080b2ec3  2d ae 01 00              SETVAR var174 = 1
0x080b2ec7  46 c3 00 01              SETFLAG flag195 = 1   <- RUBBER BAND
0x080b2ecb  1e ...                   CALL 0x080b33c4 (grant text)
```

- **Flag708 CLEAR path:** price 5; grant iff `wordvar9 ≥ 5`, else jump to `0x080b300a` (skip).
- **Flag708 SET path:** price 4; grant iff `wordvar9 ≥ 4`, else jump to `0x080b300a` (skip).
- **Skip target `0x080b300a`:** `SETFLAG flag708=0`, `SETVAR var430=1`, `CALL 0x080b340f` — the "not enough seeds" text (see §4).
- **Wordvar9 = the Sunflower Seed total.** Confirmed by `kb/ram.md` (`0x0201d0c2` u16 `gSunflowerSeeds`, word var 9) and `kb/gameplay.md` (gain helper `0x0804adc8`, cap 999, starter award 10). It is never set by op 0x2e in any walked script — the seed total is maintained by native code. **Wordvar6 is the price** (set to 5 or 4 immediately before the check); it is otherwise the AddRocks count var, but here it is a price register.
- **FLAG195 is the Rubber Band ownership flag** (item 37; flag `0x009e + 37 = 0x00c3` = 195, per the `Menu_BuildOwnedItemList` table at `0x084a7bd0`).

## 2. The two paths into the FLAG195 region (confirmed)

Both converge on `0x080b2e90`. Only two referrers in the whole ROM.

### Path A — Yep-P in the 6-item shop menu (repeat visits)

- **6-item menu, site 1:** `0x080b3058` — `MENU count=6 items@0x080b30af [1,2,3,4,7,8] pred 0x084aab54`. Items are Ham-Chat **words**: 1 Hamha, 2 Hif-hif, 3 Tack-Q, 4 Digdig, 7 Yep-P, 8 No-P.
- **6-item menu, site 2:** `0x080b3086` — identical menu (same items ptr, same pred).
- **Menu 1 SWITCH** at `0x080b3062` (n=6): targets `[0x080b3138, 0x080b31d3, 0x080b3204, 0x080b32c8, 0x080b3317, 0x080b3327]`. **Item 5 (Yep-P) → target[4] = `0x080b3317`.**
- **Menu 2 SWITCH** at `0x080b3090` (n=6): targets `[0x080b3146, 0x080b31e1, 0x080b323f, 0x080b32d6, 0x080b3317, 0x080b333c]`. **Item 5 (Yep-P) → target[4] = `0x080b3317` (shared handler).**
- **Yep-P handler `0x080b3317`:** `CALL 0x084aeb8e`, `CALL 0x084ac58d`, op 0x05, `JMP 0x080b2e90` (JMP op at `0x080b3322`, bytes `0c 90 2e 0b 08`).
- **No-P** in either menu (item 6 → target[5]) does **not** set FLAG708 and does **not** reach the grant; it returns to the main loop (menu 1 No-P → `0x080b3327`; menu 2 No-P → `0x080b333c`).

### Path B — Yep-P in the 2-item Yep/No menu (first shopkeeper conversation)

- **First Yep/No menu** at `0x080b2e25`: `MENU count=2 items@0x084aab2a [07, 08] pred 0x084aab54` (items confirmed: `07 08` = Yep-P, No-P). SWITCH at `0x080b2e2f` (n=2): targets `[0x080b2e39 (Yep), 0x080b2e49 (No)]`.
  - **Yep** (`0x080b2e39`): `CALL 0x084aeb8e`, `CALL 0x084ac58d`, op 0x05, `JMP 0x080b2e90` (same FLAG195 region; flag708 is clear, so price 5).
  - **No** (`0x080b2e49`): `CALL 0x084aec09`, `CALL 0x084ac58d`, op 0x05, `CALL 0x080b343c`, **`SETFLAG flag708 = 1`** (`46 c4 02 01`), then a **second Yep/No menu** at `0x080b2e63` (same `[07,08]` items). Its SWITCH targets are `[0x080b2e39 (Yep), 0x080b2e77 (No)]`.
    - **Second-menu Yep** → `0x080b2e39` → FLAG195 region with flag708 SET, so **price 4**.
    - **Second-menu No** (`0x080b2e77`): `SETVAR var430=2`, back to main loop (no grant, no further slash — the price stays 4 on the next visit because flag708 is still set; it is cleared only when the purchase succeeds or the "not enough" path runs).

**So the price-slash mechanic is:** first offer 5 seeds; say No once and the shopkeeper drops the price to 4 seeds (FLAG708=1). Saying No in the 6-item menu does NOT slash the price — only the first-conversation No does.

## 3. How the shop menus are reached from the 6/2 entry (confirmed)

### 6/2 main-loop dispatch

Entry `0x080b2850`. Main loop: `PLAYERLOOP 0x080b28b0`, then `op 0x41` at `0x080b28b2` (copies 1 byte from RAM `0x03002c40` into VAR96), then BRs on VAR96, then a SWITCH.

- **BR VAR96==4** (`0x080b28b9`) → exit menu `0x080b290d`.
- **BR VAR96==2** (`0x080b28c3`) → `0x080b2c64` (CALL award-routine `0x080d0fb0`).
- **BR VAR96==3 or 5** (`0x080b28cd`, `0x080b28d7`) → `0x080b2c3a` (CALL `0x080d01c4` — a generic handler).
- **Otherwise → SWITCH n=6 at `0x080b28e1`**, targets `[0x080b2cb4, 0x080b2d43, 0x080b2d93, 0x080b30b8, 0x080b30de, 0x080b2d6d]`.

### The SWITCH reads the raw selector, not VAR96 (decompile-confirmed)

Decompiled `Event_CmdSwitch` (`0x080029fc`) and its literal pool: the SWITCH index is the **u16 at `0x03001fac`** (the shared selector/result register, written by `0x08007708` for NPC hits and by `0x0800761c` for tile hits). It is 1-based: selector 1 → target[0]; selector 0 falls through. The BRs above check VAR96 (byte var 96, set by op 0x41 from `0x03002c40`), which is a **different** value from the SWITCH selector — that is why the shopkeeper route and the tile routes do not collide.

**The shopkeeper path is SWITCH target[2] = `0x080b2d93`, selected when the raw selector (`0x03001fac`) == 3.** This is the only referrer to `0x080b2d93` in the ROM. The shopkeeper NPC's interaction record produces selector 3. (Live confirmation: pressing X while facing the shopkeeper at CELL (12,11) opens the shopkeeper dialogue — that is this path.)

### The shopkeeper path `0x080b2d93` — the var430 state machine

```
0x080b2d93  BR var430 >= 1 -> 0x080b3037      (already talked: go to 6-item menus)
0x080b2d9d  SETVAR var430 = 1                  (first talk)
0x080b2da1  BRFLAG flag414 == 1 -> ...          (dialogue guard)
0x080b2da9  SETFLAG flag414 = 1
0x080b2dbd-0x080b2ddc  CALLs 0x080b334c..0x080b3397  (shopkeeper dialogue, see §4)
0x080b2de1  JMP 0x080b2e01
0x080b2e01  op 0x35 / 0x06 / 0x05               (transition)
0x080b2e1a  CALL 0x080b33b5                     (the sales pitch — price 5 seeds)
0x080b2e1f  op 0x45
0x080b2e25  MENU count=2 [Yep-P, No-P]          (first Yep/No menu, Path B)
```

**First talk (var430==0):** dialogue → pitch → 2-item Yep/No menu (Path B). **Subsequent talks (var430>=1):** jump to `0x080b3037`, which gates on **flag6==1** (`BRFLAG flag6 → 0x080b3049`, else JMP back to main loop `0x080b28a8`), then:
- `0x080b3049`: `BR var430 >= 2 → 0x080b3081` (menu 2); else fall through to `0x080b3053` (menu 1, preceded by `CALL 0x084a9eee`).
- So the 6-item menus open on repeat visits (var430≥1), with menu 1 for var430==1 and menu 2 for var430≥2. (The two menus differ only in their Hamha/Hif-hif/Tack-Q/Digdig/No-P handlers; both share the Yep-P handler `0x080b3317`.)

**Open detail — flag6:** no `SETFLAG flag6=1` exists in any walked script, so flag6 is set by native code or is a persistent early-game flag. It is the only gate on the 6-item menus besides var430≥1. By Wild Woods (late game) it is almost certainly already set; if the 6-item menu ever fails to open on a repeat visit, check flag6 (byte `0x03002170`, mask `0x40`).

**Other SWITCH targets** open the generic 4-item word menus `[1,2,3,4]` (`0x080b2c93`, `0x080b2d72`, `0x080b30bd`, `0x080b310d`) — these are the tile interactions (e.g. X at (15,12) on the sel=5 tile opens the 4-item menu, NOT the shop menu). They do not lead to the Rubber Band.

## 4. Decoded shop TEXT (confirms purchase, price, and the "not enough" path)

Decoded with `hamtools.text.read_stream` + `decode`. Variant codes resolved against the variant tables (`kb/text_tables.md`): `[f6 01]` = "sunflower seed(s)" (currency-unit table `0x08465df8`, idx 1); `[v1]` selects the plural row.

| Site | TEXT ptr | Decoded text |
|---|---|---|
| Dialogue (first talk) | `0x08497ab4` | "Well, hello there! Have I got a deal for you!" |
| Dialogue | `0x08497ae2` | "Um…I don't think I need anything today." |
| Dialogue | `0x08497b0a` | "Oh, c'mon! Buy somethin'!" |
| Dialogue | `0x08497b26` | "…But, I'd like to check with my husband first…" |
| Dialogue | `0x08497b57` | "Oh, c'mon! It's OK! Buy somethin'! Buy anything…" |
| Dialogue | `0x08497b8a` | "Aha! You lookin' to buy? I can feel it! Have I got a deal for you!" |
| Dialogue | `0x08497bd5` | "Aha! Are you two looking for a deal? Let's talk!" |
| **Pitch** (`0x080b33b5`) | `0x08497c08` | "What I've got today is my pride and joy! A stretchy [f6 29]!! They're sellin' so fast! I've only got one left! Decide later when you will need it, but you've gotta buy it now! **For a limited time, it's five [v1][f6 01]!** So what do you say? You gonna take it?" |
| **Grant** (`0x080b33c4`, right after FLAG195=1) | `0x08497d08` | "What? Really? Are you serious? Thanks, guys!" |
| Grant | `0x08497d37` | "…Here you go!" |
| Grant | `0x08497d47` | "**You got a [f6 29]!**" |
| Grant | `0x08497d55` | "Heh heh heh… Thanks a bunch, pals. Hope to see you again! Seems I'm all sold out. See ya!" |
| **Not enough seeds** (`0x080b340f`, the skip path) | `0x08497deb` | "What? Really? Are you serious? …Eh?!?!? **You don't have enough [v1][f6 01]!** Quit wastin' my time!" |
| **Price slash** (`0x080b3441`) | `0x08497e82` | "Peh… I see how it is. So **I'll slash the price by one [f6 01]**. So? What do you say? Looks good now, huh? C'mon, now! Buy somethin', will ya?" |
| Pressure (No path) | `0x08497f12` | "Buy somethin'! Buy! Buy! Buy! … BUY! BUY!! BUY!!!" |
| Pressure | `0x08497e4a` | "Well…I guess I got to sell it to you!!" |
| Pressure | `0x08497e73` | "No, as I said…" |

The pitch text ("five sunflower seeds"), the "not enough sunflower seeds" text, and the "slash the price by one" text together confirm the mechanic independently of the opcode trace: **a seed purchase with a 5→4 price slash**.

## 5. The live soft-lock (observation + hypotheses)

Live (2026-11-06): X at CELL (12,11) opens the shopkeeper dialogue (portraits), advances with Tab+X, but **soft-locks at pc `0x084b03ab`** (empty text box loop, cleared by Start). FLAG195 still 0; the 6-item menu was never opened.

- The dialogue subroutines (`0x080b334c`–`0x080b3397`) each show a TEXT stream, and every decoded stream in this path has content — so the blank box is **not** a missing/empty TEXT stream in the traced dialogue.
- **Hypothesis (most likely):** the soft-lock is a TEXT-advance stall in the multi-page dialogue (the same pc `0x084b03ab` soft-locked the Fun Land 3/2 greeter cutscene and the Boo 5/11 cutscene, both cleared by Start). It is a property of the dialogue-advance state in the injected 6/2 session, not of a missing prerequisite — there is **no item/word/VAR prerequisite** on the shopkeeper path (the only checks are var430, flag6, and the seed count at purchase time).
- **Hypothesis (secondary):** the pitch text's `[f6 29]` item-name insertion (see §6) may render oddly, but it is not blank — the grant text also uses `[f6 29]` and is a normal "You got a …!" line.

The soft-lock does not block the purchase: Start clears it, and the shopkeeper can be re-triggered. If the dialogue stalls again, press Start, then re-approach and press X.

## 6. Open detail — `[f6 29]` resolves to "entry card", not "rubber band"

The pitch and grant texts name the item as `[f6 29]`. Resolving `[f6 29]` against the item-name variant table (`0x08465e04`, 1-based: variant idx = item id + 1) gives **idx 41 = "entry card"** (item 40), while the Rubber Band is item 37 → variant idx 38 (`0x26`, "rubber band"). So the literal text-code says "entry card" even though the grant sets FLAG195 (Rubber Band, item 37).

Possible explanations (unresolved, does not affect the trigger): the game's text has a wrong item-name code for this shop line; or the `[f6]` insertion is resolved at runtime from a variable that overrides the literal `0x29` (the 6/14 Forked Branch grant uses `[f6 ff]`, a sentinel, for the same "You got a …!" pattern). **Live test should verify FLAG195 (byte `0x03002188`, mask `0x08`), not the displayed item name.**

## 7. What the Rubber Band is NOT

- **Not a trade:** no item is consumed or checked. No item-ownership flag is read anywhere on the path to `0x080b2ec7`.
- **Not acorns:** the currency is sunflower seeds (`wordvar9`), not acorns. (Acorns are a separate total; the price text says "sunflower seeds".)
- **Not a word:** no word-known/word-selected check gates the grant. The 6-item menu contains words, but only Yep-P (item 5) reaches the grant; the four word items open their own handlers.
- **Not gated on a couple/area flag:** no couple, area, or story flag is read on the path (only var430, flag6, flag708, and the seed count).

## 8. Live-test procedure

Prerequisites (in the live save `wild-62-hamswap-2026-11-06.State`, 6/2):
1. **Seeds ≥ 5** (wordvar9 at `0x0201d0c2`). Check the seed total on the status screen or via a RAM read before starting. If seeds are 4, the first offer (5) will fail with "You don't have enough sunflower seeds!" — but answering No first slashes the price to 4, so 4 seeds still buys it. If seeds are < 4, collect seeds first (Sunflower Seeds are the common pickup currency; the starter award is 10).
2. **Do NOT press B/Select/L/Start/R while triggering a tile** — VAR96 is also the dispatch var (per `kb/event_scripts.md`).

Steps:
1. Load the 6/2 milestone. Clear any pending text box with Tab+X holds first.
2. Stand facing the **shopkeeper at CELL (12,11)** (the sel=5 Tile A tile region, rows 11–19; the shopkeeper NPC is at/near (12,11)). Use the pin (`funland_workaround2.lua`, `/tmp/pin_target.txt`) to a nearby walkable cell if needed, then pin OFF before pressing X.
3. Press **X (Tab+X hold)** facing the shopkeeper. The shopkeeper dialogue opens (portraits).
4. Advance the dialogue with Tab+X holds. **If it soft-locks at pc `0x084b03ab` (empty text box), press Start (Tab+Enter) to clear it**, then re-trigger the shopkeeper with X.
5. The pitch appears ("…it's five sunflower seeds! … You gonna take it?"), then the **2-item Yep/No menu** `[Yep-P, No-P]` opens.
6. Select **Yep-P (item 1)**. If seeds ≥ 5: FLAG195=1, grant text ("…Here you go!", "You got a [rubber band]!"), done. If seeds < 5: the "You don't have enough sunflower seeds!" text appears and no grant — go to step 7.
7. (If you answered No, or the first Yep failed on seeds) Answer **No** on the first Yep/No menu, then **Yep-P** on the second Yep/No menu. The price is now 4 seeds; grant iff seeds ≥ 4.
8. **Verify:** FLAG195 = 1 (RAM byte `0x03002188`, mask `0x08`). Also confirm the Rubber Band appears in the item list (item 37). Save a named milestone (e.g. `wild-62-rubberband-2026-11-06.State`, md5-verify after saving).
9. (Repeat-visit check, optional) Talk to the shopkeeper again; with var430≥1 the **6-item menu** `[Hamha, Hif-hif, Tack-Q, Digdig, Yep-P, No-P]` should open. Selecting Yep-P again should go to the FLAG195 region (already owned — observe what the game does; the grant text will repeat or the shop will be "sold out" per the grant text "Seems I'm all sold out").

Expected failure modes and what they mean:
- **4-item word menu `[Hamha, Hif-hif, Tack-Q, Digdig]` opens instead of the shop menu** — you triggered a tile, not the shopkeeper NPC. Reposition to face the shopkeeper at (12,11) and press X again.
- **"You don't have enough sunflower seeds!"** — seed total < price (5 first offer, 4 after a No). Collect seeds or use the No → price-slash route.
- **Dialogue soft-lock at `0x084b03ab`** — press Start, re-trigger. Not a prerequisite failure.
- **6-item menu does not open on a repeat visit** — check flag6 (byte `0x03002170`, mask `0x40`) and var430 (byte var 430 at `0x02003b3e`).

## 9. Trace summary (addresses)

| Step | Address | What |
|---|---|---|
| 6/2 entry | `0x080b2850` | Room entry |
| Main loop | `0x080b28b0`–`0x080b28e1` | PLAYERLOOP, op 0x41 → VAR96, BRs, SWITCH on selector `0x03001fac` |
| Shopkeeper path | `0x080b2d93` | SWITCH target[2] (selector == 3); var430 state machine |
| First talk | `0x080b2d9d`–`0x080b2e25` | var430=1, dialogue CALLs, pitch CALL `0x080b33b5`, 2-item Yep/No menu |
| 6-item menus | `0x080b3058`, `0x080b3086` | `MENU count=6 [1,2,3,4,7,8]`; Yep-P → `0x080b3317` |
| Yep-P handler | `0x080b3317` | CALLs, `JMP 0x080b2e90` |
| First Yep/No menu | `0x080b2e25` | `MENU count=2 [07,08]`; Yep → `0x080b2e39`, No → `0x080b2e49` (sets FLAG708) |
| Second Yep/No menu | `0x080b2e63` | After a No; Yep → FLAG195 region at price 4 |
| FLAG195 region | `0x080b2e90`–`0x080b2ec7` | Price 5 (flag708 clear) / 4 (flag708 set); seed check; `FLAG195=1` |
| Skip (too few seeds) | `0x080b300a` | FLAG708=0, var430=1, "not enough seeds" text (`0x080b340f`) |
| Pitch text | `0x08497c08` | "…five sunflower seeds! … You gonna take it?" |
| Grant texts | `0x08497d08`, `0x08497d37`, `0x08497d47`, `0x08497d55` | "…Here you go!", "You got a [f6 29]!", "…all sold out" |
| Not-enough text | `0x08497deb` | "You don't have enough sunflower seeds!" |
| Price-slash text | `0x08497e82` | "I'll slash the price by one [sunflower seed]" |
| SWITCH handler | `0x080029fc` | `Event_CmdSwitch`; selector = u16 at `0x03001fac` (decompile + literal pool) |
| Seed total | `0x0201d0c2` | `gSunflowerSeeds`, word var 9 (u16, cap 999) |
| FLAG195 | `0x03002188` mask `0x08` | Rubber Band ownership (item 37) |
| FLAG708 | `0x030021c4` mask `0x40` | Price-slash latch (set by No, cleared on purchase / skip) |
