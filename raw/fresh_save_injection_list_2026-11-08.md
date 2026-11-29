# Fresh-save-vs-injection list — 2026-11-08

User decision (2026-11-08 16:51 EST): **injection**, not a fresh save. This file lists
every live-verification item that would need a fresh save to check in the current
lineage, so it can be handled by injection now instead of being discovered after
starting fresh.

Current lineage state: 4/4 staging (sandy-44-jar3-staging, f02da682). Flags:
FLAG175=1, FLAG176=1, FLAG177=0, FLAG178=0, FLAG302=1, FLAG316=1. loves max ~12
(loves==20 unreachable). VAR140=2. VAR130=10 (Ta-Dah window closed).

Flag-byte formula (for injection): byte = 0x03002170 + (flag>>3), mask = 1<<(flag&7).
VAR addresses: VAR15 0x0200399F; VARn = 0x0200399F + (n-15).

## A. Lineage-blocked — would need a fresh save; inject now

| # | Item | Why blocked in this lineage | Injection (what to set) | What injection verifies |
|---|------|----------------------------|------------------------|--------------------------|
| 1 | Beach Jar 3 (FLAG177, 4/4) | ent 22 @ (30,0) north map edge; natural A-press fails from (30,1) N, (30,0), (29,0) E (SEL=0); SEL=14 holder opens menu once then crashes game on Digdig select (pc garbage). | FLAG177=1 (byte 0x03002186, mask 0x02). Also FLAG302/316=1 (jar side-effects, already 1). | Client reports Beach Jar 3 (id 387) when FLAG177=1. |
| 2 | Beach Jar 4 (FLAG178, 4/5) | 0004 AND 0404 both absent from live 4/5 attr map after a CLEAN 4/4→4/5 entry (driver 16:00 run). Tile-set gate unknown; trace (jar3_jar4_triggers_2026-11-08.md) in progress. | FLAG178=1 (byte 0x03002186, mask 0x04). Also FLAG405=1 (Jar 4 also sets it, sole writer 0x0808cc13). | Client reports the Jar 4 flag; note FLAG178 has NO Beach Jar location entry (only Jars 1–3 exist), so this verifies the flag path, not a location. |
| 3 | Sesam-E (word 47, FLAG117) | Lesson in Sunny 2/7; BOTH routes dead — walking 2/1→2/11 SEL=2 fires but resets to title (5x); destination-menu map cursor cannot move (no PLAYERLOOP). | FLAG117=1 (byte 0x0300217E, mask 0x20). | Client registers word 47 learned. |
| 4 | 7/1 Sesam-E event (FLAG676) | Gated on Sesam-E known; blocked by #3. Once FLAG117=1, fire live in 7/1 in ONE visit with FLAG673/674/675 (they reset on 7/1 exit) → FLAG422=1. | After #3, do live (no injection needed for 676 itself): from spat-71-entrance, fire Lookie/Heyhoo/Stickie/Sesam-E in one visit. If the live fire fails, inject FLAG676=1 (byte 0x030021C4, mask 0x10) as fallback. | FLAG422=1 (all four 7/1 events) → 7/2→7/3 path opens in logic. |
| 5 | Ta-Dah (word, FLAG120) | MISSABLE in this lineage: couple 9 done first advanced VAR130 to 10, past the Ta-Dah window (5/6). FLAG120=0, no marbles. | FLAG120=1 (byte 0x0300217F, mask 0x01). | Client registers the Ta-Dah word learned. Also unblocks #6 (Bog gate). |
| 6 | sel-17 award + Spat exit (VAR140=4, then 5) | Blocked by #5: Bog gates are FLAG173=1, Ta-Dah known (FLAG120=1), VAR19≠3, VAR140==3. Currently VAR140=2, FLAG173=0, FLAG120=0, no marbles (FLAG170/171/172=0). | FLAG173=1 (byte 0x03002185, mask 0x20) + FLAG120=1 (see #5) + VAR140=3 (0x02003A1C), then do the Bog interaction live → VAR140=4 (sel-17 award). Then re-enter 6/6 → VAR140=5 (Spat exit). If the live Bog step fails, inject VAR140=4 directly as fallback. | sel-17 award (VAR79=17, FLAG258=1, loves increment) and the 6/6→7/1 Spat exit (VAR140=5) work as traced. |
| 7 | VAR209 live (defeat_spat) | Re-scope accepted the static VAR209=3 trace, but live verification needs playable 7/2→7/3→final fight, which is blocked (7/2 cutscene loops, never reaches free roam). | VAR209=3 (0x02003A61). Optionally VAR207=5 (0x02003A5F) + FLAG400=1 (byte 0x030021A2, mask 0x01) for the epilogue corroboration. | Client detects victory (CLIENT_GOAL) when VAR209=3. This is the direct test of the defeat_spat detector without needing the fight. |

## B. Unverified live, possibly reachable in this lineage (no fresh save needed yet)

These are not confirmed lineage-blocked; they are unattempted or partially traced.
Do them live before concluding they need injection.

- **Couple-7 award (Fun Land 3/17, FLAG388 / area flag 68).** Unverified live; needs sel-10 ACTION menu + VAR144==5 quest chain + Scrub-E. Fun Land was reached live (3/2, 3/17). Not confirmed blocked — attempt live first; inject FLAG388=1 only if the quest chain is unreachable.
- **Word lessons (Sandy Bay / Fun Land).** Snorklie (FLAG91, 4/12 Pashmina reunion tail; gates FLAG312==0 — FLAG312=0 in this lineage, so reachable), Tuggie (FLAG114, 4/13 Heyhoo cutscene; gates FLAG319/FLAG306/FLAG312==0; var146 stage advance is the open item), Gasp-P (FLAG142, 4/5 fragment, fires on 4/5 entry while var133==1, armed by SEL-11 Hamha in 4/4), Chukchuk (FLAG98, Fun Land 3/1; gate var144<6 — unlearnable only if couple 7 already awarded), Hamteam (FLAG85, Fun Land 3/12; gates var167<5, var168, FLAG142=1). Attempt live; inject the word flag only if the gate is provably unmet in this lineage.
- **15-flag batch overworld checks** (FLAG312, 321, 322, 189, 249, 324, 326, 327, 449, 470/471, 323). High-certainty sole-write traces, not live-verified, but in areas reachable in this lineage (Sunny Peak, Sandy Bay, Fun Land, Boo Manor, Hula, Spat Tower). Not fresh-save-blocked — verify live by visiting each spot; inject only if a spot proves unreachable.

## C. Excluded — not fresh-save items

- **FLAG390 natural unlock.** CLOSED: no mechanism exists to set FLAG390 in normal vanilla play (sole set site 0x080c103e unreachable; no incoming script edge). A fresh save does NOT fix it — the blocker is in the ROM, not the save lineage. Cursor 7 is gated by area flag 70, not FLAG390 (verified live 2026-11-07).
- **Boo Manor couples 10/11/12.** Static traces accepted as evidence; live verification not viable (NPC-conditional, forcing does not spawn the NPCs). A fresh save does not make them live-verifiable by forcing; they are accepted on static evidence.
- **loves==20 cutscene.** Unreachable in this lineage (max ~12), but loves is a counter, not an AP check — no location depends on it.
- **Open decisions (a)–(f)** (sel-9 ROM fix, Liber-T←Pakapaka, Boss/Hamlift sequence, flag 67 observation, starter-leak checklist, hypothesised lesson gates). These are world-code decisions, not live-verification items; they do not need a fresh save.

## Injection method (for approval)

Lua one-shot(s) writing the flag bytes / VAR bytes listed above while the game is
in free roam, then a flag read to confirm, then the BizHawkClient (connected to
MultiServer) observes the check. Do the injections one item at a time from the
4/4 staging checkpoint (f02da682), saving a named backup after each verified
injection so any step can be rolled back. Do NOT inject into the ROM or the repo.
Order: Jars 3/4 (flags only, no live step needed) → Sesam-E (FLAG117) → FLAG676
live attempt → Ta-Dah (FLAG120) + FLAG173 + VAR140=3 → Bog live attempt →
VAR209=3 (victory detection). The Jar 3/Jar 4 trace (subagent, in progress) may
refine #1/#2; fold it in before injecting those two if it lands first.
