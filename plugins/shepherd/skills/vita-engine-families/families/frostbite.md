# Frostbite

Imported 2026-11-28 from the maintainers' notes across 14 ports, game-neutral, lightly edited. Statuses say where a result was seen
(real Vita / Vita3K / Mac / reading files); nothing since 2026-11-25 ran on a real Vita (the test unit was offline). Entries may
overlap; prefer the numbered VH / GT / TR / FA / EX / BN entries in `vita-knowledge` where both exist.

### FB-001 -- Frostbite CAS blocks can be plain ZStd: no Oodle, no Windows DLL
- Status: VERIFIED (reading files). Asset system: Frostbite
- Finding: CAS blocks are framed as: big-endian decompressed size, little-endian ushort type, big-endian compressed size. Type `0x0F70` is a standard ZStd frame with no dictionary, and `0x00` is raw. Python 3.14's built-in `compression.zstd` reads it on a Mac with nothing Windows-only. Check for an Oodle DLL in the install first: if there is none, the data is ZStd or raw.
- Evidence: reading files; every block met decompressed.
- Limits: other Frostbite titles and versions use Oodle, or ZStd with a dictionary. Check per title.

### FB-002 -- Frostbite: bundle chunk ids are big-endian, manifest chunk ids little-endian
- Status: VERIFIED (reading files). Asset system: Frostbite
- Finding: Chunk GUIDs listed inside binary bundles are stored big-endian, while the manifest's chunk list stores them little-endian. Reading both the same way means no bundle chunk ever matches, so lower-LOD geometry and level chunks look "missing".
- Evidence: reading files. It cost one run (a character's lowest LODs seemed absent) and also broke an earlier level-chunk map. Fixed by reading bundle chunk ids as `uuid.UUID(bytes=...)`.
- Limits: seen in one title's manifest layout.

### FB-003 -- Frostbite: bundle names exist only as hashes; recover them from the network-registry asset
- Status: VERIFIED (reading files). Asset system: Frostbite
- Finding: The manifest stores bundle names only as hashes, and plain FNV-1 of the candidate name did not match. Each bundle carries a `<name>_networkregistry_<platform>` EBX, which gives a readable name for each bundle.
- Evidence: reading files; every level bundle got named this way.
- Limits: the hash function itself is still unknown; only bundles that have a network registry get names.

### FB-004 -- Hashed names (outputs, events, types): decode with a vocabulary, two-word meet-in-the-middle, and case variants
- Status: VERIFIED (reading files). Asset system: any (seen on Frostbite djb2)
- Finding: Event and output names in logic graphs are stored as djb2 hashes, just like type names. Hashing every type and field name already read, plus every two-word combination, in three casings (as is, lower, camelCase) decoded about two thirds of the unknown output hashes. Tracing each output to the field it feeds explained about 80%. Event names decode the same way (`In`, `Out`, `Detonate`, `OnCollision`, `OnSleep` ...).
- Evidence: reading files; the decode rate was measured over all outputs met.
- Limits: names made of three or more words, or never seen anywhere else, stay unknown.

### FB-005 -- Data-driven gameplay: the numbers are often NOT in the obvious asset
- Status: VERIFIED (reading files). Asset system: Frostbite (likely any data-driven engine)
- Finding:  - A weapon's numbers come from a chain of typed assets (blueprint -> weapon data -> firing data -> projectile, plus sway and heat). - Attachments are modifier entries keyed by an unlock GUID. A modifier field of `-1` means "unchanged", and multiplier fields multiply. - Some weapons have zero damage in their own data: the effect is applied by logic or by "affector" assets reached through the abilities or the class kit. - Some unlock ids exist in no file: a byte search of every typed asset finds them only where they are used. They are made at runtime, so only a capture from the running game settles them.
- Evidence: reading files. A byte search of all EBX; modifiers checked by hand against the raw data on two weapons.
- Limits: timing fields whose meaning is read only from their names need a capture from the running game.

### FB-006 -- Frostbite MeshSet: section stride differs per title; find it with a stride scan
- Status: VERIFIED (reading files). Asset system: Frostbite
- Finding: The community tool's constants imply 304-byte mesh sections for this title, which gives garbage (e.g. 1065353216 = float 1.0 read as a count). An empirical stride scan found 352 bytes: body, hands and shadow sections line up. The trick: try strides and keep the one where known fields (counts, offsets, float markers) make sense across many files.
- Evidence: reading files; validated on 40 random character meshes.
- Limits: the value is per title / engine version. Re-scan for each game.

### FB-007 -- Frostbite skinned vertex data: formats, procedural bones, and no frame conversion to glTF
- Status: VERIFIED (reading files; checked by import into Blender). Asset system: Frostbite
- Finding:  - Vertex element formats: Half3 = 7, Half4 = 8, Half2 = 6, Half = 5, UByte4N = 13 (weights), UShort4 = 23 (bone indices). - Usages: Pos 1, BoneIndices 2 / 3, BoneWeights 4 / 5, Normal 6, Tangent 7, BinormalSign 9, TexCoord0 33. - Index buffer format 33 = 16-bit. - The section's vertex declaration sits at +84: 16 x usage / format / offset / stream, with the element count at +180. - Bone indices are rig indices. The `0x8000` flag (and ids past the rig) means one of the mesh's procedural bones, listed in its typed asset. Their `Pose` is the local transform and `LocalPose` the model one; chained, they match the rig to 3e-6. - The frame is already glTF's (Y up, faces +Z, counter-clockwise winding), so no conversion is needed.
- Evidence: reading files + Mac. Unit normals, weights sum to 1, UVs in 0..1, Blender imports and poses the result cleanly, and gltfpack reads it.
- Limits: one title; the offsets are per version. Stride 40 at most LODs, 52 at LOD0 (8 bones per vertex).

### FB-008 -- Modern AAA characters ship a full LOD chain: a 4k-triangle level is already there
- Status: VERIFIED (reading files) for the counts; THEORETICAL for the Vita budget. Asset system: Frostbite (2017 era); likely common in AAA engines
- Finding:  - Characters ship about 6 LOD levels, each about half the one before. The fourth level (~4k triangles) suits the nearest soldiers on the Vita, the fifth and sixth (~1-2k) suit middle distance. So no LOD building is needed. - Skeletons are ~250 bones (face, fingers, helpers): fold them to ~20-70. - Textures are 2048 px, block-compressed at ~1 byte per pixel: plan a 10-50x shrink to one baked atlas.
- Evidence: reading files (median over all character meshes). The Vita fit is reasoned.
- Limits: outliers with far more triangles exist (furry or caped characters).

### FB-009 -- Unknown texture format ids: decode and match the header's mip-0 size
- Status: VERIFIED (reading files). Asset system: any (seen on Frostbite)
- Finding: When an engine's texture format ids are unknown, decode mip 0 with each plausible block codec (BC7, then BC3 / BC5 for ~1 byte per pixel) and keep the one whose output size equals the header's mip-0 byte count and gives a sane image. In this title ids 66 and 67 are both BC7, with the whole mip chain in one chunk, mip 0 first. Normal maps store only X / Y (blue empty; rebuild Z).
- Evidence: reading files + Mac (texture2ddecoder): all 12 textures of one character decode, and every size matches.
- Limits: the format id numbering is per title.

### FB-010 -- Frostbite levels: static mesh placements may live ONLY in the Havok collision data
- Status: VERIFIED (reading files). Asset system: Frostbite (Havok physics)
- Finding: Most instances of a level's cooked static-model group have no transform in the typed data. Their placement is stored only in the group's Havok data: the `hknpStaticCompoundShape` instance array, 128 bytes per instance (4x4 transform, scale, a tag whose low 16 bits are the instance's first physics part index), in the group's member order. So the map bake needs the collision file before it needs collision.
- Evidence: reading files. Every instance matched exactly (100% in all three groups of one level).
- Limits: one level checked; rotations are in the same records but only translation and scale were read so far.

### FB-011 -- Frostbite collision = a Havok 2013 "np" binary packfile behind a small Frostbite prefix
- Status: OBSERVED (reading files; shapes not decoded yet). Asset system: Frostbite (Havok)
- Finding: A Frostbite prefix (part count, a table) precedes a standard Havok binary packfile: magic `57E0E057 10C0C010`, file version 11, `hk_2013.3.0-r1`, 4-byte pointers, little endian. The classes are `hknpStaticCompoundShape`, `hknpCompressedMeshShape`, `hknpConvexPolytopeShape`, sphere and capsule (the 2013 "np" family, not the older `hkp`). Estimated effort: a packfile reader (sections + fixups) ~1 day, convex polytopes ~1 day, compressed meshes ~2-4 days. Fallback for a port: simplified collision built from the render meshes.
- Evidence: reading files (headers and class names).
- Limits: check the licence of any community packfile reader before reading it.

### FB-012 -- Frostbite lighting: lightmaps are ordinary textures; the Enlighten runtime data is not worth decoding
- Status: OBSERVED (reading files). Asset system: Frostbite (Flux + Enlighten)
- Finding: A level carries two kinds of lighting data. - The static "Flux" bake: lightmaps as ordinary textures, ~1 byte per pixel (static irradiance, direction R / G / B, sky visibility), plus a records blob that likely maps atlas rectangles to instances. - An Enlighten runtime database (Geomerics' own binary, no public decoder) for dynamic bounce. - Also present: reflection-cube volumes, light-probe volumes and a distant-shadow-cache texture. For a port, read the lightmaps as the reference look and bake your own lighting. Don't decode Enlighten.
- Evidence: reading files (asset types, headers, sizes). The atlas-to-instance mapping is not read yet (~1-3 days, estimated).
- Limits: one level checked.

### FB-013 -- Frostbite ships no precomputed visibility: only runtime occluders
- Status: VERIFIED (reading files) for one level. Asset system: Frostbite
- Finding: Levels carry no portal, cell, zone or PVS data. Frostbite culls at runtime with occluders: plane and volume entities in an `occluders` layer, plus low-poly occluder meshes (an AABB header, then vertex data). A Vita port must bake its own PVS or portals offline. The designers' occluder planes mark where the big blockers are (doorways, walls) and make good hints for the cell split.
- Evidence: reading files. None of the level's res types or entity types is visibility data.
- Limits: other titles may differ.

### FB-014 -- Frostbite levels: one subworld per game mode, each with its own kits, characters and audio
- Status: VERIFIED (reading files) for one level. Asset system: Frostbite
- Finding:  - A level's `GameModes` subworld picks one mode subworld through inclusion settings, and each mode's bundle carries its own kits, characters, voice and music. A port can load only the chosen mode's subworld. - `WorldSizeXZ` in the level data is the engine grid, not the play area. Take the play area from the union of the mode shapes (combat areas, capture areas, spawn finders).
- Evidence: reading files.
- Limits: one level checked.

### FB-015 -- A level bundle can carry only the tail of a texture's mip chain
- Status: VERIFIED. Asset system: Frostbite
- Finding: a level's bundle may hold only the small end of a texture's mip chain under the same chunk id as the full texture. The full chain sits in the manifest's copy of that chunk, so read the manifest copy first, or most maps come out at a quarter size.
- Evidence: reading files on the Mac; textures decoded at full size from the manifest copy, at 1/4 size from the bundle copy.
- Limits: seen in one level's bundles; other titles may lay chunks out differently.

### FB-016 -- A material's default textures can be found without knowing its shader-block layout
- Status: VERIFIED. Asset system: Frostbite
- Finding: scan a material's compiled shader-block resources for the 16-byte guids of known texture assets; every hit is a texture the material uses by default. No need to decode the block layout first.
- Evidence: reading files on the Mac; the textured viewer matches the expected surfaces on spot checks.
- Limits: tells you WHICH textures, not which slot (colour / normal / mask): pick the slot by parameter name or texture format.

### FB-017 -- Lightmap atlas placement lives in the Enlighten data, not the Flux data
- Status: OBSERVED. Asset system: Frostbite
- Finding: which object sits where in a level's lightmap atlas is stored in the Enlighten database (a table of rectangles, one per lit object). The Flux file holds spherical-harmonics light probes. The per-object id in the rectangle table is a 32-bit hash that was not reproduced, so the rectangles can't yet be tied to placed objects.
- Evidence: reading files on the Mac; atlas (HDR irradiance + light direction + AO) and rectangle table read, ids unresolved.
- Limits: one title; the hash input is unknown.

### FB-018 -- Matching lightmap rectangles to objects by shape or density
- Status: FAILED. Asset system: Frostbite (the idea applies to any engine with instanced, separately lightmapped copies)
- Finding: as a shortcut to the missing id hash, rectangles were matched to objects by chart shape, texel density and seam continuity. None of them separates the candidates: a mesh placed many times gives many identical-looking rectangles.
- Evidence: Mac; no test set the copies apart.
- Limits: content matching (comparing the lit result against the scene) is still untried.

### FB-019 -- Three small reference-viewer gotchas
- Status: OBSERVED. Asset system: any (Mac reference viewer); the second and third: Frostbite
- Finding: (1) a hidden browser pane throttles its frame rate, so measure with a GPU timer query, not fps; (2) a mesh section can be listed under several draw categories: take the first; (3) terrain-blended colour maps and colour maps on the second UV set come out wrong if the first texture found is used: pick by parameter name.
- Evidence: Mac.
- Limits: (2) and (3) seen in one title.

### FB-020 -- Cloth with no skin weights is attached at runtime; pin it to one bone for a preview
- Status: EXPERIMENTAL. Asset system: Frostbite
- Finding: some cloth meshes ship with no bone data; the game hangs them on the character while it runs (cloth simulation). For an offline preview, pinning the whole cloth to one bone works.
- Evidence: reading files + Mac viewer.
- Limits: a preview only; real motion needs the cloth simulation or baked cloth animation.

### FB-021 -- Small meshes can keep their LOD geometry inline in the mesh file
- Status: EXPERIMENTAL. Asset system: Frostbite
- Finding: besides separate chunks, small meshes can store each LOD's vertex and index data inside the mesh resource itself, so an extractor must handle both places.
- Evidence: reading files on the Mac.
- Limits: which meshes do this varies.

