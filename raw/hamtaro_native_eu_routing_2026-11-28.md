# EU vs US routing — would switching ROMs change HamHamPelago routing?

Date: 2026-11-28. Static only (no emulator, no pushes, no ROM sharing).
EU reference: rebuilt EU ROM in `hamtaro-heartbreak-decomp-analysis/build/`
(byte-identical rebuild); US reference: local US ROM (read-only).
Confidence labels: **verified** = byte/structural match in both ROMs;
**sampled** = checked on the AP-critical subset; **inferred** = follows from
verified anchors but not directly observed.

## Verdict

**No — routing does not change.** All 10 regions, all 7 entrances, all
unlock gates, all 86 word lessons, all 12 couples, both goals and every
verified routing anchor are the same in EU and US, relocated not
rewritten. The single logic difference found lives in a debug-only menu
and never fires in normal play. What a switch would still cost is
**addresses only**: every RAM/ROM address shifts (flags base +0x10,
byte-var base +0xB90, learned count +0x80), the AP client's memory map
must be re-based, and the 4 ROM patches must be re-implemented at EU
addresses. No routing logic needs re-deriving.

## 1. Area / region structure — identical (verified)

- Map descriptors: all 168 entries compared, **0 mismatches** in
  `renderCount` / `activeEnd` / `backgroundCount` / `graphicsCount` and
  identical `initialWords` null/non-null pattern. Bank sizes EU = US:
  0:2, 1:7, 2:25, 3:23, 4:20, 5:38, 6:20, 7:8, 9:5, 10:18
  (bank 8 aliases bank 0). US bank table found by the 11-pointer alias
  signature at file 0x466944.
- Bank mapping: 1=Clubhouse, 2=Sunny, 3=Fun Land, 4=Sandy, 5=Boo,
  6=Wild Woods, 7=Spat, 9=Boutique, 10=world map/system.
- No room, exit, or connection exists in one region and not the other.

## 2. Entrances and unlocks — identical (verified)

- World-map router is byte-identical in structure: `29 0f 00 2d 0f 00 00
  1d 15` (RESULT=var15; SETVAR var15=0; SWITCH n=21) at US 0x080570ef /
  EU 0x08032df3, with an identical 21-entry RELOAD 1–21 table. The
  6-item destination menu just before it is identical (items → 2/1,
  2/4, 2/8, 2/10, 2/12, 2/14).
- World-map cursor var108: exactly **14 SETVAR sites in each ROM,
  identical value multiset** [1,2,3,4,5,6,7,1,1,2,3,7,1,1].
- var15 routers: **8 sites in each ROM**, identical table sizes
  [6,21,22,19,37,19,7,4] and identical RELOAD sequences, quirks
  included: bank4/6 duplicate-9 / missing-11; bank5's three `0x2d`
  (non-RELOAD) targets; bank7 [1,2,3,1,1,1,7].
- Area flags, SET-site counts (US = EU): 64:9, 65:9, 66:7, 67:10, 68:6,
  69:5, 70:4, 71:0. FLAG386 (Fun Land gate, 4/12) 1/1; FLAG391 1/1;
  FLAG400 (defeat) 3/3; FLAG401 2/2; FLAG402 (Ending 3) 2/2.
- FLAG2 / FLAG390: same unknown status in both — 1 SET site each, both
  in the debug-menu ladder (`shared_main_scripts`); FLAG2 has 10 BRFLAG
  reads in each ROM. Nothing gates on them in normal play in either.
- Gate couples' resolution flags, 1 SET site each in both:
  Oxnard 235, Arnie 240, Pashmina 312, Robot 388. (Sea Captain, Strong
  Couple have no resolution flag in either — transient selector+loves.)

### The one difference (debug-only)

Bank 4 entry 0's route menu (`gMapBank4RouteLabels`, 6- and 9-option
menus, EU 0x0806ef00 / US 0x080843xx): the 6th option sets
**var15=14 + FLAG16 in EU vs var15=1 in US**, and EU's MENU-6 path
also sets FLAG16 before RELOAD 14. Both menus only appear when
**flag 2 is set** — the entry branch jumps to the router when var15≥1
*or flag2==0* (port `script.c` case 0x33; decomp `docs/scripts.md:1766`
describes the same branch for bank 1 entry 0), and flag 2's only setter
in either ROM is the debug menu (decomp C uses `GetGameFlag(2)` only as
a cheat/key gate). In normal play the menus never show, so this changes
no route. It is a US debug-menu inconsistency (MENU-6 item 6 → 4/14,
MENU-9 item 6 → 4/1) that EU makes consistent (both → 4/14 + FLAG16).

## 3. Word lessons and couples — identical (verified on the AP-critical sample)

- All **86 word names identical** (case-insensitive), same indices 1–86
  (EU `src/data/text/task_word_texts_*.json` vs US `data/words.json`).
  EU catalog carries 5 texts per word [EN, IT, DE, FR, ES]; English is
  word-for-word the US list. Lesson order is by word ID in both.
- Hamtast chain anchors identical (prior spike): JNE var125==6 exactly
  4× in each ROM with identical spacing; SETVAR var125=7/8 and
  SETVAR var209=3 each a unique single site in both.
- Word flags 137 (Hamtast), 144 (Hamcheer), 109 (Might-T): 0 script
  SET sites in both (set by native learn code, not script).
- Ham-Jam flags: Monkey Salsa 328 1/1 (US 0x080c555c / EU 0x080b74dc);
  Hamour 329 1/1 (US 0x080c8b61 / EU 0x080bc481).
- Award selector var121: exactly **25 SETVAR sites in each ROM,
  identical value multiset** (1–21 once each, plus the same extras) —
  all 21 couple awards exist once each in both.
- Lesson rooms (skeleton rates, EU→US): 2.14 entry 0.97 (Hamtast);
  FLAG402 site sits in a 0.92 bank-4 window (Hamcheer / Ending 3);
  6/18 installer structurally identical (Might-T, see §4).
- No lesson or couple moved, renamed, re-gated, or missing in the sample.

## 4. Known US quirks — all present in EU (verified unless noted)

| Quirk | EU status | Evidence |
|---|---|---|
| sel-9 deadlock (2.9→2.12) | **Present** | Transition subroutine at EU 0x08049654 with identical VAR96=0 (+0) / VAR96=1 (+9) entries; exactly one CALL to the VAR96=0 entry at EU 0x0803c424, byte-identical context to US 0x080606a4; one CALL to VAR96=1 at EU 0x0803f98e (cf. US 0x08063c0e, the working 2.12 sel-1 exit). Same 1-byte fix applies. |
| Might-T staging (6/18 ent 25/26) | **Present** | EU 6/18 installer at 0x080b6183 (called from entry 0x080b60bc) is structurally identical to US 0x080c4203; PLACE slots {8,19,19,21,21} in both — no ent 25/26; motion-params (RECORDS) pointer NULL in both (US 0x080c43ba, EU equivalent). Same fix applies. |
| ent-19 absent at var125≥2 (2.14) | **Present** | EU 2.14 reclist 0x08043260 has 3 records (same content tail as US 0x080674e0), referenced twice (0x0804319c, 0x080431be — the two RECORDS ops, cf. US 0x0806741c/0x0806743e); 2.14 entry scripts structurally identical. Same fix applies. |
| Shop-boy block (2.13→2.14) | **Presumed present (inferred)** | 2.13 entry skeleton 0.93, 2.14 entry 0.97; collision family 99.8% raw-identical (data-diff). The specific rect was not individually located. |
| FLAG390 / FLAG2 no-writer | **Same in both** | Single debug-menu SET site each; reachability unknown in both. |
| 7/2 entry cutscene loop | **Same mechanism (inferred)** | Bank-7 router identical (n=7, [1,2,3,1,1,1,7]); entry skeletons 7/1 0.92, 7/2 0.84, 7/3 0.96. The loop was partly an AP-client artefact (var15 holder outliving dispatch); whether the in-game cutscene loops identically needs live play. |

## 5. Routing verdict per area

| Area | Routing change? | Notes |
|---|---|---|
| Menu / Tutorial | No | Same origin, same Hamha-lesson gate. |
| Clubhouse (1/x) | No | Entry-0 router n=6 identical; var15 1–6. |
| Sunny Peak (2/x) | No | Router n=21 identical; all 4 quirks present identically. |
| Fun Land (3/x) | No | Router n=22 identical; FLAG386 gate 1/1. |
| Sandy Bay (4/x) | No (normal play) | Router n=19 identical; only the debug-only menu differs (§2). |
| Boo Manor (5/x) | No | Router n=37 identical, incl. its three non-RELOAD targets. |
| Wild Woods (6/x) | No | Router n=19 identical; Might-T bug present identically. |
| Spat Tower (7/x) | No | Router n=7 identical; FLAG400 3/3; 7/2 entry same mechanism. |
| Hula Island (4/4→4/8) | No | Boat exit is var15=8 through the identical bank-4 router. |
| Boutique (9/x) | No | Router n=4 identical. |
| Goals | No | reunite_couples counts the same 12 couple checks; defeat_spat rests on the same VAR209=3 / FLAG400 marker. |

**Still to re-verify on a switch (addresses, not logic):** re-base the AP
client's RAM map (flags EU 0x03002180, byte vars EU 0x02004520, learned
count EU 0x03003E30, word-acquisition EU 0x030037F0, script cursor EU
0x03002C60); re-implement the 4 ROM patches at EU addresses (sel-9
CALL, Might-T installer + RECORDS, ent-19 reclist + PLACE); re-run the
live end-to-end check (the logic is proven same, the addresses are not).
Open in both regions, not EU-specific: the live flag-67 setter was never
located (debug-ladder sites only), and the 7/2 cutscene loop was never
confirmed live in either region.

## 6. Anything else routing-relevant

- **Languages:** word IDs and lesson order are language-independent;
  lesson requirements are flag/var gates, not text. AP logic keyed on
  word IDs works in any of the 5 languages. The 4 non-English languages
  are EU-only bulk (text + tiles) with no routing effect; the port is
  tested in all 5.
- **Bank 4/5 scene-script divergence, resolved:** the low 32-byte
  skeleton rates (bank4 0.693, bank5 0.672/0.605) are mostly a
  measurement artefact — at 8-byte chunks the same windows score
  0.95–0.96 (control tail: 0.99), i.e. the content is present but
  re-laid-out at a finer grain, with ~3–4% real byte-level divergence
  left, concentrated in 4/0–4/11 and late 5/x. It touches no verified
  routing anchor (FLAG386/402 sit in 0.91–0.94 windows).
- **Save layout:** same 5-group save structure in the decomp; the port
  retains the original SRAM format, checksums and save timing; flag
  numbering is identical, so unlock persistence is equivalent
  (inferred).
- **Cable Link / Ham-Jam:** the port implements Cable Link over TCP and
  tested it (two windows exchanged dances; one-way transfers, reload,
  cancellation, disconnect). Ham-Jam flags 328/329 are single sites in
  both. No routing difference.
- **EU-only content:** 4 extra languages' text/tiles, 4 dictionary
  covers (~11 KB each), EU-only language tiles. No new rooms, no new
  checks. US-only data is mostly layout (pointer tables where EU has
  tiles; a US text table where EU has background tiles).

## Sources

- US routing: `HamHamPelago/Archipelago/worlds/hamham_heartbreak/`
  (`Regions.py`, `Rules.py`, `Locations.py`, `data/locations.json`,
  `data/couples.json`, `data/words.json`, `Rom.py` patch definitions).
- EU: decomp clone `hamtaro-heartbreak-decomp-analysis/` (HEAD 14f0aec)
  — `config/segments.json`, `config/symbols.json`, `src/data/graphics/
  map_descriptors.c`, `map_bank{1..7,9,10}_*scripts.c`,
  `src/data/text/task_word_texts_*.json`, `docs/scripts.md`,
  `docs/save.md`; port clone `hamtaro-native-analysis/`
  (HEAD 46c5554) — `src/game/script.c` (opcode semantics),
  `docs/architecture.md`, `docs/testing.md`.
- Prior reports: `hamtaro_native_analysis_2026-11-28.md`,
  `hamtaro_native_us_conversion_2026-11-28.md`,
  `hamtaro_native_code_diff_spike_2026-11-28.md`,
  `hamtaro_native_data_diff_spike_2026-11-28.md` (skeleton rates,
  per-segment data in `data_diff_spike/diff_skeleton.json`).
