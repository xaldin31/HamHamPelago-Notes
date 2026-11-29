# Jar 1 FLAG175 gating — why the first live attempt read FLAG175=0

Date: 2026-11-08. Method: hamtools (`events.walk`, raw-byte parse) +
selective Ghidra make-func/decompile only (never full auto-analysis or
Gradle). No emulator, ROM, repo, or savestate touched. Base ROM MD5
`42cca53c94c0bb8e5146631945bf0cd9` (local testing only).

## Verdict (up front)

**The FLAG175 set at 0x080874d9 is UNCONDITIONAL.** The only test on the
Digdig path is `FLAG175==1 → skip` (already picked up); with FLAG175==0
the flow falls through, calls the shared pickup fragment, returns, and
executes `FLAG175=1, FLAG302=1, FLAG316=1` before showing "You got a
jar". There is no var gate, no counter gate, no word prerequisite, and no
other flag gate on this path. **FLAG175 can be — and now has been — set
live from (32,28) + Digdig.** The project driver captured Jar 1 live
2026-11-08 ~15:12 EST: FLAG175=1, FLAG302=1, FLAG316=1, FLAG176=1,
checkpoint `sandy-42-jar1-done-2026-11-08.State` md5 `f610daef`
(`current_state.txt`).

The first attempt's "You got a jar" + FLAG175=0 read (2026-11-08 ~15:00
EST, pc 0x080874f7) is **inconsistent with the code**: the pc proves the
flow reached the TEXT at 0x080874f6, which is only reachable by passing
through the set at 0x080874d9 (no other entry exists — zero referrers to
any address in 0x080874d9..0x080874f6). The set must have executed. The
leading explanation is a **stale/misloaded Lua flag read** in that
session (documented console load failures at the time — notably
`read_jar_extra.lua` produced no output file at all), not a code gate.
See §6 for the full reasoning and the one read that would have settled
it (FLAG302/316, which was never successfully captured for the first
attempt).

Two corrections from the driver run that bear on this trace (MEMORY.md,
2026-11-08 ~15:12 EST): (a) the Jar 1 tile's live attr value is **000d,
not 040d** — the live scans searching for 04xx missed it; SEL is still
13 and the handler is unchanged. (b) **FLAG10–13 are live
direction-button flags** (10=Right, 11=Left, 12=Up, 13=Down), NOT
persistent gates — the earlier "FLAG11-gated exit" framing is wrong.
Neither affects the FLAG175 set logic below.

---

## 1. The Digdig fragment — full disassembly (set site + surroundings)

Room 4/2 main-loop SWITCH n=13 @0x080865b9, SEL=13 → case 0x08086c67:

```
0x08086c67: CALL 0x84a9eee            ; pre-menu call (op 0x45 + RETURN; no flag test)
0x08086c6c: MENU count=4 ids=[1,2,3,4]   ; [Hamha, Hif-hif, Tack-Q, Digdig]
0x08086c76: SWITCH n=4 [0x08086c8d, 0x08086f4b, 0x08087165, 0x080874cc]
          ; SWITCH indexes table[SEL-1]; Digdig = item 4 -> target[3] = 0x080874cc
0x08086c88: JUMP 0x0808658a            ; back to main loop (after menu)
```

Digdig case, raw bytes `33 01 af 00 26 74 08 08 1e fa e6 4a 08 46 af 00 01
46 2e 01 01 46 3c 01 01 3b 1d 00 1e fa b5 4a 08 2d 09 00 15 1e 43 1c 4b 08
1a 00 44 c6 46 08 1e 17 b6 4a 08 19 00 00 0c`:

```
0x080874cc: op 0x33 FLAG[175]==1 -> 0x08087426   ; 8 bytes; skip if already picked up
0x080874d4: op 0x1e CALL 0x084ae6fa               ; 5 bytes; shared pickup fragment
0x080874d9: op 0x46 FLAG[175]=1                   ; *** THE SET SITE *** (4 bytes: 46 af 00 01)
0x080874dd: op 0x46 FLAG[302]=1                   ; (46 2e 01 01)
0x080874e1: op 0x46 FLAG[316]=1                   ; (46 3c 01 01)
0x080874e5: op 0x3b                                ; 3 bytes (3b 1d 00)
0x080874e8: op 0x1e CALL 0x084ab5fa                ; jar-overhead sprite (BLOBWRITE to VRAM)
0x080874ed: op 0x2d VAR[9]=21                     ; pickup identifier: Jar 1
0x080874f1: op 0x1e CALL 0x084b1c43                ; pre-text fragment
0x080874f6: op 0x1a TEXT 0x0846c644                ; "You got\n[v2][f6 ff]!"
0x080874fc: op 0x1e CALL 0x084ab617                ; (JUMP 0x084ab8cc)
0x08087501: op 0x19
0x08087504: op 0x0c JUMP 0x0808658a                ; back to main loop
```

Skip target 0x08087426 (taken only when FLAG175==1): `CALL 0x084ae8c1;
JUMP 0x0808658a` — no menu, no text, no set. Referrers to 0x08087426:
0x080867f7, 0x08086899, 0x0808748b, 0x08087495, 0x080874a9, 0x080874cc
(the VAR131 block and the SEL=6/7/8 menu path share it).

**Referrers to every address in 0x080874d9..0x080874f6: none.** The only
way into this fragment is linear fall-through from 0x080874cc. There is
no jump into the middle of it, and no jump out of it before the TEXT
except via the CALL/RETURN chain (which returns). So reaching the TEXT
at 0x080874f6 entails having executed 0x080874d9.

---

## 2. Q1 — Is the FLAG175 set conditional? No.

The only condition on the path is the op 0x33 at 0x080874cc. Its
semantics were verified by decompiling the handler, not assumed:

**op 0x33 handler (Op33_BranchFlag @ 0x080034d4):** reads value byte
`cVar1` (=1 here), flag u16 (=175), target u32 (=0x08087426). If
`cVar1==0` it uses the inverted bit, else the bit itself; then:

```
if ((bit & 1) == 0) { step = 7; }            // condition FALSE: fall through
else { jump_target = operand_target; step = 0; }  // condition TRUE: jump
```

**Step-code convention confirmed by the sibling op 0x30 (VAR==)
handler (Op30_Branch @ 0x0800330c):** condition FALSE → step 9, no
target; condition TRUE → step 0 + target stored. And op 0x46 (FLAG
set, 4 bytes) stores step 3. The step equals **op_length − 1** when
falling through (op 0x33 is 8 bytes → 7; op 0x30 is 10 bytes → 9; op
0x46 is 4 bytes → 3) and **0** when jumping (pc := stored target).
So: FLAG175==0 → fall through to the CALL; FLAG175==1 → jump to the
skip target. The annotation "FLAG[175]==1 → 0x08087426" is correct;
the test is **not** inverted.

**op 0x46 handler (Event_CmdSetFlag @ 0x08003b8c):** flag u16 at +1,
value byte at +3; byte address = flag_base + (flag >> 3), bit =
1 << (flag & 7); value==0 clears, value!=0 sets. Literal pool
confirms flag base **0x03002170**. So `46 af 00 01` sets bit 7 of byte
0x03002185 — exactly the byte/bit the Lua flag read checks
(`0x03002170 + 175/8 = 0x03002185`, mask `1 << (175 % 8) = 0x80`).
Jar 2's live FLAG176=1 (same op, 0x08089dbf) independently proves op
0x46 sets the RAM flag the Lua read reports.

**No other gate exists on this path:**
- No VAR test (no op 0x30/0x31/0x32) anywhere in 0x080874cc..0x08087504.
- The VAR131 block @0x0808748b (VAR131<3/==5/==6 → 0x08087426;
  ==4/==8 → 0x08086f0a) gates only the separate SEL=6/7/8 menu path,
  not SEL=13. Confirmed by referrers: it is not on the Digdig path.
- Digdig is a starter word (flag 74); no word prerequisite.
- FLAG302/FLAG316 are **consequences** (set at 0x080874dd/e1, right
  after FLAG175), not prerequisites — they have no test before the set.

**Answer to Q1:** the set is conditional only on FLAG175==0 (i.e. "not
already picked up"). With FLAG175==0 — the first attempt's state —
the set executes unconditionally.

---

## 3. Q2 — Does the "You got a jar" path reach 0x080874d9? Yes — proven three ways.

### (a) Linear flow — no bypass exists
As shown in §1, the fragment has no other entry and no branch out
before the TEXT. The CALL at 0x080874d4 is the only detour, and it
returns (see (b)).

### (b) The CALL at 0x080874d4 returns to 0x080874d9 (balanced stack)
Decompiled handlers (literal pools confirm pc = 0x03002c50, return
stack base = 0x03002c00, depth counter = 0x03002be0):

- **op 0x1e CALL (Event_CmdCall @ 0x08002a70):** resolves the target
  (pointer-register if < 0x10), increments depth, stores the current
  pc (the return address, i.e. the instruction after the CALL =
  0x080874d9) at stack[depth], sets pc := target.
- **op 0x1f RETURN (Event_CmdReturn @ 0x08002af8):** decrements depth,
  pc := stack[depth−1].
- **op 0x0c JUMP (FUN_08001d78):** pc := target only — does **not**
  touch the depth counter. So JUMP chains do not unwind the stack;
  the depth is restored only by matching RETURNs.

Full depth trace of the called fragment (Jar 1 enters at 0x084ae6fa,
case 0 of the SWITCH at 0x084ae6f0, skipping the NATIVE hide-object
call at 0x084ae6de that Jar 2/3 use — Jar 1 is a tile trigger, there
is no entity to hide):

| step | op | depth | note |
|---|---|---|---|
| 0x080874d4 CALL 0x084ae6fa | CALL | 0→1 | stack[0]=0x080874d9 |
| 0x084ae6fa CALL 0x84b45f3 | CALL | 1→2 | stack[1]=0x084ae6ff |
| 0x084b45f3 CALL 0x84b80ef | CALL | 2→3 | stack[2]=0x084b45f8 |
| 0x084b80ef … FLAG20=0, FLAG21=1 … | — | 3 | ops 0x2c/0x38 are **not** branches (not in BRANCH_TARGET) |
| 0x084b810e RETURN | RET | 3→2 | pop stack[2]=0x084b45f8 |
| 0x084b45f8 JUMP 0x84b4602 | JUMP | 2 | depth untouched |
| 0x084b4602 CALL 0x84b1c65 | CALL | 2→3 | stack[2]=0x084b4607 |
| 0x084b1c65 … op 0x06, op 0x06 | — | 3 | op 0x06 is not a branch |
| 0x084b1c77 RETURN | RET | 3→2 | pop stack[2]=0x084b4607 |
| 0x084b4607 JUMP 0x84b80ac | JUMP | 2 | |
| 0x084b80ac … op 0x06, op 0x06, op 0x05 | — | 2 | |
| 0x084b80bf RETURN | RET | 2→1 | pop stack[1]=0x084ae6ff |
| 0x084ae6ff JUMP 0x84ae709 | JUMP | 1 | |
| 0x084ae709 TEXT 0x846c6b0 | — | 1 | (a table, not "You got a jar" — see below) |
| 0x084ae70f CALL 0x84b042d | CALL | 1→2 | stack[1]=0x084ae714 |
| 0x084b042d … PLACE, FLAG274 test … | — | 2 | both FLAG274 branches converge at 0x084b046e |
| 0x084b046f op 0x3c ent=10 anim=0x08672039 → 0x084b046e | branch | 2 | **wait loop**: branches back to the op 0x05 at 0x084b046e while ent 10's animation matches; falls through once the animation finishes |
| 0x084b0479 RETURN | RET | 2→1 | pop stack[1]=0x084ae714 |
| 0x084ae714 op 0x19 | — | 1 | |
| 0x084ae717 RETURN | RET | 1→0 | **pop stack[0]=0x080874d9** |
| **0x080874d9 FLAG[175]=1** | — | 0 | **the set executes here** |

Every CALL has a matching RETURN; every JUMP leaves the depth alone;
the op 0x3c is a wait-for-animation loop that falls through to the
RETURN (it cannot skip it — its target is the preceding op 0x05, and
fall-through is the only exit to 0x084b0479). The chain returns to
0x080874d9. There is no path through the CALL that lands anywhere
else in the Digdig fragment.

Note the TEXT at 0x084ae709 (0x0846c6b0) is **not** "You got a jar":
its bytes are a binary table (`ea fa 04 e8 d8 00 …`), and
`hamtext.read_stream` confirms 0x0846c644 is the pickup text. The
"You got a jar" the live run saw is the TEXT at 0x080874f6
(0x0846c644), in Jar 1's own fragment.

### (c) The live pc pins the flow past the set
**op 0x1a TEXT handler (Event_ShowTextAndWait @ 0x080027a8):** during
text display the script pc sits at op+1 (the operand pointer). The
live pc 0x080874f7 = 0x080874f6 + 1, i.e. the TEXT op at 0x080874f6
executing. That op is only reachable by linear fall-through from
0x080874d9. So the first attempt's flow **did** pass the set site.

**Answer to Q2:** the "You got a jar" path goes *through*
0x080874d9, not around it. The pc 0x080874f7 is past the set, not
evidence of a skip.

---

## 4. Q3 — Is the pickup recorded anywhere besides FLAG175? Yes: VAR9, FLAG302, FLAG316.

- **VAR9 = 21** at 0x080874ed (op 0x2d, `2d 09 00 15`), set after the
  flag sets and before the TEXT. VAR9 is the pickup identifier
  (21/22/23/24 = jars 1–4). It is the value the TEXT's `[v2]` slot
  renders as the item name ("Jar").
- **FLAG302 = 1** at 0x080874dd and **FLAG316 = 1** at 0x080874e1,
  immediately after FLAG175. (FLAG302 → byte 0x03002195 bit 6;
  FLAG316 → byte 0x03002197 bit 4.) Jar 2 sets the same two flags
  (0x08089dc3/0x08089dc7); Jar 3 sets them plus FLAG300
  (0x0808bc13/17/1b). Jar 4 sets neither (it sets FLAG405 instead).
- FLAG302's readers: 0x0808ebbf (Jar Trade region); FLAG316's reader:
  0x0808b912, and its sole clear is 0x0808b91f (=0). Neither flag is a
  prerequisite for the pickup.

**The narrowing read that never happened:** `read_jar_extra.lua`
(flags 175–178 + 300/302/316) was written for the first attempt but
**failed to create its output file** (Lua console load issue). Had it
run, FLAG302/316 would have settled the question outright: they sit
immediately after FLAG175 in the same linear flow, so FLAG302=1 or
FLAG316=1 would prove the flow passed 0x080874d9 (and therefore that
FLAG175 was set too). No FLAG302/316 value was ever captured for the
first attempt. The driver's later capture verified FLAG302=1 and
FLAG316=1 alongside FLAG175=1, consistent with the three ops firing
together as the code shows.

---

## 5. Q4 — Why won't the trigger re-fire? It does — there is no script one-shot guard on the menu.

**There is no pre-menu FLAG175 test.** The SEL=13 case calls
0x084a9eee before the MENU; that fragment is a single op 0x45
(`45 09 00 00 00 00`, 6 bytes — not a branch op) followed by RETURN.
It cannot suppress the menu. The only FLAG175 test in the whole
SEL=13 path is the op 0x33 at 0x080874cc, which runs **after** the
menu opens and the player picks Digdig. So on a retry with FLAG175==1
the menu **should still open**; only the Digdig pick would skip
(→ 0x08087426: `CALL 0x084ae8c1; JUMP main loop`, no text, no set).

The pickup does not remove the trigger tile either: the post-set CALL
0x084ab5fa is a BLOBWRITE to **VRAM 0x060177a0** (the jar-overhead
sprite), not to the RAM attr map (0x0201E2D0), and Jar 1's path never
calls the NATIVE hide-object (0x08049ed1) — it enters the shared
fragment at 0x084ae6fa, past that NATIVE. The tile stays 000d, SEL
stays 13.

So the script cannot explain "a retry A-press at (32,28) does NOT
reopen the menu". The observed non-reopening was an **input/position
artifact**, not a code guard — most plausibly the A-press not
registering (the speed had just been re-raised after the restart and
was unverified, ~150% at the time) or Hamtaro having drifted off the
tile after the text advance. **Decisively, the driver later re-fired
the same tile at (32,28) and captured Jar 1 (FLAG175=1).** The trigger
is not one-shot.

One nuance: the first attempt's non-reopening is *consistent with*
the pickup having completed (nothing left to pick up), but the
mechanism is not a menu-suppressing guard — the guard is post-menu.
Do not treat "menu didn't reopen" as evidence of a one-shot flag.

---

## 6. Q5 — What precondition must hold for FLAG175 to set? Only: FLAG175==0, on the tile, pick Digdig.

| Precondition | Address / value | Status |
|---|---|---|
| FLAG175 == 0 on entry | byte 0x03002185, bit 0x80 | Required — else op 0x33 skips to 0x08087426 (already picked up) |
| Hamtaro on the SEL=13 trigger tile | 4/2 tile (32,28), live attr value 000d | Required — SEL must read 13 for the main-loop SWITCH to dispatch to 0x08086c67 |
| 4-item menu opens, pick item 4 (Digdig) | SWITCH @0x08086c76, target[3]=0x080874cc | Required — the only entry to the set |
| Digdig known | starter word (flag 74) | Always true |
| Any VAR / counter / other flag | — | **None.** No VAR test, no FLAG302/316 prerequisite, no VAR131 gate on this path |

**Satisfiable in this lineage? Yes — proven live.** The driver
captured Jar 1 from (32,28) + Digdig: FLAG175=1, FLAG302=1,
FLAG316=1, FLAG176=1; checkpoint `sandy-42-jar1-done-2026-11-08.State`
md5 `f610daef`. No fresh save, no flag injection, no ROM fix is needed
for Jar 1.

---

## 7. Reconciling the two attempts (the discrepancy this trace was asked to explain)

| | Main-agent attempt (~15:00 EST) | Driver capture (~15:12 EST) |
|---|---|---|
| Tile / pick | (32,28), SEL 13, Digdig | (32,28), Digdig |
| Text shown | "You got a jar", pc 0x080874f7 | (capture verified) |
| FLAG175 read | 0 (twice) | 1 |
| FLAG302/316 read | never captured (script failed) | 1 / 1 |
| Checkpoint | `sandy-42-jar1-attempt` (3ca6f49e) | `sandy-42-jar1-done` (f610daef) |

Static evidence that the first attempt's FLAG175=0 read cannot be a
code outcome:

1. The set is unconditional given FLAG175==0 (§2).
2. The CALL/RETURN chain is balanced and returns to the set (§3b).
3. The live pc 0x080874f7 proves the flow reached the TEXT past the
   set (§3c).
4. FLAG175 has exactly **two** writers in the whole ROM: 0x080874d9
   (=1) and the Jar Trade clear 0x0808e8c0 (=0). No trade happened,
   and FLAG176=1 survived, so nothing cleared it between the set and
   the read.
5. The Lua flag-read method is correct (byte 0x03002185, bit 0x80;
   same method read FLAG176=1 correctly in the same session) — so a
   wrong *address* is ruled out, leaving a **stale or never-run read**.

The session had documented Lua-console load failures at the time
(`read_jar_extra.lua` produced no output file at all). The most
likely explanation is that the `read_sandy_gates_s` / `_t` one-shots
did not actually execute (or read a stale `/tmp/sandy_gates.txt`),
and the "verified twice" was two reads of the same stale file. In
other words: **the first attempt almost certainly did set FLAG175=1,
and the FLAG175=0 was a read artifact.** This also fits the retry
observation (nothing left to pick up). It is not provable from the
ROM alone — the FLAG302/316 read that would have proved it was the
one that failed — but it is the only explanation consistent with all
of the static evidence, and the driver's clean capture (same tile,
same pick, FLAG175=1) confirms the code path sets the flag normally.

**What would unblock a future FLAG175=0 read:** nothing in the code
needs unblocking. If a future live attempt again shows the text but
reads FLAG175=0, re-run the flag read with a fresh one-shot filename
and confirm the output file's mtime updates (the known failure mode
is the console silently not loading the script), and read FLAG302/
FLAG316 in the same run — if either is 1, the set fired and the
FLAG175 read is stale.

---

## Appendix — handler addresses and evidence

| Op | Handler | Decompiled finding |
|---|---|---|
| 0x1e CALL | 0x08002a70 | Pushes return pc on stack @0x03002c00 (depth @0x03002be0), pc := target |
| 0x1f RETURN | 0x08002af8 | Pops return pc from stack, pc := popped |
| 0x0c JUMP | 0x08001d78 | pc := target; depth untouched |
| 0x46 FLAG set | 0x08003b8c | byte = 0x03002170 + (flag>>3), bit = 1<<(flag&7); value 0 clears, !=0 sets |
| 0x33 FLAG test | 0x080034d4 | bit==value → step 0 + jump to operand target; else step (op_len−1) = fall through |
| 0x30 VAR test | 0x0800330c | Same step convention (FALSE → 9, TRUE → 0 + target); confirms the 0x33 reading |
| 0x1d SWITCH | 0x080029fc | Indexes table[SEL−1] (already known) |
| 0x1a TEXT | 0x080027a8 | During display, script pc = op+1 (confirms pc 0x080874f7 = TEXT @0x080874f6) |
| 0x3c | 0x080037d8 | Branch if entity's current animation pointer matches operand; here a wait loop (target = preceding op 0x05) |
| 0x19 | 0x080025f0 | Text/anim state op (not a branch) |
| 0x3b | 0x08002418 | Calls 0x0800b018(op1, op2); step 2 (not a branch) |

Literal pools confirm: flag base 0x03002170, script pc 0x03002c50,
return stack 0x03002c00, pointer table 0x03002ba0.

Scripts for this trace: `j1_g.py`, `j1_g2.py`, `j1_g3.py`,
`j1_g4.py` in `~/workspace/hamtaro/` (selective Ghidra make-func +
decompile; outputs `/tmp/j1g.txt`, `/tmp/j1g2.txt`, `/tmp/j1g3.txt`,
`/tmp/j1g4.txt`). Prior report:
`~/workspace/hamtaro/beach_jar_triggers_2026-11-08.md`.

**Deliverable status:** Beach Jar 1 is now **captured live**
(FLAG175=1, checkpoint `sandy-42-jar1-done-2026-11-08.State` md5
`f610daef`). The "FLAG175 didn't set" finding from ~15:00 EST is
retracted as a read artifact, not a code gate. Jars 3 and 4 remain
blocked for their own (separate) live reasons; Jar 1 needs no further
work.
