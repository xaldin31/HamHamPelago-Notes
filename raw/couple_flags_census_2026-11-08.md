# Couple resolution-flag census — 2026-11-08

Static census for the HamHamPelago Archipelago world (Hamtaro: Ham-Ham Heartbreak, GBA).
Question: for each of the 9 AP couples that lack a clean persistent resolution flag,
does the ROM contain a persistent per-couple flag set exactly when that couple is
reunited and never cleared, so the client could detect the reunion from RAM at any
time instead of transiently via the award selector (VAR79) + loves increment?

## Method

- Tool: `hamtools.events.walk()` over the base ROM (scene-entry roots), plus
  `command_roots()` for provenance. Scripts: `~/workspace/hamtaro/census_step1.py`
  through `census_step8.py` (kept in the workspace; raw outputs in
  `/tmp/census3.txt`, `/tmp/census4.txt`, `/tmp/census6.txt`, `/tmp/census7.txt`,
  `/tmp/census8.txt` — ephemeral, regenerate from the scripts if needed).
- Opcode facts (from `hamtaro-hamham-modding/kb/event_scripts.md`):
  - op `0x46` (4 bytes): `u16 flag, u8 value` — set flag if value nonzero, clear if zero.
  - op `0x2d` (4 bytes): SETVAR `u16 var, u8 value`. The award selector is VAR79
    (var index 121, RAM `0x02003A09`); `SETVAR 121=<sel>` immediately precedes the
    shared award call (`CALL 0x080d0fb0`, which runs `Event_UpdateRescueAward`
    `0x08034490`, the sole `loves` writer).
  - op `0x33` (8 bytes): `u8 wanted, u16 flag, ptr` — branch if flag equals wanted.
    (An early disassembler draft mis-decoded this as flag-at-+1; corrected here.
    Raw-byte checks: `33 00 84 01 …` = IF FLAG388==0.)
  - op `0x30`–`0x32` (10 bytes): `u8 bank, u8 idx, u16 value` at +4, target at +6.
    (Early draft read the value at +3 and printed e.g. "VAR144==1280"; the true
    value is the u16 at +4, e.g. VAR144==5. Verified against raw bytes.)
- Per couple, in order:
  1. Located the single `SETVAR VAR79=<sel>` site (exactly one per selector 1–21,
     confirming the 2026-10-31 finding).
  2. Linear-dumped the award fragment (walked back to its start, then forward to
     the terminator, following JUMP targets once) and censused every op-0x46 write.
  3. Linear-dumped the direct caller fragment (the reunion cutscene that CALLs the
     award fragment) the same way.
  4. Censused op-0x46 writes in every same-root CALL target of (2)+(3), one level
     deep (shared routines such as `0x084bxxxx` and the award routine `0x080d0fb0`
     excluded — they are called from dozens of roots).
  5. Swept each couple's root for every flag with exactly one `=1` writer in the
     whole ROM and zero `=0` writers, then judged each candidate by its fragment
     content, its callers, and its dispatcher branch (fragment-level reverse BFS
     to the root dispatcher SWITCH).
  6. For every candidate flag, ran a whole-ROM writer census (`=1` / `=0` counts
     and addresses) and a reader census (op-0x33 sites).
  7. Also censused `SETVAR 118` (word-lesson) writers, because a word taught only
     inside one couple's reunion chain makes that word's learn flag
     (flag = word_id + `0x46`, set natively by the teach routine `0x080d01c4` /
     `Ham_ApplyPendingLearnedWord 0x0803369c`, hence zero op-0x46 writers) a
     usable persistent proxy — reported as a proxy, NOT as a dedicated couple flag.
- Bar for CLEAN FLAG FOUND: exactly one `=1` writer in the ROM, zero `=0` writers,
  the writer inside the couple's reunion chain (award fragment, caller fragment,
  or a sub-fragment called only from those), and the flag read as progression state
  (or at least not read as something else). A flag that is also the couple's
  word-check learn flag is reported separately as a proxy.
- NOT used, per instruction: flags 263/264/265 (global learn-state) and 296.
  No flag was guessed from a couple's name or story; every flag below comes from
  the census.

## Method validation (controls — the 3 couples that already have flags)

The identical pipeline recovers the three known flags, which validates the method:
- AP 1 Oxnard (sel 1): `SETVAR 121=1` at `0x0805926f`, root 2.2; **FLAG235=1 at
  `0x080592fd`** in the award fragment (byte `0x0300218D` mask `0x08`).
- AP 2 Arnie (sel 2): `SETVAR 121=2` at `0x08061fec`, root 2.10; **FLAG240=1 at
  `0x0806219c`** (byte `0x0300218E` mask `0x01`).
- AP 5 Pashmina (sel 5): `SETVAR 121=5` at `0x0809522b`, root 4.12; **FLAG312=1 at
  `0x080951c0`**, in the same linear fragment just before the selector set
  (byte `0x03002197` mask `0x01`), alongside FLAG386=1 (Fun Land unlock).

## Shared flags found in every award chain (rejected for all 9 couples)

These appear in the award fragment / caller fragment / sub-fragments of every
couple and fail the couple-specificity bar by whole-ROM census:
- **FLAG233** — 78 `=1` writers, 72 `=0` writers, 95 reads, all scenes. Generic
  "cutscene/event done" flag, set and cleared constantly.
- **FLAG234** — 95 `=1` writers, 123 `=0` writers, 303 reads. Generic.
- **FLAG258** — 23 `=1` writers, 42 `=0` writers. The award prelude flag: set
  immediately before every award call (`SETVAR 121`), cleared right after.
- **FLAG3** — cleared (`=0`) in the shared award-reset block
  (`FLAG234=0, FLAG233=0, FLAG258=0, FLAG3=0`) called before most awards.
- **FLAG16** — 9 `=1` writers, 1 `=0` writer, 540 reads. Generic scene flag.
- **FLAG261** — 1 `=1` writer (`0x0806b29d`, root 2.20) but cleared 9 bytes later
  (`=0` at `0x0806b2a6`): a transient pulse, not persistent.
- The shared award routine `0x080d0fb0` and prelude `0x084aabe4` contain no
  op-0x46 writes at all (verified in the step-4 CALL-target census).

---

## AP 3 — Hamlift Duo (selector 3) — NO dedicated flag; usable word-flag proxy

- Reunion/award fragment: `SETVAR VAR79=3` at **`0x0806ceb9`**, root **2.20**
  (Sunny Peak). Award fragment start `0x0806cea9`; caller (reunion cutscene)
  fragment start `0x0806c068` (CALLs the award fragment at `0x0806c0f4`).
- Flag writes in award fragment + caller fragment + all same-root CALL targets
  (one level): only the shared flags FLAG258=1 (prelude) and FLAG233=1 (three
  sites in 2.20: `0x0806cb5e`, `0x0806cbab` in the Lovedove-lesson sub-fragment,
  `0x0806cbfa`), FLAG261=0 (clear), and the shared reset block. No
  couple-specific `=1` write anywhere in the chain.
- Clean single-writer flags in root 2.20 (whole-ROM sweep):

| Flag | Byte/mask | Set at | =1 / =0 writers (ROM) | Couple-specific? | Verdict |
|---|---|---|---|---|---|
| 391 | `0x030021A0` / `0x80` | `0x0806c24c` | 1 / 0 | No | **Rejected.** Set from dispatcher branch 8 (scene-SEL 9) via fragment `0x0806b730` and from a one-shot guard fragment `0x0806c226`; read 8×, six of them in root **2.14** (a different room) and two in 2.20 (`0x0806b730`, the guard at `0x0806c22b`). A cross-room progression flag, not the reunion; the award chain never touches it. |
| 437 | `0x030021A6` / `0x20` | `0x0806c187` | 1 / 0 | No | **Rejected.** Called from 6 different fragments; zero reads anywhere in the ROM (write-only — likely a leftover/debug flag). Not a reunion marker. |

- Overall verdict: **NO PERSISTENT FLAG** (no dedicated couple flag).
- Closest marker — **FLAG147 (Lovedove learned), byte `0x03002182` mask `0x08`,
  usable proxy**: the Lovedove lesson (`SETVAR 118=77`) has exactly one writer in
  the whole ROM, in sub-fragment `0x0806cb9a`, which is called ONLY from the
  reunion caller fragment (`0x0806c0ef`), immediately before the award CALL.
  The sub-fragment is guarded by `IF FLAG147==1 → skip`, and the flag itself is
  set natively by the teach routine (`CALL 0x080d01c4`), hence zero op-0x46
  writers for FLAG147. So FLAG147==1 ⟺ the Hamlift Duo reunion cutscene ran.
  Caveats: (a) it is the Lovedove *word* flag, not a dedicated couple flag — the
  word check and the couple check would share one flag; (b) it is set just
  before the award call, not after, so in principle a crash between the lesson
  and the award would leave the flag set with no award (same cutscene, seconds
  apart — negligible in practice). Secondary marker: VAR123=5, set in the caller
  fragment at `0x0806c13a` after the award — but VAR123 is a multi-value stage
  var (writers =1, =2, =4, =5, =6 in 2.20, =3 in 10.13), not a flag.

## AP 4 — Seamore and Barrette (selector 4) — NO persistent flag

- Reunion/award fragment: `SETVAR VAR79=4` at **`0x0808d526`**, root **4.5**
  (Sandy Bay). Award fragment start `0x0808d516`; caller fragment start
  `0x0808d46a` (CALLs the award fragment at `0x0808d4a1`).
- Flag writes in award fragment + caller fragment + all same-root CALL targets:
  only FLAG258=1 (prelude), FLAG233=1 (post-award tail, sub-fragment
  `0x0808d5c6`), and the shared reset block. No couple-specific `=1` write.
- Clean single-writer flags in root 4.5 (whole-ROM sweep) — all four are
  Sandy Bay 4/5 **jar/tile** flags, reached from the 4.5 dispatcher SWITCH
  (`0x0808c833`, all 6 branches), none of them on the award path (the award
  caller fragment's reverse closure shares no fragment with any of them):

| Flag | Byte/mask | Set at | =1 / =0 writers (ROM) | Couple-specific? | Verdict |
|---|---|---|---|---|---|
| 404 | `0x030021A2` / `0x10` | `0x0808cbb4` | 1 / 0 | No | **Rejected.** Fragment `0x0808cba7`: one-shot guard `IF FLAG404==1 → skip`, then FLAG404=1, FLAG166=1, FLAG475=1, `SETVAR 9=12`, pickup text `0x846c644`, `CALL 0x0808dce7` (blob-select). A 4/5 overworld-pickup flag. |
| 405 | `0x030021A2` / `0x20` | `0x0808cc13` | 1 / 0 | No | **Rejected.** Fragment `0x0808cc01`: `IF FLAG405==1 → skip`, FLAG405=1, **FLAG178=1**, `SETVAR 9=24`, pickup text `0x846c644`. This is the Beach Jar 4 pickup (FLAG178 + FLAG405), already known from the 2026-11-08 live jar work. |
| 179 | `0x03002186` / `0x08` | `0x0808cc87` | 1 / 0 | No | **Rejected.** Fragment `0x0808cc6a`, reached in the same linear flow as the FLAG405 fragment: `SETVAR 9=25`, pickup text `0x846c644`. Another 4/5 pickup flag. |
| 475 | `0x030021AB` / `0x08` | `0x0808cbbc` | 1 / 0 | No | **Rejected.** Set in the same fragment as FLAG404 (`0x0808cba7`), alongside FLAG404=1 and FLAG166=1. Same 4/5 pickup event. |

- No word is taught anywhere in the sel-4 chain (no `SETVAR 118` in award,
  caller, or sub-fragments), so there is no word-flag proxy either.
- Overall verdict: **NO PERSISTENT FLAG**. Closest marker: none — the award's
  only persistent traces are loves+1 and shared stage writes. The four clean
  flags in this root all belong to 4/5 overworld pickups, not to the reunion.

## AP 6 — Sea Captain and his Wife (selector 6) — NO persistent flag

- Reunion/award fragment: `SETVAR VAR79=6` at **`0x0808f220`**, root **4.6**
  (Sandy Bay). Award fragment start `0x0808f17a` (entered by fall-through; no
  distinct caller fragment).
- Flag writes in the award fragment (120-command linear dump, the longest of
  the nine) + same-root CALL targets: FLAG234=1, FLAG258=1/0, FLAG258=1/0 only.
  The post-award tail sets only the shared stage vars VAR96=1, VAR98=1,
  VAR100=1, VAR102=1 (the same four writes also appear after the Arnie award).
  No couple-specific `=1` write.
- Clean single-writer flags in root 4.6 (whole-ROM sweep): exactly one,
  FLAG296 — **excluded by instruction** (and independently known to be the
  4/6 treasure-hunter marker, set at `0x0808ec91` in a different 4.6 fragment,
  not in the reunion chain).
- No word is taught in the sel-6 chain (no `SETVAR 118`).
- Overall verdict: **NO PERSISTENT FLAG**. Closest marker: none that is
  couple-specific. The only post-award persistent writes are the shared stage
  vars VAR96/98/100/102 (also set by the Arnie award) and the excluded FLAG296.

## AP 7 — Robot and Inventor (selector 11) — CLEAN FLAG FOUND: FLAG388

- Reunion/award fragment: `SETVAR VAR79=11` at **`0x08081a96`**, root **3.17**
  (Fun Land Control Room). Award fragment start `0x080819f7`.
- The award chain is gated and flagged *before* the award call, in the same
  linear flow: fragment `0x080817a8` contains
  `IF VAR144==5 → 0x080817f3` (raw bytes `30 00 90 00 05 00 f3 17 08 08`;
  VAR144==5 is the couple-7 quest-complete gate — the sel-10 ACTION menu +
  VAR144==5 chain + Scrub-E from prior traces), and fragment `0x080817f3`
  sets VAR144=6, VAR147=3, VAR149=2, VAR154=3, VAR167=4, VAR169=2, then
  **FLAG388=1 at `0x0808180b`**, then flows into the award fragment
  (`SETVAR 121=11` → `CALL 0x080d0fb0`).
- FLAG388 census (whole ROM): **exactly one `=1` writer** (`0x0808180b`,
  root 3.17), **zero `=0` writers**, one read: `IF FLAG388==0 → 0x08051ac2`
  at `0x08051ab1`, root 1.1 (Clubhouse) — where FLAG388==1 leads to
  `SETVAR VAR96=5`. The flag is consumed as progression state in the Clubhouse
  (it sits in a VAR96-setting ladder in 1.1: FLAG388→VAR96=5, FLAG389→VAR96=6,
  FLAG390→VAR96=7; FLAG390 has no writers at all, consistent with the prior
  FLAG390 finding). Byte `0x030021A0`, mask `0x10`.
- Other clean single-writer flags in root 3.17, all rejected (none is in the
  award chain):

| Flag | Byte/mask | Set at | =1 / =0 writers (ROM) | Verdict |
|---|---|---|---|---|
| 331 | `0x03002199` / `0x08` | `0x08081225` | 1 / 0 | **Rejected.** One-shot dialogue flag in a quest fragment (`IF FLAG331==1 → skip`, two TEXTs, then `IF VAR144==5` check and back to the dispatcher). A pre-award quest event, not the reunion. |
| 460 | `0x030021A9` / `0x10` | `0x08081ed6` | 1 / 0 | **Rejected.** Set by a dispatcher-adjacent fragment, read by the dispatcher (`0x08080798`); ends with TERM1F. A Control Room state flag. |
| 468 | `0x030021AA` / `0x10` | `0x08080a59` | 1 / 0 | **Rejected.** Fragment fires only while `0 < VAR144 < 6` (mid-quest) and reads FLAG460; read in 1.1 (`0x08051f2c`). A quest-midpoint flag. |

- Overall verdict: **CLEAN FLAG FOUND — FLAG388** (byte `0x030021A0`, mask
  `0x10`, set at `0x0808180b`, single writer, never cleared, gated on the
  VAR144==5 quest-complete gate immediately upstream of the sel-11 award).
  This matches the earlier session note that FLAG388 is the natural source of
  the Boo Manor area-flag-68 unlock; the census now pins it to the couple-7
  award chain specifically. Recommended as AP 7's `resolution_flags` entry
  (world-code change still needs the user's approval, as with 235/240/312).

## AP 8 — Sandy and Maxwell (selector 8) — NO persistent flag

- Reunion/award fragment: `SETVAR VAR79=8` at **`0x0807cae5`**, root **3.12**
  (Fun Land). Award fragment start `0x0807cadb`; caller fragment start
  `0x0807bcef` (CALLs the award fragment at `0x0807bd12`).
- Flag writes in award fragment + caller fragment + same-root CALL targets:
  award fragment only FLAG258=1; caller fragment sets `SETVAR VAR167=6`,
  **FLAG700=1 at `0x0807be51`**, **FLAG701=1 at `0x0807be55`** after the award
  CALL returns. Both fail the whole-ROM census:

| Flag | Byte/mask | Set at | =1 / =0 writers (ROM) | Couple-specific? | Verdict |
|---|---|---|---|---|---|
| 700 | `0x030021C7` / `0x10` | `0x0807be51` | 5 / 5 | No | **Rejected.** Also set in roots 2.3, 4.8, 5.31 (and twice more in 3.12). Reused event flag. |
| 701 | `0x030021C7` / `0x20` | `0x0807be55` | 5 / 2 | No | **Rejected.** Also set in roots 2.12, 4.15, 5.31 (and once more in 3.12). Reused event flag. |
| 694 | `0x030021C6` / `0x40` | `0x0807c956` etc. | 4 / 4 | No | **Rejected.** Toggled (1,0,1,0) in the award fragment's neighbourhood; also set in roots 5.23, 6.13. Blink/state flag, not a marker. |
| 375 | `0x0300219E` / `0x80` | (3.9 only) | 3 / 3 | No | **Rejected.** Set only in root 3.9, cleared three times in 3.12 (incl. `0x0807ca5f` just before the award). A 3.9→3.12 state flag, never set by the reunion. |

- Clean single-writer flags in root 3.12 (whole-ROM sweep): exactly one:

| Flag | Byte/mask | Set at | =1 / =0 writers (ROM) | Verdict |
|---|---|---|---|---|
| 372 | `0x0300219E` / `0x10` | `0x0807bf76` | 1 / 0 | **Rejected.** Fragment `0x0807bf50` is gated `IF VAR167>=6 → skip` and `IF VAR168>=9 → skip`, with a one-shot guard `IF FLAG372==1 → skip`. VAR167 becomes 6 only *after* the award (the caller fragment sets it), so FLAG372 can only fire *before* the award — a pre-award quest-step flag (Gasp-P/Hamteam chain), not the reunion marker. |

- No word is taught in the sel-8 chain (no `SETVAR 118`).
- Overall verdict: **NO PERSISTENT FLAG**. Closest markers (both weak, neither
  meets the bar): VAR167==6, set in the caller fragment right after the award
  (but VAR167 is a multi-scene quest var — writers =3 in 3.2, =5 in 3.9,
  =1/=2/=6 in 3.12, =4 in 3.17 — so the value is order-dependent, not a
  persistent per-couple record); and FLAG372 (pre-award quest step, fires
  before the reunion, so it cannot prove the reunion happened).

## AP 9 — Blue Tail and Shy Girl (selector 7) — NO persistent flag

- Reunion/award fragment: `SETVAR VAR79=7` at **`0x08085775`**, root **4.1**
  (Sandy Bay beach). Award fragment start `0x0808574f`; caller fragment start
  `0x080855b6` (dispatcher branch 3 of SWITCH `0x0808544c`, n=4).
- Flag writes in award fragment + caller fragment + same-root CALL targets:
  award fragment only FLAG258=1; caller fragment sets `SETVAR VAR130=10`
  before the award CALL and, after it returns, **FLAG169=0 at `0x08085732`**
  (a clear, not a set) and `SETVAR VAR131=7`. No `=1` write in the chain.
- Candidates examined:

| Flag | Byte/mask | Set at | =1 / =0 writers (ROM) | Couple-specific? | Verdict |
|---|---|---|---|---|---|
| 169 | `0x03002185` / `0x02` | `0x08085906` | 1 / 1 | No | **Rejected.** The reunion itself *clears* it (`FLAG169=0` at `0x08085732`, right after the award). The `=1` writer is in fragment `0x080858fe`, reached via fragment `0x080858db` from dispatcher branches 0, 1, 2 of SWITCH `0x0808544c` — i.e. other 4.1 events, not branch 3 (the reunion). Read twice in root 4.2 (wanted=1): a 4.1→4.2 progression flag. |
| 299 | `0x03002195` / `0x08` | `0x080858eb` | 1 / 0 | No | **Rejected.** Same fragment chain as FLAG169 (`0x080858db`: `IF FLAG299==1 → skip`, FLAG299=1, then JUMP to the FLAG169 fragment), gated on VAR130==8, reached from dispatcher branches 0/1/2, not the reunion branch 3. A one-shot flag of a separate 4.1 event (palm-tree letter chain). Its only read is its own guard. |

- No word is taught in the sel-7 chain (no `SETVAR 118`).
- Overall verdict: **NO PERSISTENT FLAG** — the weakest of the nine. Closest
  marker: none persistent. VAR131==7 is set after the award in the caller
  fragment, but VAR131 is overwritten in root 4.2 (writers =1,=2,=3,=4,=5,=6,=8
  there), so it does not survive leaving the beach. FLAG169 is cleared by the
  reunion rather than set by it, and FLAG299 belongs to a different event.

## AP 10 — Strong Couple (selector 12) — NO persistent flag

- Reunion/award fragment: `SETVAR VAR79=12` at **`0x080a2ae7`**, root **5.14**
  (Boo Manor). Award fragment start `0x080a29fb` (entered by fall-through).
- Flag writes in the award fragment + same-root CALL targets: FLAG234=1,
  FLAG258=1/0 only (plus the post-award tail sub-fragment `0x080a2d20`:
  FLAG233=1, FLAG234=1, FLAG233=0). The award fragment sets the quest vars
  VAR151=5, VAR158=3, VAR156=4 at `0x080a2c23`–`0x080a2c2b` — and the tail
  sub-fragment then sets VAR151=1 at `0x080a2d6e`, so VAR151=5 is transient
  within the same fragment. No couple-specific `=1` flag write.
- Clean single-writer flags in root 5.14 (whole-ROM sweep): exactly one:

| Flag | Byte/mask | Set at | =1 / =0 writers (ROM) | Verdict |
|---|---|---|---|---|
| 356 | `0x0300219C` / `0x10` | `0x080a2687` | 1 / 0 | **Rejected.** Fragment `0x080a261f` sets `SETVAR VAR151=2` then FLAG356=1, then JUMPs back to the dispatcher. VAR151==2 is a mid-quest stage (the award needs VAR151>=3, and the award fragment itself sets VAR151=5). A pre-award quest-step flag, not the reunion marker. Read once, in root 5.19. |

- Other nearby flags, all rejected: FLAG347 (`=0` at `0x080a29e7` in the award
  fragment, `=1` only at `0x080a8329` in root 5.21, **224 reads** across Boo
  Manor roots 5.6–5.13 — a widely-read Boo Manor state flag, cleared here, not
  set by the reunion); FLAG16 (`=1` at `0x080a29eb`, 9 writers / 540 reads ROM-wide).
- No word is taught in the sel-12 chain (no `SETVAR 118`).
- Overall verdict: **NO PERSISTENT FLAG**. Closest marker: FLAG356 (pre-award
  quest step — proves the quest reached VAR151==2, not that the reunion
  happened). VAR151 is a stage var, not a persistent record (it is reset to 1
  in the award fragment's own tail).

## AP 11 — Go-P Hamster and Closet Girl (selector 15) — NO dedicated flag; usable word-flag proxy

- Reunion/award fragment: `SETVAR VAR79=15` at **`0x0809c004`**, root **5.3**
  (Boo Manor). Award fragment start `0x0809bf91`; caller fragment start
  `0x0809bf81` (CALLs the award fragment via `0x0809bf8c`).
- Flag writes in award fragment + caller fragment + same-root CALL targets:
  FLAG258=1/0, FLAG233=1 (post-award tail), and **FLAG677=1 at `0x0809c15e`**
  (with `SETVAR VAR148=3`, `SETVAR VAR159=4` just before it). FLAG677 fails:

| Flag | Byte/mask | Set at | =1 / =0 writers (ROM) | Couple-specific? | Verdict |
|---|---|---|---|---|---|
| 677 | `0x030021C4` / `0x20` | `0x0809c15e` | 3 / 3 | No | **Rejected.** Also set in roots 3.6 (`0x0807531e`) and 7.1 (`0x080c7bab`), cleared in 3.6 and 7.1. A reused event flag (adjacent to, but distinct from, the 7/1 event flags 673–676). 13 reads across 3.6, 4.6, 5.3, 5.32, 7.1. |
| 233 | `0x0300218D` / `0x02` | `0x0809c098` | 78 / 72 | No | Shared (see above). |

- Clean single-writer flags in root 5.3 (whole-ROM sweep): **zero**.
- Overall verdict: **NO DEDICATED PERSISTENT FLAG**.
- Closest marker — **FLAG102 (Dingding learned), byte `0x0300217C` mask `0x40`,
  usable proxy**: the award fragment itself teaches Dingding —
  `IF FLAG102==1 → skip` at `0x0809c090`, then `SETVAR 118=32` at `0x0809c0a1`
  and the teach-word call. `SETVAR 118=32` has exactly one writer in the whole
  ROM (this site), and FLAG102 has zero op-0x46 writers (set natively by the
  teach routine). So FLAG102==1 ⟺ the Go-P/Closet Girl reunion ran. Caveats:
  (a) it is the Dingding *word* flag, not a dedicated couple flag — the word
  check and the couple check would share one flag; (b) note this contradicts
  `couples.json`, which lists Dingding as a *required* word for AP 11 — the
  static evidence says Dingding can only be learned inside the reunion itself,
  so it is a reward word, not a prerequisite (the `required_words` entry for
  AP 11 needs correcting if the proxy is adopted). Secondary note: VAR148=3 and
  VAR159=4 are set just before FLAG677 in the same tail; both are Boo quest
  vars, not flags.

## AP 12 — Howdy and Dexter (selector 14) — NO persistent flag

- Reunion/award fragment: `SETVAR VAR79=14` at **`0x080a52da`**, root **5.16**
  (Boo Manor). Award fragment start `0x080a51e5`.
- The award chain's opening fragment (`0x080a5196`) sets `SETVAR VAR158=5`
  then **FLAG691=1 at `0x080a519a`**, then flows into the award fragment
  (FLAG234=1, FLAG258=1, `SETVAR 121=14`, award CALL, `CALL 0x080a44c0`,
  FLAG258=0, …, `SETVAR VAR158=6` at `0x080a53f0`). FLAG691 fails decisively:

| Flag | Byte/mask | Set at | =1 / =0 writers (ROM) | Couple-specific? | Verdict |
|---|---|---|---|---|---|
| 691 | `0x030021C6` / `0x08` | `0x080a519a` | 7 / 5 | No | **Rejected.** Also set in roots 2.8, 3.1, 3.8, 3.16 (two sites), and 5.16 (a second site at `0x080a4acc`); cleared in 3.1, 3.8, 3.16 (two sites), 5.16. A reused event flag that happens to be set in the award chain — FLAG691==1 does not imply this reunion. |

- Clean single-writer flags in root 5.16 (whole-ROM sweep): **zero**.
- No word is taught in the sel-14 chain (no `SETVAR 118`).
- Overall verdict: **NO PERSISTENT FLAG**. Closest markers (both fail the
  bar): VAR158==6, set in the award fragment at `0x080a53f0` — but VAR158 is
  the Boo Manor couple-quest var shared across couples (writers =3 in 5.14,
  =2/=4/=5/=6 in 5.16, =1 in 5.21), so its value records which couple quest
  ran last, not which couples are done; and FLAG691 (in the chain, but shared
  across 5 roots).

---

## Summary table

| AP | Couple | Sel | Award fragment | Flag found? | Flag | Kind |
|---|---|---|---|---|---|---|
| 3 | Hamlift Duo | 3 | `0x0806ceb9` (2.20) | No (proxy) | **147** | Word-learn flag (Lovedove), single lesson site in reunion chain |
| 4 | Seamore and Barrette | 4 | `0x0808d526` (4.5) | No | — | — |
| 6 | Sea Captain and his Wife | 6 | `0x0808f220` (4.6) | No | — | (296 excluded by instruction) |
| 7 | Robot and Inventor | 11 | `0x08081a96` (3.17) | **Yes** | **388** | Dedicated couple flag, single writer, never cleared |
| 8 | Sandy and Maxwell | 8 | `0x0807cae5` (3.12) | No | — | — |
| 9 | Blue Tail and Shy Girl | 7 | `0x08085775` (4.1) | No | — | — |
| 10 | Strong Couple | 12 | `0x080a2ae7` (5.14) | No | — | — |
| 11 | Go-P Hamster and Closet Girl | 15 | `0x0809c004` (5.3) | No (proxy) | **102** | Word-learn flag (Dingding), single lesson site in award fragment |
| 12 | Howdy and Dexter | 14 | `0x080a52da` (5.16) | No | — | — |

Controls (already known, re-found by the same pipeline): AP 1 Oxnard FLAG235,
AP 2 Arnie FLAG240, AP 5 Pashmina FLAG312.

## Implication for the client

- **Dedicated persistent flags now cover 4 of 12 couples**: 235 (Oxnard), 240
  (Arnie), 312 (Pashmina), **388 (Robot/Inventor, new)**. If FLAG388 is adopted
  into `couples.json` (world-code change — needs user approval), those four
  couples become detectable from RAM at any time, with no disconnect risk.
- **Word-flag proxies would cover 2 more (6 of 12)**: FLAG147 (Lovedove) for
  the Hamlift Duo and FLAG102 (Dingding) for Go-P/Closet Girl. Both rest on a
  single `SETVAR 118` writer inside the reunion chain, with the flag set
  natively by the teach routine. Adopting them is a client-design decision, not
  a static fact: each proxy makes one word check and one couple check share a
  flag, so the client must treat "word learned" and "couple reunited" as the
  same observation for those two pairs. It also requires correcting
  `couples.json` for AP 11 (Dingding is a reward word learned in the reunion,
  not a prerequisite — the static evidence contradicts the `required_words`
  entry). The proxies were verified only statically; a live check that the
  flags actually read 1 after the reunions would be the confirmatory step.
- **6 of 12 couples still need transient selector+loves detection** (AP 4, 6,
  8, 9, 10, 12) under any reading of this census: no dedicated flag and no
  word-flag proxy exists for them. A reunion of any of these six while the
  client is disconnected cannot be recovered from RAM afterwards — the
  transient detection limitation stands for exactly half the couples. The
  closest markers found for these six (VAR167==6, VAR158==6, FLAG372,
  FLAG356, shared stage vars VAR96/98/100/102) are all either order-dependent
  stage vars or pre-award quest-step flags, and none meets the bar.
- Net effect if FLAG388 + both proxies are adopted: persistent detection goes
  from 3/12 to 6/12 couples; transient detection remains for 6/12. If only
  FLAG388 is adopted: 4/12 persistent, 8/12 transient.
- Note for the record: the 2026-10-31 conclusion ("only Oxnard and Arnie have
  a clean single-write flag in their award segment") is refined, not overturned.
  The award *segment* itself (selector set → award call → immediate tail) still
  contains a clean flag only for AP 1, 2, 5. The new finding is that AP 7's
  flag sits just *upstream* of the award fragment (in the VAR144==5-gated
  quest-finalisation fragment that flows into it), and that AP 3 and AP 11 have
  single-writer word lessons inside their reunion chains. The 2026-10-31
  "shared flags 0x00ea/0x0102 are not couple-specific" finding is confirmed at
  whole-ROM scale (FLAG234: 95×=1/123×=0; FLAG258: 23×=1/42×=0).

## Assumptions and limits (labelled)

- **Assumption**: a flag with exactly one `=1` writer, zero `=0` writers, whose
  writer lies in a couple's reunion chain, is a valid persistent marker for
  that couple. This is the task's stated bar; it is a static inference, not a
  live observation (except where prior live work corroborates: FLAG388's read
  in the Clubhouse VAR96 ladder is consistent with, but does not prove, live
  behaviour).
- **Assumption**: the word-learn flags (FLAG147, FLAG102) are set by the native
  teach routine when `SETVAR 118` + `CALL 0x080d01c4` runs. This rests on the
  documented `Ham_ApplyPendingLearnedWord 0x0803369c` (word flag = word_id +
  `0x46`) and on the word flags having zero op-0x46 writers; it was not
  re-verified natively in this task.
- **Limit**: the census covers script op-0x46 writes and `SETVAR 118` writers.
  A flag set by *native ARM code* (other than the word-teach routine) would not
  appear here. The award routine itself (`0x080d0fb0` → `Event_UpdateRescueAward
  0x08034490`) is shared across all awards, so any flag it set would be
  non-specific by construction; but a native routine branching on VAR79 could
  in principle set a per-couple flag without any script trace. No evidence for
  such a routine was found, and the 2026-10-31 live RAM diffs (which found no
  per-couple flag for these couples) point the same way — still, this is a
  static-census limit, stated, not a proof of absence.
- **Limit**: "reached from dispatcher branches X, not Y" judgements rest on the
  static walker (scene-entry roots, conservative edges). A branch that is
  statically reachable but never taken at runtime would still count against a
  flag here; the verdicts err toward rejection, which is the safe direction
  for a detection flag.
- **Limit**: fragment boundaries were computed by linear walk-back to the
  nearest terminator or CALL/JUMP/branch target. A flag set in a fragment
  *two* CALL levels below the award fragment (a sub-sub-fragment) would be
  missed by the one-level CALL census — but the per-root single-writer sweep
  (step 6) is independent of call depth and would have caught any such flag
  whose writer is in the couple's root; the only flags it surfaced are the
  ones judged above.
- FLAG389 (single `=1` writer at `0x080ad75d`, root 5.30, zero `=0` writers,
  read once in the same Clubhouse VAR96 ladder as FLAG388) is noted for
  completeness: it is set in a 5.30 menu SWITCH branch (fragment `0x080ad704`,
  alongside FLAG707=1 and `SETVAR VAR208=7`), not in any couple's reunion
  chain, so it is not a couple flag. It is the next flag in the 388/389/390
  Clubhouse ladder and may belong to a Boo Manor event in 5.30; not pursued
  further here.
