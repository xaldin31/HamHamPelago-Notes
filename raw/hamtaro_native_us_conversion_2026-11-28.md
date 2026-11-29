# hamtaro-native → US ROM (AH3E): conversion feasibility

Date: 2026-11-28. Static analysis only. Read the prior analysis first:
`~/workspace/hamtaro/hamtaro_native_analysis_2026-11-28.md`.
Decomp clone: `~/workspace/hamtaro/hamtaro-heartbreak-decomp-analysis/`
(shallow, HEAD `14f0aec`, the exact commit the port pins). Port clone:
`~/workspace/hamtaro/hamtaro-native-analysis/` (HEAD `46c5554`).
US ROM used read-only for header/padding measurements only.
No HamHamPelago or port files modified, nothing pushed, no ROM shared.
Method note: after the clone, an execution-risk check flagged the cloned
content, so this pass used read-only inspection only (file viewing, text
search, read-only byte measurement of the local US ROM). No decomp/port
code was built, executed, imported or tested. The full code-diff spike
in §5 would need that tooling run, and is flagged as such.

## Verdict

Feasible in the sense that nothing here is impossible — and not feasible
as a shortcut. Converting the port to the US ROM is a second decompilation
project, not a config change. The EU decomp is 14,487 segments, of which
13,191 are *data* (9.1 MB: scripts, text in 5 languages, maps, graphics,
music, tables) that are EU-specific by address and largely by content.
The C engine (~4,214 functions) is probably 95%+ identical logic, but
every absolute address in it — RAM layout, ROM tables, dispatch keys,
script pointers — is EU, and the RAM layout is a *re-layout*, not a
uniform shift, so there is no offset to add. The honest refined estimate
is **4–9 months for a US port with AP parity**, with the wide range driven
by how much of the EU data work transfers. AP-on-EU-first is strictly
cheaper (2–4 weeks minimal, prior estimate stands) and is the right order
if the goal is working Archipelago soon; converting to US first only wins
if US preservation (seeds, saves, traces) is worth ~6 months to you.
Recommendation: **neither as a migration now — AP-on-EU-first if the
native port is pursued at all, and only after the §5 spike.**

## 1. How the EU decomp is structured

- Repo: `josealmon/hamtaro-heartbreak`, EU AH3P rev 0, 16 MiB.
  README: builds `hamtaro-heartbreak.gba`, SHA-1
  `b016328e4880f0413b9335c95758ba9c09e53710`, SHA-256
  `40196832…469ffd8` (same hash the port pins in `config/rom.json`).
  Created 2026-10-21, single author, 1 star. No US reference anywhere:
  zero hits for `AH3E` / `US ROM` / `USA` / `American` in
  `src/ docs/ config/ include/` (verified by text search).
- `config/segments.json`: **14,487 segments** (verified by count):
  `data` 13,191 segments / 9,102,339 bytes; `c` 528 segments /
  332,660 bytes; `asm` 19 segments / 4,252 bytes; `padding` 741
  segments / 7,337,728 bytes; `unknown` 7 segments / 45 bytes;
  `header` 192 bytes. Total 16,777,216.
- Code fraction: C+asm ≈ 337 KB of 16 MiB (~2%); data ≈ 9.1 MB
  (~54%); padding ≈ 7.3 MB (~44%, trailing `FF` from file offset
  `0x900EC8` to EOF, per `docs/build.md` and `docs/analysis.md`).
  Max C segment ends at file offset `0xEDDE0` — all native code lives
  in the first ~1 MB of the ROM; everything above that is data.
- Inventory (`docs/analysis.md`): 4,284 reviewed entries — 4,214 C
  functions, 68 ASM functions, 2 boot entries. 128,115 instructions
  match ROM/ELF code modes. Only 45 bytes in 7 ranges remain
  unidentified (40 zero-filled gaps + `04 00 00 00` at `0805779C` +
  byte `0x21` at `08097061`).
- Matching verification: `project.ps1 build` rebuilds the whole ROM
  and ELF and requires **byte-for-byte ROM equality** plus the 16 MiB
  size and SHA-256 in `config/rom.json`; with a reference ROM present
  it compares every byte and reports the first difference
  (`docs/build.md`). Gameplay verification is mGBA replays with
  complete emulator-state, framebuffer and SRAM equality at
  checkpoints (`docs/testing.md`). This is a *matching* decomp in the
  pret sense, not a clean-room reimplementation.
- Toolchain (pinned in `toolchain.lock.json`): agbcc (pret commit
  `da598c1`), `old_agbcc`, a derived compiler profile
  (`config/derived-compiler.json`, `config/compiler.json`:
  agbcc `-O2 -mthumb-interwork`), MSYS2 20260927, Ghidra 12.1.4,
  Java 21, mGBA 0.10.5. Build is **64-bit Windows + PowerShell**
  (`.\project.ps1 setup` / `.\project.ps1 build`); setup installs
  portable tools under `../../work/hamtaro` (or `$HAMTARO_WORK`).
  No ROM is needed to build — sources + tools only.
- Layout: `src/` by system — `core/`, `graphics/`, `actors/`,
  `scripts/`, `text/`, `save/`, `audio/`, `runtime/`, `data/`; the
  port's `src/game/` mirrors this 1:1 (`book.c`, `script.c`,
  `save_group3.c`, `pair_list.c`, …). `src/data/text/` is 40 JSON
  catalogs (families CF98/CFA4/CFB0/CFBC/CFC8, dialogue pools,
  glyph maps); `src/data/graphics/` holds tile/graphic catalogs.
  `tools/` has the reusable machinery: `analyze.py`
  (native-instruction inventory), `project.py` (build/generation),
  `task_text.py`, `tiles.py`, `palette.py`, `native_flow.py`,
  `runtime.py`, `indirect.py`.
- EU-specificity: total. Every address is AH3P. `config/symbols.json`
  (1,867 lines) is EU RAM/ROM addresses (`gGameFlags 0x03002180`,
  `gScriptCursor 0x03002c60`, `gWordChoiceRow 0x30007a1`, …).
  `config/segments.json` is an EU address map — each C function is
  pinned to its EU ROM offset with compiler profiles, register
  bindings and empty-asm constraints needed to reproduce agbcc's
  exact bytes. There is **no region abstraction anywhere**: no
  `#ifdef REGION`, no per-region table, no US config. The text
  system is 5-language by construction (selectors 0–4 =
  EN/IT/DE/FR/ES, separate physical objects per language, e.g.
  CF98 slot 4–7: EN `08591658`, IT `08594068`, DE `08596DC4`,
  FR `08599661`, ES `0859C537`).

## 2. US vs EU ROM comparison

Labels: [verified] = measured/read directly; [sampled] = small-n
comparison; [inferred] = reasoned, untested.

### Headers and sizes [verified]

| Quantity | US (AH3E, local ROM) | EU (AH3P, decomp/port) |
|---|---|---|
| Size | 8,388,608 (8 MiB) | 16,777,216 (16 MiB) |
| Title | `HAMUTARO3` | `HAMUTARO3` (same internal title, inferred from port docs; EU header is in `asm/header.s`) |
| Game code | `AH3E` | `AH3P` |
| Maker / revision | `01` / 0 | `01` (assumed same maker) / 0 |
| MD5 | `42cca53c94c0bb8e5146631945bf0cd9` | n/a (EU identified by SHA-256 `40196832…469ffd8`) |
| Real content end | file offset `0x6CC538` (~7.13 MB); longest `FF` run 1,260,232 bytes from there to EOF | file offset `0x900EC8` (~9.41 MB); 7,336,248 trailing `FF` bytes after |
| `FF` fraction | 16.3% of the file | ~43.7% (padding alone) |

The size gap is *not* just padding: EU has ~2.27 MB more real
content than US (~9.41 vs ~7.13 MB). The natural explanation is the
4 extra languages (each language is a separate physical text object
set) plus larger/different tables — [inferred], consistent with the
text docs. US English text is presumably a subset of EU's English
objects, but at different addresses (see below).

### Code: same logic, shifted addresses [sampled, n=2]

Our two US-traced evaluator functions vs their EU counterparts named
in `docs/scripts.md`:

| Function | US address | EU address | Delta |
|---|---|---|---|
| op 0x22 predicate evaluator | `0x0800810c` | `EvaluateWordExpression 0x080084C0` | +0x3B4 |
| op 0x23 evaluator | `0x080082f8` | `UpdateWordExpression 0x080086AC` | +0x3B4 |

Both shift by exactly +0x3B4 — but that is a sample of two functions
in the same `0x08008000` neighbourhood, and it does *not* generalise:
EU `MainScriptDecompressStaged` is at `0x08001658`
(`segments.json`), EU `game_flags` (Get/SetGameFlag) at
`0x08001458`, EU key-mask callbacks at `0x0801C760–0x0801C8D0` —
while our US traces put the input-refresh native at `0x080498f5`
and the SWITCH dispatcher at `0x080029fc`, with no clean EU
counterpart identified by name (the decomp uses descriptive names,
not the original symbols, so name matching is impossible in
general). [Sampled] conclusion: early code is shifted by a
*hundreds-of-bytes* amount that varies by region; there is no single
code offset. A real answer needs a function-by-function binary diff
(see §5 spike) — that was not run in this pass (see method note).

Note the structural fact that makes a diff tractable: all native code
in both ROMs lives in the first ~1 MB (EU max C end `0xEDDE0`; US
code regions we traced are all below `0x080D0000`, with script *data*
above). The code to diff is ~337 KB, not 16 MB.

### RAM layout: a re-layout, not a shift [verified]

| Quantity | US | EU | Delta |
|---|---|---|---|
| Event-flags base | `0x03002170` | `0x03002180` | +0x10 |
| Byte vars base | `0x02003990` | `0x02004520` | +0xB90 |
| Word vars (u16) base | `0x02003990` region | `0x0201DC40` | different area |
| Script cursor (pc) | `0x03002C50` | `0x03002C60` | +0x10 |
| Word acquisition table | `0x030037C0` | `0x030037F0` | +0x30 |
| Learned count | `0x03003DB0` | `0x03003E30` | +0x80 |
| Menu cursor row/col | `0x030007A1`/`0x030007A0` | same | 0 |
| Menu state | `0x03001F84` (mode) | `0x03001F94` (`HN_CHOICE_STATE`) | +0x10 |
| Subscene byte | `0x03001F58` | `0x03002158` (`HN_CHOICE_FLAGS`) | +0x200 |
| Entity base pointer | u32 `0x03002D88` | `0x03002D88` is `HN_MOSAIC` | — (same address, different meaning) |
| Render slots base | (via entity ptr) | `0x03002D98` | — |
| Record slots / counters | loves `0x0201D0CC` | `0x0201CB20` / `0x0201CC20` | different area |
| Script vars (u32) | `0x03002BB0` | `0x03002BB0` | 0 |

Deltas range from 0 to +0xB90, and one address changed meaning
entirely. **There is no offset translation for RAM.** Every client
constant must be re-derived from the EU/US layout tables, which is
exactly what the port's `src/game/state.h` already is for EU
(~150 named addresses) — a US port needs its US twin.

### Scripts, text, maps, saves [verified structure / inferred content]

- Script *bytecode* is ROM **data**, not code (it lives in the
  9.1 MB data region in EU). The interpreter (opcodes 0x1D SWITCH,
  0x1E CALL, 0x22 predicate, 0x23 evaluator, 0x2D SETVAR, 0x33
  BRFLAG, 0x46 SETFLAG, 0x3C animation branch) is identical in
  numbering between US and EU [verified from port `script.c` vs
  our US traces]. So the *engine* transfers; the *scripts* do not:
  our US script fragments (2.14 main loop `0x08065C6A`, feet
  SWITCH `0x08065C99`, 2.8 gate `0x08066C54`, Hamtast chain,
  Spat `0x080CAxxx` fragments) are EU-data at unknown EU offsets,
  and EU scripts embed absolute ROM pointers (e.g. main table
  `0x0858E5D4`, 97 entries, opcodes 00–60; record descriptors
  `0x0858CFE8`) that point at EU tables.
- Text: EU English strings are presumably the same strings as US
  (same game, same English script) but stored as separate physical
  objects at EU addresses, interleaved with 4 other languages.
  [Inferred; the word "Hamtast" does not appear in the EU text
  JSONs — word names live in a different catalog, not checked.]
  Word IDs 1–86 and the 21 reconciliations presumably match
  [inferred, untested].
- Saves: same *format* family [inferred, medium confidence] — EU
  save groups (0: 238 B, 1: 1,482 B, 2: 1,802 B, 3: 1,642 B, 4:
  11,220 B; SRAM primary `0E000000`, backup `0E004000`; group-4
  records 220 B, stride `0xDC`) mirror the US save system we
  already use (32 KiB SRAM, groups, checksums). But group contents
  are copies of RAM regions whose layout shifted, so a US `.sav`
  will not load meaningfully into the EU port and vice versa.
- What is *known* to differ in content: 5 languages vs 1; all
  absolute ROM pointers; RAM layout; every data-table address
  (e.g. EU book tables `0x086E719C…`, EU map banks
  `0x0858DAE4`, EU task bundles `0x085A4B80`).

## 3. Conversion routes, ranked

### (a) Adapt the EU decomp to US by binary-diffing US vs EU — the real route

Steps: (1) Build the EU decomp (Windows, `project.ps1 setup/build`;
  verify byte-equality against the EU hash — no EU ROM file needed
  to build, only to verify). (2) Run the decomp's own inventory
  tooling (`tools/analyze.py`, `tools/native_flow.py`) against the
  US ROM to get US function boundaries. (3) Binary-diff US code
  (~337 KB, first ~1 MB) against EU code function-by-function:
  identical functions keep their C source and get a new US address
  in `segments.json`; differing functions get re-matched (agbcc
  profile tweaking per function, as the EU authors did — register
  bindings, empty constraints). (4) Re-derive the 13,191 data
  segments for US: text (English only, re-extract from US ROM
  with the EU generators in `tools/task_text.py` etc.), scripts
  (re-extract US script bytecode as data), maps, graphics, tables.
  (5) Rebuild a US ROM and iterate to byte-equality against the US
  MD5 `42cca53c…`. (6) Re-run the mGBA replay verification for US.
  Is the decomp itself enough as the EU reference? Yes — that is
  its purpose: it *is* the EU ROM in source form, byte-exact, so no
  EU ROM file is needed for the diff (only the US ROM, which we
  have). This is the only route that yields a true US matching
  decomp, and it reuses all EU tooling and C sources.
  Cost driver: step (4), the data. Code is ~2% of the ROM; data is
  ~54% and every data object needs a US address + content check.

### (b) Fresh US matching decomp using EU as a template

Same work as (a) in practice, just organised as a new repo instead
of a fork: copy the EU repo, replace `config/rom.json` (AH3E,
8 MiB, US MD5/SHA), `config/segments.json`, `config/symbols.json`,
then redo §3(a) steps 2–6. The EU C files transfer almost
verbatim (same logic, new addresses); the *matching* work is
per-function compiler-profile verification against US bytes, which
is the bulk of what the EU authors spent their time on (each
function carries evidence notes in `segments.json`). No new
tooling needs inventing — agbcc + the EU `tools/` + Ghidra 12.1.4
are all pinned and reusable. Manual work is dominated by
functions whose US bytes differ from EU (different code, not just
shifted) and by all data extraction. Do not underestimate the
"matching" part: it is what makes the decomp trustworthy, and it
is per-function hand work, even with tooling.

### (c) Make hamtaro-native dual-region / region-agnostic

What changes in the port (all verified locations):
- `src/app/rom.h`: `rom_size` is a hardcoded `16777216`;
  `src/app/rom.cpp:33–35`: `wrong_size` if size ≠ 16 MiB,
  `wrong_identity` unless bytes `0xAC` == `AH3P` and byte `0xBC`
  == 0, `wrong_hash` unless SHA-256 == EU hash.
  `src/app/session.cpp:21` throws unless a verified AH3P rev 0
  ROM is present. A US entry needs a second ROM identity
  (AH3E, 8 MiB, US SHA-256) and a region-selected validator.
- `src/game/state.h`: ~150 `HN_*` EU addresses become
  per-region tables (or a second `state_us.h`). Every consumer
  (`script.c`, `book.c`, `save.c`, …) reads through these.
- `src/game/script.c` (and every `*.c` in `src/game/`): dispatch
  tables keyed by EU ROM addresses, e.g. `script.c:70`
  `{0x0801C708, set_key_mask}, {0x0801C72C, read_key_mask},
  {0x0801D398, reset_visuals}` — each table needs a US-keyed twin,
  as do all ROM-address constants (book tables `0x086E719C…`,
  task bundles `0x085A4B80`, map banks `0x0858DAE4`, …).
- Save handling: `Session::capture_save` / `save.c` assume the EU
  SRAM layout; group contents are RAM copies, so a US save needs
  the US RAM layout (see §2) — mostly falls out of the state.h
  twin, but group sizes/offsets must be re-verified.
- Frontend: launcher language/ROM selection UI, profile
  separation (EU and US saves must not share one profile),
  Cable Link protocol 1 is AH3P-only (US link would need its own
  protocol id / testing).
- This route *presupposes* route (a)/(b): you cannot write the US
  address tables without the US decomp (or an equivalent US
  address census). Route (c) is the packaging step after (a),
  not an alternative to it. Dual-region roughly doubles the
  port's address surface and its test matrix (every scenario × 2
  regions).

### (d) AP on EU first, add US later — cheapest to working Archipelago

Total effort is (EU AP: 2–4 weeks minimal / 1–3 months full
parity, prior estimates) + (US conversion: §5) *later*, but the
two phases share almost nothing except AP-client design lessons:
the EU client uses EU addresses, EU scripts, EU saves; the US
conversion redoes addresses, scripts and saves. Doing EU first
does not make US conversion cheaper, except that the AP *module*
structure (poll/inject/goal-watch in a fork) transfers and the
team learns the port's internals. It does get working
Archipelago months sooner, on EU. Downside: two platforms to
maintain, EU seeds/saves don't transfer to US, and the user plays
on Linux (Windows-only port is a separate blocker either way).

### (e) Shortcut: run US content through the EU engine without a US decomp?

No clean shortcut exists, for a structural reason: the engine and
the content are not separated by a stable interface. The C engine
contains ~150 absolute ROM addresses (`state.h`) *and* the US
scripts themselves contain absolute ROM pointers (tables,
descriptors, text bundles). Loading a US ROM into the EU engine
fails at every level: the launcher rejects it (size/code/hash),
the engine reads EU addresses out of the US ROM (wrong data), and
US script pointers resolve to EU tables that aren't there. A
"data-only patch at load time" would mean: after validation,
rewrite the in-memory US ROM buffer's pointers to EU equivalents
— i.e. build a full US→EU pointer map, which *is* the US address
census from route (a), plus a runtime patcher, plus accepting that
US scripts would then run against EU *code* paths whose behaviour
may differ in the details (e.g. the Might-T staging bug is a US
fact; is it present in EU? unknown). The only semi-viable
micro-shortcut: run the *EU* ROM but inject US *English text*
— pointless for AP, since AP needs US logic, not US words.
Verdict: (e) saves nothing; it is route (a) with extra runtime
complexity and less verifiability.

## 4. What breaks on a naive ROM swap

Swap the EU ROM for the US ROM with no other change (hypothetical —
the launcher blocks it at three checks: size 8 MiB ≠ 16 MiB,
code `AH3E` ≠ `AH3P`, SHA-256 mismatch; `rom.cpp:33–35`,
`session.cpp:21`):

- Launcher: `wrong_size` → refuses to start. [verified]
- Script engine: reads EU table addresses (`0x0858E5D4` main
  table, `0x0858CFE8` record descriptors, `0x0858C6B0` default
  task script) out of the US ROM → wrong handlers / garbage.
  [verified mechanism, inferred outcome]
- RAM: flags at `0x03002180` (EU) vs `0x03002170` (US) — the
  client would read/write 16 bytes off; learned count
  `0x03003E30` vs `0x03003DB0` — EU address is scanline-profile
  storage in the other region's layout. [verified]
- Word-flag mapping (word_id + 70 in US): unverified in EU —
  the learn routine is in EU script/native code and was not
  traced here. Do not assume it transfers. [unknown]
- Couple detection: our 6 persistent flags (235/240/312/388 +
  proxies 147/102) are US flag numbers; the EU flag *numbers*
  for the same events are likely the same (flag numbering is
  content, not layout) but their *bytes* shift with the base
  (+0x10) — and the 6 transient-only couples need re-verification
  in EU scripts regardless. [inferred]
- Hamtast chain (var125, FLAG472/165/166/167/168, FLAG137,
  2.8 gate JNE var125==6): var125 is a byte-var *index* (125),
  so the *logic* likely transfers, but its RAM address moves
  (`0x02003A0D` → `0x0200459D` derived) and the gate/script
  addresses move; the chain must be re-traced in EU scripts.
  The Might-T staging bug and sel-9 deadlock are US ROM facts —
  whether EU has the same bugs is unknown and must be checked,
  not assumed. [inferred]
- Endings / FLAG400: flag *number* 400 likely the same event,
  byte moves to `0x030021B2` (derived); the VAR209=3 defeat
  marker and the 7/3 epilogue fragment are US script addresses
  (`0x080CA932`, `0x080CA9F8`) with EU counterparts at unknown
  offsets. [derived/inferred]
- Our 4 ROM patches, US addresses: starter branch file
  `0x33748` (GBA `0x08033748`); ent-19 reclist file `0x6CC600`,
  RECORDS `0x6741C`/`0x6743E`, PLACE BR `0x67155`; Might-T
  reclist file `0x6CC538`, patches file `0xC4142`/`0xC43BA`;
  sel-9 file `0x606A5` (GBA `0x080606A4`). None transfers: in the
  port, ROM code doesn't execute and the SHA-256 validator
  rejects modified ROMs; each becomes a C change or an
  in-memory post-validation patch in a fork, keyed to EU/US
  addresses respectively. [verified mechanism]
- Transfers directly (no rework): the *design* — 86 words, 12
  couples, 21 reconciliations, 7 Access items, the two goals,
  the AP option set, the check catalogue's *intent*. The opcode
  semantics (0x1D/0x1E/0x22/0x23/0x2D/0x33/0x46/0x3C) and the
  script-interpreter model. Everything else — every address,
  every script fragment, every save offset — needs re-derivation
  for the other region.

## 5. Refined effort estimate

Prior range was 3–12 months for US-ROM support in the port.
Refined, for one person who knows the current world code and has
a Windows build environment, **4–9 months to a US port with AP
parity**, broken down (ranges are wide because the data phase is
unmeasured):

| Phase | Work | Rough size |
|---|---|---|
| 1. Decomp setup | Build EU decomp + port; learn the matching workflow (agbcc profiles, `segments.json` evidence notes, `tools/analyze.py`); set up mGBA replay harness | 1–2 weeks |
| 2. Code diff | Binary-diff US code (~337 KB) vs EU function-by-function; re-pin C sources to US addresses in `segments.json`; re-match differing functions | 3–6 weeks |
| 3. Data tables | Re-derive 13,191 data segments for US: scripts, maps, graphics, music, record/word tables (English-only text is smaller, but every object needs a US address + content check) | 6–12 weeks (biggest unknown) |
| 4. Text / languages | Re-extract US English text with EU generators; drop 4 languages; verify word/flag mapping and dialogue routing | 2–4 weeks |
| 5. Build to byte-equality | Iterate `project.ps1 build` to US MD5 equality; fix mismatches function by function | 2–6 weeks (overlaps 2–4) |
| 6. Verification / scenarios | mGBA replays, full-story scenario runs, SRAM equality, save/load, endings; port the port's 24 scenarios to US | 2–4 weeks |
| 7. Port abstraction | Dual-region validator, per-region `state.h` + dispatch tables, profile separation, Cable Link protocol decision | 2–4 weeks |
| 8. AP re-hook | US-address client in the fork (poll/inject/goal-watch), 4 patches as C/in-memory changes, notifications UI, Generate flow rework, fuzz/sphere re-run on US | 3–6 weeks (overlaps the prior EU-AP estimate's shape, new addresses) |
| 9. Maintenance tail | Upstream drift (port pins decomp `14f0aec`; a US fork diverges immediately), Linux/Wine gap (port is Windows-only; user plays on Linux) | ongoing, unbudgeted |

Biggest unknowns that could blow it up: (i) how much US *code*
actually differs vs merely shifts — if EU/US code differs in
logic (not just addresses), phase 2 grows from re-pinning to
re-decompiling; (ii) the data phase — 13,191 segments is a lot
of objects, and US script content has never been inventoried at
that granularity (our traces cover the AP-relevant fragments,
not the whole ROM); (iii) whether the EU/US text and map data
are near-identical (cheap) or substantially re-authored
(expensive); (iv) the loves address and word-flag offset in EU
are still unverified, and equivalent unknowns will appear for US
in the port context; (v) licensing of the reconstructed logic
remains unclear (decomp/port report `license: null`).

Smallest spike to de-risk it (days, not weeks): (1) build the EU
decomp and confirm byte-equality reproduces locally; (2) run a
function-level binary diff of the US ROM's code region
(~0x08000000–0x080E0000) against the EU decomp's function
boundaries — count how many functions are byte-identical modulo
address shift, how many differ, how many are US-only/EU-only.
That single number (identical vs differing function count) is
the best predictor of phase 2/3 cost, and it is currently
unknown. Note: step (2) needs the decomp's analysis tooling /
a Ghidra diff run against the cloned repos, which was not run
in this pass (see method note) — it needs a go-ahead to execute
that tooling.

## 6. Recommendation

**Do not convert to US first.** It front-loads a 4–9 month
decompilation project before any Archipelago works on the native
port, to preserve US seeds/saves/traces that are only valuable
if the native port becomes the platform — which it is not yet
(Windows-only, one month old, single maintainer, no AP surface,
unclear licence). **AP-on-EU-first** is the correct order if the
native port is pursued: 2–4 weeks to a minimal playable EU AP,
proving the client architecture (fork + probe-pattern bridge +
EU addresses) on a platform that already exists, and only then
decide whether US conversion is worth months. The third option —
**neither**, i.e. keep BizHawk/US as the AP platform and treat
the port + EU decomp as a reference asset — remains the best
default, since the current world is finished, tested (133 tests,
187/187 beatable) and shipping.

If the user says go anyway, first step is the §5 spike: build the
EU decomp to byte-equality, then the function-level US/EU code
diff. Do not start phase 3 (data) until the diff count is known —
it is the only number that separates a 4-month job from a 9-month
one. Second step would be the US `segments.json`/`symbols.json`
census (phase 2), with the port's dual-region work (phase 7)
deferred until a US ROM actually builds byte-identical.
