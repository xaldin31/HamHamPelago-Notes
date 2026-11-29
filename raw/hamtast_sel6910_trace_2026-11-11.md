# Hamtast SEL-6/SEL-9/SEL-10 trace (2026-11-11 ~19:15 EST, proactivity research — static only)

Static follow-up to HAMTAST PROBE 0 (pickup note 18:50–19:05 EST). The probe's
next step was "static trace of NATIVE 0x08020769 + SEL-6/SEL-10 trigger
conditions". This file does that decode. No emulator input, no save, no ROM
or repo change. Tools: `g11_lib.py` (`linear`, `decode`, raw-byte scans).

## 1. NATIVE 0x08020769 was already decoded — it is a JNE

Per `flag423_619cutscene_2026-11-07.md` §2.1 (Capstone Thumb disassembly of
`0x08020768`, entry `0x08020769`): operands `[type | var# u16 | value u16 |
target u32]`; type==0 → byte var at `0x02003990+var#`, type!=0 → word var at
`0x0201d0b0+2*var#`. **If var != value, PC = target; if var == value, fall
through.** 70 uses ROM-wide, all 14-byte layout.

## 2. SEL-9 handler gate, decoded exactly

SEL dispatch (`0x08065c99`, SWITCH n=10, targets
`[0x08065e6b, 0x08065e17, 0x08065d54, 0x08065ef3, 0x08065eb7, 0x08065fce,
0x08065f87, 0x08065e91, 0x08065e23, 0x08065fdd]`):

```
0x08065e23: NATIVE 0x08020769   ; raw: 1c 69 07 02 08 | 00 a0 01 02 00 6a 5c 06 08
             ; type=0 (byte var), var#=416, value=2, target=0x08065c6a (main loop)
             ; => var416 != 2  ->  PC = main loop (bail, no menu, no cutscene)
             ;    var416 == 2  ->  fall through
0x08065e31: CALL 0x08057240
0x08065e36: CALL 0x0805727e
0x08065e3b: CALL 0x08066702      ; op 0x44 x3, TEXT ptr 0x8476b03, ... RET
0x08065e40: JMP 0x08065fec       ; shared fragment
```

Shared fragment `0x08065fec`: CALL `0x08057240`, CALL `0x0805727e`, SETVAR
var56=1, var12=0, var55=32, var228=10, var232=3, var231=3, NATIVE
`0x0801183d`, OP05, NATIVE `0x08018859`, **CALL `0x08066781`** (var125
cutscene: SETVAR var125=1 @`0x08066798`, var416=3 @`0x08066794`), JMP main
loop. CALL-scan: `0x08066781` has exactly **one** caller (`0x08066028`,
inside the shared fragment) — the shared fragment is the ONLY entry to
var125=1.

## 3. Probe 0's "SEL-9 menu" was the generic menu, not SEL-9's

The menu the probe saw at pc `0x08065E4B` is the fragment at `0x08065e45`:

```
0x08065e45: CALL 0x084a9eee
0x08065e4a: MENU count=4 items=[1,2,3,4] items@0x84aab26 pred@0x84aab54
0x08065e54: SWITCH n=4 targets=['0x0806609a','0x0806614b','0x080661e2','0x080662be']
0x08065e66: JMP 0x08065c6a
```

That same menu is shared by SEL-1 (`0x08065e6b`) and SEL-8 (`0x08065e91`),
and is the SWITCH fall-through target (`0x08065cc3: JMP 0x08065e45`).
Its four item handlers are bare word-pick CALLs
(`0x084ad5f5`, `0x084ad6a0`, `0x0805f0ec`, `0x084ae8c1`) → JMP main loop;
**none touches var125 or var416**. Consequence: the probe's four picks
(Hamha/Hif-hif/Tack-Q/Digdig, all var125=0) say nothing about SEL-9 —
SEL-9 was never entered live, OR its var416 gate bailed silently to the
main loop and the menu came from a later re-dispatch (SEL-1/SEL-8 or
fall-through). The two cases are indistinguishable without a var416 read,
and probe 0 did not read var416.

## 4. SEL-6 and SEL-10 are UNGATED

```
0x08065fce (SEL-6):  op 0x3c ; JMP 0x08065fec
0x08065fdd (SEL-10): op 0x3c ; JMP 0x08065fec
```

Either one runs the var125 cutscene unconditionally. For contrast, the
other handlers are gated: SEL-5 (ent 16) has `BR var416==2 -> main loop`
@`0x08065ebb` (ent-16 chat is suppressed once var416==2 — the same stage
that opens SEL-9); SEL-4 (ent 19) has `BR var416<4 -> 0x08065f2f`
@`0x08065ef7`.

## 5. var416 — a scene-2 stage var

Byte var at `0x02003990+416` = `0x02003B30`. Writers in `0x0805c000–
0x08068000`: `0x0805f511` (=0), `0x080611ed` (=1), `0x08061214` (=7),
`0x08061269` (=2), `0x080664c8` (=1), `0x08066502` (=2), `0x08066794`
(=3, cutscene), `0x080667b3` (=4), `0x08066832` (=5), `0x08066e1a`
(=0), `0x08066e23` (=4). The `0x080664c8`/`0x08066502` fragments
(SETVAR var416=1/2, then JMP/RET) have **no CALL or JMP referrer** in a
raw-byte scan — possibly reached via a SWITCH table, or orphaned.
`0x08061269` (=2) sits in a fragment that also touches FLAG252/var110
(`BR var110==0`, FLAG252=0) — room attribution not done here.

Note: probe 0's lineage had FLAG165/166/167/168=0 (boards+strap NOT
given), so the lever-route predicate would reject there regardless.

## 6. What still produces SEL 6 / 9 / 10 is OPEN

op `0x41` reads the tile/NPC selector into VAR96 and the SEL register
(`beach_jar_triggers_2026-11-08.md`; `sel9_fire_report.md` §2c); main
loop `BR var96==0 -> 0x08065c99` (SEL dispatch), else SWITCH n=5. The
live 2.14 record dump has only SEL-4 (ent 19), SEL-5 (ent 16), SEL-7
(ent 28) — no record produces SEL 6/9/10. Candidates: (a) attr tiles
in 2.14's map that set SEL 6/9/10 with VAR96==0; (b) a record list the
entry does not install (the cutscene installs RECORDS recl_src
`0x080674d4`, but that runs after var125=1). Not resolved here.

## 7. Concrete next live test (for the main agent / driver)

1. In the current 2.14 lineage, read **var416** (`0x02003B30`, byte) and
   var125 before any talk. If var416==2, SEL-9's gate is open — but its
   trigger cell is still unknown, so do NOT re-probe (16,18)/(20,17)/
   (20,19)/(20,20) expecting SEL-9.
2. Find the SEL 6/9/10 trigger cells: dump 2.14's tile-attr layer and
   OP41 selector values per tile (same method as the 2.9 sel9 work:
   `read_sel96` scripts), i.e. which standing cell + facing yields
   SEL=6, 9 or 10 in the SEL register. SEL-6/SEL-10 need no var416
   precondition, so either is the cleaner target.
3. Attribute `0x08061269` (var416=2 writer) to its room, and check
   whether the 2.8 minecart/lever leg sets var416=2 — that would tie
   the SEL-9 gate to the lever route the re-trace proved.
4. Do NOT treat the probe-0 menu picks as a SEL-9 falsification; they
   were generic-menu picks.
