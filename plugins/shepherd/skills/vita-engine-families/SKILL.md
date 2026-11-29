---
name: vita-engine-families
description: Look up Vita porting knowledge by the ENGINE and ASSET SYSTEM a game uses (Unity Mono / IL2CPP by version, Unreal 4 pak / IoStore, Source 2 compiled resources, Frostbite, Respawn's Source-derived engine, Autodesk Stingray / Bitsquid, Flash, native x86 recompilation). Use it when starting a port, a new asset type, or when stuck: if another port already worked out the same asset system, its entries (VH / GT / TR / FA / EX / BN and catalog rows) are listed here by engine + version + asset subject.
---

# Engine families: find what other ports learned about the same asset system

Every Shepherd entry carries an engine / asset-system label (for example "Unreal 4.25, cooked pak", "Unity 5.3 (Mono), serialized files",
"Source 2, compiled resources"). Games that share an asset system share most of the work: how its meshes, textures, shaders, animations,
audio, levels and code are stored, what reads them, and what the Vita needs instead. This page indexes entries that way.

## How to use it
1. Identify your game's engine, version and container format from its own files (for Unity: `globalgamemanagers` / the data folder's
   version string and whether there is a `Managed/` folder (Mono) or `GameAssembly` (IL2CPP); for Unreal: the pak or `.utoc/.ucas`
   (IoStore) files and the engine version; for Source 2: `.vpk` + compiled `_c` resources).
2. Find your family below, then the asset subject (meshes, textures, shaders, animation, audio, levels / scenes, code / scripts, packaging,
   encryption facts). Read the listed entries in `vita-knowledge`.
3. A same-family entry is a strong lead, not proof: versions differ. Check the entry's Limits line against your files.
4. Record what you learn (worked or not) with the same label, so the next port on that asset system finds it.

## What these entries contain, and what they never contain
- **In:** the engine, its version and the asset format by name; the technique; the numbers needed to use it; open-source tools by name
  and licence; where it was tested (real Vita / Vita3K / Mac / reading files) and its status.
- **Never in:** game titles, studio names, level / character / weapon names, counts that identify one game's content, anything extracted
  or converted from a game, keys or how a key was obtained, decryption steps, private paths. Some engines are used by a single studio; the
  engine name is public knowledge and is the minimum needed for the cross-reference, so it stays.

## Families
Imported 2026-11-28 from the maintainers' notes across 14 ports (about 470 entries), game-neutral. Read the family file for your engine,
then the `Any engine` file, then the numbered entries in `vita-knowledge` (BN-001..BN-010 for the Mac + Vita3K bench).

| Family | File | IDs | Entries |
|---|---|---|---|
| Any engine (vitaGL, GXM, Vita3K, tooling, audio middleware, process) | `${CLAUDE_PLUGIN_ROOT}/skills/vita-engine-families/families/any.md` | ANY-### | 176 |
| Unity (Mono and IL2CPP, 4.x to 2021.3) | `${CLAUDE_PLUGIN_ROOT}/skills/vita-engine-families/families/unity.md` | UNI-### | 174 |
| Unreal Engine 4 (cooked pak, IoStore) | `${CLAUDE_PLUGIN_ROOT}/skills/vita-engine-families/families/unreal.md` | UE-### | 51 |
| Source 2 (compiled resources) | `${CLAUDE_PLUGIN_ROOT}/skills/vita-engine-families/families/source2.md` | S2-### | 6 |
| Respawn's Source-derived engine (rpak, Squirrel 3) | `${CLAUDE_PLUGIN_ROOT}/skills/vita-engine-families/families/respawn-r2.md` | R2-### | 17 |
| Frostbite (EBX / RES / chunks) | `${CLAUDE_PLUGIN_ROOT}/skills/vita-engine-families/families/frostbite.md` | FB-### | 21 |
| Autodesk Stingray / Bitsquid (bundles) | `${CLAUDE_PLUGIN_ROOT}/skills/vita-engine-families/families/stingray.md` | STG-### | 5 |
| Flash (AS3 on RuffleVita) | `${CLAUDE_PLUGIN_ROOT}/skills/vita-engine-families/families/flash.md` | FL-### | 15 |
| Native recompilation of 32-bit x86 PC games | `${CLAUDE_PLUGIN_ROOT}/skills/vita-engine-families/families/native-x86.md` | X86-### | 2 |
