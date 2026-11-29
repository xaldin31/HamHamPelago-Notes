# Wild Woods (scene 6) — Static Ghidra Pass

**Date:** 2026-11-05
**Scope:** Static-only. Ghidra 12.1 + PyGhidra, pudii gba-ghidra-loader, hamtools walker.
ROM `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3).
**No emulator, no BizHawk, no live game state touched. Nothing written to the repo.**
Scripts `g7_a.py`–`g7_j.py` in `~/workspace/hamtaro/`; outputs `/tmp/g7a.txt`–`/tmp/g7j.txt`
(note: a VM replacement during this pass wiped `/tmp`, so the raw outputs are gone;
all findings are preserved here and the scripts are re-runnable).

**Conventions:** `N/M` = scene N, subscene M. `VARnn` = byte var nn (`0x02003990 + nn`)
unless marked `wordVAR`. `FLAGnn` = script flag nn (`0x03002170 + (nn>>3)`, bit `nn&7`).
Op `0x0d` = RELOAD subscene, `0x0e` = LOAD scene, `0x46` = set flag, `0x1e` = CALL,
`0x1d` = SWITCH, `0x24` = MENU, `0x41` = tile/NPC selector into VAR96,
`0x20` = interaction records, `0x1c` = NATIVE (Thumb bit set in operand).
`VAR79` = award selector (`0x02003a09`), `VAR118` = pending learned word.
Script PC `0x03002c50`, flags `0x03002170`, byte vars `0x02003990`, word vars `0x0201d0b0`.
Area flags: 64 Clubhouse, 65 Sunny Peak, 66 Fun Land, 67 Sandy Bay, 68 Boo Manor,
69 Wild Woods, 70 Spat Tower. Pending flags 384–391 promote to area flags 64–70
(389→69 Wild, 390→70 Spat).

**Resolution-flag quality bar:** single write of `=1` in the whole ROM, never cleared
(same as Oxnard 235, Arnie 240, candidate FLAG312 Pashmina, FLAG326 Flower Waltz).
Never flags 263/264/265 (global learn-state) or 296 (treasure hunter). Rock grants
have no per-site flag. Nothing is filled from a type guess or a name.

## Corrections to the task premises (read first)

Three premises in the assignment were wrong or incomplete. All are traced, not guessed.

1. **The Slingshot ownership flag is 196, not 192.** `FLAG196=1` at `0x080b57c5` (6/6)
   is the sole `=1` site in the ROM (raw scan; no `=0` site anywhere). This matches
   `data/locations.json` ("Wild Woods - Slingshot", resolution_flags `[196]`, screen-confirmed
   2026-10-31) and the Client.py comment "Slingshot 196, Forked Branch 200".
   `FLAG192=1`'s only walker site is `0x08050ca9`, inside the `0x080507c4` hint-system
   chain — unrelated to the Slingshot.
2. **Three love/friendship awards DO fire in Wild Woods.** The task said none does.
   ROM-wide VAR79 census: selectors 1–21 each appear exactly once as `=n`, plus two
   VAR79=0 clears (`0x08052f75` in 1.2, `0x080d1053` in 10.5). Wild Woods has three
   award sites, all with the award prelude CALL `0x084aabe4` + `FLAG258=1` + CALL
   award-routine `0x080d0fb0`: **selector 17 in 6/6** (`0x080b5acd`), **selector 16 in 6/9**
   (`0x080b9fcb`), **selector 18 in 6/18** (`0x080c518b`). None is one of AP's 12 couples.
   They still increment `loves` (the award routine is shared), so they are relevant to
   client logic only in that selector-based detection already ignores them (16/17/18 are
   not AP-mapped) — no client change needed. Do NOT add them to `couples.json`
   (repo writes are out of scope for this pass, and the 12-couple set is a design decision).
3. **Pending flag 390's sole raw site is confirmed** (`FLAG390=1` at `0x080c103e`,
   single `=1`, no `=0` anywhere) — but it sits in a fragment with **no established entry**:
   no script referrer, no data pointer, no literal pool entry anywhere in the ROM points
   into it. See §2.4.

---

## 1. Room graph

### 1.1 Scene-6 descriptor

Scene table `0x08466944` (11 scenes). Scene-6 descriptor array `0x084670a0`,
20 subscenes (6/0–6/19). Scene-7 array `0x084671e0`.

| Room | Entry | Room | Entry |
|---|---|---|---|
| 6/0 | `0x080b1dac` | 6/10 | `0x080bbdb0` |
| 6/1 | `0x080b21a0` | 6/11 | `0x080bc880` |
| 6/2 | `0x080b2850` | 6/12 | `0x080bd3f8` |
| 6/3 | `0x080b3550` | 6/13 | `0x080be920` |
| 6/4 | `0x080b3840` | 6/14 | `0x080c002c` |
| 6/5 | `0x080b4050` | 6/15 | `0x080c1430` |
| 6/6 | `0x080b4c50` | 6/16 | `0x080c2360` |
| 6/7 | `0x080b6b20` | 6/17 | `0x080c2c00` |
| 6/8 | `0x080b868c` | 6/18 | `0x080c413c` |
| 6/9 | `0x080b9210` | 6/19 | `0x080c5c30` |

### 1.2 Entry into Wild Woods

**World map is the entry.** World-map cursor = byte var 108; cursor position = scene
number (1 Clubhouse, 2 Sunny, 3 Fun, 4 Sandy, 5 Boo, **6 Wild**, 7 Spat). Cursor 6 →
LOAD scene 6 → 6/0 entry `0x080b1dac`.

**6/0 is a router** (like Sunny 2/0 / Fun 3/0). Entry `0x080b1dac`: `FLAG16=1`, `VAR40=0`;
if `VAR15 >= 1` → `0x080b1e1a`, `SEL = byteVAR15` → SWITCH n=19 → RELOAD 1..19
(index 10 → RELOAD 9); else if FLAG2 clear → area menu (MENU count=6, items [162–167],
SWITCH → RELOAD 12 / 1 / 5 / 9 / 14 / 15) and an exit menu (MENU count=9,
items [162–167, 95, 96, 103] at `0x080b1ea7`, SWITCH n=9 → `VAR15` = 12/1/5/9/14/15
or `VAR96` = 2/3/4). LOAD scene 0 at `0x080b1e18`.

There is **no traced entry into Wild Woods from Boo Manor** (no LOAD scene 6 in scene 5).
The only traced way in is the world map (cursor 6) or a RELOAD/LOAD-6 from inside scene 6
itself (exit-menu option 1, see below).

### 1.3 Per-room dispatch

Most rooms follow the standard pattern: PLAYERLOOP → OP41 → BR `VAR96==4` → exit-menu
branch (SWITCH n=4: [LOAD scene 6, CALL `0x0804e2fc`, cancel, LOAD scene 10]);
BR `VAR96==2/3/5` → word-menu handlers; then a SWITCH n=k over tile/NPC selectors.
Rooms 6/7, 6/8, 6/11–6/19 use a variant: BR `VAR96==0` → SWITCH n=5 (word-menu/exit
dispatch) else SWITCH n=k.

The shared exit menu (verified in 6/1 at `0x080b2229`–`0x080b223a` and in 6/13 at
`0x080be9cb`–`0x080be9e1`) is: **1 → back to the 6/0 router (LOAD scene 6), 2 → Boutique
Ham (CALL `0x0804e2fc`), 3 → cancel (JMP back to the loop), 4 → world map (LOAD scene 10).**

### 1.4 Exits

| Destination | From | Site / mechanism |
|---|---|---|
| World map (scene 10) | nearly every room | exit menu, item 4 → LOAD scene 10 (e.g. 6/1 `0x080b223a`; also shared code `0x080dc4e3`) |
| Spat Tower (scene 7) | 6/6 | direct LOAD scene 7 at `0x080b5290` (see §2.3) |
| Sunny Peak 2/6 (scene 2) | 6/17 | Bluhoo (word 45) + Yep-P menu → `FLAG690=1`, `VAR15=5`, LOAD scene 2 at `0x080c3426` (see §1.5) |
| Boutique Ham (scene 9) | 6/15 | LOAD scene 9 at `0x080c16bb`; also exit-menu CALL `0x0804e2fc`; shared LOAD 9 at `0x080c60e7` / `0x080c7c2e` |
| Scene 0 (stub) | shared code | LOAD scene 0 at `0x080c6ccc` |
| Scene 7 (Spat) | 6/19, shared code | LOAD scene 7 at `0x080c6f18` — context not established |
| 6/0 router (LOAD scene 6) | exit menus | item 1 of the exit menu |

No other scene loads out of scene 6 were found. In particular there is **no LOAD to a
Hula scene** (there is no Hula scene; scenes are 0 stub, 1 Clubhouse, 2 Sunny, 3 Fun,
4 Sandy, 5 Boo, 6 Wild, 7 Spat, 8 stub, 9 Boutique, 10 world map). See §5.

### 1.5 The 6/17 → Sunny 2/6 exit (traced in full)

6/17 entry `0x080c2c00` → PLAYERLOOP `0x080c2c0b` → SWITCH n=12 at `0x080c2c39` →
target[11] `0x080c2e4d` (SETVAR var18=16) → CALL `0x084a9eee` (word-menu open) →
MENU count=6, items=[1,2,3,4,45,0] at `0x080c2e56` → SWITCH n=6 at `0x080c2e60` →
target[4] `0x080c32e4` (item 5 = word 45 **Bluhoo**; SETVAR var201=8) → … →
MENU count=2, items=[7,8] (Yep-P/No-P) at `0x080c332b` → SWITCH n=2 → `0x080c3362`
(item 1 = Yep) → … → `FLAG690=1` at `0x080c3414` → CALL `0x084a9ff2`,
CALL `0x080c36b9`, SETVAR var15=5 at `0x080c3422`, **LOAD scene 2 at `0x080c3426`**.
`VAR15=5` → Sunny 2/0 SWITCH n=21, target index 5 → `0x08057156` → RELOAD 6, i.e.
Sunny **2/6** (entry `0x0805cb2c`). FLAG690 has 23 raw sites (4 in 6/17 alone:
`0x080c2f59`, `0x080c2f70`, `0x080c3049`, `0x080c3414`) — multi-write, not a
resolution flag. Which Sunny room 2/6 is (name/identity) was not established beyond the
router mapping.

### 1.6 Room notes

- **6/3 is a cutscene room, not free-roam.** Entry `0x080b3550` → BR `VAR61>=5` →
  `0x080b3648`, else a long cutscene ending SETVAR var61=5 at `0x080b363d` → RELOAD 9.
  Both branches end RELOAD 9. VAR61 is the wedding stage var.
- **6/13 — traced with a caveat.** Entry `0x080be920` (CALL `0x080bf897`, CALL
  `0x080bf8cd`, NATIVE `0x08020769`, SETVAR var176=3, RELOAD 9) yet a real main loop
  exists at PLAYERLOOP `0x080be93f` (SWITCH n=14; lessons Wait-Q/Hamscope; exit
  SWITCH n=4 incl. LOAD 6 / LOAD 10). The entry tail-calls into the loop
  (CALL `0x080bf8cd` presumably jumps there without returning; the linear tail after the
  CALLs is likely dead padding).
- **6/7** is a minigame-ish room (natives `0x0802c3a9`, `0x0802c4f5`, `0x0802c761`,
  `0x0802db8d`, `0x0802dd09`, `0x0802ded1`, `0x0802df69`, `0x08049401`, `0x08049649`).
  Texts name the parakeet gang and the monkey medicine quest (see §3.4). `FLAG23=1`
  writes at `0x080b7c61` / `0x080b80a8` / `0x080b80b7` / `0x080b80d0` / `0x080b80df`;
  `FLAG672=0` / `FLAG688=0` reads. Room identity beyond that not established.
- **6/2** (Ham-Swap shop): FLAG414/415 set+cleared, FLAG708 set+cleared,
  `FLAG195=1` (Rubber Band) at `0x080b2ec7`, LOAD 6/10, RELOAD 8, menus incl.
  count=6 items=[1,2,3,4,7,8] (Yep-P/No-P + words).
- **6/5** (rich lady / Pooie Earrings): FLAG194, FLAG199, FLAG443/444/445;
  MENU count=8 items=[1,2,3,4,50,0,64,0].
- **6/6**: FLAG173=0, FLAG195=0, FLAG196=1, FLAG200=0, FLAG417/418/419/420/421,
  FLAG467, LOAD 7, RELOAD 13, menus [1,2,3,4,61] (Putput), [1,2,3,4,50],
  [1,2,3,4,10].
- **6/9**: entry CALLs `0x080baf63` / `0x080baf6c`, then VAR61 branches:
  `==0` → `0x080b98f5`, `==3` → `0x080b9d03`, `==4` → `0x080b9e65`,
  `==5` → `0x080b9f49` (award).
- **6/11**: FLAG197=1, AddRock type 21, RELOAD 7/12/14.
- **6/12**: FLAG201=0 at `0x080bdd1b`, FLAG684=1 at `0x080be2b6`, LOAD 10 ×2,
  RELOAD 9/11/13/16.
- **6/14**: FLAG172=1, FLAG200=1, FLAG412=1, FLAG413=0, FLAG436=0/1, FLAG672=0,
  FLAG688=0, MENU count=12 items=[1,2,3,4,48,0,10,0,21,0,41,0] (48 = Heyhoo).
- **6/15**: FLAG411, FLAG674. **6/16**: FLAG686/690. **6/18**: entry CALLs
  `0x080c4420` / `0x080c4203`, then BR `VAR198==4` → `0x080c4f90` (cutscene).
  **6/19**: PLAYERLOOP `0x080c5c7e`, SWITCH n=13.
- Op 0x20 interaction-record sites per room (all share coll `0x0201e2d0`, opts 0x1):
  6/1 `0x080b2303` + `0x080b231a` (recl `0x080e2e30`), 6/10 `0x080bbf98` (recl
  `0x080e2fe0`), 6/11 `0x080bcb12` (recl `0x080e302c`), 6/12 `0x080bd775` (recl
  `0x080e30c0`), 6/13 `0x080bfb2a` (recl `0x080bfff0`), 6/14 `0x080c02f6` (recl
  `0x080e3124`), 6/15 `0x080c1f9f` (recl `0x080c2300`), 6/16 `0x080c294f` (recl
  `0x080c2be0`), 6/17 `0x080c3dfa` (recl `0x080c40d0`), 6/18 `0x080c43ac`
  (recl_src `0x0` — no records), 6/19 `0x080c68b9` (recl `0x080c6c00`).
  The 6/1 reclist at `0x080e2e30` is 4 record pointers (`0x080e2df0`, `0x080e2e00`,
  `0x080e2e10`, `0x080e2e20`): 3 sixteen-byte tile/entity records + an `ff ff`
  terminator. Records carry tile/entity data, **no script pointers** — they do not
  reference the FLAG390 fragment or any grant routine.

---

## 2. The Slingshot quest

### 2.1 Ingredients

- **Rubber Band — FLAG195.** `FLAG195=1` at `0x080b2ec7` (6/2, Ham-Swap shop).
  Consumed by the Slingshot grant (`FLAG195=0` at `0x080b57bd`, §2.2), so it fails the
  never-cleared bar — but `locations.json` already records it as the Rubber Band
  resolution flag and it is the only `=1` site; the grant itself is the observable event.
- **Forked Branch — FLAG200.** `FLAG200=1` at `0x080c10c9` (6/14). Also consumed by the
  grant (`FLAG200=0` at `0x080b57c1`). See §2.2 and the word discrepancy in §2.5.

### 2.2 Forked Branch grant (6/14, dirt circle)

Reverse-BFS path (read bottom-up): 6/14 entry `0x080c002c` → CALL `0x080c0386`,
CALL `0x080c010f` → PLAYERLOOP `0x080c0037`, OP41, BR `VAR96==0` → SWITCH n=11 at
`0x080c0065` → target[10] `0x080c109e` → CALL `0x084a9eee` (word-menu open) →
MENU count=4, items=[1,2,3,4] at `0x080c10a3` → SWITCH n=4 at `0x080c10ad` →
target[1] `0x080c10c4` → CALL `0x084ad707` (generic item-get) → **FLAG200=1 at
`0x080c10c9`**, FLAG436=0, CALL `0x084ab868`, SETVAR var9=46, CALL `0x084b1c43`,
TEXT `0x0846c644` "You got / [v2][f6 ff]!".

The parallel menu in the same room (SWITCH target[9] `0x080c1047`, SWITCH n=4 at
`0x080c1056` → [`0x080c0571`, `0x080c106d`, `0x080c058f`, `0x080c05da`]) has item 2 →
`0x080c106d` → CALL `0x084ad707` → **FLAG172=1** (Red Marble) at `0x080c1072`,
FLAG413=0, SETVAR var9=18, same "You got" text. (FLAG172 is also set in 6/9 at
`0x080ba528` — the wedding Red Marble — so FLAG172 is NOT single-write.)

### 2.3 Slingshot grant (6/6, inventor room)

Reverse-BFS path (read bottom-up): 6/6 entry `0x080b4c50` → CALL `0x080b4cf7`,
CALL `0x080b4d4e` → PLAYERLOOP `0x080b4c62`, OP41 → VAR96 branches → SWITCH n=6 at
`0x080b4c89` → target `0x080b4ee0` (SETVAR var18=16) → CALL `0x084a9eee` →
MENU count=5, items=[1,2,3,4,61] at `0x080b4ee9` → SWITCH n=5 at `0x080b4ef3` →
target[4] `0x080b574f` (item 5 = word 61 = **Putput**) → CALL `0x080be412` →
CALL `0x084afc3e` → CALL `0x084ac58d` → BRFLAG flag196 sense=1 → `0x080b5776`
(skip if already owned) → BRFLAG flag195 sense=1 → `0x080b5780` → BRFLAG flag200
sense=1 → `0x080b579c` → CALLs `0x080b6272`, `0x080b6281`, `0x080b5bab` →
**FLAG195=0 at `0x080b57bd`, FLAG200=0 at `0x080b57c1`, FLAG196=1 at `0x080b57c5`** →
SETVAR var140=2 at `0x080b57ce` → JMP `0x080b5ab4`.

So: the inventor consumes Forked Branch (200) + Rubber Band (195) and grants the
Slingshot (196); requires Putput + both items owned, Slingshot not yet owned.
VAR140 is the 6/6 stage var (2 after the grant, 4 before the sel-17 award, 6 after the
Spat exit).

### 2.4 Spat Tower exit (6/6 → LOAD scene 7)

Same word menu → SWITCH n=5 target[0] `0x080b4fd7` (item 1) → CALL `0x080be412` →
CALL `0x084ad5f5` → CALL `0x084ac58d` → SEL=byteVAR140 → SWITCH n=6 at `0x080b4fe9`
→ target `0x080b50ea` → BRFLAG flag422 sense=1 → `0x080b5163` → BR byteVAR19==3 →
`0x080b52a6` → (also FLAG421 set at `0x080b52ae`; Yep-P/No-P MENU count=2, items=[7,8]
at `0x080b52bd` / `0x080b5178`, SWITCH n=2 → `0x080b5191`, item 1 = Yep) → long
cutscene with SETWORDVARs → SETVAR var140=6 at `0x080b5272`, FLAG421=0 at `0x080b5276`,
SETVAR var108=7 at `0x080b5288`, SETVAR var15=1 at `0x080b528c`,
**LOAD scene 7 at `0x080b5290`**. Direct scene load, not via the world map.
VAR140 / FLAG421 / FLAG422 / VAR19 roles in this chain are only partially traced —
record as such.

### 2.5 Pending flag 390 — the Spat Tower unlock

**The write.** Exactly one raw site in the whole ROM: **`FLAG390=1` at `0x080c103e`**,
single `=1`, no `=0` anywhere.

**The fragment.** It sits inside a coherent cutscene fragment at `0x080c0f60`–`0x080c1042`,
decoded by explicit-root walking from `0x080c0f60` / `0x080c0fdf` (the walker does not
reach it from any room entry):

- CALL `0x084b3b99` + TEXT `0x0849d5f5` "P-p-pfth…pfpthh!!" + TEXT `0x0849d607`
  "Yaa…yaagyaaa!" (Spat sounds)
- CALL `0x084a9ff2`, SETVAR var230=6, CALL `0x080d0138`, CALL `0x080c010f`,
  SETVAR var230=0, CALL `0x084b4571`, TEXT `0x0849d615`
  "…He runs into a lot of trouble, doesn't he? Must be the costume…"
- SETWORDVAR var38=184, var39=104, **FLAG390=1 at `0x080c103e`**, JMP `0x080c0036`
  (6/14 main loop)
- Also in the fragment (raw-only): `FLAG413=1` at `0x080c0f67`. FLAG413 is cleared at
  `0x080c1076` (Red Marble branch), so it fails the never-cleared bar.

**Interpretation (labelled hypothesis):** this is the Spat-in-costume cutscene in 6/14
(the "spat_area"), and it is the event that unlocks Spat Tower. The fragment's texts
(6/14 text "See that beehive right there above Spat's head?" `0x0849d462`) and the
JMP back to the 6/14 loop support the room attribution.

**Entry into the fragment is UNESTABLISHED.** No referrer in the main walk; no
JMP/CALL/SWITCH/BR target; not via the 6/14 op 0x20 reclist (records carry no script
pointers, §1.6); and a raw pointer scan for little-endian pointers into
`0x080c0f60`–`0x080c1047` found **nothing** except the expected SWITCH-table entry for
`0x080c1047` at `0x080c008b` and noise byte-patterns inside the fragment itself. No
literal pool, pointer table, or SWITCH table references the fragment start or any of
its command addresses. Possible entries still open: an op 0x4d record, the 6/14
callback list (`0x080c13d0`, count 20, native function pointers — not yet examined),
or a native callback that sets the script PC directly. **Next step:** Ghidra-decompile
the 6/14 cblist functions, and/or live verification of what triggers the Spat-costume
cutscene in 6/14. Do not guess the trigger.

**Promotion 390 → area flag 70.** Ladder at `0x08051a8f` (re-confirmed by reference
from pass 2): pending 390 → VAR96=7 → cursor 7 → scene 7. World-map unlock fragments
at `0x0804d7f9`–`0x0804da29` include VAR108=6 with area flags [64,65,66,67,68,69,70].
So `FLAG390=1` is the trigger; area flag 70 is set at the next promotion / world-map
return. (The promotion call site itself was not re-traced in this pass — say so.)

### 2.6 Forked Branch word discrepancy (open)

Menu item 2 = word 2 = **Hif-hif** by positional mapping (SWITCH selector 1 = first
target; live-confirmed in 4/4 for the same menu shape: cursor 1 → item 2 'Hif-hif').
But `locations.json` says Forked Branch requires **Heyhoo** (word 48). Heyhoo is not
in the 4-item menu's item list [1,2,3,4], so it cannot be selected there, and
FLAG200's only `=1` write is `0x080c10c9`. The 12-item menu in 6/14 (items
[1,2,3,4,48,0,10,0,21,0,41,0] at `0x080c064c` / `0x080c06c8`) **does** include Heyhoo
at position 5 — but a forward walk (400 commands each) from all of its SWITCH targets
(`0x080c0571`, `0x080c0580`, `0x080c058f`, `0x080c05da`, `0x080c05e9`, `0x080c0709`,
`0x080c07dd`, `0x080c07ec`, `0x080c082e`, `0x080c08cd`, `0x080c09d5`) reaches neither
FLAG200=1 nor the item-get CALL `0x084ad707`. So the 12-item menu does not grant the
Forked Branch either. **Open discrepancy — needs live verification; do not silently
"correct" `locations.json`.** (Same pattern: Red Marble via menu item 2 vs
`locations.json` req Hamha.)

### 2.7 Other flags/VARs in the Slingshot chain

| Flag/VAR | Role (traced) |
|---|---|
| FLAG195 | Rubber Band owned (6/2, `0x080b2ec7`); consumed at `0x080b57bd` |
| FLAG200 | Forked Branch owned (6/14, `0x080c10c9`); consumed at `0x080b57c1` |
| FLAG196 | Slingshot owned (6/6, `0x080b57c5`); sole `=1`, never cleared |
| FLAG390 | Spat Tower pending unlock (6/14 fragment, `0x080c103e`); sole `=1`, never cleared |
| FLAG421 | 6/6 Spat-exit stage flag (set `0x080b52ae`, cleared `0x080b5276`); 5 raw `=1` sites |
| FLAG422 | Read in the Spat-exit chain (`0x080b50ea` BRFLAG) — writer not traced |
| FLAG417–420 | 6/6 VAR140-linked stage flags, multiple writes |
| FLAG173 | Read in the 6/6 Bog chain (`0x080b5836`); set in Sunny (`0x0806effa`), cleared in 6/6 (`0x080b587a`) |
| FLAG436 | Cleared in the Forked Branch grant (`0x080c10c9` area); also `=1` elsewhere — shared |
| VAR140 | 6/6 stage var: 2 after Slingshot grant, 4 before sel-17 award, 6 after Spat exit |
| VAR19 | Read `==3` in the Spat-exit chain; set to 1 in the 6/18 award tail |
| VAR61 | Wedding stage var (6/3 sets 5 at `0x080b363d`; 6/9 branches on 0/3/4/5) |
| VAR198 | 6/18 entry gate (`==4` → `0x080c4f90` cutscene) |
| VAR230 | Set 6 then 0 in the FLAG390 fragment |
| wordVAR38/39 | Set 184 / 104 in the FLAG390 fragment |

---

## 3. Awards in Wild Woods (three, not zero)

All three use the award prelude CALL `0x084aabe4` + `FLAG258=1` + CALL award-routine
`0x080d0fb0`, and all increment `loves` through the shared routine.

### 3.1 Selector 17 — 6/6, the Inventor and his wife

Site: `VAR79=17` at `0x080b5acd` (fragment starts exactly at `0x080b5ac3`, preceded by
JMP `0x080b5ab4` → `0x080b4c5a`). Sequence: NATIVE `0x0804c125`, CALL prelude,
`VAR79=17`, `FLAG258=1` at `0x080b5ad8`, CALL `0x080d0fb0`, followed by the Wake-Q
lesson (VAR118=58 at `0x080b5b36`; BRFLAG flag128 sense=1 → `0x080b5b5f` skips the
lesson if already known).

Caller chain (traced): the award subroutine at `0x080b5ac3` is CALLed from `0x080b5986`,
inside a cutscene fragment (`0x080b5900`–`0x080b59f0`) that sets `VAR140=4` at `0x080b597d`
and CALLs the Wake-Q lesson subroutine (`0x080b5b25`) at `0x080b5981` just before the
award. That fragment sits in the 6/6 VAR140/FLAG173 Bog+Inventor quest chain
(fragment at `0x080b5836`: CALL `0x080be412`, CALL `0x084afa94`, BR `VAR140>=4` →
`0x080b5a8a`, BRFLAG flag173 → `0x080b5861`, BR `VAR19==3` → `0x080b59f5`). **The exact
entry selector into the `0x080b5900` fragment is not pinned** — record as such.

Identity: text `0x08499e26` (roots 6.6): "The inventor and his wife have discovered a
new, stronger love!" Other 6.6 texts name the inventor and Bog ("The inventor and his
wife have discovered a new, stronger love!" is the award line; Bog/Hamapult texts
`0x0849a62a`–`0x0849aa32`). **Hypothesis (label clearly): sel 17 is the Inventor + his
wife.** Note the Inventor is also half of AP couple 7 (Robot/Inventor, sel 11 in Fun
Land) — the game awards the same hamster twice, in two different pairings. This is a
genuine love award but NOT one of AP's 12 couples.

### 3.2 Selector 16 — 6/9, the village wedding

Site: `VAR79=16` at `0x080b9fcb`. Gated on byteVAR61==5: entry branches `==0` →
`0x080b98f5`, `==3` → `0x080b9d03`, `==4` → `0x080b9e65`, `==5` → `0x080b9f49`
(award fragment, 54 commands: CALL `0x080bbae9`, CALL `0x080bbb22`, TEXT `0x0849be5c`,
CALL prelude `0x084aabe4`, SETVAR var121=16, `FLAG258=1` at `0x080b9fd6`,
CALL `0x080d0fb0` at `0x080b9fe5`, `FLAG258=0` at `0x080ba02b`, then the Vast-T
lesson, §4). Wedding chain: 6/3 cutscene sets VAR61=5 → 6/9 award.

Texts (roots 6.9) prove a wedding: "Now that our wedding singer's here, let's begin
the wedding!" (`0x0849b51c`); Spat steals the [f6 12] (Red Marble): "Bwaa haa haaa!
I'm an uninvited guest who's here for the marble, pfpth!!" (`0x0849b5e8`); "A love,
which these two hamsters promise for a lifetime, is born." (`0x0849be69`); "Wedding
singer! Thank you so much for the beautiful song! … Thanks to you, we were able to
finish this wonderful wedding!" (`0x0849beaf`); "We are going to live here happily and
protect our [word 26] woods home!" (`0x0849bf3e`; word 26 = **Minglie**). The couple's
personal names are NOT in the pulled texts (speakers are portrait callbacks; "Mayor!
Mayor!" appears at `0x0849bd54` — the wedding may involve the village Mayor; label as
unestablished). Not one of AP's 12 couples.

Supporting thread: 6/4 text "Hee! Thanks to you, we were able to have our beautiful
wedding!" (`0x084982b5`); 6/8 texts: a child hamster waiting for Daddy after the wedding
("Daddy said that after the wedding he would [Minglie] with me!" `0x0849b19e`; "the
wedding's all done, and Daddy still hasn't come home!" `0x0849b28e`); 6/12 texts:
"Thank you so much. Now we can have our wedding." (`0x0849cd50`), "Let's have the
ceremony right away. Let's go to the village!" (`0x0849cd85`); 6/13 texts: the
wedding-singer hunt ("We're having a wedding here today, and the village is very
busy… the wedding singer still hasn't shown up." `0x0849cdf0`; "Wedding singer? You
mean me?" `0x0849d002`).

### 3.3 Selector 18 — 6/18, Monkey + Bog friendship

Site: `VAR79=18` at `0x080c518b`. Entry gate BR byteVAR198==4 → `0x080c4f90`
(cutscene), `FLAG197=0` at `0x080c503a`, SETVAR var19=1; NATIVE `0x0804c18d`,
prelude, `FLAG234=1`, NATIVE `0x0804cef5`, `FLAG258=1`, `VAR79=18`, CALL `0x080d0fb0`.

Texts prove the Monkey/Bog friendship award: "Monkey!!! Bog got [f6 2b]!!" (`0x0849e872`);
"I'm cured, ki!!!" (`0x0849e8aa`); "Yeaaaaaaaaah!!! We back! Woods' most [word 27]
team!!" (`0x0849e8c3`; word 27 = **Koochi-Q**); "True friendship spans all boundaries!
Even species!" (`0x0849e8ff`); "But not just Bog save Monkey. [insert-e7] and [insert-e6]
help, too!" (`0x0849e96a`). Context: Monkey sick after Spat's bees; Medicine Fruit
([f6 2b]) cures him (6/18 texts: "Bog know [f6 2b] make tummy better!" `0x0849e620`;
"Bog bring fresh [v1][f6 06] for monkey!" `0x0849ea96`). Not a romantic couple; a
friendship award through the same routine.

---

## 4. Backlog overworld locations — all 4 unresolvable statically

From `docs/backlog-overworld-tracing.md` (Wild Woods 4). Verdict for every one:
**no resolution flag exists; unresolvable statically.** Reasons below.

| Location | Type | Verdict |
|---|---|---|
| Entrance Acorn | Acorn (item) | Unresolvable — shared generic grant, no flag, no text anchor |
| Parakeet Acorn | Acorn (item) | Unresolvable — shared generic grant, no flag, no text anchor |
| Mushroom Seeds | Seed Pack (item) | Unresolvable — shared generic grant, no flag, no text anchor |
| Cave Rock Pile | Rock (item) | Unresolvable — rock grants have no per-site flag (established no-op) |

### 4.1 Cave Rock Pile (Rock)

Single AddRock site in Wild Woods confirmed: op 0x1c NATIVE `0x0804af41` at `0x080bd013`
(6/11), bytes `1c 41 af 04 08 15 00 05`, **type u16 @+5 = 21** (matches the task).
Context: CALL `0x084aaf77` (seeds routine) → SETVAR var9=3 → CALL `0x084b1c43` →
TEXT `0x0846c5b4` "You got [v2][f6 03]!" → AddRock → CALL `0x084aaf94` → … →
`FLAG197=1` (Medicine Fruit) at `0x080bd03c`. The Medicine Fruit flag belongs to the
medicine-fruit pickup in the same handler, not to the rock pile. No per-site flag;
consistent with the established rock no-op. **Unresolvable.**

### 4.2 Entrance Acorn / Parakeet Acorn (Acorn) and Mushroom Seeds (Seed Pack)

Grants go through **shared generic routines with no per-site flag**:

- **ACORNS** native `0x0804b3b4` (Thumb `0x0804b3b5`) at `0x084ab19a` / `0x084ab1aa`
  inside shared routine `0x084ab171` (CALL `0x084ab206`, CALL `0x084b1c43` /
  `0x084b1c54`, then BR wordVAR6==1 → TEXT `0x0846c586` "You got [v2][f6 02]!" + ACORNS
  else TEXT `0x0846c593` "You got [value77 03 06] [v1][f6 02]!" + ACORNS). Entry
  wrappers `0x084ab08c` / `0x084ab0b2` / `0x084ab0d8` do op 0x50 then BR byteVAR96==1
  → wordVAR6=5 else wordVAR6=3 (count parameter). **No flag set anywhere in the
  shared routine.**
- **SEEDS** native `0x0804adc8` (Thumb `0x0804adc9`) at `0x084aafd4` / `0x084aafe4`
  inside shared routine starting `0x084aaf99` (NATIVE `0x08049ed1`, SEL=byteVAR96,
  SWITCH n=2 → `0x084aafba` / `0x084aafab`, BR wordVAR6==1 → TEXT `0x0846c558`
  "You got / [v2][f6 01]!" + SEEDS else TEXT `0x0846c565` "You got [value77 03 06] /
  [v1][f6 01]!" + SEEDS). **No flag set.**

Scene-6 callers of the shared routines (no FLAG writes in any handler window,
checked ±0x60–0x40 bytes):

- ACORNS via CALL `0x084ab171` at `0x080bcfec` (6/11), `0x080be048` (6/12, after
  SETVAR var177=2); via CALL `0x084ab0b2` at `0x080bc39c` (6/10, after FLAG689=1),
  `0x080bcee8` / `0x080bcf29` (6/11, after SETVAR var183/184=0), `0x080be3c7` /
  `0x080be408` (6/12, after SETVAR var185/186=0), `0x080becc9` (6/13, after SETVAR
  var187/188=0).
- SEEDS via CALL `0x084aaf77` at `0x080bcffa` (6/11), `0x084aaf94` at `0x080bd025`
  (6/11); via CALL `0x084ab08c` at `0x080c170c` (6/15), `0x080c261f` (6/16),
  `0x080c2fce` (6/17), `0x080c6029` (6/19).

Per-pickup state lives in **byte vars** (var177, var183–188 set to 0/2 before the
CALL) and/or interaction records, not script flags — and byte vars are not
client-visible (the client reads only the flag array, loves, VAR79, VAR118). The
specific pickup (entrance tree vs parakeet gang vs mushrooms) cannot be distinguished
statically from the shared routine alone. **All three unresolvable statically**
(do not guess from names/notes; live capture would be needed to map a pickup to its
byte-var/interaction slot, and even then it is not a flag).

Direct (non-shared) grant sites ROM-wide for reference: SEEDS `0x080548f5` (1.4),
`0x08088c04` (4.2), `0x08098a27` (4.14), `0x080daf5d` (10.10); ACORNS `0x080548ff`
(1.4), `0x08059fbe` (2.3), `0x0806778f` (2.15). **None in scene 6.**

### 4.3 The 6/1 (entrance room) check

6/1 has **no** direct acorn-grant CALL. Its word-menu handlers are at `0x080b2500` /
`0x080b2554` / `0x080b257a` (MENU [1,2,3,4], SWITCH n=4). Menu 1 targets:
`0x080b259b` (item 1 Hamha → CALL `0x084ad5f5` display), `0x080b261f` (item 2 Hif-hif
→ CALL `0x084ad6a0` display), `0x080b2683` (item 3 **Tack-Q** → CALL `0x084ad8bc`
display), `0x080b26ec` (item 4 Digdig → CALL `0x084ae8c1` display) — all four are
word-use displays, no grants. Menu 3's item 3 (Tack-Q) at `0x080b2697` calls 6/1
subroutines (`0x080b27ec`, `0x080b27bf`, `0x080b2734`) that are dialogue (texts
`0x084978c8`–`0x08497a58`: the inventor's wife scolding him to come home) — again no
grant. So the "Entrance Acorn (Tack-Q the tree)" pickup is not granted anywhere in
6/1; the tree must be in another room (6/10–6/13 hold the acorn CALLs) or via an
interaction record. Either way, no flag distinguishes it.

### 4.4 Parakeet / mushroom text anchors

6/7 texts name the parakeet gang ("Er!?! That bad parakeet gang!" `0x0849af41`; "The
parakeet gang has flown away…" `0x0849b102`; "…Or so you thought! The parakeets have
stolen it!" `0x0849b016`) and the monkey medicine quest ("Oo! [fc 2b]! Make monkey
better!" `0x0849af23`). 6/11 text: "The parakeet gang scared you off!" (`0x0849b0e0`).
A scene-6 text grep for `mushroom`, `acorn`, `slingshot` found **zero** hits — the
acorn/seed/slingshot pickups have no dialogue naming them; they are silent grants via
the shared routines. That strengthens the unresolvable verdict: there is no text
anchor to tie a backlog name to a handler either.

---

## 5. Word lessons in Wild Woods

10 VAR118 sites, all with scene-6 roots. **No lesson has a traced VAR/flag gate beyond
its room-entry/dispatch context and its own already-known check.** Each lesson is a
small subroutine (5–7 commands) guarded only by the word's own learned flag,
**flag = word_id + 70** (set by `Ham_ApplyPendingLearnedWord` `0x080d01c4`, which sets
flag `word_id + 0x46` — consistent with pass 1). The standard shape is:
`BRFLAG flag<word+70> sense=1 → <skip>` → CALL `0x084aadf7` →
  `FLAG233=1` → NATIVE `0x0804cef5` → `FLAG233=1` → `VAR118=<id>` → CALL `0x080d01c4`
  (apply word) → SETVAR var9=<id> → TEXT `0x0846c67d` "You learned / [word ff]!".

| Word | ID | Room / site | Fragment start | Already-known flag | Notes |
|---|---|---|---|---|---|
| Hulahula | 51 | 6/1, `0x080b277a` | `0x080b2765` | FLAG121 | SETVAR var41=2 before learning; called from 6/1 handler chain (op 0x02 at `0x080b2761`) |
| Wake-Q | 58 | 6/6, `0x080b5b36` | `0x080b5b25` | FLAG128 | **Coupled to the sel-17 award tail** (CALLed at `0x080b5981`, just before the award CALL at `0x080b5986`); skip if known (`→ 0x080b5b5f`) |
| Bye-Q | 29 | 6/8, `0x080b8fe9` | `0x080b8fcf` | FLAG99 | Fragment: `FLAG233=1`, `FLAG234=1`, NATIVE `0x0804cef5`, CALL `0x084aadf7`, `VAR118=29` |
| Vast-T | 38 | 6/9, `0x080ba059` | `0x080b9f47` (award) | FLAG108 | **Coupled to the sel-16 award tail**: after `FLAG258=0` at `0x080ba02b`, BRFLAG flag108 → `0x080ba097` skips the lesson; SETVAR var41=3 at `0x080b9fef` |
| Clingie | 40 | 6/12, `0x080be43f` | `0x080be425` | FLAG110 | **Shared subroutine** — referrer `0x080be41d` (op 0x11) has roots 6.6, 6.7, 6.11–6.19, 9.1, i.e. the lesson is CALLed from many rooms, not tied to one room's dispatch. Texts: "Bog teach special skill!" (`0x0849cc44`); "[fa 28] let's you swing from vine to vine and travel around like a monkey!" |
| Wait-Q | 70 | 6/13, `0x080beffd` | `0x080befe7` | FLAG140 | Chained with Hamscope (below) |
| Hamscope | 41 | 6/13, `0x080bf056` | `0x080bf040` | FLAG111 | Reached from the Wait-Q fragment: BRFLAG flag140 → `0x080bf03f` (if Wait-Q already known, fall through to Hamscope). So 6/13 teaches Wait-Q then Hamscope in sequence |
| Thank-Q | 42 | 6/15, `0x080c1b71` | `0x080c1b5b` | FLAG112 | Referrer SETVAR var176=2 at `0x080c1b52` (6/15) |
| Might-T | 39 | 6/18, `0x080c566f` | `0x080c5655` | FLAG109 | Referrer CALL `0x084b7d57` (6/18) |
| Hampact | 43 | 6/19, `0x080c651f` | `0x080c6509` | FLAG113 | Referrer CALL `0x084ad0d3` (6/19) |

**Gates — what was established and what was not.** The fragment-local facts above are
traced: each lesson is guarded only by its own learned flag. No VAR threshold, no
story flag, no area flag gates any lesson fragment. Per-lesson *dispatch* gates (which
room menu/NPC reaches the fragment) are NOT fully established: the gates-only
reverse-BFS for all 10 VAR118 sites + VAR79=17 returned NO PATH in every case
(reverse-BFS budget exhausted through shared-code fan-in), so the report gives only
the fragment-local facts + the room dispatch context already traced (§1, §3).
**Do not invent gates.** Room-level context that IS traced: 6/9's VAR61 chain gates the
award that precedes Vast-T; 6/6's VAR140/FLAG173 chain precedes Wake-Q; 6/13's
Wait-Q→Hamscope chaining is traced; Clingie is a shared subroutine.

Word-name references used: 1 Hamha, 2 Hif-hif, 3 Tack-Q, 4 Digdig, 10 Lookie,
19 Blash-T, 26 Minglie (Play), 27 Koochi-Q (Pretty), 29 Bye-Q, 38 Vast-T, 39 Might-T,
40 Clingie, 41 Hamscope, 42 Thank-Q, 43 Hampact, 45 Bluhoo, 48 Heyhoo, 51 Hulahula,
58 Wake-Q, 61 Putput, 70 Wait-Q.

---

## 6. Hula Island connection

**Not established — no Hula route found in scene 6.**

- There is no Hula scene. Scenes are 0 stub, 1 Clubhouse, 2 Sunny, 3 Fun, 4 Sandy,
  5 Boo, 6 Wild, 7 Spat, 8 stub, 9 Boutique, 10 world map. Hula Island is NOT a
  world-map destination (only 7 destinations, cursor 1–7).
- The only Wild Woods exits are: world map (scene 10), Spat Tower (scene 7, from 6/6),
  Sunny Peak 2/6 (scene 2, from 6/17 via Bluhoo), Boutique (scene 9, from 6/15 /
  exit menu), scene 0 (shared code), scene 7 from 6/19 shared code (context
  unestablished). None leads to Hula.
- Scene-6 text grep (keywords hula / boat / sea / dock / sail / ship / island / ocean)
  found only: "were you able to reach the treasure island?" (TEXT `0x08498c59`,
  roots 6.5 — the Sandy Bay treasure island, not Hula) and the 6/18 friendship line.
- **Hulahula (word 51) is taught in 6/1** — a suggestive name link only, NOT a route;
  do not claim it. The lesson fragment (`0x080b2765`) has no travel code after it.
- Per pass 2, Hula is most likely reached on foot from Sandy Bay (sea/boat) or as a
  subscene of another scene — still open. Nothing in scene 6 advances that question.

---

## 7. Other single-write flags in scene 6

Full-ROM raw scan (op 0x46 byte pattern), `=1` sites and `=0` sites both counted.
All of the following have exactly one raw `=1` site and zero `=0` sites — they meet
the single-write/never-cleared bar. **Meaning is unestablished for all of them unless
noted; do not assign them to backlog locations without a handler/text link.**

| Flag | `=1` site | Room | Meaning (if known) |
|---|---|---|---|
| FLAG194 | `0x080b43c8` | 6/5 | Star Key (`locations.json`; sole `=1`) |
| FLAG196 | `0x080b57c5` | 6/6 | **Slingshot** (§2.2) |
| FLAG199 | `0x080b4651` | 6/5 | Pooie Earrings Recipe (`locations.json`) |
| FLAG328 | `0x080c555c` | 6/18 | — |
| FLAG390 | `0x080c103e` | 6/14 | **Spat Tower pending unlock** (§2.5) |
| FLAG410 | `0x080bae3d` | 6/9 | — |
| FLAG411 | `0x080c17c9` | 6/15 | — |
| FLAG412 | `0x080c071b` | 6/14 | — (inside the 12-item-menu target fragment at `0x080c0709`) |
| FLAG424 | `0x080ba52c` | 6/9 | — |
| FLAG428 | `0x080c31ad` | 6/17 | — |
| FLAG443 | `0x080b4411` | 6/5 | — |
| FLAG444 | `0x080b462b` | 6/5 | — |
| FLAG467 | `0x080b540a` | 6/6 | — |

Multi-write / shared / toggled — **do NOT use** as resolution flags:
FLAG172 (2× `=1`: `0x080ba528` 6/9, `0x080c1072` 6/14), FLAG195 (1× `=1` + cleared
in the Slingshot grant), FLAG197 (1× `=1` + `=0` at `0x080c503a`), FLAG200 (1× `=1` +
`=0` at `0x080b57c1`), FLAG234/233/258 (many writes), FLAG413 (`=1` at `0x080c0f67`
in the FLAG390 fragment, `=0` at `0x080c1076`), FLAG414/415 (6/2, set+cleared),
FLAG417–421 (6/6 stage flags, multiple), FLAG421 (5× `=1`), FLAG436 (`=1` and `=0`),
FLAG684 (28 raw sites, toggle), FLAG685/689/690/696 (many sites), FLAG708 (6/2,
set+cleared), FLAG672–679/683–690 (many, incl. 7/1 Spat flags 672–677/683 and 6/7
FLAG672/688 reads), FLAG400 (`=1` at `0x080ca9f8`, shared/scene-7 region),
FLAG401 (`0x080dc46c`), FLAG23 (6/7 + `0x080c5a11`), FLAG3/16 (routine clears/sets).
FLAG445 has 11 raw hits (10 in data at `0x086b...` with val=2) — only `0x080b457b`
is a real walker site.

Other item flags already in `locations.json` (verified sole `=1` where stated):
FLAG194 (Star Key, 6/5), FLAG199 (Pooie Earrings Recipe, 6/5), FLAG195 (Rubber Band,
6/2 — consumed, see §2.1), FLAG197 (Medicine Fruit, 6/11 — cleared at `0x080c503a`
in the 6/18 award path, so it also fails never-cleared; `locations.json` already
records it).

---

## 8. Open items / needs live verification

1. **FLAG390 fragment entry** — the biggest open item. The Spat-costume cutscene
   (`0x080c0f60`–`0x080c1042`) that sets the sole Spat Tower unlock flag has no
   script/data referrer anywhere in the ROM. Next steps: Ghidra-decompile the 6/14
   callback list (`0x080c13d0`, count 20 native function pointers); live-verify what
   triggers the Spat-costume cutscene in 6/14 (the beehive/Spat area).
2. **Sel-17 (6/6) exact entry selector** — award site, caller chain, VAR140=4
   precondition and Wake-Q coupling are traced; the exact dispatch selector that
   reaches the `0x080b5900` fragment is not pinned. The inventor-and-wife identity
   rests on text `0x08499e26`; live confirmation would settle it.
3. **Forked Branch word** — Hif-hif (menu item 2) vs Heyhoo (`locations.json` req).
   The only FLAG200 grant is via the 4-item menu; the 12-item menu containing Heyhoo
   does not grant it. Live verification needed; do not silently "correct"
   `locations.json`.
4. **Per-lesson dispatch gates** — fragment-local gates are established (own learned
   flag only); room-level dispatch gates are not fully traced (rev-BFS exhausted).
   Fragment-start + referrer analysis per lesson is in §5; a larger-budget or
   room-restricted rev-BFS could still be run.
5. **Acorn/seed pickup mapping** — the 7+ shared acorn/seed CALLs across 6/10–6/13,
   6/15–6/17, 6/19 cannot be matched to the two named backlog acorns or the
   Mushroom Seeds by any static means (no flags, no text anchors, per-site state is
   byte vars). Live capture (which tile/NPC, which byte var changes) is the only way
   to map them — and even then they are not flags, so they stay unreportable unless
   a client-visible mechanism is found.
6. **6/19 LOAD scene 7 at `0x080c6f18`** (shared code) — context not established.
7. **6/13 entry tail** — the linear tail after CALL `0x080bf8cd` is presumed dead
   padding; the loop is reached by tail-call. Minor caveat.
8. **6/7 identity** — minigame-ish room (parakeet chase / medicine quest); the exact
   minigame and FLAG23's role are not established.
9. **FLAG328/410/411/412/424/428/443/444/467 meanings** — single-write/never-cleared
   but unassigned. Worth a handler/text link pass before any use.

## 9. Method notes

- Walker (`hamtools.events.walk`) + raw-byte scans (op 0x46 pattern over the whole
  ROM) + reverse-BFS from goal sites + fragment walk-backs with predecessor maps.
  `bisect_right` for next-command lookup (linear scan is O(n²) and hangs on 98,214
  commands). Op 0x1c native targets have the Thumb bit set — mask with `& ~1` when
  comparing. Forward BFS from room entries explodes through shared code (budget 8000
  insufficient); reverse-BFS from the goal works for short paths but exhausts budget
  (~20000) through shared-code fan-in for lesson paths — worked around with
  fragment-start + referrer analysis.
- `rev_bfs` in `g7_c.py` returns paths goal→start (extra `reversed()`) — read them
  bottom-up.
- A VM replacement during this pass wiped `/tmp` (outputs `g7a.txt`–`g7j.txt` lost);
  scripts `g7_a.py`–`g7_j.py` survive in `~/workspace/hamtaro/` and are re-runnable.
  No emulator state was involved (static pass), so no savestate recovery applied.
- Reference reports: `~/workspace/hamtaro/funland_static_2026-11-05.md`,
  `~/workspace/hamtaro/ghidra_pass_2026-11-05.md`,
  `~/workspace/hamtaro/ghidra_pass2_2026-11-05.md`.
- Data consulted: `Archipelago/worlds/hamham_heartbreak/data/locations.json`
  (Wild Woods ids 640–650), `data/words.json` (86 words), `data/couples.json`
  (12 AP couples), `docs/backlog-overworld-tracing.md`.
