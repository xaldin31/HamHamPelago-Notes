# sel-9 / sel-8 trigger trace — 2.9 → 2.12 / 2.10

Static-only trace. No emulator, xdotool, savestate, RAM log, or repo touched.
Live state at time of trace: scene 2, subscene 9 (2.9), VAR416=2, VAR110=3, VAR40=9,
feet (14,7) and (14,6) facing north. X (A) at both spots opens only the generic
4-item word menu (Hamha/Hif-hif/Tack-Q/Digdig), not sel-9.

## Verdict (read this first)

**The sel-9 handler has NO button test. Once sel-9 is produced, it reloads to 2.12
unconditionally.** The same holds for sel-8 → 2.10. The parent is NOT on a sel-9
tile (or record rect) at (14,6)/(14,7): X there produces sel-1 or sel-2, whose
handlers open the generic 4-item menu directly. **There is no "hold Up instead of
pressing X" fix — the fix is to stand on the sel-9 source, wherever it is.**

**The 2.9 attribute map is NOT uniquely identified.** This is the one deliverable
that could not be closed statically, and it is stated plainly below with the
reason and the exact live diagnostic that settles it in one step. The three
geometric candidates are listed as PROVISIONAL only, and one of them is already
known to belong to another room (3.12).

## 1. Handler decode — sel-8, sel-9, sel-1, sel-2 (PROVEN)

2.9 dispatch: SWITCH n=15 at `0x0805f771` (1-based; SEL=k → k-th target, SEL=0 →
fall-through). Targets: sel-1 `0x0805f81f`, sel-2 `0x0805f845`, sel-3 `0x080602d7`,
sel-4 `0x08060379`, sel-5 `0x080603ec`, sel-6 `0x0806046e`, sel-7 `0x08060538`,
sel-8 `0x08060605`, sel-9 `0x0806065b`, sel-10 `0x0805f8e6`, sel-11 `0x0805f914`,
sel-12 `0x08060258`, sel-13 `0x0805f86b`, sel-14 `0x0805f93a`, sel-15 `0x08060199`.

### sel-9 handler at 0x0806065b → RELOAD 12 (2.12)

```
0x0806065b  31 00 6e 00 01 00 69 06 06 08   ; op 0x31: if VAR[110] >= 1, jump 0x08060669
0x08060665  46 fb 00 00                     ; else: flag 251 = 0 (clear guidance one-shot)
0x08060669  1c 91 99 04 08                   ; native 0x08049991
0x0806066e  41 01 60 00 ac 1f 00 03
0x08060676  1c 65 74 01 08                   ; native 0x08017465
0x0806067b  0f 1e 01 71 50 00 ea ff
0x08060683  2e 22 00 60 00                   ; wordvar 34 = 0x60 (96)
0x08060688  2e 23 00 20 00                   ; wordvar 35 = 0x20 (32)
0x0806068d  1e 20 a2 4a 08                   ; CALL 0x08044aa2
0x08060692  11 1e 00 00 00 00
0x08060698  46 b2 02 00                     ; flag 690 = 0
0x0806069c  33 00 d4 02 55 06 06 08           ; flag 724 branch -> 0x08060655 (both paths converge)
0x080606a4  0b d4 00 00
0x080606a8  0c c2 06 06 08                   ; jump 0x080606c2
0x080606be  0b cf 00 00
0x080606c2  0d 0c                           ; RELOAD 12  -> 2.12
```

**No `0x23`/`0x22` button-test prologue anywhere on this path.** The only gate is
the `0x31` VAR110>=1 test, which the live state satisfies (VAR110=3); even
VAR110=0 only adds a flag-251 clear before the same reload. The flag-724 branch
does not gate anything (both branches reach RELOAD 12; cf. q210 correction (a)).

### sel-8 handler at 0x08060605 → RELOAD 10 (2.10)

Identical structure minus the `0x31` prefix: `1c 0x08049991`, `41 ...`,
`1c 0x08017465`, `0f ...`, `2e` wordvar34=96, `2e` wordvar35=32, CALL
`0x08044aa2`, `11 ...`, `46` flag 690=0, `33` flag 724 branch, `0b`, `0c` →
`0x08060659`, `0d 0a` RELOAD 10. **No button test. Unconditional once sel-8 is
produced.** (Flag 724 does not gate sel-8 — both branches reload to 2.10.)

### sel-1 handler at 0x0805f81f and sel-2 at 0x0805f845 — the generic menu

```
0x0805f81f  1e ee 9e 4a 08                   ; CALL 0x08049aee
0x0805f824  24 04 26 ab 4a 08 54 ab 4a 08     ; op 0x24: 4-item Ham-Chat menu
0x0805f82e  1d 04 07 07 06 08 70 07 06 08 bb 07 ; SWITCH n=4
0x0805f83a  0c 3a f7 05 08                   ; loop
```

sel-2 (`0x0805f845`) is the same shape. **These open the 4-item menu directly,
with no button test and no reload.** This is what the parent sees at (14,6)/(14,7).

### The 0x23/0x22 button test exists — but NOT in sel-8/sel-9

The v67 mechanism is real (sel-1/sel-2 in 2.12: `0x1c 0x08049859` sets wordvar0 =
pressed mask; `0x23` stream sets wordvar67 = wordvar0 AND mask; `0x22` predicate
`0x080574e4` = wordvar67 >= 1). The `0x23` term table at `0x0805749c`–`0x080574dc`
is confirmed (masks: A `0x01`, B `0x02`, Select `0x04`, Start `0x08`, Right `0x10`,
Left `0x20`, Up `0x40`, Down `0x80`, D-pad `0xf0`; word var 67 = u16 scratch at
`0x0201d136`, word var 0 = live pressed mask at `0x0201d0b0`). **But the linear
walked dump of sel-8/sel-9 shows no `0x1c 0x08049859` / `0x23` / `0x22` prologue,
and no other path into those handlers was found.** Do not assume "hold Up" is
required for sel-9: if sel-9 is produced, it fires with no input at all. (If a
sel-9 tile is ACTION-gated, X is still the way to produce it — the handler itself
adds no further input requirement.)

## 2. Why X at (14,6)/(14,7) facing north gives the generic menu

X (A) asks the tile selector (`0x0800761c`) and the record interpreter for a
selector. At (14,6)/(14,7) facing north the selector produced is **sel-1 or
sel-2, not sel-9**. The sel-1/sel-2 handlers open the 4-item menu (section 1).
That is the whole explanation — the parent is not standing on (or facing) a
sel-9 source.

Which sel-1/2 source? Two possibilities, not yet distinguished (see section 4):

- **Record route (most likely if 2.12's attribute map is active — see below):**
  the live record list is 2.8's stale list (ent 27, sel 2, beh 0 = ACTION-gated,
  rect offset (12,4), ext 28, ext2 20). If the parent's feet (14,6)/(14,7) fall
  inside ent 27's rect, X fires sel-2 → generic menu. 2.12's attribute map
  contains NO ACTION sel-1/sel-2 tiles at all (its only sel-1/2 are AUTO
  `0x0840` rows 15–19 cols 1–3 and `0x0880` rows 10–24 cols 40–42, which fire on
  walking, not on X), so with that map active the record is the ONLY sel-1/2
  source at (14,6)/(14,7).
- **Tile route:** an ACTION sel-1 (`0x0001`) or sel-2 (`0x0002`) tile at the feet
  or at the north lookahead (facing north = 3 tiles: (14,3)/(14,4)). This
  requires a 2.9 attribute map that has such tiles there — not identified (section 4).

Either way, the menu is a sel-1/2 symptom, not a sel-9 gate. **Do not keep X-ing
(14,6)/(14,7) expecting sel-9.**

## 3. The 2.9 tile-attribute map source (PROVEN, with one gap)

- Opcode **0x07 = LZ77 data load, 9 bytes** (`07 <src:u32 ROM> <dst:u32 RAM>`,
  handler `0x0800177c`). For attribute maps the destination is `0x0201e2d0`
  (the u16 attribute array the overlay reads, stride 48).
- **Whole-ROM scan (s9_r.py) + walker roots (s9_s.py): every op-0x07 in the ROM
  is rooted in exactly one scene.** The attribute-map → scene map for scene 2:
  2.1 `0x08271790`, 2.2 `0x08276ffc` + `0x08277204` (two variants), 2.3 `0x0827d1dc`,
  2.4 `0x08282978`, 2.5 `0x082863b8`, 2.7 `0x08291808`, 2.10 `0x0829bb84`,
  2.11 `0x082a1750`, 2.12 `0x082a57b8`, 2.13 `0x082aa8d4`, 2.17 `0x082ba1b4`,
  2.18 `0x082bdbbc`, 2.19 `0x082c33e8`, 2.20 `0x082c9320`/`0x082c9504`/`0x082c96cc`/`0x082c98b8`,
  2.23 `0x082d0d84`, 2.24 `0x082d2c20`. (Full list incl. scenes 1/3/4/5 in s9_s.py output.)
- **2.9 has NO op-0x07 in its rooted code** (confirmed twice: ex29/s9_f walk, and
  the whole-ROM op-0x07 root table — no install site is rooted in 2.9). Neither
  do 2.6, 2.8, 2.14, 2.15, 2.16, 2.21, 2.22. **Rooms without an op-0x07 inherit
  the previous room's attribute map** (the array at `0x0201e2d0` persists across
  RELOAD; the 0x0d handler `0x08001dbc` does not reload it).
- The parent arrived in 2.9 from 2.12 (sel-1 → RELOAD 9). 2.12's map is
  `0x082a57b8` (4050 bytes, 2025 u16, stride 48 — patch-calibrated by tr129).
  **On arrival, the active attribute map in 2.9 is therefore 2.12's map,
  unless the 2.9 entry's 0x14 maps install a fresh one (see below).**
- 2.12's map has **no sel-9 tile at all** (nondefault: `0x0003` sel-3 ACTION,
  `0x0404` sel-4 feet, `0x0405` sel-5 feet, `0x0840` sel-1 AUTO-B,
  `0x0880` sel-2 AUTO-B). It also has no ACTION sel-1/sel-2 tile. This is
  consistent with the menu at (14,6)/(14,7) coming from the ent-27 record
  (section 2), and it means **sel-9 cannot come from a tile while 2.12's map is
  active — it would have to come from a record.**
- The 2.9 entry (map-select at `0x08061035`) installs **0x14 maps** per variant:
  default (`0x16`, `0x17`), var416=1 (`0x18`, `0x1c`), **var416=2 (`0x1a`,
  `0x1e`/`0x1f`)**, var416=7 (`0x19`, `0x1d`). Branch chain: flag 234==1 → skip;
  VAR40==10 → var416=7; VAR40==12 → var416=2; else → var416=1; then VAR40=9.
  (Live VAR40=9 confirms the chain ran.)

### The 0x14 mechanism (decoded; loader table NOT decoded)

- Opcode **0x14 = 9 bytes**, handler `0x08001f54` (Capstone Thumb, s9_g.py).
  It copies the 8 operand bytes to a RAM descriptor buffer, calls `0x0800a4a0`
  (returns per-layer descriptor base `0x03002c80`, 48-byte entries), packs operand
  bytes into descriptor bytes +0x38/+0x39 (byte[1]→bits 0–1, byte[2]→bits 2–3,
  byte[3]→bit 6, byte[4]→bit 7 of +0x38; byte[5]→bits 0–4, byte[6]→bit 5,
  byte[7]→bits 6–7 of +0x39), sets a "needs reload" u32=8 at `0x03000014` and
  clears a flag byte at `0x03000010`.
- **Map ID = 6-bit value `(byte[5]&0x1F) | ((byte[6]&1)<<5)` in +0x39.**
  Layer index = operand byte[0] → layer-enable bitmask via `0x0800a448`
  (0→0x10, 1→0x20, 2→0x40, 3→0x80).
- **0x14 loads NO map data itself.** The loader is the function at `0x08001c38`
  (table base `0x084b9924`, 12-byte layer entries; calls decompression helpers
  `0x080e5108`/`0x080e5130`/`0x080e5198`/`0x080e520c`; sets the dirty flag
  `0x03000014`=0xb on completion). **The map-ID→blob table itself was NOT
  decoded** — the 0x14 descriptor's map ID (0x1a/0x1f for var416=2) could not be
  resolved to a ROM blob. That is the specific gap blocking a unique
  identification of 2.9's attribute map. (The table at `0x084b9924` entries 0–5
  are RAM layer descriptors, not ROM blob pointers; the blob lookup is elsewhere
  in the loader path.)

### What the known maps look like (for comparison)

- 2.12 `0x082a57b8`: sel-1 AUTO `0x0840` rows 15–19 cols 1–3; sel-2 AUTO `0x0880`
  rows 10–24 cols 40–42; sel-5 feet `0x0405` rows 16–18 cols 31–33; sel-4 feet
  `0x0404` row 13 cols 19–21; sel-3 ACTION `0x0003` row 12 cols 7–13/27–39,
  (13,9), (14,8), col 5 rows 20–24. Rows 0–9 and 25–41 solid.
- 2.10 `0x0829bb84`: sel-9 ACTION `0x0009` ×9 at col 20 rows 15–23; sel-8 ACTION
  `0x0008` ×9 at col 8 rows 15–23; sel-7 `0x0007` ×9 at row 14 cols 2–5/23–27;
  sel-2 `0x0002` ×26 at row 12 cols 0–8/20–27 and row 24 cols 2–5/23–27;
  sel-3 `0x0003` ×5 at (9,12), (19,12), (13–15,14); AUTO sel-1 `0xf840` ×5 at
  row 36 cols 13–17. (This is 2.10's map, NOT 2.9's — its geometry does not fit
  the live 2.9 corridor: (14,11), (14,16), (14,17) are solid in it, and no row
  offset repairs that.)
- 2.9's var416=2 map (0x14 IDs 0x1a/0x1f) is the one that would carry sel-9
  (ACTION `0x0009`) and sel-8 (in the var416=7 map, IDs 0x19/0x1d). Its ROM blob
  is unidentified.

## 4. sel-9 / sel-8 tiles — NOT uniquely identified (PROVISIONAL candidates only)

Geometric filtering of every LZ77 blob in the ROM against the live 2.9 facts
(corridor (14,6..17) walkable; south wall at row 18; west wall at col 4; a sel-9
tile north of the corridor; offset-invariant, s9_p.py/s9_q.py) returned three
blobs. **None is compelling; all require a large row offset (dr 10–14) and all
are labelled PROVISIONAL.** One is already known to belong to another room.

| blob (LZ77 src) | len | sel-9 tiles (col,row,val) | offsets (dc,dr) | status |
|---|---|---|---|---|
| `0x082fdaf8` | 3456 | `0x0009` ×5, horizontal row at (11–15, 16) | dc −13..−9, dr 13 | **Belongs to 3.12** (walker roots: op-0x07 at `0x0807d936` rooted in 3.12). Almost certainly NOT 2.9's map. |
| `0x083c478c` | 3648 | `0x0009` ×24, horizontal band at row 12 (cols 2–20 and 33–37) | dc −12..−3, dr 14 | Not installed by any op-0x07 (not in the s9_s root table). Could be a 0x14-loaded map, or another room's data. Weak. |
| `0x083d04a4` | 2960 | `0x0009` ×12, scattered (e.g. (7–10,15), (28,12), (37,12)) | (−11,10), (−10,10) | Not installed by any op-0x07. Scattered, not a gate. Weak. |

With the offsets above, the sel-9 gate would be at overlay coords roughly
(24–28, 3) for `0x082fdaf8`, or overlay row −2 (off the parent's visible map)
for `0x083c478c`. **Do not navigate to these on the strength of this table
alone — use the live diagnostic in section 6 to confirm or kill them.**

By analogy with 2.10's map (sel-8/sel-9 as vertical gate columns, cols 8 and 20,
rows 15–23), a 2.9 sel-9 gate is most likely a **vertical column or horizontal
row of ACTION `0x0009` tiles at the north gate** — but the exact tiles are
unproven.

## 5. Brother (party ent 12) — can he block the trigger?

- **He does not produce a selector.** The live record list has only two records
  (ent 27, sel 2); the brother (party ent 12) is not in it, so movement or X
  near him cannot produce a sel through the record route (ex29).
- **Physical blocking is unproven.** He follows directly behind the player
  (at (14,8)-ish when the player is at (14,7)). If the sel-9 source is a tile
  the player must stand on, the brother standing on/behind that tile could in
  principle interfere with the tile selector (which reads the PLAYER's feet and
  facing lookahead, not the follower's — so a follower should not change the
  selector). No static evidence that he blocks it. **Practical advice: if a
  sel-9 tile is found but does not fire, step the brother aside first (walk
  him to a different tile by moving in a small loop, then return alone) and
  retry — this is a cheap live test, not a traced requirement.** Do not treat
  him as the cause of the current blocker: at (14,6)/(14,7) the selector
  produced is sel-1/2, and the brother's presence does not change which
  selector the tile/record yields.

## 6. Live diagnostic that settles the map in one step (for the parent)

The attribute map is readable live from RAM. Dump it and grid it — then the
sel-9 tiles are visible directly, and the blob can be matched against the ROM.

**Dump the live attribute map (RAM `0x0201e2d0`, stride 48):**

```lua
-- dump_attr.lua — run once in 2.9 (do NOT load diag_sel1.lua; it is quarantined)
local BUS = "System Bus"
local f = io.open("/tmp/attr_2.9.txt", "w")
for r = 0, 41 do
  local row = {}
  for c = 0, 47 do
    row[#row+1] = string.format("%04x", memory.read_u16_le(0x0201e2d0 + (r*48+c)*2, BUS))
  end
  f:write(table.concat(row, " ") .. "\n")
end
f:close()
console.log("attr dump written to /tmp/attr_2.9.txt")
```

Then grid it the same way as s9_l.py/s9_m.py (`.` = `0x0000`, `#` = `0xf000`,
digit = ACTION sel, lowercase = AUTO-A sel, digit from `0x0800` = AUTO-B sel).
The sel-9 tiles (`0x0009`, or AUTO `0x0409`/`0x0a40`) are the exit. Compare the
dump against the ROM blobs in this report to name the source blob.

**Re-dump the record list in 2.9** (`test_harness/dump_records.lua`, reads the
32-slot table at `0x030021e0`, 48 bytes per record). The earlier dump (2 records,
ent 27 sel 2) may be stale or may be 2.9's own list. If a sel-9 record appears,
its rect (offset/ext fields) gives the exact stand-on coordinates. If it does
not, sel-9 is tile-sourced and the attribute dump above is authoritative.

**Sweep procedure (while the overlay/RAM log is running):**

1. Close the currently-open generic menu (B/Z).
2. Watch the live selector: the overlay's SEL (tile selector output at
   `0x03001fac`) and the RAM log's `event_selector` column (12th data column;
   the log header is stale — 15 data columns under a 13-column header).
3. Sweep X (A) along the north wall — row 5–6, cols 8–24, one X per col — and
   along the east/west edges. **Stop at any spot where the log shows
   `evsel` with selector 9, or the overlay shows SEL=9.** Press X there (ACTION)
   or just stand/walk onto it (AUTO). The handler fires with no further input.
4. If no SEL=9 appears on the sweep, walk north from (14,6) in short Tab+Up
   bursts (0.4–0.8 s; the 1 s burst caused the camera glitch) watching SEL —
   an AUTO sel-9 tile fires on crossing, no X needed.
5. If SEL=9 appears but the reload does not fire, re-check VAR110 (must be ≥1
   for the fast path; VAR110=3 in the live state) and re-dump the record list —
   a record sel-9 may need the player inside its rect, not just on a tile.

**Exact RAM addresses for the diagnostic:**

| quantity | address | notes |
|---|---|---|
| attribute map (u16, stride 48) | `0x0201e2d0` | 48×42 u16; `0x0009` = ACTION sel-9, `0x0409` = AUTO-A sel-9, `0x0a40` = AUTO-B sel-9 |
| produced selector | `0x03001fac` | u32, written by tile selector `0x0800761c` |
| record table (32 u32 slots) | `0x030021e0` | pointers to 48-byte records; dump with `dump_records.lua` |
| VAR110 | `0x020039fe` | byte var 110; live = 3 |
| VAR416 | `0x02003b30` | byte var 416; live = 2 |
| VAR40 | `0x020039b8` | byte var 40; live = 9 |
| flag 251 (guidance one-shot) | byte 31 mask `0x08` of `0x03002170` | set when guidance completes |

## 7. What is still unproven (do not treat as fact)

- 2.9's active attribute map identity and the exact sel-9/sel-8 tile coordinates.
  (Three provisional candidates in section 4; the 0x14 map-ID→blob table is
  undecoded.)
- Whether sel-9 is tile-sourced or record-sourced in the live var416=2 state.
  (Tile is the normal mechanism; record is the fallback if 2.12's map is active.)
- Whether the brother physically blocks a sel-9 tile. (No static evidence; cheap
  live test in section 5.)
- The sel-9 interaction type (walk-out AUTO vs X ACTION) — depends on the tile
  value (`0x0409`/`0x0a40` = AUTO, `0x0009` = ACTION). The handler itself needs
  no input once sel-9 is produced.

## Scripts (in ~/workspace/hamtaro/)

- `s9_a.py` — opcode 0x07/0x14 length tables (kb cross-check).
- `s9_b.py` — whole-ROM 4050-byte LZ77 blob scan; decodes and grids the 7 known
  attribute maps (2.1/2.2/2.3/2.10/2.12/2.13).
- `s9_c.py` — whole-ROM LZ77 attribute-signature scan (the broad candidate list).
- `s9_d.py` — op-0x07 reference scan (which rooms install which blob).
- `s9_e.py` — map-ID extraction from the 2.9 entry (0x14 operands per variant).
- `s9_f.py` — op-0x07 presence per 2.9/2.10/2.12/2.8 rooted code.
- `s9_g.py` — Capstone Thumb disassembly of the 0x14 handler `0x08001f54`
  (map-ID packing, dirty flag).
- `s9_h.py` — attribute-signature scan with per-blob nondefault histograms.
- `s9_i.py` — 2.9 dispatch + sel-8/sel-9/sel-1/sel-2 handler decode; 0x23 term
  table `0x0805749c`–`0x080574dc`.
- `s9_j.py` — 0x14 handler literal pool; `0x0800a4a0` (descriptor base
  `0x03002c80`); 0x0d handler `0x08001dbc`.
- `s9_k.py` — `0x0800ace4`/`0x0800ad0c` (0x0d-handler callees); fn at `0x08001e2c`.
- `s9_l.py` — full grids of 2.12's and 2.10's attribute maps (raw u16 at key
  positions; refutes both as 2.9's map).
- `s9_m.py` / `s9_n.py` / `s9_o.py` / `s9_p.py` / `s9_q.py` — geometric
  filtering of every LZ77 blob against the live 2.9 facts (corridor, south/west
  walls, sel-9 north; offset-invariant; strict full-corridor version in s9_q).
- `s9_r.py` — whole-ROM op-0x07-shaped-sequence scan (all install sites).
- `s9_s.py` — walker roots for every op-0x07 (the attribute-map → scene map;
  proves 2.9/2.8/2.6/2.14/2.15/2.16/2.21/2.22 have no op-0x07).
- `s9_t.py` — `ldr` references to the map-loader state (`0x03000014`,
  `0x030005e8`, `0x03002c80`); fn at `0x08001c38` (map loader).
- `s9_u.py` — literal pool of fn `0x08001c38` (table base `0x084b9924`).

## Corrections to prior notes

- The earlier hypothesis that sel-9 needs "hold Up instead of X" (by analogy
  with 2.12's sel-1/sel-2 button test) is **wrong for 2.9**: sel-8/sel-9 have no
  button-test prologue. The button test is a property of specific handlers
  (2.12 sel-1/sel-2), not of sel-9. The parent's X at (14,6)/(14,7) fails
  because the selector produced there is sel-1/2, not because the wrong button
  was pressed.
- The memory note "gate (14,6) gives generic menu under var416=3, not sel-9 as
  under var416=2" is **not supported by the current live test**: X at (14,6)/
  (14,7) under VAR416=2 gives the generic menu. The sel-9 source is elsewhere
  (or record-sourced), not at (14,6)/(14,7).
- `0x0829bb84` is 2.10's attribute map (walker root 2.10), not 2.9's. Its
  geometry is refuted for 2.9 (live corridor tiles are solid in it, for any row
  offset).
