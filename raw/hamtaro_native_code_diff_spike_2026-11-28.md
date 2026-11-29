# hamtaro-native → US ROM: code-diff spike

Date: 2026-11-28. User-approved execution of the decomp tooling.
Prior reports: `hamtaro_native_analysis_2026-11-28.md`,
`hamtaro_native_us_conversion_2026-11-28.md` (§5 spike spec).
Inputs: EU decomp clone `hamtaro-heartbreak-decomp-analysis/` (HEAD `14f0aec`);
US ROM read-only, local only (AH3E, 8 MiB, MD5 `42cca53c…`).
Artifacts: `~/workspace/hamtaro/code_diff_spike/` — `build_eu_linux.py`
(Linux build driver), `diff_us_eu.py` + `diff_followup.py` (diff scripts),
`diff_results.json` (per-function results), `build_log.txt`,
`verification.json`, `diff_summary.txt`.

## 1. Build outcome: YES — byte-equality reproduced on Linux

- `build/hamtaro-heartbreak.gba`: 16,777,216 bytes,
  SHA-256 `401968322b3245381da64dab35bdaacb3f82a404425c584867f00c45e469ffd8`
  — exactly the pinned EU hash. `build/verification.json`:
  `{"identical": true, "difference": null}`. All 14,487 segments rebuilt
  (0 reused), ~5.5 min. **No EU reference ROM was used** — there is no
  `baserom.gba` in the clone; the ROM was generated from sources only,
  which is the decomp's own claim and it held.
- Stock build is Windows-only, and the blocker is real and specific:
  `python3 tools/project.py build` on Linux fails first at the missing
  MSYS2 `.exe` tools (`Faltan herramientas…`), and after a toolchain shim
  at the derived compiler's pinned binary hash —
  `derived_compiler.py` raises `Compilador derivado modificado o de otra
  version` because the Linux-built derived compiler hashes to
  `019b3289…`, not the pinned Windows hash `224ec0f0…`
  (`config/derived-compiler.json`). That hash pin is the only hard
  Windows-only gate in `project.py`; everything else is portable Python
  plus standard tools.
- Linux workaround (all outside the clone, no tracked source modified):
  installed `gcc-arm-none-eabi`/`binutils-arm-none-eabi` via apt; built
  pret/agbcc from the pinned zip (SHA-256 `d4dee508…` verified) with
  `CC=gcc sh build.sh` — clean in 75 s, producing `agbcc`, `old_agbcc`,
  `agbcc_arm`; built the derived compiler the same way (patch applied,
  `final.c` SHA-256s match the spec exactly before/after patching;
  one fix needed: drop MinGW-only `-Wl,--no-insert-timestamp`, which
  GNU ld rejects); symlinked `arm-none-eabi-*.exe` → system binaries;
  ran the build through `code_diff_spike/build_eu_linux.py`, a driver
  that imports `project.py` unchanged and only substitutes
  `compiler_path()` with the Linux-built compilers. The produced
  compiler *binaries* differ from the Windows ones; their *output*
  (the ROM) is byte-identical, which is what matters.
- Consequence: the decomp itself is buildable and verifiable on Linux.
  The Windows-only blocker applies to the *port* (`hamtaro-native`,
  Win32 frontend), not to the decomp. A US decomp effort would not
  need a Windows machine for the matching work.

## 2. Diff method

- EU function boundaries: `build/function-symbols.json` from the fresh
  build — 4,282 `STT_FUNC` symbols (name, address, end, mode, kind,
  source). EU bytes from the rebuilt ROM; US bytes from the local ROM.
- Per EU function, two levels:
  - **raw-identical**: exact bytes found somewhere in the US ROM.
  - **normalised-identical**: bytes match after masking
    position-dependent material — Thumb/ARM branch immediates (BL/B/ADR),
    PC-relative literal loads, and 4-byte words that are plausible GBA
    pointers (EWRAM/IWRAM/IO/palette/VRAM/OAM/ROM/SRAM ranges).
- Follow-up: for each "differing" function, 32-byte masked-chunk hit
  rate in the US ROM, to separate "same logic, re-laid-out" from
  "genuinely different/absent". US-only code measured as bytes in the
  dense US code region (file `0xC0..0x10000`) not covered by any matched
  EU function.
- Limitations: normalised masking can in principle collide two different
  short functions (mitigated: 16-byte minimum, chunk follow-up);
  functions whose US version changed size/inlining count as differing;
  the diff covers **code only** — the 9.1 MB data region was not
  compared here.

## 3. Headline counts

| Class | Functions | % of classified (3,941) | Code bytes | % of bytes |
|---|---|---|---|---|
| Raw-identical | 284 | 7.2% | 18,934 | 5.7% |
| Normalised-identical | 3,575 | 90.7% | 290,552 | 87.3% |
| **Identical total** | **3,859** | **97.9%** | **309,486** | **93.0%** |
| Differing / absent | 82 | 2.1% | 23,294 | 7.0% |
| Tiny (<16 B, unclassified) | 341 | — | 2,706 | — |

- Total EU functions: 4,282. Classified code bytes: 332,780.
- Sanity check (the two sampled evaluators from the prior report):
  `EvaluateWordExpression` (EU `0x080084C0`, 318 B) is **raw-identical**
  at US `0x0800810c` (delta −0x3B4); `UpdateWordExpression`
  (EU `0x080086AC`, 470 B) is **normalised-identical** at US
  `0x080082f8`, raw similarity 0.989. The +0x3B4 sample generalises
  only locally — see deltas.
- Address deltas: **1,875 distinct deltas** across matched functions.
  Most common: −0x44C (335 functions), −0x17EE0 (196), +0x2D12C (185),
  −0x6AC0 (130). 63 functions sit at delta 0. There is no single shift;
  the code is the same logic re-laid-out in blocks, exactly as a
  region rebuild with extra language data would produce.

## 4. The 82 differing functions

- All 82 are Thumb C functions. By content they cluster in
  text/word-choice UI (`UpdateWordChoiceDialog` 1,776 B,
  `CountTaskTextItems`, `MeasureTaskTextWidth`), save/record UI
  (`ScriptCallbackBuildSaveListSelectionDetail`,
  `ScriptCallbackConsumeSelectedGameRecord`), scene-panel and
  communication callbacks, and task-text rendering. That clustering
  is consistent with EU's 5-language UI vs US's 1 language, plus
  record/save UI differences — not with random engine divergence.
- Chunk follow-up splits them: 43 have **zero** 32-byte chunk hits
  (6,738 B — genuinely different or absent in US, e.g.
  `ScriptCallbackPrepareGameRecordMessageText`,
  `SetWordChoiceSelectionDisplay`, `UpdateSceneMenu`); 20 have
  ≥0.3 chunk hit rate (largely the same code, locally re-laid-out —
  e.g. `UpdateWordChoiceDialog` itself is 90.6% chunk-identical
  despite failing whole-function match); mean chunk hit rate 0.187.
  The genuinely-different set is therefore ~43 functions / ~6.7 KB,
  and the rest are re-matching work, not re-decompiling.
- US-only code: in the dense code region (file `0xC0..0x10000`) only
  8,912 of 65,344 bytes (13.6%) are uncovered by matched EU functions,
  in 22 runs ≥32 B (largest 2,446 B at `0x080084CE`, immediately after
  the evaluator pair). Matched US functions span
  `0x080001A4..0x080E72CC`. (The 75.6% uncovered figure for
  `0xC0..0xEDDE0` is dominated by script/text *data* interleaved above
  `0x40000` and must not be quoted as US-only code.)

## 5. What this does to the estimate

- Prior estimate (conversion report §5): **4–9 months** to a US port
  with AP parity, code diff 3–6 weeks, data tables 6–12 weeks (biggest
  unknown).
- The code phase is now de-risked toward its low end: 97.9% of
  functions transfer with re-pinning only, ~43 genuinely different
  functions need re-matching, and the build/verify loop works on
  Linux. Phase 2 (code diff) is realistically **2–3 weeks**, not
  3–6. That does not move the total much, because the total was
  never code-bound.
- **Revised estimate: 4–8 months** (low end firmer, high end unchanged).
  The swing factor is untouched by this spike: the **data phase**
  (13,191 segments, 9.1 MB of scripts/text/maps/tables) was not
  compared at all. If EU/US data turns out near-identical in structure
  (same tables, English subset), the job lands near 4 months; if
  scripts and text were substantially re-authored per region, near 8.
- The ranking from the conversion report stands: AP-on-EU-first
  (2–4 weeks minimal) is still strictly cheaper than converting
  first, and keeping BizHawk/US remains the best default. Nothing
  in this spike changes that — it only makes the convert-first route
  less scary on the code side.

## 6. Recommended next step

- If conversion is pursued: the next de-risking step is a **data
  inventory diff**, not more code work — compare the EU decomp's data
  segments (scripts, text catalogs, map banks, record tables) against
  the US ROM the same way: extract EU data objects from
  `config/segments.json` + the rebuilt ROM and check presence/shape
  in the US ROM. That is the number that separates 4 months from 8.
- Do not start phase 3 (US `segments.json`/`symbols.json` census)
  until the data-diff number is known.
- The Linux build path documented here (`code_diff_spike/`) is
  reusable for that work and for any future US decomp attempt.
