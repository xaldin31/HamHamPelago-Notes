# 4/15 SEL-5 Hamha pick — static trace (soft-lock at pc 0x080995cf)

**Date:** 2026-11-10. **Method:** static only (hamtools walker + Capstone disassembly of the
opcode dispatch table). No emulator, ROM, repo, or savestate touched.

## Verdict (up front)

1. **The Hamha handler is exactly as the census says. There is no hidden gate, no missing
   flag, and no wrong branch.** Item 1 (Hamha) → `0x08099035` → `CALL 0x080995c9` → a
   **TEXT op (captain's dialogue, ptr `0x0848fd76`)** → `SETVAR var132=2` at `0x08099044`.
   `var132=2` is set only *after* that dialogue completes.
2. **pc `0x080995cf` is not a script loop. It is the script VM parked inside the TEXT op**
   (op starts `0x080995ce`, pc = op+1) waiting for the native TEXT handler (`0x080027a9`) to
   signal "dialogue complete". This is the normal "text is displaying" state.
3. **The dialogue is long (~796 bytes, ~494 readable chars, ~6–12 pages). The parent pressed
   A 8 times — that is probably not enough.** If `0x14` is the page-break code (11
   occurrences) the dialogue has ~12 pages; if `0x0c` is (5 occurrences) it has ~6 pages.
   In addition, a 2 s hold's keydown edge can be consumed instantly completing the current
   page's typewriter render instead of advancing, so 8 holds may have advanced only ~4 pages.
   **Most likely this is an under-pressed long dialogue, not a genuine soft-lock.**
4. **The "menu substitution" (`[1,2,3,4,5,0]` vs census `[1,2,3,4,10]`) is most likely a
   read artifact — and it does not matter either way.** The menu-read script reads the
   first u32 of each 12-byte entry at `0x030007b0`, which the builder fills with
   (ROM item index + 1), not the word id. The ROM items table is authoritative:
   `0x080999f8 = 01 02 03 04 0a` = `[1,2,3,4,10]`, 5th item = Lookie (word 10). Item 1 is
   Hamha under either reading, so the Hamha pick is unaffected. (One conflicting data
   point is noted in §5; it does not change the Hamha path.)
5. **The Fussfuss path to `var135=1` is intact and has no additional gates beyond FLAG119
   (Fussfuss learned), which is already true.** Once `var132=2`, re-trigger SEL-5 → 7-item
   menu → item 5 Fussfuss → `var135=1` (after two *short* TEXT dialogues in that handler).
6. **Fallback if the dialogue genuinely will not advance after ~25 presses: inject
   `var132=2`.** The SEL-5 handler branches on `var132>=2` to the 7-item menu, and the
   Fussfuss handler sets `var132=3` unconditionally — it does not re-check `var132==2`.
   Injection is a clean bypass. Try the presses first.

## 1. SEL-5 handler structure (`0x08098eaf`)

Live state satisfies the main path: `var133=4` (≠2), `FLAG179=1`, `FLAG149=1`, `var132=1` (<2).

| Address | Instruction | Note |
|---|---|---|
| `0x08098eaf` | `BR var133==2 -> 0x08098f59` | Gasp-P branch (1-item menu `[72]`). Not taken (var133=4). |
| | `BRFLAG FLAG179 sense=0 -> 0x08098f2f` | Fallback menu. Not taken (FLAG179=1). |
| | `BRFLAG FLAG149 sense=0 -> 0x08098f2f` | Fallback menu. Not taken (FLAG149=1). |
| | `BR var132>=2 -> 0x08098efd` | 7-item menu. Not taken yet (var132=1). |
| | `CALL 0x84a9eee` | (pre-menu setup) |
| `0x08098ed9` | `MENU count=5 items=[1,2,3,4,10] items@0x080999f8 pred@0x084aab54` | Live pc observed here, mode 2. |
| | `SWITCH n=5 targets=[0x08099035, 0x080990aa, 0x080991bd, 0x080992c6, 0x08099405]` | Cursor (0,0) = item 1 Hamha → `0x08099035`. |

Fallback menu at `0x08098f2f`: same items `[1,2,3,4,10]` but different SWITCH targets
(Hamha → `0x0809904d`). Live state does not reach it (FLAG179 and FLAG149 are both 1).

7-item menu at `0x08098efd`: `MENU count=7 items=[1,2,3,4,49,0,10] items@0x080999df
pred@0x08099a00`; SWITCH n=7 includes `0x0809932a` (Fussfuss, cursor (4,0)).

## 2. Hamha item target (`0x08099035`) — the full path to `var132=2`

```
0x08099035: CALL 0x84ad5f5      ; FLAG20=0, FLAG21=1, CALL 0x84b80ef (cutscene/NPC setup)
0x0809903d: CALL 0x84ac58d      ; var19 / SEL dispatch (no TEXT, no spin)
0x08099041: CALL 0x080995c9     ; <-- the TEXT lives here
0x08099044: SETVAR var132=2
0x08099047: JMP 0x0809949d      ; -> main loop
```

Subroutine `0x080995c9`:

```
0x080995c9: CALL 0x84b7c49      ; textbox/face setup
0x080995ce: TEXT ptr 0x0848fd76 ; <-- pc 0x080995cf is the 2nd byte of this op
0x080995d4: op 0x19 bytes 190000
0x080995d7: RET?
```

`FLAG20`/`FLAG21` (set by `0x84ad5f5`) are **not** a text gate: all their writers/readers are
in the `0x084b80xx–0x084b84xx` NPC/cutscene routines (e.g. `BRFLAG flag20 sense=0`,
`BRFLAG flag21 sense=1`), which branch on them for animation sequencing. They do not gate
the TEXT advance.

### The TEXT handler (`0x080027a9`, Capstone, literal-resolved)

The TEXT op's first operand byte is `0x00` (slot 0). The handler is a 3-state machine:

- **State 0** (`[0x03000018]==0`): creates the textbox via fn `0x0800438c` with the fixed
  template at `0x08464e30` (bytes `[0x18]=26, [0x19]=6, [0x1a]=0, [0x1b]=1, [0x1c]=3,
  [0x1d]=2, [0x1e]=0`), sets per-NPC flag at `0x03000604+index`, sets state bytes
  `0x03000018`/`0x0300001d` = 1.
- **State 1**: copies 4 bytes to buffer `0x030005e8`, calls fn `0x08004258`.
- **State ≥2**: polls the textbox "done" byte `[slot_ptr]`, where
  `slot_ptr = [0x030005f0 + slot*4]` (slot 0). When its low byte == 1, sets `0x03000014=5`,
  `0x03000010=0` (advance path) — the TEXT op completes and the VM moves on to
  `SETVAR var132=2`.

The done byte is set by the textbox engine when the player A-advances through the **last**
page. So `var132=2` requires completing the whole dialogue. A pc frozen at `0x080995cf`
with the emulator running means "TEXT op still executing", i.e. the dialogue has not been
fully advanced — it is **not** evidence of a script-level infinite loop.

## 3. The captain's dialogue (`0x0848fd76`) — why 8 presses may not be enough

- 796 bytes to the `0x00` terminator at offset 796; ~494 readable characters (`0x01` = space).
- Control-byte counts in the 796 bytes: `0x0c` ×5, `0x0d` ×2, `0x13` ×5, `0x14` ×11,
  `0x1a` ×1 (header), `0xf4` ×~20 (2-byte codes).
- Textbox template: 3 lines, ~26 chars wide → ~78 chars/page → ~6–7 pages of body text.
- **Page-break candidates:** if `0x0c` is the page break → 5 breaks = **6 pages**;
  if `0x14` is the page break → 11 breaks = **12 pages**. Which byte is the break could not
  be determined statically. If it is 12 pages, 8 presses cannot finish it.
- **2 s-hold press economy:** each page renders by typewriter over ~1–2 s. A 2 s hold's
  keydown edge can be consumed instantly completing the current page's render rather than
  advancing to the next page; with the key still held there is no fresh edge when the page
  finishes, so that hold advances 0 pages. Worst case ≈ 1 page per 2 holds. 8 holds ≈ 4 pages.
- Decoded text (control bytes shown as codes; this is the Sea Captain's wedding-anniversary
  monologue): "You want to know if I'm feelin' blue… Well… I did a [foul?] on the ol'
  wedding anniversary… you know… I just can't face the missis… hhh… I've gotta do somethin'
  nice to make up for it… www… At this rate… I don't even feel like sailin' the [S.S.?]
  missis… Hey… My job… Yep… I'm the proud captain of the ferry… the [S.S.?] missis… But…
  I'm a bad captain… ahhh… ah… I'm in such a mess… Whoa… What in tarnation… You say the
  missis is in a bit of a [foul?]… Yeah… My brain's land locked… and I pulled a [foul?] on
  my wedding anniversary… I want to do something nice to make my missis happy… Yep… There
  ain't nothin' goin' on here… not even work… Uh… Huh… That's my problem… But you know… I
  don't really feel like sailin' the [S.S.?] missis right now… ahhh… Hem… Hamha… Oh my…
  you must be hard-core fans to seek me all this way… I'll sign a few autographs, so line
  up…" (continues; ~494 readable chars total).
- **Distinguishing test:** press A and watch the text box. If the text content changes
  between presses, it is advancing — keep going. If the text content is **identical** after
  5+ presses and pc is still `0x080995cf`, it is a genuine stall (report back with a
  screenshot of the text box).

## 4. The Fussfuss handler (`0x0809932a`) — the path to `var135=1`

```
0x0809932a: SETWORDVAR var34=104, var35=96, var36=144, var37=96
            SETVAR var225=2, var226=2
            CALL 0x84acc2e   ; spin-waits on var225/var226 (animation counters, OP05 yield)
            CALL 0x84afa3e   ; NATIVE 0x8049ed1, SEL=VAR96
            CALL 0x84ac58d   ; var19 / SEL dispatch
            CALL 0x080996a8  ; CALL 0x84b7c49; TEXT ptr 0x0848ff29; op 0x19  (short)
            CALL 0x080996b7  ; CALL 0x84b7c49; TEXT ptr 0x0848ff55; op 0x19  (short)
            CALL 0x08099550  ; SETWORDVAR var44 sequence, no TEXT
0x08099364: SETVAR var132=3
0x08099368: SETVAR var135=1
0x0809936c: SETVAR var137=3
0x08099370: FLAG293=1
0x08099374: JMP 0x0809949d
```

No TEXT op in the Fussfuss handler itself; the two TEXT subs (`0x0848ff29`, `0x0848ff55`)
are short lesson dialogues and use the same TEXT mechanism as §2 — advance them with A
presses. There is no other gate on `var135=1` in this handler. The 7-item menu's Fussfuss
item is gated by the pred expression (`0x08099a00`) on FLAG119 (Fussfuss learned), which is
already true — verify live that the 7-item menu shows item 5 as Fussfuss (cursor (4,0)).

## 5. The menu "substitution" — read artifact (and why it does not matter)

- The parent's menu-read script reads `u32` at `[0x030007b0 + i*12]` (i=0..5) and got
  `[1,2,3,4,5,0]`.
- The menu builder (`0x080084dc`) fills `[0x030007b0 + counter*12]` with
  `(ROM item index + 1)` — the first u32 of each 12-byte entry is the menu **position**
  (1-based), not the word id. It also writes a flag bit at `[+4]` and zeroes unused entries
  (indices 5–8). For a 5-item menu with all items included, the `[+0]` values are
  necessarily `[1,2,3,4,5]` — exactly what was read. The read contains no word-id
  information.
- The ROM items table at `0x080999f8` is `01 02 03 04 0a` = `[1,2,3,4,10]`; the 5th item
  **is Lookie (word 10)**, as the census says. The pred expression (`0x084aab54`) is
  evaluated by a recursive bytecode evaluator (`0x0800810c`, u16 stream, operators ==, >=,
  <, +, -, &&, ||, !) per item; it included all 5 items (builder counter reached 5).
- **Conflicting data point (flagged, not resolved):** the earlier Fussfuss-menu read
  `[1,2,3,4,44,0]` (44 = Tuggie at position 5, matching the route trace) suggests `[+0]`
  *can* hold a word id in some menu path — the builder's second phase (past `0x080085a4`,
  not fully disassembled here) or a different MENU-handler call site may overwrite `[+0]`
  with word ids. If `[+0]` is the word id here, the 5th item really is word 5 (Smoochie).
- **It does not matter for this task:** item 1 is Hamha (word 1) under either reading, the
  Hamha SWITCH target is chosen by cursor position (0,0) → `0x08099035`, and the Snorklie
  path never picks item 5 in the 5-item menu (the Fussfuss pick is in the 7-item menu).
  Do not spend live time on the 5th item.

## 6. Exact live instructions

Starting point: FLAG287 checkpoint (`sandy-44-flag287-done-2026-11-10.State`, 4/4).
Re-enter 4/15 via SEL-11 → Digdig (proven twice). In 4/15:

1. **Hamha pick.** Stand on a SEL-5 tile — `(x=20,y=13)` or `(x=24,y=17)` — X-press (2 s
   hold) → 5-item menu at pc `0x08098ed9`, mode 2, cursor (0,0). Select item 1 Hamha with
   a 2 s A hold. pc goes to `0x080995cf` (captain's dialogue).
2. **Advance the dialogue — use SHORT taps, not 2 s holds.** Press A with a short tap
   (~0.3–0.5 s), wait ~1 s for the page to render, tap again. Repeat. After every ~5 taps,
   screenshot the text box: **the text must change between taps** (new page). Keep going
   for up to ~25 taps total. (If short taps do not change the text after 3 taps, switch to
   2 s holds — the two rhythms cover both press-economy failure modes.)
3. **Stop as soon as the text box disappears.** Do not keep pressing blindly: extra A
   presses after the dialogue completes would re-trigger SEL-5 and could re-select Hamha
   in the 7-item menu.
4. **Verify `var132=2`.** One-shot read: `var132` byte at `0x02003A14` should read 2.
   (Also expect pc back in the 4/15 main loop, Hamtaro in free roam.)
5. **Fussfuss pick.** X-press again on the same SEL-5 tile → 7-item menu at `0x08098efd`.
   Confirm the menu items read shows Fussfuss at position 5. Navigate Down 4× (0.15 s
   taps) to cursor (4,0), select with a 2 s A hold → handler `0x0809932a`. Advance the
   two short TEXT dialogues (`0x0848ff29`, `0x0848ff55`) with A presses (same short-tap
   rhythm).
6. **Verify `var135=1`.** One-shot read: `var135` byte `0x02003A17` = 1; `var132`
   `0x02003A14` = 3; `var137` `0x02003A19` = 3; FLAG293 = 1 (byte `0x03002194` mask `0x20`).
   Then save checkpoint (QS4 + named backup, md5-verify) and update `current_state.txt`.

### If the dialogue genuinely will not advance

If after ~25 presses the text box content is **identical** in screenshots and pc is still
`0x080995cf`, stop pressing and report back (do not re-try the pick). The fallback is
injection: one-shot write `var132 = 2` to byte `0x02003A14`. This is safe because the
SEL-5 handler branches on `var132>=2` (→ 7-item menu at `0x08098efd`) and the Fussfuss
handler sets `var132=3` unconditionally — it never re-checks `var132==2`. After injecting,
do step 5–6 above. (The injection skips only the captain's monologue; it sets no other
state — `var135`, `var137`, `FLAG293` are all set by the Fussfuss handler itself.)

## Probe files

`sel5_a.py`–`sel5_l.py`, outputs `sel5_*_out.txt` in `~/workspace/hamtaro/`.
Key results: handler branch structure (sel5_a), Hamha target + sub `0x080995c9` (sel5_b/c),
TEXT op bytes + dialogue decode (sel5_d/e), TEXT handler disassembly (sel5_f/g),
opcode dispatch table (sel5_h), menu builder + pred evaluator (sel5_i/j),
FLAG20/FLAG21 census (sel5_k), Fussfuss-handler CALL scan (sel5_l).
