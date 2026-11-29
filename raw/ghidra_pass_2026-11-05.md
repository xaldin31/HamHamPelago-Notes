# Ghidra static-analysis pass — 2026-11-05

Research pass on Hamtaro: Ham-Ham Heartbreak (GBA, USA AH3E) for the
Archipelago world `xaldin31/HamHamPelago`. Static only (hamtools walker +
selective Ghidra make-func/decompile, no full auto-analysis). Nothing was
written into the repo.

Confidence labels: **confirmed** (decompile + walker agree, or byte-level
evidence), **likely** (strong static evidence, one source), **open**
(unresolved).

## 0. Corrections to prior records (important)

### Opcode 0x0d / 0x0e handler addresses were swapped in the mapping doc

Decompiles settle it (agreeing with `kb/event_scripts.md`, disagreeing with
the Ghidra symbol names and with `mapping_progress_2026-10-31.md`):

- **op 0x0d = RELOAD subscene within the current scene** (operand = subscene
  u8). Handler `0x08001dbc`: `Scene_Load(*0x03002c48, operand)` — loads
  (current scene from RAM, operand subscene). Ghidra symbol calls this
  "Op0e_LoadScene" — the symbol name is wrong.
- **op 0x0e = LOAD scene** (operand = scene u8, subscene 0). Handler
  `0x08001df8`: `Scene_Load(operand, 0)`; if operand or current scene is 9 it
  also calls `func_0x08000be0(2)`. Ghidra symbol calls this
  "Op0d_ReloadSubscene" — also wrong.

Consequence: the mapping doc's claim that "the 297 walked 0x0e sites with
operand 10 are subscene-10 loads inside their own scenes, not area warps" is
**wrong**. Op 0x0e operand 10 **is** a load of scene 10 (world map),
subscene 0. This is consistent with the Sandy Bay report's usage
(LOAD scene 10 = world map).

### Op 0x20 operand layout (corrects the census "reclist" reads)

`kb/event_scripts.md` + decompile of handler `0x08002b30`:

| Offset | Size | Meaning |
|---|---|---|
| +0x01–+0x04 | 4×u8 | player/companion entity indices |
| +0x05 | u8 | initializer options |
| +0x06, +0x08 | 2×u16 | map/coordinate limits |
| +0x0a | u32 | map collision-data pointer (can use pointer-register indirection) |
| +0x0e | u32 | interaction-record pointer-list source |

The earlier census read `u32(a+1)` as a "reclist pointer" — that was wrong
(it produced values like `0x0000000d` / `0x0000000a`). The real pointer-list
source is at **+0x0e**. The initializer copies 32 pointer slots to RAM
`0x030021e0`; scanners stop on a null pointer or an entity index beyond the
scene's count. Op 0x4d (`0x08003cbc`) changes one pointer slot
(operands: u8 slot, u32 pointer).

## 1. Fun Land (scene 3) — census

Scene 3 array `0x08466b90`, 23 subscenes (3/0–3/22). Per-room DFS (no CALLs
followed; see `g2_census.py`). 3/0 and 5/0 are hub routers (see §2).

### Room list (entry → notable terminals)

- **3/0** `0x0806f29c`: MENU count=6, RELOAD 1–22 (router; same shape as
  4/0 and 5/0).
- **3/1** `0x0806f500`: LOAD scene 9 (`0x0806fd9f`), LOAD scene 10, LOAD
  scene 3, FLAG367=1, FLAG691=1, FLAG703/704/705/716. CALL award-routine
  `0x080d0fb0` at `0x0806f5fe`.
- **3/2** `0x080706bc`: LOAD 10/3, FLAG330=1, FLAG710. CALL award at
  `0x080709d6`.
- **3/3** `0x08071804`: LOAD 10/3, FLAG684. CALL award at `0x08071b5d`.
- **3/4** `0x08072340`: LOAD 10/3, FLAG364=1, FLAG674=0. CALL award at
  `0x0807261e`. **Batch AddRocksAnimated ×5** (see §1.3).
- **3/5** `0x080733f0`: LOAD 10/3. CALL award at `0x08073600`.
  **Batch AddRocksAnimated ×1** (see §1.3).
- **3/6** `0x08074c20`: LOAD 10/3, FLAG676=1, FLAG677/678. CALL award at
  `0x08074e92`. **Batch AddRocksAnimated ×3** (see §1.3).
- **3/7** `0x08075a7c`: **AWARD VAR79=10** at `0x080764f3` (selector 10,
  non-AP), award prelude CALL `0x084aabe4` at `0x080764da`, FLAG234=1,
  FLAG258=1, FLAG698/699. LOAD 10/3.
- **3/8** `0x08076ea0`: LOAD 10/3, FLAG234/365/370/692. CALL award at
  `0x08076f66`.
- **3/9** `0x080778d0`: LOAD 10/3, FLAG344/349/375/682. CALL award at
  `0x08077b60`.
- **3/10** `0x08078c10`: LOAD 10/3, FLAG351/682/683/708/718. CALL award at
  `0x08078e57`.
- **3/11** `0x08079c40`: **AWARD VAR79=13** at `0x0807a3c5` (selector 13,
  non-AP), prelude at `0x0807a3c0`, FLAG233=1, FLAG258=1, FLAG325/366/686/
  695/696/697/711/714/715, **WORD VAR118=54** at `0x0807a45f` (word 54).
  LOAD 10/3.
- **3/12** `0x0807b590`: LOAD 10/3, FLAG372/375/406/694/700/701/702.
  CALL award at `0x0807b83e`. **Selector 8 (couple 8, Sandy/Maxwell) is in
  this room's range** — see §1.2.
- **3/13** `0x0807dafc`: FLAG403=1, RELOAD 12. (15 commands — small room.)
- **3/14** `0x0807dc80`: LOAD 10/3, FLAG336/681. CALL award at `0x0807def2`.
- **3/15** `0x0807f79c`: FLAG369=1. (No LOAD 10 — no world-map exit found.)
- **3/16** `0x0807fed0`: LOAD 10/3, FLAG234/373/457/691. CALL award at
  `0x0807ff92`.
- **3/17** `0x08080770`: **AWARD VAR79=11** at `0x08081a96` (selector 11 =
  couple 7 Robot/Inventor), prelude at `0x08081a7d`, FLAG234=1, FLAG258=1,
  FLAG331=1, **FLAG388=1 at `0x0808180b`** (Boo pending — sole write,
  confirmed), FLAG680. LOAD 10/3. See §1.2.
- **3/18** `0x080826f0`: LOAD scene 9 (`0x080833b4`), LOAD 10/3,
  FLAG363/368/369/430/453/689. CALL award at `0x080829ee`.
- **3/19, 3/20**: entry `0x0804d420` (shared handler): LOAD scene 10 only.
- **3/21** `0x08083799`: FLAG688=0, RELOAD 10.
- **3/22** `0x08083ef6`: FLAG358=1. (No LOAD — no world-map exit found.)

Note: many rooms contain a direct CALL to the award routine `0x080d0fb0`
in their reachable region. That does **not** by itself mean the room awards
a couple — the CALL is often in shared tail code reached by the DFS. Only
rooms with an explicit `VAR79=N` write (3/7, 3/11, 3/17, and 3/12 via
§1.2) are award sites.

### 1.1 Couple 7 (Robot/Inventor, selector 11) — confirmed in 3/17

- `VAR79=11` at `0x08081a96` (op 0x2d, var 0x79, value 11), preceded by
  the award prelude CALL `0x084aabe4` at `0x08081a7d` and followed by
  `FLAG258=1` and CALL award-routine `0x080d0fb0` at `0x08081a9e`.
  **Confirmed.** This matches couples.json (couple 7 area = Fun Land).
- The exact NPC/menu trigger inside 3/17 was **not** pinned: the only
  control-flow referrer into the FLAG388/award region found in the walked
  set is a local branch at `0x0808199a` (op 0x32 → `0x0808198b`). The award
  code is reached via the room's main loop / a CALL chain, not a direct
  jump. **Open.**

### 1.2 Couple 8 (Sandy/Maxwell, selector 8) — confirmed in 3/12

- Bytes at `0x0807cae5`: `2d 79 00 08` = op 0x2d, var 0x79, value 8 →
  **VAR79=8**. Followed by `13 07 01 ba 52 6c 08` (op 0x13), then
  `46 02 01 01` = FLAG258=1, then `1e b0 0f 0d 08` = CALL award-routine
  `0x080d0fb0`. **Confirmed** (matches the Sandy report's address).
- The room DFS did not reach it (it is entered via a CALL chain, not
  jump/branch/switch from the entry). The exact NPC/menu trigger is
  **open**.

### 1.3 FLAG386 readers/consumers

- FLAG386=1 is written **exactly once**, at `0x080951b8` (Sandy 4/12
  Pashmina handler). **Confirmed** (whole-ROM op 0x46 census).
- Readers (op 0x33 flag branches on 386): only one site —
  `0x08051a8f`, sense=0, target `0x08051aa0`. This is inside a
  **pending-flag promotion ladder** at `0x08051a8f–0x08051b4f` that
  branches (sense=0) on pending flags 386, 387, 388, 389, 390 and area
  flags 70, 69, 68, 66, 67, 65 in a chain. **Likely** the world-map
  unlock transfer (the consumer of the pending flags).
- A second chain at `0x080507c4–0x080507e4` branches (sense=1) on area
  flags 70, 69, 68, 66, 67 — **likely** the world-map area-selection /
  availability check. (Notably it does not test 64, 65, or 71.)

### 1.4 Batch AddRocksAnimated — the "event word array" identified

Decompiled `Event_AddRocksAnimated` (`0x0804b1e8`, thumb):

- The script operand's first u16 is copied to RAM `0x03001180` (the
  **start index**). At all 10 batch sites this is `0x22` = **34**.
- The rock types are read from the **word-variable array**
  (`0x0201d0b0` base, literal at `0x0804b224`): type = u16 at
  `0x0201d0b0 + (start_index + i) * 2`, i.e. **word vars 34, 35, 36, …**.
- The count is read from `*(u16*)(0x0201d0b0 + 0xc)` = **word var 6**.
- It calls `Menu_AllocateRockRecord(type)` for each, sets transient
  flag 0x13 = 1 on success (0 on full), then runs the animation.

So the "event word array" is the **word-var array**: before each batch
call, the calling script sets word var 6 = count and word vars 34+ =
rock types (via op 0x2e set-word-var). **Confirmed** by decompile +
literal resolution.

Concrete (count, types) groups found by tracing op 0x2e writes
immediately before each batch call (word vars 34–38 are shared scratch
also used for coordinates, so only the small values next to a batch call
are rock types; branch structure means the exact pairing of a batch call
to its group is **likely**, not certain, where several groups precede
several calls):

| Site | Room | Group (count, types) |
|---|---|---|
| `0x080731e7` | 3/4 | 1× type 22 (var6=1 @`0x080731ba`, var34=22 @`0x080731bf`) |
| `0x0807325e` | 3/4 | 2× type 25, 25 (var6=2, var34=25, var35=25) |
| `0x08073270` / `0x080732ec` / `0x080732fe` | 3/4 | one of these is 3× type 8, 8, 8 (var6=3 @`0x080732ab`, var34–36=8); the other two reuse earlier groups — **open** |
| `0x080744e9` | 3/5 | 5× type 11 (var6=5 @`0x08074445`, var34–38=11) |
| `0x08075894` | 3/6 | 1× type 24 (var6=1 @`0x08075867`, var34=24 @`0x0807586c`) |
| `0x08075969` / `0x0807597b` | 3/6 | one is 5× type 11 (var6=5 @`0x0807591e`, var34–38=11); the other is **open** |
| `0x080ad95b` | 5/30 | 5× type 9 (var6=5 @`0x080ad946`, var34–38=9) |

Other (count, types) groups seen in the same rooms but not yet paired to
a batch call: 3/4 — 3× type 29 (var6=3, var34–36=29 @`0x0807434b` is
3/5's range; in 3/4 the groups are 1×22, 2×25, 3×8); 3/5 — 3× type 29,
2× type 25, 1× type 18, 5× type 11 (only the 5×11 is paired to the
single 3/5 batch call; the 3×29 / 2×25 / 1×18 groups may feed a
different grant path or be dead branches — **open**).

Single AddRock (`0x0804af41`, thumb) sites re-verified (29 total with
batch): 19 single sites match the mapping doc exactly (Sunny 2.8 types
28/26, 2.12 type 22, 2.13 types 29/28/24, 2.19 type 15, 2.23 types 24/29;
Sandy 4.13 types 16/9, 4.15 type 14; Boo 5.1 types 29/27, 5.7 types
18/27/28, 5.16 type 21; Wild 6.11 type 21). The earlier census found
zero because it searched for the even address `0x0804af40` — the operand
carries the thumb bit (`0x0804af41` / `0x0804b1e9`).

## 2. Boo Manor (scene 5) — census

Scene 5 array `0x08466e40`, 38 subscenes (5/0–5/37). Per-room DFS as
above. 5/0 is a router (MENU count=6, RELOAD 1–37).

### Room list (entry → notable terminals)

- **5/0** `0x08099dcc`: MENU count=6, RELOAD 1–37 (router).
- **5/1** `0x0809a06c`: LOAD 10/5, FLAG181/182/672/673. CALL award at
  `0x0809a3cc`. **Rock: single AddRock type 29 @`0x0809ad98`, type 27
  @`0x0809adcc`.**
- **5/2** `0x0809b0ec`: LOAD 10/5, FLAG314/454. CALL award at `0x0809b36d`.
- **5/3** `0x0809bb50`: **AWARD VAR79=15** at `0x0809c004` (selector 15 =
  couple 11 Go-P/Closet Girl), prelude at `0x0809bfff`, FLAG233=1,
  FLAG258=1, FLAG677=1, **WORD VAR118=32** at `0x0809c0a1` (word 32,
  Dingding). LOAD 10/5, RELOAD 34/4.
- **5/4** `0x0809c820`: LOAD 10/5, FLAG186/233/234/687/718,
  WORD VAR118=71 at `0x0809ce2c`. CALL award at `0x0809c8e9`.
- **5/5** `0x0809d810`: LOAD scene 9 (`0x0809d9ee`), LOAD 10/5,
  FLAG23/483/706. CALL award at `0x0809d8c9`.
- **5/6** `0x0809de20`: LOAD 10/5, FLAG23/484/704. CALL award at
  `0x0809deda`.
- **5/7** `0x0809e4a0`: LOAD 10/5. CALL award at `0x0809e569`.
  **Rock: single AddRock type 18 @`0x0809e955`, type 27 @`0x0809e99a`,
  type 28 @`0x0809e9df`.**
- **5/8, 5/35, 5/36**: entry `0x0804d420` (shared handler): LOAD scene 10
  only.
- **5/9** `0x0809efec`: LOAD 10/5, FLAG183. CALL award at `0x0809f352`.
- **5/10** `0x0809f860`: LOAD 10/5, FLAG234/359/687. CALL award at
  `0x0809f923`.
- **5/11** `0x080a01ac`: LOAD 10/5, FLAG674/675/686. CALL award at
  `0x080a0474`.
- **5/12** `0x080a0f94`: LOAD 10/5, FLAG23. CALL award at `0x080a1071`.
- **5/13** `0x080a15f8`: LOAD 10/5, FLAG23/713. CALL award at
  `0x080a16d1`.
- **5/14** `0x080a1c80`: **AWARD VAR79=12** at `0x080a2ae7` (selector 12 =
  couple 10 Strong Couple), prelude at `0x080a2ace`, FLAG16=1
  (`0x080a29eb`), FLAG234=1, FLAG258=1, FLAG347=0, FLAG356/679. LOAD 10/5.
- **5/15** `0x080a31e8`: LOAD 10/5, FLAG352/353/680/681/682/683/688/689/
  709/710. CALL award at `0x080a34df`.
- **5/16** `0x080a4408`: **AWARD VAR79=14** at `0x080a52da` (selector 14 =
  couple 12 Howdy/Dexter), prelude at `0x080a52c1`, FLAG234=1, FLAG258=1,
  FLAG690/691/692/693/719. LOAD 10/5. **Rock: single AddRock type 21
  @`0x080a4b28`.**
- **5/17** `0x080a5700`: LOAD 10/5, FLAG23/234/357/696. CALL award at
  `0x080a57bf`.
- **5/18** `0x080a5fe0`: LOAD 10/5, FLAG23/234. CALL award at
  `0x080a609b`.
- **5/19** `0x080a6650`: LOAD 10/5, FLAG234. CALL award at `0x080a6717`.
- **5/20** `0x080a7240`: LOAD 10/5, FLAG23. CALL award at `0x080a7315`.
- **5/21** `0x080a783c`: LOAD 10/5, FLAG16=0 (`0x080a8325`), FLAG347=1
  (`0x080a8329`), FLAG685. CALL award at `0x080a7b3f`.
- **5/22** `0x080a85e0`: LOAD 10/5, FLAG184/425/711. (No CALL award
  found — no award-routine CALL in its reachable region.)
- **5/23** `0x080a930c`: **LOAD scene 3** at `0x080a9f7f` (Boo → Fun Land
  exit), LOAD 10/5, FLAG363/456/458/694/695. CALL award at `0x080a968b`.
- **5/24** `0x080aa4b0`: LOAD 10/5. CALL award at `0x080aa669`.
- **5/25** `0x080aab34`: LOAD 10/5, FLAG714. CALL award at `0x080aabf5`.
- **5/26** `0x080aafe8`: LOAD 10/5, FLAG715. CALL award at `0x080ab0a5`.
- **5/27** `0x080ab470`: LOAD 10/5, FLAG234/354/686/687/717. CALL award
  at `0x080ab541`.
- **5/28** `0x080abff8`: LOAD 10/5. CALL award at `0x080ac0b5`.
- **5/29** `0x080ac4b0`: LOAD 10/5, FLAG234/687/708. CALL award at
  `0x080ac565`.
- **5/30** `0x080acae0`: **FLAG389=1 at `0x080ad75d`** (pending 389 —
  sole write, confirmed; see §2.2), FLAG434/435/482/707/720. LOAD 10/5.
  **Batch AddRocksAnimated ×1** at `0x080ad95b` = 5× type 9 (see §1.4).
  CALL award at `0x080ad137`.
- **5/31** `0x080ae464`: LOAD 10/5, FLAG327/361/697–703. CALL award at
  `0x080ae706`.
- **5/32** `0x080af1b0`: LOAD 10/5, FLAG23/712. CALL award at
  `0x080af36d`.
- **5/33** `0x080afe00`: LOAD 10/5, FLAG166=1 / FLAG167=1 / FLAG168=1
  (the three Board flags — all set in this room's reachable region at
  `0x080b05ab` / `0x080b0596` / `0x080b05b8`), FLAG185/188/362/371/476.
  CALL award at `0x080b01c3`. **Note:** the Board writes may be in shared
  tail code reached by the DFS rather than 5/33's own flow — treat as
  **likely**, not certain; verify by tracing which branch reaches them.
- **5/34** `0x080b0e2c`: LOAD scene 9 (`0x080b112c`), LOAD 10/5. CALL
  award at `0x080b101b`.
- **5/37** `0x080b1590`: LOAD 10/5. CALL award at `0x080b166e`.

### 2.1 Couple awards in Boo Manor — confirmed

| Selector | Couple (client map) | Room | VAR79 write |
|---|---|---|---|
| 15 | 11 Go-P / Closet Girl | 5/3 | `0x0809c004` |
| 12 | 10 Strong Couple | 5/14 | `0x080a2ae7` |
| 14 | 12 Howdy / Dexter | 5/16 | `0x080a52da` |

All three follow the standard pattern: award prelude CALL `0x084aabe4`,
then `VAR79=N`, then `FLAG258=1`, then CALL award-routine `0x080d0fb0`.
**Confirmed.** This matches couples.json (all three area = Boo Manor).
Exact NPC/menu triggers inside each room are **open** (same limitation as
Fun Land — reached via main-loop/CALL chains, not direct jumps).

### 2.2 FLAG389 (pending area flag) — sole write in 5/30

- `FLAG389=1` at `0x080ad75d` is the **only** op 0x46 write to flag 389
  in the whole ROM. **Confirmed.**
- Pending flags map 384→64, 385→65, 386→66 (Fun), 387→67 (Sandy),
  388→68 (Boo), 389→69, 390→70, 391→71. So 5/30 unlocks **area flag 69**.
  Which in-game area is 69 is **open** — the area-flag→area-name mapping
  is only pinned for 66=Fun, 67=Sandy, 68=Boo. (Candidates: Wild Woods,
  Hula Island, Spat Tower, Clubhouse, or scene 9.)
- FLAG389 is read by the promotion ladder at `0x08051ac2` (sense=0) and
  by the area-selection chain at `0x080507cc` (flag 69, sense=1).
- Related: `FLAG391=1` is written once, in Sunny scene 2 at `0x0806c24c`
  (area 71), and read by branches in scene 2 (`0x08066dc2`, `0x08066dde`,
  `0x08066ea5`, `0x08066ecd`, `0x080670f1`, `0x0806713e`, `0x0806b730`,
  `0x0806c22b`). `FLAG387=1` (Sandy pending) has three writers:
  `0x0804fe3b`, `0x08052c25`, `0x08052cac` (world-map/Clubhouse code).

### 2.3 Boo → Fun Land exit

- 5/23 loads scene 3 (Fun Land) at `0x080a9f7f`. **Confirmed.** This is a
  cross-area exit inside Boo Manor, not just a world-map return.
- Boo rooms that load scene 9: 5/5 (`0x0809d9ee`), 5/34 (`0x080b112c`).
  Fun rooms that load scene 9: 3/1 (`0x0806fd9f`), 3/18 (`0x080833b4`).

## 3. Scene 9 identity — Boutique Ham (outfit shop)

Scene 9 array `0x08467260`, 5 subscenes:

- **9/0** `0x080cbdb8`: hub/router — MENU count=6 (two menus at
  `0x080cbe81`, `0x080cbdd9`), RELOAD 1–4, FLAG16=1 at `0x080cbe44`.
- **9/1** `0x080cbf93`: roomdata `0x080ccd00`. LOAD scene 2, 3, 4, 5, 6, 7
  (at `0x080cc285`, `0x080cc28b`, `0x080cc291`, `0x080cc297`,
  `0x080cc29d`, `0x080cc2a3`); RELOAD 2/4; FLAG491.
- **9/2** `0x080ccd28`: RELOAD 1/4; text "You got [item]!" (`0x0846c5b4`).
- **9/3** `0x080df870`: roomdata `0x080e0270`. LOAD scene 0, 2, 3, 4, 5,
  6, 7; two RECORDS with misparsed reclist pointers (see §0 — the real
  pointer is at +0x0e, not +1).
- **9/4** `0x080cd930`: roomdata `0x080ce9a0`. LOAD scene 7 (`0x080cdcfb`);
  FLAG678=1; RELOAD 1/2. Very large dialogue block (text `0x084a1xxx`–
  `0x084a59xx`).

### Identification — confirmed for 9/3

Decoded with `hamtools text show` (glyph table confirmed):

- `0x084a5a98`: "[callback 01]Welcome to the **Boutique Ham**! Come in!♡
  [page]You can still buy [value] more thing."
- `0x084a5ae3`: same, "more things."
- `0x084a5be7`: "You know, you already have 30 outfits. You knew that,
  right? Make some room and try again."
- `0x084a5cf6`: "My apologies. We're completely out of everything!
  Please wait until we get more stock."

**Scene 9/3 is the Boutique Ham — the outfit shop (30-outfit cap,
stock system). Confirmed.** Scene 9 as a whole is therefore the
Boutique Ham area; 9/0 is its entrance/router. **Likely.**

### 9/1 — locked door / trapped voice (open)

9/1 text (decoded):

- `0x0846cae6`: "You don't have the key for this door."
- `0x084a18e0`: "It doesn't budge…"
- `0x084a1895`: "There's a voice… 'Eeeeeek! Heeeellp!'"
- `0x084a18bc` / `0x084a18c8`: "Krrrchnch!" / "…Krrrchnch… …Krrrchnch…"
  (digging/breaking sounds)
- `0x084a1858`: "…elp! …Whe…? …here me?"
- `0x084a186f`: "Huh? [name]! Did you hear something?"

So 9/1 has a locked door and a trapped voice you can hear (with digging
sounds). Which in-game event/room this is remains **open** — it is a
different room from the 9/3 shop counter, and its LOADs to scenes 2–7
suggest it is a transit room. The "Krrrchnch" digging sound is
consistent with a Digdig interaction, but no Digdig handler was found
there (see §6).

### 9/4 — George couple dialogue (no award write)

9/4 text (decoded):

- `0x084a1d9b`: "Hey! [name]! I think your girl has the right idea. I
  really like where I'm at. Well, not here! I mean… wherever…"
- `0x084a1e2a`: "Eeeek! George! That's embarrassing!♡"
- `0x084a1e54`: "Sorry, sweetie.♡" / `0x084a1e67`: "It's OK, George.♡"
- `0x084a1f83`: "Thanks for bringing George to me! It's always more fun
  to watch TV with someone you love!"

This is couple-flavoured dialogue (George), but the 9/4 census found **no**
`VAR79=N` award write and no FLAG258 write — so 9/4 is dialogue, not an
award site. Which couple "George" belongs to is **open** (no couple in
the client map is named George; it may be a non-AP pair or a nickname).

Note: LOAD scene 7 from 9/1, 9/3, 9/4. Scene 7's descriptor array
pointer duplicates scene 0's, so loading scene 7 reaches the shared
handler `0x0804d420` (VAR15=1, LOAD scene 10) — i.e. LOAD scene 7 ≈
return to the world map. **Likely.**

## 4. Sandy 4/5 (Seamore/Barrette) and 4/6 (Sea Captain) triggers — open

Award sites (from the Sandy report, re-confirmed by byte read):

- Selector 4: `VAR79=4` at `0x0808d526` (4/5 range).
- Selector 6: `VAR79=6` at `0x0808f220` (4/6 range).

What was established this pass:

- **Roomdata:** 4/5 roomdata `0x0808dd50` (first u32 `0x2c` = 44, then
  pointers `0x080244f9`, `0x08024515`, `0x08024531`, `0x0802454d`,
  `0x08024569`, `0x0802456d`, `0x08024589`); 4/6 roomdata `0x0808f47c`
  (first u32 `0x1c` = 28, then `0x0`, then pointers `0x08024ba5`,
  `0x08024bb9`, `0x08024bcd`, `0x08024be1`, `0x08024c35`, `0x08024c4d`).
  For comparison: 4/1 roomdata `0x08086470` (first u32 `0x40` = 64),
  4/12 roomdata `0x084a6c1c` (first u32 `0x1a` = 26). The first u32 and
  the pointer lists are **not yet decoded** — which pointer is the tile
  attribute blob is **open**.
- **Interaction records:** op 0x20 sites at `0x0808c9e7` (4/5) and
  `0x0808e11b` / `0x0808e132` (4/6). All three have collision pointer
  `0x0201e2d0` (RAM — map collision data is loaded to RAM, not a ROM
  pointer) and interaction-record source `0x00000000` = **pointer
  register 0** (indirect — the actual record list is in pointer register
  0, set elsewhere). So the trigger NPC/tile cannot be read directly
  from these sites; tracing what sets pointer register 0 before each
  op 0x20 is required. **Open.**
- **No op 0x50/0x43/0x60 scene-load in 4/5**; one op 0x50 at `0x0808ecab`
  in 4/6 (bytes `50 00 00 00 01 00 05 00` — operand layout unknown,
  **open**).
- Op 0x2f sites in 4/5 at `0x0808cceb` (`2f 00 a3 01 68 00 01 00`) and
  `0x0808cd3e` (`2f 00 68 00 a3 01 01 00`) — semantics not decoded,
  **open**.

The hypothesis that 4/5 and 4/6 are tile-selector triggered remains
**likely** (no interaction records in the scripts, award writes exist),
but the trigger tile/selector was **not** decoded — the attr blob was not
identified. Next step: decode the roomdata pointer lists (find which
pointer is the tile-attr map), or trace pointer register 0.

## 5. Sandy 4/12 Pashmina/Penelope award trigger — mostly open

Award sequence decoded byte-by-byte at `0x080951b8` (in 4/12's range,
entry `0x08094170`):

- `0x080951b3`: op 0x1c native call → `0x0804cef5`.
- `0x080951b8`: `46 82 01 01` = **FLAG386=1** (Fun pending; sole write,
  confirmed).
- `0x080951bc`: FLAG684=0. `0x080951c0`: FLAG312=1. `0x080951c4`:
  VAR52=6. `0x080951c8`: VAR424=0.
- `0x080951d0` / `0x080951d5` / `0x080951da`: CALLs to `0x084a9ff2`,
  `0x080d0138`, `0x08095650`.
- `0x080951df`: VAR230=0. `0x080951e3`: CALL `0x084b3f63`.
- `0x080951e8` / `0x080951ee` / `0x080951f4` / `0x080951fa`: op 0x10
  (entity animation) ×4.
- `0x08095200`: show text `0x0848d4f9`. `0x08095206`: CALL `0x084b428d`.
  `0x0809520b`: show text `0x0848d523`.
- `0x08095215`: FLAG641=0. `0x08095219`: VAR429=3. `0x0809521d`:
  FLAG695=1. `0x08095221`: CALL `0x080954d0`.
- `0x08095226`: CALL `0x084aabe4` (award prelude).
- `0x0809522b`: `2d 79 00 05` = **VAR79=5** (selector 5 = couple 5
  Pashmina/Penelope). **Confirmed.**
- `0x0809522f`: op 0x13. `0x08095236`: FLAG258=1. `0x0809523a`: native
  call `0x0804cef5`. `0x0809523f`: CALL `0x080954a1`. `0x08095256`:
  CALL award-routine `0x080d0fb0`.

What is **not** established: how execution reaches this subroutine.
There are **zero** control-flow referrers (jump / branch / switch /
call) into `[0x080951a0, 0x08095300)` in the whole walked set, and the
DFS from the 4/12 entry does not reach `0x080951b8` or `0x0809522b`
(379 commands reachable; the award is not among them). There is also no
op 0x26 (background context) in 4/12. So the award subroutine is entered
by a mechanism outside plain script control flow — **likely** via the
interaction-record system (an NPC record's handler CALLs it) or via a
CALL from a region the walker did not reach. **Open.**

4/12's own menus (for reference): nine op 0x24 menus — count=4 at
`0x08094269`, `0x0809428f`, `0x08094336`, `0x08094361`, `0x080943d5`,
`0x080943fb` (items ptr `0x084aab26`, pred ptr `0x084aab54`), and
count=6 at `0x08094308`, `0x080943a7`, `0x08094425` (items ptr
`0x08095b34`, pred ptr `0x08095b3a`). Which menu item (if any) leads to
the award is **open**.

## 6. Digdig word-use handler in Sandy Bay — none found

- Digdig is word id 4 (flag `0x4a` = 74, starter). **Confirmed** from
  `data/words.json`.
- There are **no** op 0x2a (word var → selector), op 0x2b (const 4 →
  selector), or op 0x29 (byte var 118 → selector) commands anywhere in
  scene 4 (`0x08084300–0x08099a7c`). So scene 4 scripts never read the
  used-word id (VAR118) into the selector. **Confirmed** (walker census).
- No LOAD scene 10 gated on Digdig was found in scene 4.
- Digdig appears as a **menu item** in word menus (op 0x24), e.g. the
  4/4 sel-12 menu (Hamha / Hif-hif / Tack-Q / Digdig / Lookie). Its
  effect there is local (a display/dig), not a scene transition.
- Conclusion: there is **no global Digdig word-use handler and no
  Digdig-gated scene transition in Sandy Bay**; Digdig use is handled
  per-menu/per-room. **Likely.** (The 9/1 "Krrrchnch" digging sounds
  suggest a Digdig interaction exists somewhere in scene 9, but no
  handler was found there either — **open**.)

## 7. Script-engine state — confirmed

Decompiles + KB + literal resolution:

| Quantity | RAM address | Evidence |
|---|---|---|
| Script PC (current command-stream address) | `0x03002c50` (u32) | Scene_Load stores the room entry here (`0x080009f8`); the CALL/return helper at `0x08002ae4` pops a saved address into it; the loader "installs the event pointer at `0x03002c50`" (kb). **Confirmed.** |
| Call stack (return addresses) | `0x03002c00` (array of u32) | `0x08002ae4` indexes it by the depth byte. **Confirmed.** |
| Call-stack depth | `0x03002be0` (u8) | Decremented by `0x08002ae4` on return; literal at `0x08002b24`. **Confirmed.** |
| Operand advance (bytes after opcode) | `0x03000014` (u32) | Set by each handler (e.g. SetFlag sets it to 3). **Confirmed.** |
| Handler status byte | `0x0300010` (u8) | Set to 0 by handlers (e.g. SetFlag, return helper). **Confirmed.** |
| Operand buffer | `0x030005e8` (3 bytes) | SetFlag copies its 3 operand bytes here. **Confirmed.** |
| Current scene | `0x03002c48` (u8) | Read by op 0x0d handler and Scene_Load; literal at `0x08001df4`. **Confirmed.** |
| Current subscene | `0x03001f58` (u8) | Written by Scene_Load; read by the save-load path. **Confirmed.** |
| Flag array base | `0x03002170` | `0x03002170 + (flag >> 3)`, bit `flag & 7`. **Confirmed.** |
| Byte-var base | `0x02003990` | Byte var N at `0x02003990 + N`. **Confirmed** (prior work). |
| Word-var base | `0x0201d0b0` | Word var N at `0x0201d0b0 + 2N`. **Confirmed** (AddRocks decompile). |
| Pointer registers | `0x03002ba0[]` (u32, index < 0x10) | Operand values < 0x10 index this array. **Confirmed** (events.py + KB). |
| Pointer slots (op 0x20 init) | `0x030021e0` (32 slots) | Copied by the op 0x20 initializer. **Confirmed** (KB). |

Opcode dispatch table: the handlers are `Event_Cmd*` functions; the
dispatch table itself was not located in this pass. The handler
addresses from `kb/event_scripts.md` were verified against decompiles
for 0x0d (`0x08001dbc`), 0x0e (`0x08001df8`), 0x1e CALL (`0x08002a70`),
0x1f RETURN (`0x08002af8`), 0x20 (`0x08002b30`), 0x46 SetFlag
(`0x08003b8c`).

**To trigger a cutscene directly (live-test lead, not yet verified):**
set the script PC `0x03002c50` to the cutscene's script address (e.g.
the 4/1 phase-C entry `0x080855b6`, or an award subroutine such as
`0x080951a4` for 4/12) while the game is in the right scene/subscene.
Caveats: the VM may also need the advance/status bytes
(`0x03000014` / `0x0300010`) in a consistent state, and a CALLed
subroutine expects a return address on the stack at `0x03002c00` with
depth `0x03002be0` — a bare PC write into the middle of a subroutine
will return to garbage. Prefer writing the PC to a *room entry*
address (which Scene_Load installs cleanly) or to a top-level script
that ends in a terminator. **This is a lead, not a verified method.**

## Open questions

1. Exact NPC/menu trigger for each Fun Land / Boo Manor award (3/17
   sel 11, 3/12 sel 8, 5/3 sel 15, 5/14 sel 12, 5/16 sel 14) — all
   reached via main-loop/CALL chains, not direct jumps.
2. How execution reaches the 4/12 award subroutine at `0x080951a4`
   (no control-flow referrer in the walked set).
3. 4/5 and 4/6 trigger tiles/selectors — attr blob not decoded;
   interaction records are via pointer register 0; roomdata pointer
   lists not decoded.
4. Which in-game area is area flag 69 (pending 389, written in Boo
   5/30) and area flag 71 (pending 391, written in Sunny scene 2)?
   Area-flag→area-name mapping is only pinned for 66=Fun, 67=Sandy,
   68=Boo.
5. Identity of scene 9/1 (locked door + trapped voice + digging) and of
   the "George" couple in 9/4 dialogue.
6. What sets pointer register 0 before the 4/5 and 4/6 op 0x20 sites,
   and which pointer in the roomdata lists is the tile-attr map.
7. Batch rock pairing: in 3/4, which of the five batch calls gets the
   3× type 8 group (and which reuse earlier groups)? In 3/6, which of
   the two remaining batch calls gets the 5× type 11 group? In 3/5,
   what do the 3× type 29 / 2× type 25 / 1× type 18 groups feed?
   (Needs a branch-aware trace, not a linear scan.)
8. The opcode dispatch table location (for a complete VM picture).
9. Whether the 5/33 Board-flag writes (166/167/168) are in 5/33's own
   flow or shared tail code reached by the DFS.
10. Op 0x50 operand layout (a scene-load opcode; one site in 4/6 at
    `0x0808ecab`).

## Files produced / used this pass

- This report: `~/workspace/hamtaro/ghidra_pass_2026-11-05.md`
- `~/workspace/hamtaro/g2_census.py` — per-room DFS census (scenes 3, 5, 9)
- `~/workspace/hamtaro/g3_followups.py` — flag census, referrer search,
  rock-site search
- Ghidra decompiles (via hamtools, selective make-func): `0x08001dbc`,
  `0x08001df8`, `0x08002ae4`, `0x08002b30`, `0x08003b8c`, `0x0804b1e8`,
  `0x080009f8` (Scene_Load), `0x08003a5c` (LoadSaveBlock)
