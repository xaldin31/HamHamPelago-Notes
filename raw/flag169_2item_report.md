# FLAG169 / 4/1 2-item menu — static trace report

**Date:** 2026-11-05. **Scope:** static ROM analysis only (hamtools + Capstone Thumb), no emulator.
**Live state at trace time:** scene 4/1 free roam, VAR130=4, VAR136=3, VAR131=1, FLAG169=0,
slot 4 = `sandy-41-var136-3-2026-11-05.State` (md5 `71525a1c`).

## Answer in one paragraph

FLAG169 is **not reachable from VAR130=4 without a 4/2 detour**. The 2-item menu opens only from
**case 7 or case 8 in 4/1, at VAR130==5 or VAR130==6, by selecting menu item 1 (top, "Hamha")**
— and VAR130=5 is the necessary prerequisite, because VAR130=6 is written *inside* the 2-item menu
handler itself. VAR130=5 is written only by routine `0x08087ba9`, which is called only from the
**4/2 case-5 menu items 1 and 2**, and only on **FLAG408==1** branches. So the chain is:

```
FLAG408=1  (set in 4/7, case handler 0x0809005c, or in 4/15/16+ at 0x08099460)
  -> 4/2, case 5 (sel 5) menu item 1 or 2  =>  VAR131=2 AND VAR130=5
  -> back to 4/1, case 7 or 8, menu item 1  =>  2-item menu, item 1
  =>  Ta-Dah lesson (VAR118=50) + FLAG169=1 + VAR130=7
```

There is **no circularity**: FLAG408 is set independently of FLAG169 (in 4/7), so the chain is linear.

---

## Q1 — The exact trigger for the 2-item menu

### Case 7 dispatch (`0x0808490f`, verified this session)

```
0x0808490f: VAR[18]=16
0x08084913: VAR[133] == 2 -> 0x080849e5   (1-item menu)
0x0808491d: VAR[130] == 5 -> 0x0808498b   (alternate branch)
0x08084927: VAR[130] == 6 -> 0x0808498b   (alternate branch)
0x08084931: VAR[132] < 3  -> 0x08084961   (5-item menu)
0x0808493b: (else) 4-item menu
```

- Normal 5-item SWITCH (`0x08084970`): `[0x08084c8b, 0x08084e38, 0x08084e7b, 0x080850b5, 0x080850dd]`
- Normal 4-item SWITCH (`0x0808494a`): `[0x08084c8b, 0x08084e38, 0x08084e7b, 0x080850b5]`
- **Alternate branch (`0x0808498b`):** VAR132<3 → 5-item menu, else 4-item menu, but with
  **item 1's target changed to `0x08084d67`**:
  - 5-item: `[0x08084d67, 0x08084e38, 0x08084e7b, 0x080850b5, 0x080850dd]`
  - 4-item: `[0x08084d67, 0x08084e38, 0x08084e7b, 0x080850b5]`

### Case 8 dispatch (`0x080849ff`, verified this session)

```
0x080849ff: VAR[18]=19
0x08084a03: VAR[133] == 2 -> 0x08084ad5   (1-item menu)
0x08084a0d: VAR[130] == 5 -> 0x08084a7b   (alternate branch)
0x08084a17: VAR[130] == 6 -> 0x08084a7b   (alternate branch)
0x08084a21: VAR[132] < 3  -> 0x08084a51   (5-item menu)
0x08084a2b: (else) 4-item menu
```

- Normal 5-item SWITCH (`0x08084a60`): `[0x08084d17, 0x08084e38, 0x08084f60, 0x080850b5, 0x08085148]`
- Normal 4-item SWITCH (`0x08084a3a`): `[0x08084d17, 0x08084e38, 0x08084f60, 0x080850b5]`
- **Alternate branch (`0x08084a7b`):** same 4/5-item menu, but with
  **item 1's target changed to `0x08084d8f`**:
  - 5-item: `[0x08084d8f, 0x08084e38, 0x08084f60, 0x080850b5, 0x080850dd]`
  - 4-item: `[0x08084d8f, 0x08084e38, 0x08084f60, 0x080850b5]`

### Is the "alternate menu" the 2-item menu? **No.**

The alternate branch shows the **same 4/5-item word menu** (Hamha, Hif-hif, Tack-Q, Digdig, Lookie —
same menu ids `0x0808646a` / `0x084aab26`), with only item 1's target swapped. The 2-item menu appears
only **after** selecting item 1 in that alternate menu, via a gateway handler:

- **Case-7 gateway `0x08084d67`:** CALL `0x0808524e`, CALL `0x084ad5f5`,
  (VAR130==10 → CALL `0x084ac612`), CALL `0x084ac58d`, JUMP `0x08084d8a` → JUMP `0x08084d99`.
- **Case-8 gateway `0x08084d8f`:** CALL `0x084ad5f5`, CALL `0x084ac612`, falls through to `0x08084d99`.
- **The only referrer of `0x08084d99` in the whole ROM is `0x08084d8a`.**

### The 2-item menu handler (`0x08084d99`, confirmed)

```
0x08084d99: VAR[130] == 6 -> 0x08084db1 (CALL 0x080859f6)
0x08084da3: VAR[130] = 6                  (sets 6 if not already 6)
0x08084da8: CALL 0x080859e7
0x08084dad: op 0x45
0x08084db2: MENU count=2 ids=0x084aab2a
0x08084dbc: SWITCH n=2 [0x08084dd5 (item 1), 0x08084e0b (item 2)]
```

- **Item 1 (`0x08084dd5`):** CALL `0x084aebb4`, CALL `0x084ac58d`, CALL `0x08085a05`,
  CALL `0x0808580a` (Ta-Dah lesson, VAR118=50), CALL `0x084ac58d`, CALL `0x08085a14`,
  CALL `0x08085890` (**FLAG169=1**), CALL `0x084ac58d`, **VAR130=7 (`0x08084dfd`)**,
  CALL `0x08085a2f`, JUMP `0x08084e1a`.
- **Item 2 (`0x08084e0b`):** CALL `0x084aec09`, CALL `0x084ac58d`, CALL `0x08085a4a` (no FLAG169, no VAR130 write).

### Cases 9, 10, 11, 12 — no 2-item menu path (verified this session)

- **Case 9 (`0x08084aef`):** only VAR133==2 → 1-item menu, VAR132<3 → 5-item menu, else 4-item menu.
  **No VAR130==5/6 branch.** Case 9 can never reach the 2-item menu.
- **Case 10 (`0x08084b53`):** VAR133==2 → 1-item; VAR132<3 → 5-item `[0x08084d17, ...]`;
  else 4-item `[0x08084d17, ...]`. No VAR130 branch. Item 1 → `0x08084d17` (same dialogue as case-8 item 1).
- **Case 11 (`0x08084bb7`):** VAR133==2 → 1-item; VAR132<3 → 5-item `[0x08084e1f, ...]`;
  else 4-item `[0x08084e1f, ...]`. No VAR130 branch. (Item 5 → `0x0808518c`, the second VAR136=3 handler.)
- **Case 12 (`0x08084c35`):** 4-item menu directly (no VAR133/VAR130 dispatch). Item 3 → `0x08085071`
  (VAR437=1, places ent 30).

**Exact trigger, restated:** case 7 (sel-7 tile) or case 8 (sel-8 tile), with **VAR130==5 or VAR130==6**
and **VAR133 != 2**, then select **menu item 1 (top, "Hamha")**. VAR132 only chooses 4- vs 5-item
menu; it does not block the gateway (item 1 leads to the gateway in both). The live state
(VAR132<3, VAR133!=2, proven by the 5-item menu opening at VAR130=4) satisfies these conditions.

---

## Q2 — How VAR130 reaches 5 and 6

### VAR130 writer census (whole ROM, op 0x2d — verified this session)

| Address | Value | Context |
|---|---|---|
| `0x0808462f` | 1 | 4/1 entry machine (VAR130==0) |
| `0x0808532d` | 2 | 4/1 phase advance ("Oh yeah!!" TEXT) |
| `0x08084642` | 3 | 4/1 entry machine (VAR130==2 + VAR136>=2) |
| `0x080853c6` | 4 | 4/1 cutscene B completion |
| **`0x08087c37`** | **5** | **routine `0x08087ba9` — sole =5 writer in the ROM** |
| `0x08084da3` | 6 | 2-item menu handler `0x08084d99` (itself) |
| `0x08084dfd` | 7 | 2-item menu item 1 (FLAG169 step) |
| `0x08086832` | 8 | 4/2 Path B completion |
| `0x080854f6` / `0x080855a5` | 9 | 4/1 phase handlers |
| `0x08085700` | 10 | 4/1 phase handler |
| `0x08088486` | 11 | 4/1 phase handler |

### VAR130=6 — the s42 claim is wrong

The s42 report said `0x08084da3=6` comes from "case 8 5-item item 1". **Wrong.** `0x08084da3` is
inside the 2-item menu handler (`0x08084d99`) itself: it sets VAR130=6 if VAR130 is not already 6,
*before* showing the 2-item menu. VAR130=6 is therefore **not a prerequisite** — it is set by the
handler. You cannot reach VAR130=6 without already being in the handler, and you cannot be in the
handler without VAR130==5 (or 6). **VAR130=5 is the necessary prerequisite.**

### VAR130=5 — the only writer and its only callers

`0x08087c37` (VAR130=5) is the last op of the block `0x08087c05–0x08087c3b`:

```
0x08087c05: PLACE ent=8 (0,0)
0x08087c13: op 0x10
0x08087c19: op 0x3e
0x08087c1e: op 0x02
0x08087c21: op 0x10
0x08087c27: op 0x05
0x08087c28: op 0x3c
0x08087c32: CALL 0x084ac612
0x08087c37: VAR[130]=5
0x08087c3b: op 0x1f (END/return)
```

The block is the tail of routine **`0x08087ba9`** (which starts with `FLAG[180]=0` and flows through
to `0x08087c37`). A whole-ROM referrer scan found **exactly four callers** of `0x08087ba9`, all in the
4/2 case-5 menu item-1/item-2 handlers:

| Caller | In handler | Path condition |
|---|---|---|
| `0x08086cfd` | item 1 (`0x08086c97`) | VAR131 was 1 (just set to 2), **FLAG408==1** |
| `0x08086d4e` | item 1 (`0x08086c97`) | VAR131==2 already, **FLAG408==1, FLAG180!=0** |
| `0x08086fc0` | item 2 (`0x08086f55`) | VAR131 was 1 (just set to 2), **FLAG408==1** |
| `0x0808701b` | item 2 (`0x08086f55`) | VAR131==2 already, **FLAG408==1, FLAG180!=0** |

**All four call sites are on FLAG408==1-gated branches.** If FLAG408==0, the item-1/item-2 handlers
run the FLAG408==0 dialogue paths and never call `0x08087ba9`, so VAR130 stays 4. There is no other
entry to the VAR130=5 block (no JUMP to `0x08087c05`/`0x08087c37`, no other CALL to `0x08087ba9`;
the block above it ends with op 0x1f, so no fall-through).

The s42 report's claim that "CALL `0x08087c3c` sets VAR130=5, VAR416=3" is **wrong as stated**:
`0x08087c3c` sets **VAR416=3** only. VAR130=5 is the preceding block's last op, reached only via
CALL `0x08087ba9`. The two writes are adjacent but in separate blocks with separate callers
(Path A calls `0x08087c3c`; the case-5 item handlers call `0x08087ba9`).

### The FLAG408 gate

FLAG408 writers in the whole ROM (op 0x46 — verified this session):

| Address | Value | Context |
|---|---|---|
| `0x080900a6` | 1 | 4/7 case handler `0x0809005c` (see below) |
| `0x08099464` | 1 | 4/15/16+ routine `0x08099460` |

The 4/7 handler at `0x0809005c`:

```
0x08090068: op 0x05
0x08090069: FLAG[712]==0 -> 0x08090068   (poll until FLAG712==1)
0x08090071: FLAG[713]==0 -> 0x08090068   (poll until FLAG713==1)
0x08090079: op 0x3d
0x0809007a: CALL 0x084b0200
0x0809007f: CALL 0x084ac58d
0x08090084: FLAG[408]==1 -> 0x0809012c   (already set: skip)
0x0809008c: CALL 0x084b60fb
0x08090091: TEXT 0x0848ba82
0x08090097: FLAG[408]==1 -> 0x0809012c
0x0809009f: op 0x19
0x080900a2: FLAG[180]=1
0x080900a6: FLAG[408]=1
```

FLAG712/713 are set by the 4/7 NPC-placement routine at `0x08090505` (FLAG712=1 at `0x0809051d`,
FLAG713=1 at `0x08090568`). The 4/7 case dispatch SWITCHes at `0x0808fc98`/`0x0808fcda`/`0x0808fd22`/
`0x0808fd64` include `0x0809005c` as a case target (index 8).

**FLAG408's live value in the current session is unknown statically and must be checked live**
(RAM byte `0x030021A3`, mask `0x01` — see §"Live procedure"). The parent has visited 4/7 four
times, but only via the AUTO transition tiles (sel-1, sel-2); whether the FLAG408-setting case
handler fired is not established.

### VAR132 / VAR133 — stable in 4/1 (verified this session)

- VAR132 writers: only in 4/7 (`0x0808f933`=4) and 4/15/4/16+ (`0x08098c5e`–`0x080993c7`).
  **Never written in 4/1** — retains its entry value. Live state has VAR132<3 (proven by the 5-item menu).
- VAR133 writers: only in 4/4 (`0x0808b721`=1, `0x0808c8b8`=3, `0x0808d21c`=2, `0x0808d4ff`=4).
  **Never written in 4/1, 4/7, 4/3, or 4/2** — retains its entry value. Live state has VAR133!=2
  (proven by the 5-item menu, not the 1-item menu), and it stays 0 through the whole 4/2 detour.

---

## Q3 — The 4/2 entry machine and the route in

### The 4/2 entry machine does NOT write VAR130

Confirmed: the 4/2 entry machine (`0x08086643`) sets VAR417=0, VAR418=0, VAR131 0→1 (`0x0808668a`),
and VAR131 3/5/6 (or FLAG141==1) → 4 (`0x08086693`). **It does not write VAR130.** The task brief's
parenthetical calling `0x08087c37=5` the "4/2 entry machine" is wrong — VAR130=5 is written by the
4/2 **case-5 menu item handlers** (see Q2), not by the entry machine.

### Entering 4/2 — effect on s42 vars

- VAR131: 0→1 on first entry; already 1 in the live state, so it stays 1. (On re-entry, VAR131=2 is
  preserved — the entry machine only resets VAR131 3/5/6→4.)
- VAR417=0, VAR418=0 (reset on entry).
- VAR130: **unchanged** (stays 4 on the way in; stays 5 on the way back).
- FLAG169, FLAG278, FLAG279: unchanged by entry.

### Route in — the natural way (already live-verified, Legs 0–2)

4/1 → 4/7 → 4/3 → 4/2 is the only natural route in (the s42 "4/1→4/2 via sel 1 + Down" is
falsified; case 1 = word menu, RELOAD 2 is dead case 2). The parent already walked it:

- 4/1 sel-5: pin to (3,12), pin off, Tab+Left onto (row 12, col 2) → RELOAD 7.
- 4/7 sel-1: pin to (37,35), pin off, Tab+Down onto row 36 → RELOAD 3.
- 4/3 sel-4 (Tile-B): pin (36,16), pin off, Tab+Right to feet col 38 facing east → RELOAD 2.

---

## The soft-lock, explained (case-8 item 1 at VAR130=4)

Handler `0x08084d17` (case-8 5-item menu item 1 at VAR130 3–4):

```
0x08084d17: CALL 0x084ad5f5
0x08084d1c: CALL 0x084ac612
  (VAR130==10 -> 0x08085a86/0x08085aa1; VAR130==11 -> 0x08085af4/0x08085ae1/0x08085ad7)
  at VAR130=4:
0x08084d???: CALL 0x080859bd
0x08084d??: CALL 0x080859c9
0x08084d62: JUMP 0x0808523a
```

- `0x080859bd`: CALL `0x084b5d36`, **TEXT `0x08484c07`**, END.
- `0x080859c9`: CALL `0x084b5c87`, **TEXT `0x08484c20`**, op 0x19, END.

**This handler is pure dialogue. It writes no VAR and no FLAG.** It does not set VAR130=6 or FLAG169,
and it is not the FLAG169 path. Do not re-try it expecting progress.

The TEXT strings are **non-empty, well-formed dialogue** (raw bytes decode to readable English with
control codes), so the "empty TEXT" the parent saw is not a malformed string:

- TEXT `0x08484c07`: "…hamha… Sorry… He's very, very shy… Oh my gosh… You two are so… nice… Excuse me…"
- TEXT `0x08484c20`: same/overlapping text ("Sorry… He's very, very shy… Oh my gosh… You two are so nice… Excuse me…").

The parked pc `0x080859c3` is 1 byte into the TEXT op at `0x080859c2` (TEXT `0x08484c07`) — i.e. the
script PC sits at the TEXT op while the text is displayed, waiting for input; `0x080859cf` is the
same position inside the second TEXT (`0x08484c20`). The live soft-lock (no advance with X/B/Start)
is **not explained statically** — the strings are valid, so it is most likely an input/timing quirk
or a page-boundary rendering artifact, not a data problem. Either way the handler is a dialogue-only
dead end for the FLAG169 goal and is safely skippable. (For comparison, case-7 item 1 at VAR130 3–4,
handler `0x08084c8b`, is also dialogue-only: CALL `0x0808524e`, CALL `0x084ad5f5`, branches on VAR130
7/9/10/11, else CALL `0x080859ae` + CALL `0x080857c7`, JUMP `0x0808523a`. No VAR/FLAG writes.)

---

## Live procedure — FLAG169=1 from the current state

Current state: 4/1 free roam, VAR130=4, VAR136=3, VAR131=1, FLAG169=0.
Flag RAM addresses (flag base `0x03002170`; flag N at byte `0x03002170 + (N>>3)`, mask `1<<(N&7)`):
FLAG408 = byte `0x030021A3` mask `0x01`; FLAG169 = byte `0x03002185` mask `0x02`;
FLAG180 = byte `0x03002186` mask `0x10`.

### Step 0 — Check FLAG408 live (do this first)

Read byte `0x030021A3` (via a RAM dump / Lua flag read / the RAM log).

- **If FLAG408==1:** skip Step 1, go straight to Step 2.
- **If FLAG408==0:** do Step 1 first.

### Step 1 — Set FLAG408 in 4/7 (only if FLAG408==0)

Go to 4/7 (4/1 sel-5 → 4/7, as in Step 2 below) and trigger the 4/7 case handler at `0x0809005c`
(the FLAG712/713-polling handler that sets FLAG180=1, FLAG408=1 after TEXT `0x0848ba82`).
**Provisional:** the exact 4/7 tile coordinates for this case are not pinned in this trace — the
4/7 dispatch SWITCH (`0x0808f529`, n=11) maps selector values to handlers, and `0x0809005c` is a
target of the sub-dispatch SWITCHes at `0x0808fc98`/`0x0808fcda`/`0x0808fd22`/`0x0808fd64`
(case index 8). **Test:** dump the 4/7 attr map live (as was done for 4/1 with `dump_attr_41e`) and
find the tile whose selector routes to `0x0809005c`, or walk 4/7 tiles and watch for
TEXT `0x0848ba82` / FLAG408 flipping. If FLAG408 is already 1 (Step 0), this step is unnecessary.

### Step 2 — Go to 4/2

- 4/1 sel-5: pin to (3,12), pin off, Tab+Left onto (row 12, col 2) → RELOAD 7 (4/7).
- 4/7 sel-1: pin to (37,35), pin off, Tab+Down onto row 36 → RELOAD 3 (4/3).
- 4/3 sel-4 (Tile-B): pin (36,16), pin off, Tab+Right to feet col 38 facing east → RELOAD 2 (4/2).
- **Expected on 4/2 entry:** VAR131 stays 1, VAR417=0, VAR418=0, VAR130 stays 4.

### Step 3 — In 4/2, case 5 (sel 5) → menu item 1 or 2

- Trigger the sel-5 tile in 4/2. **Provisional:** the exact 4/2 sel-5 tile coordinates are not pinned
  in this trace (the s42 report names sel 5 but not its coordinates; the 4/2 ent+record table is
  unpinned). **Test:** dump the 4/2 attr map live on arrival and find the sel-5 tile, then pin to it
  and press X.
- The case-5 menu opens (4- or 5-item menu; SWITCHes at `0x080868fb` n=4 / `0x08086921` n=5).
  **Select item 1 or item 2 (top two items)** — both handlers (`0x08086c97`, `0x08086f55`) set
  VAR131=2 and, on the FLAG408==1 path, call `0x08087ba9` (VAR130=5).
- During the handler a 2-item yes/no menu (`0x08087b45`, ids `0x084aab2a`) appears; it sets
  VAR105=0 (item 1) or VAR105=1 (item 2). **Either choice is fine** — CALL `0x08087ba9` runs
  afterwards regardless. (Pick item 1 / top unless the dialogue suggests otherwise.)
- **Expected after the menu:** VAR131=2, **VAR130=5**. Verify both before leaving 4/2.
- **If VAR130 stays 4:** FLAG408 was 0. Return to 4/1 and do Step 1 (set FLAG408 in 4/7), then
  repeat Step 2–3. (VAR131=2 is preserved on re-entry, so the second attempt goes straight to the
  VAR131==2/FLAG408==1 path at `0x08086d32`/`0x08086ffa`, which also calls `0x08087ba9` — provided
  FLAG180!=0 on that path; note `0x08087ba9` itself clears FLAG180, so the FLAG180!=0 branch is the
  first-visit-after-FLAG408 path.)

### Step 4 — Return to 4/1

- 4/2 sel-2 (east) → 4/3; 4/3 sel-3 (south, pin to (8,33), Down held) → 4/7; 4/7 sel-2 (east) → 4/1.
  (This is the Leg 6 return route, already live-verified.)
- **Expected on 4/1 entry:** VAR130 stays 5. Verified statically: the 4/1 entry machine
  (`0x08084610`) only writes VAR130 if VAR130==0 (→1) or VAR130==2 with VAR136>=2 (→3); at
  VAR130=5 it falls through untouched. VAR131 stays 2. VAR136 stays 3.

### Step 5 — In 4/1 at VAR130=5, case 7 or case 8 → menu item 1 → 2-item menu item 1

- **Case 7 (preferred — its gateway is the simpler path):** pin to (17,16) on the sel-7 tile
  (row 16, cols 15–19), pin off, press X. (Alternately row 22 cols 15–19, or col 12 rows 18–20.)
- **Or case 8:** pin to (22,16) on the sel-8 tile (row 16, cols 20–24), pin off, press X.
  (Alternately row 22 cols 20–24, or col 27 rows 18–20.)
- The **alternate 5-item word menu** opens (Hamha, Hif-hif, Tack-Q, Digdig, Lookie — same list as
  at VAR130=4; the only change is invisible: item 1 now targets the gateway). **Select item 1
  (top, "Hamha").**
- The **2-item menu** opens (ids `0x084aab2a`). **Select item 1 (top).**
- **Expected:** Ta-Dah lesson learned (VAR118=50), **FLAG169=1** (byte `0x03002185`, mask `0x02`),
  **VAR130=7**. Verify all three before saving.

### Step 6 — Save

Save to slot 4 + named backup (`sandy-41-flag169-2026-11-05.State`), md5-verify. Then continue the
4/2 chain per the s42 report (VAR131 2→3→4, sel 4 → 8-item menu item 7 → VAR131=5→6, VAR417=3,
Path B → VAR416=4 + VAR130=8 → 4/1 → award).

---

## Corrections to prior reports

1. **s42: "CALL `0x08087c3c` sets VAR130=5, VAR416=3" — wrong.** `0x08087c3c` sets VAR416=3 only.
   VAR130=5 is the preceding block's last op (`0x08087c37`), reached only via CALL `0x08087ba9`
   (four call sites, all FLAG408==1-gated, in the 4/2 case-5 item-1/item-2 handlers).
2. **s42: "`0x08084da3=6` comes from case 8 5-item item 1" — wrong.** `0x08084da3` is inside the
   2-item menu handler (`0x08084d99`) itself. VAR130=6 is set by the handler, not by any menu item,
   and is not a prerequisite. VAR130=5 is the prerequisite.
3. **Task brief: "`0x08087c37=5` is the 4/2 entry machine" — wrong.** The 4/2 entry machine
   (`0x08086643`) does not write VAR130 at all. VAR130=5 is written by the 4/2 case-5 menu item
   handlers, gated on FLAG408==1.
4. **"Alternate menu" ≠ 2-item menu.** The VAR130==5/6 alternate branch shows the same 4/5-item word
   menu with item 1's target swapped to a gateway handler; the 2-item menu appears only after
   selecting item 1 in that alternate menu.

## Provisional / unproven (needs a live test)

- **FLAG408's live value** — must be read live (byte `0x030021A3`, mask `0x01`). If 1, the 4/7 step
  is unnecessary.
- **4/7 tile coordinates for the FLAG408 handler (`0x0809005c`)** — needs a live 4/7 attr dump or
  tile-walking test. Only needed if FLAG408==0.
- **4/2 sel-5 tile coordinates** — needs a live 4/2 attr dump on arrival (the 4/2 ent+record table
  is unpinned; dump it on the next 4/2 visit as previously planned).
- **Soft-lock mechanism** — the TEXT strings are valid, so the live soft-lock (pc `0x080859c3`/
  `0x080859cf`, no advance with X/B/Start) is not explained statically. The handler is dialogue-only
  and safely skippable; do not re-try case-8 item 1 at VAR130=4 expecting progress.
- **2-item menu item labels** — the menu ids are `0x084aab2a`; item 1 is the FLAG169 path
  (`0x08084dd5`), item 2 is not (`0x08084e0b`). Select the top item; verify FLAG169/VAR130 in the
  RAM log afterwards.

## Do not retry

- Case-8 item 1 (Hamha) at VAR130=4 — dialogue-only, soft-locks live, no VAR/FLAG writes.
- Case-7 item 1 at VAR130=4 — dialogue-only, no VAR/FLAG writes.
- Expecting VAR130=6 as a prerequisite — it is set by the 2-item menu handler itself.
- Entering 4/2 expecting the entry machine to set VAR130=5 — it does not; only the case-5 menu
  items (with FLAG408==1) do.
