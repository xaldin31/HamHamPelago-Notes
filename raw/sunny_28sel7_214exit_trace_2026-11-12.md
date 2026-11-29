# 2.8 SEL-7 trigger / 2.8→world-map return, and 2.14 post-give exit — static trace

**Date:** 2026-11-12. **Author:** subagent c23fe0fa (driver run 04:00 EST).
**Scope:** static only (hamtools `g11_lib` walker + raw ROM scans + LZ77 blob
decompression; no emulator, no ROM/repo/savestate writes, no
`current_state.txt` touched).
**ROM:** `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3).
**Probes:** `~/workspace/hamtaro/s28_a.py` … `s28_i.py` (outputs to stdout).
**Question:** (a) how does the player get from 2.8 back to 2.14 (or the world map)
after the 2.8 gate sets var125=7 — is there a SEL-7 tile, what installs it, under
what condition? (b) how does the player leave 2.14 after the give (var125=6) to
reach 2.7's minecart — and if there is no vanilla exit, say so with the evidence.

## 0. Verdicts (read this first)

### (a) 2.8 SEL-7 trigger — RESOLVED: the tile EXISTS and is installed unconditionally

- The feet SEL-7 tile **is** in 2.8's attr blob **`0x08295eb8`** (30 cols × 38 rows):
  **ACT (feet/action) tile `0x0007` at cols 20–22, rows 26–28** (a 3×3 block).
- It is installed by **OP35 `@0x0805f6a8`** (src `0x08295eb8`, dst `0x0201e2d0`,
  p1=60 bytes/row, p2=38 rows) in the 2.8 setup routine **`0x0805f523`**, which
  runs on **every** 2.8 entry (entry `0x0805ec20` → CALL `0x0805f516` →
  JMP `0x0805f523`). **No var125, FLAG472, FLAG165, or any other condition guards
  the patch** — the setup's only branch (`BRFLAG flag334` `@0x0805f62c`) skips a
  single `op 0x0f` placement, not the patch. The gate itself is called later in
  the *same* routine (CALL `0x08066c54` `@0x0805f6de`), so on a var125=6 minecart
  arrival the tile is installed *before* the gate fires.
- **No NPC trigger instead:** 2.8's RECORDS (`@0x0805f6be`, recl_src `0x0805f720`)
  installs only **ent 27, SEL=2, twice** — no SEL-7 NPC exists in 2.8.
- The handler works: feet SWITCH n=12 `@0x0805ec59`, SEL-7 → **`0x0805ed9b`** →
  MENU `[1,2,3,4]` → item 4 → **`0x0805f21b`** → **LOAD scene 10 `@0x0805f24b`**
  (world map), direct, no flag gate, no Digdig routine.
- **Live recipe (2.8 → world map):** stand on any of **(20–22, 26–28)** + X →
  4-item menu → item 4 (Down ×3, X) → world map. Feet/ACTION tile: stand ON it,
  press X; no facing requirement.
- **The live "2.8 has NO SEL-7 tile" claim is contradicted by this static
  install** (see §1.5 for the reconciliation and the verification recipe).

### (b) 2.14 post-give exit — RESOLVED: there is NO vanilla exit from 2.14 at var125≥2

- Entry dispatcher **`0x080673a2`** (runs on every 2.14 entry — BFS call chain
  entry `0x08065c60` → CALL `0x08066ea5` → … → `0x0806708a` → CALL `@0x080670cf`):
  **`BR var125>=2 → 0x08067421`** installs OP35 blob `0x082ae7fc` +
  RECORDS recl_src **`0x080674e0` (Panda-only: ent 28 SEL-7 ×2)**. **Ent 19
  (Pakapaka) is absent at var125≥2** — confirmed by my own decode and by the
  live records dump in the pickup note (line 36). The sunny trace's Route A
  step 1 (Pakapaka re-run) is therefore **dead, not just unproven**.
- The room's complete reachable LOAD/RELOAD set (DFS follow_calls=True from
  entry, 2323 cmds) is exactly four sites: LOAD 10 `@0x08065d0a` and LOAD 2
  `@0x08065cf0` (both behind the dead destination menu), RELOAD 20 `@0x080669a6`
  (Pakapaka tail — NPC absent), RELOAD 15 `@0x08065e21` (SEL-2 → 2.15, a closed
  loop whose only exit is RELOAD 14 back to 2.14, with a broken live entry).
- Every other candidate is in-room only: destination menu needs
  `[0x03002c40]=4`, which **nothing in the ROM writes** (191-literal census
  re-verified: 118 op `0x41` reads, 65 op `0x28` reads, 8 unwalked ARM-code
  literals; 8 walked op `0x42` commands, none targeting the address; native
  input handler writes only 0/1/2/3); SEL-3 is a direction interaction, not a
  menu and not an exit; SEL-1/SEL-8 menus are word-use CALLs only (item 4 =
  Digdig routine `0x084ae8c1`, 63 cmds, FLAG20/21 only, no LOAD/RELOAD); SEL-7
  menu is lesson/dialogue only; SEL-6/9/10 shared fragment is in-room setup.
- At var125≥2 the only fireable handlers are SEL-7 (Panda), SEL-8 (ACT tiles),
  FACE SEL-2 (word-use CALL `0x080d0fb0`), FACE SEL-3 (direction interaction).
  **None exits.**

### Net verdict: NO VANILLA ROUTE 2.14 (post-give) → 2.7 → 2.8 → 2.14

The 2.8 return leg **is** vanilla-viable (SEL-7 tile + menu item 4 → world map),
and the 2.7 minecart boarding is verified live — but the route dies at its first
step: **the player cannot leave 2.14 after the give in vanilla.** The single
missing edge is a 2.14 exit at var125≥2. See §4 for the explicit blocking
evidence, §5 for the minimal-intervention statement (no patch designed), and §6
for the (non-vanilla) route the live session actually used.

---

## 1. Question (a): the 2.8 SEL-7 trigger and the 2.8→world-map return

### 1.1 2.8 entry and setup — the OP35 patch is unconditional

2.8 entry `0x0805ec20` (s28_a.py, s28_d.py):

```
0x0805ec20: CALL 0x0805f501      ; entry helper: BRFLAG flag234==1 -> RET;
                                ;   else FLAG724=0, FLAG723=0, SETVAR var416=0
0x0805ec25: CALL 0x0805f516      ; stub: op 0x0a; JMP 0x0805f523 (setup routine)
0x0805ec2a: OP05                 ; main loop
0x0805ec2b: PLAYERLOOP
0x0805ec2c: OP41 selector->VAR96
0x0805ec34: BR var96==0 -> 0x0805ec59        ; feet SWITCH
0x0805ec3e: op 0x28                          ; selector = [0x03002c40]
0x0805ec43: SWITCH n=5 targets=[0x0805ec2a (loop), 0x0805ecf0, 0x0805ecd4,
                                0x0805ec90 (destination menu), 0x0805ec2a (loop)]
0x0805ec59: SWITCH n=12 (feet) — see §1.3
```

Setup routine `0x0805f523` (s28_d.py — full DFS, follow_calls=False):

```
0x0805f523: op 0x18
0x0805f52d: NATIVE 0x0804a4c5
0x0805f532: OP05
0x0805f533: CALL 0x084a9f14
0x0805f538..0x0805f54a: OP06 x3
0x0805f553/0x0805f562: op 0x34 x2
0x0805f571: OP35 src=0x0823aa10 dst=0x060177a0 (gfx)
0x0805f580: OP05; OP06
0x0805f58a: OP35 src=0x08295718 dst=0x0600d000 (gfx)
0x0805f599: OP06
0x0805f5a2: OP35 src=0x08295c00 dst=0x0600f000 (gfx)
0x0805f5b1: OP05; op 0x17/0x15/0x14 series (placements)
0x0805f5f0: FLAG3=0
0x0805f5f4..0x0805f61e: op 0x0f x4 (placements)
0x0805f62c: BRFLAG flag334 sense=0 -> 0x0805f647   ; *** the ONLY branch ***
0x0805f634: op 0x0f
0x0805f642: JMP 0x0805f655
0x0805f647: op 0x0f
0x0805f655: NATIVE 0x08020769
0x0805f663: op 0x0f
0x0805f671..0x0805f69e: OP06 x6
0x0805f6a7: OP05
0x0805f6a8: OP35 src=0x08295eb8 dst=0x0201e2d0 p1=60 p2=38 p3=96   ; *** attr map ***
0x0805f6b7: NATIVE 0x08049835
0x0805f6be: RECORDS coll=0x0201e2d0 recl_src=0x0805f720
0x0805f6d0: CALL 0x0805f319
0x0805f6d5: SETVAR var40=8
0x0805f6d9: CALL 0x0805f302
0x0805f6de: CALL 0x08066c54      ; *** the 2.8 gate ***
0x0805f6e3: RET?
```

Points established:

- The attr-map OP35 `@0x0805f6a8` is reached on **every** path through the setup:
  the only branch (`BRFLAG flag334` `@0x0805f62c`) chooses between two `op 0x0f`
  placements and both paths converge at `0x0805f655`. There is **no var125,
  FLAG472, FLAG165, or FLAG234 test anywhere between the setup entry and the
  OP35**. The patch is not OP35-gated on var125==7 or on anything else.
- The setup routine is called **unconditionally** from the room entry
  (`CALL 0x0805f516` is the second instruction of the entry; the stub jumps
  straight to the setup). It therefore runs on **every** 2.8 entry — LOAD and
  RELOAD alike. Corroboration: the gate (called at `0x0805f6de`, *after* the
  OP35 in the same routine) fired live on a minecart (RELOAD 8) arrival, which
  proves the routine ran on that entry — and the OP35 precedes the gate call in
  the same straight-line code.
- The full call-tree DFS from the 2.8 entry (follow_calls=True, 1496 cmds,
  s28_c.py) finds exactly **one** attr-map OP35 in the whole room (`0x0805f6a8`);
  the other OP35s are graphics installs (dst `0x0600xxxx`/`0x0601xxxx`). Nothing
  later removes or overwrites the SEL-7 tile.

### 1.2 The attr blob `0x08295eb8` — SEL-7 tile at (20–22, 26–28)

Blob `0x08295eb8`: LZ77, 2280 bytes = 1140 u16 = **30 cols × 38 rows**
(OP35 p1=60 bytes/row, p2=38 rows; length check `60*38=2280` exact). Tile
decoding (s27_e2.py convention, re-run and confirmed in s28_d.py):
bit 10 (`0x0400`) → AUTO sel = low 6; bit 11 (`0x0800`) → FACE sel = bits 6–9;
else low 6 ≠ 0 → ACTION (feet) sel = low 6. Full census (col, row):

| Kind | SEL | Cells (col, row) |
|---|---|---|
| ACT (feet) | 3 | (18–20, 8–9) |
| ACT (feet) | 4 | (16–17, 9) |
| **ACT (feet)** | **7** | **(20–22, 26–28)** — 3×3 block |
| ACT (feet) | 8 | (10–16, 16–17) |
| ACT (feet) | 9 | (25–28, 21–22) |
| ACT (feet) | 10 | (19–23, 16–17) |
| ACT (feet) | 11 | (3–7, 23–25) |
| FACE | 5 | row 12, cols 18–24 (values `0x1940`/`0xf940`) |
| FACE | 6 | row 37, cols 6–12 (value `0xf980`) |

- **No FACE SEL-7 tile exists** (the "face" half of the live "no SEL-7" claim is
  correct); the SEL-7 tile is a **feet/ACTION** tile only.
- No ACT SEL-1, SEL-2, SEL-5, SEL-6, or SEL-12 tiles exist in the blob — the
  corresponding feet handlers are unreachable from tiles (SEL-5/SEL-6 are
  reached only via the FACE strips above).
- Cross-checks: the 30×38 geometry and the FACE SEL-5 row 12 / FACE SEL-6 row 37
  strips match `sesame_lesson_2026-11-07.md` §6 exactly, and the census matches
  `s27_e2.py`'s corrected-stride census for the same blob.

### 1.3 Feet SWITCH n=12 `@0x0805ec59` and the SEL-7 handler `0x0805ed9b`

Feet SWITCH targets (s28_a.py, s28_b.py):

| SEL | Handler | Effect |
|-----|---------|--------|
| 1 | `0x0805ed75` | generic 4-item menu; item 4 → `0x0805f211` (Digdig, no exit) |
| 2 | `0x0805ee7f` | generic 4-item menu; item 4 → `0x0805f211` |
| 3 | `0x0805ee33` | generic 4-item menu; item 4 → `0x0805f211` |
| 4 | `0x0805ee59` | generic 4-item menu; item 4 → `0x0805f211` |
| 5 | `0x0805ed32` | → **RELOAD 9** `@0x0805ed56` (2.9) |
| 6 | `0x0805ed58` | → **RELOAD 7** `@0x0805ed73` (2.7) |
| **7** | **`0x0805ed9b`** | **menu → item 4 → LOAD scene 10 (world map)** |
| 8 | `0x0805edc1` | generic 4-item menu; item 4 → `0x0805f211` |
| 9 | `0x0805ee0d` | generic 4-item menu; item 4 → `0x0805f211` |
| 10 | `0x0805ede7` | generic 4-item menu; item 4 → `0x0805f211` |
| 11 | `0x0805eea5` | `BRFLAG flag342` → MENU `[61, 0]` → SWITCH `[0x0805f24d, 0x0805ef3d]` (word-61 fragment: TEXT + JMP loop, no exit) |
| 12 | `0x0805ed0c` | generic 4-item menu; item 4 → `0x0805f211` |

SEL-7 handler `0x0805ed9b` (s28_b.py):

```
0x0805ed9b: CALL 0x084a9eee
0x0805eda0: MENU count=4 items=[1, 2, 3, 4] items@0x084aab26 pred@0x084aab54
0x0805edaa: SWITCH n=4 targets=[0x0805ef47, 0x0805f04e, 0x0805f0d9, 0x0805f21b]
0x0805edbc: JMP 0x0805ec2a (main loop)
```

Item-4 target `0x0805f21b` (s28_b.py):

```
0x0805f21b: SETWORDVAR var34=152
0x0805f220: SETWORDVAR var35=200
0x0805f225: CALL 0x084ae77c
0x0805f22a: SETWORDVAR var34=152
0x0805f22f: SETWORDVAR var35=200
0x0805f234: CALL 0x084aa220
0x0805f239: NATIVE 0x08020769
0x0805f247: SETVAR var37=4
0x0805f24b: LOAD scene 10      ; *** world map ***
```

- The item-4 path is a **direct** world-map load: it does **not** call the Digdig
  word-use routine (`0x084ae8c1` lives at `0x0805f211`, the item-4 target of the
  *other* menus — a different address reached via another path), does **not**
  go through the destination menu, and has **no flag gate, no var125 gate, no
  brother call, and no VAR110 check**. This matches the pocket trace's §2.4
  correction ("the 2.8 return hole is a direct world-map load").
- The other menu item targets (`0x0805ef47`, `0x0805f04e`, `0x0805f0d9`, and
  `0x0805f211`) are word-use/dialogue fragments; a DFS follow_calls=True from
  each (s28_c.py) finds no LOAD/RELOAD other than the room's own two LOAD-10
  sites and the RELOAD 7/9 sites (reached via the return-to-loop edge).
- The face-dispatch destination-menu path (selector 4 → `0x0805ec90` → CALL
  `0x08057191` → SWITCH n=4 `@0x0805ec98` → LOAD 10 `@0x0805ecd2`) is dead for
  the same reason as in 2.14 (needs `[0x03002c40]=4`; see §2.5). It is not
  needed: the feet SEL-7 item-4 path bypasses it entirely.
- 2.8's other exits, for the record: SEL-5 (FACE row 12, cols 18–24) → RELOAD 9
  (2.9); SEL-6 (FACE row 37, cols 6–12) → RELOAD 7 (2.7). Full call-tree DFS
  terminals: LOAD 10 `@0x0805ecd2` (menu path) and `@0x0805f24b` (SEL-7 item 4);
  LOAD 2 `@0x0805ecb8` (menu path); RELOAD 7, RELOAD 9. Nothing else.

### 1.4 The gate — where it sits relative to the tile install

Gate `0x08066c54`, sole CALL site `@0x0805f6de` (raw CALL scan, s28_a.py):

```
BRFLAG flag472==0 -> exit (no var125 change)
BRFLAG flag165==1 -> exit (no var125 change)
JNE var125==6 @0x08066c54 -> exit (no var125 change)
else: TEXTs -> SETVAR var125=7 @0x08066c88
```

The gate is called from the setup routine **after** the OP35/RECORDS, so on a
var125=6 minecart arrival the SEL-7 tile is already installed when the gate
fires. The gate's conditions do not affect the tile in either direction.

### 1.5 Reconciliation: the live "no SEL-7 tile" observation

The pickup note (line 50) and MEMORY.md record a live 2.8 map dump showing
"NO SEL-7 tile (face or feet)". That observation is **inconsistent with the
static install proven above**, and the mechanism of the misread is identifiable:

- The live dump script (`test_harness/dump_attr.lua`) reads `0x0201e2d0` with
  **stride 48** (`memory.read_u16_le(0x0201e2d0 + (r*48+c)*2)`), rows 0–41,
  cols 0–47. **The 2.8 map is 30 wide, not 48.** A stride-48 dump of the
  30-wide map scrambles every coordinate: the `0x0007` block (linear offsets
  800–802, 830–832, 860–862 in the 30-wide layout) appears in the dump at
  (row 16, cols 32–34), (row 17, cols 14–16), (row 17, cols 44–46) — as three
  scattered fragments, not a coherent 3×3 block. A reader scanning the dump for
  a coherent SEL-7 block (or for a FACE-encoded SEL-7, which genuinely does not
  exist) would conclude "no SEL-7 tile".
- The dump script also writes to a fixed filename (`/tmp/attr_2.9.txt`) in a
  directory that does not survive VM resets, so the original dump cannot be
  re-examined; the claim rests on the session note alone.
- **This is a live-verification gap, not a static uncertainty.** The static
  evidence is conclusive for the ROM (two independent blob decodes —
  `s27_e2.py` and this trace — agree on the tile, its position, and the
  unconditional install). The required live check (for the parent/driver, not
  this static trace): re-dump 2.8's live attr map with **stride 30** and confirm
  `0x0007` at (20–22, 26–28); then stand on **(21,27)** + X → menu → item 4 →
  world map. If that live check fails, the static model has a genuine gap and
  the OP35/RECORDS semantics would need re-examination — but no static evidence
  points that way.

---

## 2. Question (b): the 2.14 post-give exit

### 2.1 2.14 entry, main loop, and the dispatcher — ent 19 is removed at var125≥2

2.14 entry `0x08065c60` (s28_e.py):

```
0x08065c60: CALL 0x08066dfa      ; entry helper 1 (var416 reset, FLAG723 set, var429 stage)
0x08065c65: CALL 0x08066ea5      ; entry helper 2 (setup chain -> dispatcher, see below)
0x08065c6a: OP05                 ; main loop
0x08065c6b: PLAYERLOOP
0x08065c6c: OP41 selector->VAR96
0x08065c74: BR var96==0 -> 0x08065c99         ; feet SWITCH
0x08065c7e: op 0x28                           ; selector = [0x03002c40]
0x08065c83: SWITCH n=5 targets=[0x08065c6a (loop), 0x08065d30, 0x08065d0c,
                                0x08065cc8 (destination menu), 0x08065c6a (loop)]
0x08065c99: SWITCH n=10 (feet) — see §2.2
```

Entry helper 1 `0x08066dfa` (s28_f.py):

```
0x08066dfa: BRFLAG flag234 sense=1 -> 0x08066ea4
0x08066e02: FLAG724=0
0x08066e06: BR var125>=2 -> 0x08066e2c
0x08066e10: BR var125==1 -> 0x08066e23
0x08066e1a: SETVAR var416=0
0x08066e1e: JMP 0x08066e49
0x08066e23: SETVAR var416=4 ; JMP 0x08066e49        ; var125==1 path
0x08066e2c: BRFLAG flag472 sense=0 -> 0x08066e45    ; var125>=2 path
0x08066e34: BRFLAG flag165 sense=1 -> 0x08066e45
0x08066e3c: FLAG723=1
0x08066e40: JMP 0x08066e49
0x08066e49: SETVAR var416=0                          ; *** var416 reset on ALL paths ***
0x08066e4d: SEL=VAR125
0x08066e50: SWITCH n=8 targets=[0x08066ea4, 0x08066e77, 0x08066e77, 0x08066e80,
                                0x08066e89, 0x08066e92, 0x08066e9b, 0x08066e9b]
        ; var125 0/1/2 -> var429=0; 3 -> 1; 4 -> 2; 5 -> 3; 6/7 -> 4
0x08066ea4: RET?
```

Entry helper 2 `0x08066ea5` flows (via `0x08066ec4` → JMP `0x08066eec`) into a
long setup chain (OP35 gfx installs, placements) ending at `0x0806708a`, which
CALLs the dispatcher `@0x080670cf`. BFS over the call graph from the entry
(s28_i.py) confirms the dispatcher is reached on every entry:
`0x08065c60 → 0x08066ea5 → 0x08066ec4 → 0x08066eec → … → 0x0806708a →
CALL 0x080673a2`. (At `0x0806707b`, `BRFLAG flag234 sense=0 → 0x0806708a`;
if FLAG234==1 the code CALLs `0x0806730d` first and then falls through to
`0x0806708a` — either way the dispatcher runs.)

Dispatcher `0x080673a2` (s28_e.py — full region decode):

```
0x080673a2: BR var125>=2 -> 0x08067421
0x080673ac: OP35 src=0x082ae5c0 dst=0x0201e2d0 (48x40)     ; var125<2: base blob
0x080673bb: BR var125>=2 -> 0x0806740e                   ; dead in fall-through
0x080673c5: BR var416==2 -> 0x080673ec
0x080673cf: BR var416==4 -> 0x080673fb
0x080673d9: RECORDS coll=0x0201e2d0 recl_src=0x080674c0    ; default
0x080673eb: RET?
0x080673ec: OP35 src=0x082aea40 dst=0x0201e2d0            ; var416==2: patch blob
0x080673fb: RECORDS coll=0x0201e2d0 recl_src=0x080674d4    ; var416==2 or ==4
0x0806740d: RET?
0x0806740e: RECORDS coll=0x0201e2d0 recl_src=0x080674e0    ; (dead branch target)
0x08067420: RET?
0x08067421: OP35 src=0x082ae7fc dst=0x0201e2d0            ; var125>=2: patch blob
0x08067430: RECORDS coll=0x0201e2d0 recl_src=0x080674e0    ; var125>=2: Panda-only
```

Reclists (s28_e.py, re-running the `v28_n.py` parse):

| Reclist | Installed when | Contents |
|---|---|---|
| `0x080674c0` (default) | var125<2, var416≠2/4 | ent 16 SEL-5 (Hamigos) ×2, ent 19 SEL-4 (Pakapaka) ×2, ent 28 SEL-7 (Panda) ×2 |
| `0x080674d4` | var125<2, var416==2 or ==4 | ent 19 SEL-4 ×2, ent 28 SEL-7 ×2 |
| **`0x080674e0`** | **var125≥2** | **ent 28 SEL-7 (Panda) ×2 only** — ent 19 and ent 16 both absent |

Consequences:

- **At var125≥2 (post-give: 4, 5, 6, 7, 8) the only NPC in 2.14 is Panda
  (ent 28, SEL-7).** Pakapaka (ent 19) and Hamigos (ent 16) are not installed.
  The sunny trace's Route A step 1 (Pakapaka re-run from (20,14) facing west)
  cannot work: there is no ent-19 NPC to talk to and no SEL-4 tile (see §2.3 —
  no ACT SEL-4 tile exists in any 2.14 blob). The fragment `0x08066355` indeed
  has no var125 gate (sunny trace §6, correct as far as it goes), but the gate
  is irrelevant — the NPC that would call it is not in the room. Live
  confirmation already exists: the pickup note (line 36) records that from QS6
  (2.14, var125=4) X from (20,14)/(17,14) west opens the *generic* 4-item word
  menu (pc `0x08065fa4`), Pakapaka is not in the list, and the live records dump
  shows reclist `0x080674e0`.
- **Note on the var416 branches:** entry helper 1 sets `var416=0` on *all*
  paths (`0x08066e49`), so the dispatcher's `var416==2`/`var416==4` branches are
  unreachable from a fresh entry; they exist only for a re-dispatch mid-visit
  (if any). This does not affect the post-give verdict: at var125≥2 the first
  branch fires before any var416 test.
- The dispatcher's second `BR var125>=2` (`@0x080673bb`) is dead code in
  fall-through (var125<2 there by construction); its target `0x0806740e`
  installs the same Panda-only reclist and is reachable only if some other code
  jumped directly to `0x080673bb` — no such caller exists (raw refs to the
  dispatcher: only CALL `@0x080670cf` and one false-positive data hit
  `@0x080730e`).

### 2.2 Feet SWITCH n=10 `@0x08065c99` — every handler checked

| SEL | Handler | Effect | Exit? |
|-----|---------|--------|-------|
| 1 | `0x08065e6b` | generic 4-item menu (§2.4) | No |
| 2 | `0x08065e17` | CALL, CALL, **RELOAD 15 `@0x08065e21`** → 2.15 | Loop only (§2.6) |
| 3 | `0x08065d54` | direction interaction (§2.4) | No |
| 4 | `0x08065ef3` | ent-19 menu → Pakapaka fragment `0x08066355` → **RELOAD 20 `@0x080669a6`** → 2.20 | **NPC absent at var125≥2 — dead** |
| 5 | `0x08065eb7` | ent-16 menu (Hamigos, var125=1 chain) | NPC absent at var125≥2 — dead |
| 6 | `0x08065fce` | op `0x3c` gate → shared fragment `0x08065fec` | No (§2.4) |
| 7 | `0x08065f87` | Panda: predicate / give / lesson (§2.4) | No |
| 8 | `0x08065e91` | generic 4-item menu (§2.4) | No |
| 9 | `0x08065e23` | NATIVE + CALLs → shared fragment `0x08065fec` | No |
| 10 | `0x08065fdd` | op `0x3c` gate → shared fragment `0x08065fec` | No |

Face dispatch (selector = `[0x03002c40]`, 1-based): 1 → main loop (no-op);
2 → `0x08065d30` (CALL `0x080d0fb0`, word-use); 3 → `0x08065d0c` (CALL
`0x080d01c4`, learn routine; FLAG234=1; CALL `0x08066ecd`; JMP loop);
4 → `0x08065cc8` (destination menu — dead, §2.5); 5 → main loop (no-op).

### 2.3 2.14 attr blobs at var125≥2 — what tiles exist

All three 2.14 blobs inventoried (s28_f.py; 48 cols × 40 rows; same
`sel_of` decoding as §1.2):

| Blob | Installed when | Tiles |
|---|---|---|
| `0x082ae5c0` | var125<2 (default) | ACT SEL-8 (cols 7–11, rows 14–16); FACE SEL-3 (cols 8–10, row 23) |
| `0x082aea40` | var125<2, var416==2 | ACT SEL-8 same; AUTO SEL-6 (cols 15–22, rows 11–20 region); AUTO SEL-9 (col 14, rows 11–20); AUTO SEL-10 (rows 13, 15); FACE SEL-1 (cols 8–10, **row 22**) |
| **`0x082ae7fc`** | **var125≥2** | **ACT SEL-8 (cols 7–11, rows 14–16); FACE SEL-2 (col 31, rows 12–19); FACE SEL-3 (cols 8–10, row 23)** |

- At var125≥2 the map has **no ACT SEL-1, SEL-4, SEL-5, or SEL-7 tile** (SEL-7
  comes only from the Panda NPC record) and **no AUTO SEL-6/9/10 tiles** (those
  exist only in the var416==2 blob, which is not installed post-give).
- **"SEL-1 row 12" (task wording; pickup note line 48: "SEL-1 row 12 → generic
  menu"):** no SEL-1 tile exists at row 12 in any 2.14 ROM blob. The only
  FACE SEL-1 in any blob is at **row 22** (cols 8–10) in the var416==2 blob
  `0x082aea40`, which is *not* installed at var125≥2. The live note's "row 12"
  is most plausibly a misread of the FACE SEL-2 strip at **col 31, rows 12–19**
  (in the var125≥2 blob — row 12 is where that strip starts), or a relic of a
  live-patched map (`test_harness/blob_var416_2_patch.lua` writes the var416=2
  blob's differing bytes into the live map). Either way it does not change the
  verdict: the SEL-1 menu items do not exit (§2.4), and a FACE SEL-1 would
  dispatch to face-selector 1 = no-op in any case.
- The pickup note's other live claim in the same line — "SEL-2 face tiles (row
  46 cols 10–21 + col 31 rows 12–19) → RELOAD 15" — is half-confirmed: the
  col-31 FACE SEL-2 strip **is** in the var125≥2 blob and facing it produces
  SEL-2 → RELOAD 15 → 2.15. The "row 46 cols 10–21" strip exists in **no** ROM
  blob (all three inventoried); it is not needed for the verdict (SEL-2 leads
  only to the 2.15 loop either way).

### 2.4 SEL-7 (var125=6/7), SEL-1, SEL-8, SEL-3, SEL-6/9/10 — none exits

**SEL-7 handler `0x08065f87`** (s28_f.py, s28_g.py):

```
0x08065f87: SETVAR var18=16
0x08065f8b: BR var125==2 -> 0x08065f9e
0x08065f95: op 0x22 item=0x08067520 target=0x08065fc4   ; predicate:
        ;   FLAG165 OR FLAG166 OR FLAG167 OR FLAG168 (words 0x26a5/0x26a6/0x26a7/0x3ea8)
        ;   target = give sub CALL 0x08066b19 @0x08065fc4
0x08065f9e: CALL 0x084a9eee
0x08065fa3: MENU count=4 items=[1, 2, 3, 4]
0x08065fad: SWITCH n=4 targets=[0x080660f6, 0x080661a7, 0x08066229, 0x080662fc]
0x08065fbf: JMP 0x08065c6a (main loop)
```

- At var125=6/7 with all board/strap flags 0 (post-give), the predicate rejects
  → the 4-item menu opens. Item 1 (Hamha) → `0x080660f6` → CALL lesson sub
  `0x080669a8` `@0x08066113`, then (var125<7) a short tail and JMP loop, or
  (var125≥7, `BR var125>=7` `@0x080660fb`/`@0x08066118`) the alternate tail at
  `0x08066140` — **no RELOAD/LOAD on either path**. At var125=6 the lesson
  sub's var125≠2 path is dialogue-only (verified in the var125 trace); at
  var125=7 it teaches Hamtast (FLAG137=1, var125=8 — verified live) — but the
  player cannot *reach* var125=7 without first leaving 2.14, which is the
  circularity at the heart of this verdict.
- Items 2–4 (`0x080661a7`, `0x08066229`, `0x080662fc`): word-use CALLs + TEXT +
  JMP loop. **No exit.** (Linear decode until JMP-to-loop, s28_g.py.)

**SEL-1 handler `0x08065e6b` and SEL-8 handler `0x08065e91`** (s28_f.py, s28_g.py):
both are `CALL 0x084a9eee; MENU [1,2,3,4]; SWITCH n=4; JMP loop`. Item targets
are single word-use CALLs + JMP loop (`0x0806609a`, `0x0806614b`, `0x080661ec`,
`0x080662be` for SEL-1; `0x0806609a`, `0x0806619d`, `0x080661e2`, `0x080662d7`
for SEL-8). Item 4 in both menus is **CALL `0x084ae8c1`** — the Digdig word-use
routine. DFS follow_calls=True from `0x084ae8c1` (s28_h.py): 63 cmds, terminals
FLAG20=0 / FLAG21=0 / FLAG21=1 only — **no LOAD, no RELOAD**. Digdig in 2.14 is
an in-room word use (it sets the dig-spot flags); it does not dig to the world
map. (Contrast 2.8, where the SEL-7 menu's item 4 bypasses the Digdig routine
entirely and loads scene 10 directly — §1.3.) SEL-8 item 4 additionally has a
`BRFLAG flag724` gate (`@0x080662d7`) before the Digdig CALL; still in-room.
And SEL-1 cannot even fire at var125≥2 (no ACT SEL-1 tile, no SEL-1 NPC;
FACE SEL-1 → face-selector 1 → no-op).

**SEL-3 handler `0x08065d54`** (s28_g.py — re-verified):

```
0x08065d54: NATIVE 0x08049859     ; direction-flag reader
0x08065d59..0x08065d88: op 0x23 / op 0x22 x4
0x08065d91: JMP 0x08065c6a (main loop)
```

No menu, no RELOAD/LOAD — an in-room direction-held interaction on the FACE
SEL-3 strip (cols 8–10, row 23). **Correction to the task's parenthetical:**
SEL-3 does *not* "open the generic menu". (The pickup note line 48's "standing
on it + X/B does nothing (opens generic menu)" is consistent with the handler
doing nothing visible; the "generic menu" there is the SEL-8/ACT-tile menu
opened from an adjacent cell, not the SEL-3 handler itself.)

**SEL-6/9/10 shared fragment `0x08065fec`** (s28_i.py): CALLs + `SETVAR var56=1`,
`var12=0`, `var55=32`, `var228=10`, `var232=3`, `var231=3` + NATIVEs + CALL
`0x08066781` (blob install) + JMP loop. In-room var125=1-chain setup; no exit.
(A DFS follow_calls=True from it returns the room's four LOAD/RELOAD sites only
via the return-to-loop edge.)

### 2.5 Destination menu — the `[0x03002c40]=4` writer census, re-verified

Face-dispatch target[3] `0x08065cc8` (s28_i.py):

```
0x08065cc8: CALL 0x08057191          ; 9-item destination menu
0x08065ccd: SEL=VAR96
0x08065cd0: SWITCH n=4 targets=[0x08065ce7 (LOAD scene 2), 0x08065cf2,
                                0x08065cfc (loop), 0x08065d01 (LOAD scene 10)]
```

The menu is reached only when the face dispatch reads selector 4 from
`[0x03002c40]`. Re-verification of the `var96_writer_report.md` census
(s28_f.py, s28_h.py):

- Whole-ROM raw scan for the u32 literal `0x03002c40`: **191 occurrences** —
  exactly the count in the prior report.
- Classification: **118** enclosed in a walked **op `0x41`** command (reads:
  `VAR[n] = bytes from [0x03002c40]`), **65** enclosed in a walked **op `0x28`**
  command (reads: `selector = byte at [0x03002c40]`), **8** in no walked command
  (all inside ARM native code at `0x08006310`, `0x0800636c`, `0x08006420`,
  `0x080066ec`, `0x0800683c`, `0x08006874`, `0x08006898`, plus one data hit at
  `0x0839a2a5` — the input-handler region's literal pools, per the prior
  report's native analysis).
- **Op `0x42` (store-to-pointer) census: 8 walked op `0x42` commands in the
  whole ROM; none has `0x03002c40` in its operand bytes.** No script op writes
  the address.
- The prior report's native disassembly (adopted here, not re-derived): the
  input handler writes `[0x03002c40]` = 0 (per-frame clear), 1 (B), 2 (Select/L),
  3 (Start/R) — and nothing else. **No writer of 4 exists anywhere in the ROM.**
- Corroboration from live behaviour: the Pakapaka menu opens live (feet SWITCH
  SEL-4), which requires `VAR96==0` → `[0x03002c40]` must be 0 at that moment,
  i.e. no NPC/record writes 4 there either. (Sunny trace §2.3.)

**Verdict: the destination menu is dead in 2.14 by any button input and by any
VAR96 write.** (Writing VAR96=4 only affects the `BR var96==0` test; OP41
re-copies `[0x03002c40]` → VAR96 every frame — sunny trace §2.2.)

### 2.6 SEL-2 → 2.15 — closed loop with a broken live entry (re-verified)

- SEL-2 handler `0x08065e17`: CALL, CALL, **RELOAD 15 `@0x08065e21`** → 2.15.
- 2.15 entry `0x08067530` (s28_h.py): CALL `0x080677ac`, CALL `0x080677b5` →
  main loop `0x0806753a` (OP05, PLAYERLOOP, OP41, BR var96==0 → feet SWITCH n=4
  `@0x08067569`; else op `0x28` → face SWITCH n=5 `@0x08067553`).
- Feet SWITCH n=4 `@0x08067569`: SEL-1 `0x080675fc` (menu), **SEL-2 `0x08067622`
  (CALL, CALL, RELOAD 14 `@0x0806762c` → 2.14)**, SEL-3 `0x0806762e` (menu),
  SEL-4 `0x08067654` (menu). Face targets: `0x080675e0` (word-use), `0x080675c4`
  (learn), `0x08067580` (destination menu — dead, §2.5).
- Setup writes **SETWORDVAR var34=65496 (`0xFFD8` = −40) `@0x0806793f`** (and
  `var34=0 @0x0806772c` elsewhere) — the off-map arrival the sunny trace
  (§3.4) identified: Hamtaro arrives at ~(3,50), outside the 48×48 map, input
  dead. **2.15's only functional exit is RELOAD 14 back to 2.14.** Even if the
  entry were fixed, 2.14 ↔ 2.15 is a closed loop with no onward route.
  (Live: "2.15 IS NON-FUNCTIONAL", pickup note line 48; tried twice, both
  entries dead.)

### 2.7 Completeness: the room's entire exit set

DFS follow_calls=True from the 2.14 entry (s28_e.py, 2323 cmds) enumerates the
**complete** LOAD/RELOAD set reachable from the room:

| Site | Kind | Reachability |
|---|---|---|
| LOAD scene 10 `@0x08065d0a` | world map | Behind the dead destination menu only |
| LOAD scene 2 `@0x08065cf0` | Sunny hub | Behind the dead destination menu only |
| RELOAD 20 `@0x080669a6` | → 2.20 | Pakapaka tail; NPC absent at var125≥2 |
| RELOAD 15 `@0x08065e21` | → 2.15 | Closed loop (§2.6) |

No handler in 2.14 LOADs scene 10 directly, and no handler RELOADs to 2.1, 2.2,
or 2.7. At var125≥2 the only fireable handlers are SEL-7 (Panda), SEL-8 (ACT
tiles rows 14–16, cols 7–11), FACE SEL-2 (word-use), FACE SEL-3 (direction
interaction) — **none exits**.

---

## 3. What the live session actually did (for the record — NOT vanilla)

Per the pickup note (line 50), the completed Hamtast chain (QS7 `ba147f9d`,
QS8 `a5bb3e51`) did **not** use a vanilla exit from 2.14. The route was:
QS6 give (FLAG472=1) → **load QS2 (world-map savestate)** → one-shot
FLAG472=1 + FLAG137=0 + var125=6 → var15=8 → 2.8 → gate TEXTs → var125=7
(QS7) → F2 QS2 → var125=7 + FLAG137=0 + FLAG167=0 (pre-clear) → var15=14 →
2.14 → SEL-7 menu (predicate rejects) → item 1 Hamha → lesson → FLAG137=1,
var125=8 (QS8). The 2.14→2.8 leg was bridged by a **savestate load plus
one-shot RAM writes** (var15 router + var125/flag injection), i.e. external
intervention, because no vanilla edge exists. The blockers hit on the way —
Pakapaka re-run blocked (ent 19 absent), destination menu dead, pc-redirect to
LOAD scene 10 failed, "2.8 has NO SEL-7 tile" — are exactly the findings this
trace confirms (a) and (b), with (a)'s tile claim now corrected by §1.2/§1.5.

---

## 4. NO VANILLA ROUTE — the blocking evidence, step by step

The full vanilla route would have to be:
**2.14 (post-give, var125=6) → 2.7 → 2.8 (gate → var125=7) → 2.14 (lesson →
FLAG137=1, var125=8).**

| Leg | Status | Evidence |
|---|---|---|
| 2.14 → 2.7 (or → world map) | **BLOCKED — no vanilla edge** | §2.7: complete exit set is {dead menu LOADs, absent-NPC RELOAD 20, 2.15 loop}. Destination menu needs `[0x03002c40]=4` — no writer in ROM (§2.5). Pakapaka re-run needs ent 19 — absent from the var125≥2 reclist (§2.1). SEL-2 → 2.15 → only back to 2.14 (§2.6). All other handlers in-room (§2.4). |
| 2.7 → 2.8 (minecart) | Works (verified live) | Stand (20,38) facing north + X+Up simultaneously → SEL-1 handler `0x0805deb4` → RELOAD 8 `@0x0805def7` → 2.8. (Pickup note line 33; sunny trace §5.2.) |
| 2.8 gate (var125=6 → 7) | Works (verified live) | Gate `0x08066c54`, sole caller `@0x0805f6de`; needs var125==6 AND FLAG472==1 AND FLAG165==0; SETVAR var125=7 `@0x08066c88`. (§1.4.) |
| 2.8 → world map | **Works — vanilla-viable** | Feet SEL-7 tile (20–22, 26–28) installed unconditionally (§1.1–1.2) → handler `0x0805ed9b` → menu item 4 → `0x0805f21b` → LOAD scene 10 `@0x0805f24b`. (§1.3.) Pending only the live re-verification in §1.5. |
| World map → 2.14 | Works (verified live) | var15=14 + var108=2 → X → 2.14 (world-map router; used live throughout the session). |
| 2.14 SEL-7 lesson at var125=7 | Works (verified live) | Predicate rejects (flags 0) → menu → item 1 Hamha → lesson sub → FLAG137=1, var125=8. (§2.4.) |

**The route fails at its first leg and at no other.** Everything downstream of
leaving 2.14 is vanilla-viable (the 2.8 return included). The verdict is therefore
precise: **Hamtast is vanilla-blocked by exactly one missing edge — an exit from
2.14 at var125≥2.**

---

## 5. Minimal intervention needed (gap statement — NO patch designed)

The gap is one missing exit edge from 2.14 at var125≥2. Any *one* of the
following would close it (stated as the gap, not as a designed ROM patch — the
choice and implementation need a user decision, per the driver rules):

1. **Ent 19 (Pakapaka) in the var125≥2 reclist** (`0x080674e0`): restores the
   Pakapaka re-run → RELOAD 20 → 2.20 → bridge north → 2.2 → SEL-5 → world map
   → var15=7 → 2.7 (the sunny trace's Route A, steps 2–9, whose later legs are
   all live-verified). This is the smallest change in *effect*: it re-enables an
   exit the game already contains, gated only by the NPC's absence.
2. **A writer of 4 to `[0x03002c40]`** (or any other way to reach face-dispatch
   selector 4 in 2.14): restores the destination menu → pick 9 → LOAD scene 10
   (world map). Larger in effect (it would enable the menu in every room).
3. **Any new RELOAD edge out of 2.14** (e.g. a SEL handler reloading to 2.7):
   a new exit, not a restoration.

Without one of these (or equivalent), the vanilla player who gives at var125=3
and reaches var125=6 is **soft-locked in 2.14**: they can walk the room, use
words, and re-trigger the SEL-7 menu (dialogue only at var125=6), but they
cannot reach the minecart, the gate, or the lesson. Note the sequencing trap
this creates: the *optimal* give (all 3 boards at var125=3 → 6 in one give,
per the corrected give rule) is exactly the give that strands the player in
2.14 — the player who gives "correctly" is the one who gets stuck.

**For the driver / AP logic:** until a user decision lands, Hamtast (id 167)
cannot be treated as vanilla-reachable end-to-end. The gating draft
(`hamtast_id167_gating_draft_2026-11-12.md`) must carry this blocker alongside
the (boards + strap + Spat-defeated) gate: the items gate the *mechanism*, but
the 2.14 exit is a separate, currently unmet precondition. The live workaround
used for QS7/QS8 — savestate + one-shot var15/var125/flag writes via the world
map — is an intervention, not a vanilla route, and must not be encoded as one.

---

## 6. Corrections to prior traces (from this trace)

1. **Sunny trace Route A step 1 is dead** (`sunny_exits_trace_2026-11-12.md`
   §6): the Pakapaka re-run at var125=4 cannot work — ent 19 is absent from
   the Panda-only reclist `0x080674e0` installed at var125≥2 (§2.1). The
   trace's "static confirmation" (the fragment has no var125 gate) is true but
   moot. Already corrected live (pickup note line 36); now confirmed statically.
2. **Sunny trace §5.3 "gate checks only FLAG472/FLAG165" is wrong:** the gate
   also requires var125==6 (JNE `@0x08066c54`) — already corrected live (pickup
   note line 34); re-stated here with the gate decode (§1.4).
3. **"2.8 has NO SEL-7 tile" (MEMORY.md / pickup note line 50) is wrong for
   feet tiles:** the ACT SEL-7 tile exists at (20–22, 26–28), installed
   unconditionally (§1.2). The "face" half of the claim is correct (no FACE
   SEL-7 tile). Most likely cause: the stride-48 live dump of the 30-wide map
   (§1.5). The 2.8 return leg is therefore vanilla-viable, pending the live
   re-verification recipe in §1.5.
4. **"SEL-1 row 12" (pickup note line 48; task wording):** no SEL-1 tile exists
   at row 12 in any 2.14 ROM blob; the only FACE SEL-1 is at row 22 in the
   var416==2 blob (not installed post-give) (§2.3). The live observation likely
   reflects a live-patched map or a misread of the FACE SEL-2 strip starting at
   row 12. No verdict depends on it.
5. **"SEL-3 … open[s] the generic menu" (task wording):** the SEL-3 handler
   `0x08065d54` opens no menu — it is a direction-held in-room interaction
   (§2.4).

## 7. Open items / residual uncertainties (labelled, not guessed)

- **Live re-verification of the 2.8 SEL-7 tile (the one open live check):**
  re-dump 2.8's live attr map with **stride 30** (not 48) and confirm `0x0007`
  at (20–22, 26–28); then stand on (21,27) + X → menu → item 4 → world map.
  If the tile is absent live despite the static install, the OP35/RECORDS
  semantics need re-examination — no static evidence points that way.
- **2.8 ent 27 identity:** the reclist's two ent-27 SEL-2 records were not
  identified (which NPC, exact tile). Irrelevant to the SEL-7 answer (no SEL-7
  NPC exists), but the SEL-2 handler (generic menu) is the only NPC interaction
  in 2.8 besides the tiles.
- **The var416==2/4 dispatcher branches:** unreachable from a fresh 2.14 entry
  (var416 is reset to 0 on all entry paths, §2.1). Whether any mid-visit
  re-dispatch can reach them is unestablished; it does not affect the post-give
  verdict.
- **The "row 46 cols 10–21" FACE SEL-2 strip (pickup note line 48):** exists in
  no ROM blob; the confirmed SEL-2 trigger is the col-31 rows 12–19 strip in
  the var125≥2 blob. Both lead to the same place (RELOAD 15 → 2.15 loop).
- **The 8 unwalked `0x03002c40` literals** (ARM native code) were classified by
  location, not re-disassembled; the "no writer of 4" conclusion rests on the
  prior report's native disassembly plus this trace's walked-command census
  (all 191 literals accounted for; 8 op `0x42` commands, none targeting the
  address).

## 8. Probe scripts (all in `~/workspace/hamtaro/`, outputs to stdout)

- `s28_a.py` — 2.8 entry/main loop, feet SWITCH n=12, entry-tree OP35/RECORDS,
  gate-caller scan, `0x0805f6de` context.
- `s28_b.py` — 2.8 SEL-7 handler + SWITCH, `0x0805f21b`, all 12 feet handlers.
- `s28_c.py` — 2.8 setup routine start/callers, OP35 `@0x0805f6a8` blob
  inventory, reclist `0x0805f720`, entry CALLs, face-dispatch region,
  full-call-tree inventory, menu-item-target DFS.
- `s28_d.py` — setup routine full decode, OP35 w/h calibration, blob
  inventories at widths 30/60, subroutines `0x0805f319`/`0x0805f302`.
- `s28_e.py` — 2.14 dispatcher region, OP35 `@0x080673ac` blob, dispatcher
  callers, 2.14 entry, entry-tree OP35/RECORDS/CALLs, full-call-tree inventory.
- `s28_f.py` — 2.14 blobs (`0x082ae5c0`/`0x082aea40`/`0x082ae7fc`) SEL
  inventories, entry helpers, dispatcher CALL-site contexts, SEL-7/SEL-1/SEL-8
  handlers, menu-target DFS, `[0x03002c40]` literal census.
- `s28_g.py` — SEL-7/SEL-1/SEL-8 menu item targets (linear), SEL-3 handler,
  predicate `@0x08065f95` operands, dispatcher-caller routine, entry-helper
  continuations, compact census, 2.15 entry + feet SWITCH + var34 scan.
- `s28_h.py` — dispatcher reachability (DFS membership), var125 SWITCH targets,
  routine `0x0806708a` refs, Digdig routine `0x084ae8c1` DFS, menu-open routine
  `0x084a9eee` DFS, 2.15 SEL-2 handler + var34=65496 `@0x0806793f`, unwalked
  literals.
- `s28_i.py` — 2.8 SEL-11 item target `0x0805f24d`, Digdig path `0x0805f211`,
  2.14 face target `0x08065cc8`, shared fragment `0x08065fec`, BFS call chain
  entry → dispatcher, `0x08067040`–`0x0806708a` region, entry-helper-2 chain.

## References

- `var125_56_and_28sel7_trace_2026-11-12.md` (+ Correction Addendum):
  var125 chain, give rule (var125 += boards set), 2.8 gate, evaluator decompile.
- `board_respawn_trace_2026-11-12.md` (+ Reconciliation Addendum): no board
  respawns; Boss's board post-Spat (FLAG400).
- `sunny_exits_trace_2026-11-12.md`: 2.14 SEL table, destination menu,
  2.15 verdict, 2.7 minecart, 2.8 gate/return (Route A step 1 now refuted;
  §5.3 gate description now corrected; SEL-7 return now confirmed statically).
- `hamtast_id167_gating_draft_2026-11-12.md` (+ Revisions): id 167 gating
  options; needs this trace's blocker added before finalizing.
- `flag165_census_2026-11-09.md`: give predicate, clear sub, 2.8 gate.
- `var96_writer_report.md`: `[0x03002c40]` writer census (191 literals, writers
  0/1/2/3 only) — re-verified here.
- `pocket_to_2_10_report.md` §2.4: 2.8 SEL-7 item 4 as a direct world-map load
  (no Digdig routine, no destination menu).
- `sesame_lesson_2026-11-07.md` §6: 2.8 is 30×38; SEL-6 FACE row 37 → 2.7;
  SEL-5 FACE row 12 → 2.9.
- `s27_e2.py`: corrected-stride attr census (tile decoding convention; 2.8 blob
  `0x08295eb8` at stride 30).
- `dynamic_testing_pickup_2026-11-06.md` (lines 33, 36, 48, 50): live history
  used for reconciliation (minecart boarding, ent-19 absence, 2.15 dead, QS7/QS8
  via QS2 + one-shots).
