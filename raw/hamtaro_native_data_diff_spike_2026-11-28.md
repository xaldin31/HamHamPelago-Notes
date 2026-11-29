# hamtaro-native → US ROM: data-inventory diff spike

Date: 2026-11-28. User-approved execution of the decomp tooling.
Prior reports: `hamtaro_native_analysis_2026-11-28.md`,
`hamtaro_native_us_conversion_2026-11-28.md` (§2, §5),
`hamtaro_native_code_diff_spike_2026-11-28.md` (code: 97.9% identical;
estimate 4–9 → 4–8 months; data phase 6–12 weeks unmeasured, the swing
factor). This spike measures the data phase.
Inputs: EU decomp clone `hamtaro-heartbreak-decomp-analysis/` (HEAD
`14f0aec`); rebuilt EU ROM (byte-identical, SHA-256 `40196832…469ffd8`);
US ROM read-only, local only (AH3E, 8 MiB, MD5 `42cca53c…`).
Artifacts: `~/workspace/hamtaro/data_diff_spike/` — `diff_data_us_eu.py`
(first pass), `diff_followup_runs.py`, `diff_skeleton.py`,
`diff_text_strings.py`, `diff_coverage.py`, JSON outputs, logs.

## Verdict

The data phase is de-risked toward its low end, but it is still the
biggest job. English-relevant content is ~85–98% shared between EU and
US; the EU-only bulk is the four non-English languages, which the US
port drops by design. Scripts are the same bytecode with relocated
pointers — not re-authored content. What remains is a mechanical
re-extraction plus a 13,191-segment address census, with the layout
differences (pointer tables, text containers, code interleaved in
script regions) as the real work. **Revised estimate: 4–7 months**
(was 4–8); data phase **4–8 weeks** (was 6–12). Ranking unchanged:
AP-on-EU-first is still strictly cheaper; keeping BizHawk/US remains
the best default.

## 1. Inventory — what the 9.1 MB of EU data actually is

13,191 data segments / 9,102,339 bytes in `config/segments.json`,
grouped by source/generator. Code is ~2% of the ROM; data is ~54%;
the rest is padding (7.3 MB trailing `FF`).

| Family | Segs | Bytes | Sourced as |
|---|---|---|---|
| gfx_tiles_lz10 | 4,283 | 4,255,696 | LZ10 4bpp/8bpp tiles, JSON catalogs (`actor-tiles.json`, `background-tiles.json`, …), `tools/tiles.py` |
| audio | 4 | 1,648,988 | C arrays: `audio_samples.c` 1,552,580 B (PCM), `audio_music.c` 91,664 B, tables/players |
| task_scripts | 3,657 | 1,269,675 | `task_dialogues.json` — one segment per record, **per language** (24,011 language parts + 3,958 unlabelled) |
| scene_scripts | 51 | 702,493 | Big C blobs: `map_bank*_scene_scripts/tails/opening.c` (17–90 KB each), shared main scripts |
| bg_maps_lz10 | 1,742 | 439,524 | LZ10 text/affine maps, JSON catalogs |
| actor_visuals | 420 | 436,530 | Actor visual bytecode `.c` files + OBJ-frame JSON |
| text | 1,454 | 100,337 | 40 JSON catalogs (`cf98/cfa4/cfb0/cfbc/cfc8`, `task_word_texts_*`, `task_family_*`) |
| tables_misc | 75 | 103,752 | C tables: record/save/map-descriptor/scene-control/word-choice tables, runtime tables |
| collision | 257 | 76,100 | XZ collision maps (LZ10) + overlays |
| palettes | 1,248 | 69,244 | RGB5 palettes (LZ10 + raw), JSON catalogs |

Two structural facts matter for everything below. First, the decomp
stores scripts and text as **generated data**: the JSON catalogs and
C blobs are regenerated from the ROM by the repo's own tools, so a US
version means re-running the generators on the US ROM, not hand-writing
9 MB. Second, EU text/script objects are **per-language**: the
task-dialogue records carry separate English/Italian/German/French/
Spanish parts, so ~4/5 of that family's bytes are EU-only by design.

## 2. Method — three layers, because the naive one lies

- **Layer 1 (whole-object):** per segment, raw exact-byte search in
  the US ROM, then normalised search masking 4-byte aligned pointer
  words (GBA pointer ranges). This is the code-diff method.
- **Layer 2 (chunks):** 32-byte masked chunks (128 B for blobs
  ≥16 KB); hit rate per segment. Separates "same content, re-laid-out"
  from "genuinely different".
- **Layer 3 (skeleton, the correction):** Layer 1/2 **systematically
  understate script sharing**. Script bytecode is pointer-dense —
  every CALL/jump/text reference is a u32 pointer at arbitrary
  alignment — so a 32-byte chunk almost always contains a relocated
  pointer and fails. The skeleton erases every byte belonging to any
  4-byte window (any alignment) that parses as a GBA pointer
  (8.9% of EU bytes, 15.3% of US bytes erased), then matches 32-byte
  skeleton chunks. Erasure is symmetric, so shared logic matches and
  only relocated pointers differ.
- **Text (independent check):** the EU decomp's own charmap
  (`task_word_charmap.json`, 139 glyphs) encodes its English strings;
  whole encoded strings searched in both ROMs. Non-English strings
  are the control (should be EU-only).
- **Probes:** AP-traced US script fragments (2.14 main loop, 2.8 gate,
  Hamtast lesson, Spat defeat/epilogue) searched in the EU ROM; EU
  script tables searched in the US ROM; LZ10 spot-checks (decompress
  5 EU tile objects, search decompressed slices in US raw ROM).

## 3. Headline counts

### Layer 1/2 — whole-object + chunk (all 13,191 segments)

| Class | Segments | Bytes | % of bytes |
|---|---|---|---|
| raw-identical | 7,601 | 3,882,837 | 42.7% |
| normalised-identical | 19 | 1,575,164 | 17.3% |
| partial (chunk rate ≥0.5) | 201 | 628,015 | 6.9% |
| differing (0 < rate < 0.5) | 356 | 1,426,564 | 15.7% |
| absent (rate 0) | 2,038 | 1,451,175 | 15.9% |
| trivial (no non-trivial chunk) | 955 | 120,735 | 1.3% |
| tiny (<16 B, unclassified) | 2,021 | 17,849 | 0.2% |

Identical bytes total 60.0%. The 1.57 MB "normalised" is almost all
`audio_samples` (1.55 MB PCM, shared). But these numbers **understate
sharing for pointer-bearing families** — see Layer 3.

### Layer 3 — skeleton (pointer-erased) chunk hits

| Family | Skeleton hit rate | What it means |
|---|---|---|
| scene_scripts | 83.6% (6,233/7,455 chunks) | Same script logic, relocated pointers |
| task_scripts | 20.7% overall | Aggregate over 5 languages; see language split below |
| actor_visuals | 93.5% (6,752/7,219) | Same visual bytecode |
| All EU data | 77.1% (193,277/250,664 chunks) | Aggregate incl. 4 non-English languages |

Task scripts by language (range join to `task_dialogues.json`,
n=1,541): **English 98.2%** (n=307, 99% of segments ≥0.5),
French 1.5%, German 1.2%, Italian 1.6%, Spanish 0.9%. The 20.7%
aggregate is just the ~17% English share of parts plus shared
opcodes in non-English pools. English task scripts are essentially
identical; the other four languages are absent in US, correctly.

### Text — English strings

**14,037 of 14,082 English strings (99.7%) are present in the US ROM**
(encoded with the decomp's own charmap, whole-string search). Every
catalog is 100% except `cfbc.json` (111/112) and two `cfb0` family
files (93%/81% — e.g. 'dino fossil', 'banana stones'; likely
control-byte splits or genuinely different US names). Non-English
control: only 2.8–6.1% of Italian/German/French/Spanish strings
appear in US — those are shared words/names, the expected false
positives. The 45 English misses are the only text items needing
individual attention.

### Per-family best measure (the number to quote)

| Family | Best measure | Shared |
|---|---|---|
| gfx_tiles_lz10 | raw-identical bytes | 71.9% |
| bg_maps_lz10 | raw-identical bytes | 74.9% |
| palettes | raw-identical bytes | 95.2% |
| collision | raw-identical bytes | 99.8% |
| audio | normalised-identical bytes | 94.4% |
| text | English strings present in US | 99.7% |
| task_scripts | skeleton, English pools | 98.2% |
| scene_scripts | skeleton chunks | 83.6% |
| actor_visuals | skeleton chunks | 93.5% |
| tables_misc | pointer-robust run rate | 49.8% |

The gfx/bg-map remainder is largely EU-only language tiles — the
largest absent tile segments are the four dictionary covers
(Spanish/French/Italian/German, ~11 KB each) — plus some US/EU-only
tiles. LZ10 spot-check: 5 EU tile objects decompress cleanly to
1,152 B each; their decompressed slices appear **0/8** in the US raw
ROM, confirming the US also stores tiles compressed — so the
compressed-byte matches above imply identical decompressed content.

## 4. The AP fragments are there — relocated, not rewritten

The five AP-traced US script fragments do **not** appear verbatim in
the EU ROM (whole-fragment raw search: no; pointer-free windows:
0/1, 0/2, 0/1, 0/3, 0/0 — but those windows are few because the
fragments are pointer-dense). The logic is nevertheless present,
proven by unique-site anchors:

- The JNE `var125==6` operand pattern (`00 7d 00 06 00`) occurs
  **exactly 4 times in each ROM, with identical spacing**
  (+0x17, +0x15C, +0x1B7): EU at file 0x427AF/0x427C6/0x42922/0x429D9,
  US at 0x66A2F/0x66A46/0x66BA2/0x66C59. The 2.8-gate region
  (EU 0x429D9 vs US 0x66C59) is byte-identical in opcode/operand
  skeleton — JNE operands, BRFLAG operands (`33 00 d8 01`,
  `33 01 a5 00`), SETVAR `2d 7d 00 07`, `19 00 00 10 0a` all match;
  only the u32 pointer operands differ.
- `SETVAR var125=7`, `SETVAR var125=8` and `SETVAR var209=3`
  (Spat defeat) are each a **unique single site in both ROMs**:
  EU 0x042A08 / 0x042876 / 0x0BE252; US 0x066C88 / 0x066AF6 /
  0x0CA932. The Hamtast chain and the Spat defeat marker exist in
  EU with identical encodings, relocated.
- EU record descriptors: 10/11 pointer-free windows found in US.
  EU main script table (97 u32 entries): 0/0 testable — it is pure
  pointers, as expected; no conclusion either way.

Consequence for the AP work: the Hamtast chain, couple logic and
endings do **not** need re-tracing from scratch in EU/US terms —
they need re-location (new addresses in `segments.json` /
`symbols.json`) and re-verification, not re-derivation.

## 5. US-only data — mostly layout, not missing content

Coverage of the US ROM by matched EU chunks: first pass left 21.9%
of US non-FF bytes uncovered; the skeleton pass leaves 26.1%
(1,833,690 / 7,018,965 bytes). The skeleton number is *higher*
because its chunk filter skips pointer-heavy chunks (>16 erased
bytes per 32), so script-dense US regions stay unmarked — both
figures overstate genuinely US-only content. The largest uncovered
runs show what the gap actually is:

- US pointer tables where EU has tiles (e.g. file 0x467E2C, 9.0 KB;
  0x4B4DF7/0x4B1BF8/0x4B36A0/0x4B70F7 — tables of `…4b 08`
  pointers inside EU `actor_tiles_*` segments).
- A US text table at 0x46B3A1 (3.4 KB, 82% printable: "fake item",
  "accessory", "heart tiara", "hamwood star", …) where EU has
  background tiles — same strings, different container.
- US Thumb code functions interleaved in script regions
  (0x0402DE, 0x0421C6, 0x04419C, 0x04514E, 0x0472E6 — function
  prologues/epilogues inside EU `map_bank2_scene_*` ranges):
  code re-layout, already known from the code diff.
- Genuinely US-only content is small; the work is the re-layout:
  every object needs a new US address, and containers (pointer
  tables, text tables) differ in shape even when their content
  matches.

## 6. What this does to the estimate

Prior (conversion report §5, code spike §5): **4–8 months**, data
phase 6–12 weeks as the biggest unknown. The unknown is now
measured: English-relevant data is ~85–98% shared, re-extraction
is mechanical with the decomp's own generators, and the build/verify
loop works on Linux. The data phase is **4–8 weeks**, not 6–12.

| Phase | Prior | Revised | Why |
|---|---|---|---|
| 1. Decomp setup | 1–2 wks | done | Build reproduces on Linux |
| 2. Code diff | 2–3 wks | done | 97.9% identical, ~43 functions to re-match |
| 3. Data tables | 6–12 wks | **4–8 wks** | Content ~90% shared; census + re-extraction, not re-authoring |
| 4. Text / languages | 2–4 wks | **1–3 wks** | English 99.7% shared; drop 4 languages |
| 5. Build to byte-equality | 2–6 wks | 2–4 wks | Overlaps 2–4 |
| 6. Verification / scenarios | 2–4 wks | 2–4 wks | Unchanged |
| 7. Port abstraction | 2–4 wks | 2–4 wks | Unchanged |
| 8. AP re-hook | 3–6 wks | 3–6 wks | Unchanged |
| **Total** | **4–8 mo** | **4–7 mo** | Low end firmer; high end trimmed 1 month |

The high end stays at 7 months because the census is still
13,191 segments of hand-verified addresses, the layout differences
(§5) need generator changes, the two lowest scene-script blobs
(`map_bank5_scene_scripts` 0.672, `map_bank5_late_scene_scripts`
0.605) show real divergence somewhere, and the US-only code regions
(13.6% of the dense code region) still need re-matching. The
"scripts/text substantially re-authored per region" risk that
anchored the 8-month high end is now **disproven**.

## 7. Recommended next step

No further spike is needed before starting. If conversion is
pursued, start **phase 3: the US `segments.json` / `symbols.json`
census**, beginning with script/text re-extraction using the EU
generators (`tools/task_text.py`, `tools/tiles.py`) against the US
ROM, then the per-family address census in the order: text →
task scripts → scene scripts → tiles/maps → tables. Defer the
port's dual-region work (phase 7) until a US ROM builds
byte-identical. If conversion is not pursued, nothing here changes
the standing ranking: AP-on-EU-first (2–4 weeks minimal) is the
cheapest path to working Archipelago on native, and keeping
BizHawk/US remains the best default.

## Limitations

- Skeleton rates measure non-pointer bytes only (8.9% of EU bytes,
  15.3% of US bytes erased as pointer-tainted); a segment whose
  content is mostly pointers (e.g. the EU main script table) scores
  nothing either way.
- Whole-string text search misses strings split by control bytes;
  the 45 English misses need individual checks, not a bulk verdict.
- LZ10 identity was spot-checked on 5 objects, not all 4,283.
- 2,021 tiny segments (<16 B) are unclassified; `tables_misc`
  (49.8%) is a mixed bag and its lowest members were not individually
  audited.
- The US-only coverage figures (§5) conflate layout differences
  with missing content; treat them as an upper bound on US-only
  data, not a measurement of it.
