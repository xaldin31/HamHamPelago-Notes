# Boo Manor — Static Ghidra Pass (Scene 5)

**Date:** 2026-11-05 · **Scope:** static only. No emulator, no BizHawk, no live game state touched. Nothing written to the repo.
**ROM:** `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba` (HAMUTARO3)
**Scripts:** `~/workspace/hamtaro/g6_a.py`, `g6_b.py`, `g6_d.py`, `g6_e.py`, `g6_f.py`, `g6_g.py`, `g6_h.py`, `g6_i.py`, `g6_j.py`
(no `g6_c.py` was written) · **Outputs:** `/tmp/g6a.txt`, `/tmp/g6b.txt`, `/tmp/g6d.txt`, `/tmp/g6e.txt`, `/tmp/g6f.txt`, `/tmp/g6g.txt`, `/tmp/g6h.txt`, `/tmp/g6i.txt`, `/tmp/g6j.txt` · **Text dump:** `/tmp/boo_text/` (3599 streams, 521 scene-5 streams)
**Method:** Ghidra 12.1 + PyGhidra under `~/workspace/tools/`, hamtools `events.walk(data)`; selective make-func only, never full auto-analysis, never Gradle.

**Conventions:** `N/M` = scene/subscene; `VARnn` = byte var nn (`0x02003990 + nn`) unless marked wordVAR; `FLAGnn` = script flag nn (`0x03002170 + (nn>>3)`, bit `nn&7`); `VAR79` = award selector = byte var **121** (`0x02003a09`); `VAR118` = pending learned word; learn flag for word id N is N+70. Opcodes: `0x0d` RELOAD, `0x0e` LOAD scene, `0x46` set flag, `0x1e` CALL, `0x1d` SWITCH, `0x24` MENU, `0x41` tile/NPC selector → VAR96, `0x33` flag branch, `0x30/0x31/0x32` var branch, `0x50` random var. Area flags: 64 Clubhouse, 65 Sunny, 66 Fun, 67 Sandy, 68 Boo, 69 Wild, 70 Spat. Pending flags 384–391 promote to area flags 64–70 (388→68 Boo, 389→69 Wild).

## 0. Summary verdicts

| Item | Verdict | Mechanism / flag |
|---|---|---|
| Couple 11 Go-P / Closet Girl (sel 15, 5/3) | No clean resolution flag — selector + loves only | Entry cutscene gated FLAG676=1 (VAR40==7, arrived from 5/7) AND VAR148==2 (5/7 quiz top tier); VAR79=15 at `0x0809c004` |
| Couple 10 Strong Couple (sel 12, 5/14) | No clean resolution flag — selector + loves only | NPC/menu, VAR151 stage machine; Libert-T (word 65) menu item → award cutscene; VAR79=12 at `0x080a2ae7`. FLAG356 is stage-2 only |
| Couple 12 Howdy / Dexter (sel 14, 5/16) | No clean resolution flag — selector + loves only | NPC/menu, Jamout (word 76) on the piano; requires FLAG327=1 (Moonlight won) AND VAR158==4; VAR79=14 at `0x080a52da` |
| Moonlight (582, event) | **RESOLVABLE — FLAG327** (needs user decision, same class as FLAG312/FLAG326) | Single-write at `0x080aef95`, never cleared, set by the 5/31 piano-quiz win (4/4 correct) immediately before the Ham-Jam grant |
| Five Rocks (583, gift) | Unresolvable independently | 5× type-9 rocks granted inside the FLAG389 cutscene (`0x080ad946`–`0x080ad95b`); no separate flag; FLAG389 already means Wild Woods unlocked |
| Coffin Acorn (584, item) | Unresolvable | Only acorn grant in scene 5 is a random tier (VAR427==0) of the 5/16 rose-sniff prize; no flag; repeatable per entry |
| Rose Seeds (585, item) | Unresolvable | Hif-hif sniff grants (5/16 sel-6 prize / sel-9 random 3–5 seeds); no flag; random count; repeatable per entry. The note's "Tack-Q the roses" is wrong — Tack-Q handlers grant nothing |
| Closet Game Seeds (586, item) | Unresolvable | 5/7 dresser quiz, 5-seed prize is tier 1 of a 7-tier drawer-content dispatch (VAR164–167/169); no flag; drawer-content mechanism not established statically |
| Rug Seeds (587, item) | Unresolvable | 5/23 rug event grants 20 seeds; FLAG695 is set at the grant but has 13 writes (shared) — fails the quality bar |
| Mirror Ghost Rematch Seeds (588, event) | Unresolvable | 5/33 Tack-Q prize, 20 seeds on the VAR450==1 branch; VAR450 is a shared minigame counter, not a flag |
| Cave Rock Pile (589, item) | Unresolvable (rock no-op) | No AddRock/AddRocks site matches a cave / first-floor-stairs interaction; rock grants have no per-site flag |

One new user decision is needed (FLAG327 for Moonlight). No couple in Boo Manor has a clean resolution flag.

## 1. Award triggers

### 1.1 Couple 11 — Go-P / Closet Girl, sel 15, 5/3

**Trigger: entry cutscene** (not a main-loop menu). Full path:

1. Room entry runs setup sub `0x0809c3ca`. Inside it, `0x0809c490`: `BR byteVAR40==7 -> 0x0809c49f`, where **FLAG676=1** is set. VAR40 is the previous-room stamp (each room writes its own number into VAR40 at entry; 5/31 writes 31 at `0x080ae6cf`, 5/33 writes 33 at `0x080b0467`), so VAR40==7 means **the player arrived from 5/7**. The setup then calls `0x0809c3ca` again at the award tail and stamps VAR40=3 (`0x0809c4e2`). Entry then branches `BRFLAG flag676 sense=1 -> 0x0809bde1` (the cutscene).
2. Cutscene `0x0809bde1` branches on **VAR148**:
   - `VAR148==2 -> 0x0809be97` → falls through at `0x0809bf62` into the award dialogue (texts `0x08491600` "I have no idea… What could have happened…?", `0x0849162d`, `0x08491646`, `0x084916b3`, `0x084916bd`), prelude `CALL 0x084aabe4` at `0x0809bfff`, **VAR79=15 at `0x0809c004`**, `FLAG258=1`, award routine `CALL 0x080d0fb0` at `0x0809c01e`, `VAR41=3`.
   - `VAR148>=3 -> 0x0809be43` → repeat text `0x084915bb`, back to the main loop (already awarded).
   - `VAR148` 0/1 (fall-through `0x0809be23`–`0x0809be43`) → same repeat text `0x084915bb`, back to the loop — **no award**.
3. Award tail: Dingding lesson coupled immediately after (see §4), then `VAR148=3` at `0x0809c156`, `VAR159=4` at `0x0809c15a`, **FLAG677=1 at `0x0809c15e`**.

**VAR148 — the Go-P chain stage var (whole-ROM writers, exactly 3):**

| Value | Site | Room / meaning |
|---|---|---|
| 1 | `0x080b04d9` | 5/33, set with the Silver Card (FLAG185) |
| 2 | `0x0809ea66` | 5/7, dresser-quiz top tier (see §3.5) |
| 3 | `0x0809c156` | 5/3, award tail |

So the chain is: 5/33 Silver Card → 5/7 dresser quiz tier 6 → re-enter 5/3 from 5/7 → award. The 5/7 quiz host recognises stage 1: at `0x0809ebf4`, `BR byteVAR148==1 -> 0x0809ec1c` (text `0x08491e46`, the Silver-Card-holder line).

**Resolution flag: NONE.** FLAG677 has 6 writes ROM-wide (3 set, 3 clear); FLAG676 has 12 writes; FLAG258 is shared (65 writes). Selector + loves increment only.

### 1.2 Couple 10 — Strong Couple, sel 12, 5/14

**Trigger: NPC/menu**, driven by the **VAR151 stage machine**. Whole-ROM VAR151 writers: 1@`0x080a2d6e` (5/14 entry), 2@`0x080a2683` (sel-8 cutscene), 3@`0x080a6c64` (5/19), 4@`0x080a2823` (award cutscene), 5@`0x080a2c23` (award tail).

1. Entry: `BR byteVAR151==0 -> 0x080a2d6e` (sets VAR151=1, plays the entry cutscene, `CALL 0x080a2ef5`).
2. Main-loop `SWITCH n=10` at `0x080a1cc3`. Relevant handlers:
   - **Sel 8** (`0x080a2371`): `BR byteVAR151>=2` → plain word menu; else `MENU [1,2,3,4,48]`, item 5 = **Heyhoo (word 48)** → long cutscene ending `SETVAR var151=2` at `0x080a2683`, **FLAG356=1 at `0x080a2687`**, `CALL 0x080a2ef5`. Texts confirm the caged couple ("Are ya comin' around… we're stuck in a cage", `0x08492b7a`). FLAG356 is single-write, never cleared — but it marks **quest stage 2, not the award**. Do not use it as the couple's resolution flag.
   - **Sel 6** (`0x080a2226`): `MENU [1,2,3,4,12]`, item 5 = **Hamlift (word 12)** → `FLAG679=1`, `CALL 0x080a2ef5` (side event, not the award).
   - **Sel 9** (`0x080a272a`) and **sel 10** (`0x080a2c4a`): `MENU [1,2,3,4,45,0,65,0]`, item 7 = **Libert-T (word 65)** → `0x080a2800` award cutscene: `SETWORDVAR var36/37`, `SETVAR var151=4` at `0x080a2823`, …, `FLAG16=1` at `0x080a29eb`, `FLAG347=0` at `0x080a29e7`, prelude, **VAR79=12 at `0x080a2ae7`**, `FLAG258=1`, award routine. Post-award tail at `0x080a2c23`: `VAR151=5`, **VAR158=3** (advances the couple-12 chain), `VAR156=4`, `CALL 0x080a2ef5`, back to the loop. The Flipflop lesson is taught inside the award cutscene (`CALL 0x080a2d20` at `0x080a2b90`).
3. The `0x080a2ef5` subroutine (called from 5 sites in 5/14) is the room's NPC-state refresh: it branches on VAR151 (==5 → `0x080a30cb`, ==4 → `0x080a302d`, ==3 → `0x080a2fce`) and ends with the standard `FLAG234` clear + `CALL 0x084aa20b` tail.

**Open (not decoded):** the Libert-T menu item's availability predicate (`pred@0x080a3140` on the sel-9/10 menu). The item is presumably offered only at VAR151>=3 (stage 3 is set in 5/19 at `0x080a6c64`), but the predicate table was not decoded — do not encode a VAR151 gate from this. Labelled open.

**Resolution flag: NONE.** FLAG356 is stage-2 only; FLAG16 has 10 writes; FLAG347 has 2 writes (0@`0x080a29e7` in the award, 1@`0x080a8329` in 5/21). Selector + loves increment only.

### 1.3 Couple 12 — Howdy / Dexter, sel 14, 5/16

**Trigger: NPC/menu (Jamout on the piano)**, gated by **both FLAG327 and VAR158==4**.

1. Entry branches on **VAR158**: `==1 -> 0x080a500c` (sets VAR158=2 + cutscene), `==3 -> 0x080a50d3` (sets VAR158=4 + cutscene). Whole-ROM VAR158 writers: 1@`0x080a8059` (5/21), 2@`0x080a500c`, 3@`0x080a2c27` (5/14 post-award tail), 4@`0x080a50d3`, 5@`0x080a5196` (award), 6@`0x080a53f0` (award tail). So the chain is: 5/21 (VAR158=1) → 5/16 entry (VAR158=2) → 5/14 award (VAR158=3) → 5/16 entry (VAR158=4) → award.
2. Main-loop `SWITCH n=10` at `0x080a4426` (dispatch via `BR byteVAR96==0 -> SWITCH`, plus the input-subtype `SWITCH n=5` via `SEL=byte@0x03002c40`). **Sel 7** handler (`0x080a4c22`): `MENU [1,2,3,4,76,0]`, item 5 = **Jamout (word 76, "Play music", progression word, learn flag 146)** → `0x080a4c5b` → `0x080a4c96` `BRFLAG flag327 sense=1 -> 0x080a4d2b`; else the "never played the piano" text (`0x08493994`) and back to the loop.
3. At `0x080a4d2b`: `BRFLAG flag690 sense=1` → skip (back to loop); else `FLAG690=1` at `0x080a4d8d`, **`BR byteVAR158==4 -> 0x080a5196`** (the award). If FLAG327=1 but VAR158!=4, the same handler falls through to the random rock prize (see §3.3).
4. Award (`0x080a5196`): `SETVAR var158=5`, `FLAG691=1` at `0x080a519a`, long cutscene, prelude `CALL 0x084aabe4` at `0x080a52c1`, `FLAG234=1`, `FLAG258=1`, **VAR79=14 at `0x080a52da`**, award routine at `0x080a52e2`, then Stead-E lesson (`CALL 0x080a5408` at `0x080a5338` → VAR118=30), `VAR158=6` at `0x080a53f0`, `BR wordVAR14==20 -> 0x080dc4a1` (shared tail) else back to the loop.

**Resolution flag: NONE.** FLAG690 has 23 writes, FLAG691 has 12 writes (and both are cleared on every 5/16 entry at `0x080a47ce`/`0x080a47d2`), FLAG327 is the Moonlight quiz flag (§3.1), FLAG258 is shared. Selector + loves increment only.

## 2. Room graph

Scene 5 descriptor array `0x08466e40`, 38 subscenes. Every room's main loop has the exit dispatch (via the shared exit-menu subroutine `0x08099f35` + helper `0x08099fb4`): `VAR96=1 -> LOAD scene 5` (hub 5/0), `=2 -> CALL 0x0804e2fc` (inferred Boutique Ham, unconfirmed), `=3` cancel, `=4 -> LOAD scene 10` (world map). The per-room table lists only the RELOAD edges and the exceptional LOADs; every room also has LOAD scene 10 and LOAD scene 5 through the exit menu (sites in `/tmp/g6a.txt`).

| Room | Entry | RELOAD edges | Notes |
|---|---|---|---|
| 5/0 | `0x08099dcc` | 1–7, 9–34, 37 | Router. `MENU count=6`. `LOAD scene 0` at `0x08099e34` (dead/unreached path, as in Fun Land) |
| 5/1 | `0x0809a06c` | → 2 | Entrance / Ham-Swap shop. FLAG181 (Ham-Swap ID Card), FLAG182 (Flyer). Rock shop: types 29/27 |
| 5/2 | `0x0809b0ec` | → 1, 4 | Ghost Night entrance. FLAG314 (single-write) — couples-only gate, "Welcome to Ghost Night… reach the end, receive a spooktacular prize!" |
| 5/3 | `0x0809bb50` | → 34, 4 | Go-P / Closet Girl award (§1.1) |
| 5/4 | `0x0809c820` | → 11, 2, 3, 5 | Thump-P lesson. FLAG186 (Bronze Card), FLAG488 |
| 5/5 | `0x0809d810` | → 4, 6 | Card-reader room (FLAG483). **LOAD scene 9 (Boutique) at `0x0809d9ee`** |
| 5/6 | `0x0809de20` | → 5, 9 | Card-reader room (FLAG484) |
| 5/7 | `0x0809e4a0` | → 3 | Dresser quiz "What's Inside the Dresser?" (§3.5). FLAG348 (first-entry intro) |
| 5/8 | `0x0804d420` (shared stub) | — | Stub: LOAD scene 10 only |
| 5/9 | `0x0809efec` | → 6 | Mirror room. FLAG183 (Journal Page), FLAG346, FLAG469 |
| 5/10 | `0x0809f860` | → 11, 14, 37 | |
| 5/11 | `0x080a01ac` | → 10, 12, 4 | Hamspar lesson. "Spooktacular prize for Pashmina" dialogue |
| 5/12 | `0x080a0f94` | → 11, 13, 15 | |
| 5/13 | `0x080a15f8` | → 12, 16 | |
| 5/14 | `0x080a1c80` | → 10 | Strong Couple award (§1.2) |
| 5/15 | `0x080a31e8` | → 12 | Nok-Nok / Pushie / Nopookie lessons. FLAG352, FLAG353, FLAG709, FLAG710 |
| 5/16 | `0x080a4408` | → 13 | Howdy/Dexter award + piano + roses (§1.3, §3.3, §3.4) |
| 5/17 | `0x080a5700` | → 18, 21, 37 | FLAG357 |
| 5/18 | `0x080a5fe0` | → 17, 19, 22 | |
| 5/19 | `0x080a6650` | → 18, 20, 29 | Sets VAR151=3 (Strong Couple stage). FLAG355 |
| 5/20 | `0x080a7240` | → 19, 23 | |
| 5/21 | `0x080a783c` | → 17 | Sets VAR158=1, FLAG347=1 (Howdy/Dexter chain) |
| 5/22 | `0x080a85e0` | → 18 | Gold Card (FLAG184). Crate/ghost game (FLAG425) |
| 5/23 | `0x080a930c` | → 20 | Carpet/rug room (§3.6). **LOAD scene 3 (Boo→Fun) at `0x080a9f7f`** — sets FLAG458=1, `var15=11`, `var108=3` (world-map cursor = Fun Land). FLAG456 (first-exit cutscene, single-write) |
| 5/24 | `0x080aa4b0` | → 25, 30 | Hardihar lesson |
| 5/25 | `0x080aab34` | → 24, 26 | |
| 5/26 | `0x080aafe8` | → 25, 27 | Perksie lesson |
| 5/27 | `0x080ab470` | → 26, 28, 31 | FLAG354 |
| 5/28 | `0x080abff8` | → 27, 29 | Two LOAD scene 10 sites (`0x080ac098`, `0x080ac1ec`) |
| 5/29 | `0x080ac4b0` | → 19, 28 | |
| 5/30 | `0x080acae0` | → 24, 4 | Top floor. FLAG389 / Wild unlock + 5 rocks (§3.2, §5) |
| 5/31 | `0x080ae464` | → 27 | Music room. Moonlight quiz (§3.1). Piano = sel 6 (`0x080ae851`) |
| 5/32 | `0x080af1b0` | → 33, 34 | Go-P lesson via Thump-P (§4). RELOAD 34 also from FLAG11 path (`0x080af421`) |
| 5/33 | `0x080afe00` | → 32 | Mirror room, 2nd half. Silver Card (FLAG185), Board (FLAG167/166/168), mirror rematch (§3.7) |
| 5/34 | `0x080b0e2c` | → 3, 32 | **LOAD scene 9 (Boutique) at `0x080b112c`** |
| 5/35 | `0x0804d420` (shared stub) | — | Stub: LOAD scene 10 only |
| 5/36 | `0x0804d420` (shared stub) | — | Stub: LOAD scene 10 only |
| 5/37 | `0x080b1590` | → 10, 17 | |

**How Boo is entered:** from the world map (scene 10 dispatch at `0x080cffa5`; cursor = byte var 108, cursor 5 = Boo Manor) once area flag 68 is set. Area flag 68 comes from pending flag 388, set by the couple-7 (Robot/Inventor) award in Fun Land 3/17 (`FLAG388=1` at `0x0808180b`). **There is no direct Fun Land → Boo exit anywhere in scene 3** (verified in the Fun Land pass); the only Boo → Fun exit is 5/23 → LOAD scene 3. 5/5 and 5/34 load scene 9 (Boutique Ham). 5/3 and 5/16 also show a LOAD scene 10 at `0x080dc4e3` in the DFS — that is shared award-routine tail code (reached via `BR wordVAR14==20 -> 0x080dc4a1`), not a room exit.

## 3. Backlog locations — verdicts in detail

Grant-mechanism reference (established this pass; corrects the Fun Land report — see §7):
shared seed grant = `CALL 0x084aafab` / `CALL 0x084aafba` / `CALL 0x084affd` (wordVAR6 = count; shows "You got [n] [f6 01]!" — Sunflower Seeds — texts `0x0846c558`/`0x0846c565`, then NATIVE AddSeeds `0x0804adc9`);
shared acorn grant = `CALL 0x084ab171` / `CALL 0x084ab180` (wordVAR6 = count; "You got [n] [f6 02]!" texts `0x0846c586`/`0x0846c593`, then NATIVE AddAcorns `0x0804b3b5`).
Direct AddRock = NATIVE `0x0804af41` (type set by a preceding `CALL 0x084aaf77`/`0x084aaf94` + `SETVAR var9`); batch rocks = NATIVE AddRocksAnimated `0x0804b1e9` (types from wordVAR34+, count from wordVAR6).

### 3.1 Moonlight (582, event) — RESOLVABLE via FLAG327 (user decision needed)

Music room = 5/31. Piano NPC = sel 6 in the 5/31 main-loop `SWITCH n=10` at `0x080ae4a5` (handler `0x080ae851`): `MENU [1,2,3,4,76,0]`, item 5 = **Jamout (word 76)** → piano cutscene (VAR225=2, VAR226=2, `CALL 0x084acb3c`), then `BRFLAG flag327 sense=1 -> 0x080aea03` (already-won path: FLAG698=1 first-time, texts `0x08496b84` "Yes. Very well done. You may call me 'teacher.'♡" / `0x08496bb9` "Playing the piano is fun!♡"); else the quiz:

1. `FLAG699=1` at `0x080ae8fc` (first intro; text `0x084969d0` "But, you know… I never learned how to play the piano…"), texts `0x08496a31`/`0x08496a45`/`0x08496a68`/`0x08496a84`/`0x08496a9a`, then quiz start at `0x080aece4` (texts `0x08496aca`/`0x08496aef`/`0x08496b34`), Yep-P/No-P menu [7,8] → Yep-P starts the questions, No-P exits (text `0x08496b75` "Bah! How dull…").
2. Four questions, randomly ordered, each asked once (per-question flags FLAG700–703 set at `0x080aedf2`/`0x080aee2a`/`0x080aee62`/`0x080aee9a`, counter VAR431): "What is the title of this song?" (`0x08496c60`), "Who is the composer of this song?" (`0x08496c82`), "In that [word 76], which instrument is playing?" (`0x08496ca6`), "Including this one, how many questions have I asked during the test?" (`0x08496cd3`). Each is a 3-choice menu (answer items 209–211, 212–214, 215–217, 218–220). Correct → `0x080aef7` (text `0x08496d1a` "Correct!", next question); wrong → `0x080aef39` (text `0x08496d29` "No, that is incorrect…", exit).
3. All 4 correct (VAR431>=3) → `0x080aef5b`: text `0x08496d7e` "Dun da da daahh! You did it. Every answer was correct.♡", `CALL 0x084ab75c`, **FLAG327=1 at `0x080aef95`**, `SETVAR var9=8`, `CALL 0x0804def2` (shared Ham-Jam grant subroutine — shows 'You got "[fb ff]"!' `0x0846c99b` + "Try dancing to it!♪" `0x0846c9a9`; also called from Fun Land `0x080758fd` for Flower Waltz and Sandy `0x080964e8`), `CALL 0x084ab779` (prize display, `JMP 0x084ab958`).

**FLAG327 is single-write in the whole ROM, never cleared, and is set by the quiz win itself, immediately before the Ham-Jam grant, with no other path setting it.** It meets the resolution-flag quality bar (same as Oxnard 235 / Arnie 240 / candidates FLAG312 / FLAG326). FLAG361=1 at `0x080af004` is only the 5/31 first-entry cutscene flag (text `0x0849692c`), not the quiz. The Beethoven-scores text with variant [fb 0f] (Moonlight) is shown by the sel-10 handler at `0x080aec56` (`0x08496f1f`, refs `0x080aec60`). **Needs a user decision (new decision, same class as (h)) before use.**

### 3.2 Five Rocks (583, gift, Rock) — unresolvable independently

5/30 is the top floor (Spat texts `0x08496074`/`0x08496472`, refs `0x080ae262`/`0x080ae2f8`, in the VAR208 game handlers — not in the FLAG389 cutscene). The 5-rock grant is at `0x080ad924`–`0x080ad95b`: `SETWORDVAR var34–38=9`, `SETWORDVAR var6=5`, `CALL 0x084ab2e1`, `CALL 0x084b1c43`, text `0x0846c5c1` "You got [n] [v1][f6 03]!" (plural rocks), **NATIVE AddRocksAnimated `0x0804b1e9`**. This block is the fall-through continuation of the FLAG389 cutscene (`0x080ad704` → FLAG707=1, FLAG389=1 at `0x080ad75d`, VAR208=7, `CALL 0x080ae33e`, … → rocks → `JMP 0x080acb34` loop). The cutscene is entered from the 8-item menu [1,2,3,4,10,55,52,0] at `0x080ad391` (`SWITCH n=8` at `0x080ad39b`), item 7 = **Nopookie (word 52)** → `0x080ad704`; the 8-item menu is offered only when FLAG435=1 (see §5).

**No separate flag is set at the grant.** The only flags in that cutscene are FLAG389 (Wild Woods unlock) and FLAG707 (shared, 10 writes). FLAG389 already means Wild Woods unlocked — using it for Five Rocks would double-report one event as two checks. Do not fill from the type/quantity guess (5× type 9) either. Verdict: unresolvable as an independent location; the grant is bundled with the Wild Woods unlock cutscene.

### 3.3 Coffin Acorn (584, item) — unresolvable

The **only acorn grant in scene 5** is `CALL 0x084ab171` (wordVAR6=1) at `0x080a4aec`, inside the 5/16 rose-sniff prize subroutine `0x080a4abf` (no `CALL 0x084ab180` exists in scene 5; no direct AddAcorns native exists in scene 5). The prize is a random tier:

1. Play the piano in 5/16 after winning Moonlight (sel-7, Jamout, §1.3): `FLAG690=1` at `0x080a4d8d`, then `OP50` random VAR0 [1,11): >=10 → **VAR427=2** (if wordVAR11<50, else tier 1); >=7 → **VAR427=1**; else **VAR427=0**.
2. Sniff the roses (sel-6, Hif-hif, handler `0x080a4a88`): if FLAG690=1 → prize sub `0x080a4abf`: `BRFLAG flag691 sense=1` → skip (already claimed this entry); else `CALL 0x084ad707`, `FLAG691=1` at `0x080a4acc`, then by VAR427: 0 → 1 acorn (`CALL 0x084ab171`); 1 → 5 seeds (`CALL 0x084aafab`, var6=5); 2 → 1 rock type 21 (AddRock `0x0804af41` at `0x080a4b28`, or `CALL 0x084ab97d` if wordVAR11>=50).

So the acorn is one random outcome (VAR427==0, ~6/10 of piano plays) of a repeatable per-entry prize. FLAG691 is cleared on every 5/16 entry (`0x080a47d2`) and has 12 writes. **No flag marks the acorn grant.** The backlog's "coffin" is the piano/coffin room (5/16); the grant mechanism is traced, but it is not flaggable. Verdict: unresolvable.

### 3.4 Rose Seeds (585, item) — unresolvable

The roses are in 5/16 (rose-smell texts `0x084938de` / `0x08493925`, shown by the sel-6 handler at `0x080a4aa2` / `0x080a4b65`). Two Hif-hif seed grants exist in 5/16:

- **Sel-6 rose sniff** (`0x080a4a88`): FLAG347=1 → text `0x08493925` only; FLAG347=0 + FLAG690=0 → text `0x084938de` only; FLAG347=0 + FLAG690=1 → the prize sub (§3.3), which gives 5 seeds when VAR427==1.
- **Sel-9 item 2 (Hif-hif)** (`0x080a4f19`): `OP50` rand VAR0 [1,3), wordVAR6=5 if VAR0==1 else 3; `BRFLAG flag347` picks the grant entry (`CALL 0x084affd` at `0x080a4f64` vs `CALL 0x084aafab` at `0x080a4f4e`) — **both grant the same 3 or 5 seeds**. FLAG693=1 is set before both branches, but FLAG693 has 7 writes and is cleared on 5/16 entry (`0x080a47ca`).

The backlog note's "Tack-Q the roses" is wrong: the Tack-Q handlers in 5/16 are display/minigame interactions with **no grant** — sel-8 item 3 (`0x080a4e3d`: `SETVAR var1=30`, `CALL 0x084ad3f5`/`0x084ad52f`, NATIVE `0x08049649` with wordVAR1 bounds 153/168, FLAG719 set on the >=168 path at `0x080a4e9b`) and sel-10 item 3 (`0x080a4fa8`: `SETVAR var1=16`, `SETVAR var18=16`, text `0x08493c7d`). FLAG719 has 4 writes. **No flag, random count, repeatable per entry.** Verdict: unresolvable.

### 3.5 Closet Game Seeds (586, item) — unresolvable

The "wardrobe game" is the 5/7 dresser quiz, "What's Inside the Dresser?" (first-entry intro FLAG348=1 at `0x0809eb17`, text `0x08491d48`). Five drawers, each opened with **Nok-Nok (word 33)** — single-item menus [33] in the sel-3..sel-7 handlers (`0x0809e67c`, `0x0809e6d1`, `0x0809e726`, `0x0809e77b`, `0x0809e7d0`) — not Hamlift (no Hamlift appears in 5/7's menus; the backlog note's "Hamlift the curtain" is wrong). Each drawer handler sets VAR96=drawer index, `SEL=byteVAR164/165/166/167/169`, and jumps to the prize `SWITCH n=7` at `0x0809e82c` (entered directly at `0x0809e800` for the 5th drawer, with `SEL=byteVAR169`):

| Drawer-content value | Prize (handler) |
|---|---|
| 0 | 3 seeds (`0x0809e8da` var6=3, `CALL 0x084aafab`) |
| 1 | **5 seeds** (`0x0809e8fa` var6=5, `CALL 0x084aafab` at `0x0809e905`) |
| 2 | 10 seeds (`0x0809e91a` var6=10, `CALL 0x084aafab`) |
| 3 / 4 / 5 | 1 rock, types 18/27/28 (direct AddRock after `CALL 0x084aaf77`) |
| 6 | VAR148=2 (Go-P chain, `0x0809ea66`) + text `0x084920dc` |

**No flag marks the 5-seed tier.** The drawer-content vars (VAR164–167, VAR169) are read by the prize dispatch, but their writers in scene 5 were **not found**: VAR169's only SETVAR writers in the whole ROM are in Fun Land (scene 3, 11 sites — a shared minigame-score var), and the OP50 census for VAR169 is empty. The mechanism by which the 5/7 quiz sets the drawer contents is **not established statically** (likely via the native calls in the drawer handlers, e.g. NATIVE `0x08029149` at `0x0809ec65`, `CALL 0x0809ec8c`). Verdict: unresolvable.

### 3.6 Rug Seeds (587, item) — unresolvable (no single-write flag)

5/23 is the carpet/rug room. Traced sequence:

1. Trip on the rug (text `0x0849574f` "Ouch! I wonder if anything's under the carpet.", block `0x080a9a14`).
2. Tuggie the carpet: cutscene at `0x080a9964` (VAR225=2, VAR226=2, `CALL 0x084acb3c`, text `0x08495715` "Are you OK? I wonder if something's under the carpet."); the carpet is too heavy alone (text `0x08495782`, block `0x080a9912`).
3. Hif-hif sniff (word-menu item 2, handler `0x080a9aa9`): `CALL 0x084ad707`, **FLAG695=1 at `0x080a9aae`**, `OP50` rand VAR0 [1,3) — vestigial, **both branches set wordVAR6=20** (`0x080a9ac7`/`0x080a9ad1`), `CALL 0x084aafab` at `0x080a9ad6` → **20 seeds**.

The mechanism matches the backlog note ("Trip on the rug, then Tuggie the top edge to find twenty seeds" — the seeds come from the Hif-hif sniff after the Tuggie cutscene). But **FLAG695 has 13 writes ROM-wide** (set at `0x0807a62d`, `0x080916b1`, `0x0809521d`, `0x08099ab4`, `0x080a9aae`; cleared at 5 sites) — it is a shared per-interaction marker and fails the resolution-flag quality bar. Verdict: unresolvable.

### 3.7 Mirror Ghost Rematch Seeds (588, event) — unresolvable (no flag)

Mirror rooms are 5/9 and 5/33; the rematch is in **5/33**. The Tack-Q prize handler at `0x080b04b1` branches on **VAR450** (the mirror-ghost win counter; whole-ROM writers only in 5/33: 0@`0x080aff27`, 1@`0x080aff5e`, 2@`0x080aff67`, 3@`0x080aff70`):

| VAR450 | Prize (handler `0x080b04b1`) |
|---|---|
| 0 | Silver Card: **FLAG185=1** at `0x080b04d1`, VAR159=3, **VAR148=1** at `0x080b04d9` (Go-P chain stage 1), var9=31, text `0x0846c644` "You got [v2][f6 ff]!" |
| 1 | **20 seeds**: `SETWORDVAR var6=20` at `0x080b04fe`, `CALL 0x084aafab` at `0x080b0503` |
| ≥2 | 1 rock, type 9 (VAR450≠3) or 16 (VAR450==3), via var34 + AddRock `0x0804b139` at `0x080b053b` |

VAR450 is a shared minigame counter (also the Tic Tack-Q score in Fun Land 3/6, where VAR450==8 is the perfect tier) — it is a byte var, not a flag, and it is overwritten by other minigames. **No flag marks the rematch-seed tier.** Verdict: unresolvable.

### 3.8 Cave Rock Pile (589, item, Rock) — unresolvable (rock no-op)

No AddRock/AddRocks site in scene 5 matches a "crack near the first-floor stairs / cave" interaction. Complete scene-5 rock-grant inventory:

| Site | Grant | Context |
|---|---|---|
| 5/1 `0x0809ad98`/`0x0809adcc` | 1 rock, types 29/27 | Ham-Swap shop purchases (wordVAR11>=50 check) |
| 5/7 `0x0809e955`/`0x0809e99a`/`0x0809e9df` | 1 rock, types 18/27/28 | Dresser-quiz tiers 3–5 (§3.5) |
| 5/16 `0x080a4b28` | 1 rock, type 21 | Random rose-sniff prize, VAR427==2 (§3.3) |
| 5/30 `0x080ad95b` | 5 rocks, type 9 | FLAG389 cutscene (§3.2) |
| 5/33 `0x080b053b` | 1 rock, type 9/16 | Mirror rematch, VAR450≥2 (§3.7) |

Rock grants have no per-site flag (standing rule). Verdict: unresolvable.

### 3.9 Other seed grants traced in scene 5 (not backlog locations)

Recorded for completeness — these are real grants with no backlog location attached:

- **5/15**, Hif-hif (menu item 2, handler `0x080a3f1f`): 1 seed either way (`CALL 0x084aafab` at `0x080a3f38` if FLAG347=0, `CALL 0x084affd` at `0x080a3f53` if FLAG347=1); FLAG683=1 set at `0x080a3f2c`/`0x080a3f47` — but FLAG683 has 18 writes (shared).
- **5/21**, Hif-hif (menu item 2, handler `0x080a83f5`): FLAG347=0 → 1 rock (`CALL 0x084ab0b2` at `0x080a8409`); FLAG347=1 → random 3 or 5 seeds (`OP50` VAR96 [0,2), `CALL 0x084affd` at `0x080a8440`). VAR449 is the used-marker (1 = Tack-Q done, 2 = Hif-hif done).
- **5/22**, Gold Card room: 1 seed (`CALL 0x084aafba` at `0x080a8818`, var6=1 at `0x080a8846`).
- **5/23** also grants 20 seeds (§3.6); **5/16** grants 3/5 seeds (§3.4).

## 4. Word lessons in Boo Manor

11 lesson sites, all using the standard subroutine pattern (`BRFLAG` learn-flag → skip; `FLAG233=1`; `CALL 0x084aadf7`; `VAR118=N`; `CALL 0x080d01c4`; `CALL 0x084aae46`; "You learned [word]!" text `0x0846c67d`). Learn flag for word N is N+70.

| Word | Id | Site | Room | Trigger / gate |
|---|---|---|---|---|
| Dingding | 32 | `0x0809c0a1` | 5/3 | Coupled to the couple-11 award tail (§1.1). Gate: only learn flag 102 |
| Thump-P | 71 | `0x0809ce2c` | 5/4 | NPC cutscene in 5/4 (VAR426=1 at `0x0809cde8`). Gate: only learn flag 141 |
| Hamspar | 31 | `0x080a0c14` | 5/11 | Lesson sub at `0x080a0bf6`; FLAG674=1 set alongside (`0x080a0c10`, companion flag, write count not censused). Gate: only learn flag 101 |
| Flipflop | 55 | `0x080a2d3a` | 5/14 | Lesson sub `0x080a2d20`, called from the couple-10 award cutscene (`CALL 0x080a2d20` at `0x080a2b90`). Gate: only learn flag 125 |
| Nok-Nok | 33 | `0x080a40d1` | 5/15 | Lesson sub at `0x080a40b7` (5/15 NPC handler; exact sel not established). Gate: only learn flag 103 |
| Pushie | 34 | `0x080a4127` | 5/15 | Lesson sub at `0x080a410d`. Gate: only learn flag 104 |
| Nopookie | 52 | `0x080a417d` | 5/15 | Lesson sub at `0x080a4163`. Gate: only learn flag 122 |
| Stead-E | 30 | `0x080a5422` | 5/16 | Lesson sub `0x080a5408`, called from the couple-12 award tail (`CALL 0x080a5408` at `0x080a5338`). Gate: only learn flag 100 |
| Hardihar | 54 | `0x080aa147` | 5/24 | Lesson sub at `0x080aa12d` (5/24 NPC handler; exact sel not established). Gate: only learn flag 124 |
| Perksie | 53 | `0x080aba5a` | 5/26 | Inline lesson at `0x080aba36` (5/26 NPC handler). Gate: only learn flag 123 |
| Go-P | 16 | `0x080af880` | **5/32** | Lesson sub `0x080af86f`, called from the 5/32 sel-5 menu item 5 = **Thump-P (word 71)** handler at `0x080af821` (`MENU [1,2,3,4,71,0]`). The Thump-P item is offered only when **VAR159!=4** (`BR byteVAR159==4 -> 0x080af49b`, the plain [1,2,3,4] menu) — i.e. before the Go-P couple award (which sets VAR159=4). Gate: learn flag 86 + that menu condition |

**Genuine gates found:** only the award-coupled lessons (their awards' gates, §1) and Go-P's VAR159!=4 menu condition. Every other Boo lesson is gated only by its own learn flag. No gates were invented. (Correction to the earlier session note: the Go-P lesson is in **5/32**, not 5/31; the `SWITCH n=6` targets dumped in `g6_i.py` §8 belong to 5/32.)

## 5. FLAG389 context and other single-write flags

### 5.1 FLAG389 (Wild Woods unlock)

- **Sole write:** `FLAG389=1` at `0x080ad75d` (5/30), single-write, never cleared.
- **What sets it:** the 5/30 Nopookie cutscene (`0x080ad704`): `SETWORDVAR var55=30`, `var228=31`, `var232/231=3`, NATIVE `0x0801183d`, `CALL 0x084acebd` / `0x084afac4` / `0x084ac444`, `FLAG707=1` at `0x080ad759`, `FLAG389=1`, `VAR208=7` at `0x080ad761`, `CALL 0x080ae33e`, … then the 5-rock grant (§3.2) and `JMP 0x080acb34` (loop). Entered from the **8-item menu** [1,2,3,4,10,55,52,0] at `0x080ad391` (`SWITCH n=8` at `0x080ad39b`), item 7 = **Nopookie (word 52)** → `0x080ad704`. The 8-item menu is offered only when **FLAG435=1** (`0x080ad356`: `BRFLAG flag435 sense=1 -> 0x080ad38c`); otherwise the 6-item menu [1,2,3,4,10,55] is offered.
- **FLAG435** (the gate for the 8-item menu): set at `0x080ad6ab` in the preceding cutscene (`0x080ad600`+, entered by fall-through from the 5/30 menu-handler region — the precise sel is not established). FLAG435's only other write is the entry "clear" at `0x080acb06`, which is a no-op guard (it executes only when FLAG435 is already clear), so FLAG435 is **effectively set-once-never-cleared** — a stage flag for the FLAG389 chain, not a backlog location.
- **5/30 entry** (`0x080acae0`): `SETVAR var41=0`; VAR208 reset to 0 unless >=6 (`0x080acae4`–`0x080acaee`); FLAG707=0 (`0x080acb26`); VAR448=0 (`0x080acb22`); the FLAG434/435/482/720 entry "clears" (`0x080acaf2`–`0x080acb1e`) are no-op guards (branch-past-if-set). 5/30 is a minigame/guessing room: VAR208 stage var (writers 0@`0x080acaee`, 7@`0x080ad761`, 1@`0x080adba9`, 2@`0x080adede`, 3@`0x080adee7`, 4@`0x080adef0`, 6@`0x080adf1e`, 5@`0x080ae0be`); Yep-P/No-P menus [7,8]; `OP50` random VAR0 [1,6)/[1,5); VAR448 stages 1–5.
- **What FLAG389 gates:** area flag 69 (Wild Woods) via the promotion ladder (pending flags 386–390 → area flags 66–70; 389→69). It is the Wild Woods unlock, not a couple or backlog-location flag. FLAG707 (set alongside) has 10 writes (4 set, 6 clear) — shared.

### 5.2 Other single-write (=1, never cleared) flags whose sole write is in scene 5

From `/tmp/g6e.txt` (census over the whole ROM):

| Flag | Site | Room / meaning |
|---|---|---|
| 181 | `0x0809ac5f` | 5/1 — Ham-Swap ID Card (already reportable, loc 577) |
| 182 | `0x0809ae3d` | 5/1 — Flyer (already reportable, loc 576) |
| 183 | `0x0809f50c` | 5/9 — Journal Page (already reportable, loc 581) |
| 184 | `0x080a8893` | 5/22 — Gold Card (already reportable, loc 580) |
| 185 | `0x080b04d1` | 5/33 — Silver Card (already reportable, loc 579) |
| 186 | `0x0809d015` | 5/4 — Bronze Card (already reportable, loc 578) |
| 314 | `0x0809b4c2` | 5/2 — Ghost Night entry |
| **327** | `0x080aef95` | **5/31 — Moonlight quiz win (candidate, §3.1)** |
| 346 | `0x0809f737` | 5/9 |
| 348 | `0x0809eb17` | 5/7 — dresser-quiz first-entry intro |
| 352 | `0x080a3a8d` | 5/15 |
| 353 | `0x080a3ccb` | 5/15 |
| 354 | `0x080ab865` | 5/27 |
| 355 | `0x080a65a6` | 5/19 |
| 356 | `0x080a2687` | 5/14 — Strong Couple stage 2 (not the award, §1.2) |
| 357 | `0x080a59da` | 5/17 |
| 361 | `0x080af004` | 5/31 — music-room first-entry cutscene |
| 362 | `0x080b05e1` | 5/33 — Board flow (var165==3 path, FLAG188 also set) |
| 371 | `0x080b059a` | 5/33 — Board flow (var165==0, with FLAG167 + FLAG476) |
| 389 | `0x080ad75d` | 5/30 — Wild Woods unlock (§5.1) |
| 425 | `0x080a8e90` | 5/22 — crate/ghost game ("The rules are simple… [fa 22] the crates to keep the ghosts from coming out of the red zone") |
| 456 | `0x080a9f89` | 5/23 — first Boo→Fun exit cutscene (texts `0x084951b0`/`0x084951be`/`0x084951db`/`0x084951ef`) |
| 469 | `0x0809f31f` | 5/9 |
| 476 | `0x080b059e` | 5/33 — Board flow (var165==0) |
| 483 | `0x0809dac2` | 5/5 — card-reader room |
| 484 | `0x0809e0cc` | 5/6 — card-reader room |
| 488 | `0x0809c94e` | 5/4 range |

Also worth recording: **FLAG435** (effectively set-once, §5.1); **FLAG458=1** at `0x080a9f73` (set immediately before the 5/23 LOAD scene 3 — write count not censused, do not use as a flag without that check); the **Board** (loc 590, already reportable via FLAG167): 5/33 handler `0x080b0570`, `var165` dispatch at `0x080b0570` (0→FLAG167 Boo + FLAG371 + FLAG476, var9=13; 1→FLAG166 Sandy, var9=12; 2→FLAG168 Boss's, var9=14; 3→FLAG188 + FLAG362, var9=34), item grant via `CALL 0x084ab3bf` + text `0x0846c644`.

Flags in the award regions that are **shared** (do not use): FLAG16 (10 writes), FLAG347 (2), FLAG676 (12), FLAG677 (6), FLAG690 (23), FLAG691 (12), FLAG692 (11), FLAG693 (7), FLAG707 (10), FLAG720 (12), FLAG683 (18), FLAG695 (13), FLAG709 (4), FLAG710 (9), FLAG719 (4), FLAG698 (10), FLAG699 (9), FLAG700 (10), FLAG701 (7), FLAG702 (8), FLAG703 (8).

## 6. Decisions and open items

**New user decision needed (same class as (h)):** adopt **FLAG327 as the Moonlight (582) resolution flag**? It is single-write, never cleared, set by the quiz win itself immediately before the Ham-Jam grant (§3.1). If adopted, Moonlight becomes reportable; if not, it stays in the backlog with the mechanism documented.

**Already-open decisions (unchanged):** (h) FLAG312 as couple 5's resolution flag; FLAG326 as Flower Waltz (513) resolution flag. Couples 4, 6, 7, 8 have no clean resolution flag (selector + loves only); the same now holds for couples 10, 11, 12.

**Open / unestablished (labelled, not guessed):**
- 5/14 Libert-T menu predicate (`pred@0x080a3140`): the exact VAR151 stage at which the Libert-T item appears is not decoded (likely >=3 — hypothesis only).
- 5/7 drawer-content mechanism: VAR164–167/VAR169 writers in scene 5 not found (VAR169's only SETVAR writers are in Fun Land); the quiz Q&A presumably sets them via native calls (e.g. NATIVE `0x08029149`), undecoded.
- Exact sel leading to the 5/30 FLAG435 cutscene (`0x080ad600`, entered by fall-through from the menu-handler region).
- Exact sel callers for the 5/15 lesson subs (Nok-Nok/Pushie/Nopookie) and the 5/24 Hardihar lesson sub.
- FLAG458 write count (set before the Boo→Fun exit at `0x080a9f73`) — not censused.
- The `0x084b1c43` vs `0x084b1c54` helper difference in the grant routines (both precede seed grants at `0x084aafab`/`0x084aafba` and acorn grants at `0x084ab171`/`0x084ab180`) — probably a text/sound variant, undecoded; it does not change the grant type.

**Live verification still needed** (blocked on the D-pad input issue; emulator is a verification oracle, not the discovery tool): all three Boo awards (natural play), the Moonlight quiz win, the 5/30 FLAG389 cutscene + 5-rock grant, the mirror-rematch 20-seed tier, and the 5/16 random prize tiers.

## 7. Method notes, corrections, and limitations

- **Correction to the Fun Land report (§5.2):** its claim "zero script calls to Event_AddSeedsAnimated / Event_AddAcornsAnimated anywhere in the ROM" is **wrong** — it searched only the even addresses. The thumb-bit entry points are AddSeeds `0x0804adc9` (called directly at `0x080548f5`, `0x08088c04`, `0x08098a27`, `0x080daf5d`, and inside the shared routines `0x084aafd4`, `0x084aafe4`, `0x084ab017`, `0x084ab027`) and AddAcorns `0x0804b3b5` (called directly at `0x08059fbe`, `0x0806778f`, and inside shared `0x084ab19a`, `0x084ab1aa`). The shared grant routines are: seeds `0x084aafab`/`0x084aafba`/`0x084affd`, acorns `0x084ab171`/`0x084ab180`, rocks via direct AddRock `0x0804af41` and batch AddRocksAnimated `0x0804b1e9`. The Fun Land report's **verdicts are unaffected** (they rested on flags, not on the absence of grant calls), but its mechanism note is wrong and should not be cited.
- **VAR79 is byte var 121** (`0x02003a09`), not var index 79 — an early census in `g6_e.py` searched index 79 and returned empty; the correct index is used everywhere in this report.
- **Op 0x20** interaction-record pointer is at +0x0e, collision pointer at +0x0a (per Ghidra pass 1).
- **DFS caveat:** the per-room DFS in `g6_a.py` does not follow CALLs, so a room's listed terminals are its own code plus fall-throughs; shared tail code (e.g. `0x080dc4e3` LOAD scene 10, reached from 5/3 and 5/16 via the award tail) is not a room exit. The BFS in `g6_b.py` (following CALLs) found **no path** from any room entry to the three award sites — the awards are reached only through the entry-cutscene / menu-handler paths traced in §1, not through the main-loop dispatch the BFS models.
- **Text decoding:** via hamtools `text.read_stream`; variant `[fb 0f]` = Moonlight in the text-variant table at `0x08465e28` (45 entries/row; 0x0d Go Ham Rangers, 0x0e Flower Waltz, 0x0f Moonlight). The Ham-Jam grant text uses `[fb ff]` (variant resolved from var9: 8 = Moonlight, 7 = Flower Waltz).
- **Room identities** (5/2 Ghost Night, 5/7 dresser quiz, 5/9/5/33 mirror rooms, 5/23 carpet room, 5/30 top floor, 5/31 music room) are from the dialogue texts and their `dialogue.json` scene attributions, not from walkthroughs. No dialogue hits exist for "closet", "coffin", "wardrobe", "curtain", "stairs", or "cave" in the scene-5 text — the backlog's room labels for those locations are walkthrough labels, and the traced mechanisms (§3) do not depend on them.
- **What was not done:** no live play, no RAM verification, no repo writes, no logic encoding. All "unresolvable" verdicts are static: a live test could in principle reveal a persistent marker the static pass missed (e.g. a VAR that the client could read), but no flag exists for those locations in the script data.
