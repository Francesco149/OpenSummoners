<!--
  The ONE hand-edited status block.  tools/gen_port_ledger.py injects everything
  between the FRONT:BEGIN/END markers verbatim into docs/STATUS.md's "Current front"
  section, so STATUS can never drift from reality.  Update THIS when the active front
  moves; keep it a 60-second read.  Everything else in STATUS is derived from code.
  Port state / next-move detail belongs here, NOT in engine-quirks.md.
  Rolling per-checkpoint narrative → PROGRESS.md; deep RE → findings/.  Keep this SHORT.
-->
<!-- FRONT:BEGIN -->
**State** (narrative: `PROGRESS.md`): the WHOLE STORY is driven in retail from New Game to the ending; corpus **86**
scenarios (story-day11d … 11o + story-postgame-a / -b last). Gates run each chain's LEAF only (`--all` = every leg,
before a release — the covered legs' expected files are stale until a `corpus --bless --all`); bless + hybrid +
standalone for a batch: 3 h 28. Port frontier: 0 functions (`port-frontier.md`). The standalone
(`docs/standalone.md`) runs with no retail code. Methodology: rhost (`tools/rhost/README.md`).

## ★ NEXT
`docs/game/exercise-checklist.md` + `rhost.py coverage` gaps, by agent-driven play (`rd`). Keep the party strong (gear /
stat items / MoH per the walkthrough; DRIVER.md, USER 2026-11-15).

## Open, ranked
1. Remaining gate cost: the GLOBAL volatile list (every calibrate ⇒ whole-corpus re-bless; per-scenario lists would end
   that), the 765k-frame tower chain (prefer legs from `save:DIGEST`).
2. PORT-DEBT(crt-heap) / (crt-stdio): the pre-WinMain allocations (`_ioinit` 0x5c61e9, the environment copy 0x5c60b7,
   `_setargv` 0x5c5e6a, `_setenvp` 0x5c5db1, `__initstdio` 0x5c7e8a) + stdio's buffers → standalone state hashes =
   retail's (`docs/port-debt.md`).
3. Format docs owed (`findings/exe-data-interpreted.md`): text markup, MPED2DT, anim clip 0x194, sotesd res 1986.
4. R12: the Windows `fb` flake on cutestation, root cause OPEN (gates run on `galaxybook`; `docs/parity-ledger.md`).
5. R10: rh-se-newgame wine `sem@f600` ≠ expected.wine.json, OPEN (`docs/parity-ledger.md`).
6. Watch: a one-off wine standalone FATAL in bonus-menu (`WaitMessage while inactive`, frame 47, -j 3; reran 2/2 PASS).
7. Driver tools: session speed (fight searches 150–300 ticks/s); "found" search paths that did not replay alike
   (story-sr report). Bunker: hybrid at `-j 4` (`-j 8` OOM-kills), sessions `--snap-mb 384`.

## Unclear, check
- UNVERIFIED port batches (story scripts, menu screens, per-type inits, integrator handlers, `actor_behave`, `sjis_text`,
  `gamepad`, `ending`, `title_extra`): "unreached" when written; the story legs have since run most of the game, but no
  record here says which were then shadow-verified.
- `docs/parity-ledger.md` R8 (dialogue typewriter row pauses) still says OPEN; it was measured on the front end removed
  2026-10-31.
- The exercise checklist's boxes are all as written; ticks may not reflect what the story legs covered.

## Decisions in force
- USER (2026-10-14 audit §7): deterministic cadence = rhost 1 update/flip; EN-old first (SE = a later delta layer);
  Frida retail drive RETIRED. USER 2026-10-31: the whole pre-rhost loop REMOVED (CLAUDE.md "Removed").
- USER 2026-11-14: the wine gate = headless on the bunker.
- Windows gate host = `galaxybook` (owner 2026-11-25). USER 2026-11-23: Windows `corpus --bless/--check` run
  `--headless` by default; `rd verify --real` blocks on frame + RNG only.
- KNOWN_GAPS is EMPTY (2026-11-24); a residual is OPEN until the USER accepts it.

## Human queue
- The USER plays the standalone: any INT3 stop names a retail VA the play reached with no port (log + message box) → port
  it, add its row.

History of the pre-rhost front (ckpt 175–194): `docs/memories/front-archive-ckpt175-194.md`.
<!-- FRONT:END -->
