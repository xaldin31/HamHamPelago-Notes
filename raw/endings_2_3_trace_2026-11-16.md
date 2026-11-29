# Endings 2 and 3 — static trace (2026-11-16)

Static-only trace of Hamtaro: Ham-Ham Heartbreak (GBA). No emulator, repo, or ROM
modification. Companion to `flag400_setsites_trace_2026-11-11.md` (Ending 1 /
FLAG400), which this file cites rather than re-deriving.

Method: `hamtools` (`g11_lib.py`: `linear`/`cmdset`/`decode`) plus probe scripts
`end23_a.py`–`end23_h.py` (outputs `/tmp/end23_a.txt`–`/tmp/end23_h.txt`).
File offset = GBA address − `0x08000000`. Flags: byte `0x03002170 + (flag>>3)`,
mask `1 << (flag & 7)`. Vars: byte-var array base `0x02003990` (`VARn = base+n`).

## Verdicts up front

**Ending 2 (FLAG401, byte `0x030021A2` bit 1) — the all-couples ending.**
Trigger: a world-map record routine at `0x080DC450` fires (entry is data-driven,
see §2.1); its only script-level gate is `FLAG440 == 0` (no dance in progress).
It plays a Boss welcome, a 20-routine all-couples celebration dance, and a
Harmony speech, then sets `FLAG401 = 1`, `FLAG448 = 1`, `var127 = 0`,
`var108 = 1`, `var15 = 1`, and LOADs scene 1 (Clubhouse). **Harmony teaches no
word in the routine** — the "will teach you a new Ham-Chat!" line is dialogue
only; there is no `var118` set and no "You learned [word]!" text anywhere in
the block. **Confidence: verified** for the sequence and the no-lesson finding;
**medium** for the exact record-firing condition (native dispatch, not
decodable from script — see open question 1).

**Ending 3 (FLAG402, byte `0x030021A2` bit 2) — the Hula dance-contest ending.**
Trigger: win the Hula dance contest in Sandy Bay 4/14 — reach `var141 = 7`
(A-Class win / "hula masters" title), then trigger the 4/14 fragment at
`0x08097BD7`. The fragment plays the victory celebration, teaches **Hamcheer**
(word 74) if not already learned, and sets `FLAG402 = 1`, then returns to the
4/14 room loop (free play continues). **There is no word-count gate**: the
"dictionary full" line plays unconditionally in the fragment, and no
learned-count check precedes `FLAG402 = 1`. **Confidence: verified** for the
trigger chain and the no-gate finding.

**The three endings are independent milestones, not a prerequisite chain.**
No ending's routine checks another ending's flag. Ending 1 = defeat Spat,
Ending 2 = save all couples, Ending 3 = win the dance contest. The debug
ladder's word counts (58 → 71 → 86) are cumulative "words you'd know by that
story stage" grants, not gates or single lessons. The shared post-game reward
is the Clubhouse performance menu (§4): each ending unlocks one more act
(Nightmare → Duet → Couples → Ham-Hams). None of the three endings has a
credits roll or title-screen return — all three are cutscenes followed by free
play.

---

## 1. Flags and setters (census)

| Flag | Byte / mask | SET = 1 sites | SET = 0 sites | Meaning |
|---|---|---|---|---|
| 400 | `0x030021A2` / `0x01` | 3 (debug `0x0804D98A`, real `0x080CA9F8`, dead `0x080530C9`) | 0 | Ending 1 (see FLAG400 trace) |
| 401 | `0x030021A2` / `0x02` | **2** (debug `0x0804D9E7`, real `0x080DC46C`) | **0** | Ending 2 reached |
| 402 | `0x030021A2` / `0x04` | **2** (debug `0x0804DA49`, real `0x08097A4E`) | **0** | Ending 3 reached |
| 440 | `0x030021A7` / `0x01` | 1 (`0x080DC483`) | 1 (`0x080DC49C`) | Transient "couples dance in progress" guard |
| 448 | `0x030021A8` / `0x01` | 1 (`0x080DC470`, End2 block) | 1 (`0x080510F1`, Clubhouse) | "Returning from Ending 2" marker |
| 450 | — | 1 (`0x080DB630`) | 0 | World-map dispatch active |
| 451 | — | 1 (in the "Nightmare" act, `0x0804FBD7`) | 1 (`0x0804FBE0`) | Transient "a dance is playing" |
| 686 | — | 24 sites | 36 sites | Transient "interaction in progress" (see §4.3) |

FLAG400/401/402 are never cleared by script (SET = 0 has 0 sites for all three
— verified for 401/402 in this trace, for 400 in the FLAG400 trace). They are
permanent completion markers.

---

## 2. Ending 2 (FLAG401)

### 2.1 Trigger — the record at `0x08467370`

The real setter is `FLAG401 = 1` at `0x080DC46C`, inside the block at
`0x080DC450` (a world-map routine, root 10.12 in the prior trace's terms).

**How the block is entered — this is the one genuinely unresolved piece.**
A full `cmdset` scan finds **0 branchers** to `0x080DC450`: no CALL, BR, BRFLAG,
or SWITCH in the ROM targets it. The *only* reference is a raw `u32` pointer:
the value `0x080DC450` is stored at ROM address `0x08467370`. That address
sits inside a table of 16-byte records at `0x08467340`:

| Record | Handler | Word +8 | Word +12 |
|---|---|---|---|
| 1 (`0x08467340`) | `0x0804D420` | `0x10201F20` | `0x13100D0A` |
| 2 (`0x08467350`) | `0x080D97B0` | `0x10201F20` | `0x13100D0A` |
| 3 (`0x08467360`) | `0x080DB63A` | `0x10202E2F` | `0x13100D0A` |
| 4 (`0x08467370`) | **`0x080DC450` (End2)** | `0x14202728` | `0x13100D0A` |
| 5 (`0x08467380`) | `0x080DF2E0` | `0x10201F20` | `0x13100D0A` |
| 6 (`0x08467390`) | `0x0804D420` | `0x10201F20` | `0x13100D0A` |

Record 3's handler (`0x080DB63A`) is the second command of the world-map
dispatch entry (`0x080DB630`: `FLAG450 = 1`, NATIVE, CALL `0x080DC1DD`, CALL
`0x080DC215`, `SEL = VAR98`, SWITCH n=20); record 2's handler (`0x080D97B0`)
is a dance medley (∼15 CALLs to dance routines, three op 0x23, `FLAG1 = 1`,
RELOAD 3); record 5's handler (`0x080DF2E0`) is a sprite-placement cutscene.
So the table is a **world-map / performance record table**, and the End2 block
is its record 4, dispatched by **native code** — a scan of all 230 op 0x20
(RECORDS) commands found no `recl_src` in `0x08467000–0x08468000`, and no
command anywhere carries the table address as a `u32` operand. The record's
data words (`0x14202728`, `0x13100D0A`) presumably encode the firing condition
(tile/position or state), but that encoding is not decodable from script.

**What the script itself gates:** only `FLAG440`. The block opens with
`BRFLAG flag440 sense=1 → 0x080DF1BD` — if a couples dance is already in
progress, skip to the dance fragment at `0x080DF1BD` (an animation fragment
ending with `JMP 0x080DC48D`, rejoining the guard subroutine). There is **no
check of FLAG400 (Ending 1), no couple-count check, and no word-count check**
anywhere in the block. The in-game meaning ("all couples saved") comes from
the dialogue (§2.2) and the debug ladder, not from a check in the setter
routine — so whether the native record dispatch requires all 12 couples (and
whether it requires FLAG400) is **not determined** (open question 1).

The world-map dispatch itself (`0x080DB630`) is a separate path: it sets
`FLAG450 = 1`, runs NATIVE `0x0803C5E1`, CALLs `0x080DC1DD` (resets
var96–var105, var34/35, var41) and `0x080DC215` (animation/setup, checks
`FLAG450`), then `SEL = VAR98` and SWITCH n=20. `VAR98` is the world-map
subscene selector; SEL = 12 → handler `0x080DBE97` (sets var99 = 1, NATIVE,
wait-loop while var98 == 12). The End2 block is **not** one of this SWITCH's
targets — it is reached only through the record table above.

### 2.2 Sequence — the block at `0x080DC450`

1. `BRFLAG flag440 sense=1 → 0x080DF1BD` (skip if a dance is already running).
2. `CALL 0x080DC482` — the guard subroutine: `FLAG440 = 1`, NATIVE
   `0x0803D289`, op `0x18`, NATIVE `0x0803D321`, `FLAG440 = 0`, RET. A
   transient re-entrancy guard around the celebration (FLAG440 is set for the
   duration of the cutscene only; its only setter/clearer are the two sites
   inside this subroutine, and its only reader is the block's opening BRFLAG).
3. `CALL 0x080DC4E5` — Boss welcome. Sets `var40 = 12`, then dialogue:
   "Ah… Welcome! What's new, you two?!" / "Well now, it looks like the
   [f1 03] is filled to the brim!" / "Oh, really?" / "Tee hee hee…"
4. `CALL 0x080DC6DA` — the celebration. Sets `FLAG22 = 1`, then 20 CALLs in
   sequence (`0x080DC764`, `0x080DC990`, `0x080DCB47`, `0x080DCD5B`,
   `0x080DCEC5`, `0x080DD0B7`, `0x080DD2E9`, `0x080DD4D1`, `0x080DD74A`,
   `0x080DDABA`, `0x080DDCFE`, `0x080DDEC1`, `0x080DE048`, `0x080DE2A1`,
   `0x080DE4A5`, `0x080DE65E`, `0x080DE81C`, `0x080DE97E`, `0x080DEB6A`,
   `0x080DEDB6`). Four were decoded in full (`0x080DC764`, `0x080DC990`,
   `0x080DDABA`, `0x080DEDB6`); all share one shape — op `0x17`, NATIVE
   `0x0804A4C5`, OP06, a run of OP35 tile installs, op `0x2C` pairs and
   op `0x15`/`0x14` movement pairs — i.e. **20 parallel character-animation
   routines: the all-couples celebration dance**. (Which character each routine
   animates was not decoded — open question 6.) The same celebration list is
   also called from `0x080DF231` (a second caller of `0x080DC6DA`).
   A shared animation helper, `CALL 0x080DC546` (same op-shape), is used by
   the Harmony routine below.
5. `CALL 0x080DEF46` — Harmony. Dialogue: "Just one itty-bitty couple left to
   go!♡" / "One couple? But, I don't remember any other…" / "Tee hee!♡ They
   just happen to be standing in this very room!♡" / "You two got rid of that
   rascal, Spat, and saved all the couples. You, standing right here, appear
   very much in [word 05 = Smoochie].♡" / "Ooooh! When you say it like that,
   I get… embarrassed!♡" / CALL `0x080DF10C` / "OK, then… You've continued to
   grow closer, so, I the all-lovey Harmony, will teach you a new
   Ham-Chat!♡"
6. `CALL 0x080DF10C` — the "teach" routine (decoded in full): sprite
   placement (`SETWORDVAR var34 = 144`, `var35 = 96`, `var36 = 184`,
   `var37 = 96`; `SETVAR var225 = 2`, `var226 = 2`), CALL `0x084ACBB5`,
   NATIVE `0x0804C1F5`, CALL `0x084AABE4`, `SETVAR var121 = 20`, op `0x13`,
   `FLAG258 = 1`, op `0x0B`, CALL `0x080D0FB0`, CALL `0x080DC546` (the shared
   animation helper), op `0x0F` ×2, op `0x3E`, CALL `0x084AA1EF`,
   `FLAG234 = 0`, `FLAG258 = 0`, NATIVE `0x0804C1F5`, CALL `0x084AAC6F`,
   op `0x3B`, op `0x0F`, CALL `0x084B1C32`, then TEXT: "Together, you passed
   test after test to save love all over the land! You're an example for
   everyone!" — **and no word lesson**: no `SETVAR var118`, no "You learned
   [word]!" text, no word-flag set anywhere in the routine. The "will teach
   you a new Ham-Chat!" line is dialogue only as far as script is concerned
   (a native inside the routine could in principle grant a word, but no
   script-level lesson exists — open question 2).
7. The setter itself (`0x080DC46C` region): `FLAG401 = 1`, `FLAG448 = 1`,
   `SETVAR var127 = 0`, `var108 = 1`, `var15 = 1`, then `LOAD scene 1`
   (Clubhouse).

**`var127` — the story-chapter variable.** SETVAR sites: 0@`0x08063A5D`,
2@`0x08063D19`, 0@`0x08082956`, 3@`0x080833AC`, 4@`0x08098E59`,
0@`0x08099807`, 5@`0x080B1124`, 0@`0x080B1476`, 6@`0x080C16B3`,
0@`0x080C20FA`, 0@`0x080C82CB`, 7@`0x080C8499`, 7@`0x080C9E1F`,
0@`0x080CB288`, 0@`0x080CC7FE`, 0@`0x080DC474` (End2), 8@`0x0836F914`.
BR readers test `var127 == 2/3/4/5/6/7` and `var127 >= 1` in rooms across
every scene. Reading: 0 = Clubhouse/free play, 1–7 = the area chapters,
8 = post-game. Ending 2 resetting it to 0 means "story complete, back to
chapter 0". **Confidence: high** (the setter/reader pattern is consistent
across all scenes).

### 2.3 Effects — FLAG401 readers (BRFLAG census, 4 readers)

| Reader | Sense → target | What it does |
|---|---|---|
| `0x0804FB43` | sense=0 → `0x0804FB6C` | Clubhouse performance-menu chain: FLAG401 selects menu B (§4) |
| `0x0805008C` | sense=1 → `0x0805011D` | NPC dialogue: "Hey! Hey, um… You think Harmony's gonna be around for while? Huh? Do you? He, he…" |
| `0x080507AE` | sense=1 → `0x0805266D` | NPC dialogue (also gated on FLAG130): "By the way, the peak is full of secrets. Be sure to look all over… Look everywhere… Zzz…" |
| `0x08052BB9` | sense=1 → `0x08052D51` | Boss, Clubhouse 1/2 room: "Hamhaaa. It's so comfortable here, isn't it?♡ Tee hee hee!♡" |

So Ending 2's in-game effects are: the Clubhouse menu gains the "Couples" act,
and three NPC lines change. No area opens or closes, no new room dressing was
found in script.

### 2.4 Post-Ending-2 return (FLAG448)

On LOADing scene 1 (Clubhouse) after the celebration, the Clubhouse checks
FLAG448 at `0x080510E9` (`BRFLAG flag448 sense=0 → 0x080510FA`): if set, it
clears it (`FLAG448 = 0` at `0x080510F1`) and JMPs `0x0805123D`. The
continuation at `0x0805124E` is generic room-entry code (op `0x0A`, `0x3A`,
`0x11`, `BRFLAG flag16`, `SETWORDVAR var34 = 200` / `var35 = 112`, CALL
`0x080519B0`, …) — no word lesson, no special dressing decoded. **Free play
continues in the Clubhouse; there is no credits roll and no title-screen
return.** FLAG448's only setter is the End2 block and its only clearer is
this Clubhouse return, so it is purely a "just came back from Ending 2"
marker. **Confidence: verified** for the flag flow; **medium** that the
return has no further scripted content (the continuation was only partially
decoded).

---

## 3. Ending 3 (FLAG402)

### 3.1 Trigger — the Hula dance contest (`var141`)

The real setter is `FLAG402 = 1` at `0x08097A4E`, inside the Sandy Bay 4/14
fragment at `0x08097830`. The trigger is a **dance-progress variable,
`var141`** (byte `0x02003A1D`), advanced through the Hula dance contest in
Sandy Bay:

| var141 | Set at | Context (decoded text) |
|---|---|---|
| 1 | `0x080980AE` | Entered the contest: "[callback 12]Is this your first hula dance contest, my friends? Make sure to stand in front of the mirror to check your steps!" then "Your dance is ready?" + a 2-item menu [7, 8] |
| 2 | `0x0809815B` | C Class: "You're participating in the C Class. It's for novices. That'll be one [f6 01], please!" (entry fee) |
| 3 | `0x08096194` | B Class stage |
| 4 | `0x08098181` | B Class stage |
| 5 | `0x08096263` | A Class: "…compete in the A Class!" / "Only the best move on!" |
| 6 | `0x080981A7` | A Class stage |
| 7 | `0x08096338` | **Won the A Class / hula masters:** "[callback 08]claim your title as the hula masters!" then "All right, then! Congratulations! Let's meet again reeeaaal sooooon!" + `FLAG685 = 1` + RELOAD 14 |
| 8 | `0x08097BDD` | Ending 3 celebration done (in the `0x08097BD7` fragment) |

(`var141 = 123` at `0x082EDA35` and `= 31` at `0x0831AD98` are out-of-context
reuses in other scenes, not part of this chain. The class labels for var141 =
3, 4, 6 are **inferred from the numeric order** — only 1, 2, 5, and 7 have
decoded dialogue; 3/4 sit between C Class (2) and A Class (5), and 6 sits
between A Class (5) and the masters title (7). **Labelled assumption.**)

The 4/14 room-entry dispatch routes on `var141` (at `0x08097B90`):
`BR var141 == 3 → 0x08097BBB`; `BR var141 == 5 → 0x08097BC6`;
`BR var141 == 7 → 0x08097BD7`; and earlier, `BR var141 >= 8 → 0x08097C16`
(the post-ending path). The room entry also checks `var52` first
(`BR var52 == 0 → 0x08097A57` at `0x0809738A` — first visit: Pashmina
dancing dialogue, sets `var52 = 1`) and `FLAG686`
(`BRFLAG flag686 sense=1 → 0x08097B3C` at `0x08097394` — the interaction-resume
fragment: `FLAG1 = 1`, op `0x3B` ×3, `FLAG686 = 0`, `BRFLAG flag685`,
CALL `0x084B7393`, TEXT "[callback 13]Oh! Too bad…").

So the trigger chain is: **enter the contest → win C Class → win B Class →
win A Class (`var141 = 7`) → trigger the 4/14 fragment at `0x08097BD7`**.
The fragment opens "I always thought that you two could be the new
champions!… Anyway, congrats!" then sets `var141 = 8` and hits the one-shot
gate at `0x08097BF0`: `BRFLAG flag402 sense=0 → 0x08097830` (run the
celebration if Ending 3 not yet reached); if FLAG402 is already set, `JMP
0x08097C0C` (CALL `0x08098955`, the shared dance helper — the post-ending
path). **Confidence: verified** for the whole chain.

### 3.2 Sequence — the fragment at `0x08097830`

1. "You guys!! You did this!" → a dance loop (`var105 < 2`) → "Hey, hey! You
   did it! Winning the dance competition is no easy task!" → Harmony text →
   "Oh! Ohhh… Heh heh! Actually, I just learned this one myself!" →
   "Are you ready?"
2. **The word lesson — only if not already learned:** `BRFLAG flag144
   sense=1 → 0x0809792E` (skip if Hamcheer already known); otherwise
   `FLAG233 = 1`, CALL `0x084AADF7`, `SETVAR var118 = 74` → **Hamcheer**
   (word 74, flag 144 — confirmed from `words.json`), TEXT "You learned
   [word]!". (The lesson-flag pattern is the standard one: `var118 = word_id`,
   flag = `word_id + 0x46`.)
3. op `0x23` at `0x08097926` — a record-evaluator command, 5 bytes
   (`23 f2 74 05 08`, stream words `0x74f2` / `0x0805`). Its exact effect is
   **undetermined** (evaluator opcode 0xA, type 3, index 242 — not decoded),
   but it **does not branch**: execution falls through to the next command,
   so it cannot gate what follows. (Open question 3.)
4. TEXT "Heyyy! ♪ Look at you! Your Ham-Ham Dictionary is full of Ham-Chats!"
   → "You've got all the Ham-Chats you can, so… so next… I guess you should
   master the dance moves!" → "The dance moves are great, but… I want to
   make some unique accessories!" → "Wow! Look how much you still can do! Do
   it all!" → "Do you think we should go back to the Clubhouse now?" →
   "Oh! By the way… Any idea how long Harmony will stay…" → "Oh, does it
   really matter if anything happens between us? Anyway, see you later!"
5. Animation waits: op `0x3c` at `0x08097950`, `0x080979BA`, `0x08097A32`.
   Per `kb/event_scripts.md`, op `0x3c` is "u8 entity, ptr animation, ptr
   target; branch if current animation pointer matches" (handler
   `0x080037d8`, 10 bytes). In each case the target is the OP05 yield
   immediately before it (`0x0809794F`, `0x080979B9`, `0x08097A31` — all
   confirmed command starts), i.e. **these are per-frame spin-waits for a
   dance animation to finish**, exactly like the 6/12 wait loop
   (OP05 + op `0x3c` back-branch). They do **not** divert the flow and do
   **not** gate `FLAG402`.
6. Mid-celebration, `CALL 0x080E0D48` at `0x0809796D` — the "Ham-Hams" dance
   routine (the same routine the Clubhouse menu's 4th act calls, §4).
7. `CALL 0x08098955` (twice, at `0x08097A40` and `0x08097A49`) — the shared
   dance helper: `CALL 0x0809895F`; `JMP 0x08098989`. It has 11 callers, all
   in 4/14.
8. **`FLAG402 = 1` at `0x08097A4E`**, then `JMP 0x0809739C` — the 4/14 room
   main loop. **Free play continues in place; there is no LOAD, no credits
   roll, and no title-screen return.**

**No word-count gate — verified.** The only conditions on the path to
`FLAG402 = 1` are `var141 == 7` (room-entry dispatch) and `FLAG402 == 0`
(the one-shot gate). The "dictionary full" text plays **unconditionally** in
the fragment: both the FLAG144-set path (lesson skipped) and the FLAG144-clear
path (lesson taught) fall through to it. No learned-count check exists
anywhere in the fragment or its entry dispatch. Ending 3 is therefore the
"dance-master" ending, not a "learn all 86 words" ending — the dance contest
is late-game content where a player would typically have all words, and the
debug ladder's "End 3 grants all 86 words" is a shortcut grant, not a gate.
**Confidence: verified.**

### 3.3 Effects — FLAG402 readers (BRFLAG census, 2 readers)

| Reader | Sense → target | What it does |
|---|---|---|
| `0x0804FB1A` | sense=0 → `0x0804FB43` | Clubhouse performance-menu chain: FLAG402 selects menu A (§4) |
| `0x08097BF0` | sense=0 → `0x08097830` | The 4/14 one-shot gate (this ending's own trigger) |

So Ending 3's in-game effects are: the Clubhouse menu gains the "Ham-Hams"
act, and the 4/14 fragment becomes one-shot (later visits take the
post-ending path at `0x08097C0C`). No area opens or closes.

`var52` (Sandy Bay dance-quest stage) for context: 1@`0x08097B32` (4/14),
2@`0x08097F9A`, 3@`0x08093474`, 4@`0x08092A4F`, 5@`0x08091FEC`,
6@`0x080951C4`, 221@`0x083307D6`; quest DONE = `FLAG306 = 1`. It is the
broader Sandy Bay dance quest; `var141` is the contest-class counter inside
it.

---

## 4. The shared post-game reward: the Clubhouse performance menu

The main effect common to all three endings is a menu in the **Clubhouse 1/1
room** (block at `0x0804FB0F`: CALL `0x084AED00`, OP45, then the flag chain).
Its items are text-table entries 231–235:

- 231 = "Nightmare", 232 = "Duet", 233 = "Couples", 234 = "Ham-Hams",
  235 = "?????" (a locked slot).

Four menus, selected by ending state (the flag chain at `0x0804FB1A` /
`0x0804FB43` / `0x0804FB6C`):

| State | Menu address | Items | Working acts |
|---|---|---|---|
| No endings (400/401/402 all 0) | `0x0804FB95` | [Nightmare, ?????, ?????, ?????] | Nightmare only |
| Ending 1 only (FLAG400) | `0x0804FB74` | [Nightmare, Duet, ?????, ?????] | Nightmare, Duet |
| Ending 2 (FLAG401, not 402) | `0x0804FB4B` | [Nightmare, Duet, Couples, ?????] | + Couples |
| Ending 3 (FLAG402) | `0x0804FB22` | [Nightmare, Duet, Couples, Ham-Hams] | + Ham-Hams |

Each menu SWITCHes to the same four targets; a "?????" slot targets
`0x0804FC8C` (`JMP 0x0804EF8E` — back to the room loop, i.e. a no-op). So
**each ending unlocks exactly one more act**: Ending 1 → Duet, Ending 2 →
Couples, Ending 3 → Ham-Hams. (Nightmare is available with no ending at all.)

The four acts share a wrapper (CALL `0x084AA03A`, NATIVE `0x0804A8C5`,
\<act routine\>, NATIVE `0x0804A915`, `JMP 0x0804FC7E`):

| Act | Target | Routine |
|---|---|---|
| Nightmare | `0x0804FBC7` | `FLAG451 = 1`, CALL `0x080D9794` (NATIVE `0x0803C029`, op `0x0B`, op `0x18`, NATIVE `0x0803C0C1`, RET), `FLAG451 = 0` |
| Duet | `0x0804FC03` | CALL `0x080DB630` — the world-map dispatch entry (see §2.1). **Quirk:** the Duet act hands control to the world-map dispatch; whether the duet is staged on the world map or the dispatch doubles as the dance's scene driver is undetermined (open question 5). |
| Couples | `0x0804FC33` | CALL `0x080DC483` — the FLAG440 guard subroutine, i.e. the couples-dance natives (`0x0803D289` / `0x0803D321`), the same natives the Ending 2 celebration uses |
| Ham-Hams | `0x0804FC63` | CALL `0x080E0D48` (NATIVE `0x0803FA45`, op `0x18`, NATIVE `0x0803FADD`, RET) — the same routine played inside the Ending 3 celebration itself (`0x0809796D`), which confirms it is a dance/performance routine |

`FLAG451` ("a dance is playing") is set around the Nightmare act and is also
checked by the dance-medley routine `0x080D97B0` at `0x080D97D3`
(`BRFLAG flag451 sense=1 → 0x080D979A`).

**Interpretation (medium confidence):** this is a Clubhouse dance/performance
menu — four dances, one unlocked per ending. The names, the Clubhouse
location, the shared start/end natives, and the fact that the "Ham-Hams"
routine is literally played during the Ending 3 celebration all support it;
the natives themselves were not decoded. The menu's own trigger (which NPC
or action opens the `0x0804FB0F` block) was **not traced** (open question 4).

### 4.3 FLAG686 — resolved: not an ending flag

FLAG686 has 24 SET = 1 sites, 36 SET = 0 sites, and 68 BRFLAG readers (mostly
sense = 1), scattered across every scene — including at the head of all four
Clubhouse menu targets (`0x0804FBB6`, `0x0804FBEE`, `0x0804FC1E`,
`0x0804FC4E`: `BRFLAG flag686 sense=1 → …`, skipping the act if set) and in
the 4/14 entry (`0x08097394`). That set/clear/read pattern is a **transient
"interaction in progress" flag** (set while a cutscene/dialogue runs, cleared
when it ends), not an ending flag. It gates *when* menu acts and room
fragments may run, not *whether* the endings happened. **Confidence: high.**

---

## 5. How the three endings relate

| Ending | Flag | Trigger (in-game) | Setter | Post-state |
|---|---|---|---|---|
| 1 | FLAG400 | Defeat Spat (final fight, Spat Tower 7/3; VAR209 = 3) | `0x080CA9F8` (7/3 epilogue; var209 = 4, var207 = 5) | Free play; post-game 7/7 room, Boss's board → Hamtast, Hamour (see FLAG400 trace) |
| 2 | FLAG401 | All couples saved (world-map record `0x080DC450`; script gate only FLAG440 == 0) | `0x080DC46C` | Celebration, then LOAD Clubhouse (FLAG448 return); free play |
| 3 | FLAG402 | Win the Hula dance contest (`var141 = 7`) | `0x08097A4E` (4/14) | Free play in 4/14, in place |

**Order and prerequisites.** No ending's routine checks another ending's
flag — the three are **independent in code**. In vanilla story terms they are
roughly sequential (the Ending 2 dialogue assumes Spat is already gone: "You
two got rid of that rascal, Spat, and saved all the couples"), and the dance
contest is late-game content, but nothing in script enforces an order:
Ending 3's fragment checks neither FLAG400 nor FLAG401, and Ending 2's block
checks neither FLAG400 nor FLAG402. A player could in principle trigger
Ending 3 before Ending 1. **Confidence: verified** for the absence of
cross-checks; **medium** that Ending 2's native record dispatch does not
itself require FLAG400 (see open question 1).

**The debug ladder's word counts (58 → 71 → 86).** The debug "Area Clear"
menu grants words cumulatively: End 1 → 58 words + FLAG400, End 2 → 71 words
+ FLAG401, End 3 → all 86 words + FLAG402. These are **"words you'd typically
know by that story stage" grants, not gates and not single lessons**: Ending 2
teaches no word at all in script (§2.2), and Ending 3 teaches exactly one
(Hamcheer, word 74) and only if not already learned (§3.2). The +13
(58 → 71) and +15 (71 → 86) are the words a player learns along the way
between those milestones. The counts therefore imply the *intended* play
order (Spat → couples → dance contest / dictionary completion) without
enforcing it. **Confidence: high.**

**Ending vs post-game state.** None of the three endings has a credits roll
or a title-screen return in script. Ending 1 sets its flag in the 7/3
epilogue and play continues (post-game 7/7 room, Boss's board, Hamour).
Ending 2 ends with a LOAD of the Clubhouse and the FLAG448 return, then the
room loop. Ending 3 ends with a JMP back to the 4/14 room loop. All three are
cutscenes followed by free play; the permanent record is the flag, and the
visible post-game content is the Clubhouse performance menu (§4) plus the
changed NPC lines (§2.3). The debug shortcuts likewise LOAD the world map
(free play), consistent with this.

---

## 6. What could not be determined (and why)

1. **Ending 2's record-firing condition.** The block is entered only through
   the 16-byte record at `0x08467370`; the dispatcher is native (no script
   RECORDS op references the table), and the record's data words
   (`0x14202728`, `0x13100D0A`) are not decodable from script. In particular
   it is unknown whether the dispatch requires all 12 couples reunited,
   requires FLAG400, or fires on a world-map tile/position. **Probe B below
   is the way to settle it.**
2. **Whether Ending 2 teaches a word via a native.** The Harmony routine
   (`0x080DF10C`) contains no script-level lesson, but it calls six natives
   (`0x084ACBB5`, `0x084AABE4`, `0x084AA1EF`, `0x084AAC6F`, `0x084B1C32`,
   `0x084AAD5B`); a word grant inside one of them was not ruled out.
   A before/after learned-count read (probe D) settles it.
3. **The op 0x23 stream at `0x08097926`** (`23 f2 74 05 08`; words `0x74f2` /
   `0x0805`). Evaluator opcode 0xA, type 3, index 242 — not decoded. It does
   not branch, so it cannot affect the FLAG402 outcome; its side effect (if
   any) is unknown.
4. **The Clubhouse menu's own trigger.** Which NPC/action opens the
   `0x0804FB0F` block was not traced; only the flag chain and the four menus
   were decoded.
5. **The "Duet" act's staging.** It CALLs the world-map dispatch
   (`0x080DB630`) rather than a dance routine; why is undetermined.
6. **The 20 celebration routines' character mapping.** All 20 CALLs in
   `0x080DC6DA` share one animation shape; which hamster each animates was
   not decoded.
7. **The dance-contest class requirements.** Whether advancing C → B → A
   class requires specific dance-move words (or only winning the minigame)
   was not traced; the `var141` setters' surrounding rooms were only
   partially decoded.

## 7. Live-probe recipe (do not execute here)

One-shot Lua reads (new filename per run; BizHawk reuses Lua state).
Flag bytes: FLAG400/401/402 = `0x030021A2` masks `0x01`/`0x02`/`0x04`;
FLAG440 = `0x030021A7` mask `0x01`; FLAG448 = `0x030021A8` mask `0x01`;
FLAG144 (Hamcheer) = `0x03002182` mask `0x01`. Vars (base `0x02003990`):
`var141 = 0x02003A1D`, `var127 = 0x02003A0F`, `var98 = 0x020039F2`,
`var108 = 0x020039FC`, `var15 = 0x0200399F`. `learned_count = 0x03003DB0`.

- **Probe A (Ending 3):** from a save with `var141 = 7` (or play the contest
  to the A-Class win), enter Sandy Bay 4/14. Expect: the `0x08097BD7`
  fragment, `var141` 7 → 8, Hamcheer learned if FLAG144 was clear,
  `FLAG402` 0 → 1, then free play in 4/14. Also confirm no word-count
  dependence by repeating with fewer than 86 words learned (FLAG402 should
  still set).
- **Probe B (Ending 2):** from a save with all 12 couples reunited, enter
  the world map (scene 10). Watch for pc `0x080DC450` and `FLAG401` 0 → 1.
  Log the player position (entity array, player index `0x03002BFC`) at the
  moment it fires, and repeat from different world-map tiles if it does not
  fire, to pin down the record's trigger. Also test with FLAG400 clear to
  check whether Ending 2 requires Ending 1.
- **Probe C (Clubhouse menu):** in Clubhouse 1/1, with each ending-flag
  combination (none / 400 / 401 / 402), open the performance menu and record
  which acts are offered; select each act and confirm it plays (watch for
  the act routines: `0x080D9794`, `0x080DB630`, `0x080DC483`, `0x080E0D48`).
- **Probe D (Ending 2 word grant):** record `learned_count` (`0x03003DB0`)
  immediately before and after the Ending 2 celebration; a change would
  mean a native in `0x080DF10C` grants a word (see open question 2).
