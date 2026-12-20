# tools/rhost — in-process retail host (Fortune Summoners)

Runs the user's own Steamless-unpacked `sotes.exe` **inside our process**, deterministically, so
the retail side of every comparison is a reproducible function of (edition, save, input trace).
Ported from openrecet's `tools/rhost` (its 2026-10-13 methodology reset) to SotES: MSVC6,
DirectDraw7, DirectInput7, DirectSound + DirectShow BGM, single-threaded, GetTickCount-paced.
Findings + measurements: `docs/findings/in-process-retail-host.md`.

## Quick use (from maximus; runs on the Windows box)

```sh
python3 tools/rhost/rhost.py setup                     # one-time: build, stage, runner task, game copies
python3 tools/rhost/rhost.py boot --frames 1500 --shot-at 300,1499     # smoke: boot → title
python3 tools/rhost/rhost.py run rh-intro-errands --shot-every 150      # replay a scenario
python3 tools/rhost/rhost.py run story-day8f --target wine --headless --standalone --shot-every 2 --extra="--shot-from 250000 --shot-to 251000"   # a clip: every 2nd flip (30 fps) in a window
python3 tools/rhost/rhost.py det rh-intro-errands -n 3                  # determinism gate
python3 tools/rhost/rhost.py corpus                                     # every rh-* scenario
python3 tools/rhost/rhost.py verify                                     # every scenario × every shadow hook
python3 tools/rhost/rhost.py verify --only X --frames 102665 --shadow-from 102600 --split 8 --hooks A@1,B@1,...
#   shadows compare only from that flip on (retail alone before, ~full speed): a late divergence in a long trace
python3 tools/rhost/rhost.py newhooks NEW1 NEW2 --coverage RUNS/<batch>-coverage  # the verify hooks NEW* are the
#   FIRST to reach → `verify --only ... --hooks <that list>`: a new recording's shadow pass at ~80 fps/run (every
#   hook on every frame of a 200k-frame recording runs ~1.5 fps: days)
python3 tools/rhost/rhost.py coverage                                   # first-hit coverage of all IDA functions
python3 tools/rhost/rhost.py coverage --hybrid                          # ... with every port REPLACING retail: the retail
#   code that still runs (retail_still_run.tsv: unreplaced / replaced-but-reached-indirectly) = the drop-in's gap
python3 tools/rhost/rhost.py run X --hybrid --extra="--trap VA"         # who still enters retail VA under the hybrid (ret=)
python3 tools/rhost/rhost.py record my-scenario [--save USERDIR|TGZ]    # HUMAN PLAY → tests/scenarios/<name>/
python3 tools/rhost/rhost.py boot --edition ense-en                     # the EN Steam SE build
python3 tools/rhost/rhost.py run X --extra="--watch-write 2005cb90@0"   # who writes this address?
python3 tools/rhost/rhost.py run X --extra="--trap 4181df"              # registers at an instruction
#   (+ `trap-count VA hits=N` per trap at exit; --trap-max 0 = counts only: path coverage)
python3 tools/rhost/rhost.py run X --extra="--trap-census 46e510:1d4"   # histogram of [ecx+0x1d4] at each hit
python3 tools/rhost/rhost.py run X --extra="--trap 481c3f --trap-frames 102660 --trap-max 200 --trap-mem ebx+0:0x294"
#   + a hex dump of [REG±OFF, LEN) at each logged hit (a stack object's leftover bytes: quirk #182)
#   (which particle codes reach 0x46e510; one VA:OFF per flag, shares the 8 trap slots)
```
Results land in `/mnt/ephemeral/opensummoners/rhost-runs/<batch>/<run>/` (`rhost.log`, last line
`RESULT key=value…`; shots `shot_fNNNNNN.png`; dumps `state_*.rhs`). The driver rebuilds +
restages automatically when `tools/rhost/*.c|h|sh` or the linked port sources change.
Runs fan out on the Windows box (`-j 8` default).

Speed (Win11 native, single run): boot→title ~1000 fps raw; full intro (4320 flips, in-game) ~830
fps with the system-stack layer; 3 parallel runs ≈ 340 fps each (contention: DirectDraw).

## Scenarios — `tests/scenarios/<name>/trace.jsonl`

```
# comments
{"meta": {"edition": "enold"}}              optional; also "savefile": "<rel path to a user\ dir or .tgz>"
{"frame": 620, "keys": [28]}                from flip-frame 620 on, exactly DIK 0x1c (Enter) is held
{"frame": 624, "keys": []}                  …released
```
A LEVEL format (sticky until the next line) of DirectInput scancodes, keyed on the flip count.
Default keymap (retail producer 0x46a880): arrows 0xc8/0xd0/0xcb/0xcd → ring ids 1/3/2/4,
**Enter 0x1c → confirm (ids 20 + 0x24)**, Esc 0x01 / Backspace 0x0e → 39, F1..F6, digits; the
action keys come from config.dat (+0x548…). `rhost.py record` writes the same format.
Saves are the game's `user\` dir (savedataNN.dat…): user data, gitignored (`_saves/`).

**Save chains — continuing a play (`"from"`, 2026-10-17):** `rhost.py record NEXT --from PREV` boots with the
`user\` dir a PURE replay of PREV leaves behind (its statue saves — EN-old writes them as `savedataNN.sdt`, kind
10040 — + config.dat): pick Continue at the title and keep playing. The trace's meta records
`"from": "PREV", "from_save": "<digest>"`, and every replay (run / det / corpus / verify, either target)
re-derives that save from PREV's trace (`final_save`, cached in `tests/scenarios/PREV/_saves/final-<target>-<key>/`,
keyed on PREV's trace + start save + edition + target) — no save file is ever committed; a chain replays from the
corpus alone. `rhost.py final-save PREV [--refresh]` shows it (slots, digest). Windows and wine derive the same
bytes (rh-combat: `f9debda624d1` both). A replay warns if the derived save's digest differs from the one the
recording started from. `record` reports whether the new play left a slot save (save at a statue before quitting
to continue it later).

**Prefix chains — leaves only (`rhost.py legs`, 2026-11-27):** an rd leg continued from a savestate (`rd new R --from
SCEN@F | end:SCEN`) files a movie that replays every earlier leg of its chain from the same start save, so the chain's
frames were run once per leg: 83 scenarios = 13.66M frames per corpus pass, 2.87M distinct (the tower chain alone: 23
legs, 8.99M frames, 0.77M distinct) — a Windows pass took 5.1 h, a wine pass 2.7 h, four passes + the bless per accepted
batch. `covered_legs()`: a scenario is COVERED when another has the same start (save, edition, chain parent), the same
inputs on every frame before the leg's end, and goes on; its LEAF = the end of that chain. `corpus` / `verify` /
`coverage` run the leaves only (41 runs); a covered leg named by `--only` brings its leaf in; `--all` runs every leg.
What a leaf run proves of a leg: frames 1 .. end-1 are the same process fed the same inputs, so the leaf's frame /
tick / RNG, its fb chain (every presented frame) and, on wine, its sem / fb series every 600 frames ARE the leg's
(checked on the blessed pure-retail data: all 42 legs, 35,982 sem + fb samples equal to their leaf's). What only the
leg's own run has: its tail (rhost idles 120 frames past a trace's end) and the end-state hash there — on Windows,
which has no sem series, that was one extra state sample per leg. Run `corpus --check --all` (pure / `--hybrid` /
`--standalone`) before a release or after a change to how a run ENDS. A default `--bless` after `det --calibrate`
leaves the covered legs' files stale: each bless records the volatile list's digest (`"vol"`), and a check under
another list says `STALE` instead of comparing (→ `--bless --all`). Keep chains short where the game allows it: a leg
started from a save (`--from save:DIGEST`) is its own short movie.

## What makes a run deterministic

| source of run-to-run difference | rhost layer |
|---|---|
| wall clock (GetTickCount — the only clock sotes reads; GetLocalTime/GetSystemTime/TZ for logs + `srand(time())`) | virtual: +16 ms per Flip, frozen between Flips; creeps 1 ms/call after 2000 calls without a Flip (busy-wait breaker, a pure function of the call sequence) ⇒ every 16 ms pace machine runs 1 update/present |
| the pump's 10 ms `SetTimer` (WM_TIMER clears the wait flag state+0x1c / SE +0x20) | fake SetTimer; `WaitMessage` clears the flag and returns |
| OS messages to the WndProc (activation pauses music + re-acquires input; paint; keys) | WndProc filter drops activation/timer/paint/input; one synthetic WM_ACTIVATEAPP(1) when the game window is shown |
| the launcher dialog (DialogBoxParamA 0x2711) | not shown: globals set as a Windowed+Launch click (exact WM_INITDIALOG→Launch round trip) |
| `srand(time(0))` in WinMain | pinned: `srand(--seed)`, default 0x4f5347 = the port's OSS_RNG_DEFAULT_SEED |
| heap placement (NT heap/LFH; Global/LocalAlloc) | fixed-address arena 0x20000000.. (rh_heap.c) |
| kernel handle numbers (CRT `__pioinfo`, mutex) | sequence-numbered fake handles (rh_handles.c) |
| GDI handle numbers kept in the heap (fonts/brushes/pens) | fake GDI handles (rh_gdi.c): slots reused LIFO like GDI's table, generation in the high byte (stale handle ⇒ invalid); retail does GetDC/ReleaseDC every flip. Periodic log: `kh=` kernel / `gdi=issued/live/hw` |
| stack placement + **system-DLL stack garbage read by retail** (uninitialized palette byte 3 at 0x586010 / 0x417c40) | fixed stack 0x58800000..0x59000000; every external call (IAT + DirectDraw7/DirectShow/fake DSound COM) runs on a separate system stack 0x58010000..0x58700000 (rh_scrub.c) |
| command line / environment / startup info / std handles | fixed values |
| temp file names (BGM .wma extraction), user's saves/config | `GetTempPathA` = `<game>\tmp\` (run-independent string) + deterministic names; overlay: game dir read-only, writes copy-on-write into the run dir, `user\` + `temp\` whited-out unless the run dir provides them |
| DirectInput devices / focus | fake DirectInput7: keyboard = the trace (GetDeviceState level + GetDeviceData edges stamped with virtual ms), no joysticks |
| BGM playback position (the music manager loops the track off IMediaSeeking::GetPositions) | real FilterGraph (exact durations), but Run/Pause/Stop/SetPositions/GetPositions patched onto a virtual playback clock; silent unless `--audible`/`--record` |
| DirectSound | silent fake with a fixed-address buffer pool unless `--audible`/`--record` |
| single-instance mutex (would collide with parallel runs / a real game) | unnamed |
| resources of "the exe" (`FindResourceA(NULL, …)` — the map loader 0x5b62a0) | NULL module → the mapped image 0x400000 |

Residual run-to-run differences: only slots holding system-DLL/COM pointers + the HWND, listed in
`volatile.<edition>.txt` (calibrated by `rhost.py det SCEN --calibrate`, masked in `state_sem` by
ADDRESS; `state_full` hashes every byte). `det` fails on any other class of difference.
**Record ≡ replay:** `--record` feeds the game through the same fake keyboard (sampled once per
flip), so the recorded trace replays to the identical semantic hash (verified 2026-10-14).
**Stable across rhost rebuilds:** everything retail may point at that rhost owns lives at a fixed VA
(fake COM objects, command line / environment buffers: `rh_fixed_alloc`, 0x5f080000), and
`SetUnhandledExceptionFilter` hands retail NULL as the previous filter (the CRT keeps it at
0x8a9ef8). Verified: a deliberate host layout shift leaves every state hash unchanged. (Per-boot
ASLR of ddraw/dinput/dsound/ole32/quartz does not move the hash either: `--perturb-dlls`.)

**The render gate (`--fb-hash`, 2026-10-16):** at each Flip entry the composed back buffer (visible width,
pitch padding left out) is hashed and chained: RESULT `fb=` / `fb_frames=`, `fb=` on the `--hash-every`
lines. `corpus --bless/--check` always pass it (expected `fb`; wine also `fb_series`): pure ≡ hybrid in pixels
on every presented frame. Deterministic per platform (wine ≠ Windows pixels, each stable run to run).

**semv's external map is an envelope:** a gap of up to 4 MB between non-deterministic mappings counts as
external too. Wine places a 2 MB system block in whichever gap is free when its thread asks (two layouts
across runs), and a plain integer (a byte tuple like 0x09090908) then fell inside the map in one run only:
rh-combat's wine series flaked f13200..f51000 (pure runs too). Re-blessed the wine series with the envelope.
The whole system zone between rhost's image and its arena (0x05c00000..0x20000000, minus rhost's own pages)
counts as external too: wine's heaps grow there to a high-water mark that varies by thread timing (2026-10-17:
0x0ac8.. vs 0x0bc5.. in two identical hybrids).

**Probes:** `--trap VA` lines carry 11 stack words (`args`, after the return address); `--trap-frames A-B` logs
only inside a frame window; `--heap-trace A-B` logs every HeapAlloc / HeapFree there (size, block, ebp chain:
diff pure vs hybrid sequences for an allocation-order divergence); every access violation is logged (`AV fN at VA (read/write addr)`, registers, the
ebp chain — symbolize port frames with `nm -n build/rhost/rhost.exe`); a foreign `HeapFree` logs its callers.

**REPLACE reaches port→port calls too (2026-10-17):** a hook redirects retail's `call` sites to its wrapper; a
ported caller reaches its callee through an engine-call slot (`g_eng.hXXXXXX` = retail's VA) or decomp2c's `RC_`
(`g_eng.retail(va)`) instead — before, those ran retail's even when the callee was replaced (the ported room
loop's render 0x48c150 never ran as port code).  After installing the hooks rhost retargets every slot holding a
replaced VA to the hook's wrapper (retail's convention) and `g_eng.retail` returns it.  The shadow GUARDS (`gd_*`:
a port phase reaching an external effect aborts its comparison) call through `rh_retail` too (2026-10-23): before,
a guarded slot (the input re-poll, DirectInput, the BGM player, the talk steps, …) ran retail's body even with its
callee replaced — 17 functions `coverage --hybrid` caught.  By-address functions (window procedures, the CRT's
static initializers, callbacks) take an entry patch under REPLACE (`BYADDR`, rh_hooks.c).

**The undefined-data oracle (2026-11-24, parity-ledger R13):** where retail reads a stack slot it never wrote and
the value steers logic (quirk #185: spike traps' retract damage), the port can not reproduce it (another callee's
leftover). A pure `corpus --bless` runs `--undef-record` (a jmp stub at each `UNDEF_SITES` row, rhost.c — touches no
retail stack, verified: pure rng / sem / fb identical with it on) and files the reads run-length as
`tests/scenarios/<s>/undef[.wine].txt.gz`; `corpus --check --hybrid / --standalone`, `run --hybrid / --standalone` and
`hookbisect` stage that file and pass `--undef-feed`, which hands the values in order to the port's `UNDEF_READ(site,
v)` seam (`src/engine_calls.h`). The product has no feed: the port's own value. Log: `undef-feed-total served=N of M
missed=K` (missed > 0 or served < M on a complete run ⇒ the call order diverged). New site = a row + the port's
`UNDEF_READ` at the read + one stub per esp offset.

## Hooks — port functions vs retail on identical state (`--hook shadow:NAME[@N],replace:NAME`)

`rh_hooks.c` registry; port code is linked in, compiled with the port's own `-std`. RET hooks
compare return + listed state (`rand`: the seed word); FIELD hooks compare the exact fields a
function may write (`input_poll`: every ring record id). `replace:` runs the port INSTEAD of retail
(hybrid mode). A port function never calls its own retail VA. Add one = a wrapper + a table row,
then add it to `VERIFY_HOOKS` in rhost.py.

**Shadow guard:** a full-state shadow runs retail, restores the pre-state, then runs the port —
anything EXTERNAL the call does (outside the arena snapshot) would happen twice. The engine-call slots
with such effects are bound to guard stubs (`gd_*` in rh_hooks.c: the surface free 0x5b9390, the
DirectSound buffer release 0x5bb3a0, DeleteObject, the DirectInput calls, the input re-poll 0x40fe00,
and the script engine 0x40c380 for modes other than 3/4 — room-start / touch scripts drive DirectShow /
DirectDraw): in the PORT phase they skip the call and `rh_shadow_abort()`; the shadow keeps retail's
result and counts the call `skipped`. Those calls are proven by `replace:` + `corpus --check`. Check
that a set of shadows does not perturb the run with `corpus --check --hook shadow:…`.

**Caller-stack objects (2026-10-16):** the arena snapshot does not cover the stack, so a function writing
through a pointer into its CALLER's frame (the body copies the integrator hands its per-type handlers, a
menu context, a text buffer) used to leak the retail phase's writes into the port phase (the port then
ran on retail's result — found by `slash_step` 0x461240: ret 1/0 with "equal" state).  The GX hooks
(TC_HOOK / ST_HOOK / TC_HOOK_R) now go through `full_shadow_gx`: every argument (or `this`) pointing into
the fixed stack above the wrapper's frame gets a 0x300-byte window saved before the retail phase, put
back for the port phase, compared after it ("the caller-stack object differs at …"), and left as retail
had it.  Custom wrappers with stack objects do the same by hand (`key_token_replace`).

**Hybrid proof (2026-10-14):** with `rand` + `input_poll` either SHADOWED or REPLACED, all 6 scenarios
(EN-old + EN-SE) end byte-identical (semantic) to pure retail (`corpus --check --hook …` PASS); verify:
rand 69,420 calls / 0 diverge, input_poll 42,125 / 0. This needs retail's uninitialized stack reads
(quirk #123 class) neutralized, otherwise any port code on the retail stack changes what they copy
into the heap: `uninit-fix` (rhost.c `UNINIT[]`, per edition) zeroes byte 3 at every call of the
palette copy (EN-old 0x491770 / SE 0x48c300, 15–16 callers), the inline palette before the 1 KB copy
(0x4181df / 0x41233f) and the move-command pad (0x440dd1 / 0x43bccc); site D (quirk #130) zeroes every
heap block on allocation (MSVC6 `___sbh_alloc_block` 0x5c73fd / 0x5f7afa + the rh_heap arena) — reused
blocks otherwise leak stale DirectDraw pointers into partially-initialized nodes. `--no-uninit-fix` = raw retail.
**Windows binary = `oss-rhost.exe`** (openrecet's restage kills processes named `rhost` by name).
Census recipe for the next site: `run X --dump-at end` pure vs hooked → `rhs.py A B` →
`--watch-write VA@0` on a differing address (every value change + writer EIP) → read it in all_ida.asm.

## Editions (`--edition`, or `{"meta":{"edition":…}}` in the trace)

`enold` (EN Steam 2012, the port's target) and `ense-en` (EN Steam SE build 24635888,
2026-08-10; NOT the current Steam build 27429345, which the `ense-en` IDA export now is: the VA list to move
rhost is in `docs/findings/game-editions-and-voice.md`). Each is a row in `EDITIONS` (rhost.c): the engine VAs the host touches. SE values come
from `tools/ida/crosswalk.py`. Game data: `C:\oss-rhost\game\{enold,ense}\` (pristine copies,
`win/stage-game.ps1`).

## Windows plumbing (separate from openrecet — both can run at once)

- `ssh win-wifi` (`RHOST_WIN`, default `galaxybook` = the owner's quiet laptop since 2026-11-25; cutestation = `win-wifi`, its wired `win` alias is not connected) = Windows OpenSSH (PowerShell). sshd runs in session 0 (no desktop ⇒ no
  DirectDraw), so batches go through **`win/runner.ps1`**, a FIFO queue runner in the interactive
  logon session: scheduled task **`oss-rhost-runner`**, queue **`C:\oss-rhost\queue`**.
  openrecet uses `orc-rhost-runner` + `C:\orc-rhost\queue`: no shared files, names, mutexes or
  windows; each rhost process is hermetic (unnamed mutex, off-screen non-activating window).
- `C:\oss-rhost\{bin,game,runs,queue}`.

## Wine target (headless: bunker, else maximus) — `--target wine` (or `RHOST_TARGET=wine`)

**USER 2026-11-14: every `--target wine` batch runs `--headless`** (fake devices: frame / tick / RNG / fb equal to real
devices, `docs/findings/headless-devices.md`; ~500–2000 fps vs 30–150 under Xvfb on a loaded maximus) **on the bunker when
it answers, else on maximus** (`rhost.run_batch` → `wine_host()`). `RHOST_WINE_HOST=local|bunker` forces one;
`RHOST_WINE_REAL=1` = the old Xvfb real-device path below (local only). `expected.wine.json` = the headless runs
(re-blessed 2026-11-14; full corpus on bunker -j 8 ≈ 7 min). Real-device truth = Windows.

The old real-device path (`RHOST_WINE_REAL=1`): same batches, run locally in parallel under `xvfb-run` (16-bit screen) + wine 11: a prefix whose
`drive_c/oss-rhost` → `/mnt/ephemeral/opensummoners/wine/root` (bin/, runs/, game/<ed> → local game
data: `game/ense` = links into the Linux-Steam SE install + the unpacked exes; `game/enold` needs a
copy of `C:\oss-rhost\game\enold`). **A valid LOGIC oracle:** frame/tick/RNG identical to Windows
(SE boot f900 rng 9d661dcf; rh-se-newgame rng 7ba076a4 / tick 1663 both), deterministic run-to-run;
state hashes differ from Windows only environmentally, so wine keeps its own `expected.wine.json`.
Pixels + speed are Windows truth (wined3d on llvmpipe: ~190–260 fps). One Xvfb per batch is shared by
all workers (one wineserver per prefix; per-run displays die with BadWindow). **One wine batch at a time:** a
batch's start runs `wineserver -k` on the prefix, so a second batch kills the first one's runs mid-flight (they end
with NO RESULT). A retail crash under wine can hang the batch in `winedbg --auto`: kill that batch's exact pids
+ `WINEPREFIX=<ours> wineserver -k` (sibling projects run their own prefixes and wineservers). Known flake: under
6-way parallel load one rh-errands-walk wine run in ~5 ended with a different state hash (frame/tick/
rng equal) — not reproduced by `det --target wine`. Use it when the Windows box is unavailable or
for wide parallel sweeps.

## Decompile + gate notes (moved from CLAUDE.md, 2026-12-06)

- **IDA export order:** decompile AFTER class recovery with a cleared cfunc cache (`oss_ida_export.py`, 2026-10-16).
  Before that, ~19.7k lines showed callers of now-thiscall methods WITHOUT their `this`, and decomp2c's "caller's this"
  guess was wrong in places (e.g. `beh_47adb0(c, …)` vs retail's `ecx = v43`). After touching the exporter:
  `ida.py export --kb --fresh`.
- **IDA pointer-typing trap:** an int IDA typed as `_DWORD *` makes `v86 += 6000` mean +24000 in the asm
  (`char_physics` boost bug, 2026-10-16). Check `+=` / `-=` on pointer-typed locals (esp. `vN = (_DWORD *)this->field_X`)
  against the asm.
- **Hybrid on wine:** `corpus --check --hybrid` also compares the state hash every 600 frames (`expected.wine.json`
  `sem_series`, `semv`): transient divergences a room reload erases show there; `hookbisect SCEN --frames N` names the
  breaking hook.
- **Chain leaves:** corpus / verify / coverage run only each prefix chain's LEAF (`rhost.py legs`); `--all` (every leg,
  their 120-frame idle tails + end-state hashes) before a release, not per batch.

## Not yet

JP-SE profile, joystick recording, EN-old game data on maximus for wine.
