# Hula Island + Spat Tower — static Ghidra pass (2026-11-05)

Static-only pass for **HULA ISLAND and SPAT TOWER (scene 7)** in Hamtaro:
Ham-Ham Heartbreak (GBA, ROM `~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`,
HAMUTARO3). No emulator, no BizHawk, no live game state was touched. Nothing was
written to the repo xaldin31/HamHamPelago. Ghidra 12.1 + PyGhidra under
`~/workspace/tools/` with the pudii gba-ghidra-loader; hamtools project and
existing reports in `~/workspace/hamtaro/`. Selective make-func only — never full
auto-analysis, never Gradle.

Scripts: `~/workspace/hamtaro/g8_a.py` … `g8_r.py`. Raw outputs:
`/tmp/g8g.txt`, `/tmp/g8i.txt`, `/tmp/g8j.txt`, `/tmp/g8k.txt`, `/tmp/g8l.txt`,
`/tmp/g8m.txt`, `/tmp/g8n.txt`, `/tmp/g8o.txt`, `/tmp/g8p.txt`,
`/tmp/g8q.txt`, `/tmp/g8r.txt` (backed up to
`~/workspace/hamtaro/g8_outputs/` — a VM replacement (#16, 2026-11-06 02:03 UTC)
wiped /tmp mid-task; `g8g.txt` was regenerated from `g8_g.py` and the rest were
recovered from the workspace backup). Prior reports cited:
`ghidra_pass_2026-11-05.md`, `ghidra_pass2_2026-11-05.md`,
`funland_static_2026-11-05.md`, `boo_static_2026-11-05.md`,
`wild_static_2026-11-05.md`, `mapping_progress_2026-10-31.md`.

## Conventions

- Scene/subscene written N/M. **VARnn = byte var nn (decimal index,
  RAM 0x02003990 + nn)** unless marked wordVAR — **except VAR79, which is the
  HEX index 0x79 = 121 decimal (RAM 0x02003a09), the award selector** (this is
  the numbering correction from the open-questions sweep; prior prose used
  "VAR79" for the hex index). Flags are decimal throughout:
  FLAGnn = script flag nn (RAM 0x03002170 + (nn>>3), bit nn&7).
- op 0x0d = RELOAD subscene, 0x0e = LOAD scene, 0x46 = set flag, 0x1e = CALL,
  0x1d = SWITCH, 0x24 = MENU, 0x41 = read tile/NPC selector into VAR96,
  0x2d = SETVAR (var u16, value u8), 0x2e = SETWORDVAR (var u16, value u16),
  0x30/0x31/0x32 = branch on byte/word var (== / >= / <), 0x33 = BRFLAG,
  0x1c = NATIVE. VAR118 = pending learned word. Script PC 0x03002c50,
  flags 0x03002170, byte vars 0x02003990, word vars 0x0201d0b0.
- **"sel N" = 1-based index into the room's main-loop SWITCH target list
  (sel 1 = targets[0])**; menu items are 1-based positions. Verified
  against the SWITCH target lists in g8_q/g8_r (e.g. 4/13 Dizzy = sel 3,
  4/14 class entry = sel 4, 7/2 RELOAD 1 = sel 1, 7/1 RELOAD 2 = sel 2).
  The award selector VAR79 is the hex index 0x79 (see above).
- Area flags: 64 Clubhouse, 65 Sunny Peak, 66 Fun Land, 67 Sandy Bay,
  68 Boo Manor, 69 Wild Woods, 70 Spat Tower; pending flags 384–391 promote to
  area flags 64–70 (390 → 70 Spat).
- Resolution-flag quality bar: **single-write in the whole ROM, never cleared**
  (same as Oxnard 235, Arnie 240, candidate FLAG312 for Pashmina, FLAG326 for
  Flower Waltz, FLAG327 for Moonlight). Never use flags 263/264/265 (global
  learn-state) or 296 (treasure hunter) as resolution flags. Rock grants have no
  per-site flag. Never fill a location from a type guess or a name.
- **Traced fact** = decompile + walker + raw-byte agreement. **Hypothesis** =
  labelled as such. DFS/BFS shortest paths can combine branches infeasibly
  (e.g. the 4/8→RELOAD 4 return path, the 7/3 Pooie path through the epilogue
  branch); every path-derived claim lists its gates, and feasibility is flagged
  where a path requires contradictory VAR states.
- Item-get texts: `[f6 01]` = seeds, `[f6 02]` = acorns, `[f6 03]` = rocks,
  `[f6 ff]` = item. "You got [v2][f6 01]!" (0x0846c558, singular) /
  "You got [value77 03 06] [v1][f6 01]!" (0x0846c565, quantity = wordVAR6);
  acorns 0x0846c586 / 0x0846c593; rocks 0x0846c5b4; item 0x0846c644.
  "You learned [word]!" = 0x0846c67d.

## Verdicts at a glance

| Location | Verdict | Flag / mechanism |
|---|---|---|
| Dizzy for You (448) | **RESOLVABLE (candidate)** | FLAG324=1 @0x08096504, single-write, never cleared |
| Class B Rock Prize (450) | Mechanism traced, **no clean flag** | AddRock type 16 @0x0809621d (VAR141==4 branch) |
| Class A Rock Prize (451) | Mechanism traced, **no clean flag** | AddRock type 9 @0x080962f2 (VAR141==6 branch) |
| Dance Seeds (452) | Mechanism traced, quantity resolved, **no clean flag** | AddSeeds @0x08098a27; 10 seeds first (var6=10 @0x08097c4d), 3 on repeat (@0x08097c71) |
| Dock Sunflower Seeds (453) | Mechanism traced, **no clean flag** | AddSeeds 3-or-5 random via CALL 0x084ab0d8 @0x08090d1b; FLAG700 shared + cleared on 4/8 entry |
| Entrance Acorn (704) | **RESOLVABLE (candidate, caveat)** | FLAG449=1 @0x080c7af4 + 1 acorn via CALL 0x084ab171; only other write is a provably dead clear @0x080c6db6 |
| Left Rubble Pile (705) | **RESOLVABLE (candidate)** | FLAG470=1 @0x080caace, single-write, never cleared; 25 seeds first / 5 repeat |
| Right Rubble Pile (706) | **RESOLVABLE (candidate)** | FLAG471=1 @0x080caafe, single-write, never cleared; 25 seeds first / 5 repeat |
| Dresser Seeds (707) | **Unresolvable statically** | No seed grant / no Tack-Q dresser handler in scene 7; room identity open |
| Cave Rock Pile (708) | **Unresolvable statically** | No AddRock anywhere in scene 7 (direct or via subroutine) |
| defeat_spat | **No script flag marks the victory** | VAR209 2→3 @0x080ca932 ends the defeat cutscene; FLAG400 is epilogue + 2 other writers; FLAG202 is pre-fight Love Shot; FLAG134 has zero script writes |

Left/right assignment for the two rubble piles is OPEN (sel 12 = FLAG470,
sel 13 = FLAG471; which tile is left vs right needs the 7/3 tile-attribute map
or a live capture). All four candidates (FLAG324, FLAG449, FLAG470, FLAG471)
need a **user decision** before any repo write — none of them is applied here.

---

## 1. Hula Island's physical route (highest priority)

**TRACED FACT: Hula Island lives inside scene 4 (Sandy Bay) as subscenes
4/8 (dock), 4/10 (plaza), 4/11 (lobby), 4/13 (contest hall), 4/14 (green
room). It is NOT a separate scene and NOT a world-map destination.**
The world map has only 7 destinations (scenes 1–7); cursor dispatch is at
0x080cffa5 (SEL = byteVAR108, cursor N → scene N). Scene 4 has 20 subscenes,
4/0–4/19. Scene descriptor arrays: scene 4 @0x08466d00, scene 6 @0x084670a0,
scene 7 @0x084671e0, scene 8 @0x08466970 (= scene 0, confirmed alias),
scene 9 @0x08467260, scene 10 @0x084672b0 (table @0x08466944).
4/0 @0x08084300 is a router (MENU count=6 → RELOAD 1–19). 4/18 and 4/19 share
the stub entry 0x0804d420 (LOAD scene 10 only). No room in scene 4 loads any
scene other than 4, 9, or 10.

### 1.1 Outbound: Sandy pier 4/4 → Hula dock 4/8 (boat)

4/4 is the pier. Its main loop is SWITCH n=14. **Sel 8 handler @0x0808b0c5**
is the captain's sail dialogue:

- CALL 0x084a9eee, MENU [1,2,3,4], sel 1 (Hamha) →
  TEXT 0x08488b42 ("So, you lookin' to set sail for the island? … this one's
  free!"), SETVAR var135=2, MENU [7,8] (Yep-P/No-P), sel 1 (Yep-P) →
  TEXT 0x08488c56 ("All right, then! Let's ship out!"), coords wordVAR34–37,
  TEXT 0x08488786 ("OK! Anchors aweigh!"), CALL 0x0808c222,
  **RELOAD 8 @0x0808b238**.

A second sail trigger: sel 9 menu item 6 (Heyhoo, word 48) → 0x0808b3ac →
BR VAR135==0/4 → skip, else coords / TEXT 0x08488786 → **RELOAD 8
@0x0808b5d8**.

4/8 arrival texts confirm the dock: "And we've arrived!", "All ashore!
Be careful!", "So…you want to go back to the bay?". The captain's hibiscus
handoff is also in 4/8: FLAG174=0 @0x08090d45, LOAD scene 9 @0x08090d05.

**OPEN:** whether the captain's sail option is itself gated on the Sea
Captain reunion. The sel-8 handler flow is traced (menu → sail → RELOAD 8)
but no couple/reunion gate was found inside it. The Archipelago Access item
is "Sea Captain Reunited → Hula Island" (couple 6, awarded in 4/5 by an entry
cutscene gated VAR133==3), which is the logic gate; the script gate, if any,
is not pinned. Sandy Bay itself requires area flag 67 (world map).

### 1.2 Onward chain on Hula Island (DFS paths traced)

- 4/8 → **RELOAD 9** @0x080908fd (main-loop SWITCH n=7 sel 1: NATIVE
  0x080498f5, BRFLAG 12, coords, CALL 0x084abbbb) → 4/9
- 4/9 → **RELOAD 10** @0x08091515 (SWITCH n=9 sel 2: BR VAR429==2 → skip,
  CALL 0x084aba08, CALL 0x084a9fcc, SETVAR var173=0) → 4/10
- 4/10 → **RELOAD 11** @0x08092496 and **RELOAD 13** @0x080924d3 (gated on
  VAR52==4 and VAR145<2) → 4/11 / 4/13
- 4/11 → **RELOAD 14** @0x080934af (preceded by FLAG338=1 @0x080934ab) → 4/14
- 4/14 (green room) → **RELOAD 13** @0x0809821b (after the champions dance +
  FLAG685=1, FLAG1=0) → 4/13 (contest hall)
- 4/13 exits: **RELOAD 10** @0x08095c90 (main-loop SWITCH n=5 sel 2) and
  **RELOAD 14** @0x0809603b (after the contest cutscene, FLAG685=0,
  CALL 0x084a9ff2)
- 4/14 also RELOADs 11 @0x0809752c.

### 1.3 Return: Hula dock 4/8 → Sandy pier 4/4

4/8 → **RELOAD 4 @0x08090bd5** via main-loop SWITCH n=7, targets[6]
@0x080909f9 (sel 7) (BR VAR139==2 → menu [1,2,3,4,50,0], sel 1 Hamha →
… → RELOAD 4).
**Caveat:** the DFS path for this is a shortest path through shared code and
may combine branches infeasibly — the exact runtime trigger needs care. The
RELOAD-4 site itself is traced; the menu/branch conditions on the path are
not all verified feasible in one run.

### 1.4 The boat-ride room 4/17 is NOT the Hula transport

4/4 sel 7 handler @0x0808b017 (FLAG293=1, coords wordVAR34–37 = 72/216/112/216,
TEXT 0x08488736 "Wow… How beautiful!!!", MENU [10] Lookie) and sel 9 menu
item 5 (Lookie, word 10) both → **RELOAD 17** @0x0808b0c3 / @0x0808b3aa.
4/17 entry @0x08099c2c (8 cmds): CALL 0x08099c57 (entity setup; raw decode:
FLAG3=0, op 0x0a, 0x05, 0x04, CALL 0x084a9f14, op 0x06…), NATIVE 0x080499b5
@0x08099c32, SWITCH n=2 → CALL 0x084a9fcc → **RELOAD 4 @0x08099c55**.
So 4/17 is a scenic boat-ride cutscene that returns to the pier (4/4).
NATIVE 0x080499b5 (disassembled, g8_h) reads a u16 id from [r0], calls
0x08009754 and 0x08049948 — a generic play-animation/cutscene helper, 60 call
sites ROM-wide.

### 1.5 Room identities and the 4/4 entry cutscenes

- **4/8** = Hula dock (arrival/return boat, hibiscus handoff).
- **4/10** = plaza — mixed: Pashmina/Penelope chase entry cutscene
  (VAR145==0 → 0x080928ca: NATIVE 0x08049649, BR wordVAR1<104, SETVAR
  var145=1, TEXTs 0x0848c78c "Ookwaa, ookwaa!" … 0x0848c852 "Huh? Was that
  Penelope?") AND Hula dance NPCs ("Are you on vacation? I hope you know
  it's dance contest season", "You'll be awarded master status if you win
  the next stage", "It says: Red Hibiscus", "Something smells tropical").
- **4/11** = lobby ("Welcome! Please come in", "This way to the green room",
  "You two have 'the song' with you!! … go on in!", "If we don't hurry,
  we'll lose them…").
- **4/13** = contest hall stage. **4/14** = green room (mirror, B/A class
  entry). **4/15** = captain/actress private beach ("I'm the proud captain
  of the ferry, the S.S. Missis", actress "My own private beach",
  "Hamwood star"). **4/16** tiny ("Fl…flying!", FLAG303=1, FLAG695=1,
  RELOAD 4/8).
- **OPEN / fuzzy:** whether 4/9–4/11 are "Sandy" or "Hula" rooms. They serve
  double duty (Pashmina chase route AND Hula lobby route); the chain above is
  traced, the attribution is the open point.
- 4/4 entry cutscenes (not exits): BR VAR135==3 → 0x0808c247;
  BR VAR136==4 → 0x0808aaa3; BR VAR133==4 → 0x0808c3df (SETVAR var136=5,
  FLAG673=1, coords, TEXT 0x084885fc).

### 1.6 Op 0x2f (decoded by Ghidra, g8_f + g8_h)

Handler 0x0800328c; literals: operand buffer 0x030005e8, word-var base
0x0201d0b0, byte-var base 0x02003990. Op 0x2f (8 bytes: opcode + 7 operands
[flag, src u16, dst u16, len u16]): if operand[0]==0, copy `len` bytes from
byteVAR[src] to byteVAR[dst]; else call 0x080e5600 with word-var addresses
(×2). **At 4/13 entry (bytes `2f 00 28 00 ae 01 01 00`): VAR430 = VAR40
(1 byte copied).** Other op 0x2f sites in scene 4/7 (g8_g): 0x0808cceb,
0x0808cd3e, 0x08095b50 (4/13 entry), 0x08095f2b / 0x08096388 / 0x08096a58 /
0x0809725e / 0x0809810f (`2f 00 36 00 81 01 01 00` — VAR129 = VAR54, 1 byte),
0x080c8cf3 / 0x080c8d45 / 0x080c9619 / 0x080c9621 (word path, `2f 01 …`).
Op 0x47/0x48 handlers (Ghidra, g8_f) are entity-positioning ops, NOT var
ops: op 0x47 (0x08003bfc, 3 bytes) and op 0x48 (0x08003c30, 4 bytes) call
func_0x0800a6e4 / func_0x0800a720 / func_0x0800a73c with operand×0x10.
Op 0x49 (0x08003c6c, 3 bytes) writes operand[0]/operand[1] to two globals —
a 2-byte state set, not a var write.

---

## 2. Spat Tower room graph (scene 7)

Scene 7 has **8 subscenes, 7/0–7/7**. Entries: 7/0 @0x080c6c68 (router, MENU
count=4 → RELOAD 1, 2, 3, 7; FLAG16=1 @0x080c6c6d), 7/1 @0x080c6d90
(entrance, river + Hamapult 2), 7/2 @0x080c7f80 (garden + cave with locked
girl), 7/3 @0x080c9a60 (boss arena), 7/4–7/6 stub 0x0804d420 (LOAD scene 10
only), 7/7 @0x080cbc78 (transition room, RELOAD 2). Scene 7 rooms load 7, 9,
10 only. No room in scene 6 loads any scene other than 6, 7 (only 6/6), 2
(only 6/17), 9, 10.

### 2.1 Entry: Wild Woods 6/6 → LOAD scene 7

**TRACED FACT (DFS path, g8_c):** 6/6 entry → main loop SWITCH n=6, sel 3
@0x080b4ee0: SETVAR var18=16, CALL 0x084a9eee, MENU [1,2,3,4,61] (Putput),
SWITCH sel 1 → 0x080b4fd7: CALL 0x080be412, CALL 0x084ad5f5, CALL 0x084ac58d,
SEL=byteVAR140, SWITCH n=6 → sel 5 (VAR140==5 path) → 0x080b50ea: BRFLAG
422==1 → 0x080b5163, BR VAR19==3 → skip, CALL 0x080b60d6, MENU [7,8]
(Yep-P/No-P), sel 1 → 0x080b5191: CALL 0x084aeb8e, CALL 0x084ac58d,
CALL 0x080b60f4, coords wordVAR34–37 (232/168/192/168 then 232/96/232/120),
CALLs, **SETVAR var140=6 @0x080b5272**, FLAG421=0, CALL 0x084aa03a,
CALL 0x080be816, SETVAR var108=7, SETVAR var15=1, **LOAD scene 7
@0x080b5290**.

6/6 texts (inventor): "I am the invention king of the woods!! I'm currently
engineering a device that will hurl hamsters farther! And higher!", "A forked
branch! … I once used a branch like this to test the original Hamapult 1",
"The second ever Hamapult is born!! … this will allow you to send rocks
farther, and higher", "I've done it! The Hamapult 2… it's finished!!",
"As a token of my thanks, I'd like to lend you the Hamapult 2!", "You're
going to use it at the tower? … All right. It's time to launch the Hamapult
2! HAMMMMAAAAPULLLT!!". VAR140 writers: =1 @0x080b4d1a, =3 @0x080b4d2b,
=5 @0x080b4d38, =6 @0x080b5272 (launch), =2 @0x080b57ce, =4 @0x080b597d.

**Slingshot flag correction (from the Wild Woods pass):** the Slingshot quest
flag is **FLAG196=1 @0x080b57c5 (6/6), sole =1 site, never cleared** — NOT
FLAG192 (whose only site is in the hint-system chain). FLAG390=1 @0x080c103e
(6/14) is the *pending area flag* (390 → area flag 70 Spat Tower via the
promotion ladder @0x08051a8f), a different flag from the Slingshot itself.

**FLAG390 fragment — entry OPEN:** raw single set site @0x080c103e
(`46 86 01 01`), followed by JMP 0x080c0036 (bytes @0x080c1042:
`0c 36 00 0c 08`). Hex dump 0x080c1020–0x080c1100 (g8_e): the fragment sits
just before two near-identical item-grant subroutines @0x080c1047 and
@0x080c109e (each: CALL 0x084a9eee, MENU [1,2,3,4], SWITCH n=4 → targets
including 0x080c0571/0x080c058f/0x080c05da, then CALL 0x084ad707, FLAG172=1
@0x080c1072 / FLAG200=1 @0x080c10c9, FLAG413=0 / FLAG436=0, SETVAR var9=18
@0x080c1082 / =46 @0x080c10d9, CALL 0x084b1c43, TEXT 0x0846c644
"You got [v2][f6 ff]!", JMP 0x080c0036). Preceding bytes: op 0x08
@0x080c1030 (11 bytes), then three 0x00 bytes @0x080c103b–0x080c103d, then
FLAG390=1. **How execution enters the FLAG390 fragment is OPEN:** no walked
command targets 0x080c103e (referrer searches over [0x080c0f80,0x080c1100)
and [0x080c0e00,0x080c1047) found only SWITCH targets 0x080c1047/0x080c109e
from the 6/14 main SWITCH @0x080c0065, n=11 →
['0x80c04bf','0x80c04e4','0x80c0427','0x80c044d','0x80c0473','0x80c0499',
'0x80c05f3','0x80c0509','0x80c0540','0x80c1047','0x80c109e'], and CALLs to
0x080c10f5 from 0x080c080e, 0x080c087e, 0x080c0924, 0x080c0a72); the fragment
is entered by fall-through from the op-0x08 chain @0x080c1030 or from an
unwalked command — the chain's own entry was not traced. The 6/14 DFS from
entry to 0x080c103e returned NO PATH (fragment not in the walked command
set). Do not claim the Slingshot→FLAG390 trigger is traced. FLAG390 itself
is raw-confirmed single-write, never cleared.

### 2.2 7/1 entrance (river + Hamapult 2)

Entry @0x080c6d90: SETVAR var41=0, BR VAR204>=1, flag checks (429, 449, 474,
672), FLAG677=0, FLAG683=0, BR VAR140<6 → 0x080c6df7, CALLs 0x080c7350 /
0x080c6f30, BR VAR204<1. **FLAG474=1 @0x080c6dc2** is a first-entry stamp
(BRFLAG 474==1 → skip, else set). Main loop SWITCH n=13. Texts: "…A large
door is visible across the water", "…It can't be opened from here",
"Hmmm… At this rate, it doesn't look like we can cross over… If only we
could fly through the air… Whoosh!!", "OK! All systems are go! … With this
baby, sailing over this river and into the tower will be as easy as
algebra!" (Hamapult 2), "…Say, [name]. Since we've got it ready and all,
let's try out the Hamapult 2." Exits: **RELOAD 2 @0x080c77a9** (SWITCH sel
2 handler), **LOAD scene 9 (Boutique) @0x080c7c2e** (SWITCH sel 13 → menu
[1,2,3,4] sel 4 → coords, CALL 0x084ae77c, CALL 0x080c737c, CALL 0x084aa220,
SETVAR var33=6, LOAD 9), **RELOAD 7 @0x080c7d73** (SWITCH sel 7 → menu [13]
→ 0x080c7d0e: FLAG672–677=0, CALLs, RELOAD 7). LOAD scene 10 @0x080c6f29 and
0x080c7782; LOAD scene 7 @0x080c6f18. Flags written in 7/1's range:
FLAG429=0, FLAG449=0/1 (1 @0x080c7af4 — see §4, Entrance Acorn),
FLAG474=1 (@0x080c6dc2), FLAG672–677 (sets and clears), FLAG683=0/1
(1 @0x080c7ad6). VAR209=5 @0x080c775b (sel-1 handler: BR VAR207<5 →
0x080c7747, BR VAR209<4 → 0x080c775f, BR VAR209>=5 → skip, VAR209=5).

### 2.3 7/2 garden + cave (locked girl)

Entry @0x080c7f80: CALL 0x080c8331, CALL 0x080c8067, main loop SWITCH n=13.
Texts in cmd order (g8_g): minion guard ("What, fpfht!? I'm on duty, ptpht!
Talk not to me, fpfht!", "Stop messing with Lord Spat's private garden,
fpfht!", "Gyuuwaaaan! … But you won't get by me like that, fpfht!"),
painting NPC ("That was the smell of paint.", "We were painting the tower
recently, and the smell of the paint hasn't completely gone away…"),
cave girl ("You heard a girl's voice from inside the cave? … The girl who's
locked in there is my precious sweetheart… Spat has her locked away in
there…", "You have to let us in so we can confront Spat", "Why would you
[word 03] me? Use this time to think of a way to beat Spat and rescue my
sweetie!", "Such a [red]mega-Q[normal] robot is completely unbeatable. …
I wonder what that [f6 30] thing Spat mentioned is.", "Oh! Could the
[f6 30] be…", "Yeah… I'm sure I heard that some hamster named Harmony makes
them."), gate puzzle ("Don't solve that puzzle… That will open the gate and
keep it that way!", TEXT 0x849faa5; "I guess solving that puzzle opens the
door permanently.", TEXT 0x849fb6f; "The switch appears broken.",
TEXT 0x84a089b; "Do not touch, pfpthth! This puzzle will unlock the door
permanently, so it's unsolvable!! Don't even try!! Pfpth!!",
TEXT 0x084a0607), "What a creepy flower…" (TEXT 0x084a0525), Spat's orders
("Heh heh heh heh… I'm not unprepared for you this time, pfpth!",
"Hey! I'll be unavailable for a while because I got to unpack my secret
weapon, pfpth! Don't let anyone pass!"), "Aaaahhh! You did it, fpfht!
Lord Spat's not gonna be happy with me" (TEXT 0x849fb1a).

Exits: **RELOAD 1 @0x080c8435** (SWITCH sel 1), **RELOAD 3 @0x080c8465**
(SWITCH sel 2: CALL 0x0805727e, coords, CALL 0x084aa220, RELOAD 3).
LOAD scene 10 @0x080c802e, LOAD scene 7 @0x080c8018, LOAD scene 9 @0x080c84a1.
Word menus: MENU count=11, count=5, count=6 in range. Flags (see §7 for
meanings): FLAG329=1 @0x080c8b61, FLAG431=1 @0x080c8cdf, FLAG432=1
@0x080c8ab3 — all three raw-confirmed single-write, never cleared.

### 2.4 7/3 boss arena

Entry @0x080c9a60: CALL 0x080caf07 (SETVAR var41=0, FLAG680=0, FLAG685=0,
FLAG687=0, FLAG681=0), CALL 0x080caf1c, **BR VAR209==3 → 0x080ca93e**
(epilogue, see §6), else main loop (PLAYERLOOP @0x080c9a89, OP41,
BR VAR96==4/2/3/5, SWITCH n=13 → ['0x80c9c9f','0x80c9d03','0x80ca067',
'0x80c9d1e','0x80c9f55','0x80ca471','0x80c9d72','0x80c9dad','0x80ca00c',
'0x80c9e29','0x80c9e63','0x80c9e9d','0x80c9ef9']). The fight sequence itself
is §6. Exits: RELOAD 2 (back to garden), LOAD scene 10 @0x080c9b32 and
0x080ca93c, LOAD scene 7 @0x080c9b21, LOAD scene 9 @0x080c9e27. Flags in 7/3:
FLAG233=1 (@0x080ca814), FLAG400=1 (@0x080ca9f8, epilogue), FLAG433=1
(@0x080cae89), FLAG438=1 (@0x080c9ff7, @0x080ca3c2; =0 @0x080c91e4),
FLAG446=1 (@0x080cae85), FLAG470=1 (@0x080caace), FLAG471=1 (@0x080caafe),
FLAG672=0, FLAG679=0 (5 sites), FLAG680=1 (@0x080ca2a3, @0x080ca582,
@0x080ca5ad), FLAG684=0/1, FLAG685=1, FLAG686=0/1, FLAG687=1, FLAG688=0.
WORD VAR118=64 (Pooie) @0x080ca81d.

### 2.5 7/7 transition room

Entry @0x080cbc78: CALL 0x080cbd42 (BRFLAG 400==1 → 0x080cbd4f; else op 0x0a;
RETURN — both branches op 0x0a, effectively a no-op check), CALL 0x080cbc8c
(entity setup subroutine: FLAG3=0, op 0x05/0x04, CALL 0x084a9f14, op 0x06/
0x05/0x35, op 0x18×3, op 0x35, op 0x05, BRFLAG 429, op 0x15/0x14 pattern,
CALL 0x080cbd54, NATIVE 0x08049835, **SETVAR var40=7 @0x080cbd3d**, RETURN),
CALL 0x084a9fcc, **RELOAD 2 @0x080cbc8a**. No texts under root 7.7 in the
walker text inventory. **Identity OPEN — do not assign it a name: it is NOT
established as the "George room" or the "cave".** It is a transition room
that immediately reloads the garden (7/2).

### 2.6 Traversal summary

7/1 → RELOAD 2 → 7/2 → RELOAD 3 → 7/3 → RELOAD 2 → 7/2 (back). 7/0 router
reaches 1, 2, 3, 7 directly. 7/1 → Boutique (scene 9) via LOAD 9 @0x080c7c2e;
7/2 → Boutique via LOAD 9 @0x080c84a1; 7/3 → Boutique via LOAD 9 @0x080c9e27.

---

## 3. The 5 Hula Island backlog overworld locations

### 3.0 The contest machine (VAR141 / VAR52) — shared by all five

VAR141 writers (whole ROM, g8_d): =3 @0x08096194 (4/13), =5 @0x08096263
(4/13), =7 @0x08096338 (4/13), =8 @0x08097bdd (4/14), =1 @0x080980ae
(4/14), =2 @0x0809815b (4/14), =4 @0x08098181 (4/14), =6 @0x080981a7 (4/14).

**Green room 4/14 class entry (DFS paths, g8_g):** entry BR VAR52==0 →
0x08097a57 (first-entry cutscene: TEXTs 0x0848ee88, 0x0848eedf, 0x0848ef06,
SETVAR var52=1 @0x08097b32). Main loop SWITCH n=7; sel 4 @0x0809768a →
BRFLAG 684==0, BR VAR141==8 → 0x08097727, else MENU [1,2,3,4] → sel 1 →
TEXT 0x0848f286, TEXT 0x0848f298 ("Are you entering the hula dance
contest?!?"), BR VAR141>=1, TEXT 0x0848f339 ("Your dance is ready?"),
MENU [7,8], sel 1 → SETVAR var384=4, NATIVE 0x08039aed, op 0x2f
(VAR129=VAR54), NATIVE 0x080393bd, NATIVE 0x08039b15, BR VAR141<3 →
0x0809815b (**VAR141=2**), BR VAR141<5 → 0x08098181 (**VAR141=4**), further
→ **VAR141=6** @0x080981a7. So the green room advances VAR141 1→2→4→6
(class entry progression). VAR141=8 @0x08097bdd is set in the 4/14 main
loop when VAR141==7 (after TEXT 0x0848f897 "I always thought that you two
could be the new champions! … congrats!"). VAR141=1 @0x080980ae is in the
same region (post-win advance).

**Class mapping CONFIRMED by the adjacent class-entry texts** (not by the
prize texts alone — both prize texts say "[f6 03]"):
- VAR141=4 @0x08098181 → TEXT 0x0848f463 @0x0809818a: "You're participating
  in the B Class for advanced dancers. That'll be three [v1][f6 01]!"
  — **VAR141==4 is the B Class entry.**
- VAR141=6 @0x080981a7 → TEXT 0x0848f4b5 @0x080981b0: "The next class is
  the A Class for experts. … That'll be five [v1][f6 01]!"
  — **VAR141==6 is the A Class entry.**

**Contest entry gate — RESOLVED (was open at the start of this pass):**
4/13 entry op 0x2f copies VAR40→VAR430 (see §1.6); BR VAR430==14 →
0x08095d61 (contest entry cutscene; sole referrer into 0x08095d61 — the only
other referrers in [0x08095d61,0x08096000) are internal branches).
**VAR40=14 is set @0x08098506 in the 4/14 dance subroutine 0x080984ee**
(CALL 0x0809850f, BR VAR41==3 → 0x08098506, BRFLAG 16==0 → 0x08098506,
op 0x3d, SETVAR var40=14, FLAG3=0, RETURN). So: complete the green-room
dance step → VAR40=14 → enter 4/13 → contest cutscene. VAR40 is a shared
last-stamped-subscene register (writers all over the ROM: =14 @0x080670ed /
0x0806711c / 0x08067391 Sunny, @0x0807e337 / 0x0807e33c Fun Land,
@0x08098506 green room, @0x08099edf 4/16, @0x080a2004 Boo, @0x080c0377
Wild Woods 6/14, @0x081f9683; other values 0–37 elsewhere). The 4/13 copy
means the branch fires iff VAR40==14 on entering 4/13, which the green-room
dance stamps. **Caveat:** the exact dance-step trigger (which menu/selector
sets VAR41=3) is not pinned; the stamp site itself is traced.

**Contest flow in 4/13 (DFS path, g8_g):** entry → (VAR430==14 branch) →
0x08095d61: TEXT 0x0848db96 ("It has begun! Let the dancing begin!!"),
BR VAR141==8 → 0x08096350, BR VAR141==6 → 0x08095dbc (A-class intro TEXTs
0x0848dbf2 "In the A Class," / 0x0848dc05 "our dancers will try to outshine
the others with twinkling toes and romantic rhythms!"), BR VAR141<6 →
0x08095dd8; dance rounds with NATIVE 0x080393bd + CALL 0x080d45f9,
VAR141==6 branches @0x08095e2b/0x08095e95/0x08095f9d/0x08095fa7/0x08095fdf;
SETVAR var384/var385/var389, FLAG489=1/0, FLAG641=1; prize branch
@0x080960cc: BR VAR141==6 → 0x08096272 (A-class prize), BR VAR141==4 →
0x0809619d (B-class prize), else → Orange Hibiscus (TEXT 0x0848def0 "this
very rare orange hibiscus!", TEXT 0x0848df13 "Go on! Take it!", SETVAR
var9=20, CALL 0x084b1c54, TEXT 0x0846c644 "You got [v2][f6 ff]!",
FLAG174=1 @0x0809617f, then VAR141=3 @0x08096194).

VAR52 writers in scene 4 (g8_d): =5 @0x08091fec (4/9), =4 @0x08092a4f
(4/10), =3 @0x08093474 (4/11), =6 @0x080951c4 (4/12 Pashmina award), =1
@0x08097b32 (4/14), =2 @0x08097f9a (4/14). VAR52 is a Sandy/Hula
progression var.

Grant helpers used below: CALL 0x084b1c54 = shared item-get banner helper
(first commands op 0x19, op 0x02, op 0x38, op 0x19, JMP 0x084b80ac; exact
semantics not decoded — do not over-claim). CALL 0x0804def2 = script
subroutine (bytes `1e 6b 84 4b 08 1c 01 94 04 08 07 99…` = CALL 0x084b846b,
NATIVE 0x08049401…); its exact item-grant semantics are not decoded — the
Ghidra decompile attempt on it as Thumb produced garbage, correctly,
because it is script bytecode. Only 3 CALL sites ROM-wide: 0x080758fd
(Fun Land), 0x080964e8 (Dizzy for You), 0x080aef9d (Boo).

### 3.1 Dizzy for You (id 448, gift) — RESOLVABLE (candidate)

**FLAG324=1 @0x08096504, single-write raw-confirmed, never cleared.**
Flow: 4/13 main-loop SWITCH n=5 sel 3 → 0x08095c98 MENU [1,2,3,4] → sel 1
→ 0x080963ff: CALL 0x084ad5f5, CALL 0x08096f09, CALL 0x084ac612,
CALL 0x084b6f29, BRFLAG 324==1 → 0x0809651e (skip), TEXT 0x0848e132
("Hamha! Thanks for coming!"), TEXT 0x0848e157 ("Are you here for the hula
contest?"), MENU [7,8], sel 1 (Yep-P) → CALL 0x084aebaa, CALL 0x084ac612,
CALL 0x084b6f29, TEXT 0x0848e1ac ("Is this your first time in the hula
contest? … Then take this. Please."), **SETVAR var9=3 @0x080964e4**,
CALL 0x0804def2 @0x080964e8, **FLAG324=1 @0x08096504**. Following texts
confirm the gift: TEXT 0x0848e213 ("This is the music used in the hula
contest! … gets you into the green room!"). Same quality as FLAG312/326.
**Needs a user decision before any repo write; NOT applied here.**

### 3.2 Class B Rock Prize (id 450, event, Rock) — mechanism traced, no clean flag

Prize branch VAR141==4 → 0x0809619d: TEXT 0x0848df25 ("this very rare
[f6 03]! This one's not so easily found!"), TEXT 0x0848df13, SETWORDVAR
var6=1, CALL 0x084b1c54, TEXT 0x0846c5b4 ("You got [v2][f6 03]!"),
**AddRock type 16 @0x0809621d**, then VAR141=5 @0x08096263. The class
mapping is confirmed (§3.0): VAR141==4 is the B Class entry. No per-site
flag; the only flags in that branch flow are shared (FLAG489/641).
Rock grants have no per-site flag by design. **Unresolvable by a set-only
flag; would need transient scene-context detection or a ROM-patch design**
(same standing position as other rock locations). Rock type names are not in
the KB (metadata @0x08465e48 unresolved); report the type as a number (16).

### 3.3 Class A Rock Prize (id 451, event, Rock) — mechanism traced, no clean flag

Prize branch VAR141==6 → 0x08096272: TEXT 0x0848df5b ("a mysterious
[f6 03]! This one's not so easily found!"), TEXT 0x0848df13, SETWORDVAR
var6=1, CALL 0x084b1c54, TEXT 0x0846c5b4, **AddRock type 9 @0x080962f2**,
then VAR141=7 @0x08096338. VAR141==6 is the A Class entry (§3.0). Same
unresolvable-by-flag conclusion as Class B.

### 3.4 Dance Seeds (id 452, gift) — mechanism traced, quantity resolved, no clean flag

**AddSeeds @0x08098a27** in 4/14 (operand 0x0804adc9), reached via the
green-room post-win flow (DFS path, g8_g): 4/14 entry → CALLs 0x08098358 /
0x08098369 → BR VAR41==5 checks → CALL 0x084a9f14 → CALL 0x08098752 →
BRFLAG 703 → BR VAR41==5/==4 → BR VAR52==0 / >=2 → BR VAR40==13 →
0x080988e3 → CALL 0x0809895f → BR VAR41>=1 → CALL 0x08098989 →
BRFLAG 16 → CALL 0x084b1c54 → TEXT 0x0846c565 → AddSeeds. The quantity is
set upstream in the same flow, at the VAR141>=8 branch @0x08097c16:
- VAR55<3 branch: TEXT 0x0848f8ff ("Thanks, champs! That was a great
  performance. Truly moving! Here's your prize. Thanks again."),
  **SETWORDVAR var6=10 @0x08097c4d**, CALL 0x080989c4.
- VAR55>=3 branch: TEXT 0x0848f992 ("Thanks, champs! But, that dance…
  it was so…old! …H…ha ha ha! Here you go."), **SETWORDVAR var6=3
  @0x08097c71**, CALL 0x080989c4.
Then CALL 0x084ac472, CALL 0x084b7393, TEXT 0x0848f970 ("I've got one more
favor to ask!") and onward to AddSeeds. So **Dance Seeds = 10 seeds first
(VAR55<3), 3 seeds on repeat** — the guide's "ten seeds" is confirmed by
the script, not just the guide. **No flag is set by the grant** (no FLAG
write on the DFS path to 0x08098a27). **Unresolvable by flag** (same class
as the rock prizes).

### 3.5 Dock Sunflower Seeds (id 453, item) — mechanism traced, no clean flag

4/8 handler @0x08090d07: BRFLAG 700==1 → 0x080cce (skip), **FLAG700=1
@0x08090d0f**, CALL 0x084ae6de, op 0x3b, **CALL 0x084ab0d8 @0x08090d1b** →
seed helper (op 0x50 random, BR VAR96==1 → SETWORDVAR var6=5, else
SETWORDVAR var6=3, JMP 0x084aafba → CALL 0x084ab0fe, CALL 0x084b1c54,
BR wordVAR6==1 → TEXT 0x0846c558 / TEXT 0x0846c565, **NATIVE AddSeeds
0x0804adc9**). So the dock pickup grants **3 or 5 seeds, random**, on first
use per visit. **FLAG700 FAILS the bar:** 5 set sites + 5 clear sites
ROM-wide (raw: =0 @0x08059b84, =1 @0x0805a32a, =0 @0x0807b6a1, =0 @0x0807bbff,
=1 @0x0807be51, =1 @0x0807c04d, =0 @0x08090701, =1 @0x08090d0f, =0 @0x080aedb9,
=1 @0x080aedf2), and 4/8's entry **unconditionally clears it** (FLAG700=0
@0x08090701, reached on every entry via both the JMP @0x080906f8 and the
fall-through from FLAG679=1 @0x080906fd) — the pickup respawns each visit.
**Unresolvable by flag.**

### 3.6 Already-resolved Hula location (for completeness)

Orange Hibiscus (id 449): **FLAG174=1 @0x0809617f**, C-class prize branch
(VAR141 neither 4 nor 6): TEXT 0x0848def0 ("this very rare orange
hibiscus!"), TEXT 0x0848df13, SETVAR var9=20, CALL 0x084b1c54,
TEXT 0x0846c644, FLAG174=1, VAR141=3 @0x08096194. (FLAG174 is single-set
but IS cleared elsewhere — @0x0808b4cd, @0x08090d45; already in
locations.json.)

### 3.7 Other 4/13–4/15 flags (not backlog locations)

- **FLAG319=1 @0x080967da** — single-write raw-confirmed, never cleared:
  main-loop SWITCH n=5 sel 5 → 0x08095d0f → MENU [1,2,3,4,48,0] sel 1 →
  0x080967a8: CALLs, SETVAR var18=16, TEXT 0x0848e731 ("Gu…"), BRFLAG
  319==1 → back, CALL 0x084b4567, TEXT 0x0848e737 ("??? Maybe he didn't
  hear…"), FLAG319=1. Context is an NPC interaction (judge/audience
  member?), not a backlog location — **meaning open; do not assign.**
- **FLAG402=1 @0x08097a4e** (4/14 first-entry flow, after the champions-dance
  cutscene, CALL 0x08098955) — **FAILS single-write** (2 set sites:
  0x0804da49 unlock fragment + 0x08097a4e). Not a resolution flag.
- **FLAG702/703** (4/14): 4 sets + 4 clears each (FLAG702=1 @0x0809830f,
  FLAG703=1 @0x0809832d). Shared, not clean.
- **4/15 AddRock type 14 @0x08099181** (operand 0x0804af41, wordVAR6=1
  @0x08099165): main-loop SWITCH n=8 sel 8 → menu [1,2,3,4] sel 2 →
  0x08099144: BRFLAG 701==1 → skip, BR wordVAR11<50 → 0x08099160,
  CALL 0x084ad707, SETWORDVAR var6=1, **FLAG701=1 @0x0809916a**,
  CALL 0x084ab350, CALL 0x084b1c54, TEXT 0x0846c5b4, AddRock. FLAG701 has
  5 set sites + 2 clears — shared, NOT clean. This is a Sandy Bay beach
  rock pile, not a Hula backlog item; which named Sandy location it is was
  not assigned — do not guess.

---

## 4. The 5 Spat Tower backlog overworld locations

Grant-helper subs used below (g8_m): **0x084aafab** = AddSeeds helper
(CALL 0x084ab0fe, CALL 0x084b1c43, JMP 0x084aafc4; BR wordVAR6==1 →
TEXT 0x0846c558, else TEXT 0x0846c565, **NATIVE AddSeeds 0x0804adc9**;
22 CALLers ROM-wide, 4 in scene 7). **0x084ab171** = AddAcorns helper
(CALL 0x084ab206, CALL 0x084b1c43, JMP 0x084ab18a; BR wordVAR6==1 →
TEXT 0x0846c586 "You got [v2][f6 02]!", else TEXT 0x0846c593,
**NATIVE AddAcorns 0x0804b3b5**; 4 CALLers: 0x080a4aec, 0x080bcfec,
0x080be048, 0x080c7afd). **0x084ab0d8** = random-quantity seed helper
(op 0x50, BR VAR96==1 → var6=5 else var6=3, JMP 0x084aafba → AddSeeds).
AddAcorns natives ROM-wide: exactly 5 sites (0x080548ff, 0x08059fbe,
0x0806778f, 0x084ab19a, 0x084ab1aa). AddSeeds natives: 8 sites (0x080548f5,
0x08088c04, 0x08098a27, 0x080daf5d, 0x084aafd4, 0x084aafe4, 0x084ab017,
0x084ab027). AddRock natives: 19 sites, **none in scene 7** (direct or via
any grant-sub CALL — no scene-7 callers for any rock-grant subroutine).

### 4.1 Entrance Acorn (id 704, item) — RESOLVABLE (candidate, with a caveat)

7/1 sel-8 handler @0x080c7930: MENU [1,2,3,4] @0x080c7947, SWITCH n=4
@0x080c7951 → item 2 (Hif-hif) → **0x080c7ad1**: CALL 0x084ad6a0,
FLAG683=1, op 0x35, op 0x3b, BRFLAG 449==1 → 0x080c7b07 (repeat path:
op 0x50 random, SEL=byteVAR0, SWITCH n=2 → SETWORDVAR var6=3 @0x080c7b1c
or var6=5 @0x080c7b26, CALL 0x084aafab → AddSeeds 3 or 5), else
**FLAG449=1 @0x080c7af4**, **SETWORDVAR var6=1 @0x080c7af8**,
**CALL 0x084ab171 @0x080c7afd** (acorn helper → TEXT 0x0846c586
"You got [v2][f6 02]!", NATIVE AddAcorns 0x0804b3b5), JMP main loop.
So: first Hif-hif use at this tile grants **1 acorn + FLAG449=1**; repeats
grant 3 or 5 seeds instead. (The acorn is collected with Hif-hif from a word
menu, not by walking into it — the tile offers a [1,2,3,4] menu.)

**FLAG449 raw census: exactly 2 sites** — set @0x080c7af4, clear @0x080c6db6
(7/1 entry). **The clear is DEAD in effect:** 0x080c6dba BRFLAG 449==1 →
0x080c6dc6 jumps over it, so FLAG449=0 @0x080c6db6 executes only when the
flag is already 0 — it can never change a 1 to a 0. So FLAG449 is
effectively never cleared, but it has a clear *site*, so it fails the
letter of the single-write/never-cleared bar. **Candidate with that caveat;
needs a user decision.** (The other 7/1 seed spot is NOT a backlog item:
handler @0x080c7bab — BRFLAG 677==1 → skip, FLAG677=1, CALL 0x084ae6de,
op 0x50, var6=3 or 5, CALL 0x084aafab — but FLAG677 is cleared
unconditionally on every 7/1 entry (FLAG677=0 @0x080c6dd2), so it is a
per-visit repeatable seed spot.)

### 4.2 Left Rubble Pile (id 705) / Right Rubble Pile (id 706) — RESOLVABLE (candidates; left/right assignment OPEN)

Two structurally identical seed-grant handlers in 7/3, reached from the
main-loop SWITCH n=13:

- **Sel 12 handler @0x080c9e9d** → item 2 (Hif-hif) → **FLAG470 handler
  @0x080caab4**.
- **Sel 13 handler @0x080c9ef9** → item 2 (Hif-hif) → **FLAG471 handler
  @0x080caae4**.

Each sel handler: op 0x45, NATIVE 0x08049649, BR wordVAR1<129 → 0x080c9ed4 /
0x080c9f30 (MENU [1,2,3,4,13] → SWITCH n=5 → [0x80caa0c, 0x80caab4 /
0x80caae4, 0x80caa34, 0x80caa2a, 0x80caa3e / 0x80caa79]) else MENU [1,2,3,4]
→ SWITCH n=4 → [0x80caa0c, 0x80caab4 / 0x80caae4, 0x80caa20, 0x80caa2a].
In both menu variants, **item 2 (Hif-hif) → the seed-grant handler**:

- 0x080caab4: CALL 0x084ad707, op 0x3b, SETWORDVAR var6=5, BRFLAG 470==1 →
  0x080caad2 (skip), SETWORDVAR var6=25, **FLAG470=1 @0x080caace**,
  CALL 0x084aafab (AddSeeds helper → TEXT 0x0846c565 "You got [value77 03
  06] [v1][f6 01]!", NATIVE AddSeeds 0x0804adc9), FLAG684=0, FLAG685=1,
  JMP main loop.
- 0x080caae4: same shape, **FLAG471=1 @0x080caafe**, FLAG686=0, FLAG687=1.

So each pile grants **25 seeds first time, 5 seeds on repeat**.
**FLAG470/471 raw census: exactly ONE site each, zero clears — both CLEAN
single-write never-cleared flags**, same quality as Oxnard 235 / Arnie 240.
**Left/right assignment is OPEN:** sel 12 = FLAG470, sel 13 = FLAG471, but
which tile is the left pile vs the right pile needs the 7/3 tile-attribute
map or a live capture. Do not assign them from the sel numbers.

**Guide discrepancy — the guide's requirement is contradicted by the
trace:** locations.json says the rubble piles require Stickie (word 13).
The script says the seed grant is on menu item 2 (**Hif-hif**), in both
menu variants. Stickie (item 5, offered only in the [1,2,3,4,13] menu,
shown when wordVAR1<129) routes to 0x080caa3e / 0x080caa79, which set
FLAG684=1 / FLAG686=1 with **no grant**. The sel-10/sel-11 handlers
(VAR209>=5 gated, i.e. post-fight) also offer Stickie → FLAG684/686.
So: Hif-hif grants the seeds, Stickie sets a different flag. The guide may
describe a different interaction (e.g. Stickie clears the rubble visually),
or the menu-result convention could differ here — but the 1-based-position
convention was live-verified in 4/4's menu, and the SWITCH target lists
here are position-based (n=4 for 4 items, n=5 for 5 items). **Needs live
verification before the requirements in locations.json are changed.**
The handlers themselves have no VAR209 gate — the "after the fight"
condition in the guide is not visible in script (the tiles may be
unreachable pre-fight, or the guide's claim may rest on something else).

### 4.3 Dresser Seeds (id 707, item) — Unresolvable statically

No AddSeeds in 7/2/7/3/7/7 except the FLAG470/471 rubble handlers (§4.2)
and the 7/1 seed spots (§4.1); no Tack-Q dresser handler with a flag was
found anywhere in scene 7 (the Tack-Q menu items in 7/3 route to shared
subs 0x084ad8bc / 0x084ad9d3, which grant nothing). The "post-game couple
room" / "George room" has no established script identity in scene 7: 7/7
is a transition room (§2.5), and 9/4 is George's room — but that is
Boutique Ham (scene 9), not Spat Tower. **No flag candidate; mechanism
unknown from static evidence.**

### 4.4 Cave Rock Pile (id 708, item, Rock) — Unresolvable statically

**No AddRock anywhere in scene 7** — zero direct natives in
0x080c6c68–0x080cbe00, and zero scene-7 callers for any rock-grant
subroutine (g8_m). The 19 AddRock sites are all in scenes 1–6. Rock grants
have no per-site flag by design. **Unresolvable statically.**

### 4.5 Single-write flags in scene 7 whose meanings are NOT backlog locations

See §7. In particular do NOT assign FLAG329/431/432 (7/2) or FLAG433/446
(7/3) or FLAG474 (7/1) to Entrance Acorn / rubble / dresser / cave rock —
their meanings are pinned to NPC/puzzle/entry events (§7), not to pickups.

---

## 5. Word lessons in Hula Island / Spat Tower, and genuine gates

Lesson-subroutine pattern (traced in all cases below): a per-word subroutine
— BRFLAG &lt;wordflag&gt;==1 → skip; CALL 0x084aadf7; FLAG233=1;
VAR118=&lt;id&gt;; SETVAR var9=&lt;id&gt;; CALL 0x084b1c32;
TEXT 0x0846c67d "You learned [word]!". The word flag itself is set natively
by Ham_ApplyPendingLearnedWord (0x0803369c), not by script — which is why
flag 134 (Pooie) has zero script writes. Word flags (data/words.json):
Hulahula 51 → flag 121; Pooie 64 → flag 134; Libert-T 65 → flag 135;
Swellie 86 → flag 156; Tuggie 44 → flag 114; Hamcheer 74 → flag 144;
Greatchu 82 → flag 152; Dazzlie 17 → flag 87; Snorklie 21 → flag 91.

### 5.1 Pooie (64) — in Spat Tower 7/3, gated on VAR209==2 and FLAG680

VAR118=64 @0x080ca81d, in the post-fight defeat sequence (§6). Reached via
main-loop SWITCH sel 1 → 0x080c9c9f: BRFLAG 680==1 → 0x080c9cce:
BR VAR209==2 → 0x080c9c1a: SETVAR var429=1, SEL=byteVAR174, SWITCH n=6 →
sel 4 → SETVAR var429=0, SETVAR var430=0, JMP 0x080ca5b7 → defeat sequence
→ FLAG233=1 @0x080ca814, CALL 0x084aadf7, **VAR118=64 @0x080ca81d**.
Gates: **VAR209==2 and FLAG680==1** (FLAG680 is set @0x080ca2a3 /
@0x080ca582 / @0x080ca5ad during the fight intro). VAR174 writers: =1
@0x080b40fe (6/5), =2 @0x080b43d6 (6/5) — VAR174 is set in Wild Woods 6/5,
read in 7/3. **Caveat:** the DFS path to Pooie goes through the VAR209==3
epilogue branch first (a DFS artifact combining branches); the Pooie
sequence itself (0x080ca5b7→0x080ca932) is a contiguous fall-through region,
so the site and gates are traced but the exact runtime path (which sel /
VAR174 value) needs live confirmation.

### 5.2 Hulahula (51) — NOT in Hula Island

Sole site **0x080b277a in Wild Woods 6/1** (subroutine @0x080b2765:
BRFLAG 121==1 → skip; SETVAR var41=2, CALL 0x084aadf7, FLAG233=1,
VAR118=51, SETVAR var9=51, "You learned [word]!"). **Gated on FLAG121==0.**
Root 6.1; surrounding texts are 6/1 NPC dialogue (a wife waiting for her
husband — "You! I thought I told you to hurry home…"). Do not claim a
Hula lesson location from the name.

### 5.3 Libert-T (65) — NOT in Spat Tower

Sole site **0x080668a2 in Sunny 2/14** (subroutine @0x0806688c: BRFLAG
135==1 → skip; CALL 0x084aadf7, NATIVE 0x0804cef5, FLAG233=1, VAR118=65,
SETVAR var9=65). **Gated on FLAG135==0.** Root 2.14; texts: "Whew…
[word 41] at last!" (0x08476bab), "Thank you so much. Let's hurry for
home!" (0x08476bc1). **This corrects locations.json, which lists Libert-T
in Spat Tower with confidence "guess".**

### 5.4 Swellie (86) — NOT in Spat Tower

Two sites. The concrete in-room site is **0x080ce410 in Boutique Ham 9/4**
(George room; subroutine @0x080ce3ff: BRFLAG 156==1 → skip; CALL 0x084aadf7,
FLAG233=1, VAR118=86, BRFLAG 400, CALL 0x080d01c4, CALL 0x080cda3c,
CALL 0x084aae46, SETVAR var9=86, CALL 0x084b1c32, TEXT 0x0846c67d),
**gated on FLAG156==0**. Surrounding texts are the George couple dialogue
("Eeeek! George! That's embarrassing!", "Sorry, sweetie.", "It's OK,
George."). The second site, **0x080d0777**, is a generic helper (loop:
SETVAR var96=1, OP41, NATIVE 0x0803369d, NATIVE 0x08049401, BR VAR96==86 →
VAR118=86, RETURN) — a shared word-teaching subroutine whose caller
determines the room; the concrete in-room site is 9/4. **This corrects
locations.json, which lists Swellie in Spat Tower with confidence "guess".**

### 5.5 Other lessons in the Hula rooms (scene 4)

- **Tuggie (44)** — 4/13, VAR118=44 @0x080969bf. **Genuine gate, traced:**
  main-loop SWITCH n=5 sel 5 → 0x08095d0f → MENU [1,2,3,4,48,0] sel 1 →
  0x08096832: SETVAR var18=16, CALLs, **BRFLAG 312==1 → skip**,
  **BRFLAG 306==1 → 0x0809694e**, SEL=byteVAR146, NATIVE 0x08049401,
  SWITCH n=3 → sel 2 → TEXT 0x0848ead1, TEXT 0x0848e731, BRFLAG 114==1 →
  back, FLAG233=1 @0x080969b6, CALL 0x084aadf7, VAR118=44. Gated on
  FLAG312==0 (before the Pashmina award) and FLAG306==0 and FLAG114==0.
- **Hamcheer (74)** — 4/14, VAR118=74 @0x080978f0. Site traced; no gate was
  established in this pass — do not invent one.
- **Greatchu (82)** — 4/10, VAR118=82 @0x08092c34, requires VAR141>=5
  (from the earlier session's trace).
- **Dazzlie (17)** — 4/15, VAR118=17 @0x080994bd. Site traced; gate open.
- **Snorklie (21)** — 4/12, VAR118=21 @0x080953d3. Site traced; gate open.

No Hulahula lesson exists in Hula Island, and no Libert-T or Swellie lesson
exists in Spat Tower. The only word lesson in Spat Tower itself is Pooie
(7/3, post-fight).

---

## 6. defeat_spat static evidence

### 6.1 The fight-stage var VAR209

Byte var 209 (RAM 0x02003a61). Writers (g8_e): =5 @0x080c775b (7/1),
=1 @0x080ca2b2 (7/3), =2 @0x080ca5a9 (7/3), =3 @0x080ca932 (7/3),
=4 @0x080ca9f0 (7/3 epilogue), =6 @0x080cb276 (7/3). VAR207 (shared stage
var, RAM 0x02003a5f): =6 @0x080c7743 (7/1), =3 @0x080c871c (7/2), =4
@0x080c88bc (7/2), =1 @0x080c8fe7 (7/2), =5 @0x080ca9f4 (7/3 epilogue),
=2 @0x080cc821 (7/7?), =7 @0x080ce0a7 (scene 9 region).

### 6.2 The fight sequence in 7/3 (traced in cmd order, g8_g)

**Entry:** CALL 0x080caf07, CALL 0x080caf1c, BR VAR209==3 → 0x080ca93e
(epilogue), else main loop.

**Intro — VAR209→1** (sel 3 handler @0x080ca067): NATIVE 0x0804ab65 ×2,
CALL 0x084b3b99, TEXT 0x084a0b6c ("Er? Pfpthfpth!?"), FLAG679=0, coords
wordVAR34–37 (116/128), CALL 0x084ac99a, CALL 0x084ac1e5, BRFLAG 679 spin,
NATIVE 0x0804abcd, CALL 0x084b3b99, TEXT 0x084a0b7e ("What's with you two!
Didn't you ever learn to knock, pfpthpth?!?"), CALL 0x084ac472,
CALL 0x084b3b99, TEXT 0x084a0bc1 ("Whatever, pfpth. So you've uncovered
what WAS my secret base. How unruly of you. … why don't I unroll a little
sneak peek, pfpth!"), CALL 0x084b3b99, TEXT 0x084a0ceb ("Haminator 3000!
Come here!!"), SETWORDVAR var34=116, var35=144, var36=156, var37=144,
SETVAR var225=1, SETVAR var226=1, CALL 0x084acb3c, NATIVE 0x08030245,
CALL 0x084b3b99, TEXT 0x084a0d09 ("Pfpth-THF-PFF!! … Meet my secret weapon.
The Haminator 3000!"), CALL 0x080cb5ca, TEXT 0x084a0d72, CALL 0x084ac472,
CALL 0x084b3b99, TEXT 0x084a0d85 ("That robot…it's just a giant head!"),
CALL 0x084ac472, CALL 0x084b3b99, TEXT 0x084a0dad ("The rest is…
unnecessary! Victory isn't too far away now, pfpth!"), FLAG679=0, coords,
CALL 0x084acb3c, BRFLAG 679 spin, JMP 0x080ca25c, NATIVE 0x08030245,
**FLAG680=1 @0x080ca2a3**, **VAR209=1 @0x080ca2b2**.

**Taunt / fight loop — VAR209→2** (sel path 0x080c9c1a → 0x080ca3dc):
CALL 0x084b3b99, CALL 0x080cb5ca, TEXT 0x084a0fe0 ("Bwaa…? Those wouldn't
happen to be [v1][f6 30]?! That's not your BIG PLAN, is it? … You won't
beat me by carrying them around!"), CALL 0x084b3b99, CALL 0x080cb5ca,
TEXT 0x084a1087 ("You so-called 'legendary heroes'! Take this!!"),
JMP 0x080ca58c, NATIVE 0x08030245, SETVAR var99=0, **VAR209=2 @0x080ca5a9**.
Other taunts in the loop: TEXT 0x084a0e8b ("Bwaa haa haaaa! That won't
work, pfpth!"), 0x084a0eca, 0x084a0edf ("Eeeeek!"), 0x084a0ee7 ("[Hamtaro]
and [Bijou] were sent flying!"), 0x084a0f01 ("A [word 29] without a
[f6 30] isn't going to do any good, pfpth!"), 0x084a1113 / 0x084a1125 /
0x084a115f ("Just having [v1][f6 30] isn't going to help you, pfpth!"),
0x084a0f73 / 0x084a0f83 ("The Haminator 3000 is unstoppable, pthfth!").

**Defeat sequence — VAR209→3** (0x080ca5b7 → 0x080ca932, a contiguous
fall-through region): NATIVE 0x0804ab25, CALL 0x084ac2f0, CALL 0x084b3b99,
TEXT 0x084a1191 ("Wha…what?!?! You didn't… Pfpth?!"), SETVAR var96=0,
NATIVE 0x08030b65 (wait loop: BR VAR96==0 → loop), NATIVE 0x08030bb5,
FLAG679=0, coords wordVAR34–37 (116/160), CALL 0x084ac99a, CALL 0x084ac1dc,
BRFLAG 679 spin, NATIVE 0x0804abcd, CALL 0x084b3c1b, TEXT 0x084a11b4
("Ack! Puh-heh! Now…now you've done it, pfpth! S…smo…smoky, pfpth!"),
CALL 0x084b30a9, TEXT 0x084a11f7, CALL 0x084b4567, TEXT 0x084a1201
("Look! Spat's costume!"), CALL 0x084ac472, CALL 0x084b3c1b,
TEXT 0x084a121c ("The love power in those [v1][f6 30]… I…I've turned
into… Harmony…"), CALL 0x084b3c25, TEXT 0x084a12c4 ("…How disgusting!! I
can only do good deeds in this [word 40] getup, tee hee!" — [word 40] hex
= 64 decimal = Pooie), TEXT 0x084a1314 ("Mommy!!"), NATIVE 0x08030bb5,
NATIVE 0x0803cfe1, FLAG233=1 @0x080ca814, CALL 0x084aadf7, **VAR118=64
(Pooie) @0x080ca81d**, CALL 0x080d01c4, SETVAR var41=3, CALL 0x080caf1c,
CALL 0x084aae46, CALL 0x084b1c16, SETVAR var9=64, TEXT 0x0846c67d
("You learned [word]!"), CALL 0x084a9ff2, CALL 0x080d0138, CALL 0x080caf1c,
SETVAR var230=0, CALL 0x084b1c16, TEXT 0x084a131c ("Wow! You really got
that nasty Spat, didn't you?"), CALL 0x084b39b9, TEXT 0x084a134d
("That's incredible! Harmony is so surprised! … I'm sure we've seen the
last of him for a while."), CALL 0x084b39b9, TEXT 0x084a13e2 ("Thanks to
you, I can now take a rest… We rescued love for hamsters the world over,
didn't we?"), CALL 0x084b1c16, TEXT 0x084a146a ("[Hamtaro] and [Bijou]
saved love for hamsters everywhere! Way to go!"), **VAR209=3 @0x080ca932**.

**Epilogue — on RE-ENTRY with VAR209==3** (0x080ca93e): CALL 0x084b39b9,
TEXT 0x084a14a2 ("However… Hamsters are still out there who haven't found
love, yet! So your next mission is to find those poor hamsters and give
them the greatest gift of all…love!"), FLAG679=0 @0x080ca94c,
CALL 0x084ac224, BRFLAG 679 spin, CALL 0x084ac4b7, CALL 0x084b39b9,
TEXT 0x084a156d ("…As for me, I must return home. Don't worry, I'll be
watching over you!"), CALL 0x084b39b9, TEXT 0x084a15b9 ("Now we must part.
Good-bye!!"), NATIVE 0x0804aaf1 @0x080ca9b9, NATIVE 0x0804ab25 @0x080ca9c1,
**VAR209=4 @0x080ca9f0**, **VAR207=5 @0x080ca9f4**, **FLAG400=1 @0x080ca9f8**,
then JMP 0x080c9a88 (main loop). So FLAG400=1 is set in the post-fight
epilogue on RE-ENTERING 7/3 with VAR209==3 — it marks the epilogue having
played, not the fight itself.

**Fight natives (disassembled, g8_h):** 0x08030b65 — counter-clamp/wait
helper (increments/decrements a u16 at [r3] toward a target, sets a
done-byte at [r4] when equal; called from 7/3 @0x080ca5fd in a
`SETVAR var96=0; NATIVE; BR VAR96==0 → loop` wait loop, and @0x080c9fc3 /
0x080ca34f / 0x080ca393). 0x08030bb5 — 2-byte data-move helper (called from
7/3 @0x080ca69f, @0x080ca7a7). 0x08030bd1 — entity-position helper (calls
0x0800a4a0, computes 0x68 − u16 at [r0+0x6a], stores at [r1+0x44]; called
from 7/3 @0x080c9ffb, @0x080ca3cb). 0x08030245 — u16 literal store helper.
0x0803cfe1 — entity-field setter ([entity+0x34] = u32 built from 4 bytes at
[r0+1..4], entity index from [r0]; called from 7/3 @0x080ca7ec in the Pooie
path). 0x0804aaf1 — entity-field setter ([entity+0x30] = u24 from [r0+1..3]
with 0x80000000-bit handling; epilogue @0x080ca9b9). 0x0804ab25 —
entity-field setter ([entity+0x34] = u24; epilogue @0x080ca9c1). Make-func
failed for all of these ("could not create function" — likely interior
addresses of larger functions); disassembly was used instead. **The
minigame/combat mechanics live in native code, not in script flags.**

### 6.3 Why no flag marks the victory (and what not to use)

- **FLAG202 (Love Shot) — pre-fight, NOT defeat.** Single raw set
  @0x08053066, never cleared. Subroutine @0x08053030: SETVAR var9=48,
  TEXT 0x0846c644 ("You got [v2][f6 ff]!"), **FLAG202=1 @0x08053066**,
  CALL 0x084b39c3, TEXT 0x0847029d ("This is filled with what Spat dreads
  most! It will soak him with love!"), CALL 0x084b4571, TEXT 0x08470327
  ("Grrrrr! I've had it with him! Let's give Spat more than he can
  handle!"). So FLAG202 = Love Shot acquisition (item [f6 30], var9=48).
  It is set when the Love Shot is obtained, before the fight. No walked
  referrers into the subroutine — its entry trigger is open
  (fall-through/unwalked code). **Do not use as a defeat marker.**
- **FLAG134 (Pooie word flag) — zero raw/script writes.** Set natively by
  Ham_ApplyPendingLearnedWord (0x0803369c) when VAR118=64 is applied. It
  false-fires / is injectable. **Do not use.**
- **FLAG400 — fails the single-write bar and marks the epilogue, not the
  fight.** Three raw set sites: 0x0804d98a (unlock fragment: FLAG400=1,
  LOAD scene 10, CALLs 0x0804da4f/0x0804dac9/0x0804db78…), 0x080530c9
  (FLAG400=1, SETWORDVAR var12=256, JMP 0x0805290a…), and 0x080ca9f8
  (7/3 epilogue). Never cleared, but 3 writers. **Do not use.**
- **VAR209=3 is the best static marker of the fight having completed** —
  it is set at the end of the defeat cutscene (0x080ca932), in script, after
  the Pooie lesson and the "saved love" text — but it is a byte var, not a
  flag, and a RAM write could set it. Whether it can serve as a detector
  depends entirely on live evidence (below). **No flag detector is proposed
  in this report.**

### 6.4 What ONLY a live RAM diff around a natural final fight can establish

1. **Whether VAR209 2→3 is the fight-completion transition and exactly
   when it flips relative to the final blow.** Statically, VAR209=3 is set
   at the end of the defeat cutscene, after the Pooie lesson — minutes (in
   game terms) after the Haminator is beaten. Only live sampling can say
   whether any persistent byte changes at the moment the Haminator is
   beaten, or only later in the cutscene.
2. **Whether any RAM byte other than VAR209/VAR207/FLAG400 changes
   persistently across the natural fight and survives a save/reload** — in
   particular the full flag bytes 0x03002170+, byte vars 0x02003990+, word
   vars 0x0201d0b0+, and the loves counter 0x0201d0cc. Static evidence
   shows the fight is driven by native minigame helpers with no persistent
   script flag written at the moment of victory; a live diff is the only
   way to find (or rule out) a persistent non-injectable marker.
3. **Whether VAR209==3 can be reached without the fight** — e.g. by
   entering 7/3 with VAR209 forced, or via the epilogue path — i.e. whether
   VAR209==3 is non-injectable in practice. A byte var can be set by a RAM
   write; a client detector would need to observe the 2→3 transition live
   (not just the value) to distinguish a natural transition from an
   injected one.
4. **Negative controls:** entering 7/3 without fighting (does VAR209 stay
   1/2?); losing the fight (does VAR209 reset? what happens to FLAG680?);
   disconnect/reconnect during the fight (does the client miss the
   transition?); re-entering 7/3 after the epilogue (VAR209==4, FLAG400=1).
5. **Sampling points** (to separate the five confusable events): (a)
   immediately before the final blow, (b) immediately after the defeat
   cutscene starts, (c) after VAR209=3, (d) after the epilogue (VAR209=4,
   FLAG400=1), (e) after a save/load — distinguishing (i) entering 7/3,
   (ii) the fight itself, (iii) the Pooie lesson (VAR118=64 / flag 134),
   (iv) the Love Shot acquisition/use (FLAG202), (v) the epilogue.
6. **Whether the Haminator fight has any HP/counter in RAM the client
   could watch** — the natives 0x08030b65/0x08030bb5/0x0803cfe1 manipulate
   entity fields; the combat state may live in entity structs, not in
   script vars. Only a live diff (entity RAM before/during/after the fight)
   can answer this.

**Interim: defeat_spat stays on the logic Victory proxy.** Do not ship a
Pooie-flag-134 detector, a Love Shot-flag-202 detector, or a FLAG400
detector.

---

## 7. Single-write flags with unestablished meanings (do NOT assign to locations)

Raw-confirmed single-write, never cleared (g8_c walked census + g8_e raw
scans; set1 = exactly one site, clear0 = empty). These are listed with their
sites so a future live capture can test them — **do not assign them to
Entrance Acorn / rubble / dresser / cave rock from type guesses:**

| Flag | Set site | Meaning (traced) |
|---|---|---|
| FLAG319 | 0x080967da (4/13) | NPC interaction (judge/audience; TEXT 0x0848e731 "Gu…", 0x0848e737). Meaning open. |
| FLAG324 | 0x08096504 (4/13) | **Dizzy for You — candidate (§3.1).** |
| FLAG328 | 0x080c555c (6/18) | Bog's gift (TEXT 0x849edb3 "Bog happy! Give this to [Hamtaro] and [Bijou].", SETVAR var9=9, CALL 0x0804decf, TEXT 0x849edd4). Wild Woods, not Hula/Spat. |
| FLAG329 | 0x080c8b61 (7/2) | Drizzle's intro (TEXT 0x084a09ab "…I'm Drizzle, your local newspaper editor! … here's a present!"). First-talk flag. |
| FLAG390 | 0x080c103e (6/14) | Pending area flag → 70 Spat Tower. Entry trigger open (§2.1). |
| FLAG412 | 0x080c071b (6/14) | Talk-once flag in the Slingshot room (TEXT 0x849d298 "Pfpth!?"). Meaning open. |
| FLAG431 | 0x080c8cdf (7/2) | Gate-puzzle first interaction (sel-6 handler; TEXT 0x849faa5 / 0x849fb6f). |
| FLAG432 | 0x080c8ab3 (7/2) | Drizzle menu flow, second talk stage (FLAG329==1 branch). |
| FLAG433 | 0x080cae89 (7/3) | First talk to Radar the reporter (with FLAG446; TEXT 0x084a15d8). Also read in 7/2 (BRFLAG 433==1 → 0x080c8b4e in the Drizzle flow) — a "met Radar" cross-room flag. |
| FLAG446 | 0x080cae85 (7/3) | Same Radar first-talk as FLAG433 (repeat TEXT 0x084a171a). |
| FLAG470 | 0x080caace (7/3) | **Rubble pile seed grant — candidate (§4.2).** |
| FLAG471 | 0x080caafe (7/3) | **Rubble pile seed grant — candidate (§4.2).** |
| FLAG474 | 0x080c6dc2 (7/1) | First-entry stamp for 7/1. |
| FLAG312 | 0x080951c0 (4/12) | Pashmina award — candidate from the earlier pass (reconfirmed). |
| FLAG326 | 0x080758e2 (Fun Land) | Flower Waltz — candidate from the Fun Land pass (reconfirmed). |
| FLAG388 | 0x0808180b (3/17) | Boo pending area flag (388→68), NOT couple-specific (reconfirmed). |
| FLAG389 | 0x080ad75d (5/30) | Area flag 69 (Wild Woods) pending (reconfirmed). |
| FLAG391 | 0x0806c24c (Sunny 2) | Area flag 71 — never set by any script elsewhere; one reader @0x080cf15a (reconfirmed). |

**FLAG400 (3 set sites: 0x0804d98a, 0x080530c9, 0x080ca9f8) and FLAG402
(2 set sites: 0x0804da49, 0x08097a4e) FAIL the single-write bar** — the
walked-command census in g8_c had shown each as total=1 because the
unlock-fragment sites are unwalked; the raw scans in g8_e supersede that.
Do not present either as a resolution flag.

**FLAG449 (Entrance Acorn, §4.1) is a special case:** exactly 2 raw sites
(set @0x080c7af4, clear @0x080c6db6), but the clear is provably dead
(guarded by BRFLAG 449==1 → skip). It is effectively never cleared, but it
has a clear site — report the caveat, do not silently count it as clean.

Shared/multi-write flags (NOT resolution flags): FLAG233 (150 writes),
FLAG672–677, 679, 680, 683–688 (toggled sets/clears), FLAG648 (19 writes),
FLAG641 (11 writes), FLAG1 (3 writes), FLAG172 (5), FLAG200 (2),
FLAG293 (2 sets), FLAG302/316 (4 each), FLAG387 (3 sets), FLAG449 (see
above), FLAG489 (3), FLAG647 (4), FLAG438 (3: sets @0x080ca3c2,
@0x080c9ff7; clear @0x080c91e4), FLAG436 (2), FLAG701 (5 sets + 2 clears),
FLAG702/703 (4 sets + 4 clears each), FLAG700 (5 sets + 5 clears),
FLAG174 (single set, but cleared @0x0808b4cd and @0x08090d45 — already used
for Orange Hibiscus).

---

## 8. Open items — what only live work can establish

1. **Rubble-pile left/right assignment** (sel 12 = FLAG470, sel 13 =
   FLAG471). Needs the 7/3 tile-attribute map or a live capture (walk to
   each pile, note which flag sets).
2. **Rubble-pile word requirement** — the guide says Stickie; the trace
   says Hif-hif grants the seeds and Stickie sets FLAG684/686. Needs live
   verification (use each word on each pile, watch FLAG470/471/684/686).
3. **Dresser Seeds mechanism** — no grant found in scene 7. Needs a live
   capture in the post-game couple room (which room is it? 7/7 is a
   transition room; 9/4 is George's room in Boutique Ham).
4. **Cave Rock Pile mechanism** — no AddRock in scene 7 at all. Needs a
   live capture (which rock, what it grants, whether any flag/VAR changes).
5. **FLAG390 fragment entry** — how execution reaches 0x080c103e in 6/14.
   Needs a live trace (or a deeper static walk of the op-0x08 chain
   @0x080c1030).
6. **Captain's sail gate** — whether the 4/4 boat requires the Sea Captain
   reunion, or only Sandy Bay access. Needs a live check (sail before the
   reunion).
7. **4/8→4/4 return trigger** — the DFS path may combine branches
   infeasibly; needs a live check of the sel-5 menu flow.
8. **Contest-entry dance step** — which menu/selector sets VAR41=3 to stamp
   VAR40=14 @0x08098506. The stamp site is traced; the trigger is not
   pinned.
9. **Pooie lesson runtime path** — the DFS path combines the epilogue
   branch; needs a live check of the VAR209==2 / FLAG680 / VAR174 route
   into the defeat sequence.
10. **defeat_spat** — the whole §6.4 list (VAR209 2→3 timing, any other
    persistent byte, injectability, negative controls, sampling points,
    Haminator HP/counter in entity RAM).
11. **FLAG202 subroutine entry** — no walked referrers into 0x08053030
    (Love Shot grant). Needs a live trace of how the grant is reached.
12. **Dock Sunflower Seeds repeatability** — the grant is 3-or-5 random
    seeds per visit (FLAG700 cleared on entry); confirm live that it
    respawns and that no other flag marks a first collection.
13. **7/1 acorn tile identity** — the FLAG449 handler is reached from the
    sel-7 handler's [1,2,3,4] menu (item 2, Hif-hif); which tile that is
    needs the 7/1 tile-attribute map or a live capture.

## Appendix — method notes

- **Walker:** hamtools `events.walk` (selective make-func only, never full
  auto-analysis). DFS/BFS path searches follow CALLs with a 250k budget;
  shortest paths are reported with their gates. Raw-byte scans
  (`46 <flag LE> <val>`) were used for every flag census claim, because
  unwalked fragments (unlock fragments, 0x0804dxxx region) are invisible to
  the walker — this caught the FLAG400/FLAG402 corrections.
- **Op 0x2f decode** (Ghidra, handler 0x0800328c): 8 bytes
  [flag, src u16, dst u16, len u16]; flag==0 → copy len bytes
  byteVAR[src]→byteVAR[dst]; else word-var path via 0x080e5600.
- **Grant-helper subs:** 0x084aafab (AddSeeds, qty wordVAR6),
  0x084ab171 (AddAcorns, qty wordVAR6), 0x084ab0d8 (AddSeeds, random qty
  3/5), 0x084b1c54 (item-get banner), 0x0804def2 (script sub, 3 CALL sites).
  AddSeedsAnimated 0x0804adc8 / AddAcornsAnimated 0x0804b3b4 /
  AddRocksAnimated 0x0804b1e8 / AddRock 0x0804af40 (operands carry the thumb
  bit → odd addresses in script).
- **Op 0x50** (solved in pass 2): u8 bank, u16 idx, u16 low, u16 high
  (8 bytes); var = Util_RandomRange(low, high); bank 0 = byte var, nonzero
  = word var. Used for the random 3/5 seed quantities.
- **Corrections to the brief's premises in this pass:** (a) the Slingshot
  flag is FLAG196 (0x080b57c5, 6/6), not FLAG192; (b) locations.json's
  Libert-T and Swellie "Spant Tower" placements are guesses and are wrong
  (Libert-T is Sunny 2/14, Swellie is Boutique Ham 9/4); (c) the rubble
  piles' guide requirement (Stickie) is contradicted by the trace (Hif-hif
  grants the seeds); (d) the contest-entry gate VAR430==14 is reachable —
  VAR40=14 is stamped in the 4/14 dance subroutine; (e) the Class A/B rock
  branch mapping is confirmed by the green-room class-entry texts, not just
  branch order; (f) Dance Seeds quantity is resolved (10 first / 3 repeat);
  (g) Entrance Acorn and both rubble piles ARE resolvable by flag
  (candidates), contrary to the pre-pass expectation that all five Spat
  locations were unresolvable.
- **VM replacement #16** (2026-11-06 02:03 UTC) wiped /tmp mid-task; all
  g8 outputs were regenerated from the scripts (g8_g.py re-run after a
  text-loop optimisation) and backed up to `~/workspace/hamtaro/g8_outputs/`.
  No emulator state was involved in this static-only task, so no savestate
  recovery was needed.
