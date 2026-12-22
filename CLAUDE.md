# OpenSummoners — Claude entry point

C reimplementation of **Fortune Summoners: Secret of the Elemental Stone** (Lizsoft 2008 JP / Carpe Fulgur 2012 EN
Steam), a drop-in replacement for `sotes.exe`. Goal: **full structural parity with the retail engine, matched 1:1
frame by frame**, not an MVP. Legal line: **never redistribute game assets / decompiled binary code** (the user owns
the game; the port reads the user's own files at runtime). Not byte-identical: correctness is proven **behaviorally**
against the original exe (`docs/PLAN.md` §3). This file is the index; the repo is the source of truth.
At session start run `python3 tools/ci/daily_build.py` (the daily playable build; cheap when not due).

## Current front
→ **`docs/FRONT.md`** (the one hand-edited "now" block, injected into `docs/STATUS.md` by `tools/gen_port_ledger.py`).
Open work: `docs/FRONT.md`; changelog: `docs/PROGRESS.md` (checkpoints up to 2026-10-31: `docs/archive/HANDOFF.md`); multi-session plans: `docs/plans/`.

## Methodology — rhost (`tools/rhost/README.md`: host, probes, gates, recipes; reset audit `docs/audits/2026-10-14-rhost-methodology.md`)
- **rhost** runs the user's retail `sotes.exe` INSIDE our process on Windows, deterministically (same trace ⇒ same
  state hash). Editions `enold` (port target) + `ense-en`. **The product = the standalone**
  (`build/rhost/opensummoners-standalone.exe`, no retail code; `rhost.exe --standalone` its deterministic twin):
  `docs/standalone.md`.
- **Porting loop (per function):** read `/mnt/ephemeral/opensummoners/decompiled-ida/enold/all_ida.c` (+ `.asm`,
  `functions_ida.tsv`, `data_xrefs.tsv`, `classes_ida.tsv`) → C port (big functions: `tools/ida/decomp2c.py` first
  pass) → wrapper + row in `tools/rhost/rh_hooks.c` → `rhost.py verify` + `rhost.py corpus --check --hook replace:NAME`
  → commit with the evidence line (`rhost shadow: N calls / K scenarios, 0 divergences; replace: corpus --check PASS`).
  Only functions in rhost-linked modules (`tools/rhost/build.sh` MODS) bind by name.
- **Gates** (details: rhost README): `det SCEN -n 3`; `corpus --check` (+ `--hybrid`, render gate `--fb-hash` on by
  default, `--standalone`); chain leaves only, `--all` before a release. `rhost.py KNOWN_GAPS` = USER-accepted
  residuals only (`docs/parity-ledger.md` R9).
- **Agent-driven play (`rd`):** `tools/drive/README.md` (card `DRIVER.md`); game knowledge `docs/game/`.
- **Probes:** `--watch-write`, `--trap`/`--trap-mem`, `--shadow-from`, `coverage`, `--dump-at` + `rhs.py`,
  `--shot-at`/`--shot-every` (rhost README).
- **Windows:** gate host **`ssh galaxybook`** (since 2026-11-25; cutestation `win-wifi` fb-flakes, parity-ledger R12),
  task `oss-rhost-runner`, `C:\oss-rhost\`, binary `oss-rhost.exe`. Wine (`--target wine`, headless; bunker while its ssh is open, else maximus) = logic oracle.
  IDA 9.4 headless: `python3 tools/ida/ida.py export [--kb] [--fresh]`.
- **Removed 2026-10-31 (USER):** the pre-rhost loop (from-scratch front end, Frida, Ghidra, diff lenses, Trace
  Studio, WSL launcher; `docs/PROGRESS.md`, last commit `57b8ccb`). Don't resurrect: extend rhost.

## Conventions
- **Terse prose** (responses, docs, commits): telegraphic, symbols OK; code / hex / paths / numbers verbatim.  Delegate mechanical search / build runs to a subagent; keep decomp / parity /
  porting in the main loop. Data + revert: `docs/audits/2026-06-21-output-efficiency.md`. Orchestration:
  `docs/AGENT-WORKFLOW.md` (update it when a pattern helps or burns you).
- **Faithful port, drawcall per drawcall (USER).** Bit-exact is the bar: confirmed = rhost says so (shadow 0
  divergences, `corpus --check` PASS on frame / tick / RNG / state / pixels). Never ship an approximation, curve-fit,
  guessed z-order or "reasonable" constant: trace the retail code that PRODUCES the behaviour (`--trap`,
  `--watch-write`) and port that logic; a measured value only verifies or resolves an ambiguity. If a probe can't
  surface the truth, improve the probe. Attribute every divergence to a pillar first (`docs/parity-model.md`). A
  residual is an OPEN item in `docs/parity-ledger.md` until the USER accepts it. LOOK at frames yourself before
  reporting.
- **Shortcuts are debt:** tag `PORT-DEBT(tag, …)` + a row in `docs/port-debt.md`.
- **Status is derived.** After anything with a `FUN_<va>` provenance comment: `nix develop --command python3
  tools/gen_port_ledger.py && nix develop --command python3 tools/gen_frontier.py` (same commit). **Ledger footgun:**
  any `FUN_<va>` token in `src/` counts as ported: name an unported callee as a bare VA (`0x412c10`).
- **Engine quirks** (retail ground truth only) → `docs/findings/engine-quirks.md`; RE writeups → `docs/findings/`.
- **IDA knowledge pack:** names `tools/ida/retail_fields.json`, thiscall rows `tools/ida/TagThiscallFunctions.java`,
  structs `src/*.h` → `tools/ida/gen_knowledge.py` → `ida.py export --kb`.
- **Visuals:** PNGs under `runs/` or the scratchpad, Read them yourself; nothing pushed anywhere (no pictures or video of
  the game in the repo, docs, releases or issues: describe features in text). USER visual review =
  the standalone (`tools/standalone/install-play.sh`).
- **External leads** (Discord sheet `docs/ods-crossref.md`, survey `docs/audit/subsystem-survey-2026-05-29.json`):
  confirm at the byte level first; proofs → `docs/proofs/`.
- **Build everything before you push: `bash tools/ci/build_all.sh`** (res_explorer links `src/*.c`: a new dependency
  silently breaks it). **Releases / daily build:** `tools/ci/daily_build.py` (post-commit hook `tools/git-hooks`,
  log `.git/daily-build.log`, opt out `DAILY_BUILD=0`) keeps the `nightly` pre-release ≤ 1 day behind master.
- **Commits:** logical units as you go, direct to `master`, build + test first, no `git add -A`, trailer through the
  `commit-msg` hook (below). Push only when asked (or by the daily build).
- **Git hooks** (`git config core.hooksPath tools/git-hooks`): `pre-commit` refuses game data / decompiler output /
  saves; `commit-msg` adds the co-author trailer from `OPENSUMMONERS_AI_COAUTHOR='<your exact model name> <noreply@anthropic.com>'`
  (unset: untouched); `post-commit` = the daily build.
- **Everything inside `nix develop`** (`command not found` ⇒ forgot the dev shell; its banner goes to stdout).

## Run / build
- **Build:** `nix develop --command bash tools/rhost/build.sh` → `build/rhost/rhost.exe` + the standalone (objects
  cached by preprocessed-source hash). **Tests:** `nix develop --command make -C tests run` (ASan/UBSan; run before
  committing C).
- **Disassembly:** `/mnt/ephemeral/opensummoners/decompiled-ida/<edition>/all_ida.c` (`plain/` = untouched IDA); cite
  by address; edition mapping `tools/ida/crosswalk.py`; never commit decompiled C. Export pitfalls (cfunc cache,
  `_DWORD *` arithmetic): rhost README "Decompile + gate notes".
- **Play / look:** `rhost.py run SCEN --show`, `--shot-at`; no-retail-code proof `tools/standalone/prove_no_retail_code.py`.

## The binary & paths
- **Game:** on cutestation, `C:\Program Files (x86)\Steam\steamapps\common\Fortune Summoners\` (`tools/setup.sh`: `OPENSUMMONERS_GAME_DIR`);
  `sotes.exe` (32-bit, MSVC ~2012,
  Steam-DRM) unpacked to `vendor/unpacked/sotes.unpacked.exe` by `tools/setup.sh`; DDraw 7 / DSound / DInput.
  rhost's copies: `C:\oss-rhost\game\<edition>\`, `/mnt/ephemeral/opensummoners/game/`.
- **Siblings (read-only):** `/opt/src/openrecet` (rhost's model), `/opt/src/OpenMare`.
- **Mod tooling on the same exe:** `../sotes-mod-loader` (orient from its `docs/HANDOFF.md`), mods `../sotes-mods`,
  archived trainer `tools/sotes_trainer` (`SE_CODE_MAP.md`). Findings transfer both ways; VA caveats and the
  cross-check: `docs/findings/mod-loader-crossref.md`.

## Where to read next
- Ported? coverage: `docs/STATUS.md`, `docs/port-ledger.{md,json}`, `rhost.py coverage`. Next chip:
  `docs/port-frontier.md`; milestones: `docs/ROADMAP.md`.
- Confirmed / open residuals: `docs/parity-ledger.md`. Divergence chasing: `docs/parity-model.md` + rhost README.
- Standalone: `docs/standalone.md`. Debt: `docs/port-debt.md`. RE index: `docs/findings/INDEX.md`. Strategy: `docs/PLAN.md`.

## Storage (maximus)
Run output (`/mnt/ephemeral/opensummoners/rhost-runs/`, `wine/root/runs/`) lives on cold.
