# Unreal Engine 4 (pak / IoStore)

Imported 2026-11-28 from the maintainers' notes across 14 ports, game-neutral, lightly edited. Statuses say where a result was seen
(real Vita / Vita3K / Mac / reading files); nothing since 2026-11-25 ran on a real Vita (the test unit was offline). Entries may
overlap; prefer the numbered VH / GT / TR / FA / EX / BN entries in `vita-knowledge` where both exist.

### UE-001 -- UE 4.2x pak entries: 2048-byte aligned, name-sorted, and each file's own entry header is in the clear
- Status: EXPERIMENTAL (reading files). Asset system: Unreal 4.x (pak version 9)
- Finding: Without the index, each file still has its inline entry header in the clear right before its data (53 bytes when uncompressed and unencrypted: offset, size, uncompressed size, compression index, SHA1, flags, block size), entries start on 2048-byte boundaries (memory-mapping padding, zero-filled), and files are stored sorted by path. So `Foo.uexp` sits just BEFORE `Foo.umap` (levels) but just AFTER `Foo.uasset` (assets). A forward walk with one fixed alignment drifts on mixed padding; anchoring on the known package-header offsets (magic `C1 83 2A 9E` + legacy version -7) and re-syncing at each recovers every package entry.
- Evidence: reading files. Every package's entry header sat on a 2048 boundary (`(magic - 53) % 2048 == 0`); a fixed-2048 walk tracked 256 of 650 packages then drifted; the anchored walk recovered 650 of 650.
- Limits: pak versions differ (v10/v11 change the index, not the inline headers). Compressed / encrypted entries have longer headers or 16-byte padding. The FAILED part: a fixed-alignment forward walk alone is not reliable.

### UE-002 -- UE 4.25 cooked package header (unversioned): the fields and record sizes
- Status: EXPERIMENTAL (reading files). Asset system: Unreal 4.25 (cooked, unversioned)
- Finding: Cooked packages were saved unversioned (FileVersionUE4 = 0, licensee 0, no custom versions). After the FolderName FString: PackageFlags, NameCount / NameOffset, GatherableText count / offset, ExportCount / ExportOffset, ImportCount / ImportOffset, DependsOffset. An import is 28 bytes (ClassPackage, ClassName, OuterIndex, ObjectName); an export is 104 bytes (ClassIndex, SuperIndex, TemplateIndex, OuterIndex, ObjectName, flags, int64 SerialSize, int64 SerialOffset, ...). The tables chain exactly (Name -> Import -> Export -> Depends), which makes a free self-check. An export's bytes are at `uexp_start + (SerialOffset - TotalHeaderSize)`.
- Evidence: reading files; the chaining held on hundreds of packages, and export classes resolved through the import table.
- Limits: field positions depend on FolderName's length (walk it, don't hard-code offsets); other UE versions add fields (4.26+ soft-object paths, 4.27 / UE5 zen packages in IoStore are a different format).

### UE-003 -- UE 4.25 cooked static-mesh render data: an exact layout and an anchor to find each LOD
- Status: EXPERIMENTAL (Mac / reading files). Asset system: Unreal 4.25 (cooked)
- Finding: After the tagged properties: has-GUID (4), StripFlags (2), bCooked (4), BodySetup and NavCollision indices, LightingGuid, Sockets; then the LOD count and per LOD: StripFlags (2), sections (8 int32 each: material, first index, triangles, min / max vertex, collision, shadow, force-opaque), MaxDeviation, bIsLODCookedOut, bInlined, StripFlags (2), the position buffer, the static vertex buffer (UV count, vertex count, full-precision-UV and high-precision-tangent flags, tangents, UVs), the colour buffer, the index buffer (32-bit flag + byte array). Each LOD's position buffer begins with the 16-byte pattern (12, N, 12, N) (stride, count, then its bulk array's element size and count): anchor on it, then validate the section table that must sit 14 bytes before it.
- Evidence: reading files + Mac. A mesh decoded to exactly its section counts (1 LOD, every index in range); a 4-LOD mesh decoded with every section's index range matching; a whole room converted and drawn correctly on the Mac.
- Limits: skeletal meshes carry bone arrays with the same (12, N, 12, N) shape (N = 255 here) -- filter tiny N for them; streamed (non-inline) LODs are not in the export.

### UE-004 -- UE cooked textures record the smallest mips block-aligned; GL then refuses the chain
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (cooked DXT textures) -- and any converter feeding GL
- Finding: The cooked mip table recorded the 2x2 and 1x1 levels of DXT textures as 4x4 (the bytes are one block either way). Uploaded with those sizes, the chain does not halve; macOS GL then treats the texture as incomplete and samples black ("texture unloadable"). Write the true halving sizes (max(1, top >> level)) and keep the bytes.
- Evidence: Mac: every texture in the first pack had the problem; the viewer drew black until the sizes were rewritten; a pack inspector now flags any chain that does not halve.
- Limits: whether vitaGL also rejects it is not tested (fixed before it got there).

### UE-005 -- UE cooked texture: the pixel format is an inline string; mips live inline, at the end of the file, or in `.ubulk`
- Status: EXPERIMENTAL (reading files). Asset system: Unreal 4.25 (cooked)
- Finding: In a cooked Texture2D, the platform data is SizeX, SizeY, packed (slices + flags), then the pixel format as an inline FString ("PF_DXT1\0"), then first-mip-to-serialize, the mip count, and per mip: a cooked flag, a bulk-data header (flags, count, size on disk, offset) and SizeX / SizeY / SizeZ. The bulk flags say where the bytes are: inline after the header, at the end of the package, or in the companion `.ubulk` (the large mips were there).
- Evidence: reading files; top-mip sizes computed from width x height x format matched the on-disk totals for a whole mission's textures within 0.1 %.
- Limits: end-of-file payloads were not met in the textures read so far (handled as "not found").

### UE-006 -- Layered master materials have no colour texture to convert
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (any game with a layered / ID-mask material setup)
- Finding: Some UE4 games build surface colour in the shader: an ID map picks layers, each layer is a tiling library surface whose textures are masks (cavity / height / AO / metal packed in RGBA), coloured by vector parameters (paint / tint colours). There is no colour texture; a converter that grabs "the first texture" draws a mask as colour (a strong single-channel tint in the first render). Read the material instance's TextureParameterValues and VectorParameterValues by name, walk the Parent chain (child wins), and treat a master material's own texture imports as its layer library, not the asset's colour. Then flatten to the paint colour, or bake the layers into one colour texture at pack time.
- Evidence: Mac: a room first drew with mask textures as colour; with the parameter rule it drew plausible paint colours.
- Limits: parameter names are studio conventions, not engine names -- read them per game.

### UE-007 -- Spline mesh components: `ForwardAxis` is only stored when it isn't X
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x
- Finding: A converter that bakes spline-mesh deformation at pack time must read ForwardAxis (cooked data omits it when it is the default X) and map the mesh's other two axes into the spline's slice frame per axis, as the engine's slice transform does (X: Y -> side, Z -> up; Y: X -> up, Z -> side; Z: X -> side, Y -> up, each with its slice scale). Assuming X crumples meshes that run along Y / Z.
- Evidence: Mac: floor pipes crumpled into tangles with X assumed; correct with the per-axis frames.
- Limits: start / end offsets, roll, scale and the boundary min / max must be read too (defaults: 0, 0, 1, mesh bounds).

### UE-008 -- Cooked PhysX collision can be the biggest single thing in an Unreal game's level data
- Status: EXPERIMENTAL (reading files). Asset system: Unreal 4.x
- Finding: In the level paks, BodySetup objects (cooked PhysX collision) were the largest single class by bytes -- several GB across the game. A demake that regenerates simple collision at pack time can drop all of it; budget the game's data without it.
- Evidence: reading files (export census by class and serialized size).
- Limits: one game; depends on how much complex collision the levels cook.

### UE-009 -- One-mission budget from the cooked data, with a self-check on the textures
- Status: EXPERIMENTAL (reading files). Asset system: Unreal 4.x (the method is general)
- Finding: Walk a mission's persistent level and its streamed sub-levels -> their StaticMesh imports -> each mesh's LOD vertex counts and materials -> each material's textures (size + format) -> placements, lights, particles, spawn points per room and the baked lighting (`_BuiltData`) size. Texture memory at a cap (full / 1024 / 512 / 256) is computed from size and format with mips; check it against the on-disk total before trusting the caps.
- Evidence: reading files; computed full-size texture memory matched the on-disk size within 0.1 %.
- Limits: memory and frame numbers derived from it are estimates until a device run.

### UE-010 -- A UE4 game with fully live lighting has no lightmaps to carry over: bake per-vertex light at pack time from its own lights
- Status: EXPERIMENTAL (Mac; Vita3K pending; Vita offline since 2026-11-25). Asset system: Unreal 4.x
- Finding: When a UE4 game lights its levels with movable lights, each level's `_BuiltData` (MapBuildDataRegistry) holds no mesh lightmaps, no light build data and no volumetric lightmap bricks -- only reflection captures. A Vita port can't read a baked look that doesn't exist; it can bake its own: per vertex, at conversion time, from the level's point / spot light components (engine falloffs, cones, hard shadows by ray casting against the level's triangles, a rough grid bounce, auto exposure), stored as one RGBA8 per vertex. No lightmap UVs or textures on the device; dense meshes carry it well.
- Evidence: reading files: one level's registry with 0 / 0 / 0 and only captures; Mac render of the bake (BVH + threads, ~830 K vertices against ~600 K triangles in a few seconds).
- Limits: no specular, no moving or flickering lights, no light functions; the bounce is a stand-in, not GI.

### UE-011 -- Cooked UE4 components keep only what differs from their template: merge the whole archetype chain before using a property
- Status: OBSERVED (reading files, Mac). Asset system: Unreal 4.x
- Finding: A level's component exports store only non-default properties; the rest (relative transform, light falloff switch, intensity, mesh) is in its template -- a blueprint component (`..._GEN_VARIABLE`) whose own template can sit in a parent blueprint, ending at the engine class default. Read the instance alone and lights land in the wrong place with the wrong falloff. Walk the export's template index recursively, merge child-over-parent, keep the instance's own attach parent.
- Evidence: reading files + Mac bake: 2 % of vertices lit from instance properties only, 20 % with the full chain (before the bounce).
- Limits: object references inside templates are package-local -- carry them as package paths while merging.

### UE-012 -- UE 4.25 Material Layers in cooked data: the stack and every parameter survive, the layer graphs don't
- Status: EXPERIMENTAL (Mac; the look is checked by eye, not derived). Asset system: Unreal 4.x (4.25+)
- Finding: A cooked layered material instance keeps its stack (`StaticParameters.MaterialLayersParameters` -> Layers, Blends), every layer / blend parameter's default for that stack (`CachedLayerParameters`: Entries[0] scalars, [1] vectors, [2] textures, each `ParameterInfos {Name, Association, Index}` in the order of ScalarValues / VectorValues / TextureValues) and its own overrides keyed by Association + layer index. The layer assets cook to a single export with no expressions, so the shading graph is gone. A port can rebuild an approximation per material from those values + the per-mesh mask textures (ID / tint / wear-grunge-AO) and bake it into one small colour texture (DXT1) at conversion time.
- Evidence: reading files: layer asset = 1 export; Mac render with wear edges, grime, AO and tint regions in the right places.
- Limits: the blend and tint math is a guess until compared with the real game; pure-primary default tints looked like placeholders.

### UE-013 -- Material parameter names can carry trailing spaces
- Status: OBSERVED (reading files). Asset system: Unreal 4.x
- Finding: A texture parameter named `"Albedo "` (trailing space) missed a lookup for "albedo", so a whole family of props drew untextured. Strip and lower-case parameter names before matching.
- Evidence: reading files; Mac render before / after.
- Limits: none known.

### UE-014 -- Kit-built UE4 interiors: count UNIQUE meshes vs placed triangles before merging -- copies can cost ~15x the memory
- Status: EXPERIMENTAL (reading files, Mac); the memory advice is THEORETICAL until a device run.. Asset system: Unreal 4.x (seen on 4.25), any level assembled from reused kit pieces
- Finding: a 20-room mission drew 51.5 M triangles at LOD0, 25.8 M at LOD1 and 6.55 M at every mesh's lowest LOD, but was built from only 675 unique meshes (1.76 M triangles at LOD1), each placed ~15 times. Merging statics into a few draws per room is still right for draw counts, but merged COPIES of repeated pieces would cost ~15x the memory: keep repeated pieces instanced and merge the rest. The game's own LOD chain (4 LODs on 610 of 675 meshes) already cuts the placed load ~8x from LOD0 -- pick LODs by on-screen size before writing a decimator.
- Evidence: reading files: our level packer's census over every room (placed triangles per LOD, unique mesh set).
- Limits: one game's missions; hub-style showcase levels may reuse less.

### UE-015 -- UE 4.25 cooked SkeletalMesh: three layout details that break a decoder
- Status: VERIFIED (reading files). Asset system: Unreal 4.25 (cooked)
- Finding: FDuplicatedVerticesBuffer arrays are PLAIN arrays (count + data), not bulk arrays; the 4.25 skin weight buffer has ONE strip flag before its metadata; FSkeletalMaterial is 40 bytes cooked.
- Evidence: reading files: a 99-bone creature mesh decoded at all 4 LODs, vertex counts and bounds matching.
- Limits: 4.25 only checked.

### UE-016 -- Check a game's own lower LODs before deciding what can be rigid: a shipped creature was single-bone skinned past LOD0
- Status: VERIFIED (reading files). Asset system: any skinned-mesh game (seen in Unreal 4.25)
- Finding: a shipped AAA game's swarm creature binds 99.8 % of LOD1 vertices and 100 % of LOD2 / LOD3 vertices to ONE bone: its own artists already treat it as rigid segments past LOD0. That both proves rigid-piece techniques (impostor parts, rigid skinning) fit that creature and gives a ready-made cheap mid LOD.
- Evidence: reading files: skin-weight influence counts per LOD.
- Limits: one creature; check each mesh.

### UE-017 -- A CPU shader emulator must turn NaN / inf texture coordinates into texel 0, as D3D11's float -> fixed-point conversion does
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  Materials divide by parameters that instances set to 0 (a planet pack's "Cracks Size") and the GPU never shows it; let the NaN through and it spreads (here: the whole land mask -> 0, ocean everywhere).
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-018 -- UE's built-in textures are not in the paks
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  `View.PerlinNoiseGradientTexture` (the material Noise node's texture-based functions) is made at start-up: 128 x 128 B8G8R8A8, one of the cube's 12 edge midpoints per texel from FRandomStream(12345), sampled point / wrap at (cell.xy + cell.z x (17, 89) + 0.5) / 128, x 2 - 1. Unbound in an emulator it reads 0 and the noise collapses.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-019 -- UE sky lights replace the cubemap below the horizon
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  with LowerHemisphereColor while bLowerHemisphereIsBlack is true (the default, so it is absent from cooked data); and CastShadows 0 means no self-shadowing at all.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-020 -- A UE base-pass shader map carries a with-sky-light permutation
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  (it reads View.SkyLightColor (row 180) and SkyIrradianceEnvironmentMap[7] (181-187) in UE 4.25's packing) and one without. A GBufferC.a written as AOMultiBounce(...) rather than a log2-encoded irradiance means the project has static lighting OFF, so no lightmap-mixing scale on sky specular.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-021 -- A cooked UE 4.25 material keeps its compiled shaders inline when the project does not share shader code
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  (the game's paks hold only Engine/GlobalShaderCache-PCD3D_SM5.bin): after the material's properties, the inline shader map's frozen memory image, then FShaderMapResourceCode = 20-byte resource hash, the shader hashes, and per shader {TArray<uint8> code (LZ4 raw block when shorter than) int32 uncompressed size, uint8 frequency}. The uncompressed code = UE's serialized shader resource table, then the DXBC container, then UE's optional data. (`a converter script`)
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-022 -- The frozen uniform expression set maps parameters to constant-buffer slots exactly
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  Scalar parameter records (40 B: name hash, Index -1, Association, a self-relative pointer (value >> 1) to the UTF-16 name, name length x 2, default), vector records (48 B, float4 default), texture records (40 B, the index into the material's ReferencedTextures, in Texture2D_N order), two preshader header arrays {uint32 offset, uint32 size} and one bytecode stream (it ends right before the uniform buffer layout, whose first entry is the constants' byte size). Material uniform buffer = [vector programs, a float4 each] + [scalar programs, packed four per float4]. Opcodes pinned from the game's programs: 02 constant (float4), 03 scalar parameter (u16), 04 vector parameter (u16), 05 add, 06 sub, 07 mul, 08 div, 0x14 dot (u8 operand), 0x16 sqrt, 0x23 swizzle (count + 4 indices), 0x24 append (u8: first operand's size); 0x19 unconfirmed (abs?). (`a converter script`)
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-023 -- D3D11 shader resource table entries in UE 4.25 are (uniform buffer << 24) | (resource << 8) | register
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  ; the Material buffer's texture N is resource 2N (samplers odd). That is the texture -> register map of a compiled material shader.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-024 -- When a material's graph is gone, run its compiled pixel shader
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  A ~600-line numpy interpreter of D3D11 bytecode (one lane per pixel, masked control flow, quad derivatives for mip selection) fed with Blender AOV passes (position, normal, UV at pixel centres) reproduced the game's procedural planet (1,701 instructions) in ~3 minutes at 1920 x 1088. Read the View / Primitive rows a shader uses from its own code and fill only those.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-025 -- UE 4.x WhiteBalance normalises (u, v), not the isotherm's derivative, before offsetting by Tint x 0.05
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  : reproduce the engine's formula, or a negative tint pushes the wrong way.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-026 -- Run graded screenshot colours back through the engine's grading to compare LIGHT colours
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  : the inverse of UE's chain on the screenshot's lit hull gave (1 : 1.5 : 2.5) against our (1 : 0.8 : 0.5) -- a mismatch invisible in display values that pointed straight at a missing cool light.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-027 -- Twinkling stars in a UE title / sky are usually NOT animated: they are TAA jitter on minified stars
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  the game's star material (the star material) has no time input (only Texture Size, Stars Multiply, Stars Power); at the sky sphere's distance one screen pixel covers ~10 x 10 texels of the 4K star mask, so each star is sub-pixel and temporal AA's per-frame jitter makes it flicker. A still picture loses that; draw the stars as live sprites (position + brightness from the game's own mapping) with a per-star flicker instead. ~1,000-4,500 1-2 px points: negligible fill.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-028 -- Reproduce a UE WorldAlignedTexture starfield exactly, and prove it against a screenshot
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  Intersect each pixel's ray with the (off-centre) sky sphere, project the hit point by the dominant axis (here X: UV = (-Y, -Z) / Texture Size, UE cm), sample the mip the GPU would use (here ~mip 4 at 1080p), then ^ Stars Power. Check: cross-correlate the predicted star image with the real one (peak at a 0-1 px shift, 0.11 vs a median of 0.000; every other axis / sign <= 0.005) and count stars per brightness band to pick the mip and the unknown multiplier (Stars Multiply fitted 2,106 at mip 4: stars brighter than 20 / 255 on clear sky 85 = the screenshot's 85; 30 / 255: 29 vs 27; 45 / 255: 11 vs 8). Mapping by the mesh UVs or nearest- texel sampling both looked plausible and both were wrong (star overlap at chance level).
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-029 -- UE4 legacy-falloff lights (bUseInverseSquaredFalloff = 0) cannot be baked with Blender lights
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  UE: radiance = BRDF x colour x Intensity x N.L x (1 - (d / r)^2)^FalloffExponent, cut off at the attenuation radius (default 1000 cm, exponent 8). Inverse-square lights matched on average still lit the far end of a ship as brightly as the near end. Evaluate the game's lights in the shader (positions, cones, radii, exponents straight from the level) and render as emission: the light pattern is then the game's, and only the intensities need a by-eye scale.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-030 -- A UE 4.25 material instance with static parameters (a material-layer stack, static switches) carries its own compiled shader map inline in its package
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  : run it the same way as a master's. Its texture list is `CachedReferencedTextures` (a master's is `CachedExpressionData.ReferencedTextures`).
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-031 -- Layer parameters in the uniform expression set have Index = their layer and Association 0 (layer) / 1 (blend); globals are Index -1, Association 2
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  Names repeat per layer, so key them by (association, index, name). Texture records end in 0xff00 | sampler source (0 from the texture, 1 the wrap world group, ...).
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-032 -- UE 4.25 preshader opcodes follow the engine's enum order
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  02 constant, 03 scalar, 04 vector, 05 add, 06 sub, 07 mul, 08 div, (09 fmod), 0a min, 0b max, 0c clamp, 0d sin, 0e cos, 14 dot, 16 sqrt, 19 abs (by its uses), 23 swizzle, 24 append. Clamp, sin and cos were pinned from their contexts: (Opacity, 0, 1), and a degrees -> radians rotation.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-033 -- Bake a material per texel by running its base-pass pixel shader over a UV grid
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  , then MEASURE what can't be baked: re-run on a patch with another world position, normal and UV1, and report each change. Here 0.4-3 s per material.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-034 -- UE's TEXCOORD0 interpolant packs (UV0, UV1 x a material scalar)
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25, D3D11 SM5 cooked PC build)
- Finding:  : masks read .xy, tiling detail .zw. A per-texel bake in UV0 space is exact for UV1 terms only where UV1 is an affine map of UV0 on the meshes. Fit it per material.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-035 -- Size a UE level from the persistent map the game opens, not from its folder
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25 cooked PC data)
- Finding:  the game's hub folder holds 13 `*_Art` sub-levels and three persistent maps, all cooked (`PrimaryAssetRules ... CookRule=AlwaysCook` keeps old ones); the shipped map (`MapsToCook`) streams 7 of the 13. Older persistent maps (`_Working`, `_CharacterLighting`) stream a different set and put one sub-level at a different offset. Counting the folder overstated the hub by 60 % (9.0 M vs 5.7 M triangles at LOD1).
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-036 -- A cooked FColor property (LightColor and friends) is stored B, G, R, A
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25 cooked PC data)
- Finding:  (the uint32's bytes); a reader that returns the raw bytes must swap before using them as RGB. the game's hub sky light is (R 204, G 232, B 255), cool, not (255, 232, 204).
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-037 -- UE 4.25 light colour and brightness as the engine computes them
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25 cooked PC data)
- Finding:  LightColor through the sRGB curve (FLinearColor(FColor)), times MakeFromColorTemperature(Temperature) when bUseTemperature; inverse-squared lights scale Unitless x16, Candelas x100^2, Lumens by the emitter's solid angle; rect lights are always inverse-squared and emit from one face (Lambertian). bAffectsWorld 0 and lights off lighting channel 0 don't light world geometry.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-038 -- StaticMeshActors with no StaticMesh property but with StreamingTextureData had a mesh that was not cooked
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25 cooked PC data)
- Finding:  : the reference became null and tagged-property serialization drops nulls. Skip them; they are not instance arrays.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-039 -- A UE mesh's LOD1 can be a collapsed shape meant only for tiny screen sizes
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25 cooked PC data)
- Finding:  (floor trims here: shards at eye height). A port picking one fixed LOD sees holes and spikes close up: pick LODs by screen size, or LOD0 for a desktop reference.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-040 -- UE menus often show 3D in a spawned "lightbox" actor, not a level
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25 cooked PC data)
- Finding:  (the game's character customisation, gun, item and title "lightboxes"): find it from the menu widget's imports (a BP with a camera, lights, a backdrop plane and a black box).
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-041 -- Cascade emitters re-run from cooked data alone
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25 cooked PC data)
- Finding:  the SpawnModule (rate, bursts) and the modules' FRawDistribution tables (EntryStride, SubEntryStride 2 = random min / max, TimeScale / TimeBias) give spawn, lifetime, size / colour / alpha over life, velocity, acceleration, location, rotation and SubUV -- enough to simulate on the CPU and draw sprites; only the sprite material graphs (depth fade, gains) are missing.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-042 -- UE particle sprite materials hide their texture
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25 cooked PC data)
- Finding:  instances name the sampler `MaterialExpressionTextureSample ParameterSubUV_0`, masters keep it only as an import -- look past friendly parameter names.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-043 -- Find a level's changing lights before planning light layers
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25 cooked PC data)
- Finding:  light-actor blueprints with timelines / intensity setters, LightFunctionMaterial, lighting-mood sub-levels, and ParticleModuleLight. the game's hub has only a welding particle light; it is the missions (alarms, power cuts) that need layers.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-044 -- Which surfaces animate is testable from the compiled shader
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25 cooked PC data)
- Finding:  run the base-pass shader at a few View.GameTime values (UE 4.25: View row 141.z) and compare emissive / base colour -- the game's blinking button banks show, static lamps don't.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-045 -- Count blended layers after visibility
- Status: EXPERIMENTAL (Mac). Asset system: Unreal 4.x (seen on 4.25 cooked PC data)
- Finding:  summed sprite overlap without depth reaches 214 in one hub view (sparks, haze behind walls) but a median of 7; the per-screen blended cap only means something once portals cull hidden emitters.
- Evidence: a maintainers' port (details kept private)
- Limits: one game, Mac only; no Vita run.

### UE-046 -- Read the UE type schema straight from the shipping exe -- no key needed
- Status: EXPERIMENTAL (host, reading files). Asset system: Unreal 4.27 (likely 4.25+; applies wherever UECodeGen reflection is compiled in)
- Finding: a shipping UE4 exe compiles its reflection registration (UECodeGen param structs) into `.rdata`. By chasing the pointer graph -- "a param struct starts with a pointer to its name string; a struct's property list is an array of pointers to param structs; an FStructParams record points at that array and at the struct's own name" -- you recover every enum with its members and every struct/function's ordered property names and types, **statically, with no key and without running the game**. This is the key-free way to get the data schema (the "usmap") that an encrypted-container reader later needs.
- Evidence: reading files (Mac). Recovered thousands of enums and struct layouts from one exe; cross-checked field types by name-bucket ground truth.
- Limits: a shipping exe with no PDB still works (reflection names are in the binary); a fully stripped/obfuscated exe would not.

### UE-047 -- The reflection type byte uses a build-specific encoding (gotcha)
- Status: EXPERIMENTAL. Asset system: Unreal 4.27
- Finding: the EPropertyGenFlags "type" byte inside a param struct is NOT the textbook sequential enum. Observed on one 4.27 build: Bool=0x2C/0x0C, Float=0x0A, Int=0x03, Name=0x14, Str=0x15, Struct=0x19, Enum=0x1E, Array=0x16, Object=0x11/0x12, Class=0x0D. It sits at a fixed offset in the param struct, bracketed by ObjectFlags (a near-constant like 0x45) and ArrayDim (almost always 1 -- which will fool a naive "is it a small valid value" calibration into reading ArrayDim as the type). Derive the real codes empirically: b-prefixed fields are Bool, `*Mult/*Scale` Float, `*Count/*Index` Int, `*Class/*Soft` Object, etc.
- Evidence: reading files (Mac); a diversity-aware calibration found the right offset after a constant-field false positive.
- Limits: codes are per-build; re-derive per game.

### UE-048 -- UE version + encryption fingerprinting from the files (process)
- Status: EXPERIMENTAL. Asset system: Unreal 4.x
- Finding: pin the UE version from the pak footer version + IoStore TOC version + the exe version resource. pak v11 + TOC v3 = UE4.26- 4.27; pak v9 + no IoStore = UE4.25. The `WindowsNoEditor` cook-platform name = UE4 (UE5 uses `Windows`); presence of `.utoc/.ucas` = UE4.25+. Encryption: pak footer `bEncryptedIndex` flag; an all-zero EncryptionKeyGuid means the game's single default key; the IoStore container-flags byte has an Encrypted bit. A plaintext index opens with a readable mount point FString (`../../../...`); a multiple-of-16 index size is a weak extra hint of encryption.
- Evidence: reading files (Mac). Tool: ue_headers.py.

### UE-049 -- Zen package name map is INTERLEAVED (gotcha that cost time)
- Status: EXPERIMENTAL. Asset system: Unreal 4.27 (IoStore "zen" packages)
- Finding: in an IoStore package the name map stores each FName as a 2-byte big-endian header (high bit = UTF-16, low 15 bits = length) **immediately followed by its string** -- interleaved, not all-headers-then-all-strings. Parsing it the latter way silently shifts every name (you get concatenated garbage). Name count = NameMapHashesSize/8 - 1.
- Evidence: reading files (Mac); names came out shifted/concatenated until the parse was fixed.

### UE-050 -- UE4.27 cooked values are unversioned-property serialized -- you need the schema + the header (engine-family + FAILED heuristic)
- Status: EXPERIMENTAL (decoder not yet built); the FAILED note is VERIFIED-as-failed on Mac.. Asset system: Unreal 4.27
- Finding: cooked property values are preceded by an `FUnversionedHeader` -- a fragment stream (each uint16: SkipNum bits0-6, HasAnyZeroes bit7, IsLast bit8, ValueNum bits9-15) plus an optional zero-mask bitfield, then the non-zero values in schema order. You cannot read values without BOTH the schema (the usmap, above) and this header. FAILED approach: recovering table values by scanning the decompressed export for float patterns -- it works only for a cleanly contiguous POD array (e.g. an 8-byte-per-key curve) and returns denormal garbage everywhere the values are interleaved with the property header. Conclusion: build the real FUnversionedHeader decoder, and validate it against a reference reader rather than blind.
- Evidence: reading files (Mac); one POD key array read cleanly, the rest came out as noise under pattern-scanning.
- Limits: a reference (community reader) is strongly advised to validate a from-scratch decoder.

### UE-051 -- A shipping UE game with an online backend can still boot OFFLINE to its menu (process)
- Status: OBSERVED. Asset system: Unreal 4.x
- Finding: online SDKs linked in the exe (EOS / Steam / dedicated-server / anti-cheat client API) do NOT mean online is required to reach the main menu -- a shipping UE game booted to a playable menu with no network. Useful for deciding whether reference-capture of the real game is possible without a login before committing time to it.
- Evidence: Mac (observed once).
- Limits: one game; progression/online modes may still require a login.

