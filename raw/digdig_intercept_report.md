# Digdig-word interception in 2.13 — static trace report

**Date:** 2026-11-05 (~03:05 EST). **Scope:** static-only, read-only (ROM + `hamtools.events.walk` + Capstone Thumb disassembly). Emulator, savestates, RAM log, and repo untouched. **Builds on:** `shopboy_native_report.md` (sboyn), `sel2_2.13_to_2.14_report.md` (s213), `shopboy_block_report.md` (sboy). **Scripts:** `dig_a.py` … `dig_l.py` in `~/workspace/hamtaro/`.

**Headline — two corrections to the working model:**

1. **The brother's interception is real, but it is NOT in the Digdig word-use routine and NOT in the native dispatch.** It is a **script routine** (`0x0805738b` / `0x08057399`) called from the room's **4-item menu cases after every word use**. With `VAR110==3` it shows one line of dialogue and returns — no choice, no flag/var write, no menu, no reload.
2. **Digdig has no 2.13→2.14 effect at any `VAR110` value.** The s213 "BACKUP — Digdig word → sel-3 → RELOAD 14" has **no mechanism**: the Digdig use routine never produces selector 3, no tile or record in 2.13 produces selector 3, and the VAR96==3 destination menu (which *can* reach 2.14) is not triggered by Digdig in 2.13 and its outcomes do not include RELOAD 14 in the way s213 implied. **The brother dialogue is the visible symptom in the 4-item menus, not the cause of the block.** Removing the brother would not make Digdig go to 2.14 — it would only silence the dialogue.

---

## 0. Terminology (as used here)

- **VAR110** = byte var 110 at `0x020039fe`. `0` = no brother, `1` = brother met ("not Arnie"), `2` = brother crying, `3` = brother following happily. Set only by the 2.12 sel-5 patch (`0x080640c6` → 3); cleared only by the 2.10 reunion (`0x080621a4` → 0).
- **VAR96** = byte var 96 at `0x020039f0`. Two different writers share this one byte (see §3): the word-use native (transient 1/2) and the room loop (consumed from `[0x03002c40]`).
- **`[0x03002c40]`** = the "pending VAR96" cell. The room loop's op `0x41` **moves** (copies, then clears the source to 0) one byte from here into VAR96 each frame.
- **Produced selector** = u16 at `0x03001fac`, written by the tile selector (`0x0800761c`), the record scan, and the word-reaction natives (`0x08049f54` / `0x08049fbc`). The room dispatch SWITCH reads it.
- **"4-item menu"** = the Ham-Chat action menu (Hamha / Hif-hif / Tack-Q / Digdig), op `0x24` cnt=4, table `0x084aab54`. Opened by room sel handlers (sel-2 A-branch, sel-3, sel-4, sel-7 FLAG684/685 branch, …). **Not** the full learned-word list.
- **"6-item menu"** = sel-7's other menu (op `0x24` cnt=6, ids `0x08065bcc`), opened when FLAG684==0 AND FLAG685==0.
- **"9-item destination menu"** = the Digdig destination menu, routine `0x08057191` (op `0x24` cnt=9, ids `0x08057078`).

---

## 1. The Digdig-word dispatch (deliverable 1)

### 1.1 What the parent actually opened: a room menu, not the Ham-Chat word list

At feet (10,15) the overlay reported `SEL=7 (feet zone)`. X therefore ran the **2.13 sel-7 handler** (`0x0806554e`), not the full word list. Sel-7 branches on the shop flags:

```
0x0806554e: FLAG[684]==1 -> 0x08065610
0x08065556: FLAG[685]==1 -> 0x08065610
0x0806555e: CALL 0x084a9eee ; 6-item menu (cnt=6, ids 0x08065bcc)
0x08065563: MENU cnt=6
0x0806556d: SWITCH n=6 -> [0x0806558c, 0x08065596, 0x080655a0, 0x080655d0, 0x080655ec, 0x080655fe]
```

The parent has **FLAG685==1** (failed Rock purchase: "You don't have enough sunflower seeds!"), so sel-7 took the **FLAG684/685 branch to `0x08065610`**, which opens the **4-item menu**:

```
0x08065610: CALL 0x084a9eee
0x08065615: MENU cnt=4 (ids 0x084aab26)
0x0806561f: SWITCH n=4 -> [0x08065636, 0x08064ac3, 0x08065648, 0x08064ae1]
```

The same 4-item menu shape appears in the sel-2 A-branch (`0x08064a8e`, SWITCH `[0x08064ab4, 0x08064ac3, 0x08064ad2, 0x08064ae1]`), sel-3 (`0x08064c5a`, SWITCH `[0x08064ab4, 0x08064ac3, 0x08064ad2, 0x08064c80]`), and sel-4 (`0x08064c96`, SWITCH `[0x08064ab4, 0x08064ac3, 0x08064cbc, 0x08064ae1]`). Cases 1/2/4 are **shared code** across these menus.

### 1.2 The menu-case pattern: word use, then brother routine

Every 4-item menu case is two calls:

| case | handler | word-use call | then |
|---|---|---|---|
| 1 Hamha | `0x08064ab4` | `CALL 0x084ad5f5` | `0x08064ab9: CALL 0x0805738b` (brother, full check incl. VAR110==1) |
| 2 Hif-hif | `0x08064ac3` | `CALL 0x084ad6a0` | `0x08064ac8: CALL 0x08057399` (brother, VAR110==2/3 only) |
| 3 Tack-Q | `0x08064ad2` | `CALL 0x084ad8bc` | `0x08064ad7: CALL 0x08057399` |
| 4 Digdig | `0x08064ae1` | `CALL 0x084ae8c1` | `0x08064ae6: CALL 0x08057399` |

The same pattern holds in the sel-7 FLAG684/685 menu (case 2 = `0x08064ac3`, case 4 = `0x08064ae1`, both shared) and in 2.12's menus (`0x08063b56`, `0x08063b87`, `0x08063b96`, `0x08063ba5`, `0x08063c5a`, `0x08063d6b`, `0x08063f3f`, `0x080641e3` all CALL `0x0805738b`/`0x08057399`) and in 2.9's menus. **The brother routine is a post-word-use epilogue in the menu case, not part of the word's own dispatch.**

### 1.3 The Digdig use routine itself (`0x084ae8c1`) — no sel-3, no menu, no reload

```
0x084ae8c1: 1c d1 9e 04 08   CALL native 0x08049ed1  (fn at 0x08049ed0, Thumb)
0x084ae8c6: 29 60 00         selector = VAR[96]
0x084ae8c9: 0c d3 e8 4a 08   JUMP 0x084ae8d3
0x084ae8d3: 1d 02 dd e8 4a 08 e7 e8 4a 08   SWITCH n=2 -> [0x084ae8dd, 0x084ae8e7]
  sel 1 (VAR96==1): 0x084ae8dd: CALL 0x084b45f3 -> CALL 0x084b80ef (FLAG[20]=0, FLAG[21]=1)
                                  -> JUMP 0x084b4602 -> CALL 0x084b1c65 (op 0x06 LZ77 loads)
                                                       -> JUMP 0x084b80ac (op 0x06, yield, return)
  sel 2 (VAR96==2): 0x084ae8e7: CALL 0x084b45fd -> CALL 0x084b80cf (FLAG[20]=0, FLAG[21]=0)
                                  -> JUMP 0x084b4602 (same tail as sel 1)
  shared tail 0x084ae8ec:
    0x084ae8ec: 1a 00 b0 c6 46 08   TEXT -> 0x0846c6b0: '[red][fa 04][normal]!'  ("Digdig!")
    0x084ae8f2: 41 01 60 00 50 1f 00 03   op 0x41: VAR[96] = byte at [0x03001f50] (MOVE: clears source)
    0x084ae8fa: VAR[96]==2 -> 0x084ae95e   (fail animation: set-anim ent 10, place ent 11/12, yield, return; NO text)
    0x084ae904: (VAR96==1) dig animation: op 0x13, set-anim ent 10, place ent 11, 0x3e, yield, 0x3c, 0x19,
                op 0x13, set-anim ent 10, place ent 11, 0x3e, yield, 0x3c
    0x084ae95d: return
```

Hamha (`0x084ad5f5` → cont `0x084ad607`), Hif-hif (`0x084ad6a0` → cont `0x084ad6b2`), and Tack-Q (`0x084ad8bc` → `0x084ad8cb` → cont `0x084ad8dd`) have the **identical shape**: CALL `0x08049ed1`, `selector = VAR[96]`, SWITCH n=2 (sel 1 → CALL `0x084b45f3` / `0x084b1b7c`; sel 2 → other callee), then a shared tail with the word's shout text, op `0x41` (VAR96 = `[0x03001f50]`), and a VAR96==2 branch. **No word-use routine writes selector 3, opens a menu, or reloads.** The word-use routines are called from 112–345 sites each (all the room menu cases); they are not the Ham-Chat menu dispatch.

### 1.4 The native `0x08049ed0` (Thumb) — sets VAR96 = 1 or 2 only

Properly disassembled (the earlier garbage disassembly was a misaligned Thumb/ARM mixup; the function starts at `0x08049ed0` with `push {r4,r5,r6,r7,lr}`). Literals resolved: `0x02003990` (byte-var base), `0x03002d88` (entity array), `0x03002bfc` (player entity index cell), `0x03001f40` (follower entity index cell).

```
r7  = byte var 18 (VAR[18], the interaction-entity register)
r3  = entity[player]            (index = byte at [0x03002bfc], stride 0x68)
r5  = byte at [0x03001f40]      (follower entity index; 0 = none)
r4  = entity[follower]
r3  = u16 at player+0x50, minus 0x47 (71)
if VAR18 <= 7 and follower != 0: r3 += (u16 at follower+0x50, minus 71)
if VAR18 > 7 and -8 < r3 < 0:     r3 = u16 at entity[VAR18]+0x50, minus 71
VAR96 = (r3 > 0) ? 1 : 2          (stored to [0x02003990+0x60] = [0x020039f0])
```

So the native is a **"can this word work here?"** test: it reads a u16 at entity offset `+0x50`, compares against 71, and reports 1 (works) or 2 (fails) in VAR96. The exact semantics of entity `+0x50` are **unpinned (provisional)** — it is plausibly a per-entity "word/tile" value set by the movement/tile code (in 2.8 the Digdig "feet zone" determines it), but no writer of entity `+0x50` was traced in this session. **What is proven is the output range: 1 or 2, never 3, and the store target is the VAR96 byte var only — not `[0x03002c40]`, not the produced selector.**

Two sibling natives (`0x08049f54`, `0x08049fbc`) call `0x08049ed0` and then write the produced selector `[0x03001fac]` = 1 or 2 (or VAR96). They also never produce 3.

### 1.5 The 2.13 room loop and dispatch — where sel-3 would have to come from

```
0x0806465a (room loop):
  0x05 yield; 0x21 wait-for-interaction
  0x0806465c: op 0x41  (cnt=1, var=96, src=[0x03002c40])   VAR96 = [0x03002c40]; clears [0x03002c40]
  0x08064664: VAR[96]==0 -> 0x08064689 (dispatch)
  0x0806466e: op 0x28  (selector = byte at [0x03002c40])
  0x08064673: SWITCH n=5 -> [0x0806465a (loop), 0x08064a6a (VAR96=1), 0x08064a46 (VAR96=2),
                              0x080646b0 (VAR96=3), 0x0806465a (loop)]   ; indexed by VAR96
0x08064689 (dispatch):
  SWITCH n=8 -> [0x08064af0 sel-1, 0x08064bc7 sel-2, 0x08064c5a sel-3, 0x08064c96 sel-4,
                 0x08064ceb sel-5, 0x080654c3 sel-6, 0x0806554e sel-7, 0x08065678 sel-8]
```

Sel-3's handler (`0x08064c5a`) is real and its case 4 (`0x08064c80`: WORDVAR34=144, WORDVAR35=144, CALL `0x084ae77c`, CALL `0x08057210`, **RELOAD 14** at `0x08064c94`, spawn tile (18,18)) reloads to 2.14 **without calling the brother routine**. But the dispatch reads the **produced selector** (`[0x03001fac]`), and in 2.13 that value can only come from:

- Tile A/B — **no sel-3 tile in 2.13** (s213 attribute map; confirmed: only sel-1 `0x0401`, sel-2 `0xf880`, sel-4 `0x0004`, sel-8 `0x0008` tiles exist).
- Records (X-press) — **no sel-3 record in 2.13** (only ent 16 sel 5 and ent 28 sel 7 records; ent 19/28 inactive).
- Word-use natives — write **1 or 2 only** (§1.4).

**Therefore sel-3 is unreachable in 2.13 by any traced mechanism. The s213 "BACKUP — Digdig word → sel-3" is invalid; the handler outcome was traced correctly, but the word→sel-3 dispatch does not exist.**

---

## 2. The brother's interception (deliverable 2)

### 2.1 The routine: `0x0805738b` / `0x08057399` — a pure VAR110 dispatch

Entry `0x0805738b` (called by menu case 1 / Hamha):

```
0x0805738b: VAR[18]=13                       ; speaker = brother (ent 13)
0x0805738f: VAR[110]==1 -> 0x080573b2
0x08057399: VAR[18]=13                       ; (direct entry for menu cases 2-4; skips the ==1 check)
0x0805739d: VAR[110]==2 -> 0x08057450
0x080573a7: VAR[110]==3 -> 0x0805745f
0x080573b1: return                            ; VAR110==0: silent return
```

Branches (all: `CALL 0x084b6803`, `0x1a` text, `0x19`, `0x1f` return — **no flag/var write, no menu, no choice, no reload**):

| VAR110 | target | text (stream) | effect |
|---|---|---|---|
| 1 | `0x080573b2` | `0x08475ae0`: "Wai…wait a minute!?! [callback 01]You…you're not Arnie! [wait-line][callback 02]Where's Arnie! Arnie? Arnie?" | then **VAR110=2** (`0x08057400`), ent 14 placed, VAR40==9 check |
| 2 | `0x08057450` | `0x08475b5e`: "[callback 05]Waaaaaaaah! Waaaaaaaah! Waaaaaaaah!" | none |
| 3 | `0x0805745f` | `0x08475b84`: "[callback 01]Um…will you take me to my house, please?" | **none** |
| 0 | fall-through | (none) | silent return |

The text pointer `0x08475b84` is referenced by exactly **one** walked `0x1a`/`0x1b` in the whole ROM (`0x08057464`), and `84 5b 47 08` occurs exactly **once** as raw bytes — this is the sole site. (The ellipsis is byte `0xd1` ("…"), which is why ASCII searches for "take me to my house" returned 0 hits.)

### 2.2 What the check is — and is not

- **It is a VAR110 test only.** No position, stance, facing, distance-to-brother, flag, or room test is present in the routine or in any caller. The routine does not read the follower's position, the player's tile, or any flag.
- **It is script, not native.** The interception lives in the menu cases (which CALL the routine after the word use). The word-use native (`0x08049ed0`) does not check VAR110, does not reference the brother, and does not show dialogue.
- **It fires after ANY word in the 4-item menus** (Hamha, Hif-hif, Tack-Q, Digdig all route through it in cases 1–4), not specifically for Digdig. With VAR110==3, using *any* word from a 4-item menu ends with "take me to my house, please?".
- **Callers** (op `0x1e` CALL to `0x0805738b` / `0x08057399`, whole ROM): 2.13-rooted at `0x08064ab9`, `0x08064ac8`, `0x08064ad7`, `0x08064ae6`, `0x08064bbd`, `0x08064cde`; 2.12-rooted at `0x08063b56`, `0x08063b87`, `0x08063b96`, `0x08063ba5`, `0x08063c5a`, `0x08063d6b`, `0x08063f3f`, `0x080641e3`; plus 2.9-rooted callers. All are menu cases.
- **VAR110 writes in the whole ROM (op `0x2d`, exactly 4):** `0x08057400`=2 (the ==1 branch above), `0x080621a4`=0 (2.10 reunion), `0x08063aa1`=1 (2.12 first meeting), `0x080640c6`=3 (2.12 sel-5 patch, flag 260=1). **No VAR110 write is rooted in 2.13 — no VAR110 change is available in 2.13 by script.**

### 2.3 Which menus do and do not call it (2.13)

| menu / case | calls brother routine? |
|---|---|
| sel-2 A-branch 4-item, cases 1–4 (`0x08064ab4`/`ac3`/`ad2`/`ae1`) | **yes** (all four) |
| sel-3 4-item, cases 1–3 (`0x08064ab4`/`ac3`/`ad2`, shared) | yes |
| sel-3 4-item, **case 4 Digdig (`0x08064c80`)** | **no — RELOAD 14 directly** |
| sel-4 4-item, cases 1/2/4 (shared) | yes |
| sel-7 FLAG684/685 4-item, cases 2/4 (shared `0x08064ac3`/`0x08064ae1`) | yes |
| sel-7 FLAG684/685 4-item, case 1 (`0x08065636`: Hamha-use, FLAG684=0, FLAG685=0, JUMP sel-5 shop) | no |
| sel-7 FLAG684/685 4-item, case 3 (`0x08065648`: boy 'Whoa…', see §5) | no |
| **sel-7 6-item menu (FLAG684==0 AND FLAG685==0), case 4 Digdig (`0x080655d0`)** | **no — Digdig-use then JUMP `0x080655da`** |
| sel-7 6-item menu, cases 1/2 (Hamha/Hif-hif use) | no |

**The parent's Digdig→brother observation at (10,15) came from the sel-7 FLAG684/685 4-item menu** (FLAG685==1 from the failed Rock purchase routed sel-7 there; its case 4 is the shared `0x08064ae1`, which CALLs the brother routine at `0x08064ae6`). Had FLAG685 been 0, sel-7 would have opened the 6-item menu, whose Digdig case does **not** call the brother routine — but it also does **not** go to 2.14 (see §3).

---

## 3. Any bypass? (deliverable 3)

**Short answer: there is no bypass that makes Digdig reach 2.14 while VAR110==3 — and Digdig reaches 2.14 in 2.13 at no VAR110 value. The brother is not the operative block for 2.14; the Digdig→2.14 route does not exist in 2.13.**

Tested candidates:

| candidate | result |
|---|---|
| Specific stance/tile (Digdig only intercepted when brother within N tiles; a particular tile; a facing) | **No.** The interception routine reads only VAR110. No position/stance/facing/distance input exists in the routine or its callers. The brother's interception fires from any tile, any facing, in any 4-item menu case. |
| A flag that must be set first | **No.** No flag is read by the interception routine. The only flag-gated variation in 2.13 menus is FLAG684/685 (which menu sel-7 opens) and FLAG687 (sel-7 cases 5/6) — none of them changes the brother routine or enables a Digdig→2.14 path. |
| A dialogue choice in the brother's interception | **No.** The VAR110==3 branch is a single `0x1a` text + `0x19` + `0x1f`. No menu, no choice, no branch. |
| A VAR110 change available in 2.13 | **No.** Zero VAR110 writes are rooted in 2.13 (§2.2). VAR110 can only change in 2.12 (→1, →3) or 2.10 (→0, reunion). |
| Sel-7 6-item menu Digdig (FLAG684==0, FLAG685==0) — avoids the brother call | **Avoids the dialogue, but does not reach 2.14.** Case 4 (`0x080655d0`) is just `CALL Digdig-use; JUMP 0x080655da` (post-case: FLAG687 check → `0x08064e21`). It plays the dig animation and returns to the loop. No reload. |
| Sel-3 menu case 4 Digdig — avoids the brother call and reloads | **Unreachable.** Sel-3 has no tile, no record, and no word-produced selector in 2.13 (§1.5). |
| VAR96==3 destination menu → choice 6 (VAR15=14) → 2.14 | **Not triggerable by Digdig in 2.13 (see §4).** The handler exists and *can* reach 2.14, but nothing in 2.13 sets the trigger. |

**The one real (but untriggered) 2.14 mechanism in 2.13 is the VAR96==3 destination-menu handler** (§4). If it could be triggered, choice 6 would go to 2.14 — but Digdig does not trigger it, and no other 2.13 code path was found that does.

---

## 4. The VAR96==3 destination menu — the only 2.14-capable path in 2.13, and why Digdig does not open it (deliverable 4 context)

### 4.1 The handler (`0x080646b0`, reached from the room loop when VAR96==3)

```
0x080646b0: CALL 0x08057191        ; 9-item destination menu
0x080646b5: selector = VAR[96]
0x080646b8: SWITCH n=4 -> [0x080646cf, 0x080646d6, 0x080646e0, 0x080646e5]
0x080646ca: JUMP loop (0x0806465a)
  VAR96=1 -> 0x080646cf: CALL 0x084a9fcc, LOAD scene 2     (subscene = VAR[15], see below)
  VAR96=2 -> 0x080646d6: CALL 0x0804e2fc (op 0x41: VAR96 = [0x03002cb5]), JUMP loop
  VAR96=3 -> 0x080646e0: JUMP loop (do nothing)
  VAR96=4 -> 0x080646e5: CALL 0x084a9fcc, LOAD scene 10    (world map)
```

### 4.2 The destination menu (`0x08057191`)

```
0x08057191: CALL 0x084a9ee0
0x08057196: MENU cnt=9 (ids 0x08057078)
0x080571a0: SWITCH n=9 -> [0x080571cb, 0x080571d4, 0x080571dd, 0x080571e6, 0x080571ef,
                            0x080571f8, 0x08057201, 0x08057206, 0x0805720b]
0x080571c6: VAR[96]=0; return
  choice 1: VAR[15]=1,  VAR[96]=1
  choice 2: VAR[15]=4,  VAR[96]=1
  choice 3: VAR[15]=8,  VAR[96]=1
  choice 4: VAR[15]=10, VAR[96]=1
  choice 5: VAR[15]=12, VAR[96]=1
  choice 6: VAR[15]=14, VAR[96]=1     <- 2.14 (VAR15 is the return-point register;
  choice 7: VAR[96]=2                    LOAD scene 2 loads subscene VAR[15])
  choice 8: VAR[96]=3
  choice 9: VAR[96]=4                  <- world map (via handler VAR96=4 -> LOAD scene 10)
```

The six VAR15 values (1, 4, 8, 10, 12, 14) are exactly the six 2.0-hub destinations (2.1, 2.4, 2.8, 2.10, 2.12, 2.14). **Choice 6 → VAR15=14 → LOAD scene 2 → 2.14 is a genuine route to 2.14 — if the destination menu opens.** Choice 9 → world map is a genuine escape from 2.13 — if the menu opens.

### 4.3 Why Digdig does not open it

The handler is entered only when the room loop reads **VAR96==3**, i.e. when **`[0x03002c40]==3`** at the moment the loop's op `0x41` runs. Three independent facts block Digdig from producing that:

1. The Digdig native (`0x08049ed0`) writes VAR96 = **1 or 2 only** (§1.4), to the byte var — **not** to `[0x03002c40]`.
2. The word-use tail's op `0x41` (VAR96 = `[0x03001f50]`) also cannot yield 3 for the loop, because the loop **immediately overwrites** VAR96 from `[0x03002c40]` on the next frame — and op `0x41` is a **MOVE**: it copies the byte and then **clears the source cell to 0** (proven by disassembling the op-`0x41` handler at `0x08003978`: after the copy loop it does `strb 0, [source]`). `[0x03002c40]` is therefore a one-shot; the loop consumes it once.
3. **No op-`0x41` in the walked ROM sets VAR96 to a constant.** Census of all 140 op-`0x41` commands targeting VAR96 (var `0x0060`): **every one has mode=1 (copy from a pointer)** — sources `[0x03002c40]` (every room loop), `[0x03001fac]` (produced selector, 2.9 only), `[0x03001f50]` (word-use result, word tails), `[0x03002cb5]` (shared `0x0804e2fc`), and scene-10 cells. There is no constant-3 write to VAR96 anywhere in script.

The only script writers of VAR96-as-a-constant are the destination menu's own choices (op `0x2d`, §4.2) and the room-transition subroutine (`0x0806d884`: VAR96=0; `0x0806d88d`: VAR96=1 — both then JUMP `0x0806d896`). Neither sets 3.

**The writer of `[0x03002c40]=3` in 2.13 was not found in this trace (open item, §7).** In 2.8 the destination menu *does* open after Digdig (per the established 2.8 return-hole finding), so a trigger exists in 2.8's context — but 2.13's VAR96==1/2 handlers (`0x08064a6a` / `0x08064a46`: FLAG127 check, op `0x0b`, CALL `0x080d0fb0` / `0x080d01c4`, CALL shared `0x080646ec`, JUMP loop) do **not** open the destination menu; they do flag/sound/particle work and return to the loop. The destination menu is a per-room VAR96==3 feature, not a universal Digdig feature. **In 2.13, Digdig's observable effect is only the dig/fail animation plus the word shout; the VAR96==1/2 handlers return to the loop with no menu and no reload.**

---

## 5. The "house" hint and the "Whoa..." response (deliverables 4 and 5)

### 5.1 "Take me to my house, please?" — a bare hint/block, not a gated step

- The VAR110==3 branch (`0x0805745f`) is: `CALL 0x084b6803`, `0x1a` text `0x08475b84`, `0x19`, `0x1f`. **It sets no flag, writes no var, opens no menu, offers no choice, and points to no destination.** There is no destination/flag tied to the line in code.
- "My house" is Arnie's house in 2.10 in story terms (the brother wants to be taken home to Arnie — the reunion destination). But the line is **not** hint-gated: there is no prior step the player must do to "unlock" it, and no subsequent step it enables. It is the game's way of saying, while the brother follows, "use a word and I will ask to go home instead." It fires on *any* word from a 4-item menu, not only Digdig.
- The VAR110==1 branch is the informative contrast: it is a *first-meeting* dialogue ("You're not Arnie!") that **advances** state (VAR110 1→2). The VAR110==3 branch advances nothing — it is a steady-state refusal/hint.

### 5.2 "Whoa..." — resolved: it was Tack-Q, not Digdig

The parent saw a single-page **"Whoa..."** dialogue **with the boy's portrait** at (10,15), uncertain whether the selected word was Digdig or Tack-Q (one Down press dropped). It was **Tack-Q (case 3 of the FLAG684/685 4-item menu)**, not Digdig:

```
sel-7 FLAG684/685 menu case 3 (0x08065648):
  VAR[1]=16, VAR[18]=16            ; speaker = boy (ent 16)
  CALL 0x084ad492
  set-anim ent 16, anim 0x086ad26a
  CALL 0x084ad506, CALL 0x084ac16d, CALL 0x084b7a23
  0x1a TEXT -> 0x08476695: 'Whoa…[end]'
  0x19, JUMP loop (0x0806465a)
```

The same shape appears in the sel-7 6-item menu case 3 (`0x080655a0`: VAR18=16, CALLs `0x084ad3f5`/`0x084ad469`/`0x084ac16d`/`0x084b7a23`, TEXT `0x08476690`: 'Ahh…[end]'). The text `0x08476695` ('Whoa…') has exactly 2 raw references in the ROM: `0x0805ffd1` and `0x0806566c` (the `0x1a` operand inside case 3 above). **The boy's 'Whoa…' is the Tack-Q-the-boy response; no word selection from (10,15) in the menus traced here produces a destination menu or a reload** — the 4-item menu's cases end in the brother routine (cases 2/4), the shop (case 1), or the boy's reaction (case 3); the 6-item menu's cases end in word-use + return to the loop (cases 1/2/4), the boy's reaction (case 3), or flag-gated shop jumps (cases 5/6).

The longer stream **"Whoa! There's nothing here!"** (stream start `0x084704dd`, with a `[callback 0d]` prefix byte; the `0x084704df` address in earlier notes is 2 bytes into the stream) is **not** the 2.13 response: it has exactly **1** raw reference in the ROM, at `0x08053aeb` (a `0x1a` in the 1.x / Clubhouse region — a Digdig-fail response in another room, not 2.13). The other "Whoa" streams (`0x0846d25a` "You think you can Tack-Q me? Think again, junior!", `0x0846d93a`, `0x0847381e`) have **zero** raw u32 references in the ROM — they are not reachable via a script `0x1a`/`0x1b` pointer as stored (they may be referenced via a computed/table pointer, or be unused; **provisional**). None of them is the (10,15) sighting: the sighting's text is the one-word 'Whoa…' (`0x08476695`) with the boy as speaker, which matches case 3 exactly.

**Consequence:** the "Whoa..." sighting was not a Digdig attempt at all — the dropped Down press landed the parent on case 3 (Tack-Q), one item above Digdig (case 4). It does not evidence any Digdig behaviour.

---

## 6. Concrete live prescription (deliverable 6)

### 6.1 Do not retry Digdig in 2.13

Digdig in 2.13 (from any menu, at any tile/facing, at any VAR110) plays the dig animation and returns to the loop. It does not open the destination menu, does not produce sel-3, and does not reload to 2.14. The brother dialogue that follows in the 4-item menus is a post-word epilogue, not the mechanism that blocks 2.14. Retrying it — including after clearing FLAG685 (which only switches sel-7 to the 6-item menu, whose Digdig case also does not reload) — cannot reach 2.14. Do not retry the sel-2 north path (boy rect, proven impassable) and do not farm seeds for the Rock (proven useless).

### 6.2 The player is in a pocket with no traced exit in the current state

Current live state: 2.13, feet (9,15), VAR40=13, VAR416=2, **VAR110=3**, FLAG685=1, seeds 15, no Oilcan. Traced exits from the 2.12/2.13/2.9 pocket in this state:

| exit | status |
|---|---|
| 2.13 sel-2 Up → 2.14 | **impassable** (boy beh-2 rect covers the trigger stance, every state — sboyn) |
| 2.13 sel-3 (Digdig) → 2.14 | **no mechanism** (this report, §1.5) |
| 2.13 sel-8 cart → 2.16 | needs Oilcan (flag 159, in 2.9, shop trigger unresolved); 2.16 exits undecoded — not a known escape |
| 2.13 → 2.12 (sel-1) → 2.9 (sel-1) | reachable, but 2.9 is a dead end in this state: sel-8 → 2.10 needs var416=7 (requires entering 2.9 from 2.10, VAR40==10 — circular); sel-9 → 2.12 is the proven deadlock; sel-7 → 2.8 needs VAR110==0 |
| 2.13 VAR96==3 destination menu → 2.14 (choice 6) / world map (choice 9) | handler exists, **trigger `[0x03002c40]=3` not found in 2.13** (§4.3) |

### 6.3 Reorder: reload a pre-brother savestate, reach 2.14 via the hub

**Digdig is unconditionally ineffective as a 2.13→2.14 route while VAR110==3 — and at any VAR110.** What must change first is not the brother's state but the **route**: 2.14 is reached via the **2.0 hub menu (choice 6 → RELOAD 14)**, not via 2.13. To get there the player must first reach the world map, which from the pocket requires the **2.8 Digdig return hole with VAR110==0** (2.9 sel-7 → 2.8, then Digdig → destination menu → world map). VAR110==0 holds only **before the brother is met** (VAR110 is set to 1 at `0x08063aa1` on first meeting the brother in 2.12).

**Earliest usable anchor: a VAR110==0 savestate in 2.8/2.9, before the brother meeting.** Named backups that exist in `~/workspace/hamtaro/savestates/`:

- `sunny2-9-var416-2-2026-11-04.State` (2.9, var416=2 — pre-brother) and `sunny2-9-east-2026-11-04.State`, `sunny2-9-cave-2026-11-04.State` — all pre-2.12, so VAR110==0 (verify live from the overlay before acting).
- `sunny2-8-east-2026-11-04.State`, `sunny2-8-cave-2026-11-04.State` (2.8, VAR110==0).
- **Do NOT use** `sunny2-12-fed-2026-11-04.State` (slot 3) for the escape: it is VAR110==2 (brother met, crying), and 2.9 sel-7 with VAR110==2 loops ("Waaaaaaaah!") instead of reloading to 2.8. It is useful later for the brother chain (monkey already fed, flag 259=1) but not for the VAR110==0 escape.

**Sequence from the anchor (VAR110==0, in 2.9):**

1. 2.9 → **sel-7** (X the brother; VAR110==0 fall-through → CALL `0x0804e00e` (VAR96=3), FLAG 690=0, **RELOAD 8 → 2.8**). (Note: this is the one place VAR96=3 *is* set by script — in the 2.9 sel-7 handler, for the 2.8 return hole — not by Digdig.)
2. 2.8 → **Digdig** (return hole, zone 7) → 9-item destination menu → choice for the world map (per the established 2.8 finding: choice 7 with VAR96=3 → LOAD 10; the destination menu's choice 9 in 2.13's handler is VAR96=4 → LOAD scene 10 — confirm the 2.8 choice mapping live from the menu labels before selecting).
3. World map → **Sunny Peak** → 2.0 hub menu (VAR15==0 AND FLAG2==1) → **choice 6 → RELOAD 14 → 2.14**. (Verify live that the 2.14 choice is offered; the hub menu-predicate table `0x084aab54` is undecoded — provisional.)
4. 2.14 Liber-T chain (per s213): read VAR125 (`0x02003a0d`) and VAR416 (expect VAR416=0 on first visit); sel-5 NPC at (14,14), menu case 5 twice → VAR416 0→1→2; find the sel-6/9/10 trigger → VAR416=4 + VAR56=1 + VAR125=1; sel-4 NPC at (14,11), menu case 5 Pakapaka → VAR416=5 → Liber-T → auto RELOAD 20 → 2.20; Lovedove (VAR40==14); 2.20 sel-2 (FLAG13==1 — verify live) → 2.11; 2.11 sel-2 → 2.1; 2.1 sel-1 Digdig case 4 (FLAG235==1) → world map.

**Prerequisites check for the anchor:** reaching 2.14 via the hub needs only Sunny Peak unlocked (flag 65, already set) and first-visit VAR125=0. The monkey/bananas/brother chain (flags 160/259/260, VAR110) is **not** a prerequisite for 2.14 — it is a prerequisite for the **Arnie reunion** (2.10, VAR110==3), which comes after.

### 6.4 Open routing problem (flagged, not solved): brother pickup → 2.10

After 2.14 → … → 2.1 → Digdig → world map → hub, the player must pick up the brother (2.12 sel-5 patch → VAR110=3) and then reach 2.10 for the reunion. **The exit from the 2.12/2.13/2.9 pocket to 2.10 with VAR110==3 is not yet traced.** Picking up the brother re-enters the same pocket (2.12 sel-1 → 2.9 dead end; 2.12 sel-2 → 2.13 blocked; 2.9 sel-8 needs var416=7). The reunion itself (2.10 sel-4, `0x08061cf7`) requires VAR110==3, so the player cannot simply go to 2.10 first and fetch the brother later. **Do not assume the brother-pickup → 2.10 path works; it needs its own trace before the reunion is attempted.** Candidates for that follow-up trace (in priority order): the Oilcan/cart route (2.13 sel-8 → 2.16, exits undecoded; 2.9 sel-14 Oilcan shop trigger unresolved); the exact condition that enables 2.9 sel-8 (var416=7 — is VAR40==10 the only setter, or is there another?); whether any flag/state lifts the boy's beh-2 record (live test: read ent 16's live position/record state after Liber-T / after VAR56=1); and the Ham-Chat (full word list) menu's selection dispatch (untraced — it calls the same word-use routines, which set no selector, so it is unlikely to produce sel-3, but the dispatch itself was not walked).

**Checkpoint discipline for the reorder:** before leaving 2.13, the current slot-9 checkpoint (`sunny2-13-boyblock-2026-11-05.State`, md5 `87bd9cca…`) is already saved — keep it as the "pocket" anchor so the pre-brother reorder can be abandoned and the pocket re-entered if the follow-up trace finds a pocket exit. Save the new hub/2.14 checkpoint under a fresh named slot when 2.14 is reached, and back it up by name immediately (slot files have drifted before — verify md5).

---

## 7. Open items and provisional labels

- **[OPEN]** The writer of `[0x03002c40]=3` (destination-menu trigger) in 2.13. Not found in script (no constant-3 VAR96 write; Digdig native writes 1/2 only). Possibly set by a room transition entering 2.13 with VAR96=3, or by an untraced native. Until found, the destination menu is not a usable Digdig route in 2.13.
- **[PROVISIONAL]** Entity `+0x50` semantics in native `0x08049ed0` (the "word works here?" value, threshold 71). Output range (1/2) is proven; what `+0x50` holds (tile/zone/word value) is not.
- **[PROVISIONAL]** The 2.0 hub menu offering 2.14 as choice 6 live (menu-predicate table `0x084aab54` undecoded). Verify live before relying on it.
- **[PROVISIONAL]** The "Whoa! You think you can Tack-Q me?" (`0x0846d25a`), "Whoa, man! …deliver…" (`0x0846d93a`), and "Whoa… headgear, Cappy" (`0x0847381e`) streams have zero raw u32 references — they may be table/computed-pointer text or unused. They are not the (10,15) sighting (that is `0x08476695`, proven).
- **[PROVISIONAL]** Whether any flag/state lifts the boy's beh-2 collision record. sboyn proved the record and the movement iterator; a live test across flag states (after Liber-T, VAR56=1) was not done.
- **[NOT TRACED]** The Ham-Chat full-word-list menu's selection dispatch (how a chosen word maps to its use routine). The use routines themselves set no selector, so a sel-3 production there is unlikely, but the dispatch was not walked.
- **[CORRECTION to s213]** §6b / "BACKUP — Digdig word → sel-3 → RELOAD 14": the handler (`0x08064c5a`, case 4 `0x08064c80` → RELOAD 14) is correct, but the word→sel-3 dispatch does not exist. Do not encode Digdig→sel-3 as AP logic, and do not retry it live.
- **[CORRECTION to the live model]** Digdig in 2.12/2.13 "being intercepted by the brother" is accurate as an observation (the brother dialogue appears), but the mechanism is the menu-case epilogue (§2), and the dialogue is not what prevents 2.14 — Digdig has no 2.14 effect in 2.13 regardless of VAR110.

---

## 8. Address index (all verified in this trace)

| item | address |
|---|---|
| Brother routine entry (full check) | `0x0805738b` |
| Brother routine direct entry (cases 2–4) | `0x08057399` |
| VAR110==1 branch ("not Arnie", →VAR110=2) | `0x080573b2`; VAR110=2 write `0x08057400`; text `0x08475ae0` |
| VAR110==2 branch ("Waaaaaaaah!") | `0x08057450`; text `0x08475b5e` |
| VAR110==3 branch ("take me to my house") | `0x0805745f`; text `0x08475b84` (sole ref `0x08057464`) |
| Digdig use routine | `0x084ae8c1`; cont `0x084ae8d3`; SWITCH n=2 `0x084ae8d3` |
| Word-use native (VAR96=1/2) | `0x08049ed0` (call target `0x08049ed1`, Thumb) |
| Digdig shout text | `0x0846c6b0` ('[red][fa 04][normal]!') |
| Digdig VAR96==2 (fail) branch | `0x084ae95e` (animation only, no text) |
| 2.13 room loop | `0x0806465a`; op `0x41` VAR96=[`0x03002c40`] at `0x0806465c`; VAR96 SWITCH n=5 at `0x08064673` |
| 2.13 dispatch SWITCH n=8 | `0x08064689` → sel-3 handler `0x08064c5a` |
| sel-3 case 4 Digdig → RELOAD 14 | `0x08064c80`; RELOAD at `0x08064c94` |
| VAR96==3 handler (destination menu) | `0x080646b0` |
| Destination menu (9-item) | `0x08057191`; choices `0x080571cb`–`0x0805720b` (choice 6: VAR15=14, VAR96=1; choice 9: VAR96=4) |
| VAR96==3 SWITCH n=4 outcomes | `0x080646cf` (LOAD scene 2), `0x080646d6`, `0x080646e0`, `0x080646e5` (LOAD scene 10) |
| VAR96==1 handler | `0x08064a6a`; VAR96==2 handler `0x08064a46`; shared tail `0x080646ec` |
| 2.13 sel-7 handler | `0x0806554e`; 6-item menu `0x08065563`; FLAG684/685 branch `0x08065610` (4-item menu `0x08065615`) |
| sel-7 6-item Digdig case (no brother call) | `0x080655d0` |
| sel-7 FLAG684/685 case 3 (boy 'Whoa…') | `0x08065648`; text `0x08476695` |
| sel-7 FLAG684/685 case 1 (Hamha, clears shop flags) | `0x08065636` |
| 4-item menu Digdig case (shared) | `0x08064ae1`; brother call `0x08064ae6` |
| op `0x41` handler (MOVE + clear source) | `0x08003978` (native) |
| Room-transition subroutine (VAR96=0 / =1 entries) | `0x0806d884` / `0x0806d88d`; body `0x0806d896` |
| VAR110 writes (whole ROM, op `0x2d`) | `0x08057400`=2, `0x080621a4`=0, `0x08063aa1`=1, `0x080640c6`=3 |
| "There's nothing here!" stream | `0x084704dd`; sole raw ref `0x08053aeb` (1.x region, not 2.13) |
| "Whoa… you've opened my eyes…" / "Whoa, man! …deliver…" / "Whoa! …Tack-Q me?" | `0x0847381e` / `0x0846d93a` / `0x0846d25a` — zero raw refs (provisional) |
