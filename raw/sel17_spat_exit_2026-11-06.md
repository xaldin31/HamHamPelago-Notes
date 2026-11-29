# Sel-17 award + Spat exit in 6/6 — full trace (static, 2026-11-06)

**Verdict in one line:** the VAR140 2→3→4 chain and the sel-17 award are fully
pinned (re-entry → FLAG418 → FLAG467 → Ta-Dah → Bog fragment → award), but the
Spat exit has **two corrections** to the earlier claims and one structural
surprise: it fires at **VAR140=5, not 4**; it requires **VAR19≠3, not VAR19==3**
(VAR19==3 diverts to a non-exit menu); and its FLAG422 gate is set **only
inside Spat Tower (7/1)** — so the 6/6 exit cannot be the *first* entry to
Spat Tower. First entry must be via the **world map** (cursor 7, area flag 70
← FLAG390 from the 6/14 fragment); the 6/6 exit is a *return* shortcut once
FLAG422 is set. The defeat marker VAR209 2→3 at `0x080ca932` is confirmed,
at the end of a long 7/3 cutscene fragment that then LOADs the world map.

Current live state (per the task): 6/6, VAR140=2, FLAG196=1 (Slingshot),
FLAG195=0, FLAG200=0, FLAG131=1 (Putput), VAR19=0.

## 1. Q1 — VAR140 2 → 3 → 4: exact triggers

### 1.1 The stage machine (complete writer list — no other writers exist)

ROM-wide `SETVAR var140` scan (op 0x2d, var 140):

| site | value | context |
|---|---|---|
| `0x080b4d1a` | 1 | 6/6 entry, VAR140==0 |
| `0x080b57ce` | 2 | Slingshot grant (already done) |
| `0x080b4d2b` | 3 | 6/6 entry, VAR140==2 |
| `0x080b597d` | 4 | Bog fragment (sel-17 award chain) |
| `0x080b4d38` | 5 | 6/6 entry, VAR140==4 |
| `0x080b5272` | 6 | Spat-exit cutscene |

### 1.2 2 → 3: re-enter 6/6

6/6 entry CALL `0x080b4cf7` (runs on every RELOAD 6 into the room):

```
0x080b4cf7: BR var140==0 -> 0x080b4d1a   ; SETVAR var140=1
0x080b4d01: BR var140==2 -> 0x080b4d23   ; FLAG417=0, FLAG420=0, SETVAR var140=3
0x080b4d0b: BR var140==4 -> 0x080b4d34   ; FLAG421=0, SETVAR var140=5
0x080b4d15: JMP 0x080b4d41                ; else: SETVAR var431=0, RET
```

- **2 → 3:** leave 6/6 (any exit, e.g. SEL=1 → 6/13) and come back (RELOAD 6).
  The entry CALL sets VAR140=3 and **clears FLAG417 and FLAG420** (both =0).
  The FLAG417 clear matters: the FLAG418 step in §1.3 needs FLAG417=0.
- The parent is currently IN 6/6 with VAR140=2 (the entry CALL already ran
  on this visit, when VAR140 was 1 → else path). The advance to 3 happens
  on the *next* entry, not in-room.

### 1.3 3 → 4: three menu steps at VAR140=3 (FLAG418 → FLAG467 → Bog)

All three steps use the 6/6 room loop (PLAYERLOOP `0x080b4c62`, tile SWITCH
n=6 at `0x080b4c89`; menu pcs per slingshot_grant §3).

**Step A — SEL=3 menu, item 1 (Hamha): set FLAG418.**

- SEL=3 (stand on a `0x0003` tile, X-press; pc `0x080b4eea`) → 5-item menu
  `[1,2,3,4,61]` → item 1 (Hamha) → target `0x080b4fd7` → CALLs →
  SEL=VAR140 → SWITCH n=6 at `0x080b4fe9`, targets
  [`0x080b5008`, `0x080b5008`, `0x080b5066`, `0x080b50e0`, `0x080b50ea`,
  `0x080b5346`] (1-based: VAR140=N → target[N−1]).
- VAR140=3 → target[2] `0x080b5066`: BRFLAG flag417 sense=1 →
  `0x080b50d6` (CALL `0x080b6031`, back to loop — no FLAG418); else
  **FLAG417=1 at `0x080b506e`, FLAG418=1 at `0x080b5072`**, then dialogue
  CALLs, back to loop.
- FLAG418's sole `=1` writer is `0x080b5072`. It is set ONLY by this step
  (at VAR140=3, with FLAG417=0 — guaranteed by the entry clear in §1.2).

**Step B — SEL=4 menu, item 1 (Hamha): set FLAG467.**

- SEL=4 (see slingshot_grant §1: target `0x080b4f0e`, SETVAR var18=19;
  BR var140>=3 → `0x080b4f42`) → BRFLAG flag467 sense=0 → `0x080b4f1c`
  (4-item menu, since FLAG467 is still 0) → item 1 (Hamha) → target
  `0x080b5395` → CALLs → SEL=VAR140 → SWITCH n=6 at `0x080b53a7`,
  targets [`0x080b53c6`, `0x080b53c6`, `0x080b53eb`, `0x080b5519`,
  `0x080b5528`, `0x080b5528`].
- VAR140=3 → target[2] `0x080b53eb`: BRFLAG flag418 sense=1 →
  `0x080b5402` (if FLAG418=0: CALLs, back to loop, nothing); at
  `0x080b5402`: BRFLAG flag419 sense=1 → `0x080b54b9` (different
  cutscene, no FLAG467); if FLAG419=0 → **FLAG467=1 at `0x080b540a`**
  → cutscene (SETWORDVARs, NATIVEs) → Yep/No menu `[7,8]` at
  `0x080b546a`, SWITCH n=2 → item 1 (Yep) `0x080b5483` → **FLAG419=1
  at `0x080b5492`** → JMP loop. Item 2 (No) `0x080b54a0` loops back to
  the Yep/No menu (answer Yep to proceed).
- FLAG467's sole `=1` writer is `0x080b540a`. Requires FLAG418=1 (Step A)
  and FLAG419=0 (true until this step's Yep sets it).

**Step C — SEL=4 menu, item 5 (Ta-Dah, word 50): the Bog fragment → VAR140=4.**

- SEL=4 again (VAR140>=3, now FLAG467=1) → `0x080b4f42` falls through to
  the **5-item menu `[1,2,3,4,50]` at `0x080b4f4f`** (pc `0x080b4f50`),
  SWITCH n=5 at `0x080b4f59`, targets [`0x080b5395`, `0x080b5546`,
  `0x080b5631`, `0x080b5740`, `0x080b5836`].
- Item 5 = **word 50 = Ta-Dah** (flag 120, progression word) → target[4]
  `0x080b5836` (Bog fragment):
  ```
  0x080b5836: CALL 0x080be412, CALL 0x084afa94
  0x080b5840: BR var140>=4 -> 0x080b5a8a     ; already done: short-circuit, no award
  0x080b584a: BRFLAG flag173 sense=1 -> 0x080b5861
  0x080b5852: CALL 0x084ac612, CALL 0x080b62db, JMP loop   ; FLAG173=0: dialogue only
  0x080b5861: BR var19==3 -> 0x080b59f5      ; VAR19==3: alternate cutscene, no award
  0x080b586b: ... long cutscene ...
  0x080b587a: FLAG173=0                      ; one-shot: clears the gate flag
  ...
  0x080b597d: SETVAR var140=4
  0x080b5981: CALL 0x080b5b25                ; Wake-Q lesson (§2)
  0x080b5986: CALL 0x080b5ac3                ; sel-17 award (§2)
  0x080b598b: ... tail ... JMP 0x080b5ab4 (loop)
  ```
- Gates for Step C: **FLAG173=1** (sole `=1` at `0x0806effa`, Sunny Peak —
  see §1.4), **VAR19≠3** (currently 0 ✓), **Ta-Dah known** (FLAG120=1,
  else item 5 is filtered out of the menu by predicate `@0x084aab54` and
  the Bog fragment cannot be selected), VAR140==3 (VAR140>=4 takes the
  `0x080b5a8a` short-circuit instead).

### 1.4 FLAG173 — the Sunny prerequisite (live check required)

- Sole `=1` writer: **`0x0806effa`** (Sunny Peak, scene 2). Context: a
  TEXT (`0x08479223`) + `FLAG284=1` at `0x0806eff6`, then FLAG173=1,
  then RET. It is a dialogue/cutscene reward in Sunny Peak, not a 6/6
  event. Its exact Sunny trigger (which NPC/cutscene) was not traced
  here — it is a *prior* story flag the save should already carry if
  Sunny Peak's quest was completed.
- Cleared only by the Bog fragment itself (`FLAG173=0` at `0x080b587a`),
  so the award is one-shot.
- **Live check before Step C:** FLAG173 byte `0x03002185`, mask `0x20`
  (flag 173 → byte `0x03002170+21`, mask `1<<5`). If 0, the Bog fragment
  will only play dialogue — do not proceed; the Sunny trigger for
  FLAG173 must be found first (open item, §6).

## 2. Q2 — the sel-17 award: what it is and its exact chain

### 2.1 The award subroutine (0x080b5ac3)

```
0x080b5ac3: NATIVE 0x0804c125
0x080b5ac8: CALL 0x084aabe4        ; award prelude
0x080b5acd: SETVAR var121=17      ; VAR79=17 (var121 decimal = 0x79 hex)
0x080b5ad1: op 0x13
0x080b5ad8: FLAG258=1
0x080b5adc: op 0x0b
0x080b5ae0: CALL 0x080d0fb0        ; award routine -> loves increment
0x080b5ae5: CALL 0x080b4d4a
... tail ... RET at 0x080b5b24
```

- CALLed from `0x080b5986`, immediately after the Wake-Q lesson CALL at
  `0x080b5981`, inside the Bog fragment (§1.3 Step C).
- **What it awards:** a *love* award (selector 17) via the shared routine
  `0x080d0fb0` — it increments `loves`, sets transient FLAG258. **No
  persistent flag is set by the award itself** (no FLAG=1 write in the
  subroutine). Its only persistent trace is the loves count and the
  VAR140=4 that precedes it.
- **Identity:** the Inventor and his wife. Text `0x08499e26` (roots 6.6):
  "The inventor and his wife have discovered a new, stronger love!"
  **Hypothesis (label clearly): sel 17 is the Inventor + his wife.**
  This is a genuine love award but **NOT one of AP's 12 couples** — the
  Inventor is AP couple 7's Robot/Inventor (selector 11, Fun Land); the
  game awards the same hamster twice in two different pairings.
- For the AP client: sel-17 is a *non-AP selector* (like sel 16 wedding,
  sel 18 Monkey/Bog). The client must NOT report it as a couple check.

### 2.2 The coupled Wake-Q lesson (word 58)

Subroutine `0x080b5b25` (CALLed at `0x080b5981`, just before the award):

```
0x080b5b25: BRFLAG flag128 sense=1 -> 0x080b5b5f   ; already known: skip
0x080b5b2d: CALL 0x084aadf7
0x080b5b32: FLAG233=1
0x080b5b36: SETVAR var118=58                      ; Wake-Q (word 58)
0x080b5b3a: op 0x0b
0x080b5b3e: CALL 0x080d01c4   ; Ham_ApplyPendingLearnedWord -> flag 128 (58+70)
0x080b5b43: CALL 0x080b4d4a
0x080b5b48: CALL 0x084aae46
0x080b5b4d: SETVAR var9=58
0x080b5b51: CALL 0x084b1c16
0x080b5b56: TEXT 0x0846c67d
0x080b5b5c: op 0x19
0x080b5b5f: RET
```

- Wake-Q (word 58) is learned as part of the award sequence (flag 128).
  If already known (FLAG128=1), the lesson is skipped and the award
  still runs. **Live check:** FLAG128 byte `0x03002180`, mask `0x01`
  (flag 128 → byte `0x03002170+16`, mask `1<<0`). Either value is fine;
  it only changes whether the lesson text plays.

## 3. Q3 — the Spat exit: full path, with two corrections

### 3.1 The SWITCH map (SEL=3 menu item 1 → Spat-exit dispatch)

SEL=3 menu (`0x080b4ee9`, pc `0x080b4eea`), item 1 (Hamha) → target
`0x080b4fd7` → CALLs → SEL=VAR140 → **SWITCH n=6 at `0x080b4fe9`**,
targets [`0x080b5008`, `0x080b5008`, `0x080b5066`, `0x080b50e0`,
`0x080b50ea`, `0x080b5346`] (1-based: VAR140=N → target[N−1]):

| VAR140 | target | effect |
|---|---|---|
| 1 | `0x080b5008` | FLAG417 dialogue (FLAG417=1 at `0x080b5010` if clear) |
| 2 | `0x080b5008` | same |
| 3 | `0x080b5066` | FLAG417=1 + **FLAG418=1** (§1.3 Step A) |
| 4 | `0x080b50e0` | CALL `0x080b604f`, back to loop (dialogue only) |
| **5** | **`0x080b50ea`** | **Spat exit (§3.2)** |
| 6 | `0x080b5346` | BR var19==3 → `0x080b535a` (FLAG421=1 + cutscene); else CALL `0x080b61a0`, loop |

**CORRECTION 1 — the exit fires at VAR140=5, not 4.** wild_static §2.4
never stated the VAR140 value for target `0x080b50ea`; the task brief's
framing ("VAR140=4 before it") is wrong for the exit itself. The award
leaves VAR140=4; the player must **leave 6/6 and re-enter** (entry CALL
`0x080b4cf7`: VAR140==4 → FLAG421=0, **SETVAR var140=5** at `0x080b4d38`)
before the exit can fire. At VAR140=4, SEL=3 item 1 only plays a
dialogue (`0x080b50e0`).

### 3.2 The exit path at VAR140=5 (0x080b50ea)

```
0x080b50ea: BRFLAG flag422 sense=1 -> 0x080b5163     ; FLAG422 gate
0x080b50f2: BR var19==3 -> 0x080b5106                 ; FLAG422=0 + VAR19==3
0x080b50fc: CALL 0x080b606d, JMP loop                 ; FLAG422=0 + VAR19!=3: dialogue only
0x080b5106: BRFLAG flag421 -> 0x080b50fc
            FLAG421=1 at 0x080b510e, cutscene, JMP loop   ; no exit

0x080b5163: BR var19==3 -> 0x080b52a6                 ; FLAG422=1 + VAR19==3: NON-exit menu
            CALL 0x080b60d6, OP45
            MENU [7,8] at 0x080b5178, SWITCH n=2 -> [0x080b5191, 0x080b5292]
              item 1 (Yep) -> 0x080b5191: LONG cutscene -> §3.3 (EXIT)
              item 2 (No)  -> 0x080b5292: CALLs, JMP loop (no exit)

0x080b52a6: BRFLAG flag421 -> 0x080b533c (CALL 0x080b6191, loop)
            FLAG421=1 at 0x080b52ae, CALL 0x080b6121, OP45
            MENU [7,8] at 0x080b52bd, SWITCH n=2 -> [0x080b52d6, 0x080b52e5]
              item 1 (Yep) -> 0x080b52d6 -> JMP 0x080b52ef (short tail, JMP loop)
              item 2 (No)  -> 0x080b52e5 -> JMP 0x080b52ef (same tail, JMP loop)
              -- NO LOAD in either item: this menu never exits --
```

**CORRECTION 2 — the exit requires VAR19≠3, NOT VAR19==3.** The task
brief ("BR VAR19==3 -> FLAG421 set -> Yep/No menu (item 1 = Yep) -> ...
LOAD scene 7") conflates the two Yep/No menus. The menu that exits is
`0x080b5178`, reached when FLAG422=1 **and** VAR19≠3; its item 1
(`0x080b5191`) is the exit cutscene. The VAR19==3 branch opens menu
`0x080b52bd`, whose items both converge on a short tail ending JMP loop
— no LOAD. The parent's current VAR19=0 **already satisfies** VAR19≠3.
Do NOT seek VAR19=3 before the exit; it would divert to the non-exit
menu. (VAR19=3 is set at `0x080c4c73`, in a 6/18-area fragment that also
sets VAR198=3 — see §3.5. The 6/18 award tail later resets VAR19=1 at
`0x080c5036`.)

### 3.3 The exit cutscene (0x080b5191 → LOAD scene 7)

Item 1 of menu `0x080b5178` → `0x080b5191`: long cutscene (SETWORDVARs
var34–37, many CALLs) ending:

```
0x080b5272: SETVAR var140=6
0x080b5276: FLAG421=0
0x080b527a: op 0x0b
0x080b527e: CALL 0x084aa03a
0x080b5283: CALL 0x080be816
0x080b5288: SETVAR var108=7
0x080b528c: SETVAR var15=1
0x080b5290: LOAD scene 7
```

Direct scene load, not via the world map. VAR108=7 (world-map cursor
position on return), VAR15=1.

### 3.4 FLAG422 — the gate, and why it cannot come first (structural finding)

ROM-wide scan: **sole `=1` writer is `FLAG422=1` at `0x080c7ea6`**, inside
subroutine `0x080c7e62`:

```
0x080c7e62: BRFLAG flag673 sense=0 -> 0x080c7ebf   ; skip unless ALL FOUR set
0x080c7e6a: BRFLAG flag674 sense=0 -> 0x080c7ebf
0x080c7e72: BRFLAG flag675 sense=0 -> 0x080c7ebf
0x080c7e7a: BRFLAG flag676 sense=0 -> 0x080c7ebf
0x080c7e82: FLAG673=0
0x080c7e86: FLAG674=0
0x080c7e8a: FLAG675=0
0x080c7e8e: FLAG676=0
0x080c7e92: CALL 0x084ac314
0x080c7e97: CALL 0x084ac1c0
0x080c7e9c: BR var204>=2 -> 0x080c7eb4              ; skip FLAG422 if VAR204>=2
0x080c7ea6: FLAG422=1
0x080c7eaa: CALL 0x080c7ed9 (TEXT 0x0849f5d8)
0x080c7eaf: JMP 0x080c7ebf (RET)
0x080c7eb4: CALL 0x080c7ee8
```

CALLed from four fragments in **7/1's code region** (`0x080c7c43`,
`0x080c7c60`, `0x080c7ce2`, `0x080c7d04`), each of which sets one of the
four flags first:

| fragment | sets | then CALLs `0x080c7e62` |
|---|---|---|
| ~`0x080c7c30` | FLAG673=1 (`0x080c7c3a`) | `0x080c7c43` |
| `0x080c7c4d` | FLAG674=1 (`0x080c7c57`) | `0x080c7c60` |
| ~`0x080c7cc5` | FLAG676=1 (`0x080c7cd8`, after TEXT `0x0846c833`) | `0x080c7ce2` |
| `0x080c7cf1` | FLAG675=1 (`0x080c7cfb`) | `0x080c7d04` |

So FLAG422=1 requires **all four 7/1 events** (each setting one of
FLAG673–676) **and VAR204<2**. The four fragments' exact live triggers
(which 7/1 NPC/talk/cutscene each is) were not pinned in this pass —
they sit in 7/1's handler region (`0x080c7b82`–`0x080c7d10`, reached
from 7/1's tile SWITCH targets / menus); identify live by watching
FLAG673–676 flip as 7/1 is explored (addresses in §5).

**Consequence (structural): the 6/6 exit cannot be the first entry to
Spat Tower.** FLAG422 is only set inside scene 7, but the 6/6 exit
needs FLAG422=1. The first entry must therefore be via the **world
map** (cursor 7 → scene 7), gated on area flag 70 ← FLAG390 (pending
390 → promotion at `0x08051a8f`; FLAG390=1 at `0x080c103e`, 6/14
fragment, entry UNESTABLISHED per wild_static §2.5). Sequence:

1. 6/14 FLAG390 fragment → area flag 70 → world map cursor 7 → scene 7
   (7/1, first entry).
2. In 7/1, fire the four FLAG673–676 events → FLAG422=1 (VAR204<2 at
   that point — VAR204 is 0 on first entry since VAR140<6; see §4.1).
3. Return to 6/6 (7/1 SEL=1 → LOAD scene 10 world map → cursor 6 →
   Wild Woods → walk to 6/6).
4. In 6/6 at VAR140=5 (re-enter after the award), SEL=3 item 1 →
   FLAG422=1 → menu `0x080b5178` → Yep → LOAD scene 7 (return shortcut,
   now with VAR140=6).
5. 7/1 → 7/2 → 7/3 → final fight → VAR209 2→3 (§4).

If the parent's save already has FLAG422=1 (live check, §5), step 1–3
are already done and the 6/6 exit works directly. If FLAG390/area-70
are also already set, the world-map entry is available immediately.
**Check these live before assuming the 6/6 exit is blocked.**

### 3.5 VAR19 — full writer list (why VAR19=3 is a hazard, not a goal)

| site | value | context |
|---|---|---|
| `0x08061f75` | 1 | Sunny |
| `0x080684db` | 1 | Sunny |
| `0x08063aad` | 2 | Sunny |
| `0x080c4c73` | 3 | 6/18-area fragment (also SETVAR var198=3 at `0x080c4c7a`) |
| `0x080c5036` | 1 | 6/18 award tail (resets VAR19 to 1 after the award) |

VAR19=3 comes from a 6/18-area fragment (entry via 6/18 code at
`0x080c4abb`/`0x080c4ac5`: BR var19==3 / BR var198==1 → `0x080c4c89`).
**Do not trigger the 6/18 VAR19=3 fragment before using the 6/6 exit**
— it would divert the exit to the non-exit menu (§3.2). VAR19=0 now is
the correct state for the exit.

## 4. Q4 — natural 7/1 → 7/2 → 7/3, and VAR209

### 4.1 Scene-7 descriptor array (0x084671e0, stride 16)

| sub | entry | notes |
|---|---|---|
| 0 | `0x080c6c68` | 7/0 (entry stub?) |
| 1 | `0x080c6d90` | **7/1** |
| 2 | `0x080c7f80` | **7/2** |
| 3 | `0x080c9a60` | **7/3** |
| 4–6 | `0x0804d420` | stub (alias of scene 0) |
| 7 | `0x080cbc78` | 7/7 |

### 4.2 7/1 (entry 0x080c6d90)

```
0x080c6d90: SETVAR var41=0
0x080c6d94: BR var204>=1 -> 0x080c6da2
0x080c6d9e: SETVAR var204=0
... flag clears (429, 449, 474, 672, 677, 683) ...
0x080c6dda: BR var140<6 -> 0x080c6df7
0x080c6de4: BR var204>=2 -> 0x080c6df7
0x080c6dee: SETVAR var204=1          ; only if VAR140>=6 (post-6/6-exit) and VAR204<2
0x080c6df2: JMP 0x080c6dfc
0x080c6df7: CALL 0x080c7350
0x080c6dfc: CALL 0x080c6f30
0x080c6e01: BR var204<1 -> 0x080c6e78
0x080c6e0b: BR var204>=2 -> 0x080c6e78
0x080c6e15: SETVAR var204=2          ; only if VAR204==1
0x080c6e19: CALL 0x080c7eca           ; TEXT 0x0849f671
... -> PLAYERLOOP 0x080c6e80, tile SWITCH n=13 at 0x080c6eb1
```

- VAR204 is 7/1's stage var: 0 on first entry (VAR140<6), 1 then 2 on
  the post-exit entry (VAR140>=6). The FLAG422 fragment needs VAR204<2
  (§3.4) — on first entry VAR204=0, so the four events can set FLAG422.
- Room loop: PLAYERLOOP `0x080c6e80`, tile SWITCH n=13 at `0x080c6eb1`.
  - **SEL=1 → world map** (LOAD scene 10 at `0x080c7782`; also sets
    VAR207=6 if VAR207==5, VAR209=5 if VAR209==4).
  - **SEL=2 → 7/2** (RELOAD 2 at `0x080c77a9`; NATIVE `0x080498f5`
    sets FLAG12 at interaction time — live, it should fire).
  - Other SELs are SPEAK menus / movement (NATIVE-gated FLAG6 paths).
- The four FLAG673–676 fragments (§3.4) live in this room's handler
  region; their live triggers are the 7/1 events to identify on arrival.

### 4.3 7/2 (entry 0x080c7f80)

PLAYERLOOP `0x080c7f8b`, tile SWITCH n=13 at `0x080c7fb9`.
- **SEL=1 → 7/1** (RELOAD 1 at `0x080c8435`, direct).
- **SEL=2 → 7/3** (RELOAD 3 at `0x080c8465`, direct path with
  SETWORDVAR door transition). Clean and ungated in the linear trace.
- Other SELs are word menus (SEL=5/7/8/9/10/11/12/13) or gated doors.

### 4.4 7/3 (entry 0x080c9a60) and the VAR209 chain

Entry branches on VAR209:

```
0x080c9a60: CALL 0x080caf07, CALL 0x080caf1c
0x080c9a6a: BR var209==3 -> 0x080ca93e    ; post-defeat epilogue
0x080c9a74: BR var209==2 -> 0x080ca41f
0x080c9a7e: BR var209==1 -> 0x080ca41f
0x080c9a88: PLAYERLOOP, tile SWITCH n=13 at 0x080c9aba (exits back to 7/2 via RELOAD 2)
```

VAR209 complete writer list (op 0x2d, var 209):

| site | value | context |
|---|---|---|
| `0x080ca2b2` | 1 | 7/3 fragment (FLAG680=1, then VAR209=1, JMP loop) |
| `0x080ca5a9` | 2 | 7/3 fragment (NATIVE `0x08030245`, SETVAR var99=0, VAR209=2, FLAG680=1) |
| **`0x080ca932`** | **3** | **end of defeat cutscene (§4.5) — the defeat marker** |
| `0x080ca9f0` | 4 | 7/3 entry epilogue path (VAR209==3 → `0x080ca93e`): SETVAR var209=4, SETVAR var207=5, FLAG400=1 |
| `0x080c775b` | 5 | 7/1 SEL=1 exit (if VAR209==4 on leaving) |
| `0x080cb276` | 6 | 7/3 (post-epilogue; not traced) |

VAR207 is the Spat Tower stage var (writers 1–7 across 7/1/7/2/7/3:
`=1` at `0x080c8fe7`, `=2` at `0x080cc821`, `=3` at `0x080c871c`,
`=4` at `0x080c88bc`, `=5` at `0x080ca9f0`, `=6` at `0x080c7743`,
`=7` at `0x080ce0a7`).

### 4.5 The defeat cutscene (VAR209 2→3) and what follows

Fragment `0x080ca800`–`0x080ca93c` (entered via a NATIVE — the final
fight minigame — or the 7/3 callback list `f1=0x080cbbd0`; **no script
BR/CALL/JMP/SWITCH entry exists in the walker map**, consistent with
"final fight likely native/minigame"):

```
... (cutscene; includes a word lesson: SETVAR var118=64 at 0x080ca81d
     -> CALL 0x080d01c4 -> word 64 learned, flag 134)
TEXT 0x084a131c, 0x084a134d, 0x084a13e2, 0x084a146a ...
0x080ca932: SETVAR var209=3          ; <-- the defeat marker
0x080ca936: op 0x40
0x080ca938: SETVAR var15=11
0x080ca93c: LOAD scene 10            ; world map
```

- **VAR209 2→3 is the defeat marker, confirmed.** It is the last write
  before VAR15=11 and LOAD scene 10 (world map). The live RAM diff
  should watch VAR209 (byte var 209, RAM `0x02003A61`) go 2→3 around
  the natural final fight in 7/3, with VAR15→11 and a world-map load
  immediately after as corroboration.
- After the defeat, re-entering 7/3 (world map → Spat → 7/1 → 7/2 →
  7/3) takes the entry branch VAR209==3 → `0x080ca93e` (epilogue:
  TEXTs, FLAG679=0, ..., **SETVAR var209=4 at `0x080ca9f0`,
  SETVAR var207=5, FLAG400=1**). FLAG400 is the epilogue flag (ship:
  no — per prior decision, FLAG400 is NOT a defeat marker; VAR209 2→3
  is).
- The fight itself is not scripted: no scripted fight sequence was
  found in 7/3; the NATIVE at `0x08030245` (VAR209=2 fragment) and the
  7/3 callback list are the likely fight drivers. **Live verification
  is the only way to establish the fight's exact trigger and VAR209
  timing** — include negative controls (enter 7/3 at VAR209=0, confirm
  no advance without the fight) and save/reload persistence checks.

## 5. Live state checks (do these first, in 6/6)

Flag byte = `0x03002170 + (flag>>3)`, mask = `1 << (flag&7)`.
Byte vars at `0x02003990 + N`.

| value | address | meaning / needed value |
|---|---|---|
| VAR140 | `0x02003A1C` | 2 now; 3 after re-entry; 4 after award; 5 after 2nd re-entry |
| VAR19 | `0x020039A3` | **0** now ✓ (must stay ≠3 until after the exit) |
| FLAG173 | byte `0x03002185`, mask `0x20` | **1** needed for Step C (§1.3) |
| FLAG120 (Ta-Dah) | byte `0x0300217F`, mask `0x01` | **1** needed for Step C item 5 to appear |
| FLAG128 (Wake-Q) | byte `0x03002180`, mask `0x01` | either (lesson skipped if 1) |
| FLAG417 | byte `0x030021A4`, mask `0x02` | 0 after re-entry (entry clears it) |
| FLAG418 | byte `0x030021A4`, mask `0x04` | 0 now; 1 after Step A |
| FLAG467 | byte `0x030021AA`, mask `0x08` | 0 now; 1 after Step B |
| FLAG419 | byte `0x030021A4`, mask `0x08` | 0 now; 1 after Step B's Yep |
| FLAG421 | byte `0x030021A4`, mask `0x20` | 0 (entry clears it at 4→5) |
| FLAG422 | byte `0x030021A4`, mask `0x40` | **?** — 1 = 6/6 exit available; 0 = need world-map first entry (§3.4) |
| FLAG390 | byte `0x030021A0`, mask `0x40` | **?** — 1 = Spat unlock fired (6/14 fragment) |
| Area flag 70 | byte `0x03002178`, mask `0x40` | **?** — 1 = world-map cursor 7 (Spat Tower) unlocked |
| FLAG673/674/675/676 | byte `0x030021C4`, masks `0x02`/`0x04`/`0x08`/`0x10` | 7/1 event flags (all 1 → FLAG422 set) |
| VAR204 | `0x02003A5C` | 7/1 stage (0 first entry; 1→2 post-exit) |
| VAR207 | `0x02003A5F` | Spat Tower stage (1–7) |
| VAR209 | `0x02003A61` | **0** now; watch 0→1→2→3 in 7/3 |
| VAR198 | `0x02003A56` | 6/18 stage (2/3/4 chain; do not advance before the exit) |

## 6. Concrete live procedure (from 6/6, VAR140=2, FLAG196=1)

Prereqs: scene byte held at 6 (`fix_scene6_pf.lua`). All menu pcs are
MENU address + 1; cursor row at `0x030007a1` (0-based), menu state
`0x03001f84`==2 for input (per-frame cursor scripts fight — newest
loaded wins).

### Step 0 — state checks (one Lua read; do not skip)
Read the §5 table. **Decisions:**
- If FLAG173=0 or FLAG120=0: Step C cannot run — stop and find the
  Sunny trigger for FLAG173 / learn Ta-Dah first.
- If FLAG422=1: the 6/6 exit (Step 5) works directly — skip §6.5's
  world-map first entry.
- If FLAG422=0 and area flag 70=0: the world-map first entry is also
  blocked — the 6/14 FLAG390 fragment must be triggered first (open
  item; its entry is unestablished, wild_static §2.5).

### Step 1 — VAR140 2→3 (re-enter 6/6)
- Leave 6/6 via SEL=1 (west strip cols 0–2 → 6/13), then return via
  6/13 SEL=5 (Tile B `0xf940`, col 41 rows 12–16; stand (38,14) facing
  east, X-press) → 6/6. Entry CALL sets **VAR140=3**, FLAG417=0,
  FLAG420=0. Verify VAR140=3 live before proceeding.

### Step 2 — Step A: FLAG418 (SEL=3 menu, item 1 Hamha)
- Stand on a `0x0003` tile (best (28,20)), pin OFF, Tab+X → SEL=3 menu
  (pc `0x080b4eea`, cnt=5). Select item 1 (Hamha, cursor row 0).
- Path: `0x080b4fd7` → SWITCH (VAR140=3) → `0x080b5066` →
  **FLAG417=1, FLAG418=1**. Verify FLAG418=1.

### Step 3 — Step B: FLAG467 (SEL=4 menu, item 1 Hamha)
- Trigger SEL=4 (6/6 tile SWITCH target `0x080b4f0e` — the SEL=4 tile;
  per slingshot_grant §1 the menu opens at pc `0x080b4f22` while
  FLAG467=0). Select item 1 (Hamha, cursor row 0).
- Path: `0x080b5395` → SWITCH (VAR140=3) → `0x080b53eb` →
  **FLAG467=1** → cutscene → Yep/No menu → **Yep (item 1)** →
  FLAG419=1. Verify FLAG467=1, FLAG419=1.
- **SEL=4 tile location is not pinned in this report** — it is the 6/6
  tile SWITCH target[3]; the parent's live attr dump (`/tmp/attr_66.txt`)
  shows no `0x0404` Tile A tile, so SEL=4 is likely an NPC ACTION
  record (6/6's reclist is RAM-resident, not statically enumerable —
  slingshot_grant §2.3). Identify live via the pos_overlay SEL read
  while standing by 6/6's NPCs, or via the live record-slot read
  (`0x030021e0`, 32 slots). **Open item — do not guess the tile.**

### Step 4 — Step C: Bog fragment → VAR140=4 + Wake-Q + sel-17 award
- SEL=4 menu again (now FLAG467=1) → 5-item menu `[1,2,3,4,50]` (pc
  `0x080b4f50`, cnt=5). Select item 5 (**Ta-Dah**, cursor row 4).
- Path: `0x080b5836` → (FLAG173=1, VAR19≠3) → cutscene →
  **VAR140=4** → Wake-Q lesson (word 58, skipped if FLAG128=1) →
  **sel-17 award** (VAR79=17, loves increment) → back to loop.
- Verify: VAR140=4, FLAG173=0 (cleared by the fragment), FLAG128=1
  (Wake-Q learned). **Save a named milestone immediately**
  (md5-verify): `wild-66-sel17-2026-11-06.State`.
- If the fragment only plays dialogue and VAR140 stays 3: FLAG173 was
  0 (re-check §5) or VAR19==3 (re-check VAR19).

### Step 5 — VAR140 4→5 (re-enter 6/6), then the Spat exit
- Leave 6/6 and re-enter (as Step 1). Entry CALL sets **VAR140=5**,
  FLAG421=0. Verify VAR140=5.
- **If FLAG422=1:** SEL=3 menu (stand (28,20), X-press, pc
  `0x080b4eea`) → item 1 (Hamha) → SWITCH (VAR140=5) → `0x080b50ea`
  → FLAG422=1 → `0x080b5163` → VAR19≠3 → Yep/No menu `0x080b5178`
  → **Yep (item 1)** → `0x080b5191` → cutscene → **VAR140=6,
  VAR108=7, VAR15=1, LOAD scene 7** (natural 7/1). Save a milestone
  on arrival in 7/1 (`spat-71-natural-2026-11-06.State`, md5-verify).
- **If FLAG422=0:** do §6.5 (world-map first entry) instead — the 6/6
  exit will only play dialogue / set FLAG421.

### Step 6 — 7/1 → 7/2 → 7/3 (natural)
- In 7/1: fire the four FLAG673–676 events (§3.4 — identify live;
  each ends with CALL `0x080c7e62`). Verify FLAG422=1 after the
  fourth. Then SEL=2 → 7/2 (RELOAD 2, FLAG12 NATIVE-gated).
- In 7/2: SEL=2 → 7/3 (RELOAD 3 at `0x080c8465`).
- In 7/3: play to the final fight (native/minigame — trigger not
  pinned statically). **Live RAM diff:** watch VAR209 (`0x02003A61`)
  0→1→2→3; the 2→3 transition at `0x080ca932` is the defeat. After it,
  VAR15=11 and LOAD scene 10 (world map) follow immediately.
  Save a milestone at VAR209=3 (`spat-73-var209-3-2026-11-06.State`).
- Negative controls: enter 7/3 at VAR209=0 and confirm no advance
  without the fight; save/reload persistence of VAR209 after the
  fight.

### Step 7 (only if FLAG422=0 at Step 0) — world-map first entry
- Trigger the 6/14 FLAG390 fragment (entry unestablished — open item;
  wild_static §2.5) → FLAG390=1 → promotion → area flag 70=1.
- World map → cursor 7 → scene 7 (7/1). Do the four 7/1 events
  (§3.4) → FLAG422=1. Return via 7/1 SEL=1 → LOAD scene 10 → cursor
  6 → Wild Woods → walk to 6/6. Then Step 5's exit works.

## 7. Corrections / notes for earlier work

- **wild_static §2.4 / task brief — Spat-exit VAR140:** the exit target
  `0x080b50ea` is reached at **VAR140=5**, not 4. The SWITCH n=6 at
  `0x080b4fe9` maps VAR140 1→`0x080b5008`, 2→`0x080b5008`,
  3→`0x080b5066`, 4→`0x080b50e0` (dialogue only), **5→`0x080b50ea`
  (exit)**, 6→`0x080b5346`. The award leaves VAR140=4; a re-entry
  (4→5) is mandatory before the exit.
- **wild_static §2.4 / task brief — VAR19==3:** the exit requires
  **VAR19≠3**. VAR19==3 at `0x080b5163` branches to the non-exit menu
  `0x080b52bd` (both items loop back, no LOAD). The exit menu is
  `0x080b5178`, reached only when FLAG422=1 **and** VAR19≠3. The two
  Yep/No menus were conflated in the earlier claim.
- **wild_static §2.7 / §3.1 — FLAG422 writer:** now traced — sole
  writer `0x080c7ea6` in **scene 7 (7/1)**, not in Wild Woods. The
  "writer not traced" note is resolved, and it creates the
  first-entry circularity in §3.4: the 6/6 exit is a return shortcut,
  not the first entry. The world-map route (FLAG390 → area 70) is the
  first entry.
- **wild_static §3.1 — sel-17 entry selector:** now pinned — the award
  is entered via **SEL=4 menu item 5 (Ta-Dah)** at VAR140=3, through
  the Bog fragment `0x080b5836` (not "not pinned" any more). The
  fragment's own gates (FLAG173, VAR19≠3, VAR140==3) are now explicit.
- **wild_static §2.3 — VAR140:** "2 after the grant, 4 before the
  sel-17 award, 6 after the Spat exit" is correct but incomplete: the
  full chain is 0→1 (entry), 2 (grant), **3 (re-entry)**, 4 (award),
  **5 (re-entry)**, 6 (exit). The re-entries are load-bearing.
- **Word 50 is Ta-Dah** (flag 120, progression). The SEL=4 5-item
  menu's item 5 is Ta-Dah, not an unnamed word — the parent must know
  Ta-Dah (FLAG120=1) for it to appear.

## 8. Open items (not blockers for the award; blockers noted)

- **SEL=4 tile/record in 6/6 (Step 3):** not pinned statically — 6/6's
  attr dump has no `0x0404` tile and its reclist is RAM-resident.
  Identify live via pos_overlay SEL reads / record-slot read
  (`0x030021e0`). Blocks Steps 3–4 until found.
- **FLAG173's Sunny trigger:** the exact Sunny NPC/cutscene at
  `0x0806effa` was not traced. If live FLAG173=0, this blocks Step 4.
- **FLAG390 fragment entry (6/14):** still unestablished (wild_static
  §2.5). Blocks the world-map first entry (§6 Step 7) if area flag 70
  is 0. Candidates: op 0x4d record, 6/14 callback list (`0x080c13d0`),
  native PC-set.
- **Four 7/1 FLAG673–676 events:** fragments pinned
  (`0x080c7c30`/`0x080c7c4d`/`~0x080c7cc5`/`0x080c7cf1`), but their live
  triggers (which NPC/talk/cutscene) are not pinned. Identify live by
  watching FLAG673–676 flip in 7/1.
- **Final fight trigger (7/3):** native/minigame; no script entry to
  the defeat fragment (`0x080ca800`–`0x080ca93c`). Live work only.
- **VAR19=3 hazard:** do not trigger the 6/18 VAR19=3 fragment
  (`0x080c4c73`) before the 6/6 exit — it diverts the exit to the
  non-exit menu.

## 9. Evidence / scripts

Probes written for this trace (all read-only, in `~/workspace/hamtaro/`):

- `s17_a.py` — entry CALL `0x080b4cf7` BR targets; SEL=4 target/menu.
- `s17_b.py` — entry BR targets (0→1, 2→3, 4→5); SEL=4 FLAG467 branch;
  Bog fragment `0x080b5836` head.
- `s17_c.py` — Bog branches: FLAG173 path `0x080b5861`, VAR140>=4 path
  `0x080b5a8a` (VAR140=4 at `0x080b597d`, Wake-Q CALL `0x080b5981`).
- `s17_d.py` — award tail, VAR19==3 target `0x080b59f5`, award
  subroutine `0x080b5ac3`, Wake-Q subroutine `0x080b5b25`.
- `s17_e.py` — ROM-wide writers: FLAG422/467/173/421/417/420,
  VAR19/VAR140 (sole-writer results).
- `s17_f.py` — contexts: FLAG467=1 (`0x080b540a`), FLAG422=1
  (`0x080c7ea6`), VAR19=3 (`0x080c4c73`).
- `s17_g.py` — FLAG418/419 writers; SEL=4 item-1 target `0x080b5395`
  (VAR140 SWITCH); VAR198/VAR204/VAR175 writers.
- `s17_h.py` — SEL=4 item-1 VAR140 targets; Yep/No targets in FLAG467
  fragment; FLAG418=1 context (`0x080b5072`).
- `s17_i.py` — Spat-exit path: SEL=3 item 1 `0x080b4fd7`, SWITCH n=6
  at `0x080b4fe9` (full target list), `0x080b50ea`, `0x080b5163`,
  `0x080b52a6`.
- `s17_j.py` — Yep/No tails (`0x080b52d6`/`0x080b52e5` → loop, no
  LOAD), FLAG421 paths, VAR140=4/6 targets.
- `s17_k.py` — `0x080b5191` cutscene continuation → VAR140=6 /
  FLAG421=0 / VAR108=7 / VAR15=1 / **LOAD scene 7 at `0x080b5290`**;
  `0x080b535a`, `0x080b50d6`.
- `s17_l.py` — scene descriptor array hunt; refs into
  `0x080c7e00`–`0x080c7f00` and `0x080c4c00`–`0x080c4d00`.
- `s17_m.py` — FLAG673–676 writers; VAR204 fragment `0x080c6d90`;
  6/18 entry region.
- `s17_n.py` — scene-6 array (`0x084670a0`) and scene-7 array
  (`0x084671e0`): 7/1 `0x080c6d90`, 7/2 `0x080c7f80`, 7/3
  `0x080c9a60`.
- `s17_o.py` — CALLers of the FLAG422 fragment; 7/1/7/2/7/3 entries.
- `s17_p.py` — 7/1 entry continuation (VAR204 0→1→2), 7/1 room loop
  (PLAYERLOOP `0x080c6e80`, SWITCH n=13); FLAG173=1 context (Sunny).
- `s17_q.py` — FLAG422 fragment extent (`0x080c7eca`/`0x080c7ebf`/
  `0x080c7ed9`); 7/1 + 7/2 tile SWITCH n=13 first-command maps.
- `s17_r.py` — DFS RELOADs per SEL (7/1, 7/2); FLAG422 caller contexts.
- `s17_s.py` — 7/1 SEL=2 → RELOAD 2; 7/2 SEL=2 → RELOAD 3; 7/3
  VAR209 entry branches; refs to `0x080ca932`; VAR209/VAR207 writers.
- `s17_t.py` — 7/1 SEL=2 FLAG12 path; 7/1 SEL=1 → LOAD scene 10;
  VAR209=1/2 contexts; defeat region scan.
- `s17_u.py` — refs into VAR209 fragments; 7/3 tile SWITCH DFS.
- `s17_v.py` — defeat fragment `0x080ca800`–`0x080ca93c` (VAR209=3 at
  `0x080ca932`, VAR15=11, LOAD scene 10); native lookups.
- `s17_w.py` — four FLAG673–676 fragment boundaries in 7/1
  (`0x080c7b82`–`0x080c7d10`).

Key external sources re-used: `wild_static_2026-11-05.md` §2.3/§2.4/§2.5/
§2.7/§3.1, `slingshot_grant_2026-11-06.md` §1/§3/§6 (6/6 SWITCH n=6
map, menu-pc table, SEL=3 tile trigger), `forked_branch_sel11_2026-11-06.md`
(SWITCH 1-based, record scan), `putput_lesson_2026-11-06.md` (scene-2
descriptor method), `ghidra_pass2_2026-11-05.md` (op 0x20 handler),
KB `event_scripts.md` (opcode table), `words.json` (word 50 = Ta-Dah,
flag 120).
