# PLACE ent 19 (Pakapaka) in 2.14 at var125≥2 — ROM-patch design

**Date:** 2026-11-12. **Status:** static-only design; NOT applied (needs user
decision — the reclist option was already chosen by the user 2026-11-12
05:16 EST; applying the combined patch still needs their go-ahead).
**Method:** hamtools `g11_lib` decoding + whole-ROM raw-byte scans on the base
ROM `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`
(MD5 42cca53c94c0bb8e5146631945bf0cd9). No emulator, no ROM writes, no repo
edits. Probes `p19_a.py`–`p19_j.py` in `~/workspace/hamtaro/`.
**Builds on:** `ent19_reclist_patch_design_2026-11-12.md` (the reclist +
SEL-4 trampoline patch; this is its §5.3 follow-up),
`liber214_report.md` (FLAG391/FLAG270 gates, entry flow, record rects),
`mightt_deep_dive_2026-11-11.md` (gated-PLACE trampoline pattern),
`sunny_28sel7_214exit_trace_2026-11-12.md` (the exit blocker).

## §0 Verdicts (up front)

1. **Ent 19 is absent at var125≥2 because the entry flow diverts around
   every ent 19 PLACE.** The 2.14 entry placement subroutine `0x08067122`
   ends in a three-gate chain — FLAG391==1, then FLAG270==1, then
   `BR var125>=2 → 0x08067229` — and the VAR429 SWITCH at `0x08067229`
   places only ent 29, ent 16, and (hidden) ent 15. All seven ent 19
   PLACE ops live on the var125<2 fall-through path (the VAR416 SWITCH at
   `0x08067159` and its fall-through routine). In the post-give state
   (FLAG391==1, FLAG270==1, var125≥2) the BR is taken and no ent 19
   PLACE ever runs.
2. **The fix is a 4-byte in-place change + a 19-byte trampoline in free
   space.** Change the `BR var125>=2` target at `0x0806714f` from
   `0x08067229` to the trampoline at `0x086CC630`. The trampoline PLACEs
   ent 19 at (16,14) [feet] with its standard anim `0x08699d31`, then
   JMPs to `0x08067229` so the VAR429 SWITCH runs exactly as in vanilla.
   The BR itself is the gate: the trampoline is reachable only when
   var125≥2, so no additional gating is needed and no double-place can
   occur at var125<2.
3. **This patch and the reclist+trampoline patch are inseparable and must
   ship together with the same gating.** The reclist without the PLACE
   leaves ent 19 un-interactable (record, no entity); the PLACE without
   the reclist leaves ent 19 un-talkable (entity, no record); either
   without the SEL-4 trampoline leaves the Pakapaka menu gated on
   var416<4. All three parts are required for the 2.14 → 2.20 exit.
4. **Coordinate-convention note (read before comparing with
   `liber214_report.md`).** That report gives ent 19 at **(14,11)** and
   ent 16 at **(14,14)** — those are *origin* tiles (PLACE px / 8). This
   design (and the live entity dumps, and the Might-T design) use *feet*
   tiles: ent 19 at **(16,14)**, ent 16 at **(16,17)**. Same physical
   position; the feet tile is the origin tile shifted by the (20,28) px
   sprite offset. The patch copies the vanilla PLACE bytes verbatim, so
   ent 19 lands at exactly the vanilla var125<2 position under either
   convention.

## §1 Why ent 19 is absent at var125≥2

### §1.1 The 2.14 entry flow (confirmed against `liber214_report.md` §1)

Entry `0x08065c60` → setup A `0x08066dfa` (VAR416=0; VAR429=var125−2 for
var125≥2) → setup B `0x08066ea5` → placement block `0x08066faa` →
`0x08067068` → **CALL `0x08067122`** (the placement subroutine). The
caller census confirms `0x08067122` is called from exactly one place
(`0x08067069`, the CALL at `0x08067068`), and `0x08067068` is reached from
the var40-gated entry variants (`0x08067000`/`0x0806702b`/`0x0806704c`,
which JMP/CALL to it regardless of var40) — so the placement subroutine
runs on every 2.14 entry.

### §1.2 The placement subroutine `0x08067122` — full decode

Decoded with `linear` (p19_d, p19_e, p19_f, p19_g, p19_h):

| Address | Op | Bytes | Meaning |
|---|---|---|---|
| `0x08067122` | PLACE ent 31 | `0f 1f 01 72 38 00 a8 00 00 00 …` | ent 31 at origin (7,0), z=168 (rope) |
| `0x08067130` | PLACE ent 30 | `0f 1e 01 72 38 00 e0 00 00 00 …` | ent 30 at origin (7,0), z=224 (rope) |
| `0x0806713e` | BRFLAG flag391==1 → `0x08067147` | `33 01 87 01 47 71 06 08` | FLAG391 gate (see §1.3) |
| `0x08067146` | RET (`0x1f`) | `1f` | FLAG391==0 → return, no ents 16/19 |
| `0x08067147` | BRFLAG flag270==0 → `0x08067159` | `33 00 0e 01 59 71 06 08` | FLAG270 gate (see §1.3) |
| `0x0806714f` | **BR var125>=2 → `0x08067229`** | `31 00 7d 00 02 00 29 72 06 08` | **the var125 gate — the patch hook** |
| `0x08067159` | SEL=VAR416 | `29 a0 01` | var125<2 path (or flag270==0) |
| `0x0806715c` | SWITCH n=5 | `1d 05` + 5 targets | → ent 19 PLACE routines (§1.4) |
| `0x08067172` | (fall-through) PLACE ent 16 + PLACE ent 19 + RET | | var416=0 / out-of-range (§1.4) |
| `0x08067229` | SEL=VAR429 | `29 ad 01` | var125≥2 path |
| `0x0806722c` | SWITCH n=4 | `1d 04` + 4 targets | → ent 29/16/15 routines (§1.5) |
| `0x0806723e` | (fall-through) PLACE ent 16 + hide ent 15 + op `0x3e` + RET | | var429=0 / out-of-range (§1.5) |

RET in this script region is op **`0x1f`** (1 byte) — confirmed at every
routine end (`0x08067146`, `0x0806718e`, `0x080671ab`, `0x080671cf`,
`0x080671fb`, `0x0806720a`, `0x08067219`, `0x08067228`, `0x0806725f`,
`0x0806728f`, `0x080672bf`, `0x080672ef`, `0x0806730c`). The Might-T
design's RET=op `0x01` does not apply here; the trampoline needs no RET
(it ends with JMP — see §2.3).

### §1.3 The two flag gates

- **FLAG391** (byte 48 of `0x03002170`, mask `0x80` — i.e. RAM
  `0x030021a0` bit 7). Set only by the 2.20 Lovedove sequence
  (`0x0806c24c`, gated VAR123==3 and FLAG391==0; whole-ROM census in
  `liber214_report.md` §1). It is the "post-Lovedove" flag. On a first
  visit (FLAG391==0) the placement subroutine RETs at `0x08067146` and
  ents 16/19 are never placed — that is why the first-visit Liber-T
  chain cannot start by X-ing the counter NPCs. In the current lineage
  the player went through 2.20 (Pakapaka → 2.20, var125=2), so
  FLAG391==1.
- **FLAG270** (byte 33 of `0x03002170`, mask `0x04` — i.e. RAM
  `0x03002191` bit 2). Written only at `0x0806656b`, inside the cutscene
  routine `0x08066508`, which runs on entry only when FLAG391==1 AND
  FLAG270==0 (gated at `0x080670f1`/`0x080670f9`). Once the cutscene has
  run, FLAG270==1 permanently. In the current lineage (multiple
  post-Lovedove 2.14 entries) FLAG270==1.

So the post-give entry state is **FLAG391==1, FLAG270==1, var125≥2**,
and the flow is: `0x08067122` → BRFLAG flag391 taken → `0x08067147` →
BRFLAG flag270 NOT taken (flag270==1, sense=0) → fall through to
`0x0806714f` → **BR var125>=2 taken** → `0x08067229` (VAR429 SWITCH).
The VAR416 SWITCH at `0x08067159` is never reached.

### §1.4 The var125<2 path — where all seven ent 19 PLACEs live

The VAR416 SWITCH at `0x08067159` (SEL=VAR416, n=5, SWITCH indexes
table[SEL−1]) and its fall-through:

| var416 | Target | PLACE ops | Ent 19 position (feet) |
|---|---|---|---|
| 0 / out-of-range | fall-through `0x08067172` | PLACE ent 16 (16,17) + **PLACE ent 19** + RET | **(16,14)**, anim `0x08699d31` |
| 1 | `0x080671ac` | PLACE ent 16 hide (0,0) + **PLACE ent 19** + NATIVE `0x08018771` + RET | **(16,14)**, anim `0x08699d31` |
| 2 | `0x080671d0` | PLACE ent 16 hide (0,0) + **PLACE ent 19** + NATIVE `0x08018771` + op `0x44` + RET | **(16,14)**, anim `0x08699d31` |
| 3 | `0x080671fc` | **PLACE ent 19** + RET | **(16,14)**, anim `0x08699d31` |
| 4 | `0x0806720b` | **PLACE ent 19** + RET | **(16,14)**, anim `0x08699f11` |
| 5 | `0x0806721a` | **PLACE ent 19** + RET | **(16,14)**, anim `0x08697e91` |

All seven ent 19 PLACE ops use x=112, y=88 (origin tile (14,11),
feet tile (16,14)). Five of the seven use anim `0x08699d31`; the
var416=4 and var416=5 routines use different anims (`0x08699f11`,
`0x08697e91`) — those are cutscene-stage-specific poses for the
Liber-T sequence, not the default appearance.

Two further ent 19 PLACEs exist but are **not** on any reachable path:

- `0x0806718f`: PLACE ent 19 (16,14) + PLACE ent 16 (16,18) + RET.
  The routine at `0x08067172` ends with RET at `0x0806718e`, so
  `0x0806718f` is unreachable by fall-through, and the whole-ROM u32
  census finds no CALL/JMP/BR/SWITCH reference to `0x0806718f` (nor to
  `0x08067172`, which is reached only by the SWITCH fall-through).
  Treat `0x0806718f` as dead code; the patch does not use it.

### §1.5 The var125≥2 path — the VAR429 SWITCH places no ent 19

The VAR429 SWITCH at `0x08067229` (SEL=VAR429, n=4, SWITCH indexes
table[SEL−1]) and its fall-through. All five paths decoded (p19_e,
p19_j):

| var429 | Target | PLACE ops | Ent 16 (feet) | Ent 29 (feet) |
|---|---|---|---|---|
| 0 / out-of-range | fall-through `0x0806723e` | PLACE ent 16 + hide ent 15 + op `0x3e` + RET | (19,16) | — |
| 1 | `0x08067260` | PLACE ent 29 + PLACE ent 16 + hide ent 15 + op `0x3e` + RET | (21,16) | (25,3) |
| 2 | `0x08067290` | PLACE ent 29 + PLACE ent 16 + hide ent 15 + op `0x3e` + RET | (23,16) | (25,3) |
| 3 | `0x080672c0` | PLACE ent 29 + PLACE ent 16 + hide ent 15 + op `0x3e` + RET | (25,16) | (25,3) |
| 4 | `0x080672f0` | PLACE ent 16 + PLACE ent 29 + RET | (15,13) | (25,3) |

**No ent 19 PLACE appears in any of the five var125≥2 paths.** That is
the whole mechanism: at var125≥2 the entry flow is diverted to a
placement set that simply does not include Pakapaka.

### §1.6 Live cross-check (driver, 2026-11-12 06:15 EST)

QS6 (2.14, var125=4, var416=0, FLAG472=1) entity dump: no entity at
(16,14), nothing on row 14; active entities at (31,3), (27,3), (24,3),
(9,21), (6,3), (19,16)×2 (ent 16 + Panda ent 28), (9,3)×2, player
(15,18). The ent 16 at **(19,16)** feet is exactly the var429=0
fall-through routine `0x0806723e` (PLACE ent 16, x=136, y=104 →
origin (17,13), feet (19,16)) — confirming the VAR429 SWITCH path runs
on a normal var125≥2 entry and the BR at `0x0806714f` is on the entry
path. The (9,3)×2 entities are ent 30/31 (the rope, origin (7,0) →
feet (9,3)), placed by the same subroutine just before the BR.

**Open item (does not affect the patch):** `liber214_report.md` §1
states VAR429 = VAR125−2 for VAR125≥2 (setup-A VAR125 SWITCH), which
would give var429=2 at var125=4 — but the live ent 16 position (19,16)
matches the var429=0 fall-through, not the var429=2 target (23,16).
Either var429 is 0 on the RELOAD entry path used to reach QS6 (setup A
may compute it only on the hub entry), or the live var429 value differs
for another reason. The patch is var429-agnostic (the trampoline JMPs
to the SEL op, so the SWITCH runs with whatever var429 is), but a live
read of var429 at a var125≥2 entry would settle which ent 16 position
to expect.

## §2 Patch design

### §2.1 Principle

Hook the **target** of the existing `BR var125>=2`, not the branch
itself. The BR already encodes the exact condition under which ent 19
is missing (FLAG391==1 AND FLAG270==1 AND var125≥2 — the flag gates
are upstream of it). Retargeting it to a trampoline that PLACEs ent 19
and then continues to the original target confines the change to
precisely the state where ent 19 is absent, with no new condition to
get wrong.

### §2.2 The hook — 4-byte in-place change

| Item | Value |
|---|---|
| Instruction | `BR var125>=2 → 0x08067229` at `0x0806714f` |
| Full bytes (10) | `31 00 7d 00 02 00 29 72 06 08` |
| Op | `0x31` = BR var>=value; format `<op> 00 <var u16 LE> <value u16 LE> <target u32 LE>` |
| Target field | u32 at GBA `0x08067155` (file offset **`0x67155`**), currently `0x08067229` |
| Old bytes (4) | `29 72 06 08` |
| New bytes (4) | **`30 c6 6c 08`** (= u32 LE for `0x086CC630`) |

Caller census (p19_f, p19_h): exactly **one** u32 reference to
`0x08067229` exists ROM-wide — this BR's target field at `0x08067155`.
No other code jumps to the VAR429 SWITCH, so retargeting the BR cannot
affect any other path. (The VAR429 SWITCH is also reachable by
fall-through from nothing — `0x08067228` is the RET ending the
var416=5 routine.)

### §2.3 The trampoline — 19 bytes in free space

**At GBA `0x086CC630` (file offset `0x6cc630`), 19 bytes:**

```
0x086CC630  PLACE ent 19, dir 1, mode 0x72, x=112, y=88, z=0, anim 0x08699d31
0x086CC63E  JMP 0x08067229
```

Exact bytes (19): `0f 13 01 72 70 00 00 00 58 00 31 9d 69 08 0c 29 72 06 08`

| Bytes | Meaning |
|---|---|
| `0f 13 01 72 70 00 00 00 58 00 31 9d 69 08` (14) | PLACE ent 19 — **verbatim copy of the vanilla PLACE at `0x08067180`** (the var416=0 fall-through routine). dir=1 (up), mode `0x72` (visible), x=112, y=88, z=0, anim `0x08699d31`. |
| `0c 29 72 06 08` (5) | JMP `0x08067229` (op `0x0c` + target u32 LE) — continue to the VAR429 SWITCH, exactly as vanilla. |

**Why these choices:**

- **Anim `0x08699d31`:** used by 5 of the 7 vanilla ent 19 PLACEs,
  including the var416=0 fall-through (the state var416 is in after
  the give) and the var416=3 routine. It is the default ent 19
  appearance. The var416=4 (`0x08699f11`) and var416=5 (`0x08697e91`)
  anims are Liber-T cutscene-stage poses and are not appropriate for
  the post-give state.
- **JMP, not CALL:** the trampoline is reached via a BR, which pushes
  no return address. The VAR429 SWITCH target routines end with RET
  (`0x1f`), which returns to the CALLer of `0x08067122`
  (`0x0806706d`). A JMP preserves that return path transparently; a
  CALL would push the trampoline's own next address and the RET would
  return into the trampoline instead of the caller.
- **No RET in the trampoline:** it ends with the JMP; control never
  falls through past it (the next bytes, `0x086CC643` onwards, remain
  `0xFF`).
- **No gating inside the trampoline:** none is needed. The trampoline
  is reachable only via the BR at `0x0806714f`, which is itself the
  var125≥2 gate (reached only when FLAG391==1 and FLAG270==1). An
  unconditional PLACE inside it is therefore already gated by the
  entry flow.

### §2.4 Free-space verification (p19_i.py — all assertions pass)

- The 0xFF run containing the trampoline starts at `0x086CC538` and is
  2760 bytes long (ends `0x086CCFFC`).
- The 19-byte window `0x086CC630–0x086CC642` is entirely `0xFF`.
- No collision: the reclist patch uses `0x086CC600–0x086CC62C`; the
  Might-T design proposed `0x086CC538–0x086CC5E3` (NOT applied). The
  PLACE trampoline starts at `0x086CC630`, leaving a 3-byte `0xFF` gap
  (`0x086CC62D–0x086CC62F`) after the reclist patch's trampoline.
- The BR target bytes at file offset `0x67155` are `29 72 06 08`
  (target `0x08067229`) as expected; the PLACE template bytes at
  `0x08067180` are `0f 13 01 72 70 00 00 00 58 00 31 9d 69 08` as
  expected; the VAR429 SWITCH entry at `0x08067229` is `29 ad 01`
  (SEL=VAR429) as expected.

### §2.5 Why this hook, not an ungated PLACE in the installer

An ungated PLACE row in the entry installer (e.g. at `0x08067068`,
before the CALL to `0x08067122`) would run on **every** 2.14 entry,
including var125<2 and FLAG391==0 first visits:

- At var125<2 the vanilla VAR416 SWITCH would place ent 19 a second
  time (double-place). A double-place is idempotent — PLACE writes the
  same entity slot with the same values — so it would not corrupt
  anything, but it is redundant and it would mask the vanilla gating.
- At FLAG391==0 (first visit, before Lovedove) it would place ent 19
  before the Liber-T chain is supposed to start, letting the player
  X the counter NPC early. That changes first-visit behaviour, which
  the patch must not do.
- The BR-target hook avoids both: it fires only on the exact path
  where ent 19 is missing (FLAG391==1, FLAG270==1, var125≥2), and it
  leaves the flag270==0 bypass untouched (there the flow jumps
  directly to the VAR416 SWITCH and ent 19 is placed by vanilla code).

### §2.6 What the patch does NOT change

- The BR opcode, var, and value at `0x0806714f` are untouched — only
  its 4-byte target changes. At var125<2 the BR is still not taken and
  the flow still falls through to the VAR416 SWITCH.
- The VAR429 SWITCH, its five target routines, and ent 16/29/15
  placement are byte-identical. The trampoline's JMP lands on the SEL
  op, so the SWITCH runs with the live var429 value, exactly as vanilla.
- The dispatcher (`0x080673a2`), the reclist tables, the SEL-4/SEL-5
  handlers, the attr blobs, and sub-lists A/B are untouched by this
  patch (the reclist patch changes the RECORDS recl_src values; this
  patch does not touch them).

## §3 Risks and side effects

### §3.1 Double-place — cannot occur

The trampoline is reachable only via the BR at `0x0806714f`, which is
taken only when var125≥2. The vanilla ent 19 PLACEs run only when the
BR is NOT taken (var125<2 fall-through to the VAR416 SWITCH) or when
the BR is bypassed entirely (flag270==0 → direct jump to the VAR416
SWITCH). The two sets of paths are mutually exclusive by construction:
the BR is either taken (trampoline) or not taken/bypassed (vanilla
PLACEs). There is no entry state in which both run. (And even if a
double-place occurred, PLACE writes by entity index into the entity
array, so placing ent 19 twice with identical bytes would be
idempotent — same slot, same values.)

### §3.2 Order of operations on entry — RECORDS vs PLACE

The PLACE (trampoline) runs **before** the RECORDS install, matching
the vanilla var125<2 order:

1. Entry → placement block → `0x08067068` → CALL `0x08067122` →
   BR var125≥2 → trampoline (PLACE ent 19) → VAR429 SWITCH → RET to
   `0x0806706d`.
2. `0x08067068` continues → BRFLAG flag234 → `0x0806708a` (or CALL
   `0x0806730d`) → `0x080670ba` → CALL dispatcher `0x080670cf` →
   RECORDS (reclist install, patched to the relocated reclist).

The order matters only in that both must have happened before the
room's main loop starts, and both do. The NPC scan skips records whose
entity is inactive (entity+`0x60` == 0, per `liber214_report.md` §1),
so the PLACE (which activates the entity) and the RECORDS (which
installs its interaction records) are both required — and the PLACE
running first is the natural order, identical to vanilla.

### §3.3 What else the changed code affects

- **Only the var125≥2 placement path in 2.14.** The changed BR is in
  the 2.14 entry placement subroutine; its target is referenced nowhere
  else. No other room, dispatcher, handler, or reclist is touched.
- **The VAR429 SWITCH still runs.** The trampoline JMPs to its SEL op,
  so ent 16/29/15 placement at var125≥2 is unchanged (the live
  (19,16) ent 16 position is preserved).
- **No var/flag is written.** The trampoline writes only ent 19's
  entity-array slot (position, direction, mode, anim pointer). It does
  not touch var125, var416, var429, or any flag.
- **No slot conflict.** Ent 19's entity slot is distinct from ent 16,
  ent 29, and ent 15's slots. The VAR429 routines do not PLACE ent 19,
  so they cannot overwrite the trampoline's placement.
- **FLAG391==0 first visits are unaffected.** The placement subroutine
  RETs at `0x08067146` before reaching the BR, so the trampoline never
  runs and first-visit behaviour is byte-identical.
- **The flag270==0 transient is unaffected.** On the first entry after
  FLAG391 is set, flag270==0, so the flow jumps directly to the VAR416
  SWITCH and ent 19 is placed by vanilla code. The trampoline does not
  run. (After that entry the cutscene sets FLAG270=1 and the BR path
  takes over.)

### §3.4 Residual uncertainties

- **var429 live value (§1.6).** The live ent 16 position suggests
  var429==0 at var125=4, not var125−2=2. This does not affect the
  patch (var429-agnostic), but the live verification (§4 step 1) should
  record var429 alongside the entity dump.
- **Anim `0x08699d31` in the post-give state.** It is the anim used by
  the var416=0 fall-through — the state the game is in at var125≥2
  (entry sets var416=0). If the live test shows ent 19 with a wrong
  sprite/pose, the var416=4 anim (`0x08699f11`) is the fallback
  candidate (it is the anim for the post-SEL-6 stage), but there is no
  static reason to prefer it: the post-give var416 is 0, not 4.
- **The `0x0806718f` dead routine.** It contains a valid ent 19 PLACE
  but is unreachable (no refs, preceded by RET). It is left untouched.
  If a future trace finds a caller for it, the patch should be
  re-examined — but no caller exists in the shipped ROM.

## §4 Live verification plan

Build a test ROM with **both** patches applied (the reclist+trampoline
patch, `ent19_reclist_patch_design_2026-11-12.md` §4, AND this PLACE
patch, §2). Do NOT commit it — test ROM only, kept outside the repo
per the ROM rule. Then:

1. **Ent 19 physical presence (this patch's step).** Load QS6 (2.14,
   var125=4, FLAG472=1) on the patched ROM. Entity-array read
   (`0x03002d88`, stride `0x68`, x = u32 at +`0x18` >> 16, y = u32 at
   +`0x20` >> 16, active = byte +`0x60`): expect ent 19 present and
   active at feet (16,14) [origin (14,11), px (112,88)]. Screenshot:
   Pakapaka NPC visible on the sand west of Hamtaro at row 14. Also
   record var429 (open item, §1.6) and confirm ent 16 is still at
   (19,16) feet (VAR429 path unchanged). **If ent 19 is NOT present,
   stop — the PLACE patch did not take effect; do not proceed.**
2. **Reclist install (reclist patch's step).** Read the runtime record
   slots at `0x030021e0`. Expect slots [0..4] =
   `0x08067490, 0x080674a0, 0x08067450, 0x08067470, 0x080674b0`
   (ent 28 ×2, ent 19 ×2, terminator). If slots [2..3] are not the
   ent 19 records, the reclist patch did not take effect.
3. **SEL-4 menu.** Stand at feet **(14,13)**, face north (the clean
   sel-4 zone from `liber214_report.md` §2: rows 13–15, cols 12–21 —
   south of ent 19, outside the sel-5 overlap at rows 16–18). Press X
   (2s). Expect the SEL-4 6-item menu (pc `0x08065f06`, MENU count=6,
   items [1,2,3,4,69,0]). If the generic 4-item menu opens instead,
   the SEL-4 trampoline did not take effect (or var125<2 — confirm
   var125≥2 by fresh read first). Alternative position: feet (20,14),
   face west (also inside the sel-4 rect).
4. **Pakapaka pick → 2.20.** In the SEL-4 menu, Down ×4 (cursor_row=4,
   verify by RAM read), X (2s) → Pakapaka pick (target `0x08066355`)
   → cutscene → RELOAD 20 → 2.20 at (24,25), var125=2 (fresh read).
   This is the exit that was blocked; it proves the combined patch
   unblocks the route.
5. **No regression at var125<2.** From a var125<2 state (e.g. var125=1,
   var416=4), confirm Pakapaka still works via SEL-4 (menu + pick →
   2.20, var125=2) and ent 19 is still placed at (16,14) by the
   vanilla path (no double-place artefacts). From var125=0, var416=0,
   confirm ent 19's SEL-4 still opens the generic menu (not Pakapaka)
   — the SEL-4 trampoline preserves the gate.
6. **No Hamigos regression.** At var125≥2, confirm ent 16 is NOT
   present at the counter position (16,17) feet and no SEL-5 record is
   in the slots. This confirms the patch did not add ent 16 (the
   option-(c) hazard in the reclist design).
7. **Full route (after steps 1–6 pass).** Give (3 boards + strap) at
   var125=3 → var125=6 → exit via Pakapaka → 2.20 → 2.2 → world map →
   var15=7 → 2.7 → minecart → 2.8 → gate → var125=7 → 2.8 SEL-7 menu
   item 4 → world map → var15=14 → 2.14 → SEL-7 lesson → FLAG137=1,
   var125=8. This is the complete natural Hamtast route the combined
   patch unblocks.

## §5 How this combines with the reclist+trampoline patch

### §5.1 Combined patch list (all offsets/bytes in one place)

Free space (all in the verified 0xFF run `0x086CC538–0x086CCFFC`):

| Offset (file) | Size | Contents | Source |
|---|---|---|---|
| `0x6cc600` | 20 B | New var125≥2 reclist: ent 28 ×2, ent 19 ×2, terminator — `90 74 06 08 a0 74 06 08 50 74 06 08 70 74 06 08 b0 74 06 08` | reclist design §4.1 |
| `0x6cc614` | 25 B | SEL-4 trampoline (var125≥2 → Pakapaka menu; var416<4 → generic; else → Pakapaka) — `31 00 7d 00 02 00 01 5f 06 08 32 00 a0 01 04 00 2f 5f 06 08 0c 01 5f 06 08` | reclist design §4.2 |
| `0x6cc630` | 19 B | **PLACE trampoline (this design): PLACE ent 19 (16,14) + JMP `0x08067229` — `0f 13 01 72 70 00 00 00 58 00 31 9d 69 08 0c 29 72 06 08`** | **this design §2.3** |

Free-space map: `0x086CC538–0x086CC5E3` = Might-T design (proposed, NOT
applied, 172 B); `0x086CC5E4–0x086CC5FF` = free (28 B); `0x086CC600–
0x086CC62C` = reclist patch (45 B); `0x086CC62D–0x086CC62F` = free gap
(3 B, left as `0xFF`); `0x086CC630–0x086CC642` = PLACE trampoline (19 B);
`0x086CC643–0x086CCFFC` = free (2236 B). Total free-space used by the
combined ent-19 patch: **64 bytes** (45 + 19).

In-place changes (22 bytes total):

| File offset | Old bytes | New bytes | Meaning | Source |
|---|---|---|---|---|
| `0x6741c` | `e0 74 06 08` | `00 c6 6c 08` | RECORDS @`0x0806740e` recl_src: `0x080674e0` → `0x086CC600` | reclist design §4.1 |
| `0x6743e` | `e0 74 06 08` | `00 c6 6c 08` | RECORDS @`0x08067430` recl_src: `0x080674e0` → `0x086CC600` | reclist design §4.1 |
| `0x65ef7` | `32 00 a0 01 04 00 2f 5f 06 08` | `0c 14 c6 6c 08 0c 01 5f 06 08` | SEL-4 handler BR var416<4 (10 B) → JMP trampoline + JMP Pakapaka menu | reclist design §4.2 |
| **`0x67155`** | **`29 72 06 08`** | **`30 c6 6c 08`** | **BR var125≥2 @`0x0806714f` target: `0x08067229` → `0x086CC630`** | **this design §2.2** |

### §5.2 Gating — the same for both parts

**Yes: the gating must be the same for the reclist part, the SEL-4
trampoline, and the PLACE part.** The three parts are one fix, not
three independent fixes:

- The reclist without the PLACE is useless: the record is installed
  but the NPC scan skips it (entity inactive) — the player still
  cannot trigger SEL-4.
- The PLACE without the reclist is useless: the NPC is visible but has
  no interaction record — the player still cannot trigger SEL-4.
- Either without the SEL-4 trampoline is useless: the NPC is present
  and talkable, but the handler opens the generic menu (var416=0 after
  the give) — Pakapaka is still unreachable.

Gating them differently (e.g. reclist in `full_shuffle` but PLACE in
both modes, or vice versa) would ship a half-fix in one mode: a
visible-but-untalkable NPC, or a talkable NPC with no Pakapaka menu.
The draft gating is `full_shuffle` only for the whole combined patch
(matching the Hamtast and sel-9 precedents — the patch fixes a vanilla
dead-end). Whether it should also apply in `starters_vanilla` is a
single decision for the combined patch, not three separate decisions.

### §5.3 Proposed Rom.py patch entry (NOT applied — draft only)

Following the reclist design §7 format (`(offset, expect, new,
description)` tuples; gated to `full_shuffle`):

```python
# Ent 19 (Pakapaka) PLACE in 2.14 at var125>=2, full_shuffle only
# (ent19_place_patch_design_2026-11-12.md). The reclist patch alone is
# not sufficient: the 2.14 entry placement subroutine diverts var125>=2
# entries to the VAR429 SWITCH (0x08067229), which places only ent 29 /
# ent 16 / (hidden) ent 15 — ent 19 is never PLACEd, so its interaction
# record (installed by the reclist patch) has no entity to attach to.
# Fix: retarget the BR var125>=2 at 0x0806714f to a 19-byte trampoline
# at 0x086CC630 that PLACEs ent 19 at (16,14) with its standard anim
# (0x08699d31, verbatim from the vanilla PLACE at 0x08067180) and then
# JMPs to the VAR429 SWITCH, which runs exactly as in vanilla. The BR
# itself is the gate, so the PLACE runs only at var125>=2 (with
# FLAG391==1 and FLAG270==1 upstream); at var125<2 ent 19 is placed by
# the vanilla VAR416 SWITCH path and the trampoline never runs.
ENT19_PLACE_PATCH = [
    # PLACE trampoline (19 bytes) at 0x086CC630: PLACE ent 19 (16,14),
    # anim 0x08699d31, then JMP 0x08067229 (VAR429 SWITCH).
    (0x6cc630, bytes(19 * b"\xff"),
     bytes.fromhex("0f130172700000005800319d69080c29720608"),
     "2.14 var125>=2 PLACE trampoline: ent 19 at (16,14), then VAR429 SWITCH"),
    # BR var125>=2 @0x0806714f target: 0x08067229 -> 0x086CC630.
    (0x67155, bytes.fromhex("29720608"), bytes.fromhex("30c66c08"),
     "2.14 entry: BR var125>=2 -> PLACE trampoline (ent 19 at var125>=2)"),
]
```

(Combine with `ENT19_RECLIST_PATCH` from the reclist design §7 under
the same gating; the two lists together are the complete ent-19 fix.)

### §5.4 Drafted unit test (NOT added to the repo — draft only)

Extends the reclist design §8 test; same style
(`test_hamtast_lesson_patch_full_shuffle_only` in
`worlds/hamham_heartbreak/test/test_rom.py`):

```python
def test_ent19_place_patch_full_shuffle_only(self) -> None:
    """full_shuffle PLACEs ent 19 in 2.14 at var125>=2 via the BR-target
    trampoline; other modes do not."""
    from worlds.hamham_heartbreak.Rom import ENT19_PLACE_PATCH

    base_rom = get_base_rom_bytes()
    # The base ROM has 0xFF at the free-space offset and the original
    # BR target at the in-place offset.
    self.assertEqual(base_rom[0x6CC630:0x6CC630 + 19], bytes(19 * b"\xff"))
    self.assertEqual(base_rom[0x67155:0x67155 + 4], bytes.fromhex("29720608"))

    full = apply_modifications(
        rom_data=base_rom, seed_name="SEED", player_id=1, player_name="Player1",
        options={"walk_speed": "fast", "word_shuffle": "full_shuffle"},
    )
    # Trampoline: PLACE ent 19 (16,14) + JMP 0x08067229.
    self.assertEqual(full[0x6CC630:0x6CC630 + 19],
                     bytes.fromhex("0f130172700000005800319d69080c29720608"))
    # BR var125>=2 target retargeted to the trampoline.
    self.assertEqual(full[0x67155:0x67155 + 4], bytes.fromhex("30c66c08"))
    # The reclist patch's free space is not clobbered.
    self.assertEqual(full[0x6CC600:0x6CC600 + 20],
                     bytes.fromhex("90740608a07406085074060870740608b0740608"))

    vanilla = apply_modifications(
        rom_data=base_rom, seed_name="SEED", player_id=1, player_name="Player1",
        options={"walk_speed": "fast", "word_shuffle": "starters_vanilla"},
    )
    self.assertEqual(vanilla[0x6CC630:0x6CC630 + 19], bytes(19 * b"\xff"))
    self.assertEqual(vanilla[0x67155:0x67155 + 4], bytes.fromhex("29720608"))
```

## §6 Probe scripts

All in `~/workspace/hamtaro/`, static only, read-only ROM:

| script | what it did |
|---|---|
| p19_a.py | ent-19 PLACE scan (7 PLACEs) + all PLACEs in `0x08067000–0x080673a2` |
| p19_b.py | linear decodes from `0x08067000`/`0x08067100` (mostly mid-instruction starts — not load-bearing) |
| p19_c.py | raw dump `0x08067080–0x08067180` + linear from aligned starts |
| p19_d.py | branch/call target census into `0x08067100–0x08067300` + decodes |
| p19_e.py | decode of each ent-19 PLACE routine + VAR429 SWITCH targets |
| p19_f.py | caller census (u32 refs) for every routine entry point; raw bytes `0x0806730d–0x080673a2`; entry decodes |
| p19_g.py | RET byte (`0x1f`) confirmation at all routine ends; decodes from `0x0806708a`/`0x080670ba`/`0x080670cf` |
| p19_h.py | free-space check at `0x086CC630`; BR bytes at `0x0806714f`; BRFLAG flag391/flag270 decodes; refs to `0x0806714f`/`0x08067159`/`0x08067172`/`0x0806718f` |
| p19_i.py | **dry run — all assertions pass** (BR target, trampoline free space, PLACE template, reclist/Might-T regions still free, VAR429 SWITCH entry) |
| p19_j.py | fall-through routines `0x08067172`/`0x0806718f`; all five VAR429 SWITCH paths with feet/origin tiles |

## §7 Decision needed (for the user / parent agent)

1. **Apply the combined patch?** Both parts are designed and dry-run
   byte-verified (reclist design e19_r.py; this design p19_i.py — all
   assertions pass); nothing was written to the ROM or the repo. If
   approved, the patch entries (§5.3 + reclist design §7) + tests go
   into the world, gated to `full_shuffle`, and the suite + Generate +
   fuzz are re-run.
2. **Gating:** `full_shuffle` only (drafted for the combined patch), or
   also `starters_vanilla`? One decision for the whole combined patch
   (§5.2) — the parts must not be gated differently.
3. **Live verification:** after applying, the §4 plan (patched-ROM live
   test, starting with ent 19 physical presence at (16,14)) is still
   needed — static analysis proves the PLACE routing and the bytes, not
   the NPC's physical placement or the 2.20 arrival.
4. **AP logic:** until/unless the combined patch ships, AP logic must
   not route Hamtast through the 2.14 post-give exit (it is a dead-end
   in the shipped ROM); if it ships, the Pakapaka exit becomes the
   route and the id 167 gating (boards + strap + Sunny Peak access,
   plus the var125+=boards give rule) becomes completable.

## Addendum — independent re-verification (driver run 2026-11-12 07:00 EST)

The design above was written by the 06:15 EST driver run (probes
`p19_a.py`–`p19_j.py`). This run re-verified it independently with fresh
probes `e19place_a.py` / `e19place_b.py` (no reuse of p19 results) and
re-ran the original dry run `p19_i.py`. **All checks pass; the design
stands as written, with one correction (free-run extent) below.**
Base ROM MD5 re-confirmed: `42cca53c94c0bb8e5146631945bf0cd9`.

### Verified independently (e19place_a.py — ALL PASS)

- Full 10-byte BR var125≥2 at `0x0806714f`: `31 00 7d 00 02 00 29 72 06 08`.
- PLACE ent 19 template at `0x08067180` (14 B): `0f 13 01 72 70 00 00 00
  58 00 31 9d 69 08`.
- Trampoline free space `0x086CC630` (19×`0xFF`); reclist region
  `0x086CC600` (45×`0xFF`).
- VAR429 SWITCH entry `0x08067229` = `29 ad 01` (SEL=VAR429).
- Placement-subroutine head: PLACE ent 31 (rope) `0x08067122`,
  PLACE ent 30 (rope) `0x08067130`, BRFLAG flag391==1 `0x0806713e`
  (`33 01 87 01 47 71 06 08`), BRFLAG flag270==0 `0x08067147`
  (`33 00 0e 01 59 71 06 08`) — the three-gate chain of §1.2/§1.3
  confirmed byte-for-byte.

### Verified independently (e19place_b.py — ALL PASS)

- Exactly **one** u32 reference to `0x08067229` ROM-wide: the BR target
  field at `0x08067155`. Retargeting it cannot affect any other path.
- Zero references to the new trampoline address `0x086CC630` (nothing
  jumps there yet).
- All **7** ent-19 PLACE ops in `0x08067000–0x080673a2` found at
  `0x08067180`, `0x0806718f`, `0x080671ba`, `0x080671de`, `0x080671fc`,
  `0x0806720b`, `0x0806721a` — every one x=112, y=88, z=0, origin
  (14,11), feet (16,14); anims 5× `0x08699d31`, 1× `0x08699f11`
  (`0x0806720b`), 1× `0x08697e91` (`0x0806721a`), exactly as §1.4 states.
- PLACE op format confirmed independently from the raw bytes:
  `[0]=0x0f`, `[1]=ent`, `[2]=0x01`, `[3]=0x72` (mode), `[4:6]=x u16`,
  `[6:8]=z u16`, `[8:10]=y u16`, `[10:14]=anim u32`.
- Dead routine `0x0806718f`: preceded by RET `0x1f` at `0x0806718e`,
  zero u32 references ROM-wide — confirmed unreachable, correctly
  unused by the patch.
- Combined free region `0x086CC600–0x086CC642` (67 B: reclist 45 B +
  3 B gap + trampoline 19 B) all `0xFF` — no overlap between the two
  patch parts.

### Dry run re-run (p19_i.py — ALL PASS)

All six assertions pass on re-run (BR target, trampoline free space,
PLACE template, reclist region free, Might-T region free, VAR429
SWITCH entry).

### Correction: free-run extent (§2.4 / §5.1)

The design states the 0xFF run containing `0x086CC538` is 2760 bytes
and ends at `0x086CCFFC`. That figure came from e19_e.py, which only
scanned a 0x1000-byte window (`0x086CC000–0x086CD000`). A direct file
read shows the ROM is 8 MB and **everything from `0x6CC538` to EOF
(`0x800000`) is `0xFF`** — the run is `0x086CC538–0x087FFFFF`
(1,260,232 bytes). The correction only strengthens the conclusion:
the §5.1 map entry "`0x086CC643–0x086CCFFC` = free (2236 B)" should read
"`0x086CC643–0x087FFFFF` = free (1,260,157 B)". Patch footprint,
offsets, and bytes are unchanged.

### Probe scripts (this addendum)

| script | md5 | what it did |
|---|---|---|
| e19place_a.py | 45f35ee26ba3fa3d7b0517db18d1c83d | Independent re-verification of BR, PLACE template, free space, gate chain, free-run extent |
| e19place_b.py | 1abdf593a5815ca89ecace31f41c0542 | Independent censuses (refs to `0x08067229`/`0x086CC630`/`0x0806718f`), 7-PLACE scan, combined-region check |
| p19_i.py (re-run) | efa638f565872c03b6ae7117d5988152 | Original dry run — all assertions pass on re-run |

No ROM writes, no repo edits, no emulator use, no savestate changes
in this run.
