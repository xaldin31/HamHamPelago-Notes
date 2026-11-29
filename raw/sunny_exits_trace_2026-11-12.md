# Sunny Peak exits trace — 2.14 → world map / 2.7 (2026-11-12)

Static trace (hamtools g11_lib; file offset = GBA addr − 0x08000000). NO emulator, NO ROM writes, NO live state.
Live context: 2.14, var125=4, FLAG472=1, FLAG137=0. Next step: minecart in 2.7 → 2.8 gate → var125=7 → return to 2.14 → SEL-7 lesson → FLAG137=1, var125=8.

**HEADLINE: There is NO natural exit from 2.14 to the world map or to 2.7.**
2.14's only room exits are RELOAD 15 → 2.15 (dead-end loop, non-functional live) and
RELOAD 20 → 2.20 (via the SEL-4 Pakapaka fragment). The 9-item destination menu
(LOAD scene 10 / LOAD scene 2) is DEAD in 2.14 — it needs the face-dispatch selector
[0x03002c40] = 4, and nothing in the ROM writes 4 there.
**The working route out is the Pakapaka re-run: 2.14 → 2.20 → 2.2 → SEL-5 → world map → var15=7 → 2.7.**
See §6 for the exact live recipe. The var125 regression (4→2) it causes is harmless
(the 2.8 gate checks only FLAG472 and FLAG165, not var125; it sets var125=7).

---

## 1. 2.14 SEL→handler table

Main loop **0x08065c6a**. Feet SWITCH **n=10 @0x08065c99**. Face dispatch: op 0x28 → SWITCH **n=5 @0x08065c83**.

Main loop layout (linear decode, confirmed):
```
0x08065c6a: OP05
0x08065c6b: PLAYERLOOP
0x08065c6c: OP41  selector->VAR96        (pc 0x08065c6c = OP41 itself; loop parks here between frames)
0x08065c74: BR var96==0 -> 0x08065c99     (feet SWITCH)
0x08065c7e: op 0x28                       (selector = byte at [0x03002c40])
0x08065c83: SWITCH n=5 targets=[0x08065c6a (loop), 0x08065d30, 0x08065d0c, 0x08065cc8 (menu), 0x08065c6a (loop)]
0x08065c99: SWITCH n=10 (feet)
```

### Feet SWITCH (selector = produced SEL, 0x03001fac; 1-based: target = table[SEL−1])

| SEL | Handler | What it does | Destination |
|-----|---------|--------------|-------------|
| 1 | 0x08065e6b | generic 4-item menu | — (in-room) |
| 2 | 0x08065e17 | CALL, CALL, **RELOAD 15** @0x08065e21 | **2.15** |
| 3 | 0x08065d54 | NATIVE 0x08049859 + op 0x23/0x22 ×4, JMP main loop | — (NOT an exit; see §1.1) |
| 4 | 0x08065ef3 | ent 19 menu (items [1,2,3,4,69,0]); item 5 Pakapaka → fragment 0x08066355 → cutscene → SETVAR var125=2 @0x080669a2 → **RELOAD 20** @0x080669a6 | **2.20** |
| 5 | 0x08065eb7 | ent 16 menu (items [1,2,3,4,57,0]); item 5 Hamigos → handler 0x0806634b | — (in-room; var125=1 chain) |
| 6 | 0x08065fce | op 0x3c gate → shared fragment 0x08065fec | — (in-room; var125=1 chain) |
| 7 | 0x08065f87 | Panda (SEL-7); predicate / give / lesson | — (in-room; var125=3/4/8 chain) |
| 8 | 0x08065e91 | generic 4-item menu | — (in-room) |
| 9 | 0x08065e23 | NATIVE 0x08020769 (JNE) + CALLs → shared fragment 0x08065fec | — (in-room) |
| 10 | 0x08065fdd | op 0x3c gate → shared fragment 0x08065fec | — (in-room) |

### Face dispatch (selector = [0x03002c40], 1-based)

| Selector | Target | What it does |
|----------|--------|--------------|
| 1 | 0x08065c6a | main loop (no-op) |
| 2 | 0x08065d30 | CALL 0x080d0fb0 (dialogue/word-use) |
| 3 | 0x08065d0c | CALL 0x080d01c4 (learn routine) |
| 4 | 0x08065cc8 | CALL 0x08057191 (9-item destination menu) → SEL=VAR96 → SWITCH n=4 → VAR96=1 → 0x08065ce7 **LOAD scene 2**; VAR96=4 → 0x08065d01 **LOAD scene 10** |
| 5 | 0x08065c6a | main loop (no-op) |

### 2.14 LOAD/RELOAD inventory (DFS from entry)

- **LOAD scene 10 @0x08065d0a** — face-SEL target[3], i.e. behind the destination menu (dead, §2).
- **LOAD scene 2 @0x08065cf0** — face-SEL target[0], behind the destination menu (dead, §2).
- **RELOAD 20 @0x080669a6** — Pakapaka fragment tail → **2.20** (the only usable exit).
- **RELOAD 15 @0x08065e21** — SEL-2 handler → **2.15** (dead end, §3).
- **NO handler in 2.14 LOADs scene 10 directly, and NO handler RELOADs to 2.1, 2.2, or 2.7.**

### 1.1 SEL-3 handler 0x08065d54 (the tile-B strip (8–10,23)) — NOT an exit

Linear decode (confirmed):
```
0x08065d54: NATIVE 0x08049859     (direction-flag reader: flag10=Right, flag11=Left, flag12=Up, flag13=Down)
0x08065d59: op 0x23
0x08065d5e: op 0x22
0x08065d67: op 0x23
0x08065d6c: op 0x22
0x08065d75: op 0x23
0x08065d7a: op 0x22
0x08065d83: op 0x23
0x08065d88: op 0x22
0x08065d91: JMP 0x08065c6a        (main loop)
```
Four op 0x23/op 0x22 pairs, then JMP back to the main loop. **No RELOAD, no LOAD, no exit.**
It is a direction-held tile interaction (the tile-B strip at (8–10,23)): the NATIVE reads the
held direction flags and the op 0x23/0x22 pairs are conditional branches on them — an
in-room movement/animation (most likely a "turn Hamtaro to face / shuffle" interaction).
Do not spend live time on it expecting a room change.

---

## 2. The 9-item destination menu (0x08057191) — why var96=4 did not open it

### 2.1 Where the menu is evaluated

**There is NO "BR var96==4" in 2.14's main loop.** The `BR var96==4 → 0x0805dc0b`
belongs to **2.7's** main loop (0x0805db9f), not 2.14's. In 2.14 the menu is reached
only through the face dispatch:

```
main loop 0x08065c6a:
  OP41            VAR96 = byte at [0x03002c40]        (the "input subtype" cell)
  BR var96==0 -> feet SWITCH @0x08065c99
  op 0x28         selector = byte at [0x03002c40]
  SWITCH n=5 @0x08065c83, 1-based:
      selector 4 -> table[3] = 0x08065cc8
          0x08065cc8: CALL 0x08057191   (9-item destination menu)
                      SEL=VAR96
                      SWITCH n=4:
                          VAR96=1 -> 0x08065ce7  LOAD scene 2
                          VAR96=2 -> 0x08065cf2  CALL (routine)
                          VAR96=3 -> 0x08065cfc  loop
                          VAR96=4 -> 0x08065d01  LOAD scene 10 (world map)
```

The menu itself (0x08057191) is a 9-item menu with items
[138,139,140,141,142,143,95,96,103]. Picks 1–6 set var15=1,4,8,10,12,14 + var96=1
(→ LOAD scene 2, i.e. go to that Sunny Peak room); pick 7 sets var96=2; pick 8 sets
var96=3; **pick 9 sets var96=4 (→ LOAD scene 10, world map)**.

### 2.2 Why the one-shot var96=4 failed

The parent wrote **VAR96 = 4** (byte var, 0x020039f0) in 2.14's main loop; pc stayed
0x08065c6c and var96 stayed 4, but no menu opened. Two independent reasons:

1. **Wrong cell.** The face dispatch reads **[0x03002c40]** (via op 0x28), not VAR96
   (byte var 0x020039f0). Writing VAR96=4 only affects the `BR var96==0` test: with
   VAR96=4 the loop skips the feet SWITCH and falls through to op 0x28 — but op 0x28
   then reads [0x03002c40] = 0 (no button pressed) → selector 0 → SWITCH falls through
   → JMP main loop. No menu. VAR96 is a *copy*; [0x03002c40] is the *source* the
   dispatch actually consults.
2. **OP41 overwrites VAR96 every frame.** OP41 (at 0x08065c6c — exactly the pc the
   parent observed) copies [0x03002c40] → VAR96 once per loop iteration. The parent's
   pc 0x08065c6c *is* the OP41 instruction: the loop parks there after PLAYERLOOP
   yields, which is why var96 "stayed 4" in the read — OP41 had not executed yet in
   that frame. On the next frame tick OP41 runs and VAR96 reverts to [0x03002c40]
   (0–3).

### 2.3 What sets var96=4 / [0x03002c40]=4 naturally?

**Nothing in 2.14.** The whole-ROM census (var96_writer_report, 2026-11-05) found only
three writers of [0x03002c40]: 0 (per-frame clear), 1 (B), 2 (Select/L), 3 (Start/R).
No writer of 4 exists in the ROM. Corroborating live facts:
- No SEL-4 tile exists in the live Patch-B 2.14 map (face SELs are only 1, 2, 3;
  feet SELs are only 6, 9, 10 via Patch A, none via Patch B).
- Ent 19 *has* SEL-4, but talking to it opens the **feet-SWITCH SEL-4 menu**
  (Pakapaka), not the destination menu — so the NPC/record system does **not**
  write 4 to [0x03002c40]. (If it did, the loop's `BR var96==0` would be false and
  the face SWITCH would take over; the Pakapaka menu would never open. It does open,
  live, repeatedly.)
- The live VAR96=7 observation (Panda SEL-7 interaction) shows the *byte var* VAR96
  can hold tile/NPC SELs (some writer — likely the record/tile system — writes the
  SEL directly to the byte var), but that does **not** put 4 into [0x03002c40],
  which is what op 0x28 reads. The two cells are distinct.

**Verdict: the destination menu is dead in 2.14 by any button input and by any
VAR96 write. Do not spend further live time on it from 2.14.**

### 2.4 Untested intervention (if the Pakapaka route ever fails)

A holder (`event.onframestart`) writing **4 to [0x03002c40] every frame** would make
the loop take the face branch every iteration with selector 4 → CALL 0x08057191
(destination menu) → pick 9 → LOAD scene 10 (world map). This is **untested** and
risky: a persistent 4 would also suppress the feet SWITCH (no walking/exits) while
active, so it must be unregistered the moment the menu opens, and the menu's own
`SEL=VAR96` handling must not be clobbered by OP41 re-copying 4 into VAR96.
Prefer the proven Pakapaka route (§6). Only try this if that route is blocked.

---

## 3. 2.15 verdict — normal room, dead-end loop, non-functional live entry

### 3.1 Entry 0x08067530

```
CALL 0x080677ac     (flag234 guard -> RET if set; else falls through)
CALL 0x080677b5     (setup chain -> 0x080677c2: op 0x18, OP05, CALL 0x084a9f14,
                     OP06, op 0x34 x2, BRFLAG flag189 -> OP35, JMP 0x08067824 ->
                     OP05, OP06, OP35, OP06, OP35, OP05, op 0x17/0x15/0x14 series,
                     FLAG3=0, SEL=VAR431, SWITCH n=2 -> 0x080678b2/0x080678c0 ->
                     SETVAR var40=15, BRFLAG flag234, op 0x16, NATIVE 0x08049835,
                     OP35, RECORDS recl_src=0x08067a10, CALLs, op 0x13 x5, op 0x0f x2,
                     SETWORDVAR var42=40, var34=65496, var37=104, CALLs, RECORDS, RET)
RET                  (returns to main loop)
```

### 3.2 Main loop 0x0806753a (NORMAL)

```
OP05, PLAYERLOOP, OP41 -> VAR96
BR var96==0 -> feet SWITCH n=4 @0x08067569
    targets: [0x080675fc (menu), 0x08067622 (RELOAD 14), 0x0806762e (menu), 0x08067654 (menu)]
else op 0x28 -> face SWITCH n=5 @0x08067569-region
    targets: [main, 0x080675e0, 0x080675c4, 0x08067580, main]
    (0x080675c4 = CALL 0x08057191 menu path -> LOAD scene 10 @0x080675c2, dead per §2)
```

### 3.3 Exits

- **Feet SEL-2 → RELOAD 14 → back to 2.14. This is 2.15's ONLY functional exit.**
- LOAD scene 10 @0x080675c2 exists but is behind the dead destination menu (§2).
- 2.14 ↔ 2.15 is therefore a **closed loop with no onward route**.

### 3.4 Why the live entry reads a garbage pc and ignores input

The static code gives **no** explanation: the entry is a normal setup ending in RET,
and the main loop is a normal OP05/PLAYERLOOP/OP41 loop. Three observations point at
the *entry placement*, not the script:

- Hamtaro arrives at **(3,50)** — **off the 48×48 map** (rows only go 0–47). A
  Hamtaro placed outside the map cannot move and the room's tile logic cannot
  dispatch; input appears dead.
- The 2.15 setup writes **SETWORDVAR var34=65496 (= 0xFFD8 = −40)** — a negative
  pixel coordinate, consistent with an off-map / off-screen placement. (var34/var35
  are the arrival pixel coords in other rooms, e.g. 2.7's SEL-1 handler sets
  var34=96, var35=48 → arrival (12,6) in 2.8.)
- The "garbage" pc values (0x0675fca9, 0x33013302) are **not valid script addresses**
  (script code lives at 0x08000000–0x08FFFFFF); they are most likely a stale/misread
  pc (the funland log's pc read is unreliable when the game is not in a normal
  script wait) or the game sitting in a native-driven state, not a script pc.

**Verdict: do not route through 2.15.** Even if the entry were fixed, it only leads
back to 2.14. The live failure is most plausibly a vanilla off-map entry placement
from 2.14's RELOAD 15 (the entry does not set var34/var35, so 2.15 uses a default
that lands Hamtaro at (3,50)).

---

## 4. Sunny Peak room graph (DFS, follow_calls=False, from each 2/x entry)

Scene table @0x08466a00. Caveat: the DFS follows control flow, not reachability —
every room's LOAD 10 is behind the dead destination menu **except** 2.2's SEL-5
handler tail (proven live). "LOAD 10" below means "has a LOAD scene 10 somewhere in
its reachable code"; only 2.2's is directly reachable.

| Room | LOAD/RELOAD destinations (from DFS) |
|------|-------------------------------------|
| 2/0 | RELOAD 1–21 (var15 router) |
| 2/1 | LOAD10 ×2, LOAD2, RELOAD 11 |
| 2/2 | LOAD10 ×2, LOAD2, RELOAD 20, RELOAD 3 — **SEL-5 handler tail LOAD 10 is DIRECT (live-proven)** |
| 2/3 | LOAD10, LOAD2, LOAD9, RELOAD 2, RELOAD 4 |
| 2/4 | LOAD10, LOAD2, RELOAD 3, RELOAD 5, RELOAD 7 |
| 2/5 | LOAD10, LOAD2, RELOAD 4 |
| 2/6 | LOAD10 ×2, LOAD2, RELOAD 19, RELOAD 2, RELOAD 7 |
| 2/7 | LOAD10, LOAD2, RELOAD 4, RELOAD 6, RELOAD 8 |
| 2/8 | LOAD10 ×2, LOAD2, RELOAD 7, RELOAD 9 |
| 2/9 | LOAD10, LOAD2, RELOAD 10, RELOAD 12 |
| 2/10 | LOAD10, LOAD2, RELOAD 9 |
| 2/11 | LOAD10, LOAD2, RELOAD 17, RELOAD 1, RELOAD 20 |
| 2/12 | LOAD10, LOAD2, LOAD9, RELOAD 13, RELOAD 9 |
| 2/13 | LOAD10, LOAD2, RELOAD 12, RELOAD 14 ×2, RELOAD 16 |
| 2/14 | LOAD10, LOAD2, RELOAD 15, RELOAD 20 |
| 2/15 | LOAD10, LOAD2, RELOAD 14 |
| 2/16 | RELOAD 23, RELOAD 8 (cutscene-only) |
| 2/17 | LOAD10, LOAD2, RELOAD 11, RELOAD 18 ×2 |
| 2/18 | LOAD10, LOAD2, RELOAD 17 ×3, RELOAD 19 ×2 |
| 2/19 | LOAD10, LOAD2, RELOAD 18 ×3, RELOAD 6 ×2 |
| 2/20 | LOAD10, LOAD2, RELOAD 11, RELOAD 2 |
| 2/21 | LOAD 10 only (0x0804d420, debug/transition) |

**Direct (non-menu) LOAD scene 10s confirmed:** 2.2 SEL-5 handler tail
(SETVAR var15=13 @0x08058d4c → LOAD scene 10 @0x08058d50) — the **only** proven
live world-map exit in Sunny Peak. 2.8 has a second direct LOAD 10 via its feet
SEL-7 menu pick 4 (§5.3).

**Inter-room RELOAD edges relevant to the route:**
2.14 →(RELOAD 20) 2.20 →(RELOAD 2, bridge north) 2.2 →(SEL-5) world map →
(var15=7) 2.7 →(RELOAD 8, minecart) 2.8 →(gate) var125=7 →(SEL-7 menu pick 4)
world map →(var15=14) 2.14.

---

## 5. 2.7 minecart and 2.8 gate / return

### 5.1 2.7 main loop and feet SWITCH

Main loop **0x0805db9f** (note: uses direct BRs on VAR96, unlike 2.14's op 0x28):
```
0x0805db9f: OP05
0x0805dba0: PLAYERLOOP
0x0805dba1: OP41  selector->VAR96
0x0805dba9: BR var96==4 -> 0x0805dc0b    (destination menu: CALL 0x08057191,
                                          SEL=VAR96, SWITCH n=4 ->
                                          VAR96=1 -> 0x0805dc2a LOAD scene 2;
                                          VAR96=4 -> 0x0805dc40 LOAD scene 10)
0x0805dbb3: BR var96==2 -> 0x0805de74    (CALL 0x080d0fb0)
0x0805dbbd: BR var96==3 -> 0x0805de5a    (CALL 0x080d01c4 learn routine)
0x0805dbc7: SWITCH n=8 (feet)
```
Feet SWITCH n=8 @0x0805dbc7 targets:
SEL-1 → 0x0805deb4 (minecart), SEL-2 → 0x0805def9, SEL-3 → 0x0805df4c,
SEL-4 → 0x0805df86 (menu), SEL-5 → 0x0805dfac (menu), SEL-6 → 0x0805dfd2 (menu),
SEL-7 → 0x0805dffc (menu), SEL-8 → 0x0805e026 (menu).
SEL-4–SEL-8 are all 4/5-item word menus ([1,2,3,4] or [1,2,3,4,10]/[1,2,3,4,47]) —
no exits. **The only travel handlers are SEL-1, SEL-2, SEL-3.**

### 5.2 Minecart boarding (SEL-1 handler 0x0805deb4)

Decoded (from the 2→8 trace, re-confirmed in this trace's DFS):
```
0x0805deb4: (direction-gated handler; needs flag12 = Up held)
            -> RELOAD 8 @0x0805def7 -> 2.8
```
- **Trigger: stand on the feet SEL-1 cell and hold Up (I).** The handler requires
  flag12 (Up). Face-the-minecart + X is the fallback if standing on it does not
  fire (the boarding cell is a tile, not an NPC — see below).
- **Where is the SEL-1 cell?** 2.7's base attr blob (48×26) has **no feet SEL-1
  tile** — only feet SEL-3 (col 2, rows 9–20+22) and feet SEL-2 ((23,24)). But
  2.7's entry/setup contains **twelve OP35 attr patches** (0x0805dccd, 0x0805dd04,
  0x0805dd13, 0x0805dd22, 0x0805dd32, 0x0805dd3b, 0x0805dd4a, 0x0805dd59,
  0x0805dd69, 0x0805dd72, 0x0805dd81, 0x0805dd90; raw bytes show ROM sources in the
  0x0829xxxx range) — one or more of these may install the minecart SEL-1 tile.
  The RECORDS in 2.7's setup has recl_src=0x0 (no NPC records), so the minecart
  is **not** an NPC/record interaction. **Live step: dump 2.7's map on arrival and
  locate the feet SEL-1 cell(s) before boarding; if no SEL-1 tile exists, the
  boarding cell is a plain floor cell adjacent to the minecart visual — try
  standing against the minecart and holding Up.**
- **2.7 exits (verified):** SEL-1 + Up → **2.8** (RELOAD 8); SEL-2 → **2.6**
  (RELOAD 6, Down); SEL-3 → **2.4** (RELOAD 4, Left). Matches the prior trace.
- 2.7's destination menu (BR var96==4 → 0x0805dc0b) is structurally reachable in
  principle (it keys on the byte var VAR96, which can hold tile SELs live), but
  2.7 has **no SEL-4 tile or NPC**, so VAR96=4 cannot occur there either. Dead in
  practice; the minecart is the way out of 2.7.

### 5.3 2.8 gate (var125=7) and return to the world map

**Gate 0x08066c54** (sole caller @0x0805f6de, from 2.8 entry 0x0805ec20):
```
BRFLAG flag472==0 -> exit (no var125 change)
BRFLAG flag165==1 -> exit (no var125 change)
else: 2 TEXTs -> SETVAR var125=7 @0x08066c88
```
Current state (FLAG472=1, FLAG165=0) satisfies the gate. Verify in 2.8 main loop
0x0805ec2a after the minecart ride.

**Return 2.8 → world map — direct LOAD 10 via feet SEL-7 menu (CORRECTED from the
2→8 trace, which attributed it to "face dispatch"):**
- 2.8's LOAD 10 @0x0805ecd2 is the **menu path** (face-SEL target[3] via
  CALL 0x08057191) — dead per §2.
- 2.8's LOAD 10 @0x0805f24b is **direct**: it sits in the handler at 0x0805f21b
  (SETWORDVAR var34=152, var35=200, CALLs, NATIVE 0x08020769, SETVAR var37=4,
  **LOAD scene 10 @0x0805f24b**), which is target[3] of the SWITCH at 0x0805edaa
  in the **feet SEL-7 handler 0x0805ed9b** (MENU count=4 items=[1,2,3,4]).
- **Recipe: in 2.8, open the feet SEL-7 menu and pick item 4 (Down ×3, X) →
  LOAD scene 10 → world map.** (SEL-1 and SEL-8 menus also have a target[3],
  but it is 0x0805f211 = CALL + JMP loop, not an exit — only SEL-7's target[3]
  loads scene 10.)
- **Open item:** the live tile cell for feet SEL-7 in 2.8 is not yet mapped — dump
  2.8's map on arrival and locate it. Fallback if SEL-7 cannot be found: 2.8 feet
  SEL-6 → RELOAD 7 → 2.7, then walk 2.7 → 2.4 → 2.3 → 2.2 → SEL-5 → world map
  (long chain, all RELOAD edges exist per §4).

---

## 6. Shortest live route 2.14 → world map → 2.7 (and back to FLAG137=1)

**Route A (recommended — every hop is either live-proven or statically confirmed
with no gate in the way):**

| Step | Action | Verification |
|------|--------|--------------|
| 1. 2.14 → 2.20 | SEL-4 menu from (20,14) facing west (dir=3) → X 2s → menu pc 0x08065F07 → Down ×4 → **Pakapaka** → X 2s → cutscene → RELOAD 20 | 2.20 at (24,25), **var125=2**, var416=5 |
| 2. 2.20 → 2.2 | Close post-RELOAD dialogue (2s X holds; B press if a leftover invisible menu blocks movement) → setpos (20,19) → hold Up (I) north across the bridge | 2.2 at (17,14), pc 0x0805815B |
| 3. 2.2 → world map | **Clear FLAG236 first** (bit 4 of byte 0x0300218D: 0x38→0x28) + re-enter 2.2 (SEL-1 → 2.20 → bridge north) so the 24 SEL-5 tiles install → walk (17,25) → reunion cutscene → var15=13 → LOAD scene 10 | World map, sub=13 reunion-return cutscene → sub=3, pc 0x080cfe34 |
| 4. World map → 2.7 | One-shot var15=7 + var108=2 → X 2s | 2.7 arrival |
| 5. 2.7 → 2.8 | Dump 2.7 map, find feet SEL-1 cell → stand on it → hold Up (I) 2s → RELOAD 8 | 2.8, main loop 0x0805ec2a |
| 6. 2.8 gate | (automatic on entry) | **var125=7** (fresh read) |
| 7. 2.8 → world map | Feet SEL-7 menu → pick item 4 (Down ×3, X) → LOAD scene 10 | World map |
| 8. World map → 2.14 | One-shot var15=14 + var108=2 → X 2s | 2.14 (re-entry at var125=7 installs reclist 0x080674e0 — Panda only, ent 28 at (16,17)) |
| 9. 2.14 SEL-7 lesson | setpos (16,18) dir=1 → X 2s → menu (predicate rejects: FLAG165/166/167/168 all 0 after the give's clear sub) → item 1 Hamha (no Down) → lesson sub | **FLAG137=1, var125=8** (verify fresh) |

### Why step 1 works at var125=4 (static confirmation)

- The Pakapaka fragment **0x08066355 has no var125 gate**: it sets var34–39
  (positions), var225=1, var226=4, does op 0x26 ×2, CALLs, then JMP 0x08066832.
- The cutscene chain **0x08066832 sets var416=5**, runs TEXTs, has a
  **BRFLAG flag135 → 0x08068e1** (Libert-T lesson — skipped, FLAG135=1 already),
  sets var9=65, then positions (var34=56, var35=144…), and ends with
  **SETVAR var125=2 @0x080669a2 → RELOAD 20**. No branch on var125 anywhere in
  the chain. **It will re-run at var125=4 and set var125=2.**
- The SEL-4 menu gate is `BR var416<4`; var416 resets to 0 on 2.14 entry, so the
  menu opens. Pakapaka (word 69, FLAG139=1) is learned, so it is in the menu
  (items [1,2,3,4,69,0], pick 5 = Down ×4).
- **The var125 regression (4→2) is harmless:** the 2.8 gate (§5.3) checks only
  FLAG472 and FLAG165; FLAG472=1 persists (flags are never cleared by this
  chain). The gate then sets var125=7, and the final SEL-7 lesson sets var125=8.

### Why step 3 works a second time (static confirmation)

- The SEL-5 handler **0x080589ca has no FLAG235 gate at its start**: it runs
  op 0x56, CALLs, TEXT 0x08471f90 ("Aarrrgh! What have you done, pfpth?!"),
  the cutscene, and the tail SETVAR var15=13 @0x08058d4c → LOAD scene 10
  @0x08058d50. The FLAG236/FLAG235 checks live in the **setup** 0x08058218
  (which decides the attr blob / OP35 patches), not in the handler.
- So: clear FLAG236 → re-enter 2.2 (tiles install) → walk SEL-5 → the reunion
  cutscene re-runs → world map. This is the same procedure already proven live
  once (2026-11-12 ~00:46 EST); FLAG236 will be 1 again afterwards (the fragment
  sets 235+236+237 together) — clear it again before any future 2.2 SEL-5 use.
- **CRITICAL: the var15 holder (keep_var15_14h) must be UNREGISTERED before the
  LOAD scene 10** — with it running, a fresh world-map init sticks (sub=0, black
  screen, pc 0x010d0e6a). It is only safe on an already-initialized world-map
  state. (Already unregistered in the live session; auto_recover.sh re-adds it on
  reset — check before step 3.)

### Routes that do NOT work (do not retry)

- **2.14 SEL-2 → 2.15 → …** — 2.15's only exit is RELOAD 14 back to 2.14, and its
  live entry is non-functional (§3.4). Closed loop.
- **Destination menu from 2.14** (Start/R/L/Select/B, or a VAR96 write) — dead
  per §2. The parent's var96=4 one-shot is explained in §2.2; writing the byte
  var can never open it.
- **2.14 SEL-3 (tile-B strip (8–10,23))** — in-room interaction only (§1.1).
- **Walking 2.14 → anywhere** — no walkable inter-room edge exists from 2.14
  except via RELOAD 15/20.

### Checkpoints

- Live now: 2.14, var125=4, FLAG472=1 — **QS6 = 2b6dab5d**
  (`var125-4-give-done-2026-11-12.State`). Reload QS6 before starting step 1 if
  the session state has drifted.
- After step 6 (var125=7): save to a fresh slot + named backup before the return
  leg (File > Save State > N submenu; md5-verify; F-keys address slots directly
  — F4 = load slot 4, Shift+F4 = save slot 4).
- After step 9 (FLAG137=1, var125=8): restore QS4 (wild-619, b9056990), update
  the pickup note + MEMORY.md, and report.

---

## Appendix: addresses cited

- 2.14 main loop 0x08065c6a; OP41 @0x08065c6c; BR var96==0 @0x08065c74;
  op 0x28 @0x08065c7e; face SWITCH n=5 @0x08065c83; feet SWITCH n=10 @0x08065c99.
- 2.14 SEL handlers: SEL-1 0x08065e6b, SEL-2 0x08065e17 (RELOAD 15 @0x08065e21),
  SEL-3 0x08065d54, SEL-4 0x08065ef3, SEL-5 0x08065eb7, SEL-6 0x08065fce,
  SEL-7 0x08065f87, SEL-8 0x08065e91, SEL-9 0x08065e23, SEL-10 0x08065fdd.
- 2.14 LOAD 10 @0x08065d0a; LOAD 2 @0x08065cf0; RELOAD 20 @0x080669a6.
- Destination menu 0x08057191; its SWITCH n=4 targets in 2.14: [0x08065ce7 (LOAD 2),
  0x08065cf2, 0x08065cfc, 0x08065d01 (LOAD 10)].
- Pakapaka fragment 0x08066355; cutscene 0x08066832; SETVAR var125=2 @0x080669a2.
- 2.2 SEL-5 handler 0x080589ca; SETVAR var15=13 @0x08058d4c; LOAD scene 10 @0x08058d50;
  setup 0x08058218; FLAG236 byte 0x0300218D bit 4.
- 2.15 entry 0x08067530; main loop 0x0806753a; feet SWITCH n=4 @0x08067569;
  RELOAD 14 @0x08067622; LOAD 10 @0x080675c2.
- 2.7 main loop 0x0805db9f; BR var96==4 @0x0805dba9 → menu @0x0805dc0b;
  feet SWITCH n=8 @0x0805dbc7; minecart SEL-1 handler 0x0805deb4;
  RELOAD 8 @0x0805def7; OP35 patches @0x0805dccd–0x0805dd90.
- 2.8 entry 0x0805ec20; main loop 0x0805ec2a; feet SWITCH n=12 @0x0805ec59;
  SEL-7 handler 0x0805ed9b; SWITCH @0x0805edaa target[3] = 0x0805f21b;
  LOAD scene 10 @0x0805f24b (direct) and @0x0805ecd2 (menu path, dead).
- 2.8 gate 0x08066c54; SETVAR var125=7 @0x08066c88.
- Key RAM: VAR96 byte var 0x020039f0; input-subtype cell 0x03002c40;
  produced selector 0x03001fac; VAR125 0x02003a0d; FLAG472 / FLAG165 byte
  0x03002184 (FLAG165 mask 0x20); FLAG236 byte 0x0300218D bit 4.

## Open items (to append)

- 2.7 live map dump on arrival: locate the feet SEL-1 (minecart) cell (OP35-installed?).
- 2.8 live map dump on arrival: locate the feet SEL-7 cell (for the menu pick 4 → LOAD 10).
- 2.15 entry placement: confirm whether the RELOAD 15 default arrival is (3,50)
  off-map (var34=65496 = −40 in the setup is the lead) — archival only; 2.15 is
  not on any route.
- VAR96=7 mechanism (byte var holds tile/NPC SELs live; [0x03002c40] does not) —
  unresolved tension, moot for 2.14's exit (the dispatch reads [0x03002c40]).
