# Respawn's Source-derived engine (r2: rpak, Squirrel 3)

Imported 2026-11-28 from the maintainers' notes across 14 ports, game-neutral, lightly edited. Statuses say where a result was seen
(real Vita / Vita3K / Mac / reading files); nothing since 2026-11-25 ran on a real Vita (the test unit was offline). Entries may
overlap; prefer the numbered VH / GT / TR / FA / EX / BN entries in `vita-knowledge` where both exist.

### R2-001 -- The engine's VPKs use LZHAM Alpha8, not LZHAM 1.0
- Status: VERIFIED (reproducible check on files). Asset system: Respawn (Source-derived)
- Finding: Respawn VPK 2.3 data chunks (up to 1 MiB each) are LZHAM streams from the old Alpha8 codec (dictionary 2^20). The LZHAM 1.0 decoder "succeeds" on them but returns 0 bytes, so a 1.0-only reader looks broken in a confusing way. The MIT Alpha8 decoder (decoder half only) reads every chunk; each file's CRC32 in the directory checks the result. A chunk whose stored size equals its unpacked size is raw.
- Evidence: reading files on the Mac: LZHAM 1.0 status SUCCESS with 0 output for every dictionary size 15-26; Alpha8 matches the CRC32 of every script file in the game and of every file in one map pack; a corrupted chunk is rejected (negative control).
- Limits: checked on the r2 generation; newer Respawn titles may differ.

### R2-002 -- Respawn VPK directories carry old duplicate entries that share data
- Status: VERIFIED (reading files). Asset system: Respawn (Source-derived)
- Finding: each map pack's directory also lists old build-path copies of the same files (paths under depot/...); they point at the same archive chunks. Summing entry sizes overstates the pack several times over; dedupe chunks by (archive index, offset) and skip the depot/ copies.
- Evidence: reading files: summed entries ~3.3x the real on-disk size until deduped.
- Limits: none known.

### R2-003 -- The engine's gameplay scripts ship as plain-text Squirrel source
- Status: VERIFIED (reading files). Asset system: Respawn (Source-derived)
- Finding: the script layer (weapons, game modes, mission flow, menus) ships as Squirrel source text (.nut / .gnut) inside the VPKs, only LZHAM-compressed. No decompiling is needed for that layer; a port needs a VM for the engine's Squirrel dialect plus the native functions the scripts call.
- Evidence: reading files: every script file decodes to 100 % printable text with a matching CRC32.
- Limits: the natives the scripts call are compiled code and still have to be rebuilt.

### R2-004 -- The engine's HUD / menus are compiled native code, not data
- Status: VERIFIED (reading files). Asset system: Respawn (Source-derived)
- Finding: the UI system ships as native DLLs next to the asset packs (several versioned copies), with exported functions rather than data files. A port has to rewrite the screens it needs (or decompile them); there is no UI data format to convert.
- Evidence: reading files: PE headers, exports, unwind tables of those DLLs.
- Limits: r2 generation.

### R2-005 -- RPak v7 layout and what the Vita needs from it
- Status: VERIFIED (reading files). Asset system: Respawn (Source-derived)
- Finding: an RPak v7 file is a 0x58-byte header, then (in order) streaming-pack paths, 16-byte slab headers, 12-byte page headers, 8-byte pointers, 72-byte asset records, 8-byte uses, 4-byte dependents, external refs, then the pages back to back. Header flag 0x100 = "RTech" compression. Textures (asset version 8, 56-byte head) keep their smallest mips in the pack, smallest first, each aligned to 16 bytes; the big mips live in separate streaming packs. Materials (version 12) hold a texture GUID array: slot 0 colour, 1 normal, 2 gloss, 3 specular, 11 AO. For Vita-sized textures (<= 256-512 px) the streaming packs are not needed at all. DLC map packs exist only as numbered versions: the one with patch index 0 is the base, later ones are patch edit streams.
- Evidence: reading files: the tables and pages add up to the decoded size exactly; names present on every texture and material.
- Limits: patch packs not read yet.

### R2-006 -- BC7 colour textures must be re-encoded for the Vita; BC1 can be kept byte-for-byte
- Status: EXPERIMENTAL (Mac / Vita3K). Asset system: any (seen with Respawn packs)
- Finding: the Vita's GPU samples DXT1 / DXT5 (BC1 / BC3) natively but not BC7. Keep BC1 data unchanged; decode BC7 (Pillow's "bcn" decoder handles BC7) and re-encode to DXT1 (opaque) or DXT5 (alpha). A ~100-line numpy range-fit encoder along each block's principal axis was good enough for a first pass.
- Evidence: Mac: re-encoded textures differ from the originals by ~0.01 mean per channel over a whole frame; Vita3K: DXT uploads behaved where raw RGBA8 uploads did not (see the Vita3K gotchas).
- Limits: quality vs a real encoder not measured; normal maps (BC5) need another plan.

### R2-007 -- rBSP v37: what a static-world render needs
- Status: VERIFIED (reading files) for the layout; the lightmap brightness formula is still a guess (x2) until a real-game comparison.. Asset system: Respawn (Source-derived)
- Finding: most lumps live in external, headerless files (<map>.bsp.<lump hex>.bsp_lump). Meshes (28 bytes) -> material sorts (vertex offset + lightmap page) -> one of several vertex lumps chosen by mesh flags; the bump-lit vertex is 44 bytes (position index, normal index, uv, colour, two uv pairs for the lightmap, tangent ints), and 16-bit mesh indices are relative to the material sort's vertex offset. Lightmap pages are 8 bytes per texel: the top half is the light colour (RGBA8, alpha constant per surface chart), the bottom half the light direction for bump mapping. Spawn points live in a separate <map>_spawn.ent text file, fog and sky in <map>_env.ent. The game-lump id is stored byte-reversed; its offsets are absolute in the .bsp (subtract the lump's header offset for the external file).
- Evidence: reading files + a Mac render of a whole map that lines up; every struct lump divides into whole records, every index in range.
- Limits: r2 generation (rBSP v37).

### R2-008 -- Static props: model v53 with embedded mesh data, and the LOD fixup trap
- Status: VERIFIED (reading files) / EXPERIMENTAL (render). Asset system: Respawn (Source-derived)
- Finding: static props are 64-byte records in the game lump (prop list v13). Their models are studio header v53 (716 bytes) with the VTX (v7) and VVD (v4) data embedded; the header holds their offsets at bytes 428 / 432 and sizes at 444 / 448. VVD vertices are 48 bytes (3 bone weights, 3 bone ids, a count, then position, normal, uv). Trap: with LOD fixups, a mesh's first vertex at LOD > 0 is NOT the LOD-0 offset; it is the running sum of the earlier meshes' per-LOD vertex counts (each mesh record carries numLODVertexes[8]). The VTX LOD switch points read sensibly as feet.
- Evidence: reading files: every model of one map loads at every LOD after the fix ("index out of range" on LOD > 0 before); the Mac render of the props is right.
- Limits: body parts beyond the first model per part not handled.

### R2-009 -- The light-probe lump is L1 spherical harmonics, not an ambient cube
- Status: EXPERIMENTAL (axis mapping and brightness scale chosen by eye; no real-game comparison yet). Asset system: Respawn (Source-derived)
- Finding: each 48-byte probe starts with 12 signed 16-bit values: per colour channel three linear terms and one constant term (the constant is never negative across a whole map). Static props index probes through a list parallel to the prop list. Evaluating light = max(0, dc + dot(linear, n)) per vertex lights props cheaply. The axis order of the linear terms was found empirically by comparing sunlit probes with the map's sun direction (cos 0.96): world x = term 1, y = term 0, z = -term 2.
- Evidence: reading files (statistics over every probe of one map) + Mac render.
- Limits: re-check the axis mapping on another map before relying on it.

### R2-010 -- The 3D sky is a vista prop at the sky camera
- Status: EXPERIMENTAL (Mac). Asset system: Respawn (Source-derived)
- Finding: the sky is a model placed exactly at the sky_camera entity, drawn first from (sky origin + camera position / skyscale) with that prop's own rotation, then the depth buffer is cleared. Its texture's alpha is not coverage: alpha-testing it erases the whole sky. The vista texture can be stored at full size in the pack (thousands of pixels); cap it for the Vita.
- Evidence: Mac render.
- Limits: one map checked.

### R2-011 -- The engine's height fog maps to a cheap per-vertex fog
- Status: EXPERIMENTAL (Mac; the directional fog colour term is not done). Asset system: Respawn (Source-derived)
- Finding: the fog controller entity gives colour, max density, a half-distance at a bottom height and another at a top height, and a distance offset. fog = maxDensity x (1 - 2^(-(distance - offset) / halfDistance(z))), with the half-distance blended by height, computed per vertex.
- Evidence: Mac render.
- Limits: no real-game comparison yet.

### R2-012 -- What a Respawn r2 PC install holds, and what a Vita build skips
- Status: VERIFIED (reading files). Asset system: Respawn (Source-derived)
- Finding: the launcher exe is DRM-wrapped (an encrypted code section plus an extra section); the game DLLs and all data are not encrypted, only compressed (VPK LZHAM, RPak RTech). MSVC RTTI class names are present (no symbols). The engine reserves hundreds of MB of zero-filled static pools (.data virtual size) that a Vita build must resize. Audio is Miles 10 banks / streams; video is Bink 2, for which there is no open decoder. About 85 % of an install is streamed high-resolution texture mips the Vita never needs.
- Evidence: reading files (PE headers and section entropy, file headers).
- Limits: r2 generation.

### R2-013 -- Player settings / tunables are often a static schema table in the binary, with defaults
- Status: VERIFIED (Mac). Asset system: Respawn (Source-derived); likely any data-driven engine
- Finding: the per-class settings keys (hundreds of them) sit in .data as fixed-size records {name*, default string*, help*, type, struct offset, ...}; find the one pointer to a known key name and walk the table both ways. It gives the struct offsets the decompiled code reads AND the engine defaults that the settings files never write (often the numbers that matter). Same story for console variables: their static initialisers give name, default and the object the code reads through.
- Evidence: Mac; the walk stops on the first record that fails the shape test; offsets match the decompiled accessors.

### R2-014 -- Reference runs: when movement runs per client frame, log on the client, every frame
- Status: THEORETICAL (the run did not happen yet: see the next entry). Asset system: Respawn (Source-derived); any engine with per-frame usercmds
- Finding: the campaign server ticked at 20 Hz while player movement ran once per client command (per frame, each with its own frame time). A server-side per-tick log would merge several moves; a client script logging every frame (position, velocity, angles, state flags, held buttons, input axes, frame time) and driving a fixed input timeline itself gives a replayable reference.
- Evidence: reading the engine's tick convars and the movement entry (frame time taken from the command).

### R2-015 -- Streamed texture levels: complete every mip chain to 1x1 after capping
- Status: VERIFIED. Asset system: Respawn r2 rpak / starpak (any engine with streamed mips)
- Finding: when the largest levels come from a streaming file, some textures have only one or two stored levels (a sky backdrop with a single large level, decals stopping at 32x32). Capping to a size then keeps a lone level with no mips. Rebuild the missing small levels by halving the smallest kept one (or re-encode the whole chain when the encoder lacks the source's format, e.g. 1-bit-alpha DXT1 -> DXT5). Streamed levels sit below any "optional" largest levels in the level numbering.
- Evidence: the converter's chain report and the viewer's "mip chain stops at" warning, before / after.

### R2-016 -- Check the keyboard-only assists on every jump path
- Status: VERIFIED (decomp + sim); real game pending. Asset system: Respawn r2 movement (Source-lineage)
- Finding: an assist keyed on "time since the last jump" (keyboard keys steer a jump for half a second) also fires after wall jumps, because the jump time is written on the shared exit of the jump function; with keys held toward the wall, the wall jump is bent back into it. Test jumps with and without keys held.
- Evidence: decompiled jump function's common exit; sim trace.

### R2-017 -- Bake visibility from floor-based samples, not a 3D lattice
- Status: VERIFIED (Mac); VITA3K: runs at ~60 fps, picture not yet captured. Asset system: any 3D map (here a Respawn rBSP level), baked on the Mac, used on vitaGL
- Finding: a plain 3D sample lattice (256 units) put no point inside a narrow corridor (its levels fell in the floor and above the ceiling), so nothing got baked there. Sampling instead from walkable floors -- found by tracing down every 128-unit column (stacked floors too), flooded from the player's start over walk / jump / wallrun heights with collision traces -- puts samples where cameras actually are (eye height above every floor, jump height thinner). From each: six cube faces with an ID colour per draw unit (alpha-tested like the real draw), occlusion queries for decals / translucents. Cell set = union of the samples in it and its 26 neighbours; identical sets shared. One sample per 256-unit column missed a far object seen through a corridor's end; every 128-unit floor fixed that frame.
- Evidence: Mac, drawn with vs without: one route 14/14 frames identical, another 13/22 identical and the rest 1-13 px of 522k; per-frame vertex data in the start corridor 24 -> 12 MB (low), 38 -> 20 MB (high); 47,961 samples, 51 min, 14.9 MB file.
- Limits: sampled, so not provably conservative (1-13 px slivers remain); the file wants compression (thousands of distinct bitsets); cameras outside baked cells draw everything.

