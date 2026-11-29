# Sandy Bay 4/2 story progression — static trace report

**Date:** 2026-11-05. **Method:** static only (hamtools `events.walk` + whole-ROM
censuses on the base ROM at `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`).
No emulator, BizHawk, savestates, or live game touched. Nothing here is encoded as AP
logic; open decisions rest with the user/parent.

**Status labels:** **Traced** = read directly from ROM scripts with an address.
**Provisional** = inferred, not yet confirmed by a test. Anything not labelled is traced.

**Scripts:** `s42_a.py`–`s42_j.py`, `s42_common.py` in `~/workspace/hamtaro/`.
**Builds on:** `sandy_bay_report.md` (s4_a–s4_l), `sel7_trigger_report.md` (s7b_a–s7b_j).

---

## 0. Headline — the 4/2 chain, and where it blocks

The Blue Tail / Shy Girl award (VAR79=7) fires only from the 4/1 entry cutscene,
gated on **VAR130==8 AND VAR416==4** (sel7 report). Both gates are set in 4/2,
inside a single 4/2 visit, by this chain:

1. **VAR131 0 → 1 → 2 → 3 → 4 → 5 → 6** through 4/2 menu interactions and
   cutscenes (§2).
2. **VAR417 = 3** by triggering 4/2 case 8 (sel 8) or case 11 (sel 11) (§3).
3. **FLAG169 = 1**, set in 4/1 by the 2-item menu item 1 (0x08084dd5), which
   also teaches Ta-Dah and sets VAR130=7 (§4). **This is a 4/1-side prerequisite
   that must be in place before the 4/2 VAR130=8 paths open.**
4. With VAR131==6, VAR417==3, VAR427==0, FLAG169==1: trigger 4/2 case 9/10/11
   → menu item 5 → handler `0x080875bb` → `0x08087631` → CALL the VAR416
   machine `0x08087cef` (sets **VAR416=4**) → JUMP `0x08086832` (sets
   **VAR130=8**) → RELOAD 1 → 4/1 entry runs phase C → award (§1, §5).
5. **Re-entering 4/2 resets VAR131 6→4** (entry machine, §6), so steps 1–4 must
   complete inside one 4/2 visit once VAR131 reaches 6 — do not leave 4/2
   between the VAR131=6 cutscene and the award handler.

**Blocking open items for the live run (see §8):** (a) the 4/1→4/2 route —
RELOAD 2 lives in 4/1 case 1 (sel 1 + Down), but sel 1 has **no tile and no
record in the live VAR130=1 state**; (b) the 4/2 NPC→selector mapping — 4/2 has
no op-0x20 record list (reclist pointer is null), so its NPC records are
installed by the native `0x084abe51` from the roomdata, whose format is
undecoded; (c) the VAR131 2→3 and 3→4 cutscene entry points are reached by
fall-through inside long cutscene blocks, not by a direct menu target, so the
exact player action that starts each is unpinned; (d) the 4/1 VAR130→blob
SWITCH indexing (1-based vs 0-based) and the patch bit semantics are ambiguous,
which decides at which VAR130 the sels 7/8/9 (and possibly sel 1) tiles appear.

---

## 1. The two VAR130=8 paths in 4/2 (traced)

Both set VAR130=8 at `0x08086832` (then CALL `0x084a9fcc`, RELOAD 1 → 4/1).
Both require **FLAG169==1**. Neither sets VAR416 — only the `0x08087631`
handler CALLs the VAR416 machine, so only Path B sets both gates.

### Path A — case 5 menu item 5 (`0x08087509`)

Reached from 4/2 case 5 (sel 5) when VAR131>=5: the 6-item menu
(`0x0808693c`, ids `0x08089802`) item 5, or the 7-item menu (`0x08086974`,
ids `0x08089808`) item 5 → `0x08087509`.

```
0x08087509: CALL 0x08087e80; CALL 0x084afa78; CALL 0x084ac612
0x08087518: FLAG[169]==1 -> 0x08087548
0x08087520: CALL 0x08088fb9
0x08087525: VAR[131] == 6 -> 0x0808753e
0x0808752f: CALL 0x08088fa6; CALL 0x08088e9c
0x08087539: JUMP 0x080875b6 (-> JUMP 0x08087b3b, back to loop; NO VAR130=8)
0x0808753e: CALL 0x08088f1d; JUMP 0x080875b6   (VAR131==6, FLAG169==0: no VAR130=8)
0x08087548: FLAG[277]==1 -> 0x08087585
0x08087550: FLAG[277]=1
0x08087554: CALL 0x08088fc5; CALL 0x08087c3c   (sets VAR130=5, VAR416=3)
0x0808755e: CALL 0x08088fd4; CALL 0x08088fe0; CALL 0x0808850b; CALL 0x08088fef
0x08087572: CALL 0x080885b8; VAR[18]=13; CALL 0x08088ff9
0x08087580: JUMP 0x08086832   (VAR130=8)
0x08087585: (FLAG277 already 1) CALLs incl 0x08087c3c; VAR[18]=13; CALL 0x08089028
0x080875b1: JUMP 0x08086832   (VAR130=8)
```

Gates: **FLAG169==1** (else no VAR130=8). FLAG277 is set to 1 on the first
pass (it only selects which dialogue variant runs). The block CALLs
`0x08087c3c` (sets VAR130=5, VAR416=3) on the way to VAR130=8 — so in this
path VAR130 passes through 5 and VAR416 through 3 before VAR130=8 lands.
**This path does NOT set VAR416=4**; it is only useful if VAR416 is already
4 (set earlier via Path B's machine, or otherwise).

### Path B — case 9/10/11 menu item 5 (`0x080875bb` → `0x08087631`)

Reached from 4/2 case 9/10/11 (sel 9/10/11) → the shared menu at `0x08086ad2`
→ 6-item menu (`0x08086b03`, ids `0x08089802`) item 5, or 7-item menu
(`0x08086b31`, ids `0x08089808`) item 5 → `0x080875bb`.

```
0x080875bb: CALL 0x08087e9f; CALL 0x084afa78; CALL 0x080883d2; CALL 0x084ac29c
0x080875cf: FLAG[169]==1 -> 0x080875eb
0x080875d7: CALL 0x08089037; CALL 0x08088f7a; CALL 0x08088eb2
0x080875e6: JUMP 0x08087945   (FLAG169==0: no VAR130=8)
0x080875eb: VAR[417] == 2 -> 0x08087618
0x080875f5: VAR[417] == 3 -> 0x08087631
0x080875ff: VAR[427] == 0 -> 0x0808764a
0x08087609: VAR[427] == 1 -> 0x08087657
0x08087613: JUMP 0x08087664
0x08087618: VAR[427] == 0 -> 0x08087657
0x08087622: VAR[427] == 1 -> 0x08087664
0x0808762c: JUMP 0x0808764a
```

Handler `0x08087631` (entered only from `0x080875f5`, VAR417==3):

```
0x08087631: VAR[427] == 0 -> 0x08087664
0x0808763b: VAR[427] == 1 -> 0x0808764a
0x08087645: JUMP 0x08087657
0x0808764a: FLAG[278]==1 -> 0x080876ab ; else JUMP 0x08087673
0x08087657: FLAG[279]==1 -> 0x080876ab ; else JUMP 0x08087673
0x08087664: VAR[131] == 6 -> 0x08087673 ; else JUMP 0x0808764a
0x08087673: CALL 0x08087cef   (VAR416 machine)
0x08087678: CALL 0x08089043; CALL 0x08088166; CALL 0x08089052; CALL 0x08089061
0x0808768c: CALL 0x08089070; CALL 0x0808907f; CALL 0x08087f45
0x0808769b: op 0x3b; op 0x3b; CALL 0x0808908e
0x080876a6: JUMP 0x08086832   (VAR130=8)
0x080876ab: CALL 0x08087cef   (VAR416 machine, alternate path)
0x080876b0: CALL 0x0808909d; ... (continues; NO VAR130=8 in this path)
```

The `0x08087673` path (VAR416 machine + VAR130=8) is reached when:
- VAR427==0 AND VAR131==6, OR
- VAR427==0 AND VAR131!=6 AND FLAG278==0, OR
- VAR427==1 AND FLAG278==0, OR
- VAR427>=2 AND FLAG279==0.

The `0x080876ab` path (VAR416 machine only, no VAR130=8) is reached when
VAR427==1 AND FLAG278==1, or VAR427>=2 AND FLAG279==1.

**Path B is the complete path**: it CALLs the VAR416 machine (which can set
VAR416=4, §3) and then sets VAR130=8. Gates: **FLAG169==1**, **VAR417==3**
(to enter `0x08087631`), and for VAR416=4 specifically, **VAR131==6** and
**VAR427==0** (see §3).

### The third JUMP referrer

The sel7 report listed three JUMP referrers into `0x08086832`: `0x08087580`,
`0x080875b1` (both inside Path A's `0x08087509` block), and `0x080876a6`
(inside Path B's `0x08087631` handler). There are no other VAR130=8 writers
in the ROM (whole-ROM census confirms `0x08086832` is the sole VAR130=8 site).

---

## 2. VAR131 progression 0 → 6 (traced; cutscene entry points partial)

VAR131 writers (whole-ROM census):
- `0x08085736`: =7 (4/1 phase C, after the award — not part of the 4/2 chain)
- `0x0808668a`: =1 (4/2 entry machine, 0→1)
- `0x08086693`: =4 (4/2 entry machine normalisation)
- `0x08086cb5`: =2 (case-5 menu item 1 handler `0x08086c97`)
- `0x08086f6e`: =2 (case-5 menu item 2 handler `0x08086f55`)
- `0x08087787`: =4 (cutscene block, §2c)
- `0x08087867`: =5 (VAR131=6 cutscene block, §2d)
- `0x080878d4`: =6 (VAR131=6 cutscene block, §2d)
- `0x08088506`: =8 (4/3-range block; after the award chain)
- `0x08088833`: =3 (cutscene block, §2b)

### (a) VAR131 0 → 1 — 4/2 entry (traced)

4/2 entry machine `0x08086643` (CALLed from 4/2 entry `0x08086580`):
VAR417=0, VAR418=0; VAR131==0 → 1 (`0x0808668a`); VAR131>=4 → if ==5 or ==6
→ 4 (`0x08086693`); FLAG141==1 → 4; else unchanged. So on first 4/2 entry
VAR131 0→1. **On any re-entry, VAR131 5→4 and 6→4** — this is why the
VAR131=6 state does not survive leaving 4/2.

### (b) VAR131 1 → 2 — case-5 menu items 1/2 (traced)

Case 5 (sel 5) handler `0x080868c0`: VAR18=19; VAR133==2 → 1-item menu;
VAR130>=10 → 4-item menu; VAR131>=5 → 6-item menu; VAR132<3 → 5-item menu
(`0x08086912`, ids `0x08089818`); else 4-item menu (`0x080868ec`,
ids `0x084aab26`). Both the 4-item and 5-item menus have item 1 =
`0x08086c97` and item 2 = `0x08086f55`:
- Item 1 (`0x08086c97`): VAR131>=3 → `0x08086da3`; else CALLs, VAR131==2 →
  `0x08086d16` (different dialogue); else **VAR131=2** (`0x08086cb5`), then
  FLAG408-gated dialogue CALLs, JUMP `0x08087b3b` (back to loop).
- Item 2 (`0x08086f55`): VAR131>=3 → `0x08086f55`→`0x0808706b`; else CALL,
  VAR131==2 → `0x08086fd9`; else **VAR131=2** (`0x08086f6e`).

So on the first 4/2 visit (VAR131=1, VAR132=0<3): trigger sel 5 → 5-item menu
→ item 1 or item 2 → VAR131=2. (Which NPC gives sel 5 is open, §7.)

### (c) VAR131 2 → 3 and 3 → 4 — cutscene blocks (traced as blocks; player trigger unpinned)

- **VAR131=3** at `0x08088833`, inside the block entered at `0x0808881a`
  (reached from `0x080887f7`: VAR[2]==0 → `0x0808881a`). The block at
  `0x08088780`–`0x0808881a` is a cutscene sequence (CALLs `0x08089133`,
  `0x08089124`, `0x08088943`; VAR131>=3 / VAR422 checks; ent-30 PLACE at
  `0x080887cc`). It has **no direct CALL/JUMP referrer** — it is reached by
  fall-through from a preceding cutscene block. The exact player action that
  starts this chain is **unpinned** (open item).
- **VAR131=4** at `0x08087787`, inside the block at `0x08087762` (CALLs
  `0x084ac58d`, `0x080890e8`, `0x080890f7`, `0x08089106`, `0x08089115`,
  `0x08089191`; then VAR131=4; CALL `0x080883a6`, CALL `0x080897e2`,
  JUMP `0x08087b40`). Also **no direct referrer** — reached by fall-through
  from the preceding cutscene at `0x08087700`–`0x08087762` (which branches on
  VAR417==2/`0x0808773f` and VAR417==3/`0x08087750`). The exact player action
  that starts it is **unpinned** (open item).

Provisional: the 2→3 and 3→4 advances are cutscene progressions driven by
continued NPC interaction in 4/2 (the blocks sit downstream of menu-item
handlers in the 0x08087xxx–0x08088xxx cutscene region). The live run should
watch VAR131 after each 4/2 NPC interaction to find which one advances it.

### (d) VAR131 4 → 5 → 6 — case-4 8-item menu item 7 (traced)

Case 4 (sel 4) handler `0x0808687b`: VAR131==4 → `0x0808688a` (8-item menu,
ids `0x0808980f`, preds `0x0808982c`); else JUMP `0x080867e8` (the FLAG6 menu).
The 8-item menu SWITCH (`0x08086899`) is
[0x08086c8d, 0x08086f4b, 0x08087165, 0x08087426, 0x0808779a, 0x08087b2c,
 **0x08087875**, 0x08087b2c]. **Item 7 → `0x08087875`**, the VAR131=5/6 cutscene:

```
0x08087875: CALL 0x08087e3f; CALL 0x084b00b0; CALL 0x080882e8
0x08087884: op 0x02; op 0x44 x3; op 0x10 x3; op 0x02; op 0x44; op 0x10
0x080878c2: CALL 0x08087e70; CALL 0x084ac444; op 0x50
0x08087863 (earlier in the same block): VAR[427]=0
0x08087867: VAR[131]=5
0x0808786b: CALL 0x080897d2
0x08087870: JUMP 0x08087b36
... (fall-through continuation)
0x080878d4: VAR[131]=6
0x080878d8: CALL 0x080897d2
0x080878dd: JUMP 0x08087b36
```

Note the block sets VAR427=0 (`0x08087863`), then VAR131=5 (`0x08087867`),
then (in the fall-through continuation) VAR131=6 (`0x080878d4`). The
VAR131=6 site has **no direct referrer** — it is reached by fall-through
inside this cutscene block. The block also PLACEs ents 15/17/21/23/24/26 at
(0,0) (hides them) at its start (`0x080877d6`–`0x0808781c`).

So: with VAR131==4, trigger sel 4 → 8-item menu → **item 7** → the cutscene
sets VAR427=0, VAR131=5, then VAR131=6. After this, VAR131==6 and VAR427==0
— exactly the state Path B needs. **Do not leave 4/2 after this cutscene**
(the entry machine would reset VAR131 6→4).

---

## 3. VAR416=4 — the machine `0x08087cef` (traced)

The VAR416 machine is CALLed only from `0x08087673` and `0x080876ab`
(inside Path B's handler). It is a function of (VAR417, VAR427, VAR131):

```
0x08087cef: VAR[417] == 2 -> 0x08087d1c
0x08087cf9: VAR[417] == 3 -> 0x08087d35
0x08087d03: VAR[427] == 0 -> 0x08087d4e   (VAR416=1, FLAG278=1)
0x08087d0d: VAR[427] == 1 -> 0x08087d5b   (VAR416=2, FLAG279=1)
0x08087d17: JUMP 0x08087d68
0x08087d1c: (VAR417==2) VAR[427]==0 -> 0x08087d5b (VAR416=2, FLAG279=1)
0x08087d26: (VAR417==2) VAR[427]==1 -> 0x08087d68
0x08087d30: (VAR417==2) else -> 0x08087d4e (VAR416=1, FLAG278=1)
0x08087d35: (VAR417==3) VAR[427]==0 -> 0x08087d68
0x08087d3f: (VAR417==3) VAR[427]==1 -> 0x08087d4e (VAR416=1, FLAG278=1)
0x08087d49: (VAR417==3) else -> 0x08087d5b (VAR416=2, FLAG279=1)
0x08087d68: VAR[131] == 6 -> 0x08087d7f
0x08087d72: VAR[416]=1; FLAG[278]=1; JUMP 0x08087d83
0x08087d7f: VAR[416]=4
```

**VAR416=4 is set only when the machine reaches `0x08087d68` with
VAR131==6.** In Sandy Bay, VAR427 is 0 (set by the VAR131=6 cutscene at
`0x08087863`; no other VAR427 writer exists in scene 4 — the other writers
are in scene 5 Boo and scene 9). With VAR427==0, the machine reaches
`0x08087d68` only when **VAR417==3**. (The other two routes to `0x08087d68`
are VAR417 ∈ {0,1} with VAR427>=2, and VAR417==2 with VAR427==1 — not
reachable in Sandy Bay, where VAR427==0.) So the requirement is:
**VAR417==3 AND VAR427==0 AND VAR131==6 → VAR416=4.**

VAR417 is set by 4/2 main-loop cases (whole-ROM census, 4/2 range):
- Case 6 (sel 6, `0x08086a1a`): VAR417=1
- Case 7 (sel 7, `0x08086a23`): VAR417=2
- Case 8 (sel 8, `0x08086a2c`): **VAR417=3**
- Case 9 (sel 9, `0x08086ab7`): VAR417=1
- Case 10 (sel 10, `0x08086ac0`): VAR417=2
- Case 11 (sel 11, `0x08086ac9`): **VAR417=3**

Cases 6/7/8 jump to `0x08086a35` (VAR18=16, then a menu gated on VAR133/
VAR130/VAR132); cases 9/10/11 jump to `0x08086ad2` (VAR18=16, then the
menu that contains item 5 → Path B). So **triggering sel 8 or sel 11 sets
VAR417=3**. Note: triggering sel 11 also opens the case-11 menu, whose
item 5 is Path B — so sel 11 → (VAR417=3 set) → select menu item 5 →
Path B is a self-contained sequence, provided VAR131==6, VAR427==0, and
FLAG169==1 all hold at that moment.

FLAG278/FLAG279 are set only by this machine (`0x08087d52`, `0x08087d5f`,
`0x08087d76`) — they record which VAR416 branch was taken (1 vs 2). They
are never cleared in scene 4. Once VAR416=1 or 2 has been set by an earlier
machine run, FLAG278/FLAG279 stay 1 and can divert a later `0x08087631`
run to the `0x080876ab` path (no VAR130=8). **Provisional:** avoid calling
the VAR416 machine with the wrong (VAR417, VAR427, VAR131) combination
before the real attempt, or the FLAG278/279 state may block the VAR130=8
path on a later attempt. (Whether the `0x080876ab` path still sets VAR416
correctly and only skips VAR130=8 is traced — it CALLs the machine, so
VAR416 is still set; only the VAR130=8 JUMP is skipped.)

---

## 4. FLAG169=1 — the 4/1-side prerequisite (traced)

FLAG169 writers (whole-ROM census — exactly two):
- `0x08085732`: FLAG169=0 (4/1 phase C, the award — cleanup after the award)
- `0x08085906`: FLAG169=1 (4/1 handler, see below)

The FLAG169=1 block at `0x08085890`:
```
0x080858b6: VAR[130] == 8 -> 0x080858d0
0x080858c0: op 0x10; op 0x3e; JUMP 0x080858db
0x080858d0: op 0x10; op 0x3e
0x080858db: op 0x02; CALL 0x084ab3bf
0x080858e3: FLAG[299]==1 -> 0x080858f9
0x080858eb: FLAG[299]=1; CALL 0x08085a23; JUMP 0x080858fe
0x080858f9: CALL 0x08085d3b
0x080858fe: CALL 0x084ab3c4; op 0x19
0x08085906: FLAG[169]=1
0x0808590a: op 0x02; op 0x1f (END)
```

Callers of `0x08085890` (whole-ROM referrer scan):
- `0x08084df3` — inside the 4/1 2-item menu item 1 handler (see below).
- `0x080854f1` — inside 4/1 entry cutscene phase A (VAR416=1/2).
- `0x080855a0` — inside 4/1 entry cutscene phase B (VAR416=3).

The 4/1 2-item menu (reached from a 4/1 case, §4a):
```
0x08084d99: VAR[130] == 6 -> 0x08084db1
0x08084da3: VAR[130]=6
0x08084da7: CALL 0x080859e7; JUMP 0x08084db6
0x08084db1: CALL 0x080859f6
0x08084db6: op 0x45
0x08084dbc: MENU count=2 ids=0x084aab2a preds=0x084aab54
0x08084dc6: SWITCH n=2 -> [0x08084dd5, 0x08084e0b]
0x08084dd5: (item 1) CALL 0x084aebb4; CALL 0x084ac58d; CALL 0x08085a05
             CALL 0x0808580a (Ta-Dah lesson, VAR118=50)
             CALL 0x084ac58d; CALL 0x08085a14
             CALL 0x08085890 (FLAG169=1)
             CALL 0x084ac58d; VAR[130]=7; CALL 0x08085a2f; JUMP 0x08084e1a
0x08084e0b: (item 2) CALL 0x084aec09; CALL 0x084ac58d; CALL 0x08085a4a
             JUMP 0x08084e1a
```

So **selecting item 1 of the 4/1 2-item menu teaches Ta-Dah, sets FLAG169=1,
and sets VAR130=7**. This is the 4/1-side step that opens the 4/2 VAR130=8
paths. The 2-item menu is reached from a 4/1 main-loop case behind sels
7/8/9 (sel7 report §6: the VAR130=6 handler at `0x08084da3` and VAR130=7
handler at `0x08084dfd` sit behind cases 7/8/9).

**Circularity note (provisional):** sels 7/8/9 in 4/1 are only available if
the VAR130-selected attr blob installs them (§9). If the blob that installs
sels 7/8/9 requires VAR130>=5, and VAR130=5 is only set in 4/2 (via the
`0x08087c3c` block, itself reached from the FLAG169-gated Path A), the chain
would be circular. The 0-based reading of the VAR130→blob SWITCH (§9) puts
the sel-7/8 blob at VAR130 4–8, which breaks the circularity (VAR130=4 is
reached by the 4/1 entry cutscenes alone). The live test (attr dump at
VAR130=4) resolves this.

---

## 5. The 4/2 entry machine (traced)

4/2 entry `0x08086580`: CALL `0x08086643` (VAR131 machine), CALL `0x080866a5`
(room setup), then the main loop at `0x08086593`.

Room setup `0x080866a5`: op 0x06 loads (map data `0x0831f640`,
`0x083215ec`), op 0x35 blob install, op 0x20 record init **with a null
reclist pointer** (bytes `... 00 00 00 00` — compare 4/1's `80 28 0e 08` =
`0x080e2880`), CALL `0x08089796` (op 0x07 attr-blob load, §7), CALLs
`0x080894dc` (NPC placement by VAR131), `0x08089722` (ent-19 placement),
`0x08089771` (ent-27/29), `0x0808935e` (Hamtaro/Bijou placement),
`0x084abe51` (shared native — installs NPC records from roomdata, §7),
`0x080894d9`; clears FLAG234/233/258/3; VAR40=2.

Main loop at `0x08086593`: op 0x41 selector→VAR96; VAR96==4 → `0x08086611`
(exit handler: CALL `0x080843ed`, BLOB-SEL VAR96, SWITCH n=4 → LOAD 4 hub /
LOAD 10 world map); VAR96==2 → `0x080867ce` (award-caller: CALL
`0x080d0fb0` — does NOT set VAR79, same as 4/1); VAR96==3 → `0x080867b4`
(learn handler: CALL `0x080d01c4`); else SWITCH n=13:
sel 1 → `0x0808680e`, sel 2 → `0x0808683d`, sel 3 → `0x08086861`,
sel 4 → `0x0808687b`, sel 5 → `0x080868c0`, sel 6 → `0x08086a1a`,
sel 7 → `0x08086a23`, sel 8 → `0x08086a2c`, sel 9 → `0x08086ab7`,
sel 10 → `0x08086ac0`, sel 11 → `0x08086ac9`, sel 12 → `0x08086bb8`,
sel 13 → `0x08086c67`. Fall-through: NATIVE `0x0804988d`, FLAG9 →
`0x080867b4`, FLAG8 → `0x080867ce`, FLAG6 → `0x080867e8` (4-item menu),
JUMP `0x0808658a` (loop).

Case summaries (traced):
- **Sel 1** (`0x0808680e`): NATIVE button recompute; FLAG12 (Up) →
  `0x08086820` (RELOAD 1, no VAR130=8 — the block CALLs `0x084aba08`,
  CALLs `0x084a9fcc`, then RELOAD 1 at `0x08086830`, which fires BEFORE the
  VAR130=8 write at `0x08086832`); else loop.
- **Sel 2** (`0x0808683d`): NATIVE; FLAG11 (Left) → `0x0808684f` → RELOAD 3.
- **Sel 3** (`0x08086861`): NATIVE; FLAG12 → `0x08086820` (RELOAD 1);
  FLAG11 → `0x0808684f` (RELOAD 3).
- **Sel 4** (`0x0808687b`): VAR131==4 → 8-item menu (§2d); else the FLAG6 menu.
- **Sel 5** (`0x080868c0`): the VAR131 menu dispatch (§2b, §1 Path A).
- **Sel 6/7/8** (`0x08086a1a`/`0x08086a23`/`0x08086a2c`): set VAR417=1/2/3,
  then the shared menu at `0x08086a35` (VAR18=16; VAR133==2 → 1-item menu;
  VAR132<3 → 5-item menu; else 4-item menu).
- **Sel 9/10/11** (`0x08086ab7`/`0x08086ac0`/`0x08086ac9`): set VAR417=1/2/3,
  then the shared menu at `0x08086ad2` (VAR18=16; VAR133==2 → 1-item menu;
  VAR130>=10 or VAR131==4 → 4-item menu; VAR132<3 → 7-item menu; else
  6-item menu — the 6/7-item menus contain item 5 → Path B, §1).
- **Sel 12** (`0x08086bb8`): a special handler (CALLs `0x08057240`,
  `0x0805727e`; FLAG318; BLOB-SEL VAR[0], SWITCH n=4; JUMP `0x08087b3b`).
  Not part of the award chain (provisional).
- **Sel 13** (`0x08086c67`): 4-item menu → word uses / Digdig.

---

## 6. 4/2 attr map and NPC placements (traced)

### Attr map (traced — decompressed blob `0x08321c38`)

Op 0x07 at `0x08089796` (CALLed from 4/2 setup at `0x08086762`) loads LZ77
blob `0x08321c38` → attr RAM `0x0201e2d0`. Decompressed: 3168 bytes =
1584 u16 = **33 rows × 48 cols**, Tile-A only (no Tile-B selectors):

- **Tile-A sel 1**: row 2, cols 3–38 (long horizontal strip, top).
- **Tile-A sel 2**: col 2, rows 3–31 (long vertical strip, west edge).
- **Tile-A sel 3**: single cell (2,2) (top-left corner).

Through the main-loop dispatch (§5): sel 1 + Up → RELOAD 1 (back to 4/1,
no VAR130=8); sel 2 + Left → RELOAD 3 (to 4/3); sel 3 + Up → RELOAD 1,
+ Left → RELOAD 3. **No tile produces sels 4–13.** Cases 4–13 are therefore
NPC-interaction cases (X-records), not tile cases.

### Record list (traced — null)

The 4/2 setup op 0x20 at `0x08086768` has reclist pointer `0x00000000`
(last 4 bytes `00 00 00 00`, vs 4/1's `80 28 0e 08` = `0x080e2880`).
**4/2 installs no record list via op 0x20.** Its NPC records are installed
by the shared native `0x084abe51` (CALLed from setup at `0x08086795`),
which reads the roomdata `0x08089840`. `0x084abe51` is **not in the script
walk** (it is native ARM code), so the record install is not statically
decodable from the script alone. The roomdata's first 512 bytes are mostly
`(value, 2050)` pairs with increasing values (map/tile data, not an obvious
entity table). **The 4/2 NPC→selector mapping is unpinned statically** — it
needs a live ent + record-table dump in 4/2 (see §8).

### NPC placements at 4/2 setup (traced — BLOB-SEL VAR131)

Setup CALL `0x080894dc` → BLOB-SEL VAR131, SWITCH n=8 →
[0x0808951c, 0x0808951c, 0x0808954b, 0x0808957a, 0x080895b7, 0x08089658,
 0x08089702, 0x0808957a] (indexing 1-based per the main-loop convention;
 if 0-based, shift by one — see §9):
- VAR131=1 (first visit) → `0x0808951c`: ent 16 (13,14), ent 22 (20,10),
  ent 25 (25,15).
- VAR131=3 → `0x0808954b`: ent 16 (13,14), ent 22 (20,10), ent 25 (25,15).
- VAR131=4 → `0x0808957a`: ent 16 (19,15), ent 22 (23,15), ent 25 (15,15).
- VAR131=5 → `0x080895b7`: ent 16 (15,16), ent 22 (19,16), ent 25 (23,16).
- VAR131=6 → `0x08089658`: ent 16 (15,16), ent 22 (19,16), ent 25 (23,16).
- VAR131=7 → `0x08089702`: ent 16 (11,17), ent 22 (17,13).
- (PLACE tile = origin tile; feet = origin + (20,28) px, confirmed in 4/1.)

Other setup placements (traced): ent 19 at (9,8) normally, (9,16) when
VAR131==5/6 (routine `0x08089722`); ent 10 (Hamtaro) at (5,15) and ent 13
at (0,15) when FLAG234==0 (routine `0x0808935e`); ent 27 hidden at (0,0)
and ent 29 at (30,0) if FLAG175==1 (routine `0x08089771`).

The three main NPCs (ents 16/22/25) are the sel-4–13 candidates. Their
identities (which hamster is which) are **unpinned** — the live 4/2 ent
dump will show them. Do not assume ent 16/22/25 map to specific sels
without the live record table.

---

## 7. The 4/1 → 4/2 route (traced, but trigger unpinned in the live state)

RELOAD 2 in the whole scene-4 range occurs at five addresses; the 4/1 one
is `0x0808488f`, inside **4/1 case 1 (sel 1)**:

```
0x08084835: (case 1) NATIVE 0x080498f5
0x0808483a: FLAG[6]==1 -> 0x08084847 (4-item menu)
0x08084842: JUMP 0x08084559
0x08084847: CALL 0x084a9eee; MENU count=4; SWITCH (word uses)
0x08084868: JUMP 0x08084559
0x0808486d: NATIVE 0x080498f5
0x08084872: FLAG[13]==1 (Down) -> 0x0808487f
0x0808487a: JUMP 0x080845be
0x0808487f: op 0x3b; CALL 0x084aba08; op 0x02; CALL 0x084a9fcc
0x0808488f: RELOAD 2   (to 4/2)
0x08084891: NATIVE 0x080498f5
0x08084896: FLAG[11]==1 (Left) -> 0x080848a3
0x0808489e: JUMP 0x080845be
0x080848a3: op 0x3b; CALL 0x084aba08; op 0x02; CALL 0x084a9fcc
0x080848b3: RELOAD 7   (to 4/7)
```

So **4/1 → 4/2 is: trigger sel 1 in 4/1, hold Down → RELOAD 2.**
(And sel 1 + Left → RELOAD 7, to 4/7.)

**Problem (open item): sel 1 has no tile and no record in the live
VAR130=1 state.** The live 4/1 attr map (VAR130=1) has only sels 2/3/4/5,
and the live 4/1 record table contains only ent-30 records (sel 0, sel 13).
So the direct sel-1 route is **not triggerable from the current checkin**
as far as static analysis shows. The 4/0 hub does not help directly: its
menu offers RELOAD 1, 5, 6, 15, 8, 14 (menu SWITCH n=6 targets
`0x080843bf/0x080843c7/0x080843c9/0x080843db/0x080843cd/0x080843d9`), and
RELOAD 2 is only reachable via the VAR15 router when VAR15 is already 2
(`0x080843c1`), which the hub menu cannot set. The most likely resolution
is that a VAR130-advanced attr blob installs a sel-1 tile (§9) — the live
test is to dump the 4/1 attr map at VAR130=2 and VAR130=4 and look for a
sel-1 tile. Alternatively, a roomdata-installed NPC record may carry sel 1;
the live 4/1 record table says no, but only for VAR130=1.

**Do not assume the checkin can walk to 4/2.** Verify the route live
before spending time on the 4/2 steps: check VAR130 in the checkin, dump
the 4/1 attr map, and look for a sel-1 tile (or find another RELOAD-2
trigger).

---

## 8. Live walkthrough (provisional — assembled from the traced chain)

Prerequisites (verify live first): the checkin is scene 4/1; note VAR130,
VAR131, VAR417, VAR427, FLAG169, FLAG278/279. FLAG278/279 should be 0
(they are only set by the VAR416 machine); if either is 1, the
`0x08087631` run may divert to the no-VAR130=8 path (§3).

**Step 0 — 4/1: set FLAG169=1 (and VAR130=7).** Trigger the 4/1 2-item menu
(behind sels 7/8/9 — requires the sel-7/8/9 tiles from the VAR130 blob,
§9) and select **item 1**: teaches Ta-Dah, CALLs `0x08085890` (FLAG169=1),
sets VAR130=7. Verify: FLAG169=1, VAR130=7. (If sels 7/8/9 are not
available at the checkin's VAR130, this step blocks — see §9 and the
circularity note in §4.)

**Step 1 — 4/1 → 4/2.** Trigger sel 1 in 4/1, hold Down → RELOAD 2.
(Trigger unpinned in the live VAR130=1 state — see §7. Verify live.)
On 4/2 entry, VAR131 0→1 (entry machine). Verify: scene 4/2, VAR131=1,
VAR417=0, VAR427=0.

**Step 2 — 4/2: VAR131 1 → 2.** Trigger sel 5 (NPC) → 5-item menu (VAR132=0
<3) → **item 1 or item 2** → VAR131=2. Verify: VAR131=2.

**Step 3 — 4/2: VAR131 2 → 3 → 4.** Continue NPC interaction; the 2→3
(`0x08088833`) and 3→4 (`0x08087787`) advances are cutscene blocks whose
exact player trigger is unpinned (§2c). Watch VAR131 after each NPC
interaction / menu selection and note which one advances it. Verify:
VAR131=4.

**Step 4 — 4/2: VAR131 4 → 5 → 6.** With VAR131==4, trigger sel 4 (NPC) →
8-item menu → **item 7** → cutscene sets VAR427=0, VAR131=5, then VAR131=6.
Verify: VAR131=6, VAR427=0. **Do not leave 4/2 from here on.**

**Step 5 — 4/2: VAR417=3.** Trigger sel 8 or sel 11 (NPC) → VAR417=3.
Verify: VAR417=3. (Sel 11 also opens the case-11 menu — see Step 6.)

**Step 6 — 4/2: VAR416=4 + VAR130=8.** Trigger sel 9/10/11 (NPC) → menu
(6-item if VAR132>=3, 7-item if VAR132<3) → **item 5** → `0x080875bb` →
FLAG169==1 and VAR417==3 → `0x08087631` → VAR427==0 and VAR131==6 →
`0x08087673` → CALL VAR416 machine (VAR417==3, VAR427==0, VAR131==6 →
**VAR416=4**) → JUMP `0x08086832` (**VAR130=8**) → RELOAD 1 → 4/1.
Verify in the RAM log on 4/1 entry: VAR416=4, VAR130=8 (then the entry
cutscene runs phase C).

**Step 7 — 4/1 entry: the award.** On 4/1 entry with VAR130==8 and
VAR416==4, the entry cutscene (CALL `0x080853da`) runs phase C
(`0x080855b6`) → CALL award subroutine `0x0808574f` → VAR79=7 at
`0x08085775`, FLAG258=1, CALL award routine `0x080d0fb0` → loves
increments. **Verify in the RAM log: selector 7 + loves increment on 4/1
entry.** That is the Blue Tail / Shy Girl reunion. (The client reports the
couple from selector + loves increment, as implemented.)

**Fallback — Path A.** If Step 6's Path B is not reachable (e.g. VAR417
cannot be set to 3), Path A (case 5, VAR131>=5, 6-item menu item 5 →
`0x08087509`, FLAG169==1 → VAR130=8) sets VAR130=8 but NOT VAR416=4. It is
only useful if VAR416 is already 4. Do not rely on it as the primary path.

**What NOT to do (traced):**
- Do not use the 4/1 sel-2 strip (row 35) as the reunion trigger — the
  VAR96==2 handler CALLs the award routine without setting VAR79.
- Do not use the 4/2 sel-1 tile + Up (RELOAD 1) as the award trigger — the
  RELOAD at `0x08086830` fires before the VAR130=8 write.
- Do not expect a Tinglie/Ta-Dah/Jamout learn to prove the award — the
  lessons are independently callable from menu handlers.
- Do not leave 4/2 after VAR131 reaches 6 — re-entry resets it to 4.
- Do not call the VAR416 machine with the wrong (VAR417, VAR427, VAR131)
  combination first — FLAG278/279, once set, can divert a later
  `0x08087631` run to the no-VAR130=8 path.

---

## 9. The 4/1 VAR130→blob mapping (traced, indexing ambiguous)

Routine `0x080863ff` (CALLed from 4/1 setup at `0x0808478b`):
```
0x080863ff: op 0x07  (LZ77 load default blob 0x0831efb0 -> attr RAM 0x0201e2d0)
0x08086408: BLOB-SEL VAR[130]
0x0808640b: SWITCH n=11 -> [0x0808645a, 0x0808645a, 0x08086439, 0x08086439,
             0x0808643a, 0x0808643a, 0x0808643a, 0x0808643a, 0x0808643a,
             0x0808644a, 0x08086439]
0x08086439: op 0x1f (END — no patch; default blob only)
0x0808643a: op 0x35 patch B (src 0x0831f174 -> dst 0x0201e63c)
0x08086449: op 0x1f
0x0808644a: op 0x35 patch C (src 0x0831f1dc -> dst 0x0201e63c)
0x08086459: op 0x1f
0x0808645a: op 0x35 patch A (src 0x0831f250 -> dst 0x0201e63c)
0x08086469: op 0x1f
```

Blobs (decompressed, LZ77):
- **Default `0x0831efb0`**: 3456 bytes = 1728 u16 = 36 rows × 48. Tile-A
  sel 2 (row 35, cols 3–38), sel 3 (col 2, rows 13–34), sel 4 (35,2),
  sel 5 (12,2). **This matches the live VAR130=1 attr map exactly**
  (attr_41b.txt), confirming the default blob is the base map.
- **Patch A `0x0831f250`** (at `0x0808645a`): 672 bytes = 336 u16. Nonzero
  values are `0xf000` and small values `0x6`, `0xc`, `0x1` (at local
  indices 126–131 = `0xc`; 141–143, 165–167, 189–191 = `0x1`).
- **Patch B `0x0831f174`** (at `0x0808643a`): 672 bytes = 336 u16. Nonzero
  values are `0xf000` and small values `0x6`, `0x7` (local indices 78,
  102), `0x8` (local indices 112–116).
- **Patch C `0x0831f1dc`** (at `0x0808644a`): 672 bytes = 336 u16. Nonzero
  values are `0xf000` and small values `0x6`, `0xb` (local index 74).

**Indexing ambiguity (open):** op 0x1d SWITCH is 1-based in the main loop
(sel N → case N), but BLOB-SEL + SWITCH may index directly (0-based).
- If **1-based**: VAR130 1–2 → patch A; 3–4 → none; 5–9 → patch B;
  10 → patch C; 11 → none.
- If **0-based**: VAR130 0–1 → patch A; 2–3 → none; 4–8 → patch B;
  9 → patch C; 10 → none.

**Patch bit semantics (open):** the patch values (`0x1`, `0x6`, `0x7`,
`0x8`, `0xb`, `0xc`) lack the Tile-A selector bit (0x0400) that the
default blob's selectors carry (`0x0402`–`0x0405`). Either the op 0x35
write ORs/combines them with the existing cell (or the dst
`0x0201e63c` is a different structure where the low byte is the
selector), or these values are not tile selectors at all. **Provisional
reading:** patch B's `0x7`/`0x8` are sels 7/8 and patch C's `0xB` is
sel 11, and patch A's `0x1` values are sel-1 tiles — i.e. the patches
add the higher-numbered tile selectors. Under this reading, the 0-based
indexing (patch B at VAR130 4–8) is favoured because it makes sels 7/8
available at VAR130=4 (reached by entry cutscenes alone), breaking the
FLAG169 circularity in §4. **Live test:** dump the 4/1 attr map at
VAR130=4 and at VAR130=5; the VAR130 at which sel-7/8 tiles (and any
sel-1 tile) appear resolves both the indexing and the bit semantics.

---

## 10. Open items (provisional / needs a test)

1. **4/1→4/2 route from the live checkin.** RELOAD 2 is in 4/1 case 1
   (sel 1 + Down), but sel 1 has no tile/record at VAR130=1. Resolve by a
   live 4/1 attr dump at the checkin's VAR130 (and at VAR130=2/4/5) to find
   when a sel-1 tile appears, or by finding another RELOAD-2 trigger.
2. **4/2 NPC→selector mapping.** 4/2 has no op-0x20 reclist; records come
   from the native `0x084abe51` + roomdata `0x08089840` (format undecoded).
   Resolve by a live ent + record-table dump in 4/2 (same method as
   `records_41c.txt` + `ent_dump_41.txt` for 4/1), then compute each NPC's
   X-rect.
3. **VAR131 2→3 and 3→4 triggers.** The cutscene blocks (`0x08088833`,
   `0x08087787`) are reached by fall-through, not by a direct menu target.
   Resolve by live VAR131 logging during 4/2 NPC interaction.
4. **VAR130→blob indexing and patch bit semantics** (§9). Resolve by live
   attr dumps at VAR130=4 and VAR130=5.
5. **FLAG278/279 persistence.** Once the VAR416 machine sets VAR416=1/2,
   FLAG278/279 stay 1 (never cleared in scene 4). Whether a later
   `0x08087631` run still reaches VAR130=8 in that state is traced at the
   branch level (§1) but unconfirmed live.
6. **VAR132/VAR133 roles.** VAR132 is written only in 4/7, 4/15, 4/16+
   (values 1–7); VAR133 only in 4/3–4/5 (values 1–4). In a fresh 4/2 visit
   both are 0, so the VAR132<3 branches (7-item/5-item menus) are taken.
   Their story meaning is unpinned.
7. **Sel 12 in 4/2** (`0x08086bb8`, FLAG318 handler) — not part of the award
   chain; its role is unpinned.
8. **The 4/2 sel-2 award-caller and sel-3 learn handler** behave as in 4/1
   (no VAR79 write); do not treat a sel-2 step as a reunion.

## 11. Scripts

| Script | What it does |
|---|---|
| `s42_common.py` | shared helpers (walk, annot, dump, targets, referrers) |
| `s42_a.py` | 4/2 entry/main loop, VAR131=6 site, VAR130=8 referrers, VAR416 machine |
| `s42_b.py` | VAR417/427/131/130/416 write censuses; 4/2 SWITCH cases; referrers |
| `s42_c.py` | 4/2 op 0x06/0x07 sites, op 0x20 raw bytes, op 0x35 sites; attr-blob inventory fn |
| `s42_d.py` | VAR131 handler blocks; `0x08087509` block; referrers into handlers |
| `s42_e.py` | 4/2 PLACE census; setup CALL targets; FLAG169/277/278/279, VAR132/133 censuses |
| `s42_f.py` | FLAG169=1 context; shared routine `0x084abe51`; 4/2 roomdata scan; VAR131=3/4 entry |
| `s42_g.py` | VAR131=3/4 block approaches; referrers; SWITCH-target scan |
| `s42_h.py` | 4/1 RELOAD 2/7; 4/1 VAR130→blob routine; 4/1 VAR130=6/7 handlers |
| `s42_i.py` | 4/1 blob op 0x35/0x07 raw decode; LZ77 decompress + inventory |
| `s42_j.py` | 4/1 case 1 (RELOAD 2); 4/2 NPC placement blocks |
