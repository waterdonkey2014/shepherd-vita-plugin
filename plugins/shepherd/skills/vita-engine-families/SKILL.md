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
Entries move in from the maintainers' private notes in batches (about 680 notes from 14 ports, 2026-11). A family with "(batch pending)"
has notes waiting to be rewritten game-neutral; until then, the general entries apply.

| Family | Asset systems / versions seen | Entries |
|---|---|---|
| Any engine | Vita3K bench, vitaGL, GXM, device facts | BN-001..BN-010; VH, GT, TR, FA, EX entries without a runtime line |
| Unity (Mono) | 4.5, 5.3, 2017.4, 2019.4 / 2021.3 player data; Mono IL in `Managed/` | the Shepherd engine itself (`shepherd-engine` skill); catalog RT / MEM / ENG / FID rows; older Unity versions (batch pending) |
| Unity (IL2CPP) | 2019.4, 2021.3 (+ Burst); no IL, native `GameAssembly` | (batch pending): serializer layouts, code rebuild route, PhysX 4.1 |
| Unreal 4 | 4.25 cooked pak (`.uasset` / `.uexp`), 4.27 IoStore (`.utoc` / `.ucas`) | (batch pending): static / skeletal mesh layouts, packed normals, textures, BuiltData lighting, GAS stats |
| Source 2 | `.vpk` + compiled resources (`_c`), read with ValveResourceFormat (MIT) | BN-009, BN-010; (batch pending): glTF export, shared vertex buffers, baked poses, matcap |
| Respawn (Source-derived) | rpak, Squirrel 3 scripts, PE DLLs | BN-009; (batch pending): script VM bring-up, dead-code map, PVS bake |
| Frostbite | EBX / RES / chunks | (batch pending) |
| Autodesk Stingray / Bitsquid | bundle archives | (batch pending) |
| Flash (ActionScript 3) | SWF on RuffleVita | entries marked "Runtime: Flash" in `vita-knowledge` |
| Native recompilation | 32-bit x86 PE (2000s PC games) | (batch pending): lifting, D3D-era draw rules (e.g. back-face culling) |
