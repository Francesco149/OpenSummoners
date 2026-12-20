# Game editions & voice-line map

Living comparison of the SotES retail builds we can inspect + where voice lives.
Voice was the first driver (2026-07-01); the file/engine matrix is meant to grow as
we dig. **Ground truth = read off the retail binaries** (hashes recorded for drift).

## The three installs

| tag | path | release | native engine |
|-----|------|---------|---------------|
| **JP-SE** | `C:\Program Files (x86)\lizsoft\FortuneSummoners` | JP retail-CD *special edition* (Lizsoft, disc dated 2008-2009) | `sotes.exe` 4,214,784 B, **lzsotes-packed** (needs Lizsoft/SPL unpacker, NOT Steamless) |
| **EN-SE** | `C:\Program Files (x86)\Steam\steamapps\common\sotes` | EN Steam *special edition* (newer purchase) | two exes, both SteamStub-v3.1 packed (Steamless-unpackable) |
| **EN-old** | `C:\Program Files (x86)\Steam\steamapps\common\Fortune Summoners` | EN Steam 2012 (Carpe Fulgur) — **our port target** | `sotes.exe` 64,380,928 B, SteamStub |

EN-SE & JP-SE are the **same engine generation** (share byte-identical `sotesd.dll` +
`sotesw.dll`, both carry `sotesx_*` + `sinmode`). EN-old is a **separate, older lineage**
(different `sotesd/w/p`, no `sotesx_*`, no `sinmode`).

## Unpacked exe identity (sha256) — which binary to RE for WHAT

`vendor/unpacked/` holds the unpacked exes. **The mod loader and the port target DIFFERENT editions —
a code VA from one does NOT transfer to the other.** Learned via a crash (2026-07-20): the
sotes-mod-loader hooked menu VAs (`menu_list_latch 0x43ce50`, `input_poll_consume 0x43c110`) that were
RE'd on **EN-old**, but in **EN-SE** those addresses are a *different* function — MinHook byte-patched
mid-instruction and combat later crashed (`[crash]` fault `0x43ce4b`).

| edition | unpacked exe | sha256(12) | size | used by |
|---|---|---|---|---|
| **EN-SE** (Steam SE, English) | `editions/sotes-ense-en.exe` (== the game's `sotes_en.exe`) | `bed4e129fd1f` | 72,339,456 | **MOD LOADER — PRIMARY target** |
| **JP-SE** (Steam SE, Japanese) | `editions/sotes-ense-jp.exe` (== the bundled `sotes.exe`) | `badb7b2d4f68` | 72,318,976 | mod-loader secondary (JP support later) |
| **EN-old** (Steam 2012, Carpe Fulgur) | `vendor/unpacked/sotes.unpacked.exe` | `9e032483b998` | 64,004,096 | **OpenSummoners PORT — primary RE target** |
| **JP deluxe** (retail CD, Lizsoft) | *not unpacked* — Themida/lzsotes-packed | — | — | — |

**Rule of thumb:** loader RE → disassemble **`editions/sotes-ense-en.exe`** and byte-verify a VA before
the loader hooks it; port RE → `sotes.unpacked.exe`. Safepoint (`0x437c70`), picker (`0x4378d0`),
attract (`0x583866`), and the stat-block layout coincide across EN-old/EN-SE (they work), but the
menu-input path does **not** — treat any menu VA from the port's EN-old RE as invalid for the loader.

### 2026-10-14 — the SE was UPDATED (Steam buildid 24635888, exes dated 2026-08-10)

The table above is the July build. Steamless-unpacking the current install gives NEW hashes (same
sizes): **EN-SE `sotes_en.exe` → `36a0294df405`**, **JP-SE `sotes.exe` → `c46353a5b82e`**
(packed: `57d8382efaff` / `8825344fa850`). EN-old is unchanged (`9e032483b998`, buildid 29910).
Copies: `C:\oss-ida\{enold,ense-en,ense-jp}\` (IDA DBs) and `/mnt/ephemeral/opensummoners/editions/`.

**How far apart are they?** (`tools/ida/crosswalk.py`, IDA 9.4 fingerprints; quirk #128)

| pair | fns matched | bytes identical / operand-only | minor ≤5% insn Δ | moderate | major | only-in-B |
|---|---|---|---|---|---|---|
| EN-old → EN-SE | 1715/1824 (94%) | 16% | 55% | 18% | 2.5% | 312 fns / 246 KB |
| EN-SE → JP-SE | 2014/2027 (99%) | 42% (1849 fns) | — | — | — | 14 fns |

Of the 234 functions the port already touches: 162 are identical/operand-only in EN-SE, but they are
the small ones (14.5% of the bytes); 79% of the ported bytes sit in functions with minor/moderate
changes. Globals: 642 EN-old globals mapped by xref votes (`crosswalk_data_enold_ense-en.tsv`).
rhost runs both (`--edition enold|ense-en`); its SE profile is the crosswalk + 2 hand-read VAs.

### 2026-12-20 — SE build 27429345: the DX event voices ship with the game (exes linked 2026-12-16, version 2.00.02)

Steam depot 1381771 manifest `8937451234852919028` (was buildid 24635888). **3 files differ, 8 are byte-identical:**

| file | packed | unpacked (Steamless) | size (unpacked) | was |
|---|---|---|---|---|
| `sotes_en.exe` | `3b91ba7d041d` | **`2a5a5a411c21`** | 72,343,552 | `36a0294df405` |
| `sotes.exe` (JP) | `a9c67d48b23b` | **`de6250eadac4`** | 72,318,976 | `c46353a5b82e` |
| `sotesx_s.dll` | `37a062d6127a` | — | 253,206,528 | not in the depot |

- **`sotesx_s.dll` = the 2009 DX disc's file** (`ad15512c6810`) except 2 bytes of its PE link timestamp: same 1,448 clips. The
  long-circulated "drop the JP DLL in" file and Steam's are interchangeable; the update overwrites a user-supplied one.
- **Code: a light recompile.** EN 2012 of 2023 matched functions identical but for operands, JP 2014 of 2026. No struct
  offset moved (122,820 EN displacements compared, 0 differ). EN `.text` after `0x435720` +0x10, after `0x5a83c0` +0x5c0;
  `.rdata` / `.data` +0x1000, globals past `0x92axxx` +0x1190 (JP globals +0x1a0). **Every VA moved: never reuse one.**
- **What changed in behaviour:**
  - Credits (EN `0x5a83c0`, JP `0x5a5db0`): the cast is split into "- Original Voices -" and "- Additional Voices -" (15 more
    actors); JP gains the Carpe Fulgur translation staff.
  - Options: "Deluxe Voices" → "Additional Voices", "Sync Textbox Advance to Voice" → "Auto-Advance with Voice"; the dialogue
    voice help warns that some Japanese event messages may be text only in the English version.
  - **Two defaults flipped, under new config keys** (settings ctor EN `0x5cbd40`): setting 21 *Select Combat Voice* key 2060 → 2061,
    default Additional (0) → **Original (1)**; setting 22 *Auto-Advance with Voice* key 2055 → 2056, default 1 → **0**. So a fresh
    config plays the event voices but the ORIGINAL combat voices. New keys suggest an old config's two choices are not carried
    over (inferred from the key change, not tested with an old `config.dat`).
  - *Select Combat Voice* (Options → Sound Settings) takes effect at the NEXT START: the sounds are registered once at boot (EN
    `0x581c40` → registrar `0x59b3c0`). Checked through the menu: 0 / 206 rows from the voice bank after Save and Exit, 206 / 206
    after a restart. "Additional Voices" = the set the old voice patch played (215 voice-line rows with the same clip ids).
  - Sound-def table: 6 rows that were "silent in deluxe" (`0x7fff`) now have clips: groups 344 / 345 / 346 → 2327, 439 → 2438,
    436 / 437 → 2435 (206 voiced rows, was 200).
  - The monster-SFX registrar bug (deluxe id 0 rows dropped while the additional voices are on) is **still there**: 0 / 58 rows
    unpatched, both editions. With the new default it is not reached.
  - The other changed functions (event scripts, `0x435720` message loop, …) show register / store reordering; the differing
    constants there were not read one by one.
- **Copies:** cold `archive/2026-12-20-sotes-se-build-27429345/` (changed files + unpacked), maximus
  `/mnt/ephemeral/opensummoners/game/ense-27429345/`. IDA: `ense-en` / `ense-jp` = THIS build; the previous one =
  `ense-en-24635888` / `ense-jp-24635888`.
- **rhost still runs build 24635888** (`game/ense`, `EDITIONS` / `UNINIT` in `rhost.c`), so its `ense-en` VAs do not match the
  `ense-en` IDA export any more. To move it (old → new, each checked by byte-identical functions or unanimous xrefs):
  image size `0x4503000`, entry `0x5f133b`, flip `0x5e1aa0`, easer `0x438770`, srand `0x5ef729`, rand `0x5ef733`, rng_seed `0x928490`,
  state_ptr `0x92f17c`, active `0x92eb40`, dlgproc `0x4015a0`, launch `0x92f058`, cfg_screen `0x92f160`, cfg_sound `0x92f164`,
  zdd `0x92e9e0`, wndproc `0x5d9b60`, hwnd_slot `0x92ea00`, world_ptr `0x92f168`; UNINIT: palcopy `0x48c310`, a `0x5adc2b` / `0x5adf1b`,
  b `0x41233f` / `0x412346`, c `0x43bcdc` / `0x43bce2`, sbh `0x5f80ba`, e `0x4155e5` / `0x47b7e0`; input poll `0x4383d0`. Then
  re-calibrate `volatile.ense-en.txt` and re-bless `rh-se-newgame`.
- Method: `../sotes-mod-loader/tools/rebase_build.py` (old → new map of any VA; `--report` lists the changed functions).

## File inventory (asset DLLs = resource-only PE: tiny code, one giant `.rsrc`)

Naming decoded from resource contents (`d`=data/gfx, `w`=wave/BGM, `p`=SE, `x_*`=SE-edition
eXtra, `_en`=English overlay):

| file | JP-SE | EN-SE | EN-old | role (from `.rsrc`) |
|------|-------|-------|--------|---------------------|
| `sotesd.dll`   | 163,987,456 `c5260e5f` | 163,987,456 `c5260e5f` (**==JP**) | 168,083,456 (differs) | main data / sprites + script/scenario |
| `sotesw.dll`   | 81,219,584 `947c9318` | 81,219,584 `947c9318` (**==JP**) | 81,801,216 `d8edc031` (differs) | **BGM** — 47 WMA/ASF streams, resource type `DATA` |
| `sotesp.dll`   | 1,155,072 `a30061…` | 14,188,544 `33a30e…` | 1,155,072 `a93af6…` | **SE** — RIFF/WAVE bank (31 in JP), type `WAVE` (all 3 hashes differ) |
| `sotesx_s.dll` | **253,206,528** | *ABSENT* until build 27429345 (2026-12-20), then = JP | *ABSENT* | **VOICE** — see below |
| `sotesx_d.dll` | 17,711,104 | — | — | SE-edition extra data/CG (CD packaging) |
| `sotesx_d2.dll`| — | 87,937,024 | — | SE-edition extra data (Steam packaging) |
| `sotesx_d3.dll`| — | 57,344 | — | tiny extra-data patch |
| `sotesd_en.dll`| — | 9,498,624 | — | **English overlay** — 11 `DATA` blobs (translated text/UI atlas) |
| `sotes.sin` / `_sotes2.ini` | `sinmode=1` | `wait=4` | — | SE flag / config |
| `sotesp.OLD`   | 1,155,072 | — | — | vendor backup of a prior `sotesp` |

## Voice architecture

The engine's asset layer is uniform: `FindResource(<type>, <numeric-id>)` over a DLL.
Audio splits across **three** schemes:

- **Voice** = `sotesx_s.dll`, custom resource type **`WAVE`**: **1,448 leaves**, numeric
  IDs from **1003**, lang **1041 (0x411 = Japanese)**, each a `RIFF….WAVE` clip —
  **PCM, mono, 22050 Hz, 16-bit** (confirmed via `tools/voice_view` (now `tools/res_explorer`); sizes ~47 KB–400 KB
  = ~1–9 s of dialogue; the census's `FF FB` "MP3" hits were coincidental PCM sample
  bytes, NOT MPEG frames). Plus one `DATA` leaf id **1002**, 64 B = manifest/index.
- **BGM** = `sotesw.dll`, type `DATA`: 47 leaves, each an ASF/WMA GUID stream `3026b275…`.
- **SE** = `sotesp.dll`, type `WAVE` (31 small RIFF clips in JP) + a `DATA` index.

So voice is *just another resource bank*; nothing exotic — it hinges entirely on whether
(a) the engine loads `sotesx_s.dll` and (b) the file is present.

## Per-engine references (from unpacked exes)

`grep` of the DLL-name string table + `voice`/`sinmode` (unpacked; JP-retail exe still
lzsotes-packed so not greppable — but EN-SE's `sotes.exe` **is** that same JP-SE engine):

| engine | loads `sotesx_s` (voice)? | loads `sotesd_en`? | Voice-Manager UI | notes |
|--------|:--:|:--:|:--:|-------|
| EN-SE `sotes.exe` (JP build) | **YES** | no | minimal | JP text; refs `sotesx_d2/d3` |
| EN-SE `sotes_en.exe` (EN build) | **NO** | YES | full | EN text; "Deluxe/Original Voices", "Select Combat Voice", "Sync Textbox Advance to Voice", "Setup Voice Manager" |
| EN-old `sotes.exe` | **NO** | n/a (text baked in) | full | refs only `sotesd/w/p`; no `sinmode`/`.sin` |

> **Superseded for the SE:** since the 2026-08 build the EN exe loads `sotesx_s.dll` itself, and since 2026-12-20 Steam ships it.
> The table above, "Why EN is silent" and the four answers below describe the July 2026 build.

**Why EN is silent** (user obs: EN has music, dad's opening line unvoiced): the EN-SE
Steam package = the JP-SE engine + an English exe/overlay bolted on, but it **omits the
`sotesx_s.dll` voice payload**. The English build (`sotes_en.exe`, what runs given the
English text) has **no voice-load path at all** — the Voice-Manager "Dialogue Voice"
options are inert. Even the bundled JP `sotes.exe` couldn't voice it: the file is missing.

## The four questions — answers

1. **Where do voice lines live?** JP-SE: `sotesx_s.dll` (1,448 `WAVE` clips). EN-SE:
   *nowhere* — `sotesx_s.dll` not shipped. EN-old: *nowhere* — no voice DLL; engine has a
   combat-voice UI only, no dialogue-voice data/loader.
2. **Do voiceless builds still contain voice data?** **No.** EN-SE retains the voice
   *trigger metadata* (in the byte-identical `sotesd.dll`) + the Voice-Manager UI, but
   **zero voice audio**. EN-old: none. (`sotesd.dll`==JP proves the data DLL carries no
   voice payload — voice is *only* ever in `sotesx_s`.)
3. **Patch EN-SE with JP voice by a file-drop?** *Partly.* Because `sotesd.dll` is
   byte-identical JP↔EN-SE, voice IDs line up with the same dialogue beats.
   - **JP-text + JP-voice: yes, drop-in.** Copy JP `sotesx_s.dll` into the EN-SE dir, launch
     **`sotes.exe`** (the bundled JP engine that references it). ≈ running the JP-SE.
   - **EN-text + JP-voice: NOT by a mere drop.** `sotes_en.exe` has no voice-load path, so
     it ignores the file. Needs a binary patch to `sotes_en.exe` (add the `sotesx_s` load +
     per-line trigger) — **or our port**, which owns the engine.
   - *Confirm empirically:* drop the DLL + listen, or Frida-hook `LoadLibraryA`/
     `FindResourceA` on `sotes.exe` to prove the `WAVE` load. (Not yet run.)
4. **EN-old + JP voice by dropping a DLL?** *No* (as a stock file-drop). The Carpe Fulgur
   exe never loads a `sotesx_s` voice bank (refs only `sotesd/w/p`; no `sinmode`). Dropping
   the DLL is inert. The oft-repeated "just drop in the right DLL" does **not** hold for the
   vanilla exe — it would need an engine/exe swap or patch. **Our port can add EN-text +
   JP-voice** natively (a preservation win retail EN never shipped) → ROADMAP/PORT-DEBT
   candidate.

## Open threads (dig deeper later)

- Empirically verify Q3 (drop `sotesx_s.dll` → `sotes.exe`; Frida `FindResource` proof).
- Codec is settled (PCM / mono / 22050 Hz / 16-bit, via `tools/voice_view` (now `tools/res_explorer`)). Next: map
  clip-ID → dialogue line via the `sotesd.dll` script/scenario table = the basis for
  port voice, and confirm Q3 by ear (drop `sotesx_s.dll`, run `sotes.exe`).
- JP-retail `sotes.exe` is **lzsotes/SPL-packed** — needs the Lizsoft unpacker for the
  authentic 2009 engine; EN-SE's `sotes.exe` is the same generation already unpacked.
- `sotesx_d` (JP CD) vs `sotesx_d2/d3` (Steam) — extra-CG repackaging; compare when relevant.

## Provenance

Measured 2026-07-01. Tools (scratchpad, read-only): `dllprobe.py` (PE sections + audio-
magic census), `rsrc.py` (PE resource-tree walker, mmap). `sha256sum` for identity.
Steamless v3.1 unpacked both EN-SE exes (`sotes.exe`→JP build, `sotes_en.exe`→EN build).
DLL-name/voice references via `grep -a` of the unpacked exes + the EN-old
`vendor/unpacked/sotes.unpacked.exe`. **`tools/voice_view/`** (retired; now `tools/res_explorer/` — `build/res_explorer.exe`,
32-bit Win32 GUI + `--list`/`--dump` CLI) browses/plays/extracts these banks through the
OS loader — the SAME `LoadLibraryEx`/`FindResource` path the engine uses; `--list`
confirmed the 1,448 PCM voice clips, `--dump` extracts byte-perfect WAVs (clip 1003 =
334,360 B, verified).
