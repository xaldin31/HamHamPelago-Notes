# Hamtast 2.2 Exits — Static Trace

**Date:** 2026-11-11 (evening, EST)
**Scope:** static only — hamtools/Ghidra, base ROM read-only. No emulator, ROM, repo, or live-state touches.
**Continues:** `hamtast_var125_2to8_trace_2026-11-11.md` (the var125=2→8 Hamtast route).
**Probe scripts:** `v29_a.py`–`v29_aa.py` (outputs `v29_out/v29_*.txt`). This session re-ran the previous attempt's `v29_a`–`v29_j` (interrupted by VM reset #72) and wrote `v29_k`–`v29_aa`.
**Probe lineage (given, verified live):** QS5 md5 `a57d76d3` = 2.2, Hamtaro (15,25), var125=2, var416=5, FLAG137=0, FLAG165=1 (strap), FLAG167=1 (board), FLAG472=0, FLAG723=0, FLAG235=1, learned_count=74, var15=0, var108=2. (learned_count=74 differs from the QS4 lineage's 86 — QS5 is a different/earlier lineage branch.)

## Verdict (summary)

**No direct live 2.2→world-map exit exists in this lineage.** [verified]

- The intended exit, feet SEL-5 (OP35 patches, flag235==1), does **not** install on the bridge-walk entry. Prime suspect is **FLAG236==1** at entry (the setup checks flag236 first and installs the blob *without* patches); a live FLAG236 read is the deciding test. [medium]
- **SEL-4 item-1 does NOT go to the world map** — the 2to8 trace's claim is refuted; it is the Oxnard/Pepper reunion dialogue with no var15/LOAD. [verified]
- The face/subtype-4 world-map stub is **dead code** (no code in the ROM writes subtype 4). [verified]
- SEL-3 and SEL-7 have **no feet tiles, no face tiles, and no NPC records** in 2.2; their handlers open word menus only and contain no exit. [verified]
- The only confirmed 2.2 exits are **SEL-1 → 2.20** (RELOAD 20) and **SEL-2 → 2.3** (RELOAD 3), both RELOADs within scene 2. [verified]
- 2.20's feet SEL-2/11/22/23 lead only to 2.2 (RELOAD 2) or 2.11 (RELOAD 11); **none leads to the world map or 2.14**. [verified]

Confidence labels: [verified] = disassembled and cross-checked; [high] = disassembled, single mechanism; [medium] = disassembled but depends on a runtime value (register[0], FLAG236); [open] = needs a live read/test.

---

## Q1 — Which 2.2 NPC/record carries SEL-4 / SEL-3 / SEL-7? Is there a face-dispatch sel-4→world-map path with a live trigger?

### The dispatch model (2.2 main loop, 0x0805815a) [verified]

```
0x0805815a: op 0x05
0x0805815b: op 0x21  PLAYERLOOP (movement + interaction detection; sets the VM SEL
                                  from the feet tile, or from the NPC record on A-press)
0x0805815c: op 0x41  selector->VAR[96]   (copies [0x03002c40] into VAR96)
0x08058164: op 0x30  VAR[96] == 0 -> 0x08058189
0x0805816e: op 0x28  SEL = byte@0x03002c40
0x08058173: op 0x1d  SWITCH n=5  (input-subtype dispatch)
              [1->0x0805815a loop, 2->0x08058645, 3->0x08058632,
               4->0x080581ac (Sunny-menu stub), 5->0x0805815a loop]
0x08058189: op 0x1d  SWITCH n=7  (feet / NPC-record dispatch)
              [1->0x080586a6, 2->0x080586ff, 3->0x08058758, 4->0x08058848,
               5->0x080589ca, 6->0x08058d52, 7->0x08058dfe]
0x080581a7: op 0x0c  JUMP 0x08058658   (generic menu; reached when SEL == 0)
```

Two selectors, not one:

- **Input subtype** (`[0x03002c40]`, copied to VAR96 by op 0x41): set by the native input handler on new button presses — B→1, Select/L→2, Start/R→3. Dispatched by the **n=5 SWITCH**. No code in the ROM writes 4 (whole-ROM literal census, `var96_writer_report.md`: 191 occurrences of the u32 `0x03002c40`, only 7 native literal-pool sites, writing only 0/1/2/3).
- **Interaction SEL** (set by PLAYERLOOP, op 0x21): the feet tile under Hamtaro, the face tile Hamtaro faces when A is pressed, or the NPC record's SEL when A is pressed facing a recorded NPC. Dispatched by the **feet SWITCH (n=7)**. SEL==0 falls through to the generic menu (0x08058658).

2.14's main loop (entry 0x08065c60) has the identical shape — OP41 → BR var96==0 → **n=10 feet SWITCH** (SEL-7 → 0x08065f87, index 6) → n=5 subtype SWITCH — confirming that Panda talk (ent 28, SEL-7) dispatches through the *feet* switch, fed by the PLAYERLOOP's record lookup. There is no separate "face switch" for NPC talks.

### SEL-3 / SEL-4 / SEL-7 handlers in 2.2 [verified]

All three are **feet-switch cases** (n=7). All open word menus. None sets var18, none has a feet or face tile in either attr blob, none has an NPC record (see below).

| SEL | Handler | Menu | Item handlers / effect |
|-----|---------|------|------------------------|
| 3 | 0x08058758 | 4-item [1,2,3,4] | item1 0x0805877e: FLAG237-gated dialogue (FLAG237=1; TEXT 0x08471a2c); item2 0x080587c9: TEXT 0x08471b51; item3 0x080587e1: NATIVE 0x08049649 + wordvar check; item4 0x0805869c (shared). All JMP main loop. No exit. |
| 4 | 0x08058848 | 4-item [1,2,3,4] | item1 0x0805886e: **Oxnard/Pepper reunion dialogue** (see refutation below); item2 0x08058944; item3 0x0805895c; item4 0x0805869c (shared). All JMP main loop. No exit. |
| 7 | 0x08058dfe | 5-item [1,2,3,4,13] = Hamha/Hif-hif/Tack-Q/Digdig/Stickie | item1 0x0805867e, item2 0x08058e28, item3 0x08058e3a, item4 0x0805869c (shared); item5 Stickie 0x08058e57: CALL 0x084aef7a, FLAG703 handling, JMP loop. No exit. |

Attr-blob census (48-col stride, both blobs — base 0x08276ffc and flag235 variant 0x08277204, identical SEL census): feet SEL-1 row 35 cols 11–21; feet SEL-6 row 14 cols 3–12; face SEL-1 row 37 cols 11–21; face SEL-2 rows 11–20 cols 41–43. **No SEL-3/4/5/7 feet or face tiles in either blob.** (The face SEL-1/SEL-2 tiles share handlers with the feet SEL-1/SEL-2 tiles: A-press facing the south edge → SEL-1 → RELOAD 20; facing the east edge → SEL-2 → RELOAD 3.)

### SEL-4 item-1 → world map: REFUTED [verified]

The 2to8 trace's claim "SEL-4 item 1 → cutscene → var15=13 → LOAD scene 10" is **wrong for 2.2**. The item-1 handler (0x0805886e) is:

```
CALL 0x084ad61b; CALL 0x08058fa3;
TEXT 0x08471e1c "Oh! Thanks to you, Pepper and I are gettin' along great! It's just like it was before!"
TEXT 0x08471e73 "Oh, really? JUST like before, huh? … Oxnard… I love you MORE than ever!♡"
TEXT 0x08471ed4 "!!!!!!!!!!!! I…I'm so…so… HAAAPPYYYYYY!! Yipee! Ham ham hooray!"
TEXT 0x08471f16 "Tee hee hee…♡"
OP05; op 0x3c; … JMP 0x0805815a (main loop)
```

No SETVAR var15, no LOAD scene 10 in the first 45 commands, and CALL 0x08058fa3 (DFS: 21 commands, **no terminals**) is a small helper with no var/LOAD. The var15=13 + LOAD scene 10 tail belongs to the **SEL-5** handler (0x08058d4c / 0x08058d50) — the 2to8 trace conflated the two. SEL-4 item-1 is the Oxnard reunion *dialogue* (ent 16 = Oxnard, at (16,11) in 2.2), not an exit.

### NPC records: 2.2 has none [high]

- Setup RECORDS ops at **0x08058580** (ents [10,13,0,0]) and **0x08058597** (ents [10,0,0,0]); both have **recl_src = 0x0**. Raw bytes (first): `20 0a 0d 00 00 01 40 01 20 01 d0 e2 01 02 00 00 00 00` (ents [10,13,0,0], opts 0x01, limits 320/288, coll 0x0201e2d0, recl_src 0x0).
- op 0x20 handler (0x08002b30, disassembled): a recl_src (or coll) value **≤ 0xf is resolved through the pointer-register table at 0x03002ba0** (16 u32 slots; kb confirms). So recl_src=0x0 → **register[0] (0x03002ba0)**.
- Initializer 0x0800618c (disassembled): if recl_src==0 → **ZEROES all 32 record slots at 0x030021e0** (loop at 0x0806258); else copies 32 u32s from recl_src to 0x030021e0.
- **2.2's entry/setup contains no op 0x53** (pointer-register set; handler 0x08003240: `register[idx] = value`, operands u16 idx + u32 value, 7 bytes). 2.20's setup also sets none. So register[0] at 2.2 entry is a stale value from an earlier room, or 0.
- The only op 0x53 sites in scene 2 are 2.8 (0x0805f2ad/0x0805f2b4) and 2.14 (0x080656fa/0x08065701), both setting register[0]=**0x086b4b20**, register[1]=0x086b4b50. But **0x086b4b20 / 0x086b4b50 are NOT record lists** — their 32 u32 slots are non-pointer data (e.g. 0x90ca24a0, 0x980200a7, …), so even if register[0]=0x086b4b20, the initializer copies 32 non-record words and the scanner finds no valid records. If register[0]=0, the list is zeroed. **Either way: no talkable NPC records in 2.2 in this lineage.**
- No op 0x4d exists anywhere in scene 2 (0x08057000–0x0806e000) to patch record slots in later.
- recl_src=0x0 is extremely common across the ROM (dozens of rooms) — it is the normal "use pointer-register 0" form, not a "no records" marker per se. What makes 2.2 record-less is that **2.2 never sets register[0]** while its RECORDS ops depend on it.
- Full scene-2 reclist census (v29_v): **no list contains ent 16/19/28 with SEL 3/4/7 for 2.2.** The SEL-5 (ent 16), SEL-4 (ent 19), SEL-7 (ent 28) records exist **only** in 2.14's lists (0x080674c0 / 0x080674d4 / 0x080674e0). 2.20's list (0x080e26c0) = ent 21 SEL-0/SEL-10 only. The 2.2x lists (0x080e2610 / 0x080e2680 / 0x080e24e0) carry ent 19 SEL-9, ent 32 SEL-12, ent 33 SEL-13, ent 21 SEL-8, ent 38 SEL-9 — used by 2.17–2.20-type rooms, not 2.2.
- Live corroboration: the QS5 menu (pc 0x0805865E) is the **generic** menu (MENU @0x0805865d), reached via SEL==0 fall-through — the A-press that opened it dispatched **no** record SEL. Consistent with an empty record list.
- **Live check:** read 0x03002ba0 (register 0) and 0x030021e0 (32 record slots) in 2.2.

### Face/subtype-4 → world map: dead [verified]

- The n=5 subtype switch's sel-4 target @**0x080581ac**: CALL Sunny menu 0x08057191; SEL=VAR96; SWITCH n=4 → [0x080581cb (LOAD scene 2), 0x080581d2 (Boutique), 0x080581dc (cancel), 0x080581e1 (LOAD scene 10)].
- The Sunny menu (0x08057191: MENU count=9, items [138,139,140,141,142,143,95,96,103]) item 9 **does** set var96=4 (verified, v29_t) — but the stub is reached only when the subtype `[0x03002c40]`==4, and **no code writes 4** (see census above). Same dead pattern as Boo Manor and the other 2.x rooms (21 CALL sites of 0x08057191 total). **No live trigger exists in vanilla.**
- Subtypes 2/3: sel2 → 0x08058645 (CALL 0x080d0fb0 + setup-refresh 0x080581e8); sel3 → 0x08058632 (CALL 0x080d01c4 word-learn + setup-refresh). Neither exits. Subtype 1/5 → main loop.

**Q1 answer:** no 2.2 NPC or record carries SEL-3/4/7 (no tiles, no records, no carrier). The handlers exist in code only. There is no face-dispatch sel-4→world-map path with a live trigger — the stub is dead.

---

## Q2 — Why don't the flag235 OP35 SEL-5 patches install on the bridge-walk entry?

### Installer sites (exactly two) [verified]

1. **Setup 0x08058218, flag235 branch @0x08058349:** CALL 0x080599cb (variant blob) then CALL **0x080599d5** (OP35 patch 1). Patch 2 (0x080599e4) is fall-through only from patch 1.
2. **Oxnard reunion fragment @0x08059301 / 0x08059306:** CALL 0x080599cb then CALL 0x080599d5, immediately after **FLAG235=1 @0x080592fd**.

OP35 operands (raw bytes): patch1 @0x080599d5 `35 0c 74 27 08 cc e6 01 02 08 00 0c 00 60 00` (src 0x0827740c, dst 0x0201e6cc = map+1020, p1=8, p2=12, p3=96); patch2 @0x080599e4 `35 24 74 27 08 44 ec 01 02 1a 00 02 00 60 00` (src 0x08277424, dst 0x0201ec44 = map+2420, p1=26, p2=2, p3=96). Decompressed: patch1 = 44 u16 = 11 rows × [0x405, 0, 0, 0xf000] (**feet SEL-5 col 30 rows 10–20**, wall col 33); patch2 = 26 u16 = 13× 0x405 then 13× 0xf000 (**feet SEL-5 row 25 cols 10–22**, wall row 26).

### Gating [verified]

- Setup checks **flag236 FIRST** (0x08058325 → 0x0805833f: CALL 0x080599cb **only**, no patches) and **flag235 second** (0x0805832d → 0x08058349: blob + patches).
- **FLAG235=1 has exactly one writer in the ROM: 0x080592fd** (the reunion fragment). **FLAG236 has NO script writer anywhere** (raw scan for the FLAG236=1 byte pattern: none; flag_sites writers: []). FLAG236 readers: only 0x08058325.
- The reunion fragment is the tail of the **var126==4 arrival fragment**: entry @0x08058146 → 0x08058155 → CALL 0x08059014; the fragment runs through 0x08059180 → sets FLAG679=0, FLAG235=1, installs the patches, RET. (BFS entry→0x08059180: NO PATH — it is reached by fall-through from the var126==4 fragment, whose only referrer is the entry's var126==4 branch.) So the reunion installs the patches on the visit where it runs (var126==4); on later visits the setup's flag235 branch should install them.

### The entry path does run, and nothing wipes the patches afterwards [verified]

- **RELOAD runs the scene-table entry.** op 0x0d RELOAD handler (0x08001dbc, disassembled): reads the current scene, reads the new subscene from the operand, then `bl 0x080009f8` (**the scene loader**) — the same loader op 0x0e LOAD uses. The loader reads the scene table (`0x08466944 + scene*4`), takes the descriptor (`+ sub*16`), and **installs descriptor+0x00 (the entry event, 0x08058134 for 2.2) at 0x03002c50**. So RELOAD 2 into 2.2 DOES run entry 0x08058134 → setup 0x08058218.
- **The RELOAD post-calls do not touch the attr map.** 0x0800ace4 zeroes a byte array at **0x03002da0** (entity state, length from [0x03002db0]); 0x0800ad0c rebuilds per-entity structs (8 bytes each). Neither writes to the attr map (0x0201e2d0) or the record list (0x030021e0). (Literals resolved, v29_y.)
- **op 0x07 census (scene 2):** only 0x080599c1 (base blob 0x08276ffc) and 0x080599cb (variant blob 0x08277204) install the 2.2 map. Nothing reinstalls the blob after the patches within the entry path — **except the SEL-5 handler tail** (0x08058d0f: CALL 0x080599cb only, reinstalling the blob *without* patches as it exits to the world map — harmless, since you are leaving; but note a SEL-5 step wipes the patches for the rest of the visit).
- The setup-refresh subroutine (0x080581e8, called by the face sel2/sel3 handlers and the SEL-7 item handlers) re-runs the setup (JMP 0x08058218) — it would re-run the patches too, under the same flag gating.

### Elimination [high]

FLAG235=1 in QS5, and the reunion is its only writer, so the reunion ran in an earlier visit → at the bridge-walk entry FLAG235=1 → the setup's flag235 branch should install the patches → they did not → either **FLAG236==1 at entry** (the flag236-first branch installs the blob only) or the entry did not run (disproven above: RELOAD→loader→entry is verified, and the game sits in the 2.2 main loop, pc 0x0805815c). **Prime suspect: FLAG236==1.** Its setter is unknown — no script writer exists, so it was set by a one-shot, the AP client, or native code (a native write would not show in the opcode-pattern scan). **Deciding live test: read FLAG236 (flag byte 0x03002195 bit 4) in 2.2, plus a fresh map dump after a controlled 2.2 entry.** If FLAG236==0 live and the tiles are still absent, the static model has a genuine gap.

### Live actions that re-run the patches

- (a) Re-enter 2.2 with FLAG236==0 — one-shot FLAG236=0 first if the live read shows 1, then re-enter and re-dump the map.
- (b) **var126=4 replay:** one-shot var126=4, then re-enter 2.2 → the Oxnard reunion fragment replays (cutscene) and installs the patches at its end (CALL 0x080599d5 @0x08059306). var126's QS5 value is unknown — read it live first.
- (c) LOAD-entry test — see Q5, test 2.

---

## Q3 — 2.20 feet SEL-2 / SEL-11 / SEL-22 / SEL-23 destinations

All from the 2.20 entry (0x0806b170), main loop 0x0806b17f, feet SWITCH n=25. [verified]

| SEL | Tiles (blob coords) | Up | Down | Left/Right | A (X) |
|-----|---------------------|----|------|-----------|-------|
| **2** | row 35, cols 9–27 | — (falls to main-loop tail) | **RELOAD 11 @0x0806b59a → 2.11** | — | — |
| **11** | rows 16/19/22 (bridge) | 0x0806b7a9: **var425 staging** (0→1→2→3; at var425==3 → SEL-1 path 0x0806b4e7 → **RELOAD 2 @0x0806b576 → 2.2**) | 0x0806b978 (bridge down-steps by var425) | 0x0806bb74 (bridge side-steps by var425) | var425 fragment 0x0806b5c2 (var425==0 → SEL-3 menu @0x0806b59c; else menu @0x0806b5d1, alt item3 → 0x0806c956) |
| **22** | (22,11) | 0x0806bfa1 → 0x0806bfca wait-loop (SETVAR var96=0; NATIVE 0x08019dc5; wait var96==1) → 0x0806bfe3 → JMP 0x0806bb74 (bridge machinery) → (var425==3) → **RELOAD 2 → 2.2** | 0x0806b978 | 0x0806bb74 | 0x0806b5c2 |
| **23** | (22,28) | same as SEL-22 (0x0806bfa1 → wait-loop → bridge machinery → RELOAD 2 → 2.2) | 0x0806b978 | 0x0806bb74 | SEL-3 menu directly (@0x0806b59c) |

Also: SEL-12 has no Up branch (Down → 0x0806b978; Left/Right → 0x0806bb74; A → 0x0806b5c2); SEL-13 Up → 0x0806b7a9 (same as SEL-11). SEL-1 (row 13, bridge north) + Up → 0x0806b4e7 → **RELOAD 2 → 2.2** (the bridge-north exit). SEL-4 (@0x0806b5f2) opens a 6-item menu [1,2,3,4,48,0] (Heyhoo) — a menu, not an exit.

2.20 attr-blob variants, selected by var123 (SWITCH n=6 @0x0806d70d): var123=1 → 0x082c9320; 2/4/5 → 0x082c9504 (plain — matches the live census); 3 → 0x082c96cc (adds SEL-9, 47 cells); 6 → 0x082c98b8 (adds SEL-17 at (35,25)); 0 → no blob. All variants share feet SEL-1 row 13, SEL-2 row 35, SEL-11 rows 16/19/22, SEL-22 (22,11), SEL-23 (22,28). **No face SELs in any 2.20 blob** (face census empty).

2.20's records: reclist 0x080e26c0 = ent 21 SEL-0/SEL-10 only; ent 21 is PLACEd at (28,23) only when var430==1.

**None of SEL-2/11/22/23 leads to the world map or 2.14.** The DFS terminals from the SEL-11/22 Up paths include LOAD scene 10/2, but only through the dead var96==4 stub (0x0806b22f — the same subtype-4 dead code as 2.2's). Live 2.20 exits are RELOAD 2 → 2.2 and RELOAD 11 → 2.11 only.

Note on the "face SEL-3 south edge" from the live dump: no face SEL-3 tile exists in any 2.20 blob, and 2.20's reclist has no SEL-3 record. The SEL-3 menu (pc 0x0806B5A2) is the SEL-3 *handler's* menu (@0x0806b59c), reached via a bridge-tile A-press → var425 fragment (var425==0) → SEL-3 menu — not via a face SEL-3 tile. The live "face SEL-3" label most likely describes that A-press path (or a face-decoding convention difference in the live dump). [medium]

---

## Q4 — What do pc 0x0806B5A2 (2.20 zombie menu) and pc 0x0805865E (2.2 mid-menu) wait on?

### pc 0x0805865E (2.2) [verified]

- MENU op at **0x0805865d** + 1. The **generic 4-item menu** [1,2,3,4] (Hamha/Hif-hif/Tack-Q/Digdig), items @0x084aab26, pred @0x084aab54 (all TRUE). Reached via feet-SWITCH fall-through (SEL==0 — e.g. X-press on plain floor, or facing an NPC with no record) → JUMP 0x080581a7 → 0x08058658 → CALL 0x084a9eee → MENU. Item handlers (0x0805867e/88/92/9c) CALL 0x084ad5f5 / 0x084ad6a0 / 0x084ad8bc / 0x084ae8c1, then JMP main loop.
- It waits on a normal menu selection: **X selects, B (Z) cancels** — B demonstrably closed it live, back to main loop 0x0805815C. No zombie behaviour.

### pc 0x0806B5A2 (2.20 zombie) [high]

- MENU op at **0x0806b5a1** + 1, inside the SEL-3 handler (0x0806b59c). The **same** 4-item menu (same items @0x084aab26, same pred @0x084aab54). Its item handlers (0x0806c14b / 0x0806c49b / 0x0806c556 / 0x0806ca02) all return to the main loop — except Tack-Q item3, which JMPs to an undecoded tail at 0x0806cb3a. None loops back to the menu.
- MENU op handler (0x0802e10, disassembled): copies the 8 operand bytes to a menu struct, resolves the items/pred pointers (with ≤0xf pointer-register indirection), calls the menu-open routine **0x080084dc**, then sets a flag byte (stores 9/0 or 1 depending on a halfword check). The input wait itself lives inside 0x080084dc (not yet disassembled).
- Statically there is **no mechanism** in the MENU op or its item handlers that accepts D-pad input but ignores A/B/Start. The zombie is most likely an **input-delivery artifact** (speed too low for X/B presses to register as new presses, or a stale held button), **not** a script-level wait. The 2.2 menu is the identical MENU op and B demonstrably closed it.
- Recommended live retest: raise speed to **100%** (with `=`, re-check the OSD — it resets on every load), then a **2s X hold** to select, Z to cancel. **Do not open the 2.20 SEL-3 menu again until speed is verified at 100%.** Escape remains F4-load.

---

## Q5 — Live recipe: 2.2 → world map → 2.14

### No direct exit exists — plain statement

In the QS5 lineage as it stands (FLAG235=1, SEL-5 tiles absent, no SEL-4 exit, subtype-4 dead, SEL-3/SEL-7 unreachable), **there is no direct live 2.2→world-map exit.** The recipe below is therefore conditional on first restoring the SEL-5 tiles, followed by the discriminating tests and the best alternatives.

### Conditional route (if the SEL-5 tiles install)

1. **2.2 → world map:** step onto a feet SEL-5 tile — **col 30, rows 10–20**, or **row 25, cols 10–22** — → SEL-5 cutscene (handler 0x080589ca) → **var15=13** → **LOAD scene 10** (world map). (Do not step on a SEL-5 tile expecting the tiles to persist: the handler's tail reinstalls the blob without patches as it leaves — moot, since you are leaving.)
2. **World map → 2.14:** select 2.14 — **var15=14 + var108=2 + X** (as given in the route).
3. **2.14 (var125==2):** SEL-7 (Panda, ent 28) talk → menu item 1 Hamha (no Down) → **var125=3** → SEL-7 again → give (predicate FLAG165 OR 166/167/168 accepts; clear sub sets FLAG472=1) → world map → **var15=7 + X → 2/7** → minecart SEL-1 + hold Up → 2.8 gate → **var125=7** → back UP → predicate REJECTS → menu var125==7 → Hamha → lesson → **FLAG137=1, var125=8**.
   - Steps 2–3 are from the 2to8 trace and were **not** re-verified in this session; the 2.14 SEL-7 records (ent 28 SEL-7 in lists 0x080674c0/d4/e0) and the SEL-7 handler (0x08065f87) are confirmed here only as existing.

### Discriminating tests / alternatives (in order)

1. **Live FLAG236 read in 2.2** (flag byte **0x03002195 bit 4**) + a fresh map dump after a controlled 2.2 entry. If FLAG236==1 → one-shot FLAG236=0, re-enter 2.2, re-dump; if the SEL-5 tiles appear, the route is unblocked. If FLAG236==0 and the tiles are still absent, the static model has a genuine gap — report it before proceeding.
2. **LOAD-entry patch test (diagnostic):** F4-load QS4 (`wild-619-mightt-learned`, md5 `b9056990`, 6/19) into a **scratch slot — do NOT overwrite QS5** — enter 2.2 from the world map (var15=2 + X), dump the map. If SEL-5 tiles are present → the LOAD entry installs them and the bridge-walk RELOAD entry is the culprit. If absent → the patches do not install on LOAD either (points to FLAG236==1 or a deeper issue). Then F4-load back to QS5 (md5 `a57d76d3`) to restore the route state. **Note:** QS4 is a different lineage (86 words, var125=1) — this test is diagnostic only; it does not continue the QS5 route.
3. **var126=4 replay:** one-shot var126=4, re-enter 2.2 → the Oxnard reunion fragment replays and installs the patches (CALL 0x080599d5 @0x08059306). Read var126 live first (its QS5 value is unknown).
4. **Via 2.20 SEL-2 + Down → RELOAD 11 → 2.11:** 2.11's exits are **not traced** in this session — an untraced candidate, not a recipe. Needs a 2.11 exit trace first.
5. **Via 2.2 SEL-2 → RELOAD 3 → 2.3:** 2.3's exits are **not traced** in this session — an untraced candidate, not a recipe.

Also: read **register 0 (0x03002ba0)** and the **record list (0x030021e0, 32 slots)** in 2.2 to confirm the empty-records finding (§Q1).

---

## Corrections to the 2to8 trace

- **SEL-4 item-1 → var15=13 → LOAD scene 10 is wrong for 2.2.** It is the Oxnard reunion dialogue (TEXTs 0x08471e1c/0x08471e73/0x08471ed4/0x08471f16, JMP main loop). The var15=13 + LOAD scene 10 tail belongs to the **SEL-5** handler (0x08058d4c / 0x08058d50).
- The 2.2 "face-dispatch sel-4" is the **subtype-4 branch of the n=5 switch** (selector = `[0x03002c40]`), not a face-tile dispatch; it is dead because no code writes 4.
- SEL-3/4/7 are **feet-switch cases** (n=7), not NPC-talk dispatches in 2.2 — they have no tiles and no records. (In 2.14, SEL-7 *is* an NPC-talk dispatch, via the n=10 feet switch fed by the PLAYERLOOP's record lookup.)

## Probe index (scripts in `~/workspace/hamtaro/`, outputs in `v29_out/`)

- **v29_a** — scene descriptors/entries (2.2/2.20/2.14/2.3/2.7/2.8), setup flag branches, OP35 raw bytes.
- **v29_b** — 2.20 entry, main loop, DFS terminals.
- **v29_c** — setup flag236/flag235 branches; op 0x07 installers (0x080599c1/0x080599cb).
- **v29_d** — FLAG235/236 writers/readers; patch-blob re-decompression.
- **v29_e** — setup DFS (PLACE ops, RECORDS ops, gates); reunion fragment; SEL-5 handler tail (blob reinstall, var15=13, LOAD scene 10).
- **v29_f** — face sel2/sel3 handlers; generic menu (MENU @0x0805865d, pc parks 0x0805865E).
- **v29_g** — failed (missing /tmp map files, lost to VM reset #72); superseded by v29_l.
- **v29_h** — 2.20 setup fns (fn1/fn2/fn3), RECORDS recl_src 0x080e26c0, four op 0x07 installs.
- **v29_i** — 2.20 feet handlers (SEL-1/2/3/4), SEL-3 menu, pc 0x0806B5A2 = MENU+1.
- **v29_j** — FLAG236=1 raw scan (none); op 0x20 census; 2.20 reclist; descriptor +4 data.
- **v29_k** — 2.2 feet handlers SEL-1..SEL-7.
- **v29_l** — entry var126==4 fragment; setup tail; op 0x4d census (none in scene 2); BFS to 0x080597d2.
- **v29_m** — 2.20 feet handlers SEL-11/12/13/22/23; var96==2/3/4 stubs; main-loop tail.
- **v29_n** — menu item handlers (2.20 SEL-3/SEL-4, 2.2 generic, 2.20 flag6).
- **v29_o** — RECORDS raw bytes; PLACE op raw; descriptor callback lists; referrers (setup-refresh, generic menu).
- **v29_p** — Capstone: op 0x0d RELOAD handler, op 0x0e LOAD handler, loader 0x080009f8.
- **v29_q** — attr-blob census (2.20 four variants; 2.2 base + variant, identical SEL census).
- **v29_r** — 2.20 var123 blob SWITCH; Sunny destination menu (item 9 → var96=4).
- **v29_s** — words.json (word IDs for menu items).
- **v29_t** — 2.20 bridge staging (var425 0→1→2→3); SEL-4 item-1 handler + TEXTs; Sunny menu item handlers; op 0x07 census.
- **v29_u** — Capstone: op 0x20 handler, initializer 0x0800618c, RELOAD post-calls, MENU handler.
- **v29_v** — all scene-2 reclists decoded (ent, SEL) per slot.
- **v29_w** — pointer-register table base (0x03002ba0); op 0x53 sites in scene 2.
- **v29_x** — 0x0806bfca wait-loop; DFS terminals from 0x0806b7a9/0x0806bfa1; SEL-4 item-1 TEXTs; reunion BFS (no path).
- **v29_y** — RELOAD/loader/initializer literal resolutions.
- **v29_z** — op 0x53 handler disassembly; 0x086b4b20/0x086b4b50 contents; op 0x20 recl_src census (ROM-wide).
- **v29_aa** — 2.2 main-loop dispatch (annot); 2.14 main loop (n=10 feet SWITCH, SEL-7 → 0x08065f87).

## Open live checks (for the parent / main agent)

1. FLAG236 read in 2.2 (0x03002195 bit 4) + fresh map dump after a controlled entry.
2. Register 0 (0x03002ba0) + record list (0x030021e0, 32 slots) read in 2.2.
3. LOAD-entry patch test via QS4 (diagnostic, scratch slot, restore QS5 after).
4. 2.11 and 2.3 exit traces (if those alternatives are pursued).
5. 2.20 SEL-3 zombie retest at 100% speed (2s X hold).
