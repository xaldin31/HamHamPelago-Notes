# Hamtast lever re-trace — 2026-11-11

**Task:** static re-trace of whether Hamtast (word 67, learn flag 137) has a
natural route via Panda, the 3 boards, the strap, and the lever/minecart trip.
Static-only (hamtools/g11_lib + capstone ARM disassembly of the one predicate
function). No emulator, no ROM writes, no repo edits. No patch applied or
proposed.

**Verdict: (a) — NATURAL ROUTE EXISTS.**

The guides are right. The lever/minecart trip IS the missing var125 writer
(the 2.8 entry gate sets var125=7), and — the piece the prior trace missed —
the SEL-7 handler's `op 0x22` at `0x08065f95` is a **predicate-gated** jump,
not an unconditional branch to the clear fragment. After the player gives
Panda the boards + strap, the predicate rejects (the player holds none of
them), execution **falls through to the menu with var125==7**, and item 1
(Hamha) reaches the lesson branch, which teaches Hamtast. The bundled 1-byte
patch (`Rom.py`, file offset `0x669d2`, `07 00` → `02 00`) is **UNNECESSARY**
and should not be applied — it would teach Hamtast at var125==2, bypassing
the intended boards/strap/lever gating entirely.

**The prior trace's error (hamtast_retrace_2026-11-10.md):** it read
`0x08065f95` as `BR -> 0x08065fc4 (clear fragment)`, concluding the menu opens
only when var125==2. The raw bytes are `22 20 75 06 08 c4 5f 06 08` —
op `0x22`, item pointer `0x08067520`, target `0x08065fc4`. Per the kb
(`kb/event_scripts.md:336`), op `0x22` is "ptr item, ptr target; jump if
menu-item predicate `0x0800810c` accepts item". It jumps to the clear fragment
only when the predicate accepts; otherwise it falls through to the menu at
`0x08065f9e`. The menu gate is therefore **var125==2 OR predicate-rejects**,
not var125==2 alone.

---

## 1. The natural route, step by step (all traced)

| Step | What the player does | What the code does | Addresses |
|---|---|---|---|
| 0 | Obtain 3 boards + strap | FLAG166/167/168=1 (boards); FLAG165=1 + FLAG472=1 (strap) | §5 |
| 1 | First approach to Panda in 2.14 | var125 cutscene (SEL-6/9/10 shared fragment `0x08065fec` → cutscene `0x08066781`): SETVAR var125=1 `@0x08066798`; fragment `0x08066980`: SETVAR var125=2 `@0x080669a2`, RELOAD 20 | `0x08065fec`, `0x08066781`, `0x08066980` |
| 2 | Talk to Panda, pick Hamha ("Hamha him") | SEL-7 handler `0x08065f87`: var125==2 → menu `0x08065fa3` (items [1,2,3,4], all predicates TRUE). Item 1 → handler `0x080660f6` → lesson sub `0x080669a8` → var125≠7 → "not ready" TEXTs → SETVAR var125=3 `@0x08066a08` | `0x08065f87`, `0x08065fa3`, `0x080660f6`, `0x080669a8`, `0x08066a08` |
| 3 | Talk to Panda again ("give him the stuff") | var125==3 (≠2) → op `0x22` tests (FLAG165 OR FLAG166 OR FLAG167 OR FLAG168) — all set → ACCEPT → jump `0x08065fc4` → CALL clear fragment `0x08066b19`. Board/strap dialogues → clear sub `0x08066c07`: FLAG166/167/168=0, FLAG165=0, FLAG472=1, FLAG723=1 | `0x08065f95`, `0x08065fc4`, `0x08066b19`, `0x08066c07` |
| 4 | Go DOWN, ride the minecart to the cave entrance ("the lever trip") | 2.8 entry setup `0x0805f6d9` CALLs gate `0x08066c54`: FLAG472==1 AND FLAG165==0 → TEXTs `0x8477219`/`0x8477247` ("You hear Panda's voice calling from far away… Heyhoo… The bridge repairs… are complete…") → SETVAR var125=7 `@0x08066c88` | `0x0805f6d9`, `0x08066c54`, `0x08066c88` |
| 5 | Go BACK UP to Panda, talk to him | var125==7 (≠2) → op `0x22` tests (FLAG165 OR FLAG166 OR FLAG167 OR FLAG168) — **all clear (0)** → REJECT → fall through to menu `0x08065f9e` → MENU `0x08065fa3`. **The menu opens with var125==7.** | `0x08065f95`, `0x08065f9e`, `0x08065fa3` |
| 6 | Pick Hamha ("use Hamha") | Item-1 handler `0x080660f6` → CALL lesson sub `0x080669a8` → BR var125==7 `@0x080669ce` → LESSON BRANCH `0x08066a74`: TEXT `0x8477348` ("Hey! Check it out! I'm all finished with the bridge repairs!") → SETVAR var118=67 `@0x08066a9f` → CALL lesson routine `0x080d01c4` → **FLAG137=1 (Hamtast learned)** → SETVAR var125=8 `@0x08066af6` | `0x080660f6`, `0x08066113`, `0x080669a8`, `0x080669ce`, `0x08066a74`, `0x08066a9f`, `0x08066af6` |

Every step in the guides maps to traced code. The contradiction that drove
the prior "UNLEARNABLE" verdict (menu needs var125==2, lesson needs
var125==7) dissolves: the menu is not gated on var125==2 alone, and the
lever trip legitimately moves var125 2→7 via the 2.8 gate.

## 2. SEL → handler table (Panda / lever sequence, room 2.14 + 2.8)

### Room 2.14 (Sunny Peak, Panda's bridge) — entry + main loop

| SEL / trigger | Handler | Address | Notes |
|---|---|---|---|
| entry | entry flow | `0x08065c60` | CALL `0x08066dfa` (FLAG724/var125), CALL `0x08066ea5` (flag391/var125 gate), OP41 → VAR96; VAR96==0 → SEL dispatch `0x08065c99`; VAR96 SWITCH `0x08065c83` (n=5; VAR96==2 → `0x08065d0c`, entry lesson branch) |
| entry, VAR96==2 | entry lesson branch | `0x08065d0c` | NATIVE `0x0804cef4`, NATIVE `0x08018730`, FLAG234=1, CALL `0x08066dba` (guard: FLAG234, FLAG391, var125>=1), CALL `0x080d01c4` (lesson routine — teaches **var118**, see §7), CALL `0x08066ecd`. Cannot teach Hamtast on its own (var118≠67). |
| SEL 1–10 | SEL dispatch | `0x08065c99` | SWITCH n=10: targets `[0x08065e6b, 0x08065e17, 0x08065d54, 0x08065ef3, 0x08065eb7, 0x08065fce, 0x08065f87, 0x08065e91, 0x08065e23, 0x08065fdd]`. SEL-7 → target[6] = `0x08065f87`. SEL-6/9/10 → shared fragment `0x08065fce` / `0x08065fdd` / `0x08065e23` (var125 cutscene path). |
| SEL 6 / 9 / 10 | shared fragment | `0x08065fec` | CALLs var125 cutscene `0x08066781` (var125 0→1) → fragment `0x08066980` (var125 1→2, RELOAD 20). |
| SEL 7 (Panda, ent 28) | SEL-7 handler | `0x08065f87` | SETVAR var18=16; BR var125==2 → `0x08065f9e` (menu); else op `0x22` (item `@0x08067520`, target `0x08065fc4` = clear fragment). **Predicate-reject falls through to the menu.** |
| SEL-7 menu | 4-item menu | `0x08065fa3` | MENU count=4, items [1,2,3,4] (u8 IDs `@0x084aab26`), predicates `@0x084aab54` = `0x1a00` (TRUE) ×4 — all items always shown, including Hamha (item 1). |
| SEL-7 menu item 1 (Hamha) | item-1 handler | `0x080660f6` | CALL `0x084ad5f5`; BR var125>=7 → `0x08066108`; NATIVE `0x080187e5`; CALL `0x084ac149`; **CALL lesson sub `0x080669a8` `@0x08066113`** (sole caller, re-verified by raw scan `1e a8 69 06 08` — exactly 1 hit ROM-wide); BR var125>=7 → `0x08066140`, else PLACE ent 15 hide → loop. |
| SEL-7 menu item 2 | item-2 handler | `0x080661a7` | CALL `0x084ad781`; BR var125>=7 → `0x080661c9`; TEXT `0x847709b` ("It smells like glue, nails, wood putty…") / >=7 TEXT `0x8477463`; JMP loop. |
| SEL-7 menu item 3 | item-3 handler | `0x08066229` | BR var125>=7 → `0x08066292`; TEXT `0x84770dc` ("…Stop it."); PLACE ent 15 hide. |
| SEL-7 menu item 4 | item-4 handler | `0x080662fc` | BR var125<7 → `0x080662be` (CALL `0x084ae8c1`, JMP loop); >=7 path PLACE ent 15, TEXT `0x84774ac` ("…my latest masterpiece…"). |
| (any) var125≠2 + predicate accepts | clear-fragment entry | `0x08065fc4` | CALL clear fragment `0x08066b19`; JMP `0x08065c6a` (main loop). Sole caller of `0x08066b19` (raw scan `1e 19 6b 06 08` — exactly 1 hit). |
| — | lesson sub | `0x080669a8` | CALL `0x084b3fe5` (trivial wrapper → `0x084b80c0`); NATIVE `0x08020769` (=`0x08020768`, conditional-jump helper per kb); BR var125==7 `@0x080669ce` → lesson branch `0x08066a74`; else "not ready" (TEXTs `0x8476c25`/`0x8476d40`/`0x8476e50`, SETVAR var125=3 `@0x08066a08`, RETURN). Lesson branch `0x08066a74`: TEXT `0x8477348`, SETVAR var118=67 `@0x08066a9f`, CALL `0x080d01c4`, SETVAR var125=8 `@0x08066af6`. |
| — | clear fragment (board/strap giving) | `0x08066b19` | CALL `0x084ac917`, CALL `0x084b3fe5`; BRFLAG flag165 → strap path `0x08066b68`; BR var125==5 → `0x08066b50`; else generic. All paths CALL clear sub `0x08066c07` (4 call sites in the fragment: `0x08066b46`, `0x08066b5e`, `0x08066b7f`, `0x08066b9c`), then JMP `0x08066ba1`; join BR var125==6 → `0x08066bd8`; tail CALLs stub `0x08066da0` (PLACE ent 15 at (0,0) = hide) + END. No path calls the lesson sub. |
| — | clear sub | `0x08066c07` | FLAG166=0 `@0x08066c0f`, FLAG167=0 `@0x08066c20`, FLAG168=0 `@0x08066c31`, FLAG165=0 `@0x08066c42`, FLAG472=1 `@0x08066c46`, FLAG723=1 `@0x08066c4a`. |
| — | var125 cutscene | `0x08066781` | OP35; SETVAR var18=19, var416=3, **var125=1 `@0x08066798`**; CALL `0x084a9ff2`, `0x080d0138`, `0x08066ecd`; RECORDS coll `0x201e2d0` recl_src `0x080674d4`; NATIVE `0x080187e5`; CALL `0x084ac149`; TEXT `0x8476b58` ("Pwah!"). |
| — | fragment (var125 1→2) | `0x08066980` | SETWORDVAR var36=56, var37=144; CALL `0x084aca30`, `0x084ad16f`, `0x084a9fcc`; **SETVAR var125=2 `@0x080669a2`**; RELOAD 20. |
| — | 2.14 entry helper | `0x08066dfa` | BRFLAG flag234 → `0x08066ea4`; FLAG724=0; BR var125>=2 → `0x08066e2c`; BR var125==1 → `0x08066e23`; else SETVAR var416=0. Reads var125; does not write it. |
| — | 2.14 entry gate | `0x08066ea5` | BRFLAG flag391==0 → `0x08066ec4`; BR var125>=1 → `0x08066ec4`; else op `0xb`, op `0xa`, JMP `0x08066eec`. Does not write var125. |

### Room 2.8 (Sunny Peak, minecart / cave entrance) — the "lever trip"

| SEL / trigger | Handler | Address | Notes |
|---|---|---|---|
| entry / setup | 2.8 setup | `0x0805f6d9` | CALL `0x0805f302`; **CALL gate `0x08066c54`**; RET. The gate runs on every 2.8 entry. Sole caller of the gate (raw scan `1e 54 6c 06 08` — exactly 1 hit, `@0x0805f6de`). |
| — | **2.8 gate ("lever trip")** | `0x08066c54` | NATIVE `0x08020769`; BRFLAG flag472==0 → `0x08066c9e` (exit); BRFLAG flag165==1 → `0x08066c9e` (exit); CALL `0x084b1c32`; TEXT `0x8477219` ("You hear Panda's voice calling from far away…"); NATIVE `0x08018835`; TEXT `0x8477247` ("[red]Heyhoo[normal]… The bridge repairs… are complete…"); **SETVAR var125=7 `@0x08066c88`**; RET. Fires iff FLAG472==1 AND FLAG165==0. |
| SEL 3 / 4 / 5 / 6 | Arnie escort movement/cutscene | `0x080602d7` / `0x08060379` / `0x080603ec` / `0x0806046e` | FLAG690=0, word vars 34/35 (movement), flags 251/240, var110/var416 checks. **No var125, FLAG165, or FLAG472 writes.** Not the minecart. |
| SEL 7 | scene switch | `0x08060538` | SEL=VAR110, SWITCH n=3, RELOAD 8. Not the minecart. |
| SEL 8 | movement | `0x08060605` | FLAG690=0, FLAG724 check. No var125 write. |
| SEL 14 | shop | `0x0805f93a` | Sells the rust-remover item ("works like a dream on rusted mining cars", TEXT `0x8474755`; "You got [v2][f6 05]!" `0x84749a7`). Sets shop flags 684/685/686/707/708. This is the mining-car item source. |

The minecart ride itself is a movement/cutscene with no dialogue and no
var/flag writes in any 2.8 handler; the state change on the trip down is
entirely the 2.8 entry gate (var125=7). No 2.8 TEXT mentions cart/mine/rope/
bridge/panda/lever (0 hits in `0x0805f600..0x08060800`); the "lever" is the
minecart, and the shop's "rusted mining cars" line is the only in-ROM
"mining car" reference outside the guides.

## 3. The predicate, decoded at ARM level (the crux)

Op `0x22` calls the menu-item predicate `0x0800810c`. Disassembled with
capstone (Thumb). It is a **bytecode expression evaluator** over a list of
u16 tokens at the item pointer, with a global read cursor at `0x03000798`
(literal pool `@0x08008154` = `0x03000798`).

Token format (u16 LE): **type** = bits 13–15, **operator** = bits 9–12,
**operand** = bits 0–8 (mask `0x1ff`, literal pool `@0x08008158` =
`0x000001ff`). The operand value is read by helper `0x0800824c`
(type → value): **type 1** (`r1` = `0x2000`) = **FLAG read** —
byte `base + (flag>>3)`, bit `flag&7` (base from literal pool = the flag
array `0x03002170`).

Operators (r6 = operator<<9): `0` = sequence (evaluate next, loop);
`0x0400` (op 2) = **AND** (1 iff current≠0 AND next≠0);
`0x0600` (op 3) = **OR** (1 iff current≠0 OR next≠0 — short-circuits TRUE);
`0x0a00` (op 5) = ADD; `0x0c00` (op 6) = SUB; `0x0e00` (op 7) = LESS-THAN;
`0x1000` (op 8) = EQUAL; `0x1200` (op 9) = GREATER-EQUAL;
`0x1a00` (op 13) = constant TRUE; `0x1c00` (op 14) = constant FALSE;
`0x1e00` (op 15) = end / return current value.

Item `@0x08067520` (SEL-7 handler's op `0x22`), bytes
`a5 26 a6 26 a7 26 a8 3e 00 00 …`, decodes as tokens:

| token | raw | type | op | operand | meaning |
|---|---|---|---|---|---|
| 0 | `0x26a5` | 1 (flag) | 3 (OR) | 165 | FLAG165 (strap) OR … |
| 1 | `0x26a6` | 1 (flag) | 3 (OR) | 166 | FLAG166 (board 1) OR … |
| 2 | `0x26a7` | 1 (flag) | 3 (OR) | 167 | FLAG167 (board 2) OR … |
| 3 | `0x3ea8` | 1 (flag) | 15 (end) | 168 | FLAG168 (board 3) |

So the SEL-7 predicate is **FLAG165 OR FLAG166 OR FLAG167 OR FLAG168** —
accepts iff the player holds the strap or any board (i.e. has something to
give Panda); rejects iff the player holds none of them. Item `@0x08067522`
(clear fragment's op `0x22`, 2 bytes later in the same list) is
**FLAG166 OR FLAG167 OR FLAG168** — accepts iff the player holds any board,
which selects the "Now I can make some repairs" strap dialogue
(`0x84772a0`) over the plain "Thank you kindly" (`0x8477274`).

Consequence: after the clear sub (FLAG165/166/167/168 all 0), the SEL-7
predicate **must** reject, so execution falls through to the menu. This
holds for either OR or AND semantics — the clear sub zeroes every flag in
the list. The OR reading is what the ARM code implements, and it is also
the better game logic (the giving dialogue triggers whenever you have
anything to give, not only when you have everything).

## 4. var125 census + lifecycle (re-verified)

**SETVAR var125 census, raw scan `2d 7d 00` (ROM-wide): exactly 5 sites,
unchanged.** No new writer on the lever path. No op `0x2f` var125 writes
(0 hits `2f 7d 00`), no op `0x2e` word-var writes (0 hits `2e 7d 00` —
word vars live at `0x0201d0b0`, separate from byte vars at `0x02003990`),
no op `0x23` / `0x2c` var125 writes (0 hits `23 7d 00`, `2c 7d 00`).

| var125 | Meaning | Set by | Address |
|---|---|---|---|
| 0 | bridge quest not started | (initial) | — |
| 1 | cutscene done | var125 cutscene | `0x08066798` |
| 2 | menu available | fragment | `0x080669a2` |
| 3 | "not ready" (Hamha before bridge done) | lesson sub | `0x08066a08` |
| 7 | bridge complete | **2.8 gate (the lever trip)** | `0x08066c88` |
| 8 | Hamtast learned | lesson sub (post-lesson) | `0x08066af6` |
| 5, 6 | **tested but no writer — dead code** | — | tested `@0x08066b2e` (`30 00 7d 00 05 00 50 6b 06 08`), `@0x0806
...[truncated 14050 chars]