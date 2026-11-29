# Beach Jar pickup triggers — Sandy Bay (scene 4), static trace

Date: 2026-11-08. Method: hamtools (`events.walk`, selective make-func only;
never full auto-analysis or Gradle) + Ghidra-free ROM reads. No emulator,
ROM, repo, or savestate was touched. Base ROM MD5 `42cca53c94c0bb8e5146631945bf0cd9`
(local testing only).

## Summary

Four jar set sites, each a sole op-0x46 `=1` write. Three are menu picks off a
shared 4-item word menu `[Hamha, Hif-hif, Tack-Q, Digdig]` (word IDs
`[1,2,3,4]`); the fourth (4/5) is the odd one out — it wants **Hif-hif**,
not Digdig. Two jars are NPC/entity triggers with pinned spawn tiles; two
are walk-on attr-tile triggers whose tile coordinates are **not** in any ROM
attr blob or patch (see §5) — a live attr scan is the reliable way to locate
them, recipe in §6.

| Jar | Room | Flag | Set site | Trigger | Menu pick | Location entry |
|-----|------|------|----------|---------|-----------|----------------|
| 1 | 4/2 | 175 | 0x080874d9 | tile 040D, SEL 13 | item 4 = Digdig | Beach Jar 1 (id 386), `sandy_bay.beach_club` |
| 2 | 4/3 | 176 | 0x08089dbf | entity 21 @ (32,17), SEL 8 | item 4 = Digdig | Beach Jar 3 (id 388), `sandy_bay.umbrella_area` |
| 3 | 4/4 | 177 | 0x0808bc0f | entity 22 @ (30,0), SEL 14 | item 4 = Digdig | Beach Jar 2 (id 387), `sandy_bay.dock_area` |
| 4 | 4/5 | 178 | 0x0808cc17 | tile 0404, SEL 4 | item 2 = Hif-hif | **none** — no location entry |

Note the numbering is not in room order: locations.json Beach Jar 2 is the
4/4 jar (flag 177) and Beach Jar 3 is the 4/3 jar (flag 176). The fourth
pickup (4/5, flag 178) has no Beach Jar location entry — only three exist
(ids 386/387/388). All four jar flags read 0 in the live save
(`sandy-44-var136-2` checkpoint).

Common structure (all four): the room main loop runs op 0x41, which reads the
tile/NPC selector into VAR96 and the SEL register, then a room SWITCH
dispatches on SEL. The jar case opens a 4-item word menu (op 0x24, count=4,
ids `[1,2,3,4]`), then a second SWITCH (op 0x1d, n=4) dispatches on the menu
pick. The script VM's SWITCH handler (0x080029fc) indexes `table[SEL−1]`, so
menu item N → target[N−1]; menu position N shows word ID N (confirmed by
`words.json`: 1=Hamha, 2=Hif-Hif, 3=Tack-Q, 4=Digdig, and by the Snorklie
6-item menu `[1,2,3,4,44,0]` whose item 5 is Tuggie, word 44). Pickup text is
TEXT 0x0846c644 ("You got\n[v2][f6 ff]!"). VAR9 is set to 21/22/23/24
(jars 1–4) as the pickup identifier.

---

## Jar 1 — 4/2, FLAG175, set site 0x080874d9 (VAR9=21)

- **Room / area:** 4/2 = `sandy_bay.beach_club` (locations.json id 386,
  "Sandy Bay - Beach Jar 1", resolution_flags `[175]`, item Jar).
- **Trigger type:** walk-on attr tile. Attr value **040D**, **SEL 13**.
- **Path:** main-loop SWITCH n=13 @0x080865b9, **SEL=13** → case 0x08086c67
  → MENU @0x08086c6c (count=4, ids `[1,2,3,4]`) → SWITCH @0x08086c76
  `[0x08086c8d, 0x08086f4b, 0x08087165, 0x080874cc]` → **item 4 (Digdig)**
  → 0x080874cc (FLAG175==1 → skip to 0x08087426) → CALL 0x084ae6fa →
  **FLAG175=1, FLAG302=1, FLAG316=1**.
- **Menu pick:** item 4 = **Digdig** (word 4). SEL=4 → target[3] = 0x080874cc.
- **Gates:** FLAG175==0 (the handler itself skips if already set). No VAR131
  gate on the SEL=13 path — the VAR131 block @0x0808748b (VAR131<3/==5/==6 →
  0x08087426; ==4/==8 → 0x08086f0a) gates only the separate SEL=6/7/8 menu
  path. Digdig is a starter word (flag 74), so no word prerequisite.
  4/2 has no op-0x20 entity records: the trigger is purely the attr tile.
- **Tile coordinates:** **not recovered from the ROM** (see §5). The 4/2 base
  attr blob (op-0x07 src 0x08321c38, 48×33) contains only SEL 1 (row 2,
  cols 3–38, the exit strip), SEL 2 (col 2, rows 3–31), SEL 3 (corner
  (2,2)); the three op-0x35 patches to 0x0201e5d0 (rows 8–18) contain only
  SEL 2 and SEL 12. No 48×48 ROM blob anywhere contains a 040D tile
  (whole-ROM scan, 0 hits). Live-scan recipe in §6.
- **Live action:** stand on the 040D tile, press A, pick Digdig (item 4).
  Verify FLAG175=1.

## Jar 2 — 4/3, FLAG176, set site 0x08089dbf (VAR9=22)

- **Room / area:** 4/3 = `sandy_bay.umbrella_area` (locations.json id 388,
  "Sandy Bay - Beach Jar 3", resolution_flags `[176]`, item Jar).
- **Trigger type:** NPC/entity. **Entity 21, SEL 8.**
- **Spawn:** PLACE ent=21 at tile **(32,17)** in the 4/3 setup @0x0808a7e9,
  gated on FLAG176==0 — the setup tests FLAG176==1 @0x0808a7e1 and skips
  the PLACE if already picked up. This is the only non-hide PLACE for
  ent 21 in 4/3 (all other ent-21 PLACEs in 4/3 are absent; the ent-22
  PLACEs at (14,20)/(6,16) are other NPCs). Entity 21's reclist entry is
  op-0x20 reclist 0x0808aa60: ent 21 sel 8 beh 0.
- **Path:** main-loop SWITCH n=8 @0x08089959, **SEL=8** → case 0x08089bc0 →
  MENU @0x08089bc5 (count=4, ids `[1,2,3,4]`) → SWITCH @0x08089bcf
  `[0x08089c14, 0x08089d07, 0x08089d11, 0x08089d9b]` → **item 4 (Digdig)**
  → 0x08089d9b → CALL 0x084ae6de (NATIVE 0x08049ed1, hide object),
  VAR9=22, TEXT 0x0846c644, **FLAG176=1, FLAG302=1, FLAG316=1**.
- **Menu pick:** item 4 = **Digdig**. SEL=4 → target[3] = 0x08089d9b.
- **Gates:** FLAG176==0 (enforced by the setup: the entity is not placed if
  already picked up). The handler itself has no FLAG176 pre-check — the
  hide-object call is the re-trigger guard. Neighbour: SEL=7 is the marble
  menu (item 4 → 0x08089d43, VAR9=16, FLAG285=1, FLAG170=1); do not confuse
  it with the jar.
- **Live action:** stand adjacent to tile (32,17) in 4/3, face the entity,
  press A, pick Digdig (item 4). Verify FLAG176=1.

## Jar 3 — 4/4, FLAG177, set site 0x0808bc0f (VAR9=23)

- **Room / area:** 4/4 = `sandy_bay.dock_area` (locations.json id 387,
  "Sandy Bay - Beach Jar 2", resolution_flags `[177]`, item Jar).
- **Trigger type:** NPC/entity. **Entity 22, SEL 14.**
- **Spawn:** PLACE ent=22 at tile **(30,0)** in the 4/4 setup @0x0808ad0b,
  gated on FLAG177==0 — the setup tests FLAG177==1 @0x0808ad03 and skips
  the PLACE if already picked up. This is the only ent-22 PLACE in 4/4.
  (Ent 21 is placed at (11,0) @0x0808acf5 only if FLAG675==1 — a different,
  Sesam-E-related NPC, not the jar.) Entity 22's reclist entry is op-0x20
  reclist 0x080e289c: ent 22 sel 14 beh 0.
- **Path:** main-loop SWITCH n=14 @0x0808aadc, **SEL=14** → case 0x0808bbe4
  → MENU @0x0808bbe9 (count=4, ids `[1,2,3,4]`) → SWITCH @0x0808bbf3
  `[0x0808af3b, 0x0808af45, 0x0808af59, 0x0808bc0a]` → **item 4 (Digdig)**
  → 0x0808bc0a → CALL 0x084ae6de (hide object) →
  **FLAG177=1, FLAG300=1, FLAG302=1, FLAG316=1**.
- **Menu pick:** item 4 = **Digdig**. SEL=4 → target[3] = 0x0808bc0a.
- **Gates:** FLAG177==0 (enforced by the setup: the entity is not placed if
  already picked up). No other gates. Note: there is no 040E tile in the
  4/4 attr map — the jar is entity-triggered, not tile-triggered. (The
  040A rectangle, rows 17–20 cols 12–21, is SEL 10, handler 0x0808b5df, a
  different event gated on VAR133/VAR132/VAR135/FLAG673 — which is why the
  live A-press on 040A did nothing visible.)
- **Live action:** stand adjacent to tile (30,0) in 4/4, face the entity,
  press A, pick Digdig (item 4). Verify FLAG177=1. The main agent is
  already in 4/4, so this is the first jar to capture.

## Jar 4 — 4/5, FLAG178, set site 0x0808cc17 (VAR9=24)

- **Room / area:** 4/5 — **no Beach Jar location entry**. Only three Beach
  Jar locations exist (ids 386/387/388); flag 178 / room 4/5 is the
  unlisted fourth pickup.
- **Trigger type:** walk-on attr tile. Attr value **0404**, **SEL 4**.
- **Path:** main-loop SWITCH n=6 @0x0808c833, **SEL=4** → case 0x0808cb21
  → MENU @0x0808cb26 (count=4, ids `[1,2,3,4]`) → SWITCH @0x0808cb30
  `[0x0808cb93, 0x0808cc01, 0x0808ce1a, 0x0808ce2e]` → **item 2 (Hif-hif)**
  → 0x0808cc01 → CALL 0x084ad341 (FLAG16-gated wait loop), CALL 0x084ad6a0
  (hide object), FLAG405 test (==1 → skip to 0x0808d5c5), FLAG405=1,
  **FLAG178=1**, PLACE ent 8 (0,0) (hide).
- **Menu pick:** item 2 = **Hif-hif** (word 2). SEL=2 → target[1] =
  0x0808cc01. This is the surprising result and it is confirmed two ways:
  (a) `words.json` gives word 2 = Hif-Hif (and 1=Hamha, 3=Tack-Q,
  4=Digdig); (b) the SWITCH off-by-one (`table[SEL−1]`, handler
  0x080029fc) is independently confirmed by the Snorklie 6-item menu
  `[1,2,3,4,44,0]` whose item 5 is Tuggie (word 44). Do **not** pick
  Digdig here — item 4 goes to 0x0808ce2e, not the jar.
- **Gates:** FLAG178==0 (implicit; the handler sets it). FLAG405 is set by
  this handler itself (sole writer 0x0808cc13 =1; readers 0x0808cc0b,
  0x0808dca5, 0x0808dd02, 0x0808dd14) — it is a consequence/guard, not a
  prerequisite the player must satisfy beforehand. Hif-hif is a starter
  word (flag 72), so no word prerequisite. 4/5 has no op-0x20 entity
  records: the trigger is purely the attr tile.
- **Tile coordinates:** **not recovered from the ROM** (see §5). The 4/5
  base attr blob (op-0x07 src 0x0832aa40) contains only SEL 1 (11 cells);
  the three further op-0x07 sources (0x0832ab5c, 0x0832ad00, 0x0832ac2c)
  contain only SEL 1 (6 cells each); there is no RAM-destination op-0x35
  patch in 4/5 at all; no 48×48 ROM blob anywhere contains a 0404 tile
  (whole-ROM scan, 0 hits). Live-scan recipe in §6.
- **Live action:** stand on the 0404 tile, press A, pick Hif-hif (item 2).
  Verify FLAG178=1.

---

## Jar Trade (id 389) and the shared flags

- **Jar Trade** (locations.json id 389, room `sandy_bay.jar_trade`,
  category gift, requirements `["Jar"]`): turning in jars grants AddRock ×3
  per jar and **clears flags 175–178** (clear sites 0x0808e8c0, 0x0808e8eb,
  0x0808e916, 0x0808e941). It sets no unique flag. FLAG296 is the
  treasure-hunter marker (set in 4/6), **not** the trade — never use it as
  a location flag.
- **FLAG300** (set by jar 3 only): sole writer 0x0808bc13 (=1), no readers.
- **FLAG302** (set by jars 1, 2, 3): writers 0x080874dd, 0x08089dc3,
  0x0808bc17 (=1), 0x0808ec01 (=0, trade clear); reader 0x0808ebbf.
- **FLAG316** (set by jars 1, 2, 3): writers 0x080874e1, 0x08089dc7,
  0x0808bc1b (=1), 0x0808b91f (=0); reader 0x0808b912.
- **FLAG405** (set by jar 4 only): sole writer 0x0808cc13 (=1); readers
  0x0808cc0b, 0x0808dca5, 0x0808dd02, 0x0808dd14.
- Jar flags 175/176/177/178 readers are the pickup-skip checks and the
  trade sites (plus 0x0808e9d9/0x0808e9e1/0x0808e9e9/0x0808e9f1).
  Because the trade clears the jar flags, a jar can be picked up again
  after trading — the AP client must treat the flag as the check, not the
  jar item count.

## Attr-map method (how the coordinates were and were not found)

- Attr base is RAM **0x0201E2D0**, 48×48 u16, stride 48. A SEL tile is
  `0x0400 | SEL`.
- Op **0x07** (9 bytes: `[0x07][u32 src ROM][u32 dst RAM]`) loads the base
  attr map. Op **0x35** BLOBWRITE (15 bytes: `[0x35][u32 src][u32 dst][...]`)
  patches it. (An earlier `g10_common.py` parse of op 0x35 as
  len/src/dst was wrong; the correct layout is src @+1, dst @+5.)
- **Validation — 4/4:** base blob **0x08326ed8** decompresses to 4609 bytes
  with SEL inventory {1:84, 3:36, 10:16}, exactly matching the live 4/4
  attr scan (`/tmp/sandy44_scan.txt`: 0401×84, 0403×36, 040A×16). The five
  0407 tiles (row 26, cols 15–19) are **not** in the base blob; they are
  added by patch blob 0x08327144 → dst 0x0201ecae (row 26, col 15), five
  u16s all 0x0407 — confirming the patch mechanism and the
  dst-offset + patch-index coordinate arithmetic (stride 48).
- **4/2:** base blob 0x08321c38 (op-0x07 @0x08089796, called from the 4/2
  setup @0x08086762) decompresses to 3168 bytes = 48×33: SEL 1 = row 2
  strip cols 3–38, SEL 2 = col 2 strip rows 3–31, SEL 3 = corner (2,2).
  The three op-0x35 patches to 0x0201e5d0 (rows 8–18; srcs 0x08321df4,
  0x08321e90, 0x08321f30) contain only SEL 2 and SEL 12. No 040D anywhere.
- **4/5:** base blob 0x0832aa40 (op-0x07 @0x0808dce7, called from the 4/5
  setup @0x0808c9e1) decompresses to 2208 bytes with SEL {1:11} only; the
  three further op-0x07 sources (0x0832ab5c, 0x0832ad00, 0x0832ac2c) each
  decompress to 1536 bytes with SEL {1:6} only. No 0404 anywhere, and no
  RAM-destination op-0x35 patch exists in 4/5.
- **Whole-ROM check:** a scan of every LZ77 blob with decompressed length
  4608/4609 in the 8 MB ROM found **0** containing a 040D or 0404 tile.
  Earlier wider scans were confounded because in *tile* maps the 0x0400
  bit is the horizontal-flip flag, not a selector — only attr maps
  (dominated by 0x0000/0xF000 with a few 0x04xx tiles) count, and none of
  those contains the jar tiles.
- **Conclusion:** the 040D (4/2) and 0404 (4/5) tiles are set at runtime by
  a mechanism not pinned by this trace (leading candidate: the room-setup
  NATIVE 0x08049835, called in every room entry; disassembling it was out
  of scope). They are **not** in the ROM base blobs or the op-0x35
  patches. The live attr scan (§6) is the reliable way to locate them.

## Live-capture recipe (for the main agent)

Starting state: in 4/4, all four jar flags read 0. 4/1 exits are gated
(FLAG13=0 blocks 4/1→4/2, FLAG11=0 blocks 4/1→4/7), so reach 4/2 and 4/5
via 4/3/4/4, not via 4/1.

1. **Jar 3 (4/4, FLAG177) — first.** Entity 22 is at tile **(30,0)**.
   Stand adjacent, face it, press A, pick **Digdig** (menu item 4).
   Verify FLAG177=1 (byte 0x03002186, mask 0x02: flag 177 → byte
   0x03002170+(177>>3)=0x03002186, mask 1<<(177&7)=0x02).
   The entity disappears (hide-object call) once picked up.
2. **Jar 2 (4/3, FLAG176).** Entity 21 is at tile **(32,17)**. From 4/4 take
   the 0401 exit strip (cols 38–41, rows 0–20) to 4/3. Stand adjacent to
   (32,17), face the entity, press A, pick **Digdig** (item 4). Verify
   FLAG176=1.
3. **Jar 1 (4/2, FLAG175).** Enter 4/2, dump the live attr map (RAM
   0x0201E2D0, 48×48 u16 — same method as `/tmp/sandy44_scan.txt`), find
   the **040D** tile, stand on it, press A, pick **Digdig** (item 4).
   Verify FLAG175=1.
4. **Jar 4 (4/5, FLAG178).** Enter 4/5, dump the live attr map the same
   way, find the **0404** tile, stand on it, press A, pick **Hif-hif**
   (menu item 2 — not Digdig). Verify FLAG178=1.

General notes: the A-press opens the 4-item word menu
`[Hamha, Hif-hif, Tack-Q, Digdig]`; the word-menu cursor is RAM
0x03004431 (write 1 then X selects item 2 — but prefer plain navigation;
never select item 1 Hamha in a case-8-style menu — the jar menus are the
standard 4-item menu, not case 8). Do **not** do the Jar Trade before all
four captures are verified, or the flags clear and the pickups repeat.
After each capture, save a named checkpoint (md5-verified) before moving on.

## Probes

`bj_a.py`–`bj_u.py` in `~/workspace/hamtaro/` (this session; bj_i–bj_u are
the attr/entity/area work). Key intermediate files: the 4/4 live attr scan
`/tmp/sandy44_scan.txt`; `locations.json` Beach Jar entries ids 386/387/388
and Jar Trade 389; `words.json` ids 1–4.
