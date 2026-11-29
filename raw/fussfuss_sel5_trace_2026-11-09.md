# Fussfuss lesson in Sandy Bay 4/3 — SEL-5 handler trace

**Date:** 2026-11-09
**Task:** Explain the live Fussfuss failure (2026-11-09 evening, Sandy 4/3) and give
the exact live sequence to teach Fussfuss in this lineage.
**Method:** Static only. hamtools (`events.walk`) + raw ROM reads + LZ77 attr-blob
decompression. No emulator, BizHawk, Lua console, savestate, ROM, or repo touched.
Base ROM MD5 `42cca53c94c0bb8e5146631945bf0cd9` (local testing only).
**Probes:** `fussfuss_a.py`–`fussfuss_f.py` in `~/workspace/hamtaro/`
(outputs `fussfuss_c_out.txt`, `fussfuss_d_out.txt`, `fussfuss_e_out.txt`,
`fussfuss_f_out.txt`). `fussfuss_a.py`/`fussfuss_b.py` used 7-digit address
literals for the handler (a Python-literal trap: `0x0808a30` = `0x00808a30`, not a
ROM address); their handler-head results are superseded by `fussfuss_d.py` /
`fussfuss_e.py`, which use correct 8-digit addresses. The var429-sub and
lesson-sub decodes in `fussfuss_a.py` used 8-digit literals and stand.
**Follows up:** `var135_census_2026-11-09.md` §3C/§5/§5C (whose §5C mapping this
trace CONFIRMS — the contradiction is elsewhere) and the pickup note
"DRIVER RUN 21:15 EST" (Fussfuss did not fire live).
**Conventions:** byte var *n* at RAM `0x02003990 + n` (VAR429 = `0x02003B3D`,
VAR118 = `0x02003A06`). Flag *f* at byte `0x03002170 + (f>>3)`, mask `1<<(f&7)`
(FLAG119 = `0x0300217E` mask `0x80`). SETVAR is op `0x2d`. Project positions are
(x = col, y = row) unless stated as (row, col). Confidence scale: confirmed /
high / medium / low / unknown.

---

## 0. Verdict — Fussfuss IS teachable in this lineage; the live attempt never reached the lesson

**The live attempt failed because Hamtaro was standing on a tile with no SEL
value at all, so the SEL-5 handler never ran.** The census's SEL-5 example
"(17, 11)" is written as **(row, col)** — row 17, col 11. The driver pinned
it as project coordinates **(x=17, y=11) = (col 17, row 11)**, which the attr
blob reads as raw `0x0000` (no tile). With SEL=0 the 4/3 main SWITCH falls
through to an explicit `JMP 0x08089a0a` — the generic "use a word" fragment —
whose 4-item menu `[1,2,3,4]` and item-1 fragment (`0x08089c14`, word-use only,
no lesson call) match the live observation exactly, including pc `0x08089a10`
(= MENU op `0x08089a0f` + 1, the established "pc = MENU+1 while a menu is open"
pattern).

**Census §5C is NOT contradicted and needs no correction** (beyond two address
typos, §8): var429=3 → 6-item menu → item 1 → lesson is correct, but it was
never exercised live, because var429 is only consulted inside the SEL-5
handler, which never ran. The live var429=3 read was real and correct — it
was simply moot.

**Corrected sequence (one step):** pin **(x=11, y=17)** — col 11, row 17, the
transposed position, a verified raw-`0x0005` cell — verify the SEL overlay
reads 5, X-press → 6-item menu `[1,2,3,4,10,0]` (pc `0x08089abd`) → pick
**item 1 (Hamha)**, 2 s A-hold → dialogue chain → lesson CALL `0x0808a3fd` →
**FLAG119=1**, var118=49. No var or flag needs to change first (var133=4,
var135=0 → var429=3 is already the right value). Full steps + verification
reads in §6.

---

## 1. Root cause — the evidence chain (all five links independently confirmed)

| # | Fact | Evidence |
|---|---|---|
| 1 | The census's SEL-5 example "(17, 11)" is (row, col), not (x, y) | Census §5C/§8 write all bare pairs as (row, col): "(17, 11) or (22, 11)" for "rows 17–22, cols 8–14"; "(17, 28)" for "rows 16–18, cols 25–31"; "(16, 14)" for "(16, 13–15)"; "(20, 40)" for "rows 10–35, cols 38–41". The project's live convention is (x=col, y=row) (beach jars, exit pins). The two conventions are transposes of each other. |
| 2 | (col 17, row 11) is a `0x0000` cell — no SEL tile | 4/3 blob `0x083242c0` decompressed (4608 bytes, 48×48): cell (row 11, col 17) = `0x0000`; cell (row 17, col 11) = `0x0005`. All 18 SEL-5 cells are rows 17–22, cols 8–14; there are **zero** SEL-1 cells anywhere in the 4/3 blob. (`fussfuss_e.py` §1.) |
| 3 | SEL=0 falls through the main SWITCH to the generic fragment | 4/3 main loop (`fussfuss_e.py`): `0x0808992a` op 0x05 → `0x0808992b` op 0x21 (interaction loop) → `0x0808992c` op 0x41 (free-roam wait — the live free-roam pc) → `0x08089934` BR var96==0 → `0x08089959` **SWITCH n=8** → `0x0808997b` **`JMP 0x08089a0a`** (the fall-through, i.e. SEL out of range). Target[0] = `0x08089a0a` is the fragment the fall-through jumps to. |
| 4 | The live menu was built by the MENU op at `0x08089a0f` (that fragment), not by any SEL-5-handler menu | Live pc during the menu was `0x08089a10`. The menu trace (`menu_display_input_trace_2026-11-09.md`) establishes **pc = MENU_op + 1 while a menu is open** (2/7: MENU `0x0805dfb1`, pc `0x0805dfb2`; 2/18: MENU `0x08069766`, pc `0x08069767`). `0x08089a10` − 1 = `0x08089a0f`, the MENU op of the target[0] fragment. No SEL-5-handler MENU is at that address (they are at `0x08089a4a`, `0x08089a70`, `0x08089abc`). |
| 5 | That fragment's item 1 cannot teach Fussfuss | Target[0] fragment: `0x08089a0a` CALL `0x084a9eee` → `0x08089a0f` MENU `[1,2,3,4]` → `0x08089a19` SWITCH n=4 → item 1 → **`0x08089c14`**: CALL `0x084ad5f5` (→ NATIVE `0x8049ed0`, the generic word-use) → JMP main loop. No TEXT chain, no lesson CALL. The live cutscene (jumping Hamtaro, portrait boxes, 6× TEXT advance, return to free roam pc `0x0808992c`) is the Hamha **use** animation, not a lesson cutscene. FLAG119 and var118 correctly stayed unchanged. |

Net: **wrong tile, not a wrong census mapping.** The driver stood 3 columns
east and 6 rows north of the nearest SEL-5 cell (the SEL-5 block is cols 8–14;
col 17 is outside it on every row).

---

## 2. The real SEL-5 handler — full decode (census addresses corrected)

The census's "0x0808a30" / "0x0808a37" drop a `9`: the handler is at
**`0x08089a30`**, the SWITCH at **`0x08089a37`**. (The item-1 path
`0x08089c1e`, lesson sub `0x0808a3fd`, and var429 sub `0x0808a658` in the
census are correctly addressed.) 4/3 main SWITCH n=8 at `0x08089959`
(1-based, §4):
`[0x08089a0a, 0x08089bf2, 0x08089bfe, 0x08089be6, 0x08089a30, 0x08089ae5, 0x08089b9a, 0x08089bc0]`
— SEL-5 → target[4] = `0x08089a30` ✓.

```
0x08089a30: SETVAR var18=16
0x08089a34: SEL = byteVAR429
0x08089a37: SWITCH n=3 -> [0x08089a6b, 0x08089a99, 0x08089ab7]
0x08089a45: CALL 0x084a9eee          ; fall-through (var429=0)
0x08089a4a: MENU count=4 [1,2,3,4]  ; ptr 0x084aab26
0x08089a54: SWITCH n=4 -> [0x08089c1e, 0x08089d07, 0x08089d1b, 0x08089d39]
0x08089a66: JMP 0x0808992a           ; main loop
```

| var429 | Branch (1-based: table[SEL−1]) | Menu built | Item-1 target | Fussfuss? |
|---|---|---|---|---|
| 0 (var133≥4, var135≥1) | fall-through `0x08089a45` | 4-item `[1,2,3,4]` @`0x08089a4a` | `0x08089c1e` | ✓ |
| 1 (var133 ∈ {0,1,3}) | target[0] `0x08089a6b` | 6-item `[1,2,3,4,10,0]` @`0x08089a70` | `0x08089c1e` | ✓ |
| 2 (var133==2) | target[1] `0x08089a99` | 2-item `[72,0]` (Gasp-P only) @`0x08089a9e` | `0x08089e4d` (Gasp-P path) | ✗ |
| 3 (var133≥4, var135==0) | target[2] `0x08089ab7` | 6-item `[1,2,3,4,10,0]` @`0x08089abc` | `0x08089c1e` | ✓ |

All three non-Gasp-P branches map item 1 → the same fragment `0x08089c1e`,
so the menu size does not change what item 1 does — only whether the
Fussfuss path is reachable at all (var429=2 is the sole dead branch).
The other menu items: item 2 → `0x08089d07` (Hif-hif use), item 3 →
`0x08089d1b` (Tack-Q use, CALL `0x0808a45f`), item 4 → `0x08089d39`
(Digdig use); 6-item item 5 → `0x08089dd0`/`0x08089dfe` (SETVAR var1=16,
Lookie use) and item 6 → `0x08089c0a` (CALL `0x0805ec0c`, empty-slot
handler). The var429=1 and var429=3 6-item menus are identical except
for their item-5 tails (`0x08089dd0` vs `0x08089dfe` — both SETVAR var1=16).

The sibling SEL-6 handler at `0x08089ae5` (main-SWITCH target[5]) is a
structural twin: SETVAR var18=19, SEL=var429, SWITCH n=3 →
[`0x08089b20`, `0x08089b4e`, `0x08089b6c`], fall-through 4-item menu
@`0x08089aff`, item 1 → `0x08089caa` (a parallel dialogue fragment that
also reaches the lesson via CALL `0x08089f1e` @`0x08089ce5`). Its tiles are
not pinned in this trace; SEL-5 is the primary route.

**No gate inside the handler.** Every branch is straight-line
(CALL `0x084a9eee` → MENU → SWITCH → JMP main loop) with no BR, BRFLAG,
or var/flag test between the SWITCH and the MENU. There is no mechanism
by which a 6-item branch could divert to a 4-item menu, and no
FLAG119/var118/var132/var137/var52/learned-count gate anywhere in the
handler. (Hypothesis (c) in §4 is therefore rejected on the code, not
just on the live evidence.)

### var429 computation sub `0x0808a658` (called once, on 4/3 entry @`0x08089920`)

```
0x0808a658: BR var133==2 -> 0x0808a688   ; var429=2
0x0808a662: BR var133<4  -> 0x0808a67f   ; var429=1
0x0808a66c: BR var135<1  -> 0x0808a691   ; var429=3
0x0808a676: SETVAR var429=0 ; JMP 0x0808a695
0x0808a67f: SETVAR var429=1 ; JMP 0x0808a695
0x0808a688: SETVAR var429=2 ; JMP 0x0808a695
0x0808a691: SETVAR var429=3
0x0808a695: SETVAR var424=0 ; RETURN
```

Confirmed exactly as census §3C. With the live values (var133=4,
var135=0) it computes var429=3 on entry — which is why the menu-time
read was 3. The pre-flight read of 1 (in 4/5) was a stale value from an
earlier computation (var429 is recomputed on every 4/3 entry; it is not
recomputed on 4/4/4/5 entry). The 1→3 change is the entry recomputation
working as designed, not staleness at dispatch.

---

## 3. The item-1 path and the lesson call

SEL-5 item 1 → `0x08089c1e` (reached identically from the 4-item menu,
the var429=1 6-item menu, and the var429=3 6-item menu):

```
0x08089c1e: CALL 0x084ad5f5             ; word-use setup (NATIVE 0x8049ed0)
0x08089c23: BRFLAG flag119 sense=1 -> 0x08089c61   ; already learned: short branch
0x08089c2b: CALL 0x0808a5b3             ; helper (NATIVE 0x8049760; BR var0>=3)
0x08089c30: CALL 0x084b64bb
0x08089c35: op 0x3b
0x08089c38: TEXT slot=0 ptr=0x08487cb8
0x08089c3e: CALL 0x0808a565             ; helper (animation/text-advance ops)
0x08089c43: op 0x10
0x08089c49: op 0x1b
0x08089c4f: op 0x3b
0x08089c52: CALL 0x084b65bf
0x08089c57: CALL 0x08089f1e             ; shared dialogue tail
0x08089c5c: JMP 0x0808992a              ; main loop
```

Shared tail `0x08089f1e` (no branch before the lesson CALL):

```
0x08089f1e: TEXT 0x08487d06
0x08089f24: CALL 0x084b81ac
0x08089f29: op 0x06
0x08089f32: CALL 0x0808a565
0x08089f37: TEXT 0x08487d4a
0x08089f3d: CALL 0x084b822d
0x08089f42: op 0x10
0x08089f48: TEXT 0x08487dcb
0x08089f4e: op 0x19
0x08089f51: CALL 0x0808a3fd             ; *** Fussfuss lesson ***
0x08089f56: CALL 0x084ac917
... (further TEXTs/CALLs, then back to main loop)
```

Lesson sub `0x0808a3fd` (properly stepped):

```
0x0808a3fd: BRFLAG flag119 sense=1 -> 0x0808a45e   ; already learned: RETURN
0x0808a405: CALL 0x084aadf7
0x0808a40a: NATIVE 0x804cef4
0x0808a40f: FLAG233=1
0x0808a413: SETVAR var118=49
0x0808a417: op 0x3b
0x0808a41a: op 0x0b
0x0808a41e: op 0x0b
0x0808a422: CALL 0x080d01c4
0x0808a427: FLAG234=1
0x0808a42b: CALL 0x0808a69a
0x0808a430: FLAG233=0
0x0808a434: CALL 0x084aae46
0x0808a439: op 0x06
0x0808a442: op 0x06
0x0808a44b: op 0x05
0x0808a44c: CALL 0x084b1c32
0x0808a451: SETVAR var9=49
0x0808a455: TEXT slot=0 ptr=0x0846c67d   ; the "learned Fussfuss!" text
0x0808a45b: op 0x19
0x0808a45e: RETURN
```

Notes:
- The only branch in the whole item-1 → lesson chain is the FLAG119
  skip at `0x08089c23` and at lesson entry `0x0808a3fd`. With FLAG119=0
  (live), neither is taken; the lesson CALL at `0x08089f51` is reached
  unconditionally. The live run therefore did **not** execute this chain.
- FLAG119 itself is set by **native code, not by a script FLAG op**:
  no op-0x46 FLAG119 write exists anywhere in the walked ROM. The
  mechanism is the confirmed `Ham_ApplyPendingLearnedWord` (`0x0803369c`,
  word flag = word_id + 0x46; 49 + 70 = 119) applied from var9/var118=49.
  Which CALL in the lesson sub's chain performs the apply is not pinned
  (open micro-item, §9) — the live verification is FLAG119=1 after the
  cutscene, which is the observable that matters.
- Second lesson call site: `0x0808a12c`, inside a 4/3 dialogue fragment
  (~`0x0808a0e6`–`0x0808a162`, TEXTs + CALLs to `0x084b656a` /
  `0x084b6501` / `0x084b822d`); its entry point is not pinned to a menu
  item in this trace. The SEL-5 item-1 path above is the route the live
  sequence uses.
- The already-learned branch at `0x08089c61` (FLAG119==1) is a short
  dialogue (CALL `0x084ac917`, TEXT `0x08487cb8`, …) with no lesson call —
  re-picking item 1 after learning is harmless.

---

## 4. Hypothesis evaluation (task §2)

**(a) The var429 read was stale / recomputed between entry and menu — REJECTED
as the cause.** The sub runs once, on 4/3 entry (`0x08089920`), and the
live values at entry (var133=4, var135=0) yield var429=3 — exactly what
was read during the menu. The pre-flight 1 was the stale value (from an
earlier 4/3 visit or another room's computation); entry recomputed it to
3. The dispatch value was correct. It was never *used*, because the
SEL-5 handler never ran.

**(b) The SWITCH indexes table[SEL−1] or a different var (off-by-one like the
var15 router) — REJECTED for both SWITCHes.** The SWITCH op is 1-based
(table[SEL−1]) — live-verified by the var15 router (var15=1→7/1,
var15=2→7/2) and corroborated by the 4/12 check in this trace
(`0x080942b0` is index 1 of the SWITCH at `0x080941a9`, the SEL-2 case,
as the census claimed) and by the live-verified 4/4/4/5 SEL-1 exits
(tile SEL → census-identified fragment under 1-based indexing). The
main SWITCH's fall-through is an explicit `JMP 0x08089a0a` (target[0]),
which is the 1-based behaviour for SEL=0 (out of the valid 1..8 range),
not an off-by-one. Under 0-based indexing the live menu would have
required SEL=0 → target[0] directly with no fall-through JMP — but the
JMP exists, and the blob proves the pin cell has no SEL at all, so the
SEL=0 fall-through is the operative path either way. No off-by-one is
needed to explain anything, and the var429=3 → 6-item mapping stands.

**(c) An additional gate diverted the 6-item menu to the 4-item menu — REJECTED.**
The handler's four branches contain no BR/BRFLAG/var/flag test between
the SWITCH and the MENU (§2). The live 4-item menu is not a diverted
SEL-5 menu; it is the target[0]/SEL-0 fragment's menu (`0x08089a0f`),
identified by pc `0x08089a10` = MENU+1.

**(d) Census §5C mapping wrong for var429=3 — REJECTED.** The static decode
confirms it exactly: var429=3 → target[2] `0x08089ab7` → 6-item menu
`[1,2,3,4,10,0]` → item 1 → `0x08089c1e` → lesson CALL `0x08089f51`.
The census's errors in this area are the two dropped-`9` addresses
(§8) and the (row, col) coordinate convention (§1), not the mapping.

---

## 5. var429 writer/reader census (task §3)

Byte var 429, RAM `0x02003B3D`. Walker census + raw byte-scan agree exactly:
**37 SETVAR hits, all walked, no extras.** No RAND writer (op 0x50), no
SETWORDVAR writer (op 0x2e), no op-0x2f copy mentioning var429, no SEL=var429
outside the six sites below.

### Writers (SETVAR op 0x2d, `2d ad 01 <value>`)

| Addresses | Values | Room (roots) | Context |
|---|---|---|---|
| `0x08066e77/80/89/92/9b` | 0/1/2/3/4 | 2.14 | 2.14's own var429 computation (inline sequence) |
| `0x0808a676/7f/88/91` | 0/1/2/3 | **4.3** | The computation sub `0x0808a658` (§2); sole caller `0x08089920` (4/3 entry) |
| `0x08091900`, `0x08091c03/0c/15/1e/27` | 1; 0/1/2/3/4 | 4.9 | 4.9's own computation fragments |
| `0x08092dd8/de6/df4` | 0/3/4 | 4.10 | 4.10's own computation fragments |
| `0x08095219`, `0x08095396`, `0x0809557a/83/8c` | 3; 1; 0/1/2 | 4.12 | 4.12's own computation fragments |
| `0x080affc4`, `0x080b0261/6a/73/7c/85` | 0; 1/2/3/4/5 | 5.33 | 5.33's own computation fragments |
| `0x080c9c1a`, `0x080c9c47/5a/6d/92`, `0x080c9fa9`, `0x080ca03d`, `0x080cab23` | 1; 0; 0; 0; 0; 0; 2 | 7.3 | 7.3's own computation fragments |

var429 is a **shared scratch var with per-room meanings** (values 0–5
appear); each room computes it with its own inline SETVAR sequence. Only
4/3 uses the sub `0x0808a658`, and only 4/3's entry calls it.

### Readers besides the 4/3 SEL-5 handler

- **SEL = var429 (op 0x29):** `0x08067229` (2.14), `0x08089ae9` (4/3,
  the SEL-6 handler), `0x08091e0b` (4.9), `0x0809455b` and `0x08095808`
  (4.12). (Plus `0x08089a34`, the 4/3 SEL-5 handler itself.)
- **BR readers (ops 0x30/0x31/0x32, bank 0):** `0x080737bd`
  (var429==255, 3.5); 4.9: `0x080914f7`, `0x08091517`, `0x0809159a`,
  `0x08091b71`, `0x08091ba5`, `0x08091c2b`, `0x08091e98` (==2),
  `0x08091f28`, `0x080920c0` (==0), `0x08091fa9` (==2); 4.10:
  `0x08092ef3` (>=4), `0x08093143`, `0x080931f0`, `0x08093250` (<4);
  4.12: `0x080942f1`, `0x08094390` (==2), `0x08095a8c` (==1); 7.3:
  `0x080c9f78`, `0x080ca00c` (==1), `0x080cad85`, `0x080cad94`,
  `0x080cada3`, `0x080cadb9` (==0), `0x080cb75c`, `0x080cb88c` (>=1).
- No other room reads var429 in a way that affects 4/3: the 4/3 value is
  computed fresh on every 4/3 entry and is not carried in from elsewhere.

---

## 6. Exact live sequence to teach Fussfuss in this lineage (task §4)

**Current live state (per pickup note):** Sandy 4/3 free roam, Hamtaro
(17,11) [=(col 17, row 11), the wrong cell], pc `0x0808992c`,
var133=4, var135=0, var137=0, var132=0, var52=0, FLAG119=false,
FLAG149=false, FLAG179=true, FLAG427=true, FLAG142=true, FLAG114=false,
FLAG91=false, FLAG312=false.

**No var or flag needs to change first.** var133=4 and var135=0 already
yield var429=3 on entry — the value that selects the 6-item menu. The
only error was the pin position. Do **not** re-pick item 1 from the
current pin: it re-opens the SEL-0 generic menu and its item 1 is the
word-use fragment (`0x08089c14`), which will never teach.

**Steps (all in 4/3, from the current free-roam state):**

1. Move Hamtaro to a real SEL-5 tile. Primary pin: **(x=11, y=17)**
   (col 11, row 17). Alternatives on the same block: (x=8–14, y=17),
   (x=8, y=18–22), (x=8–14, y=22). The SEL-5 cells are rows 17–22,
   cols 8–14 (blob `0x083242c0`, raw `0x0005`).
2. Verify the SEL overlay reads **5** before pressing anything. If it
   reads 0, the pin is still transposed — do not press X.
3. X-press. Expected: **6-item menu** `[1,2,3,4,10,0]` (Hamha, Hif-hif,
   Tack-Q, Digdig, Lookie, empty), mode 2, cursor (row 0, col 0),
   **pc `0x08089abd`** (= MENU `0x08089abc` + 1). If pc reads
   `0x08089a10`, the SEL-0 menu opened again — stop, re-check the pin.
   If pc reads `0x08089a4b`, the var429=0 fall-through menu opened
   (var429 read 0 — re-check var133/var135; not expected here).
4. Pick **item 1 (Hamha)** — 2 s A-hold (the established selection
   method for these menus; short taps are not reliably sampled).
   Expected pc path: `0x08089c1e` → dialogue/TEXTs (portrait boxes,
   jumping Hamtaro — the lesson cutscene this time, not the word-use
   animation) → lesson CALL `0x0808a3fd` → TEXT `0x0846c67d` (the
   "learned Fussfuss!" text) → back to free roam, pc `0x0808992c`.
5. Verify: **FLAG119 = 1** (byte `0x0300217E` mask `0x80`) and
   **var118 = 49** (RAM `0x02003A06`, read during/just after the lesson;
   it may be overwritten by later lessons, so FLAG119 is the durable
   check). learned_count should increment by 1 (27 → 28).
6. **Save a milestone checkpoint immediately** (per the FLAG291 lesson:
   save right after a flag is set, before re-triggering anything).
   Suggested name: `sandy-43-fussfuss-learned-2026-11-09.State`.
   md5-verify, update `current_state.txt`.

**If step 3 still shows the 4-item menu with pc `0x08089a10`:** the pin
is still on a `0x0000` cell — re-read the overlay SEL and the position
(x, y) = (col, row); do not keep picking item 1. **If the 6-item menu
opens but item 1 does not teach:** re-read FLAG119/var118/var429 live
and report — that outcome would contradict this trace (the chain from
`0x08089c1e` to the lesson CALL has no branch that can divert it with
FLAG119=0), so it would indicate a live-state difference, not a static
one.

**Verdict on reachability:** Fussfuss is **reachable** in this lineage
(high confidence). No injection, ROM fix, or lineage change is needed.

---

## 7. What this changes for the Snorklie chain

Nothing about the chain's structure — only the pin. The census §8 route
stands as written **provided every bare coordinate pair in it is read as
(row, col) and transposed to the live (x=col, y=row) convention before
pinning**:

| Census §8 step | Census pair (row, col) | Live pin (x=col, y=row) |
|---|---|---|
| 3. Fussfuss, SEL-5 (rows 17–22, cols 8–14) | (17, 11) | **(11, 17)** |
| 5. Blanko, SEL-6 (16, 13–15) | (16, 14) | **(14, 16)** |
| 7. 4/7→4/15, SEL-11 (rows 16–18, cols 25–31) | (17, 28) | **(28, 17)** |
| 8. 4/15 SEL-5, clusters (13–15, 20) / (17, 23–25) | (13–15, 20), (17, 23–25) | **(20, 13–15), (23–25, 17)** |

(The census's explicit "row N, cols M–N" phrasings and the hop tiles in §4
are unambiguous and need no transposition.) Once Fussfuss is learned
(FLAG119=1), the chain proceeds per census §8 steps 4–9: 4/4→4/6 (SEL-2,
row 45 facing south), Blanko in 4/6 (SEL-6, item 1 Hamha — needs
var133≠2 and var137∉{1,2,3,4,6}, both satisfied in this lineage),
4/6→4/7 (SEL-2), 4/7→4/15 (SEL-11, item 4 Digdig), then in 4/15 the
SEL-5 two-trigger sequence (item 1 Hamha → var132=2, then item 5
Fussfuss → var135=1). The 4/15 step still needs FLAG179=1 (set, live)
and FLAG149=1 (Blanko, step 5) and var133≠2 (var133=4, satisfied).

---

## 8. Corrections to prior traces (for the record)

1. **`var135_census_2026-11-09.md` §5C/§8 — handler/SWITCH addresses: TYPO.**
   "0x0808a30" / "0x0808a37" should be **`0x08089a30` / `0x08089a37`**
   (a `9` was dropped). The item-1 path `0x08089c1e`, lesson sub
   `0x0808a3fd`, and var429 sub `0x0808a658` in the census are correct.
2. **`var135_census_2026-11-09.md` §5C/§8 — coordinate convention: AMBIGUOUS,
   and it caused the live failure.** All bare pairs in the census are
   (row, col); the live pinning convention is (x=col, y=row). Every bare
   pair must be transposed before pinning (table in §7). The census's
   explicit "row/col" phrasings are unaffected.
3. **`var135_census_2026-11-09.md` §5C — mapping: CONFIRMED, no correction.**
   var429=0 → 4-item fall-through; 1 → 6-item; 2 → 2-item Gasp-P;
   3 → 6-item; item 1 → `0x08089c1e` in all non-Gasp-P branches.
4. **New finding — the SEL-0 fall-through:** the 4/3 main SWITCH's
   out-of-range fall-through is an explicit `JMP 0x08089a0a` at
   `0x0808997b`, running a generic 4-item "use a word" menu (item 1 →
   `0x08089c14`, word-use only). Pressing X on any non-SEL cell in 4/3
   opens this menu. It is the same menu shape as the SEL-5 fall-through,
   so menu contents alone cannot identify which handler ran — **pc is
   the discriminator** (`0x08089a10` = SEL-0 menu; `0x08089a4b` =
   SEL-5 var429=0 menu; `0x08089a71` / `0x08089abd` = SEL-5 6-item menus).

---

## 9. Confidence and open items

- **Confirmed:** the SEL-5 handler decode (all four branches, menus,
  item-1 targets); the var429 computation sub; the item-1 → lesson chain
  (no diverting branch with FLAG119=0); the lesson sub (var118=49 @
  `0x0808a413`); the main-SWITCH fall-through JMP to target[0]; the
  attr-blob SEL-5 cells and the `0x0000` value at (col 17, row 11); the
  var429 writer census (walker + raw scan agree, 37 hits); the 4/12
  SEL-2 = target[1] index check.
- **High:** the root cause (coordinate transposition + SEL-0 fall-through)
  — three independent lines converge (blob cell value, pc = MENU+1
  identifying `0x08089a0f`, the item-1 fragment having no lesson call);
  1-based SWITCH indexing (var15 router live-verified + index checks);
  Fussfuss reachable in this lineage with no prior var/flag change.
- **Medium:** the exact native applier of FLAG119 inside the lesson sub's
  call chain (known to be the `Ham_ApplyPendingLearnedWord` mechanism,
  word 49 + 70 = flag 119; the precise CALL is not pinned — live
  verification is FLAG119=1, which does not depend on it).
- **Open micro-items (not blocking):** the entry point of the second
  lesson-caller fragment (`0x0808a12c`, ~`0x0808a0e6`–`0x0808a162`) is not
  pinned to a menu item; the SEL-6 handler's tile positions in 4/3 are
  not censused (SEL-5 is the primary route); whether the 6-item menu's
  Lookie entry (word 10) renders as "?" in this lineage (Lookie
  learn-state) — it does not affect the item-1 pick.

## Reference — addresses

| Item | Address / value |
|---|---|
| 4/3 main loop / main SWITCH n=8 / fall-through JMP | `0x0808992a` / `0x08089959` / `0x0808997b` → `0x08089a0a` |
| SEL-0 (generic) fragment / MENU / item-1 | `0x08089a0a` / `0x08089a0f` [1,2,3,4] / `0x08089c14` |
| SEL-5 handler / SEL=var429 / SWITCH n=3 | `0x08089a30` / `0x08089a34` / `0x08089a37` → [`0x08089a6b`, `0x08089a99`, `0x08089ab7`] |
| SEL-5 menus: var429=0 / 1 / 2 / 3 | `0x08089a4a` [1,2,3,4] / `0x08089a70` [1,2,3,4,10,0] / `0x08089a9e` [72,0] / `0x08089abc` [1,2,3,4,10,0] |
| SEL-5 item-1 fragment / shared tail / lesson CALL | `0x08089c1e` / `0x08089f1e` / `0x08089f51` → `0x0808a3fd` |
| Fussfuss lesson sub / SETVAR var118=49 / SETVAR var9=49 | `0x0808a3fd` / `0x0808a413` / `0x0808a451` |
| var429 computation sub / sole caller | `0x0808a658` / `0x08089920` (4/3 entry) |
| SEL-6 handler (twin) / its item-1 | `0x08089ae5` / `0x08089caa` |
| 4/3 blob / SEL-5 cells | `0x083242c0` / rows 17–22, cols 8–14 (raw `0x0005`) |
| var429 / var118 / var133 / var135 RAM | `0x02003B3D` / `0x02003A06` / `0x02003A15` / `0x02003A17` |
| FLAG119 Fussfuss / FLAG149 Blanko | `0x0300217E` mask `0x80` / `0x03002182` mask `0x20` |
| Ham_ApplyPendingLearnedWord | `0x0803369c` (word flag = word_id + 0x46) |
