# Gasp-P Lesson Site — Static Trace (2026-11-07)

**Word 72, Gasp-P → flag 142. Lesson fragment CONFIRMED real, reachable,
in Sandy Bay 4/5** — taught as the tail of the Seamore/Barrette rescue
cutscene, which fires **automatically on entering 4/5 while `var133 == 1`**.
`var133` is armed by a **SEL-11 word menu in Sandy Bay 4/4** (item 1 =
Hamha) — a beach cutscene about Barrette being tricked by Spat. The
lesson itself needs **no prior word** and no menu selection in 4/5.
**Hard gate on the route, not on the lesson: `FLAG13 == 1`** to exit 4/1
south to 4/2 (sole RELOAD-2 site, FLAG13-gated). FLAG13 has **no script
writer** and was read **0 live on 2026-11-05** — it is the single most
important pre-flight read. If FLAG13==0, the fallback is 4/1 → 4/7 →
4/6 → 4/4 (needs FLAG11==1 instead).

Static only — no emulator, no live state touched. All addresses are ROM
(0x080xxxxx). Base ROM `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`
(local testing only). hamtools `g11_lib.py` / `g10_common.py` + hamtext
decodes. Probes: `gp_a.py` … `gp_v.py` in `~/workspace/hamtaro/`.

## 0. Verdict in one table

| question | answer |
|---|---|
| Lesson fragment | `0x0808d580` (SETVAR `var118=72` at `0x0808d595`), Sandy 4/5 code — CONFIRMED real |
| Sole caller of the fragment | CALL at `0x0808d224`, inside cutscene `0x0808ce87` — exactly one caller |
| What calls the cutscene | `BR var133==1 -> 0x0808ce87` at `0x0808ce7c`, a 2-command fragment CALLed **only from the 4/5 entry** (`0x0808c7f0`) — the lesson fires automatically on 4/5 entry while `var133==1` |
| What arms `var133=1` | Fragment `0x0808b6a3` in 4/4 (sole writer of `var133=1` ROM-wide), reached as **item 1 (Hamha)** of the 5-item menu in the **SEL-11 handler `0x0808b679`** in 4/4 |
| Word prerequisite | **None.** Hamha (word 1, starter) is the arming menu item; the lesson cutscene has no menu |
| Gates on the lesson itself | `var133==1` on 4/5 entry; `FLAG142==0` (lesson fragment skips if already learned) |
| Gates on the route | `FLAG13==1` for 4/1 → 4/2 (sole RELOAD-2 site); `FLAG11==1` for the 4/1 → 4/7 detour; `FLAG10==1` for the 4/5 → 4/4 return; `var135==3` deflects a 4/4 entry once (cutscene → RELOAD 6, sets `var135=4`) |
| Follow-up (not the lesson) | On the next 4/5 entry with `var133==2`, entry advances `var133` to 3 **iff `FLAG427==1`** (sole writer: Clubhouse `0x0804fe0b`), then the `var133==3` cutscene runs (`var133=4`, `var56=0`) |
| SEL-11 physical trigger | **NOT pinned statically** — no A11/B11 tile in the 4/4 base attr or any attr patch, no sel-11 record in the 4/4 reclist (only ent 22 sel 14). Handler-level trigger is certain; the exact tile/NPC needs a live overlay pin (see §7) |
| Dead code? | **No.** The fragment, its caller, and the arming chain are all reachable from normal room entries; no unreachable gate stands between the player and the lesson once `var133==1` |

Flag verification (computed programmatically, `gp_a.py`; words.json
agrees): flag = word + 0x46; byte = `0x03002170 + (flag>>3)`,
mask = `1 << (flag&7)`.

| value | flag | byte | mask | RAM var |
|---|---|---|---|---|
| Gasp-P known | FLAG142 | `0x03002181` | `0x40` | — |
| var133 (lesson gate) | — | — | — | VAR133 `0x02003A15` |
| var56 (Sandy unlock quest) | — | — | — | VAR56 `0x020039C8` |
| var135 (4/4 entry deflect) | — | — | — | VAR135 `0x02003A17` |
| var136 (4/4 entry branch) | — | — | — | VAR136 `0x02003A18` |
| FLAG427 (var133 2→3 gate) | FLAG427 | `0x030021A5` | `0x08` | — |
| FLAG13 (4/1→4/2 exit gate) | FLAG13 | `0x03002171` | `0x20` | — |
| FLAG11 (4/1→4/7 / 4/2→4/3) | FLAG11 | `0x03002171` | `0x08` | — |
| FLAG10 (4/5→4/4 return) | FLAG10 | `0x03002171` | `0x04` | — |
| FLAG12 (4/2→4/1 return) | FLAG12 | `0x03002171` | `0x10` | — |
| FLAG293 (SEL-7 tile patch) | FLAG293 | `0x03002194` | `0x20` | — |
| FLAG673 (4/4 SEL-10 / 7/1 Lookie) | FLAG673 | `0x030021C4` | `0x02` | — |

---

# PART A — THE LESSON FRAGMENT (CONFIRMED)

## A1. Fragment `0x0808d580`

Full linear decode (`gp_a.py`):

| Addr | Op |
|---|---|
| `0x0808d580` | `BRFLAG flag142 sense=1 -> 0x0808d5c5` (skip if Gasp-P already learned) |
| `0x0808d588` | `CALL 0x084aadf7` |
| `0x0808d58d` | `SETVAR var41=0` |
| `0x0808d591` | `FLAG233=1` |
| **`0x0808d595`** | **`SETVAR var118=72`** (bytes `2d 76 00 48`) |
| `0x0808d599` | op 0x0b ×2, op 0x3b |
| `0x0808d5a4` | `CALL 0x080d01c4` (learning script → sets flag 142) |
| `0x0808d5a9` | `CALL 0x0808c8ce` (4/5 room re-init) |
| `0x0808d5ae` | `CALL 0x084aae46` |
| `0x0808d5b3` | `SETVAR var9=72` |
| `0x0808d5b7` | `CALL 0x084b1c32` |
| `0x0808d5bc` | `TEXT ptr 0x0846c67d` ("You learned [word ff]!", shared lesson text) |
| `0x0808d5c2` | op 0x19 |
| `0x0808d5c5` | `RET?` |

- Sole u32 reference to `0x0808d580` ROM-wide is at `0x0808d225` = the
  **CALL at `0x0808d224`** (verified a real command, op 0x1e) — exactly
  one caller. No u32 refs to any interior address (`0x0808d588`,
  `0x0808d595`, `0x0808d5a4`) — nobody skips the BRFLAG gate.
- Full `SETVAR var118=72` census (`gp_a.py`): raw pattern
  `2d 76 00 48` hits exactly twice — `0x0804db78` (inside the teach-word
  data table at `0x0804da66`, `in-cmdset=False`, the same false-positive
  cluster as Chukchuk's `0x0804db61` and Hamteam's `0x0804dc1b`) and
  `0x0808d595` (`in-cmdset=True`). Exactly one real lesson site.
- The command before the fragment is a `RET?` at `0x0808d57f`, so the
  fragment is entered ONLY via the CALL — no fall-through entry.
- **Flag 142: byte `0x03002170 + (142>>3)` = `0x03002181`, mask
  `1<<(142&7)` = `1<<6` = `0x40`.** Verified programmatically; words.json
  agrees (id 72, flag_id 0x8e, ram_byte 0x3002181, ram_mask 0x40).

## A2. The cutscene that calls the lesson: `0x0808ce87`

The CALL sits in a long cutscene fragment starting at `0x0808ce87`
(after the `RET?` at `0x0808ce86`). Its sole u32 ref is the BR operand
at `0x0808ce82` — i.e. **`BR var133==1 -> 0x0808ce87` at `0x0808ce7c`**
(`gp_b.py`, `gp_e.py`). The fragment is a straight linear run
(`gp_c.py`, `gp_f.py`): movement/positioning CALLs, two wait loops
(`BR var96<40`, `BR var96<32`), dialogue-subroutine CALLs, then:

```
0x0808d21c: SETVAR var133=2
0x0808d220: SETVAR var56=3
0x0808d224: CALL 0x0808d580          ; <-- THE LESSON (FLAG142=1)
0x0808d229: CALL 0x084ac0c4
0x0808d22e: CALL 0x0808d6e2
0x0808d233: op 0x11, op 0x3b
0x0808d23d: CALL 0x0808d6f1
0x0808d242: op 0x12, op 0x02, op 0x3e
0x0808d251: CALL 0x0808db43
0x0808d256: SETVAR var22=1
0x0808d25a: RET?
```

No conditional branch in `0x0808ce87`–`0x0808d25a` jumps over the CALL —
the only BRs are the two wait loops, which loop back on themselves.
**Once the cutscene is entered, the lesson ALWAYS fires** (unless
FLAG142 is already 1, in which case the lesson fragment itself skips
via its BRFLAG — the cutscene still runs and still sets `var133=2`,
`var56=3`).

**What the cutscene is** (TEXTs decoded from its subroutine CALLs,
`gp_j.py` — the dialogue is a sliding-window text stream starting at
`0x08489810`, each subroutine `0x0808d64f`…`0x0808d739` showing the next
window): Spat tricks Hamtaro onto a board at the pier ("Seamore's not
HERE… He's farther out there. MUCH farther, pfpth!! … Bwaaa ha haaa!!!
Got you! … Seamore is NOT drowning! I LIED!!"), Barrette is in the sea
("[word 48]!! … You've got to find a way to rescue me! HELP!! …
We've got to find a hamster who knows how to swim!"), Seamore rescues
her ("Thank you, Seamore! … I think you're great! … But, you… You have
a crush on Broski, don't you? … It was all a trick by that low-down
Spat!"). Word 48 is Heyhoo ("Call out") — Barrette is calling for help.
The lesson fires at the END of this rescue, i.e. Gasp-P ("Oh no!") is
the gasp at the trick/rescue reveal. The cutscene sets `var56=3`
(Sandy Bay unlock quest var) as a side effect.

## A3. The 4/5 entry: the lesson check runs on every entry

4/5 entry `0x0808c7f0` (scene-4 table `0x08466d50`, `gp_h.py`):

```
0x0808c7f0: CALL 0x0808c8a1   ; var133==2 -> 3 if FLAG427 (see §C3)
0x0808c7f5: CALL 0x0808c8d2   ; room setup (attr, NPCs, FLAG234/233/258/3 clears, var40=5)
0x0808c7fa: CALL 0x0808ce7c   ; BR var133==1 -> lesson cutscene 0x0808ce87
0x0808c7ff: CALL 0x0808d25b   ; BR var133==3 -> follow-up cutscene 0x0808d266
0x0808c804: OP05, NATIVE 0x08049835, PLAYERLOOP, OP41 ... (main loop)
```

- Fragment `0x0808ce7c` is just `BR var133==1 -> 0x0808ce87; RET?` —
  its sole u32 ref is the entry CALL at `0x0808c7fa`. It runs on EVERY
  4/5 entry, before the main loop. **There is no SEL, tile, NPC, or menu
  in 4/5 on the Gasp-P path: walk into 4/5 with `var133==1` and the
  cutscene + lesson play automatically.**
- The 4/5 main loop (`0x0808c804`) has the usual shape: `BR var96==4`
  → exit menu (`0x0808c86f`, CALL `0x080843ed`), `BR var96==2` → award
  handler (`0x0808ca61`, CALL `0x080d0fb0`), `BR var96==3` → learn
  handler (`0x0808ca37`, CALL `0x080d01c4`), then SWITCH n=6
  (SEL 1..6). SEL 1 → `0x0808cab1` → `BRFLAG flag10` →
  `0x0808cac3` → **RELOAD 4 (→ 4/4)** — the only 4/5 exit, gated on
  FLAG10==1. The other SEL handlers are 4-item word menus.
- The `var40==4` entry dispatch (`0x0808d810`, called from the setup
  routine) only does NPC positioning (`SETWORDVAR var42/var43`) with
  `var133==1`/`==3` branches to the same join — it does NOT call the
  lesson. The lesson runs only via the entry CALL `0x0808ce7c`.

---

# PART B — ARMING: `var133=1` IN 4/4

## B1. The arming fragment `0x0808b6a3` (sole writer of `var133=1`)

`SETVAR var133` census ROM-wide (`gp_g.py`) — only four writers:

| site | value | context |
|---|---|---|
| `0x0808b721` | **1** | arming cutscene `0x0808b6a3` (4/4) |
| `0x0808d21c` | 2 | Gasp-P cutscene `0x0808ce87` (4/5) |
| `0x0808c8b8` | 3 | 4/5 entry setup `0x0808c8a1` (only if `var133==2` AND FLAG427==1) |
| `0x0808d4ff` | 4 | 4/5 follow-up cutscene `0x0808d266` (on entry with `var133==3`) |

Fragment `0x0808b6a3` (`gp_h.py`):

```
0x0808b6a3: CALL 0x084ad5f5
            SETWORDVAR var34=40, var35=120, var36=80, var37=120
            SETVAR var225=19, var226=19
            CALL 0x084acb3c, CALL 0x084b372f
            TEXT 0x08489291, TEXT 0x084892fc, TEXT 0x08489322,
            TEXT 0x08489347, TEXT 0x0848937d, TEXT 0x0848941a
            SETVAR var136=4
            SETVAR var133=1          ; <-- ARMED
            ...movement...
            CALL 0x0808c0e5          ; reinstall attr map
            JMP 0x0808aaad           ; back to 4/4 main loop
```

TEXTs (`gp_i.py`, hamtext decode): a beach hamster tells Hamtaro "Yo!
I saw a girl wearing a barrette! She was with this total kookus
maximus, and they went that way… What? Was he wearing a costume? Yeah!
The dude had a fork-thing! Aha! It's Spat!! … Broski says he has never
met Barrette, and yet… She got a [f6 0f] from someone… Barrette's been
tricked by Spat!! … Whoa… you'd better help her out, dudes. … Huh?
I'm totally in your way, right? … Keep your shorts on… Yo chill, dude!
That's so totally uncool! Somebody's gotta eat the saltwater and tell
Barrette the truth! … Wha…? Someone's [word 48 = Heyhoo]? Ohmygosh!
Barrette's been washed out to sea!!"

The speaker talks ABOUT Broski in the third person, so it is **not**
Broski (Broski is the SEL-12 NPC, §B3). It sets `var136=4` as well as
`var133=1`.

## B2. The trigger: SEL-11 menu in 4/4, item 1 (Hamha)

Fragment `0x0808b6a3`'s sole u32 ref is the SWITCH target at
`0x0808b68a` — i.e. **target[0] of the SWITCH n=5 at `0x0808b688`** in
fragment `0x0808b679` (`gp_i.py`, `gp_j.py`):

```
0x0808b679: CALL 0x084a9eee
0x0808b67e: MENU count=5 items=[1, 2, 3, 4, 10] items@0x0808c74e pred@0x084aab54
0x0808b688: SWITCH n=5 targets=[0x0808b6a3, 0x0808af45, 0x0808b76c, 0x0808af77, 0x0808b7bd]
0x0808b69e: JMP 0x0808aaad          ; back to 4/4 main loop
```

Menu items are `[Hamha, Hif-hif, Tack-Q, Digdig, Lookie]` (word 10 =
Lookie per words.json; items 1–4 are starters, always known; item 5
shows iff FLAG80==1, which is live-true). **Item 1 (Hamha) →
`0x0808b6a3` → the arming cutscene.** Items 2/4 are shared generic
dialogue (`0x0808af45`, `0x0808af77`); item 3 (`0x0808b76c`, TEXT
`0x08489492`) and item 5 (`0x0808b7bd` → `0x0808b6a8`, sets `var136=1`
at `0x0808b7d5`) are other dialogue paths that do NOT arm `var133`.

Fragment `0x0808b679`'s sole u32 ref is the SWITCH target entry at
`0x0808ab06` — i.e. **target[10] of the 4/4 main-loop SWITCH n=14 at
`0x0808aadc` = SEL 11** (`gp_k.py`, `gp_p.py`). 1-based indexing is
CONFIRMED independently: in 4/12, target[1] (`0x080942b0`) ends in
RELOAD 9, matching the snorklie report's "4/12's only exit is back to
4/9" and its B2 tiles; in 3/1, B2/B3/B4 tiles map to SEL 2/3/4 →
RELOAD 2/16/17. So the trigger is: **in 4/4, produce SEL 11, then pick
menu item 1 (Hamha)**.

4/4 main loop (`0x0808aaad`, `gp_k.py`): OP05, PLAYERLOOP, OP41
(selector→VAR96), `BR var96==0 -> 0x0808aadc` (SWITCH n=14, SEL 1..14),
else op 0x28 + SWITCH n=5 (VAR96 states: 2 = learn, 3 = award,
4 = exit menu at `0x0808ab1b`, CALL `0x080843ed`). SEL map (`gp_m.py`,
`gp_t.py`):

| SEL | handler | effect |
|---|---|---|
| 1 | `0x0808aeed` | RELOAD 3 → 4/3 |
| 2 | `0x0808af07` | RELOAD 6 → 4/6 |
| 3 | `0x0808af21` | RELOAD 5 → 4/5 |
| 4/5/6/8/13/14 | menus | NPC dialogue (4-item word menus) |
| 7 | `0x0808b017` | 1-item menu [Lookie] → `0x0808b0ae`; sets FLAG293=1 |
| 9 | `0x0808b346` | 6-item menu [1,2,3,4,10,48] (Heyhoo is item 6) |
| 10 | `0x0808b5df` | FLAG673=1 + TEXT `0x08488709` (Sea Captain boat scene), gated `var133>=4`, `var132<2`, `var135==0`, FLAG673==0 |
| **11** | **`0x0808b679`** | **5-item menu → item 1 (Hamha) → arming cutscene, `var133=1`** |
| 12 | `0x0808b7f9` | 5-item menu → item 1 (Broski intro, TEXT `0x08488dac`, FLAG294-gated variant) |

## B3. SEL-12 is Broski, not the arming NPC — do not confuse them

SEL-12's menu has the same shape ([1,2,3,4,10], same items table
`0x0808c74e`) but different targets: item 1 → `0x0808b8df` (TEXT
`0x08488dac`: "Dude. Dudette. Hamha… The name's Broski. I'm totally
into watching waves, relaxin' at the beach, and hangin' out! … Oh,
bro, I saw you! That [f6 15]! You picked it up! Those jars end up all
over the beach."), item 3 → `0x0808b970` (TEXT `0x08488f36`), item 5 →
`0x0808b9c1` (wait loops, TEXTs `0x08488f60`/`0x08488fa8`). SEL-12 is
Broski; SEL-11 is the hamster who saw Barrette with the "kookus
maximus". Picking Hamha on SEL-12 does NOT arm `var133`.

## B4. No in-fragment gate on the arming — but two 4/4 entry branches matter

Fragment `0x0808b679` itself has no BRFLAG/BR before its MENU. The
gates are at 4/4 entry (`0x0808aa80`, `gp_k.py`):

```
0x0808aa80: CALL 0x0808ae10   ; FLAG673=0; var135==1 -> FLAG675=1; var135==0 -> (var133==4 -> FLAG675=1)
0x0808aa85: CALL 0x0808ab6c   ; big setup (graphics, RECORDS, attr install via 0x0808c0e5)
0x0808aa8a: BR var135==3 -> 0x0808c247   ; flower cutscene -> RELOAD 6 (see below)
0x0808aa94: BR var136==4 -> 0x0808aaa3   ; BR var133==4 -> 0x0808c3df (var136=5, FLAG673=1, cutscene, JMP main loop); else fall through
0x0808aa9e: JMP 0x0808aaad   ; main loop
```

- **`var135==3` on 4/4 entry deflects the player**: cutscene
  `0x0808c247` (TEXT `0x08488ac0`: "Aww, how sweet… He seemed so
  happy… Will she really be happy with that flower…", sets `var135=4`,
  `var137=5`, FLAG675=0) then **RELOAD 6 (→ 4/6)** at `0x0808c3dd`.
  The cutscene itself sets `var135=4`, so the NEXT 4/4 entry is normal
  — a one-time detour, not a lockout. (4/6 → 4/4 exists: 4/6 RELOADs
  are {4,7}.)
- **`var136==4` on entry** (i.e. after arming, since the arming
  fragment sets `var136=4`) only diverts if `var133==4` as well
  (`0x0808c3df`: `var136=5`, FLAG673=1, TEXTs `0x084885fc`/
  `0x08488665`/`0x08488686`/`0x084886c9`, JMP main loop). With
  `var133==1` it falls straight through to the main loop — the SEL-11
  trigger stays available after arming (re-triggering re-arms
  idempotently; see §C4).
- 4/4 entry **clears FLAG673** (`0x0808ae14`). FLAG673 is a shared
  transient (also the 7/1 Lookie event flag); entering 4/4 resets it.
  Irrelevant to the current lineage (FLAG673 is already 0 after leaving
  7/1), but do not read FLAG673 as a 7/1-event indicator after any 4/4
  visit.

---

# PART C — THE `var133` / `var56` / `var135` / `var136` STATE MACHINES

## C1. `var133` (the lesson gate) — RAM `0x02003A15`

| value | meaning | set by |
|---|---|---|
| 0 | initial (presumed) | — |
| **1** | **armed — 4/5 entry will fire the Gasp-P cutscene** | `0x0808b721` (4/4 SEL-11 menu item 1) — SOLE writer |
| 2 | lesson done | `0x0808d21c` (Gasp-P cutscene, immediately before the lesson CALL) |
| 3 | follow-up armed | `0x0808c8b8` (4/5 entry, only if `var133==2` AND FLAG427==1) |
| 4 | chain complete | `0x0808d4ff` (4/5 `var133==3` entry cutscene; also sets `var22=0`, `var56=0`) |

`BR var133` readers ROM-wide (`gp_g.py`): the lesson check
(`0x0808ce7c`, ==1), the 4/5 entry advance (`0x0808c8a1`, ==2) and
follow-up (`0x0808d25b`, ==3), the 4/5 positioning dispatch
(`0x0808d8ea`, ==1; `0x0808d8f4`, ==3), the 4/4 entry (`0x0808ae2d`,
==4), the 4/4 SEL-10 gate (`0x0808b60e`, <4), plus many ==2/==3/==4
branches in 4/1 (`0x08084913`, `0x08084a03`, `0x08084aef`,
`0x08084b53`, `0x08084bb7`), 4/2, 4/8, 4/9, 4/10, 4/13 and Clubhouse
code — the post-lesson story beats read `var133` all over Sandy Bay.
Only the ==1 reader matters for the lesson.

**Re-arming note:** the arming fragment has no `var133` gate, so
triggering SEL-11 item 1 AFTER the lesson re-sets `var133=1`. The next
4/5 entry then replays the rescue cutscene, but the lesson fragment's
own BRFLAG skips the learn (FLAG142==1) while the cutscene still
re-sets `var133=2`, `var56=3`. Harmless, but don't be surprised by a
second play-through of the cutscene if SEL-11 is re-triggered.

## C2. `var56` (Sandy Bay unlock quest var) — RAM `0x020039C8`

SETVAR sites (`gp_g.py`) — only five in the whole ROM:

| site | value | context |
|---|---|---|
| `0x08065ff9` | 1 | scene-2 (Sunny Peak) fragment `0x08065fec`, JMP-reached from 3 sites (`0x08065e40`, `0x08065fd8`, `0x08065fe7`); exact trigger NOT traced here |
| `0x0804f919` | 2 | Clubhouse fragment `0x0804f722` — Seamore: "Boss! Listen to this, will ya? I went for a quick swim, and when I got back, Barrette was gone! … Sweet little Barrette, Your silky fur glistens like my surfboard at noon… I'll be waiting for you at Sandy Bay. Your seaside Romeo, Broski" (TEXTs `0x0846dab0`/`0x0846db38`) |
| `0x0808d220` | 3 | Gasp-P cutscene (immediately before the lesson CALL) |
| `0x0804fe07` | 4 | Clubhouse fragment `0x0804fe07` (with FLAG427=1, see §C3) |
| `0x0808d507` | 0 | 4/5 `var133==3` follow-up cutscene (chain reset) |

`BR var56` readers are ALL in Clubhouse code (`0x0804fxxx`–
`0x08053xxx`): `==0`, `==3`, `==4`, `>=1`, `>=3`, `<5`. **Nothing in
the Gasp-P chain reads `var56`** — neither the arming fragment nor the
4/5 entry lesson check tests it. `var56` is the Sandy Bay unlock quest
var (MEMORY: flag 67 needs VAR[56]==1 plus the Clubhouse chain), and
the Gasp-P cutscene advancing it to 3 is a side effect, not a gate.
Do not treat `var56` as a Gasp-P prerequisite.

## C3. FLAG427 — gates only the follow-up, not the lesson

- Sole writer: `FLAG427=1` at `0x0804fe0b` (Clubhouse), adjacent to
  `var56=4` at `0x0804fe07`; that fragment (`0x0804fe07`–`0x0804fe0f`)
  is just `SETVAR var56=4; FLAG427=1; RET?`, reached by JMP from five
  sites (`0x0804fdbd`, `0x0804fde5`, `0x0804fdef`, `0x0804fdf9`,
  `0x0804fe03`) — the Clubhouse chain's completion step.
- Readers: `0x0808bb51` (4/4 code, `BRFLAG flag427 sense=1 ->
  0x0808bbd1`) and `0x0808c8b0` (4/5 entry: `BRFLAG flag427 sense=0 ->
  0x0808c8c1` — skip the `var133=3` advance when FLAG427==0).
- **FLAG427: byte `0x030021A5`, mask `0x08`.** It does NOT gate the
  lesson: the `var133==1 → cutscene → lesson` path never tests it. It
  gates only whether the NEXT 4/5 entry (with `var133==2`) advances to
  the `var133==3` follow-up cutscene. If FLAG427==0, `var133` stays 2
  and the follow-up waits for a later entry after the Clubhouse chain
  completes. The Hamteam prerequisite (Gasp-P known) is satisfied as
  soon as the lesson fires, regardless of FLAG427.

## C4. `var135` / `var136` (4/4 quest vars)

- `var135` writers: =1 at `0x08099368` (4/15), =2 at `0x0808b0fe`
  (4/4, inside the SEL-8 handler's menu targets), =3 at `0x08090d70`
  (4/8), =4 at `0x0808c34f` (4/4 `var135==3` entry cutscene), =5 at
  `0x0808f0d6` (4/7). The chain runs 4/15 → 4/4 → 4/8 → 4/4 → 4/7.
  Only `var135==3` affects the Gasp-P route (one-time entry deflect,
  §B4).
- `var136` writers: =1 at `0x0808b7d5` (SEL-11 menu item-5 path), =2 at
  `0x0808ba65`, =3 at `0x080850f1`/`0x08085160` (Clubhouse), =4 at
  `0x0808b71d` (arming fragment), =5 at `0x0808c3df` (4/4 entry with
  `var136==4` AND `var133==4`), =6 at `0x0808bac6`. Only the
  `var136==4` entry branch matters (§B4).

---

# PART D — ROUTE FROM SANDY BAY 4/1 (ROOM SEQUENCE + TILES)

Scene-4 table base `0x08466d00`, 16-byte entries (`gp_h.py`): 4/1
`0x08084540`, 4/2 `0x08086580`, 4/3 `0x08089920`, 4/4 `0x0808aa80`,
4/5 `0x0808c7f0`, 4/6 `0x0808de04`. RELOAD adjacency (census,
`gp_q.py`): 4/1→{2,7}, 4/2→{1,3}, 4/3→{2,4,7}, 4/4→{3,5,6,8,17},
4/5→{4}. **Route: 4/1 → 4/2 → 4/3 → 4/4 → 4/5.** (Getting to 4/1:
world-map cursor 4, Sandy Bay — Hamtaro spawns at feet (29,15) per the
2026-11-05 checkin; the 2/1 → world-map hop itself is the main agent's
sunny21_to_27_route trace, not repeated here.)

Exit tiles are pinned from the attr blobs (Tile A SEL = `v & 0x3f`,
Tile B SEL = `(v>>6) & 0xf`; attr SEL number = SWITCH target index,
1-based — confirmed §B2). Coordinates are (row, col), 48×48 maps.

| hop | exit tiles (attr) | SEL → handler | gate |
|---|---|---|---|
| 4/1 → 4/2 | south edge, **row 35, cols 3–38** (A2; blob `0x0831efb0`) | SEL 2 → `0x0808486d` → RELOAD 2 at `0x0808488f` | **FLAG13==1** (`0x08084872`); else JMP back to main loop |
| 4/2 → 4/3 | west edge, **col 2, rows 3–31** (A2; blob `0x08321c38`) | SEL 2 → `0x0808683d` → RELOAD 3 at `0x0808685f` | **FLAG11==1** (`0x08086842`); else JMP back to main loop |
| 4/3 → 4/4 | east edge, **col 46, rows 0–30** (B2; blob `0x083242c0`) | SEL 2 → `0x08089bf2` → RELOAD 4 at `0x08089bfc` | none found (direct RELOAD) |
| 4/4 → 4/5 | rows 12–20, **cols 0–1 or 46–47** (A3; blob `0x08326ed8`) | SEL 3 → `0x0808af21` → RELOAD 5 at `0x0808af39` | none found (direct RELOAD) |
| 4/5 → 4/4 (return) | **col 37, rows 10–20** (A1; blob `0x0832aa40`, 23 rows) | SEL 1 → `0x0808cab1` → RELOAD 4 at `0x0808cad3` | **FLAG10==1** (`0x0808cab6`); else JMP `0x0808c84d` (no exit) |

Other 4/1 exits (for reference): west edge col 2 rows 13–34 (A3) →
SEL 3 → (FLAG11==1) → RELOAD 7 → 4/7; single cells A4 (35,2), A5
(12,2) are special tiles (SEL 4/5 handlers are menus/branches, not
exits). 4/2 north edge row 2 (A1) → SEL 1 → (FLAG12==1) → RELOAD 1 →
4/1 (return). 4/3 south edge rows 46–47 (A3/B3) → SEL 3 → RELOAD 7 →
4/7; col 41 (B4) → SEL 4 → RELOAD 2 → 4/2. 4/4 east strip cols 38–41
rows 0–20 (A1) → SEL 1 → RELOAD 3 → 4/3; south edge row 46 (B2) →
SEL 2 → RELOAD 6 → 4/6.

**Alternative route if FLAG13==0:** 4/1 → 4/7 (west edge, FLAG11==1)
→ 4/6 → 4/4. 4/7→{1,3,6,15}, 4/6→{4,7} per the RELOAD census; the
4/7→4/6 and 4/6→4/4 exit SELs/tiles were NOT pinned in this trace
(open item §7). The direct route is preferred; use the detour only if
FLAG13 reads 0 and FLAG11 reads 1.

**The 4/4 attr patches (for completeness, `gp_n.py`/`gp_o.py`):** the
attr installer `0x0808c0e5` (called on 4/4 setup, after the SEL-8
fragment `0x0808b23a`, and at the arming fragment's tail) installs base
blob `0x08326ed8`, then — only if FLAG293==0 — BLOBWRITEs five
`0x0407` cells (selA=7) at **row 26, cols 15–19** (the SEL-7 AUTO
tiles; FLAG293 is set by the SEL-7 handler itself at `0x0808b017`,
so the tiles exist only until SEL-7 is done); then — only if
`var135==1` — it PLACEs ent 16 at (15,27) and clears those SEL-7
tiles again. A `var136==3` branch writes wall cells at row 6 and
places ent 19 at (0,15) instead of (5,9). **None of the patches writes
an A11/B11 tile** — see §7.
Methodology note: op 0x35 BLOBWRITE is 15 bytes with layout
`[src u32][dst u32][len u16][4 trailing bytes]` — `g10_common`'s annot
(`len=u16(a+1), src=u32(a+3), dst=u32(a+7)`) MISPARSES it (gives a
bogus src/dst). The write length is the first `len` bytes of the
LZ77-decompressed source. The 4 trailing bytes' meaning is unresolved
(minor open item).

---

# PART E — REACHABILITY IN THE CURRENT SAVE LINEAGE

Given live state (from the pickup note — NOT verified live here):
game in Sunny Peak 2/1; Sandy Bay area flag 67 set; couple 9 awarded;
FLAG312=1 (Pashmina awarded, Snorklie learned). FLAG142, `var133`,
`var135`, `var136`, `var56`, FLAG13/11/10/12 are all UNKNOWN live.

| live value | consequence |
|---|---|
| FLAG142==1 | **Already learned — stop.** Hamteam's Gasp-P prerequisite is satisfied; no trip needed. |
| FLAG142==0, `var133==1` | **Armed — just enter 4/5.** Walk 4/1→4/2→4/3→4/4→4/5 (FLAG13/FLAG11 gates permitting); the cutscene + lesson fire on entry. |
| FLAG142==0, `var133==0` | **Full chain available.** In 4/4, trigger SEL-11 → menu item 1 (Hamha) → arming cutscene (`var133=1`, `var136=4`); then enter 4/5. No word prerequisite; no FLAG427/`var56` prerequisite. |
| FLAG142==0, `var133==2` | **Inconsistent — investigate before travelling.** `var133=2` is set in the same cutscene immediately before the lesson CALL, so the lesson should have fired. Possible causes: the cutscene was interrupted between `0x0808d21c` and `0x0808d224` (adjacent commands — near-impossible in normal play), or FLAG142 was cleared afterwards (no known clearer). Re-enter 4/5 once: the lesson fragment's BRFLAG skips (FLAG142==0, so it would NOT skip — it would teach). Actually if `var133==2` the entry check `BR var133==1` does NOT fire the cutscene, so re-entering 4/5 does nothing; the recovery would be re-arming via SEL-11 item 1 (sets `var133=1` again — the arming fragment has no `var133` gate) and re-entering 4/5. Report this state if observed; do not assume it. |
| FLAG142==0, `var133>=3` | **Lesson already ran** (`var133` only reaches 3/4 via the post-lesson entry advance/cutscene). Same as the `var133==2` case: FLAG142 should be 1; if it reads 0, use the re-arm recovery above and report it. |
| `var135==3` | **One-time detour on 4/4 entry** (flower cutscene → RELOAD 6 → 4/6). The cutscene sets `var135=4`; return via 4/6 → 4/4 and enter normally. |
| FLAG13==0 | **Direct route blocked at the first hop** (4/1→4/2). Try the 4/7 detour (needs FLAG11==1). If FLAG11==0 too, Sandy Bay's interior is unreachable from 4/1 by any statically known route — that is a **blocker**: the only known FLAG13 setter is the native Lovedove lesson sequence (2/20), which is itself unfinished in this save (prologue fired, VAR123=4, FLAG13 still 0 on 2026-11-05). Do NOT inject FLAG13 without user approval. |
| FLAG10==0 | 4/5→4/4 return blocked (SEL-1 does nothing). The lesson itself is unaffected (it fires on 4/5 ENTRY); the return would need the exit menu (LOAD 10 world map) instead. Verify live; FLAG10 is believed 1 (all areas unlocked). |
| FLAG11==0 | 4/2→4/3 blocked (and the 4/7 detour blocked). Same native-set family as FLAG13; read live. |

**Bottom line:** nothing in the traced code makes Gasp-P unlearnable in
this lineage. The lesson is reachable provided (a) FLAG142==0,
(b) `var133∈{0,1}` (or re-armable), and (c) either FLAG13==1 (direct
route) or FLAG11==1 (detour). All three are live reads, not static
facts.

---

# PART F — LIVE-EXECUTION CHECKLIST

## F1. Pre-flight RAM reads (in 2/1, before leaving Sunny Peak)

| read | address | expected / needed |
|---|---|---|
| FLAG142 (Gasp-P) | `0x03002181` mask `0x40` | **0** to proceed; if 1, stop (already learned) |
| VAR133 | `0x02003A15` | 0 or 1 to proceed (see §E table) |
| VAR135 | `0x02003A17` | note it; 3 means a one-time 4/4-entry detour |
| VAR136 | `0x02003A18` | note it; 4 is normal post-arming |
| VAR56 | `0x020039C8` | note it; not a gate |
| FLAG13 | `0x03002171` mask `0x20` | **1** for the direct route |
| FLAG11 | `0x03002171` mask `0x08` | **1** for the 4/7 detour and the 4/2→4/3 hop |
| FLAG10 | `0x03002171` mask `0x04` | **1** for the 4/5→4/4 return |
| FLAG12 | `0x03002171` mask `0x10` | **1** for the 4/2→4/1 return |
| FLAG67 (Sandy Bay area) | `0x03002178` mask `0x08` | 1 (already known set) |
| FLAG312 (Pashmina) | `0x03002197` mask `0x01` | 1 (already known set) |

Also read FLAG98 (Chukchuk, `0x0300217C`/0x04) and FLAG85 (Hamteam,
`0x0300217A`/0x20) for the trip's overall purpose, and VAR144
(`0x02003A20`, must be <6) / VAR167 (`0x02003A37`, <5) / VAR168
(`0x02003A38`, 0/1) per the chukchuk report — the Fun Land leg's
windows are independent of Gasp-P but the trip is shared.

## F2. Route (direct, FLAG13==1)

1. **2/1 → world map.** Via the 2/1 exit (see the
   sunny21_to_27_route trace); world-map cursor 4 (Sandy Bay) → 4/1.
   Confirm entry to 4/1 (Hamtaro spawns ~(29,15)).
2. **4/1 → 4/2.** Walk to the **south edge, row 35, cols 3–38** (A2
   tiles) → SEL 2 → (FLAG13==1) → RELOAD 2 → 4/2. Confirm entry.
   - If walking the south edge produces no SEL-2 / no exit, FLAG13
     is 0 — STOP, read FLAG13/FLAG11 live, switch to the detour (§F3)
     or report the blocker.
3. **4/2 → 4/3.** Walk to the **west edge, col 2, rows 3–31** (A2
   tiles) → SEL 2 → (FLAG11==1) → RELOAD 3 → 4/3. Confirm entry.
4. **4/3 → 4/4.** Walk to the **east edge, col 46, rows 0–30** (B2
   tiles) → SEL 2 → RELOAD 4 → 4/4. Confirm entry.
   - If `var135==3`, the 4/4 entry plays the flower cutscene and
     RELOADs to 4/6 instead — follow it, then return 4/6 → 4/4 and
     continue (var135 is now 4).
5. **4/4: arm.** Trigger **SEL 11** (exact tile/NPC unpinned — §7:
   walk the room with the overlay SEL read; the NPC is the beach
   hamster who saw Barrette — NOT Broski/SEL-12). When SEL reads 11,
   press X → 5-item menu [Hamha, Hif-hif, Tack-Q, Digdig, Lookie] →
   **item 1 (Hamha)** → arming cutscene (Barrette/tricked-by-Spat
   dialogue) → `var133` reads **1**, `var136` reads **4**. Confirm both
   before leaving 4/4. Save a checkpoint (`sandy-44-gasp-armed`).
   - If the menu that opens is Broski's (intro "The name's Broski"),
     that is SEL-12, not SEL-11 — back out and keep looking.
   - If SEL-11 never reads anywhere in 4/4, STOP and report (see §7).
6. **4/4 → 4/5.** Walk rows 12–20 on **col 0–1 or col 46–47** (A3
   tiles) → SEL 3 → RELOAD 5 → 4/5. **On entry, the rescue cutscene
   plays automatically** (Spat's board trick → Barrette in the sea →
   Seamore rescues her) → `var133` reads **2**, `var56` reads **3**,
   then **FLAG142 flips to 1** (`0x03002181` mask `0x40`) with the
   "You learned Gasp-P!" text. Confirm FLAG142=1. Save a milestone
   checkpoint (`sandy-45-gasp-p`) immediately and update
   `current_state.txt`.
   - Advance cutscene text with short 0.6s Tab+X taps (long holds
     stall TEXT advance, per the Slingshot-cutscene rule).
7. **4/5 → 4/4 (return).** Walk to **col 37, rows 10–20** (A1 tiles) →
   SEL 1 → (FLAG10==1) → RELOAD 4 → 4/4. If FLAG10==0, use the exit
   menu (var96==4 handler → LOAD 10 world map) instead.

## F3. Detour (FLAG13==0, FLAG11==1)

1. 4/1 → 4/7: west edge col 2 rows 13–34 (A3) → SEL 3 → (FLAG11==1)
   → RELOAD 7 → 4/7.
2. 4/7 → 4/6 → 4/4: exit SELs/tiles NOT pinned in this trace — pin
   live with the overlay SEL read (4/7 RELOADs {1,3,6,15}; 4/6
   RELOADs {4,7}). Then continue at §F2 step 5.

## F4. Live input notes (from AGENTS.md, 2026-11-07)

- Emulator runs ~1fps after restarts: LONG holds (3.0s for A;
  0.5s for a single menu step, borderline). Verify every input with a
  screenshot/pc read.
- Console interaction PAUSES the emulator (press Pause once to resume)
  and often BOUNCES the game to another scene — reload the checkpoint
  via the File menu after.
- Check the diag file MTIME before trusting any RAM value; a frozen
  file = paused script, not game state (FLAG673 lesson, 2026-11-07).
- Do NOT use joypad.set (mGBA core; may crash EmuHawk).

---

# PART G — OPEN ITEMS (with the live probe that would settle each)

1. **SEL-11 physical trigger (tile vs NPC, exact position).** Handler
   is pinned (SEL 11 → `0x0808b679` → Hamha menu → arming cutscene),
   but no A11/B11 tile exists in the 4/4 base attr (`0x08326ed8`) or
   in any attr patch (`gp_n.py`/`gp_o.py` — patches only write SEL-7
   tiles and walls), and the 4/4 reclist (`0x080e289c`) contains only
   ent 22 sel 14 (verified as a pointer table with a single record +
   terminator; neighbouring tables in `0x080e2800`–`0x080e28a0` belong
   to other rooms). The trigger is therefore most likely an
   entity-driven X-press SEL (entity→SEL mapping lives in data not
   resolved by this trace — the roomdata at `0x0808c754` is a
   graphics/tilemap descriptor, not an entity→SEL table, and a raw
   u16-pair search for (ent, 11) found only coincidental hits).
   **Probe:** in 4/4 free roam, walk the room with the overlay SEL
   read; X-press each NPC and note which one reads SEL 11 and opens
   the 5-item menu. Prime candidates by PLACE frequency/position:
   ent 21 at (11,0) (placed in six fragments), ent 16 at (11,36),
   ent 20 at (5,9). Distinguish from SEL-12 (Broski) by the menu's
   item-1 target: SEL-11 item 1 plays the Barrette cutscene
   (pc → `0x0808b6a3`); SEL-12 item 1 plays Broski's intro
   (pc → `0x0808b8df`).
2. **FLAG13 live value.** Gates the direct route's first hop; no
   script writer; read 0 live on 2026-11-05 after the Lovedove
   prologue. **Probe:** read `0x03002171` mask `0x20` in 2/1 before
   travelling. If 0, the Lovedove lesson (2/20) is the upstream
   blocker — a separate trace/live task, not this one.
3. **FLAG11 / FLAG10 / FLAG12 live values.** Also native-set, no
   script writers. **Probe:** same pre-flight read (`0x03002171`
   masks 0x08/0x04/0x10). FLAG11==0 blocks both the 4/2→4/3 hop and
   the 4/7 detour; FLAG10==0 blocks only the 4/5→4/4 return (exit
   menu fallback exists).
4. **`var133` / `var135` / `var136` / `var56` live values.** All
   unknown in this save. **Probe:** pre-flight reads (§F1). The
   `var133>=2` + FLAG142==0 combination (if observed) needs the
   re-arm recovery in §E — report it rather than assuming.
5. **4/7 → 4/6 → 4/4 detour exit SELs/tiles.** RELOAD adjacency only
   (4/7→{1,3,6,15}, 4/6→{4,7}); the exit handlers were not decoded.
   Only needed if FLAG13==0.
6. **`var56=1` trigger (Sunny Peak).** Fragment `0x08065fec`
   (SETVAR `var56=1`) is JMP-reached from three sites in scene-2
   code; the room/SEL/menu that reaches it was not traced. It does
   not gate Gasp-P, but it is the first step of the Sandy Bay unlock
   chain (flag 67) — relevant if the unlock chain itself is ever
   re-examined.
7. **op 0x35 trailing 4 bytes.** The op is 15 bytes
   (`[src u32][dst u32][len u16][4 unknown bytes]`); the trailing
   bytes (0x01… for patch 1, 0x03… for patch 2) are unresolved. Does
   not affect any verdict here (the written cells were verified from
   the decompressed blobs + `len`).
8. **4/1 A4/A5 single cells.** (35,2) and (12,2) in the 4/1 attr are
   SEL-4/SEL-5 tiles whose handlers are menus/branches, not exits.
   Not on the Gasp-P route; noted only so they aren't mistaken for
   exits.

## What this does NOT do

- This trace does **not** propose flag injection as a substitute for
  learning Gasp-P. The word is learned in-game via the chain above,
  provided FLAG13 (or FLAG11 for the detour) is set.
- The `0x0804db78` pattern match is a data-table false positive, not
  a lesson site. There is exactly one real SETVAR `var118=72` site
  ROM-wide.
- The SEL-11 NPC/tile is **not** pinned — §G.1 is the one physical
  trigger this trace could not close statically. Everything upstream
  (menu, cutscene, lesson, entry check) and downstream (return exit)
  is pinned at the handler level.
- No live verification was done: FLAG142, `var133`, FLAG13/11/10/12
  were never read in the save. The pre-flight reads in §F1 are
  mandatory before travelling.
- If FLAG13==0 and FLAG11==0, this trace offers no static recovery:
  both flags are native-set with no script writer. That outcome, if
  observed live, is a project decision (Lovedove lesson first, or a
  user-approved flag decision), not a trace gap.

## Probe files

All in `~/workspace/hamtaro/`. Each is a standalone hamtools probe
(`from g11_lib import *` and/or `from g10_common import *`); run with
`python3 <probe>.py`.

| probe | what it established |
|---|---|
| `gp_a.py` | Lesson fragment linear decode; sole u32 ref (CALL `0x0808d224`); SETVAR var118=72 census (1 real + 1 table false positive); flag-142 arithmetic |
| `gp_b.py` | CALL verification; enclosing fragment walk-back; no interior refs |
| `gp_c.py` | Enclosing fragment start `0x0808ce87`; sole ref = BR `var133==1` |
| `gp_d.py` | (errored: `0x0808ce81` is not a command start — the ref is a BR operand, not a CALL; superseded by `gp_e.py`) |
| `gp_e.py` | Ref at `0x0808ce82` is the operand of `BR var133==1 -> 0x0808ce87` at `0x0808ce7c` |
| `gp_f.py` | Fragment `0x0808ce7c` refs (sole: 4/5 entry CALL); 4/5 entry + main loop decode |
| `gp_g.py` | `var133` SETVAR/BR censuses (4 writers); `var56` censuses; entry setup routines |
| `gp_h.py` | Scene-4 table (all 20 entries); `var133=1` arming fragment + TEXTs; `var133==2/3/4` entry paths |
| `gp_i.py` | Arming fragment TEXTs; arming MENU caller (SWITCH at `0x0808b688`); FLAG427 census; `var133==3` tail (`var133=4`, `var56=0`); `0x0808d8db` fragment |
| `gp_j.py` | Arming MENU fragment + refs; 4/4 entry + main loop; SWITCH targets (items 2–5); `0x0808d908`/`0x0808d933`; cutscene subroutine TEXTs (rescue dialogue) |
| `gp_k.py` | 4/4 main loop + SEL map; `var136==4`/`var135==3` entry targets; `var135`/`var136` censuses; words.json (10 = Lookie, 48 = Heyhoo, 72 = Gasp-P) |
| `gp_l.py` | op 0x06/0x07/0x35/0x20 scan in 4/4 + 4/5 ranges; 4/4 attr installer at `0x0808c0e5` |
| `gp_m.py` | (superseded by `gp_m2.py` — `linear` not in `g10_common`; still produced the 4/4 + 4/5 attr inventories) |
| `gp_m2.py` | op 0x35 raw-byte parse; FLAG293 sites (attempted); 4/4 setups; 4/4 reclist (first, wrong parse); 4/4 + 4/5 SEL→RELOAD maps |
| `gp_n.py` | 4/4 reclist as POINTER table (1 record: ent 22 sel 14); op-0x35 patch decompression (SEL-7 tiles); FLAG293 census |
| `gp_o.py` | Full attr installer chain; patch `0x0808c15d` (walls); `var135==1/0` setup branches |
| `gp_p.py` | Reclist table slots; 1-based index check (4/12 SEL-2 → RELOAD 9); SEL-12 item 1; SEL-10 handler; installer call sites; 4/5 SEL-1 handler |
| `gp_q.py` | op 0x20 raw bytes; 4/5 exit target (`FLAG10` → RELOAD 4); `var56=1/=2` + FLAG427 contexts; `var135==3` tail; scene-4 RELOAD census; 4/1–4/3 main loops |
| `gp_r.py` | Route SEL scan (4/3 pinned: SEL 2→4/4, SEL 3→4/7, SEL 4→4/2); pointer-table region dump; key TEXTs (Broski, SEL-10, var135 cutscene, var56=2 letter) |
| `gp_s.py` | 4/4 roomdata dump (graphics descriptor, no entity→SEL table); `var133==4` path; SEL-12 items 3/5; u16-pair search (no entity→SEL table found) |
| `gp_t.py` | DFS SEL→RELOAD maps (noisy — shared dispatchers; direct linear decodes used instead); FLAG10/FLAG11 writer censuses (none in code) |
| `gp_u.py` | op 0x07 locations in 4/1, 4/2, 4/3 ranges (attr blob pointers) |
| `gp_v.py` | FLAG13 writer census (**none in code** — 2 raw hits are data); FLAG13 readers; sole RELOAD-2 site in 4/1; FLAG6/10/11/12 writer censuses (none in code) |

## Key addresses (consolidated)

| address | meaning |
|---|---|
| `0x0808d580` | **Gasp-P lesson fragment** (BRFLAG flag142 skip) |
| `0x0808d595` | SETVAR var118=72 |
| `0x0808d224` | sole CALL of the lesson fragment |
| `0x0808ce87` | rescue cutscene (sets `var133=2`, `var56=3`, calls lesson) |
| `0x0808ce7c` | `BR var133==1 -> 0x0808ce87`; called only from 4/5 entry |
| `0x0808c7f0` | **4/5 (Sandy Bay pier) entry** |
| `0x0808b6a3` | arming cutscene (Barrette/tricked-by-Spat; sets `var133=1`, `var136=4`) |
| `0x0808b679` | **4/4 SEL-11 handler** (5-item menu; item 1 Hamha → arming) |
| `0x0808b721` | sole `SETVAR var133=1` site |
| `0x0808aa80` | **4/4 (Sandy Bay beach) entry** |
| `0x0808aaad` | 4/4 main loop (SWITCH n=14, SEL 1..14) |
| `0x0808c8b8` | `SETVAR var133=3` (4/5 entry, needs FLAG427) |
| `0x0808d266` | `var133==3` follow-up cutscene (sets `var133=4`, `var56=0`) |
| `0x0804fe0b` | sole `FLAG427=1` writer (Clubhouse) |
| `0x0808c0e5` | 4/4 attr installer (base `0x08326ed8` + SEL-7 patch) |
| `0x0808c754` | 4/4 roomdata |
| `0x03002181` / 0x40 | FLAG142 (Gasp-P) byte/mask |
| `0x02003A15` | VAR133 RAM (must be 1 on 4/5 entry) |
| `0x020039C8` | VAR56 RAM |
| `0x030021A5` / 0x08 | FLAG427 byte/mask |
| `0x03002171` / 0x20 | FLAG13 byte/mask (4/1→4/2 gate) |
| `0x03002171` / 0x08 | FLAG11 byte/mask (4/1→4/7, 4/2→4/3) |
| `0x03002171` / 0x04 | FLAG10 byte/mask (4/5→4/4 return) |
