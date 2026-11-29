# ROM patches

The patched ROM is built by `Rom.py` in the world. File offsets are GBA
address − `0x08000000`. The base ROM is the USA release (AH3E, 8 MiB). The
patches below are the shipped ones, as of remote commit `4f7029a3`.
[Static — Ghidra/hamtools]

## Which modes get which patches

| Patch | full_shuffle | starters_vanilla | vanilla_words |
|---|---|---|---|
| Starter branch | yes | no | no |
| Ent-19 reclist + place | yes | yes | no |
| Might-T staging | yes | yes | no |
| Sel-9 exit | yes | yes | no |

`vanilla_words` keeps the shipped ROM (all words precollected). Walk-speed
edits and the metadata block apply in all modes.

## 1. Starter branch — file `0x33748`

Bytes `4d 20` → `40 e0`. [Static — Ghidra/hamtools] In full_shuffle the
vanilla starter batch in `Ham_ApplyPendingLearnedWord` (`0x0803369C`) was
pre-learning the six non-tutorial starter words (Yep-P, No-P, Scoochie,
Lookie, Stickie, Scrit-T) at the first live frame, firing their lesson checks
immediately though AP logic treats them as shuffled. The patch jumps past
that batch only; the tutorial four (Hamha, Hif-Hif, Tack-Q, Digdig) still
learn, and the AP starter injection path is untouched.

The `42 e0` variant live-reset the game. Never use it. [Muse — live BizHawk]
The live verification of the correct patch (five-item checklist: learned=4 at
first frame, tutorial intact, six starters learn later, injection fires once,
other modes unchanged) was waived by the user on 2026-11-12.

## 2. Ent-19 reclist + place — free space `0x6CC600`

[Static — Ghidra/hamtools] In the shipped ROM, ent 19 (Pakapaka's NPC) is
absent at var125≥2 in 2.14. The entry placement subroutine `0x08067122` has
a three-gate chain (flag 391==1 → flag 270==1 → var125>=2 → VAR429 switch)
and its VAR429 paths place only ent 29, ent 16, and hidden ent 15. The
reclist is three sub-lists sharing one pointer table; sub-list C (Panda-only)
is a suffix of sub-list A, and the terminator is a pointer to a terminator
record (ent 0xff, SEL 0xff). [Muse — live BizHawk] Ent 19's absence was
verified live.

The reclist alone is not enough: the SEL-4 handler gates Pakapaka on the
board/strap flags. The fix is two patches, inseparable:

- **Reclist patch:** new reclist at file `0x6CC600` (20 bytes); SEL-4
  trampoline at `0x6CC614` (25 bytes); RECORDS recl_src retargets at file
  `0x6741C` and `0x6743E` (`e0740608` → `00c66c08`); SEL-4 BR at `0x65EF7`.
- **Place patch:** place trampoline at file `0x6CC630` (19 bytes); BR target
  at file `0x67155` (`29720608` → `30c66c08`). The trampoline places ent 19
  and jumps to the VAR429 switch.

A wider fix (full reclist at var125≥2) is unsafe: it would also install ent
16 (Hamigos), whose SEL-5 handler does not gate on var125, and Hamigos×2
would run the Spat cutscene and regress var125 to 1. That option was
considered and rejected. [User — live play] The user chose this fix
(ent-19 reclist) on 2026-11-12. Live verification was waived.

## 3. Might-T staging — free space `0x6CC538`

[Static — Ghidra/hamtools] The 6/18 entry installer `0x080C4203` has no PLACE
for ent 25 (Bog) or ent 26 (monkey), and RECORDS recl_src is NULL. The
staging is missing, not story-gated (the deep dive ruled the story-gated
reading out; see `words-couples.md`). The patch writes a new reclist at file
`0x6CC538` (128 bytes: four staging records + terminator + NULL padding), a
44-byte entry trampoline at file `0x6CC5B8` (BR var198==0 → skip PLACEs;
PLACE ent 25 at (30,20) and ent 26 at (32,20); CALL the original installer),
retargets the entry CALL at file `0xC4142` (`03420c08` → `b8c56c08`), and
sets RECORDS recl_src at file `0xC43BA` (NULL → `38c56c08`).

Correction: the deep dive's §2.3 printed the in-place offsets as `0x4142` /
`0x43BA`, dropping the `0xC0000` high bits. The correct file offsets are
`0xC4142` and `0xC43BA`, verified against the base ROM before writing; the
unit test asserts the base bytes there. The flag 400 gate is preserved
untouched. Live verification waived.

## 4. Sel-9 exit — file `0x606A5`

One byte: `84` → `8d`. [Static — Ghidra/hamtools] The 2.9→2.12 transition
CALLs the room-transition subroutine at its VAR96=0 entry (`0x0806D884`),
which sets VAR96=0 and then CALLs the shared routine `0x084AA220` a second
time; that routine's tail spin-waits (yield; BR var96==0 → yield) until
VAR96 != 0, but nothing can change it. The patch retargets the CALL at ROM
`0x080606A4` to the VAR96=1 entry (`0x0806D88D`). The patched CALL is
byte-identical to the working 2.12 sel-1 CALL. Live verification waived.

[Guide — CutyRamzez] [Guide — Caiterz] Caveat, recorded not resolved: the
guides describe traversing 2.9→2.12 without mentioning a deadlock. Either
their route uses a different exit, or the deadlock is conditional on state.
The fix design is unaffected, but the "proven vanilla bug" claim should carry
that caveat until the guides' route is reconciled.

## Removed patch

The Hamtast lesson patch (file `0x669D2`, `07 00` → `02 00`) was removed.
[Static — Ghidra/hamtools] [Muse — live BizHawk] It changed the lesson
branch from var125==7 to var125==2. It is unnecessary: Hamtast has a natural
route (see `words-couples.md`). Do not re-apply it.

## Raw files

- `raw/ent19_reclist_patch_design_2026-11-12.md`
- `raw/ent19_place_patch_design_2026-11-12.md`
- `raw/mightt_deep_dive_2026-11-11.md`
- `raw/sel9_fix_design_2026-11-09.md`
- `raw/hamtast_retrace_2026-11-10.md` — the removed lesson patch
- `HamHamPelago/Archipelago/worlds/hamham_heartbreak/Rom.py` — the patches
  as shipped (not copied into this package)
