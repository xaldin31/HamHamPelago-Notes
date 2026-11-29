# FLAG[2] / VAR[15] — why the Sunny Peak hub menu never appears

**Verdict (one line):** the hub menu is doubly blocked on world-map entry — **FLAG[2]==0** (it has no writer anywhere in the ROM's script layer, and it is 0 live after a full Trip 1) **and VAR[15]==1** (the world-map area-select sets it to the 2.1 destination). Either condition alone forces the 2.0 dispatcher to reload to 2.1. The menu cannot appear in the current state, and there is no other traced route to 2.10 or 2.14.

Scripts: `f2v_a.py`…`f2v_m.py` in `~/workspace/hamtaro/`. All work read-only, hamtools + Capstone, no emulator touched.

---

## 1. The 2.0 entry check, exactly

Entry `0x08057088`:

| addr | command | effect |
|---|---|---|
| `0x08057088` | `0x1e → 0x0805717e` | subroutine: `VAR[40]=0`; if `VAR[37]==0` then `VAR[37]=4` |
| `0x0805708d` | `0x1e → 0x080cbf80` | subroutine: if `VAR[127]>=1` skip; else `FLAG[272]=0`, `FLAG[409]=0` |
| `0x08057092` | `0x31 VAR[15] >= 1 → 0x080570ef` | dispatcher if a return destination is set |
| `0x0805709c` | `0x33 FLAG[2]==0 → 0x080570ef` | dispatcher if FLAG[2] clear |
| `0x080570c7` | `0x24 MENU cnt=6` | ids 138–143 (`0x08057078`), preds `0x084aab54` |
| `0x080570d0` | `0x1d SWITCH n=6` | targets `0x0805714c/52/5a/5e/62/66` → reloads 1, 4, 8, 10, 12, 14 |

Neither subroutine sets FLAG[2]. The menu is reached only if **VAR[15]==0 AND FLAG[2]==1**. Both fail live.

The dispatcher `0x080570ef`: `0x29 SEL=VAR[15]`; **`0x2d VAR[15]=0` (`0x080570f2`)** — the clear; `0x1d SWITCH n=21` with a table of RELOAD 1…21 commands. SWITCH is 1-based; selector 0 falls through to the command after the SWITCH (`0x0805714c` = RELOAD 1). So the dispatcher always reloads to subscene `max(VAR[15], 1)`.

**Timing (corrects the q210 trace):** the entry check happens **before** the clear. The clear at `0x080570f2` is inside the dispatcher, on the bypass path only. The menu path never reaches it, so VAR[15] stays 0 through the menu. The check sees the pre-clear value.

---

## 2. FLAG[2] writers — none found in any mechanism

Flag 2 = byte 0 of the flag array `0x03002170`, bit 2 (`0x04`). The flag-array base literal occurs 21 times in the ROM; the code sites are: the generic helper `0x08001478`, the op-`0x33` flag-test handler (`0x0800352c`, confirms byte = flag//8, bit = flag&7), the op-`0x46` handler, the record evaluator, SAVE/LOAD, the packed-field writers, and data tables. No other direct native writer to byte 0 exists.

### 2.1 op `0x46` (script flag set/clear) — ZERO writes to flag 2

Whole-ROM census of all 1928 op-`0x46` commands. Writes to flags 0–7: **{flag 3: 125, flag 1: 3, flag 4: 1}**. Flag 2 has zero. For comparison, the low flags that ARE written:

- FLAG[1]=1 at `0x08097b3c` (root 4.14, Sandy; after `VAR[52]=1`, clears FLAG[686]); FLAG[1]=0 at `0x08098217` (4.14, then RELOAD 13); FLAG[1]=1 at `0x080d980d` (root 10.10, world map, then RELOAD 3). A transient event flag, not a persistent unlock.
- FLAG[4]=1 at `0x080d2961` (root 10.5, world map).
- FLAG[3]: 125 writes (heavily used event flag).

Flag 2 is the only hub-gate flag with no script writer at all.

### 2.2 Generic flag helper `0x08001478` — no call site can yield 2

Helper disassembled and confirmed: `r0` = flag (zero-extended u16), `r1` = set (≠0) / clear (0); byte = flag//8, bit = flag&7, read-modify-write on `0x03002170`. 109 BL call sites censused:

- **Immediate constants:** 5, 19, 23, 24, 71, 72, 73, 74, 77, 78, 79, 80, 83, 133, 253, 255. None is 2.
- **Computed constants:** `lsl #1` → 256, 264, 274, 364, 366; `lsl #2` → divisible by 4; `lsl #0xc` → huge; `adds #0x9d/#0x9e` → ≥157; word + `0x46` → ≥70; item + `0x9e` → ≥158; `64+r4` (transfer routine) → 64–71. None is 2.
- **Minigame score thresholds (constants in disguise):** `0x0801b7c8` sets flag 253; `0x0801b7e4` sets flag 672 (`r5 = 0xa8<<2`, score > 79); `0x0801b80e` sets flag 673 (`r4 = 0x2a1`, score > 0x707); `0x0801b768` sets flag **675**.
- **Correction to the f127 report (§1.3):** the `0x0801b768` caller does **not** set flag `wordvar[225] − 184`. Disassembly shows `r0` is overwritten with literal 859 (`0x35b`, at `0x0801b75c`) before `subs r0, #0xb8` (`0x0801b764`), so the flag is the constant **675** (a new-best-score marker, set only when the score exceeds 859 and the previous best). It cannot yield flag 2 or flag 127. This removes the last computed-flag candidate.
- **Transfer routine `0x08032b3c`** (fully disassembled): loops `r4` = 0..7, tests pending flag 384+`r4` (`bl 0x08001458`), and on set clears 384+`r4` (`0x08032b7e`, `r1`=0) and sets 64+`r4` (`0x08032b88`, `r1`=1). Flags 64–71 only.
- **Packed-field writers** `0x08049858` / `0x0804988c` / `0x080498c0`: write a 10-bit value into flag bits 6–15 via `(old & 0x3f) | (value<<6)` at `0x03002170`. Bits 0–5 are preserved, never written. Cannot set flag 2.
- **Hardcoded flag-17 / flag-18 helpers** `0x080014b8` / `0x080014e0`: set/clear bit 1 (`0x02`) and bit 2 (`0x04`) of flag-array **byte 2** (flags 17, 18). All 8+8 BL callers are in SAVE/LOAD code (`0x080494xx`). Not flag 2.
- **Word-learn native** (`Ham_ApplyPendingLearnedWord`, `0x0803369c`): sets word flags (id + `0x46`) only.

### 2.3 Record evaluator (op `0x23`) — zero flag-2 words

f127 census stands: zero exact flag-2 words (`0x3e02`/`0x5e02`) in 32-word windows over all 46 distinct op-`0x23` record pointers. A ROM-wide raw byte search for `0x3e02`/`0x5e02` returns 117/98 hits, but these are coincidental byte patterns inside code, text, and graphics — not inside any record. The evaluator is not a flag-2 writer.

### 2.4 Residual (unpinned, not a live path)

The only helper call sites whose flag value is not statically pinned are a handful of register/stack/table-fed callers: the record interpreters (`0x08026f60`/`0x08027368`/`0x08027924`, `ldr r0, [sp, …]` and `orrs` forms) and the table-driven flag function at `0x0803a3e4` (`ldrh r0, [r0]` from a caller-supplied u16 table, loop `r4` = 0..5). Their runtime values are not provable from static code, and **none is reachable from the current Sunny Peak state by any traced script path**. They are the only remaining theoretical source of a flag-2 write, and the live evidence (below) says none of them has fired.

### 2.5 Live evidence: flag 2 is 0 after a full Trip 1

RAM log, current state: `event_flags_hex` byte 0 = `0x42` (flags 1 and 6 set; bit 2 clear). The player has completed Trip 1 (first Sunny Peak visit, Oxnard reunion, FLAG[235]==1, return to Clubhouse, world map) and flag 2 is still 0. **No Trip-1 event sets FLAG[2].**

### 2.6 Where flag 2 is read (10 sites, all `FLAG[2]==0 → dispatcher` except as noted)

| addr | root | branch |
|---|---|---|
| `0x0804ee56` | 1.0 Clubhouse hub | ==0 → dispatcher |
| `0x0805709c` | 2.0 Sunny hub | ==0 → dispatcher |
| `0x0806f2b0` | 3.0 Fun hub | ==0 → dispatcher |
| `0x08084313` | 4.0 Sandy hub | ==0 → dispatcher |
| `0x08099ddf` | 5.0 Boo hub | ==0 → dispatcher |
| `0x080b1dc3` | 6.0 Wild hub | ==0 → dispatcher |
| `0x080c6c7f` | 7.0 hub | ==0 → dispatcher |
| `0x080cbe56` | 9.0 hub | ==0 → dispatcher |
| `0x080d0050` | 10.3 world map | ==1 → `0x080d0062` (skip shared routine `0x084aa220`) |
| `0x080d02b0` | 10.4 | ==0 → `0x080d02c2` |

Flag 2 is read in 10 places and written in none. It is a gate whose setter is absent from the traced script layer.

---

## 3. VAR[15] lifecycle — fully traced

Byte var 15 at `0x0200399f`. **86 op-`0x2d` writes; zero op-`0x41` copies touch VAR[15] or VAR[40].**

### 3.1 Writes by value

- **VAR[15]=0 (10 sites):** the 8 area-hub entries clear it (1.0 `0x0804ee95`/`0x0804ee9c`, 2.0 `0x080570f2`, 3.0 `0x0806f306`, 4.0 `0x0808436d`, 5.0 `0x08099e39`, 6.0 `0x080b1e1d`, 7.0 `0x080c6cd1`, 9.0 `0x080cbeb0`) plus 10.13 `0x080df4cc`. The 2.0 clear is the dispatcher clear (§1); the other hubs clear it at entry.
- **VAR[15]=1 (24 sites):** hub choice routine 1 in each area; 0.0 prologue `0x0804d420`; 2.12 `0x08063d1d`; various room entries.
- **Hub choice routines, 2.x (`0x080571cb`…`f8`):** 1 (`0x080571cb`), 4 (`0x080571d4`), 8 (`0x080571dd`), **10 (`0x080571e6`)**, 12 (`0x080571ef`), 14 (`0x080571f8`). Shared across all 2.x roots.
- **World-map area-select 10.1:** `VAR[15]=1` at `0x080cf08e`, `0x080cf3ca`, `0x080cf3e6`; **`VAR[15]=10` at `0x080cf1c3`** (one area selection, choice 5 in the 10.1 SWITCH — the destination subscene 10 for that area, not Sunny Peak). The 10.1 entry (`0x080cead4`) sets `VAR[24]=1` (selected area) and loops `SEL=VAR[24]` / `SWITCH n=5` over the five area handlers (`0x080ceb62`, `0x080cec99`, `0x080cee0f`, `0x080cee36`, `0x080cee53`).
- **Other setters:** 2.2 sets `VAR[15]=13` (`0x08058d4c`); 10.11 sets `VAR[15]=3` (`0x080dbfb6`); 10.12 sets `VAR[15]=1` (`0x080dc47c`); the 3.x/4.x/5.x/6.x/7.x/9.x hub choice routines set their own areas' destinations (1–37).

### 3.2 What VAR[15] is on world-map entry to Sunny Peak

**VAR[15]=1.** The 10.1 area-select sets it to the destination subscene before loading the area; for Sunny Peak the destination is 2.1. So the 2.0 entry check fires on the `VAR[15]>=1` branch and the dispatcher reloads to 2.1 — exactly the live 1-frame 2,0→2,1 behaviour, twice observed.

### 3.3 What would make VAR[15]==0

Enter 2.0 via a **LOAD scene 2 from a room** (the shared return-to-hub code every 2.x room has), not from the world map. After the dispatcher clears VAR[15] on a 2.0 entry, it stays 0 while in rooms that do not re-set it (2.1 does not set VAR[15] on entry; only 2.12 sets it to 1 and 2.2 to 13 among 2.x rooms). But VAR[15]==0 alone is **insufficient**: FLAG[2]==0 still forces the dispatcher. Both conditions must hold.

---

## 4. Other routes to 2.10 / 2.14 — none

### 4.1 Into 2.10

RELOAD 10 in scene-2 code, whole-ROM census: **only two** — `0x0805715e` (2.0 hub choice 4) and `0x08060659` (2.9 sel-8). No other room exits to 2.10.

2.9 sel-8 needs **var416=7**, which needs **VAR[40]==10 at 2.9 entry**. VAR[40] is written by every room's entry to its own subscene number (145 op-`0x2d` writes; e.g. 2.9 sets `VAR[40]=9` at `0x08061208/56/97`, 2.0 sets `VAR[40]=0` at `0x0805717e`). **No VAR[40]=10 write exists in scene 2** — 2.10 has no VAR[40] write at all (its value there comes from the native room-entry code). The only `VAR[40]=10` writes in the ROM are in other scenes (3.10 `0x08078e10`, 4.10 `0x08092f2b`, 5.0 `0x08099f23`, 5.10 `0x080a016d`, 6.10 `0x080bbfdf`), and any path from those areas to 2.9 passes through 2.0 or the world map, which resets VAR[40] (2.0 → 0, 10.12 → 12). So var416=7 requires entering 2.9 **directly from 2.10**. Circular — confirmed, no escape.

### 4.2 Into 2.14

RELOAD 14 in scene-2 code: **only three** — `0x08057166` (2.0 hub choice 6), the 2.13 sel-3 handler (`0x08064c58`/`0x08064c94`, no sel-3 mechanism — proven in the dig report), and 2.15 (`0x0806762c`, circular: 2.15 is reachable only from the hub or from 2.14). No other route. RELOAD 15 (→2.15) in scene 2 is likewise only the hub and 2.14 sel-2.

### 4.3 Menu predicate table `0x084aab54` — not the blocker

The table's first 6 entries are identical u16 `0x1a00` (nine `00 1a` pairs precede the later flag-word region containing `0x3e74`/`0x5e74`, `0x3e64`/`0x5e64` patterns for other menus). No per-choice gating is visible for the 6 hub items — all 6 choices are offered when the menu appears. The predicate format is not fully decoded (the menu native `0x080084dc` is a large state machine keyed on `[0x03001f84]`), but **the table cannot be the blocker**: the menu op at `0x080570c7` is never reached, because the entry check diverts to the dispatcher first.

---

## 5. Prescription (from the current world-map position, scene 10,3, cursor on Sunny Peak)

**The hub menu cannot appear in the current state.** Entering Sunny Peak will always pass through 2,0 for one frame and reload to 2,1, because (a) FLAG[2]==0 and (b) VAR[15]==1. Both must change, and neither changes by playing forward in the current area: no reachable event sets FLAG[2] (no writer in any traced mechanism), and the world map sets VAR[15]=1 on every Sunny Peak selection.

**For the reunion test, use a test-only RAM intervention (not a game-state change):**

1. While in 2.1 (or on the world map), set **FLAG[2]=1** — flag-array byte 0 at `0x03002170`, set bit 2 (`|= 0x04`).
2. Get **VAR[15]==0 on a 2.0 entry**. The reliable way is a small Lua hook that forces `FLAG[2]=1` and `VAR[15]=0` (byte var 15 at `0x0200399f`) whenever scene 2, subscene 0 is active, then enter Sunny Peak from the world map. (Setting VAR[15]=0 by hand before selecting Sunny Peak does not work — the 10.1 area-select overwrites it with 1 during selection; the force must apply at/after 2.0 entry, before the entry check at `0x08057092`/`0x0805709c` runs.)
3. If the menu appears, choose **4 → RELOAD 10 → 2.10**, then run the e210 §9 reunion test (cutscene, FLAG[681]==1, walk west to col 8 then north to row 24 col 8, verify selector 2 / FLAG[240]=1 / VAR[110]=0, save a named reunion checkpoint immediately).
4. **If the menu still does not appear** with FLAG[2]==1 and VAR[15]==0 both forced, the blocker is the menu predicate table / menu native `0x080084dc`, and the next step is to decode its predicate evaluation — not to retry the entry.

**Longer-term open item:** the real in-game event that sets FLAG[2] (if one exists) is unidentified. The only remaining candidates are the unpinned register/table-fed helper callers (§2.4). Given the census, the more likely reading is that the hub menu is vestigial in the shipped ROM — the flag that would unlock it is never set — and the vanilla route to 2.10 is not the hub menu. But no alternative route exists in the traced code, so this remains a genuine paradox to resolve, not a reason to assume the reunion is unreachable: the reunion itself (sel-4, `0x08061cf7`) has no VAR[110] gate in script, so once 2.10 is entered by any means, the reunion should fire.

---

## 6. Corrections to prior reports

- **f127 §1.3:** the `0x0801b768` helper caller sets constant flag **675**, not `wordvar[225] − 184`. `r0` is overwritten with literal 859 (`0x35b`) at `0x0801b75c` before `subs r0, #0xb8` at `0x0801b764`. It cannot yield flag 2 or flag 127.
- **q210:** the "dispatcher clears VAR[15]" is confirmed and located — the clear is at `0x080570f2`, **inside** the dispatcher and **after** the entry check, not on 2.0 entry before the check. The entry check sees the pre-clear value.
- **Transfer routine:** both helper BLs in `0x08032b3c` are now disassembled: `0x08032b7e` clears pending flag 384+`r4`, `0x08032b88` sets area flag 64+`r4`. No flag-2 involvement.
- **Helper `0x08001478`:** disassembled and confirmed generic (`r0` = flag, `r1` = set/clear); the flag-17/flag-18 helpers at `0x080014b8`/`0x080014e0` write byte 2 bits 1/2 and belong to SAVE/LOAD, not to the hub gate.
