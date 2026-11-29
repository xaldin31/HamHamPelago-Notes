# Love Shot (FLAG202) trigger — Clubhouse 1/2 Boss menu (static trace, 2026-11-07)

**Verdict in one line:** The Love Shot is granted in the **Clubhouse Boss room
(scene 1, subscene 2)**, not in Sunny Peak: X the Boss (ent 19, tile (17,7))
with **VAR209 exactly 1** and FLAG202=0, select **Chukchuk (word 28)** from the
6-item Boss menu (sets FLAG441), X the Boss again and select **Hamteam
(word 15)** from the 8-item menu — the Harmony cutscene plays and sets
**FLAG202=1 at `0x08053066`**. The two words must already be known. And:
**FLAG202 is NOT a confirmed script-level prerequisite for the final fight**
— no FLAG202/item-44 read exists on the VAR430==4 defeat path, the
final-fight cutscene, or the defeat fragment; it is a strong inference only
(story + the dispatcher's phase cap), conditional on VAR99 during the fight.

Static only. No emulator, BizHawk, live game state, savestates, ROM file, or
repo were touched. Base ROM `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`
(local testing only). hamtools `g11_lib.py` + Capstone Thumb disassembly.
Probes: `ls_a.py` … `ls_l.py` in `~/workspace/hamtaro/`.

## 0. Corrections to the prior record (read first)

1. **The room is the Clubhouse (scene 1/2), NOT Sunny Peak scene 2.** The
   var209 report's "Sunny Peak, scene 2" label for the FLAG202 writer
   (`0x08053066`) is wrong. The scene descriptor table (`0x08466944` + sc*4;
   scene 1 array `0x08466990`) lists 1/2 entry `0x08052900`, roomdata
   `0x080534c0` — the Clubhouse Boss room, already mapped in
   `clubhouse_boss_report.md` (§5). The fragment `0x08052fc0` sits inside
   1/2's code.
2. **The world-map detour is cursor 1 (Clubhouse), NOT cursor 2 (Sunny
   Peak).** The pickup note's "7/1 SEL=1 → world map → cursor 2 Sunny Peak"
   is wrong for this detour. World-map cursor 1 → LOAD scene 1 → 1/0 router
   (VAR15==1 → RELOAD 1) → Clubhouse 1/1 → sel-2 tile → 1/2. (Cursor 2 is
   Sunny Peak; the Love Shot is not there.)
3. **VAR209 must be EXACTLY 1.** The Love Shot menus open only when
   `VAR209==1` (7/3 intro done) AND `FLAG202==0`. At VAR209==0 (before the
   intro) or VAR209>=2 (after the phase-2 advance) the Boss gives only the
   plain 4-item menu and the chain is unreachable. The detour must therefore
   happen **between the 7/3 intro cutscene (VAR209 0→1) and the phase-2
   advance (VAR209 1→2)** — not before entering 7/3, and not after reaching
   VAR209=2.

## 1. Room identification — Clubhouse 1/2 (Boss room)

| item | value |
|---|---|
| Room | **Clubhouse scene 1, subscene 2 (1/2, Boss room)** |
| Entry script | `0x08052900` (descriptor array `0x08466990` + 2×16; `ls_e.py`, `ls_f.py`) |
| Roomdata | `0x080534c0` (21-entry u32 pointer table — entity behaviour routines) |
| Attr blob | `0x08246768` → 2304 bytes = 1152 u16 = **24 rows × 48 cols** (clubhouse report §5.2) |
| Main loop | `0x0805290a` (OP05, PLAYERLOOP, OP41 → VAR96; BR var96==4/2/3/5; SWITCH n=4) |
| Entry setup | CALL `0x080530e1` (**FLAG396=0, FLAG686=0, SETVAR var41=0** — per-visit clears), CALL `0x080530ee` (attr install op 0x07, SETVAR var40=2, FLAG3=0) |

**Tiles:** the ONLY selector in the 1/2 attr map is **Tile-A sel 2, a 4×3
block at rows 19–22, cols 33–35** — the door back to 1/1 (step on + hold
Right → `0x08052a30` → RELOAD 1 → 1/1, spawn tile (31,18)). There is **no
tile that opens the Boss menu**.

**NPCs (op 0x0f PLACE, script range; clubhouse report §5.1):** ent 26 (0,16),
ent 27 (7,16), ent 28 (13,16), ent 29 (19,16) — background hamsters;
ent 30 (25,20); **ent 19 (the Boss) at (17,7)** (placed twice, `0x08053345`
and `0x080533ba`; PLACE bytes `0f 13 01 72 8c 00 00 00 38 00 …` — y=0x38=56
= 7×8, x=0x8c=140); ent 10 (31,19), ent 13 (35,20) — Hamtaro/Bijou.
RECORDS ops in 1/2 (`0x080531b7`, `0x080531d1`) have `recl_src=0` — **no NPC
records**; NPCs come from the roomdata collection + PLACE ops.

**How the Boss produces SEL=3 (proven, not asserted):** the FLAG387 routine
(`0x08052bab`, Boss case 1) is reachable ONLY from the case-3 handler's
menus (`0x08052a8b` → `0x08052adf`/`0x08052b06`/`0x08052b3d` → item 1) —
no other main-loop SWITCH target leads to it (`ls_d.py` command listing).
The 2026-11-05 live test (X Boss → word menu → Hamha item 1 → FLAG387=1
→ FLAG67) therefore proves X-ing the Boss dispatches to main-loop case 3
(`0x08052a8b`, SWITCH n=4 target[2], 1-based). The Boss is the only
menu-opening interactable in the room.

**Selector mechanics (why the BRs don't pre-empt the SWITCH):** OP41 writes
the **walk-on (underfoot tile)** selector into VAR96; the BRs
(var96==2/3/4/5) handle walk-on triggers (door/award/lesson/exit menu).
The X-press interaction writes the **faced NPC/tile's SEL** into the
selector cell `0x03001fac`, which the SWITCH dispatches on (1-based).
Standing adjacent to the Boss and pressing X leaves VAR96=0 (no tile SEL
underfoot), so the BRs fall through and the SWITCH takes SEL=3 → case 3.
Same shape in 7/1 (SEL=4 tiles + X → word menu) and 7/3 (SEL=3 → intro).

**Route in from the world map:** world map **cursor 1** → X → LOAD scene 1
→ 1/0 router (`0x0804ee48`: VAR15==1 → RELOAD 1) → **1/1** → sel-2 tile
**(row 17, col 27)** + hold Right → RELOAD 2 → **1/2** (spawn tile
(25,14); WORDVAR[36]=200, [37]=112). Walk to the Boss at (17,7), face it
(north side, e.g. feet (17,8) facing north), press X.

## 2. The trigger chain — full command path to FLAG202=1

Main-loop dispatch in 1/2 (`0x0805290a`): SWITCH n=4 targets
[`0x08052a09`, `0x08052a30`, `0x08052a8b`, `0x08052b74`] = SEL 1, 2, 3, 4.
Case 3 handler `0x08052a8b` (`ls_d.py`):

```
0x08052a8b: BR var209==1 -> 0x08052a9a
            ; VAR209!=1: JMP 0x08052aa2 (fall-through menu, §3)
0x08052a9a: BRFLAG flag202 sense=0 -> 0x08052b06
            ; FLAG202==1: fall through to 0x08052aa2
0x08052b06: BRFLAG flag441 sense=1 -> 0x08052b3d   ; 8-item menu
            ; FLAG441==0: 6-item menu below
            OP45, MENU count=6 items=[1,2,3,4,28,0] items@0x08053489 pred@0x08053498
            SWITCH n=6 targets=[0x08052bab, 0x08052d7f, 0x08052de2,
                                0x08052e41, 0x08052e80, 0x080530d7]
0x08052b3d: OP45, MENU count=8 items=[1,2,3,4,28,0,15,0] items@0x0805348f pred@0x080534a4
            SWITCH n=8 targets=[0x08052bab, 0x08052d7f, 0x08052de2, 0x08052e41,
                                0x08052e80, 0x080530d7, 0x08052ef6, 0x080530d7]
```

Menu predicates (`ls_g.py` + `ls_f.py` raw reads): `0x1a00` = always;
`0x3eNN` = FLAG NN set; `0x5eNN` = FLAG NN clear. 6-item preds
[`0x1a00`×4, `0x3e62` (FLAG98), `0x5e62` (NOT FLAG98)]; 8-item preds add
`0x3e55` (FLAG85), `0x5e55` (NOT FLAG85). So slot 5 = **Chukchuk (word
28)** iff FLAG98 set, else slot 6 = blank (word 0); slot 7 = **Hamteam
(word 15)** iff FLAG85 set, else slot 8 = blank. The SWITCH index is the
**slot index** (1-based over the full items array, hidden slots included):
the word-0 slots have their own targets (`0x080530d7` = blank handler:
CALL `0x0805ec0c`, JMP main loop) — with displayed-position indexing the
blank row would misroute into a real handler, so slot indexing is the only
self-consistent reading. **Live check:** on confirming Hamteam, watch pc —
expect `0x08052ef6`; if pc goes to `0x080530d7` instead, the index is
displayed-based and this trace's slot mapping must be revisited (see §7).

### Step 1 — Chukchuk (word 28) → FLAG441=1

First Boss visit (VAR209==1, FLAG202==0, FLAG441==0): the **6-item menu**
opens. Select **Chukchuk (displayed position 5)** → SWITCH target[4] →
`0x08052e80` (`ls_d.py`, `ls_g.py`):

```
0x08052e80: SETWORDVAR var34=184, var35=64, var36=224, var37=64
            SETVAR var225=2, var226=2
            CALL 0x084acb3c, CALL 0x084af436, CALL 0x0805346f, CALL 0x084ac612
            CALL 0x084b39c3, TEXT 0x0847010b, CALL 0x084b4571, TEXT 0x08470151
            CALL 0x084b39c3, TEXT 0x0847019c
0x08052ee8: FLAG441=1
0x08052eec: FLAG396=1
            op 0x3d, JMP 0x0805290a (main loop)
```

No BR gates at the fragment start. Dialogue (decoded ASCII, `ls_g.py`):
"Hhhhh, don't say things like that! Has Spat really that strong? Yes…
He has a mega robot! Clankety clunk, away we were sent… Hmm, that is
troubling. I wonder… What did you say? Do you know what that is?
Harmony?" — the Harmony hook. FLAG441 is set **only here** (sole writer
ROM-wide, `ls_g.py`).

### Step 2 — Hamteam (word 15) → Harmony cutscene → FLAG202=1

X the Boss again (same gates, now FLAG441==1): the **8-item menu** opens.
Select **Hamteam (displayed position 7)** → SWITCH target[6] →
`0x08052ef6`, which falls through into `0x08052f00` (`ls_c.py` linear
decode confirms the fall-through — no terminal between):

```
0x08052ef6: SETWORDVAR var34=184, var35=64
0x08052f00: SETWORDVAR var36=224, var37=64, SETVAR var225=2, var226=2
            CALL 0x084acb3c, CALL 0x084af080, CALL 0x0805346f
0x08052f21: BRFLAG flag396 sense=1 -> 0x08052f32   ; skip one anim if already shown this visit
            TEXT 0x084701b8, TEXT 0x084701c9, TEXT 0x084701e5, TEXT 0x08470210
              ; "What did you say? Do you know what that is? Harmony?
              ;  Why, yes! That's what we can do! Let me see your [..]
              ;  for a sec."
0x08052f75: SETVAR var121=0, FLAG258=1, NATIVE 0x0804a8c5, CALL 0x080d0fb0
              ; award presentation (var121=0: no couple award, item award)
            NATIVE 0x0804a915, FLAG258=0, SETVAR var41=3
            CALL 0x080530ee, CALL 0x084b39c3, TEXT 0x08470259, CALL 0x084a9ff2
              ; "Yes! This will work! Harmony, Harmony, a la la la laaaaa."
            CALL 0x084aa08c
0x08052fc0: CALL 0x0805343e, animation ops, CALL 0x084b1c43
0x08053042: SETVAR var9=48, TEXT 0x0846c644   ; "You got [Love Shot]!" template
0x08053066: FLAG202=1                          ; <-- the Love Shot item flag
            CALL 0x084b39c3, TEXT 0x0847029d   ; pep talk: "This is filled
              ; with what Spat dreads most… will soak him with love…
              ; I know you can do it. You're almost done…"
            CALL 0x084b4571, TEXT 0x08470327   ; "Grrrrr, I've had it with
              ; him! Let's give Spat more than he can handle."
0x080530b2: FLAG396=1
0x080530b6: FLAG685=1
0x080530bb: JMP 0x0805290a (main loop)
```

FLAG202=1 has exactly **one** code writer ROM-wide (`0x08053066`,
re-confirmed `ls_a.py`). The fragment is entered only by fall-through
from `0x08052fbb` (no u32 refs to `0x08052fc0` exist) as the tail of the
Hamteam chain above.

## 3. Gates — what must already be true

| gate | site | live status in this save | blocks? |
|---|---|---|---|
| **VAR209 == 1 exactly** (op 0x30 equality) | `0x08052a8b` | **NO — VAR209=0** (7/1 baseline). Must do the 7/3 SEL=3 intro first, and must NOT advance to VAR209=2 before the detour | **YES — the window** |
| **FLAG202 == 0** | `0x08052a9a` | YES — FLAG202=0 live | no |
| **Chukchuk known (FLAG98=1)** — slot 5 shown iff FLAG98 | menu pred `0x3e62` | **UNKNOWN — live check needed** (byte `0x0300217C` mask `0x04`) | **YES if unlearned** (slot hidden; chain cannot start) |
| **Hamteam known (FLAG85=1)** — slot 7 shown iff FLAG85 | menu pred `0x3e55` | **UNKNOWN — live check needed** (byte `0x0300217A` mask `0x20`) | **YES if unlearned** (slot hidden; chain cannot finish) |
| FLAG441==1 (for the 8-item menu) | `0x08052b06` | NO initially — set by step 1 (sole writer `0x08052ee8`) | no (earned in-chain) |
| VAR123 >= 3 | `0x08052aa2` fall-through only | YES — VAR123=4 (Lovedove prologue) | no (not on the Love Shot path) |
| FLAG680 / FLAG685 | `0x08052aa2` fall-through only | FLAG685 unknown; FLAG680=0 expected (cleared on 7/3 entry; set in 1/1 cutscene branch `0x0804fa04` only) | no (not on the Love Shot path) |
| VAR56 | `0x08052aa2` fall-through only | 1 or 2 expected (Clubhouse chain) | no (not on the Love Shot path; only gates the FLAG387 path, already done) |

The fall-through at `0x08052aa2` (VAR209!=1 or FLAG202==1) leads only to
the plain **4-item menu** (`0x08052adf`/`0x080529e2`, items [1,2,3,4] →
targets [`0x08052bab`, `0x08052d7f`, `0x08052de2`, `0x08052e41`]) — the
FLAG387/Sandy dialogue (item 1) and three other Boss dialogues. None of
them touches FLAG202. So **outside the VAR209==1 window the Love Shot is
simply not offered**; there is no error message, just the ordinary menu.

Flag/var addresses (computed, verified programmatically `ls_k.py` —
flag = `0x03002170 + (f>>3)`, mask = `1 << (f&7)`; var = `0x02003990 + v`):

| value | address | notes |
|---|---|---|
| FLAG202 | `0x03002189` mask `0x04` | the item flag (item 44 → flag 0x9e+44) |
| FLAG441 | `0x030021A7` mask `0x02` | Chukchuk-step marker; sole writer `0x08052ee8` |
| FLAG396 | `0x030021A1` mask `0x10` | per-visit "Boss dialogue shown"; cleared on 1/2 entry (`0x080530e1`) |
| FLAG685 | `0x030021C5` mask `0x20` | set by the Love Shot tail (`0x080530b6`); many other writers ROM-wide |
| FLAG680 | `0x030021C5` mask `0x01` | 7/3 fight-path gate; cleared on 7/3 entry |
| FLAG686 | `0x030021C5` mask `0x40` | per-visit; cleared on 1/2 entry |
| FLAG98 (Chukchuk) | `0x0300217C` mask `0x04` | words.json agrees |
| FLAG85 (Hamteam) | `0x0300217A` mask `0x20` | words.json agrees |
| FLAG387 / FLAG67 | `0x030021A0`/`0x03002178` mask `0x08` | Sandy unlock (already done; clubhouse report) |
| VAR209 | `0x02003A61` | must read exactly 1 |
| VAR99 | `0x020039F3` | fight-phase var (see §4) |
| VAR429 / VAR430 | `0x02003B3D` / `0x02003B3E` | phase vars |
| VAR123 | `0x02003A0B` | live 4 |
| VAR56 | `0x020039C8` | Clubhouse quest var |

## 4. Does the final fight actually need the Love Shot? — NO, not confirmed

**Short answer: the Love Shot is a strong inference, NOT a confirmed
script-level prerequisite.** The fight can, on the script as written,
reach the defeat cutscene without FLAG202 — subject to one live condition
(VAR99, below).

### 4.1 Every FLAG202 read in the ROM (BRFLAG census, `ls_g.py`)

Exactly **8 sites** ROM-wide; only 3 are in Spat Tower:

| site | context | effect of FLAG202==0 |
|---|---|---|
| `0x0804f4c6` | 1/1 case-9 menu (VAR209==1) | item 1 goes to the plain menu instead of `0x0805033a` (a position-setting dialogue fragment) |
| `0x08051737` | 1/1 handler (VAR209==1) | skips FLAG680=1 + FLAG686=1 (an arming fragment) |
| `0x080525cd` | 1/1 fragment (var198/var61 gates) | skips a JNE (`0x08020769` → `0x080525ee`) + TEXT `0x0846f792` |
| `0x08052a9a` | **1/2 Boss menu gate** | 6/8-item menus never open (§2) |
| `0x08053375` | 1/2 Boss gate subroutine (`0x08053336`, ends RET `0x08053408`) | takes the FLAG685/FLAG680/VAR123/VAR56 gate chain instead of converging directly — menu-variant logic only |
| `0x080cab75` | **7/3 wait handler** (FLAG672 path) | skips **one op 0x10** (cosmetic animation/sound step), then continues identically |
| `0x080cad69` | **7/3 VAR430 dispatcher**, general entry | **phase cap** — see §4.2 |
| `0x080cb5b4` | dispatcher prologue (CALLed from `0x080cad64`) | skips **one op 0x10** (cosmetic), then RET |

### 4.2 The dispatcher — where FLAG202 does and does not bite

Dispatcher `0x080cad64` (var209 report §3.2, re-verified `ls_h.py`):

```
0x080cad64: CALL 0x080cb5b4            ; prologue: FLAG202==0 skips one op 0x10 only
0x080cad69: BRFLAG flag202 sense=0 -> 0x080cad85
0x080cad71: BR var209==2 -> 0x080cadb2
0x080cad7b: JMP 0x080cad94
0x080cad80: JMP 0x080cada3              ; <-- defeat entry (from wait handler 0x080cabbe)
0x080cad85: BR var429==0 -> 0x080ca2bb   ; FLAG202==0: replay =1 tail, else var430=2
0x080cad8f: SETVAR var430=2, TERM
0x080cad94: BR var429==0 -> 0x080ca3dc   ; FLAG202==1, VAR209!=2: =3 tail, else var430=3
0x080cad9e: SETVAR var430=3, TERM
0x080cada3: BR var429==0 -> 0x080ca5b7   ; defeat cutscene, else var430=4
0x080cadad: SETVAR var430=4, TERM
0x080cadb2: BR var429==0 -> 0x080c9a88   ; VAR209==2: main loop, else var430=1
0x080cadc3: SETVAR var430=1, TERM
```

- Via the **general entry** (`0x080cad64`, from wait handler `0x080cabd2`),
  FLAG202==0 caps the phase at **VAR430=2** (or replays the VAR209=1 tail).
  VAR430=3 and VAR430=4 are unreachable from this entry without FLAG202.
- Via the **defeat entry** (`0x080cad80`, from wait handler `0x080cabbe`
  when VAR209>=2 AND VAR99!=0 AND VAR96==1), **FLAG202 is never tested**:
  VAR429==0 jumps straight to the defeat cutscene `0x080ca5b7`, VAR429!=0
  records VAR430=4. The SEL=1 handler sets VAR429=1 before yielding at
  OP05, so the normal flow records VAR430=4 and the resumed handler
  dispatches to the defeat cutscene.

### 4.3 No FLAG202 / item-44 read in the fight itself

- **VAR430==4 cutscene `0x080ca5b7`–`0x080ca801`:** only BRs are the
  `BR var96==0 → 0x080ca5fd` wait loop and the `BRFLAG flag679` wait loop
  (`ls_h.py`). Its 6 NATIVE calls are entity/animation helpers
  (`0x0804ab25`, `0x08030b65`, `0x08030bb5`×2, `0x0804abcd`,
  `0x0803cfe1`). No FLAG202 read, no op-0x23 record, no item check.
- **Defeat fragment `0x080ca801`–`0x080ca93c`:** the single op-0x23
  (`0x080ca847` → record `0x080574f2`) tests **FLAG233 only** (predicate
  words `0x5ee9`/`0x3ee9`; no `0x3eca`/`0x5eca` flag-202 predicate anywhere
  in the record) — it is the FLAG233-gated effect right after the word-64
  lesson, not an item check. No FLAG202 read in the fragment.
- **Wait-handler natives** (`0x0802db8d`, `0x080303b5`, `0x0802dd09`,
  `0x08049471`, `0x0802ded1`): literal scans (`ls_i.py`, `ls_j.py`, 300–500
  byte windows) found **no reference to the flag array
  (`0x03002170`–`0x030021d0`) or the FLAG202 byte (`0x03002189`)** in any
  of them. `0x080303b5` references only VAR96 (`0x020039F0`) — its win/lose
  result is computed from entity positions (0x68-byte records, offsets
  0x18/0x20), not from the item. Caveat: the scans cover the natives'
  main bodies; a computed-address flag read outside the scanned windows
  cannot be excluded statically (see §7).
- **Item 44 vs FLAG202 are the same check:** items are flags (item N →
  flag 0x9e+N; item 44 → flag 202). There is no separate item-inventory
  array to read — every "has Love Shot" test in the ROM is a FLAG202 test,
  and the census above is exhaustive for script reads.

### 4.4 The one live condition: VAR99

The defeat entry (`0x080cad80`) requires **VAR99!=0** in the wait handler
(`BR var99==0 → 0x080cabc8`, `0x080cabaa`). After the VAR209=2 advance,
VAR99=0 (set by the =2 tail, `0x080ca59f` — the only script writer of
VAR99 in 7/3's range). VAR99 is **not stuck at 0**: it is written by native
engine code — function at `0x080398dc` (entry `0x080398dd`, called from
script at `0x080d2c05`, `0x080d40cb`, `0x080d415b`, `0x080d41a5`) ends with
`strb r0, [r4]` where r4 = VAR99 RAM (`0x020039F3`, literal at
`0x08039910`), value ∈ {0,1,2} computed from VAR401 + entity-record reads
(`ls_k.py`, `ls_l.py`). So the engine re-evaluates VAR99 during
interaction processing, and the wait handler's VAR99!=0 gate can open in
normal play. Whether VAR99 is nonzero **during the 7/3 fight specifically**
is a live observation (watch `0x020039F3` across SEL=1 → minigame).

**Conditional verdict:** FLAG202 is required **iff** VAR99==0 throughout
the fight's wait-handler evaluations (then the general entry caps the
phase at VAR430=2 and the fight stalls). If VAR99!=0 when the minigame is
won, the defeat route bypasses FLAG202 entirely and the fight completes
without the Love Shot. Either way, **getting FLAG202=1 first is the right
live plan** (it removes the phase-cap risk and is the game's intended
path) — but a FLAG202==0 negative control is now a legitimate experiment:
if VAR430 reaches 4 and the defeat plays without the Love Shot, the item
is definitively NOT required; if the fight stalls at VAR430=2, the cap is
confirmed live.

## 5. Lockout / one-shot hazards

- **No permanent lockout on the Love Shot itself.** FLAG396 and FLAG686
  are cleared on every 1/2 entry (`0x080530e1`); FLAG396=1 at the end of
  each Boss handler only marks "dialogue shown this visit". Re-entering
  1/2 resets it. FLAG685=1 (set by the Love Shot tail) only switches later
  Boss visits to the plain 4-item menu — after success, which is correct.
  FLAG441 has no clearer and no other writer; once set it stays set, so the
  8-item menu stays available until FLAG202 is obtained.
- **The real hazard is the VAR209 window (§0.3).** Advancing VAR209 to 2
  before the detour closes the Love Shot chain (Boss gives only the 4-item
  menu; no other path to FLAG202 exists — sole writer `0x08053066`). **Do
  not trigger the VAR430==3 phase advance before the detour.**
- **Do NOT replay SEL=3 in 7/3 at VAR209==2.** The SEL=3 intro handler
  (`0x080ca067`) has no VAR209/FLAG680 gate before the writer — replaying
  it sets **VAR209=1 again** (`0x080ca2b2`), undoing the phase-2 advance.
  (Static inference from the ungated handler; the entry setup does not
  remove the trigger. Live: avoid SEL=3 once VAR209==2.)
- **FLAG680 is cleared on every 7/3 entry** (entry CALL `0x080caf07`:
  FLAG680=0, FLAG685=0, FLAG687=0, FLAG681=0). After the Clubhouse detour,
  re-entering 7/3 at VAR209==1 leaves FLAG680=0, and the entry setup
  (`0x080ca41f`: op 0x17, OP05, OP35…) does **not** set it. The player must
  re-earn FLAG680 by re-triggering the SEL=3 intro (replay is safe at
  VAR209==1: it re-sets VAR209=1 and FLAG680=1 at `0x080ca2a3`) before
  SEL=1 will open the fight path. **Live check:** after re-entering 7/3,
  read FLAG680 (byte `0x030021C5` mask `0x01`); if 0, SEL=3 first.
- **Leaving 7/3 after the intro is possible two ways:** SEL=2 → CALL
  `0x084aa670` → SWITCH n=2 → `0x080c9d17` → CALL `0x080cb589` → **RELOAD 2
  → 7/2** (the other branch is a word menu); or the exit menu (walk onto a
  var96==4 tile → SWITCH n=4 → **LOAD 10 → world map**, or LOAD 7).
  Exact 7/3 tile/NPC coordinates for SEL=2 and the exit door were not
  pinned statically (same gap as var209 §7) — find them live with
  pos_overlay. From 7/2: SEL=1 → 7/1 (FLAG429 return tiles) → SEL=1 →
  world map (VAR209==4 → 5 on exit, `0x080c775b`).

## 6. Live procedure (for the VAR209 diff)

Preconditions: 7/1 entered (current checkpoint `spat-71-entrance`),
FLAG202=0, all area flags 64–70 set, FLAG390=0.

1. **7/1 → 7/2 → 7/3** (SEL=2 doors; see spat71_events §6.1/§6.2).
   Checkpoint `spat-73-entry` (VAR209=0, FLAG680=0).
2. **SEL=3 intro cutscene** → VAR209 0→1, FLAG680 0→1. Checkpoint
   `spat-73-var209-1`. **Do NOT advance to VAR209=2 yet.**
3. **Leave 7/3:** SEL=2 → RELOAD 2 → 7/2 → 7/1 → SEL=1 → world map
   (or exit menu → LOAD 10). Verify VAR209 still 1 on the world map.
4. **World map cursor 1 → Clubhouse 1/1** → sel-2 tile (row 17, col 27)
   + hold Right → **1/2** (verify VAR40=2, spawn ~(25,14)). Checkpoint
   `clubhouse-12-loveshot` (VAR209=1, FLAG202=0).
5. **Live word checks first:** read FLAG98 (`0x0300217C` mask `0x04`,
   Chukchuk) and FLAG85 (`0x0300217A` mask `0x20`, Hamteam). If either is
   0, STOP — the chain cannot run; find that word's lesson site first
   (do not guess; both are ordinary overworld lessons, sites untraced).
6. **X the Boss** (ent 19, tile (17,7); stand adjacent, e.g. feet (17,8)
   facing north). Expect a word menu. **Check the menu count:** 6-item
   = first visit (FLAG441==0); 8-item = FLAG441 already 1 (skip to step 8).
   If a 4-item menu opens instead, the gates failed — re-check VAR209==1
   and FLAG202==0 live, and report.
7. **6-item menu → select Chukchuk (position 5).** Watch pc →
   `0x08052e80`; FLAG441 0→1 (`0x030021A7` mask `0x02`); FLAG396 0→1.
   Boss dialogue (Spat's robot, Harmony hook) plays. Checkpoint
   `clubhouse-12-flag441`.
8. **X the Boss again → 8-item menu → select Hamteam (position 7).**
   Watch pc → `0x08052ef6` (if pc → `0x080530d7`, see §7 slot-index
   note). Harmony cutscene plays → **FLAG202 0→1** (`0x03002189` mask
   `0x04`, at `0x08053066`) → pep talk → FLAG396=1, FLAG685=1.
   Checkpoint `clubhouse-12-flag202`. **Save immediately.**
9. **Return:** 1/2 sel-2 door (rows 19–22, cols 33–35) + Right → 1/1 →
   south exit (sel-3 mat, row 36, cols 18–22) + Down → world map →
   cursor 7 → 7/1 → 7/2 → 7/3. On 7/3 re-entry, **read FLAG680** — expect
   0 (cleared); **re-trigger SEL=3** (intro replay, VAR209 stays 1,
   FLAG680→1), then proceed with the fight plan (var209 §6.3 steps 3–5).
   Watch VAR99 (`0x020039F3`) and VAR430 (`0x02003B3E`) across SEL=1.

RAM watch list for the run: VAR209 `0x02003A61`, FLAG202
`0x03002189`/0x04, FLAG441 `0x030021A7`/0x02, FLAG98 `0x0300217C`/0x04,
FLAG85 `0x0300217A`/0x20, FLAG680 `0x030021C5`/0x01, FLAG685
`0x030021C5`/0x20, VAR99 `0x020039F3`, VAR429 `0x02003B3D`, VAR430
`0x02003B3E`, VAR96 `0x020039F0`.

## 7. Open items / what this trace did NOT establish

- **Chukchuk / Hamteam learned status in this save.** Both words must be
  known; their live flags (FLAG98, FLAG85) were never read. If either is
  unlearned, its lesson site must be found first — neither site was traced
  here.
- **Menu SWITCH index: slot vs displayed position.** The slot-index
  reading (§2) rests on the word-0 slots having their own targets
  (`0x080530d7`); a displayed-position index would misroute the blank row
  into the Chukchuk handler, which the predicate design exists to prevent.
  The live run settles it: Hamteam confirm must land pc at `0x08052ef6`.
- **Native flag reads outside the scanned windows.** The five
  wait-handler natives were scanned for flag-array literals over 300–500
  byte windows with no hits; a computed-address read deeper in a native
  cannot be excluded statically. The live FLAG202==0 negative control
  (§4.4) is the decisive test.
- **VAR99 during the fight.** The engine writes VAR99 (function
  `0x080398dc`), so the defeat entry's VAR99!=0 gate can open, but no
  static evidence pins its value at the moment the 7/3 wait handler
  evaluates VAR96==1. Watch `0x020039F3` live across SEL=1 → minigame.
- **7/3 SEL=2 / exit-door tile coordinates.** The exits exist in code
  (SEL=2 → RELOAD 2; exit menu → LOAD 10) but their tiles/NPCs were not
  pinned statically. Find live with pos_overlay.
- **1/1 FLAG202-variant fragment `0x0805033a`** (reached from the case-9
  menu item 1 when VAR209==1 AND FLAG202==1) was decoded only at its head
  (position sets, FLAG126/FLAG400 checks) — it is a post-Love-Shot
  dialogue variant, not part of the grant chain; not traced further.

## 8. Probe files

All in `~/workspace/hamtaro/`. Each is a standalone hamtools probe
(`from g11_lib import *`); run with `python3 <probe>.py`.

| probe | what it established |
|---|---|
| `ls_a.py` | Linear decode `0x08052fc0`→FLAG202=1; FLAG202 writer census (sole site); TEXT `0x0847029d` bytes |
| `ls_b.py` | Walk-back from `0x08052fc0`; main loop `0x0805290a` decode; u32 refs into the region |
| `ls_c.py` | Room code start (not a command — data); DFS caveat (main-loop pollution); TEXT decodes (Harmony dialogue) |
| `ls_d.py` | Full command listing `0x08052900`–`0x08052f00` (main loop, all handlers, both menus) |
| `ls_e.py` | Scene descriptor table (`0x08466944`); scene-1/2 arrays; **1/2 entry `0x08052900`** |
| `ls_f.py` | Scene-1 array; roomdata `0x080534c0`; entry CALLs `0x080530e1`/`0x080530ee` (per-visit clears) |
| `ls_g.py` | BRFLAG flag202 census (8 sites); SETVAR var99/var429/var430 censuses; FLAG441 (sole writer), FLAG685, FLAG680, FLAG396 censuses; `0x080530d7`; Chukchuk/Harmony TEXTs |
| `ls_h.py` | Dispatcher prologue `0x080cb5b4`; var429=2 / var99=1 walk-backs; 1/2 FLAG202 read `0x08053375`; other scene-1 FLAG202 reads; op-0x23 in 7/3 (one, FLAG233); cutscene natives/BRs |
| `ls_i.py` | Walk-backs (var429=2, var99=1, FLAG202 `0x08053375`); JNE target `0x080525ee`; op-0x23 record `0x080574f2` (FLAG233 only); native flag-literal scans (negative) |
| `ls_j.py` | Wait-handler native literal scans (VAR96 only in `0x080303b5`); shared var99 routines have zero script callers; RECORDS ops (recl_src=0); `0x0802dd09` disassembly |
| `ls_k.py` | 7/3 RELOAD/LOAD census (exits exist); VAR99 literal-site ldr attribution (one user: `0x080398de`); address arithmetic verification |
| `ls_l.py` | 7/3 SEL=2 handler (RELOAD 2) + exit menu (LOAD 7/LOAD 10); 1/1 FLAG202==1 target `0x0805033a` head; VAR99-writer function disassembly (`0x080398dc`, `strb` to VAR99) |

## 9. Key addresses (consolidated)

| address | meaning |
|---|---|
| `0x08052900` | **1/2 (Clubhouse Boss room) entry** |
| `0x0805290a` | 1/2 main loop (OP41 → VAR96; SWITCH n=4) |
| `0x08052a8b` | Case-3 (Boss) handler — VAR209==1 / FLAG202==0 gates |
| `0x08052b06` | 6-item Boss menu (FLAG441==0) |
| `0x08052b3d` | 8-item Boss menu (FLAG441==1) |
| `0x08052e80` | Chukchuk fragment → FLAG441=1 (`0x08052ee8`) |
| `0x08052ef6` | Hamteam fragment → falls into Harmony chain |
| `0x08052f00` | Harmony chain start (TEXTs, award presentation) |
| `0x08052fc0` | Item-get tail (TEXT `0x0846c644`) |
| `0x08053066` | **FLAG202=1 — sole writer** |
| `0x080530b2` / `0x080530b6` | FLAG396=1 / FLAG685=1 (chain tail) |
| `0x080530d7` | Blank-row handler (menu slots 6/8) |
| `0x080530e1` | 1/2 entry CALL — clears FLAG396/FLAG686, var41=0 |
| `0x080cad69` | 7/3 dispatcher FLAG202 check (phase cap) |
| `0x080cad80` | 7/3 dispatcher defeat entry (**no FLAG202 check**) |
| `0x080cab75` | 7/3 wait-handler FLAG202 check (cosmetic op skip) |
| `0x080cb5b4` | Dispatcher prologue (FLAG202 cosmetic op skip) |
| `0x080ca5b7` | VAR430==4 final-fight cutscene (no FLAG202 read) |
| `0x080ca801` | Defeat fragment (no FLAG202 read; op-0x23 tests FLAG233 only) |
| `0x080398dc` | Native function writing VAR99 ∈ {0,1,2} |
| `0x03002189` / 0x04 | FLAG202 byte/mask |
| `0x030021A7` / 0x02 | FLAG441 byte/mask |
| `0x02003A61` | VAR209 RAM (must be exactly 1) |
| `0x020039F3` | VAR99 RAM (defeat-entry gate) |
