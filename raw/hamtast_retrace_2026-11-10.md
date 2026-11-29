# Hamtast lesson branch — re-trace of WHERE 0x080669ce is evaluated

**Date:** 2026-11-11 (static trace only — no emulator, ROM, repo, or live state touched)
**Probes:** `hamt_a.py`–`hamt_o.py` in `~/workspace/hamtaro/`; outputs `/tmp/hamt_a.txt`–`/tmp/hamt_o.txt`
**Method:** hamtools `events.walk` + `g11_lib.linear` + raw ROM scans + `hamtools.text` reads, base ROM only.

## 0. Verdict (read this first)

**0x080669ce is evaluated in exactly one place, and the live falsification never reached it.**

- The branch `BR var125==7 -> 0x08066a74` lives **inside the lesson sub `0x080669a8`**.
- The lesson sub has **exactly one caller ROM-wide: `CALL 0x080669a8` at `0x08066113`** (walker referrers = raw `1e a8 69 06 08` scan = 1 hit; no JMP to the sub exists).
- That call site is reached **only from item 1 (Hamha) of the 4-item menu in the 2.14 SEL-7 handler** (`0x08065fa3`, items `[1,2,3,4]`), which is shown **only when the 2.14 main-loop SWITCH dispatches SEL=7 AND `var125==2`** (`BR var125==2 -> 0x08065f9e` at `0x08065f8b`).
- **The live pick/entry test triggered SEL 5, not SEL 7.** The menu it saw — `[Hamha, Hif-hif, Tack-Q, Digdig, Hamigos]` — is the **SEL-5 handler's** 6-item menu (`0x08065eca`, items `[1,2,3,4,57,0]`, the only such menu in 2.14). Its item-1 handler (`0x080660a4`) plays the confrontation TEXT `0x8476859` ("Bleeeech! I'm not niiiiiiiice! I never say "please!"") and returns to the loop — it never calls the lesson sub. **The patch was never evaluated live. The falsification tested the wrong SEL.**
- **The patch itself is mechanically correct.** `0x080669ce` decodes as `30 00 7d 00 07 00 74 6a 06 08` (op 0x30, var 125, value 7, target `0x08066a74`); the patched value byte is at file offset `0x669d2`, exactly where `HAMTAST_LESSON_PATCH` writes it. If the lesson sub ever runs with `var125==2`, the patched branch diverts to the lesson path (`0x08066a74` → bridge-completion TEXTs → `SETVAR var118=67` → `SETVAR var125=8`). No patch change is needed.
- **The real blocker is one level up: SEL 7 has no live trigger in 2.14.** Its only source is NPC **ent 28** (reclist, sel 7 — see §4), and **no code in 2.14 (or the scene-2 setup) ever places ent 28**: an exhaustive walked-PLACES census of the whole 2.14 region finds ents 8/10/13/15/16/18/19/20/22/23/24/27/29/30/31, never 28; a ROM-wide `0f 1c 01` scan finds ~120 ent-28 PLACEs, all in other rooms. There is also **no SEL-7 tile** in any 2.14 attr patch (raw `0x0007` appears in none of the 7 OP35 maps; raw `0x0005` is likewise absent — SEL 5 is NPC-only too). So even with a correct patch, **there is no known live recipe to open the SEL-7 menu in 2.14 by normal play**. The lesson is unreachable by play until ent 28 is shown to appear (live check) or is placed by injection/fix. This is a *second* vanilla defect, distinct from the var125==2-vs-7 mutual exclusion the patch addresses.

## 1. Census

### 1.1 References to the lesson sub / lesson path / branch

| Target | Referrers (walker = raw scan) |
|---|---|
| `0x080669a8` (lesson sub) | **1:** `CALL` at `0x08066113` only. No JMP. |
| `0x08066a74` (lesson path) | **1:** the branch at `0x080669ce` only. No CALL/JMP. |
| `0x080669ce` (the branch itself) | **1:** fall-through from the TEXT-wait loop at `0x080669c4` only. |
| `0x08065fa3` (SEL-7 4-item menu) | **1:** `0x08065f9e` (the `var125==2` edge of the SEL-7 handler). |
| `0x08065f87` (SEL-7 handler) | **1:** main-loop SWITCH `0x08065c99` target[6]. |
| `0x08066c07` (clear sub) | **4:** `0x08066b46`, `0x08066b5e`, `0x08066b7f`, `0x08066b9c` (all inside fragment `0x08066b19`). |
| `0x08066c54` (2.8 gate) | **1:** `CALL` at `0x0805f6de` (2.8 setup). |
| `0x08066b19` (clear fragment) | **1:** `0x08065fc4` (SEL-7 handler, `var125 != 2` edge). |

### 1.2 SETVAR var125 — complete (5 sites, walker = raw scan, values are the single byte at +3)

| Addr | Value | Context |
|---|---|---|
| `0x08066798` | 1 | var125 cutscene `0x08066781` (2.14; also sets `var416=3`, installs RECORDS). |
| `0x080669a2` | 2 | fragment `0x08066980` (sets `var36=56, var37=144`, CALLs, then `RELOAD 20`). |
| `0x08066a08` | 3 | lesson sub, "not ready" fall-through (after TEXT `0x8476e50`). |
| `0x08066c88` | 7 | 2.8 gate `0x08066c54` (gated `FLAG472==1 AND FLAG165==0`). |
| `0x08066af6` | 8 | lesson sub, post-lesson marker. |

No other `2d 7d 00` site exists ROM-wide. (An earlier probe misread the value as a u16; the values above are the correct single bytes.)

### 1.3 BR var125 — complete (raw scan for op `0x30`/`0x31` + var `0x7d 0x00`; all walked)

| Site | Op | Test | Target | Context |
|---|---|---|---|---|
| `0x08065f8b` | 0x30 | == 2 | `0x08065f9e` | SEL-7 handler: menu gate. |
| `0x080669ce` | 0x30 | **== 7** | `0x08066a74` | **Lesson branch (patch site).** |
| `0x08066a45` | 0x30 | == 6 | `0x08066a65` | Lesson-sub dialogue variant. |
| `0x08066b2e` | 0x30 | == 5 | `0x08066b50` | Clear fragment `0x08066b19`. |
| `0x08066ba1` | 0x30 | == 6 | `0x08066bd8` | Clear fragment, var125==6 path. |
| `0x08066e10` | 0x30 | == 1 | `0x08066e23` | 2.14 entry (`0x08066dfa`). |
| `0x080660fb` | 0x31 | >= 7 | `0x08066108` | SEL-7 item-1 handler (both edges converge at `0x08066108` → lesson-sub call). |
| `0x08066118` | 0x31 | >= 7 | `0x08066140` | Post-lesson-sub branch, item-1 handler. |
| `0x080661ac` | 0x31 | >= 7 | `0x080661c9` | SEL-7 item-2 handler. |
| `0x08066229` | 0x31 | >= 7 | `0x08066292` | SEL-7 item-3 handler. |
| `0x0806625f` | 0x31 | >= 7 | `0x08066287` | SEL-7 item-4 handler. |
| `0x080669ad` | 0x31 | >= 8 | `0x08066afb` | Lesson sub: already-done skip. |
| `0x08066e06` | 0x31 | >= 2 | `0x08066e2c` | 2.14 entry (`0x08066dfa`). |
| `0x08066ead` / `0x08066ed5` | 0x31 | >= 1 | `0x08066ec4` / `0x08066ee8` | Entry CALL `0x08066ea5` / tail. |
| `0x08066dca` / `0x08066de6` | 0x31 | >= 1 | `0x08066dd9` / `0x08066df5` | 2.14 entry helpers. |
| `0x08051dca` | 0x31 | >= 2 | `0x08051ddf` | Other room (scene 2, not 2.14). |
| `0x080709d` / `0x080714f` / `0x08073a2` / `0x08073bb` | 0x31 | >= 2 | various | Other rooms (2.15/2.16 area). |

**The lesson branch `0x080669ce` is the only `var125==7` equality test that targets the lesson.** The `>=7` tests in the SEL-7 item handlers do not skip the lesson-sub call — both edges of `0x080660fb` converge at `0x08066108`.

## 2. The lesson sub, decoded (why the patch works *if* reached)

```
0x080669a8: CALL 0x084b3fe5
0x080669ad: BR var125>=8 -> 0x08066afb        ; already done (var125=8 post-lesson)
0x080669b7: TEXT 0x846c695                     ; "[red][fa 01][normal]!" = "Hamha!"
0x080669bd: op 0x10 / 0x080669c3: OP05 / 0x080669c4: op 0x3c -> loop / 0x080669ce
                                              ; TEXT-wait loop; then the branch
0x080669ce: BR var125==7 -> 0x08066a74         ; LESSON branch (patched: ==2)
0x080669d8: NATIVE 0x08020769
0x080669e6: BRFLAG flag118 sense=0 -> 0x080669f9
0x080669ee: TEXT 0x8476c25                     ; "I can see that you two want to cross here.
                                              ;  Sorry, but it's under repairs…" (bridge blocked)
0x080669f9: (join)
0x080669ff: TEXT 0x8476e50                     ; "Oh, almost forgot… if you find a board or a
                                              ;  [f6 0b], I could really use 'em… Help me out?"
0x08066a08: SETVAR var125=3                   ; "not ready" path
0x08066a0c: RETURN
0x08066a74: TEXT 0x8477348                     ; "Hey! Check it out! I'm all finished with the
                                              ;  bridge repairs!… Good work if I must say so myself!"
0x08066a7a: TEXT 0x84773b4                     ; "… Gorgeous…"
0x08066a80: TEXT 0x84773c4                     ; "Uh-huh. [red][fa 43][normal] from any angle, no?"
                                              ;  fa 43 = word 67 = Hamtast
0x08066a89: BRFLAG flag137 sense=1 -> 0x08066ae2  ; skip if already learned
0x08066a91: CALL 0x084aadf7 (lesson setup)
0x08066a9b: FLAG233=1
0x08066a9f: SETVAR var118=67                  ; *** Hamtast lesson trigger (unique site) ***
0x08066aa3: … FLAG234=1, FLAG233=0, SETVAR var9=67 …
0x08066af6: SETVAR var125=8                   ; post-lesson marker
0x08066afa: RETURN
```

Note the lesson path is the **bridge-completion** scene: the bridge repairer shows the finished bridge and the word Hamtast appears in red. The "not ready" fall-through is the same NPC asking for boards/materials. The sub's first TEXT (`0x846c695`, just "Hamha!") is **not** the confrontation — the confrontation is elsewhere (§3).

## 3. 2.14 SEL table — and what the live test actually hit

Main-loop SWITCH `0x08065c99`, n=10 (targets in order SEL 1–10):

| SEL | Handler | Menu / action |
|---|---|---|
| 1 | `0x08065e6b` | 4-item menu `[1,2,3,4]` → `[0x0806609a, 0x0806614b, 0x080661ec, 0x080662be]` |
| 2 | `0x08065e17` | `RELOAD 15` (exit to 2.15) |
| 3 | `0x08065d54` | NATIVE `0x08049859` + op 0x23/0x22 input-poll chain → JMP loop |
| 4 | `0x08065ef3` | `SETVAR var18=19`; `BR var416<4 -> 0x08065f2f`; 6-item menu `[1,2,3,4,69,0]` (Liber-T room) |
| **5** | `0x08065eb7` | `SETVAR var18=16`; `BR var416==2 -> loop`; **6-item menu `[1,2,3,4,57,0]`** = Hamha, Hif-hif, Tack-Q, Digdig, **Hamigos** → SWITCH n=6 → `[0x080660a4, 0x0806155, 0x08061f6, 0x08062c8, 0x080634b, 0x08063f0]` |
| 6 | `0x08065fce` | op 0x3c → JMP `0x08065fec` (shared fragment) |
| **7** | `0x08065f87` | `SETVAR var18=16`; `BR var125==2 -> 0x08065f9e` (menu) else `0x08065fc4` → clear fragment `0x08066b19`; **4-item menu `[1,2,3,4]`** → SWITCH n=4 → `[0x080660f6, 0x080661a7, 0x0806229, 0x080662fc]` |
| 8 | `0x08065e91` | 4-item menu `[1,2,3,4]` → `[0x0806609a, 0x0806619d, 0x080661e2, 0x080662d7]` |
| 9 | `0x08065e23` | NATIVE + CALLs → `CALL 0x08066702` → JMP `0x08065fec` (shared fragment) |
| 10 | `0x08065fdd` | op 0x3c → JMP `0x08065fec` (shared fragment) |

**SEL-5 item-1 handler (`0x080660a4`)** — what the live test ran:
`CALL 0x084ad5f5, NATIVE 0x080187e5, CALL 0x084ac149, CALL 0x084b3b85, TEXT 0x8476859, op 0x19, op 0x10, JMP 0x08065c6a (loop)`.
TEXT `0x8476859` = "[callback 10]Bleeeech! I'm not niiiiiiiice! I never say "please!"" — **the confrontation story**. No lesson-sub call, no var125 write, no `var118` write. End pc after the pick is the entry loop's OP41 (`0x08065c6c`), consistent with the live observation (pc `0x08065C6C`, var125=2, var118=0, FLAG137=false).

**SEL-7 item-1 handler (`0x080660f6`)** — the real lesson path:
`CALL 0x084ad5f5, BR var125>=7 -> 0x08066108, NATIVE 0x080187e4, CALL 0x084ac149, CALL 0x080669a8 (lesson sub), BR var125>=7 -> 0x08066140, …`.
The `>=7` branch does not skip the sub call (both edges converge at `0x08066108`).

**Why the pin hit SEL 5:** the prior assumption was "ent 28 at (16,17); pin (16,20) facing north". The menu that opened is uniquely SEL-5's (the `[1,2,3,4,57,0]` items table at `0x080674ec` is the only 5-visible-item menu in 2.14; the SEL-7 menu is 4 items). SEL 5's NPC is **ent 16**, placed at (14,14), (17,13), (19,13), (21,13), (23,13), (13,10) — a row of NPCs across row 13. The exact facing geometry that produced SEL 5 from the (16,20) pin is not pinned statically (no ent 16 stands at the facing cell (16,17), and no raw-`0x0005` tile exists in the attr patches — see §4); the menu identity, not the geometry, is the decisive evidence. **Do not reuse the (16,20) pin expecting SEL 7.**

**2.14 entry flow (for the entry-route falsification):** entry `0x08065c60` → `CALL 0x08066dfa` (FLAG724/var125 computation: `var125>=2 -> 0x08066e2c`, `var125==1 -> 0x08066e23`, else `SETVAR var416=0`) → `CALL 0x08066ea5` (flag391 / `var125>=1` gate) → loop `OP05, PLAYERLOOP, OP41 (selector->VAR96), BR var96==0 -> main loop (0x08065c99)`, else SWITCH n=5 → `[0x08065c6a, 0x08065d30, 0x08065d0c, 0x08065cc8, 0x08065c6a]`. Branch `0x08065d0c` calls the generic lesson routine `0x080d01c4` (via `CALL 0x08066dba` first) — but with no `SETVAR var118` before it in that branch, it is not a Hamtast path on its own; the entry route's confrontation is the same SEL-5/ var125-cutscene story, not the lesson sub. The entry loop parks at OP41 `0x08065c6c` — matching the live "ends pc 0x08065C6C".

**Shared fragment `0x08065fec`** (SEL-6/9/10): sets `var56=1, var12=0, var55=32, var228=10, var232=3, var231=3`, then `CALL 0x08066781` — the **var125 cutscene**: OP35 map patch, `SETVAR var18=19, var416=3, var125=1`, CALLs, `SETVAR var416=4, var230=0`, **RECORDS** (op 0x20, `recl_src=0x080674d4` — installs the reclist incl. ent 28 sel 7), a PLACE of **ent 18 at (0,0)** (hide, `0x08066804`: `0f 12 01 b0 00 00 00 00 00 00 e2 9e 69 08`), TEXT `0x8476b58` ("Pwah!"), RET. So the cutscene sets `var125=1` and installs the records — but places ent 18, not ent 28.

## 4. The ent-28 placement problem (the deeper blocker)

- **Reclist (RECORDS src `0x080674d4`):** 6 entries (16 bytes each: ent, sel, shape, beh, off, ext, ext2) + terminator `ff ff`:
  ent 19 sel 4; ent 16 sel 5; ent 19 sel 4 (variant beh 0); ent 16 sel 5 (variant beh 0); **ent 28 sel 7** (shape 1, beh 2, off (8,8), ext 32, ext2 16); **ent 28 sel 7** (variant beh 0, off (0,8), ext 40, ext2 32). Ent 28 sel 7 is the **only** sel-7 record in 2.14. Ent 19 sel 4 and ent 16 sel 5 are the SEL-4/SEL-5 NPCs.
- **PLACE census (op 0x0f, 14 bytes: `0f <ent u16 = 0x100+id> <anim u8> <x u16> <y u16=height> <z u16> <ptr u32>`; tile = (floor(x/8), floor(z/8)))**:
  - Walked PLACEs in the whole 2.14 region (`0x08065c60..0x08068000`): ents **8, 10, 13, 15, 16, 18, 19, 20, 22, 23, 24, 27, 29, 30, 31** — **never 28**. (Ent 16 at (14,14), (17,13), (19,13), (21,13), (23,13), (13,10); ent 19 always at (14,11). The rest are (0,0) hides or other rooms' NPCs.)
  - ROM-wide `0f 1c 01` scan: ~120 ent-28 PLACEs, **all in other rooms** (e.g. 2/11 `(25,2)` @`0x08062b4a`; 2/17 `(8,0)` @`0x0806a1be`; scene-2 setup range has exactly one, at `0x0805151a` → tile (9,8), a different room). None in 2.14.
  - A slot-byte-insensitive check (any walked PLACE with ent byte `0x1c` in the scene-2 setup range `0x0804d420..0x08052000`) finds only `0x0805151a`.
- **Attr patches:** the 7 OP35 map patches in 2.14 (`0x082ae080, 0x082adf30, 0x082ae544, 0x082ae0a8, 0x082ae5c0, 0x082ae7fc, 0x082aea40`) contain raw SEL-8 cells (0x0008) and tile SELs `0x0401/0x0409/0x04c1/0x04f1` — but **no raw `0x0007` (SEL 7) and no raw `0x0005` (SEL 5)** in any of them. SEL 5 and SEL 7 are both NPC-only; SEL 5's NPC (ent 16) is placed, SEL 7's (ent 28) is not.
- **Consequence:** there is no traced mechanism by which the player can produce SEL=7 in 2.14. The reclist entry alone does not put the NPC on screen — ent 16/19 need (and have) explicit PLACEs, and ent 28 has none. The RECORDS install in the var125 cutscene activates the *record* but does not place the NPC (its PLACE is ent 18 at (0,0)).

## 5. 2.8 SEL table and the bridge-repair chain

### 5.1 2.8 entry gate (the bridge-repair chain, entry-triggered — not a SEL)

Setup `0x0805f6d9`: `CALL 0x0805f302, CALL 0x08066c54 (gate), RET`. The gate runs on **every** 2.8 entry (after `SETVAR var40=8`):

```
0x08066c54: NATIVE 0x08020769
0x08066c62: BRFLAG flag472 sense=0 -> 0x08066c9e   ; skip if FLAG472==0
0x08066c6a: BRFLAG flag165 sense=1 -> 0x08066c9e   ; skip if FLAG165==1
0x08066c72: CALL 0x084b1c32
0x08066c77: TEXT 0x8477219                          ; "You hear Panda's voice calling from far away…"
0x08066c7d: NATIVE 0x08018835
0x08066c82: TEXT 0x8477247                          ; "[red]Heyhoo[normal]… The bridge repairs… are complete…"
0x08066c88: SETVAR var125=7
0x08066c9e: RETURN
```

Gate = `FLAG472==1 AND FLAG165==0` → `var125=7` (confirmed from the FLAG165 census; this trace re-verifies the decode and the TEXTs). FLAG472 is set in 2.3 (`0x0805a2c9`) and in the 2.14 clear sub (`0x08066c46`); FLAG165 is set in 2.3 (`0x0805a2c5`) and cleared only by the 2.14 clear sub (`0x08066c42`). Once cleared, the gate is permanently open on 2.8 re-entry.

### 5.2 The clear sub `0x08066c07` (2.14, not 2.8)

Called only from the clear fragment `0x08066b19`, which is reached only from the SEL-7 handler when `var125 != 2` (`0x08065fc4`). It clears flags 166/167/168/165 (each only if set); clearing FLAG165 also sets `FLAG472=1` and `FLAG723=1`. So **talking to the SEL-7 NPC with `var125 != 2` runs the clear** — but this presupposes the SEL-7 NPC can be talked to, which is the §4 problem. (Note: the first talk at `var125==2` opens the menu instead of the clear fragment; the second talk, after the lesson sub's "not ready" path sets `var125=3`, routes to the clear fragment.)

### 5.3 2.8 main-loop SWITCH (n=15 at `0x0805f771`)

| SEL | Handler | Action |
|---|---|---|
| 1 | `0x0805f81f` | 4-item menu → `[0x08060707, 0x08060770, 0x080607bb, 0x080607c5]` |
| 2 | `0x0805f845` | 4-item menu → `[0x08060707, 0x08060786, 0x080607bb, 0x080607c5]` |
| 3 | `0x080602d7` | Movement/cutscene (FLAG690=0, OP41, `var110`/`flag240`/`flag251` checks) |
| 4 | `0x08060379` | Movement/cutscene |
| 5 | `0x080603ec` | Movement/cutscene (`flag251` check) |
| 6 | `0x0806046e` | Movement/cutscene (op 0x0f PLACE inside) |
| 7 | `0x08060538` | `SEL=VAR110`, SWITCH n=3 → `[0x08060568, 0x0806059c, 0x080605d0]`; then `RELOAD 8` |
| 8 | `0x08060605` | Movement (op 0x0f PLACE; `flag724` check) |
| 9 | `0x0806065b` | **The sel-9 handler** (`BR var110>=1`, FLAG251=0, …) — same address as the proven 2.9→2.12 deadlock handler; shared 2.8/2.9 code |
| 10 | `0x0805f8e6` | 6-item menu `[1,2,3,4,10,0]` |
| 11 | `0x0805f914` | 4-item menu |
| 12 | `0x08060258` | `BR var110==1 -> 0x08060267`, else JMP loop |
| 13 | `0x0805f86b` | 8-item menu `[1,2,3,4,47,0,10,0]` (gated `var110`, FLAG688) |
| 14 | `0x0805f93a` | Long cutscene (FLAG684/707/685 checks, TEXTs, Yep/No menu `[7,8]`) |
| 15 | `0x08060199` | Input poll (NATIVE `0x08049859` + op 0x23/0x22 chain) |

**The bridge-repair chain is not a 2.8 SEL handler** — it is the entry gate (§5.1). No 2.8 SEL handler writes `var125`, `FLAG165`, or `FLAG472`. The 2.8 side of the chain is: enter 2.8 with the gate open → `var125=7` (and the Panda/Heyhoo announcement TEXTs). The 2.14 side is: talk to the SEL-7 NPC (clear, §5.2) and, with the patch, talk to it at `var125==2` (lesson, §2).

## 6. Live recipe — and why it cannot be completed by play as traced

**If SEL 7 could be triggered**, the recipe to test the patch would be:
1. 2.14, `var125==2` (reached via the var125 cutscene → `var125=1`, then the `=2` fragment `0x08066980` / `RELOAD 20` path — the exact `1→2` step is via the entry `0x08066dfa` branches; in practice the live lineage already had `var125=2`), `FLAG137==0` (clear it in the test instance only — it is already 1 in the main lineage).
2. Trigger **SEL 7** (ent 28) → 4-item menu `[Hamha, Hif-hif, Tack-Q, Digdig]` opens.
3. Pick **item 1 (Hamha)** → lesson sub runs → patched branch (`var125==2`) diverts to `0x08066a74` → bridge-completion TEXTs → "You learned" → `SETVAR var118=67`, `FLAG137=1`, `var125=8`. AP check "Ham-Chat Lesson: Hamtast" fires.

**Step 2 has no known trigger.** Ent 28 is in the reclist but is never placed in 2.14, and there is no SEL-7 tile. The (16,20) pin from the falsified test triggers **SEL 5** (ent 16), not SEL 7 — do not reuse it. **Plain verdict: the Hamtast lesson cannot be reached by play in this lineage as traced, even with the patch, until ent 28 is shown to appear in 2.14.** What could change that (in order of increasing invasiveness):
- (a) **Live check (cheapest falsifier):** in 2.14 with the RECORDS installed (after the var125 cutscene via SEL-6/9/10), dump the live NPC list / entity positions and see whether ent 28 is on screen anywhere. If it is, pin to it and run the recipe above — the patch should then fire. If it is not, (b)/(c).
- (b) **Persistence check:** ent 28 is placed in 2/11 at (25,2) and in 2/17 at (8,0). Test whether an ent-28 placement from a neighbouring room survives the transition into 2.14 (entity positions may persist across subscene reloads within scene 2 until explicitly hidden). If it survives, talk to it there.
- (c) **Injection/fix (user decision):** place ent 28 in 2.14 by a one-shot PLACE (`0f 1c 01 72 <x> <y=0> <z> <ptr>` — e.g. the 2/11 encoding) or a ROM fix that adds a PLACE ent 28 to the 2.14 setup. This is a new fix beyond the branch patch, and needs the user's call — do not apply unprompted.
- (d) **Alternative patch (user decision):** if SEL 7 is truly untriggerable, the branch patch is moot and the lesson would need a different route (e.g. teaching Hamtast from the SEL-5 handler or the entry flow). Also a user decision.

**Patch assessment:** no change to `HAMTAST_LESSON_PATCH` is needed — the byte, offset, and condition are correct for the branch as written. The patch's premise ("the first menu-item-1 pick (Hamha) at var125==2 teaches Hamtast") is true **of the SEL-7 menu**, but the live test picked item 1 of the **SEL-5 menu**. The Rom.py comment should be corrected to say "SEL-7 menu" (it already says "2.14 SEL-7 NPC word menu") and, more importantly, to note that the SEL-7 NPC (ent 28) has no traced placement in 2.14 — the patch is untested, not falsified.

## 7. Corrections to prior notes

- **Falsification verdict — CORRECTED, not overturned:** the pick/entry routes did replay the confrontation and did not teach Hamtast — but they did not evaluate the patched branch. The conclusion "the patch does not produce the lesson via either route" is true of those routes (SEL 5 / entry) and says nothing about the patch. The patch is **untested**, not falsified.
- **"SEL-7 NPC = ent 28 at feet (16,17)" — WRONG.** No ent stands at (16,17); the (16,20) pin triggers SEL 5 (ent 16). Ent 28's position in 2.14 is not (16,17) — it is unplaced/unpinned.
- **Audit §3.15 ("fall-through → lesson", "var125 ≤ 6") — already corrected by the stage-var census; re-confirmed here.** The lesson is on the `var125==7` (patched: `==2`) branch only; the fall-through is the "not ready" path (`var125=3`).
- **FLAG165 census §5, step 4 ("2.14 second talk, var125==3 → clear fragment") — presupposes the SEL-7 NPC is talkable.** True of the handler logic; the NPC's existence on screen is the unproven step (see §4).
- **Lesson-sub first TEXT (`0x846c695`) is "Hamha!", not the confrontation.** The confrontation ("Bleeeech!") is TEXT `0x8476859` in the SEL-5 item-1 handler.

## 8. Files

- This report: `~/workspace/hamtaro/hamtast_retrace_2026-11-10.md`
- Probes: `~/workspace/hamtaro/hamt_a.py` … `hamt_o.py` (outputs `/tmp/hamt_a.txt` … `/tmp/hamt_o.txt`)
- Prior work relied on: `word_lesson_audit_2026-11-08.md` §3.15, `flag165_census_2026-11-09.md`, `stage_var_census_2026-11-09.md`, `attr_npc_pinning_2026-11-09.md` (2/14 ent-28 section), `Rom.py` `HAMTAST_LESSON_PATCH`.
