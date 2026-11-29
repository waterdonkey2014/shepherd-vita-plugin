# Changelog

## Unreleased -- contributions
- 0.5.0: about 470 entries from 14 ports imported game-neutral into `vita-engine-families/families/` (one file per engine family:
  any, Unity, Unreal 4, Source 2, Respawn r2, Frostbite, Stingray, Flash, native x86). Statuses say where each was seen; nothing since
  2026-11-25 ran on a real Vita. Notes that named a game, or touched keys, decryption or community multiplayer projects, were held back.
  README and manifest now describe Shepherd as a Wine / Proton-style layer for Unity games on the Vita's 32-bit ARM CPU.
- New: `entries/bench.md` (BN-001..BN-010), the Mac + Vita3K test bench, from several ports at once: Vita3K is a smoke bench, never a
  judge; the vitaGL splash wrap that lets vitaGL apps boot in Vita3K (VERIFIED in Vita3K); the shutdown crash and SIGKILL; files lost on
  SIGKILL; the ~300K-triangle ceiling; compressed / mipmapped textures are not a device preview.
- New skill `vita-engine-families`: look entries up by engine, version and asset system, so a port on the same asset system finds what
  another port already learned. The maintainers' notes from 14 ports move in batch by batch, game-neutral.
- GT-020 (any runtime, vitaGL): the GPU's copy unit refuses a DXT5 (RAW128) upload whose source is only 8-byte aligned (0x805B0005), and vitaGL ignores it:
  the texture stays zero (invisible sprites) or keeps another texture's blocks. GT-003 gains a second part: a clip's decoder work area
  taken late from vitaGL's pool can fail even with the pool mostly free.
- EX-011 (Flash on RuffleVita, host): size restored art by how big the game really draws it. A texel census over scripted runs, art
  kept at twice natural size where it is drawn bigger, and half-size copies as plain textures picked per draw (GPU-047, GPU-048).
- GT-018 (any runtime): the Mac's Finder replaces a same-name folder on the card, but VitaShell's paste from a zip merges. So ship a
  test build as one zip that mirrors the card's folders: stored members, each file's own modification time, no live switch file at
  the top, checked after unpacking with libarchive.
- GT-018 is now CONFIRMED on a device (a real paste over a same-name folder kept the card's files). GT-019 (any runtime): the Vita
  refuses to install a VPK whose icon or LiveArea PNGs are not 8-bit palette images; Pillow writes short index depths for small palettes.
- Knowledge from a second runtime -- Flash (ActionScript 3) games on RuffleVita, all host-measured so far: EX-007 (real-time step for
  frame-locked games), EX-008 (smooth 60 with timelines at their authored rate), EX-009 (native skip to the next object that needs work),
  EX-010 (bytecode inlining and hoisting); GT-015 (fast local loads expose races), GT-016 (AOT covers only what ran during the emit),
  GT-017 (inflate an eboot before searching it); catalog rows RT-062..066, ENG-023..024, MEM-033, FID-016, LOAD-049; patterns OP-029
  (skip the iterations that do nothing) and OP-030 (decouple display rate from logic and animation rates).
- Sending findings back is now an explicit choice: the first time Claude uses the plugin in a project it asks once whether new
  findings should go back to Shepherd (*send them*, *show me each one first*, *no thanks*). The answer belongs to that project folder;
  a git worktree counts as its own folder, so a new worktree is asked once more, and a folder that has answered is never asked again.
  Change it any time by asking Claude. `scripts/sharing.sh` keeps one word per folder (`on` / `review` / `off`) in the plugin's data
  folder, never in the project; the session-start hook runs its `note` mode, which only prints text. `vita-record-discovery` follows
  the choice and sends a finding as a GitHub issue (scrubbed, one per finding). The engine and the plugin work the same either way;
  there is no telemetry.
- New tool `tools/vita-scrub-log.py`: a copy of a log that's safe to attach publicly (home paths, console / Steam IDs, addresses, MACs,
  e-mails, account names removed; timings, sizes, clocks and error codes kept); `--check` for a file; tests with a negative control.
- New issue templates: **Device measurement** and **Game port report** (beside **Vita discovery**).
- Knowledge entries gain a **Source** line (maintainers / community, reproduced or not), so community findings never mix silently with
  maintainer-verified ones.

## 0.4.0 -- the engine, released early
- The Shepherd engine's first public release (separate source tree, MIT): Mono (.NET 8) fork for the Vita, Unity internal calls in C#,
  vitaGL renderer, Unity-exact 2D physics on Box2D, FMOD-compatible audio, Vita host + launcher, Mac-side tools, vlx off-device harness.
  Exported from the private port with gates: no private paths, binaries or game file types, no derived (decompiled) content, no FMOD
  bank key; 24 of 25 C# projects build from the clean export.
- New skill `shepherd-engine`: how the engine works, the order that worked, the hard rules, the first-game seams.

## 0.3.0 -- portable tools
- `tools/vita-imports.py`: imports by library from the linker's ELF (pure Python); `--module-load-libs` (0x8002D003, GT-001),
  `--allow-libs`, `--forbid network|kernel|jit|hooks`, `--allow-func`, `--allow-newlib-net`; `module-load-libs.example.txt`.
- `tools/vita-vpk-check.py`: param.sfo fields and file list; required files, TITLE_ID, ATTRIBUTE2, forbidden types, size, macOS leftovers.
- `tools/vita-runlog.py`: `stats` / `add` / `show` / `compare` over `SM` log lines (or any format via `--spec`); measured clock wins, no
  percentages across clocks, STALE and no-END warnings, no duplicate runs.
- `tools/vita-pull-logs.sh`: read-only log + crash-dump copy from a VitaShell-mounted memory card, with a manifest.
- `tools/c/shepherd_measure.h` + `measure_example.c`: C instrumentation writing the `SM` lines (EXPERIMENTAL until a device run).
- New skill `vita-tools`; the `SM` format in `vita-measure`; "break the checker on purpose" in `vita-check-the-checker`.
- New gotcha GT-014: vitasdk's newlib imports SceNet in every program (found by the import checker on its own example).
- Fixed: the `vita-gotchas` skill's item 13 named the wrong entry.
- `tests/test_tools.py`: 19 tests with negative controls, synthetic fixtures (no binaries in the repo), optional host-C and vitasdk runs;
  12 planted bugs all caught.

## 0.2.0 -- the idea catalog
- `vita-knowledge/catalog/`: 343 labelled ideas in 12 categories -- runtime / JIT (RT), memory (MEM), engine (ENG), fidelity (FID),
  power and clocks (PWR), loading (LOAD), GPU (GPU), UI (UI), animation (ANIM), multicore (CORE), world streaming (WORLD) and dropped
  ideas with reasons (DROP). Each row: status, whether output stays exact, source or prior art.
- New skill `optimization-patterns`: 28 platform-neutral patterns with when-useful / when-harmful / how-to-measure, linked to the Vita
  catalog where applied.
- `vita-knowledge` index covers the catalog; PARKED status added.

## 0.1.0 -- first release (knowledge only)
- Skills: vita-hardware, vita-gotchas, vita-measure, vita-check-the-checker, vita-port-process, vita-knowledge, vita-record-discovery.
- Knowledge base: 12 hardware facts (VH), 13 gotchas (GT), 12 tricks (TR), 8 failed experiments (FA), 6 experimental items (EX).
- Contribution template and review rules. MIT licence.
