# Might-T Deep Dive — Why the Staging Trigger Is Absent, and a ROM-Fix Design

**Date:** 2026-11-11 · **Status:** static-only trace; design only, NOT applied
**Method:** hamtools `g11_lib.linear` decoding + whole-ROM raw-byte scans on the base ROM
`~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`. No emulator, no ROM writes,
no repo edits, no data-file edits. Probes `dd_a.py`–`dd_i.py` in `~/workspace/hamtaro/`.
**Builds on (read first):** `mightt_wedding_chain_trace_2026-11-11.md`,
`mightt_617_staging_trace_2026-11-11.md`, `mightt_injection_design_2026-11-11.md`.
**Live state:** Might-T is LEARNED live (FLAG109=1, learned_count=86/86) via the Lua injection;
this report explains why the injection was necessary and designs its ROM replacement.

## §0 Verdicts (up front)

1. **WHY ABSENT — missing wiring, not a state gate (traced, high confidence).**
   6/18's entry installer (`0x080c4203`) contains **no PLACE row for ent 25 (Bog) or ent 26
   (monkey)**, and its RECORDS op (`0x080c43ac`) has `recl_src = 0x00000000`, so 6/18
   installs **no interaction records at all**. The staging handlers (SEL-6 `0x080c4708`,
   SEL-7 `0x080c4980`) exist and are routed in 6/18's SWITCH, and the ent 25/26 SEL-6/SEL-7
   records exist in the 6/17 reclist (`0x080c40d0`) — but nothing in the ROM, in any branch,
   under any flag/var condition, places the NPCs in 6/18 or installs those records there.
   The wedding (var198=1) does not place them; no flag/var in the ROM gates an ent 25/26
   PLACE in 6/18. There is no trigger to find: the wiring was never added (or was cut).
2. **CUT / ORPHANED CONTENT, not a sel-9-class logic bug (labelled inference, medium
   confidence).** The handlers, the 15-page staging cutscene, the reclist records in TWO
   rooms (6/16, 6/17), and the SWITCH routing are finished, polished content; only the
   placement + record-install wiring is missing — and it is missing the same way in FIVE
   rooms (6/15–6/19 all carry ent 25/26 records, none places them). That pattern reads as
   a late cut of the Bog/monkey NPCs from the Wild Woods rooms (or an authoring omission
   when the NPC set was reworked), with the data tables left behind. It cannot be
   distinguished statically from "never added"; either way the shipped ROM cannot stage
   Might-T by play. The sel-9 deadlock, by contrast, is a logic error in existing code;
   here code/data is *absent*, not wrong.
3. **The intended room was 6/18, uniquely (traced).** 6/16 and 6/17 install the reclist
   but their SEL-7 handlers are generic ent-31 word menus — placing the NPCs there would
   NOT stage Might-T. 6/18 is the only room whose SWITCH routes SEL-6/SEL-7 to the staging
   handlers. Any fix centres on 6/18.
4. **ROM FIX (design only, §2):** 2 in-place byte patches (9 bytes total) + 172 bytes in
   verified-free 0xFF space at `0x086CC538`: a 32-entry reclist (the four 6/17 records +
   terminator + NULL padding) and a 44-byte entry trampoline (var198-gated PLACE ent 25/26,
   then CALL the original installer). No existing code is moved; the handlers, the 6/11
   fragment, the entry lesson, the award tail, and the FLAG400 gate are all untouched.
5. **FLAG400 is the one open risk (traced fact + unresolved sub-question).** The var198=7
   block (`0x080c4420`, iff FLAG400==1) is real and was live-confirmed: FLAG400 MUST be 0
   at 6/18 entry or the lesson cannot fire. FLAG400 has exactly 3 set sites, never cleared
   by script; one is the post-Spat epilogue (`0x080ca9f8`, var209=4). The other two
   (Sunny Peak code, `0x0804d98a` / `0x080530c9`) resist static identification — see §1.7.
   The fix preserves the gate; the live test must verify FLAG400==0 in a fresh vanilla run
   at Might-T time.

---

## §1 Why the trigger is absent

### §1.1 The comparator: 6/19 places its lesson NPC and installs its reclist (Hampact works)

Hampact (word lesson via 6/19 SEL-12, ent 16) was learned live 2026-11-11 with no
injection. Its wiring is the mirror image of what 6/18 lacks:

- **6/19 entry `0x080c5c30`** CALLs `0x080c659a` / `0x080c65e5`; the second flows into the
  installer (`0x080c661b` → tilemaps/OP35s → PLACEs at `0x080c6780`+).
- **PLACE ent 16 @`0x080c6818`** at (9,16), animPtr `0x0868c4fe` — the exact tile of the
  live Hampact lesson — reached via a var201 SWITCH (`0x080c67fd`, targets
  [`0x080c6818`, `0x080c6818`, `0x080c6854`, `0x080c6854`, `0x080c6867`]): var201 0/1 →
  (9,16); var201 2/3 → (19,16) @`0x080c6854`; var201 ≥ 6 → skip. So the lesson NPC is
  placed on the entry path, position-gated on its stage var — the pattern 6/18 should
  have mirrored.
- **RECORDS @`0x080c68b9`, recl_src = `0x080c6c00`** — 17 records incl. ent 16 SEL 12
  (three records: beh-2 + two beh-0), ent 25 SEL 8, ent 26 SEL 9, ents 28–31, terminator.
- **SEL-12 handler `0x080c5e8d`**: `SETVAR var18=16`, CALL `0x084a9eee`,
  `BR var109>=4 → 0x080c5f2e`, MENU. The lesson fires through the installed record.
- 6/19's installer tail even observes the Might-T staging state: `BR var19==3 →
  0x080c6907` @`0x080c68f3` — var19=3 is consumed/observed on 6/19 entry.

**Lesson of the comparison:** in this engine a word-lesson NPC needs exactly two things
on the room's entry path — a PLACE row and a reclist containing its record. 6/19 has
both for ent 16. 6/18 has neither for ents 25/26.

### §1.2 6/18's entry, byte-level: the installer has gated PLACE slots — but not for 25/26

6/18 entry `0x080c413c`: `CALL 0x080c4420` → `CALL 0x080c4203` (installer) →
`BR var198==4 → 0x080c4f90` (lesson) → main loop `0x080c4150`, SWITCH n=11
@`0x080c417f` (targets include SEL-6 `0x080c4708` @ index 5, SEL-7 `0x080c4980` @ index 6).

Installer `0x080c4203`, full decode (dd_b/dd_e/dd_g/dd_h):

| Address | Op | Notes |
|---|---|---|
| `0x080c42fd` | `BRFLAG flag234 → 0x080c430a`, else `JMP 0x080c4339` | flag-gated branch |
| `0x080c430a` | `BRFLAG flag233 → …`, PLACE ent 8 hide @`0x080c4318`, `BRFLAG flag16 → …` | hide is flag-gated |
| `0x080c4339` | NATIVE `0x08020769`, `BR var182==19 → 0x080c4364` | |
| `0x080c4351` | PLACE ent 19 (30,17), ptr `0x0868c43e` | |
| `0x080c4364` | PLACE ent 19 (21,15), ptr `0x0868c43e` | var182==19 variant |
| `0x080c4372` | `BR var198==0 → 0x080c4399`; `BR var198==7 → 0x080c4399` | **var198-gated PLACE** |
| `0x080c4386` | PLACE ent 21 (4,13), ptr `0x086c189c` | skipped when var198 ∈ {0,7} |
| `0x080c4399` | PLACE ent 21 (4,13), ptr `0x086c1894` | var198 ∈ {0,7} variant |
| `0x080c43a7` | CALL `0x080c587d` | shared helper |
| `0x080c43ac` | **RECORDS, recl_src = `0x00000000` (NULL)** | **no interaction records** |
| `0x080c43be` | `BR var19==1 → 0x080c43cb`; op `0x49` | var19 observed in installer tail |
| `0x080c43cb` | FLAG234 / var40==14 / var40==19 branches → CALLs | |
| `0x080c440a` | NATIVE `0x08049835`, `SETVAR var40=18` | |
| `0x080c441f` | **RET** (op `0x01`) | installer is a CALLable routine |

Complete PLACE census of the entry path (byte-level scan, not path-dependent): **exactly
5 PLACEs — ents 8, 19, 19, 21, 21. No ent 25. No ent 26.** The installer is built from
flag/var-gated PLACE branches — the exact syntactic slots a gated ent 25/26 PLACE would
have occupied (compare the var198-gated ent-21 pair at `0x080c4372`). The rows are
simply not there.

RECORDS raw bytes @`0x080c43ac`:
`20 0a 0d 00 00 01 40 01 20 01 d0 e2 01 02 00 00 00 00` — recl_src field at +0x0e
(file offset `0x080c43ba`) is `00 00 00 00`. Per the RoomInitializer decompilation
(`0x0800618c`, ghidra_pass2): NULL reclist → the 32 record slots at `0x030021e0` are
zeroed (see the live-observation caveat in §3.1). 6/18 installs no records; its SWITCH
SEL-6/SEL-7 entries can only be reached via records or tiles, and neither exists (§1.5).

The installer is referenced exactly twice ROM-wide (u32 scan for `0x080c4203`):
the entry CALL @`0x080c4142` and a **JMP @`0x080c41fa`** from the main-loop var96
sub-dispatch (`0x080c41b2` → handlers → `0x080c41ee`: `BRFLAG flag3 → 0x080c41ff`,
op `0x0a`, `JMP 0x080c4203`). So the installer also re-runs mid-room on a re-init path.
Any fix must survive that path re-running the installer (see §2.4).

### §1.3 ROM-wide reference census: the records and handlers are referenced exactly once each

| Value | Meaning | ROM-wide u32 hits |
|---|---|---|
| `0x080c4060` | 6/17 rec: ent 25 beh-2 (SEL 6) | 1 — @`0x080c40e8` (inside 6/17's own pointer list) |
| `0x080c4070` | 6/17 rec: ent 25 beh-0 (SEL 6) | 1 — @`0x080c40ec` (same list) |
| `0x080c4080` | 6/17 rec: ent 26 beh-2 (SEL 7) | 1 — @`0x080c40f0` (same list) |
| `0x080c4090` | 6/17 rec: ent 26 beh-0 (SEL 7) | 1 — @`0x080c40f4` (same list) |
| `0x080c40c0` | terminator record (ent 255) | 1 — @`0x080c4100` (same list) |
| `0x080c40d0` | 6/17 reclist | 1 — @`0x080c3e08` (recl_src field of 6/17's own RECORDS op) |
| `0x080c4980` | SEL-7 staging handler | 1 — @`0x080c4199` (6/18 SWITCH target[6]) |
| `0x080c4708` | SEL-6 handler | 1 — @`0x080c4195` (6/18 SWITCH target[5]) |
| `0x080c413c` | 6/18 entry | 1 — @`0x084671c0` (scene-6 descriptor table, room 18) |

No other reclist, RECORDS op, CALL, or JMP anywhere in the ROM references the four
staging records, the 6/17 reclist, or either staging handler. The records are reachable
only through 6/17's reclist, and the handlers only through 6/18's SWITCH.

### §1.4 Scene-6 PLACE census: Bog and the monkey ARE placed — just never in 6/15–6/19

Structured PLACE scan (op `0x0f`, 14 bytes, sanity-filtered) over all scene-6 code
(`0x080b1dac`..`0x080c7000`); unfiltered 3-byte scan (`0f 19 01` / `0f 1a 01`) over
`0x080c4100`..`0x080c7000` as a cross-check (0 hits):

| Room | ent 25 (Bog) PLACE | ent 26 (monkey) PLACE | Reclist ent 25/26 SEL | RECORDS |
|---|---|---|---|---|
| 6/0 | hide (0,0) @`0x080b20d3` | hide (0,0) @`0x080b20e1` | — | — |
| 6/3 | hide @`0x080b3a4b` | hide @`0x080b3796` | — | — |
| 6/6 | (28,18) @`0x080b4b99`; hide @`0x080b5af7`; (24,14) @`0x080b5b16` | — | — | — |
| 6/7 | **(12,8) @`0x080b6db9`**, ptr `0x086bfd44`; (12,0) @`0x080b78ac`; (13,0) @`0x080b7ae4` | **(16,4) @`0x080b6dc7`**, ptr `0x086bfd37`; (0,1) @`0x080b7af2` | — | **NULL** @`0x080b6e17` |
| 6/9 | (18,14) @`0x080bb4c5`; (36,19) @`0x080bc7de` | (5,10) @`0x080bb508`; (11,16) @`0x080bb6c2`; (16,18) @`0x080bb78c`; (7,25) @`0x080bb916` | no ent-26 record (recl `0x080e2fa0`: ents 30/32 only) | `0x080e2fa0` |
| 6/14 | **(24,27) @`0x080c02cd`**, ptr `0x086b1f5b`, FLAG413-gated; (11,11) @`0x080c0f59` | **(32,20) @`0x080c02e3`**, ptr `0x086b200c`, FLAG436-gated; same bytes @`0x080c07aa` (Heyhoo cutscene) | SEL 10 / SEL 11 (recl `0x080e3124`) | `0x080e3124` |
| 6/15 | **none** | **none** | SEL 9 / SEL 10 (recl `0x080c2300`) | `0x080c2300` |
| 6/16 | **none** | **none** | **SEL 6 / SEL 7** (recl `0x080c2be0`) | `0x080c2be0` |
| 6/17 | **none** | **none** | **SEL 6 / SEL 7** (recl `0x080c40d0`) | `0x080c40d0` |
| 6/18 | **none** | **none** | — (NULL) | **NULL** @`0x080c43ac` |
| 6/19 | **none** | **none** | SEL 8 / SEL 9 (recl `0x080c6c00`) | `0x080c6c00` |

Counts: ent 25 = 13 structured hits, ent 26 = 14 structured hits in scene-6 code
(one ent-25 hit, @`0x080b5b16`, has z=`0xffe0` and may be a false positive or an
odd-z placement; it does not affect any verdict). **Zero ent 25/26 PLACEs in
6/15, 6/16, 6/17, 6/18, or 6/19** — confirmed both by the filtered census and by the
unfiltered 3-byte scan.

Three findings sharpen the verdict:

- **6/7 DOES place both NPCs on its free-roam entry path** — installer
  `0x080b6bcd` → `0x080b6d50` → `BR var175==2/6/7 → 0x080b6db9` → five consecutive
  PLACEs (ents 25–29). But **6/7's RECORDS is ALSO NULL** (`0x080b6e17`), so in 6/7 the
  NPCs are placed for cutscene/minigame use, not for NPC-menu interaction. "PLACE
  without RECORDS" is itself precedented — 6/18 is missing *both* halves.
- **6/9 places ent 26 four times** (cutscene visuals) with **no interaction record** for
  it. Same pattern: placed-but-untalkable.
- **6/14 is the only room that places them with a live reclist** — and even there the
  gates are broken: **FLAG413 (ent-25 gate) has NO setter anywhere in the ROM**, so ent 25
  can never be placed in 6/14 in any playthrough; FLAG436 (ent-26 gate) is set only by
  the one-shot Heyhoo cutscene (`0x080c07bb`) and cleared at the Forked Branch grant
  (`0x080c10cd`), and cannot re-fire once FLAG412==1. The Wild Woods Bog/monkey wiring is
  broken in more than one place — the sloppiness is systemic, not a single dropped row.

### §1.5 No tile, no record, no other caller: SEL-6/SEL-7 are unreachable in 6/18 by every route

- **No SEL-6/SEL-7 tile in 6/18.** Live map (wedding-chain trace §7.4): FRONT SEL-2 row 46;
  FEET SEL-1 cols 21–32 rows 7–9; FEET SEL-2 cols 38–42 rows 10–31. The pre-injection
  (32,21)+X menu (pc `0x080c44d3`) is a tile interaction dispatching via the JMP at
  `0x080c41ad` → `0x080c44cd` (a near-twin of the SEL-9 menu), not SEL-6/SEL-7.
- **No record.** 6/18's RECORDS is NULL (§1.2); the 6/17 reclist is never installed in
  6/18 (6/17 has no RELOAD 18 exit; 6/18 is entered only from 6/14 and 6/19, whose
  reclists give ent 26 SEL 11 and SEL 9 respectively — and 6/18's entry zeroes the slots
  anyway per the initializer decompilation).
- **No other caller.** The staging handlers are referenced exactly once each (§1.3), both
  from 6/18's SWITCH. The SEL-10 minigame (`0x080c5276`) cannot place the NPCs either:
  the unfiltered PLACE-pattern scan over all of 6/18's code found zero ent 25/26 PLACE
  ops, so no 6/18 routine — minigame included — contains one. (Residual unknown, low
  probability: the SEL-10 NATIVE `0x08049649` is undecoded; no NATIVE anywhere in the ROM
  has ever been shown to place NPCs, and PLACE is the placement mechanism at 180+ sites.
  A live probe — play the SEL-10 minigame and watch for NPCs appearing — would close it;
  it is moot for learnability, since the injection already proved the chain end-to-end.)
- **6/16/6/17 would not stage even with PLACEs.** Their SEL-7 handlers are generic
  ent-31 word menus (`0x080c2d98` in 6/17, `0x080c2504` in 6/16; both `SETVAR var18=31`
  + 4-item menu), not the staging handler. So the "intended room" question has one
  answer: 6/18. If the designers meant staging in 6/17, they would also have had to
  change its SEL-7 handler — they did not.

### §1.6 The handlers are finished content — the wiring is what is missing

- SEL-6 handler `0x080c4708`: `BR var198==6 → 0x080c4738` (done-branch), else 4-item menu;
  item 1 (Hamha) runs dialogue + `SETVAR var198=2 @0x080c47a5`.
- SEL-7 handler `0x080c4980`: `BR var198==6 → 0x080c49ba`; `BR var198==7 → 0x080c49e0`;
  else 4-item menu; item 3 (Tack-Q) runs the ~15-page staging cutscene
  (`0x080c4a85`→`0x080c4c2a`) ending `SETVAR var19=3 @0x080c4c73` +
  `SETVAR var198=3 @0x080c4c7a`, with a `BR var19==3 → 0x080c4ab6` skip-ahead for
  re-runs. Items 1/2/4 play the "not ready" TEXT.
- The var198 state machine is complete and consistent (0 →1 wedding →2 SEL-6 →3 SEL-7
  →4 6/11 fragment →5 lesson →6 award; 7 = FLAG400-blocked branch), the 6/11 fragment
  and the 6/18 entry lesson (`BR var198==4 → 0x080c4f90`, fragment `0x080c5655` gating
  on FLAG109) are complete, and the award tail sets var198=6 + FLAG696=1 + auto-RELOAD 19.
  The handlers even guard against post-completion regression (var198==6 diverts both
  SEL-6 and SEL-7 to done-branches, so the cutscene cannot re-run after the award and
  regress var198 to 3).
- **What is missing is only the trigger**: two PLACE rows and a non-NULL recl_src in
  6/18's entry. Everything downstream of the trigger is finished; everything upstream
  (the wedding, var198=1) is finished. The break is exactly at the trigger.

### §1.7 FLAG400 — the gate the fix must preserve, and its two unidentified set sites

FLAG400 (byte `0x030021a2` bit 0) gates the 6/18 entry: CALL `0x080c4420` runs
`BRFLAG flag400 sense=0 → 0x080c443a` @`0x080c442e`, skipping `SETVAR var198=7 @0x080c4436`
iff FLAG400 is clear — i.e. **var198=7 iff FLAG400==1** (wedding-chain trace §3.1,
inversion corrected there). var198=7 blocks the var198==4 lesson and diverts SEL-7
(`0x080c49e0`); SEL-6 item 1 still sets var198=2, so staging can recover from 7 but the
lesson stays blocked while FLAG400==1. Live-confirmed 2026-11-11: FLAG400 was 1 in this
lineage and had to be cleared pre-entry.

- SETFLAG 400=1: **exactly 3 sites** (`46 90 01 01` scan): `0x0804d98a`, `0x080530c9`,
  `0x080ca9f8`. SETFLAG 400=0: **0 sites** — FLAG400 is never cleared by script.
- BRFLAG flag400: 28 sense=1 sites, 16 sense=0 sites (incl. the 6/18 entry check).
- Site 3, `0x080ca9f8` (traced): clean decode from `0x080ca9f0` —
  `SETVAR var209=4`, `SETVAR var207=5`, `FLAG400=1`, JMP `0x080c9a88`. This is the
  **post-Spat epilogue** (var209=4, one past defeat_spat's var209=3). FLAG400 is, at
  least here, a post-game flag.
- Site 1, `0x0804d98a` (Sunny Peak scene-2 code; enclosing routine **unidentified**):
  raw bytes `46 43 00 01 46 44 00 01 46 45 00 01 46 46 00 01 46 90 01 01 0e 0a 1e 4f da
  04 08 1e c9 da 04 08` — a batch setting area flags 67, 68, 69, 70 **and** FLAG400,
  then `LOAD scene 10` (the world map, per ex29) + CALLs. Batch-unlocking every area
  and returning to the world map reads as post-game/ending behaviour, like site 3 —
  but the routine could not be decoded (the script walker does not cover this region;
  no CALL/JMP targets into its neighbourhood; no RET in the preceding 400 bytes), so
  **this reading is labelled inference, not traced fact**.
- Site 2, `0x080530c9` (same situation): raw bytes show `SETFLAG flag126=1` immediately
  before `FLAG400=1`, then op `0x2e` + `JMP 0x0805290a`. FLAG126's meaning is unpinned
  and the enclosing routine is likewise unidentified.
- **Consequence:** whether a *vanilla* player can reach Might-T with FLAG400==1 is
  **not settled statically**. If sites 1–2 fire only post-game, a normal player doing
  Might-T pre-Spat has FLAG400==0 and the placement fix alone suffices. This lineage's
  FLAG400==1 is of unknown origin (post-Spat code never ran here — 7/2 live entry is
  blocked — so it came from site 1, site 2, an AP item, or an earlier injection; not
  established). **Live probe that would settle it:** a fresh vanilla playthrough (or a
  fresh save driven to the relevant Sunny Peak events) watching FLAG400 — see §2.5.
  The fix in §2 deliberately does **not** touch FLAG400.

### §1.8 Verdict restated, with confidence labels

- **Traced (high confidence):** the Might-T staging trigger is absent because 6/18's
  installer has no ent 25/26 PLACE rows and installs no reclist; no code anywhere in
  the ROM gates such a PLACE on any state, so this is **not** a missed story gate. The
  wedding chain, the handlers, the 6/11 fragment, and the entry lesson are all complete;
  the break is exactly the trigger wiring in 6/18.
- **Labelled inference (medium confidence):** **cut / orphaned content.** Finished
  handlers + finished cutscene + reclist records authored in two rooms + SWITCH routing,
  with the placement wiring missing identically in five rooms and the 6/14 gates broken
  in a second, independent way (FLAG413 has no setter at all) — this is the signature of
  NPCs cut from the Wild Woods rooms late in development (or an authoring omission when
  the NPC set was reworked), with the data tables left behind. It is *not* the sel-9
  class of bug (existing code with a logic error); it is absent code/data. "Cut" vs
  "never added" cannot be distinguished statically.
- **Not settled statically:** which routine contains FLAG400 sites 1–2, and whether a
  vanilla pre-Spat playthrough can set FLAG400 (see §1.7 + the probe in §2.5).

---

## §2 ROM-fix alternative design (design only — DO NOT apply without the user's decision)

### §2.1 Design principle

Mirror 6/19 (the working comparator) with the smallest possible intervention: give 6/18
a PLACE row for each staging NPC on its entry path and a reclist containing exactly
their four records. No existing code is moved, no handler is retargeted, no flag/var
semantics change. Total: **2 in-place patches (9 bytes) + 172 bytes in verified-free
0xFF space**. The pattern follows the repo's existing patch style (Rom.py:
expect-bytes-then-write, with the starter-branch and walk-speed precedents).

### §2.2 Verified encodings used (all byte-verified this trace)

- CALL (op `0x1e`) = `1e <target u32 LE>` (5 bytes). Entry CALL @`0x080c4141` is
  `1e 03 42 0c 08` (CALL `0x080c4203`).
- RET (op `0x01`) = `01` (1 byte). Installer ends `RET @0x080c441f`.
- BR var==val (op `0x30`) = `30 00 <var u16 LE> <val u8> 00 <target u32 LE>` (10 bytes).
  Verified against `BR var198==4 @0x080c4146` (`30 00 c6 00 04 00 90 4f 0c 08`) and
  `BR var198==0 @0x080c4372`. Op `0x31` is the `>=` variant (verified:
  `BR var109>=4 @0x080c5e96` = `31 00 6d 00 04 00 2e 5f 0c 08`) — do NOT confuse them.
- PLACE (op `0x0f`) = `0f <ent u8> <dir u8> <mode u8> <x u16 LE> <z u16 LE> <y u16 LE>
  <animPtr u32 LE>` (14 bytes). Verified templates from 6/14 (see §2.3).
- RECORDS (op `0x20`) = 18 bytes; recl_src is a u32 at +0x0e. 6/18's is at file offset
  `0x080c43ba` (currently `00 00 00 00`).
- Free space: `0x086CC538`..`0x08800000` is one continuous 0xFF run of **1,260,232 bytes**
  (Rom.py's "candidate free space starts at 0x086CC538" confirmed). AP metadata lives at
  `0x087E0000`, far away; the starter/walk patches are elsewhere. The fix uses
  `0x086CC538`..`0x086CC5E3` (172 bytes).

### §2.3 The patches (exact bytes)

**Free-space block 1 — new reclist @`0x086CC538` (128 bytes, 32 × u32 LE).**
The four 6/17 staging records + terminator, then NULL padding so every slot the
initializer copies is defined (see §2.4 for why the padding matters):

| Slots | Value | Meaning |
|---|---|---|
| 0 | `0x080c4080` | ent 26 beh-2 (SEL 7) — collision |
| 1 | `0x080c4090` | ent 26 beh-0 (SEL 7) — action |
| 2 | `0x080c4060` | ent 25 beh-2 (SEL 6) — collision |
| 3 | `0x080c4070` | ent 25 beh-0 (SEL 6) — action |
| 4 | `0x080c40c0` | terminator record (ent 255) — the NPC scan stops here |
| 5–31 | `0x00000000` × 27 | NULL padding (scanner stops at the first NULL anyway) |

Order note: ent 26's records come first so that where the two NPCs' rects overlap the
monkey (SEL 7) wins — the same order the Lua injection used, and the same order the
injection proved live (SEL 7 at feet (32,21), SEL 6 at feet (30,21)). The record
structs themselves are **shared, not copied** — they are read-only data already in the
ROM; no other room's behaviour changes.

**Free-space block 2 — entry trampoline @`0x086CC5B8` (44 bytes).**

| Offset (ROM addr) | Bytes | Meaning |
|---|---|---|
| `0x086CC5B8` | `30 00 c6 00 00 00 de c5 6c 08` | `BR var198==0 → 0x086CC5DE` (skip PLACEs pre-wedding) |
| `0x086CC5C2` | `0f 19 01 72 f0 00 00 00 a0 00 5b 1f 6b 08` | PLACE ent 25 (Bog) @ (30,20), animPtr `0x086b1f5b` |
| `0x086CC5D0` | `0f 1a 01 72 00 01 00 00 a0 00 0c 20 6b 08` | PLACE ent 26 (monkey) @ (32,20), animPtr `0x086b200c` |
| `0x086CC5DE` | `1e 03 42 0c 08` | CALL `0x080c4203` (original installer) |
| `0x086CC5E3` | `01` | RET (returns to entry @`0x080c4146`) |

The PLACE bytes are the 6/14 templates with coordinates changed (ent 25: x 192→240,
y 216→160; ent 26 is already (32,20) in 6/14, copied verbatim). The animPtrs are the
6/14 pair, **validated live**: the injection rendered Bog and the monkey correctly in
6/18 with exactly these pointers (screenshot `shot_awardtail.png`). (6/7 uses different
animPtrs, `0x086bfd44`/`0x086bfd37`, for the same entity ids — those are the minigame
variants; do NOT use them here.)

**Patch A — retarget the entry CALL (4 bytes).**
File offset `0x4142`..`0x4145` (ROM `0x080c4142`): `03 42 0c 08` → `b8 c5 6c 08`
(CALL target `0x080c4203` → `0x086CC5B8`). The CALL opcode byte at `0x080c4141`
(`1e`) is unchanged.

**Patch B — point 6/18's RECORDS at the new reclist (4 bytes).**
File offset `0x43ba`..`0x43bd` (ROM `0x080c43ba`, the recl_src field of the RECORDS op
@`0x080c43ac`): `00 00 00 00` → `38 c5 6c 08` (recl_src `0x086CC538`). No other RECORDS
field changes (collision ptr `0x0201e2d0`, entity indices, options all stay identical).

### §2.4 What each change does, what it preserves, and what could regress

**What it does.** On every 6/18 entry with var198 ≥ 1 (i.e. post-wedding): Bog and the
monkey are placed at (30,20)/(32,20), then the original installer runs as before, and
its RECORDS op now installs the 4-record reclist. The NPC scan then dispatches SEL 6
(feet (30,21)) and SEL 7 (feet (32,21)) to the existing staging handlers. Pre-wedding
(var198==0) the NPCs are absent, matching the guides' story order. The rest of the
chain is untouched and runs exactly as the injection proved it: SEL-6 item 1 →
var198=2; SEL-7 item 3 → var19=3 + var198=3; 6/7 detour → var425≥1; 6/11 fragment →
var198=4 + FLAG197; 6/18 entry (var198==4, FLAG400==0) → lesson → FLAG109=1;
award tail → var198=6 + FLAG696=1 + auto-RELOAD 19.

**What it preserves.**
- **FLAG400 gate: untouched.** The entry CALL `0x080c4420` still sets var198=7 iff
  FLAG400==1, and the lesson still requires var198==4. The fix does not clear, set, or
  rewire FLAG400 (see the open risk in §1.7).
- **var198/var425/var19 semantics: untouched.** No var writer is added or changed. The
  trampoline's `BR var198==0` is a pure read. The gate uses var198==0 (the only value
  that means "pre-wedding": there is no var198=0 writer in the ROM, so var198==0 ⟺
  the wedding has not run). Placement stays on for var198 ∈ {1,2,3} (staging in
  progress — a player who leaves 6/18 mid-chain and returns must still find the NPCs),
  and for var198 ∈ {6,7} the handlers' own done-diverts apply (SEL-6 diverts on 6,
  SEL-7 on 6 and 7), so no post-completion regression.
- **6/11 fragment, entry lesson, award tail: untouched.** No bytes in `0x080bcf33`,
  `0x080c4f90`/`0x080c5655`, or the award tail are modified.
- **The original installer: untouched except Patch B.** It still runs on every entry,
  still ends with RET, still places ents 19/21/8 exactly as before.
- **All other rooms: untouched.** No other room's entry, installer, reclist, or SWITCH
  is modified. 6/17's reclist records are shared read-only.

**What could regress (and why each risk is bounded).**
- **The re-init JMP path (`0x080c41fa` → `0x080c4203`).** It jumps directly at the
  installer, bypassing the trampoline — so a mid-room re-init re-runs the installer
  (re-installing the reclist via Patch B) but not the PLACEs. Harmless: the entities
  persist in the array until room exit; re-running PLACEs is unnecessary, and PLACE is
  idempotent anyway. The one case to watch in the live test: if the re-init path ever
  fires *before* the trampoline has run on that visit (it cannot — every visit enters
  through `0x080c413c`, which CALLs the trampoline first).
- **Record-slot copy semantics.** The initializer copies 32 pointer slots (ghidra_pass2).
  A 5-pointer list would leave slots 5–31 holding whatever follows the list in ROM; the
  32-entry list with NULL padding makes every slot defined. The NPC scan stops at the
  terminator (slot 4, ent 255 > count 32) and would stop at the first NULL in any case.
  Residual risk: if some *other* scan read past the terminator (none is documented —
  the stated stop conditions are NULL pointer or ent > scene count), NULLs are the safe
  value. The live test (§2.5) includes a sweep for stray NPC interactions in 6/18.
- **The map-scan/NPC-scan overlap at (32,21).** The dispatcher runs the map scan first,
  then the NPC scan, both writing SEL through the same helper — the NPC scan's SEL wins
  on overlap. The injection proved this live (SEL 7 at feet (32,21) despite the
  pre-injection mystery menu at that tile). The ROM fix uses the identical records and
  positions, so the same result is expected — but the live test re-verifies it (§2.5).
- **Entity-count check.** 6/18's descriptor count is 32; ents 25/26 pass the scan's
  `ent ≤ count` check. (Proved live by the injection.)
- **AP client.** No new checks are added; Might-T still resolves via FLAG109, which the
  client already handles (it reported the injection-learned word). No client change needed.
- **The var198==0 gate, if var198 is ever 0 post-wedding.** It cannot be: the only
  var198 writers are =1 (wedding) and =2..7; there is no =0 writer. A player who has
  done the wedding always has var198 ≥ 1 on 6/18 entry (unless FLAG400 set it to 7 —
  still ≥ 1, still placed, and SEL-6 item 1 recovers staging to 2).
- **FLAG400 in a fresh vanilla run.** The one genuine unknown (§1.7): if a normal
  pre-Spat playthrough sets FLAG400 (sites 1–2 unidentified), the lesson stays blocked
  even with the placement fix. The fix does not mask this — the live test must check it
  (see §2.5). Contingent follow-up (NOT designed here — needs a small extra trace): if
  the fresh-game test shows FLAG400==1 pre-Spat, the `SETVAR var198=7 @0x080c4436`
  must be neutralised; do not improvise that patch (the obvious one-byte edits invert
  rather than remove the gate — see the analysis in the probe notes).

**Alternatives considered and rejected.**
- *Point 6/18's RECORDS at 6/17's reclist (`0x080c40d0`) instead of a new list:* a
  single 4-byte change and no free-space list — but it would also install records for
  ents 40/41/16/31, and ent 19 **is** placed in 6/18, so its SEL-11 record would go
  live and dispatch to 6/18's SEL-11 handler (`0x080c5310`) — a behaviour change to an
  existing NPC. The dedicated 4-record list avoids all side effects.
- *Overwrite dead code inside the installer with the PLACEs:* no slack exists (longest
  zero run in the installer is 6 bytes, inside a PLACE's own coordinate fields; longest
  0x00 run in the whole `0x080b0000`..`0x080d0000` script region is 15 bytes). Rejected.
- *Ungated placement (drop the BR):* 10 bytes shorter, but lets players stage
  pre-wedding and then get regressed to var198=1 by the wedding, requiring a re-do.
  The gate mirrors 6/14's flag-gated PLACEs and 6/7's var175-gated PLACEs — the engine's
  own idiom. Kept as a fallback if the gate is ever judged unnecessary.
- *Fix 6/17 instead (place NPCs there + retarget its SEL-7 handler):* much bigger, and
  6/17's SEL-7 is ent 31's shared menu — retargeting it would break ent 31's menu in
  6/17. Rejected; 6/18 is the only room with the staging handler.

### §2.5 Live-test recipe (for after the patch is applied — by the main agent, with the user's decision)

Prerequisites: patched ROM built with expect-then-write checks (Patch A expects
`03 42 0c 08` @`0x4142`, Patch B expects `00 00 00 00` @`0x43ba`, free-space block
expects all-`0xFF`); verify the patched ROM differs from base only at the patch sites.
**Test from a fresh vanilla save** (not the current lineage — it already has FLAG109=1
and FLAG400=1 of unknown origin); a pre-wedding checkpoint is the fastest start if one
exists, otherwise play to the wedding.

1. **FLAG400 watch (the open risk).** At the wedding (Vast-T learned, var198=1), read
   FLAG400 — expect **0**. If it is 1, STOP: note which Sunny Peak event preceded it
   and report — the placement fix alone is insufficient and the §1.7 follow-up is needed.
2. **Pre-wedding gate.** Enter 6/18 with var198==0: expect **no Bog/monkey** at
   (30,20)/(32,20) and no SEL-6/SEL-7 (gate works).
3. **Post-wedding placement.** After the wedding (var198=1), enter 6/18: screenshot —
   expect Bog at (30,20) and the monkey at (32,20), distinct correct sprites (6/14
   animPtrs). Read the record slots: expect slots 0–4 holding
   `0x080c4080, 0x080c4090, 0x080c4060, 0x080c4070, 0x080c40c0` and slots 5–31 NULL.
4. **SEL dispatch.** Pin (30,21)+X → expect SEL 6, pc `0x080c4718` (SEL-6 MENU+1);
   pin (32,21)+X → expect SEL 7, pc `0x080c499a`. (If pc `0x080c44d3` appears instead,
   the map scan won over the NPC scan — stop and report.)
5. **Staging.** SEL-6 item 1 (Hamha) → var198=2. SEL-7 item 3 (Tack-Q) → cutscene →
   var19=3, var198=3. Save a milestone state.
6. **Detour + fragment.** 6/7 exit → var425≥1 → 6/11 entry (clear VAR96=0 first) →
   fragment grants FLAG197 + var198=4.
7. **Lesson.** Enter 6/18 with var198==4 and FLAG400==0 → entry lesson cutscene →
   FLAG109=1, learned_count 85→86 (read after pc returns to the main loop); award tail
   → var198=6, FLAG696=1, auto-RELOAD 19.
8. **Regression sweep.** (a) 6/19 Hampact still learns via SEL-12 ent 16 (9,16).
   (b) 6/14 Red Marble (SEL-10) / Forked Branch (SEL-11) unaffected. (c) 6/18 SEL-1
   → 6/14 and SEL-2 → 6/19 exits still work. (d) Re-enter 6/18 after the award:
   var198 stays 6, SEL-6/SEL-7 open the done-branches (no cutscene re-run, no var198
   regression to 3). (e) 6/16/6/17 unchanged (their SEL-7 still opens the generic menu).
   (f) Leave 6/18 mid-chain (var198=2 or 3) and re-enter: NPCs still placed (gate is
   var198≥1, not ==1).
9. **AP check.** Confirm the Might-T AP location (id 139) reports on FLAG109 as before
   (no client change expected).

---

## §3 What the injection proved that any ROM fix must respect

1. **Record-slot semantics (live correction to the design doc).** The slots at
   `0x030021e0` hold 32 u32 **pointers**, and a slot is free iff it holds no valid ROM
   pointer. The wedding-chain trace's claim that a NULL RECORDS "zeroes the slots" is
   **contradicted by the live read** (slots read `0x39013901`, an open-bus-looking fill,
   not zeroes) — the Ghidra decompilation says NULL zeroes them, the live RAM says
   otherwise, and the discrepancy is unresolved. The injection's "no valid ROM pointer"
   rule worked in practice. **The ROM fix sidesteps the question** with an explicit
   32-entry list (NULL padding), so no slot is ever left to whatever the NULL path does.
2. **Per-visit vs persistent.** The injection is wiped on every 6/18 re-entry (entry
   zeroes the record slots; the scene loader frees and re-mallocs the entity array).
   Staging *results* (var198, var19) persist as byte vars, so only NPC presence needs
   re-application per visit. A ROM fix is persistent by construction — placement and
   records are re-installed by the entry path itself on every visit. Any AP-side
   workaround, by contrast, would have to re-apply per visit like the injection.
3. **FLAG400 clearing is a required step in this lineage — and the fix must NOT hide it.**
   FLAG400 was 1 live and had to be cleared before the 6/18 entry lesson; the fix
   preserves the FLAG400→var198=7 gate exactly. If the fresh-game test (§2.5 step 1)
   shows FLAG400==0 pre-Spat in vanilla play, the gate is a non-issue for the fix. If
   it shows 1, the fix is incomplete without the §1.7 follow-up.
4. **Positions, sprites, and dispatch are validated, not assumed.** (30,20)/(32,20) are
   open floor; the 6/14 animPtrs render Bog and the monkey correctly in 6/18; the 6/17
   rect records give SEL 6 at feet (30,21) and SEL 7 at feet (32,21); the NPC scan
   wins over the map scan's mystery menu at (32,21). The ROM fix reuses all four
   verbatim — it changes *where the data comes from* (ROM instead of Lua), not the data.
5. **Two corrections to the injection design doc** (for anyone working from it):
   - The PLACE hide marker is byte **[3] = `0xb0`**, not byte [2]. Byte [2] is the
     direction (`0x01` up, `0x02` down — ents 10/13 in 6/15 use `0x02`); byte [3] is
     `0x72` (visible) / `0xb0` (hidden) / `0x33` (unprobed variant, seen on ents 10/16
     in 6/15/6/19). The design's §2 field table mislabels this. The Lua itself wrote
     the correct RAM values (+0x60=`0x01`, +0x62=`0x72`), so the injection was
     unaffected — but a ROM fix built from the design's field table instead of from the
     6/14 template bytes would have been wrong. Copy the templates; do not reconstruct.
   - 6/7 places ent 25/26 (var175-gated) but installs **no** reclist either — the
     "PLACE without RECORDS" pattern is precedented, and 6/18 needs *both* halves, not
     just the PLACEs.
6. **The staging chain has no other live dependency.** The 6/7 var425 detour, the 6/11
   fragment (var425≥1, VAR96≠1, var19==3), and the 6/18 entry lesson all ran
   end-to-end live via the injection. The ROM fix only replaces the trigger; it does
   not need to touch, and must not touch, any of those steps.

---

## Appendix A — probe files (all in `~/workspace/hamtaro/`, static only, read-only)

`dd_a.py` (6/19 entry/installer, ent-16 PLACE, reclist `0x080c6c00`, SEL-12 handler) ·
`dd_b.py` (6/18 entry + installer full decode, RECORDS bytes, slack hunt) ·
`dd_c.py` (u32 reference census; whole-ROM structured PLACE scan, ent 25/26) ·
`dd_d.py` (6/15 census + reclist, 6/14/6/9 PLACE templates) ·
`dd_e.py` (6/19 entry CALLs, 6/18 installer tail, var96 sub-dispatch, 6/7 entry) ·
`dd_f.py` (FLAG400 census + contexts, free-space scan, unfiltered PLACE-pattern scan) ·
`dd_g.py` (6/19 installer tail/RECORDS, 6/18 installer tail, var96 handlers, 6/7 installer) ·
`dd_h.py` (6/18 installer RET, 6/7 installer PLACE branches, post-list bytes, free-space
extent, FLAG400 routine hunt) · `dd_i.py` (SEL-6/SEL-7 handler guards, installer RET,
6/7 installer PLACE targets, FLAG400 reverse refs, BR-opcode verification).

## Appendix B — address index (newly traced in this dive)

- 6/19: entry `0x080c5c30` · installer `0x080c661b`.. · var201 SWITCH @`0x080c67fd` ·
  PLACE ent 16 (9,16) @`0x080c6818`, (19,16) @`0x080c6854` · RECORDS @`0x080c68b9`
  (recl `0x080c6c00`) · SEL-12 handler `0x080c5e8d` · `BR var19==3` @`0x080c68f3`.
- 6/18: entry `0x080c413c` · installer `0x080c4203` (RET @`0x080c441f`) · PLACE ent 8
  @`0x080c4318`, ent 19 @`0x080c4351`/`0x080c4364`, ent 21 @`0x080c4386`/`0x080c4399` ·
  RECORDS @`0x080c43ac` (recl_src field @`0x080c43ba`) · var198-gated ent-21 branch
  @`0x080c4372` · re-init JMP @`0x080c41fa` · var96 sub-dispatch @`0x080c41b2`.
- 6/7: installer `0x080b6bcd` · var175 branches @`0x080b6d8c`..`0x080b6daa` · PLACE ent 25
  @`0x080b6db9`, ent 26 @`0x080b6dc7`, ents 27–29 @`0x080b6dd5`..`0x080b6df1` ·
  RECORDS NULL @`0x080b6e17`.
- 6/15: entry `0x080c1430` · reclist `0x080c2300` (ent 25 SEL 9, ent 26 SEL 10).
- 6/14: PLACE ent 25 @`0x080c02cd` (`0f 19 01 72 c0 00 00 00 d8 00 5b 1f 6b 08`) ·
  PLACE ent 26 @`0x080c02e3`/`0x080c07aa` (`0f 1a 01 72 00 01 00 00 a0 00 0c 20 6b 08`).
- FLAG400: set sites `0x0804d98a`, `0x080530c9`, `0x080ca9f8` (epilogue, var209=4) ·
  BRFLAG check @`0x080c442e` · SETVAR var198=7 @`0x080c4436`.
- Handlers: SEL-6 `0x080c4708` (var198==6 divert → `0x080c4738`; item 1 → var198=2
  @`0x080c47a5`) · SEL-7 `0x080c4980` (var198==6 → `0x080c49ba`; ==7 → `0x080c49e0`;
  item 3 @`0x080c4a85`, `BR var19==3 → 0x080c4ab6`).
- Opcodes: CALL `0x1e` (5B) · JMP `0x0c` (5B) · RET `0x01` (1B) · BR var==val `0x30`
  (10B) · BR var>=val `0x31` (10B) · PLACE `0x0f` (14B) · RECORDS `0x20` (18B,
  recl_src +0x0e).
- Free space: `0x086CC538`..`0x08800000`, 1,260,232 bytes of `0xFF`. Fix block:
  reclist @`0x086CC538` (128B) · trampoline @`0x086CC5B8` (44B).
