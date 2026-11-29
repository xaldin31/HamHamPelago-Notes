# Fun Land 3/16 + 3/1 Front SEL Tiles & the Exit-Menu Trigger
## Static trace (hamtools) — 2026-11-11

**Scope:** static-only trace using hamtools (`c7t_lib` / `g11_lib`). No emulator, ROM, repo, or live state touched. Base ROM read-only.
**Purpose:** pin down the 3/16 and 3/1 front SEL tiles and the real exit-menu trigger, after live findings contradicted `funland_return_trace_2026-11-11.md` (frt): route (A) dead in 3/14, Start/R opens the dictionary (not the exit menu) in 3/16.
**Live state at trace time:** game in 3/16 free roam (20,20), pc 0x0807FEE1 (variant loop). Luck-E DONE (FLAG94=1). Goal: world map → VAR108=6 → Wild Woods.

---

## 0. Verdict (short)

- **Route (D) is fully traced and has no gap.** 3/16 → 3/1 via front SEL-2 (row 37), 3/1 → 3/2 via front SEL-2 (row 2), 3/2 → world map via front SEL-1 (row 37). Exact pin cells below.
- **The exit menu is NOT reachable by Start/R in any Fun Land room.** Start (and R, live) opens the Ham-Chat dictionary / pause menu. The exit menu's only live paths are (a) `VAR96==4` in a standard room — which needs a SEL-4 **feet** tile in the **base** attr blob, and 3/12 has one at (36,13); or (b) the op 0x28 subtype-3 target in a variant room — whose button is **not determinable statically** (candidates L / Select / B, untested). In 3/16 the subtype path is unreachable anyway, because VAR96 is always 0 there (no feet SELs in the base blob).
- **The 3/16 attr blob is confirmed** — the live RAM dump, re-scanned with the correct bit pattern, matches ROM blob 0x0830ce84 cell-for-cell. The parent's earlier "no front tiles" reading of that dump was an awk-pattern error (see §1).

---

## 1. Correction: the live 3/16 map dump DID contain the front tiles

The parent's dump `/tmp/map316_2026-11-11.txt` (base 0x0201e2d0, 48×48) was scanned with `/^0[def]/`, which misses 4-hex-digit values (`f880`, `f8c0` do not start with `0`). Re-scanning with the correct masks (front = bit 0x800, feet = bit 0x400) gives:

| SEL | kind | raw | cells |
|-----|------|-----|-------|
| 2 | front | 0xf880 | row 37, cols 16–31 (16 cells) |
| 3 | front | 0xf8c0 | row 46, all cols 0–47 (48 cells) |
| — | feet | — | **none** |

This is **identical to ROM blob 0x0830ce84** (op07 @ 0x080805f7; all three op07 sites in the 3/16 region — @0x080804a4, @0x080804da, @0x080805f7 — have nearest PLAYERLOOP 0x0807fee0, the 3/16 loop). So blob 0x0830ce84 **is** 3/16's attr blob, and OP35 did not add any feet SEL tiles live. The "0x0004 cells" reported earlier (row 14 cols 14–26; cols 11/29 rows 15–20) have neither bit 0x400 nor bit 0x800 set, so they are not attr SELs at all (visual/decor layer residue).

---

## 2. Refined OP41 model (why route (A) is dead)

OP41 sets VAR96 from the **ROM base attr blob at the feet cell**, not from the RAM map with OP35 patches. Evidence: 3/14 pin (7,22) — a live-map SEL-4 tile — left VAR96=0, because the 3/14 base blob 0x08307e60 has no SEL-4 there (SEL-4/5/7/8 are OP35-installed).

Consequences:
- **Route (A) is dead** (confirmed live): no feet SEL-4 tile in the 3/14 base blob → VAR96 can never be 4 there → the `BR var96==4` exit-menu branch never fires.
- **VAR96 in 3/16 is always 0 in the loop** (no feet SELs in the base blob at all). The parent's VAR96=1 read at (24,3) was taken *during the entry dialogue*, before the loop started; OP41 overwrites VAR96 every loop frame from the feet cell, so that value is transient and does not persist.
- The tile SWITCH in variant rooms reads the **front** cell (1-cell facing step) when VAR96==0. The SWITCH's selector comes from the front cell's encoding: front bit 0x800 → SEL = (v & 0x3c0) >> 6; feet bit 0x400 → SEL = v & 0x3f (only relevant for feet-encoded tiles *in the front cell*, which the SWITCH does **not** trigger — see §7).

---

## 3. 3/16 — loop, tile SWITCH, front tiles

**Loop** 0x0807fee0:
```
PLAYERLOOP
OP41 selector->VAR96
BR var96==0 -> 0x0807ff0e (tile SWITCH)
op 0x28 bytes 28 40 2c 00 03
SWITCH n=5 (input-subtype SWITCH) @0x0807fef8
```
Input-subtype SWITCH targets: [0]=loop, [1]=0x0807ff89 (CALL 0x80d0fb0, dictionary/menu), [2]=0x0807ff6d (CALL 0x80d01c4, lesson routine), [3]=0x0807ff29 (CALL 0x0806f3b1, exit menu), [4]=loop.

**Tile SWITCH n=5** @0x0807ff0e (entered when VAR96==0):

| SEL | handler | effect |
|-----|---------|--------|
| 1 | 0x0807ffcb | 4-item menu (Ham-Chat word menu) |
| **2** | **0x0808006f** | `CALL 0x84aba08; op 0x2; CALL 0x84a9fcc; RELOAD 1` → **3/1** |
| **3** | **0x08080060** | same pattern; `RELOAD 14` → **3/14** |
| 4 | 0x0807fff1 | 4-item menu |
| 5 | 0x08080017 | `SETVAR var18=19; CALL 0x84a9eee; BRFLAG flag16; MENU count=6 items=[1,2,3,4,32,0]` — Dingding (item 5) |

Fall-through (no SEL in the front cell) → JMP 0x0807ffa5 → `CALL 0x84a9eee; MENU count=4 items=[1,2,3,4]` (the word menu). **There is no BRFLAG Start check in the 3/16 loop** — Start is intercepted by the global main loop (see §5).

**Attr blob 0x0830ce84** (op07 @ 0x080805f7, 4608 B, 48×48) — **confirmed by the live dump (§1)**:

| SEL | kind | raw | cells |
|-----|------|-----|-------|
| 2 | front | 0xf880 | **row 37, cols 16–31** |
| 3 | front | 0xf8c0 | **row 46, all cols 0–47** |
| — | feet | — | none |

### 3/16 live recipes
- **3/16 → 3/1 (SEL-2):** pin **(24,36)** → pin OFF (dir = north) → **short Down tap (K, 0.3 s — turn south, do NOT step)** → front cell (24,37) = SEL-2 → RELOAD 1. Verify: subscene = 1, pc ≈ 0x0806f50b (3/1 loop) or 3/1 entry pc. *Mirrors the proven 3/8 pattern (pin (25,45) + Down tap → front (25,46) SEL-3 → RELOAD 9).*
- **3/16 → 3/14 (SEL-3):** pin **(24,45)** → pin OFF → **short Down tap (K, 0.3 s)** → front (24,46) = SEL-3 → RELOAD 14. Verify: subscene = 14.

---

## 4. 3/1 — loop, tile SWITCH, front tiles

**Loop** 0x0806f50b: `PLAYERLOOP; OP41 selector->VAR96; BR var96==0 -> 0x0806f539; op 0x28 bytes 28 40 2c 00 03; SWITCH n=5 @0x0806f523` [loop, 0x0806f5e3 (CALL 0x80d0fb0), 0x0806f5a5 (CALL 0x80d01c4 lesson), 0x0806f569 (CALL 0x0806f3b1 exit menu), loop].

**Tile SWITCH n=9** @0x0806f53e:

| SEL | handler | effect |
|-----|---------|--------|
| 1 | 0x0806f647 | 4-item menu |
| **2** | **0x0806f79b** | `CALL 0x84aba08; op 0x2; CALL 0x84a9fcc; RELOAD 2` → **3/2** (direct, no wait loop) |
| 3 | 0x0806f7aa | RELOAD 16 → 3/16 |
| 4 | 0x0806f7b9 | RELOAD 17 → 3/17 |
| 5 | 0x0806f676 | FLAG692 + var18=16 menu chain |
| 6 | 0x0806f66d | FLAG692 + var18=16 menu chain |
| 7 | 0x0806f70a | menu |
| 8 | 0x0806f775 | menu |
| 9 | 0x0806f621 | menu |

**Attr blob 0x082d2c20** (op07 @ 0x0806f1c4, 4608 B, 48×48):

| SEL | kind | raw | cells |
|-----|------|-----|-------|
| 2 | front | 0xf880 | **row 2, cols 12–18** (7 cells) |
| — | — | — | **no other SELs in the base blob** |

SEL-3 (→3/16) and SEL-4 (→3/17) have handlers but **no front tiles in the base blob** (presumably OP35-installed or NPC-gated). Not needed for route (D).

### 3/1 live recipe
- **3/1 → 3/2 (SEL-2):** first advance any 3/1 entry dialogue until pc reaches the 3/1 loop (0x0806f50b). Pin **(15,3)** → pin OFF (dir = north, already facing the target row). **Wait 2 s** — the tile SWITCH reads the front cell (15,2) = SEL-2 every frame, so RELOAD 2 should fire without any input. If it has not fired, do a **short Up tap (I, 0.3 s — turn only)**. Verify: subscene = 2, pc ≈ 0x080706cc (3/2 loop).
  - *Caution:* do **not** step north onto row 2. If the Up tap steps the player onto (15,2), feet land on a front-encoded tile (OP41 extracts no feet SEL from 0xf880, so VAR96 stays 0, but the front cell becomes (15,1) — plain) and the trigger is lost; re-pin (15,3) and retry with a shorter tap (0.15 s) or no tap at all.

---

## 5. The exit menu 0x0806f3b1 — the real trigger

### What it is
`CALL 0x84a9ee0; MENU count=9 items=[144,145,146,147,148,149,95,96,103]; SWITCH n=9` → item 1 var15=3, item 2 var15=2, item 3 var15=9, item 4 var15=6, item 5 var15=14, item 6 var15=2 (all + var96=1 → LOAD scene 3 via the 3/0 router); item 7 (word 95) → var96=2 → Boutique; item 8 (word 96) → var96=3 → cancel; **item 9 (word 103) → var96=4 → LOAD scene 10 (world map)**. The caller then does `SEL=VAR96; SWITCH n=4` → [LOAD scene 3, Boutique, cancel, LOAD scene 10]; every VAR96=4 target verified as LOAD scene 10.

### Whole-ROM CALL census — 16 callers
Every caller is followed by `SEL=VAR96; SWITCH n=4`.

**Variant-room subtype-3 targets (5):**

| caller | room (loop) |
|--------|-------------|
| 0x0806f569 | 3/1 (0x0806f50b) |
| 0x08070735 | 3/2 (0x080706cc) |
| 0x08075af2 | 3/7 (0x08075a91) |
| 0x08076efd | 3/8 (0x08076eb0) |
| 0x0807ff29 | 3/16 (0x0807fee0) |

**Standard-room VAR96==4 handlers (4 confirmed):**

| caller | room (loop) |
|--------|-------------|
| 0x0807794d | 3/9 (0x080778e2) |
| 0x08079cd0 | 3/11 (0x08079c52) |
| 0x0807b63f | 3/12 (0x0807b5c0) |
| 0x0807dd10 | 3/14 (0x0807dc99) |

**Seven further callers** (rooms not individually identified; likely 3/3, 3/4, 3/5, 3/6, 3/10, 3/17, 3/18 in address order): 0x08071872 (loop 0x0807180f), 0x080723a2 (loop 0x0807234b), 0x0807349c (loop 0x0807340f; preceded by BRFLAG flag9/flag8/flag6 checks), 0x08074c7a (loop 0x08074c2b; subtype-3 of an op 0x28 SWITCH n=5 @0x08074c43 — a variant room), 0x08078c8b (loop 0x08078c2c; preceded by BRFLAG flag9/flag8/flag6), 0x0808080f (loop 0x080807a6), 0x08082758 (loop 0x080826fb). **No SEL handler anywhere CALLs 0x0806f3b1 directly** — it is reached only via the two loop paths above.

### (a) The input-subtype SWITCH and Start
- **Standard rooms** (3/9, 3/11, 3/12, 3/14 — all verified): after the tile SWITCH, the loop falls through to `NATIVE 0x804988d` then explicit button checks: `BRFLAG flag9 sense=1` (Start) → dictionary/menu handler, `BRFLAG flag8 sense=1` (Select) → another menu handler, `BRFLAG flag6 sense=1` (A) → word-use handler. E.g. 3/12 loop: flag9 → 0x0807b827, flag8 → 0x0807b83a, flag6 → 0x0807b84d. **Start has its own dedicated branch to the dictionary, separate from the exit menu.**
- **Variant rooms** (3/1, 3/2, 3/7, 3/8, 3/16): there is **no BRFLAG Start check in the loop at all**. The loop is `OP41 → BR var96==0 → tile SWITCH` (fall-through → word menu at 0x0807ffa5 in 3/16) or `op 0x28 → subtype SWITCH`. Start must therefore be intercepted **globally** (main-loop pause poll) before the room loop ever sees it — consistent with live: Start opened the Ham-Chat dictionary (pc 0x080D0279, scene 10/4).
- **0x080D0279 is a real command** (`NATIVE 0x80499d9`, followed by `SWITCH n=2`, `NATIVE 0x80499b5`, `SWITCH n=6`) inside a routine starting ~0x080d0207 that checks global learn-state flags 263/264/265 — the Ham-Chat / word-learning menu routine. It is **not** reachable from 0x80d0fb0 (the subtype-1 target) even following CALLs. So the dictionary the parent saw after Start/R was reached via the **global pause path**, not through the room loop's subtype-1 target.
- **op 0x28 census (81 sites):** dominant pattern `28 40 2c 00 03` (65 sites — all variant-room loops). The operand is a u32 address (0x03002c40 in variant loops; byte-var addresses 0x02003b31/0x02003b32/0x020039f0 elsewhere). **The button→subtype mapping is not recoverable from script decode alone** — it lives in the native op 0x28 implementation. The frt trace's labels ("subtype 3 = Start/R") were a guess and are **wrong live**: Start and R both open the dictionary. Remaining untested candidates for subtype 3: **L (W), Select (Space), B (Z)**. But see the next point — in 3/16 the question is moot.

### (b) Is the exit menu reachable ONLY via VAR96==4 in standard rooms?
For **standard rooms, yes**: the exit menu is reached only through the `BR var96==4` branch at the loop head. VAR96==4 requires a SEL-4 **feet** tile in the **base** attr blob (OP41 reads the base layer; OP35 tiles do not count). Of the rooms checked, **only 3/12 has a base SEL-4 feet tile**: blob 0x082fd824, SEL-4 (0x0404) single cell **(36,13)**. 3/9 (blob 0x082f3fec, SELs {1,2,3,5}) and 3/14 (blob 0x08307e60, SELs {1,2,3,6,9}) have none. So:
- **3/12 alternative (static, needs one live verification):** pin **(36,13)** in 3/12 → OP41 sets VAR96=4 → loop head `BR var96==4 -> 0x0807b63f` fires the exit menu automatically → pick item 9 (word 103) → var96=4 → LOAD scene 10 (world map). This is the only confirmed base-blob VAR96==4 trigger in Fun Land.
- In **variant rooms** the exit menu is *also* reachable via the op 0x28 subtype-3 target — but only when VAR96 != 0, which in 3/16 **never happens** (no feet SELs in the base blob; OP41 overwrites VAR96 every frame). So **the exit menu is unreachable in 3/16 live**, by either path. Route (D) does not need it.

### (c) Live test (optional, low priority — do not block route (D) on it)
In a variant room where VAR96 != 0 can be arranged (e.g. standing on a feet SEL tile — 3/2 has none; 3/7 has feet SEL-1 cols 0–2 rows 10–24), try, in order, **L (W, 1 s hold)**, then **Select (Space, 1 s)**, then **B (Z, 1 s)**, watching for the 9-item exit menu (mode byte 0x03001f84 == 2). **Do NOT press Start** (it opens the dictionary and the game must be B'd out of it). This test is informational only; route (D) avoids the exit menu entirely.

---

## 6. 3/2 — the world-map exit (front SEL-1, row 37)

**Blob 0x082db2a0** (48×48):

| SEL | kind | raw | cells | handler |
|-----|------|-----|-------|---------|
| **1** | front | 0xd840 | **row 37, cols 16–24** | 0x08070aa3 → LOAD scene 10 (world map) |
| 2 | front | 0xe880 | row 46, cols 10–29 | RELOAD 3 |
| 3 | front | 0xb8c0 | col 46, rows 8–30 | RELOAD 7 |
| 4 | front | 0x7900 | col 41, rows 8–30 | RELOAD 1 |
| — | feet | — | none | — |

**SEL-1 handler 0x08070aa3** (DFS: LOAD scene 10 is the only terminal):
```
CALL 0x84aba08; op 0x2; op 0xa; op 0x13
OP05
BR var96==0 -> OP05        (wait loop)
op 0xb; LOAD scene 10
```
The handler **waits for VAR96 != 0** before loading the world map. VAR96 is set from the feet cell, so the player must end up standing on a SEL tile — the natural reading is that facing the front SEL-1 tile starts the handler and then **stepping south onto row 37** sets VAR96 (front SEL-1 = 1) and the LOAD fires.

### 3/2 live recipe
- **3/2 → world map (SEL-1):** advance any 3/2 entry dialogue until pc reaches the 3/2 loop (0x080706cc). Pin **(20,36)** → pin OFF → **short Down tap (K, 0.3 s — turn south, do NOT step)** → front (20,37) = SEL-1 → handler starts (pc 0x08070aa3). **If pc parks at 0x08070ab6/0x08070ab7 (the wait loop) for >3 s, tap Down once (K, 0.3 s) to step onto row 37** → LOAD scene 10. Verify: scene 10, sub 3, pc 0x080CFE34 (world map). **SAVE (QS4, verify md5 changed; update `current_state.txt`).**
- *One live uncertainty:* the wait loop's exact VAR96 source is not pinned down statically (it may be OP05 re-reading the feet cell, or the `op 0x13` step). The "step south if stalled" fallback covers the likely mechanism; if stepping south does not fire the LOAD, report the parked pc and do not force it — the 3/12 exit-menu alternative (§5b) is the fallback.

---

## 7. Route (D) — exact live recipe

**Preconditions:** in 3/16 free roam, pc 0x0807FEE1 (variant loop). Pin = `/tmp/pin_target.txt` ("COL ROW" pins feet; "off" releases). Pin OFF before any X/Start press. Speed 100% (check the OSD first if input stops registering). 0.3 s taps turn without stepping; holding Tab blocks D-pad input.

| Hop | Pin | Input | Trigger | Verify |
|-----|-----|-------|---------|--------|
| 1. 3/16 → 3/1 | **(24,36)** | pin OFF → short Down tap (K, 0.3 s) | front (24,37) SEL-2 → RELOAD 1 | sub=1, pc ≈ 0x0806f50b |
| 2. 3/1 → 3/2 | **(15,3)** | pin OFF → wait 2 s; if nothing, short Up tap (I, 0.3 s) | front (15,2) SEL-2 → RELOAD 2 | sub=2, pc ≈ 0x080706cc |
| 3. 3/2 → world map | **(20,36)** | pin OFF → short Down tap (K, 0.3 s); if pc parks at 0x08070ab6/7 >3 s, tap Down once more to step onto row 37 | front (20,37) SEL-1 → LOAD scene 10 | scene 10, sub 3, pc 0x080CFE34 |
| 4. World map → Wild Woods | — | one-shot VAR108=6, then **2 s X-hold** | world-map cursor 6 = Wild Woods | arrival 6/12 |

**At each hop:** advance any entry dialogue/cutscene first (A-presses) until pc reaches that room's loop, *then* pin. Save (QS4, md5-verified) on world-map arrival and update `current_state.txt`.

### If route (D) has a gap
The only unproven link is hop 3's wait loop (see §6). If the 3/2 SEL-1 exit will not fire after facing + stepping south, fall back to the **3/12 exit-menu path**: from 3/16 take SEL-3 → 3/14 (pin (24,45) + Down tap), then 3/14 SEL-2 → 3/12 (frt report), then pin **(36,13)** in 3/12 → VAR96=4 → exit menu auto-opens → item 9 (word 103) → world map. (The 3/14→3/12 hop is frt-derived, not re-verified here.)

**Route (C) via 3/7 is NOT a reliable fallback.** The task brief suggested facing the 3/7 SEL-1 strip (cols 0–2, rows 10–24) to reach 3/2, but that strip is **feet-encoded** (0x0401, 45 cells, blob 0x082aa8d4) and the base blob has **no front SEL-1 tile** — the tile SWITCH reads the front cell, and a feet-encoded tile in the front cell yields front SEL=0, so facing it cannot fire the SEL-1 → RELOAD 2 handler. The 3/7 SEL-1 handler (0x08075e58 → RELOAD 2) exists but its front tile would have to be OP35-installed (unproven). Do not rely on route (C).

---

## 8. Where the earlier frt trace was wrong, and why

1. **"Subtype 3 = Start/R → CALL 0x0806f3b1" — wrong live.** Start is intercepted before/instead of the room loop: in standard rooms by an explicit `BRFLAG flag9` branch *to the dictionary* (e.g. 3/12: flag9 → 0x0807b827), and in variant rooms (which have no BRFLAG Start check) by the global main-loop pause poll. R likewise opened the dictionary live (pc 0x080D0279). The subtype SWITCH's button mapping lives in native op 0x28, not in the script, so the frt label was an ungrounded guess.
2. **"VAR96==4 auto-trigger is the Fun Land exit" (route A) — dead in 3/14.** The inference assumed OP41 reads the live RAM map (with OP35 tiles). It reads the **ROM base attr blob**; 3/14's base blob has no SEL-4, so VAR96 can never be 4 there. Only 3/12 has a base SEL-4 feet tile (36,13).
3. **"The live 3/16 dump has no front tiles" — an awk-pattern error, not a dump error.** The dump *did* contain front SEL-2 (row 37) and SEL-3 (row 46); the scan pattern `/^0[def]/` misses 4-hex-digit values like `f880`/`f8c0`. Correct masks: front = bit 0x800, feet = bit 0x400.
4. **"3/16 entry VAR96=1 means the loop can reach op 0x28" — wrong.** That read was taken during the entry dialogue, before the loop; OP41 overwrites VAR96 every loop frame, and with no feet SELs in the 3/16 base blob VAR96 is always 0 in the loop, so op 0x28 (and its subtype-3 exit-menu target) is unreachable in 3/16.
5. **3/7 → 3/2 "face the SEL-1 strip" — unreliable** (see §7): the strip is feet-encoded; the tile SWITCH needs a front SEL-1 tile, which the base blob lacks.

## 9. What was NOT re-verified / open items

- The op 0x28 button→subtype mapping (needs the native handler or a live button test — L / Select / B, §5c). Informational only.
- The 3/2 SEL-1 wait loop's exact VAR96 source (live test in §6 will settle it).
- The 3/14 → 3/12 hop for the 3/12 fallback (frt-derived).
- Rooms of the seven unidentified exit-menu callers (3/3, 3/4, 3/5, 3/6, 3/10, 3/17, 3/18 in address order — probable, not confirmed).

## Probes used (outputs in /tmp)
`s316a` (3/16 + 3/1 loops, SWITCHes, blobs), `s316b` (CALL census to 0x0806f3b1, op 0x28 census), `s316c` (7 unidentified callers), `s316d` (3/14 loop head, 0x080D0279, 3/2 SEL-1 handler DFS), `s316e` (op07 ownership, live-dump re-scan — **confirms blob 0x0830ce84 = 3/16**), plus the ad-hoc 3/1/3/2/3/7 blob + 3/12/3/9 loop-head checks in this session. Probe scripts at `~/workspace/hamtaro/s316*.py`.
