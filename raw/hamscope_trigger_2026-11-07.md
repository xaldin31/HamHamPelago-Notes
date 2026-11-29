# Hamscope trigger in Wild Woods 6/13 — static trace

**Date:** 2026-11-07
**Scope:** static only. No emulator, no BizHawk, no live game state, no repo files touched.
**Base ROM:** `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`
**Probes:** `hamscope_trig_a.py`–`hamscope_trig_j.py` + `hamscope_trig_b2.py` (in `~/workspace/hamtaro/`)
**Prior report this resolves §7 of:** `~/workspace/hamtaro/lesson613_2026-11-06.md`
**Method:** hamtools events walker (`g11_lib.py`: `events.walk`, `command_roots`, `dfs`, `linear`, `decode`) + Capstone Thumb disassembly + raw-byte census + LZ77 decompression of candidate attr blobs + opcode-dispatch-table handler disassembly.

---

## 0. Verdict (read this first)

**There is NO SEL=12/13/14 trigger reachable from a normal 6/13 entry — not a tile, not a room-data spawn, not an ungated record.**

- **§1 (attr map):** the 6/13 attr map contains **zero** tiles with selector 12, 13, or 14 (Tile A or Tile B). The map is installed by op 0x07 (LZ77), not op 0x35.
- **§2 (entity spawn):** ents 32/33/34 are **not** spawned from room data at load. The 6/13 `data_ptr` block is a native/callback pointer table, not an entity table. The only six op 0x0F placements of ents 32/33/34 in 6/13 are **cutscene-resume** placements, all gated on **3 ≤ VAR176 < 5** — and in live play VAR176 == 1 after Wait-Q, so the gate never passes. VAR176 == 4 is only written by the cutscene itself (0x080bf0dd), i.e. **after a SEL=12/13/14 trigger has already fired — circular**.
- **§3 (gates):** no VAR176 / FLAG675 / FLAG694 gate blocks the *initial* trigger, because there is no initial trigger to block. The attr install is unconditional; the SEL=12/13/14 handlers contain no VAR176 gate. The gates sit entirely on the *production* of SEL=12/13/14 (the resume placements).
- **§4 (live recipe): there is none from a normal entry.** Do not sweep tiles for SEL=12/13/14 — the attr map proves there is nothing to find.
- **One open hypothesis (NOT established): stale entity positions persisting across RELOAD.** `Scene_Load` frees the previous scene's buffers and mallocs a fresh entity table; malloc does not zero, so if the heap reuses the same block, ents 32/33/34 keep the previous room's positions and the 6/13 record scan would use them. This is the only unexcluded mechanism, and §4 gives the precise live test (read the entity table on 6/13 entry; sweep the south-east quadrant). If that test fails, **Hamscope has no traced live path from a normal 6/13 entry**, and the FLAG390/H1 plan needs rethinking (see §7).

---

## 1. The 6/13 attr map — no SEL=12/13/14 tiles

### 1.1 Which blob, and how it is installed

- The 6/13 attr map is the LZ77 stream at **`0x083aea88`**, **4608 bytes** = 48 rows × 48 cols × 2 bytes.
- It is installed by **op 0x07 at `0x080bfb05`** in the 6/13 room init (src `0x083aea88` → dst `0x0201e2d0`, the attr-map RAM base).
- **Op 0x07 = LZ77-decompress src → dst.** Handler at `0x0800177c` (found via the opcode dispatch table at `0x08467434`); disassembly (Capstone, Thumb, correct file offset `0x177c`) shows it copies the 8 operand bytes, remaps dst if ≤ 0xf via a table, then `BL 0x080e5614` — the LZ77 decompressor (the same routine op 0x35's handler uses). So op 0x07 is a full-stream LZ77 decompress.
- **Correction to the lesson613 assumption:** 6/13's attr map is **not** installed by op 0x35. No op 0x35 → `0x0201e2d0` exists anywhere in 6/13 code (probe A). Rooms with a single attr map use op 0x07 (6/5, 6/6, 6/10, 6/13, 6/15, 6/16, 6/17, 6/19); rooms with variants use op 0x35 (6/11, 6/12, 6/14, 6/18, 2.9).
- The blob is referenced **exactly once** in the ROM, at `0x080bfb06` (the op 0x07 src operand). Its decompressed content **matches the live RAM dump exactly** — the `0xf940` value at col 41, rows 12–16 is decisive.

### 1.2 Full census of `0x083aea88` (Tile A = bit 10, low 6 bits; Tile B = bit 11, bits 6–9)

| Selector | Type | Value | Tiles | Location |
|---|---|---|---|---|
| 2 | Tile B | `0xf880` | **48** | row 46, cols 0–47 (6/13 → 6/9 exit) |
| 4 | Tile B | `0xf900` | **22** | col 46, rows 10–31 (6/13 → 6/12 exit) |
| 5 | Tile B | `0xf940` | **5** | col 41, rows 12–16 (6/13 → 6/6 exit) |

- **Tile A selectors: NONE.** There are no Tile A (AUTO, walk-onto) selectors anywhere in the 6/13 attr map.
- **SEL=12: NONE. SEL=13: NONE. SEL=14: NONE.** No Tile A and no Tile B tile carries selector 12, 13, or 14.
- The three exits above are exactly the three exits already known live (6/13 → 6/9 / 6/12 / 6/6). Nothing else is in the map.

### 1.3 Controls (the census method is validated)

- **6/12 blobs reproduce the live-known 6/12 map:** blob1 `0x083a9884` (3648 B) has A2 edges, A3 east strip cols 38–42, A4 row 36; blob2 `0x083a9a80` adds A15/A16. This matches the live 6/12 attr dump, so the decompression + census pipeline is correct.
- **6/14 blobs:** blob1 `0x083b348c` (3116 B) has A1 (28 tiles) and A2 (15 tiles); blob2 `0x083b3618` adds A8/A9.
- **Gap scan:** 11 LZ77 streams lie in `[0x083a9a80, 0x083b348c)`: `0x083a9a80` (3648), `0x083a9d74` (16384), `0x083aca14` (2528), `0x083acf64` (5664), `0x083adabc` (1088), `0x083adfdc` (2048), `0x083ae328` (2048), `0x083aea88` (4608 — the attr map), `0x083aecc8` (23232), `0x083b29d0` (2048), `0x083b2c68` (2048). **Only `0x083aea88` matches the live 6/13 attr map.**
- **The other gap blob `0x083acf64` (5664 B) is NOT an attr map** — noisy values, wrong length — and it is loaded by **op 0x06** in the VAR176-gated OP06 block (referenced once, at `0x080bf94b` as the op 0x06 operand). It is not a tile source for SEL=12/13/14.

### 1.4 Op 0x20 is a tilemap descriptor, not a SEL trigger (do not mistake it for one)

- The 6/13 entry init contains one op 0x20 at **`0x080bfb2a`**, operand `[0x0a, 0x0d, 0x00, 0x00, 0x01, 0x40, 0x01, 0x20, 0x01, 0xd0, 0xe2, 0x01, 0x02]`.
- Its handler (0x08002b30, via dispatch table `0x08467434` + 0x20×4) reads 5 bytes then copies 8 bytes into the operand buffer at `0x030005e8`. The 8 bytes decode as **u16 X=320, u16 Y=288, u32 attr_ptr=`0x0201e2d0`**.
- Across the whole ROM, op 0x20 follows **one rigid template**: `b0=0x0a, b1=0x0d (or 0x00), b2=0, b3=0 (or 0x0c), b4=0x01 (or 0x03/0x81)` + `[X, Y, 0x0201e2d0]`, with (X,Y) varying per room — (320,288), (240,160), (240,280), (280,224), (240,256), (240,288), (240,224), (312,288), (256,288), (240,168), (320,168), (240,192), (320,280), (240,240), (328,192). **230 op 0x20 commands** in the ROM, all of this form.
- This is a **room tilemap descriptor** (dimensions + attr-map pointer), not a record installer and not a SEL trigger. Its `b1=0x0d` (13) is a descriptor field that appears in most rooms; it does **not** produce SEL=13 when standing anywhere (the parent's live sweep found SEL=0 throughout 6/13). Do not treat op 0x20 as the reclist.
- **Open detail:** the descriptor's (X,Y) = (320,288) for 6/13 does not equal the 48×48 attr-map dimensions (320px = 40 tiles, 288px = 36 tiles). What X/Y mean (camera/scroll bounds? walkable area?) is not established. It does not affect the trigger verdict.

---

## 2. Ents 32/33/34 are NOT spawned from room data at load

### 2.1 The 6/13 data_ptr block is a native/callback table, not an entity table

- **Subscene-table base corrected:** scene 6's table starts at **`0x084670a0`** (6/0), 16 bytes per entry. **6/13 is at `0x08467170`**: entry_fn `0x080be920`, data_ptr `0x084a6e78`, w2 `0x10202425`, w3 `0x13100d0a`. (6/14 is at `0x08467180`, data_ptr `0x080c13d0` — the 19 callbacks.)
- The data_ptr block at **`0x084a6e78`** is:
  - `[0] = 0x15` (21), `[1] = 0`,
  - `[2..21] = 20 code pointers`: `0x0802da7d, 0x0802da8d, 0x0802dab1, 0x0802dac1, 0x0802dad1, 0x08045bb5, 0x0802dae1, 0x08045bfd, 0x08042021, 0x0804530d, 0x08045441, 0x0802db21, 0x0802db35, 0x0802db49, 0x0804091d, 0x08040335, 0x080407cd, 0x0804006d, 0x0803fff5, 0x0802db6d`,
  - `[22] = 0, [23] = 2, [24] = 0xfffe, [25] = 0, [26] = 0xfffe0000, …`
- It contains **no entity IDs, no coordinates, no spawn data**. It is a native/callback pointer table. It is referenced **exactly once** in the ROM, at `0x08467174` (the subscene-table entry). **Ents 32/33/34 are not spawned from room data.**

### 2.2 Op 0x0F layout — corrected

- Op 0x0F (PLACE ENT) is **14 bytes**: `+0` opcode `0x0f`, **`+1` u8 entity**, `+2` u8 flags/type, `+3` u8, `+4` u16 x (pixels), `+6` u16, `+8` u16 y (pixels), `+10` u32 anim pointer.
- **Correction:** the entity is a **u8 at +1**, not a u16 at +1 (reading u16 gives `0x0120`/`0x0121`/`0x0122` = 288/289/290 — wrong). Confirmed by the ent-16 placements (u8 = `0x10` = 16), ents 10/13 at `0x080bfb0e`/`0x080bfb1c`, and the ROM-wide census.
- Its handler is at `0x080021c0` (dispatch table + 0x0f×4 → `0x080021c1`). It calls `0x0800ae4c`, `0x0800b018`, `0x0800b02c`, `0x0800b054` (per-entity setup) and `0x0800af00` (positioning, with the x/y u16s shifted into 16.16 fixed-point).

### 2.3 The complete 6/13 ent 32/33/34 placement table — all six are cutscene-resume only

All six use anim `0x0866d0b0`, b2=1, b3=114. All are gated on **3 ≤ VAR176 < 5** (plus the per-path gates noted). Coordinates are pixels (divide by 8 for tiles).

| Address | Entity | Position (px) | Position (tile) | Path | VAR432 | VAR40 | Extra gates |
|---|---|---|---|---|---|---|---|
| `0x080bfca9` | 34 | (88, 0) | (11, 0) | FLAG234==1 | 1 | — | FLAG694==0, VAR180==0 |
| `0x080bfcbc` | 33 | (0, 80) | (0, 10) | FLAG234==1 | 2 | — | FLAG694==0, VAR180==0 |
| `0x080bfccf` | 32 | (0, 0) | (0, 0) | FLAG234==1 | 3 | — | FLAG694==0, VAR180==0 |
| `0x080bfde7` | 32 | (0, 0) | (0, 0) | FLAG234==0 | 3 | default (not 9, not 12) | VAR180==0, VAR19≠3 |
| `0x080bfe79` | 33 | (0, 80) | (0, 10) | FLAG234==0 | 2 | 9 | VAR180==0, VAR19≠3 |
| `0x080bfecd` | 34 | (88, 0) | (11, 0) | FLAG234==0 | 0 | 12 | VAR180==0, VAR19≠3 |

- **Note:** `0x080bfecd` (ent 34, FLAG234==0 path, VAR40==12) was **missed by the walker-based census** — the walker never decoded it as a command. It was found by a raw-bytes check. The walker does not reliably decode every op 0x0F; the table above is the raw-bytes-verified complete set for 6/13.
- **The resume dispatch (FLAG234==0 path):** from `0x080bfb57` the init goes `0x080bfcf5` (op 0x16/0x17, CALL `0x084aa082`, op 0x13, BR var19==3) → `0x080bfd30` dispatch on VAR40: BR var176==2 → `0x080bee25` (different sub-path, no zone placement); BR var40==9 → ent-33 block (via `0x080bfdfa` SETVAR var432=2); BR var40==12 → ent-34 block (via `0x080bfe8c` SETVAR var432=0); fall-through → ent-32 block (via `0x080bfd6a` SETVAR var432=3 → SWITCH n=1 → `0x080bfdb2`).
- **The resume dispatch (FLAG234==1 path):** the `0x080bfb98` tail handles it. If FLAG675==1: op 0x10/0x3e, ent 23 placed at (0,0) at `0x080bfbf1`, ent 16 moved to (0,0) at `0x080bfbff` (hidden), then SEL=VAR432 SWITCH → `0x080bfc72`. If FLAG675==0: the `0x080bfc72` block gates (VAR176≥5 / VAR176<3 / FLAG694==1 / VAR180≥1 → skip), then SEL=VAR432, SWITCH n=3 (1-based) → the three placements above.
- **VAR40 is the "last subscene" var** — every subscene entry sets VAR40 to its own number; 6/13 sets 13 at `0x080bef56` and at init exit `0x080bfee6`. So which entity the resume places depends on the **entry route**: from 6/9 (VAR40==9) → ent 33; from 6/12 (VAR40==12) → ent 34; from anywhere else → ent 32.
- **The 6/13 init places ents 28/29/30/31/16/10/13 but never touches slots 32/33/34** outside the resume paths above. No clear step for slots 32/33/34 was identified in the init.

### 2.4 Scene_Load frees and re-mallocs the entity table (the stale-entity mechanism)

- `Scene_Load` (`0x080009f8`, even address; disassembled directly) **frees 5 pointers** (calls `0x0800ab24` = free on five nonzero pointers) and then **mallocs new buffers**, including one of size `entry[8] × 0x68` bytes (`0x68` = 104 = the entity struct size) and one of `entry[8] × 8` bytes. The result of the `×0x68` malloc is stored to a global (the entity-table pointer).
- For 6/13, `entry[8]` is the low byte of w2 (`0x10202425`) = **`0x25` = 37** entity slots. (6/12: `0x2f` = 47; 6/6: `0x26` = 38.)
- **The entity table is freshly allocated on every Scene_Load.** malloc does **not** zero memory. Whether stale entity data persists depends on whether the heap allocator returns the same block the previous scene's table occupied — which depends on the heap's free-list state and the differing sizes (6/12's table is 47×0x68, 6/13's is 37×0x68). **This is not determinable statically.** It is the one unexcluded mechanism (see §4).
- The RELOAD handler (`0x08001dbc`) just calls `Scene_Load` (plus `0x08001458`/`0x0800108c` for scenes 1–8, then `0x0800ace4`/`0x0800ad0c`). There is no entity clear in the RELOAD handler itself.
- The two natives in the 6/13 entry were disassembled (correct even file offsets — native addresses carry the Thumb bit): **NATIVE `0x0802e26d`** (init) is a **text/callback lookup** (searches a 16-byte-entry table by ID, calls `0x0802e0cc` with indices `0x19`/`0x1a`); **NATIVE `0x08020769`** (RECORDS tail / entry) copies 8 operand bytes and does a table lookup-and-store (a state init). **Neither places or clears entities.**

---

## 3. VAR176 / FLAG675 / FLAG694 gates on the initial trigger

### 3.1 The attr install is unconditional

All init paths converge on the op 0x07 at `0x080bfb05` (fall-through from `0x080bfb01`, JMP `0x080bfaf5`, direct BR var176≥2 → `0x080bfb05`, which only skips the ent-16 placement). **No VAR176/FLAG675/FLAG694 gate on the attr map.** The map simply contains no SEL=12/13/14 tiles.

### 3.2 The SEL=12/13/14 handlers contain no VAR176 gate

- `0x080beb3b` (SEL=12): op 0x3b, NATIVE `0x0802d8d1`, JMP `0x080beb86` → SETVAR var432=0, SETWORDVARs var34=56, var35=112, var36=96, var37=112, CALL `0x080bf0a9`.
- `0x080bebc4` (SEL=13): SETVAR var432=2, SETWORDVARs 128/96/168/96, CALL `0x080bf0a9`.
- `0x080bec05` (SEL=14): SETVAR var432=3, SETWORDVARs 160/96/200/96, CALL `0x080bf0a9`.
- **No VAR176 gate in any handler.** FLAG196 (Slingshot) is downstream (in the fragment), not on the trigger. The gates are entirely on the *production* of SEL=12/13/14 (the resume placements in §2.3).

### 3.3 The resume gate, in full

The only way ents 32/33/34 get placed in 6/13 is the resume paths, which require **all of**:

- **3 ≤ VAR176 < 5.** VAR176's complete writer list (exactly 5, re-confirmed):
  - `=3` at `0x080be938` — **dead code** (live play shows it does not run; VAR176 reads 1 after Wait-Q, and 6/13 entry does not RELOAD to 6/9).
  - `=1` at `0x080bed43` (Wait-Q lesson).
  - `=4` at `0x080bf0dd` (inside the Hamscope cutscene `0x080bf0a9` — i.e. **after** a SEL=12/13/14 trigger).
  - `=5` at `0x080bf515` (aim completion).
  - `=2` at `0x080c1b52` (6/15).
  - **Live state: VAR176 == 1 (after Wait-Q).** So 3 ≤ VAR176 < 5 ⟺ VAR176 == 4 in live play, and VAR176 == 4 requires the cutscene to have already started. **Circular.**
- **VAR180 == 0.** VAR180's complete writer list (exactly 2): `=0` at `0x080bc307` (root 6.10); `=1` at `0x080bf564` (root 6.13, in the aim-completion region — marks the sequence complete, blocking re-trigger). VAR180 == 0 on a normal entry.
- **VAR19 ≠ 3** (FLAG234==0 path) or **FLAG694 == 0** (FLAG234==1 path). FLAG694 is set by the cutscene `0x080bf0a9` and cleared by the entry sub; FLAG675 is set at `0x080bf3fd` on fragment entry and cleared by the entry sub.
- **FLAG675 / FLAG694 are cleared on entry** by the entry sub `0x080bf897` (clears FLAG674/675/694/679 = 0), so the fragment gate is open on a normal entry. This does not help, because there is no trigger to pass through it.

### 3.4 VAR176 == 2 branches elsewhere

If VAR176 == 2, the dispatch at `0x080bfd30` branches to `0x080bee25` — a different sub-path with **no zone placement**. VAR176 == 2 is written only in 6/15 (`0x080c1b52`) and is not the live state.

### 3.5 Caller census (the cutscene has no other entry)

- The cutscene `0x080bf0a9` has **exactly THREE callers ROM-wide**, all in the SEL=12/13/14 handlers (`0x080bebba`, `0x080bebfb`, `0x080bec3c`).
- The Hamscope lesson `0x080bf040` has **exactly ONE caller** (`0x080bf40a`, inside the fragment).
- CALL `0x080b1ff6` (init, shared by 6.11/6.12/6.13/6.15/6.16/6.17/6.19) is trivial (OP06, OP06, OP05, RET) — no entity placement.
- **There is no other script path into the cutscene or the lesson.**

---

## 4. Live recipe — there is none from a normal entry; the one testable hypothesis

### 4.1 No recipe from a normal entry

From a normal 6/13 entry (VAR176 == 0 or 1, FLAG234 == 0), **there is no tile to stand on, no entity to face, and no record to walk into that produces SEL=12/13/14.** The parent's live sweep (13+ pins, walked east 20 and north 25 cells, SEL reads 0 everywhere) is consistent with this — the sweep was looking for something that does not exist in the map or the room data. **Do not re-sweep tiles.**

### 4.2 The open hypothesis: stale entity positions persisting across RELOAD

`Scene_Load` frees the old entity table and mallocs a fresh one, but malloc does not zero (§2.4). If the heap reuses the same block, ents 32/33/34 keep the **previous room's** positions, and the 6/13 record scan (which runs every frame and overwrites the selector on a hit) would use them. The 6/13 init never touches slots 32/33/34, so stale data there would survive the whole visit.

**Previous rooms' ent 32/33/34 placements (verified by op 0x0F census):**

| Previous room | Entity | Position (px) | Position (tile) |
|---|---|---|---|
| 6/12 | 32 | (128, 216) | (16, 27) |
| 6/6 | 32 | (216, 0) | (27, 0) |
| 6/6 | 33 | (216, 0) | (27, 0) |
| 6/6 | 34 | (248, 0) | (31, 0) |
| 6/9 | 32 | (240, 80) | (30, 10) |
| 6/9 | 34 | (240, 104) | (30, 13) |

(6/6 places ents 32/33/34 in four separate sub-paths at the same coordinates; 6/9 places them in several sub-paths at (240,80)/(240,104)/(240,152)/(240,112)/(160,88) for ent 32 and (192,128) for ent 34. The table above lists the most common / first placements.)

**Predicted SEL zones if stale positions persist** (assuming each record's rect is anchored at the entity position with offset (0,0) — see open item §6.3 — and using the reclist extents from lesson613: rec0/ent 32 = 256×336, rec1/ent 33 = 336×336, rec2/ent 34 = 256×336; room is 48 cols × 40 rows):

| Entry route into 6/13 | Predicted zone | Predicted SEL |
|---|---|---|
| From 6/12 (the parent's actual route) | ent 32 at (128,216) → x[128,384), y[216,552) → **cols 16–47, rows 27–39** | **14** |
| From 6/6 | ent 32 at (216,0) → cols 27–47, rows 0–39; ent 33 at (216,0) → cols 27–47, rows 0–39; ent 34 at (248,0) → cols 31–47, rows 0–39 | 14 / 13 / 12 (overlap — scan order decides, see §6.2) |
| From 6/9 | ent 32 at (240,80) → cols 30–47, rows 10–39; ent 34 at (240,104) → cols 30–47, rows 13–39 | 14 / 12 (overlap) |

**Live test A (decisive, read-only):** on 6/13 entry, read the entity table for slots 32/33/34. Entity address = `u32le(0x03002d88)` + slot × `0x68`; position is at +`0x18` (x) and +`0x20` (y), both **16.16 fixed-point** (value = pixels × 65536). If slot 32 reads x≈128×65536, y≈216×65536 (from a 6/12 entry), stale entities persist. If slots 32/33/34 read (0,0) or garbage-but-zero, they do not. Also read the record table if possible — the record-scan buffer is staged at `0x030005e8` (operand buffer).

**Live test B (sweep, only if Test A shows stale positions):** from a 6/12 entry, walk Hamtaro into the south-east quadrant (cols 16–47, rows 27–39) and watch the SEL (`0x03001fac`). Do **not** X-press to test records — the record scan is proximity-based (it runs after the tile selector and overwrites the selector on a hit); standing in the zone should make SEL read 14. From a 6/6 entry, sweep the east side (cols 27–47, rows 0–39).

**Coverage note:** the parent's reported sweep (13+ pins + east-20/north-25 walk from the west-edge entry) covered the **north-west**; it does not establish coverage of the south-east quadrant (cols 16–47, rows 27–39), which is where the 6/12-entry stale zone lies. If the sweep's exact pin coordinates (in the parent's session, not in this trace) did cover that quadrant and found SEL=0, that argues **against** stale persistence — but the coverage is not established here, so the hypothesis stands as the one open lead.

**The (28,8) NPC sighting is inconclusive:** the parent sighted a white/grey hamster NPC near (28,8) in 6/13 that matches no traced 6/13 placement (closest is ent 31 at (25,7)). 6/12 places ent 10 and ent 13 at tile (23,8) (`0x080be4c3`, `0x080be54c`) — same row, 5 tiles west of the sighting. Neither candidate matches exactly; the sighting neither confirms nor excludes stale entities. (6/12 also places ent 16 at (28,24) and (41,18), ent 42 at (24,6), ent 19 at (7,30)/(7,17), ent 27 at (32,0), ent 28 at (23,28), ent 29 at (35,30), ent 30 at (7,10), ent 22 at (13,20), ent 10 at (39,16), ent 13 at (40,16), ent 10 at (7,39), ent 13 at (7,37).)

### 4.3 If the stale-entity test fails

If slots 32/33/34 read (0,0) on 6/13 entry **and** the south-east sweep finds SEL=0, then **Hamscope has no traced live path from a normal 6/13 entry**. The FLAG390/H1 plan (learn Hamscope in 6/13 → select it in the 6/14 SEL=7 menu → FLAG390) cannot be executed by the natural route, and the plan needs rethinking — see §7.

---

## 5. Corrections to prior reports

1. **Op 0x07 = LZ77-decompress src → dst** (handler `0x0800177c`, `BL 0x080e5614`). 6/13's attr map is installed by op 0x07 at `0x080bfb05`, **not** op 0x35. (lesson613's §7 framed the trigger search around "op 0x35 installs the attr map" — that premise is wrong for 6/13.)
2. **Op 0x0F entity = u8 at +1**, not u16 at +1. Full layout: `+0` opcode, `+1` u8 entity, `+2` u8, `+3` u8, `+4` u16 x, `+6` u16, `+8` u16 y, `+10` u32 anim. (14 bytes.)
3. **The 6/13 data_ptr block `0x084a6e78` is a native/callback pointer table, not an entity spawn table.** It contains no spawn data.
4. **Subscene-table base is `0x084670a0`** (6/0); 6/13 is at `0x08467170` (entry_fn `0x080be920`, data_ptr `0x084a6e78`, w2 `0x10202425`, w3 `0x13100d0a`).
5. **The `0x080bfecd` ent-34 placement (FLAG234==0, VAR40==12) was missed by the walker-based census.** The walker does not reliably decode every op 0x0F; the six-placement table in §2.3 is the raw-bytes-verified complete set.
6. **Op 0x20 is a room tilemap descriptor, not the reclist installer.** The reclist (ent 32/33/34 records) is a data table; its pointer/encoding is not decoded in this pass (see §6.4). Do not cite op 0x20 at `0x080bfb2a` as installing the SEL=12/13/14 records.
7. **VAR176 RAM = `0x02003A40`** (already corrected in lesson613; re-confirmed here — `0x02003B40` is VAR432).
8. **Wait-Q and Hamscope are separate triggers, not chained** (already corrected in lesson613; re-confirmed: the Wait-Q subroutine RETs at `0x080bf03f`; Hamscope starts at the next address `0x080bf040`).

---

## 6. Open items (labelled, not guessed)

1. **Stale-entity persistence across RELOAD** — the one unexcluded mechanism. Decidable live only (Test A/B in §4.2). Static analysis cannot determine the heap's block reuse.
2. **Record-scan order (first-match vs last-match).** The scan (`0x08007e28`) runs after the tile selector and overwrites the selector on a hit. Whether the first or the last matching record wins determines which SEL is produced in overlap zones (e.g. the 6/6-entry east side, where ents 32/33/34 overlap). Not decoded in this pass.
3. **Reclist record rect offsets.** The predicted zones in §4.2 assume each record's rect is anchored at the entity position (offset (0,0)). The 6/14 Forked Branch record had a nonzero offset (16,32), so 6/13's rects may too. The reclist pointer encoding is not decoded (see 4), so the offsets are not established. The live test settles the zones regardless.
4. **Reclist pointer / op 0x20 operand encoding.** Op 0x20's operand is 13 bytes and installs a tilemap descriptor, not the reclist. Where the 6/13 reclist (13 records + terminator) lives in ROM/RAM and how it is referenced is not decoded in this pass. (The record-scan buffer is staged at `0x030005e8`; the small-ID table is at `0x03002ba0`, a RAM pointer populated at runtime.)
5. **The op 0x20 descriptor's (X,Y) = (320,288) for 6/13** vs the 48×48 attr map. The meaning of X/Y is not established.
6. **Heap behaviour of `Scene_Load`'s malloc/free** (`0x0800aa20` / `0x0800ab24`) — whether the same entity-table block is reused across a RELOAD. Not determinable statically.
7. **Natives `0x0802e26d` / `0x08020769`** were disassembled at the correct (even) file offsets and are a text/callback lookup and a state init respectively — neither is an entity clear. Their full call graphs were not traced; no further entity-relevant behaviour is expected from them.

---

## 7. Implications for FLAG390 / H1

- **H1 (Hamscope → FLAG390)** requires Hamscope to be learned in 6/13 first. If the stale-entity test (§4.2) fails, Hamscope is unreachable from a normal 6/13 entry by any traced mechanism, and H1 cannot be tested by the natural route.
- The TAS deep analysis already weakened H1's literal form (no Down×10 menu navigation in the movie; best remaining candidate is the D×6 select at 54.9 min, which would be the 7th menu item, not Hamscope at row 10). Combined with this trace, the trigger word for FLAG390 may not be Hamscope at all — or may be reached by a route this trace has not found.
- **Not traced here, for the parent to weigh:** whether any other room/entry route sets VAR176 == 4 (which would open the resume placements); whether a native (rather than a script) can set the script PC into the cutscene; whether the Hamscope lesson is reachable from a different subscene. None of these were established in this pass and none should be assumed.
- **What is solid regardless:** the FLAG390 subroutine itself (`0x080c0d2b`, FLAG390=1 at `0x080c103e`, sole script entry BR var197==1 at `0x080c0b5f`), the SEL=7 12-item menu in 6/14, and the wait handler at `0x080c0a72`. The open question is only how the beehive dispatcher region (`0x080c0acf`–`0x080c0cf9`) is first entered — and this trace shows the Hamscope leg of that path has no natural entry point in 6/13.

---

## 8. Reference data used

- **VAR RAM:** byte vars at `0x02003990 + N`. VAR176 = `0x02003A40`. VAR180 = `0x02003A44` (by the same arithmetic: VAR176 + 4). VAR40 = last-subscene var. VAR432 = `0x02003B40`. VAR197 = `0x02003A55`. VAR209 = `0x02003A61`.
- **Flags:** FLAG672/673/674/675/676 byte `0x030021C4` masks `0x01`/`0x02`/`0x04`/`0x08`/`0x10`; FLAG688 byte `0x030021C6` mask `0x01`; FLAG694 byte `0x030021C6` mask `0x40`. FLAG196 byte `0x03002188` mask `0x10`. FLAG111 (Hamscope) byte `0x0300217D` mask `0x80`. FLAG140 (Wait-Q) byte `0x03002181` mask `0x10`.
- **Script engine:** PC `0x03002c50`, scene `0x03002c48`, subscene `0x03001f58`, SEL u16 `0x03001fac`, operand buffer `0x030005e8`, entity-table pointer `0x03002d88`, entity stride `0x68`, entity +`0x18` x / +`0x20` y (16.16 fixed-point).
- **Key addresses:** 6/13 entry `0x080be920`; attr install op 0x07 `0x080bfb05` (blob `0x083aea88` → `0x0201e2d0`); op 0x07 handler `0x0800177c`; LZ77 decompressor `0x080e5614`; opcode dispatch table `0x08467434`; op 0x0F handler `0x080021c0`; op 0x20 handler `0x08002b30`; `Scene_Load` `0x080009f8`; RELOAD handler `0x08001dbc`; cutscene `0x080bf0a9`; Hamscope lesson `0x080bf040`; SEL handlers `0x080beb3b` / `0x080bebc4` / `0x080bec05`; entry sub (flag clear) `0x080bf897`; VAR176==2 branch target `0x080bee25`.
- **VAR176 writers (complete, 5):** `=3` `0x080be938` (dead code), `=1` `0x080bed43`, `=4` `0x080bf0dd`, `=5` `0x080bf515`, `=2` `0x080c1b52`.
- **VAR180 writers (complete, 2):** `=0` `0x080bc307`, `=1` `0x080bf564`.
- **VAR432 writers (complete, 9):** `0x0805f0c5`=2, `0x0805f1e6`=1 (2.8); `0x080affcc`=0 (5.33); `0x080beb86`=0, `0x080bebc7`=2, `0x080bec08`=3, `0x080bfd6a`=3, `0x080bfdfa`=2, `0x080bfe8c`=0 (6.13).
