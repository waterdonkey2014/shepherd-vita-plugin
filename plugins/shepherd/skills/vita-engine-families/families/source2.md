# Source 2

Imported 2026-11-28 from the maintainers' notes across 14 ports, game-neutral, lightly edited. Statuses say where a result was seen
(real Vita / Vita3K / Mac / reading files); nothing since 2026-11-25 ran on a real Vita (the test unit was offline). Entries may
overlap; prefer the numbered VH / GT / TR / FA / EX / BN entries in `vita-knowledge` where both exist.

### S2-001 -- Source 2 content is open-tool-readable data, so a port reuses the data and reimplements the engine
- Status: VERIFIED (reading files). Asset system: Source 2
- Finding: Source 2 ships content as data in VPK v2 archives: compiled resources (`*_c`) for models, textures, worlds, visibility, world-nodes, entities and navigation; unit/config as KV3 text; UI as a Panorama (HTML/CSS-like) layer. Open tools read all of it. The engine itself is native code with no source, so the Vita path is a data-driven reimplementation (own engine + converted data), not running the binary.
- Evidence: reading files with an open Source 2 reader (ValveResourceFormat / Source2Viewer CLI).
- Limits: format detail drifts between Source 2 titles/patches; confirm per build.

### S2-002 -- Source 2 compiled maps ship reusable baked lighting, visibility and navigation
- Status: VERIFIED (reading files). Asset system: Source 2
- Finding: A compiled Source 2 map carries its own baked lightmaps + light probes + cubemaps, readable visibility data, and navigation data (walk mesh + flow + 3D nav volume). A Vita port can REUSE these (bake nothing, cull with the shipped visibility, path on the shipped nav) instead of recomputing on-device.
- Evidence: reading two compiled maps; lightmaps/, probe volumes, visibility and nav resources all present.
- Limits: lightmap atlases are large (hundreds of MB raw) and need downsizing/recompression for the Vita.

### S2-003 -- Source 2 maps can ship pre-cut streaming cells
- Status: VERIFIED (reading files). Asset system: Source 2
- Finding: Larger Source 2 maps are pre-divided into entity-lump streaming cells -- ready-made chunk boundaries a streaming renderer can load/unload along the camera path, no custom cutting needed.
- Evidence: reading one large compiled map; multiple entity-lump cells present.
- Limits: cell size is tuned for PC memory; the Vita may want finer chunks.

### S2-004 -- Source 2 unit/ability stats are text config; ability effects are overwhelmingly particles
- Status: VERIFIED (reading files). Asset system: Source 2
- Finding: Unit and ability numbers live in text KV3/`.vdata` config (one file can bind every unit to its model and flags) -- portable to a native engine as plain data, no script VM. Ability visual effects are almost entirely particle systems rather than meshes, so a particle pipeline dominates the effects budget on the Vita (flipbook/GPU-particle LODs matter more than mesh effects).
- Evidence: reading the unit config + an effects-type census (particles vs meshes ~ 99:1 by count).
- Limits: ratio is for one title; other Source 2 games differ.

### S2-005 -- Source 2 "look" is map-baked, not a user graphics setting; FOV is an engine-fixed default
- Status: VERIFIED (reading files). Asset system: Source 2
- Finding: The colour grade (tonemap/LUT) and post/fog are baked into the map (post-process volumes), not a per-user toggle; camera FOV is a compiled convar default with no user setting. A port should bake the look from the map and apply the grade as a per-material shader lookup (one op), not a full-screen pass, and match the fixed FOV. The user's own video config still gives the intended AA/shadow/bloom quality levels.
- Evidence: reading a map's post-process volume + the user's `video.txt`; no FOV key exists.
- Limits: per-map grade means per-map LUTs to carry.

### S2-006 -- Source 2 content is VPK v2; a compact own-reader replaces a third-party lib
- Status: VERIFIED (reading files). Asset system: Source 2
- Finding: Source 2 packs content in VPK v2 archives -- a small `_dir.vpk` holds the directory tree (extension -> path -> filename; each entry = crc + preload-bytes + archive-index + offset + length), with small files inline (archive index 0x7fff) and the bulk in numbered `_NNN.vpk` archives. A ~100-line reader covers it; the converter needs no third-party VPK library.
- Evidence: our own reader parsed a title's main pack (reading files, Mac).
- Limits: resource-level (`*_c`) parsing is separate; this is just the container.

