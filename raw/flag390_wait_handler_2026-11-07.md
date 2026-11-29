# FLAG390 Wait Handler — Deep Static Trace (2026-11-07)

**Task:** determine EXACTLY which word(s) in the Wild Woods 6/14 SEL=7 menu can trigger the FLAG390 subroutine, and whether Snorklie is the unique trigger.

**Work directory:** `~/workspace/hamtaro/`. **Static only** — no emulator, no BizHawk, no repo files touched. Base ROM `base-rom/HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3, SHA1 `2525cc23524068dfb3a2b4e0ce7b736f95023e82`).

**Probes:** `fh_a.py` … `fh_j.py` in `~/workspace/hamtaro/` (see §8).

---

## 1. Verdict — the premise is reversed, and the subroutine is unreachable by script

**Snorklie is NOT the trigger. Snorklie does not enter the wait handler at all.**

| Word | Menu pos | Branch start | Enters wait handler (0x080c0a72)? | Reaches FLAG390 sub? |
|---|---|---|---|---|
| Heyhoo (48) | 5 | 0x080c0709 | No — JMP main loop | No |
| Lookie (10) | 7 | 0x080c07ec | No — JMP main loop | No |
| **Snorklie (21)** | 9 | 0x080c08cd | **No — JMP main loop at 0x080c09d0** | **No** |
| **Hamscope (41)** | 11 | 0x080c09d5 | **Yes — falls through at 0x080c0a6d → 0x080c0a72** | **No (by script flow)** |

**Hamscope is the ONLY word whose branch flows into the wait handler.** The task's hypothesis H3 (Snorklie is the unique trigger) is reversed: Snorklie's branch terminates at the main loop one instruction before Hamscope's branch begins, and Hamscope's branch is the one that falls through into the wait handler.

**But even Hamscope cannot trigger FLAG390 by script flow.** The wait handler's two exits both bypass the dispatcher: the FLAG672 path ends in END/RET, the FLAG688 path JMPs to 0x080c0cf9 and then to the main loop. The BR `var197==1 → FLAG390 sub` at **0x080c0b5f** sits in a region **no script edge reaches** — zero u32 references to it anywhere in the ROM, and the walker's DFS from the 6/14 main loop (1612 commands, `follow_calls=True`) never visits it or the FLAG390 subroutine.

**Net: FLAG390 is unreachable by script from ANY word in the 6/14 SEL=7 menu.** The FLAG390 subroutine is effectively dead code as far as script reachability goes, unless the wait-spin native redirects the script PC (H4 — see §6; not supported by the native's disassembly).

**Implication for the re-scope (user decision 2026-11-07 11:37 EST):** FLAG390/defeat_spat verification must not depend on the wait handler or on selecting any word in the 6/14 menu. Hamscope's lesson site (6/13 SEL=12/13/14) is itself unreachable, so even the Hamscope → wait-handler path cannot be tested live in this save — and even if it could, it would not set FLAG390.

---

## 2. The 6/14 SEL=7 menu and the four word branches

Menu at **0x080c064c** (the pc reads `0x080c064d` while the menu is up — that is op+1, not the opcode address). MENU op 0x24, count=12, items `[1,2,3,4,48,0,10,0,21,0,41,0]`, items table `0x080c1393`, predicate `0x080c13a8`. SWITCH n=12 at **0x080c0656**.

| SWITCH item | Word | Target | What the branch does |
|---|---|---|---|
| 1 | Hamha (1) | 0x080c0571 | (not traced — filler word) |
| 2 | Hif-hif (2) | 0x080c0580 | (not traced — filler word) |
| 3 | Tack-Q (3) | 0x080c058f | (not traced — filler word) |
| 4 | Digdig (4) | 0x080c05da | (not traced — filler word) |
| **5** | **Heyhoo (48)** | **0x080c0709** | Sets **FLAG412=1** (0x080c071b) and **FLAG436=1** (0x080c07bb) — the Forked Branch chain. Ends JMP main loop. **Does NOT enter the wait handler.** Matches live test. |
| 6 | (empty) | 0x080c05e9 | — |
| **7** | **Lookie (10)** | **0x080c07ec** | Beehive dialogue only. Ends JMP main loop. **Does NOT enter the wait handler.** Matches live test (FLAG390=0, FLAG413=0). |
| 8 | (empty) | 0x080c05e9 | — |
| **9** | **Snorklie (21)** | **0x080c08cd** | 42 cmds, `0x080c08cd`–`0x080c09d0`. Ends **JMP 0x080c0036** (main loop) at **0x080c09d0** (raw bytes `0c 36 00 0c 08`). **Does NOT enter the wait handler.** It stops one instruction short of Hamscope's branch start (0x080c09d5). |
| 10 | (empty) | 0x080c05e9 | — |
| **11** | **Hamscope (41)** | **0x080c09d5** | 52 cmds, `0x080c09d5`–`0x080c0a72`. Falls through into the wait handler. **DOES enter the wait handler.** |
| 12 | (empty) | 0x080c05e9 | — |

### Snorklie branch detail (0x080c08cd, probe `fh_b.py`/`fh_c.py`/`fh_h.py`)
`0x080c08cd` BR var19==3 → `0x080c08f0`; SETWORDVAR var34=184, var35=104, var36=224, var37=104; CALL `0x084acddc`; `0x080c08f0` CALL `0x080be412`; CALL `0x084af184`; BR var19==3 → `0x080c090e`; CALL `0x084ac4ce`; JMP `0x080c091a`; `0x080c091a` SETWORDVAR var38=128, var39=160; CALL `0x080c10f5`; … BR var19==3 → `0x080c0982`; … `0x080c09b2` BR var19==3 → `0x080c09c7`; `0x080c09c2` JMP `0x080c09cd`; **`0x080c09d0` JMP `0x080c0036`** (main loop). Every BR outcome in this branch converges on the main-loop JMP. No path enters the wait handler.

### Hamscope branch detail (0x080c09d5, probe `fh_b.py`/`fh_c.py`/`fh_h.py`)
`0x080c09d5` BR var19==3 → `0x080c09fd`; SETWORDVAR var34=184, var35=104, var36=224, var37=104; CALL `0x084acddc`; JMP `0x080c0a1b` (or via `0x080c09fd`: SETWORDVARs, CALL `0x084ac99a`, SETWORDVAR var38=224, var39=104, CALL `0x084acff2`); `0x080c0a1b` op 0x3d; CALL `0x080be412`; CALL `0x084af795`; BR var19==3 → `0x080c0a3b`; op 0x10; JMP `0x080c0a41`; op 0x09 ×3; op 0x10; SETWORDVAR var38=128 (`0x080c0a68`); **SETWORDVAR var39=64 (`0x080c0a6d`, raw bytes `2e 27 00 40 00`)**; **fall-through to wait handler `0x080c0a72`**. Both BR outcomes converge here, so Hamscope ALWAYS reaches the wait handler.

### Method note (important)
DFS with `follow_calls=True` (`fh_d.py`) is **misleading** here: all four branches "reach" the wait handler because they all reach the main loop, which can reach the menu again. Only **linear-flow tracing with the main loop treated as a terminal stop** (`fh_h.py`) discriminates — it shows Snorklie/Heyhoo/Lookie end at the main loop while Hamscope falls through into the wait handler. The same applies to the FLAG390 question: `follow_calls=True` DFS "reaches" the FLAG390 subroutine via the shared main loop, which is not a real flow.

---

## 3. The wait handler (0x080c0a72) — what it actually does

Manual raw-byte decode (probe `fh_f.py`; the hamtools walker IS aligned here):

```
0x080c0a72: CALL 0x080c10f5          (beehive helper: NATIVE 0x08049649)
0x080c0a77: op 0x0f
0x080c0a85: op 0x39
0x080c0a88: op 0x13
0x080c0a8f: FLAG672=0
0x080c0a93: FLAG688=0
0x080c0a97: OP05
0x080c0a98: NATIVE 0x0802db8d        (wait-spin poll — see §6)
0x080c0aa3: BRFLAG flag672 sense=1 -> 0x080c0aba
0x080c0aab: BRFLAG flag688 sense=1 -> 0x080c0ab2
0x080c0aad: JMP 0x080c0a97           (spin loop)
```

It clears FLAG672 and FLAG688, then spins on native `0x0802db8d` until one of them is set.

**FLAG672 path (0x080c0aba):** NATIVE `0x0802dd09`, NATIVE `0x0802ded1`, op 0x28, **END/RET at `0x080c0ace`**. Does NOT reach the dispatcher or the FLAG390 subroutine.

**FLAG688 path (0x080c0ab2):** op 0x3b, **JMP `0x080c0cf9`** → CALL `0x080c112d` (beehive animation routine) → op 0x10 → BR var19==3 → `0x080c0d19` / JMP `0x080c0d1f` → op 0x13 → **JMP `0x080c0036`** (main loop) at `0x080c0d26`. Does NOT reach the dispatcher or the FLAG390 subroutine.

**Neither wait-handler exit reaches the dispatcher BR (0x080c0b5f) or the FLAG390 subroutine (0x080c0d2b) by script flow.**

### How does the wait handler know which word was selected?
**It doesn't.** No word ID is passed to it, and it reads no word-ID var. The dispatch is purely by **code layout**: only Hamscope's branch falls through into the wait handler. The wait handler behaves identically regardless of how it was entered. The dispatch to the FLAG390 subroutine does NOT depend on the word ID — it does not happen by script flow at all.

### Shared beehive routines (called by several branches, not the wait handler)
- `0x080c10f5`: NATIVE `0x08049649`, op 0x0a, op 0x00, op 0x28 (SEL), END/RET. Small beehive sprite helper.
- `0x080c112d`: OP2f ×2, op 0x10, OP05, op 0x3c (wait), op 0x3b, op 0x3e, RET. Beehive animation routine. Neither sets FLAG672/FLAG688 nor leads to the dispatcher.

---

## 4. The dispatcher region and the FLAG390 subroutine

### BR var197==1 → FLAG390 sub (0x080c0b5f)
Raw bytes `30 00 c5 00 01 00 2b 0d 0c 08` = op 0x30, type 0 (byte var), var# 0x00c5 = **197**, value 1, target **0x080c0d2b**. Verified by raw bytes (probe `fh_e.py`).

### The dispatcher region is unreachable by script
- **Zero u32 references** in the whole ROM to `0x080c0a72` (wait handler), `0x080c0b5f` (the BR), `0x080c0acf` (dispatcher start), `0x080c0f67` (FLAG413=1), `0x080c103e` (FLAG390=1) — probe `fh_e.py`.
- The **ONLY** u32 reference to `0x080c0d2b` (FLAG390 subroutine) is at `0x080c0b65` — the BR's own target operand. Nothing CALLs or JMPs to the subroutine except the BR.
- The walker's DFS from the 6/14 main loop (1612 commands, `follow_calls=True`) never visits the dispatcher region or the FLAG390 subroutine (`fh_d.py`).
- The hamtools walker is **misaligned** in the dispatcher region `0x080c0acf`–`0x080c0cf8` (no commands there; decoding from `0x080c0acf` gives garbage). Raw-byte inspection shows the region contains several small checks each ending in JMP `0x080c0cf9` (at 0x080c0b37, 0x080c0b47, 0x080c0b54) — but the region as a whole has no entry point reachable by script. Note the FLAG688 path DOES jump to `0x080c0cf9` (the tail of the region), but from there the flow goes to the main loop, not back into the BR at 0x080c0b5f.

### FLAG390 subroutine (0x080c0d2b) — decoded manually, probe `fh_f.py`
```
0x080c0d2b: SETVAR var197=2          (raw bytes 2d c5 00 02)
0x080c0d2f..: beehive-drop cutscene (TEXTs, PLACE ENTs, animation waits op 0x3c, op 0x10)
...
0x080c0f67: FLAG413=1                (raw bytes 46 9d 01 01; places Red Marble NPC)
...
0x080c103e: FLAG390=1                (raw bytes 46 86 01 01)
0x080c1042: JMP 0x080c0036            (main loop; raw bytes 0c 36 00 0c 08)
```

### Setter census (probe `fh_j.py`, raw-byte pattern scan, op 0x46)
- **FLAG390=1: exactly ONE site ROM-wide — 0x080c103e.** FLAG390=0: **zero sites** (never cleared).
- **FLAG413=1: exactly ONE site — 0x080c0f67** (inside the FLAG390 subroutine). FLAG413=0: one site, 0x080c1076 (a separate routine after the subroutine; TEXT then JMP main loop).
- **FLAG412=1: exactly ONE site — 0x080c071b** (Heyhoo branch). Confirms Heyhoo sets FLAG412.
- **FLAG436=1: exactly ONE site — 0x080c07bb** (Heyhoo branch).
- **FLAG672=1: 3 sites — 0x08056cc6, 0x0809a92c, 0x080c7d75** (other scenes, not 6/14). FLAG672=0: 9 sites including 0x080c0a8f (wait handler).
- **FLAG688=1: 3 sites — 0x08060832, 0x08083790, 0x080a375f** (other scenes, not 6/14). FLAG688=0: 8 sites including 0x080c0a93 (wait handler).

So the ONLY code that can set FLAG390 is the subroutine at 0x080c0d2b, and the ONLY script edge into it is the BR at 0x080c0b5f, which itself has no incoming script edge.

---

## 5. State dependencies

### VAR197 gate (the BR's condition)
SETVAR var197 sites (probe `fh_j.py`):
- `=1` at **0x080b9cf9** (6/9 wedding) — gate **open** (subroutine not yet run).
- `=2` at **0x080c0d2b** (FLAG390 subroutine entry) — subroutine ran.
- `=3` at **0x080c0395** (6/14 entry setup) — but **only if VAR197==2 on entry**: the setup routine at 0x080c0386 is `BR var197==2 -> 0x080c0395; JMP 0x080c0399`. So VAR197=3 is the "confirmation signal" set on the next 6/14 entry after the subroutine ran.

In the current save VAR197=1 (live), so **the gate is open — IF the BR were reached. It is not reached.** The block is reachability of the BR, not the gate value.

### Other state
- The wait handler does **NOT** check FLAG413 or VAR197 before spinning. It only clears FLAG672/FLAG688 and waits for one to be set.
- FLAG672/FLAG688 are set by code in **other scenes** (the three sites each, above), not by the 6/14 menu or the wait handler. The wait handler is waiting on an event/animation that is driven elsewhere (the beehive drop), not on a word selection.
- FLAG412 (Forked Branch) and FLAG436 are set only by Heyhoo's branch — they are irrelevant to FLAG390.
- **Beehive/Red Marble state:** FLAG413=1 (Red Marble placed) is set only inside the FLAG390 subroutine itself, so it cannot be a precondition for entering the subroutine — it is a consequence of it.

---

## 6. The wait-spin native 0x0802db8d (H4 — does it redirect the PC?)

Native pointers in this engine have bit 0 set for Thumb; the code is at the even address **0x0802db8c**. Disassembling the odd address gives garbage (probe `fh_i.py` as written); disassembling the even address gives a clean function (probe run this session, inline Capstone Thumb).

```
0x0802db8c: push {r4, r5, lr}
0x0802db8e: movs r0, #0
0x0802db90: bl   #0x08049858
0x0802db94: ldr  r0, [pc, #0xc0]     (state pointer)
0x0802db96: ldrh r1, [r0]
0x0802db98: movs r0, #0xf0; ands r0, r1
... reads entity/animation state, masks bits, compares against
    thresholds (8, 0xf000, 0xcf, 0x7f), updates entity positions
    (str [r0, #0x18]), returns a status
```

It is a **state poll** (reads entity/animation state, compares against thresholds, updates entity positions). It does **not** write to the script PC (`0x03002c50`) and does not set FLAG672/FLAG688 in the portion disassembled (70+ instructions). **H4 (the native sets the PC to the dispatcher) is NOT supported by the native's disassembly.** The native cannot redirect the script to the dispatcher; the script engine controls the PC, and the script's own branches never go there.

(Caveat: only the first ~70 instructions of the native were disassembled. A full trace of the native would be needed to rule out a PC write with absolute certainty, but the native's evident role — a per-frame animation/state poll returning a status the script then branches on — makes a PC redirect implausible.)

---

## 7. Answers to the task's questions

1. **Which words enter the wait handler?** Only **Hamscope** (fall-through). Heyhoo, Lookie, and Snorklie all end with JMP to the main loop. Snorklie's branch is the immediate predecessor of Hamscope's in the code layout, and it terminates at `0x080c09d0` — one instruction before Hamscope's branch start.
2. **Does the wait handler dispatch on the word ID?** No. No word ID is passed or read. The dispatch is by code layout only. The wait handler behaves identically regardless of which word entered it (and only Hamscope can enter it).
3. **Does any word reach the FLAG390 subroutine?** **No.** The wait handler's exits bypass the dispatcher, and the dispatcher's only entry (the BR at 0x080c0b5f) has no incoming script edge. FLAG390=1 has exactly one site (0x080c0d2b's subroutine), and that subroutine is unreachable by script.
4. **State dependencies:** VAR197==1 is the gate value and it IS open in the current save — but the gate is never evaluated because the BR is never reached. FLAG412/FLAG436 (Heyhoo) are unrelated. FLAG672/FLAG688 are set by other scenes, not by the menu. FLAG413 is a consequence of the subroutine, not a precondition.
5. **Verdict: Snorklie is NOT the unique trigger — it is not a trigger at all. Hamscope is the only word that enters the wait handler, but even Hamscope cannot trigger FLAG390 by script flow.** If Hamscope could be learned (its lesson site, 6/13 SEL=12/13/14, is unreachable per `lesson613_2026-11-06.md`), selecting it would run the wait handler — and the wait handler would spin and exit without setting FLAG390. The Sandy Bay chain (Tuggie → Snorklie) is therefore **not** a path to testing FLAG390 either, because Snorklie does not enter the wait handler. There is currently **no known script path to set FLAG390** in this lineage.

---

## 8. Probes (in `~/workspace/hamtaro/`)

| Probe | What it does |
|---|---|
| `fh_a.py` | Menu handler decode (first attempt used wrong address 0x080c064d) |
| `fh_b.py` | Each item branch linear decode |
| `fh_c.py` | Snorklie/Hamscope continuations |
| `fh_d.py` | DFS `follow_calls=True` — **misleading** (false reachability via main loop) |
| `fh_e.py` | Walker membership + u32 ref scan + raw bytes at key addresses |
| `fh_f.py` | Manual raw-byte linear decoder + CLI (`python3 fh_f.py <addr> <n>`) |
| `fh_g.py` | DFS `follow_calls=False`, no stop — all branches identical 326 cmds (artifact) |
| `fh_h.py` | **Decisive probe:** linear flow with main loop `0x080c0036` as terminal stop |
| `fh_i.py` | Capstone Thumb disassembly of natives `0x0802db8d`, `0x0802dd09`, `0x0802ded1` (note: must disassemble the even address — pointers have Thumb bit set) |
| `fh_j.py` | Raw-byte setter census: FLAG672/688/413/390/412/436 and SETVAR var197/var198 sites |

## 9. Key addresses

| Item | Address |
|---|---|
| 6/14 SEL=7 MENU | 0x080c064c (pc reads 0x080c064d while up) |
| MENU SWITCH n=12 | 0x080c0656 |
| Heyhoo branch | 0x080c0709 (FLAG412=1 at 0x080c071b, FLAG436=1 at 0x080c07bb, JMP main loop) |
| Lookie branch | 0x080c07ec (beehive dialogue, JMP main loop) |
| Snorklie branch | 0x080c08cd (ends JMP main loop at 0x080c09d0) |
| Hamscope branch | 0x080c09d5 (falls through to wait handler) |
| Wait handler | 0x080c0a72 (CALL 0x080c10f5, FLAG672=0, FLAG688=0, NATIVE 0x0802db8d, spin loop 0x080c0a97–0x080c0aad) |
| FLAG672 path | 0x080c0aba (NATIVE 0x0802dd09, NATIVE 0x0802ded1, END 0x080c0ace) |
| FLAG688 path | 0x080c0ab2 (JMP 0x080c0cf9 → CALL 0x080c112d → JMP main loop 0x080c0d26) |
| BR var197==1 → FLAG390 sub | 0x080c0b5f (raw bytes `30 00 c5 00 01 00 2b 0d 0c 08`) |
| Dispatcher region (no script edge) | 0x080c0acf–0x080c0cf9 |
| FLAG390 subroutine | 0x080c0d2b (SETVAR var197=2; FLAG413=1 at 0x080c0f67; FLAG390=1 at 0x080c103e; JMP main loop 0x080c1042) |
| Main loop (6/14) | 0x080c0036 |
| Beehive routines called | 0x080c10f5, 0x080c112d |
| Wait-spin native (code) | 0x0802db8c (pointer 0x0802db8d, Thumb bit set) |
| 6/14 entry setup (VAR197=3) | 0x080c0386 (BR var197==2 → 0x080c0395) |
| VAR197 writers | =1 at 0x080b9cf9 (wedding); =2 at 0x080c0d2b; =3 at 0x080c0395 |
