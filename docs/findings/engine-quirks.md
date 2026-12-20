# Engine quirks

A running collection of small things the original Fortune Summoners
engine does that are weird, charming, or inexplicable.  Each entry is
short — one paragraph or two, optional code snippet, source pointer.

> Add an entry whenever something makes you blink at the decompiler output;
> bias toward recording it before you forget *why* it surprised you.  This is
> **retail ground-truth behaviour ONLY** (offsets/formats/control-flow/UI facts
> read off the original) — port state / "deferred"/"stub" notes go in
> FRONT/HANDOFF/port-debt, per CLAUDE.md "Log engine quirks as you find them".
> Format: a numbered entry, 1–3 short paragraphs, an optional code snippet, and
> a `> 📍` pointer to the source (Ghidra address, our port file, or a
> `findings/*.md` section).  Cite the entry number in commit messages.

---

## 1. The bulk of the .exe lives in `.rsrc`, not `.text`

`sotes.exe` is 64 MB on disk, but `.text` is only 1.85 MB.  56 MB is in
`.rsrc` — the PE resource directory.  This is an unusual choice for a
2012-era Windows game; most contemporaries shipped assets in separate
archive files (`.pak`, `.dat`, `.cpr`) and kept the .exe lean.

Lizsoft may have done this to keep all assets in a single tamper-proof
file (the Steam DRM wrap *only* covers the `.text` section; the
resource directory's bytes survive Steamless unmodified, so a comparison
of pre- and post-Steamless sotes.exe is a fast way to confirm where the
asset payload lives).

Possibly relevant: `sotesd.dll` (168 MB) and `sotesw.dll` (82 MB) are
also disproportionately large for code; they may be additional
resource-style asset bundles.  TBD which is which until we look at the
imports of both DLLs and the `LoadLibrary` calls in `sotes.exe`.

> 📍 See `docs/PLAN.md` §4 for the section table.  Confirm by extracting
> .rsrc with `wrestool -x vendor/original/sotes.exe` once we set up an
> extractor.

---

## 3. The startup launcher is a Win32 dialog with class `#32770`

Before sotes.exe ever reaches `WinMain`'s main-window creation, it pops
a modal Win32 dialog ("Fortune Summoners Ver1.2 - Product Ver. -",
class `#32770` = the standard system dialog class) with:

| ctrlID | text                                     |
|--------|------------------------------------------|
| 10019  | "Screen Mode" (group label)              |
| 10020  | "Windowed Mode" (radio)                  |
| 10022  | "Fullscreen Mode" (radio)                |
| 10025  | "Zoom Mode(1280x960)" (radio)            |
| 10026  | "Zoom Mode(1920x1440)" (radio)           |
| 10021  | "Graphics Quality" (group label)         |
| 10006  | "High" (radio)                           |
| 10007  | "Medium" (radio)                         |
| 10008  | "Low" (radio)                            |
| 10018  | "VRAM Use" (group label)                 |
| 10015  | "Minimal" (radio)                        |
| 10016  | "Normal Use" (radio)                     |
| 10017  | "Use All" (radio)                        |
| 10023  | (warning text about VRAM + high quality) |
| 10024  | "Disable Sound" (checkbox)               |
| 10003  | "Launch" (button)                        |

Most engines of this era ship a separate `*config.exe` for this; here it's
baked into the main exe and gates the actual game launch.  This means
the harness can't reach any engine code without first dismissing the
dialog — see `tools/frida/opensummoners-agent.js`
`installPeriodicWindowScan` for the auto-handler that EnumChildWindows
the dialog, ticks "Disable Sound", and PostMessages `BM_CLICK` to the
Launch button.

> **The native capture proxy dismisses this dialog IN-PROCESS via INJECTION (ckpt 164).**
> An EXTERNAL dismiss can't work: a WSL-interop PowerShell can't grab the interactive
> desktop's foreground (`SetForegroundWindow` returns False), and this dialog ignores a posted
> `BM_CLICK` / `WM_COMMAND` / `WM_LBUTTONDOWN+UP` to the Launch button from a non-foreground
> external process — only a REAL foreground click, or an in-process message, advances it.  The
> old "drop `ddraw.dll`, let the exe load it, the proxy's harness dismisses post-load" scheme
> ALSO broke independently: the game loads `System32\ddraw.dll`, not an app-dir drop (ckpt
> 164), so the proxy never loaded at all.  **FIX:** `build/inject.exe` force-loads the proxy
> DLL by full path into the `CREATE_SUSPENDED` process, so the proxy is live BEFORE the main
> thread shows the dialog → the harness `installPeriodicWindowScan`-equivalent (`harness.h`)
> `PostMessage(BM_CLICK)`s the Launch button IN-PROCESS (works) and the capture is hands-free.
> (Confirmed: `[harness] clicked launch/OK button ('Launch')` then the game renders.)

The dialog appears even on the Steamless-unpacked exe — it's not part of
the DRM layer.  It's the engine's own first-run-style config dialog,
shown every startup, with selections persisted somewhere (TBD which file).

> 📍 First captured 2026-05-24.  See PROGRESS.md for the dialog-bypass
> harness work and `tools/frida/opensummoners-agent.js` for the
> implementation.

---

## 4. Main game window class is `CLASS_LIZSOFT_SOTES`

Once the launcher dialog is dismissed, the engine creates its main game
window with class name `CLASS_LIZSOFT_SOTES` — a Lizsoft-specific class
they apparently use across their products.  Title matches the dialog
("Fortune Summoners Ver1.2 - Product Ver. -") which means a window-
class-only filter (without a title check) would be the safest way to
distinguish "the game window" from "the launcher dialog" in our
harness.

> 📍 Captured 2026-05-24.  See the agent's `hwnd_seen` events.

---

## 2. Steam DRM is SteamStub Variant 2.1 — Steamless unpacks cleanly

The on-disk `sotes.exe` is wrapped with SteamStub Variant 2.1 (the
classic 2011-2013 era variant Lizsoft would have had access to when they
went up on Steam in Jan 2012).  `Steamless.CLI.exe` identifies the
variant on first sight and reconstructs the original entry point and
code section without any manual help: original entry RVA `0x03d0f2ee`
inside the appended `.bind` section becomes `0x004c0a8f` inside `.text`
after unpacking.

The Steam DRM only covers the `.text` section.  Post-Steamless, all
non-code sections (`.rdata`, `.data`, `.rsrc`) byte-match the pre-Steamless
file.

> 📍 `tools/setup.sh` does the detection (objdump section list) +
> unpacking.  See `docs/PROGRESS.md` 2026-05-24 for the SHAs.

---

## 5. `Zoom Mode(1920x1440)` is in the dialog resource but unconditionally hidden

Control `0x272A` (10026) — "Zoom Mode(1920x1440)" — exists in the launcher
dialog resource (§3 enumerates it) but the DLGPROC calls
`ShowWindow(GetDlgItem(hDlg, 0x272A), SW_HIDE)` on every WM_INITDIALOG.
The scrape path at `0x00401424+` doesn't read its state either.

So Zoom mode in this build means only 1280x960, despite the .rc suggesting
two choices.  Best guess: 1920x1440 was either too expensive on 2012-era
hardware or never finished; the dev took the toggle out of the UX without
ripping the control out of the resource file.

> 📍 See `docs/findings/launcher-dialog.md` for the WM_INITDIALOG flow.

---

## 6. Launcher radio enums start at 3, not 0

Every saved radio in the launcher dialog uses **3 / 4 / 5** as the three
possible enum values; the "Disable Sound" checkbox writes 3 or 4 (not
0/1).  The same +3 offset appears in `config.dat`'s on-disk layout — when
we ship our extractor + writer, we have to faithfully reproduce this
offset.  Looks like the enum was re-numbered at some point and they
didn't rebase to zero.

> 📍 `DAT_008a9b48/4a/4c/4e` in `docs/findings/launcher-dialog.md`.

---

## 7. Three launcher controls are permanently EnableWindow(false)'d

IDs `0x271C / 0x271D / 0x271E` (10012/10013/10014) are greyed out at every
`WM_INITDIALOG` with no path to ever re-enable them.  Visible but
non-interactive in the dialog — probably correspond to abandoned options.

> 📍 `docs/findings/launcher-dialog.md` §"WM_INITDIALOG".

---

## 8. `config.dat` is XOR-obfuscated with a plaintext header

`vendor/original/user/config.dat` (840 bytes) carries a 16-byte plaintext
header followed by 824 bytes of XOR-obfuscated body.  The key byte 0x88
is dead obvious because runs of zero plaintext decode to `88 88 88 88`
sequences in the file, and the file is *full* of them.

```
000000 10 00 00 00 11 27 00 00 34 03 00 00 db 56 00 00
       [hdr=16   ][ver=0x2711][datsz=820][checksum   ]
000010 34 51 bc 3d 8c 88 88 88 f5 05 63 88 8a e3 67 88 …obfuscated…
```

`0x2711` is the `DialogBoxParamA` resource ID for the launcher dialog —
nice cross-confirmation that this file is "the launcher's settings".
Format details TBD; defer to Phase 2's `docs/formats/config-dat.md`
when we write the extractor.

> 📍 Hex peek: `od -A x -t x1z -v vendor/original/user/config.dat`.

---

## 9. The "main game window" uses a different WndProc than the "Please wait" window

The engine registers **two** window classes inside `FUN_005a4770`:

- `CLASS_LIZSOFT_WAIT` (reg site `0x5a4ca8`, WndProc `0x401210`) — the
  splash window that paints "Please wait." while the bootstrap runs.
- `CLASS_LIZSOFT_SOTES` (reg site `0x5af314`, WndProc `0x5b12e0`) — the
  actual main game window the player sees.

Both register the same WNDCLASSEX layout (style `CS_HREDRAW|CS_VREDRAW`,
default cursor, no menu) just with different class names + WndProcs.
An earlier read assumed both used `0x401210`; the WAIT one does, but
the main game window's WndProc is `0x5b12e0`, which is what handles
WM_PAINT-for-the-real-game, WM_CLOSE→ExitProcess, WM_ACTIVATEAPP, and
WM_TIMER.

> 📍 See `docs/findings/winmain-and-bootstrap.md` "Two WndProcs, two
> classes" section.

---

## 10. The pump only breaks out when `DAT_008a952c != 0` (WM_ACTIVATEAPP flag)

`FUN_005b1030`'s outer spin loop:

```c
while (1) {
    while (PeekMessageA(&msg, NULL, 0, 0, PM_REMOVE)) { ...dispatch... }
    if (DAT_008a952c != 0 && state->[0x1c] == 0) break;
    WaitMessage();
}
```

`DAT_008a952c` is set by the main-window WndProc on `WM_ACTIVATEAPP`
(see quirk §9).  A hidden window in our harness doesn't naturally
get focus-activated by the OS, so the flag stays 0 and the pump
spins forever the first time the engine calls into it.  The Frida
harness fixes this by `PostMessageA(hwnd, WM_ACTIVATEAPP, TRUE, 0)`
to the main game window as soon as the periodic window scan finds
it.

This is also why early bring-up runs (before this fix) saw
`msg_ticks == 0` even with `--turbo --hide-window`: not that the
engine couldn't pump, but that pump entered, found no activation
flag, and spun.

> 📍 See `tools/frida/opensummoners-agent.js installPeriodicWindowScan`
> "main window appearance" branch.

---

## 11. `0x01FFFFFF` is the engine's "no color key" sentinel

Throughout the DDraw surface code (`FUN_005b8b40`, `FUN_005b95c0`,
`FUN_005b9830`) the value `0x01FFFFFF` is passed where you'd expect
a color key.  It's a sentinel: `FUN_005b9830` checks
`if (param_1 == 0x01FFFFFF)` and skips the `SetColorKey` call,
storing a flag in `self->[0xd4]` to mark the surface as "no key
attached".

An earlier read of this constant treated it as some kind of
"unlimited / best-fit hint" to DDraw; that was wrong.  It's not
passed to DDraw at all — it's a marker the engine uses internally.

> 📍 `docs/findings/ddraw-init.md` § "FUN_005b9830".

---

## 12. The engine's 24-bit pixelformat case falls through to 32-bit

In `FUN_005b8c00`'s surface-format switch:

```c
switch (bpp) {
  case 8:  ddpf.dwFlags |= DDPF_PALETTEINDEXED8; break;
  case 16: dwRBitMask = 0xF800; dwGBitMask = 0x07E0; dwBBitMask = 0x001F; break;
  case 24:                                   // ← falls through
  case 32: dwRBitMask = 0xFF0000; dwGBitMask = 0xFF00; dwBBitMask = 0xFF; break;
}
```

Case 24 and case 32 share the same masks (XRGB8888 layout) even
though a real 24-bit DDraw surface is packed RGB888 with no padding.
Probably harmless — DDraw ignores `dwRGBBitMasks` for 24/32-bit
surfaces in practice — but our port should faithfully reproduce the
fallthrough to keep the DDSURFACEDESC2 byte-identical for diffing.

> 📍 `docs/findings/ddraw-init.md` § "FUN_005b8c00".

---

## 13. `sotesd.dll` carries a 60-byte hand-rolled signature check

The first thing `FUN_005a4770` does after `LoadLibraryA("sotesd.dll")`
is verify that resource ID `0x7DE` (2014) contains a recognizable
60-byte ASCII signature.  Each byte in `sotesd.dll`'s resource (at
offsets 60..119) is treated as an index into `A..Z` by adding `0x41`,
producing a 60-character string compared against the engine's
hardcoded constant:

```
JFDGGIUABCVJIEKAUYLPOFDEQBVGSKOLJSCKPIFAXMHGYELSDOBFRKVGBAKB
```

If the comparison fails the engine logs `"Necessary resource (B) is
not found."` and `ExitProcess(0)`.  Looks like a manual integrity
seal — the author typed a random key once, baked it into both the
engine and the data DLL, and shipped them together.

Implication for the drop-in port: we must either reproduce the
identical check (and refuse to run if the user's sotesd.dll has been
tampered with) or just no-op it.  No-op is the cleaner choice — the
check serves no purpose in a behavior-fidelity port that links
against the user's own legit sotesd.dll.

> 📍 `docs/findings/asset-loader.md` § "sotesd.dll signature check".

---

## 14. PE has 1768 Ghidra-recovered functions but several "load-bearing" ones are reached only via function pointer

Ghidra's auto-analysis misses functions that are never the target of a
direct call — common when the engine uses C++-style vtables or stores
callbacks in globals.  Confirmed misses so far:

- `0x4013c0` — launcher DLGPROC (passed to `DialogBoxParamA`)
- `0x401210` — `CLASS_LIZSOFT_WAIT` WndProc (stored in WNDCLASSEX)
- `0x401730` — VRAM-group enable helper (called from the missed DLGPROC)
- `0x5b12e0` — `CLASS_LIZSOFT_SOTES` WndProc — actually Ghidra DID pick
  this up (decompiled output exists) but it has no callers; only
  reachable via a stored function pointer in the second WNDCLASSEX.

Workflow: when grepping Ghidra output for callers of a callback type
(WndProc, DLGPROC, vtable entry) and getting zero hits, fall back to
radare2 (`af @ <addr>; pdf`) on the address you find by scanning for
the function-pointer write site, not by Ghidra's call graph.

> 📍 When Ghidra's call graph shows zero callers for a callback type, fall back
> to radare2 (`af @ <addr>; pdf`) on the function-pointer write site — the
> second-line tool. Decompile-reading conventions are in CLAUDE.md "Disassembly".

---

> **Entries #15 onward were harvested by the `opensummoners-subsystem-survey`
> workflow (2026-05-29; 16 band-mappers + 6 forward-path scouts).** They are
> *decompile-grade* — strong leads, byte-verify offsets before a port leans on
> them. The survey reported 136 quirks total; these are the load-bearing /
> charming subset. The full set + the subsystem map is archived at
> `docs/audit/subsystem-survey-2026-05-29.json` (mine it instead of re-running).

## 15. `DAT_008a9b50` is the whole engine's god-object singleton

Almost every gameplay subsystem reaches state through one global pointer,
`DAT_008a9b50` (appears 32+ times across the `0x4a****`–`0x5b****` survey
alone).  It is effectively a single large C++ class instance holding *all*
the pools and sub-managers at fixed offsets:

- `+0x1038` → scene-state struct (`[0]`=map/area id, `[1]`=screen/mode id
  like `0xd2`/`0xf0`/`0x136`/`0x300`, `[4]`=event-specific context).
- `+0x1160` → 32-slot on-screen entity registry.
- `+0x2780` → difficulty mode; `+0x2784` game-mode; `+0x2798` boss-AI state.
- `+0x27a0` → global frame/spawn counter (see #18).
- `+0x2790` → NPC list.

This is a load-bearing architectural choice: the port must preserve a single
shared instance (or thread-wrap it) — scene handlers are *not* passed their
state via ctor, they read the singleton.

> 📍 survey band `0x4a0000-0x4d0000` + `0x5a0000-0x5bdab0`.

## 16. The universal frame pump and the `return 6` quit convention

Every scene handler — title, dialogue, dungeon, battle — is written as a
single big function that, hundreds of times, sets some state then calls a
frame-pump (`FUN_00439680` for gameplay scenes; `FUN_005b1030`
/`app_pump_frame` for the title path) and checks the return: **`6` means
"user cancelled / quit"** and unwinds the entire scene immediately.  There is
no exception machinery and no explicit dtor calls — cancellation is just this
magic return code propagated up by hand, and cleanup is assumed automatic.

Port-critical: the pump *must* yield to the Win32 message loop and poll input
each call.  A blocking reimplementation will hang the whole game, because the
scene functions never return to an outer loop on their own.

> 📍 survey band `0x4a0000-0x4d0000`, `0x4d0000-0x540000`.

## 17. Asset / entity directory is keyed by opaque 32-bit hash IDs — and we know some names

Characters, items, and NPCs are resolved through `FUN_00556eb0(<hash>)`, a
string-id → resource-pointer resolver.  The hashes are baked 32-bit constants
with no enum in the binary.  The survey recovered a few mappings worth their
weight in gold for future RE:

- `0x5f5e165` → main PC **Arche**
- `0x5f5e166` → companion **Sana**
- `0x5f5e168` → dummy/placeholder party slot sentinel (party-validity check
  compares `char+0x9f0` against this to skip empty slots)
- `0x35a4e902` → teacher **Sophia**

Scene/mode IDs are a *separate* family of sparse magic constants
(`0x11300`, `0x1124c`, `0x186a1`–`0x186b0` magic-move classes, `0x186ca`+
scene ids) that appear only as switch cases.  Recovering the full ID→name
tables (from the data section or by Frida-tracing the resolver) is a standing
task; record every mapping you confirm here.

> 📍 survey bands `0x4a0000-0x4d0000`, `0x4d0000-0x540000`, `0x540000-0x560000`.

## 18. Global frame/spawn counter resets at `0xffffff`, not a power-of-two wrap

The counter at `DAT_008a9b50+0x27a0` increments per entity state-change /
spawn and, instead of a cheap power-of-two mask, *resets to 0 when it reaches
`0xffffff`* (16,777,215).  Most engines wrap with `& (N-1)`; this deliberate
decimal-ish ceiling smells like avoidance of an arithmetic edge case in the
sprite-scheduling math.  Preserve it — code downstream compares against it.

> 📍 survey bands `0x450000-0x470000`, `0x540000-0x560000`.

## 19. The "object perpetuity state area has been fully used" crash log

When the object-spawn pool (`base+0x1804`, capacity `base+0x7804`) hits
`0x800` entries, the allocator doesn't realloc — it `GetLastError()`s,
`FormatMessageA`s, and `OutputDebugString`s the literal string *"The object
perpetuity state area has been fully used"* into `DAT_008a9534` right before
falling over.  A hard 2048-entry ceiling that was clearly runtime-tuned, with
charmingly bureaucratic telemetry on the way down.

> 📍 `FUN_004a63d0:35`, `FUN_004b3b20:61`.

## 20. The "scene function" is a degenerate coroutine: `in_ECX[5]` is the resume counter

Every large scene/dialogue function uses object field `in_ECX[5]` (i.e.
`+0x14`) as a plain phase counter: `0`=init, `1`=loop, `2`=outro, etc.  On
first entry it initialises; on every later frame it re-enters and an `if`
ladder jumps to the matching phase.  No actual continuation/stack state is
saved — it's a hand-rolled coroutine where the only persisted thing is *which
branch to run next*.  This makes the functions enormous, re-entrant per
frame, and extremely fragile to edit (insert a phase and every later index
shifts).

> 📍 survey bands `0x4a0000-0x4d0000`, `0x4d0000-0x540000`.

## 21. Character/sprite struct stride is `0x294` (660 B), entities `0x300`

Sprite/character arrays are indexed `base + idx*0x294` everywhere in the
render path, with hot offsets `+0x04` x, `+0x08` y, `+0x40` w, `+0x44` h,
`+0x48` sprite-state enum, `+0x5c` duration, `+0x66` frame-count, `+0x2c`
rotation-mode (0–3).  Gameplay *entities* are a different pool at `0x300`-byte
stride, and actor state at `0x140`.  These strides are load-bearing: a single
misread offset (Ghidra sometimes shows `0x290`/`0x298`) silently corrupts the
whole renderer.  Byte-verify before porting any sprite code.

> 📍 survey bands `0x480000-0x490000`, `0x490000-0x4a0000`, `0x420000-0x430400`.

## 22. RNG is the classic MS-rand LCG, seeded once globally

`FUN_005bf505` is `DAT_008a4f94 = DAT_008a4f94*0x343fd + 0x269ec3; return
(seed>>0x10)&0x7fff` — the textbook Microsoft `rand()` LCG.  It is used
*pervasively*: sprite-effect timing, ability cooldowns, damage variance,
difficulty scaling, even per-animation frame jitter (it's called multiple
times per render in some animators, not seeded per frame).  Faithful play
requires reproducing the **seed initialisation order**, since the whole game's
randomness is one shared stream.  (One survey agent guessed "Mersenne
Twister" elsewhere — the constants prove it's the simple LCG; trust the
constants.)

> 📍 `FUN_005bf505` (band `0x5a0000-0x5bdab0`).

## 23. Input auto-repeat is hand-rolled: 300 ms first delay, then 100 ms

`FUN_0043ca40` implements key/pad repeat entirely in C with no DirectInput
repeat setting: first press freezes for `GetTickCount()+300`, then switches to
a 100 ms repeat window.  Slow first repeat, fast thereafter — the classic
arcade/console menu feel, deliberately reproduced.  Input events live in a
consume-on-read ring buffer at `+0x108` (3-dword slots `[button_id, timestamp,
state]`, backward linear search, head index at `+0x0c`); a poll that matches
`state==1` clears the slot.

> 📍 `FUN_0043ca40`, `FUN_0043c110`, `FUN_0043ce50` (band `0x430000`).

## 24. Gamepads are lazily attached on the first menu *confirm*, never at boot

DInput joysticks are not enumerated during init.  `FUN_005ba120` (acquire up
to 2 pads into `DAT_008a93dc[0..1]`) is called only when the title menu sees
action `==3` (confirm) for the first time.  A headless/turbo smoke run that
exits before "press start" therefore never attaches a pad — and that's
correct behaviour, not a bug.  Keyboard works throughout; only pad acquisition
is deferred.

> 📍 `FUN_0056aea0:528-542`, `FUN_005ba120`.

## 25. BGM is played by writing the WMA to a temp file and RenderFile-ing it

Music (WMA resources in `sotesw.dll`) is *not* streamed from memory.
`FUN_005bc150` extracts the resource bytes to a `GetTempFileNameA` path, then
`FUN_005bab10` builds a DirectShow/WMF graph via `CoCreateInstance`
(`IGraphBuilder`, IIDs in `DAT_00850f08/28/58`) and `RenderFile`s the temp
file; the temp file is deleted after.  Most engines use an in-memory IStream;
this one round-trips through disk for every track.  SFX, by contrast, go
through DirectSound (ZDS) with a **50-voice** polyphony ceiling (`0x32`).

> 📍 `FUN_005bc150`, `FUN_005bab10`, `FUN_005bbeb0` (band `0x5a0000-0x5bdab0`).

## 26. "Disable Sound" gates the music manager (ZDM) only, not DirectSound (ZDS)

The launcher "Disable Sound" checkbox sets `settings[0x21c]=1`, which skips
**ZDM** (music) init but leaves **ZDS** (DirectSound primary buffer + SFX)
fully initialised.  Practical upshot for the harness: you can exercise the SFX
path with music disabled, isolating audio bring-up.

> 📍 `FUN_005ba6e0` boot driver; cross-ref `findings/audio-init.md`.

## 27. Title menu item order is hardcoded `0x1a, 0x1c, 0x1e, 0x1d, 8`

The five title entries (New Game / Load / Options / ? / Exit) are populated in
that fixed action-id sequence, and the loop matches each against
`DAT_008a6e80+0xa60` — a **save-game validity flag** — to pick the initial
highlighted slot (so "Continue" only auto-selects when a save exists).  Reorder
or omit a slot and menu init breaks.

> 📍 `FUN_0056aea0:401-464`.

## 28. The title intro is one reused 0..1000 fade ramp across 8 phases, then a "breathing" menu oscillator

The whole studio-logo → title-logo → "press button" → sparkle intro is driven by
a **single** fade accumulator (`uVar15`, range 0..1000) that is reset and
re-purposed at each phase boundary, with a *different per-phase increment*
(`+20`, `+10`, `+100`, `+10`, `+20`) and *two distinct saturation idioms*: the
fade-*in* phases clamp with a plain `if (v > 1000) v = 1000` after the add, while
the fade-*out* phases (2 and 10) and the menu cross-fade use a branchless
`max(v - d, 0)` (`setl bl; dec ebx; and ebx, eax`).  Phase advance is gated
sometimes by the fade reaching its rail and sometimes by a *separate* hold-timer
(`local_68`) — e.g. phase 5 saturates the fade in 10 frames but holds for 40.

Once the menu is up (phases 8/9) the same `uVar15` first ramps to 1000, then a
*second* ramp `local_58` oscillates **up to 1000 (phase 8) then back down to 0
(phase 9), forever** — this is the menu highlight's pulsing "breathing" glow, a
two-state loop with no exit except a menu action.  The phase-7 sparkle intensity
is `(fade * 0xe0) / 900 + 0xc0` and is only spawned while `fade < 850`, so the
sparkles fade out *before* the ramp tops out.

> 📍 `FUN_0056aea0` `switch(local_64)` @ `0x56b153..0x56b5c1`; ported as the pure
> FSM in `src/title_scene.c` (checkpoint 1).  See `findings/title-scene.md`.

## 29. The frame pacer is a fixed-16 ms-timestep accumulator with a dead vestigial FPS counter

The outer loop of every scene runner (mapped here in `FUN_0056aea0`) is paced by
a 3-state machine (`local_28` = 0/1/2) that is the textbook
**accumulate-then-render fixed-timestep loop**, not a simple sleep-to-vsync.
`sub==2` (update) burns the accumulated wall-clock budget (`local_30`, ms) in
**16 ms slices** — one slice per iteration — running the input + phase FSM each
time; when the budget is down to its last slice it flips to `sub==1` (render),
which draws+flips, then **refills** the budget from the real elapsed
`GetTickCount` delta (clamped to **100 ms** so a hitch can't stack an unbounded
catch-up burst) and pumps the OS queue (`FUN_005b1030`) on the way back to
update.  The pump is called only on the `sub==0`/`sub==1` (render→update)
transitions, never on a pure update slice.  Consequence: on a machine fast
enough that `GetTickCount` doesn't advance between iterations (turbo / very fast
host), the budget never refills past one slice, so after the first update the
loop **renders every frame** with the phase FSM frozen — exactly the "splash
doesn't animate under `--turbo`" symptom noted earlier.

Hidden inside the pacer's post-transition block is a **dead** counter: on every
`sub==1` frame the engine increments `[esp+0x5c]` while <1000 ms have elapsed
since a 1-second-window anchor `local_20` (and resets both otherwise) — a
consecutive-sub-second-frame tally, i.e. an FPS / uptime counter.  A
full-function disassembly scan finds `[esp+0x5c]` **written only, never read**;
Ghidra dead-store-eliminates it; and `local_20`'s sole read merely gates that
dead update, so the *entire* `sub==1` post-arm is observably inert (it changes
no sub-transition, pump call, or render/update decision).  The port drops both
locals — behaviourally exact — keeping only the load-bearing `sub==2` arm
(`local_2c = now`, the anchor the budget-exhaust test measures against).

> 📍 `FUN_0056aea0` pacing FSM @ `0x56b002..0x56b0c8` (r2, raw stack offsets);
> ported as `title_pace_*` in `src/title_scene.c` (checkpoint 2).  See
> `findings/title-scene.md` "Frame-pacing sub-state machine".

## 30. Input is polled as a consume-on-read 100 ms recency window

The engine doesn't read a debounced key state — it scans a **64-entry ring
of timestamped event records** (`FUN_0043c110`, the manager's `+0x108`
ring) and asks "is there a *pressed* record for button N whose timestamp is
within 100 ms of `now`?".  Three quirks fall out of the 84-byte routine:

- **Consume-on-read.** A hit doesn't just return 1 — it **zeroes the matched
  record's id** (`record[0] = 0`).  So a single physical press is "used up"
  by the first poller that matches it; a second poll for the same button in
  the same frame misses.  This is how the menu code can poll several buttons
  in sequence without one press registering twice.

- **100 ms staleness gate, unsigned.** The age test is
  `(uint32_t)(now - record.ts) <= 100`.  Because it's unsigned, a record
  whose timestamp is *ahead* of `now` (a `GetTickCount` rollover, or a stale
  slot left over from 49.7 days ago) underflows to a huge delta and is
  rejected — the rollover is handled for free, exactly like the frame
  pacer's anchors (quirk #29).

- **Newest-slot-wins scan.** The scan starts at the **top** slot (index 63,
  address `+0x108`) and walks **down**, so when two slots hold a matching
  event the higher-indexed one is consumed first.  The ring is evidently
  filled such that the newest event sits at the highest index.

The *producer* — whatever fills the ring from `IDirectInputDevice7::
GetDeviceState` — is still a black box (milestone 1); this is only the read
side.  `mem_watch.py --region <+0x108 addr>:64:input_ring` is the tool meant
to catch the writer live.

> 📍 `FUN_0043c110` @ `0x43c110` (84 B); ported as `input_poll_consume` in
> `src/input.c` (checkpoint 3).  See `findings/input.md`.

## 31. Pool-acquire writes the slot index as a 16-bit store into a 32-bit field

`FUN_00412c10` (object-pool checkout) stamps a freshly-handed-out slot with
its index via `*(uint16_t *)(slot + 4) = count` — a **16-bit** write into
what is otherwise treated as a dword field, leaving the slot's `+6` half
untouched.  Easy to miss in a port (a naive `slot->index = count` as a
32-bit store would also clobber `+6`); the high half evidently carries
something the pool doesn't reset on reuse.  Modelled as an explicit
untouched `_hi6` and pinned by a test.

> 📍 `FUN_00412c10` @ `0x412c10` (46 B); ported as `obj_pool_acquire` in
> `src/obj_container.c` (checkpoint 3).

## 32. The cursor-nav engine packs four list behaviours behind one jump table whose fields change meaning per type

`FUN_0043ca40` dispatches the menu direction code through an indirect jump
table at `0x43ce1c` that **Ghidra refuses to recover** (it has duplicate
targets — five of the eleven entries point at the same "return 0" stub).
`radare2 -c 'pxw 44 @ 0x43ce1c'` reads it cleanly: dir 0..10 →
`{cb0b, cbd2, cc7c, cce2, cdfe×5, cae9, cafa}`, i.e. 7 distinct handlers
(prev / next / page-up / page-down / no-op / cancel / confirm).

The genuinely confusing part is that the list-header fields **mean
different things depending on `hdr->type`** (`+0x00`):

- **type 0 (linear wrap):** `+0x18` (`sel2`) is a *wrap floor* — prev from
  the page top jumps to `sel2 + stride − 1`, next from the bottom wraps
  back to `sel2`.
- **type 2 (grid):** `+0x18` is the *visible page-top*, recomputed in the
  shared tail as `floor(cursor/stride)*stride`; prev/next stay inside the
  current row and only page-up/down cross rows.
- **type 3 (trailing page):** `+0x18` *trails* the cursor — the tail forces
  `sel2 = cursor − stride + 1` whenever the cursor passes the old window
  bottom, so the selection sits at the bottom of the viewport as you
  descend.

So the same four dwords (`stride/count/cursor/sel2`) drive three quite
different scroll models. Ported branch-for-branch as `menu_list_nav`.

> 📍 `FUN_0043ca40` @ `0x43ca40` (970 B); ported in `src/menu_list.c`
> (checkpoint 4b).  See `findings/menu-list.md`.

## 33. Menu auto-repeat is a two-rate timer stored in the list header, in the GetTickCount domain

The nav engine's "axis held" codes (dir 4/6) don't move the cursor on every
call.  The first call **arms** a deadline `header[+0x1c or +0x20] =
GetTickCount() + 300`; subsequent calls do nothing until `now` reaches the
deadline, at which point the engine **re-fires** as the equivalent press
(dir 4→1 "next", dir 6→0 "prev") and **re-arms at +100** — so the repeat
rate steps from a 300 ms initial delay to a 100 ms steady cadence, the
classic key-repeat feel.  Releasing the axis (dir 5/7) zeroes the deadline.
Two independent deadlines (`+0x1c`, `+0x20`) let the two axes repeat
independently.  All comparisons are unsigned `GetTickCount` deltas, so the
49.7-day rollover is a non-issue (cf. quirks #29, #30).

> 📍 `FUN_0043ca40` @ `0x43ca40`; the timer arms live at handler entry
> (dir 4/6 cases).  In the port `GetTickCount()` is injected as `now`.

## 34. The menu input latch is gated on a "1000 == fully faded in" sub-object, and confirm boxes need two presses

`FUN_0043ce50` (the action latch) refuses to act unless its input
sub-object reports `sub[+0x54] == 1000` **and** `sub[+0x04] != 0`.  The
magic `1000` is the same `0..1000` ramp the title fades run on (title-scene
phases) — input is dead until the transition-in animation has fully
completed, which is why button mashing during a menu fade does nothing.

When the controller is in mode 2 (a confirm / scrolling-message box rather
than a cursor list), the latch implements the familiar **two-press**
behaviour directly: the first confirm/cancel **reveals all** remaining text
(fast-forwards `pos` to the cap reached via the `src → [+0xc] → [+8]` u16
chain, returns 6), and only the *second* press — once `pos >= cap` —
**dismisses** it (latches `action = 8`, returns 8).  A latched `action == 8`
blocks further input until reset, so a held button can't skip past the box.

> 📍 `FUN_0043ce50` @ `0x43ce50` (220 B); ported as `menu_list_latch` in
> `src/menu_list.c` (checkpoint 4c).  See `findings/menu-list.md`.

## 35. The menu-controller constructor calls its own destructor first — slots are recycled, not freshly zeroed

`FUN_0040f5c0` (the menu-controller geometry constructor) opens by calling
`FUN_0040e0c0` — its **matching destructor** — *before* writing anything.
This is not redundant: the controller is checked out of a fixed-capacity
object pool (`FUN_00412c10`, quirk #31), which stamps only the slot's
owner/index/`+8` and leaves the rest holding **whatever the previous
occupant left there**.  So the ctor cannot assume zeroed memory; it runs
the full teardown to free any stale header / row-array / cell sub-objects /
confirm graph from the prior life of that slot, *then* rebuilds.  On a
genuinely first-use slot every pointer happens to be NULL and the teardown
no-ops — but the engine never relies on that.  A re-entry to the title
scene's spawn block therefore silently recycles the same controller in
place.

Two layout subtleties the alloc/free pair pins down:

- The controller carries **two parallel arrays** sized off *different*
  header dimensions.  The **row** array (`+0x17c`, one `0x10`-byte slot per
  menu line) is sized by `alloc_a` (hdr `+0x04`); the **per-column entry**
  array (`+0x178`, `0x24` bytes each) *and* every row's **cell** array
  (`0x18` bytes each) are both sized by `alloc_b` (hdr `+0x08`).  For the
  title menu that's `alloc_a=6, alloc_b=1` → up to 6 rows × 1 cell, with a
  single column-metadata entry.  Each entry is stamped `pos = index*0x20`,
  `extent = 0x20` (a vertical layout stride).
- The destructor frees the header **last**, because its row/cell free loops
  read their bounds (`alloc_a`/`alloc_b`) out of the still-live header.

> 📍 `FUN_0040f5c0` @ `0x40f5c0` (563 B) / `FUN_0040e0c0` @ `0x40e0c0`
> (555 B); ported as `menu_ctrl_build` / `menu_ctrl_clear` in
> `src/menu_list.c` (checkpoint 5).  See `findings/menu-list.md`.

## 36. The grid-cell finalizer's lazy allocation is dead code — it only ever re-zeroes

`FUN_00411f40` walks a menu row's cell array and, per cell, "refreshes" up
to three sub-objects (`obj0` text/glyph, the `0x54` object, the `0x20`
object).  For the `0x54` and `0x20` objects the decompile reads as a classic
lazy get-or-create:

```c
if (cell.obj54 != 0 && i < alloc_b && row < count) {       // outer guard
    if (cell.obj54 == 0) cell.obj54 = operator_new(0x54);  // ← never taken
    /* zero a handful of fields */
}
```

The inner `== 0` allocation sits **inside** the outer `!= 0` guard and reads
the *same* slot with no write in between — verified against the disasm
(`0x411fbf` for the `0x54` object, `0x412046` for the `0x20`).  So the
`operator_new` branches are statically unreachable: the function never
allocates, it only re-zeroes sub-objects that some *other* path already
built (and, for the `0x20` object, recomputes `+0x1c = max(+0x14,
min(+0x18, 0))` — which, reading the zeros it just wrote, settles at 0).

Consequence for the port: `menu_row_finalize` omits the dead alloc (matching
how the dead null-check on `cl` was handled in `menu_list_latch`).  And the
earlier note in `findings/menu-list.md` that this function "lazily
`operator_new`s" the sub-objects was **wrong** — corrected there.  On the
fresh title menu every cell pointer is NULL, so the whole finalizer is a
no-op; the sub-objects are populated only when real menu items with
text/icons are configured (a still-unmapped path, distinct from the cheap
inline row appends of the spawn block).

> 📍 `FUN_00411f40` @ `0x411f40` (444 B); ported as `menu_row_finalize` in
> `src/menu_list.c` (checkpoint 6).  See `findings/menu-list.md`.

## 37. The menu is a tree of uniform 0x1b0 nodes — each node *is* a menu_ctrl plus display config, and Ghidra mis-typed the node builder's `this`

`FUN_0040f3e0` (the menu-item / page builder, ported as `menu_node_build`)
reveals that the engine's menus are a **tree of uniform 0x1b0-byte nodes**.
A single node layout is reused at every level and overlays *two views* on the
same buffer:

- a **container header** (`+0x00..+0x84`): an owner back-pointer (`+0x00`),
  scalars, and at `+0x48`/`+0x4c` a heap array of child-node pointers and its
  u16 count;
- an **embedded `menu_ctrl`** at `+0x00` (so `+0x164..+0x17c` are exactly
  `menu_ctrl.field_164/list2/list/entries/rows`), followed by `0x30 B` of
  **display config** at `+0x180..+0x1ac` (text/shadow colours `0x3e537d` /
  `0xa8b9cc` / `0xf08080` and two label-string VAs `&DAT_00677b98` /
  `&DAT_008090a9`).

So one object is simultaneously a tree container *and* a selectable
controller — which is why the builder frees a stale child with
`menu_ctrl_clear` (`0x40e0c0`) before `operator delete`.  The owning list
(`param_1`) is a `sel_list` (the `obj_container.h` single-select list) whose
entries are these nodes; `node+0x08` is the `sel_entry` "selected" flag that
`sel_list_mark_last` (`0x414080`) toggles right after the build.

**Ghidra trap.** Ghidra mis-typed `FUN_0040f3e0`'s `__thiscall`: it rendered
the ECX `this` as the call's *first stack arg* and dropped the real `this`.
The decompiled call `FUN_0040f3e0(piVar11,0,0,100,100,1,0)` therefore reads as
"operates on `piVar11`", which led the earlier `findings/menu-list.md` /
HANDOFF notes to call it a "page-container" function.  The disassembly
corrects this:

- prologue `0x40f3ec  mov ebx, ecx` — the function works on ECX;
- call site `0x56b606  mov ecx, [edi + ecx]` (= `owner->entries[count]`, with
  `edi = count*4`) sets ECX to a **node**, while `0x56b609  push esi` makes
  `owner` (= `piVar11`) the first *stack* param.

So `this` is the node being configured and `piVar11` is its owner — off by
one from the decompile.  `ret 0x1c` (7 dwords) confirms the seven stack
params `(owner, f_c, f_10, f_14, f_18, n_children:u16, config)`.

> 📍 `FUN_0040f3e0` @ `0x40f3e0` (434 B); ported as `menu_node_build` in
> `src/menu_list.c` (checkpoint 7).  Always confirm a `__thiscall`'s ECX in
> the disasm before trusting the decompile's argument list.

## 38. The menu node has *four* overlaid identities — and the obj_pool / sel_entry aliases coincide only on the 32-bit target

Assembling the title-menu spawn block (`0x56b5cd..0x56b807`, ported as
`title_menu_spawn`) shows the 0x1b0 menu node from quirk #37 wears **four**
hats on one buffer, each a different engine primitive reinterpreting the same
address:

| view | fields used | who uses it |
|------|-------------|-------------|
| **container header** | owner `+0x00`, child array `+0x48`, child count `+0x4c` | `menu_node_build` (`0x40f3e0`) |
| **embedded `menu_ctrl`** | `+0x00..+0x17c` + display config `+0x180..+0x1ac` | `menu_ctrl_build` / nav / latch |
| **`sel_entry`** | selected flag `+0x08` | `sel_list_mark_last` (`0x414080`) |
| **`obj_pool`** | slots `+0x48`, capacity `+0x4c`, count `+0x4e` | `obj_pool_acquire` (`0x412c10`) |

The spawn is one elegant chain exploiting this: `menu_node_build` gives the
node **one child** and sets its child array (`+0x48`/`+0x4c`/`+0x4e`); then
`obj_pool_acquire(node)` — *the same node, reinterpreted as a pool* — hands
out `children[0]` as the menu controller and stamps that child's `+0x00` with
the node pointer.  Since `+0x00` is the controller's `menu_ctrl.sub`, this
**wires the controller's input-ready gate to the node**: `menu_list_latch`
later reads `sub->ready` (`node+0x54`) and `sub->enabled` (`node+0x04`),
gating menu input on the node's own `+0x54` ramp (the same 0..1000 transition
the fades use — quirk #34).  The controller built on `children[0]` thus draws
its "am I accepting input yet?" state straight from its parent node.

**Porting trap (32- vs 64-bit).** These overlays are byte-exact *only on the
32-bit target*.  Two of them depend on field offsets that the 0x1b0 node and
the small primitive structs share only when pointers are 4 bytes:

- `obj_pool` puts slots/capacity/count at `+0x48`/`+0x4c`/`+0x4e`; the node's
  `children`/`child_count`/`field_4e` line up there on win32 but **not** on
  the 64-bit host (the node's leading `void *owner` and the pool's `0x48`-byte
  opaque head widen differently), so a `(obj_pool *)node` reinterpret reads the
  pool header at the wrong offsets and `obj_pool_acquire` returns NULL.
- likewise `sel_entry.selected` at `+0x08` is `menu_node.selected` at `+0x08`
  on win32, but the node's 8-byte `owner` pushes its modelled `selected` field
  to `+0x0c` on the host — so `sel_list_mark_last` (writing the `sel_entry`
  view at `+0x08`) and a read through `menu_node.selected` disagree on the host.

The drop-in is win32, so the retail reinterpret-casts are correct there.  The
host **port** can't use them: `title_menu_spawn` therefore applies
`obj_pool_acquire`'s semantics to the node's own `menu_node` fields (identical
to the cast on win32), and the test checks the selection flag through the
`sel_entry` view that `sel_list_mark_last` actually writes.  This is the same
"layout-exact only on the 32-bit target" discipline as the per-child
`menu_ctrl_clear` cast in `menu_node_build` (quirk #37).

> 📍 spawn block of `FUN_0056aea0` @ `0x56b5cd`; ported as `title_menu_spawn`
> / `title_menu_teardown` in `src/title_scene.c` (checkpoint 8).  When a
> retail function reinterpret-casts one object as another primitive, the cast
> is only portable to the host if both structs are pointer-free up to the
> aliased fields — otherwise replicate the semantics on the real struct.

## 39. The title menu's "confirm" is the *cancel* latch code — action means the nav return value, not the button

The title menu's per-frame input dispatch (`FUN_0056aea0` default branch,
`0x56b807..0x56ba39`, ported as `title_menu_input_step`) polls five buttons,
feeds each into the action latch `menu_list_latch(ctrl, dir, now)`, and then
`switch`es on the latch's **return code** (`esi` / retail `iVar14`).  It is
easy to misread the switch as keying on the button — it does not, and the two
do not line up:

| button | latch `dir` | nav meaning | nav **returns** | switch case → effect |
|--------|-------------|-------------|-----------------|----------------------|
| 1 (up)     | 0 | prev      | 1 (moved)  | 1 → move SFX 9 |
| 3 (left)   | 1 | next      | 1 (moved)  | 1 → move SFX 9 |
| 2 (down)   | 2 | page-up   | 0/2        | 2 → move SFX 9 (or 0 → nothing) |
| 4 (right)  | 3 | page-down | 0/2        | 2 → move SFX 9 (or 0 → nothing) |
| **0x24**   | **9** | **cancel** | **3**   | **3 → commit** (joystick + leave menu) |

So the physical **commit/start button is `0x24`**, and it reaches the
"commit" arm *because the cancel handler returns 3*.  An earlier findings note
called `0x24` "back/cancel" — that was reading the `dir` passed in, not the
outcome.  Conversely the switch's `case 4` (which plays a distinct "cancel"
SFX 7) is **dead in the title flow**: the only latch dir that returns 4 is
`dir 10` (confirm), which the title dispatch never sends.

Two more easy-to-miss details in the same block:

- `case 3` then gates on the **selected row**'s `flag8` (enabled), at
  `rows[cursor]+8` — *not* on the action id.  A disabled row plays a "denied"
  SFX (6) and changes nothing; an enabled row plays "confirm" (5) and commits.
  (A summary that said "if action == 0x1d push SFX 6" was conflating this
  enable-check with the later `act != 0x1d` save-data guard.)
- on the single-page title menu (`stride 6 ≥ count 5`) the page-up/down dirs
  (`2`/`3`) are **no-ops** — nav's page handlers require `stride < count` — so
  "down"/"right" do nothing; only "up"/"left" (prev/next) actually move the
  cursor, wrapping through the five rows.

> 📍 `title_menu_input_step` in `src/title_scene.c` (checkpoint 9).  When a
> port `switch`es on a callee's return value, label the cases by what the
> callee *returns*, not by the input that produced them — the engine's
> cancel-returns-3 / confirm-returns-4 convention inverts the intuitive
> button→meaning reading here.

## 40. The render half's fade→alpha ramp is a runtime-filled 20-entry table that returns 0 at *both* ends — and full saturation maps to 0, not the top entry

`FUN_0056aea0`'s render branch (`0x56bb04..0x56bf1a`, ported as
`title_render_step`) blends every fading sprite through `0x448c80`
(`title_fade_ramp`), called everywhere as `0x448c80(fade, 1000)`:

```
idx = (fade * 20) / 1000          ; = fade / 50, signed truncating
if (idx < 0 || idx >= 20) return 0
return ramp[idx]                  ; ramp = the 20-dword table at 0x8a9308
```

Three things bite:

- **Full fade returns 0.** `fade == 1000` gives `idx == 20`, which trips the
  `>= 0x14` cap and returns **0**, not `ramp[19]`.  So a *fully* saturated fade
  blends at alpha 0, the same as `fade == 0`.  The ramp only produces a
  non-zero blend in the open interval — `fade` in `[50, 999]` (`idx` 1..19).
  The intro phases exploit this: they ramp `fade` to 1000 then *hold* it there,
  and the logo handlers (`0x56bb5c`/`0x56bbd4`) read the ramp result to choose
  between an alpha blit (`0x494e10`, ramp ≠ 0) and a plain surface clear
  (`0x5b9b70`, ramp == 0) — i.e. at the saturated hold the logo is composited
  by a *different* path than during the ramp.

- **The table is empty in the static image.** `0x8a9308` (20 dwords) reads
  **all zero** in `sotes.unpacked.exe`; DDraw/asset init fills it at run time.
  A faithful host port that has no live palette therefore sees every ramp
  lookup return 0 → the logo handlers always take the clear branch and sparkles
  draw at alpha 0.  That is the correct *pre-init* behaviour, not a bug;
  `title_fade_ramp` takes the table as a parameter (NULL ⇒ all-zero) so a test
  can supply a populated ramp to exercise the blit path.

- **The two intro logos are not `0x418470` assets.** Press-button / sparkle /
  menu sprites are fetched by id through `0x418470(id)` (asset ids 2..6), but
  the studio and title logos are read as **fields at +4 and +8** of the asset
  container object (`*(*(*0x8a7658))`), distinguishing them only by that
  offset.  The port records the logo draw with `asset = 4` (studio) or `8`
  (title) to keep the two handlers' single shared blit (`0x494e10` at
  `0x56bc37`) distinguishable.

Also worth flagging structurally: Ghidra rendered the jump-table dispatch at
`0x56bb55` (`jmp [phase*4 + 0x56bfa4]`) as a **call that returns**, making the
seven per-phase handlers look like separate functions.  They are inline labels
*inside* `FUN_0056aea0`; every one `jmp`s to the shared frame-end at `0x56bec4`
(compose `0x56c180` → "Title Menu - Flipping" log → Flip `0x5b8fc0`), so the
render half always presents exactly one frame regardless of which handler ran.

> 📍 `title_render_step` / `title_fade_ramp` in `src/title_scene.c`
> (checkpoint 10).  When a small "scale" helper indexes a table with a
> hard `>= N` cap, check the endpoint: here the natural "max input" lands
> exactly on the excluded index and silently returns 0.  And a data table
> that reads all-zero statically is a signal it is populated at run time —
> model it as an input, not a constant.

## 41. The input manager's "axis-held" flags are slots [0] and [1] of an 11-dword array, with a parallel array beside it

The title-menu input dispatch reads two "axis held?" flags at input-mgr
`+0x114` (vertical) and `+0x118` (horizontal) to synthesise auto-repeat / release
nav events (quirk #33 / `title_menu_input_step`).  They looked like two
standalone fields — but the **skip-splash field flush** (`0x56b25e..0x56b29a`,
the "press a button to skip the intro" early-out) reveals their real shape: it
zeroes `+0x114..+0x140` and `+0x140..+0x16c` as **two parallel 11-dword arrays**
(`mov [eax+0x2c],ebx; mov [eax],ebx; add eax,4` ×11), plus the `+0x16c` half-word
and the `+0x10c`/`+0x110` dwords.  So `+0x114` is `array_A[0]`, `+0x118` is
`array_A[1]` — the first two of eleven entries, and a second array B sits at
`+0x140`.  B's semantics aren't recovered yet (the flush zeroes it alongside A);
the title path only ever reads A[0]/A[1].

**The "per-direction(?)" guess is CONFIRMED, and the array is PER-DIRECTION, not
[0]=vertical/[1]=horizontal (2026-06-10, ckpt 113).**  The producer
`FUN_0046a880` (the per-frame input update) fills array A each frame from the
DInput keyboard buffer via the leaf query `FUN_005ba520` (=
`keyboard_state[scancode] & 0x80`), one slot per key
(`FUN_0046a880:1497-1512`):

```
    axis_held[0] (+0x114) = UP    (DIK 0xc8)    axis_held[2] (+0x11c) = LEFT  (0xcb)
    axis_held[1] (+0x118) = DOWN  (0xd0)        axis_held[3] (+0x120) = RIGHT (0xcd)
```

(`[4..]` are configurable action buttons, e.g. `+0x124`/`+0x128` from the
`DAT_008a6e80` keybind config.)  So the title menu's A[0]/A[1] are UP/DOWN — the
two **vertical** directions of a vertical list, both auto-repeat (`0x56aea0:482`
UP→action 6, `:495` DOWN→action 4), NOT a vertical-vs-horizontal pair.  Each slot
is a held BOOLEAN (literal `1`), rebuilt clear-then-set each frame.  The producer
is no longer a "black box".  The freeroam character mover reads the same array
for held walking (quirk #101); the harness drives it by hooking `FUN_005ba520`
(retail) / writing `axis_held[]` (port) — see `--held-trace` (`held_trace.h`,
`tools/frida_capture.py`).

The flush also walks the 64-entry ring-pointer table at `+0xc..+0x108` and zeros
each slot's *id* dword (`*ring[i] = 0`) — a wholesale consume of every pending
event — then forces the scene to the menu phase.  This subsumes the redundant
single-slot zero the scan path did on the matched slot at `0x56b18f`.

The skip-splash gate (`0x56b107..0x56b117`) is itself a quirk: it is active for
phases 1..7 always, but at phase 0 only when the scene's `param_1` ("start at
menu / skip intro", set on re-entry from a submenu) is non-zero — so a *first*
boot (`param_1 == 0`) cannot skip the very first frame of the studio fade, only
phases 1+.  Below phase 3 the skip also fires the same BGM `SetNextSegment` cue
the phase-2→3 transition would have (so skipping early still advances the music).

> 📍 `input_mgr` + `input_any_fresh_press` / `input_mgr_reset` in
> `src/input.{h,c}`; skip-splash wiring in `title_scene_step`
> (checkpoint 12).  When two adjacent scalar fields turn out to be cleared
> by a counted loop, they're probably `array[0]`/`array[1]` — let the *reset*
> code, not the *read* code, tell you a struct's true array shape.

## 42. The title-menu nav button ids don't mean what their latch-dir names say — id 3 (not id 2) moves the cursor *down*

Confirmed **live** by injecting single ring events into retail and watching the
cursor (the TAS harness, checkpoint 13).  `title_menu_input_step` polls five
button ids and feeds each through `menu_list_latch(dir)` → `menu_list_nav(dir)`.
The nav engine's dir dispatch is: **0 = prev (cursor up), 1 = next (cursor
down), 2 = page-up, 3 = page-down**, 9 = cancel/commit, 10 = confirm.  The
title's id→latch-dir wiring is:

| ring id | latch dir | nav effect | so the button is… |
|---------|-----------|-----------|-------------------|
| `1`     | 0         | prev      | **UP**            |
| `3`     | 1         | next      | **DOWN**          |
| `2`     | 2         | page-up   | (no-op: single column, `stride ≥ count`) |
| `4`     | 3         | page-down | (no-op: single column) |
| `0x24`  | 9         | commit (returns 3 → enabled-confirm in the title flow, see #39) | **CONFIRM** |
| `0x22`  | —         | abort poll → scene state 6 | **QUIT/ABORT** |

So the actionable truth for scripting input: **up = id 1, down = id 3,
confirm = id 0x24.**  ids 2 and 4 are page nav and do nothing in the 5-item
single-column title menu (the page handlers early-out unless `stride < count`).
This corrects the provisional `docs/findings/input.md` labels (which read
`0x02 = down`, `0x03 = left` off the latch-dir numbers — but id 2 is page-up
and id 3 is the real down).  Pressing id 2 ("down" per the old label) latches
dir 2 (page-up) and visibly does nothing; the regression was diagnosed by
hooking `menu_list_latch` (`0x43ce50`) live and seeing `ready=1000 enabled=1`
yet no cursor move.

> 📍 The injected ring record is the abstract action id the poll compares
> against (`rec.id == button_id`), so injection sidesteps the DInput key→id
> map entirely — the table above is what to put in a trace, regardless of
> which physical key produces each id at runtime.

## 43. Each scene has its *own* input-manager instance — a once-cached `this` injects into the wrong ring

The poll consumer `FUN_0043c110` is `__thiscall`, so `ecx = this` is the input
manager.  Discovered live (checkpoint 13): the title scene and the new-game
**difficulty config menu** are different scenes with **different manager
instances** — caching `this` from the title's first poll and injecting there
makes the difficulty menu's presses vanish (the record sits unconsumed in the
title manager's ring while the sub-scene polls its own, empty ring).  The fix
is to inject into the *current* poll's `ecx` every time, not a cached pointer.

The two menus also poll **different id sets**: the title polls
`0x22, 2, 4, 1, 3, 0x24`; the difficulty menu polls `0x22, 1, 3, 0x24, 0x27`
(no page ids; adds `0x27`, presumably the left/right value-change for the
"Game Difficulty" row).  Down is `id 3` in both.

> 📍 TAS injection in `tools/frida/opensummoners-agent.js`
> (`installInputInjection`); when replaying input across a scene transition,
> resolve the manager per-poll, never once.

## 44. The software blend LUT is indexed with a hardcoded src-level stride of 32 — even for the 6-bit green channel

The software alpha blitter `FUN_005bd680` has three blend modes selected by
its descriptor's `+0x00` field; mode 1 is a true src×dst blend that indexes a
per-channel byte LUT by `(src_level << 5) + dst_level` (`shl ebp, 5` at
0x5bd8f8 / 0x5bd934 / 0x5bd95c).  The `<< 5` (×32) src stride is **hardcoded
for all three channels**, but in RGB565 the green channel is 6-bit
(`0x07E0 >> 5` ⇒ levels 0..63).  So for green, `dst_level` (0..63) exceeds the
32-entry "row" and bleeds into the next src row's region of the table.

Either retail's green blend LUT is laid out to absorb this (rows sized to the
real dst range, with `src_level*32` only nominal), or the green channel in
*this* descriptor is actually fed a ≤5-bit mask — TBD when the descriptor's
constructor is ported.  The literal port mirrors the `<< 5`; the LUT contents
and the descriptor build are a separate (future) chip.

Modes 0 and 2 are 1-D (`lut[src_level]` and `lut[gray]` respectively, where
`gray = (ch0+ch1+ch2)/3` via the `0xaaaaaaab` reciprocal-multiply), so the
stride quirk is mode-1-only.  All three modes skip any source pixel equal to
the colorkey arg (`cmp colorkey, src; je`).

> 📍 `zdd_alpha_blit_pixels` in `src/zdd.c`; descriptor layout in
> `zdd_blend_desc` (`src/zdd.h`).

## 45. The blit orchestrator's GDI/hardware-Blt "complex path" is dead code — `DAT_008a6ec0` is only ever written to zero

`FUN_005bd550` (the blit orchestrator every title-screen sprite draw funnels
through — the per-frame compositor `FUN_0056c180` plus the sprite wrappers
`FUN_0056c470/_4e0/_580` all call it) has two paths, branching on its last
argument (`param_10`):

- **simple** (`param_10 == 0`): lock the dest → software alpha blit
  (`FUN_005bd680`) → unlock the dest.
- **complex** (`param_10 != 0`): GetDC both surfaces, GDI-`BitBlt` the dest
  region into the scratch surface `param_10`, ReleaseDC, alpha-blit the source
  onto the scratch, then hardware-`Blt` (`FUN_005b9ae0`) the scratch back onto
  the dest — a read-modify-write so a mode-1 (src×dst) blend sees fresh dest
  pixels through GDI rather than a DDraw Lock.

**Every** caller passes the global `DAT_008a6ec0` as `param_10`.  An exhaustive
write-search of the image (`mov [0x8a6ec0], *` across all encodings: `a3`,
`c705`, `890d/15/1d/35/3d/25/2d`) finds **exactly three writes, all storing
zero**:

- `0x5623d6` `mov [0x8a6ec0], esi` inside the engine-init zero-block at
  `0x5623a0` (esi = 0 there; it's the same value stored to a dozen pointer
  globals including `0x8a93cc`),
- `0x582eb4` `mov dword [0x8a6ec0], 0` (explicit),
- (the third hit at `0x5626e3` is a `c705` whose operand also resolves in the
  same init zeroing region).

There is **no** write that stores a surface/`paint_ctx` pointer.  So
`DAT_008a6ec0` is always NULL and the complex path **never executes** in this
binary — `FUN_005b9ae0` (the hardware Blt with explicit rects) is reachable
*only* from that dead path and is therefore dead too.  `0x8a6ec0` reads as a
debug/feature toggle ("composite blends through a GDI scratch surface") that
ships permanently off.

Consequence for the port: `zdd_blit_orchestrate`'s simple path is the only one
that needs live verification; it reuses entirely-ported primitives
(`zdd_object_lock`/`zdd_alpha_blit`/`zdd_object_unlock`).  The complex path is
still ported for fidelity (`zdd_object_blt_rects` = `FUN_005b9ae0`, plus the
`zdd_dc_blit` GDI seam) but is exercised only by a host test, never at runtime.

> 📍 `zdd_blit_orchestrate` / `zdd_object_blt_rects` in `src/zdd.c`;
> `zdd_dc_blit` in `src/zdd_win32.c`.

## 46. The sprite-sheet decoder's brightness pass is per-channel ×scale÷1000 with a *reversed* byte→field mapping, gated on a slot flag

`FUN_004184a0` (the sprite-sheet decoder, ported as `ar_sprite_decode`) runs an
in-place colour transform over the freshly-decoded 24bpp sheet **before**
slicing it into frames — but only when **two** conditions hold:

1. `slot->f_08` (`in_ECX[2]`, byte +0x08) is non-zero — a per-slot "apply
   brightness" gate stamped by the registrar, **not** a global.
2. the sheet is genuinely 24bpp (`bs_get_bit_count == 0x18`).

For every pixel whose low 24 bits ≠ the magenta key `0xff00ff` (which is left
untouched — it's the transparent colour), each channel is, in order:

```
if (slot->f_18) ch = ((uint8_t*)slot->f_18)[ch];   // optional gamma/remap LUT
ch = (uint8_t)( (int)ch * scale / 1000 );           // signed idiv, trunc → 0
```

The surprise is the **byte→field mapping is reversed** relative to the field
order:

| DIB byte | channel | scale field |
|----------|---------|-------------|
| `p[0]`   | B       | `slot->f_14` (+0x14) |
| `p[1]`   | G       | `slot->f_10` (+0x10) |
| `p[2]`   | R       | `slot->f_0c` (+0x0c) |

i.e. byte 0 uses the *highest* of the three field offsets, byte 2 the lowest.
So `f_0c/f_10/f_14` are **not** a naïve "channel0/1/2" triple — read them as
(R-scale, G-scale, B-scale).  Scales are out of 1000 (1000 = ×1.0); the divide
is the same `0x10624dd3 / sar 6` signed-÷1000 magic the compositor uses for
its alpha math.

Retail reads each pixel as `*(uint*)p & 0xffffff` for the key test, which reads
one byte past the buffer on the final pixel (the LocalAlloc'd `biSizeImage`
buffer has heap slack so retail tolerates it).  The port reads the three bytes
individually instead — identical result, no out-of-bounds read under ASan.

> 📍 `ar_sheet_decode_pixels` in `src/asset_register.c`; the field roles are
> pinned in `ar_sprite_slot` (`asset_register.h`).

## 47. The slicer normalises every colour-key to magenta unless it's the `0x1ffffff` "no-key" sentinel

`FUN_004188b0` (`ar_sprite_slice`) takes the bank's colour-key (`slot->colorkey`,
`in_ECX[10]`) but **does not pass it through verbatim** to the per-frame surface
builder.  There are two arms of the format-setup switch:

- `colorkey == 0x1ffffff` — the "no colour-key" sentinel.  The builder is
  handed `0x1ffffff` unchanged and the format-setup calls use key `0`.
- any other value — after the format-setup switch the code does
  `param_5 = 0xff00ff`, so the builder **always** receives the magenta key
  regardless of what `slot->colorkey` actually held.

So a sprite bank's stored colour-key only ever selects *whether* keying is on
(`!= 0x1ffffff`), not *which* colour — the keyed colour is hardwired to magenta
`0xff00ff` (the same key the decoder's brightness pass skips, quirk #46).

> 📍 `ar_sprite_slice` in `src/asset_register.c`.

## 48. The per-cell trim scanner bounds the bottom edge differently for 8bpp vs 24bpp

`FUN_005b6f80` (`bs_trim_opaque_rect`) scans a sprite cell for the tight
bounding box of opaque (non-colour-key) pixels.  It has two depth-specific scan
loops, and they are **not symmetric** in how they decide which rows extend the
box's bottom edge:

- **24bpp** gates its per-row right-edge scan *and* its `y_top`/`y_bottom`
  update on the **global** `x_left < W` test (`cmp var_14h, edi; jge`).  `x_left`
  is a running minimum that, once any row has lowered it below `W`, **stays**
  below `W` for the rest of the scan.  So every row processed *after* the first
  opaque row — including fully-transparent ones — passes the gate and extends
  `y_bottom`.  Net effect: 24bpp `y_bottom` is always `H-1` whenever the cell
  has any opaque pixel at all (the top edge `y_top` is still tight — it's a
  `min`, set on the first qualifying row).
- **8bpp** uses a **per-row** opaque flag (`ebx`, `xor`'d to 0 at the top of
  each row, set to 1 only when that row has an opaque pixel) as the gate.  So
  its `y_bottom` is the last row that *actually* contains an opaque pixel —
  tight.

`x_left`/`x_right`/`y_top` are tight in both paths; only the bottom edge
differs.  The downstream surface builder (`0x5b9630`) derives the cell surface
height from `y_bottom - y_top + 1`, so a 24bpp cell's surface spans down to the
cell's physical bottom regardless of where its art ends, while an 8bpp cell's is
cropped to its art.  Whether this is deliberate (8bpp art is index-packed and
trimming saves more) or an oversight, the port reproduces it byte-for-byte.

> 📍 `bs_trim_opaque_rect` in `src/bitmap_session.c`; host-tested by the
> `trim_24bpp_loose_ybottom_quirk` vs `trim_8bpp_tight_ybottom` pair (same
> opaque shape, `y_bottom` = 7 vs 4).

## 49. The sprite format conversion lives in the *slicer*, not the pixel writer — the per-cell builder is a raw byte blit

The ckpt-23 sprite-pipeline note placed the display-depth format converters
(`0x5b7310`/`_74f0`/`_7270` + the 8bpp palette `0x5b7bd0`) inside the per-cell
pixel writer `0x5b9910`.  Re-reading the Ghidra decompilations (ckpt 25) shows
that is wrong: **`0x5b9910` is a plain `rep movs` byte copy** with no converter
dispatch at all.  The format switch is in the **slicer `0x4188b0`**
(`0x4189f2..0x418b45`): it converts the *whole decoded sheet* in place to the
god-object display depth (`switch [zdd+0x168]`) **once, before** the per-cell
build loop runs.  By the time `0x5b9910` copies a cell, source and dest already
share a pixel format, so the raw copy is correct.

Consequences for the port:
- The converters are `bitmap_session` methods (`bs_convert_to_16bpp` etc.),
  ported in `bitmap_session.c` — not `zdd`.
- `zdd_object_copy_cell_pixels` takes bytes-per-pixel from the **source**
  depth (`biBitCount>>3`) and clamps the per-row span to both the dest pitch
  and the source stride.
- The switch has two arms differing only in the converter's `key_color`
  argument: `0` when `slot->colorkey == 0x1ffffff` (no key), `0xff00ff`
  otherwise (and `param_5` is then forced to `0xff00ff` for the build loop —
  the same normalisation as quirk #47).

> 📍 `bs_convert_*` in `src/bitmap_session.c`; `zdd_object_copy_cell_pixels` in
> `src/zdd.c`; the switch in `ar_sprite_slice` (`src/asset_register.c`) routed
> through `ar_sheet_format_hook` (adapter `title_sheet_format` in `main.c`).

## 50. The slicer passes (cell_w, cell_h) as the trim scanner's (height, width) args

In the slicer's trim-scan loop (`0x4189a9`), `FUN_005b6f80` (the opaque-rect
scanner) is invoked as `(key, base_x, base_y, param_3, param_4, out)` where
`param_3` is the **cell width** and `param_4` the **cell height** — but the
scanner's 4th/5th parameters are `height` then `width` (it iterates
`row < arg4`, `x < arg5`).  So a non-square cell is scanned transposed
(cell_w rows × cell_h cols).  For the title banks the cells are square or the
whole sheet, so the transposition is invisible there; whether it is a latent
retail bug or the two dimensions are simply interchangeable for the bbox math,
the port mirrors the literal argument order.

> 📍 `ar_sprite_slice` trim loop in `src/asset_register.c` (passes `cell_w` as
> `bs_trim_opaque_rect`'s `height`, `cell_h` as its `width`).

## 51. `settings` is a bare HMODULE (sotesd.dll), not a record — and it's `DAT_008a6e74`, not sotesp

The asset registrars (`ar_register_main_sprites`/`_fonts`/`_sounds` =
FUN_005749b0 etc.) take a `settings` argument that ends up in
`slot->settings` (+0x3c) and is handed **directly** to the PE-resource
decoder `bs_decode_resource` (FUN_005b7800) as its `hModule` param —
`FindResourceA(hModule, …)`.  There is **no `+0x3c` record indirection**: the
"settings record" framing in earlier notes was wrong.  `settings` is literally
an `HMODULE`.

And that HMODULE is **sotesd.dll**: the boot driver FUN_00562ea0 passes
`DAT_008a6e74` to every registrar (0x562ea0:620-631), and `DAT_008a6e74` is
assigned the result of `LoadLibraryA("sotesd.dll")` at **0x5af5fc** — *not*
sotesp.dll.  (`docs/findings/asset-loader.md` had the three DLL handles mapped
to the wrong DAT_ slots; corrected there.)  Confirmed by resource enumeration:
all title sprite IDs (0x49f logo, 0x91b/0x91c title bg banks, the slot-0
palette seed 0x90b) exist in sotesd.dll's `DATA` type and nowhere in
sotesp.dll (which holds only `WAVE` SFX + its 12-byte signature blob 0x407).

Practical consequence for the drop-in: registering the title banks is just
`ar_register_main_sprites(zdd, /*group=*/4, hSotesd, hSotesd)` after
`LoadLibraryA("sotesd.dll")` — the `sotesp_module` parameter (slot 0) takes the
*same* sotesd handle (retail's FUN_005748c0 for idx 0 also passes
`DAT_008a6e74`); the parameter name is a historical misnomer.

> 📍 `init_sprite_banks` in `src/main.c`; `ar_register_main_sprites` in
> `src/asset_register.c`; verified against `vendor/unpacked/sotes.unpacked.exe`
> @ 0x5af5fc and the sotesd/sotesp `.rsrc` directories.

## 52. The menu cursor *breathes* — its `level_num` is a phase-8↔9 triangle, peaking at idx 16 (not 19)

The title menu's selection cursor (`FUN_0056c470` @ call site 0x56be74) is
drawn every menu frame with `level_div = 0x4b0` (1200, a constant) but
`level_num = [esp+0x20]` — which is **`local_58` in `FUN_0056aea0`, an animated
triangle wave**, not a constant.  The phase FSM oscillates it
(`56aea0.c`:366-384): phase **8** does `local_58 += 0x32` (50) each *update*
step until it saturates at 1000, then flips to phase **9**, which does
`local_58 -= 0x32` (clamped ≥0) until it hits 0, then flips back to 8.  So the
cursor brightness ramps `0→1000→0` in steps of 50, one step per update step
(it appears ~2× per value in a Flip-indexed trace because of the pacing FSM's
update/draw split — see the `0x56c930` half-rate).

Because `idx = (local_58 * 20) / 1200`, the cursor's blend index sweeps **0..16,
peaking at 16** — it never reaches 19, and at `local_58 ≤ 0` the draw
early-returns (the cursor is invisible at the bottom of each breath).  Driving
it to a static idx-19 full-add (the pre-ckpt-28 port) made the cursor uniformly
**over-bright** vs retail at every phase — the parity-ledger R1 residual.

Measured live: `tools/frida_capture.py --cursor-probe` hooks `FUN_0056c470` and
logs the per-Flip `level_num`/`level_div`; the 0→1000→0 step-50 sequence is in
`runs/cursor-probe/cursor_level.jsonl`.  The port already computed the value as
`title_fade_state.menu_fade`; ckpt 28 just threads it into the cursor draw
(`cmd->level = level_num`, `cmd->alpha = level_div`).  At equal `menu_fade` /
`local_58` the port menu is **bit-exact** vs retail (parity-ledger #1).

> 📍 `title_render_menu` / `title_render_step` in `src/title_scene.c`;
> `TITLE_DRAW_MENU_CURSOR` arm in `src/title_sink.c`; probe in
> `tools/frida/opensummoners-agent.js` (`installCursorProbe`).

## 53. Frida harness must spawn the *unpacked, co-located* exe — packed `sotes.exe` stalls (0 frames)

`vendor/original` is a symlink to the game dir, so `vendor/original/sotes.exe`
is the **packed Steam-DRM** exe — spawning it under Frida stalls in the launcher
(message pump never ticks, `last_frame=-1`, 0 Flips).  The DRM-free PE is the
Steamless output `vendor/unpacked/sotes.unpacked.exe`.  But the engine resolves
its asset paths (`config.dat`, `sotesd.dll`, …) relative to its **own module
directory** (`GetModuleFileName`), *not* the cwd — so the unpacked exe must sit
*inside* the game dir next to those files, or it pops "The file is not found.
…sotesd.dll" and stalls.  Fix: `setup.sh`/the harness copy the unpacked exe to
`vendor/original/sotes.unpacked.exe` (= game dir) and spawn that; that is now
`frida_capture.py`'s default `RETAIL_EXE`.

> 📍 `tools/frida_capture.py` `RETAIL_EXE`/`ASSET_CWD`; the working golden run
> `runs/calltrace-title/run.json` used `sotes-unpacked-880680.exe` in the game
> dir — same principle.

## 54. The title pace machine is a fixed-timestep accumulator that must be spun in a tight loop — one render *per present*, not one pace-step per throttled frame

`FUN_0056aea0`'s outer `do/while` (ported as `title_pace_step`) is a classic
fixed-timestep accumulator: each iteration either does one *update* (advance the
phase FSM, ~free) or one *render* (present + refill the budget with elapsed
wall-clock, `b += now − anchor`, clamp 100 ms).  Retail spins this loop **as
fast as the CPU allows**, blocking only on the present (Flip → display vblank).
So updates run at the budget-gated ~60 Hz and renders run at the display refresh
(measured **~127 flips/s**), giving **~2.2 duplicate flips per scene state**
(`--cursor-probe`: each `menu_fade` value spans ~2 consecutive flips).

The port (`src/main.c`) originally called the pace machine **once per
`frame_limiter`-throttled (16 ms) main-loop iteration**.  That violates the
accumulator's contract: it stretches the ~free update spin to 16 ms each, so
`now` advances 16 ms *per update*, the refill `b += now − anchor` compounds, and
the loop settles at **~6 updates per render** — the port rendered only **90 of
the intro's ~528 update ticks** (dropping ~5/6 of the fade frames; choppy).
Critically this is *not* a wall-clock rush: the port reached the menu at ~9.9 s
vs retail's ~9.2 s — the divergence was purely in *which* frames got rendered
(and the Flip index).

**Fix:** drive it like retail — spin `title_drive_step` (no per-step sleep,
detect a present via `g_present_frame` change) until one frame is presented,
*then* `frame_limiter` gates the presented-frame rate.  → 1 update per render,
every scene state rendered, phase curve = canonical 51/102/153/254/275/316/437/
528, wall-clock unchanged (~9.2 s).  Flip-index-exact parity with a golden is the
capture rig's refresh (~127 Hz) and is **not portably reproducible**; the
distinct-content sequence is, and now matches.

> 📍 `main_loop_body` in `src/main.c` (the spin-until-present loop);
> measurement: `--pace-probe` in `tools/frida/opensummoners-agent.js` +
> `tools/frida_capture.py`, and the `pace:` phase log in `src/main.c`.
> General lesson: a fixed-timestep accumulator ported into a *host* loop must
> keep the engine's call cadence (tight spin, present-gated), not be re-paced by
> the host's own frame limiter — the two throttles compound.

## 55. Windowed (mode 2) present — the port BitBlts the DESKTOP (`GetDC(NULL)`); retail BitBlts its WINDOW (`GetDC(hwnd)`)

`--hide-window` strips `WS_VISIBLE` so the game window never shows, yet a
640×480 rectangle still flickered on the real desktop every frame.  Cause: the
port's `zdd_present` mode 2 (`src/zdd.c` case 2 → `zdd_desktop_present`) does
`BitBlt(GetDC(NULL) /* desktop */, screen_pos_x, screen_pos_y, w, h, surfaceDC,
…)` — it paints straight onto the desktop at the window's logical position,
independent of window visibility.  So a hidden window doesn't stop the paint.

A live diagnostic (Frida: hook `GetDC`/`GetDCEx`/`GetWindowDC`/`BeginPaint`
during the Flip dispatcher `FUN_005b8fc0` under `--hide-window`) showed
**retail's mode-2 present calls `GetDC(hwnd=<real window>)`, never `GetDC(NULL)`**
(the desktop-DC redirect never fired across 1500 flips).  So retail paints into
its *own window* DC — hidden ⇒ nothing on the visible desktop ⇒ **retail does
not flicker**; only the port did.

**RESOLVED (ckpt 31) — disasm-confirmed + fixed.** `FUN_005b8fc0`'s mode-2 path
decoded:
```
0x5b90ad  call 0x5b94e0           ; surface GetDC → src HDC
0x5b90b7  push ebx ; call [0x5cc1c4]   ; GetDC(ebx) — ebx from [esp+0x14] = the
                                       ;   window handle, NOT push 0 (desktop)
0x5b90ea  call [0x5cc034]         ; BitBlt(GetDC(hwnd), [esi+0x138],[esi+0x13c],
                                  ;   w,h, srcHDC, 0,0, SRCCOPY)
0x5b90f2  push edi;push ebx;call [0x5cc1c0]  ; ReleaseDC(hwnd, dc)
```
So retail BitBlts into the **window DC** at `screen_pos_x/y` (= `[esi+0x138/13c]`,
0 in windowed mode → client origin). The port's `GetDC(NULL)` desktop blit was a
mismodel (the old "`hWnd=NULL` @0x5b8fc5" reading was wrong — `0x5b8fc5` zeroes
the surface-GetDC *out-slot* `[esp+8]`, not the GetDC arg). A `GetDC(NULL)`
desktop blit on a **visible/focused** window fights DWM's compositor (and the
`COLOR_WINDOW` erase brush flashed on activate) → a periodic flicker the user
hit after clicking to focus.

**Fix (ckpt 31, user-confirmed flicker gone):** `zdd_window_present`
(`zdd_win32.c`) = `GetDC(hwnd)`+`BitBlt(0,0,w,h)`+`ReleaseDC(hwnd)`;
`zdd_present` case 2 uses it when a present hwnd is bound
(`zdd_set_present_hwnd`, set in `main.c` after window+DDraw init) and falls back
to the desktop blit when unbound (headless/host). Window class `hbrBackground =
NULL` + `WM_ERASEBKGND` returns 1 (the present repaints the whole client each
frame). The ckpt-29 `--hide-window` present-skip stays as belt-and-braces.

> 📍 `zdd_window_present`/`zdd_desktop_present` (`src/zdd_win32.c`),
> `zdd_present` case 2 + `zdd_set_present_hwnd` (`src/zdd.c`), `drive_present` +
> window class + `WM_ERASEBKGND` (`src/main.c`).

## 56. The two intro logos are NOT mystery container fields — they're MAIN frames[1]/[2], and the logo handler IS the sprite-level wrapper

Quirk #40 read the studio/title logos as "fields at +4/+8 of `*(*(*0x8a7658))`,
not pool assets". The r2 disasm of the logo handlers (`0x56bb5c` studio /
`0x56bbd4` title) shows what that walk actually is. With `S = [0x8a7658]` the
MAIN sprite slot (pool 19): the handler does `D = *S; F = *D; logo = *(F + 4)`
(studio) or `*(F + 8)` (title). But `F = *(*S)` is exactly the slot's **frames
array base** that `FUN_00418470(id)` indexes (`eax=[*S]; eax[id*4]`), so `+4`
== `frames[1]` and `+8` == `frames[2]`. **The logos are just MAIN-bank
frames 1 and 2** — the same bank/decode path as the press-button (2..4) and
menu (5/6) sprites, reached by an open-coded `frames[]` index instead of the
`0x418470` call (with the same lazy `FUN_004184a0(0)` decode guard).

And the whole handler is **bit-identical to the sprite-level wrapper**
(`0x56c4e0`, `TITLE_DRAW_SPRITE_LEVEL`): `fade<=0` → skip; else
`0x448c80(fade,1000)` over the **same** ramp table (`0x8a9308` = ramp_b);
ramp 0 (idx<0 / idx>=20 / empty slot) → plain keyed blit (`0x5b9b70`), nonzero
→ alpha blit at dst `(metric_0c, metric_10)`, src `(0,0)`, full w/h. The only
difference is the `0x5bd550` 10th arg — the logo's alpha leaf (`0x494e10`)
passes `[0x8a6b60+0x360]` where `0x56c4e0` passes `[0x8a6ec0]` — and that arg is
**pixel-irrelevant**: a fade-matched diff of the studio logo (phase 0, fade 640)
and the title logo (phase 3, fade 820) against retail goldens is **`differ_px=0`**
(parity-ledger #2/#3, ckpt 30).

So `title_render_logo` now emits one `TITLE_DRAW_SPRITE_LEVEL` (frame 1 or 2,
raw fade) instead of a bespoke `TITLE_DRAW_LOGO`. This **fixed a real bug**: the
old code branched on the scene-side `ramp` param (`fade_ramp`), which `main.c`
never populated (always NULL), so it always took the alpha-0 clear branch and
the logos popped in fully **opaque with no fade**. Routing through the sink's
populated `ramp_b` restores the fade.

> 📍 `title_render_logo` in `src/title_scene.c`; the `TITLE_DRAW_SPRITE_LEVEL`
> case in `src/title_sink.c`. Lesson: when a decompile shows a struct walk like
> `*(*(*g) + k)`, check whether `*(*g)` is an array you already index elsewhere
> — the "field" may just be `array[k/4]`. And a "special" handler that turns out
> to share a generic wrapper's exact control flow should be folded onto it, not
> reimplemented (reuses the bit-exact-validated path).

## 57. The phase-7 "sparkle" is two systems: a subtitle-reveal sweep (render half) + an additive particle spawn (update half)

`FUN_0056bcf7` (phase 7) is usually called "the sparkle", but it is **only the
render-half subtitle reveal**: it copies 4×48 vertical slivers of the menu-bg
sprite (MAIN frame 5) at src `(x,416)`→dst `(x,416)` via `0x56c580`, `x` stepping
192..<416 by 4, alpha = `ramp_b[idx]` of `min(7·fade − 100·i, 1000)` (opaque
once that saturates). This wipes the "Secret of the Elemental Stone" subtitle in
column-by-column. Wired ckpt 30 as `TITLE_DRAW_SPARKLE`; **verified bit-exact**
at full reveal (the subtitle banner matches the golden exactly).

The *twinkling* white sparkle dots scattered over the lower art are a
**separate** subsystem — the update-half `FUN_0056c070` particle spawn (phase
7's `title_scene_hooks` call, still stubbed). At fade 1000 the only port↔retail
residual is those particles (1208 px, 96.6 % retail-brighter — additive dots the
port lacks). Don't conflate the two: the reveal sweep is done; the particle
twinkle is the open `0x56c070` thread.

> 📍 `title_render_sparkle` / `TITLE_DRAW_SPARKLE` (`src/title_scene.c`,
> `src/title_sink.c`). The sparkle wrapper `0x56c580` already had the right
> signature in `title_render.c`; the fix was the cmd encoding (carry the raw
> clamped level + column, let the sink index `ramp_b`) — the old encoding tried
> to round-trip a 64-bit blend-descriptor pointer through a 32-bit field.

## 58. The phase-7 particle twinkles "evaporate upwards" — spawn, draw, and a per-frame rise/age/cull are three separate sites; the seed is `srand(time())`

The `FUN_0056c070` particle subsystem (quirk #57's update half) is **four** call
sites inside `FUN_0056aea0`, over one cap-500 pool (`DAT_008a92b4`, allocated
`operator_new(8)` header + `operator_new(14000)` = 500×`0x1c` array):

- **spawn** `0x56c070` (called `0x56b51b`, phase-7 case while `uVar15 < 0x352`):
  append one particle at the reveal edge — `x = (rand·0x10/32768 + (uVar15·0xe0/900
  + 0xc0))·100`, `y = (rand·0x18/32768 + 0x1a0)·100`, **`+0x08 = rand·200/32768`
  = upward velocity**, `+0x0c = +0x0e = rand·0x14/32768 + 0x14` (∈[20,39]) =
  lifetime/anim. Four `rand()` draws, in order x/y/vel/anim.
- **update** `0x56ba69` (runs **every** update tick — both watchdog branches at
  `0x56ba0e` fall into it): for each live particle, back-to-front:
  `y_num -= vel; vel += 2` (rises, accelerating up → "evaporate upwards"),
  then `anim_num != 0 ? anim_num-- : cull`.
- **cull** `0x56c030` (called `0x56baae`): swap-remove — `count--; entries[i] =
  entries[count]`. Index-safe because the update iterates back-to-front with the
  count latched once (`edi = count-1`).
- **draw** `0x56c180` (called `0x56bed5`): blits each particle at frame
  `frame_base − clamp((anim_num·frame_count)/anim_div, fc−1) + fc − 1`. Since
  `anim_num` starts `== anim_div` (frame 0) and counts down to 0, the frame walks
  **0→7** over the lifetime — the sparkle's fade/shrink animation. Bank `0x15`
  (=pool 21 = `g_ar_sprite_slots[8]` = resource `0x91d`), blend `ramp_a[16]`
  (`alpha_level 800`).

So a twinkle: bursts at the sweep edge, rises (accelerating) while animating
frames 0→7, and is culled at lifetime end — it does **not** accumulate. The
first cut omitted the update entirely → frozen, piled-up, over-bright (8277 px
diff); porting the update closed it to `differ_px=0` (parity-ledger #4).

**Determinism:** the engine RNG seed `DAT_008a4f94` is `srand(time(NULL))` at
boot (`FUN_00562210` `0x56227a`; `FUN_005bf6df` is `time()`), so retail's twinkle
stream is **wall-clock-random and not reproducible run-to-run**. The port pins a
fixed seed by default (`OSS_RNG_DEFAULT_SEED 0x4f5347`, `OPENSUMMONERS_RNG_SEED`
overrides) and the harness pins retail's seed to match at the first spawn
(`--seed-pin`, default on). With both pinned, the twinkles are bit-exact at a
matching update-tick. NB the *flip* at which a given tick renders is **not**
reproducible (intro pacing jitters run-to-run + the R3 ~2.2× render-rate), so
align captures by the `subtitle_anim_start` TAS anchor (first spawn) + tick.

> 📍 `src/title_particles.{c,h}` (pool + spawn + update + cull), `src/rng.{c,h}`
> (the LCG), `src/title_scene.c` (`update_particles` hook), `src/main.c`
> (`g_particles` + seed pin), `tools/frida/opensummoners-agent.js`
> (`installSparkleAnchor`).

## 59. The menu-input gate is opened by the post-update side effect `FUN_0056c930` (the node `+0x54` ramp), NOT the per-entry update `0x43c2e0`

The title menu renders bit-exact but is **dead to input** until one specific
side effect runs.  `menu_list_latch` (`FUN_0043ce50`, quirk #34) refuses every
nav action while `sub->ready != 1000`, where `sub` is the controller's `+0x00`
back-pointer to its **parent node** (quirk #34's spawn-overlay) and `ready` is
that node's `+0x54` ramp.  `menu_node_build` zeroes `+0x54`, so the gate starts
**closed** — the menu cannot latch a selection on the frame it spawns.

What ramps `+0x54` to 1000 is the title scene's **post-update** side effect
`FUN_0056c930` (the `local_64`==8/9 tail's `0x56c930` call), NOT the per-owner-
entry update `0x43c2e0` that runs right after it.  `0x43c2e0` only *reads*
`+0x54` (it animates the active node's *child* widgets, gated on `+0x54>=1000`
or `+0x58!=0`); it never writes it.  `0x56c930` is the menu-node **transition**
updater: a `for i in [0, owner->count)` loop over `owner->entries[i]` that, for
each active node (`+0x04 != 0`), dispatches on the node's transition mode
(`+0x1c`):

- **mode 1** (`+0x1c==1`, what `menu_node_build` sets) — the steady input-gate
  fade: `+0x54 += 50`/frame toward 1000 while `+0x50` is set ("in"), or
  `-= 40`/frame toward 0 while clear ("out", tearing the node down at <=0 via
  `0x56cc10`).  So a freshly-spawned menu becomes navigable **~20 update frames
  after it appears** (0 → 1000 at +50/frame).
- **mode 0 / mode 2** — submenu *dismiss* / *slide-to-target* animations (snap
  or lerp + `0x49a340`/`0x49a2f0`/`0x49a470`); the title's single node never
  uses them.

This is why an injected `--input-trace` DOWN/confirm did nothing in the port
until `0x56c930` was wired: the latch gate was permanently closed.  Porting the
mode-1 ramp (and routing it as the drive's `post_update`) made the title menu
**interactive** — injected nav moves the cursor (`0->1->2->3...`, both
directions) and confirm on row N returns that row's action id (Start `0x1a`,
… Exit `8`).  Note the gate (`+0x54`, +50/frame, open ~flip 547) opens *before*
the cursor becomes visible (the main `fade==1000` draw gate, +20/frame, ~flip
577), so presses land before the highlight appears — align demos accordingly.

> 📍 `FUN_0056c930` @ `0x56c930` (607 B); ported (mode-1 arm) as
> `menu_owner_transition_step` in `src/menu_list.c`.  Wired as the drive's
> `post_update` (`src/main.c` `drive_post_update`).  Diagnostic:
> `--menu-trace` logs cursor-row changes (`src/title_sink.c`).  See quirk #34
> (the latch gate) and `findings/new-game-flow.md` (the reference trace).

## 60. The title runner's re-display arg (`local_164`/`param_1`) does NOT skip the intro — the studio/title intro REPLAYS on every return to the title

The boot driver `FUN_00562ea0`'s outer `do { } while(true)` loop (562ea0.c:658-735)
calls the title runner `FUN_0056aea0(local_164)` each iteration, where `local_164`
is non-zero (set to 1) on every iteration after the first.  It is tempting to
read this re-display arg as "skip the intro, jump to the menu" — **it is not.**

`FUN_0056aea0` re-enters with its phase FSM local `local_64 = 0` every call, so
it **restarts at phase 0 and replays the full studio→title intro** (logos +
subtitle sweep + sparkles) each time you return from a sub-scene.  `param_1`'s
*only* effect is at the skip-to-menu block (56aea0.c:177): the gate is
`local_64 < 8 && (local_64 != 0 || param_1 != 0)`, and the jump itself is still
**conditioned on a fresh recent button press** (56aea0.c:182: bails unless the
input record is a press `[2]==1` newer than 100 ms).  So `param_1 != 0` merely
lets a press *during phase 0* skip the replay; with `param_1 == 0` only phases
1..7 honour a skip-press.  No press ⇒ the intro plays in full either way.

The port models this faithfully: `title_scene` `skip_intro` IS `param_1`
(`title_scene.c:729` gates the same skip-on-`input_any_fresh_press`).  The
post-title dispatch (`src/app_flow.c`, ckpt 33) rebuilds the title drive with
`skip_intro=1` on every re-entry (matching `local_164=1`); a captured re-entered
frame shows the title art **fading in again from black** (phase 0→8), confirming
the replay.  This is correct retail behaviour, not a port regression.

> 📍 `FUN_0056aea0` @ `0x56aea0`; the skip gate at 56aea0.c:177/:182.  Ported:
> `title_scene.c` (`skip_intro`), `src/app_flow.c` + `reenter_title`
> (`src/main.c`).  See quirk #54 (intro pacing) and `findings/new-game-flow.md`.

## 61. Dynamic menu text is GDI `TextOutA`, not a sprite font — and the glyph layout builder's first two Ghidra params are swapped

Two findings from porting the text/glyph layout builder (`FUN_0040fa00`):

**(a) Text is rendered through Win32 GDI.**  `ar_register_fonts`
(`FUN_00579bd0`) builds 8 real `HFONT`s (`CreateFontIndirectA`); the renderer
`FUN_0048e200` `SelectObject`s one into the back-buffer HDC and `TextOutA`s
each glyph (monospace 7 px/char advance, with a 2-pass drop shadow).  So the
drop-in renders dynamic menu/narration text by calling **real GDI** — no
glyph rasteriser needs porting.  (The title top-level menu does NOT use this:
its labels are baked into the menu-bg sprite.  Dynamic text — new-game config,
options, prologue narration — is what needs the pipeline.)  The builder
(`0x40fa00`/`0x40f800`) and renderer (`0x48e200`) all operate on the SAME
`menu_ctrl`/`menu_node` object already modelled in `menu_list.h` (descriptor
`+0x174`, per-column `entries` `+0x178`, `rows` `+0x17c`, colour config
`+0x180`), so the text system is not a new container — just a builder + a GDI
draw hung off the existing menu object.

**(b) `FUN_0040fa00`'s param_1/param_2 are ROW/COL, not the COL/ROW Ghidra
shows.**  The decompile reads `FUN_0040fa00(uint col, int row, char *str)`,
but the caller `FUN_0040f800:31` passes `(new_row, col_iterator, &text)` and
the body indexes `rows[param_1].cells[param_2]` (param_1 strides by `0x10` =
`menu_row`, param_2 by `0x18` = `menu_cell`).  So **param_1 = row, param_2 =
col**.  The bounds check `param_2 < hdr[+8]` is therefore `col < column-count
(alloc_b)` and `param_1 < hdr[+0x10]` is `row < row-count (count)` — which only
makes sense with the corrected naming.  The port (`glyph_cell_layout`) uses
`(row, col)` directly.

> 📍 `FUN_0040fa00` @ `0x40fa00`, `FUN_0040fd20` @ `0x40fd20` (ported,
> `src/glyph_text.{c,h}`, ckpt 34); renderer `0x48e200`, font reg
> `FUN_00579bd0` (`asset_register.c`).  See `findings/text-glyph-pipeline.md`.

## 62. The GDI text renderer's `this` is the CHILD node; the parent supplies the x/y base; and three "label" display-config fields are reinterpreted as COLORREFs on dead paths

Three findings from porting the renderer `FUN_0048e200` (`glyph_grid_render`):

**(a) `this` is the child controller node, not the parent.**  The paint walker
`FUN_0048c820` (the menu render loop) calls `0x48e200` with **ECX = the child
node** (`iVar1->children[k]`, the node whose `+0x08` mode == 1) and passes
**param_4/param_5 = the *parent* node's `+0x0c`/`+0x10`** (its on-screen x/y).
So the renderer reads the *child's* list/rows/entries (`+0x174..+0x17c`) and
display config (`+0x180..`), but positions everything relative to the *parent's*
origin.  `menu_node_build` re-zeroes each child's `field_14`/`field_18`
(`+0x14`/`+0x18`), so the ruby pass (gated on `field_14 != 0`) is OFF for the
basic menus — the new-game/options menus draw a single GDI text pass + drop
shadow, no furigana.

**(b) The drop shadow is two offset copies of the glyph row.**  Before the main
`0x48e860` pass, the renderer inlines that same per-glyph `TextOutA` loop
**twice** in the shadow colour (`node+0x184`): once at `(x, y+1)` and once at
`(x+1, y)`.  Net effect: a 1px down-right drop shadow under every selectable /
focused row.  Disabled rows (`row.flag8 == 0`, type != 1) skip the shadow.

**(c) `node+0x188`/`+0x194`/`+0x198` hold POINTERS but are read as COLORREFs.**
The builder `FUN_0040f3e0` stores label/string VAs there (`&DAT_00677b98`,
`&DAT_008090a9`), yet `0x48e200` reads them as `local_38`/`local_34` colours in
the **disabled-row** branch (`+0x194`/`+0x198`) and as the **ruby secondary**
colour (`+0x188`).  Both are dead for the current menus (selectable rows have
`flag8 == 1`; `field_14 == 0` disables the ruby pass), so the pointer-as-colour
reinterpret never reaches a visible `SetTextColor` — only `+0x180` (normal
text), `+0x184` (shadow), `+0x18c`/`+0x190` (focused text/secondary) are live.
The port reads all of them faithfully by offset; the dead ones simply don't draw.

NB for host-testing: on the 32-bit target `menu_node` and its embedded
`menu_ctrl` alias at `+0x00` (so `+0x174..+0x17c` name both views), but the
64-bit host layouts diverge (8-byte pointers) — the tests keep a `menu_ctrl`
(owns the built container + laid-out text) and a `menu_node` (references its
arrays + carries the display config) as **separate** objects, which is exactly
what the renderer sees on-target.

> 📍 `FUN_0048e200` (`glyph_grid_render`), `FUN_0048e860` (`glyph_row_draw`),
> `FUN_0048e6d0` (`glyph_ruby_draw`) — ported `src/glyph_render.{c,h}` +
> `glyph_render_win32.c` (ckpt 35).  Caller `FUN_0048c820`.  See
> `findings/text-glyph-pipeline.md`.

## 63. The GDI text renderer is verified bit-exact against retail's LIVE TextOutA stream — every parameter matches; and retail has a debug HUD overlay using a *different* (3×3-outline) text routine

Closed the ckpt-35 "render a string, diff" gate by hooking **`gdi32!TextOutA`**
in retail (`frida_capture.py --textout-probe`) and capturing the **real
per-glyph draw stream** of the **new-game config menu** — the first scene that
exercises the GDI text path (`glyph_grid_render` `0x48e200`).  Drove retail
there by pressing **Start (id 0x24) at flip ~400** (the title menu is
interactive ~flip 200–700, then auto-enters a gameplay **demo** by ~flip 900,
so the old `new-game-through` trace's flip-2050 press landed in the demo — see
`trace-retimed.jsonl`).

Retail's menu renders **"Game Difficulty  1:Easy" / "Auto-guard  On" /
"Start Game"** + a help box, and every parameter the port's renderer uses
matches retail's measured output **bit-for-bit**:

| parameter            | retail (measured)                      | port |
|----------------------|----------------------------------------|------|
| font                 | Courier New **7×18** (slot 3)          | ✓ `ar_register_fonts` font[3] = `ar_make_font(7,0x12,0)` |
| bk mode              | **TRANSPARENT** (1)                     | ✓ `SetBkMode(TRANSPARENT)` |
| per-glyph advance    | **7 px** (label glyphs at Δx=7)         | ✓ 7 px/byte |
| draw primitive       | one **`TextOutA`** per glyph            | ✓ `glyph_row_draw` |
| drop shadow          | 2 copies **(x+1,y)** and **(x,y+1)**    | ✓ quirk #62(b) |
| shadow colour        | **0xa8b9cc**                            | ✓ `node+0x184` |
| normal text colour   | **0x3e537d**                            | ✓ `node+0x180` |
| focused text colour  | **0xf08080**                            | ✓ `node+0x18c` |
| row pitch            | 28 px (y = 56/84/112)                   | — (builder geometry) |
| cell origin x        | 72                                      | — (builder geometry) |

Because GDI rasterization is deterministic given an identical `HFONT`
(`CreateFontIndirectA(LOGFONTA)` is byte-identical both sides via `ar_make_font`)
+ identical (x, y, colour, bk mode, glyph bytes), this is a **bit-exact**
result for the glyph pixels — the renderer port is correct.  The remaining
end-to-end *stream* diff (port emits the same `TextOutA` calls) waits on the
**new-game menu BUILDER** port, which supplies the cells/geometry the renderer
walks (row pitch 28, origin x=72, the value-column offsets, the focused row).

**Bonus discovery — a debug HUD overlay.**  During the title's attract **demo**
the engine paints a GDI **debug HUD** (a column of stat numbers + `"Bonus Mode"`
+ `"The Game Play by Computer operator only."` + `"- Please Hit Any Key -"`) in
fonts **6×14 / 7×16 / 7×18 Courier New**.  Its text routine is **NOT**
`glyph_grid_render`: it draws each string as a **full 3×3 outline** — 9 shadow
copies (all 8 neighbours + centre) in `0x202020`, then the centre once in
`0xffffff` (or `0x808080`) — i.e. an *embossed/outlined* helper, distinct from
the menu renderer's 2-copy drop shadow.  Not parity-relevant to the title/menu
port (the port doesn't render the demo HUD), but a useful specimen of a second
GDI-text path if the demo mode is ever ported.

> 📍 Tool: `frida_capture.py --textout-probe [--textout-frames LO,HI]` →
> `<run>/textout.jsonl` (deduped distinct glyph draws: x/y/bytes/colour/bkmode +
> selected `LOGFONTA`).  Ground-truth capture:
> `runs/textout-start/.../frames/frame_00450.png` (the retail config menu).
> Caveat: under the hidden-window turbo harness retail runs ~15 flips/s (vs
> ~127 native), so the menu is at flip ~400–1500, not the trace's old 2000+.

## 64. The new-game config menu BUILDER reproduces retail's TextOutA stream — the whole text pipeline is now closed end-to-end (build → render → bit-exact stream)

Ported the construction half of the new-game ("Start") config scene
(`FUN_00564780` **case 0x24** + the grid setup `FUN_00411940` performs) into
`src/newgame_menu.{c,h}`, supplying the cells/geometry the (already bit-exact,
quirk #63) GDI renderer walks.  Run through `glyph_grid_render` at the box
base **(x=32, y=32)**, the built grid emits the captured retail `TextOutA`
stream **draw-for-draw** — all **129** menu-region glyph draws (3 rows ×
{col0 label, col1 value} × {shadow-down, shadow-right, main}, Start-Game's
empty value column skipped) match
`goldens/retail-newgame-config-textout.jsonl` exactly.  This closes the
"render a string, diff" gate **end-to-end**: the text pipeline now builds AND
renders the new-game menu bit-identically to retail.

**The geometry, fully reconciled** (the ckpt-36 "builder geometry" TODO):

```
cx = entry[col].pos + x + node->field_c        cy = entry[col].field4 + node->field_10 + 28*disp + y
```

| source                      | value | feeds                                  |
|-----------------------------|-------|----------------------------------------|
| box node position (param_4/5 of `0x48e200`) | x=32, y=32 | render base |
| `menu_ctrl_build(grid,0x28,0x18,…)` | field_c=**40**, field_10=**24** | text inset |
| ctor `entry[0].pos`         | 0     | col 0 origin → **x=72** |
| case-0x24 `*(entries+0x24)=0xa0` | entry[1].pos=**160** | col 1 origin → **x=232** |
| `menu_node_build` child `+0x1ac` | 0x1c=**28** | row pitch → y=56/84/112 |

So the menu builder is **not** a new container — it is `menu_ctrl_build`
(3×2 linear grid, type 0, stride 3) + a one-field entry override
(`entry[1].pos = 0xa0`) + three `menu_grid_append`s + a value-fill loop, over
the same `menu_ctrl`/`menu_node` model the renderer already reads.

**`menu_grid_append` (`FUN_00412160`) is a thin append:** count++, stamp the
row's kind/action/`flag8=1`, then its per-column refresh loop is *byte-for-byte*
`FUN_00411f40`'s body (re-layout obj0 / re-zero obj54 / re-zero+clamp obj20),
so it delegates to the ported `menu_row_finalize` — and on a **fresh** append
every cell sub-object is NULL, making that refresh a **no-op** (the guarded
bodies + their dead `operator_new` are all skipped, quirk #36 again).  The only
real work is the final `0x40fa00` laying the label into column 0; the value
column is filled afterwards by the run loop's first block (kind-0 rows only).

**Row kinds:** `field0` 0 = an *option* row (label col 0 + a value the build
fills into col 1, e.g. Difficulty/Auto-guard); `field0` 3 = an *action button*
(col 0 label only, no value — "Start Game").  The value strings come from
`FUN_00566a80(id, setting)` keyed on the **current setting** retail reads from
the settings record `*DAT_008a6e80 + 0xc + id*0x1c`; the golden was captured at
the defaults difficulty **10**→"1:Easy", auto-guard **1**→"On".

Scope: this is the **builder + grid** only.  The interactive run loop
(`FUN_00565810`/`0x565d10` nav, value toggles via id 0x27, the tooltip text
node `0x566850`, the box widget tree `0x411940` builds, and the Start→game
transition `0x564160`/`0x59ec30`) is **not** ported — the next rock once the
scene is wired as a drive.  Partial ports: `FUN_00564780` (case 0x24 only),
`FUN_00566570`/`FUN_00566a80` (the id 3/4 arms).

## 65. The new-game config run loop's input contract: button `0x24`→confirm (0xc), `0x27`→BACK (0xb) — there is NO in-place value toggle; option values change only via the picker submenu

Ported the Win32-free heart of the case-0x24 run loop (`FUN_00564780`'s
post-build loop, 564780.c:597-669) into **`src/newgame_scene.{c,h}`** — the
focused-row tooltip selection, the pump-result dispatch, and the value-refill —
mirroring the `title_scene` (pure) vs `title_drive` (Win32) split.  The real
per-frame pump (`0x565d10`, with its GDI present + the `0x43bca0` input scan)
stays in the drive (next unit).

**The pump→action contract.**  `0x565d10` collapses every per-frame outcome
into one of three codes that `FUN_00564780` dispatches on:

| pump code | meaning                  | run-loop action                          |
|-----------|--------------------------|------------------------------------------|
| `0xd`     | cursor moved / page      | re-render (re-resolve the tooltip)       |
| `0xc`     | confirm/OK button        | act on focused row: kind 0 → open picker; kind 3 (`0x1e`) → start the game |
| `0xb`     | back/cancel button       | `local_434=0xb`, teardown → return 0xb → caller (`0x564160`) sets iVar3=6 → back to title |

**This corrects new-game-flow.md's earlier "id 0x27 = value left/right" guess**
(which that doc itself flagged as directionally unverified).  Tracing the
chain: `0x43bca0` polls `FUN_0043c110(t, 0x24)` → `menu_list_latch(9)` and
`FUN_0043c110(t, 0x27)` → `menu_list_latch(10)`.  The nav engine (quirk in
`menu_list.c`) names dir 9 "cancel" (returns 3) and dir 10 "confirm"
(returns 4); `0x43bca0`'s tail + `0x565d10` then map **return 3 → `0xc`**
(the scene's *confirm*) and **return 4 → `0xb`** (the scene's *back*).  So the
nav engine's internal 9/10 labels are inverted relative to this scene's meaning,
but the net is unambiguous: **`0x24` confirms, `0x27` backs out.**  There is
**no in-place value toggle** — an option's value changes only by confirming
into its **picker submenu** (`FUN_00567ba0` default arm for id 3/4: a nested
grid + its own `0x565d10` loop).  `newgame_scene_dispatch` returns
`NEWGAME_OPEN_PICKER` for a kind-0 confirm; once the (deferred) picker commits,
`newgame_scene_set_option` re-lays that row's value column (the run loop's
value-refill block, 564780.c:367-385).

**Start Game (kind 3, `0x1e`):** confirm → `FUN_00568b40(0x1e)` is a **no-op**
for `0x1e` (its body only handles `0x1c`/`0x1d` Yes/No confirmations), so the
action switch falls straight to case 0x24's `goto teardown` → `FUN_00564780`
returns **0** → `0x564160` proceeds to the Elemental-Stone intro
(`FUN_005642e0`) then `0x59ec30` (game proper).

**Open for live confirm (Frida):** only the *physical-key identity* of ids
`0x24`/`0x27` (what `FUN_0043c110` maps them to) — the decompile→code-path
mapping above is solid, but which controller/keyboard input each id reads is
worth a `--input-trace` sanity check when the drive is wired.

Ported: `FUN_00566850` (option tooltip, id 3/4 arms) into `newgame_menu.c`;
the case-0x24 run-loop body + tooltip switch + value-refill into
`newgame_scene.c`.  Still bare-VA (unported): `0x565d10`, `0x43bca0`,
`0x567ba0`, `0x568b40`, `0x564160`, the box widgets `0x411940`.  698 host tests
(+4); ledger 155/1490 (+1: `0x566850`).

## 66. The new-game config menu's retail rendering: Courier New 7×18 (a heavier font than the title menu), a cream bordered box panel, and a focus-arrow sprite beside the selected row

Three retail-side rendering facts about the case-0x24 config menu, read off the
captured golden (`tests/scenarios/new-game-through/goldens/`) while validating
the menu render.

**The config menu uses a different font from the title menu.**  The golden's
`TextOutA` stream selects LOGFONTA `{face "Courier New", h 18, w 7}` — the
`{w=7, h=0x12, family=2}` entry of the 8 fonts `ar_register_fonts` builds
(`FUN_00579f40`).  The title menu uses the smaller `{w=7, h=0x10, family=0}`
default-family font.  So the config scene picks the heavier Courier New 7×18 for
its rows.

**The menu sits on a cream bordered box panel.**  The text is drawn over a
solid **cream RGB(239,227,214)** bordered sub-rect (the box widget
`0x411940`→`0x40f3e0`) with **gold corner art**, not over the bare scene — it is
a panel over the prior screen, NOT a full-screen wash.  The box bg is what the
glyph anti-aliasing blends toward (so the same glyphs read softer here than on a
dark bg).

**Retail draws a focus/selection arrow sprite beside the selected row.**  To the
**left** of the focused row's text (the menu text proper starts at x=72), at
**x≈60–64**, retail paints a small arrow sprite in **dark-gold RGB(107,93,49)**
+ **tan RGB(206,186,173)** marking the current selection — a separate sprite
from the text, moving with the cursor.

## 67. The new-game config box is a 9-slice sprite panel (bank res 0x457, 32×32 cells, frames tl0/top1/tr2/l3/c4/r5/bl6/b7/br8) plus a separate animated sparkle corner (bank res 0x3e8, frames 16–19)

The bordered cream panel behind the config menu (and the tooltip) is **not** a
procedural fill — it is a **9-slice sprite box** rendered by `FUN_0048cf80` (the
tiled variant; `FUN_0048cb90` is the fade-scaled twin).  Read live off the
actively-rendering bank (`--box-probe`), the panel's bank is **PE resource
`0x457`** (sotesd.dll) and its nine slice frames sit at box-node `+0x60..+0x72`
in order **tl=0, top=1, tr=2, lmid=3, center=4, rmid=5, bl=6, bottom=7, br=8**,
each a **32×32** cell.  Frame 4 (center) is the **cream RGB(239,227,214)** fill,
1/3/5/7 the bevel edges, 0/2/6/8 the ornate gold corners.  Edges + center are
**tiled** (repeat at 32px), not stretched; the panel fades in through the node
`+0x54` ramp fed as the blit alpha.  `FUN_00411940` builds two such boxes for
case-0x24: the **menu** box at (32,32) size **400×124** and the **tooltip** box
at (32,392) size **576×80**.

On top of the static panel sits a **separate, animated** decoration: a single
type-1 cell node rendered by `FUN_0048d940`, **base frame 16** cycling its
frame-list `[0,1,2,3]` → sprite frames **16–19**, positioned at the box's
**top-left** corner (≈dst (44,29), ~22×41) — the **selection cursor** (a drooping
gold feather/quill + soft white shadow), not a twinkle.  **NB: the bank is
`0x455`, NOT `0x3e8`** — the `--box-probe`'s `slot+0x40` read of **`0x3e8`** for
this node is a reused/garbage marker (see **#68** for the proof + the bottom-up
decode finding).

Both bank fields are scene-object members (`*(this+0xb88)` = the 9-slice bank,
`*(this+0xb8c)` = the cursor bank); neither is written as a literal offset
anywhere in the decompiled corpus (an embedded sub-object ctor sets them via a
pool/clone path).  `slot+0x40` is the reliable resource id for the **9-slice**
bank (0x457) but NOT for the cursor bank — for the cursor the reliable signal is
the per-frame trim size read via `entries[frameSel]→frec+0x14/+0x18` (#68).

## 68. The new-game selection cursor is bank res 0x455 frames 16–19, and Lizsoft sprite atlases are decoded BOTTOM-UP (the `0x3e8` probe readout is a reused marker)

The new-game config menu's **selection cursor** — the drooping gold feather/quill
+ soft white shadow that hangs from the box's top-left corner toward the focused
row (`FUN_0048d940` type-1 arm, `*(scene+0xb8c)`) — is **PE resource `0x455`**
(sotesd.dll), the **sibling** of the 9-slice box bank `0x457` (#67), **frames
16–19** (`base 16` + frame-list `[0,1,2,3]`).  Both `0x455` and `0x457` are
registered together by `ar_register_fonts` (`FUN_00579bd0`): `0x457` as a 32×32
type-2 slot, `0x455` as a **32×48 type-2 slot with `scale_flag=1`**.

**Two traps make this hard to see:**

1. **`slot+0x40` lies for this node.**  The `--box-probe` reads the cursor bank's
   `res_id` (slot+0x40) as **`0x3e8`** — but PE resource `0x3e8` is an 80×352
   *portrait* in sotesd, a *WMV* in sotesw, and *absent* in sotesp; it is never a
   22×41 vine.  `slot+0x40` is a reused/garbage marker for this node type.  The
   **reliable** per-frame signal is the trimmed frame size, read via the
   `entries[frameSel] → frec+0x14/+0x18` (w/h) + `+0xc/+0x10` (offx/offy) chain —
   which the probe *also* records, and which reads a clean, stable **22×41**.

2. **The pixel data is BOTTOM-UP.**  The Lizsoft DATA blob carries a BMP-style
   preamble and its 8bpp pixel area is a **bottom-up** bitmap; the engine's slicer
   walks cells bottom-up.  The `0x455` atlas is 128×288 = a 4-col × 6-row grid of
   32×48 cells (24 frames).  Read **top-down**, frames 16–19 land on the row-4 ►
   chevrons (9×17) — which look nothing like a vine, producing a false "0x455
   matches nothing".  Read **bottom-up**, frames 16–19 are the feather, and their
   trimmed bboxes match the live probe **exactly**: frame 17 = 22×41 @ (4,3),
   18 = 22×40 @ (4,4), 19 = 22×41 @ (4,3).  (Tool:
   `tools/extract/cursor_frame_match.py`.)

The transparent background is palette **index 0** (RGB ≈ (0,0,3)); magenta is
index 253.  At blit time the near-black background is colour-keyed (slot
`colorkey=0`), the same mechanism the box bank 0x457 uses.

**Port status (NOT a retail quirk — recorded here only to close the trail):**
the bank/slot/frames in `src/newgame_cursor.c` were correct all along.  Enabling
the render first exposed a *separate* bug — initially mis-diagnosed as a
"`scale_flag=1` videomem cell-build path" fault, but actually the transposed trim
scan of **#69**.  With that fixed (ckpt 43) the cursor renders **bit-exact**
(menu-box `differ_px=0` at the matching animation phase); `g_newgame_cursor_enable`
is now ON.

## 69. `bs_trim_opaque_rect` (`FUN_005b6f80`) takes (cell_w, cell_h) — its arg4 is the COLUMN/x loop, arg5 the ROW/y loop; a non-square cell scanned with them swapped comes out transposed

The per-cell opaque-bbox scanner `FUN_005b6f80` is called by the slicer
`FUN_004188b0` as `FUN_005b6f80(key, base_x, base_y, cell_w, cell_h, out)`.
Inside, **arg4 (`cell_w`) is the inner/column loop bound and the x-axis range**,
and **arg5 (`cell_h`) is the outer/row loop bound and the y-axis range** (verify:
`iVar5 = param_4` seeds the inner loop; the outer loop runs `while (counter <
param_5)`).  So the two trailing args are NOT interchangeable.

This is invisible on a **square** cell (the 32×32 box bank `0x457`, #67) — rows
and columns iterate the same count — which is why every square-cell sprite
(title art, box chrome) rendered bit-exact while the bug lay dormant.  It only
bites a **non-square** cell: the 32×48 cursor bank `0x455` (#68).  Scanned
transposed (32 rows × 48 cols instead of 48×32), the scan reads past the 32-wide
cell into the neighbouring column, yields a wrong bbox/offset, and the built cell
surface is the wrong size at the wrong placement — live, the cursor blitted as an
opaque-black ~16×24 rect at x≈72 instead of the gold feather at x44.

**The port bug:** `src/bitmap_session.c`'s `bs_trim_opaque_rect` named its two
size params `(height, width)` (and the body correctly uses `height` for the row
loop, `width` for the column loop) — but the caller passes `(cell_w, cell_h)`, so
`height` bound to `cell_w` and the cell was iterated transposed.  Fix: rename the
params to `(width, height)` to match the caller's order; the body is unchanged.
Verified offline against the real `0x455` blob via
`tools/extract/cursor_trim_probe.c` (frame 17 → 22×41 @ (4,3), matching the live
`--box-probe`) and live (menu-box `differ_px=0`).  Regression test:
`tests/test_bitmap_session.c::test_trim_8bpp_nonsquare_quirk69` (a deliberately
non-square 4×8 cell).

## 70. The tooltip/help text is a standalone WORD-WRAPPING text node (FUN_0040e360 → parse/justify/commit), distinct from the menu grid: one free-form string greedily wrapped into rows at a configured width, with `%n`/`%m`/`%w` escapes

The new-game / options scenes draw their bottom-of-screen help line through a
**separate text-node widget** (`this+0x170`), NOT the menu grid (`+0x174/+0x178/
+0x17c`).  A menu grid is a fixed rows×cols cell layout (one glyph buffer per
cell); a text node takes ONE string and word-wraps it.  Each frame
`FUN_00564780` recomputes the focused row's help string and calls
**`FUN_0040e360(text)`** on the node, which runs three steps over the node's twin
record arrays — a `0xc`-byte **position record** `{u16 col@+0, s16 row@+2, u32
color@+4, u8 linebreak@+8, u8 wraptype@+9}` per glyph, parallel to a `0x24`-byte
glyph-bytes record:

1. **substitution** (gated on `node+0x164 != 0`, a key→value table; **empty for
   the English tooltips** → skipped, text passes through);
2. **`FUN_0040f040` parse** — split the string into glyph records, folding the
   engine escapes: **`%n`** sets the next glyph's `linebreak` flag (a forced row
   break), **`%m<digits>%`** sets a per-glyph colour, **`%w`** a wrap hint; an
   unknown `%X` drops both bytes;
3. **`FUN_0040e5e0` justify** — greedy word-wrap assigning each glyph a
   `(col,row)`.  A **word** is classified by its lead byte (`sVar3`): **1** =
   alpha run `[A-Za-z']+`, **2** = digit run `[0-9.,]+`, **3** = SJIS lead
   (kinsoku rules over the `DAT_008548xx` 2-byte punctuation table), **0** = a
   lone other glyph.  An alpha/digit word also absorbs **one** trailing
   `{space ! , - . ; ?}` / space.  The row width accumulator `uVar13` and the
   wrap test `(word_w + uVar13) > param_1` break to a new row when the next word
   would overflow the configured **width = `param_1`** (the `FUN_0040dee0` ctor
   arg `0x44` = **68 glyph-columns** for these menus); forced `%n` breaks also
   bump the row;
4. **`FUN_004031c0` commit** copies the wrapped bytes into the renderer's
   `0x24`-byte records.

The node's text origin is the box inset: tooltip box `(32,392)` + `FUN_0040dee0`
insets `(40,24)` → first glyph at **(72,416)**, rows step by the font line height
**28**, drawn with the SAME monospace Courier-New-7×18 + 2-copy drop shadow +
colours (text `0x3e537d`, shadow `0xa8b9cc`) as the menu grid.  Verified bit-exact
against the captured golden: the difficulty-row tooltip wraps **65 / 52** glyphs
across y=416/444 — the break is the width-68 word-wrap (the source string has no
`%n`), reproduced exactly by the port (`src/glyph_wrap.c`; `differ_px`: **0
text-colored pixels** in the tooltip region differ).  The SJIS kinsoku path
(`sVar3==3`) is deferred in the port — English never reaches it.

## 71. The option PICKER submenu (FUN_00567ba0) is a nested modal value-grid; its build args are decompiler-lost and reconstructed, and a live golden is unreachable (the flip counter freezes in 0x565d10's modal pump)

Confirming (`0xc`) on a **kind-0 option row** of the new-game config menu (Game
Difficulty / Auto-guard) opens that option's **picker submenu** — `FUN_00567ba0`,
a nested 1-column grid of the option's value choices with its own `0x565d10` nav
loop.  It is a **blocking modal call** from the parent's run loop (564780.c:612):
the parent frame loop is suspended until the picker returns `0` (cancel) or `0xc`
(a value was committed → the parent sets `local_42c=1` → re-lays every option's
value cell, 564780.c:367-385).

**The picker's grid (567ba0.c:29-45, default arm):**
- `uVar2 = FUN_00568320(id, vals)` — the value-code list + count.  id 3
  (difficulty): `{10,20,30,40}` (4) or `{..,50}` (5) gated on the unlock flag
  `*(*DAT_008a6e80 + 0xaa4)`; id 4 (auto-guard): `{0,1}`.  `uVar2==0` → `return 0`.
- `FUN_00411940(this, 0x120,0x80,0x100, 0, 2)` — a value grid box at **(288,128)**
  width **256** (cf. the menu box's `(32,32)` w=400).
- per value: `FUN_00566a80(id,val)` (the value label) → `FUN_00412160(...)` (append).
- `FUN_00419900(0, current_value)` — **seek the cursor to the current value's row**
  (the picker opens on the active selection, not row 0).
- nav loop: `0xb` → `return 0` (cancel); `0xc` → `FUN_005657f0(...)` (write
  `settings[id]=selected_value`), `return 0xc`; `0xd` → re-iterate.

**Decompiler-lost args (reconstructed, documented in `src/newgame_picker.h`):**
Ghidra dropped the register/stack args of the picker's `__thiscall` calls
(`FUN_00412160` row kind, `FUN_00419900` seek, `FUN_005657f0` commit).  They are
rebuilt from the callees' own contracts: `FUN_00419900(field0,action)` seeks the
row whose `(kind,id)` match, so the seek is `(0, current_value)` over kind-0 value
rows; `FUN_005657f0(id,value)` writes `*(settings + 0xc + id*0x1c) = value`, so the
commit is `(option_id, selected_value)`.

**Verification limit (an OPEN gate):** entering the new-game scene, retail's Flip
counter **freezes** (the modal pump `0x565d10` doesn't advance the hooked DDraw
Present — see quirk #67 box-probe caveat), and BOTH the harness's frame capture
and its input injection are keyed on the Flip index.  So the open picker is
**unreachable** by the current harness: it can neither be driven to (inject confirm
inside the frozen-flip loop) nor captured by flip index.  Therefore the picker's
**render geometry (288,128 / 256) and the reconstructed args are NOT pixel-verified
against retail** — closing that gate needs a harness that drives/captures inside
the modal pump (hook `0x565d10`'s own present + feed its input directly).

The port models the picker as `src/newgame_picker.{c,h}` (pure: value list + build
+ seek + nav/commit/cancel, host-tested) wired into `newgame_drive` as a frame-
stepped modal SUBMODE (the equivalent of the blocking call): on a kind-0 confirm
the drive opens the picker and pumps input into it instead of the parent; on COMMIT
it calls `newgame_scene_set_option(id, chosen)` (the parent's value-refill).
Rendered port-side at (288,128) over the menu; **user-confirmed visually correct**
(open → nav → commit re-lays the parent's value cell, 1:Easy→2:Normal).

## 72. "Start Game" does NOT enter the cutscene on the next flip: FUN_00564160 runs a ≤20-frame fade-out of the new-game scene first (the box node's mode-1 closing alpha ramp)

When the new-game config menu commits **Start Game**, `FUN_00564780(0x24)` returns
0 and its caller `FUN_00564160` does NOT jump straight to the prologue cutscene
`0x56cd20`.  It first **clears the menu box node's `+0x50`** (564160.c:30,
`*(box+0x50)=0`) and runs a **fade-out loop** (564160.c:36-54):

```
FUN_00564690();                       // init the pace machine (step 0x10 ms)
while (true) {
    do { while (FUN_0055f550()==1) present; } while (slice != 2);  // 1 present/slice (lockstep)
    if (FUN_005642e0()==6 || ++n > 0x13) break;   // ≤ 0x13+1 = 20 iterations
    FUN_0056c930();                   // mode-1 CLOSING alpha ramp (field_50==0 ⇒ field_54 -= 0x28)
    for each child: FUN_0043c2e0();   // per-entry animation
}
0x56cd20(...);                        // THEN the cutscene
```

So between the Start commit and `prologue_enter` retail spends **exactly ~20
presented flips** (measured under `--lockstep`: confirm@795 → prologue_enter@815).
`FUN_005642e0` returns `6` (early break) only if it finds an **abort event** (id
`0x22`) within the fade — the Start path never aborts, so the full 20 frames run.
With `0x56c930`'s mode-1 close stepping `field_54` down by `0x28` (40) per frame,
20 frames take the box alpha 1000→200 (not to 0); the screen finishes black because
the cutscene `0x56cd20` opens on a black background, not because the box fully fades.

**TAS consequence (was open thread #1 in tas-harness.md):** a port that enters the
cutscene 1 flip after the commit reaches `prologue_enter` ~14-20 flips earlier than
retail, and the cutscene **fade-in** does not align at a single anchor offset
(residuals 246–662 px = one fade step at ckpt 47).  Porting the loop's TIMING +
alpha-ramp state (newgame_drive's fade-out submode, NEWGAME_FADEOUT_FRAMES=20)
makes the port spend the same ~20 flips, and the cutscene fade-in then diffs
`differ_px=0` at a constant offset (verified: 63/64 dense gem-rise frames bit-exact,
the only residual being the pre-existing tick-0 entry frame).  The fade-out frames
themselves are NOT yet bit-exact in the port — the per-frame fade *render* (the box-
panel alpha blit, `0x48cf80`'s alpha arm via `0x5bd550`, + the GDI menu-text fade)
is the deferred box-alpha arm; the port re-renders the menu opaque during the fade.
That render is a separate open item; this quirk closed the TIMING gap.

## 73. The in-game camera IS the view object — `*(room_state+0x104c)`, a 0x78-byte struct with a fixed 640×480 viewport (`+0x64=64000`, `+0x68=48000`); the opening-town intro holds an establishing shot ~83 flips, then scripted-pans left

The render camera and the "view object" `FUN_00490f30`/`FUN_0048eac0` project
through are the **same 0x78-byte struct**: `view = *(room_state + 0x104c)`
(`room_state = DAT_008a9b50`), allocated as `operator_new(0x78)` by the
room-state ctor `FUN_004017d0:187` (byte 0x104c = dword index 0x413).  Its
room-entry init is `FUN_00586010:854-872`:

```
view[0]/[1] = dim0*0xc80 / dim1*0xc80    (map pixel extent)
view+0x5c = view+0x60 = view+0x74 = 0    (scroll origin / shear, zeroed)
view+0x64 = 64000   view+0x68 = 48000    (viewport = 640*100 / 480*100, FIXED)
FUN_00587d30(view+9) / (view+0xf)        (zero the +0x24 / +0x3c sub-blocks,
                                          which hold +0x34 / +0x4c)
```

So the viewport is a hard 640×480 (in the engine's ×100 fixed point) and the
origin starts at (0,0).  **Live ground truth (`--seed-pin --lockstep`, two runs):**
on the opening town (map 0x3f2, room 210110) the engine then **snaps** the origin
to the entry spawn — `view+0x60 = 128000` (40 cells), `view+0x5c = 12800`
(4 cells) — **by flip 1093, and HOLDS it stable ~83 flips through ~1176** (the
town first renders ~flip 1150, inside this hold).  After ~1176 it runs a
**scripted leftward pan** (`view+0x60` decreasing, easing up to ≈ −300/flip),
while `view+0x5c` (y) stays fixed at 12800 and `+0x34`/`+0x4c`/`+0x74` stay 0.

**TAS/parity consequence:** the opening town's *first* rendered frame uses a
determinate camera (window cols 39-60 / rows 3-18 of the 88×19 grid), so the
static backdrop is comparable without porting the dynamic scroll.  The pan-onset
flip jitters a few flips run-to-run (the R3 render-pace phase pillar) — anchor on
`game_enter`, do not compare the pan by raw flip index.  (Probe method: the
field-spec `src:"chain"` global-deref `*(*(0x8a9b50)+0x104c)+off`, the `cam_*`
fields in `tools/flow/retail_fields.json`; writeup `in-game-intro.md` "The
camera/view object".)

## 74. The opening-town establishing shot is LETTERBOXED — solid-black bars over the top 64 rows (0-63) and bottom 64 rows (416-479), leaving a 640×352 cinematic window

During the intro establishing shot (the scripted leftward pan, map 0x3f2 / room
210110), retail draws **opaque black bars** across the full width: **rows 0-63
at the top and rows 416-479 at the bottom** (`(0,0,0)`, full 640px wide,
verified across pan flips 1617-1780 under `--seed-pin --lockstep`).  The visible
scene is the central **640×352** band (rows 64-415).  The bars are **stable**
(same extent every frame) through the pan — a fixed cinematic frame, not an
animating iris.  This is the "dark top" the user noticed in the establishing
frame (there is a matching *bottom* bar too); it is **scene-scoped** — absent
from settled gameplay — so it is a per-scene CINEMATIC overlay tied to the intro.

**The producer (proven, ckpt 75 — NOT the `0x5a00c0` overlay as first guessed):**
the per-frame world driver `FUN_0048c150:124-162`, immediately after the backdrop
present pass (`0x48eac0`).  Two grid-fill loops tile a single 64×4 opaque cel
(main sprite-pool slot 41 = PE resource **`0x583`**, registered by
`ar_register_main_sprites`) across the full screen width — the BOTTOM bar first
(`in_ECX+0x44` rows, ret `0x48c48a`, dy 416-476) then the TOP bar (`in_ECX+0x48`
rows, ret `0x48c4fe`, dy 0-60).  Each bar's height is rounded up to a multiple of
4 (the cel height) and tiled at 64px column pitch (10 columns, dx 0-576); the
inner column loop runs while `(dx+0x80) < 0x281`.  Both bar-height fields are 64
for the opening town.  They live on the scene-controller object (`in_ECX`) and are
written by the (unported) `0x5a00c0` cutscene script — the same source as the
camera-pan trigger.  Verified bit-exact against the retail blit trace
(`/tmp/blit_town_retail`, flip 1500: 160 bottom-bar + 160 top-bar `blt_onto`
calls of res `0x583`).

**TAS/parity consequence:** a flip-anchored full-frame diff of the establishing
shot will show the top/bottom 64px as a solid difference until the letterbox is
ported (the backdrop *inside* the window is otherwise pixel-1:1 — verified ckpt
70b by matching `cam_x60` and diffing: the buildings/walls/sky/mountains are
Δ0 except the banner/NPCs/foreground-tree layers).  Probe: capture retail with
`--capture-frames` under `--no-turbo --seed-pin --lockstep`, scan each row for
`(0,0,0)` across the width.  Writeup `in-game-intro.md` "The pan CADENCE +
TRIGGER measured" → the diff verification.

## 75. The in-game frame is a WALL-CLOCK GetTickCount limiter that presents a VARIABLE number of Flips per sim tick — so the Flip index is NON-DETERMINISTIC; the sim-tick index is the only deterministic frame of reference

The in-game scene driver `FUN_00439690` runs ONE logical sim tick per outer
iteration: it renders + **Flips repeatedly inside a GetTickCount-gated frame
limiter** (`439690:776-859`, a 3-state machine with a 16 ms quantum
`local_270=0x10`, re-entered each tick via the `switchD_0043b615_caseD_5`
label so the state persists), then steps the camera easer `FUN_0043d1d0`
**exactly once** (`:1123`).  The limiter presents the *same* frame (camera is
constant within a tick) 1-or-more times until enough wall-clock time has
accrued, then the sim advances.  So **the present/Flip rate is decoupled from
the sim rate** (≈2 Flips per sim tick on average, ~31 Hz sim / ~61 Hz present).

**Measured (2026-06-06, `--seed-pin --lockstep --no-turbo`, easer + Flip
`0x5b8fc0` hooked, contiguous flip whitelist 1600-1720):** two **identical**
retail runs DIVERGE when indexed by Flip — first cam step at flip 1619 vs 1616;
plateau (a 4-Flip-long sim-tick) count and location differ (1 plateau at
1699-1703 in one run vs 4 plateaus at 1616/1674/1675/1702 in the other);
**57 of 121 common flips disagree** on `cam_x60` (up to 3 px).  `--lockstep
-epsilon-ms 0` is WORSE (95/111 disagree), so the non-determinism is intrinsic
to the wall-clock limiter, not just the lockstep epsilon creep.  **Indexed by
sim tick (the Nth easer `0x43d1d0` call) the two runs are BIT-IDENTICAL** — the
camera sequence 128000, 127990, 127970, … (vel ramp −10,−20,…,−300) is a pure
deterministic function of the tick number.

**TAS/parity consequence (the methodology pillar):** never anchor a port↔retail
(or even retail↔retail) diff on the **Flip index** — it wanders run-to-run by
several frames / px.  Anchor on the **sim tick** (easer-call index, equivalently
`cam_x60` during the monotonic pan).  A "few-px offset on the whole foreground
while the background is Δ0" is the signature of Flip-misalignment, NOT a
placement bug (the 0.5×/0.25× parallax hides the same camera error that the 1×
foreground exposes).  When a residual wanders and no anchor fixes it,
investigate the timestep determinism FIRST.  Writeup `in-game-intro.md`
"Timestep determinism".

### #75 addendum — the non-determinism is NOT harness-tunable; per-subsystem anchoring is required (2026-06-06)

Follow-up experiments narrowing the cause:
- **GetTickCount is the engine's ONLY clock** — no `timeGetTime` /
  `QueryPerformanceCounter` / `rdtsc` anywhere in the decompile.  So the limiter's
  variability is not an un-virtualized time source; lockstep's virtual GetTickCount
  (16 ms/Flip, main-thread) is the clock it reads.
- **No lockstep setting removes the jitter.**  `--lockstep-epsilon-ms 0` →
  95/111 flips disagree (worse).  `--lockstep-step-ms 100` → still ~2 flips/tick
  with a 1..5 jitter and two runs' flips-per-tick distributions differ
  ({5:1,2:61,3:1,1:1} vs {4:2,1:2,5:1,2:58}).  So flip-level determinism is not
  reachable by config — the per-tick Flip count is set by the limiter's
  interaction with the OS message pump (`FUN_005b1030`), not the clock alone.
- **`--turbo` is unusable in-game:** plain turbo freezes the sim (GetTickCount
  doesn't advance → the pacer budget never refills, the FSM + pump stall — the
  classic "splash doesn't animate under turbo", quirk #29).  `--turbo --lockstep`
  is not faster (turbo_ticks=0) and the (no-turbo-timed) input trace misses, so
  it never reaches in-game.  Determinism must come from the SIM-TICK anchor, not
  from a faster clock.
- **Each sim SUBSYSTEM has its own clock and must be anchored separately.** The
  camera easer is sim-tick-deterministic (game_enter-anchored).  The **NPC/actor
  animation is on a DIFFERENT clock** — matched two runs by the deterministic
  sim-tick (54 ticks, camera Δ0) and the actor band still diffs ~6.7k px.  So the
  actor anim reads a counter (global frame tick or a spawn-time RNG phase) that is
  NOT the camera sim-tick and is non-deterministic run-to-run.  Finding + pinning
  it (à la the RNG seed pin) is the next determinism chip — it lives in the
  unported actor/entity system (`0x491ae0` reads the frame; the advance is in the
  per-tick actor update).  **CONFIRMED per-tick, not per-Flip:** within any single
  sim tick (its 2-3 duplicate Flips) the actor-band pixels are IDENTICAL
  (intra-tick diff 0) — so the actor anim is a per-tick clock and is **pinnable**
  at an anchor (camera/RNG style), NOT tangled in the non-deterministic flip rate.
  Plan: RE the actor anim cycle, then pin its counter for determinism.

Practical rule until then: **diff one frame per sim tick** (dedup the multi-Flip
presents), match camera/backdrop on the sim tick, and treat the actor layer as a
separate not-yet-pinned subsystem.

### #76 — the actor animation frame is a pure per-sim-tick STEPPER (rides the camera clock; no separate counter) (2026-06-06)

RE'ing the actor anim cycle (the #75-addendum "next chip") **refines** that
addendum's guess.  The animation frame does NOT read "a global frame tick or a
spawn-time RNG phase that is not the camera sim-tick" — it is advanced by a small
inline stepper that reads ONLY the clip's own duration/count and the per-actor
timer.

**The call chain (per SIM-TICK, two-witness from the decompile):**
- In-game loop `FUN_00439690:1108` calls `FUN_0046cd70(1)` once per tick (when
  `*(param+0x1c)==0`).  This is the actor-UPDATE master driver — distinct from the
  render/emit pass `FUN_0048c150`.
- `0x46cd70` walks the actor pools off `DAT_008a9b50` (active = `actor+0x1d0!=0`);
  for the main band (`+0x11e0`, 128 slots) it calls `FUN_0054f980(actor+0x40,
  actor+0x40, 0, 0)` for the primary render-state entry (and `(entry-0x294, entry,
  1, idx)` for each kinematic sub-entry).
- `0x54f980` (the per-actor behaviour dispatch on `actor+0x1d4`) runs, in EVERY
  animating case, the byte-identical inline frame-stepper on the render-state's
  anim fields:

  ```
  seq = rstate[+0x6c];                              // current clip ptr
  if (seq && (++rstate[+0x70] >= seq[+0x44])) {     // timer++ >= duration
      rstate[+0x72]++;  rstate[+0x70] = 0;          // frame++, reset timer
      if (rstate[+0x72] >= seq[+0x42]) {            // past the last frame
          if (seq[+0x48] == 0) rstate[+0x72] = seq[+0x152];        // loop -> loop_to
          else { rstate[+0x70]=1; rstate[+0x74]=1; rstate[+0x72]=seq[+0x42]-1; } // one-shot hold
      }
  }
  ```

  The clip descriptor (`seq`) is a fixed 0x154-byte 32-frame clip: count@`+0x42`,
  duration@`+0x44`, one-shot@`+0x48`, loop-to@`+0x152`, base sprite@`+0x00`,
  per-frame sprite-delta@`+0x02`, per-frame x/y offset@`+0x50`/`+0xd0` (the last
  three confirmed by the renderer `FUN_00491ae0` case 0x1872d).  The clip is
  (re)assigned only on a STATE CHANGE (`FUN_0040afe0`/`FUN_0041e600`), which resets
  timer/frame/done — and only when the clip pointer actually changes, so
  re-asserting the same state lets the cycle keep running.

**Consequence — the frame counter needs NO separate pin.**  `rstate[+0x70]/[+0x72]`
is a pure function of *(sim-ticks since the clip was set)* — it reads no
GetTickCount, no Flip index, no RNG.  So it is already deterministic under the
**same `g_sim_tick` anchor** the camera uses (game_enter scene-load reset).  This
is the per-subsystem anchoring the #75 decision called for: the actor-anim
subsystem anchors on the existing sim-tick clock; there is no new counter to find.
Ported (host-tested bit-exact): `src/anim_clip.c` `anim_clip_advance` +
`anim_state_set`.

**So what was the #75 ~6.7k-px actor-band residual?**  Since the frame-stepper is
sim-tick-deterministic, a divergence between two seed-pinned, sim-tick-matched
runs cannot be the frame *within* a clip — it must be a DIFFERENT pillar: the
RNG-driven BEHAVIOUR (which clip is playing / the actor's position).  `0x54f980`'s
idle/wander cases draw the LCG `FUN_005bf505` for random wait timers and spawn
offsets (e.g. case 0x11365/0x1872d pick a random `+0x5c` wait before the next
state), and the clip-SET timing is downstream of those draws.  If the actor RNG
consumption desyncs run-to-run, the actor STATE (not the intra-clip frame) drifts.
**To confirm:** live-capture `a0_clip`/`a0_frame` (now annotated in
`retail_fields.json` for `0x54f980`) across two seed-pinned sim-tick-matched runs —
expect `a0_frame` to match at equal sim-tick while `a0_clip`/position diverges,
pinning the residual to the RNG/behaviour pillar (anchored separately, à la the
RNG seed pin).  **CONFIRMED — see #77** (the live experiment; the mechanism turned
out to be deeper than "actor RNG desyncs": the *shared* LCG stream phase is itself
non-deterministic run-to-run despite the seed pin).

### #77 — the shared LCG stream PHASE is non-deterministic run-to-run even under `--seed-pin` (a per-flip consumer × the non-deterministic flip rate desyncs `DAT_008a4f94`) → RNG-driven subsystems need a per-subsystem RNG anchor, not just the sim-tick (2026-06-06, ckpt 73)

The live experiment the #76 "To confirm" called for.  Drove retail **twice**,
`--seed-pin --lockstep --no-turbo`, the same in-game input trace, hooked the
per-sim-tick actor-update boundary `FUN_0046cd70` and snapshotted the LCG state
word **`DAT_008a4f94`** there (field `rng`, tagged with the deterministic
`g_sim_tick`, reset at `game_enter`).  8644 in-game sim-ticks common to both runs.

**Result: `rng` matches on 0 of 8643 sim-ticks** — the shared LCG stream is
at a *different* state at every single in-game tick, even though the seed was
pinned to the same value at boot and the sim-tick index is the deterministic
frame-of-reference (quirk #75).  (The actor anim fields `a0_clip`/`a0_frame` did
match 8643/8643, but **trivially** — actor slot 0 of the main band `+0x11e0` was
inert the whole run, `clip=0 frame=0`; that only shows an inert actor stays
identically inert, not that the stepper is deterministic for an animating actor.
The `rng` divergence is the real signal.)

**The mechanism — proven at the scene anchors, not just inferred.**  The TAS
anchors carry the LCG state at entry:
- `newgame_enter`: run A flip **751** rng `0x6a239b8d` · run B flip **750** rng `0x6a239c54`
- `prologue_enter`: run A flip **946** rng `0x84654e6f` · run B flip **946** rng `0xa79a2d6e`
- `game_enter`: run A flip **1432** rng `0x84654e6f` · run B flip **1434** rng `0xa79a2d6e`

The decisive pair is **`prologue_enter`: both runs are on the IDENTICAL flip 946,
yet the LCG state differs** (`0x84654e6f` vs `0xa79a2d6e`).  So the desync is not
merely "the two runs reached the anchor at different flip counts" — at the *same*
flip the engine has drawn a *different number* of RNG values.  Some consumer draws
the LCG at a rate that is not locked to the flip or the sim-tick (the title/menu
sparkle and per-frame effects draw per *present*; the present/Flip count per sim
tick is itself non-deterministic, quirk #75).  Once the stream phase diverges it
never re-converges, so every downstream RNG-driven subsystem inherits a
non-deterministic stream.

**Consequence (closes the #75-addendum / #76 OPEN, refines the fix).**  The actor
BEHAVIOUR dispatch `FUN_0054f980` draws this exact LCG (`FUN_005bf505`) dozens of
times per tick for idle-wait timers, the idle→wander branch pick, and wander
move-offsets (static two-witness: ~40 call sites; e.g. behaviour `0x11365` draws a
`+0x5c` wait `≈ rand·300/0x8000`, a branch selector, then a move offset `≈
rand·1000/0x8000 − 500` into `FUN_00450ef0`).  Feeding a divergent stream into
those draws makes the actors choose different waits / directions / positions
run-to-run → that **is** the #75-addendum ~6.7k-px actor-band residual.  It is the
RNG pillar (parity-model pillar 3), and crucially it is **NOT closable by the
camera's `g_sim_tick` anchor** (which works only because the camera reads no RNG).
A subsystem that reads RNG needs its own **RNG anchor**: snapshot/restore
`DAT_008a4f94` at the `game_enter` sim-tick (or re-seed the actor RNG per tick) on
*both* sides so the per-tick actor draws are reproducible — the per-subsystem
anchoring the #75 decision called for, now shown to be mandatory (not optional) for
the actor layer.  For port↔retail parity the bar is therefore "data-1:1 given a
matched RNG state," compared under a pinned actor-RNG anchor — retail-vs-retail
itself is not observed-1:1 in this band.

Reproduce: `tools/run-retail.sh --no-turbo --hide-window --seed-pin --lockstep
--input-trace tests/scenarios/in-game-intro/trace-retail.jsonl --call-trace
--field-spec-only` ×2 into two run dirs, then `tools/rng_tick_diff.py runA runB`
(the `rng` field is on `0x46cd70` in `tools/flow/retail_fields.json`).

### #78 — the opening town's "NPCs" are 32 STATIC scenery actors + 1 animated; the main actor band renders 32/33 via the renderer's DEFAULT arm (2026-06-07, ckpt 76)

> **CORRECTED by #80 (ckpt 79):** the live `+0x48`-sprite-table capture shows
> only **6 of the 33** main-band actors actually DRAW (3 villager codes + the 1
> animated protagonist); the other **27 are invisible** collision/trigger volumes
> (all-zero sprite table → the renderer's `bank==0 => skip`).  "32 static scenery
> actors" overstates it — they are 32 character-band *entities*, mostly invisible.

The in-game world has **six actor-pool bands** off the room-state god-object
`DAT_008a9b50`, each walked by the per-frame render driver `FUN_0048c150`
(free-roam branch) and the per-sim-tick update driver `FUN_0046cd70`; a slot is
live when `actor+0x1d0 != 0`.  The **MAIN band is `+0x11e0` (0x80 = 128 slots)**,
rendered by `FUN_00491ae0` and updated by `FUN_0054f980`.  (The others: `+0x1160`
0x20 → `0x493ba0`; `+0x1060` 0x40 → `0x4937c0`/`0x4710c0`; `+0x13e0` 0x400 →
`0x493480`; `+0x23e0` 0x60 → `0x492fc0`; `+0x2560` 0x80 → `0x493230`.)

Live trace of the town hold (retail flip 1500, `--seed-pin --lockstep`):
**33 active main-band actors.**  **32 are STATIC** (render-state `+0x6c` clip == 0,
frame 0 — fixed scenery/villager sprites); **exactly ONE is animated** (`+0x1d4` =
`0x1872d`, clip set, the protagonist/key NPC).  The behaviour code `+0x1d4`
(0x112e6 ×10, 0x111d6 ×7, 0x1129e, the 0x1136x run, …) is the dispatch key of BOTH
`0x491ae0` (render) and `0x54f980` (update/AI) — but **for 32/33 codes it is NOT an
explicit case in `0x491ae0`'s switch**, so they fall through to the **default arm**
(`caseD_11257` → `FUN_0044d160` → emit one node).  Net: the behaviour code selects
the actor's *AI/motion* (in `0x54f980`), while **rendering is code-agnostic for
static actors** — one function (`FUN_0044d160`) draws nearly the whole town
population.  Each actor's appearance is its **per-direction sprite table** at
`actor+0x48` (stride 0x14: bank/frame_base/x_off/y_off), indexed by `actor+0xe8`
(dir); the node is emitted (`FUN_00492670`) into the `view+0x54` draw_pool as
**mode 0 (keyed) / 1 (alpha)** — the present-pass actor modes.  Render output banks:
res `0x403`/`0x426` (villagers) + `0x459`/`0x462`/`0x46a`/`0x47b`/`0x481`/… (the
ckpt-75 render_diff residual's named NPC banks).

The behaviour codes are **never assigned as literals** in the decompile because
they are not constants — they are read from the room's map resource (see #79).
(The 8 PARTY actors are a separate set: `FUN_00560e60`-reset at `0x59f578` inside
`0x59f2c0`, stored at `map+0x4030`.)  Consequence for the port: the render side
(`FUN_0044d160` + `0x492670` + present modes 0/1) is small + tractable and renders
the whole static town; the spawn (band population) is RE'd in #79.
Tool: the `thischain` field source + the `0x491ae0` annotation in
`tools/flow/retail_fields.json`; `findings/in-game-intro.md` "The town ACTORS".

### #79 — the room object/actor spawn: a type-RANGE dispatch over the map's object layers, into four pre-allocated bands (2026-06-07, ckpt 78)

> **CORRECTION (ckpt 79, see #80):** the closing paragraph's claim that
> `FUN_00426620` "installs the sprite from a per-type def table `type*0x80 +
> 0x21c04`" is **wrong** — that formula is **cell-indexed** (`*(grid+0x1048)` at
> `(cell_x*0x80 + 0x21c04 + cell_y)*0xc`) and writes the actor's **collision/region
> flags** (`+0x288/+0x28c`), NOT a sprite.  `FUN_00426620` in fact **ZEROES** the
> `+0x48` sprite table; the table is filled **lazily** by the state machine
> (`FUN_0040afe0`/`FUN_0041e600`) — see #80.  The "appearance keyed by type"
> *intent* stands; the *mechanism* was misattributed.

A room's actors/props/effects are **placed by the map resource, not by code**.  The
room-object pass **`FUN_0058d460`** (called from `FUN_00586010:698`, right after the
map is parsed + the tiles decoded) walks the map's **object-placement layers** — the
`count` `0x3c`-byte layer headers at `mapobj+0x38` (DATA 1022 has **86**).  Each
header IS an object placement: `+0x04` x, `+0x08` y (×100 → world), **`+0x10` the
type code**, `+0x18` a u16 sub-type.  Each object is dispatched **by the integer
RANGE of its type code** into one of four actor-pool bands off `DAT_008a9b50`, each
band a fixed pool pre-allocated empty by `FUN_00586010:476-506`
(`FUN_0058cf60(0x40)`); the pass scans the band for a free slot (`+0x1d0==0`) and
aborts with a named `"<kind> Object Count Over"` debug string if the band is full:

| type-code range | kind | band | spawn fn |
|-----------------|------|------|----------|
| 50000–59999 | EFFECT | `+0x1160` | `FUN_0041f200` |
| 60000–69999 | STRUCTURE | `+0x2560` | `FUN_00438a60` |
| **70000–79999** | **CHARACTER** | **`+0x11e0`** | **`FUN_00431e30`** |
| 80000–89999 | DEVICE | `+0x13e0` | `FUN_00557550` |

The **CHARACTER** band (`+0x11e0`) is the entity band `FUN_00491ae0` renders (#78);
for the opening town it holds static **props** + invisible volumes + the one
animated protagonist — NOT townsperson-NPCs (#80).  The character activator
**`FUN_00431e30`** (`__thiscall`, ECX = the free slot) is a per-type `switch` that
sets `actor+0x1d0=1` (active), **`actor+0x1d4 = type`** (so the placement type code
becomes the behaviour code verbatim), `actor+0xfc=9` (draw layer), `actor+0xe8=0`
(dir), **ZEROES the `+0x48` sprite table**, and stores the world (x,y).  Its
per-type helper `FUN_00426620` fills the **collision/region** flags (`+0x288/+0x28c`
via the cell-indexed `*(grid+0x1048)` lookup at `(cell_x*0x80 + 0x21c04 + cell_y)*0xc`
— this is what the original draft misnamed a "sprite def table").  The **sprite**
table `+0x48` is filled LAZILY later (`FUN_0040afe0`/`FUN_0041e600`, #80) — so an
actor's **appearance is still keyed by its type code**, just not here, and not from
the map record (the layer sub-arrays are ~empty for the town props).  For DATA 1022
the object layers
decode to **15 effects + 39 structures + 32 characters + 0 devices = 86**, and the
32 character codes + multiplicities match the live actor census exactly (proof:
`docs/proofs/map-object-layer-format.md`; `tools/extract/map_data.py … --objects`).

### #80 — the town CHARACTER band is MOSTLY INVISIBLE (only 3 of 13 codes draw); the `+0x48` sprite table is filled LAZILY (not by the spawn), keyed by type (2026-06-07, ckpt 79)

A live `+0x48`-sprite-table capture of every active `+0x11e0` main-band actor at
the town hold (retail flip 1480/1500/1520, `--seed-pin --lockstep --no-turbo`;
hooked `FUN_00491ae0`, `__thiscall` ECX = actor, reading its `+0x48` table per the
field spec) corrects #78 + #79:

- **Only 6 of the 33 active main-band actors actually DRAW.**  The renderer
  (`FUN_0044d160`) reads the per-direction sprite row at `actor + 0x48 + dir*0x14`
  and returns 0 (draws nothing) when its `+0x00` **bank is 0**.  Capture: **27 of
  the 33 actors have an ALL-ZERO `+0x48` table** in every direction — they are
  invisible **collision / trigger / spawn volumes** (the `0x111d6`/`0x112e6`/… codes
  whose `FUN_00431e30` arms set up a physics/kinematic body, not a sprite).  Only
  these draw (all `dir==0`, `clip==0` = static, `skip==0`):

  These are static **PROPS, not people-NPCs** — bank `0x16c` (res `0x403`) is the
  town-OBJECTS sheet (USER-confirmed against retail on the feed: the fountain
  `0x112e5` + a barrel `0x1129e`; they render at the correct positions).  The only
  person in the band is the animated protagonist `0x1872d`.

  | code | n | bank | frame_base | draw layer | note |
  |------|--:|------|-----------:|-----------:|------|
  | `0x1129e` | 3 | `0x16c` | 1  | 9  | prop (a barrel), res `0x403` |
  | `0x1129f` | 1 | `0x16c` | 2  | 9  | prop |
  | `0x112e5` | 1 | `0x16c` | 36 | 10 | prop (the fountain), draw layer 10 not 9 |
  | `0x1872d` | 1 | `0x175` | 0  | 9  | **the arrival WAGON** (NOT a person — corrected by #81; clip `0x671c48`, `+0x2c`=0x63; **outside** the 70000 CHARACTER range — a SEPARATE cutscene spawn; the `0x491ae0` `0x1872d` multi-part arm) |

  So the town's mode-0 keyed-blit residual (#74/#75's 36 blits) is **5 static
  prop blits (bank `0x16c`) + the multi-part protagonist** (bank `0x175` +
  its body-part banks `0x426`/`0x459`/… — the bulk), NOT 32 visible scenery actors.

- **The `+0x48` table is filled LAZILY, not by the spawn.**  `FUN_00431e30`
  (via `FUN_00426620`) **zeroes** `+0x48`; yet at flip 1500 the 6 visible actors
  have a non-zero bank/frame there.  So the table is populated **after** the spawn,
  by the per-state animation set machinery (`FUN_0040afe0`/`FUN_0041e600`) reading
  a **type-keyed entity-def table** (the actual def table, distinct from the
  collision lookup #79 misnamed).  That def table is **not yet RE'd** — captured
  ground truth stands in for it (PORT-DEBT `actor-sprite-table`).

- **The props render at a DETERMINISTIC per-code offset from their map coords —
  NOT RNG.**  (Earlier draft wrongly called this RNG "wander".)  A prop's captured
  render-state pos differs from `map_x*100` by a fixed per-CODE delta — all three
  `0x1129e` share the *exact* same `+1800x/+1600y`, and the positions are identical
  across flips 1480/1500/1520 (static, not moving).  The clearly-visible fountain
  `0x112e5` has delta `+0/+0`, so it lands *exactly* at `map_x*100` (USER-confirmed
  it matches retail).  So the delta is a deterministic placement/anchor nuance (the
  spawn's `0x426620` alignment arm or the lazy fill — TBD), fully reproducible; the
  port spawns at `map_x*100` today (correct for the fountain; the `+1800/+1600`
  props are off-screen/edge at the hold, so their small delta is a refinement).

Field spec: `tools/flow/retail_fields.json` `0x491ae0` (the `row0_bf`/`d1_bf`..
`d7_bf`/`dir_e8`/… `thisderef` fields).  Port: `src/actor_spawn.c` (the spawn +
the visible-code stand-in map).  Writeup: `findings/in-game-intro.md` "The town
actor RENDER CENSUS".

### #81 — the town intro's `0x1872d` is the arrival WAGON (not "the protagonist"), spawned by the cutscene script `0x4d7d80`; the `+0x48` fill primitive is `0x426db0` (2026-06-07, ckpt 80)

The one drawing actor `0x80`-band code that is NOT a static prop, `0x1872d`, is
spawned and rendered by a path entirely separate from the map's CHARACTER objects:

- **Spawn = the per-room cutscene script `FUN_004d7d80`.**  It runs only when the
  area is `0xd2` (210) and `switch`es on the room id (`**(DAT_008a9b50+0x1038)`);
  **`case 0x334be`** (= 210110, the town) is the intro script.  On its first step
  (gated on event flags `0x5f76805`/`0x606aa4f`) it calls
  **`FUN_00431d10(0, 0x1872d, anchor=0x65, x=0x3200, 0, 0)`** — the by-code
  `+0x11e0`-band spawn helper (free-slot scan; with a non-zero anchor it finds the
  active slot whose `+0x274` == the anchor and places the new actor RELATIVE to
  that actor's render-state pos) — and sets the camera hold to 128000
  (`in_ECX[0x11]=0x1f400`, the value the camera RE measured).  `0x431d10` calls
  `FUN_00431e30` (the big activator) with the code; its **case-`0x1872d`** arm sets
  layer 9, runs `FUN_0041ee60` to resolve the world pos, fills `in_ECX[0x11]`
  render-state sub-entries (`+0x2c`=99), installs the clip
  (render-state `+0x6c = &DAT_00671c48`), and installs the sprite via:
- **`FUN_00426db0(dir, bank, frame_base, b, x_off, mirror_x, y_off)`** — the
  per-direction sprite-row writer (the lazy `+0x48` fill #80 flagged as un-RE'd):
  writes `row+0x00=bank`, `+0x02=frame_base`, `+0x04=b`, `+0x08=mirror_x`,
  `+0x0c=x_off`, `+0x10=y_off` at `actor + 0x48 + dir*0x14`.  For `0x1872d` it is
  `FUN_00426db0(0, 0x175, 0, 1, 0, 0, 0)` → **row 0 only: bank `0x175`, frame_base 0**.
- **The asset is a covered WAGON, not a person.**  Bank `0x175` (res `0x3ec` —
  the port's render_id blit trace ground truth, ckpt 81; the ckpt-80 note of
  `0x058f` was unverified and matches no registered bank) decodes to a
  wagon/caravan sheet.  Proven port-side by a with-`0x1872d`
  vs without-`0x1872d` settled-frame diff (cam 12800), which isolates the exact
  `0x1872d` pixels as a wagon composite — and since bank `0x175` is the user's own
  decoded asset (identical both sides), this is ground truth.  The `0x491ae0`
  case-`0x1872d` arm draws it as a **3-cel composite tiled at a 128-px pitch**:
  **wagon-body-left (frame 0 @ x-256) | wagon-body (frame 1 @ x-128) | the HORSES
  (the clip-driven body cel @ x+0)**.  The body's clip is `&DAT_00671c48`
  (decoded: base_sprite 2, frame_count 4, frame_dur 18, looping, frame_delta
  {0,1,2,3}) so the body cycles sprite frames **2..5** = the horses trotting.  So
  #80's "the one PERSON / the protagonist" label for `0x1872d` is **corrected: it
  is the intro arrival CARRIAGE** (USER-confirmed "matches retail").  (Its siblings
  `0x1872e`/`0x1872f`/`0x18730`, spawned by `0x539e80`/`0x5034b0`/`0x431e30`, are
  the rest of the arrival set — likely the characters; not yet rendered.)

Port: `src/actor_render.c` (`actor_render_protagonist`), `src/actor_spawn.c`
(`actor_spawn_protagonist`).  Writeup: `findings/in-game-intro.md` "The 0x1872d
SPAWN + the arrival WAGON".

### #82 — `0x54f980`'s per-actor update splits into an UNCONDITIONAL anim stepper + a GATED behaviour; the wagon's horses always idle-animate, its wander is RNG/cutscene-gated (2026-06-07, ckpt 81)

Reading the case-`0x1872d` arm of the per-actor update `FUN_0054f980` (`:911-970`,
called once per sim-tick by `0x46cd70` for each active `+0x11e0` actor) shows the
two halves are cleanly separable — which is *why* the horses' idle animation can be
ported now while the RNG layer stays deferred:

- **Half 1, the frame-stepper (`:911-928`) runs UNCONDITIONALLY** — gated only on
  `render-state +0x6c` (the clip) being non-zero.  It is the byte-identical
  `timer++ / dur-gate / frame++ / loop-or-hold` idiom of quirk #76 (port:
  `anim_clip_advance`).  No GetTickCount / Flip / RNG → a pure function of
  (sim-ticks since clip-set).  So the wagon's body cel **always cycles** sprite
  2..5 for as long as the actor is active — at the hold, during the pan, at the
  settled camera, regardless of input or RNG.  **USER-confirmed retail behaviour
  (ckpt 81): at the settled position the wagon is PARKED (stationary) and the
  horses just IDLE-animate — a subtle 4-frame loop (ear flicks), not locomotion.**
  So `WAGON_CLIP` is an idle cycle; the body-cel "trot" elsewhere in these notes is
  shorthand for this idle loop, not movement.  (Whether the caravan visibly ROLLS
  IN earlier in the intro is a separate question for the `0x4d7d80` cutscene — not
  this stepper, and not observed at the settled hold.)
- **Half 2, the behaviour (`:929-970`) is GATED then RNG-driven.**  It first
  `break`s out entirely if `param_3 != 0` (a kinematic sub-entry, not the primary)
  **or** `*(DAT_008a9b50+0x27a8) != 0` (a global "scene/cutscene busy" lock).
  Only past that gate does it draw the LCG `FUN_005bf505` for the idle-wait timer
  (`+0x5c`), the idle→wander branch pick, and the move direction — the
  non-deterministic motion deferred by #77 / ckpt 73.

So an actor's APPEARANCE-animation (clip stepper) and its AI/MOTION (behaviour)
are independent subsystems sharing one `0x54f980` call: the former is deterministic
and portable in isolation; the latter is the RNG layer.  The port drives only
half 1 (`actor_pool_update` → `actor_anim_advance`, once per sim-tick on the camera
cadence); LIVE-VERIFIED on the port blit trace — at the settled camera the wagon's
body cel (res `0x3ec`) steps 2→3→4→5→2 every 36 Flips (18 sim-ticks) while the two
fixed wagon cels stay frames 0/1.  Writeup: `findings/in-game-intro.md` "The horses
TROT — the per-tick anim wired".

### #83 — actor-CODE adjacency does NOT imply same-scene; the per-room SCRIPT handlers are area-gated on the live room id (2026-06-07, ckpt 82)

The town intro's scripted wagon is code `0x1872d` (100141).  The code-adjacent
`0x1872e`/`0x1872f`/`0x18730` (100142-100144) look like a "family" and `0x431e30`
has explicit activator arms for all four — but they are **spawned by DIFFERENT
scripts in DIFFERENT areas**, never in the town:

- The narrative scene SCRIPTS are a long sequential family
  (`0x4d7d80`/`0x5034b0`/`0x539e80`/… — dozens), each called every frame from the
  story-FSM `FUN_0040c380` (gated on the story-progress flag `FUN_0041e2f0(0x5f76805)`
  in `[1000, 0xb55)`).  A handler is a `switch` on the **live room id**
  `**(DAT_008a9b50+0x1038)` and does nothing unless the current room matches one of
  ITS cases — so a handler is inert in every room it doesn't own.
- The high digits of a room id ARE its area: town = area 210, room `0x334be`
  (210110).  `FUN_00539e80` owns area-410 rooms (`0x641fe`/…/`0x64280`) and spawns
  `0x1872e` in `0x64280` (410240); `FUN_005034b0` owns area-230 rooms
  (`0x382de`/…) and spawns `0x1872f` in `0x382de` (230110); `0x18730` is a child of
  CHARACTER `0x11350`, which is not one of the town's 32 map-object char codes.
- Cross-check on the spawn paths: all four codes are OUTSIDE the 70000-79999
  CHARACTER range, so the map-object layer pass `0x58d460`→`0x431e30` (which only
  walks 70000-range objects, #79) never makes any of them — they reach `0x431e30`
  ONLY via a script's `FUN_00431d10(code, …)` call.  The town script `0x4d7d80`
  (area-210 rooms) issues exactly one such call: the wagon `0x1872d`.

**Lesson for the RE loop:** to decide whether actor code X belongs to scene S,
find X's `FUN_00431d10(…,X,…)` call site and read the room-id `case` guarding it —
do NOT infer scene membership from code adjacency or from `0x431e30` having an arm
for it (every code in the game has an arm).  `findings/in-game-intro.md` "The
caravan 'siblings' … are OUT-OF-SCENE".

### #84 — the in-game scene's visible objects are FOUR map-object bands, each with its own per-frame renderer; STRUCTURE scenery is fully map-driven (pos = map×100, frame_base = map variant@+0x18) (2026-06-07, ckpt 83)

The per-frame world driver `FUN_0048c150` (free-roam branch, `in_ECX[7]==0`) walks
several actor-pool bands off `DAT_008a9b50`, each by a DEDICATED render/emit fn,
then one present `FUN_0048eac0` flushes the shared 27-layer draw_pool.  For the
opening town hold (cam 128000) the visible objects partition by the band's
type-RANGE (the #79 spawn dispatch):

| band | render fn | type range | role at the hold |
|---|---|---|---|
| `+0x11e0` | `0x491ae0` | 70000 CHARACTER | collision volumes (bank 0, invisible) + props (`0x16c`) + script wagon |
| `+0x2560` | `0x493230` | 60000 STRUCTURE | the **TREE** (`0xec55`→bank `0x15f`/res `0x481`), bg decorations (`0xec6a`→`0x16c`), fg hedges (`0xec60`→`0x164`/res `0x426`, layer 15) |
| `+0x1160` | `0x493ba0` | 50000 EFFECT | the **townsfolk** (multi-part chars; banks `0x8b`–`0x146`) |
| `+0x13e0` | `0x493480` | (script) | animated bank-`0x1aa` particles (res `0x408`, alpha — not in the keyed set) |

`0x493230` is a SINGLE-cel renderer (reads dir at `+0xe8`, sprite row at
`+0x48+dir*0x14`, render-state pos `+0x04`/`+0x08`, clip `+0x6c`; emits one cel via
`0x4917b0`).  `0x493ba0` is the multi-part character renderer (built on the ported
`0x44d160` descriptor + `0x492670`/`0x4917b0` emits, with shadow/color-split
layers).

**STRUCTURE is a pure function of DATA-1022:** the live render-state world pos =
the map record's `(x,y)`@+0x04/+0x08 ×100, and the sprite `frame_base` = the map
record's **variant @ +0x18** — verified cel-for-cel (tree {0,1}, hedge {0,1,4,5},
deco {16,18,20,21,24,26,28,32,33,35} all identical live-vs-map).  The code→bank
map is the activator's per-type def table (the lazy `+0x48` fill, #80):
`0xec55`→`0x15f`, `0xec60`→`0x164`, `0xec6a`→`0x16c`.  EFFECT townsfolk also map
1:1 by code/count but carry a deterministic spawn offset (≈+3000 x) from the
`0x41f200` activator.  Across the pre-pan hold the 16 standing townsfolk + 39
structure objects are FIXED (only the anim frame steps, #76); only `0xe29a` ×4
roam (RNG, refines #82 — the EFFECT band updates during the hold).  The "foreground
tree" is thus a STRUCTURE map-object, not a banner/`0x5a00c0` overlay/tile.
`findings/in-game-intro.md` "The establishing-hold cast is FOUR map-object bands".

### #85 — townsfolk FACING is a deterministic MAP field (not RNG); idle PHASE + fountain ARE RNG; the 8 rand draws in `0x41f200` are position-jitter + a particle sub-spawn (2026-06-07, ckpt 85)

Resolving the three ckpt-84 RNG residuals (facing / idle-phase / fountain) by RE +
a live census, the facing turns out to be RNG-FREE while the other two are genuine
LCG consumers — correcting the ckpt-84 guess that all three were RNG.

**FACING (the "flipped orientation") is the map sub-record field `puVar1[4]`.** The
room-object dispatcher `FUN_0058d460:96` computes the facing as
`cVar12 = (-(puVar1[4] != 0) & 2) + 1` → **1 (normal) or 3 (mirrored)**, where
`puVar1 = *(*(mapobj+0x3c) + i*0x10)` is the per-object sub-record (built by the
unported decoder `0x587e00`).  It forwards `cVar12` as **param_8** to BOTH the EFFECT
activator `0x41f200` (`:151`) and the CHARACTER activator `0x431e30` (`:227`);
`0x41f200:861` stores it at render-state `+0x2c` and passes it to every `0x426620`
sprite install.  The renderer `FUN_0044d160` mirrors only on `facing == 3`: it picks
the mirror cel `frame += flip` and reflects `off_x = mirror_x - off_x`, where
`flip = *(short*)(DAT_008a8440[bank])` — **`0x8a8440` is a pointer array** (confirmed
live: each cell derefs to a heap sprite-group descriptor) whose first short is the
group's **frames-per-direction** (read live for the town banks: 4 or 16).  So the
flip cel = `frame_base + frames_per_dir`.  No RNG anywhere on this path.

**IDLE PHASE is RNG.** `FUN_00426ec0` (the spawn phase-randomizer, called per actor
in the `0x41f200` chain) does, when the render-state has a clip (`+0x6c != 0`):
`+0x72 = (rand() * clip.frame_count@+0x42) >> 15` (a uniform start frame in
`[0, frame_count)`), then a 2nd `rand()` for the timer phase via `clip+0x44`.  The
live census confirms every townsperson runs the idle clip `0x6290e0` with a scattered
per-actor start frame.  So matching the idle phase 1:1 needs the **game_enter RNG
anchor** (snapshot/restore `DAT_008a4f94` both sides) + replaying the spawn draws in
order — it is NOT deterministic.

**The 8 `FUN_005bf505` calls in `0x41f200` are position-jitter + a particle
sub-spawn, NOT facing/phase.** Two (`:294`/`:301`) feed `FUN_00426e00` writing the
motion sub-struct `+0x58`/`+0x60`; five (`:326-334`) feed `FUN_00427b70` (the particle
sub-emitter).  Helper `0x427670` draws 20× (the fountain particle init).  These + the
per-tick `0x47b990`/`0x453960` are the FOUNTAIN SPRAY (band `+0x13e0`/`0x493480`),
also RNG.

Ground truth (live `0x493ba0` census, `--seed-pin --lockstep --no-turbo`, flips
1450-1600): of the 11 map townsfolk, **7 are facing 3** (`0xc3be`/`0xc3dd`/`0xc3e6`/
`0xc422`/`0xc42c`/`0xc441`/`0xc468`), 4 facing 1 (`0xc3f2`/`0xc404`/`0xc440`/`0xe2a5`);
flip (frames/dir) per bank read live from `DAT_008a8440`.  PORTED: facing + the flip
table (`actor_spawn.c` defs + `actor_spawn_effect_fill_flip_table`, wired in
`main.c`); the townsfolk now mirror RNG-free.  Idle-phase + fountain remain (need the
RNG anchor).  `findings/in-game-intro.md` "Townsfolk facing is a map field".

### #86 — the town SPAWN draws a fixed RNG burst of 19 EFFECT objects at the game_enter load frame; the re-pin point is the FIRST `0x41f200` (a pre-spawn `0x4c5e00` draw sits between game_enter and it) (2026-06-07, ckpt 86)

Ground truth from the seed-pinned `0x5bf505` flow-trace census (the new
`runs/rng-census-repin` capture, `--seed-pin --lockstep --no-turbo`).  At the
single town-LOAD frame (`game_enter`, flip 1419/1434 — it VARIES run-to-run, quirk
#77), the room object-population pass `0x58d460` dispatches the map's EFFECT objects
to `0x41f200` in map-layer order, drawing a deterministic **238-draw burst over
exactly 19 EFFECT objects** (the port renders only 11 standing townsfolk, but all 19
consume RNG — the 4 wandering `0xe29a` + 4 more script/particle effects draw too).

**The per-object draw pattern** (run-length, from the trace) is, in order:
`0x426fd0`×1 (the `+0xf4` field init, `0x41f200:237`) → `0x41f200`×7 (the prologue:
2 position-jitter `:294`/`:301` + 5 particle-param `:326-334`) → **optionally
`0x427670`×5** (the per-case particle init — fires for 4 of the 19, the shape-2
objects) → `0x426ec0`×2 (the idle anim PHASE: start frame `+0x72` + timer `+0x70`).
So an object is **10 draws** (shape-1, no `0x427670`) or **15 draws** (shape-2).  Two
objects carry an extra per-case one-off INSIDE the type switch (`0x431cb0`×1,
`0x427360`×1), and one fires the conditional `0x41f200:2849` draw (`0x425caa`).  The
totals are stable across runs: `0x41f200` 134, `0x426ec0` 38 (=19×2), `0x426fd0` 19,
`0x427670` 20 (=4×5) — the re-pin changes seed VALUES, not the draw COUNT/ORDER
(control flow is keyed on the object CODE, not the seed).

**The re-pin point is the first `0x41f200`, NOT the `game_enter` anchor.** A lone
pre-spawn draw `0x4c5e00`×1 (plus the engine's own `0x439690`/`0x5531b0`/… ticks)
fires BETWEEN the `game_enter` entry (`0x59f2c0`) and the first `0x41f200`, so pinning
`DAT_008a4f94` at `game_enter` would leave the spawn one draw out of phase vs a port
that replays only the `0x41f200` effect burst.  Verified live: at the first
`0x41f200` the natural seed was `0x71cc78f1` while `game_enter`'s was `0x46fe3f46`
(different → there ARE intervening draws).  The harness re-pins at `0x41f200` onEnter
(armed at `game_enter`); the port re-seeds at the top of `enter_game` (mirror — all
pre-effect-spawn code is RNG-free).  `findings/in-game-intro.md` "The town SPAWN RNG
anchor".

### #87 — the engine's PARTICLE subsystem: a 1024-slot `+0x13e0` DEVICE pool, round-robin alloc (`0x557370`), per-code config (`0x557550`) + per-tick physics (`0x46e510`), alpha-blit render (`0x493480` default arm); the fountain spray is emitter `0x112e5` → `0x18708` (2026-06-07, ckpt 88)

Read end-to-end from the decompile (live capture pending).  The visible particle
effects (fountain spray, leaves, combat hits, dust) are one subsystem distinct from the
actor bands:

- **Band.**  `DAT_008a9b50 + 0x13e0` is a **1024-slot** pool (`0x46cd70:103-112` walks it,
  `iVar10 = 0x400`, calling `0x46e510` per active slot).  Slots reuse the actor render-
  state shape (`+0x40`→record: `+4/+8` world x/y, `+0x18`/`+0x28` y/x velocity, `+0x2c`
  facing, `+0x58` sub-phase, `+0x5c` lifetime, `+0x6c/+0x70/+0x72/+0x74` clip/anim,
  `+0x1d0` active, `+0x1d4` code, `+0x280` age/priority).
- **Alloc** `0x557370`: round-robin to the first free slot (`+0x1d0==0`, cursor
  `*(mapctl+0xce) & 0x3ff`); on full, evict the oldest (lowest `+0x280`) below the
  caller's priority.  Position is parent-relative by anchor mode (1=center / 2=top /
  3=center-top / 4=center-bottom), then → `0x557550`.
- **Config** `0x557550` (a 21 KB per-code switch).  Each particle CODE installs its bank/
  frame (`0x426d70`), clip (`0x407b80`), optional launch-velocity scatter (`0x453960`, 2
  draws), and body (`0x426620`).  The fountain droplets are bank **`0x1aa`** (res `0x408`):
  `0x18708` frame 6 (main water), `0x18704` frame 8 (upward), `0x18707` frame 8, `0x18709`
  frame 0.  `0x186ca` is a sprite-less controller (timer `+0x96=0x3c`).
- **Per-tick** `0x46e510` (a 10.7 KB switch on `+0x1d4`): integrate `x += ±vel/100`,
  `y += vel_y/100`; age the y-velocity toward a clamp (gravity — `0x18708` +8000/tick→
  down, `0x18704` −500/tick→up); cycle the clip; fade via the alpha LUT `&DAT_008a9308`
  into `in_ECX+0xf4/+0xf8`; expire on lifetime or a collision-grid hit
  (`(x,y)/0xc80 → mapctl+0x21c04`).
- **Render** `0x493480` (the `+0x13e0` renderer, from `0x48c150`): the **default arm**
  (`:93-117`) is `0x44d160` describe → `0x4917b0` **ALPHA-blit** (clipped/translucent —
  NOT the keyed `0x5b9b70` opaque path; a new sink the port lacks).  The `0x186ca` arm
  is a separate horizontal cel-string renderer (the controller, not a particle).

**The fountain.**  The emitter is the fountain prop **`0x112e5`** (CHARACTER `+0x11e0`,
already spawned — quirk #80), whose per-tick behaviour `0x54f980:218` spawns one `0x18708`
droplet each primary sim-tick (2 RNG for spread + ~2 for sound).  The spray is therefore a
**continuous per-tick RNG consumer**, NOT gated by the scene-lock `+0x27a8` (so it runs
during the establishing hold).  Corrects the ckpt-84 census guess that the spray "lives in
`0x47b990`/`0x453960`" — `0x47b990` is the `+0x1160` behaviour/AI dispatcher (no fountain
code), `0x453960` is a generic 2-draw scatter helper.  `findings/in-game-intro.md` "The
FOUNTAIN SPRAY".

### #88 — particle render-state +0x2c (facing) is **1** for every particle (sky AND water) → x integrates `+= +vel_x/100` (no sign flip); the `0x112e2` sky emitter is an INVISIBLE trigger so its anchor (`0x557370` mode-1 = +0xc/2) is 0 (2026-06-07, ckpt 89)

Two retail ground-truth facts that pin particle placement (live-captured, `runs/sky-facing`
+ `runs/rng-census-repin`):

- **Facing.**  Every active `+0x13e0` particle has render-state **`+0x2c == 1`** (capture:
  34/34 `0x18704` + 63/63 `0x18708`).  `0x46e510`'s x-integration is
  `iVar = (+0x2c != 1) ? -0x51eb851f : +0x51eb851f; x += iVar*vel_x>>… (= ±vel_x/100)` — so
  with +0x2c==1 the sign is **+** (no flip).  Consequence: the sky particle's negative scatter
  vel_x makes it **drift LEFT** (world X extends LEFT of the emitter prop: retail
  `[50690..114356]` vs props `62800`/`113600`).  The fountain's 3-way cycle (left-strong/right/
  left-weak) is likewise relative to +vel_x/100 — a port that spawns facing 0 mirrors every
  particle's horizontal motion (invisible on the ~symmetric fountain spray, wrong for the sky).
- **Anchor (CORRECTED ckpt 107 — direct field-spec read at the `0x557370` call).**  Mode 1
  spawns at `parent.world_x + parent_render_state[+0xc]/2 + jitter` (decompile `0x557370:56-60`).
  The new `0x557370` field-spec (`runs/r7-anchor-retail`, `argfield` on param_3 = arg index 2)
  reads `+0xc/+0x10` directly at the call: the **fountain** prop (`0x112e5`) box = (6400,6400),
  the **sky** prop (`0x112e2`) box = (3200,3200).  This SUPERSEDES the earlier inferred values
  (fountain "+0xc≈2810", sky "+0xc==0"), which were not read off the formula's actual operand.
  **2× puzzle (OPEN):** a port|retail water-droplet blit match (tick 30, 27 droplets each, same
  cel/camera) pins the fountain's RENDERED anchor at **+1600 = +0xc/4**, not the decompile's
  +0xc/2 = +3200 — a factor of 2 whose root cause (a second halving in the `0x557550`/`0x426620`
  config path, or a doubled `+0xc` unit) is un-RE'd.  The sky read of +0xc==3200 (→ mode-1 would
  be +1600, not the 0 the port uses) is UNVALIDATED — the smoke is letterbox-occluded in the
  reveal window and was USER-1:1 at the settled town, so the port keeps sky anchor 0 pending a
  settled-town smoke render_diff (TODO sky-anchor).

- **Sky vs fountain particle systems** (both bank `0x1aa`, both render via the `0x493480`
  alpha arm): `0x18704` = **chimney SMOKE** (emitter `0x112e2`, layer 6, clip `0x644b58`
  6-frame ONESHOT → expires on completion, fade via **ramp_b** `0x8a9308`, drifts up+left);
  `0x18708` = fountain WATER (emitter `0x112e5`, layer 11, clip `0x6449c0` 2-frame loop, fade
  via **ramp_a** `0x8a92e0`, gravity-down).  The town's `+0x13e0` band renders ONLY these two
  codes.  `findings/in-game-intro.md` "The SKY-AMBIENT particles".

### #89 — the establishing-scene REVEAL is a VERTICAL FADE opening from the MIDDLE of the screen (corrects the "dark top gradient" read); + ground BUTTERFLIES and a Start-Game SHRINK-DOWN are port-missing elements (2026-06-07, ckpt 89, golden video review)

Spotted in the ckpt-89 dense golden capture (`runs/video60-retail`) + the USER's real-time
side-by-side review.  Three retail behaviors the port lacks:

- **The establishing REVEAL** — CONFIRMED off the golden (frame-stepped at game_enter): the
  scene is revealed by a **vertical fade that opens from the MIDDLE of the screen outward**.
  At game_enter the frame is fully BLACK (sim_tick ~6), then a horizontal band of the scene
  grows from the vertical center (t~13 → t~23), the black top + bottom shrinking, until it
  settles into the cinematic LETTERBOX (the quirk-#74 thin top/bottom bars).  So the
  long-open "dark establishing-shot TOP GRADIENT" (ckpt 66/67) is NOT a static tint — it is
  this reveal mid-animation (the top is still black before the iris fully opens).  A
  vertical-curtain/iris reveal.  The port jumps straight to the letterboxed scene (no reveal).
- **BUTTERFLIES** flit near the GROUND in the town square — by the flowerbeds / the townsfolk
  (USER-pinpointed: next to the girl in pink, above the flowers, over the dog; small, easy to
  mistake for birds).  Absent in the port.  KEY: they appear at the **settled town** (~retail
  flip 2150), which is AFTER the establishing-hold range my particle census covered.
  **RESOLVED ckpt 96 (quirk #93) — and the particle hypothesis here was WRONG.** They are NOT a
  `0x557550` particle (the `+0x13e0` band renders only `0x18704`+`0x18708` at any frame); they are
  the 4 **`0xe29a` EFFECT** objects (res `0x3fa`, bank `0x146`, clip `0x65ddf0`, `0x493ba0` layer 12)
  that every prior checkpoint mis-labelled "wandering villagers" and the port excluded.  Ported.
- **The Start-Game menu has a SCALE transition BOTH WAYS** (USER): it scales **IN/UP** when it
  APPEARS (a grow-from-small reveal) and the reverse — scales **OUT/DOWN** — when dismissed
  (confirming Start Game, id `0x24`), before the next scene.  The port pops it in/out with no
  scale.  (A scale-anim on the menu panel — likely the same blit-scale path as other UI; RE the
  menu show/hide transition.)

(Separately, the PORT's menu-cursor pulse looked fast in the review — a port-side timing item
to verify at matched timing, possibly the dev-build's uncapped flip rate or the 2x video
speed-up; NOT a retail quirk → tracked as a TODO, not here.)

### #90 — the establishing REVEAL is a per-cell FADE-GRID transition (`FUN_0048e920` render / `FUN_0049af40` update), NOT the letterbox bars; the letterbox is a constant 64 px the whole shot (2026-06-08, ckpt 90)

Live-RE'd the #89 reveal.  Pixel-measured envelope (golden `runs/video60-retail`, strict
pure-black rows): top/bottom black ramps `~240 → 64` at **−8 px/sim-tick**, floor 64, settling
~sim-tick 25 — a center-out iris over a STATIC scene.

The intuitive cause (the quirk-#74 LETTERBOX bars ramping 240→64) is **refuted by field
capture** (`runs/letterbox-reveal{,2}`): both the scene-cinematic step `0x499ab0`'s and the
grid-fill `0x48c150`'s `this+0x44`/`+0x48` (the bar heights) read **constant 64** the entire
reveal, and the scroll `+0x4c` is **constant 0**.  The letterbox is fixed 64 px; the reveal is
a separate producer.

A `0x5b9a40` black-cel (res `0x583`) blit trace (`runs/reveal-blit`) finds the producer:
besides the constant letterbox bars (`ret_va 0x48c48a`/`0x48c4fe`, 160 tiles each), **`ret_va
0x48e9c3` emits ~1010 → 0 black tiles across the reveal** (gone by the settled hold).  That is
**`FUN_0048e920`** (403 B), a **scene-transition FADE-GRID**: a grid of 64×4 cells (`this[0]`
array / `this[2]` count / `this[3]` mode; stride 0xc = state/timer/col/row) each ALPHA-blitted
(`0x5bd550`, alpha `0x1f-(timer<<5)/1000`), OPAQUE-blitted (`0x5b9a40`), or skipped per cell —
the center-out clear pattern is the iris.  Rendered from `0x48c150:175` (after the letterbox).
This also explains the ckpt-66/67 "dark establishing TOP GRADIENT": the fade-grid
mid-animation, not a tint.  Full writeup: `findings/in-game-intro.md` "The establishing REVEAL
is a per-cell FADE-GRID".

**CORRECTION (ckpt 95) — the update is NOT `0x49af40`; the grid is `*(0x8a9b50+0x1040)`.**
Reading `FUN_0049af40` (3313 B), it is the per-frame **HUD/portrait/HP-bar animator** (walks
the 8 party slots `room+0x4030`, lerps the HP/MP fill bars + portrait fade timers, returns a
counter) — it never touches a 64×4 grid.  The real per-cell **update is the INLINE loop at
`0x499ab0:125-177`** (advance each fading cell's timer, `1×/sim-tick`), and the iris **pattern**
is set by **`FUN_0049a890`** (variant 0, center-out) / `0x49a740` (1, edges-in) / `0x49aae0`+
`0x49aa00` (2, sweep).  The grid object is **`*(0x8a9b50+0x1040)`**; it is **armed at
`0x439690:555-583`** (mode = request +0x28, **variant = `(rand*3)>>15`** ∈ {0,1,2} — one LCG
draw, the iris shape is RNG-chosen, speed = request +0x2c, then fill W×H cells).  The measured
−8 px/sim-tick = mode-1's **2 rows/tick** × the 4 px row pitch, `1×/sim-tick` (not the ckpt-90
"`0x49af40` 2×").  **PORTED ckpt 95: `src/scene_fade.{c,h}`.**  Live town params
(`runs/reveal-grid`): W=10, H=120, count=1200, mode=1, speed=1000, variant=0.

### #91 — character identity is a 32-bit HANDLE resolved through the "Get Dramatist Info" table `DAT_006b6ea8` (`{handle, code, name, bank}`); `0x41f200` maps handle→archetype code + sheet bank at spawn (2026-06-08, ckpt 92)

Retail ground truth (static `.rdata` + decompile + the `runs/cutscene-cast` census; proof
`docs/proofs/dramatist-table.md`).  A *named character* (a "dramatist") is keyed by a 32-bit
**handle**, not by its actor code.  **`FUN_0041f200`** (the EFFECT activator) logs the literal
`"Get Dramatist Info"` (`:51`), then (`:54-69`) when spawned with a non-zero handle (`param_9`)
+ code 0 it linear-scans the table **`DAT_006b6ea8`** (rows of `0x34` bytes =
`{+0x00 u32 handle, +0x04 u32 code, +0x08 char[0x28] name, +0x30 u16 bank}`, handle==0
terminated) and: sets the actor's effective **code** `+0x1d4` = the row's code (the ARCHETYPE
/ sprite-switch selector — shared by many NPCs), and carries the row's **bank** as `sVar17`,
which **overrides** the archetype's facing-default sheet (each `case`:
`if (sVar17==0) sVar17 = <default>; FUN_00426d70(0, sVar17, 0)`).  So **code = archetype
(pose/clip set), bank = the specific sheet**; the handle picks both.  E.g. case `0xc440` is the
**"Woman"** archetype (string `s_Woman_00855174`): facing-1 default bank `0xa6` (the generic map
townswoman) but `0xb5` for Arche's Mother (handle `0x5f5e1d4`); case `0xc35a` is **Arche** (banks
`0x8b`/`0x8c`/`0x8d`, clip `0x62a8c8`).  The town-intro cutscene `0x4d7d80:334be` spawns the
arriving family BY HANDLE (`0x41f0e0(0x5f5e1d3=Father, …)`, `0x41f0e0(0x5f5e1d4=Mother, …)`) +
Dr. Barnard (`0xc3f0`) by code, then resolves the persistent LEADER **Arche** (`0x5f5e165`, code
`0xc35a`) — created at new-game — for dialogue.  Distinct from the *live-actor* handle registry
(`0x556eb0` resolve / `0x555f00` add-remove over `DAT_008a9b50+0x2790`, matching an actor's
`+0x1d8`): `DAT_006b6ea8` is the static character DEFINITION, the registry is the runtime lookup.
The full table is the game's entire named-NPC roster (party leads Arche/Sana/Stella/Chiffon at
bank 0 = dynamically loaded; teachers, shopkeepers, monsters, …).

### #92 — the playable-character body sheets are EXE-EMBEDDED sprites with a numeric COLLISION: res `0x570`–`0x573` are `DATA` (sprites) in sotes.exe but `WAVE` (sounds) in sotesd.dll (2026-06-08, ckpt 94)

Retail ground truth (PE `.rsrc` manifests of both modules + a live slot read,
`runs/arche-res`/`runs/arche-params`).  Arche the party leader (code `0xc35a`) installs a 4-bank
body **`0x8b`–`0x8e`** (sprite slots **126–129** = bank−13; `0x41f200` case `0xc35a` `:899`,
`FUN_00426db0(row, 0x8b..0x8d, …)` + `+0x21 = 0x8e`).  Those banks resolve to PE resources
**`0x570`/`0x571`/`0x572`/`0x573`** (group 3, type 2, scale 1, ck 0; dims 80×80/80×80/80×96/80×80).
The trap: **the same numeric resource id is two different assets in two different modules** —
`0x570`–`0x573` are type **`WAVE`** (sound effects) in **sotesd.dll** but type **`DATA`** (the
lizsoft sprite container) in **sotes.exe**'s own `.rsrc`.  The town *NPC* sheets (res `0x459`–`0x47b`,
slots ~161–236) live in sotesd.dll; the **playable-character** sheets (Arche/Sana/Stella…) live in
the EXE, and retail loads them via `FindResourceA(NULL = the exe module, …, "DATA")` (= the
`init_sprite_banks` "EXE-embedded banks `0x570`-`0x572`" note).  A sprite slot's source module is its
`settings` field (`FUN_005748c0` arg2; `ar_sprite_decode` reads it as the `FindResource` HMODULE), so
registering these slots with `settings = NULL/the-exe-handle` is what makes them decode from the EXE.
This collision is what derailed ckpt 90 (the `0x8b→0x4fb` read was the *sound* table
`game_sounds[139]`, not a sprite — retracted in 91b).  **The character's identity is its `0x493ba0`
render path + bank, NOT the bare resource number** — always pin which MODULE a resource id means.

### #93 — the town `0xe29a` EFFECT objects are the BUTTERFLIES, not "wandering villagers" (corrects #84–#89; res `0x3fa` / bank `0x146`, clip `0x65ddf0`) (2026-06-09, ckpt 96, USER-confirmed)

The 4 map `0xe29a` (58010) EFFECT objects were called "wandering villagers" from ckpt 83 onward
(the spawn excluded them, consuming only their RNG).  They are actually the **4 small BUTTERFLIES**
that flit by the flowerbeds at the settled town (USER-pinpointed: over the dark wood beam, below
the **ARMS** weapon-shop sign, above the dog — retail flips ~2028 + 2138; tiny ~3–5 px, easy to
mistake for birds).

**Ground truth (live, seed-pinned + lockstep, `runs/butterfly-{census,allbands,blits,emit}`):**
- They render via **`0x493ba0`** (the EFFECT multi-part renderer) at **layer 12**, sprite **res
  `0x3fa`** (bank **`0x146`**, sprite-pool slot **313** = bank−13; **32×32**, group-3 registered in
  sotesd.dll — a DATA resource, NOT exe-embedded), animated by clip **`0x65ddf0`** (decoded: base 0,
  **3 frames, dur 4, looping, delta {0,1,2}** — a fast wing-flap, vs the villagers' 20-frame breathe).
- The butterfly emit world positions match the `0xe29a` `0x493ba0` render positions **1:1** (e.g.
  @flip 2138: 0xe29a at (103850,44750)/(107990,45140)/(187360,42810)/(173050,44990); res `0x3fa`
  emits at (104250,44110)/(107960,44500)/(186960,42450)/(173450,44350)).
- **Two colour variants** (yellow + white/gray) = different cel ranges in the sheet, selected by the
  per-instance **frame_base / facing** (census `row0_bf` high bits = 0/4/8/12 → cels 0-2 / 4-6 /
  8-10 / 12-14, plus higher variants; live `cel_fr` 0/4/5/8/12/17/25/30).  The wander is real (the
  5 `0x427670`-case-2 draws #86 attributed to "the wanderers" ARE the butterfly's RNG flit).

**Why it hid for ~13 checkpoints:** the particle/cast censuses ran at the establishing HOLD
(flip ~1500), where the butterflies are off-screen LEFT (they live at world x 104k–187k = the
inn/arms half, which the camera only pans to during the arrival); and the EFFECT band census read
only the actor `code` + `row0_bf` bank, never the rendered cel's **resource id**.  **Lesson:** to
identify a small/ambient actor, capture the rendered RESOURCE (the blit `res` / emit `cel_res`), not
just the code+bank — a "wandering NPC" can be a butterfly.  Ported ckpt 96 (`src/actor_spawn.c`:
`0xe29a` added to `TOWN_EFFECT_DEFS` + `BUTTERFLY_CLIP`); per-instance direction/variant + RNG
wander drift are PORT-DEBT(butterfly-wander).

### #94 — the town room-load RNG burst is **19 EFFECT objects** (15 MAP + 4 SCRIPT cutscene cast), and the establishing-REVEAL iris-variant draw fires AFTER the whole burst (2026-06-09, ckpt 97)

The first in-game frame (the seed-pinned `0x5bf505` census `runs/rng-census-repin`, sim-tick 0,
238 draws) consumes the LCG in this exact order — the keystone for the scene-wide RNG-phase work:

1. **`0x4c5e00`** — 1 pre-spawn draw (BEFORE the re-pin point; the port re-seeds `enter_game`
   AFTER it, matching ckpt 86: the re-pin is the first `0x41f200` onEnter, and `0x426fd0` is called
   *inside* `0x41f200` so it lands post-re-pin).
2. **The 19-object EFFECT spawn burst = 213 draws**, each object via `0x58d460`/`0x4d7d80` →
   `0x41f200`, shape `0x426fd0`(1) + `0x41f200`(7) + [per-type extra] + `0x426ec0`(2):
   - **15 MAP objects (171 draws)** — `0x58d460` room population, map-layer order: 10 plain
     townsfolk (10 draws each) + **4 butterflies** `0xe29a` (15 each: `+0x427670` case-2 ×5) + 1
     `0xe2a5` (11: `+0x431cb0` ×1).  Ported by `actor_spawn_effect_from_map`.
   - **4 SCRIPT objects (42 draws)** — `0x4d7d80` (the town intro cutscene, case `0x334be`) spawns
     the arrival cast via `0x41f0e0`→`0x41f200`: **Arche** (`0xc35a`) is obj16 and draws **12** (her
     `case 0xc35a` is the ONLY one that calls `0x427360` (+1) and trips the conditional
     `0x41f200:25caa` (+1)); Barnard/Father/Mother draw **10** each.  Ported by
     `actor_spawn_cutscene_cast` (ckpt 97 — previously consumed 0 → the bug below).
3. **`0x439690`@`0x43a941`** — **1 draw = the establishing-REVEAL iris VARIANT** `(rand*3)>>15`
   (`0x439690:555-583`, quirk #90 / `src/scene_fade.c`).  It fires AFTER all 19 spawns, so its value
   depends on the FULL 213-draw advance.  From the pinned seed `0x4f5347`: after 213 draws the draw
   = 7211 → variant **0 (center-out)** = retail's live town value.  The pre-ckpt-97 port consumed
   only the 15 map objects (171) → the draw = 31664 → variant **2 (sweep)** — the
   PORT-DEBT(scene-fade-rng-phase) bug.  **Only the draw COUNT matters** (the MSVC LCG state after N
   steps is independent of how the values are used), so the cutscene cast just consumes 42 to advance
   the phase; the iris is now DRAWN, not pinned.
4. Then the first per-tick update `0x46cd70`: `0x47b990` ×4 (the butterflies — the ONLY EFFECT-band
   per-tick RNG consumer; townsfolk go to the RNG-free `0x478ba0`), then the `0x54f980`/`0x453960`
   particle emitters.  (Per-tick model: quirk #95.)

Verified: host test `actor_spawn_cutscene_iris` (the 42-draw contract + variant 0 vs the bug's 2) +
the live port log (`scene_fade_arm … variant=0 … DRAWN at the post-spawn LCG phase`).  This retires
the RNG-phase half of PORT-DEBT(scene-fade-rng-phase); the residual is only the skipped black-load
WINDOW (the reveal's absolute start-tick offset).

### #95 — the town's PER-TICK LCG stream is a clean COUNT model (butterflies even + fountain 6 + sky every-6); the ckpt-73 "non-deterministic RNG" was the missing butterfly draws, NOT true nondeterminism (2026-06-09, ckpt 98)

Under the seed pin, the town's per-sim-tick LCG consumption is fully deterministic and reproducible —
resolving the ckpt-73/#77 "the stream desyncs run-to-run even under `--seed-pin`" mystery: that was
the *port* missing the EFFECT-band draws + the non-deterministic presents-per-tick (quirk #75), not
nondeterminism in retail's per-tick logic.  Ground truth: the seed-pinned `0x5bf505` per-tick census
(`runs/rng-census-repin`), validated bit-exact by replaying the MSVC LCG against the `0x46cd70`
onEnter rng at **293 of 298 ticks** (the 5 misses are named irregulars, below).

**The per-tick driver `0x46cd70` walks the bands in this order; only two draw RNG in the town:**
1. **EFFECT band `0x47b990`** — called ONLY for update-mode-1 actors (`actor+0x200==1`), which in the
   town is just the **4 BUTTERFLIES** (`0xe29a`); the 11 standing townsfolk + the 4 cutscene cast take
   the RNG-free arm `0x478ba0`.  So the butterflies ARE the EFFECT-band per-tick stream.
   - **Every OTHER sim-tick** (the 1-bit gate `0x14232`: work when 0, set 1; next tick dec to 0 +
     return).  Fresh-spawned they share phase → all 4 work on EVEN ticks.
   - On a work tick: the flit-pick timer `0x14236` (work-tick countdown reloaded to `0x50`) gates the
     wander draws — when 0 it draws the move test `(rand*1000)>>15 < 0xc874` (+ a 2nd draw, the flit
     offset, if it passes) then reloads `0x50`.  Init 0 → fires on the spawn tick, then every `0x50`
     = 80 work-ticks = **160 sim-ticks** (observed re-fire: tick 162).
   - The `0xe29a` case (`:768-801`) then ALWAYS draws twice: heading `0xc890 = (rand*0xc80>>15)+0x640`
     and the flutter flag `(rand*1000)>>15 < 100`.
   - So a butterfly draws **2** per work-tick (heading+flag), or **3-4** when the flit pick fires.
     Each one's `0xc874` (~650-749) is set at spawn by `0x427670` case 2 (= `(rand*100>>15)+0x28a`,
     the 5th of its 5 draws).  The drawn values feed the flit MOTION (`0x43f880`, the 5.5 KB
     movement/collision FSM) + the facing/bounds — DEFERRED, so the butterflies hold position but the
     stream advances (consume-to-advance).
2. **CHARACTER band `0x54f980`** — the particle EMITTERS: the fountain `0x112e5` (6 draws/tick: jitter
   y/x + splash×2 + velocity×2, the velocity either inline `0x550bf8/0x550c22` or via `0x453960`,
   always 6) and the 2 sky `0x112e2` emitters (4 draws each — jitter + `0x453960` velocity — every 6th
   tick, at ticks 5/11/17/23/…).  Already ported (`src/particle.c`); the cadence matches.

**The clean count model** (reproduces retail's per-tick rng exactly):
`tick 0 = 23` (14 butterfly + 6 fountain + 3 first-tick init); then per tick N≥1:
`6 (fountain) + 8·[N even] + 8·[N≡5 mod 6]`.

**The irregular consumers — RESOLVED (ckpt 99, `src/ambient.{c,h}`; corrects the earlier "5 misses /
all 0x5531b0" guess).**  A seed-pinned timer-state capture (`runs/ambient-timer`, the
`0x5531b0`/`0x467380`/`0x54f980` field-spec reads of each one's `+0x5c`/`+0x20c` countdown) pinned the
residual to **FOUR self-clocked ambient/event timers** (+ the butterfly re-fire that `butterfly.c`
already models), ALL clean **unit-decrement** (1/sim-tick) — not the suspected "all `0x5531b0`":
| timer | mechanism / band | init | fires | draws |
|---|---|---|---|---|
| `0x11370` | `0x5531b0` ambient SOUND (CHARACTER) | `(rand*300)>>15` = 33 @t0 | tick **33** | +3 |
| wagon `0x1872d` | `0x54f980:932` idle-wander (CHARACTER) | `(rand*300)>>15` = 134 @t0 | tick **134** | +3 |
| `0x467380` | `0xe2a5` event timer (EFFECT, via `0x442a70`) | `+0x20c`=184 (spawn-set) | tick **183** | +4 |
| `0x1136f` | `0x5531b0` ambient SOUND (CHARACTER) | `(rand*300)>>15` = 189 @t0 | tick **189** | +3 |
A 0x5531b0/0x54f980 timer fires when its countdown hits ≤0 (so init `C` → fires at tick `C`); the
`0x467380` fires at `+0x20c==1`.  **The census's earlier C-values (141/189/33) were off-by-one** — the
`0x5bf505` `rng_state` field is the state *before* the draw, so the returned value is
`rval(step(state))`, not `rval(state)`; reading the `cd` directly gives 189/33/134.  **Order in the
`0x46cd70` walk** (proven by the capture seq order): EFFECT `butterfly_step → 0x467380`, then CHARACTER
`fountain → sky → 0x1136f → 0x11370 → wagon`.  Ported as four consume-to-advance timers
(`ambient_effect_step` + `ambient_character_step`); the values feed sounds / the wagon wander / an
`0xe2a5` sub-effect (none ported) but the COUNTS + TIMING keep the stream aligned.  **The whole
settled-town per-tick stream is now bit-exact** (offline replay 0/297 vs the capture; live port
bit-exact ticks 0-248 through all four fires 33/134/183/189; host test `ambient_pertick`).  Retires the RNG residual of
PORT-DEBT(fountain-rng-phase) + the RNG half of PORT-DEBT(actor-protagonist-clip); the only synthetic
remainder is the `0x467380` `cd`-init (seed-pinned 184, PORT-DEBT(ambient-event-cd)).

**Ported (ckpt 98, `src/butterfly.{c,h}`):** `butterfly_step` runs the EFFECT-band draw model once per
sim-tick (in `game_actor_update`, BEFORE the emitters), with each butterfly's `0xc874` captured by
`actor_spawn_effect_from_map` from the spawn replay; `game_actor_update` consumes the 3 tick-0 init
draws.  **Validated:** the offline LCG replay (the 4 freqs 653/686/735/698, state after spawn =
`0x9c2b551d`) reproduces retail's `0x46cd70` onEnter rng for **all 34 ticks 0-33** with zero
mismatches; host test `butterfly_pertick` locks the gate / flit-timer / count model.  **LIVE-CONFIRMED:**
the running port's per-tick LCG state (a `0x46cd70` debug read) matches retail tick-for-tick —
`0x9c2b551d, 0xb92fc6fa, 0x5c22a348, 0x9bf8e1ee, 0x1027c41c, 0x22322222, 0x056084f8, 0x7bc49e1e,
0xd2b528cc, 0xa60bc952, 0xede48fe0, 0x1886fdc6` for ticks 0-11, exactly retail's `runs/rng-census-repin`.

### #96 — the "Town of Tonkiness" area-title banner is `FUN_00494a60` (a 3-slot card renderer), NOT the `0x5a00c0` overlay player; mode-1 = a scroll sprite (res `0x449`) with the area name GDI-composed onto it and faded in (2026-06-09, ckpt 100)

The area-title card the player sees on entering an area.  Long mis-attributed to the `0x5a00c0`
"scripted overlay player" (which is actually the scrolling story-TEXT / dialogue runner — the
3-state `GetTickCount` loop + the 0x124-stride caption array; the ckpt-82 blit trace already found
"no `0x5a00c0` banner blit at the hold" — correct, the card is a different producer, shown later).

- **Renderer `FUN_00494a60` (918 B)** — called **3× per frame** from the render driver
  `FUN_0048c150:176-178`, ECX = `*(view+0x11c)`/`*(view+0x120)`/`*(view+0x124)` (3 banner slots;
  view = `*(room_state+0x104c)`).  Drawn **right after** the scene-fade reveal grid `FUN_0048e920`.
  Only **slot0** (`view+0x11c`) is the area card; the other 2 stay `enable=0`.
- **Object:** `[0]`=mode (1=GDI-text card; 2/3/4=sprite-pool banner, unused here), `[1]`={phase
  u16, hold_ctr u16}, `[2]`=alpha 0..1000, `[3]`=text ptr, `[4]`=hold (400), `[5/6]`=dst, `[8]`=enable.
- **Animation `FUN_00499ab0`** (per-sim-tick = every 2 flips): phase 0 compose → 1 fade-in
  (`alpha+=0x14`→1000) → 2 hold (`hold_ctr→400`) → 3 fade-out (`alpha-=0x14`→`enable=0`).
- **Render (case 1):** scroll cel = `FUN_00418470(0)` = **res `0x449`** (314×108, lazy-decoded @flip
  1511); the area name is **GDI-composed onto the cel ONCE** (cached via `DAT_008a7714`) — `GetDC`
  (`0x5b94e0`) → `FUN_0048e860` text → `ReleaseDC` (`0x5b9500`) — then blit at hard-coded **(160,64)**:
  `alpha<1000` → alpha blit (`0x5bd550`, ramp `(&DAT_008a9308)[alpha·0x14/1000]`), `=1000` → keyed
  (`0x5b9b70`).
- **GDI text:** font `DAT_008a9274[len-keyed idx]` (len 17 "Town of Tonkiness" → idx 6, advance 10);
  LOGFONT **Courier New, h20 w10 weight 400, italic 0, charset 1**; shadow `0x404040` drawn 12× (x
  ±2px / y 13-15) + white `0xffffff` 2× — the outline IS the multi-offset shadow, not a bold weight;
  centred `x = 160 − (len·adv)/2`.  The 2nd font pass (`FUN_0048e6d0`/font 7) is the furigana pass,
  no-op for English.  (The "Courier New" GDI textout seen in a probe is THIS, not a debug overlay.)
- **Timing** (seed-pinned, game_enter@~1434): arms ~flip **1513** (`game_enter+78`), alpha 1000 by
  ~1614, holds (hold_ctr→400) to ~flip **2422**, then fades.  Up the whole intro.
- Ground truth: `runs/banner-probe` / `runs/banner-state` / `runs/banner-blits`;
  `tools/flow/banner_fields.json`.  Full writeup: `findings/in-game-intro.md` "The area-title BANNER".

### #97 — the in-game DIALOGUE BUBBLE is one widget node + satellite cells: a 9-slice POP-IN (scale `+0x54`, content gated until 1000), a speaker-anchored TAIL pair, a portrait cross-fade that snaps OPAQUE at fade 500, and a 3-pass per-char typewriter (2026-06-10, ckpt 104)

The town-intro speech bubble (`0x439690` builder + `0x48c820` walk), live-verified bit-exact
against trace-studio `intro-1`:

- **Pop-in = the node scale mode** (`0x48c820` `+0x1c==1`): the 9-slice frame (`0x48cf80`, box
  bank `DAT_008a7708` = res `0x456`, 32×32 cells, frames 0-8) is drawn at `w·scale/1000 ×
  h·scale/1000`, CENTERED in the full rect (integer division); `+0x54` steps **+50 per widget
  update** (one update ≈ 2 flips = the sim-tick cadence) → 0→1000 in 20 updates ≈ 40 flips.
  ALL content cells are gated on `+0x54 < 1000 && +0x58 == 0` — the box pops in EMPTY, then the
  name/tab/portrait/text appear on the next update.
- **Geometry** (`0x439690:395-482`, the portrait layout `param_1+0x84 != 0`): box W=0x198 (408)
  H=0x70 (112); body text cell at box+(0x88,0x14) = (136,20), **36 chars × 3 rows**, row pitch
  `+0x1ac` = 28, per-glyph advance 7; name cell at (long-name: W−0xc0+5, −9) with colors
  **white main + `0x455f7b` shadow** (`:464-465`); name TAB cel = bank `DAT_008a7710` (res
  `0x44a`) frame **0 for names > 12 chars / 1 for short** at (W−0xc0, −0x20); TWO portrait
  cells (cross-fade pair) at (−0x18,−0x48).  Box position from the SPEAKER via `0x49c640`:
  x = clamp(speaker_center − W/2, 0x20, 0x260−W), y ≈ speaker_top − H − 0x30 (town line 1 →
  (174,148), Father center 378).
- **The bubble TAIL** (`0x49c640:70-115`): TWO cels from the BOX bank — frame **9** (the notch
  over the border) at (tail_x, H−0x20) and frame **10** (the spike below) at (tail_x, H),
  where `tail_x = clamp(speaker_center_boxrel, 0x20, W−0x20) − 0x10`; frames **11/12** =
  the flipped-below variants, **13/14** = the twin-layout variants.  The pair hangs at the
  box BOTTOM at the speaker's x (mostly behind the portrait bust on line 1).
- **Portrait cross-fade** (`0x49c910`, gated on box scale==1000): fade `[0x21]` += `[0x22]`=50
  per update; the NEW cel blends via `ramp_b[(fade·0x14)/500]` while the index ≤ 0x13, and the
  moment it exceeds 0x13 (fade ≥ 500) the desc is cleared to 0 = the **plain keyed blit — the
  incoming portrait is FULLY OPAQUE from fade 500**; the second half only fades the OLD cel out
  (`ramp_b[((1000−fade)·0x14)/500]`).  A hold-at-19 model measurably lags retail.
- **Typewriter** (`0x439690:499-514` config; the body renderer `0x48da70`): interval =
  `*(*DAT_008a6e80+0x248)` widget updates per char (measured 5 ≈ 10 flips), grade slots
  `2i/3i/5i`; VOICED lines override to `6/0x12/0x18/0x24`.  Reveal cadence fitted from the
  line-1 trace: space ≈ 1 update, `,` ≈ 3i, a row close adds ≈ +i.  Each revealed row draws
  **3 full GDI passes** (`0x48da70`: shadow (x,y+1) + shadow (x+1,y) in `+0x184`, then main
  (x,y) in `+0x180`), per-char TextOutA at `col·7 + cell.x + node.x`; body colors `0x3e537d`
  main / `0xa8b9cc` shadow, font Courier New **7×18** charset 1 (live LOGFONT — not the 7×16
  menu slot).
- **The advance ARROW** (`0x410560` config on the text cell): bank from the widget manager
  god+`0xb8c` (module unresolved — the probe's res_id 1000 collides with sotesd's parallax
  mountain sheet, see #92/#98), frame base `+0x2c`=0x14 + anim table {0,1,2,3} (`+0x2e..`),
  one step per `+0x70`=10 updates, pos = (boxW−cell.x)−0x20−8, (boxH−cell.y)−0x20+0xc →
  (542,240); the 1px bob is baked in the per-frame cel placement metrics.  **Hidden while the
  typewriter runs** (`0x48d940`'s `+0x174[0]==1` early-out; confirmed: no arrow pixels at
  flips 2800/3100 mid-typing) — it shows only when the finished line waits for Z.
- **The UI sheets decode UNGRADED**: the bubble/tab cels resolve through the plain getter
  family (`0x4184a0`/`0x418470`), skipping the in-game `0x417c40` palette grade — same as the
  banner scroll (#96).  Proven by exact-pixel matches of the raw palettes against live frames.

### #98 — the 24bpp resource blobs (dialogue portraits, parallax planes) carry a plain 24bpp BMP whose "palette" slot is UNINITIALIZED packer memory (XP-era heap droppings), and land on the 16bpp 565 surface — the on-screen pixels are the sheet through one RGB565 quantize+bit-replicate round trip (2026-06-10, ckpt 104)

- The standard sprite container (32B magic + 1024B palette + 64B + BMFH + pixels) holds, for
  24bpp resources, a **BM with `data_off 0x36` and no palette** — the 1024-byte palette slot
  contains build-machine memory (pointer-rich `0x7c95xxxx` XP DLL addresses in sotesd's blobs).
  Pixels start at `+0x458 + pixel_off` (the self-rebasing header, `FUN_005b7c10`); the Father
  portrait res `0x7ef` = exactly 160×176×3 BGR bottom-up, magenta `0xff00ff` key.
- **The screen math:** the engine's surfaces are 16bpp RGB565; a 24bpp sheet quantizes at
  upload and the readback expands by bit replication — `R8=(r5<<3)|(r5>>2)`,
  `G8=(g6<<2)|(g6>>4)`.  The live retail bust matches the raw decoded sheet **exactly** through
  that round trip alone (no grade, no blend) at 1:1 scale, position (150,76).
- **Numeric-collision warning (extends #92):** res id 1000 (`0x3e8`) in sotesd.dll is a 640×352
  24bpp PARALLAX MOUNTAIN plane (registered twice: pool slot 65 as 80×352 columns), while the
  dialogue arrow bank that a probe reported as "res 1000" lives on another module/slot —
  always record the slot's `settings` HMODULE alongside the id.

### #99 — the town-arrival script schedule on the SIM-TICK axis (easer-call counts from game_enter): pan command at tick 92 (camera first moves t93), banner first alpha step t42, dialogue bubble first visible change t645; presents run ~2 flips/tick with single-tick coalesces (2026-06-10, ckpt 105)

- **The deterministic comparison axis is the easer-call count** (`0x43d1d0` onEnter
  count = the capture `_t` stamp), NOT the Flip index: under `--lockstep` retail
  still presents each tick a VARIABLE number of times (mostly 2 flips/tick, with
  occasional 1-flip ticks and 3-flip stretches — e.g. intro-1 ticks 41 and 491 were
  never presented at all).  Flip-axis trigger calibrations silently absorb these
  coalesces as ±1-tick errors; two independent earlier reads of the same triggers
  disagreed by 1-2 ticks for exactly this reason.
- **The town-arrival schedule (intro-1 nav, ticks counted from the first in-game
  easer call):** the camera-pan command lands on the controller at **tick 92** (the
  eased camera first MOVES on the t93 present — the easer's first step with a fresh
  target produces no displacement); the area-banner's first composed alpha step
  (value `0x14`) renders at **tick 42**; the dialogue bubble's first visible change
  (pop-in onset) renders at **tick 645**.  The dialogue pop/portrait-fade/typewriter
  change SEQUENCE from t645 is pixel-identical to the port's machine run 1:1 —
  retail's whole bubble timeline is rigid once the start tick matches.
- **Fade-phase probes through the alpha ramps PLATEAU:** the banner blit's ramp
  index is `alpha*20/1000` (one index per 50 alpha = 2.5 ticks at ±0x14/tick), so
  tick-shift probes that diff pixels at `dt` offsets return differ_px==0 for 2-3
  consecutive dt — a 2-tick offset can read as 1.  Calibrate fade phases off the
  per-present VALUE sequence (each distinct level's first tick), not a dt scan.
- **The typewriter's steady cadence is 5 ticks/char on BOTH sides** (confirming the
  ckpt-104 fit), but the ROW-TRANSITION pause structure differs from the port's
  fitted grades: across the row-1→row-2 boundary retail paused {5, 14, 5} ticks
  between changes where the fitted model produced {1, 5, 16} (net −3) — the real
  char→grade map is still unread (PORT-DEBT dialogue-pause-grades).

### #100 — the fade-grid's render cels decode through the PLAIN getter (UNGRADED), retail's tick-stamped present shows the post-update grid, and the grid object carries an overlay AUDIO-fade level — three reveal facts that closed R6 (2026-06-10, ckpt 106)

- **res `0x458` (the 32-frame alpha mask ramp) + res `0x583` (the opaque black
  cel) bind through the plain getter `FUN_004184a0(0)`** (`0x48e920:37/66`
  lazy-bind) — NO `0x417c40` palette grade, the same ungraded family as quirk
  #96 (banner scroll / dialogue bubble / name tab).  The mask sheet is a pure
  linear gray ramp: 32 vertical 64×4 cells, storage bottom-up white→black, so
  visual cell v has exactly `gray5 == v` after the 565 round trip; the
  composite `out5 = dst5 − mask5` (group-E weight-1000 mode-2 LUT is exact:
  `lut[s][d] = clamp(d−s)`).  A graded decode reads one 5-bit step weak across
  most of the ramp — the whole R6 "level map mismatch" was this plus a
  one-tick stamp offset stacked.
- **Stamp registration: a retail frame tick-stamped u presents the
  POST-update-u cinematic state.**  Proven by mask-level extraction at forced
  stamp equality (effective `s5(a) == a` exactly, 11 indexes, both 5-bit
  wobble points included).  The port must run its cinematic step BEFORE
  rendering on the same tick the stamp increments — an extra "arm latency"
  fence reads as exactly one aging step of frontier lag.
- **The fade-grid object carries a second, AUDIO ramp at +0x20/+0x24/+0x28**
  ([8] mode: 1=zero, 2=ramp to 1000, 3=ramp to 0; [9] speed; [10] level
  0..1000; updated at `0x499ab0:104-124` BEFORE the iris block at
  `rate = speed*20/1000` per tick; armed by the beat-runner `+0x30` request,
  `0x439690:585+`).  Town entry runs mode 2 speed 500 → level += 10/tick, 0 →
  1000 over the first 100 ticks.  Consumed by ~12 SOUND-position updaters
  (`0x46d180`/`0x46d4a0`/`0x46e510:1771`/`0x554570`/`0x557060`/`0x54d090`/
  `0x489280`/`0x407ba0`/`0x40a010`/`0x40ac90`/`0x40bb90`) as
  `vol += (level−1000)*3000/1000` clamped to [−10000, 0] — fed to
  `FUN_005bb870/80/90`, which are vtable thunks into DirectSound-land
  (live-resolved targets in a loaded sound module; param ranges = DSound
  volume hundredths-dB / pan / `(p+10000)*22050/10000` frequency).  It is the
  town's ambient-audio fade-in, NOT a video term — pixels never read [10].
  (Field spec: the `0x499ab0` `ovl_*`/`r40..r80` chain fields dump the whole
  object; `runs/r6-grid` is the seed-pinned reveal-window ground truth.)

### #101 — the town arrival → HOUSE FREEROAM transition: freeroam is reachable by advancing the dialogue (no map reload), the party leader is PERSISTENT (not cutscene-set), Arche's freeroam mover is NOT `0x47b990`, and movement reads the HELD-AXIS array — not the event ring (2026-06-10, ckpt 112; **mover RESOLVED ckpt 114 → AI `0x478ba0` + apply `0x485fc0`→`0x442a70`, see final bullet**; **CORRECTED ckpt 122 by #103: it is a 3-ROOM chain (0x334be→0x334c8→0x334dc) not one scene, and control is `+0x200==0` not `+0x200=1` — the "PLAYER!@4500" is the errands room**)

Ground-truthed by driving retail past the whole town-arrival cutscene under
`--seed-pin --lockstep --no-turbo`, spamming Z (the ring `0x24` confirm) every
~12 flips from game_enter; the cast dialogue (~15 beats) clears and control
transfers to the player INSIDE the inn (`runs/freeroam-gt`).

- **Freeroam is reached WITHOUT a second map load.**  Only one `game_enter`
  anchor fires (the town, ~flip 1420); the inn-interior freeroam is the SAME
  scene (the engine renders the building as a cutaway interior).  The control
  transfer shows on-screen as the **"PLAYER!" prompt + the HUD fade-in**
  (portrait / HP / item bar / D-pad) — captured at **flip 4500 / sim-tick
  1556**, settled by ~4660.  So the chip-3/4 "house freeroam" target is
  reachable purely by advancing the dialogue.
- **The party leader `room_state+0x200c` is the PERSISTENT party slot, NOT set
  by the town cutscene.**  `game_enter` (`0x59f2c0:174`) zeroes the freshly
  `operator_new`'d room's `+0x200c`, but the persistent room/party object at
  `*(DAT_008a9b50+0x2784)` holds Arche's slot the ENTIRE town visit — a
  per-Flip chain read `*(*(0x8a9b50+0x2784)+0x200c)` is a constant non-zero slot
  pointer (`0xd1dcc58` in the run), and `slot+0x9f4`→entity has code `0xc35a`
  (Arche) from game_enter through freeroam.  (She was made leader at new-game.)
  So the cutscene→freeroam transfer is **not** a leader-set; it flips a
  **per-actor controllable flag**: the setters `0x41e070`(by handle 0x5f5e1xx)
  / `0x4c6830`(by slot) write the leader entity's `+0x200 = 1` (sole-active) +
  `+0x158a4`, and (re)place it via the mover `0x54e5c0`.
- **Arche's freeroam update is NOT the EFFECT-band AI `0x47b990`.**  In the
  freeroam window a `0x47b990` hook fired only for codes `0xc3dc`/`0xc440`
  (Father/Mother — still active townsfolk), NEVER `0xc35a`.  And the master
  band walk `0x46cd70` never touches the party (`+0x4030`/`+0x200c`).  So the
  controllable leader is driven by a SEPARATE party-leader/protagonist update
  path (candidates that read the leader body: `0x405e80`/`0x406210`/`0x40c380`;
  the `0xc35a` case inside `0x47b990` is the CUTSCENE-actor behaviour, not the
  freeroam mover — a correction to the chip-3 plan).
- **Freeroam movement reads the HELD-AXIS array `input-manager+0x114`
  (`array_A[0]`=vertical, `[1]`=horizontal; quirk #41), NOT the discrete event
  ring.**  The harness's ring injection (`0x43c110` consumer) drives menus +
  the dialogue Z-advance (proven — it cleared the whole arrival dialogue), but
  does NOT drive held walking: injecting direction ids 3/4 every flip left
  Arche fully idle (`wx`/`vel`/`facing` constant, only the idle-anim `celfr`
  cycling).  Held movement must fill the `+0x114` axis path (readers:
  `0x43bca0`/`0x448cb0`/`0x44e730`/`0x44b160`/`0x4539b0`/…).  ⇒ to ground-truth
  / validate the walk, the harness needs a HELD-AXIS injection mode (the
  current `--input-trace` only fills the discrete ring).

- **RESOLVED (ckpt 114) — the freeroam character-movement architecture is TWO
  LAYERS, both shared with the existing actor system; finding #3's candidate
  list is superseded.**  Method: with the ckpt-113 held-axis harness driving the
  walk (`runs/freeroam-walk`), `--call-trace` the integrator `0x442a70` over the
  walk window with arg/this field reads (`tools/flow/freeroam_mover_fields.json`)
  and filter to Arche by `in_ECX+0x1d4==0xc35a` (in_ECX IS the ~90 KB entity) +
  her real heap body (`0xe637b80`, the param_3 whose `body_wx` tracks the leader
  chain).  Artifacts: `runs/mover-caller/{cap,find_mover.py}`.
  - **AI / intent: `FUN_00478ba0`** (the RNG-free character-band update — the
    SAME fn townsfolk use, the counterpart of the butterfly's `0x47b990`).  It is
    invoked `0x478ba0(body)` with `ECX=entity`; reads the held axis at
    `*(entity+0x158a4)` (= the input manager) `+0x114`=UP `+0x118`=DOWN
    `+0x11c`=LEFT `+0x120`=RIGHT (quirk #41 confirmed), plus action buttons
    (`+0x124`/`+0x128`) and the keybind config `*DAT_008a6e80`.  It SAVES+CLEARS
    then rebuilds the per-actor **command block `entity+0x14854`** (8 ints):
    LEFT→`[0]=+0x14854`=1 (walk) / 5 (run), RIGHT→2 / 6, DOWN→`[3]=+0x14860`=10,
    UP→`[3]`=0xb, jump/action→`[2]=+0x1485c`=7/9, `[4]=+0x14864`=0xe/0xf.  Walk vs
    run is gated by a speed-mode `entity+0x158a0` (`<2`→thr 10, `==2`→thr 0x50)
    and the run-modifier `*(*0x8a6e80+0x510)==2`.  It also runs a **4-step
    collision LOOK-AHEAD** — `0x442a70(local_cmd, src, dst, 2, step)` into TWO
    STACK scratch bodies (`0x1a0270`/`0x1a0504`, both `<0x400000`), tested by
    `0x440f40`, to set the blocked flag — these are the 488+488 shadow calls, NOT
    the position commit.  Explicit `0xc35a` special-casing at `478ba0.c:337,463`.
    Uses `GetTickCount` for TAP auto-repeat (`0x479ca0`/`0x479960`/`0x47a7f0`);
    HELD walking reads the axis flag directly, so it does not depend on the
    wall-clock repeat (a determinism win for the port).
  - **APPLY / commit: `FUN_00485fc0+0x96e` → `FUN_00442a70`** — the EFFECT/apply
    band pass (the SAME one that integrates the butterflies, `0x46cd70:71`).
    `485fc0.c:348`: `FUN_00442a70(in_ECX+0x5215, iVar6, iVar6, 0, 0)` where
    `in_ECX+0x5215` (int*) = byte `+0x14854` (the command block above) and
    `iVar6=in_ECX[0x10]`=`*(entity+0x40)`=the REAL body — an IN-PLACE integrate
    (param_2==param_3==body), gated `local_2c==0`.  This is the ONLY fn that
    commits Arche's real-body position (244 calls; `body_wx==new_wx`, tracking the
    walk **19200→40800→44280→24120**, facing 1=right→3=left).  vel `body+0x18`
    stays 0 the whole walk ⇒ the move is a **direct position write**, not
    velocity-integrated; the observed per-tick step accelerates from rest
    (Δwx ramps +16/tick: 64,80,96,… ) to a ~+240 cap.
  - So freeroam character movement = **AI `0x478ba0` (input→command `+0x14854`) +
    APPLY `0x485fc0`→`0x442a70` (command→position)** — structurally identical to
    the butterfly (`0x47b990`+`0x485fc0`), but the CHARACTER band and the FULL
    `0x442a70` integrator (the port currently has only the open-air butterfly
    reduction).  This RECONCILES finding #3: Arche's AI is indeed not `0x47b990`
    (it's `0x478ba0`), but the apply IS the shared band pass — so `0x46cd70` does
    reach her (as an active band actor), it just never reads the party array
    `+0x4030`.
  - **The invocation site (statically confirmed): the `0x46cd70` band walk, the
    `0x1160` band (32 slots).**  `46cd70.c:38-60` pass 1 walks each active slot
    (`entity+0x1d0 != 0`), pre-steps the body via `0x54e5c0`, then DISPATCHES on a
    per-slot flag: **`entity+0x200 == 0` → `FUN_00478ba0` (character/input AI),
    `== 1` → `FUN_0047b990` (effect/butterfly AI)** (with an override
    `iVar6==0 && entity+0x1f0 != 0 → treat as 1`).  `46cd70.c:66-76` pass 2 calls
    `FUN_00485fc0` for every active slot = the apply.  So Arche in freeroam is an
    ordinary `0x1160`-band actor, dispatched to the character AI — the port already
    mirrors this band order (`game_actor_update`); chip 3 adds the `0x478ba0`
    branch + the full apply.  (Other static callers `0x590410`/`0x58f360` are
    alternate scene-mode band walks, not the in-game path.)  **Port-time nuance to
    reconcile:** finding #2 said control-transfer sets `entity+0x200 = 1`, yet here
    `== 1` routes to the EFFECT AI and Arche provably routes to `0x478ba0` (the
    live capture) — so either the `+0x200` attribution in #2 is off, or the
    `+0x1f0` override / `iVar6` selects her; resolve by reading `entity+0x200`/
    `+0x1f0` for `0xc35a` in freeroam when wiring the dispatch.
  - **Open thread:** the run/jump scancodes (the `0x8a6e80` keybind defaults; jump
    is an action button at inputmgr `+0x124`/`+0x128`, cmd `[4]=0xe`) are needed to
    extend the held-trace walk to capture run+jump per-tick.

### #102 — the freeroam ACTION INPUT map: the producer `0x46a880` action-button slots, the live keybind scancodes (X = `0x2d`, C = `0x2e`), run = a direction DOUBLE-TAP via the event ring; + the JUMP physics (impulse/variable-height gravity, consts captured) (2026-06-11, ckpt 115; jump arc ckpt 116; physics+consts ckpt 117)

Ground-truth from the chip-3b capture (`runs/runjump-gt`, seed-pinned + lockstep
held-axis drive to freeroam; live config field-spec read + Arche's per-tick body).
These are RETAIL facts; the harness side that hasn't cracked the run/jump *trigger*
is a port note in `FRONT.md`/`HANDOFF.md`, not here.

- **The producer `0x46a880` maps action buttons to the input-manager's action slots**
  (right after the 4 direction slots `+0x114..+0x120`, `:1515-1538`), each gated by an
  enable flag and read via the leaf query `0x5ba520(scancode)`:
  - slot **`+0x128`** = `0x5ba520(*(*0x8a6e80+0x558))`, enable `*(*0x8a6e80+0x548)`.
  - slot **`+0x124`** = `0x5ba520(*(*0x8a6e80+0x574))`, enable `*(*0x8a6e80+0x564)`.
  - slot **`+0x12c`** = `0x5ba520(*(*0x8a6e80+0x5c8))`, enable `*(*0x8a6e80+0x5b8)`; also
    a hardwired `0x5ba520(0xf)` (TAB) → `+0x12c` under one branch.
- **The live keybind scancodes (read off the running game; there is NO static default —
  the config god-object `*0x8a6e80` is filled at runtime), with the USER-confirmed roles:**
  `*(*0x8a6e80+0x558)` = **`0x2d` (DIK X) = ATTACK / interact** → slot `+0x128` (AI →
  cmd`[4]=0xe`, gated held > 200 ms; X attacks when the sword is OUT, else interacts —
  e.g. talks to mom); `*(*0x8a6e80+0x574)` = **`0x2e` (DIK C) = JUMP** → slot `+0x124`
  (AI → cmd`[2]=8`; **jump-buffered** — fires on a tap edge); `*(*0x8a6e80+0x5c8)` = `0`
  (unbound — **Z = sheathe/unsheathe sword** is a separate ring action). The control-scheme
  mode `*(*0x8a6e80+0x510)` = **`0`** (normal / double-tap-to-dash, not hold-to-run `==2`).
  **(Corrects the heading's tentative "jump = X" — it is C; X is attack/interact.)**
- **Run (cmd`[0]`=5/6) is a direction DOUBLE-TAP detected via the EVENT RING, not the held
  array.** `0x478ba0` sets cmd 5/6 when `(was-running) || (iVar9 != 0)` where `iVar9 =
  0x479e70(…, action-id 2|4, action-id 2|4, …)` — `0x479e70` matches two ring events for the
  direction action-id (2=LEFT, 4=RIGHT) within the config window `*(*0x8a6e80+0xf8)`, reading
  the ring `*(input-mgr+0x158a4)+0xc` via `0x479960`. The held-array walk (chip 3a) is a
  SEPARATE level path; run layers a ring double-tap on top.
- **The RUN (dash) PHYSICS, captured per-tick (ckpt 118, `runs/runjump-gt/capdash2` — a
  seed-pinned RING double-tap RIGHT injected from the town freeroam, `ids:[4,4]` → two id-4
  ring events in slots 63/62 → `0x479e70` fires → `cmd[0]=6`; the live `hvel`=`body+0x28`
  read off Arche's entity).** In the apply integrator `0x442a70` case-0x75 the run differs
  from the walk in exactly TWO per-entity consts:
  - **RUN cap `in_ECX[0x5664]` = 48000** → dwx cap **±480** (exactly 2× the walk's ±240).
  - **RUN accel is TWO-PHASE.** `442a70:998` selects accel `in_ECX[0x565d]`=**3200** only while
    `hvel < param_3` where param_3 is still the WALK cap 24000 (line 950) before being reassigned
    to 48000 (line 1001); at/above 24000 the accel drops to the default walk accel `in_ECX[0x565c]`
    =**1600**. Captured ramp (per sim-tick, RIGHT held from rest): walk `1600,3200` (cmd0=2), then
    the double-tap latches cmd0=6 → `6400,9600,12800,16000,19200,22400,25600` (+3200/tick to 24000),
    then `27200,28800,…,46400,48000` (+1600/tick to the cap). The brake is the WALK brake −800
    (`local_20`=`in_ECX[0x565e]`, unchanged in the run branch); releasing the dash while still
    holding the dir decays 48000→24000 at −800/tick via the `0x445db0` over-cap path (`+local_18`).
    Same `body+0x28` accumulator + same `0x445db0` clamp-ramp as the walk → only the cap+accel differ.
- **The horizontal velocity accumulator is `body+0x28`** (signed): the capture's `hvel` column
  re-confirms the chip-3a walk port BYTE-FOR-BYTE — `1600, 3200, …, 24000` ramping +1600/tick
  to the 24000 cap (dwx = `hvel/100`), then `-800/tick` on release. `body+0x18` (the VERTICAL
  / jump vel) and `wy` stay 0/52000 the whole flat walk (no vertical motion without a jump).
- **The fresh-press → walk WARMUP is EXACTLY 1 IDLE TICK** (ckpt 168, MEASURED off the clean
  tick-axis re-drive `retail-decomp.osr` reading the engine's own input fields cmd0/lvlR/edgeR).
  On the press tick T the held LEVEL `mgr+0x120` reads 1 and `0x468a20` stamps the rising-edge
  ts `mgr+0x14c`, but the walk command `entity+0x14854` stays 0 — `0x478ba0:182`'s `now-edge_ts
  < 0xb` (11 ms) gate is not crossed in-frame.  On T+1 `now-edge` = the ~16 ms tick step ≥ 11 ms
  ⇒ cmd0=2, hvel 1600, wx moves.  So motion latches on the **2nd** held tick.  (The ckpt-118
  `capdash2` / ckpt-114 `mover-caller` FRIDA captures showed "2 idle ticks" = this real 1 idle +
  a frida flip-axis injection +1: a held entry "flip N" lands at frame N+1's input poll because
  the agent advances on `g_flip_frame`, bumped at the PRESENT after the poll.  Port `CHAR_INPUT_
  REPEAT_DELAY` corrected 3→2.  `findings/freeroam-brake-onset.md`.)

**The full freeroam MOVESET (USER ground-truth, 2026-06-11 — the game owner; the roadmap
for the movement arc, each item to be captured + ported + bit-exact-verified in turn):**
- **Movement is SMOOTH / dampened with INPUT BUFFERING** at various levels — the accel/cap/
  brake ramps (chip 3a) are one face of this; jump + actions are jump/input-buffered. Port +
  validate buffering depth per action, not just the steady law.
- **Dash (run):** DOUBLE-TAP a direction and KEEP HOLDING the 2nd tap (release ends the dash).
  (cmd`[0]`=5/6; the chip-3b ring double-tap didn't fire yet — window/edge to crack.)
- **Down during a dash → SLIDE** (hold to keep sliding). **Down in place → CROUCH.**
- **Up → enter doors + a DEFENSIVE POSE** that stops you faster if held during a dash/walk;
  Up in front of a door triggers a dialogue (dad). (= cmd`[3]`=0xb, the UP held read.)
- **Z = unsheathe / sheathe the sword** (toggle; a ring action, scancode-3 path unbound above
  so Z is the discrete ring id — relates to `0x479ca0(…,0x18..0x1c)` sword-stance arms in
  `0x478ba0:341-374`). **Two distinct POSES/anims for everything by sword-out vs sword-in.**
- **X = ATTACK when the sword is out, INTERACT when not** (e.g. talk to mom). Different attacks
  by holding FORWARD / UP / DOWN while attacking.
- **C = JUMP** — and it FIRES in the flat town freeroam (the earlier "needs a platforming
  scene" hypothesis is REFUTED; ckpt 116, 2026-06-11). The chip-3b captures saw no arc because
  they pressed C only through the HELD-AXIS leaf (`0x5ba520` → held array `+0x124`), which yields
  the **held marker `cmd[2]=8` — consumed NOWHERE by the apply**. The apply `0x442a70` executes
  the jump on **`cmd[2]==7`**, which `0x478ba0:287` sets from a discrete **EVENT-RING** match:
  `0x479960(now,0,800,1,7,…)` scans the ring `input-mgr+0xc` (64×`{id@0,ts@4,flag@8}`) for an
  event whose `id==7` within an 800 ms window with `flag==1`. So a real C press posts ring
  action-id 7 (execute) AND sets `+0x124` (the held marker → `cmd[2]=8` = the variable-height
  hold-to-rise input). **Empirically confirmed:** injecting `ids:[7]` (one ring press, the same
  channel as the Z-advance id `0x24`) at a settled town-freeroam frame makes Arche jump — a clean,
  deterministic parabola from a fully grounded rest (`runs/runjump-gt/capjump-ring2`, two
  byte-identical jumps). The jump arc (per sim-tick, the bit-exact port target): vvel impulse
  **−80000**, then `wy += vvel/100`; gravity is **ASYMMETRIC** — rise decel **+8000/tick**, fall
  accel **+4000/tick** (a floaty fall, ~27 ticks airtime, apex `wy 52000→47200` = rise **4800**),
  ground-clamp at `wy=52000` zeroes vvel. The apex/fall branch is gated by the body+0x38==3
  airborne sub-FSM (`0x442a70:832-877`, the `-20000` vvel threshold) + the impulse/gravity consts
  `in_ECX[0x5667/0x565b/0x565e]` (un-RE'd exactly → the port chip).
- **JUMP PHYSICS RE'd + the move-tuning consts CAPTURED LIVE (ckpt 117, `runs/runjump-gt/capconsts`
  + `capband`).** The per-entity move-tuning is `in_ECX[idx]` = entity byte `idx*4` (the command
  block `+0x14854` = int `0x5215` confirms the scale). Read off Arche's entity:
  - **impulse `in_ECX[0x5667]` = −80000** (set at windup-complete, `0x442a70:837`).
  - **rise grav is VARIABLE-HEIGHT** (`:858-866` selects on cmd[2]): jump **HELD** (cmd[2]≠0) →
    `in_ECX[0x5668]` = **2000** (slow decel = the FLOATY HIGH jump, apex ~38 ticks); **RELEASED**
    (cmd[2]==0) → `in_ECX[0x5669]` = **8000** (fast decel = the SHORT HOP, apex 10 ticks).
  - **the captured arc is the SHORT HOP:** the ring execute `cmd[2]=7` is a ONE-tick event
    (verified: `cmd[2]=7` at one flip, then `cmd[2]==0` the whole rise — `capjump-ring2`), so the
    ring-injected jump never holds → the free grav 8000. A HELD-C jump would use 2000 → much higher.
  - **the walk-tuning indices are CONFIRMED (the ckpt-115 hypothesis PROVEN):** `in_ECX[0x565b]`=24000
    (walk cap), `[0x565c]`=1600 (walk accel), `[0x565d]`=3200 (run accel), `[0x565e]`=−800 (walk brake).
  - **the launch tick samples vvel = −76000, not −80000:** the launch applies ONE fall-grav step
    (the grav was selected from the pre-impulse `vvel==0` = the fall branch): −80000 + 4000 = −76000.
  - **the FALL grav (4000, while `vvel>=0` + the launch tick) is NOT in the move-tuning band
    `0x565a..0x566f`** (all captured) → a GLOBAL/derived gravity (note 4000 = 8000/2 = the free rise
    grav halved). Source un-located → PORT-DEBT(char-jump-fall-grav-source).
  - **METHOD LESSON:** `0x442a70` is a 12 KB shared integrator (walk+run+jump+skills+collision+anim);
    its Ghidra decompile reuses `param_2`/`param_3`/`local_20` for both vertical and horizontal terms
    and has control-flow reconstruction artifacts — an earlier line-by-line read mis-attributed the
    fall grav to `[0x565b]`/terminal to `[0x565e]` (both actually the WALK cap/brake). RE the STRUCTURE
    from the decompile, but pin the VALUES + index→constant provenance with a LIVE const capture, never
    a line-by-line port. The bit-exact 27-tick arc + the captured consts together are the ground truth.
  Ported chip 3b: `src/character.c` airborne integrator (the short hop bit-exact; the held branch uses
  the captured 2000 + the RE'd selection, structural test only). The −20000 threshold at `:847` is an
  ANIMATION sub-state transition (rise→apex anim), not a physics term.
- **HELD high-jump VALIDATED + two more mechanics found (ckpt 117, `runs/runjump-gt/capheld`).** Held C
  via the leaf (held-trace scancode `0x2e` → `cmd[2]=8` the whole rise, confirmed) + the ring id-7
  execute. The rise is **+2000/tick** (the floaty grav) and matches the port's held model **BIT-EXACT
  for 16 ticks** (`test_character_jump_held_rise`); apex rise **10400** vs the short hop's 4800. Two new
  facts:
  - **a town CEILING clamps the held apex** (~tick 16, wy≈41600): the `wy += vvel/100` relation BREAKS
    (the step shortens, vvel jumps −46000→+2000), i.e. a vertical collision clamp by `0x54e5c0` — NOT a
    jump-physics term. The flat-ground port has no ceiling → keeps rising (= PORT-DEBT(char-collision-mover)).
  - **terminal fall velocity = 64000**: the held fall plateaus at exactly 64000 for 8 ticks while still
    descending (`vvel = min(vvel+4000, 64000)`). Ported as `CHAR_JUMP_FALL_TERMINAL` (the short hop is
    unaffected — it reaches exactly 64000 at the landing tick). Source un-located, like the fall grav
    (64000 = 16·4000) → PORT-DEBT(char-jump-fall-grav-source).
- **The jump WINDUP is RE'd + PORTED bit-exact (ckpt 119, `0x442a70:834-841` = case 3 sub-state 0).**
  The execute (`cmd[2]==7` → `0x426f50(body,3)` sets `body+0x38`=3 main / `+0x3a`=0 sub / `+0x3c`=0
  counter) enters the airborne state IMMEDIATELY but the body stays STATIONARY (`vvel`=0) while the
  counter increments once per tick; the IMPULSE fires on the tick the counter exceeds 4 (the 5th),
  advancing to sub-state 1. So there are **exactly 4 stationary windup ticks** (a launch-anticipation
  crouch, ~8 flips) between trigger and launch. GROUND-TRUTHED from the `bstate` (`body+0x38` = main |
  sub<<16) field of `capjump-ring2`: flips **4602-4609 = (main 3, sub 0, vvel 0)** = the 4 windup ticks,
  flip **4610 = (main 3, sub 1, vvel −76000)** = the impulse (no fresh capture — the existing capture's
  `bstate` reveals it; `jump_arc.py` had keyed on `vvel!=0` so it was invisible to the arc extraction).
  `0x426f50` resets sub+counter to 0 on entry (a 3-write setter), so the windup count is independent of
  prior state. Ported: `character.c` adds `jump_sub`/`jump_ctr` (mirror `body+0x3a`/`+0x3c`) + the windup
  branch; `CHAR_JUMP_WINDUP_THRESH`=4; `test_character_jump_windup` asserts the 4-tick count + the impulse
  tick bit-exact. The real sub-states 1/2/3 (transient/rise/fall anim bookkeeping) collapse to the port's
  vvel-sign branch; the main-state-4 landing recovery is subsumed by the flat ground clamp.
- **Dash (run, cmd`[0]`=5/6) is ALSO ring-sourced** (the same harness gap): `0x479e70` matches a
  direction DOUBLE-TAP in the ring (action-id 2=LEFT / 4=RIGHT within `*0x8a6e80+0xf8`), so the
  held-axis injection (which only sets the held array) can never trigger it. To ground-truth the
  dash, inject two direction ring presses within the window then hold (`ids:[4],…,ids:[4]` + the
  held axis). (So the town freeroam IS a valid context for jump/dash — they just need RING
  injection, not held-axis; the chip-3a WALK remains the only HELD-array town mover.)

### #103 — the town intro → freeroam is a 3-ROOM chain (arrival `0x334be` → house `0x334c8` → errands `0x334dc`, light room-key swaps with NO second `game_enter`), and player control is `entity+0x200 == 0` (the char-AI path) — NOT `+0x200=1`; the errands room IS the freeroam ("PLAYER!" + HUD) (2026-06-11, ckpt 122; USER-confirmed "house with mom & dad, run errands, short dialogue at start"; corrects #101's "same scene" + "+0x200=1 transfer", resolves the ckpt-114 polarity open)

Harness verification of the Phase-2 control hand-off (`plans/controllable-arche-faithful.md`):
seed-pinned `--lockstep --no-turbo` retail, the PROVEN ckpt-112 nav (Z-spam from `game_enter`,
incl the two `id=3` LEFT presses @830/865 that pass the new-game submenu) extended to flip 8392,
under a per-Flip field spec (`tools/flow/control_handoff_fields.json`) reading off
**`room_state = *(*(0x8a9b50)+0x2784)`**.  Artifacts: `runs/control-path-gt/` (`nav.jsonl`,
`errands-walk.jsonl`, `cap/call_trace.jsonl`, frames; montage on the feed).

- **The path is a 3-ROOM chain — the static RE's room sequence is CONFIRMED.**  The committed
  room-lookup key at **`room_state+0x4024`** (written by `FUN_00402030` from the map sub-object
  `*in_ECX+0x900`, staged by `FUN_00401d40(key,p2,p3)` → `*in_ECX+0x900/904/908`) swaps:
  **`0x334be` (town arrival, flip 1430/tick 1) → `0x334c8` (house, flip 3661/tick 1103) →
  `0x334dc` (errands, flip 4270/tick 1406)**.  The stager `0x401d40` fired exactly twice
  (`staged_key 0x334c8`@flip 3659, `0x334dc`@flip 4268 — 2 flips before each commit).  Companions
  `+0x4028/+0x402c` carry the p2/p3 words.  The story-flag table is `*(room_state+0x40ac)` (scanned
  by `FUN_0041e2f0` for key `0x5f76805` etc.).
- **It is a LIGHT room-key swap, NOT a full map reload — reconciling #101's "no reload".**  Only
  ONE `game_enter` (`0x59f2c0`) fires (flip ~1429), and `room_state+0x200c` (leader slot `0xd1dcc58`),
  `slot+0x9f4`→entity (code `0xc35a`), `+0x40ac` (flag table), and `entity+0x158a4` all hold
  CONSTANT pointer values across both room swaps.  So #101 was right that there's no second
  `game_enter`/reload, but wrong that it's the "SAME scene" — the room KEY does change (3 distinct
  scenes); the engine swaps the room without tearing down room_state/entities.
- **Player control is `entity+0x200 == 0`, NOT `+0x200 = 1` — the ckpt-114 polarity open is
  RESOLVED empirically.**  In the errands room, injecting a HELD-AXIS walk drove Arche's leader-chain
  body: held-RIGHT (flip 4400-4900) ramped `wx 19200→73800` (facing 1) on the exact ported walk
  accel/cap, held-LEFT (5000-5500) back to `14640` (facing flips 1→3) — i.e. **fully player-
  controllable while `entity+0x200` reads 0 and `entity+0x158a4` (input-mgr) is non-null** the whole
  time.  This matches `0x46cd70`'s band dispatch (`+0x200==0` → char AI `0x478ba0`, which reads the
  held axis; `==1` → effect AI `0x47b990`).  So #101's claim that the transfer "flips `+0x200=1`
  (sole-active)" to grant control is WRONG for the first freeroam: the `0x41e070`/`0x4c6830`
  `+0x200=1` setters are a LATER/different control point (party-member / end-of-day, the `4d7d80`
  sites B `:719-733` flag 0x140 / C `:882-896` resume==3), not the entry to player movement.
- **The errands room `0x334dc` IS the freeroam — = ckpt-112's "PLAYER!@4500".**  Captured frames
  show the room as a multi-floor HOUSE INTERIOR (mom/dad/shopkeeper) with the **"PLAYER" marker over
  Arche + the full HUD (portrait, "Arche Lv1", HP, item bar)** — the player-controlled state.  This
  is exactly the #101 "PLAYER! prompt + HUD @ flip ~4500" observation, now correctly located: it is
  the errands room reached via the 2 room-key swaps, NOT the arrival scene.  USER-confirmed: "the
  scene is a house with mom and dad and you run some errands and there's short dialogue at the start."
- **Why Z-spam STALLS at errands (and why that's the signal).**  The arrival (0x334be) + house
  (0x334c8) are Z-advanced cutscenes (cleared flip 1430→4270), but the errands room does NOT auto-
  advance on Z — it is freeroam gameplay (the player must walk/interact to finish the errands), so
  dense Z alone plateaus there (`room_key` constant `0x334dc` flip 4270→end).  The stall IS the
  "you now have control" boundary.
- **Offsets (off goldens, read at `room_state = *(*(0x8a9b50)+0x2784)`):** `+0x200c` leader slot ptr;
  `slot+0x9f4` entity, `slot+0x9f0` handle, `slot+0x9c4` active; `+0x4024/4028/402c` committed
  room-key triple; `+0x40ac` story-flag table (`{key,val,?}`×count@`+0x600`); entity `+0x1d4` code
  (`0xc35a`), `+0x200` control flag (0=char-AI/controllable), `+0x158a4` input-mgr/AI-script ptr,
  `+0x40` body (`+4` wx / `+8` wy / `+0x2c` facing).  Global game-mode `*(*(0x8a9b50))+0x1030` = 2.
- **OPEN:** (a) the LATER `+0x200=1` transfer (after the errands complete → town `0x334be` flag-0xd2
  → Sana scene) — reaching it needs a richer nav (walk-to-trigger / interact), not Z-spam.  (b)
  whether the char-AI is actively SUPPRESSED during the arrival/house cutscenes (held-input not
  tested there) or just un-fed — i.e. is "control transfer" a gate flip or merely "the errands scene
  stops scripting her".  Both refine the port model but don't change the result: the faithful
  controllable-Arche target is the errands room `0x334dc`, control via the char-AI (`+0x200==0`,
  `character_step` reading live `axis_held`), reached by chaining the 3 room scripts.

### #104 — sheet SURFACES are destroyed + reallocated mid-game (room swaps / scene churn): a DDraw surface pointer is NOT a stable sheet identity; only `(resource_id, frame)` → content is stable (2026-06-13, ckpt 126)

- **The fact.** The engine tears down `ZDDObject`s during play via the dtor
  `FUN_005b9390` (Releases `+0xac` com_back, then `+0x2c` com_primary, decrements
  the parent's open-object count) and builds NEW cels whose surfaces land at
  RECYCLED heap/DDraw addresses.  Observed (proxy dtor hook, nav → house freeroam):
  destruction bursts of blitted-from surfaces at flips **652** (newgame menu
  teardown) and **2495 / 2926 / 3065** (the town-intro room-script chain), ~400+
  total by the house scene.
- **The consequence (how it was found).** The capture proxy's ptr-keyed
  once-per-surface sheet grab went stale across a room swap: house-scene blits
  recorded town-era sheet fingerprints (a 640×480 all-WHITE dialog-panel surface,
  Arche's old bank), reconstructing as white "holes" + sprite fragments — 79/509
  blits on the house frame referenced dead surfaces.  Fix = evict on the dtor
  (`tools/capture_proxy/engine_hooks.h`); writeup in `plans/trace-studio-v2.md`
  "RESOLVED (ckpt 126)".
- **The rule.** Treat `(resource_id, frame)` (the `0x418470` registry identity) as
  the durable sheet identity; treat surface POINTERS as per-lifetime handles that
  die at `0x5b9390`.  Content per `(res, frame)` is load-stable; the surface
  object carrying it is not.

### #105 — frame composition is NOT always a full redraw: the newgame-menu scene draws ONLY its panels over a `0x5b9410` backbuffer zero-fill at the scene transition, and its dialog boxes run a multi-frame GROW animation (an expanding border each frame); the title redraw clears the compose surface EVERY frame through the same fn (2026-06-13, ckpt 127)

- **The fact (proven by the M4d `--validate` real-backbuffer snapshots).** The
  engine's compose surface is zero-filled by `FUN_005b9410` (Lock + memset 0 +
  Unlock, the port's `zdd_object_clear`): once per frame during the title
  redraw loop, then in a burst at scene transitions (boot flips 1-4, the
  title→newgame-menu swap).  After the menu transition the scene does **NOT**
  repaint the screen — it draws only its panel/text widgets and relies on the
  transition clear for the black background.  A real backbuffer snapshot at
  flip 800 (between `newgame_enter` @652 and `prologue_enter` @1000) shows the
  menu panels over pure black.
- **The grow animation (the "nested borders" evidence).** The menu's center
  dialog box animates OPEN over several frames, each frame drawing its border
  at a larger extent.  Retail never shows the intermediate rings because each
  is wiped before the next; any renderer that accumulates draws WITHOUT the
  clear shows the whole onion (the USER-flagged "menu CLIPPED artifact" —
  which was never a clip bug at all).
- **The box identified (frame-scrub, same capture).** The center box is the
  **Game Difficulty sub-dropdown** (`1:Easy/2:Normal/3:Hard/4:Expert`, fully
  open at ~flip 791); flip 800 caught it mid-CLOSE after the nav's Z selected
  Easy (empty shrinking frames at ~796/801/806/811, gone by ~821).  Menu
  sub-windows are the SAME gated pop-in widget as the dialogue bubble
  (quirk #97): **content renders only at full scale** — the open/close ramp
  draws an empty panel frame.  A sub-second blink in normal play; perfectly
  normal retail behavior (USER flagged it off the frozen snapshot).
- **The rule.** "A SotES non-empty frame is a full redraw" (the osr_view
  self-contained-render result) holds for the title/town scenes but NOT for
  the menus: correctness requires replaying the CLEAR as an ORDERED draw.
  Captured as `OSR_CLEAR` (proxy hook at `0x5b9410`, filtered to the tracked
  compose surface — the engine also zero-fills offscreen panel sheets through
  the same fn, which must NOT wipe the frame).

### #106 — the dialogue BOX POSITION is the SPEAKER's world pos projected through the camera (`0x49c640` over `0x490b90`), clamped to `[0x20, 0x260-W]` in x and placed above the head in y; the box TRACKS the camera, and the speaker MOVES per line (2026-06-13, ckpt 131)

- **The formula (`FUN_0049c640`, the speaker-anchored `param_6 != 0` branch).**
  The box top-left is computed from the speaker entity's body sub-object
  `iVar2 = *(speaker+0x40)` — its world pos `(+4, +8)` projected to screen via
  `FUN_00490b90(wx, wy, …, param_9=1)`:
  `scr_x = wx/100 - cam->0x60/100`, `scr_y = wy/100 - (cam->0x5c + cam->0x74·100)/100`
  (TWO separate truncating /100 divisions, NOT `(wx-cam)/100`).  Then
  `box_x = clamp( (sprite_w/200 - W/2) + scr_x, 0x20, 0x260-W )` and
  `box_y = (metric_14/100 + spk+0x1c) - H - 0x30 + scr_y` (above the head); a
  flip-below branch (`box_y < 0x40` when `param_8 != 0`) re-places it under the
  speaker but is DEAD for the town intro (`box_y >= 148`).  `cam` = the live view
  object `*(*0x8a9b50 + 0x104c)` — the SAME object the port's `mr_camera`
  (`off34/4c/5c/60/64/68/74`) and `0x490f30` tile walk already model.
- **The box TRACKS the camera + the speaker MOVES per line.** Box position is
  `(speaker_world - camera)`, so it follows BOTH: arrival L1-L8 sit at cam 12800
  (settled), but L9 ("Mom! Dad! c'mon!") Arche RUNS AHEAD to world 73104 and the
  camera follows RIGHT to 28000, shifting L9/L10's box; the house room is cam
  89600, errands cam 0/16000.  So the box (x,y) is NOT a constant — it is per-line
  and per-camera (the ckpt-130 "hardcoded (174,148)" was only the L1 value).
- **The per-CHARACTER body constants (HARNESS-CAPTURED, `runs/box-pos-inputs`,
  the `0x49c640` field-spec).** The whole town cast share `sprite_w = 2000`
  (→ center half-offset 10), `metric_14 = 0`, `+0x20 = 32`; the child Arche
  differs in `+0x1c` (-8 vs the adults' 0 — her head sits 8px lower, so her box
  drops 8: arrival L2 box_y 160 vs Father's 148) and `metric_10` (5600 vs 7600,
  the dead flip term).  `W = 0x198` (408), `H = 0x70` (112), `param_8 = 1` for
  every captured line.
- **Both clamps fire in the real data.** box_x = 32 is the left clamp `0x20`
  (errands Arche, arrival L10 Mother under the panned camera); box_x = 200 is the
  right clamp `0x260-W = 608-408` (arrival L9 Arche, every house adult).  So the
  clamp is load-bearing, not cosmetic — porting the LOGIC (not baking the result)
  is what reproduces the off-screen-speaker cases.  Formula verified bit-exact
  against all 18 town-intro lines (port-side `dialogue_box_position`, ckpt 131).

### #107 — the dialogue box is PERSISTENT across a conversation: a SAME-speaker page advance keeps it open (body re-types on the next tick, gap 1t), but a SPEAKER CHANGE closes it ~9t then re-opens, and the typewriter is 1 char / 5 ticks with an INSTANT skip (2026-06-13, ckpt 134)

Read straight off `retail.osr` (the rendered body-text glyphs per sim-tick,
colour `0x3e537d`; `tools/trace_studio2/dialogue_timeline.py`) over the town
arrival dialogue — retail ground truth, not the port's behaviour:
- **The typewriter is `1 char / 5 ticks`** (a normal char's reveal grade is 5
  sim-ticks; a SPACE reveals in 1 — e.g. L5 'I'+5t→' '+1t→'w').  The SKIP is an
  **instant `reveal → total` jump in ONE tick** (L0 tick 671→672: 3 chars → all
  63).  Retail's nav types a few chars then presses confirm to SKIP, holds, then
  presses again to ADVANCE — ~2 confirms/line.  (So note #4's "port reveals text
  earlier" was the port's `0x24`-SPAM skipping the instant each line armed, NOT a
  reveal-rate difference — the rate + instant skip were already faithful.)
- **A SAME-speaker page advance KEEPS the box open** — the speaker NAME persists,
  only the body clears and re-types from the very next tick (gap 1t).  retail.osr
  arrival L3→L4→L5 are all Arche: each advance is a 1-tick body reset, the name
  unbroken, no pop-in.
- **A SPEAKER CHANGE OVERLAPS a closing + an opening box.**  The new line's box
  starts OPENING (behind) while the old line's box is still CLOSING (shrinking, in
  front) — the two coexist for ~9 ticks (USER studio note, tick 696).  The old
  box's TEXT clears the flip after the advance (retail L0 Father full through tick
  696, text blank 697+), and its frame pops OUT while the new box grows; the new
  NAME appears at tick 706 (= advance+10) and the body types from 707 (advance+11).
  The new box's re-open is FASTER than the first box of the conversation: the
  first box SLIDES in over ~15t (a single cel moving from the speaker to the
  anchor, tick 645→660, content gated at the end), a mid-conversation re-open
  grows in place over ~10t.  Every arrival speaker change is **advance+11t to the
  next line's first char**, uniformly.
- **Port model (ckpt 134), DRAWCALL-EXACT (read off retail.osr with
  `tools/trace_studio2/draw_probe.py`, the ordered-drawcall region probe):**
  - OPEN: every box spawns at `DIALOGUE_OPEN_SCALE0` (200) and grows +50/update
    (centered scale, `dialogue_scaled_rect`) to 1000 — ~16 updates.  `dialogue_arm`
    (first box) spawns at 0 (20 updates; the entrance), `dialogue_reopen` (speaker
    change) at 200.
  - CLOSE: the OLD box shrinks `DIALOGUE_CLOSE_STEP` (-40)/update from 1000 and is
    removed below `DIALOGUE_CLOSE_MIN` (160) — ~21 updates (`dialogue_close_step`).
  - Z-ORDER: the OPENING box draws IN FRONT (`render_dialogue_box` draws the
    `cutscene.closing` box first = behind, the main box on top).
  - LINGER: the old box stays FULL (text shown) behind the opening box until the
    new box has passed half (`cutscene_step` gates the close on `box->scale > 500`),
    then closes — the ~6t linger + the body clearing one flip after the advance.
  - NAV: a speaker-change advance fires at `advance_tick - 6` (the confirm spawns
    the new box ~6t before the old box's body-last-shown).
  - SAME-speaker advance: `dialogue_set_text` (no re-pop), the re-text DEFERRED one
    tick via `cutscene.pending_keep`.  The word-wrap KEEPS the trailing space
    (retail renders it) so the body is byte-identical.
  - **VERIFIED drawcall-per-drawcall** (draw_probe, port vs retail.osr): every
    box-frame cell (dest rect = position + scale) matches across EVERY arrival
    speaker change — L0->L1 28/28, L1->L2 28/28, L2->L3 29/29, L5->L6 33/33 ticks
    EXACT.  Per-tick (name,body) 322/323 (the one miss, tick 884, is a
    retail-coalesced flip).

### #108 — the dialogue PORTRAIT cross-fade (`0x49c910`): the incoming bust fades in over ramp_b idx 0→18 but HOLDS idx 0 for TWO opening ticks (the cross-fade state arms one tick AFTER scale==1000), and on a speaker change the OUTGOING bust DISSOLVES out (reverse ramp idx 18→0) at its old anchor (2026-06-13, ckpt 135)

Read off `retail.osr` with `tools/trace_studio2/draw_probe.py` (the portrait blit's
per-tick blend descriptor — the alpha primitive `0x5bd550`, the bust at the box's
portrait anchor; each ramp step is a distinct captured BLEND LUT) — retail ground
truth, drawcall + LUT exact:
- **FADE-IN (the new cel, `0x49c910` state 1, fade `f` < 0x1f5):** the blend index is
  `(f*0x14)/500` (idx 0..18 even steps), opaque once idx > 0x13; `f += 0x32` (50) per
  update once scale==1000.  BUT the counter does NOT advance on the FIRST fully-open
  tick: the cross-fade state `uVar1` (`+0x2e`) is still 0 there, so `0x49c910` returns
  early WITHOUT the `f += 50` — the portrait renders the dimmest step (idx 0) for TWO
  ticks, THEN ramps.  retail.osr L0: idx 0 at ticks 660+661, then 2,4,..,18 (662-670),
  opaque at 671.  Every arrival line fades in identically (LUT-byte-identical
  port↔retail, 13/13 portrait ticks).  Without the arm tick the port advanced one step
  early (idx 2 at 661 = the USER's ckpt-134 "portrait slightly less dim", maxd 17 — a
  uniform 1-ramp-step over-brightness).  Ported: `dialogue_box.fade_armed` (`dialogue.c`
  `dialogue_step` gates the `portrait_fade += 50` on a prior arm tick).
- **FADE-OUT (the old cel, `0x49c910` state 1, f >= 0x1f5, or the state-2/3 fade-out):**
  on a SPEAKER CHANGE the PREVIOUS speaker's bust dissolves out via the REVERSE ramp
  (idx 18→2, the SAME ramp_b LUTs as the fade-in played backwards — verified LUT-exact)
  at its OLD box anchor while that box is still full-scale, THEN the box closes.
  **Window (drawcall+LUT-exact, CONSISTENT across every arrival speaker change):
  `[advance_press − 2, advance_press + 6]` (9 ticks, idx 18,16,..,2), the bust GONE at
  `advance_press + 7` — the tick the box starts shrinking.**  retail.osr (matched nav):
  L0→L1 press 690 → fade-out 688-696, gone 697 (Father @150,76); L1→L2 press 735 →
  733-741, gone 742 (Arche @70,88); L2→L3 press 780 → 778-786, gone 787 (Mother @38,76).
  **The fade-out LEADS the advance press by 2 ticks** — i.e. it is decoupled from the
  box-frame overlap/close, which the port triggers AT the press (the box-frame 28/28
  match used the `advance_tick − 6` nav).  So a faithful port can NOT just fade the
  closing-box snapshot from the press tick: the first 2 fade-out ticks (idx 18,16) land
  while the OLD box is still the MAIN box, before the advance is processed.
  **MECHANISM RESOLVED (ckpt 135).** The 2-tick lead is NOT a separate trigger — retail
  **processes the advance ~2 ticks BEFORE the new box opens**: it arms the OLD box's
  reverse-ramp fade-out immediately, while the new box's re-pop has a ~2-tick setup
  latency.  Evidence: the box-frame transition is byte-tick-aligned port↔retail (new-box
  cells grow at `advance_tick−6`, old box closes at `advance_tick+1` — retail box res is
  **0**, not the port's 1110; the ckpt-134 28/28 holds), but the portrait fade-out leads
  it by 2 (`[advance_tick−8, advance_tick]`).  `0x49c910` is **__cdecl** (`param_1` at
  `[esp+8]` → Frida `args[0]`): the cross-fade STATE is a u16 at `+0x2e` (1 = fade-in,
  2/3 = the f-decrementing fade-out, 0 = idle), the fade counter f at `+0x30`; the old
  box re-arms state 2/3 on the speaker change.  **The port processes the advance AT the
  box-open (no latency), so it can't fade the 2 leading ticks** (the old box is still the
  MAIN box, opaque).  **PORTED + DRAWCALL+LUT-VERIFIED (ckpt 136):** a coordinated change —
  (1) process the speaker-change advance 2 ticks earlier (nav `−8` not `−6`,
  `dialogue_timeline.py`), (2) DELAY the new box's re-pop 2 ticks (`cutscene.c`
  `reopen_delay`/`CUTSCENE_REOPEN_DELAY`: the main box is hidden, the closing-box snapshot
  dissolves, then ARM_REOPEN fires — so the box-frame stays at `advance_tick−6` = 28/28
  preserved), (3) the closing box renders the reverse ramp via `dialogue_arm_fadeout` +
  `dialogue_fadeout_step` (`portrait_fade` 450→0, idx 18→2 then `DIALOGUE_PORTRAIT_GONE`).
  **Verified off the two seed-pinned `.osr` (`tools/trace_studio2/portrait_fade_probe.py`,
  the portrait blit's per-tick BLEND ref → ramp idx): the port matches retail TICK-FOR-TICK
  on ALL THREE arrival speaker changes** — L0→L1 idx 18,16,..,2 over [688,696] gone 697;
  L1→L2 [733,741] gone 742; L2→L3 [778,786] gone 787 (the per-side BLEND ref numbers differ
  by a constant — the same `ramp_b` LUTs — but the idx is identical).  Recon montage:
  differ_px=0 at the mid/late dissolve ticks (690/692/694/696/697), the only residual a 1px
  ≤1-LSB cross-side sheet sample on the opaque pre-dissolve bust (present with or without the
  fade-out — `PORT-DEBT(osr-sheet-dhash-xside)`, the standing accepted noise).

### #109 — the town-intro script (`0x4d7d80`) is a FLAT beat sequence: dialogue lines INTERLEAVE with non-dialogue beats (camera pan / actor run-off / wait timer / scene fade), each pumped to completion by the beat-runner `0x439690` before the next; the arrival→house transition is built from them (2026-06-14, ckpt 137)

The cutscene is NOT pure dialogue — `0x4d7d80` (case `0x334be` arrival, `0x334c8` house)
is a straight-line list of ops, each followed by `0x439680`→`0x439690` which BLOCKS
(returns 6 = "not done, come back next frame") until that op's beat completes, then falls
through.  The beat TYPE is `in_ECX[8]` (script ctx `+0x20`); `0x439690:1128` switches on it
for the completion gate:
- **DIALOGUE** (`0x49d6e0` sets up the box; gate = the box awaits a confirm).
- **CAMERA PAN** `in_ECX[8]=3` (`+0x20==3`): sets the view TARGET from `in_ECX[0x14]/[0x15]`
  (tgt_x/tgt_y) + cap `in_ECX[0x16]` (speed); gate `0x439690:1133` = **`cur_x==tgt_x &&
  cur_y==tgt_y`** (the `0x43d1d0` easer settled).
- **WAIT timer** `in_ECX[8]=6`: `in_ECX[0x15f]` (`+0x57c`) counts down 1/sim-tick
  (`0x439690:1083`); gate = it hit 0.
- **SCENE FADE** `in_ECX[8]=2`: arms the reveal/cover iris grid (`scene_fade`, quirk #95).
  **The ARM (`0x439690:555-563`, triggered by `in_ECX[9]`):** grid (`*(0x8a9b50)+0x1040`)
  `+0xc` = MODE = `in_ECX[0xa]` (=`in_ECX[10]`; **1 = reveal/from-black**, **2 = cover/to-
  black**), `+0x1c` = SPEED = `in_ECX[0xb]` (=1000), `+0x10` = VARIANT = `FUN_005bf505`
  (the LCG) `(rand*3)>>15` in {0,1,2} — i.e. the variant is an RNG DRAW, one per arm
  (the same arm the establishing town reveal uses).  Gate (case 2) = the grid settled
  (`+0x24` cleared when the grid `done` flag sets, `:1125`).
- **ACTOR RUN-OFF / EMOTE** (`0x402730` arms a type-1 MOVE beat = target x at actor `+0x15b70`,
  y `+0x15b6c`; `0x401e60` a type-2 emote = cmd-kind-2 "turn to face dir N" at actor `+0x15b64/+0x15b74`)
  into the script's 32-slot actor-beat pool (`+0x2fc + i*0x14`); the actor update `0x46cd70` (`:1099`)
  steps them.  **BOTH overwrite the beat type to `in_ECX[8]=4`** (`0x402730:54` / `0x401e60` `*(in_ECX+0x20)=4`),
  so the following `0x439680` is the case-4 actor-WAIT — the script BLOCKS on the actor command completing.
  Two instances in the town intro: the arrival L7→L8 run-off (below) and the **house L5→L6 TURN**
  (`0x4d7d80:1163-1184`): after house L5 ("…I'll be countin' on you") `0x401e60(Arche,1)` arms Arche's
  turn, the case-4 wait pumps it (off retail.osr res 0x570: cels 158@4t→7@4t→idle 0, ~8t at screen
  354,336), THEN L6 ("I will, I promise!") opens — so the turn is a BLOCKING beat between the two lines,
  not concurrent (the port models it as house L6's `CS_BEAT_ACTOR_TURN` lead beat, ckpt 151).

**The arrival→house transition, decoded + MEASURED off `retail.osr` (matched-cadence nav):**
- **L7 "Cool!" (Arche, adv sim-tick 982) → L8 "Mom, Dad, c'mon!" (start 1149) = a 167-tick
  gap.**  Script (`0x4d7d80:215-235`), traced exactly: set the CAMERA command (`in_ECX[0x13]=1`,
  tgt `in_ECX[0x14]/[0x15]`=(28000,12800), cap `in_ECX[0x16]`=400, beat type `in_ECX[8]=3`),
  THEN `0x402730(Arche, +32000)` — which arms Arche's type-1 MOVE beat (run to body+32000 =
  world 73104 = L8's anchor) **AND OVERWRITES the beat type `in_ECX[8]=4`** (`0x402730:54`,
  `*(in_ECX+0x20)=4`).  So the `0x439680` at `:229` is **case 4, not case 3** — the camera is
  NOT waited on.  **The camera is a FIRE-AND-FORGET command:** `0x439690:623-641` reads the
  flag, sets the view target (`view+0x6c/+0x70`), and **clears `in_ECX[0x13]` (one-shot)**; the
  `0x43d1d0` easer then pans concurrently — read off the draw stream a town tile's `dst.x` slid
  −148px over ticks ~982→1031 (12800→~28000, the easer's −4px/tick cruise at cap 400) then HELD,
  settling ~53t.  **Case 4 (`0x439690:1137-1143`) loops the 32-slot actor-beat pool and is DONE
  only when NO slot is in active-move substate (`+0x300==1`)** — i.e. it waits for the Arche
  RUN-OFF (the actor mover `0x46cd70`→`0x54f980`) to finish, ~117t (the gap 167 − the wait50).
  THEN the script's WAIT `0x32`=50 (`in_ECX[8]=6`, the `+0x57c` timer), then L8's `0x49d6e0`
  opens the box.  So the 167t gap (L7adv → L8 first-glyph, MEASURED) = the case-4 RUN-OFF
  completion + wait50 + the box POP-IN (~20t; L8 opens fresh like L0, and the port reproduces
  L0-L7's pop-in 1:1).  The camera just rides along.  The run-off duration (= 167 − 50 − 20 =
  ~97t) is the ACTOR MOVE STEPPER (`0x54f980`, the cast), so it stands in for
  `PORT-DEBT(cutscene-party-chars)` — the same cast the baked run TARGET `spk_wx=73104` does.
  **VERIFIED off a port `.osr`: L8 first-glyph lands tick 1150 (retail 1149); L9 1190 (==),
  house L1/L2/L3 1398/1448/1493 (all ==).  The one residual is house L0 (+8t): the cover fade.**
- **L9 "Hmhm!" (Mother, adv 1224) → house L0 "So this is our new house?" (start 1372) = a
  148-tick gap.**  Script: after L9 a WAIT `0x14`=20 + a fade-to-black (`in_ECX[8]=2`,
  `[0xd]=3`, `:267-282`), then `0x49cd70` box teardown + `0x401d40(0x334c8,…)` stages the
  house key + `return 2` (commit `0x402030` → `+0x4024`), the house case re-dispatches and
  OPENS with a fade-from-black (`in_ECX[8]=2`, `[0xd]=2`, `[0xb]=1000` — the SAME params as
  the arrival's establishing reveal at `:56-63`, confirming the USER's "same effect as the
  intro town pan" note) + a WAIT `0x32`=50, then house L0.  So the room SWAPS mid-transition,
  bracketed by a fade-OUT (arrival exit) and a fade-IN (house entry) — note #6/#7.

**The transition FADES, read off the draw stream (ckpt 138, `draw_probe.py`/per-column
cell census of `retail.osr`):**
- **Both the arrival-exit COVER and the house-entry REVEAL are variant 0 = CENTER-OUT**
  (the seed-pinned capture): the cover's fading front starts at the middle rows (57-63,
  `half`=60) at tick 1234 and grows OUTWARD at +4 rows/tick (mode-IN `rows`=4), full black
  tick 1259; the reveal opens a clear window at the centre (tick 1261) growing out, clear
  ~tick 1300.  The variant is genuinely the RNG draw `(rand*3)>>15` (`0x439690:563`, no
  override) — retail just rolls 0 at both arms under the pinned seed.  The cells DO age
  (alpha `bmode=1`) over ~10 ticks — it is NOT a hard wipe (the ckpt-137 "al=0" read was
  the proxy's `res=0` on the alpha blit, not alpha=0).  The port's LCG is aligned at
  game_enter (its establishing reveal also rolls 0, quirk #94) but DRIFTS by these arms
  (rolls 1 = edges-in) because the unported cast consumes the LCG in between →
  `PORT-DEBT(cutscene-fade-variant)`, a center-out stand-in.
- **The box CLOSE overlaps the cover, in front of it.**  On L9's advance (tick 1224, its
  name tab — the dialogue-mode marker — vanishes) the box shrinks out over ~20t (frame
  cels 30→3, gone ~tick 1246), rendered IN FRONT of the cover (drawcall z-order: dialogue
  after scene_fade; `draw_probe` BOX>fade through tick 1245).  The cover overlaps it
  (arms tick 1234, mid-close).
- **The exit pre-cover WAIT 0x14=20 elapses in ~10 SIM-TICKS** (advance 1224 → cover-arm
  1234), i.e. the `+0x57c` wait-timer (`0x439690:1083`, −1/beat-runner call) runs ~2×/sim-
  tick in the EXIT context — yet the house-entry WAIT 0x32=50 maps 1:1 (~50t: reveal
  settle ~1300 + wait50 + box pop-in ~20 → house L0 first-glyph 1372).  The 2× exit anomaly
  vs the 1× house wait is NOT yet pinned in the decompile (0x40c380 calls the script once/
  frame, flips are ~1:1 with ticks here); `cutscene.c` calibrates the exit wait to 10t from
  the draw stream (a flip-vs-tick rate detail, quirk #99 family).  At the old 20 the port
  armed the cover at advance+20 — after the closing box had shrunk away (no box over the
  cover) AND landing house L0 +8t late (L1+ stay matched, they are nav-anchored) — the two
  ckpt-137 residuals.  Fixed: cover var-0 + box-over-cover + house L0 +8t→−2t, tick-1:1.
- **The cinematic LETTERBOX is TOWN-ARRIVAL-only — retail DROPS it at the arrival→house room swap.**  Off
  `retail.osr` the letterbox bars (res 0x583, the 64px top/bottom, low draw `seq`) are present through the
  whole arrival (t1190-1245) and GONE in the house (t1291+, the house dialogue renders bar-free); they vanish
  under the cover at the room swap (~t1260).  (The top-row res-0x583 cells seen DURING the cover/reveal at
  t1246-1290 are the FADE grid's edge-black, not the letterbox — center-out clears the edges last.)  The port
  armed the letterbox once at `enter_game` and never disarmed it (`PORT-DEBT(ingame-letterbox)`); ckpt 138
  gates `letterbox_render` on `g_loaded_room_key == CUTSCENE_ROOM_ARRIVAL` so the house/errands render bar-free
  (USER studio note, tick 1293).

### #110 — the town BUTTERFLIES (`0xe29a`) render `cel = frame_base + 16·(facing==3) + flap`: `frame_base` is the per-instance map VARIANT (the base direction 0/4/8/12), the facing toggle adds the +16 mirror cels (`DAT_008a8440[0x146]=16`), and the flap is the 3-frame clip (2026-06-15, ckpt 139, live-read-verified)
- **The butterfly sprite (bank 0x146, res 0x3fa) frame is THREE terms** (FUN_0044d160:69
  `out_frame = sVar3 + sVar6 + sVar5`), live-read at the render hook over 2452 calls (0
  deviations): `frame_base`(+0x4a) + `16·(facing==3)` + `flap`{0,1,2}.
- **`frame_base` = the per-instance BASE DIRECTION, from the map record's VARIANT field
  (+0x18)** — set ONCE at spawn (`0x426d70(0,0x146,param_7)`, `param_7 =
  *(u16)(record+0x18)`, dispatcher `0x58d460:151`), NOT rewritten per-tick.  The 4 town
  butterflies carry variants {0,4,8,12} → 4 different coloured poses (the "color"
  the USER saw).  The standing townsfolk IGNORE the variant (their install passes 0).
- **The facing mirror is `DAT_008a8440[0x146] = 16`, NOT the 4 a prior comment guessed.**
  Frames 16-31 are the LEFT-facing cels; the render adds +16 AND reflects off_x when the
  render-state facing (+0x2c) == 3.  So each base direction has a right (0-15) + left
  (16-31) variant; with 4 bases × 2 facings × 3 flaps = the 24 cels seen in `retail.osr`
  ({0,1,2}{4,5,6}…{28,29,30}).
- **The render's ANGLE path is DEAD for butterflies** (`angle_anim`+0xec = 0, `angle`+0x34 =
  0 always) — the direction is the spawn variant + the facing toggle, not an angle quantize.
- The facing (1/3) toggles per-tick via the heading FSM (`0x47b990` 0xe29a case, the
  left/right patrol — already ported, field-exact).  So the WHOLE direction render emerges
  from {spawn variant frame_base} + {ported facing toggle}.  Port: `src/actor_spawn.c`
  (frame_base from +0x18; flip 4→16); details `findings/butterfly-direction-sprite.md`.

### #111 — the town-intro RUN-OFF OVERLAPS the "Cool!" line: the dialogue beat COMPLETES at full+14 (the camera pan + `0x402730` run-off fire), but the box BODY holds to full+24, so the run plays behind the still-shown line; the camera easer `0x43d1d0` accelerates from rest (5 ticks to the first pixel) and the box-close is a SLIDE-out (2026-06-15, ckpt 141)
The L7→L8 "Arche runs ahead" gap (`0x4d7d80`:208-248) is NOT serialized after the
player advances "Cool!" — the run-off OVERLAPS the line's last ~10 ticks.  Measured off
retail.osr (`draw_probe.py` caravan res 1004 = camera ref, Arche res 0x570, `dialogue_
timeline.py` body), all on the seed-pinned sim-tick axis.  "Cool!" (TOWN_ARRIVAL line 9)
fully types at tick **958**; then TWO INDEPENDENT clocks run:
- **The dialogue BEAT completes at ~full+14 = tick 972** — the script then issues the
  camera command + the `0x402730` run-off (beat type→4).  Pinned by the CAMERA ONSET:
  the easer `0x43d1d0` accelerates from rest (`v += 10`/tick, with `flag`=0 so no
  far-boost ⇒ cur += 0,10,30,60,**100** = the first whole pixel only on the **5th**
  step), and the static caravan moves its first pixel at tick **977** ⇒ the command
  fired at 977 − 5 = **972**.  (A naive "1-tick easer latency" reading mis-infers 976;
  it is 5 ticks of accel-from-rest.)
- **The box BODY holds to ~full+24 = tick 982** — the dialogue box has its own ~24t
  body auto-hold, INDEPENDENT of the beat completion (every arrival line: full+24 =
  L0 913→937, L1 958→982, L2 1155→1179).  So the box keeps showing "Cool!" while the
  camera pans + Arche runs BEHIND it for ~10 ticks.

After the body clears (982) the box bubble (tail res 0x456) does NOT shrink in place —
it SLIDES right ~7px/tick off-screen, EMPTY (94→266 over ticks 983-1003, gone 1004).

Arche: the `0x402730` command at 972 starts her accelerating from rest immediately, but
she plays a forward-lean WINDUP (res 0x570 fr 3/8/9, ticks ~970-979) and only breaks
into her RUN cycle (fr 16) at tick **980** (~8t after the command).  Her early run
accel happens to match the windup's slow forward drift to ~1px.

Port (ckpt 141, `cutscene.c`/`actor_spawn.c`/`nav-theme3.jsonl`): advance "Cool!" at
972 (the run-off lead −10) firing the camera + run; LINGER the box showing "Cool!" to
982 (`ARRIVAL_RUNOFF_BOX_HOLD`); accelerate Arche from 972 but hold her run cel idle 7t
so fr16 lands at 980 (`ARCHE_RUNOFF_WINDUP_TICKS`).  Verified bit-exact: caravan +
Arche position/cels match retail tick-for-tick 975-1010; framing offset 0px (was ~40).
Residuals: the windup LEAN cels (cast emote, `cutscene-party-chars`) + the box-close
SLIDE (`dialogue-runoff-box-slide`).

### #112 — the town BUTTERFLIES' vertical FLUTTER is the shared case-3 "jump" FSM (the SAME airborne sub-FSM as Arche's jump) with the butterfly's own constants, and the AI flaps to HOLD ALTITUDE above the floor it scans below itself (2026-06-19, ckpt 143, capture-verified)
The butterfly bob is NOT a bespoke sawtooth — it is the shared kinematic integrator's
**case-3 airborne sub-FSM** (`0x442a70`, the one `character.c` ports for Arche's jump),
running with the butterfly's per-archetype physics fields set at install (`0x41f200`
case `0xe29a`: `0x427d30(0xffff8300=−32000, 1000, 4000, …)` + `0x427c30(1, 16000, 2000,
…)`).  A flap: a 4-tick windup (the body keeps gliding), then `vvel` snaps to the
impulse **−32000**; the impulse tick adds the fall accel (+2000 ⇒ −30000) because the
windup `goto`s past the rise-grav select; then `vvel += grav` capped at **+16000**,
where grav is the **rise** accel while rising (+1000 while the flap command is HELD
`cmd_2==8`, +4000 once RELEASED — variable-height, exactly like Arche's jump) else the
**fall** +2000.  `worldY += vvel/100` each tick (the `0x54e5c0` mover) integrates the bob.
The flap TRIGGER is the autonomous wander mover `0x43f880` (mode 1): it scans the
collision grid DOWNWARD for the floor (`local_fc = floor_row*0xc80 − body_h − worldY`)
and flaps to keep ~8000 units of altitude above it (gated `:311` on
`in_ECX[0x5659]=8000 ≤ local_fc` ⇒ don't flap while the floor is far).  So the
butterfly glides down and flaps up to maintain altitude over the terrain — the irregular
flap cadence (16-38 ticks) is the floor-scan + the every-other-tick AI gate interacting,
NOT a fixed period.  Verified bit-exact off `runs/butterfly-flutter` (0 vvel mismatches /
1824 ticks × 4 butterflies); the port reproduces retail's butterfly dst-Y tick-for-tick.

### #113 — the freeroam DASH is a direction DOUBLE-TAP over the discrete press ring, gated by a CONFIG window `*(*0x8a6e80+0xf8)` = 800 ms (run_mode `*(*0x8a6e80+0x510)`==0 = the active branch) (2026-06-20, ckpt 150, read live from retail)
The char-AI `0x478ba0` resolves the dash command `entity+0x14854` (`5`=dash-left /
`6`=dash-right, vs `1`/`2` walk) from the EVENT RING, not the held axis.  Each tick it
snapshots the prior command block into `local_608`, zeroes `0x14854`, then calls the
double-tap scan `FUN_00479e70(now, 0, W, W, dir, dir, 0)` (dir = ring id **2** LEFT /
**4** RIGHT) which finds TWO DISTINCT pressed records of that id within `W` ms (via
`FUN_00479960` + a 64-slot "used" mask, so a single held press — one record — is never a
double-tap).  The dash STARTS on the tap-tap (`iVar9 != 0`), SELF-SUSTAINS while the
direction stays held (`local_608[0]==5/6`, the prior frame's command — even after the two
taps age past the window), and ENDS on release (the reset-each-tick slot stays 0).  The
window `W` is the config field `*(*0x8a6e80+0xf8)` — **not a static default**; read live
from retail (`runs/dash-window2`, the `*0x8a6e80` chain hooked at the per-Flip `0x5b8fc0`
at the title) = **800 ms**, with `run_mode` `*(*0x8a6e80+0x510) == 0` (≠ 2 ⇒ the normal
double-tap branch is active; `run_mode==2` is a separate hold-a-button-to-run scheme).
RIGHT runs second and writes the same slot, so it wins when both directions are held.
The port reduces this to `input_dash_double_tap` + `character_resolve_run` (ckpt 150);
inherently wall-clock (retail keys it on `GetTickCount`), so it is off the seed-pinned
parity path — the unit tests pin the logic with controlled timestamps instead.

### #114 — the freeroam U/D POSE (cmd[3] @ entity+0x14860): DOWN=10 crouch/slide (body state 2), UP=0xb defensive (state 5); BOTH brake the horizontal velocity to 0 at the WALK brake −800/tick WHILE the move direction is still held (the apply states 2/5 set bVar16=false ⇒ skip the accel ramp) (2026-06-21, ckpt 153, captured live off retail)
The char-AI `0x478ba0:248-259` resolves the vertical-POSE command `cmd[3]` separately from
the L/R walk/dash `cmd[0]`: DOWN held (`+0x118`) + a ring id-3 press aged in [10,800] ms (or
the prev-pose self-sustain, or held >240 ms `array_B`) → `cmd[3]=10`; UP held (`+0x114`) +
ring id-1 → `cmd[3]=0xb` (UP runs second, overrides).  **Ring ids: UP=1, DOWN=3, LEFT=2,
RIGHT=4** (the producer arrows + the title nav + this all agree — input.h had UP/DOWN
swapped, a latent bug fixed here).  The apply `0x442a70` case-0x75 reads `param_1[3]` and
sets the body FSM (`FUN_00426f50(body,state)`): DOWN→**state 2** (crouch; for the player —
the decompile's state-6 SLIDE + its `[0x5656/57]`=64000/4000 consts are a NON-player
`local_4`≠0 path, a stack-slot-reuse decode trap), UP→**state 5**.  Both set `bVar16=false`
(`:959`) so the accel ramp is SKIPPED and the velocity brakes toward 0 at `[0x565e]`=**−800
/tick** — even while the walk/dash direction is STILL commanded (`cmd0`=2 stays set).  That
IS "UP stops you faster" (you decelerate without releasing) and the crouch/SLIDE momentum
bleed (a slide is just a crouch entered with velocity — same state 2, higher start).
Captured per-tick off the live entity (`runs/pose-demo/cap-body`): up-pose from a 24000 walk
→ hvel 23200,22400,…,800,0 (−800/tick, sim-tick axis); crouch-from-rest holds 0.  The gates
`[0x5675]` (crouch) / `[0x5684]` (up) read 1 for Arche.  Ported `character_resolve_pose` +
`character_step`'s pose brake (bit-exact, host + a port `.osr`).  The Frida host self-starts
(`ensure_frida_server`).
**The SPRITE (ckpt 153b): the body sub-state `+0x3a` drives the cel — a 3-phase FSM with a
TRANSITION cel on enter AND exit, holding a steady cel between (RE'd off `retail-pose.osr`,
res 0x570 = bank 0x8b):  CROUCH (state 2): enter cel 31 (4 ticks) → hold cel 32 (the low
crouch) → [release] exit cel 31 (5 ticks) → idle.  UP (state 5): enter cel 34 → hold cel 35
→ exit cel 34 → idle.**  To capture it, HELD-AXIS injection was added to the trace-studio
proxy (`engine_input.h`: hook the leaf key query `0x5ba520`, write 0x80 into
`device+0x18+scancode` for held scancodes → the producer fills `mgr+0x114..`).  Ported as
`arche_pose_clip` (`actor_spawn.c`), keyed on `cmd_pose`; verified port `.osr` res 0x570 ==
retail.  **LEFT-facing: bank 0x8b mirrors with a UNIFORM `+152` flip (NOT `+4`) — the
renderer's facing==3 adds `flip_table[0x8b]`, so left = right + 152 for EVERY freeroam anim:
idle 0-2→152-154, walk 8-15→160-167, run 16-21→168-173, crouch 31/32→183/184, up 34/35→
186/187.  Set `ARCHE_FREEROAM_FLIP` 4→152 and the left pose/walk/idle/run all emerge — no
dedicated left clips.  ALSO corrected the ckpt-144 right cels: the freeroam right WALK is
8-15 (dur 6) and IDLE 0-2 (dur 14), not 0-3 / 0-1.**  Verified off `port-walkidle.osr`.
(PORT-DEBT(char-pose-anim) + (char-freeroam-left-cels) BOTH retired.)
**The SLIDE (dash-then-down, ckpt 154): PROVEN state-2 CROUCH from the 48000 dash, NOT
state-6.**  cap-slide3 (real dash `cmd0=6` hvel→48000, then DOWN): bstate→**2**, hvel brakes
**48000→0 at −800/tick** (cmd0 stays 6).  The state-2-vs-6 split is `local_4` (442a70:736-740),
set only for terrain **`[0x5653]`∈[1,3]**; Arche on flat ground reads **`[0x5653]`=0** (+ the
slide also needs `param_2`=`*(body+0x24)`==0, but it reads 1) ⇒ DOWN is ALWAYS state 2.  So a
flat-ground SLIDE is a CROUCH entered with dash momentum, gliding ~119px at −800/tick — exactly
the port's pose brake (no code change; port `.osr` `port-slide.osr` renders cels 31→32 gliding
to a stop == the physics).  The REAL state-6 momentum slide (case 6: MAINTAIN the dash speed +
`vvel+=4000` cap 64000, exit after 8t) is a SLOPE mechanic (`[0x5653]`∈[1,3]) → unreached,
`PORT-DEBT(char-slope-slide)`.

### #115 — the freeroam SWORD is a Z TOGGLE (ring id 9), NO quest gate; the sword-OUT form is a SEPARATE BANK (0x8c = res 0x571), the sword-IN is bank 0x8b (res 0x570) — DRAW = res 0x571 96→103, SHEATHE = res 0x570 96→103 (mirror anims on opposite banks); left mirror +192 (2026-06-22, ckpt 156→159 RE-DONE, off the clean recording sword2.osr)
Z (unsheathe/sheathe) = ring **id 9** (live keybind dump, ckpt 155).  Z DRAWS (`sword_out` 0→1),
again SHEATHES.  **No quest gate (USER ckpt 158):** Z draws on a NORMAL fresh new game before any
quest — the ckpt-155/156 "gated on errands quest case 8 / `weapon+0xd4=2`" was an ARTIFACT of the
capture proxy silently breaking the Z key in injected captures (and `OSS_FORCE_SWORD` clamping
`weapon+0xd4=2` JAMMED the natural draw — only Z failed).  **The sword-OUT form is a SEPARATE
BANK** (form 0xc35b → bank **0x8c = res 0x571**, the "registered but unused" bank): drawing
RE-installs Arche from bank 0x8b (res 0x570 sword-IN) to bank 0x8c (res 0x571 sword-OUT) — res
0x570 VANISHES from the draw stream the instant Z fires (~tick 1810), she reappears on res 0x571
with the blade BAKED into every cel.  So the DRAW and SHEATHE are MIRROR animations on OPPOSITE
sheets:
- **DRAW (in→out)** = res **0x571** cels 96→103, ~7t each (56t; durs 6,8,7,7,7,7,7,7).
- **SHEATHE (out→in)** = res **0x570** cels 96→103, durs 6,3,3,3,3,9,9,12 = 48t.  *(ckpt-156
  mistook THIS res-0x570 sheathe for the draw — why that demo "snapped back to no sword".)*
- sword-OUT moveset (res 0x571, SAME cel indices as sword-in): IDLE 0-2 @**8t** (FASTER than the
  sword-in idle's 14t), WALK 8-15 @6, RUN 16-21, CROUCH enter 31/hold 32, UP enter 34/hold 35,
  SLIDE (dash+down) enter 31 → body 48↔49 (wide 68×30 prone) → 32, ATTACK (X) neutral 104-109,
  directional 120-126 (fwd) / 112-115 (down) / 144-148 (back) + an UP+X that draws on yet another
  sheet for ~36t (chip 2).
- **LEFT mirror = uniform +192 on bank 0x8c** (idle 0-2→192-194, walk 8-15→200-207, run 16-21→
  208-213, crouch 31/32→223/224) — vs +152 for the sword-IN bank 0x8b (a different, wider group).
Forms 0xc35a/b/c are Arche install variants (`41f200`): 0xc35a base (bank 0x8b), 0xc35b sword-OUT
(bank 0x8c).  **Ported (ckpt 159 chip-1 RE-DO):** freeroam_step swaps the body bank
(`sword_out ? 0x8c : 0x8b`) + the flip table (+152/+192); `arche_sword_clip` plays DRAW (0x571
96-103) / SHEATHE (0x570 96-103) on the destination bank, then delegates idle/walk/run/pose
(same indices, blade from the bank swap) — only the idle gets a dur-8 sword-out variant.  VERIFIED
bit-exact off `port-sword-bankswap.osr` vs `sword2.osr`: every draw/sheathe/idle/walk cel's dst
W×H byte-identical, the +192 left walk renders 200-207, res 0x570 vanishes sword-out.  The ATTACK
set (combo/directionals) is chip 2.

### #116 — the freeroam CAMERA FOLLOWS the party leader: each sim-tick `tgt = leader_pos − center_const (+ bias 0)`, clamped to `[0, map − viewport]`, then the easer (0x43d1d0) eases cur→tgt at +10/tick up to cap=800 — camera PINNED at the left edge until the leader passes screen ~300 (2026-06-22, ckpt 159, RE'd off 0x439690 + 0x510100, corroborated by sword2.osr)
The in-game loop sets the camera TARGET from the followed leader BEFORE calling the easer
(`0x439690:1101-1122`, right before the easer at `:1123`): `tgt_x = clamp(leaderX − 30000 + roomstate+0x50, 0, map_w − vp_w)`, `tgt_y = clamp(leaderY − 0x6a40 + roomstate+0x54, 0, map_h − vp_h)`, `cap = roomstate+0x58`, far-boost flag = 0.  The follow CONFIG (roomstate `+0x50`/`+0x54` bias, `+0x58` cap, `+0x5c` leader) is set by `0x510100:64-68` to **bias 0 / bias 0 / cap 800 / leader = FUN_00402f20()** (the party leader).  So the centering constants are **−30000 (X)** and **−0x6a40 (Y)** (= screen ~300/~272 when unclamped), bias **0**, cap **800**.  CORROBORATED bit-for-bit by sword2.osr: during a walk the background tiles stay FIXED (camera pinned, tgt clamps to 0) until Arche's `world_x > 30000` (screen 300), then they scroll and the camera eases at **+10/tick** (vel ramps 20,130,…,530 over the run, still climbing ⇒ cap 800 unsaturated) — and the floor tile sits at the SAME screen dx (32) in port + retail at the pinned phase (origin matches).  The Y camera never moves in the single-screen errands (`map_h − vp_h` clamps `tgt_y` to the entry origin).  Ported (ckpt 159): `freeroam_step` sets the target from `g_freeroam_char`; the existing `game_camera_step` easer eases it.  Before this the port's freeroam camera was STATIC (only the cutscene pans set a target) and Arche walked off-screen (USER studio note tick 2228).  `PORT-DEBT(freeroam-camera-config)`: the leader-pick + bias/cap stand in for the unported room-state follow-config subsystem (values RE'd off 0x510100; Arche is the lone party member here).

### #117 — the two brightness-ramp blend tables are ONE contiguous block: `ramp_b` base `DAT_008a9308` = `ramp_a` base `DAT_008a92b8` + 0x50 (one `PdBlend`), so `ramp_b[k]` IS `ramp_a[k+1]` — the same 80-byte descriptor (2026-06-23, ckpt 163, RE'd off the offsets + LUT-matched off sword2.osr)
Each blend descriptor (`PdBlend`, the per-channel shift/mask + the additive/alpha LUT) is **0x50 bytes** (`src/pixel_drawer.h` `_Static_assert sizeof(PdBlend)==0x50`).  The engine's two 20-entry ramp tables sit back-to-back in one allocation: `DAT_008a92b8` (`ramp_a`, group A) immediately followed by `DAT_008a9308` (`ramp_b`, group B) — and `0x8a9308 − 0x8a92b8 = 0x50` = exactly one descriptor.  So the tables OVERLAP by 19 entries: `ramp_b[k]` and `ramp_a[k+1]` are the **identical** descriptor (same bytes, same LUT).  This is why a particle whose decompile sets the blend to `ramp_b[18]` (`DAT_008a9308[18]`) renders byte-identically to `ramp_a[19]` (`DAT_008a92b8[19]`).  The sword-tip TRAIL (res 0x40b, `45e830` case 0x283f) is the case in point: sword2.osr shows every sparkle at one constant blend (LUT md5 `727d856f`), and a boot-time dump of the port's `g_ramp_a`/`g_ramp_b` pinned that LUT to **`g_ramp_a[19]`** — which is retail's `ramp_b[18]`.  **Port consequence:** the port's `g_pd_boot_group_a[20]` and `g_pd_boot_group_b[20]` are SEPARATE non-overlapping arrays (no shared-block aliasing), so a retail `ramp_b[k]` descriptor must be addressed as the port's `ramp_a[k+1]` (or `ramp_b[k]` won't match) — `sword_trail.c` emits the ramp_A index 19 (no `PARTICLE_PARAM8_RAMP_B` bit) to get retail's trail blend.  Pin any cross-referenced ramp index by LUT identity, not by the decompile's a-vs-b label alone.

### #118 — the freeroam SWORD draw/sheathe has a ~3-tick STARTUP LATENCY: the Z press does NOT engage the sword-out form on the press tick — it QUEUES a context-action (cmd[5] type 0xd2) the per-form action FSM executes after a startup, so res 0x571 fr96 first appears ~3t later while Arche holds the current-stance idle (2026-06-24, ckpt 163f, RE'd + bit-aligned off sword2.osr)
Ground truth (sword2.osr, `sword_cels.py`, FRAMEBEG axis): DRAW Z@nav-tick 1807 → res 0x570 sword-IN idle (fr0) holds through **1809**, res 0x571 sword-OUT **fr96 first renders at 1810** (+3t); SHEATHE Z@3194 → res 0x571 idle through 3196, res 0x570 **fr96 at 3197** (same +3t — symmetric).  **Mechanism:** Z (ring 9) routes through `478ba0:477`→`FUN_00479de0(entity+0x14854, action, 0xd2)` (the queued-command record: `+0x14868` action / `+0x14870` type 0xd2 / `+0x1486a`/`+0x1486c` timer+phase = 0); the per-tick integrator `442a70` dispatches on the current form `entity+0x1d4` (case 0xc35a sword-IN → `FUN_0045a300(.., &DAT_0062f868, 0xd2)`; case 0xc35b sword-OUT → `45a300(.., &DAT_00636a58, 0xd2)`), and **`0x45a300`** (a 14 KB action-execution state machine: +0x48 state / +0x58 phase / +0x56 type / +0x5c timer) runs the action's STARTUP before re-installing the other form (`41f200`: 0xc35a↔0xc35b = bank 0x8b↔0x8c = res 0x570↔0x571).  So the form swap — hence the visible draw/sheathe — trails the press by the FSM startup.  **Port:** the unported FSM means the latency doesn't emerge; modelled as a deferred-toggle timer (`CHAR_SWORD_DRAW_STARTUP`, `character_resolve_sword`) calibrated to land fr96 at the recording's onset = `PORT-DEBT(sword-draw-startup)`.

### #119 — the map-object band names are the ENGINE's own: Effect / Structure / Character / Device "Object" (exe strings 0x4a2e2c..0x4a2e64), a 5th type "Treasure" exists (0x4a0af8, dispatcher 0x556990) — and NO shipped map places a DEVICE (80000-89999) object (2026-07-02, ckpt 178, all-maps sweep)
The 0x58d460 placement dispatch bands purely by code RANGE (50k/60k/70k/80k), and its overflow
aborts name the bands: `Effect/Structure/Device/Character Object Count Over.` plus
`Attach/Create Character Object`.  The CHARACTER band is NOT people-only — the town fountain
(0x112e5) and barrels (0x1129e/9f) are static props/emitter fixtures spawned through it (the
band name is dispatch plumbing, not semantics).  `Unknown Object Type Treasure.` (0x4a0af8, in
0x556990) names a separate script-side object type.  The all-maps sweep (tools/extract/
map_sweep.py, 376 maps): EFFECT 87 distinct codes, STRUCTURE 18+0xeead, CHARACTER 90, DEVICE **0**
— the DEVICE band (+0x13e0, spawner 0x557550) is script/spawn-only, never map-placed.

### #120 — map object codes 90010/90011 (0x15f9a/0x15f9b) are NOT spawns: the map decoder's own trailing pass (587e00.c:3185-3204 -> FUN_0058cb30) consumes them as region-E LINK ANCHORS (2026-07-02, ckpt 178, RE'd off 587e00/58cb30 + ported)
After the per-cell tile dispatch, 587e00 walks the object layers (0x58c8c0 count / 0x58c8d0
accessor = the map object's layer array +0x38 / sub-pointer blocks +0x3c) and for code 0x15f9a
(link ALL sub-D entries) / 0x15f9b (only entries whose first dword == 1) calls FUN_0058cb30:
the anchor cell (hdr.x/32, hdr.y/32) gets a 0x30-byte region-E record at grid+0x1d1030+idx*0x30 —
+0x00 u16 link count (>4 links = fatal "The maximum number exceeded by t..."), +0x04 flag
(sub-A[0]==1), +0x08 four {i32 tile-x, i32 tile-y} pairs (each sub-D (flag, instance-id) entry
resolved by searching the layer list for hdr+0x00 == id), +0x28/+0x2c anchor world x/y (hdr*100).
Consumers read the anchor world pos (0x442710/0x4848a0/0x484bc0 — waypoint/path logic).  2049
placements across 217 maps.  Ported into map_decode() (ckpt 178); the per-cell loop's region-E
memset only zeroes the +0x00 count word (587e00.c:3175), so the pass runs after it.

### #121 — STRUCTURE code 0xeead's sprite bank is the runtime u16 *(0x8a9b50+0x27a4), written by the 587e00 PROLOGUE per room[0x43]: 0x88 / 0x89 / 0x8a for param_4 5 / 6 / 8 (587e00.c:215-236; 438a60.c:19-22) (2026-07-02, ckpt 178)
The 0x438a60 STRUCTURE activator's 0xeead arm reads its bank from DAT_008a9b50+0x27a4 instead of
a per-case constant; the writer is the map decoder's prologue param_4 switch (the same cases that
install the palette-remap tables &DAT_00675708/910/d20 and swap local_14 0x83->0x84/85/86).  So
0xeead scenery reskins per area family.  0xf295's bank is a plain constant 0x77 (438a60.c:24-27).
Both now in the port's STRUCT_BANK_DEFS path — every STRUCTURE code any map places resolves.

### #122 — the intro-cutscene beat WAITs are 1:1 on the sim-tick clock (no per-context 2×); retail's arrival→house COVER fade grows TOP-DOWN; scene_fade cells capture as res=0 subtract-blend (2026-07-02, ckpt 179, ground-truthed off retail-stairs.osr)
The 0x4d7d80 script's WAIT beats (`in_ECX[0x15f]=<n>`, beat type 6, the +0x57c timer decremented
1/beat-runner call 0x439690:1083) elapse ~1:1 in sim-ticks: the arrival-exit `0x14=20` wait's
COVER arms at L9-advance+21 (first 64×4 fade cell tick 1213, L9-adv 1192), and the house/L8
`0x32=50` waits likewise map to ~50t (house L1/L2/L3 tick-exact).  There is NO "2×" exit-context
rate — the ckpt-137 "cover arms +10" read mis-measured the "first CENTER alpha", but the arrival
cover grows **TOP-DOWN** (a downward sweep — the black fills from the top row down, family covered
last), so the center is marked LATE.  The iris VARIANT is RNG-chosen ((rand*3)>>15) and DRIFTS
across captures (OLD retail.osr rolled center-out; retail-stairs.osr rolls the top-down sweep) —
the unported cast consumes the LCG between arms (`PORT-DEBT(cutscene-fade-variant)`).  RENDER: the
grid draws EVERY cell as a res=0 (proxy ID gap) SUBTRACT-blend (bmode=1) gray-mask composite at
all levels incl. full-black — so an .osr has no opaque-vs-alpha res split for retail fades; only
64×4-cell COVERAGE (interior band dy∈[64,416)) + the res-1110 box are cross-side comparable.

### #123 — retail READS UNINITIALIZED STACK when it builds the gamma palettes: byte 3 of all 256 entries is leftover stack
`0x586010` (room load, loop `0x586f32`) and `0x417c40` (loop `0x4181a7`) build a 256-dword palette in a
stack local (`[esp+0x524]` / `[esp+0x418]`) through the gamma LUT `0x8a9410`, writing only bytes 0..2 of
each dword; `0x491770` / `0x418216` then `rep movsd` all 1 KB into a fresh heap block. Byte 3 is
whatever an earlier call left on the stack (in a normal run: DirectDraw/GDI/kernel internals ⇒ differs
run to run; under rhost it is retail's own deterministic data — the external-call system stack,
`tools/rhost/rh_scrub.c`). The byte is not part of the colour; a port may store 0. Found by the rhost
det gate + `--watch-write` (2026-10-14). Same class: the actor move-command builder `0x43f880`
assembles a 32-byte command at `[esp+0x24]` and copies it to `actor+0x14854` (`0x440dd1..0x440de4`),
but its last field `[esp+0x40]` is only ever written as a WORD (9 sites) — the high half is stack
garbage. The palette copy `0x491770` (EN-SE `0x48c300`) has 15 (16) callers, most building the
palette with the same 3-bytes-per-entry LUT loop (e.g. 0x57a330's 12 ramps) — so byte 3 of a stored
palette is never meaningful. EN-SE equivalents: inline 0x41233f, move-command pad 0x43bccc
(`[esp+0x46]`).

### #124 — map data lives in the EXE's own `.rsrc`: `FindResourceA(module-or-NULL, id, "DATA")`
The map loader (`0x587970` → `0x5b62a0`) reads map `id` (`*(a5+0xc)`, "NO:%d") with
`FindResourceA(hModule, id, "DATA")` where `hModule = DAT_008a6e7c` (0 ⇒ the exe itself) or a per-map
override module (`*(*(0x8a9b50+0x103c*4)+0x54008)`). Not found ⇒ `"The map data is not found."` +
`exit(0)` (logged after `"[00000006] The handle is invalid."`). The 59 MB `.rsrc` of `sotes.exe` is
real game data, not just icons.

### #125 — the pump's WM_TIMER contract (`0x5b1030`): a 10 ms timer CLEARS the wait flag; the flag is SET when the clock has not advanced
`SetTimer(hWnd, 1, 10)` (scene driver, windowed/v-mode 1..2). WndProc `WM_TIMER` → `state+0x1c = 0`
(`state = *0x8a9b64`; **SE: `+0x20`**). The pump returns once `active (0x8a952c) && state+0x1c == 0`,
else `WaitMessage()`; on return it sets `state+0x1c = 1` when `state+0x10 - GetTickCount() < 5`
(the tick has not advanced since the last pump) and stores `state+0x10 = now` — a CPU-yield gate, not
a frame limiter. `WM_ACTIVATEAPP` stores `wParam` in `0x8a952c`; once `state+8` (window set) is 1 it
also re-acquires the DInput devices and pauses/resumes BGM (`0x5bbd20`). The game window is shown by
the window-mode switch's `SetWindowPos(..., SWP_SHOWWINDOW)` (windowed = mode 2) — not ShowWindow; a
`CLASS_LIZSOFT_WAIT` splash window is created first.

### #126 — keyboard → ring ids is a fixed DIK table in the producer `0x46a880`; ring timestamps are the DInput event's `dwTimeStamp`
Buffered `GetDeviceData` records (BUFFERSIZE 32) are walked in order: `0x5ba3a0` = dwOfs (DIK),
`0x5ba3d0` = `dwData & 0x80`, `0x5ba3f0` = **dwTimeStamp** (stored as the ring record's `+4` ts — so
the poll's 100 ms window compares GetTickCount against DInput's own clock). Map: arrows
`0xc8/0xd0/0xcb/0xcd` → ids `1/3/2/4` (alt mode `12..15` when `cfg+0x104 && cfg+0x580 && key(cfg+0x590)`
held); **Enter `0x1c` → ids 20 AND 0x24 (confirm)**; Esc `0x01` / Backspace `0x0e` → 39; F1..F6
`0x3b..0x40` → 16,21,22,23,10,11; digits `0x02..0x0b` → 24..33; Up also → 35; `0xc5` → 18; F11 → 19;
F8 → 34; action keys from config.dat (`cfg+0x548` …). The held axis (`mgr+0x114`) comes from
`GetDeviceState(256)` via `0x5ba520`.

### #127 — BGM loops by POLLING the DirectShow position: music state is a wall-clock read
BGM = DirectShow `CLSID_FilterGraph` (`0x5bab10`: RenderFile of the temp-extracted `.wma`;
`IMediaControl` +8, `IMediaSeeking` +0xc, `IBasicAudio` +0x10 of the track object). The music tick
`0x5bb9b0` reads `IMediaSeeking::GetPositions` (`0x5bae70`) every call: `pos >= loop_end` → Stop,
`SetPositions(loop_start)`, Run; a non-looping track with `pos >= duration` (`0x5bae90` GetDuration,
cached) → `0x5bbdb0` (fade/next). In a real run the loop point is hit at a wall-clock moment;
deterministic harnesses must virtualize the playback clock (rhost: `rh_media.c`).

### #128 — EN Steam SE (build 24635888, 2026-08-10) is the same engine RECOMPILED with changes, not a patch
Function crosswalk EN-old ↔ EN-SE (`tools/ida/crosswalk.py`): 94% of EN-old functions match, but only
16% of EN-old code bytes are identical or differ only in operands; 55% sit in functions with a ≤5%
instruction-count change, 18% in 5..25%, 2.5% in >25%; 312 SE-only functions (246 KB: voice manager,
new title animation, …). Struct layouts mostly hold (zdd present-mode `+0x164`, back buffer
`+0x16c` — Flip `0x5e14e0`), but not all (app-state pump flag `+0x1c` → `+0x20`). A VA from one
edition never transfers blindly (cf. `game-editions-and-voice.md`).

(2026-12-20: build 27429345 = a light recompile of this one + the event voices; every VA moved, no struct offset did:
`game-editions-and-voice.md`.)

### #129 — boot presents ~47 "Now Loading NN%" frames before the title — they count in the Flip index
The scene driver's "Music was set" stage `0x5752e0` (17 KB) extracts every BGM track from `sotesw.dll`
to a temp `.wma`, registers it with the music manager (`0x5bc7c0`), then per track: clear the back
buffer (`0x5b9410`), GDI `TextOutA("Now Loading % 3d%%")` in gray `0x808080`, transparent, centred
at y=456, and **Flip** (`0x5b8fc0`) — 29 call sites, each gated on the music manager `*0x8a93e4`.
Exact EN-old sequence (rhost `--trap 5b8fc0` caller log + shots): 29 inline frames "Now Loading
 2%".."58%" (one per BGM track), then `0x56dc20(1, cur, 50)` for cur = 30..46 (60%..92%), then
`0x56dc20(1, 1, 1)` = "Ready" (`cur >= total` prints the `Ready` string) — **47 presents**; the title
scene's first frame is flip 48. `0x56dc20(show, cur, total)` is also the room/map-load progress frame
(callers `0x586010`, `0x59e9e0`, `0x59ee50`, `0x564160`). The font is `0x5b5dc0(6, 12, 0)` = LOGFONT
6×12, weight 400, charset 1, "Courier New" (it also leaks a 4-byte `operator new` per call). The
port without these frames ran its title ~47 flips ahead; with them (`--boot-loading`) flips 1–48 and
the title intro are pixel-identical at the SAME flip (2026-10-14). SE has its own loader (~60 steps,
f10 = "Now Loading 18%").

### #130 — retail reads UNINITIALIZED HEAP: reused CRT small blocks keep the previous owner's bytes
The 0x54-byte node `new`ed at `0x4158a4` (`0x415860`: `+0` dword, `+4` word, `+6..` word array of
`count` entries, `+0x46` count (WORD from a dword arg — `mov [eax+46h],cx`), `+0x48..+0x53` zeroed)
fills its word array only up to `count`, so `+0x6+2*count .. +0x45` is whatever the MSVC6 small-block
heap (`___sbh_alloc_block` `0x5c73fd`; EN-SE `0x5f7afa`) last held there. In `rh-my-play` (f2592,
caller `0x43a857`) that was the low half of a DirectDraw `lpSurface` that `0x5b9490` (surface Lock)
had written into a since-freed DDSURFACEDESC — a system-DLL pointer, so the stored word differed run
to run (`edb0`/`12a0`/`eab0`). Not colour/logic-bearing as far as observed; a port may zero-init the
node. rhost neutralizes the class (uninit-fix site D: every SBH block + every HeapAlloc arena block
is zeroed on allocation; `--no-uninit-fix` = raw retail). Found by `det rh-my-play` + `--watch-write`.

### #131 — the map decode `0x587e00` writes into ONE persistent grid and clears only inside the new dims
The runtime grid (`*(0x8a9b50)+0x1048`, 0x2cb044 bytes, allocated once by the world ctor `0x4017d0`) is
reused by every room load. The prologue writes the dims (`0x2c1030..0x2c103c`), `0x2cb040 = 0`, the front
header, then clears per cell INSIDE dim0 x dim1 only: each of the 4 region-A sub-slots = (bank 0, +2 0,
+4 = default flag 2/2/20/21 by slot, dx 0, dy 0), region B `+0` u16 / `+4` / `+8` / `+0xc` = 0 (B `+2` is
not touched), region D = 0, then region C via `0x54c970`. Front header: `+0x00` u16 backdrop bank, `+0x04`
u16 / `+0x06` u16 / `+0x08` u16 / `+0x0c` dword / `+0x10` u16 / `+0x12` u16 / `+0x14` u16 parallax strips,
`+0x18` dword 0, `+0x1c` dword flag (1 for room types 6/8/9/12/13/16/19 and the no-parallax arms),
`+0x20` dword flag (no-parallax arms), `+0x24`/`+0x26` u16 0, `+0x28` dword 0, `+0x2c` u16 = 0x0c (0x0a for
room type 3). `+0x06/+0x08/+0x12/+0x14` are written only by arms that use them — otherwise the previous
room's values persist. Room type = `param_2` (room[0x44]); the backdrop variant comes from the normalized
scene value (`param_3`: 10/40 → 1, 50 → 2, 60 → 4, 61 → 5, else 0; 2 → 3 for the flag-0x1c types).
Verified byte-exact over 13 loads (rhost `shadow:map_decode`).

### #132 — the character AI `0x478ba0`: config is `**(*(0x8a6e80))`; `0x479d30` indexes by its own pointer
The keybind/game config the AI reads (dash double-tap window `+0xf8`, run-key mode `+0x510`, skill-key layout
`+0x104`, up-assist `+0x78`) is reached as `mov eax,[0x8a6e80]; mov eax,[eax]` then the field — the global
holds a pointer to a pointer. The quick-skill getter `0x479d30(party)` returns `party+0x138 + 2*i` with i = 0/1/2
for `party+0x140` = 1/2/3, but for any other mode `i = party & 0xffff` — the low word of the OBJECT POINTER
(`mov eax,[esp+arg_0]; and eax,0FFFFh`), i.e. an arbitrary read up to +0x20136 past the object (reached only
through the skill-slot keys 24..28 when `char+0x14898 == 1`). Walk/run (quirk #101): LEFT held → lr 1, RIGHT → 2;
lr 5/6 (run) on the double-tap inside `[0, cfg+0xf8]` ms or while the previous tick ran; with the run key held
(`+0x130`/`+0x134` alt axes) and `cfg+0x510 == 2` the run toggles off `+0x138`/`+0x13c`. Walk starts once the
hold is older than 10 ms (difficulty 0/1) / 80 ms (2) — compared UNSIGNED — on the facing side, or > 10 ms on the
other. DOWN/UP (10/11) need a fresh press inside [10, 800] ms, the previous tick's command, or a hold > 240 ms.
The "up assist" (`cfg+0x78 == 1`, `char+0x15a10`): up to 4 integrator probes (`0x442a70` mode 2 with an UP
command on two scratch bodies) judged by `0x440f40` (thiscall; IDA types it fastcall — `edx` is dead).
Verified: rhost shadow:char_ai (full state), 8,750 calls.

### #133 — the movement step `0x467bb0`: body state machine + per-character tuning at char+0x1594c..
All character types funnel into `0x467bb0(char, cmd, body, probe, ctl, part, grounded)` from the integrator
`0x442a70`. Body: `+0x18` vvel, `+0x1c` fall-cap override (gravity = it/10), `+0x20` drop-through timer (8 on a
DOWN+jump, counts down), `+0x24` grounded, `+0x28` speed (>= 0), `+0x2c` facing (1 right, 3 left), `+0x38/+0x3a/
+0x3c` state/sub/counter: 0 stand, 1 move (sub 1 = braking: speed falls, up to 40 ticks), 2 crouch (4-tick enter,
margin = char+0x159d8; exit 4 ticks), 3 jump (windup: the impulse char+0x1599c fires on the 5th tick and moves at
once; rise gravity +0x159a0 while jump is held, +0x159a4 released), 4 air (landing phases), 5 look up (17 ticks),
6 slide (8 ticks, gravity/cap +0x1595c/+0x15958). Gravity +0x15954 up to the cap +0x15950 (a third with body
+0x288 set; at least 50000/2000 when floating `char+0x15964` above the next region-D floor). Horizontal: walk
max/accel +0x1596c/+0x15970, run (lr 5/6, +0x1598c) +0x15990/+0x15974, brake +0x15978 (negative), air control
+0x159a8/ac/b0, boosts +0x14810 (+6000 max) / +0x14814 (+2000 accel, brake -800). A reversal decelerates at
-accel, then from rest either flips facing or (char+0x15984) starts the turn action (pose 2, 200). Then the entity
movers (step-down unless probing a non-player, step-up always, pass = the drop timer). Move mode +0x1594c: 0
ground, 1..2 alternate, 3 bounded box (+0x15a98..). Verified: rhost shadow:char_physics 1,582,325 calls.

### #134 — free roam runs INSIDE `load_room 0x586010`: the room loop `0x58f360`, its pacing machine, and exits as actor gimmicks
`0x59f2c0` (scene loop) → `load_room 0x586010` (setup) → the room loop `0x58f360`, which only returns when the
room ends; `load_room` hands its 1..10 exit code to `0x59f2c0`'s jump table (next room, menus, …). Every pass of
`0x58f360` runs a GetTickCount PACING machine (locals: state 0 = pump once then 2; 2 = wait — when `now - last`
exceeds the budget (16 ms, 17 initial) switch to 1; 1 = render `0x48c150` + Flip, carry `budget + now - last`
(capped 100) and go back to 2 once it drops below 16) — the update (input poll `0x43c110`, hitstop
`this+0x34/+0x38`, world tick `+0x276c`, per character `0x590410` support probe + player AI `0x478ba0` / NPC
behaviour `0x47b990`, then `0x485fc0` apply, then shots `0x590230` / particles `0x46e510` / `0x46da00` /
actors `0x58ffd0`, grid anim `0x58ff50`, the camera `0x43d1d0`, `0x499ab0`) runs in the state-2 pass. With a
16 ms-per-Flip clock (rhost) that is exactly 1 update per presented frame. In the intro/cutscenes the event
interpreter `0x439690` drives `0x46cd70` (the same per-band order, `cut = 1`) instead. Exits: `0x59afd0` walks the
128 actors (world+0x11e0) through `0x59b170`, the per-actor GIMMICK update (doors / switches / plates by actor
code, a 20-tick `+0x2a0` cooldown); a door returns 1/2/6 and the room loop returns it. Events: `0x59a1f0`
(trigger zones) → `0x59cfc0` scene start, return 1.

### #135 — the tick bands' RNG / width facts (ports of `0x54f980`, `0x46e510`, `0x47b990`, 2026-10-14)
- **Retail's min()/max() macro draws `rand()` TWICE** in the particle tick `0x46e510`: `v = E(rand); v = v > cap ?
  cap : E(rand)` re-evaluates the rand expression when under the cap — codes 100080/100081 (`1000*r/0x8000 + vvel +
  1500`, cap 20000) and 100050/100053 (`vel_x - 4000*r/0x8000 - 6000`, floor 0; the 2nd draw may be negative and is
  stored). LCG consumption per tick therefore depends on the branch.
- `rand()/0x8000` selectors are always 0 (rand < 0x8000): the ambient one-shots 70501/70502/70503 in `0x54f980`
  always pick their first sound.
- char `+0x14288` is u16 in every retail access (`+0x1428a` is a separate u16 countdown).
- `0x47b990`'s think countdown returns `eax = (mode - 11) & 0xffff0000 | (think - 1)` (register reuse); callers of
  the tick ignore it.
- Shared tails: every actor body ends in the region-C flag pass `0x426be0` (its eax is the return); every particle
  ends lifetime (u16 `+0x258`/`+0x26c`, kill + return) → `0x46d180` inlined (when `+0x270`) → clip step →
  `0x54d090` → parent offsets.

### #136 — the sound / voice layer + the per-character state helpers (ports 2026-10-14)
- **Sound pool record** (`*(sys+0x364+4 id)`): u16 n +0, u16 next +2, voices +4 (8 B each: buffer wrapper,
  owner), device +8, u16 wave resource +0xc, module +0x10 (IDA's decompile mistypes it). Loaded lazily on first
  use (one DirectSound buffer created, the rest duplicated); voices taken round-robin from `next`; owner 0 =
  one-shot, 1 = held (looping channel / voice line).
- **Placement** (`0x40bb90` and its inlines in `0x407ba0` / `0x40a010` / `0x450ef0` / `0x489280`): listener
  (`0x451200`) vs the body span (dx 0 inside, else the nearer edge, a tie takes the right); volume = base + 3000 *
  (effects per mille - 1000) / 1000 + falloff * max(0,|dx|-8000) / 120000 + falloff * max(0,|dy|-16000) / 48000,
  clamped [-10000, 0]; pan = 10000 dx / 128000; falloff 0 = -5000, 1 = unplaced, -16000 also culls past
  19200 x 11200; past 128000 x 64000 culled. The one-shot players take the voice BEFORE the cull (`next`
  advances even when nothing plays).
- **Voice sets** (char +0x15b54): groups of 0x510 B (u16 priority +2, u16 chance per mille +4, u16 n +6, 32 lines
  of 40 B, cooldown reset +0x508 / remaining +0x50c ms); each cue (`0x4099a0` / `0x445fd0`) first runs the set's
  clock (mode 0 only, GetTickCount deltas: cooldowns, fades, line ends), then cooldown, chance, then a line
  already sounding: same group -> yield; lower priority (or equal with `force`) -> cut (mode 0/1) or fade (mode 2,
  -fade_step per cue); then a random line not used since the group last cycled. `0x445fd0` with a delay QUEUES the
  cue at +0xc76c (delay) / +0xc770 (u16 group) / +0xc774 / +0xc778; a lower-priority cue does not replace a queued one.
- **Pit timer** `0x487730`: over a region-C 1/3 cell (nav_c_check on, not +0xc7ec, status[11] clear, body
  +0x288 not 0/1) the u16 +0x158be counts; past 20 ticks it fires once (the fall-warp path in `0x485fc0`).
- **u16 halves**: char +0xc7e8 (max air jumps) and +0x158bc (air jumps used) are u16 in every access; +0xc7ea and
  +0x158be (the pit timer) are separate. `0x4874b0` stores the action length u16 (the decompile shows a dword).
- `0x5b54d0` (HP add) writes `*out = 0` WITHOUT a NULL check when party status[1] is set; `0x485fc0` passes NULL
  there (never reached with status[1] set in the corpus).
- Party `+0x448` = 18 u16 status timers; table `0x628764` (0x8c B records): +0 "stuck" flag (`0x485f70`), +0x2c
  the threat weight (`0x485f30` / `0x47e330`).

### #137 — the gimmick pass `0x59afd0` / `0x59b170`: switch codes, switching, links (port 2026-10-15)
- **Per-actor step `0x59b170`** (after a u16 `+0x2a0` hold countdown): 70100 one-shot plate (part-0 box overlaps the
  player: sound 12, +0x284 = 1, on); 70130 plate (on while overlapped, off once not); 70215 weight plate (`0x5564e0`:
  kind 2 → any kind-2 rider within 400, else weighing riders; kind 0 / > 2 switches off when empty); 70600 lever (kind
  2; the LEADER riding it (`0x5568e0`) switches it off, then script mode 3 + links unless the script returned 6);
  70800 area (`0x5567a0` any weighing character, or the box of actor handle `+0x2d0` > 0; kind 1 never switches off);
  70810 follower (link `+0x298`'s state; `+0x2cc` == 1 follows, else inverts; holds 20 ticks EVERY step); 70830 timed
  plate (faction-2 characters with id `+0x2cc`..`+0x2d0` in the area widened 3200 left / 6400 right; two-tick
  debounce on the actor body's `+0x58` / `+0x5c`; switching on also needs someone in a 6400-wide strip at its x).
- **Hit** (`+0x294`, cleared): `+0x290` 1/2 = break (`0x555bd0`; if `+0x2cc` != 0 and off: unlisted, switched on, else
  released), 3 = toggle, 4 = on; then the hit script (mode 4) if it has a handle.
- **Switching `0x40afe0`** = per-code effect (70400 / 70450 bridges: sound + 20 dust, 70400 also leaves every list;
  70820 solid ↔ passable; 70850 gathers the party at its body `0x54efd0`; 70220 by `+0x2cc` 90..94: shots / invert /
  warp `0x54ecf0` / power shot (pose 147); 70251/70252/70371 glow `0x408100`) → the 12-byte step record of the new
  state (`+0x208`: state, clip, u16 sound) → the script (mode 3) → `0x40be30`: every actor whose handle == `+0x298`
  (`+0x29c` inverts the state; `+0x288` == 0 stops after the first match), recursively. 70230 (a resting crate plate,
  kind 1) that is on cannot be switched (returns 0). `0x59b170` / `0x40afe0` / `0x40be30` inline the effect three
  times, differing only in the bridge sounds (`0x407ba0` vs a pool voice placed by `0x40bb90`) and `0x40afe0`
  expanding the 70220 shot emitter `0x40ac90` inline.
- **`0x40b8f0` (event runner) ignores its 5th argument**; it returns the script engine's result, or 24 when the script
  set runner `+0xc` (room change): sys+0xaa8's 24-byte records below state 3 → 3 with 400 at +0x14, then the
  "StartEvent" line + exactly `0x43e3a0(sys, 4)` inline (surface sets / sound pools / GDI sets of load group ≥ 4).
- **Doors are the TOUCH pass, not the gimmick pass** (corrects #134): in rh-my-play the room changes return 24 from
  `0x59bdd0` → `0x59c240` → `0x40b8f0` (3 of its 8 calls); the gimmick pass's scripts (5 hit-tail, 7 via `0x40afe0`)
  all return 0. A step result other than 0/1/2/6 makes `0x59afd0` re-poll DirectInput and flush the input manager of
  every active party slot (except id 100000104), then continue.
- **Touch pass `0x59bdd0`** (the room loop calls it when ring id 37 or 38 is pressed; 38 = `pressed`, else char
  `+0x15a80` must be set): refused with a hostile (`0x4416c0` == 1) targetable character within 20000 x 16000 of the
  player (`0x47b7c0`, body centres; the y centre is the box below the margin), mid-action (pose != 0 and u16 `+0x56` / 100
  > 1), faster than 24000, airborne, or standing on a kind-2 (`+0x1b8`) platform with `+0x2f8`. Two probe rects
  (`0x4812c0`, by facing): OUTER 4000 wide starting 800 ahead of the box, INNER 3200 wide starting 800 inside its
  front edge, both from 1600 above the body's top, `h + 1600` tall. Entities of the +0x2790 list are matched by
  `+0x1e4` (1 inner, 2 outer); the NEAREST to the inner rect's centre (|dx| + |dy| of part centres) runs its script
  with mode 2 and `f00` = the room-loop object (not world+0x1044); result 0 → the next nearest (a 128-byte seen
  mask); 6 → returned; anything else (24 = a room change) → input re-poll `0x40fe00` + every room's flush `0x411560`,
  returned. With no candidate the first actor whose box meets its rect and whose `0x59c240` acts: 70216 on, off
  again unless `+0x28c` is 1..2; 70217 locked (`0x54ed80` uses a key item: "You used %s." / breaks a worn one, else
  "You have no key…" + sound): opens with `0x40afe0(…,1,0)` inlined; 70220 / 70353 / 70357 / 70358 / 70363..70366 on.
  The room loop returns a touch result only when it is 1 / 2 / 6 — a 24 is dropped there (the unload already ran).
- **The room loop `0x58f360`'s pacing machine, exactly** (locals in this order — the render `0x48c150` gets their
  address: last pump, budget, last update, state, step 16, fps t0, fps count, elapsed, now, fps; budget starts 17):
  state 0 pumps (`0x5b1030`) and goes to 2; state 1 = render (+ "Pause" every other 30 updates while paused) + Flip,
  then on the NEXT pass: budget = budget - last + now (cap 100, unsigned), last = now, pump, 2 once budget > 16;
  state 2 = one update, then on the next pass: if now - (that update's time) > budget → budget = 0, state 1, else
  budget -= 16 and state 1 once it is <= 16. GetTickCount: once at entry, once per pass (+ inside the update).
  The update's keys (the leader's first input manager): 20 leader swap (`0x59aa40`, any member; 40-tick hold at
  input +0x16c), 18 pause, 42 / 43 the horizontal camera lead (-52000 / -30000 / -8000, room +0x4058 = 0), 40 / 41
  the vertical one (-40000 / -27200 / -4000), 11 cycles room +0x4058 (0 → 1 → 2 → 0 + lead -30000), 34 exit (6),
  21 / 22 / 23 the party / item menus, 16 the main menu (not paused, not two-room play world+0x27b4 == 2), 37 / 38
  the touch pass. A waiting event (world+0x27ac) instead ends on any key pressed in the last 100 ms (+0x78 = 1)
  or when its tick budget (+0x60, counter +0x74) runs out — result 6.
- **Event zones `0x59a1f0`** (room loop +0xf0 state, every pass): the leader is "able" = pose 0, |vel_x| <= 24000,
  grounded (the entity mover probe). The FIRST live actor with `+0x274` (zone id) whose box meets the leader's
  (`0x59a7c0`: codes 70101..70103 not in state 2, 70440 / 70610 / 70620 not in state 1) is the zone; its record =
  the world+0x1038 table entry (20 x 12 B at +0x1c: u16 id, the event id +4, u16 arg +8); DONE = the room's flag
  (+0x8 records {id, state}, u16 count +0x2008) for that event has state 1. A hostile near the leader (48000 x 20000;
  56000 for a not-done zone, which also checks every active party member at 48000) sets a 30-tick rest. Not done,
  rested: `+0x278` kind 1 fires on entering a NEW zone (cur != under) unless a live band-96 entity is within
  32000 x 16000 of its centre or a scene runs (world +0x2770 / +0x2764); kinds 2..3 (and kind 1 once inside) fire
  on the up press (ring id 35 consumed) while able — or, for the zone world+0x27ac+0x68 names, after waiting 40
  ticks; kind < 1 / > 3 fire at once. Done zones fire when holding UP fills a meter (+200 per tick, +30 during a
  scene, -40 when released, fires at 10000). `world+0x2768` locks: no zone fires. A fire returns 1 with (event,
  arg, zone id) for the scene start. rh-my-play: 8 fires.

### #138 — the room setup `load_room 0x586010`: a NEW world per room, the entry roll, the result loop (port 2026-10-15)
- **Every room load deletes the world (`0x54bfb0` + delete) and `new`s a fresh 0x27b8-byte one (`0x4017d0`)**; the
  room loop object survives (its +0x14..+0x3f / +0x40..+0xcb / zone state / BGM pin are cleared, camera leads
  -30000 / -27200). Every entity band then gets a fresh body array (`0x58cf60`: delete +0x40, `new(n * 0x294)`,
  +0x44 = n, alive = 0): 64 bodies for band64 / the 32 characters / the 128 actors, 1 for the 1024 particles /
  band 96 / the 128 at world+0x2560. The view's 27 draw pools (+0x54, 8-byte {u16 count, u16 cap, buffer of
  60-byte nodes}; record 0 unused) are freed and re-`new`ed every room with fixed caps (0x80 / 0x1b8 / 0x400 /
  0x60 / 0xe0 / 0x94 / 0xc8 / 0x40 — `src/room_load.c` POOLS, in allocation order).
- **Entry gate**: the caller's gate id is matched (u16) in the room record's zone table (+0x1c, 20 x 12 B); its
  +4 is looked up in the area table (world+0x103c, 336-byte records from +4, u16 count +0x54004): an area whose
  map (+4) differs from this room record's +4 and whose id is not 999999 sets room loop +0x24 = 1. The GATE ACTOR
  = the first live actor with a zone kind (+0x278) and zone id (+0x274) == gate (gate 0: any); fallback the first
  with any zone kind; none → "The gate is not found." + exit(0).
- **Map NPCs present at entry** (every live character with `0x58cfe0` != 0 — alive, part 0 active, party +0x44a
  == 0, +0x1f8 == 1 → its +0x1fc id — and `0x58cfc0`: +0x1f8 == 1, faction 2): with a keep list (+4 ids, u16
  count +0x84) one not on it is released (`0x4467d0`); without one a roll `(rand() * 1000 / 0x8000) % 100 > pct`
  releases it, pct by its presence class char+0x15b58 (set by the room population `0x58d460`): 0 → 70, 1 / 9 →
  100, 2 → 25, **3..8 → the previous character's pct (one stack local; uninitialized before the first)**. A kept
  one (not class 9) within 24000 x 16000 of the gate (68000 x 24000 with the `wide` argument; `0x47b7c0`, dy
  -8000) is released too. The corpus never reaches this pass (0 hits at 0x587288 / 0x587250).
- **The map resource id goes to `0x587970` as `mov dx,[rinfo+0xc]` over the fd4 still in edx** (upper half =
  room loop +0xd4's); the loader reads the word.
- **The result**: the start event (`0x40b8f0` mode 0) 1..3 / 6 end the room without running it; else the room
  loop runs, and after EVERY run the loading log flag 0x8a6b54 = 1 (the "Start StartArea" … "Start Area Loop"
  lines are written only until the first room has run). Room-loop result 1 → the zone script (room +0x4024 /
  +0x4028, mode 1): 11 = run the room again, 1 / 2 / 6 replace the result, anything else keeps 1; 2 / 6 / 10 end;
  4 → the mode-5 script (6 → 6, else 4); 5 → BGM change 27 (`0x40a5d0(…, 1)`); 3 / 7..9 / other → run again.
  Then `0x58e330(room +0x40ac)`, `0x56dc20`, and for results 1 / 2 with no wait record the scene runner gets
  `0x41a890(10020)` and is deleted.
- **The map sprite's palette** (unless `0x49a050`: already built): descriptor sys+0x1b0c kind 3 = per-channel
  tint `0x491740` by time of day 0x8a93fc (0: 1000/1000/1000, 1: 1000/700/600, 2..5: 300/300/400, + the gamma
  LUT 0x8a9410 when 0x8a9510 != 0 || 0x8a9514 != 1000); otherwise the descriptor's palette (+0xc) or the sprite's
  own (`0x4178e0`, via the swap table +0x8 → `0x417bc0`), kinds 1 / 2 tinted per entry (`0x4182d0`: time 0
  100/100/100, 1 100/80/70, 2-3 70/70/80, 4 60/60/75, 5 80/80/85; kind 2 at time 3 90/90/90), gamma-mapped,
  copied by `0x491770` (byte 3 of each entry never written). The corpus: kind != 3 on all 16 loads.
- `0x587ce0` (sys+0xaa8 timed sounds → state 3, fade 400) is the same loop `0x40b8f0` inlines; `0x4022d0` (a
  stdcall; load_room passes ecx anyway) repeats the gate-actor search for the wait record's +0x68.
- **The room's persistent state room+0x40ac** = two tables: +0 512 x {flag id, value, -} (count +0x1800) and
  +0x1804 2048 x {actor handle, switch state, map} (count +0x7804). At room end `0x58e330` saves every live actor
  with a handle: kind +0x2b0 3 = not saved; state = +0xc; map = 0 (kind 1) / the room record's +4 (kind 2) /
  **the previous actor's (any other kind: one stack local, uninitialized before the first)**; a new handle takes
  the LAST free (id 0) record, else appends (2048 full → "The object perpetuity state area exceeded" + exit). At
  entry `0x587db0` reads the state back by handle → `0x41e600`. `0x58d3b0` (quest records 0x6b7ee8, 1212 B,
  0-terminated: [0] own flag, [2] prerequisite flag, [3] its minimum) = 0 below the prerequisite, 2 when the own
  flag is set, else 1 (open); the partner's view record (`0x58d210`, only in maps 1010 / 1020) counts the open ones.
- **The world `0x4017d0`** allocates in a fixed order (fader 0x2c, 64 x 0x258, 32 x 0x15bb0, 128 x 0x2fc, 1024 x
  0x284, 96 x 0x20c, 128 x 0x1f8, grid 0x2cb044, view 0x78, 0xa52c, runner 0xb2c, 5 lists 12 B + 5 x 0x200); none
  of the big blocks is cleared (retail relies on the room setup / the map decode to fill them). `0x54bfb0` stops a
  character's playing voice lines (`0x5bb8e0`) before freeing its voice set.
- **The formation `0x41dc90`** (every room entry + scripts): per active member with a character, the formation
  kind (the first active slot with the same slot id's +0xa00, 255 / no id = room +0x4054) → char +0x14828 x3
  (0: 0 0 0, 1: 0 2 0, 2: 1 2 0, 3: 2 2 1, 4: 4 2 3; **other kinds keep the previous member's three values** —
  one set of locals, uninitialized before the first). The leader (or everyone when there is none) gets follow
  mode 2; the rest by the follow mode (slot +0x9fc, 255 = room +0x4050; slot id 100000104 never 2): 1 = mode 1
  behind the leader, 2 = mode 4 at 4000 x (order +0x9f8 - the leader's), else `0x41e020` mode 3 at the same;
  4800 x (members placed ahead: the leader, a lower order, the same order in an earlier slot) as the follow
  distance; the side = the body's facing.
- **The map resource `0x587970`** = the DATA resource read front to back (no bounds checks): 4 + 48 skipped
  bytes, a 0x34-byte head into the object (+0x20 / +0x24 / +0x28 the dims, +0x2c the object count), the cells
  (28 B x the three dims), then per object a 60-byte record + four arrays (counts at +0x1c / +0x20 / +0x24 /
  +0x28 of 4 / 12 / 256 / 8 bytes).
- **The room population `0x58d460`** walks the map's objects by code (rec +0x10): 50000..59999 = a character
  into the next free of the 32 (round robin from room loop +0xcc, 32 tries; `0x41f200`, then +0x15b58 = array A
  [6]); 80000..89999 = an effect into the next free particle (from +0xce, 1024 tries), else **the lowest +0x280
  priority under 20 is evicted** (`0x556180`, scan from the cursor's start; the first candidate is taken
  regardless of the initial 10); 70000..79999 except 71020 / 71030 = a device in the first free actor
  (`0x431e30`, 25 args incl. the area: the point widened by B's points 0 / 1 when set); 60000..69999 = a structure
  in the first free of world +0x2560 (`0x438a60`; kind 8 for rec +0x30 0, 15 for 1, **else the previous
  structure's** — one stack local). Ids (A[1], A[3]) below 1000 and not 0 get + 1000 x the map id. The record's
  u16 +0x18 goes to the inits as a word pushed over a register's stale upper half.
- **The device init `0x431e30`** (an actor from a map object; ~95 codes 70100..70910 / 71010 / 71031 /
  100138..100145, anything else fatal "Unknown Object Type Device."): one sound channel (the old ones stopped,
  `0x426490`), the object's fields (area +0x2b4..+0x2c0, parameters +0x2cc..+0x2d8, goal, link, kind +0x28c;
  **+0x2a0 / +0x2ec / +0x2f4 are u16 stores**), +0x2e0 = the 0x693808 row keyed by the room record's +0x140
  (else row 0), then per code the entity setup (kind 2, tint 9, 4 fx records — MSVC inlined `0x426620` into 18
  cases verbatim), track / collision / step records / zones / tints. Codes 70410 / 70411 split by the kind
  (+0x28c): 2 = a mover (area shifted by -100 x the box offset, +0x1c4 = 100, list +0x2794), 3 = passable, else
  solid; **70411 sizes by the +0x2e4 argument 0 / 1 / 2 (30x44 / 30x35 / 30x28 cells), other values read two
  stale stack slots**. 70362 returns at once (no tail) when `0x426440(1,1,1)`. Tail: the ride mode (the
  object's, else 3 for the solid ones), the saved state (`0x41e600`), the handle, the lists (+0x2788 + a world
  serial for the faction-2 ones, +0x2794 movers, +0x2798 material), parts copied from the previous part
  (`0x438740`) unless multipart, the offset to the followed entity. 70480 spawns its own platform 100144
  (`0x556ef0`, anchor 2 below it).

### #139 — the character init `0x41f200`: the dramatist override, the tint = the code, the difficulty HP (port 2026-10-15)
- **Dramatist table 0x6b6ea8** (52-byte rows: handle, code, name +8, u16 track +0x30; 0 ends it) keyed by the
  handle argument: the row's code replaces the argument's only when a5 == 1 (the party) or the argument's code is 0;
  its track (when != 0) wins over the variant's; its name (when non-empty) is copied over the stat block's name at
  the very end.
- **The tint = the code** when a11 is not 0 / 1 (0 → 13, 1 → 7; there is no else): the entity +0xfc / +0x100 and
  char +0x15910 then hold the character's code.  58010 forces 12.
- **Difficulty** (world+0x2780): the stat row's HP h: 10 → h - min(h/2, max(40% h, 8)), stats +0x64 / +0x6c -4;
  20 → h - min(h/2, max(25% h, 4)), -2; 40 → h + max(10% h, 4), +4; 50 → h + max(15% h, 8), +8 (stats clamped at
  0); then HP (at least 1) and MP each go through `0x426e00(v, 1000, rand x 1000 / 0x8000)` = q + r x d / 1000 - d
  with d = min(50% q, max(20% q, 2), 100) — a jitter of up to +-d.  Cur = max + the +0x84 / +0x9c (HP) and +0x88 /
  +0xa0 (MP) bonuses.  The base row (0x426fd0: stat table 0x67ac58, 220-byte rows, level 1) also draws one rand for
  +0xf4 = row[11] x (750 + rand x 500 / 0x8000) / 1000.
- **The pacing** (5 draws, retail evaluates the last argument first): +0xc87c = 950 + 50r, +0xc87a = 750 + 100r,
  +0xc878 = 750 + 100r, +0xc876 = 950 + 50r, +0xc874 = 650 + 100r (each r = rand x n / 0x8000 in draw order); the
  per-type `0x427670` kinds 2..5 redraw the same five with other bases, 0 / 1 / 6 / 7 are flat.
- **Gates (return before ANY epilogue: no list, no handle, no AI reset)**: 58010 spawns only when the time of
  day sys+0x289c is not 1..4 (`0x426420`); 51022 / 51061 / 51062 only when `0x426440(1,1,1)` or the grid's +0x1c or
  world+0x27b4 is set.  Townsfolk (and 50013 / 58010) get +0x15908 = 1 INSTEAD of the world list +0x2788.
- **Skill / AI records**: skills (cap 64) carry the empty string 0x8a9b6c as their +4 name and mode +0x2f8 = 1; the
  AI skill records (+0xca28, 320 B, u16 count +0x14228) and the approach records (+0xc8a4, 48 B, u16 +0xca24) have
  **no capacity check**; an AI skill record binds only a LEARNT skill (u16 id match), else nothing is added.  A
  combo (`0x427430`, cap 64; skipped for a non-direct one whose skill is not learnt) sets its id count to 1, the
  second id SETS it to 2 and each later non-zero id increments it — so a zero second id with a non-zero third
  leaves the third past the count.
- **Arche (50010)** is built in place (not `0x426620`): her own box (2000 x 5600, -30 / -24), every body reset
  (state, action, clip, region flags of part 0 copied to the rest), the multi-part table freed, tracks 139..141 +
  142, her skills from 0x6907c0 (16-byte rows: code, skill), six hand-built AI records (10101 / 10117 / 10102 /
  10104 / 10109 / 10118; 10117 gets +0x128 = 20) + 13 by `0x4287d0`, 18 combos, voice 50010.  `0x431ba0` (every
  character, the party mode = stat +0xd4) re-tunes only her: mode 1 = the look-up pose 700 / 75, +0xc848 600,
  +0xe8 1, stand clip 0x62def8; else 500 / 78, 200, 0, 0x62a8c8.
- **Home posts**: part 0's right / left +- 32000 / 16000 / 20000 for the AI modes 5 / 6 / 12 (8000 for 58010),
  y = part 0's bottom; for anchor 3 body 0 is lifted by +0x1f4 unless +0x1f8 == 1.  0x555f00 takes ONE argument
  (the handle; the decompile shows two).

### #140 — the party member create / attach `0x58e170` / `0x5b4530` (port 2026-10-15)
- **Every room entry re-creates each party member from its slot**: the next free of the 32 characters (round robin
  from room loop +0xcc, like the map population; none free → retail inits NULL), `0x41f200` at the gate entity's
  body-0 FEET (x, y + h; anchor 3, +0x1f8 = 2, handle = slot id +0x9f0, code = the dramatist row's for that id,
  else slot +4), then the attach: slot +0x9f4 = the character, its stat block = **the slot's +0xa10** (so the stats
  live in the party slot and survive rooms; 0x41f200's own block at char+0x274 is only the scratch it was built in),
  the pacing re-rolled by slot +0xa04 (0x427670's switch inlined: 5 draws for kinds 2..5), +0x1dc = the room's
  +0x4018, the handle, the brain (slot +0 = the input manager → +0x158a4, else +0x200 = 1), respawn on at body 0
  (x, part bottom), Arche's party-mode look-up again, +0x15900 = 40 (0 in two-room play, where codes 50010..50013
  also get the member pose 107 / 112 / 6000).
- **Equipment recolour `0x5b4a10`**: base bank = track 0's (+0x270 keeps it; a track already in the clone range
  884..908 keeps the old base); its palette is recoloured by every item of the slot's room whose owner (+0x2014
  records, 16 B, count u16 room+0x4010) is the slot id, with +0x78 set and a swap table +0x2b4 (`0x417bc0` inlined).
  Only when something recoloured (or the track was already a clone): each live track (+0x48, 8 x 20 B: bank, -,
  on) not yet a clone takes the first clone bank whose descriptor sys+0x18e0[b]+0x10 is 0 (marked 1; `0x4179b0`
  copies the descriptor, one entry, no frames, the aux records, the palette kind + +4), its frames are freed, and the
  clone's palette buffer (descriptor +0xc, 1 KB, allocated once) takes the recoloured palette.
- **Skill refresh `0x406ec0`** (attach: cycle 0 = only the modes): every skill's mode +0x2f8 = 1 when its +0x2fc is
  set, else the member record's mode (stat +0x148: 12-byte {skill id, mode/class, u16 slot}, count u16 +0x144;
  `0x426fd0` sets every slot to 255).  Cycle != 0: the class (stat +0x140) steps 1 → 2 → 3 → 1 until one has a
  member skill whose table row has +0xa8 (2 tries, else 1), then the class's slot cursor (u16 stat +0x138 + 2 x
  class) advances (mod 10, 9 tries) to the next member skill that is learnt, has +0xa8 and passes `0x407320`; none →
  the cursor is 0.  The first try passes 0x4071f0 the cursor over a register's stale upper half (it compares u16).

### #141 — the scene loop `0x59f2c0`: the session object, keep lists, defeat, the save header (port 2026-10-15)
- **The session object** (`this`): +0 the room loop object (a fresh 0x910 per room: `0x5a3c40` clears the WORLD
  POINTER 0x8a9b50 and builds three 0x24-byte pool objects {.., +0xc: {0x5a0 buffer, 40, u16 0, u16 0}}), +4..+0xc
  three KEEP lists (0x88: map id, up to 32 NPC ids, u16 +0x84 count, u16 +0x86 age), +0x10 the AREA table
  (0x5400c: +0 the map table 0x693848 (64-byte rows), the 336-byte areas copied from 0x6940c8 from +4, u16 count
  +0x54004), +0x14 the FILL table (0x7808).  The party ROOM record (0x4120, 8 slots x 0xeec) is allocated here
  and deleted at the end.  Globals 0x8a9400 (u16) / 0x8a9408 are zeroed at start.
- **Area cross-reference `0x585000`** (every area at start): the map table row of the area's map (+4) fills the
  area's zero fields (+0x110 / +0x10c / +0x114 / +0x140 from row +0x2c / +0x34 / +0x30 / +0x38; u16 +0x144 /
  +0x146 from +0x3c / +0x3e); then every OTHER area's zone (20 x 12 B from +0x1c: u16 gate, +4 target area, u16
  +8 back gate) that targets this area becomes a reverse link here (when no zone of this area has that back gate
  yet: the first free one = {back gate, from-area, gate, 0}).
- **Start flags**: event flag 100100101 is found / added and then its record's ID is set to 0 (a free slot);
  100100102 gets value 20.  `flag_add 0x4c5830` takes the LAST free record of the 512, else appends.
- **Per room**: the area's flag in the room record (+8, 1024 x {id, state}, u16 count +0x2008; full → "Area
  state over" + exit) = 1; its keep list is used only when it is at most 2 rooms old (else its map id is
  cleared); the leader slot (+0x200c) gets the room's input array (`0x4cc5a0`: the brain reset — NPC brain
  without input, the AI timers / u16 cooldowns re-armed from +0xcb44, a ground probe).  After the room:
  `0x5a3e20` ages every keep list, then refreshes the current map's (or the first empty / the OLDEST one,
  age 1) with the live map NPCs (alive, body 0 active, party +0x44a 0, +0x1f8 1, their +0x1fc id, +0x1dc 2);
  `0x5a3ff0` drops every slot's character, releases every entity of every band, frees the room loop, zeroes
  25 descriptors at sys+0x26b0 +0x10, unloads resource group >= 3 and clears the frame cache sys+0x2754 (28-byte
  records, u16 count +4).  A change of map (results 1 / 2 / 10) drops every MAPPED actor state (+0x1804 records
  with a map: handle = 0).
- **Defeat (results 4 / 5)**: with a retry point (room +0x40d0, and +0x4080 == 0) the next area = it, every
  active member (not 100000104; status-2 members too) healed to max HP / MP with +0xe58 cleared, gold (+0x4014)
  loses 10% (`0x419c00` with a negative amount: no cap check), `*out` = 1; the defeat counter +0x40b0 counts up
  (saturating); then the defeat scene (`0x59cfc0`) and save 10030.
- **The save header** (load path): a 4-byte length, then up to 0x25c bytes: [139] = 10001, [140] = the save id
  (else the load fails and the session ends at once); [0..7], [136], [137] = each section's STORED size (the
  reader zero-fills each record to its capacity: version tolerance).  A new game's room record: +0x405c..+0x4063
  = 0, 0, 0, 1 (u16) and +0x4064 = 0 (a u16 1 written there first is overwritten by the dword).

### #142 — the party API: the start party, levels, inventory caps, the class fit (port 2026-10-15)
- **The session start by start area** (room +0x4104, `0x4c5350` then `0x4e59a0`, `{mode, room}`): 1 (a new
  game) — the area level key +0x401c = 1, the party levelled, then the START MEMBERS from the config
  (**(sys+0x320)): +0x804 on → Arche 100000101 (slot 0, order 2) at level +0x814, +0x83c → 100000103 (slot 2,
  order 3) at +0x84c, +0x820 → 100000102 (slot 1, order 5) at +0x830 — each with its starting items and the
  leader set to Arche when there is none; all healed, the retry point cleared.  1010 — key 0, gold +5 up to the
  cap, Arche ensured, next area 210110 / gate 101.  1020 (mode 1) — when flag 100100101 is 500 and 101200101 is
  0 / 50 / missing: next 200115 / 102, everyone leaves, flags 490 / 5 / 20, Arche + 100000102 rejoin.  2 —
  key 19, three members ADDED (`0x4cc820`), the start equipment / skills, flags 1500 / 0 / 1, next 410230.
  1010 (mode 1) with flag 500: next 230140 / 106, the party dismissed and three rejoin; with 2900: next 210110,
  everyone's held items re-equipped where they fit.
- **Levels** (`0x408dc0`): the row of 0x690b40 (16 B: key, level, minimum, gold cap; a negative key ends it,
  an unknown key takes the last row) for +0x401c; +0x4020 = the cap; every member below the level gains levels
  one at a time (a pending bonus +0xae8 > 0 is spent first; else the next stat row of (code, level + bonus) is
  applied by `0x409150` and the 0x4dc stat block mirrored to +0x4e8; the active ones play the cue `0x55fdb0`
  unless quiet, keeping the first pre-level-up copy at +0xc), and +0xaec is raised to the minimum.
- **Inventory** (room +0x2010, 16-byte records {item, owner (slot id), u16 count, u8 flag, -, def}, u16 count
  +0x4010): at most 512 records and at most 48 unequipped GEAR items (category +0x2ac < 900); a member's starting
  items are the item rows with +0x2b8 == its id and +0x2bc set, granted once (count = the row's u16 +0x64).
  Equipping takes the item's equip slot (+0x78) off the member's other items; a member's stats recompute from
  its base + every item it owns (`0x413a00`: +0x80..+0x94 added, kind 1 also +0x98..+0xa8 into +0x124.., up to
  four per-mille multipliers {u16 index, value} at +0x2c0 on the 12 modifiers +0xa4), HP / MP capped at the new
  maxima.  The CLASS FIT (`0x416420`, the item's +0x7c): Arche 1 / 2 / 4 / 9, 100000102 1 / 3 / 5 / 9,
  100000103 1 / 3 / 6 / 9, 100000104 only 8.
- **Skill slots** (`0x4c6160`, the code's 0x6907c0 rows {code, skill, level, prerequisite} up to the level, not
  known, the prerequisite known): an equippable skill (row +0xa8) takes the first of 10 class-1 slots no usable
  class-1 skill holds, else the first free class-2 slot, else class 255; a non-equippable one class 1 / slot 0;
  an unknown skill class 255.

### #143 — the party characters' POSE handler: hit reactions, knockdowns, get-up, status inflict (port 2026-10-15)
- **`0x457ff0`** runs every integrator tick for 50010 (Arche) / 50011 (Sana) / 50012, BEFORE the action
  handler `0x45a300`; its return 1 (only the knockdown poses 107 / 111 / 112 / 115) skips the physics step.
  By the body pose +0x48: 2 turn-around (clip 0x62c8a8; the facing flips when frame +0x72 hits 1, then the
  pose resets when the clip ends); 98 / 99 hit reactions (clip 0x62bf18 / 0x62bd80; on the first tick
  (+0x5c == 0) a voice line by the hit kind char+0x15ad0: 8 / 14 a 20% roll for line 17, 12 a 20% roll for 18,
  13 / 16 always 19; if that line was not played (no roll / not live / voice_place fails) line 9 — the
  fallback re-runs voice_place; the probe pass plays none; kind 8 also adds the effect record 100156 for 12);
  102 / 103 stagger (top margin 3200); 108 / 109 lie (no collide); 110 / 112 the blown-back falls in 6 phases
  (`0x4678f0` ramps vx to -20000 / -15000 / -10000 / -5000 / 0, vy to 64000, landing = dust ×8 + sound 132 at
  500 - rand·1000/0x8000; 110 phase 4 waits 10 ticks then gets up only when grounded); 113 get-up (a 10..19
  tick hold, then clip 0x62d898, then the landing sound of pool sys+0x574 at the effects gain - 500 + clip
  0x62da30; while waiting the clip follows the body state as the per-state animator does); 116 revive (clips
  0x62dbc8 → 0x62dd60, ends when char+0x268 is set or status 1 is clear); 125 / 126 look-up / revive clips.
- **Knockdown `0x459990`** (107 / 111 / 115; `aura` = 1): knocked to -40000 / -40000, phase 0 kind 8 (not the
  probe) re-arms the burn record 100157 for 60 ticks in the FIRST free effect slot (removing the old one), and
  Arche (party +0xd4 == 1) / Sana spawn their aura particle 100128 / 100129 unless one is alive; phase 2 lands
  with 8 debris particles 100080 + the pool sys+0x574 sound (the freq roll is drawn even in the probe pass).
  107 then sets pose 109 + status 10 (not in the probe); 111 lies 100 ticks then clip 0x62d0a0; 115 sets the
  room loop's hitstop (+0x3c = 1, +0x3a = 200) on phase 1 and clears it at phase 5.  All knockdown poses touch
  the switch below the body (`0x5b1aa0`, rect y + 3200, mode 0) outside the probe.
- **Status inflict `0x4593e0`** (status 1..18): length = row(0x628708 + 140·st) u16 +0x64 (+ dword +0x68 when
  char+0x15a94 == 0) + u16 +0x66 · rand / 0x8000 — **the jitter term is DRAWN TWICE** (the `max(0, x)` macro
  evaluates x again: a second rand when the first sum is >= 0); the party's u16 +0x46c[st] = length, the timer
  +0x448[st] = it, dword +0x490[st] = the value.  When it was 0 before: the party log line (1 "%s has fallen",
  2 paralyzed, 3 confused, 5 asleep, 6 poison, 7 "%s's defenses were reduced by %d.", 13 attack power) into
  the world message log (8 slots of 516 B from world +0x1024, the first free) when char+0xc794's room logs
  (+0x40a4).  Status 1 clears every other timer.  Sounds: 3 → pool sys+0x534, 7 → +0x530, 13 → +0x52c (13's
  plays before its message), freq 0.

### #144 — the SCRIPT ENGINE 0x40c380: chapter scripts first, then the default event by mode (port 2026-10-15)
- **The runner** (world+0x1054, 0xb2c B; IDA's cls_401D40 names every field from +0x2e0 up 4 bytes LOW —
  its `field_2E0` is +0x2e4, `field_57C` +0x580: read offsets off the asm): +0x0 the room loop, +0x4 the
  actor, +0x8 the room, +0xc STOP, +0x10 the door id, +0x14 the mode; the scene command block +0x1c..; the
  32-entry cast table +0x2fc (20 B {used, 1, actor, actor, 0}).
- **Order**: by the area world+0x105c — 3 → `0x4e1d10`; 1020 → `0x4e23d0`; 1010 → 8 scripts while flag
  100100101 is 0..500 (`0x4d7d80` the town intro .. `0x4e19e0`), 28 while 1000..2900 (`0x4fec40` ..
  `0x546670`); then for EVERY area the empty `0x4afda0` + 28 (`0x49d930` .. `0x4c45a0`; `0x4bdbe0` is listed
  TWICE).  Each returns != 0 when it handled the event (that result is returned); a script that only began a
  scene stops the chain through +0xc: **`0x49cb60` (scene begin) sets +0xc = 1**.
- **Default by mode** (no script took it): 0 the ROOM ARRIVAL — the teleport notice by the room loop +0x2c
  (1 "You have teleported to a safe place." / 2 "The teleport trap has deposited you ...", the message log),
  every active member's fade-in (char +0x158a8 = 2, +0x158ac / +0x158b0 = 40, +0x158b8 = 40 + 30·k), the
  room BGM (`0x40d9b0`; restarted only when the player lacks it or it differs; config +0x174 = music on), a
  500-tick wait command (+0x20 = 2), and on a map change (room loop +0x24) the area TITLE: the 64-byte
  {id, name} table **(world+0x103c) by the room record's +4 into the title node room loop +0x11c (+0x10 =
  200).  1 a DOOR: the first live actor with +0x278 and +0x274 == the door id (or any, id 0); state +0xc == 1
  → "The door is locked." (`0x49d6e0`), result 11; else a type-2 command (+0x34 = 3, 1000 ms) and +0x1c = 1.
  3 an actor SWITCHED: six talk records (+0x1d8 310140502 / 210140513 / 270190501 / 300250501 / 340165501 /
  360160501: the party joins the cast, the leader faces it, `0x402d40` / `0x406210` / `0x411610`), the save
  statue 70100 (`0x408730`, then the room BGM restarted with fade 20), the chest 70220 (`0x4081d0` "treasure
  chest"), drawers 70363 / 70365, shelves 70357 / 70364 / 70366, closets 70353 / 70358, 70302..70304
  (`0x407970`); an opened actor then takes its first free idle record (+0x208, 12 B {state, clip, u16 sound},
  u16 +0x268) — 70230 keeps its state when +0x28c == 1, 70251 / 70252 / 70371 glow (talk) or spark 100134 /
  100135 (chest), 70820 turns solid.  5 → `0x40a340`.  7 the time of day (room loop +0xd4) = flag 100100102
  when 10 / 30 / 40 / 50 / 60, else 20.
- **Scene end `0x49cd70`**: the voice track stops (BGM player `0x5bcfb0(0, 50, 0)`), the room loop's two
  scene records +0x54 / +0x90 and the hitstop clear, world+0x2760 (no idle anims) / +0x27a8 = 0, both views'
  +0xc refreshed (`0x49ce70`), every live character's command + AI reset, +0x268 / +0x15b5c = 0, runner +0x2e4 = 1.

### #145 — the scene COMMAND builders: message box, cast commands, talk turn, flags, doors (port 2026-10-15)
- **Message box `0x49d6e0`** (runner +0x20 = 1): +0x7c the kind, +0x2e0 the speaker, +0x2dc / +0x80 (the
  speaker's +0x1e8 for kinds 0..2), text +0x8a, title +0x28a (the given name, else "" or — own-name flag — the
  speaker's party name), u16 +0x2e8 the face only while the voice bank (sys+0xaa8) is loaded and config +0x1ac
  is on.  Kinds 0..2 need a speaker (none: nothing is set, not even +0x20); one without parts logs
  "GetHeadLeftRight State Count Over." (the code) and goes on.  The VOICE line +0x84: key 32 keeps the old
  one, 0 clears it, else the row of 0x6b6568 (16 B {record, key, u16 +8 facing left, +0xa right, +0xc alt})
  by (the speaker's map record +0x1d8, key) — none: 0; with runner +0x2f0 set the speaker is dropped (kinds
  0..2 / 4) and the alt line used.
- **Cast commands** (char +0x15b64, after clearing +0x15b8c / +0x15b68 / +0x15b6a / +0x15b90 / +0x15ba8 /
  +0x1429c / +0x147a0; the runner +0x20 = 4): 2 face (+0x15b74 the side, `0x401e60`), 3 join (`0x401f50`),
  4 the weapon STANCE (`0x402d40`: Arche 50010 / 100165 / 100167 / 100168 with party +0xd4 = 0 → 3 draw when
  asked, = 1 → 4 sheathe when not; +0x15b9c 1, +0x15b88 100).  A cast record is the actor's own, else the
  first free of 32 — with all taken retail dereferences NULL (+0xc).
- **Talk turn `0x406210`**: the leader faces the target by the centre difference (> 0 right); with `step` and
  nearer than 3200 the party gathers to x = target.x - leader.w - 2800 (right) / target.x + target.w + 2800;
  the target faces back when asked (no +0x20); then `0x405e80`.  No target: the leader's own facing.
- **Flag set `0x41d190`**: find, else the LAST free slot, else append (512: fatal); both values 0 free it (id 0).
- **Doors**: placing (`0x41ec20`) x = door.x + dx, y = door.y + door.h + dy - actor+0x1f4 - actor+0x2c, facing
  99 = keep; spawning (`0x41f0e0`) takes the world character at the room loop's cursor +0xcc (& 31) that is
  dead and inits it there (`0x41f200` anchor 3 / 3).  Area title `0x403100`: the arrival's title for `dur`
  ticks + runner +0x20 = 9.

### #146 — the per-tick STATUS pass 0x487dc0 and the FADE 0x4878b0 (port 2026-10-15)
- **Gate**: the effects below run only while the character is tangible (+0x268 == 0) and not fading (+0x158a8
  == 0).  Status 4 (doom) calls the fall `0x5b4d00(0, 1, facing)` outside scene kind 2 / +0x1034; 3 keeps the
  stun mark (particle 100113 in +0xc824, +0x1f0 = 1); 1 weakened sets the strength +0xfc / +0x100 to 12 (scene
  kind 2: cured on the spot, party +0x54 = 1); 6 poison: bubbles 100107 every 8th tick (+0x206), a 5 % hit of
  the HP parts (+0x58 + +0x84 + +0x9c) every 256 ticks (512 for a party member) through the pending hit
  `0x4891c0` (kind 13, the world serial passed as old + 1 even when the counter wraps); a party member on grid C
  3 takes 2 % every 256 (kind 14).
- **Pose statuses** (each first drops the character's ten shot slots +0xc7fc..+0xc820): 1 (see above), 2
  paralysed → pose 118, 8 → 119 (+ the tint sys+0x2868), 9 a carried partner → 121 (800), 5 asleep → 117, 10
  fallen → 109 (released: 108).  While held the phase +0x58 is 20 below 50 ticks left, 10 below 100, else reset
  to 0 once past 10.
- **Buffs**: 15 haste (+20 to +0xc7d8..+0xc7e4, u16 +0xc7e8 = 2, after-images 100131 ×8 every 10th tick with a
  discarded draw first), 17 four orbit shots 100015, 16 two shields 100014 (both dropped after 2 hits, `0x48bb30`
  shortens the status by 25 per new shield), 13 attack up (+V[13] to +0xc7d8, sparks 100109 when grounded —
  the ground flag is UNINITIALISED in retail for move modes outside 0..3), 12 the guard radius +0xc7f8 (grows
  200 a tick to 8000, shrinks after; sounds sys+0x4d0 / +0x4d4), 14 / 11 the auras 100023 / 100024 (11 also while
  the slow flag +0xc7ec holds, 100 ticks).  Shot slots given up are flagged +0x204 = 2 (or 1), released only
  while fading.
- **Cure / decay**: unless intangible, each status whose row (0x628708 + 140 st) has +0x5c ends when no foe is
  within 48000 × 20000 (not 10), each with +0x6c counts down 1 a tick (`0x48bb30`: at 0 the cure line).
- **Fade** (+0x158a8: 1 out, 2 in; +0x158ac / +0x158b0 the cut, +0x158b8 the delay): the delay's end plays sys
  +0x4ec / +0x4f0; while shown, sparkles 100049 and per sprite row two 100098 from the cut line
  (frame height · +0x158ac / +0x158b0).  The room arrival starts it (mode 2, delay 40 + 30 k).

### #147 — the room loop's party chores: warp countdown, leader swap, pickups (port 2026-10-15)
- **Warp `0x59c750`**: a request (room loop +0x10) outside a warp-able room (world +0x1034 / scene kind 2 /
  +0x2768 / room +0x4080 set, or +0x40d0 clear) plays sound 6 and logs "For some reason, you cannot teleport
  here."; otherwise — and always for a teleport trap (+0x90c == 2: "You triggered a teleport trap!") — the u16
  countdown +0x28 (which also locks the keys) starts at 160 and each live party member fades out (+0x158a8 = 1,
  cut 0 → 40, delay 10 (k + 2)).  At 40 left the screen dissolve starts (world +0x1040: state 2, a random
  pattern 0..2, its tile grid reset); at 0 the loop gets 10 (the warp).
- **Leader swap `0x59aa40`** (the swap key, or forced when the leader can no longer act): the next slot after
  the current one's order (+0xa0c) that is active, not 100000104, has no input bound (+0x0) and is targetable;
  a voluntary swap also needs the current leader standing (or in a free move mode 1..3) and the new one too.
  The leader's slot hands over via `0x4c6830`, another slot swaps input devices; then the formation
  (`0x41dc90`), the zone state re-armed on the new leader's zone, cue sys+0x36c (volume only).
- **Pickups `0x59ca90`** (world +0x23e0, 96; +0x204 state 1..4 = taken / ending): touched by a member — gold
  (+0x1fc 1, +0x200 the amount) up to the cap room +0x4020 (the total earned +0x40bc saturates at 2^31-1); at
  the cap it stays (state 4) and the leader is told "You have all the money you can carry." at most once a
  minute (world +0x102c); an item (+0x1fc 2, +0x208) only by the leader: "You got %s!" (item table 0x6c0cd0,
  736-B rows, the name at +4) + the sparkle 100137, or "Your bags are full ..." at most every 10 s (+0x1028).
- **Party tick `0x5908a0`** (per room): while the room logs (+0x40a4), a member below 30 % HP (+0xa64 over
  +0xa68 + +0xa94 + +0xaac) beeps once (cue sys+0x3d8; re-armed at 30 %); the screen flash (+0x40e4) fades 16 a
  tick and clears its colour (+0x40f0.. = 255) at 0; a queued item use (u16 +0x4070, held while a scene runs by
  +0x4074): 1 = the auto-heal — `0x590660` picks the member an item of kind 9 helps most (≤ 30 % HP), else kind
  11 / 6 (unless +0x405c), else kind 9 at ≤ 75 %, else any (unless +0x405e), and that member's best usable item
  (by the value, then the fewest held); its use `0x5b1f10` logs up to 8 lines, else cue sys+0x37c; 2 = the chosen
  item +0x4078 on the slot +0x407c.
- **Quest count `0x49ce70`** (the views' u16 +0x134, refreshed by `0x59a910` after the field menu and at a
  scene end): only in areas 1010 / 1020, the rows of 0x6b7ee8 (1212 B) whose gate flag (+8) has reached its
  minimum (+0xc) while the done flag (+0) is unset or 0.

### #148 — the UI text layer: %-codes, word wrap, key tokens, the ruby table (port 2026-10-16)
- **Objects** (text control +0x170 → T; T+0 → W; W+0xc → G): W {+0 one 12-B position per glyph (u16 column,
  u16 line, +4 the %m value, u8 +8 forced break, u8 +9 break class), u16 +4 cap, +8 the plain text}; G {+0
  0x24-B glyph records (the 1- / 2-byte glyph + NUL, u16 +0x1c ruby-consumed, +0x20 ruby offset), +4 cap, u16 +8
  count, u16 +0xa bytes}.  A grid cell's text (`0x40fa00`) is its own G (cap 80, made on first use).
- **%-codes** (`0x40f040`, inlined again in `0x413ed0`): `%mN%` (≤ 10 digits, atol) = the next glyph's value
  (+4: a key-icon id), `%n` = a forced break before the next glyph, `%w` = break class 5; any other `%x` is
  dropped (2 bytes).  Only +4 / +8 / +9 are cleared first — the column / line words keep stale values until
  the wrap writes them.
- **Wrap** (`0x40e5e0`, width in BYTES: an SJIS glyph counts 2): words are a letter run (+ `'`), a digit run
  continued by `1`-`9` `,` `.` (a `0` ENDS it), an SJIS run continued while the next glyph is ・。、！？!? or
  the one after it is ）」』, else one glyph.  A letter word swallows one trailing blank or ! , - . ; ?, a number
  one blank.  A word that would pass the width (and is not first on its line) starts the next line; a %n
  inside a word breaks there too.  Break class per glyph: blank 4, `,` 2, `!.;?` 3 unless another of those
  follows; for an SJIS word's last glyph: ）」』 next → 4, else ・ 1, 。！？!? 3, 、 2.
- **Retail bug in that SJIS case**: the guard `idx < count - 1` loads only AX = G's count over a register
  still holding the position record's ADDRESS (`lea eax, [ecx+eax+9]` … `mov ax, [ebp+8]; dec eax; cmp edx,
  eax` at 0x40ec42), so it compares against `(address & 0xffff0000 | count) - 1` — always true for heap
  addresses below 2 GB: the record PAST the last glyph (a stale glyph of an earlier, longer text) is read.
  (IDA's decompile shows the intended guard.)  The EN corpus never reaches the SJIS path.
- **Key tokens** (`0x410610` on a message control: margins +0x14 = 1 / +0x18 = -9 unless config+0x254,
  line pad T+0x1c = 20; 33 entries via `0x411230`, 100 B: token, replacement, id 10000 + i, sprite sys+0xbbc,
  frame, dx, dy): `@@ZK` / `@@XK` / `@@CK` (8 / 9 / 10), `@@↑K` `@@→K` `@@↓K` `@@←K` (0..3), `@@ENK` (4, dy -4),
  `@@↑` .. `@@←`, `@@F1K`..`@@F5K` (16..20, four blanks), `@@AB` 9, `@@SB` 8, `@@+M` 24 / `@@-M` 25 (dx 2), `@@Z`
  `@@X` `@@C`, `@@EN`, `@@F1`..`@@F5`, `↑` `→` `←` (0 / 1 / 3).  Expansion (`0x43cf90`; inlined in `0x40e360`)
  is a plain BYTE search (no SJIS stepping), each hit → `%m<id>%` + the blanks; the search resumes after the
  replacement.
- **Ruby** (`0x4031c0` / `0x40fa00`): every record set walks the 2,267-entry furigana table 0x5cd978 (164 B:
  the kanji word, one reading per character at +0x10 + 9k, a context test id at +0xa0 for `0x4034f0`) with
  the SJIS-aware search `0x40fd20` — ~300k searches for the corpus's EN text, none matching.  A `#`-prefixed
  word blanks its first two records.

### #149 — the shop's screens: message window, "Party Member Status", the item fit (port 2026-10-16)
- **Menu context** (a 0x34-B stack object, `0x415420`): +0 the window manager, +0xc the room, +0x14 the result,
  u16 +0x18 its sprite set (sys+0xaac[i]: 8-B entries of frame arrays, u16 +4 count, +0x38 frames each;
  released by `0x415350` — every frame through `0x5b9390` + delete — which the room loop also calls every tick),
  +0x20 / +0x24 the message window / its text control, +0x28 the party window.
- **Message window** `0x4123a0`: (8, 346) 624 x 128, sys+0xb88 frames {0,0,1..8}, one text control at (64, 24)
  wrapping at 68 glyph bytes x 3 lines, with the message key-token table (#148).
- **"Party Member Status"** `0x4129b0`: (352, 8) 288 wide, 28 (n + 1) + 104 high for the n slots `0x412db0`
  accepts; a 9 x 6 grid at (0, 40), 8 rows a page (name 88, LV, HP, "/ max", MP, "/ max" at x 0 / 96 / 128 / 160 /
  192 / 224) and a 1 x 3 money grid below.  `0x412df0` lists the slots with +0x9c4 == 1 except 100000104: LV =
  +0xae8 + +0xaf0, HP +0xa64 "/ " +0xa68 + +0xa94 + +0xaac, MP +0xa6c "/ " +0xa70 + +0xa98 + +0xab0; money room
  +0x4014 as "%dGP" (/ 100, truncated) when room +0x4064 == 10, else "%dCP"; "(Max %d)" from room +0x4020.
- **Item fit** `0x417480` (by the item's kind +0x7c): 100000101 1 / 2 / 4 / 9, 100000102 1 / 3 / 5 / 9,
  100000103 1 / 3 / 6 / 9, 100000104 only 8; the member must be in the party with +0x9c4 1 or 2.
- **Framed window** `0x40f1c0`: a title costs one more control (cap + 1) and swaps the top frames 0..2 → 9..11;
  `plain` drops frame 0's corner (16 → 0).  Titles are 1 x 1 grids at (32, 7), white on 0x455f7b.

### #150 — the UI runtime: list cursor, key repeat, typewriter, message box, the menu frame loop (port 2026-10-16)
- **Control keys** (`0x43ca40` / `0x43c920`, dispatched by `0x43ce50` only while the window has +0x54 == 1000):
  0 / 1 up / down, 2 / 3 page back / on (same column; clamped to the last row), 4 / 6 held down / up — the first
  repeat 300 ms after the press, then every 100 ms, by GetTickCount deadlines in the grid info +0x1c / +0x20
  (5 / 7 clear them) — 8 skip, 9 confirm (control +0x1c = 3), 10 cancel (4).  Up / down by the grid info's
  mode (+0): 0 wraps inside the shown page, 2 inside the cursor's page (a page turn returns 2), 3 scrolls the
  page top with the cursor, else wraps the whole list.  The paged mode's cursor page is found by stepping
  from 0 by the page size.
- **Typewriter** (`0x43c650`, text mode +0xc == 1): the next glyph after T+6 frames reach the last glyph's
  delay by break class (#148): 1 → T+0x20, 2 / 5 → T+0x24, 3 → T+0x28, 4 → none and no blip, else T+0x10
  (`0x40e2f0` sets them to 2 / 3 / 5 x the base).  All shown: T+0x18 hold frames, then 7 (T+0x14: auto-close)
  or 8 (done).  The advance key reveals the rest (6) or ends (8).  Mode 0 shows everything at once.
- **Message window** (`0x43b980`): a confirm (36) / cancel (39) press under 100 ms old advances the LAST
  control, the held button axis[6] (+0x12c) skips; on 5 / 6 a blip plays on the pooled voice sys+0x384
  (volume config+0x210, the caller's frequency); 7 counts the caller's auto-advance down (unless a job of
  sys+0xaa8 is in state 2), then confirms; 8 = done.
- **List input** (`0x43bca0`): left / right turn pages (or move, horizontal lists), up / down move with the
  held axes repeating; cues: 9 move, 5 confirm (only with `cue`), 6 a disabled row (row +8 == 0, the confirm
  is dropped), 7 cancel.
- **Menu frame loop** (`0x55f190`): the room loop's 16 ms pacer (`0x55f550`); per update: the timed sounds,
  the input re-poll, every room's input (ring 19 → room loop +0x34), then the hotkeys — 34 → 6, 17 → 20 (opt),
  16 → 8 (cue 7), left / right → 16 / 17 (opt), up / down → 18 / 19 (opt) — the list (1 / 2 → 13, 3 → 12,
  4 → 11 with cue 7), any confirm / cancel → 0 (opt, cue 5), the message window (done → 12), every other
  window's tick, the world tick (opt: every character's command cleared first) and the screen effects; render
  (with the pacer's address) + Flip on the render state.

### #151 — the shop: Buy / Sell, the stock list, "On who?" + the equip preview (port 2026-10-16)
- **Driver** `0x415060` (thiscall on the event runner, from the chapter scripts; args: the stock's item ids,
  0-terminated, then two flags that skip the choice: Buy / Sell).  The choice is the runner's choice record
  list (IDA's cls_401D40 names these 4 bytes low, see #144): u16 +0x584 count, +0x588 the pick (preset 1),
  +0x58c / +0x590 0, +0x594 / +0x598 / +0x59c = 160 / 240 / 240, entries of 0x58 B from +0x5a0 {text, +0x50 0,
  +0x54 the value: "Buy" 1, "Sell" 2}; +0x20 = 5; the scene wait `0x439680` runs it (6 = the scene ended →
  6; afterwards +0x2e4 = 1; pick 0 → 11).  Then: the input re-poll, every room's held input dropped, both
  room-loop views' +0 cleared (`0x41a140`), every live character's command cleared, the menu context on the
  room loop's window manager.  Buy (1) = the stock list `0x415460`, Sell (2) = `0x4192f0` (context +0x30 = the
  runner's +0x18).  Result: the screen's, else 12 when anything was bought (context +0x14), else 0.
- **Stock list** `0x415460`: "Buy this item" (8, 24) 440 x 320; a 1000-row x 5 grid at (40, 48), 8 rows a
  page, page arrows; per item: the sys+0xb74 icons (frame 0, then the item's +0x54), name (+4), price
  (+0x60, `0x415930`: GP when room +0x4064 == 10); "You have N" (`0x415a10`).  The cursor item's description
  (+0xac) goes to the message window on every move.  Confirm: gear (+0x78 != 0) → "On who?"
  `0x415f60(item, 0, priced = 1)`; the rest → the buy confirm `0x415ae0` (decompile read, unported: a held-count limit by the u16 +0x66
  kind — 4 / 6 / 10 —, "not enough money", "Would you like to buy the %s?", the carry check `0x415e20`, gold −
  price).  After a
  0 / 12 result the "You have" column is recounted with `0x415990`.
- **"On who?"** `0x415f60` (NOT a sell list): the preview window (168, 64) 464 x 272 with four grids (the slot
  row 2 x 7, two 10 x 5 stat grids, the sprite row 1 x 4); the member list (8, 64) 160 wide, 28 (n + 1) + 64
  high: a row {1, id} per member with +0x9c4 == 1 (`0x4167a0`, 100000104 included) + {2, 0} "Don't
  Equip"; "Which character will equip this?".  A move refreshes the preview (`0x4169e0`); confirm on a member:
  `0x418ec0` (gear locked: 7 = back to the list), then the class fit `0x416420` (no → buzz 6); "Don't Equip"
  or a fit → cue 5, then priced → the buy confirm `0x415ae0` and the bought record is equipped on the member
  (`0x416570`), unpriced → record k equipped directly.  Both windows' +0x50 cleared, the preview sprite set
  released (`0x415350`).
- **Equip preview** `0x4169e0`: "Equip - <name>" (or "Equip - Don't Equip"); the worn item of the same equip
  slot (+0x78; "--------" if none) ">>" the new one, + its price on row 1, red 0xff when above the gold;
  "Cannot Equip" (red) when `0x417480` refuses; else the stats from `0x4066d0(with the item)`: Attack /
  Defense / Spirit / Resist (icons 36..39) and Max HP / Max MP (33 / 34): base + equip now ">>" base + with,
  coloured only when they differ — 0xff when not higher, 0xff0000 when higher (`0x418c90`); none for
  100000104.  The sprite pair: the member's current bank/frame/clip (`0x4175a0`: char +0x48 / +0x4a / clip
  +0x15914; the 50010 alternate +0x5c with `alt`), then the same recoloured: a free runtime bank 884..908
  cloned from it (`0x4179b0`), its palette with every equipped item's swap table (+0x2b4) applied, then the
  previewed item's, frames rebuilt (`0x417c40`); the bank is kept in context +0x18 (the previous one's
  frames freed first).

### #152 — the cutscene message box: balloon placement over the speaker, the tail, the portrait fade (port 2026-10-16)
- **Records**: the room loop's two 0x3c-B box slots, +0x54 (current) and +0x90 (previous, fading out); a new
  box moves the current one to +0x90 (its window's +0x50 cleared first).  B: +0 the window, +4 the kind, +8 /
  +0xc the two tail pieces (1 x 1 grids), +0x10 / +0x14 the speaker's portrait now / before, +0x18 the name
  icon, +0x1c the name, +0x20 the text control, +0x24 the speaker, +0x28 / u16 +0x2c the portrait bank /
  frame, u16 +0x2e the fade state (1 in, 2 / 3 out), +0x30 the clock 0..1000, +0x34 its step, +0x38 the
  bottom-strip flag.
- **Placement** `0x49c640`: with a speaker, the box is centred on the speaker's body (`0x490b90`, the
  projector without shake), x clamped to 32..608 − w; y = body +0x14 / 100 + entity +0x1c − box h + screen y
  − 48 (above the head); if that is under 24 px (64 with the "high" flag: a portrait) it goes below: body h /
  100 + entity +0x20 + screen y.  The tail sits under the speaker's centre, clamped 32 px inside the box; its
  pieces are sys+0xba8 frames — above: 9 (on +8, at box h − 32) + 10 (on +0xc, at box h); below: 11 (+8 at 0)
  + 12 (+0xc at −32); the single-piece mode uses +0xc only: 13 above / 14 below.  No speaker: centred, y 80.
- **Portrait cross-fade** `0x49c910` (only while the box window is live with +0x54 == 1000): in (1) — the
  clock's first half ramps the new portrait (+0x10) in over the sys+0x27a8 20-step alpha table (step 20t /
  500), the second half the old one (+0x14) out (20 (1000 − t) / 500); at 1000 the new one opaque, the old
  cleared, state 0.  Out (2 / 3): the portrait by 20t / 1000 while the clock runs down; at 0 cleared, state 0.
- **Styles**: the balloon `0x43e0e0` = sys+0xba8 frames {0,0,1..8}; the plain box `0x43e080` = sys+0xb88
  {64,0,1..8}.
- **Projector** `0x490b90` (view = world+0x104c): screen x = dx + x / 100 − (cur_x [+ shake x]) / 100, screen y
  = dy + y / 100 − (cur_y [+ shake y] + 100 · view +0x74) / 100; visible when the w x h box overlaps the
  viewport (+0x64 / +0x68).

### #153 — the cutscene cast step: scripted walk / face / wait / stance / pose + the path search (port 2026-10-16)
- **Per frame** (`0x43e5b0`, per cast character): the vertical mover runs first (`0x54e5c0`, delta 1; "loose" =
  it returned 0), the key command is cleared, the time limit +0x15b88 counts +0x15b8c up ("late" at the
  limit).  An AI state 1 / 7 hands the frame to the path follower `0x441f50` / the walk-off `0x441de0`.
  "Ground" = move mode 0 (1..3: not; other modes leave it unset in retail — none exist).
- **Commands** (+0x15b64): 2 face +0x15b74 (99 any): the walk key toward it until the facing matches; 3 wait
  for the action: an action with under 200 left (act_len / 100 <= 1) is cut (pose 0, act_len 210, the rest
  zeroed), then done once grounded-and-loose (not ground mode: at once); 4 stance / 5 pose: once (pose 0 and
  (loose or not +0x15b9c)) or late or a non-ground mode, the skill key (+0x15b98, kind 900 / 210 with key 14
  for the pose, record +0x15ba0, argument +0x15ba4); the pose then counts +0x15b6a past +0x15b94 completed
  plays (+0x66 >= 1000) and ends when the body is idle; 1 walk to (+0x15b6c, +0x15b70).
- **Walk**: late → (once) every AI field cleared and the body teleported to the target (or +0x15b80 / +0x15b84
  when +0x15b7c), at rest with its region-C flags re-read and the action reset; late again → face, done.  Non
  ground modes walk straight (`0x442640`).  Step 0 / 2 wait for "loose", 1 / 3 plan: the path (world+0x1050,
  `0x43ef20`; check region C when the char's +0x15a90, its +0xc7ec is 0 and its party +0x45e is 0) into char
  +0x142a0 / u16 +0x1429c; no path: a rider of a platform kind 3 (or 0 / 1 not its own +0x14238) walks off it
  first (AI state 7, walk x = the target, step 2); else teleport to +0x15b80 / +0x15b84 (late phase 1).  Then
  each walk step: within 1600 of the step's x (`0x441f00`: half the width + 1600 for bodies over 4000 wide) →
  next step, else the NPC navigator (`0x43f880`, arrive 1600, the no-run flag); a link step → `0x442710`; the
  last: navigate to the target x (arrive 800), then the facing (`0x442600`), done once under 10000 speed.
- **Path search** (`0x43ef20` + the DFS `0x43f370`, cells of 3200, grid region D 0 open / 1 wall / 2 / 3
  slopes / ladders, region E link cells 48 B {u16 count, +4 kind, (col, row) pairs}): start at the feet cell
  (stepped off a slope top; one body-width right when only there the cell above is open), the goal cell; DFS
  with a cost bound (64; each found path tightens it to its cost − 1 — the result is a cheapest one), cells
  re-entered only at a lower cost, a cell needs ground (the cell below solid, not slope 1 here or above —
  else only its links), horizontal steps toward the goal first (a slope cell moves the row), link jumps cost
  4; the closest cell reached is searched instead when the goal is unreachable.  Output: the steps with
  consecutive same-direction walks merged.

### #154 — the scene command runner: a cutscene beat's frame loop (port 2026-10-16)
- **Per beat** (`0x439690`, `this` = the room loop, the event runner R; script_wait `0x439680`): nothing when R+0x20
  (the wait mode) is 0.  Set-up: the letterbox R+0x6c (1 / 2 / 3: room loop +0x40 = 1, +0x50 = 0 / −64 / +64;
  4: off; unless R+0x70 the bars jump: +0x44 / +0x48 = 64 / +0x4c = +0x50, or 0); R+0x2e4 retires the box
  (and unloads group 5); every timed sound still starting or playing fades out (state 3, 400 a tick).
- **A new message** (R+0x78): kind R+0x7c, voice R+0x2e8 (a voice or kind 2 mutes the typing blip; else the blip
  frequency R+0x80); the box is rebuilt when its kind, its speaker R+0x2e0 or the portrait's presence changes.
  Kinds 0 / 1 / 2 / 4 — the balloon: a 368 x 112 window (408 with a portrait R+0x84; the bottom strip R+0x2f0:
  640 at y 368, the plain box style), the tail pieces, the portrait pair at (−24, −72), the name R+0x28a at w −
  128 (w − 192 past 12 chars) with the name tag icon sys+0xbb0 frame 1 / 0, white on 0x455f7b (the strip:
  0xf08080), the text control (28, 20) 44 x 3 glyphs (portrait: 136, 36 wide; strip: (176, 48) 60 x 2), the key
  tokens (`0x410610`), the "more" cursor (`0x410560`, −8 / 12); other kinds — narration: (128, 32) 384 x 128
  (strip: (0, 392) 640 x 88) with the text at (36, 32) 44 x 3 ((100, 24) 62 x 2).  Text: key tokens expanded,
  laid out at the control's width; the typewriter at the config's speed +0x248 (x 2 / 3 / 5 for the break
  classes; voiced: 6 / 18 / 24 / 36), auto-close when R+0x2dc is 0.
- **The portrait** (box kinds 0..2): a new bank / frame R+0x84 / R+0x88 goes on +0x64 (alpha step 0), the
  previous on +0x68, fade in (state 1, step 50); none: fade out (state 2, step 100).  The previous box's
  portrait fades out (3, 100).
- **Effects**: R+0x24 starts the screen effect (world+0x1040: +0xc = R+0x28, +0x1c = R+0x2c, +0x10 = 3 · rand /
  32768, its cell grid reset); R+0x30 the fades (`0x43c9b0` with R+0x38, then R+0x34 / R+0x3c); R+0x40 snaps the
  camera to (R+0x44, R+0x48) clamped to the map, R+0x4c pans to (R+0x50, R+0x54) at speed R+0x58; the sound
  listener is fixed at (R+0x64, R+0x68).  Choices R+0x584 (records from R+0x5a0, 0x58 B {text, +0x50 a, +0x54
  b}): a window (R+0x598, R+0x59c) R+0x594 wide, 28 n + 64 high, the cursor on the row with b == R+0x588.  The
  room views' +0 = R+0x74; room loop +0x3c = R+0xb20.  Auto-advance: with a waiting event world+0x27ac 40
  (voiced) / 50 frames; else, voiced with the config's +0x1e4 == 1, 40 (60 for voice 0x7fff).
- **Each 16 ms update** (the menu pacer's machine): the timed sounds, input (ring 19 → room loop +0x34), the BGM
  ducked (−300 over 50) while a voice job plays unless R+0x2ec, else restored; the skip — key 34 (any key while
  world+0x27ac waits, which also gets +0x78 = 1) pressed in the last 100 ms → 6; the cast steps (`0x43e5b0`; a
  done temporary character, record +0x10, is released); the sound R+0x580 (pool sys+0x3c0 / +0x3bc by the
  grid's +0x20, volume config+0x168 + 2000, frequency −2000); the picture R+0xb28; the choices (confirm: R+0x588 =
  the row's b, cancel: R+0x58c; wait mode 5 ends); the old box's fade; the box: its voice line once shown
  (`0x43c1b0`, volume config+0x1bc), placement (kinds 0 / 1 / 4 / 2), fade, update (wait mode 1 ends when it
  closes); the countdown R+0x57c; the listener / camera following R+0x60 / R+0x5c (camera: x + 0x78 + R+0x50 −
  30000, y + R+0x54 − 27200); the world tick unless R+0x1c; the camera easer; the screen effects (their +0x18
  ends R+0x24).  Wait modes: 2 the effect, 3 the camera at its target, 4 every cast record with +4 == 1 done, 6
  the countdown, 7 the letterbox fully in / out, 9 the room loop's +0x11c+0x20.  Render + Flip per the pacer:
  with R+0xb24 a black fill on even world ticks, and the demo captions (0x8552ac / 0x855294) while a waiting
  event's +0x64.  On exit: the BGM restored, the choice window closed (R+0x584 = 0), input re-polled.

### #155 — windows animate open / closed; the screen dissolve; overlays; the notice popup (port 2026-10-16)
- **Window animation** (`0x49a060`, per frame for every window of the room loop's manager): +0x1c the mode, +0x50
  open / closed, +0x54 the open level 0..1000 (the controls take keys only at 1000, #150).  Mode 0: at once; 1:
  fade (in +50, out −40 a frame); 2: slide — in from (+0x20, +0x24)'s side to (+0x38, +0x3c), out to (+0x28,
  +0x2c) (`0x49a340`), moving 32 x speed / 1000 px a frame with the speeds +0x40 / +0x44 growing 50 a frame inside
  [+0x30, +0x34].  Closed: the window is rotated to the end of its manager's list (`0x49a2f0`), the count drops,
  the topmost flags are redone, +4 = 0 and every control is freed with its geometry (`0x49a470`).  Opening with
  `0x49c620(mode, a3)`: +0x50 = 1, +0x54 = 0, +0x58 = a3.
- **Screen dissolve** (world+0x1040, the cells 12 B {state, clock, col, row}): the patterns mark the next rows'
  cells fading, each row i of the batch staggered (rows − i − 1) x (step / rows) on its clock — centre-out
  (`0x49a890`: rows mid ± r), edges-in (`0x49a740`: r and H − r), sweep down / up (`0x49aa00` / `0x49aae0`: r /
  H − r − 1); the reached count +0x14 grows to H / 2 (H for the sweeps).
- **Overlays** (room loop +0x118 / +0x11c / +0x120: kind, u16 phase, u16 hold, alpha, u16 +0x10 hold length, +0x20
  live): `0x49abd0(in, out, hold)` and `0x49ac80` — in phases 0 and 1 the hold clock runs every frame (also while
  fading in), the fade-in to 1000 restarts it; kind 1 frees the sys+0xbb4 frames as it starts and ends (in 20,
  hold +0x10, out 20), kinds 2 / 3 / 4: 40 / 200 / 40, 20 / 300 / 20, 20 / 600 / 20, the sys+0xbb8 frames freed
  at the end.
- **Notice popup** (`0x49c2f0`, room loop +0xec): the world keeps 8 log lines (516 B from world+4: +0 pending, +4
  the text; world+0x1024 the round-robin index); with none shown, the next pending one opens a (160, 384) 320 x 80
  window (sys+0xbac frames, the +0x20 extra sys+0x27d0 when the config's +0x94, else none) that slides in from x
  640 and out to −480, its text at (40, 24) 40 x 2 white / 0x808080 / 0xc0c0c0, held 120 frames — 50 when
  another line waits — then closed (no free window: the line stays pending).

### #156 — the screen step and the HUD's animation (port 2026-10-16)
- **Screen step** (`0x499ab0`, once per update from the room loop, the menu loop and the scene runner): the
  letterbox — room loop +0x40 on: the bars +0x44 / +0x48 move 2 px a frame to 64 and the offset +0x4c to +0x50; off:
  all to 0 — and the view's +0x74 (the projector's y shift) = +0x4c; every window's open / close animation
  (#155; a window closing mid-loop shifts the list, so the next one waits a frame); the fader (world+0x1040: +0x20
  state 1 → level 0, 2 / 3 → ±20 x +0x24 / 1000 a frame to 1000 / 0, then idle); the dissolve while not done
  (+0x18): kind +0xc 0 / 3 → done at once, 1 / 2 → 2 / 4 rows a frame by the pattern +0x10 (0 centre-out, 1
  edges-in, 2 a sweep — up for kind 1, down for kind 2, twice the rows), every fading cell's clock + 100 x
  +0x1c / 1000 (state 2 at 1000), done when no cell is still 0 or 1; both views' HUD (`0x49af40`); the overlays
  +0x11c / +0x120 (inline; their kind-1 frees through `0x4118b0`) and +0x124 (`0x49ac80`); the notice popup.
- **HUD animation** (`0x49af40`, per view record +0x128 / +0x514, only while +8): the leader panel (+0x20) and
  the previous one's (+0x1b0, fading out −20 a frame, then reset): HP / MP per mille eased by a tenth of the gap
  (at least 5), the quick slot / class change clock (200), the mood — 3 when HP is under 30 % or a status whose
  table row (0x628760, 140 B) has +4 == 0 is on, else 2 during a scene, 1 — cross-faded −40, the 18 status
  icons (table row +0 u16: shown; value / max from the party block +0x448 / +0x46c; a gone status fades −20
  and is removed, the rest shifting down with a +1000 pulse; new ones fade in +50).  The gold shown rolls
  toward the room's +0x4014 by 1 / 10 / 100 / 1000 (gap ≤ 200 / ≤ 2000 / ≤ 20000 / more).  Hidden (+0): the HUD
  alpha, the +0x4070 fade, the panel, the foe gauge and the combo fade out.  A new leader (room +0x200c's
  character) copies the panel to the previous slot (alpha 1000) and flashes 100 frames when its +0x200 is 0.  The
  foe gauge (+0x398): kept while alive, standing, on screen within 32000 / 24000 (64000 / 32000 for foe kinds
  10 / 40 / 43) of the view centre, its HP eased; else dropped and drained.  The hit combo shows when the room's
  +0x40e0 ≥ 5 hits with +0x40e8 > 0.  The party bars (+0x340 + 8 k) ease for every active member except
  100000104.  A bounce (+0x380 / +0x384: 100 at the floor, −5 a frame) and a 3-step clock (+0x3cc).

### #157 — the storage box, the item list, the finds (port 2026-10-15)
- **The storage box IS the inventory.** `0x411610` (a talk record's step on the event runner: "Item Storage" →
  Deposit Items 21 / Withdraw Items 22 / Close Box 25, under "You can store up to 128 items in your storage
  box.") never moves records: a record's u8 +0xa (room +0x201a + 16 k) marks it stored.  Deposit `0x413130` sets
  it AND clears the wearer +4 (deposited gear comes off), then the party stats refresh (`0x413810`); refused at
  128 stored (`0x4139d0`) — "You cannot store anything else.".  Withdraw `0x414cb0` clears it; refused for a
  normal item (kind 1) when 48 unstored normal items are carried (`0x407900(1, 1)`) — "You cannot carry any more
  items."  Key items (+0x2ac >= 900: kind 2, `0x407880`) never count toward the 48.  An empty side shows "You
  have nothing to store." / "You don't have anything stored." in a centred 40 x 3 box (`0x413b70`).
- **The item list** `0x414490` (storage, the shop's sell list `0x4192f0`, the item menu `0x593f60`): mode = menu
  context +0x2c (0 the unstored, 2 the stored, 1 sell); kind 0 hides key items, else only that kind; an item
  bound to a member (+0x2b8) hides while that member is out of the party.  Order: as stored, or with the sort
  on (context +0x10, toggled by @@Z = menu result 20, sound 9) worn items first by the wearer's party order
  (slot +0xa0c), then category +0x78 (none = 0xffff, last), then id.  Columns: frame icon, item icon (+0x54),
  name, "E:" + the wearer's name (slot +0xa10), and "x N" (the count) or, selling, the price = price +0x60 x
  pct / 1000 (pct context +0x30, default 500) x count / unit +0x64 (unit 0: just the first part), at least 1,
  in GP rounded up when the room's money kind +0x4064 is 10; +0x2ac >= 500 "Cannot sell" (row dead).  The
  cursor lands on the first unworn row (retail reads slot +0xa0c through NULL for a worn item whose wearer is
  not a shown member — never the case).
- **Finds** `0x4081d0` (the chest 70220, furniture `0x407970`, story scripts): what 1 / 2 / 3 = n copper /
  silver / gold coins (n, 10 n, 100 n CP); else an item id.  The container sparkles first (`0x557060`, a 20-tick
  wait).  "The %s had %d %s inside." / "You found %d %s." / "You found %s inside the %s." / "You found %s.",
  then the money / item goes in and **"You found %s." shows AGAIN** (asm 0x4086fb: the add's own message).  Money
  over the cap +0x4020 is refused in the EVENT SPEAKER's box (+0x7c kind, +0x2e0 actor, +0x28a name, voice 32);
  an item is refused at 512 records or 48 unstored normal items ("However, your inventory is full. You put the %s
  back.") — then *back = 1 and the furniture shuts again (its first idle record: clip + sound).  An unknown id:
  "The %s is empty." (nothing without a container name).
- `0x412590` (the menu message text) = `0x40e360`'s steps with the key tokens through `0x412800` (one table entry
  per call; `0x40e360` inlines the same loop) — the same result.

### #158 — the story scripts' cast / gift / switch commands (port 2026-10-15)
- **Cast walk** (cast command 1 on the actor's char: +0x15b6c x, +0x15b70 y, +0x15b74 / +0x15b78 / +0x15b88 the
  caller's, +0x15b7c..+0x15b84 0; the cast record via the runner's 32-slot table, +0x20 = 4): `0x402330` to a
  map actor of code X (the first live one with +0x278 set and +0x274 == X; any when 0) + (dx, dy) — its x and
  its part-0 bottom (`0x4022a0`), the cast record's +0x10 = the last arg; `0x4d64b0` the same by map record;
  `0x402730` relative to the walker itself (x + dx, its feet +0x1f4 + y + h − 1 + dy).
- **The party gather** `0x405e80` (after a talk turn, the save statue): every active member walks to the
  leader's floor (what the leader stands on, body +0x284, else the grid row below × 3200 + 3199) facing `dir`
  (also char +0xc77c), x = the leader's (or the given x) + its follow offset (+0x14254 when +0x1424c, negated
  unless facing 3) or 4000 apart when spread (+ facing 3, − otherwise); speed 150; the leader leads, the others
  by the flag.  Returns 0 (the spent counter).  `0x4061d0` = cast command 0.
- **Yes / No** `0x41a2a0`: two choice records ("Yes", "No"; +0x588 the pick, box 160 × 240) → 14 yes / 15 no.
- **Gifts** `0x407500` ("You obtained %d %s." / "You obtained %s."): coins over the cap are dropped SILENTLY
  (no message, *got = 0) — unlike a find (#157), which says so in the speaker's box; a full inventory says
  "However, your inventory is full, and you could not bring it with you."; any spoken gift sets the scene mark
  +0x2e4.  **Device spawn** `0x431d10`: the first free actor slot (+0x1d0 == 0) gets `0x431e30` at (dx, dy), or
  relative to map actor N (its x, its bottom), anchor 3, facing 99, the room's map id.  **Switch**
  `0x40a810`(code, on): on = the switch step's per-code effect (#152's `0x59b170` path: sounds 241 / 242 with
  rand pitch, dust, shots, glow, warp) + the state-1 record; off = `0x40afe0`(0, quiet).  **Unload**
  `0x41e360` = `0x4467d0` with the voice lines stopped through `0x41e440`.

### #159 — the attack pipeline: power rolls, hit boxes, target search (port 2026-10-15)
- **Power roll** (`0x4481f0`, `0x447f30` the same from a skill record): base v = w × (power + stats / 2) / 1000
  (32-bit products, truncating divides), spread s = min(100, min(v × 50 / 100, max(2, v × 20 / 100))), result =
  v − s + r × s / 1000 with r = rand × 1000 / 32768 — so a hit lands in [v − s, v).  Stats: physical = party
  +0x64 + +0x74 + +0x8c + char +0xc7d8 (element 6: +0x64 + +0x8c only); magic (skill +0x2dc) = +0x6c + +0x7c +
  +0x94 + char +0xc7e4 (`0x4483a0`; the attack itself rolls it through the jitter `0x426e00`).  Weight w = atk ×
  skill +0x2c4 / 1000, power = skill +0x2c8.  ONE rand per attack (`0x447900`), drawn first.
- **Hit boxes** (`0x5b15e0`): a body holds 8 (u16 +0x80, 64 B each at +0x84); x mirrors by facing (left: x − dx;
  right: x + w − box w + dx); the knock-back rule `mode` 0..12 (facing / its back / 1 / 3 / none, kind 0 / 2;
  7 = by the body angle +0x34 in 45° sectors; 8..10 = away from the box centre).  A plain physical skill (no
  element, not magic, +0x2e8 0) takes the weapon's element fields from the party block +0x124..+0x134.  With
  char +0xc7f4 the attack spawns two more boxes at ±+0xc7f8 (same roll).
- **Target search** (`0x5b1c50`): the 32 chars alive, body kind 1, party +0x44a 0, not already struck this tick
  (+0x26e), body +0x7d 0, not the attacker; faction relation (`0x4416c0`, with the attacker's +0x1f0 folding
  2 → 1) must equal the requested one; skipped when hit by the same attack id (+0x3c) with its record time
  (+0x15af0) > part + 30.  Overlap by the frame boxes (`0x4411e0`) or the plain rect (`0x4804b0`); the nearest
  by |dx| + |dy| of centres.  Nothing struck → a switch may be (`0x5b1aa0`, the party side only, not in a
  two-room world).

### #160 — the skills' helpers: slash stages, orbits, afterimages, poses, the crate push (port 2026-10-16)
- **The slash** (`0x461240`, on body +0x58): 0 → the wind-up clip (clips + 0), 1 → a second wind-up (clips + 404)
  when its record has u16 +0x1d6, 2 → the first lunge clip (+ 808) moving d1 forward (also off +0x78; unless
  `keep`, char +0x14834 −= d1), 3 → the second (+ 1212, d2; also forced by (a7, a8) = (1, 1)), 4 → the action
  ends (pose 0, priority 210).  Each stage waits for the clip's end flag (+0x74).
- **Orbits** (`0x466700` / `0x460ed0`): {x, y, r, angle in milli-degrees, angular speed, a u16 clock, start delay,
  limit}; each step adds the speed to the angle (mod 360000, floored), the acceleration to the speed, and moves
  the point by the x87 polar step (`0x55cdb0`: r sin a / −r cos a, ±0.5, __ftol) — then drops a particle (+ the
  twin copies at ±char +0xc7f8 when +0xc7f4).  `0x460de0` = (a + d) mod 360 n floored (an exact negative multiple
  gives 360 n, not 0).
- **The afterimage** (`0x44ce20`): particle 100082 per sprite descriptor of the body (`0x44d160`; multi-part codes
  100179 / 100180 through `0x44d020`) at x + 100 (desc + body +0x40); a drawn bow (codes 100165..100168, 51027,
  51252 / 51253, pose 3, stage 2) adds the string as a second descriptor.
- **Pose set** (`0x467500`): a new action replaces the running one unless that one's priority / 100 is higher
  (or none runs); it restarts the action fields and takes the next world action serial.
- **The push** (`0x466e80`, every tick while walking into something — ~1M calls per errands run): commands 1 / 5
  (facing 3) or 2 / 6 (facing 1) probe 400 ahead (x rounded to 100) for the LAST pushable (collide mode 3 / kind 3)
  in the collide list across the pusher's height; the crate falls 1, slides by its speed +0x1c4 inside
  [+0x1c8, +0x1cc], carries its riders, and the pusher moves by the crate's dx.  The movers' "pass" argument is
  the body byte +0x20 loaded into cx over the crate's speed (the speed's high word rides along).

### #161 — the save writer stores uninitialized stack bytes (RE 2026-10-16)
- `0x41a890` (every room start: the retry snapshot into memory bank 0 / 1 `0x8a93f0[]`; `savedataNN.dat` /
  `.bak` files; the `.sdt` bank 2 flushed for 10040) writes a 4-byte size (604) then a 604-byte header taken
  straight from its stack frame: {+0 164 (the scene object), 16, 284, 12, 8, 12, 2, 8, then a 512-byte block the
  function never fills, 12, 16, the save time (`time()` or the caller's), 10001, the kind, the version string
  sys+0x324 (32 B), 8 padding bytes}.  So every snapshot carries 520 bytes of whatever the stack held — the same
  class as #123.  A port verified by REPLACE needs an rhost uninit-fix there first (zero the block at the retail
  site, write zeros in the port) and a corpus re-bless.  The rest: the scene object (164 B), its 16-B records,
  per member 284 B + the 12-B / 16-B lists, the two record tables (+0x37d0 / +0x3800 counts), the u16-counted 8-B
  list at +0xc28c.  Disk / bank failures: the inline fatal logger ("…" + the file name) and exit(0).

### #162 — the speed boost adds 24000 to the walk max, not 6000 (RE 2026-10-16)
- `0x467bb0` (the movement step): char +0x14810 != 0 → vmax `add [esp+arg_4], 5DC0h` = +24000; +0x14814 → accel
  +2000, brake −800.  IDA types the vmax local `_DWORD *`, so its decompile reads `v86 += 6000` (pointer
  arithmetic, ×4).  Seen with Sana (50011) in rh-combat f26792: retail 548 / tick vs a +6000 cap's 540.

### #163 — a hit breaks enemy shots; the foe gauge (port 2026-10-16)
- **Shots broken** (`0x5b3890`, from a hit box spawn with its flag a19 = 1): every band-64 entity (shots) alive with
  +0x230, hostile (factions both set, either 3 or different; else only with the attacker's +0x1f0), whose box
  overlaps the hit rect {x, y, w, h} (part 0's top / bottom): a clink from pool sys+0x568 (gain = the effects
  volume, frequency 500 − rand × 1000 / 0x8000), 8 sparks 100074 (each: kind rand × 4, dy then dx drawn,
  ±400) when on screen (margin 16000), then the shot ends (`0x478a50`: its looping sounds let go when +0x254,
  released).
- **The foe gauge** (`0x5b5600`, the attacker's party slot +0xc794 → its room's two view records, room loop +0x128 +
  0x3ec i): kind 10 (struck by the leader), 40 (by another member) or, from the apply pass's ally proximity, 30
  (met by the leader; others skip); taken when the foe is near the view centre (64000 × 32000 for kinds 10 / 40 /
  43 with no gauge shown, else 32000 × 24000) and the shown foe has a higher kind or is no longer near (`0x5b58c0`,
  kind 42).  Sets +0x394 kind, +0x398 foe, +0x390 HP per mille, +0x39c the name; a new foe resets +0x3c4 to 100.

### #164 — taking a hit (`0x4895c0`, port 2026-10-16)
- Runs from the apply pass when +0x15ab0 = 1 (the hit box spawn's pending hit); skipped in a scene (+0x1034, kind
  2) or while +0x268 / +0x15908.  Its own locals: `Format` / `Buffer` are stack buffers.
- **Hit sound** by kind +0x15ad0 (1..17: pool sys+0x364 + 4 × {118..130}, gain / frequency rolled per kind; kinds
  7..9 / 12..14 / 17 also give the element 3 / 1 / 6 / 4); 13 / 14 are FIXED damage (+0x15ad8 as is).
- **Hit point** held inside the struck part's box (the body's frame record 20 B × part, mirrored by facing); the
  part's rect gives the damage multiplier (+16 per mille) and a flinch flag (+20: 1 never armoured, 2 always).
- **Status roll** (+0x15ac4: 1→5, 3→6, 4→8, 5→2, 6→3, 7→7, 8→9, 17→4): power +0x15ac8 × the resist chain
  (char +0xc7a8 × party +0xa4 × char +0x15a2c per mille, by the status row 0x628708 + 140 k +0x74; 0 = immune:
  no roll drawn) less the defence sum; succeeds when rand × 10000 / 0x8000 % 1000 is below it.
- **Damage**: +0x15ad8 less stat_jitter(defence / 4, 1000, r) (at least 1; × 1.5 with party +0x452), the attacker's
  hit combo, the part multiplier, the element resist, a block (body state 5 with +0x15a10: −+0x15a14 per mille),
  the guard meter (party +0x464 set: half absorbed), the slot scale (+0xa08 per mille); the room's record damage.
- **Damage number**: particle 100042 with glyphs (' ' 255, '!'..'z' 0..89, 40 chars max) of "%d" — "%d Max" (+ a
  sound, pool sys+0x394) on a new room record above 6; colour 3 / 5 (4 / 6 magic) for foes / the party.
- **Stagger**: +0xc784 += 1500 a hit (damage > 1, not fixed, not party +0x466); at +0x15a0c (× 1.4 on level 10, ×
  1.2 on 20, the party only) the break pose +0x15a08 (priority 800), the facing turned, every hit-worn status
  ended.  Else the **flinch** +0x159ec unless armoured (+0x159fc over the damage, or the +0x15a00 meter fed 200 /
  600 a hit at +0x272; priority-220 actions resist physical hits, 230 all): the AI paused (+0xc876 per mille roll,
  +0x14234 = a random hold), knock-back by +0x159f8 (40000 / 24000 / 32000) and the rule +0x15ab8 (0 up-back, 2
  up / down, 99 by the hit height vs +0x15a04), the flinch pose (+0x15a02 the alternative), +0x158c4 / +0x158c2.
  Hit-worn statuses (row +0x70) lose that much time; ending lines go to the message log.
- **Inflicted status**: length = row u16 +0x64 (+ dword +0x68 unless +0x15a94) + rand × u16 +0x66 / 0x8000 —
  rolled TWICE (a negative first roll gives 0, else a second draw is the length); status 1 ends every other.
- **Death** when the HP reach 0 (`0x5b4d00`, see #165), else a crate that struck (rider kind 1) is pushed / knocked
  back, then the guard (sparks 100076, sound pool sys+0x564, the shield entity +0x204 = 3, the guard meter
  worn by absorbed × max / +0x4c8), the block (sparks 100075, the block sound +0x15a20; 75 adds a world +0x279c
  meter that clinks at 1000) or the hit sparks 100073 (16 / 32 with the effects option) + the flash +0x26c.

### #165 — the hit combo, death, drops and EXP (port 2026-10-16)
- **Combo** (`0x5b3f00`, the attacker's room +0x40dc..+0x4100): count +1, the last four attack kinds (+0x40f0..), a
  bonus (≤ 2000 per mille) growing 30 a hit (40 within the combo clock's first 400 ticks) + 10 / 30 / 50 for 1 / 2 / 3
  kinds new among the last four; from 5 hits the sound (pool sys+0x408, frequency min(4000, 400 n − 1600)) and the
  damage + damage × bonus / 1000; the best count +0x40dc.
- **Death** (`0x5b4d00`): a vanishing foe (+0x15904) lets go of its carrier / carried, releases its parts and voice
  set; else status 1 (fallen) is rolled (row 1, two draws) and ends every other, "%s has fallen..." (the room
  logs), the knock-down pose +0x15a0a (priority 800), then (unless a two-room world) a foe's drops (`0x5b5020`:
  the item by chance per mille, gold as 100 / 10 / 1 coins 100161 / 100160 / 100159 — fewer than 3 coins break a
  bigger one) and the EXP (`0x5b5140`: × (1 − 8 % / − 5 % / + 5 % / + 10 %) by difficulty 10 / 20 / 40 / 50; every
  live member of the other side's rooms gets it less 50 % / 0 % / 25 % / 50 % at level < 0 / ≤ 2 / 3 / > 3,
  levelling up through the stat rows; the rooms' kill / EXP totals; the "Exp +%d" number is the LAST processed
  room leader's share).
- **Pickups** (`0x556990`) come from the 96-band (world +0x23e0, cursor room loop +0xd0), tossed up (vy −120000 +
  rand × 40000, vx 20000 + rand × 30000).

### #166 — Sana's skills (`0x45e830`, 50011 / 50012; port 2026-10-16)
- By the action pose: 10201 the staff swing (sub 4 = the air swing, restarted as the ground one when grounded),
  10202 the magic shot 100001 (sub 7 air / 8 ground swap on landing; sub 1 a stream), 10301 the spell bursts (the
  polar ring r = 800 × the counter, the forward burst, the rising column; particles 100057 / 100067, more with the
  effects option +0x94), 10302 the spin swing (an orbit of 100077 at char +0x14834), 10303 the back-flip (clip set
  0x639b48 / 0x63a668; vx −64000, vy −40000; afterimages every 5 ticks), 10 the rest, 13..16 plain clips, 100 /
  101 the idle sets.  Retail returns AL (unused).
- Swing sound / particle pairs draw dy BEFORE the x jitter; the back-flip's landing slows vx by +4000 twice while
  it stays ≤ 0.

### #167 — the frame cache clear zeroes its used count (port fix 2026-10-16)
- `0x562a70` (the room loop after a menu, the scene loop) frees every cached frame AND writes u16 +6 = 0 (the
  used count the render `0x48c150` raises); the first port missed it (unseen until rh-combat's menu after a battle).

### #168 — the AI's skill pick writes a never-set local through its out pointer (2026-10-16)
- `0x47ecd0` (the behaviour tick `0x47b990`'s skill pick: target, range, the AI records +0xca28) stores its local
  `[ebp-4]` into `*a9` at the end — a value set only where a record is chosen. With none
  chosen (the result NULL) it writes whatever was on the stack (a stale stack address); the caller then drops
  it (`*a9` is stored into +0x1481c only for a non-NULL record). No state effect; rhost zeroes the frame (site E).
- IDA split stack arrays into neighbour scalars in this layer: `0x4834f0` hands `&v34` to the rect writer
  `0x4812c0` (4 ints) and reads v35..v37; `0x4710c0` indexes `*(&v393 + 2 i)` (a pair table built in place).

### #169 — the asset DLLs all prefer 0x10000000 (no ASLR) (2026-10-16)
- `sotesd.dll` / `sotesw.dll` / `sotesp.dll` (and SE's extras) are loaded with plain `LoadLibraryA` (`0x5752e0`
  for the music DLL: sys +0x318 = its HMODULE, the `MUSICWMA` resources; SE .data `0x92b21c` holds sotesd's) and
  all carry ImageBase 0x10000000 without DYNAMIC_BASE: only the first lands there, the others relocate to wherever
  the process's memory leaves room. Retail keeps the HMODULEs in .data and in its resource records (+0 next to the
  resource id 0x40430..). Resource-only for retail: no GetProcAddress on them.

### #170 — particle 100137 offsets its box by -4 / -4 (port fix 2026-10-16)
- The particle setup `0x557550` inlines the entity setup per code; 100137 alone stores -4 into the box offsets
  +0x30 / +0x34 (every other code 0). Spawned by entity code 70363 (rh-errands-items f8084).

### #171 — EN-old's statue saves are `savedataNN.sdt` (kind 10040), not `.dat` (RE 2026-10-17)
- The save kinds `0x41a890` / `0x41b670` / `0x41b470` / `0x41cfd0` switch on: 10010 → `savedataNN.dat`, 1 →
  `savedataNN.bak` (the overwrite backup `0x41b470` copies the slot there first), 10020 / 10030 → memory banks 0 / 1
  (`0x8a93f0[]`: the room-start / retry snapshots, no file), anything else → `savedataNN.sdt` + bank 2. The statue
  dialog `0x41a430` and the slot list (`0x41bf60`: 24 rows of `0x561560(…, 10040, slot, …)`) use 10040; so does
  the title's Continue (`0x41c2f0` sets kind 10040). The path: sys+259 (the game dir) + `"\\"` (.data `0x854f5c`) +
  the name. A full user\ dir after rh-combat: `config.dat`, `save_chk.tmp` (0 B), `savedata00.sdt` (3,490 B).
- The writer's failure paths (open / bank write / flush) are retail's logger `0x406440` INLINED + the error flag
  (`0x8a9530` +0 = 1, the message appended at +4 after a `"\n"`), then `exit(0)`: "Unable to write files, cannot
  save game. …" (`0x854ef4`) / "Disk Logic Error" (`0x854ee0`). With `a4 != 0` (the statue dialog passes 1) a failed
  .sdt flush only logs and returns 0 (the dialog then shows its failure message).

### #172 — the save list's row reader runs on a reader object, not the scene (RE 2026-10-17)
- `0x41b670` (load a save into a scene object) builds a file-stream object on its own stack (`0x5b6060` ctor,
  ebp-0x620) and every section read `0x5b6300` is a thiscall on THAT object (`lea ecx, [esp+…+var_620]`): the header
  (604 B: dword 139 / +0x22c must be 10001, dword 140 / +0x230 the asked kind; dword 138 / +0x228 the save time → `a4`), the scene (164 B), the
  member blocks (284 B + the 12 B / 16 B lists), the record tables, the 8-B list. IDA's decompile shows the 0x5b6300
  calls without `this` (it types 0x5b6300 __stdcall), so a decompile reading of them puts the wrong object in ecx.
- `0x41bd20` → `0x41bf60` → `0x561560` hand their caller's ecx down (each stores it, then reloads it before the next
  call) but `0x561560` overwrites ecx unread: the value is dead.

### #173 — the Messages screen clips its lines with a DBCS-aware copy (`0x5984c0`, port 2026-10-17)
- `0x5984c0(src, dst, width, suffix)`: copies src one character at a time (a byte with bit 7 set takes the next byte
  along) while the 16-bit index stays <= width (signed compare); past it the copy is cut back where the index FIRST
  reached `width - strlen(suffix)` (unsigned: a suffix longer than the width never cuts) and the suffix appended. The
  Messages list uses width 16 / 32 with suffix `0x8a3760`. Retail builds each character in the stack slot of its
  first argument (a 4-byte buffer).

### #174 — the integrator's SPECIAL POSES are cases of its pose switch, and the corpus reaches 0x78 (RE 2026-10-23)
- `0x442a70`'s pose switch (on the body's +0x48, after the in→out copy / ground probe / action start) holds seven
  special cases — 0x75 (~600 decompiled lines), 0x76 (~570), 0x77 (~190 + the state switch IDA lays out after the
  pose switch: 0x77's `break` lands there), 0x78, 0x79 (clip sequence), 0x7a, 0x81 (clip `0x629a70` + the sys tint at
  +10340) — one closed region: entered only at its case labels, left only through the shared tail (`LABEL_838`: the
  0x18753/4 part boxes, the carry release, the +0x66 timer, the region flags `0x426be0`).  It never touches the tail's
  dt / held stack slots; the argument slots a3 / a4 are reused as scratch, written before any read.
- Pose 0x78 is a one-tick pose: probe 0 only — sound 126 at a random pitch offset `2000 * rand / 0x8000 - 2000`,
  particle 100090 on the body, the action reset `0x426f20`, `0x4466b0(this, body, 0, 1)`; the probe calls skip it.
  rh-combat reaches it 17 times (first f22470), rh-early-game 37 (in == out: the live tick); no other special pose.
- The three `0x445ce0` calls in 0x75 / 0x76 / 0x77 take ecx = edi = this (`0x442f89` / `0x4439dc` / `0x444473`).

### #175 — the CRT runs under the Japanese locale: `setlocale(LC_ALL, "ja")` SUCCEEDS on VC6 (rhost 2026-10-23)
- WinMain 0x562210 calls `setlocale(0, "ja")` (0x8a0b98) and ignores the result.  VC6 matches a short language name as
  a case-insensitive PREFIX of a locale's English name ("ja" ~ "Japanese"), so retail's CRT is Japanese_Japan.932 from
  then on: `__lc_handle` 0x8a9d48[1..5] = 0x411, `__lc_codepage` 0x8a9d60 = `__lc_collate_cp` 0x8a9d64 = 932 (read on
  Windows, `--watch`).  Game-invisible: game code reads no CRT locale state; the one strftime format ("%Y/%m/%d %H:%M",
  0x8a0b70) is ASCII digits; the tz names it converts with code page 932 are never shown.

### #176 — the C++ static-init table's FIRST entry is a jmp IDA defines no function for (2026-10-23)
- `_cinit` runs `_initterm(0x854000, 0x854040)`: 15 entries; the first, `0x401000`, is `jmp 0x401010`, and 0x401010 =
  `fld [0x5cc288]; fmul [0x850d60]; fstp [0x8a9a38]` (the degree -> radian factor every later initializer multiplies).
  Neither address is an IDA function (functions_ida.tsv starts at 0x401030).  The C initializers 0x854044..0x854058 are
  CRT-only (`___onexitinit`, `___initstdio`, `___initmbctable`, the unhandled-exception filter 0x5c7c05); the exit
  tables 0x85405c (`___endstdio`) / 0x854068 (0x5c7c16).  The atexit'd 0x401120 = `mov ecx, 0x8a6b50; jmp 0x5b5a90`.

### #177 — Fullscreen (exclusive 640x480x16) fails on Windows 11 without the 8/16-bit mitigation layer (2026-10-24)
- Launcher "Fullscreen Mode" (screen radio 4) → 0x562ea0 `SetCooperativeLevel(hwnd, 0x13)` OK → 0x582e90
  `SetDisplayMode(640, 480, 16, 0, 0)` = DDERR_UNSUPPORTED 0x80004001.  The ZDD error text goes to OutputDebugStringA only
  (0x5b80d0: "Warning,exists ZDD errors,DirectDraw.SetDisplayMode failed,Error Code 80004001.").  fs_warning.log gets
  "[00000126] The specified module could not be found." + "It failed in the display mode setting.": the `[N]` prefix is
  `GetLastError()` at log time (stale), not the failure code.  Then a message box, exit.  The box caption = the app
  object's +132 (ProductName) + " Ver" + its +212 (version) — the version resource, read by 0x5b5af0 — built in the
  teardown 0x5b10d0: "Fortune Summoners Ver1.2".
- Observed with retail `sotes.exe` (unpacked) itself on Windows 11 build 26100, first launches.  Under the compatibility
  layer `DWM8And16BitMitigation` (`__COMPAT_LAYER`; also `16BITCOLOR`, the "Reduced color mode" setting) it reaches the
  title menu.  Windows writes `DWM8And16BitMitigation` to HKCU + HKLM `AppCompatFlags\Layers` for each exe path that
  asks for a 16-bit mode.  Later in the same session, exe paths and file hashes Windows had never seen (retail renamed,
  the port) succeeded without the layer: the trigger for the first failures is not pinned.  Windowed and zoom modes
  change no display mode: unaffected.

### #178 — "Zoom Mode" is a borderless popup the size of the desktop: it looks like fullscreen (2026-10-24)
- Launcher radio 10025 "Zoom Mode(1280x960)" (screen 5) → settings screen 2 → 0x562ea0 case 4: target 1280x960; when
  the desktop is at least that big, the window takes the DESKTOP's client size instead.  IDA prints the RECT read at
  `&Rect.top`, so the fields look shifted: width = desktop width, height = desktop height.  Then style WS_POPUP,
  exstyle WS_EX_TOPMOST, SetWindowPos(0, 0, w, h).  Exclusive cooperative level like Fullscreen (0x13).  Observed (retail
  code, Windows 11, 1920x1080 desktop): window 0,0-1920,1080, style 0x94000000; display mode 1920x1080x16 (emulated).
- The radio 10026 "Zoom Mode(1920x1440)" (settings screen 3) is hidden by the launcher (ShowWindow 0).

### #179 — after an alt-tab round trip in an exclusive mode, recreated surfaces don't blit: trails (2026-10-24)
- On WM_ACTIVATEAPP(1) the WndProc 0x5b12e0 calls 0x5b14c0: if the primary / back / the two offscreen surfaces report
  lost (0x5b91d0, IsLost = vtable +96), it restores them (0x5b9240 / 0x5b9ab0, Restore = +108), frees every sprite-slot
  frame (0x4184a0 over the 909 slots) and the title frames ([10068] list), which are then recreated on demand.
- Observed with retail's own code (inside rhost, Zoom mode, Windows 11 + DWM8And16BitMitigation): after the round trip,
  every frame's Blt from a recreated title frame (640x480 offscreen) into the 640x480 composition surface fails
  DDERR_UNSUPPORTED 0x80004001 (`flags DDBLT_WAIT`, caller 0x5b9be2 in 0x5b9ae0).  Nothing overwrites the composition
  surface, so the previous frame stays and additive draws pile up: the selected title item becomes a white blob,
  moving things leave trails.  The restored surfaces themselves still work (the frame still reaches the screen).
- Cause (confirmed 2026-10-24, the USER's machine): the recreated surfaces carry no DDSD_PIXELFORMAT ("the display's
  format"), and at reactivation the display reports 32-bit while the restored surfaces are 16-bit 565 (see #180).
  Native retail not driven (the runner could not take focus while an elevated window was in front); retail code under
  rhost fails identically.

### #180 — retail issues colorkeyed Blts DirectDraw rejects (DDERR_INVALIDRECT), every frame in stretches (2026-10-24)
- `Blt(…, DDBLT_WAIT | DDBLT_KEYSRC)` through the blit wrapper 0x5b9ae0 returns 0x88760096 DDERR_INVALIDRECT once per
  frame for long stretches of normal play: `rh-my-play` frames 3169–3445 and 3547–…, `rh-early-game` from 9205 (rhost
  `--log-ddraw`, windowed).  The call draws nothing.  Pure retail and the standalone log the identical sequence (same
  op, flags, result, frame), and the corpus pixels match — retail behaviour, reproduced; not a port bug.  Which draw it
  is (a rect past the surface edge, no clipper) is not pinned yet.
- Related, #179: in windowed mode the game creates its offscreen surfaces WITH a pixel format (`DDSD_PIXELFORMAT`,
  16-bit; the desktop is 32-bit); in Fullscreen / Zoom without one (`flags 7`), relying on the display being 16-bit.
  Hence the alt-tab breakage only in the exclusive modes.  Confirmed on the USER's machine: at reactivation the display
  reported 32-bit (ff0000/ff00/ff) against the 16-bit 565 primary; the host's pin fired and the trails were gone.

### #181 — the world keeps a pointer into a caller's stack frame for the whole room (2026-10-30)
- `load_room 0x586010` stores its 13th argument (`arg_30`) at world `+0x27b0` (0x586228), and at `+0x27ac` when its
  12th (`arg_2C`, kept at `+0x27b4`) is 1 (0x587533; else `+0x27ac` = 0, 0x5875c8).  The value comes from the room
  change `0x585ae0`'s 5th argument: an object in ITS caller's frame (`0x584710` / `0x59dc60` / `0x59e230` /
  `0x59e5d0`), alive while the room runs.  Readers of `+0x27ac`: the scene runner (0x4396a7, 0x43adcf…0x43b8a4), a
  behaviour (0x47d5a9), the room loop (0x58f526, 0x58fe3d), the event zones (0x59a6b1); of `+0x27b0`: the render
  (0x48c585), 0x4e226d, 0x58fb87.  SE: `+0x37b4` / `+0x37b0`, flag `+0x37b8` (its world class is 0x1004 larger).
- Seen first in `rh-water-shrine` (a room with the flag set): retail stores 0x58fff9f8, a port caller's frame sits
  0x1e4 deeper.  The value is a stack ADDRESS; the object's contents are what the game uses.

### #182 — the state-6 skill AI dry-runs the cast on uninitialized stack bodies (2026-10-31)
- `0x481ac0` (`0x47b990`'s `ai_state` 6: an AI character about to use a skill, `ai_sub` != 0) dry-runs up to 31
  ticks of the cast: a command `{act 14, skill = rec+4, kind 210}` (0x479e10) → the integrator `0x442a70(c, cmd,
  in, out, 2, n)` → the hazard probe `0x440f40(c, n, out, 0)`, ping-ponging `out` between two 0x294-byte bodies in
  its own frame (`ebp-0x528` / `ebp-0x294`, never cleared; frame `sub esp, 5FCh`).  A probe hit (or no record) →
  `+0x1428a` = `+0xc8a0`, `act` 15, `ai_state` / `ai_sub` 0 (back to the default behaviour); else the stages go on
  (`ai_sub` 1 → 2: `act` 14 while the charge `+0x66` < 1000).
- The integrator copies `in → out` field by field and never writes `out +0x68` (f68; it only clears it when `+0x66`
  is 0), and the skill stage `0x45db20` does not charge `+0x66` while f68 != 0.  So the dry run's second body keeps
  whatever byte the stack held there.  `rh-after-prologue` f102660 (char 0x30189010, code 50011, `ai_sub` 2): the
  slot (0x58ff03e8) holds `0x20bf431c`, a body pointer the physics step `0x467bb0` keeps in its frame (0x467bc2),
  left by another character's prediction loop at the same depth → f68 = 0x1c → the dry run stalls the charge, the
  simulated body ends elsewhere and the probe hits at tick 30 (`act` 15, state 0; the real tick's skill stage then
  starts `0x40a540(body, 8, 210)`).  A zeroed frame charges, never hits, stays in stage 2 (`act` 14).
- Not portable: the byte is the low byte of a heap address left by whichever function last used that stack depth.
  Zeroing the frame in retail (rhost site E, tried) makes retail match a zeroed port, but changes the recorded play:
  rh-after-prologue's replay then never writes the human's last save (`savedata05.sdt`, rh-water-shrine's start).
  SE: `0x47e5f0`.

### #186 — the behaviour AI's nav-move command carries 2 stale stack bytes into the character's command (2026-11-24)
- `0x47b990` (behaviour AI) nav-move block: the local command `var_A0` (32 bytes) is cleared by `0x411530`, which writes
  every field but `+0x1e` (its `+0x1c` store is a 16-bit `mov [eax+1Ch], cx`); the tries (`0x47d790` / `0x4412d0`) fill
  some fields; `0x47c38c`..`0x47c39b` copies all 32 bytes (`rep movsd`) to the character's command `+0x14854`. So
  `+0x14872` = whatever the stack held at `var_A0+0x1e`. story-day10d f447498 (410230, the Wyvern intro): `0x300a`
  (high half of a heap pointer). Nothing seen reading it (the copy is overwritten within ~1200 frames; frame / RNG /
  pixels unaffected) — only the state hash sees it. Pillar 5, same class as #182 / #185.

## 76. Combat-voice ids are BAKED into the actor at creation, gated on the voice bank
The SE engine plays character combat grunts (Arche attacking = `sotesx_s.dll` clips 2235/2236)
NOT through the dialogue voice path but per-actor: the action-table builder (JP `FUN_00423890`
/ EN-SE `FUN_00423850`) copies each attack action's voice id into the actor's action slot
**at actor-creation time**, and only `if (voice_bank_global != 0)` (JP `0x926170` / EN
`0x92af80`) — else it writes 0.  So the voice id is snapshotted once per actor: if the voice
bank isn't loaded when the actor is built, that actor is **permanently silent in combat** even
if the bank loads a moment later (the check is not re-run until the actor is rebuilt).  The
dialogue path, by contrast, reads the bank live at each line.  Consequence for anything that
loads the bank dynamically (the JP-voice patch on the EN build): the bank MUST be non-null
before the first party actor is created, or combat voice never plays.  A second gate in the
same test, `*(config+0x238) != 0`, also forces the id to 0 (a combat-voice-disable flag; 0 in
normal play).  There are actually **TWO boot-time bakers with the identical gate**: the
per-actor builder above, AND the earlier **boot sound-def registrar** (EN `FUN_0059b520` / JP
`FUN_00599b40`) which walks the action table once and REGISTERS each voiced action's sound-def
with `bank = (gate) ? sotesd/sotesp id DAT_0065b0f2[act] : sotesx_s(0x92af80) id DAT_0065b104[act]`
— the definitive **DELUXE-vs-non-deluxe** choice (deluxe grunts `sotesx_s` ids 2235/2236, the
same bank as dialogue; non-deluxe `sotesd` id 1342).  Both read `0x92af80` ONCE at boot; whichever
runs first with a null bank bakes non-deluxe permanently.  Full RE: `findings/ense-voice-combat-init.md`.

## 77. The EN localizer made TWO edits to the audio-bank loader, not one; JP loads the voice bank mid-sequence
The audio-bank loader (JP `FUN_005c94f0` / EN `FUN_005cb880`) loads five banks in order.  JP:
`sotesd`(inline)→`sotesx_d2`(inline)→**`sotesx_s`/voice**(wrapper `FUN_005d6880`)→`extra`(wrapper)
→`sotesp`(wrapper).  The EN localizer (a) **removed the voice-bank load** entirely (so `0x92af80`
stays null — quirk #76) AND (b) **swapped the 2nd inline bank** from `sotesx_d2.dll`(→`0x92616c`) to
the English data bank **`sotesd_en.dll`**(→a new global `0x92af94`).  Re-adding the load is easy; the
trap is quirk #78 (WHEN).

## 78. The SE boot sound-def registrar SKIPS every non-deluxe-only row when the voice bank is loaded early — the mob-silence bug
`FUN_0059b520` (EN; JP `FUN_00599b40`) walks the 294-row action table `0x65b0e8` and, in its DELUXE
branch (taken when `0x92af80!=0 && *(*0x92af98+0x238)==0`), does `id = DAT_0065b104[row] (deluxe id);
if (id==0 || id==0x7fff) goto skip;` — **a row with no deluxe variant registers NO sound-def at all**.
64 rows have a non-deluxe sound but `deluxe_id==0`, and (decoded from the table) they are exactly the
MONSTER rows: harpy key `0xc789` ids `0x790-0x795`, ghosts, babymage `0xc792`, `0xc829`, rows 240-289.
So if the voice bank is present WHEN this registrar runs at boot, those monster SFX are permanently
silenced (defs never register); if absent, the non-deluxe branch registers them from `sotesd` and they
play. This is an **SE regression** — byte-identical in the JP-SE build (so the native JP-SE exe ALSO
loses mob SFX when `sotesx_s` is loaded early), but a v1.4 build that natively loads `sotesx_s` plays
everything, so its registrar lacks the skip. **Party combat ALSO comes from THIS registrar's deluxe def**
(not the per-actor bake `FUN_00423850` as first assumed — proven when seeding after the registrar gave
mob+dialogue but NON-deluxe combat). So a single bank state at registration can't give both deluxe party
rows and registered monster rows; the JP-voice patch must seed the bank BEFORE this registrar (party →
deluxe) AND redirect the `deluxe_id==0` skip `je 0x59cd55 → je 0x59cd08` (one byte at `0x59ccce`,
`0x83→0x36`) so monster rows register from `sotesd` via the non-deluxe path. Note filling a `deluxe_id`
instead would send them to bank=`sotesx_s` (the deluxe branch's hardcoded bank), which lacks monster
sounds → still silent. `findings/ense-voice-combat-init.md`. (Corrects an earlier "worker-thread heap
race" misdiagnosis: the mob silence is this deterministic deluxe-skip, not a heap race.)

### #187 — the attack pick's "ally near?" test reads 3 UNINITIALIZED stack locals when the ally has no boxes (2026-11-27)

`0x481310` (attack pick; called from `0x485990` @`0x485c8c`, `0x47b990`'s ai_state 2 and switch cases) — with the engage
timer `+0x1428a` at 0 and an ally in `+0x1428c`, it calls `0x481790(ally_boxes, 0, cx, cy, &var_604, &var_5F4, &var_5EC,
&var_5F0)` (`0x4814b3`) and reloads the timer (`+0x1428a = +0xc89e`, `0x48152c`) when the returned |dx| and |dy| are both
< 9600. `var_604` is preset (`this+0x40`); `var_5F4` / `var_5F0` / `var_5EC` are never set, and `0x481790` returns at
once without writing its out pointers when its list is empty (`cmp [ecx],0` → `0x481946`). The test then runs on whatever
earlier calls left in those three stack slots (`[esp+20h/24h/28h]` at `0x48149f`). Seen: story-day11k f90505, monster
100167 — retail reloads the timer to 10 off leftovers; a zeroed frame does not (dx = `a2[1] - 0` ≥ 9600).

### #183 — a script helper's wait runs the frame loop INSIDE the call (2026-10-31)
- The chapter-script helpers that end in `script_wait` (`0x439690`, through the event's script context) —
  `0x406ab0`, `0x41a3a0`, `0x49e6c0`, `0x4b3f30`, `0x4b4570` — can return many frames after they were entered: the
  wait runs the game's frames until the shown message is dismissed.  `0x41a3a0` (raise the progress value `cfg+0xadc`,
  look its row up in `cfg+0xae4`, show message 3 `0x854ddc`, wait) on `rh-water-shrine`: entered before f139600,
  returned f139688; the frames inside read input and write timestamps (`GetTickCount` values) into state.

### #184 — torches (70251 / 70252 / 70371) flip only from an attack's "touch mode", and only from a shot that hits no one (2026-11-19)
- A torch with `kind != 1` gets hit material 3 (`+0x290`, set in the device setup — `device_init.c` case 70251); kind 1 =
  inert. It is on the room's switch list `world+0x2798`.
- `0x5b1aa0` (`switch_touch(rect, part, mode)`) is called from `0x5b15e0` (`body_hit_spawn`) ONLY when the hitbox hits
  no character (`char_hit_target` NULL), the attacker's faction `+0x1dc == 1` and `world+0x27b4 == 0`. Material 3:
  `mode 1` sets the pending hit only when state `+0xc == 1` (unlit → lit), `mode 2` only when state `!= 1` (lit → unlit);
  the pending hit `+0x294` then toggles the state (`step_tail`, material 3). Every overlapped torch flips in one pass.
- `mode` = the 20th arg: a skill's `+0x2f4` (0 for every Sana skill record, EN-old Lv12 — her spells never flip a
  torch) or a projectile's `+0x244` (`0x55d140` shot setup: default 3 = no effect; **shot 100001 sets 2**). Shot 100001 =
  Sana's skill 10202, the "magic shot" (`0x45e830`, case 0x27da): combo key 8 (the bound attack key, keycfg `+0x548`) +
  a direction (ids: up 1, left 2, down 3, right 4; 5 = forward, 6 = back) — X and forward pressed together, X 10–300
  ticks old, the direction 0–210. A tap of X alone is the staff swing 10201.
- Weathervane Tower 410130 (story-d10a f372982–f373565): Sana `LX` / `RX` doused all 8; the gate 70230 (x 131800) opened.

### #185 — spike traps (70245–70248) decide "retracting spikes still hurt" on an UNINITIALIZED stack slot (2026-11-23)
- `0x554570` (the spike-trap behaviour; called from the per-actor dispatcher at `0x550427` for codes `0x11265`–`0x11268`
  = 70245–70248, once per spike body `a2`, stride 0x294) runs a phase machine on `a2+0x58` (0 idle, 1 armed, 2 rising
  10 ticks, 3 out, 4 retracting 20 ticks). Its tail spawns the damage box (`0x5b15e0`) iff `[esp+0x14]` (`var_114`)
  `== 1 && v8 > 0` (`0x554bd6`). Cases 2 and 3 store `var_114 = 1` (`0x554732`, `0x5546f7`); **case 4 (`0x5546c3`)
  stores only `var_118` (the fade `v8 = 1000 − 50·t`) — `var_114` is whatever the stack held.**
- That slot is shared by every behaviour the dispatcher calls at the same depth, so it usually still holds a 1 (which
  writer leaves it is not traced yet). story-day10b f373565–375240 (`--trap 0x5546c3 --trap-mem esp+0x14:4`): 48555 case-4 calls — 46544
  read 1 (retracting spikes keep hurting), the rest read other callees' leftovers (return address 0x48692e ×816,
  coordinates 0x49a20 / 0x4d8a0 / 0x3e4e0 / 0x38d60, 5, 0, heap pointers) → no damage box.
- Effect: the retract phase's damage box (and its hit sparks + RNG draws) exists or not depending on unrelated code that
  ran before. Same class as #182 (pillar 5). SE: not mapped yet.

### #188 — under Proton the BGM is silent and steals the window focus; windowed mode renders uncapped (2026-12-06)

Measured on a Steam Deck (2026-12-06; SE EN on Proton 11.0-3, enold on Proton Experimental 11), from
`../sotes-mod-loader/docs/STEAMDECK.md`:
- The music path of quirk 25 (WMA resource → `%TEMP%\lizXXXX.wma` → DirectShow `RenderFile`, `0x5bc150` / `0x5bab10`)
  meets Proton's media converter, which has no WMA decoder and substitutes a placeholder VIDEO stream.  Audio is exact
  zero, and quartz opens a top-level 320x240 "ActiveMovie Window" per track; gamescope focuses it, so the game window
  never receives input.  The game never touches IVideoWindow (it assumes an audio-only graph).
- Tracks: enold `sotesw.dll` 46 ASF files; SE `sotesw.dll` 46 + `sotesp.dll` 2 + `sotesx_d2.dll` 13 (arranged) +
  `sotesd_en.dll` 1 = 62 unique.  The temp file is the resource byte for byte (ASF File Properties size = resource).
- In windowed mode (game mode 2, GDI blit) nothing paces the present: the title loop runs ~460 fps under Proton
  (11.6 W APU on the Deck).  The room loop's ticks stay at 62.5/s (GetTickCount budget), independent of the display.
- enold's DirectInput 7 joystick enumeration (`0x5ba120`, `EnumDevices(DIDEVTYPE_JOYSTICK, …, DIEDFL_ATTACHEDONLY)`)
  finds an Xbox pad under wine; its default pad layout (Options → Gamepad Setup, 0-based DInput buttons on an Xbox
  pad): jump 1 (B), attack 2 (X), magic 3 (Y), examine —, change character 8 (L3), menu 9 (R3), spellbook 4 (LB),
  pause —, POV 6 (Back), healing item 0 (A).  The SE ships an XB-style default instead (A attack, B jump, Y magic, X
  examine, RT change character, LT quick-heal, Start menu, LB / RB follow / magic-use, right stick spells 1-4).
- SteamStub decrypts `.text` while it is writable and restores PAGE_EXECUTE_READ afterwards: a code hash can match
  while the page is not yet executable (a MinHook detour then fails with MH_ERROR_NOT_EXECUTABLE).

### #189 — magic circles are GDI wide-pen strokes on the back-buffer DC (2026-12-06)

From the enold decompile + a Steam Deck profile (`../sotes-mod-loader/docs/STEAMDECK.md` "Combat, title and boot
smoothness"):
- The casting circle (character-effect drawer `0x48ef40`, `rd_48ef40`) draws onto the back buffer's GDI DC: while it
  opens (`field_8 < 500`) a horizontal 2-point `Polyline` (`0x5b5eb0`); then, per pen of its pen group, four
  full-ellipse `Arc`s (start = end = 0,0: radii 64 / 76 / 92 / 96 x `field_E` / 1000, vertical radius x
  (`field_8` − 500) / 500 — the squash of the opening animation) and the pentagram `Polyline`s (4 / 5 / 6 / 9 points).
- The pen group is a glow stack made by `0x582d10` (`al_582d10`): capacity 4 → `CreatePen(PS_SOLID, …)` widths 15, 11,
  7 (colours stepped by `0x5b5f50`), then the 1-px core pen (`a9 = 1`).  `0x579bd0` registers four such groups
  (`0x582d10(0xC / 0xA / 0xB / 0xD, group, 4, colour, …, 0xF, 4, 1)`: width 15 − k·4).  So one circle = 16 arcs a frame,
  12 of them wide (+ the pentagram under the same pens): solid geometric pens, round caps / joins.
- Cost (Windows not measured): Wine's dib engine builds a polygon region per segment and per round join
  and unions them (`NtGdiCombineRgn`): 43 % (Arc) + 14 % (Polyline) of the game thread with three casters on screen on
  the Deck, frame dips to 25–40 fps.

### #190 — room entry re-decodes every sprite bank the room draws; the 8 → 24-bit converter dominates (2026-12-06)

From a perf profile of the harpy door (410210 → 410190) under wine and on the Steam Deck
(`../sotes-mod-loader/docs/STEAMDECK.md` "Room entry, round 4"):
- The banks are decoded lazily by the frame getter 0x418470 → 0x4184a0 inside the first frame that draws them, and
  room entry decodes them again **every** time (going back and forth: re-entries stall ~80 % as long as the first).
- On a 24 / 32-bit display (the SE) each 8-bit sheet goes through bitmap_session's converter 0x5b74f0 (SE-EN
  0x5df7e0, SE-JP 0x5dd4a0; same 293 bytes): 67 % of the stall under wine (~8 Mpx a door). It re-reads stride /
  pixels / palette per pixel. Output layout: dst[3 * (y * stride + x)] with stride = the 8-bit stride (= width:
  0x5b6f10 sets stride = width * bpp / 8), so no row padding; LocalAlloc(LPTR, 3 * h * w).
- The 2012 edition runs a 16-bit display: 0x5b7310 instead, 0x5b74f0 never runs.
- The rest of the stall is page faults on fresh LocalAlloc blocks (resource load 0x5b7800, the converter's output)
  and the cut 0x5b9910.

### #191 — party voice sets: the voice-line table, its bank selector, and what each group means (2026-12-07)

Static RE (enold IDA + the port's transcriptions, SE cross-checked). Full id lists per character: `../recettear-mods/docs/mods/summoners-assets.md` §5h.
- **Voice-line table** (36-byte rows, end at code 0): enold `0x691018` (283 rows), SE-EN `0x65b0e8`, SE-JP
  `0x6590e8` (294). The row fields:
  - +0 the character code;
  - +4 u16 the group;
  - +8 u16 the sound-slot (sys+0x364 + 4·n);
  - +0xa u16 the non-deluxe WAVE id;
  - +0xc the cooldown;
  - **+0x18 the non-deluxe bank: 0 `sotesd`, -1 `sotesp`, 1 the exe (NULL HMODULE)** (SE registrar `0x59b3b0`;
    `0x92b218` = sotesp, `0x92b228` = sotesd, `0x92b220` = voice in the current SE build);
  - +0x1c u16 the deluxe id (`sotesx_s`; 0 = none, 0x7fff = deliberately silent);
  - +0x20 the volume bias.
  - enold rows already carry the deluxe ids, although enold never loads a voice bank.
- **Groups** (`char_voice_init` 0x4289f0 builds 74 of them, the SE 75; cue `0x445fd0` / play `0x4099a0`):
  - attacks and moves:
    - 1–5 attack shouts by skill (`0x461790` Arche, `0x45e830` Sana / Stella);
    - 6 Stella's rising column / Chiffon;
    - 7 evade (roll / Leap Back);
    - 8 Arche pushing a crate (pose 114, ≥ 40 ticks);
  - hurt and down:
    - 9 the flinch;
    - 11 the stagger-break knockdown (pose 107 = `char_member_pose_set` a);
    - 12 the death pose 111 / 115 and the blown-back 112;
    - 13 respawn after a pit / falling off the map (`0x4895c0`);
    - 16 falling asleep (pose 117);
    - 17 / 18 / 19 hit-kind hurts: 8 / 14 fire "atsui!" (or a pit of kind 3) and 12 ice "tsumetai!" (other pits),
      each 20 %; 19 for kinds 13 / 16 (`0x457ff0` poses 98 / 99);
    - 20 the sleep loop (no clip in either bank);
  - party events (through the party broadcaster `0x409520`):
    - 21 / 22 battle start (`0x58e780`: the top threat < 40 → 21, else 22: the same split as BGM 40 / 41);
    - 23 the victory fanfare `0x408730(0)` (BGM 31);
    - 24 the Mark of Heroism `0x408730(1)` (BGM 30);
  - 25 / 26 Sana / Stella's pose 10, crouched on the ground ("eetto...", then "atta!" queued);
  - the level-up cue `0x55fdb0` queues enold 67 / SE 72;
  - skill groups ≥ 27 are one per skill (Arche's sword skills; Sana's and Stella's spells via `0x45a300`'s
    group-by-skill switch).
- **Group numbers differ between editions** for every group ≥ 27: the SE inserted groups for its new skills (Final
  Combo Slash, Crystal Bloom, Shooting Star, Dancing Swords, Sana's "is under attack!" call `0x4957d0` 27 / 28).
  The clip ids did not change: every shared non-deluxe id is byte-identical between enold and SE `sotesd` / `sotesp`
  (186 clips). SE-only lines are `sotesp` 22001..22007 and the SE exe's own WAVE 22001..22005, with no deluxe
  variant.
- Not every row is a voice in `sotesd`: Arche's Twirling Slash / Full Moon and some of Sana's lines are `sotesp`
  1007..1012 (bank -1). They are spoken skill names, not effects.
