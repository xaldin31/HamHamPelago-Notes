# FLAG127 writer trace — report

**Date:** 2026-11-05 (~03:45–03:55 EST)
**Task:** find the native writer of FLAG127, the flag that would lift the shop boy's
collision record in 2.13 (sel-2 → 2.14).
**Method:** static only. Read-only on the base ROM
`~/workspace/hamtaro/base-rom/HamtaroHamHamHeartbreakUS.gba`. Emulator, savestates,
RAM log, and repo untouched. Scripts: `f127_a.py` … `f127_l.py` in
`~/workspace/hamtaro/`.

## Verdict (headline)

**FLAG127 = the "Hamigos known" word flag (word 57 + 0x46 = 127, byte
`0x0300217f` mask `0x80`). Its ONLY certain writer is the word-learn native,
triggered ONLY by the 2.10 Arnie reunion handler — the only `VAR[118]=57`
write in the ROM. FLAG127 is therefore set only AT/AFTER the reunion, which
requires escaping the pocket first. It CANNOT open the pocket.**

Consequences, all definitive:

- The boy can never be removed in vanilla play before the reunion.
- sel-2 (2.13 → 2.14) is permanently impassable pre-reunion.
- **FLAG127 is not a pocket escape — it is circular.** You need the reunion to
  set it, and you would need it to reach the reunion via sel-2.
- This closes the last no-ROM-fix escape candidate (v96 §8 candidate 1).
  The only known route delivering the brother (`VAR110==3`) to 2.10 remains
  v96 candidate 2 (2.9 sel-14 Oilcan trigger + sel-9 1-byte fix), which needs
  the sel-14 trigger pinned AND user decision (a).

---

## §1 Whole-ROM census of writes to flag 127

### 1.1 Script writes (op 0x46): ZERO

Whole-ROM op 0x46 census: **1928 commands, 349 distinct flags; zero writes
to flag 127** (and zero to flags 120–135, 64–70, and 13; flags 0–88 mostly
have zero script writes). Verified (`f127_a.py`).

### 1.2 Literal-pool census (v96 technique)

- u32 `0x0300217f` (flag-127 byte): exactly **1** occurrence, at `0x081f3e09`,
  odd-aligned, in data — a false positive. No code references the flag-127
  byte directly; the flag array is accessed via the base `0x03002170` plus a
  computed byte offset.
- u32 `0x03002170` (flag-array base): **21** occurrences. Each is referenced
  by exactly one Thumb `ldr` — except `0x08120ee0` (no Thumb ldr; ARM/data).
  All 20 code sites disassembled (`f127_c.py`):

| site | what it is | can it set flag 127? |
|---|---|---|
| `0x08000c02` | DMA bulk setup (stack → flag array) | No — replay/clear only. Callers: `0x08000642` (game-start clear, r0=0) and `0x08001e0c` (scene-load, r0=2 → byte vars). |
| `0x0800145c` | flag READ helper | No (read only). |
| `0x08001482` / `0x0800149c` | generic flag set/clear helper `0x08001478` (r0=flag, r1=set/clear) | Yes — the only native flag setter. Callers censused in §1.3. |
| `0x080014be` / `0x080014cc` | hardcoded flag-17 set/clear | No (flag 17 only). |
| `0x080014e6` / `0x080014f4` | hardcoded flag-18 set/clear | No (flag 18 only). |
| `0x080034e4` | op 0x33 flag-branch handler | No (read only). |
| `0x08003b94` | op 0x46 flag set/clear handler | No — script-driven; flag comes from the script operand, and no script operand is 127 (§1.1). |
| `0x080082be` / `0x080082d8` | record-interpreter flag read / inverted read | No (read only). |
| `0x0800833c` | record evaluator (reads flags; CAN set/clear via 0x2000/0x4000 words — see §4) | Only via record words; scanned in §4. |
| `0x08048fc6` | SAVE routine (reads flag array into buffer) | No (read only). |
| `0x080491fa` | LOAD routine (restores flag array from save buffer) | No — replay only; can only restore already-set flags (§3d). |
| `0x0804986c` / `0x080498a0` / `0x080498d4` / `0x08049920` | packed-field writes to flags 6–15 (u16 = (old & 0x3f) \| (value<<6)) | No (flags 6–15 only). |
| `0x0804c95e` | data pointer table containing `0x03002170` | Not code. |
| `0x08120ee0` | data region (no Thumb ldr; ARM disassembly is garbage) | Not code. |

### 1.3 Callers of the generic flag set/clear helper `0x08001478`

**109 BL callers** (`f127_d.py` / `f127_e.py` / `f127_f.py`). 37 pass an
**immediate** flag: 5, 19, 23, 24, 71–74, 77–80, 83, 133, 253, 255 —
**none is 127**. 72 pass **computed** values. Every arithmetic pattern that
can yield 127 was traced:

| caller | computation | result |
|---|---|---|
| `0x08033818` | flag = pending_word + `0x46` | **127 iff pending word = 57 (Hamigos). THE writer (§2).** |
| `0x08035468` | flag = item_id + `0x9e` | flags 158–205 only; cannot be 127. |
| `0x08032b88` | flag = 64 + r4, r4 = 0..7 | flags 64–71 only (the 384–391 → 64–71 transfer, §5). Cannot be 127. |
| `0x0801b768` | flag = wordvar[225] − 184 | 127 iff wordvar[225] = 311. Word var 225 is only ever compared to 1 in walked scripts (op 0x31 at `0x08066388`, op 0x30 at `0x08070d9a`); 311 is implausible and not reachable from the pocket. Theoretical writer only. |
| `lsl #1` / `lsl #2` callers | flag is even / divisible by 4 | 127 is odd — impossible. |
| `add #0x9d` / `add #0x9e` callers | flag ≥ 157 | Impossible. |

**Residual caveat (honest):** a handful of register/memory-fed helper calls
were not traced individually to source. Two facts bound them: (i) **no helper
caller lies in 2.13-rooted code** (none in `0x08064xxx`–`0x08067xxx`), so none
is reachable from the pocket; (ii) none takes a word id as input, and the
word-flag construction (`word + 0x46`) is the only path that yields 127 by
design — the repo's own `words.json` confirms word 57 Hamigos has flag
`0x7f` = 127.

**Address-formatting caution (learned during this trace):** Python `%#x` /
`hex()` drops leading zeros, so `0x08032b88` prints as `0x8032b88` — copying
the printed form back as a literal (`0x080332b88`, 9 digits) gives a wrong
out-of-ROM address. Always use `%08x` formatting and verify addresses by
recomputing base + offset. The +0x40 caller site is `0x08032b88`, NOT
`0x080332b88`.

---

## §2 The writer and its trigger

**The writer is the word-learn native `Ham_ApplyPendingLearnedWord`
(`0x0803369c`)**, via the flag-set call at `0x08003818` (flag = pending_word
+ `0x46`, r1=1). Its semantics (`f127` early work):

- Pending word = byte var 118 (`0x02003a06`).
- If bit `0x80` is clear and flag (word + `0x46`) is not already set, it sets
  flag (word + `0x46`), sets flag 263, appends the word to the learned list
  at `[0x030037c0]` + count `[0x03003db0]`, and clears the pending word.
- The `0xff` path grants all 10 starters (flags 71, 72, 73, 74, 77, 78, 79,
  80, 83, 133) plus flags 263/264/265.
- **BL callers of `Ham_ApplyPendingLearnedWord`: 0** — it is invoked via the
  opcode dispatch, not by BL.

**The trigger: the ONLY `VAR[118]=57` write in the entire ROM is `0x080623df`,
in the 2.10 Arnie reunion handler (`0x080623c5` region).** Op 0x2d `VAR[118]`
census: 80 writes, 77 distinct values; each non-starter word id appears
exactly once (except 17, 54, 86 twice); starters are granted via the `0xff`
path.

The reunion handler at `0x080623c5`:

```
FLAG[127]==1 -> 0x08062412   (return; already knows Hamigos)
FLAG[233]=1
FLAG[234]=1
NATIVE 0x0804cef5
CALL 0x084aadf7
VAR[118]=57                  <- the only Hamigos grant in the ROM
CALL 0x080d01c4
CALL 0x08061787
CALL 0x084aae46
VAR[9]=57
TEXT "You learned\n[red][word ff][normal]!"
FLAG[233]=0
return
```

So **Hamigos is taught ONLY at the Arnie reunion, and FLAG127 is therefore
set only at/after the reunion — i.e., AFTER escaping the pocket.**
FLAG127 cannot be the pocket escape.

---

## §3 Candidate tests (task §3)

### (a) Flag-array write helper / op 0x46 handler

The generic helper `0x08001478` is the only native flag setter; its 109
callers are censused in §1.3. The op 0x46 handler (`0x08003b8c`) is
script-driven and never receives flag 127 (§1.1). **No native path sets
flag 127 except the word-learn path (§2).**

### (b) Record-interpreter natives (`0x08026f60` / `0x08027368` / `0x08027924`)

These three addresses were **not disassembled directly** in this trace.
They cannot be independent FLAG127 writers anyway: the exhaustive literal
census (§1.2) bounds every native flag write to the 20 accounted literal
sites, and the only individual-flag setters among them are the helper
(censused, §1.3) and the record evaluator's flag words (scanned, §4). Any
flag write by these interpreters would have to go through one of those two
mechanisms. (The record evaluator itself is at `0x080082f8`, with value
getter `0x0800824c`; see §4.)

### (c) FLAG127 readers — what they do when FLAG127==1

All readers are consistent with **post-reunion state**; none is a "shop
closed" / "boy absent" state set by buying the Rock, by Liber-T, or by any
2.13 event.

**2.9:**
- `0x08060c50`: FLAG127==1 → skip the "Look! There's a door!" text + FLAG252
  set (the guidance/door text is skipped once Hamigos is known).
- `0x080613a0` / `0x080613be` (map-select/setup): FLAG127==0 → FLAG724=0;
  FLAG127==1 → place ent 16 at `0x080613dd`.

**2.10:**
- `0x08061926`: FLAG127==1 → skip placing ent 16 and ent 15 (Arnie/brother
  absent post-reunion).
- `0x080623c5`: the reunion guard (§2).

**2.13** (walked in `f127_l.py`):
- `0x080646f4` / `0x0806470e`: FLAG127==1 → skip a sound (op 0x0a) in the
  VAR96==2/3 subtype handlers.
- `0x08064880`: FLAG127==1 → skip the boy's placement (the only
  escape-relevant reader).
- `0x08064a2c`: FLAG127==1 → skip a sound (op 0x0b/0x0a) in the VAR96==1
  handler region.
- `0x08064a46` / `0x08064a6a`: FLAG127 check in the ==2/==3 subtype handlers
  (sound/effects only — v96).
- `0x08064b55`: FLAG127==1 → skip a sound, then RELOAD 12 (back to 2.12).

### (d) Save/load routines (`0x08048f94` / `0x080491d0`)

- SAVE (`0x08048f94`) reads the flag array into a buffer; it sets bit 3 of
  the buffer copy's first byte.
- LOAD (`0x080491d0`) restores the flag array from the save buffer.
- **Neither creates flag 127=1.** A save can only contain 127=1 if it was
  set before saving (i.e., post-reunion). No save state can give the player
  flag 127 pre-reunion — all pre-reunion states have it 0.

---

## §4 The record path — op 0x23 / op 0x45 correction + the 2.14 menu records

### 4.1 CORRECTION: the record-evaluate opcode is op 0x23, not op 0x45

The opcode dispatch table is at **`0x08467434`** (u32 Thumb handler
pointers, index = opcode). Base verified against four independently known
handlers (`f127_k.py`):

| opcode | table entry | handler |
|---|---|---|
| 0x1d | `0x080029fd` | `0x080029fc` (SWITCH — v96) |
| 0x33 | `0x080034d5` | `0x080034d4` (flag branch) |
| 0x41 | `0x08003979` | `0x08003978` (COPY) |
| 0x46 | `0x08003b8d` | `0x08003b8c` (flag set/clear) |

- **Op 0x23 handler = `0x08002dbc`** (table `0x08002dbd`). Its only BL is at
  `0x08002de8` → **`0x080082f8`** (the record evaluator). **Op 0x23 is the
  record-evaluate opcode.**
- **Op 0x45 handler = `0x08002eb8`** (table `0x08002eb9`). Its only BL is at
  `0x08002f28` → `0x080084d0`; it calls **neither** the flag helper
  (`0x08001478`) **nor** the record evaluator. Op 0x45's identity remains
  open, but it is not a flag writer and not a record evaluator. (The 320
  op-0x45 commands' operand is a pointer-register index / dynamic record
  pointer — not statically resolvable in general.)

### 4.2 The record evaluator CAN set/clear flags

Native `0x080082f8` evaluates u16 record streams. Word format: type bits
13–15 | opcode bits 9–12 | index bits 0–8. Type codes: `0x2000` flag,
`0x4000` flag-inverted, `0x6000` byte var, `0x8000` word var, `0xA000`
immediate, `0xC000` stream word. Value getter `0x0800824c`.

- At `0x080084a6`: type `0x2000` + opcode `0x1e00` → **set** the flag bit,
  return 1.
- At `0x0800848e`: type `0x4000` + opcode `0x1e00` → **clear** the flag bit,
  return 0.
- So a record word `0x3e7f` = set flag 127; `0x5e7f` = clear flag 127.
- Its only external caller is the op 0x23 handler (`0x08002de8`); the other
  11 BL callers are recursive.

### 4.3 Op-0x23 records: NO flag-127 words

- Op 0x23 commands: **219**, operand = direct u32 record pointer (size 5,
  e.g. `23 f4 df 04 08` → `0x0804dff4`). **46 distinct record pointers**
  (`f127_k.py`).
- 32-word scan over all 46 records: **ZERO flag-127 words** (`0x3e7f` /
  `0x5e7f`). No evaluated record sets or clears flag 127.
- Four op-0x23 commands point into the 2.14 menu-record region
  (`0x08066bab` → `0x08067518`; `0x08066c13` / `0x08066c24` / `0x08066c35` →
  `0x08067514`) — but those targets are the records *after* the
  Hamigos/Pakapaka records, not the Hamigos/Pakapaka records themselves.
- Cross-check: the most common op-0x23 records (`0x080574cc` /
  `0x080574dc` / `0x080574e4`) contain `0x3ee9` / `0x5ee9` — set/clear
  **flag 233** (the "lesson in progress" flag). This confirms the record-word
  interpretation (set/clear pairs in predicate records).

### 4.4 The 2.14 menu records: the only flag-127 words in the ROM — and they are not executed as writes

Whole-ROM u16 scan: `0x3e7f` (set flag 127) occurs **21** times;
`0x5e7f` (clear flag 127) occurs **30** times. The only occurrence in a
script/record region is at **`0x080674fc`**, inside a structured table right
after the 2.13 record table:

```
0x080674ec: 0201 0403 0039 0000 1a00 1a00 1a00 1a00 3e7f 5e7f   <- Hamigos record (word 57 = 0x39)
0x08067500: 0201 0403 0045 1a00 1a00 1a00 1a00 3e8b 5e8b 0000   <- Pakapaka record (word 69 = 0x45)
```

- Hamigos record: word 57 (`0x39`) with set-flag-127 (`0x3e7f`) AND
  clear-flag-127 (`0x5e7f`).
- Pakapaka record: word 69 (`0x45`) with set/clear flag 139 (word 69 + 70).
- The other `0x3e7f` / `0x5e7f` occurrences are in compressed data, text,
  graphics, and sprite/animation pointer tables (e.g. `0x086b36c1`,
  `0x086b6d5d`) — coincidences, not record words.
- These records are referenced by **u32 pointers at exactly one place each**:
  `0x080674ec` ← `0x08065ecc`; `0x08067500` ← `0x08065f08` (also
  `0x080674f4` ← `0x08065ed0`, `0x08067506` ← `0x08065f0c`) — all in the
  **2.14 code region** (`0x08065xxx`).
- The referencing code is the **op 0x24 (Ham-Chat menu)** operands of the
  2.14 NPC handlers (`f127_l.py`):
  - sel-5 handler `0x08065eb7`: `op 0x24 06 ec 74 06 08 f4 74 06 08`
    (6-item menu, pointers `0x080674ec` / `0x080674f4`), then SWITCH n=6.
  - sel-4 handler `0x08065ef3`: `op 0x24 06 00 75 06 08 06 75 06 08`
    (6-item menu, pointers `0x08067500` / `0x08067506`), then SWITCH n=6.
- **No op 0x23 command targets these records.** The menu opcode (0x24)
  does **not** call the record evaluator (only op 0x23 does — §4.1/§4.2).
  Therefore the `0x3e7f` / `0x5e7f` words in the menu records are read as
  **predicate tests** (`0x3e7f` = "flag 127 set?" → show item;
  `0x5e7f` = "flag 127 clear?" → show item), not executed as writes.
  This is provisional on the op 0x24 handler decode, but it is forced by
  the evaluator-caller census (exactly one external caller).
- And even if they were writes, they live in **2.14 — unreachable from the
  pocket** — so they cannot help escape it.

---

## §5 New lead: flags 384–391 → 64–71 transfer (world-map-flag hunt)

Routine **`0x08032b3c`** (caller at `0x08032b88`, the +0x40 flag-helper
caller): loops r4 = 0..7; if flag (384 + r4) is set, clears it and sets
flag (64 + r4). So **flags 384–391 are "pending area unlock" flags**, and
the routine promotes them to the world-map area flags 64–71 (Clubhouse 64,
Sunny 65, Fun 66, Sandy 67, Boo 68, Wild 69, Spat/Hula 70).

**Follow-up trace:** find who sets flags 384–391 — that is the real area
unlock event, and the next step in the flags-64–70 writer hunt. This is a
lead for the separate hunt, not for FLAG127 (64–71 cannot include 127).

---

## §6 Verdict and live prescription

**DEFINITIVE: no writer of FLAG127==1 is reachable from the pocket
(2.13, VAR110==3, FLAG685=1) before the reunion.** The boy can never be
removed in vanilla play before the reunion; sel-2 is permanently
impassable pre-reunion; the pocket has no no-fix exit via FLAG127.

**Live prescription: there is NO live sequence to set FLAG127==1 from the
current state. Do not attempt it.** FLAG127 is set only by the Arnie
reunion in 2.10 (the only `VAR[118]=57` write in the ROM), which requires
escaping the pocket first — the premise is circular.

What must change first: either the sel-14 Oilcan trigger is pinned and
user decision (a) (the sel-9 1-byte fix, ROM `0x080606a4`,
`0x0806d884` → `0x0806d88d`) is taken — v96 candidate 2, the only known
route delivering the brother (`VAR110==3`) to 2.10 — or a different
no-fix pocket exit is found by a new trace. The reorder (Liber-T first,
dig §6.3) remains blocked per p210 §5.3: it gets Liber-T but strands the
reunion.

---

## Appendix: scripts and open items

**Scripts** (`~/workspace/hamtaro/f127_*.py`):
- `f127_a.py` — op 0x46 census (1928 commands, 349 distinct flags; 0 for 127).
- `f127_b.py` — literal census (`0x0300217f`: 1 occurrence, false positive;
  `0x03002170`: 21 occurrences).
- `f127_c.py` — flag machinery: read helper, set/clear helper, flag-17/18
  helpers, op 0x33/0x46 handlers, DMA restore, SAVE/LOAD, packed-field
  writes, record getter/evaluator.
- `f127_d.py` / `f127_e.py` — generic helper callers (109 BL callers; 37
  immediate, none 127); record evaluator flag set/clear (`0x0800848e` /
  `0x080084a6`).
- `f127_f.py` — computed-value callers (word-flag path, item-flag path,
  minigame-score path, +0x40 transfer).
- `f127_g.py` — FLAG127 readers walked (2.9 / 2.10 / 2.13).
- `f127_h.py` — (u16 `0x3e7f` / `0x5e7f` scan; 21 / 30 occurrences).
- `f127_i.py` — (pointer references to the Hamigos/Pakapaka records).
- `f127_j.py` — op 0x45 scan (320 commands; operand = pointer-register
  index, not statically resolvable).
- `f127_k.py` — dispatch-table verification (base `0x08467434`; op 0x23 =
  record-evaluate, op 0x45 ≠ record-evaluate) + op-0x23 record scan (46
  pointers, 0 flag-127 words).
- `f127_l.py` — 2.13 FLAG127 reader walks + 2.14 sel-5/sel-4 menu walks +
  BL-target scan of the op-0x23 / op-0x45 handlers.

**Open items (not resolved by this trace):**
1. Op 0x45's identity (handler `0x08002eb8`, single BL → `0x080084d0`).
   Not a flag writer; decode for completeness.
2. Op 0x24 (Ham-Chat menu) handler decode — would confirm the menu
   predicates are read as tests (§4.4 is provisional on this).
3. The handful of register/memory-fed flag-helper callers not traced to
   source (§1.3 caveat) — none is 2.13-reachable.
4. Direct disassembly of the record interpreters `0x08026f60` /
   `0x08027368` / `0x08027924` (§3b) — bounded by the literal census.
5. **Who sets flags 384–391** (the pending area-unlock flags feeding the
   64–71 transfer, §5) — the next trace for the world-map-flag hunt.

**Corrections this trace makes to earlier notes:**
- Op 0x45 is NOT the record-evaluate opcode. Op **0x23** is. (The earlier
  "op 0x45 evaluates records" claim is void; the 320 op-0x45 commands are a
  different, still-unidentified opcode.)
- FLAG127 is not a generic "shop closed" / "boy absent" state. It is the
  Hamigos-known word flag, set only at the reunion.
- The 2.14 menu records contain set/clear-flag-127 words, but they are
  menu predicates, not an executable flag write from the pocket.
