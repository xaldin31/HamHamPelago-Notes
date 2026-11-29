# Jar 3 / Jar 4 triggers — static trace

**Date:** 2026-11-08
**Scope:** static analysis only (hamtools `events.walk` + Capstone Thumb disassembly with literal-pool resolution). No emulator use, no ROM/repo modification. This regenerates a trace whose first report file was lost to a driver-run timeout; the full trace was redone from the ROM.
**Base ROM:** `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (local testing only).
**Prior report:** `~/workspace/hamtaro/beach_jar_triggers_2026-11-08.md` (mapping, confirmed).

## Verdicts

| Jar | Verdict | Procedure / blocker |
|---|---|---|
| **Jar 3** (4/4, FLAG177, SEL 14, Digdig) | **LIVE-CAPTURABLE in this lineage** — high confidence (static). | Stand at **(34,20)** (or (35,20)) in 4/4, press A → SEL=14 → jar menu → pick **Digdig** (item 4). No holder. The earlier failures stood on the wrong tiles. |
| **Jar 4** (4/5, FLAG178, SEL 4, Hif-hif) | **LIVE-CAPTURABLE in this lineage** — medium-high confidence (static). | The 0004 tile is gated on **VAR133 ≥ 4**. Advance VAR133 by re-entering 4/5 (1 step per entry, after arming via the SEL-11 Hamha event in 4/4). Then stand on the 0004 tile at **(21,5)** in 4/5, press A → SEL=4 → menu → pick **Hif-hif** (item 2). No ROM change or fresh save needed on the static evidence. The only unknowns are the current VAR133 / FLAG427 values (live-readable). |

Both jars can therefore be captured live in this lineage. The pending user decision (accept static trace + live captures vs. fresh save / flag injection) is narrowed: Jar 3 needs only a correct stand tile, and Jar 4 needs only the VAR133 chain. Neither needs injection if the live attempts below succeed.

---

## Part 1 — Jar 3: why adjacent A-presses read SEL=0, and the safe trigger

### 1.1 The jar is an NPC record, not a tile

Jar 3 is **not** a tile selector. It is an NPC record in the 4/4 reclist at `0x080e289c`, pointed to by the reclist's first u32 (`0x080e288c`):

| Field | Value |
|---|---|
| Record address | `0x080e288c` |
| Entity | 22 (placed at px=240, py=0 — tile (30,0), north map edge) |
| SEL | 14 |
| Type | 0 = **distance** check (rec+4 == 0) |
| Flags | 0 (not skipped) |
| xoff / yoff | +20 / +148 (rec+8 / rec+0xa) |
| Radius | 16 (rec+0xc; radius² = 256) |

The 4/4 main loop (`0x0808aaad`) runs op 0x41 → `VAR96 = [0x03002c40]` (subtype byte) → `VAR96==0` → room SWITCH n=14 (`0x0808aadc`), where SEL=14 → `0x0808bbe4` (jar menu, Digdig → `0x0808bc0a` → FLAG177=1, FLAG300=1, FLAG302=1, FLAG316=1).

The per-frame path that produces SEL is, in order:
1. **Tile selector** native `0x0800761c` (Tile A = feet tile, Tile B = facing lookahead). It writes SEL only if the feet/facing tile carries a selector.
2. **NPC record scan** `0x08007e28`, which iterates the record pointers in `[0x030021e0]` (up to 32 slots, stops at first NULL). Per record: skip if record+6 bit 1 set; skip if entity b60 == 0; rec+4==0 → **distance check** `0x08007ed4`, else **rectangle check** `0x08007fa0`; if the check returns 0, skip; if A is NOT pressed, require record+6 bit 0; on a match, write SEL = record+2 (via `0x08007708`), write the entity index to `[0x03002164]`, return immediately (first match wins).

So SEL=14 can only come from the record scan matching the jar record. The tile selector cannot produce it (there is no 000e/040e tile in 4/4).

### 1.2 The distance check — and why the entity's position is a red herring

Distance check `0x08007ed4`: match iff **dist² < radius²**, where the centre is the entity origin plus the record offsets:

- Entity 22 origin: (240, 0). Entity centre = `((240<<16)+0x10000)>>16 = 241`, `((0)+0x18000)>>16 = 1`.
- **Jar centre = (241+20, 1+148) = (261, 149). Radius 16 (radius² = 256).**
- Player centre ≈ origin + (1,1). The player origin is `feet − (20,28)`; the pin places feet at `(col*8+4, row*8+4)`, so origin = `(col*8−16, row*8−24)` and centre = `(col*8−15, row*8−23)`.

The record's **yoff = +148** puts the interaction centre ~18.5 tiles **below** the entity. The entity sits on the north edge (row 0), but the match window is around **rows 20–23**. Standing next to / on top of the entity is ~18 tiles away from the centre — far outside the radius.

Why each earlier position failed (SEL=0):

| Position | Player centre | dist² to (261,149) | Result |
|---|---|---|---|
| (30,1) facing N | (225, 9) | (36)² + (140)² = 20896 | No match |
| (30,0) on the entity | (225, 1) | (36)² + (148)² = 23200 | No match |
| (29,0) facing E | (217, 1) | (44)² + (148)² = 23840 | No match |

(Exact numbers vary by ±1px with the fixed-point rounding; all are two orders of magnitude outside the radius.)

**It is NOT any of the suspected causes:**
- **Not a facing-direction rule** — the distance check ignores facing entirely.
- **Not a b60/visibility condition** — ent 22 has b60=1 and the record is active (flags=0).
- **Not the row-0 edge per se** — the entity being at row 0 is fine; the issue is purely the yoff=+148 centre.
- **Not the tile selector** — the feet tiles at those positions are 0x0000 (open floor), so the tile selector writes nothing and SEL stays 0.

**Correction to the earlier reading:** the A-presses near ent 22 **did** open a menu. pc `0x0808ae81` is **MENU+1** (the MENU op is at `0x0808ae80`, in the SEL=13 fall-through / generic case at `0x0808ae71`). SEL=0 falls through the room SWITCH to the generic 4-item menu; its picks go to SWITCH n=4 (`0x0808af3b/45/59/77`), none of which is the jar. The game was responding — the SEL was just 0 (generic menu) instead of 14.

### 1.3 The match window (simulated, corrected)

Simulating the exact fixed-point arithmetic of `0x08007ed4` (probe `jj_ak.py`), with the player origin validated against Jar 2 (see §1.4):

| Row | Matching tiles (dist² < 256) | Walkable? |
|---|---|---|
| 20 | **(34,20) d²=160, (35,20) d²=160** | **Yes** — attr 0x0000 (open floor) |
| 21 | (33,21), (34,21) d²=32, (35,21) d²=32, (36,21) | No — all **walls** (0xf000) |
| 22 | (33,22), (34,22) d²=32, (35,22) d²=32, (36,22) | No — all **walls** |
| 23 | (34,23), (35,23) | No — all **walls** |
| 19, 24 | none | — |

Walkability from the 4/4 base blob `0x08326ed8` (4609 bytes decompressed; rows 21–23 at cols 32–36 are 0xf000, rows 19–20 are 0x0000). The 0x08327150 patch region (rows 6–23, cols 0–10) does not cover these tiles.

**The only standable match tiles are (34,20) and (35,20), both d²=160 (margin 96 below the 256 threshold).** (An earlier sim used centre (260,148) — omitting the entity's +1/+1 fixed-point offsets — and wrongly listed (33,20) as a match; with the corrected centre (261,149), (33,20) is d²=288, outside the radius. Use (34,20) or (35,20) only.)

**No other record can steal the match at (34,20)/(35,20):**
- R1 (ent 22, sel 6, rectangle [184,344)×[8,48)): player origin y=136, not in [8,48). No match.
- R2 (sel 0, flags=2): skipped by the scan.
- Ent 26 (sel 10, distance, centre (21,25), radius 36): player centre (257,137) is far away. No match.
- Ent 25 (sel 7): not placed in 4/4 (b60=0 → skipped).
- Tile A at (34,20)/(35,20) = 0x0000; Tile B in every direction is 0x0000 or a wall (0xf000, bit 11 clear) — no Tile-B AUTO selector. So SEL=14 is the only SEL source at these tiles. The pin faces UP (north); Tile B north (34,17) = 0x0000, safe.

### 1.4 Method validation against Jar 2

The same record-decode + geometry method exactly predicts Jar 2's live behaviour: ent 21's record is a rectangle (xoff=8, yoff=8, right=32, bottom=16) → rect [224,288)×[112,160). Player at (32,18), origin (240,120) → inside → SEL=8 ✓ (captured live). Player at (32,16), origin_y=104 < 112 → no match ✓ (explains the live direction-dependence). This is what the Jar 3 window above is calibrated against.

### 1.5 Safe live procedure (no holder)

1. Load the staging checkpoint `sandy-44-jar3-staging-2026-11-08.State` (4/4, Hamtaro (37,15)). Verify speed ≈100% (OSD) before any input.
2. (Recommended) Read FLAG177 baseline with a fresh one-shot (new filename); expect 0.
3. Pin Hamtaro to **(34,20)** with `funland_workaround_auto` (pin file `/tmp/pin_target.txt` containing `34 20`). The pin faces UP; that is fine.
4. **Turn the pin OFF** (remove the pin file / stop the pin script) **before** pressing A. Do not leave any value-holder running.
5. Press A (X) once, short hold (~1.0 s at 100% speed). Expected: the jar menu opens (pc `0x0808bbe9`/`0x0808bbea`). If in doubt, verify SEL=14 with a fresh one-shot read.
6. In the 4-item menu [Hamha, Hif-hif, Tack-Q, Digdig], select **item 4 (Digdig)**. Expected: "You got a jar" text; FLAG177=1, FLAG300=1, FLAG302=1, FLAG316=1.
7. Advance text with plain X. **SAVE immediately** to a named checkpoint (`sandy-44-jar3-done-2026-11-08.State`), md5-verify, and update `current_state.txt`.
8. If the menu does not open: re-read SEL with a fresh one-shot (new filename), confirm the player is exactly at (34,20) (re-pin), and check FLAG177 has not already flipped. Try **(35,20)** as the alternate. **Do NOT use a continuous SEL holder.**

### 1.6 Why the SEL=14 holder crashed (and why it is never needed)

The continuous SEL=14 holder wrote SEL=14 every frame — including during the jar menu and cutscene. When Digdig was selected, the cutscene ran with SEL held at 14, corrupting the script VM state (pc garbage `0x33013324` / `0xad0c104a`). A holder is never safe through a menu or cutscene. The new procedure needs no holder because the distance check produces SEL=14 naturally when the player stands at (34,20)/(35,20).

---

## Part 2 — Jar 4: why the 0004 tile is absent in 4/5

### 2.1 NATIVE 0x08049835 is NOT the tile-setter (refuted)

Disassembled `0x08049834`: the native copies a u16 operand into `[0x03001180]` and stores it masked to `0x3ff` at `[0x03001f54]` (the input-bits variable). **It is an input setter, not a room-setup routine.** The "0x08049835 sets the jar tiles at runtime" hypothesis is **refuted**.

### 2.2 The actual mechanism: op 0x35 BLOBWRITE + the 4/5 blob-select

The 0004 tile is set by **op 0x35 BLOBWRITE** (the attr-map blob loader), gated by the 4/5 blob-select fragment at `0x0808dce7`:

```
0x0808dce7: load base blob 0x0832aa40 (23 rows, NO 0004)
            if VAR133 < 4 -> done (no 0004 tile)
            else if FLAG404==1:
                if FLAG405==1 -> done
                else CALL 0x0808dd40 (load blob 0x0832ac2c, HAS 0004)
            else (FLAG404==0):
                if FLAG405==1 -> CALL 0x0808dd36 (load blob 0x0832ad00, no 0004)
                else CALL 0x0808dd2c (load blob 0x0832ab5c, HAS 0004)
```

So **the 0004 tile appears iff VAR133 ≥ 4 AND FLAG405 == 0**. FLAG405 is set by the Jar 4 handler itself (sole writer `0x0808cc13`), so it is 0 pre-pickup. **The gate is VAR133 ≥ 4.**

The four 4/5 blobs (op 0x35 census, scene 4):

| Blob | Rows | 0004 present? |
|---|---|---|
| `0x0832aa40` (base) | 23 | **No** (0005 ×12, 0401 ×11, 0002 ×10 — matches the driver's live scan exactly) |
| `0x0832ab5c` | 16 | **Yes** — ×3 at (21,4), (21,5), (21,6) |
| `0x0832ac2c` | — | **Yes** — ×6 at (21,4–6) + (16–18,9) |
| `0x0832ad00` | — | No |

The driver's clean 4/5 entry loaded the base blob because **VAR133 < 4 at that entry**. The "clean re-entry sets the tile" hypothesis was wrong: a single entry advances VAR133 by at most 1, and only if the chain is armed (see §2.3). No op 0x35 writes the Jar 1 tile region or anything in 4/5's attr map other than the blob-select above.

**Correction to the beach-jar report:** the Jar 1 tile **is** in the 4/2 base blob `0x08321c38` (0x000d ×15 at rows 27–29, cols 30–34) — the prior inventory missed bare low values (it only counted 0x04xx). Jar 1's tile was present because 4/2's base blob contains it unconditionally; Jar 4's tile is in a *conditional* blob gated on VAR133. That is the whole difference.

### 2.3 The VAR133 chain (whole-ROM writer census — only 4 writers)

| VAR133 value | Writer | Fragment / condition |
|---|---|---|
| **=1** | `0x0808b721` | Tail of the **4/4 SEL-11 case** (`0x0808b679`, the Hamha event — a multi-TEXT cutscene). Also sets VAR136=4. This is the Gasp-P arming. 4/4 room SWITCH n=14 (`0x0808aadc`): SEL=11 → `0x0808b679`. |
| **=2** | `0x0808d21c` | Tail of the **4/5 entry fragment `0x0808ce7c`**. Called on every 4/5 entry (setup CALL `0x0808c7ff`) but returns immediately unless VAR133==1. If VAR133==1, it plays the Gasp-P lesson cutscene (CALL `0x0808d580`: teaches Gasp-P VAR118=72/FLAG142 and a second lesson VAR118=22/FLAG92) and sets VAR133=2, VAR56=3. |
| **=3** | `0x0808c8b8` | **4/5 entry machine** (`0x0808c8a1`). If VAR133==2 **and FLAG427==1**, sets VAR133=3. |
| **=4** | `0x0808d4ff` | Tail of the **4/5 entry fragment `0x0808d25b`** (a long cutscene). Called on every 4/5 entry (setup CALL `0x0808c7ff`) but returns immediately unless VAR133==3. If VAR133==3, it plays the cutscene and sets VAR133=4, VAR22=0, VAR56=0, then CALLs `0x0808dd2c` to load the 0004 blob (`0x0832ab5c`). |

Each 4/5 entry therefore advances VAR133 by **exactly 1** (once armed). Entries needed after arming: VAR133=1 → 3 entries; =2 → 2 entries; =3 → 1 entry.

**FLAG427** (required for the 2→3 step): sole writer `0x0804fe0b`, in the Sandy Bay check-in fragment (sets FLAG387, VAR56=4, FLAG427=1, FLAG360). The check-in already happened in this lineage (FLAG67=1, player is in Sandy Bay), so **FLAG427=1 is highly likely** — labelled assumption, to be verified live by reading FLAG427 before starting the chain. FLAG427 is also read at `0x0808bb51` (4/4 SEL-12 dialogue branch).

**Current VAR133 in this lineage is UNKNOWN** (needs a live read). The driver entered 4/5 once (clean entry): if VAR133 was 1 then, it is now 2 and the Gasp-P lesson fired; if it was 0 or 2, it is unchanged (0) or 3.

### 2.4 The 0004 tile and the pickup

- Blob `0x0832ab5c` (loaded when VAR133≥4, FLAG404==0, FLAG405==0): 0004 ×3 at **(21,4), (21,5), (21,6)**. The tile is a **bare ACTION selector** (0x0004, no 0x0400 bit) — stand on it + A → SEL=4, the same idiom as Jar 1's 000d tile.
- Surroundings (blob `0x0832ab5c`): the strip is open floor (0x0000) at cols 19–20 and 22–31, rows 4–6, with walls at cols 13–18 and 32; row 3 above has a 0x0002 strip (ACTION sel 2). The tile is reachable; the pin can place the player directly on it.
- Facing: any direction is safe — Tile B in all directions is 0x0000 or a wall (0xf000, bit 11 clear), so no Tile-B AUTO selector. The pin faces UP; Tile B north (21,2) = 0x0000.
- The 4/5 main loop (`0x0808c804`): op 0x41 (VAR96 = subtype = 0) → VAR96 intercepts (==4 exit, ==2 award, ==3 learn) → room SWITCH n=6 (`0x0808c833`) → SEL=4 → targets[3] = `0x0808cb21` (jar case) → MENU count=4, items [1,2,3,4] = [Hamha, Hif-hif, Tack-Q, Digdig] (`0x0808cb26`) → SWITCH n=4 (`0x0808cb30`) → **item 2 (Hif-hif) → `0x0808cc01`** → CALL `0x84ad341`, CALL `0x84ad6a0`, FLAG405 test, then **FLAG405=1, FLAG178=1**.
- After FLAG405=1 the blob-select loads `0x0832ad00` (no 0004) on the next entry — the tile disappears, as expected for a one-shot pickup.
- FLAG404 (set by the SEL=4 menu's item-3 path at `0x0808cbb4`: FLAG404=1, FLAG166=1, FLAG475=1, then reloads the blob-select) is not needed for the first pickup. If FLAG404==1 and FLAG405==0, blob `0x0832ac2c` loads instead (0004 at col 21 rows 4–6 **and** row 9 cols 16–18) — the same stand-and-press-A procedure works at (21,5).

### 2.5 Safe live procedure

1. From the 4/4 staging checkpoint, read **VAR133, FLAG427, FLAG178, FLAG405** with a fresh one-shot (new filename). This determines how many 4/5 entries are needed.
2. **If VAR133 == 0:** trigger the **SEL-11 Hamha event in 4/4** first (room SWITCH SEL=11 → `0x0808b679`; see `gasp_p_lesson_2026-11-07.md` for that event's trigger). This sets VAR133=1 (and VAR136=4).
3. **Enter 4/5** via the 4/4→4/5 exit. Each entry advances VAR133 by 1 (if armed). After each entry, re-read VAR133. Repeat until **VAR133 == 4**. (At most 3 entries after arming.) Note: entering 4/5 while VAR133==1 plays the Gasp-P lesson cutscene — advance its text with plain X; do not interrupt it.
4. Once VAR133==4, **verify the 0004 tile is present** with a live attr scan (MAPBASE `0x0201E2D0`; expect 0004 at (21,4–6)). If absent, re-read VAR133/FLAG405 before proceeding.
5. Pin Hamtaro to **(21,5)** in 4/5. Pin OFF. Press A → jar menu (pc `0x0808cb26`). Select **item 2 (Hif-hif)** → FLAG178=1, FLAG405=1.
6. Advance text with plain X. **SAVE immediately** to a named checkpoint (`sandy-45-jar4-done-2026-11-08.State`), md5-verify, and update `current_state.txt`.
7. **If VAR133 stalls** (does not advance on a 4/5 entry): read FLAG427 — it must be 1 for the 2→3 step. If FLAG427==0, the chain is blocked in this lineage (the check-in fragment did not run — unlikely, since the player is in Sandy Bay). If VAR133==0 and the SEL-11 event cannot be triggered, Jar 4 needs flag injection or a fresh save — report that as the blocker rather than forcing it.

---

## Appendix — key addresses and data

- **RAM:** VAR array base `0x02003990` (byte vars); VAR133 byte at `0x02003A15`; VAR96 `0x020039F0`; SEL register `0x03001fac`; subtype byte `0x03002c40`; record pointer array `[0x030021e0]`; attr map base `0x0201E2D0` (48×48 u16, stride 48); flag base `0x03002170`. FLAG177 byte `0x03002186` mask 0x02; FLAG178 byte `0x03002186` mask 0x04; FLAG405 byte `0x030021A2` mask 0x20 (405>>3 = 50 → `0x03002170+50`); FLAG427 byte `0x030021A5` mask 0x08.
- **Code:** opcode dispatch table `0x08467434`; SWITCH handler `0x080029fc` (indexes `table[SEL−1]`); op 0x41 handler `0x08003978` (copies subtype byte `[0x03002c40]` into VAR96 — VAR96 is the *subtype*, not the tile selector); record builder `0x0800618c`; tile selector native `0x0800761c`; NPC record scan `0x08007e28`; distance check `0x08007ed4`; rectangle check `0x08007fa0`; NATIVE `0x08049835` = input setter (writes operand & 0x3ff to `[0x03001f54]`).
- **4/4:** main loop `0x0808aaad`; room SWITCH n=14 `0x0808aadc` (SEL=14 → `0x0808bbe4` jar menu; SEL=13 → `0x0808ae71` generic menu; SEL=11 → `0x0808b679` VAR133=1 event); reclist `0x080e289c`; jar record `0x080e288c` (ent 22, sel 14, distance, centre (261,149), radius 16); base blob `0x08326ed8` (4609 bytes decompressed).
- **4/5:** main loop `0x0808c804`; room SWITCH n=6 `0x0808c833` (SEL=4 → `0x0808cb21`); blob-select `0x0808dce7`; entry fragments `0x0808ce7c` (VAR133 1→2) and `0x0808d25b` (VAR133 3→4); entry machine `0x0808c8a1` (VAR133 2→3, needs FLAG427==1); Gasp-P lesson `0x0808d580`; blobs `0x0832aa40` (base, no 0004), `0x0832ab5c` (0004 at (21,4–6)), `0x0832ac2c` (0004 at (21,4–6) + (16–18,9)), `0x0832ad00` (no 0004).
- **Op 0x35 census (scene 4, attr-map destinations):** 4/1 patches (`0x0808643a/44a/45a`, dst row 9 col 6); 4/2 patches (`0x080897d2/e2/f2`, dst row 8 col 0); 4/4 pier patches (`0x0808c0f6/122`, dst row 26 col 15, the 0407 tiles) and `0x0808c15d` (dst row 6 col 0); 4/5 blob-select `0x0808dce7`. No op 0x35 writes the Jar 1 tile region or anything in 4/5 outside the blob-select.
- **Probe scripts (regenerable):** `~/workspace/hamtaro/jj_a.py` … `jj_ak.py` (record decode, distance/rectangle simulation with exact fixed-point arithmetic, blob inventory, VAR133/FLAG427 writer census). Key correction found while re-running: the first sim used jar centre (260,148); the correct centre is (261,149) (entity centre includes the +1/+1 fixed-point offsets), which removes (33,20) from the match window — only (34,20) and (35,20) are standable matches.
- **Corrections to prior reports:** (a) pc `0x0808ae81` is MENU+1 — the earlier A-presses *did* open the generic menu, they did not produce "no menu"; (b) NATIVE `0x08049835` is an input setter, not a room-setup routine; (c) the Jar 1 tile *is* in the 4/2 base blob (bare 0x000d values were missed by the earlier inventory); (d) FLAG10–13 are live direction-button flags, not persistent gates (already corrected in the beach-jar report).
