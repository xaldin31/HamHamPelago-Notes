# hamtaro-native — feasibility analysis for HamHamPelago

Date: 2026-11-28. Static analysis only (no emulator, no ROM, no builds run).
Clone: `~/workspace/hamtaro/hamtaro-native-analysis/` (shallow, HEAD `46c5554`
"Release Hamtaro: Ham-Ham Heartbreak 1.0.0"). Upstream:
https://github.com/josealmon/hamtaro-native — public, created 2026-10-30,
2 stars / 0 forks / 0 open issues (GitHub API, 2026-11-28), 1 release (v1.0.0),
138 commits (per brief; not independently counted). Single author (josealmon).
Based on the matching EU decompilation https://github.com/josealmon/hamtaro-heartbreak
("Matching decompilation … European AH3P revision 0", created 2026-10-21,
1 star, 0 forks); the port pins decomp commit `14f0aec`
(`docs/architecture.md`, "Reference and runtime").

## Verdict

Real, high-quality native port — and a poor fit for HamHamPelago right now.
It is EU-ROM-only, Windows-x64-only, one month old, single-maintainer, with no
AP hook surface in the shipped app and a launcher that rejects modified ROMs.
Moving the randomizer to it is a new project (weeks–months), not a migration.
Keep BizHawk + US ROM as the AP platform; watch the port, and spike it later
before committing. The EU matching decomp behind it is the more strategically
interesting asset for our tracing work.

## 1. What it is, technically

- A native Windows port, not an emulator. "The game logic runs as compiled
  x64 code, with SDL3 handling the desktop window, audio and controllers"
  (`README.md`). "There is no ARM interpreter or JIT in the application"
  (`docs/architecture.md`). Game logic + hardware-compat code compile as C17;
  the Windows frontend is C++20 + SDL3 3.4.18 + Dear ImGui 1.93.0
  (`docs/architecture.md`; `CMakeLists.txt:3-10`).
- The underlying decompilation is claimed *matching* (byte-identical rebuild
  of the EU ROM), which is why the port can be this faithful. I did not verify
  the matching percentage — treat as the author's claim.
- Build: CMake 3.25+, Visual Studio Build Tools, `cmake -S . -B build -A x64`
  (`README.md`, "Building from source"). CMake fetches SDL3/ImGui.
  CI is Windows-only (` .github/workflows/build.yml`: `runs-on: windows-2025`).
- ROM: player supplies the EU ROM; it is **not** included. Pinned identity in
  `config/rom.json`: Europe, `AH3P`, revision 0, 16 MiB, SHA-256
  `40196832…469ffd8` (`config/rom.json:7`). "Other regions, revisions and
  modified ROMs are not supported" (`README.md`, "Supported ROM").
- No BIOS needed; mGBA-derived BIOS arithmetic helpers run as native C
  (`src/gba/bios_math.c`, MPL-2.0, see `NOTICE.md`).
- Tested scope (`docs/architecture.md`, "Tested scope"): main story through
  Spat's defeat, credits and postgame; all 21 reconciliations + epilogue;
  all 86 Ham-Chats; all five ROM languages; Cable Link dance exchange between
  two packaged windows. Gaps admitted: no clean-Windows-install test, no
  uninterrupted full desktop playthrough, no two-physical-PC link test.
  Verification is unusually strong: input scenarios in `tests/scenarios/`
  (24 JSON route files, e.g. `spat_battle.json`, `menus.json`), full-SRAM
  comparison after replays, and differential checks against Unicorn ARM
  oracles + mGBA oracles (`docs/testing.md`).

## 2. Architecture — where game state lives

- **The GBA RAM model is still emulated in host memory.** `HNMemory`
  (`src/gba/memory.h`) holds plain host arrays: `ewram[262144]`,
  `iwram[32768]`, `sram[32768]`, plus palette/VRAM/OAM, accessed through
  `hn_read8/16/32` / `hn_write8/16/32` with GBA mirroring/side effects.
  So the AP client's read/write model *conceptually* survives — same idea as
  BizHawk RAM access, different (EU) addresses (see §3).
- **The script engine still interprets the original bytecode.**
  `src/game/script.c`: `hn_main_command` / `hn_main_frame` dispatch opcodes
  read from the ROM; opcode numbering matches the US ROM (0x1D SWITCH,
  0x1E CALL, 0x1F RET, 0x22 predicate, 0x23 evaluator, 0x24 menu, 0x25
  text-task callback, 0x2D SETVAR, 0x33 BRFLAG, 0x46 SETFLAG, 0x3C animation
  branch). Scripts, text, maps, music and tables are read from the validated
  ROM buffer at runtime (`docs/architecture.md`); the native C code is the
  *engine*, the EU ROM is the *content*. ROM function addresses resolve
  through "typed native dispatch" with per-binding argument/consumed-byte
  contracts.
- **Game state struct:** `HNGame` (`src/game/runtime.h`) bundles `HNMemory`,
  clock, APU, script/render/background/graphics/tasks/audio state, a
  `pixels[]` framebuffer and `samples[]`. One original update per VBlank
  (`hn_game_frame`), native clock `16777216/280896` Hz.
- **Saves:** original 32 KiB SRAM format, checksums and timing retained
  (`docs/architecture.md`, "Profiles and persistence"). Profile is
  `%USERPROFILE%\.hamtaro-native` (`game.gba`, `settings.ini`, `game.sav`,
  one `game.sav.bak`); `--data-dir` overrides. **No save states**
  (`README.md`). SRAM is captured only after a clean update; a faulted update
  never overwrites the last committed snapshot (`src/app/session.cpp`,
  `Session::capture_save` / `persist`).
- **Cable Link:** `src/game/link.c` + `src/platform/lan.cpp`; a host mailbox
  `HNLink` (128-byte dance record + song index, "never serialized into the
  game's RAM or save", `src/game/link.h`) exchanged over nonblocking TCP,
  port 24816 (`src/platform/lan.h`, `default_port=24816`), protocol 1,
  AH3P-rev-0 only, trusted LAN only. This is a *precedent* for host↔game
  data exchange — but it is Ham-Jam-only, 2-player, not AP.

## 3. EU vs US differences — the gap is real and address-wide

All EU addresses below are confirmed from `src/game/state.h` (header comment:
"AH3P revision 0 address/layout metadata") and `src/game/script.c`.
US addresses are our project's traced values. Derived EU equivalents are
marked DERIVED (base + same index/flag arithmetic; the numbering scheme is
confirmed identical by the opcode implementations).

| Quantity | US (AH3E, ours) | EU (AH3P, port) |
|---|---|---|
| Event-flags base | `0x03002170` | `0x03002180` (`script.c` cases 0x33, 0x46) |
| Byte vars base (CONTROLS) | `0x02003990` | `0x02004520` (`script.c:20-24`) |
| u16 vars base (CLASSES) | (same 0x02003990 region) | `0x0201DC40` (`script.c`) |
| u32 script vars (VARIABLES) | `0x03002BB0` (assumed same) | `0x03002BB0` (`script.c`) |
| Script cursor (pc) | `0x03002C50` | `0x03002C60` (`script.c`) |
| Word acquisition table | `0x030037C0` | `0x030037F0` (`HN_BOOK_WORDS`, `state.h`) |
| Learned count | `0x03003DB0` | `0x03003E30` (`HN_BOOK_COUNT`, `state.h`) |
| Menu cursor (row/col) | `0x030007A1` / `0x030007A0` | same (`HN_CHOICE_ROW/COLUMN`, `state.h`) |

Derived EU equivalents (verify live before trusting): FLAG400 (defeat_spat
goal) → byte `0x030021B2` bit 0; FLAG67 (Sandy unlock) → `0x03002188` bit 3;
FLAG137 (Hamtast) → `0x03002191` bit 1; FLAG236 → `0x0300219D` bit 4;
var15 → `0x0200452F`; var125 → `0x0200459D`; var209 → `0x020045F1`.

Traps for a naive port of our client constants:
- `0x03003DB0` is **not** learned_count in EU — it is `HN_SCANLINE_PROFILE`
  (`state.h`). Reusing our US address would read scanline data.
- `0x03002170` is **not** the flags base in EU — op 0x55 writes it as a
  single state byte (`script.c` case 0x55), and case 0x0F clears it.
- Word→flag offset (word_id + 70 in US) is **unverified** for EU; the learn
  routine lives in EU ROM scripts/native code and was not traced here.
- Loves counter: not located in this pass (US `0x0201D0CC`; EU record
  counters sit at `0x0201CC20`, a different area — do not assume).
- EU ROM has 5 languages (EN/FR/DE/ES/IT, selectable in the title menu);
  US has 1. Text IDs, word IDs (1–86) and the 21 reconciliations presumably
  match, but that is an assumption until checked against the EU scripts.
- EU .sav is the EU SRAM layout; a US BizHawk .sav will not transfer
  (inferred from the address shifts + "original SRAM format" — not tested).
- No US support anywhere: `config/rom.json` pins AH3P + SHA-256; the
  launcher rejects other regions/revisions/modified ROMs (`README.md`;
  `src/app/session.cpp`, `Session::start`: "A verified AH3P revision 0 ROM
  is required"); `src/app/rom.h` (`RomStatus::wrong_hash`). There is no
  region abstraction, no US config, no multi-ROM table — US support would be
  a porting effort of its own (§7iii).

## 4. Feasibility — what an AP client for the port would look like

There is **no AP hook surface in the shipped app**: no Lua, no plugin API,
no socket/IPC, no memory-access API. `Session::game()` (`src/app/session.h`)
returns `const HNGame*` (read-only). The closest existing surface is the
*test-only* probe DLL (`tests/integration/reference_probe.c`, comment:
"Optional private oracle bridge. Never installed or shipped with the app"):
it exports `hn_probe_game_memory`, `hn_probe_read`, `hn_probe_seed` (raw
guest-RAM write, any of EWRAM/IWRAM/IO/palette/VRAM/OAM/SRAM),
`hn_probe_game_frame` / `hn_probe_game_advance`, and full fault reporting —
i.e. exactly the read/write/step primitives a BizHawk-style client needs.
`tools/run_scenario.py` already drives the game headlessly through it with
read-only state observations (and explicitly "does not inject RAM" —
`docs/testing.md`), and `hn_session_tests` drives a full session. That is
the proven pattern to copy, not a shippable interface.

Options, ranked:

- **(a) In-process hooks in a fork (best).** Fork the port; add an AP
  module in `src/app/` + a small native client thread. Hook points that
  exist: per-frame `Session::frame` (poll + inject each frame, mirroring
  BizHawkClient's `game_watcher`); `hn_read8`/`hn_write8` for flag/var/book
  access; `HNLink`-style host mailbox as the item-injection channel
  (precedent: host data the game reads via callbacks, never serialized);
  `Session::capture_save` for save/load sync; `hn_save_write_groups` for
  save events. Missing and must be written: the entire AP protocol client
  (websocket, slot/auth, `check_locations`, `StatusUpdate`, item receipt)
  — either a new C++ client or a bridge to the existing Python client.
  Item injection = the same RAM writes we do now (set word flag +
  acquisition-table bit + learned-count increment), at EU addresses.
  Check detection = poll EU flags/book/loves each frame. Goal detection =
  poll EU FLAG400 (`0x030021B2`) / couple count. Notifications: the port
  has no `gui.addmessage` equivalent; an AP banner would need ImGui overlay
  work in the frontend.
- **(b) External process reading/writing its memory (fragile).**
  No stable IPC exists; the shipped exe exposes nothing to attach to
  (no named pipe, no socket, no shared memory; the profile lock is
  exclusive). Reading the process's RAM from outside would mean
  OS-level memory scraping (Windows-only, ASLR, no stable offsets — the
  `HNGame` heap allocation moves). Not viable without fork changes, at
  which point it is just a worse version of (a). The probe-DLL route is
  the sane form of "external": a Python sidecar driving the game through
  the probe DLL's C API (ctypes), reusing our Python client logic with EU
  addresses — but then the sidecar *is* the game host (headless), not the
  shipped GUI app, and the probe is test infrastructure being repurposed.
- **(c) Built-in AP client in the port (largest).** A full Archipelago
  client (websocket + protocol + UI for server/slot/password + item
  queue + notifications) written in C++ inside the fork, plus EU
  re-tracing of all 187 checks. Cleanest end-user result, most work;
  also forks us away from upstream permanently.
- **(d) Keep BizHawk for AP, port only for play (no AP).** Works today
  with zero code: the port is a good vanilla EU player. But it is not an
  AP platform — no checks, no items, no goals — and progress in it cannot
  transfer to a BizHawk AP run (different ROM region, different .sav
  layout, no save states). Only useful as a casual-play sidegrade.

## 5. Our 4 ROM patches — can they be ported?

Our patches are US-ROM binary patches applied by `Rom.py` (bsdiff-style).
In the port, **ROM code does not execute** — all code is native C, and the
ROM is only data (scripts/text/maps/tables). Consequences per patch:

- Starter-branch patch (ARM code in `Ham_ApplyPendingLearnedWord`,
  US `0x0803369c` region): becomes a **C source change** in the fork
  (the native equivalent of the learn routine, likely in `book.c` /
  engine code) — small, once the EU routine is located via the decomp.
- Ent-19 reclist + place patches (ROM data tables / placement routine):
  the reclist data is read from the EU ROM at runtime, so a binary patch
  to the ROM file would change the SHA-256 and be **rejected by the
  launcher**. In a fork it must be done as an in-memory ROM-buffer patch
  after validation, or as a C change in the code that consumes the reclist.
  Medium — needs the EU reclist/placement code located first.
- Might-T staging patch (ROM code + data): same as starter — C source
  change, after locating the EU staging routine in the decomp.
- Sel-9 exit patch (1-byte ROM code change): C source change, trivial
  once located.
- Net: no patch survives as a binary patch. The port's SHA-256 validation
  is a hard blocker for our current `Rom.py` approach — any seed patching
  must move into fork source or post-validation in-memory patching, and
  the `Generate` → patched-ROM flow would need redesigning (there is no
  patched ROM to distribute; the "patch" would be fork behaviour keyed
  off seed metadata, or a per-seed ROM-buffer patch applied at load).

## 6. Risks / blockers

- **Windows-only.** `CMakeLists.txt:12-14`: `FATAL_ERROR "Hamtaro Native
  currently targets Windows x64"` unless `WIN32` + 64-bit. Only a Windows
  preset exists (`CMakePresets.json`). Frontend uses Win32 APIs directly
  (`src/app/main.cpp`: `windows.h`, `shellapi.h`, `gdiplus.h`; link libs
  `ws2_32`, `iphlpapi`, `shell32`, `ole32`, `bcrypt`, `gdiplus`). The user
  plays on Linux — this port would need Windows or Wine/Proton, neither
  tested nor claimed. `hn_core` (C17 game + SDL3) is plausibly portable,
  but the app layer is not.
- **EU-only; no Linux, no macOS, no US ROM, no save states, no Lua,
  no BizHawk connector.** Every one of those is a current-project
  dependency.
- **Maturity / maintenance risk.** One month old (created 2026-10-30),
  1 release, 2 stars, 0 forks, 0 issues, single author. If upstream
  stalls, we own the fork. Counterweight: the work is unusually rigorous
  (matching decomp + Unicorn/mGBA differential oracles + full-story
  scenario replays), which lowers the "abandoned buggy port" risk.
- **License.** GitHub API reports `license: null` for the repo. `NOTICE.md`
  covers SDL (zlib), ImGui (MIT), mGBA helpers (MPL-2.0) and states "No
  blanket license is assigned to reconstructed game logic." Forking /
  redistributing a modified build therefore has unclear licensing for the
  game-logic code — get clarity before building on it publicly.
- **Multiplayer ≠ AP.** Cable Link is a 2-player Ham-Jam swap over LAN
  (TCP 24816, protocol 1, AH3P-only). Archipelago multiworld (websocket,
  MultiServer, cross-game items) is a wholly separate protocol with no
  code in the port.
- **Upstream drift.** The port pins decomp commit `14f0aec`; our fork
  would diverge from upstream on first AP change, and upstream has no
  extension/plugin story (`docs/architecture.md`, "Extending the port"
  describes adapting callbacks, not adding features).

## 7. Effort estimates (rough, labelled)

Assumptions: a Windows build environment is available; the EU matching
decomp accelerates re-tracing (addresses/names readable in C rather than
live-traced); the porter is one person who knows the current world code.
Unknowns that could move these by 2×: EU script-content differences
(award selector, couple detection, Hamtast chain), the loves address,
and whether the EU ROM's word-flag offset matches US.

- **(i) Minimal playable AP on the EU port: 2–4 weeks.** Fork + IPC/RAM
  bridge reusing the probe pattern + Python sidecar client adapted to EU
  addresses (check polling, item injection, FLAG400 goal) + a playable
  EU seed. Excludes the 4 ROM patches (play vanilla EU behaviour where
  possible) and excludes notifications UI. Biggest sub-task is the EU
  re-trace of the 187 checks (faster than the US trace was, because the
  decomp names everything — but still a real re-verification pass).
- **(ii) Full parity with the current US BizHawk world: 1–3 months.**
  (i) + all 4 patches re-implemented as C/in-memory changes + full
  EU verification (couples, Hamtast chain, endings, FLAG400 watch,
  notifications) + `Generate`/seed flow reworked around "no patched ROM"
  + docs + fuzz/sphere re-run on EU. Plus ongoing fork-maintenance cost
  against upstream.
- **(iii) US-ROM support in the port itself: 3–12 months, highest
  uncertainty.** Requires a US matching decomp (none is public — the
  decomp repo is EU-only) or a diff-adaptation of the EU decomp to the US
  ROM: US text/scripts/maps/tables/addresses all differ to an unmeasured
  degree. Could collapse toward the low end if US/EU turn out to differ
  only in data tables, but there is no evidence for that yet — do not
  budget on it. This is the only tier that preserves our existing US
  seeds, saves and traces; (i)/(ii) abandon them for EU.

## 8. Recommendation

Do not switch. The port is the most credible "native PC Hamtaro" artefact
to appear, and it is worth watching — but for HamHamPelago it trades a
finished, tested US/BizHawk world for an EU-only, Windows-only,
one-month-old codebase with no AP surface, a ROM validator that rejects
our patches, and unclear licensing on the game logic. Suggested next step
if curiosity persists: a bounded spike (days, not a migration) — build the
port on Windows (or Wine), run the probe DLL + a scenario, and confirm
the derived EU addresses (FLAG400 `0x030021B2`, byte vars `0x02004520`,
book count `0x03003E30`) live. That spike answers the biggest unknowns
for (i) at low cost. Separately, the EU matching decomp may be useful to
our US tracing even without the port, as a named-function reference for
the engine (script op semantics, save groups, record handling).
